---
title: Çözümler
source: content/N1-calculus/17-differential-equations/solutions.md
source_hash: "8d0d7cce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ode-intro
1. $y' = 2x \cdot Ce^{x^2} = 2xy$. $y(0) = C = 3$ koşulu $y = 3e^{x^2}$ verir.
2. $(1, 2)$ noktasında eğim $1 + 4 = 5$'tir. $x^2 + y^2$ eğimi yalnızca orijinde 0'dır.
3. @ex:ode-antiderivative ile, $y = 2 + \int_0^x \cos t\,dt = 2 + \sin x$.
:::

::: answer chk:ode-exponential
1. $T_{1/2} = (\ln 2)/0.1 = 6.93$ gün.
2. @eq:ode-exp-solution ile, $y = 2e^{-3(x - 1)}$.
3. $k = (\ln 2)/20$ yıl başına ve $e^{kt} = 10$ eşitliği $t = 20 \ln 10 / \ln 2 = 66.4$ yıl verir.
:::

::: answer chk:ode-separable
1. $e^y y' = 1$, yani $e^y = x + C$ ve $y(0) = 0$ koşulu $C = 1$ verir. Böylece $y = \ln(1 + x)$, $(-1, \infty)$ aralığında.
2. $y y' = x$, yani $y^2 = x^2 + 1$. $y(0) = 1 > 0$ olduğu için $y = \sqrt{x^2 + 1}$, $\mathbb{R}$ üzerinde.
3. @eq:ode-logistic-solution ile, $9 e^{-0.5t} = 1$ olduğunda $y = 50$ olur, yani $t = 2 \ln 9 = 4.39$ yıl.
:::

::: answer chk:ode-linear
1. $(e^{2x} y)' = 4e^{2x}$, yani $e^{2x} y = 2e^{2x} - 2$ ve $y = 2 - 2e^{-2x}$.
2. $(y/x)' = (y' - y/x)/x = 1$, yani $y/x = x + C$ ve $y = x^2 + Cx$.
3. @ex:ode-forced ile, $y(x) - \tfrac12(\sin x - \cos x) = Ce^{-x}$ ve $C = y(0) + \tfrac12$.
:::

::: answer chk:ode-oscillator
1. @thm:sin-cos-ode ile, $y = 2 \cos x - \sin x$.
2. $R = \sqrt 2$ ve $\cos \varphi = \sin \varphi = 1/\sqrt 2$, yani $\varphi = \pi/4$ ve $\cos x + \sin x = \sqrt 2 \cos(x - \pi/4)$.
3. $(\sin 2x)'' = -4 \sin 2x$, yani $y'' + y = -3 \sin 2x$ ve bu 0 değildir. Fonksiyon $y'' + 4y = 0$ denklemini sağlar.
:::

::: answer chk:ode-picard
1. $\varphi_1 = 1 + x^2$, $\varphi_2 = 1 + \int_0^x 2t(1 + t^2)\,dt = 1 + x^2 + x^4/2$, $\varphi_3 = 1 + x^2 + x^4/2 + x^6/6$. Bunlar, çözüm olan $e^{x^2}$ fonksiyonunun serisinin kısmi toplamlarıdır.
2. Evet, $L = 1$ ile, çünkü $\big| |y| - |z| \big| \le |y - z|$. $\sqrt{|y|}$ için hayır: $z = 0$ ile $\sqrt{|y|}/|y| = 1/\sqrt{|y|}$ oranı $y \to 0$ iken sınırlı değildir.
3. $R$ üzerinde $|1 + y^2| \le 2 = M$ ve $|y^2 - z^2| \le 2|y - z|$, yani $L = 2$ ve $h = \min(1, \tfrac12) = \tfrac12$. $\tan x$ çözümü $(-\pi/2, \pi/2)$ üzerinde vardır ve bu daha uzundur.
:::

::: answer chk:ode-euler
1. $y_1 = 1 + 0.5 \cdot 1 = 1.5$ ve $y_2 = 1.5 + 0.5 \cdot (0.5 + 1.5) = 2.5$. Çözümde $y(1) = 2e - 2 = 3.4366$, yani hata $0.94$'tür.
2. $s_1 = 1$ ve $s_2 = 1 + h$, yani $y_1 = 1 + \tfrac12 h (2 + h) = 1 + h + h^2/2$. Bu, $e^h$ serisinin başlangıcıdır ve fark yaklaşık $h^3/6$'dır.
3. Euler yönteminin hatası yaklaşık $ch$'dir, bu yüzden $h$ 10'a bölünmelidir. Heun yönteminde hata yaklaşık $ch^2$'dir ve $h$, $\sqrt{10} = 3.16$'ya bölünmelidir.
:::

