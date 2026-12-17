---
layout: default
title: "Física do Ambiente Agrícola: resumo do acervo (parte 2 de 4)"
description: "Pasta de origem: ESALQ/Física do Ambiente Agricola · 7 documentos neste resumo (o capítulo 6 aparece em duas versões: Cap6.pdf e…"
---

# Física do Ambiente Agrícola: resumo do acervo (parte 2 de 4)

{% raw %}

Pasta de origem: `ESALQ/Física do Ambiente Agricola` · 7 documentos neste resumo (o capítulo 6 aparece em duas versões: `Cap6.pdf` e `Capitulo_Umidade_do_ar_lier.pdf`) · período do material: 1856, 1907, 1985, 1999, 2000 e 2002 (datas citadas no texto: histórico das leis, exemplo de CO₂ e dias de Piracicaba nas figuras do cap. 6); arquivos com data de modificação de 2014

## Visão geral

Continuação da disciplina de física do ambiente agrícola (LCE0200 / LC0200 nos cabeçalhos). Este lote cobre radiação (leis de atenuação, do co-seno e do inverso do quadrado, temperatura de equilíbrio), condução de calor, umidade do ar, capilaridade, potenciais da água no solo e movimento da água no solo. Os textos são capítulos de apostila com exemplos resolvidos e exercícios com respostas; nenhum documento deste grupo traz autor nomeado. O nome do arquivo `capitulo-umidade-do-ar-lier` sugere o Prof. Quirijn de Jong van Lier, mas o texto não confirma a autoria.

Os temas mais bem cobertos são umidade do ar (cap. 6) e movimento da água no solo (cap. 9), com números e fórmulas completos. Capilaridade (cap. 7) e potenciais (cap. 8) são conceituais, com exemplos numéricos. A seção de entalpia do ar só aparece na versão "lier" e está cortada antes do fim.

## Conteúdo por tema

### Atenuação da radiação (lei de Beer)

Um feixe de intensidade q₀ que atravessa uma espessura x de material é atenuado segundo q = q₀·e^(−kx), onde k é o coeficiente de atenuação, próprio do material e do comprimento de onda, em m⁻¹ (ou mm⁻¹, cm⁻¹) [b44bd99f, p. 1–2]. Ele pode ser determinado medindo q₀ e q numa espessura conhecida: k = (1/x)·ln(q₀/q) [b44bd99f, p. 2].

### Lei do co-seno e lei do inverso do quadrado

A densidade de fluxo numa superfície inclinada de ângulo zenital ζ é q₁ = q₀·cos ζ [b44bd99f, p. 3–4]. Para uma fonte pontual, a densidade de fluxo cai com o quadrado da distância: q₁·r₁² = q₂·r₂² [b44bd99f, p. 4–5]. Com ela se calcula a constante solar, que o texto dá como 1382 W m⁻², aproximadamente 2 cal min⁻¹ cm⁻² [b44bd99f, p. 5–6].

### Temperatura de equilíbrio por radiação

Um corpo que absorve q_a e emite q_e = εσT⁴ se estabiliza em T = (α·q_a/(ε·σ))^(1/4) [b44bd99f, p. 7–8]. Corpos escuros (alta absortividade no visível) aquecem mais e atingem temperatura final maior que corpos claros [b44bd99f, p. 7]. Para a Terra, o texto usa ε ≈ 0,6 e α ≈ 0,7: a temperatura de uma superfície perpendicular aos raios solares seria de 411 K (138 °C); para a média global, que divide a captação pela área total da esfera, o valor é 290 K (17 °C) [b44bd99f, p. 8–9]. O texto nota que os pólos ficam abaixo de 0 °C e as zonas tropicais podem passar de 40 °C [b44bd99f, p. 9].

### Condução de energia

Lei de Fourier: q = −λ·ΔT/Δx, com λ a condutividade térmica (W m⁻¹ K⁻¹). A energia flui do ponto mais quente para o mais frio [42451cb3, p. 1]. Resistência térmica: R_T = Δx/λ (m² K W⁻¹); em camadas em série as resistências somam, e q = −ΔT/R_T [42451cb3, p. 2–4].

Valores da Tabela 5.1 (W m⁻¹ K⁻¹) [42451cb3, p. 1]: alumínio 220; ferro 75; cobre 390; prata 420; vidro 0,93; acrílico 1,9; PVC 0,04; polietileno 0,06; náilon 0,3; gelo 2,1; água 0,60; etanol 0,17; petróleo 0,15; mercúrio 10,4; ar 0,024; vapor d'água 0,016; madeira seca 0,06; isopor 0,03; solo seco 0,3; solo úmido 2,0. Em geral a condutividade cai na ordem sólidos > líquidos > gases; PVC e polietileno são exceções entre os sólidos, e o mercúrio supera os sólidos não metálicos [42451cb3, p. 2].

