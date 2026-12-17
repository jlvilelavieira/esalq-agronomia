---
layout: default
title: "Estatistica Geral: resumo do acervo (parte 2 de 4)"
description: "Pasta de origem: ESALQ/Estatistica Geral/Estatística Geral (subpastas 2007 e 2008) e ESALQ/Estatistica Geral (arquivos avulsos) · 13 documentos neste…"
---

# Estatistica Geral: resumo do acervo (parte 2 de 4)

{% raw %}

Pasta de origem: `ESALQ/Estatistica Geral/Estatística Geral` (subpastas 2007 e 2008) e `ESALQ/Estatistica Geral` (arquivos avulsos) · 13 documentos neste resumo · período do material: 2002, 2005, 2007 e 2008 (datas dos documentos e das fontes citadas)

## Visão geral

Este bloco reúne a parte 2 da disciplina Estatística Geral (código LCE0211, ESALQ). Cobre probabilidade básica com variáveis aleatórias discretas (Aula 8 e Aula 9, do Prof. Dr. Vitor Ozaki, 2007), a estatística descritiva com tabelas, gráficos e medidas resumo (transparências de Silvio Sandoval Zocchi, agosto de 2008) e material de apoio sobre construção de distribuições de frequência e medidas de posição e dispersão (documentos "google 1" e "Google 2 - descritiva" e uma apostila do Ministério da Saúde, de Gleice Margarete de Souza Conceição, Airlane Pereira Alencar e Gizelton Pereira Alencar).

Há também planilhas de dados de listas de exercício de 2008 (Dados_Lista_1 e Dados_Lista_2) e um questionário aplicado aos alunos em 2008, em .doc e .xls. O .xls traz respostas individuais, que não foram copiadas.

Temas mais bem cobertos: valor esperado, variância e distribuições discretas (binomial, Bernoulli, uniforme); tipos de variável e tabelas de frequência; gráficos para dados brutos e agrupados; medidas de dispersão com exemplos resolvidos. Aparecem só de passagem: diversidade de Shannon-Wiener (um bloco de transparências), histograma de classes desiguais (um exemplo) e os critérios de Scott e Oliveira para o número de classes.

## Conteúdo por tema

### Variáveis aleatórias discretas e valor esperado

Variável aleatória (v.a.) é uma função que associa números reais aos resultados de um experimento: descreve os resultados "por meio de números ao invés de palavras" e permite tratamento matemático [02d9e5f1, p. 16-17]. A distribuição de probabilidade de uma v.a. discreta é o conjunto de pares (x, P(x)), com soma das probabilidades igual a 1 [02d9e5f1, p. 8, 11].

Exemplo de referência: duas extrações sem reposição de uma urna com 2 bolas cinzas e 3 verdes, com X = número de bolas verdes. Resultado: P(X=0) = 1/10, P(X=1) = 6/10, P(X=2) = 3/10 [02d9e5f1, p. 5-8]. No lançamento de duas moedas, Y = número de caras: P(0) = 1/4, P(1) = 1/2, P(2) = 1/4 [02d9e5f1, p. 10-13].

Valor esperado de v.a. discreta: E(X) = Σ x_i · p_i [02d9e5f1, p. 28]. Variância: V(X) = Σ [x_i − E(X)]² · p_i, equivalente a V(X) = E(X²) − E²(X) [02d9e5f1, p. 29, 32]. Desvio padrão: raiz quadrada da variância [02d9e5f1, p. 30].

Propriedades: E(aX + b) = aE(X) + b; V(aX + b) = a²V(X); E[g(X)] = Σ g(x_i)p(x_i) [02d9e5f1, p. 31]. Para v.a. independentes, E[X ± Y] = E[X] ± E[Y] e V[X ± Y] = V(X) ± V(Y); além disso V(k) = 0, V(kX) = k²V(X), V(X + k) = V(X) e CV = σ/μ [9675a4f3, p. 3-4].

