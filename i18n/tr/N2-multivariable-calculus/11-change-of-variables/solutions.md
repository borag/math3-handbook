---
title: Çözümler
source: content/N2-multivariable-calculus/11-change-of-variables/solutions.md
source_hash: "4b36ce18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cov-linear
1. $u = x - y$ ve $v = x + 3y$ olsun. Paralelkenar, $M = \begin{bmatrix} 1 & -1 \\ 1 & 3 \end{bmatrix}$ matrisi altındaki görüntüsü $R = [0, 2] \times [0, 4]$ dikdörtgeninde kalan noktaların kümesidir, yani $M^{-1}(R)$'dir. @eq:cov-linear-volume ile alanı $|\det M^{-1}| \, v(R) = \frac{8}{4} = 2$ olur.
2. Orijin etrafındaki bir dönme $D$ dairesini kendi üzerine götürür ve $|\det A| = |\cos^2\alpha + \sin^2\alpha| = 1$'dir. Böylece @eq:cov-linear-integral şu hâli alır: $\iint_D f = \iint_D f \circ A$.
:::

::: answer chk:cov-theorem
1. Jacobi matrisi $\begin{bmatrix} 2u & -2v \\ 2v & 2u \end{bmatrix}$'dir, dolayısıyla $\partial(x, y)/\partial(u, v) = 4u^2 + 4v^2$ olur.
2. @ex:cov-hyperbolas içindeki değişkenlerde $y/x = v$ olduğundan integral $\int_1^2 \int_1^2 v \cdot \frac{1}{2v} \, du \, dv = \frac12$ olur.
3. Sol taraf $\int_0^1 1 \, du = 1$, sağ taraf $\int_{-1}^1 2|u| \, du = 2$'dir. Dönüşüm $(-1, 1)$ iç bölgesinde birebir değildir, çünkü $u$ ve $-u$ aynı görüntüye sahiptir ve $[0, 1]$ aralığını iki kez örter. Türevi de $u = 0$'da 0'dır.
:::

::: answer chk:cov-polar
1. Kutupsal koordinatlarda $x^2 + y^2 = r^2$ olduğundan integral $\int_0^{2\pi} \int_0^2 r^3 \, dr \, d\theta = 2\pi \cdot 4 = 8\pi$ olur.
2. Alan $\int_{-\pi/4}^{\pi/4} \int_0^{\cos 2\theta} r \, dr \, d\theta = \frac12 \int_{-\pi/4}^{\pi/4} \cos^2 2\theta \, d\theta = \frac12 \cdot \frac{\pi}{4} = \frac{\pi}{8}$'dir.
3. $\int_0^\pi \int_0^1 r\sin\theta \cdot r \, dr \, d\theta = \frac13 \cdot 2 = \frac23$, yani @ex:mult-half-disc içindeki değer. Burada integral, tek değişkenli iki integralin çarpımıdır.
:::

::: answer chk:cov-spherical
1. Cisim, birim daire üzerinde $r^2 \le z \le 1$ bölgesidir, bu yüzden hacmi $\int_0^{2\pi} \int_0^1 (1 - r^2) \, r \, dr \, d\theta = 2\pi \big( \frac12 - \frac14 \big) = \frac{\pi}{2}$ olur.
2. $\int_0^{2\pi} \int_0^\pi \int_0^1 \rho^2 \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac15 = \frac{4\pi}{5}$.
3. $\int_0^{2\pi} \int_0^{\pi/2} \int_1^2 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 1 \cdot \frac73 = \frac{14\pi}{3}$. Bu, yarıçapı 2 ve 1 olan yuvarların hacimleri farkının yarısıdır.
:::

::: answer chk:cov-ball
1. $\omega_4 = \frac{2\pi}{4} \omega_2 = \frac{\pi^2}{2} \approx 4.935$ ve $\omega_5 = \frac{2\pi}{5} \omega_3 = \frac{8\pi^2}{15} \approx 5.264$.
2. @eq:cov-ball-scaling ile yarıçapı $\frac12$ olan yuvarın hacmi $2^{-10} \omega_{10}$'dur. Pay $2^{-10} \approx 0.001$, yani yaklaşık binde birdir. Hacmin neredeyse tamamı yüzeyin yakınındadır.
:::

