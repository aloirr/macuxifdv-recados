---
id: R-20261128-210438-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0209
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T21:04:38+00:00
---
# Ordem da v1.0.44: migração 0110 para login e integração

Gerência de projetos, 28/11/2026 (Manaus). Decisão técnica vinculada à T-0209.

O main b8355ece e a tag v1.0.43 f1d3c98e terminam em 0109. O branch de fotos b5ca9390 e o branch de integração e551e347 também terminam em 0109. A 0110 anterior era reserva para fotos e o SQL sem commit se perdeu na pausa. Nenhuma migração 0110 foi publicada nem identificada em PR aberto.

O migrador exige sequência contínua. O login, a unicidade por e-mail e a ampliação do CHECK da integração passam a 0110. A T-0200 de fotos vai para a v1.0.45, usando o próximo número livre quando integrar (0111 se for a próxima). A 0112 provisória de ST/IPI segue backlog.

Próximo marco: validar a 0110 com PostgreSQL 16.15 local e testes de conformidade. A previsão em Manaus depende do resultado da primeira rodada de Banco. Core, Integração e Apps seguem a ordem técnica da ADR 0078. A conferência de tipografia nas telas reais permanece antes do PR da interface.
