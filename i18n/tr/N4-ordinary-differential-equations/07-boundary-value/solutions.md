---
title: Çözümler
source: content/N4-ordinary-differential-equations/07-boundary-value/solutions.md
source_hash: "cb3b744f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bvp-problems
1. $y'' = 0$ denkleminin çözümleri $y = c_1 t + c_2$ biçimindedir. $y(0) = 1$ koşulu $c_2 = 1$ verir ve $y'(1) = c_1 = 2$ olur. Böylece $y = 2t + 1$.
2. $y(0) = 0$ koşulu $y = c \sin 2t$ biçimini bırakır. $\sin 2b \ne 0$ olduğunda, yani $b$, $\frac{\pi}{2}$'nin katı olmadığında, $y(b) = c \sin 2b = 1$ denkleminin tek bir $c$ çözümü vardır. Bu katlar için çözüm yoktur.
3. Bu koşullar ayrık değildir, çünkü her biri iki uç noktayı birlikte içerir: $B_1 y = y(0) - y(1)$ ve $B_2 y = y'(0) + y'(1)$.
:::

::: answer chk:bvp-alternative
1. Homojen problemin çözümleri $\sin \omega\pi = 0$ olmak üzere $c \sin \omega t$ biçimindedir. Bu yüzden ikinci durum ancak ve ancak $\omega$ pozitif bir tam sayıysa geçerlidir.
2. $z = \sin t$ için @prop:bvp-solvability gereğince, çözüm ancak $\int_0^\pi t \sin t \, dt = 0$ ise vardır. Bu integral $\big[ -t \cos t + \sin t \big]_0^\pi = \pi$ olduğundan çözüm yoktur.
3. $y'' = 0$ denkleminin çözümleri $c_1 t + c_2$ biçimindedir ve iki uçta da $y' = c_1 = 0$ olur, yani çözümler sabitlerdir. $y$, bu koşullarla $y'' = g$ denklemini sağlıyorsa $\int_0^1 g \, dt = y'(1) - y'(0) = 0$ olur.
:::

::: answer chk:bvp-green
1. $g(s) = s$ için şu bulunur:
$$ y(t) = (1 - t) \int_0^t s^2 \, ds + t \int_t^1 (1 - s) s \, ds = \frac{(1 - t) t^3}{3} + t \Big( \frac16 - \frac{t^2}{2} + \frac{t^3}{3} \Big) = \frac{t - t^3}{6} , $$
Ayrıca $y(\frac12) = \frac{1}{16}$ olur.
2. @ex:bvp-green-tent örneğindeki formülü $a = 0$, $b = 2$ ile uygulayın: $t \le s$ için $G_0(t, s) = \frac12 t (2 - s)$, $s \le t$ için $\frac12 s (2 - t)$. $t$ yönündeki eğim, $s$'nin solunda $\frac12 (2 - s)$, sağında $-\frac{s}{2}$'dir ve fark $-1$'dir.
3. Genel olarak hayır. Abel formülüne göre $y'' + t y' = 0$ denkleminin Wronskiyeni $W(s) = W(0) e^{-s^2/2}$'dir ve $G(t, s) = u(\min) v(\max) / W(s)$, $t$ ile $s$ yer değiştirince değişir, çünkü $[0, 1]$ içinde $s \ne t$ için $W(s) \ne W(t)$'dir. $P = e^{t^2/2}$ ile çarpmak $(e^{t^2/2} y')' = e^{t^2/2} g$ öz-eşlenik biçimini verir ve bunun için @prop:bvp-green-symmetric önermesindeki çekirdek simetriktir.
:::

