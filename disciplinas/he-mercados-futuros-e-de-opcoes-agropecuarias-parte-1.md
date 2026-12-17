---
layout: default
title: "Mercados Futuros e de Opções Agropecuárias: resumo do acervo (parte 1 de 4)"
description: "Pasta de origem: ESALQ/Mercados Futuros e de Opções Agropecuárias · 11 documentos neste resumo · período do material: 2005–2010 (datas no texto: 2005,…"
---

# Mercados Futuros e de Opções Agropecuárias: resumo do acervo (parte 1 de 4)

{% raw %}

Pasta de origem: `ESALQ/Mercados Futuros e de Opções Agropecuárias` · 11 documentos neste resumo · período do material: 2005–2010 (datas no texto: 2005, 2006, 2008 e 2010; tabela de volatilidade de 2004 a 2008; arquivos com data de modificação de 2014)

## Visão geral

Material da disciplina Mercados Futuros e de Opções Agropecuários da ESALQ/USP (LES 453, 1º semestre de 2010), com o professor Pedro Valentim Marques, e de treinamentos e documentos da BM&F sobre derivativos de milho. O foco é o milho: o contrato futuro de milho com liquidação financeira em Campinas, os contratos de base de preço (Cascavel, Paranaguá, Rio Verde e Triângulo Mineiro), as opções sobre esse futuro e o indicador de preço do milho ESALQ/BM&FBovespa. Há também a base teórica de formação de preços agropecuários, a análise de previsão (fundamentalista e grafista), exemplos de hedge para produtor e para empresa, e um guia de conversão de unidades da CBOT (Chicago).

Temas mais bem cobertos: especificações do novo modelo de negociação de milho (2008), indicador de preço, hedge com futuros e opções, formação de preços. Temas só de passagem: análise gráfica (uma série de slides com nomes de gráficos, sem explicação de regras), financiamento da comercialização (lista de instrumentos). Black & Scholes e curvas de opções aparecem apenas no programa do curso, não no material lido.

## Conteúdo por tema

### Formação de preços e características da produção agropecuária

- A produção agropecuária é comercializada como commodity (sem diferenciação), é bruta, geralmente perecível, sazonal e atomizada. O planejamento da produção é feito meses ou anos antes da entrega, quando o mercado pode ter mudado [a35d4dc4, slides 3–4].
- Problema típico do setor: preços baixos e relativamente instáveis (risco de preço), oferta difícil de ajustar à demanda, clima, pragas e doenças. O produtor é tomador de preço; há poucos compradores e poucos vendedores de insumos [a35d4dc4, slide 4; 3b30686c, slide 12].
- Demanda agregada é a soma das demandas individuais; a curva é em geral negativamente inclinada (Q = a − bX). Oferta: S = b + px. O preço de mercado é o ponto de equilíbrio entre as duas [a35d4dc4, slides 8–13].
- Negociação de preços: individual (contratos a termo, troca insumo-produto, soja verde, a fixar, over the corner) ou em mercados organizados (bolsas de mercadorias, leilões eletrônicos, bolsas de futuros). Mercado físico ou disponível, mercado a termo e mercados futuro e de opções [a35d4dc4, slides 22–23].
- Movimentos de preço: tendência, ciclos e sazonalidade [a35d4dc4, slides 19–21; 66c7303d, aula 1].
- Formas de financiar a comercialização: crédito rural oficial, crédito não tradicional, compras a termo, barter, CPR (física e financeira), CDCA, LCA e CRA [a35d4dc4, slide 25].
- Análise fundamentalista: estuda oferta (produção mais estoque inicial), demanda e estoques. Consumo do país produtor = EI + Prod − EXP − EF; do país consumidor = EI + IMP − EF. Estoque para uso (STU, stocks to use): com estoques baixos, o preço fica mais sensível a qualquer variável [3b30686c, slides 4–10].
- Erros típicos do produtor segundo o material: olhar para trás ao decidir o plantio; esperar colher para vender (é preferível vender em parcelas); querer um preço redondo sem critério [3b30686c, slide 12].

