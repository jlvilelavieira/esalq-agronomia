---
layout: default
title: "soja regreção"
description: "Saída de programa estatístico (texto corrido) sobre a variável POPULAÇÃO de um ensaio de soja, com dados de um arquivo soja.dbf. Faz análise de variância…"
---

# soja regreção

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** soja
- **Ano:** não consta (arquivo modificado em 2015-01-15)
- **Leitura:** integral
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico (texto corrido) sobre a variável POPULAÇÃO de um ensaio de soja, com dados de um arquivo soja.dbf. Faz análise de variância com os fatores FERTILIZAN (FA, FB, FC), DOSE (0, 200, 350, 500) e bloco, com o teste de Tukey, regressões lineares e quadráticas para a dose e o desdobramento dos fatores. Não traz interpretação do pesquisador nem conclusão agronômica além dos próprios resultados.

## Números, tabelas e recomendações
ANOVA (variável sem transformação; n = 48; média geral 319722.2227083; CV = 4,74 %; erro GL 33, QM 229741860.157135):
- FERTILIZAN: GL 2; F 1.125; p 0.3366.
- DOSE: GL 3; F 3.270; p 0.0333.
- FERTILIZAN*DOSE: GL 6; F 2.465; p 0.0443.
- BLOCO: GL 3; F 4.871; p 0.0065.
Tukey para FERTILIZAN (DMS 11397,2912378542; erro padrão 3789,30947005137; r = 16): FC 315208.334375, FB 321041.666875 e FA 322916.666875, todos "a1" (sem diferença).
Regressão para DOSE: linear b0 328698.629658, b1 -34.195836 (p 0.0067), R² 85,22 %; quadrática R² 88,27 % com b2 p 0.5881. Médias observadas por dose: 0 = 328333.332500; 200 = 320277.778333; 350 = 321111.112500; 500 = 309166.667500.
Desdobramento de FERTILIZAN dentro de DOSE: dose 0, p 1.0000; dose 200, p 0.1406; dose 350, p 0.0402, Tukey FA 307500 a1, FC 320000.002500 a1 a2, FB 335833.335 a2; dose 500, p 0.0645, Tukey FB 300833.3325 a1, FC 302500.0025 a1 a2, FA 324166.6675 a2.
Desdobramento de DOSE dentro de FERTILIZAN: FA p 0.1314 (R² linear 19,32 %); FB p 0.0158 (R² linear 30,03 %, p b1 0.0674; desvio p 0.023); FC p 0.1023 (R² linear 62,25 %, b1 p 0.0495).
Codificação: DOSE 1 = 0, 2 = 200, 3 = 350, 4 = 500; FERTILIZAN 1 = FA, 2 = FB, 3 = FC. Unidade da população não consta.

## Métodos e fórmulas
Modelos de regressão testados em sequência: linear (b0 + b1·X) e quadrático (b0 + b1·X + b2·X²), com a soma de quadrados Tipo I (b1, b2 e desvio da regressão). Os valores estimados saem do modelo ajustado; o desvio mede o afastamento da regressão quadrática em relação às médias observadas.

## Aplicação prática
Resultado sugere efeito de dose sobre a população (regressão linear decrescente, b1 negativo), e efeito diferente dos fertilizantes conforme a dose. O próprio documento não tira conclusão agronômica.

## Termos de busca
análise de variância soja população, regressão dose população, teste de Tukey fertilizante, CV 4,74, fatorial fertilizante e dose, desdobramento de fatores, FA FB FC, [fazenda], regressão linear quadrática, bloco casualizado, Tukey DMS

{% endraw %}

[← Ensaios de campo — cliente B](./) · [GAPE](../) · [painel](../../)
