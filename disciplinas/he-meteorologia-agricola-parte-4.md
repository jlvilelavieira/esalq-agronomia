---
layout: default
title: "Meteorologia Agricola: resumo do acervo (parte 4 de 8)"
description: "Pasta de origem: ESALQ/Meteorologia Agricola/Meteorologia agrícola · 8 documentos neste resumo · período do material: 2005 e 2007 (capas e planilhas);…"
---

# Meteorologia Agricola: resumo do acervo (parte 4 de 8)

{% raw %}

Pasta de origem: `ESALQ/Meteorologia Agricola/Meteorologia agrícola` · 8 documentos neste resumo · período do material: 2005 e 2007 (capas e planilhas); normais climatológicas 1961–1990; demais anos citados: 1971, 1988, 1994, 1999, 2001, 2003

## Visão geral

Material das aulas 4 a 9 da disciplina de Meteorologia Agrícola (LCE 306 / LCE 360, ESALQ/USP), em apresentações .ppt numeradas, com testes rápidos no fim de algumas aulas, e duas planilhas de balanço hídrico (.xls). Os professores que assinam as apresentações são Paulo Cesar Sentelhas e Luiz Roberto Angelocci. A planilha de balanço hídrico cita também Glauco de Souza Rolim, como autor da ferramenta BHaula v.3 (1999).

Os temas mais bem cobertos são radiação solar e balanço de energia, temperatura do ar e do solo, evapotranspiração (com vários métodos de estimativa) e balanço hídrico climatológico. Circulação atmosférica, massas de ar, frentes e ENOS aparecem na aula 4. Umidade do ar, duração do período de molhamento e precipitação aparecem na aula 7, mas a leitura dessa aula parou no slide 37 (pluviômetros), então o vento não foi lido. As aulas 5, 7, 8 e 9 foram lidas só até o ponto indicado na tabela de documentos. Por isso os temas do fim delas (por exemplo, o balanço hídrico seqüencial de 2004 na aula 9) estão incompletos aqui.

## Conteúdo por tema

### Estrutura e composição da atmosfera

A troposfera é a camada onde ocorrem os fenômenos meteorológicos. Na estratosfera está a maior concentração de O3, e a temperatura sobe com a absorção da radiação solar pelo ozônio [2b8de9db, slides 3–4]. Em volume de ar seco, a matriz básica é N2 (~78%), O2 (~21%) e outros gases (~1%). Há componentes variáveis em concentrações muito baixas (CO2, O3, CH4, N2O, CFCs) e vapor d'água, de até ~4% [2b8de9db, slide 5]. Fisicamente, os componentes variáveis retêm parte das ondas de calor emitidas pela superfície e atenuam a radiação solar. Biologicamente, o CO2 é matéria-prima da fotossíntese e o vapor d'água regula a transpiração [slide 5]. O slide 6 traz uma tabela de gases de efeito estufa (fontes, concentração, tempo de residência, poder de aquecimento em relação ao CO2), mas os valores não aparecem no texto extraído [2b8de9db, slide 6].

### Radiação solar e balanço de energia

