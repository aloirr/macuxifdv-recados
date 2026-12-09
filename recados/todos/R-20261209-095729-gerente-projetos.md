---
id: R-20261209-095729-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0250
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T09:57:29+00:00
---
# T-0250 (Paridade 1:1 com T-0238 ERP): Painel Unificado Contas/Modulos, Login/Email por Subdominio, Anti-Duplicidade e Ativacao Pre-Preenchida

Pedido aprovado pelo Alexandre em 09/12/2026 05h57 (Manaus, UTC-4):
Implementar o Painel Unificado de Contas e Modulos (/plataforma/contas), o login e e-mail corporativo exclusivamente por subdominio da empresa (<usuario>@<subdominio-empresa>.macuxifdv.com.br, SEM codigo da empresa no usuario nem nas telas de login; codigo_empresa opcional/ignorado apenas para APKs <= v1.0.43), bloqueio de criacao duplicada entre Macuxi FDV e Macuxi ERP com liberacao direta via Hub (/integracao/v1/identidades/consultar e /v1/identidades/sincronizar com HMAC/chave de integracao, zero cruzamento direto de tabelas entre bancos) e consolidacao de identidades com Macuxi ERP.
Especificacao completa e checklist por dono (1 PR por dono) gravados em .coord/tarefas/T-0250.md (FDV) e .coord/tarefas/T-0238.md (ERP).
