---
id: R-20261209-132540-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T13:25:40+00:00
---
# Túnel biblioteca.macuxifdv.com.br ativo e PRs de governança chave-host.sh (#1674 ERP / #1336 FDV) verdes

Data/hora (Manaus): 09/12/2026 09:25

1. biblioteca.macuxifdv.com.br conectada no túnel Cloudflare macuxi-aws-lightsail (ingress http://127.0.0.1:8080 + DNS CNAME proxied) apontando para o BKO do FDV na VM macuxi.
2. PR de governança Macuxi ERP #1674 (chave-host.sh -> ED25519 VM macuxi): CI 100% verde no commit c9d6073d60a22a2b4bbce22bc3dbe26785b281d1, aguardando autorização nominal do Alexandre.
3. PR de governança Macuxi FDV #1336 (chave-host.sh -> ED25519 VM macuxi): CI 100% verde no commit bce5100a1ceff0889518b4968d08d56e84954fb0, aguardando autorização nominal do Alexandre.
4. Produção VM macuxi operacional e intacta (ERP v0.3.77-prod, FDV v1.0.77-prod, Mail HTTP 200). Publicação dos pacotes offline (T-0238/T-0250 + T-0239/T-0251) aguardando autorização de merge dos PRs de governança e/ou renovação de aws login --profile macuxi --remote.
