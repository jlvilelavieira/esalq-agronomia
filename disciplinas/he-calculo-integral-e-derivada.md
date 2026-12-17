---
layout: default
title: "Cálculo Integral e Derivada: resumo do acervo"
description: "Pasta de origem: ESALQ/Cálculo Integral e Derivada · 23 documentos neste resumo · período do material: 2009 a 2014 (plano de ensino do 1º semestre de…"
---

# Cálculo Integral e Derivada: resumo do acervo

{% raw %}

Pasta de origem: `ESALQ/Cálculo Integral e Derivada` · 23 documentos neste resumo · período do material: 2009 a 2014 (plano de ensino do 1º semestre de 2014; apostila de 2012; relatório de bolsa de 2013; referência a material de 2009; arquivos com data de modificação de 2014)

## Visão geral

Material de apoio da disciplina de Cálculo I (código LCE0120) do Departamento de Ciências Exatas da ESALQ, com listas de exercícios, gabaritos, uma apostila e material de apoio computacional. O plano de ensino de 2014 traz quatro turmas, com Cristian Marcelo Villegas Lobos entre os docentes listados; a apostila de 2012 tem como autores Roseli Aparecida Leandro, Cristian Villegas e Everton Batista da Rocha [e0004032, p. 1]. O relatório de iniciação científica (2013) tem como orientador Cristian Marcelo Villegas Lobos [e8958a3b, p. 1].

Os temas mais bem cobertos pelas listas são funções (domínio, imagem, composição, inversa, paridade), limites (laterais, no infinito, fundamentais), assíntotas e continuidade, com gabaritos em boa parte dos casos. Derivadas aparecem só como lista de enunciados, sem gabarito [390c1184]. Integrais, funções beta e gama e a parte de derivadas da apostila não foram lidos (ver "Documentos lidos"). Há também um bloco de scripts de exemplo de modelos não lineares (formato de ajuda em R), que trata de modelos de crescimento e de resposta, sem o texto das fórmulas.

## Conteúdo por tema

### Funções: conceitos, domínio, paridade e composição

Função é uma lei que associa a cada x do domínio um único y do contradomínio; o domínio, quando não especificado, é o conjunto de reais para os quais a função é definida [e0004032, p. 10]. Gráfico: nenhuma reta vertical corta o gráfico em mais de um ponto [e0004032, p. 10].

Paridade: f é par se f(−x)=f(x) e ímpar se f(−x)=−f(x), sempre com −x no domínio. O gráfico do par é simétrico em relação ao eixo y; o do ímpar, em relação à origem [e0004032, p. 11]. Monotonicidade: estritamente crescente se x<y implica f(x)<f(y) [e0004032, p. 11].

Composição: (g∘f)(x)=g(f(x)), com o domínio formado pelos x do domínio de f cujo f(x) está no domínio de g [e0004032, p. 11]. A álgebra de funções (soma, diferença, produto, quociente e produto por λ) é definida no domínio comum [e0004032, p. 12].

Injetora, sobrejetora e bijetora; f é invertível se e somente se for bijetora. O gráfico de f⁻¹ é simétrico ao de f em relação à reta y=x [e0004032, p. 12].

Exercícios com gabarito: para f(x)=x⁴−3x+1, f(1)=−1, f(−1)=5, f(0)=1 e f(√2)=5−3√2; para g(x)=√(x−1)+2x, g(1)=2, g(5)=12, g(10)=23 e g(3)=√2+6 [e65c348f, p. 4]. Para f(x)=8−3x e g(x)=2x²+1, (f∘g)(x)=5−6x² e (g∘f)(x)=18x²−96x+129 [e65c348f, p. 5]. Inversas: f(x)=9x−4 tem inversa (x+4)/9 [e65c348f, p. 2 e 6].

### Funções básicas

