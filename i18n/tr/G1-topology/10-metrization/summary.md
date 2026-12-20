---
title: Özet
source: content/G1-topology/10-metrization/summary.md
source_hash: "8ced01d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Topolojisini bir metrik veriyorsa bir uzaya metriklenebilir denir (@def:metz-metrizable). Metriklenebilir bir uzay Hausdorff, normal ve birinci sayılabilirdir. Böyle bir uzayda ikinci sayılabilir, ayrılabilir ve Lindelöf olmak aynı şeydir (@prop:metz-necessary). Sorgenfrey doğrusu, $[0, \omega_1]$, $[0, \omega_1)$ ve $[0, 1]^{\mathbb{R}}$ metriklenebilir değildir.
- Regüler ve ikinci sayılabilir bir uzay, sayılabilir çoklukta Urysohn fonksiyonuyla $[0, 1]^{\mathbb{N}}$ küpüne gömülür, bu yüzden metriklenebilirdir (@thm:metz-urysohn). Regüler uzaylar arasında ikinci sayılabilir olanlar, ayrılabilir metriklenebilir olanlardır (@cor:metz-separable).
- Metrik uzayların sayılabilir bir çarpımının uyumlu bir metriği vardır: $\sum_n 2^{-n} \min(d_n, 1)$ (@thm:metz-countable-product). İki ya da daha fazla noktası olan sayılamaz çoklukta Hausdorff uzayının çarpımı birinci sayılabilir değildir (@prop:metz-uncountable-product).
- Her noktanın, ailenin kümelerinden yalnızca sonlu tanesiyle kesişen bir komşuluğu varsa bir aileye yerel sonlu denir; o zaman birleşimin kapanışı kapanışların birleşimidir (@def:metz-locally-finite, @lem:metz-closure-union). Her açık örtüsünün yerel sonlu bir açık inceltmesi varsa bir uzaya parakompakt denir (@def:metz-paracompact).
- Parakompakt bir Hausdorff uzayı normaldir (@thm:metz-paracompact-normal) ve bütün açık örtüler için birimin ayrışımları vardır (@thm:metz-partition). Her metriklenebilir uzay, Stone teoremiyle ve Rudin'in ispatıyla parakompakttır (@thm:metz-stone).
- Bir uzay ancak ve ancak regüler olup σ-yerel sonlu bir tabana (@thm:metz-nagata-smirnov) ya da σ-ayrık bir tabana (@thm:metz-bing) sahipse metriklenebilirdir. Parakompakt bir Hausdorff uzayı ancak ve ancak yerel metriklenebilirse metriklenebilirdir (@thm:metz-smirnov). Uzun doğru yerel metriklenebilirdir ama metriklenebilir değildir, bu yüzden parakompakt değildir (@prop:metz-long-line).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | uzun doğru, her sayılabilir ordinal için $[0, 1)$'in bir kopyası | @sec:metz-nagata-smirnov |
