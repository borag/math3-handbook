---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/01-fourier-series/exercises.md
source_hash: "f8510ea9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fser-de-moivre {level=1}
$\cos \theta$ ve $\sin \theta$'yı $e^{\pm i \theta}$ ile yazın ve $\cos^2 \theta$ ile $\sin^3 \theta$'nın katsayılarını bulun. Buradan $\sin^3 \theta = \frac14 (3 \sin \theta - \sin 3\theta)$ olduğunu çıkarın.
:::

::: exercise exr:fser-pulse {level=1}
$0 < a < \pi$ ve $[-\pi, \pi]$ üzerinde $f = \mathbf{1}_{[-a, a]}$ olsun.

1. $\hat f(0) = a/\pi$ ve $n \ne 0$ için $\hat f(n) = \sin(n a)/(\pi n)$ olduğunu gösterin.
2. Kare dalga hemen her yerde $2 \cdot \mathbf{1}_{[0, \pi]} - 1$'dir ve $\mathbf{1}_{[0, \pi]}$, $a = \pi/2$ olan darbenin bir ötelemesidir. @prop:fser-symmetries ile kare dalganın katsayılarını yeniden elde edin.
:::

::: exercise exr:fser-exponential {level=1}
$a \ne 0$ gerçek olsun ve $(-\pi, \pi)$ üzerinde $f(\theta) = e^{a \theta}$ fonksiyonu $2\pi$ periyoduyla genişletilsin.

1. $\hat f(n) = (-1)^n \sinh(a\pi) / \big( \pi (a - i n) \big)$ olduğunu gösterin.
2. Aynı formülü, $f' = a f$ eşitliğini ve $f$'nin $\pi$'deki sıçramasını kullanarak @eq:fser-jumps eşitliğinden türetin.
3. $|\hat f(n)|$'nin mertebesinin neden $1/|n|$ olduğunu ve daha küçük olmadığını madde 2'den açıklayın.
:::

::: exercise exr:fser-trig-poly {level=1}
$P(\theta) = \sum_{|n| \le N} c_n e^{i n \theta}$ olsun.

1. $|n| \le N$ için $\hat P(n) = c_n$, $|n| > N$ için $\hat P(n) = 0$ olduğunu ve $M \ge N$ için $S_M P = P$ olduğunu gösterin.
2. $P$'nin ancak ve ancak her $n$ için $c_{-n} = \overline{c_n}$ ise gerçek değerli olduğunu gösterin.
:::

::: exercise exr:fser-lean {level=1 lean=true}
Mathlib'li Lean'de uzunluğu $T$ olan çember `AddCircle T`, $e_n$ fonksiyonu `fourier n`'dir ve `fourierCoeff f n`, kütlesi $1$ olan ölçü için @def:fser-fourier-coefficient tanımındaki katsayıdır. $T = 2\pi$ için, `fourier n`'nin katsayılarının `Pi.single n 1` olduğunu, yani $n$'de $1$, başka her yerde $0$ olan dizi olduğunu ispatlayın. Sonra $m \ne n$'deki katsayısının $0$ olduğunu ispatlayın. Bu, @eq:fser-orthogonality eşitliğidir.
:::

::: exercise exr:fser-translate-modulate {level=2}
$f \in L^1(\mathbb{T})$ olsun.

1. $f(\theta + a)$'nın katsayılarını bulun.
2. Hemen her $\theta$ için $f(\theta + \pi) = -f(\theta)$ olmasının, ancak ve ancak çift sayı olan her $n$ için $\hat f(n) = 0$ ise sağlandığını gösterin. Bunu kare dalgada kontrol edin.
3. $k \in \mathbb{Z}$ için $f(\theta) \cos k\theta$ ve $f(\theta) \sin k\theta$ fonksiyonlarının katsayılarını bulun.
:::

::: exercise exr:fser-real-even {level=2}
$f \in L^1(\mathbb{T})$ olsun. $f$'nin ancak ve ancak her $n$ için $\hat f(-n) = \overline{\hat f(n)}$ ise hemen her yerde gerçek olduğunu gösterin. $f$'nin, hemen her $\theta$ için $f(-\theta) = f(\theta)$ anlamında, ancak ve ancak her $n$ için $\hat f(-n) = \hat f(n)$ ise çift fonksiyon olduğunu gösterin. Her ifadenin hangi yarısı @thm:fser-uniqueness teoremini gerektirir?
:::

