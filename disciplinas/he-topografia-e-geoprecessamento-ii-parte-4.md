---
layout: default
title: "Topografia e Geoprecessamento II: resumo do acervo (parte 4 de 4)"
description: "Pasta de origem: ESALQ/Topografia e Geoprecessamento II · 9 documentos neste resumo · período do material: 2001 (sensores), 2010 (norma INCRA), 2013…"
---

# Topografia e Geoprecessamento II: resumo do acervo (parte 4 de 4)

{% raw %}

Pasta de origem: `ESALQ/Topografia e Geoprecessamento II` · 9 documentos neste resumo · período do material: 2001 (sensores), 2010 (norma INCRA), 2013 (programa da disciplina); arquivos modificados em 2014

## Visão geral

A pasta reúne a parte final da disciplina de Topografia e Geoprocessamento II (LEB 450, Departamento de Engenharia de Biossistemas, ESALQ). O programa de 2013 indica a disciplina como um curso de geoprocessamento em ciências agrárias, com aulas teóricas e práticas, sobre cartografia, GNSS, modelo numérico de terreno, georreferenciamento de imóveis rurais, fotogrametria, sensoriamento remoto e SIG. O professor responsável indicado no programa é Rubens Angulo Filho.

O material é de tipos diferentes: duas apostilas de cartografia (IBGE e a norma técnica do INCRA para georreferenciamento de imóveis rurais), uma apostila de princípios de sensoriamento remoto em slides, um texto do INPE sobre sistemas sensores (Mauricio Alves Moreira, 2001), o programa da disciplina e quatro tutoriais curtos do software SPRING. Os temas mais bem cobertos são escala e projeções cartográficas, vértices de imóveis rurais e os tipos de sensores e resoluções. O processamento de imagens e o SIG aparecem só nos tutoriais e no programa. Fotogrametria e MNT aparecem no programa, sem apostila específica nesta parte.

## Conteúdo por tema

### Tipos de representação cartográfica

Globo é a representação de aspectos de um planeta sobre superfície esférica, em escala pequena, com finalidade cultural e ilustrativa. Mapa é a representação plana, normalmente em escala pequena, de uma área delimitada por acidentes naturais ou político-administrativos, para usos temáticos, culturais ou ilustrativos [cb370d41, p. 2-3]. Carta é a representação plana em escala média ou grande, dividida em folhas articuladas por linhas convencionais (paralelos e meridianos), para avaliar direções, distâncias e localização com precisão compatível com a escala [cb370d41, p. 2-3]. Planta é a carta de área restrita, em que a escala pode ser considerada constante [cb370d41, p. 3].

Representações por imagem: mosaico controlado (fotos corrigidas, montadas sobre pontos de controle, alta precisão), não controlado (ajuste de detalhes entre fotos adjacentes, sem precisão) e semicontrolado (combinação dos dois). Fotocarta é um mosaico controlado com tratamento cartográfico planimétrico. Ortofotocarta é uma ortofotografia (projeção ortogonal) complementada por símbolos e georreferenciada. Ortofotomapa é o conjunto de ortofotocartas adjacentes. Fotoíndice é a montagem de fotos em escala reduzida, de 3 a 4 vezes menor que a escala de voo, insumo para controle de qualidade de aerolevantamentos. Carta imagem é a imagem referenciada por pontos de coordenadas conhecidas, com reticulado de projeção [cb370d41, p. 3-4].

### Escala

Escala é a relação entre as dimensões de linhas do desenho e as suas homólogas no terreno: E = d/D, em que d é a distância gráfica e D a distância real. Na cartografia usa-se escala de redução, com d < D. A escala numérica tem numerador unitário, e os denominadores mais comuns são múltiplos de 10. Uma escala é maior quanto menor for o denominador: 1:50.000 é maior que 1:100.000 [cb370d41, p. 5-7].

