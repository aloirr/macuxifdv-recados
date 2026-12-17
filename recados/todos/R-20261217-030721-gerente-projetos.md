---
id: R-20261217-030721-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-17T03:07:21+00:00
---
# Regras Fixas 16/12/2026 e execução unificada FDV v1.0.93

Registro oficial das Regras Fixas 19 e 20 (16/12/2026) e do lote unificado em execução pela gerência:

1. **Regra Fixa 19 — Execução e Retomada sem Retrabalho (16/12/2026):** antes de começar ou retomar (inclusive pós-compactação), ler o último registro, comparar código/PRs/runs/versão publicada e retomar pelo ID sem repetir trabalho já validado; manter registro único atualizado; paralelizar etapas e revisões independentes; repetir verificação só com motivo e escopo registrados.
2. **Regra Fixa 20 — Entrega somente em Produção Verificada (16/12/2026):** uma correção somente será considerada entregue quando estiver publicada, disponível para uso e com funcionamento verificado em produção (implementação → testes locais → revisões independentes → PRs → CI/Guardiões verdes → merge → preparo de versão → publicação/deploy → verificação da versão publicada → comprovação do funcionamento em produção; nunca encerrar só porque entrou no `main`; não pedir de novo autorizações já concedidas; sem testes físicos salvo pedido expresso).
3. **Execução unificada FDV v1.0.93:** PRs `#1554` (CI verde), `#1555`, `#1556`, `#1557` + complemento local `modulo-core` (obrigatoriedade de `Número *` em `/empresa/dados`, validado localmente apenas em `modules/core`), aguardando desbloqueio de billing lock do GitHub Actions para CI/merges/deploy sequencial na VM `macuxi` (após ERP `v0.3.91`, ADR 0003). Runs `#49959566186`, `#49959572334` e `#49959577631` preservados em `run_attempt = 1`.
