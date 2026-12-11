---
id: R-20261211-160352-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T16:03:52+00:00
---
# T-0254 concluída no main: campos obrigatórios destacados e Plataforma › E-mail unificado

T-0254 concluída 100% no main do Macuxi FDV (Paridade 1:1 com T-0242 no ERP), em 11/12/2026 12h03 (Manaus).

PRs mergeados (1 PR por dono, CI 100% verde):
- #1385 (9b639ef1, design-de-marca): tokens #FFF8EB fundo, #A47838 borda e * em #A8261B em docs/marca/{decisoes,manual}.md.
- #1386 (fa6686e0, designer-ux): @macuxi/ui (MARCA.campoObrigatorioFundo/Borda, CAMPO_OBRIGATORIO, AsteriscoObrigatorio, CampoFormulario, CampoSenha).
- #1387 (f529f3a5, engenheiro-apps, head 3481f297): destaque global em todos os cadastros/popups/autenticação/configurações (regra global fora de @layer base; opcionais, filtros e campos somente leitura neutros) + unificação Plataforma › E-mail (/config/email) com 4 abas (incluindo Servidor SMTP), redirect /config/smtp -> /config/email?aba=smtp, helper puro portal-email-aba.ts e zero cruzamento de bancos. Validado com 99/99 arquivos (844/844 testes), typecheck, lint, next build (39/39 rotas), coord.mjs verificar (25/25 OK) e 4/4 pareceres LIBERADO (corretor-redundancias 0 achados, design-de-marca, designer-ux, engenheiro-software).
- #1388 (8244be2b, gerente-projetos): .coord/tarefas/T-0254.md, .coord/quadro.md e docs/status/ESTADO-CODEX.md atualizados.

Como testar em 5 passos (após publicação na VM macuxi):
1. Abra qualquer cadastro ou popup (Nova Empresa, Dados cadastrais, Usuários, Banco de Dados, Assistente IA ou Suporte): confirme campos obrigatórios com fundo #FFF8EB, borda #A47838 e asterisco * em #A8261B ao lado do rótulo.
2. Confira campos opcionais, barras de filtro e bloco Servidor atual (somente leitura): permanecem brancos (#FFFFFF) e sem asterisco.
3. No menu Plataforma, confirme a remoção do item separado E-mail (SMTP) e a presença de um único item E-mail.
4. Abra Plataforma › E-mail (/config/email) e navegue pelas 4 abas (Contas e caixas · Domínio e DNS · Servidor SMTP · Entregas), validando os 2 KPIs e os 5 campos obrigatórios destacados em Servidor SMTP.
5. Acesse diretamente /config/smtp e confirme o redirecionamento automático para /config/email?aba=smtp.

Produção VM macuxi mantida intacta em v1.0.82 + APKs v1.0.82 (aguardando autorização para Esteira Turbo v1.0.83).