### Análise de preços: fundamentalista e grafista

- Análise fundamentalista: deduz a trajetória de preços pela compreensão dos fatores de oferta e procura. Fatores: produção dos principais países, consumo mundial, ritmo de exportações, estoques, política econômica, câmbio, juros, clima, preços relativos, relatórios de safra e acordos internacionais [3b30686c, slides 4–6]. Passos do analista: séries históricas de oferta, demanda e carry-over; relação histórica entre preço e carry-over; projeção para o ano seguinte [3b30686c, slide 11].
- Demanda do milho: avicultura e suinocultura (rações), depois indústria de moagem seca (farinha, fubá, canjiquinha, gérmen) e úmida (amido) [3b30686c, slide 7].
- Análise grafista (técnica): estudo do movimento do mercado com gráficos para prever a tendência futura dos preços. Princípios: preços passados dão origem aos correntes; os preços se movem em tendência e a tendência persiste; mudanças nos fundamentos aparecem antes nos preços [3b30686c, slides 13–16]. Ferramentas citadas: gráfico de barras, média móvel, linha de tendência, volume e contratos em aberto, oscilador de Bollinger, gráficos de velas [3b30686c, slides 17–22].
- Oscilador de Bollinger, como escrito no material: compra-se quando o oscilador passa a valores positivos e vende-se quando passa a negativos. Usar com um segundo oscilador para fixar stop [3b30686c, slide 21].
- Velas, como escrito no slide: "vela preta: preço de abertura abaixo do fechamento; vela branca: fechamento abaixo da abertura". Essa convenção é o inverso da usual; confira com outra fonte antes de usar [3b30686c, slide 22].

### Mercado futuro: princípios e mecanismos

- Mercado futuro: padronização dos contratos (objeto, cotação, unidade de negociação, meses de vencimento, número de vencimentos, último dia de negociação, margem de garantia). Intercambialidade: a operação inversa transfere a obrigação a terceiro. Margem de garantia depositada na abertura da posição; ajuste diário; encerramento por entrega física (agropecuários), financeiro antes do vencimento ou financeiro no vencimento (convergência) [04a4900b, p. 5–9].
- Posição líquida: soma dos contratos negociados por um mesmo cliente para um mesmo vencimento. Exemplo do material: comprou 50, vendeu 30, fica comprado em 20 [04a4900b, p. 7].
- Ajuste diário: no dia de abertura, (PAt − PO) × M × n; nos dias seguintes, (PAt − PAt−1) × M × n. Positivo: crédito ao comprado; negativo: débito [04a4900b, p. 10–11; 2d142793, p. 2].
- Para o vendido, o ajuste tem sinal contrário: AD = −(PAt − PO) × 450 × n; AD = −(PAt − PAt−1) × 450 × n [66c7303d, modelo de simulação].
- Exemplo do material, 100 contratos de boi gordo a R$ 60/@ (contrato de 330 @): cada R$ 1,00 de variação do preço de ajuste vale R$ 33.000 [04a4900b, p. 11].
- Base de preço = preço à vista − preço futuro. Mercado normal: base < 0; mercado invertido: base > 0 [04a4900b, p. 12].

### Hedge com futuros

- Hedge de venda (proteção contra queda): a perda no mercado físico é compensada pelo ganho no futuro. Hedge de compra (proteção contra alta): o contrário [04a4900b, p. 13].
- Exemplo de hedge de venda (produtor de milho, 45 mil sacas = 100 contratos de 450 sacas): preço à vista de R$ 19,00; futuro de junho de R$ 18,75; base de 0,25. Preço final = Pf1 + B2. Os sete cenários do material dão preço final de R$ 18,75; 18,75; 19,00; 20,00; 18,00; 20,00 e 17,75 [04a4900b, p. 14–15].
- Exemplo de hedge de compra (empresa, mesmas quantidades e preços de entrada, posição comprada de 100 contratos): preço final de R$ 18,75; 19,00; 19,00; 17,75; 17,25; 20,00 e 20,00 nos sete cenários [04a4900b, p. 16–17].
- Exemplo do folheto BB/BM&F, produtor com colheita de 60.000 unidades a custo de US$ 25 e futuro a US$ 30: venda de contratos garante US$ 30 líquidos em qualquer cenário (lucro de US$ 300.000). Ajustes diários de exemplo: preço de ajuste de US$ 29,60 e depois US$ 30,20 geram crédito de US$ 24.000 e débito de US$ 36.000 [a188c8be, p. 1].