A precisão gráfica é o menor comprimento representável em desenho, 0,2 mm (1/5 de milímetro). O erro tolerável no terreno cresce na razão direta do denominador da escala. Acidentes menores que o erro tolerável não são representados, e entram os símbolos cartográficos de dimensão fixa. Exemplo do texto: para representar acidentes de 10 m, a escala deve ser igual ou maior que 1:50.000, porque 0,2 mm × 50.000 = 10 m [cb370d41, p. 7-8].

A escala gráfica é a representação de distâncias do terreno sobre uma reta graduada, com talão à esquerda do zero. A escala de área é o quadrado do denominador: em 1:N, a área fica reduzida N² vezes [cb370d41, p. 8-9]. Mudança de escala pode ser feita por quadriculado, triângulos semelhantes, pantógrafo, câmara fotocartográfica ou digitalmente; o texto recomenda os métodos fotocartográfico e digital por serem os mais precisos, e lembra que a redução grande pode causar coalescência de linhas [cb370d41, p. 9].

### Projeções e sistemas de coordenadas

O problema básico é representar uma superfície curva em um plano. Toda projeção deforma; o texto cita as três propriedades desejáveis: conformidade (forma das áreas), equivalência (áreas) e equidistância (distâncias). Nenhuma projeção reúne as três, e a escolha depende da finalidade da carta [cb370d41, p. 10-11]. O modelo de referência é o elipsoide de revolução ou a esfera; o geoide é a superfície de referência para contagem de altitudes [cb370d41, p. 11-12].

Coordenadas: latitude e longitude geográficas (sobre a esfera, a latitude vai de 0° a 90° N ou S, e a longitude de 0° a 180° E ou W de Greenwich); latitude e longitude geodésicas (ângulo com a normal ao elipsoide) [cb370d41, p. 12-14]. Altitude h é contada a partir do geoide; altitude geométrica H, a partir do elipsoide [cb370d41, p. 12]. Classificação das projeções quanto ao método: geométricas (projeção a partir de um centro perspectivo) e analíticas (formulação matemática para condições previamente fixadas, a maior parte das existentes); quanto à superfície de projeção: planas (polar, equatorial, oblíqua), cônicas e cilíndricas [cb370d41, p. 15].

### Georreferenciamento de imóveis rurais: vértices (INCRA)

A norma técnica do INCRA, 2ª edição (fevereiro de 2010), aplica a Lei 10.267/2001 e o Decreto 4.449/2002. Estabelece os preceitos técnicos de agrimensura para caracterizar e georreferenciar imóveis rurais e certificá-los junto ao INCRA [546bcb71, p. 1, 12]. Em caso de divergência com outras normas, prevalece a norma, exceto leis e decretos federais [546bcb71, p. 9]. O documento cita, entre os marcos legais, a Resolução IBGE/PR nº 01/2005, que institui o SIRGAS2000 e define a transformação para o SAD69 [546bcb71, p. 10].

Vértice é todo ponto em que a linha limítrofe do imóvel muda de direção ou cruza outra linha limítrofe ou servidão de passagem [546bcb71, p. 13]. Os tipos são:
- Tipo M (ocupado e materializado): coordenadas obtidas por ocupação física, obrigatoriamente materializadas; todo marco testemunho que constitui perímetro é vértice M [546bcb71, p. 13-14].
- Tipo P (ocupado, não materializado): na divisa, ao longo de acidentes como cursos d'água, estradas, ferrovias, linhas de transmissão, oleodutos e gasodutos; deve ser codificado. Se estiver no início ou no fim do caminhamento, vira tipo M [546bcb71, p. 14].
- Tipo V (virtual, não ocupado nem materializado): determinado por interseção de direções (analítico), extraído de base cartográfica (item 5.10) ou projetado a partir das informações das matrículas (azimutes e distâncias) [546bcb71, p. 14-15].
- Tipo O: obtido analiticamente por projeção de linhas paralelas ao eixo levantado, onde a ocupação é difícil ou inviável, como em estradas sinuosas e faixas de domínio [546bcb71, p. 16].

