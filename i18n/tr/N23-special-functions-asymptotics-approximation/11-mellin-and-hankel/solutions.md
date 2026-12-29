---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/solutions.md
source_hash: "de92faa9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:melh-opening
1. $\Gamma$'nın $-5$'teki rezidüsü $-\frac{1}{120}$'dir. Demek ki terim $-\frac{1}{120} \cdot \frac{1}{252^2} \, x^5 = -\frac{x^5}{7620480}$'dir.
2. $D(x) = \sum_{n \ge 1} e^{-nx} = \frac{1}{e^x - 1} = \frac1x - \frac12 + \frac{x}{12} + O(x^3)$ elde ederiz. $\Gamma(s) \zeta(s) x^{-s}$'nin $1$, $0$ ve $-1$'deki rezidüleri $\frac1x$, $\zeta(0) = -\frac12$ ve $-\zeta(-1) \, x = \frac{x}{12}$'dir.
:::

::: answer chk:melh-transform
1. Birinci fonksiyon 0'da yaklaşık $x^2$, $\infty$'da yaklaşık $x^{-3}$'tür, dolayısıyla şerit $-2 < \operatorname{Re} s < 3$'tür. İkincisi 0'da her kuvvetten küçüktür ve $\infty$'da 1'e yakınsar, dolayısıyla şerit $\operatorname{Re} s < 0$'dır.
2. $f(\frac1x)$ kuralı gereğince $\operatorname{Re} s < 0$ için $\Gamma(-s)$'dir.
3. $c = 1$ ile birinci kural $\Gamma(s + 1)$ verir. İkincisi için $f(x) = e^{-x}$ ile $x e^{-x} = -x f'(x)$ yazarız ve $s \, \Gamma(s)$ elde ederiz. Bu aynı fonksiyondur.
:::

::: answer chk:melh-inversion
1. @pit:melh-strip gereğince, $\operatorname{Re} s = \frac12$ üzerinde $\frac{1}{1 + x}$, $\operatorname{Re} s = -\frac12$ üzerinde $-\frac{x}{1 + x}$'tir.
2. @thm:melh-parseval için $x^{2c-1} (1 + x)^{-2}$'nin integrallenebilir olması gerekir, yani $2c - 1 > -1$ ve $2c - 3 < -1$. Bu, $0 < c < 1$ demektir. @thm:melh-inversion teoreminin birinci koşulu aynı $c$'ler için, temel şeridin $c$'leri için, sağlanır.
3. Fonksiyon sürekli değildir ve $\frac1s$ düşey bir doğru üzerinde integrallenebilir değildir. Parseval formülü geçerlidir. $c = 1$ için $\int_0^1 x \, dx = \frac{1}{2\pi} \int_{-\infty}^\infty \frac{dt}{1 + t^2}$ der ve iki taraf da $\frac12$'dir.
:::

::: answer chk:melh-poles
1. @eq:melh-dictionary sözlüğünü $M = 1$ ile kullanırız. $s = 1$'de tekil kısmı $\frac{2}{s - 1}$ olan basit bir kutup vardır. $s = 0$'da tekil kısmı $\frac{3}{s^2} + \frac5s$ olan çift katlı bir kutup vardır.
2. $s = 0$ yakınında $\frac{\Gamma(s)}{s} = \frac{1}{s^2} - \frac{\gamma}{s} + O(1)$'dir, dolayısıyla $\frac{\Gamma(s)}{s} x^{-s}$'nin rezidüsü $-\ln x - \gamma$'dır. $s = -1$'de rezidü $\frac{-1}{-1} \, x = x$'tir. Demek ki $f(x) = -\ln x - \gamma + x + O(x^{3/2})$'dir. Sonraki kutup $-2$'dedir, dolayısıyla hata $O(x^2)$ bile olur.
3. $p = 2$ ile kural $\frac12 \Gamma \big( \frac s2 \big)$ verir. Kutuplar $0, -2, -4, \dots$'dir ve $1, x^2, x^4, \dots$ kuvvetlerini gösterirler. Üssü tek sayı olan kuvvetler bulunmaz.
:::

::: answer chk:melh-sums
1. $\operatorname{Re} s > 1$ için $\sum (-1)^{n-1} n^{-s} = (1 - 2^{1-s}) \, \zeta(s)$'dir, çünkü $n$'nin çift sayı olduğu terimler iki kez çıkarılır. Demek ki $G^*(s) = \Gamma(s) (1 - 2^{1-s}) \zeta(s)$'dir. $s = 1$'de $1 - 2^{1-s}$ çarpanı 0'dır ve kutup yok olur. Kutuplar $0, -1, -3, -5, \dots$'dir. Kapalı biçimde $G(x) = \frac{1}{e^x + 1}$'dir ve bunun $\frac1x$ terimi yoktur.
2. Dönüşüm $\operatorname{Re} s > 2$ için $\Gamma(s) \zeta(s) \zeta(s - 1)$'dir. 2'deki ve 1'deki kutupların rezidüleri $\Gamma(2) \zeta(2) = \frac{\pi^2}{6}$ ve $\Gamma(1) \zeta(0) = -\frac12$'dir. 0'daki rezidü $\zeta(0) \zeta(-1) = \frac{1}{24}$'tür. $n \ge 1$ için $-n$ ve $-n - 1$ sayılarından biri çift sayıdır, dolayısıyla $\zeta(-n) \zeta(-n - 1) = 0$'dır ve $-n$'de kutup yoktur. Sınırlar @prop:melh-divisors önermesinin ispatındaki gibidir.
3. Daha büyük olur. İlk terimin genliği $\frac{2}{\ln 10} \big| \Gamma \big( \frac{2\pi i}{\ln 10} \big) \big| = 0.0181$'dir. $\frac{2\pi i}{\ln 10}$ noktası 0'a $\frac{2\pi i}{\ln 2}$'den daha yakındır ve $\Gamma$ sanal eksen boyunca azalır.
:::

::: answer chk:melh-ramanujan
1. Seri $\sum \frac{(-x)^k}{2k + 1} = \frac{\arctan\sqrt x}{\sqrt x}$'tir. Her $\delta < \frac12$ için $\varphi$ fonksiyonu $\operatorname{Re} s > -\delta$'da sınırlıdır, dolayısıyla $P = A = 0$'dır. Dönüşüm $0 < \operatorname{Re} s < \frac12$ için $\frac{\pi}{(1 - 2s) \sin \pi s}$'dir.
2. $|2^{u + iv}| = e^{u \ln 2}$'dir, dolayısıyla $P = \ln 2$ ve $A = 0$'dır. Seri $0 < x < \frac12$ için $\Phi(x) = \frac{1}{1 + 2x}$'tir. $f(\lambda x)$ kuralı gereğince dönüşümü $2^{-s} \frac{\pi}{\sin \pi s}$'dir ve bu $\frac{\pi}{\sin \pi s} \varphi(-s)$'dir.
3. Hayır. $\Gamma(1 + u)$ her $P$ için $e^{Pu}$'dan hızlı büyür. $\sum k! \, (-x)^k$ serisi hiçbir $x > 0$ için yakınsamaz, dolayısıyla $\Phi$'yi tanımlamaz.
:::

