---
id: R-20261209-022744-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T02:27:44+00:00
---
# Esteira Turbo Macuxi aprovada (08/12/2026 22h27 Manaus) — Lotes A a F em Paridade 1:1

Decisão literal do Alexandre (08/12/2026 22h27 Manaus — Esteira Turbo Macuxi em Paridade 1:1):

"Implemente a proposta revisada e aprovada da "Esteira Turbo Macuxi" em aloirr/macuxierp e aloirr/macuxifdv em Paridade 1:1, reduzindo o tempo pós-aprovação para <= 5 minutos com pacote já pronto no S3 e operação na VM 100% sem GitHub, preservando 100% da qualidade, todos os 5 pareceres obrigatórios no SHA final, .coord/donos.json (1 PR por dono) e autorização nominal em PRs de governança."

Escopo aprovado por lotes (1 PR por dono):
- PASSO 0: recado literal + especificação completa em .coord/tarefas/T-nnnn.md com checklist [ ]/[x], registro em .coord/quadro.md e docs/status/ESTADO-CODEX.md.
- LOTE A (gerente-projetos): orquestração em sessão aquecida, 5 pareceres em paralelo no SHA final e watch de PR a cada 20s em docs/produto/07-agentes-e-coordenacao.md.
- LOTE B (testes): seletor de impacto em tests/scripts/rodar-antes-do-push.sh em modo comparação (shadow, padrão ativo, executando 100% de tests/ e medindo falsos_negativos; --modo seletivo travado/desligado por padrão).
- LOTE C (engenheiro-apps): cache BuildKit em apps/web/Dockerfile sem vazar segredos/Server Actions key.
- LOTE D (engenheiro-software): pacote imutável S3 staging/<produto>/<versao>/<sha40>/ -> releases/<produto>/<versao>/<sha40>/ (.tar.zst + suporte .tar.gz), IMAGEM_BKO obrigatória no FDV, SHA256SUMS interno + externo obrigatórios, macuxierp-mail condicional, manifesto assinado Ed25519 verificado 100% offline na VM, 4 provas estritas de saúde + rollback automático, 6 shards calibrados por duração real, Tree-SHA no escopo.mjs e mobile_afetado desde última versão mobile publicada.
- LOTE E (alexandre — PR próprio de governança): workflows ci.yml, producao-liberar.yml, producao-aprovar.yml, producao-publicar.yml e mail-publicar.yml (aguarda frase nominal de autorização com PR e SHA de 40 caracteres).
- LOTE F (após merge autorizado do Lote E): prova medida em VM descartável macuxi-ensaio-turbo (AWS Lightsail sa-east-1, isolada da VM macuxi e do macuxidb) com destruição ao final e relatório Antes x Depois.
