---
id: R-20261204-102452-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T10:24:52+00:00
---
# Decisão do Alexandre (04/12/2026 06h24): Macuxi FDV como API REST completa + consumidor da API REST do Macuxi ERP

Decisão do Alexandre (chat de 04/12/2026 às 06h24, horário de Manaus), texto literal:

> Decisão de produto e arquitetura — Macuxi FDV como API REST completa (venda independente) + consumidor da API REST do Macuxi ERP:
>
> 1. Manter e evoluir a API REST própria do Macuxi FDV (FDV gera a chave) — obrigatório
> - O Macuxi FDV continuará sendo vendido separadamente para clientes que usam ERPs de terceiros (WinThor, Protheus, Sankhya, ERPs locais via Conector etc.).
> - Portanto, o FDV DEVE manter a capacidade de gerar suas próprias Chaves de API.
> - Alinhar a API do FDV (/integracao/v1 ou /v1) ao mesmo padrão REST de fato definido para o ecossistema:
>   - Endpoints REST por recurso (GET paginado/delta, POST/PUT/PATCH unitário e operações em lote para alto volume), idempotência, controle de escopos/endpoints por chave e documentação OpenAPI 3.1;
>   - Tela de configuração de API sem redundância (Nome do software obrigatório como título, Código, Chave gerada pelo FDV e Endpoints/Permissões liberados — sem campo "Sentido");
>   - Manter compatibilidade com o Hub atual (/integracao/v1) e com os Conectores já instalados em clientes (expand → migrate → contract).
>
> 2. Novo modo: Macuxi FDV consumindo a API REST do Macuxi ERP (chave gerada no ERP)
> - Quando a empresa usa o ecossistema Macuxi (Macuxi ERP + Macuxi FDV), o Macuxi ERP é o centro e quem gera a Chave de API.
> - Implementar no FDV o modo consumidor da API REST do Macuxi ERP:
>   - Configuração na empresa: URL/ambiente do Macuxi ERP, código e a Chave de API gerada no Macuxi ERP (guardada cifrada, nunca em log ou tela);
>   - O worker do FDV consome os endpoints REST do Macuxi ERP (GET com cursor delta e/ou recebimento de webhooks do ERP) para sincronizar cadastros, preços, estoque, títulos e notas fiscais, alimentando o mesmo pipeline interno de validação e idempotência do FDV (sem duplicar regras de negócio);
>   - O FDV envia pedidos aprovados e pré-cadastros via POST nos endpoints REST do Macuxi ERP e acompanha retorno/status/faturamento via GET/webhook.
>
> 3. Tela de Integração no FDV (clara e sem redundância)
> - Permitir escolher claramente o modo de integração da empresa:
>   1. "API REST do Macuxi FDV (FDV gera a chave)" — para Conector e ERPs de terceiros;
>   2. "Conectar ao Macuxi ERP (usa chave gerada no ERP)" — modo consumidor nativo.
> - Garantir proteção contra duplicidade na mesma empresa durante a virada do modo antigo (ERP empurrando para o Hub do FDV) para o novo modo (FDV consumindo a API REST do ERP).
>
> Entregáveis esperados antes de codar:
> 1. Aguardar/referenciar a ADR oficial da API REST do Macuxi ERP (aloirr/macuxierp) para garantir 100% de aderência ao contrato.
> 2. ADR do módulo de integração do FDV cobrindo: evolução REST + OpenAPI da API própria do FDV, novo consumidor da API REST do Macuxi ERP, webhooks/cursor delta e roteiro de virada segura por empresa.
> 3. Simulação das telas (desktop e mobile) validada por designer-ux, design-de-marca e corretor-redundancias para minha aprovação antes de implementar.

Ação imediata da gerência:
- Nenhum código desta mudança será iniciado antes da aprovação do Alexandre.
- Aguardando a consolidação r2 da ADR 0027 do Macuxi ERP (em finalização agora) para gerar imediatamente: (1) ADR oficial do módulo de integração do FDV 100% aderente à ADR 0027; (2) Simulação visual desktop (1366/1920) e mobile (390) validada por designer-ux, design-de-marca e corretor-redundancias.
