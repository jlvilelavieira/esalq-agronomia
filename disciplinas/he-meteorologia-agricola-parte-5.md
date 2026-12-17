---
layout: default
title: "Meteorologia Agricola: resumo do acervo (parte 5 de 8)"
description: "Pasta de origem: ESALQ/Meteorologia Agricola/Meteorologia agrícola · 10 documentos neste resumo · período do material: 2005 (Jacarezinho, Petrolina e…"
---

# Meteorologia Agricola: resumo do acervo (parte 5 de 8)

{% raw %}

Pasta de origem: `ESALQ/Meteorologia Agricola/Meteorologia agrícola` · 10 documentos neste resumo · período do material: 2005 (Jacarezinho, Petrolina e Porto Velho); 1961–1990 (normal de Piracicaba); 1998 (abas-modelo de Piracicaba); 2006–2007 (seqüencial de Piracicaba e respostas); planilha BHaula v.3 de 1999

## Visão geral

Este resumo não tem texto de aula. Quase todo o material são planilhas de balanço hídrico (.xls) feitas com a ferramenta BHaula v.3 (1999), do Departamento de Ciências Exatas da ESALQ/USP, "adaptada para uso exclusivo nas aulas", com autoria atribuída a Glauco de Souza Rolim e Paulo Cesar Sentelhas. A única peça escrita é um .doc com respostas a duas questões sobre aptidão climática e cultivo de milho. O enunciado dessas questões não está no arquivo.

Há muitas cópias. Os arquivos repetem as mesmas abas, e uma aba-modelo de Piracicaba (decendial de 1998) aparece em cinco deles. O conteúdo distinto é: três balanços normais de cidades com dados de 2005 (Jacarezinho, Petrolina e Porto Velho), um balanço normal de Piracicaba (1961–1990), um seqüencial de Piracicaba (2006–2007) e as respostas.

## Conteúdo por tema

### Como a planilha calcula o balanço hídrico normal

Cada aba "Normal Mensal" tem os dados de entrada: cidade, latitude, CAD (capacidade de água disponível, em mm), ano, NDA inicial, temperatura média e precipitação mensal, e número de dias por mês. A partir deles a planilha calcula o índice de calor I, o expoente a, a ETP mensal pelo método de Thornthwaite 1948, o fotoperíodo N e, mês a mês, o negativo acumulado (NEG-AC), o armazenamento (ARM), a alteração (ALT), a ETR, a deficiência (DEF) e o excedente (EXC). A aba "Gráfico" reúne DEF, EXC e ARM para plotagem [8d47a6ed, planilha Plan1; 7278397a, planilha Normal Mensal].

Valores de I e a por local: Jacarezinho, I = 93,8 e a = 2,06; Petrolina, I = 147,9 e a = 3,65; Porto Velho, I = 138,4 e a = 3,30; Piracicaba (1961–1990), I = 108,3 e a = 2,39 [86ff0cbe, 02bd5fef, cde80e93, 7278397a e 61fba594, planilha Normal Mensal].

Comentários da planilha: Jacarezinho, Porto Velho e Piracicaba trazem "Cálculos OK!". Petrolina traz "Os valores não foram suficientes para iniciar o BH na capacidade de campo!!, os cálculos foram iniciados no decêndio de maior valor de P-ETP" [02bd5fef, planilha Normal Mensal].

### Resultados das quatro cidades normais (totais anuais da aba Normal Mensal)

| Local (ano ou período) | CAD (mm) | T média | P (mm) | ETP (mm) | ETR (mm) | DEF (mm) | EXC (mm) |
|---|---|---|---|---|---|---|---|
| Jacarezinho-PR, lat. −23,09 (2005) | 125 | 18,9 °C | 1.343,9 | 932,5 | 932,2 | 0,2 | 411,7 |
| Petrolina-PE, lat. registrada 9,23 (2005) | 125 | 26,3 °C | 609,8 | 1.589,3 | 609,8 | 979,5 | 0 |
| Porto Velho-RO, lat. registrada 8,46 (2005) | 125 | 25,1 °C | 2.353,7 | 1.393,4 | 1.332,8 | 60,6 | 1.020,9 |
| Piracicaba-SP, lat. −22,45 (1961–1990) | 100 | 21,3 °C | 804,0 | 1.025,6 | 676,5 | 349,1 | 127,5 |

Fontes: [86ff0cbe, planilha Normal Mensal] para Jacarezinho; [74951e6a, planilha Plan1] para Petrolina; [93cb3043, planilha Plan1] para Porto Velho; [7278397a, planilha Normal Mensal] para Piracicaba.

