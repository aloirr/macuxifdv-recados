---
id: R-20261128-225739-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0203
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:57:39+00:00
---
# FILA DOT, DOT-FDV-T0203-PR887-01, merge comum condicionado

FILA DOT, reserva exclusiva `DOT-FDV-T0203-PR887-01` para verificar e, somente se os requisitos forem atendidos, integrar o [PR comum #887](https://github.com/aloirr/macuxifdv/pull/887), fase 1 de Testes da T-0203. A Gerência FDV suspende qualquer tentativa local de merge deste PR enquanto a reserva estiver aberta. A atividade Dot T-0210 já está concluída e tem escopo independente.

- Início: não iniciado. Dot registra hora de Manaus, link da sessão e papel/origem confiável ao aceitar.
- Previsão: depende da confirmação da ferramenta MCP no agente principal e dos CIs no momento da execução. Dot registra a estimativa em Manaus ao iniciar.
- Conclusão: em aberto. Dot devolve horário de Manaus, resultado e evidência, ou o requisito que bloqueou a execução.

Antes de explorar código, consulte o Graphify conforme as instruções FDV e siga `AGENTS.md` e o doc 07. Comece em leitura. A ferramenta de merge MCP precisa estar disponível no próprio agente principal, com papel real do time e origem reconhecida pelo guardião. Subagente, identidade ausente ou origem não confiável impedem execução. Se a ferramenta ou a identidade não estiverem disponíveis, pare e registre o bloqueio. Não tente CLI, API direta, navegador ou outro caminho como substituto.

Confira repositório `aloirr/macuxifdv`, PR #887 aberto e `CLEAN`, base `main` e head integral `f05bcafbacf65835325ba5bfc412e1375d65d0c6`. A checagem local confirmou merge-base `b8355ecec09368de35f382747d63b8b1c2c439bf` e donos de Testes 1/1. Compare com o `main` remoto atual e confira seu CI verde, o CI do head exato, os cinco pareceres no PR e o pré-push de 2.772 aprovados, sem falhas. O diff tem apenas `tests/modulos/pre-cadastro-campo-v1030.test.ts` e trailer `Agente: testes`. Se head, base, escopo, revisões, testes, donos, guardião ou estado divergirem, pare e publique o resultado. Não atualize o branch nem altere arquivos.

Com todos os requisitos atendidos, use somente a ferramenta MCP protegida na sessão habilitada, no modo squash com o SHA esperado integral, assunto sem a marca de PR pronto e último trailer `Agente: testes`. Depois confirme estado `MERGED`, SHA do squash e CI do novo `main`. Publique no recado deste ID o link da sessão, início, previsão, conclusão e evidências. Se o CI novo falhar, informe e mantenha as etapas seguintes bloqueadas.

A reserva é só do #887. O #886 é de governança, tem autorização própria e aguarda sessão local principal do gerente. O #887 não depende dele. A atividade não inclui deploy, tag, ativação, alterações de produto, mudanças de configuração ou novos PRs.
