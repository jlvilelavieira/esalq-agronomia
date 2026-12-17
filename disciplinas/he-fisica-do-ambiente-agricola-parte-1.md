---
layout: default
title: "Física do Ambiente Agrícola: resumo do acervo (parte 1 de 4)"
description: "Pasta de origem: ESALQ/Física do Ambiente Agricola · 6 documentos neste resumo · período do material: 2005 e 2014 (citação de Libardi, 2005, no texto;…"
---

# Física do Ambiente Agrícola: resumo do acervo (parte 1 de 4)

{% raw %}

Pasta de origem: `ESALQ/Física do Ambiente Agricola` · 6 documentos neste resumo · período do material: 2005 e 2014 (citação de Libardi, 2005, no texto; título "Agua_no_Solo_2014" e data de modificação dos arquivos em 2014); os demais documentos não trazem data

## Visão geral

A disciplina trata do ambiente físico da produção agrícola: água e ar no solo, propriedades físicas do solo, energia radiante e térmica, e o balanço de energia de folhas e de sistemas gasosos. Os documentos desta parte misturam textos de capítulo (Libardi, "Água no Solo"; capítulos 1 a 3 do curso LCE0200, sem autor nomeado) e roteiros de prática do Departamento de Engenharia de Biossistemas da ESALQ/USP, de autoria do Prof. Quirijn de Jong van Lier ("Balanço de energia de uma folha" e "Cálculo de alguns parâmetros físicos do solo").

Os temas mais bem cobertos são a retenção e a quantificação da água no solo (Libardi, Quirijn), o balanço de energia de uma folha (Quirijn) e as unidades do SI (cap. 1). A termodinâmica de gases (cap. 2) e a radiação térmica (cap. 3) aparecem como base conceitual; a leitura desses dois capítulos é parcial. A seção de água no solo é lida só até a página 13; o restante do capítulo (balanço de água, fluxo) não entra neste resumo.

## Conteúdo por tema

### Retenção da água no solo e capilaridade

O solo não saturado tem água no espaço poroso e ar no restante; o solo saturado tem o espaço poroso totalmente cheio de água [5b83da1e, p. 1]. A água é retida por capilaridade, em poros capilares, associada a uma interface curva água-ar, e por adsorção, como filmes presos às superfícies sólidas [5b83da1e, p. 1]. A adsorção ocorre por três mecanismos: campo elétrico dos minerais de argila orientando as moléculas dipolares da água; cátions trocáveis atraindo o oxigênio das moléculas de água; e forças de London-van der Waals, de curto alcance, que formam uma película fina [5b83da1e, p. 2]. A película adsorvida tem energia potencial extra [5b83da1e, p. 2]. O mecanismo capilar é o mais relevante [5b83da1e, p. 1].

A tensão superficial σ é a força por unidade de comprimento na superfície do líquido (N m⁻¹) [5b83da1e, p. 4]. A esfera de ação molecular da água tem raio de no máximo 0,05 µm, e a pressão interna P' da água é da ordem de 1700 MPa [5b83da1e, p. 3].

A equação de Laplace da capilaridade dá a pressão extra causada pela curvatura da superfície: para superfície sinclástica, p = σ(1/R1 + 1/R2); para anticlástica, p = σ(1/R1 − 1/R2), com R1 o raio menor; para superfície esférica, p = 2σ/R [5b83da1e, p. 5, p. 7]. A ascensão capilar h resulta da pressão de equilíbrio entre a água no tubo e na vasilha (h = p/(gρa)); com menisco esférico de raio R, h = 2σ/(ρa g R); e com ângulo de contato α e raio do tubo r, R = r/cos α e h = 2σ cos α/(ρa g r) [5b83da1e, p. 9–10]. Essa última forma é a equação de Kelvin da capilaridade [5b83da1e, p. 10].

Para a água em vidro limpo (α = 0), a ascensão é h = 2σ/(ρ g r) com σ = 0,072 N m⁻¹, ρ = 1000 kg m⁻³ e g = 9,81 m s⁻², que resulta em 1/h = 68 125·r, com h e r em metros [b310a299, p. 5]. Quanto menor o raio do poro, maior a ascensão e mais forte a retenção [b310a299, p. 5].

### Quantificação da água no solo

