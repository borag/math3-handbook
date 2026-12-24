---
title: Özet
source: content/N3-real-analysis/02-open-closed/summary.md
source_hash: "cc3bb793"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir metrik uzayın $U$ kümesi, her noktası $U$ içinde kalan bir yuvarın merkezi olduğunda açıktır (@def:mtop-open-set). Her açık yuvar açıktır, açık kümelerin her birleşimi açıktır ve açık kümelerin her sonlu kesişimi açıktır (@thm:mtop-open-set-algebra). Ayrık metrikte her küme açıktır.
- $x_n$ dizisi, $d(x_n, x) \to 0$ olduğunda $x$'e yakınsar (@def:mtop-limit). Limitler tektir ve yakınsak diziler sınırlıdır. $\ell^\infty$ içinde her koordinatta yakınsaklık yakınsaklığı vermez, $B(X)$ içinde ise yakınsaklık düzgün yakınsaklıktır.
- Bir küme, tümleyeni açık olduğunda kapalıdır. Bir küme ancak ve ancak yakınsak dizilerinin limitlerini içeriyorsa kapalıdır (@thm:mtop-closed-sequential); ancak ve ancak yığılma noktalarını içeriyorsa da kapalıdır. Bir kümenin kapalı olup olmadığı metriğe bağlı olabilir.
- $A$'nın içi, $A$ içindeki en büyük açık kümedir. Kapanış $\overline{A}$, $A$'yı kapsayan en küçük kapalı kümedir ve kapanış, $A$ içindeki dizilerin limitlerinin kümesidir (@thm:mtop-closure-limits). Bir açık yuvarın kapanışı, kapalı yuvardan daha küçük olabilir.
- Bir kümenin kapanışı bütün uzay olduğunda küme yoğundur ve sayılabilir bir yoğun kümesi olan uzaya ayrılabilir uzay denir. $\mathbb{R}^n$, $\ell^1$ ve $C[a, b]$ uzayları ayrılabilirdir, $\ell^\infty$ ise ayrılabilir değildir (@thm:mtop-linf-not-separable).
- İki metrik, aynı açık kümelere sahip olduklarında denktir. Bu da ancak ve ancak aynı yakınsak dizilere sahiplerse geçerlidir (@prop:mtop-equivalent-same-open). Karşılaştırılabilir metrikler denktir. $d$ ve $d/(1 + d)$ metrikleri denktir ve karşılaştırılabilir olmaları gerekmez.
- Bir küme, $Y$ alt uzayında ancak ve ancak $X$'in bir açık kümesinin $Y$ üzerindeki izi ise açıktır (@prop:mtop-relatively-open). Dolayısıyla $[0, 1)$, $[0, 1]$ içinde açıktır ve $\mathbb{Z}$'nin her alt kümesi $\mathbb{Z}$ içinde açıktır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x_n \to x$ | $x_n$ dizisi bir metrik uzayda $x$'e yakınsar, $d(x_n, x)$ 0'a yakınsar | @sec:mtop-convergence |
| $\operatorname{int} A$ | bir metrik uzayın $A$ kümesinin içi, $A$ içindeki yuvarların merkezlerinin kümesi | @sec:mtop-closure |
| $\overline{A}$ | bir metrik uzayın $A$ kümesinin kapanışı, $A$'ya uzaklığı 0 olan noktaların kümesi | @sec:mtop-closure |
| $\partial A$ | bir metrik uzayın $A$ kümesinin sınırı, $A$'nın kapanışından içinin çıkarılmasıyla elde edilen küme | @sec:mtop-closure |
| $B_Y(y, r)$ | $Y$ alt uzayının bir $y$ noktası çevresindeki $r$ yarıçaplı açık yuvar, $X$ içindeki yuvarın $Y$ üzerindeki izi | @sec:mtop-subspaces |