- Afim, f(x)=ax+b, a≠0: domínio e imagem iguais a R; gráfico é uma reta; a é a tangente do ângulo com o eixo x; b=0 dá a função linear [e0004032, p. 14].
- Quadrática, f(x)=ax²+bx+c, a≠0: parábola com eixo paralelo ao eixo y; concavidade para cima se a>0 e para baixo se a<0; vértice V(−b/2a, −Δ/4a); raízes x=(−b±√Δ)/2a, com Δ=b²−4ac. Δ>0 dá duas raízes reais e diferentes; Δ=0, duas raízes reais iguais; Δ<0, nenhuma raiz real [e0004032, p. 14–15].
- Modular: |x| = x se x≥0 e −x se x<0 [e0004032, p. 15].
- Exponencial, f(x)=aˣ (a>0, a≠1): crescente se a>1 e decrescente se 0<a<1. Em inequações, a desigualdade se inverte quando 0<a<1 [e0004032, p. 15–16].
- Logarítmica, f(x)=log_a x, definida em R*₊, inversa da exponencial. Propriedades: log_b(ac)=log_b a+log_b c; log_b(a/c)=log_b a−log_b c; log_b(aᵅ)=α log_b a; mudança de base log_b a = log_e a / log_e b [e0004032, p. 16–17].

### Pré-cálculo: conjuntos, fatoração, equações e inequações

Revisão de notação e conjuntos numéricos (N, Z, Q, I, R) e de intervalos [e0004032, p. 6–7]. Fatoração em oito casos (fator comum, agrupamento, diferença de quadrados, quadrado e cubo perfeitos, soma e diferença de cubos, trinômio do 2º grau) [e0004032, p. 7–8]. Binômio de Newton (x+y)ⁿ=Σ C(n,k) xⁿ⁻ᵏyᵏ e triângulo de Pascal [e0004032, p. 8–9].

Problemas de aplicação resolvidos: lucro L=50x−2000 igual a 5000 dá 140 unidades; custo C=5000+15x igual a 8000 dá 200 camisas; lucro L=30x−4000 acima de 11000 para x>500 unidades; receita R=100p−5p² igual a 375 dá p=5 ou p=15; lucro L=−x²+10x−16 é nulo para x=2 ou x=8 [48c1deab, p. 2–3]. Intervalo de 95% para a vida x de bateria, |(x−24)/4|<1,96, dá 16,16<x<31,84 meses [48c1deab, p. 2–3].

### Limites, continuidade e assíntotas

Limites laterais e bilaterais: exemplo com a função sinal(x), cujo limite em 0 não existe, pois o lateral à esquerda é −1 e o da direita é 1 [945b45ff, p. 2–3]. Para g(x) definida por partes (x+5 para x<−3; √(9−x²) em [−3,3]; 3−x para x>3), o limite em −3 não existe (2 pela esquerda, 0 pela direita) e o limite em 3 vale 0 [945b45ff, p. 3].

Limites no infinito e infinitos, com as regras de racionalização e de divisão pela maior potência [492d9408, p. 1–2, 7–8]. Limite fundamental sen(x)/x → 1 e segundo limite fundamental (1+1/x)ˣ → e, com os exercícios de aplicação [492d9408, p. 2].

Assíntotas: lista com funções racionais, irracionais e exponenciais, pedindo assíntotas horizontais e verticais e o traçado do gráfico [04456820, p. 1]. Saídas do programa Maple confirmam os limites [c2219676, p. 1–7]. Exemplos com gabarito: 5x/(3x−1) tem assíntota vertical x=1/3 e horizontal y=5/3; (2−3x)/(3+5x) tem assíntota vertical x=−3/5 e horizontal y=−3/5; 2/√(x²−4) tem verticais x=±2 e horizontal y=0 [492d9408, p. 5–6].

Continuidade: função definida por partes, f(x)=kx para x<2 e 3x² para x≥2, contínua se k=6 [492d9408, p. 9]. Verificação de continuidade em pontos específicos, com resposta "contínua" ou "não contínua" [492d9408, p. 9].

### Derivadas (somente enunciados)

A lista 6 traz exercícios de derivada de funções exponenciais, logarítmicas e polinomiais, como f(x)=eˣ²−5x−234 e f(x)=ln(4x⁵−23x), sem gabarito [390c1184, p. 1].

### Estudo completo de funções

