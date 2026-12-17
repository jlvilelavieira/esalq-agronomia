---
layout: default
title: "Mercados Futuros e de Opções Agropecuárias: resumo do acervo (parte 4 de 4)"
description: "Pasta de origem: ESALQ/Mercados Futuros e de Opções Agropecuárias · 7 documentos neste resumo · período do material: 2003 a 2010 (sínteses publicadas de…"
---

# Mercados Futuros e de Opções Agropecuárias: resumo do acervo (parte 4 de 4)

{% raw %}

Pasta de origem: `ESALQ/Mercados Futuros e de Opções Agropecuárias` · 7 documentos neste resumo · período do material: 2003 a 2010 (sínteses publicadas de 2003 a 2009; cotações e relatórios de 2010; relatório WASDE de 12/01/2010)

## Visão geral

Esta parte é a aplicação prática da disciplina. Há apresentações e notas de aula do Prof. Pedro V. Marques (ESALQ/USP) sobre derivativos agropecuários: por que operar futuros, a diferença entre mercado físico, a termo e futuro, hedge de venda e de compra, base, ajuste diário, margem, opções e cross-hedge. Há também a coleção "Síntese Agropecuária" da BM&F, com operações simuladas (arbitragem, trava de exportação, delta-hedge), uma especificação do contrato futuro de soja em grão da BM&F, um modelo de planilha de simulação e um relatório WASDE do USDA de janeiro de 2010, usado como fonte de fundamentos (oferta e demanda). O material é antigo e os preços são de 2004 a 2010. Use-o para entender a mecânica e os cálculos, não como cotação atual.

Autoria: as apresentações e notas são do Prof. Pedro V. Marques (ESALQ/USP). A bibliografia básica citada no material é Marques, Mello e Martines Filho, "Mercados Futuros Agropecuários" (Campus/Elsevier, 2008), e Hull, "Options, futures and other derivatives" (5ª ed., 2003). As sínteses da coleção da BM&F aparecem assinadas por Fabiana Salgueiro Perobelli. O WASDE é do Interagency Commodity Estimates Committees do USDA.

Temas melhor cobertos: hedge (venda, compra, cross-hedge), base e preço objetivo, ajuste diário, opções (call, put, prêmio, exercício). Temas só de passagem: análise técnica (citada como conceito), CPR e barter (um slide cada), e as sínteses de 2003 a 2010, que aparecem só como lista de títulos.

## Conteúdo por tema

### Por que operar mercados futuros

Motivos apresentados: garantia de preço, venda antecipada, troca insumo-produto, empresa que quer garantir a compra de matéria-prima, e especulação [a418829d, slide 2]. A apresentação afirma que o agronegócio responde por cerca de 1/3 da riqueza gerada no país [a418829d, slide 3]. O resultado de um negócio é a receita (preço × quantidade) menos os custos (preço dos insumos × quantidade usada), e os riscos são de produção e de preço [a418829d, slide 4].

### Mercados físico, a termo, futuro e bolsas

Mercado físico: troca de produto por dinheiro na hora. Mercado a termo: preço fixado antecipadamente, com ou sem antecipação de recursos, negociado de forma particular e sem padronização (exemplos: soja verde, CPR). Mercado futuro: contratos padronizados negociados em bolsa [a418829d, slide 5; bd6c47af, p. 7]. Bolsas de futuros são associações sem fins lucrativos, organizadas pelos próprios corretores [bd6c47af, p. 8]. Diferença para bolsa de valores: a ação representa parte do controle da empresa; o contrato futuro é um instrumento de gestão de risco e não representa participação em empresa [a418829d, slide 6; bd6c47af, p. 9]. Exemplo de preço físico no posto (álcool a R$ 1,26 por litro) contra preço futuro de etanol para novembro de 2008 (US$ 568,10 por m³) [a418829d, slide 5].

Tendências do agronegócio citadas: demanda por serviços, homogeneização da demanda global, preocupação com bem-estar e meio ambiente, rastreabilidade, concentração de empresas, blocos comerciais, menor intervenção governamental, crédito privado e gerenciamento de risco [bd6c47af, p. 6].

