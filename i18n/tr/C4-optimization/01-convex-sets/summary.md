---
title: Özet
source: content/C4-optimization/01-convex-sets/summary.md
source_hash: "25b45f5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir küme, kendi her iki noktası arasındaki doğru parçasını içeriyorsa dışbükeydir. O zaman noktalarının her dışbükey bileşimini de içerir (@def:cvxs-convex-combination, @lem:cvxs-combinations). Kesişimler, afin görüntüler ve ters görüntüler, toplamlar ve çarpımlar dışbükeyliği korur (@prop:cvxs-operations).
- Dışbükey örtü, bütün dışbükey bileşimlerin kümesidir. $\mathbb{R}^n$ içinde $n + 1$ noktanın bileşimleri yeter (@def:cvxs-convex-hull, @prop:cvxs-hull-combinations, @thm:cvxs-caratheodory). Kompakt bir kümenin örtüsü kompakttır (@prop:cvxs-hull-compact). Boş olmayan bir dışbükey kümenin, afin örtüsü içinde boş olmayan bir bağıl içi vardır (@def:cvxs-affine-hull, @def:cvxs-relative-interior).
- Sonlu üreteçli bir koni kapalıdır ve noktaları doğrusal bağımsız üreteçlerin bileşimleridir (@lem:cvxs-caratheodory-cone, @prop:cvxs-cone-closed). Dual koni $K^*$, $K$ ile iç çarpımı negatif olmayan vektörleri toplar. Ortant, ikinci mertebeden koni ve pozitif yarı tanımlı koni öz-dualdir (@def:cvxs-dual-cone, @prop:cvxs-self-dual).
- Her noktanın, boş olmayan kapalı bir dışbükey kümede tek bir en yakın noktası $P_C(y)$ vardır. Bu nokta, geniş açıyla, yani $\langle y - P_C(y), z - P_C(y) \rangle \le 0$ ile karakterize edilir ve $P_C$ genişlemeyendir (@thm:cvxs-projection, @prop:cvxs-nonexpansive). Kutuya, yuvara, yarı uzaya ve afin kümeye izdüşümlerin kapalı biçimleri vardır. Simplekse izdüşüm ise sıralamayla bulunan bir eşiktir (@prop:cvxs-simplex-projection, @alg:cvxs-project-simplex).
- İzdüşüm, bir noktayı kapalı bir dışbükey kümeden kesin biçimde ayırır. Bu yüzden kapalı bir dışbükey küme, onu içeren yarı uzayların kesişimidir ve kapalı bir dışbükey koni kendi dualinin dualidir (@thm:cvxs-separation, @prop:cvxs-intersection-halfspaces, @prop:cvxs-bidual-cone). Bir dışbükey kümenin her sınır noktasında bir destek hiperdüzlemi vardır ve ayrık iki dışbükey küme ayrılabilir (@thm:cvxs-supporting, @prop:cvxs-disjoint-separation).
- Farkas lemması: $Ax = b$, $x \ge 0$ sisteminin ya bir çözümü vardır ya da $A^{\mathsf T} y \ge 0$ ve $b^{\mathsf T} y < 0$ olan bir $y$ vardır, ikisi birden asla olmaz (@thm:cvxs-farkas). Negatif olmayan en küçük kareler sertifikayı bulur (@alg:cvxs-nnls-cone). $Ax \le b$ için biçim ve Gordan teoremi bunun ardından gelir (@cor:cvxs-farkas-inequalities, @cor:cvxs-gordan).
- $\{ Ax \le b \}$ çokyüzlüsünün bir noktası, ancak ve ancak o noktada $n$ doğrusal bağımsız kısıt aktifse uç noktadır. Bu yüzden uç noktaların sayısı sonludur ve içinde doğru bulunmayan bir çokyüzlünün bir uç noktası vardır (@prop:cvxs-extreme-active, @prop:cvxs-pointed, @alg:cvxs-vertices). Kompakt bir dışbükey küme, uç noktalarının örtüsüdür ve sınırlı çokyüzlüler tam da politoplardır (@thm:cvxs-minkowski, @prop:cvxs-minkowski-weyl-bounded).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[x, y]$ | $0 \le t \le 1$ için $(1 - t) x + t y$ noktalarının doğru parçası | @sec:cvxs-sets |
| $\Delta_n$ | standart simpleks $\{ x \in \mathbb{R}^n : x \ge 0 , \ x_1 + \dots + x_n = 1 \}$ | @sec:cvxs-sets |
| $\mathcal{Q}_n$ | ikinci mertebeden koni $\{ (x, t) \in \mathbb{R}^{n} \times \mathbb{R} : \lVert x \rVert \le t \}$ | @sec:cvxs-sets |
| $\mathbb{S}^n$, $\mathbb{S}^n_+$ | simetrik $n \times n$ matrisler ve bunlardan pozitif yarı tanımlı olanların konisi | @sec:cvxs-sets |
| $\operatorname{conv} X$ | bir $X$ kümesinin dışbükey örtüsü | @sec:cvxs-hulls |
| $\operatorname{aff} X$, $\operatorname{ri} C$ | bir $X$ kümesinin afin örtüsü ve bir $C$ dışbükey kümesinin bağıl içi | @sec:cvxs-hulls |
| $\operatorname{cone} S$ | bir $S$ kümesinin ürettiği dışbükey koni | @sec:cvxs-cones |
| $K^*$ | bir $K$ kümesinin dual konisi | @sec:cvxs-cones |
| $P_C(y)$ | bir $y$ noktasının kapalı dışbükey $C$ kümesi üzerine izdüşümü | @sec:cvxs-projection |
| $\operatorname{ext} C$ | bir $C$ dışbükey kümesinin uç noktalarının kümesi | @sec:cvxs-polyhedra |