::: answer chk:bvp-maximum
1. $y = t^2$ için $y'' = 2 \ge 0$ olur ve minimumu $0$'dadır. Teorem maksimumlar hakkındadır. $-y$'ye uygulansaydı $y'' \le 0$ gerekirdi.
2. Burada $q = e^t \ge 0$ ve $g = 1 \ge 0$ olduğundan @prop:bvp-green-sign gereğince $y \ge 0$ olur. @eq:bvp-max-bound sınırı $K = 1$ ve $b - a = 1$ ile $y \le \frac18$ verir.
3. $\gamma + p > 0$ verir, dolayısıyla $z'' + p z' = \gamma (\gamma + p) e^{\gamma(t - c)} > 0$ olur. $t_1$ noktasındaki çelişkinin ihtiyaç duyduğu kesin eşitsizlik budur.
:::

::: answer chk:bvp-eigen
1. @prop:bvp-dirichlet-eigen ile $L = 2$ için: $n \ge 1$ olmak üzere $\lambda_n = \frac{n^2 \pi^2}{4}$ ve özfonksiyonlar $\sin \frac{n\pi t}{2}$'dir.
2. İspattaki kısmi integrasyon çalışır, çünkü $y y'$ iki uçta da sıfırdır, dolayısıyla $\lambda > 0$'dır. Sonra $\lambda = \mu^2$ olmak üzere $y = \sin \mu t$ ve $y'(1) = \mu \cos \mu = 0$ koşulu $\mu = (n - \frac12)\pi$ verir. Böylece $n \ge 1$ için $\lambda_n = (n - \frac12)^2 \pi^2$ ve özfonksiyonlar $\sin (n - \frac12)\pi t$'dir.
3. $b_1 = 2 \int_0^1 \sin \pi t \, dt = \frac{4}{\pi}$.
:::

::: answer chk:bvp-nonlinear
1. $f(t, y) = \frac12 \sin y + t$ için $|f_y| \le \frac12$ olduğundan $L = \frac12$ ve $\kappa = \frac{1}{2 \cdot 8} = \frac{1}{16} < 1$ olur. @thm:bvp-nonlinear, bütün uç değerleri için tek bir çözüm verir.
2. $2 \arctan y$'nin türevi $\frac{2}{1 + y^2} \le 2$ olduğundan $L = 2$ ve koşul $\frac{2 b^2}{8} < 1$, yani $b < 2$'dir. $2 \arctan y$ artan olduğundan monotonluk akıl yürütmesi her aralıkta teklik verir ama varlık vermez.
3. $\ell = 0$ ve $f(s, 1) = 1$ ile $T y_0(t) = -\int_0^1 G_0(t, s) \, ds = -\frac12 t (1 - t)$.
:::

