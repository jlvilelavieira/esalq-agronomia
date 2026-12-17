---
layout: default
title: "Topografia e Geoprocessamento II: resumo do acervo (parte 2 de 4)"
description: "Pasta de origem: ESALQ/Topografia e Geoprecessamento II · 6 documentos neste resumo · período do material: 2000 a 2005 (datas citadas nos textos; arquivos…"
---

# Topografia e Geoprocessamento II: resumo do acervo (parte 2 de 4)

{% raw %}

Pasta de origem: `ESALQ/Topografia e Geoprecessamento II` · 6 documentos neste resumo · período do material: 2000 a 2005 (datas citadas nos textos; arquivos modificados em 2013-2014)

## Visão geral

A disciplina LER 450 (Topografia e Geoprocessamento II), com o professor Rubens Angulo Filho como autor dos materiais de aula, cobre a base geodésica e cartográfica do trabalho com mapas e imagens: forma da Terra, superfícies de referência, sistemas de coordenadas, projeções, fotogrametria aérea, georreferenciamento de imóveis rurais e posicionamento por satélite (GPS/GNSS). Esta parte 2 reúne o material de cartografia, fotogrametria, georreferenciamento e GNSS, além de um tutorial do software Idrisi32 e uma tabela de cores.

Os temas mais bem cobertos são geodésia básica (geóide, elipsóide, datum), projeções e o georreferenciamento de imóveis rurais segundo as normas do INCRA. Fotogrametria e GNSS aparecem com conceitos e fórmulas. O tutorial Idrisi32 aparece só de passagem, com a introdução e o início da Parte 1 (leitura parcial, ver tabela).

## Conteúdo por tema

### Cartografia: conceito e tipos de representação

A Cartografia foi definida em 1966 pela Associação Cartográfica Internacional e ratificada pela UNESCO como o conjunto de estudos e operações científicas, técnicas e artísticas que, a partir de observações diretas ou da análise de documentação, se voltam à elaboração de mapas, cartas e outras formas de representação [9ada20d3, p. 2].

Distinções do material:
- Globo: representação sobre superfície esférica, em escala pequena, com finalidade cultural e ilustrativa [9ada20d3, p. 9].
- Mapa: representação no plano, normalmente em escala pequena, de uma área delimitada por elementos físicos ou político-administrativos [9ada20d3, p. 9].
- Carta: representação no plano, em escala média ou grande, subdividida em folhas delimitadas por paralelos e meridianos, com precisão compatível com a escala [9ada20d3, p. 10].
- Planta: carta de área tão restrita que a curvatura da Terra não precisa ser considerada, e a escala é tratada como constante [9ada20d3, p. 10].

Escala é a razão entre a distância medida no mapa e a distância real no terreno, adimensional. Escala 1:10.000 significa que uma unidade no mapa equivale a 10.000 unidades no terreno. Quanto maior o denominador, menor a escala, menor o detalhe e maior a área representada [9ada20d3, p. 11]. A escala pode ser numérica ou gráfica; a gráfica é uma régua graduada, com uma parte fracionária chamada talão [9ada20d3, p. 12].

### Forma da Terra: geóide e elipsóide

O geóide é a superfície de mesmo potencial gravitacional que mais se aproxima do nível médio do mar global. Depende da densidade da Terra, é ondulado, e o nivelamento geométrico tradicional é referenciado a ele [9ada20d3, p. 5 e p. 6]. Como modelo matemático, usa-se o elipsóide de revolução, obtido girando uma elipse em torno do eixo menor; cada país adotou um elipsóide que melhor se ajusta ao geóide na sua região [9ada20d3, p. 4].

Altitudes: a altitude ortométrica H é medida a partir do geóide, e é a usada na topografia tradicional. A altitude elipsoidal h é medida a partir do elipsóide. A figura de referência mostra a ondulação geoidal N entre as duas superfícies [9ada20d3, p. 5 e p. 23].

Elementos da elipse: a = semi-eixo maior; b = semi-eixo menor; f = (a − b)/a (achatamento). Os parâmetros mais usados são a e 1/f [9ada20d3, p. 7].

### Datum e sistemas geodésicos