::: answer chk:cov-gaussian
1. Burada $A = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$ olduğundan @eq:cov-gauss-rn ile integral $\pi / \sqrt6 \approx 1.283$ olur. Bu aynı zamanda tek değişkenli $\sqrt{\pi/2}$ ve $\sqrt{\pi/3}$ integrallerinin çarpımıdır.
2. Üs $-\big( (x + y)^2 + z^2 \big)$'dir ve formun matrisinin determinantı 0'dır, bu yüzden @prop:gaussian-integral-rn uygulanamaz. İntegral sonsuzdur. $x = -y$, $z = 0$ doğrusu üzerinde integrand 1'dir. Jacobi determinantının mutlak değeri $\frac12$ olan $u = x + y$, $w = x - y$ ve $z$ yeni değişkenleriyle, $|w| \le L$ bölgesi üzerindeki integral $\frac12 \cdot 2L \cdot \sqrt\pi \cdot \sqrt\pi = \pi L$ olur ve bu, $L$ ile birlikte sonsuza ıraksar.
:::

## Alıştırmalar

::: solution exr:cov-polar-practice
1. $\int_0^{2\pi} \int_1^2 \frac{1}{r^2} \, r \, dr \, d\theta = 2\pi \ln 2 \approx 4.355$.
2. $\int_0^{2\pi} \int_0^1 r \cdot r \, dr \, d\theta = \frac{2\pi}{3}$.
3. Bölge $0 \le x \le 1$, $0 \le y \le \sqrt{1 - x^2}$ olup birim dairenin birinci bölgedeki dörtte biridir. Kutupsal koordinatlarda $0 \le r \le 1$, $0 \le \theta \le \frac{\pi}{2}$ olur ve integrand $r^3$'tür. Böylece integral $\int_0^{\pi/2} \int_0^1 r^3 \cdot r \, dr \, d\theta = \frac{\pi}{2} \cdot \frac15 = \frac{\pi}{10}$ olur.
:::

::: solution exr:cov-space-practice
1. Cisim, $r \le 2$ dairesi üzerinde $r^2 \le z \le 4$ bölgesidir. Hacmi $\int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi (8 - 4) = 8\pi$'dir.
2. $\int_0^{2\pi} \int_0^\pi \int_0^2 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{32}{5} = \frac{128\pi}{5}$.
3. $\iiint_H z \, dV = \int_0^{2\pi} \int_0^{\pi/2} \int_0^1 \rho\cos\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \frac12 \cdot \frac14 = \frac{\pi}{4}$. $H$'nin hacmi $\frac{2\pi}{3}$'tür ve simetri gereği kütle merkezi $z$ ekseni üzerindedir, yüksekliği $\frac{\pi/4}{2\pi/3} = \frac38$'dir.
:::

::: solution exr:cov-linear-practice
$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisi $(1, 0)$, $(0, 1)$ ve $(1, 1)$ noktalarını $(2, 1)$, $(1, 2)$ ve $(3, 3)$ noktalarına götürür, yani $T = A([0, 1]^2)$ ve $\det A = 3$'tür. $(x, y) = A(u, v)$ için $x + y = 3u + 3v$ olur. @eq:cov-linear-integral gereğince şunu buluruz:
$$ \iint_T (x + y) \, dA = 3 \int_0^1 \int_0^1 3(u + v) \, du \, dv = 9 \cdot 1 = 9 . $$
:::

::: solution exr:cov-jacobian-practice
1. Jacobi matrisi $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ ve determinantı $-2$'dir. Dönüşüm alanları 2 ile çarpar.
2. Jacobi matrisi $\begin{pmatrix} a\cos\theta & -a r \sin\theta \\ b \sin\theta & b r \cos\theta \end{pmatrix}$ ve determinantı $ab r(\cos^2\theta + \sin^2\theta) = abr$'dir.
3. Jacobi matrisi $\begin{pmatrix} e^u \cos v & -e^u \sin v \\ e^u \sin v & e^u \cos v \end{pmatrix}$ ve determinantı $e^{2u} > 0$'dır. Dönüşüm $\mathbb{R}^2$ üzerinde birebir değildir, çünkü $(u, v)$ ve $(u, v + 2\pi)$ aynı görüntüye sahiptir. Şerit üzerinde birebirdir: $e^u$ görüntünün orijine uzaklığıdır, dolayısıyla $u$'yu verir, $v$ ise görüntünün açısıdır ve $(-\pi, \pi)$ içinde belirlidir. Hiçbir yerde 0 olmayan bir determinant, her noktanın yakınında birebir olan bir dönüşüm verir, bütün küme üzerinde değil.
:::