### Umidade do ar

Lei de Dalton: a pressão total de uma mistura de gases ideais é a soma das pressões parciais; p_i = f_i·P, com f_i a fração molar [6c0df12f, p. 1]. O ar se comporta como gás ideal e a composição seca está na Tabela 1 (N₂ 78,084%; O₂ 20,9476%; Ar 0,934%; CO₂ 0,0314%) [6c0df12f, p. 2]. O vapor de água varia de praticamente 0 a 5% do ar, diminui com a altitude e é quase nulo acima de 10 000 m [6c0df12f, p. 2].

Pressão de vapor saturado (equação de Tetens): e_s = 610,8·exp[17,3·t/(237,3 + t)] Pa, com t em °C; a forma em base 10 é 610,8·10^[7,5·t/(237,3 + t)] [6c0df12f, p. 3; ea25f448, p. 2–3]. Valores do exemplo: 10 °C → 1229,5 Pa; 20 °C → 2343,7 Pa; 30 °C → 4257,4 Pa; 100 °C → 103 kPa [6c0df12f, p. 3]. Em temperaturas ambientais, e_s fica entre 1 e 5 kPa, de 1 a 5% da pressão total [6c0df12f, p. 3–4].

Ebulição: a água ferve quando e_s iguala a pressão do ar. Em Piracicaba (cerca de 600 m, 94 kPa), a ebulição ocorre a 97,5 °C [6c0df12f, p. 4].

Psicrômetro: e_a = e_s,tu − γ·P_atm·(t_s − t_u), com γ = 6,67·10⁻⁴ K⁻¹ para ventilação forçada e 8,0·10⁻⁴ K⁻¹ sem ventilação [6c0df12f, p. 4; ea25f448, p. 4–5]. A versão "lier" deriva γ = 6,6·10⁻⁴ K⁻¹ para o caso ventilado, mas a conta impressa está ilegível no texto extraído [ea25f448, p. 5]. Os três processos de saturação do ar (isotérmico, isopsícrico e adiabático) e as temperaturas de ponto de orvalho (t_o), de bulbo úmido (t_u) e de bulbo seco (t_s) são descritos na Figura 2 da versão "lier" [ea25f448, p. 4].

Umidade absoluta: UA = e_a·M_H₂O/(R·T), em g m⁻³ [6c0df12f, p. 6]. Umidade relativa: UR = e_a/e_s; déficit de vapor: Δe = e_s − e_a [6c0df12f, p. 6]. Para o homem, 40 a 70% de UR é a faixa de conforto; acima de 70% o ambiente fica abafado e abaixo de 40% há desconforto respiratório; para as plantas, UR baixa aumenta a transpiração [6c0df12f, p. 6].

Ponto de orvalho: t_o = 237,3·ln(e_a/A)/(17,3 − ln(e_a/A)), com A = 610,8 Pa [6c0df12f, p. 7]. Uma temperatura de orvalho acima de 0 °C normalmente indica ausência de geada, porque a condensação libera calor latente [6c0df12f, p. 7].

Comportamento diário: a pressão de vapor é quase constante ao longo do dia, enquanto e_s segue a temperatura; a UR mínima coincide com a temperatura máxima [6c0df12f, p. 7]. O texto traz três dias de Piracicaba: seco em 02/09/1999 (UR próxima de 20% à tarde e 80% à noite); úmido em 09/01/2000 (UR de cerca de 50% à tarde e 100% à noite); chuvoso em 13/01/2002 (UR próxima de 100% o dia todo) [6c0df12f, p. 7–8].

Entalpia do ar (só na versão "lier", leitura parcial): dh = c_p·dT + (0,622·L_v/P_atm)·de, com c_p = 1,004 kJ kg⁻¹ K⁻¹ e L_v = 2,45·10³ kJ kg⁻¹; com referência de 0 °C e P_atm = 10⁵ Pa, h ≈ 1,004·t + 0,0152·e, em kJ kg⁻¹ (t em °C, e em Pa) [ea25f448, p. 7–8]. A definição de e em função da UR aparece cortada no texto extraído.

### Capilaridade