Contratos agropecuários da BM&F (janeiro de 2010), com tamanho, cotação, meses e local de entrega [bd6c47af, p. 14]:
- Café arábica (ICF): 100 sacas de 60 kg; US$/saca; meses 3, 5, 7, 9, 12; entrega em município de SP.
- Boi gordo (BGI): 330 arrobas; R$/@; todos os meses; entrega em Araçatuba.
- Açúcar cristal (ISU): 270 sacas de 50 kg; US$/saca; meses 2, 4, 7, 9, 11; entrega em município de SP.
- Milho com liquidação financeira (CCM): 450 sacas de 60 kg; R$/saca; meses 1, 3, 5, 7, 8, 9, 11; Campinas.
- Soja em grão a granel (SOJ): 450 sacas de 60 kg; US$/saca; meses 3, 4, 5, 6, 7, 8, 9, 11; Porto de Paranaguá.
- Etanol (ETN): 30 m³; US$/m³; todos os meses; Porto de Santos.

Operação em bolsa: o cliente não opera direto. O corretor orienta, representa o cliente e responde perante a bolsa [bd6c47af, p. 37]. Na BM&F, o sistema de negociação eletrônica (GTS) registra todas as operações, e a câmara de compensação garante as negociações. Todos os negócios são apregoados em pregão, de viva voz ou eletrônico [a418829d, slides 19, 22]. Negociação via internet (WTr) começou no fim de 2004 [a418829d, slide 16].

### Hedge: venda, compra e cross-hedge

Hedge é assumir na bolsa uma posição futura contrária à do mercado físico. Hedge de venda protege contra queda de preço; hedge de compra protege contra alta [a418829d, slide 23; bd6c47af, p. 21]. O produtor compra insumos, usa sua capacidade produtiva e entrega o produto: está comprado no físico e entra vendido no futuro. Um frigorífico que vende carne para entregar no futuro está vendido e entra comprado no futuro [a418829d, slide 24].

Exemplo de hedge de venda (soja em Ponta Grossa): em outubro de 2009, o produtor vende 10 contratos futuros de soja da BM&F com vencimento em março de 2010, a US$ 21,44 por saca. Supõe-se base zero, então preço objetivo = 21,44 + 0 = US$ 21,44 por saca [a418829d, slide 25; bd6c47af, p. 22]. Se o mercado cai para US$ 20,00 por saca, ele vende localmente a 20,00 e recebe US$ 1,44 na bolsa (ajustes), totalizando 21,44. Se o mercado sobe para US$ 22,59, ele vende localmente a 22,59 e paga US$ 1,15 na bolsa, também totalizando 21,44 [a418829d, slides 26-27; bd6c47af, p. 23-24].

Exemplo de hedge de compra (cooperativa com contrato de exportação de soja para a União Europeia): preço objetivo de compra de US$ 21,44 por saca. Se a soja sobe para US$ 22,59 na compra local e a cooperativa recebe US$ 1,15 na bolsa, o custo líquido é 21,44 [a418829d, slides 29-30; bd6c47af, p. 26-27].

Diagrama de retorno: numa posição vendida, o saldo cresce quando o futuro cai e diminui quando sobe; numa comprada, o inverso [a418829d, slide 28; bd6c47af, p. 25, 28].

Cross-hedge: quando não há contrato futuro correspondente, o administrador toma posição em mercado futuro correlacionado. O hedge só protege bem se os movimentos forem altamente correlacionados, e o coeficiente de correlação r indica a força dessa relação (r = +1 quando os movimentos são totalmente acompanhados). Exemplos: boi gordo para boi magro, álcool para contratos de cana, café arábica para produtores de conilon, grão de soja para comprador de farelo de soja [a418829d, slides 70, 74-75].

