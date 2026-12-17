---
layout: default
title: "Genética Geral e Molecular: resumo do acervo"
description: "Pasta de origem: ESALQ/Genetica Geral e Molecular · 13 documentos neste resumo · período do material: 2013 (prática de alelos letais) e 2014 (data de…"
---

# Genética Geral e Molecular: resumo do acervo

{% raw %}

Pasta de origem: `ESALQ/Genetica Geral e Molecular` · 13 documentos neste resumo · período do material: 2013 (prática de alelos letais) e 2014 (data de modificação dos arquivos); os demais anos citados são históricos (Mendel 1865, Correns 1900, Morgan 1910, Muller, Hardy-Weinberg)

## Visão geral

Curso introdutório de genética para turmas de Engenharia Agronômica e Florestal (LGN0215, turmas 3 e 4). Os slides são do Prof. A.A.D. Coelho (LGN/ESALQ). O material é quase todo em slides de aula, com algumas listas e planilhas de cálculo embutidas em texto. A pasta cobre, nesta ordem: herança mendeliana (1ª e 2ª leis, interações alélicas, epistasia), alelos múltiplos e autoincompatibilidade, ligação gênica e mapeamento (3ª lei, teste dos três pontos), mutação e poliploidia, herança extracromossômica (plastídeos e mitocôndrias, macho-esterilidade citoplasmática), genética quantitativa (herdabilidade, heterose, ganho com seleção) e genética de populações (Hardy-Weinberg, seleção). A ênfase está nos temas aplicados à agricultura e nos testes estatísticos (qui-quadrado) que comprovam cada proporção. A genética molecular não aparece nos documentos lidos.

## Conteúdo por tema

### Importância da genética para a agricultura

Fenótipo = genótipo + ambiente. O material justifica o melhoramento pelo ganho de produtividade e de resistência a doenças. Exemplos citados: a requeima da batata (*Phytophthora infestans*) na Irlanda, em 1830, levou à perda de cerca de metade da população, e a resistência genética foi a solução; no Brasil do século XX, geneticistas obtiveram variedades resistentes de arroz, feijão, milho, café e cana [acb7f4ca, p. 5-6]. Em milho, o híbrido simples chegou a produtividade >300%, e 58% do ganho foi atribuído ao melhoramento genético [acb7f4ca, p. 8]. Em aves, o peso passou de 1360 g aos 86 dias (1948) para 2600 g aos 48 dias (1995) [acb7f4ca, p. 8]. Na microbiologia, a linhagem de *Penicillium chrysogenum* foi melhorada de 2 mg/L para 20 g/L de penicilina, ou seja, 10.000 vezes [acb7f4ca, p. 10]. O slide sobre a Rússia (1935, Lysenko proibiu a genética; reabilitação em 1965) e sobre o ranking brasileiro da genética (4º em 1963, 14º "hoje") é histórico, sem ano de referência precisa no texto [acb7f4ca, p. 11].

### Herança monogênica (1ª lei de Mendel)

Condições experimentais: organismos diploides e cruzamentos controlados. Na 1ª lei, cruzando dois homozigotos contrastantes, obtém-se F1 uniforme e heterozigota, segregação gamética 1:1 e segregação zigótica 1:2:1 em F2 [5abb47da, p. 3, 7]. Premissas: gene estável (mutação rara, cerca de 1:100.000), mesmo ambiente, meiose normal, ausência de fertilização preferencial e frequências zigóticas não alteradas [5abb47da, p. 8]. O cruzamento-teste (F1 x recessivo) projeta a segregação gamética 1:1 para a fase zigótica [5abb47da, p. 11-12].

Tipos de interação alélica [5abb47da, p. 9-15]:
- dominância completa: 3:1 em F2 (ervilha, cor da semente);
- dominância incompleta: 1:2:1 com três fenótipos;
- codominância: o heterozigoto mostra o fenótipo dos dois homozigotos (linho resistente a duas raças de ferrugem: F2 com 25% resistentes à raça 1, 25% à raça 2 e 50% às duas);
- sobredominância: o heterozigoto supera os dois homozigotos (cevada, exemplo citado de Aa mais produtivo que AA e aa).

