---
layout: default
title: "soja [fazenda]"
description: "Saída de análise de variância (ANOVA) de um experimento fatorial de soja com dois fatores: ÉPOCA (PP e V4) e DOSE (0, 50, 100 e 150), com BLOCO (A, B, C,…"
---

# soja [fazenda]

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–860 de 2696)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise de variância (ANOVA) de um experimento fatorial de soja com dois fatores: ÉPOCA (PP e V4) e DOSE (0, 50, 100 e 150), com BLOCO (A, B, C, D) e 32 observações. O trecho lido cobre três variáveis: GRAO_PLANT, VAGENS_PLA e PRODUTIVID. Para as duas primeiras não há efeito significativo; para PRODUTIVID há efeito de DOSE (p = 0,0021) e efeito marginal de ÉPOCA (p = 0,0678). O restante do arquivo (linhas 861 a 2696) não foi lido.

## Números, tabelas e recomendações
- GRAO_PLANT: média geral 200,3021875; CV 21,38%; efeitos não significativos (ÉPOCA p = 0,7407; DOSE p = 0,2299; ÉPOCA*DOSE p = 0,7023). Regressão de DOSE: R² = 40,98% (linear) e 98,73% (quadrática), sem termos significativos (p entre 0,1156 e 0,1813). (linhas 17–70)
- VAGENS_PLA: média geral 77,7881250; CV 21,08%; sem efeito significativo (DOSE p = 0,2669). (linhas 401–415)
- PRODUTIVID: média geral 3719,1728125; CV 8,67%; ÉPOCA p = 0,0678; DOSE p = 0,0021; BLOCO p = 0,7164; ÉPOCA*DOSE p = 0,4943. (linhas 785–799)
  - Teste de Tukey, ÉPOCA: V4 = 3609,388125 (a1); PP = 3828,957500 (a2); DMS 196,198625425699.
  - Médias observadas de PRODUTIVID por DOSE: 0 = 3419,595; 50 = 4117,54375; 100 = 3751,900; 150 = 3587,6525.
  - Regressão de PRODUTIVID sobre DOSE (linhas 835–859): modelo quadrático b0 = 3482,844437; b1 = 13,210001 (p = 0,0013); b2 = -0,086220 (p = 0,0011); R² = 70,01%. Modelo linear: R² = 0,36%.
- Médias de BLOCO de VAGENS_PLA: A 71,5075; B 71,80875; C 81,59625; D 86,24 (linhas 511–514).
- A unidade das variáveis não aparece no trecho lido.

## Métodos e fórmulas
Análise pelo esquema: ANOVA fatorial (FV, GL, SQ, QM, Fc, Pr>Fc), teste de Tukey (DMS, NMS) para ÉPOCA e BLOCO, desdobramento de ÉPOCA dentro de DOSE e de DOSE dentro de ÉPOCA, e regressão polinomial com modelos reduzidos sequenciais (b1 = X, b2 = X²) e soma de quadrados Tipo I. Os desdobramentos usam codificação (DOSE 1=0, 2=50, 3=100, 4=150; ÉPOCA 1=PP, 2=V4).

## Termos de busca
estatística soja [fazenda]; ANOVA fatorial soja época dose; regressão quadrática dose soja produtividade; teste Tukey soja épocas PP V4; GRAO_PLANT VAGENS_PLA PRODUTIVID; CV soja dose 0 50 100 150; desdobramento época dentro de dose; [grupo agrícola] estatística soja [fazenda].

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