::: exercise exr:fser-abs-sine {level=2}
1. $|\sin \theta|$ için $\hat f(0) = 2/\pi$, çift sayı olan $n \ne 0$ için $\hat f(n) = -2/\big( \pi (n^2 - 1) \big)$ ve tek sayı olan $n$ için $\hat f(n) = 0$ olduğunu gösterin.
2. Her $\theta$ için, düzgün yakınsaklıkla, $|\sin \theta| = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{\cos 2m\theta}{4m^2 - 1}$ olduğunu gösterin.
3. Buradan $\sum_{m \ge 1} 1/(4m^2 - 1) = \frac12$ sonucunu çıkarın ve bunu teleskopik toplamla kontrol edin.
:::

::: exercise exr:fser-sawtooth-leibniz {level=2}
Bölüm 2, testere dişinin serisinin her $\theta \in (-\pi, \pi)$ noktasında $\theta$'ya yakınsadığını ispatlar. Bunu varsayın.

1. @thm:fser-absolute-convergence bunu neden vermez?
2. $\theta = \pi/2$ alın ve $1 - \frac13 + \frac15 - \frac17 + \dots = \frac{\pi}{4}$ Leibniz serisini çıkarın.
:::

::: exercise exr:fser-sine-cubes {level=2}
1. @eq:fser-cosine-series eşitliğinin $0$'dan $x$'e integralini alın ve terim terim integral almayı gerekçelendirin; böylece $0 \le x \le 2\pi$ için şunu gösterin:
$$ \sum_{k = 1}^{\infty} \frac{\sin k x}{k^3} = \frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12} . $$
2. Formülü $x = \pi$'de kontrol edin.
3. $x = \pi/2$ alın ve $1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \dots = \frac{\pi^3}{32} \approx 0.9689$ olduğunu gösterin.
:::

::: exercise exr:fser-poisson-convolution {level=2}
$0 \le r, s < 1$ olsun. Her noktada $P_r * P_s = P_{rs}$ olduğunu gösterin. Buradan $g \in L^1(\mathbb{T})$ için $P_s * (P_r * g) = P_{rs} * g$ olduğunu çıkarın.
:::

::: exercise exr:fser-dft-square {level=2 compute=true}
@alg:fser-coefficients algoritmasını, $M$ çift sayı olmak üzere ve sıçramalarda $0$ değeriyle, kare dalgaya uygulayın.

1. Çift sayı olan $n$ için $c_n = 0$, tek sayı olan $n$ için $c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$ olduğunu gösterin; oysa $\hat f(n) = -\frac{2i}{\pi n}$'dir. Bir geometrik serinin toplamını alın.
2. $\cot x = \frac1x - \frac{x}{3} + O(x^3)$ ile, hatanın yaklaşık $2\pi n / (3 M^2)$ olduğunu gösterin.
3. Go paketinin testini $M = 1024$ ve $|n| \le 50$ için çalıştırın. En büyük hatayı ve ortaya çıktığı $n$'yi bulun ve madde 2 ile karşılaştırın.
:::

::: exercise exr:fser-riemann-lebesgue-translation {level=3}
Bu alıştırma @thm:fser-riemann-lebesgue teoreminin ikinci bir ispatını verir. $f \in L^1(\mathbb{T})$ ve $n \ne 0$ olsun.

1. @prop:fser-symmetries ile $2 \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \big( f(\theta) - f(\theta - \pi/n) \big) e^{-i n \theta} \, d\theta$ olduğunu gösterin.
2. Buradan $|\hat f(n)| \le \frac12 \lVert f - f(\cdot - \pi/n) \rVert_1$ olduğunu çıkarın ve ispatı @lem:fser-translation ile bitirin.
3. $0 < \alpha \le 1$ olmak üzere $|f(\theta) - f(\varphi)| \le C |\theta - \varphi|^\alpha$ koşulunu sağlayan $f$ için $|\hat f(n)| \le \frac{C}{2} (\pi / |n|)^\alpha$ olduğunu çıkarın.
:::

::: exercise exr:fser-convolution-proof {level=3}
@thm:fser-convolution teoreminin 3. ve 4. maddelerini ispatlayın.

