---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/exercises.md
source_hash: "ed9be2f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:melh-two {level=1}
1. $e^{-x}$'in Mellin dönüşümünü ve temel şeridini tanımdan bulun.
2. $\frac{1}{1 + x}$'in Mellin dönüşümünü ve temel şeridini bulun. $u = \frac{x}{1 + x}$ değişken değiştirmesini ve beta fonksiyonunu kullanın.
:::

::: exercise exr:melh-rules {level=1}
$f$'nin temel şeridi $a < \operatorname{Re} s < b$ olsun.

1. $\lambda > 0$ olsun ve $p \ne 0$ gerçek olsun. $f(\lambda x)$ ve $f(x^p)$ için kuralları ispatlayın ve bu fonksiyonların temel şeritlerini bulun.
2. $e^{-\sqrt x}$'in dönüşümünü ve onunla $\int_0^\infty x^2 e^{-\sqrt x} \, dx$'i bulun.
:::

::: exercise exr:melh-strip {level=1}
1. $e^{-x} - 1$'in dönüşümünün $-1 < \operatorname{Re} s < 0$ şeridinde $\Gamma(s)$ olduğunu gösterin.
2. $N \ge 0$ için $g_N(x) = e^{-x} - \sum_{k=0}^N \frac{(-x)^k}{k!}$ olsun. $g_N$'nin temel şeridini ve dönüşümünü bulun.
3. $c = -\frac52$ için $\frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Gamma(s) \, x^{-s} \, ds$, $x > 0$'ın hangi fonksiyonudur?
:::

::: exercise exr:melh-indicator {level=1}
1. $[0, 1]$'in $(0, \infty)$ üzerindeki gösterge fonksiyonu $f$'nin dönüşümünü ve $0 < \alpha < \beta$ olan $[\alpha, \beta]$'nın gösterge fonksiyonunun dönüşümünü bulun. Şeritler nedir?
2. İkinci fonksiyonun dönüşümü bir tam fonksiyondur. Kutup nereye gitti?
3. Hangi fonksiyonun dönüşümü $\operatorname{Re} s > 0$ için $\frac{1}{s^2}$'dir? Çarpım kuralını kullanın.
:::

::: exercise exr:melh-log {level=2}
1. $\ln(1 + x)$'in dönüşümünün $-1 < \operatorname{Re} s < 0$ için $\frac{\pi}{s \sin \pi s}$ olduğunu gösterin.
2. $\arctan x$'in dönüşümünü ve temel şeridini bulun.
3. $x \to \infty$ iken $\ln(1 + x)$'in ve $\arctan x$'in açılımlarına hangi kutuplar aittir? İlk iki terimi onlardan bulun.
:::

::: exercise exr:melh-weighted {level=2}
$x \to 0+$ iken $\sum_{n \ge 1} n \, e^{-n^2 x} = \frac{1}{2x} - \frac{1}{12} - \frac{x}{120} + O(x^2)$ olduğunu gösterin. Sonraki terim nedir? @ex:melh-theta içindeki açılım durduğu hâlde bu açılım neden durmaz?
:::

::: exercise exr:melh-beta {level=2}
$b > 0$ olsun, $f(x) = x^b e^{-x}$ olsun ve $0 < x < 1$ için $g(x) = (1 - x)^{b-1}$, $x \ge 1$ için $g(x) = 0$ olsun. $\int_0^\infty f(y) \, g(\frac xy) \, \frac{dy}{y}$ çarpımını hesaplayın ve $\operatorname{Re} s > 0$ için $B(s, b) = \frac{\Gamma(s) \Gamma(b)}{\Gamma(s + b)}$ formülünü çıkarın.
:::

::: exercise exr:melh-self {level=2}
$\nu > -1$ olsun ve $y > 0$ için $F(y) = \int_0^\infty x^{\nu+1} e^{-x^2/2} J_\nu(xy) \, dx$ olsun.

1. Bu bölümün teoremini kullanmayın. İntegral altında bir türevle $\big( y^{-\nu} F(y) \big)' = -y \cdot y^{-\nu} F(y)$ olduğunu gösterin ve $F$'yi bulun.
2. $p > 0$ için $x^\nu e^{-px^2/2}$'nin $\nu$. mertebeden Hankel dönüşümünü bulun.
:::

