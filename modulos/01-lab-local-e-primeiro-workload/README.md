# Módulo 1: Lab local com Kind + primeiro workload

> **Objetivo:** subir um cluster local, colocar um nginx rodando com Pod → Deployment → Service, entender cada campo crítico do YAML e diagnosticar um Service quebrado sozinho.
>
> **Tempo estimado:** 2 a 3 horas. **Manifests:** [`manifests/01-primeiro-workload/`](../../manifests/01-primeiro-workload/) e [`kind/cluster.yaml`](../../kind/cluster.yaml).

---

## 0. Pré-requisitos

| Ferramenta | Para quê | Como instalar |
|---|---|---|
| Docker (ou Podman) | O Kind roda cada node como um container | Docker Desktop (macOS/Windows) ou Docker Engine (Linux) |
| `kind` | Cria o cluster | `brew install kind` · `go install sigs.k8s.io/kind@v0.33.0` · binário em <https://kind.sigs.k8s.io/docs/user/quick-start/#installation> |
| `kubectl` | Fala com o API Server | `brew install kubectl` · <https://kubernetes.io/docs/tasks/tools/> |

Versões usadas para escrever este módulo: **kind v0.33.0** (cria Kubernetes **v1.37.0**) e **kubectl v1.38.0**. O `kubectl` aceita uma versão minor de diferença para cima ou para baixo em relação ao cluster.

```bash
docker info >/dev/null && echo "docker ok"
kind version
kubectl version --client
```

> **Linux com cgroup v1?** Kubernetes recente se recusa a rodar em cgroup v1. Verifique com `stat -fc %T /sys/fs/cgroup` (deve responder `cgroup2fs`). Distros atuais já vêm com v2.

---

## 1. Subindo o cluster

### Modelo mental
O Kind cria **containers Docker que fingem ser máquinas**. Dentro de cada um roda `containerd` + `kubelet`. No node `control-plane`, o kubelet sobe o API Server, `etcd`, Scheduler e Controller Manager como *static Pods*. Seu `kubectl` fala só com o API Server, por HTTPS, usando o kubeconfig que o Kind escreve em `~/.kube/config`.

### Comandos

```bash
kind create cluster --config kind/cluster.yaml   # cria o cluster "lab" (1 control-plane + 2 workers)
kubectl cluster-info --context kind-lab
kubectl get nodes -o wide
```

Saída esperada (resumida):

```
NAME                STATUS   ROLES           VERSION   INTERNAL-IP
lab-control-plane   Ready    control-plane   v1.37.0   172.18.0.x
lab-worker          Ready    <none>          v1.37.0   172.18.0.x
lab-worker2         Ready    <none>          v1.37.0   172.18.0.x
```

### Olhe por baixo da abstração

```bash
docker ps --filter name=lab-                         # os "nodes" são containers
kubectl get pods -n kube-system -o wide              # control plane + CoreDNS + kube-proxy + CNI (kindnet)
docker exec lab-control-plane ls /etc/kubernetes/manifests   # os static Pods do control plane
docker exec lab-worker crictl ps                     # containers vistos pelo runtime, sem passar pelo API Server
```

Associe cada Pod de `kube-system` a um papel: `kube-apiserver` (porta de entrada e validação), `etcd` (estado), `kube-scheduler` (escolhe node), `kube-controller-manager` (loops de reconciliação), `kube-proxy` (regras de Service em cada node), `coredns` (DNS interno), `kindnet` (CNI do Kind). O Bloco 2 aprofunda cada um.

---

## 2. Pod "nu": a unidade básica, e por que você quase nunca cria um

### Modelo mental
Um Pod é um ou mais containers que compartilham rede (mesmo IP) e podem compartilhar volumes. O Pod é **agendado uma vez** num node e nunca muda de node. Se o Pod for apagado ou o node morrer, **nada o recria**. Quem recria é um controller (ReplicaSet/Deployment).

