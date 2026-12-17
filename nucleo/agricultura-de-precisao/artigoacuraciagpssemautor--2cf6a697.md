---
layout: default
title: "GPS Horizontal Position Accuracy (artigo sem autor identificado; título do arquivo ArtigoAcuraciaGPSsemAutor)"
description: "Artigo técnico em inglês, sem autor identificado, sobre a acurácia de posicionamento GPS de receptores de consumo, com SPS não diferencial e SA desligado.…"
---

# GPS Horizontal Position Accuracy (artigo sem autor identificado; título do arquivo ArtigoAcuraciaGPSsemAutor)

- **Disciplina:** Agricultura de precisão (precisão de posicionamento GPS)
- **Tipo:** artigo
- **Culturas:** —
- **Ano:** não consta
- **Arquivo de origem:** ArtigoAcuraciaGPSsemAutor.pdf
- **Leitura:** parcial (linhas 1–1102 de 2411)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Artigo técnico em inglês, sem autor identificado, sobre a acurácia de posicionamento GPS de receptores de consumo, com SPS não diferencial e SA desligado. Modela o erro horizontal pela distribuição de Rayleigh, a partir do RMS medido, e compara receptores Garmin (12XL, eMap, III+), Eagle Explorer e Lowrance GlobalNav 2. Trata também do erro de retorno a um ponto, do erro vertical (altitude) e do ganho ao fazer média das posições. Conclui que a precisão depende do receptor, da antena, da geometria dos satélites e do local, e que o RMS medido não deve ser tomado como conhecido com precisão melhor que alguns metros. A leitura cobre até a p. 25 de 68 (o restante, com tabelas de médias, não foi lido).

## Conceitos e definições
- **RMS horizontal**: raiz da média dos quadrados dos erros de cada fix.
- **CEP (Circular Error Probable)**: no texto, a distância do erro de 50% (mediana). Algumas especificações militares usam CEP para o erro de 95%.
- **2dRMS**: duas vezes o RMS da distância; é uma estimativa pessimista do erro de 95%.
- **Erro de 95%**: distância abaixo da qual cai 95% dos fixes.
- **SA (Selective Availability)**: degradação intencional do GPS civil; no texto, desligada.
- **HDOP / VDOP**: diluição de precisão horizontal e vertical, que o autor manda registrar junto com o RMS.
- **Altura elipsoidal (h) e ortométrica (H)**: h é acima do elipsoide WGS-84; H é acima do geoide (aproximado pelo nível médio do mar); a diferença é a altura do geoide (N).

## Números, tabelas e recomendações
Erro horizontal, sessão de 20 dias, Garmin 12XL com antena Micropulse, fix a cada 2 s (p. 5):
- RMS: 5,0 m (medido).
- Média: 4,1 m (medida) e 4,4 m (prevista).
- CEP (50%): 3,6 m (medido) e 4,2 m (previsto).
- 95%: 9,0 m (medido) e 8,6 m (previsto).

Erro horizontal, sessão de 30 dias, Garmin eMap com antena GA-27C, fix a cada 2 s (p. 6):
- RMS: 4,0 m; média 3,3 m; CEP 2,9 m; 95% 6,9 m; 99% 10,1 m (medidos).

Comparação em sessões simultâneas de 48 h (p. 8–9):
- Garmin 12XL: RMS 5,1 m; média 4,4 m; CEP 4,0 m; 95% 9,0 m.
- Garmin eMap (GA-27C): RMS 3,9 m; média 3,4 m; CEP 3,1 m; 95% 7,0 m.
- Lowrance GlobalNav 2: RMS 7,1 m; 95% 14,2 m (sessão de 48 h, único dia de comparação).
- Garmin eTrex e eMap (mesma sessão, 96 h): RMS 3,8 m e 3,9 m.
- Observação do autor: Garmin e Eagle/Lowrance calculam HDOP com algoritmos diferentes.

Relações de Rayleigh (tabela p. 3), para estimar uma estatística a partir do RMS horizontal, multiplicando o RMS pelo fator:
- CEP (50%): 0,83 × RMS.
- Média: 0,89 × RMS.
- 95%: 1,73 × RMS.

Especificação citada (p. 10): alguns receptores anunciam CEP de 8 m e 95% em 15 m (RMS de cerca de 9 m) com HDOP perto de 1,5. Receptores de consumo com RMS perto de 4 m e 95% entre 7 e 8 m também aparecem.