## Alıştırmalar

::: solution exr:ode-verify
1. $y' = e^x + x e^x = e^x + y$.
2. $y' = -2x/(1 + x^2)^2 = -2x y^2$.
3. $y' = 1/(2\sqrt x)$, yani $2xy' = \sqrt x = y$.
4. $y'' = -3 \cos x + \sin x = -y$, $y(0) = 3$ ve $y'(0) = -3 \sin 0 - \cos 0 = -1$.
:::

::: solution exr:ode-separable-practice
1. $y y' = x^2$ denklemi $y^2 = 1 + \tfrac23 x^3$ verir, yani $y = \sqrt{1 + 2x^3/3}$, $x > -(3/2)^{1/3} = -1.1447$ için.
2. $y'/(1 + y^2) = 1$ denklemi $\arctan y = x + \pi/4$ verir, yani $y = \tan(x + \pi/4)$, $(-3\pi/4, \pi/4)$ aralığında.
3. $y'/y = \cos x$ denklemi $\ln(y/2) = \sin x$ verir, yani $y = 2e^{\sin x}$, $\mathbb{R}$ üzerinde.
:::

::: solution exr:ode-linear-practice
1. $(e^{3x} y)' = 6e^{3x}$, yani $y = 2 - 2e^{-3x}$.
2. $P = -x^2$ ile: $(e^{-x^2} y)' = x e^{-x^2}$, yani $e^{-x^2} y = \tfrac12 - \tfrac12 e^{-x^2}$ ve $y = \tfrac12 (e^{x^2} - 1)$.
3. $(xy)' = xy' + y = x^2$, yani $xy = x^3/3 + C$ ve $y(1) = 1$ koşulu $C = \tfrac23$ verir. Böylece $y = x^2/3 + 2/(3x)$.
:::

::: solution exr:ode-euler-hand
Adımlar $y_1 = 1$, $y_2 = 0.875$, $y_3 = 0.65625$ ve $y_4 = 0.41015625$ verir. Çözümün $x = 1$ noktasındaki değeri $e^{-1} = 0.367879$'dur, yani hata $0.0423$'tür.
:::

::: solution exr:ode-cooling
1. $u = T - A$ fonksiyonu $u' = -ku$ denklemini sağlar, yani @thm:exp-ode-unique ile $T(t) = A + (T_0 - A) e^{-kt}$.
2. $20 + 70 e^{-5k} = 80$ eşitliği $k = \ln(7/6)/5 = 0.03083$ dakika başına verir.
3. $70 e^{-kt} = 30$ eşitliği $t = \ln(7/3)/k = 27.5$ dakika verir.
:::

::: solution exr:ode-logistic-solve
1. $c = K/y_0 - 1$ ve $D = 1 + ce^{-rt}$ olsun, yani $y = K/D$. O zaman $y' = Krce^{-rt}/D^2$ ve $ry(1 - y/K) = r(K/D)(D - 1)/D = Krce^{-rt}/D^2$. Ayrıca $y(0) = K/(1 + c) = y_0$. $y_0 > 0$ için $c > -1$, yani $t \ge 0$ iken $D > 0$.
2. Ancak ve ancak $ce^{-rt} = 1$ ise $y = K/2$ olur, yani $t = (\ln c)/r = t^*$ ve $y_0 < K/2$ için $c > 1$. $ce^{-rt^*} = 1$ olduğu için $y(t^* \pm s) = K/(1 + e^{\mp rs})$ elde ederiz ve $\dfrac{1}{1 + e^{-rs}} + \dfrac{1}{1 + e^{rs}} = 1$.
3. $y_0 < 0$ için $c < -1$ ve $D$, $t_1 = \ln(-c)/r > 0$ noktasında 0 olur. Çözüm azalır ve $t \to t_1$ iken $-\infty$'a ıraksar. Bir nüfus hiçbir zaman negatif olmaz, bu yüzden bu durumun model için anlamı yoktur.
:::

::: solution exr:ode-oscillator
1. Zincir kuralıyla $z'(x) = y'(x/\omega)/\omega$ ve $z''(x) = y''(x/\omega)/\omega^2 = -y(x/\omega) = -z(x)$. Böylece $z = a \cos + b \sin$ ve $y(x) = z(\omega x) = a \cos \omega x + b \sin \omega x$.
2. $\omega = \sqrt{50/0.5} = 10$ saniye başına, yani periyot $2\pi/10 = 0.628$ saniyedir.
:::

