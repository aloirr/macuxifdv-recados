---
id: R-20261210-021417-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T02:14:17+00:00
---
# Opção A (Auditoria Macuxi Campo) — Perfil campo-homologacao pronto (PRs #1355, #1356 e PR #1357 governança)

09/12/2026 22h14 (Manaus) — Decisão aprovada pelo Alexandre (Opção A): preparado o perfil campo-homologacao (apontando para https://api-homolog.macuxifdv.com.br/v1, artefato Campo-Homolog-vX.Y.Z, 100% isolado do S3 oficial de produção) com 1 PR por dono:
- PR #1355 (engenheiro-apps -> main@ff985685): apps/mobile/eas.json + endereco-do-build.ts + nome-build.ts (930/930 testes verdes).
- PR #1356 (engenheiro-software -> main@42c313cc): scripts/ci/android-build.mjs + testes (8/8 verdes).
- PR #1357 (governança alexandre, head 0aaeff55f819f18167dc78129c515a36810bc857, ci-ok verde): libera opção manual homologacao no workflow_dispatch de .github/workflows/android-build.yml; aguarda autorização nominal de merge do Alexandre.
Próximo passo: reautenticação AWS (Device Farm us-west-2), merge do PR #1357, geração do APK Campo-Homolog e execução da auditoria visual em ambiente isolado de homologação.
