---
title: Kullanımlar ve çok değişkenli durum
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/03-sdpt-laplace-use.md
source_hash: "2fa20f77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç integral

::: example ex:sdpt-stirling (Yeniden Stirling formülü)
$x > 0$ için Euler integralinde $t = xs$ koyarız:
$$ \Gamma(x + 1) = \int_0^\infty t^x e^{-t} \, dt = x^{x+1} \int_0^\infty e^{-x(s - \ln s)} \, ds . $$ {#eq:sdpt-gamma}
$\varphi(s) = s - \ln s$ fonksiyonunun minimumu $s = 1$'dedir ve $\varphi(1) = 1$, $\varphi_2 = 1$, $\varphi_3 = -2$, $\varphi_4 = 6$'dır. $g = 1$ ile @eq:sdpt-correction gereğince $A = -\frac68 + \frac{20}{24} = \frac1{12}$'dir. Demek ki @cor:sdpt-interior şunu verir:
$$ \Gamma(x + 1) = \sqrt{2\pi x} \; x^x e^{-x} \Big( 1 + \frac{1}{12x} + O \Big( \frac1{x^2} \Big) \Big) \qquad (x \to \infty) . $$ {#eq:sdpt-stirling}
Bu, Stirling serisinin ilk terimleriyle uyuşur (@thm:eums-stirling). $x = 10$ için $10!$'in $\sqrt{20\pi} \, 10^{10} e^{-10}$'a oranı $1.00836536$'dır ve $1 + \frac{1}{120} = 1.00833333$'tür.
:::

::: example ex:sdpt-binomial (Ortadaki binom katsayısı)
$\binom{2n}{n}$ sayısı $(e^{i\theta} + e^{-i\theta})^{2n} = (2 \cos\theta)^{2n}$'nin sabit terimidir. Bir periyot üzerinde integral alırız. $\cos^{2n} \theta$ fonksiyonunun periyodu $\pi$'dir, dolayısıyla
$$ \binom{2n}{n} = \frac{4^n}{\pi} \int_{-\pi/2}^{\pi/2} \cos^{2n} \theta \, d\theta . $$ {#eq:sdpt-binomial}
Burada $x = n$ ve $\varphi(\theta) = -2 \ln \cos\theta = \theta^2 + \frac{\theta^4}6 + \cdots$'dır, dolayısıyla $\varphi_2 = 2$, $\varphi_3 = 0$ ve $\varphi_4 = 4$'tür. O zaman $A = -\frac{4}{32} = -\frac18$ ve
$$ \binom{2n}{n} = \frac{4^n}{\sqrt{\pi n}} \Big( 1 - \frac{1}{8n} + O \Big( \frac{1}{n^2} \Big) \Big) . $$ {#eq:sdpt-binomial-form}
$n = 50$ için $\binom{100}{50}$'nin $\frac{4^{50}}{\sqrt{50\pi}}$'ye oranı $0.99750316$'dır ve $1 - \frac{1}{400} = 0.9975$'tir.
:::

::: example ex:sdpt-cos-integral (Simetrili bir uç noktada minimum)
$B(x) = \int_0^\pi e^{x \cos t} \, dt$ olsun. $\varphi(t) = -\cos t$'nin minimumu 0 uç noktasındadır. İntegrand çifttir, dolayısıyla $B(x)$, $(-\pi, \pi)$ üzerindeki integralin yarısıdır. Orada $\varphi_2 = 1$, $\varphi_3 = 0$ ve $\varphi_4 = -1$'dir, dolayısıyla $A = \frac18$ ve
$$ \int_0^\pi e^{x \cos t} \, dt = \sqrt{\frac{\pi}{2x}} \; e^x \Big( 1 + \frac{1}{8x} + O \Big( \frac{1}{x^2} \Big) \Big) . $$ {#eq:sdpt-cos-integral}
$x = 10$'da $B(10)$'un $\sqrt{\frac{\pi}{20}} \, e^{10}$'a oranı $1.013291$'dir ve tek düzeltme $1.0125$ verir. Parantezin sonraki terimi $\frac{9}{128x^2} = 0.000703$'tür. Bölüm 9'da $\frac1\pi B(x)$ fonksiyonu bir Bessel fonksiyonudur.
:::

## Legendre polinomları için Laplace integrali

Laplace yöntemi, büyük bir üs içeren bir integral gerektirir. [[legendre-polynomial-ode|Legendre polinomları]] $P_n$ (@def:frob-legendre-poly) $n$ mertebeli türevlerle verilir. Cauchy formülü bunları bir integrale dönüştürür.

::: proposition prop:sdpt-legendre-integral (Legendre polinomları için Laplace integrali) {lean="none: Mathlib has the polynomials but not this integral"}
$n \ge 0$ ve $x \in \mathbb{C}$ olsun ve $r$, $r^2 = x^2 - 1$ olan iki sayıdan biri olsun. O zaman
$$ P_n(x) = \frac1\pi \int_0^\pi \big( x + r \cos\theta \big)^n \, d\theta . $$ {#eq:sdpt-legendre-integral}
:::

::: proof
$x = \pm 1$ için $r = 0$'dır ve $P_n(-1) = (-1)^n$ olduğundan iki taraf da $x^n$'dir. $x \ne \pm 1$ olsun. Rodrigues formülü (@prop:frob-rodrigues) ve $|t - x| = |r|$ çemberi üzerinde türevler için Cauchy formülü (@thm:cif-derivative-formula) gereğince
$$ P_n(x) = \frac{1}{2^n} \cdot \frac{1}{2\pi i} \oint \frac{(t^2 - 1)^n}{(t - x)^{n+1}} \, dt . $$
$-\pi \le \theta \le \pi$ ile $t = x + r e^{i\theta}$ yazarız. Bu, çemberi pozitif yönde bir kez dolanır ve $\frac{dt}{t - x} = i \, d\theta$'dır. $x^2 - 1 = r^2$ ile şunu elde ederiz:
$$ t^2 - 1 = r^2 + 2xr e^{i\theta} + r^2 e^{2i\theta} = 2r e^{i\theta} \big( x + r \cos\theta \big) , $$
Dolayısıyla $\frac{t^2 - 1}{2(t - x)} = x + r \cos\theta$'dır. İntegral $\frac{1}{2\pi} \int_{-\pi}^\pi (x + r \cos\theta)^n \, d\theta$'dır ve integrand $\theta$'ya göre çifttir.
:::

$r$'nin iki değeri aynı integrali verir, çünkü $\theta \mapsto \pi - \theta$, $\cos\theta$'nın işaretini değiştirir. $x = \cosh a > 1$ ve $r = \sinh a$ için integrand pozitiftir, maksimumu $\theta = 0$'dadır ve Laplace yöntemi uygulanır. @exr:sdpt-legendre-large bunu yapar. $x = \cos\alpha \in (-1, 1)$ için $x + r\cos\theta$ sayısı karmaşıktır ve modülü $\sqrt{\cos^2 \alpha + \sin^2 \alpha \cos^2 \theta}$ en çok 1'dir. Demek ki $[-1, 1]$ üzerinde $|P_n(x)| \le 1$'dir.

## Çok değişkenli durum

$\mathbb{R}^d$'de tepe, $d$ değişkenli bir Gauss fonksiyonu olur. Yalnızca baş terimi istiyoruz. Buna karşılık $\varphi$ ve $g$ üzerindeki varsayımlar zayıftır. $\varphi$'nin [[hessian-matrix|Hesse matrisi]], ikinci kısmi türevlerinin matrisidir.

::: theorem thm:sdpt-laplace-many (Çok değişkenli Laplace yöntemi) {lean="none: Mathlib has the Gaussian integral of a quadratic form but no method of Laplace"}
$\varphi \colon \mathbb{R}^d \to \mathbb{R}$ ve $g \colon \mathbb{R}^d \to \mathbb{C}$ ölçülebilir olsun, $x \ge x_0$ için $\int |g| \, e^{-x\varphi} \, dt < \infty$ olsun ve $c \in \mathbb{R}^d$ olsun. Şunları varsayalım:

1. Her $\delta > 0$ için $\varphi$'nin $|t - c| \ge \delta$ üzerindeki infimumu $\varphi(c)$'den büyüktür.
2. $c$ yakınında $\varphi$ fonksiyonu iki kez sürekli türevlenebilirdir ve $c$'deki $H$ Hesse matrisi pozitif tanımlıdır.
3. $g$ fonksiyonu $c$'de süreklidir.

O zaman
$$ x^{d/2} \, e^{x\varphi(c)} \int_{\mathbb{R}^d} g(t) \, e^{-x\varphi(t)} \, dt \to \frac{(2\pi)^{d/2}}{\sqrt{\det H}} \, g(c) \qquad (x \to \infty) . $$ {#eq:sdpt-many}
:::

::: proof
$c = 0$ ve $\varphi(0) = 0$ alabiliriz. Birinci koşul gereğince 0, $\varphi$'nin bir minimumudur, dolayısıyla $\varphi$'nin 0'daki gradyanı 0'dır. $\lambda > 0$, $H$'nin en küçük özdeğeri olsun. Taylor formülü gereğince $t \to 0$ iken $\varphi(t) = \frac12 t^{\mathsf T} H t + o(|t|^2)$'dir ve $t^{\mathsf T} H t \ge \lambda |t|^2$'dir. Demek ki şunu sağlayan bir $\delta > 0$ vardır:
$$ \varphi(t) \ge \tfrac14 \lambda |t|^2 \quad \text{ve} \quad |g(t)| \le |g(0)| + 1 \qquad \text{şunlar için: } |t| \le \delta . $$

*Yuvarın dışında.* $m = \inf_{|t| \ge \delta} \varphi > 0$ olsun. $x \ge x_0$ için $|t| \ge \delta$ üzerindeki integral en çok $e^{-(x - x_0) m} \int |g| \, e^{-x_0 \varphi} \, dt$'dir. $x^{d/2}$ ile çarpıldığında bu, 0'a yakınsar.

*Yuvarın içinde.* $t = \frac{s}{\sqrt x}$ koyarız:
$$ x^{d/2} \int_{|t| \le \delta} g(t) \, e^{-x\varphi(t)} \, dt = \int_{|s| \le \delta \sqrt x} g \Big( \frac{s}{\sqrt x} \Big) \, e^{-x \varphi(s/\sqrt x)} \, ds . $$
Sabit bir $s$ için integrand $g(0) \, e^{-s^{\mathsf T} H s / 2}$'ye yakınsar ve modülü en çok $(|g(0)| + 1) \, e^{-\lambda |s|^2/4}$'tür. @thm:mct-dominated gereğince limit $g(0) \int e^{-s^{\mathsf T} H s/2} \, ds$'dir.

*Gauss integrali.* @prop:gaussian-integral-rn önermesini, determinantı $2^{-d} \det H$ olan $\frac12 H$ matrisiyle kullanırız. İntegral $\frac{(2\pi)^{d/2}}{\sqrt{\det H}}$'dir.
:::

::: example ex:sdpt-trinomial (Üç eşit parça)
Euler'in beta integralinin, $u, v > 0$ ve $u + v < 1$ olan $(u, v)$ noktalarının $D$ üçgeni için bir biçimi vardır. $w = 1 - u - v$ ile
$$ \iint_D (uvw)^n \, du \, dv = \frac{(n!)^3}{(3n + 2)!} . $$
Bunu görmek için $v = (1 - u) s$ koyun ve @prop:gz-beta-gamma önermesini iki kez kullanın. $D$'nin dışında $g = 0$ ve $\varphi = 4 \ln 3$ koyarız. Burada $\varphi = -\ln(uvw)$, $u = v = w = \frac13$'te en küçüktür ve orada $\varphi = 3 \ln 3$'tür. Oradaki ikinci türevler $\varphi_{uu} = \varphi_{vv} = \frac{1}{u^2} + \frac{1}{w^2} = 18$ ve $\varphi_{uv} = \frac{1}{w^2} = 9$'dur. Demek ki $\det H = 243$'tür ve integral $27^{-n} \, \frac{2\pi}{9\sqrt3 \, n}$'ye asimptotiktir. $(3n + 2)(3n + 1) \sim 9n^2$ olduğundan
$$ \frac{(3n)!}{(n!)^3} \sim \frac{\sqrt 3}{2\pi n} \, 27^n . $$ {#eq:sdpt-trinomial}
$n = 10$ için sol taraf $5\,550\,996\,791\,340$'tır ve sağ taraf $\%2.2$ daha büyüktür.
:::

::: check chk:sdpt-laplace-use
1. @eq:sdpt-binomial-form açılımını ilk düzeltmesiyle elde etmek için @eq:sdpt-stirling formülünü üç kez kullanın.
2. @eq:sdpt-legendre-integral eşitliğini $n = 2$ için kontrol edin.
3. @thm:sdpt-laplace-many, $\mathbb{R}^2$ üzerindeki $\iint e^{-x(u^2 + uv + v^2)} \, du \, dv$ için ne verir? Sonuç kesin midir?
:::