::: answer chk:melh-hankel
1. $J_{1/2}(xy) \, x = \sqrt{\frac{2}{\pi y}} \, \sqrt x \, \sin xy$ olduğundan $\sqrt y \, \mathcal{H}_{1/2} f(y) = \sqrt{\frac2\pi} \int_0^\infty \sqrt x \, f(x) \sin(xy) \, dx$ elde ederiz. $\nu = -\frac12$ için sinüsün yerine kosinüs gelir. Bunlar $\sqrt x \, f(x)$'in sinüs ve kosinüs dönüşümleridir.
2. $x = \frac va$ ile $\mathcal{H}_\nu f_a(y) = \frac{1}{a^2} \mathcal{H}_\nu f \big( \frac ya \big)$ elde ederiz.
3. Fonksiyon $\nu = 0$ için $\phi_1$'dir. Demek ki dönüşüm $-e^{-y^2/2} (1 - y^2)$'dir.
:::

::: answer chk:melh-uses
1. @eq:melh-lipschitz eşitliğinin $a$'ya göre türevini alır ve işareti değiştiririz: $\int_0^\infty x \, e^{-ax} J_0(bx) \, dx = \frac{a}{(a^2 + b^2)^{3/2}}$. $a = 3$ ve $b = 4$ için bu $\frac{3}{125}$'tir.
2. $\int_0^\infty |f|^2 x \, dx = \int_0^\infty \frac{e^{-2ax}}{x} \, dx = \infty$ olduğundan teorem uygulanamaz. Öteki taraf $\int_0^\infty \frac{y}{a^2 + y^2} \, dy = \infty$'dur. Demek ki eşitlik $\infty = \infty$ der.
3. Birinci değer $\arcsin \frac12 = \frac\pi6$'dır. İkinci integralde $t = bx$ koyar ve $r = \frac1b$ ile @eq:melh-disc integralini elde ederiz. Demek ki değer ancak ve ancak $b \ge 1$ ise $\frac\pi2$'dir.
:::

::: answer chk:melh-computing
1. $\operatorname{Re} s = \frac12$ doğrusu üzerinde $f^* \big( \frac12 + i\tau \big) = \frac{\pi}{\cosh \pi\tau}$'dur. Demek ki hata $2 \sum_{m \ge 1} \frac{\pi}{\cosh(2\pi^2 m/h)}$'dir ve ilk terimi yaklaşık $4\pi \, e^{-2\pi^2/h}$'dir. Bu, @eq:melh-trapezoid-error ile uyuşur, çünkü $f$, $|{\operatorname{Arg} z}| < \pi$ için holomorftur ve sınır her $\alpha < \pi$ için geçerlidir.
2. Çekirdek $u + w$'ye bağlıdır ve $b_m$'de yalnızca $u_0 + w_0$ toplamı geçer. Başka bir $w_0$ ile dönüşümü başka $y$ noktalarında elde ederiz. $b_m$ sayıları değişir, iş aynı kalır.
3. Hayır. Gösterge fonksiyonunun $x = 1$'de bir sıçraması vardır, dolayısıyla bir sektörde holomorf olan bir fonksiyonun kısıtlaması değildir. Hata $h$ mertebesindedir, üstel olarak küçük değildir.
:::

::: answer chk:melh-link-dirichlet-series
1. Burada $\Lambda = \zeta$'dır. 1'deki kutup $x$'i, 0'daki kutup $\zeta(0) = -\frac12$'yi verir. $x$ tam sayı değilse toplam eksi $x$, $\lfloor x \rfloor - x$'tir ve bunun bir periyot üzerindeki ortalama değeri $-\frac12$'dir. Demek ki ikinci kutup hatanın ortalama değerini verir.
2. $\operatorname{Re} s > 0$ için $g^*(s) = \frac1s - \frac{1}{s + 1} = \frac{1}{s(s + 1)}$ elde ederiz. Bu, $\operatorname{Re} s = c$ doğrusu üzerinde integrallenebilirdir ve $\Lambda$ orada sınırlıdır. Toplam, @thm:melh-harmonic teoreminin 2. maddesi gereğince süreklidir. Demek ki @thm:melh-inversion uygulanabilir ve $\sum_{n < x} a_n \big( 1 - \frac nx \big) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Lambda(s) \, \frac{x^s}{s(s + 1)} \, ds$'dir.
:::

## Alıştırmalar

::: solution exr:melh-two
1. $\int_0^\infty e^{-x} x^{s-1} \, dx$ integrali $\Gamma(s)$ için Euler integralidir. Ancak ve ancak $\operatorname{Re} s > 0$ ise mutlak yakınsar, çünkü $e^{-x}$ 0'da 1'e yakındır ve $\infty$'da küçüktür.
2. $u = \frac{x}{1 + x}$ ile $x = \frac{u}{1 - u}$, $\frac{1}{1 + x} = 1 - u$ ve $dx = \frac{du}{(1 - u)^2}$'dir. Demek ki integral $\int_0^1 u^{s-1} (1 - u)^{-s} \, du = B(s, 1 - s)$'dir ve ancak ve ancak $0 < \operatorname{Re} s < 1$ ise mutlak yakınsar. @prop:gz-beta-gamma ve @thm:gz-reflection gereğince $\Gamma(s) \, \Gamma(1 - s) = \frac{\pi}{\sin \pi s}$'dir.
:::

::: solution exr:melh-rules
1. $y = \lambda x$ ile $\frac{dx}{x} = \frac{dy}{y}$ ve $x^s = \lambda^{-s} y^s$'dir, dolayısıyla dönüşüm aynı şeritle $\lambda^{-s} f^*(s)$'dir. $y = x^p$ ile, $(0, \infty)$ üzerinde ölçüler olarak, $\frac{dx}{x} = \frac{1}{|p|} \frac{dy}{y}$'dir ve $x^s = y^{s/p}$'dir. Demek ki dönüşüm $\frac{1}{|p|} f^* \big( \frac sp \big)$'dir. Şeridi $a < \operatorname{Re} \frac sp < b$ verir. Bu, $p > 0$ için $pa < \operatorname{Re} s < pb$, $p < 0$ için $pb < \operatorname{Re} s < pa$'dır.
2. $p = \frac12$ ile dönüşüm $\operatorname{Re} s > 0$ için $2 \, \Gamma(2s)$'dir. İntegral onun $s = 3$'teki değeridir, yani $2 \, \Gamma(6) = 240$'tır.
:::

