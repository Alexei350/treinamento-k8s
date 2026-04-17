# ☸️ Kubernetes — Deploy do Jupyter Notebook

Deploy de um ambiente **Jupyter Notebook** em cluster Kubernetes local com Minikube, utilizando Namespace, Deployment com múltiplas réplicas e exposição via NodePort Service.

---

## 🗂️ Estrutura do Projeto

```
.
├── 1-namespace.yaml    # Criação do Namespace isolado
├── 2-deployment.yaml   # Deploy com 3 réplicas do Jupyter
└── 3-service.yaml      # Exposição via NodePort na porta 30000
```

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────┐
│                  Namespace: jupyter-ns          │
│                                                 │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│   │  Pod 1   │  │  Pod 2   │  │  Pod 3   │      │
│   │ Jupyter  │  │ Jupyter  │  │ Jupyter  │      │
│   │ :8888    │  │ :8888    │  │ :8888    │      │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│        └─────────────┼─────────────┘            │
│               ┌──────┴──────┐                   │
│               │  Service    │                   │
│               │ NodePort    │                   │
│               │  :30000     │                   │
│               └──────┬──────┘                   │
└──────────────────────┼──────────────────────────┘
                       │
                  http://localhost:30000
```

---

## 🛠️ Tecnologias

| Ferramenta | Versão/Detalhe |
|---|---|
| Kubernetes | Minikube (local) |
| Container | `jupyter/minimal-notebook:x86_64-ubuntu-22.04` |
| Estratégia | Deployment com 3 réplicas |
| Acesso | NodePort — porta `30000` |

---

## ✅ Pré-requisitos

- [Minikube](https://minikube.sigs.k8s.io/docs/start/) instalado e em execução
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configurado

```bash
minikube start
```

---

## 🚀 Como Fazer o Deploy

Aplique os manifestos na ordem numerada:

```bash
kubectl apply -f 1-namespace.yaml
kubectl apply -f 2-deployment.yaml
kubectl apply -f 3-service.yaml
```

Ou tudo de uma vez:

```bash
kubectl apply -f .
```

---

## 🌐 Acessando o Jupyter Notebook

Obtenha a URL gerada pelo Minikube:

```bash
minikube service jupyter-svc -n jupyter-ns --url
```

Cole a URL retornada no navegador. O Jupyter abrirá sem necessidade de token.

---

## 🔍 Verificando o Ambiente

```bash
# Ver os pods em execução
kubectl get pods -n jupyter-ns

# Ver o serviço
kubectl get svc -n jupyter-ns

# Descrever o deployment
kubectl describe deployment jupyter-dp -n jupyter-ns
```

---

## 🗑️ Removendo o Deploy

```bash
kubectl delete -f .
```

---

## 👤 Autor

**Alexei Secretti**
