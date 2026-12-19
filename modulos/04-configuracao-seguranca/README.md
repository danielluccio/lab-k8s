# Módulo 4: Configuração & segurança

> 🔜 **Ainda não escrito.** Este arquivo é o plano do módulo. O conteúdo completo segue o mesmo formato do [Módulo 1](../01-lab-local-e-primeiro-workload/README.md).

**Bloco do escopo:** 3. Configuração & segurança

## Tópicos
- ConfigMap: env vs. volume, atualização em runtime
- Secret: base64 não é criptografia, encryption at rest, limitações nativas
- ServiceAccount e token projetado
- RBAC: Role, ClusterRole, RoleBinding, ClusterRoleBinding, `kubectl auth can-i`
- SecurityContext: `runAsNonRoot`, `readOnlyRootFilesystem`, capabilities
- Pod Security Admission / Pod Security Standards (`baseline`, `restricted`)

## Mini-exercício de falha planejado
Um Pod que falha com `CreateContainerConfigError` (Secret ausente) e uma ServiceAccount recebendo `403 Forbidden` na API.

## Lab vs. produção (o que vamos contrastar)
Secrets em YAML no Git (nunca) vs. External Secrets / Sealed Secrets / SOPS e um secret manager; namespaces com PSS `restricted`.
