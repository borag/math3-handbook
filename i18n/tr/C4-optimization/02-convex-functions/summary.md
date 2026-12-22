---
title: Özet
source: content/C4-optimization/02-convex-functions/summary.md
source_hash: "b9ac73dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir dışbükey fonksiyon $+\infty$ değerini alabilir ve bir $x \in C$ kısıtı, $\iota_C$ gösterge fonksiyonuna dönüşür. Bir fonksiyon ancak ve ancak epigrafı dışbükey ise dışbükeydir ve alt düzey kümeleri de o zaman dışbükeydir (@def:cvxf-extended, @def:cvxf-indicator, @def:cvxf-epigraph, @def:cvxf-sublevel-set, @prop:cvxf-epigraph-convex). Normlar, $\lVert Ax - b \rVert^2$, afin fonksiyonların maksimumları, log-sum-exp ve $-\log \det X$ dışbükeydir (@def:cvxf-log-sum-exp, @prop:cvxf-log-sum-exp).
- Negatif olmayan toplamlar, afin yerine koyma, supremumlar, kısmi minimizasyon, perspektif ve uygun bileşkeler dışbükeyliği korur (@prop:cvxf-operations, @prop:cvxf-supremum, @prop:cvxf-partial-min, @prop:cvxf-perspective, @prop:cvxf-composition).
- Türevlenebilir bir $f$, ancak ve ancak teğet düzlemleri grafiğinin altında kalıyorsa ya da gradyanı monotonsa dışbükeydir. $C^2$ sınıfından bir fonksiyon ise ancak ve ancak Hesse matrisi pozitif yarı tanımlıysa dışbükeydir. Bir dışbükey fonksiyonun her yerel minimumu globaldir (@thm:cvxf-first-order, @prop:cvxf-monotone-gradient, @prop:cvxf-hessian-test, @prop:cvxf-minimizers).
- $\mu$-kuvvetli dışbükey ve $L$-pürüzsüz bir fonksiyon, her noktada iki ikinci dereceden fonksiyonun arasında kalır. $C^2$ sınıfından bir fonksiyon için bu, $\mu I \preceq \nabla^2 f \preceq L I$ demektir. $\kappa = L / \mu$ oranı düzey kümelerinin biçimini belirler (@def:cvxf-strongly-convex, @def:cvxf-l-smooth, @thm:cvxf-descent-lemma, @prop:cvxf-strong-quadratic-bound, @prop:cvxf-hessian-bounds, @prop:cvxf-cocoercive).
- Bir dışbükey fonksiyon, tanım kümesinin iç kısmında süreklidir. Tanım kümesinin her iç noktasında alt gradyanları vardır ve $x$, ancak ve ancak $0 \in \partial f(x)$ ise bir minimum noktasıdır (@thm:cvxf-continuity, @def:cvxf-subgradient, @thm:cvxf-subgradient-exists, @prop:cvxf-subgradient-gradient, @prop:cvxf-optimality-subgradient, @prop:cvxf-subdifferential-rules).
- $f^*$ eşleniği dışbükey ve kapalıdır, $f(x) + f^*(y) \ge \langle y, x \rangle$ Fenchel-Young eşitsizliği geçerlidir ve kapalı, has ve dışbükey bir $f$ için $f^{**} = f$ olur (@def:cvxf-conjugate, @prop:cvxf-fenchel-young-equality, @thm:cvxf-biconjugate).
- Yarı dışbükey bir fonksiyonun alt düzey kümeleri dışbükeydir, log-içbükey bir fonksiyonun logaritması ise içbükeydir (@def:cvxf-quasiconvex, @prop:cvxf-quasiconvex-max, @def:cvxf-log-concave).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{dom} f$ | bir $f$ dışbükey fonksiyonunun tanım kümesi, yani $f < +\infty$ olan noktalar | @sec:cvxf-definition |
| $\iota_C$ | bir $C$ kümesinin gösterge fonksiyonu; $C$ üzerinde $0$, dışında $+\infty$ | @sec:cvxf-definition |
| $\operatorname{epi} f$ | bir $f$ fonksiyonunun epigrafı, yani $f(x) \le s$ olan $(x, s)$ noktalarının kümesi | @sec:cvxf-definition |
| $\operatorname{lse}$ | log-sum-exp fonksiyonu, $\operatorname{lse}(x) = \log (e^{x_1} + \dots + e^{x_n})$ | @sec:cvxf-definition |
| $A \preceq B$ | $B - A$ pozitif yarı tanımlıdır | @sec:cvxf-strong-smooth |
| $\partial f(x)$ | bir $f$ dışbükey fonksiyonunun $x$ noktasındaki alt diferansiyeli, yani alt gradyanlarının kümesi | @sec:cvxf-subgradients |
| $N_C(x)$ | bir $C$ dışbükey kümesinin $x$ noktasındaki normal konisi | @sec:cvxf-subgradients |
| $f^*$ | bir $f$ fonksiyonunun dışbükey eşleniği, $f^*(y) = \sup_x (\langle y, x \rangle - f(x))$ | @sec:cvxf-conjugate |
| $f^{**}$ | bir $f$ fonksiyonunun çift eşleniği, yani $f^*$ fonksiyonunun eşleniği | @sec:cvxf-conjugate |
