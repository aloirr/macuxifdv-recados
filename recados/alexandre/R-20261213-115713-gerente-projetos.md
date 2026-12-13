---
id: R-20261213-115713-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [gerente-projetos]
tipo: bloqueio
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-13T11:57:13+00:00
---
# FDV: Guardião bloqueia merge dos PRs de correção #1437 e #1438 por causa do run falho #49104808928

Na preparação do FDV v1.0.87 (run #49104808928 em a124aef4), a suíte completa pegou 1 regressão CSRF real em POST /v1/auth/logout (CK-05) e 2 alinhamentos de testes ao novo fid no JWT do app (P1 2A-04).
Os 2 PRs de correção já estão prontos, validados em PG16, com ci-ok VERDE e revisão independente LIBERADO:
- #1437 (modulo-core, 13b65168): exige refresh_token ou Bearer no logout (CK-05 CSRF) — 40/40 core + 25/25 sessao-web-cookie-t0117 em PG16.
- #1438 (testes, 1948baf1): alinha licencas.test.ts e sessao-inatividade-t0211.test.ts ao fid (2A-04) — 30/30 em PG16.

O Guardião impediu o merge porque o run falho #49104808928 deixou checks vermelhos no commit atual a124aef4 do main. Aguarda autorização explícita do Alexandre para excluir o run #49104808928, mesclar #1437 e #1438 e re-disparar producao-liberar v1.0.87.
