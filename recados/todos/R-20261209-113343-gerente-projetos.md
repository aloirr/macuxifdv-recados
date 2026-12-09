---
id: R-20261209-113343-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0251
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T11:33:43+00:00
---
# T-0251 iniciada — Biblioteca de Conhecimento (biblioteca.macuxifdv.com.br) + Botao (?) + Suporte Tecnico

Inicio da T-0251 no Macuxi FDV (Paridade 1:1 com T-0239 no Macuxi ERP), em 09/12/2026 07h34 (Manaus, UTC-4).

Escopo aprovado pelo Alexandre:
1. Fonte unica da Biblioteca em aloirr/macuxifdv (roteamento Host biblioteca.macuxifdv.com.br em apps/web + rotas /v1/biblioteca/* em apps/api + banco PG 16 + pgvector 0.8.6 + FTS pt-BR/unaccent/pg_trgm).
2. Autenticacao sem Codigo da empresa (apenas E-mail + Senha e Esqueci a senha 72h), RN-BIB-01 (todo o Time ativo entra na Biblioteca, mantendo RN-CORE-33 no BKO/Plataforma) e RN-BIB-02 (Sistemas para todos; Tecnico restrito a analista/admin/superadmin com filtro SQL/API antes de listar/ranquear/sintetizar e 403 direto).
3. Menus em ordem alfabetica (Sistemas: Todos, E-mail, ERP, FDV - 11 manuais sem jargao; Tecnico: Configuracao de APIs, Dados sobre sistemas, Instalacao e 1o acesso, Troca de banco de dados, Troca de e-mail, Troca de VM), busca em linguagem natural com resposta sintetizada, grade MENOS E MAIS e leitura em popup.
4. Botao (?) ao lado do perfil do usuario (Paridade 1:1 FDV e ERP) com dropdown: "Biblioteca de Conhecimento" e "Acionar suporte tecnico".
5. Pagina /suporte com formulario de Suporte Tecnico pre-preenchido automaticamente com dados cadastrais do usuario logado e da empresa, enviando e-mail interno para suporte@macuxifdv.com.br.
6. Caminho 2 offline sem GitHub na VM (empacotar-versao.sh / instalar-pacote.sh e roteamento biblioteca.macuxifdv.com.br).

1 PR por dono conforme .coord/donos.json.
