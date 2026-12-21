---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/07-boundary-value/exercises.md
source_hash: "7a0ace08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bvp-simple {level=1}
1. $y'' = 1$ denklemini $[0, 1]$ aralığında $y(0) = y(1) = 0$ ile çözün ve cevabı @ex:bvp-green-tent ile karşılaştırarak kontrol edin.
2. $y'' = 1$ denklemini $[0, 1]$ aralığında $y(0) = 0$ ve $y'(1) = 0$ ile çözün.
3. $y'' = 1$ denkleminin $y'(0) = y'(1) = 0$ ile çözümü olmadığını gösterin ve bunu @thm:bvp-alternative ile açıklayın.
:::

::: exercise exr:bvp-which {level=1}
Her problem için çözümün olmadığına, tek bir çözüm olduğuna ya da sonsuz sayıda çözüm olduğuna karar verin ve çözümleri bulun.

1. $[0, \pi]$ aralığında $y'' + y = 0$, $y(0) = 0$ ve $y'(\pi) = 1$.
2. $[0, \pi]$ aralığında $y'' + y = 0$, $y'(0) = 0$ ve $y'(\pi) = 1$.
3. $[0, \frac{\pi}{2}]$ aralığında $y'' + y = 0$, $y(0) = 1$ ve $y(\frac{\pi}{2}) = 0$.
4. $[0, \pi]$ aralığında $y'' + 4y = 0$, $y(0) = y(\pi) = 0$.
:::

::: exercise exr:bvp-neumann {level=1}
$[0, \pi]$ aralığında $y'(0) = y'(\pi) = 0$ ile $-y'' = \lambda y$ problemini ele alın.

1. $\lambda = -\mu^2 < 0$ için çözümleri $\cosh$ ve $\sinh$ ile yazın ve koşulları yalnızca $y = 0$ çözümünün sağladığını doğrudan gösterin.
2. Özdeğerleri ve özfonksiyonları bulun ve @prop:bvp-dirichlet-eigen ile karşılaştırın.
:::

