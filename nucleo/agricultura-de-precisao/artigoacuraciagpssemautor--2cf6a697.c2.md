---
layout: default
title: "GPS Horizontal Position Accuracy (artigo sem autor identificado; título do arquivo ArtigoAcuraciaGPSsemAutor) (continuação 2)"
description: "Restante do artigo (p. 29 a 68 de 68). Trata de três temas: a ponderação das médias de posição pelo HDOP, que o autor considera de valor mínimo; a…"
---

# GPS Horizontal Position Accuracy (artigo sem autor identificado; título do arquivo ArtigoAcuraciaGPSsemAutor) (continuação 2)

- **Disciplina:** Agricultura de precisão (precisão de posicionamento GPS)
- **Tipo:** artigo
- **Culturas:** —
- **Ano:** não consta
- **Arquivo de origem:** ArtigoAcuraciaGPSsemAutor.pdf
- **Leitura:** parcial (linhas 1103–2411 de 2411)
- **Confiança da ficha:** média

{% raw %}

## Resumo
Restante do artigo (p. 29 a 68 de 68). Trata de três temas: a ponderação das médias de posição pelo HDOP, que o autor considera de valor mínimo; a comparação com DGPS (estação de farol da USCG, Omnistar e Starlink Invicta) e com WAAS; e o efeito da Selective Availability. Também traz a autocorrelação dos erros, que confirma as constantes do modelo de médias. Cerca de metade das páginas 47 a 59 repete textos das páginas 30 a 33 e 54 a 57 (a extração duplicou os blocos sobre HDOP e média ponderada); esse conteúdo não é repetido aqui. A conclusão do autor é que não se deve confiar no RMS com precisão melhor que uns dois metros.

## Números, tabelas e recomendações
**HDOP (p. 30–33; em parte repetido na p. 48–50)**
- Garmin 12XL (antena Micropulse), sessão de 20 dias: RMS(HDOP = 1) de 4,0 m, citado na literatura; a regressão linear dá 3,71 m (3,98 m sem HDOP > 2).
- Ajuste não linear, RMS(HDOP) = componente proporcional ao HDOP (A·HDOP) somado em quadratura com componente fixo B: 12XL, A = 3,04 m e B = 3,57 m; eMap com antena GA-27C, 31 dias, A = 2,77 m e B = 3,70 m.
- Satélites em vista (Garmin 12XL, 6 dias): C = 30,0 e D = 0,66; eMap, 31 dias: C = 32,38 e D = 0,71. Com isso, os autores concluem que a constelação e o cálculo de HDOP são semelhantes nos dois receptores.
- eMap, 31 dias, 1 338 681 fixes: HDOP médio 1,50, RMS HDOP 1,65; 1,1% com HDOP > 2,9. Média de 6,46 satélites em vista.
- Eagle e Lowrance calculam HDOP com algoritmo diferente do Garmin.

**WAAS (p. 37–42; Garmin GPSMAP 76 com antena GA 29; 4 dias, 172 815 observações, uma a cada 2 s)**
- Com WAAS: 50% horizontal 1,4 m; média 1,5 m; RMS 1,8 m; 95% 3,2 m; máximo 8,0 m. Vertical: 50% 2,2 m; 95% 6,0 m; máximo 15,7 m.
- Sem WAAS (sessões não simultâneas, mesmo receptor): horizontal 50% 2,4 m, 95% 5,3 m; vertical 95% 8,9 m; máximo horizontal 15,5 m. Número médio de satélites: 8,43 com WAAS e 7,44 sem; HDOP médio 1,09 e 1,27.
- Média de 2 a 3 horas com WAAS: 95% horizontal de 2 m e vertical de 4 m (p. 42).
- Constantes do ajuste de médias com WAAS (E1, L1, E2, L2; horizontal: 1,43; 3,77; 1,09; 251,07. Vertical: 2,37; 5,24; 2,11; 210,07). O autor avisa que os valores só são representativos e que o ajuste é só até 3 horas; a unidade de L não é impressa no trecho.

