---
layout: default
title: "Estatistica Geral: resumo do acervo (parte 3 de 4)"
description: "Pasta de origem: ESALQ/Estatistica Geral/ · 18 documentos neste resumo · período do material: 1996 a 2014 (plano de ensino do 1º semestre de 2014 e notas…"
---

# Estatistica Geral: resumo do acervo (parte 3 de 4)

{% raw %}

Pasta de origem: `ESALQ/Estatistica Geral/` · 18 documentos neste resumo · período do material: 1996 a 2014 (plano de ensino do 1º semestre de 2014 e notas de 2014; texto histórico de 2004; datas de modificação de 2008 e 2014)

## Visão geral

Disciplina LCE 0211 (Estatística Geral) da ESALQ/USP. A pasta tem notas de aula, listas de exercícios (1 a 6), uma prova de introdução, o plano de ensino de 2014, um texto histórico e um script em R. Autoria que consta nos documentos: Idemauro Antonio Rodrigues de Lara (notas de Aula 1 e de medidas descritivas, e as listas 1 a 6); Renata Alcarde, também grafada Renata Alcarde Sermarini (notas de Introdução e de Estimação, 2014). O plano de ensino de 2014 lista ainda Roseli Aparecida Leandro e Edwin Moises Marcos Ortega como professores de outras turmas. O livro-base citado nas listas é Andrade e Ogliari, *Estatística para as Ciências Agrárias e Biológicas* (edições de 2007 e 2010); o texto histórico é de José Maria Pompeu Memória (Embrapa, 2004).

Temas mais bem cobertos: estatística descritiva (tendência central, dispersão, forma da distribuição), probabilidade (eventos, condicional, independência, problemas de tipo Bayes), variáveis aleatórias discretas e contínuas, e intervalos de confiança para média e proporção. Aparecem só de passagem, nas listas e no plano, sem nota de aula própria: regressão e correlação linear simples, tabelas de contingência com qui-quadrado, e testes de hipóteses. Amostragem tem conceitos nas notas e exercícios nas listas.

## Conteúdo por tema

### Fundamentos: população, amostra e variáveis

Estatística descritiva sintetiza o fenômeno em estudo; a inferência generaliza resultados com grau de confiabilidade para a tomada de decisão. A ligação entre as duas é a teoria das probabilidades [bb51a852, p. 5-6]. Definições citadas no material: estatística é o estudo das populações, das variações e dos métodos de redução dos dados (Fisher); são técnicas para tomada de decisão sob incerteza (Vieira, 1986); envolve coletar, organizar, descrever, analisar e interpretar dados de experimentos ou de estudos observacionais (Barbetta, Reis e Bornia, 2004) [bb51a852, p. 4]. Estatística é parte da matemática aplicada que busca conclusões com base em dados observados [ff540217, p. 2].

População é o conjunto de elementos com uma ou mais características comuns cujo comportamento interessa. Recenseamento é a coleta de dados de toda a população. O censo é limitado por população infinita, custo, tempo, processos destrutivos e valor científico [bb51a852, p. 7-8; ff540217, p. 9-10]. Amostra é um subconjunto não vazio da população; amostragem é o conjunto de técnicas para obtê-la [bb51a852, p. 9; ff540217, p. 11]. Parâmetro é valor ou medida da população, em geral desconhecido; estimativa é o valor calculado na amostra [bb51a852, p. 10; ff540217, p. 11]. Exemplo do material: anemia em crianças de 5 a 7 anos, população de 12.000, amostra de 600 [bb51a852, p. 12].

Estudo observacional (levantamento) observa o fenômeno como ocorre. No experimento, as observações são feitas sob condições controladas, com tratamentos aplicados para determinar relações de causa e efeito. Exemplos: produção de milho sob doses de nitrogênio, mortalidade de insetos sob inseticidas [ff540217, p. 4-5].

Variáveis: qualitativa nominal (sem ordem: Id, Gênero, Fuma) e qualitativa ordinal (com ordem natural: Toler, OpRucas). Quantitativa discreta são contagens (Irmãos); quantitativa contínua são mensurações em intervalo de reais (Idade, Alt, Peso, Exerc) [ff540217, p. 16-23; bb51a852, p. 21-22]. O questionário de aula usado como exemplo tem essas variáveis; nenhum dado de aluno é reproduzido aqui.