1. $\varphi \mapsto \theta - \varphi$ değişken değiştirmesiyle $f * g = g * f$ olduğunu gösterin.
2. Fubini teoremiyle ve teoremin 1. maddesiyle, hemen her yerde $(f * g) * k = f * (g * k)$ olduğunu gösterin.
3. $g \in L^\infty(\mathbb{T})$ olsun. @eq:fser-convolution içindeki integralin her $\theta$ noktasında yakınsadığını, $|(f * g)(\theta) - (f * g)(\theta')| \le \lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$ olduğunu ve $\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$ olduğunu gösterin. @lem:fser-translation ile $f * g$'nin sürekli olduğunu çıkarın.
4. $g \in L^p(\mathbb{T})$ için $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$ olduğunu ispatlayın. $|f(\varphi)| \, d\varphi / 2\pi$ ölçüsü için Hölder eşitsizliğiyle, @prop:lsp-young-convolution ispatını izleyin.
:::

::: exercise exr:fser-bv-proof {level=3}
$f$'nin $[-\pi, \pi]$ üzerindeki değişimi sonlu bir $W$ sayısı ve $f(-\pi) = f(\pi)$ olsun; böylece periyodik genişlemesi, çember üzerinde ek bir sıçraması olmayan bir fonksiyondur.

1. @prop:fser-bounded-variation ispatını, $f_{K+1} = f_1$ olmak üzere $\sum_{k = 1}^{K} f_k (E_k - E_{k-1}) = \sum_{k = 1}^{K} (f_k - f_{k+1}) E_k$ döngüsel kısmi toplamasıyla yineleyin. $|\hat f(n)| \le W / (2\pi |n|)$ olduğunu çıkarın.
2. $f(0) = f(\pm\pi) = 0$ olan kare dalga için, tek sayı olan her $n$'de eşitliğin sağlandığını gösterin.
3. $g$'nin $[-\pi, \pi]$ üzerindeki değişimi, uçlarda hiçbir koşul olmadan, sonlu bir $V$ sayısı olsun. $g(\pi)$'yi $g(-\pi)$ olarak değiştirin ve @eq:fser-bv eşitsizliğini madde 1'den çıkarın.
:::

::: exercise exr:fser-odd-fourth {level=3}
1. $g$, @prop:fser-cosine-series önermesindeki fonksiyon olsun. $\lVert g \rVert_2^2$ değerini hesaplayın ve Parseval özdeşliğiyle $\sum_{n \ge 1} 1/n^4 = \pi^4/90$ olduğunu gösterin. @exr:hilb-basel-four ile karşılaştırın.
2. Buradan $\sum_{k \text{ tek}} 1/k^4 = \pi^4/96$ olduğunu çıkarın.
3. Madde 2'yi üçgen dalga için Parseval özdeşliğiyle kontrol edin.
:::

::: exercise exr:fser-heat-ring {level=4 source=fourier1822}
$f \in L^1(\mathbb{T})$ olsun ve $t > 0$ için $u(\theta, t) = \sum_{n \in \mathbb{Z}} \hat f(n) e^{-n^2 t} e^{i n \theta}$ alın.

1. Her $t_0 > 0$ için serinin ve $\theta$'ya ve $t$'ye göre her mertebeden türevlerinin serilerinin $\mathbb{T} \times [t_0, \infty)$ üzerinde düzgün yakınsadığını gösterin. $u$'nun @eq:fser-heat denklemini çözdüğünü çıkarın.
2. $|u(\theta, t) - \hat f(0)| \le 2 \lVert f \rVert_1 e^{-t} / (1 - e^{-t})$ olduğunu, dolayısıyla sıcaklığın ortalamasına yakınsadığını gösterin.
3. Fourier'nin ilk serisi, $|y| < \frac{\pi}{2}$ için $\cos y - \frac13 \cos 3y + \frac15 \cos 5y - \dots = \frac{\pi}{4}$ idi. Sol tarafın, $\frac{\pi}{2}$ kadar ötelenmiş kare dalganın serisinin $\frac{\pi}{4}$ katı olduğunu gösterin ve $[-\pi, \pi]$ üzerinde temsil ettiği fonksiyonu bulun.
:::

::: exercise exr:fser-riemann-lemma {level=4 source=riemann1867}
Lemmanın Riemann'daki biçimi, $L^1$'de yaklaşım yerine bölüntülerle çalışır. $f$, $[-\pi, \pi]$ üzerinde Riemann integrallenebilir ve $n \ge 1$ olsun.

1. $[-\pi, \pi]$'yi uzunluğu $2\pi/n$ olan $n$ tane $I_j$ aralığına ayırın; $m_j$ ve $M_j$, $f$'nin $I_j$ üzerindeki infimumu ve supremumu olsun. $\int_{I_j} \cos n \theta \, d\theta = 0$ olduğunu gösterin ve şunu çıkarın:
$$ \Big| \int_{-\pi}^{\pi} f(\theta) \cos n\theta \, d\theta \Big| \le \sum_{j = 1}^{n} (M_j - m_j) \frac{2\pi}{n} . $$
2. Buradan $\int f(\theta) \cos n\theta \, d\theta \to 0$ olduğunu ve $\sin n\theta$ için de aynısının geçerli olduğunu çıkarın.
3. Bu akıl yürütme $f(\theta) = |\theta|^{-1/2}$ için neden geçersizdir ve @thm:fser-riemann-lebesgue ispatı bu durumu nasıl kapsar?
:::
