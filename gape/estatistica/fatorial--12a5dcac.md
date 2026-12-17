---
layout: default
title: "Fatorial"
description: "Saída de programa estatístico de um fatorial 3 × 5 (aplicação: Solo, Fertilizante e Foliar; produto 1 a 5; 4 blocos; 60 observações) para as variáveis…"
---

# Fatorial

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** cana-de-açúcar
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–943 de 3255)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico de um fatorial 3 × 5 (aplicação: Solo, Fertilizante e Foliar; produto 1 a 5; 4 blocos; 60 observações) para as variáveis TCH, ATR, TAH e PERFILHOS_. Nenhum efeito de aplicação, produto ou da interação é significativo para TCH, ATR e PERFILHOS_; o bloco é significativo para TCH, TAH e PERFILHOS_. Para TAH, o único efeito de aplicação significativo aparece no produto 5 (Solo maior que Fertilizante e Foliar). A leitura cobre TCH, ATR, TAH e o início de PERFILHOS_; o restante (cerca de 2300 linhas) não foi lido.

## Números, tabelas e recomendações
- TCH: aplicação p 0,2163; produto p 0,6081; interação p 0,5327; bloco p 0,0005. CV 9,67 %; média geral 49,3513333. Médias de aplicação (DMS 3,18539801652821): Foliar 48,3885; Fertilizante 48,7775; Solo 50,888 (todas a1). Produto 5 com maior média, 51,203333.
- ATR: aplicação p 0,6224; produto p 0,1596; interação p 0,7802. CV 5,37 %; média geral 147,4938333. Aplicação: Fertilizante 146,2245; Solo 147,585; Foliar 148,672 (sem diferença).
- TAH: aplicação p 0,1752; produto p 0,0569; interação p 0,1680; bloco p 0,0001. CV 9,48 %; média geral 7276,0526667. Aplicação: Fertilizante 7125,794; Foliar 7189,083; Solo 7513,281 (DMS 460,425963206169, sem diferença). Desdobramento no produto 5: Solo 8579,985 (a2) × Fertilizante 7373,885 e Foliar 7498,735 (a1), p 0,0322.
- PERFILHOS_: aplicação p 0,6178; produto p 0,1393; bloco p 0,0009. CV 13,28 %; média geral 56541,05. Aplicação: Foliar 55520,375; Solo 56281,675; Fertilizante 57821,1.

## Métodos e fórmulas
- ANOVA fatorial com bloco, Tukey (NMS 0,1) e desdobramento da interação (aplicação dentro de produto e produto dentro de aplicação), no programa SISVAR.
- Arquivo de origem "[empresa] dados brutos" (caminho local omitido). Unidades das variáveis não constam no arquivo.

## Aplicação prática
Com este conjunto, a forma de aplicação e o produto não mudam TCH nem ATR de forma comprovada. O achado de TAH no produto 5 é isolado (p 0,0322, sem efeito geral significativo), por isso precisa de confirmação antes de uso comercial.

## Termos de busca
fatorial aplicação produto cana [empresa]; TCH ATR TAH estatística; perfilhos ANOVA bloco; solo fertilizante foliar Tukey; desdobramento interação aplicação; CV 9,67 TCH; produto 5 TAH solo; resultados [empresa] cana-de-açúcar

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