### Opções

- Definições: call (opção de compra) e put (opção de venda). Titular paga prêmio e tem o direito; lançador recebe o prêmio e tem a obrigação. Opções americanas podem ser exercidas a qualquer momento até o vencimento; europeias só no vencimento. Preço de exercício é fixado antes da negociação; prêmio é o preço praticado [04a4900b, p. 18–21].
- Hedge com put (café arábica, exemplo do material): comprou futuro a US$ 85/saca e put com strike de US$ 80 e prêmio de US$ 1,50/saca. Cenário de alta (futuro e físico a US$ 95): ganho de US$ 10 no futuro, put não exercida, resultado final de −US$ 86,50/saca. Cenário de baixa (US$ 75): perda de US$ 10 no futuro, put exercida com ganho de US$ 3,50, resultado final de −US$ 81,50/saca. O texto escreve "R$" no último cálculo, mas o exemplo está em dólar [04a4900b, p. 22–26].
- Opção de venda como seguro (folheto BB/BM&F): put com strike de US$ 30 e prêmio de US$ 2 garante preço líquido mínimo de US$ 28 (lucro mínimo de US$ 180.000 no exemplo). Se o preço ficar a US$ 30 ou acima, a opção não é exercida [a188c8be, p. 2].
- Call de dólar (exemplo de importação): importação de US$ 2 milhões em 90 dias, call com strike de R$ 3,00 e prêmio de R$ 0,05 por US$ (R$ 100.000). Custo máximo de R$ 3,05 por US$. O custo final vai de R$ 2,75 (dólar a R$ 2,70) a R$ 3,05 (dólar a R$ 3,00 ou mais) [04a4900b, p. 27–28].

### Novo modelo de negociação de milho (BM&FBOVESPA, 2008)

- Ofício Circular 047/2008-DP, de 11/09/2008, lança a partir de março de 2009 o modelo: futuro de milho com liquidação financeira, com preço formado em Campinas (SP); opções de compra e de venda sobre esse futuro; e contratos futuros de base de preço com entrega física. O contrato futuro atual (em grão, a granel, em reais) fica mantido, sem novos vencimentos [4794a3a0, p. 1].
- Objetivos declarados: integrar o mercado brasileiro de milho, aumentar a liquidez, reduzir o impacto das variações regionais sobre os agentes, aumentar a eficiência do hedge e dar visibilidade à entrega física [4794a3a0, p. 1].
- Problema que motiva o modelo: Campinas é a principal praça formadora de preço, mas há mercados regionais relevantes, o que reduz a eficiência do hedge no contrato atual. Risco de base: a base oscila mais que o preço [aeb91aa8, slides 6, 8].
- Volatilidade das bases (% ao ano, 2004 a 2008): Rio Verde 25,4; 25,1; 27,7; 27,1; 28,1. Lucas do Rio Verde 35,3; 31,3; 32,3; 35,4; 27,8. Uberlândia 21,1; 25,6; 26,6; 24,6; 35,0. Cascavel 22,5; 23,4; 25,6; 21,9; 25,7. Dourados 26,0; 22,9; 25,2; 21,3; 21,6 [aeb91aa8, slide 8].
- Benefícios listados: reduz o risco de base; aumenta a eficiência do hedge; valoriza mercados regionais; dá visibilidade à entrega física; minimiza problemas tributários; atrai participantes [aeb91aa8, slide 11].
- Exemplo de fixação de preço local (seminário): vende Campinas a R$ 23,60/saca e vende base Cascavel a −R$ 4,00, resultando em R$ 19,60/saca no local; com Paranaguá, base −R$ 2,35 resulta em R$ 21,25/saca [aeb91aa8, slide 17].