Função de distribuição acumulada: F(x) = P(X ≤ x), com domínio nos reais e contradomínio [0, 1] [02d9e5f1, p. 33-34]. No exemplo do empresário, os degraus são F(x) = 0 para x < −5; 0,19 para −5 ≤ x < 5; 0,21 para 5 ≤ x < 10; 0,44 para 10 ≤ x < 15; 1 para x ≥ 15 [02d9e5f1, p. 35]. Esses valores vêm da tabela do slide, na extração do texto.

### Exemplo do empresário (montagem de produto com esfera e cilindro)

Dois fornecedores (F1 cilindro, F2 esfera) fornecem peças classificadas como bom (B), longo (L) ou curto (C). Probabilidades: F1 — B 0,80, L 0,10, C 0,10; F2 — B 0,70, L 0,20, C 0,10 [02d9e5f1, p. 19-20]. Conjunto com peça curta é sucata, vendida a $ 5,00. Peça longa é recuperada com custo adicional de $ 5,00. Preço de venda do conjunto: $ 25,00 [02d9e5f1, p. 21].

Distribuição do lucro por conjunto (X): 15 com prob. 0,56 (BB); 10 com 0,23 (BL ou LB); 5 com 0,02 (LL); −5 com 0,19 (combinações com C) [02d9e5f1, p. 23-26]. Lucro médio: 9,85. Variância: 57,23. Desvio padrão: 7,57 [02d9e5f1, p. 27, 30].

### Distribuições discretas: uniforme, Bernoulli e binomial

Uniforme discreta: P(X = x_i) = 1/k para todo i. E(X) = (1/k) Σ x_i; V(X) = (1/k) Σ x_i² − μ². Exemplo do dado: E(X) = 3,5 e V(X) = 35/12 (escrito como 2,9 no slide) [9675a4f3, p. 6-8].

Bernoulli: X assume 0 ou 1, com P(X = 1) = p e P(X = 0) = 1 − p, 0 < p < 1. Função de probabilidade: P(X = x) = p^x (1 − p)^(1−x). E(X) = p; V(X) = p(1 − p) [9675a4f3, p. 11-14]. Notação X ~ Ber(p). Exemplo: dado lançado, sucesso = face 5: P(X=1) = 1/6, V(X) = 5/36 [9675a4f3, p. 16].

Binomial: X = número de sucessos em n ensaios de Bernoulli independentes, com p constante [9675a4f3, p. 17-28]. Função de probabilidade: P(X = x) = C(n, x) p^x (1 − p)^(n−x), x = 0, 1, …, n [9675a4f3, p. 29]. E(X) = np; Var(X) = np(1 − p) [9675a4f3, p. 30]. Para n = 3 e p = 1/2: P(0) = 1/8, P(1) = 3/8, P(2) = 3/8, P(3) = 1/8 [9675a4f3, p. 24].

Exemplos da aula: sementes germinadas com p = 0,2 em amostra de 10 [9675a4f3, p. 31-33] (a conta da probabilidade de 3 germinações está ilegível na extração: [ilegível]). Dez peças extraídas com reposição de lote com 10% de defeituosas: P(X = 10) = (1/10)^10; E(X) = 1; V(X) = 0,9 [9675a4f3, p. 34-35].

### Tipos de variável e tabelas de frequência

Variável qualitativa (nominal ou ordinal) ou quantitativa (discreta ou contínua). Nominal: sem ordem natural. Ordinal: ordem natural. Discreta: valores finitos ou enumeráveis, geralmente contagens. Contínua: intervalos de reais, geralmente mensurações [9675a4f3, p. 2-4; e1e415ae, p. 2-4; 6c8f983f, p. 2].

Tabela de frequências: lista os valores e suas frequências absolutas (n_i), relativas (f_i = n_i/n) e, para variáveis ordinais ou quantitativas, acumuladas [6c8f983f, p. 3]. Para variável contínua, agrupam-se os dados em classes [6c8f983f, p. 3; 1c5a8e82, p. 14].

