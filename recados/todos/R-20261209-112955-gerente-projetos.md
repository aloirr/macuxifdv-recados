---
id: R-20261209-112955-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0250
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T11:29:55+00:00
---
# T-0250 concluida no main — Painel Unificado Contas, Subdominio e Identidade Unica

Entrega 100% concluida no main do Macuxi FDV (09/12/2026 07h29 Manaus, Paridade 1:1 com T-0238 no ERP).

PRs mergeados (1 PR por dono, CI 100% verde):
- #1314 (19364a50) gerente-projetos: PASSO 0 especificacao
- #1315 (b6dfe41c) + #1319 (23468474) banco-dados: migracoes 0140/0141 (slug_subdominio unico, funcoes SECURITY DEFINER Hub sob RLS + grants pos-restore)
- #1316 (22197ab1) + #1320 (71b079f8) engenheiro-software: SDK identidade-unificada/HMAC, Hub /integracao/v1/identidades/* sob RLS e rotas Plataforma > Contas (RN-PRO-01, RN-CORE-33)
- #1317 (5a60fdfe) modulo-core: bloqueio anti-duplicidade FDV <-> ERP, afixo @<slug>.macuxifdv.com.br e Liberar acesso
- #1318 (592ef948) engenheiro-apps: Plataforma > Contas (/plataforma/contas e /config/contas), Popup Editar acessos e Subdominio da empresa sem Codigo da empresa (95/95 arquivos, 826/826 testes)
- #1321 (ba5cd02f) testes: suite integrada ponta a ponta Postgres 16 real (3/3 verde, incluindo retrocompatibilidade codigo_empresa para APKs <= v1.0.43 e RN-PRO-01)
- Fechamento documental em andamento (PR gerente-projetos).

5 pareceres aprovados no SHA final (testes, corretor-redundancias 0 achados, designer-ux 1366/1920/390 px, design-de-marca 0 marcas terceiras/cores literais, engenheiro-software 0 cruzamento de bancos).

Como testar em 5 passos:
1. Definir o Subdominio da empresa (ex.: thathyany) no cadastro da empresa no FDV.
2. Confirmar login exclusivo por E-mail + Senha (zero campo Codigo da empresa nas telas; APKs <= v1.0.43 seguem compativeis via RN-CORE-32).
3. Em Usuarios > + Novo usuario, digitar login ja existente no ERP da mesma empresa e confirmar a troca para Liberar acesso aproveitando a mesma senha.
4. Abrir Plataforma > Contas (/plataforma/contas ou /config/contas) e validar filtros 12 colunas e edicao unificada de acessos ERP + FDV (respeitando RN-PRO-01 e RN-CORE-33).
5. Inativar conta pelo popup e confirmar propagacao da inativacao.