```bash
kubectl apply -f manifests/01-primeiro-workload/00-namespace.yaml
kubectl apply -f manifests/01-primeiro-workload/01-pod.yaml
kubectl get pod web-solo -n lab-01 -o wide       # em qual node caiu? qual IP?
kubectl describe pod web-solo -n lab-01          # leia a seção Events de baixo para cima
```

Campo crítico: **`restartPolicy`** (`Always`, `OnFailure`, `Never`). Ele vale para os **containers** dentro do Pod. Com `Always`, se o processo do nginx morrer, o kubelet reinicia o container no mesmo node (o contador `RESTARTS` sobe). Ele não recria o Pod.

**Experimento:** apague o Pod e veja que ele não volta.

```bash
kubectl delete pod web-solo -n lab-01
kubectl get pods -n lab-01      # No resources found
```

---

## 3. Deployment: estado desejado + reconciliação

### Modelo mental
Você declara "quero 3 réplicas deste template". O **Deployment controller** cria um **ReplicaSet**. O **ReplicaSet controller** compara quantos Pods com as labels do `selector` existem e cria ou apaga Pods até bater com `replicas`. O Scheduler escolhe o node de cada Pod novo. O kubelet do node sobe os containers. Ninguém "executa" o YAML: os controllers ficam num loop observando e corrigindo a diferença.

```bash
kubectl apply -f manifests/01-primeiro-workload/02-deployment.yaml
kubectl get deploy,rs,pods -n lab-01 -o wide --show-labels
```

### Campos críticos ([02-deployment.yaml](../../manifests/01-primeiro-workload/02-deployment.yaml))

**`spec.selector.matchLabels`**
- É o "contrato" entre o Deployment/ReplicaSet e os Pods. Tem que casar com `spec.template.metadata.labels`, senão a API rejeita o objeto.
- É **imutável**: para mudar, você apaga e recria o Deployment.
- Use só labels estáveis (`app.kubernetes.io/name`). Se você colocar `version` no selector, cada release vira "outro app" e você quebra rollouts.
- O ReplicaSet "adota" qualquer Pod sem dono que tenha essas labels. Duas aplicações com o mesmo selector no mesmo namespace brigam por Pods.

**`spec.strategy`** (`RollingUpdate` com `maxSurge: 1`, `maxUnavailable: 0`)
- Numa mudança do template (imagem, env, recursos), um ReplicaSet novo sobe 1 Pod extra, espera ele ficar **Ready**, derruba 1 antigo, e repete. Com `maxUnavailable: 0` você nunca fica abaixo de 3 Pods servindo.
- O "Ready" depende da `readinessProbe`. Sem probe, o Pod é considerado pronto assim que o container inicia, mesmo que a aplicação ainda esteja carregando.

**`resources.requests` vs `resources.limits`**
- `requests` é **reserva para o Scheduler**: um node só recebe o Pod se tiver essa CPU e memória livres (somando os requests já alocados, não o uso real).
- `limits` é **teto aplicado pelo kernel** via cgroups:
  - CPU acima do limit → *throttling* (lento, não morre).
  - Memória acima do limit → **OOMKilled** (o container é morto, `RESTARTS` sobe, `Last State: OOMKilled` no describe).
- Aqui temos memory request < limit e sem limit de CPU → QoS class **Burstable** (veja `kubectl get pod <pod> -n lab-01 -o jsonpath='{.status.qosClass}'`). QoS e por que muita gente não põe limit de CPU ficam para o Bloco 6.
- Os números deste módulo servem para um nginx estático em lab. Em produção, você mede o consumo real primeiro.

**`readinessProbe` vs `livenessProbe`**

| | readiness | liveness |
|---|---|---|
| Pergunta | "Posso receber tráfego?" | "Estou travado sem conserto?" |
| Se falhar | Pod sai dos endpoints do Service. **Não reinicia.** | kubelet **reinicia o container** |
| Deve checar | App pronto, pode incluir warm-up | Só o próprio processo, **nunca dependências externas** |