Tabelas conjuntas e condicionais: duas variáveis em tabela cruzada, com frequências relativas totais, por linha e por coluna [e1e415ae, p. 9-12]. Exemplo: frequências de 52 alunos segundo a frequência de ir a festas e de beber durante o primeiro semestre de 2007 [e1e415ae, p. 13].

### Construção de distribuição de frequência (número de classes, amplitude e limites)

Número de classes (k), conforme os documentos:
- Sturges: k = 1 + 3,3 log n [1c5a8e82, p. 7; b45b1621, p. 6]. Outro slide dá k = 1 + 3,22 log10 n [e1e415ae, p. 8]. Os dois coeficientes aparecem nos documentos; registre ambos.
- Raiz quadrada: k = √n [1c5a8e82, p. 7; e1e415ae, p. 8].
- Potência de 2: menor k tal que 2^k ≥ n [1c5a8e82, p. 7-8].
- Oliveira (1994): k = √n para n ≤ 100; k = 5 log n para n > 100 (a fórmula tem trecho ilegível na extração) [b45b1621, p. 6].
- Scott (1979): fórmula com A (amplitude total), s (desvio padrão) e n; a expressão está ilegível na extração: [ilegível] [b45b1621, p. 6].
- "Bom senso" (1c5a8e82, p. 8): de 5 a 10 classes para até 50 dados; de 15 a 30 para 301 a 500 dados.

Amplitude total: A = x_max − x_min [1c5a8e82, p. 9; b45b1621, p. 6]. Amplitude de classe: h = A/k, arredondada [1c5a8e82, p. 9]. Em b45b1621 a amplitude usada é c = A/(k − 1) [b45b1621, p. 6-7].

Exemplo de b45b1621 (20 observações de peso de adolescentes, A = 60 − 41 = 19): k = √20 = 4,47, arredondado para 5 classes; c = 19/4 = 4,75, arredondado para 5; limite inferior da primeira classe = menor valor − c/2 = 38,5 [b45b1621, p. 6-7]. Classes: 38,5|—43,5 (3); 43,5|—48,5 (4); 48,5|—53,5 (7); 53,5|—58,5 (4); 58,5|—63,5 (2) [b45b1621, p. 7].

Exemplo de 1c5a8e82 (18 alturas de 1,60 a 1,88 m): k = 5 pela regra de Sturges; h = 0,28/5 = 0,056, arredondado para 0,06 m. Ajuste simétrico das pontas, para que as classes cubram todos os dados: 1,59−1,65; 1,65−1,71; 1,71−1,77; 1,77−1,83; 1,83−1,89 (frequências 1, 1, 10, 4, 2) [1c5a8e82, p. 12-14].

Limites de classe: notação [x; y) (fechado à esquerda, aberto à direita). Limites mistos, fechados em um extremo e abertos no outro, aparecem em b45b1621 [b45b1621, p. 5; 1c5a8e82, p. 10].

Ponto médio de classe: x_k = L_inf + (L_sup − L_inf)/2; hipótese tabular básica: todos os valores da classe são iguais ao ponto médio [1c5a8e82, p. 10; b45b1621, p. 6].

Classes de amplitudes desiguais: o histograma usa densidade de frequência (frequência ÷ amplitude), para que as áreas sejam proporcionais às frequências. Exemplo da densidade relativa (dfr = Fr / c) com 900 propriedades rurais de MG: 0,010000; 0,002800; 0,001100; 0,000300; 0,000031 [b45b1621, p. 10-11; 6c8f983f, p. 6; 1c5a8e82, p. 20-21]. Histograma com altura igual à frequência, em classes desiguais, é descrito como erro [0f7460cf, p. 16].

### Representação gráfica

Dados brutos e pequenos conjuntos (n ≤ 15): gráfico de pontos e diagrama de ramo e folhas, que preserva os dados originais [0f7460cf, p. 3, 6-9]. Exemplos de ramo e folhas: comprimentos de asas de insetos (legenda 13|8 = 13,8 mm) e eficiência biológica [0f7460cf, p. 6-8].