- Jacarezinho: excedente na maior parte dos meses, com deficiência praticamente nula. As retiradas de água ocorrem em abril (NEG-AC de −4,8 mm) e agosto (−6,2 mm). O ARM mínimo é 119 mm, em agosto [86ff0cbe, planilha Normal Mensal].
- Petrolina: não há excedente em nenhum mês. O ARM mensal fica abaixo de 10 mm, em função da inicialização. A ETP de outubro e novembro chega a 164 mm, com deficiência de 143 mm em outubro [74951e6a, planilha Plan1].
- Porto Velho: excedente de janeiro a maio e de outubro a dezembro. Deficiência só em junho (11 mm), julho (44 mm) e setembro (5 mm). ARM mínimo de 41 mm em julho [93cb3043, planilha Plan1].
- Piracicaba (1961–1990): deficiência de setembro a março, até 90,5 mm em dezembro. Excedente em junho (47 mm), julho (78 mm) e agosto (2 mm). ARM sai de 2 mm em janeiro e chega a 100 mm entre junho e agosto [7278397a, planilha Normal Mensal].
- Piracicaba (aba-modelo decendial, ano 1998, CAD 125 mm): P 1.253,6 mm; ETP 1.021,8 mm; ETR 994,8 mm; DEF 27,0 mm; EXC 258,8 mm [86ff0cbe, planilha Normal Decendial; igual nos demais arquivos com essa aba].

### Seqüencial de Piracicaba, 2006–2007 (CAD 80 mm)

Só existe em [61fba594, planilha Sequencial], e o trecho lido vai até a linha 262 de 526. O início mostra precipitação de 25 mm no primeiro período, 6 mm no segundo e 1 mm no terceiro, depois zero em vários períodos, com 19 mm e 8 mm mais adiante. ARM cai de cerca de 33 mm para cerca de 0,05 mm na última linha lida. Os rótulos de período (A1–A3, M1–M3, J1–J3, J1–J2) não batem com a sequência de NDA (1, 31, 61…), por isso não dá para ter certeza do mês de cada linha. Não se pode totalizar o ano com o que foi lido.

### Respostas escritas (BH respostas.doc)

O documento responde a duas questões e diz que as respostas se baseiam nos gráficos dos balanços [04cb85ac].

- Questão 1, classificação e aptidão. O texto classifica Porto Velho e Jacarezinho como "A" e Petrolina como "C". As letras correspondem aos critérios de inicialização A e C do BHC descritos na aula 9, e não a classes climáticas. Para Jacarezinho, o texto cita E−ETP anual de 34,3 mm e Nac de −4,8 e −6,2 mm em abril e agosto, valores que conferem com a planilha. Para Porto Velho, cita Nac mínimo de −2,0 mm, que confere (agosto). Para Petrolina, cita temperatura média de 26,3 °C, que confere. Aptidão, segundo o texto: café, cana e citros não são adequados em Porto Velho (excesso hídrico e temperatura alta, com risco fitossanitário), enquanto a seringueira tem boas condições; Petrolina tem restrição a todas as culturas sem irrigação; Jacarezinho é excelente para as quatro culturas, com a única restrição do inverno frio.
- Questão 2, milho, em dois anos agrícolas (plantio em outubro, colheita em janeiro ou fevereiro). Para 2005–2006, o texto diz que os 30 a 40 mm de outubro e novembro não bastam, porque a cultura exige cerca de 4 mm/dia, e cita ARM/CAD de 0 de outubro a dezembro e 0,16 em janeiro. Para 2006–2007, cita ARM/CAD de 0,6 em novembro, 1,06 em dezembro, 1,07 em janeiro e 0,95 em fevereiro, e diz que houve problemas de colheita por excesso de umidade. O local não é nomeado no texto. Os critérios práticos de ARM/CAD usados (por exemplo, "entre 0,4 e 0,9") não têm fonte no trecho do documento.

## Números, tabelas e recomendações

- CAD: 125 mm nas planilhas de 2005 e no modelo de 1998; 100 mm no normal de Piracicaba (1961–1990); 135 mm no seqüencial de 1998; 80 mm no seqüencial de 2006–2007 [planilhas Plan1, Normal Mensal e Sequencial dos arquivos citados].
- Latitudes escritas: Jacarezinho −23,09; Petrolina 9,23; Porto Velho 8,46; Piracicaba −22,45 (normal), −22,42 (modelo decendial) e −22,72 (seqüencial de 2006–2007). Ver checagens abaixo.
- Deficiência e excedente anuais: ver a tabela de resultados.

## Checagens que o revisor precisa fazer

