---
layout: default
title: "Topografia e Geoprocessamento II: resumo do acervo (parte 3 de 4)"
description: "Pasta de origem: ESALQ/Topografia e Geoprecessamento II · 5 documentos neste resumo · período do material: 1958 a 2003 (datas citadas nos textos: 1958,…"
---

# Topografia e Geoprocessamento II: resumo do acervo (parte 3 de 4)

{% raw %}

Pasta de origem: `ESALQ/Topografia e Geoprecessamento II` · 5 documentos neste resumo · período do material: 1958 a 2003 (datas citadas nos textos: 1958, 1961, 1972 a 2003 para Landsat; norma INCRA de julho de 2001); arquivos modificados em 2014

## Visão geral

Esta parte reúne quatro temas da disciplina LER 450 (Topografia e Geoprocessamento II, materiais do professor Rubens Angulo Filho): modelagem numérica de terreno (MNT), princípios físicos do sensoriamento remoto, sistemas de informação geográfica (SIG) e as normas técnicas do INCRA para levantamentos topográficos. Os materiais são slides de aula e uma norma técnica oficial. Os temas mais bem cobertos são MNT (amostragem, interpolação, estruturas de dados) e sensoriamento remoto (radiação, assinatura espectral, resolução). SIG aparece com conceitos e tipos de dados. A norma do INCRA traz tabelas de acurácia planimétrica e altimétrica. Vários slides têm pouco texto, e as leituras foram limitadas pelo `ler_ate_linha` do lote.

Dois arquivos de sensoriamento remoto (SensRem e SensRem2) são versões do mesmo conteúdo, com numeração e número de páginas diferentes. Estão resumidos juntos, com a fonte de cada afirmação.

## Conteúdo por tema

### Modelo digital de terreno: conceito e usos

O termo DTM (Digital Terrain Model) foi introduzido em 1958 por Miller e La Flame (M.I.T.). Define-se como uma representação estatística da superfície do terreno, por um grande número de pontos com coordenadas X, Y, Z [5d151974, p. 4]. Outros nomes citados: DEM (USGS), DHM (Alemanha), DGM e NTM [5d151974, p. 5]. Um MNT é a representação matemática computacional da distribuição de um fenômeno espacial, como relevo, geologia, batimetria, meteorologia e dados geofísicos e geoquímicos [5d151974, p. 6].

Usos: armazenar altimetria para mapas topográficos; análises de corte e aterro para estradas e barragens; mapas de declividade e exposição para geomorfologia e erodibilidade; apresentação tridimensional [5d151974, p. 7]. A partir do modelo calculam-se volumes e áreas, perfis, seções transversais, imagens sombreadas ou em níveis de cinza, mapas de declividade e aspecto, fatiamentos e perspectivas [5d151974, p. 8].

Geração em duas etapas: amostragem (aquisição das amostras) e interpolação (geração do modelo) [5d151974, p. 8].

### Amostragem

A amostragem deve ser representativa em quantidade e posição. Superamostragem em região plana significa redundância; poucos pontos em relevo movimentado significam escassez [5d151974, p. 9]. Fontes comuns: arquivos digitais, bases topográficas com isolinhas e pontos notáveis de máximos e mínimos, levantamentos de campo com GPS e pares estereoscópicos de imagens de sensoriamento remoto [5d151974, p. 10].

Quanto à posição das amostras: regular (distribuição regular em x e y); semi-regular (regular em uma direção, como amostragem por perfis); irregular (sem regularidade em x ou y) [5d151974, p. 11 a p. 13]. A qualidade do produto depende da quantidade e da escolha dos pontos, mas mais pontos aumentam o esforço computacional [5d151974, p. 14].

Redução de amostras: a digitalização manual segue a isolinha com a cota; a digitalização por scanner gera uma matriz de pontos; a entrada de isolinhas costuma gerar pontos em excesso. O espaçamento ideal entre pontos de uma mesma isolinha é a distância média entre ela e as isolinhas vizinhas, o que gera triângulos mais equiláteros [5d151974, p. 15 e p. 16].