Se a liveness checar o banco e o banco oscilar, todos os Pods reiniciam juntos e você transforma uma lentidão em indisponibilidade total. `startupProbe` (para apps de boot lento, como Django carregando muita coisa) entra no Bloco 6.

**`restartPolicy: Always`**: em Pods de Deployment é o único valor aceito. `OnFailure`/`Never` fazem sentido em Jobs (Bloco 3).

**`terminationGracePeriodSeconds: 30`**: quando o Pod é removido (rollout, scale down, drain), o container recebe `SIGTERM`, o Pod sai dos endpoints e, se não terminar em 30s, leva `SIGKILL`. Graceful shutdown e `preStop` ficam para o Bloco 3.

### Experimentos de reconciliação

```bash
# 1) Mate um Pod e veja o ReplicaSet repor
kubectl delete pod -n lab-01 -l app.kubernetes.io/name=web --wait=false
kubectl get pods -n lab-01 -w            # Ctrl+C quando estabilizar

# 2) Escale
kubectl scale deploy/web -n lab-01 --replicas=5
kubectl get pods -n lab-01 -o wide       # repare na distribuição entre lab-worker e lab-worker2

# 3) Rollout de versão nova e rollback
kubectl set image deploy/web -n lab-01 nginx=nginx:1.29.0-alpine
kubectl rollout status deploy/web -n lab-01
kubectl get rs -n lab-01                 # 2 ReplicaSets: o antigo com 0 réplicas fica para rollback
kubectl rollout history deploy/web -n lab-01
kubectl rollout undo deploy/web -n lab-01

# 4) Volte ao estado do arquivo (fonte da verdade é o YAML)
kubectl apply -f manifests/01-primeiro-workload/02-deployment.yaml
```

> Repare que `kubectl scale` e `kubectl set image` criam "drift": o cluster fica diferente do YAML no Git. Em lab tudo bem. Em produção, a mudança vai pelo arquivo (e idealmente por GitOps).

---

## 4. Service: endereço estável para Pods efêmeros

### Modelo mental
Pods nascem e morrem com IPs novos. Um **Service** dá um IP virtual (ClusterIP) e um nome DNS fixos. O controller de **EndpointSlices** mantém a lista de IPs dos Pods que **(a)** têm as labels do `selector` **e (b)** estão **Ready**. O `kube-proxy` de cada node transforma isso em regras (iptables/nftables/IPVS) que fazem o balanceamento. O ClusterIP não é uma interface de rede: é uma regra de NAT.

```bash
kubectl apply -f manifests/01-primeiro-workload/03-service.yaml
kubectl get svc web -n lab-01 -o wide
kubectl get endpointslices -n lab-01 -l kubernetes.io/service-name=web -o wide   # IPs devem bater com os Pods
kubectl get pods -n lab-01 -o wide
```

### Campos críticos ([03-service.yaml](../../manifests/01-primeiro-workload/03-service.yaml))
- **`selector`**: mapa simples de labels (sem `matchLabels`). Precisa casar com as labels **dos Pods**, não do Deployment. Um selector errado não gera erro nenhum: o Service só fica sem endpoints.
- **`port`**: a porta que o cliente chama no Service.
- **`targetPort`**: a porta **no container** para onde o tráfego vai. Pode ser número ou o **nome** da porta (`http`). Usar o nome deixa você trocar a porta do container sem mexer no Service.
- **`type`**: `ClusterIP` (só interno, padrão), `NodePort` (abre porta em todo node), `LoadBalancer` (pede um LB externo ao provedor).

### Testando de dentro do cluster (Pod temporário de diagnóstico)

```bash
kubectl run -n lab-01 diag --rm -it --restart=Never --image=busybox:1.37 -- sh
# dentro do Pod:
wget -qO- http://web          # nome curto (mesmo namespace)
wget -qO- http://web.lab-01.svc.cluster.local
nslookup web
exit
```

### Testando da sua máquina