::: solution exr:cov-triangle
Doğrusal dönüşümün tersi $x = \frac{u + v}{2}$, $y = \frac{v - u}{2}$ olup determinantı $\frac12$'dir. $x \ge 0$, $y \ge 0$ ve $x + y \le 1$ koşulları $u \ge -v$, $u \le v$ ve $v \le 1$ olur. Böylece $T$'nin $x + y \ge \delta$ olan $T_\delta$ parçası, $\delta \le v \le 1$, $-v \le u \le v$ yamuğunun görüntüsüdür ve bu yamukta integrand $e^{u/v}$ süreklidir. @eq:cov-linear-integral ve Fubini teoremi gereğince şunu buluruz:
$$ \iint_{T_\delta} e^{(x - y)/(x + y)} \, dA = \frac12 \int_\delta^1 \int_{-v}^{v} e^{u/v} \, du \, dv = \frac12 \int_\delta^1 v \big( e - e^{-1} \big) \, dv = \frac{e - e^{-1}}{4} \big( 1 - \delta^2 \big) . $$
$T$'nin geri kalanı alanı $\delta^2/2$ olan bir üçgendir ve orada integrand $e^{-1}$ ile $e$ arasındadır, dolayısıyla katkısı 0'a yakınsar. Fonksiyon sınırlı ve bir nokta dışında sürekli olduğundan @thm:mult-integrable-content-zero ile $T$ üzerinde integrallenebilirdir. Böylece integral $\frac{e - e^{-1}}{4} \approx 0.588$ olur.
:::

::: solution exr:cov-rotated-square
Ters dönüşüm $x = \frac{u + v}{2}$, $y = \frac{v - u}{2}$ olup $\frac{\partial(x, y)}{\partial(u, v)} = \frac14 + \frac14 = \frac12$'dir. Köşeler $(u, v) = (\pi, \pi)$, $(\pi, 3\pi)$, $(-\pi, 3\pi)$ ve $(-\pi, \pi)$ noktalarına gider, yani $R$, $[-\pi, \pi] \times [\pi, 3\pi]$ dikdörtgeninin görüntüsüdür. @thm:linear-change-volume gereğince şunu buluruz:
$$ \iint_R (x - y)^2 \sin^2(x + y) \, dA = \frac12 \int_{-\pi}^{\pi} u^2 \, du \int_{\pi}^{3\pi} \sin^2 v \, dv = \frac12 \cdot \frac{2\pi^3}{3} \cdot \pi = \frac{\pi^4}{3} . $$
:::

::: solution exr:cov-ellipsoid
1. $\boldsymbol{\Phi}(r, \theta) = (ar\cos\theta, \, br\sin\theta)$ dönüşümünün Jacobi determinantı $abr$'dir. $[0, 1] \times [0, 2\pi]$ dikdörtgenini elipsin üzerine götürür ve @cor:cov-boundary koşullarını sağlar, bu yüzden alan $\int_0^{2\pi} \int_0^1 abr \, dr \, d\theta = \pi ab$ olur, tıpkı @ex:cov-ellipse içindeki gibi.
2. Köşegen elemanları $a, b, c$ olan köşegen matris birim yuvarı elipsoide götürür, çünkü $(au, bv, cw)$ elipsoidin eşitsizliğini ancak ve ancak $u^2 + v^2 + w^2 \le 1$ ise sağlar. @thm:linear-change-volume ile hacim $abc \cdot \frac43 \pi = \frac43 \pi abc$ olur.
3. $A = Q \Lambda Q^{\mathsf T}$ yazın; burada $Q$ ortogonal, $\Lambda$ ise özdeğerleri $\lambda_1, \lambda_2 > 0$ olan köşegen matristir. $B = Q \Lambda^{-1/2}$ olsun. $\mathbf{x} = B\mathbf{u}$ için $\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot \Lambda^{-1/2} \Lambda \Lambda^{-1/2} \mathbf{u} = \lVert \mathbf{u} \rVert^2$ buluruz. Yani $B$ birim daireyi elipsin üzerine götürür ve alan $|\det B| \, \pi = \pi / \sqrt{\lambda_1 \lambda_2} = \pi / \sqrt{\det A}$ olur.
:::

