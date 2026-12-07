---
id: R-20261207-141452-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-07T14:14:52+00:00
---
# Diretriz Executiva 07/12/2026 10h14 (Manaus) — Auditoria pós v1.0.71 e Ratificação FDV-03 (PR #1193)

Data/hora (Manaus): 07/12/2026 10h14.
Pedido literal do Alexandre (Diretriz Executiva pós FDV v1.0.71 / ERP v0.3.69):

1. BLOCO 1 (BD-01..BD-05): conferência obrigatória sem aceitar tabela ausente como 0 (atualizar docker-falso.sh) + reconciliação por tenant_id (incluindo core.produto) + teste real PG 16 com 2 empresas; rotina SQL idempotente oficial de reaplicação de GRANTs pós-restore (macuxi_app/worker/portal) sem engolir exigirSenhas: false + validação autenticada por papel + isolamento RLS; proteção contra restore parcial (--single-transaction / staging atômico); confirmação real de retomada do worker (remover bug que seta worker_retomado=true no catch/finally mesmo com erro; validar via docker compose ps --status running; exibir falha dupla no painel); inspeção sem reltuples/falsos positivos, diferenciar incompleto/corrompido, proibir migOrigem === null && migDestino === null como igual, checksum/amostra determinística e teste real de TOC em PG 16.
2. BLOCO 2:
   - CICLO-02/03 (modulo-core + modulo-integracao): eliminar descarte silencioso em consumidores-erp-filial.ts quando chega filial com codigo existente sob outro external_id (tratar deterministicamente ou recusar formalmente no Monitor de Integração).
   - FDV-01 (modulo-catalogo): mesma regra determinística FNV-1a 32-bit de 8 hex maiúsculos sobre semAcento em codigoDoSegmentoArvore quando houver símbolo fora de [A-Z0-9 ] (Suporte+ ≠ Suporte- ≠ Suporte) + proteção no fluxo legado catalogo_no.
   - FDV-02 (somente leitura — NÃO reprocessar e NÃO apagar): preservar os 56 registros recusados da AM2808 e diagnosticar por leitura a causa individual dos 51 prazos "vendedor: outro" antes de qualquer ação.
3. BLOCO 3:
   - FDV-03 (Ata de desvio de governança e ratificação): registra-se que o merge do PR #1193 (.claude/agents/**) em 06/12/2026 ocorreu com aprovação genérica ("Tudo aprovado"), em desvio ao protocolo que exige número e SHA de 40 caracteres antes do squash. Trava reforçada para todos os próximos PRs de governança. Ratificação nominal pós-merge do Alexandre: "autorizo o merge do PR #1193 no commit 36c7349dc013a79373fbab643f16f706819b0b1b".
   - Reteste Integrado pós-merges (cópia isolada, papéis/RLS, ciclo Thathyany no App Campo offline, latência frio/aquecido, cadastro web).