Sistema geodésico de referência: um elipsóide mais um conjunto de parâmetros que o amarram à superfície da Terra. Esse conjunto é o DATUM. Os vértices geodésicos são pontos de controle com coordenadas conhecidas, amarrados ao datum [9ada20d3, p. 26]. Um datum fica definido por 8 elementos: 3 de posição da rede, 3 de orientação e 2 de parâmetros do elipsóide [9ada20d3, p. 28].

Parâmetros citados:
- WGS 84: a = 6.378.137 m; f = 1/298,257223563 [9ada20d3, p. 29].
- SAD 69: a = 6.378.160 m; f = 1/298,25 [9ada20d3, p. 30].
- SIRGAS 2000 (sistema geodésico brasileiro oficial): elipsóide GRS80, compatível com o WGS 84 [9ada20d3, p. 26 e p. 27].

Um mesmo ponto tem coordenadas diferentes conforme o datum [9ada20d3, p. 31]. Para a transformação SAD 69 → WGS 84 (IBGE) o material traz TX = −66,87 m; TY = 4,37 m; TZ = −38,52 m [9ada20d3, p. 32]. As diferenças de coordenadas de um mesmo elemento cartográfico nos dois referenciais são ilustradas nas páginas 33 e 34; o slide 34 traz um rótulo "65 m" sem contexto legível [9ada20d3, p. 33 e p. 34].

### Sistemas de coordenadas

- Geográficas (esfera): latitude e longitude em graus. Longitude de 0° a ±180°, positiva a leste do meridiano de Greenwich. Latitude de 0° a ±90°, positiva no hemisfério norte [9ada20d3, p. 18 a p. 23].
- Geodésicas (elipsóide): mesma lógica angular, referida ao elipsóide. A altitude elipsoidal não deve ser confundida com a ortométrica [9ada20d3, p. 23 e p. 25].
- Cartesianas ou planas (x, y) e topográficas locais (plano): origem normalmente (0,0) [9ada20d3, p. 15 e p. 24].

### Projeções cartográficas

Projeção é o processo que relaciona pontos do modelo da Terra com o plano: escolhe-se um modelo (esfera ou elipsóide), projetam-se os elementos e relacionam-se os pontos com escala e sistema de coordenadas [9ada20d3, p. 38].

Classificação dada no material:
- Quanto ao método: geométrica (projeção a partir de um centro perspectivo) ou analítica (formulação matemática para atender condições definidas; é a maior parte das projeções existentes) [9ada20d3, p. 39].
- Quanto à superfície de projeção: plana (polar, equatorial ou oblíqua), cônica (normal, transversal ou oblíqua), cilíndrica (equatorial, transversal ou oblíqua) e polissuperficial (plano-poliédrica, cone-policônica, cilindro-policilíndrica) [9ada20d3, p. 40].
- Quanto às propriedades, que são básicas e mutuamente exclusivas: equidistante (sem deformação linear em algumas linhas), conforme (preserva ângulos e não deforma pequenas regiões), equivalente (preserva áreas) e afilática (não preserva nenhuma das três) [9ada20d3, p. 41].
- Quanto ao contato entre superfícies: tangente (plano em um ponto; cone e cilindro em uma linha) ou secante (plano em uma linha; cone em duas linhas desiguais; cilindro em duas linhas iguais) [9ada20d3, p. 42].

### Fotogrametria aérea

Fotogrametria é a arte, ciência e tecnologia de obter informações confiáveis de objetos e do meio a partir de imagens fotográficas e de outras formas de energia radiante. Divide-se em métrica e interpretativa, e em terrestre e aérea (aerofotogrametria) [7757d02d, p. 2]. Na aerofotogrametria, a câmera tem o eixo óptico próximo da vertical [7757d02d, p. 3].

Câmeras métricas, pela abertura angular: pequena angular (< 50°; uso militar, voos altos, áreas urbanas); angular normal (50° a 75°; cartografia, boa precisão planimétrica); grande angular (75° a 100°; cartografia, escalas grandes); super grande angular (> 100°; área cerca de o dobro da angular normal) [7757d02d, p. 8].