Tensão superficial σ (N m⁻¹, igual a J m⁻²) é a energia por área da superfície do líquido, e depende da natureza do líquido e da temperatura. A 293 K: água 0,073; álcool etílico 0,022; mercúrio 0,500; azeite de oliva 0,033; glicerina 0,062 [3543ea2a, p. 2]. A esfera de ação molecular tem raio de cerca de 0,05 µm, e a pressão interna P' da água é de cerca de 1700 MPa [3543ea2a, p. 1–2].

Laplace para superfície esférica: p = 2σ/R [3543ea2a, p. 2]. Ângulo de contato α: para meniscos côncavos, 0° a 90°; para convexos, 90° a 180°. Água em vidro limpo tem α = 0°; mercúrio em vidro tem α ≈ 140° [3543ea2a, p. 4–5]. Relações: R = r/cos α [3543ea2a, p. 6] e equação de Jurin: h = 2σ·cos α/(ρ·g·r) [3543ea2a, p. 7]. Com água em vidro (σ = 0,073 N m⁻¹, α = 0°), h = 1,5·10⁻⁵/r (m, com r em m) [3543ea2a, p. 8]. Quando α > 90°, cos α < 0 e há depressão capilar [3543ea2a, p. 8].

Conferir no original: os exemplos 1 e 2 do cap. 7 dão 0,15 m e 0,13 m para tubos de 0,1 mm de diâmetro. Pela equação de Jurin com raio de 0,05 mm, o valor seria cerca de 0,30 m; os valores impressos correspondem a usar 0,1 mm como raio. Os exercícios de resposta (1 mm de diâmetro dando 30 mm) usam raio = diâmetro/2 [3543ea2a, p. 5, p. 9–10]. O texto extraído está ambíguo nessa parte.

### Potenciais da água no solo

A energia por unidade de volume tem unidade de pressão; por peso, de comprimento (m de água) [b6dbaa2f, p. 1]. O potencial total φ_t é a diferença de energia entre a água do solo e a água padrão (livre) [b6dbaa2f, p. 2]. Componentes que se somam no potencial total [b6dbaa2f, p. 2–8]:
- potencial gravitacional φ_g = ρ_a·g·Z, com Z a altura acima da referência gravitacional (positivo acima, negativo abaixo) [b6dbaa2f, p. 4];
- potencial de pressão φ_p, sempre ≥ 0, medido com piezômetro; só se manifesta em condição de saturação num solo de estrutura rígida [b6dbaa2f, p. 3, p. 6];
- potencial mátrico φ_m, sempre negativo, igual a −P*, a pressão que liberaria a água retida; resulta de forças capilares (microporos dos agregados) e de adsorção (superfícies das partículas) [b6dbaa2f, p. 7–8]. Logo após a drenagem livre, dominam as forças capilares; com a secagem, passa a dominar a adsorção [b6dbaa2f, p. 8].

Água flui do ponto de maior potencial total para o de menor [b6dbaa2f, p. 2].

### Movimento da água no solo

Lei de Darcy (1856, Henry Darcy, que chamava φ_t de carga piezométrica): Q ∝ A·(φ_t(C) − φ_t(B))/L, ou q₀ = −K₀·Δφ_t/L, com K₀ a condutividade hidráulica do solo saturado (m h⁻¹ ou cm dia⁻¹) [a577eacf, p. 1–3]. Resistência hidráulica R_H = L/K (s, no SI), com q = −Δφ_t/R_H; em estratificação, as resistências das camadas somam-se [a577eacf, p. 3].

Darcy-Buckingham (generalização de Buckingham, 1907, para solo não saturado): q = −K(θ)·Δφ_t/L, com φ_t = φ_m(θ) + φ_g; a equação de Darcy é o caso saturado, com θ = θ_s e K(θ_s) = K₀ [a577eacf, p. 4].

### Questões de prova e exercícios (resumo por tema)

Problemas com respostas impressas estão em "Questões de prova e exercícios" abaixo.

## Números, tabelas e recomendações

Radiação (cap. 4):
- Constante solar: 1382 W m⁻² (≈ 2 cal min⁻¹ cm⁻²); densidade de emissão do Sol: σT⁴ = 6,42·10⁷ W m⁻² a 5800 K [b44bd99f, p. 5–6].
- Terra: temperatura de equilíbrio de 411 K (138 °C) para superfície perpendicular; 290 K (17 °C) para a média global [b44bd99f, p. 8–9].

