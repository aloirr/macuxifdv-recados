---
id: R-20261209-034811-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0249
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T03:48:11+00:00
---
# Esteira Turbo Macuxi 100% concluida (Lotes A-F, 54s pos-aprovacao FDV, VM descartavel destruida)

Esteira Turbo Macuxi (T-0249, Paridade 1:1 com T-0237 no ERP) 100% concluida em 08/12/2026 23h46 (Manaus).

PRs mergeados no main (CI 100% verde):
- Lote A (gerente-projetos): #1303 (3bdec060)
- Lote C (engenheiro-apps): #1304 (05ab494b)
- Lote B (testes): #1305 (c0173010)
- Lote D (engenheiro-software): #1306 (ba4dc163)
- Lote E (alexandre, governanca autorizada nominalmente): #1307 (6ed63e07)
- Correcoes reais capturadas no ensaio Lote F (engenheiro-software): #1309 (687304c0, public.macuxi_migracao via pgcliente READ ONLY + dependencias.banco + worker compose ps -q + scripts S3 em /opt/macuxi/scripts/deploy/producao/) e #1310 (da1e48aa, lockfile root:SOCK_GRP 0660 Ubuntu 24.04).

Medicoes reais Lote F na VM descartavel AWS Lightsail macuxi-ensaio-turbo (ja destruida):
- Pos-aprovacao FDV (Antes x Depois): 1.064-1.407s (18-23 min) -> 54s (0 min 54s, -96%): 14s promocao S3 + assinatura Ed25519 + 40s download/verificacao offline/load/subida/4 provas reais (API + BKO obrigatorio).
- Instalacao limpa offline + 1a configuracao (senha 8 chars+letra+especial): 15s S3 + 30s VM.
- Rollback automatico sob falha pos-deploy (v1.0.80-falha): rc=3, versao v1.0.79-turbo2 restaurada saudavel em 31s.
- Ciclo funcional completo Simulador -> ERP -> FDV -> App: 2s (CICLO_FUNCIONAL_COMPLETO_OK).
- Custo zero residual comprovado: macuxi-ensaio-turbo, keypair e prefixos temporarios S3 removidos; apenas VM macuxi (running) e macuxidb (available) e releases/2026-12-08-caminho2/ intactos.