### Estruturas de dados

Os modelos locais mais usados são a grade regular (poliedro de faces retangulares, cujos vértices podem ser os próprios pontos amostrados) e a malha triangular, chamada TIN (triangular irregular network) [5d151974, p. 20]. Grade densa exige mais tempo de geração; grade grosseira perde informação [5d151974, p. 21]. A malha triangular preserva feições lineares como cristas e vales, por causa das arestas [5d151974, p. 25].

Comparação [5d151974, p. 41]: a grade regular estima os vértices a partir das amostras, tem estrutura de dados mais simples e as relações topológicas são explícitas; é mais usada em aplicações qualitativas e análises multiníveis em formato raster. A TIN usa vértices que pertencem ao conjunto de amostras, representa melhor superfícies com variações locais acentuadas, exige armazenar relações topológicas e é mais usada em aplicações quantitativas.

### Interpoladores para grade regular

- Vizinho mais próximo: uma amostra por ponto da grade. Usado quando se quer manter as cotas das amostras, sem valores intermediários [5d151974, p. 29].
- Média simples: média aritmética das cotas das amostras vizinhas [5d151974, p. 29].
- Média ponderada: média ponderada das cotas dos vizinhos. Na comparação ilustrada, aparece o inverso do quadrado da distância [5d151974, p. 29 e p. 30].
- Superfícies de tendência: interpoladores determinísticos globais, por ajuste polinomial com regressão múltipla entre atributo e coordenadas [5d151974, p. 32 e p. 33]. Têm simplicidade de cálculo, mas negligenciam a variação local e são sensíveis a outliers. São úteis para remover efeitos de primeira ordem [5d151974, p. 34]. Exemplo com taxa de alfabetização [5d151974, p. 35].

### Triangulação de Delaunay e restrições

A triangulação de Delaunay maximiza os ângulos mínimos de cada triângulo, evitando triângulos alongados [5d151974, p. 36]. Os métodos se dividem em algoritmo de passo único (criam a triangulação de Delaunay diretamente) e de dois passos (fazem uma triangulação qualquer e depois a transformam) [5d151974, p. 39].

Inclusão de restrições: as linhas características do terreno (divisores de água, ou linhas de máximos, e linhas de drenagem, ou de mínimos) devem entrar na amostra. A grade triangular é a estrutura mais adequada para incluí-las [5d151974, p. 40].

### Análises e imagens de MDT

Imagem em níveis de cinza: cotas mapeadas para 0 a 255 em pixel de 8 bits [5d151974, p. 49 e p. 50]. Imagem sombreada [5d151974, p. 51]. Visualização em projeção planar com textura de composição colorida Landsat de 3 bandas [5d151974, p. 52]. Os produtos podem ser integrados a outros dados para planejamento urbano e rural, aptidão agrícola, áreas de risco e impacto ambiental [5d151974, p. 45].

### Conceitos de sensoriamento remoto

Sensoriamento remoto é a aquisição de informações sobre um objeto sem contato físico, segundo Colwell (1983) [755dc813, p. 2; eb6122b0, p. 2]. Campbell (1987) o define como a ciência que obtém informações da superfície a partir de imagens obtidas à distância, dependendo em geral da energia refletida ou emitida pelos alvos [755dc813, p. 2]. O sensor remoto detecta e registra o fluxo de energia radiante refletido ou emitido pelos alvos [755dc813, p. 3]. A análise das imagens depende das propriedades radiométricas dos alvos, da atmosfera e da configuração do sensor [755dc813, p. 4].

Harris (1987) identifica fases da evolução do sensoriamento remoto: anterior a 1925; 1925 a 1945; 1945 a 1960; 1960 a 1972; 1972 a 1990; 1990 a 2000; 2000 em diante. O texto diz "5 fases", mas lista sete intervalos [755dc813, p. 5].

