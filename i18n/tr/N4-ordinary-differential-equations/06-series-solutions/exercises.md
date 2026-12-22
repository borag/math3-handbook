---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/06-series-solutions/exercises.md
source_hash: "5c05289a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:frob-airy-recurrence {level=1}
1. @eq:frob-airy-series içindeki $y_1$ ve $y_2$ serilerinin katsayılarının şöyle olduğunu
$$ a_{3m} = \frac{1}{2 \cdot 3 \cdot 5 \cdot 6 \cdots (3m - 1)(3m)} , \qquad a_{3m+1} = \frac{1}{3 \cdot 4 \cdot 6 \cdot 7 \cdots (3m)(3m + 1)} , $$
ve diğer bütün katsayıların $0$ olduğunu gösterin.
2. Oran testiyle iki serinin de bütün $t$ değerleri için yakınsadığını gösterin.
3. $\mathrm{Ai} = c_1 y_1 - c_2 y_2$ fonksiyonunun $t = 1$ noktasındaki $6$. dereceden kısmi toplamını hesaplayın ve $\mathrm{Ai}(1) = 0.135292$ ile karşılaştırın.
:::

::: exercise exr:frob-rodrigues-small {level=1}
1. @eq:frob-rodrigues Rodrigues formülünden $P_2$ ve $P_3$ polinomlarını hesaplayın ve @sec:frob-legendre kısmındaki listeyle karşılaştırın.
2. @eq:frob-rodrigues formülünden $P_n(-t) = (-1)^n P_n(t)$ olduğunu ve $P_n$ polinomunun baş katsayısının $\frac{(2n)!}{2^n (n!)^2}$ olduğunu gösterin.
:::

::: exercise exr:frob-indicial-three {level=1}
$\mathbb{R}$ içindeki tekil noktaları bulun, bunların düzgün olduğunu gösterin ve her birindeki üsleri bulun.

1. $a$, $b$, $c$ gerçek sabitleri için $t(1 - t) y'' + \big( c - (a + b + 1) t \big) y' - ab \, y = 0$ hipergeometrik denklemi.
2. $t y'' + (1 - t) y' + \lambda y = 0$ Laguerre denklemi.
:::

::: exercise exr:frob-radius {level=1}
Denklemi çözmeden, @thm:frob-analytic teoremini kullanarak verilen noktadaki seri çözümlerinin yakınsaklık yarıçapı için bir alt sınır bulun.

1. $(4 - t^2) y'' + t y = 0$ denklemi, $0$ noktasında ve $1$ noktasında.
2. $(1 + t^3) y'' + y = 0$ denklemi, $0$ noktasında.
3. $e^t y'' + y = 0$ denklemi, $0$ noktasında.
:::

::: exercise exr:frob-bessel-half {level=1}
1. @prop:frob-bessel-half içindeki $J_{-1/2}$ formülünü ispatlayın.
2. @eq:frob-bessel-three-term bağıntısını kullanarak $J_{3/2}(x) = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$ olduğunu gösterin.
3. $J_{3/2}$ fonksiyonunun pozitif sıfırlarının $\tan x = x$ denkleminin pozitif çözümleri olduğunu gösterin.
:::

::: exercise exr:frob-bessel-recurrence {level=2}
1. $J_0''$ fonksiyonunu $J_0$ ve $J_1$ cinsinden, $J_3$ fonksiyonunu da $J_0$ ve $J_1$ cinsinden yazın.
2. $\int x^3 J_0(x) \, dx = x^3 J_1(x) - 2x^2 J_2(x) + C$ olduğunu gösterin.
:::

::: exercise exr:frob-hermite-recurrence {level=2}
$n \ge 0$ için $H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$ olsun.

1. $H_{n+1} = 2t H_n - H_n'$ olduğunu gösterin ve $H_n$ polinomunun $n$. dereceden, baş katsayısı $2^n$ olan bir polinom olduğu sonucuna varın.
2. $\frac{d}{dt} e^{-t^2} = -2t e^{-t^2}$ eşitliğinin $n$ kez türevini alın ve $n \ge 1$ için $H_{n+1} = 2t H_n - 2n H_{n-1}$ olduğunu gösterin. $H_n' = 2n H_{n-1}$ sonucuna varın.
3. $H_n$ polinomunun $\mu = n$ için @eq:frob-hermite Hermite denklemini çözdüğünü gösterin. Böylece bu $H_n$, @sec:frob-hermite-airy kısmındaki Hermite polinomudur.
:::