```bash
# Opção A: port-forward (túnel via API Server; ótimo para debug, não é balanceamento real)
kubectl port-forward -n lab-01 svc/web 8080:80
# em outro terminal: curl http://localhost:8080

# Opção B: NodePort + extraPortMappings do Kind (padrão de lab)
kubectl apply -f manifests/01-primeiro-workload/04-service-nodeport.yaml
curl http://localhost:30080
```

### Ver a readiness tirando Pod do Service

```bash
POD=$(kubectl get pod -n lab-01 -l app.kubernetes.io/name=web -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n lab-01 "$POD" -- rm /usr/share/nginx/html/index.html   # "/" passa a dar 403
kubectl get pods -n lab-01 -w            # READY vai para 0/1 em ~15s, mas o Pod NÃO reinicia...
kubectl get endpointslices -n lab-01 -l kubernetes.io/service-name=web -o wide   # ...e o IP some dos endpoints
```

Repare também que a liveness usa o mesmo path, então ~30s depois o container é **reiniciado** (`RESTARTS` = 1). O container novo vem da imagem, com o `index.html` de volta, e o Pod volta a ficar Ready. Esse experimento mostra os dois comportamentos lado a lado. Também mostra por que usar o mesmo endpoint nas duas probes pode ser uma má ideia: uma falha que só deveria tirar o Pod do tráfego acaba reiniciando o container.

---

## 5. Roteiro de debugging (use sempre nesta ordem)

```bash
kubectl get <recurso> -n <ns> -o wide                 # 1. estado geral: STATUS, READY, RESTARTS, node
kubectl describe <recurso> <nome> -n <ns>             # 2. condições, Events, Last State, probes
kubectl logs <pod> -n <ns> [-c container] [--previous] # 3. saída da aplicação (--previous = container anterior ao restart)
kubectl get events -n <ns> --sort-by=.lastTimestamp   # 4. linha do tempo do namespace
kubectl run diag --rm -it --restart=Never --image=busybox:1.37 -n <ns> -- sh   # 5. teste de rede de dentro
```

---

## 6. Armadilha comum

**"Os Pods estão `Running`, mas o Service não responde."** É o problema mais frequente de quem está começando, e também cai em prova (CKA/CKAD). Quase sempre é um destes:

1. **`selector` do Service não casa com as labels dos Pods** (erro de digitação, label a mais, label do Deployment em vez da do template). Sintoma: EndpointSlice vazio. Nenhum erro, nenhum evento.
2. **`targetPort` diferente da porta em que o processo escuta.** Sintoma: endpoints existem, mas a conexão é recusada.
3. **Pods não estão Ready** (readinessProbe falhando). Sintoma: `READY 0/1` e endpoints listados como não prontos.

A pergunta que resolve 90% dos casos: **`kubectl get endpointslices -l kubernetes.io/service-name=<svc>` tem IPs, e eles batem com `kubectl get pods -o wide`?**

Armadilha de produção relacionada: `containerPort` no YAML é **só documentação**. Ele não abre nem restringe nada. O que vale é a porta em que o processo realmente escuta.

---

## 7. Mini-exercício de falha 🔧

Um colega fez o deploy de uma "API" (nginx, para simplificar) e diz: *"os Pods estão Running e Ready, mas ninguém consegue chamar o Service `api`"*.

```bash
kubectl apply -f manifests/01-primeiro-workload/exercicio/exercicio.yaml
kubectl get pods -n lab-01-exercicio          # tudo Running 1/1...
kubectl run -n lab-01-exercicio diag --rm -it --restart=Never --image=busybox:1.37 -- wget -qO- -T 3 http://api
```

**Sua missão:**
1. Usando o roteiro da seção 5 (sem abrir o YAML primeiro), descubra **a causa raiz**. Escreva qual comando te deu a pista.
2. Aplique a **correção mínima** (edite o arquivo e rode `kubectl apply` de novo, ou use `kubectl edit` e depois leve a correção para o arquivo).
3. Teste de novo. **Atenção:** pode haver mais de um problema. Corrigir o primeiro muda o sintoma.
4. Explique em uma frase por que nenhum desses erros gerou um Event ou um erro no `kubectl apply`.

