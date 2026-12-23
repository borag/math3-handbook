---
title: Alıştırmalar
source: content/N6-measure/08-lp-spaces/exercises.md
source_hash: "e0776c94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lsp-indicator {level=1}
$\mu(A) > 0$ olsun ve $c$ bir sayı olsun. $1 \le p \le \infty$ için $\lVert c \mathbf{1}_A \rVert_p$ değerini bulun. $\mu(A) = \infty$ iken $\mathbf{1}_A$ hangi $p$ için $L^p(\mu)$ içindedir?
:::

::: exercise exr:lsp-conjugate {level=1}
$p = \frac32$, $2$ ve $3$ sayılarının eşleniklerini bulun. Eşlenik $p, q \in (1, \infty)$ için $(p - 1)(q - 1) = 1$ ve $q = \frac{p}{p - 1}$ olduğunu gösterin.
:::

::: exercise exr:lsp-inverse-sqrt {level=1}
$a > 0$ olsun. $x^{-a}$ hangi $p \in [1, \infty]$ için $L^p(0, 1)$ içindedir? Hangi $p$ için $L^p(1, \infty)$ içindedir? Hiçbir $L^p(0, \infty)$ içinde olmadığını gösterin.
:::

::: exercise exr:lsp-decay {level=2}
$(1 + |x|)^{-1}$ fonksiyonunun ancak ve ancak $1 < p \le \infty$ ise $L^p(\mathbb{R})$ içinde olduğunu gösterin. $1 \le p < r < \infty$ olsun. Bu fonksiyonun ve $x^{-1} \mathbf{1}_{(0, 1)}$ fonksiyonunun kuvvetlerini kullanarak $L^p(\mathbb{R})$ ve $L^r(\mathbb{R})$ uzaylarının hiçbirinin ötekini kapsamadığını gösterin.
:::

::: exercise exr:lsp-ell-p {level=2}
$1 \le p < r \le \infty$ olsun. $(k^{-1/p})_{k \ge 1}$ dizisinin $\ell^r$ içinde olduğunu ama $\ell^p$ içinde olmadığını gösterin. Demek ki @prop:lsp-inclusions içindeki kapsama kesindir.
:::

::: exercise exr:lsp-typewriter {level=1}
$f_n$, @fig:lsp-typewriter içindeki daktilo dizisi olsun. $p < \infty$ için $L^p$ içinde ve ölçüde $f_n \to 0$ olduğunu, ama $L^\infty$ içinde olmadığını gösterin. @prop:lsp-riesz-subsequence ile vaat edildiği gibi, hemen her yerde $0$'a yakınsayan bir alt dizi bulun.
:::

::: exercise exr:lsp-three-holder {level=2}
$p, q, r \in (1, \infty)$ ve $\frac1p + \frac1q + \frac1r = 1$ olsun. $\int |f g h| \, d\mu \le \lVert f \rVert_p \lVert g \rVert_q \lVert h \rVert_r$ olduğunu gösterin.
:::

::: exercise exr:lsp-limit-infinity {level=2}
Bir $r < \infty$ için $f \in L^r(\mu)$ olsun. $p \to \infty$ iken $\lVert f \rVert_p \to \lVert f \rVert_\infty$ olduğunu gösterin. Alt sınır için $t < \lVert f \rVert_\infty$ olmak üzere $\{|f| > t\}$ kümesini, üst sınır için $|f|^p \le \lVert f \rVert_\infty^{p - r} |f|^r$ eşitsizliğini kullanın.
:::

::: exercise exr:lsp-interpolation {level=2}
$1 \le p_0 < p < p_1 < \infty$ ve $0 < \theta < 1$ için $\frac1p = \frac{\theta}{p_0} + \frac{1 - \theta}{p_1}$ olsun. $\lVert f \rVert_p \le \lVert f \rVert_{p_0}^\theta \lVert f \rVert_{p_1}^{1 - \theta}$ olduğunu gösterin.
:::

::: exercise exr:lsp-escape {level=1}
$\mathbb{R}$ üzerinde $f_k = \mathbf{1}_{[k, k + 1]}$ olsun. Her noktada $f_k \to 0$ olduğunu, ama dizinin $0$'a ölçüde yakınsamadığını ve hiçbir $L^p$ içinde de yakınsamadığını gösterin. @prop:lsp-modes içindeki 2. maddenin hangi koşulu bozulur?
:::