Retorno a um ponto (p. 10–12):
- RMS de retorno = raiz de (RMS1² + RMS2²). Com a mesma precisão nos dois levantamentos, RMS de retorno = 1,41 × RMS.
- Garmin 12XL, dois dias contra dois dias, 84168 medições: RMS medido 7,7 m (previsto 7,8 m); CEP 5,7 m (6,4 m); 95% 13,7 m (13,4 m).
- Média de 15 min na posição inicial: RMS 6,5 m; CEP 4,9 m; 95% 11,3 m. Média de 1 h: RMS 6,0 m; CEP 4,5 m; 95% 10,3 m. Ganho pequeno; o autor recomenda avaliar com cuidado as medidas únicas.

Erro vertical (p. 13–20):
- Geoide: o Garmin deu altura do geoide de −34,0 m; a topografia local dá −32,4 m.
- Garmin 12XL e III+: viés de cerca de +10 m na altura; foram descartados da análise.
- RMS vertical (histograma de 48 h): 12XL 14,6 m; III+ 11,5 m; Eagle Explorer 6,1 m; eMap 6,0 m.
- eMap, 30 dias, sem média: RMS 7,3 m; 95% 13,7 m; 99% 19,6 m.
- Especificação vertical sugerida: 95% dentro de 20 m com VDOP cerca de 2,0 (p. 20).
- O erro vertical cresce rapidamente acima de 65° de latitude (p. 20).

Média de posições (p. 21–28):
- Garmin 12XL, 20 médias de 24 h: RMS 0,78 m (previsto pelo modelo: 0,87 m); 16 de 20 dentro de 1 m; todas dentro de 2 m.
- Garmin eMap, média de 30 dias: deslocada cerca de 1,5 m do ponto verdadeiro (WGS-84), o que indica limite de precisão por média.
- Constantes do modelo de dois componentes para o 12XL (tabela p. 23; E1 e E2 em m, L1 e L2 em min): 6 dias de maio: E1 4,33, L1 1,54, E2 3,38, L2 69,13. 6 dias de junho: 3,27; 0,48; 3,50; 32,82. 12 dias: 3,85; 1,06; 3,43; 48,85. A fórmula do modelo está ilegível no texto extraído.
- Ganhos de média para o eMap e o Eagle Explorer no vertical (p. 29): constantes na tabela da p. 29.

## Métodos e fórmulas
- RMS = √(média dos erros²) (fórmula no texto; a versão alternativa usa a média das posições como referência, o que subestima o erro).
- Distribuição do erro: bivariada normal sem correlação, aproximada por Rayleigh (Weibull com β = 2): P(erro < d) = 1 − exp(−(d/RMS)²). Pelo autor, a aproximação é só aproximada: as direções não têm a mesma variância.
- Erro de retorno: Rayleigh com RMS_retorno = √(RMS1² + RMS2²).
- Erro vertical: distribuição normal com média 0 e desvio padrão igual ao RMS; relações na tabela da p. 18 (mediana 0,67 RMS; média 0,80 RMS; 95% 1,96 RMS).
- Modelo de média (Model 2): dois componentes de erro somados em quadratura, cada um com seu tempo de correlação (E1, L1, E2, L2). O autor não associa os componentes a fontes físicas.
- Recomendação de método: medir o RMS do receptor/antena/constelação por pelo menos alguns dias, registrando o HDOP.

## Aplicação prática
- O autor afirma que a precisão varia com o receptor, a antena, a geometria dos satélites, o entorno e a ionosfera; o RMS diário, no mesmo local, varia um metro ou mais. Não confie no RMS com precisão melhor que uns dois metros.
- O erro máximo não é modelável (eventos raros, como multipath); não tem valor prático.
- Em coleta curta, espalhe as sessões no tempo (horas diferentes em dias diferentes), porque os erros de pico se repetem nos mesmos horários.
- O ganho de média é limitado pela correlação dos erros; o erro cai mais devagar que 1/√n.
- Segundo o autor, o RMS de médias de 1 a 2 dias pode chegar ao nível de 1 m, mas isso é erro RMS, não o erro de cada medição.
- A resolução do NMEA (0,001 min no Garmin 12XL, 0,0001 min no eMap) cria uma malha de posições possíveis visível nos gráficos.

## Termos de busca
precisão GPS horizontal; erro RMS GPS; CEP circular error probable; erro 95% GPS; distribuição de Rayleigh posicionamento; receptor GPS de consumo Garmin 12XL eMap; SA selective availability desligada; HDOP; erro vertical GPS geoide; altura elipsoidal e ortométrica; média de posições GPS; erro ao retornar a um ponto; sqrt 2 erro GPS; acurácia de receptor GPS agricultura de precisão; Eagle Explorer Lowrance GlobalNav

{% endraw %}

[← agricultura-de-precisao](./) · [painel](../../)