Lista com estudo completo (crescimento e decrescimento, concavidade, extremos relativos, assíntotas e gráfico) para funções como 5−1/x, 1/(x−2)³, e⁻ˣ², x⁴, x³, −3x⁵+5x³, √x e (x²−3)/(x−1) [27c2cdb8, p. 1]. O gabarito correspondente foi extraído por OCR com qualidade muito baixa, quase sem texto legível [2a5665c7].

### Aplicações e modelos de regressão não linear

Michaelis-Menten: V(x)=v·x/(k+x), com x≥0 a concentração do nutriente no solo. Com v=5 M/s e k=10 M, V tende a 0 quando x tende a 0 e a v=5 M/s quando x tende a +∞; por isso v é a assíntota horizontal e representa a velocidade máxima de absorção [492d9408, p. 2 e 6–7].

Mitscherlich: y(x)=A(1−e^(−cx)), com x dose de adubo e A o valor máximo de produtividade. No exemplo de nitrogênio, y(x)=99,59(1−e^(−0,051x)) [492d9408, p. 2–3]. Cerrato & Blackmer, alternativa citada: g(x)=a+bx+c√x, com g(x)=−38,07−1,65x+29,97√x. Quando a dose tende a zero, y tende a 0 e g tende a −38,07, produtividade negativa sem sentido prático; quando a dose cresce, y tende a A=99,59 e g tende a −∞ [492d9408, p. 3, 7–8]. O gabarito conclui que, na faixa de doses do experimento, os dois modelos descrevem bem a relação [492d9408, p. 8].

Dose-resposta de inseticida: p(x)=1/(1+e^(8−0,05x)), com x em µg. Para dose excessiva, p tende a 1 (morte certa); para dose quase nula, p ≈ 0,0003353501 (cerca de 0,03%) [492d9408, p. 3–4, 8–9].

Sensação térmica W(v) por partes, com ar a 30 °F: o gabarito é ilegível na extração e não deve ser reproduzido [492d9408, p. 4–5].

Esfera oca carregada: intensidade do campo E(x)=0 para x<R e E(x)=1/x² para x>R. O gabarito conclui que a função não é contínua no intervalo aberto (0,∞) [492d9408, p. 4–5, 9].

Demanda de café: Q(p)=4374/p² kg por semana, com preço p(t)=0,04t²+0,2t+12 US$/kg após t semanas. Após 10 semanas, p=18 e a demanda é 13,5 kg [e65c348f, p. 2 e 6]. A demanda de 30,375 kg ocorre em t=0 (p=12) [e65c348f, p. 6; o gabarito traz "230,375", que parece erro de extração de 30,375].

### Scripts de modelos não lineares (formato de ajuda em R)

Os arquivos são exemplos de funções de modelos auto-iniciais para `nls`. Cada um mostra o nome da função, os parâmetros e o uso com dados de exemplo. Os gráficos de ilustração indicam o significado de cada parâmetro. Nos textos lidos, as fórmulas não aparecem; só a lista de parâmetros:
- SSasymp (regressão assintótica): Asym, resp0, lrc; exemplo com dados de Loblolly [35c5e1fa].
- SSasympOff (assintótica com deslocamento): Asym, lrc, c0; exemplo com CO2 [322dd7b1].
- SSasympOrig (assintótica passando pela origem): Asym, lrc [652ab0b7].
- SSbiexp (biexponencial): A1, lrc1, A2, lrc2; exemplo com Indometh [ea5d5a2d].
- SSfol (modelo de compartimento de primeira ordem): lKe, lKa, lCl, com Dose e Time; exemplo com Theoph [98e60ab0].
- SSfpl (logística de quatro parâmetros): A, B, xmid, scal; exemplo com ChickWeight [25b9213f].
- SSlogis (logística): Asym, xmid, scal; o gráfico marca φ1 (assíntota), φ2 (ponto médio) e φ3 (escala) [6cf05345].
- SSgompertz (Gompertz): Asym, b2, b3; exemplo com DNase [df4a34bc].
- SSmicmen (Michaelis-Menten): Vm, K; exemplo com Puromycin, Vm=200 e K=0,05 [ba47c6e6].
- SSweibull (Weibull): Asym, Drop, lrc, pwr; exemplo com ChickWeight [295ee306].