::: answer chk:bvp-numerics
1. $y(t; m) = m \sinh t$ olduğundan $F(m) = m \sinh 1 - 1$. $F(0) = -1$ ve $F(1) = \sinh 1 - 1$ ile kiriş adımı $m_2 = 1 - \frac{\sinh 1 - 1}{\sinh 1} = \frac{1}{\sinh 1} = 0.85092$ verir; bu, kesin eğimdir.
2. Denklemler $2 y_1 - y_2 = \frac{1}{16}$, $-y_1 + 2 y_2 - y_3 = \frac{1}{16}$ ve $-y_2 + 2 y_3 = \frac{1}{16}$'dır; çözüm $y_1 = y_3 = \frac{3}{32}$, $y_2 = \frac18$'dir. $y'''' = 0$ olduğundan bunlar $\frac12 t(1 - t)$'nin kesin değerleridir.
3. $100$'e bölünür.
:::

## Alıştırmalar

::: solution exr:bvp-simple
1. $y = \frac12 t^2 + c_1 t + c_2$ ve $c_2 = 0$, $\frac12 + c_1 = 0$ olduğundan $y = \frac12 t (t - 1)$. Bu, $\int_0^1 G_0(t, s) \, ds = \frac12 t(1 - t)$'nin $-1$ katıdır ve böyle olması gerekir, çünkü $-y = \frac12 t(1-t)$, $-y'' = 1$ denklemini sağlar.
2. $y(0) = 0$ koşulu $c_2 = 0$ verir ve $y'(1) = 1 + c_1 = 0$ koşulu $y = \frac12 t^2 - t$ verir.
3. $y'(0) = c_1 = 0$ ve sonra $y'(1) = 1 \ne 0$ olur. Homojen problemin sabit çözümleri vardır, dolayısıyla problem @thm:bvp-alternative teoreminin ikinci durumundadır ve @chk:bvp-alternative sorusundaki $\int_0^1 1 \, dt = 0$ koşulu sağlanmaz.
:::

::: solution exr:bvp-which
1. $y(0) = 0$ koşulu $y = c \sin t$ bırakır ve $y'(\pi) = -c = 1$ olur. Tek bir çözüm vardır: $y = -\sin t$.
2. $y'(0) = 0$ koşulu $y = c \cos t$ bırakır ve $y'(\pi) = -c \sin \pi = 0 \ne 1$ olur. Çözüm yoktur.
3. $y(0) = 1$ koşulu $y = \cos t + c \sin t$ verir ve $y(\frac{\pi}{2}) = c = 0$ olur. Tek bir çözüm vardır: $y = \cos t$.
4. $y(0) = 0$ koşulu $y = c \sin 2t$ bırakır ve bu her $c$ için $\pi$'de sıfırlanır. Sonsuz sayıda çözüm vardır.
:::

::: solution exr:bvp-neumann
1. Çözümler $y = c_1 \cosh \mu t + c_2 \sinh \mu t$ biçimindedir. $y'(0) = c_2 \mu = 0$ koşulu $c_2 = 0$ verir ve $y'(\pi) = c_1 \mu \sinh \mu\pi = 0$ koşulu, $\sinh \mu \pi > 0$ olduğundan $c_1 = 0$ verir.
2. $\lambda = 0$ için, uçlarda $y' = 0$ olan $c_1 t + c_2$ çözümleri sabitlerdir. $\lambda = \mu^2 > 0$ için $y'(0) = 0$ koşulu $y = c \cos \mu t$ bırakır ve $y'(\pi) = -c \mu \sin \mu \pi = 0$ için $\mu = n$ gerekir. Böylece özdeğerler $n \ge 0$ için $n^2$'dir ve özfonksiyonlar $\cos nt$'dir; bu, @prop:bvp-dirichlet-eigen önermesinde $L = \pi$ alınarak bulunan sonuçtur.
:::

::: solution exr:bvp-cable
1. $y' = \sinh\big( k(t - t_0) \big)$ ve $y'' = k \cosh\big( k(t - t_0) \big)$. $1 + \sinh^2 = \cosh^2$ ve $\cosh > 0$ olduğundan $k \sqrt{1 + y'^2} = k \cosh\big( k(t - t_0) \big) = y''$.
2. Simetriden $t_0 = 0$ ve $\cosh 1 + c = 2$ koşulu $c = 2 - \cosh 1 = 0.45692$ verir. En alçak nokta $(0, 1 + c) = (0, 1.45692)$'dir.
3. Denklemler $\cosh(1 + t_0) + c = 0$ ve $\cosh(1 - t_0) + c = 1$'dir. Farkları $\cosh(1 - t_0) - \cosh(1 + t_0) = -2 \sinh 1 \sinh t_0 = 1$ olduğundan $\sinh t_0 = -\frac{1}{2 \sinh 1}$ ve $t_0 = -0.41357$. Sonra $c = -\cosh(1 + t_0) = -1.17694$. En alçak nokta, alçak direk tarafında $t_0$'dadır.
:::

::: solution exr:bvp-green-mixed
1. $y = c_1 t + c_2$ ve $y(0) = c_2 = 0$, $y'(1) = c_1 = 0$.
2. $L y = y''$ için kuruluş $u = -t$ ve $v = 1$ verir; $u = t$ alın. O zaman $W = u v' - u' v = -1$ ve @eq:bvp-green-formula, $t \le s$ için $-t$, $s \le t$ için $-s$ verir, yani $-\min(t, s)$. $-y''$ için Green fonksiyonu $\min(t, s)$'dir.
3. $y(t) = \int_0^t s \, ds + \int_t^1 t \, ds = \frac{t^2}{2} + t(1 - t) = t - \frac{t^2}{2}$. Bu, @exr:bvp-simple alıştırmasının 2. maddesindeki cevabın $-1$ katıdır, çünkü orada denklem $y'' = 1$ idi.
:::

::: solution exr:bvp-green-helmholtz
1. $L y = y'' - y$ için $u(0) = 0$ olan $u = \sinh t$ ve $v(1) = 0$ olan $v = \sinh(1 - t)$ alın. O zaman şu bulunur:
$$ W = u v' - u' v = -\sinh t \cosh(1 - t) - \cosh t \sinh(1 - t) = -\sinh 1 . $$
@eq:bvp-green-formula, $t \le s$ için $-\frac{\sinh t \sinh(1 - s)}{\sinh 1}$ verir ve $-y'' + y$ için Green fonksiyonu bunun $-1$ katıdır; bu da verilen formüldür.
2. $0 \le t, s \le 1$ için $\sinh \min(t, s)$ ve $\sinh(1 - \max(t, s))$ çarpanlarının ikisi de en az $0$'dır, dolayısıyla $G \ge 0$. Formül, $t$ ile $s$ yer değiştirince değişmez.
3. $1$ sabiti bir özel çözümdür ve çözüm $1 + c_1 \cosh(t - \frac12) + c_2 \sinh(t - \frac12)$ biçimindedir. $\frac12$ etrafındaki simetri $c_2 = 0$ verir ve $y(0) = 0$ koşulu $c_1 = -1/\cosh \frac12$ verir. Aynı fonksiyon $\int_0^1 G(t, s) \, ds$ ifadesinden de çıkar.
:::

::: solution exr:bvp-shooting-linear
1. $t$ fonksiyonu denklemi sağlar, dolayısıyla $y(t; m) = t + (m - 1) \sin t$ olur ve $y(0) = 0$, $y'(0) = m$'dir. Sonra $F(m) = 1 + (m - 1) \sin 1 - 2 = (m - 1) \sin 1 - 1$.
2. $F(m) = 0$ koşulu $m = 1 + \frac{1}{\sin 1} = 1 + 1.18840 = 2.18840$ verir.
3. $F(0) = -\sin 1 - 1$ ve $F(1) = -1$ olduğundan $m_2 = 1 - (-1) \frac{1 - 0}{-1 + \sin 1 + 1} = 1 + \frac{1}{\sin 1}$. Denklem doğrusaldır, dolayısıyla @prop:bvp-shooting gereğince $F$ afin bir fonksiyondur ve kiriş $F$'nin grafiğidir.
:::

::: solution exr:bvp-tridiagonal-small
1. $h^2 = \frac{1}{16}$ ve $g(t_i) = \frac{i}{4}$ ile denklemler şunlardır:
$$ 2 y_1 - y_2 = \tfrac{1}{64} , \qquad -y_1 + 2 y_2 - y_3 = \tfrac{2}{64} , \qquad -y_2 + 2 y_3 = \tfrac{3}{64} . $$
Yok etme $m_1 = 2$, $x_1 = \frac{1}{128}$; $c_1 = -\frac12$, $m_2 = \frac32$, $x_2 = \frac{5}{192}$; $c_2 = -\frac23$, $m_3 = \frac43$, $x_3 = \frac{7}{128}$ verir. Geriye doğru yerine koyma $y_3 = \frac{7}{128}$, $y_2 = \frac{5}{192} + \frac23 \cdot \frac{7}{128} = \frac{1}{16}$ ve $y_1 = \frac{1}{128} + \frac12 \cdot \frac{1}{16} = \frac{5}{128}$ verir.
2. @chk:bvp-green sorusundan, kesin çözüm $y = \frac16 (t - t^3)$'tür ve $y(\frac14) = \frac{5}{128}$, $y(\frac12) = \frac{8}{128}$, $y(\frac34) = \frac{7}{128}$'dir. @thm:bvp-finite-difference teoreminin ispatı hatayı $M_4 = \max |y''''|$ ile sınırlar ve burada $y'''' = 0$'dır. @eq:bvp-central-difference fark bölümü üçüncü dereceden polinomlar için kesindir, dolayısıyla kesin değerler sistemi sağlar.
:::

::: solution exr:bvp-solvability
1. $\int_0^\pi \sin 2t \sin t \, dt = \int_0^\pi 2 \sin^2 t \cos t \, dt = \big[ \frac23 \sin^3 t \big]_0^\pi = 0$. $-\frac13 \sin 2t$ fonksiyonu için $y'' + y = \frac43 \sin 2t - \frac13 \sin 2t = \sin 2t$ olur ve fonksiyon $0$ ile $\pi$'de sıfırlanır; çözümler bu fonksiyon artı $\sin t$'nin katlarıdır.
2. $\int_0^\pi \sin^2 t \, dt = \frac{\pi}{2} \ne 0$.
3. $\int_0^\pi (t - \frac{\pi}{2}) \sin t \, dt = \pi - \frac{\pi}{2} \cdot 2 = 0$, dolayısıyla çözüm vardır. $t - \frac{\pi}{2} + A \cos t$ fonksiyonu denklemi sağlar ve $y(0) = 0$ koşulu $A = \frac{\pi}{2}$ verir; sonra $y(\pi) = \frac{\pi}{2} - \frac{\pi}{2} = 0$. Çözümler $t - \frac{\pi}{2} + \frac{\pi}{2} \cos t + c \sin t$'dir.
:::

::: solution exr:bvp-compute
1. $4000$ Runge-Kutta adımıyla $F$, işaretini $-36$ ile $-35$ arasında ve $-9$ ile $-8$ arasında değiştirir ve kiriş yöntemi $-8.0000000$ ve $-35.858549$ eğimlerini verir. İlki, kesin çözümün $y'(0) = -8$ değeriyle uyuşur.
2. $M_4 = \max |y''''| = 1$ ile sınır $\frac{h^2}{96}$'dır. $n = 10, 20, 40, 80$ için en büyük hatalar $8.53 \cdot 10^{-5}$, $2.13 \cdot 10^{-5}$, $5.34 \cdot 10^{-6}$ ve $1.33 \cdot 10^{-6}$'dır; bunlar $1.04 \cdot 10^{-4}$, $2.60 \cdot 10^{-5}$, $6.51 \cdot 10^{-6}$ ve $1.63 \cdot 10^{-6}$ sınırlarının altındadır ve komşu değerler arasındaki oran $4.0$'dır.
3. $100$ Runge-Kutta adımıyla atış, $y(\frac12) = 0.1131811$ verir; bu, kesin değer olan $1 - 1/\cosh\frac12 = 0.11318112$'ye yakındır ve yöntemin dördüncü mertebesinden dolayı hata yaklaşık $2 \cdot 10^{-11}$'dir. $n = 80$ ile sonlu farkların orada hatası yaklaşık $10^{-6}$'dır. Bu problem için atış, aynı işle daha doğrudur; sonlu farklar ise @pit:bvp-shooting-unstable uyarısındaki gibi atışın kararsız olduğu problemlere genişler.
:::