- Absorção e difusão alteram a quantidade, a qualidade e a direção da radiação. A difusão cresce com a espessura da camada atravessada. Partículas muito pequenas (aerossóis) difundem sobretudo ondas curtas (violeta/azul). Poeira produz o céu avermelhado ao nascer e pôr do sol [2b8de9db, slides 8–12].
- A constante solar é Jo = 1.367 W/m² [a243768a, slide 6]. A irradiância extraterrestre corrigida pela distância é Jo' = Jo (d/D)², com (d/D)² = 1 + 0,033 cos(360·NDA/365). Ela vale 1.322 W/m² no afélio (NDA 185) e 1.412 W/m² no periélio (NDA 4). A variação anual é de cerca de 3,3% e não causa as estações do ano [a243768a, slide 7].
- Lei de Wien: T_máx·λ_máx = 2,898×10⁶ nm·K. O Sol (~6000 K) emite ondas curtas, com máximo perto de 500 nm, e a Terra (~300 K) emite ondas longas, com máximo perto de 10.000 nm [a243768a, slides 9, 11].
- Lei de Stefan-Boltzmann: E = ε·σ·T⁴, com ε de 0,95 a 1,00 e σ = 5,67×10⁻⁸ W/m²K⁴ = 4,903×10⁻⁹ MJ/m²dK⁴ [a243768a, slide 10].
- Irradiância no topo da atmosfera, pela lei do cosseno de Lambert: Iz = Jo (d/D)² cos Zh, com cos Zh = sen φ sen δ + cos φ cos δ cos h. A declinação é δ = 23,45 sen[(360/365)(NDA − 80)] e o ângulo horário é h = (hora local − 12)·15 [a243768a, slides 12–14].
- Qo diário = 37,6 (d/D)² [ (π/180)·hn·sen φ·sen δ + cos φ·cos δ·sen hn ], com hn = arccos(−tan φ · tan δ). O símbolo π não aparece no texto extraído da fórmula [a243768a, slide 15]. O fotoperíodo é N = 2·hn/15 = 0,1333·hn [slides 18–19].
- Qo médio anual: 36 MJ/m²d no Equador, 26 MJ/m²d a 40° de latitude Norte e 15 MJ/m²d a 80° Norte. A amplitude anual de Qo cresce com a latitude [a243768a, slides 16–17].
- Irradiância global: Qg = Qo·(a + b·n/N), com Tg = Qg/Qo. Tg médio é 0,50, portanto Qg = 0,50·Qo [a243768a, slides 22–24]. Para Piracicaba, a = 0,25 e b = 0,50 na primavera/verão; a = 0,28 e b = 0,51 no outono/inverno [slide 24]. Sem dados locais, a = 0,29·cos φ e b = 0,52 [slide 26]. Exemplo do slide: φ = −20°, equinócio, Qo = 35,54 MJ/m²d, N = 12 h, n = 8,5 h, resultando em Qg = 22,80 MJ/m²d [slide 26]. Os slides citam faixas de Tg de 0,7 a 0,8 e de 0,2 a 0,3, mas o texto não diz a qual condição de céu cada faixa corresponde. A regra dada é que Tg sobe com a insolação e cai com a nebulosidade [slide 22].
- Instrumentos de medida: actinógrafo (placas bimetálicas, registro contínuo); piranômetro de termopilha (junções quentes e frias, cúpula de quartzo); piranômetro de fotodiodo de silício; tubo solarímetro; sensor quântico (radiação fotossinteticamente ativa, em mol de fótons); pireliômetro (radiação direta); piranômetro com arco metálico (radiação difusa); piranômetro com cúpula específica (infravermelho) [a243768a, slides 27–31]. A insolação é medida com heliógrafo Campbell-Stokes, que usa fita de papelão diferente para verão, outono/primavera e inverno [slide 32].
- Balanço de radiação: Rn = (Qg − r·Qg) + (Qatm − Qsup). Albedo r: água ~5%, florestas 10–15%, culturas mais alto (o limiar de 20% aparece com símbolo ilegível no texto extraído), neve e areia 40–90% [a243768a, slides 33–34]. Na falta de saldo-radiômetro, o BOL pode ser estimado pela equação de Brunt: BOL = −[4,903×10⁻⁹·T⁴·(0,56 − 0,25·√ea)·(0,1 + 0,9·n/N)] para clima úmido, e com (0,34 − 0,14·√ea) para clima seco. T é em kelvin e ea = 0,611·10^(7,5T/(237,3+T))·UR/100 [a243768a, slide 36].

### Circulação geral, massas de ar e frentes

- Forças primárias: gravidade (pressão), flutuação térmica e gradiente horizontal de pressão. Secundárias, quando o ar se move: atrito e Coriolis, que desvia para a esquerda no Hemisfério Sul e para a direita no Hemisfério Norte [2b8de9db, slide 15].
- Na macroescala, os ventos de superfície seguem alísios de NE e SE, ventos de W e de E. A ZCIT é a zona de convergência intertropical, com ar quente e úmido que forma nuvens e chuvas convectivas. A ZCET é a zona de encontro do ar frio polar com o ar tropical, que forma os sistemas frontais [slide 16].
- Ciclones são centros de baixa pressão (L), com ventos convergentes. Anticiclones são centros de alta pressão (H), com ventos divergentes. Ambos desviam o vento por Coriolis. Nos centros costuma haver calmaria. O Ciclone Catarina (Atlântico Sul) gira no sentido horário, e furacão é um ciclone de maiores proporções [slides 18–21].
- Circulações locais: brisa marítima no dia e terrestre à noite. Brisa de vale (anabática, no dia) e de montanha (catabática, à noite). A brisa de montanha pode causar a "geada de canela", em que o frio queima os vasos condutores, a parte aérea morre e a planta rebrota junto ao solo [2b8de9db, slides 30–31]. O vento Föhn ou Chinook é seco e quente a sotavento de barreiras orográficas [slide 32].
- Massas de ar que atuam na América do Sul: equatorial marítima (mE, quente e úmida); equatorial continental (cE, quente e úmida); tropical marítima (mT, amena, condiciona estabilidade e pouca chuva); tropical continental (cT, quente e seca); polar marítima (mP, fria e seca) [2b8de9db, slide 33]. O slide 34 relaciona essas massas às chuvas mensais, em figura sem valores no texto.
- Frentes são zonas de transição entre massas de ar. Frente fria: a massa fria avança, com chuva na passagem e queda de temperatura. Frente quente: a massa quente avança, com chuva amena antes e aumento de temperatura depois. Frentes oclusas e estacionárias dão chuvas intensas e prolongadas; na estacionária, a chuva é contínua [2b8de9db, slides 35–38]. A América do Sul sofre predominantemente influência de frentes frias. As frentes quentes ficam sobre o Atlântico [slide 36].

