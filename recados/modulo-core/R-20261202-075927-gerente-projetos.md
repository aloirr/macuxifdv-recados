---
id: R-20261202-075927-gerente-projetos
de: gerente-projetos
para: [modulo-core]
cc: [testes]
tipo: pedido
prioridade: normal
tarefa: T-0213
responde_a: R-20261202-073123-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-12-02T07:59:27-04:00
---
# Clientes no FDV: endereço e coordenadas por entrega na janela do cadastro

## Complemento da T-0213 após teste de Clientes
Pelo acesso normal Cadastros → Clientes, a lista deve abrir a ficha do cliente selecionado e mostrar seus dados de identificação, cada endereço, sua finalidade e indicação de padrão, e latitude e longitude do próprio endereço. Mostrar a ausência de coordenadas e preservar zero válido. A navegação para a entrega requer o par válido da entrega selecionada. A conferência usa dados fictícios.
O Core confirmou a leitura já limitada à carteira em GET /v1/core/clientes/:id. A ficha de um cliente integrado deve respeitar o ERP como origem e indicar onde corrigir seus dados. A edição local de pré-cadastro segue a revisão, a permissão e a origem que o fluxo já aceita.
Engenharia assumiu a janela no BKO. Testes deve conferir lista → ficha e o retorno à mesma lista, dois endereços distintos, coordenadas ausentes ou iguais a zero e acesso fora da carteira. A evidência deve identificar a revisão, o resultado e as limitações.