::: solution exr:cov-ball-mass
1. $m = \int_0^{2\pi} \int_0^\pi \int_0^R \delta_0 \big( 1 - \frac{\rho}{R} \big) \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi\delta_0 \Big( \frac{R^3}{3} - \frac{R^3}{4} \Big) = \frac{\pi \delta_0 R^3}{3}$.
2. $z$ eksenine uzaklığın karesi $x^2 + y^2 = \rho^2 \sin^2\varphi$'dir ve $\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$'tür. Böylece şunu buluruz:
$$ I = 2\pi \cdot \frac43 \cdot \delta_0 \int_0^R \Big( 1 - \frac{\rho}{R} \Big) \rho^4 \, d\rho = \frac{8\pi\delta_0}{3} \Big( \frac{R^5}{5} - \frac{R^5}{6} \Big) = \frac{4\pi\delta_0 R^5}{45} , $$
ve $k = I / (mR^2) = \frac{4}{45} \cdot 3 = \frac{4}{15} \approx 0.267$ olur. Bu değer $\frac25$'ten küçüktür, çünkü kütlenin daha büyük bölümü merkeze, yani eksene yakındır. Dünya çekirdeğinde daha yoğundur ve ölçülen $k$ değeri yaklaşık $0.33$'tür.
3. Simetri gereği kütle merkezi $z$ ekseni üzerindedir. @exr:cov-space-practice içindeki gibi $\iiint z \, dV = 2\pi \cdot \frac12 \cdot \frac{R^4}{4} = \frac{\pi R^4}{4}$ ve hacim $\frac{2\pi R^3}{3}$'tür. Böylece $\bar z = \frac38 R$ olur.
:::

::: solution exr:cov-half-disc
1. Simetri gereği $\bar x = 0$'dır. Alan $A = \frac{\pi R^2}{2}$'dir ve kutupsal koordinatlarda $\iint_H y \, dA = \int_0^\pi \int_0^R r \sin\theta \cdot r \, dr \, d\theta = \frac{R^3}{3} \cdot 2 = \frac{2R^3}{3}$ olur. Böylece $\bar y = \frac{2R^3/3}{\pi R^2/2} = \frac{4R}{3\pi}$.
2. $2\pi \bar y A = 2\pi \cdot \frac{4R}{3\pi} \cdot \frac{\pi R^2}{2} = \frac43 \pi R^3$, yani yuvarın hacmi (@ex:cov-ball-volume).
3. $(x, r, \theta) \mapsto (x, r\cos\theta, r\sin\theta)$ koordinatlarını, yani $x$ eksenini eksen alan silindirik koordinatları kullanın. Jacobi determinantları $r$'dir, tıpkı @eq:cov-cylindrical dönüşümünde eksenlerin rolleri değiştirildiğindeki gibi. $S$ cismi $D \times [0, 2\pi]$'nin görüntüsüdür; burada $(x, r)$ $D$ üzerinde dolaşır ve $r$ $y$'nin rolünü oynar. Böylece şunu buluruz:
$$ v(S) = \int_0^{2\pi} \iint_D r \, dA \, d\theta = 2\pi \iint_D y \, dA = 2\pi \bar y \, v(D) . $$
Dönüşüm $r = 0$ olan yerlerde ve $\theta \in \{0, 2\pi\}$ için birebir değildir, ama bu noktalar $D \times [0, 2\pi]$'nin sınırında, içeriği sıfır olan bir kümede yer alır, bu yüzden @cor:cov-boundary uygulanır.
:::

