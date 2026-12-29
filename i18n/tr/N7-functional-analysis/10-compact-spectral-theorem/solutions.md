---
title: "Çözümler"
source: content/N7-functional-analysis/10-compact-spectral-theorem/solutions.md
source_hash: "79756538"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cst-examples
1. $\lambda = 0$ için çözümler $u = c_0 + c_1 x$'tir ve koşullar $c_0 = 0$ ve $c_1 = 0$ verir. $\lambda = -\nu^2 < 0$ için $u(0) = 0$, $u = c \sinh(\nu x)$ verir ve $u'(1) = c \nu \cosh\nu = 0$, $c = 0$ verir. $\lambda = \omega^2 > 0$ için $u = c \sin(\omega x)$ ve $u'(1) = c \omega \cos\omega = 0$ olur. Demek ki $\omega = (n - \frac12) \pi$'dir ve özdeğerler, $n \ge 1$ için $\sin((n - \frac12) \pi x)$ çözümleriyle $\lambda = (n - \frac12)^2 \pi^2$'dir.
2. Hayır. @prop:cst-string gereğince $\lambda \ne 0$ ile $u = \lambda K u$, ancak ve ancak $-u'' = \lambda u$ ise geçerlidir. Burada $-u'' = \pi^2 \sin(\pi x) + 4 \pi^2 \sin(2 \pi x)$'tir ve bu, $u$'nun bir katı değildir. Ayrıca $-(K u)'' = u \ne 0$ olduğundan $K u \ne 0$'dır. Demek ki $K u$, $u$'nun bir katı değildir.
3. $4/\pi^3 - \frac18 = 0.004006$'dır. $x = \frac12$'de $\sin(n \pi/2)$, $n = 1, 3, 5, \ldots$ için $1, -1, 1, \ldots$'dir, dolayısıyla seri $\frac{4}{\pi^3} (1 - \frac{1}{27} + \frac{1}{125} - \cdots)$ olur. Terimleri işaret değiştirir ve modülce azalır, dolayısıyla toplam birinci ile ikinci kısmi toplam arasındadır. Böylece ilk terim, $\frac18$ toplamının üstündedir.
:::

::: answer chk:cst-theorem
1. $T$'nin özdeğerleri $1/n$, özvektörleri $\ell^2$'nin $\delta_n$ birim vektörleridir ve $\lVert T \rVert = 1$'dir. Demek ki, modülü $1$ olan çarpanlar farkıyla, $\mu_n = 1/n$ ve $e_n = \delta_n$'dir. Burada $\ker T = \{0\}$'dır ve $e_n$'ler tamdır.
2. @prop:cst-norm-eigenvalue gereğince $1$ ya da $-1$ bir özdeğerdir. $1$ özdeğer olmadığından $-1$ bir özdeğerdir ve $\langle x, T x \rangle$, birim bir özvektörde $-1$ değerini alır.
3. $u$ ve $v$ doğrusal bağımsız olduğundan, ancak ve ancak $\langle u, x \rangle = \langle v, x \rangle = 0$ ise $T x = 0$ olur. Demek ki $\ker T = \{u, v\}^\perp$'dir. Ayrıca $T u = u$ ve $T v = -v$'dir, dolayısıyla $\mu_1 = 1$, $\mu_2 = -1$, $e_1 = u$, $e_2 = v$ olur (ya da $|\mu_1| = |\mu_2|$ olduğundan öteki sırada). Açılım, $T$'nin formülünün kendisidir.
:::

::: answer chk:cst-min-max
1. $K 1 = \frac12 x (1 - x)$'tir, dolayısıyla $R_K(1) = \langle 1, K 1 \rangle / \langle 1, 1 \rangle = \int_0^1 \frac12 x (1 - x) \, dx = \frac{1}{12} = 0.083333$ olur. @prop:cst-rayleigh-bound gereğince bu, $\mu_1 = 1/\pi^2 = 0.101321$ için bir alt sınırdır ve $\%17.8$ düşüktür. $1$ test fonksiyonu uçlarda sıfır değildir, dolayısıyla $\sin(\pi x)$'ten uzaktır.
2. Pozitif özdeğerler $1, \frac13, \frac15, \ldots$'dir, dolayısıyla $e_1^+ = \delta_1$ ve $e_2^+ = \delta_3$ ile $\mu_1^+ = 1$ ve $\mu_2^+ = \frac13$'tür.
3. $j = 1$ için algoritma $\rho_1 = \max \{ R_T(x) : x \in E_m, \, x \ne 0 \}$ verir. $E_m \subseteq E_{m'}$ ise $E_{m'}$ üzerindeki maksimum daha çok vektör üzerinden alınır, dolayısıyla en az o kadar büyüktür.
:::

::: answer chk:cst-functions
1. $f(\mu) = \mu^2$ ve $\ker K = \{0\}$ ile, $e_n = \sqrt2 \sin(n \pi x)$ olmak üzere, $K^2 f = \sum_n \frac{1}{n^4 \pi^4} \langle e_n, f \rangle e_n$ olur. Özdeğerler $1/(n^4 \pi^4)$'tür.
2. Modüller $1, \frac12, \frac13, \ldots$'tür, dolayısıyla $s_1 = 1$, $s_2 = \frac12$ ve $s_3 = \frac13$'tür.
3. Evet: $V$ kompakttır, dolayısıyla @prop:fred-ideal gereğince $V V^*$ kompakttır. Normu, @thm:sptr-adjoint ve @prop:cst-volterra-norm gereğince $\lVert V^* \rVert^2 = \lVert V \rVert^2 = 4/\pi^2$'dir.
:::

::: answer chk:cst-hilbert-schmidt
1. Hayır. $\delta_n$ birim vektörleri için $\sum_n \lVert \delta_n \rVert^2 = \infty$'dur. Özdeşlik kompakt da değildir, çünkü $n \ne m$ için $\lVert \delta_n - \delta_m \rVert = \sqrt2$'dir ve bu yüzden $(\delta_n)$'nin yakınsak bir alt dizisi yoktur.
2. $\lVert T \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 x^2 y^2 \, dy \, dx = \frac19$'dur, dolayısıyla $\lVert T \rVert_{\mathrm{HS}} = \frac13$'tür. Ayrıca $T f = \langle x, f \rangle \, x$'in rankı birdir ve sıfırdan farklı tek özdeğeri $\lVert x \rVert^2 = \frac13$'tür, dolayısıyla $\lVert T \rVert = \frac13$ de olur. Rank bir için iki norm aynıdır.
3. Bir $(u_n)$ tam ortonormal sistemi için $\sum_n \lVert S T u_n \rVert^2 \le \lVert S \rVert^2 \sum_n \lVert T u_n \rVert^2 = \lVert S \rVert^2 \lVert T \rVert_{\mathrm{HS}}^2$ olur.
:::

