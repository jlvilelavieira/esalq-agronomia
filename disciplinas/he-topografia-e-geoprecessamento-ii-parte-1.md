---
layout: default
title: "Topografia e Geoprecessamento II: resumo do acervo (parte 1 de 4)"
description: "Pasta de origem: ESALQ/Topografia e Geoprecessamento II · 5 documentos neste resumo · período do material: 2000, 2003, 2005 e 2011 (anos constantes nos…"
---

# Topografia e Geoprecessamento II: resumo do acervo (parte 1 de 4)

{% raw %}

Pasta de origem: `ESALQ/Topografia e Geoprecessamento II` · 5 documentos neste resumo · período do material: 2000, 2003, 2005 e 2011 (anos constantes nos documentos; o capítulo de modelagem de terreno não traz ano)

## Visão geral

Esta parte da pasta reúne material de apoio a geoprocessamento e levantamentos: modelagem numérica de terreno (MNT), GPS, fotogrametria e georreferenciamento de imóveis rurais. Há um capítulo de livro sobre MNT (Carlos Alberto Felgueiras e Gilberto Câmara; 3568af8e), uma apostila de curso básico de GPS (Divino Cristino Figueirêdo, 2005; fa8f56dc), uma apostila de fotogrametria (Plínio Temba, Departamento de Cartografia, 2000; ef78fa4f), o manual do receptor Garmin eTrex (2003; 447804b8) e uma cartilha jurídica sobre georreferenciamento (a5356a4d).

Os temas mais bem cobertos são a amostragem e a interpolação de MNT, com números de tolerância e critérios de escolha, e a cartilha de georreferenciamento, lida por inteiro. GPS, eTrex e fotogrametria foram lidos só em parte e trazem conceitos básicos. Os documentos não tratam de topografia clássica (nivelamento, poligonais, teodolito), que aparece só como fonte de dados citada na cartilha.

## Conteúdo por tema

### Modelo numérico de terreno (MNT)

Um MNT é uma representação matemática da distribuição de um fenômeno espacial sobre a superfície terrestre, como relevo, dados geológicos, batimetria e dados geofísicos e geoquímicos. Usos: mapas topográficos, cortes e aterros para estradas e barragens, mapas de declividade e exposição, e visualização tridimensional [3568af8e p. 1]. A geração do modelo tem duas etapas: a amostragem (aquisição de amostras, que são pontos 3D x, y, z, ou isolinhas) e a interpolação (criação de uma superfície contínua a partir das amostras). As estruturas mais usadas são a grade regular e a malha triangular (TIN) [3568af8e p. 1-2].

- Amostragem: quantidade e posição das amostras importam. Superamostrar uma região plana é redundância; poucos pontos em relevo movimentado é escassez de informação. As fontes incluem GPS em campo, isolinhas de mapas topográficos, pares estereoscópicos de imagens e arquivos digitais [3568af8e p. 2]. Quanto à posição, a amostragem é regular, semirregular (regular em só uma direção, como perfis) ou irregular [3568af8e p. 2].
- Isolinhas: digitalizadas à mesa digitalizadora ou por scanner e vetorizadas. Isso gera muitos pontos redundantes. O espaçamento ideal entre pontos de uma isolinha é a distância média até as isolinhas vizinhas, o que produz triângulos mais equiláteros [3568af8e p. 3-4]. Pontos duplicados no início e no fim da linha devem ser removidos [3568af8e p. 4].
- Simplificação por Douglas-Peucker: elimina pontos conforme a distância à reta que une o primeiro e o último ponto; se todos ficam dentro da tolerância, a linha é representada só pelos extremos [3568af8e p. 5]. Linhas de drenagem usam o mesmo procedimento, sem limite de distância entre pontos [3568af8e p. 6].
- Grade regular: poliedro de faces retangulares. A resolução deve ser igual ou menor que a menor distância entre duas amostras de cotas diferentes. Grade fina custa tempo de geração; grade grossa perde informação [3568af8e p. 6-7].
- Malha triangular: as arestas preservam feições morfológicas, como cristas e vales, o que a torna mais fiel ao relevo [3568af8e p. 7].
- Interpoladores locais de média móvel: vizinho mais próximo (mantém os valores das amostras, sem valores intermediários); média simples (peso 1/n); média ponderada, em geral pelo inverso da distância elevada a k (k igual a 1 ou 2); média ponderada por quadrante (uma ou mais amostras por quadrante); e por quadrante e por cota, que filtra amostras de mesma cota, para evitar patamares em torno das curvas de nível [3568af8e p. 7-11]. A figura 7.8 compara os interpoladores com teor de argila de uma fazenda experimental da Embrapa [3568af8e p. 9-10].
- Superfícies de tendência: interpoladores globais, por regressão polinomial (linear ou quadrática) sobre as coordenadas. São simples e úteis para remover efeitos de primeira ordem, mas ignoram a variabilidade local e são sensíveis a outliers. O resíduo da estimação mostra sub-regiões com tendência diferente [3568af8e p. 12]. Exemplo: estimativa da temperatura de Santa Catarina na época de plantio da soja, em decêndios, a partir de longitude, latitude e altitude [3568af8e p. 12].

