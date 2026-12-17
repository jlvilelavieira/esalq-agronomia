---
layout: default
title: "[empresa] [usina]"
description: "Saída de programa estatístico da variável ACUMU (perda acumulada de N) no experimento [usina], com 320 observações (8 tratamentos × 10 dias de coleta × 4…"
---

# [empresa] [usina]

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** não consta
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–947 de 3314)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico da variável ACUMU (perda acumulada de N) no experimento [usina], com 320 observações (8 tratamentos × 10 dias de coleta × 4 blocos). Traz ANOVA, Tukey por tratamento, regressões sobre o tempo (linear, quadrática e logarítmica) e a decomposição da interação por dia e por tratamento. A leitura cobre até o início da regressão do desdobramento para o código 3 (Ur 2); o restante (cerca de 2370 linhas) não foi lido.

## Números, tabelas e recomendações
- ANOVA: TRAT GL 7, SQ 452,299535, Fc 31,337, p 0,0000; DIAS GL 9, SQ 1732,923678, Fc 93,384; TRAT × DIAS GL 63, SQ 832,792955, Fc 6,411; BL GL 3, Fc 6,229, p 0,0004; erro GL 237, SQ 488,668504. CV = 85,77 %; média geral 1,6741350.
- Tukey por tratamento (DMS 0,982109583835943 com NMS 0,05; a segunda rodada com NMS 0,1 dá letras diferentes para Ur 2000): cont 0,056415; na 0,097492; Ur 1500 1,236573; Ur 2000 1,691987; Ur 850 1,794325; Ur 2 1,985485; Ur 530 2,618394; ur 3,912410.
- Regressão no tempo (dias 2 a 30): linear b0 −1,647757, b1 0,249766, R² 89,40 %; quadrática (b2 = 0,009619, p < 0,0001), R² 97,56 %; com log10 (b3 = −3,056004, p 0,0361), R² 98,08 %.
- Desdobramento por dia, Tukey por tratamento (dia 30, DMS 2,84208113625556): cont 0,119218 (a1); na 0,207498 (a1); Ur 1500 5,756290 (a2); Ur 2000 7,017355 (a2); Ur 850 7,418238 (a2 a3); Ur 2 8,023900 (a2 a3); Ur 530 10,179908 (a3); ur 13,567333 (a4).
- Dia 25: ur 12,062902 (a4); Ur 530 8,255578 (a3). Dia 20: ur 8,156750 (a4).
- Regressões por tratamento: Ur 530 (código 1) quadrática R² 96,79 %; Ur 2 (código 3) quadrática R² 98,49 % (b2 p 0,0003).
- Os códigos de tratamento e de dias estão listados no arquivo (ex.: 1 = Ur 530; 8 = ur; 6 = cont; 7 = na; 10 = dia 30).

## Métodos e fórmulas
- ANOVA fatorial com bloco, Tukey, regressão polinomial e logarítmica sobre o tempo, e teste de desvio (Tipo I).
- Unidade da variável ACUMU não consta.

## Aplicação prática
Confirma o padrão da perda acumulada: a ureia pura perde mais, e a diferença entre tratamentos aparece a partir de 16 dias. A regressão quadrática no tempo descreve bem a curva. As letras do Tukey mudam conforme o nível de significância, por isso confira o NMS antes de citar um agrupamento.

## Termos de busca
perda acumulada N [usina]; ACUMU; regressão quadrática tempo perda N; Tukey NBPT dias; interação tratamento dias; experimento [usina] volatilização; ureia 530 1500 2000 850; log10 regressão N; saída estatística [empresa] [usina]; CV 85,77

{% endraw %}

[← Estatistica](./) · [GAPE](../) · [painel](../../)