::: solution exr:ode-blow-up
1. $y'/y^3 = 1$ denklemi $\tfrac12(1 - y^{-2}) = x$ verir, yani $x < \tfrac12$ için $y = 1/\sqrt{1 - 2x}$. $x \to \tfrac12$ iken sonsuza ıraksar.
2. Aynı biçimde $y = c/\sqrt{1 - 2c^2 x}$, $x < 1/(2c^2)$ için.
3. @thm:linear-first-order ile çözüm bütün $\mathbb{R}$ üzerinde vardır. Orada süreklidir, bu yüzden @thm:extreme-value ile her kapalı aralıkta sınırlıdır ve sonlu bir noktada sonsuza ıraksayamaz.
:::

::: solution exr:ode-picard-practice
1. $\varphi_1 = \int_0^x t\,dt = x^2/2$, $\varphi_2 = \int_0^x (t + t^2/2)\,dt = x^2/2 + x^3/6$ ve $\varphi_3 = x^2/2 + x^3/6 + x^4/24$.
2. Tümevarımla $\varphi_n = \sum_{k=2}^{n+1} x^k/k!$. Limit $e^x - 1 - x$'tir.
3. $(e^{-x} y)' = x e^{-x}$ denklemi $e^{-x} y = 1 - (x + 1) e^{-x}$ verir, yani $y = e^x - x - 1$, aynı fonksiyon.
:::

::: solution exr:ode-bernoulli
1. $v' = (1 - m) y^{-m} y' = (1 - m) y^{-m} (q y^m - p y) = (1 - m)(q - p v)$.
2. Lojistik denklem $y' - ry = -(r/K) y^2$ biçimindedir ve $m = 2$, $p = -r$, $q = -r/K$. Böylece $v = 1/y$ fonksiyonu $v' + rv = r/K$ denklemini sağlar ve @thm:linear-first-order ile çözümü $v = 1/K + (1/y_0 - 1/K)e^{-rt}$'dir. O zaman $y = 1/v$, @eq:ode-logistic-solution formülündeki fonksiyondur.
:::

::: hint exr:ode-continuous-dependence
@thm:gronwall teoremini $u = |y - z|$ ve $C = |y_0 - z_0|$ ile uygulayın. $y' = y$ için fark tam olarak $(y_0 - z_0)e^{x - x_0}$'dır. Madde 3'te uzaklık $0.001\, e^{10} = 22.0$'dır.
:::

::: hint exr:ode-lipschitz
$\sin(xy)$ ve $xy^2$ için @prop:mvt-lipschitz önermesini, $y$'ye göre $x \cos(xy)$ ve $2xy$ türevleriyle kullanın. $x|y|$ için $\big| |y| - |z| \big| \le |y - z|$ eşitsizliğini kullanın. $\sqrt{|y|}$ için $z = 0$ ile karşılaştırın. Madde 2'de $x \ge 0$ için $y = x^2/4$ fonksiyonunu deneyin.
:::

::: hint exr:ode-euler-stability
Madde 1'de ancak ve ancak $0 < \lambda h < 2$ ise $|1 - \lambda h| < 1$ olur. Madde 2'de $s = \lambda h$ ile $1 - s + s^2/2$ sayısı en az $\tfrac12$'dir ve ancak ve ancak $0 < s < 2$ ise 1'den küçüktür. Madde 3'te $y_{k+1} = y_k - \lambda h y_{k+1}$ denklemini $y_{k+1}$ için çözün.
:::

::: hint exr:ode-heun-order
$x = 2$ noktasındaki çözüm $e^{-4}$'tür. Madde 2'de yerel hata $\sum_{k \ge 3} h^k/k!$'dir. Madde 3'te oran 16'ya yakınsar: yöntemin mertebesi 4'tür.
:::

::: hint exr:ode-peano
Adım 2'de her $\varepsilon > 0$ için $J$'nin, aralarındaki uzaklıklar $\varepsilon/(3M)$'den küçük olan sonlu sayıda rasyonel noktasını seçin. Adım 1'deki sınır, aralarındaki değerleri denetler. Adım 3'te $\psi_n'$, her adımın sol ucunda $f$'ye eşittir ve $f$'nin düzgün sürekliliği (@thm:heine-cantor, bir dikdörtgen için olan biçimiyle) $f(t, \psi_n(t))$ ile farkı küçük yapar.
:::
