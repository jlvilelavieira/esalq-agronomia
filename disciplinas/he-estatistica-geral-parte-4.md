---
layout: default
title: "Estatística Geral: resumo do acervo (parte 4 de 4)"
description: "Pasta de origem: ESALQ/Estatistica Geral · 11 documentos neste resumo · período do material: 2014 (slides de março a junho de 2014); artigo de 1926…"
---

# Estatística Geral: resumo do acervo (parte 4 de 4)

{% raw %}

Pasta de origem: `ESALQ/Estatistica Geral` · 11 documentos neste resumo · período do material: 2014 (slides de março a junho de 2014); artigo de 1926 (Sturges) com acesso registrado em 2012

## Visão geral

A pasta reúne o material de Estatística Geral da ESALQ/USP nesta parte: estatística descritiva (medidas de posição e de dispersão), noções de probabilidade, variáveis aleatórias discretas e contínuas, teste de hipóteses e testes qui-quadrado. Quase tudo são slides de aula da professora Renata Alcarde (e Renata Alcarde Sermarini, nos slides de teste de hipóteses), com exemplos de agronomia (produção de leite, sementes, colheitadeiras, camarões, tomates, feijão). Há também notas de aula do professor Idemauro Antonio Rodrigues de Lara sobre tipos de estudo e amostragem, um roteiro de Excel para tabelas dinâmicas, e um artigo clássico de Herbert A. Sturges (1926) sobre a escolha do intervalo de classe.

Os temas mais bem cobertos são medidas de posição e dispersão (média, mediana, moda, quartis, desvio padrão) e variáveis aleatórias (Bernoulli, binomial, Poisson, normal). Os slides de probabilidade e de testes de hipóteses trazem definições e procedimentos completos, mas a maioria dos exemplos aparece sem resolução: os slides propõem a questão e não mostram a conclusão. Quando a resposta não consta, isso está marcado no texto.

Dois documentos estão lidos só em parte: `posicao_dispersao` (até a página 65 de 90) e `probabilidade` (até a página 34 de 128). Ver a tabela de documentos.

## Conteúdo por tema

### Medidas de posição

Medida de posição é o valor em torno do qual os dados se distribuem. As principais são média, mediana e moda [57be1404, p. 2].

- **Média aritmética:** x̄ = Σxi / n, em que n é o tamanho da amostra [57be1404, p. 3]. No exemplo de produção média diária de leite (kg) de 10 produtores, a média é 10,48 kg; sem o maior valor (15,00), é 9,97 kg. Os slides advertem que a média é muito afetada por valores extremos e não deve ser usada quando a distribuição é assimétrica [57be1404, pp. 5–7].
- **Média de dados agrupados:** x̄ = Σ fi·xi / n para tabela de frequências, e Σ fi·mi / n para tabela de classes, com mi o ponto médio da classe [57be1404, pp. 8–11]. Exemplo de 50 armadilhas com insetos: 2,6 insetos por armadilha [57be1404, p. 10]. Exemplo de 50 colmos de cana-de-açúcar: 15,2342 g [57be1404, pp. 12–13].
- **Mediana:** valor central do rol. Com n ímpar, é x[(n+1)/2]; com n par, é a média dos dois valores centrais. É pouco afetada por extremos [57be1404, p. 12]. No leite, Md = 9,925 kg [57be1404, pp. 14–16]; nos insetos, Md = 3 insetos [57be1404, pp. 17–18]; na cana, pela fórmula de classes, Md = 15,44 g [57be1404, pp. 19–21].
- **Quartis e percentis:** generalização da mediana. Para o percentil de ordem 100p, com n·p inteiro, usa-se a média de x[np] e x[np+1]; caso contrário, x[int(np)+1] [57be1404, p. 23]. No leite: Q3 = P75 = 10,34 kg e P20 = 9,57 kg [57be1404, pp. 24–26]. Nos insetos: Q1 = P25 = 2, P90 = 4 e P97,5 = 5 [57be1404, pp. 27–31]. Na cana, por interpolação de classes: P20 = 12,91 g e P75 = 16,95 g [57be1404, pp. 32–35]. O slide 35 rotula o último resultado como "P20"; pelo contexto, é P75.
- **Moda:** valor de maior frequência; também se aplica a variáveis qualitativas [57be1404, p. 36]. No leite, Mo = 9,90 kg [57be1404, p. 38]; nos insetos, Mo = 3 [57be1404, p. 40].
- **Moda em tabela de classes:** a moda bruta é o ponto médio da classe de maior frequência. Na cana, a moda bruta é 16,46 g [57be1404, pp. 42–45]. Pelo método de Czuber (semelhança de triângulos), o resultado também é 16,46 g [57be1404, p. 46]. Em um histograma de exemplo, com classe modal 80⊢90, a moda por Czuber é 83,33 [57be1404, pp. 47–50].

