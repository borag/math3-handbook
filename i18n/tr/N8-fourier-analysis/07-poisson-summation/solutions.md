---
title: "Çözümler"
source: content/N8-fourier-analysis/07-poisson-summation/solutions.md
source_hash: "5e86956c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:psum-examples
1. $\hat f(\xi) = \frac{4\pi}{4\pi^2 + 4\pi^2 \xi^2} = \frac{1}{\pi(1 + \xi^2)}$. Toplamlar $\sum_n e^{-2\pi|n|} = \coth \pi$ ve $\sum_k \frac{1}{\pi(1 + k^2)}$'dir; bu, iki tarafı yer değiştirmiş birinci örnektir.
2. İkisi de $\sum_n e^{-\pi n^2} = 1 + 2e^{-\pi} + 2e^{-4\pi} + \cdots = 1.086435$'tir.
3. Aralıkta yalnızca $n = 0$ vardır, dolayısıyla birinci toplam $1$'dir. @ex:ftr-four gereğince $k \ne 0$ için $\hat f(k) = \frac{\sin \pi k}{\pi k} = 0$ ve $\hat f(0) = 1$'dir. İkinci toplam da $1$'dir.
:::

::: answer chk:psum-periodization
1. $[0, \frac12)$ üzerinde $n = 0, 1, 2$'den $f_{\mathrm{per}} = 3$, $[\frac12, 1)$ üzerinde $f_{\mathrm{per}} = 2$'dir. Ortalama $\frac52 = \int f = \hat f(0)$'dır.
2. @prop:ftr-rules gereğince $c_k(g_{\mathrm{per}}) = \hat g(k) = e^{-2\pi i k h} \hat f(k)$ olur.
3. Sağ taraf, $r = e^{-2\pi y} \to 0$ olmak üzere $\frac{1 - r}{1 + r}$'dir, dolayısıyla limit $1$'dir. $q_y$ çekirdeğinin integrali $1$'dir ve çekirdek yassılaşır, dolayısıyla $\frac12 + n$ noktalarındaki değerlerinin toplamı yaklaşık integraline eşittir.
:::

::: answer chk:psum-formula
1. $L^* = \frac12 \mathbb{Z}$ ve $\operatorname{vol}(L) = 2$'dir, dolayısıyla $\sum_n e^{-4\pi n^2} = \frac12 \sum_k e^{-\pi k^2/4}$ olur. İkisi de $1.00001$'dir.
2. $\sum_n f(n + \frac12) = \sum_k (-1)^k \hat f(k)$.
3. Sağ taraf her $x$ için $1$'dir. Sol taraf, $x$ tam sayı değilse $1$, tam sayıysa $0$'dır. Demek ki formül ancak ve ancak $x \notin \mathbb{Z}$ ise geçerlidir.
:::

::: answer chk:psum-theta
1. $\vartheta(4) = 1 + 2e^{-4\pi} = 1.000007$ ve $\vartheta(\frac14) = \sqrt4 \, \vartheta(4) = 2.000014$.
2. $\hat f(\xi) = e^{-\pi t\xi^2}$ olan $f(x) = t^{-1/2} e^{-\pi x^2/t}$'yi ve $x = \frac12$'yi alın.
3. $2i$ kadar öteleme $n$-inci terimi $e^{-2\pi i n^2} = 1$ ile çarpar.
:::

::: answer chk:psum-zeta
1. Çarpan $\frac{(1 + i) \cdot 2}{2}$'dir, dolayısıyla $G(8) = (1 + i)\sqrt8 = 2\sqrt2 \, (1 + i)$ olur. $8$ modülünde kareler $0, 1, 4, 1, 0, 1, 4, 1$'dir ve $2 + 4e^{\pi i/4} + 2e^{\pi i} = 4e^{\pi i/4}$ aynı sayıdır.
2. $\vartheta(t)^2 = t^{-1} \vartheta(\frac1t)^2$'dir, dolayısıyla kuvvet $t^{-1}$'dir.
3. $|G(N)|^2 = \frac{2 \, |1 + i^{-N}|^2}{4} N$'dir ve $|1 + i^{-N}|^2$, $N$ sayısı $4$ modülünde $1, 0, 3, 2$ iken sırasıyla $2, 4, 2, 0$'dır.
:::