### GPS e geotecnologias

A apostila define geoprocessamento como o conjunto de ferramentas computacionais (softwares e equipamentos), e SIG como o produto gerado por elas. Software de geoprocessamento, por si só, não é SIG; o SIG existe quando há banco de dados e informações próprias [fa8f56dc p. 5-6]. A diferença do geoprocessamento para a informática comum são as funções topológicas: pertinência, proximidade e interseção entre elementos de mapas distintos [fa8f56dc p. 6]. Objetos são representados por pontos, linhas, polígonos (estrutura vetorial) ou imagens (estrutura raster) [fa8f56dc p. 7]. O GPS é a ferramenta mais eficiente para coletar dados pontuais, lineares e poligonais, o que se chama georreferenciamento. Os dados do GPS viram arquivos vetoriais que alimentam o SIG [fa8f56dc p. 7].

Histórico: a navegação passou do astrolábio e do sextante à navegação por satélite. O Sputnik I foi lançado em 4 de outubro de 1957, e o rastreamento Doppler permitiu determinar órbitas. O NNSS, predecessor do GPS, usava 8 satélites em órbitas polares a cerca de 1.100 km de altitude, operou até 1993 e exigia dois a três dias de observação em um mesmo ponto para uma posição acurada [fa8f56dc p. 5]. A leitura parou na introdução ao GPS, por isso não há conteúdo sobre segmentos, erros, técnicas de levantamento e diluição da precisão nesta parte.

### Receptor GPS portátil (Garmin eTrex)

O eTrex é um receptor portátil de 12 canais, com seis onças e cinco botões [447804b8 p. 7]. Capacidade: 500 waypoints com nome e símbolo; 10 trilhas salvas (track log); rotas de até 50 waypoints em sequência [447804b8 p. 7]. A bateria dura cerca de 22 horas com duas pilhas AA alcalinas no modo "Battery Save" [447804b8 p. 7, p. 10]. Para a primeira localização, é preciso ter visão do céu e receber pelo menos três sinais de satélite; a primeira busca leva até cinco minutos, e as seguintes, de 15 a 45 segundos [447804b8 p. 11]. A escala do mapa vai de 200 pés a 800 milhas [447804b8 p. 11, p. 13]. O manual adverte que o aparelho é auxiliar de navegação e não deve ser usado para medir com precisão direção, distância, localização ou topografia [447804b8 p. 5].

### Fotogrametria

A fotografia aérea é uma perspectiva determinada pela distância focal da lente, pela altura do voo e pelo filme e filtros. Pode ser vertical (eixo apontado para o nadir) ou oblíqua [ef78fa4f p. 3]. A escala depende da relação entre a distância focal e a altura de voo. Lentes de distância focal longa (acima de 153 mm) têm ângulo estreito e exigem voo mais alto para manter a mesma escala e formato. Lentes de grande ângulo distorcem mais as bordas, o que atrapalha a restituição, especialmente em terreno acidentado [ef78fa4f p. 3-4].

A fotogrametria se divide em duas áreas [ef78fa4f p. 5]:
- Interpretativa: reconhecimento e julgamento de objetos a partir de fotos. Três técnicas, em ordem crescente de complexidade: foto-leitura (reconhecimento direto, sem estereoscópio), foto-análise (separação das partes e delimitação de áreas homogêneas) e foto-dedução (avaliação geomorfológica, com verificação de campo) [ef78fa4f p. 5-6].
- Métrica: medições em fotos para determinar a posição relativa de pontos, distâncias, áreas, volumes e elevações, além de cartas planimétricas e altimétricas, mosaicos e ortofotos [ef78fa4f p. 5].

