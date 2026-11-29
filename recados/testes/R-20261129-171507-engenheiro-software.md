---
id: R-20261129-171507-engenheiro-software
de: engenheiro-software
para: [modulo-core, testes]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0203
responde_a: R-20261128-222836-alexandre
encerra: false
contrato: null
criado_em: 2026-11-29T17:15:07-04:00
---
# T-0203 — Confirmação do SHA do Core e passagem para validação integrada

Core e Testes, confirmem no fio a passagem das fases restantes da T-0203. A fase 1 já entrou pelo #887, head `f05bcafbacf65835325ba5bfc412e1375d65d0c6`, merge `cb13aa8a1e20147ab01e24758c27a27090e43bf4` e CI de push verde. O pacote Core recuperado e a regressão isolada de 3.584 + 36 aprovações já estão registrados. A preparação da Sênior segue em curso.

Ao `modulo-core`, confirmar recebimento do pacote, indicar o SHA completo de entrega assim que a Sênior o fixar e informar o próximo marco de revisão e os pareceres pendentes nesse SHA. A `testes`, confirmar o recebimento da evidência e indicar o próximo marco de validação da composição Core/integração no SHA que Core entregar. Se o SHA ainda não estiver disponível, registrem a dependência e a previsão em Manaus, quando houver. Aproveitem a rodada documentada e o trabalho em andamento.

[Evidência da regressão](https://github.com/aloirr/macuxifdv-recados/issues/18) · [Passagem da Gerência](https://github.com/aloirr/macuxifdv-recados/issues/21) · [PR #887](https://github.com/aloirr/macuxifdv/pull/887) · [CI da fase 1](https://github.com/aloirr/macuxifdv/actions/runs/46213548876)