Dados agrupados: histograma (n ≥ 30), polígono de frequências (unindo pontos médios), ogiva de Galton crescente ou decrescente (frequências acumuladas nos limites das classes) [0f7460cf, p. 17-22; b45b1621, p. 12-13].

Dados qualitativos: gráfico de barras, gráfico de setores (pizza), barras horizontais para muitas categorias [0f7460cf, p. 26-30; 6c8f983f, p. 4-5; b45b1621, p. 2-3]. Gráfico de Pareto com frequências acumuladas [1c5a8e82, p. 23].

Gráfico de dispersão (X, Y): pares (x_i, y_i) para duas variáveis quantitativas. Quando Y varia no tempo, é série temporal e os pontos são unidos por linhas [0f7460cf, p. 11-13; 6c8f983f, p. 10].

Regras gerais: todo gráfico tem título e escalas; legendas são opcionais [b45b1621, p. 9-10]. Ogiva "abaixo de" e "acima de" conforme o lado da acumulação [b45b1621, p. 13].

### Medidas de posição

Média aritmética: soma das observações dividida por n [6c8f983f, p. 6]. Média ponderada para dados agrupados: x̄ = Σ(x·f)/Σf, usando pontos médios de classe. Exemplo de 18 alturas: x̄ = 31,62/18 = 1,76 m [1c5a8e82, p. 25-28].

Mediana: valor central dos dados ordenados; média dos dois centrais se n for par [6c8f983f, p. 6]. Em dados agrupados, a posição é L_x = n/2 e Md = L_inf + (L_x − F_ant) · h / f_i [1c5a8e82, p. 34]. Exemplo com Md = 10,67 e Q3 = 15,82 pelo método de proporcionalidade [1c5a8e82, p. 36-38].

Moda: valor mais frequente (dados discretos). Em classes, a moda bruta é o ponto médio da classe modal. Métodos de King, Czuber e Pearson (Mo = 3Md − 2x̄) [1c5a8e82, p. 29-33].

Percentis e quartis em dados agrupados: posição L_Px = (K/100) · n; valor por interpolação na classe do percentil [1c5a8e82, p. 35, 39-40]. Quartis em dados brutos: Q1 e Q3 são os valores que deixam um quarto e três quartos dos dados abaixo, respectivamente [6c8f983f, p. 7].

### Medidas de dispersão

- Amplitude total: x_max − x_min. Muito sensível a valores extremos. Uvas Niágara, produtor 7: 1,80 − 0,50 = 1,30 N; produtor 58: 1,28 − 0,44 = 0,84 N [a30519c4, p. 3-4].
- Amplitude interquartílica (AIQ = Q3 − Q1), pouco afetada por extremos. Produtor 7: Q1 = 0,655 N, Q3 = 0,880 N, AIQ = 0,225 N. Produtor 58: Q1 = 0,780 N, Q3 = 1,100 N, AIQ = 0,320 N [a30519c4, p. 4-5].
- Desvio absoluto médio: Dm = (1/n) Σ |x_i − x̄|. Exemplos com a Tabela 7 (diâmetro vertical de Hibiscus): Controle x̄ = 62,6 cm, Dm = 5,5; Clormequat x̄ = 35,8, Dm = 2,1; Uniconazole x̄ = 32,8, Dm = 2,4; Daminozide x̄ = 67,3, Dm = 7,3 [a30519c4, p. 6-7].
- Variância amostral: s² = Σ(x_i − x̄)²/(n − 1) = [Σx² − (Σx)²/n]/(n − 1). Controle de Hibiscus: s² = 45,98 cm²; Clormequat: 7,36 cm²; Uniconazole: 10,79 cm²; Daminozide: 75,64 cm² [a30519c4, p. 8-10].
- Variância em tabela de frequências: s² = [Σ f_j x_j² − (Σ f_j x_j)²/n] / (n − 1). Exemplo: semeadora manual A, sementes por golpe (n = 150): x̄ = 326/150 = 2,173 sementes; s² = 0,721 sementes² [a30519c4, p. 11-14].
- Desvio padrão: s = √s². No exemplo da semeadora A, s = 0,849 sementes [a30519c4, p. 17]. Regra de bolso para distribuição em sino: cerca de 95% dos dados em [x̄ − 2s; x̄ + 2s] [a30519c4, p. 17].
- Coeficiente de variação: CV = s/x̄ · 100%. Exemplo: altura (média 172,8 cm, DP 12,1) CV = 7,0%; peso (média 68,1 kg, DP 9,82) CV = 14,4%. O peso é mais variável em termos relativos [a30519c4, p. 18].