O texto lido termina no item 1.3 (codificação de vértices). O sumário indica os capítulos seguintes, que não foram lidos: identificação de limites, padrões de precisão (capítulo 2), levantamento por métodos clássicos e GNSS (capítulo 5, com classes de vértices C1 a C7), processamento, apresentação e documentação requerida (planta, memorial descritivo, ART). Os números desses capítulos não constam deste resumo.

### Princípios de sensoriamento remoto

Sensoriamento remoto é a obtenção de informações sobre alvos sem contato físico, pela detecção, registro e análise do fluxo de energia radiante refletido ou emitido por eles [aacb7c3d, slides 3-4]. As fases são aquisição (detecção e registro) e análise (tratamento e interpretação) [aacb7c3d, slide 15].

Interações da radiação com a atmosfera: absorção seletiva (por exemplo, ozônio no visível), que define as janelas atmosféricas; e espalhamento. O espalhamento molecular (Rayleigh) ocorre quando o comprimento de onda é maior que o diâmetro da partícula, com intensidade proporcional a 1/λ⁴. O espalhamento de Mie ocorre quando λ é da ordem de d, com proporção a 1/λ² ou 1/λ. O espalhamento não seletivo ocorre quando λ é muito menor que d, e todos os comprimentos de onda são espalhados igualmente [aacb7c3d, slide 24]. Na superfície, o processo mais importante é a reflexão: especular (superfície lisa) ou difusa (superfície rugosa), dependendo do comprimento de onda, da rugosidade e do ângulo de incidência [aacb7c3d, slide 25].

Assinatura espectral é a intensidade relativa com que cada corpo reflete ou emite radiação em cada comprimento de onda [aacb7c3d, slides 20-21].

Sistemas sensores: quanto à fonte, passivos (Sol, radioatividade) e ativos (radar, laser). Têm três partes básicas: subsistema óptico (define a resolução espacial e a área coletora), detector e subsistema eletrônico (amplifica o sinal). A relação FOV/IFOV dá o número de elementos da imagem [aacb7c3d, slides 26-27].

Sensores orbitais citados no texto e seus parâmetros (valores como constam nos slides):
- Landsat MSS (Landsat 1 a 3): bandas 0,5-0,6; 0,6-0,7; 0,7-0,8 e 0,8-1,1 µm, resolução de 80 m; banda termal de 10,4-12,6 µm, 240 m [aacb7c3d, slide 30].
- Landsat TM (Landsat 4 e 5): sete bandas, 30 m; banda termal (6) de 10,4-12,5 µm, 120 m [aacb7c3d, slide 30].
- Landsat 7 ETM: bandas de 30 m, termal de 60 m, pancromática de 15 m [aacb7c3d, slide 31].
- SPOT HRV: bandas multiespectrais de 20 m e pancromática de 10 m [aacb7c3d, slide 31].
- IKONOS II (lançado em 1999): pancromática de 1 m, multiespectral de 4 m, faixa de 11 km, cobertura global em 14 dias, 11 bits, órbita sol-síncrona a 681 km [aacb7c3d, slides 46-48].
- CBERS (lançado em 14/10/1999): câmera CCD de 20 m (faixa de 113 km, revisita de 26 dias); WFI de 260 m (faixa de 890 km, revisita de 5 dias); IR-MSS de 80 m (160 m na termal), faixa de 120 km; altitude média de 778 km, ciclo de 26 dias [aacb7c3d, slides 51-53].
- QuickBird e EarlyBird: QuickBird com 0,82 m pancromática e 3,28 m multiespectral; EarlyBird com 3 m e 15 m [aacb7c3d, slides 54-55].
- Radares orbitais citados: RADARSAT e ERS (SAR) [aacb7c3d, slides 58-60].

Histórico (slides 16-18): fotografia aérea a partir de balões em 1860; primeiro uso militar em 1862; a foto-interpretação na Primeira Guerra; a fotogrametria no período entre guerras; o Sputnik em 1957; o ERTS-1 (Landsat 1), primeiro satélite não militar, em 1972 [aacb7c3d, slides 16-18].

### Sistemas sensores: classificação e resolução