::: exercise exr:frob-irregular {level=2}
@ex:frob-singular-kinds örneğindeki, $0$ noktasında düzgün olmayan bir tekil noktası bulunan $t^2 y'' + (3t - 1) y' + y = 0$ denklemini yeniden ele alın.

1. $y_1(t) = t^{-1} e^{-1/t}$ fonksiyonunun $(0, \infty)$ üzerinde bir çözüm olduğunu ve her gerçek $r$ için $t \to 0^+$ iken $y_1(t)/t^r \to 0$ olduğunu gösterin.
2. @prop:lvar-reduction ve $t_0 = 1$ ile, bir integral olarak ikinci bir $y_2$ çözümü bulun.
3. $t \to 0^+$ iken $y_2(t)$ fonksiyonunun sıfırdan farklı bir limite yakınsadığını gösterin.
:::

::: exercise exr:frob-legendre-second {level=2}
$\lambda = 2$ için, yani $n = 1$ için, Legendre denkleminin $P_1 = t$ çözümü vardır. @eq:frob-legendre-recurrence bağıntısından $a_0 = 1$ olan çift seri çözümünü bulun, kapalı biçimde toplayın ve @ex:lvar-legendre-q örneğindeki $Q_1$ ile karşılaştırın.
:::

::: exercise exr:frob-analytic-direct {level=2}
$A$, sabit bir $n \times n$ matris olsun.

1. @eq:frob-system-recurrence bağıntısının $\mathbf{x}_k = A^k \mathbf{x}_0 / k!$ verdiğini gösterin.
2. @thm:frob-analytic teoreminin ispatında, her $r > 0$ için $M = \lVert A \rVert$ seçiminin işe yaradığını gösterin. $\lVert \mathbf{x}(t) \rVert \le C(|t|)$ sınırında $r \to \infty$ yapın ve $\lVert e^{tA} \mathbf{x}_0 \rVert \le e^{\lVert A \rVert |t|} \lVert \mathbf{x}_0 \rVert$ sonucuna varın.
:::

::: exercise exr:frob-j0-compute {level=2 compute=true}
1. $x = 1, 5, 10, 20$ için $J_0(x)$ değerini, @eq:frob-bessel-series serisini kayan noktalı sayılarla toplayarak ve `BesselJ` ile ya da @alg:frob-bessel algoritmasının kendi yazdığınız sürümüyle hesaplayın. Seri $x = 20$ noktasında kaç basamak kaybeder?
2. $J_0$ fonksiyonunun ilk üç pozitif sıfırını ikiye bölme yöntemiyle $10$ basamağa kadar bulun ve bunları @sec:frob-bessel-zeros kısmındaki tabloyla ve $(k - \frac14)\pi$ yaklaşımıyla karşılaştırın.
:::

::: exercise exr:frob-lean {level=2 lean=true}
$P_2(t) = \frac12 (3t^2 - 1)$ fonksiyonunun, türevleri `deriv` ile yazılarak, bütün gerçek $t$ değerleri için $(1 - t^2) y'' - 2t y' + 6 y = 0$ Legendre denklemini çözdüğünü Lean'de ispatlayın.
:::

::: lean exr:frob-lean
:::

::: exercise exr:frob-legendre-norm {level=3}
$n \ge 1$ için $u = (t^2 - 1)^n$ olsun.

1. $0 \le k < n$ için $u^{(k)}(\pm 1) = 0$ olduğunu gösterin.
2. $n$ kez kısmi integrasyon uygulayın ve $\int_{-1}^1 \big( u^{(n)} \big)^2 \, dt = (2n)! \int_{-1}^1 (1 - t^2)^n \, dt$ olduğunu gösterin.
3. $I_n = \int_{-1}^1 (1 - t^2)^n \, dt$ olsun. $I_n = \frac{2n}{2n + 1} I_{n-1}$ olduğunu gösterin ve $I_n = \frac{2^{2n+1} (n!)^2}{(2n + 1)!}$ sonucuna ve @eq:frob-legendre-norm eşitliğinin geçerli olduğuna varın.
:::

::: exercise exr:frob-generating {level=3}
$x > 0$ olsun.

1. @eq:frob-generating eşitliğinin $z$'ye göre türevini alın ve tam sayı $\nu$ için @eq:frob-bessel-three-term bağıntısının ilk eşitliğini çıkarın.
2. @eq:frob-generating eşitliğinde $z = e^{i\theta}$ alın ve Bessel integralini gösterin:
$$ J_n(x) = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , \qquad n \ge 0 . $$
Toplam ile integralin yer değiştirmesini $|J_n(x)| \le \frac{(x/2)^n}{n!} e^{x^2/4}$ sınırıyla gerekçelendirin.
3. Bütün $n$ ve $x$ için $|J_n(x)| \le 1$ olduğu sonucuna varın.
:::