::: solution exr:bvp-lean
İki integralin her biri $\frac{1}{16}$'dır. Birincisi için `intervalIntegral.integral_div` $\frac12$ çarpanını dışarı alır ve `integral_id` $\int_0^{1/2} s \, ds = \frac18$ verir. İkincisi için `intervalIntegral.integral_sub` $1 - s$'yi ayırır; bunun için iki fonksiyonun da integrallenebilir olması gerekir ve bu süreklilikten gelir; `intervalIntegral.integral_const` sabiti halleder. Sonra `norm_num` aritmetiği yapar. Dosya Mathlib ile kontrol edildi.

```lean
theorem bvp_tent :
    (∫ s in (0:ℝ)..(1/2), s / 2) + (∫ s in (1/2:ℝ)..1, (1 - s) / 2) = 1 / 8 := by
  have h1 : ∫ s in (0:ℝ)..(1/2), s / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, integral_id]
    norm_num
  have h2 : ∫ s in (1/2:ℝ)..1, (1 - s) / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, intervalIntegral.integral_sub, integral_id,
      intervalIntegral.integral_const]
    · norm_num
    · exact continuous_const.intervalIntegrable _ _
    · exact continuous_id.intervalIntegrable _ _
  rw [h1, h2]
  norm_num
```
:::