::: solution exr:cov-ball-recursion
1. $-1 \le t \le 1$ için birim yuvarın $x_n = t$ hiperdüzlemiyle kesiti $\mathbb{R}^{n-1}$ içinde yarıçapı $\sqrt{1 - t^2}$ olan yuvardır ve @eq:cov-ball-scaling ile hacmi $\omega_{n-1} (1 - t^2)^{(n-1)/2}$'dir. Dış değişken olarak $x_n$ alınan Fubini teoremi $\omega_n = \omega_{n-1} W_n$ verir.
2. $t = \sin s$ ile $W_n = \int_{-\pi/2}^{\pi/2} \cos^n s \, ds = 2 I_n$ olur; burada $I_n = \int_0^{\pi/2} \cos^n s \, ds$. $I_0 = \frac{\pi}{2}$, $I_1 = 1$ ve $I_n = \frac{n-1}{n} I_{n-2}$ bağıntısından $W_2 = \frac{\pi}{2}$, $W_3 = \frac43$, $W_4 = \frac{3\pi}{8}$ ve $W_5 = \frac{16}{15}$ bulunur. Böylece $\omega_2 = 2 \cdot \frac{\pi}{2} = \pi$, $\omega_3 = \frac43 \pi$, $\omega_4 = \frac43 \pi \cdot \frac{3\pi}{8} = \frac{\pi^2}{2}$ ve $\omega_5 = \frac{\pi^2}{2} \cdot \frac{16}{15} = \frac{8\pi^2}{15}$ olur; bunlar @thm:volume-ball içindeki değerlerdir.
3. $n = 1$ için: $\Gamma(\frac32) = \frac12 \Gamma(\frac12) = \frac{\sqrt\pi}{2}$, dolayısıyla formül $\sqrt\pi / \frac{\sqrt\pi}{2} = 2$ verir. $n = 2$ için: $\pi / \Gamma(2) = \pi$. Formül $n - 2$ için geçerliyse @eq:cov-ball-recursion gereğince şunu buluruz:
$$ \omega_n = \frac{2\pi}{n} \cdot \frac{\pi^{(n-2)/2}}{\Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\frac{n}{2} \, \Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\Gamma\big( \frac{n}{2} + 1 \big)} . $$
$\Gamma(\frac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$ değeri, $t = s^2$ ile ve @prop:gaussian-integral-polar sayesinde $2\int_0^\infty e^{-s^2} \, ds = \sqrt\pi$ olur.
4. $s = r^2$ ile $\int_0^\infty e^{-r^2} r^{n-1} \, dr = \frac12 \int_0^\infty e^{-s} s^{n/2 - 1} \, ds = \frac12 \Gamma\big( \frac{n}{2} \big)$ olur. Böylece @eq:cov-gauss-standard, $\pi^{n/2} = n\omega_n \cdot \frac12 \Gamma\big( \frac{n}{2} \big) = \omega_n \Gamma\big( \frac{n}{2} + 1 \big)$ verir; bu aynı formüldür.
:::

::: solution exr:cov-gaussian-matrix
1. Üs, $A = \begin{bmatrix} 2 & 1 \\ 1 & 5 \end{bmatrix}$ ile $-\mathbf{x} \cdot A\mathbf{x}$'tir. Bu matris pozitif tanımlıdır, çünkü $2 > 0$ ve $\det A = 9 > 0$. @eq:cov-gauss-rn ile integral $\pi / \sqrt9 = \pi/3$ olur.
2. $\mathbf{c} = \frac12 A^{-1}\mathbf{b}$ olsun, böylece $2A\mathbf{c} = \mathbf{b}$ olur ve $\mathbf{x} = \mathbf{y} + \mathbf{c}$ alın. $A$ simetrik olduğundan şu eşitlik geçerlidir:
$$ -\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x} = -\mathbf{y} \cdot A\mathbf{y} - 2\mathbf{c} \cdot A\mathbf{y} - \mathbf{c} \cdot A\mathbf{c} + \mathbf{b} \cdot \mathbf{y} + \mathbf{b} \cdot \mathbf{c} = -\mathbf{y} \cdot A\mathbf{y} + \tfrac12 \mathbf{b} \cdot \mathbf{c} , $$
çünkü $2\mathbf{c} \cdot A\mathbf{y} = \mathbf{b} \cdot \mathbf{y}$ ve $\mathbf{c} \cdot A\mathbf{c} = \frac12 \mathbf{b} \cdot \mathbf{c}$. Burada $\frac12 \mathbf{b} \cdot \mathbf{c} = \frac14 \mathbf{b} \cdot A^{-1}\mathbf{b}$. $\mathbf{y} \mapsto \mathbf{y} + \mathbf{c}$ kaydırması, $\mathbb{R}^n$ üzerinde pozitif bir fonksiyonun integralini değiştirmez. Gerçekten de $\mathbf{c}$ merkezli $R$ yarıçaplı yuvar, orijin merkezli $R - \lVert \mathbf{c} \rVert$ ve $R + \lVert \mathbf{c} \rVert$ yarıçaplı yuvarların arasında kalır, bu yüzden iki yuvar ailesi üzerindeki limitler eşittir. Şimdi @eq:cov-gauss-rn sonucu verir.
3. Yoğunluk $\varphi(\mathbf{x}) = (2\pi)^{-n/2} (\det\Sigma)^{-1/2} e^{-\mathbf{x} \cdot \Sigma^{-1}\mathbf{x}/2}$'dir. Madde 2'yi $A = \frac12 \Sigma^{-1}$ ve $\mathbf{b} = \mathbf{t}$ ile uygulayın. O zaman $A^{-1} = 2\Sigma$ ve $\sqrt{\det A} = 2^{-n/2} (\det\Sigma)^{-1/2}$ olur, dolayısıyla
$$ \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x} = \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \cdot \pi^{n/2} \, 2^{n/2} \sqrt{\det\Sigma} \cdot e^{\mathbf{t} \cdot 2\Sigma\mathbf{t}/4} = e^{\mathbf{t} \cdot \Sigma\mathbf{t}/2} . $$
:::

