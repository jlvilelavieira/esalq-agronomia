---
layout: default
title: "algodão [fazenda] corrigido regressão"
description: "Saída de programa estatístico para a variável PRODUTIVID de um experimento de algodão identificado pelo nome '[fazenda] corrigido' (no nome do arquivo; o…"
---

# algodão [fazenda] corrigido regressão

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para a variável PRODUTIVID de um experimento de algodão identificado pelo nome "[fazenda] corrigido" (no nome do arquivo; o texto não o descreve). O desenho tem época (D15, PAR, PP), dose (0, 60, 120, 140, 200 e 260; unidade não consta), bloco (A, B, C, D) e 36 observações. Na ANOVA, dose (p = 0,0053) e bloco (p = 0,0026) são significativos; época (p = 0,5945) e a interação época × dose (p = 0,1304) não são. A regressão de dose sobre o conjunto completo não é significativa no modelo linear (p = 0,1896) nem no quadrático, mas o desvio da regressão é significativo (p = 0,005). O desdobramento de dose dentro de época D15 é significativo (p = 0,0020). O arquivo de origem indicado no texto é "algodão [fazenda] corrigido.dbf".

## Números, tabelas e recomendações
- ANOVA: EPOCA GL 2, F = 0,532 (p = 0,5945); DOSE GL 5, F = 4,436 (p = 0,0053); EPOCA×DOSE GL 1, F = 2,453 (p = 0,1304); BLOCO GL 3, F = 6,294 (p = 0,0026). Erro GL 24, QM 289,338868. CV = 5,38%; média geral 316,4105556; 36 observações.
- Época (Tukey, DMS 14,9688596): PAR 312,635000 (a1); PP 316,840833 (a1); D15 319,755833 (a1).
- Regressão de DOSE (conjunto completo): b0 313,527246; b1 −0,067245 (p = 0,5679); b2 0,000441 (p = 0,3100); R² = 14,92%. Desvio da regressão (GL 3) SQ 4780,122490, F = 5,507, p = 0,005. Médias observadas: dose 0 = 307,585; 60 = 329,860; 120 = 300,460; 140 = 300,313750; 200 = 332,280; 260 = 322,301250.
- Desdobramento de DOSE dentro de época (cod. 1 = D15, 2 = PAR, 3 = PP):
  - D15: F = 8,037, p = 0,0020. Regressão quadrática com b1 = 3,635903 (p = 0,0046) e b2 = −0,008397 (p = 0,0078); R² = 100,00% (apenas 3 doses: 140, 200, 260, o que torna o ajuste trivial). Médias: 140 = 293,042500; 200 = 339,907500; 260 = 326,317500.
  - PAR: F = 3,252, p = 0,0546. Regressão quadrática com b1 = 0,801875 (p = 0,0362) e b2 = −0,007177 (p = 0,0205); R² = 100,00% (3 doses: 0, 60, 120).
  - PP: F = 1,028, p = 0,3684. Sem regressão significativa.
- Desdobramento de época dentro de dose: não há diferença significativa nas doses 140, 200 e 260 (p = 0,2384; 0,2169; 0,5106). Nas doses 0, 60 e 120 o programa não gerou os graus de liberdade (GL 0), então não há teste.
- Bloco (Tukey, DMS 19,4116187; média harmônica de repetições 9): A 299,464444 (a1); C 310,561111 (a1 a2); D 324,215556 (a2 a3); B 331,401111 (a3).

## Métodos e fórmulas
Análise de variância com teste de Tukey para época e bloco; regressão polinomial (linear e quadrática) para dose, com soma de quadrados tipo I e desvio; desdobramento da interação época × dose. Algumas regressões de desdobramento têm 3 pontos e 3 parâmetros, o que faz R² = 100,00% sem significado de ajuste.

## Aplicação prática
Os desdobramentos com 3 doses não permitem avaliar o ajuste. O texto não traz conclusão agronômica.

## Termos de busca
regressão dose algodão [fazenda]; PRODUTIVID dose 260 algodão; época D15 PAR PP algodão; desdobramento época dose algodão; ANOVA algodão bloco Tukey; regressão quadrática dose produtividade algodão; interação época dose algodão; CV 5,38 algodão

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