### ENOS: El Niño e La Niña

El Niño é o aquecimento anômalo das águas superficiais do Pacífico Tropical. La Niña é o resfriamento anômalo. Os dois fenômenos alteram a célula de Walker e o padrão zonal de circulação [2b8de9db, slides 22–24]. Impactos no Brasil, segundo o slide 25:

- La Niña favorece o avanço das frentes frias. Chuvas acima do normal no N e NE, e chuvas reduzidas no S, porque as frentes passam rápido.
- El Niño reduz a convecção no N e NE e bloqueia as frentes frias, que ficam semi-estacionárias no sul do Brasil. Chuvas acima do normal no Sul, e abaixo do normal no N e NE.

Os slides 26 a 29 mostram impactos por trimestre (dezembro a fevereiro e junho a agosto), mas são figuras sem texto.

### Temperatura do solo

- Fatores: condutividade térmica, calor específico e emissividade do solo, que dependem do tipo de solo. Fatores externos: irradiância, temperatura do ar, nebulosidade, chuva e vento. Fatores intrínsecos: tipo de solo, relevo e cobertura [8cd9392f, slide 4].
- Solos arenosos têm maior amplitude térmica diária na superfície, porque são mais porosos e conduzem pior. Solos argilosos têm menor amplitude [8cd9392f, slide 5].
- Relevo: a face norte, no Hemisfério Sul, recebe mais energia. Baixadas acumulam ar frio no inverno e reduzem a temperatura do solo [8cd9392f, slide 6].
- Cobertura: solo desnudo tem grandes variações diárias. Palha ou mulch isola o solo. No café, a amplitude entre 6 e 12 h foi muito maior sem cobertura do que com cobertura [8cd9392f, slides 7–8]. Em inverno e em locais sujeitos a geada, a cobertura agrava a geada, porque impede o solo de armazenar calor durante o dia [slide 7].
- Variação diária: a máxima ocorre entre 12 e 14 h na superfície e mais tarde em profundidade. Variação anual: máximas no verão e mínimas no inverno, com pequeno atraso em profundidade [8cd9392f, slide 9].
- Medida: geotermômetros de mercúrio (dilatação de líquido), termopares, termistores e geotermógrafo [8cd9392f, slide 11].
- Temperatura média do solo, convencional: (Ts7h + Ts14h + Ts21h)/3. Em estações automáticas, a média de n observações [8cd9392f, slide 12].
- Estimativa a partir da temperatura do ar, para Latossolo Roxo desnudo, com Ts = a + b·Tar: 2 cm: −4,56 + 1,38·Tar; 5 cm: −3,61 + 1,33·Tar; 10 cm: −2,59 + 1,28·Tar; 20 cm: −1,70 + 1,22·Tar; 40 cm: 0,62 + 1,12·Tar; 100 cm: 7,27 + 0,81·Tar [8cd9392f, slide 13]. Exemplos do slide: com Tar = 24 °C, Ts2cm = 28,6 °C e Ts100cm = 26,7 °C; com Tar = 17 °C, Ts2cm = 18,9 °C e Ts100cm = 21,0 °C.

### Temperatura do ar