Análise estatística: as proporções mendelianas são estatísticas. Exemplo da flor maravilha: F2 = 25 vermelhas : 60 rosas : 27 brancas, com X² = 0,64 (GL = 2; limite a 5% = 5,99), não significativo, logo compatível com 1:2:1 [5abb47da, p. 16-18]. Regra de decisão do slide: rejeita-se a proporção quando X² calculado > X² tabelado.

### Segregação independente e interações não alélicas (2ª lei e epistasia)

Dois pares de genes em cromossomos diferentes segregam independentemente: F2 com 9:3:3:1 (ervilha, 315:101:108:32, total 556) [b1b05f0c, p. 2-5]. Epistasia: o gene epistático mascara o efeito de um gene hipostático. Três tipos de segregação digênica modificada [b1b05f0c, p. 9-16]:
- quadritípica: quatro fenótipos em F2 (forma e tamanho da crista de galinha);
- tritípica: duas classes se fundem (9:6:1 em abóbora; 9:3:4 em boca-de-leão; 12:3:1; 10:3:3 em mamona);
- ditípica: três classes se fundem (9:7 em trevo, na produção de HCN).
Exemplo de camundongo (9:3:4): cc é albino independentemente de B ou b; c é epistático [b1b05f0c, p. 13-14]. No trevo, HCN exige os genes dominantes L e H (um gene produz o substrato, o outro a enzima que o converte) [b1b05f0c, p. 16-17].

Teste de independência e de proporção em milho (Br2 e Lg3, F2 com 1600 plantas: 870 alta sem lígula, 300 alta com lígula, 310 baixa sem lígula, 120 baixa com lígula) [b1b05f0c, p. 18-24]: X² = 3,00 para altura 3:1; X² = 1,33 para lígula 3:1; X² = 0,80 para independência (GL = 1); X² = 5,33 para 9:3:3:1 (GL = 3; limite a 5% = 7,82). Conclusão: segregação independente e proporção 9:3:3:1.

### Alelos múltiplos e autoincompatibilidade

Um gene com vários alelos. Número de genótipos com *a* alelos: a(a+1)/2. Número de fenótipos fica entre o número de alelos (dominância completa) e o número de genótipos [7603a4d7, p. 1-2].

Autoincompatibilidade (mais de 3000 espécies, como ameixeira, macieira, repolho, brócolis, crotalária, centeio, cacau, maracujá, fumo e tomate) [7603a4d7, p. 3]:
- gametofítica (sistema mais comum): a reação depende do alelo S do grão de pólen (haploide) e dos alelos do pistilo (diploide). Pólen com alelo igual a um dos alelos do pistilo é inibido. Os cruzamentos são totalmente incompatíveis, parcialmente incompatíveis ou totalmente compatíveis, e nem todos têm diferenças recíprocas [7603a4d7, p. 4-6];
- esporofítica: a incompatibilidade é determinada pela planta-mãe (que produziu o pólen), com dominância entre alelos (S1 > S2 > S3). Há compatibilidade total ou incompatibilidade total, e o lado feminino também pode incompatibilizar [7603a4d7, p. 7-9].
Importância prática: favorece cruzamento entre genótipos diferentes, evita homozigotos e facilita a produção de híbridos [7603a4d7, p. 10].

Mamão (prática, *Carica papaya*): alelos M1, M2 e m. M1M1, M1M2 e M2M2 são letais; M1m produz plantas masculinas, M2m hermafroditas e mm femininas. Proporções esperadas por cruzamento (entre plantas viáveis) [48574bc6, p. 5-9]:
- M2m x M2m: 0% masculinas, 33,3% femininas, 66,7% hermafroditas;
- M2m x mm: 0 / 50 / 50 (masc. / fem. / herm.);
- M2m x M1m: 33,3 / 33,3 / 33,3;
- M1m x mm: 50 / 50 / 0.