Umidade gravimétrica (base de massa): U = m_a/m_s, em kg kg⁻¹, sem expressão em porcentagem por não ser fração; com a massa total m, U = m/m_s − 1 [5b83da1e, p. 12]; [b310a299, p. 2–3]. Umidade volumétrica: θ = V_a/V, em m³ m⁻³ (pode ser expressa em porcentagem) [5b83da1e, p. 13]; [b310a299, p. 3]. A relação entre elas é θ = ρ·U/ρ_a, com ρ_a = 1000 kg m⁻³ [5b83da1e, p. 13]; [b310a299, p. 3]. Para solos expansíveis, θ deve vir sempre junto da densidade do solo ρ, e ρ junto do conteúdo de água no momento da amostragem [5b83da1e, p. 13].

Porosidade total α = V_p/V = (V_a + V_ar)/V, em m³ m⁻³, e porosidade de aeração α_ar = V_ar/V [5b83da1e, p. 14]; [b310a299, p. 3]. Com a densidade do solo e a densidade dos sólidos: α = 1 − ρ/ρ_s [b310a299, p. 4]. A porosidade de aeração β é obtida por diferença: β = α − θ [b310a299, p. 4].

Densidades: a densidade da água é ~1000 kg m⁻³ e a do ar do solo ~1,3 kg m⁻³ [b310a299, p. 3]. A densidade dos sólidos ρ_s é a densidade dos minerais de 2500 a 2900 kg m⁻³; usa-se 2700 kg m⁻³ para solos argilosos e 2750 kg m⁻³ para solos arenosos ou de textura média [b310a299, p. 1]. A matéria orgânica tem densidade de 1200 a 1500 kg m⁻³ (média 1400) [b310a299, p. 1]. Com teores normais de matéria orgânica, estima-se ρ_s = 2650 kg m⁻³; com teor acima de 50 g kg⁻¹, a densidade dos sólidos não pode ser estimada com confiança e deve ser medida [b310a299, p. 1]. A densidade do solo ρ = m_s/V é medida em amostra indeformada, em anel volumétrico [b310a299, p. 2–3]. Amostras deformadas não servem para os cálculos densimétricos e volumétricos [b310a299, p. 2].

### Macroporos e microporos

Macroporos são os poros que, em condições normais de campo, não contêm água; servem para aeração e drenagem rápida. Microporos armazenam água e, os maiores, podem perder água na secagem [b310a299, p. 5–6]. O limite entre eles é uma ascensão capilar de 0,6 m, equivalente a raio de cerca de 25 µm [b310a299, p. 6]. A microporosidade α_mi é a umidade a uma sucção de 0,6 mca (θ_0,6), e a macroporosidade é α_ma = α − α_mi [b310a299, p. 6].

Classificação completa (ascensão capilar; raio; função) [b310a299, p. 6]:
- macroporos: ascensão < 0,6 m; raio > 25 µm; aeração e distribuição rápida de água;
- mesoporos: ascensão 0,6–10 m; raio 1,5–25 µm; armazenagem de água facilmente disponível às plantas e aeração;
- microporos: ascensão 10–150 m; raio 0,1–1,5 µm; armazenagem de água dificilmente disponível;
- criptoporos: ascensão > 150 m; raio < 0,1 µm; armazenagem de água não disponível.

### Temperatura e balanço de energia de uma folha

A folha troca energia com o ambiente por radiação, condução e convecção, e por evaporação. A temperatura ótima para a fotossíntese (enzimas) está em torno de 30 °C, e acima de 34 °C começa a desnaturação das enzimas [6866fc8d, p. 1]. Em folhas finas e de grande área específica, o equilíbrio térmico se atinge em cerca de um minuto [6866fc8d, p. 1].

Radiação recebida: a radiação solar direta absorvida é q_d = a_c·S_d·cos(i), onde a_c é a absortividade para ondas curtas e i o ângulo de incidência (i = 0 é folha perpendicular aos raios) [6866fc8d, p. 1]. A radiação difusa absorvida é q_i = a_c·S_i, independente da posição da folha [6866fc8d, p. 1]. A radiação terrestre (ondas longas) absorvida, nas duas faces, é q_r = 2·ε_l·σ·T_a⁴, admitindo a_fl = ε_l [6866fc8d, p. 2]. Para superfícies vegetais, ε_l = a_l = 0,96 [6866fc8d, p. 2].

Radiação emitida pela folha, nas duas faces: q_e = 2·ε_l·σ·T_f⁴ [6866fc8d, p. 2].

Convecção e condução: q_c = K_ar (T_f − T_a)/d_cl, com K_ar a condutividade convectiva-condutiva do ar e d_cl a espessura da camada limite; d_cl = k_f·√(w/v), com k_f parâmetro empírico do formato da folha (m s^−0,5), w a largura da folha e v a velocidade do vento [6866fc8d, p. 2–3].

