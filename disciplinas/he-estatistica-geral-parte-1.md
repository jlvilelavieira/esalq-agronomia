---
layout: default
title: "Estatística Geral: resumo do acervo (parte 1 de 4)"
description: "Pasta de origem: ESALQ/Estatistica Geral/ · 17 documentos neste resumo · período do material: 2007 (Aulas 1 a 7, de Vitor Ozaki) e 2014 (notas de Renata…"
---

# Estatística Geral: resumo do acervo (parte 1 de 4)

{% raw %}

Pasta de origem: `ESALQ/Estatistica Geral/` · 17 documentos neste resumo · período do material: 2007 (Aulas 1 a 7, de Vitor Ozaki) e 2014 (notas de Renata Alcarde e de Idemauro A. R. de Lara; dados de Andrade e Ogliari, 2007)

## Visão geral

A disciplina cobre estatística descritiva, probabilidade, distribuições amostrais e associação entre variáveis, com material de dois momentos. As Aulas 1 a 7 (2007, Prof. Dr. Vitor Ozaki, ESALQ/LCE) trazem introdução, descrição de dados, medidas-resumo e probabilidade. As notas de 2014 (Profa. Renata Alcarde) tratam de estatística descritiva, distribuições amostrais e medidas de associação. A nota de análise exploratória é de Prof. Idemauro Antonio Rodrigues de Lara. Há código em R para cada tema, uma planilha com 32 híbridos de milho e uma tabela da distribuição normal padrão obtida por OCR. A bibliografia citada é Andrade e Ogliari (2007), Bussab e Morettin (2002 e 2003), Iemma (1992), Tukey (1977), Vieira (1999), Magalhães e Lima (2005) e IBGE (1993). O conteúdo de probabilidade é o mais extenso nas aulas de 2007, e o de associação é o mais detalhado nas notas de 2014.

## Conteúdo por tema

### Descrição tabular e gráfica

Uma tabela tem título acima, cabeçalho com o conteúdo das colunas, coluna indicadora para as linhas, corpo, total, fonte e notas [258a4411, p. 3; 459e8c08, p. 3]. As séries podem ser categóricas, geográficas, cronológicas ou mistas [258a4411, p. 4-8].

Tabela de frequências: fi = ni / n. Frequência relativa = frequência / total. Frequência acumulada Fi, e acumulada relativa, para variáveis ordinais e quantitativas [459e8c08, p. 5-7; ee3fb48f, p. 12-14].

Classes para variáveis contínuas: número de classes K = √n, ou pela regra de Sturges, K = 1 + 3,32 log10 n. Amplitude da classe h = A / K, com A = máximo − mínimo. As classes devem cobrir todas as observações, com limite superior de uma igual ao inferior da seguinte, e cada valor em uma só classe [459e8c08, p. 9-11]. Exemplo: altura de 32 alunos em classes de 0,06 m, de 1,58 a 1,94 [459e8c08, p. 13-14]. Nas aulas de 2007, a variável Peso (44,0 a 95,0 kg) foi agrupada em faixas de amplitude 9,9 a partir de 40 kg [ee3fb48f, p. 16-18].

Gráficos para qualitativas: barras, setores (pizza) e Pareto [459e8c08, p. 16-20]. Para quantitativas: pontos (pequenos conjuntos), ramo-e-folhas, histograma e polígono de frequências, ogiva de Galton [459e8c08, p. 22-31]. Histograma de classes com amplitudes desiguais usa a densidade di = fi / hi, não a frequência [459e8c08, p. 34-35]. Cuidados: o eixo vertical muda a impressão do gráfico [ee3fb48f, p. 33-35].

Ramo-e-folhas: o dígito das dezenas é o ramo e o das unidades é a folha. O exemplo usa o comprimento das asas de 40 insetos, em mm [dd8e2069, p. 9-10; ee3fb48f, p. 36-39].

### Análise exploratória de dados (Tukey)

Separatrizes: quartis Qi, decis Di e percentis Pi. Método geral: Qi = x[i·n/4]. Método da interpolação linear: ℓ = p(n − 1) + 1, e Sp = x[int(ℓ)] + {x[int(ℓ+1)] − x[int(ℓ)]} × dec(ℓ) [dd8e2069, p. 2-5].

Resumo dos cinco números: mínimo, Q1, mediana, Q3 e máximo. Dele saem a dispersão inferior (md − min), a superior (max − md), o desvio quartil dQ = (Q3 − Q1)/2 e a simetria. Em distribuição simétrica, md − min ≈ max − md [dd8e2069, p. 11].