Filmes: pancromático preto e branco (sensível ao visível; emulsão de haleto de prata com cristais de 0,1 a 1,0 µm); pancromático colorido; infravermelho (0,36 a 0,90 µm), em preto e branco ou falsa cor [7757d02d, p. 12 e p. 15]. Filtros de remoção de bruma (haze-cutting) absorvem o ultravioleta, ao qual a camada azul do filme colorido é sensível [7757d02d, p. 19]. Câmeras digitais usam sensor de estado sólido com milhões de fotossítios (photosites) [7757d02d, p. 21].

Geometria da foto vertical: a distância focal é fixa, mas a escala varia com a altitude do terreno. A projeção é cônica, com deslocamento radial que cresce com a altura do objeto e com a distância ao ponto principal [7757d02d, p. 24 e p. 25].

Plano de voo: faixas longitudinais na direção N-S (preferencial) ou E-W. Recobrimento longitudinal de 60% ± 5% e lateral de 10% a 30%. Especificações: área, escala desejada, distância focal e velocidade do avião [7757d02d, p. 32]. A execução de voos depende de licença do Ministério da Defesa, com informação da localização e do limite da área [7757d02d, p. 34].

Paralaxe: deslocamento aparente de um ponto causado pela mudança do ponto de observação entre fotos consecutivas. Quanto mais alto o ponto, maior a paralaxe [7757d02d, p. 39]. No princípio do ponto flutuante, duas marcas idênticas são colocadas sobre os pontos e, ao afastá-las ou aproximá-las no eixo X, mede-se a paralaxe pela estereoscopia [7757d02d, p. 41].

Estereoscopia: os olhos humanos estão separados em cerca de 65 mm [7757d02d, p. 51]. A menor distância percebida como profundidade é de cerca de 25,4 cm; a máxima, de cerca de 600 m [7757d02d, p. 52]. O estereoscópio de lente tem aumento de 1,25 a 4 X; o de espelhos usa dois espelhos inclinados a 45° [7757d02d, p. 53].

Restituição: é a transferência de informações dos fotogramas para uma carta ou planta. Começa pelo levantamento de pontos de apoio, de preferência ao nível do solo e facilmente identificáveis, feito por topografia ou GPS [7757d02d, p. 42 e p. 43]. As operações são: eliminar o deslocamento por relevo; compensar a escala de cada foto em relação à escala do mapa; corrigir a inclinação lateral e longitudinal; determinar a orientação real (rotação azimutal); ligar a área a um sistema de coordenadas [7757d02d, p. 46]. A restituição pode ser analógica (modelo óptico, por observação estereoscópica) ou analítica/digital, que usa imagens em pixels [7757d02d, p. 47 a p. 49].

### Georreferenciamento de imóveis rurais

A Lei 10.267/2001 criou o Sistema Público de Registro de Terras e o CNIR, gerido pelo INCRA e pela Receita Federal. O Decreto 4.449/2002 a regulamentou, alterado pelo Decreto 5.570/2005 [e44fc17d, p. 5 e p. 28]. O material traz "Lei 12.267/01" em um slide (p. 27), que parece erro de digitação de 10.267.

Georreferenciar é descrever o imóvel rural por memorial descritivo com as coordenadas dos vértices, referidas ao Sistema Geodésico Brasileiro, com precisão fixada pelo INCRA, assinado por profissional habilitado com ART [e44fc17d, p. 10]. Estão obrigados, em regra, todos os proprietários; também usufrutuários, nu-proprietários, posseiros, enfiteutas e foreiros [e44fc17d, p. 11]. Só podem executar o trabalho profissionais habilitados, com ART do CREA e credenciamento junto ao INCRA [e44fc17d, p. 12 e p. 13].

Prazos (IN INCRA 24/2005), para imóveis com transferência, desmembramento, parcelamento ou usucapião: área igual ou superior a 1.000 ha, desde a publicação da instrução; de 500 ha a menos de 1.000 ha, a partir de 20/11/2008; menos de 500 ha, a partir de 20/11/2011 [e44fc17d, p. 14]. Para atualização cadastral sem transferência, valem as mesmas faixas [e44fc17d, p. 15].