::: solution exr:cov-improper
1. İntegrand pozitiftir, bu yüzden daireler üzerindeki limiti alabiliriz. $R$ yarıçaplı daire üzerinde integral $2\pi \int_0^R \frac{r}{(1 + r^2)^p} \, dr = \pi \int_0^{R^2} (1 + s)^{-p} \, ds$ olur. $R \to \infty$ iken bu, ancak ve ancak $p > 1$ ise sonludur ve o zaman $\pi/(p - 1)$'e eşittir.
2. Küresel koordinatlarda $R$ yarıçaplı yuvar üzerindeki integral $4\pi \int_0^R \frac{\rho^2}{(1 + \rho^2)^p} \, d\rho$'dur. Büyük $\rho$ için integrand $\rho^{2 - 2p}$'ye yakındır, dolayısıyla integral ancak ve ancak $2p - 2 > 1$, yani $p > \frac32$ ise sonludur.
3. Kutupsal koordinatlarda $E$, $r \ge 1$, $0 \le \theta \le \frac{\pi}{4}$ dilimi içindedir, çünkü $x \ge 1$ koşulu $r \ge 1$ verir. $E$, $r \ge \sqrt2$, $0 \le \theta \le \frac{\pi}{4}$ dilimini içerir, çünkü orada $x = r\cos\theta \ge \sqrt2 \cdot \frac{\sqrt2}{2} = 1$ ve $y \le x$'tir. $r \ge a$, $0 \le \theta \le \frac{\pi}{4}$ dilimi üzerinde $r^{-2p}$'nin integrali $\frac{\pi}{4} \int_a^\infty r^{1 - 2p} \, dr$'dir ve bu ancak ve ancak $p > 1$ ise sonludur. Böylece $E$ üzerindeki integral ancak ve ancak $p > 1$ ise sonludur.
:::

::: solution exr:cov-ball-monte-carlo
`examples/N2/cubature/ball_test.go` dosyası tabloyu her boyutta $N = 10^6$ nokta ile ve ayrıca 20 boyut için hesaplar. Kesin değerler @eq:cov-ball-recursion ile bulunur:

```go file=examples/N2/cubature/ball_test.go region=ballvolume
w := 1.0 // omega_0
if n%2 == 1 {
    w = 2 // omega_1
}
for k := 2 + n%2; k <= n; k += 2 {
    w *= 2 * math.Pi / float64(k)
}
return w
```
Çıktısı aşağıya yapıştırılmıştır. Sütunlar sırasıyla $n$, standart hatasıyla birlikte tahmin, kesin değer, bağıl hata ve bağıl standart hatadır.
```text
n=2   3.1413 +- 0.0016  exact 3.1416  error  -0.0%  se/exact  0.1%
n=4   4.9395 +- 0.0074  exact 4.9348  error  +0.1%  se/exact  0.1%
n=6   5.1301 +- 0.0174  exact 5.1677  error  -0.7%  se/exact  0.3%
n=8   4.0438 +- 0.0319  exact 4.0587  error  -0.4%  se/exact  0.8%
n=10  2.5887 +- 0.0514  exact 2.5502  error  +1.5%  se/exact  2.0%
n=12  1.3189 +- 0.0735  exact 1.3353  error  -1.2%  se/exact  5.5%
n=20  0.0000 +- 0.0000  exact 0.0258  error -100.0%  se/exact  0.0%
```
1. $n = 12$'ye kadar hatalar yaklaşık iki standart hata içinde kalır. Bağıl standart hata düzlemde $\%0.1$'den 12 boyutta $\%5.5$'e çıkar. 20 boyutta $10^6$ noktanın hiçbiri yuvarın içine düşmez ve tahmin 0 olur.
2. Her nokta yuvara $p = \omega_n / 2^n$ olasılığıyla düşer. Yuvar üzerinde 1 olan fonksiyonun küp üzerindeki ortalaması $p$, varyansı $p(1 - p)$'dir. Bu yüzden tahminin standart hatası $2^n \sqrt{p(1 - p)/N}$ ve bağıl standart hatası $\sqrt{(1 - p)/(pN)}$ olur. $p$, $n$ ile hızla küçüldüğü için bu hata büyür. 12 boyutta $p \approx 3.3 \cdot 10^{-4}$ ve $\sqrt{1/(pN)} \approx 0.055$'tir, tablodaki gibi. 20 boyutta $p \approx 2.5 \cdot 10^{-8}$'dir ve $\%10$'luk bir bağıl hata için $N \approx 1/(0.01 \, p) \approx 4 \cdot 10^9$ nokta gerekir. Daha iyi bir yöntem noktaları normal dağılımdan çeker ya da özyinelemeyi kullanır.
:::