::: exercise exr:frob-bessel-y0 {level=3}
1. $y_2 = J_0(x) \ln x + \sum_{k \ge 1} b_k x^k$ ifadesini $0$. mertebeden Bessel denkleminde yerine koyun. Tek sayı olan $k$'ler için $b_k = 0$ olduğunu, $b_2 = \frac14$ ve $b_4 = -\frac{3}{128}$ olduğunu ve şu eşitliğin sağlandığını gösterin:
$$ b_{2m} = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} , \qquad H_m = 1 + \frac12 + \cdots + \frac1m . $$
2. $Y_0$, @eq:frob-y0 formülündeki gibi olmak üzere $Y_0 = \frac{2}{\pi} \big( y_2 + (\gamma - \ln 2) J_0 \big)$ olduğunu gösterin.
:::

::: exercise exr:frob-hermite-orthogonal {level=3}
1. $\mu = n$ için Hermite denklemini $\big( e^{-t^2} H_n' \big)' + 2n e^{-t^2} H_n = 0$ biçiminde yazın ve $m \ne n$ için $\int_{-\infty}^{\infty} H_m H_n e^{-t^2} \, dt = 0$ olduğunu gösterin.
2. @exr:frob-hermite-recurrence alıştırmasındaki formülü ve kısmi integrasyonu kullanarak $\int_{-\infty}^{\infty} H_n^2 e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$ olduğunu gösterin.
:::

::: exercise exr:frob-frobenius-paper {level=4 source=frobenius1873}
[@frobenius1873] $r$'yi bir değişken olarak ele alır. Çift katlı bir kök için, @sec:frob-method kısmının sonunda olduğu gibi, $Y(t, r)$ fonksiyonunun $r$'ye göre türevini alır. Farkı pozitif bir $N$ tam sayısı olan kökler için önce, alt kökte sıfır olan ve böylece $F(r + k)$ paydalarını gideren bir çarpanla çarpar.

1. $0$. mertebeden Bessel denklemi için, $a_0 = 1$ ile indirgeme bağıntısının $a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$ verdiğini ve tek sayı olan $k$'ler için $a_k(r) = 0$ olduğunu gösterin. $a_{2m}'(0)$ değerini hesaplayın ve @exr:frob-bessel-y0 alıştırmasındaki $b_{2m}$ ile karşılaştırın.
2. @ex:frob-log-needed örneğindeki $t^2 y'' - t y = 0$ denklemi için $a_k(r)$, $a_0 = 1$ ile @eq:frob-frobenius-recurrence bağıntısından gelsin ve $Z(t, r) = r \, Y(t, r)$ olsun. $t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$ olduğunu, $Z(t, 0) = y_1(t)$ olduğunu ve $\frac{\partial Z}{\partial r}(t, 0) = y_1(t) \ln t + 1 - t - \frac54 t^2 + \cdots$ olduğunu gösterin. Bu çözümde, örnekteki gibi $c = 1$ olduğunu kontrol edin.
:::

::: exercise exr:frob-watson-paper {level=4 source=watson1922}
Bessel, $J_n$ fonksiyonlarıyla gezegen hareketinin Kepler problemi içinde karşılaştı [@watson1922, Kısım 17.2]. Dış merkezliği $0 < e < 1$ olan bir elips üzerindeki bir gezegenin dış merkezlik anomalisi $E$ ve zamanla orantılı büyüyen ortalama anomalisi $M$ vardır. Bunlar $M = E - e \sin E$ Kepler denklemiyle ilişkilidir.

1. $E$'nin $M$'nin artan bir fonksiyonu olduğunu ve $E(M + 2\pi) = E(M) + 2\pi$, $E(-M) = -E(M)$, $E(0) = 0$ ve $E(\pi) = \pi$ olduğunu gösterin.
2. $E - M = e \sin E$ tek fonksiyondur ve $M$ cinsinden $2\pi$ periyotludur. Kısmi integrasyonla ve @exr:frob-generating alıştırmasındaki Bessel integraliyle, Fourier sinüs katsayılarının $\frac{2}{n} J_n(ne)$ olduğunu, dolayısıyla şu eşitliğin geçerli olduğunu gösterin:
$$ E = M + \sum_{n \ge 1} \frac{2}{n} J_n(ne) \sin(nM) . $$
3. Bunu $e = \frac12$ ve $M = 1$ için sayısal olarak kontrol edin; burada $E = 1.49870$'tir.
:::
