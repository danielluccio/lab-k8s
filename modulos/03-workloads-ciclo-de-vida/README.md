# Módulo 3: Workloads & ciclo de vida

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 2. Workloads & ciclo de vida

## Tópicos
- ReplicaSet em detalhe, estratégias de Deployment (RollingUpdate vs Recreate)
- StatefulSet: identidade estável, ordem, `volumeClaimTemplates`
- DaemonSet: um Pod por node (logs, agentes)
- Job e CronJob: `restartPolicy: OnFailure/Never`, `backoffLimit`, `concurrencyPolicy`
- initContainers (ex.: esperar o PostgreSQL, rodar `migrate` do Django)
- Graceful shutdown: `SIGTERM`, `terminationGracePeriodSeconds`, `preStop`, saída dos endpoints

## Mini-exercício de falha planejado
Um worker que ignora `SIGTERM` e perde tarefas no rollout; e um CronJob que acumula execuções simultâneas.

## Lab vs. produção (o que vamos contrastar)
Migrations em initContainer (lab) vs. Job dedicado e controlado no pipeline (produção); PDB para workers.