Quando terminar (ou travar), mande a saída dos comandos no chat do projeto: eu aponto causa raiz provável, hipótese secundária e correção mínima.

<details>
<summary>💡 Dica 1 (abra só se travar por mais de 15 min)</summary>

Compare a saída destes dois comandos:

```bash
kubectl get pods -n lab-01-exercicio --show-labels
kubectl describe svc api -n lab-01-exercicio
```

Olhe as linhas `Selector:` e `Endpoints:` do describe.
</details>

<details>
<summary>💡 Dica 2 (depois de resolver o primeiro problema)</summary>

Agora o Service tem endpoints, mas a conexão é recusada. Olhe a linha `TargetPort:` do `kubectl describe svc` e compare com a porta em que o nginx escuta de verdade:

```bash
kubectl exec -n lab-01-exercicio deploy/api -- netstat -tln
```
</details>

<details>
<summary>✅ Gabarito (só depois de tentar)</summary>

1. **Causa raiz:** o `selector` do Service pede `app.kubernetes.io/component: backend`, mas os Pods têm `component: server`. O Service não seleciona nenhum Pod e o EndpointSlice fica vazio (`Endpoints: <none>`). **Correção mínima:** trocar `backend` por `server` no selector do Service.
2. **Segundo problema:** `targetPort: 8080`, mas o nginx escuta na 80. Com endpoints presentes, o tráfego chega ao Pod numa porta onde ninguém escuta → `connection refused`. **Correção mínima:** `targetPort: 80` (ou nomear a porta do container e usar o nome).
3. **Por que sem erro:** um Service com selector que não casa com nada e um targetPort sem processo são objetos **válidos** para a API. O Kubernetes valida a forma do objeto, não se ele faz sentido para a sua aplicação. Nenhum controller considera isso uma falha, então não há Event.
</details>

---

## 8. Lab local vs. decisão de produção

| Tema | Neste lab | Em produção |
|---|---|---|
| Cluster | Kind: nodes são containers na sua máquina, 1 control-plane sem HA | Gerenciado (EKS/GKE/AKS) ou kubeadm com control plane em HA (3+ nodes, etcd com backup) |
| Expor app | NodePort + `extraPortMappings`, ou `port-forward` | Service ClusterIP + Ingress ou **Gateway API**, com LoadBalancer do provedor e TLS |
| Imagem | Tag fixa (`nginx:1.28.0-alpine`) | Tag fixa **+ digest**, registry privado, scan de vulnerabilidades |
| Requests/limits | Chutes razoáveis para um nginx | Medidos com métricas reais; base para HPA e para o Scheduler não superlotar nodes |
| Disponibilidade | 3 réplicas, sem regras extras | + PodDisruptionBudget, `topologySpreadConstraints`/anti-affinity entre zonas, HPA |
| Mudanças | `kubectl apply`/`scale`/`set image` na mão | Pipeline / GitOps (Argo CD, Flux); `kubectl` manual só para leitura e debug |
| Rede entre Pods | Tudo fala com tudo | NetworkPolicies com default deny |

---

## 9. Limpeza

```bash
kubectl delete namespace lab-01 lab-01-exercicio   # remove tudo do módulo
kind delete cluster --name lab                     # remove o cluster (opcional; ele pode ficar para o Módulo 2)
```

## ✅ Checklist do módulo
- [ ] Sei explicar quem recria um Pod apagado e por que o Pod "nu" não volta
- [ ] Sei por que o `selector` do Deployment é imutável e precisa casar com o template
- [ ] Sei a diferença entre `requests` (Scheduler) e `limits` (kernel), e o que acontece ao estourar CPU vs memória
- [ ] Sei a diferença de comportamento entre readiness e liveness
- [ ] Sei verificar EndpointSlices de um Service e ligar os IPs aos Pods
- [ ] Resolvi o mini-exercício e expliquei por que não houve erro