Documentação do profissional: relatório técnico, planta e memorial em três vias; arquivo digital georreferenciado em DWG, DGN ou DXF; dados brutos do GPS em formato nativo e RINEX; dados corrigidos; arquivos de campo da estação total; relatório da correção diferencial e do ajuste da poligonal; cadernetas e planilhas se houver teodolito óptico-mecânico; declaração dos confrontantes [e44fc17d, p. 16 a p. 18].

Certificação pelo INCRA: requerimento, relatório técnico, matrícula ou transcrição, planta e memorial assinados, ART e arquivos digitais. O INCRA verifica se a poligonal não sobrepõe outra e se o memorial atende à norma. A certidão e uma via da planta e do memorial são devolvidas [e44fc17d, p. 19 a p. 23]. Após a certificação, o proprietário deve registrar no Cartório de Registro de Imóveis em 30 dias, sob pena de perda de validade [e44fc17d, p. 26]. A averbação exige a certidão de não sobreposição, o CCIR, o ITR dos últimos cinco anos, o memorial e a declaração dos confinantes com firma reconhecida [e44fc17d, p. 24 e p. 25].

Custos: em regra, o proprietário. Há isenção para imóveis cuja soma das áreas não exceda quatro módulos fiscais, e para transmissão de domínio de área total até quatro módulos fiscais, se requerida no prazo [e44fc17d, p. 27].

Norma técnica (NTGIR): a precisão e a exatidão são independentes da técnica usada [e44fc17d, p. 31]. Um plano topográfico local não serve como referência para coordenadas, área, azimute e distância no georreferenciamento, porque o cadastro sofre redução ao elipsóide [e44fc17d, p. 33]. Os levantamentos são de controle ou cadastrais [e44fc17d, p. 34].

Tabela 1 (precisão planimétrica após ajustamento, 68,7%): P1 ± 100 mm; P2 ± 200 mm; P3 ± 500 mm. Finalidades listadas: controle A (apoio básico), controle B (apoio imediato), engenharia, altimetria, georreferenciamento e cadastrais. A associação de cada classe à finalidade não se lê bem no texto [ilegível] [e44fc17d, p. 35]. Tabela 2 (exatidão após ajustamento): P3 ± 500 mm para cadastrais e georreferenciamento [e44fc17d, p. 36].

### Sistema GNSS e GPS

GNSS é a junção de GPS, GLONASS e Galileo, para melhorar a geometria e a disponibilidade [69049fdf, p. 3]. O GPS americano (NAVSTAR) teve capacidade operacional inicial em 08/12/1993 (24 satélites) e total em 27/04/1997. A Disponibilidade Seletiva (SA) foi desligada em 02/05/2000 [69049fdf, p. 5 e p. 6].

Precisão: antes do desligamento da SA, o posicionamento absoluto com o código C/A dava precisão planimétrica melhor que 100 m e altimétrica de 140 m, 95% do tempo [69049fdf, p. 45]. O SPS dava 100 a 140 m; o PPS, 10 a 20 m, restrito a usuários autorizados [69049fdf, p. 10 e p. 11]. O desligamento da SA melhorou os resultados em 5 a 10 vezes [69049fdf, p. 10] ou em 10 vezes [69049fdf, p. 46]. Os dois valores aparecem no material.

Segmentos: espacial (24 a 25 satélites em 6 planos de 55°, órbita a cerca de 20.183 km, período de cerca de 12 horas) [69049fdf, p. 13]; de controle (estações monitoras, uma estação central MCS em Colorado Springs e antenas de transmissão) [69049fdf, p. 20 a p. 22]; de usuários [69049fdf, p. 12]. O slide 20 fala em 5 estações monitoras e o slide 22 lista 18; o material não resolve a contradição [ilegível].

Sinais: a frequência fundamental de 10,23 MHz gera L1 = 1575,42 MHz (λ ≈ 19 cm) e L2 = 1227,60 MHz (λ ≈ 24 cm) [69049fdf, p. 25]. O código C/A (1,023 MHz, λ ≈ 300 m) é só em L1. O código P (10,23 MHz, λ ≈ 30 m) é em L1 e L2, reservado a uso militar e autorizados [69049fdf, p. 26]. As mensagens de navegação trazem órbitas, correção ionosférica e de relógio [69049fdf, p. 28].