### Contratos de milho: especificações

- Contrato futuro de milho com liquidação financeira (código CCM): cotação pelo indicador ESALQ/BM&FBOVESPA de Campinas, em R$/saca de 60 kg líquidos; lote de 450 sacas (27 t); meses de janeiro, março, maio, julho, agosto, setembro e novembro; vencimento no dia 15 (ou dia útil seguinte). Oscilação máxima de 5%, suspensa nos últimos três dias do primeiro vencimento. Liquidação no vencimento pela média dos três últimos dias úteis do indicador [4794a3a0, p. 2–3; aeb91aa8, slides 12–14].
- Limite de posição: até 25% das posições em aberto por vencimento ou 1.400 contratos (o maior dos dois); cai para 20% quando o contrato vai a entrega física e está a 10 dias úteis ou menos do início da intenção de entrega [4794a3a0, p. 3 e p. 10].
- Custos do futuro: emolumentos R$ 0,25/contrato; registro 20% dos emolumentos; permanência R$ 0,002 [4794a3a0, p. 4].
- Opções sobre o futuro de milho: prêmio em R$/saca; 450 sacas; meses iguais aos do futuro; vencimento no dia 15. Exercício automático no vencimento, só para posições com resultado positivo (compra: liquidação acima do strike; venda: abaixo). Titular que não quer exercer deve bloquear até as 14h do vencimento. Sem limite de oscilação do prêmio. Limite de posição de 20% ou 2.700 contratos. Emolumentos de 30% dos do futuro e registro de 5%. Código de opção: CCM + mês (jan=F, mar=H, mai=K, jul=N, ago=Q, set=U, nov=X) + ano + C ou P + strike de seis dígitos [4794a3a0, p. 5–7]. O slide 15 do seminário diz "opção do tipo americana", com exercício automático no vencimento [aeb91aa8, slide 15].
- Contrato futuro de base de preço de milho: diferencial entre o preço da região-base e o futuro de Campinas, em R$/saca, podendo ser positivo, nulo ou negativo. Bases autorizadas: Triângulo Mineiro (CTM), Cascavel (COP), Rio Verde (CRV) e Paranaguá (CPG). Oscilação máxima de R$ 1,00/saca. Emolumentos R$ 0,04/contrato; taxa de liquidação de 0,45% sobre o valor da liquidação financeira da entrega física; permanência isenta [4794a3a0, p. 8–11; aeb91aa8, slides 18–22].
- Objeto do contrato de base no mercado interno: milho amarelo, semiduro, da última safra brasileira, até 14% de umidade, até 1% de impurezas (peneira de 3 mm), até 6% de grãos ardidos ou brotados e até 12% de quebrados, partidos ou chochos. No mercado externo (base portuária, Paranaguá): até 14,5% de umidade, 1,5% de impurezas (4,76 mm), 3% de quebrados, 20 ppb de aflatoxina, 5% de danificados (no máximo 1% ardidos ou germinados) e 0,10% de mamona [2d142793, p. 1–2; 4794a3a0, p. 8].
- Hedgers listados: produtores, cooperativas, cerealistas, indústrias processadoras, suinocultores, avicultores, pecuaristas, importadores, exportadores e fornecedores de insumos [2d142793, p. 3].
- Liquidação por entrega física: o vendedor deposita o milho num armazém cadastrado, com certificado de peso e qualidade de supervisora credenciada; a intenção de entrega vai do 5º dia útil antes do último dia de negociação até o penúltimo dia. O comprador tem 5 dias úteis para verificar a qualidade; laudos de contraprova podem ser pedidos. Pagamento no 3º dia útil após a alocação; repasse ao vendedor no 5º dia útil, desde que a nota fiscal original esteja na Bolsa [2d142793, Anexo I; aeb91aa8, slides 23–25].
- Valor de liquidação do contrato de base: VL = (F + B) × 450 × n, com F = preço de ajuste do futuro de Campinas no último dia e B = média dos três últimos preços de ajuste do contrato de base [2d142793, p. 4; aeb91aa8, slide 26].
- Cotação em R$/saca: no mercado interno, livre de ICMS; para exportação (base portuária), livre de quaisquer encargos [2d142793, p. 1].

