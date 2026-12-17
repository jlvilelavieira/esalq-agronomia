---
layout: default
title: "análise tukey"
description: "Saída de programa estatístico com a ANOVA e o teste de Tukey para PERDA_DE_N, sem transformação, com 28 observações (7 tratamentos × 4 blocos). O efeito…"
---

# análise tukey

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** não consta
- **Ano:** não consta
- **Leitura:** integral (linhas 1–54 de 54)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico com a ANOVA e o teste de Tukey para PERDA_DE_N, sem transformação, com 28 observações (7 tratamentos × 4 blocos). O efeito de tratamento é altamente significativo (p = 0,0000) e o de bloco não (p = 0,1220). O teste agrupa os tratamentos: o nitrato de amônio (média 0,0875) forma grupo isolado, e a ureia pura (13,4475) difere das doses de NBPT 1500, 2000, 850 e "2" e do 530 só parcialmente. Não consta controle sem N entre os tratamentos testados.

## Números, tabelas e recomendações
- ANOVA: Tratamento GL 6, SQ 402,844886, QM 67,140814, Fc 10,413, p = 0,0000. Bloco GL 3, SQ 42,755257, Fc 2,210, p = 0,1220. Erro GL 18, SQ 116,055143, QM 6,447508. Total corrigido GL 27, SQ 561,655286.
- CV = 34,62 %; média geral = 7,3342857; n = 28.
- Teste de Tukey: "DMS" = 5,2828020300686 (rótulo do programa); "NMS" = 0,1 (sem explicação no texto); média harmônica de repetições r = 4; erro padrão 1,26959717395991.
- Médias e grupos (PERDA_DE_N):
  - 2. Nitrato de Amônio: 0,087500 (a1)
  - 5. Ureia+NBPT 1500: 5,637500 (a2)
  - 6. Ureia+NBPT 2000: 6,900000 (a2)
  - 4. Ureia+NBPT 850: 7,302500 (a2)
  - 7. Ureia+NBPT 2: 7,905000 (a2)
  - 3. Ureia+NBPT 530: 10,060000 (a2 a3)
  - 1. Ureia: 13,447500 (a3)

## Métodos e fórmulas
- Teste de Tukey para comparar médias após ANOVA significativa; letras iguais indicam médias que não diferem entre si.
- Os números 1 a 7 são códigos de tratamento que o próprio arquivo associa aos nomes.

## Aplicação prática
Confirma que a ureia pura perde mais N que as formulações com NBPT, e que a diferença entre as doses de NBPT é menor que a diferença entre elas e a ureia. O grupo "a2" reúne as doses de NBPT de 530 a 2000 e a "2", o que indica que o efeito do inibidor não é claramente proporcional à dose neste conjunto. Use junto com a análise de regressão (mesmo experimento) para não concluir sobre a dose ótima sem o modelo.

## Termos de busca
teste Tukey perda N; comparação de médias NBPT; ureia NBPT agrupamento; nitrato de amônio perda N Tukey; ANOVA volatilização tratamento bloco; CV 34,62; médias grupos a1 a2 a3; DMS Tukey; saída estatística [empresa]; inibidor urease Tukey

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
