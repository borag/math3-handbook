---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/05-littlewood-paley/exercises.md
source_hash: "0c58996f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hlp-three-frequencies {level=1}
$\mathbb{T}$ üzerinde, frekansları $1$, $3$ ve $8$ olan $f(x) = \cos 2\pi x + \cos 6\pi x + \cos 16\pi x$ olsun. $j \ge 0$ için bütün $\Delta_j f$ parçalarını ve $\sum_j |\Delta_j f|^2$ fonksiyonunu bulun.
:::

::: exercise exr:hlp-low-symbol {level=1}
$\xi \ne 0$ üzerinde $\sum_{j < 3} \Delta_j$'nin sembolünü bulun. Nerede $1$, nerede $0$'dır?
:::

::: exercise exr:hlp-khinchin-two {level=1}
$r_i r_j$'nin integrallerinden, $p = 2$ için $A_2 = B_2 = 1$ ile @eq:hlp-khinchin eşitsizliğini ispatlayın.
:::

::: exercise exr:hlp-dilation {level=1}
$f \in L^p(\mathbb{R}^n)$ ve $f_2(x) = f(2x)$ olsun. $f$'nin parçalarından $f_2$'nin parçalarını ve $Sf$'den $S f_2$'yi bulun.
:::

::: exercise exr:hlp-fourth-moment {level=2}
$a_1, \dots, a_N$ gerçek, $F = \sum_j a_j r_j$ ve $\sigma^2 = \sum_j a_j^2$ olsun. @eq:hlp-fourth-moment eşitliğini ispatlayın. $p = 2$ ve $p = 4$ için olan normlardan $\lVert F \rVert_1 \ge \frac{\sigma}{\sqrt3}$ sonucunu çıkarın.
:::

::: exercise exr:hlp-marcinkiewicz-zygmund {level=2}
@prop:hlp-marcinkiewicz-zygmund önermesini ispatlayın.
:::