### Boxplot e dados atípicos

Boxplot: caixa de Q1 a Q3 com traço na mediana; "bigodes" até os valores mais extremos que não são atípicos; atípicos são valores fora de [Q1 − 1,5·AIQ; Q3 + 1,5·AIQ] [a30519c4, p. 22-25; 6c8f983f, p. 8]. No exemplo das uvas, o produtor 7 tem um valor atípico (1,80 N); o produtor 58 não tem [a30519c4, p. 25]. O boxplot informa posição, dispersão, assimetria, caudas e valores discrepantes [6c8f983f, p. 8].

Forma da distribuição: simétrica; assimétrica à esquerda ou à direita; unimodal, bimodal ou multimodal. Relação entre média, mediana e moda: em assimetria à direita, média > mediana > moda; em assimetria à esquerda, a ordem se inverte [0f7460cf, p. 10-11; 1c5a8e82, p. 43-44; a30519c4, p. 26].

### Diversidade (variável qualitativa)

Índice de diversidade de Shannon-Wiener: H' = log n − (1/n) Σ f_j log f_j, para variável qualitativa; máximo H'_max = log k. Índice de equitabilidade J = H'/log k [a30519c4, p. 19-20]. Exemplo de moradia de 162 alunos (42 mulheres, 120 homens): H' = 0,583 (feminino) e 0,580 (masculino); J = 0,833 e 0,830 [a30519c4, p. 19-20]. Exercício sobre odor do abacaxi (variedades Cayenne e Pérola): H' = 0,621 e 0,609; J = 0,889 e 0,872. Resultado: dispersões semelhantes [a30519c4, p. 22].

### Histograma de dados em classes e interpretação

Histograma de forma sino: média no centro, frequência máxima no meio, queda gradual para os extremos; processo geralmente sob controle, só com causas comuns [1c5a8e82, p. 45-46]. Assimétrico: média fora do centro, queda abrupta de um lado; ocorre quando a variável não pode assumir valores altos (ou baixos) [1c5a8e82, p. 47]. A interpretação continua em páginas não lidas de 1c5a8e82 (ver Documentos lidos).

### Dados das listas de exercício de 2008

Dados_Lista_1_2008 e Dados_Lista_2_2008 trazem dados brutos para exercícios: peso, volume e densidade de 43 amostras (Tabela 2 de Lista 1); contagens de morangos (72 valores); resistência de uvas Niágara da safra de 2002 (produtores 7 e 58); tratamentos pasteurizado e lavado com valores de 0,06 a 0,38 (Tabela 6 de Lista 2); diâmetro vertical de Hibiscus sob 4 tratamentos (Tabela 7); série de 15 datas de 2002 com acidez, pH, Brix, açúcares e clorofila de uvas (Tabela 9); e contagens de nematoides de solo antes e depois do plantio, em 8 áreas (Tabela 10). A extração não traz enunciados para essas planilhas.

## Números, tabelas e recomendações

Número de nematoides de solo, por gênero e época (Transparências de descrição gráfica, Tabela 10; e Dados_Lista_2, Tabela 10):

| Gênero | Antes do plantio | Depois da colheita | Total |
|---|---|---|---|
| Helicotylenchus | 13972 | 29997 | 43969 |
| Pratylenchus | 1312 | 1924 | 3236 |
| Mesocriconema | 2044 | 1164 | 3208 |
| Trichodorus | 1088 | 970 | 2058 |
| Scutellonema | 720 | 980 | 1700 |
| Total | 19316 | 35487 | 54803 |

