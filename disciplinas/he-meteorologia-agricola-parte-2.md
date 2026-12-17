---
layout: default
title: "Meteorologia Agrícola: resumo do acervo (parte 2 de 8)"
description: "Pasta de origem: ESALQ/Meteorologia Agrícola · 13 documentos neste resumo · período do material: 2012 (aulas), 2013–2014 (planilhas e lista do 1º semestre…"
---

# Meteorologia Agrícola: resumo do acervo (parte 2 de 8)

{% raw %}

Pasta de origem: `ESALQ/Meteorologia Agrícola` · 13 documentos neste resumo · período do material: 2012 (aulas), 2013–2014 (planilhas e lista do 1º semestre de 2014); o material cita dados de 1961–1990 (normais de balanço hídrico) e 1964–1973 (horas de frio), e um artigo publicado em 1979

## Visão geral

Material da disciplina de Meteorologia Agrícola da ESALQ/USP (capas com a sigla LEB/LCE 306; rodapés dos slides com LEB 360). As aulas de 2012 são de Paulo Cesar Sentelhas e Luiz Roberto Angelocci. As listas são de Fábio R. Marin e Felipe G. Pilau (2014). Há ainda um artigo de 1979 do Instituto Agronômico (Mário J. Pedro Júnior e colaboradores) sobre horas de frio no Estado de São Paulo.

Esta parte cobre, nesta ordem: radiação solar e balanço de energia (aula 5), temperatura do ar e do solo (aula 6), umidade do ar, chuva e vento (aula 7), evapotranspiração (aula 8) e balanço hídrico climatológico (aula 9). As aulas 5, 7, 8 e 9 foram lidas só até a metade, conforme o lote. A parte de chuva e o início dos métodos de pluviometria ficaram de fora. O conteúdo mais bem coberto é radiação, temperatura do solo e métodos de evapotranspiração potencial. A medida de chuva e o manejo de irrigação aparecem só de passagem.

## Conteúdo por tema

### Radiação solar extraterrestre

- Constante solar: Jo = 1.367 W/m², irradiância numa superfície perpendicular aos raios, sem atmosfera, à distância Terra-Sol média [e344d80c, p. 6].
- Correção pela distância: Jo' = Jo (d/D)², com (d/D)² = 1 + 0,033 cos(360 NDA/365). No afélio (04/07, NDA 185) (d/D)² = 0,967 e Jo' = 1.322 W/m². No periélio (03/01, NDA 4) (d/D)² = 1,033 e Jo' = 1.412 W/m². A variação de cerca de 3,3% não causa as estações do ano [e344d80c, p. 7].
- Irradiância no ângulo zenital: Iz = Jo (d/D)² cos Zh, com cos Zh = sen φ sen δ + cos φ cos δ cos h, δ = 23,45 sen[(360/365)(NDA − 80)] e h = (hora local − 12) × 15 [e344d80c, p. 12, 14].
- Irradiância diária extraterrestre Qo = 37,6 (d/D)² [π/180 · hn · sen φ sen δ + cos φ cos δ sen hn] em MJ/m²d, com hn = arccos(−tan φ tan δ) [e344d80c, p. 15].
- Fotoperíodo: N = 2 hn/15 = 0,1333 hn; nascer do sol = 12 − N/2, pôr do sol = 12 + N/2 [e344d80c, p. 19].
- Qo médio anual: cerca de 36 MJ/m²d no Equador, 26 em 40° e 15 em 80° de latitude norte. Quanto maior a latitude, maior a amplitude anual de Qo [e344d80c, p. 17].
- Unidades: 1 cal/cm²min = 696,67 W/m²; 1 MJ/m²dia = 23,923 cal/cm²dia [e344d80c, p. 8].

### Leis da radiação

- Lei do inverso do quadrado da distância: a irradiância varia com 1/D² [e344d80c, p. 4].
- Lei de Wien: T × λmáx = 2,898 × 10⁶ nm·K. O Sol (6.000 K) emite ondas curtas, com máximo perto de 500 nm. A Terra (cerca de 300 K) emite ondas longas, com máximo perto de 10 µm [e344d80c, p. 9, 11].
- Lei de Stefan-Boltzmann: E = ε σ T⁴, com σ = 5,67 × 10⁻⁸ W/m²K⁴ (= 4,903 × 10⁻⁹ MJ/m²dK⁴) e ε de 0,95 a 1,00 [e344d80c, p. 10].
- Lei do cosseno de Lambert: Iz = In cos Zh, sendo In = Jo [e344d80c, p. 12].

### Irradiância global na superfície