### Energia radiante e espectro

A radiação se propaga no vácuo a 300.000 km/s. Vale C = λ × f [755dc813, p. 6]. A energia tem natureza quântica: Q = h × f, com h constante de Planck [755dc813, p. 9]. O espectro óptico vai do visível ao infravermelho próximo, médio e distante, com os limites 0,30; 0,38; 0,72; 1,3; 3,0; 7,0 e 15,0 µm nos slides [755dc813, p. 11].

Interação radiação/objeto: φi = φr + φa + φt (incidente = refletida + absorvida + transmitida). Normalizando, 1 = ρ + α + τ e, para sensores que medem a energia refletida, ρ = 1 − (α + τ) [755dc813, p. 12 e p. 13]. O texto escreve a faixa de medição como "0,35mm a 3,0mm"; pela sequência da aula, trata-se de µm [unidade ilegível no original].

### Assinatura espectral

Curvas de reflectância de folhas vermelha, verde, amarela e marrom (Jensen, 2000) [755dc813, p. 18]. Curvas de folhas de milho com diferentes teores de água (Hoffer, 1978) [755dc813, p. 19]. Reflectância de folhas de algodão empilhadas até seis camadas (Myers, 1970) [755dc813, p. 20]. A curva média da vegetação fotossinteticamente ativa (Novo, 1995) está no SensRem2 [eb6122b0, p. 17].

### Fontes de radiação

Radiação térmica: todo corpo acima de 0 K emite radiação, e a excitância (W/m²) depende da temperatura. O radiador perfeito é o corpo negro, que absorve toda a energia incidente [755dc813, p. 21 e p. 22]. Lei de Planck para a excitância espectral (W·m⁻²·µm⁻¹). Lei de Stefan-Boltzmann: M = δ · T⁴, com δ = 5,669 × 10⁻⁸ W·m⁻²·K⁻⁴ [755dc813, p. 22].

Sol: emite como corpo negro a cerca de 6.000 K, na faixa de 0,2 a 10,0 µm. A constante solar é de cerca de 2,0 cal·cm⁻²·min⁻¹. O máximo de emissão está em cerca de 0,5 µm, e quase 99% da radiação solar fica entre 0,15 e 4,0 µm [755dc813, p. 23].

### Atmosfera

Atenuação atmosférica: absorção seletiva pelos constituintes da atmosfera [755dc813, p. 26]. Espalhamento molecular ou Rayleigh (λ maior que o tamanho das moléculas), com intensidade inversamente proporcional à quarta potência do comprimento de onda, atmosfera limpa [755dc813, p. 27]. Espalhamento Mie (λ aproximadamente igual ao tamanho das partículas, como pó e névoa), que colore o nascer e o pôr do sol [755dc813, p. 28]. Espalhamento não seletivo (λ menor que as partículas), que deixa céu e nuvens esbranquiçados [755dc813, p. 29]. A numeração dos tipos de atenuação diverge entre os dois arquivos.

### Sensores

Sensor é qualquer equipamento que transforma energia em sinal convertível em informação; em sensoriamento remoto, a energia é a radiação eletromagnética [755dc813, p. 35]. Classificação: imageadores (produzem imagem) e não imageadores (produzem valores numéricos ou gráficos); passivos (dependem de fonte externa) e ativos (têm fonte própria) [755dc813, p. 37].

Não imageadores: radiômetros, que medem a intensidade da energia de todos os pontos de uma superfície dentro do campo de visada. Subdividem-se em radiômetros de banda e espectrorradiômetros [755dc813, p. 47]. O fator de reflectância é a razão entre a radiância da amostra e a de uma superfície lambertiana ideal, com referência de BaSO4 ou MgO calibrada [755dc813, p. 50].