::: solution exr:cov-disc-lean
İspat, `integral_comp_polarCoord_symm` ile kutupsal koordinatlara geçer. Hedef kümede $p.1 \cdot f(\mathbf{P}(p))$ fonksiyonu, $r \cdot \mathbf{1}_{r < 1}$ ile 1 sabitinin çarpımına eşittir, çünkü $(r\cos\theta)^2 + (r\sin\theta)^2 = r^2$. Çarpım için Fubini teoremi olan `setIntegral_prod_mul`, integrali $\int_0^1 r \, dr = \frac12$ ile $(-\pi, \pi)$ aralığının uzunluğu $2\pi$ çarpanlarına ayırır. Bu dosya Mathlib ile derlenir:
```lean
import Mathlib.Analysis.SpecialFunctions.PolarCoord
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Integral.IntervalIntegral.Basic
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic

open MeasureTheory Set Real

/-- The open unit disc in `ℝ × ℝ`, given by `x ^ 2 + y ^ 2 < 1`. -/
def disc : Set (ℝ × ℝ) := {p | p.1 ^ 2 + p.2 ^ 2 < 1}

example : ∫ p : ℝ × ℝ, disc.indicator (fun _ => (1 : ℝ)) p = π := by
  rw [← integral_comp_polarCoord_symm, polarCoord_target]
  have key : ∀ p ∈ Ioi (0 : ℝ) ×ˢ Ioo (-π) π,
      p.1 • disc.indicator (fun _ => (1 : ℝ)) (polarCoord.symm p)
        = (Iio (1 : ℝ)).indicator id p.1 * 1 := by
    rintro ⟨r, θ⟩ ⟨hr, -⟩
    have hr : 0 < r := hr
    have h : (r * cos θ) ^ 2 + (r * sin θ) ^ 2 = r ^ 2 := by
      nlinarith [sin_sq_add_cos_sq θ]
    by_cases h1 : r < 1
    · have : (r * cos θ, r * sin θ) ∈ disc := by
        show (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_mem this, h1]
    · have : (r * cos θ, r * sin θ) ∉ disc := by
        show ¬ (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_notMem this, h1]
  rw [setIntegral_congr_fun (measurableSet_Ioi.prod measurableSet_Ioo) key,
    Measure.volume_eq_prod,
    setIntegral_prod_mul (fun r : ℝ => (Iio (1 : ℝ)).indicator id r) (fun _ : ℝ => (1 : ℝ))]
  rw [setIntegral_indicator measurableSet_Iio, Ioi_inter_Iio, ← integral_Ioc_eq_integral_Ioo,
    ← intervalIntegral.integral_of_le zero_le_one, integral_id]
  simp [volume_real_Ioo_of_le (by linarith [pi_pos] : -π ≤ π)]
  ring
```
`Measure.volume_eq_prod` adımı gereklidir, çünkü `ℝ × ℝ` üzerindeki ölçü `volume` olarak yazılır, `setIntegral_prod_mul` ise çarpım ölçüsü için ifade edilmiştir.
:::

