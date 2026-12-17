---
layout: default
title: "soja [fazenda] corrigido"
description: "Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão corrigida, com 32 observações.…"
---

# soja [fazenda] corrigido

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão corrigida, com 32 observações. Analisa duas variáveis: produtividade (PRODUTIVID) e potássio na folha (K_NA_FOLHA). Fatores: época (EPOCA: PP e V4), dose (0, 50, 100 e 150) e bloco (A–D). Para produtividade, época e dose são significativas e a interação não é. A resposta à dose depende da época: em V4 a produtividade é maior que em PP nas doses 100 e 150. Para K na folha, a dose é significativa e há efeito linear crescente.

## Números, tabelas e recomendações
- PRODUTIVID: média geral 3814,3684375; CV 5,75%. Pr>Fc: época 0,0100 (F 8,016); dose 0,0008 (F 8,170); época×dose 0,1808; bloco 0,1233. Tukey época: PP 3704,58375 (a1) e V4 3924,153125 (a2).
- PRODUTIVID, regressão total em dose: linear b1 = −2,007637 (p = 0,0087), R² 34,18%; quadrática b1 = 5,213569 (p = 0,0436), b2 = −0,048141 (p = 0,0054), R² 73,48%.
- Médias observadas de PRODUTIVID por dose: 0 = 3800,3775; 50 = 4117,54375; 100 = 3751,9; 150 = 3587,6525.
- Época dentro de dose (PP × V4): dose 0 p = 1,0000 (3800,3775 nos dois); dose 50 p = 0,5593; dose 100 p = 0,0359 (PP 3578,0425 a1; V4 3925,7575 a2); dose 150 p = 0,0101 (PP 3368,3825 a1; V4 3806,9225 a2).
- Dose dentro de PP: F 7,562, p = 0,0013; quadrática b2 = −0,048082 (p = 0,0398), R² 79,86%. Dose dentro de V4: p = 0,0959.
- K_NA_FOLHA: média geral 23,4571875; CV 10,13%. Pr>Fc: época 0,3243; dose 0,0109 (F 4,770); época×dose 0,7035; bloco 0,1878. Tukey época: V4 23,033125 e PP 23,88125 (a1 nos dois).
- K_NA_FOLHA, regressão linear em dose: b1 = 0,020512 (p = 0,0126), R² 52,06%. Médias observadas: 0 = 21,58; 50 = 22,53375; 100 = 25,8075; 150 = 23,9075.
- Tukey de bloco (produtividade): C 3658,84 (a1); D 3816,35125 (a1 a2); B 3852,76875 (a1 a2); A 3929,51375 (a2).
- Unidades não constam.

## Aplicação prática
Na [fazenda], a época V4 rende mais que PP nas doses 100 e 150 e, em PP, a dose altera a produtividade. O texto não traz recomendação de dose.

## Termos de busca
soja [fazenda], produtividade, potássio na folha, K na folha, ANOVA, Tukey, interação época dose, época PP V4, dose 0 50 100 150, regressão quadrática dose, bloco, CV 5,75, estatística [grupo agrícola], dados corrigidos [fazenda]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