Elementos de reconhecimento na fotointerpretação [ef78fa4f p. 6-7]: forma (o fator mais importante na foto vertical, segundo Carver), tamanho relativo, padrão (arranjo espacial, em que a rede de drenagem é um dos mais importantes), textura (frequência de mudança de tom), tonalidade (quantidade relativa de luz refletida) e associação de aspectos.

Estereoscopia e paralaxe [ef78fa4f p. 8-9]: a visão binocular dá a percepção de profundidade. A paralaxe é o deslocamento relativo de um ponto-imagem entre fotos consecutivas, e pode ser medida para estimar a diferença de altura entre objetos. Pelo princípio da marca flutuante, a barra de paralaxe do estereoscópio de espelho permite medir a paralaxe com precisão relativa.

### Georreferenciamento de imóveis rurais (cartilha)

Pela Lei 10.267/2001, que altera o artigo 176 da Lei 6.015/73, o imóvel rural deve ter memorial descritivo com as coordenadas dos vértices, georreferenciadas ao Sistema Geodésico Brasileiro, com precisão posicional fixada pelo INCRA. Só profissionais habilitados, com ART, podem executar os trabalhos [a5356a4d]. O georreferenciamento é obrigatório, em regra, para todos os proprietários de imóvel rural, e também para usufrutuários, nu-proprietários, posseiros, enfiteutas e foreiros [a5356a4d].

Etapas: (1) o profissional faz o trabalho de campo e elabora planta e memorial, relatórios e arquivos (DWG, DGN ou DXF, dados brutos e corrigidos de GPS, dados de estação total, caderneta de campo); (2) o INCRA certifica, verificando se a poligonal não se sobrepõe a outra e se o memorial atende às exigências técnicas; (3) o cartório averba, com a certidão do INCRA, o CCIR, o ITR dos últimos cinco anos, o memorial e a declaração dos confrontantes com firma reconhecida [a5356a4d]. O cartório pode retificar o registro por requerimento em casos como inserção de coordenadas georreferenciadas sem alteração das medidas perimetrais [a5356a4d].

Custos: via de regra, o proprietário. Há isenção para proprietários com área total de até quatro módulos fiscais [a5356a4d].

## Números, tabelas e recomendações

- Tolerância de simplificação de isolinhas (Douglas-Peucker): 0,4 mm na escala do mapa, referente a uma precisão de dados de mapa de cerca de 0,2 mm [3568af8e p. 5].
- Distância máxima entre pontos de uma isolinha: 20 vezes a tolerância [3568af8e p. 5-6].
- Resolução de grade: no máximo a menor distância entre duas amostras de cotas diferentes [3568af8e p. 6].
- Amostras por quadrante: uma por quadrante, num total de 4, ou duas por quadrante, num total de 8 [3568af8e p. 11].
- Precisão posicional do levantamento geodésico, segundo as etapas resumidas da cartilha: 0,50 m. A precisão posicional final é fixada pelo INCRA [a5356a4d].
- Prazos do georreferenciamento (Decreto 4.449/02, art. 10), conforme a cartilha: imóveis acima de 5.000 ha a partir de 29/01/2003; entre 1.000 e 5.000 ha, a partir de 01/11/2003; entre 500 e 1.000 ha, a partir de 01/11/2004; abaixo de 500 ha, após três anos. A cartilha traz uma nota de atualização: 500 a 1.000 ha a partir de novembro de 2008; abaixo de 500 ha, a partir de 20/11/2011; e imóveis com 1.000 ha ou mais já exigidos para certificação [a5356a4d]. Os prazos são históricos: confirmar a vigência atual.
- Isenção de custo do georreferenciamento: proprietários com área total de até quatro módulos fiscais [a5356a4d].
- Prazo para protocolar no cartório após a certificação do INCRA: 30 dias, sob pena de perda de validade [a5356a4d].
- Garmin eTrex: 500 waypoints, 10 trilhas, rotas de 50 waypoints, cerca de 22 horas com duas pilhas AA [447804b8 p. 7, p. 10].
- Sputnik I: 4 de outubro de 1957. NNSS: 8 satélites, cerca de 1.100 km de altitude [fa8f56dc p. 5].
- Lentes de distância focal longa: acima de 153 mm [ef78fa4f p. 4].
- Olho humano: cerca de 7 milhões de cones e 125 milhões de bastonetes na retina, segundo o texto [ef78fa4f p. 9].