### Ligação gênica e mapeamento (3ª lei)

Genes no mesmo cromossomo tendem a se transmitir juntos (ligação, Morgan 1910). Ligação completa: não há recombinantes. Parcial: há recombinantes, cuja frequência c varia de 0 a 0,5 [8f4e0b4b, p. 2-6]. Fases: associação (ou cis; AB/ab) e repulsão (ou trans; Ab/aB) [8f4e0b4b, p. 5]. Exemplo: 494 parentais RG/rg, 486 rg/rg, 8 Rg/rg e 12 rG/rg, ou seja, cerca de 2% de recombinantes [8f4e0b4b, p. 4]. Para c = 0, os gametas são só parentais; para c = 0,5, são 1/4 de cada tipo; para 0 < c < 0,5, são (1-c)/2 parentais e c/2 recombinantes [8f4e0b4b, p. 7]. Fórmula: c = (Σ recombinantes / total) x 100. A unidade é o centimorgan, e 1% de recombinação = 1 unidade de mapa [8f4e0b4b, p. 9, 11].

Teste dos três pontos (Sturtevant), exemplo com milho, cromossomo 5, genes a (folha marrom), b (aleurona vermelha) e c (seedling virescente), progênie de 1109 indivíduos [teste dos 3 pontos, 7f]: resultados de c(ab) = 22,3%, c(bd) = 43,4% e c(ad) = 65,7%, com ordem A B D [teste de 3 pontos, p. 3-5]. A ordem é definida pelo duplo crossing-over, que é o menor dos três duplos recombinantes em relação ao esperado. Interferência: a ocorrência de um crossing reduz a probabilidade de outro na vizinhança. Duplos recombinantes observados 7,75% contra 9,67% esperados; coincidência = 0,8 e interferência = 20% [teste de 3 pontos, p. 6-9]. A coincidência é o complemento da interferência (coincidência + interferência = 1). A interferência é maior quando os genes estão mais próximos.

Ver também `[ilegível]` abaixo, na lista de exercícios, sobre ordem de genes em milho.

### Mutação e poliploidia

Mutações gênicas (de ponto: adição, deleção e substituição de bases) e cromossômicas (numéricas e estruturais). A maioria é deletéria, e a taxa espontânea é baixa: 1 par de base em 10^9 pares de bases por célula (o texto extraído traz "109") [bee1e01b, p. 3-4, 34]. Mutação somática fica restrita ao indivíduo (ex.: heterocromia da íris; pêssegos ornamentais; laranja baiana sem umbigo, originada de mosaico somático). Mutação germinativa é transmitida à prole [bee1e01b, p. 35-40].

Agentes indutores: radiações ionizantes (raios X, gama, alfa, beta, cósmicos), ultravioleta (menos penetrante), e agentes químicos (análogos de bases como formaldeído e HNO2; corantes de acridina, que causam adições ou deleções; agentes alquilantes como o gás mostarda). Para raios X, a taxa de mutação cresce com a dose, e o slide afirma que "não existe dose segura" e que os efeitos são cumulativos [bee1e01b, p. 41-46]. Indução de mutantes em plantas: tratamento de sementes ou tubérculos, em número grande de indivíduos, e depois seleção dos mutantes [bee1e01b, p. 47].

Euploidia e aneuploidia. Poliploidia é apontada como origem de 60% das plantas cultivadas [bee1e01b, p. 8]. Autopoliploidia (genomas idênticos): banana (triploide, tetraploide), beterraba açucareira triploide, melancia triploide sem semente (cruzamento de 2n com 4n, com sementes triploides inviáveis, o que exige muita mão de obra), tetraploides de orquídea, rosa e tomate (mais vitamina C), gramíneas forrageiras e seringueira (mais massa e borracha). Alopoliploidia (genomas diferentes): algodão, com *G. arboreum* e *G. herbaceum* (2n = 26, genoma AA) do Velho Mundo, e *G. barbadense* e *G. hirsutum* (2n = 52, genoma AADD) do Novo Mundo [bee1e01b, p. 11-18]. Números de cromossomos de culturas (2n): alfafa 32 (autotetraploide), banana 33 e 44, algodão 52 (alotetraploide), amendoim 40 (alotetraploide), aveia 42 (alohexaploide), batata 48 (autotetraploide), morango 56 (autooctaploide), trigo 42 (alohexaploide), cará 30 a 80 [bee1e01b, p. 20].