**DGPS (p. 59–62; Garmin 12XL, Oncore VP, Omnistar e Starlink Invicta; farol da USCG a 169 km, 105 mi)**
- Erro horizontal, em m (RMS / média / CEP 50% / 95%): Garmin 12XL sem correção 5,49 / 4,45 / 3,96 / 9,62; com DGPS 4,48 / 3,44 / 2,60 / 8,65. Oncore VP sem correção 4,87 / 4,11 / 3,57 / 9,02; com DGPS 5,01 / 3,40 / 2,40 / 9,30. Omnistar com DGPS 3,56 / 2,51 / 1,91 / 5,91. Starlink Invicta com DGPS 1,51 / 1,05 / 0,81 / 2,62.
- Eagle Explorer (addendum), sem correção / com DGPS: RMS 4,78 / 4,49; média 4,04 / 3,68; CEP 3,49 / 3,19; 95% 8,94 / 8,27.

**Selective Availability (p. 62–64; Garmin 12XL, um dia)**
- Com SA: RMS 29,4 m; média 25,1 m; CEP 22,2 m; 95% 54,9 m. Sem SA: RMS 5,5 m; média 4,5 m; CEP 4,0 m; 95% 10,1 m. O texto diz que a SA foi desligada em maio de 2000.

**Outros (p. 42–46)**
- Autocorrelação dos erros, 12XL: queda acentuada em torno de 1 minuto (L1 do modelo) e componente de longo prazo de 1 a 2 horas. Eagle Explorer: sem essa curva; o componente longo domina.
- Vertical (eMap, 48 h): dobra em torno de 5 minutos (L1 de 6,6 min no modelo); Eagle Explorer, L1 de 11,1 min.
- Não há padrão dia-noite; há tendência de erros maiores em certas horas do dia.

**Ponderação por HDOP (p. 54–59; fim repetido)**
- Com a distribuição de HDOP do 12XL (6 dias), a razão prevista de RMS é 0,89 (redução de 11%). Com o modelo empírico de HDOP, 0,96 (redução de 4%). O autor não observou a melhora na prática e conclui que o efeito é mínimo; prefere eliminar fixes com alguma coordenada discrepante (mais de 3 desvios-padrão).

## Métodos e fórmulas
- Média de máxima verossimilhança com pesos λi = (1/σi²)/Σ(1/σj²) e σi proporcional ao HDOP (λi ∝ 1/HDOP²). As fórmulas do texto estão parcialmente ilegíveis.
- Probabilidade de erro menor que D: Weibull com β = 2 (Rayleigh); no p. 66, a relação com o RMS aparece sem a fórmula legível.
- Erro de 95% na Rayleigh: 1,73 × RMS; erro vertical com a normal: 1,96 × RMS (p. 29).

## Aplicação prática
- O autor pede medir o RMS e o HDOP do receptor, da antena e da constelação, durante vários dias, antes de usar o RMS para decisão.
- Os fabricantes às vezes usam a probabilidade de 63% como se fosse o RMS; o autor adverte para essa diferença ao comparar especificações.
- DGPS com farol a 100 milhas não melhora o erro de 95%; o ganho aparece em linhas de base mais curtas.
- Em coleta curta, espalhar as sessões em horas diferentes e em dias diferentes, porque os picos de erro se repetem no mesmo horário.
- Latitude: o erro cresce com a latitude por causa do HDOP; o local de teste é perto de 38° e o autor acredita que o erro máximo esteja acima de 40°.

## Termos de busca
WAAS precisão GPS horizontal 95%; DGPS farol USCG distância erro; Selective Availability desligada erro GPS; HDOP RMS erro conditional; ponderação HDOP média posição; autocorrelação erros GPS minutos; constantes modelo média posição GPS; Garmin 12XL eMap Eagle Explorer comparação; Starlink Invicta Omnistar DGPS; erro vertical GPS WAAS; média de 3 horas GPS 2 metros; probabilidade 63% especificação GPS

{% endraw %}

[← agricultura-de-precisao](./) · [painel](../../)