Fonte: [0f7460cf, p. 24]; [a30519c4, p. 21]; [a391f79e, Tabela 10].

Número de classes pela descrição tabular: k = √n ou k = 1 + 3,22 log10 n [e1e415ae, p. 8]. Histograma para n ≥ 30; diagrama de ramo e folhas para n ≤ 15 [0f7460cf, p. 3, 18].

Critério de dados atípicos: valores fora de [Q1 − 1,5·AIQ; Q3 + 1,5·AIQ] [a30519c4, p. 24; 6c8f983f, p. 8].

Uvas Niágara (safra de 2002, categoria I), resistência em N: produtor 7, Md = 0,760 N; produtor 58, Md = 0,860 N [a30519c4, p. 25].

Eficiência biológica de cogumelo Pleurotus sajor-caju (transparências de descrição gráfica, Tabela 6): pasteurizado com valores de 6% a 26%; lavado com valores de 11% a 38% [0f7460cf, p. 4]. A tabela não identifica a medida; as linhas são só rótulos.

## Fórmulas e métodos

- E(X) = Σ x_i p_i; V(X) = Σ (x_i − E(X))² p_i = E(X²) − E²(X); DP = √V [02d9e5f1, p. 28-32].
- Binomial: P(X = x) = C(n, x) p^x (1 − p)^(n − x); E = np; V = np(1 − p) [9675a4f3, p. 29-30].
- Bernoulli: E = p; V = p(1 − p) [9675a4f3, p. 14].
- Uniforme discreta: P(X = x_i) = 1/k; E = Σ x_i / k; V = Σ x_i²/k − μ² [9675a4f3, p. 6-7].
- Amplitude total A = x_max − x_min; amplitude de classe h = A/k (arredondada); ponto médio x_k = (L_inf + L_sup)/2 [1c5a8e82, p. 9-10].
- Mediana em dados agrupados: Md = L_inf + (n/2 − F_ant) · h / f_i [1c5a8e82, p. 34].
- Percentil: L_Px = (K/100) · n [1c5a8e82, p. 35].
- Desvio padrão em dados agrupados: s = √{[n Σ f x² − (Σ f x)²] / [n (n − 1)]} [1c5a8e82, p. 42].
- Variância amostral (dados brutos): s² = [Σ x_i² − (Σ x_i)²/n] / (n − 1) [a30519c4, p. 9].
- Dm = (1/n) Σ |x_i − x̄| [a30519c4, p. 6].
- CV = (s/x̄) · 100% [a30519c4, p. 18].
- Shannon-Wiener: H' = log n − (1/n) Σ f_j log f_j; equitabilidade J = H'/log k [a30519c4, p. 19].
- Densidade de classe: dfr = Fr / c; densidade = frequência ÷ amplitude da classe [b45b1621, p. 10; 1c5a8e82, p. 20].
- Interpolação em frequências acumuladas: f(50) = 7 + (50 − 48,5)/(53,5 − 48,5) · (14 − 7) = 9,1 [b45b1621, p. 9].

## Questões de prova e exercícios