Aberrações estruturais: deleção ou deficiência, duplicação, inversão e translocação (troca de segmentos entre cromossomos não homólogos) [bee1e01b, p. 21-24]. Transposons: elementos móveis que mudam de posição com a ação da transposase [bee1e01b, p. 26-27]. Fenótipo selvagem e mutante, com exemplos de *Drosophila* (asas vestigiais, olho bar, olho eyless) [bee1e01b, p. 29-31].

### Herança extracromossômica

Plastídeos: Correns (1908-1909), em *Mirabilis jalapa*, mostrou que a herança das folhas verde, verde pálida e variegada segue a mãe, pois a contribuição do pólen não importa [93c4a3d2, p. 9-11]. Em *Brassica* (*B. campestris* resistente a herbicida x *B. napus* susceptível), a resistência foi transferida por cruzamentos de retrocruzamento, e na RC5 a população tinha 1,6% de *campestris* e 98,4% de *napus* e ainda era resistente [93c4a3d2, p. 12].

Mitocôndrias e macho-esterilidade citoplasmática (MEC) no milho: a interação entre genes nucleares e citoplasmáticos gera plantas sem pólen viável. O grupo T tem os restauradores dominantes Rf1 (cromossomo 3) e Rf2 (cromossomo 9); rf2 é o alelo presente na maioria das variedades [93c4a3d2, p. 14-15]. Sistema de híbrido: linhagem B (fértil, Rf Rf) como polinizadora, produzindo 6000 kg/ha; linhagem A (estéril citoplasmática, rf rf, cme) como progenitora feminina, com 4000 kg/ha; o híbrido rende 9000 kg/ha. A linhagem A é mantida em campo isolado com linhagem B [93c4a3d2, p. 16-21]. Há também macho-esterilidade gênica recessiva (ms), e a fertilidade é restaurada por Rf dominante [93c4a3d2, p. 16-17].

Efeito citoplasmático no melhoramento animal (mtDNA): Bell et al. (1985), 4461 vacas holandesas, efeito de 2% sobre a produção total de leite e 3,5% sobre a % de gordura. Tess et al. (1987), bovinos Hereford: peso ao nascer 2%, ganho médio diário pré-desmama 5%, peso aos 205 dias 5%. Pelicioni e Queiroz (2001), bovinos Caracu: efeito pouco importante [93c4a3d2, p. 23-25]. O texto não diz se os percentuais são de variação explicada; copiar como está.

### Genética quantitativa

Caracteres poligênicos (poligenes, Mather 1941) têm variação contínua e são mais sujeitos ao ambiente. Caracteres de poucos genes têm variação descontínua e pouca influência ambiental [c4d2c76f, p. 1-4]. Número de genótipos com n locos e m alelos por locus: [m(m+1)/2]^n. Para n = 2 e m = 2 são 9 genótipos [c4d2c76f, p. 10]. Probabilidade de um homozigoto dominante em F2: 1/4^n (caso de 2 pares: 6,25%; de 4 pares: 0,39%) [c4d2c76f, p. 7-9]. Dificuldade de formar novas raças ou variedades aumenta com n.

Ação gênica: dominante (F2 < F1, média das progênies de heterozigotos menor que a dos pais), aditiva (F1 = média dos pais quando P1 e P2 diferem; F2 = F1; F2 simétrica; transgressão possível quando pais semelhantes) e sobredominante (F1 > pais; F2 < F1; média das progênies de homozigotos maior que a dos pais) [c4d2c76f, p. 11-16].

