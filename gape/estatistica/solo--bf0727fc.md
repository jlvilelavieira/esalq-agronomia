---
layout: default
title: "solo"
description: "Saída de programa estatístico para atributos químicos do solo em um experimento com doses de 0, 10, 15 e 20 e três coletas (COLETA 1, 2 e 3), com 60…"
---

# solo

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** —
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–866 de 6114)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para atributos químicos do solo em um experimento com doses de 0, 10, 15 e 20 e três coletas (COLETA 1, 2 e 3), com 60 observações (5 repetições x 4 doses x 3 coletas). A parte lida traz análise de variância, regressão e teste de Tukey para pH e fósforo (P). Leitura parcial: o texto vai só até a análise de P por dose dentro de coleta (parte do bloco de desdobramentos), e os demais atributos de solo não foram lidos.

## Números, tabelas e recomendações
**pH (variável PH__)**
- Efeitos (valor p): DOSE 0,0012; COLETA < 0,0001; DOSE x COLETA 0,1088 (não significativo). CV 2,15%; média geral 5,48.
- Médias de pH por dose: 5,38 (dose 0), 5,52 (dose 10), 5,553 (dose 15), 5,467 (dose 20).
- Regressão sobre dose: linear R² 40,53%; quadrático R² 95,65%, com b2 = −0,001097 (p = 0,0025).
- Médias por coleta (Tukey, DMS 0,0903): coleta 1 = 4,20; coleta 3 = 5,93; coleta 2 = 6,31; todas diferentes entre si.

**Fósforo (variável P__)**
- Efeitos (valor p): DOSE 0,2805 (não significativo); COLETA < 0,0001; DOSE x COLETA 0,2859. CV 29,26%; média geral 60,23.
- Médias por coleta (Tukey, DMS 13,49): coleta 1 = 3,0; coleta 3 = 71,9; coleta 2 = 105,8. Unidade não consta no trecho lido.
- Médias de P por dose: 58,67 (dose 0), 67,87 (dose 10), 56,07 (dose 15), 58,33 (dose 20). Regressão linear com R² 3,27% e p = 0,7212.

Nota: nas análises de desdobramento de COLETA dentro de cada dose, a coleta 1 tem valores fixos (pH 4,20; P 3,0) para todas as doses, o que indica que o solo da primeira coleta é igual nos tratamentos.

## Métodos e fórmulas
Análise de variância fatorial dose x coleta, desdobramento de dose dentro de coleta, regressão sequencial linear e quadrática (decomposição Tipo I) e teste de Tukey (NMS 0,05). Erro padrão de média = √(QM erro / r), com r = 15 para doses (3 coletas x 5 repetições) e r = 20 para coletas.

## Aplicação prática
O pH sobe de forma significativa nas coletas 2 e 3 em relação à coleta 1, e a dose tem efeito pequeno (efeito quadrático). O P sobe com a coleta, sem efeito claro da dose. Para uso agronômico, confirmar a unidade de dose e as demais variáveis no restante do documento.

## Termos de busca
análise de solo pH P dose coleta; pH CaCl2 4,20 5,93 6,31; fósforo coleta 105,8; Tukey coleta; desdobramento dose dentro de coleta; interação dose x coleta; regressão quadrática pH; CV 2,15% pH; [empresa] solo; atributos químicos do solo ao longo do tempo.

{% endraw %}

[← Estatistica](./) · [GAPE](../) · [painel](../../)
