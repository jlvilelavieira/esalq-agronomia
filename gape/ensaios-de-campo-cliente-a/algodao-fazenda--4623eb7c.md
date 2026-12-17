---
layout: default
title: "algodão [fazenda]"
description: "Saída de programa estatístico para duas variáveis, EXTRUTURAS e EXTRUTURA2, de um experimento de algodão identificado pelo nome '[fazenda]' (no nome do…"
---

# algodão [fazenda]

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–874 de 3658)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para duas variáveis, EXTRUTURAS e EXTRUTURA2, de um experimento de algodão identificado pelo nome "[fazenda]" (no nome do arquivo; o texto não o descreve). O desenho tem época (D10, D30, PP), dose (0, 50, 100, 150), bloco (A, B, C, D) e 48 observações. Em EXTRUTURAS, só o bloco é significativo (p = 0,0442). Em EXTRUTURA2, nenhum fator é significativo. A leitura parou na linha 874 de 3658; o restante do arquivo, que é muito maior, não foi lido. O arquivo de origem indicado no texto é "algodão [fazenda].dbf".

## Números, tabelas e recomendações
Variável EXTRUTURAS (sem transformação):
- ANOVA: EPOCA F = 0,508 (p = 0,6066); DOSE F = 1,398 (p = 0,2608); BLOCO F = 3,007 (p = 0,0442); EPOCA×DOSE F = 0,379 (p = 0,8869). CV = 8,79%; média geral 13,2652083; 48 observações.
- Época (Tukey, DMS 0,8766414): D30 13,029375 (a1); D10 13,345625 (a1); PP 13,420625 (a1).
- Regressão linear de DOSE: b0 13,150583; b1 0,001528 (p = 0,6150); R² = 6,15%.
- Bloco (Tukey, DMS 1,1349168): A 12,725000 (a1); D 12,872500 (a1 a2); C 13,466667 (a1 a2); B 13,996667 (a2).
- Desdobramento de época dentro de dose: sem diferença significativa (p = 1,0000; 0,2639; 0,8035; 0,9488).
- Desdobramento de dose dentro de época: D10 p = 0,5778; D30 p = 0,9474; PP p = 0,2673.

Variável EXTRUTURA2 (sem transformação):
- ANOVA: EPOCA F = 0,302 (p = 0,7410); DOSE F = 0,771 (p = 0,5187); BLOCO F = 0,196 (p = 0,8982); EPOCA×DOSE F = 0,966 (p = 0,4632). CV = 13,51%; média geral 7,6460417.
- Época (Tukey, DMS 0,7765563): D30 7,498125 (a1); D10 7,658750 (a1); PP 7,781250 (a1).
- Regressão linear de DOSE: b1 0,000252 (p = 0,9254); R² = 0,39%.
- Regressão quadrática de DOSE: R² = 79,07%, b1 p = 0,1961, b2 p = 0,1866.
- Desdobramento de DOSE dentro de época (cod. 1 = D10, 2 = D30, 3 = PP): ANOVA D10 p = 0,1716; D30 p = 0,6437; PP p = 0,7694.
- Dentro de época D10: regressão linear de dose com b1 = −0,003750 (p = 0,4226; R² = 12,45%). Regressão quadrática com b0 = 7,405000; b1 = 0,028350 (p = 0,0888); b2 = −0,000214 (p = 0,0461); R² = 93,55%. Médias observadas: 7,472500 (dose 0); 8,085000 (50); 8,302500 (100); 6,775000 (150).
- Dentro de época D30, não há regressão significativa (linear p = 0,3992; quadrática b2 p = 0,4343). A regressão para PP começa na linha 857 e não foi concluída no trecho lido.
- Bloco (Tukey, DMS 1,0053447): B 7,475000; A 7,615000; C 7,717500; D 7,776667 (todos a1).

## Métodos e fórmulas
Análise de variância com teste de Tukey para época e bloco; regressão polinomial de dose com soma de quadrados tipo I; desdobramentos de época e dose.

## Aplicação prática
Saída para consulta dos resultados. O trecho lido não traz conclusão agronômica escrita.

## Termos de busca
algodão [fazenda] EXTRUTURAS; EXTRUTURA2 algodão; ANOVA algodão bloco 3,007; regressão dose algodão [fazenda]; teste Tukey época dose algodão; desdobramento época dentro de dose; CV 8,79 algodão; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
