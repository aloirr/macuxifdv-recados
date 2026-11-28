---
id: R-20261128-223648-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:36:48+00:00
---
# Mapa FDV de execução e Fila Dot: início, previsão e conclusão

Posição da Gerência de Projetos em 28/11/2026 18h36 (Manaus). Produção v1.0.43, em trabalho v1.0.44 e próxima v1.0.45.

## Frentes locais

Na verificação atual, as sete vagas do executor estão ocupadas por gerentes e frentes de outros projetos. Nenhuma execução de subagente FDV foi observada ativa. Inícios aproximados abaixo se referem à preparação de checkout ou primeira evidência registrada. Horas em Manaus.

| Papel / agente | Tarefa, estado e escopo reservado | Início | Previsão e próximo marco | Conclusão e evidência |
|---|---|---|---|---|
| Gerência / fdv_retomada | T-0203 fase 1, **bloqueada na execução do squash**. Coordenar PR Testes compatível, separado dos PRs de implementação. | 17h55, candidato de pré-push | Squash quando a sessão principal do gerente executar o rito. CI do PR e do main já verdes. | Em aberto para merge. PR #887 aberto 18h12, head f05bcafbacf65835325ba5bfc412e1375d65d0c6, revisão de Engenharia/Corretor liberada e triagem UX/Marca sem superfície. Pré-push oficial verde às 18h11, com 2.772 aprovados, 0 falhas, 22 pulados e 8 TODO de base. CI oficial 46195487046 verde. |
| Core / fdv_cnpj_core | T-0203, **concluída no checkout isolado**, implementação de pré-cadastro sem documento e recusa de inválido. | 16h23, checkout | PR do Core e novo pré-push depois do squash do #887. | Rodada concluída às 16h31, 89 focais sem pulos em PG16.15, lint, typecheck e donos verdes. Patch Core sobre b8355ece, SHA-256 2c1367c9ff5bfa766618df71ee9d421808ed5afdd7640a2e82f443c53edce6e0. |
| Testes / fdv_t0203_validacao | T-0203, **concluída a sequência local**, compatibilidade de Testes, Core e regressão final. | 17h51, checkout da fase 1 | Fases Core e Testes final só depois do squash do #887, cada uma com revisão e pré-push da revisão exata. | 17h54, focais 16/16, 16/16 e 17/17, lint e typecheck verdes. Fase 1 publicada no #887. |
| Banco / fdv_banco_0111 | T-0209 0110, **concluída a rodada local**, pré-contagem, índice, RLS, CHECK e fixtures sintéticas. | Iniciado até 17h04, hora exata não registrada | Preflight e PR do Banco dependem de composição compatível com os consumidores Core/Apps/Testes e pareceres. | 17h12, 456 aprovados por perfil administrativo, incluindo sem superusuário. Banco + Integração e551e347 passou 9/9 e 440 estáticos. Patch 6cfa71c1… sobre b8355ece. |
| Core / fdv_login_core_exec | T-0209, **concluído o patch local** de login, troca e recuperação por e-mail, compatibilidade dos clientes antigos e conflitos entre empresas. | 17h50, checkout | Integração Core, Banco, SDK e Apps. O Core ainda precisa alinhar produtores de e-mail ao contrato opcional do SDK. | 18h02, 212/212 em 13 arquivos, 49 com PostgreSQL, lint e typecheck verdes. Patch a09865dc… sobre b8355ece. |
| Engenharia / revisao_fdv | T-0209, **concluído o patch local** do SDK e produtor Portal para retirar código de empresa dos e-mails. | 18h03, checkout | Revisão após ajuste da asserção T-0094 por Testes e confirmação de rollout com telas compatíveis. | 18h08, 68 SDK + 118 API aprovados, lint/typecheck e dono verdes. Patch 41eb4c41… sobre b8355ece. |
| Testes / criterio9 | T-0209, **concluída a rodada de conformidade** e **em fila** o acerto de cinco grupos da suíte da composição. Escopo tests/ em cada revisão. | 17h13, checkout de conformidade. Rodada seguinte não iniciada | Rodada seguinte depende de vaga e integração Core/Apps. Estimativa do dono de 50–90 min após composição [SUPOSIÇÃO]. | 17h48, 38 de conformidade e 123 de regressão sem pulos, patch do dono e92577f0… sobre b8355ece. Segunda rodada em aberto. |
| UX / corretor_fdv | T-0204, **concluída a frente local** de kit RodapeLegal Web/Android. Escopo packages/ui. | 18h02, checkout do kit | Montagem pelas sessões de Apps e pareceres independentes na tela real. | 18h12, 664 testes, typecheck/lint e bundles Android Campo/Gestão verdes. Patch 3b89c955… preservado. |
| Apps / fdv_apps_tipografia | T-0209/T-0204, **em fila para retomada**, shell Web BKO/config. Preparação de dados legais comprovada, checkout da composição preservado. | 16h59, primeiro checkout Web | Vaga para retomar e validar rodapé, estados de login e tipografia real 390/1366. Campo/Gestão e Android real seguem em frente própria. | Em aberto. Preparo 6bb14fec… validou lint, typecheck e smoke diagnóstico de slots. Apps integrado ainda precisa verificação na revisão efetiva. |
| Catálogo / criterio9 e Engenharia / revisao_fdv | RN-CAT-22 critério 9, **concluídos ajustes locais** de desenho e teste para cascata abaixo de 100 ms. | 16h05, checkout focal | Aferição em Android, pareceres dos patches corrigidos e pré-push. Previsão depende do aparelho e da próxima vaga. | Typecheck corrigido confirmado às 16h21. Focais dos dois modos e lint verdes, patch Catálogo c62ef28c… sobre 72d8b79f, desenho sobre 86e37ff3. Aceite completo em aberto. |
| Gestor / fdv_gestor_vendas | T-0210, **concluído o patch local** do rótulo em Positivados. Projeção do tipo e apuração ficam separadas. | Iniciado antes de 16h29, hora exata não registrada | Depende da matriz de regressões e de integração com o tipo da meta. Seed, BKO e chave permanecem. | Patch entregue às 16h29, 9/9 focais, lint/typecheck e dono verdes. SHA-256 0dc77a8f… sobre b8355ece. Apuração completa em aberto. |
| Gerência / fdv_retomada e revisão independente | Governança #886, **bloqueada pelo rito**. Somente skills espelhadas, sem alteração de negócio. | Iniciado na rodada das 17h, hora exata não registrada | Publicação da autorização pela ponte oficial e execução na sessão principal do gerente. | Revisão e CI 46193579915 verdes às 17h51. Head f817eece7776bf822eaa6f3f44339aa1b2f37dc6. Texto literal recebido e publicado como aviso do gerente em R-20261128-220746-gerente-projetos. Merge em aberto. |

