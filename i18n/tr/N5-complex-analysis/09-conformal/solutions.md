---
title: Çözümler
source: content/N5-complex-analysis/09-conformal/solutions.md
source_hash: "aee493f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:conf-conformal
1. Burada $f'(z) = 3z^2 - 3$ olur, bu yüzden $f$, $\pm 1$ dışında konformdur. Bu noktalarda $f''(\pm 1) = \pm 6 \ne 0$ olduğundan $f(z) - f(\pm 1)$ ifadesinin mertebesi $2$ olan bir sıfırı vardır ve açılar iki katına çıkar.
2. $u = x^3 + xy^2$ ve $v = x^2 y + y^3$ için $1$ noktasındaki Jacobi matrisi $\operatorname{diag}(3, 1)$ olur. Bu matris bir karmaşık sayıyla çarpma değildir, bu yüzden $f$ fonksiyonu $1$ noktasında konform değildir: $1$'den $1 + i$'ye giden $\frac{\pi}{4}$ açısı, $3$'ten $3 + i$'ye giden açıya gider.
3. $0 < y < \pi$ için $e^{x + iy}$ sayısının argümanı $y \in (0, \pi)$ olur ve @prop:cps-exp-strip gereğince $\mathbb{H}$ içindeki her nokta bir kez elde edilir. $e^z$ türevinin sıfırı yoktur.
:::

::: answer chk:conf-mobius
1. Matrisler $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ ve $B = \begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix}$ olur. Bu durumda $BA = \begin{pmatrix} 1 & 2 \\ 1 & 0 \end{pmatrix}$ matrisi $\frac{z + 2}{z}$ dönüşümünü, $AB = \begin{pmatrix} 2 & 0 \\ 2 & -1 \end{pmatrix}$ matrisi $\frac{2z}{2z - 1}$ dönüşümünü verir.
2. @thm:conf-mobius-group teoreminin 2. maddesi gereğince ters dönüşüm $\frac{-iw - i}{-w + 2} = \frac{i(w + 1)}{w - 2}$ olur.
3. Çember $0$'dan geçer, bu yüzden görüntüsü bir doğrudur. Çember $2$ ve $1 + i$ noktalarını içerir. Bunların görüntüleri $\frac12$ ve $\frac{1 - i}{2}$ olduğundan görüntü $\operatorname{Re} w = \frac12$ doğrusudur.
:::

::: answer chk:conf-cross-ratio
1. $\frac{1 - z}{1 + z}$ dönüşümü $1, 0, -1$ noktalarını $0, 1, \infty$ noktalarına, $w \mapsto iw$ dönüşümü $0, 1, \infty$ noktalarını $0, i, \infty$ noktalarına götürür. Böylece $T(z) = i \frac{1 - z}{1 + z}$ olur.
2. $(i, 1, -1, -i) = \frac{(i - 1)(-1 + i)}{(2i)(-2)} = \frac{-2i}{-4i} = \frac12$ olur. Bu sayı gerçek olduğundan noktalar bir çember üzerindedir; bu çember birim çemberdir.
3. @eq:conf-symmetric-circle gereğince $3^* = 1 + \frac{1}{2} = \frac32$ olur.
:::

::: answer chk:conf-disc
1. $z \mapsto -iz$ dönmesi işe yarar. Genel olarak $\varphi_{-b} \circ \varphi_a$ dönüşümü $a$ noktasını $b$ noktasına götürür.
2. Matrisi $\begin{pmatrix} \sqrt3 & 2/\sqrt3 \\ 0 & 1/\sqrt3 \end{pmatrix}$ olan $z \mapsto 3z + 2$ dönüşümü.
3. Matris gerçektir ve determinantı $2 - 1 = 1$ olur, bu yüzden @prop:conf-half-plane-automorphisms uygulanır.
:::

