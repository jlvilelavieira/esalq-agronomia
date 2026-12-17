---
layout: default
title: "Planilha_DADOS_[empresa].acumulo por plantaxlsx"
description: "Planilha de dados de laboratório com teores de nutrientes e pesos de amostras de planta, organizada uma linha por amostra. Cada amostra é identificada por…"
---

# Planilha_DADOS_[empresa].acumulo por plantaxlsx

- **Tipo:** planilha de dados
- **Área:** nutrição de plantas
- **Culturas:** não consta no trecho lido
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–306 de 1024)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Planilha de dados de laboratório com teores de nutrientes e pesos de amostras de planta, organizada uma linha por amostra. Cada amostra é identificada por época, repetição, estrutura, local, variedade e número de dias. O trecho lido cobre as épocas 1 a 11 para as variedades 1 e 2, e as épocas 1 a 5 (parte) para a variedade 3, todas no LOCAL 1. A extração cortou a aba em 700 linhas por 40 colunas, e o restante não foi lido. A planilha não traz legenda de unidades nem de códigos.

## Variáveis (cabeçalho da aba DadosLaboratório)
EPOCA, REPETICAO, ESTRUT. (códigos 1, 2 e 3, sem legenda no arquivo), LOCAL, VARIEDADE, concatenar, Controle, IDAmostra, N, P, K, Ca, Mg, S, Si, Fe, Cu, Zn, Mn, B, PesoUmido, PesoSeco, PesoUmidoPicado, PesoSecoPicado, MS, Dias, NrPlantas. O código -6999 aparece em células vazias (ex.: Si e PesoUmidoPicado em quase todas as linhas).

## Números e organização visíveis
- Dias por época: 24 (época 1), 37 (2), 50 (3), 60 (4), 72 a 74 (5), 78 a 79 (6), 149 a 150 (7), 164 a 165 (8), 177 a 178 (9), 191 a 192 (10), 205 a 206 (11).
- NrPlantas: 20 na época 1, 10 na época 2, 5 nas épocas 3 a 11.
- Exemplo, época 1, repetição 1, estrutura 1, variedade 1: N 23.1; P 3.77; K 47.91; Ca 13.85; Mg 5.75 (linha 8).
- Exemplo, época 1, repetição 1, estrutura 2, variedade 1: N 46.9; P 5.49; K 24.12 (linha 12).
- Exemplo, época 11, repetição 1, estrutura 1, variedade 1: N 6.3; P 0.55; K 12.12 (linha 120).
- Os valores de N, P e K tendem a cair ao longo do ciclo na estrutura 1 (de 23.1 para 6.3 em N, entre a época 1 e a época 11, variedade 1).
- Unidades de N, P, K, Ca, Mg, S e micronutrientes não constam no arquivo; o mesmo [empresa] para PesoUmido, PesoSeco e MS (MS varia de 0.10 a 0.92 no trecho).

## Aplicação prática
Base de dados para estudar a marcha de acúmulo de nutrientes por planta ao longo do ciclo, por estrutura e por variedade. Para uso em relatório, é preciso confirmar com o responsável pelo projeto as unidades, o significado dos códigos de ESTRUT e de VARIEDADE, e a cultura.

## Termos de busca
acúmulo de nutrientes por planta; marcha de absorção; dados de laboratório; teores de N P K Ca Mg S; micronutrientes; matéria seca; peso seco; épocas de coleta; repetição; estrutura da planta; variedade; [empresa]; planilha de dados; dias após emergência

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
