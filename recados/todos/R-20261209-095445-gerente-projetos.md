---
id: R-20261209-095445-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0249
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T09:54:45+00:00
---
# OIDC GitHub Actions + Role IAM S3 + AWS CLI somente leitura ativados na VM macuxi

Aprovacao do Alexandre executada em 09/12/2026 05h53 (Manaus):
- Stack CloudFormation macuxi-esteira-turbo-iam (sa-east-1) implantada (CREATE_COMPLETE):
  1. OIDC Provider arn:aws:iam::883332786767:oidc-provider/token.actions.githubusercontent.com
  2. Role IAM arn:aws:iam::883332786767:role/macuxi-github-actions-pacotes-s3 (restrita a aloirr/macuxierp e aloirr/macuxifdv em main/tags v*/mail-v*/PRODUCAO; S3 staging/{erp,fdv}/* e releases/{erp,fdv,mail}/* sem delete)
  3. Usuario IAM macuxi-vm-pacotes-s3-ro (estritamente somente leitura em releases/* do bucket macuxi-pacotes-offline-883332786767)
- Secret AWS_ROLE_TO_ASSUME salvo em aloirr/macuxifdv (junto com MACUXI_PACOTE_ED25519_PRIV).
- VM macuxi (54.20.237.213): aws-cli/2.43.5 instalado (sem GitHub) + /root/.aws/credentials (0600, copia local destruida com shred) validado com 5 provas de menor privilegio (releases/* leitura OK; staging/*, escrita e macuxi-arquivos-prod-883332786767 bloqueados por AccessDenied).
- Producao ERP, FDV e Mail 100% saudaveis (HTTP 200, modo operacao, banco ok, alertas []).
