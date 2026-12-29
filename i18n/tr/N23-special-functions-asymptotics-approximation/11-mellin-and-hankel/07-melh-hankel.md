---
title: Hankel dönüşümü
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/07-melh-hankel.md
source_hash: "fa23c583"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir Bessel fonksiyonuyla bir dönüşüm

@thm:bsfn-radial-fourier gereğince, $\mathbb{R}^d$'de $|x|$'in bir fonksiyonunun Fourier dönüşümü, $(0, \infty)$ üzerinde çekirdeği $J_{d/2-1}$ olan bir integraldir. Şimdi bu çekirdeği, arkasında bir boyut olmadan, her $\nu > -1$ mertebesi için inceleyelim.

::: definition def:melh-hankel (Hankel dönüşümü) {lean="none: Mathlib has the Bessel functions as Complex.besselJ but no Hankel transform"}
$\nu > -1$ gerçek olsun ve $f \colon (0, \infty) \to \mathbb{C}$ sürekli ve $(0, \infty)$ içinde kompakt destekli olsun. $f$'nin $\nu$. mertebeden **Hankel dönüşümü** (Hankel transform) şudur:
$$ \mathcal{H}_\nu f(y) = \int_0^\infty f(x) \, J_\nu(xy) \, x \, dx \qquad (y > 0) . $$ {#eq:melh-hankel}
:::

İntegral mutlak yakınsıyorsa aynı formülü başka fonksiyonlar için de kullanırız. Doğal uzay, $\langle f, g \rangle = \int_0^\infty \overline{f(x)} \, g(x) \, x \, dx$ ile $L^2((0, \infty), x \, dx)$'tir. $\nu = \frac d2 - 1$ için $x$ çarpanı, $\mathbb{R}^d$'deki hacimden geriye kalandır. Bazı kitaplar bunun yerine $\sqrt{xy} \, J_\nu(xy)$ çekirdeğini ve $dx$ ölçüsünü alır; bu, $\sqrt x \, f(x)$ fonksiyonu için aynı operatördür.

Bütün $\nu > -1$ için bir sınıra ihtiyacımız vardır: şunu sağlayan bir $C_\nu$ vardır:
$$ |J_\nu(x)| \le C_\nu \, x^\nu (1 + x^2) \qquad (x > 0) . $$ {#eq:melh-bessel-bound}
$\nu > -\frac12$ için $|J_\nu(x)| \le C_\nu x^\nu$ bile geçerlidir, çünkü @eq:bsfn-poisson Poisson integralindeki kosinüs en çok 1'dir. $-1 < \nu \le -\frac12$ için @eq:frob-bessel-three-term indirgeme bağıntısı $J_\nu(x) = \frac{2(\nu + 1)}{x} J_{\nu+1}(x) - J_{\nu+2}(x)$ verir. Sağdaki mertebeler pozitiftir ve sınır bundan çıkar.

## Dönüşüm üniterdir

$n \ge 0$ için $L_n^{(\nu)}$ Laguerre polinomu (@def:opol-classical) olsun ve şöyle olsun:
$$ \phi_n(x) = x^\nu e^{-x^2/2} L_n^{(\nu)}(x^2) \qquad (x > 0) . $$ {#eq:melh-eigenfunctions}

::: theorem thm:melh-hankel-plancherel (Hankel dönüşümü için Plancherel teoremi) {lean="none: Mathlib has no Hankel transform"}
$\nu > -1$ gerçek olsun.

1. $n \ge 0$ için $\phi_n$ fonksiyonları $L^2((0, \infty), x \, dx)$'in ortogonal bir tabanıdır. @eq:melh-hankel integrali onlar için mutlak yakınsar ve $\mathcal{H}_\nu \phi_n = (-1)^n \phi_n$'dir.
2. $\mathcal{H}_\nu$, $(0, \infty)$ içinde kompakt destekli sürekli fonksiyonlardan $L^2((0, \infty), x \, dx)$ üzerinde sınırlı bir operatöre tam olarak bir biçimde genişler. Bu operatör üniterdir ve kendi tersidir. Özel olarak
$$ \int_0^\infty |\mathcal{H}_\nu f(y)|^2 \, y \, dy = \int_0^\infty |f(x)|^2 \, x \, dx . $$ {#eq:melh-hankel-plancherel}
3. $f \in L^2((0, \infty), x \, dx)$ için $y \mapsto \int_{1/N}^N f(x) J_\nu(xy) \, x \, dx$ fonksiyonları bu uzayda $\mathcal{H}_\nu f$'ye yakınsar. @eq:melh-hankel integrali hemen her $y$ için mutlak yakınsıyorsa, hemen her $y$ için $\mathcal{H}_\nu f(y)$'dir.
:::

İspatın dört adımı vardır.

1. $\mathcal{H}_\nu$'yü, $q$ derecesi en çok $n$ olan bir polinom olmak üzere $x^\nu e^{-x^2/2} q(x^2)$ fonksiyonlarının $V_n$ uzayı üzerinde hesaplarız. $V_n$'yi kendi içine götürür.
2. $\mathcal{H}_\nu$ simetriktir. $\phi_n \in V_n$, $V_{n-1}$'e ortogonal olduğundan bir özfonksiyon olmak zorundadır.
3. Bölüm 8'deki polinomlar üzerine teorem gereğince $\phi_n$'ler tamdır. Demek ki $U \phi_n = (-1)^n \phi_n$ olan üniter bir $U$ operatörü vardır.
4. Kompakt destekli sürekli $f$ için $U f$, @eq:melh-hankel integralidir. Bu kendiliğinden açık değildir, çünkü $U$, $L^2$'de bir seriyle tanımlanır.

::: proof
*Adım 1.* $m \ge 0$ tam sayısı için $\psi_m(x) = x^{\nu + 2m} e^{-x^2/2}$ olsun, dolayısıyla $V_n$'yi $\psi_0, \dots, \psi_n$ gerer. $J_\nu(xy)$'nin serisini (@def:frob-bessel) yerine koyar ve terim terim integral alırız. $w = \frac{x^2}{2}$ ile $\int_0^\infty x^{2\nu + 2m + 2k + 1} e^{-x^2/2} \, dx = 2^{\nu + m + k} \, \Gamma(\nu + m + k + 1)$'dir. $z = \frac{y^2}{2}$ ile bu şunu verir:
$$ \mathcal{H}_\nu \psi_m(y) = \sum_{k=0}^\infty \frac{(-1)^k (y/2)^{\nu + 2k}}{k! \, \Gamma(\nu + k + 1)} \, 2^{\nu + m + k} \, \Gamma(\nu + m + k + 1) = 2^m y^\nu \sum_{k=0}^\infty \frac{(-z)^k}{k!} \, (\nu + k + 1)_m . $$
Son seri mutlak yakınsar. Demek ki modüllerin integrallerinin toplamı sonludur ve @thm:fub-tonelli ve @thm:fub-fubini gereğince sıra değiştirmeye izin vardır. $(\nu + k + 1)_m$ Pochhammer sembolü, $k$'nin baş katsayısı 1 olan $m$. dereceden bir polinomudur. Demek ki $b_m = 1$ ile $\sum_{j=0}^m b_j \, k (k - 1) \cdots (k - j + 1)$'dir. $\sum_k \frac{(-z)^k}{k!} \, k (k-1) \cdots (k - j + 1) = (-z)^j e^{-z}$ olduğundan şunu elde ederiz:
$$ \mathcal{H}_\nu \psi_m(y) = 2^m \, y^\nu e^{-y^2/2} \sum_{j=0}^m b_j \Big( {-\frac{y^2}{2}} \Big)^j . $$ {#eq:melh-hankel-gaussian}
Bu $V_m$'dedir ve en yüksek terimi $(-1)^m y^{\nu + 2m} e^{-y^2/2}$'dir. Demek ki $\mathcal{H}_\nu$, $V_n$'yi $V_n$ içine götürür ve $V_{-1} = \{0\}$ olmak üzere, her $f \in V_n$ için $\mathcal{H}_\nu f - (-1)^n f \in V_{n-1}$'dir.

*Adım 2.* En az bir $n$ için $g \in V_n$ olsun ve $f$ ya bir $V_m$'de ya da sürekli ve $(0, \infty)$ içinde kompakt destekli olsun. O zaman
$$ \int_0^\infty \mathcal{H}_\nu f(y) \, g(y) \, y \, dy = \int_0^\infty f(x) \, \mathcal{H}_\nu g(x) \, x \, dx . $$ {#eq:melh-hankel-symmetric}
Bu, @thm:fub-fubini teoremidir. Gerçekten, uygun $C$ ve $L$ için $|f(x)|$ ve $|g(x)|$ en çok $C x^\nu (1 + x)^L e^{-x^2/2}$'dir ve $1 + x^2 y^2 \le (1 + x^2)(1 + y^2)$'dir. Demek ki @eq:melh-bessel-bound gereğince $|f(x) \, g(y) \, J_\nu(xy) \, xy|$, biri $x$'e, öteki $y$'ye bağlı, $C' x^{2\nu + 1} (1 + x)^{L+2} e^{-x^2/2}$ biçimindeki iki fonksiyonun çarpımından büyük değildir. $2\nu + 1 > -1$ olduğundan bunlar integrallenebilirdir.

$u = x^2$ ile $\phi_n$ ve $\psi_m$'nin iç çarpımı $\frac12 \int_0^\infty L_n^{(\nu)}(u) \, u^m \, u^\nu e^{-u} \, du$'dur. Bu, @def:opol-classical gereğince $m < n$ için 0'dır. Demek ki $\phi_n$, $V_{n-1}$'e ortogonaldir ve bütün $\phi_n$'ler birbirine ortogonaldir. $h = \mathcal{H}_\nu \phi_n - (-1)^n \phi_n$ olsun, bu $V_{n-1}$'dedir. Gerçek değerli $g \in V_{n-1}$ için $\mathcal{H}_\nu g \in V_{n-1}$ de olur, dolayısıyla
$$ \langle h, g \rangle = \langle \phi_n, \mathcal{H}_\nu g \rangle - (-1)^n \langle \phi_n, g \rangle = 0 . $$
$g = h$ ile $h = 0$ elde ederiz.

*Adım 3.* $f \in L^2((0, \infty), x \, dx)$ bütün $\phi_n$'lere, dolayısıyla bütün $\psi_m$'lere ortogonal olsun. $u > 0$ için $F(u) = f(\sqrt u) \, u^{-\nu/2} e^{u/2}$ ve $w(u) = u^\nu e^{-u}$ olsun, $(-\infty, 0]$ üzerinde ise $w = 0$ olsun. O zaman $\int |F|^2 w \, du = 2 \int_0^\infty |f(x)|^2 x \, dx < \infty$'dur ve bütün $m \ge 0$ için $\int F(u) \, u^m \, w(u) \, du = 2 \int_0^\infty f(x) \, \psi_m(x) \, x \, dx = 0$'dır. @thm:opol-complete gereğince polinomlar $L^2(w \, du)$'da yoğundur, dolayısıyla hemen her yerde $F = 0$ ve $f = 0$'dır. Dolayısıyla $e_n = \phi_n / \lVert \phi_n \rVert$ fonksiyonları ortonormal bir tabandır. $U f = \sum_n (-1)^n \langle e_n, f \rangle \, e_n$ tanımlarız. Parseval özdeşliği (@thm:hilb-parseval) gereğince $U$ üniterdir ve $U^2$ birim operatördür.

*Adım 4.* $f$ sürekli ve desteği $[\alpha, \beta] \subset (0, \infty)$ içinde olsun. @eq:melh-bessel-bound gereğince $|\mathcal{H}_\nu f(y)| \le C y^\nu (1 + y^2)$'dir. $h = \mathcal{H}_\nu f - U f$ olsun. @eq:melh-hankel-symmetric ve 2. adım gereğince her $n$ için
$$ \int_0^\infty \mathcal{H}_\nu f \; \phi_n \, y \, dy = \int_0^\infty f \; \mathcal{H}_\nu \phi_n \, x \, dx = (-1)^n \int_0^\infty f \, \phi_n \, x \, dx = \int_0^\infty U f \; \phi_n \, y \, dy . $$
Demek ki bütün $m$'ler için $\int_0^\infty h(y) \, \psi_m(y) \, y \, dy = 0$'dır. $h$'nin $L^2(y \, dy)$'de olduğunu henüz bilmiyoruz. Ama $h(y) e^{-y^2/4}$ bu uzaydadır, çünkü $U f$ bu uzaydadır ve $y^{2\nu + 1} (1 + y^2)^2 e^{-y^2/2}$ integrallenebilirdir. $H(u) = h(\sqrt u) \, u^{-\nu/2}$ ve $w_1(u) = u^\nu e^{-u/2}$ olsun. O zaman
$$ \int_0^\infty |H|^2 \, w_1 \, du = 2 \int_0^\infty |h(y)|^2 e^{-y^2/2} \, y \, dy < \infty , \qquad \int_0^\infty H(u) \, u^m \, w_1(u) \, du = 2 \int_0^\infty h \, \psi_m \, y \, dy = 0 . $$
Yine @thm:opol-complete gereğince hemen her yerde $H = 0$'dır. Demek ki hemen her yerde $\mathcal{H}_\nu f = U f$'dir.

*Son.* Bu, 1. maddeyi ispatlar. $(0, \infty)$ içinde kompakt destekli sürekli fonksiyonlar $L^2((0, \infty), x \, dx)$'te yoğundur. $\sqrt x \, f(x)$ ve $dx$ ölçüsü için bu, @thm:lsp-dense ve 0 yakınında bir kesmedir. Demek ki $U$'dan başka sınırlı genişleme yoktur ve 2. madde ispatlanmıştır.

Madde 3 için önce $f$'nin desteği $[\frac1N, N]$ içinde olsun. Destekleri $[\frac{1}{2N}, 2N]$ içinde olan ve $L^2(x \, dx)$'te $f_j \to f$ olan sürekli $f_j$'ler vardır. Sabit $y$ için $J_\nu(xy)$ fonksiyonu $[\frac{1}{2N}, 2N]$ üzerinde sınırlıdır. Demek ki Cauchy-Schwarz eşitsizliği gereğince $f_j(x) J_\nu(xy) x$'in integralleri $f$ için olan integrale yakınsar. Bunlar $L^2$'de $U f$'ye de yakınsar, dolayısıyla integral hemen her $y$ için $U f(y)$'dir. Genel $f$ için $f \cdot 1_{[1/N, N]}$ fonksiyonları $L^2(x \, dx)$'te $f$'ye yakınsar ve $U$ süreklidir. $f$ için integral $y$'de mutlak yakınsıyorsa, $[\frac1N, N]$ üzerindeki integrallerin limitidir. $L^2$'de yakınsayan bir dizinin, hemen her yerde aynı fonksiyona yakınsayan bir alt dizisi vardır. Demek ki iki limit aynıdır.
:::

@fig:melh-eigen $\nu = 0$ için ilk özfonksiyonları gösteriyor. Normların kareleri, @prop:opol-norms gereğince, $\int_0^\infty \phi_n(x)^2 \, x \, dx = \frac{\Gamma(n + \nu + 1)}{2 \, n!}$'dir.

::: figure fig:melh-eigen {fig=n23-melh-eigen width=0.85}
$n = 0, 1, 2, 3$ ve $0 \le x \le 5$ için $\mathcal{H}_0$'ın $\phi_n(x) = e^{-x^2/2} L_n(x^2)$ özfonksiyonları. Hepsinin 0'daki değeri 1'dir ve $\phi_n$'nin $n$ sıfırı vardır. Dönüşüm $\phi_0$ ve $\phi_2$'yi sabit bırakır (düz), $\phi_1$ ve $\phi_3$'ün ise işaretini değiştirir (kesikli).
:::

::: example ex:melh-indicator (Bir diskin dönüşümü)
$\nu = 0$ olsun, $(0, 1]$ üzerinde $f = 1$ ve $(1, \infty)$ üzerinde $f = 0$ olsun. İntegral mutlak yakınsar ve @eq:frob-bessel-derivative gereğince $(x J_1(x))' = x J_0(x)$'tir. Demek ki
$$ \mathcal{H}_0 f(y) = \int_0^1 J_0(xy) \, x \, dx = \frac{1}{y^2} \int_0^y v \, J_0(v) \, dv = \frac{J_1(y)}{y} . $$ {#eq:melh-indicator}
@eq:melh-hankel-plancherel eşitliğinden, @exr:bsfn-ball içindeki gibi, $\int_0^\infty \frac{J_1(y)^2}{y} \, dy = \int_0^1 x \, dx = \frac12$ elde ederiz. $\frac{J_1(y)}{y}$ fonksiyonu $y^{-3/2}$ gibi azalır, dolayısıyla onun kendi Hankel integrali mutlak yakınsamaz. Yine de $L^2$'de $\mathcal{H}_0 \big( \frac{J_1(y)}{y} \big) = f$'dir. Fourier dönüşümünde olduğu gibi, sıçraması olan bir fonksiyonun dönüşümü yavaş azalır.
:::

## Radyal fonksiyonlar

::: corollary cor:melh-radial ($L^2$'deki radyal bir fonksiyonun Fourier dönüşümü) {lean="none: Mathlib has no Hankel transform"}
$d \ge 2$ ve $\nu = \frac d2 - 1$ olsun. $f \in L^2(\mathbb{R}^d)$, bir $F$ Borel fonksiyonuyla $f(x) = F(|x|)$ biçiminde olsun ve $f_0(r) = r^\nu F(r)$ olsun. O zaman $f_0 \in L^2((0, \infty), r \, dr)$'dir ve hemen her $\xi \in \mathbb{R}^d$ için
$$ \hat f(\xi) = 2\pi \, |\xi|^{-\nu} \, (\mathcal{H}_\nu f_0)(2\pi |\xi|) . $$ {#eq:melh-radial}
$f$ ayrıca $L^1(\mathbb{R}^d)$'deyse, $\mathcal{H}_\nu f_0(y)$'nin integrali her $y > 0$ için mutlak yakınsar.
:::

::: proof
$\omega_{d-1}$ birim kürenin alanı olsun. Kutupsal koordinatlarda $\int |f|^2 \, dx = \omega_{d-1} \int_0^\infty |F(r)|^2 r^{d-1} \, dr = \omega_{d-1} \int_0^\infty |f_0(r)|^2 \, r \, dr$'dir, çünkü $r^{d-1} = r^{2\nu} \cdot r$'dir.

Önce $f \in L^1 \cap L^2$ olsun. O zaman @eq:bsfn-radial-fourier, $\xi \ne 0$ için, mutlak yakınsayan bir integralle geçerlidir. $r^{d/2} F(r) = f_0(r) \, r$ ve $1 - \frac d2 = -\nu$ ile sağ tarafı $2\pi |\xi|^{-\nu} \int_0^\infty f_0(r) \, J_\nu(2\pi|\xi| r) \, r \, dr$'dir. @thm:melh-hankel-plancherel teoreminin 3. maddesi gereğince bu, hemen her $\xi$ için @eq:melh-radial eşitliğinin sağ tarafıdır.

Genel $f$ için, $|x| \le N$ ise $f_N(x) = f(x)$, $|x| > N$ ise 0 olsun. Bu fonksiyon $L^1 \cap L^2$'dedir ve $L^2$'de $f_N \to f$'dir. Demek ki @thm:plch-plancherel gereğince $L^2(\mathbb{R}^d)$'de $\hat f_N \to \hat f$'dir. Sağ taraflar da yakınsar: kutupsal koordinatlar ve @eq:melh-hankel-plancherel gereğince $f_0 \mapsto 2\pi |\xi|^{-\nu} (\mathcal{H}_\nu f_0)(2\pi|\xi|)$ dönüşümü, $L^2((0, \infty), r \, dr)$'den $L^2(\mathbb{R}^d)$ içine bir izometrinin $\sqrt{\omega_{d-1}}$ katıdır. Dolayısıyla limitler hemen her yerde aynıdır.
:::

Demek ki radyal fonksiyonlar için Fourier dönüşümünün tersine çevrilmesi, $\mathcal{H}_\nu^2 = 1$ ifadesidir. $2\pi$ çarpanları $e^{-2\pi i x \cdot \xi}$ normalleştirmesine aittir, $\mathcal{H}_\nu$'nün kendisinde böyle bir çarpan yoktur.

::: check chk:melh-hankel
1. $\nu = \frac12$ ve $\nu = -\frac12$ için $\mathcal{H}_\nu$'yü bir sinüslü ya da kosinüslü integral olarak yazın. $J_{1/2}(x) = \sqrt{\frac{2}{\pi x}} \sin x$ ve $J_{-1/2}(x) = \sqrt{\frac{2}{\pi x}} \cos x$ eşitliklerini kullanın.
2. $a > 0$ ile $f_a(x) = f(ax)$ olsun. $\mathcal{H}_\nu f_a$'yı $\mathcal{H}_\nu f$ ile ifade edin.
3. $e^{-x^2/2} (1 - x^2)$'nin $\mathcal{H}_0$ dönüşümü nedir?
:::
