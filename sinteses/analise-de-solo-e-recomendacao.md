---
layout: default
title: "Análise de solo e recomendação: síntese do acervo"
description: "Atenção à unidade: estas faixas são em cmolc/dm³; rotular em mmolc/dm³ seria erro por um fator 10."
---

# Análise de solo e recomendação: síntese do acervo

{% raw %}

Fontes: aulas, boletins, livros e trabalhos de curso · período do material: 1995–2015

## Em uma página
- Rotina do laudo ESALQ: pH em CaCl2 0,01 mol/L; P, K, Ca e Mg por resina; Al por titulometria; H+Al por pH SMP; S-SO4 por Ca(H2PO4)2 0,01 mol/L e turbidimetria. SB = K + Ca + Mg; CTC efetiva = SB + Al; CTC a pH 7,0 = SB + (H+Al); V% = SB × 100 / CTC (pH 7,0); m% = Al × 100 / CTC efetiva [f0de2397, p. 3; 929f6d6b, p. 14].
- Antes de usar o laudo, confira SB, CTC e V%, e a coerência entre pH água (0,5 a 0,6 acima do CaCl2), V%, m% e M.O. [f0de2397, p. 6, 10].
- Calagem pela saturação por bases: NC (t/ha) = (V2 − V1) × CTC / (10 × PRNT), CTC em mmolc/dm³ [d0970d87, p. 6; 21a04f3b].
- V2 por cultura: milho 70%; soja 60% (Boletim 100) ou 50% (Boletim 2013/2014); cana-planta 60%; citros 70%; pastagens 30–40, 40–50 ou 50–60% por grupo [d0970d87, p. 6, 8; 7ec4c3ca; 21a04f3b].
- Segunda fórmula, por Ca + Mg: NC = [30 − (Ca + Mg)] × 10 / PRNT; [empresa] a maior dose [7ec4c3ca].
- Gesso de subsuperfície (20–40 cm): NG (t/ha) = (50 − V1) × CTC / 500, ou doses por argila [7ec4c3ca].
- Fosfatagem quando P resina <15 mg/dm³ [7ec4c3ca]. Conversões: 10 mg/dm³ de P ≈ 46 kg/ha de P2O5 (0–20 cm); 1,0 mmolc/dm³ de K ≈ 96 kg/ha de K2O [7ec4c3ca].
- Adubação = (planta − solo) × f, com f a eficiência do fertilizante [7ec4c3ca; e4a48004, slide 6].
- Diagnose foliar: faixas de cana e citros, e o DRIS com índices por nutriente [7ec4c3ca; 3dfc22ed, p. 8; 3f1bb5ba].
- Relatórios de consultoria em fertilidade (2014–2015) seguem um fluxo completo: glebas, amostragem, interpretação, calagem, gesso, fosfatagem, plantio e cobertura.
- Há duas escalas de interpretação (Vitti e Sousa e Lobato); ver as divergências.

## Amostragem
- **Profundidades:** 0–20 e 20–40 cm [21a04f3b; 7ec4c3ca]. Em cana, também 0–25 e 25–50 cm, com a calagem multiplicada por 1,25 [7ec4c3ca].
- **Subamostras:** cerca de 15 em zigue-zague em cana; em grade, no mínimo 12 [7ec4c3ca]. Em pastagem, relatórios de consultoria usaram 15 a 20 por gleba, com trado holandês e baldes de plástico, e em alguns casos 4 por gleba. Em soja, uma amostra simples a cada 5 ha, 50% na linha e 50% na entrelinha (critério de relatórios de consultoria). No estudo de agricultura de precisão em soja, 30 amostras em 154 ha e interpolação por mínima curvatura [d0970d87, p. 22–23].
- **Cana:** cana-planta, 3 meses antes do plantio; soqueira, após o 2º e o 4º cortes, a um palmo da soqueira [e4a48004, slide 8; 7ec4c3ca].
- **Citros:** coleta anual em glebas homogêneas; 0–20 cm para calagem e adubação e 20–40 cm para barreiras ao enraizamento [21a04f3b].
- **Gleba:** área homogênea por hidrografia, relevo, cor e textura.