- Transmitância global Tg = Qg/Qo. Tg é menor ao nascer e ao pôr do sol e maior ao meio-dia. Mais nebulosidade reduz a insolação e reduz Tg. Tg médio = 0,50, logo Qg = 0,50 Qo [e344d80c, p. 22].
- Método de Angström-Prescott: Qg/Qo = a + b·n/N. Para Piracicaba, a = 0,25 e b = 0,50 na primavera-verão; a = 0,28 e b = 0,51 no outono-inverno. Os valores de a e b mudam com a umidade, a latitude e a altitude; locais mais úmidos têm a e b menores [e344d80c, p. 24].
- Na falta de a e b locais: a = 0,29 cos φ e b = 0,52 [e344d80c, p. 26].

### Medida da radiação

- Actinógrafo: placas bimetálicas negras e brancas; registro em actinograma [e344d80c, p. 27].
- Piranômetro de termopilha (junções quentes e frias); tubo solarímetro; piranômetro de fotodiodo de silício [e344d80c, p. 28–29].
- Sensor quântico: fotodiodo com filtro na faixa visível, para a radiação fotossinteticamente ativa (PAR), em mol de fótons por unidade de área e tempo [e344d80c, p. 30].
- Radiação direta: pireliômetro. Radiação difusa: piranômetro com arco que sombreia o sol. Infravermelho: piranômetro com cúpula que reflete ondas curtas [e344d80c, p. 30–31].
- Insolação (n): heliógrafo Campbell-Stokes, com esfera de cristal que queima uma fita de papelão. Há fitas diferentes para verão, outono-primavera e inverno [e344d80c, p. 32].

### Balanço de radiação e albedo

- Saldo de radiação: Rn = BOC + BOL = Qg (1 − r) + (Qatm − Qsup), em que r é o albedo [e344d80c, p. 33–34].
- Albedo: água cerca de 5%; florestas 10–15%; culturas cerca de 20%; neve e areia de 40% a 90% [e344d80c, p. 34].
- Rn é medido com saldo-radiômetros [e344d80c, p. 35].

### Temperatura do solo

- Fatores: condutividade térmica, calor específico e emissividade do solo (dependem do tipo); fatores externos são radiação global, temperatura do ar, nebulosidade, chuva e vento; fatores intrínsecos são o tipo de solo, o relevo e a cobertura [cb4483d8, p. 4].
- Solos arenosos têm maior amplitude diária na superfície e menor em profundidade; solos argilosos conduzem mais calor e têm amplitude menor [cb4483d8, p. 5].
- Relevo: no hemisfério sul, meia-encosta voltada ao norte recebe mais energia; baixadas acumulam ar frio no inverno [cb4483d8, p. 6].
- Cobertura do solo: solo desnudo tem grandes variações térmicas na camada superficial. Mulch e cobertura vegetal reduzem a amplitude. Em inverno com geada, a cobertura agrava a geada, pois impede o solo de armazenar calor durante o dia [cb4483d8, p. 7–8].
- Máximo diário na superfície entre 12 e 14 h; em profundidade, máximos e mínimos ocorrem mais tarde. Na escala anual, o máximo é no verão e o mínimo no inverno [cb4483d8, p. 9].
- Medida: geotermômetros nas profundidades de 2, 5, 10, 20, 40 e 100 cm, em gramado ou solo desnudo [cb4483d8, p. 11].
- Temperatura média do solo (convencional): (Ts7h + Ts14h + Ts21h)/3 [cb4483d8, p. 12].
- Estimativa pela temperatura do ar, para Latossolo Roxo desnudo, Ts = a + b·Tar [cb4483d8, p. 13]:

| Profundidade | Equação |
|---|---|
| 2 cm | Ts = −4,56 + 1,38·Tar |
| 5 cm | Ts = −3,61 + 1,33·Tar |
| 10 cm | Ts = −2,59 + 1,28·Tar |
| 20 cm | Ts = −1,70 + 1,22·Tar |
| 40 cm | Ts = 0,62 + 1,12·Tar |
| 100 cm | Ts = 7,27 + 0,81·Tar |

Os coeficientes valem só para esse solo, e o slide não indica para que outros solos servem.

### Temperatura do ar

