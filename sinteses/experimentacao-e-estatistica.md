---
layout: default
title: "Experimentação agrícola e estatística: síntese do acervo"
description: "O acervo ensina experimentação sobretudo por exemplos resolvidos, não por teoria. Os exemplos são saídas de [produto comercial] ou SISVAR, um trabalho de…"
---

# Experimentação agrícola e estatística: síntese do acervo

{% raw %}

Fontes: material público e de aulas do acervo · período do material: 2007–2015

## Em uma página
O acervo ensina experimentação sobretudo por exemplos resolvidos, não por teoria. Os exemplos são saídas de [produto comercial] ou SISVAR, um trabalho de DIC de 2014 e slides de aula. Boa parte das saídas vem de ensaios de consultoria e de serviços, que não são públicos; este texto guarda só o método.

- Princípios: repetição, casualização e controle local; a repetição divide o efeito ambiental pelo número de repetições [480ac09b, p. 7-15]. No VCU, repetição e casualização são obrigatórias e o controle local é opcional [c29d64a5, p. 5-6].
- Delineamentos: DIC (5 tratamentos, 6 repetições, 30 parcelas) [a91783ff, p. 1]; blocos casualizados, o mais usado nos ensaios; fatorial com bloco; parcela subdividida.
- ANOVA: o roteiro é fonte, GL, SQ, QM, F e p, com CV e R². O CV varia muito conforme a variável: baixo para produtividade, alto para perdas e variáveis com muita variação entre parcelas.
- Médias: Tukey a 5% é o teste dominante; DMS = q x raiz(QMe/r) [a91783ff, p. 3]. Também se usam contrastes com Scheffé.
- Regressão: polinômio de dose (linear e quadrático) com soma de quadrados Tipo I e teste de desvio da regressão.
- Cuidados: R² de 100% com 3 pontos e 3 parâmetros não prova ajuste; regressão com ANOVA não significativa pede cautela; letras do Tukey mudam com o nível de significância (0,05 ou 0,1); Scheffé e F do contraste podem discordar.
- Quase nenhuma saída traz unidade da variável nem conclusão agronômica.

## Princípios e delineamentos

**Princípios.** Seleciona-se o genótipo, não o fenótipo, porque o ambiente pode mascarar diferenças genéticas [480ac09b, p. 2-3]. Repetição: para caracteres de alta herdabilidade não é preciso repetir; para os de baixa, sempre [480ac09b, p. 10-12]. Casualização evita influência entre parcelas vizinhas [480ac09b, p. 13]. Controle local busca homogeneidade (solo uniforme, bordadura, regulagem de máquinas e irrigação) [480ac09b, p. 14-15]. Parcela é a menor unidade que represente bem o tratamento; exemplo de milho: 4 m², 25 plantas, 62.500 plantas/ha [480ac09b, p. 5-6].

**DIC.** O trabalho de 2014 sorteia 5 tratamentos x 6 repetições (30 parcelas) com PROC PLAN e analisa com PROC UNIVARIATE e PROC GLM; tem também saída em R [a91783ff, p. 1-4].

**Blocos casualizados.** Cada bloco tem todos os tratamentos sorteados; para recomendar cultivar usa-se a média das repetições [480ac09b, p. 17-20]. Para o VCU do milho: 2 locais por 3 anos ou 3 locais por 2 anos por região, até 50 tratamentos, parcela de 2 linhas de 4 m, no mínimo 2 repetições, 2 testemunhas do mesmo ciclo e CV até 20% [c29d64a5, p. 8]. O boletim do IAPAR 2009/2010 usou blocos ao acaso com 3 repetições, parcelas de 2 fileiras de 5 m a 0,80 m e área útil de 8 m² [36248ec8, p. 12-14].

**Fatorial.** Um exemplo de aula cruza duas doses de nutrientes em 3 blocos, analisado no SISVAR; a saída não indica unidades. O acervo traz ainda fatoriais com fonte de aplicação e produto, e fatorial com tratamentos x épocas x blocos, todos em material de serviços, que não é público.

**Parcela subdividida.** O assunto aparece no acervo só em material pessoal de estágio, que não é público.

**Interação genótipo x ambiente (ensaios de cultivares).** Modelo F = G + E + GE. Interação simples (mesma ordem) não afeta a recomendação; interação complexa (inversão de ordem) exige recomendação regionalizada [0e3394a0, p. 2-7]. Exemplo de milho no Paraná em kg/ha: [produto comercial] rendeu 9.066 / 9.151 / 8.132 em Campo Mourão / Santa Terezinha de Itaipu / Guarapuava, e [produto comercial] rendeu 6.798 / 9.595 / 6.682 [0e3394a0, p. 11].

## Análise de variância e coeficiente de variação

- DIC, produção de milho (unidade não informada): tratamento GL 4, QM 21.681,38, F = 8,89, p = 0,0001; erro GL 25, QM 2.438,95; CV = 29,79%; R² = 0,587; média 165,77 [a91783ff, p. 3].
- Em ensaios de campo em blocos, é comum o bloco ser significativo e o tratamento não, o que mostra o ganho de controlar o bloco.
- CV típico nas saídas do acervo: de 2% a 6% para produtividade de soja e algodão, 8 a 17% em outros ensaios de soja, e de 30% a mais de 80% em variáveis de perda de nitrogênio. CV alto exige cautela na interpretação.
- Transformação raiz quadrada foi usada para contagem de perfilhos de cana.

