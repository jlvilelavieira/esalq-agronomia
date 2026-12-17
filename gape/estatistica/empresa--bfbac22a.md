---
layout: default
title: "[empresa]"
description: "Saída de análise de variância conjunta dos dois solos (arenoso e argiloso) do experimento [empresa], com 7 tratamentos, 2 coletas e 112 observações.…"
---

# [empresa]

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** —
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–958 de 2142)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de análise de variância conjunta dos dois solos (arenoso e argiloso) do experimento [empresa], com 7 tratamentos, 2 coletas e 112 observações. Analisa MASSA_MS e TEOR_DE_P_, com Tukey e desdobramentos. Na parte lida, a massa seca e o teor de P diferem entre solos, entre coletas e entre tratamentos, com interação tratamento x solo significativa nas duas. Leitura parcial: o texto vai só até o Tukey do desdobramento de SOLO dentro de TRATAMENTO para TEOR_DE_P_; o restante (acúmulo de P e demais desdobramentos) não foi lido.

## Números, tabelas e recomendações
**MASSA_MS** (média geral 0,0185901; CV 12,93%)
- Efeitos (valor p): COLETA, TRATAMENTO, SOLO, TRATAMENTO x SOLO, TRATAMENTO x COLETA e COLETA x SOLO, todos 0,0000.
- Coleta: 2 = 0,017408 (a1); 1 = 0,019772 (a2).
- Solo: arenoso = 0,014523 (a1); argiloso = 0,022658 (a2).
- Tratamento (Tukey, DMS 0,00256): 1 = 0,007328 (a1); demais de 0,019751 a 0,021006 (a2).

**TEOR_DE_P_** (média geral 2,4804464; CV 26,27%)
- Efeitos (valor p): COLETA 0,0000; TRATAMENTO 0,0000; SOLO 0,0000; TRATAMENTO x SOLO 0,0000; TRATAMENTO x COLETA 0,0293; COLETA x SOLO 0,2841 (não significativo).
- Coleta: 2 = 1,878393 (a1); 1 = 3,082500 (a2).
- Solo: argiloso = 1,655536 (a1); arenoso = 3,305357 (a2).
- Tratamento (Tukey, DMS 0,694820): 1 = 0,910625 (a1); 7 = 2,001250; 4 = 2,327500; 5 = 2,351250; 6 = 2,598750 (a2); 2 = 3,445000; 3 = 3,728750 (a3).
- Dentro de SOLO arenoso (DMS 0,9826): tratamento 1 = 1,006250 (a1), tratamento 2 = 4,746250 e 3 = 5,373750 (a4). Dentro de SOLO argiloso: tratamento 1 = 0,815 (a1); 5, 4, 6 e 7 ficam em a1 a2 (1,49 a 1,75); tratamentos 3 = 2,083750 e 2 = 2,143750 formam o grupo a2.
- Dentro de tratamento 1, arenoso x argiloso não diferem (p = 0,5586).

## Métodos e fórmulas
Análise fatorial de três fatores (coleta, tratamento e solo) com desdobramentos de cada fator dentro dos outros dois; Tukey NMS 0,05; erro padrão de média = √(QM erro / r), com r = 56 para coleta e solo e r = 16 para tratamento na análise conjunta.

## Aplicação prática
O tratamento 1 tem o menor valor de massa seca e de teor de P nos dois solos. Entre os solos, o argiloso tem menos P no tecido, e o arenoso tem mais P. Para interpretar as doses e o manejo, é preciso a descrição dos tratamentos, que não aparece na parte lida.

## Termos de busca
[empresa]; análise conjunta solos arenoso argiloso; massa seca MASSA_MS; teor de P TEOR_DE_P_; tratamento x solo; tratamento x coleta; Tukey desdobramento solo; interação significativa; fósforo no tecido; CV 12,93%.

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