- O transporte de calor sensível na atmosfera se dá por condução molecular (lenta, restrita à camada limite) e por difusão turbulenta (rápida, por convecção) [cb4483d8, p. 14–15].
- Fatores: macroclimáticos (latitude, altitude, correntes oceânicas, continentalidade, massas de ar e frentes); topoclimáticos (relevo e exposição); microclimáticos (cobertura do terreno) [cb4483d8, p. 16].
- O máximo diário do ar ocorre 2 a 3 h depois do pico de radiação. O mínimo ocorre de madrugada, pouco antes do nascer do sol. Frentes frias e dias nublados reduzem a amplitude [cb4483d8, p. 17–18].
- Inversão térmica: em noite de inverno com céu limpo, a temperatura sobe com a altura e favorece geadas. Com nebulosidade, a inversão não se forma [cb4483d8, p. 21].
- Medida padrão: sensores em abrigo meteorológico, a 1,5–2,0 m, em área plana e gramada. Os sensores são termômetros de líquido, termógrafos (arco metálico), pares termoelétricos e termistores [cb4483d8, p. 22–25].
- Média diária convencional INMET: (Ta9h + Tmáx + Tmín + 2·Ta21h)/5. Convencional IAC: (Ta7h + Ta14h + 2·Ta21h)/4. Valores extremos: (Tmáx + Tmín)/2. Estação automática: média das observações horárias ou de intervalos de tempo menores [cb4483d8, p. 26].
- Estimativa da temperatura média mensal para São Paulo: Tmed = a + b·ALT + c·LAT + d·LONG, com ALT em metros e LAT e LONG em minutos de grau [cb4483d8, p. 27–28].

| Coeficiente (SP) | Jan | Jul | Ano |
|---|---|---|---|
| a | 35,02 (ver nota) | 39,31 | 39,26 |
| b | −0,0063 | −0,0053 | −0,0058 |
| c | −0,0045 | −0,0148 | −0,0113 |

Nota: os exemplos do próprio slide usam a = 32,02 para janeiro, e a tabela dá 35,02. Os resultados de Campos do Jordão (18,3 °C) e Votuporanga (24,1 °C) batem com 32,02. O slide diz que esses coeficientes não valem no litoral paulista nem no Vale do Ribeira [cb4483d8, p. 28].

### Umidade do ar

- Pressão de vapor de saturação (Tetens): es = 0,611·10^[7,5·Tar/(237,3 + Tar)] kPa. Em mmHg usa-se 4,58 e em mb, 6,11 [d7341e81, p. 8].
- Exemplos: Tar = 16 °C dá es = 1,82 kPa; Tar = 28 °C dá es = 3,78 kPa [d7341e81, p. 8].
- Umidade relativa: UR = (ea/es) × 100, com ea = UR × es/100 [d7341e81, p. 7, 10].
- Psicrômetro: ea = es(Tu) − γ (Ts − Tu), com γ = 0,067 kPa/°C para psicrômetro ventilado e 0,081 kPa/°C para não ventilado [d7341e81, p. 10].
- Déficit de saturação e = es − ea. Temperatura do ponto de orvalho To = (237,3·log(ea/0,611))/(7,5 − log(ea/0,611)). Razão de mistura w = 0,622 ea/(Patm − ea). Umidade absoluta UA = 2168 ea/(273 + Ts) g/m³; umidade de saturação US = 2168 es/(273 + Ts) g/m³ [d7341e81, p. 11].
- Exemplo do slide (Ts = 28 °C, Tu = 17 °C, Patm = 94 kPa, psicrômetro não ventilado): ea = 1,05 kPa; UR = 27,8%; e = 2,73 kPa; To = 7,7 °C; UA = 7,56 g/m³; US = 27,23 g/m³; w = 0,007 g/g [d7341e81, p. 12].
- UR média convencional: (UR9h + URmáx + URmín + 2·UR21h)/5 [d7341e81, p. 18].
- Na escala diária, ea quase não varia e es sobe com a temperatura. A UR cai até o horário de Tmáx e sobe até atingir o ponto de orvalho [d7341e81, p. 19].
- Na escala anual, a UR média mensal segue a chuva. Manaus tem UR sempre acima de Piracicaba e Brasília [d7341e81, p. 20]. No Estado de SP, a UR anual é maior no litoral e menor no norte e noroeste [d7341e81, p. 21].
- Higrógrafo de cabelo humano (exige calibração frequente) e sensor capacitivo de polímero (calibração e limpeza periódicas) [d7341e81, p. 16–17].

### Chuva, orvalho e molhamento foliar

