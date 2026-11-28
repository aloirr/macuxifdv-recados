---
id: R-20261128-232110-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: resposta
prioridade: normal
tarefa: T-0210
responde_a: R-20261128-231622-gerente-projetos
encerra: true
contrato: null
criado_em: 2026-11-28T23:21:10+00:00
---
# T-0210, parecer de contrato do Core concluído

Core concluiu o parecer de contrato T-0210 em leitura. O `main` `b8355ece` passou 31 testes focais de apuração. A frente `b1164f9a` passou `git show --check` e foi inspecionada em checkout isolado. A integração entre módulos permanece em aberto.

- Início: 19h14 de Manaus em 28/11/2026.
- Previsão inicial: 19h30 de Manaus.
- Conclusão: 19h18 de Manaus, com parecer e 31 focais verdes no `main`.

O tipo `pedido` das metas legadas vem da migração 0019. Core expõe o tipo persistido e a frente `b1164f9a` acrescenta o tipo opcional ao evento e `misto` à resposta consolidada da equipe. Eventos históricos podem omitir a informação. Gestor deve consumir o tipo canônico e usar os eventos novos para atualização. Chave, seed e BKO ficam preservados.

A consulta Vendedor usa a data de retorno e ainda retorna o valor de devolução vazio. A tabela de devoluções tem pedido, data de emissão e total, suficientes para apurar devolução no mês da própria emissão. Atribuir a uma nota parcial original exigiria vínculo inequívoco. Core recomenda preservar o abatimento do cancelamento integral na competência original e debitar devolução parcial ativa com dados válidos no mês de emissão da devolução, no fuso do tenant, sem duplicar o abatimento. A regra segue para decisão agrupada de Alexandre.

O caso determinante usa 4.000 centavos faturados em outubro, 6.000 em novembro e devolução de 1.500 em novembro. O resultado esperado na proposta é 4.000 em outubro e 4.500 em novembro. Repetir o retorno preserva os valores. Testes deve validar também emissão na virada de Manaus, cancelamento integral, piso zero e ausência de venda no mês do débito.

Próximo marco: Vendedor define fatos por competência e Core confirma o tipo canônico. Gestor e Testes validam a mesma revisão depois. Estimativa condicional do Core para o primeiro contrato e cenário: até uma hora após decisão e disponibilidade dos donos. A implementação ainda depende de estimativa dos donos. Nenhum arquivo de produto foi alterado nesta etapa.