::: answer chk:cst-mercer
1. $x - y$ değildir, çünkü $k(y, x) = -k(x, y)$'dir ve bu, $x \ne y$ için $\overline{k(x, y)}$'den farklıdır. Ayrıca her $x$ için $k(x, x) = 0$'dır. $x y$ çekirdeği öyledir, çünkü $\sum_{i, j} \overline{c_i} x_i x_j c_j = |\sum_j c_j x_j|^2 \ge 0$'dır.
2. Çekirdek $e^x e^y$'dir; aynı akıl yürütme gereğince bir Mercer çekirdeğidir. İzi $\int_0^1 e^{2x} \, dx = (e^2 - 1)/2 = 3.194528$'dir. $T f = \langle e^x, f \rangle e^x$ operatörünün rankı birdir, dolayısıyla sıfırdan farklı tek özdeğeri izdir: $\lVert e^x \rVert^2 = (e^2 - 1)/2$.
3. Hayır. Tekil değerleri @prop:cst-volterra-norm gereğince $1/((n - \frac12) \pi)$'dir ve harmonik seride olduğu gibi $\sum_n 1/((n - \frac12) \pi) = \infty$'dur. $\lVert V \rVert_{\mathrm{HS}}^2 = \frac12$ olan bir Hilbert-Schmidt operatörüdür.
:::

::: answer chk:cst-integral-equations
1. Burada $g = e_2/\sqrt2$'dir, dolayısıyla $n \ne 2$ için $\langle e_n, g \rangle = 0$ olur. @thm:cst-hilbert-schmidt-solution gereğince, ancak ve ancak $\lambda \ne 4 \pi^2$ ise bir çözüm vardır. Bu çözüm $f = 4 \pi^2 \sin(2 \pi x) / (4 \pi^2 - \lambda)$'dır. $n \ne 2$ olmak üzere $\lambda = n^2 \pi^2$ için $\sin(n \pi x)$'in her katı eklenebilir.
2. $N(100) = \lfloor 10/\pi \rfloor = \lfloor 3.183 \rfloor = 3$'tür. $\pi^2$, $4 \pi^2$ ve $9 \pi^2 = 88.8$ özdeğerleri $100$'ün altındadır, $16 \pi^2 = 157.9$ değildir.
3. $\langle e_1, x \rangle = \sqrt2/\pi$ katsayısı $0$ değildir ve $\lambda \mu_1 / (1 - \lambda \mu_1) = \lambda/(\pi^2 - \lambda)$ çarpanı sonsuza ıraksar. Demek ki $\lVert f \rVert \to \infty$ olur ve $f$, $\sin(\pi x)$'in büyük bir katına yakındır. Kapalı biçimde, paydada $\sin\sqrt\lambda \to 0$ olur.
:::

::: answer chk:cst-link-n4
1. Problemin özdeğerleri, $\sin(n \pi t / 2)$ özfonksiyonlarıyla, $\lambda_n = n^2 \pi^2 / 4$'tür. Demek ki $T_G$'nin özdeğerleri $n \ge 1$ için $4/(n^2 \pi^2)$'dir.
2. $y = t (1 - t)$ için $D(y, y) = \int_0^1 (1 - 2t)^2 + t^2 (1 - t)^2 \, dt = \frac13 + \frac{1}{30} = \frac{11}{30}$ ve $\langle y, y \rangle = \frac{1}{30}$'dur. Demek ki $R[y] = 11$ ve $\lambda_1 \le 11$ olur. Bu üst sınır $1 + \pi^2 = 10.8696$'nın $\%1.2$ üstündedir.
:::

## Çözümler

::: solution exr:cst-kernel-quadratic
1. $T f(x) = x^2 \int_0^1 f + \int_0^1 y^2 f(y) \, dy$'dir, dolayısıyla görüntü kümesi $x^2$ ve $1$'in germesinin içindedir ve ikisini de içerir. $u = a x^2 + b$ için şu geçerlidir:
$$ T u = \Big( \frac{a}{3} + b \Big) x^2 + \frac{a}{5} + \frac{b}{3} . $$
$(x^2, 1)$ tabanında matris $\begin{pmatrix} 1/3 & 1 \\ 1/5 & 1/3 \end{pmatrix}$'tür ve özdeğerleri $\mu = \frac13 \pm \frac{1}{\sqrt5}$, yani $0.780547$ ve $-0.113880$'dir. $\frac{a}{3} + b = \mu a$ denklemi $b = \pm a/\sqrt5$ verir, dolayısıyla özfonksiyonlar $x^2 \pm 1/\sqrt5$'tir. Öteki özvektörler $\ker T$'nin içindedir; $T$ öz-eşlenik olduğundan $\ker T$ görüntü kümesinin ortogonal tümleyenidir.
2. Toplam $\frac23 = \int_0^1 2 x^2 \, dx$'tir. Karelerin toplamı $2 (\frac19 + \frac15) = \frac{28}{45}$'tir ve
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 (x^4 + 2 x^2 y^2 + y^4) \, dy \, dx = \frac15 + \frac29 + \frac15 = \frac{28}{45} , $$
olur; bu, @prop:cst-hs-compact ile @thm:cst-hilbert-schmidt-kernel sonuçlarının söylediği gibidir.
3. Hayır. Bir Mercer çekirdeği pozitif bir operatör verir, $T$'nin ise $\frac13 - \frac{1}{\sqrt5}$ negatif özdeğeri vardır. Doğrudan bakılırsa, $0$ ve $1$ noktalarında $\begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}$ matrisinin determinantı $-1$'dir, dolayısıyla matris pozitif yarı tanımlı değildir.
:::