::: answer chk:psum-sampling
1. Burada $\frac W2 = 3400$, dolayısıyla $W = 6800$'dür: saniyede bu kadar örnek gerekir.
2. $7 - 10 = -3$, dolayısıyla $-3$ frekansı.
3. Dönüşüm $\Lambda$ üçgenidir ve ancak ve ancak $|\xi| \ge 1$ ise $0$'dır. Demek ki Nyquist hızı $2$'dir. $W = 2$ ile örnekler $\operatorname{sinc}(\frac n2)^2$'dir ve $\int \operatorname{sinc}^4 = \frac12 \sum_n \operatorname{sinc}(\frac n2)^4 = \int \Lambda^2 = \frac23$ olur. Toplamın $\frac43$ değeri @exr:psum-zeta-four alıştırmasında da bulunur.
:::

::: answer chk:psum-link-c1
1. $c_5 = c_{-5} = \frac12$'dir. $5 = 1 + 4$ ve $-5 = -1 - 4$ olduğundan $\tilde c_1 = \tilde c_{-1} = \frac12$ ve $p(x) = \cos x$ olur.
2. Sol taraf $a(0) + a(2) = 1 + 3 = 4$'tür. Sağda $\hat a(0) = 10$ ve $\hat a(2) = 1 - 2 + 3 - 4 = -2$'dir ve $\frac12 (10 - 2) = 4$ olur.
:::

## Çözümler

::: solution exr:psum-exp
$0 \le x \le 1$ için $n \ge 0$ terimlerinin toplamı $\frac{e^{-x}}{1 - e^{-1}}$'dir; $n \le -1$ terimleri $e^{x - |n|}$'dir ve toplamları $\frac{e^{x-1}}{1 - e^{-1}}$'dir. Payı ve paydayı $e^{1/2}$ ile çarpın: toplamın tamamı $\frac{e^{1/2 - x} + e^{x - 1/2}}{e^{1/2} - e^{-1/2}} = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$ olur. Sonra $\int_0^1 e^{-x} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 + 2\pi i k}$ ve $\int_0^1 e^{x-1} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 - 2\pi i k}$'dir. Demek ki $c_k(f_{\mathrm{per}}) = \frac{1}{1 + 2\pi i k} + \frac{1}{1 - 2\pi i k} = \frac{2}{1 + 4\pi^2 k^2}$ olur ve bu, @ex:ftr-four gereğince $\hat f(k)$'dir.
:::

::: solution exr:psum-dual-lattice
1. $\operatorname{vol}(L) = |1 \cdot 1 - 0 \cdot \frac12| = 1$. $L^*$'ın $(1, -\frac12)$, $(0, 1)$ tabanı için çarpımlar $(1, 0) \cdot (1, -\frac12) = 1$, $(\frac12, 1) \cdot (1, -\frac12) = 0$, $(1, 0) \cdot (0, 1) = 0$ ve $(\frac12, 1) \cdot (0, 1) = 1$'dir.
2. $(x, y) \mapsto (-y, x)$ dönmesi $(1, 0)$'ı $(0, 1)$'e, $(\frac12, 1)$'i $(-1, \frac12) = -(1, -\frac12)$'ye götürür. Demek ki $L$'nin bir tabanını $L^*$'ın bir tabanına götürür. @thm:ftr-gaussian gereğince $\hat f(\xi) = \frac1t e^{-\pi|\xi|^2/t}$'dir ve bir dönme uzunlukları korur, dolayısıyla $\sum_{v \in L} e^{-\pi t|v|^2} = \frac1t \sum_{v \in L} e^{-\pi|v|^2/t}$ olur.
:::

::: solution exr:psum-nyquist
Frekanslar $100$ ve $150$ hertzdir, dolayısıyla Nyquist hızı $300$'dür. Saniyede $250$ örnekle $150$ frekansı $150 - 250 = -100$'e katlanır: $t = \frac{n}{250}$'de $\sin(300\pi t) = \sin(300\pi t - 2\pi n) = \sin(-200\pi t)$ olur. Demek ki $\cos(200\pi t) - \sin(200\pi t)$'nin örnekleri aynıdır. Sinyalin iki dalgası artık birbirinden ayırt edilemez.
:::

