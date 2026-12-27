---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/07-bmo/exercises.md
source_hash: "fa7c5604"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hbm-half-space {level=1}
$f$, $\mathbb{R}^n$'de $\{x_1 > 0\}$ yarı uzayının gösterge fonksiyonu olsun. $\theta$, $Q$'nun yarı uzaydaki payı olmak üzere, $Q$ üzerindeki ortalama salınımın $2 \theta (1 - \theta)$ olduğunu gösterin. $\lVert f \rVert_{\mathrm{BMO}}$'yu bulun.
:::

::: exercise exr:hbm-dilation {level=1}
$f \in \mathrm{BMO}(\mathbb{R}^n)$, $r > 0$ ve $g(x) = f(rx)$ olsun. $\lVert g \rVert_{\mathrm{BMO}} = \lVert f \rVert_{\mathrm{BMO}}$ olduğunu ispatlayın. $L^p$'deki karşılık gelen ifade nedir?
:::

::: exercise exr:hbm-linear {level=1}
$f(x) = x$'in her aralık üzerindeki ortalama salınımını hesaplayın. $f \in \mathrm{BMO}(\mathbb{R})$ midir?
:::

::: exercise exr:hbm-bounded {level=1}
$f$ gerçek ve $a \le f \le b$ olsun. $\lVert f \rVert_{\mathrm{BMO}} \le \frac{b - a}{2}$ olduğunu ispatlayın. Demek ki $\lVert f \rVert_{\mathrm{BMO}} \le \lVert f \rVert_\infty$'dur. Doğru üzerinde $f = \operatorname{sgn}$ için eşitliğin sağlandığını gösterin.
:::

::: exercise exr:hbm-absolute {level=2}
$\lVert \, |f| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}}$ olduğunu ispatlayın. Doğru üzerinde $|f| \in \mathrm{BMO}$ ve $f \notin \mathrm{BMO}$ olan bir gerçek $f$ fonksiyonu bulun.
:::

::: exercise exr:hbm-max {level=2}
$f$ ve $g$, BMO'da gerçek fonksiyonlar olsun. $\lVert \max(f, g) \rVert_{\mathrm{BMO}} \le \frac32 \big( \lVert f \rVert_{\mathrm{BMO}} + \lVert g \rVert_{\mathrm{BMO}} \big)$ olduğunu ispatlayın.
:::

::: exercise exr:hbm-drift {level=2}
$Q \subseteq R$ herhangi iki küp ve $f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun. Şunu ispatlayın:
$$ |f_Q - f_R| \le 2^n \Big( 1 + \log_2 \frac{\ell(R)}{\ell(Q)} \Big) \lVert f \rVert_{\mathrm{BMO}} . $$
$\log |x|$ ile, $\ell(R) / \ell(Q)$'ya göre büyümenin daha yavaş olamayacağını gösterin.
:::

::: exercise exr:hbm-complete {level=2}
@prop:hbm-complete önermesini ispatlayın.
:::

::: exercise exr:hbm-growth {level=2}
$f \in \mathrm{BMO}(\mathbb{R}^n)$ ve $s > 2$ olsun. Şunu ispatlayın:
$$ \int_{\mathbb{R}^n} \frac{|f(x)|}{(1 + |x|)^n \, (\log (2 + |x|))^s} \, dx < \infty . $$
$s = 2$'nin yetmediğini gösterin. $a > 0$ için $|x|^a$'nın BMO'da olmadığı sonucunu çıkarın.
:::

::: exercise exr:hbm-polynomial {level=3}
$P$, bir değişkenli, karmaşık katsayılı ve derecesi $d \ge 1$ olan bir polinom olsun. $\log |P|$'nin $\mathrm{BMO}(\mathbb{R})$'de olduğunu ve şunu sağladığını ispatlayın:
$$ \lVert \log |P| \, \rVert_{\mathrm{BMO}} \le d \, \Big( 2 \lVert \log |x| \, \rVert_{\mathrm{BMO}} + \tfrac14 \log 2 \Big) . $$
Demek ki sınır yalnızca dereceye bağlıdır, katsayılara bağlı değildir.
:::

::: exercise exr:hbm-distance {level=3}
1. $f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun ve $c > 0$ olmak üzere $e^{c|f|}$ bir küp üzerinde integrallenebilir olmasın. Her $g \in L^\infty(\mathbb{R}^n)$ için $\lVert f - g \rVert_{\mathrm{BMO}} \ge \frac{1}{2^n e \, c}$ olduğunu ispatlayın.
2. $f = \log |x|$ ise $e^{c|f|}$ hangi $c > 0$ için her küp üzerinde integrallenebilirdir? 1\. madde bu fonksiyon için ne söyler?
:::

