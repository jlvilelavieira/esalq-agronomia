---
layout: default
title: "bh [fazenda]"
description: "Planilha de balanço hídrico diário para Correntina-BA (latitude -13,33) com duas abas. A aba 'sag - soja' vai de 06/11/2013 a 21/03/2014, e a aba…"
---

# bh [fazenda]

- **Tipo:** planilha de dados
- **Área:** clima e água
- **Culturas:** soja, algodão
- **Ano:** 2013-2014 (datas da série; data de elaboração não consta)
- **Leitura:** parcial (linhas 1–175 de 405)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Planilha de balanço hídrico diário para Correntina-BA (latitude -13,33) com duas abas. A aba "sag - soja" vai de 06/11/2013 a 21/03/2014, e a aba "sag-algodão" começou a ser lida (de 06/11/2013 a 26/11/2013). Cada aba calcula a chuva diária, a evapotranspiração de referência (Etp), o coeficiente de cultura (kc), a evapotranspiração da cultura (Etc), o armazenamento de água no solo, a deficiência (DEF) e o excedente (EXC) hídricos. As duas abas usam CAD = 60 e a mesma estação de clima, mas a coluna de chuva não é igual entre elas (por exemplo, 19 na soja e 35 no algodão em 06/11/2013). A leitura cobriu a aba da soja inteira e só o início da aba do algodão. A extração cortou cada aba em 700 linhas por 40 colunas. Não há texto explicativo nem conclusões.

## Variáveis e tratamentos
- Entradas: data, mês, dia, NDA, chuva ("prec"/"Expe"), temperaturas máxima, mínima, média e efetiva, declinação solar, hn e fotoperíodo.
- Cálculos: Etp, kc, Etc, água disponível, negativo acumulado, armazenamento (real e relativo), deficiência e excedente hídricos, e uma coluna "%" com valores de 0,5 a 0,88, sem legenda.
- Parâmetro: CAD (soja) = 60, sem unidade indicada.

## Números visíveis (aba soja)
- kc por período (valores lidos na coluna kc): 0,79 de 16/11 a 21/11/2013; 0,58 de 22/11 a 28/11; 0,83 de 29/11 a 05/12; 0,71 de 06/12 a 12/12; 0,94 de 13/12 a 19/12; 0,96 de 20/12 a 26/12; 1,05 de 27/12/2013 a 02/01/2014; 1,06 de 03/01 a 09/01; 1,02 de 10/01 a 16/01; 1,32 de 17/01 a 23/01; 1,23 de 24/01 a 30/01; 1,3 de 31/01 a 06/02/2014; 1,21 de 07/02 a 13/02; 1,16 de 14/02 a 20/02; 1,36 de 21/02 a 27/02; 1,56 de 28/02 a 06/03; 1,08 de 07/03 a 13/03; 0,58 de 14/03 a 21/03/2014.
- Maior chuva diária: 84 em 28/12/2013.
- Maior Etc: 7,709 em 04/02/2014.
- Armazenamento relativo (% do CAD): 41,7% em 06/11/2013 (armazenamento de 25 de 60); a coluna segue até 100% em vários dias.

## Métodos e fórmulas
A Etc parece ser kc x Etp: por exemplo, 0,79 x 5,608 = 4,43 em 16/11/2013, valor que aparece na linha. O texto extraído não transcreve as fórmulas de armazenamento nem de deficiência e excedente.

## Aplicação prática
Serve para acompanhar a disponibilidade hídrica da soja em Correntina-BA na safra 2013-2014, com a deficiência e o excedente de cada dia. Para interpretar os números, é preciso usar as fórmulas originais e a parte da planilha não lida (linhas 176 a 405).

## Termos de busca
balanço hídrico soja Correntina; kc soja 1,56; Etc Etp soja safra 2013-2014; CAD 60 soja algodão; déficit excedente hídrico soja; armazenamento água solo relativo; chuva diária [fazenda] soja; evapotranspiração soja Bahia; [grupo agrícola] balanço hídrico

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