Amostragem nas listas: aleatória simples, sistemática (ex.: selecionar 40 elementos de 600 com intervalo de sorteio) e estratificada (ex.: 10 produtores de uma população de 50 com estratos de 10 pequenos, 15 médios e os demais grandes) [376fd1c1, p. 1-2; e7d87ff6 é a lista de entrega do cap. 2]. Amostragem com tabela de números aleatórios ou computador para 15 quadrantes de 100 [376fd1c1, p. 2].

### Estatística descritiva: tendência central

Média aritmética: soma dos valores dividida por n. Exemplo: produção média diária de leite de 10 produtores, 10,48 kg; sem o maior valor (15,00), 9,97 kg. A média é muito afetada por valores extremos e deve ser usada com cuidado em distribuições assimétricas [5821a4c4, p. 3-4]. Média de dados em tabela de frequências: Σ fi·xi / Σ fi. Exemplo: 2,11 recipientes com larvas de dengue por domicílio (n = 45) [5821a4c4, p. 5-6]. Média de dados em classes usa o ponto médio de cada classe; exemplo de comprimento de asas de inseto, 5,55 mm (n = 40) [5821a4c4, p. 7-8].

Mediana: valor central do rol; com n par, média dos dois centrais. Exemplo do leite: 9,925 kg [5821a4c4, p. 9-10]. Mediana de classes: md = ℓmd + ((n/2 − F(md−1)) / f_md) · h_md; exemplo de asas de inseto, 5,25 mm [5821a4c4, p. 12-13]. A mediana é pouco afetada por extremos.

Moda: valor ou atributo de maior frequência. Exemplo do leite: 9,90 kg. Em classes, identifica-se a classe modal; pelo critério de Czuber, mo = ℓmo + Δ1/(Δ1 + Δ2) · h_mo, com Δ1 = f_mo − f_(mo−1) e Δ2 = f_mo − f_(mo+1). Exemplo de asas: 5 mm pelos dois critérios [5821a4c4, p. 14-17].

### Dispersão e forma da distribuição

Amplitude total: máximo menos mínimo. Duas amostras de amplitude 17 podem ter dispersões bem diferentes, por isso a amplitude sozinha não basta [5821a4c4, p. 20]. Desvio médio: média dos valores absolutos dos desvios em relação à média. Exemplo de quebra de sementes de milho em duas colheitadeiras: A = 0,5; B = 3,5 [5821a4c4, p. 22].

Variância amostral: S² = Σ(xi − x̄)² / (n − 1). Mesmo exemplo: A = 0,67 (%)²; B = 19,33 (%)² [5821a4c4, p. 23-24]. Para dados agrupados: S² = [Σ fi·mi² − (Σ fi·mi)²/n] / (n − 1). Exemplo de asas de inseto: 3,58 mm² [5821a4c4, p. 27-28]. Exemplo de goiabas quanto a pintas pretas (n = 76): média 1,30 pintas e variância 2,13 pintas² [5821a4c4, p. 26].

Desvio padrão: raiz positiva da variância, na mesma unidade dos dados. Asas de inseto: 1,89 mm [5821a4c4, p. 29].

Coeficiente de variação: CV = S/x̄ × 100 (%). Orientação dada: CV ≤ 10% baixo; 10% < CV ≤ 20% médio; 20% < CV ≤ 30% alto; CV > 30% muito alto. Serve para comparar dispersões em unidades diferentes. Exemplo: idades (média 37,57 anos, desvio 9,83) e tempos de reação (10,22 min, desvio 3,57). Os CV de 26,2% e 34,9% foram calculados aqui a partir desses valores; o texto só mostra as médias e os desvios [5821a4c4, p. 30-31].

Momentos e forma: momento amostral central de ordem r, mr = Σ(xi − x̄)^r / n; m1 = 0 e m2 é a variância [5821a4c4, p. 32]. Assimetria: Pearson As = 3(x̄ − md)/S, ou As = (x̄ − mo)/S; coeficiente do momento α̂3 = m3/s³. As = 0 simétrica; As < 0 assimétrica à esquerda; As > 0 assimétrica à direita [5821a4c4, p. 33]. Curtose: α̂4 = m4/s⁴. α̂4 < 3 platicúrtica; = 3 mesocúrtica; > 3 leptocúrtica; α*4 = α̂4 − 3 é positiva para leptocúrtica e negativa para platicúrtica [5821a4c4, p. 34-35].