## Fórmulas e métodos

- Média ponderada por inverso da distância: valor da grade z_i = soma de (w_ij × z_j) dividido pela soma dos pesos, em que w_ij = 1 / d_ij^k, com k em geral igual a 1 ou 2, e d_ij é a distância euclidiana entre a amostra j e o ponto i da grade [3568af8e p. 8-9]. A extração do PDF embaralhou alguns índices; a forma acima segue o texto.
- Distância entre dois pontos: d_ij = raiz de ((x_i - x_j)² + (y_i - y_j)²) [3568af8e p. 8-9].
- Superfície de tendência: ajuste de um polinômio aos dados por regressão múltipla. Linear: z = α1 + α2·x + α3·y. Quadrática: z = α1 + α2·x + α3·y + α4·x·y + α5·x² + α6·y², com os seis coeficientes estimados por mínimos quadrados [3568af8e p. 12]. A extração dos índices é imperfeita; a forma acima segue a descrição do texto.
- Procedimento de simplificação de linhas: Douglas-Peucker, com tolerância, critério de distância perpendicular à reta entre os extremos e reinício a partir do ponto mais distante [3568af8e p. 5].
- Procedimento de georreferenciamento de imóvel rural, em três etapas: profissional habilitado (campo, ART e relatórios); INCRA (certificação, com confrontantes e documentos); e cartório de registro de imóveis (averbação) [a5356a4d].
- Retificação de área: pode ser administrativa (Lei 10.931/2004, que alterou os artigos 212 a 214 da Lei 6.015/73) ou judicial [a5356a4d].

## Questões de prova e exercícios

Nenhum documento desta parte é prova, lista de exercícios ou gabarito. Não há seção de questões.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 3568af8e | cap7-mnt.pdf | capítulo 7 do livro Introdução à Ciência da Geoinformação: Modelagem Numérica de Terreno (Felgueiras e Câmara) | parcial (até a linha 421 de 1.254; páginas 1 a 12 de 36) |
| a5356a4d | CARTILHAGEORREF2.doc | cartilha sobre georreferenciamento de imóveis rurais (legislação, prazos, procedimentos) | integral (143 de 143 linhas) |
| fa8f56dc | Curso_GPS.pdf | apostila Curso Básico de GPS (Divino Cristino Figueirêdo, 2005) | parcial (até a linha 221 de 2.709; páginas 1 a 7 de 53: índice, histórico e geotecnologias) |
| 447804b8 | eTrex_OwnersManual.pdf | manual do receptor Garmin eTrex (2003) | parcial (até a linha 564 de 2.666; páginas 1 a 16 de 56: introdução, funções básicas e navegação) |
| ef78fa4f | fotogrametria.pdf | apostila Fundamentos da Fotogrametria (Plínio Temba, Departamento de Cartografia, 2000) | parcial (até a linha 285 de 1.047; páginas 1 a 7 de 26: conceitos, interpretativa, métrica e estereoscopia inicial) |

Nota de extração: em alguns trechos do cap7-mnt e da fotogrametria, a extração do PDF saiu com erros de codificação ou com a ordem das letras trocada (ex.: "Ointerpolador", "Aamostragem"); os conceitos foram lidos pelo contexto. Não há documentos duplicados nesta parte.

## Termos de busca

modelo numérico de terreno; MNT; modelagem digital de elevação; amostragem de terreno; interpolação de grade regular; malha triangular TIN; Douglas-Peucker simplificação de isolinhas; interpolador inverso da distância; média móvel; superfície de tendência; GPS georreferenciamento; geoprocessamento e SIG; vetor e raster; Garmin eTrex; waypoint e trilha; fotogrametria; fotointerpretação; estereoscopia; paralaxe; marca flutuante; georreferenciamento de imóveis rurais; INCRA certificação; memorial descritivo; NTGIR; Lei 10.267/01; ART CREA

{% endraw %}

[← disciplinas](./) · [painel](../)