Imageadores: fotográficos, eletro-ópticos e radar [755dc813, p. 59]. Câmeras digitais versus analógicas: vantagens são a eliminação da revelação química, a disponibilidade imediata, flexibilidade espectral e produtos em quase tempo real. Limitações são a resolução ainda inferior à das câmeras métricas, a taxa de quadros por tempo e o custo por área imageada [755dc813, p. 64 e p. 65].

Filtros: a tabela de filtros de cor (polarizador, vermelho, verde, azul, amarelo, ciano, magenta) aparece nos dois arquivos [755dc813, p. 66]. Repete o conteúdo do resumo de fotogrametria [7757d02d].

NDVI: índice espectral de vegetação é a integração de duas ou mais bandas, para realçar biomassa, vigor vegetativo e índice de área foliar em relação ao solo [755dc813, p. 57]. A vegetação sadia e a senescente têm comportamentos distintos no infravermelho próximo e no visível [755dc813, p. 58]. Exemplo de NDVI do Texas, pelo sensor AVHRR (NASA) [755dc813, p. 57].

### Resolução

Poder de resolução é atributo do sistema sensor; resolução é atributo do produto. Espacial: menor separação angular ou linear entre dois objetos na imagem. Espectral: amplitude das faixas às quais o sensor é sensível. Radiométrica: sensibilidade para distinguir níveis de intensidade do sinal, como os níveis de cinza [755dc813, p. 41 e p. 42].

### Sensoriamento remoto orbital e Landsat

As primeiras fotos da Terra vindas do espaço são de 1961, da cápsula Mercury. O ERTS-1, lançado em julho de 1972 e depois chamado Landsat-1, foi desenvolvido pela NASA com o USGS e o USDA [eb6122b0, p. 68].

Histórico dos satélites (SensRem2, p. 69 e SensRem, p. 72): Landsat-1 lançado em 23/07/1972, desativado em 01/06/1978; Landsat-2 lançado em 22/01/1975, desativado em 05/02/1982; Landsat-3 lançado em 05/03/1978, desativado em 31/03/1983; Landsat-4 lançado em 16/07/1982, desativado em julho de 1987; Landsat-5 lançado em março de 1984 e operacional; Landsat-6 lançado em 05/10/1993, não atingiu a órbita e caiu no Oceano Pacífico; Landsat-7 lançado em 15/04/1999, com problemas a partir de maio de 2003.

Características orbitais do Landsat (tabela sem indicação do satélite, na página 71): altitude média de 705 km; inclinação de 98,2°; cerca de 14 revoluções por dia; período de 98 minutos; cruzamento do equador às 10h15 [eb6122b0, p. 71]. A tabela de características gerais, que compara Landsat-5 e Landsat-7, traz massa de cerca de 2.100 kg e vida útil maior que 5 anos; os demais valores aparecem como "Nd" [eb6122b0, p. 70].

### Sistemas de informação geográfica (SIG)

SIG é o "conjunto de programas, equipamentos, metodologias, dados e pessoas (usuário) integrados, para coleta, armazenamento, processamento e análise de dados georreferenciados, e produção de informação derivada" (Teixeira et al., 1995) [7d44d8d2, p. 3]. O banco de dados de um SIG contém um modelo do mundo real [7d44d8d2, p. 2].

Evolução: primeiros SIGs ligados à geografia quantitativa, a cartografia automatizada e os bancos de dados; a queda do custo de hardware e software levou à expansão [7d44d8d2, p. 7]. Perspectivas: bancos de dados espaciais, redes locais e remotas, a Web, compartilhamento entre instituições e interoperabilidade [7d44d8d2, p. 8].

Componentes segundo Burrough (1988): equipamento, módulos aplicativos e contexto organizacional [7d44d8d2, p. 10]. Segundo Aronoff (1993), há quatro módulos: entrada, gerenciamento (armazenamento e recuperação), manipulação e análise, e saída de produtos [7d44d8d2, p. 11].

Fases do planejamento ambiental (Avery e Berlin, 1985): conhecimento e organização; inventário e manipulação de dados; tomada de decisões; ação [7d44d8d2, p. 12].

