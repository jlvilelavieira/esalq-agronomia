---
layout: default
title: "contraste [fazenda] corrigido @ final"
description: "Saída de programa estatístico com ANOVA e sete contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo nome '[fazenda]…"
---

# contraste [fazenda] corrigido @ final

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico com ANOVA e sete contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo nome "[fazenda] corrigido" (no nome do arquivo; o texto não o descreve). São 8 tratamentos (T1 a T8), 4 blocos e 32 observações. A ANOVA é a mesma da ficha "algodão [fazenda] corrigido takey" e da ficha "algodão [fazenda] corrigido contraste" (TRATAMENTO p = 0,0176; BLOCO p = 0,0058), mas os contrastes são outros. O contraste 4 (T1, T4 vs T2, T5) tem p = 0,002 pelo teste F, porém a probabilidade exata de Scheffé é 0,129, por isso não é significativo nesse critério. Pelo teste F, também são significativos o contraste 5 (p = 0,022) e o contraste 7 (p = 0,029), mas com Scheffé exata de 0,539 e 0,607. O arquivo de origem indicado no texto é "algodão [fazenda] @ corrigido contraste.dbf".

## Números, tabelas e recomendações
- ANOVA: TRATAMENTO GL 7, SQ 7084,900250, QM 1012,128607, F = 3,219, p = 0,0176. BLOCO GL 3, F = 5,540, p = 0,0058. Erro GL 21, QM 314,418901. CV = 5,58%; média geral 317,5137500; 32 observações.
- Contrastes (estimativa; erro padrão; p de F; probabilidade exata de Scheffé):
  - C1 (T1,T2,T3 vs T4,T5,T6): −2,91500; 7,23900202; p = 0,691; Scheffé 1,000.
  - C2 (T2,T3 vs T7,T8): 6,30875; 8,86593059; p = 0,485; Scheffé 0,999.
  - C3 (T4,T5,T6 vs T1,T7,T8): 7,12083; 7,23900202; p = 0,336; Scheffé 0,994.
  - C4 (T1,T4 vs T2,T5): −31,96625; 8,86593059; p = 0,002; Scheffé 0,129.
  - C5 (T1,T4 vs T3,T6): −21,98750; 8,86593059; p = 0,022; Scheffé 0,539.
  - C6 (T2,T5 vs T3,T6): 9,97875; 8,86593059; p = 0,273; Scheffé 0,986.
  - C7 (T7 vs T8): 29,40000; 12,53831929; p = 0,029; Scheffé 0,607.
- DMS Scheffé: 27,24286221 (contrastes 1 e 3); 33,36555577 (contrastes 2, 4, 5, 6); 47,18602149 (contraste 7).
- Tukey para BLOCO (DMS 21,6341790; média harmônica de repetições 8): A 300,718750 (a1); C 310,780000 (a1 a2); D 324,331250 (a2 a3); B 334,225000 (a3).
- Os nomes dos tratamentos (T1 a T8) não aparecem no trecho.

## Métodos e fórmulas
Contrastes com coeficientes 1, −1 e 0 entre tratamentos; coeficientes positivos e negativos são divididos pelo número de tratamentos de cada lado (o texto indica a divisão por 3, 2 ou 1). São reportados teste t, teste F e probabilidade exata de Scheffé, e a tabela de ANOVA dos contrastes. Teste Tukey aplicado ao fator bloco.

## Aplicação prática
O documento não tira conclusão agronômica. Pelo critério de Scheffé indicado no próprio texto, nenhum contraste é significativo a 5%, o que é diferente do que o teste F isolado sugere para os contrastes 4, 5 e 7.

## Termos de busca
contraste algodão [fazenda] corrigido final; PRODUTIVID contraste T1 T4 vs T2 T5; Scheffé algodão; contraste significativo algodão; ANOVA algodão tratamento bloco; CV 5,58 algodão; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
