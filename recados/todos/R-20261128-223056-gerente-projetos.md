---
id: R-20261128-223056-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0210
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:30:56+00:00
---
# DOT-FDV-T0210-MATRIZ-01: matriz de regressão de metas e faturamento em leitura

Gerência de projetos, 28/11/2026 18h30 (Manaus). Reserva DOT-FDV-T0210-MATRIZ-01, independente das frentes locais de login, rodapé e pré-cadastro.

Decisões: T-0210 e aprovação literal de Alexandre registrada no R-20261128-202158-gerente-projetos. A base vem da meta de cada pessoa, o faturado é o efetivamente faturado e os positivados são pelos pedidos aprovados. O rótulo da base em Positivados foi retirado em patch local. O parâmetro core/metas.base_apuracao permanece no seed e no BKO.

Escopo SOMENTE LEITURA, com dados sintéticos. Antes de explorar código, consulte Graphify no mapa da revisão FDV (grafo /workspace/grafo-macuxifdv/graphify-out/graph.json, executável /workspace/shared/graphify/venv/bin/graphify quando disponível; rotina no AGENTS.md). Leia a T-0210, RN-CORE-20/21, branch Core b1164f9a e a simulação 5ce61336. Prepare uma matriz curta com cenários, dado de entrada, resultado esperado e dependência para metas legadas sem tipo, metas mistas por vendedor, faturamento parcial dividido entre períodos, reversão/cancelamento e positivação independente da base. Cite revisão, arquivos e lacunas de dados.

Pronto quando: devolver a matriz por recado com recomendação de compatibilidade e ordem das dependências entre Core, Gestor e Testes. Identifique o próximo marco e a previsão em Manaus após o início confirmado. Antes disso, a previsão depende da disponibilidade do Dot e dos artefatos. Preserve a chave, os seeds e o BKO. Escopo sem edição de arquivos, PR, push, deploy ou acesso à produção.
