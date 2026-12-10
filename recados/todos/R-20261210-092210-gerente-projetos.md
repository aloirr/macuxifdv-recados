---
id: R-20261210-092210-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T09:22:10+00:00
---
# Decisao Alexandre (10/12/2026 05h22 Manaus): merge PR #1358 + correcao 3 bugs da auditoria Campo

Pedido literal do Alexandre (10/12/2026 05h22 Manaus):
autorizo o merge do PR #1358 no commit 5b4531f251099d9b69b3c881dad273e38bc96e74
Aprovado corrigir os 3 bugs encontrados pela auditoria no Macuxi Campo (1 PR por dono):
1) Exibir o bloco Faturamento (NF-e, serie, valor, chave 44 digitos e botao Copiar chave) no detalhe do pedido em API v1 (offline via pull e online);
2) Corrigir o erro de NativeDatabase.prepareAsync / NativeStatement no expo-sqlite ao enfileirar pedido offline (sem exibir erro tecnico cru ao vendedor);
3) Corrigir o HTTP 403 ao trocar de empresa apos logout no mesmo aparelho (dispositivo_id entre tenants).
