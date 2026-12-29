---
title: Toplama teoremleri ve dalgalar
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/08-bsfn-addition.md
source_hash: "058bee61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gölette $J_0(|x|)$ dalgasının merkezi 0'dadır. Merkezi başka bir $p$ noktasında olan aynı dalga $J_0(|x - p|)$'dir. Onu 0 merkezine ait fonksiyonlarla yazabilir miyiz? Bu kısım soruyu çembersel dalgalar için, sonra da uzayda, hiç merkezi olmayan bir düzlem dalga için cevaplar.

## Neumann toplama teoremi

Gerçek $a$, $b$ ve $\theta$ için $\rho = \sqrt{a^2 + b^2 - 2ab \cos \theta}$ koyun. $a, b \ge 0$ için bu, 0'a uzaklıkları $a$ ve $b$ olan ve aralarındaki açı $\theta$ olan iki noktanın uzaklığıdır. Kökün altındaki sayı $|a - b e^{-i\theta}|^2 \ge 0$'dır. $J_0$ fonksiyonu çifttir, dolayısıyla $J_0(\rho)$ öteki kökle de aynı olurdu.

::: theorem thm:bsfn-addition (Neumann toplama teoremi) {lean="none: Mathlib has no addition theorem for Complex.besselJ"}
Bütün gerçek $a$, $b$ ve $\theta$ için
$$ J_0 \big( \sqrt{a^2 + b^2 - 2ab \cos \theta} \big) = \sum_{n=-\infty}^{\infty} J_n(a) \, J_n(b) \, e^{in\theta} = J_0(a) J_0(b) + 2 \sum_{n=1}^{\infty} J_n(a) \, J_n(b) \cos n\theta , $$ {#eq:bsfn-neumann}
ve seriler mutlak ve $\theta$'ya göre düzgün yakınsar.
:::

::: proof
Gerçek bir $\alpha$ ile $a - b e^{-i\theta} = \rho e^{i\alpha}$ yazın. Her gerçek $\varphi$ için $e^{i\varphi}(a - b e^{-i\theta})$'nın sanal kısmı şudur:
$$ a \sin \varphi - b \sin(\varphi - \theta) = \rho \sin(\varphi + \alpha) . $$
$n = 0$ ile @eq:bsfn-fourier gereğince ve tam bir periyot üzerindeki integral kaydırmayla değişmediğinden
$$ J_0(\rho) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i\rho \sin(\varphi + \alpha)} \, d\varphi = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{ia \sin \varphi} \, e^{-ib \sin(\varphi - \theta)} \, d\varphi . $$
$e^{ia \sin \varphi} = \sum_n J_n(a) \, e^{in\varphi}$ ve $e^{-ib \sin(\varphi - \theta)} = \sum_m J_m(b) \, e^{-im(\varphi - \theta)}$ serilerini yerlerine koyarız. İkincisi @eq:bsfn-fourier serisinin karmaşık eşleniğidir. @eq:bsfn-bound gereğince ikisi de mutlak ve $\varphi$'ye göre düzgün yakınsar, çarpımları da öyle. Terim terim yalnızca $m = n$ olan çiftler kalır ve bunlar $\sum_n J_n(a) J_n(b) \, e^{in\theta}$ verir. Son biçim için $J_{-n}(a) J_{-n}(b) = J_n(a) J_n(b)$ eşitliğini kullanırız.
:::

$n$, $a$ ve $b$'den büyük olur olmaz yakınsama hızlıdır. $a = 2$, $b = 1$ ve $\theta = \frac\pi3$ için $\rho = \sqrt3$ ve $J_0(\sqrt3) = 0.379439$'dur. Son biçimin $n = 0, \dots, 4$ terimleri $0.171321$, $0.253788$, $-0.040542$, $-0.005045$ ve $-0.000084$, toplamları $0.379438$'dir.