::: solution exr:bvp-periodic
1. $y'' + y = 0$ denkleminin bütün $c_1 \cos t + c_2 \sin t$ çözümleri $2\pi$ periyotludur, dolayısıyla iki koşulu da sağlar.
2. $y$ bir çözümse ve $z$, $\cos t$ ya da $\sin t$ ise $\int_0^{2\pi} g z \, dt = \big[ y' z - y z' \big]_0^{2\pi} = 0$ olur, çünkü $y$, $y'$, $z$ ve $z'$, $0$ ve $2\pi$'de aynı değerleri alır. Tersine, denklemin çözümleri $y_p + c_1 \cos t + c_2 \sin t$ biçimindedir. $c_1$ ve $c_2$ içeren terim koşulları sağlar, dolayısıyla çözüm ancak ve ancak $y_p(2\pi) = y_p(0) = 0$ ve $y_p'(2\pi) = y_p'(0) = 0$ ise vardır. Burada şu eşitlikler geçerlidir:
$$ y_p(2\pi) = \int_0^{2\pi} \sin(2\pi - s) g(s) \, ds = -\int_0^{2\pi} g \sin s \, ds , \qquad y_p'(2\pi) = \int_0^{2\pi} g \cos s \, ds , $$
Bu da koşulu verir.
3. $g = \cos 2t$ için iki integral de sıfırdır ve $-\frac13 \cos 2t$ periyodik bir çözümdür. Çözümler $-\frac13 \cos 2t + c_1 \cos t + c_2 \sin t$'dir.
:::