::: exercise exr:bvp-cable {level=1}
1. $y = \frac1k \cosh\big( k (t - t_0) \big) + c$ fonksiyonunun, her $t_0$ ve $c$ için asılı kablonun $y'' = k \sqrt{1 + y'^2}$ denklemini çözdüğünü gösterin.
2. $k = 1$ için $(-1, 2)$ ve $(1, 2)$ noktalarından geçen zincir eğrisini ve onun en alçak noktasını bulun.
3. Direkler şimdi farklı yüksekliklerde olsun: $k = 1$ için $y(-1) = 0$ ve $y(1) = 1$. $t_0$ ve $c$ için iki denklemi yazın ve onları sayısal olarak çözün.
:::

::: exercise exr:bvp-green-mixed {level=2}
$[0, 1]$ aralığında $y(0) = 0$ ve $y'(1) = 0$ ile $-y'' = g$ problemini ele alın.

1. Homojen problemin yalnızca $0$ çözümüne sahip olduğunu gösterin.
2. @thm:bvp-green teoremindeki gibi $u$ ve $v$ fonksiyonlarını bulun ve bu koşullarla $-y''$ için Green fonksiyonunun $G(t, s) = \min(t, s)$ olduğunu gösterin.
3. Bunu kullanarak $g = 1$ için problemi çözün ve cevabı @exr:bvp-simple ile karşılaştırarak kontrol edin.
:::

::: exercise exr:bvp-green-helmholtz {level=2}
$[0, 1]$ aralığında $y(0) = y(1) = 0$ ile $-y'' + y = g$ problemini ele alın.

1. Green fonksiyonunun şu olduğunu gösterin:
$$ G(t, s) = \frac{\sinh\big( \min(t, s) \big) \, \sinh\big( 1 - \max(t, s) \big)}{\sinh 1} . $$
2. @prop:bvp-green-sign önermesinin öngördüğü gibi $G \ge 0$ olduğunu ve $G$'nin simetrik olduğunu kontrol edin.
3. $g = 1$ için problemi çözün ve çözümün $1 - \frac{\cosh(t - \frac12)}{\cosh \frac12}$ olduğunu gösterin.
:::

::: exercise exr:bvp-shooting-linear {level=2}
$[0, 1]$ aralığında $y(0) = 0$ ve $y(1) = 2$ ile $y'' = -y + t$ problemini ele alın.

1. $y(t; m)$ fonksiyonunu kapalı biçimde ve @eq:bvp-miss formülündeki $F(m)$ fonksiyonunu bulun.
2. Çözümün eğiminin $m = 1 + \frac{1}{\sin 1} = 2.18840$ olduğunu gösterin.
3. $m_0 = 0$ ve $m_1 = 1$ ile bir kiriş adımı atın ve @prop:bvp-shooting ile bunun neden kesin eğimi verdiğini açıklayın.
:::

::: exercise exr:bvp-tridiagonal-small {level=2}
$[0, 1]$ aralığında $y(0) = y(1) = 0$ ile $-y'' = t$ problemini ve $h = \frac14$ olan ızgarayı ele alın.

1. @eq:bvp-scheme sistemindeki üç denklemi yazın ve onları @alg:bvp-tridiagonal algoritmasıyla elle çözün. $m_1$, $m_2$, $m_3$ pivotlarını verin.
2. Kesin çözümü bulun ve hesaplanan değerlerin ızgara noktalarında kesin olduğunu gösterin. Bunu @thm:bvp-finite-difference teoreminin ispatıyla açıklayın.
:::

::: exercise exr:bvp-solvability {level=2}
$[0, \pi]$ aralığında $y(0) = y(\pi) = 0$ ile $y'' + y = g$ problemini ele alın.

1. $g = \sin 2t$ için @prop:bvp-solvability koşulunu kontrol edin ve çözümlerin $-\frac13 \sin 2t + c \sin t$ olduğunu gösterin.
2. $g = \sin t$ için çözümün olmadığını gösterin.
3. $g = t - \frac{\pi}{2}$ için çözüm olup olmadığına karar verin ve varsa bir tane bulun.
:::

::: exercise exr:bvp-compute {level=2 compute=true}
1. @alg:bvp-shooting algoritmasını kendi Runge-Kutta çözücünüzle programlayın ya da Go paketi `bvp`'yi kullanın. $y'' = \frac32 y^2$, $y(0) = 4$, $y(1) = 1$ için $m$ değerini $-50$'den $0$'a $1$ adımlarla değiştirerek $F(m)$ değerini hesaplayın, işaret değişimlerini bulun ve her iki eğimi $8$ basamağa kadar bulun. Birincisini $4/(1 + t)^2$ kesin çözümüyle karşılaştırın.
2. $[0, 1]$ aralığında $y(0) = y(1) = 0$ ile $-y'' + y = 1$ problemini @alg:bvp-tridiagonal algoritmasıyla $n = 10, 20, 40, 80$ için çözün. @exr:bvp-green-helmholtz alıştırmasındaki kesin çözümle karşılaştırın ve $n$ iki katına çıktığında hatanın yaklaşık $4$ kat azaldığını ve @thm:bvp-finite-difference teoremindeki sınırın altında kaldığını kontrol edin.
3. Aynı problemi atış yöntemiyle çözün ve iki yöntemi $t = \frac12$ noktasında karşılaştırın.
:::

::: exercise exr:bvp-lean {level=2 lean=true}
$t = \frac12$ noktasında, @eq:bvp-green-tent formülündeki $G_0(\frac12, s)$ çadırı, $s \le \frac12$ için $\frac{s}{2}$, $s \ge \frac12$ için $\frac{1 - s}{2}$ değerini alır ve uç değerleri sıfır olan $-y'' = 1$ çözümü için $y(\frac12) = \frac18$ olur. Lean'de şunu ispatlayın:
$$ \int_0^{1/2} \frac{s}{2} \, ds + \int_{1/2}^1 \frac{1 - s}{2} \, ds = \frac18 , $$
Burada integraller `intervalIntegral` olarak yazılsın.
:::

::: lean exr:bvp-lean
:::

::: exercise exr:bvp-periodic {level=3}
$[0, 2\pi]$ aralığında $y(0) = y(2\pi)$, $y'(0) = y'(2\pi)$ periyodik koşullarıyla $y'' + y = g$ problemini ele alın.

1. Homojen problemin çözüm uzayının boyutunun $2$ olduğunu gösterin.
2. Problemin çözümünün olması için gerek ve yeter koşulun $\int_0^{2\pi} g(t) \cos t \, dt = 0$ ve $\int_0^{2\pi} g(t) \sin t \, dt = 0$ olduğunu gösterin. $y_p(0) = y_p'(0) = 0$ olan $y_p(t) = \int_0^t \sin(t - s) g(s) \, ds$ çözümünü kullanın.
3. $g = \cos 2t$ için bütün çözümleri bulun.
:::

::: exercise exr:bvp-maximum-q {level=3}
1. $y = \sin t$ fonksiyonunun $[0, \pi]$ aralığında $q = 1$ ile $y'' + q y \ge 0$ eşitsizliğini sağladığını ve bir iç noktada maksimumu olduğunu gösterin. Böylece @thm:bvp-maximum teoremi $q > 0$ için genişletilemez.
2. $\omega = \frac32$ olsun. $y = \frac{1}{\omega^2} \Big( \frac{\cos\big( \omega (t - \frac{\pi}{2}) \big)}{\cos \frac{\omega \pi}{2}} - 1 \Big)$ fonksiyonunun $[0, \pi]$ aralığında $y(0) = y(\pi) = 0$ ile $-y'' - \omega^2 y = 1$ denklemini çözdüğünü ve $y(\frac{\pi}{2}) < 0$ olduğunu gösterin.
3. @prop:bvp-green-sign ispatının hangi adımı $q = -\omega^2$ için bozulur?
:::

::: exercise exr:bvp-monotone {level=3}
$f$, $[a, b] \times \mathbb{R}$ üzerinde sürekli olsun ve her $t$ için $y$'ye göre azalmayan olsun.

1. $y'' = f(t, y)$, $y(a) = \alpha$, $y(b) = \beta$ probleminin her $[a, b]$ aralığında en çok bir çözümü olduğunu ispatlayın.
2. Bunu $y'' = y^3$ ve $y'' = 2 \arctan y$ denklemlerine uygulayın.
3. @fig:bvp-opening içindeki resimde görülen $y'' = \frac32 y^2$ denkleminin aynı uç değerlerle iki çözümü vardır. Madde 1'deki akıl yürütmenin onlar için nerede bozulduğunu gösterin.
:::

::: exercise exr:bvp-green-trace {level=3}
$G_0$, @eq:bvp-green-tent formülündeki çekirdek olsun.

1. $\int_0^1 G_0(t, t) \, dt$ integralini hesaplayın.
2. @eq:bvp-green-eigen kullanarak $s \mapsto G_0(t, s)$ fonksiyonunun sinüs katsayılarının $\frac{2 \sin n\pi t}{n^2 \pi^2}$ olduğunu gösterin.
3. Bölüm 8'de ispatlandığı gibi, $G_0(t, s) = \sum_{n \ge 1} \frac{2 \sin (n\pi t) \sin (n\pi s)}{n^2 \pi^2}$ eşitliğinin kare üzerinde düzgün yakınsamayla geçerli olduğunu kabul edin. $s = t$ koyun, integralini alın ve $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$ sonucuna varın.
:::

::: exercise exr:bvp-fourier-tent {level=3}
1. @ex:bvp-sine-series örneğindeki $b_n$ katsayılarını iki kez kısmi integrasyonla hesaplayın.
2. Bölüm 8'de ispatlandığı gibi, $t(1 - t)$ fonksiyonunun sinüs serisinin $t(1 - t)$'ye yakınsadığını kabul edin. $t = \frac12$ koyun ve şunu gösterin:
$$ 1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \cdots = \frac{\pi^3}{32} . $$
3. Bu serinin ilk $10$ teriminin toplamını hesaplayın ve $\frac{\pi^3}{32}$ ile karşılaştırın.
:::

::: exercise exr:bvp-green-paper {level=4 source=green1828}
Green'in 1828 tarihli denemesi [@green1828], kapalı bir yüzeyin içindeki $V$ potansiyeli için, $V$'nin yüzeydeki $\bar V$ değerleri verildiğinde, problemi çözer. Madde 5'te yüzeyde sıfır olan ve içerideki bir $p$ noktasının yakınında $1/r$ gibi davranan bir $U$ fonksiyonu tanıtır; burada $r$, $p$'ye olan uzaklıktır. $p$ noktasındaki $V$ değerini, $\bar V$'nin $U$'nun yüzey üzerindeki normal türeviyle çarpımının integrali olarak elde eder.

1. Madde 5'i okuyun ve $U$'nun, toprağa bağlı bir iletken ve $p$ noktasındaki bir birim yük cinsinden ne olduğunu açıklayın.
2. Bir boyutta, $[0, 1]$ aralığında $y(0) = \alpha$, $y(1) = \beta$ ile $-y'' = g$ olsun. $[0, s]$ ve $[s, 1]$ aralıklarında $z = G_0(\cdot, s)$ ile @eq:bvp-lagrange Lagrange özdeşliğinin integralini uygulayın ve şunu gösterin:
$$ y(s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha \, \partial_t G_0(0, s) - \beta \, \partial_t G_0(1, s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha (1 - s) + \beta s . $$
3. Bu formülün parçalarını Green'in formülünün parçalarıyla eşleştirin: hangi nesne $U$'nun rolünü, hangisi onun yüzeydeki normal türevinin rolünü oynar?
:::

::: exercise exr:bvp-bratu-paper {level=4 source=bratu1914}
Bratu, @eq:bvp-bratu problemini [@bratu1914] çalışmasının 27 ile 31 arasındaki kısımlarında, Picard'ın bir yöntemini izleyerek ele alır.

1. $\theta = \sqrt{2\lambda} \cosh \frac{\theta}{4}$ olduğunda @eq:bvp-bratu-solution çözümünün $u(0) = u(1) = 0$ ile $u'' + \lambda e^u = 0$ denklemini çözdüğünü gösterin.
2. İkinci denklemdeki doğrunun ve eğrinin, $x = \frac{\theta}{4}$ ile $x \tanh x = 1$ olduğunda birbirine değdiğini gösterin. Bu denklemi sayısal olarak çözün ve $\lambda_c = 3.5138$ olduğunu gösterin.
3. Bratu, uzunluğu $b$ olan bir aralıkta $\lambda$ değeri $(1.8745 \ldots)^2 / b^2$ değerinin altındaysa iki çözüm olduğunu, bu değerde bir, üstünde hiç çözüm olmadığını söyler. $b = 1$ için Madde 2 ile karşılaştırın ve $1/b^2$ çarpanını $t = b \tau$ değişken değiştirmesiyle açıklayın.
4. $\lambda = 1$ için problemi sonlu farklar ve Newton yöntemiyle, $y = 0$ ve $y = 4 \sin \pi t$ başlangıçlarından çözün ve $u(\frac12)$ değerini @sec:bvp-nonlinear kısmındaki tabloyla karşılaştırın.
:::
