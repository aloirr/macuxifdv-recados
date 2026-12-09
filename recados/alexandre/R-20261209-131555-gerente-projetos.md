---
id: R-20261209-131555-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T13:15:55+00:00
---
# T-0251 concluida no main (Biblioteca de Conhecimento + Botao ? + Suporte Tecnico)

Entrega concluida em 09/12/2026 09h15 (Manaus, UTC-4) no main do Macuxi FDV (Paridade 1:1 com T-0239 no ERP).

PRs mergeados (1 PR/dono, CI 100% verde):
- PASSO 0 (gerente-projetos): #1323 (3a031242)
- Lote 1 (banco-dados): #1324 (252ff73a, migracao 0142), #1326 (219f25a7, funcoes-sa.ts), #1328 (4d1febdb, 0143 T-0091) e #1330 (708a30e0, 0144 manuais sem terceiros + suporte_identidade_sessao; 22/22 testes DB PG 16)
- Lote 2 (engenheiro-software): #1325 (6dfb78a6, SDK/API/scripts Caminho 2) e #1331 (093ca254, consulta_equipe RN-BIB-01/02, suporte autoritativo via banco e falha fechada JWT 503)
- Lote 3 (engenheiro-apps): #1327 (3bbeda21, Host biblioteca.macuxifdv.com.br, /biblioteca/entrar, /biblioteca, BotaoAjuda, /suporte), #1332 (6c6e4bff, /suporte em AppShell, F13 <= 640 px exatos, focus trap, links inline, px-5 py-5, 100% tokens) e #1334 (682bd9e5, SRC_LOGO_NEGATIVO_HORIZONTAL + gap-5 no cabecalho standalone de /suporte)
- Lote 4 (testes): #1329 (c33acf9e) e #1333 (121dac80) — 44/44 testes verdes no Postgres 16 real (vendedor 403/zero vazamento, Analista consulta_equipe 17 manuais sem marcas de terceiros, Portal sem email no corpo, conformidade T-0091)
- Fechamento (gerente-projetos): #1335

5/5 pareceres LIBERADO no SHA final 682bd9e5: testes, corretor-redundancias (0 achados), designer-ux, design-de-marca e engenheiro-software (0 bloqueios).

Como testar em 5 passos:
1. Entre no Macuxi FDV (BKO ou Plataforma) e clique no botao (?) ao lado do seu perfil no canto superior direito.
2. Confira as 2 opcoes: Biblioteca de Conhecimento (https://biblioteca.macuxifdv.com.br) e Acionar suporte tecnico (/suporte).
3. Em https://biblioteca.macuxifdv.com.br/entrar, entre apenas com E-mail e Senha (sem Codigo da empresa) — teste com vendedor (ve 11 manuais Sistemas, 403 no Tecnico) e com analista/admin/superadmin (ve 17 manuais com Tecnico em ordem alfabetica).
4. Faca uma pergunta em linguagem natural na barra superior, abra um manual em popup (desktop e <= 640 px) e teste Copiar link e Fechar.
5. Abra /suporte pelo botao (?), confira os dados do Solicitante ja preenchidos automaticamente, preencha Assunto e Descricao, clique em Enviar chamado e confirme o protocolo SUP-... e o e-mail enviado para suporte@macuxifdv.com.br.