Nível ótimo de hedge: a regra prática apresentada é proteger a parte da produção que garante pagar as dívidas, e hedgear o restante aos poucos, para formar um preço médio. Há modelos matemáticos para a decisão, mas o material não os detalha [a418829d, slide 76].

### Base: definição, fatores e uso

Base = preço físico − preço futuro. A apresentação define base como preço à vista na cidade menos preço futuro, explicada por frete, impostos, barreiras sanitárias, excesso ou falta de produto na região, tipo e qualidade do produto e custos de internalizar ou exportar [a418829d, slide 48]. Na prática, usa-se média diária histórica, e o preço futuro é o do primeiro vencimento [a418829d, slide 50]. Os preços futuros encerram no preço físico no vencimento [a418829d, slide 32].

Risco de base: a base não é constante e varia com oferta, demanda local, transporte e impostos [a418829d, slide 50]. Para o hedge de venda, base que fortalece é boa e base que enfraquece é ruim; para o hedge de compra, o contrário [a418829d, slides 47, 51].

Exemplo de cálculo com base: base de Ponta Grossa −1,31 e futuro de US$ 21,44 por saca, preço objetivo = 21,44 − 1,31 = US$ 20,13 [a418829d, slide 52]. Cenário com base constante: futuro cai para 20,00, preço na cidade fica em 18,69 (base −1,31); ajustes de +1,44; resultado 18,69 + 1,44 = 20,13, igual ao objetivo [a418829d, slide 53]. O material traz exercícios em branco para base que enfraquece (preço na cidade 18,50) e base que fortalece (preço na cidade 19,50), com o preço futuro caindo para 20,00 [a418829d, slides 54-55]. Há ainda um cenário em que o futuro sobe para 22,59 e o preço na cidade sobe para 22,89 [a418829d, slide 56]. Um exemplo de simulação com base média de −3,62 está no slide 57, sem os números completos extraídos.

### Ajuste diário, margem e custos (BM&F)

Ajuste diário: liquidação financeira diária dos ganhos e perdas dos contratos futuros. Reduz o risco de inadimplência e o montante de margem a depositar. Se um participante não paga o ajuste, a bolsa o retira da negociação e executa a margem [a418829d, slide 36]. O preço de ajuste é a média ponderada para contratos líquidos e a call de fechamento para contratos pouco líquidos [a418829d, slide 36].

Regra geral: comprado paga se os preços caem e recebe se sobem; vendido recebe se caem e paga se sobem [a418829d, slide 42; bd6c47af, p. 29].

Exemplo de conta de ajuste (apresentação): venda de 10 contratos de maio de 2010 a 22,81 (450 sacas por contrato); ajuste de 720,00 em 08/01 (preço de ajuste 22,65), 450,00 em 11/01 (22,55) e recompra a 21,96 em 12/01, com preço de ajuste 21,95. Saldo final de 2.655,00 e fluxo acumulado de 3.825,00. A prova é Total = −(Preço final − Preço inicial) × tamanho × número de contratos [a418829d, slide 37]. Exemplo de venda de 10 contratos de setembro de 2005 a 15,25, recompra a 14,90, com ajuste total de 1.575,00 [bd6c47af, p. 30].

Margem de garantia: comprador e vendedor depositam margem, que fica na bolsa até o fim da operação e é devolvida ao encerrar a posição. A bolsa aceita dinheiro, CDB, carta de fiança, ouro, ações e títulos do governo [a418829d, slide 43; bd6c47af, p. 32]. Pelo regulamento de soja, residentes podem depositar dinheiro, ouro, cotas do FIF, títulos públicos e privados (com autorização), cartas de fiança, ações e cotas de fundos fechados de ações; não residentes depositam dólares ou títulos do Tesouro americano [cefca923, p. 4].

Custos: taxa operacional básica de 0,30% em operação normal e 0,07% em day trade, sobre o preço de ajuste do segundo vencimento em aberto. Sócios efetivos pagam no máximo 75% dos custos operacionais [cefca923, p. 4]. A apresentação traz um valor de custo de 0,64% sobre o valor do contrato, mas o texto extraído não detalha a composição [a418829d, slide 45].

