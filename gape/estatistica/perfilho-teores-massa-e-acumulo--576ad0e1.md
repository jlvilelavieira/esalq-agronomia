---
layout: default
title: "perfilho teores massa e acumulo"
description: "Saída de programa estatístico (análise de variância e regressão) de um experimento com doses de 0, 10, 15 e 20 (unidade não consta), 20 observações por…"
---

# perfilho teores massa e acumulo

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** —
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–829 de 4856)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico (análise de variância e regressão) de um experimento com doses de 0, 10, 15 e 20 (unidade não consta), 20 observações por variável (5 blocos x 4 doses). Analisa perfilhos, massa de parte aérea e de raiz, teores de N, P, K, Ca, Mg, En, Fe e acúmulo. Na parte lida, a única resposta com efeito de dose significativo é o cálcio. Leitura parcial: o texto vai só até a variável FE1, e o restante (acúmulo e demais variáveis) não foi lido.

## Números, tabelas e recomendações
Teste F de dose (valor p entre parênteses), média geral e CV%:
- PERFILHOS: p = 0,7581; média 3,95; CV 37,12%.
- AEREA1_KG_ (massa parte aérea, kg): p = 0,4557; média 0,04259 kg; CV 21,80%.
- RAIZ2_KG_V (massa de raiz, kg): p = 0,4756; média 0,02053; CV 22,35%.
- N1: p = 0,1893; média 9,54; CV 18,86%. Regressão linear com b1 = −0,117029 (p = 0,0471), R² 86,13%.
- P1: p = 0,6196; média 2,435; CV 10,69%.
- K1: p = 0,5023; média 16,18; CV 5,88%.
- **CA1 (cálcio): p = 0,0002 (Fc 12,009); média 4,915; CV 11,28%.** Médias observadas por dose: 5,66 (dose 0), 5,34 (10), 4,96 (15), 3,70 (20). Regressão linear: Ŷ = 5,911429 − 0,088571·dose, R² 77,51%, p = 0,0001. Com termo quadrático, b2 = −0,0076 (p = 0,0152) e R² 98,01%.
- MG1: p = 0,3967; média 1,685; CV 18,22%.
- EN1: p = 0,7012; média 2,87; CV 11,98%.
- FE1: p = 0,9835; média 79,65; CV 21,06%.

Nas variáveis não significativas a tabela de regressão é apresentada mesmo assim (ex.: N1, b1 p = 0,0471 com ANOVA não significativa; leia com cautela).

## Métodos e fórmulas
Modelo da saída: regressão sequencial de b0 + b1·X (linear) e b0 + b1·X + b2·X² (quadrático), com decomposição Tipo I (b1, b2, desvio). Coeficientes de determinação R² em porcentagem; "Média harmônica do número de repetições (r)" = 5; erro padrão de cada média = √(QM erro / r).

## Aplicação prática
Para perfilhos, massas e a maioria dos teores, o texto lido não mostra efeito de dose. Para cálcio, há redução com a dose. O restante do documento (acúmulo e variáveis após FE1) precisa de nova leitura para ficha completa.

## Termos de busca
análise de variância dose; perfilhos; massa aérea raiz kg; teores N P K Ca Mg; cálcio decresce com dose; regressão linear quadrática; R² CV%; Tipo I sequencial; acúmulo de nutrientes; estatística [empresa].

{% endraw %}

[← Estatistica](./) · [GAPE](../) · [painel](../../)
