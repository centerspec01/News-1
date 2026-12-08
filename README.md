# News-1

Site de notícias de mercado — Brasil, Mundo e Catering Aéreo (Nacional /
Internacional). Código-fonte em [`news-site/`](./news-site).

Veja [`news-site/README.md`](./news-site/README.md) para instruções de
desenvolvimento, build e geração do artifact de arquivo único
(`news-site/bundle.html`).

## Oráculo de Ações

Site de previsão de ações baseado nos padrões dos últimos 5 anos de cotações,
em [`previsao-acoes/index.html`](./previsao-acoes/index.html) (arquivo único,
sem build). Publicado no GitHub Pages em `docs/acoes/`.

- Busca 5 anos de cotações diárias ajustadas no Yahoo Finance, direto do
  navegador (com proxies CORS de reserva), ou lê um CSV enviado pelo usuário.
- Projeta curto (1 mês), médio (6 meses) e longo prazo (1 ano) combinando:
  busca de padrões análogos no histórico, Monte Carlo por blocos de retornos
  reais, tendência de 5 anos e sazonalidade mensal.
- Mostra teste retroativo (taxa de acerto do método nessa ação), padrões
  encontrados, sazonalidade e indicadores (RSI, médias 50/200, drawdown).

Para atualizar o Pages depois de editar: `cp previsao-acoes/index.html docs/acoes/index.html`.

## Globo ao Vivo (`docs/globo/`)

Globo 3D com 40 das principais cidades do mundo: horário local (ao vivo),
temperatura e clima (Open-Meteo, atualizado a cada 10 min no navegador) e
notícias locais (Google News, coletadas a cada 30 min pelo workflow
`.github/workflows/globo-news.yml`, que grava `docs/globo/news.json`).

- Cidades: edite `docs/globo/cities.json`.
- Coleta manual: `node scripts/fetch-globo-news.mjs`.
- Publicado via GitHub Pages em `/globo/`.

## Previsa — mercado de previsões (`mercado-previsoes/`)

Mercado de previsões simulado (dinheiro fictício), arquivo único sem build em
[`mercado-previsoes/index.html`](./mercado-previsoes/index.html), publicado no
GitHub Pages em `docs/mercado/`.

- Cada resposta tem uma cotação de R$ 0,01 a R$ 0,99, que é a probabilidade
  dada pelo mercado; a resposta vencedora paga R$ 1,00 por cota.
- Compra e venda a mercado ou com ordem limitada (executa sozinha quando o
  preço chega ao alvo). Os preços vêm de um formador de mercado automático
  (LMSR), então sempre há contraparte e cada ordem move a cotação.
- Traders simulados negociam o tempo todo, o que faz o preço flutuar.
- Carteira com lucro/prejuízo, criação de mercados e resolução.
- Estado salvo no `localStorage` do navegador.

Para atualizar o Pages depois de editar: `cp mercado-previsoes/index.html docs/mercado/index.html`.
