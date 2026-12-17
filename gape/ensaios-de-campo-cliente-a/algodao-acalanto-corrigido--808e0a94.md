---
layout: default
title: "algodão acalanto corrigido"
description: "Saída de programa estatístico (análise de variância, teste de Tukey e regressão) para a variável K_FOLHA_ (o texto não define a variável) e para…"
---

# algodão acalanto corrigido

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–865 de 921)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico (análise de variância, teste de Tukey e regressão) para a variável K_FOLHA_ (o texto não define a variável) e para PRODUTIVID (produtividade) em um experimento de algodão com dois fatores: época (D10, D30, PP) e dose (valores 0, 50, 100 e 150 na variável independente). Há também o fator bloco (4 blocos, 48 observações). Os resultados visíveis mostram efeito significativo de dose sobre K_FOLHA_ (p = 0,0003) e efeito de bloco significativo para PRODUTIVID (p = 0,0089); a interação época × dose não é significativa nas duas variáveis. A leitura parou na linha 865 do arquivo; o restante (linhas 866–921) não foi lido.

## Estrutura dos dados e fatores
- Arquivo analisado de origem: `algodão acalanto corrigido.dbf` (indicado no texto).
- Fatores: EPOCA (D10, D30, PP), DOSE (0, 50, 100, 150), BLOCO (A, B, C, D).
- Codificação de dose na saída: 1 = 0; 2 = 50; 3 = 100; 4 = 150. A unidade da dose não consta no trecho lido.

## Números, tabelas e recomendações
Variável K_FOLHA_ (sem transformação):
- ANOVA: EPOCA F = 0,468 (p = 0,6303); DOSE F = 8,379 (p = 0,0003); EPOCA×DOSE F = 0,372 (p = 0,8912); BLOCO F = 0,743 (p = 0,5339). CV = 9,72%; média geral 23,8116667; 48 observações (linhas 18–32 do texto extraído).
- Médias de época (Tukey, DMS 1,7406665): PP 23,357500; D30 23,993125; D10 24,084375 (todas "a1", sem diferença).
- Regressão para DOSE, modelo linear: K_FOLHA_ = 25,628417 − 0,024223·X (R² = 65,34%; p do coeficiente linear = 0,0003). Médias observadas em X = 0, 50, 100, 150: 25,517500; 23,764167; 24,845000; 21,120000.
- Regressão quadrática: b0 25,135500; b1 0,005352 (p = 0,7997); b2 −0,000197 (p = 0,1496); R² = 74,00%.
- Soma de quadrados tipo I: b1 p = 0,000; b2 p = 0,150; desvio p = 0,015.
- Desdobramento de EPOCA dentro de DOSE: nenhuma diferença significativa (p entre 0,3553 e 1,0000).
- Desdobramento de DOSE dentro de EPOCA: D10 p = 0,2373; D30 p = 0,0432; PP p = 0,0081.
- Bloco (Tukey, DMS 2,2535): B 23,054167; A 23,695000; D 24,134167; C 24,363333 (todos "a1").

Variável PRODUTIVID (sem transformação):
- ANOVA: EPOCA F = 0,032 (p = 0,9690); DOSE F = 2,885 (p = 0,0503); EPOCA×DOSE F = 1,373 (p = 0,2542); BLOCO F = 4,550 (p = 0,0089). CV = 4,90%; média geral 273,8339583.
- Médias de época (DMS 10,0874671): D30 273,146875; D10 274,156250; PP 274,198750 (sem diferença).
- Regressão linear de DOSE: R² = 2,37%, sem significância (p = 0,6537).
- Regressão quadrática de DOSE: b1 0,202656 (p = 0,1041); b2 −0,001456 (p = 0,0691); R² = 43,17%.
- Desdobramento de DOSE dentro de EPOCA: D10 p = 0,0610; D30 p = 0,3279; PP p = 0,1749.
- Desdobramento de DOSE dentro de D10 (regressão quadrática): b2 p = 0,0219; R² = 92,13%; médias observadas 261,48 (dose 0), 276,70 (50), 287,75 (100), 270,695 (150).

## Métodos e fórmulas
Modelo de regressão polinomial de DOSE ajustado sequencialmente (b0 + b1·X + b2·X²), com soma de quadrados tipo I (b1, b2 e desvio da linear). O texto não traz a fórmula de forma explícita além dos coeficientes estimados.

## Aplicação prática
Saída para consulta dos resultados. Os valores de K_FOLHA_ e PRODUTIVID são os apresentados no trecho lido; não há conclusão agronômica escrita no documento.

## Termos de busca
análise de variância algodão K_FOLHA_ PRODUTIVID; teste Tukey época dose; regressão polinomial dose algodão; desdobramento interação época dose; CV coeficiente de variação algodão; potássio folha algodão dose; acalanto algodão estatística; Tukey bloco algodão; regressão quadrática dose produtividade algodão

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
