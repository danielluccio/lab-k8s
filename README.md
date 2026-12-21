# lab-k8s: trilha de estudo de Kubernetes

Laboratório prático para aprender Kubernetes a partir dos primeiros princípios: entender o mecanismo por baixo da abstração antes de aceitar um manifesto pronto. O alvo final é ter segurança para operar em produção aplicações web/API em Python/Django, workers assíncronos e PostgreSQL.

## Como começar

1. Instale Docker, [`kind`](https://kind.sigs.k8s.io/) e [`kubectl`](https://kubernetes.io/docs/tasks/tools/).
2. Abra o [Módulo 1](modulos/01-lab-local-e-primeiro-workload/README.md) e siga do início ao fim.
3. Faça o mini-exercício de falha do módulo **antes** de abrir as dicas.
4. Marque o checklist do módulo e o progresso abaixo.

```bash
kind create cluster --config kind/cluster.yaml
kubectl get nodes
```

## Roteiro

| # | Módulo | Bloco do escopo | Status |
|---|---|---|---|
| 1 | [Lab local com Kind + primeiro workload](modulos/01-lab-local-e-primeiro-workload/README.md) | Entrada prática (toca nos blocos 2, 4 e 6) | ✅ pronto |
| 2 | [Arquitetura & control plane](modulos/02-arquitetura-control-plane/README.md) | 1. API Server, etcd, Scheduler, Controller Manager, kubelet, kube-proxy, runtime | 🔜 |
| 3 | [Workloads & ciclo de vida](modulos/03-workloads-ciclo-de-vida/README.md) | 2. ReplicaSet, Deployment, StatefulSet, DaemonSet, Job/CronJob, initContainers, graceful shutdown | 🔜 |
| 4 | [Configuração & segurança](modulos/04-configuracao-seguranca/README.md) | 3. ConfigMap, Secret, ServiceAccount, RBAC, SecurityContext, PSA/PSS | 🔜 |
| 5 | [Networking](modulos/05-networking/README.md) | 4. Tipos de Service, EndpointSlices, CoreDNS, Ingress vs Gateway API, NetworkPolicies | 🔜 |
| 6 | [Storage & estado](modulos/06-storage-estado/README.md) | 5. Volumes, PV/PVC, StorageClass, CSI, fsGroup, ReadWriteOnce | 🔜 |
| 7 | [Observabilidade & resiliência](modulos/07-observabilidade-resiliencia/README.md) | 6. Probes, requests/limits, QoS, PDB, HPA, eventos e logs | 🔜 |

O projeto final, depois do Módulo 7, junta tudo: Django + worker (Celery/RQ) + PostgreSQL com StatefulSet, probes, Secrets, NetworkPolicies e HPA.

## Estrutura do repositório

```
kind/                    # configs de cluster local (Kind)
manifests/
  01-primeiro-workload/  # manifests do Módulo 1, numerados na ordem de aplicação
    exercicio/           # cenário quebrado para diagnosticar
  02-.../                # um diretório por módulo, incremental
modulos/
  01-.../README.md       # teoria + passo a passo + armadilha + exercício
```

## Formato de cada módulo

1. **Modelo mental** em 2 a 4 linhas.
2. **Campos críticos** do YAML (`selector`, probes, `resources`, restart) e o fluxo de controle.
3. **Comandos de verificação** (`get -o wide`, `describe`, `logs --previous`, `events`).
4. **Armadilha comum** (o que quebra em produção ou em prova).
5. **Mini-exercício de falha**, com dicas e gabarito recolhidos.
6. Tabela **lab local vs. decisão de produção**.

## Convenções dos manifests

- `namespace` explícito em todo objeto namespaced. Cada módulo tem o seu (`lab-01`, `lab-02`...), então `kubectl delete namespace lab-NN` limpa o módulo.
- Labels recomendadas: `app.kubernetes.io/name`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of: lab-k8s`.
- Só APIs estáveis (`apps/v1`, `batch/v1`, `networking.k8s.io/v1`, `gateway.networking.k8s.io/v1`).
- Nada de `latest`: imagens com tag fixa (em produção, também com digest).
- Arquivos numerados (`00-`, `01-`...) na ordem de aplicação. Cada módulo pode copiar e evoluir os manifests do anterior.
- O CI valida todos os YAMLs contra o schema do Kubernetes com [kubeconform](https://github.com/yannh/kubeconform).

## Roteiro de debugging (sempre nesta ordem)

`kubectl get` → `kubectl describe` → `kubectl logs` (`--previous`) → `kubectl get events` → Pod temporário de diagnóstico para testar a rede por dentro.

## Versões de referência

kind v0.33.0 (Kubernetes v1.37.0) e kubectl v1.38.0, em dezembro de 2026.