::: solution exr:cst-hs-volterra
@prop:cst-volterra-norm ve @thm:cst-hilbert-schmidt-kernel gereğince
$$ \lVert V^* V \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 \big( 1 - \max(x, y) \big)^2 \, dy \, dx = 2 \int_0^1 x (1 - x)^2 \, dx = 2 \cdot \frac{1}{12} = \frac16 , $$
olur, çünkü integrand $y \le x$ için $(1 - x)^2$'dir. $V^* V$'nin özdeğerleri $4/((2n - 1)^2 \pi^2)$'dir, dolayısıyla @prop:cst-hs-compact, $\sum_n 16/((2n - 1)^4 \pi^4) = \frac16$ ve $\sum_n (2n - 1)^{-4} = \pi^4/96$ verir.
:::

::: solution exr:cst-rayleigh-second
1. $s = x - \frac12$ olsun. O zaman $x (1 - x) = \frac14 - s^2$ ve $1 - 2x = -2s$'dir, dolayısıyla $f$, $s$'ye göre tek fonksiyondur. $n$ tek sayı iken $\sin(n \pi x) = \sin(n \pi/2 + n \pi s) = \pm \cos(n \pi s)$, $s$'ye göre çift fonksiyondur. Demek ki çarpım $s$'ye göre tek fonksiyondur ve $-\frac12 \le s \le \frac12$ üzerindeki integrali $0$'dır.
2. $K f$, $u(0) = u(1) = 0$ ile $-u'' = f$ denklemini çözer; bu şunları verir:
$$ K f(x) = \frac{x}{60} - \frac{x^3}{6} + \frac{x^4}{4} - \frac{x^5}{10} , \qquad \langle f, K f \rangle = \frac{1}{8400} , \qquad \langle f, f \rangle = \frac{1}{210} . $$
Demek ki $R_K(f) = \frac{1}{40} = 0.025$'tir. Madde 1 ve @eq:cst-string-expansion gereğince $\langle f, K f \rangle = \sum_{n \text{ çift}} \mu_n |\langle e_n, f \rangle|^2 \le \mu_2 \lVert f \rVert^2$ olur. Demek ki $R_K(f) \le \mu_2 = 1/(4 \pi^2) = 0.0253303$'tür ve sınır $\%1.3$ düşüktür. $f$ fonksiyonunun biçimi $\sin(2 \pi x)$'in biçimidir: $(0, \frac12)$ üzerinde pozitif, $(\frac12, 1)$ üzerinde negatiftir.
:::

::: solution exr:cst-volterra-square
1. @thm:sptr-adjoint gereğince $T^* = (V^*)^2$'dir. $w = V^2 u$ ve $z = (V^*)^2 w = T^* T u$ olsun. O zaman $w'' = u$ ve $w(0) = w'(0) = 0$ olur. $V^* g(x) = \int_x^1 g$ olduğundan $(V^* g)' = -g$ ve $V^* g(1) = 0$'dır, dolayısıyla $z'' = w$ ve $z(1) = z'(1) = 0$ olur. Şimdi $u \ne 0$ ile $T^* T u = \mu u$ olsun. O zaman $V$ birebir olduğundan (@prop:bop-volterra-range) $\mu \lVert u \rVert^2 = \lVert T u \rVert^2 > 0$ olur. Demek ki $u = z/\mu$ süreklidir, sonra da $C^4$ sınıfındandır. $\mu u = z$'den şunlar çıkar: $\mu u'''' = w'' = u$, $u(1) = u'(1) = 0$, $\mu u''(0) = w(0) = 0$ ve $\mu u'''(0) = w'(0) = 0$.
2. $\kappa = \mu^{-1/4}$ olsun. $u'''' = \kappa^4 u$'nun çözümleri $u = A \cos\kappa x + B \sin\kappa x + C \cosh\kappa x + D \sinh\kappa x$'tir. $0$'daki koşullar $C = A$ ve $D = B$ verir. $1$'deki koşullar şunlardır:
$$ A (\cos\kappa + \cosh\kappa) + B (\sin\kappa + \sinh\kappa) = 0 , \qquad A (\sinh\kappa - \sin\kappa) + B (\cos\kappa + \cosh\kappa) = 0 . $$
Determinant $(\cos\kappa + \cosh\kappa)^2 - (\sinh^2\kappa - \sin^2\kappa) = 2 + 2 \cos\kappa \cosh\kappa$'dır. Demek ki ancak ve ancak $1 + \cos\kappa \cosh\kappa = 0$ ise bir $u \ne 0$ çözümü vardır ve o zaman bu çözüm, bir çarpan farkıyla, tektir. Tersine, böyle bir $u$ için $d = \mu u - T^* T u$ olsun. O zaman aynı dört koşulla $d'''' = 0$ olur, dolayısıyla $d$, $d''(0) = d'''(0) = 0$ olan bir kübik polinom, yani $d(1) = d'(1) = 0$ olan doğrusal bir fonksiyondur ve $d = 0$'dır. Demek ki $T^* T$'nin özdeğerleri, her biri basit olan $\kappa_n^{-4}$'lerdir ve $s_n(T) = \kappa_n^{-2}$'dir.
3. İkiye bölme $\kappa_1 = 1.875104$ ve $\kappa_2 = 4.694091$ verir, dolayısıyla $s_1(T) = 0.284413$ ve $s_2(T) = 0.045383$ olur. Böylece $\lVert V^2 \rVert = 0.284413$'tür ve $\lVert V \rVert^2 = 4/\pi^2 = 0.405285$'ten küçüktür.
:::

