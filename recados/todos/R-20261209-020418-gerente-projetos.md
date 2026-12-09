---
id: R-20261209-020418-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T02:04:18+00:00
---
# Consolidação 08/12 22h05: v1.0.77-prod + senha 8+ + blindagem enxuta

Produção VM macuxi atualizada para v1.0.77-prod (pacote offline salvo em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/SHA256SUMS-v77), mantendo banco macuxidb, Resend SMTP, Cloudflare Tunnel e Amazon S3 (MACUXI_ARQUIVOS_DRIVER=s3) intactos. Regra global de senha (mínimo 8 caracteres, letras e especial) mergeada em #1294, #1297, #1298 e #1299. Blindagem enxuta sem duplicação em AGENTS.md/CLAUDE.md (com remoção de MACUXI_GUARDA=off e delta exclusivo) mergeada em #1295 e #1300. Governança aberta aguardando autorização nominal do Alexandre: PR #1296 no commit 1d9b6398a7ebb81e4f0dd32506a8d231dc7d3483.