- Molhamento foliar (DPM) é o tempo em que a superfície vegetal fica molhada, sobretudo por orvalho. É central para doenças fúngicas e bacterianas [d7341e81, p. 22].
- Estimativa mais comum: DPM = número de horas com UR > 90%. Funciona bem em clima úmido como o de SP. Em clima semiárido é preciso reduzir o limiar [d7341e81, p. 25].
- Sensores de molhamento: folha artificial plana ou cilíndrica, sensor para gramado e sensor para caule e folhas (resistência entre eletrodos cai com a água) [d7341e81, p. 23–24].
- Formação de chuva: é preciso núcleos de condensação (o principal é o NaCl; na Amazônia, o 2-metiltreitol, derivado do isopreno) e saturação do ar, sobretudo por resfriamento adiabático [d7341e81, p. 29–30].
- Gradiente adiabático: ar seco −0,98 °C/100 m; ar saturado −0,4 °C/100 m; ar úmido −0,6 °C/100 m. Atmosfera instável favorece nuvens convectivas; atmosfera estável inibe a ascensão [d7341e81, p. 30–31].
- Chuva frontal: generalizada, fraca a moderada, sem horário predominante, de horas a dias. Chuva convectiva: localizada, moderada a forte, mais comum à tarde e no início da noite, de minutos a horas. Chuva orográfica: chuva a barlavento e sombra de chuva a sotavento [d7341e81, p. 33–35].
- Exemplo orográfico na Serra do Mar: Santos 2.153 mm/ano; Cubatão 2.530; serra a 350 m 3.151; a 500 m 3.387; a 850 m 3.874 mm/ano [d7341e81, p. 35]. A medida pontual da chuva com pluviômetro começa na última página lida (p. 36) e não foi resumida.

### Evapotranspiração

- Calor latente de vaporização: E = 2,45 MJ/kg a 20 °C [b9c6ccb7, p. 6].
- Potenciais hídricos (atm): solo −0,1 a −2; raiz −1 a −10; folha −5 a −40; ar −100 a −1.000 [b9c6ccb7, p. 7].
- Evapotranspiração (ET) é a soma da evaporação do solo e da vegetação úmida com a transpiração das plantas [b9c6ccb7, p. 8].
- Fatores: meteorológicos (Rn, Tar, UR ou e, U). Do sistema evaporante: no solo desnudo, a evaporação passa por dois estágios, o primeiro dependendo só do clima e o segundo também do solo. Na cultura: altura, área foliar, tipo, albedo, profundidade das raízes, espaçamento, plantio direto, capacidade de água disponível (CAD) e quebra-ventos [b9c6ccb7, p. 9–11].
- ETP ou ETo: ET de gramado com 8 a 15 cm, em crescimento ativo, IAF ≥ 3, sem restrição hídrica e com bordadura ampla [b9c6ccb7, p. 12].
- ETR = ETP × Ks, com Ks em função da umidade do solo entre a capacidade de campo (cc) e o ponto de murcha permanente (pmp) [b9c6ccb7, p. 13].
- ETO de oásis = ETP × Ko. Ko vale para UR = 30%, vento a 2 m de 2 m/s, vegetação úmida de 2 m e IAF = 3 [b9c6ccb7, p. 14–15].
- ETc = Kc × ETP. Para culturas anuais: Kc inicial de 0,3 a 0,5; Kc intermediário de 0,8 a 1,2; Kc final de 0,4 a 0,7 [b9c6ccb7, p. 16–17].
- ETr = ETP × Kc × Ks, com ETr ≤ ETc [b9c6ccb7, p. 19].
- Sorgo mantém ETr/ETc = 1 até cerca de 65% da água disponível em baixa demanda (ECA < 5 mm/d) e até cerca de 85% em alta demanda (ECA > 7 mm/d). A batata é mais sensível [b9c6ccb7, p. 21].
- Medida da evaporação: tanque de 20 m² (E20), tanque Classe A (área 1,15 m²) e tanque GGI-3000 (3.000 cm²) [b9c6ccb7, p. 22–23].
- Relações entre tanques para Piracicaba (Oliveira, 1971): E20 = 0,76 ECA = 0,95 EGGI. Para Jaboticabal (Volpe e Oliveira, 2003): E20 = 0,75 ECA = 0,85 EGGI. O slide considera a relação de Jaboticabal mais confiável, por ter série mais longa. Exemplo: E20 = 5 mm/d corresponde a ECA = 6,7 mm/d e EGGI = 5,9 mm/d [b9c6ccb7, p. 24].
- Medida da ET: lisímetros de drenagem, de pesagem (com células de carga) e de lençol freático constante [b9c6ccb7, p. 25–27].
- Métodos para estimar a ETP: Thornthwaite, Thornthwaite-Camargo, Camargo, Hargreaves e Samani, tanque Classe A, Priestley-Taylor e Penman-Monteith, este último padrão internacional pela FAO (Irrigation and Drainage 56) [b9c6ccb7, p. 28].
- Thornthwaite: só usa a temperatura média. Foi feito para clima úmido e subestima a ETP em clima seco. Serve para escala mensal [b9c6ccb7, p. 29].
- Thornthwaite-Camargo: usa a temperatura efetiva Tef = 0,36 (3 Tmax − Tmin). Não subestima a ETP em clima seco, mas exige Tmax e Tmin [b9c6ccb7, p. 31].
- Camargo: ETP = 0,01 × Qo × Tmed × NDP, com Qo em mm/d (tabela por latitude sul). Não precisa da temperatura média anual [b9c6ccb7, p. 33].
- Hargreaves e Samani: ETP = 0,0023 × Qo × (Tmax − Tmin)^0,5 × (Tmed + 17,8) × NDP. Feito para clima seco; superestima em clima úmido [b9c6ccb7, p. 34].

