---
layout: default
title: "Planilha_DADOS_[empresa]"
description: "Planilha de dados de laboratório com teores de nutrientes e pesos de amostras de planta, uma linha por amostra. O trecho lido (aba DadosLaboratório) é…"
---

# Planilha_DADOS_[empresa]

- **Tipo:** planilha de dados
- **Área:** nutrição de plantas
- **Culturas:** não consta no trecho lido
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–306 de 946)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Planilha de dados de laboratório com teores de nutrientes e pesos de amostras de planta, uma linha por amostra. O trecho lido (aba DadosLaboratório) é praticamente o mesmo conteúdo da planilha "Planilha_DADOS_[empresa].acumulo por plantaxlsx" do mesmo projeto: as linhas 1 a 306 coincidem com as da outra versão. A diferença é que este arquivo tem 3 abas (a outra tem 4). A extração cortou a aba em 700 linhas por 40 colunas. O trecho cobre épocas 1 a 11 para as variedades 1 e 2, e épocas 1 a 5 para a variedade 3, todas no LOCAL 1.

## Variáveis (cabeçalho da aba DadosLaboratório)
EPOCA, REPETICAO, ESTRUT. (códigos 1, 2 e 3, sem legenda no arquivo), LOCAL, VARIEDADE, concatenar, Controle, IDAmostra, N, P, K, Ca, Mg, S, Si, Fe, Cu, Zn, Mn, B, PesoUmido, PesoSeco, PesoUmidoPicado, PesoSecoPicado, MS, Dias, NrPlantas. O código -6999 indica valor ausente (Si e PesoUmidoPicado quase sempre).

## Números e organização visíveis
- Dias por época: 24 (época 1), 37 (2), 50 (3), 60 (4), 72 a 74 (5), 78 a 79 (6), 149 a 150 (7), 164 a 165 (8), 177 a 178 (9), 191 a 192 (10), 205 a 206 (11).
- NrPlantas: 20 na época 1, 10 na época 2, 5 nas épocas 3 a 11.
- Exemplo, época 1, repetição 1, estrutura 1, variedade 1: N 23.1; P 3.77; K 47.91 (linha 8).
- Exemplo, época 11, repetição 1, estrutura 1, variedade 1: N 6.3; P 0.55; K 12.12 (linha 120).
- Para a estrutura 1 da variedade 1, o N cai de 23.1 (época 1) para 6.3 (época 11) no repetição 1.
- MS varia de 0.10 a 0.92 no trecho. Unidades de N, P, K, Ca, Mg, S, micronutrientes e pesos não constam no arquivo.

## Aplicação prática
Base para estudar a marcha de acúmulo de nutrientes por planta ao longo do ciclo, por estrutura e por variedade. Antes de usar números em relatório, confirmar com o responsável pelo projeto as unidades, o significado de ESTRUT e de VARIEDADE, e a cultura. Como as duas versões têm os mesmos dados no trecho lido, convém checar qual é a versão final.

## Termos de busca
acúmulo de nutrientes por planta; marcha de absorção; dados de laboratório; teores de N P K Ca Mg S; micronutrientes; matéria seca; peso seco; épocas de coleta; repetição; estrutura da planta; variedade; [empresa]; planilha de dados; dias após emergência

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
