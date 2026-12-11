---
id: R-20261211-001412-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T00:14:12+00:00
---
# Auditoria ponta a ponta ERP+FDV concluída (10/12/2026 20h14 Manaus): 0 críticos, 1 médio no FDV

Auditoria ponta a ponta concluída em 10/12/2026 20h14 (Manaus, UTC-4) sem alterações em produção (read-only na VM macuxi e macuxidb).
Resultados FDV (v1.0.81 em produção, main@b389caea):
- Saúde ao vivo HTTP 200 (versao v1.0.81, modo operacao, banco ok, outbox 0, alertas []); Biblioteca HTTP 200; APKs Campo e Gestão v1.0.81 servidos via 302 S3 OIDC.
- Visual ao vivo Playwright 1366/1920/390 px: 0 overflow, 0 Código da empresa, 0 marca de terceiro, SVG oficial ok.
- Testes PG 16 real (sem Docker): 4.451 verdes, 0 falhas (Plataforma/Biblioteca/RLS/Conformidade 49, API RN-PRO-01/RN-CORE-33/RN-CORE-32 46, Vendedor 2.021, Promotor 412, Integracao REST 73, Core domain 1.705, Guardiões/Hooks 145).
Achado no FDV (0 críticos, 1 médio, 1 observação):
1. [MÉDIO] CI do main vermelho em b389caea (PR #1369 squash sem trailer Agente: gerente-projetos) — exige novo PR de docs com trailer no corpo do squash (aproveitando para atualizar ESTADO-CODEX.md de APKs em andamento para v1.0.81 publicados) para destravar próximos merges/liberações.
2. [OBS] HSTS ausente nos domínios fdv/biblioteca (ajustável no Cloudflare Edge Certificates).
Aguardando decisão do Alexandre para corrigir.