### Medidas de dispersão

Dispersão mede a variabilidade das observações em relação a um valor central, geralmente a média [57be1404, p. 29]. O exemplo usa a porcentagem de quebra de sementes em duas colheitadeiras (A e B), com quatro amostras cada e média 5 para ambas [57be1404, p. 28].

- **Amplitude:** Ax = máx(x) − mín(x). Colheitadeira A: 2; B: 10 [57be1404, pp. 30–31].
- **Amplitude interquartílica:** AIQ = Q3 − Q1. A: Q1 = 4,5 e Q3 = 5,5, AIQ = 1,0. B: Q1 = 1,5 e Q3 = 8,5, AIQ = 7,0 [57be1404, pp. 31–32].
- **Desvio médio:** média dos valores absolutos dos desvios em relação à média. A: 0,5; B: 3,5 [57be1404, pp. 33–34].
- **Variância:** populacional, σ² = (1/n) Σ(xi − µ)²; amostral, S² = [1/(n−1)] Σ(xi − x̄)² [57be1404, p. 35]. O slide com o exemplo numérico da variância está em branco [57be1404, p. 36].
- Os slides listam também desvio padrão e coeficiente de variação. O conteúdo deles não foi lido (ver tabela de documentos).

### Noções de probabilidade

- **Experimento aleatório:** repetido em condições semelhantes, dá resultados geralmente diferentes. Exemplos: contar sementes germinadas, medir produção de cana, medir altura de árvore [35550001, pp. 3–8].
- **Espaço amostral Ω:** conjunto de todos os resultados possíveis. É discreto quando se podem enumerar seus resultados e contínuo quando não [35550001, pp. 9–12]. Exemplos: Ω = {0, …, 20} para 20 sementes; Ω = (0, 1000) kg para produção de cana; Ω = (0, 6) m para altura de árvore [35550001, pp. 13–17].
- **Eventos:** subconjuntos de Ω. Evento certo é Ω; impossível é ∅. Complementar Ā; união A ∪ B; interseção A ∩ B. Eventos mutuamente exclusivos têm A ∩ B = ∅ [35550001, pp. 18–31].
- **Definição clássica:** P(A) = n_A / n_Ω, válida para resultados equiprováveis e espaço amostral discreto e finito [35550001, p. 48].
- **Exemplo de dois dados:** P(soma = 7) = 6/36 = 0,17; P(primeiro dado = 6) = 0,17; P(dados iguais) = 6/36 = 0,17; P(soma = 2) = 1/36 = 0,03. Os eventos mutuamente exclusivos são A e C, A e D, e B e D [35550001, pp. 32–57].
- **Definição frequentista:** P(A) é o limite da frequência relativa de A em n repetições independentes, com n tendendo ao infinito [35550001, p. 58]. Exemplo de cruzamento de heterozigotos com n = 10: AA 0,10; Aa 0,70; aa 0,20 [35550001, pp. 59–60].

### Variáveis aleatórias discretas

