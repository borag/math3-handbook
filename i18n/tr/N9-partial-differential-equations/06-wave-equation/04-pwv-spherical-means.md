---
title: "Küresel ortalamalar"
source: content/N9-partial-differential-equations/06-wave-equation/04-pwv-spherical-means.md
source_hash: "ad9fae18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzaydan bir doğruya

$n \ge 2$ için $\partial_t^2 - \Delta$ operatörü, @eq:pwv-factors içindeki gibi iki taşıma operatörünün çarpımı değildir. Poisson'un düşüncesi, çözüme bir $x$ noktasından bakmak ve yönleri unutmaktır. $u(\cdot, t)$'nin, $x$ etrafındaki $r$ yarıçaplı küre üzerindeki [[spherical-mean|küresel ortalamasını]] alırız:
$$ M_u(x, r, t) = \frac{1}{n\omega_n} \int_{S^{n-1}} u(x + rz, t) \, d\sigma(z) . $$ {#eq:pwv-mean}
$r > 0$ için bu, $u(\cdot, t)$ fonksiyonu için @def:plp-spherical-mean tanımıdır. İntegral bütün gerçek $r$'ler için anlamlıdır. $r$'ye göre çift fonksiyondur, çünkü $\sigma$, $z \mapsto -z$ altında değişmez. $r = 0$ için $u(x, t)$'dir. Demek ki küçük $r$ için ortalamayı bilirsek $x$'teki çözümü biliriz (@fig:pwv-spherical-means).

::: figure fig:pwv-spherical-means {fig=n9-pwv-spherical-means width=0.85}
(a) Sabit tutulan bir $x$ noktası etrafındaki $\partial B(x, r)$ küreleri, burada $r = \frac12, 1, \frac32$ ile. (b) $\mathbb{R}^3$'te $w(y) = \cos y_1$'in, $x = 0$ etrafındaki $r$ yarıçaplı küre üzerindeki ortalaması. Bu, $r = 0$'daki değeri $w(0) = 1$ olan, $r$'nin çift fonksiyonu $\frac{\sin r}{r}$'dir.
:::

::: proposition prop:pwv-epd (Euler, Poisson ve Darboux denklemi) {lean="none: Mathlib has no spherical means in R^n with their derivative in the radius"}
$n \ge 2$ ve $x \in \mathbb{R}^n$ olsun.

1. $k \ge 2$ ile $w \in C^k(\mathbb{R}^n)$ olsun. O zaman $M(x, r) = \frac{1}{n\omega_n} \int_{S^{n-1}} w(x + rz) \, d\sigma(z)$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde $C^k$ sınıfındandır. $M(x, 0) = w(x)$, $M_r(x, 0) = 0$ ve $M_{rr}(x, 0) = \frac1n \Delta w(x)$'tir. $r \ne 0$ için şu geçerlidir:
$$ \Delta_x M = M_{rr} + \frac{n - 1}{r} M_r . $$ {#eq:pwv-darboux}
$r \to 0$ iken sağ taraf $\Delta w(x)$'e yakınsar.
2. $u$, $\mathbb{R}^n \times [0, T]$ üzerinde $C^2$ sınıfından olsun ve $u_{tt} = \Delta u$, $u(\cdot, 0) = g$ ve $u_t(\cdot, 0) = h$ olsun. O zaman $M(r, t) = M_u(x, r, t)$, $M(0, t) = u(x, t)$ ve $M_r(0, t) = 0$ ile $\mathbb{R} \times [0, T]$ üzerinde $C^2$ sınıfındandır. $r \ne 0$ için şu geçerlidir:
$$ M_{tt} = M_{rr} + \frac{n - 1}{r} M_r , \qquad M(r, 0) = M_g(x, r) , \quad M_t(r, 0) = M_h(x, r) . $$ {#eq:pwv-epd}
$r = 0$'da denklem, $\frac{n-1}{r} M_r$ yerine onun $(n - 1) M_{rr}(0, t)$ limiti konarak geçerlidir.
:::

::: proof
*Düzenlilik.* $w(x + rz)$'nin $x$ ve $r$'ye göre $k$. mertebeye kadar türevleri $(x, r, z)$'ye göre süreklidir. Sınırlı bir kümedeki $(x, r)$ için sınırlıdırlar, çünkü $z$ kompakt küreyi dolaşır. $\sigma$ ölçüsü sonludur. Demek ki @thm:mct-parameter-derivative ve @thm:mct-parameter-continuity gereğince integral altında $k$ kez türev alabiliriz ve $M$'nin türevleri süreklidir. Bu, $r = 0$'ı da içerir. 2\. maddede aynı gerekçe, $(r, t)$'nin bir fonksiyonu olarak $u(x + rz, t)$'ye uygulanır.

*$r = 0$ noktası.* Burada $M(x, 0) = w(x)$'tir. $M_r(x, 0)$ türevi $\nabla w(x) \cdot z$'nin ortalamasıdır ve bu $0$'dır, çünkü $z \mapsto -z$ onun işaretini değiştirir. $M_{rr}(x, 0)$ türevi $\sum_{i,j} w_{x_i x_j}(x) z_i z_j$'nin ortalamasıdır. $i \ne j$ için $z_i z_j$'nin ortalaması, $z_i \mapsto -z_i$ yansıması gereğince, $0$'dır. Simetri gereğince $z_1^2, \dots, z_n^2$'nin ortalamaları eşittir ve toplamları $1$'dir. Demek ki her biri $\frac1n$'dir ve $M_{rr}(x, 0) = \frac1n \Delta w(x)$'tir. $M_r(x, 0) = 0$ olduğundan $\frac1r M_r$ oranı $r \to 0$ iken $M_{rr}(x, 0)$'a yakınsar. Demek ki @eq:pwv-darboux denkleminin sağ tarafı $\frac1n \Delta w + \frac{n-1}{n} \Delta w = \Delta w(x)$'e yakınsar.

*Denklem.* @eq:pwv-darboux denkleminin iki tarafı da $r$'ye göre çift fonksiyondur, dolayısıyla $r > 0$ olsun. @lem:plp-mean-derivative ve kutupsal koordinatlar (@thm:cvar-polar) gereğince şu geçerlidir:
$$ r^{n-1} M_r(x, r) = \frac{1}{n\omega_n} \int_{B(x, r)} \Delta w \, dy = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds . $$ {#eq:pwv-flux}
İntegrant $s$'ye göre süreklidir. $r$'ye göre türev alır ve $(r^{n-1} M_r)_r = r^{n-1} M_{\Delta w}$'yi, yani $M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w}$'yi elde ederiz. İntegral altında $x$'e göre türev almak $\Delta_x M = M_{\Delta w}$ verir. Bu, 1. maddeyi ispatlar. 2\. madde için @eq:pwv-flux eşitliğini, sabit tutulan bir anda $w = u(\cdot, t)$ ile kullanın. O zaman $M_{\Delta u} = M_{u_{tt}} = M_{tt}$'dir; burada son adım, integral altında $t$'ye göre türev almaktır.
:::

## Üç boyut

$n = 3$ için @eq:pwv-epd denklemi bir telin denklemine dönüşür.

::: corollary cor:pwv-string (Üç boyutta $rM$ fonksiyonu) {lean="none: needs the Euler-Poisson-Darboux equation for spherical means, which Mathlib does not have"}
$n = 3$ olsun; $u$ ve $M$, @prop:pwv-epd önermesinin 2. maddesindeki gibi olsun. O zaman $v(r, t) = rM(r, t)$, $\mathbb{R} \times [0, T]$ üzerinde $C^2$ sınıfındandır ve $r$'ye göre tek fonksiyondur. Şunu sağlar:
$$ v_{tt} = v_{rr} , \qquad v(r, 0) = rM_g(x, r) , \quad v_t(r, 0) = rM_h(x, r) , \qquad v_r(0, t) = u(x, t) . $$ {#eq:pwv-radial-string}
:::

::: proof
$r \ne 0$ için $v_r = M + rM_r$ ve $v_{rr} = 2M_r + rM_{rr} = r\big( M_{rr} + \frac2r M_r \big) = rM_{tt} = v_{tt}$'dir. $r = 0$'da hem $v_{rr} = 2M_r$ hem $v_{tt}$, $0$'dır. $v_r(0, t)$ değeri $M(0, t) = u(x, t)$'dir.
:::

::: example ex:pwv-plane-mean (Uzayda bir duran dalga)
$u(y, t) = \cos y_1 \cos t$ fonksiyonu $\mathbb{R}^3$'te $u_{tt} = \Delta u$'yu çözer. $\partial B(0, r)$ üzerindeki ortalaması $\frac{\sin r}{r} \cos t$'dir, çünkü $\mathbb{R}^3$'teki birim küre üzerinde $z_1$'in bir fonksiyonunun ortalaması $\frac12 \int_{-1}^1 \dots \, dz_1$'dir. Demek ki $v = \sin r \cos t$'dir. Bu, @ex:pwv-standing örneğindeki duran dalgadır ve $v_r(0, t) = \cos t = u(0, t)$'dir.
:::

Hüner işe yarar, çünkü $n = 3$ için $\frac{n-1}{r}$, $\frac2r$'dir. $n = 2$ için $r$'nin hiçbir kuvveti @eq:pwv-epd denklemini bir telin denklemine dönüştürmez. $n = 5$ için bunu $rM$ ile $r^2 M_r$'nin bir birleşimi yapar (@exr:pwv-five).

::: check chk:pwv-spherical-means
1. $\mathbb{R}^n$'de $w(y) = |y|^2$ olsun. $M(x, r)$'yi bulun ve @eq:pwv-darboux denklemini kontrol edin.
2. $\nabla w(x)$'in $0$ olması gerekmediği hâlde neden $M_r(x, 0) = 0$'dır?
3. $M = \frac{F(r - t)}{r}$ fonksiyonu $n = 3$ ve $r > 0$ için @eq:pwv-epd içindeki denklemi çözer. $M$, $\mathbb{R}^3 \times [0, T]$ üzerinde $C^2$ sınıfından bir $u$ çözümünün ortalaması olsun. $[-T, 0]$ üzerinde $F = 0$ olduğunu gösterin.
:::
