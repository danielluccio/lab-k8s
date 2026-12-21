# Módulo 5: Networking

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 4. Networking

## Tópicos
- Modelo de rede do Kubernetes e papel do CNI
- ClusterIP, NodePort, LoadBalancer, headless Service
- Endpoints vs. EndpointSlices
- CoreDNS: nomes, `search` domains, `ndots`
- Ingress vs. Gateway API (`gateway.networking.k8s.io/v1`)
- NetworkPolicies: default deny, liberar só app → PostgreSQL

## Mini-exercício de falha planejado
Uma NetworkPolicy de default deny que derruba o DNS (esqueceram de liberar a porta 53 para o CoreDNS).

## Lab vs. produção (o que vamos contrastar)
Kind sem LoadBalancer real (cloud-provider-kind/MetalLB) vs. LB do provedor; CNI que aplica NetworkPolicy (o kindnet tem suporte limitado; Calico/Cilium em produção).