### Indicador de preço do milho (ESALQ/BM&FBOVESPA, Campinas)

- Produto: milho amarelo semiduro, tipo 2, até 14% de umidade, 1% de impurezas (3 mm), até 6% de ardidos ou brotados, até 12% de quebrados. Unidade: R$/saca de 60 kg [51a01f32, p. 3].
- Negócios de lotes (atacado, entre empresas), no mercado disponível, posto em armazém na região de Campinas. Região de cálculo: Campinas, Amparo, Jaguariúna, Mogi-Mirim, Pirassununga, Jundiaí, Americana, Piracicaba, Limeira, Tietê, Indaiatuba, Itu e regiões intermediárias [51a01f32, p. 3–4].
- Cálculo: média aritmética dos preços à vista. Prazos são descontados pela taxa CDI. Sem ICMS (negócios dentro de SP com ICMS diferido; de outros estados sem o ICMS de 12% ou 8,4%, conforme o caso). Ofertas dentro de um desvio-padrão da média; descartam-se valores além de dois desvios-padrões [51a01f32, p. 5–8].
- Periodicidade diária; agentes consultados: cooperativas, cerealistas, avicultura e suinocultura, indústria de ração, indústria alimentícia e corretores. Pesquisa de 24 regiões em 10 estados; dados de balcão em 16 regiões e de lotes em 21; cerca de 300 preços por dia (125 de balcão e 175 de lotes). Havia 42 colaboradores [51a01f32, p. 15–17].
- O material não traz data de publicação do indicador. Os slides 9 a 14 têm só títulos (conteúdo em imagem).

### Regulação e legislação dos contratos

- Padrões de classificação do milho: disposições gerais da Portaria 845, de 8/11/1976, do Ministério da Agricultura, e Portaria Complementar 11, de 12/4/1996. Restrições sanitárias ou fitogenéticas impostas por autoridade passam a valer sobre a especificação [2d142793, p. 3].
- Clientes residentes liquidam em reais; não residentes, em dólar na praça de Nova York, pelos bancos liquidantes [2d142793, p. 3].

### Disciplina e avaliação (LES 453, 1º semestre de 2010)

- Objetivo: funcionamento dos mercados futuros e de opções agropecuários e estratégias de gestão de risco de preço; acesso e interpretação de informações; principais bolsas do agronegócio brasileiro [66c7303d].
- Programa: princípios econômicos de formação de preços; princípios dos mercados futuros (hedge de venda, base, nível ótimo de hedge, cross-hedge, arbitragem, especulação); estratégias avançadas (CPR física e financeira, cash and carry, liquidação por indicador de preços, contrato a termo com preço a fixar, ex-pit); análise de preços (fundamentalista e grafista); operacionalização e bolsas (CBOT, CSCE, BM&F, Rofex, Dalian, Zhengzhou); opções (prêmio, Black & Scholes, influência de preço, prazo, juros e volatilidade) e aplicações (troca insumo-produto, compra e venda antecipada de soja) [66c7303d].
- Avaliação: 1ª prova parcial em 28/04; 2ª prova em 23/06; prova repositiva em 30/06 (matéria toda). Média final = 0,3 × P1 + 0,3 × P2 + 0,4 × média dos trabalhos (trabalhos em grupo, seminários e short quizzes). Programa "Corretor por um dia" ao final [66c7303d].
- Bibliografia citada: Marques, Mello e Martines Fo. (2008); Hull (2003); Futures Industry Institute (1995, trad. 1998); BM&F (1998) [66c7303d; a35d4dc4, slide 26].

