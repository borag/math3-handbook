---
title: Özet
source: content/F9-forcing/01-models-absoluteness/summary.md
source_hash: "c837b0f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\varphi^M$ görelileştirmesi, $\varphi$'nin her niceleyicisini $M$ ile sınırlar (@def:absm-relativization). Bir $M$ kümesi ve bir formül için bu, $(M, \in)$ içindeki sağlama ile uyuşur (@lem:absm-two-readings). Bir öz sınıf için “$M$, ZFC'nin bir modelidir” bir şemadır.
- Bir $T$ teorisi, bir $N$ sınıfının boş olmadığını ve $S$'nin her aksiyomunu sağladığını ispatlıyorsa, $S$'deki bir çelişki $T$'de de bir çelişki verir (@thm:absm-relative-consistency).
- Geçişken bir sınıfta genişleme ve temel aksiyomları doğrudur. Diğer aksiyomların her biri, belirli kümelerin sınıfın içinde olup olmadığını sorar (@prop:absm-axiom-tests).
- Düzenli ve sayılamaz $\kappa$ için $H(\kappa)$, kuvvet kümesi aksiyomu çıkarılmış ZFC'nin bir modelidir (@thm:absm-h-kappa). $H(\kappa)$ ancak ve ancak $\kappa$ erişilemez ise ZFC'nin bir modelidir (@prop:absm-h-kappa-power).
- $\Delta_0$ formülleri geçişken sınıflar için mutlaktır (@thm:absm-delta-zero). $\Sigma_1$ formülleri yukarı, $\Pi_1$ formülleri aşağı taşınır (@cor:absm-sigma-one). “Bir kardinaldir”, “sayılamazdır” ve “şunun kuvvet kümesidir” mutlak değildir.
- Adımı mutlak olan bir özyineleme, kuvvet kümesi aksiyomu çıkarılmış ZF'nin geçişken modelleri için mutlaktır (@thm:absm-recursion). Rank, ordinal aritmetiği, $V_\omega$, sağlama (@prop:absm-recursive-notions) ve iyi temellilik (@prop:absm-well-founded) mutlaktır.
- Temel aksiyomu olmadan, iyi temelli kümelerin $\mathrm{WF}$ sınıfı ZF'nin bütün aksiyomlarını sağlar (@thm:absm-wf). Demek ki temel aksiyomu diğer aksiyomlara göre göreli tutarlıdır.
- ZFC teoremlerinin her sonlu listesi için sayılabilir geçişken bir model vardır: yansıma, sayılabilir bir alt model, çöküş (@thm:absm-ctm). Bu modelde bir gerçek sayı eksiktir ve modelin $\omega_1$'i sayılabilirdir (@ex:absm-two-views, @prop:absm-height).
- Sayılabilir bir $X \preccurlyeq H(\theta)$ için $X \cap \omega_1$ kümesi bir ordinaldir ve bu ordinaller bir club içerir (@prop:absm-submodels).
- Bir program, her formülü sonlu geçişken bir kümede değerlendirir (@alg:absm-evaluate). $V_4$'ün 4131 geçişken alt kümesi vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi^M$ | bütün niceleyicileri $M$ ile sınırlanmış formül | @sec:absm-relativization |
| $\mathbf{V}$ | bütün kümelerin sınıfı | @sec:absm-relativization |
| $\mathbf{Ord}$ | bütün ordinallerin sınıfı | @sec:absm-relativization |
| $\ulcorner \varphi \urcorner$ | $\varphi$ formülünün kodu | @sec:absm-relativization |
| $\operatorname{TC}(x)$ | $x$'in geçişken kapanışı | @sec:absm-axioms |
| $H(\kappa)$ | kalıtsal kardinalitesi $\kappa$'dan küçük olan kümelerin kümesi | @sec:absm-axioms |
| $\mathrm{WF}$ | iyi temelli kümelerin sınıfı | @sec:absm-well-founded-sets |
| $\omega_1^M$ | $M$'nin sayılamaz dediği en küçük ordinal | @sec:absm-ctm |
| $X \preccurlyeq Y$ | $X$, $Y$'nin bir elemanter alt modelidir | @sec:absm-elementary-submodels |
| $\delta_X$ | $X \cap \omega_1$ ordinali | @sec:absm-elementary-submodels |