Energia latente: q_l = 1,157·10⁻⁸·ρ_água·L_v·T, com T a transpiração em mm d⁻¹ e L_v = 2,45·10⁶ J kg⁻¹ [6866fc8d, p. 3].

Balanço: energia que entra (q_d + q_i + q_r) igual à que sai (q_e + q_c + q_l) [6866fc8d, p. 3]. Como q_e e q_c dependem de T_f, a equação só se resolve por método iterativo (Newton-Raphson), que em geral converge em 3 ou 4 iterações [6866fc8d, p. 3–4]. A estimativa inicial recomendada é T_f,1 = T_a [6866fc8d, p. 4].

### Propriedades físicas do solo

As propriedades físicas do solo são o seu comportamento frente a fatores externos: água (retenção, condutividade hidráulica, infiltração), ar (condutividade gasosa), calor (condutividade e capacidade térmica), luz (cor) e pressão de máquinas (compactibilidade) [b310a299, p. 5].

### Unidades e grandezas (capítulo 1)

O sistema métrico decimal foi substituído pelo SI em 1960; o Brasil adotou o SI em 1962, e a Resolução CONMETRO nº 12 de 1988 tornou o uso obrigatório [0711bd75, p. 1]. As grandezas de base e suas unidades são: comprimento (m), massa (kg), tempo (s), corrente elétrica (A), temperatura termodinâmica (K; 1/273,16 do ponto triplo da água), quantidade de matéria (mol) e intensidade luminosa (cd) [0711bd75, p. 2]. Unidades derivadas: velocidade (m s⁻¹), força (N = kg m s⁻²), pressão (Pa = N m⁻²), energia (J = N m), potência (W = J s⁻¹) [0711bd75, p. 2]. Prefixos de 10³ (quilo) a 10⁻³ (mili), e de 10⁶ (mega) a 10⁻⁶ (micro), entre outros [0711bd75, p. 2].

### Termodinâmica de gases (capítulo 2, leitura parcial)

O gás ideal segue pV = nRT, com R = 8,314 J mol⁻¹ K⁻¹ [49c572ea, p. 2]. Os gases da atmosfera (N₂, O₂, H₂O, CO₂) se comportam como ideais até cerca de 20 atm (20·10⁵ Pa) [49c572ea, p. 2]. Leis de Boyle (P·V constante a T constante), de Gay-Lussac (V/T constante a P constante) e de Avogadro (V proporcional a n) [49c572ea, p. 2].

Gás do ar atmosférico (80% N₂, 20% O₂ em mol): massa de 1 mol de ar = 0,0288 kg; densidade ρ_ar ≈ 1,15 kg m⁻³; volume específico v_ar ≈ 0,87 m³ kg⁻¹ nas condições de 10⁵ Pa e 300 K [49c572ea, p. 2–3].

Trabalho termodinâmico: W = −P_ex·ΔV, com sinal negativo na expansão (o sistema perde energia) e positivo na compressão [49c572ea, p. 3]. Na expansão reversível isotérmica, W = −nRT ln(V₂/V₁) [49c572ea, p. 6]. O processo é reversível apenas no limite de infinitas etapas infinitamente lentas [49c572ea, p. 6].

Energia interna: ΔE_tot = ΔU quando as energias cinética e potencial não variam e não há reações químicas ou nucleares; então ΔU = ΔE_térmica [49c572ea, p. 6]. Transferências de energia são trabalho (W) e calor (Q), este por radiação, condução e convecção; a convecção só ocorre em sistema aberto de fluidos [49c572ea, p. 6].

### Radiação térmica (capítulo 3, leitura parcial)

Todos os corpos acima de 0 K emitem radiação térmica; quanto maior a temperatura, maior a emissão [ae5a7d43, p. 1–3]. Pelo modelo de Bohr, um fóton é emitido quando um elétron salta de órbita mais externa para mais interna; a excitação pode vir de incidência de fóton, de elétron ou de energia térmica de vibração [ae5a7d43, p. 1–2]. Sólidos, líquidos e gases condensados emitem espectro contínuo; gases rarefeitos emitem em linhas [ae5a7d43, p. 2–3].

Distribuição de Boltzmann para a energia das moléculas; a energia média satisfaz E = kT ln 2 [ae5a7d43, p. 2–3]. A constante de Boltzmann vale 1,38·10⁻²³ J K⁻¹ [ae5a7d43, p. 2].