### Especificação do contrato futuro de soja em grão (BM&F)

Objeto: soja brasileira tipo exportação, com óleo base 18,5%, umidade até 14%, impurezas base 1% (máximo 2%), avariados máximo 8% (com até 5% ardidos), grãos verdes máximo 10%, quebrados máximo 30%, e tolerância de 0,005% de mamona [cefca923, p. 1]. Cotação em US$ por saca de 60 kg, variação mínima de US$ 0,01 por saca, unidade de negociação de 27 t ou 450 sacas. Vencimentos: março, abril, maio, junho, julho, agosto, setembro e novembro. Último dia de negociação: o nono dia útil antes do primeiro dia do mês de vencimento [cefca923, p. 1].

Entrega: o ponto de referência é a soja no armazém ou silo portuário depositada para embarque no porto de Paranaguá (PR). O aviso de entrega é registrado entre o 14º e o 10º dia útil antes do mês de vencimento. A tolerância de quantidade é de 67,5 kg (0,25% da unidade). O contrato é exclusivo para exportação [cefca923, p. 2-4].

Liquidação no vencimento: valor = preço de ajuste × (100 − desconto %)/100 × peso (kg)/60, fórmula reconstruída do texto extraído, que está fragmentado. Pagamento em US$ para não residentes e em reais para residentes, pela taxa de câmbio referencial da BM&F [cefca923, p. 3-5]. Hedgers típicos: produtores, cooperativas, cerealistas, indústrias, importadores e exportadores de soja e fornecedores de insumos [cefca923, p. 4].

Conversão de cotação (apresentação): cotação em cents por bushel × 36,74541 = US$ por tonelada, e cents por bushel × 0,02205 = US$ por saca (ex.: 1408,75 cents/bu = US$ 31,06 por saca). O texto também mostra o valor de US$ 30,99 pelo outro método. 1 bushel de soja = 27,214 kg [a418829d, slides 67-68].

### Opções: conceitos, prêmio e exercício

Opção é um instrumento que dá ao titular (comprador) o direito, mas não a obrigação, de comprar ou vender um contrato futuro até uma data, a um preço determinado (strike ou preço de exercício). O lançador (vendedor) tem a obrigação de cumprir se for exercida. O comprador paga um prêmio; o vendedor recebe o prêmio [331ea902, p. 3-4, 7-9]. Call (compra) dá o direito de comprar; put (venda) dá o direito de vender. Opção americana pode ser exercida até a data de exercício; europeia só na data de exercício. A classificação não tem relação com a localização das bolsas [331ea902, p. 5-6].

Opções limitam a perda ao prêmio pago e mantêm o ganho com alta (ou queda) favorável do futuro. Vantagens: limitam o prejuízo ao prêmio, permitem ganhos extras, não têm ajustes diários e o comprador não deposita margem. Desvantagens: prêmio pode ser alto e há risco de base [bd6c47af, p. 30; 331ea902, p. 3].

Encerramento: o comprador pode exercer e receber a diferença entre o preço de exercício e o preço de ajuste do futuro correspondente, ou revender a opção. O lançador encerra comprando uma opção igual (mesma commodity, vencimento e preço de exercício) [331ea902, p. 10]. Quem lança pode ser investidor, fundo ou produtor, e é possível ser comprador e lançador ao mesmo tempo [bd6c47af, p. 29]. Na BM&F, há contratos de opção de compra e de venda sobre futuro de soja, e o comprador de opção não deposita margem [331ea902, p. 12].

Fórmulas de opção de venda (put) e de compra (call), no texto de exercício [331ea902, p. 21]:
- Put: preço objetivo PO = Pe + base + prêmio (Pe = preço de exercício). Resultado financeiro = Pfís + prêmio.
- Call: PO = −(Pe + base + prêmio). Resultado financeiro = Pfís + prêmio.