## Testes de médias

**Tukey.** DIC: q = 4,15336 (α = 0,05, GL 25), DMS = 83,739; conferência: 4,15336 x raiz(2.438,953/6) ≈ 83,74. Resultado: A 245,67 (a), D 190,17 (ab), B 159,67 (bc), E 152,83 (bc), C 80,50 (c) [a91783ff, p. 3].

- Nas saídas SISVAR, "NMS" é o nível mínimo de significância. As letras mudam entre NMS 0,05 e 0,1; confira o nível antes de citar as letras.
- Quando o teste separa só os extremos, as médias intermediárias ficam em grupos sobrepostos.

**Contrastes e Scheffé.** Os coeficientes dos contrastes são divididos pelo número de tratamentos de cada lado. Um contraste pode ser significativo no teste F e não passar em Scheffé, que é mais conservador; nos exemplos do acervo, às vezes nenhum contraste passa a 5% pelo critério de Scheffé.

## Regressão e curvas de resposta

**Modelo.** Polinômio Y = b0 + b1X + b2X², testado em sequência, com soma de quadrados Tipo I e desvio da regressão como falta de ajuste.

**Cuidados.** Com 3 doses, o ajuste quadrático dá R² = 100% e não tem valor de ajuste. Um termo quadrático marginal (p próximo de 0,05) com 20 observações merece ressalva. Desdobramento com GL 0 ou SQ negativa indica problema na saída.

**Dose econômica.** Uma planilha de aula traz um bloco "Dose econômica" (R$ 20/sc, R$ 2,6087/kg), sem legenda clara. O acervo não detalha o cálculo.

## Leitura de saídas e desdobramentos

- Interação significativa: desdobrar fator dentro de fator, como época dentro de dose e dose dentro de época.
- Desdobramento significativo sem efeito geral exige confirmação.
- Em análise conjunta de solos ou de locais, a interação tratamento x solo (ou local) deve ser testada antes de falar de efeito médio.
- Tratamentos identificados só por código, sem descrição, impedem a leitura agronômica da saída.

## Planejamento e análise com [produto comercial] e R
- [produto comercial]: PROC PLAN para sortear, PROC UNIVARIATE para análise exploratória (momentos, quantis, boxplot, gráfico de probabilidade normal) e PROC GLM para ANOVA e Tukey [a91783ff, p. 1-3]. Há também ANOVA em R com Pr(>F) = 0,0001313 [a91783ff, p. 4].
- SISVAR (2004): programa usado em saídas de aula e de relatórios.
- Herdabilidade: h² = σ²G/σ²F; resposta à seleção Rs = ds x h² [99ac3b47, p. 23-28]. Ela orienta repetições e locais: etapas iniciais sem repetição e em um local; finais com várias repetições em vários locais (VCU) [c29d64a5, p. 7].
- Dados coletados em experimentos de milho: florescimento, altura, estande, acamamento, umidade e componentes de produção [7b6cf594, p. 13-15].

## Onde o acervo diverge ou envelheceu
- Tukey: o nível (5% ou 10%) varia entre texto, legendas e saídas do mesmo trabalho. Confira antes de citar as letras.
- Versões do mesmo ensaio podem ter médias gerais diferentes, sem registro do que foi corrigido.
- Escalas diferentes (kg/ha e arroba) podem aparecer entre relatório e saída do programa.
- O material de melhoramento usado aqui é de 2012 e 2013; o acervo não indica o que mudou depois.

## O que o acervo não cobre
- Teoria dos delineamentos: quadrado latino, látice, blocos incompletos e delineamentos em faixas não aparecem; o fatorial vem por exemplo, sem derivação.
- Pressupostos da ANOVA (normalidade, homocedasticidade, aditividade), com testes e transformações; só se vê raiz quadrada em perfilhos.
- Análise de covariância, modelos mistos, medidas repetidas e séries de experimentos; testes alternativos como Duncan, Scott-Knott e Dunnett.
- Cálculo do número de repetições e do tamanho da parcela; há só um exemplo de parcela de milho [480ac09b, p. 5-6].
- Modelos de platô (linear-platô, quadrático-platô) e critérios de dose econômica.
- Código [produto comercial] e R completo: há as saídas, não os programas, exceto o esquema do PROC PLAN [a91783ff].
- Conclusão agronômica nas saídas: quase nenhuma ficha tem. Parcela subdividida e várias análises de ensaios aparecem no acervo só em material de clientes ou pessoal, que não é público.

## Documentos para ler primeiro
| Documento | Pasta | Por que ler | id |
|---|---|---|---|
| Trabalho de DIC (docx) | aula ESALQ | DIC completo: sorteio, ANOVA, Tukey, [produto comercial] e R | a91783ff |
| Aula03-Experimentacao_em_Melhoramento.pdf | aula ESALQ | Princípios de experimentação | 480ac09b |
| Aula06-Tecnicas_Exp_e_a_LPC.pdf | aula ESALQ | VCU e critérios do ensaio | c29d64a5 |
| Aula04-Interacao_GxE.pdf | aula ESALQ | Interação genótipo x ambiente | 0e3394a0 |

{% endraw %}

[← sínteses](./) · [painel](../)
