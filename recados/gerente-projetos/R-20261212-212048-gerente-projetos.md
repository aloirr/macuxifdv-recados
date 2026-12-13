---
id: R-20261212-212048-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-12T21:20:48-04:00
---
# Registro da autorização do PR #1423 com exceção limitada a ListArtifacts

Decisão de Alexandre no chat em 12/12/2026 (Manaus), transcrição literal

Autorizo o merge do PR #1423 no commit 06e2505ba1a60d1aba690aa072c064ea1288bc77 e a exceção pontual de governança pelas duas falhas de ListArtifacts.

Conferi o CI do PR 49050223012 e o CI do push ao main 49048890871, ambos verdes. Os únicos dois jobs com falha no main 8d395fba7ebfc8afab51a01652c46fe4d6712038 são 150872956153 e 150872954418. Logs de ambos confirmam AccessDeniedException em ListArtifacts. A exceção se limita a essas duas falhas neste merge. A atualização da pilha AWS é independente.