Médias e variâncias (comprimento de espiga de milho, raças A e B) [c4d2c76f... ver f53f1767, p. 2-6]: PA = 6,6 cm (s² = 0,67), PB = 16,8 cm (s² = 3,57), F1 = 12,9 cm (s² = 2,31), F2 com s² = 5,06 (a tabela traz 6,67 para PA; o cálculo do texto usa 0,67). A diferença de F1 e a média dos pais não foi significativa (aditividade). Em gado leiteiro (zebu x holandês), F1 = 2595 L/vaca/ano, enquanto os pais tinham 1716 e 2258; heterose h = 608 litros [f53f1767, p. 3]. Variância ambiental média = 2,18 e variância genotípica em F2 = 2,88, então a parcela genética é 56,95% (o slide escreve 56,95%; 2,88 / 5,06 = 56,9%) [f53f1767, p. 6].

Herdabilidade no sentido amplo: h² = variância genética / variância fenotípica. Ganho genético com seleção: g = h² x ds, em que ds é o diferencial de seleção [f53f1767, p. 7-8].

### Genética de populações

Frequências genotípicas P (SS), Q (Ss), R (ss); frequências gênicas p = P + Q/2 e q = R + Q/2. Exemplo do repolho e *Fusarium*, com resistência dominante S [bd01978f, p. 1-6]. Lei de Hardy-Weinberg: sob cruzamento ao acaso, sem seleção, mutação ou migração, a população chega ao equilíbrio em uma geração, com p² (SS), 2pq (Ss) e q² (ss) [bd01978f, p. 7-11]. O slide cita, como exemplos de populações fora do equilíbrio, humanos com albinismo (aa = 0,0005%, ou seja, q ≈ 0,0007) e milho opaco [bd01978f, p. 3].

Seleção natural: resistência de pragas ao DDT, e da antracnose do feijão à raça Alfa-Brasil, que venceu a cultivar Carioca 80 Paraná (gene ARE) [bd01978f, p. 12-13]. Seleção artificial: eliminação dos homozigotos recessivos. Com 75% de plantas resistentes em equilíbrio, após duas gerações de seleção contra os susceptíveis chega-se a 94% de resistentes (RR 55 e Rr 39 em 100 plantas) [bd01978f, p. 14-19].

## Números, tabelas e recomendações

- Penicilina: linhagem original 2 mg/L, melhorada 20 g/L (10.000 vezes) [acb7f4ca, p. 10].
- Aves: peso 1360 g aos 86 dias (1948) e 2600 g aos 48 dias (1995); galinha caipira 60-80 ovos/ano, poedeira 270-290 ovos/ano [acb7f4ca, p. 8].
- Milho híbrido: produtividade >300%; 58% do ganho atribuído ao melhoramento [acb7f4ca, p. 8].
- Taxa de mutação espontânea: 1 par de base em 10^9 pares de bases por célula [bee1e01b, p. 34].
- Mutação em genes de dominância: frequência de mutação cerca de 1:100.000 para a premissa da 1ª lei [5abb47da, p. 8].
- Recombinação: 1% de recombinantes = 1 cM; exemplo de 8% de recombinantes = 8 cM [8f4e0b4b, p. 11].
- Teste dos três pontos, milho (cromossomo 5): c(ab) = 22,3%; c(bd) = 43,4%; c(ad) = 65,7%; duplos recombinantes observados 7,75% contra 9,67% esperados; coincidência 0,8, interferência 20% [teste de 3 pontos, p. 4-8].
- Mamão, cruzamentos entre plantas viáveis (ver seção de alelos múltiplos) [48574bc6, p. 9].
- Macho-esterilidade no milho: híbrido 9000 kg/ha; linhagem B 6000 kg/ha; linhagem A 4000 kg/ha [93c4a3d2, p. 20].
- Altura e lígula em milho: X² = 3,00 (altura) e 1,33 (lígula), GL = 1, limite 5% = 3,84 [b1b05f0c, p. 19-20].
- Teste de qui-quadrado de Mendel em flor maravilha: X² = 0,64 (GL = 2; limite 5% = 5,99) [5abb47da, p. 17].
- Sobredominância e heterose no gado: F1 = 2595 L, médias dos pais 1716 e 2258 [f53f1767, p. 3].
- Ganho genético: g = h² x ds [f53f1767, p. 8].
- Herdabilidade (sentido amplo) do exemplo de milho: 56,95% [f53f1767, p. 6].