## Métodos de laboratório e conferência de resultados
- **Comparação entre laboratórios** (mesma amostra de solo de textura muito argilosa, 756–825 g/kg de argila): três laboratórios coincidiram em P, K e micronutrientes, mas divergiram em Al, m% e H+Al.
  - Um dos laboratórios não detectou Al com pH 4,1; em 20–40 cm, o m% variou de cerca de 49% a 83% conforme o laboratório.
  - O H+Al em 0–20 cm também variou bastante entre os laboratórios.
  - Conclusões: não recomendar gesso subsuperficial com base nesses Al; exigir o método de H+Al (pH SMP ou acetato de cálcio); calibrar o pH SMP com solos regionais.
- **Conferência de laudo** [f0de2397, p. 8–13, 16–19]:
  - Nas camadas superficiais, pH, M.O., P, K, Ca, Mg e CTC tendem a ser maiores; Al e SO4 são maiores nas inferiores. Ordem normal: Ca > Mg > K > Na.
  - pH em água >5,6 indica Al como Al(OH)3.
  - Valores fora do esperado indicam, em geral, erro de cálculo ou digitação (exemplos do gabarito: M.O. 60 em vez de 6; Mg muito maior que Ca).
- **Extratores em cana** [7ec4c3ca]: P por resina ou Mehlich-1 (por classe de argila); S por fosfato monocálcico; B por água quente; Cu, Fe, Mn e Zn por DTPA.
- **M.O. na rotina:** o carbono oxidável não separa os tipos de substâncias orgânicas e se multiplica por 1,72 para estimar a M.O. [0e60efbc, slides 5–6].

## Interpretação: CTC, M.O., acidez e V%
**CTC e coloides.**
- CTC é o número de mols de cargas negativas por unidade de massa ou volume; 1 meq/100 g = 10 mmolc/kg [6951fcb3, p. 2].
- Estimativa pela soma argila + M.O.: Chernossolo (20% de argila 2:1 a 800 mmolc/kg e 4% de M.O. a 2.000) dá 240 mmolc/kg; Latossolo amazônico (60% de argila a 30 e 4% de M.O. a 1.000) dá 58 mmolc/kg [6951fcb3, p. 3–4].
- Carga líquida (mmolc/kg): esmectita −800 a −1.500; vermiculita −1.000 a −2.000; caulinita −10 a −150; húmus −1.000 a −5.000 [6951fcb3, p. 5].
- Em solos tropicais intemperizados a M.O. domina a CTC; em 11 solos, respondeu por 56 a 93% [6951fcb3, p. 7–8]. Outra fonte dá 225 cmolc/dm³ para a M.O. contra cerca de 14,38 para a fração argila com 420 g/kg [571257f5].

**Classes de CTC a pH 7,0 por textura** (cmolc/dm³, 0–20 cm; Sousa e Lobato, 2002) [f9551751, p. 21]:

| Textura | Baixa | Média | Adequada | Alta |
|---|---|---|---|---|
| Arenosa | <3,2 | 3,2–4,0 | 4,1–6,0 | >6,0 |
| Média | <4,8 | 4,8–6,0 | 6,1–9,0 | >9,0 |
| Argilosa | <7,2 | 7,2–9,0 | 9,1–13,5 | >13,5 |
| Muito argilosa | <9,6 | 9,6–12,0 | 12,1–18,0 | >18,0 |

Atenção à unidade: estas faixas são em cmolc/dm³; rotular em mmolc/dm³ seria erro por um fator 10.

**Reação do solo.**
- Acidez ativa é o pH; trocável, o Al3+; não trocável, o H covalente; potencial, H+Al [929f6d6b, p. 10].
- Mais M.O. e argila dão maior poder tampão e mais calcário para o mesmo ganho de pH [929f6d6b, p. 11–12].
- Dois solos com pH 6,5 e V% 70 podem ter CTC de 200 ou 100 mmolc/dm³: leia os atributos em conjunto [929f6d6b, p. 16].
- Raij et al. (1985): V 36% corresponde a pH CaCl2 4,6 e m 18%; V 44% a pH 4,8 e m 7%; V 52% a m 0%.

**Tabela "Vitti"** (planilha de 2014) [edf8d330]:

| Atributo | Muito baixo | Baixo | Médio | Alto | Muito alto |
|---|---|---|---|---|---|
| pH CaCl2 | <4,3 | 4,4–5,0 | 5,1–5,5 | 5,6–6,0 | >6,0 |
| V (%) | <25 | 25–40 | 41–55 | 56–70 | >71 |
| P resina (mg/dm³) | 0–7 | 8–15 | 15–25 | 26–40 | >41 |
| K (mmol/dm³) | 0–0,7 | 0,8–1,5 | 1,6–2,3 | 2,4–3,0 | >3,1 |
| Ca (mmol/dm³) | <8 | 9–15 | 16–25 | 26–40 | >41 |
| Mg (mmol/dm³) | <5 | 6–8 | 9–12 | 13–16 | >17 |
| M.O. (g/kg) | <10 | 11–15 | 16–22 | 23–30 | >31 |

A mesma planilha traz B, Zn, Cu, Fe, Mn e Ca/Mg nos cinco níveis; unidades de S e de uma segunda faixa de K, Ca e Mg não estão indicadas.

**Outras escalas.**
- Cana [7ec4c3ca]: P resina 0–6 / 7–15 / 16–40 / >40 mg/dm³; K trocável 0–0,7 / 0,8–1,5 / 1,6–3,0 / 3,1–6,0 / >6,0 mmolc/dm³; Mg 0–4 / 5–8 / >8; S <10 / 10–15 / >15 mg/dm³. P Mehlich-1 por argila (muito baixo a alto): 61–80%: <1 / 1,1–2 / 2,1–3 / >3; <20%: <6 / 6,1–12 / 12,1–18 / >18.
- Citros [3dfc22ed, p. 7]: P resina <15 / 15–30 / >30 mg/dm³; K <1,6 / 1,6–3,0 / >3,0 mmolc/dm³; Mg <5 / 5–9 / >9.
- Pastagem (Sousa e Lobato, 2002): pH e V% baixo <4,4 e <20%; adequado 4,9–5,5 e 36–60%; alto 5,6–5,8 e 61–70%. P resina, pouco exigentes: 0–3,0 / 3,1–6,0 / 6,1–8,0 / >8,0 mg/dm³. Ca baixo <15 e Mg <5 mmolc/dm³; m baixo <20%, médio 20–60%.
- Micronutrientes em soja, cana e pastagem (mg/dm³; B água quente, demais DTPA): B 0–0,2 / 0,21–0,6 / >0,6; Cu 0–0,2 / 0,3–0,8 / >0,8; Fe 0–4 / 5–12 / >12; Mn 0–1,2 / 1,3–5,0 / >5,0; Zn 0–0,5 / 0,6–1,2 / >1,2 [d0970d87, p. 16; 7ec4c3ca].

## Tabelas de recomendação e fórmulas de correção
**V2 de calagem por cultura**

| Cultura | V2 ou meta | Fonte |
|---|---|---|
| Milho | 70% (Raij et al., 1996) | Raij et al. (1996) |
| Soja | 60% (Boletim 100); 50% (Boletim 2013/2014) | [d0970d87, p. 6, 8] |
| Cana-planta / cana-soca | 60% / V% <50, máx. 3,0 t/ha, com V2 70% | [7ec4c3ca] |
| Citros (SP) | 70% | [21a04f3b] |
| Trigo | SP 70% e Mg ≥5 mmolc/dm³; Cerrado 50% (sequeiro) ou 60% (irrigado) | [ada41626, p. 3, 13] |
| B. humidicola | 40% (Boletim 100) | Boletim 100 |
| Pastagens, grupos 1 / 2 / 3 | 30–40 / 40–50 / 50–60% | relatórios de consultoria em pastagem |