Lei de Planck para a emitância espectral (equação 3.4) [ae5a7d43, p. 3]. Lei de Wien: λ_max = ω/T, com ω = 2,9·10⁻³ m K [ae5a7d43, p. 4]. Lei de Stefan-Boltzmann: q = σT⁴, com σ = 5,67·10⁻⁸ W m⁻² K⁻⁴ [ae5a7d43, p. 4].

Emissividade espectral ε_λ = E_λ/E_λ,Planck; a emissividade média para o espectro inteiro, ε = q/(σT⁴), depende da temperatura do corpo, ao contrário de ε_λ, que depende só da superfície [ae5a7d43, p. 5–6]. Para o Sol (5800 K) e a Terra (288 K), os máximos de emissão estão em cerca de 500 nm e 10 µm; a emissão total é de cerca de 64 MW m⁻² (Sol) e 390 W m⁻² (Terra) [ae5a7d43, p. 4–5].

Reflexividade r, absortividade a e transmissividade t somam 1 (r + a + t = 1) [ae5a7d43, p. 7]. Valores médios na luz visível [ae5a7d43, p. 7]:
- vidro: r = 0,08; a = 0,02; t = 0,9
- espelho ou parede branca: r = 0,9; a = 0,1; t = 0
- parede escura: r = 0,4; a = 0,6; t = 0

## Números, tabelas e recomendações

Constantes e faixas do balanço de energia de uma folha (valor médio entre parênteses onde indicado) [6866fc8d, p. 4, Tabela 1]:

| Parâmetro | Símbolo | Faixa / valor | Unidade |
|---|---|---|---|
| Stefan-Boltzmann | σ | 5,67·10⁻⁸ | W m⁻² K⁻⁴ |
| Calor latente de evaporação | L_v | 2,450·10⁶ | J kg⁻¹ |
| Condutividade térmica do ar | K_ar | 0,0259 | W m⁻¹ K⁻¹ |
| Absortividade ondas curtas | a_c = ε_c | 0,4–0,6 (0,5) | – |
| Absortividade ondas longas | a_l = ε_l | 0,96 | – |
| Fator de formato da folha | k_f | 0,004–0,006 (0,004) | m s^−0,5 |
| Temperatura do ar | T_a | 5–35 (25) | °C |
| Velocidade do vento | v | baixo 0,2 – médio 1,0 – alto 4,0 | m s⁻¹ |
| Radiação total | S | 200 – 500 – 800 | W m⁻² |
| Ângulo foliar | i | 0 – 45 – 90 | ° |
| Largura da folha | w | 0,03 – 0,1 – 0,5 | m |
| Transpiração por área foliar | T | 1 – 3 – 5 | mm d⁻¹ |

No original, as faixas de Sd e Si aparecem como "90 a 10% do S" e "10 a 90% do S"; a ordem exata não está clara no texto, mas as duas somam 100% de S [6866fc8d, p. 4]. Na roteirização do balanço, a sensibilidade é definida como χ = ΔT_f/Δparâmetro [6866fc8d, p. 5].

Valores de referência do solo [b310a299, p. 1–6]: densidade de sólidos 2650 kg m⁻³ (padrão, MO normal); densidade da água 1000 kg m⁻³; densidade do ar do solo 1,3 kg m⁻³; limite micro/macro em 0,6 m de ascensão (~25 µm de raio); ascensão h = 1/(68 125·r) m com r em m.

Valores de referência dos gases [49c572ea, p. 2–3]: R = 8,314 J mol⁻¹ K⁻¹; ar atmosférico 1,15 kg m⁻³ a 10⁵ Pa e 300 K.

## Fórmulas e métodos

