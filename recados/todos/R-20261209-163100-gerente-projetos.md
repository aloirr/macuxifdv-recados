---
id: R-20261209-163100-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T16:31:00+00:00
---
# Macuxi FDV v1.0.78 liberada para aprovação (Issue #1345 — Esteira Turbo 100% verde)

Em 09/12/2026 12h31 (Manaus):
- PRs #1343 (banco-dados, 0140 preserve updated_at) e #1344 (testes, senha global + modal APP-UI-02) mergeados no main (f086be42a94f30c6bae71ca48e5772616cfa90a1).
- producao-liberar.yml (run 48348034978) concluído 100% verde: suíte completa (6 shards pacotes + 3 shards integração) + pacote offline .tar.zst no S3 staging (OIDC AWS OK).
- Issue aberta para aprovação do Alexandre: https://github.com/aloirr/macuxifdv/issues/1345 (comentar 'aprovado v1.0.78' para promover S3 e publicar na VM macuxi sem rebuild).