- **Variável aleatória:** função que associa a cada ponto do espaço amostral um número real. Exemplo: número de caras no lançamento de duas moedas [1177dab4, pp. 2–4].
- **Distribuição de Bernoulli:** X assume 0 ou 1, com P(X = x) = π^x (1 − π)^(1 − x). E(X) = π e Var(X) = π(1 − π) [51533cde, pp. 4–8].
- **Distribuição binomial:** pressupõe n provas idênticas, dois resultados por prova, probabilidade π constante e provas independentes. P(X = x) = C(n, x) π^x (1 − π)^(n − x), com E(X) = nπ e Var(X) = nπ(1 − π) [51533cde, pp. 10–16].
- **Distribuição de Poisson:** conta ocorrências por unidade de tempo, comprimento, área ou volume, com valor esperado baixo (inferior a 10). P(x) = e^(−λ) λ^x / x!, com E(X) = Var(X) = λ [51533cde, pp. 19–23]. Exemplos citados: indivíduos por quadrante de 1 m², colônias de bactérias, defeitos em 1000 m de tecido, partículas radioativas [51533cde, p. 21]. Os slides destacam o uso em dinâmica de populações e entomologia [51533cde, p. 21].
- **Binomial pela Poisson:** aproximação com λ = nπ quando π é pequeno e n é grande, com nπ ≤ 10 [51533cde, p. 26].
- **Exemplo de feijão (3 feijões por copo):** com probabilidade de germinação de 30%, P(X = 0) = 0,343; P(X = 1) = 0,441; P(X = 2) = 0,189; P(X = 3) = 0,027. Esperança de 0,9 feijão germinado por copo. Porcentagem esperada de copos com nenhum germinado: 34,3%; com pelo menos um: 65,7%; com três: 2,7% [1177dab4, pp. 7–28]. O slide com a sequência B (4 feijões, 30 copos) e o exercício de E(Y) não trazem resposta [1177dab4, pp. 9, 29, 36].

### Variáveis aleatórias contínuas

- **Distribuição normal:** modelo de uso geral para peso, altura, DAP, produtividade e erros de medida. Simétrica em torno de µ, com E(X) = µ e Var(X) = σ² [0e6cde92, pp. 2, 6–8].
- **Padronização:** Z = (X − µ)/σ tem distribuição N(0, 1). As probabilidades são tabeladas a partir de Z [0e6cde92, p. 14]. O exemplo de diâmetro de tomates usa X ~ N(60, 49) (média 60 mm e variância 49 mm²) [0e6cde92, pp. 3, 13].
- **Aproximação da binomial pela normal:** µ = nπ e σ² = nπ(1 − π). Boa quando π não está muito perto de 0 ou de 1 e nπ ≥ 20 [0e6cde92, pp. 19–20].
- **Correção de continuidade:** somar ou subtrair 0,5 aos limites. Pode ser ignorada quando 0,30 < π < 0,75 e n > 400 [0e6cde92, p. 21].
- **Densidade:** f(x) ≥ 0, com área total igual a 1. Para variável contínua, P(a < X < b) é a mesma com ou sem os extremos, e P(X = c) = 0 [1177dab4, pp. 44–45]. A densidade de um histograma é a frequência relativa dividida pela amplitude da classe [1177dab4, p. 42].
- **Esperança, moda e percentis contínuos:** E(X) = ∫ x f(x) dx; Mo = máx f(x); F(t) = P(X ≤ t) = ∫ f(x) dx até t; a mediana é o valor com F(t) = 0,5 [1177dab4, pp. 48–50].
- **Exemplo de teor de sódio (mg/100 g) em misturas para bolo, n = 40:** frequências relativas 0,050; 0,100; 0,200; 0,225; 0,200; 0,150; 0,075 nas classes de 300 a 650 [1177dab4, pp. 41–42]. As questões sobre porcentagens no histograma não trazem resposta.

### Teste de hipóteses

