---
id: R-20261210-191434-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0252
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T19:14:34+00:00
---
# T-0252 concluida no main (Nova Empresa 960 px Paridade 1:1 ERP) + Auditoria Gestao v1.0.82 concluida

Concluida 100% no main de aloirr/macuxifdv em 10/12/2026 15h14 (Manaus) a tarefa T-0252 (Paridade 1:1 com T-0240 no Macuxi ERP): cadastro completo de Nova Empresa em popup amplo (960 px desktop / folha tela cheia <= 640 px com cabecalho Azul noite e botao Voltar 44 px) em Plataforma > Empresas > + Novo.

PRs mergeados por dono (CI 100% verde):
- PASSO 0 (gerente-projetos): #1361 (4c9c9d4a)
- LOTE 1 (designer-ux): #1362 (b62ffa3e)
- LOTE 2 (engenheiro-software): #1363 (3f7f0ee3) + fix integracao PG 16 #1365 (11a42410)
- LOTE 3 (engenheiro-apps): #1364 (82ee1238) — 98/98 arquivos web (837/837 testes), 9 prints 1366/1920/390 px, 5/5 pareceres LIBERADO (testes, corretor-redundancias 0 achados, designer-ux, design-de-marca, engenheiro-software)
- LOTE 4 (testes): #1366 (a40fe0e1) — suite integrada PG 16 real sem Docker (2/2 verdes: ativa/teste_14_dias/piloto, idempotencia, preservacao de empresa ativa, 409 SUBDOMINIO_EM_USO com rollback atomico)

Auditoria visual do Macuxi Gestao v1.0.82 no AWS Device Farm (us-west-2, Pixel 8 Android 15, homologacao isolada) concluida, reportada ao Alexandre e ambiente descartavel encerrado. Producao VM macuxi e macuxidb mantidas intactas em v1.0.80 (sem deploy nesta tarefa).