::: solution exr:bvp-maximum-q
1. $y'' + y = 0 \ge 0$ ve $\sin t$, sabit olmadan $(0, \pi)$ içindeki $\frac{\pi}{2}$ noktasında en büyük değeri olan $1$'i alır.
2. $C = \cos \frac{\omega\pi}{2} = \cos \frac{3\pi}{4} = -\frac{1}{\sqrt 2}$ olsun. O zaman $-y'' = \frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big)$ ve $-\omega^2 y = -\frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big) + 1$ olur; toplamları $1$'dir. $t = 0$ ve $t = \pi$'de kosinüs $\cos(\mp \frac{\omega\pi}{2}) = C$ olur, dolayısıyla $y = 0$. Ortada $y(\frac{\pi}{2}) = \frac49 (-\sqrt2 - 1) = -1.073 < 0$ olur, oysa $g = 1 \ge 0$'dır.
3. İspatın Madde 1'i ispatlayan adımında $(\alpha, \beta)$ üzerinde $e'' \ge q e$ vardır ve $q < 0$, $e > 0$ ile sağ taraf negatiftir. Dolayısıyla $e'' \ge 0$ sağlanmaz ve @thm:bvp-maximum uygulanamaz.
:::

::: solution exr:bvp-monotone
1. $y$ ve $z$ çözümler olsun ve $e = y - z$ alın; $e(a) = e(b) = 0$ ve $e'' = f(t, y) - f(t, z)$ olur. $e > 0$ olduğunda $y > z$ olur, dolayısıyla $e'' \ge 0$. $e$ pozitif bir değer alsaydı, bu noktanın çevresinde $e > 0$ olan en büyük $(\alpha, \beta)$ aralığında $e$ dışbükey olurdu ve $e(\alpha) = e(\beta) = 0$ olduğundan orada $e \le 0$ olurdu; bu bir çelişkidir. Aynı şekilde $e$ negatif değer almaz, dolayısıyla $y = z$.
2. $y^3$ ve $2 \arctan y$ artandır, dolayısıyla her problemin her aralıkta en fazla bir çözümü vardır.
3. Burada $f = \frac32 y^2$, $y < 0$ için azalandır. İki çözümün farkı olan $e$, $(0, 1)$ üzerinde pozitiftir, çünkü ikinci çözüm birincinin altındadır. İkinci çözümün negatif ve $|z| > |y|$ olduğu yerde $y^2 < z^2$ olur, dolayısıyla $e'' = \frac32 (y^2 - z^2) < 0$ ve dışbükeylik bozulur.
:::