::: solution exr:cst-exp-kernel
1. $A(x) = e^{-x} \int_0^x e^y f(y) \, dy$ ve $B(x) = e^x \int_x^1 e^{-y} f(y) \, dy$ ile $u = A + B$ yazın. O zaman $A' = -A + f$ ve $B' = B - f$'dir, dolayısıyla $u' = B - A$ ve $u'' = B - f + A - f = u - 2 f$ olur. Ayrıca $A(0) = 0$ ve $B(1) = 0$'dır, dolayısıyla $u'(0) = B(0) = u(0)$ ve $u'(1) = -A(1) = -u(1)$ olur.
2. $u \ne 0$ ile $T u = \mu u$ olsun. O zaman $\mu \ne 0$'dır, çünkü sürekli $u$ için $T u = 0$, $u = \frac12 (-(T u)'' + T u) = 0$ verir ve özfonksiyonlar süreklidir. Demek ki $u = T u/\mu$, $C^2$ sınıfındandır ve iki koşulla birlikte $\mu (-u'' + u) = 2 u$ olur. Böylece $u'' = (1 - 2/\mu) u$ olur. $1 - 2/\mu = \nu^2 \ge 0$ ise $u = a \cosh\nu x + b \sinh\nu x$'tir (ya da $\nu = 0$ için $a + b x$). $0$'daki koşul $a = \nu b$ (ya da $b = a$) verir ve o zaman $u'(1) + u(1)$, $b$'nin pozitif bir sayıyla çarpımıdır, dolayısıyla $u = 0$ olur. Demek ki $\omega > 0$ ile $1 - 2/\mu = -\omega^2$ ve $\mu = 2/(1 + \omega^2)$'dir. O zaman $a = \omega b$ ile $u = a \cos\omega x + b \sin\omega x$'tir ve $u'(1) = -u(1)$ şunu verir:
$$ b \big( (1 - \omega^2) \sin\omega + 2 \omega \cos\omega \big) = 0 , \qquad \tan\omega = \frac{2 \omega}{\omega^2 - 1} . $$
Özfonksiyonlar $\omega \cos\omega x + \sin\omega x$'tir. Tersine, böyle bir $\omega$ için $d = T u - \mu u$ olsun. O zaman $d'(0) = d(0)$ ve $d'(1) = -d(1)$ ile $-d'' + d = 0$ olur ve yukarıdaki $\nu = 1$ durumu $d = 0$ verir.
3. İlk beş kök $\omega = 1.306542$, $3.673194$, $6.584620$, $9.631685$, $12.723241$'dir ve bunlara $\mu = 0.738811$, $0.138004$, $0.045088$, $0.021329$, $0.012279$ karşılık gelir. Toplamları $0.955511$'dir. Bütün özdeğerler pozitiftir, dolayısıyla $T$ pozitiftir ve $k$, @exr:cst-mercer-positive gereğince bir Mercer çekirdeğidir. @eq:cst-trace gereğince bütün özdeğerlerin toplamı $\int_0^1 1 \, dx = 1$'dir. Geri kalan $0.044489$ kuyruktadır: kökler $(n - 1) \pi$'ye yakındır ve $\mu_n$, $2/((n - 1)^2 \pi^2)$ gibi azalır.
:::

::: solution exr:cst-periodic-kernel
1. $n \ge 1$ için $\int_0^1 t^2 \cos(2 \pi n t) \, dt = \frac{1}{2 \pi^2 n^2}$'dir; $t$ ve $1$ ise $0$ verir. Demek ki $\int_0^1 g(t) \cos(2 \pi n t) \, dt = \frac{1}{4 \pi^2 n^2}$ olur. Ayrıca $\int_0^1 g = 0$'dır ve $g(1 - t) = g(t)$ sinüs katsayılarını $0$ verir. $x = 2 \pi t - \pi$ değişken değiştirmesinden sonra @thm:hilb-trig-complete gereğince $g$, $L^2$ içinde Fourier serisinin toplamıdır. $\sum_n \cos(2 \pi n t)/(2 \pi^2 n^2)$ serisi sürekli bir fonksiyona düzgün yakınsar ve $g$, $g(0) = g(1)$ ile süreklidir. Demek ki ikisi her noktada aynıdır.
2. $\cos(2 \pi n (x - y)) = \cos 2 \pi n x \cos 2 \pi n y + \sin 2 \pi n x \sin 2 \pi n y$ ile
$$ k(x, y) = \sum_{n \ge 1} \frac{1}{4 \pi^2 n^2} \big( c_n(x) c_n(y) + s_n(x) s_n(y) \big) , \qquad c_n = \sqrt2 \cos 2 \pi n x , \quad s_n = \sqrt2 \sin 2 \pi n x , $$
eşitliği $[0, 1]^2$ üzerinde düzgün olarak geçerlidir. Demek ki $T_k c_n = c_n/(4 \pi^2 n^2)$, $T_k s_n = s_n/(4 \pi^2 n^2)$ ve $T_k 1 = 0$ olur. $1, c_n, s_n$ sistemi @thm:hilb-trig-complete gereğince tamdır. Demek ki özdeğerler, her birinin katlılığı $2$ olan $1/(4 \pi^2 n^2)$'lerdir ve $\ker T_k$, $1$'in germesidir.
3. Periyodiklik gereğince $\lVert k \rVert_{L^2}^2 = \int_0^1 \int_0^1 g(x - y)^2 \, dy \, dx = \int_0^1 g(t)^2 \, dt = \frac{1}{720}$ olur. @prop:cst-hs-compact gereğince $\frac{1}{720} = 2 \sum_n \frac{1}{16 \pi^4 n^4}$, dolayısıyla $\sum_n 1/n^4 = 8 \pi^4/720 = \pi^4/90$ olur.
:::

::: solution exr:cst-sqrt-k
1. @prop:cst-square-root gereğince $\sqrt{K}$'nin özdeğerleri, $\sqrt2 \sin(n \pi x)$ özfonksiyonlarıyla $1/(n \pi)$'dir ve $\ker \sqrt{K} = \ker K = \{0\}$'dır.
2. Özfonksiyonlar tabanında $\lVert \sqrt K \rVert_{\mathrm{HS}}^2 = \sum_n 1/(n^2 \pi^2) = \frac16$'dır. Ama $\sum_n 1/(n \pi) = \infty$'dur, dolayısıyla $\sqrt K$ iz sınıfından değildir.
3. @thm:cst-hilbert-schmidt-kernel gereğince, @eq:cst-kernel-expansion açılımındaki gibi, $L^2([0, 1]^2)$ içinde $h = \sum_n \frac{2}{n \pi} \sin(n \pi x) \sin(n \pi y)$ ile $\sqrt K = T_h$'dir. Şimdi $2 \sin a \sin b = \cos(a - b) - \cos(a + b)$ olduğundan şu geçerlidir:
$$ \begin{aligned} h(x, y) &= \frac1\pi \sum_n \frac{\cos(n \pi (x - y)) - \cos(n \pi (x + y))}{n} \\ &= \frac1\pi \Big( -\log \Big| 2 \sin \frac{\pi (x - y)}{2} \Big| + \log \Big| 2 \sin \frac{\pi (x + y)}{2} \Big| \Big) . \end{aligned} $$
$\theta$'ya bağlı seriler $L^2[-\pi, \pi]$ içinde yakınsar ve $2\pi$ periyotludur. $[0, 1]^2$ üzerindeki bir $F(\pi (x \pm y))$ fonksiyonu için $\int \!\! \int |F(\pi (x \pm y))|^2 \le \frac{1}{\pi} \int_{-\pi}^{\pi} |F|^2$ olur, dolayısıyla yerine koyma $L^2([0, 1]^2)$ içindeki yakınsamayı korur. $2$ çarpanları oranda sadeleşir.
:::

