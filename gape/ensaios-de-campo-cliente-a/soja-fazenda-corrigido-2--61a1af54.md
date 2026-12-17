---
layout: default
title: "soja [fazenda] corrigido 2"
description: "Saída de análise estatística (ANOVA, teste Tukey e regressão) para a variável PRODUTIVID de um experimento com soja, cultivar [fazenda], com 32…"
---

# soja [fazenda] corrigido 2

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise estatística (ANOVA, teste Tukey e regressão) para a variável PRODUTIVID de um experimento com soja, cultivar [fazenda], com 32 observações. Fatores: DOSE (0, 50, 100 e 150), N_POCA (época, codificada 1 = PP e 2 = V4) e REP_ (repetição). O efeito de dose depende da época: a interação DOSE×N_POCA é significativa, e a dose altera a produtividade só dentro de PP.

## Números, tabelas e recomendações
- ANOVA (sem transformação): DOSE F = 4,920, p = 0,0096; N_POCA F = 1,017, p = 0,3247; DOSE×N_POCA F = 6,150, p = 0,0036; REP_ p = 0,2212. CV 10,87%; média geral 3018,8096875.
- Tukey para N_POCA: PP 2960,3025 e V4 3077,316875 (mesma letra, a1).
- Dose dentro de PP: F = 9,204, p = 0,0004. Dose dentro de V4: p = 0,1648.
- Época dentro de cada dose: dose 0 (3075,9275 nos dois, sem diferença); dose 50, PP 2244,445 (a1) × V4 3052,78 (a2), F = 12,135, p = 0,0022; dose 100, F = 6,260, p = 0,0207, com Tukey PP 3397,225 e V4 2816,67, ambas com letra a1 (letras não batem com o F significativo; confira); dose 150, p = 0,3122.
- Médias observadas por dose (PRODUTIVID): 0 = 3075,9275; 50 = 2648,6125; 100 = 3106,9475; 150 = 3243,75125.
- Regressão em dose (total): linear b1 = 1,923612 (p = 0,0779), R² 23,28%; quadrática b1 = −6,538169, b2 = 0,056412 (p = 0,0241), R² 63,32%.
- Unidade da produtividade não consta.

## Aplicação prática
Para a [fazenda], a resposta à dose depende da época de aplicação: em PP a dose muda a produtividade; em V4 não muda. O texto não dá recomendação de dose.

## Termos de busca
soja [fazenda], produtividade, ANOVA, Tukey, dose, época PP V4, interação dose época, regressão quadrática dose, CV 10,87, repetição, estatística [grupo agrícola], dados corrigidos 2

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