Condução (cap. 5), Tabela 5.1 e exemplos:
- Exemplo 1 (divisão de 5 cm, 30 °C e 20 °C): gradiente −200 °C m⁻¹; q = 4,8 W m⁻² pelo ar, 120 W m⁻² pela água, 44 000 W m⁻² pelo alumínio [42451cb3, p. 2].
- Exemplo 2 (plástico de 1 mm, λ = 0,06 W m⁻¹ K⁻¹, 32 °C dentro e 23 °C fora, 200 m²): q = −540 W m⁻², Q = −108 000 W (de dentro para fora) [42451cb3, p. 3].
- Exemplo 3 (vidro duplo: 4 mm + 2 mm de ar + 4 mm de vidro, 28 °C e 21 °C): R_T,total = 0,092 m² K W⁻¹; q = 76,1 W m⁻² [42451cb3, p. 3–4].
- Exemplo 4: nas interfaces, T = 27,67 °C e 21,33 °C [42451cb3, p. 5].
- Exemplo 5 (panela de alumínio, evaporação de 4 mm min⁻¹, espessura de 2 mm, L_v = 2260 kJ kg⁻¹): fluxo de 150,7 kW m⁻²; diferença de 1,37 °C entre as faces do fundo [42451cb3, p. 6–7].

Umidade do ar (cap. 6):
- R = 8,314 J mol⁻¹ K⁻¹; ar seco a 10⁵ Pa e 298 K tem densidade 1,17 kg m⁻³; ar com 4% de vapor, 1,15 kg m⁻³ [6c0df12f, p. 2–3].
- CO₂ de 344 ppm a 10⁵ Pa e 300 K: 0,61 g m⁻³ [6c0df12f, p. 1].
- Tetens: e_s = 1229,5 Pa a 10 °C; 2343,7 Pa a 20 °C; 4257,4 Pa a 30 °C [6c0df12f, p. 3].
- Psicrômetro sem ventilação (ts 28,2 °C, tu 21,6 °C, 0,94·10⁵ Pa): e_s,tu = 2588 Pa e e_a = 2091 Pa [6c0df12f, p. 4].
- Com e_a = 2091 Pa e t = 28,2 °C: e_s = 3838 Pa, UR = 54,5%, Δe = 1747 Pa, UA = 15,0 g m⁻³ (saturação em 27,6 g m⁻³, faltam 12,6 g m⁻³) [6c0df12f, p. 6–7].
- Ponto de orvalho para e_a = 2091 Pa: 18,2 °C [6c0df12f, p. 7].

Capilaridade (cap. 7):
- Água em vidro: h = 1,5·10⁻⁵/r [3543ea2a, p. 8].
- Glicerina (ρ = 1260 kg m⁻³) subindo 23,3 mm em tubo de 0,88 mm de diâmetro: σ = 0,063 N m⁻¹ [3543ea2a, p. 8–9].

Potenciais e movimento (caps. 8 e 9): exemplos de coluna com K = 100 cm dia⁻¹ e lâmina de 10 cm [a577eacf, p. 7].

## Fórmulas e métodos

- Lei de Beer: q = q₀·e^(−kx); k = (1/x)·ln(q₀/q) [b44bd99f, p. 1–2].
- Co-seno: q₁ = q₀·cos ζ [b44bd99f, p. 3].
- Inverso do quadrado: q₁·r₁² = q₂·r₂² [b44bd99f, p. 4–5].
- Equilíbrio radiativo: T = (α·q_a/(ε·σ))^(1/4) [b44bd99f, p. 7–8].
- Fourier: q = −λ·ΔT/Δx; R_T = Δx/λ; q = −ΔT/R_T [42451cb3, p. 1–2].
- Dalton: p_i = f_i·P; P = Σp_i [6c0df12f, p. 1].
- Tetens (e_s) e a inversa para t (t = 237,3·ln(e/A)/(17,3 − ln(e/A))) [6c0df12f, p. 3, p. 6].
- Psicrômetro: e_a = e_s,tu − γ·P_atm·(t_s − t_u) [6c0df12f, p. 4].
- UA = e·M_H₂O/(R·T); UR = e_a/e_s; Δe = e_s − e_a [6c0df12f, p. 6].
- Laplace (esfera): p = 2σ/R; Jurin: h = 2σ·cos α/(ρ·g·r) [3543ea2a, p. 2, p. 7].
- Darcy: q₀ = −K₀·Δφ_t/L; Darcy-Buckingham com K(θ) e φ_m(θ) [a577eacf, p. 3–4].

## Questões de prova e exercícios

Exercícios de radiação (cap. 4) [b44bd99f, p. 10]: coeficiente de atenuação de lona de polietileno de 0,1 mm (800 e 1100 W m⁻²) e espessura para reduzir a 400 W m⁻²; absorção por 1 a 6 camadas de folha de 1 mm com k = 590 m⁻¹ e fluxo de 200 W m⁻², perpendicular e a 45°; índice de área foliar de 3 a 5. Respostas impressas: 3185 m⁻¹ e 0,32 mm; absorção perpendicular de 89, 139, 166, 181, 190 e 194 W m⁻²; a 45°, de 63, 98, 117, 128, 134 e 137 W m⁻² (a ordem das respostas está pouco clara no texto extraído).