::: solution exr:cst-weyl-square
1. $\sin(m \pi x) \sin(n \pi y)$'ye uygulanan $-\Delta$, onun $\pi^2 (m^2 + n^2)$ katını verir. Demek ki özdeğerler $\pi^2 (m^2 + n^2)$'dir ve $r = \sqrt t/\pi$ ile, ancak ve ancak $m^2 + n^2 \le r^2$ ise $\pi^2 (m^2 + n^2) \le t$ olur.
2. Sayılan her $(m, n)$ noktasına $[m - 1, m] \times [n - 1, n]$ birim karesini verin. Bu kareler örtüşmez ve $Q_r = \{ u, v \ge 0, \, u^2 + v^2 \le r^2 \}$ çeyrek diskinin içindedir. Demek ki $N(t) \le \pi r^2/4$ olur. $Q_{r - \sqrt2}$'nin her noktası, $m^2 + n^2 \le r^2$ olan bir noktanın karesinin içindedir, dolayısıyla $r > \sqrt2$ için $N(t) \ge \pi (r - \sqrt2)^2/4$ olur. İki sınır da, $1$'e yakınsayan bir çarpan farkıyla, $\pi r^2/4 = t/(4 \pi)$'dir.
3. Yalnızca $(1, 2)$ ve $(2, 1)$ için $m^2 + n^2 = 5$'tir, dolayısıyla $5 \pi^2$ çift katlıdır. $50 = 1 + 49 = 25 + 25 = 49 + 1$'dir, dolayısıyla $50 \pi^2$'nin katlılığı, $(1, 7)$, $(5, 5)$ ve $(7, 1)$ ile, $3$'tür. Ayrıca $65 = 1 + 64 = 16 + 49$, $4$ katlılığını verir.
:::

::: solution exr:cst-resonance
1. $f = 1 + \lambda K f$ olduğundan bir $f$ çözümü süreklidir. Demek ki $f$, $-f'' = \lambda f$ ve $f(0) = f(1) = 1$ ile $C^2$ sınıfındandır. Verilen $f$, $-f'' = \lambda f$ denklemini çözer ve $f(0) = f(1) = \cos(\sqrt\lambda/2)/\cos(\sqrt\lambda/2) = 1$'dir. @prop:cst-string önermesinin ispatı gereğince $f - 1 = \lambda K f$ olur, dolayısıyla $f$ bir çözümdür. Bütün $n$ için $\lambda \ne n^2 \pi^2$ iken @thm:cst-hilbert-schmidt-solution gereğince tek çözümdür.
2. $\langle e_n, 1 \rangle$, tek $n$ için $2 \sqrt2/(n \pi)$, çift $n$ için $0$'dır. $\lambda = 5$ için @eq:cst-solution şunu verir:
$$ f(x) = 1 + \sum_{n \text{ tek}} \frac{20 \sin(n \pi x)}{n \pi (n^2 \pi^2 - 5)} . $$
$x = \frac12$'de $f(\frac12) = 1/\cos(\sqrt5/2) = 2.285969$'dur. $n \le 1, 3, 5, 7$ ile kısmi toplamlar $2.307334$, $2.282019$, $2.287286$ ve $2.285385$'tir.
3. $\lambda = n^2 \pi^2$ için denklem, ancak ve ancak $\langle e_n, 1 \rangle = 0$ ise, yani $n$ çift ise çözülebilir. $\lambda = 4 \pi^2$ için 1. maddenin formülü $f = \cos(2 \pi x - \pi)/\cos\pi = \cos(2 \pi x)$ verir ve bütün çözümler, $c \in \mathbb{C}$ olmak üzere, $\cos(2 \pi x) + c \sin(2 \pi x)$'tir.
:::

::: solution exr:cst-normal
$T^*$, @thm:fred-schauder gereğince kompakttır, dolayısıyla $A$ ve $B$ kompakttır. Bunlar öz-eşleniktir ve $T = A + i B$'dir. Ayrıca şu geçerlidir:
$$ 4 i (A B - B A) = (T + T^*)(T - T^*) - (T - T^*)(T + T^*) = 2 (T^* T - T T^*) = 0 . $$
@thm:cst-spectral teoremini $A$'ya uygulayın. O zaman $H$, $\ker A$ ile $A$'nın sıfırdan farklı $\alpha_j$ özdeğerlerinin, sayılabilir çoklukta ve her biri sonlu boyutlu olan $E_j$ özuzaylarının ortogonal toplamıdır. $A B = B A$ olduğundan $B$ her $E_j$'yi ve $\ker A$'yı kendi içine gönderir. $E_j$ üzerinde $B$, sonlu boyutlu bir uzay üzerinde öz-eşlenik bir operatördür, dolayısıyla $E_j$'nin, $B$'nin özvektörlerinden oluşan ortonormal bir tabanı vardır (@thm:spectral-real, @thm:spec-complex). $\ker A$ üzerinde $B$, @prop:cst-invariant gereğince kompakt ve öz-eşleniktir, dolayısıyla @thm:cst-spectral, $\ker A = (\ker A \cap \ker B) \oplus F$ verir; burada $F$, $B$'nin $\beta \ne 0$ özdeğerli özvektörleriyle gerilir.

