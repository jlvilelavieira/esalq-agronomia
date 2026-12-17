---
layout: default
title: "estatistica"
description: "Saída de programa estatístico da análise da variável PERDA_ACU_ (perda acumulada de N, sem transformação) com 160 observações: 8 tratamentos × 5 épocas ×…"
---

# estatistica

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** não consta
- **Ano:** não consta
- **Leitura:** integral (linhas 1–920 de 920)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico da análise da variável PERDA_ACU_ (perda acumulada de N, sem transformação) com 160 observações: 8 tratamentos × 5 épocas × 4 blocos. Há ANOVA com efeitos de tratamento, época e interação, testes de Tukey para cada fator e desdobramentos. A saída aparece duplicada: as linhas 466 a 920 repetem quase exatamente as linhas 1 a 465 (ANOVA, Tukey e desdobramentos). Os principais resultados: a ureia pura (rotulada "NBPT 0") tem a maior perda média, a perda cresce com o tempo e a diferença entre tratamentos aparece sobretudo entre 12 e 30 dias.

## Números, tabelas e recomendações
- ANOVA: Tratamento GL 7, SQ 305,121944, Fc 16,567, p 0,0000; Época GL 4, SQ 1070,499740, Fc 101,718, p 0,0000; Tratamento × Época GL 28, SQ 490,200690, Fc 6,654, p 0,0000; Bloco GL 3, Fc 3,502, p 0,0177; erro GL 117, SQ 307,833548, QM 2,631056. Total GL 159, SQ 2201,293999.
- CV = 80,58 %; média geral = 2,0130625.
- Médias por tratamento (Tukey DMS = 1,44628032577024; r = 20; erro padrão 0,362702079321331): Controle 0,0625 (a1); NA 0,1095 (a1 a2); NBPT 1500 1,55 (a2 a3); NBPT 2000 2,074 (a3 a4); NBPT 850 2,2855 (a3 a4); NBPT 2 2,389 (a3 a4); NBPT 530 3,1515 (a4 a5); NBPT 0 4,4825 (a5).
- Médias por época (DMS = 1,00955632662145): 0–4 dias 0,0275; 4–8 dias 0,06875; 8–12 dias 0,120938; 12–20 dias 3,31125; 20–30 dias 6,536875.
- Desdobramento na época 20–30 dias (DMS = 3,23398112294281): Controle 0,1175; NA 0,2075; NBPT 1500 5,7575; NBPT 2000 7,02; NBPT 850 7,42; NBPT 2 8,025; NBPT 530 10,18; NBPT 0 13,5675.
- Os códigos de época e tratamento usados nos desdobramentos estão listados no arquivo (ex.: 1 = 0–4 dias, 2 = 12–20 dias, 3 = 20–30 dias).

## Métodos e fórmulas
- ANOVA fatorial (tratamento × época, com bloco), teste F, Tukey para comparação de médias e desdobramento da interação.
- Unidade da variável PERDA_ACU_ não consta no arquivo; a perda média pelo valor "NBPT 0" (13,5675) coincide com a perda em % do N aplicado de outras planilhas do experimento.

## Aplicação prática
Mostra que a ureia pura perde muito mais N que as formulações com NBPT, e que a perda se concentra depois de 12 dias. O CV alto (80,58 %) indica que a variação entre blocos é grande; os resultados devem ser lidos com cautela. Antes de citar as médias, confirme a unidade e se o bloco repetido é uma duplicação do arquivo.

## Termos de busca
perda acumulada N época; ANOVA tratamento época interação; Tukey NBPT época; desdobramento interação volatilização; ureia NBPT 530 850 1500 2000; perda N 20–30 dias; CV 80,58; saída estatística [empresa]; nitrato de amônio controle perda N; teste F bloco perda N

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