- **Conceitos:** H0 (hipótese nula) e Ha (alternativa). Erro tipo I: rejeitar H0 quando ela é verdadeira; seu nível é α, o nível de significância. Erro tipo II: não rejeitar H0 quando ela é falsa [da107255, pp. 3–4].
- **Procedimento em cinco passos:** (1) formular H0 e H1; (2) escolher a estatística adequada, conhecendo sua distribuição amostral; (3) fixar α e a região de rejeição; (4) calcular a estatística a partir da amostra; (5) rejeitar H0 se a estatística cair na região de rejeição [da107255, pp. 6, 10].
- **Proporção:** z_cal = (p̂ − π0) / √[π0(1 − π0)/n] [da107255, p. 10]. Exemplo de tomates (10 defeituosos em 150 frutos, α = 5%) e exercício de germinação (95 de 100 sementes, α = 10%): as conclusões não constam [da107255, pp. 5, 11–12].
- **Média com variância conhecida:** Z = (X̄ − µ0) / (σ/√n) ~ N(0, 1) [da107255, p. 15]. Exemplo da balança de sementes (µ0 = 20 kg, σ = 0,20 kg, n = 8, α = 5%): a conclusão não consta [da107255, p. 16].
- **Média com variância desconhecida:** t = (X̄ − µ0) / (S/√n), com n − 1 graus de liberdade [da107255, p. 17]. Exemplo de atividade ureática da soja (n = 10, limite 0,4, α = 5%): conclusão não consta [da107255, p. 18].
- **Grandes amostras:** a estatística Z é aproximadamente N(0, 1) [da107255, p. 19]. Exemplo de máquina de café (n = 36, média 0,96 kg, variância 0,01 kg², α = 1%): conclusão não consta [da107255, p. 20].
- **Duas médias pareadas:** D = A − B; t = D̄ / (S_D/√n), com n − 1 graus de liberdade [da107255, pp. 21–23]. Exemplo de hemoglobina em suínos com deficiência de niacina (n = 8): as diferenças são 2,2; 1,1; 0,1; −0,9; 0,6; 2,9; 1,2; 2,0. Conclusão não consta [da107255, pp. 22, 24].
- **Duas médias não pareadas:** com variâncias iguais, T = (X̄1 − X̄2) / √[S²p (1/n1 + 1/n2)], com S²p = [(n1−1)S1² + (n2−1)S2²] / (n1 + n2 − 2) e n1 + n2 − 2 graus de liberdade. Com variâncias desiguais, usa-se a aproximação com ν graus de liberdade (fórmula de Welch) [da107255, pp. 27–28]. Exemplo de áreas de colônias de fungo em dois meios (cinco placas por meio) [da107255, pp. 25–26, 32]: conclusão não consta.
- **Teste F para variâncias:** F_cal = s²max / s²min, com (n1 − 1) e (n2 − 1) graus de liberdade. Se H0 é rejeitada, as variâncias são heterogêneas; se não, homogêneas [da107255, pp. 29–31].
- **Qui-quadrado de homogeneidade (tabela 2×2):** exemplo de enxertos de ameixeira em duas épocas de plantio. Fora da primavera: 263 sobreviventes e 217 mortos (480). Na primavera: 115 sobreviventes e 365 mortos (480). Total: 378 e 582, n = 960 [da107255, pp. 33, 36, 40].
- **Qui-quadrado de independência:** exemplo de plantas de uma progênie da espécie X segregando ciclo e virescência. Tardio: 3470 normais e 910 virescentes (4380). Precoce: 1030 normais e 290 virescentes (1320). Total: 4500, 1200, n = 5700 [da107255, pp. 34, 37, 41].
- **Estatística do qui-quadrado:** χ²_cal = Σ (n_ij − e_ij)² / e_ij, com e_ij = n_i· n_·j / n··, e distribuição com (s − 1)(r − 1) graus de liberdade. Rejeita-se H0 se χ²_cal > χ²_tab [da107255, pp. 38–39].
- **Qui-quadrado de aderência (teoria mendeliana):** cruzamento de ervilhas dihíbridas (F2), n = 556. Observado e esperado: amarelas lisas 315 (312,75 = 556 × 9/16); verdes lisas 108 (104,25 = 556 × 3/16); amarelas rugosas 101 (104,25); verdes rugosas 32 (34,75 = 556 × 1/16). H0: proporções 9/16, 3/16, 3/16 e 1/16. Estatística χ² = Σ (ni − ei)² / ei [da107255, pp. 42–44]. A conclusão não consta.

### Tipos de estudo e produção de dados

