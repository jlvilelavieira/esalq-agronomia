---
layout: default
title: "algodão [fazenda] corrigido contraste"
description: "Saída de programa estatístico com ANOVA em blocos e análise de sete contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo…"
---

# algodão [fazenda] corrigido contraste

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** integral
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico com ANOVA em blocos e análise de sete contrastes para a variável PRODUTIVID de um experimento de algodão identificado pelo nome "[fazenda] corrigido" (no nome do arquivo; o texto não o descreve). São 8 tratamentos (T1 a T8), 4 blocos e 32 observações. O tratamento é significativo na ANOVA (F = 3,219; p = 0,0176), assim como o bloco (p = 0,0058). Pelo teste F de cada contraste, há significância em alguns deles (contrastes 1, 3, 6 e 7), mas o próprio texto traz a probabilidade exata de Scheffé, que é 0,420 para o contraste 1; a leitura desses contrastes deve considerar esse valor. O arquivo de origem indicado no texto é "algodão [fazenda] corrigido takey.dbf".

## Números, tabelas e recomendações
- ANOVA: TRATAMENTO GL 7, SQ 7084,900250, QM 1012,128607, F = 3,219, p = 0,0176. BLOCO GL 3, F = 5,540, p = 0,0058. Erro GL 21, QM 314,418901. CV = 5,58%; média geral 317,5137500; 32 observações.
- Contrastes (estimativa; erro padrão; p de F; probabilidade exata de Scheffé):
  - C1 (T1,T2,T3 vs T4,T5,T6): −19,74333; 7,23900202; p = 0,013; Scheffé exata 0,420.
  - C2 (T2,T3 vs T7,T8): −6,31250; 8,86593059; p = 0,484; Scheffé 0,999.
  - C3 (T4,T5,T6 vs T1,T7,T8): 15,53500; 7,23900202; p = 0,044; Scheffé 0,704.
  - C4 (T1,T4 vs T2,T5): 18,08250; 8,86593059; p = 0,054; Scheffé 0,753.
  - C5 (T1,T4 vs T3,T6): −1,73875; 8,86593059; p = 0,846; Scheffé 1,000.
  - C6 (T2,T5 vs T3,T6): −19,82125; 8,86593059; p = 0,036; Scheffé 0,661.
  - C7 (T7 vs T8): 29,40000; 12,53831929; p = 0,029; Scheffé 0,607.
- DMS Scheffé: 27,24286221 (contrastes 1 e 3); 33,36555577 (contrastes 2, 4, 5, 6); 47,18602149 (contraste 7).
- Tukey para BLOCO (DMS 21,6341790; média harmônica de repetições 8): A 300,718750 (a1); C 310,780000 (a1 a2); D 324,331250 (a2 a3); B 334,225000 (a3).
- Os nomes dos tratamentos (T1 a T8) não aparecem no trecho.

## Métodos e fórmulas
Contrastes com coeficientes 1, −1 e 0 entre tratamentos; coeficientes positivos e negativos são divididos pelo número de tratamentos de cada lado (o texto indica a divisão por 3, 2 ou 1). São reportados teste t, teste F e probabilidade exata de Scheffé, além da tabela de ANOVA dos contrastes. Teste Tukey aplicado ao fator bloco.

## Aplicação prática
Pelo texto, há diferença entre tratamentos na ANOVA, mas a interpretação dos contrastes depende da correção de Scheffé, que não é significativa para o contraste 1. O documento não tira conclusão agronômica.

## Termos de busca
contraste algodão [fazenda] corrigido; PRODUTIVID algodão contrastes; Scheffé algodão; análise de variância tratamento bloco algodão; CV 5,58 algodão; Tukey bloco algodão; comparação de tratamentos algodão; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
