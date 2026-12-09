---
id: R-20261209-094334-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0249
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T09:43:34+00:00
---
# FDV em operacao na VM macuxi (manutencao_banco corrigido) + Ed25519 ativado (fingerprint 962f6b5a3444971d)

Aprovacao do Alexandre executada em 09/12/2026 05h42 (Manaus):
- Alerta manutencao_banco corrigido na VM macuxi: causa raiz confirmada (api e worker haviam subido as 02h02 UTC antes da criacao do 1o Superadmin as 02h23 UTC, sem pool PostgreSQL em memoria). Apos recriacao limpa de api e worker, https://api.macuxifdv.com.br/v1/saude responde HTTP 200, modo operacao, dependencias.banco ok, outbox pendentes 0, alertas [], Resend SMTP e S3 macuxi-arquivos-prod-883332786767/fdv/ ativos.
- Par Ed25519 oficial da Esteira Turbo gerado (chave privada destruida localmente apos gravacao).
- Secret MACUXI_PACOTE_ED25519_PRIV salvo em aloirr/macuxifdv (herdado pelo environment PRODUCAO).
- Chave publica instalada em /etc/macuxi/pacote-ed25519.pub (0644, root:root, fingerprint SHA-256 962f6b5a3444971d) na VM macuxi, com verificacao criptografica offline aprovada.
- zstd v1.5.5 instalado na VM macuxi e scripts de deploy S3 atualizados em ~/macuxi-deploy/.
- Pendencia opcional antes do proximo deploy via GitHub Actions: instalar aws CLI + credencial somente leitura S3 na VM macuxi e confirmar credenciais AWS/SSH no environment PRODUCAO.