::: answer chk:conf-schwarz
1. Schwarz lemmasında eşitlik $z_0 = \frac12$ noktasında sağlanır, bu yüzden $f(z) = e^{i\theta} z$ olur ve $f(\frac12) = \frac12$ koşulu $f(z) = z$ sonucunu verir.
2. @thm:conf-schwarz-pick teoremini $z = 0$ noktasında uygularsak $|f'(0)| \le 1 - \frac14 = \frac34$ bulunur. $\varphi_{-1/2}$ dönüşümü için $\varphi_{-1/2}(0) = \frac12$ olur ve $0$ noktasındaki türevi $\frac34$ olur.
3. $d(0, \frac12) = \log 3$ olur. İkinci çift için $\rho = \frac{1}{5/4} = \frac45$ olduğundan $d = \log 9$ olur.
:::

::: answer chk:conf-types
1. $\frac1z$ dönüşümü $\pm 1$ noktalarını sabit bırakır. Matrisinin $i$ ile çarpımının determinantı $1$, izi $0$ olur. Bu yüzden dönüşüm $k = -1$ ile eliptiktir. $-\frac1z$ dönüşümü $\pm i$ noktalarını sabit bırakır ve aynı nedenle $k = -1$ ile eliptiktir.
2. $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ matrisinin izi $2$ olduğundan dönüşüm paraboliktir ve sabit noktası $0$'dır. $n$. kuvveti $\begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix}$ olduğundan $T^n(z) = \frac{z}{nz + 1}$ olur.
3. Dönüşüm $\infty$ ve $\frac{1}{1 - 2i}$ noktalarını sabit bırakır ve oradaki çarpan $2i$ olur. $|2i| \ne 1$ olduğundan ve $2i$ pozitif olmadığından dönüşüm loksodromiktir.
:::

::: answer chk:conf-catalogue
1. $z^3$ dönüşümü dilimi $\mathbb{H}$ üzerine götürür, bu yüzden $\frac{z^3 - i}{z^3 + i}$ işe yarar.
2. Birinci çeyrek düzlem.
3. $\frac{u^2}{(10/3)^2} + \frac{v^2}{(8/3)^2} = 1$ elipsi.
:::

::: answer chk:conf-schwarz-christoffel
1. $f(0)$ ve $f(1)$ noktalarındaki açılar dik açıdır ve $f(\infty)$ köşesinin açısı $0$'dır. $(0, 1)$ üzerinde integrand $\frac{-i}{\sqrt{t(1 - t)}}$ olur, bu yüzden $f(1) = -i\pi$ olur. Görüntü $\{ \operatorname{Re} w > 0, \ -\pi < \operatorname{Im} w < 0 \}$ yarım şeridi olur.
2. $\alpha_k = 1 - \frac{\text{açı}}{\pi}$ formülü $\frac12, \frac34, \frac34$ değerlerini verir ve toplam $2$ olur.
3. $(1, \frac1k)$ üzerinde $\sqrt{1 - \zeta^2}$ çarpanı $-i\sqrt{\zeta^2 - 1}$ olur ve öbür çarpan pozitiftir, bu yüzden $f'$, pozitif bir sayının $i$ katıdır.
:::

::: answer chk:conf-transfer
1. $z^2$ dönüşümü çeyrek düzlemi $\mathbb{H}$ üzerine götürür, bu yüzden $u = \frac{1}{\pi} \arg z^2 = \frac{2}{\pi} \arg z$ olur.
2. $u \circ f = |z|^4 = (x^2 + y^2)^2$ ifadesinin Laplace operatörü $16 |z|^2$ olur ve $|f'|^2 \Delta u = |2z|^2 \cdot 4 = 16 |z|^2$ olur.
3. $\operatorname{Im} F = y (1 - \frac{1}{x^2 + y^2})$ ifadesi gerçek eksende sıfır olur. $\pm i$ noktalarında $F'(z) = 1 - \frac{1}{z^2} = 2$ olur, bu yüzden hız, $\infty$ noktasındaki hızın iki katıdır.
:::

## Çözümler