Exemplo de put (café arábica, comprado em 02/05/2008, vencimento setembro de 2008): Pe = US$ 150,00 por saca, prêmio US$ 4,65, futuro a US$ 159,60, fora do dinheiro, base zero, preço objetivo = 145,35 [331ea902, p. 22]. Cenários com futuro (e preço físico) a 145,00, 150,00, 159,60 e 170,00 dão resultados finais de 145,35, 145,35, 154,95 e 165,35 [331ea902, p. 23].

Exemplo de call (café arábica, mesma data, Pe = US$ 200,00 por saca, prêmio US$ 3,80): o resultado é um custo de compra, com preço objetivo −203,80 [331ea902, p. 24]. Cenários com futuro a 160, 180, 200, 220 e 240 dão custos finais de 163,80, 183,80, 203,80, 203,80 e 203,80 [331ea902, p. 25]. Para o comprador de call, a leitura é: proteção na alta, com ganho também na queda.

Opções de soja (exercícios sem resposta no texto): produtor em Luiz Eduardo (BA), base histórica de −5,79 US$, compra de put com Pe de 1020 ¢/bu, futuro de novembro em 985 e 6/8 ¢/bu; e indústria de ração que compra call com a mesma Pe [331ea902, p. 26-27]. As respostas não estão no texto.

Especificações de opções de soja do CME (texto obtido por OCR): tick de 1/8 de centavo por bushel; limite diário de US$ 0,70 por bushel, expansível para US$ 1,05 e depois US$ 1,60; exercício por aviso à câmara até as 18:00 (Chicago) do dia de exercício [331ea902, p. 17]. O valor por contrato impresso no OCR (56,25) não bate com 1/8 de centavo × 5.000 bushels; por isso está marcado como [ilegível].

### Estratégia com opções e simulações (Síntese Agropecuária)

A coleção "Síntese Agropecuária" da BM&F, de novembro de 2003 a 2010, traz operações comentadas em formato de caso. Os títulos cobrem: arbitragem (café arábica, açúcar e álcool), trava de exportação (frango), delta-hedge (milho), contrato a termo versus futuro, CPR financeira indexada ao boi gordo, cash and carry (álcool anidro, café), spread (boi gordo, milho, café, etanol), barter, opções de milho e soja, volatilidade, base do boi e do milho, limite de oscilação e formação do preço da soja em reais [c2d73a88, p. 2-4].

Arbitragem de café arábica (NYBOT × BM&F, 2003): o trader vendeu 42 contratos na NYBOT a 66,05 ¢/lb e comprou 120 contratos na BM&F a 51,41 ¢/lb. Depois de 25 pregões, reverteu a 56,10 e 45,89 ¢/lb. Contrato NY de 37.500 lb (283,50 sacas); fator de conversão 1,3228. Resultado NYBOT = US$ 156.718,27; BM&F = −US$ 87.622,27; resultado líquido = US$ 69.096,00 [c2d73a88, p. 5].

Trava de exportação de frango (março-julho de 2004): frigorífico fecha exportação de 1.000.000 kg de frango a US$ 0,90/kg, com câmbio de R$ 2,91/US$ na data, receita de R$ 2.619.000 [c2d73a88, p. 10]. Para travar receita e custo, comprou milho para maio a R$ 22,07/saca (R$ 0,37/kg) e vendeu câmbio para julho a R$ 3,01/US$, garantindo receita de R$ 2,70/kg. Dados do texto: ciclo do frango de 47 dias; 3 kg de milho por ave; cerca de 70% da ração é milho; o milho representava 13% do preço de venda do frango em janeiro de 2004 [c2d73a88, p. 10].

Delta-hedge de milho (cooperativa exportando 90 mil sacas): a alternativa de venda de 200 contratos futuros de 450 sacas, ou de compra de puts pelo delta da opção [c2d73a88, p. 11]. O restante do caso não foi lido.

Cash and carry, spreads, volatilidade, CPR, barter: são citados nas sínteses (lista) e nos slides da apresentação. Os cálculos completos dessas sínteses não foram lidos.

### Fundamentos de oferta e demanda: WASDE de janeiro de 2010