**Fórmulas de calagem.**
- Cana-planta em duas camadas: NC = [(60 − V1) × CTC(1) + (60 − V1) × CTC(2)] / (10 × PRNT); doses acima de 5 t/ha se parcelam [7ec4c3ca; e4a48004, slides 12–14].
- Neutralização do Al (MG): NC = CA + CD, com CA = Y [Al3+ − (mt × t/100)] e CD = X − (Ca + Mg); em citros, X = 3 cmolc/dm³ e mt = 5% [21a04f3b].
- Embrapa, solos de CTC ≈ 4,0 cmolc/dm³ e >15% de argila: NC = (2 × Al3+) + 2 − (Ca + Mg) × (100/PRNT) [f9551751, p. 33].
- Exemplo em citros argiloso: (70 − 43) × 91,7 / (10 × 80), dose registrada de 3,0 t/ha [21a04f3b].

**Gessagem (subsuperfície, 20–40 cm).**

| Critério de indicação | Dose | Fonte |
|---|---|---|
| Soja (relatórios de consultoria): Ca <5 mmolc/dm³, Al >5, m >30% ou V% <50 | (50 − V1) × CTC / 500; ou 5 × argila (g/kg) | relatórios de consultoria |
| Ca <5, Al >5, m >30% ou V% <35 (cana) | (50 − V1) × CTC / 500; S <15 mg/dm³: 1,0 t/ha | [7ec4c3ca] |
| Milho (relatórios de consultoria): V% <35%, Al >5 ou m >20% | (50 − V1) × CTC / 500 | relatórios de consultoria |
| Soja, Boletim 100: Ca ≤0,4 e/ou Al >0,5 cmolc/dm³ e/ou m >30% | 6 × argila; tabela por argila (0–15%: 0,0–0,4 a 60–100%: 1,2–1,6 t/ha) | [d0970d87, p. 9–10] |
| Soja, Boletim 2013/2014: m >20% ou Ca <0,5 | 50 × argila (%) kg/ha | [d0970d87, p. 11] |
| Trigo, Cerrado: m >20% e Ca <0,5 | 75 × argila (%) kg/ha | [ada41626, p. 3] |
| Trigo, SP: Ca <4 e/ou m >40% | 6 × argila (g/kg) kg/ha | [ada41626, p. 13] |
| Pastagem (Embrapa) | 50 × argila (%) kg/ha, camada 40–60 cm | [f9551751, p. 65] |
| Citros SP | [(0,4 × CTCe) − Ca] × 2,5 ou [Al − (0,2 × CTCe)] × 2,5 t/ha | [21a04f3b] |

Como fonte de S, 1,0 t/ha de gesso dá cerca de 150 kg/ha de S e eleva o Ca em cerca de 5 mmolc/dm³ [7ec4c3ca]. Gesso se aplica sem incorporação [21a04f3b].

**Fosfatagem e fósforo.**
- Soja: 5 × argila (g/kg) de P2O5; 150 kg/ha de P2O5 equivalem a cerca de 500 kg/ha de fosfato natural reativo (Gafsa ou Bayóvar).
- Cana: P resina <5 → 150; 6–10 → 120; 11–15 → 100; >15 → 0 kg/ha de P2O5; outra tabela dá 100 (argila 20%) e 150 (30%) [7ec4c3ca; e4a48004, slides 24–25].
- Pastagem: % argila × β, de 1,0 a 4,0 conforme a espécie e o P [f9551751, p. 46]. Milho: (P desejado − P solo) × 4,6 / 0,5. Citros: elevar P de 7 para 20 mg/dm³ pede 60 kg/ha; com 40% de eficiência, 150 kg/ha de P2O5 [21a04f3b].
- Plantio de citros: 90 g de P2O5 por metro de sulco (120 a 160 kg/ha), independente do P do solo [3dfc22ed, p. 5].
- Eficiência relativa em B. decumbens: termofosfato 98, parcialmente acidulado 92, natural 82; superfosfato triplo é a referência [f9551751, p. 72].

**Potássio.**
- Cana-planta por K trocável (kg/ha de K2O): 0–0,7 → 170; 0,8–1,5 → 140; 1,6–3,0 → 110; 3,1–5,0 → 80; >5,0 → 0 [e4a48004, slide 42].
- Soja: KCl (kg/ha) = 160 × [(0,04 × CTC0–20) − K solo], elevando o K a 4% da CTC; acima de 50 kg/ha de K2O não aplicar na semeadura [d0970d87, p. 18].