::: exercise exr:melh-bessel {level=2}
$\nu > -1$ olsun. $J_\nu$'nün Mellin dönüşümünü arıyoruz:
$$ \int_0^\infty x^{s-1} J_\nu(x) \, dx = 2^{s-1} \, \frac{\Gamma\big( \frac{\nu + s}{2} \big)}{\Gamma\big( 1 + \frac{\nu - s}{2} \big)} . $$ {#eq:melh-bessel-transform}

1. @exr:melh-self alıştırmasının 2. maddesinde $y = 1$ alın, $p^{w-1}$ ile çarpın ve $p$ üzerinden integral alın. @eq:melh-bessel-transform eşitliğini $-\nu < \operatorname{Re} s < \frac12$ için, mutlak yakınsaklıkla, ispatlayın.
2. $\big( x^{\nu+1} J_{\nu+1} \big)' = x^{\nu+1} J_\nu$ ile, @eq:melh-bessel-transform eşitliğinin $-\nu < \operatorname{Re} s < \frac32$ için has olmayan bir integral olarak geçerli olduğunu gösterin.
3. $\nu = 0$ ve $s = \frac32$ olsun. İntegral yakınsamaz. $\int_0^\infty e^{-\delta x} \sqrt x \, J_0(x) \, dx$'in, $\delta \to 0+$ iken, yine de @eq:melh-bessel-transform eşitliğinin sağ tarafına yakınsadığını gösterin.
:::

::: exercise exr:melh-j-zero {level=2}
1. $t \to \infty$ iken $\int_0^t J_0(x) \, dx$'in bir limiti olduğunu gösterin ve limiti @eq:lopc-bessel ve @prop:lopc-limits ile bulun.
2. $y > 0$ için $\int_0^\infty J_0(xy) \, dx = \frac1y$ olduğunu çıkarın. Hangi fonksiyon bu anlamda kendi 0. mertebeden Hankel dönüşümüdür? Bu fonksiyon $L^2((0, \infty), x \, dx)$'te midir?
3. Her $n \ge 1$ tam sayısı için $\int_0^\infty J_n(x) \, dx$'i bulun.
:::

::: exercise exr:melh-space {level=2}
$f(x) = F(|x|)$, $L^2(\mathbb{R}^3)$'te olsun ve $\varrho = |\xi|$ olsun.

1. Ayrıca $\int_0^\infty |F(r)| \, r \, dr < \infty$ olsun. @cor:melh-radial ile, hemen her $\xi$ için $\hat f(\xi) = \frac{2}{\varrho} \int_0^\infty F(r) \sin(2\pi r \varrho) \, r \, dr$ olduğunu gösterin. Plancherel teoremi, yarı doğru üzerindeki $r F(r)$ fonksiyonu için hangi formüldür?
2. Formülü $F(r) = e^{-r}$ için kontrol edin: $\hat f$'yi ve Plancherel teoreminin iki tarafını hesaplayın.
:::

::: exercise exr:melh-binomial {level=2}
$a > 0$ olsun. @thm:melh-ramanujan ile, $(1 + x)^{-a}$'nın dönüşümünün $0 < \operatorname{Re} s < a$ için $\frac{\Gamma(s) \, \Gamma(a - s)}{\Gamma(a)}$ olduğunu gösterin.
:::

::: exercise exr:melh-log-periodic {level=3}
$x > 0$ için $S(x) = \sum_{k \ge 0} \frac{x}{x + 2^k}$ olsun. Her $\sigma < 1$ için şunu gösterin:
$$ S(x) = \frac{\ln x}{\ln 2} + \frac12 + P \Big( \frac{\ln x}{\ln 2} \Big) + O(x^{-\sigma}) \quad (x \to \infty) , \qquad P(v) = \frac{2\pi}{\ln 2} \sum_{j=1}^\infty \frac{\sin 2\pi jv}{\sinh(2\pi^2 j/\ln 2)} . $$ {#eq:melh-log-periodic}
:::

::: exercise exr:melh-weber {level=3}
$\nu > -1$ ve $a, b, p > 0$ olsun. Weber formülünü ispatlayın:
$$ \int_0^\infty e^{-p^2 x^2} J_\nu(ax) \, J_\nu(bx) \, x \, dx = \frac{1}{2p^2} \, \exp \Big( {-\frac{a^2 + b^2}{4p^2}} \Big) \, I_\nu \Big( \frac{ab}{2p^2} \Big) , $$ {#eq:melh-weber}
burada $I_\nu$ modifiye Bessel fonksiyonudur (@eq:bsfn-i-series).

1. İki kuvvet serisini de yerine koyun ve sol tarafı $A = \frac{a^2}{4p^2}$ ve $B = \frac{b^2}{4p^2}$'ye göre bir çift seri olarak yazın.
2. Katsayıları sağ tarafınkilerle karşılaştırın. @cor:hygf-vandermonde sonucunu kullanın.
3. $b^\nu$'ye bölün ve $b \to 0+$ yapın. Hangi formülü elde edersiniz?
:::

::: exercise exr:melh-muntz {level=3}
$f$, $[0, \infty)$ üzerinde sürekli türevlenebilir olsun ve en az bir $\alpha > 1$ ile, $x \to \infty$ iken $f(x) = O(x^{-\alpha})$ ve $f'(x) = O(x^{-\alpha})$ olsun. $I = \int_0^\infty f(t) \, dt$ olsun. Müntz formülünü ispatlayın:
$$ \zeta(s) \, f^*(s) = \int_0^\infty x^{s-1} \Big( \sum_{n=1}^\infty f(nx) - \frac Ix \Big) dx \qquad (0 < \operatorname{Re} s < 1) , $$ {#eq:melh-muntz}
burada yakınsaklık mutlaktır. Formül $f(x) = e^{-x}$ için ne söyler?

*İpucu.* Önce $\big| x \sum_{n \ge 1} f(nx) - I \big| \le x \int_0^\infty |f'(t)| \, dt$ olduğunu gösterin.
:::

::: exercise exr:melh-eta {level=4 source=hardyramanujan1918}
$x > 0$ için $L(x) = \sum_{n=1}^\infty \ln(1 - e^{-nx})$ olsun. $e^{-L(x)}$ fonksiyonu, tam sayı bölüntülerinin sayılarını üretir ve Hardy ile Ramanujan onun $x = 0$ yakınındaki davranışından başlarlar [@hardyramanujan1918].

1. $\operatorname{Re} s > 1$ için $L^*(s) = -\Gamma(s) \, \zeta(s) \, \zeta(s + 1)$ olduğunu gösterin ve devamın bütün kutuplarını bulun.
2. $\zeta'(0) = -\frac12 \ln 2\pi$'yi @eq:gz-asymmetric eşitliğinden hesaplayın.
3. Her $M > 0$ için şunu gösterin:
$$ L(x) = -\frac{\pi^2}{6x} + \frac12 \ln \frac{2\pi}{x} + \frac{x}{24} + O(x^M) \qquad (x \to 0+) . $$ {#eq:melh-eta}
4. Hatanın tam olarak $L \big( \frac{4\pi^2}{x} \big)$ olduğunu gösterin. Buna göre $x = 1$ için hata ne kadar büyüktür?
:::

::: exercise exr:melh-compute {level=2 compute=true}
1. @eq:melh-log-periodic içindeki $P$ fonksiyonunun ve @eq:melh-binary içindeki $P$ fonksiyonunun $\max |P|$ genliğini 10 basamakla hesaplayın.
2. $S(x)$'i ve $B(x)$'i, bir periyodun sekiz noktasında, yeterince basamakla, doğrudan toplamlardan hesaplayın. İki $P$ fonksiyonunu 53 ikili basamaklı aritmetikte görebilir misiniz?
:::

::: exercise exr:melh-lean {level=1 lean=true}
Mathlib, $f : \mathbb{R} \to \mathbb{C}$'nin $s$'deki Mellin dönüşümünü `mellin f s` olarak yazar. Lean'de, kütüphanenin bir lemmasıyla, $\lambda > 0$ için $\int_0^\infty f(\lambda x) \, x^{s-1} \, dx = \lambda^{-s} f^*(s)$ olduğunu ispatlayın. $\operatorname{Re} s > 0$ için $e^{-\lambda x}$'in dönüşümünün $\lambda^{-s} \, \Gamma(s)$ olduğunu çıkarın.
:::

## Konuşalım

- Bir fonksiyon ve onun Mellin dönüşümü aynı bilgiyi içerir. $f$ hakkındaki hangi sorular $f^*$ tarafında daha kolaydır, hangileri daha zordur?
- @ex:melh-binary içindeki periyodik terimin büyüklüğü $10^{-6}$'dır. Böyle bir terim ne zaman önemlidir? Elinizde toplamın yalnızca bir tablosu olsaydı onu nasıl bulurdunuz?
- Ramanujan ana teoremi, koşullu bir ispatı ortaya çıkmadan önce, integral bulmak için bir kural olarak kullandı. Böyle bir kural neye yarar ve kullanıldıktan sonra ne yapılmalıdır?
