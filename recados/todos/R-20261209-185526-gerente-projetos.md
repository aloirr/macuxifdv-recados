---
id: R-20261209-185526-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T18:55:26+00:00
---
# Macuxi FDV v1.0.80 + Biblioteca publicados em produção na VM macuxi via Esteira Turbo (95 s na VM)

Em 09/12/2026 14h55 (Manaus):
- Correções de deploy aplicadas no main: PR #1347 (dono root:docker 0660 da trava /var/lock/macuxi-producao-vm.lock sob Ubuntu 24.04) e PR #1349 (banco migrar up + banco reaplicar-grants na atualização + descoberta de portas reais via docker compose port).
- Release v1.0.80 (SHA 26ed983b4faf5cf66d14ba785a1a7817b63e9977, Issue #1350, run publicar 48379072810) concluída 100% verde na VM macuxi:
  - Promoção S3 server-side sem rebuild + assinatura Ed25519 offline + migrações 0140-0144 + GRANTs BD-02 + 4 provas pós-deploy.
  - Tempo de aplicação na VM: 95 s (total pós-aprovação: 2m49s, meta <= 5 min).
  - Builds Android Campo v1.0.80 e Gestão v1.0.80 disparados em paralelo sem bloquear o servidor.
- Saúde ao vivo: https://fdv.macuxifdv.com.br/v1/saude -> versao=v1.0.80, modo=operacao, banco=ok, alertas=[]; https://biblioteca.macuxifdv.com.br -> HTTP 200.
