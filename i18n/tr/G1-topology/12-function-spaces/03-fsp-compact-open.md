---
title: Kompakt-açık topoloji
source: content/G1-topology/12-function-spaces/03-fsp-compact-open.md
source_hash: "0173b550"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kompakt yakınsama topolojisi $Y$'nin metriğini kullanır. Sürekli dönüşümlerin $C(X, Y)$ kümesi üzerinde, aynı açık kümelere sahip olan ve yalnızca $X$ ile $Y$'nin topolojilerini kullanan bir topoloji vardır.

::: definition def:fsp-compact-open (Kompakt-açık topoloji)
$X$ ve $Y$ topolojik uzaylar olsun. $K \subseteq X$ kompakt ve $U \subseteq Y$ açık olmak üzere şu kümeyi tanımlayın:
$$ V(K, U) = \{ f \in C(X, Y) : f(K) \subseteq U \} . $$
Bu kümeleri alt taban kabul eden topolojiye $C(X, Y)$ üzerinde **kompakt-açık topoloji** (compact-open topology) denir.
:::

::: lean def:fsp-compact-open
:::

Bundan sonra, aksini söylemedikçe $C(X, Y)$ kompakt-açık topolojiye sahiptir. Tek noktalı bir küme kompakttır, bu yüzden $V(\{ x \}, U)$ kümeleri açıktır ve kompakt-açık topoloji, $C(X, Y)$ üzerindeki noktasal topolojiden daha incedir. @fig:fsp-opening içindeki resim bir $V(K, U)$ kümesini gösteriyor.

::: theorem thm:fsp-compact-open-metric (Hedef metrik uzay olduğunda kompakt-açık topoloji)
$X$ bir topolojik uzay ve $(Y, d)$ bir metrik uzay olsun. $C(X, Y)$ üzerinde kompakt-açık topoloji, kompakt yakınsama topolojisidir.
:::

::: proof
Önce, her $V(K, U)$ kompakt yakınsama için açıktır. $f \in V(K, U)$ olsun. $f(K)$ kümesi kompakttır ve $U$ içindedir, bu yüzden $f(K)$'nin $Y \setminus U$ kapalı kümesine olan uzaklığı $\varepsilon$ pozitiftir ya da $U = Y$'dir. O zaman $B_K(f, \varepsilon) \subseteq V(K, U)$ olur.

İkinci olarak, $f$ sürekli olmak üzere her $B_K(f, \varepsilon)$, $f$'nin kompakt-açık bir komşuluğunu içerir. $x \in K$ için süreklilikten, $f(W_x) \subseteq B(f(x), \varepsilon/4)$ olacak biçimde açık bir $W_x \ni x$ vardır. O zaman $f(\overline{W_x}) \subseteq \overline{B}(f(x), \varepsilon/4) \subseteq U_x$ olur; burada $U_x = B(f(x), \varepsilon/3)$ alınmıştır. $K_x = \overline{W_x} \cap K$ kümesi kompakttır. Sonlu sayıda $W_{x_1}, \dots, W_{x_m}$ kümesi $K$'yı örter ve $f$ şu kümenin içindedir:
$$ W = V(K_{x_1}, U_{x_1}) \cap \dots \cap V(K_{x_m}, U_{x_m}) . $$
$g \in W$ ve $y \in K$ olsun. O zaman bir $i$ için $y \in K_{x_i}$ olur ve $f(y)$ ile $g(y)$ ikisi de yarıçapı $\varepsilon/3$ olan $U_{x_i}$ yuvarının içindedir. Böylece $d(f(y), g(y)) < 2 \varepsilon/3$ ve $\sup_K d(f, g) \le 2 \varepsilon/3 < \varepsilon$ olur. Yani $W \subseteq B_K(f, \varepsilon)$ olur.

Demek ki bir topolojinin her açık kümesi ötekinde de açıktır. İlk adım bunu kompakt-açık topolojinin alt tabanı için, ikinci adım ise her noktasını içeren bir temel küme için gösterir.
:::

Yani kompakt-açık topoloji $Y$'nin metriğine bağlı değildir ve aynı topolojiyi veren iki metrik, kompakt yakınsamanın aynı topolojisini verir. Kompakt bir $X$ için bu, @prop:fsp-comparison gereğince düzgün metriğin topolojisidir. Ayrık bir $X$ için bu, noktasal topolojidir, çünkü kompakt kümeler sonludur (@exr:fsp-discrete).

::: proposition prop:fsp-hausdorff (Hausdorff bir hedef)
$Y$ bir Hausdorff uzayı ise $C(X, Y)$ de bir Hausdorff uzayıdır.
:::

::: proof
$f \ne g$ olsun, diyelim ki $f(x) \ne g(x)$. $f(x)$'i içeren $U$ ile $g(x)$'i içeren $U'$ ayrık açık kümelerini alın. O zaman $V(\{ x \}, U)$ ve $V(\{ x \}, U')$, $f$ ile $g$'yi içeren ayrık açık kümelerdir.
:::

::: lean prop:fsp-hausdorff
:::

$C(X, Y)$ üzerindeki noktasal topoloji de aynı ispatla Hausdorff'tur. Kompakt-açık topoloji $Y$'nin yapısından daha fazlasını korur: $Y$ regüler ise $C(X, Y)$ de regülerdir (@exr:fsp-regular).

::: check chk:fsp-compact-open
1. $C([0, 1], \mathbb{R})$ içinde $V([0, 1], (0, \infty))$ kümesini betimleyin. Bu küme düzgün metrikte açık mıdır? Neden?
2. $V(K, U) \cap V(K', U) = V(K \cup K', U)$ olduğunu gösterin.
3. $C(\mathbb{R}, \mathbb{R})$ içinde $f(0) = 0$ olan dönüşümlerin kümesi kapalı mıdır?
:::
