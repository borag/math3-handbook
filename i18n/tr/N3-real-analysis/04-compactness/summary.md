---
title: Özet
source: content/N3-real-analysis/04-compactness/summary.md
source_hash: "67756810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir kümenin açık örtüsü, birleşimi o kümeyi içeren açık kümelerden oluşan bir ailedir. Her açık örtünün sonlu bir alt örtüsü varsa küme kompakttır (@def:cpt-compact). Sonlu kümeler kompakttır, $(0, 1]$ ve ayrık metrikli $\mathbb{N}$ kompakt değildir. Kompakt bir küme kapalı ve sınırlıdır (@prop:cpt-closed-bounded), kompakt bir kümenin kapalı her alt kümesi kompakttır (@prop:cpt-closed-subset) ve kompaktlık, kümeyi çevreleyen uzaya bağlı değildir (@prop:cpt-intrinsic).
- Bir kümedeki her dizinin, o kümede yakınsayan bir alt dizisi varsa küme dizisel kompakttır (@def:cpt-sequentially-compact). $\mathbb{R}^m$ içindeki kapalı ve sınırlı alt kümeler bu özelliğe sahiptir (@prop:cpt-rm-sequential) ve dizisel kompakt her uzay tamdır (@prop:cpt-sequential-complete).
- Her $\varepsilon > 0$ için sonlu bir $\varepsilon$-ağı varsa küme tümüyle sınırlıdır (@def:cpt-totally-bounded). $\mathbb{R}^m$ içindeki sınırlı kümeler tümüyle sınırlıdır, $\ell^2$ içindeki kapalı birim yuvar ise değildir (@ex:cpt-l2-ball-not-tb). @alg:cpt-greedy-net algoritmasındaki açgözlü yöntem, sonlu bir kümenin $\varepsilon$-ağını en çok $N(A, \varepsilon/2)$ noktayla bulur (@prop:cpt-greedy-net).
- Dizisel kompakt bir kümenin her açık örtüsünün bir Lebesgue sayısı vardır (@thm:cpt-lebesgue-number). Bununla, bir metrik uzayın bir kümesi ancak ve ancak dizisel kompakt ise kompakttır, yine ancak ve ancak tam ve tümüyle sınırlı ise kompakttır (@thm:cpt-sequential-equivalence). Tam bir uzayda kompakt kümeler, kapalı ve tümüyle sınırlı kümelerdir (@cor:cpt-closed-totally-bounded) ve her kompakt uzay ayrılabilirdir (@prop:cpt-separable).
- $\mathbb{R}^m$ içindeki bir alt küme ancak ve ancak kapalı ve sınırlı ise kompakttır (@thm:cpt-heine-borel). İkiye bölmeyle ikinci bir ispat da vardır. $\ell^2$ içinde kapalı birim yuvar kapalı ve sınırlıdır ama kompakt değildir (@prop:cpt-l2-ball). Hilbert küpü ise kompakttır (@prop:cpt-hilbert-cube), çünkü kuyrukları tüm noktaları için aynı anda küçüktür.
- Bir metrik uzay, ancak ve ancak sonlu kesişim özelliğini taşıyan her kapalı kümeler ailesinin kesişimi boş değilse kompakttır (@prop:cpt-fip). Bu nedenle iç içe geçmiş boş olmayan kompakt kümelerin ortak bir noktası vardır (@cor:cpt-nested-compact). İki kompakt uzayın çarpımı kompakttır (@prop:cpt-product-two). Köşegen yöntemi, kompakt uzayların @eq:cpt-product-metric metriğiyle donatılmış sayılabilir çarpımının kompakt olduğunu gösterir (@thm:cpt-countable-product).
- Cantor kümesi $C$, $[0, 1]$ aralığından açık orta üçte birleri tekrar tekrar çıkardığımızda geriye kalandır (@def:cpt-cantor-set). Noktaları, üçlü tabanda yalnızca 0 ve 2 basamaklarıyla yazılan sayılardır (@prop:cpt-cantor-digits). Kompakttır, yalıtılmış noktası yoktur, hiçbir aralık içermez ve sayılamazdır (@thm:cpt-cantor-set). Kutu sayma boyutu $\log 2 / \log 3$'tür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N(A, \varepsilon)$ | örtü sayısı, $A$'nın noktalarından oluşan bir $\varepsilon$-ağının en az nokta sayısı | @sec:cpt-totally-bounded |
| $H$ | Hilbert küpü, $\ell^2$'nin metriğiyle $0 \le x_n \le 1/n$ olan $x$ dizileri | @sec:cpt-heine-borel |
| $C$ | Cantor kümesi, [0, 1] içinde üçlü basamakları yalnızca 0 ve 2 olan noktalar | @sec:cpt-cantor-set |