Bunlar birlikte, $A e_n = \alpha_n e_n$, $B e_n = \beta_n e_n$ ve $(\alpha_n, \beta_n) \ne (0, 0)$ olan bir $(e_n)$ ortonormal dizisi verir. $\lambda_n = \alpha_n + i \beta_n \ne 0$ olsun; o zaman $T e_n = \lambda_n e_n$ olur. $H$, $\ker A \cap \ker B$ ile $e_n$'lerin kapalı germesinin ortogonal toplamıdır ve $\ker A \cap \ker B$ üzerinde $T = 0$'dır. Demek ki süreklilik gereğince $T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$ olur. Sonsuz çoklukta $n$ için $|\lambda_n| \ge \varepsilon > 0$ ise bunlar için $\lVert T e_n - T e_m \rVert^2 = |\lambda_n|^2 + |\lambda_m|^2 \ge 2 \varepsilon^2$ olur ve $(T e_n)$'nin yakınsak bir alt dizisi yoktur. Bu, kompaktlıkla çelişir, dolayısıyla $|\lambda_n| \to 0$ olur.
:::

::: solution exr:cst-min-max-proof
$e_j^+$'ları @thm:cst-spectral teoreminin $e_m$'leri arasından alın. Her $x$ için @eq:cst-expansion, $\langle x, T x \rangle = \sum_m \mu_m |\langle e_m, x \rangle|^2$ verir.

1. $\dim E = n$ olduğundan, $E$'den $\mathbb{K}^{n-1}$'e giden $x \mapsto (\langle e_1^+, x \rangle, \dots, \langle e_{n-1}^+, x \rangle)$ doğrusal dönüşümünün çekirdeği $\{0\}$'dan farklıdır. Çekirdekte birim bir $x$ vektörü alın. $\langle x, T x \rangle$ içinde $\mu_m < 0$ olan terimleri atın. $j < n$ olan $e_j^+$'ların terimleri $0$'dır ve ötekiler için $\mu_j^+ \le \mu_n^+$'dır, dolayısıyla Bessel eşitsizliği gereğince $\langle x, T x \rangle \le \mu_n^+ \sum_m |\langle e_m, x \rangle|^2 \le \mu_n^+$ olur. Demek ki $R_T$'nin $E$ üzerindeki minimumu en çok $\mu_n^+$'dır.
2. $x = \sum_{j \le n} c_j e_j^+ \ne 0$ için $\langle x, T x \rangle = \sum_{j \le n} \mu_j^+ |c_j|^2 \ge \mu_n^+ \sum_j |c_j|^2 = \mu_n^+ \lVert x \rVert^2$ olur. Demek ki bu uzay üzerinde $R_T$'nin minimumu $\mu_n^+$'dır ve $e_n^+$'da alınır. Madde 1 ile birlikte, @eq:cst-min-max eşitliğindeki maksimum vardır ve $\mu_n^+$'ya eşittir.
3. $T$'nin $p < n$ pozitif özdeğeri olsun. Madde 1'deki gibi $E$, $e_1^+, \dots, e_p^+$'ya ortogonal bir $x \ne 0$ içerir. O zaman $\langle x, T x \rangle$ içinde yalnızca $\mu_m < 0$ olan terimler kalır, dolayısıyla $R_T(x) \le 0$ olur. Böylece @eq:cst-min-max eşitliğinin sağ yanı en çok $0$'dır ve teoremin varsayımı gereklidir.
:::

::: solution exr:cst-mercer-proof
$T_k$ operatörü pozitiftir, dolayısıyla bütün $\mu_n$'ler pozitiftir.

1. $e_n$'ler süreklidir, dolayısıyla $k_N$ süreklidir ve $k_N(y, x) = \overline{k_N(x, y)}$ olur. $\mu_n e_n(x) \overline{e_n(y)}$ çekirdeği $f \mapsto \mu_n \langle e_n, f \rangle e_n$ operatörünü verir. Demek ki @eq:cst-expansion gereğince $\langle f, T_{k_N} f \rangle = \sum_{n > N} \mu_n |\langle e_n, f \rangle|^2 \ge 0$ olur.
2. $k_N(x, x)$ gerçektir. $k_N(x_0, x_0) < 0$ olduğunu varsayın. Süreklilik gereğince, $|x - x_0|, |y - x_0| < \varepsilon$ için $\operatorname{Re} k_N(x, y) < 0$ olan bir $\varepsilon > 0$ vardır. $f \ge 0$ sürekli, $0$'dan farklı ve bu aralığın dışında $0$ olsun. O zaman $\langle f, T_{k_N} f \rangle = \int \!\! \int f(x) \operatorname{Re} k_N(x, y) f(y) \, dy \, dx < 0$ olur; bu, 1. maddeyle çelişir.
3. Madde 2 gereğince her $N$ için $\sum_{n \le N} \mu_n |e_n(x)|^2 \le k(x, x) \le C = \max_x k(x, x)$ olur. Cauchy-Schwarz eşitsizliği gereğince $N < P$ için şu geçerlidir:
$$ \sum_{n = N+1}^{P} \mu_n |e_n(x)| \, |e_n(y)| \le \Big( \sum_{n > N} \mu_n |e_n(x)|^2 \Big)^{1/2} C^{1/2} . $$
4. Sabit $x$ için sağ yan, $N \to \infty$ iken, $y$'ye göre düzgün olarak $0$'a yakınsar. Demek ki seri, mutlak ve $y$'ye göre düzgün olarak, sürekli bir $h_x$ fonksiyonuna yakınsar. $f \in L^2[a, b]$ için terim terim integral alın: @thm:cst-hilbert-schmidt-solution teoreminin 1. maddesi gereğince $\int h_x(y) f(y) \, dy = \sum_n \mu_n \langle e_n, f \rangle e_n(x) = T_k f(x)$ olur. Demek ki her $f$ için $\int (h_x(y) - k(x, y)) f(y) \, dy = 0$'dır ve ikisi de sürekli olduğundan $h_x = k(x, \cdot)$ olur.
5. $y = x$'te 4. madde gereğince $\sum_n \mu_n |e_n(x)|^2 = k(x, x)$ olur. Kısmi toplamlar süreklidir ve artarak sürekli $k(x, x)$'e yakınsar, dolayısıyla @prop:nsp-dini gereğince yakınsama $[a, b]$ üzerinde düzgündür. Demek ki $\sup_x \sum_{n > N} \mu_n |e_n(x)|^2 \to 0$ olur ve 3. madde @eq:cst-mercer serisini $[a, b]^2$ üzerinde mutlak ve düzgün yakınsak yapar. @eq:cst-trace eşitliğini elde etmek için, $\int |e_n|^2 = 1$ ile, köşegendeki serinin terim terim integralini alın.
:::