::: solution exr:melh-strip
1. $g_0(x) = e^{-x} - 1$ olsun. 0'da yaklaşık $-x$, $\infty$'da yaklaşık $-1$'dir, dolayısıyla şeridi $-1 < \operatorname{Re} s < 0$'dır. $x g_0'(x) = -x e^{-x}$ fonksiyonunun dönüşümü $-\Gamma(s + 1)$'dir. $x f'(x)$ kuralı gereğince $-s \, g_0^*(s) = -\Gamma(s + 1)$'dir, dolayısıyla $g_0^*(s) = \Gamma(s)$'dir.
2. 0 yakınında $g_N$ fonksiyonu yaklaşık $\frac{(-x)^{N+1}}{(N + 1)!}$, $\infty$ yakınında yaklaşık $-\frac{(-x)^N}{N!}$'dir. Demek ki şerit $-N - 1 < \operatorname{Re} s < -N$'dir. $N \ge 1$ olsun. $g_N' = -g_{N-1}$'dir. Şeritteki $s$ için $s + 1$, $g_{N-1}$'in şeridindedir ve kural $-s \, g_N^*(s) = -g_{N-1}^*(s + 1)$ verir. Tümevarımla bu $-\Gamma(s + 1)$'dir ve $g_N^*(s) = \Gamma(s)$'dir.
3. Doğru, $g_2$'nin şeridindedir ve $\Gamma$ onun üzerinde integrallenebilirdir. @thm:melh-inversion gereğince fonksiyon $g_2(x) = e^{-x} - 1 + x - \frac{x^2}{2}$'dir.
:::

::: solution exr:melh-indicator
1. $\operatorname{Re} s > 0$ için $f^*(s) = \int_0^1 x^{s-1} \, dx = \frac1s$'dir. İkinci fonksiyon için dönüşüm $\frac{\beta^s - \alpha^s}{s}$'dir ve şerit bütün düzlemdir.
2. $s = 0$'da pay da 0'dır, dolayısıyla tekillik kaldırılabilirdir ve değer $\ln \frac\beta\alpha$'dır. İkinci fonksiyon 0 yakınında 0'dır. @eq:melh-dictionary gereğince 0'daki bir kutup, 0'daki açılımda sabit bir terim gerektirir.
3. Çarpım kuralı gereğince $\int_0^\infty f(y) \, f \big( \frac xy \big) \, \frac{dy}{y}$'dir. $x < 1$ için integrand $x \le y \le 1$ iken $\frac1y$, başka yerde 0'dır. Demek ki fonksiyon $0 < x < 1$ için $-\ln x$, $x \ge 1$ için 0'dır. Bu, @eq:melh-term-integral ile uyuşur.
:::

::: solution exr:melh-log
1. $\ln(1 + x)$ 0'da yaklaşık $x$ olduğundan ve $\infty$'da her $x^\varepsilon$ kuvvetinden yavaş büyüdüğünden, integral $-1 < \operatorname{Re} s < 0$ için yakınsar. $x f'(x) = \frac{x}{1 + x}$ fonksiyonunun dönüşümü, @pit:melh-strip gereğince, aynı şeritte $-\frac{\pi}{\sin \pi s}$'dir. $x f'(x)$ kuralı $-s f^*(s) = -\frac{\pi}{\sin \pi s}$ verir.
2. $f(x) = \arctan x$ için şerit yine $-1 < \operatorname{Re} s < 0$'dır. $x f'(x) = \frac{x}{1 + x^2}$ fonksiyonunun dönüşümü, $\frac{1}{1 + x^2}$'nin dönüşümünün $s + 1$'deki değeridir; bu da $\frac{\pi}{2 \sin(\pi(s + 1)/2)} = \frac{\pi}{2 \cos(\pi s/2)}$'dir. Demek ki $f^*(s) = -\frac{\pi}{2s \cos(\pi s/2)}$'dir.
3. Bunlar şeridin sağındaki kutuplardır; logaritma için $0, 1, 2, \dots$'de, $\arctan$ için $0, 1, 3, 5, \dots$'dedir. Her terim, $f^*(s) x^{-s}$'nin rezidüsünün ters işaretlisidir. Logaritma için 0'daki kutup çift katlıdır, tekil kısmı $\frac{1}{s^2}$'dir ve $\ln x$ verir. 1'de $f^*$'ın rezidüsü $-1$'dir ve bu $\frac1x$ verir. Demek ki $\ln(1 + x) = \ln x + \frac1x + \cdots$'dir. $\arctan$ için $f^*$'ın rezidüleri 0'da $-\frac\pi2$ ve 1'de $1$'dir, dolayısıyla $\arctan x = \frac\pi2 - \frac1x + \cdots$'dir.
:::

::: solution exr:melh-weighted
@thm:melh-harmonic teoreminde $g(x) = e^{-x}$, $\lambda_n = n$ ve $\mu_n = n^2$ alırız. O zaman $\operatorname{Re} s > 1$ için $G^*(s) = \Gamma(s) \, \zeta(2s - 1)$'dir. $\zeta(2s - 1)$ çarpanının $s = 1$'de rezidüsü $\frac12$ olan bir kutbu vardır ve bu $\frac{1}{2x}$ verir. $s = -n$'de $\Gamma$'nın rezidüsü $\frac{(-1)^n}{n!}$'dir, dolayısıyla terim $\frac{(-1)^n}{n!} \, \zeta(-2n - 1) \, x^n$'dir. $\zeta(-1) = -\frac{1}{12}$, $\zeta(-3) = \frac{1}{120}$ ve $\zeta(-5) = -\frac{1}{252}$ ile terimler $-\frac{1}{12}$, $-\frac{x}{120}$ ve $-\frac{x^2}{504}$'tür. Sonuncusu sonraki terimdir. @thm:melh-converse teoreminin koşulları, @prop:melh-divisors için olduğu gibi, @eq:melh-zeta-bound ve @cor:eums-vertical gereğince sağlanır.

$\zeta(-2n - 1) = -\frac{B_{2n+2}}{2n + 2}$ değerleri hiçbir zaman 0 değildir, dolayısıyla $\Gamma$'nın her kutbu bir terim verir. @ex:melh-theta içinde değerler $\zeta(-2n)$'dir ve $n \ge 1$ için 0'dır.
:::

::: solution exr:melh-beta
İntegrand $y \le x$ için 0'dır. $y > x$ için $y^b \big( 1 - \frac xy \big)^{b-1} \frac1y = (y - x)^{b-1}$'dir. Demek ki çarpım şudur:
$$ \int_x^\infty e^{-y} (y - x)^{b-1} \, dy = e^{-x} \int_0^\infty e^{-v} v^{b-1} \, dv = \Gamma(b) \, e^{-x} . $$
$\operatorname{Re} s > 0$ olsun. $f^*(s) = \Gamma(s + b)$ ve $g^*(s) = \int_0^1 x^{s-1} (1 - x)^{b-1} \, dx = B(s, b)$ dönüşümleri mutlak yakınsar. Çarpım kuralı $\Gamma(s + b) \, B(s, b) = \Gamma(b) \, \Gamma(s)$ verir.
:::