### Probabilidade

Espaço amostral e eventos; probabilidade clássica para eventos igualmente prováveis; contagem por arranjos e combinações (anagramas, comissões, loteria). Exemplo da loto: quina com 10 dezenas marcadas, 252/75.287.520 [15f98cd7, p. 2].

Probabilidade condicional e independência: P(A|B) = P(A∩B)/P(B). Eventos independentes quando P(A∩B) = P(A)·P(B). Exemplo de Anderson, Sweeney e Williams: P(A) = 0,50; P(B) = 0,60; P(A∩B) = 0,40 (símbolo extraído ambíguo); respostas indicadas P(A|B) = 0,66 e P(B|A) = 0,80 [15f98cd7, p. 4].

Problemas tipo Bayes com três máquinas: A, B e C enchem 25%, 35% e 40% da produção; saem fora do peso 5%, 4% e 2% dos pacotes de cada uma. Pergunta-se a probabilidade de o pacote fora do peso ter vindo da máquina A [c0a04c86, p. 1, item 4; 15f98cd7, p. 5-6, item 48]. Resposta indicada na lista 4 para o item 47 (outro problema com sub-rotinas A e B): 0,50 [15f98cd7, p. 6].

Sementes: pacote com 20 sementes e 40% de poder germinativo; duas sementes sorteadas e plantadas; probabilidades de nenhuma, duas ou uma germinar [c0a04c86, p. 1, item 3; 15f98cd7, p. 5, item 37]. Fecundidade de duas raças suínas, com 28 animais e tabela de frequências absolutas e relativas [c0a04c86, p. 1, item 5]. Tabela de conceitos por método de ensino com teste de homogeneidade [98703b70, p. 1].

Amostragem sem reposição: dois filtros de um lote de 50 com 6 defeituosos: P(ambos bons) = 0,7744 com reposição e 0,7722 sem reposição, valores indicados no enunciado [15f98cd7, p. 5].

### Variáveis aleatórias e modelos

Variável discreta, lucro por unidade de produto: valores 6 (perfeito, P = 0,7), 0 (defeito leve, P = 0,2) e −2 (defeito grave, P = 0,1). Valor esperado 4,0 e variância 9,6, indicados no enunciado [7ccb327b, p. 1]. Mudas de laranja atacadas por fungos com probabilidade 0,05, recuperáveis com probabilidade 0,5, com custo de R$ 1,00 mais R$ 0,50 se recuperadas e venda a R$ 3,00; pede-se o lucro esperado por muda [7ccb327b, p. 1]. Distribuição de máximo e de soma de dois dados [7ccb327b, p. 1].

Binomial: exemplo de 4 unidades vendidas com 5% de devolução, probabilidade de exatamente 2 devolvidas, 0,01353 indicado [15f98cd7, p. 4]. Enxerto com probabilidade duas vezes maior de sobreviver que de morrer: pede-se a probabilidade de exatamente dois de três sobreviverem [15f98cd7, p. 6]. Probabilidade de pelo menos uma de quatro crianças ter genótipo aa, com P(aa) = 1/4 [15f98cd7, p. 5]. Probabilidade de ao menos uma face 6 em n jogadas de dado: 1 − (5/6)^n [15f98cd7, p. 3].

Poisson: número de casos de dengue por km² em uma região, distribuído de forma independente e aleatória a uma taxa constante α. O modelo prevê a probabilidade de ocorrência de x casos. A fórmula no texto extraído está fragmentada [bb51a852, p. 20].

Contínuas: vida útil de uma trava de segurança com f(x) = (3/2)(1 − x²), entre 0 e 1 ano; probabilidade de vida útil superior a 6 meses indicada como 0,6875 [7ccb327b, p. 2]. Diâmetro de cabo elétrico com f(x) = k(2x − x²) em [0, 1]: k = 3/2; P(0 < X < 1/2) = 5/16 [7ccb327b, p. 2]. Densidade f(x) = 2e^(−2x), x ≥ 0; P(X > 10) = e^(−20) [7ccb327b, p. 2]. Densidade triangular: f(x) = x em [0, 1) e 2 − x em [1, 2); P(1/3 < X < 3/2) = 59/72 [7ccb327b, p. 3]. Teor de álcool com f(x) = 20x³(1 − x) em (0, 1) [7ccb327b, p. 3].

