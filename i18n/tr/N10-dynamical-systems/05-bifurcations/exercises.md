---
title: Alıştırmalar
source: content/N10-dynamical-systems/05-bifurcations/exercises.md
source_hash: "51f7f810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bif-fold-flow {level=1}
$x' = \mu - \cosh x$ olsun.

1. Her $\mu$ için denge noktalarını ve kararlılıklarını bulun.
2. @prop:foe-saddle-node koşullarını $(x, \mu) = (0, 1)$ noktasında kontrol edin.
3. $(\mu, x)$-düzleminde çatallanma diyagramını çizin.
:::

::: exercise exr:bif-transcritical-flow {level=1}
$x' = x(\mu - x)(1 + x)$ olsun.

1. Küçük $\mu$ için $0$ yakınındaki denge noktalarını ve özdeğerlerini bulun.
2. @eq:bif-transcritical-test koşullarını $(0, 0)$ noktasında kontrol edin ve $q(\mu)$ dalını ve eğimini @prop:bif-transcritical ile karşılaştırın.
3. $\mu < 0$ için hangi denge noktası çeker, $\mu > 0$ için hangisi çeker?
:::

::: exercise exr:bif-logistic-multiplier {level=1}
$\mu > 0$ olmak üzere $f_\mu(x) = \mu x(1 - x)$ lojistik dönüşümü için:

1. $0$ ve $p_\mu = 1 - 1/\mu$ sabit noktalarının çarpanlarını bulun.
2. Her sabit nokta hangi $\mu$ değerleri için çekendir?
3. $\mu$'nün hangi değerlerinde bir çarpan $1$ ya da $-1$ olur ve burada bu bölümdeki hangi çatallanma gerçekleşir?
:::

::: exercise exr:bif-brusselator {level=1}
@ex:bif-brusselator içindeki Brusselator için:

1. $(A, B/A)$ noktasının tek denge noktası olduğunu kontrol edin ve orada $J$'nin izini ve determinantını hesaplayın.
2. Özdeğerlerin $B = 1 + A^2$ değerinde sanal ekseni kestiğini, $\alpha'(B_c) = \frac12$ ve $\omega = A$ olduğunu gösterin.
3. $a = -(A^2 + 2)/(8A^2)$ değerini kullanarak $A = 1$ ve $B = 2.03$ için @thm:bif-hopf teoreminin $(X, Y)$ koordinatlarında öngördüğü yarıçapı bulun.
:::

::: exercise exr:bif-normal-form-cubic {level=2}
1. $f(x) = x + ax^2 + bx^3 + O(x^4)$ olsun. $x = y + cy^2$ değişiminin her $c$ için $g(y) = y + ay^2 + by^3 + O(y^4)$ verdiğini gösterin. Yani $2$. ve $3$. dereceden katsayılar bu yolla değiştirilemez.
2. $x \mapsto x + \mu + x^2 + x^3$ ailesi için $0$ yakınındaki sabit noktaların $\mu = -x^2(1 + x)$ denkleminin çözümleri olduğunu gösterin.
3. $x > -1$ için $y = x\sqrt{1 + x}$ alın. Sabit noktaların $\mu = -y^2$ olduğunu, yani $y \mapsto y + \mu + y^2$ normal biçiminin sabit noktaları olduğunu ve $0$ yakınında $y$'nin $x$'e göre artan olduğunu gösterin.
:::

::: exercise exr:bif-lyapunov-system {level=2}
Şu sistemlerin birinci Lyapunov katsayısını @eq:bif-lyapunov-coefficient ile hesaplayın:

1. $x' = -y + x^2$, $y' = x + x^2$;
2. $u' = y$, $y' = -u - u^2 + uy$; önce sistemi @eq:bif-hopf-coordinates biçimine getirin.