::: solution exr:psum-coth-a
1. $f(x) = \frac{1}{a^2 + x^2} = \frac{1}{a^2} \cdot \frac{1}{1 + (x/a)^2}$ için @prop:ftr-rules gereğince $\hat f(\xi) = \frac\pi a e^{-2\pi a|\xi|}$'dir. İki fonksiyon da @eq:psum-decay koşulunu sağlar. $\hat f(k)$'lerin toplamı $\frac\pi a \cdot \frac{1 + e^{-2\pi a}}{1 - e^{-2\pi a}} = \frac\pi a \coth \pi a$'dır.
2. $2 \sum_{n \ge 1} \frac{1}{a^2 + n^2} = \frac\pi a \coth \pi a - \frac{1}{a^2}$. $\coth y = \frac1y + \frac y3 + O(y^3)$ eşitliğinden sağ taraf $\frac{\pi^2}{3} + O(a^2)$'dir. $a$ azalarak $0$'a yakınsarken sol taraf artarak $2 \sum \frac{1}{n^2}$'ye yakınsar. Demek ki $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ olur.
:::

::: solution exr:psum-zeta-four
$g$, $(-2, 2)$ dışında $0$'dır, dolayısıyla $\sum_n f(n) = 2 \sum_n g(2n) = 2g(0) = \frac43$ olur; burada $g(0) = \int \Lambda^2 = \frac23$'tür. @prop:ftr-rules gereğince $\hat f(\xi) = \hat g(\frac\xi2) = \operatorname{sinc}(\frac\xi2)^4$'tür. Demek ki $f$, @eq:psum-decay koşulunu sağlar. Dönüşüm $k = 0$'da $1$, öbür çift $k$'lerde $0$, tek sayı olan $k$'lerde $\frac{16}{\pi^4 k^4}$'tür. Formül $\frac43 = 1 + \frac{32}{\pi^4} \sum_{k \text{ tek}, \, k > 0} \frac{1}{k^4}$ verir, dolayısıyla tek sayı olan $k$'ler üzerinden toplam $\frac{\pi^4}{96}$'dır. Çift $k$'ler toplamın tamamının $\frac{1}{16}$'sını ekler. Demek ki $\sum \frac{1}{k^4} = \frac{16}{15} \cdot \frac{\pi^4}{96} = \frac{\pi^4}{90}$ olur.
:::

::: solution exr:psum-fejer
$\operatorname{sinc}^2$'nin dönüşümü $\Lambda$'dır, dolayısıyla $\hat f(\xi) = \Lambda(\frac\xi N)$ olur. İki fonksiyon da @eq:psum-decay koşulunu sağlar ve iddia @eq:psum-poisson eşitliğidir. $N = 1$ için yalnızca $k = 0$ kalır ve $\sum_n \frac{\sin^2 \pi(x + n)}{\pi^2 (x + n)^2} = 1$ olur. Burada $\sin^2 \pi(x + n) = \sin^2 \pi x$'tir ve bu, formülü verir. $x = \frac12$'de formül $\sum_n \frac{4}{(2n + 1)^2} = \pi^2$ olur, dolayısıyla $\sum_n \frac{1}{(2n + 1)^2} = \frac{\pi^2}{4}$'tür.
:::

::: solution exr:psum-heat-small
1. $\theta = \pi$'de @eq:psum-heat eşitliğindeki $\pi - 2\pi k$ sayıları $\pi$'nin tek sayı katlarıdır; $\pm(2k + 1)\pi$'nin her biri bir kez geçer. $t = 0.1$ için $k = 0$ terimi $2\sqrt{10\pi} \, e^{-5\pi^2/2} = 2.16 \cdot 10^{-10}$ verir ve sonraki terim bunun $e^{-20\pi^2}$ katıdır.
2. Fark, $k \ne 0$ üzerinden toplamdır ve pozitiftir. $|\theta| \le \pi$ için $|\theta - 2\pi k| \ge (2|k| - 1)\pi$'dir. Demek ki toplam en çok $2\sqrt{\pi/t} \, \sum_{k \ge 1} e^{-(2k-1)^2\pi^2/(4t)} = H_t(\pi)$'dir.
3. $n = 0$ terimi $1$'dir, dolayısıyla kısmi toplamlar $10^{-16}$'ya yakın hatalarla yuvarlanır. Sonuç $2 \cdot 10^{-10}$'a yakındır, dolayısıyla en iyi durumda basamaklarının altısı doğrudur.
:::

