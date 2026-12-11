---
id: R-20261211-175006-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0256
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T17:50:06+00:00
---
# Decisão Alexandre (11/12/2026 13h39 Manaus): T-0256 fim de login em Desktop no Codex (guardiao-exec Node puro)

Decisão literal do Alexandre em 11/12/2026 13h39 (Manaus, UTC-4):

"Nao estou entendendo porque o Codex fica pedindo esses logins, se ja tenho o aws com secret github e etc"
"ajuste o que for preciso para nao ter esse trabalho de ficar logando em desktop nele"

O que fica decidido e ajustado (FDV T-0256 · ERP T-0244):
1. Fica CANCELADO e PROIBIDO qualquer login manual no Desktop compartilhado ("Assumir controle"), Device Auth da OpenAI, `codex login` ou execução de um `codex` CLI aninhado (`work/gerencia-reautenticacao/*`, `hooks/list`, sondas `--help`) dentro do container da nuvem (encerra a espera do recado R-20261211-120804-gerente-projetos).
2. A sessão da nuvem usa exclusivamente o próprio Bash nativo do container (que já possui `gh` autenticado por `GH_TOKEN` e aciona a AWS via GitHub Actions OIDC).
3. Para manter 100% da proteção do Guardião (`.claude/hooks/guarda-bash.mjs` `PreToolUse` + `PostToolUse`) em hosts de nuvem que não disparam `.claude/settings.json` sozinhos, entra `scripts/ci/guardiao-exec.mjs` (Node puro, zero login OpenAI, zero Desktop compartilhado): `node scripts/ci/guardiao-exec.mjs -- <comando>`.
