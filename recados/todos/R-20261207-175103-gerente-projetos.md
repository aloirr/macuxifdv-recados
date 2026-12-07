---
id: R-20261207-175103-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-07T17:51:03+00:00
---
# Incidente ativacao banco apos copia 100% FDV

Pedido literal do Alexandre (07/12/2026 13:51 Manaus): "erro ao clicar em ativar o banco, apos concluir 100% do copiar banco no macuxifdv. verifique o que pode ter ocorrido. apos o erro apareceu essa segunda tela. e quando cliquei em confirmar e salvar deu essa mensagem" (prints: Algo deu errado + Ja existe uma operacao de banco ou deploy em andamento na VM). Causa raiz confirmada: verboAtivar reinicia o container macuxi-api durante a chamada HTTP sincrona, derrubando a resposta com 502 enquanto o dbctl conclui a ativacao dentro do lock da VM.
