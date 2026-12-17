---
layout: default
title: "algodão [fazenda] contraste"
description: "Saída de programa estatístico com a análise de contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo nome '[fazenda]' (no…"
---

# algodão [fazenda] contraste

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico com a análise de contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo nome "[fazenda]" (no nome do arquivo; o texto não o descreve). O experimento tem 8 tratamentos (T1 a T8) e 32 observações (4 repetições). A ANOVA de tratamento não é significativa (F = 0,248; p = 0,9679). Os sete contrastes testados também não são significativos (p entre 0,358 e 0,840). O arquivo de origem indicado no texto é "algodão [fazenda] tukey.dbf", embora o título seja "contraste". O texto repete a mesma ANOVA duas vezes.

## Números, tabelas e recomendações
- ANOVA de TRATAMENTO (GL 7): SQ 3419,289850; QM 488,469979; F = 0,248; p = 0,9679. Erro GL 24, QM 1969,891054. CV = 13,95%; média geral 318,2662500; 32 observações.
- Contrastes (estimativa; erro padrão; p):
  - C1 (T1,T2,T3 vs T4,T5,T6): −4,92750; 18,11946952; p = 0,788.
  - C2 (T2,T3 vs T7,T8): 6,30750; 22,19172737; p = 0,779.
  - C3 (T4,T5,T6 vs T1,T7,T8): 9,13250; 18,11946952; p = 0,619.
  - C4 (T1,T4 vs T2,T5): −18,03875; 22,19172737; p = 0,424.
  - C5 (T1,T4 vs T3,T6): −13,51625; 22,19172737; p = 0,548.
  - C6 (T2,T5 vs T3,T6): 4,52250; 22,19172737; p = 0,840.
  - C7 (T7 vs T8): 29,39750; 31,38384182; p = 0,358.
- DMS Scheffé: 67,50171422 (contrastes 1 e 3); 82,67237830 (contrastes 2, 4, 5, 6); 116,91639862 (contraste 7).
- Os nomes dos tratamentos (T1 a T8) não aparecem no trecho.

## Métodos e fórmulas
Contrastes com coeficientes 1, −1 e 0 entre tratamentos, com coeficientes positivos e negativos divididos pelo número de tratamentos em cada lado (o texto indica a divisão por 3 ou 2 ou 1). Teste F e teste de Scheffé para cada contraste.

## Aplicação prática
Pelo que está no texto, nenhum dos contrastes entre tratamentos difere significativamente para produtividade. O documento não tira conclusão agronômica.

## Termos de busca
contraste algodão [fazenda]; PRODUTIVID algodão contrastes; Scheffé algodão; análise de variância tratamento algodão; CV 13,95 algodão; comparação de tratamentos algodão não significativa; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