::: solution exr:conf-images
1. @eq:conf-circle denkleminde doğru için $A = 0$, $\beta = \frac{i}{2}$ ve $D = -1$ olur. @thm:conf-circles teoreminin ispatı $-w\bar w + \frac{i}{2} (w - \bar w) = 0$ sonucunu verir, yani $|w|^2 + \operatorname{Im} w = 0$ olur. Bu, $|w + \frac{i}{2}| = \frac12$ çemberidir.
2. $T(1) = -2$, $T(-1) = 0$ ve $T(i) = \frac{-1 - 3i}{5}$ olur. Bu noktalar görüntü olan $|w + 1| = 1$ çemberi üzerindedir. $T(0) = -\frac12$ olduğundan disk, $|w + 1| < 1$ üzerine gider.
3. $|T(iy)| = \frac{|iy - 1|}{|iy + 1|} = 1$ olur, bu yüzden görüntü birim çemberdir.
:::

::: solution exr:conf-zero-one-inf
$T(0) = \frac{b}{d}$, $T(\infty) = \frac{a}{c}$ ve $T(1) = \frac{a + b}{c + d}$ yazın.

1. $T(z) = -\frac{iz + 1}{z + i}$, matrisi $\frac{1}{\sqrt2} \begin{pmatrix} i & 1 \\ -1 & -i \end{pmatrix}$.
2. $T(z) = \frac{z - 1}{z}$, matrisi $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$.
3. $T(z) = \frac{3z + 1}{z + 1}$, matrisi $\frac{1}{\sqrt2} \begin{pmatrix} 3 & 1 \\ 1 & 1 \end{pmatrix}$.
:::

::: solution exr:conf-fixed-types
1. İz $2$, determinant $1$: dönüşüm paraboliktir, sabit noktası $0$'dır ve $\frac{1}{T(z)} = \frac1z + 2$ olur.
2. Determinant $4$ olduğundan normalleştirilmiş izin karesi $\frac{16}{4} = 4$ olur: dönüşüm paraboliktir ve sabit noktası $1$'dir.
3. Determinant $-2$ ve iz $2i$ olduğundan $\tau^2 = \frac{-4}{-2} = 2$ olur: dönüşüm eliptiktir. Sabit noktalar $\pm 1$'dir ve $T'(1) = \frac{-2}{(1 + i)^2} = i$ olur.
4. Sabit noktalar $\infty$ ve $-3$'tür ve $T'(-3) = 2$ olur: dönüşüm hiperboliktir.
:::

::: solution exr:conf-concyclic
1. Bir çarpımın argümanı, argümanların $2\pi$ modülünde toplamıdır.
2. Noktalar bir çember üzerinde olsun. $z$ ve $z_2$ noktaları, $z_1$ ile $z_3$ arasındaki aynı yay üzerinde olsun. O zaman $z$ ve $z_2$ noktalarında $z_1 z_3$ kirişini gören açılar çevre açı teoremi gereğince eşittir, bu yüzden 1. maddedeki fark $0$ olur. Farklı yaylar üzerindelerse açıların toplamı $\pi$ olur ve fark $2\pi$ modülünde $\pi$ olur. Her iki durumda da çapraz oran gerçektir.
3. Bütün farklar, tek bir $e^{i\theta}$ yönünün gerçek katlarıdır, bu yüzden her oran gerçektir.
:::

::: solution exr:conf-half-plane-disc
1. $f$ böyle bir dönüşümse $f \circ C^{-1}$, $0$'ı sabit bırakan bir $\mathbb{D}$ otomorfizmasıdır. @thm:conf-disc-automorphisms gereğince bu bir dönmedir.
2. $C'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$ olur, bu yüzden $e^{i\theta} = i$ ve $f(z) = i \frac{z - i}{z + i}$ olur.
3. $z \mapsto iz$ dönüşümü sağ yarı düzlemi $\mathbb{H}$ üzerine ve $1$'i $i$'ye götürür, bu yüzden $C(iz) = \frac{z - 1}{z + 1}$ işe yarar.
:::