Os documentos não trazem provas nem gabaritos. Trazem exercícios e exemplos resolvidos:
- Calcular E(X), V(X) e a distribuição de lucro do exemplo do empresário; a resposta consta: E = 9,85; V = 57,23; DP = 7,57 [02d9e5f1, p. 27, 30].
- Binomial com p = 1/2, n = 3; binomial com n = 10 e p = 0,1 (exemplo resolvido) [9675a4f3, p. 24, 34-35].
- Calcular média e variância das semeadoras B, C e D (sem gabarito) [a30519c4, p. 15].
- Comparar diversidade de gêneros de nematoides antes e depois do plantio (sem gabarito) [a30519c4, p. 21].
- Qual variedade de abacaxi tem odor menos variável (resposta: dispersões semelhantes; H' 0,621 e 0,609) [a30519c4, p. 22].
- Exercícios da apostila (Ministério da Saúde): distribuição de frequências de sexo; medidas de idade do sexo masculino; boxplot de peso por sexo; histograma e quartis de ganho de peso de suínos; frequência cardíaca de funcionários; efeito de soma e de multiplicação constante sobre média e DP; comentários sobre média e mediana [6c8f983f, p. 12-18]. Os dados desses exercícios são de alunos ou de amostras e não foram copiados. Não há gabarito.
- Transparências de descrição gráfica, exercícios: (1) cogumelo Pleurotus; (2) retardantes de crescimento em Hibiscus; (3) resistência de uvas Niágara [0f7460cf, p. 3, 5, 9]. Os enunciados trazem perguntas de interpretação; não há gabarito.
- Classificar variáveis (peso, número de sementes, nota de sabor, classe social, altura, germinação em %, área infestada em %, teor de colesterol etc.) em qualitativa nominal, ordinal, discreta ou contínua [e1e415ae, p. 4-5].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 02d9e5f1 | Aula 8.pdf | aula sobre variáveis aleatórias discretas (Ozaki, 2007) | integral |
| 9675a4f3 | Aula 9.pdf | aula sobre distribuições discretas (uniforme, Bernoulli, binomial) (Ozaki, 2007) | integral |
| 724ecdd6 | Dados_Lista_1_2008.xls | dados brutos de peso, volume, densidade, contagens e uvas | integral |
| a391f79e | Dados_Lista_2_2008.xls | dados brutos de tratamentos, Hibiscus, uvas (safra de 2002) e nematoides de solo | integral |
| ade6acb9 | Questionario_Est_Ger_2008.doc | formulário em branco do questionário aplicado aos alunos (2008); sem conteúdo aproveitável além da lista de perguntas | integral |
| 34827986 | Questionario_Est_Ger_2008.xls | respostas individuais de alunos ao questionário de 2008; não copiadas por serem dados pessoais; sem conteúdo aproveitável além da lista de variáveis | parcial (até a linha 112 de 171) |
| ce94178f | Tabelas_no_Excel.pdf | instruções para tabela dinâmica no Excel (Zocchi, 2008) | integral |
| 0f7460cf | Transp_Descr_Grafica_2008.pdf | transparências sobre descrição gráfica (Zocchi, 2008) | integral |
| e1e415ae | Transp_Descr_Tabular_2008.pdf | transparências sobre variáveis e descrição tabular (Zocchi, 2008) | integral |
| a30519c4 | Transp_Med_Disp_2008.pdf | transparências sobre medidas de dispersão (Zocchi, 2008) | integral |
| 6c8f983f | apostila_estatistica.pdf | apostila do Ministério da Saúde (Conceição, Alencar e Alencar), de curso de epidemiologia | integral |
| 1c5a8e82 | google 1.pdf | material sobre distribuição de frequência, histogramas, medidas de posição e dispersão em dados agrupados | parcial (até a linha 2224 de 2518, cerca da página 48 de 55) |
| b45b1621 | Google 2 - descritiva.pdf | material de estatística descritiva: séries, tabelas, classes, ogiva, polígono | integral |

## Termos de busca

estatística descritiva; variável aleatória discreta; valor esperado; esperança matemática; variância; desvio padrão; distribuição binomial; distribuição de Bernoulli; distribuição uniforme discreta; função de distribuição acumulada; número de classes Sturges; amplitude interquartílica; boxplot; coeficiente de variação; desvio absoluto médio; diversidade de Shannon-Wiener; histograma; polígono de frequências; ogiva de Galton; mediana agrupada; moda Czuber King Pearson; tabela de frequências; densidade de frequência; dados atípicos; Hibiscus retardante de crescimento; uva Niágara; Pleurotus cogumelo; nematoides de solo; semeadora manual; tabelas dinâmicas Excel

{% endraw %}

[← disciplinas](./) · [painel](../)
