---
title: "Küçük yuvarlar ve çemberler"
source: content/G8-riemannian-geometry/04-curvature/05-rcur-small.md
source_hash: "dc711291"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Normal koordinatlarda metrik

$x$, $p$'deki normal koordinatlar olsun (@prop:rgeo-normal-coordinates). Bunlar, her $t \mapsto tx$ doğrusunun bir jeodezik ve $g_{ij}(0) = \delta_{ij}$ olduğu koordinatlardır.

::: theorem thm:rcur-normal-expansion (Metriğin açılımı)
$p$'deki normal koordinatlarda, $p$'deki $R_{ijkl}$ ve $\operatorname{Ric}_{kl}$ ile,
$$ g_{ij}(x) = \delta_{ij} - \tfrac{1}{3} R_{iklj} \, x^k x^l + O(|x|^3) , \qquad \sqrt{\det g(x)} = 1 - \tfrac{1}{6} \operatorname{Ric}_{kl} \, x^k x^l + O(|x|^3) . $$ {#eq:rcur-normal}
:::

::: proof
*Bir ilk özdeşlik.* $t \mapsto tx$ doğrusu bir jeodeziktir, dolayısıyla $\Gamma^k_{ij}(tx) \, x^i x^j = 0$'dır. İndis indirildiğinde bu şudur:
$$ \big( \partial_j g_{ik} - \tfrac{1}{2} \, \partial_i g_{jk} \big)(tx) \, x^j x^k = 0 . $$ {#eq:rcur-line}
Bunun $x^i$ ile çarpımı $\frac{1}{2} \frac{d}{dt} \big( g_{jk}(tx) x^j x^k \big) = 0$'dır. Dolayısıyla her $y$ için $g_{jk}(y) y^j y^k = |y|^2$'dir. Bunun $y^i$'ye göre türevini alın ve $y = tx$ koyun: o zaman $t \, \partial_i g_{jk}(tx) \, x^j x^k = 2 \big( x^i - g_{ik}(tx) x^k \big)$'dir. $h_i(t) = g_{ik}(tx) x^k - x^i$ olsun. @eq:rcur-line gereğince $h_i'(t) = \partial_j g_{ik}(tx) \, x^j x^k$ türevi, $\partial_i g_{jk}(tx) x^j x^k$'nin yarısıdır. Dolayısıyla $t h_i' = -h_i$'dir ve $t h_i(t)$ sabittir. $t = 0$'da $0$'dır. Demek ki $h_i = 0$'dır ve
$$ g_{ik}(x) \, x^k = x^i \qquad \text{her küçük vektör için: } x . $$ {#eq:rcur-radial}

*Taylor katsayıları.* $0$'daki birinci ve ikinci türevler için $g_{ij,k}$ ve $g_{ij,kl}$ yazın. @eq:rcur-radial eşitliğinin $2$\. mertebeden kısmı, her $x$ için $g_{ik,l} \, x^k x^l = 0$'dır. Dolayısıyla $g_{ik,l}$, $k, l$'ye göre çarpık simetrik ve $i, k$'ye göre simetriktir. O zaman $0$'dır: her türden üç yer değiştirme $-1$ işaretiyle başlangıca döner. $3$\. mertebeden kısım, her $x$ için $g_{ij,kl} \, x^j x^k x^l = 0$'dır. $j, k, l$'nin permütasyonları üzerinden toplam $0$'dır, dolayısıyla
$$ g_{ij,kl} + g_{ik,lj} + g_{il,jk} = 0 . $$ {#eq:rcur-cyclic}

*Kuadratik kısım.* $x$'i ve $i, j$'yi sabit tutun ve $x^k$ ile alınan bir toplam için $x$ indisi yazın, örneğin $g_{ij,xx} = g_{ij,kl} x^k x^l$. $a = g_{ij,xx}$ olsun. Son üç indisten ikisi $x$'e eşit alındığında @eq:rcur-cyclic gereğince $a = -2 g_{ix,jx}$'tir. $i$ ile $j$'nin yerini değiştirirsek $a = -2 g_{jx,ix}$ elde ederiz. Birinci indis $x$ alındığında @eq:rcur-cyclic gereğince $g_{xi,jx} + g_{xj,xi} + g_{xx,ij} = 0$'dır, dolayısıyla $g_{xx,ij} = a$'dır. $0$'da birinci türevler sıfırdır, dolayısıyla @eq:rcur-chart şunu verir:
$$ R_{ixxj} = \tfrac{1}{2} \big( g_{xj,ix} + g_{ix,xj} - g_{xx,ij} - g_{ij,xx} \big) = \tfrac{1}{2} \big( {-\tfrac{a}{2}} - \tfrac{a}{2} - a - a \big) = -\tfrac{3}{2} \, a . $$
Demek ki $g_{ij}$'nin kuadratik kısmı $\frac{1}{2} a = -\frac{1}{3} R_{iklj} x^k x^l$'dir. $g$ pürüzsüz olduğundan Taylor formülündeki kalan $O(|x|^3)$'tür.

*Determinant.* Küçük bir $A$ matrisi için $\sqrt{\det(1 + A)} = 1 + \frac{1}{2} \operatorname{tr} A + O(|A|^2)$'dir. Burada $\operatorname{tr} A = -\frac{1}{3} \sum_i R_{ikli} x^k x^l + O(|x|^3)$ ve $\sum_i R_{ikli} = \operatorname{Ric}_{kl}$'dir.
:::

Demek ki $p$'deki $R$, metriğin normal koordinatlardaki bütün ikinci türevlerini verir ve başka hiçbir sayı kalmaz. Bir $v$ birim vektörünün yönünde, $t$ uzaklığındaki hacim yoğunluğu $1 - \frac{1}{6} \operatorname{Ric}(v, v) t^2 + O(t^3)$'tür.

## Hacim ve uzunluk

$\omega_n$, $\mathbb{R}^n$'nin birim yuvarının hacmi olsun ve $B_r(p)$, $p$ çevresinde $r$ yarıçaplı yuvar olsun. Küçük $r$ için bu yuvar, normal koordinatlarda $\{ |x| < r \}$'nin görüntüsüdür (@thm:rgeo-locally-shortest).

::: corollary cor:rcur-small-balls (Küçük yuvarlar ve çemberler)
1. $r \to 0$ iken
$$ \frac{\mathrm{vol}(B_r(p))}{\omega_n r^n} = 1 - \frac{\operatorname{scal}(p)}{6(n+2)} \, r^2 + O(r^4) . $$ {#eq:rcur-ball}
2. $u, v$, $T_pM$'de ortonormal olsun. $c_r(\theta) = \exp_p(r \cos\theta \, u + r \sin\theta \, v)$, $0 \le \theta \le 2\pi$ eğrisinin uzunluğu şudur:
$$ L(c_r) = 2\pi r \Big( 1 - \frac{K(u, v)}{6} \, r^2 + O(r^3) \Big) . $$ {#eq:rcur-circle}
:::

::: proof
1 için $\sqrt{\det g}$'nin $\{ |x| < r \}$ üzerinde integralini alın. $k \ne l$ için $x^k x^l$'nin integrali $0$'dır. $k = l$ için $\frac{1}{n} \int |x|^2 dx = \frac{\omega_n}{n+2} r^{n+2}$'dir. Dolayısıyla kuadratik terim $-\frac{1}{6} \operatorname{scal}(p) \frac{\omega_n}{n+2} r^{n+2}$ verir. $3$\. mertebeden Taylor terimleri tek fonksiyonlardır ve integralleri $0$'dır. Kalan $O(|x|^4)$'tür.

2 için, $p$'de $\partial_1 = u$ ve $\partial_2 = v$ olan koordinatlar alın. $x = c_r(\theta)$'da hız vektörü, $\tau = -\sin\theta \, u + \cos\theta \, v$ ile $r\tau$'dur ve $\xi = \cos\theta \, u + \sin\theta \, v$ ile $x = r\xi$'dir. @eq:rcur-normal gereğince uzunluğunun karesi $r^2 \big( 1 - \frac{1}{3} R(\tau, \xi, \xi, \tau) r^2 + O(r^3) \big)$'tür. $\tau, \xi$ çifti $u, v$'nin düzleminde ortonormaldir, dolayısıyla $R(\tau, \xi, \xi, \tau) = K(u, v)$'dir. Karekök alın ve integralini hesaplayın.
:::

::: example ex:rcur-balls (Üç model uzaydaki yuvarlar)
$S^3$'te $r$ yarıçaplı yuvarın hacmi @eq:rmet-warped-volume gereğince $4\pi \int_0^r \sin^2 s \, ds = 2\pi (r - \sin r \cos r)$'dir. Bunun $\frac{4\pi}{3} r^3$'e oranı $\frac{3(r - \sin r \cos r)}{2r^3}$'tür. $\operatorname{scal} = 6$ ve $n = 3$ ile formül $1 - \frac{r^2}{5}$ öngörür. $r = \frac{1}{2}$ için oran $0.951174$, öngörü $0.95$'tir. $r = 1$ için bunlar $0.818027$ ve $0.8$'dir. $\mathbb{H}^3$'te oranlar $1.051207$ ve $1.220145$, öngörüler $1.05$ ve $1.2$'dir (@fig:rcur-small-balls).
:::

::: figure fig:rcur-small-balls {fig=g8-rcur-small-balls width=1.0}
(a) $\mathbb{H}^3$, $\mathbb{R}^3$ ve $S^3$ için, $r$ yarıçaplı bir yuvarın hacminin $\mathbb{R}^3$'teki hacme oranı. Kesikli paraboller $1 + \frac{r^2}{5}$ ve $1 - \frac{r^2}{5}$'tir. (b) Oran ile parabol arasındaki farkın $r^4$'e bölünmüş hâli. İki uzayda da limiti $\frac{2}{105}$'tir, dolayısıyla hata $4$\. mertebedendir.
:::

Tersine, küçük çemberlerin uzunlukları bütün kesit eğriliklerini ve @prop:rcur-sectional-determines gereğince $R$ tensörünün tamamını verir.

::: check chk:rcur-small
1. $K = -1$ olan bir yüzey üzerinde küçük bir diskin yarıçapı $0.1$'dir. Sınırı $0.2\pi$'den uzun mu, kısa mıdır ve yaklaşık ne kadar?
2. $S^2 \times \mathbb{H}^2$ manifoldu için $\operatorname{scal} = 0$'dır. @cor:rcur-small-balls bunun küçük yuvarları hakkında ne söyler?
3. @eq:rcur-normal formüllerini, sabit eğriliği $k$ olan bir metrik için yazın.
:::
