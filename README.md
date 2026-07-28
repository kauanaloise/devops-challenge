# DevOps Challenge - Kubernetes com WordPress e MariaDB

## Resumo

Este projeto foi desenvolvido como solução para o desafio técnico de DevOps Jr.

O ambiente foi provisionado utilizando Vagrant e VirtualBox, criando uma máquina virtual Ubuntu onde foi instalado um cluster Kubernetes (k3s).

A aplicação escolhida foi o WordPress utilizando MariaDB como banco de dados.

Também foi implementado o monitoramento do cluster utilizando o Metrics Server para acompanhar o consumo de CPU e memória dos Pods e do nó Kubernetes.

---

# Arquitetura

Windows 11

↓

Vagrant

↓

VirtualBox

↓

Ubuntu 22.04

↓

Kubernetes (k3s)

├── WordPress

└── MariaDB

---

# Tecnologias utilizadas

- Vagrant
- VirtualBox
- Ubuntu 22.04
- Kubernetes (k3s)
- WordPress
- MariaDB
- Metrics Server

---

# Estrutura do projeto

```
.
├── Vagrantfile
├── mariadb-secret.yaml
├── mariadb-pvc.yaml
├── mariadb-deployment.yaml
├── mariadb-service.yaml
├── wordpress-deployment.yaml
├── wordpress-service.yaml
├── README.md
```

---

# Como executar

## Clonar o repositório

```bash
git clone https://github.com/kauanaloise/devops-challenge.git
```

## Iniciar a máquina virtual

```bash
vagrant up
```

## Entrar na VM

```bash
vagrant ssh
```

## Aplicar os manifestos

```bash
kubectl apply -f mariadb-secret.yaml
kubectl apply -f mariadb-pvc.yaml
kubectl apply -f mariadb-deployment.yaml
kubectl apply -f mariadb-service.yaml
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f wordpress-service.yaml
```

---

# Como validar

Verificar os Pods:

```bash
kubectl get pods
```

Verificar os serviços:

```bash
kubectl get services
```

Verificar o nó:

```bash
kubectl get nodes
```

Acessar a aplicação:

```
http://192.168.56.10:30080
```

---

# Monitoramento

Verificar utilização do cluster:

```bash
kubectl top nodes
```

Verificar utilização dos Pods:

```bash
kubectl top pods
```

---

# Decisões técnicas

- Utilização do k3s por ser uma distribuição leve do Kubernetes.
- Separação da aplicação WordPress e do banco MariaDB.
- Utilização de PersistentVolumeClaim para persistência dos dados.
- Exposição da aplicação através de NodePort para permitir acesso externo.
- Organização dos recursos Kubernetes em arquivos separados.

---

# Troubleshooting

Durante o desenvolvimento foram encontrados alguns problemas:

- Erro de acesso ao VirtualBox (E_ACCESSDENIED).
- Timeout durante a inicialização da máquina virtual.
- Configuração do kubeconfig para utilização do kubectl.
- PersistentVolumeClaim aguardando criação do Pod.
- Erro de identação em arquivo YAML.
- Problema de conexão SSH resolvido com `vagrant reload`.

---

# Resultado

Projeto entregue com:

- Provisionamento utilizando Vagrant.
- Cluster Kubernetes (k3s) funcional.
- WordPress implantado.
- MariaDB persistente.
- Aplicação acessível externamente via NodePort.
- Monitoramento utilizando Metrics Server.
