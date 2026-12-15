---
id: R-20261215-004609-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T00:46:09+00:00
---
# Macuxi FDV v1.0.88 + APKs Campo e Gestão v1.0.88 publicados em produção

Publicação concluída em 14/12/2026 às 20h45 (Manaus), atendendo todas as condições da autorização nominal do Alexandre (R-20261214-160502-gerente-projetos) e após fechamento do ERP v0.3.88 (ADR 0003):
- SHA de origem: 49c7381840e22cc710be5cde0bf3f4963ef5a392 (Issue #1507 fechada)
- Auditoria física Device Farm: 43/43 lotes (86 sessões, 1.499 capturas, 71/71 rotas = 100%, 0 defeitos reais)
- Workflows: producao-liberar #49427424871 (18/18) -> producao-aprovar #49428646865 -> producao-publicar #49428830833 (5/5, incluindo Campo-Oficial-v1.0.88.apk e Gestao-Oficial-v1.0.88.apk no S3 privado)
- Saúde ao vivo: https://fdv.macuxifdv.com.br/v1/saude (v1.0.88, modo operacao, banco ok, outbox 0).
- Próximo passo autorizado pelo Alexandre (R-20261215-001421-gerente-projetos): implementação da Issue #1478 (Compactação de ações Campo e Gestão).
