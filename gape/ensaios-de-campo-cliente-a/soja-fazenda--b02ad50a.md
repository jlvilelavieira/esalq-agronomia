---
layout: default
title: "soja [fazenda]"
description: "Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão original, com 32 observações. Analisa…"
---

# soja [fazenda]

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–864 de 2697)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão original, com 32 observações. Analisa três variáveis: grãos por planta (GRAO_PLANT), vagens por planta (VAGENS_PLA) e produtividade (PRODUTIVID). Fatores: época (EPOCA: PP e V4), dose (0, 50, 100 e 150) e bloco (A–D). Nas partes lidas, grãos e vagens por planta não mostram efeito de nenhum fator. Para produtividade, a dose é significativa, com resposta linear crescente. A leitura foi parcial: o texto continua a partir da linha 864, com o restante da análise de PRODUTIVID.

## Números, tabelas e recomendações
- GRAO_PLANT: média geral 96,4771875; CV 26,11%. Pr>Fc: época 0,8928; dose 0,6434; bloco 0,2477; época×dose 0,7453. Tukey época: V4 95,87 e PP 97,084375 (a1 nos dois). Regressão linear em dose: R² 0,51%.
- VAGENS_PLA: média geral 47,6784375; CV 24,96%. Pr>Fc: época 0,9790; dose 0,5754; bloco 0,2536; época×dose 0,8108.
- PRODUTIVID: média geral 2884,5493750; CV 16,45%. Pr>Fc: época 0,4932; dose 0,0180 (F 4,188); bloco 0,2772; época×dose 0,0567 (F 2,941). Tukey época: PP 2826,041875 e V4 2943,056875 (a1 nos dois).
- PRODUTIVID, regressão linear em dose: b0 2498,610625; b1 5,145850 (p = 0,0025); R² 93,60%. A quadrática tem b2 p = 0,9364, sem termo significativo.
- Médias observadas de PRODUTIVID por dose: 0 = 2538,8875; 50 = 2648,6125; 100 = 3106,94625; 150 = 3243,75125.
- Unidades não constam.

## Aplicação prática
Para a [fazenda], o aumento de dose se associa a maior produtividade nos dados lidos (resposta linear). A análise não traz recomendação de dose ótima.

## Termos de busca
soja [fazenda], produtividade, grãos por planta, vagens por planta, ANOVA, Tukey, dose linear, época PP V4, bloco, CV, estatística [grupo agrícola], dados originais [fazenda]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