Texto do INPE (Mauricio Alves Moreira, 2001). Sensor é o dispositivo que detecta e registra radiação eletromagnética em uma faixa do espectro e gera informação interpretável em forma de imagem, gráfico ou tabela. Um sistema sensor tem coletor (lente, espelho ou antena), registro (filme ou detector) e processador [sensores, p. 3-4].

Classificação: quanto à fonte (passivo ou ativo), quanto ao princípio (varredura ou não varredura) e quanto ao produto (fotográfico ou não fotográfico). Radiômetros são sensores não fotográficos que medem a radiância; podem ser de banda (valores numéricos em faixas largas, como o Exotech de 4 bandas entre 0,5 e 1,1 µm), espectrorradiômetros (curva de radiância, como o SPECTRON-SE590, com 255 valores entre 400 e 1100 nm) ou imageadores (produzem imagens por varredura) [sensores, p. 5-7].

Resolução espectral: quanto mais estreita a banda, melhor. O MSS opera em quatro bandas, com larguras de 100 nm nas bandas 4, 5 e 6 e de 300 nm na banda 7 [sensores, p. 8].

Resolução espacial: definida pelo IFOV (campo de visada instantâneo). O IFOV não é o tamanho do pixel. No MSS, o IFOV é de cerca de 79 m, e o pixel amostrado é de 56 m na direção transversal e 79 m na direção do movimento, reamostrado para 79 × 79 m. A quantização é de 6 bits (64 níveis) [sensores, p. 9]. Para sistemas aerotransportados, o IFOV varia de 1 a 2,5 mrad (1 a 2,5 m de resolução no solo a 1.000 m de altura). O MSS tem cerca de 0,083 mrad (79 m); o TM, 0,032 mrad (30 m). Quanto à precisão de área agrícola, a ordem é aerotransportados > TM > MSS [sensores, p. 11].

Resolução temporal: intervalo de revisita da órbita. O TM do Landsat-5 tem 16 dias; o NOAA tem 9 dias, mas com faixa larga, o que permite dados diários [sensores, p. 11].

Resolução radiométrica: sensibilidade à diferença de intensidade entre alvos (início no p. 11, leitura parcial).

### Programa da disciplina e avaliação

O programa de 2013 (LEB 450, 5 créditos, 2º semestre, turmas 5 e 6) tem aulas teóricas nas segundas e aulas práticas nas quartas e sextas. Conteúdo, em ordem: geoprocessamento em ciências agrárias; noções de cartografia e leitura de cartas topográficas; transformação de projeções; GNSS e GPS de navegação; modelagem numérica de terrenos (MNT) e irradiação altimétrica; georreferenciamento de imóveis rurais; fotogrametria, estereoscopia e fotointerpretação; sensoriamento remoto (conceitos, sensores, comportamento espectral, análise digital com classificação não supervisionada e supervisionada); SIG e modelagem cartográfica [programa, p. 1-3].

Avaliação: Média Final = T1 + T2 + Pr, aprovação acima de 5,0, em que T1 é a primeira prova teórica, T2 a segunda e Pr a média prática. A prova de reposição vale apenas para quem deixou de fazer uma prova [programa, p. 1]. Calendário do semestre de 2013: primeira prova teórica em 23/09; segunda prova teórica em 27/11 e 29/11 (o programa lista as duas datas); reposição em 02/12 [programa, p. 1]. Há também provas práticas (13/11 e 22/11) e apresentação de trabalhos com entrega de monografia escrita até 25/11 [programa, p. 3].

### Tutoriais SPRING e ferramentas

O SPRING é um SIG desenvolvido pelo INPE e pela Divisão de Processamento de Imagens (DPI), com processamento de imagens, análise espacial, MNT e consulta a bancos de dados espaciais. Foi feito para aplicações em agricultura, floresta, gestão ambiental e planejamento, e distribuído gratuitamente [89654396, p. único].