- A estatística fornece subsídios para planejar e conduzir uma pesquisa, visando uma decisão a partir dos dados. Um bom planejamento da produção de dados é a melhor garantia de validade da inferência [200911eb, pp. 2, 4].
- **Delineamento:** plano estratégico que detalha métodos e técnicas. Pode ser experimental ou observacional [200911eb, p. 5].
- **Experimento:** o pesquisador controla variáveis independentes (fatores ou tratamentos) para observar a variável dependente (resposta) [200911eb, p. 6]. A validade é assegurada por replicação e aleatorização das unidades experimentais. Princípios: replicação, aleatorização e controle local, quando necessário. Repetição e aleatorização sempre devem estar presentes [200911eb, pp. 9–10].
- **Estudo observacional:** o pesquisador não controla a variável independente nem aleatoriza as unidades amostrais [200911eb, p. 11]. Tipos: prospectivo ou de coorte; retrospectivo ou caso-controle; transversal ou de levantamento [200911eb, p. 12].
- **Levantamento:** recenseamento é o levantamento de toda a população. Amostragem é o levantamento de parte dela, probabilística ou não probabilística [200911eb, p. 13].
- **Técnicas de amostragem:** probabilísticas são aleatória, sistemática, estratificada, por conglomerados e por área. Não probabilísticas são por cotas, por acessibilidade e acidental [200911eb, p. 15].
- **Fontes:** dados primários são colhidos e publicados por quem os produziu; dados secundários são publicados por terceiros. Exemplo: tabelas do Censo ou da PNAD/IBGE, primárias na fonte e secundárias quando republicadas em periódicos [200911eb, p. 16].

### Ferramentas de cálculo e tabelas

- **Excel (tabela dinâmica):** dados em matriz, com a primeira linha com os nomes das variáveis. Frequência percentual pelo recurso "mostrar dados como: % do total". Tabelas de dupla entrada podem usar % do total geral, % da linha ou % da coluna. Os gráficos de setores e de colunas devem ter os eixos nomeados [57592ecf, pp. 1–3].
- **Tabela de classes (Sturges, 1926):** para um único conjunto de dados com N itens e amplitude R, o intervalo de classe é C = R / (1 + 3,322 log N). Na prática, escolhe-se o intervalo cômodo (1, 2, 5, 10, 20, …) imediatamente inferior ao valor calculado. Exemplos: 16 itens e amplitude 50 dão 5 classes de 10 pontos; 64 itens dão 7 classes (6 + 1) [2a52daea, pp. 2–3]. Para dois conjuntos de dados correlacionados, C = R₁ / [1 + (1,661 + 1,661r) log N]; com r = 0,50, o coeficiente de log N é 2,491 (aprox. 2,5). Sem conhecimento prévio, assume-se r = 0 [2a52daea, p. 2].

## Números, tabelas e recomendações

Valores citados nos documentos, com condição de cálculo:

| Medida | Dado | Valor | Fonte |
|---|---|---|---|
| Média | leite (kg/dia), n = 10 produtores | 10,48 kg (9,97 kg sem o maior valor) | [57be1404, pp. 5–6] |
| Mediana | leite, n = 10 | 9,925 kg | [57be1404, p. 16] |
| Moda | leite | 9,90 kg | [57be1404, p. 38] |
| Q3 e P20 | leite | 10,34 kg e 9,57 kg | [57be1404, pp. 25–26] |
| Média | insetos por armadilha, 50 armadilhas | 2,6 | [57be1404, p. 10] |
| Mediana e moda | insetos | 3 e 3 | [57be1404, pp. 18, 40] |
| P25, P90, P97,5 | insetos | 2, 4 e 5 | [57be1404, pp. 30–31] |
| Média | colmos de cana (g), n = 50 | 15,2342 g | [57be1404, p. 13] |
| Mediana, P20, P75 | cana (g) | 15,44; 12,91; 16,95 | [57be1404, pp. 21, 34–35] |
| Amplitude | colheitadeiras A e B | 2 e 10 | [57be1404, p. 31] |
| Desvio médio | colheitadeiras A e B | 0,5 e 3,5 | [57be1404, p. 34] |
| Variância/gl | tabela t e qui-quadrado (OCR) | ver abaixo | [80e6bb4c], [1fecd013] |

**Tabela t-Student, unilateral (OCR; alguns valores com erro de leitura):** para gl = 10, os valores são 1,812 (α = 0,05) e 2,764 (α = 0,01). Para gl = 15: 1,753 (α = 0,05) e 2,131 (α = 0,025). Para gl = 30: 1,697 (α = 0,05) e 2,042 (α = 0,025). Para gl = 1: 6,314 (α = 0,05) e 12,71 (α = 0,025) [80e6bb4c]. Os nomes das colunas (0,200 a 0,005) estão legíveis, mas a leitura por OCR tem erros pontuais. Confira na tabela original antes de usar um valor crítico.