::: solution exr:conf-sector-power
1. $0 < \arg w < \frac{3\pi}{4}$ dilimi ve aynı dilimden $\overline{\mathbb{D}}$ çıkarılmış hâli.
2. $z^4$ dönüşümü dilimi $\mathbb{H}$ üzerine ve $e^{i\pi/8}$ noktasını $i$'ye götürür, bu yüzden $\frac{z^4 - i}{z^4 + i}$ işe yarar.
3. $\arg z \in (0, 2\pi)$ alınırsa $\sqrt z = |z|^{1/2} e^{i \arg z / 2}$ kökü bölgeyi $\mathbb{H}$ üzerine götürür ve $\frac{\sqrt z - i}{\sqrt z + i}$ dönüşümü onu $\mathbb{D}$ üzerine götürür.
:::

::: solution exr:conf-distance-zero-r
1. $\frac{2}{1 - t^2} = \frac{1}{1 - t} + \frac{1}{1 + t}$ ifadesinin ilkel fonksiyonu $\log \frac{1 + t}{1 - t}$ olur ve $\rho(0, r) = r$ olur.
2. $\rho(0, z) = |z|$ olur. Böylece $d(0, \frac{i}{2}) = \log 3$ olur. İkinci çift için $\rho = \frac{|i - 1|/2}{|1 - i/4|} = 0.6860$ ve $d = 1.6807$ olur.
3. Burada $\rho(r, s) = \frac{s - r}{1 - rs}$ olur ve $\tanh$ için toplam kuralı $\operatorname{artanh} s - \operatorname{artanh} r = \operatorname{artanh} \frac{s - r}{1 - rs}$ eşitliğini verir.
:::

::: solution exr:conf-finite-order
1. $S \circ T^n \circ S^{-1}$ dönüşümü $w \mapsto e^{in\alpha} w$ olur ve bu dönüşüm ancak ve ancak $e^{in\alpha} = 1$ ise birim dönüşümdür.
2. $T^2(z) = \frac{z - 1}{z}$ ve $T^3(z) = z$ olur. $\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ matrisinin determinantı $1$, izi $1$ olur ve sabit noktalar $e^{\pm i\pi/3}$'tür.
3. Sabit noktalar, diskriminantı $\tau^2 - 4 < 0$ olan gerçek katsayılı ikinci dereceden bir denklemin kökleridir, bu yüzden $p$ ve $\bar p$ olur. @thm:conf-types gereğince dönüşüm eliptiktir ve $S(z) = \frac{z - p}{z - \bar p}$ dönüşümü onu bir dönmeye eşlenik yapar.
:::

::: solution exr:conf-sine-rectangle
1. $\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$ olur ve $v \ge 0$ için $(\frac{u}{\cosh y})^2 + (\frac{v}{\sinh y})^2 = 1$ olur. Odaklar $\pm \sqrt{\cosh^2 y - \sinh^2 y} = \pm 1$ noktalarıdır.
2. $0 < y < 1$ için bu yarım elipslerin birleşimi: yarı eksenleri $\cosh 1 = 1.543$ ve $\sinh 1 = 1.175$ olan elipsin iç kısmının üst yarısı.
3. @prop:conf-joukowski gereğince $|z| = r$, $1 < r < 2$ çemberleri, yarı eksenleri $\frac52$ ve $\frac32$ olan elipsin $[-2, 2]$ dışındaki iç kısmını doldurur ve $J$ orada birebirdir.
:::

::: solution exr:conf-harmonic-measure
1. Her argüman, $\mathbb{H}$ üzerinde holomorf bir logaritmanın sanal kısmıdır, bu yüzden $u$ harmonik fonksiyondur. $-1$ ile $1$ arasındaki gerçek $x$ için argümanlar $\pi$ ve $0$ değerlerine yakınsar, $|x| > 1$ için ise eşit değerlere yakınsar.
2. $\pi u = \arg \frac{z - 1}{z + 1}$ olur ve bu ifade, @thm:conf-cross-ratio teoreminin 2. maddesi gereğince $\pm 1$ noktalarından geçen çember yayları üzerinde sabittir.
:::

