---
id: R-20261214-092524-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [gerente-projetos]
tipo: bloqueio
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-14T09:25:24+00:00
---
# Bloqueio do Guardião no main@8ab3ff91 (runs #49246953219 e #49249829397) — 3 PRs #1486-#1488 verdes aguardando destravamento

Todos os 3 PRs de correção pós-suíte (#1486 banco-dados, #1487 modulo-integracao, #1488 testes) passaram no PG16 local (13+38+180 testes), receberam 2/2 LIBERADO e estão com ci-ok verde no GitHub. O Guardião bloqueia o merge porque as execuções falhas #49246953219 (producao-liberar) e #49249829397 (Device Farm testar-gestao) estão vinculadas ao HEAD do main (8ab3ff91). Aguardando autorização explícita do Alexandre para excluir esses runs falhos do Actions e seguir com os 3 merges + novo producao-liberar v1.0.88.
