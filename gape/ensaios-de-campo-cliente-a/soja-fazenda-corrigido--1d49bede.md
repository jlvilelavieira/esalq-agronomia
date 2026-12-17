---
layout: default
title: "soja [fazenda] corrigido"
description: "Saída de análise estatística (ANOVA, teste Tukey e regressão) para a variável PRODUTIVID de um experimento com soja, cultivar [fazenda], com 32…"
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
Saída de análise estatística (ANOVA, teste Tukey e regressão) para a variável PRODUTIVID de um experimento com soja, cultivar [fazenda], com 32 observações. Fatores: época (EPOCA: PP e V4), DOSE (0, 50, 100 e 150) e BLOCO (A–D). A interação EPOCA×DOSE é altamente significativa, e o efeito de dose depende da época: em PP a dose importa; em V4 também, mas com outro padrão. A saída não traz recomendação de dose.

## Números, tabelas e recomendações
- ANOVA (sem transformação): EPOCA×DOSE F = 18,354, p = 0,0000; EPOCA F = 0,151, p = 0,7015; DOSE F = 8,821, p = 0,0005; BLOCO F = 1,631, p = 0,2122. CV 8,57%; média geral 2960,9390625.
- Época dentro de cada dose (PP × V4): dose 0, PP 3075,9275 e V4 3003,705 (p = 0,6912); dose 50, PP 2244,445 (a1) e V4 3052,78 (a2), F = 20,316, p = 0,0002; dose 100, PP 3397,225 (a2) e V4 2353,705 (a1), F = 33,858, p = 0,0000; dose 150, PP 3195,835 e V4 3363,89 (p = 0,3594).
- Dose dentro de PP: F = 15,979, p = 0,0000. Dose dentro de V4: F = 11,196, p = 0,0001.
- Regressão em dose, PP: quadrática b0 2909,005875, b1 −6,426383, b2 0,063009 (p = 0,0215), R² 27,71%. Linear b1 = 3,025005 (p = 0,0144), R² 14,84%.
- Regressão em dose, V4: quadrática b0 3126,5755, b1 −13,65369 (p = 0,0025), b2 0,096111 (p = 0,0011), R² 44,10%. Linear: R² 1,35%.
- Tukey EPOCA (geral): V4 2943,52 e PP 2978,358125 (mesma letra).
- Tukey BLOCO: A 2836,92375; D 2903,935; C 3004,8625; B 3098,035 (todos a1).
- Médias observadas por dose: 0 = 3039,81625; 50 = 2648,6125; 100 = 2875,465; 150 = 3279,8625.
- Unidade da produtividade não consta.

## Aplicação prática
Os dados mostram que a resposta à dose na [fazenda] é diferente conforme a época: em PP, a dose 50 cai e a dose 100 sobe; em V4, a dose 100 cai. O texto não traz conclusão agronômica; o resultado é o padrão estatístico.

## Termos de busca
soja [fazenda], produtividade, ANOVA, Tukey, interação época dose, época PP V4, dose 0 50 100 150, regressão quadrática dose, bloco, CV 8,57, estatística [grupo agrícola], dados corrigidos [fazenda]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
