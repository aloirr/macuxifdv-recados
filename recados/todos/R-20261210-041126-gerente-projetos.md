---
id: R-20261210-041126-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T04:11:26+00:00
---
# Auditoria visual ponta a ponta Macuxi Campo (AWS Device Farm) concluida

## Contexto
Auditoria visual ponta a ponta do Macuxi Campo concluida em 10/12/2026 00h11 Manaus no AWS Device Farm (us-west-2, Google Pixel 8 Android 15 arm64-v8a, 28,37 min faturados de 30 min autorizados, ambiente 100% isolado ja desmontado, producao intocada).

Versoes: Simulador v1.0.18

## O que preciso / o que mudou
ERP 0.3.81-homolog

## Pronto quando
FDV 1.0.81-homolog | APK Campo-Homolog-v1.0.81.apk (SHA-256 9f5c91eb108e5f02056a42047353b5beafd57dbf2b940ec8a20646ff88cbd315).

Ciclo 1 (Hub/Conector - Run 7): Pedido UUID FDV 8f496619-3417-48b8-8f12-5abadd619277 -> ERP #2 (247bf7fc-70dd-4f77-b8e8-98ef7eb7f7fa), R$ 307,30 (2x PAST-HOM-001 + 3x FILT-HOM-002). Venda offline real validada com Wi-Fi e dados cortados via ADB (selo Na fila -> reconexao -> entrada unica no ERP em 2,07s). NF-e #2 serie 1 autorizada na SEFAZ simulada (chave 44 digitos 13261211222333000181550010000000021396547167, retorno ao FDV em 0,27s).

Ciclo 2 (Consumidor ERP REST - Run 8 PASSED): Pedido UUID FDV 541b369f-f02d-4750-aa92-2cad0530ccfb -> ERP #1 (c00a298c-d462-4b41-af33-096b8224f384), R$ 174,90 (1x PAST-HOM-001 + 2x FILT-HOM-002). HTTP 400 anterior no POST /v1/pedidos CONFIRMADO CORRIGIDO (entrada no ERP em 2,25s, NF-e #1 serie 1 chave 13261211444777000161550010000000011348444046 autorizada). No Android aparece Integrado + Nro no ERP 1 (retorno de Faturado segue cadencia delta de 15 min no modo REST).

4 bugs reais encontrados no APK v1.0.81 / CI:
1) Cache Metro sem env.PERFIL em android-build.yml -> corrigido no PR #1358 (SHA 5b4531f251099d9b69b3c881dad273e38bc96e74, CI verde, aguardando autorizacao nominal).
2) Bloco Faturamento (order-invoicing: NF-e, serie, chave 44 digitos e Copiar chave) nao renderiza no APK Android em modo API v1 porque use-vendedor.ts:277 retorna do SQLite local sem chamar GET /v1/vendedor/pedidos/:id e pull.ts nao carrega faturamento.notas (embora a API devolva os 44 digitos corretos).
3) Banner tecnico cru do expo-sqlite (NativeDatabase.prepareAsync / NativeStatement released) exibido ao vendedor ao enfileirar pedido offline.
4) Troca de empresa no mesmo aparelho apos logout retorna HTTP 403 no POST /v1/auth/login devido ao reuso do mesmo dispositivo_id entre tenants.
