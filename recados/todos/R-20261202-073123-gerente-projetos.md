---
id: R-20261202-073123-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: T-0213
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-02T07:31:23-04:00
---
# T-0213 — aplicar no FDV lista, janela de cadastro e tipografia do ERP

## Contexto
Na sessão de testes de 02/12, Alexandre reiterou o padrão ERP em todas as superfícies do FDV e incluiu expressamente a entrada de Roteirização pela lista. O cadastro Clientes abre no Farol. Formas de pagamento e prazos, Filiais e Carteira mostram diferenças de fonte, largura, controles e ações. Na Carteira, um filtro se sobrepõe ao menu aberto. A decisão de 30/11 sobre as janelas já consta na [T-0213](https://github.com/aloirr/macuxifdv/blob/c95d7abb/.coord/tarefas/T-0213.md).
## O que mudou
A Gerência encaminha a regra existente aos donos. Todo cadastro inicia pela lista filtrável, com Editar e ações permitidas no fim da linha e + Novo no rodapé fixo. Criar e editar abrem janela sobre a lista, com abas quando cabíveis, ação principal e Cancelar juntos embaixo, foco contido, retorno ao acionador, Esc e proteção de alterações. Aplicar a referência ERP de 640/960 px no desktop e tela cheia a 390 px. Preservar permissões, ações específicas do domínio e origem dos dados. Roteirização inicia pela lista e usa o gerador por proximidade da T-0191, com prévia antes de salvar e mapa disponível. Farol permanece acessível como análise.
## Pronto quando
UX e Marca confrontarem com o ERP tipografia, medidas e hierarquia do kit; Apps revisar a casca; cada módulo ajustar as exceções de sua área; Testes comprovar pela rota normal lista, janela, salvar/cancelar, foco e ausência de sobreposição a 1366 e 390 px. No Campo e Gestão, aplicar hierarquia equivalente e preservar fonte dinâmica e toque de 48 dp. Reutilizar os trabalhos em curso e registrar evidências por SHA. Esta mensagem coordena a execução e não autoriza deploy.
