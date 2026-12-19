# Módulo 2: Arquitetura & control plane

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 1. Arquitetura & control plane

## Tópicos
- Caminho de um `kubectl apply`: autenticação, autorização, admission, persistência no `etcd`
- Modelo de *watch* e reconciliação: por que tudo é eventualmente consistente
- Scheduler: filtros, pontuação, `requests`, taints/tolerations, affinity
- Controller Manager: ReplicaSet, Deployment, Node, EndpointSlice controllers
- kubelet + CRI (`containerd`, `crictl`), static Pods
- kube-proxy e o que é de fato um ClusterIP
- Inspecionar `etcd` direto no node do Kind

## Mini-exercício de falha planejado
Parar o `kube-scheduler` (mover o static Pod) e diagnosticar Pods presos em `Pending` sem nenhum evento de scheduling.

## Lab vs. produção (o que vamos contrastar)
Control plane único e sem backup no Kind vs. HA com 3+ nodes, backup e restore de `etcd`, e control plane gerenciado (EKS/GKE/AKS).
