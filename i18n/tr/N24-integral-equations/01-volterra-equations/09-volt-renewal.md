---
title: Yoğunluk için yenileme teoremi
source: content/N24-integral-equations/01-volterra-equations/09-volt-renewal.md
source_hash: "20b4e88a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lambalara, şimdi yoğunluğu ve sonlu bir ortalaması olan herhangi bir ömürle dönüyoruz. Bu kısımda $f$, $(0, \infty)$ üzerinde
$$ f \ge 0 , \qquad \int_0^\infty f(t) \, dt = 1 , \qquad \mu = \int_0^\infty t f(t) \, dt < \infty . $$ {#eq:volt-life}
koşullarını sağlayan ölçülebilir bir fonksiyondur. Demek ki $\mu > 0$ ortalama ömürdür.

::: definition def:volt-renewal-density (Yenileme yoğunluğu) {lean="none: Mathlib has no renewal theory"}
$f$'nin **yenileme yoğunluğu** (renewal density), $f$'nin $h$ rezolventidir, yani $L^1_{\mathrm{loc}}$'deki $h = f + f * h$ olan tek fonksiyondur.
:::

@prop:volt-convolution-resolvent önermesinin ispatındaki yineleme $h = f + f * f + f * f * f + \cdots$ verir; yakınsaklık her $T$ için $L^1(0, T)$'dedir. $f^{*n}$ terimi, bağımsız $n$ ömrün toplamının, yani $n$ numaralı değiştirmenin zamanının yoğunluğudur. $h$'nin bir aralık üzerindeki integrali, o aralıktaki değiştirmelerin ortalama sayısıdır.

$h$'nin limitini istiyoruz. Paley-Wiener teoremi $f$'ye uygulanmaz, çünkü $1 - \hat f(0) = 1 - \int f = 0$'dır. Düşünce, sıfırı bölerek çıkarmaktır. Şöyle olsun:
$$ G(t) = \int_t^\infty f(s) \, ds , \qquad t \ge 0 . $$ {#eq:volt-tail}
Bu, bir ampulün $t$'den uzun yaşama olasılığıdır. Tonelli teoremi gereğince $\int_0^\infty G(t) \, dt = \int_0^\infty s f(s) \, ds = \mu$'dür. Demek ki $G \in L^1$'dir, çünkü ortalama sonludur.

::: theorem thm:volt-renewal (Yoğunluk için yenileme teoremi) {lean="none: Mathlib has no renewal theory"}
$f$, @eq:volt-life koşullarını sağlasın ve $h$ onun yenileme yoğunluğu olsun.

1. $\int_0^\infty p(t) \, dt = \frac1\mu$ olan bir $p \in L^1(0, \infty)$ fonksiyonu vardır ve
$$ h(t) = p(t) + \int_0^t p(s) \, ds \quad \text{hemen her değer için: } t > 0 . $$ {#eq:volt-renewal}
2. Her $\ell > 0$ için $t \to \infty$ iken $\int_t^{t + \ell} h(s) \, ds \to \frac{\ell}{\mu}$'dür.
3. $f$ sınırlı olsun ve $h$'nin, $h = f + f * h$'nin her $t > 0$'da geçerli olduğu sürümünü alın. O zaman $t \to \infty$ iken $h(t) - f(t) \to \frac1\mu$'dür. Demek ki ancak ve ancak $f(t) \to 0$ ise $h(t) \to \frac1\mu$'dür.
:::

::: proof
*Sıfırı olmayan bir çekirdek.* $\operatorname{Re} z \ge 0$ ve $z \ne 0$ için Fubini teoremi şunu verir:
$$ \hat G(z) = \int_0^\infty f(s) \, \frac{1 - e^{-zs}}{z} \, ds = \frac{1 - \hat f(z)}{z} . $$
Demek ki $z \hat G(z) = 1 - \hat f(z)$'dir ve bu $z = 0$ için de geçerlidir. $c = f - G$ olsun. Bu fonksiyon $L^1$'dedir ve
$$ 1 - \hat c(z) = 1 - \hat f(z) + \hat G(z) = (1 + z) \, \hat G(z) \qquad (\operatorname{Re} z \ge 0) . $$ {#eq:volt-renewal-factor}

*Sıfır yoktur.* $1 + z \ne 0$ ve $\hat G(0) = \mu > 0$'dır. $\operatorname{Re} z \ge 0$, $z \ne 0$ ve $\hat G(z) = 0$ olsun. O zaman $\hat f(z) = 1$'dir ve bu denklemin gerçek kısmı şudur:
$$ \int_0^\infty f(t) \, \big( 1 - \operatorname{Re} e^{-zt} \big) \, dt = 0 . $$
$|e^{-zt}| \le 1$ olduğundan integrali alınan fonksiyon negatif değildir. Demek ki $\operatorname{Re} e^{-zt} \ne 1$ olan hemen her $t$ için $f(t) = 0$'dır. $z = x + iy$ olsun. $t > 0$ ile $e^{-xt} \cos yt = 1$ denklemi $x = 0$ ve $yt \in 2\pi\mathbb{Z}$ gerektirir. $z \ne 0$ için bu, en çok sayılabilir bir $t$ kümesinde doğrudur. Demek ki hemen her yerde $f = 0$'dır ve bu, $\int f = 1$ ile çelişir.

*$p$ fonksiyonu.* @thm:volt-paley-wiener gereğince $c$'nin $q$ rezolventi $L^1$'dedir ve $\operatorname{Re} z \ge 0$ için $(1 - \hat c)(1 + \hat q) = 1$'dir. $p = f + f * q \in L^1$ olsun. O zaman
$$ \hat p(z) = \hat f(z) \, (1 + \hat q(z)) = \frac{\hat f(z)}{(1 + z) \, \hat G(z)} . $$ {#eq:volt-renewal-p}
$z = 0$'da bu, $\int_0^\infty p = \hat p(0) = \frac1\mu$ der.

*Madde 1.* $H(t) = p(t) + \int_0^t p(s) \, ds$ olsun. $\operatorname{Re} z > 0$ için $\int_0^t p = (1 * p)(t)$'nin dönüşümü $\frac{\hat p(z)}{z}$'dir. Demek ki
$$ \hat H(z) = \frac{1 + z}{z} \, \hat p(z) = \frac{\hat f(z)}{z \, \hat G(z)} = \frac{\hat f(z)}{1 - \hat f(z)} . $$
$c_0 > 0$ için $\int_0^\infty e^{-c_0 t} f(t) \, dt < 1$'dir. Demek ki @prop:volt-convolution-resolvent önermesinin 3. maddesi, $\operatorname{Re} z \ge c_0$ için $\hat h = \hat f / (1 - \hat f)$ olduğunu söyler. İki dönüşüm eşittir, dolayısıyla hemen her yerde $h = H$'dir.

*Madde 2.* $P(t) = \int_0^t p(s) \, ds$ olsun, dolayısıyla $P(t) \to \frac1\mu$'dür. O zaman $\int_t^{t+\ell} h = P(t + \ell) - P(t) + \int_t^{t + \ell} P(s) \, ds$'dir. Fark 0'a, son integral ise $\frac\ell\mu$'ye yakınsar.

*Madde 3.* Önce $f * q$'nun sürekli olduğunu ve 0'a yakınsadığını gösterelim. $\varepsilon > 0$ olsun ve $q_0$, $(0, A)$ dışında 0 olan ve $\lVert q - q_0 \rVert_1 < \varepsilon$ koşulunu sağlayan bir basamak fonksiyonu olsun. O zaman
$$ |(f * q)(t)| \le \varepsilon \sup f + \sup |q_0| \int_{t - A}^t f(s) \, ds \qquad (t > A) , $$
ve $f$ integrallenebilir olduğundan son integral 0'a yakınsar. Demek ki $f * q \to 0$'dır. Aynı biçimde, $\int_0^t f$ sürekli olduğundan $f * q_0$ süreklidir ve $f * q$ böyle fonksiyonların düzgün limitidir. $(0, T)$ üzerinde aynı akıl yürütme, her $w \in L^1(0, T)$ için $f * w$'nun orada sürekli olduğunu gösterir. Her $t > 0$'da $H = f + f * q + P$ olsun. $H - f = f * q + P$ ve $f * H$ fonksiyonları süreklidir ve hemen her yerde eşittirler, çünkü hemen her yerde $H = h$ ve $h = f + f * h$'dir. Demek ki her $t$'de $H = f + f * H$'dir ve $H$, iddiadaki sürümdür. Şimdi $H(t) - f(t) = (f * q)(t) + P(t) \to \frac1\mu$'dür.
:::

Sınırlı bir yoğunluk 0'a yakınsamak zorunda değildir. Örneğin $f$, $n = 1, 2, 3, \dots$ yakınlarında uzunluğu $4^{-n}$ olan aralıklar üzerinde 1 değerini alsın ve kütlenin geri kalanı $(0, \frac12)$ üzerinde olsun. Ortalama sonludur. Demek ki $h - f$'nin bir limiti vardır, $h$'nin ise yoktur. 2. maddenin integrallerine geç gelen tepeler neredeyse hiçbir şey eklemez.

::: example ex:volt-renewal-lamps (Lambalar için bütün adımlar)
$\mu = 2$ ile $f(t) = t e^{-t}$ olsun. O zaman $G(t) = (1 + t) e^{-t}$ ve $\hat G(z) = \frac{1}{1 + z} + \frac{1}{(1 + z)^2} = \frac{2 + z}{(1 + z)^2}$'dir. Demek ki $1 - \hat c(z) = \frac{2 + z}{1 + z}$'dir ve bunun $\operatorname{Re} z \ge 0$ için sıfırı yoktur. Çarpmaya göre tersi $1 - \frac{1}{2 + z}$'dir, dolayısıyla $q(t) = -e^{-2t}$'dir. @eq:volt-renewal-p gereğince
$$ \hat p(z) = \frac{1}{(1 + z)(2 + z)} , \qquad p(t) = e^{-t} - e^{-2t} , \qquad \int_0^\infty p(t) \, dt = 1 - \frac12 = \frac12 . $$
Şimdi $h(t) = p(t) + \int_0^t p = \big( e^{-t} - e^{-2t} \big) + \big( \frac12 - e^{-t} + \frac12 e^{-2t} \big) = \frac12 (1 - e^{-2t})$'dir. Bu, @sec:volt-opening kısmının fonksiyonudur.
:::

@fig:volt-renewal, ortalamaları aynı olan üç dağılımı gösterir. Sonuncusu sabit bir ömre yakındır ve hızının başlangıçta güçlü dalgaları vardır.

::: figure fig:volt-renewal {fig=n24-volt-renewal width=0.8}
Hızı $\frac n2$ olan bağımsız $n$ üstel sürenin toplamı olan bir ömür için $h$ yenileme yoğunluğu. Ortalama her $n$ için 2'dir. $n = 1$ için hız sabittir (kesikli).
:::

*Yoğunluğu olmayan dağılımlar.* Ömrün bütün değerleri bir $\{d, 2d, 3d, \dots\}$ kafesinin üzerindeyse bütün değiştirmeler de onun üzerindedir. Burada ve P4'te (@thm:renw-blackwell) yalnızca ifade edilen *Blackwell teoremi*, tek istisnanın bu olduğunu söyler. Ortalaması $\mu \le \infty$ olan öteki her dağılım için, $\frac{\ell}{\infty} = 0$ olmak üzere, $(t, t + \ell]$'deki değiştirmelerin ortalama sayısı $\frac\ell\mu$'ye yakınsar. Yukarıdaki 2. madde, ortalaması sonlu olan bir yoğunluk durumudur.

::: check chk:volt-renewal
1. $\lambda > 0$ ile $f(t) = \lambda e^{-\lambda t}$ olsun. $\lambda = 1$ için $G$, $c$, $q$ ve $p$'yi, her $\lambda$ için $h$'yi hesaplayın.
2. İspat, ömrün bir yoğunluğu olmasını nerede kullanır? Ömür her zaman 2 ise ve $\hat f(z)$'nin yerine $e^{-2z}$ konursa $\hat f(z) = 1$'e ne olur?
3. Bir ampul 1 ile 3 zaman birimi arasında yaşar ve yoğunluğu orada $\frac12$'dir. $h$'nin limiti nedir?
:::
