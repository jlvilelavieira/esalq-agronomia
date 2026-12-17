---
layout: default
title: "Estacao correntina"
description: "Exportação em texto de dados meteorológicos diários da estação 83286, identificada pelo nome do arquivo como Correntina, de 15/10/2013 a 18/03/2014. Cada…"
---

# Estacao correntina

- **Tipo:** planilha de dados
- **Área:** clima e água
- **Culturas:** soja, algodão
- **Ano:** 2013-2014 (datas de 15/10/2013 a 18/03/2014)
- **Leitura:** integral
- **Confiança da ficha:** média

{% raw %}

## Resumo
Exportação em texto de dados meteorológicos diários da estação 83286, identificada pelo nome do arquivo como Correntina, de 15/10/2013 a 18/03/2014. Cada dia tem duas linhas, de hora 0 e de hora 1200, com temperatura máxima, mínima, insolação, temperatura média compensada, umidade relativa média e velocidade média do vento. Serve de entrada para o balanço hídrico da [fazenda]. O arquivo não traz unidades nem explica o código de hora. Faltam os dias de 18 a 21/01/2014, e o dia 22/01/2014 traz só a temperatura máxima. A coluna de umidade relativa aparece vazia nas linhas lidas.

## Variáveis e tratamentos
- Colunas: Estacao, Data, Hora, TempMaxima, TempMinima, Insolacao, Temp Comp Media, Umidade Relativa Media, Velocidade do Vento Media.
- A temperatura máxima e a insolação estão na linha de hora 0; a temperatura mínima está na linha de hora 1200; a velocidade do vento aparece nas duas linhas (valores diferentes).
- Unidades: não indicadas.

## Números visíveis
- Temperatura máxima: 37,2 (28/10/2013) é o maior valor; 24,6 (21/12/2013) entre os mais baixos.
- Temperatura mínima: 15,2 (03/02/2014, 1200) é o menor valor.
- Insolação: 11,3 (24/10/2013, 25/10/2013 e 27/10/2013) é o maior valor; zero em vários dias, como 18/10/2013.
- Temperatura média compensada: 27,82 (28/10/2013) é o maior valor e 22 (20/10/2013) o menor.
- Velocidade média do vento: vai de 0 a 360,108 (05/11/2013), sem unidade indicada.

## Aplicação prática
Os dados diários servem para calcular a evapotranspiração de referência no balanço hídrico da fazenda. O próprio texto não traz método de cálculo.

## Termos de busca
estação meteorológica Correntina 83286; temperatura máxima mínima diária outubro 2013 março 2014; insolação diária; umidade relativa média; velocidade do vento; dados climáticos Correntina; entrada balanço hídrico [fazenda]; evapotranspiração de referência Correntina

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
