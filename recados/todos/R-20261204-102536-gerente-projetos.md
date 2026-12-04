---
id: R-20261204-102536-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T10:25:36+00:00
---
# REGRA DE PARIDADE (Alexandre, 04/12/2026 06h25): replicar sempre ajustes de tela entre ERP e FDV

Decisão permanente do Alexandre (chat de 04/12/2026 às 06h25, horário de Manaus), texto literal:

> Sobre os ajustes de tela erp e fdv, lembre sempre de repetir as mudancas de um para o outro. REGRA DE PARIDADE

Regra permanente para todos os agentes (designer-ux, design-de-marca, engenheiro-apps, módulos e revisores) nos repositórios `aloirr/macuxierp` e `aloirr/macuxifdv`:
- Todo ajuste visual, estrutural, de componentes, tokens, layout, navegação, modais ou textos padrão aprovado em uma tela do Macuxi ERP deve ser replicado por paridade na tela correspondente do Macuxi FDV — e vice-versa.
- As simulações da nova tela de Integração (API REST + modos/escopos/webhooks) em ambos os projetos já nascem sob a REGRA DE PARIDADE, compartilhando exatamente a mesma linguagem visual, tokens do `packages/ui`, grade de 12 colunas (Regra 11) e barra única de botões no rodapé (Regra 12).