::: solution exr:cst-weak-compactness
1. $s$ supremum olsun ve $\lVert x_n \rVert \le 1$, $\langle x_n, T x_n \rangle \to s$ olsun. @prop:wtop-sequential ve @thm:hilb-riesz-frechet gereğince bir alt dizi, $\lVert x \rVert \le 1$ olan bir $x$'e zayıf yakınsar. Bu alt diziyi tutun. @prop:fred-weak-to-norm gereğince normda $T x_n \to T x$ olur. O zaman
$$ \langle x_n, T x_n \rangle - \langle x, T x \rangle = \langle x_n, T x_n - T x \rangle + \langle x_n - x, T x \rangle \to 0 , $$
olur, çünkü birinci terim en çok $\lVert T x_n - T x \rVert$'tir ve ikincisi zayıf yakınsama gereğince $0$'a yakınsar. Demek ki $\langle x, T x \rangle = s$'dir.
2. $s > 0$ olsun. O zaman $x \ne 0$ ve $\langle x/\lVert x \rVert, T x / \lVert x \rVert \rangle = s/\lVert x \rVert^2 \le s$'dir, dolayısıyla $\lVert x \rVert = 1$ olur. Her $y$ ve gerçek $t$ için $\varphi(0) = 0$ ile $\varphi(t) = \langle x + t y, T(x + t y) \rangle - s \lVert x + t y \rVert^2 \le 0$ olur. Demek ki $\varphi'(0) = 2 \operatorname{Re} \langle y, T x - s x \rangle = 0$'dır. $y = T x - s x$ ile bu, $T x = s x$ verir.
3. Madde 2 gereğince yuvar üzerinde $\langle x, T x \rangle \le 0$ olur ve aynısı $-T$ için de geçerlidir. Demek ki her $x$ için $\langle x, T x \rangle = 0$ ve @prop:sptr-numerical-norm gereğince $\lVert T \rVert = 0$ olur. $M$ için $\langle f, M f \rangle = \int_0^1 x |f|^2 \le \lVert f \rVert^2 \le 1$'dir. $[1 - 1/n, 1]$ üzerinde $\sqrt{n}$, başka yerde $0$ olan $f$ için $\langle f, M f \rangle = 1 - 1/(2n)$ olur, dolayısıyla supremum $1$'dir. $\lVert f \rVert \le 1$ ile $\langle f, M f \rangle = 1$ ise $\int_0^1 (1 - x) |f|^2 \le \lVert f \rVert^2 - 1 \le 0$ olur, dolayısıyla hemen her yerde $f = 0$'dır; bu bir çelişkidir. Demek ki supremuma ulaşılmaz ve $M$ kompakt olmadığından 1. madde bozulur.
:::

::: solution exr:cst-trace-basis
1. $R = \sqrt T$ olsun (@prop:cst-square-root). O zaman $\langle u_n, T u_n \rangle = \langle R u_n, R u_n \rangle = \lVert R u_n \rVert^2$ olur. Özvektörlerin tam bir sisteminde (@cor:cst-eigenbasis) toplam $\sum_n \mu_n = \operatorname{tr} T < \infty$'dur, dolayısıyla $R$ bir Hilbert-Schmidt operatörüdür. $\sum_n \lVert R u_n \rVert^2$ toplamı sisteme bağlı değildir, dolayısıyla her $(u_n)$ için $\operatorname{tr} T$'dir.
2. $\langle 1, K 1 \rangle = \frac{1}{12}$'dir. $u_n = \sqrt2 \cos(n \pi x)$ için $K u_n$, $w(0) = w(1) = 0$ ile $-w'' = u_n$ denklemini çözer, dolayısıyla şu geçerlidir:
$$ K u_n = \frac{\sqrt2}{n^2 \pi^2} \big( \cos(n \pi x) - 1 + (1 - (-1)^n) \, x \big) . $$
$\int_0^1 x \cos(n \pi x) \, dx = ((-1)^n - 1)/(n^2 \pi^2)$ ile bu, $\langle u_n, K u_n \rangle$ için, çift $n$'de $1/(n^2 \pi^2)$, tek $n$'de $1/(n^2 \pi^2) - 8/(n^4 \pi^4)$ verir. Toplam, @prop:cst-basel ve @exr:cst-hs-volterra gereğince $\frac{1}{12} + \frac16 - \frac{8}{\pi^4} \cdot \frac{\pi^4}{96} = \frac16$'dır.
3. Madde 1'deki gibi $\sum_n \lVert R u_n \rVert^2 < \infty$ olur, dolayısıyla $R$ bir Hilbert-Schmidt operatörüdür. Özvektörlerin bir sisteminde aynı toplam $\sum_n \mu_n$'dir, dolayısıyla $\sum_n s_n(T) = \sum_n \mu_n < \infty$ olur.
:::