Curtose de Kelley: C(k) = (Q3 − Q1) / [2 (D9 − D1)]. Valor de referência 0,263: C(k) = 0,263 é mesocúrtica, menor é leptocúrtica e maior é platicúrtica [dd8e2069, p. 12].

Boxplot: limites discrepantes c1 = Q1 − 1,5(Q3 − Q1) = Q1 − 3dQ e c2 = Q3 + 3dQ. Valores fora desses limites são discrepantes [dd8e2069, p. 13-14].

### Medidas de posição (Aula 3, 2007)

Mediana: valor central da série ordenada. Se n é par, é a média das duas centrais. Moda: valor mais frequente. Média aritmética: soma dividida por n, e pode ser calculada com as frequências relativas [ee3fb48f, p. 8-12; 2b53623f, p. 5-15].

Exemplo da variável Filhos (50 alunos): moda 1,0, mediana 1,0 e média 1,7 [2b53623f, p. 9-12]. A média é sensível a valores atípicos, e a mediana é mais adequada nesse caso. Mediana, moda e média para 24 valores: 17,5; 17,0 e 17,0. Com o valor 525 no lugar de 25, a média vai a 38,3 e a mediana e a moda ficam em 17,0 [2b53623f, p. 19-25]. Média só para quantitativas; mediana para ordinais; moda para nominais [2b53623f, p. 21].

### Medidas de dispersão, quantis e boxplot (Aula 4, 2007)

Desvio médio, variância (com divisor n, como no material), desvio-padrão e amplitude. Coeficiente de variação CV = s / x̄ [56387307, p. 3-15]. Assimetria: Assimetria1 = (média − moda) / s e Assimetria2 = 3(média − mediana) / s. É positiva para assimetria à direita [56387307, p. 16-17].

Exemplo de quatro grupos com 5 observações cada: grupo A, dm = 1,2 e var = 2,0; grupo D, dm = 1,0 e var = 2,0 [56387307, p. 12-13].

Quantil de ordem p: q(p). Quartis: q(0,25), q(0,50) e q(0,75). Com 9 valores (2, 3, 5, 7, 8, 10, 11, 12, 15), a mediana é 8, q(0,20) = 3,6 e q(0,75) = 11,25 [56387307, p. 19-28]. Nomes: 1º quartil = 25º percentil; mediana = 5º decil = 50º percentil [56387307, p. 29].

Boxplot: LI = q1 − 1,5dq e LS = q3 + 1,5dq. Valores entre LI e LS são adjacentes; os de fora são atípicos, marcados com asterisco. Exemplo com 40 valores: Q1 = 17, Q3 = 20, dq = 3, LS = 24,5, LI = 12,5 e atípico 29 [56387307, p. 30-36]. A mediana é medida resistente; média e desvio-padrão não [56387307, p. 37].

### Associação entre variáveis quantitativas (notas de 2014)

Diagrama de dispersão para dois pares de valores. Coeficiente de correlação linear de Pearson: r = [n Σxy − Σx Σy] / √{[n Σx² − (Σx)²] [n Σy² − (Σy)²]}, com −1 ≤ r ≤ 1 [f0eb0d5a, p. 4-11].

Exemplo de matéria seca (Y, g/m²) e radiação fotossintética (X, W/m²), n = 10: Σx = 4553, Σy = 2560, Σxy = 1669880, r = 0,9953 [f0eb0d5a, p. 12-14].

Reta de mínimos quadrados: ŷ = α̂ + β̂x, com β̂ = [n Σxy − Σx Σy] / [n Σx² − (Σx)²] e α̂ = ȳ − β̂x̄. No exemplo, β̂ = 0,531 (g/W) e α̂ = 14,154 g/m² [f0eb0d5a, p. 15-21].

Qualidade do ajuste: resíduo ei = yi − ŷi. Padronizado zi = ei / √(Σe²/(n − 2)). Na prática, |z| ≤ 2 indica bom ajuste. O gráfico de resíduos contra preditos ou contra X deve ser sem padrão [f0eb0d5a, p. 20-23]. No exemplo, o primeiro resíduo é 13,71 g/m² [f0eb0d5a, p. 20].

Outros exemplos do material: espaçamento de linhas e fração de radiação extinta na soja (dez valores, de 0,2 a 1,1 m) [f0eb0d5a, p. 6]; salinidade e temperatura na Lagoa da Conceição, em Florianópolis, SC [f0eb0d5a, p. 8].

### Associação entre variáveis qualitativas (notas de 2014)

Tabela de contingência com r linhas e s colunas, com totais marginais e porcentagens por linha, por coluna ou pelo total [f0eb0d5a, p. 27-34].