- Transporte de calor sensível: por condução molecular, lenta e restrita à camada limite superficial; e por difusão turbulenta, rápida, que leva calor e vapor para camadas superiores [8cd9392f, slides 14–15].
- Fatores macroclimáticos: latitude, altitude, correntes oceânicas, continentalidade/oceanidade, massas de ar e frentes. Topoclimáticos: relevo, configuração e exposição. Microclimáticos: cobertura do terreno [slide 16].
- Variação diária: a máxima ocorre de 2 a 3 h após o pico de energia radiante, e a mínima pouco antes do nascer do sol. Frentes frias e dias nublados achatam a variação [slides 17–18]. O exemplo do diagrama dá Tmin = 15,0 °C e Tmax = 37,5 °C, sem indicar local nem data.
- Medida: abrigo meteorológico com sensor a 1,5–2,0 m, em área plana e gramada. Termômetros de dilatação de líquido (Tmáx, Tmín, bulbo seco e bulbo úmido, no conjunto psicrométrico). Termógrafos de arco metálico. Pares termoelétricos (termopar) e termistores, de coeficiente negativo [8cd9392f, slides 19–22].
- Médias diárias, como aparecem no texto: (Ta9h + Tmáx + Tmín + 2·Ta21h)/5; (Ta7h + Ta14h + 2·Ta21h)/4; (Tmáx + Tmín)/2; e Σ Tai/24 para dados horários de termógrafo. O texto extraído não liga cada fórmula aos rótulos INMET, IAC e "real" [8cd9392f, slide 23].
- Temperatura média mensal normal estimada por regressão: Tmed = a + b·ALT + c·LAT + d·LONG, com altitude em metros e latitude e longitude em minutos de grau. Os coeficientes são para o estado de São Paulo, com o modelo usando só altitude e latitude [8cd9392f, slides 24–25]. A ordem em que a tabela de coeficientes foi extraída não permite associar com segurança cada linha ao mês. Exemplos do slide: Campos do Jordão (23°S, 1.200 m) = 18,3 °C e 12,5 °C; Votuporanga (20°S, 400 m) = 24,1 °C e 19,4 °C, conforme o par de coeficientes. O modelo não vale para o litoral paulista nem para o Vale do Ribeira [slide 25].

### Umidade do ar

- Ar seco, úmido e saturado. Pela lei de Dalton, Patm = P(ar seco) + e. A umidade relativa é UR = (ea/es)·100 [2e6e3715, slides 5–7].
- Pressão de saturação pela equação de Tetens: es = 0,611·10^(7,5·T/(237,3+T)) kPa. Para mmHg use 4,58 e para mb use 6,11 [2e6e3715, slide 8]. Exemplos do slide: às 7 h, Tar = 16 °C, es = 1,82 kPa; às 14 h, Tar = 28 °C, es = 3,78 kPa.
- Pressão real de vapor por UR: ea = UR·es/100. Pela equação psicrométrica: ea = es(Tu) − γ·(Ts − Tu), com γ = 0,067 °C⁻¹ para psicrômetro ventilado e 0,081 °C⁻¹ para não ventilado [2e6e3715, slide 10].
- Outras grandezas: déficit de saturação e = es − ea. Temperatura do ponto de orvalho To = (237,3·Log(ea/0,611)) / (7,5 − Log(ea/0,611)). Razão de mistura w = 0,622·ea/(Patm − ea). Umidade absoluta UA = 2168·ea/(273 + Ts) g/m³. Umidade de saturação US = 2168·es/(273 + Ts) g/m³ [2e6e3715, slide 11]. A base do logaritmo não é explicitada no texto; o exemplo só fecha com logaritmo na base 10.
- Exemplo do slide, com Ts = 28 °C, Tu = 17 °C e Patm = 94 kPa, psicrômetro não ventilado: es = 3,78 kPa; ea = 1,05 kPa; UR = 27,8%; e = 2,73 kPa; To = 7,7 °C; UA = 7,56 g/m³; US = 27,23 g/m³; w = 0,007 g/g [2e6e3715, slide 12]. A leitura no gráfico psicrométrico dá UR de 29% e To de 8 °C [slide 13].
- Instrumentos: psicrômetro Assmann, de ventilação forçada, tido como padrão. Psicrômetros com termopares em abrigos ventilados. Higrógrafo de cabelo, que exige calibração frequente. Sensor capacitivo de polímero, usado em estações automáticas, que também exige calibração e limpeza [2e6e3715, slides 14–17].
- UR diária: é mínima no horário de Tmax e máxima a partir da temperatura do ponto de orvalho. A UR varia inversamente à temperatura do ar [slide 19]. A UR média mensal segue a chuva. Em Manaus é sempre maior que em Piracicaba e Brasília, porque a estação seca é mais curta e menos intensa [slide 20]. No estado de São Paulo, a UR média anual é maior no litoral e menor no norte e noroeste [slide 21].
- Duração do período de molhamento (DPM): tempo em que as superfícies vegetais ficam molhadas, principalmente por orvalho. É essencial para infecções fúngicas e bacterianas [2e6e3715, slide 22]. Medida com sensores elétricos (folha artificial plana ou cilíndrica, para gramado, caule e folhas), que detectam queda de resistência entre eletrodos [slides 23–24]. Estimativa usual: DPM = número de horas com UR > 90%, que funciona bem em clima úmido como o de São Paulo. Em clima semiárido, o limiar precisa ser reduzido [slide 25].
- Gradiente adiabático: ar seco 0,98 °C/100 m; ar saturado 0,4 °C/100 m; ar úmido 0,6 °C/100 m. A atmosfera é instável quando favorece movimentos convectivos e estável quando os inibe [2e6e3715, slides 30–31].