### Treinamento BM&F para gerentes do Banco do Brasil

- Derivativos são ativos cujo valor depende de outro ativo subjacente. Hedge: operação para proteger contra oscilações não desejadas. Definições de futuro e de opção segundo Hull (2005) [04a4900b, p. 2–4].
- Sugestão do BB ao produtor: vincular o crédito de custeio à proteção de preço, com venda de futuros ou compra de put [a188c8be, p. 1].

### Guia de conversão de unidades (CBOT)

- Contratos CBOT: milho, trigo, aveia e soja têm 5.000 bushels por contrato; arroz em casca tem 2.000 cwt; farelo de soja tem 100 short tons; óleo de soja tem 60.000 libras [86cdd28a, p. 3–9].
- Fatores de conversão para milho: preço em $/bushel × 39,36825 = $/tonelada métrica; bushels × 0,0254012 = toneladas métricas. Exemplo do material: 11.000 t de milho = 433.051 bushels [86cdd28a, p. 2–3].
- Outros fatores (preço por unidade × fator = $/t): trigo e soja 36,7437; aveia 58,016368; arroz (cwt) 22,04622 cwt por t; óleo de soja 2.204,622 libras por t; farelo de soja, $/short ton × 1,102311 = $/t [86cdd28a, p. 4–9, 13–15].
- Peso do bushel: milho 56 lb; trigo e soja 60 lb; aveia 38 lb [86cdd28a, p. 3–7].
- Códigos de mês: F jan, G fev, H mar, J abr, K mai, M jun, N jul, Q ago, U set, V out, X nov, Z dez. Tickers: ZC milho, ZW trigo, ZS soja, ZM farelo, ZL óleo, ZO aveia, ZR arroz [86cdd28a, p. 11–12].
- Horários de pregão da CBOT (versão de 1º de agosto de 2006): milho das 9h30 às 13h15 (Chicago); pregão eletrônico noturno das 18h30 às 6h. São Paulo fica 4 horas à frente de Chicago no fuso padrão [86cdd28a, p. 10–11].

## Números, tabelas e recomendações

- Contrato futuro de milho (Campinas): 450 sacas de 60 kg (27 t); oscilação de 5%; emolumentos R$ 0,25/contrato; permanência R$ 0,002 [4794a3a0, p. 2–4].
- Contrato de base: oscilação de R$ 1,00/saca; emolumentos R$ 0,04/contrato; taxa de liquidação 0,45% [4794a3a0, p. 10–11].
- Opções: emolumentos 30% dos do futuro; registro 5%; limite de 20% ou 2.700 contratos [4794a3a0, p. 7].
- Limite de posição: 25% ou 1.400 contratos (futuro e base); 20% perto da entrega física [4794a3a0, p. 3 e p. 10].
- Volatilidade de bases de preço, % ao ano (2004–2008): entre cerca de 21% e 35%, conforme a praça e o ano (tabela na seção Novo modelo) [aeb91aa8, slide 8].
- Boi gordo: contrato de 330 @; R$ 1,00 de variação = R$ 33.000 por contrato [04a4900b, p. 11].
- Hedge de produtor (folheto): 60.000 unidades; custo US$ 25; futuro US$ 30; put com strike US$ 30 e prêmio US$ 2 [a188c8be].
- Hedge de importação: US$ 2 milhões; strike R$ 3,00; prêmio R$ 0,05 por dólar [04a4900b, p. 27].

## Fórmulas e métodos

