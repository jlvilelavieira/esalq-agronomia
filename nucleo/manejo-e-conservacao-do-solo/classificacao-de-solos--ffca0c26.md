---
layout: default
title: "Classificação de solos"
description: "Capítulo de estudo de caso que aplica geoestatística no SPRING à variável teor de argila (horizonte Bw, cerca de 1 m) em 85 observações georreferenciadas…"
---

# Classificação de solos

- **Disciplina:** Manejo e conservação do solo (geoestatística aplicada a levantamento de solos)
- **Tipo:** livro ou capítulo
- **Culturas:** —
- **Ano:** não consta
- **Arquivo de origem:** Classificação de solos.pdf
- **Leitura:** parcial (linhas 1–880 de 965)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Capítulo de estudo de caso que aplica geoestatística no SPRING à variável teor de argila (horizonte Bw, cerca de 1 m) em 85 observações georreferenciadas da Fazenda Canchim, em São Carlos (SP), área do CPPSE/Embrapa. Percorre análise exploratória, semivariogramas direcionais, modelagem anisotrópica, validação cruzada e krigeagem, e compara a krigeagem com IDQ, média simples e vizinho mais próximo. Conclui que a anisotropia zonal combinada precisa ser modelada para retratar a continuidade espacial, e que a amostragem convencional de levantamento semidetalhado limita a análise. A leitura é parcial: o texto termina antes da conclusão do capítulo (linha 880 de 965).

## Conceitos e definições
- Classes texturais do teor de argila (Calderano Filho et al., 1996): muito argiloso ≥ 59%; argiloso 35% a 59%; médio 15% a 35%; arenoso < 15% (p. 1).
- Semivariograma omnidirecional: independe da direção do vetor h; todos os pares são considerados (p. 11, nota 4).
- Anisotropia zonal combinada: a continuidade espacial varia com a direção e o modelo precisa ser construído com estruturas direcionais (p. 15).
- Modelo normalizado de Isaaks e Srivastava (1989): redução do modelo direcional a alcance igual a 1 (h/a) para combinar direções num modelo único (p. 18).
- Efeito pepita: valor de γ(h) quando |h| → 0 (p. 19).

## Números, tabelas e recomendações
- Amostra: 85 observações; média 33,035 %; variância 288,034; desvio padrão 16,972; CV 0,514; assimetria 0,214; curtose 2,344; mínimo 4 %; quartil inferior 10 %; mediana 33 %; quartil superior 43 %; máximo 73 % (Tabela 4.1, p. 8).
- Semivariograma omnidirecional (Tabela 4.2): 5 lags; incremento 968 m; tolerância 484 m; tolerância angular 90° (p. 11).
- Direções de máxima continuidade 0° (alcance ≈ 4000 m) e mínima 90° (alcance ≈ 2000 m); tolerância angular 25° (Tabela 4.3, p. 12–13).
- Modelo completo (Equação 4.3, p. 18), parâmetros da Tabela 4.6 (p. 19):
  - Efeito pepita 45,5.
  - 1ª estrutura esférica: contribuição 37,5; alcance ε (0,0001); fator de anisotropia 50 (artifício para representar o segundo efeito pepita).
  - 2ª estrutura esférica: contribuição 210,0; alcance 4031,0; fator de anisotropia 0,467.
  - 3ª estrutura esférica: contribuição 142,0; alcance 4031,0; fator de anisotropia 50.
- Ajuste direcional: direção 0°, pepita 83,0, esférica contribuição 352,0, alcance 4031,0; direção 90°, pepita 45,5, esférica contribuição 210,0, alcance 1883,0 (p. 16–17).
- Verificação do modelo: γ(h) = 435,0 na direção 0° para |h| = 4031; γ(h) = 255,5 na direção 90° para |h| = 1883 (p. 19).
- Krigeagem (Tabela 4.7, p. 22): grade inicial X 210.000,00 m e Y 7.565.000,00 m; até 50 colunas e 50 linhas; resolução 140 m (X) e 200 m (Y); vizinhos mín. 4 e máx. 16; raio de busca 1.550 m.
- Área da Fazenda Canchim: 2.660 ha, 21°55'00"–21°59'00" S e "47°48'00" e 41°52'00" W" (grafia do original, com "41°52'" possivelmente trocado por "47°52'"; conferir) (p. 2).
- Mapa de solos: 29 unidades de mapeamento, 9 grupos (p. 4).
- Geologia: aluviões, arenito superficial, diabásio (Formação Serra Geral), arenito Botucatu (p. 2–3).
- Validação: o erro é tratado como componente aleatória, normal, de média zero (p. 20). O texto não apresenta valores numéricos das estatísticas do erro; estão só nas figuras 4.13 e 4.15.
- Comparação entre métodos (seção 4.3.2): krigeagem, inverso do quadrado da distância, média simples e vizinho mais próximo, com grades GKrV, GKrI, GID, GMS e GVP. Os resultados numéricos estão nas figuras, que o texto extraído não traz.

## Métodos e fórmulas
- Modelo esférico normalizado: γ(h) = C0 + C·Sph(|h|/a) (Equações 4.1–4.3, com decomposição de h em h0° e h90° e fator de anisotropia). As fórmulas estão em grande parte corrompidas no texto extraído; os valores acima foram tomados dos parâmetros em prosa e da Tabela 4.6. Para as fórmulas exatas, consultar o original.
- Procedimento: (1) análise exploratória (histograma, probabilidade normal); (2) semivariogramas omnidirecional e direcionais; (3) ajuste direcional e combinação num modelo único; (4) validação por re-estimação dos valores amostrais; (5) krigeagem em grade; (6) comparação com outros interpoladores.

## Aplicação prática
- O autor ressalta que o modelo de semivariograma define a estrutura de correlação usada na krigeagem, e que a escolha deve ser a melhor possível.
- Direções próximas de 135° mostraram comportamento distinto, provavelmente por falta de amostras nessa direção (p. 14–15). O autor diz que seria preciso melhorar a amostragem para confirmar.
- A amostragem convencional de levantamento semidetalhado não foi feita para geoestatística. Mesmo assim, permitiu a análise, mas limita o resultado (p. 15, 26).
- Krigeagem com modelo isotrópico mascara a anisotropia; o modelo anisotrópico reproduz melhor a continuidade (p. 26).
- A hipótese de normalidade é tomada como aproximada e sem rigor formal (p. 10).

{% endraw %}

[← manejo-e-conservacao-do-solo](./) · [painel](../../)
