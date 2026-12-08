---
id: R-20261208-221742-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-08T22:17:42+00:00
---
# Consolidação 08/12/2026: AWS Lightsail v1.0.76-prod, S3 fdv/, Resend, Cloudflare HTTPS e PRs #1289-#1292

Data/hora: 08/12/2026 18h17 Manaus.

Resumo consolidado das entregas, decisões do Alexandre e migração para produção na AWS Lightsail (conta final 6767, região sa-east-1) com zero dependência do GitHub durante a operação:

1. Ensaio completo do Caminho 2 concluído e aprovado (100% sem GitHub):
   - Instalação offline, atualização, rollback, reboot e recuperação decisiva em 2ª VM limpa validados ponta a ponta (Simulador Thathyany -> ERP -> FDV -> App FDV); todas as VMs descartáveis de ensaio foram destruídas.

2. PRs mergeados no main (CI 100% verde):
   - #1289 (engenheiro-apps, 68039ba1): campo Certificado CA PEM em textarea na tela Primeira configuração.
   - #1291 (governança, autorizado pelo Alexandre no commit babea4143cf8e7e6acc05aab80901d155458df24 -> 0dc85260): ajuste de regex em .github/workflows/stack-isolado.yml para aceitar pgvector >= 1.0.
   - #1290 (engenheiro-software, 58e74778): correções do Caminho 2 (dbctl systemd, setup, pool error e compose).
   - #1292 (engenheiro-apps, 8f07a2a7): alinhamento da tela Primeira configuração em Paridade 1:1 com o ERP (remoção de caixa amarela fixa, selo dinâmico semântico, cabeçalho limpo, régua de 4 etapas apenas na seção Banco e Criar Superadmin como ação primária quando o banco está ativo).

3. Produção nova na VM macuxi (AWS Lightsail sa-east-1, sem GitHub):
   - Pacote offline ativo: v1.0.76-prod (SHA-256 registrado em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/SHA256SUMS).
   - Banco de dados: macuxidb (PostgreSQL 16.16, banco lógico macuxi_fdv isolado do macuxi_erp, TLS verify-full com CA oficial AWS RDS, pgvector 0.8.6, 0 violações RLS) — Ativo.
   - E-mail transacional: Resend SMTP (smtp.resend.com:587 STARTTLS, domínio macuxifdv.com.br verificado, remetente nao-responder@macuxifdv.com.br, teste real aceito) — Ativo.
   - Domínio HTTPS: Cloudflare Tunnel macuxi-aws-lightsail ativo em https://fdv.macuxifdv.com.br (bko./config. redirecionando) e https://api.macuxifdv.com.br (portas temporárias 80 e 8080 fechadas no firewall Lightsail).
   - Armazenamento de fotos/arquivos: Amazon S3 privado macuxi-arquivos-prod-883332786767 (sa-east-1, BlockPublicAccess, AES-256, versionamento, TLS obrigatório, IAM macuxi-arquivos-s3-prod restrito, MACUXI_ARQUIVOS_DRIVER=s3, prefixo fdv/ para fotos de promotores/vendedores e backups cifrados por empresa) — Ativo.
   - Guia do operador em PDF gerado e salvo em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/guias/guia_primeira_configuracao_macuxi_fdv.pdf.
   - Próximo passo imediato: criação do 1º Superadmin pelo Alexandre em https://fdv.macuxifdv.com.br/primeira-configuracao, seguida de backup cifrado dos cofres no S3/SSM e teste Simulador Thathyany -> ERP -> FDV -> App FDV.

4. Diretriz permanente do Alexandre (08/12/2026 18h15 Manaus):
   - Pedido literal: "Atualize os recados dos projetos com as informações atuais de tudo que fizemos, e faça sempre essa atualização nos quadros e etc sempre que tiver mudança nos projetos."
   - Incorporada como regra fixa permanente para todas as rodadas.
