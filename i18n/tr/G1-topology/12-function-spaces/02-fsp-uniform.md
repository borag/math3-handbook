---
title: Düzgün yakınsaklık ve kompakt kümelerde yakınsaklık
source: content/G1-topology/12-function-spaces/02-fsp-uniform.md
source_hash: "b2efd54b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(Y, d)$ bir metrik uzay olsun. N3, iki dönüşümün uzaklığını değerlerinin en büyük uzaklığıyla ölçtü (@def:nsp-uniform-convergence). En büyük uzaklık sonsuz olabilir, bu yüzden $d$'yi $1$'de keseriz. $Y^X$ üzerinde şu fonksiyonu tanımlayın:
$$ \rho(f, g) = \sup_{x \in X} \min \bigl( d(f(x), g(x)), 1 \bigr) . $$
Bu bir metriktir, buna *düzgün metrik* denir. Bir dizi bu metrikte ancak ve ancak [[uniform-convergence-metric|düzgün yakınsıyorsa]] yakınsar. Bu metriğin topolojisine *düzgün yakınsama topolojisi* denir. $f$ merkezli bir yuvar, $f$'nin grafiği çevresinde bir banttır (@fig:fsp-uniform). $X$ bir uzaysa, sürekli dönüşümlerin düzgün limiti süreklidir (@thm:nsp-uniform-limit). Bu yüzden $C(X, Y)$, bu metrik için $Y^X$ içinde kapalıdır.

::: figure fig:fsp-uniform {fig=g1-fsp-uniform width=0.7}
Düzgün metrik için $f$ merkezli, $\varepsilon$ yarıçaplı bir yuvar: grafikleri bütün doğru boyunca $f$'nin grafiği çevresindeki $2 \varepsilon$ yüksekliğindeki bantta kalan dönüşümler. $g$ dönüşümü $[-3, 3]$ üzerinde bantta kalır ve uzaklarda bandı terk eder, bu yüzden yuvarın içinde değildir.
:::

Düzgün metrik, $\mathbb{R}$ üzerindeki dönüşümler için çok fazla şey ister. $f_n(x) = x/n$ dönüşümleri her noktada $0$'a yakınsar ve her sınırlı aralıkta düzgün yakınsar, ama her $n$ için $\rho(f_n, 0) = 1$ olur. Bu ikisinin arasında üçüncü bir topoloji yer alır.

::: definition def:fsp-compact-convergence (Kompakt yakınsama topolojisi)
$X$ bir topolojik uzay, $(Y, d)$ bir metrik uzay olsun. $f \in Y^X$, bir $K \subseteq X$ kompakt kümesi ve $\varepsilon > 0$ için şu kümeyi tanımlayın:
$$ B_K(f, \varepsilon) = \Bigl\{ g \in Y^X : \sup_{x \in K} d(f(x), g(x)) < \varepsilon \Bigr\} . $$
$B_K(f, \varepsilon)$ kümelerini taban kabul eden topolojiye $Y^X$ üzerinde **kompakt yakınsama topolojisi** (topology of compact convergence) denir.
:::

::: lean def:fsp-compact-convergence
:::

Bu kümeler bir taban oluşturur. $g \in B_K(f, \varepsilon)$ ise $\delta = \varepsilon - \sup_K d(f, g) > 0$ olsun. O zaman üçgen eşitsizliğiyle $B_K(g, \delta) \subseteq B_K(f, \varepsilon)$ olur. Dolayısıyla $B_{K_1}(f_1, \varepsilon_1) \cap B_{K_2}(f_2, \varepsilon_2)$ içindeki bir $g$ için, $\delta_1$ ve $\delta_2$ sayılarını bu yolla bulunca, $B_{K_1 \cup K_2}(g, \min(\delta_1, \delta_2))$ kümesi kesişimin içinde kalır. Bir $f_i$ ağı bu topolojide ancak ve ancak her kompakt kümede $f$'ye düzgün yakınsıyorsa $f$'ye yakınsar. Böylece $f_n(x) = x/n$ dönüşümleri $0$'a yakınsar (@fig:fsp-compact).

::: figure fig:fsp-compact {fig=g1-fsp-compact width=0.7}
Kompakt yakınsama topolojisi için $K = [-2, 2]$ olan bir $B_K(f, \varepsilon)$ temel komşuluğu. Yalnızca bandın $K$ üzerindeki kısmı önemlidir. $g$ dönüşümü $K$ dışında bandı terk eder ve yine de komşuluğun içinde kalır.
:::

::: proposition prop:fsp-comparison (Topolojilerin karşılaştırılması)
$X$ bir topolojik uzay, $(Y, d)$ bir metrik uzay olsun. $Y^X$ üzerinde şu kapsamalar geçerlidir:
$$ \text{noktasal} \subseteq \text{kompakt yakınsama} \subseteq \text{düzgün} . $$
$X$ kompaktsa son iki topoloji eşittir. $X$'in her kompakt kümesi sonluysa, ayrık bir $X$'te olduğu gibi, ilk iki topoloji eşittir.
:::

::: proof
$f \in \{ g : g(x) \in U \}$ olsun ve $B(f(x), \varepsilon) \subseteq U$ olacak şekilde bir $\varepsilon$ alın. O zaman $B_{\{ x \}}(f, \varepsilon)$ bu alt taban kümesinin içinde kalır, dolayısıyla noktasal topoloji daha kabadır. $g \in B_K(f, \varepsilon)$ olsun ve $\delta$ yukarıdaki gibi olsun. $\rho(g, h) < \min(\delta, 1)$ ise her $x$ için $d(g(x), h(x)) < \delta$ olur, yani $h \in B_K(g, \delta) \subseteq B_K(f, \varepsilon)$ olur. Böylece kompakt yakınsama topolojisi düzgün topolojiden daha kabadır. $X$ kompaktsa ve $\varepsilon \le 1$ ise, $f$ merkezli, $\varepsilon$ yarıçaplı düzgün yuvar $B_X(f, \varepsilon)$ kümesidir. $K = \{ x_1, \dots, x_k \}$ sonluysa, $B_K(f, \varepsilon)$ kümesi, noktasal topolojinin $B(f(x_i), \varepsilon)$ yuvarlarıyla verilen temel kümesidir.
:::

Her sürekli dönüşüm her kompakt kümede süreklidir ve $K$ üzerinde sürekli dönüşümlerin düzgün limiti $K$ üzerinde süreklidir. Bu yüzden sürekli dönüşümlerin bir ağının kompakt yakınsama topolojisindeki limiti her kompakt kümede süreklidir. $X$ yerel kompaktsa her noktanın kompakt bir komşuluğu vardır ve böyle bir limit $X$ üzerinde süreklidir. Dolayısıyla yerel kompakt bir $X$ için $C(X, Y)$ kümesi, bu topoloji için $Y^X$ içinde kapalıdır.

::: check chk:fsp-uniform
1. $C(\mathbb{R}, \mathbb{R})$ üzerinde $f_n(x) = \sin(x/n)$ dönüşümleri $0$'a düzgün yakınsar mı? Kompakt yakınsama topolojisinde yakınsar mı?
2. $C([0, 1], \mathbb{R})$ üzerinde $x^n$ dönüşümleri kompakt yakınsama topolojisinde yakınsar mı?
3. $\mathbb{R}^{\mathbb{R}}$ içinde $0$'ın $\{ g : |g(1)| < 1, |g(2)| < 3 \}$ noktasal komşuluğunun içinde kalan bir $B_K(0, \varepsilon)$ için bir $K$ kompakt kümesi ve bir $\varepsilon$ verin.
:::