::: solution exr:melh-self
1. @eq:frob-bessel-derivative gereğince $y^{-\nu} J_\nu(xy)$'nin $y$'ye göre türevi $-x \, y^{-\nu} J_{\nu+1}(xy)$'dir. Kompakt bir aralıktaki $y$'ler için integrand, $\nu + 1$ mertebesi için @eq:melh-bessel-bound gereğince, mutlak değerce sabit bir integrallenebilir fonksiyonun altında kalır. Demek ki integral altında türev alabiliriz:
$$ \big( y^{-\nu} F(y) \big)' = -y^{-\nu} \int_0^\infty x^{\nu+1} J_{\nu+1}(xy) \cdot x e^{-x^2/2} \, dx . $$
   $x e^{-x^2/2} = -\big( e^{-x^2/2} \big)'$ ile kısmi integrasyon yaparız. Sınır terimleri 0'dır. $x^{\nu+1} J_{\nu+1}(xy)$'nin türevi $y \, x^{\nu+1} J_\nu(xy)$ olduğundan son integral $y \, F(y)$'dir. Denklem budur.

   Dolayısıyla bir $K$ sabitiyle $y^{-\nu} F(y) = K e^{-y^2/2}$'dir. $y \to 0+$ olsun. O zaman $y^{-\nu} J_\nu(xy) \to \frac{(x/2)^\nu}{\Gamma(\nu + 1)}$'dir ve baskın yakınsaklık gereğince $K = \frac{2^{-\nu}}{\Gamma(\nu + 1)} \int_0^\infty x^{2\nu + 1} e^{-x^2/2} \, dx = 1$'dir. Demek ki $F(y) = y^\nu e^{-y^2/2}$'dir.
2. $x = \frac{v}{\sqrt p}$ ile dönüşüm $p^{-\nu/2 - 1} \, F \big( \frac{y}{\sqrt p} \big) = p^{-\nu-1} \, y^\nu \, e^{-y^2/(2p)}$'dir.
:::

::: solution exr:melh-bessel
1. $\int_0^\infty x^{\nu+1} e^{-px^2/2} J_\nu(x) \, dx = p^{-\nu-1} e^{-1/(2p)}$'dir. $w = 1 + \frac{\nu - s}{2}$ olsun. $\operatorname{Re} s < \frac12$ ve $\nu > -1$ olduğundan gerçek kısmı pozitiftir. $p^{w-1}$ ile çarpar ve $p$ üzerinden integral alırız. Solda $\int_0^\infty p^{w-1} e^{-px^2/2} \, dp = \Gamma(w) \, 2^w x^{-2w}$'dir ve $\nu + 1 - 2w = s - 1$'dir. Demek ki sol taraf $2^w \, \Gamma(w) \int_0^\infty x^{s-1} J_\nu(x) \, dx$'tir.

   $x^{s-1} J_\nu(x)$ integrallenebilirse, @thm:fub-fubini gereğince sıra değiştirmeye izin vardır. Bu fonksiyon 0 yakınında @eq:melh-bessel-bound gereğince $O(x^{\operatorname{Re} s + \nu - 1})$, $\infty$ yakınında @eq:bsfn-leading gereğince $O(x^{\operatorname{Re} s - 3/2})$'dir. Demek ki $-\nu < \operatorname{Re} s < \frac12$ için integrallenebilirdir.

   Sağda $q = \frac{1}{2p}$ koyar ve $\int_0^\infty p^{w-\nu-2} e^{-1/(2p)} \, dp = 2^{\nu+1-w} \int_0^\infty q^{\nu-w} e^{-q} \, dq = 2^{\nu+1-w} \, \Gamma \big( \frac{\nu + s}{2} \big)$ elde ederiz. $2^w \, \Gamma(w)$'ye böleriz. 2'nin kuvveti $\nu + 1 - 2w = s - 1$'dir ve bu @eq:melh-bessel-transform eşitliğidir.
2. $-\nu < \operatorname{Re} s < \frac32$ olsun. $x^{s-1} J_\nu = x^{s-\nu-2} \cdot x^{\nu+1} J_\nu$ yazar ve kısmi integrasyon yaparız. $x^{s-1} J_{\nu+1}(x) = O(x^{\operatorname{Re} s + \nu})$ olduğundan 0'daki sınır terimi 0'dır. Demek ki
$$ \int_0^R x^{s-1} J_\nu(x) \, dx = R^{s-1} J_{\nu+1}(R) + (\nu + 2 - s) \int_0^R x^{s-2} J_{\nu+1}(x) \, dx . $$
   $\operatorname{Re} s < \frac32$ olduğundan ilk terim $R \to \infty$ iken 0'a yakınsar. İkincisi için 1. maddeyi $\nu + 1$ ve $s - 1$ ile kullanırız. Şeridi, gerektiği gibi, $-\nu - 1 < \operatorname{Re} s - 1 < \frac12$'dir. $z = 1 + \frac{\nu - s}{2}$ ile limit şudur:
$$ 2z \cdot 2^{s-2} \, \frac{\Gamma\big( \frac{\nu + s}{2} \big)}{\Gamma(1 + z)} = 2^{s-1} \, \frac{\Gamma\big( \frac{\nu + s}{2} \big)}{\Gamma(z)} . $$
3. $x J_0 = (x J_1)'$ olduğundan bir kısmi integrasyon şunu verir:
$$ \int_0^\infty e^{-\delta x} \sqrt x \, J_0(x) \, dx = \frac12 \int_0^\infty e^{-\delta x} \frac{J_1(x)}{\sqrt x} \, dx + \delta \int_0^\infty e^{-\delta x} \sqrt x \, J_1(x) \, dx . $$
   *Birinci terim.* $\nu = 1$ ve $s = \frac12$ ile 2. madde gereğince $\Phi(t) = \int_0^t x^{-1/2} J_1(x) \, dx$ fonksiyonunun limiti $2^{-1/2} \, \frac{\Gamma(3/4)}{\Gamma(5/4)}$'tür. $x^{-1/2} J_1$'in Laplace integrali $\delta \int_0^\infty e^{-\delta t} \Phi(t) \, dt$'dir ve @prop:lopc-limits gereğince aynı limite yakınsar. $\Gamma \big( \frac54 \big) = \frac14 \Gamma \big( \frac14 \big)$ olduğundan bunun yarısı $\frac{\sqrt2 \, \Gamma(3/4)}{\Gamma(1/4)}$'tür. Bu, @eq:melh-bessel-transform eşitliğinin $\nu = 0$ ve $s = \frac32$ için sağ tarafıdır ve değeri $0.4779888$'dir.

   *İkinci terim.* $J_1 = -J_0'$'nü kullanır ve bir kez daha kısmi integrasyon yaparız. Terim $\delta \int_0^\infty J_0(x) \big( \frac{1}{2\sqrt x} - \delta \sqrt x \big) e^{-\delta x} \, dx$'tir. $|J_0(x)| \le \min(1, C x^{-1/2})$ ile integral modülce en çok $1 + \frac C2 \int_1^\infty \frac{e^{-\delta x}}{x} \, dx + C$'dir. Bu yalnızca $\ln \frac1\delta$ gibi büyür, dolayısıyla terim 0'a yakınsar.
