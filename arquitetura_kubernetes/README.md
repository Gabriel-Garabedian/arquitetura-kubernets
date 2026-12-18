# Arquitetura Kubernetes

## Visão geral da arquitetura (Gabriel)

O arquivo [`kubernetes.drawio`](kubernetes.drawio) apresenta o caminho de uma requisição e os principais
componentes de um cluster Kubernetes. Abra-o no VS Code com a extensão **Draw.io Integration** ou em
[app.diagrams.net](https://app.diagrams.net/).

### Componentes da arquitetura

| Componente | Função |
|---|---|
| **Cluster** | Conjunto de máquinas (Nodes) gerenciadas como um ambiente Kubernetes. |
| **Control Plane** | Camada que recebe pedidos, guarda o estado desejado e coordena o cluster. |
| **kube-apiserver** | API central do cluster; recebe as operações do `kubectl` e permite que os demais componentes consultem ou atualizem recursos. |
| **etcd** | Banco chave-valor distribuído que persiste o estado e os dados de configuração do cluster. |
| **kube-scheduler** | Escolhe em qual Node executar um Pod ainda não agendado, considerando recursos e restrições. |
| **kube-controller-manager** | Executa controladores que comparam o estado atual com o desejado e tentam reconciliá-los. |
| **Node** | Máquina de trabalho que executa Pods; pode ser física ou virtual. |
| **kubelet** | Agente do Node que conversa com a API e garante que os Pods atribuídos estejam em execução. |
| **kube-proxy** | Configura regras de rede usadas para encaminhar conexões dos Services aos Pods. |
| **Container runtime** | Software, como `containerd`, que baixa imagens e inicia containers. |
| **Pod** | Menor unidade implantável do Kubernetes; agrupa um ou mais containers que compartilham rede e armazenamento. |
| **Service** | Fornece um endereço estável e encaminha tráfego para Pods selecionados por labels. Neste projeto, `NodePort` publica a porta `30080` do Node. |
| **Deployment** | Declara a versão desejada de uma aplicação e facilita atualizações e reversões; normalmente cria e gerencia um ReplicaSet. |
| **ReplicaSet** | Mantém em execução a quantidade de réplicas de Pod declarada. O `pod.yml` deste projeto cria um Pod diretamente, sem Deployment/ReplicaSet. |
| **kubectl** | Ferramenta de linha de comando que envia operações à API do cluster, por exemplo `kubectl apply` e `kubectl get`. |
| **Ingress / Ingress Controller** | Alternativa para publicar aplicações HTTP/HTTPS usando regras de host e caminho; não é usado no exemplo, que usa `NodePort`. |

Fluxo de configuração: `kubectl` envia o manifesto ao API Server; o estado é persistido no `etcd` e os componentes
de controle coordenam a execução no Node. Fluxo da aplicação deste projeto: navegador → Node na porta `30080` →
Service na porta `80` → Pod/container nginx na porta `80`. O Service encontra o Pod pelo label `app: k8s-recuperacao`.

## Imagem própria, Pod e Service (Victor Julius)

Esta parte cobre a **imagem própria** publicada no Docker Hub e os manifestos `pod.yml` e `service.yml`, que
colocam a aplicação para rodar no cluster e a deixam acessível pelo navegador.

### Imagem própria no Docker Hub

A aplicação é uma página web estática servida pelo **nginx**. O código está em [`app/`](app/):

| Arquivo | Função |
|---|---|
| `app/Dockerfile` | Parte da imagem oficial `nginx:1.27-alpine` e copia a página para a pasta do nginx |
| `app/index.html` | Página exibida quando o Service é acessado |

Imagem publicada: **[`vjls21/k8s-recuperacao:1.0`](https://hub.docker.com/r/vjls21/k8s-recuperacao)**

```bash
# construir e publicar a imagem (dentro de arquitetura_kubernetes/app)
docker build -t vjls21/k8s-recuperacao:1.0 .
docker login
docker push vjls21/k8s-recuperacao:1.0
```

Usamos uma **tag explícita (`1.0`)** em vez de `latest` para identificar a versão configurada. Tags do Docker
Hub são mutáveis; ao publicar uma versão nova, use uma nova tag para evitar alterar inadvertidamente a imagem
referenciada pelo manifesto.

### Pod (`pod.yml`)

O **Pod** é a menor unidade que o Kubernetes executa: um "envelope" que roda um ou mais containers no mesmo
nó, compartilhando endereço de rede e armazenamento. Cada Pod recebe um IP interno do cluster, mas esse IP muda
quando o Pod é recriado. Por isso o acesso é feito por um Service.

| Campo | Valor | Para que serve |
|---|---|---|
| `kind` | `Pod` | Tipo do objeto criado |
| `metadata.name` | `k8s-recuperacao-pod` | Nome do Pod no cluster |
| `metadata.labels.app` | `k8s-recuperacao` | Rótulo que o Service usa para encontrar o Pod |
| `containers[].image` | `vjls21/k8s-recuperacao:1.0` | Imagem própria baixada do Docker Hub |
| `containers[].ports` | `80` | Porta em que o nginx escuta dentro do container |
| `resources` | requests 50m CPU / 32Mi; limits 200m CPU / 64Mi | Reserva e teto de recursos, para o Pod não consumir o nó inteiro |

### Service (`service.yml`)

O **Service** dá um endereço **estável** para acessar os Pods. Ele não aponta para um IP fixo: encontra os Pods
pelo **seletor de rótulos** (`app: k8s-recuperacao`) e distribui o tráfego entre eles. Se o Pod for recriado com
outro IP, o Service continua funcionando.

Usamos o tipo **NodePort**, que abre uma porta em todos os nós do cluster (faixa 30000–32767) para acesso de fora:

```
Navegador ──> Nó (porta 30080) ──> Service (porta 80) ──> Pod (containerPort 80)
```

| Campo | Valor | Para que serve |
|---|---|---|
| `type` | `NodePort` | Expõe o Service fora do cluster |
| `selector.app` | `k8s-recuperacao` | Liga o Service ao Pod pelo rótulo |
| `port` | `80` | Porta do Service dentro do cluster |
| `targetPort` | `80` | Porta do container para onde o tráfego vai |
| `nodePort` | `30080` | Porta aberta no nó para acesso externo |

### Como aplicar no minikube

```bash
minikube start
kubectl apply -f pod.yml -f service.yml
kubectl get pods,svc                       # Pod em Running e Service com 80:30080/TCP
kubectl get endpoints k8s-recuperacao-service   # mostra o IP do Pod ligado ao Service
minikube service k8s-recuperacao-service   # abre a página no navegador
```

Para remover: `kubectl delete -f service.yml -f pod.yml`.

> As evidências oficiais da execução no minikube (comandos, resultados e acesso pelo navegador) ficam na parte
> do Filipe.

## Execução no minikube (Filipe)

Ambiente: Fedora 44, minikube v1.39.0 com driver Docker, Kubernetes v1.37.0.

### Comandos

```bash
minikube start --driver=docker
kubectl get nodes
kubectl apply -f pod.yml -f service.yml
kubectl wait --for=condition=Ready pod --all --timeout=180s
kubectl get pods -o wide
kubectl get svc
minikube service k8s-recuperacao-service
```

### Resultado

- O nó `minikube` subiu como `Ready`.
- O pod `k8s-recuperacao-pod` ficou `1/1 Running` com a imagem `vjls21/k8s-recuperacao:1.0`, baixada do Docker Hub.
- O service `k8s-recuperacao-service` é do tipo NodePort e expõe a porta 80 do pod na porta 30080 do nó.
- A aplicação abriu no navegador em `http://192.168.49.2:30080`.

### Evidências (pasta `evidencias/`)

| Arquivo | O que mostra |
|---|---|
| 01-apply.txt | Criação do pod e do service |
| 02-pods.txt | Pod em Running |
| 03-services.txt | Service NodePort 80:30080 |
| 04-describe-pod.txt | Detalhes do pod, imagem e eventos de pull |
| 05-service-url.txt | URL do service |
| 06-curl.txt | Resposta HTML da aplicação |
| 07-navegador.png | Acesso pelo navegador |