Exemplo de 32 híbridos de milho (1987/88): tipo de grão (dentado, semidentado, semiduro) por resistência à ferrugem (r, mr, ms, s) [f0eb0d5a, p. 28]. Os dados em planilha estão em [ccfc3f94].

Exemplo de 50 materiais de feijão-vagem: hábito de crescimento (3 = indeterminado trepador, 4 = independente prostrado) por porte. Trepador: 1 com hábito 3 e 28 com hábito 4 (29 no total, 58%). Ereto na base: 2 e 3 (5 no total, 10%). Prostrado: 13 e 3 (16 no total, 32%) [f0eb0d5a, p. 33-34].

Perfil linha: exemplo de 120 aves por local da floresta e estação. Primavera: 50,8% em árvores, 33,9% em arbusto e 15,3% no chão. Outono: 21,3%, 36,1% e 42,6% [f0eb0d5a, p. 36-37].

Qui-quadrado: frequência esperada fij = (ni· × n·j) / n··. Estatística χ² = Σ (nij − fij)² / fij. No exemplo das aves, χ² = 15,0501 [f0eb0d5a, p. 40-43].

Coeficiente de contingência de Pearson: C = √[χ² / (χ² + n)]. No exemplo, C = 0,3338. Como o limite superior de C depende de t = mín(linhas, colunas), usa-se C* = C / [(t − 1)/t]. Com t = 2, C* = 0,4721 [f0eb0d5a, p. 44-46].

### Probabilidade (Aulas 5 a 7, 2007)

Experimento aleatório, espaço amostral S e evento. Probabilidade clássica: P(A) = m / n, para n resultados igualmente possíveis dos quais m são favoráveis [3578501b, p. 4-21]. Axiomas: 0 ≤ P(A) ≤ 1; P(S) = 1; soma para eventos mutuamente exclusivos. Consequências: P(Ā) = 1 − P(A); P(A ∪ B) = P(A) + P(B) − P(A ∩ B) [3578501b, p. 22-23].

Árvores de probabilidade: urna com 2 bolas cinzas e 3 verdes, sem reposição. P(2ª cinza) = 2/5. P(V | C) = 3/4 [3578501b, p. 30-39].

Probabilidade condicional: P(A | B) = P(A ∩ B) / P(B) [6? 8/40fbd0c4 não; use 8a3e9ae5, p. 3]. Eventos independentes: P(A ∩ B) = P(A) P(B). Com reposição na urna, as extrações são independentes [8a3e9ae5, p. 4-9].

Cubos e bolas: P(A ∪ B) = 8/9 com P(A) = P(B) = 5/9 e P(A ∩ B) = 2/9. Sem reposição, P(duas vermelhas) = 30/110 e, com reposição, (6/11)² = 36/121 [8a3e9ae5, p. 11-19]. Caso contínuo: roleta de 0 a 1, em que a probabilidade é o comprimento do intervalo [8a3e9ae5, p. 23-25].

Teorema de Bayes: P(Bi | A) = P(A | Bi) P(Bi) / Σj P(A | Bj) P(Bj). Probabilidades totais: P(A) = Σ P(A | Bi) P(Bi). Exemplo do dado: S = {2, 4, 6} após saber que saiu par; P(B | A) = 1/3 [9ebbcc42, p. 3-8].

Exemplo de seguro com seca: P(e1) = 0,8 (houve dano) e P(e2) = 0,2. Probabilidades condicionais da peritagem: P(f1|e1) = 0,1, P(f2|e1) = 0,4, P(f3|e1) = 0,5, P(f1|e2) = 0,6, P(f2|e2) = 0,3 e P(f3|e2) = 0,1 [9ebbcc42, p. 9-10].

### Distribuições amostrais (notas de 2014)

Exemplo de 4 suínos (68, 80, 84 e 87 kg), com π = P(peso < 75 kg) = 0,25, µ = 79,8 kg, σ² = 52,18 kg² e σ = 7,22 kg [47f0c394, p. 3-4]. Com amostras de 2 suínos com reposição: média de P̂ = π e variância π(1 − π)/n = 0,09375 [47f0c394, p. 5-9]. Para binomial, µ = nπ e σ² = nπ(1 − π), e P̂ tem aproximação normal com µ = π e σ² = π(1 − π)/n. Sem reposição, a variância é corrigida [47f0c394, p. 10].