:::

::: solution exr:melh-j-zero
1. $J_0 = \frac{(x J_1)'}{x}$'tir ve bir kısmi integrasyon $\int_1^t J_0 \, dx = J_1(t) - J_1(1) + \int_1^t \frac{J_1(x)}{x} \, dx$ verir. @eq:bsfn-leading gereğince $J_1(x) = O(x^{-1/2})$ olduğundan limit vardır. Ona $\ell$ diyelim ve $\Phi(t) = \int_0^t J_0(x) \, dx$ olsun. $s > 0$ için $\mathcal{L}J_0(s) = s \, \mathcal{L}\Phi(s)$'dir ve @prop:lopc-limits gereğince bu, $s \to 0+$ iken $\ell$'ye yakınsar. @eq:lopc-bessel gereğince $\mathcal{L}J_0(s) = \frac{1}{\sqrt{1 + s^2}} \to 1$'dir. Demek ki $\ell = 1$'dir.
2. $v = xy$ ile integral $\frac1y \int_0^\infty J_0(v) \, dv = \frac1y$'dir. Onu $\int_0^\infty \frac1x \, J_0(xy) \, x \, dx$ olarak yazabiliriz, dolayısıyla $\frac1x$, has olmayan bir integral olarak, kendi 0. mertebeden dönüşümüdür. $\int_0^\infty \frac{1}{x^2} \, x \, dx = \infty$ olduğundan uzayda değildir.
3. @eq:frob-bessel-three-term gereğince $J_{n-1} - J_{n+1} = 2 J_n'$'dür. $n \ge 1$ için $J_n$ fonksiyonu 0'da 0'dır ve $\infty$'da 0'a yakınsar, dolayısıyla $\int_0^\infty J_{n+1} \, dx = \int_0^\infty J_{n-1} \, dx$'tir. Ayrıca $\int_0^\infty J_1 \, dx = -\int_0^\infty J_0' \, dx = J_0(0) = 1$'dir. Demek ki bütün integraller 1'dir.
:::

::: solution exr:melh-space
1. Burada $d = 3$, $\nu = \frac12$ ve $f_0(r) = \sqrt r \, F(r)$'dir. $J_{1/2}(x) = \sqrt{\frac{2}{\pi x}} \sin x$ ile $J_{1/2}(2\pi r\varrho) = \frac{\sin(2\pi r\varrho)}{\pi \sqrt{r\varrho}}$'dur. $\mathcal{H}_{1/2} f_0(2\pi\varrho)$'nun integrali şudur:
$$ \int_0^\infty \sqrt r \, F(r) \, \frac{\sin(2\pi r\varrho)}{\pi \sqrt{r\varrho}} \, r \, dr = \frac{1}{\pi \sqrt\varrho} \int_0^\infty F(r) \sin(2\pi r\varrho) \, r \, dr . $$
   Varsayım gereğince mutlak yakınsar. Demek ki @thm:melh-hankel-plancherel teoreminin 3. maddesi gereğince hemen her $\varrho$ için dönüşümün kendisidir. @eq:melh-radial içindeki $2\pi \varrho^{-1/2}$ çarpanı iddiayı verir.

   $g(r) = r F(r)$ ve $G(\varrho) = \varrho \, \hat f(\xi) = 2 \int_0^\infty g(r) \sin(2\pi r\varrho) \, dr$ olsun. Kutupsal koordinatlarda iki normun kareleri $4\pi \int_0^\infty |g|^2 \, dr$ ve $4\pi \int_0^\infty |G|^2 \, d\varrho$'dur. Demek ki Plancherel teoremi $\int_0^\infty |G(\varrho)|^2 \, d\varrho = \int_0^\infty |g(r)|^2 \, dr$'dir. Yarı doğru üzerindeki sinüs dönüşümü üniterdir.
2. $b > 0$ için $\int_0^\infty r e^{-r} \sin(br) \, dr = \operatorname{Im} \frac{1}{(1 - ib)^2} = \frac{2b}{(1 + b^2)^2}$'dir. $b = 2\pi\varrho$ ile bu $\hat f(\xi) = \frac{8\pi}{(1 + 4\pi^2 \varrho^2)^2}$ verir. $f$'nin normunun karesi $4\pi \int_0^\infty e^{-2r} r^2 \, dr = \pi$'dir. Öteki taraf şudur:
$$ 4\pi \int_0^\infty \frac{64\pi^2 \varrho^2}{(1 + 4\pi^2 \varrho^2)^4} \, d\varrho = 32 \int_0^\infty \frac{b^2}{(1 + b^2)^4} \, db = 32 \cdot \frac{\pi}{32} = \pi . $$
:::

::: solution exr:melh-binomial
$\varphi(s) = \frac{\Gamma(a + s)}{\Gamma(a) \, \Gamma(1 + s)}$ olsun. O zaman $\varphi(k) = \frac{(a)_k}{k!}$ ve $0 < x < 1$ için $\sum \varphi(k) (-x)^k = (1 + x)^{-a}$'dır. $0 < \delta < \min(a, 1)$ olsun. $\varphi$ fonksiyonu $\operatorname{Re} s \ge -\delta$'nın bir komşuluğunda holomorftur.

*Sınır.* @cor:eums-ratio gereğince $\operatorname{Re} s \ge -\delta$ ve büyük $|s|$ için $|\varphi(s)| \le K |s|^{a-1}$'dir. Yarı düzlemin geri kalan kompakt parçasında $\varphi$ sınırlıdır. $|s|$'nin bir kuvveti, her $\varepsilon > 0$ için, en çok bir sabit çarpı $e^{\varepsilon |u| + \varepsilon |v|}$'dir ve $|u| \le u + 2\delta$'dır. Demek ki @eq:melh-ramanujan-bound, $P = A = 1$ ile sağlanır.

*Formül.* $0 < \operatorname{Re} s < \delta$ için teorem ve yansıma formülü şunu verir:
$$ \int_0^\infty \frac{x^{s-1}}{(1 + x)^a} \, dx = \frac{\pi}{\sin \pi s} \cdot \frac{\Gamma(a - s)}{\Gamma(a) \, \Gamma(1 - s)} = \frac{\Gamma(s) \, \Gamma(a - s)}{\Gamma(a)} . $$
İntegral $0 < \operatorname{Re} s < a$ için mutlak yakınsar ve iki taraf da orada holomorftur. Özdeşlik teoremi gereğince bütün şeritte eşittirler.
:::

::: solution exr:melh-log-periodic
*Dönüşüm.* $g(x) = \frac{x}{1 + x}$ olsun, dolayısıyla $S(x) = \sum_{k \ge 0} g(2^{-k} x)$'tir. @pit:melh-strip gereğince $-1 < \operatorname{Re} s < 0$ için $g^*(s) = -\frac{\pi}{\sin \pi s}$'dir. @ex:melh-binary içindeki gibi, orada $\Lambda(s) = \frac{1}{1 - 2^s}$'dir, dolayısıyla
$$ S^*(s) = -\frac{\pi}{\sin(\pi s) \, (1 - 2^s)} \qquad (-1 < \operatorname{Re} s < 0) . $$
$g(x) \le \min(1, x) \le x^{1/2}$ olduğundan $S$, $\sigma = -\frac12$ ile @thm:melh-harmonic teoreminin 2. maddesi gereğince süreklidir. $\operatorname{Re} s = -\frac12$ üzerinde dönüşüm $e^{-\pi|t|}$ gibi azalır. Demek ki @thm:melh-inversion uygulanabilir.

*Doğru.* Onu, $0 < \sigma < 1$ olmak üzere, $\operatorname{Re} s = \sigma$'ya kaydırırız. Yatay kenarlar $\operatorname{Im} s = \pm \frac{(2n + 1)\pi}{\ln 2}$'dedir. Orada $|1 - 2^s| > 1$ ve $|\sin \pi s| \ge \sinh \pi |{\operatorname{Im} s}|$'dir, dolayısıyla üzerlerindeki integraller 0'a yakınsar. Kutuplar $j \in \mathbb{Z}$ ile $\chi_j = \frac{2\pi i j}{\ln 2}$'dir ve her rezidü bir eksi işaretiyle sayılır.

*0'daki kutup.* $\frac{\pi}{\sin \pi s} = \frac1s + O(s)$ ve $1 - 2^s = -s \ln 2 \, \big( 1 + \frac{s \ln 2}{2} + O(s^2) \big)$'dir. Demek ki $S^*(s) \, x^{-s} = \frac{1}{s^2 \ln 2} \big( 1 - \frac{s \ln 2}{2} - s \ln x + O(s^2) \big)$'dir ve rezidünün ters işaretlisi $\frac{\ln x}{\ln 2} + \frac12$'dir.

*Öteki kutuplar.* $1 - 2^s$'nin $\chi_j$'deki türevi $-\ln 2$'dir ve $\sin \pi\chi_j = i \sinh \frac{2\pi^2 j}{\ln 2}$'dir. $v = \frac{\ln x}{\ln 2}$ ile rezidünün ters işaretlisi $\frac{i\pi}{\ln 2} \cdot \frac{e^{-2\pi i j v}}{\sinh(2\pi^2 j/\ln 2)}$'dir. $j$ ve $-j$ için olan terimler birlikte $\frac{2\pi}{\ln 2} \cdot \frac{\sin 2\pi j v}{\sinh(2\pi^2 j/\ln 2)}$'dir. Bunların $j \ge 1$ üzerindeki toplamı $P(v)$'dir.

*Geri kalan.* $\operatorname{Re} s = \sigma$ üzerindeki integral modülce en çok bir sabit çarpı $x^{-\sigma}$'dır. Bu, @eq:melh-log-periodic eşitliğini $0 < \sigma < 1$ için ispatlar ve daha küçük $\sigma$ için iddia daha zayıftır. İntegral hesaplanabilir. Orada $-\frac{1}{1 - 2^s} = \sum_{m \ge 1} 2^{-ms}$'dir, dolayısıyla integral $\sum_{m \ge 1} \frac{1}{1 + 2^m x}$'tir. Bu $\frac1x$'ten küçüktür.
:::

::: solution exr:melh-weber
1. İki serinin çarpımı şudur:
$$ J_\nu(ax) \, J_\nu(bx) = \sum_{m, n \ge 0} \frac{(-1)^{m+n} \, (a/2)^{\nu+2m} \, (b/2)^{\nu+2n}}{m! \, n! \, \Gamma(\nu + m + 1) \, \Gamma(\nu + n + 1)} \, x^{2\nu + 2m + 2n} , $$
   ve $\int_0^\infty e^{-p^2 x^2} x^{2\nu + 2m + 2n + 1} \, dx = \frac{\Gamma(\nu + m + n + 1)}{2 \, p^{2(\nu + m + n + 1)}}$'dir. Terim terim integral alabiliyorsak @eq:melh-weber eşitliğinin sol tarafı şudur:
$$ \frac{(AB)^{\nu/2}}{2p^2} \sum_{m, n \ge 0} (-1)^{m+n} c_{mn} A^m B^n , \qquad c_{mn} = \frac{\Gamma(\nu + m + n + 1)}{m! \, n! \, \Gamma(\nu + m + 1) \, \Gamma(\nu + n + 1)} . $$
2. $\frac{a^2 + b^2}{4p^2} = A + B$ ve $\frac{ab}{2p^2} = 2 \sqrt{AB}$'dir. Demek ki sağ taraf şudur:
$$ \frac{(AB)^{\nu/2}}{2p^2} \, e^{-A} e^{-B} \sum_{k \ge 0} \frac{(AB)^k}{k! \, \Gamma(\nu + k + 1)} . $$
   Üç serinin çarpımında $A^m B^n$'nin katsayısı $(-1)^{m+n} d_{mn}$'dir ve burada
$$ d_{mn} = \sum_{k=0}^{\min(m, n)} \frac{1}{(m - k)! \, (n - k)! \, k! \, \Gamma(\nu + k + 1)} = \frac{1}{m! \, n! \, \Gamma(\nu + 1)} \sum_{k=0}^n \frac{(-n)_k \, (-m)_k}{(\nu + 1)_k \, k!} . $$
   Burada $\frac{n!}{(n - k)!} = (-1)^k (-n)_k$'yi kullandık. $b = -m$ ve $c = \nu + 1$ ile @cor:hygf-vandermonde gereğince son toplam $\frac{(\nu + 1 + m)_n}{(\nu + 1)_n} = \frac{\Gamma(\nu + m + n + 1) \, \Gamma(\nu + 1)}{\Gamma(\nu + m + 1) \, \Gamma(\nu + n + 1)}$'dir. Demek ki $d_{mn} = c_{mn}$'dir.

   *Sıra değiştirme.* Bütün $c_{mn}$'ler pozitiftir. @thm:fub-tonelli gereğince modüllerin integrallerinin toplamı $\frac{(AB)^{\nu/2}}{2p^2} \sum c_{mn} A^m B^n$'dir. İşaretsiz aynı özdeşlik gereğince çift toplam $e^{A + B} \sum_k \frac{(AB)^k}{k! \, \Gamma(\nu + k + 1)} < \infty$'dur. Demek ki terim terim integral almaya izin vardır.
3. $b \to 0+$ iken $b^{-\nu} J_\nu(bx) \to \frac{(x/2)^\nu}{\Gamma(\nu + 1)}$'dir ve @eq:melh-bessel-bound gereğince limit integral altında alınabilir. Sağda $b^{-\nu} I_\nu \big( \frac{ab}{2p^2} \big) \to \frac{1}{\Gamma(\nu + 1)} \big( \frac{a}{4p^2} \big)^\nu$'dür. Şunu elde ederiz:
$$ \int_0^\infty x^{\nu+1} e^{-p^2 x^2} J_\nu(ax) \, dx = \frac{a^\nu}{(2p^2)^{\nu+1}} \, e^{-a^2/(4p^2)} . $$
   Bu, $p$'nin yerine $2p^2$ konmuş hâliyle, @exr:melh-self alıştırmasının 2. maddesidir.
:::

::: solution exr:melh-muntz
$V = \int_0^\infty |f'(t)| \, dt$ olsun, bu varsayımlar gereğince sonludur. $F(x) = \sum_{n \ge 1} f(nx)$ ve $H(x) = F(x) - \frac Ix$ olsun.

*İpucu.* $(n - 1)x \le t \le nx$ için $|f(nx) - f(t)| \le \int_{(n-1)x}^{nx} |f'|$'dür. $t$ üzerinden integral alır ve $\big| x f(nx) - \int_{(n-1)x}^{nx} f \big| \le x \int_{(n-1)x}^{nx} |f'|$ elde ederiz. $n$ üzerindeki toplam $|x F(x) - I| \le xV$ verir. Demek ki bütün $x > 0$ için $|H(x)| \le V$'dir.

*Yakınsaklık.* $x \ge 1$ için $|F(x)| \le \sum C (nx)^{-\alpha} = C \zeta(\alpha) \, x^{-\alpha}$'dır, dolayısıyla $x \to \infty$ iken $H(x) = O(\frac1x)$'tir. Dolayısıyla $\int_0^\infty x^{s-1} H(x) \, dx$, $0 < \operatorname{Re} s < 1$ için mutlak yakınsar.

*1'in sağındaki formül.* $f^*$ dönüşümü $0 < \operatorname{Re} s < \alpha$ için mutlak yakınsar. @thm:melh-harmonic gereğince $1 < \operatorname{Re} s < \alpha$ için $\zeta(s) f^*(s) = \int_0^\infty x^{s-1} F(x) \, dx$'tir. $\int_0^1 x^{s-1} \, \frac Ix \, dx = \frac{I}{s - 1}$ ile bu şudur:
$$ \zeta(s) f^*(s) = \int_0^1 x^{s-1} H(x) \, dx + \frac{I}{s - 1} + \int_1^\infty x^{s-1} F(x) \, dx . $$

*Devam.* $H$ sınırlı olduğundan birinci integral $\operatorname{Re} s > 0$ için, sonuncusu $\operatorname{Re} s < \alpha$ için holomorftur. Demek ki özdeşlik teoremi gereğince eşitlik $0 < \operatorname{Re} s < \alpha$, $s \ne 1$ için geçerlidir. $0 < \operatorname{Re} s < 1$ için $\frac{I}{s - 1} = -\int_1^\infty x^{s-1} \, \frac Ix \, dx$'tir. Son iki terim birlikte $\int_1^\infty x^{s-1} H(x) \, dx$'tir ve bu @eq:melh-muntz formülünü ispatlar.

*Örnek.* $f(x) = e^{-x}$ için $I = 1$'dir ve formül şudur:
$$ \Gamma(s) \, \zeta(s) = \int_0^\infty x^{s-1} \Big( \frac{1}{e^x - 1} - \frac1x \Big) dx \qquad (0 < \operatorname{Re} s < 1) . $$
Demek ki $\Gamma(s) \zeta(s)$ fonksiyonunun kutbunun solunda da, başka bir fonksiyonun dönüşümü olarak, bir anlamı vardır. Bu yine @pit:melh-strip kutusundaki olgudur.
:::

::: solution exr:melh-eta
1. $L(x) = -\sum_{n \ge 1} \sum_{k \ge 1} \frac1k \, e^{-nkx}$'tir. Bu, $(n, k)$ çiftleri üzerinde, genlikleri $-\frac1k$ ve frekansları $nk$ olan bir harmonik toplamdır. $\sigma > 1$ için $\sum \frac1k (nk)^{-\sigma} = \zeta(\sigma) \zeta(\sigma + 1) < \infty$'dur, dolayısıyla $L$ süreklidir ve $\operatorname{Re} s > 1$ için $L^*(s) = -\Gamma(s) \zeta(s) \zeta(s + 1)$'dir.

   *Kutuplar.* $s = 1$'de $\zeta(s)$'nin basit bir kutbu vardır. $s = 0$'da hem $\Gamma(s)$'nin hem $\zeta(s + 1)$'in bir kutbu vardır, dolayısıyla kutup çift katlıdır. $s = -1$'de basit bir kutup vardır. $n \ge 2$ için $-n$ ve $1 - n$ sayılarından biri negatif bir çift tam sayıdır, dolayısıyla $\zeta(-n) \zeta(1 - n) = 0$'dır ve $-n$'de kutup yoktur.
2. @eq:gz-asymmetric içinde $s = 1 + \varepsilon$ koyarız. Sol taraf $\zeta(-\varepsilon) = \zeta(0) - \varepsilon \zeta'(0) + O(\varepsilon^2)$'dir. Sağda $\cos \frac{\pi(1 + \varepsilon)}{2} = -\frac{\pi\varepsilon}{2} + O(\varepsilon^3)$ ve $\Gamma(1 + \varepsilon) \, \zeta(1 + \varepsilon) = (1 - \gamma\varepsilon) \big( \frac1\varepsilon + \gamma \big) + O(\varepsilon) = \frac1\varepsilon + O(\varepsilon)$'dur. Demek ki sağ taraf şudur:
$$ -2 \cdot \frac{1}{2\pi} \cdot \frac\pi2 \, \big( 1 - \varepsilon \ln 2\pi \big) + O(\varepsilon^2) = -\frac12 + \frac\varepsilon2 \ln 2\pi + O(\varepsilon^2) . $$
   Dolayısıyla $\zeta'(0) = -\frac12 \ln 2\pi$'dir.
3. @thm:melh-converse için sınırlar @prop:melh-divisors önermesinin ispatındaki gibidir. $M$'yi tam sayı olmayacak biçimde alırız. $L^*(s) x^{-s}$'nin rezidüleri şunlardır:

   - 1'de: $-\zeta(2) \, \frac1x = -\frac{\pi^2}{6x}$;
   - 0'da: burada $\Gamma(s) \zeta(s + 1) = \frac{1}{s^2} + O(1)$ ve $\zeta(s) x^{-s} = -\frac12 + s \big( \zeta'(0) + \frac12 \ln x \big) + O(s^2)$'dir, dolayısıyla rezidü $\frac12 \ln 2\pi - \frac12 \ln x$'tir;
   - $-1$'de: $-(-1) \, \zeta(-1) \zeta(0) \, x = \frac{x}{24}$.

   Başka kutup yoktur, dolayısıyla @eq:melh-eta her $M$ için geçerlidir.
