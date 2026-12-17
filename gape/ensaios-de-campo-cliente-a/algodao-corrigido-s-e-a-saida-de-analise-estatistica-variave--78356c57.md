---
layout: default
title: "Algodão @ corrigido s e a (saída de análise estatística, variáveis ACALANTO e [fazenda])"
description: "Saída de análise de variância e regressão, em texto, de um arquivo de dados de algodão do [grupo agrícola], com duas variáveis: ACALANTO e [fazenda]. O…"
---

# Algodão @ corrigido s e a (saída de análise estatística, variáveis ACALANTO e [fazenda])

- **Tipo:** saída estatística
- **Área:** estatística e experimentação
- **Culturas:** algodão
- **Ano:** não consta
- **Leitura:** parcial (linhas 1–852 de 921)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Saída de análise de variância e regressão, em texto, de um arquivo de dados de algodão do [grupo agrícola], com duas variáveis: ACALANTO e [fazenda]. O delineamento tem três épocas (D10, D30 e PP), quatro doses (0, 50, 100 e 150) e quatro blocos, com 48 observações. Em nenhuma das duas variáveis a época teve efeito. A dose teve efeito linear em [fazenda] (p = 0,038) e efeito marginal em ACALANTO (p = 0,0504). O trecho lido termina no meio da análise de [fazenda].

## Resultados visíveis
ACALANTO (média geral 4.107,49; CV 4,90%):
- ANOVA: época p = 0,969; dose p = 0,0504; época x dose p = 0,254; bloco p = 0,0089.
- Tukey, época: D30 4.097,18; D10 4.112,32; PP 4.112,97 (todas iguais).
- Regressão linear em dose: R² = 2,36%, p = 0,654. Quadrática: R² = 43,18%, b1 p = 0,104 e b2 p = 0,069.
- Médias observadas por dose (0, 50, 100, 150): 4.099,32; 4.081,55; 4.242,60; 4.006,49.
- Bloco, Tukey: C 4.008,63; D 4.027,82; B 4.113,08; A 4.280,43.

[fazenda] (média geral 4.327,79; CV 4,14%):
- ANOVA: época p = 0,468; dose p = 0,132; época x dose p = 0,935; bloco p = 0,201.
- Tukey, época: D10 4.373,44; D30 4.305,49; PP 4.304,45 (todas iguais).
- Regressão linear em dose: b1 = 1,0009, p = 0,038, R² = 77,51%. Quadrática: R² = 81,64%, b1 p = 0,281 e b2 p = 0,621.
- Médias observadas por dose (0, 50, 100, 150): 4.251,97; 4.279,17; 4.402,28; 4.377,75.

Dose dentro de época (p): ACALANTO: D10 0,0611; D30 0,328; PP 0,175. [fazenda]: D10 0,301; D30 0,458; PP 0,717.

Unidades não constam no arquivo (a magnitude de cerca de 4.000 sugere kg/ha, mas o texto não diz).

## Aplicação prática
Os números indicam que o momento de aplicação (D10, D30 ou PP) não mudou a produção nessas variáveis. A dose tem tendência de aumento em [fazenda], com ajuste linear. Como os resultados são médias de 48 observações, a conclusão depende de conferir o modelo e a unidade com quem fez o ensaio.

## Termos de busca
análise de variância; ANOVA; regressão; teste de Tukey; época; dose; bloco; algodão; ACALANTO; [fazenda]; coeficiente de variação; CV; R²; interação época x dose; delineamento em blocos; [grupo agrícola]; D10; D30; PP

{% endraw %}

[← Ensaios de campo — cliente A](./) · [GAPE](../) · [painel](../../)
