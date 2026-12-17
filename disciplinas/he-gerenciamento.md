---
layout: default
title: "Gerenciamento: resumo do acervo"
description: "Pasta de origem: ESALQ/Gerenciamento · 9 documentos neste resumo · período do material: 2007 (arquivos modificados entre agosto e setembro de 2007; o…"
---

# Gerenciamento: resumo do acervo

{% raw %}

Pasta de origem: `ESALQ/Gerenciamento` · 9 documentos neste resumo · período do material: 2007 (arquivos modificados entre agosto e setembro de 2007; o texto cita trabalhos de 1978 a 2004)

## Visão geral

O material é da disciplina de Gerenciamento de Sistemas Mecanizados, do Departamento de Engenharia Rural da ESALQ. Quase tudo é de custo de máquinas agrícolas: planilhas do método de custo horário e custo operacional, enunciados de exercícios com as respostas, uma tabela de conjuntos mecanizados (semeadora mais trator), especificações de semeadoras e uma tabela de potência de tratores. Há também um trabalho de custos sobre nutrição da cana-de-açúcar (nitrogênio, fósforo, potássio, enxofre), que foi lido só em parte.

Os nomes dos professores não constam nos documentos. A monografia sobre cana tem autora identificada na capa, que não é reproduzida aqui.

Atenção para quem for usar os números: as planilhas têm erros e versões que se contradizem. Os detalhes estão na seção de notas de revisão.

## Conteúdo por tema

### Método de custo horário e custo operacional de máquinas

O método calcula primeiro o custo horário (CH, R$/h) e depois o custo operacional por área e por tonelada. A legenda define as variáveis [af827662]:

- Custo fixo anual: CFA = VI × [((1 − VF)/VUA) + ((1 + VF)/2) × I + AST], em que VI é o valor inicial (R$), VF o valor final em fração, VUA a vida útil em anos, I a taxa de juros em fração e AST alojamento, seguros e taxas [af827662; b52e4969, planilha Plan1].
- Custo de manutenção por hora: CMH = FRM × (VI/VUH), com FRM o fator de reparo e manutenção e VUH a vida útil em horas [af827662].
- Custo de combustível por hora: CCH = FC × PM × PL, com FC o consumo específico em L/(cv·h), PM a potência do motor em cv e PL o preço do litro [af827662].
- Custo variável: CV = CMH + CCH. Custo horário: CH = (CFA/NHA) + CV, em que NHA é o número de horas usadas por ano [af827662].
- Capacidade de campo efetiva: CCE = L (m) × v (km/h) / 10, em ha/h. Capacidade operacional: CCO = CCE × ef/100, com ef a eficiência de campo em % [af827662].
- Custo por área: COP (R$/ha) = CH/CCO. Custo por tonelada: CPO (R$/t) = COP/produtividade [b52e4969, planilha 1ª].

Nota: a legenda escreve "CPO = CH/CCO", mas os números das planilhas só fecham se CH/CCO for o custo por hectare, e o CPO for esse valor dividido pela produtividade. Use a segunda leitura.

### Base de cálculo das planilhas

Valores padrão da planilha Gerenciamento: FRM 1; preço do diesel R$ 1,62/L; eficiência 62%; produtividade 84,5 t/ha; velocidade 5,2 km/h; VI R$ 650.000; VF 30%; juros 10%; VUH 14.000 h; VUA 7 anos; AST 1%; PM 332 cv; consumo 47,4 L/h; FC 0,14; largura de trabalho 1,5 m; NHA 2.000 h/ano [b52e4969, planilha Plan2; planilha 1ª]. Com esses valores: CH = R$ 178,60/h, CCO = 0,4836 ha/h a 62% de eficiência, COP = R$ 369,32/ha e CPO = R$ 4,37/t [b52e4969, planilha 1ª].

Relação entre eficiência e custo, com os mesmos dados [b52e4969, planilha 1ª]:

| eficiência | CPO (R$/t) |
|---|---|
| 40% | 6,77 |
| 50% | 5,42 |
| 60% | 4,52 |
| 62% | 4,37 |
| 70% | 3,87 |
| 80% | 3,39 |
| 90% | 3,01 |
| 100% | 2,71 |

### Sensibilidade do custo operacional

As abas "10%" de b52e4969 mostram o efeito de variar cada parâmetro em 10%, a partir do CPO base de R$ 4,37/t [b52e4969, planilhas 10%PL, 10%VI, 10% i, 10%produt, 10%VELOC]:

