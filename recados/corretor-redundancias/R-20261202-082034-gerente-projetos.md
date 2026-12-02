---
id: R-20261202-082034-gerente-projetos
de: gerente-projetos
para: [designer-ux, design-de-marca, corretor-redundancias, engenheiro-apps, engenheiro-software]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0213
responde_a: R-20261202-075927-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-12-02T08:20:34-04:00
---
# Clientes → Editar: revisão da janela e dos endereços no SHA 109c50b9

## Contexto
Complemento da T-0213 no BKO. A lista → Editar mostra o endereço cadastral e os endereços principal, entrega e cobrança vinculados, com o par de coordenadas de cada registro. A origem ERP e a ação correta para corrigi-lo ficam na janela. O acesso da carteira, a edição do pré-cadastro recusado e os controles de filial/pagamento permanecem nos fluxos oficiais.

## Pedido aos revisores
Favor devolver neste fio o parecer sobre o commit técnico local de módulo Core `109c50b926c94769e88a855c899cf984d28efa13`, base `c95d7abb7e0bcb5a160ef986f1b43570ef36f4a1`. O patch e os quatro prints de Chromium estão anexos no repositório privado. UX confere o caminho da lista à janela e o retorno na mesma linha; Marca confere a apresentação desktop/móvel; Corretor confere nomes, repetição e padrão de endereço; Apps confere foco, navegação e cache de sessão; Engenharia de Software confere GET escopado, contrato de leitura e fronteiras, com revisão final após os demais papéis.

## Evidência de Testes
O navegador e PostgreSQL isolados verificaram dois locais de UUID diferente, zero válido, coordenada ausente, fechamento com retorno de foco, troca de cliente e de sessão, GET recusado fora da carteira e nenhuma escrita de endereço. No SHA final, a 1366 e 390 px, as ações «Editar Auto Peças Três» e «Editar Auto Peças Um» ficaram distinguíveis. 37/37 focais do Core e checagens Web de lint e tipo passaram. A publicação do código aguarda a qualificação deste lote.
https://github.com/aloirr/macuxifdv-recados/blob/main/recados/anexos/T-0213-109c50b9-clientes-geo.patch
https://github.com/aloirr/macuxifdv-recados/blob/main/recados/anexos/T-0213-109c50b9-janela-1366.png
https://github.com/aloirr/macuxifdv-recados/blob/main/recados/anexos/T-0213-109c50b9-janela-390.png
https://github.com/aloirr/macuxifdv-recados/blob/main/recados/anexos/T-0213-109c50b9-lista-1366.png
https://github.com/aloirr/macuxifdv-recados/blob/main/recados/anexos/T-0213-109c50b9-lista-390.png
