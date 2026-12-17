---
layout: default
title: "algodão acalanto"
description: "Saída de programa estatístico para o experimento de algodão 'acalanto', com fatores época (D10, D30, PP), dose (0, 50, 100, 150) e bloco (A, B, C, D; 48…"
---

# algodão acalanto

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–869 de 2746)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de programa estatístico para o experimento de algodão "acalanto", com fatores época (D10, D30, PP), dose (0, 50, 100, 150) e bloco (A, B, C, D; 48 observações). São analisadas as variáveis EXTRUTURAS e K_FOLHA (o texto não define as siglas). Na variável EXTRUTURAS, o efeito de época não é significativo a 5% (p = 0,0820) e o de bloco é (p = 0,0022); em K_FOLHA, dose (p = 0,0438), bloco (p = 0,0024) e a interação época × dose (p = 0,0250) são significativos. A leitura parou na linha 869 de 2746; o restante não foi lido.

## Estrutura dos dados e fatores
- Arquivo analisado de origem: `algodão acalanto.dbf` (indicado no texto).
- Codificação de dose no desdobramento: 1 = 0; 2 = 50; 3 = 100; 4 = 150 (unidade não consta).

## Números, tabelas e recomendações
Variável EXTRUTURAS (sem transformação):
- ANOVA: EPOCA F = 2,701 (p = 0,0820); DOSE F = 2,343 (p = 0,0910); BLOCO F = 6,003 (p = 0,0022); EPOCA×DOSE F = 1,026 (p = 0,4257). CV = 17,62%; média geral 17,8020833.
- Época (Tukey, DMS 2,35916791): D10 16,513750 (a1); D30 17,800625 (a1 a2); PP 19,091875 (a2).
- Regressão linear de DOSE: EXTRUTURAS = 17,570333 + 0,003090·X (R² = 2,07%, p = 0,7053).
- Bloco (Tukey, DMS 3,05422421): D 15,242500; A 16,660000; B 19,471667; C 19,834167.

Variável K_FOLHA (sem transformação):
- ANOVA: EPOCA F = 1,517 (p = 0,2343); DOSE F = 3,014 (p = 0,0438); BLOCO F = 5,914 (p = 0,0024); EPOCA×DOSE F = 2,820 (p = 0,0250). CV = 41,16%; média geral 34,9314583.
- Época (Tukey, DMS 10,8103951): D30 29,931250 (a1); PP 36,513750 (a1); D10 38,349375 (a1).
- Regressão linear de DOSE: K_FOLHA = 42,954583 − 0,106975·X (R² = 91,86%, p = 0,0069). Médias observadas em X = 0, 50, 100, 150: 44,470000; 36,500000; 29,922500; 28,833333.
- Regressão quadrática de DOSE: R² = 99,46%; b1 p = 0,1152; b2 p = 0,4131.
- Desdobramento de EPOCA dentro de DOSE: em dose 50, D10 = 57,717500 (a2) contra D30 = 28,220000 e PP = 23,562500 (a1), p = 0,0036. Nas demais doses, sem diferença significativa (dose 0: p = 1,0000; dose 100: p = 0,6450; dose 150: p = 0,0674).
- Desdobramento de DOSE dentro de EPOCA: D10 p = 0,0061 (regressão linear b1 = −0,191245, R² = 60,05%); D30 p = 0,1362; PP p = 0,1703.
- Bloco (Tukey, DMS 13,9953457): D 25,700833 (a1); C 27,329167 (a1 a2); A 40,112500 (a2 a3); B 46,583333 (a3).

## Métodos e fórmulas
Análise de variância com teste de Tukey para época e bloco, e regressão polinomial (linear e quadrática) para dose, com soma de quadrados tipo I. O desdobramento de interação segue a estrutura do programa.

## Aplicação prática
Saída para consulta dos resultados. O trecho lido não traz conclusão agronômica escrita.

## Termos de busca
algodão acalanto análise de variância; EXTRUTURAS K_FOLHA algodão; teste Tukey época algodão; interação época dose algodão; regressão linear dose algodão; desdobramento época dentro de dose; bloco Tukey algodão; CV algodão 41; estatística algodão [grupo agrícola]

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
