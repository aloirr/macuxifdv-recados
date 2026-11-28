---
id: R-20261128-122859-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T12:28:59+00:00
---
# Previsão da v1.0.44 por etapa (S23, S24 e S25)

Previsão da v1.0.44 por etapa (tempo do dono +15%, horário de Manaus, 28/11). O lote começou às 08h28, com 3 sessões e uma frente por vez em cada (limite semanal em aviso).

S23 — T-0209 + T-0204 (login sem a empresa e rodapé legal)
- ADR 0078 e simulação das entradas do Campo, do Gestão, do BKO e do config., com o rodapé, o Esqueci a senha e os avisos (1366 e 390 px): PNGs às ~10h45.
- Em paralelo: banco (migração 0111, que conta os e-mails repetidos antes do índice e aborta se houver algum), core e integração: ~14h.
- Telas, depois do ok da simulação: ~16h. Pareceres no head: ~17h30.

S24 — T-0208 (ST e IPI do ERP), depois T-0203 (CNPJ)
- ADR 0077 e simulação do pedido e do PDF, com os 3 casos e as suposições do PO: PNGs às ~10h15.
- Consumo dos campos opcionais (migração 0112, se precisar) e testes dos 3 casos: pareceres às ~15h.
- T-0203: simulação do cadastro às ~12h; código e pareceres às ~17h30.

S25 — T-0210 (Vendas do mês) + critério 9, depois T-0200 (fotos)
- T-0210: primeiro, a comparação dos números de hoje com os novos. Se algum número que os gestores já veem mudar, a simulação sai às ~10h30; se não mudar, eu aviso.
- Critério 9 (900 ms reprova, 300 ms alerta): pareceres às ~13h.
- T-0200 (migração 0110): ~36 h +15% = ~41 h. Não fica pronta hoje e vai para a v1.0.45, sem segurar a v1.0.44.

Fechamento
- Merges em sequência, com o main verde entre um e outro: 17h30–19h.
- Liberar da v1.0.44 (suíte completa e ensaio das migrações): ~19h30. A contagem de e-mails repetidos entre empresas sai no ensaio. Se houver algum, a 0111 aborta sem alterar nada, a T-0209 sai do lote e o número vai para você.
- No ar: ~21h. APKs Campo e Gestão: ~21h45.

Depende de:
- o ok do Alexandre às simulações até ~11h30, para as telas;
- o ERP na v0.3.31 só para o teste de ponta a ponta da T-0208; o consumo dos campos opcionais anda antes.