Distribuição amostral da média: média igual a µ e variância σ²/n. No exemplo, a média das 16 médias é 79,75 kg e a variância é 26,09 kg² = 52,18/2 [47f0c394, p. 13-16]. Teorema Central do Limite: para n ≥ 30, X̄ ~ N(µ, σ²/n) [47f0c394, p. 17].

### Introdução e conceitos (Aula 1, 2007)

Estatística é a ciência de obter conclusões a partir de dados. A estatística descritiva resume e organiza. A indutiva ou inferencial generaliza da amostra para a população, com probabilidade. Amostragem trata de como obter uma amostra representativa [e31bd698, p. 12-36]. População é o conjunto de todas as observações potenciais; censo é a pesquisa de todos; amostra é um subconjunto finito [e31bd698, p. 35-36]. Levantamento e experimento são tipos de pesquisa; o experimento pode provar relação de causa e efeito [e31bd698, p. 25-26].

Avaliação prevista: P1 em 12/09, P2 em 24/10, P3 em 28/11, prova extra em 03/12. Média = (2P1 + 2P2 + 3P3) / 7. Aprovação: média ≥ 5,0 e frequência ≥ 70% [e31bd698, p. 6-7].

### Variáveis e tabelas de frequência (Aula 2, 2007)

Variáveis qualitativas (nominais ou ordinais) e quantitativas (discretas ou contínuas) [ee3fb48f, p. 3-7]. Exemplos com 50 alunos (Magalhães e Lima, 2005): Sexo, 37 F (0,74) e 13 M (0,26); Idade, de 17 a 25 anos, com 9 alunos de 17 anos e 22 de 18 anos; Toler, com 42% em "P", 38% em "M" e 20% em "I" [ee3fb48f, p. 13-25]. Variável TV (horas por semana) em faixas de 0 a 5,9, 6 a 11,9, 12 a 17,9, 18 a 23,9 e 24 a 36, com frequências 14, 17, 11, 4 e 4 [ee3fb48f, p. 21].

### Códigos e dados em R

Os arquivos de código reproduzem as tabelas e gráficos: vetores, fatores e tabelas de frequência, barras, frequências acumuladas, histograma com regra de Sturges e ogivas de Galton [4029a654]. Há código de correlação e regressão linear com os exemplos de radiação e produção, e diagnóstico de resíduos [1acc9bd9]. Outro arquivo tem o código das tabelas de contingência, incluindo os dados de aves [e5f66133].

A planilha de 32 híbridos de milho tem as colunas híbrido, rendimento, ciclo, altura da planta, altura da espiga, tipo de grão e resistência à ferrugem. O rendimento vai de 3973 (híbrido 23) a 6388 (híbrido 1). A unidade do rendimento não consta no arquivo [ccfc3f94].

### Tabela da distribuição normal padrão

Tabela III, com P(0 < Z < z). Valores lidos sem erro: z = 1,0 → 0,34134; z = 2,0 → 0,47725; z = 3,0 → 0,49865. O reconhecimento por OCR tem falhas em algumas células, que ficam [ilegível] e não devem ser usadas sem conferência [ce7dfb3d].

## Números, tabelas e recomendações

- Aprovação em 2007: média ≥ 5,0 e frequência ≥ 70% [e31bd698, p. 7].
- Teorema Central do Limite: n ≥ 30 [47f0c394, p. 17].
- Regra de Sturges: K = 1 + 3,32 log10 n [459e8c08, p. 10].
- Limite de discrepância do boxplot: Q1 − 1,5(Q3 − Q1) e Q3 + 1,5(Q3 − Q1) [dd8e2069, p. 13].
- Critério de bom ajuste: resíduo padronizado entre −2 e 2 [f0eb0d5a, p. 21].
- Reserva de referência de Kelley: 0,263 [dd8e2069, p. 12].

## Fórmulas e métodos

- Média: x̄ = Σ xi / n; x̄ = Σ fi xi para dados agrupados [2b53623f, p. 13-15].
- Variância e desvio-padrão: var = Σ (xi − x̄)² / n; s = √var [56387307, p. 9-14].
- CV = s / x̄ [56387307, p. 15].
- Quantil de ordem p, por interpolação linear [56387307, p. 25-27].
- Correlação de Pearson, regressão e resíduos (ver seção de associação) [f0eb0d5a, p. 10-23].
- Qui-quadrado de independência e coeficiente de contingência (ver seção de associação) [f0eb0d5a, p. 40-46].
- Teorema de Bayes e probabilidades totais (ver seção de probabilidade) [9ebbcc42, p. 6-8].

## Questões de prova e exercícios

