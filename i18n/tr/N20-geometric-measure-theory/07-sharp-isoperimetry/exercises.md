---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/exercises.md
source_hash: "64534ee0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün kümeler ölçülebilirdir ve $n \ge 2$'dir. $\kappa_n = n \omega_n^{1/n}$, @eq:isop-inequality içindeki sabit olsun.

::: exercise exr:isop-rectangle {level=1}
Kenarları $a$ ve $b$ olan bir dikdörtgen için $4\pi A / L^2$ sayısını bulun. $b \to 0$ için ne olur?
:::

::: exercise exr:isop-best-rectangle {level=1}
Çevre uzunluğu $L$ olan dikdörtgenlerden hangisinin alanı en büyüktür? Bunu ortalamalar eşitsizliğiyle ispatlayın.
:::

::: exercise exr:isop-parallelogram {level=1}
Bir paralelkenarın köşeleri $(0, 0)$, $(b, 0)$, $(b + sh, h)$ ve $(sh, h)$'dir. Onu $x$ ekseninin yönünde simetrikleştirin. Çevre uzunluklarını karşılaştırın.
:::

::: exercise exr:isop-segments {level=1}
$p, q \in \mathbb{R}^2$ olsun; $A$ ve $B$ de $0$'dan $p$'ye ve $0$'dan $q$'ya giden doğru parçaları olsun. $A + B$ nedir ve alanı nedir? @thm:isop-brunn-minkowski ile karşılaştırın.
:::

::: exercise exr:isop-wirtinger {level=2}
Kapalı bir $C^1$ eğrisi $(x(\theta), y(\theta))$ için periyot $2\pi$, hız $1$ ve $\int_0^{2\pi} x \, d\theta = 0$'dır. $\mathcal{A} = \int_0^{2\pi} x y' \, d\theta$ olsun. @thm:fwrk-wirtinger yardımıyla şunu gösterin:
$$ 2\pi - 2\mathcal{A} = \int_0^{2\pi} (x'^2 - x^2) \, d\theta + \int_0^{2\pi} (y' - x)^2 \, d\theta \ge 0 . $$
Buradan basit kapalı eğriler için $4\pi A \le L^2$ sonucunu çıkarın ve eşitliğin sağlandığı eğrileri bulun.
:::

::: exercise exr:isop-constants {level=2}
@prop:esm-isoperimetric içinde $\frac{1}{2\sqrt n}$ sabiti vardır; bu sabit $\frac{1}{\kappa_n}$'nin yerindedir. $\frac{\kappa_n}{2 \sqrt n}$ oranını $n = 2$ ve $n = 3$ için hesaplayın ve $n \to \infty$ için limitini bulun.
:::

::: exercise exr:isop-concave {level=2}
$K \subset \mathbb{R}^n$ kompakt ve dışbükey olsun; $v(t)$ de $K \cap \{x_n = t\}$ kümesinin $(n-1)$ boyutlu hacmi olsun. $v^{1/(n-1)}$'in, kesitin boş olmadığı aralık üzerinde içbükey olduğunu gösterin.
:::

::: exercise exr:isop-box {level=2}
Kenarları $a_1, \dots, a_n$ olan bir $E$ kutusunun $P(E) \ge 2n |E|^{(n-1)/n}$ eşitsizliğini sağladığını gösterin. Eşitlik ne zaman vardır? Bu neden @thm:isop-inequality ile uyumludur?
:::

::: exercise exr:isop-extremal {level=2}
$u \in BV(\mathbb{R}^n)$ için $u \ne 0$ olsun ve @eq:isop-sobolev içinde eşitlik sağlansın. Bir $c$ sayısı ve bir $B$ yuvarı için hemen her yerde $u = c \, 1_B$ olduğunu gösterin.
:::

::: exercise exr:isop-lp {level=2}
$1 \le p < \infty$ olsun; $u$ ve $v$ de @def:isop-rearrangement içindeki gibi fonksiyonlar olsun. $\lVert u^* \rVert_p = \lVert u \rVert_p$ ve $\lVert u^* - v^* \rVert_p \le \lVert u - v \rVert_p$ olduğunu gösterin.
:::

::: exercise exr:isop-product {level=2}
$u, v \ge 0$, @def:isop-rearrangement içindeki gibi fonksiyonlar olsun. $\int uv \le \int u^* v^*$ olduğunu gösterin.
:::

