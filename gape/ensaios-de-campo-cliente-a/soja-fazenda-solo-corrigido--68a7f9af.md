---
layout: default
title: "soja [fazenda] solo corrigido"
description: "Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão corrigida, com 32 observações.…"
---

# soja [fazenda] solo corrigido

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise estatística (ANOVA, teste Tukey e regressão) de um experimento com soja, cultivar [fazenda], versão corrigida, com 32 observações. Analisa duas variáveis de teor de K por faixa: K_0_20 e K_20_40. O arquivo analisado tem outro nome ("soja [fazenda].dbf"), e o nome do RTF sugere análise de solo, mas o texto não diz a natureza das variáveis nem as unidades. Fatores: época (EPOCA: PP e V4), dose (0, 50, 100 e 150) e bloco (A–D). Em K_0_20, só a dose é significativa. Em K_20_40, dose e a interação época×dose são significativas.

## Números, tabelas e recomendações
- K_0_20: média geral 0,62875; CV 12,87%. Pr>Fc: dose 0,0241 (F 3,860); época 0,9975; bloco 0,8267; época×dose 0,4622. Regressão linear em dose: b1 = 0,000610 (p = 0,0267), R² 49,06%. Médias por dose: 0 = 0,565; 50 = 0,6625; 100 = 0,600; 150 = 0,6875.
- K_20_40: média geral 0,9053125; CV 14,76%. Pr>Fc: dose 0,0000 (F 20,684); época 0,0843; bloco 0,6599; época×dose 0,0278 (F 3,702). Tukey época: PP 0,8625 (a1) e V4 0,948125 (a2).
- K_20_40, regressão linear em dose: b1 = 0,003178 (p < 0,0001), R² 91,07%. Quadrática: b2 = 0,000022 (p = 0,0292), R² 99,90%. Médias por dose: 0 = 0,725; 50 = 0,7625; 100 = 0,9375; 150 = 1,19625.
- K_20_40, época dentro de dose: dose 0 e 50 e 100 sem diferença (p = 1,0000; 0,4364; 0,4364); dose 150, PP 1,025 (a1) e V4 1,3675 (a2), p = 0,0016.
- K_20_40, dose dentro de PP: F 5,737, p = 0,0048; PP: 0 = 0,725 (a1), 50 = 0,725 (a1), 100 = 0,975 (a2), 150 = 1,025 (a2). Dose dentro de V4: F 18,650, p < 0,0001; V4: 0 = 0,725 (a1), 50 = 0,80 (a1), 100 = 0,90 (a1), 150 = 1,3675 (a2).
- Unidades das variáveis não constam.

## Aplicação prática
O teor de K na faixa 20-40 sobe com a dose, com a diferença entre épocas aparecendo só na dose 150. Na faixa 0-20, a dose é significativa (p = 0,0241), mas a resposta é pequena em magnitude: a média vai de 0,565 a 0,6875. O texto não traz critério de interpretação nem recomendação.

## Termos de busca
soja [fazenda], K 0-20, K 20-40, potássio por faixa, teor de K, ANOVA, Tukey, época PP V4, dose 0 50 100 150, interação época dose, regressão dose, bloco, CV 12,87, CV 14,76, estatística [grupo agrícola], solo corrigido

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