::: solution exr:psum-gauss-small
$G(3) = 1 + 2e^{2\pi i/3} = i\sqrt3$. $p = 7$ için $\overline\eta = \zeta^6 + \zeta^5 + \zeta^3$'tür. Demek ki $\eta + \overline\eta = -1$, yani bütün $\zeta, \dots, \zeta^6$ kuvvetlerinin toplamıdır. $\eta\overline\eta$ çarpımında dokuz terimin üçü $1$'dir, öbürleri $\zeta, \dots, \zeta^6$'dır ve her biri bir kez geçer, dolayısıyla $\eta\overline\eta = 3 - 1 = 2$ olur. Demek ki $\eta$, $X^2 + X + 2$'nin bir köküdür, yani $\eta = \frac{-1 \pm i\sqrt7}{2}$'dir. Şimdi $\sin \frac{2\pi}{7} > \sin \frac\pi7$ olduğundan $\operatorname{Im} \eta = \sin \frac{2\pi}{7} + \sin \frac{4\pi}{7} - \sin \frac\pi7 > 0$'dır. İşaret $+$'dır. $n = 1, \dots, 6$ için $7$ modülünde $n^2$ kareleri $1, 4, 2, 2, 4, 1$'dir, dolayısıyla $G(7) = 1 + 2\eta = i\sqrt7$ olur. $3$ ve $7$, $4$ modülünde $3$ olduğundan ikisi de önermeyle uyuşur.
:::

::: solution exr:psum-sine-own
1. Her $n$ için $f(\frac n\nu) = A \sin(2\pi n + \varphi) = A \sin \varphi$'dir. Örnekler bir sabit gösterir.
2. $f(\frac{n}{2\nu}) = (-1)^n A \sin \varphi$. $\varphi$ ve $\pi - \varphi$ fazlı dalgaların örnekleri aynıdır ve $\cos \varphi = 0$ olmadıkça bu dalgalar farklıdır. $\varphi = 0$ için bütün örnekler $0$'dır.
3. $f(0) = A \sin \varphi$ ve $f(\frac1W) = A \cos \varphi \, \sin \frac{2\pi\nu}{W} + A \sin \varphi \, \cos \frac{2\pi\nu}{W}$'dir. $0 < \frac{2\pi\nu}{W} < \pi$ olduğundan $\sin \frac{2\pi\nu}{W}$ çarpanı $0$ değildir ve $A \cos \varphi$'yi bulabiliriz. O zaman $f(x) = A \cos \varphi \, \sin 2\pi\nu x + A \sin \varphi \, \cos 2\pi\nu x$ olur.
:::

::: hint exr:psum-poisson-variation
1. $|f(y)| \le \int_n^{n+1} |f|$ olan bir $y \in [n, n + 1]$ vardır ve $|f(x) - f(y)| \le \int_n^{n+1} |f'|$'dür. Sınırların toplamı $\lVert f \rVert_1 + \lVert f' \rVert_1$'dir.
2. $f(b + n) - f(a + n)$'yi $f'$'nün integrali olarak yazın, $n$ üzerinden toplam alın ve @thm:fub-tonelli teoremini kullanın. Değişim en çok $\lVert f' \rVert_1$'dir.
3. $f_{\mathrm{per}}$ sürekli ve sınırlı değişimlidir. $x = 0$'da @thm:fejr-jordan teoremini gerçek ve sanal kısımlarına uygulayın.
:::