- Exercício de probabilidade: pessoa vivas daqui a 30 anos, homem com p = 2/5 e mulher com p = 2/3. Respostas do material: ambos vivos 4/15; só o homem 2/15; só a mulher 6/15; nenhum 3/15; pelo menos um 12/15 [3578501b? use 6 — 8a3e9ae5, p. 26-29].
- Exercício de eventos: P(A) = 0,2, P(B) = p, P(A ∪ B) = 0,6. Respostas: exclusivos, p = 0,4; independentes, p = 0,5 [8a3e9ae5, p. 30-32].
- Exercício de três fábricas com lotes de 100, 200 e 300 peças e defeitos de 10%, 5% e 1%. Respostas: P(A) = 1/6; P(D | A) = 0,1; P(D) = 23/600; P(A | D) = 10/23 [8a3e9ae5, p. 33-36].
- Exercício de tabela de frequências para número de irmãos, peso e altura, e gráficos de barras e setores para a variável Toler. Sem resposta no material [459e8c08, p. 8, 15, 21].
- Exercícios sem resposta de distribuições amostrais: 500 latas com P = 0,05, pergunta sobre 6% ou mais e 4% ou menos; e média de 1947 alunos com µ = 60,5 kg e σ = 12 kg, n = 36 [47f0c394, p. 11, 18]. Pela fórmula do material, o desvio-padrão da média é σ / √n = 2 kg; as demais respostas não constam.
- Exercício do Teorema de Bayes com duas moedas (probabilidades de cara 0,5 e 0,8). Resposta não consta [9ebbcc42, p. 11].
- Exercício de estatística descritiva com as variáveis Idade e Exerc (horas de atividade física por semana) em diagrama de ramo-e-folhas. Sem resposta [459e8c08, p. 26].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| dd8e2069 | analise_exploratoria_tukey.pdf | notas: separatrizes, cinco números, curtose, boxplot | integral |
| f0eb0d5a | associacao.pdf | notas de 2014: correlação, regressão, contingência | parcial (até a linha 749 de 846; até a página 57 de 67) |
| e5f66133 | associacao.R.txt | código R de associação | integral |
| 4029a654 | codigos_aula1.txt | código R de estatística descritiva | integral |
| 1acc9bd9 | correlacao.R.txt | código R de correlação e regressão | integral |
| ccfc3f94 | dados_andrade_ogliari.xls | 32 híbridos de milho, com rendimento, ciclo, altura e resistência | integral |
| 258a4411 | Descricao_tabular_e_grafica.pdf | notas de 2014: tabelas, séries e gráficos | integral |
| 459e8c08 | descritiva.pdf | notas de 2014: tabelas de frequência, classes e gráficos | integral |
| ce7dfb3d | distribuicao_normal_padrao.png | tabela III, normal padrão (OCR) | integral (com falhas de OCR) |
| 47f0c394 | distribuicoes_amostrais.pdf | notas de 2014: proporção, média e TCL | integral |
| e31bd698 | Aula 1.pdf | introdução: conceitos, avaliação e bibliografia (2007) | integral (1 página sem texto) |
| ee3fb48f | Aula 2.pdf | variáveis, tabelas e gráficos (2007) | integral |
| 2b53623f | Aula 3.pdf | medidas de posição (2007) | integral |
| 56387307 | Aula 4.pdf | medidas de dispersão, quantis e boxplot (2007) | integral |
| 3578501b | Aula 5.pdf | probabilidade: conceitos, axiomas e árvores (2007) | integral (1 página sem texto) |
| 8a3e9ae5 | Aula 6.pdf | probabilidade condicional e independência (2007) | integral |
| 9ebbcc42 | Aula 7.pdf | teorema de Bayes (2007) | integral |

Os arquivos de código e a planilha de milho não repetem o conteúdo das notas. As aulas de 2007 e as notas de 2014 tratam de temas próximos com enfoques distintos.

## Termos de busca

estatística geral, estatística descritiva, estatística indutiva, inferência, população, amostra, censo, variável qualitativa, variável quantitativa, tabela de frequências, frequência acumulada, classes, regra de Sturges, histograma, polígono de frequências, ogiva de Galton, ramo e folhas, boxplot, quartis, decis, percentis, mediana, moda, média, desvio-padrão, coeficiente de variação, assimetria, curtose, correlação de Pearson, regressão linear, resíduos padronizados, tabela de contingência, qui-quadrado, coeficiente de contingência, probabilidade condicional, teorema de Bayes, probabilidades totais, eventos independentes, distribuição binomial, distribuição normal padrão, distribuição amostral, teorema central do limite, R, híbridos de milho

{% endraw %}

[← disciplinas](./) · [painel](../)