O WASDE (USDA, 12 de janeiro de 2010, relatório 478) traz as estimativas do ano-safra 2009/10. Pontos de milho: produção recorde de 13,2 bilhões de bushels (+230 milhões); estoques finais de 1.764 milhões de bushels, maior desde 2005/06; estoque/uso de 13,5% (contra 13,9% em 2008/09); preço médio na fazenda de US$ 3,40 a 4,00 por bushel [00c9aff3, p. 1-2]. Sorgo: preço US$ 3,05 a 3,55/bu [00c9aff3, p. 2].

Pontos de soja: produção recorde de 3.361 milhões de bushels; rendimento recorde de 44,0 bushels/acre; exportações recordes de 1.375 milhões de bushels, puxadas pela China; esmagamento de 1.710 milhões de bushels; estoques finais de 245 milhões de bushels; preço médio de US$ 8,90 a 10,40/bu; óleo a US$ 0,36 a 0,39/lb; farelo a US$ 265 a 315/short ton [00c9aff3, p. 3]. Soja mundial recorde de 253,4 milhões de toneladas, com o Brasil em 65 milhões (+2 milhões) [00c9aff3, p. 4].

Trigo: estoques finais dos EUA 76 milhões de bushels acima do mês anterior; exportações de 825 milhões de bushels, as menores desde 1971/72; preço médio de US$ 4,70 a 5,00/bu [00c9aff3, p. 1]. Arroz: 219,85 milhões de cwt; estoques finais de 42,8 milhões de cwt [00c9aff3, p. 2-3]. Açúcar: estoques finais de 1,14 milhão de short tons [00c9aff3, p. 3]. Algodão: estoques finais de 4,3 milhões de fardos (30% do uso); preço de 57 a 64 ¢/lb [00c9aff3, p. 5].

O relatório traz a agenda de divulgação de 2010 [00c9aff3, p. 6]. Os números são de janeiro de 2010 e devem ser lidos como exemplo de método, não como série atual.

Análise fundamentalista (notas de bd6c47af): prevê o preço a partir da oferta (clima, doenças, estoques, barreiras, políticas governamentais) e da demanda (economia, câmbio, juros, inflação, exportações) [bd6c47af, p. 41-42]. Análise gráfica: estudo do movimento de preços com gráficos, com princípios como "o movimento do mercado reflete tudo" e "os preços movem-se dentro de uma tendência e a tendência persiste" [bd6c47af, p. 43-46].

### Títulos de crédito e formação do preço (CPR e barter)

CPR (Cédula de Produto Rural), criada pela Lei 8.929 de 22/08/1994: o produtor é o emitente, pode endossar, o financiador fica com o papel, aceita aval bancário e é negociada em leilão eletrônico em bolsas credenciadas [a418829d, slide 82]. Regras de crédito citadas: crédito de cerca de 70% da área dada como garantia, adiantamento de aproximadamente US$ 5,00 por saca, penhor de safra de 1º grau e avalista até US$ 250.000 por CPF, e hipoteca de 1º grau em proporção de 2 para 1 acima disso [a418829d, slide 86]. Fonte citada: Savoia (org.), "Agronegócio no Brasil: uma perspectiva financeira" (2009), p. 117-118 [a418829d, slides 83-84].

Internalização da soja: a diferença entre o preço de Chicago e o de Rondonópolis é o diferencial ou base. Exemplo de base histórica: 7,29 − 12,88 = −5,59, sem unidade no texto extraído. O prêmio de porto é o equalizador do preço no porto no dia da negociação; depende de oferta e demanda internacional (CME), frete, estrutura do porto, câmbio, condições de embarque e qualidade [a418829d, slides 78-79].

Barter (troca de insumos): exemplo de usina em Ribeirão Preto que investe US$ 123.000 em 15/10/2007 para pagar em 15/12/2007. Com base média histórica de −10 e futuro de janeiro a US$ 420 por m³, o preço esperado em Ribeirão Preto é US$ 410 por m³ [a418829d, slides 87-88].