**Plantio e cobertura por cultura.**
- Soja: níveis críticos de micronutrientes usados em relatórios de consultoria: B 0,6; Cu 0,8; Zn 1,2 (DTPA) ou 1,6 (Mehlich-1) mg/dm³.
- Trigo (kg/ha) [ada41626, p. 4–5, 14–16]: Cerrado, semeadura N 20 e P2O5 de 60/30 a 90/45 (adequado/alto) para 3 a 6 t/ha; SP, S 10 em sequeiro e 20 em irrigado; Zn se <0,6 mg/dm³ (3 kg/ha) e B se <0,21 (1,0 kg/ha).
- Cana: N por TCH esperada e tipo de colheita; cana crua usa 1,3 kg de N e 1,0 kg de K2O por tonelada [e4a48004, slides 44–48; 7ec4c3ca]. Torta de filtro e vinhaça substituem parte da adubação [e4a48004, slides 31–40].
- Citros em produção, laranja indústria <30 t/ha: N 160, 140 ou 90 kg/ha conforme N foliar <25, 25–30 ou >30 g/kg [3dfc22ed, p. 18].
- Pastagem, manutenção de P2O5 (Embrapa): 20–30 (extensiva), 30–50 (semi-intensiva), 50–70 kg/ha/ano (intensiva) [f9551751, p. 49–51]. S em pastagem: 0,15 × argila (g/kg) se baixo e 0,075 × argila se médio (critério de relatórios de consultoria).

## Análise foliar e diagnose
**Cana** [7ec4c3ca, Tab. 4, Raij et al., 1997]: N 18–25; P 1,5–3,0; K 10–16; Ca 2,0–8,0; Mg 1,0–3,0; S 1,5–3,0 g/kg; B 10–30; Cu 6–15; Fe 40–250; Mn 25–250; Zn 10–50 mg/kg. Coleta: folha +1 (primeira com lígula aberta), 20 cm centrais sem nervura; cana-planta cerca de 6 meses após a brotação, soca cerca de 4 meses após o corte.

**Citros** [3dfc22ed, p. 8]:

| Nutriente | Baixo | Adequado | Alto |
|---|---|---|---|
| N (g/kg) | <25 | 25–30 | >30 |
| P (g/kg) | <1,2 | 1,2–1,6 | >2,0 |
| K (g/kg) | <12 | 12–16 | >20 |
| Ca (g/kg) | <35 | 35–50 | >60 |
| Mg (g/kg) | <3,5 | 3,5–5,0 | >6,0 |
| S (g/kg) | <2,0 | 2,0–3,0 | >5,0 |
| B (mg/kg) | <50 | 75–125 | >200 |
| Zn (mg/kg) | <50 | 50–75 | >100 |

Na tabela de origem há também Cu, Fe, Mn e Mo; as lacunas entre "adequado" e "alto" não têm valor. Para limas e limões, N foliar <20 / 20–24 / >24 g/kg [3dfc22ed, p. 20].

**DRIS** [3f1bb5ba, slides 2–11; confiança baixa por OCR]:
- Método de Beaufils (1973): índice por nutriente a partir das relações com os demais, comparado a uma população de referência de alta produtividade.
- Passos: população de referência, normas, índices, índice de balanço nutricional (IBN), interpretação.
- Índice próximo de 0 indica equilíbrio; >0, excesso relativo; <0, insuficiência relativa. IBN próximo de 0 indica boa nutrição global.
- Faixas ótimas de capim-braquiária: N 15–20; P 1–1,5; K 15–25; Ca 3–6; Mg 2–5; S 0,8–1,6 g/kg. Os exemplos numéricos devem ser conferidos no original.

**Outros pontos.** A diagnose visual é tardia, pois os sintomas surgem quando a produtividade já pode estar comprometida [7ec4c3ca]. Em soja, Mn foliar com glifosato pede fosfito ou quelatizado. Em citros, Zn e Mn foliares em solução de no máximo 15 g/L de sais [21a04f3b].