::: solution exr:conf-schwarz-general
1. $g(z) = f(z)/z^m$ fonksiyonu holomorftur ve $|z| = r$ üzerinde $|g| < r^{-m}$ olur. Lemmanın ispatındaki gibi $r \to 1$ alın.
2. $|z| = r < R$ için $|f(z)/z| \le \frac{M}{r}$ olur. Maksimum modül ilkesi ve $r \to R$ limiti $|f(z)| \le \frac{M |z|}{R}$ sonucunu verir ve $|f'(0)| = |g(0)| \le \frac{M}{R}$ olur.
3. $\mathbb{C}$ üzerinde $|f| \le M$ olsun. 2. maddeyi $f - f(0)$ için, her diskte $2M$ sınırıyla uygularsak her $R$ için $|f(z) - f(0)| \le \frac{2M |z|}{R}$ bulunur, bu yüzden $f$ sabittir.
:::

::: solution exr:conf-automorphisms-proof
1. @prop:conf-inverse gereğince $(g^{-1})'(0) = \frac{1}{g'(0)}$ olur. İkisinin de modülü en çok $1$ olduğundan $|g'(0)| = 1$ olur.
2. Eşitlik durumu $g$'yi bir dönme yapar ve $f = g \circ \varphi_a$ olur.
3. $f(a) = a$ ise $\varphi_a \circ f \circ \varphi_{-a}$ dönüşümü $0$'ı sabit bırakır, bu yüzden $e^{i\theta} z$ dönmesidir ve $f = \varphi_{-a} \circ (e^{i\theta} \varphi_a)$ olur.
:::

::: solution exr:conf-schwarz-pick-proof
1. Metindeki ispatta geçen $g$ dönüşümü, bileşke olarak $\mathbb{D}$'den $\mathbb{D}$'ye holomorftur. $\zeta_0 = \varphi_w(z_0) \ne 0$ noktasında ya da $g'(0)$ için eşitlik, Schwarz lemması gereğince $g$'yi bir dönme yapar.
2. $1 - |C(z)|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$ ve $|C'(z)| = \frac{2}{|z + i|^2}$ eşitliklerinden $\frac{|C'(z)|}{1 - |C(z)|^2} = \frac{1}{2 \operatorname{Im} z}$ bulunur. @thm:conf-schwarz-pick teoremini $F = C \circ f \circ C^{-1}$ dönüşümüne $C(z)$ noktasında uygulayın ve zincir kuralını kullanın.
3. İlk eşitsizlik gereğince $\zeta = \varphi_{1/2}(f(z))$ için $|\zeta| \le |z|$ olur ve $f(z) = \varphi_{-1/2}(\zeta)$ olur. @eq:conf-phi-identity ve $|1 + \frac12 \zeta| \le 1 + \frac12 |\zeta|$ eşitsizliğinden $|\varphi_{-1/2}(\zeta)| \le \frac{|\zeta| + \frac12}{1 + \frac12 |\zeta|}$ bulunur ve bu ifade $|\zeta|$ ile artar.
:::

::: solution exr:conf-symmetry-orthogonal
1. Ortak bir $P$ noktasında çemberler ancak ve ancak $P - c$ ve $P - m$ yarıçapları dik ise dik kesişir. Pisagor teoremi gereğince bu, $|m - c|^2 = R^2 + \rho^2$ demektir.
2. $c = 0$ ve $R = 1$ alın, bu durumda $z^* = z/|z|^2$ olur. $z$ ve $z^*$ noktalarından geçen doğru $0$'dan geçer. Merkezi $m$ ve yarıçapı $\rho$ olan, $z$ ve $z^*$ noktalarından geçen bir çember için $0$'ın kuvveti $|m|^2 - \rho^2$ olur ve bu değer $|z| \, |z^*| = 1$'dir, böylece 1. madde uygulanır. Tersine, aynı kuvvet argümanı $z$ noktasından geçen ışın üzerinde $|w| = 1/|z|$ verir, bu yüzden $w = z^*$ olur.
3. $T$, $z$ ve $z^*$ noktalarından geçen çemberleri $Tz$ ve $Tz^*$ noktalarından geçen çemberlere götürür ve $C$'nin kutup dışındaki noktalarında dik açıları korur. Böylece $Tz$ ve $Tz^*$ noktaları, $T(C)$ için 2. maddedeki özelliğe sahiptir.
:::