Medida: distância = velocidade da luz × tempo de percurso do sinal. Como o relógio do receptor não é sincronizado, a medida é uma pseudodistância [69049fdf, p. 30 e p. 31]. São 4 incógnitas (latitude, longitude, altitude e tempo), com 4 medidas; na prática 3 satélites dão dois pontos possíveis, e o quarto resolve o erro do relógio do receptor [69049fdf, p. 32 a p. 35].

DOP (diluição da precisão): fator que multiplica o ruído da medição. Menor DOP, posição mais precisa. Satélites próximos entre si geram PDOP ruim [69049fdf, p. 36 e p. 37]. PDOP é o DOP instantâneo da posição; RDOP mede a variação da geometria no período [69049fdf, p. 36].

Métodos: absoluto (um receptor; navegação ou levantamentos expeditos) [69049fdf, p. 45]. Relativo, com base de coordenadas conhecidas referidas ao WGS 84 ou ITRF, por pós-processamento ou tempo real, com estações de referência como a RBMC [69049fdf, p. 50 e p. 51]. DGPS, com correções transmitidas por uma estação de referência [69049fdf, p. 44].

Relativos, em detalhe:
- Estático: L1 ou L1/L2; 60 minutos recomendados; uma ocupação por arquivo; gravação a cada 15 s [69049fdf, p. 53].
- Estático rápido: L1/L2 com código P; ocupação de 5 a 20 minutos conforme o número de satélites; gravação a cada 5 ou 15 s [69049fdf, p. 54].
- Cinemático: L1 basta; sincronismo de 2 a 5 s; exige inicialização (obtenção de N) e pelo menos 4 satélites o tempo todo, ou reocupação de base conhecida [69049fdf, p. 55].

Multicaminhamento: o sinal refletido chega junto ao direto e causa erro [69049fdf, p. 56].

## Números, tabelas e recomendações

- Elipsóides: WGS 84, a = 6.378.137 m, 1/f = 298,257223563; SAD 69, a = 6.378.160 m, 1/f = 298,25 [9ada20d3, p. 29 e p. 30].
- Transformação SAD 69 → WGS 84 (IBGE): TX = −66,87 m; TY = 4,37 m; TZ = −38,52 m [9ada20d3, p. 32].
- Escala 1:10.000 como exemplo de razão de escala [9ada20d3, p. 11].
- Voo fotogramétrico: recobrimento longitudinal 60% ± 5%; lateral 10% a 30% [7757d02d, p. 32]. Exemplo de plano: área 20 km × 60 km, f = 152 mm, escala 1:20.000, formato 23 cm × 23 cm, velocidade 200 km/h [7757d02d, p. 38].
- Estereoscopia: olhos a 65 mm; profundidade percebida entre 25,4 cm e 600 m [7757d02d, p. 51 e p. 52].
- Infravermelho: 0,36 a 0,90 µm [7757d02d, p. 15].
- Georreferenciamento: precisão P1 ± 100 mm, P2 ± 200 mm, P3 ± 500 mm (68,7%) [e44fc17d, p. 35]. Prazos e isenção ver seção acima.
- GPS: SPS 100 a 140 m; PPS 10 a 20 m [69049fdf, p. 10 e p. 11]. L1 = 1575,42 MHz; L2 = 1227,60 MHz [69049fdf, p. 25]. Constelação de 24 a 25 satélites, órbita de cerca de 20.183 km [69049fdf, p. 13].
- Métodos GPS: estático 60 min (L1 ou L1/L2) [69049fdf, p. 53]; estático rápido 5 a 20 min (L1/L2 com código P) [69049fdf, p. 54]; cinemático com sincronismo de 2 a 5 s [69049fdf, p. 55].

## Fórmulas e métodos