::: exercise exr:lsp-nearest-step {level=2}
$V_n \subseteq L^2(0, 1)$, her $(\frac{j - 1}{n}, \frac{j}{n})$ aralığında sabit olan fonksiyonların kümesi olsun. $f$ fonksiyonunun $V_n$ üzerindeki izdüşümünün (@thm:lsp-projection) her aralıkta $f$'nin ortalama değerini aldığını gösterin. $f(x) = x$ fonksiyonunun $V_n$'ye uzaklığını bulun.
:::

::: exercise exr:lsp-mollify-error {level=2}
$\varphi$, $\mathbb{R}$ üzerinde çift bir yumuşatıcı olsun ve $0 < \varepsilon \le \frac12$ olsun. $\lVert \mathbf{1}_{[0, 1]} * \varphi_\varepsilon - \mathbf{1}_{[0, 1]} \rVert_1 = 2 \varepsilon \int |y| \varphi(y) \, dy$ olduğunu gösterin.
:::

::: exercise exr:lsp-compute {level=2 compute=true}
$p = \frac32, 2, 3, 6$ için, elemanları normal dağılımlı $a, b \in \mathbb{R}^{10}$ vektörlerinden $10\,000$ çift çekin. $H = \frac{\lVert a b \rVert_1}{\lVert a \rVert_p \lVert b \rVert_q}$ ve $M = \frac{\lVert a + b \rVert_p}{\lVert a \rVert_p + \lVert b \rVert_p}$ oranlarının en büyük değerlerini bulun. Sonra $H = 1$ olan iki vektör ve $M = 1$ olan iki vektör bulun.
:::

::: exercise exr:lsp-lean {level=2 lean=true}
Mathlib ile Lean'de $f$ fonksiyonunun $L^p$ normu, değerleri $[0, \infty]$ içinde olan `eLpNorm f p μ` ile yazılır. Minkowski eşitsizliğini (@thm:lsp-minkowski) `1 ≤ p` için `eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ` biçiminde, `MeasureTheory.eLpNorm_add_le` ile ispatlayın.
:::

::: exercise exr:lsp-dominated-measure {level=3}
$1 \le p < \infty$ olsun, ölçüde $f_k \to f$ olsun ve $g \in L^p(\mu)$ için $|f_k| \le g$ olsun. $L^p$ içinde $f_k \to f$ olduğunu gösterin. Bir alt dizi üzerinde @prop:lsp-riesz-subsequence önermesini kullanın.
:::

::: exercise exr:lsp-clarkson {level=3}
$2 \le p < \infty$ olsun.

1. Gerçek $a$ ve $b$ için $|a + b|^p + |a - b|^p \le 2^{p - 1} (|a|^p + |b|^p)$ olduğunu gösterin. $(a + b, a - b)$ vektörünün $\ell^2$ normuyla karşılaştırın.
2. Buradan $\big\lVert \frac{f + g}{2} \big\rVert_p^p + \big\lVert \frac{f - g}{2} \big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big)$ sonucunu çıkarın.
3. $\lVert f \rVert_p = \lVert g \rVert_p = 1$ ve $\lVert f - g \rVert_p \ge \delta$ olsun. $\lVert \frac{f + g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$ olduğunu gösterin.
:::

::: exercise exr:lsp-riesz-dual {level=4}
$1 < p \le 2$ olsun, $q$ de $p$'nin eşleniği olsun ve $\Lambda$, $L^p[0, 1]$ üzerinde $|\Lambda f| \le C \lVert f \rVert_p$ koşulunu sağlayan doğrusal bir dönüşüm olsun. $\lVert g \rVert_q \le C$ koşulunu ve $\Lambda f = \int f g$ eşitliğini bütün $f \in L^p$ için sağlayan bir $g \in L^q[0, 1]$ bulunduğunu gösterin [@riesz1910].

1. $L^2 \subseteq L^p$ kapsamasını ve @prop:lsp-l2-functional önermesini kullanarak bir $g \in L^2$ bulun.
2. $\Lambda$'yı $f = |g|^{q - 1} \operatorname{sign}(g) \mathbf{1}_{\{|g| \le N\}}$ fonksiyonu üzerinde test edin.
3. Formülü sınırlı fonksiyonlardan bütün $L^p$ uzayına genişletin.
:::

::: exercise exr:lsp-kr-converse {level=4}
$1 \le p < \infty$ olsun ve $\mathcal{F} \subseteq L^p(\mathbb{R}^n)$ tümüyle sınırlı olsun. $\mathcal{F}$ kümesinin @thm:lsp-kolmogorov-riesz teoremindeki üç özelliğe sahip olduğunu ispatlayın. Sonlu bir $\delta$-ağı kullanın ve bu ağın her noktası için @prop:lsp-translation önermesini ve baskın yakınsaklığı uygulayın [@hancheolsen2010].
:::
