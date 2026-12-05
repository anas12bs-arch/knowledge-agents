---
title: "Show HN: Ibex a C++ engine for Polars and standalone DSL"
url: "https://ibexlang.org/polars.html"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-05T22:50:02Z"
metadata:
  score: "20"
---

# Show HN: Ibex a C++ engine for Polars and standalone DSL

> Source: hackernews | Category: news | 2026-12-05T22:50:02Z

Score: 20 | Comments: 7

IbexEngine is an alternative execution engine for Polars, using an approach similar to cuDF&#x27;s. Write a lazy Polars pipeline, collect() them with the IbexEngine() and get a Polars DataFrame:<p><pre><code>    from ibex_polars import IbexEngine

    df = query.collect(engine=IbexEngine())  # df: pl.DataFrame
</code></pre>
The results below are against Polars 2.2 streaming:<p>- h2o groupby: 2.2x faster on 1 core, 1.6x on 8<p>- PDS-H SF-10: 5–8% faster (total 6.53s vs 6.83s on 8 cores)<p>- h2o joins: 27% faster on 1 core, 13% slower on 8<p>Of 3,519 queries from Polars&#x27; test suite, 2,320 match Polars exactly. The remaining 1,199 are rejected. Ibex doesn&#x27;t support columns containing lists and supports a smaller number of int types, forcing most of the refusals. In practice, this shouldn&#x27;t matter too much. Unsupported plans raise NotImplementedError before query execution so you don&#x27;t waste time with late runtime errors. For a quick start:<p><pre><code>    try:

        df = query.collect(engine=IbexEngine())

    except NotImplementedError:

        df = query.collect(engine=&quot;streaming&quot;)
</code></pre>
Caveats: experimental, single person, LLM&#x27;s, and pinned to exactly Polars 2.2.0 because it uses Polars&#x27; internal plan format. Wheels for Linux, Windows and macOS:<p><pre><code>    pip install ibex-polars --find-links https:&#x2F;&#x2F;github.com&#x2F;bobjansen&#x2F;Ibex&#x2F;releases&#x2F;expanded_assets&#x2F;v0.6.0
</code></pre>
The Ibex DSL itself is a statically typed DataFrame language (without loops) written in C++, with a REPL and C++23 code generation. I think Ibex itself is amazing but the Polars engine is the quickets way to try it on your existing projects.