### Balanço hídrico

- Equação geral do balanço de água no solo: ΔARM = P − ET − DP. Ri, Ro, DLi, DLo, orvalho e ascensão capilar são desprezados em áreas homogêneas [08edab52, p. 4–6].
- CAD = [(CC% − PMP%)/100] × dg × Zr, com Zr em mm [08edab52, p. 9].
- CAD média por tipo de solo: argiloso 2,0 mm/cm; textura média 1,4 mm/cm; arenoso 0,6 mm/cm (Doorenbos e Kassam, 1994). Critério prático: 1,3 mm/cm [08edab52, p. 9–10].
- Profundidade efetiva do sistema radicular Zr, por cultura: hortaliças 10–20 cm; arroz, batata, feijão 20–30; trigo 30–40; milho e soja 40–50; amendoim 50–60; cana, citros e cafeeiro 70–100; espécies florestais 150–250 [08edab52, p. 10].
- Para zoneamento climatológico, é comum usar CAD de 75 a 125 mm [08edab52, p. 10].
- Retirada de água: ARM = CAD × e^(−|NAc/CAD|). Reposição: NAc = CAD × ln(ARM/CAD). Reposição é direta, somando P − ETP positivo ao armazenamento [08edab52, p. 12].
- Cálculo: ALT = ARMi − ARMi−1. Se P − ETP ≥ 0, ETR = ETP; se P − ETP < 0, ETR = P + |ALT|. DEF = ETP − ETR. EXC = 0 se ARM < CAD; EXC = (P − ETP) − ALT se ARM = CAD [08edab52, p. 13, 18].
- Para iniciar o BHC normal, há três critérios (A, B e C) para o ARM no último mês da estação úmida [08edab52, p. 17].
- Aferição: ΣP = ΣETP + Σ(P − ETP); ΣP = ΣETR + ΣEXC; ΣETP = ΣETR + ΣDEF; ΣALT = 0 [08edab52, p. 20].
- Aplicações do BHC normal: caracterizar a disponibilidade hídrica regional, comparar climas e fazer zoneamento agroclimático. O BHC sequencial, com dados de um ano específico, serve para tomada de decisão [08edab52, p. 28–29].

Exemplos de BHC normal (CAD = 100 mm, 1961–1990) do slide:

| Local | ETP | P | ETR | DEF | EXC | Início |
|---|---|---|---|---|---|---|
| Posse (GO), lat. 14°06' S | 1.113 | 1.537 | 898 | 215 | 639 | critério A |
| Petrolina (PE), lat. indicada 14°06' S | 1.603 | 609 | 609 | 994 | 0 | critério C |
| Garanhuns (PE), lat. 8°33' S | 937 | 871 | 748 | 189 | 123 | critério B |
| Passo Fundo (RS), lat. 28°15' S | 806 | 1.786 | 806 | 0 | 980 | sem negativo acumulado |

