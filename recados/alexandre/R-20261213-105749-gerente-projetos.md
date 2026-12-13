---
id: R-20261213-105749-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-13T10:57:49+00:00
---
# Auditoria 12/12/2026: 8/8 PRs do Macuxi FDV (#1428 a #1435) mesclados no main (c16bd3ef)

Execução cancelada #49058110562 excluída conforme autorização de 13/12/2026 06h18 Manaus. Todos os 8 PRs de correção P0/P1 da auditoria de 12/12/2026 foram mesclados por squash no main de aloirr/macuxifdv (13/12/2026 06h57 Manaus), com Guardiões ativos, CI verde e revisão independente LIBERADO:
- #1428 (banco-dados): revogação de sessões ao inativar empresa (P0 2A-01 BD)
- #1432 (modulo-core): revogação de sessões na API + política de senha + isolamento (P0 2A-01, P1 2A-04, 1D-01)
- #1429 (modulo-vendedor): elimina duplicidade de desconto/acréscimo de cabeçalho nos itens (P0 2B-00)
- #1431 (modulo-catalogo): cache vitrine/hierarquia/filtros, similares por carteira, single-flight, reuso local C9 e inativos (P0 A-2C-01, P1 A-2C-02..05)
- #1433 (modulo-integracao): integridade forma/prazo, cliente_external_id no pré-cadastro, bloqueio forma duplicada e tela Integração sem marca de terceiros (P1 2B-01, 2B-04, 1D-03, ACH-3B-03)
- #1430 (designer-ux): popup mobile abaixo do cabeçalho 64px, foco/teclado e zero overflow em 390px (P1 ACH-3B-05, UX-3C-03, ACH-3B-04)
- #1434 (engenheiro-apps): paridade SMTP, barra fixa/overflow 390px e bloqueio de pedido offline duplicado (P1 ACH-3B-07/08/04, 1A-01)
- #1435 (engenheiro-software): fail-closed na identidade de sessão, corte 429/5xx no polling e validação numérica (P0 2A-05, P1 2B-03, 1D-02)

Próximo passo (ordem ADR 0003): ERP v0.3.87 primeiro; producao-liberar v1.0.87 do FDV aguarda autorização específica do Alexandre.
