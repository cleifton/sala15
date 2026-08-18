# Indicadores de Mercado

Painel web de indicadores financeiros em tempo real usando a API do **Financial Modeling Prep (FMP)**.

## Estrutura

```
indicadores/
├── index.html              ← página principal (tudo em um arquivo)
├── assets/
│   ├── css/style.css       ← estilos (light + dark mode)
│   └── js/app.js           ← lógica de fetch e renderização
└── README.md
```

## Requisitos

- Navegador moderno (Chrome, Firefox, Edge, Safari)
- Acesso à internet para consumir a FMP API
- Chave válida da [Financial Modeling Prep](https://financialmodelingprep.com)

## Configuração

Edite o bloco de configuração no início do `assets/js/app.js`:

```js
const FMP_KEY  = 'sua_chave_aqui';
const FMP      = 'https://financialmodelingprep.com/stable';
```

## Dados exibidos

| Seção | Endpoint FMP |
|---|---|
| Índices (DJI, SPX, NDX, VIX, EWZ) | `/stable/batch-quote` |
| Câmbio (BRL, EUR, GBP, JPY) | `/stable/batch-forex-quotes` |
| Commodities (Ouro, WTI, Prata) | `/stable/batch-commodity-quotes` |
| Cripto (BTC, ETH) | `/stable/batch-crypto-quotes` |
| Curva de Juros Treasury (1M→30A) | `/stable/treasury-rates` |
| Indicadores Econômicos (PIB, CPI, Desemprego, Fed Funds) | `/stable/economic-indicators` |
| Maiores Altas/Baixas | `/stable/biggest-gainers` + `/stable/biggest-losers` |
| Status do Mercado NYSE | `/stable/exchange-market-hours` |

## Uso

Abra o `index.html` diretamente no navegador ou hospede em qualquer servidor web estático (GitHub Pages, Netlify, Vercel, etc.).

## Notas

- Dados NASDAQ com delay de ~15 minutos (plano gratuito FMP)
- Auto-refresh automático a cada 60 segundos
- Suporte a dark mode via `prefers-color-scheme`
