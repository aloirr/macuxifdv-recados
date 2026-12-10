---
id: R-20261210-094857-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T09:48:57+00:00
---
# Correções dos 3 bugs mobile mergeadas (#1358, #1359, #1360) + início da auditoria do Macuxi Gestão

Data/hora Manaus: 10/12/2026 05:48

1. Mergeados no main de aloirr/macuxifdv (todos com CI verde e pareceres finais LIBERADO):
- PR #1358 (fcda989e, alexandre): isolamento do cache do Metro por perfil e validação fail-closed de EXPO_PUBLIC_API_URL no APK.
- PR #1359 (890d2615, modulo-vendedor): bloco Faturamento (NF-e, série, valor, chave 44 dígitos e Copiar chave) no pull offline + fallback online GET /v1/vendedor/pedidos/:id e sanitização de erros técnicos crus (corretor-redundancias 0 achados, engenheiro-software 0 vermelho/0 amarelo).
- PR #1360 (65effad4, engenheiro-apps): serialização na conexão principal do expo-sqlite + recuperação JSI (1 reabertura preservando T-0144) e isolamento de dispositivo_id por domínio da empresa preservando 100% RN-CORE-15 (423 nunca rotaciona) (corretor-redundancias 0 achados, engenheiro-software 0 vermelho/0 amarelo).

2. Novo pedido literal do Alexandre (10/12/2026 05h40 Manaus):
"Faca a mesma auditoria no macuxi gestao app"

3. Build Gestao-Homolog-v1.0.82 disparado no GitHub Actions (run 48518411694, SHA 65effad4, sem publicar no S3 oficial). Aguardando código de reautenticação AWS (aws login --profile macuxi --remote) para executar a auditoria visual de ponta a ponta no AWS Device Farm (us-west-2) em ambiente 100% isolado (produção macuxi/macuxidb intocada).