::: solution exr:psum-theta-hermite
1. @eq:psum-poisson-zero gereğince $\sum_n f(n) = \sum_k \hat f(k) = \lambda \sum_n f(n)$ olur. $\lambda \ne 1$ olduğundan toplam $0$'dır.
2. $\lambda = -1$ ile $\sum_n n^2 e^{-\pi n^2} = \frac{1}{4\pi} \vartheta(1)$ olur. $\vartheta$ serisinin terim terim türevi alınabilir, dolayısıyla $\vartheta'(1) = -\pi \sum_n n^2 e^{-\pi n^2} = -\frac14 \vartheta(1)$'dir.
3. $t = e^{2u}$ ile @eq:psum-theta gereğince $\varphi(-u) = e^{-u/2} \vartheta(e^{-2u}) = e^{-u/2} e^u \vartheta(e^{2u}) = \varphi(u)$ olur. Demek ki $0 = \varphi'(0) = \frac12 \vartheta(1) + 2\vartheta'(1)$'dir.
:::

::: hint exr:psum-lattice-theta
1. $e^{-\pi t|x|^2}$ için @thm:psum-lattice teoremini ve $t \to 0$ iken $\vartheta_{L^*}(\frac1t) \to 1$ olmasını kullanın.
2. $\operatorname{vol}(L) = 1$'dir, çünkü $\operatorname{vol}(L^*)$'a eşittir. 1\. maddeyi, $t^{n/2}$ yerine $(\sqrt z)^n$ ile, @thm:cif-identity gereğince $\operatorname{Re} z > 0$'a genişletin. Sonra $\vartheta_L(z + i) = \vartheta_L(z)$ eşitliğini kullanın.
3. $z_1 = \frac{1}{z + i}$ ve $z_2 = \frac{1}{z_1 + i}$ olsun. Üç adım, $P(z) = \sqrt{z + i} \sqrt{z_1 + i} \sqrt{z_2 + i}$ ile $\vartheta_L(z) = P(z)^n \vartheta_L(z)$ verir. $z z_1 z_2 = -i$, dolayısıyla $P^2 = i$ olduğunu kontrol edin. $P$ süreklidir, dolayısıyla sabittir ve $z = e^{-\pi i/6}$'da $(e^{\pi i/12})^3 = e^{\pi i/4}$'tür. Şimdi $z > 0$ alın; orada $\vartheta_L(z) > 0$'dır. Sabit noktayı almayın: $\vartheta_L$ orada $0$ olabilir.
:::

::: hint exr:psum-oversampling
1. Kutular $[-\frac W2, \frac W2]$ üzerinde $\mathbf{1}$ ve $[-\frac{W-1}{2}, \frac{W-1}{2}]$ üzerinde $\frac{1}{W-1}$'dir.
2. $\frac1W \sum_n f(\frac nW) e_n$ serisi, @eq:psum-band-series gereğince $\hat f$'nin $W$ periyoduyla genişletilmiş hâlidir. $\frac12 < |\xi| < W - \frac12$ için $0$'dır. Demek ki $\hat\kappa$ ile çarpımı $\hat f$'dir. Terim terim geri dönüştürün.
3. $|n| > N \ge 2W|x|$ için $|\kappa(x - \frac nW)| \le \frac{C}{n^2}$ olur, $\operatorname{sinc}$ için ise yalnızca $|\operatorname{sinc}(Wx - n)| \le \frac{C}{|n|}$ vardır. Cauchy-Schwarz eşitsizliğini ve @eq:psum-sampling-energy eşitliğini kullanın.
:::

::: hint exr:psum-zeta-general
1. $\int_0^\infty f(nt) t^{s-1} \, dt = n^{-s} M_f(s)$. Toplam ile integral @thm:fub-tonelli ve @thm:mct-dominated gereğince yer değiştirir.
2. $f$ ve $\hat f$ çift fonksiyon olduğundan $\sum_{n \ge 1} f(nt) = \frac1t \sum_{k \ge 1} \hat f(\frac kt) + \frac{\hat f(0)}{2t} - \frac{f(0)}{2}$ olur. Birinci terimin $(0, 1)$ üzerindeki integralinde $t = \frac1u$ koyun.
3. $(1, \infty)$ üzerindeki integral $s$'nin bir tam fonksiyonudur, dolayısıyla formül @thm:cif-identity gereğince $s \ne 1$ olan $\operatorname{Re} s > 0$ için geçerlidir. $f$ ile $\hat f$ yer değiştirip $s$ yerine $1 - s$ konunca sağ tarafı değişmez. Gauss fonksiyonu için $M_f(s) = \frac12 \pi^{-s/2} \Gamma(\frac s2)$'dir ve sonuç $\Lambda(s) = \Lambda(1 - s)$ olur.
:::

