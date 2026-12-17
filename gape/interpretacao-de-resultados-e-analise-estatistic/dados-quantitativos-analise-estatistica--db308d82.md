---
layout: default
title: "Dados Quantitativos - Analise estatistica"
description: "Saída do programa SISVAR para a variável [fazenda] (sem transformação), de um experimento fatorial 6 x 4 (DOSE_N x DOSE_K2O) em 3 blocos, com 72…"
---

# Dados Quantitativos - Analise estatistica

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** —
- **Ano:** não consta (data de modificação do arquivo: 2014-09-16)
- **Leitura:** parcial (linhas 1–821 de 2689)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída do programa SISVAR para a variável [fazenda] (sem transformação), de um experimento fatorial 6 x 4 (DOSE_N x DOSE_K2O) em 3 blocos, com 72 observações. O arquivo foi usado como exemplo em aula de estatística do GAPE. Mostra ANOVA, regressões por dose e desdobramentos. A dose de N tem efeito forte e a de K2O, efeito fraco. A média geral é 194,88 e o CV é 6,49%. A leitura cobre só a ANOVA, as regressões de N e K e os desdobramentos até a dose de N = 240; o restante (N = 300 e demais tabelas) não foi lido.

## Números, tabelas e recomendações
- ANOVA (GL erro 46, QM erro 159,93): DOSE_N F = 18,223 (p < 0,0001); DOSE_K2O F = 1,888 (p = 0,1449); BLOCO F = 1,449 (p = 0,2453); DOSE_N x DOSE_K2O F = 0,688 (p = 0,7825).
- Níveis: DOSE_N = 0, 60, 120, 180, 240, 300 (r harmônico = 12); DOSE_K2O = 0, 30, 60, 90 (r harmônico = 18). Unidades não indicadas no arquivo.
- Regressão de DOSE_N (médias observadas: 169,02; 186,67; 193,38; 201,84; 206,17; 212,21):
  - Linear: y = 174,673 + 0,134706 x (R² = 94,14%).
  - Quadrática: y = 170,652 + 0,235238 x - 0,000335 x² (R² = 98,61%; b2 p = 0,0493); desvio da quadrática p = 0,739.
- Regressão de DOSE_K2O (médias observadas: 189,19; 198,75; 196,61; 194,97): linear não significativa (b1 = 0,050656, p = 0,2602; R² = 22,95%). Quadrática: y = 189,800 + 0,330600 x - 0,003110 x² (R² = 85,25%; b1 p = 0,0389; b2 p = 0,0667).
- Desdobramento de DOSE_N dentro de cada dose de K2O: efeito de N significativo em todos os níveis de K (K = 0: p = 0,0011; K = 30: p < 0,0001; K = 60: p = 0,0101; K = 90: p = 0,0033).
- Desdobramento de DOSE_K2O dentro de cada dose de N: sem efeito significativo para N = 0, 60, 120, 240 e 300 (p entre 0,55 e 0,99). Para N = 180 há efeito quadrático de K2O (p = 0,0596 no F geral; b1 = 0,943922 p = 0,0170; b2 = -0,011031 p = 0,0092; R² = 95,77%), com pico próximo de 43 kg ha-1 de K2O por cálculo a partir da equação.
- Teste de Tukey para BLOCO (DMS = 8,84; p = 0,05): médias 192,94; 193,23; 198,46, todas com a mesma letra.

## Métodos e fórmulas
- Modelos sequenciais reduzidos b0 + b1·X (linear) e b0 + b1·X + b2·X² (quadrática), com soma de quadrados Tipo I e teste de desvio da regressão.
- Desdobramento da interação com a codificação de cada nível.

## Aplicação prática
- Para a variável analisada, o N é o fator que responde; a regressão quadrática de N tem ajuste melhor que a linear.
- O K2O só mostra resposta com N = 180, e esse resultado não se repete nos outros níveis de N. O documento não comenta isso.

## Termos de busca
análise de variância SISVAR; regressão polinomial dose resposta; desdobramento de interação fatorial; teste de Tukey blocos casualizados; DOSE_N DOSE_K2O; [fazenda]; fatorial 6x4 nitrogênio potássio; coeficiente de variação 6,49%; saída estatística regressão quadrática; GAPE estatística experimental

{% endraw %}

[← Interpretação de resultados e análise estatística](./) · [GAPE](../) · [painel](../../)