### Distribuições amostrais e intervalos de confiança

Propriedades de estimadores: não viesado (média da distribuição amostral igual ao parâmetro), preciso (variância amostral pequena) e acurado (erro amostral pequeno) [d31ccff5, p. 5-6]. Estimadores: x̄ = Σxi/n; p̂ = número de sucessos/n; S² = Σ(xi − x̄)²/(n − 1) [d31ccff5, p. 4].

Intervalo para a média com σ conhecido, população normal: x̄ ± z · σ/√n, com IC (1 − α) [d31ccff5, p. 14]. Exemplo de pesos de pacotes de sementes de milho (σ = 0,20 kg; n = 15), IC de 95% e 99%; resultado não consta no texto [d31ccff5, p. 15].

Com σ desconhecido, população normal: x̄ ± t · s/√n, com n − 1 graus de liberdade. A t de Student é simétrica, tem caudas mais grossas que a normal e tende à normal padrão para n ≥ 30 [d31ccff5, p. 16-17]. Exemplo de Brix do caldo de cana (12 valores, variedade CB41-14), sem resultado no texto [d31ccff5, p. 20].

Grandes amostras, população não normal (n > 30): pelo Teorema Central do Limite, x̄ ± z · s/√n [d31ccff5, p. 21]. Exemplo de lagartas por parcela (n = 32; média 3,3; variância 3,2), com IC de 95% e 99% e cálculo do tamanho para precisão d = 0,4; sem resultado no texto [d31ccff5, p. 22].

Intervalo para proporção: p̂ ± z · √(p̂(1 − p̂)/n) [d31ccff5, p. 23]. Exemplo: 35 peixes Xenomelaniris brasiliensis, 45,7% com comprimento acima de 50 mm; IC de 95% e tamanho de amostra para erro de 5 pontos percentuais; sem resultado no texto [d31ccff5, p. 23].

Problemas da lista 6: distribuição amostral de média com amostras de tamanho 2 e 4 de uma população de número de filhos (P = 0,10; 0,20; 0,30; 0,25; 0,15) [ac0672da, p. 1]; população normal com μ = 12 e σ² = 16, P(X̄ < 10,5) com n = 10 [ac0672da, p. 1]; intervalo para a variância de 10 observações [ac0672da, p. 1]. Produtores de milho: 150 na população, amostra de 25 com média 725,8 t/ha e desvio 412,3, IC de 99% [ac0672da, p. 2]. Intervalo para cooperados em 120 de 1.200 produtores (37 cooperados), a 95% [ac0672da, p. 1]. Respostas não constam.

Ajuste de intervalos por nível de confiança: uma amostra de 20 observações com variância 16 e média 10 é usada para intervalos de 80%, 85%, 90%, 95% e 99%; o enunciado pede comentário sobre a diferença entre eles [ac0672da, p. 1].

### Testes de hipóteses

Tipos de erro (I e II) e seu significado [ac0672da, p. 2]. Nível descritivo: exemplo de H0: µ = µ0 contra H1: µ > µ0 com p = 0,0221; pede-se a expressão, a interpretação e a decisão [ac0672da, p. 2]. Região crítica para a média com σ = 5, n = 25 (X̄ > 12) para testar µ = 10 contra µ = 14 [ac0672da, p. 2]. Teste bilateral de média com σ = 12, n = 100, x̄ = 17,4 contra μ = 20, a 1% [ac0672da, p. 2]. Redução de variação de tensão: desvio de 8 V em 30 observações contra 12 V, a 5% [ac0672da, p. 2]. Proporção de verminose de 10% contra 8 casos em 100 animais; o enunciado indica o nível como "8%" [ac0672da, p. 2]. Dez vacas com produção de leite antes e depois de um componente novo, teste pareado a 5% e IC de 95% para a diferença [ac0672da, p. 3]. Variâncias e médias de dois sítios arqueológicos (n = 17 e 23; variâncias 0,124 e 0,184 cm²; médias 15,12 e 12,21 cm) [ac0672da, p. 3]. Respostas não constam.

