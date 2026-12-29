---
title: Bessel fonksiyonları için integraller
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/03-bsfn-integrals.md
source_hash: "b3a80ac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kuvvet serisi bir fonksiyonu bir noktanın yakınında gösterir. Bir yol üzerindeki integral onu bütün $z$'ler için aynı anda gösterir, çünkü yol hareket edebilir. Bu kısımda $J_\nu$ için üç integral ve bunların bir kullanımı vardır: yalnızca orijine olan uzaklığa bağlı bir fonksiyonun Fourier dönüşümü.

## Poisson integrali

::: theorem thm:bsfn-poisson-integral (Poisson integrali) {lean="none: Mathlib has no integral for Complex.besselJ"}
$\operatorname{Re} \nu > -\frac12$ olsun ve $z$ yarıklı düzlemde olsun. O zaman
$$ J_\nu(z) = \frac{(z/2)^\nu}{\sqrt\pi \, \Gamma(\nu + \frac12)} \int_0^\pi \cos(z \cos \theta) \, \sin^{2\nu} \theta \, d\theta , $$ {#eq:bsfn-poisson}
burada $0 < \theta < \pi$ için $\sin^{2\nu} \theta = e^{2\nu \ln \sin \theta}$'dır.
:::

::: proof
$|\sin^{2\nu} \theta| = \sin^{2 \operatorname{Re} \nu} \theta$ ve $2 \operatorname{Re} \nu > -1$ olduğundan integral mutlak yakınsar. Kosinüsü açarız:
$$ \cos(z \cos \theta) = \sum_{m=0}^{\infty} \frac{(-1)^m z^{2m}}{(2m)!} \cos^{2m} \theta . $$
$\sin^{2\nu} \theta$ ile çarpılan bütün kısmi toplamların modülü en çok $e^{|z|} \sin^{2 \operatorname{Re} \nu} \theta$'dır. Bu integrallenebilirdir, dolayısıyla terim terim integral alabiliriz (@thm:mct-dominated). İntegrand $\theta = \frac\pi2$'ye göre simetriktir. $(0, \frac\pi2)$ üzerinde $t = \cos^2 \theta$ ve [[beta-function|beta integrali]] (@prop:gz-beta-gamma) ile
$$ \int_0^\pi \cos^{2m} \theta \, \sin^{2\nu} \theta \, d\theta = \int_0^1 t^{m - 1/2} (1 - t)^{\nu - 1/2} \, dt = \frac{\Gamma(m + \frac12) \, \Gamma(\nu + \frac12)}{\Gamma(\nu + m + 1)} . $$ {#eq:bsfn-beta}
Burada $\Gamma(m + \frac12) = \frac{(2m)!}{4^m m!} \sqrt\pi$'dir. Demek ki @eq:bsfn-poisson içindeki integral şudur:
$$ \sqrt\pi \; \Gamma(\nu + \tfrac12) \sum_{m=0}^{\infty} \frac{(-1)^m}{m! \, \Gamma(\nu + m + 1)} \Big( \frac z2 \Big)^{2m} , $$
ve integralin önündeki çarpan bunu $J_\nu(z)$'nin serisine dönüştürür.
:::

$t = \cos \theta$ ile ve $e^{izt}$'nin tek fonksiyon olan kısmının integrali 0 olduğundan, teorem şunu söyler:
$$ J_\nu(z) = \frac{(z/2)^\nu}{\sqrt\pi \, \Gamma(\nu + \frac12)} \int_{-1}^1 e^{izt} (1 - t^2)^{\nu - 1/2} \, dt . $$ {#eq:bsfn-poisson-line}
Demek ki $z^{-\nu} J_\nu(z)$, $[-1, 1]$ üzerindeki basit bir fonksiyonun Fourier dönüşümüdür. Gerçek $\nu > -\frac12$ için $|e^{izt}| \le e^{|\operatorname{Im} z|}$'dir ve $z = 0$'da integral $\sqrt\pi \, \Gamma(\nu + \frac12)/\Gamma(\nu + 1)$'dir. Bu, sık sık kullandığımız bir sınır verir:
$$ |J_\nu(z)| \le \frac{|z/2|^\nu}{\Gamma(\nu + 1)} \, e^{|\operatorname{Im} z|} \qquad (\nu > -\tfrac12) . $$ {#eq:bsfn-bound}

## Üreteç fonksiyonu ve Bessel integrali

N4'te $x > 0$ için üreteç fonksiyonu vardır (@eq:frob-generating). Bu formül bütün karmaşık $z$'ler ve bütün karmaşık $t \ne 0$'lar için geçerlidir:
$$ e^{z(t - 1/t)/2} = \sum_{n=-\infty}^{\infty} J_n(z) \, t^n . $$ {#eq:bsfn-generating}
İspat için $e^{zt/2}$ ve $e^{-z/(2t)}$ serilerini çarparız. İkisi de mutlak yakınsar, dolayısıyla çift seri de mutlak yakınsar. Birinci seriden $t^{n+m}$'li ve ikincisinden $t^{-m}$'li terimler, $t^n$'nin katsayısı olarak şunu verir:
$$ \sum_{m \ge \max(0, -n)} \frac{(-1)^m}{m! \, (n + m)!} \Big( \frac z2 \Big)^{n + 2m} = J_n(z) $$
çünkü $n + m < 0$ için $1/\Gamma(n + m + 1) = 0$'dır.

$t = e^{i\theta}$ için $\frac12(t - \frac1t) = i \sin \theta$'dır ve @eq:bsfn-generating bir Fourier serisidir:
$$ e^{iz \sin \theta} = \sum_{n=-\infty}^{\infty} J_n(z) \, e^{in\theta} , \qquad J_n(z) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i(z \sin \theta - n\theta)} \, d\theta . $$ {#eq:bsfn-fourier}
Seri, @eq:bsfn-bound ve $J_{-n} = (-1)^n J_n$ gereğince mutlak ve $\theta$'ya göre düzgün yakınsar. Demek ki $e^{-in\theta}$ ile çarpıp terim terim integral alabiliriz ve bu, ikinci formülü verir. Bu, *Bessel integrali*dir. Gerçek $x$ için $|J_n(x)| \le 1$ olduğunu gösterir.

## Schläfli integrali

Karmaşık bir mertebe için Bessel integrali gibi bir formül var mıdır? $\nu$ tam sayı değilse $e^{-i\nu\theta}$ fonksiyonunun periyodu $2\pi$ değildir. $t = e^{i\theta}$ çemberi artık kapanmaz ve uçlarından sonsuza götüren bir yol eklememiz gerekir.

::: theorem thm:bsfn-schlafli-integral (Schläfli integrali) {lean="none: Mathlib has no integral for Complex.besselJ"}
$\operatorname{Re} z > 0$ ve $\nu \in \mathbb{C}$ olsun. O zaman
$$ J_\nu(z) = \frac1\pi \int_0^\pi \cos(\nu\theta - z \sin \theta) \, d\theta - \frac{\sin \nu\pi}{\pi} \int_0^\infty e^{-z \sinh t - \nu t} \, dt . $$ {#eq:bsfn-schlafli}
:::

Plan şöyledir: $1/\Gamma$ için Hankel integralini $J_\nu$'nün serisine koyar ve integral işareti altında toplarız. $z > 0$ için bir ölçekleme, [[hankel-contour|Hankel konturunun]] çemberini birim çember yapar ve konturun üç parçası @eq:bsfn-schlafli formülünün terimlerini verir.

::: proof
*Adım 1: bir kontur integrali.* $H = H_{r,0}$, @sec:gmfn-hankel kısmındaki, yarıçapı $r > 0$ olan ve kesimin iki yanı boyunca giden Hankel konturu olsun. Yarıklı düzlemdeki bütün $z$'ler için
$$ J_\nu(z) = \Big( \frac z2 \Big)^\nu \frac{1}{2\pi i} \int_H e^{t - z^2/(4t)} \, t^{-\nu-1} \, dt . $$ {#eq:bsfn-schlafli-contour}
İspat için $\frac{1}{\Gamma(\nu + m + 1)} = \frac{1}{2\pi i} \int_H e^t t^{-\nu-m-1} dt$ eşitliğini (@thm:gmfn-hankel) @eq:bsfn-series içine koyarız. $H$ üzerinde $|t| \ge r$'dir, dolayısıyla
$$ \sum_{m=0}^{\infty} \Big| \frac{1}{m!} \Big( - \frac{z^2}{4t} \Big)^m \Big| \le e^{|z|^2/(4r)} . $$
$|e^t t^{-\nu-1}|$, $H$ üzerinde integrallenebilir olduğundan toplam ile integralin sırasını değiştirebiliriz (@thm:mct-dominated). Toplam $e^{-z^2/(4t)}$'dir.

*Adım 2: pozitif $z$.* $z = x > 0$ olsun. $r = \frac x2$ alır ve $t = \frac x2 s$ koyarız. O zaman $t - \frac{x^2}{4t} = \frac x2 \big( s - \frac1s \big)$'dir, $\frac x2$'nin kuvvetleri birbirini götürür ve
$$ J_\nu(x) = \frac{1}{2\pi i} \int_{H_{1,0}} e^{x(s - 1/s)/2} \, s^{-\nu-1} \, ds . $$
Konturun üç parçası vardır ve @fig:bsfn-paths onları solda gösteriyor. Birim çember üzerinde, $-\pi < \theta < \pi$ ile $s = e^{i\theta}$ ve $ds = i s \, d\theta$'dır. Bu parça şunu verir:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{ix \sin \theta - i\nu\theta} \, d\theta = \frac1\pi \int_0^\pi \cos(\nu\theta - x \sin \theta) \, d\theta . $$
Kesimin üstünde $s = e^{t + i\pi}$'dir ve $t$, 0'dan $\infty$'a gider. Orada $s - \frac1s = -2 \sinh t$ ve $s^{-\nu-1} ds = e^{-\nu t - i\nu\pi} dt$'dir. Kesimin altında $s = e^{t - i\pi}$'dir ve $t$, $\infty$'dan 0'a gider. İki parça şunu verir:
$$ \frac{e^{-i\nu\pi} - e^{i\nu\pi}}{2\pi i} \int_0^\infty e^{-x \sinh t - \nu t} \, dt = - \frac{\sin \nu\pi}{\pi} \int_0^\infty e^{-x \sinh t - \nu t} \, dt . $$

*Adım 3: karmaşık $z$.* @eq:bsfn-schlafli içindeki birinci integral $z$'nin bir tam fonksiyonudur (@prop:cif-integral-holomorphic). İkincisi @lem:gmfn-parameter gereğince $\operatorname{Re} z > 0$ için holomorftur: $\operatorname{Re} z \ge \varepsilon$ için integrandın modülü en çok $e^{-\varepsilon \sinh t + |\nu| t}$'dir. @eq:bsfn-schlafli formülünün iki tarafı da $\operatorname{Re} z > 0$ için holomorftur ve $z > 0$ için eşittir. @thm:cif-identity gereğince eşittirler.
:::

::: figure fig:bsfn-paths {fig=n23-bsfn-paths width=0.95}
Schläfli'nin yolları. Solda: $s$ düzlemi. Yol, $(-\infty, 0]$ kesiminin altında sonsuzdan gelir, birim çemberi dolanır ve kesimin üstünde geri döner. Kesimin iki yanı birbirinden ayrı çizilmiştir. Sağda: aynı yol, $\tau = \operatorname{Log} s$ düzleminde. $\infty - i\pi$'den gelir, $-i\pi$'den $i\pi$'ye gider ve $\infty + i\pi$'ye döner.
:::

$s = e^\tau$ ile adım 2'deki integral şu biçimi alır:
$$ J_\nu(z) = \frac{1}{2\pi i} \int_{\infty - i\pi}^{\infty + i\pi} e^{z \sinh \tau - \nu\tau} \, d\tau \qquad (\operatorname{Re} z > 0) , $$ {#eq:bsfn-schlafli-tau}
burada yol, @fig:bsfn-paths içinde sağdaki yoldur. Bir $\nu = n$ tam sayısı için $\sin \nu\pi$ çarpanı 0'dır ve @eq:bsfn-schlafli Bessel integralidir. @sec:sdpt-examples kısmında bir tam sayı durumunu kullandık ve yolu eyer noktalarına kaydırdık.

## Radyal bir fonksiyonun Fourier dönüşümü

N8'deki gibi $f \in L^1(\mathbb{R}^d)$ ve $\hat f(\xi) = \int_{\mathbb{R}^d} f(x) \, e^{-2\pi i x \cdot \xi} \, dx$ olsun. $f(x) = F(|x|)$ yalnızca $|x|$'e bağlıysa, $\hat f$ de yalnızca $|\xi|$'ye bağlıdır, çünkü integral bir dönmeyle değişmez. Teorem $\hat f$'yi yarı doğru üzerinde bir integral olarak verir. Bessel fonksiyonu, küre üzerindeki integrali içerir.

$S^{d-1}$ birim küresinin $\sigma$ [[surface-measure|yüzey ölçüsüne]] (@def:cvar-surface-measure) gereksinimimiz var. $\sigma_d = \sigma(S^{d-1}) = 2\pi^{d/2}/\Gamma(\frac d2)$ olsun (@prop:cvar-sphere-area). $d = 1$ için bu 2'dir, yani $S^0 = \{-1, 1\}$'in noktalarının sayısıdır.

*Bir kürenin dilimleri.* $[-1, 1]$ üzerindeki sınırlı bir $g$ Borel fonksiyonu ve $d \ge 2$ için
$$ \int_{S^{d-1}} g(u_1) \, d\sigma(u) = \sigma_{d-1} \int_0^\pi g(\cos \theta) \, \sin^{d-2} \theta \, d\theta . $$ {#eq:bsfn-slices}
Bunu, iki yolla hesapladığımız bir integralle ispatlarız: $I = \int_{\mathbb{R}^d} g(x_1/|x|) \, e^{-|x|^2} \, dx$. $c = \int_0^\infty r^{d-1} e^{-r^2} dr > 0$ olsun. Kutupsal koordinatlarda (@thm:cvar-polar) $I = c \int_{S^{d-1}} g(u_1) \, d\sigma(u)$'dur. Öte yandan $y \in \mathbb{R}^{d-1}$ ile $x = (x_1, y)$ yazın. Fubini teoremi (@thm:fub-fubini) ve $\rho = |y|$ ile $y$ için kutupsal koordinatlar şunu verir:
$$ I = \sigma_{d-1} \int_{-\infty}^\infty \int_0^\infty g \bigg( \frac{x_1}{\sqrt{x_1^2 + \rho^2}} \bigg) \, e^{-x_1^2 - \rho^2} \, \rho^{d-2} \, d\rho \, dx_1 . $$
$\rho > 0$ yarı düzleminde $0 < \theta < \pi$ ile $x_1 = r \cos \theta$ ve $\rho = r \sin \theta$ koyarız. O zaman $I = \sigma_{d-1} \, c \int_0^\pi g(\cos \theta) \sin^{d-2} \theta \, d\theta$'dır. $c$'ye böleriz.

::: theorem thm:bsfn-radial-fourier (Radyal bir fonksiyonun Fourier dönüşümü) {lean="none: Mathlib has the Fourier transform of a radial Gaussian but no Bessel functions in it"}
$d \ge 2$ olsun ve $f \in L^1(\mathbb{R}^d)$, bir $F$ Borel fonksiyonuyla $f(x) = F(|x|)$ biçiminde olsun. O zaman $\xi \ne 0$ için
$$ \hat f(\xi) = 2\pi \, |\xi|^{1 - d/2} \int_0^\infty F(r) \, J_{d/2-1}(2\pi r |\xi|) \, r^{d/2} \, dr , $$ {#eq:bsfn-radial-fourier}
ve integral mutlak yakınsar.
:::

::: proof
$x \mapsto f(x) e^{-2\pi i x \cdot \xi}$ fonksiyonu integrallenebilirdir. @thm:cvar-polar gereğince
$$ \hat f(\xi) = \int_0^\infty F(r) \, r^{d-1} \bigg( \int_{S^{d-1}} e^{-2\pi i r \, u \cdot \xi} \, d\sigma(u) \bigg) dr , \qquad \int_0^\infty |F(r)| \, r^{d-1} \, dr < \infty . $$
$r > 0$ sabit olsun ve $s = 2\pi r |\xi|$ koyalım. $\sigma$ ölçüsü dönmeler altında değişmezdir, dolayısıyla iç integralde $\xi = |\xi| (1, 0, \dots, 0)$ alabiliriz. @eq:bsfn-slices gereğince iç integral şudur:
$$ \sigma_{d-1} \int_0^\pi e^{-is \cos \theta} \sin^{d-2} \theta \, d\theta = \sigma_{d-1} \int_0^\pi \cos(s \cos \theta) \, \sin^{d-2} \theta \, d\theta , $$
çünkü $\sin(s \cos \theta) \sin^{d-2} \theta$, $\theta = \frac\pi2$'ye göre tek fonksiyondur. Bu, $\nu = \frac d2 - 1 \ge 0$ ile Poisson integralidir ve bunun için $\nu + \frac12 = \frac{d-1}{2}$'dir. Demek ki @thm:bsfn-poisson-integral gereğince iç integral şudur:
$$ \frac{2\pi^{(d-1)/2}}{\Gamma(\frac{d-1}{2})} \cdot \sqrt\pi \; \Gamma \Big( \frac{d-1}{2} \Big) \Big( \frac s2 \Big)^{-\nu} J_\nu(s) = 2\pi^{d/2} \, (\pi r |\xi|)^{1 - d/2} J_{d/2-1}(2\pi r |\xi|) . $$ {#eq:bsfn-sphere}
Sabit $2\pi^{d/2} \pi^{1 - d/2} = 2\pi$'dir. $F(r) \, r^{d-1}$ ile çarpar ve @eq:bsfn-radial-fourier formülünü elde ederiz. İç integralin modülü en çok $\sigma_d$'dir, dolayısıyla $r$ üzerindeki integral mutlak yakınsar.
:::

::: example ex:bsfn-disc (Bir diskin Fourier dönüşümü)
$d = 2$ olsun ve $f$, $|x| \le R$ için 1, başka yerlerde 0 olsun. Teorem ve $(s J_1(s))' = s J_0(s)$ şunu verir:
$$ \hat f(\xi) = 2\pi \int_0^R J_0(2\pi r |\xi|) \, r \, dr = \frac{R}{|\xi|} \, J_1(2\pi R |\xi|) . $$
$\xi \to 0$ için limit $\pi R^2$, yani alandır. Bu, bir yıldızın görüntüsündeki ışığın @eq:bsfn-star genliğidir. Bir yıldızın teleskoptaki resmi, bir Fourier dönüşümünün karesidir.
:::

$d = 3$ için Bessel fonksiyonu $J_{1/2}$'dir ve formül elemanter olur: $\hat f(\xi) = \frac{2}{|\xi|} \int_0^\infty F(r) \sin(2\pi r |\xi|) \, r \, dr$. $F(r) = e^{-r}$ için bu, $\frac{8\pi}{(1 + 4\pi^2 |\xi|^2)^2}$ verir. Bölüm 11, yarı doğru üzerinde çekirdeği $J_\nu$ olan ve Hankel'in adını taşıyan dönüşümü inceler.

::: check chk:bsfn-integrals
1. @eq:bsfn-poisson, $\nu = \frac12$ için ne söyler? İntegrali hesaplayın.
2. @eq:bsfn-generating içinde önce $t = 1$, sonra $t = i$ alın. $z = x$ için hangi iki formülü elde edersiniz?
3. $f$, $\mathbb{R}^2$'nin birim diski üzerinde 1, başka yerlerde 0 olsun. Hangi $\xi$'ler için $\hat f(\xi) = 0$'dır?
:::