Entes e atributos: entes são representados por pontos, linhas ou áreas (polígonos), conforme escala e finalidade. Atributos são quantitativos ou qualitativos [7d44d8d2, p. 15]. Os dados são espaciais ou não espaciais, analógicos ou digitais, e, quanto ao formato, raster ou vetorial [7d44d8d2, p. 16].

Raster: arranjo regular de células (pixels), com um valor por célula. Vantagens: facilidade para vizinhança, para implementar operações sobre o espaço, e para representar dados quantitativos e qualitativos. Desvantagens: dificuldade em tratar objetos individuais e associar atributos; grandes volumes; resolução determinada pelo tamanho do pixel [7d44d8d2, p. 20 e p. 21].

Vetorial: pontos (um par X,Y), linhas (dois ou mais pares) e polígonos, com descrição topológica das áreas [7d44d8d2, p. 22 e p. 23]. Vantagens: manipulação individual de objetos, associação de atributos, menor volume de dados, precisão dependente só do mecanismo de aquisição. Desvantagem: manipulação de propriedades topológicas é complexa e exige armazenar a topologia [7d44d8d2, p. 28].

Fontes de dados: mapas, fotografias aéreas, levantamentos de campo, imagens orbitais, relatórios, censos, inventários [7d44d8d2, p. 29]. Ao absorver dados: adequação, confiabilidade de fornecimento, qualidade (nível de erro, frequência de atualização, completeza), compatibilidade entre fontes e relação custo/benefício [7d44d8d2, p. 31].

Entrada de dados: mesa digitalizadora, com três passos (preparação, registro do mapa e entrada); é barata, e a exatidão depende do original, sobretudo se for papel [7d44d8d2, p. 38 a p. 40]. Entrada por teclado: atributos e textos; atualização sobre a imagem raster (UPDATE) ou criação de vetores (EDIT) [7d44d8d2, p. 43]. Scanner: de mesa (flatbed) ou de tambor rotativo [7d44d8d2, p. 44].

Resolução de imagem raster: pode ser medida em dpi (400 dpi = 400 pixels por polegada), pelo tamanho real do pixel (25 µm = 1016 dpi; 63,5 µm = 400 dpi) e pelo tamanho do pixel no objeto, usado para satélites (SPOT pancromático = 10 m × 10 m) [7d44d8d2, p. 48].

Geocodificação é o mesmo que georreferenciamento: definir a posição de objetos em relação a uma grade de referência [7d44d8d2, p. 50]. Coordenadas lineares (UTM) ou angulares (latitude e longitude) [7d44d8d2, p. 51]. Alerta: planos de informação geocodificados em sistemas de coordenadas ou datuns diferentes não podem ser combinados sem cuidado [7d44d8d2, p. 52].

Produtos: mapas, gráficos e relatórios; equipamentos de saída são monitores, impressoras e plotters [7d44d8d2, p. 54 a p. 69].

Qualidade dos dados: a integração de bases herda os erros de cada uma, que se combinam de modo imprevisível. O erro tem componentes de exatidão e precisão, e pode decidir o sucesso de um projeto em SIG [7d44d8d2, p. 72 e p. 73]. O slide traz a máxima "entra lixo, sai lixo".

### Normas técnicas do INCRA para levantamentos topográficos (2001)

Norma da Superintendência Nacional de Desenvolvimento Agrário (MDA/INCRA, Coordenação Geral Técnica, Divisão de Obtenção e Destinação), julho de 2001. Substitui o capítulo de método topográfico do Manual Técnico de Cartografia Fundiária (Portaria MIRAD 547, de 1988) [08faa9d6, p. 5]. Objetivo: padronizar os levantamentos para caracterização e georreferenciamento de imóveis rurais, com padrões de acurácia independentes da técnica usada [08faa9d6, p. 6].