::: hint exr:psum-shannon
1. $W = 2F$ alın. Shannon $f$'yi bant üzerinde bir integral olarak yazar ve örneklerini $\hat f$'nin oradaki Fourier katsayıları olarak okur. Bu, $L^2$'deki bant sınırlı fonksiyonları kapsar. $\sin 2\pi F x$ dalgasını kapsamaz.
2. Fonksiyonlar, herhangi $a_n$ sayılarıyla $\sum_{n=1}^{2FT} a_n \operatorname{sinc}(2Fx - n)$'dir. @eq:psum-sampling-energy eşitliğini kullanın.
3. $f$ ve $f'$, $\frac{2n}{W}$ noktalarında $0$ olsun. $f'$'nün dönüşümü $2\pi i \xi \hat f(\xi)$'dir. $\xi$ ve $\xi - \frac W2$'deki değerleri toplayarak iki örnek ailesini de $[0, \frac W2]$ üzerinde Fourier katsayıları olarak yazın. Demek ki hemen her $\xi \in [0, \frac W2]$ için $\hat f(\xi) + \hat f(\xi - \frac W2) = 0$ ve $\xi \hat f(\xi) + (\xi - \frac W2) \hat f(\xi - \frac W2) = 0$ olur. Bu sistemin determinantı $-\frac W2$'dir.
:::

::: hint exr:psum-jacobi
1. Kısım 7.4'ün kontrol sorusundaki gibi, @eq:psum-poisson eşitliğini $x = \frac12$'de kullanın.
2. $m + n$ çift sayıysa $m = a + b$ ve $n = a - b$ koyun, dolayısıyla $m^2 + n^2 = 2a^2 + 2b^2$ olur. Tek sayıysa $a$ ve $b$'nin ikisi de $\mathbb{Z} + \frac12$'dedir. $\vartheta_2(t)^2$ için $a$ ve $b$'den biri tam sayı, öbürü $\mathbb{Z} + \frac12$'dedir.
3. $\vartheta_3^4 - \vartheta_4^4$, karelerin toplamı ile farkının çarpımıdır.
:::

::: solution exr:psum-theta-compute
Birinci toplamın hatası $2 \sum_{n > N} e^{-\pi n^2 t}$'dir; ikincininki, $\frac1t$ ve $N'$ ile aynı ifadenin $t^{-1/2}$ katıdır. Paketin `TestThetaTerms` testi en küçük sayıları bulur:

| $t$ | $N$ | $N'$ | $\vartheta(t)$ |
| --- | --- | --- | --- |
| 0.01 | 26 | 0 | 10.0000000000 |
| 0.1 | 8 | 0 | 3.1622776602 |
| 1 | 2 | 2 | 1.0864348112 |

$t = 0.01$'de iki toplam da dokuz ondalık basamağa kadar $\vartheta(t) = 10$ ve $\sqrt t \, \vartheta(t) = 1$ verir; birincisi $53$ terimden, ikincisi tek bir terimden.
:::

::: solution exr:psum-lean
$\sqrt a$'yı `Real.sqrt_eq_rpow` ile $a^{1/2}$ kuvveti olarak yazın, yasayı kullanın ve $\sqrt a \ne 0$'ı sadeleştirin.

```lean
import Mathlib

open Real

theorem sqrt_mul_tsum_exp {a : ℝ} (ha : 0 < a) :
    √a * ∑' n : ℤ, Real.exp (-π * a * (n : ℝ) ^ 2) =
      ∑' n : ℤ, Real.exp (-π / a * (n : ℝ) ^ 2) := by
  have h : √a ≠ 0 := (Real.sqrt_pos.2 ha).ne'
  rw [Real.tsum_exp_neg_mul_int_sq ha, ← Real.sqrt_eq_rpow, ← mul_assoc,
    mul_one_div_cancel h, one_mul]
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
