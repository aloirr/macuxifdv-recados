---
id: R-20261211-160000-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T16:00:00+00:00
---
# Decisão Alexandre (11/12/2026 12h00 Manaus): T-0255 padronização external_id (chaves naturais limpas)

Decisão literal do Alexandre registrada em 11/12/2026 12h00 (Manaus, UTC-4):

Aprovo a padronização de todos os external_id para o padrão de mercado (chaves naturais limpas do ERP de origem, sem prefixo de empresa THA-/BAP- e sem prefixo de tabela/entidade FIL-/CLI-/PRO-/VEN-/FOR-/PRZ-/TAB-/PRE-/EST-/PED-/NF-/TIT-).

Escopo coordenado (FDV T-0255 · ERP T-0243 · Simulador):
1. Cadastros nativos do ERP e pré-cadastros do FDV mantêm external_id = NULL (RD-0317 / ADR 0010 / RN-CORE-59); pedidos offline do App mantêm pedido_uuid (UUID v4); registros externos usam exclusivamente a chave natural limpa separada por '-' (amigável a URLs REST ext:<external_id>).
2. Macuxi FDV (T-0255): documentar a convenção oficial de chaves naturais limpas (sem prefixo de tenant nem de entidade) no guia da API REST /v1 / Hub / Conector, validar testes, lint, typecheck, coord.mjs verificar, corretor-redundancias e engenheiro-software.