### Regressão, correlação e tabelas de contingência

Lista 3: diagrama de dispersão, coeficiente de correlação linear simples e sua interpretação, ajuste da reta de regressão, coeficiente de determinação e vetor de resíduos. Exemplos com 10 pares de dados [98703b70, p. 2]. Condutividade elétrica (X) e germinação em campo (Y) de 19 lotes de sementes de milho, com Pearson [98703b70, p. 2]. Dias após o plantio (X: 30 a 120) e teor de Mg em mg/planta (Y), com previsão para X = 75 [98703b70, p. 2]. Comparação de duas médias de cristas de frango (hormônios A e B, 11 animais cada) com média, desvio padrão e representação em x̄ ± s [98703b70, p. 1].

Tabela de contingência de conceitos por método de ensino (tradicional: A 50, B 10, C 40; lúdico: A 50, B 40, C 10). Proporções, gráfico comparativo, qui-quadrado (critério indicado: χ² > 6 desconsidera homogeneidade) e coeficiente de contingência [98703b70, p. 1]. Plano de ensino 2014: tabelas de contingência, teste de qui-quadrado e análise de proporções [671ae2c6, p. 1].

### Delineamento e dados de campo

Milho sob doses de nitrogênio (oeste catarinense, 1993). Produção em kg/ha, cinco repetições por dose [bb51a852, p. 15-16]. Modelo do experimento: y_ij = µ + d_i + e_ij, com µ constante geral, d_i efeito da dose i e e_ij erro experimental, soma de todos os efeitos não controláveis [bb51a852, p. 19]. As perguntas são se há diferença entre as doses e se ela é devida às doses ou aleatória [bb51a852, p. 16].

Lista 1: comparação de três rações (A, B, C) para ganho de peso em 30 suínos, com delineamento e número de repetições. Erro experimental explicado no contexto do estudo [376fd1c1, p. 1].

Lista 2: frangos por peso em classes de 20 g, de 960 a 1.080 g (1.000 animais no total, somando as frequências do enunciado); histograma, média, variância, ponto de corte dos 20% mais pesados e percentuais abaixo de −2 desvios e acima de +1,5 desvio [ce9467d3, p. 2]. Cana-de-açúcar: 36 parcelas de 1.000 m² em um talhão de 3 ha, com ramo e folhas, quartis e box-plot [e7d87ff6, p. 1; ce9467d3, p. 3]. Milho no Brasil de 1996 a 2002 (produção e perdas pré-colheita) com gráficos de coluna e linha [ce9467d3, p. 1]. Pareto de demandas de software [ce9467d3, p. 1].

Milho em híbridos (planilha de 32 híbridos): colunas hib, rend, ciclo, altpl, altesp, tipo (den, sden, sdur) e resist (r, mr, ms, s). Rendimento de 3.973 (híbrido 23) a 6.388 (híbrido 1); o arquivo não traz unidades [436890a4].

Script em R: tabelas de frequência absoluta, relativa e acumulada, gráficos de barras, setores, Pareto (pacote qcc), histograma com quebras de largura h = A/√n, polígono de frequências e ogiva de Galton. O arquivo de dados de alunos citado não está no texto extraído [1bbd6d36].

### História da estatística (leitura parcial)

Memória (Embrapa, 2004). Origem da palavra no latim *status*, no sentido de coleta de dados de interesse do Estado [87d8da5c, p. 10]. Registros de censos desde a Antiguidade; Sansovini (1561) na orientação descritiva italiana; Achenwall (1746) a quem se atribui a palavra "estatística" [87d8da5c, p. 11-12]. John Graunt (1662), tábua de vida rudimentar com registros de Londres, 1604 a 1660; William Petty (1683), "Aritmética Política" [87d8da5c, p. 12-13]. Edmond Halley (1693), primeira tábua de sobrevivência, com registros de Breslau (1687-1691) [87d8da5c, p. 14]. Pascal e Fermat (1654), origem do cálculo de probabilidades em jogos de azar [87d8da5c, p. 14]. Jacob Bernoulli, *Ars Conjectandi* (1713), lei fraca dos grandes números [87d8da5c, p. 15]. Laplace, teorema central do limite (1810-1812) [87d8da5c, p. 17-18]. Legendre (1805) e Gauss (1809), mínimos quadrados [87d8da5c, p. 18-19]. Quételet, o "homem médio" e o *Essai de Physique Sociale* (1835) [87d8da5c, p. 20]. Não foram lidas as seções sobre Escola Biométrica, Fase da Experimentação, levantamentos por amostragem e a era dos computadores.

