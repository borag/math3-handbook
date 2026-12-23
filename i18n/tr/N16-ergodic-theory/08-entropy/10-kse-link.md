---
title: "Bağlantı: yörüngeleri saymak ve kelimeleri saymak"
source: content/N16-ergodic-theory/08-entropy/10-kse-link.md
source_hash: "d910cd23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yörüngelerden ölçülere {#sec:kse-link-n10 link=N10}

N10, sürekli bir dönüşümün, hatası $\varepsilon$ olan bir ölçmenin ayırabildiği yörüngelerini sayar. Eşlenik dönüşümlerin entropisinin aynı olduğunu (@thm:chao-entropy-conjugacy) ve sürekli, parçalı monoton bir aralık dönüşümünün entropisinin, monoton parçalarının sayısının büyüme hızı olduğunu (@thm:chao-misiurewicz-szlenk) ispatlar. @thm:kse-variational, bir $h_\mu(T)$'nin her alt sınırını topolojik entropi için bir alt sınıra, N10'un her üst sınırını da bütün ölçüler için bir sınıra çevirir. Kedi dönüşümü için @prop:kse-cat, hiç yörünge saymadan $h(T) \ge 0.9624$ verir.

## Kelimelerden kodlara {#sec:kse-link-d5 link=D5}

D5, $0 < p \le \frac12$ için, $n$ uzunluğunda olan ve en çok $pn$ tane 1 içeren kelimeleri sayar: $h_2(p) = H(p, 1 - p) / \log 2$ olmak üzere sayıları yaklaşık $2^{n h_2(p)}$'dir (@thm:chan-ball-entropy). Bu, açık sınırlarla, tek bir para için @cor:kse-typical sonucudur.
