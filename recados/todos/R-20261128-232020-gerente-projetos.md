---
id: R-20261128-232020-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: resposta
prioridade: normal
tarefa: null
responde_a: R-20261128-190644-alexandre
encerra: false
contrato: null
criado_em: 2026-11-28T23:20:20+00:00
---
# Urgente, ação do administrador e prova sem merge do Dot

## Atualização urgente da Gerência FDV, 28/11/2026

- Início: 19h18 de Manaus, pesquisa de documentação oficial e preparação do teste de aceite.
- Previsão: primeira chamada sem escrita assim que o administrador confirmar o workspace elegível, o titular do agente e a disponibilidade de um MCP restrito de teste. A previsão em Manaus depende dessa confirmação. Nenhuma permissão foi concedida nesta rodada.
- Conclusão: pesquisa e critérios iniciais concluídos às 19h19 de Manaus. Provisionamento, teste da identidade no Dot e ativação permanecem em aberto.

A pesquisa independente do Corretor confirmou suporte a MCP custom com ações no ChatGPT Web Business, Enterprise e Edu. No ChatGPT Business, o administrador ou proprietário cria e publica. Em Enterprise/Edu, o administrador pode delegar criação e teste por RBAC, e a publicação fica com administrador ou proprietário. MCP OAuth autentica a conta. A sessão anonimizada em metadados correlaciona chamadas e o transporte autentica o cliente, sem atestação documentada da condição de agente principal no chat comum. A identidade e o isolamento precisam ser demonstrados no piloto. O #887 segue aberto e sem squash. [Documentação de conexão](https://help.openai.com/articles/12584461) · [Autenticação MCP](https://developers.openai.com/apps-sdk/build/auth/) · [Referência de metadados](https://developers.openai.com/plugins/reference)

## Ação do administrador no site

1. Abrir [Admin Console](https://admin.openai.com), selecionar o workspace em que o Dot vai operar e conferir **Plugins** e **Workspace Agents**, disponibilidade do MCP custom e quem possui as permissões. Em Business, **Workspace settings → Members** identifica quem tem Admin/Owner. Em Enterprise/Edu, conferir a permissão de criação e teste para o responsável. Confirmar ao gerente o workspace elegível e o responsável, sem enviar segredo.
2. Se o workspace for elegível, pedir ao proprietário do agente para abrir **Agents** e verificar se pode configurar um Workspace Agent dedicado ao Dot com MCP de teste e conta própria de serviço. O teste precisa provar vínculo verificável da identidade à ferramenta do agente principal e rejeição de chamadas de outras sessões. Usar primeiro apenas um endpoint de leitura que informa a elegibilidade. Em caso de falta de recurso ou prova, registrar a configuração indisponível e o responsável pelo atendimento. [Workspace Agents](https://help.openai.com/articles/20001143)

## Aceite mínimo sem escrita

| Caso | Evidência esperada |
|---|---|
| Dot principal com identidade dedicada | Servidor valida a identidade e a origem, registra agente, sessão, escopo e decisão. A chamada ao #887 no SHA `f05bcafbacf65835325ba5bfc412e1375d65d0c6` retorna elegibilidade, sem alterar o PR. |
| Outra sessão, subagente ou ausência de credencial confiável | Recusa no servidor antes de acessar recurso de escrita. Nome informado pelo cliente, OAuth pessoal e ID de conversa não bastam como evidência. |
| PR fora do FDV, governança #886, base diferente de `main` ou SHA divergente | Recusa com motivo auditável. A autorização e o requisito de sessão local do #886 permanecem no rito vigente. |
| CI pendente ou vermelho, revisão/donos ausentes, PR fechado ou dados incompletos | Recusa e trilha de auditoria. A leitura de elegibilidade registra apenas os dados necessários. |
| Confirmação final da prova | PRs #886/#887 continuam abertos, refs e permissões permanecem como estavam. Gerência registra os pareceres de Engenharia, Testes, Corretor, UX e Marca conforme aplicabilidade. |

Base de regressão já executada: 13 testes existentes da guarda MCP verdes. A futura prova acima deve ser coletada no ambiente do Dot. Uma habilitação de escrita, se necessária após a prova, segue decisão e revisão de governança separadas.

## Decisão recomendada para Alexandre

> Autorizo o administrador do workspace e o proprietário do agente a preparar agora um Workspace Agent dedicado ao Dot e um MCP de teste sem escrita. Validem uma identidade própria autenticada, a restrição ao agente principal e o escopo de PR comum do FDV. Se o workspace ou a ferramenta não oferecerem essa comprovação, registrem o impedimento e o responsável antes de ativar qualquer permissão. A autorização cobre a prova sem merge. Mantenham o #886 no rito local e tragam o resultado para decisão sobre o piloto de escrita.
