---
layout: default
title: "Tukey"
description: "Saída de programa estatístico com ANOVA e Tukey para 13 tratamentos (fator TRATAMENTO), 4 blocos, 60 observações, em 12 variáveis de cana-de-açúcar e de…"
---

# Tukey

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** cana-de-açúcar
- **Ano:** não consta
- **Leitura:** integral (linhas 1–571 de 571)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico com ANOVA e Tukey para 13 tratamentos (fator TRATAMENTO), 4 blocos, 60 observações, em 12 variáveis de cana-de-açúcar e de folha. Há efeito de tratamento significativo para TAH (p 0,0238) e Zn foliar (p 0,0252); para as demais variáveis, a ANOVA não detecta diferença entre tratamentos. O bloco é significativo para TCH, TAH, B foliar, perfilhos, P foliar e S foliar.

## Números, tabelas e recomendações
- TAH (CV 9,26 %; média 7276,05; DMS 1491,35): tratamento 5 com 8579,985 (a2), maior que o tratamento 12 com 6510,457 (a1); os demais ficam em a1 a2.
- Zn foliar (CV 16,91 %; média 13,988; DMS 5,2346): tratamento 4 com 8,7925 (a1), abaixo dos demais (a2 ou a1 a2), que vão de 13,62 a 16,38.
- TCH (p 0,3562; CV 9,45 %; média 49,3513; DMS 10,3177): tratamento 12 com 44,4425 (a1); tratamento 5 com 55,0 (a2).
- P foliar (p 0,1083, CV 12,77 %): tratamento 4 com 1,195 (a1), diferente dos tratamentos a2.
- K foliar (p 0,0771): tratamento 4 com 7,025 (a1).
- ATR, N foliar, S foliar, B foliar, perfilhos e perfilhos transformados (raiz quadrada): efeito de tratamento não significativo (p 0,38 a 0,72).
- Bloco significativo: TCH p 0,0004; TAH p 0,0001; B foliar p 0,0002; perfilhos p 0,0006; P foliar p 0,0047; S foliar p 0,0000.

## Métodos e fórmulas
- ANOVA de um fator com bloco, teste de Tukey (NMS 0,1) e transformação por raiz quadrada para perfilhos.
- O arquivo traz 13 níveis de tratamento (GL 12); o tratamento 1 aparece em três aplicações da planilha de origem, e o tratamento 4 tem uma linha vazia.

## Aplicação prática
Os resultados de TAH e Zn foliar são os únicos com efeito de tratamento no nível de 5 %. O tratamento 4 aparece com as menores médias de Zn, P, K e B, mas a maior parte dos efeitos não é significativa. Confirme antes de usar: a linha do tratamento 4 (solo, bloco C) é vazia na planilha de origem, embora a análise reporte 60 observações.

## Termos de busca
Tukey tratamentos cana-de-açúcar; TAH tratamento 5; Zn foliar tratamento 4; TCH Tukey [empresa]; ANOVA bloco cana; perfilhos raiz quadrada; B K P S foliar cana; 13 tratamentos; teste de Tukey NMS 0,1; saída estatística [empresa]

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