### Uso de software: Maple

O relatório de iniciação científica (2013) desenvolveu um manual do Maple, versão 14, para cálculo: sintaxe (ponto e vírgula, dois-pontos para salvar na memória), operações e precedência, forma decimal com `evalf`, ajuda, nomeação de funções, comentários com `#`, operações simbólicas (`expand`, `factor`, `simplify`), `solve`, `restart`, gráficos com `plot` e `plot3d`, cor e transparência de traçado, e limites com `Limit` e `limit` com a opção `dir` para limites laterais [e8958a3b, p. 9–25]. O relatório parte da observação de que apenas cerca de 50% dos alunos de Ciências Agrárias da ESALQ eram aprovados em Cálculo [e8958a3b, p. 4].

Bibliografia citada no relatório: Boulos (1973), para introdução; Thomas Junior e Finney (1985), para aplicações em engenharia e ciências físicas; Salvadori e Schwarz (1954), em inglês; Andrade e Ogliari (2007), para estatística em Ciências Agrárias; Gomes e Garcia (2002), para ensaios de lavoura [e8958a3b, p. 6–7].

## Números, tabelas e recomendações

- Plano de ensino 2014: média = (2P1 + 3P2 + 3P3)/8; provas em 01/abr, 20/mai e 16/jun; recuperação para média de 3 a 5, após o fim das aulas; prova repositiva em 24/06 [cc70148b, p. 1–2].
- Relatório de iniciação científica: 50% de aprovação em Cálculo para alunos de Ciências Agrárias da ESALQ (ano de referência 2013) [e8958a3b, p. 4].
- Michaelis-Menten (exemplo): v=5 M/s, k=10 M [492d9408, p. 2 e 6].
- Mitscherlich (exemplo): A=99,59; c=0,051 (dose em kg/ha de nitrogênio; unidade de produtividade em kg/ha) [492d9408, p. 2–3].
- Cerrato & Blackmer (exemplo): a=−38,07; b=−1,65; c=29,97 [492d9408, p. 3].
- Dose-resposta (exemplo): p(x)=1/(1+e^(8−0,05x)), dose em µg; p≈0,000335 para dose quase nula [492d9408, p. 8–9].

## Fórmulas e métodos

- Vértice da parábola: V(−b/2a, −Δ/4a); raízes: x=(−b±√Δ)/2a; Δ=b²−4ac [e0004032, p. 14–15].
- Binômio de Newton: (x+y)ⁿ = Σ_{k=0}^{n} C(n,k) xⁿ⁻ᵏ yᵏ, com C(n,k)=n!/(k!(n−k)!) [e0004032, p. 8].
- Logaritmo, mudança de base: log_b a = log_e a / log_e b [e0004032, p. 17].
- Michaelis-Menten: V(x)=v·x/(k+x); limite em +∞ igual a v [492d9408, p. 2 e 6–7].
- Mitscherlich: y(x)=A(1−e^(−cx)); limite em +∞ igual a A [492d9408, p. 2–3, 7].
- Limite fundamental: sen(x)/x → 1 quando x → 0; (1+1/x)ˣ → e quando x → ∞ [492d9408, p. 2].
- Procedimento para estudo completo de função: crescimento e decrescimento, concavidade, extremos relativos, assíntotas e gráfico [27c2cdb8, p. 1].
- Procedimento para assíntotas horizontais e verticais: calcular os limites no infinito e os limites laterais nos pontos onde o denominador se anula [04456820, p. 1–4; c2219676].

## Questões de prova e exercícios

As listas repetem os mesmos tipos de questão: verdadeiro ou falso para conjuntos numéricos; cálculo de domínio e imagem de funções; composição e inversa; problemas de lucro, custo e receita de primeiro e segundo graus; inequações modulares e exponenciais; limites laterais de funções definidas por partes; limites no infinito de funções racionais; assíntotas de funções racionais e irracionais; e estudo completo de funções.

Exercícios com resposta no gabarito, que servem de modelo: os de inversa de função e de composição [e65c348f]; os de limites laterais e de funções por partes [945b45ff]; os de assíntotas [492d9408]; os de dose-resposta e de Michaelis-Menten [492d9408].