::: solution exr:bvp-green-trace
1. $\int_0^1 t (1 - t) \, dt = \frac12 - \frac13 = \frac16$.
2. @eq:bvp-sine-coefficient formülü ve $G_0$'ın simetrisi ile katsayı, @eq:bvp-green-eigen gereğince $2 \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{2 \sin n\pi t}{n^2 \pi^2}$'dir.
3. $s = t$ ile düzgün yakınsama terim terim integrasyona izin verir ve $\int_0^1 2 \sin^2 n\pi t \, dt = 1$'dir. Böylece $\frac16 = \sum_{n \ge 1} \frac{1}{n^2 \pi^2}$ olur ve bu $\sum_n \frac{1}{n^2} = \frac{\pi^2}{6}$ verir.
:::

::: solution exr:bvp-fourier-tent
1. $c = n\pi$ ile bir kısmi integrasyon, sınır terimi sıfırlandığından $\int_0^1 t(1 - t) \sin ct \, dt = \frac1c \int_0^1 (1 - 2t) \cos ct \, dt$ verir. İkincisi $\frac{1}{c^2} \big[ (1 - 2t) \sin ct \big]_0^1 + \frac{2}{c^2} \int_0^1 \sin ct \, dt = \frac{2 (1 - \cos c)}{c^3}$ verir. $\cos n\pi = (-1)^n$ ile $b_n = \frac{4 (1 - (-1)^n)}{n^3 \pi^3}$.
2. $t = \frac12$'de $\sin \frac{n\pi}{2}$, $n = 1, 3, 5, \dots$ için $1, -1, 1, \dots$ olur, dolayısıyla $\frac14 = \frac{8}{\pi^3} \big( 1 - \frac{1}{3^3} + \frac{1}{5^3} - \cdots \big)$.
3. İlk $10$ terimin toplamı $0.968885$'tir ve $\frac{\pi^3}{32} = 0.968946$'dır. Hata, terimleri azalan her alterne seride olduğu gibi, atlanan ilk terim olan $\frac{1}{21^3} = 0.000108$'den küçüktür.
:::