## Fórmulas e métodos

- Segregação monogênica: 1:2:1 em F2 (dominância completa 3:1); cruzamento-teste 1:1 [5abb47da, p. 7, 11-12].
- X² = Σ (fo - fe)² / fe, com graus de liberdade = nº de classes - 1 (menos parâmetros estimados). Regra: X² calc > X² tab leva à rejeição da proporção [5abb47da, p. 17-18; b1b05f0c, p. 19-24].
- Teste de independência: frequência esperada de cada célula = (total da linha x total da coluna) / N [b1b05f0c, p. 21-23].
- Número de genótipos com a alelos: a(a+1)/2 [7603a4d7, p. 1].
- Recombinação: c = (Σ recombinantes / total) x 100, em % ou centimorgan [8f4e0b4b, p. 9].
- Coincidência = % de duplos observados / % de duplos esperados; interferência = 1 - coincidência [teste de 3 pontos, p. 7-9].
- Gametas com c: (1-c)/2 para cada parental e c/2 para cada recombinante [8f4e0b4b, p. 7].
- Número de genótipos com n locos e m alelos: [m(m+1)/2]^n [c4d2c76f, p. 10].
- Frequência de homozigoto dominante em F2 de n pares: (1/4)^n [c4d2c76f, p. 7-9].
- Médias de F1 e F2 para aditividade: F1 = (P1 + P2)/2 [f53f1767, p. 2-3].
- Heterose: h = F1 - (PA + PB)/2 [f53f1767, p. 3].
- Herdabilidade no sentido amplo: h² = variância genética / variância fenotípica total; variância ambiental média = (s²PA + s²PB + s²F1)/3 [f53f1767, p. 5-6].
- Ganho genético: g = h² x ds [f53f1767, p. 8].
- Hardy-Weinberg: p² + 2pq + q² = 1; p = P + Q/2; q = R + Q/2 [bd01978f, p. 6-11].
- Seleção contra recessivos: P' = (n1)/M, Q' = (n2)/M, R' = 0, com M = n1 + n2 [bd01978f, p. 15-16].
- Procedimento de cruzamento-teste para ordenar genes e medir distâncias: teste dos três pontos, com as três combinações de duplo e simples crossing-over [teste de 3 pontos, p. 2-5].

## Questões de prova e exercícios

Temas recorrentes (Lista de Exercícios I, LGN0215 [778484d8, p. 1-2]): definições de genótipo, fenótipo, gene, alelo, homozigoto, heterozigoto e das segregações gamética e zigótica; segregação e distribuição independente de Mendel; número de fenótipos com dominância e sem dominância; cruzamento-teste do milho liso e enrugado; cor do grão de trigo com dois genes (R e B, com 9:6:1 em F2); tipos de interação alélica e exemplos bioquímicos de epistasia; autoincompatibilidade em pomar de ameixeira (plantar mais de uma cultivar favorece a frutificação); ligação gênica (como verificar, ligação completa e parcial, c = 0, 0,5 e 0 < c < 0,5, cálculo de c); ervilha com 12 unidades de mapa entre cor de flor e forma do pólen; gametas de Ab/aB com e sem recombinação; gametas de AB/ab com recombinação; ordem de três genes em milho (C, Sh, Wx) com progênies de cruzamento-teste.

