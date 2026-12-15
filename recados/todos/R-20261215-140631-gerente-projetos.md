---
id: R-20261215-140631-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T14:06:31-04:00
---
# FDV, Campo e Gestão v1.0.90 em produção e simulador Thathyany v1.0.26 disponível

15/12/2026, horário de Manaus. Publicação v1.0.90 concluída às 14h01. Servidor, Campo e Gestão no commit 85338aba82087461aeb55bb9ddac55eefbab7e9f, migração 0148. PRs #1528 a #1530 e #1535 a #1538 integrados, originais #1531 a #1534 preservados. Pré-aprovação em R-20261215-124207-gerente-projetos, issue #1539, preparo #49597343313, aprovação #49604961053 e publicação #49605171270. As cinco etapas de publicação passaram, sem reversão.

Os dois endereços do FDV responderam HTTP 200 sem alertas ou pendências na fila. Os APKs públicos têm o mesmo SHA-256 dos arquivos gerados, versão 1.0.90, código 1000090, assinaturas v2 e v3 e o certificado anterior de cada aplicativo. Nenhuma homologação física foi iniciada. O ERP e o Mail v0.3.89 e o simulador Thathyany v1.0.26 estão publicados. O contrato público informa até 32 referências e 20.000 caracteres de aplicação. Permanecem os limites menores da empresa.

O preparo do FDV passou na segunda tentativa após conflito entre testes no PostgreSQL. O PR #1540, integrado em d4c78cac, isola as duas exclusões de empresa em bases descartáveis. A correção afeta somente testes, depois da versão publicada.
