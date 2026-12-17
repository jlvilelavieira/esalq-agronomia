---
layout: default
title: "algodão [fazenda] regressão"
description: "Saída de programa estatístico para a variável PRODUTIVID de um experimento de algodão identificado pelo nome '[fazenda]' (no nome do arquivo; o texto não…"
---

# algodão [fazenda] regressão

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–868 de 995)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para a variável PRODUTIVID de um experimento de algodão identificado pelo nome "[fazenda]" (no nome do arquivo; o texto não o descreve). O desenho tem época (D15, PAR, PP), dose (0, 60, 120, 140, 200 e 260; unidade não consta), bloco (A, B, C, D) e 36 observações. Na ANOVA, só o bloco é significativo (p < 0,0001). Época, dose e a interação não são. A regressão de dose não é significativa no modelo linear (p = 0,4207) nem no quadrático, e o desvio é não significativo (p = 0,157). A leitura parou na linha 868 de 995; o restante não foi lido. O arquivo de origem indicado no texto é "algodão [fazenda].dbf".

## Números, tabelas e recomendações
- ANOVA: EPOCA GL 2, F = 0,434 (p = 0,6528); DOSE GL 5, F = 1,263 (p = 0,3119); BLOCO GL 3, F = 22,998 (p < 0,0001); EPOCA×DOSE com SQ negativa (−323,03) e p = 0,9975, valor inconsistente com uma soma de quadrados, por isso não deve ser usado. Erro GL 24, QM 577,477438. CV = 7,58%; média geral 317,0791667; 36 observações.
- Época (Tukey, DMS 21,1471982): PAR 312,633333 (a1); PP 316,838333 (a1); D15 321,765833 (a1).
- Regressão de DOSE (conjunto completo): b0 313,373988; b1 −0,032432 (p = 0,8449); b2 0,000281 (p = 0,6440); R² = 13,51%. Médias observadas: dose 0 = 307,582500; 60 = 329,857500; 120 = 300,460000; 140 = 308,783750; 200 = 326,822500; 260 = 322,300000.
- Desdobramento de DOSE dentro de época (cod. 1 = D15, 2 = PAR, 3 = PP): D15 p = 0,4867; PAR p = 0,2132; PP p = 0,6007. Não há regressão significativa.
- Desdobramento de época dentro de dose: nas doses 140, 200 e 260, p = 0,8887; 0,8004; 0,6406. Nas doses 0, 60 e 120 o programa não gerou graus de liberdade, então não há teste.
- Bloco (Tukey, DMS 27,4236889; média harmônica de repetições 9): C 276,673333 (a1); A 292,636667 (a1); D 342,636667 (a2); B 356,370000 (a2).

## Métodos e fórmulas
Análise de variância com teste de Tukey para época e bloco; regressão polinomial de dose com soma de quadrados tipo I e desvio; desdobramentos de época e dose. Regressões de 3 pontos com 3 parâmetros dão R² = 100,00% sem significado de ajuste.

## Aplicação prática
O texto não traz conclusão agronômica. Como a ANOVA mostra só efeito de bloco, o desdobramento de dose tem pouca informação.

## Termos de busca
algodão [fazenda] regressão dose; PRODUTIVID algodão época dose; ANOVA algodão bloco 22,998; época D15 PAR PP algodão; regressão quadrática dose algodão; desdobramento época dentro de dose algodão; CV 7,58 algodão; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
