---
layout: default
title: "análise regreção"
description: "Saída de programa estatístico (texto de relatório) com a análise de variância e a regressão da variável PERDA_DE_N sobre a dose de NBPT (0, 530, 850, 1500…"
---

# análise regreção

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** não consta
- **Ano:** não consta
- **Leitura:** integral (linhas 1–97 de 97)
- **Confiança da ficha:** alta

{% raw %}

## Resumo
Saída de programa estatístico (texto de relatório) com a análise de variância e a regressão da variável PERDA_DE_N sobre a dose de NBPT (0, 530, 850, 1500 e 2000), sem transformação da variável, 20 observações (5 tratamentos × 4 blocos). O tratamento é significativo (p = 0,0128); o bloco não é (p = 0,2784). Um modelo linear explica 74,68 % da variação e um quadrático, 97,79 %, com o termo quadrático no limite de significância (p = 0,0518). O desvio da regressão não é significativo (p = 0,804), o que sugere que o quadrático descreve bem as médias.

## Números, tabelas e recomendações
- ANOVA: Tratamento GL 4, SQ 155,822470, QM 38,955618, Fc 5,040, p = 0,0128. Bloco GL 3, SQ 33,525215, Fc 1,446, p = 0,2784. Erro GL 12, SQ 92,753410, QM 7,729451. Total corrigido GL 19, SQ 282,101095.
- CV = 32,07 %; média geral = 8,6695; n = 20.
- Erro padrão de cada média de tratamento: 1,39009449618842 (r = 4).
- Médias observadas e estimadas pelo modelo linear (dose NBPT, PERDA_DE_N): 0 → 13,4475 / 12,005228; 530 → 10,06 / 10,193818; 850 → 7,3025 / 9,100137; 1500 → 5,6375 / 6,878597; 2000 → 6,90 / 5,169720.
- Modelo linear: b0 = 12,005228 (EP 1,06092606; p < 0,0001); b1 = −0,003418 (EP 0,00088084; p = 0,0022); R² = 74,68 %.
- Modelo quadrático: b0 = 13,719810 (EP 1,32533536; p < 0,0001); b1 = −0,009967 (EP 0,00315944; p = 0,0083); b2 = 0,000003 (EP 0,00000149; p = 0,0518); R² = 97,79 %.
- Médias estimadas pelo quadrático: 0 → 13,719810; 530 → 9,342970; 850 → 7,577395; 1500 → 6,024071; 2000 → 6,683254.
- Somas sequenciais (Tipo I): b1 GL 1, SQ 116,367487, Fc 15,055, p = 0,002; b2 GL 1, SQ 36,013912, Fc 4,659, p = 0,052; desvio GL 2, SQ 3,441071, Fc 0,223, p = 0,804.
- Unidade da variável PERDA_DE_N não consta no arquivo. O caminho do arquivo .dbf de origem está num computador local e foi omitido.

## Métodos e fórmulas
- Modelo polinomial da dose: Y = b0 + b1·X + b2·X² (b1 associado a X, b2 a X²), com X sendo a dose de NBPT (valores 0, 530, 850, 1500 e 2000, sem unidade no arquivo).
- Testes t para H0: parâmetro = 0; soma de quadrados sequencial Tipo I, com o desvio tratado como falta de ajuste.

## Aplicação prática
Mostra que a perda de N diminui com a dose de NBPT, de forma não linear. A média estimada cai até a dose 1500 e sobe na 2000, o que está de acordo com a planilha de perda acumulada do mesmo experimento. O termo quadrático é marginal (p = 0,0518) com 20 observações; use a regressão com cautela e confirme a unidade da variável antes de citar os coeficientes.

## Termos de busca
análise de regressão NBPT; perda de N regressão; dose NBPT polinomial; modelo quadrático perda de nitrogênio; ANOVA tratamento bloco perda N; coeficiente de variação 32,07; R² 97,79; falta de ajuste desvio; Tukey regressão [empresa]; saída estatística volatilização

{% endraw %}

[← Estatística](./) · [GAPE](../) · [painel](../../)