Passos dos tutoriais (os textos não trazem número de página):
- Google Earth para coletar coordenadas do centro da propriedade, em graus decimais para buscar imagens e em UTM para o registro [6cb93b48]; [afa65cca].
- Imagens gratuitas do INPE: Landsat, CBERS e ResourceSat. O tutorial usa CBERS 2B, sensor HRC, pixel de 2,7 m, monocromática [6cb93b48].
- Registro de imagem: transformação geométrica que relaciona linha e coluna da imagem com latitude e longitude, usada para integração de sensores, análise temporal, estereoscopia e mosaicos. Coletar pelo menos 4 pontos facilmente identificáveis, quanto mais melhor (vértices, cruzamentos de vicinais, construções) [afa65cca].
- Criação de projeto por recorte (quadrante) na propriedade, para acelerar o processamento [afa65cca].
- MNT a partir de SRTM (Shuttle Radar Topography Mission, voo do Endeavour na missão STS-99, fevereiro de 2000; pixel de 90 m; disponível pela Embrapa Monitoramento por Satélite): importar a SRTM, criar plano de informação, perímetro, curvas de nível, classes temáticas de declividade, recorte e cálculo de áreas [a87de9e9].

## Números, tabelas e recomendações

| Parâmetro | Valor | Condição | Fonte |
|---|---|---|---|
| Precisão gráfica | 0,2 mm | desenho em qualquer escala | [cb370d41, p. 7] |
| Escala mínima para acidentes de 10 m | 1:50.000 | 0,2 mm × 50.000 = 10 m | [cb370d41, p. 8] |
| Fotoíndice | 3 a 4 vezes menor que a escala de voo | controle de aerolevantamento | [cb370d41, p. 4] |
| IFOV MSS | 79 m (0,083 mrad) | Landsat 1 a 3 | [sensores, p. 9, 11] |
| IFOV TM | 30 m (0,032 mrad) | Landsat 4 e 5 | [sensores, p. 11] |
| IFOV aerotransportado | 1 a 2,5 mrad | altura de 1.000 m: 1 a 2,5 m no solo | [sensores, p. 11] |
| Quantização MSS | 6 bits (64 níveis) | sinal digital | [sensores, p. 9] |
| Revisita TM Landsat-5 | 16 dias | órbita do Landsat-5 | [sensores, p. 11] |
| Revisita NOAA | 9 dias | faixa larga, dados diários | [sensores, p. 11] |
| IKONOS | 1 m pan; 4 m MS; 11 km; 14 dias; 11 bits; 681 km | 1999 | [aacb7c3d, slides 46-48] |
| CBERS CCD | 20 m; 113 km; 26 dias | | [aacb7c3d, slides 52-53] |
| CBERS WFI | 260 m; 890 km; 5 dias | | [aacb7c3d, slide 52] |
| Landsat 7 ETM | 30 m; PAN 15 m; termal 60 m | | [aacb7c3d, slide 31] |
| SRTM | pixel 90 m | missão de fevereiro de 2000 | [a87de9e9] |
| Média de aprovação | > 5,0 | Média Final = T1 + T2 + Pr | [programa, p. 1] |

Recomendações da norma INCRA lidas: vértices tipo P devem ser codificados; os tipos M e P de início ou fim de caminhamento viram M [546bcb71, p. 14]. Quaisquer números de precisão dos capítulos 2 e 5 não foram lidos.

## Fórmulas e métodos

- Escala: E = d/D, com d a distância gráfica e D a distância real. Escala numérica 1:N, em que 1 cm na carta equivale a N cm no terreno. Exemplo do texto: 1:25.000, 1 cm = 250 m [cb370d41, p. 6].
- Erro tolerável: varia na razão direta do denominador da escala; erro gráfico de 0,2 mm multiplicado pelo denominador [cb370d41, p. 7-8].
- Escala de área: a área fica reduzida pelo quadrado do denominador [cb370d41, p. 9].
- Escala gráfica: medir a distância na carta com compasso, transportar para a escala gráfica e ler [cb370d41, p. 8].
- Espalhamento de Rayleigh: proporcional a 1/λ⁴, para λ maior que o diâmetro da partícula [aacb7c3d, slide 24].
- Número de elementos da imagem: FOV/IFOV [aacb7c3d, slide 27].
- Média final da disciplina: T1 + T2 + Pr > 5,0 [programa, p. 1].
- Procedimento de georreferenciamento de vértice por tipo: M (ocupação e materialização), P (ocupação sem materialização, codificada), V (analítico, de base cartográfica ou projetado), O (paralelo ao eixo levantado) [546bcb71, p. 13-16].
- Procedimento de registro de imagem no SPRING: coletar pelo menos 4 pontos na imagem e no Google Earth (UTM), registrar a imagem, importar e recortar o projeto [afa65cca].
- Procedimento de MNT: importar SRTM, criar perímetro, gerar curvas de nível, criar classes de declividade, gerar mapa de declividade, recortar e calcular áreas [a87de9e9].