4. $\Xi(s) = \Gamma(s) \zeta(s) \zeta(s + 1)$ olsun. @eq:gz-asymmetric gereğince $\Gamma(s) \zeta(s) = \frac{(2\pi)^s \zeta(1 - s)}{2 \cos(\pi s/2)}$'dir, dolayısıyla
$$ \Xi(s) = (2\pi)^s \, \frac{\zeta(1 - s) \, \zeta(1 + s)}{2 \cos(\pi s/2)} , \qquad \Xi(-s) = (2\pi)^{-2s} \, \Xi(s) . $$
   $c > 1$ tam sayı olmasın. $M = c$ ile 3. maddedeki hata $-\frac{1}{2\pi i} \int_{\operatorname{Re} s = -c} \Xi(s) \, x^{-s} \, ds$'dir. $s$'nin yerine $-s$ koyar ve simetriyi kullanırız:
$$ -\frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Xi(-s) \, x^s \, ds = -\frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Xi(s) \, \Big( \frac{4\pi^2}{x} \Big)^{-s} \, ds = L \Big( \frac{4\pi^2}{x} \Big) . $$
   Son adım, $L$ için @thm:melh-inversion teoremidir. $x = 1$ için hata $L(4\pi^2) \approx -e^{-4\pi^2} = -7.2 \cdot 10^{-18}$'dir.