## Números, tabelas e recomendações

Produção de milho (kg/ha) por dose de nitrogênio, cinco repetições, oeste catarinense, 1993 [bb51a852, p. 16]:

| Dose de N (kg/ha) | Total (5 repetições) | Média (kg/ha) |
|---|---|---|
| 0 | 11.640 | 2.328 |
| 25 | 12.350 | 2.470 |
| 50 | 16.730 | 3.346 |
| 75 | 17.610 | 3.522 |
| 100 | 16.230 | 3.246 |

Classes de CV (orientação do texto) [5821a4c4, p. 30]: baixo ≤ 10%; médio 10-20%; alto 20-30%; muito alto > 30%.

Classes de frango, 1.000 animais [ce9467d3, p. 2]: 960-980 g (60); 980-1.000 (160); 1.000-1.020 (280); 1.020-1.040 (260); 1.040-1.060 (160); 1.060-1.080 (80).

Plano de ensino 2014 [671ae2c6, p. 1]: média = (2·P1 + 3·P2 + 3·P3)/8. Quem perde uma prova faz prova repositiva ao final; alunos com 3 ≤ média < 5 fazem prova de recuperação, e a média final é a média entre a nota dela e a média do semestre.

## Fórmulas e métodos

- Média: x̄ = Σxi/n; em tabela, Σfi·xi/Σfi [5821a4c4].
- Mediana de classes: md = ℓmd + ((n/2 − F(md−1))/f_md)·h_md [5821a4c4].
- Moda de Czuber: mo = ℓmo + Δ1/(Δ1 + Δ2)·h_mo [5821a4c4].
- Variância: S² = Σ(xi − x̄)²/(n − 1); desvio padrão S = √S²; CV = S/x̄·100 [5821a4c4].
- Coeficientes de assimetria e curtose (momentos), como descritos acima [5821a4c4, p. 33-34].
- IC para média com σ conhecido: x̄ ± z·σ/√n; com σ desconhecido: x̄ ± t(n−1)·s/√n; grandes amostras: x̄ ± z·s/√n [d31ccff5].
- IC para proporção: p̂ ± z·√(p̂(1 − p̂)/n) [d31ccff5, p. 23].
- Probabilidade condicional e independência; teorema da probabilidade total e Bayes (problemas das máquinas) [c0a04c86; 15f98cd7].
- Binomial e Poisson como modelos de contagem [15f98cd7; bb51a852, p. 20].
- Esperança e variância de variáveis discretas; f.d.p. e função de distribuição das contínuas [7ccb327b].
- Modelo de experimento: y_ij = µ + d_i + e_ij [bb51a852, p. 19].

## Questões de prova e exercícios

Prova de introdução (sem data no texto; arquivo de 2008) [8e4859b0]. Itens e respostas indicadas no gabarito:

- Média ponderada de notas de uma turma, média e mediana de séries, soma dos desvios em relação à média (zero) e desvio padrão com transformação linear (itens 1 a 6).
- Tabelas de classes: estatura modal e classe mediana (itens 7 e 8).
- Gabarito com números: item 12, 405 pessoas (25% de 3.000 = 750; 54% de 750); item 13, população da França em 1996 de cerca de 51,6 milhões de habitantes; item 14, m = 172,00; item 15, 25 homens; item 16, 18 gols na segunda rodada (alternativa D); item 17, 260% (alternativa E); item 18, aumento de 53,8%, arredondado para 54% (alternativa C); item 19, a afirmação falsa é a alternativa E; item 20, 50%.
- Alguns enunciados da prova têm erros de digitação nas alternativas (por exemplo, duas letras "E" no item 5).

Listas: o que se repete é média, mediana e desvio com dados agrupados; construção de gráficos (histograma, ramo e folhas, box-plot, Pareto, barras); tabelas de contingência; probabilidade condicional com problemas de máquinas e de sementes; combinatória (anagramas, comissões, loteria); distribuições discretas e contínuas; IC e testes de hipóteses.