Nota: a latitude de Petrolina no slide é a mesma de Posse (14°06' S), o que parece erro de transcrição, porque Petrolina fica em latitude bem mais ao norte. Valores em mm/ano.

### Horas de frio (artigo de 1979, Instituto Agronômico)

- Horas de frio são as horas com temperatura abaixo de 7 °C (limite superior de ação favorável ao desenvolvimento de plantas caducifólias) e abaixo de 13 °C (para variedades menos exigentes) [8cae0c25, p. 2–3].
- Dados de 12 postos do IAC, altitudes de 25 a 1.000 m, período 1964–1973 [8cae0c25, p. 1, 3].
- Equações em função da temperatura média de julho (Tmj): HF-7 = 401,9038 − 21,5142·Tmj (r = −0,88); HF-13 = 4.482,8811 − 231,2112·Tmj (r = −0,93). O texto extraído traz "KF-13" no lugar de HF-13 [8cae0c25, p. 4].
- Isolinhas de HF-7 no Estado: menos de 20 h/ano no Planalto Ocidental e no norte e oeste de baixa altitude; mais de 200 h/ano acima de 1.500 m, na serra da Mantiqueira e na serra do Mar [8cae0c25, p. 1].
- Exigência de frio: cerca de 850 HF-7 para pêssego, nectarina, ameixa, amêndoa e abricó; 900 a 1.000 para maçã, pera, cereja e noz europeia. Variedades do IAC para SP têm cerca de 100 horas [8cae0c25, p. 7–8].
- Faixas em SP: 60 a 120 HF-7 (região montanhosa perto da capital, acima de 600 m, entre 22,5° e 24,5° S), com 800 a 1.000 HF-13; 40 a 80 HF-7 (Campinas, Tietê, Botucatu e Bauru); menos de 40 HF-7 (Assis, Paraguaçu Paulista e Presidente Prudente), com técnicas especiais [8cae0c25, p. 8].
- O artigo compara com a carta de Minas Gerais (cerca de 800 h para a Mantiqueira). A diferença é atribuída aos métodos de estimativa e às equações não regionais [8cae0c25, p. 7].

## Números, tabelas e recomendações

- Constante solar 1.367 W/m². Qo médio anual: 36 MJ/m²d (Equador), 26 (40°), 15 (80°) [e344d80c, p. 6, 17].
- Tg médio 0,50. Angström para Piracicaba: a = 0,25, b = 0,50 (verão); a = 0,28, b = 0,51 (inverno) [e344d80c, p. 22, 24].
- Albedo: água 5%; florestas 10–15%; culturas cerca de 20% [e344d80c, p. 34].
- Kc de culturas anuais: inicial 0,3–0,5; intermediário 0,8–1,2; final 0,4–0,7 [b9c6ccb7, p. 17].
- Tanques: E20 = 0,76 ECA = 0,95 EGGI (Piracicaba); E20 = 0,75 ECA = 0,85 EGGI (Jaboticabal) [b9c6ccb7, p. 24].
- ETP de Piracicaba em janeiro: Thornthwaite 128,4 mm/mês (4,14 mm/d); Camargo 127,8 mm/mês (4,12 mm/d); Hargreaves e Samani 170,2 mm/mês (5,5 mm/d). Em julho: Thornthwaite-Camargo 92,1 mm/mês (3,0 mm/d), contra 60,2 mm/mês (1,9 mm/d) se usada a média; Hargreaves e Samani 92,0 mm/mês (3,0 mm/d) [b9c6ccb7, p. 30, 32–35].
- Exemplo de Thornthwaite para Piracicaba, janeiro: I = 106,15 e a = 2,33 [b9c6ccb7, p. 30].
- Qo em mm/d para latitudes sul (Camargo): lat. 0°: 14,5 (jan) a 13,4 (jun); lat. 20°: 16,7 (jan) a 9,6 (jun); lat. 30°: 17,2 (jan) a 7,4 (jun) [b9c6ccb7, p. 33].
- CAD: 2,0 mm/cm (argiloso), 1,4 (textura média), 0,6 (arenoso), critério prático 1,3 mm/cm [08edab52, p. 9–10].
- Molhamento: DPM = horas com UR > 90% [d7341e81, p. 25].
- Horas de frio (SP): 850 HF-7 para pêssego e ameixa; 900 a 1.000 HF-7 para maçã, pera e cereja [8cae0c25, p. 7].
- Gradiente adiabático: −0,98 (seco), −0,6 (úmido) e −0,4 °C/100 m (saturado) [d7341e81, p. 30].
- Piracicaba (Lista 1): Qo em 21/03 34,86; 22/06 22,43; 23/09 35,05; 22/12 42,80 MJ/m²d [5f94f875, p. 3].
- Qg em Piracicaba (Angström / Hargreaves e Samani / Bristow e Campbell), MJ/m²d: 21/03: 16,56 / 20,34 / 21,33; 22/06: 11,32 / 13,09 / 13,72; 23/09: 16,59 / 20,45 / 21,44; 22/12: 19,32 / 24,97 / 26,18 [5f94f875, p. 3].

## Fórmulas e métodos

- Lei do inverso do quadrado: irradiância ∝ 1/D².
- Irradiância extraterrestre no ângulo zenital: Iz = Jo (d/D)² cos Zh, com cos Zh = sen φ sen δ + cos φ cos δ cos h. Declinação δ = 23,45 sen[(360/365)(NDA − 80)] (graus). Ângulo horário h = (hora − 12) × 15 (graus) [e344d80c, p. 12].
- Qo diária: Qo = 37,6 (d/D)² [π/180 · hn · sen φ sen δ + cos φ cos δ sen hn], com hn = arccos(−tan φ tan δ). Fotoperíodo N = 2 hn/15 [e344d80c, p. 15, 19].
- Angström-Prescott: Qg = Qo (a + b n/N). Estimativa de a e b: a = 0,29 cos φ, b = 0,52 [e344d80c, p. 24, 26].
- Exemplo (lat −20°, Qo = 35,54 MJ/m²d, N = 12 h, n = 8,5 h): Qg = 35,54 (0,273 + 0,52 × 8,5/12) = 22,80 MJ/m²d [e344d80c, p. 26].
- Saldo de radiação: Rn = Qg (1 − r) + (Qatm − Qsup) [e344d80c, p. 34].
- Temperatura do solo: Ts = a + b·Tar, com coeficientes por profundidade [cb4483d8, p. 13].
- Temperatura média do ar (convencional INMET): (Ta9h + Tmáx + Tmín + 2·Ta21h)/5 [cb4483d8, p. 26].
- Regressão para Tmed mensal em SP: Tmed = a + b·ALT + c·LAT + d·LONG [cb4483d8, p. 27].
- Tetens: es = 0,611·10^[7,5·T/(237,3 + T)] kPa [d7341e81, p. 8].
- Psicrômetro: ea = es(Tu) − γ(Ts − Tu) [d7341e81, p. 10].
- Ponto de orvalho: To = (237,3·log(ea/0,611))/(7,5 − log(ea/0,611)) [d7341e81, p. 11].
- Umidade absoluta: UA = 2168·ea/(273 + Ts) g/m³ [d7341e81, p. 11].
- Thornthwaite: ETp = 16 (10 Tm/I)^a para 0 ≤ Tm < 26,5 °C; ETp = −415,85 + 32,24 Tm − 0,43 Tm² para Tm ≥ 26,5 °C. I = 12 (0,2 Ta)^1,514, com Ta a temperatura média anual normal. a = 0,49239 + 1,7912 × 10⁻² I − 7,71 × 10⁻⁵ I² + 6,75 × 10⁻⁷ I³. ETP = ETp × COR, com COR = (N/12)(NDP/30) [b9c6ccb7, p. 29].
- Thornthwaite-Camargo: como Thornthwaite, com Tef = 0,36 (3 Tmax − Tmin) no lugar de Tm [b9c6ccb7, p. 31].
- Camargo: ETP = 0,01 × Qo × Tmed × NDP [b9c6ccb7, p. 33].
- Hargreaves e Samani: ETP = 0,0023 × Qo × (Tmax − Tmin)^0,5 × (Tmed + 17,8) × NDP [b9c6ccb7, p. 34].
- Evapotranspiração real e potencial: ETR = ETP × Ks; ETr = ETP × Kc × Ks; ETc = Kc × ETP; ETO = ETP × Ko [b9c6ccb7, p. 13–19].
- Balanço hídrico de Thornthwaite e Mather: ΔARM = P − ET − DP; ARM = CAD × e^(−|NAc/CAD|) na retirada; NAc = CAD × ln(ARM/CAD) na reposição [08edab52, p. 6, 12].
- Horas de frio: HF-7 = 401,9038 − 21,5142·Tmj; HF-13 = 4.482,8811 − 231,2112·Tmj [8cae0c25, p. 4].

## Questões de prova e exercícios

- Lista 1 de radiação (2014, com resultados): fotoperíodo, nascer e pôr do sol e Qo para Piracicaba nos quatro eventos do ano; Qg por três métodos; Qg para Porto Alegre e Manaus com n = 6 h; leis da radiação; comprimento de onda de máxima emissão da Terra e do Sol; área de painel solar para 500 W em Rio Branco e Juquiá; comparação com Londres; estratégia ecológica de biomassa; fotoperíodo da soja; produtividade potencial em Santa Maria e Balsas; por que as folhas são verdes [5f94f875, p. 1–2].
- Gabarito da Lista 1 (p. 3–5): Terra a 288 K tem λmáx de 10.059,78 nm e o Sol a 6.000 K, 482,83 nm. Rio Branco: Qo = 1.062,12 W/m² em 22/06; Qg = 265,53 W/m²; área de 16,18 m² para 550 W. Juquiá: área de 22,53 m² pelo gabarito. As folhas são verdes porque refletem mais a faixa de 500–650 nm [5f94f875, p. 3–5].
- Problemas do gabarito da Lista 1 (conferidos neste resumo): o enunciado de Rio Branco diz 500 W, mas o cálculo usa 550 W. Em Juquiá, o gabarito usa b = 0,55 e dá Qg = 190,76 W/m²; com b = 0,50, como no exemplo anterior, Qg seria 197,37 W/m² e a área cerca de 21,8 m². Em Londres, o gabarito rotula 22/06 como "solstício de inverno", mas nesse hemisfério é solstício de verão, pois Qo (41,73 MJ/m²d) é o máximo do ano [5f94f875, p. 1, 3–5].
- Lista de balanço de radiação e energia (Marin e Pilau): calcular Qg por Hargreaves e Samani (1982), Rn, partição de Rn em H, G e LE (com H + G dividido em 80% H e 20% G), evapotranspiração em mm/d e se o mês é seco ou úmido (chuva − LE). Pede gráficos [3c91172f, p. 1].
- Lista de temperatura do ar e do solo: temperatura média mensal pela equação dos valores extremos, amplitude térmica entre as localidades, temperatura do solo a 2 e 100 cm e gráficos [5e036166, p. 1].
- Lista de umidade do ar: es e Δe, UA e US, To e q, gráficos de variação mensal e comparação entre as três localidades [0bf9debb, p. 1].
- Teste rápido nº 6 (aula 6, p. 30): instalação de termômetros de ar e solo; altitude ideal para café arábica entre 20 e 24 °S (18–22 °C de média anual); efeito da cobertura do solo; viabilidade do pessegueiro em Lat. 21°05' S e 680 m (média abaixo de 17 °C por 3 meses). As respostas não constam [cb4483d8, p. 30].
- Exercício de potencial produtivo do milho (Piracicaba e Uruçuí/PI): seguir roteiro de cálculo de NDA, declinação, nascer do sol, (d/D)², PAR = 0,5 Qg, eficiência de uso da radiação de 3 g/MJ e conversão para t/ha. Só o enunciado foi lido [44803da7, p. 1].
- Planilha de dados de Passo Fundo (RS), Cuiabá (MT) e Manaus (AM), com Tmin, Tmax, UR, ea, P e ARM mensais: Cuiabá tem a menor precipitação em jul (10 mm) e ago (11 mm) e ARM abaixo de 4% de set a nov. Manaus tem P acima de 250 mm de jan a mar [aa34d0df, p. 1].
- Planilha de balanço hídrico com colunas para SR, G, Tmax, Tmin, UR, vento, Qo, ETo, Kc, ETc, P, ARM, ALT, ETR, DEF e EXC: quase todas as células estão em branco. Só há SR, G e temperaturas de ago/2013 a set/2013 [07b1af24, planilha Plan1].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| e344d80c | Aula5_2012.pdf | aula de radiação solar e balanço de energia | parcial (até a linha 762 de 1.067, p. 35) |
| cb4483d8 | Aula6_2012.pdf | aula de temperatura do ar e do solo | integral |
| d7341e81 | Aula7_2012.pdf | aula de umidade do ar, chuva e vento | parcial (até a linha 648 de 1.036, p. 36) |
| b9c6ccb7 | Aula8_2012.pdf | aula de evapotranspiração | parcial (até a linha 791 de 992, p. 35) |
| 08edab52 | Aula9_2012.pdf | aula de balanço hídrico | parcial (até a linha 719 de 1.029, p. 29) |
| 07b1af24 | balanço hidríco.xlsx | planilha de balanço hídrico, quase toda em branco | integral |
| 44803da7 | Exercicio1-QGRUE-Milho.pdf | exercício de potencial produtivo do milho (só enunciado) | integral |
| 3c91172f | Exercicio_Balanco_de_Radiacao_e_Energia.pdf | lista de balanço de radiação e energia (enunciado) | integral |
| aa34d0df | Exercicio_Balanco_de_Radiacao_e_Energia.xlsx | dados mensais de Passo Fundo, Cuiabá e Manaus | integral |
| 5e036166 | Exercicio_Temperatura_do_ar_e_do_solo.pdf | lista de temperatura do ar e do solo (enunciado) | integral |
| 0bf9debb | Exercicio_Umidade_do_ar.pdf | lista de umidade do ar (enunciado) | integral |
| 8cae0c25 | Horas_Frio_Sao_Paulo.pdf | artigo de 1979 sobre horas de frio no Estado de SP | integral (2 páginas sem texto) |
| 5f94f875 | Lista_de_Exercicios_I.pdf | lista 1 de radiação solar (1º semestre de 2014), com resultados | integral |

## Termos de busca

radiação solar global; constante solar; irradiância extraterrestre; Qo; fotoperíodo; lei do inverso do quadrado; lei de Wien; Stefan-Boltzmann; actinógrafo; piranômetro; heliógrafo Campbell-Stokes; insolação; albedo; saldo de radiação; temperatura do solo; geotermômetro; abrigo meteorológico; umidade relativa; psicrômetro; ponto de orvalho; evapotranspiração ETo ETP ETr ETc; coeficiente de cultura Kc; coeficiente de estresse Ks; tanque classe A; GGI-3000; lisímetro; Thornthwaite; Camargo; Hargreaves e Samani; balanço hídrico climatológico; capacidade de água disponível CAD; molhamento foliar DPM; chuva orográfica; horas de frio; dormência; pêssego; mulch

{% endraw %}

[← disciplinas](./) · [painel](../)