## Documentos lidos

| id8 | arquivo | o que é | leitura |
|---|---|---|---|
| b9c18530 | assintotas(sala_aula).pdf | aula de assíntotas com saídas do Maple (OCR) | integral |
| cc70148b | LCE0120_Calculo I(Turma_3).pdf | plano de ensino, 1º semestre de 2014 | integral |
| 48c1deab | Lista1_pre_calculo(Cristian).pdf | exercícios de revisão, com gabarito | integral |
| e65c348f | Lista2(Cristian).pdf | exercícios de funções, com gabarito | integral |
| 492d9408 | Lista4_gabarito.pdf | limites, assíntotas, continuidade e modelos, com gabarito | integral |
| 390c1184 | lista6.pdf | exercícios de derivadas, sem gabarito | integral |
| c2219676 | lista_assintotas(gabarito).pdf | saídas do Maple para assíntotas (gabarito) | integral |
| 04456820 | lista_assintotas_Parte_I.pdf | exercícios de assíntotas, sem gabarito | integral |
| 2a5665c7 | lista_concavidade(gabarito).pdf | gabarito de estudo de funções (OCR de baixa qualidade) | sem conteúdo aproveitável |
| 27c2cdb8 | lista_concavidade.pdf | exercícios de estudo completo de funções | integral |
| 945b45ff | lista_limite.pdf | exercícios de limites, com gabarito | integral |
| e8958a3b | relatório de iniciação científica sobre o Maple no ensino de Cálculo (nome do arquivo contém nome de aluno; localizar pelo id8) | relatório de 2013 | parcial (até a linha 562 de 900; páginas 1 a 25) |
| 35c5e1fa | SSasymp.R.txt | ajuda do modelo assintótico | integral |
| 322dd7b1 | SSasympOff.R.txt | ajuda do modelo assintótico com deslocamento | integral |
| 652ab0b7 | SSasympOrig.R.txt | ajuda do modelo assintótico pela origem | integral |
| ea5d5a2d | SSbiexp.R.txt | ajuda do modelo biexponencial | integral |
| 98e60ab0 | SSfol.R.txt | ajuda do modelo de compartimento | integral |
| 25b9213f | SSfpl.R.txt | ajuda da logística de quatro parâmetros | integral |
| df4a34bc | SSgompertz.R.txt | ajuda do modelo de Gompertz | integral |
| 6cf05345 | SSlogis.R.txt | ajuda do modelo logístico | integral |
| ba47c6e6 | SSmicmen.R.txt | ajuda do modelo de Michaelis-Menten | integral |
| 295ee306 | SSweibull.R.txt | ajuda do modelo de Weibull | integral |
| e0004032 | texto_calculo_versao5.pdf | apostila de Cálculo, 2012 | parcial (até a linha 478 de 1674; até a página 17 do PDF; capítulos 1 e 2 e parte do 3 não lidos) |

Observações de revisão: no gabarito 492d9408, o limite assintótico do item 3 (f) é indicado como y=0, mas o limite de 2x²/(9−x²) quando x tende ao infinito é −2; conferir no original. No gabarito 2a5665c7 a extração é ruim: o texto sobre o estudo completo está quase ilegível. A apostila 2012 não foi lida além da página 17: a parte de limites (cap. 3), derivadas (cap. 4), integrais (cap. 5), funções beta e gama (cap. 6) e o restante ficaram de fora do resumo.

## Termos de busca

cálculo integral e derivada; cálculo I; limites laterais; limites no infinito; assíntotas horizontais; assíntotas verticais; continuidade de funções; funções inversas; composição de funções; paridade de funções; função afim; função quadrática; função logarítmica; função exponencial; limite fundamental; estudo completo de funções; Michaelis-Menten; Mitscherlich; resposta à adubação nitrogenada; dose-resposta; modelo logístico; Gompertz; Weibull; regressão não linear; nls R; Maple; pré-cálculo; binômio de Newton; triângulo de Pascal

{% endraw %}

[← disciplinas](./) · [painel](../)