### Por que o mercado de futuros usa pouco no Brasil

Razões listadas pelo material: falta de familiaridade e restrição natural do produtor rural aos mecanismos de bolsa; necessidade de ajustes diários, que geram custos imprevisíveis no momento; risco de base associado à sazonalidade de fretes na liquidação; e dificuldades operacionais [bd6c47af, p. 50]. Condições de funcionamento que o material considera ideais: mercado atomizado, mercado físico forte, ausência de controle governamental, volatilidade de preço e facilidade de padronização da commodity [bd6c47af, p. 39].

## Números, tabelas e recomendações

- Contrato de soja BM&F: 450 sacas de 60 kg (27 t); cotação em US$/saca; variação mínima US$ 0,01/saca; tolerância de 67,5 kg; taxa operacional de 0,30% (normal) e 0,07% (day trade) [cefca923, p. 1-4].
- Contrato de milho BM&F: 450 sacas de 60 kg; R$/saca; Campinas [bd6c47af, p. 14].
- Contrato de boi gordo BM&F: 330 arrobas; R$/@; Araçatuba [bd6c47af, p. 14].
- Custo de operação em futuros da BM&F: 0,64% do valor do contrato (apresentação; sem detalhamento) [a418829d, slide 45].
- Preço de venda de soja em Ponta Grossa: US$ 21,44/saca (março de 2010), base zero [a418829d, slide 25].
- Base de Ponta Grossa: −1,31; preço objetivo US$ 20,13/saca [a418829d, slide 52].
- Conta de ajuste de soja (10 contratos × 450 sacas): ajuste de 720,00 e 450,00 em dias sucessivos; saldo de 2.655,00 [a418829d, slide 37].
- Arbitragem de café: US$ 156.718,27 (NYBOT), −US$ 87.622,27 (BM&F), líquido US$ 69.096,00 [c2d73a88, p. 5].
- Trava de frango: 1.000.000 kg a US$ 0,90/kg; R$ 2.619.000 de receita no câmbio de R$ 2,91/US$; trava de R$ 2,70/kg [c2d73a88, p. 10].
- Milho (Campinas, jan. 2004): R$ 18,80/saca (R$ 0,31/kg) [c2d73a88, p. 10].
- Soja (WASDE jan. 2010): ver a seção de fundamentos acima [00c9aff3, p. 3-4].
- CPR: adiantamento de cerca de US$ 5,00 por saca; penhor de safra de 1º grau até US$ 250.000 por CPF [a418829d, slide 86].
- Opções de soja (CME, texto do OCR): tick de 1/8 ¢/bu; limite diário de US$ 0,70/bu, expansível para US$ 1,05 e depois US$ 1,60 [331ea902, p. 17]. Valor por contrato [ilegível].

## Fórmulas e métodos

- Base = preço físico − preço futuro [a418829d, slide 48].
- Preço objetivo (hedge de venda) = preço futuro + base [a418829d, slide 25].
- Ajuste diário da posição vendida: AD = −(preço de ajuste atual − preço da operação) × tamanho do contrato × número de contratos; para posição comprada, o sinal inverte. Ajuste total = −(preço final − preço inicial) × tamanho × número de contratos [a418829d, slide 37; edc26ea2].
- Ajuste pelo preço de ajuste do dia anterior: AD = −(PAt − PAt−1) × tamanho × n [edc26ea2].
- Valor de liquidação no vencimento (soja BM&F): VL = preço de ajuste × (100 − desconto %)/100 × peso (kg)/60 [cefca923, p. 3].
- Conversão cents/bu → US$/t: (cents/100) × 36,74541. Conversão cents/bu → US$/saca: cents/bu × 0,02205 [a418829d, slides 67-68].
- Resultado de arbitragem: Nybot = n × 283,50 × (preço de venda − preço de recompra) × 1,3228; BM&F = n × 100 × (preço da compra − preço da venda) × 1,3228 [c2d73a88, p. 5].
- Put: PO = Pe + base + prêmio; Call: PO = −(Pe + base + prêmio) [331ea902, p. 21].
- Número de contratos = quantidade ÷ tamanho do contrato (ex.: 90.000 sacas ÷ 450 = 200 contratos) [c2d73a88, p. 11].
- Correlação (r) entre físico e futuro; o hedge é mais efetivo quanto mais alto o r [a418829d, slide 70].