Respostas indicadas nos enunciados da lista 4: 120 (item 5); 720 e 5.040 (item 6); 720 (item 7); 60 (item 8); 455 (item 9); 350 (item 10); 256 (item 11); 380 jogos e 116.280 classificações (item 12); 252/75.287.520 (item 20); 0,5 (item 47); 0,7744 e 0,7722 (item 38); 5/9 (item 39); 0,054 e 0,799 (item 41); 0,50 e 0,05 (item 44). Respostas da lista 5: lucro esperado 4,0 e variância 9,6 (item 5); 1/10 e 2/(N(N+1)) (item 4); 211/992 (item 10b); 0,6875 (item 11); k = 3/2 e 5/16 (item 12); 59/72 (item 13); c = 3/2 e P(|X| > 1/2) = 0,875 (item 14). Demais itens sem resposta.

Lista 2 (entrega de 27/03/2014): itens sem resposta no arquivo. Lista 1 e lista 3: sem resposta no arquivo.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 8e4859b0 | Introdução à Estatística - prova.htm | prova de introdução com gabarito parcial | integral |
| bb51a852 | Estatistica_fundamentos.pdf | Aula 1: fundamentos e conceitos (Lara) | integral |
| d31ccff5 | estimacao.pdf | estimação e intervalos de confiança (Sermarini, 2014) | integral |
| 78de0e47 | Exerc_cap6_andrade_ogliari.pdf | exercícios de distribuição normal e proporção; OCR de qualidade ruim | integral (2 páginas por OCR) |
| 87d8da5c | historia_estatistica.pdf | breve história da estatística (Memória, Embrapa 2004) | parcial (até a linha 484 de 3.194) |
| 1bbd6d36 | info_alunos_0211_04.R.txt | script em R: frequências, gráficos, histograma (sem dados) | integral |
| ff540217 | introducao.pdf | introdução: campos, coleta, conceitos, variáveis (Alcarde, 2014) | integral |
| e7d87ff6 | Lista1_entregar.pdf | exercícios para entregar 13/03/2014 (cap. 2) | integral |
| c0a04c86 | Lista2_entregar_27_03_14.pdf | exercícios para entregar 27/03/2014 (cap. 3, probabilidade) | integral |
| 376fd1c1 | lista_exercicios1.pdf | 1ª lista: conceitos e amostragem | integral |
| ce9467d3 | lista_exercicios2.pdf | 2ª lista: tabelas, gráficos e medidas | integral |
| 98703b70 | lista_exercicios3.pdf | 3ª lista: médias, contingência, correlação e regressão | integral |
| 15f98cd7 | lista_exercicios4.pdf | 4ª lista: combinatória e probabilidade, com respostas no enunciado | integral |
| 7ccb327b | lista_exercicios5.pdf | 5ª lista: variáveis aleatórias discretas e contínuas | integral |
| ac0672da | lista_exercicios6.pdf | 6ª lista: amostragem, intervalos e testes de hipóteses | integral |
| 5821a4c4 | medidas_descritivas.pdf | notas de aula sobre medidas descritivas (Lara) | integral |
| 436890a4 | milho.txt | tabela de 32 híbridos de milho, sem unidades | integral |
| 671ae2c6 | plano_estgeral_1s14.pdf | plano de ensino do 1º semestre de 2014 | integral |

## Termos de busca

estatística descritiva, inferência estatística, população, amostra, parâmetro, estimativa, censo, amostragem aleatória simples, amostragem sistemática, amostragem estratificada, média aritmética, mediana, moda, variância, desvio padrão, coeficiente de variação, assimetria, curtose, probabilidade condicional, independência de eventos, teorema de Bayes, distribuição binomial, distribuição de Poisson, distribuição normal, teorema central do limite, intervalo de confiança, distribuição t de Student, teste de hipóteses, erro tipo I, erro tipo II, nível descritivo, regressão linear, correlação de Pearson, qui-quadrado, tabela de contingência, adubação nitrogenada milho, rendimento de milho, Macrobrachium, mexilhões, cana-de-açúcar, Ronald Fisher, Gauss, Laplace, Halley, Graunt

{% endraw %}

[← disciplinas](./) · [painel](../)
