---
layout: default
title: "soja acalanto"
description: "Saída de análise estatística (ANOVA com teste Tukey e regressão) de um experimento com soja, cultivar Acalanto, gerada a partir de arquivo .dbf. Analisa…"
---

# soja acalanto

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–863 de 2697)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de análise estatística (ANOVA com teste Tukey e regressão) de um experimento com soja, cultivar Acalanto, gerada a partir de arquivo .dbf. Analisa três variáveis: grãos por planta (GRAO_PLANT), vagens por planta (VAGENS_PLA) e produtividade (PRODUTIVID). Fatores: época (PP e V4), dose (0, 50, 100 e 150) e bloco (A–D), com 32 observações. Nas partes lidas, nenhum fator tem efeito significativo sobre grãos e vagens por planta. Para produtividade, só o bloco é significativo. A leitura foi parcial: o texto segue além da linha 863 com a análise de PRODUTIVID e outras partes.

## Números, tabelas e recomendações
- GRAO_PLANT (sem transformação): média geral 223,5390625; CV 18,47%. Pr>Fc: época 0,8038; dose 0,5699; bloco 0,3039; época×dose 0,9242. Médias de época: V4 221,703125 e PP 225,375 (mesma letra, a1). Regressão linear em dose: b1 = −0,155687 (p = 0,2464), R² 68,97%.
- VAGENS_PLA: média geral 95,4303125; CV 18,01%. Pr>Fc: época 0,9203; dose 0,8854; bloco 0,4148; época×dose 0,9926.
- PRODUTIVID: média geral 5376,7721875; CV 2,15%. Pr>Fc: época 0,7229; dose 0,2261; bloco 0,0105 (significativo); época×dose 0,5535. Médias de época: V4 5369,428125 e PP 5384,116250 (sem diferença). Regressão quadrática em dose com R² 99,83% (b2 p = 0,0563).
- Unidades das variáveis não constam.

## Aplicação prática
Para a cultivar Acalanto, nos dados lidos, o fator dose não explica diferenças em grãos nem em vagens por planta, nem em produtividade. A única fonte de variação significativa na produtividade é o bloco.

## Termos de busca
soja Acalanto, ANOVA, Tukey, regressão dose, grãos por planta, vagens por planta, produtividade soja, época PP V4, bloco, CV, estatística [grupo agrícola], saída estatística soja

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
