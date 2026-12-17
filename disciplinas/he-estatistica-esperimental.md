---
layout: default
title: "Estatística Experimental: resumo do acervo"
description: "Pasta de origem: ESALQ/Estatistica Esperimental/ · 1 documento neste resumo · período do material: 2014 (trabalho de 04/09/2014; arquivo modificado em…"
---

# Estatística Experimental: resumo do acervo

{% raw %}

Pasta de origem: `ESALQ/Estatistica Esperimental/` · 1 documento neste resumo · período do material: 2014 (trabalho de 04/09/2014; arquivo modificado em 23/09/2014)

## Visão geral

A pasta tem um único documento: o Trabalho 2 da disciplina Estatística Experimental, datado de Piracicaba, 04/09/2014 [a91783ff, p. 1]. O trabalho mostra um delineamento inteiramente casualizado (DIC) com 5 tratamentos (A a E) e 6 repetições (30 parcelas), feito em SAS e R. O tema do experimento é a produção de milho, medida em "prod", sem unidade informada no documento. Os tratamentos não estão descritos: o texto só os chama de A a E. O documento não traz nomes de professores nem autores.

## Conteúdo por tema

### Delineamento inteiramente casualizado: sorteio dos tratamentos

O trabalho usa o SAS para gerar as parcelas e atribuir os tratamentos. O programa de casualização cria 5 tratamentos com 6 parcelas cada e numera as parcelas de 1 a 30 [a91783ff, p. 1]. Para a casualização, usa-se o PROC PLAN com um fator de 30 níveis em ordem aleatória [a91783ff, p. 1]. O croqui final mostra cada parcela com seu tratamento [a91783ff, p. 1].

### Análise exploratória por tratamento

Para cada tratamento, o PROC UNIVARIATE dá momentos, medidas de posição e dispersão, testes de localização, quantis, observações extremas, diagrama de ramo e folhas, boxplot e gráfico de probabilidade normal [a91783ff, p. 1].

Estatísticas descritivas da produção (n = 6 por tratamento) [a91783ff, p. 1-2]:

| Tratamento | Média | Desvio-padrão | Mediana | Amplitude |
|---|---|---|---|---|
| A | 245,67 | 48,79 | 221,5 | 118 |
| B | 159,67 | 49,48 | 154,5 | 128 |
| C | 80,50 | 15,60 | 76,5 | 37 |
| D | 190,17 | 75,37 | 207,0 | 167 |
| E | 152,83 | 37,97 | 141,5 | 104 |

Os valores brutos ficam entre 63 (C) e 324 (A). Os desvios-padrão variam de 15,60 (C) a 75,37 (D).

### Análise de variância e comparação de médias

A ANOVA (PROC GLM) tem fonte de variação, graus de liberdade e quadrados [a91783ff, p. 2-3]:

| Fonte | GL | Soma de quadrados | Quadrado médio | F | Pr > F |
|---|---|---|---|---|---|
| Tratamento | 4 | 86.725,53 | 21.681,38 | 8,89 | 0,0001 |
| Erro | 25 | 60.973,83 | 2.438,95 | | |
| Total corrigido | 29 | 147.699,37 | | | |

R² = 0,587; coeficiente de variação = 29,79%; raiz do QMe = 49,39; média geral = 165,77 [a91783ff, p. 3].

Teste de Tukey (HSD), α = 0,05, GL do erro = 25, valor crítico da amplitude studentizada = 4,15336, diferença mínima significativa = 83,739 [a91783ff, p. 3]. Agrupamento:

- A (245,67): grupo "a", isolado de B, C e E.
- D (190,17): grupos "a" e "b", ou seja, igual a A e a B.
- B (159,67): grupos "b" e "c", igual a D e E.
- E (152,83): grupos "b" e "c", igual a B.
- C (80,50): grupo "c", diferente de A, D e B.

A diferença entre A e B (86,0) supera a diferença mínima significativa (83,7). A diferença entre A e E (92,8) também. A ANOVA com R mostra o mesmo resultado (Pr(>F) = 0,0001313) [a91783ff, p. 4].

## Números, tabelas e recomendações

- Média geral da produção: 165,77 (unidade não informada) [a91783ff, p. 3].
- F do tratamento: 8,89 com 4 e 25 GL; p = 0,0001 [a91783ff, p. 3].
- Diferença mínima significativa (Tukey, α = 0,05): 83,739 [a91783ff, p. 3].
- CV = 29,79%, R² = 0,587 [a91783ff, p. 3].

## Fórmulas e métodos

- Modelo do DIC: a ANOVA usa a soma de quadrados do modelo (tratamento) e do erro, com a decomposição padrão. O documento não escreve o modelo em forma matemática.
- Teste de Tukey: diferença mínima significativa = q × √(QMe / r), com q = 4,15336 para α = 0,05 e GL = 25; QMe = 2.438,953; r = 6 [a91783ff, p. 3]. Cálculo aqui conferido: 4,15336 × √(2.438,953 / 6) ≈ 83,74, igual ao valor do SAS.
- Casualização: PROC PLAN, com fator "parc" de 30 níveis em ordem aleatória [a91783ff, p. 1].
- Análise exploratória: PROC UNIVARIATE por tratamento, com teste t, teste de sinais, teste de postos sinalizados, quantis e gráfico de probabilidade normal [a91783ff, p. 1-2].

## Questões de prova e exercícios

O documento é um trabalho resolvido. Não há enunciado escrito, apenas as saídas de SAS e R. As questões que ele responde são: a casualização das parcelas, a análise exploratória por tratamento, a ANOVA e o teste de médias. Não há resposta escrita em texto. Os valores de saída são a resposta.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| a91783ff | EXPERIMENTAL 2.docx | Trabalho 2: DIC com 5 tratamentos e 6 repetições, em SAS e R (2014) | integral |

Único documento da pasta.

## Termos de busca

estatística experimental, delineamento inteiramente casualizado, DIC, casualização, aleatorização, PROC PLAN, PROC GLM, PROC UNIVARIATE, ANOVA, análise de variância, teste de Tukey, diferença mínima significativa, coeficiente de variação, R², quadrado médio do erro, análise exploratória, boxplot, teste de normalidade, SAS, R, produção de milho, tratamentos, repetições, parcelas, croqui, esquema de sorteio

{% endraw %}

[← disciplinas](./) · [painel](../)