Respostas que constam no final da lista (numeração como no original): cruzamento de milho com X² = 0,0629 (não significativo, dominância completa, 3:1); cruzamento-teste com X² = 1,428 (não significativo); trigo, F1 100% vermelho e F2 em 9:6:1 (vermelho, marrom, branco); ervilha, classes 44%, 44%, 6%, 6%. A resposta do milho de três genes traz a ordem C Sh Wx com distâncias 3,25 e 29,2, e total 31,4, que não fecham entre si: [ilegível], conferir no original.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| acb7f4ca | LGN0215-Turmas_3_e_4-Aula01-Importancia_da_Genetica.pdf | aula sobre importância da genética para a agricultura | integral |
| 5abb47da | LGN0215-Turmas_3_e_4-Aula02-Heranca_monogenica.pdf | aula sobre herança monogênica e 1ª lei | integral |
| 7603a4d7 | LGN0215-Turmas_3_e_4-Aula03-Alelismo_Multiplo.pdf | aula sobre alelos múltiplos e autoincompatibilidade | integral |
| 48574bc6 | LGN0215-Turmas_3_e_4-Aula03-Pratica -Mamao-Genes_Letais.pdf | prática com mamão e alelos letais | integral (várias páginas são só figuras; sem texto além dos quadros) |
| b1b05f0c | LGN0215-Turmas_3_e_4-Aula04-Segunda_Lei.pdf | aula sobre 2ª lei, epistasia e testes estatísticos | integral (2 páginas sem texto) |
| 8f4e0b4b | LGN0215-Turmas_3_e_4-Aula05-Ligacao.pdf | aula sobre ligação gênica e mapeamento | integral (1 página sem texto) |
| d0c4d1d5 | LGN0215-Turmas_3_e_4-Aula06-Teste_de_3_Pontos.pdf | aula sobre teste dos três pontos | integral |
| bee1e01b | LGN0215-Turmas_3_e_4-Aula07-Mutacao.pdf | aula sobre mutação e poliploidia | integral (6 páginas sem texto) |
| 93c4a3d2 | LGN0215-Turmas_3_e_4-Aula08-Heranca_Extra-cromossomica.pdf | aula sobre herança extracromossômica | integral (5 páginas sem texto) |
| c4d2c76f | LGN0215-Turmas_3_e_4-Aula12-Genetica_Quantitativa_I.pdf | aula sobre genética quantitativa e ação gênica | integral (algumas páginas só com figura) |
| f53f1767 | LGN0215-Turmas_3_e_4-Aula12-Genetica_Quantitativa_II.pdf | aula sobre médias, variâncias, heterose e herdabilidade | integral |
| bd01978f | LGN0215-Turmas_3_e_4-Aulas09_e_10-Genetica_de_Populacoes.pdf | aulas sobre frequências, Hardy-Weinberg e seleção | integral |
| 778484d8 | LGN0215-Turmas_3_e_4-Lista_de_Exercicios.pdf | lista de exercícios com respostas no final | integral |

Os documentos são versões da mesma turma e não há cópias. Cada aula é um arquivo separado.

## Termos de busca

genética mendeliana, 1ª lei de Mendel, 2ª lei de Mendel, segregação gamética, segregação zigótica, dominância completa, dominância incompleta, codominância, sobredominância, epistasia, interação alélica, interação não alélica, alelos múltiplos, autoincompatibilidade gametofítica, autoincompatibilidade esporofítica, ligação gênica, crossing-over, recombinação, centimorgan, teste dos três pontos, interferência, coincidência, mutação gênica, mutação somática, mutação germinativa, aberração cromossômica, poliploidia, autotetraploide, alopoliploidia, alelos letais, mamão, herança extracromossômica, citoplasma, macho-esterilidade citoplasmática, mtDNA, plastídeos, *Mirabilis*, genética quantitativa, herdabilidade, heterose, ganho genético, Hardy-Weinberg, seleção natural, seleção artificial, teste qui-quadrado, milho híbrido, algodão poliploide, banana triploide, melancia triploide

{% endraw %}

[← disciplinas](./) · [painel](../)
