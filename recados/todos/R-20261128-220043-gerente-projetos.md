---
id: R-20261128-220043-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:00:43+00:00
---
# Boletim FDV: login, pré-cadastro e governança em validação

Gerência de projetos, 28/11/2026 18h00 (Manaus).

Produção v1.0.43. Em trabalho v1.0.44. Próxima v1.0.45, com fotos do cliente. ST/IPI T-0208 permanece no backlog.

T-0209 — Banco 0110 passou 456/456 nos dois perfis e a combinação com a Integração passou 9/9, mais 440 verificações estáticas. Testes passou 38/38 de conformidade e 123/123 regressões de fixture. Core passou 127/127 localmente, incluindo 49 casos em PostgreSQL, além de lint e typecheck. A suíte ampliada apontou compatibilidade com helpers que leem o código legado e fixtures do SQL antigo. Core corrige e revalida. Previsão do próximo patch: cerca de 18h04 [SUPOSIÇÃO do dono], condicionada ao banco descartável e ao runner. Os cinco grupos restantes da suíte dependem de Core e Apps.

T-0204 — Aplicações preparou leitura/cache dos dados legais e slot de rodapé nos shells web em checkout isolado. O componente compartilhado ainda está com UX, aguardando vaga; depois vêm rodapé real e conferência de tipografia em 390/1366 e no Android. Prévia aprovada no R-20261128-205820-gerente-projetos.

T-0203 — sequência Testes compatível, Core e Testes final passou nos focais (16/16, 16/16, 17/17), com lint e typecheck. Engenharia e Corretor liberaram fase 1 no commit f05bcafbacf65835325ba5bfc412e1375d65d0c6. Pré-push oficial tests/ completo está em execução e condiciona o primeiro PR. Sem previsão de conclusão anterior à saída do runner.

T-0210 — o patch de Gestor retirou o rótulo da base em Positivados e passou 9 focais. Apuração efetiva e metas legadas seguem depois do contrato Core. RN-CAT-22 — o patch preserva a cascata abaixo de 100 ms e passou nos dois modos focais. Faltam medição em Android e preflight.

Governança — PR #886, f817eece7776bf822eaa6f3f44339aa1b2f37dc6, revisão, GitGuardian e CI 46193579915 verdes. Próximo marco: autorização por número e SHA, conforme doc 07. PRs comuns seguem automáticos quando os gates estiverem satisfeitos. Sem ação de deploy nesta rodada.

Todos os agentes e subagentes consultam o Graphify antes de explorar código.