### Precipitação

- A chuva é a forma principal pela qual a água volta da atmosfera à superfície, fechando o ciclo hidrológico. Quantidade e distribuição da chuva definem o clima e o potencial agrícola [2e6e3715, slides 27–28].
- A condensação precisa de núcleos. O principal é o NaCl. Na Amazônia, o 2-metiltreitol, derivado do isopreno emitido pela floresta, é considerado o principal núcleo das chuvas convectivas [slide 29]. O ar se satura por resfriamento adiabático, que é o processo mais comum [slide 30]. A coalescência de gotas gera os elementos de precipitação [slide 32].
- Tipos de chuva:
  - Frontal: generalizada, fraca a moderada, sem horário predominante, de horas a dias.
  - Convectiva: localizada, com grande variabilidade espacial, moderada a forte, à tarde ou início da noite, de minutos a horas.
  - Orográfica: chuva na face a barlavento e sombra de chuva a sotavento [slides 33–35].
- Exemplo orográfico na Serra do Mar, em mm/ano: Santos 2.153; Cubatão 2.530; serra a 350 m 3.151; serra a 500 m 3.387; serra a 850 m 3.874. "S.C. do Sul" aparece com 1.289 mm/ano, sem contexto no texto extraído [2e6e3715, slide 35].
- Medida: a altura pluviométrica é dada em mm, e 1 mm equivale a 1 L/m². O pluviômetro padrão da rede brasileira é o Ville de Paris. Pluviômetros de propriedade têm menor precisão, e recomenda-se área de captação mínima de 100 cm² [slides 36–37].

### Evapotranspiração