Birinci sistem için @alg:bif-lyapunov-coefficient, $a = -0.25$ verir. `Normal` fonksiyonunun koordinatlarında $(0.01, 0)$ noktasından bir tur sonraki yer değiştirme yaklaşık $-1.56 \cdot 10^{-6}$'dır. Bunu @eq:bif-hopf-displacement ile karşılaştırın.
:::

::: exercise exr:bif-flip-cubic {level=2}
$f(x, \mu) = -(1 + \mu)x + x^3$ olsun.

1. $\lambda(\mu)$ ve @eq:bif-flip-coefficient içindeki $c$ değerini hesaplayın. @thm:bif-flip, periyodu $2$ olan çevrimi $\mu = 0$'ın hangi tarafında öngörür ve bu çevrim çeker mi?
2. $f(x) = -x$ denklemini çözerek çevrimi kesin olarak bulun.
3. Çarpanının $(2\mu - 1)^2$ olduğunu gösterin ve @eq:bif-flip-multiplier ile karşılaştırın. Hangi $\mu > 0$ için çevrim çeker?
:::

::: exercise exr:bif-snic-integral {level=2}
Çember üzerinde $\theta' = \mu - \sin^3\theta$ olsun.

1. $|\mu| \le 1$ için denge noktaları olduğunu, $\mu > 1$ için hiç olmadığını ve $\mu = 1$ iken iki denge noktasının $\theta = \pi/2$ noktasında birleştiğini gösterin.
2. $\sin^3\theta$ ifadesini $\theta = \pi/2$ yakınında ikinci mertebeye kadar açın.
3. @prop:bif-snic-period sonrasındaki akıl yürütmeyi kullanarak $\mu \to 1^+$ iken $T(\mu)\sqrt{\mu - 1} \to C$ olacak şekilde $C$ sabitini bulun.
:::

::: exercise exr:bif-henon-flip {level=2}
$0 < b < 1$ ve $a > 0$ olmak üzere $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ Hénon dönüşümü için $x > 0$ olan sabit noktayı ele alın (@ex:bif-henon-fold).

1. $(x, bx)$ sabit noktasında Jacobi matrisinin karakteristik polinomunun $\lambda^2 + 2ax\lambda - b$ olduğunu gösterin.
2. $-1$'in ancak ve ancak $x = (1 - b)/(2a)$ ise bir çarpan olduğunu ve bunun $a_1 = \frac34 (1 - b)^2$ değerinde gerçekleştiğini gösterin.
3. $b = 0.3$ için $a_1$ değerini, sabit noktayı ve ikinci çarpanı bulun.
:::

::: exercise exr:bif-delayed-logistic {level=2}
@ex:bif-delayed-logistic içindeki gecikmeli lojistik dönüşüm $(x, y) \mapsto (y, \mu y(1 - x))$ için:

1. $(0, 0)$ sabit noktasındaki çarpanları bulun. Hangi $\mu > 0$ için bu nokta çeker?
2. $(p, p)$ noktasındaki çarpanların $1 < \mu \le \frac54$ için gerçek olduğunu ve bu aralıkta $(0, 1)$ içinde kaldığını gösterin.
3. $\mu = 2$ iken çarpanların argümanını ve $\mu = 2.1$ iken modüllerini bulun.
:::

::: exercise exr:bif-subcritical-radii {level=2}
@eq:bif-subcritical-model modeli için:

1. $-\frac14 < \mu < 0$ ve $\mu > 0$ için periyodik yörüngelerin yarıçaplarını bulun.
2. Her birinin kararlılığını, $\mu r + r^3 - r^5$ ifadesinin $r$'ye göre türevinin işaretinden belirleyin.
3. Bu türevin $\mu = -\frac14$, $r = 1/\sqrt2$ katlanma noktasında sıfır olduğunu gösterin.
:::

::: exercise exr:bif-ns-model {level=2}
$\theta_0$ sabit olmak üzere $\mathbb{C}$ üzerinde $f_\mu(z) = e^{i\theta_0} z (1 + \mu - |z|^2)$ olsun.