- Sinal da latitude. Petrolina (9,23) e Porto Velho (8,46) estão registradas com sinal positivo, o que coloca as cidades no Hemisfério Norte. O fotoperíodo de janeiro dessas duas planilhas (11,5 h) é menor que o de junho (12,5 h), o padrão de Hemisfério Norte. Em latitude Sul ocorre o contrário, como em Piracicaba (13,3 h em janeiro e 10,7 h em junho). Como a ETP depende de N, convém conferir a ETP de Petrolina e Porto Velho [74951e6a e 93cb3043, planilha Plan1].
- Temperatura de setembro de Jacarezinho. A planilha tem 1,9 °C, com ETP de 0,6 mm, muito abaixo de agosto (17,5 °C) e outubro (21,5 °C). É provável erro de digitação [8d47a6ed, planilha Plan1].
- Precipitação normal de Piracicaba (1961–1990). Soma 804 mm, com julho (124 mm) maior que janeiro (41 mm). Esse regime é incompatível com o verão chuvoso esperado para a região. Convém conferir a origem dos dados [7278397a, planilha Normal Mensal].
- Abas-modelo de Piracicaba 1998. As abas decendial e seqüencial de 1998 aparecem nos arquivos de Jacarezinho, Petrolina, Porto Velho e BHaula, com a cidade "Piracicaba", os mesmos dados e o mesmo CAD, mesmo quando a aba de entrada do arquivo é de outra cidade. Não usar esses valores como dados da cidade do arquivo.
- Petrolina, ARM quase nulo. Os valores mensais de ARM ficam entre 0,004 e 9 mm, por efeito da inicialização. A comparação com outras cidades não é direta.
- Respostas, razões acima de 1. ARM/CAD de 1,06 e 1,07 não é possível pelo método, em que ARM ≤ CAD. Além disso, a planilha seqüencial de 2006–2007 mostra ARM próximo de zero em novembro (no trecho lido), o que contraria o valor de 0,6 citado no texto. A razão pode estar em outro período ou local, mas não dá para confirmar com o trecho lido.

## Questões de prova e exercícios

O acervo traz as respostas de duas questões, sem o enunciado: (1) aptidão climática de Porto Velho, Petrolina e Jacarezinho para café, seringueira, cana-de-açúcar e citros; (2) cultivo de milho em dois anos agrícolas, em localidade não nomeada, com plantio em outubro e colheita em janeiro ou fevereiro [04cb85ac].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 86ff0cbe | BH jacarezinho.xls | balanço normal de Jacarezinho (igual a 8d47a6ed, parte 4); abas-modelo de Piracicaba 1998 | parcial (até a linha 265 de 526; cobre o mensal e o decendial, e o início do seqüencial) |
| 74951e6a | BH petrolina 1.xls | balanço normal de Petrolina; mesmos dados de 02bd5fef | integral |
| 02bd5fef | BH petrolina.xls | balanço normal de Petrolina; abas-modelo de Piracicaba 1998 | parcial (até a linha 261 de 526) |
| 93cb3043 | BH porto velho 1.xls | balanço normal de Porto Velho; mesmos dados de cde80e93 | integral |
| 4973b31c | BH porto velho 2.xls | dados do gráfico de Porto Velho; versão de cde80e93 | integral |
| cde80e93 | BH porto velho.xls | balanço normal de Porto Velho; abas-modelo de Piracicaba 1998 | parcial (até a linha 265 de 526) |
| a2bec973 | BH ptrolina 2.xls | dados do gráfico de Petrolina; versão de 02bd5fef | integral |
| 04cb85ac | BH respostas.doc | respostas escritas às questões 1 e 2 | integral |
| 7278397a | BHaula.xls | balanço normal de Piracicaba 1961–1990; abas-modelo de 1998 | parcial (até a linha 263 de 526) |
| 61fba594 | BHseq piracicaba 2.xls | balanço normal de Piracicaba 1961–1990 (igual a 7278397a); seqüencial 2006–2007 | parcial (até a linha 262 de 526; seqüencial só no início) |

Nenhum documento deste resumo foi classificado como sem conteúdo aproveitável. As versões e cópias estão indicadas na tabela.

## Termos de busca

balanço hídrico Thornthwaite e Mather; balanço hídrico normal; balanço hídrico seqüencial; capacidade de água disponível CAD; armazenamento de água no solo ARM; negativo acumulado NAc; deficiência hídrica DEF; excedente hídrico EXC; evapotranspiração real ETR; ETP Thornthwaite 1948; fotoperíodo; índice de calor I; inicialização do balanço hídrico; critérios A B C; ARM/CAD; Jacarezinho PR; Petrolina PE; Porto Velho RO; Piracicaba SP; aptidão climática; café; seringueira; cana-de-açúcar; citros; cultivo de milho; época de plantio; irrigação; veranico; zoneamento agroclimático; BHaula; Glauco de Souza Rolim; Paulo Cesar Sentelhas

{% endraw %}

[← disciplinas](./) · [painel](../)
