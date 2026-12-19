# Goleiros: gols evitados

Gols evitados por cada goleiro da Série A (2022-2026) contra o que os chutes no alvo pediam (xGOT), e se isso se repete no ano seguinte.

Página: https://1921riuler.github.io/goleiros/

- **Método:** [base-futebol-br/analises/goleiros](https://github.com/1921riuler/base-futebol-br/tree/main/analises/goleiros).
- **Dados:** Sofascore (chutes e xGOT) e API-Football (escalações). Só agregados e medidas derivadas são publicados.

## Como atualizar

1. Colete os chutes com `fut_data/coleta/sofascore_shotmap.js` e as escalações da temporada nova.
2. Rode `python analises/goleiros/analise.py ../goleiros/dados.json` na base.
3. Faça o commit do `dados.json`.