1. $f_\mu$ dönüşümünü kutupsal koordinatlarda yazın.
2. $0 < \mu \le \frac12$ için $|z| = \sqrt\mu$ çemberinin değişmez olduğunu ve $0 < |z| < 1$ olan her $z$'nin yörüngesinin ona yakınsadığını gösterin. $-1 < \mu \le 0$ için $0 < |z| < \sqrt{1 + \mu}$ olan yörüngelerin $0$'a yakınsadığını gösterin.
3. $f_\mu$ dönüşümünün çember üzerindeki dönme sayısı nedir? Çember üzerinde ne zaman periyodik yörüngeleri vardır?
:::

::: exercise exr:bif-pitchfork-theorem {level=3}
$f(x, \mu)$, $\mathbb{R}$ üzerinde $f(-x, \mu) = -f(x, \mu)$ özelliğini sağlayan $C^5$ bir aile olsun ve $f_x(0, 0) = 0$, $f_{x\mu}(0, 0) \ne 0$, $f_{xxx}(0, 0) \ne 0$ olsun.

1. $h(x, \mu) = f(x, \mu)/x$ fonksiyonunun, $x$'e göre çift olan $C^4$ bir fonksiyona genişlediğini ve $h(0, 0) = 0$, $h_\mu(0, 0) = f_{x\mu}(0, 0)$, $h_{xx}(0, 0) = \frac13 f_{xxx}(0, 0)$ olduğunu gösterin.
2. $(0, 0)$ yakınında $x' = f(x, \mu)$ denkleminin $0$ dışındaki denge noktalarının, şu eşitlikle verilen bir $\mu = m(x)$ eğrisi üzerinde bulunduğunu gösterin:
$$ m(x) = -\frac{f_{xxx}(0, 0)}{6 f_{x\mu}(0, 0)} x^2 + O(x^4) . $$
3. $\mu$, $0$'ın bir tarafındayken $0$'a ek olarak $x(\mu)^2 = -6 f_{x\mu} \mu / f_{xxx} \, (1 + o(1))$ olan iki $\pm x(\mu)$ denge noktasının bulunduğu, diğer tarafta hiç bulunmadığı sonucunu çıkarın. $f_{xxx}(0, 0) < 0$ ise bunların çeken olduğunu gösterin.
4. Bunu $x' = \mu \sin x - x^3$ denklemine uygulayın.
:::

::: exercise exr:bif-hopf-average {level=3}
$x' = -\omega y + f(x, y)$, $y' = \omega x + g(x, y)$ olsun. Burada $f$ ve $g$ homojen kübik polinomlardır: $f = f_{30}x^3 + f_{21}x^2 y + f_{12}xy^2 + f_{03}y^3$ ve $g$ de benzer biçimdedir.

1. Kutupsal koordinatlarda $r' = r^3 \Phi(\theta)$ ve $\theta' = \omega + r^2 \Psi(\theta)$ olduğunu gösterin; burada $\Phi(\theta) = \cos\theta \, f(\cos\theta, \sin\theta) + \sin\theta \, g(\cos\theta, \sin\theta)$'dır.
2. Pozitif $x$-ekseninin Poincaré dönüşümünün $P(r_0) = r_0 + \frac{r_0^3}{\omega} \int_0^{2\pi} \Phi(\theta) \, d\theta + O(r_0^5)$ olduğunu gösterin.
3. $\Phi$'nin ortalamasını hesaplayın ve bunun $\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$ değerine eşit olduğunu, yani bu sistem için @eq:bif-lyapunov-coefficient olduğunu gösterin.
:::