## Onde o acervo diverge ou envelheceu
- **Duas escalas de interpretação.** Para V%, a tabela Vitti dá baixo em 25–40% e alto em 56–70% [edf8d330]; Sousa e Lobato dão baixo <20%, adequado 36–60% e alto 61–70%. O P resina "baixo" é 8–15 (Vitti), 7–15 (cana), <15 (citros) e 3,1–6,0 (pastagem pouco exigente) [edf8d330; 7ec4c3ca; 3dfc22ed].
- **Micronutrientes.** A tabela Vitti e a escala DTPA da soja e da cana diferem em Zn, Cu e B [edf8d330; d0970d87, p. 16]. O nível crítico de B é 0,6 em relatórios de consultoria em soja e 0,5 no trabalho de soja de curso [d0970d87, p. 16].
- **V2 da soja:** 60% (Boletim 100) contra 50% (Boletim 2013/2014) [d0970d87, p. 6, 8].
- **Gesso:** doses de 5 a 75 vezes a argila e critérios de m% entre >20% e >40% (ver tabela) [d0970d87; ada41626; f9551751].
- **Pastagem:** 30–40 / 40–50 / 50–60% de V% (relatórios de consultoria) contra 30–35 / 40–45 / 50–60% de SB% (Embrapa) [f9551751, p. 25–26].
- **Trigo:** Cerrado a V 50–60% e gesso 75 × argila contra SP a V 70% e gesso 6 × argila [ada41626].
- **Laboratórios:** Al, m% e H+Al mudam com o laboratório e o método.
- **Inconsistências nas fichas:** o trigo usa divisor 1000 e dá 2,39 t/ha sem PRNT [ada41626, p. 19].
- **Datas.** O acervo vai de 1995 a 2015. A revisão de citros é de 2014 e o Boletim 100 citado é de 1997. O material não diz o que mudou depois.

## O que o acervo não cobre
- As tabelas originais do Boletim 100 do IAC e do Boletim do Cerrado: só aparecem citadas ou em trabalhos de aula, e as Tabelas 1–18 e 21 do trabalho de citros não foram extraídas [21a04f3b; 3dfc22ed, p. 5].
- Café, algodão, feijão, arroz, hortaliças e fruticultura (exceto citros): sem tabela de adubação ou de teores foliares.
- Faixas de suficiência foliar para soja, milho e trigo: só há as de cana e citros e o DRIS.
- Mehlich-3 e P remanescente em tabela de interpretação, e calibração do K em outros solos.
- Métodos de CTC por extração (acetato de amônio) e de M.O. (Walkley-Black, colorimétrico): o acervo só traz CTC calculada, pH SMP e o fator 1,72.
- Controle de qualidade de laboratório e incerteza analítica.
- Análise econômica de calagem e adubação: os relatórios de consultoria do acervo não a fazem.

## Documentos para ler primeiro
| Documento | Origem | Por que ler | id |
|---|---|---|---|
| Tabela de interpretação da fertilidade do solo (Vitti) | planilha de apoio | Classes de pH, V%, P, K, Ca, Mg, M.O. e micros | edf8d330 |
| LSO_300 9ª aula prática: conferência de resultados | aula ESALQ | Fórmulas de SB, CTC, V% e m% e regras de coerência | f0de2397 |
| LSO_300 CTC, adsorção e troca iônica | aula ESALQ | Cálculo da CTC por argila e M.O. | 6951fcb3 |
| LSO_300 Reação do solo (teórica) | aula ESALQ | Acidez, poder tampão e índices de fertilidade | 929f6d6b |
| Nutrição e Adubação da Cana-de-Açúcar (Vitti e Otto) | livro/capítulo | Amostragem, faixas de solo e folha, calagem e gesso | 7ec4c3ca |
| Revisão das recomendações de adubação para citros (Boletim 100) | boletim IAC | Interpretação de solo e folha e doses de citros | 3dfc22ed |
| Recomendações de calagem e adubação para pastagens em solos arenosos | publicação Embrapa | Critérios para pastagem no Cerrado | f9551751 |
| LSO_526 Recomendação de correção e adubação para o trigo | aula ESALQ | Cerrado, MG, RS e SP lado a lado | ada41626 |
| LSO_420 Aula DRIS | aula ESALQ | Princípios do DRIS (OCR de baixa qualidade) | 3f1bb5ba |

{% endraw %}

[← sínteses](./) · [painel](../)