::: exercise exr:hlp-dual-square {level=2}
$1 < p < \infty$ olsun ve yalnızca bütün $f \in L^p(\mathbb{R}^n)$ için $\lVert Sf \rVert_p \le K \lVert f \rVert_p$ olduğunu bildiğimizi varsayalım. Bütün $f \in L^2 \cap L^{p'}$ için $\lVert f \rVert_{p'} \le 3K \lVert Sf \rVert_{p'}$ olduğunu ispatlayın.
:::

::: exercise exr:hlp-gradient {level=2}
$1 \le p \le \infty$ olsun ve $f \in L^p(\mathbb{R}^n)$'nin frekansları $|\xi| \le R$'de olsun. $\lVert \nabla f \rVert_p \le C R \lVert f \rVert_p$ olduğunu ispatlayın. $\Delta_j f$ için öteki yöndeki $\lVert \Delta_j f \rVert_p \le C 2^{-j} \lVert \nabla \Delta_j f \rVert_p$ eşitsizliğini ispatlayın.
:::

::: exercise exr:hlp-sobolev-sup {level=2}
$s > \frac n2$ ve $f \in H^s(\mathbb{R}^n)$ olsun. Parçalarla $\lVert f \rVert_\infty \le C \lVert f \rVert_{H^s}$ olduğunu ispatlayın.
:::

::: exercise exr:hlp-fs-small-p {level=3}
@eq:hlp-fs-weak eşitsizliğini, sonra @thm:hlp-fefferman-stein teoreminin $1 < p < r$ durumunu ispatlayın.
:::

::: exercise exr:hlp-fs-one {level=3}
@ex:hlp-many-intervals örneğindeki $f_j$ fonksiyonları için bütün $x \in [0, 1)$'de $\sum_{j=1}^N Mf_j(x) \ge \frac12 \log N$ olduğunu ispatlayın. @eq:hlp-fefferman-stein eşitsizliğinin $r = 1$ ve her $p$ için geçersiz olduğu sonucunu çıkarın.
:::

::: exercise exr:hlp-sharp-endpoint {level=3}
$f$, $\mathbb{R}$ üzerinde $\hat f(1) \ne 0$ olan bir Schwartz fonksiyonu olsun. $D_0 f \notin L^1(\mathbb{R})$ olduğunu gösterin. Demek ki @thm:hlp-sharp teoreminin üst sınırı $p = 1$ için geçersizdir. Tek başına $D_0$ operatörü için bir zayıf sınırın bulunduğunu gösterin.
:::

::: exercise exr:hlp-weierstrass {level=3}
$0 < \gamma < 1$ ve $W(x) = \sum_{j \ge 1} 2^{-j\gamma} \cos(2\pi 2^j x)$ olsun. $W \in C^{0,\gamma}$ olduğunu ve her $\beta > \gamma$ için $W \notin C^{0,\beta}$ olduğunu ispatlayın. @thm:fwrk-nowhere buna ne ekler?
:::

::: exercise exr:hlp-riesz-products {level=3}
$(k_j)$ bir boşluklu dizi ve $\sum_j |a_j|^2 < \infty$ olsun ve $\sum_j a_j e_{k_j}$'nin $f$ toplamı sınırlı olsun. $\sum_j |a_j| < \infty$ olduğunu ispatlayın. Önce oranı büyük olan bir dizi için, $f$'nin, $|\varepsilon_j| = 1$ olan $\prod_j \big( 1 + \operatorname{Re}(\varepsilon_j e_{k_j}) \big)$ çarpımlarına karşı integralini alın.
:::

::: exercise exr:hlp-best-constant {level=4 source=haagerup1981}
@eq:hlp-khinchin içinde $p = 1$ için $A_1 = \frac{1}{\sqrt2}$'nin, gerçek ve karmaşık katsayılar için, en iyi sabit olduğunu ispatlayın. $\varepsilon \in \{1, -1\}^N$ ve $\varphi(\varepsilon) = |\sum_j a_j \varepsilon_j|$ olsun ve $\varepsilon^i$, $\varepsilon$'un numarası $i$ olan işareti değiştirilmiş biçimi olsun. Önce $\sum_i \varphi(\varepsilon^i) \ge (N - 2) \varphi(\varepsilon)$ olduğunu gösterin.
:::

::: exercise exr:hlp-arbitrary-intervals {level=4 source=rubiodefrancia1985}
$j \in \mathbb{Z}$ için $I_j = [j, j + 1)$ olsun.

1. @eq:hlp-rubio eşitsizliğini bu aralıklar ve $2 \le p < \infty$ için ispatlayın.
2. @eq:hlp-rubio eşitsizliğinin bu aralıklar ve $1 < p < 2$ için geçersiz olduğunu gösterin.
:::

::: exercise exr:hlp-compute {level=2 compute=true}
@alg:hlp-pieces ve @alg:hlp-exponent ile $|\sin \pi x|^{3/4}$, $|\sin \pi x|^{3/2}$ ve $\sum_{j=1}^{15} 2^{-j/4} \cos(2\pi 2^j x)$ fonksiyonlarının üslerini, uydurmanın standart hatasıyla birlikte hesaplayın. Üs, üçünden hangisi için Hölder sınıfından daha çok şey söyler?
:::

::: exercise exr:hlp-lean {level=2 lean=true}
$S(u)$, $a_j$ rasyonel sayılarının bir listesi için, $(u \pm a_1 \pm \dots \pm a_N)^4$'ün bütün $2^N$ işaret seçimi üzerinden toplamı olsun. Liste üzerinde tümevarımla şunu Lean'de ispatlayın:
$$ S(u) = 2^N \Big( u^4 + 6 u^2 \sigma^2 + 3 \sigma^4 - 2 \sum_{j=1}^N a_j^4 \Big) , \qquad \sigma^2 = \sum_{j=1}^N a_j^2 . $$
$u = 0$ için bu, @eq:hlp-fourth-moment eşitliğidir. Tümevarım neden bütün $u$'ları gerektirir?
:::

::: lean exr:hlp-lean
:::

## Konuşalım

- Bazı $D_j f$ parçalarının işaretlerini değiştirirsek @thm:hlp-sharp teoremindeki kare fonksiyonunun neden değişmediğini ve bunun $f$'nin normu hakkında neden bir şey söylediğini bir arkadaşınıza açıklayın.
- Tartışın: bu bölümün hangi ispatları $\ell^2$ Hilbert uzayını özünden kullanır, hangileri $\ell^r$ ile de işlerdi?
- Proje: kısa bir ses kaydedin, parçalarını hesaplayın ve her birini dinleyin.