::: exercise exr:hbm-dyadic {level=3}
1. $f = 1_{\{x > 0\}} \log x$ için $\lVert f \rVert_{\mathrm{BMO}_d} \le \lVert \log |x| \, \rVert_{\mathrm{BMO}}$ olduğunu gösterin. Demek ki dyadik yarı normlu uzay BMO'dan büyüktür.
2. $\lVert f \rVert_\tau$, @lem:hmx-shifted-grids lemmasındaki kaydırılmış $\mathcal{D}^\tau$ ızgarasının küpleri üzerindeki yarı norm olsun. $\tau$, $\{0, \frac13\}^n$'yi dolaşmak üzere, $\lVert f \rVert_{\mathrm{BMO}} \le 2 \cdot 6^n \max_\tau \lVert f \rVert_\tau$ olduğunu ispatlayın.
:::

::: exercise exr:hbm-commutator-converse {level=3}
@prop:hbm-commutator-converse önermesini ispatlayın. $I$, merkezi $0$ ve uzunluğu $\ell$ olan bir aralık olsun ve $Sf = b \, Hf - H(bf)$ olsun. Önce @eq:hbm-commutator-x ile, hemen her $x \in I$ için şunu gösterin:
$$ \frac{\ell}{\pi} \, (b(x) - b_I) = x \cdot S(1_I)(x) - S(y 1_I)(x) . $$ {#eq:hbm-converse}
:::

::: exercise exr:hbm-maximal {level=3}
$f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun ve bir $x_0$ noktası için $Mf(x_0) < \infty$ olsun; burada $M$, $x$ merkezli yuvarlar üzerindeki maksimal fonksiyondur. $Mf \in \mathrm{BMO}$ olduğunu ve yalnızca $n$'ye bağlı bir $C$ ile $\lVert Mf \rVert_{\mathrm{BMO}} \le C \lVert f \rVert_{\mathrm{BMO}}$ olduğunu ispatlayın. Bir $Q$ küpündeki $x$ için, yarıçapı en çok $\ell(Q)$ olan yuvarları ve daha büyük yuvarları ayrı ayrı ele alın.
:::

::: exercise exr:hbm-compact-converse {level=4 source=uchiyama1978}
$b \in \mathrm{BMO}(\mathbb{R})$ olsun ve $[b, H]$, $L^2(\mathbb{R})$ üzerinde kompakt bir operatör olsun. $I_k$'ler, $|I_k| \to 0$ olan ya da $|I_k| \to \infty$ olan ya da uzunlukları sabit tutulan bir $[a, a'] \subset (0, \infty)$ aralığında bulunup merkezleri $\infty$'a ya da $-\infty$'a giden aralıklar olsun. $b$'nin $I_k$ üzerindeki ortalama salınımının $0$'a yakınsadığını ispatlayın.
:::

::: exercise exr:hbm-small-cubes {level=4 source=sarason1975}
$f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun ve $\eta(a)$, $f$'nin $\ell(Q) \le a$ olan bütün $Q$ küpleri üzerindeki ortalama salınımlarının supremumu olsun. Ancak ve ancak $f$, BMO'daki düzgün sürekli fonksiyonların BMO'da limitiyse $a \to 0$ iken $\eta(a) \to 0$ olduğunu ispatlayın. $f$'nin bir yumuşatıcıyla evrişimini alın.
:::

::: exercise exr:hbm-compute-levels {level=2 compute=true}
$[0, 1)$'in $64$ eşit aralığının her birine rastgele bir $1$ ya da $-1$ değeri verin ve $f$, periyodu $1$ olan bu fonksiyon olsun. $2^{16}$ nokta üzerinde $Hf$ Hilbert dönüşümünü hesaplayın. Dyadik yarı normunu ve $\alpha = 1, 2, 3, 4$ için $[0, 1)$'in $|Hf| > \alpha$ olan payını bulun. Payları @eq:hbm-john-nirenberg ile karşılaştırın. Ne kadar hızlı azalırlar ve neden?
:::

::: exercise exr:hbm-lean {level=2 lean=true}
$\mu$ sonlu bir ölçü, $f$ ortalaması $m$ olan gerçek ve integrallenebilir bir fonksiyon ve $c$ bir gerçek sayı olsun. $\int |f - m| \, d\mu \le 2 \int |f - c| \, d\mu$ olduğunu Lean'de ispatlayın. $\mu \ne 0$ gerekli midir?
:::

::: lean exr:hbm-lean
:::

## Konuşalım

- Değerleri $1$ ile $10^{100}$ arasında olan bir fonksiyonun logaritmasının BMO'daki yarı normunun neden küçük olabildiğini ve bunun düzey kümeleri hakkında ne söylediğini bir arkadaşınıza açıklayın.
- Tartışın: bu bölümün hangi ispatları bir fonksiyonu bir küpün yakınındaki bir parça ile ondan uzaktaki bir parçaya ayırır? Her birinde sabiti ne götürür?
- Proje: gri bir resmi bir sayı tablosu olarak alın ve $\mathcal{D}(Q)$'nun ortalama salınımı en büyük olan karelerini işaretleyin. Bu karelerde ne görüyorsunuz?