- Elipse: f = (a − b)/a [9ada20d3, p. 7].
- Escala da foto: a escala de uma foto vertical varia com a altitude do terreno, pois a distância focal é fixa [7757d02d, p. 24].
- Deslocamento de imagem por relevo: d = r × h / (H − h), onde r é a distância radial da imagem ao ponto principal, h a altura do objeto e H a altura de voo [7757d02d, p. 59]. Exemplo com voo a 1500 m, terreno a 150 m e medidas de 1,10 cm (base) e 1,125 cm (topo), sem resposta no texto [7757d02d, p. 60].
- Pseudodistância: distância = velocidade da luz × tempo de percurso, com erro de relógio do receptor [69049fdf, p. 31].
- Pontos GPS: 4 medidas para resolver 4 incógnitas (latitude, longitude, altitude e tempo) [69049fdf, p. 32 e p. 35].
- Procedimento de restituição: pontos de apoio, eliminação do deslocamento por relevo, compensação de escala, correção de inclinação, orientação azimutal e amarração a um sistema de coordenadas [7757d02d, p. 42 a p. 46].

## Questões de prova e exercícios

Os materiais trazem exercícios, sem resposta no texto:
- Cartografia (georrimrur): esquematizar a folha SE 22-V-D-V em coordenadas geodésicas; azimute e distância entre dois pontos em UTM; altura de torre de 25 m medida em foto (1,20 cm e 1,225 cm) para achar a altura de voo [e44fc17d, p. 1].
- Fotogrametria: altura de voo para escala 1:6000 com f = 15,0 cm; escala com f = 30,0 cm a 4320,0 m [7757d02d, p. 26]. Área coberta por um par de fotos (f = 15,2 cm, voo a 5000 m, terreno a 500 m, formato 0,23 m, recobrimento 60%) e escala da carta obtida [e44fc17d, p. 3].
- GNSS: erro de posicionamento ao usar Córrego Alegre (Hayford) em vez de SAD 69, para os pontos M01 e M02 [69049fdf, p. 1].
- Temas recorrentes: escala, geóide versus elipsóide, datum, projeções e a diferença entre métodos GPS.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 6b3c8f93 | idrisi32_tutorial.pdf | tutorial do software Idrisi32 (Release 2, 2001); trata de interface, pastas de dados e módulos | parcial (até a linha 264 de 8.077; cobre introdução e início da Parte 1) |
| b113c42f | rgb.txt | tabela de paleta de cores RGB do Idrisi (índices 32 a 87, nomes de cores) | integral |
| 9ada20d3 | LER450Cartografia.pdf | noções de cartografia: geodésia, escala, sistemas de coordenadas, datum, projeções | parcial (até a linha 638 de 1.298) |
| 7757d02d | LER450fotogr.pdf | fotogrametria: câmeras, filmes, geometria, voo, paralaxe, restituição, estereoscopia | integral |
| e44fc17d | LER450georrimrur.pdf | georreferenciamento de imóveis rurais: lei, prazos, procedimentos, normas técnicas | parcial (até a linha 606 de 1.284) |
| 69049fdf | LER450GNSS_New.pdf | GNSS: GPS, segmentos, sinais, métodos de posicionamento, DOP | parcial (até a linha 734 de 2.624) |

Notas para revisão: o tutorial Idrisi32 foi lido só até a página 10, e o restante (238 páginas no original) não foi lido. Os documentos LER450Cartografia, LER450georrimrur e LER450GNSS_New têm mais linhas do que o trecho lido, conforme o limite de leitura definido para o lote. Vários slides estão sem texto ou com texto quebrado, por isso partes das tabelas aparecem como [ilegível]. Um erro de digitação ("Lei 12.267/01") e uma contradição sobre o número de estações de controle (5 ou 18) estão indicados nas seções acima.

## Termos de busca

geóide, elipsóide, datum, SAD 69, WGS 84, SIRGAS 2000, GRS80, coordenadas geográficas, geodésicas, UTM, projeção cartográfica, escala numérica, carta, planta, mapa, fotogrametria, aerofotogrametria, paralaxe, estereoscopia, restituição, recobrimento, georreferenciamento, imóvel rural, INCRA, NTGIR, GPS, GNSS, DOP, pseudodistância, RBMC, Idrisi

{% endraw %}

[← disciplinas](./) · [painel](../)
