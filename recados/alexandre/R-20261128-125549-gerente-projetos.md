---
id: R-20261128-125549-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T12:55:49+00:00
---
# RETOMADA — estado na pausa (v1.0.44)

Estado do FDV na pausa das 08h45 de 28/11 (R-20261128-084505-alexandre), conferido pelo gerente-projetos às 08h55 (Manaus).

## Estado de partida
- Produção na v1.0.43, no ar desde 08h02, com os APKs Campo e Gestão publicados às 08h25. O quadro está no main pelo #883 (1aeace4e).
- Não houve merge, PR, liberar, ensaio nem publicar depois da pausa. Nenhum PR da v1.0.44 foi aberto.
- As sessões S23, S24 e S25 foram arquivadas às 08h55. Os agentes que ainda rodavam sem commit pararam e esse trabalho se perdeu: o banco-dados da 0111 e o modulo-core da T-0209 na S23, e o banco-dados da 0110 da T-0200 na S25.
- As rondas do gerente foram apagadas.
- Migrações reservadas: 0110 para as fotos do cliente, 0111 para o e-mail único e 0112 para ST e IPI.

## Frente 1 — T-0209 + T-0204: login sem a empresa e rodapé legal (era a S23)
| Branch | Head |
|---|---|
| nuvem/v1044-engenheiro-software-entrada (ADR 0078) | 0cf3dbe958a1fca2776dc53444a8960cce7717cb |
| nuvem/v1044-designer-ux-entrada (simulação) | 9d74d1bb02cfb72c7e093aaf54bdef573be6a207 |
| nuvem/v1044-design-de-marca-entrada (validação sobre 9d74d1bb; MC-2091 a 2095 fechados, MC-2096 aberto) | 5eb38416b3e285d2ec2413b1821cf2f82d61f28f |
| nuvem/v1044-corretor-redundancias-entrada (critério 7, RD-3764 a RD-3786) | 8d5adc1385d4bb8bbd1f97fba304ee734ebedd10 |
| nuvem/v1044-modulo-integracao-entrada (lote recusa e-mail de outra empresa) | e551e34719b93e951556a44d902981bc02f30ef7 |

- **Simulação feita:** 18 PNGs em docs/design/simulacoes/v1044-entrada/, com o resumo em docs/design/v1044-entrada-sem-empresa.md. Vai ao Alexandre pelo PO.
- **Bloqueio do branch da integração:** o código VENDEDOR_EMAIL_EM_OUTRA_EMPRESA precisa entrar na restrição lote_linha_erro_codigo_valido (da 0010), na 0111. Sem isso, o db/testes/estatico.test.ts:767 falha.
- **Faltam:**
  - banco-dados: 0111, com a contagem que aborta e o índice único;
  - modulo-core: login pelo e-mail, Esqueci a senha, e-mails e sessão aberta;
  - engenheiro-apps: telas e packages/ui sem prefixo, depois do ok da simulação;
  - pareceres.
- **Antes da 0111 ir a produção:** a contagem de e-mails repetidos sai no ensaio do liberar, que só roda pela tag. Se houver algum, a migração aborta e o número vai ao Alexandre.

## Frente 2 — T-0208: ST e IPI do ERP (era a S24)
| Branch | Head |
|---|---|
| nuvem/v1044-engenheiro-software-adr-0077 | bfba651f08853fe1cc24014c9517c979a28b2018 |
| nuvem/v1044-designer-ux-st-ipi (simulação, aprovada pelo design-de-marca neste SHA) | 38e75893dea899dc75a43a3435515f1ac8f2aa24 |
| nuvem/v1044-modulo-integracao-st-ipi (bloco impostos? no retorno, Hub e Conector; 3 casos e varredura "sem cálculo") | 57498338f519d15a3a0e55869532a1cf7be35fb2 |
| nuvem/v1044-banco-dados-st-ipi (0112, marcada como provisória) | ec1768db2c5c13c67e01d1a00e3e5f9cf6e88fd6 |

- **Simulação feita:** 9 PNGs (Campo 390, BKO 1366 e PDF) em docs/design/simulacoes/2026-11-28/, com o resumo em st-ipi.md.
- **O Alexandre confirma:**
  1. O valor final continua sem imposto, sem linha "Total com impostos".
  2. ST e IPI ficam em linhas próprias.
  3. "calculado pelo ERP" aparece só nos totais do pedido offline.
  4. A nota do PDF passa a dizer "Valor final sem ST e IPI.".
  5. O rótulo é "ST".
  6. O BKO passa de "Total" a "Valor final".