Referencial do Sistema Cartográfico Nacional: projeção UTM para escalas de 1:250.000 e maiores; datum horizontal SAD 69; altitudes referidas ao zero do marégrafo de Imbituba (SC); datum vertical no nível médio do mar em Porto Henrique Lage, na Baía de Imbituba [08faa9d6, p. 7]. Fontes da infraestrutura: triangulação de 1ª ordem, redes geodésicas, poligonais de alta precisão, redes estaduais de GPS, RBMC/IBGE e a Rede INCRA de Bases Comunitárias GPS (RIBaC) [08faa9d6, p. 7].

Classificação por finalidade: controle, cadastrais, engenharia e topográficos [08faa9d6, p. 9 e p. 10]. Acurácia é o grau de aproximação ao valor verdadeiro; precisão é a dispersão entre valores observados. Os resultados devem ser ajustados por mínimos quadrados e avaliados por elipses de erro, desvio padrão, variância, 2DRMS ou CEP [08faa9d6, p. 11].

Tabela 1 (acurácia planimétrica após ajustamento; fp = fator de propagação, C em mm):
- P1: fp 2; C 10; ±45 mm; controle A, engenharia, altimetria.
- P2: fp 10; C 20; ±200 mm; controle B.
- P3: fp 20; C 20; ±500 mm; cadastrais A, topografia.
- P4: fp 40; C 20; ±1000 mm; cadastrais B, hidrografia.
- P5: fp 100; ±5 m; navegação diferencial.
- P6: ±22 m; navegação e posicionamento isolado.
Os valores com ⊗ (P3 e P4) são esperados após a desativação da SA no GPS, em 01/05/2000 [08faa9d6, p. 11].

Tabela 2 (acurácia altimétrica): A1, diferença de 5 mm/km, ±12 mm, controle A e engenharia; A2, 10 mm/km, ±18 mm, controle B e cadastrais; A3, 20 mm/km, ±0,2 m por estação, topografia [08faa9d6, p. 12].

Fechamento de poligonais: a discrepância bidimensional é comparada com os valores de fp da Tabela 1, pela soma dos comprimentos dos lados em mm [08faa9d6, p. 12]. A fórmula está parcialmente ilegível no texto [ilegível].

Estrutura da norma (sumário, lida até a p. 12): controle por técnicas convencionais (poligonais geodésicas e de demarcação, nivelamento trigonométrico e geométrico); controle com GPS (absoluto, relativo estático, estático rápido, pseudocinemático e cinemático); levantamentos cadastrais com GPS (classes GPS1 a GPS4); monumentação; peças técnicas PT1 a PT7 (planta cadastral, planta geral do imóvel, planta individual, memorial descritivo, projeto de parcelamento, mapa de uso, planta geral da gleba). Anexos: sistema UTM e fusos (Tabela 15), sistemas de referência, formulários de poligonal e nivelamento, memorial descritivo com cálculo analítico, modelos de marcos [08faa9d6, p. 2 a p. 4]. Só o sumário e as considerações gerais foram lidos; os capítulos técnicos não entraram no resumo.

## Números, tabelas e recomendações

- Constante de Stefan-Boltzmann: δ = 5,669 × 10⁻⁸ W·m⁻²·K⁻⁴ [755dc813, p. 22].
- Sol: corpo negro a cerca de 6.000 K; máximo em cerca de 0,5 µm; 99% entre 0,15 e 4,0 µm [755dc813, p. 23].
- Velocidade da radiação no vácuo: 300.000 km/s [755dc813, p. 6].
- Órbita do Landsat: altitude 705 km; inclinação 98,2°; período 98 min; cruzamento do equador às 10h15 [eb6122b0, p. 71].
- Imagem 8 bits: níveis de cinza de 0 a 255 [5d151974, p. 49].
- Tabela 1 INCRA: P1 ±45 mm; P2 ±200 mm; P3 ±500 mm; P4 ±1000 mm; P5 ±5 m; P6 ±22 m [08faa9d6, p. 11].
- Tabela 2 INCRA: A1 ±12 mm (5 mm/km); A2 ±18 mm (10 mm/km); A3 ±0,2 m por estação (20 mm/km) [08faa9d6, p. 12].
- Resolução: 400 dpi = 63,5 µm por pixel; 1016 dpi = 25 µm; SPOT pancromático 10 m [7d44d8d2, p. 48].
- Datum SAD 69 e referenciais de altitude (Imbituba) [08faa9d6, p. 7].

