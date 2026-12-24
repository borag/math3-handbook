---
title: "Bağlantı: hemen her sürekli kesir"
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/09-dcfr-link-gauss.md
source_hash: "4ff35882"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınırlı ve sınırsız kısmi bölümler {#sec:dcfr-link-digits link=N16}

Bu bölüm her seferinde bir sayıyı inceledi. N16 ise hemen her sayı için, yani ölçüsü $0$ olan bir küme dışındaki bütün sayılar için neyin geçerli olduğunu sorar. Orada, en az bir $c > 0$ ve bütün $q \geq 1$ için $q\lVert q\xi\rVert \geq c$ ise $\xi$'ye kötü yaklaşılabilir denir (@def:gkm-badly-approximable). İrrasyonel $\xi$ için bu, $k(\xi) > 0$ demektir, dolayısıyla @cor:dcfr-bounded gereğince kısmi bölümler sınırlıdır. Lagrange spektrumunda bir değeri olan bütün sayılar bu türdendir ve @prop:gkm-badly-approximable gereğince ölçüsü $0$ olan bir küme oluştururlar.

Hemen her $\xi$ için kısmi bölümlerin geometrik ortalama anlamındaki ortalamasının bir limiti vardır ve bu limit hepsi için aynıdır: Khinchin sabiti $2.6854\ldots$ (@thm:gkm-khinchin). $e$ sayısı tipik değildir. Kısmi bölümlerinin geometrik ortalaması limitte $\infty$ olur, çünkü her üç kısmi bölümden biri büyür. $\pi$'nin tipik olup olmadığını kimse bilmiyor.

Khinchin'in $\lvert\xi - p/q\rvert < \psi(q)/q$ eşitsizliği hakkındaki teoremi N16'da Gauss dönüşümüyle ispatlanır (@thm:gkm-khinchin-approx). Bu ciltte Bölüm 11, onu aralıkları sayarak yeniden ispatlar.