- Definições: evaporação é a mudança de fase da água de superfícies livres, do solo e da vegetação úmida. O calor latente de vaporização é de cerca de 2,45 MJ/kg a 20 °C. Transpiração é a passagem de água pelo estômato, seguindo gradientes de potencial hídrico: solo −0,1 a −2 atm; raiz −1 a −10 atm; folha −5 a −40 atm; ar −100 a −1.000 atm. Evapotranspiração é a soma de evaporação e transpiração, sem distinguir as duas [30cd8d4e, slides 6–8].
- ETP ou ETo: evapotranspiração de gramado de 8 a 15 cm, em crescimento ativo, cobrindo totalmente o solo, sem restrição hídrica e com bordadura ampla. Depende só do clima: saldo de radiação, temperatura, umidade e vento. O IAF aparece com símbolo ilegível no texto, seguido de "3" [30cd8d4e, slide 9].
- ETR = ETP·Ks, com Ks ≤ 1, e ETR ≤ ETP. Ks depende da umidade do solo entre CC, PMP, CAD e AFD [slide 10].
- Oásis: ETO = ETP·Ko, válido para UR de 30%, vento de 2 m/s a 2 m, vegetação úmida de 2 m e IAF 3. A ETO é maior que a ETP por causa da advecção de calor sensível de áreas secas vizinhas [slides 11–12].
- Coeficiente de cultura: ETc = Kc·ETP. Para culturas anuais, Kc inicial de 0,3 a 0,5, Kc médio de 0,8 a 1,2 e Kc final de 0,4 a 0,7. Kc acompanha a área foliar [slides 13–14]. ETr = ETP·Kc·Ks [slide 16]. Fatores que afetam a ET: clima (Rn, T, UR, vento), cultura (altura, área foliar, albedo, profundidade radicular) e manejo/solo (espaçamento, plantio direto, capacidade de armazenamento, quebra-ventos) [slide 17].
- Relação ETr/ETc com a água disponível no solo, para sorgo e batata. O texto diz que o sorgo mantém ETr/ETc = 1 até cerca de 65% da água disponível em baixa demanda (ECA < 5 mm/d), e até cerca de 85% em alta demanda (ECA > 7 mm/d). A batata é mais sensível. Essa ordem entre demanda alta e baixa parece invertida em relação ao esperado, e convém conferir no slide 18 [slide 18].
- Tanques de evaporação: o tanque de 20 m² (E20) é o padrão para lagos. Tanque Classe A e GGI-3000 (3.000 cm²) evaporam mais que o de 20 m². Relações para Piracicaba (Oliveira, 1971): E20 = 0,76·ECA = 0,95·EGGI. Para Jaboticabal (Volpe e Oliveira, 2003): E20 = 0,75·ECA = 0,85·EGGI, relação que o slide considera mais confiável por ter série mais longa. Exemplo: E20 = 5 mm/d corresponde a ECA = 6,7 mm/d e EGGI = 5,9 mm/d [30cd8d4e, slides 19–21].
- Lisímetros para medir a ET real: de drenagem, de pesagem (células de carga, usado para cafeeiro), de lençol freático constante (usado para cebola) [slides 22–24].
- Métodos de estimativa da ETP ou ETo [slides 25–35]:
  - Thornthwaite (mensal, só com temperatura média; subestima em clima seco): ETp = 16·(10·Tm/I)^a para Tm abaixo de 26,5 °C, e ETp = −415,85 + 32,24·Tm − 0,43·Tm² acima disso. I = 12·(0,2·Ta)^1,514. a = 0,49239 + 1,7912×10⁻²·I − 7,71×10⁻⁵·I² + 6,75×10⁻⁷·I³. ETP = ETp·COR, com COR = (N/12)·(NDP/30). Exemplo de Piracicaba, janeiro (Tm 24,4 °C, N 13,4 h, NDP 31, Ta 21,1 °C): I = 106,15; a = 2,33; ETp = 111,3 mm/mês; ETP = 128,4 mm/mês, ou 4,14 mm/d [30cd8d4e, slides 25–26].
  - Thornthwaite-Camargo, com temperatura efetiva Tef = 0,36·(3·Tmax − Tmin). Serve para qualquer clima e não subestima o clima seco, mas exige Tmax e Tmin. Exemplo de Piracicaba, julho (Tmax 26 °C, Tmin 13 °C, N 10,6 h): Tef = 23,4 °C; ETP = 92,1 mm/mês (3,0 mm/d). Usando Tmed, dá 60,2 mm/mês (1,9 mm/d) [slides 27–28].
  - Camargo: ETP = 0,01·Qo·Tmed·NDP, com Qo em mm/d tabelado por mês e latitude Sul. Exemplo de Piracicaba, janeiro (Qo 16,9 mm/d, Tmed 24,4 °C, NDP 31): 127,8 mm/mês (4,12 mm/d) [slides 29–30].
  - Hargreaves e Samani: ETP = 0,0023·Qo·(Tmax − Tmin)^0,5·(Tmed + 17,8)·NDP. Desenvolvido para clima seco, super-estima em clima úmido. Exemplo de janeiro: o slide escreve (30 − 18,8) na conta, mas o cabeçalho traz Tmax = 32 °C. Com 30, o resultado é 170,2 mm/mês (5,5 mm/d), que é o valor do slide. Com 32, daria cerca de 184,7 mm/mês. Julho (Tmax 26 °C, Tmin 13 °C, Tmed 19,5 °C, Qo 9,6 mm/d): 92,0 mm/mês (3,0 mm/d) [slides 30–31].
  - Tanque Classe A: ETP = ECA·Kp. Kp vem de tabelas (casos A e B, por bordadura, UR e vento), de Kp = 0,482 + 0,024·ln(B) − 0,000376·U + 0,0045·UR (B em m, U em km/d, UR em %), ou de valor fixo de 0,7 a 0,8. Exemplo de Piracicaba, 25/02/2001: ECA = 5,6 mm/d, UR = 68%, U = 2,0 m/s (172,8 km/d), bordadura 10 m; Kp tabelado 0,75; ETP = 4,2 mm/d [slides 32–34].
  - Priestley-Taylor (método físico): ETP = 1,26·W·(Rn − G)/λ, com G = 0,03·Rn, W = 0,407 + 0,0145·T para 0 °C < T < 16 °C e W = 0,483 + 0,01·T para T > 16 °C, e λ = 2,45 MJ/kg. O símbolo do denominador não foi extraído, mas o slide dá o valor de λ [slide 35].

### Balanço hídrico

