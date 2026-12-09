---
id: R-20261209-133523-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T13:35:23+00:00
---
# Merges de governança #1674 (ERP) e #1336 (FDV) concluídos — iniciando Esteira Turbo v0.3.78 / v1.0.78

Data/hora (Manaus): 09/12/2026 09:35

Decisão literal do Alexandre:
- autorizo o merge do PR #1674 no commit c9d6073d60a22a2b4bbce22bc3dbe26785b281d1
- autorizo o merge do PR #1336 no commit bce5100a1ceff0889518b4968d08d56e84954fb0
- PROD_HOST, PROD_USER e PROD_SSH_KEY do environment PRODUCAO (ERP e FDV) já apontam para a VM macuxi; publicar via Esteira Turbo (sem aws login).

Merges executados:
- Macuxi ERP PR #1674 -> main@04c5a383dd94143cf55e58f9d5beb98bc81d37af
- Macuxi FDV PR #1336 -> main@c421ce4f73262852738b2289b572aea0f7fa5f00

Próximo passo: disparar producao-liberar.yml para v0.3.78 (ERP) e v1.0.78 (FDV) assim que o CI do push ao main fechar verde.
