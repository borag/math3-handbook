---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/exercises.md
source_hash: "d749d622"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gmfn-values {level=1}
$\Gamma(\frac12) = \sqrt\pi$'den $\Gamma(\frac72)$ ve $\Gamma(-\frac32)$'yi hesaplayın.
:::

::: exercise exr:gmfn-quartic-integral {level=1}
$\int_0^1 \frac{dx}{\sqrt{1 - x^4}} = \frac14 B(\frac14, \frac12) = \frac{\Gamma(1/4)^2}{4 \sqrt{2\pi}}$ olduğunu gösterin ve bu sayıyı $\Gamma(\frac14) = 3.6256099$'dan hesaplayın.
:::

::: exercise exr:gmfn-product-log-convex {level=1}
1. $f$ ve $g$, bir $I$ aralığı üzerinde logaritmik dışbükey olsun ve $c > 0$ olsun. $fg$ ve $x \mapsto c^x f(x)$'in logaritmik dışbükey olduğunu gösterin.
2. $1/f$'nin logaritmik dışbükey olmadığı logaritmik dışbükey bir $f$ fonksiyonu verin.
:::

::: exercise exr:gmfn-digamma-half-integers {level=1}
Her $n \ge 0$ tam sayısı için $\psi(n + \frac12) = -\gamma - 2 \ln 2 + 2 \sum_{k=1}^{n} \frac{1}{2k - 1}$ olduğunu gösterin ve $\psi(\frac72)$'yi hesaplayın.
:::

::: exercise exr:gmfn-sum-log-convex {level=2}
1. $a, b, c, d > 0$ ve $0 \le \lambda \le 1$ olsun. $a^\lambda b^{1-\lambda} + c^\lambda d^{1-\lambda} \le (a + c)^\lambda (b + d)^{1-\lambda}$ olduğunu gösterin.
2. Bir aralık üzerinde logaritmik dışbükey iki fonksiyonun toplamının logaritmik dışbükey olduğunu çıkarın.
3. Logaritmik dışbükey fonksiyonlardan oluşan bir dizinin limitinin, pozitifse, logaritmik dışbükey olduğunu çıkarın. Bu, @prop:gmfn-gamma-log-convex önermesinin Hölder eşitsizliği kullanmayan bir ispatını nasıl verir?
:::

::: exercise exr:gmfn-log-integral {level=2}
1. $\int_0^\infty e^{-t} \ln t \, dt = -\gamma$ olduğunu gösterin.
2. $\int_0^\infty e^{-t} (\ln t)^2 \, dt = \gamma^2 + \frac{\pi^2}{6}$ olduğunu gösterin.
3. Madde 1'den $\gamma = \int_0^1 \frac{1 - e^{-t}}{t} \, dt - \int_1^\infty \frac{e^{-t}}{t} \, dt$ olduğunu çıkarın.
:::

::: exercise exr:gmfn-raabe {level=2}
1. $\int_0^1 \ln \sin \pi x \, dx = -\ln 2$ olduğunu gösterin. $\sin \pi x = 2 \sin \frac{\pi x}{2} \cos \frac{\pi x}{2}$ eşitliğini kullanın.
2. $\int_0^1 \ln \Gamma(x) \, dx = \frac12 \ln 2\pi$ olduğunu gösterin.
3. $x > 0$ için Raabe formülü $\int_x^{x+1} \ln \Gamma(t) \, dt = x \ln x - x + \frac12 \ln 2\pi$'yi çıkarın.
:::

::: exercise exr:gmfn-cosine-product {level=2}
Her $z \in \mathbb{C}$ için $\prod_{n=0}^{\infty} \Big( 1 - \frac{z^2}{(n + \frac12)^2} \Big)$ çarpımını @thm:gmfn-rational-product ile hesaplayın. Cevabı gama fonksiyonu olmadan verin.
:::

::: exercise exr:gmfn-odd-series {level=2}
$\sum_{n=0}^{\infty} \frac{1}{(2n + 1)(4n + 1)}$ toplamını hesaplayın.
:::

