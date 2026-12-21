# Módulo 7: Observabilidade & resiliência

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 6. Observabilidade & resiliência

## Tópicos
- `startupProbe`, `readinessProbe`, `livenessProbe`: desenho correto para Django
- `requests`/`limits`, throttling de CPU, OOMKilled
- QoS classes (Guaranteed, Burstable, BestEffort) e ordem de eviction
- PodDisruptionBudget e `kubectl drain`
- HPA com metrics-server (e quando usar KEDA)
- Eventos, logs, `kubectl top`

## Mini-exercício de falha planejado
Forçar `OOMKilled` com limite de memória baixo e uma liveness agressiva que gera `CrashLoopBackOff` em boot lento.

## Lab vs. produção (o que vamos contrastar)
metrics-server no Kind vs. Prometheus/Grafana, logs centralizados e alertas; HPA/KEDA + PDB + topology spread em produção.