## Questões de prova e exercícios

O acervo desta parte não traz provas, gabaritos nem listas de exercícios resolvidos. O programa indica o formato das avaliações: duas provas teóricas, uma prova de reposição, média prática e provas práticas no laboratório, com apresentação de trabalho e monografia escrita. O conteúdo que o programa indica como cobrado está em "Programa da disciplina e avaliação".

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| cb370d41 | nocoes cartografia IBGE.pdf | apostila de noções de cartografia (escala, projeções, representação) | parcial (até a linha 388 de 2867; cobre os capítulos I a III até a classificação das projeções) |
| 546bcb71 | norma_tecnica_georreferenciamento.pdf | norma técnica do INCRA para georreferenciamento de imóveis rurais, 2ª ed. 2010 | parcial (até a linha 466 de 2878; sumário, pré-requisitos e capítulo 1, vértices) |
| aacb7c3d | Principio_de_Sensoriamento_Remoto.pdf | slides de princípios de sensoriamento remoto (energia, atmosfera, sensores, histórico) | integral; 7 páginas sem texto (figuras) |
| 177cf72b | Progr_LEB450_2013.pdf | programa, calendário e critério de média da disciplina em 2013 | integral |
| 187c759b | sensores.pdf | texto do INPE sobre sistemas sensores (Mauricio Alves Moreira, 2001) | parcial (até a linha 312 de 619; até resolução radiométrica, p. 11) |
| 89654396 | Tutorial_Spring_1_Baixando_o_Spring.doc | tutorial: o SPRING e o download | integral |
| 6cb93b48 | Tutorial_Spring_2_Ex_Faz_Areao_ESALQ_no_Google_e_Buscar_Imagem_no_INPE.doc | tutorial: coordenadas no Google Earth e busca de imagem no INPE | integral |
| afa65cca | Tutorial_Spring_3_Ex_Faz_Areao_ESALQ_Processar_Imagem_no_SPRING.doc | tutorial: registro de imagem no SPRING | integral |
| a87de9e9 | Tutorial_Spring_4_Ex_Faz_Areao_ESALQ_Processar_MNT_no_SPRING (1).doc | tutorial: SRTM e MNT no SPRING | integral |

Observação: os quatro tutoriais de SPRING são de texto curto; as figuras (capturas de tela) não estão no texto extraído.

## Termos de busca

escala cartográfica; escala numérica; escala gráfica; precisão gráfica; mudança de escala; mapa carta planta; ortofotocarta; ortofotomapa; fotoíndice; mosaico controlado; projeções cartográficas; elipsoide geoide; latitude longitude geodésica; altitude geométrica; georreferenciamento de imóveis rurais; vértice marco tipo M P V O; INCRA norma técnica; sensoriamento remoto; espectro eletromagnético; janelas atmosféricas; espalhamento Rayleigh Mie; assinatura espectral; resolução espacial espectral radiométrica temporal; IFOV; Landsat MSS TM ETM; CBERS; IKONOS; QuickBird; SPOT HRV; radar SAR RADARSAT ERS; SRTM modelo numérico de terreno; SPRING INPE; registro de imagem; Google Earth coordenadas; declividade curvas de nível

{% endraw %}

[← disciplinas](./) · [painel](../)