- Ajuste diário (comprado), primeiro dia: AD = (PAt − PO) × 450 × n; dias seguintes: AD = (PAt − PAt−1) × 450 × n [2d142793, p. 2; 04a4900b, p. 10].
- Ajuste diário (vendido): AD = −(PAt − PO) × 450 × n; AD = −(PAt − PAt−1) × 450 × n [66c7303d].
- Liquidação do contrato de base: VL = (F + B) × 450 × n [2d142793, p. 4].
- Base: B = Pv − Pf, em que Pv é o preço à vista e Pf o preço futuro [04a4900b, p. 12].
- Preço final do produtor em hedge de venda: Pf1 + B2 (preço futuro de entrada mais a base no vencimento) [04a4900b, p. 15].
- Preço líquido com put: preço de exercício − prêmio (US$ 30 − US$ 2 = US$ 28) [a188c8be, p. 2].
- Custo final da importação com call: no caso de alta do dólar acima do strike, custo = strike + prêmio [04a4900b, p. 28].
- Posição líquida: comprados − vendidos, para um mesmo vencimento [04a4900b, p. 7].
- Conversões do guia CBOT: $/bushel × 39,36825 = $/t (milho); bushels × 0,0254012 = t (milho) [86cdd28a, p. 3].

## Questões de prova e exercícios

O lote não tem provas nem gabaritos. O que há é o programa e as formas de avaliação da disciplina (provas parciais, repositiva, trabalhos) [66c7303d]. Exercícios resolvidos no material, com resposta: operações de hedge do produtor de milho (cenários de preço final) [04a4900b, p. 14–17]; hedge com put de café e hedge com call de dólar [04a4900b, p. 22–28]; ajustes diários do boi gordo [04a4900b, p. 11]; ajuste diário do folheto de produtor, com preço de ajuste de US$ 29,60 e US$ 30,20 [a188c8be, p. 1].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 2d142793 | 172.rar / Contrato base preço milho.pdf | especificações do contrato futuro de base de preço do milho (Ofício 047/2008) | integral |
| 51a01f32 | 172.rar / Indicador_preco_Milho (nome do arquivo omitido) | metodologia do indicador ESALQ/BM&FBovespa de Campinas | integral (slides 9–14 sem texto, só títulos) |
| aeb91aa8 | 172.rar / Negociacao_Milho (nome do arquivo omitido) | seminário de 16/09/2008 sobre o novo modelo de negociação de milho | integral |
| 4794a3a0 | 172.rar / Novos contratos milho_OC047-2008.pdf | Ofício Circular 047/2008-DP com as especificações de futuro, opções e bases | integral |
| 3b30686c | 172.rar / Previsão de Preços Futuros.pptx | análise fundamentalista e grafista (Prof. Pedro V. Marques) | integral |
| a35d4dc4 | 79.rar / Formação de Preços_aula1.ppt | fundamentos de formação de preços e tipos de negociação | integral (slide 28 é propaganda de livro, não usada) |
| 66c7303d | 79.rar / LES 453_2010.docx | programa, avaliações e bibliografia da disciplina (1º sem. 2010) | integral |
| 9e08431b | 79.rar / normas.pdf | manual de normas da ESALQ para dissertações e teses (2005); sem relação com o tema da disciplina | parcial (até a linha 639 de 2.807); sem conteúdo aproveitável para o tema |
| 04a4900b | 80.rar / ApresGerentes.pdf | treinamento de derivativos da BM&F para gerentes do Banco do Brasil | integral |
| a188c8be | 80.rar / FolhetoHedge.pdf | estratégias de hedge para produtor rural (BB e BM&F) | integral |
| 86cdd28a | 91.rar / Agricultural metric conversion guide.pdf | guia de conversão de unidades e contratos da CBOT (2006) | integral |

Versões: nenhuma entre estes arquivos.

## Termos de busca

mercado futuro de milho; contrato de base de preço; base de preço; risco de base; hedge de venda; hedge de compra; opções de compra e de venda sobre futuro; put; call; prêmio de opção; ajuste diário; margem de garantia; liquidação financeira; entrega física; indicador de preço do milho Campinas; CEPEA ESALQ; BM&FBOVESPA; Cascavel; Paranaguá; Rio Verde; Triângulo Mineiro; CPR; CDCA; LCA; CRA; análise fundamentalista; análise grafista; estoque para uso; formação de preço agropecuário; conversão de bushel; CBOT

{% endraw %}

[← disciplinas](./) · [painel](../)