:::

::: solution exr:melh-compute
1. @eq:melh-log-periodic içindeki $P$ için $j = 2$ olan terim, birincinin yaklaşık $4 \cdot 10^{-13}$ katı büyüklüğündedir. Demek ki genlik $\frac{2\pi}{\ln 2 \, \sinh(2\pi^2/\ln 2)} = 7.774892515 \cdot 10^{-12}$'dir. @eq:melh-binary içindeki $P$ için birinci terimin genliği $\frac{2}{\ln 2} \big| \Gamma \big( \frac{2\pi i}{\ln 2} \big) \big| = 1.573157701 \cdot 10^{-6}$, ikincininki $7.3 \cdot 10^{-13}$'tür. Bu, yedinci basamağı değiştirir. Uç değerleri $P'(v) = 0$ için Newton yöntemiyle ararız. Minimum $v = 0.611104$'te $-1.573158209 \cdot 10^{-6}$, maksimum $v = 0.111104$'te $1.573157193 \cdot 10^{-6}$'dır. Demek ki $\max |P| = 1.573158209 \cdot 10^{-6}$'dır.
2. $x = 2^{10 + i/8}$ ve her toplamdan 160 terim alır, 30 ondalık basamakla hesaplarız. $S(x)$'ten $\frac{\ln x}{\ln 2} + \frac12$'yi ve @exr:melh-log-periodic çözümündeki $\sum_{m \ge 1} \frac{1}{1 + 2^m x}$ kalanını çıkarırız. $B(x)$'ten $\log_2 x + \frac{\gamma}{\ln 2} + \frac12$'yi çıkarırız. Orada $\sum e^{-2^k x}$ kalanı $10^{-800}$'ün altındadır.

   | $i$ | $S$'den | $B$'den |
   | --- | --- | --- |
   | 0 | $0$ | $1.205156 \cdot 10^{-6}$ |
   | 1 | $5.497679 \cdot 10^{-12}$ | $1.567164 \cdot 10^{-6}$ |
   | 2 | $7.774893 \cdot 10^{-12}$ | $1.011150 \cdot 10^{-6}$ |
   | 3 | $5.497679 \cdot 10^{-12}$ | $-1.371818 \cdot 10^{-7}$ |
   | 4 | $0$ | $-1.205155 \cdot 10^{-6}$ |
   | 5 | $-5.497679 \cdot 10^{-12}$ | $-1.567166 \cdot 10^{-6}$ |
   | 6 | $-7.774893 \cdot 10^{-12}$ | $-1.011151 \cdot 10^{-6}$ |
   | 7 | $-5.497679 \cdot 10^{-12}$ | $1.371830 \cdot 10^{-7}$ |

   *53 ikili basamakla.* Toplamlar 10 ile 12 arasındaki sayılara yakındır, dolayısıyla yuvarlama hataları $10^{-15}$'e yakındır. $B$'den gelen fonksiyonun yaklaşık dokuz doğru basamağı vardır. $S$'den gelen fonksiyon da, üç doğru basamakla, görülür; örneğin $i = 2$ için $7.774 \cdot 10^{-12}$. Ama o ancak $\frac1x \approx 10^{-3}$'e yakın olan $\sum \frac{1}{1 + 2^m x}$ kalanı çıkarıldıktan sonra görülür. $S(x) - \frac{\ln x}{\ln 2} - \frac12$'nin bir grafiği yalnızca bu kalanı gösterir.
:::

::: solution exr:melh-lean
Kütüphanede genleşme kuralı vardır. Üstel fonksiyon için $\Gamma$'nın integralinin kendisi bir Mellin dönüşümü olarak yazılır.

```lean
import Mathlib.Analysis.SpecialFunctions.Gamma.Deriv

theorem mellin_dilation (f : ℝ → ℂ) (s : ℂ) {l : ℝ} (hl : 0 < l) :
    mellin (fun x => f (l * x)) s = (l : ℂ) ^ (-s) * mellin f s :=
  mellin_comp_mul_left f s hl

theorem mellin_exp (s : ℂ) (hs : 0 < s.re) {l : ℝ} (hl : 0 < l) :
    mellin (fun x => ((Real.exp (-(l * x)) : ℝ) : ℂ)) s = (l : ℂ) ^ (-s) * Complex.Gamma s := by
  rw [Complex.Gamma_eq_integral hs, Complex.GammaIntegral_eq_mellin]
  exact mellin_dilation (fun x => ((Real.exp (-x) : ℝ) : ℂ)) s hl
```
:::