## Fórmulas e métodos

- Interações: φi = φr + φa + φt; 1 = ρ + α + τ [755dc813, p. 12 e p. 13].
- Energia radiante: C = λ × f; Q = h × f [755dc813, p. 6 e p. 9].
- Stefan-Boltzmann: M = δ · T⁴ [755dc813, p. 22].
- Espalhamento Rayleigh: intensidade inversamente proporcional à quarta potência do comprimento de onda [755dc813, p. 27].
- NDVI: índice formado pela integração de duas ou mais bandas [755dc813, p. 57].
- Triangulação de Delaunay: critério de maximização do menor ângulo de cada triângulo [5d151974, p. 36].
- Interpolação por média ponderada e inverso do quadrado da distância [5d151974, p. 29 e p. 30].
- Superfície de tendência: ajuste polinomial por regressão múltipla [5d151974, p. 32].
- Fechamento de poligonal: comparação com fp, em mm [08faa9d6, p. 12].

## Questões de prova e exercícios

Os materiais desta parte não trazem exercícios com resposta. Temas que se repetem: tipos de amostragem e interpoladores em MNT (5d151974); conceitos de radiação, espectro, resolução e tipos de sensor (755dc813); vetor versus raster e fontes de dados em SIG (7d44d8d2); classes de acurácia e tabelas da norma do INCRA (08faa9d6).

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 5d151974 | LER450MNT_New.pdf | modelagem numérica de terreno: amostragem, interpoladores, TIN, análises | parcial (até a linha 688 de 808) |
| 755dc813 | LER450SensRem.pdf | princípios físicos do sensoriamento remoto (versão 1) | parcial (até a linha 810 de 2.291) |
| eb6122b0 | LER450SensRem2.pdf | princípios físicos do sensoriamento remoto (versão 2; conteúdo parecido, com seção sobre Landsat) | parcial (até a linha 808 de 3.170) |
| 7d44d8d2 | LER450sig.pdf | sistemas de informação geográfica: conceitos, dados, entrada, produtos, qualidade | parcial (até a linha 725 de 1.987) |
| 08faa9d6 | manual incra cartografia.pdf | normas técnicas para levantamentos topográficos (INCRA, 2001) | parcial (até a linha 419 de 2.361; sumário e considerações) |

Notas para revisão: os arquivos SensRem e SensRem2 são versões do mesmo tema e foram resumidos juntos. A leitura de todos os documentos foi limitada pelo `ler_ate_linha` do lote, e nenhum deles foi lido até o fim. Os slides de imagens e tabelas sem texto não foram descritos. Trechos ilegíveis estão marcados. Em SensRem, a faixa de medição de reflectância está escrita como "mm", provavelmente µm.

## Termos de busca

modelo digital de terreno, MDT, MNT, DTM, TIN, malha triangular, grade regular, amostragem, interpolação, vizinho mais próximo, média ponderada, superfície de tendência, Delaunay, isolinhas, curvas de nível, declividade, exposição, sensoriamento remoto, radiação eletromagnética, espectro, reflectância, assinatura espectral, corpo negro, Stefan-Boltzmann, espalhamento Rayleigh, Mie, resolução espacial espectral radiométrica, radiômetro, NDVI, Landsat, ERTS, SPOT, sensor ativo passivo, SIG, raster, vetorial, geocodificação, datum, SAD 69, Imbituba, INCRA, acurácia, precisão, poligonal, RBMC, UTM

{% endraw %}

[← disciplinas](./) · [painel](../)