- Tensão superficial: σ = F/L (N m⁻¹) [5b83da1e, p. 4].
- Laplace: p = σ(1/R1 + 1/R2) (sinclástica); p = σ(1/R1 − 1/R2) (anticlástica); p = 2σ/R (esfera) [5b83da1e, p. 5–7].
- Kelvin/capilaridade: h = 2σ cos α/(ρ_a g r) [5b83da1e, p. 10]. Com água em vidro (α = 0), h = 1,4678·10⁻⁵/r m (r em m) [b310a299, p. 5].
- Umidade: U = m_a/m_s; θ = V_a/V; θ = ρ·U/ρ_a; α = 1 − ρ/ρ_s; β = α − θ [5b83da1e, p. 12–14]; [b310a299, p. 2–4].
- Macroporosidade: α_ma = α − α_mi, com α_mi = θ_0,6 [b310a299, p. 6].
- Balanço de energia da folha: q_d + q_i + q_r = q_e + q_c + q_l [6866fc8d, p. 3]. Newton-Raphson com F(T_f) (eq. 13) e dF/dT_f (eq. 14), que o original imprime como −8σε_l T_f³ − K_ar/d_cl [6866fc8d, p. 3–4]. Passo: T_f,n+1 = T_f,n − F(T_f,n)/(dF/dT_f)|n [6866fc8d, p. 4].
- Gás ideal: pV = nRT; volume de 1 mol a 10⁵ Pa e 300 K = 0,025 m³ = 25 L [49c572ea, p. 2].
- Trabalho: W = −P_ex·ΔV; reversível isotérmico W = −nRT ln(V₂/V₁) [49c572ea, p. 3, p. 6].
- Conversões de unidades pela regra da cadeia (multiplicar por razões iguais a 1: 1 km/1000 m; 3600 s/1 h) [0711bd75, p. 2–3].

## Questões de prova e exercícios

Exercícios de unidades (cap. 1, com respostas no original) [0711bd75, p. 3]: 1 km em mícrons (1·10⁹ µm); 1 milha náutica = 1851,8 m; 20 nós = 10,3 m s⁻¹; 80 km h⁻¹ = 22,22 m s⁻¹; 40 bushels/acre de soja = 2,69 t ha⁻¹ (com 1 acre = 4047 m², 1 bushel = 0,0272 t); chuva de 18 mm = 180 000 L ha⁻¹; 1 cal cm⁻² min⁻¹ = 696,7 J m⁻² s⁻¹; 1 cv = 735,5 W; 9810 dinas = 0,01 kgf; 7814 N = 796,53 kgf; 3000 L h⁻¹ = 8,33·10⁻⁴ m³ s⁻¹.

Exemplos resolvidos de gás (cap. 2): volume de 1 mol a 10⁵ Pa e 27 °C (25 L); densidade do ar nessas condições (1,15 kg m⁻³) [49c572ea, p. 2–3].

Questões do roteiro de balanço de energia da folha [6866fc8d, p. 5]: demonstrar que k_f tem unidade m s^−0,5 (eq. 9); demonstrar a eq. 10; de que formas uma planta controla a temperatura de suas folhas; diferenças entre folhas de uma mesma planta e seu efeito na temperatura; mudanças nos componentes do balanço entre o dia e a noite; discutir o volume de controle formado pela folha e o ar em volta. O roteiro pede ainda um estudo de sensibilidade com três valores (baixo, médio, alto) de um parâmetro da Tabela 1 e um gráfico de T_f versus o parâmetro.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 5b83da1e | Agua_no_Solo_2014.pdf | capítulo de Libardi sobre retenção e quantificação da água no solo | parcial (até a linha 659 de 4769; até a p. 13) |
| 6866fc8d | Balanco_de_energia_de_uma_folha.pdf | roteiro de prática sobre balanço de energia de uma folha (Quirijn) | integral |
| b310a299 | Calculo_de_alguns_parametros_fisicos_do_solo.pdf | cálculo de índices gravimétricos, densimétricos e volumétricos (Quirijn) | integral |
| 0711bd75 | Cap1.pdf | medidas físicas, grandezas e unidades (SI), com exercícios | integral |
| 49c572ea | Cap2.pdf | termodinâmica de sistemas gasosos | parcial (até a linha 705 de 1890; termina no início da seção 2.7) |
| ae5a7d43 | Cap3.pdf | radiação térmica, leis de Planck, Wien e Stefan-Boltzmann | parcial (até a linha 773 de 1040; termina na seção 3.7) |

## Termos de busca

física do ambiente agrícola; água no solo; retenção de água; curva de retenção; capilaridade; tensão superficial; equação de Laplace; equação de Kelvin; ascensão capilar; potencial matricial; umidade gravimétrica; umidade volumétrica; porosidade de aeração; densidade do solo; densidade de partículas; macroporos; microporos; balanço de energia da folha; temperatura da folha; Newton-Raphson; Stefan-Boltzmann; lei de Planck; lei de Wien; emissividade; absortividade; transmissividade; radiação térmica; sistema internacional de unidades; gás ideal; trabalho termodinâmico; primeira lei da termodinâmica; transpiração; resistência convectiva.

{% endraw %}

[← disciplinas](./) · [painel](../)