::: solution exr:bvp-green-paper
1. Green, Madde 5'te iletken yüzeyi “yerle bağlantılı” kabul eder; böylece potansiyeli $0$ olur ve $p$ noktasında bir birim yük vardır. Yük, yüzeyde bir elektrik yoğunluğu uyarır. $U$, nokta yükün ve uyarılan yükün toplam potansiyelidir: $p$ yakınında $\frac1r$ gibi davranır ve yüzeyde sıfırlanır. İki fonksiyon hakkındaki teoreminden, $V$'nin $p$'deki değerini, yüzey üzerinde $\bar V$ ile uyarılan yoğunluğun çarpımının integrali olarak, (6) formülünün işaretiyle elde eder. Yoğunluk, $U$'nun normal türevinin bir katıdır.
2. $z = G_0(\cdot, s)$ olsun. $[0, s]$ ve $[s, 1]$ üzerinde $z'' = 0$ olduğundan, $y'' z - y z'' = (y' z - y z')'$ ifadesinin iki parça üzerindeki integrali şudur:
$$ -\int_0^1 g z \, dt = \big[ y' z - y z' \big]_0^{s^-} + \big[ y' z - y z' \big]_{s^+}^1 . $$
$z(0) = z(1) = 0$, $z$'nin $s$'de sürekli olması ve $z'(s^+) - z'(s^-) = -1$ sıçraması ile sağ taraf $-y(s) + \alpha z'(0) - \beta z'(1)$ olur. Böylece $y(s) = \int_0^1 G_0(t, s) g(t) \, dt + \alpha z'(0) - \beta z'(1)$ ve $z'(0) = 1 - s$, $z'(1) = -s$.
3. $G_0(\cdot, s)$, $U$'nun rolünü oynar: $\{0, 1\}$ sınırında sıfırlanır ve $s$'de tek boyutlu problemin tekilliğine sahiptir; bu, $\frac1r$ yerine $-1$ sıçramalı bir köşedir. $z'(0)$ ve $-z'(1)$ türevleri, iki sınır noktasında iç normal yönündeki türevlerdir. $\alpha$, $\beta$ sınır değerleri, $\bar V$'nin $U$'nun normal türeviyle ağırlıklandırılarak girmesi gibi, bunlarla ağırlıklandırılarak girer.
:::

::: solution exr:bvp-bratu-paper
1. $c = \cosh \frac{\theta}{4}$ ve $x = (t - \frac12) \frac{\theta}{2}$ olsun. O zaman $u = -2 \ln \cosh x + 2 \ln c$, $u' = -\theta \tanh x$ ve $u'' = -\frac{\theta^2}{2} \cosh^{-2} x$ olur. Ayrıca $e^u = c^2 \cosh^{-2} x$ olduğundan $u'' + \lambda e^u = \cosh^{-2} x \big( \lambda c^2 - \frac{\theta^2}{2} \big)$ olur ve bu, $\theta^2 = 2 \lambda c^2$ olduğunda $0$'dır. $t = 0$ ve $t = 1$'de $\cosh x = c$ olduğundan $u = 0$.
2. $0$'dan geçen $\frac{\theta}{\sqrt{2\lambda}}$ doğrusu, değerler ve eğimler uyuştuğunda dışbükey $\cosh \frac{\theta}{4}$ eğrisine değer: $\frac{\theta}{\sqrt{2\lambda}} = \cosh \frac{\theta}{4}$ ve $\frac{1}{\sqrt{2\lambda}} = \frac14 \sinh \frac{\theta}{4}$. Bölmek $\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$ verir. Newton yöntemi $x = 1.199679$ verir, dolayısıyla $\theta_c = 4.798715$ ve $\lambda_c = \frac{\theta_c^2}{2 \cosh^2 x} = 3.513831$.
3. $\sqrt{\lambda_c} = 1.874521$ olur ve bu Bratu'nun $1.8745$ değeridir. $u$, $[0, b]$ üzerinde $u'' + \lambda e^u = 0$ denklemini sağlıyorsa $w(\tau) = u(b\tau)$ için $w'' = b^2 u''$ olur, dolayısıyla $[0, 1]$ üzerinde $w'' + \lambda b^2 e^w = 0$. Çözümler $[0, b]$ üzerinde $\lambda b^2 \le \lambda_c$ için, yani $\lambda \le \frac{1.8745^2}{b^2}$ için vardır.
4. $400$ adımla Newton yöntemi, $y = 0$'dan $u(\frac12) = 0.14054$ olan alttaki çözüme, $4 \sin \pi t$'den $u(\frac12) = 4.091$ olan üstteki çözüme yakınsar; bu, ızgaranın doğruluğu ölçüsünde tabloyla uyuşur.
:::
