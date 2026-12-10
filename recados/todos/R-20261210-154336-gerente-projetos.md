---
id: R-20261210-154336-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T15:43:36+00:00
---
# T-0252: Aprovada paridade 1:1 do cadastro completo de Nova Empresa em popup amplo 960 px (FDV + ERP)

Decisão literal do Alexandre (10/12/2026 11:42 Manaus, UTC-4) — T-0240 (Macuxi ERP) e T-0252 (Macuxi FDV):

"Aprovo a simulação do cadastro completo de Nova Empresa em popup amplo (960 px no desktop e folha tela cheia <= 640 px com cabeçalho Azul noite e botão "← Voltar" 44 px) em Plataforma › Empresas › + Novo no Macuxi ERP, com paridade 1:1 no Macuxi FDV."

Escopo aprovado (respeitando 1 PR por dono em .coord/donos.json, MENOS É MAIS, Botões sempre embaixo e juntos, Popup sobre a origem, Graphify antes de ler código e Postgres local sem Docker):
1. Substituir o formulário legado de 3 campos em Plataforma › Empresas › + Novo no ERP por popup amplo de 960 px em 3 etapas (Dados e Endereço com Receita/CEP/IE Isento/Subdomínio sem campo manual "Código do FDV", Plano e Licenças consumindo plataforma.plano sem jargão BKO, e Administrador opcional com sufixo @<subdominio>.macuxifdv.com.br, senha global 8+ letras+caractere especial, troca no 1º acesso e opção de caixa postal em Plataforma › E-mail).
2. Estender/unificar POST /v1/plataforma/empresas-com-plano de forma atômica e idempotente (tenant + dados fiscais + filial matriz emissora com endereço/IBGE + subdomínio + plano/licenças + 1º administrador + caixa postal opcional, sem trocar a empresa ativa do operador).
3. Paridade 1:1 em JanelaNovaEmpresa no Macuxi FDV (960 px desktop / <= 640 px folha tela cheia Azul noite + ← Voltar 44 px, sem código manual da empresa no login, sem jargão BKO, barra única no rodapé: Continuar/Criar empresa à esquerda; Etapa anterior e Cancelar à direita).
4. Testes sem Docker (unitários + integração banco + lint + typecheck + coord.mjs verificar), evidências em 1366/1920/390 px e pareceres LIBERADO de corretor-redundancias (0 achados), designer-ux, design-de-marca e engenheiro-software antes do squash merge (sem publicar em produção nesta tarefa).