::: solution exr:cov-full-proof
1. $M$, $|h|$ için bir sınır olsun ve $\varepsilon > 0$ alın. $h$'yi 0 ile, $D$'yi iç bölgesinde içeren bir $Q$ kutusuna genişletin. $\partial D$'nin içeriği sıfır olduğundan, küçük $s$ için ızgaranın $\partial D$ ile kesişen küplerinin toplam hacmi $\varepsilon$'dan küçüktür. Bunu görmek için $\partial D$'yi toplam hacmi $\varepsilon/2$'den küçük sonlu sayıda açık kutuyla örtün ve $s$'yi, $\partial D$'nin bu kutuların birleşiminin tümleyenine uzaklığının $\sqrt n$'ye bölümünden küçük alın. $D$ ile kesişen bir küp ya $D$'nin içinde yer alır ya da $\partial D$ ile kesişir. İçerideki küplerde $h$ düzgün süreklidir, dolayısıyla küçük $s$ için bunların her birinde $\sup_C h - h \le \varepsilon$ olur. Böylece $S_s$, $\int_D h$'den iç küplerde en çok $\varepsilon \, v(Q)$, diğerlerinde en çok $2M\varepsilon$ kadar farklıdır.
2. Bir difeomorfizma, $U$'dan $V$ açık kümesine bir homeomorfizmadır, bu yüzden $U$'nun açık alt kümelerini açık kümelere götürür. Dolayısıyla $D$'nin içini $\boldsymbol{\Phi}(D)$'nin içine götürür. $\boldsymbol{\Phi}(D)$ kompakttır, yani kapalıdır ve $\boldsymbol{\Phi}$ birebir olduğundan $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D) \setminus \operatorname{int} \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D \setminus \operatorname{int} D) = \boldsymbol{\Phi}(\partial D)$ olur.
3. @eq:cov-linear-volume ile $v\big( T(C) \big) = |\det T| \, v(C)$. $\mathbf{p}$ kadar kaydırma her kutuyu aynı kenar uzunluklarına sahip bir kutuya götürür. Böylece bir kutu bölüntüsünü kaydırılmış kutunun bölüntüsüne götürür; kaydırılmış gösterge fonksiyonunun alt ve üst toplamları aynı kalır ve hacim değişmez.
4. @sec:cov-theorem içindeki @thm:change-of-variables ispatı üç adımdan oluşur ve madde 1 tek eksiği tamamlar. $f \ge 0$ için $D$'yi kenarı $s$ olan ızgara küpleri $C$ ile örtün. @lem:cov-near-parallelogram gereğince $\boldsymbol{\Phi}(C)$, $\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C' - \mathbf{c})$ kümesinde yer alır; burada $C'$, aynı $\mathbf{c}$ merkezli ve kenarı $(1 + \varepsilon)s$ olan küptür. Madde 3 gereğince hacmi en çok $(1 + \varepsilon)^n |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C)$'dir. Küpler üzerinde $\sup_{\boldsymbol{\Phi}(C)} f$ ile bu sınırın çarpımlarını toplayın ve önce $s \to 0$, sonra $\varepsilon \to 0$ alın. $h = (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$ için uygulanan madde 1 ve $\det J_{\boldsymbol{\Phi}}$'nin sürekliliği bunu @eq:cov-half eşitsizliğine götürür. Ters eşitsizlik, $\boldsymbol{\Phi}^{-1}$ ve $(f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$ fonksiyonu için @eq:cov-half ile, $\det J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \det J_{\boldsymbol{\Phi}}(\mathbf{u}) = 1$ zincir kuralı sayesinde elde edilir. Madde 2 ve @lem:cov-lipschitz-content-zero, $\boldsymbol{\Phi}(D)$'nin Jordan ölçülebilir olduğunu gösterir. Her işaretten $f$ için bir sabit ekleyin.
5. Görüntü $\boldsymbol{\Phi}(D) = [-1, 1]^2$ olup alanı 4'tür ve $\iint_D |3u^2| \, du \, dv = 2 \cdot 2 = 4$. $D$'yi $D_1 = [-1, 0] \times [-1, 1]$ ve $D_2 = [0, 1] \times [-1, 1]$ olarak kesin. Her parçanın iç bölgesinde $u \ne 0$'dır, bu yüzden $\boldsymbol{\Phi}$ birebirdir ve $\det J_{\boldsymbol{\Phi}} = 3u^2 \ne 0$'dır; @cor:cov-boundary, @eq:cov-formula eşitliğini $D_1$ ve $D_2$ üzerinde verir. $\boldsymbol{\Phi}(D_1)$ ve $\boldsymbol{\Phi}(D_2)$ içeriği sıfır olan bir doğru parçasında kesişir, bu yüzden iki formül toplanarak $D$ üzerindeki formülü verir.
:::

::: hint exr:cov-ball-recursion
Madde 2'de $I_n = \frac{n-1}{n} I_{n-2}$ özyinelemesi, N1'deki gibi kısmi integrasyondan gelir. Madde 3'te ilk iki durumu kontrol edin ve 2'şer adımlı tümevarım kullanın.
:::

::: hint exr:cov-gaussian-matrix
Madde 2'de, $\mathbf{y}$'de doğrusal olan terimi ortadan kaldıran bir $\mathbf{x} = \mathbf{y} + \mathbf{c}$ kaydırması arayın. Madde 3'te $A$ matrisi $\frac12 \Sigma^{-1}$'dir.
:::

::: hint exr:cov-improper
Pozitif bir fonksiyon için daireler ya da yuvarlar üzerindeki limit integrali verir. Madde 3 için biri $E$'nin içinde, biri $E$'yi içeren iki dilim bulun.
:::

::: hint exr:cov-full-proof
Madde 1'de, $D$ ile kesişen ama $D$'nin içinde yer almayan bir küp $\partial D$ ile kesişir. Madde 2'de bir difeomorfizma açık kümeleri açık kümelere götürür.
:::