- Combustível +10%: CPO sobe para R$ 4,55/t (+4,2%).
- Valor inicial +10% (VI de R$ 650 mil para R$ 715 mil): CPO sobe para R$ 4,62/t (+5,8%).
- Juros +10% (de 10% para 11%): CPO sobe para R$ 4,42/t (+1,2%).
- Produtividade +10% ou velocidade +10% (5,2 para 5,72 km/h): CPO cai para R$ 3,97/t (−9,1%).
- Espaçamento reduzido (largura de trabalho de 1,5 m para 1,35 m), com a mesma eficiência: CPO sobe de R$ 4,37 para R$ 4,86/t (+11,1%) [b52e4969, planilha esp.redu].

### Colheita de cana: velocidade e perdas

A planilha Plan11 de b52e4969 ajusta a perda de cana em função da velocidade da colhedora pela equação Y = 10,304·X − 31,42, em que Y é a perda em % e X a velocidade em km/h. A perda vai de 4,6% a 3,5 km/h até 45,9% a 7,5 km/h, e o CPO cai de R$ 6,49/t para R$ 3,03/t no mesmo intervalo. O comentário da planilha diz que a velocidade alta aumenta as perdas por colmos deixados no campo e por arranquio de touceiras, mas reduz o custo por tonelada porque aumenta o rendimento [b52e4969, planilha Plan11]. A reta dá perda negativa abaixo de cerca de 3 km/h, então vale só na faixa testada.

### Conjuntos mecanizados (semeadora e trator)

O trabalho 1 calcula o custo de três conjuntos de 15 linhas, com trator New Holland [e8856f36, planilha Plan1]:

- Conjunto 1: semeadora hidráulica PSH, com trator NH 5610 (75 cv).
- Conjunto 2: semeadora de arrasto PSA, com trator NH 4810 (66 cv).
- Conjunto 3: semeadora direta articulada SDA, com trator NH 4810 (80 cv).

As larguras úteis são 2450 mm (PSH e PSA) e 2212 mm (SDA). Os custos desta planilha não são confiáveis (veja a seção de notas).

### Especificações de semeadoras

Os documentos trazem a tabela técnica de três famílias de semeadoras [65183864]:

- **PSH (hidráulica)**: de 11 a 15 linhas, espaçamento de 175 mm, largura útil de 1750 a 2450 mm, peso de 650 a 860 kg, potência de 60 a 75 cv. Exemplo com 15 linhas: 212 L (170 kg) de semente, 338 L (378 kg) de adubo, 860 kg, 75 cv.
- **PSA (arrasto)**: de 15 a 25 linhas, espaçamento de 175 mm, largura útil de 2450 a 4200 mm, peso de 1050 a 1930 kg, potência de 65 a 90 cv. Exemplo com 15 linhas: 316 L (253 kg) de semente, 434 L (486 kg) de adubo, 1050 kg, 65 a 70 cv.
- **SDA (direta articulada)**: de 15 a 23 linhas, espaçamento de 158 ou 175 mm, largura útil de 2212 a 3500 mm, peso de 2370 a 3520 kg, potência de 80 a 105 cv. Exemplo com 15 linhas: 595 L (475 kg) de semente, 570 L (635 kg) de adubo, 2370 kg, 80 a 90 cv.

Dados comuns: discos duplos de 330 mm, profundidade de semeadura de 0 a 60 mm e distribuição de adubo de 40 a 398 g por 50 m de linha [65183864].

### Potência de tratores

A planilha TATU (031afca5) lista a potência no motor, em cv, por marca e modelo. Faixa geral: de cerca de 50 cv (Agrale 5050, Massey Ferguson 235) a 935 cv de motor (Caterpillar D11R). Exemplos: John Deere 5403/5600 com 75 cv, 7810 com 175 cv e 8410 com 270 cv; Massey Ferguson 9240 com 255 cv; Case Steiger 9350 com 310 cv; Zanello 700 C com 300 cv [031afca5, planilha TATU]. Para Caterpillar e Challenger a tabela traz potência do motor e potência líquida em colunas separadas. A tabela completa está no original.

### Nutrição da cana-de-açúcar (monografia de custos, 2007)

O trabalho, de 18/08/2007, é um estudo de custos de sistemas mecanizados com revisão sobre nutrição da cana-de-açúcar. Foi lido até a linha 116 de 205, e para no começo da seção de enxofre [a0659e08]. Não foram lidas as partes sobre cálcio e magnésio.