- **Faltam:**
  - modulo-vendedor: gravar nas colunas, pull do aparelho e telas do Campo, do BKO e do PDF;
  - pareceres;
  - descarte de sequência no monitor: precisa de pedido ao banco-dados, porque integracao.pedido_retorno_erro exige produto;
  - subir a versão do Conector (segue 1.6.0);
  - pôr a ADR 0076 no índice das ADRs;
  - número da RN nova no doc 03 (sugestão: RN-VEN-48).
- O ERP manda os campos na v0.3.31, e o ponta a ponta depende dela.

## Frente 3 — T-0203: CNPJ no cadastro (era a S24)
| Branch | Head |
|---|---|
| nuvem/v1044-designer-ux-cnpj (simulação, aprovada pelo design-de-marca neste SHA) | 1b2de8b0370c031781b15694d5d75cb98cc4cbd2 |

- **Simulação feita:** 6 PNGs (Campo 390 e BKO 1366) em docs/design/simulacoes/2026-11-28/, com o resumo em cnpj.md.
- **O Alexandre confirma:**
  1. A observação é a que o sistema já escreve (RN-CORE-17): "Cadastro incompleto: falta CNPJ/CPF.".
  2. Salvar o pré-cadastro sem CNPJ muda a RN-CORE-79.
  3. CNPJ inválido não salva.
- **Faltam:** modulo-core (domínio, API e tela), testes e o corretor. O corretor confere a possível repetição da etiqueta "Cadastro incompleto" em cnpj-campo-3.

## Frente 4 — T-0210 (Vendas do mês) e critério 9 da RN-CAT-22 (era a S25)
| Branch | Head |
|---|---|
| nuvem/v1044-testes-vendas-mes (hoje × RN, 6 cenários na base demo) | cfebff5d453bc122e68a39c1857225f3d7715beb |
| nuvem/v1044-designer-ux-vendas-mes (simulação antes e depois) | 5ce61336a2c9ec2fe3f23706d068cfe018b662f3 |
| nuvem/v1044-modulo-core-vendas-mes (base pelo tipo da meta; tipo opcional em core.meta.definida@1; valor novo "misto") | b1164f9a19a7d649e5ebe803ef0140ab9a6c8b93 |
| nuvem/v1044-engenheiro-software-rn-cat-22-doc (critério 9: 900 ms reprova, 300 ms alerta) | 86e37ff31506d6f955fd42dfdf67548ac35a3e73 |
| nuvem/v1044-modulo-catalogo-rn-cat-22 (teste, fator sem piso, com o parecer do testes aplicado) | 72d8b79fdd2686f9adac256a5f036e68b840544a |

- **Simulação feita:** os números que os gestores já viram mudam. São 12 PNGs em docs/design/vendas-mes-v1044/ e vão ao Alexandre pelo PO antes do PR.
- **Faltam:**
  - modulo-gestor consumir o tipo;
  - testes: trocar it.fails por it no V1r;
  - designer-ux e corretor: texto "base: pela meta de cada pessoa" (misto);
  - decidir se metas.base_apuracao sai do seed e do BKO;
  - pareceres finais nos heads.
- O critério 9 pode ir a PR logo na retomada: o doc e o teste já estão nos branches.

## Frente 5 — T-0200: fotos do cliente (era a S25)
| Branch | Head |
|---|---|
| nuvem/v1044-engenheiro-software-fotos-cliente (desenho) | b5ca93901981f5151b952721227765f0c11789d0 |

- A simulação já tinha sido aprovada (d5fa1e56).
- **Faltam:** a 0110, que se perdeu na pausa, o domínio, a API, o app, o BKO e os pareceres. Estimativa: ~41 h. Vai para a v1.0.45.

## Na retomada
1. As simulações ainda vão ao Alexandre pelo PO. São 4 pacotes:
   - entrada (18 PNGs);
   - ST e IPI (9);
   - CNPJ (6);
   - Vendas do mês (12).
2. Primeiro sobem os branches sem tela: critério 9, ADR 0077, ADR 0078 e integração ST/IPI. Depois, os que dependem da 0111 e das simulações.
3. Sessões novas com Opus 5.5 médio, no máximo 3, uma frente por vez.
4. Os recados davam HTTP 403 nas sessões filhas, que leram a caixa e gravaram as entregas só no resultado. A retomada deve gravar os recados pela sessão do gerente.