::: exercise exr:gmfn-digamma-shape {level=2}
1. $\psi$'nin $(0, \infty)$ üzerinde kesin artan ve kesin içbükey olduğunu gösterin.
2. $x > 0$ için $\psi'(x) > \frac1x$ olduğunu gösterin.
3. $\varepsilon = 0.005$ olsun. $(0, \infty)$ üzerinde $(1 - \varepsilon)(\psi^2 + \psi') > \varepsilon (4\pi |\psi| + 4\pi^2)$ olduğunu gösterin. @pit:gmfn-convex-not-enough içindeki $f$ fonksiyonunun dışbükey olduğunu çıkarın. $x \le 4$ ve $x \ge 4$ durumlarını ayrı ayrı ele alın.
:::

::: exercise exr:gmfn-p-ellipsoids {level=2}
1. $p > 0$ ve $r_1, \dots, r_d > 0$ olsun. $\sum_i |x_i / r_i|^p \le 1$ kümesinin hacmini bulun.
2. $p_1, \dots, p_d > 0$ olsun. $\sum_i |x_i|^{p_i} \le 1$ kümesinin hacminin $\prod_i 2\Gamma(1 + \frac{1}{p_i}) \, / \, \Gamma \big( 1 + \sum_i \frac{1}{p_i} \big)$ olduğunu gösterin.
3. $x^2 + y^4 \le 1$ kümesinin alanını hesaplayın ve tek değişkenli bir integralle kontrol edin.
:::

::: exercise exr:gmfn-modulus {level=2}
$x > 0$ ve $y \in \mathbb{R}$ olsun.

1. $|\Gamma(x + iy)| \le \Gamma(x)$ olduğunu gösterin.
2. $\frac{\Gamma(x)^2}{|\Gamma(x + iy)|^2} = \prod_{n=0}^{\infty} \Big( 1 + \frac{y^2}{(x + n)^2} \Big)$ olduğunu gösterin. 1. maddedeki eşitsizlik ne zaman bir eşitliktir?
:::

::: exercise exr:gmfn-entire-solutions {level=3}
1. $F$, her $z$ için $F(z + 1) = z F(z)$ olan bir tam fonksiyon olsun. $P$ periyodu 1 olan ve bütün tam sayılarda 0 olan bir tam fonksiyon olmak üzere $F = \Gamma P$ olduğunu gösterin.
2. Böyle her $P$'nin bu yolla tam fonksiyon olan bir $F$ çözümü verdiğini gösterin.
3. $F$, $1 \le \operatorname{Re} z < 2$ şeridinde sınırlı olan ve tam fonksiyon olan bir çözüm olsun. @thm:gmfn-wielandt, $F$ hakkında ne söyler?
:::

::: exercise exr:gmfn-gauss-error {level=3}
$x > 0$ sabit olsun.

1. $\Gamma(x) / L_n(x) = \prod_{k=n+1}^{\infty} \big( 1 - \frac1k \big)^{-x} \big( 1 + \frac xk \big)^{-1}$ olduğunu gösterin.
2. $n \to \infty$ iken $\Gamma(x) = L_n(x) \Big( 1 + \frac{x(x + 1)}{2n} + O \big( \frac{1}{n^2} \big) \Big)$ olduğunu gösterin; burada $O$'nun sabiti $x$'e bağlıdır.
3. $L_{100}(\frac12)$'yi 2. maddedeki düzeltmeyle hesaplayın ve hatayı @ex:gmfn-gamma-half örneğindeki hatalarla karşılaştırın.
:::

::: exercise exr:gmfn-kummer {level=3}
Kummer, $\ln \Gamma$'nın Fourier serisini buldu [@kummer1847b]: $0 < x < 1$ için
$$ \ln \Gamma(x) = \frac12 \ln 2\pi + \sum_{n=1}^{\infty} \frac{\cos 2\pi n x}{2n} + \sum_{n=1}^{\infty} \frac{\gamma + \ln 2\pi n}{\pi n} \sin 2\pi n x . $$ {#eq:gmfn-kummer}

1. $(0, 1)$ üzerinde $\ln \Gamma$ olan 1 periyotlu fonksiyonun Fourier serisinin her $x \in (0, 1)$'de $\ln \Gamma(x)$'e yakınsadığını gösterin. Sabit terimi bulun.
2. Kosinüslerin katsayılarını bulun. $\ln \Gamma(x) + \ln \Gamma(1 - x)$'i ve $\cot \pi x \, \sin 2\pi n x = 1 + 2 \sum_{k=1}^{n-1} \cos 2\pi k x + \cos 2\pi n x$ özdeşliğini kullanın.
3. $\int_0^1 \frac{1 - \cos v}{v} \, dv - \int_1^\infty \frac{\cos v}{v} \, dv = \gamma$ olduğunu gösterin; burada ikinci integral has olmayan bir integraldir. @exr:gmfn-log-integral alıştırmasının 3. maddesiyle karşılaştırın ve $e^{iz}/z$'nin, dairesel bir halkanın dörtte birinin sınırı üzerindeki integralini alın.
4. $\ln \Gamma(x) = -\gamma x - \ln x + \sum_{k \ge 1} \big( \frac xk - \ln (1 + \frac xk) \big)$ eşitliğinden sinüslerin katsayılarını bulun.
:::

::: exercise exr:gmfn-lemniscate {level=4 source=olver2026}
$0 \le k < 1$ için $K(k) = \int_0^{\pi/2} \frac{d\theta}{\sqrt{1 - k^2 \sin^2 \theta}}$ olsun.

1. $K(\frac{1}{\sqrt2}) = \sqrt2 \int_0^1 \frac{dx}{\sqrt{1 - x^4}}$ olduğunu gösterin ve $K(\frac{1}{\sqrt2}) = \frac{\Gamma(1/4)^2}{4 \sqrt\pi} = 1.8540746773$ olduğunu çıkarın.
2. $1$ ile $\frac{1}{\sqrt2}$'nin aritmetik-geometrik ortalamasının $\frac{2 \pi^{3/2}}{\Gamma(1/4)^2}$ olduğunu çıkarın.
3. $\Gamma(\frac14)$'ü aritmetik-geometrik ortalamanın üç adımıyla 10 basamağa kadar hesaplayın.
:::

::: exercise exr:gmfn-contour-compute {level=2 compute=true}
$1/\Gamma(z) = -5.41664322231 - 6.03321714871 \, i$ olan $z = 2 + 3i$ için @eq:gmfn-contour-rule kuralını kullanın.

1. $\mu = \frac{\pi n}{24}$ ve $h = \frac6n$ ile $n = 8, 16, 24, 32$ için hatayı hesaplayın.
2. $n = 24$ için hatayı $\mu = 5.45$ ve $h = 0.185$ ile hesaplayın. Sonra adımları $\mu$ için $0.05$, $h$ için $0.005$ olan bir ızgarada daha iyi bir çift bulmaya çalışın.
3. $\mu = \pi$ ve $h = \frac14$ sabitleyin ve $n$'yi büyütün. Hata neden yaklaşık $2 \cdot 10^{-7}$'de durur?
:::

::: exercise exr:gmfn-lean {level=2 lean=true}
$f \colon \mathbb{R} \to \mathbb{R}$, $f(1) = 1$ ve her $x > 0$ için $f(x + 1) = x f(x)$ olan bir fonksiyon olsun.

1. Her $n$ doğal sayısı için $f(n + 1) = n!$ olduğunu Lean'de ispatlayın. İspat bir tümevarımdır ve dışbükeylik kullanmaz.
2. $f$ ayrıca $(0, \infty)$ üzerinde pozitif ve $\ln f$ orada dışbükey olsun. $f(\frac12) = \sqrt\pi$ olduğunu `Real.eq_Gamma_of_log_convex` ve `Real.Gamma_one_half_eq` ile ispatlayın.
:::

## Konuşalım

1. Bohr ve Mollerup'un hipotezi gerçek eksendedir, Wielandt'ın hipotezi ise karmaşık düzlemin bir şeridindedir. Bir integral, bir sonsuz çarpım ve bir limit için hangisini kontrol etmek daha kolaydır?
2. Neden “$\Gamma$'nın logaritması” değil de “$\operatorname{Log} \Gamma$” deriz? Bir programın aynı hatayı yapabileceği başka bir fonksiyon bulun.
3. @sec:gmfn-computing kısmındaki üç yöntemin her birini hangi $z$ sayıları için kullanırdınız? 15 değil de 100 basamak gerekirse ne değişir?
