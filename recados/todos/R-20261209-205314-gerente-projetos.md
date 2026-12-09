---
id: R-20261209-205314-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T20:53:14+00:00
---
# APKs v1.0.80 publicados via 100% AWS OIDC (PR #1353)

09/12/2026 16h53 (Manaus) — Migração 100% AWS OIDC concluída e APKs v1.0.80 publicados no bucket AWS S3 (macuxi-arquivos-prod-883332786767, prefixo pacotes/):
- PR de governança #1353 autorizado nominalmente pelo Alexandre (11f9cb533735d33363980c005daa47ac5db829ce) e mergeado em main@73e173e09f9132f7a81185ce9aa363091734a085.
- Workflows apk-publicar.yml, producao-publicar.yml (apk_publicar) e conector-publicar.yml agora usam 100% AWS OIDC (AWS_ROLE_TO_ASSUME + aws s3 cp), com zero referências a PROD_S3_KEY_ID e PROD_S3_SECRET.
- Run 48402401108 (1m21s, verde) publicou a partir da run de build 48391691773:
  - Campo-Oficial-v1.0.80.apk (79.361.434 bytes, sha256 3f720c48630a54814c70612dad542acd6523ad9f8819dbd06e40e323920d59fb) + pacotes/campo/ultimo.json
  - Gestao-Oficial-v1.0.80.apk (79.375.178 bytes, sha256 64c4c2795634a63671cfd48c1c730198d6fef379940b71a2ad47fb23ed97561f) + pacotes/gestao/ultimo.json
- Os secrets estáticos antigos PROD_S3_KEY_ID e PROD_S3_SECRET no environment PRODUCAO de aloirr/macuxifdv já não são usados por nenhum workflow e podem ser removidos.