Exercícios de condução (cap. 5) [42451cb3, p. 8–9]: unidade de R_T; vidro de 3 mm e 6 mm e vidro duplo; parede de 25 cm com λ = 0,6 W m⁻¹ K⁻¹ a 32 °C e 24 °C (com janela de vidro de 2 m² em 15 m²); piso frio versus carpete; fluxo por radiação em noite fria (T₁ = 285 K, T₂ = 291 K, ε = 0,9, λ = 4,6 W K⁻¹ m⁻¹); areia seca e úmida; cobertor. Sem respostas impressas.

Exercícios de umidade (cap. 6) [6c0df12f, p. 9]: psicrômetro (28 °C e 22 °C, 0,94·10⁵ Pa): respostas impressas 2200 Pa, 58,0% e 1593 Pa; volume de água para saturar 1 m³ e calor envolvido: 11,5 mL e 28 kJ; cozinha com geladeira de 250 L a 6 °C: 1,24 mL condensados e 3,04 kJ; mercúrio a 293 K (pressão de vapor de 0,16 Pa). Resposta final do último não está no texto extraído.

Exercícios de capilaridade (cap. 7) [3543ea2a, p. 9–10]: ascensão de água em tubos de 1 cm, 1 mm e 1 µm (respostas impressas: 3 mm, 30 mm e 30 m); depressão de mercúrio em tubo de 0,05 mm (resposta impressa: 0,23 m); se o menisco tem ângulo de contato de 90°, o líquido não sobe; mudança de altura com retirada de água do capilar.

Exercícios de potenciais e movimento (caps. 8 e 9) [a577eacf, p. 5–8]: diagramas de potencial; densidade de fluxo com K = 0,014 mm s⁻¹ (resposta impressa: 0,0023 mm s⁻¹); tempo para 200 mL com K = 100 mm h⁻¹ e A = 0,01 m² (resposta: 0,19 h); tempo para 15·10⁻⁶ m³ com K = 12 µm s⁻¹ (resposta: 703 s); coluna de areia de 50 cm com K = 100 cm dia⁻¹ e lâmina de 10 cm (fluxo impresso: 120 cm dia⁻¹ na vertical; 20 cm dia⁻¹ na horizontal); coluna de 35 cm de areia sobre 15 cm de silte (K = 10 cm dia⁻¹): resistência de 1,85 dia, fluxo de 32,43 cm dia⁻¹ e potencial na interface de 48,65 cm com RG na base.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| b44bd99f | Cap4.pdf | outras leis da radiação (Beer, co-seno, inverso do quadrado, equilíbrio térmico) | integral |
| 42451cb3 | Cap5.pdf | condução de energia (Fourier, resistência térmica) | integral |
| 6c0df12f | Cap6.pdf | umidade do ar (Dalton, Tetens, psicrômetro, orvalho) | parcial (até a linha 759 de 819; faltam as últimas questões) |
| ea25f448 | Capitulo_Umidade_do_ar_lier.pdf | versão do cap. 6 com seção de entalpia e processos de saturação | parcial (até a linha 921 de 1148; é versão de 6c0df12f) |
| 3543ea2a | Cap7.pdf | capilaridade (tensão superficial, ângulo de contato, Jurin) | integral |
| b6dbaa2f | Cap8.pdf | potenciais da água no solo | integral |
| a577eacf | Cap9.pdf | movimento da água no solo (Darcy, Darcy-Buckingham) | integral |

## Termos de busca

lei de Beer; atenuação da radiação; lei do co-seno; lei do inverso do quadrado; constante solar; temperatura de equilíbrio; absortividade; emissividade; condução de calor; Lei de Fourier; condutividade térmica; resistência térmica; vidro duplo; umidade do ar; pressão de vapor; equação de Tetens; psicrômetro; bulbo úmido; umidade relativa; déficit de vapor; ponto de orvalho; umidade absoluta; lei de Dalton; entalpia do ar; tensão superficial; ângulo de contato; equação de Jurin; capilaridade; potencial total da água no solo; potencial mátrico; potencial gravitacional; potencial de pressão; lei de Darcy; condutividade hidráulica; Darcy-Buckingham; resistência hidráulica; fluxo de água no solo.

{% endraw %}

[← disciplinas](./) · [painel](../)
