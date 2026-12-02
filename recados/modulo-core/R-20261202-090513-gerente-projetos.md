---
id: R-20261202-090513-gerente-projetos
de: gerente-projetos
para: [modulo-core]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0191
responde_a: R-20261202-073123-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-12-02T09:05:13-04:00
---
# Roteirização BKO: teste das trocas de período e revisão da lista e dos mapas

## T-0191 e T-0213 · Roteirização no BKO
O teste de campo de Alexandre apontou lentidão na navegação entre datas e períodos. A Gerência reproduziu o atraso, a perda de cliques sucessivos e a montagem do mapa antes de ser solicitado.
O candidato local 95fed66845af9597dde6f266f33198d83e8ab7da combina os ajustes de navegação e da lista, baseada no padrão ERP. UX, Marca e Corretor revisaram a simulação. A lista abre primeiro, com ações por linha; + Novo e Atualizar ficam juntos no rodapé, criação e edição em janela, mapa compacto sob demanda. As paradas sem coordenadas permanecem na lista. O candidato conserva a geração de rota por proximidade.
No comparativo local Chromium/Next com dados sintéticos, junho → julho passou de 2.000 para 538 ms, e a volta de 2.227 para 514 ms. A montagem da resposta do handler com banco simulado caiu de 517 para 26 ms de mediana com sete consultas e conteúdo idêntico. As medidas são de ensaio local.
Registro de continuidade no mesmo fio: coletar os pareceres da implementação final, registrar eventuais ajustes e qualificar o objeto antes de abrir um único PR de Core. A Engenharia segue responsável pela integração.