::: exercise exr:isop-rope {level=2}
$L$ uzunluğunda bir ip bir çayırın üzerinde duruyor ve iki ucu da düz bir kıyıda. İp ve kıyı bir bölgeyi çevreliyor. Bu bölgenin alanının en çok $\frac{L^2}{2\pi}$ olduğunu gösterin ve en iyi bölgeyi bulun.
:::

::: exercise exr:isop-random {level=2 compute=true}
Kısım 7.9'daki L biçimli çokgeni alın. $4\pi A / L^2$ oranını, $10$ simetrizasyondan sonra, $1$ ile $5$ arasındaki tohum değerleri için hesaplayın. Sonra yalnızca iki eksenin yönlerini kullanın. Ne olur?
:::

::: exercise exr:isop-wulff-max {level=2}
$n = 2$ ve $f(\nu) = \max(|\nu_1|, |\nu_2|)$ olsun. $W$'yi ve $P_f(W)$'yi bulun ve bunları $P_f$'nin birim diskteki ve kenarları eksenlere paralel olan bir karedeki değeriyle karşılaştırın.
:::

::: exercise exr:isop-half-space {level=3}
$H = \{x_n > 0\}$ olsun ve $E \subset H$ için $|E| < \infty$ olsun. $P(E; H) \ge 2^{-1/n} \kappa_n |E|^{(n-1)/n}$ olduğunu ve bir yarım yuvar için eşitliğin sağlandığını gösterin. Önce $P(F) \le 2 P(E; H)$ olduğunu gösterin; burada $F$, $E$ ile ayna görüntüsünün birleşimidir.
:::

::: exercise exr:isop-double-bubble {level=3}
Düzlemde $C^2$ sınıfından üç yay $p$'den $q$'ya gider ve iki bölgeyi çevreler. $\Gamma_3$ yayı bu bölgelerin arasındaki duvardır. Her iki alanı birinci mertebede koruyan bütün $X \in C_c^1(\mathbb{R}^2; \mathbb{R}^2)$ alanları için toplam uzunluğun türevinin $0$ olduğunu varsayın. Her yayın eğriliğinin sabit olduğunu, yayların $120°$'lik açılarla buluştuğunu ve @eq:isop-bubble-radii eşitliğinin sağlandığını gösterin.
:::

::: exercise exr:isop-lean {level=3 lean=true}
$a_1, \dots, a_n \ge 0$ ve $n \ge 1$ olsun. $n \big( \prod_i a_i \big)^{1/n} \le \sum_i a_i$ olduğunu gösterin. Bu, Kısım 7.3'teki $\operatorname{div} T \ge n (\det DT)^{1/n}$ adımıdır. Bunu Lean'de Mathlib ile ispatlayın.
:::

::: exercise exr:isop-fuglede {level=4 source=fuglede1989}
$E = \{ \rho (\cos \theta, \sin \theta) : 0 \le \rho < 1 + u(\theta) \}$ olsun; burada $2\pi$ periyotlu $u \in C^1(\mathbb{R})$ fonksiyonu $|u| \le \frac1{10}$ ve $|u'| \le \frac1{10}$ koşullarını sağlasın. $|E| = \pi$ olsun, $E$'nin kütle merkezi $0$ olsun ve $D$ birim disk olsun. Şunu gösterin:
$$ P(E) - 2\pi \ge \frac14 \int_0^{2\pi} u'^2 \, d\theta \qquad \text{ve} \qquad |E \Delta D|^2 \le 8 \, (P(E) - 2\pi) . $$
:::

## Konuşalım

1. Bal peteklerinde, sabun zarlarında ve bitki hücrelerinde $120°$'ye yakın açılar vardır. Birinci varyasyon bunun hangi kısmını açıklar, hangi kısmını açıklamaz?
2. Bölümde bir dönüşümle yapılan bir ispat ve kümelerin toplamlarıyla yapılan bir ispat var. Her biri neye ihtiyaç duyar ve hangisi eşitlik hakkında daha çok şey söyler?
3. Bir ülke kısa bir sınır ve büyük bir alan istiyor. Gerçek sınırlar neden çemberlerden uzaktır?

Proje: iki tel çerçeveyi sabunlu suya daldırın ve zarların fotoğraflarını çekin. Zarların buluştuğu yerlerdeki açıları ölçün. Bunları @exr:isop-double-bubble ile karşılaştırın.