**Tabela qui-quadrado (OCR; muitas células ilegíveis):** para gl = 1, χ² (α = 0,05) = 3,841 [1fecd013]. Para gl = 2, χ² (α = 0,05) = 5,991 [1fecd013]. Os demais valores estão em grande parte [ilegível] na leitura por OCR. Não use esta tabela sem conferir a original.

**Recomendações de método:**
- Usar a mediana, e não a média, quando a distribuição é assimétrica ou tem valores extremos [57be1404, pp. 6–7, 12].
- Repetição e aleatorização são obrigatórias em experimentos [200911eb, p. 10].
- Usar a aproximação normal para a binomial só com nπ ≥ 20 [0e6cde92, p. 20]; usar a Poisson para a binomial com nπ ≤ 10 [51533cde, p. 26]. Os dois critérios vêm de documentos diferentes e servem a situações diferentes.

## Fórmulas e métodos

- **Média:** x̄ = Σ xi / n; para dados agrupados, x̄ = Σ fi xi / Σ fi [57be1404, pp. 3, 8].
- **Mediana:** Md = x[(n+1)/2] se n é ímpar; Md = (x[n/2] + x[n/2+1]) / 2 se n é par [57be1404, p. 12].
- **Percentil de ordem 100p:** P(100p) = (x[np] + x[np+1]) / 2 se np é inteiro; x[int(np)+1] se não [57be1404, p. 23].
- **Mediana e percentis em classes:** interpolação linear dentro da classe que contém o percentil [57be1404, pp. 20–21, 33–35].
- **Moda de Czuber:** Mo = [Δ1 · L_sup + Δ2 · L_inf] / (Δ1 + Δ2), com Δ1 = f_modal − f_anterior e Δ2 = f_modal − f_posterior. Exemplo: [(40−30)·90 + (40−20)·80] / [(40−30) + (40−20)] = 83,33 [57be1404, pp. 49–50].
- **Desvio médio:** D = (1/n) Σ |xi − x̄| [57be1404, p. 61].
- **Variância e desvio padrão:** S² = Σ(xi − x̄)² / (n − 1); σ² = Σ(xi − µ)² / n [57be1404, p. 64].
- **Variância de variável aleatória:** Var(X) = E[(X − µX)²] = E(X²) − µX² [1177dab4, p. 35].
- **Coeficiente de variação:** CV = 100 σ / µ [1177dab4, p. 33].
- **Esperança de transformação linear:** E(a + bX) = a + b E(X) [1177dab4, p. 32].
- **Teste z para proporção:** z_cal = (p̂ − π0) / √[π0(1 − π0)/n] [da107255, p. 10].
- **Teste t para uma média:** t = (X̄ − µ0) / (S/√n), gl = n − 1 [da107255, p. 17].
- **Teste t pareado:** t = D̄ / (S_D/√n), gl = n − 1 [da107255, p. 23].
- **Teste t para duas médias:** com variâncias iguais, ver seção de teste de hipóteses [da107255, p. 27].
- **Teste F:** F_cal = s²max / s²min [da107255, p. 29].
- **Qui-quadrado:** χ²_cal = Σ (n_ij − e_ij)² / e_ij, com e_ij = n_i· n_·j / n·· [da107255, p. 38]. Aderência: χ² = Σ (ni − ei)² / ei [da107255, p. 44].
- **Sturges (1926):** C = R / (1 + 3,322 log N) [2a52daea, p. 2].

## Questões de prova e exercícios

Os slides trazem exercícios e exemplos com a questão enunciada, mas em geral sem a resposta. Os temas que se repetem são:

- **Medidas de posição e dispersão:** média, mediana, moda, quartis e percentis de dados brutos e agrupados. Calcular amplitude, AIQ, desvio médio, variância e desvio padrão [57be1404].
- **Probabilidade:** construir o espaço amostral de dois dados e calcular P(eventos). Identificar eventos mutuamente exclusivos [35550001, pp. 32–57].
- **Variáveis aleatórias discretas:** feijões germinados por copo. Calcular P(X = x), E(X), Var(X), a porcentagem de copos com pelo menos um germinado, e o número mínimo de sementes para uma probabilidade alvo. Os slides trazem as questões, e as respostas, em parte, não constam [1177dab4, pp. 7–9, 36].
- **Binomial:** provadores que preferem uma fórmula; mutações em plantas irradiadas com p = 0,0001 (n = 1000 e 2000, e n mínimo para P ≥ 0,90) [51533cde, pp. 17–19]. As respostas não constam.
- **Poisson:** partículas alfa por minuto (λ = 5); quedas de rede (uma por semana, dois dias sem queda) [51533cde, pp. 24–25]. As respostas não constam.
- **Normal:** probabilidades com Z (P(0 < Z < 2,14), P(Z > 1,00) etc.); calibre de tomates; camarões (intervalo com 75% dos casos; valor superado por 7%); ovos em caixas de 60 unidades com 45% de ovos grandes [0e6cde92, pp. 15, 18, 22]. As respostas não constam.
- **Contínuas:** determinar a constante a de uma densidade f(x) = a·x³ em (0, 2]; verificar a densidade f(x) = 0,2 − 0,02x em (0, 10]; calcular probabilidades em intervalos e a média e a variância [1177dab4, pp. 36–38, 51–52]. As respostas não constam.
- **Teste de hipóteses:** proporção (tomates; sementes), média (balança; soja; café), pareado (suínos), não pareado (fungo), F e qui-quadrado (ameixeira; ciclo e virescência; Mendel). Os slides não trazem a conclusão [da107255, pp. 5–44].
- Não há prova resolvida nos documentos desta parte.

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| 57be1404 | posicao_dispersao.pdf | slides de medidas de posição e dispersão (90 pp.) | parcial (até a p. 65 de 90, linha 958 de 1.344); a partir da p. 66 não foi lido, incluindo o coeficiente de variação, listado no índice |
| 35550001 | probabilidade.pdf | slides de probabilidade (128 pp.) | parcial (até a p. 34 de 128, linha 633 de 1.754); o restante não foi lido |
| 57592ecf | Roteiro1-EXCEL.pdf | roteiro de tabela dinâmica e gráficos no Excel | integral |
| 2a52daea | Sturges1926.pdf | artigo de Sturges (1926) sobre intervalo de classe, com notas de outros autores | integral |
| 1fecd013 | tabela_qui_quadrado.pdf | tabela de valores críticos do qui-quadrado (OCR) | integral, com células ilegíveis |
| 80e6bb4c | tabela_t_student.jpg | tabela t-Student unilateral (imagem com OCR) | integral, com erros pontuais de OCR |
| da107255 | teste_hipoteses.pdf | slides de testes de hipóteses (44 pp.) | integral |
| 200911eb | Tipos_de_pesquisa_e_producao_de_dados.pdf | notas de aula sobre tipos de estudo e amostragem (17 pp.) | integral |
| 0e6cde92 | va_continuas.pdf | slides de variáveis aleatórias contínuas (22 pp.) | integral |
| 51533cde | va_discretas.pdf | slides de variáveis aleatórias discretas (27 pp.) | integral |
| 1177dab4 | variavel_aleatoria.pdf | slides de variáveis aleatórias (52 pp.) | integral |

## Termos de busca

estatística descritiva, média aritmética, mediana, moda, quartis, percentis, amplitude interquartílica, desvio médio, variância, desvio padrão, coeficiente de variação, distribuição de frequências, histograma, classe modal, método de Czuber, regra de Sturges, intervalo de classe, probabilidade, espaço amostral, evento mutuamente exclusivo, probabilidade clássica, probabilidade frequentista, variável aleatória discreta, Bernoulli, distribuição binomial, distribuição de Poisson, distribuição normal, padronização, correção de continuidade, teste de hipóteses, erro tipo I, nível de significância, teste t, teste z, teste F, teste pareado, qui-quadrado de independência, qui-quadrado de homogeneidade, qui-quadrado de aderência, Mendel, tabela de contingência, amostragem probabilística, delineamento experimental, replicação e aleatorização, Excel tabela dinâmica

{% endraw %}

[← disciplinas](./) · [painel](../)