- **Nitrogênio**: é o nutriente exigido em maior quantidade, e sua recuperação pela planta fica em 50 a 60% [a0659e08]. Na cana-planta recomenda-se 30 a 40 kg de N/ha no sulco de plantio, e a adubação é dispensada quando há leguminosa antes. Na cana-soca usa-se 1 kg de N por tonelada de colmos [a0659e08]. Produzir 1 t de amônia a partir de gás natural exige cerca de 42 milhões de BTU (10.584.400 kcal). O custo energético por kg de nutriente é de 16.800 kcal para N, 3.040 kcal para P2O5 e 2.100 kcal para K2O [a0659e08].
- **Fósforo**: é o nutriente mais limitante da produtividade de biomassa em solos tropicais, por causa da fixação pelos óxidos de Fe e Al. Na implantação usam-se, em média, 100 a 200 kg de P2O5/ha. São citados superfosfatos, termofosfato magnesiano e multifosfato magnesiano, este último com magnésio e enxofre [a0659e08].
- **Potássio**: é absorvido em grande quantidade, junto com o nitrogênio. O cloreto de potássio é a fonte padrão, e cerca de 95% da produção mundial de potássio vai para fertilizantes. Reis Jr. et al. (1998), com 90 ensaios, propõem a relação K⁺·(Ca²⁺ + Mg²⁺)^−0,5 como critério de resposta à adubação potássica: 0,2840 é o limite acima do qual a resposta fica improvável e a adubação deixa de ser econômica [a0659e08].
- **Enxofre**: é absorvido como sulfato. O sulfato se move para cima na planta, por isso a carência aparece primeiro nas folhas novas [a0659e08].

### Termos e glossário

A legenda [af827662] define as variáveis do método. O trabalho [a0659e08] e a planilha [b52e4969] trazem análises pedidas pelo exercício: custo horário, CPO, gráficos de CPO por eficiência, variação de cada variável em 10%, CCE por eficiência, espaçamento reduzido e influência da velocidade.

## Números, tabelas e recomendações

- Custo horário base: R$ 178,60/h (planilha) ou R$ 183,78/h (exercício) [b52e4969, planilha 1ª; af827662].
- Custo por área a 62% de eficiência: R$ 369,32/ha (planilha) ou R$ 380,04/ha (exercício) [b52e4969; f016ea3b].
- Custo por tonelada a 62% de eficiência: R$ 4,37/t (planilha) ou R$ 4,50/t (exercício). A legenda cita R$ 4,49/t [af827662].
- Capacidade operacional: 0,78 ha/h com 100% de eficiência e 1,5 m de largura; 0,4836 ha/h a 62% [b52e4969, planilha 1ª].
- Consumo do trator: 47,4 L/h, com FC = 0,14 L/(cv·h) e motor de 332 cv [b52e4969, planilha Plan2].
- Perdas da colhedora: 4,6% a 3,5 km/h; 45,9% a 7,5 km/h [b52e4969, planilha Plan11].
- Semeadora PSH 15 linhas: largura de 2450 mm, 75 cv, 860 kg [65183864].
- Potência de referência para SDA 15 linhas: 80 a 90 cv [65183864].
- Adubação nitrogenada em cana: 30 a 40 kg de N/ha na cana-planta; 1 kg de N por tonelada de colmos na soca [a0659e08].
- Fósforo na implantação: 100 a 200 kg de P2O5/ha [a0659e08].
- Limite de resposta ao potássio pela relação K⁺·(Ca²⁺ + Mg²⁺)^−0,5: 0,2840 [a0659e08].

## Fórmulas e métodos

As fórmulas do método estão na seção de conteúdo. Passo a passo do cálculo, a partir das planilhas [af827662; b52e4969]:

1. Calcular CFA e dividir pelo número de horas por ano, NHA = VUH/VUA.
2. Calcular CMH e CCH, e somar para obter o CV.
3. Somar CFA/NHA e CV para obter CH (R$/h).
4. Calcular CCE a partir da largura e da velocidade, depois CCO com a eficiência.
5. Dividir CH por CCO para obter o custo por hectare, e dividir esse valor pela produtividade para obter o custo por tonelada.

## Questões de prova e exercícios

Os exercícios são de cálculo de custo horário e custo operacional de um trator com semeadora:

- **Exercício PINEIA 1** (9232c3df): dados de VI, VF, juros, vida útil, consumo, potência, preço do diesel, largura, velocidade e produtividade, com as fórmulas e uma legenda [9232c3df]. O valor inicial aparece como R$ 65.000 no enunciado e como R$ 650.000 nas planilhas; é provável erro de digitação, mas não é possível confirmar pelo texto.
- **Tabela 1 do exercício** (ff10660d): seis variações sobre a base (sobe o valor inicial, o juro, o preço do diesel, a produtividade e a velocidade em 10%). Resultado base: CH = R$ 183,79/h; COP = R$ 380,04/ha; CPO = R$ 4,50/t. Aumentar 10% no preço do diesel, no valor inicial ou nos juros aumenta o CPO em 4,2%, 5,8% e 1,4%. Aumentar 10% na produtividade ou na velocidade reduz o CPO para R$ 4,09/t [ff10660d].
- **Trabalho 1** (e8856f36): cálculo de três conjuntos mecanizados (semeadora e trator), ver a seção de conteúdo.
- **Resposta do exercício** (af827662): CH = R$ 183,78/h e CPO = R$ 4,49/t.

Análises pedidas no exercício: custo horário, CPO, gráfico de CPO por eficiência, variação de cada variável, CCE por eficiência, espaçamento reduzido e influência da velocidade [af827662].

## Notas de revisão

- **Duas versões da planilha de custo**: b52e4969 e f016ea3b quase não diferem, mas a aba 10% i usa juros diferentes. Use as abas base para comparar.
- **Largura de trabalho inconsistente**: a aba Plan2 de b52e4969 diz 3 m, e as abas de cálculo dizem 1,5 m. Os resultados das abas base usam 1,5 m (CCE = 0,78 ha/h).
- **Trabalho 1 com erros evidentes** (e8856f36): o juro (i) foi digitado em valor absoluto (11.250 e 3.750) em vez de taxa; o fator FRM foi digitado como 90.000, em vez de fator perto de 1. Por isso o custo fixo do trator sai em R$ 739 milhões, e os totais de COP saem em centenas de milhões de reais. Esses totais não servem para nada. Só a metodologia é aproveitável.
- **Trabalho 1, conjunto 2**: com juro de 12,5%, o custo fixo do trator sai em R$ 13.462,50, plausível; o erro vem do FRM.
- **Monografia parcial** (a0659e08): a leitura parou na metade e não cobre cálcio, magnésio nem a parte de referências completas.
- **Dados de 2007**: preço do diesel de R$ 1,62/L e custos de máquina são de 2007 e precisam de atualização antes de qualquer uso.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 031afca5 | Cópia de Potência no motor dos tratores.xls | tabela de potência de tratores por marca e modelo (planilha TATU) | integral |
| 65183864 | Especificações Técnicas.doc | tabela técnica das semeadoras PSH, PSA e SDA | integral |
| b52e4969 | Gerenciamento.xls | planilhas do método de custo operacional e sensibilidade, 11 abas (uma sem texto) | integral |
| f016ea3b | Gerenciamento1.xls | versão quase igual à anterior, 12 abas | integral |
| ff10660d | GERENCIAMNETO PINÉIA.doc | tabela de resultados do exercício, seis variações | integral |
| 9232c3df | PINEIA 1 - GERENCIAMNETO.doc | enunciado do exercício, dados, fórmulas e legenda | integral |
| e8856f36 | trabalho 1.xls | custo de três conjuntos semeadora e trator, com erros de digitação | integral |
| a0659e08 | capa tumba gerenciamento.doc | monografia de custos com revisão sobre nutrição da cana | parcial (até a linha 116 de 205) |
| af827662 | Legenda.doc | legenda das variáveis, dados padrão, fórmulas e análises pedidas | integral |

Versões: b52e4969 e f016ea3b são versões quase idênticas da mesma planilha. 9232c3df e ff10660d tratam do mesmo exercício.

## Termos de busca

custo operacional de máquinas; custo horário; CPO; COP; capacidade operacional; eficiência de campo; largura de trabalho; custo fixo anual; custo variável; depreciação; juros sobre capital; consumo de combustível; trator; semeadora; semeadora hidráulica; semeadora de arrasto; plantio direto; conjunto mecanizado; colhedora de cana; perdas de cana; velocidade de colheita; potência do motor; cana-de-açúcar; adubação nitrogenada; fósforo; potássio; enxofre; relação K:(Ca+Mg)

{% endraw %}

[← disciplinas](./) · [painel](../)