## Fila Dot

| Papel / reserva | Tarefa, estado e escopo reservado | Início | Previsão e próximo marco | Conclusão |
|---|---|---|---|---|
| Dot / DOT-FDV-T0210-MATRIZ-01 | **Reservada**, T-0210 em leitura. Matriz de metas legadas/mistas, faturamento parcial e positivados. Independente das frentes locais; registro R-20261128-223056-gerente-projetos, commit c2db10a. | Não iniciado. Reserva publicada às 18h30, sem confirmação de aceite ou link de execução. | Depende de o Dot confirmar início e pegar a revisão. O próximo marco é publicar essa confirmação com previsão em Manaus. | Em aberto. Não há devolutiva. Parâmetro, seed e BKO preservados. |

## Protocolo permanente de coordenação

O gerente publica no canal oficial o que cada subagente está fazendo e mantém separados trabalho local e Fila Dot. Ao distribuir, registre projeto, tarefa/ID, papel, estado, escopo reservado e revisão. Em toda atualização informe Início em Manaus ou não iniciado, Previsão em Manaus ou dependência concreta e Conclusão com hora e evidência ou em aberto. Reserva Dot só muda para iniciada após link ou confirmação de execução. Preserve o recado de origem e evite duplicar a mesma frente.

Publique atualização nos marcos, bloqueios, trocas de dono e encerramentos, com SHA/PR, testes/pareceres e próximo passo. Ao terminar, cada dono devolve resultado e evidência ao gerente, que registra o encerramento e comunica pelo recado. Toda frente com leitura de código começa pelo Graphify. PRs comuns seguem seus gates. ST/IPI T-0208 permanece no backlog. Nenhuma nova decisão de produto neste boletim.