::: solution exr:cst-schmidt-best
1. $F$'nin $e_1, \dots, e_{N+1}$'in germesine kısıtlaması, $N + 1$ boyutlu bir uzayı boyutu en çok $N$ olan bir uzaya gönderir, dolayısıyla çekirdeği $\{0\}$'dan farklıdır. $x = \sum_{n \le N+1} c_n e_n$ onun içinde birim bir vektör olsun. O zaman $\lVert (T - F) x \rVert^2 = \lVert T x \rVert^2 = \sum_{n \le N+1} s_n^2 |c_n|^2 \ge s_{N+1}^2$ olur. $T$'nin en çok $N$ tekil değeri varsa $s_{N+1} = 0$ koyun.
2. @thm:cst-schmidt gereğince ilk $N$ terim, rankı $N$ olan ve $T$'ye uzaklığı $s_{N+1}$ olan bir operatör verir. Demek ki $s_{N+1}(T)$, $T$'nin, rankı en çok $N$ olan bir operatöre en küçük uzaklığıdır.
3. $A_{m-1}$ ve $B_{n-1}$, 2. maddedeki, rankı $m - 1$ ve $n - 1$ olan en iyi yaklaşımlar olsun. Toplamlarının rankı en çok $m + n - 2$'dir, dolayısıyla şu geçerlidir:
$$ s_{m+n-1}(A + B) \le \lVert A - A_{m-1} \rVert + \lVert B - B_{n-1} \rVert = s_m(A) + s_n(B) . $$
Şimdi $m = j$ ve $n = N + 1$ ile $A = T - F$ ve $B = F$ alın. $s_{N+1}(F) = 0$ olduğundan her $j$ için $s_{j+N}(T) \le s_j(T - F)$ olur. $F$ sonlu ranklı olduğundan $T - F$ operatörü bir Hilbert-Schmidt operatörüdür ve @prop:cst-hs-compact, $\lVert T - F \rVert_{\mathrm{HS}}^2 = \sum_j s_j(T - F)^2 \ge \sum_{n > N} s_n(T)^2$ verir.
4. $\sum_{j \le N} a_j(x) b_j(y)$ çekirdeği, rankı en çok $N$ olan $f \mapsto \sum_j \langle \overline{b_j}, f \rangle a_j$ operatörüne aittir. @thm:cst-hilbert-schmidt-kernel ve 3. madde gereğince $k$'ye $L^2$ içindeki uzaklığı en az $(\sum_{n > N} s_n^2)^{1/2}$'dir. $T_k$ için @eq:cst-schmidt serisinin ilk $N$ teriminin çekirdeği $\sum_{n \le N} s_n \tilde e_n(x) \overline{e_n(y)}$'dir ve geri kalanın Hilbert-Schmidt normu $(\sum_{n > N} s_n^2)^{1/2}$'dir. Demek ki bu terimler sınıra ulaşır.
:::

::: solution exr:cst-mercer-positive
$\varphi_{\varepsilon, i}$'ler gerçektir ve $\langle f, T_k f \rangle \ge 0$ şunu verir:
$$ \sum_{i, j} \overline{c_i} c_j \int \!\! \int \varphi_{\varepsilon, i}(x) \, k(x, y) \, \varphi_{\varepsilon, j}(y) \, dy \, dx \ge 0 . $$
$\varphi_{\varepsilon, i} \ge 0$ ve integrali $1$ olduğundan, çift katlı integral ile $k(x_i, x_j)$ arasındaki fark, en çok, $|k(x, y) - k(x_i, x_j)|$'nin $|x - x_i| \le \varepsilon$ ve $|y - x_j| \le \varepsilon$ için en büyük değeridir. $k$ düzgün sürekli olduğundan bu, $\varepsilon \to 0$ iken $0$'a yakınsar. Limitte $\sum_{i, j} \overline{c_i} k(x_i, x_j) c_j \ge 0$ olur. Yinelenen noktalar, katsayıları toplanarak birleştirilebilir, dolayısıyla koşul bütün noktalar için geçerlidir.
:::

::: solution exr:cst-compute
1. @alg:cst-kernel algoritmasının programı şu değerleri verir. $n = 1000$ için değerler 3. maddenin, $n = 10$ ve $100$ için programla uyuşan kapalı biçiminden gelir.

| $n$ | $\nu_1$ | $\nu_2$ | $\nu_3$ | toplam |
|---|---|---|---|---|
| 10 | 0.10215865 | 0.02618034 | 0.01212960 | 0.165 |
| 100 | 0.10132952 | 0.02533863 | 0.01126625 | 0.16665 |
| 1000 | 0.10132127 | 0.02533038 | 0.01125799 | 0.1666665 |
| kesin | 0.10132118 | 0.02533030 | 0.01125791 | 0.1666667 |

Hatalar pozitiftir ve $j = 1$ için hatanın $n^2$ katı $0.08375$, $0.08334$ ve $0.08333$'tür. Demek ki hata $1/(12 n^2)$'ye yakındır.

2. Bütün özdeğerlerin toplamı matrisin izidir: $\frac1n \sum_{i=1}^{n-1} x_i (1 - x_i) = \frac16 - \frac{1}{6 n^2}$. Bu, $-\frac{1}{6 n^2}$ hatasıyla, $\int_0^1 x (1 - x) \, dx$ için yamuk kuralıdır.
3. Uç düğümlerde çekirdek $0$'dır. İç düğümler için $a_{ij} = \frac1n k(x_i, x_j) = \frac{1}{n^3} \min(i, j) (n - \max(i, j))$'dir. Köşegeninde $2$ ve onun yanında $-1$ olan, $n - 1$ boyutlu $D$ ikinci fark matrisinin tersi $\min(i, j)(n - \max(i, j))/n$'dir. Demek ki $a = (n^2 D)^{-1}$'dir. $D$'nin özdeğerleri $4 \sin^2(j \pi/(2 n))$'dir, dolayısıyla şu geçerlidir:
$$ \nu_j = \frac{1}{4 n^2 \sin^2(j \pi / (2 n))} = \frac{1}{j^2 \pi^2} + \frac{1}{12 n^2} + O\Big( \frac{j^2}{n^4} \Big) . $$
Bu, 1. maddeyi açıklar: küçük indisli her özdeğer yaklaşık $1/(12 n^2)$ kadar fazla büyüktür. $D$'nin en büyük özdeğerleri $4$'e yakındır, dolayısıyla büyük indisli $\nu_j$'ler $1/(4 n^2)$'ye yakındır, yani $1/(j^2 \pi^2)$'nin çok altındadır. Bunlar toplamın $\frac16$'dan küçük çıkmasına yol açar.
:::

::: solution exr:cst-lean
Mathlib ile kontrol edilmiş bir çözüm şudur:

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric) :
    (⨆ μ, Module.End.eigenspace (T : Module.End ℂ E) μ).topologicalClosure = ⊤ :=
  Submodule.topologicalClosure_eq_top_iff.mpr
    (ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot hT hs)

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric)
    (h : ∀ μ, Module.End.HasEigenvalue (T : Module.End ℂ E) μ → μ = 0) : T = 0 :=
  (ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero hT hs).mp h
```

Birinci ifade @thm:cst-spectral teoreminin 3. maddesidir: $\ker T$, $0$'ın özuzayıdır, dolayısıyla $H$, bütün özuzayların toplamının kapanışıdır. İkincisi, Adım 3'ün sürecin hemen durduğu durumudur: $\mu_1 = 0$ ise $\lVert T \rVert = |\mu_1| = 0$ olur.
:::