::: exercise exr:bif-transcritical-maps {level=3}
1. $f(x, \mu)$, $\mathbb{R}$'nin $f(0, \mu) = 0$, $f_x(0, 0) = 1$, $f_{x\mu}(0, 0) \ne 0$ ve $f_{xx}(0, 0) \ne 0$ özelliklerini sağlayan $C^2$ bir dönüşüm ailesi olsun. @prop:bif-transcritical kullanarak küçük $\mu$ için $0$ yakınındaki sabit noktaları ve çarpanlarını betimleyin.
2. Bunu $f(x, \mu) = x e^{\mu - x}$ için uygulayın. İkinci sabit noktayı ve çarpanını kesin olarak bulun.
3. Küçük $\mu > 0$ için hangi sabit nokta çeker?
:::

::: exercise exr:bif-homoclinic-period {level=3}
$\lambda_- < 0 < \lambda_+$ olmak üzere $u' = \lambda_+ u$, $v' = \lambda_- v$ doğrusal eyer olsun.

1. $0 < \delta < 1$ için $(\delta, 1)$ noktasından başlayan çözümün $u = 1$ doğrusuna ulaşma süresini ve orada $v$'nin değerini bulun.
2. Bir homoklinik halkanın yakınındaki periyodik yörünge, $[0, 1]^2$ karesine $\mu_c - \mu$ ile orantılı bir $\delta$ için $(\delta, 1)$ noktasından girer ve karenin dışında sınırlı bir süre geçirir. Periyodunun $-\ln(\mu_c - \mu)/\lambda_+ + O(1)$ olduğu sonucunu çıkarın.
3. Bunu @ex:bif-homoclinic içindeki periyotlarla karşılaştırın.
:::

::: exercise exr:bif-hopf-paper {level=4 source=marsden1976}
Hopf'un 1942 tarihli makalesi, Marsden ve McCracken'in kitabında yorumlarla birlikte çevrilmiştir. Çeviriyi okuyun ve bir çift özdeğerin sanal ekseni kestiği, diğerlerinin sol yarı düzlemde kaldığı, $\mathbb{R}^n$ üzerindeki bir vektör alanı ailesi için Hopf teoremini ifade edin. @thm:stm-center-manifold teoremindeki merkez manifoldunun bunu @thm:bif-hopf teoremine nasıl indirgediğini ve Hopf'un $a \ne 0$ yerine neyi varsaydığını açıklayın.
:::

::: exercise exr:bif-ns-proof {level=4 source=kuznetsov2004}
[@kuznetsov2004, Kısım 4.6 ve 4.7] içindeki yolu izleyerek @thm:bif-neimark-sacker teoremini süperkritik durumda ispatlayın. Önce kesilmiş normal biçimin çeken bir değişmez çemberi olduğunu gösterin. Sonra kapalı bir değişmez eğrinin, $r = R(\varphi)$ eğrileri uzayında bir büzülme dönüşümünün sabit noktası olarak, $4$. mertebeden terimlere rağmen korunduğunu gösterin.
:::

::: exercise exr:bif-continuation {level=2 compute=true}
@alg:bif-continuation algoritmasını $x \mapsto \mu - x^2$ ikinci dereceden ailesinin sabit noktalarına, $(x, \mu) = (0, 0)$ noktasından başlayıp iki yönde de giderek uygulayın.

1. $\mu = x^2 + x$ dalı üzerindeki katlanmayı ve flip noktasını elle bulun.
2. Programı çalıştırın ve bildirdiği olayları kendi değerlerinizle karşılaştırın.
3. $\mu = 1$ değerine kadar devam edin ve orada iki sabit noktanın çarpanlarını bulun.
:::

::: exercise exr:bif-lean {level=2 lean=true}
$\mu \ne 0$ için $x \mapsto \mu x(1 - x)$ dönüşümünün $\mathbb{R}$ içindeki sabit noktalarının $0$ ve $1 - 1/\mu$ olduğunu Lean'de ispatlayın: $\mu x(1 - x) = x$ eşitliğinin ancak ve ancak $x = 0$ ya da $x = 1 - 1/\mu$ olduğunda sağlandığını ifade edin ve `field_simp` ile `ring` kullanarak ispatlayın.
:::
