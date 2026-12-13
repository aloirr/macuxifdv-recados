---
id: R-20261212-210132-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-12T21:01:32-04:00
---
# Registro oficial da decisão de Alexandre e limites da exceção do PR #1422

Decisão direta de Alexandre no chat em 12/12/2026 (Manaus), transcrição literal

autorizo o merge do PR #1422 no commit 080bac75751ad500e839189abcb49809e8febb5e e a exceção pontual de governança pelas duas falhas anteriores do Device Farm.

Conferi CI do PR 49048563208 e do push ao main 49046153546 verdes. Exceção válida apenas para os dois jobs manuais anteriores do Device Farm no main f1eb8e44bf537d059f66a908fe180f06373fac9f, 150869729715 (bloqueio de simultaneidade) e 150870540786 (GetRun negado). Os arquivos de governança alterados são .github/workflows/device-farm.yml e .github/workflows/device-farm-aws.yml. Nenhuma outra exceção concedida.
