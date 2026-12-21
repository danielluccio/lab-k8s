# Módulo 6: Storage & estado

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 5. Storage & estado

## Tópicos
- Volumes efêmeros (`emptyDir`) vs. persistentes
- PV, PVC, binding e `reclaimPolicy`
- StorageClass, provisionamento dinâmico, CSI
- `accessModes`: o que `ReadWriteOnce` realmente significa (por node, não por Pod)
- `fsGroup` e permissões de volume
- PostgreSQL em StatefulSet

## Mini-exercício de falha planejado
Um PVC preso em `Pending` (StorageClass inexistente) e um Pod de PostgreSQL que não sobe por permissão no volume.

## Lab vs. produção (o que vamos contrastar)
`local-path` do Kind (dados no container do node) vs. discos de rede com snapshot e backup; banco gerenciado (RDS/Cloud SQL) vs. operador no cluster.
