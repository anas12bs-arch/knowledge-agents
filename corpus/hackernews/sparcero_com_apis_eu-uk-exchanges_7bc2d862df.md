---
title: "Show HN: Free EU stock prices API thanks to EU reg. MiFID II"
url: "https://sparcero.com/apis/eu-uk-exchanges/"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-22T07:59:56Z"
metadata:
  score: "109"
---

# Show HN: Free EU stock prices API thanks to EU reg. MiFID II

> Source: hackernews | Category: news | 2026-12-22T07:59:56Z

Score: 109 | Comments: 14

This is a project I started building in mid 2025 and I believe could be of interest for people building stock related apps or do backtesting on EU and UK stock market data.
Under MiFIR and the older MiFID II rules stock exchanges in the EU and the UK are required to publish free of charge post-trade stock data. One example here: dmd.lseg.com&#x2F;dmd&#x2F;TurquoiseUKPost-TradeDocuments<p>The catch is that the data is typically available only for two business days (the minimum required) and is distributed as unstandardised CSV or JSON files.<p>This API is intended to enable easier stock price and transaction recovery, including for dates back to September 2025.<p>ESMA, the European Securities and Markets Authority, confirmed to me that the data can be used and redistributed freely as long as no fee is charged for it. This is why the API is completely free. Gaining an indirect commercial benefit is allowed, so for example you can display the data or its derivatives freely on a website while generating revenue through ads or upsells.
