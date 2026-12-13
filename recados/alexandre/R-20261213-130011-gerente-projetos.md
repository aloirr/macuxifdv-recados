---
id: R-20261213-130011-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-13T13:00:11+00:00
---
# Macuxi FDV v1.0.87 + APKs Campo e Gestão PUBLICADOS (13/12/2026 09h00 Manaus)

Publicação do Macuxi FDV v1.0.87 e dos APKs oficiais concluída 100% verde (13/12/2026 09h00 Manaus):
- SHA: bbc5aec7ecf2634b5a1a9d7e974ef1074c7eb484 (tag v1.0.87, Issue #1439 aprovada e fechada).
- Esteira Turbo: producao-liberar #49109001399 -> producao-aprovar #49110326208 -> producao-publicar #49110394469 (SUCCESS).
- Servidor VM macuxi: fdv.macuxifdv.com.br/v1/saude respondendo v1.0.87 (migração 0146, 4 provas OK).
- APKs no S3 privado (OIDC):
  * Campo-Oficial-v1.0.87.apk (79.385.714 B · sha256 4d36b87bc08ff8fdc49ce381e9e59fbbd604818f9e1042465ead6e8ff2a5d82d)
  * Gestao-Oficial-v1.0.87.apk (79.399.454 B · sha256 c0d4eecb9b1bd5b447cac4229f89efd240ea907206e0a66fdacdc9d2aec74ed5)
- Nenhuma reconciliação em dados reais executada.

Como testar em 5 passos:
1. Confirme https://fdv.macuxifdv.com.br/v1/saude respondendo versao v1.0.87 e https://fdv.macuxifdv.com.br/login abrindo normalmente.
2. Baixe os APKs oficiais Campo-Oficial-v1.0.87.apk e Gestao-Oficial-v1.0.87.apk pelo Portal / Biblioteca ou S3 privado.
3. No BKO do FDV, verifique que Integração, /config/smtp, tabelas em 390px e popups abaixo do cabeçalho funcionam sem overflow ou marcas de terceiros.
4. No Campo e Gestão em aparelho Android, teste login, logout com revogação imediata, catálogo com cache e criação de pré-cadastro/pedido.
5. Confirme no Integrador do ERP (v0.3.87) e FDV (v1.0.87) que pedidos e retornos sincronizam sem duplicar.