::: solution exr:conf-lorentz
1. $(AXA^*)^* = AXA^*$ ve $\det (AXA^*) = |\det A|^2 \det X = \det X$ olur. Dönüşüm $X$'te doğrusaldır.
2. $A v v^* A^* = (Av)(Av)^*$ olur ve $Av$, $T_A(\xi/\eta)$ noktasını gösterir. $\zeta = \xi/\eta$ alınırsa ışının yönü $\frac{(x, y, w)}{t} = \big( \frac{2\zeta}{1 + |\zeta|^2}, \frac{|\zeta|^2 - 1}{|\zeta|^2 + 1} \big)$ olur; bu, $\zeta$'nın stereografik izdüşümüdür.
:::

::: solution exr:conf-lemniscate
1. $[0, 1]$ üzerinde integrand pozitiftir ve $f(1) = \frac{\varpi}{2}$ olur. $\zeta = i\eta$ değişken değiştirmesi $f(iz) = i f(z)$ verir ve $z = 1$ için $[0, i]$ doğru parçası $[0, \frac{i\varpi}{2}]$ üzerine gider.
2. Ön köşeler $1, i, -1, -i$ ve bütün $\alpha_k = \frac12$ için çarpım $(1 - z^4)^{-1/2}$ olur. Köşeler $f(i^k) = i^k \frac{\varpi}{2}$ olur ve $f(iz) = i f(z)$ eşitliği, görüntüyü $\frac{\pi}{2}$ dönmesi altında simetrik yapar.
3. $t = \sin u$ değişken değiştirmesi $\frac{\varpi}{2} = \int_0^{\pi/2} \frac{du}{\sqrt{1 + \sin^2 u}}$ verir ve $K(\frac{1}{\sqrt2}) = \int_0^{\pi/2} \frac{du}{\sqrt{1 - \frac12 \sin^2 u}} = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}}$ olur. $u \mapsto \frac{\pi}{2} - u$ değişimi iki integralin eşit olduğunu gösterir. Program $K(\frac{1}{\sqrt2}) = 1.854075$ verir, bu yüzden $\varpi = 2.622057$ olur.
:::

::: solution exr:conf-three-points-compute
1. Matris bir çarpan farkıyla $\begin{pmatrix} -i & i \\ 1 & 1 \end{pmatrix}$ olur, yani $S(z) = -i \frac{z - 1}{z + 1}$ ve $S(1) = 0$, $S(i) = 1$, $S(-1) = \infty$ olur.
2. $S(-i) = -1$ gerçektir, bu yüzden $-i$ çember üzerindedir. $S(2) = -\frac{i}{3}$ ve $S(\frac{1 + i}{2}) = \frac{2 + i}{5}$ gerçek değildir.
3. İki çapraz oran, büyüklüklerinin yaklaşık $10^{-15}$ katı kadar bir farkla birbirine uyar; bu, birkaç çarpma ve bölme işleminin yuvarlama hatasıdır.
:::

::: solution exr:conf-lean
1. ve 3. Lemmalar ifadeleri doğrudan verir.

```lean
import Mathlib

open Metric Set

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) (z : ℂ) (hz : ‖z‖ < 1) :
    ‖f z‖ ≤ ‖z‖ :=
  Complex.norm_le_norm_of_mapsTo_ball hd h_maps h₀ hz

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) :
    ‖deriv f 0‖ ≤ 1 :=
  Complex.norm_deriv_le_one_of_mapsTo_ball hd (by simpa [h₀] using h_maps) one_pos
```

2. İspat yalnızca $|z| = r$ çemberleri üzerinde $|f| \le 1$ olmasını kullanır ve bu, $|f(z)/z| \le \frac1r$ verir. $f$, $\mathbb{D}$'yi $\mathbb{D}$'ye götürdüğünde açık disk kapalı diske gider, bu yüzden Lean ifadesi biraz daha geneldir.
:::