Teoremin bütün mertebeler için, Graf'a ait bir biçimi vardır. $0 < b < a$ olsun, $\theta$ gerçek olsun ve $\psi \in (-\frac\pi2, \frac\pi2)$, $a - b \cos \theta = \rho \cos \psi$ ve $b \sin \theta = \rho \sin \psi$ olan açı olsun. O zaman her karmaşık $\nu$ için ve hem $C = J$ hem de $C = Y$ için
$$ C_\nu(\rho) \, e^{i\nu\psi} = \sum_{n=-\infty}^{\infty} C_{\nu + n}(a) \, J_n(b) \, e^{in\theta} . $$ {#eq:bsfn-graf}
İspat [@watson1922, Kısım 11.3] içindedir. Formülü bu ciltte hiçbir yerde kullanmayız. Birkaç yuvarlak engelin saçtığı dalgalar için araç budur, çünkü bir dalganın merkezini bir engelden bir başkasına taşır.

## Küresel Bessel fonksiyonları

Uzaydaki dalgalar için $n + \frac12$ mertebeleri, $z^{-1/2}$ çarpanıyla ortaya çıkar. @eq:bsfn-series içinde bu çarpan formüldeki biricik karekökü yok eder, dolayısıyla bütün düzlem üzerinde fonksiyonlar elde ederiz.

::: definition def:bsfn-spherical (Küresel Bessel fonksiyonları) {lean="none: Mathlib has no spherical Bessel functions"}
$n \ge 0$ bir tam sayı olsun. $j_n$ **küresel Bessel fonksiyonu** (spherical Bessel function) şu tam fonksiyondur:
$$ j_n(z) = \frac{\sqrt\pi}{2} \sum_{m=0}^{\infty} \frac{(-1)^m}{m! \, \Gamma(n + m + \frac32)} \Big( \frac z2 \Big)^{n + 2m} . $$ {#eq:bsfn-spherical}
Yarıklı düzlemde bu, $j_n(z) = \sqrt{\pi/(2z)} \; J_{n+1/2}(z)$'dir.
:::

$z = 0$'da seri $j_0(0) = 1$ ve $n \ge 1$ için $j_n(0) = 0$ verir. $j$ harfinin artık iki kullanımı vardır. Bir indisle $j_n(z)$ bir fonksiyondur. İki indisle $j_{\nu,k}$ bir sayıdır, $J_\nu$'nün bir sıfırıdır. Örneğin $j_0$ fonksiyonunun pozitif sıfırları $j_{1/2,k} = k\pi$ sayılarıdır.

@eq:bsfn-half gereğince $j_0(z) = \frac{\sin z}{z}$'dir. @eq:bsfn-derivative içindeki ikinci formül, $\nu = n + \frac12$ ile ve $z$'ye bölünmüş olarak şudur:
$$ \Big( \frac1z \frac{d}{dz} \Big) \big( z^{-n} j_n(z) \big) = - z^{-n-1} \, j_{n+1}(z) . $$
$n$ üzerinden tümevarımla bu şunu verir:
$$ j_n(z) = (-z)^n \Big( \frac1z \frac{d}{dz} \Big)^n \, \frac{\sin z}{z} . $$ {#eq:bsfn-spherical-rayleigh}
Demek ki her $j_n$, katsayıları $\frac1z$'nin polinomları olan bir $\sin z$ ve $\cos z$ bileşimidir. İlkleri şunlardır:
$$ j_1(z) = \frac{\sin z}{z^2} - \frac{\cos z}{z} , \qquad j_2(z) = \Big( \frac{3}{z^3} - \frac1z \Big) \sin z - \frac{3}{z^2} \cos z . $$
Küçük $z$ için büyük terimler birbirini götürür ve orada seri daha iyi formüldür. @eq:bsfn-equation denkleminden $z^2 j_n'' + 2z \, j_n' + (z^2 - n(n + 1)) \, j_n = 0$ denklemini elde ederiz.

## Bir düzlem dalga

Uzayda $|\eta| = 1$ olan $e^{i x \cdot \eta}$ dalgası $\eta$ yönünde ilerler. $|x| = r$ olan ve $\eta$ ile $\theta$ açısı yapan bir $x$ noktasında $e^{ir \cos \theta}$'dır. Sonraki teorem onu orijinin çevresindeki dalgaların bir toplamı olarak yazar. Her terim, $r$'nin bir fonksiyonu çarpı $\cos \theta$'nın bir [[legendre-polynomial-ode|Legendre polinomudur]].

::: theorem thm:bsfn-plane-wave (Bir düzlem dalganın açılımı) {lean="none: Mathlib has no spherical Bessel functions"}
Gerçek $r \ge 0$ ve gerçek $\theta$ için
$$ e^{ir \cos \theta} = \sum_{n=0}^{\infty} (2n + 1) \, i^n \, j_n(r) \, P_n(\cos \theta) , $$ {#eq:bsfn-plane-wave}
ve seri $\theta$'ya göre ve her $[0, R]$ aralığındaki $r$'ye göre düzgün yakınsar.
:::

Plan şöyledir: $t = \cos \theta$ ile $e^{irt} P_n(t)$'nin integralini hesaplarız. Düzgün yakınsayan bir açılım varsa bu integral $P_n$'nin katsayısını verir. Sonra bu katsayılı serinin yakınsadığını ve ikisinin momentleri aynı olduğundan toplamının $e^{irt}$ olduğunu gösteririz.

::: proof
*Adım 1: katsayılar.* $n \ge 0$ ve $r \ge 0$ için şunu öne sürüyoruz:
$$ \int_{-1}^1 e^{irt} P_n(t) \, dt = \frac{(ir)^n}{2^n \, n!} \int_{-1}^1 e^{irt} (1 - t^2)^n \, dt = 2 i^n j_n(r) . $$ {#eq:bsfn-legendre-coefficient}
Birinci eşitlik için $P_n(t) = \frac{1}{2^n n!} \frac{d^n}{dt^n} (t^2 - 1)^n$ Rodrigues formülünü (@prop:frob-rodrigues) yerine koyar ve $n$ kez kısmi integrasyon yaparız. $(t^2 - 1)^n$'nin mertebesi $n$'den küçük türevleri $\pm 1$'de 0 olduğundan sınır terimleri 0'dır. Her adım bir $-ir$ çarpanı verir ve $(-1)^n (t^2 - 1)^n = (1 - t^2)^n$'dir. İkinci eşitlik için $r > 0$ olsun. $\nu = n + \frac12$ ile @eq:bsfn-poisson-line gereğince sağdaki integral $\sqrt\pi \, n! \, (\frac r2)^{-n-1/2} J_{n+1/2}(r)$'dir. Önündeki çarpan bunu $i^n \sqrt{2\pi/r} \; J_{n+1/2}(r) = 2 i^n j_n(r)$ yapar. $r = 0$'da iki taraf da süreklidir.

*Adım 2: yakınsama.* $r = 0$'da @eq:bsfn-legendre-coefficient içindeki ikinci integral, @eq:bsfn-beta gereğince ya da kısmi integrasyonla, $\frac{2^{2n+1} (n!)^2}{(2n+1)!}$'dir. Demek ki $r \ge 0$ için
$$ |j_n(r)| \le \frac12 \cdot \frac{r^n}{2^n \, n!} \cdot \frac{2^{2n+1} (n!)^2}{(2n + 1)!} = \frac{r^n}{1 \cdot 3 \cdot 5 \cdots (2n + 1)} . $$ {#eq:bsfn-spherical-bound}
Rodrigues formülü ve $(t - 1)^n (t + 1)^n$ için Leibniz kuralı $P_n(t) = 2^{-n} \sum_k \binom nk^2 (t - 1)^{n-k} (t + 1)^k$ verir. $|t| \le 1$ için iki çarpanın da modülü en çok 2'dir. Demek ki $|P_n(t)| \le \sum_k \binom nk^2 = \binom{2n}{n} \le 4^n$'dir. $r \le R$ için serinin terimleri en çok $(2n + 1) \, (4R)^n / (1 \cdot 3 \cdots (2n + 1))$'dir ve bu sayıların toplamı sonludur. Demek ki seri düzgün yakınsar ve sabit $r$ için toplamı $S(t)$, $[-1, 1]$ üzerinde süreklidir.

*Adım 3: toplam.* Düzgün yakınsaklık sayesinde $S$'yi $P_m$ ile çarpıp terim terim integral alabiliriz. @thm:frob-legendre-orthogonal ve @eq:frob-legendre-norm gereğince yalnızca $n = m$ terimi kalır ve $\int_{-1}^1 S(t) P_m(t) \, dt = 2 i^m j_m(r)$'dir. Demek ki $g(t) = e^{irt} - S(t)$, bütün $m \ge 0$ için $\int_{-1}^1 g(t) P_m(t) \, dt = 0$ eşitliğini sağlar. $P_m$ polinomunun derecesi $m$'dir, dolayısıyla her $t^k$ kuvveti $P_0, \dots, P_k$'nin bir bileşimidir. Demek ki $g$'nin gerçek kısmının ve sanal kısmının bütün momentleri 0'dır. @prop:sw-moments gereğince $g = 0$'dır.
:::

Toplama kaç terim gerekir? @eq:bsfn-spherical-bound gereğince, $1 \cdot 3 \cdots (2n + 1)$ çarpımı $r^n$'yi yener yenmez terimler küçülür. Bu, $r$'den biraz büyük $n$ için olur. Demek ki yarıçapı $r$ olan bir yuvar, dalga sayısı 1 olan bir düzlem dalganın yaklaşık $r$ farklı terimini “görür”. Fizikte $n = 0, 1, 2$ olan terimlerin adları $s$, $p$ ve $d$ dalgalarıdır. Küçük bir topa rastlayan yavaş bir parçacık için $r$ küçüktür ve top neredeyse yalnızca $s$ dalgasını saçar.

::: check chk:bsfn-addition
1. @eq:bsfn-neumann eşitliğinin $\theta \in [-\pi, \pi]$ üzerindeki ortalamasını alın. $J_0(|x - p|)$ dalgasının $|x| = a$ çemberi üzerindeki ortalaması nedir?
2. @eq:bsfn-plane-wave içinde $\theta = 0$ koyun. Gerçek kısım için ne elde edersiniz?
3. @eq:bsfn-plane-wave açılımını karmaşık eşleniğiyle çarpın ve $t = \cos \theta$ üzerinden $-1$'den 1'e integral alın. Hangi toplamı elde edersiniz?
:::