## Questões de prova e exercícios

O material traz exercícios típicos da disciplina, muitos sem resposta no texto:
- Cálculo do preço objetivo e do resultado com base que fortalece ou enfraquece (slides 54-56 de a418829d, em branco).
- Conversão de cotação CBOT de cents/bu para US$/saca e US$/t (slides 67-69 de a418829d).
- Cálculo do ajuste diário e do ajuste total de uma posição vendida ou comprada, com preenchimento da planilha de simulação (slide 38 de a418829d; edc26ea2).
- Escolha do preço de exercício de put e call e comportamento da base até o vencimento (331ea902, p. 26-28).
- Exercício resolvido de put e de call de café (331ea902, p. 22-25), com cenários de preço.
- Cálculo de custo e preço objetivo de put e call de soja em reais por saca, com cenários (331ea902, p. 26-27), sem resposta no texto.
- Simulação de exportação de frango e de milho com hedge de dois mercados (c2d73a88, p. 10-11).

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 00c9aff3 | wasde.pdf | relatório WASDE do USDA (12/01/2010, relatório 478) | parcial (até a linha 283 de 2.366: destaques de trigo, milho, arroz, soja, açúcar, carnes e algodão; sumário) |
| a418829d | Fundamentos de Futuros11_les453.pptx | apresentação do Prof. Pedro V. Marques (ESALQ/USP) sobre futuros agropecuários | parcial (até a linha 561 de 690: até o slide 88; slides 89-112 não lidos) |
| cefca923 | Futuro soja.pdf | especificação do contrato futuro de soja em grão a granel da BM&F | integral (278 de 278 linhas) |
| edc26ea2 | Planilha_simulação de operação.docx | modelo de planilha para simulação de operação em futuros (sem dados preenchidos) | integral (30 de 30 linhas); modelo vazio, com fórmulas de ajuste |
| bd6c47af | definição e funcionamento dos mercados agropecuarios.pdf | notas de aula do Prof. Pedro V. Marques: definições, hedge, ajustes, opções, análise, bibliografia | integral (485 de 485); 13 das 57 páginas sem texto extraível |
| 331ea902 | mercados futuros de commodities agropecuarias.pdf | notas sobre opções agropecuárias, cotações da BM&F e CME (2010), com exercícios | integral (1.043 de 1.043); 9 páginas por OCR, com colunas embaralhadas em cotações |
| c2d73a88 | Simulação de operações utilização mercados futuros e opções agropecuarias.pdf | coleção "Síntese Agropecuária" da BM&F (2003-2010), com sumário de títulos e casos | parcial (até a linha 372 de 10.097: sumário das sínteses, arbitragem de café, trava de frango e delta-hedge de milho até a p. 11) |

Nenhum documento deste grupo foi classificado como sem conteúdo aproveitável. Os slides da apresentação com imagem (gráficos, cotações) não têm texto extraído; os números que constam estão nos textos.

## Termos de busca

mercados futuros, derivativos agropecuários, hedge de venda, hedge de compra, cross-hedge, own-hedge, base, base histórica, preço objetivo, preço esperado, ajuste diário, margem de garantia, margin call, câmara de compensação, clearing, BM&F, BM&FBOVESPA, CBOT, CME, opções de compra, opções de venda, call, put, prêmio, strike, preço de exercício, delta-hedge, cash and carry, arbitragem, trava de exportação, CPR, barter, WASDE, USDA, oferta e demanda de soja, soja em grão, boi gordo, milho, café arábica, etanol, farelo de soja

{% endraw %}

[← disciplinas](./) · [painel](../)
