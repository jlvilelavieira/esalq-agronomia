---
layout: default
title: "algodão [fazenda] corrigido"
description: "Saída de programa estatístico para duas variáveis, K_FOLHA_ e PRODUTIVID, de um experimento de algodão identificado pelo nome '[fazenda] corrigido' (no…"
---

# algodão [fazenda] corrigido

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–865 de 1377)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para duas variáveis, K_FOLHA_ e PRODUTIVID, de um experimento de algodão identificado pelo nome "[fazenda] corrigido" (no nome do arquivo; o texto não o descreve). O desenho tem época (D10, D30, PP), dose (0, 50, 100, 150), bloco (A, B, C, D) e 48 observações. Em K_FOLHA_, só o bloco é significativo (p = 0,0370). Em PRODUTIVID, nenhum fator é significativo na ANOVA, mas a regressão linear de dose tem b1 significativo (p = 0,0380; R² = 77,51%). A leitura parou na linha 865 de 1377; o restante não foi lido. O arquivo de origem indicado no texto é "Algodão [fazenda] corrigido.dbf".

## Números, tabelas e recomendações
Variável K_FOLHA_ (sem transformação):
- ANOVA: EPOCA F = 0,505 (p = 0,6083); DOSE F = 0,341 (p = 0,7961); EPOCA×DOSE F = 0,816 (p = 0,5654); BLOCO F = 3,172 (p = 0,0370). CV = 14,87%; média geral 26,2070833; 48 observações.
- Época (Tukey, DMS 2,9307368): D30 25,691250 (a1); PP 25,936250 (a1); D10 26,993750 (a1).
- Regressão linear de DOSE: K_FOLHA_ = 26,319083 − 0,001493·X (R² = 2,16%, p = 0,8829). Médias observadas em X = 0, 50, 100, 150: 26,630000; 25,433333; 26,859167; 25,905833.
- Bloco (Tukey, DMS 3,7941883): D 24,205000 (a1); C 25,744167 (a1 a2); A 25,892500 (a1 a2); B 28,986667 (a2).
- Desdobramento de época dentro de dose: sem diferença significativa (p = 1,0000; 0,6421; 0,1514; 0,5904). Desdobramento de dose dentro de época: D10 p = 0,5059; D30 p = 0,6391; PP p = 0,6099.

Variável PRODUTIVID (sem transformação):
- ANOVA: EPOCA F = 0,777 (p = 0,4679); DOSE F = 2,009 (p = 0,1318); EPOCA×DOSE F = 0,296 (p = 0,9345); BLOCO F = 1,631 (p = 0,2010). CV = 4,14%; média geral 288,5189583.
- Época (Tukey, DMS 8,9915371): PP 286,961875 (a1); D30 287,033125 (a1); D10 291,561875 (a1).
- Regressão linear de DOSE: PRODUTIVID = 283,514583 + 0,066725·X (b1 p = 0,0380; R² = 77,51%). Médias observadas em X = 0, 50, 100, 150: 283,465000; 285,276667; 293,484167; 291,850000. A regressão quadrática tem b1 p = 0,2811, b2 p = 0,6210 e R² = 81,64%.
- Desdobramento de DOSE dentro de época (cod. 1 = D10, 2 = D30, 3 = PP): D10 p = 0,3009 (regressão linear com b1 p = 0,0840, R² = 83,71%); D30 p = 0,4578; PP p = 0,7167.
- Desdobramento de época dentro de dose: sem diferença significativa nas doses 50, 100 e 150 (p = 0,7723; 0,4623; 0,5380). Na dose 0 o programa mostra SQ = 0 (p = 1,0000).
- Bloco: Tukey não foi lido no trecho (linhas após 865).

## Métodos e fórmulas
Análise de variância com teste de Tukey para época e bloco; regressão polinomial de dose com soma de quadrados tipo I e desvio; desdobramentos de época e dose.

## Aplicação prática
Saída para consulta dos resultados. O texto não traz conclusão agronômica.

## Termos de busca
algodão [fazenda] regressão dose; PRODUTIVID algodão [fazenda]; K_FOLHA_ bloco algodão; ANOVA algodão época dose; regressão linear dose produtividade algodão; teste Tukey época algodão; desdobramento época dentro de dose; CV 4,14 algodão; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