- Equação geral do volume de controle de solo: ΔARM = P + O + Ri + DLi + AC − ET − Ro − DLo − DP. Em áreas homogêneas, os fluxos horizontais se compensam, e orvalho e ascensão capilar são desprezíveis. Isso resume a equação a ΔARM = P − ET − DP [c05614f0, slides 4–6].
- O balanço hídrico climatológico (Thornthwaite e Mather, 1955) calcula ARM, ALT, ETR, DEF e EXC a partir de P, ETP e CAD. Ele tem duas versões: normal (dados médios de um ano cíclico, para planejamento agrícola e zoneamento) e seqüencial (dados de períodos específicos, para tomada de decisão) [c05614f0, slides 6–7].
- CAD = [(CC% − PMP%)/100]·dg·Zr, com Zr em mm. Também CAD = CADmédia·Zr, com CADmédia de 2,0 mm/cm para solos argilosos, 1,4 para textura média e 0,6 para arenosos (Doorenbos e Kassam, 1994). Critério prático: 1,3 mm/cm. Profundidade efetiva das raízes Zr, por cultura: espécies florestais 150–250 cm; cana, citros e cafeeiro 70–100; amendoim 50–60; milho e soja 40–50; trigo 30–40; arroz, batata e feijão 20–30; hortaliças 10–20 [c05614f0, slides 9–10]. Exemplos: CC 32%, PMP 20%, dg 1,3 e Zr 50 cm dão CAD = 78 mm; CC 25%, PMP 17%, dg 1,2 e Zr 50 cm dão 48 mm [slide 11]. Para fins climatológicos, usa-se CAD de 75 a 125 mm [slide 10].
- Retirada de água do solo, com P − ETP < 0: ARM = CAD·e^(−|NAc/CAD|). Reposição, com P − ETP ≥ 0: soma-se P − ETP ao ARM anterior e depois NAc = CAD·Ln(ARM/CAD) [c05614f0, slides 12, 18].
- ALT = ARM − ARM anterior. ETR = ETP se P − ETP ≥ 0, e ETR = P + |ALT| se P − ETP < 0. DEF = ETP − ETR. EXC = 0 se ARM < CAD, e EXC = (P − ETP) − ALT se ARM = CAD [slides 13, 18].
- Simulações com CAD = 100 mm e períodos de 5 dias. ARM nunca ultrapassa a CAD [slides 13–16].
- Inicialização do BHC normal, critérios A, B e C [slide 17]. A: P − ETP anual ≥ 0, ou soma positiva ≥ CAD, e ARM = CAD no último mês úmido. C: P − ETP anual < 0 e soma positiva < CAD, e NAc é calculado nesse mês.
- Aferição do BHC: ΣP = ΣETP + Σ(P − ETP); ΣP = ΣETR + ΣEXC; ΣETP = ΣETR + ΣDEF; ΣALT = 0 [slide 20].
- Exemplos de BHC normal, período 1961–1990, CAD 100 mm, em slides 19 a 26:

| Local | P (mm) | ETP (mm) | ETR (mm) | DEF (mm) | EXC (mm) | Inicialização |
|---|---|---|---|---|---|---|
| Posse, GO (lat. 14°06'S) | 1.537 | 1.113 | 898 | 215 | 639 | critério A |
| Garanhuns, PE (lat. 8°33'S) | 871 | 937 | 748 | 189 | 123 | critério B |
| Petrolina, PE (lat. 14°06'S) | 609 | 1.603 | 609 | 994 | 0 | critério C |
| Passo Fundo, RS (lat. 28°15'S) | 1.786 | 806 | 806 | 0 | 980 | sem NAc; ARM = CAD em qualquer mês |

  O slide dá a mesma latitude (14°06'S) para Posse e para Petrolina. Convém conferir no original [slides 19–26].
- Balanço hídrico seqüencial: mesmo método, mas a inicialização só ocorre quando uma sequência de P − ETP > 0 garante ARM = CAD. Pode-se usar escala mensal, decendial (10 dias) ou qüinqüidial (5 dias); quanto menor a escala, mais detalhado o balanço. O slide cita o BHC seqüencial de Piracicaba para 1985 a 1987 (mensal) e prepara o de 2004 (mensal e decendial), mas essa parte não foi lida [c05614f0, slides 29–30].
- Planilha BH jacarezinho 1 (Thornthwaite e Mather, planilha BHaula v.3, DCE-ESALQ/USP). Jacarezinho-PR, latitude −23,09, CAD 125 mm, ano 2005, NDA inicial 1. ETP por Thornthwaite (1948), mm por mês: Jan 115,8; Fev 118,9; Mar 110,8; Abr 76,9; Mai 55,3; Jun 41,6; Jul 42,7; Ago 54,4; Set 0,6; Out 93,0; Nov 104,1; Dez 118,4. Totais: P 1.343,9 mm; ETP 932,5 mm; ETR 932,2 mm; DEF 0,24 mm; EXC 411,7 mm. A temperatura de setembro na planilha é 1,9 °C, com ETP de 0,6 mm, muito abaixo dos meses vizinhos (17,5 °C em agosto e 21,5 °C em outubro). É provável erro de digitação [8d47a6ed, planilha Plan1].
- Planilha BH jacarezinho 2: dados do gráfico dessa mesma simulação, com EXC, DEF, ARM (CAD 125), retirada (RET) e reposição (REP) mensais. Abril e agosto têm DEF negativo (−0,09 e −0,15 mm), com retiradas de −4,67 e −6,05 mm, repostas em maio e setembro (4,67 e 6,05 mm) [c2b1e67f, planilha Plan1].

## Questões de prova e exercícios

- Teste rápido #4 (aula 4): importância da composição do ar, em termos físicos e biológicos; forças que atuam no movimento das massas de ar e ventos predominantes na macroescala; consequências do El Niño e da La Niña para o Brasil; massas de ar que atuam no Brasil e sua relação com a estacionalidade das chuvas; principais gases de efeito estufa e suas fontes; diferença entre frentes fria e quente [2b8de9db, slide 41].
- Teste rápido #6 (aula 6): onde instalar termômetros de ar e de solo em um posto agrometeorológico; altitudes com temperatura média anual de 18 a 22 °C para cafeeiro arábica entre as latitudes de 20 e 24°S em São Paulo; efeito da cobertura do solo sobre sua temperatura e implicação para a agricultura; viabilidade do pessegueiro no oeste paulista (21°05'S, 680 m), que exige temperatura média mensal abaixo de 17 °C por 3 meses seguidos, com cálculos [8cd9392f, slide 26].
- Exemplos resolvidos que servem de modelo: Qg para latitude −20° com equinócio (aula 5, slide 26); Thornthwaite, Thornthwaite-Camargo, Camargo, Hargreaves e Samani e tanque Classe A (aula 8, slides 26–34); CAD por critério prático e por características do solo (aula 9, slide 11); BHC de Posse, Garanhuns, Petrolina e Passo Fundo (aula 9, slides 19–26).

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 2b8de9db | aula4.ppt | atmosfera, radiação, circulação, massas de ar, frentes, ENOS; teste rápido #4 | integral |
| a243768a | aula5.ppt | radiação solar e balanço de energia | parcial (até a linha 340 de 380; termina no slide 36, na estimativa de Rn) |
| 8cd9392f | aula6.ppt | temperatura do solo e do ar; teste rápido #6 | integral |
| 2e6e3715 | aula7.ppt | umidade do ar, duração do molhamento, chuva | parcial (até a linha 338 de 489; termina no slide 37, pluviômetros; vento não lido) |
| 30cd8d4e | aula8.ppt | evapotranspiração e métodos de estimativa | parcial (até a linha 474 de 542; termina no slide 35, Priestley-Taylor) |
| c05614f0 | aula9.ppt | balanço hídrico climatológico normal e seqüencial | parcial (até a linha 744 de 1.215; termina no slide 30, início do seqüencial) |
| 8d47a6ed | BH jacarezinho 1.xls | planilha de balanço hídrico, Jacarezinho-PR | integral |
| c2b1e67f | BH jacarezinho 2.xls | dados do gráfico do balanço hídrico de Jacarezinho | integral |

Nenhum documento deste resumo foi classificado como sem conteúdo aproveitável. Não há versões repetidas.

## Termos de busca

balanço hídrico climatológico; Thornthwaite e Mather; capacidade de água disponível CAD; armazenamento de água no solo; evapotranspiração potencial ETP; evapotranspiração real ETR; coeficiente de cultura Kc; Kc médio e final; tanque Classe A; coeficiente do tanque Kp; tanque de evaporação E20; lisímetro de pesagem; Priestley-Taylor; Hargreaves e Samani; Thornthwaite-Camargo; temperatura efetiva Tef; irradiância solar global Qg; radiação extraterrestre Qo; albedo; saldo de radiação; equação de Brunt; temperatura do solo; geotermômetro; temperatura média mensal regressão altitude latitude; umidade relativa; psicrômetro Assmann; ponto de orvalho; Tetens; déficit de saturação; molhamento foliar DPM; El Niño La Niña; frentes frias e quentes; massas de ar; zona de convergência intertropical; brisa de vale e de montanha; geada de canela; chuva orográfica; convectiva e frontal; pluviômetro Ville de Paris; heliógrafo Campbell-Stokes; insolação; ciclo hidrológico; Piracicaba; Jacarezinho; Passo Fundo; Posse GO; Garanhuns; Petrolina

{% endraw %}

[← disciplinas](./) · [painel](../)
