---
title: "Çözümler"
source: content/N8-fourier-analysis/01-fourier-series/solutions.md
source_hash: "0ea7931d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fser-examples
1. $2 \cos \theta = e^{i\theta} + e^{-i\theta}$ ve $\sin 2\theta = (e^{2i\theta} - e^{-2i\theta})/(2i)$'dir. Demek ki $c_0 = 3$, $c_1 = c_{-1} = 1$, $c_2 = -1/(2i) = i/2$, $c_{-2} = -i/2$ ve $|n| > 2$ için $c_n = 0$ olur.
2. Her $\sin n\pi$ terimi $0$'dır, dolayısıyla toplam $0$'dır. Periyodik testere dişi $\theta = \pi$'de $\pi$'den $-\pi$'ye sıçrar ve seri iki yanın ortalamasını alır. $\pi$ değeri, çember üzerindeki fonksiyona değil, $[-\pi, \pi]$ kapalı aralığına aittir.
3. @eq:fser-orthogonality gereğince $u$'nun ortalaması, $t$'ye bağlı olmayan $c_0 e^{0} = c_0$ katsayısıdır. Denklem cinsinden, periyodiklik gereğince $\frac{d}{dt} \int u \, d\theta = \int u_{\theta\theta} \, d\theta = u_\theta(\pi, t) - u_\theta(-\pi, t) = 0$ olur.
:::

::: answer chk:fser-circle
1. $\theta^2$ ve $|\sin \theta|$'nın $\pm\pi$'deki değerleri eşittir, dolayısıyla genişlerler. $e^\theta$ için $e^{-\pi} \ne e^{\pi}$'dir. $\cos(\theta/2)$'nin iki uçtaki değeri $0$'dır, dolayısıyla $\pi$'de bir köşesi olan sürekli bir fonksiyona genişler.
2. Kare dalga için hemen her yerde $|f| = 1$'dir, dolayısıyla üç norm da $1$'dir. $|\theta|$ için $\lVert f \rVert_1 = \frac{1}{2\pi} \cdot \pi^2 = \frac{\pi}{2}$, $\lVert f \rVert_2^2 = \frac{1}{2\pi} \cdot \frac{2\pi^3}{3} = \frac{\pi^2}{3}$, dolayısıyla $\lVert f \rVert_2 = \pi/\sqrt3$ ve $\lVert f \rVert_\infty = \pi$ olur.
3. $f(\cdot - a)$ ile $f$, biri $0$ yakınında, biri $\pi$ yakınında olan, uzunluğu $a$ olan iki yay üzerinde farklıdır ve orada $|f(\theta - a) - f(\theta)| = 2$'dir. Demek ki $\lVert f(\cdot - a) - f \rVert_1 = \frac{1}{2\pi} \cdot 2a \cdot 2 = 2a/\pi$ olur ve bu $0$'a yakınsar.
:::

::: answer chk:fser-coefficients
1. $\cos \theta = (e_1 + e_{-1})/2$'dir, dolayısıyla modülasyon kuralı gereğince $\hat g(n) = \frac12 \big( \hat f(n - 1) + \hat f(n + 1) \big)$ olur.
2. $\hat f(0) = \frac{1}{2\pi} \int_0^{2\pi} \theta \, d\theta = \pi$'dir. $n \ne 0$ için kısmi integrasyon $\int_0^{2\pi} \theta e^{-i n \theta} \, d\theta = 2\pi / (-i n)$ verir, dolayısıyla $\hat f(n) = i/n$ olur. A2'deki testere dişi $(\pi - f)/2$'dir; katsayıları, @ex:cip-sawtooth örneğindeki gibi, $0$ ve $-i/(2n)$'dir.
3. $\theta^2$ gerçektir, dolayısıyla $\hat f(-n) = \overline{\hat f(n)}$'dir; çift fonksiyondur, dolayısıyla yansıma kuralı gereğince $\hat f(-n) = \hat f(n)$'dir. İkisi birlikte, katsayıların gerçek olduğunu ve $\hat f(-n) = \hat f(n)$ olduğunu verir. $n \ne 0$ için $2(-1)^n/n^2$'dirler.
:::

::: answer chk:fser-decay
1. $f(\pm\pi) = 0$'dır ve $f'(\theta) = \pi^2 - 3\theta^2$ için $f'(\pm\pi) = -2\pi^2$'dir, dolayısıyla $f$, $\mathbb{T}$ üzerinde $C^1$'dir. $f'$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$'dir; $f'' = -6\theta$, testere dişinin $-6$ katıdır. $k = 2$ ile @prop:fser-decay gereğince $\hat f(n) = \widehat{f''}(n) / (i n)^2 = -6 (-1)^n i / (n \cdot (-n^2)) = 6 (-1)^n i / n^3$ olur.
2. Hayır. $f \in C^2(\mathbb{T})$ için $k = 2$ ile @prop:fser-decay, $\sum n^4 |\hat f(n)|^2 < \infty$ verir. Ama $n^4 / (1 + n^2)^2 \to 1$'dir, dolayısıyla bu toplam $1/(1 + n^2)$ için ıraksar. @eq:fser-decay sınırı tek başına buna karar vermez.
3. $|\theta|$, $\pi$'den $0$'a iner ve $\pi$'ye çıkar, dolayısıyla $V = 2\pi$'dir ve sınır $2/|n|$'dir. Gerçek katsayıların büyüklüğü, tek sayı olan $n$ için $2/(\pi n^2)$, çift sayı olan $n \ne 0$ için $0$'dır. Sınırın mertebesi yanlıştır, çünkü üçgen dalganın sıçraması yoktur.
:::

::: answer chk:fser-riemann-lebesgue
1. $\hat f(0) = \frac14$'tür ve $n \ne 0$ için $\hat f(n) = \frac{1}{2\pi} \int_0^{\pi/2} e^{-i n \theta} \, d\theta = \frac{1 - e^{-i n \pi/2}}{2\pi i n}$ olur. Büyüklüğü en çok $1/(\pi |n|)$'dir ve bu $0$'a yakınsar.
2. Evet: $\int_{-\pi}^{\pi} |\theta|^{-1/2} \, d\theta = 4\sqrt\pi$'dir, dolayısıyla $\lVert f \rVert_1 = 2/\sqrt\pi$ olur. $f$ sınırsız olduğu ve @eq:fser-decay sınırı uygulanamadığı hâlde, lemma $\hat f(n) \to 0$ verir.
3. Hayır. Lemma her $f \in L^1(\mathbb{T})$ için $\hat f(n) \to 0$ verir.
:::

::: answer chk:fser-convolution
1. $e_m * f = \hat f(m) e_m$'dir. Kare dalga için $\hat f(2) = 0$ ve $\hat f(1) = 2/(\pi i)$'dir, dolayısıyla $e_2 * f = 0$ ve $e_1 * f = \frac{2}{\pi i} e_1$ olur.
2. @eq:fser-orthogonality gereğince $S_M f$, katsayıları $|n| \le M$ için $\hat f(n)$, öteki $n$'ler için $0$ olan trigonometrik polinomdur. $S_N$, $|n| \le N$ olan katsayıları tutar. Geriye $|n| \le \min(N, M)$ için $\hat f(n)$ kalır ve bu $S_{\min(N, M)} f$'dir.
3. $\widehat{f * f}(n) = \hat f(n)^2$'dir; bu, tek sayı olan $n$ için $(2/(\pi i n))^2 = -4/(\pi^2 n^2)$, $n = 0$ dahil çift sayı olan $n$ için $0$'dır. Üçgen dalganın katsayıları $0$'da $\pi/2$, tek sayı olan $n$'de $-2/(\pi n^2)$'dir. Demek ki $f * f$ ile $\frac{2}{\pi} |\theta| - 1$'in katsayıları aynıdır. İkisi de süreklidir ($f * f$ için @thm:fser-convolution teoreminin 4. maddesi gereğince), dolayısıyla @thm:fser-uniqueness gereğince her yerde $f * f = \frac{2}{\pi} |\theta| - 1$ olur. $\theta = 0$'da iki taraf da $-1$'dir.
:::

::: answer chk:fser-partial-sums
1. $x = \pi$'de $\sum (-1)^k / k^2 = -\pi^2/12$ olur. Demek ki $\sum (-1)^{k+1} / k^2 = \pi^2/12$'dir.
2. Değerlerinden: tek sayı olan $n$ için $|\hat f(n)| = 2/(\pi |n|)$'dir ve $\sum_{k \text{ tek}} 1/k$ ıraksar. Sıçramadan: katsayılar toplanabilir olsaydı, @thm:fser-absolute-convergence gereğince sürekli bir fonksiyon bulunurdu ve $f$ hemen her yerde ona eşit olurdu. $(-\pi, 0)$ üzerinde $-1$'e ve $(0, \pi)$ üzerinde $1$'e eşit olan bir fonksiyon böyle değildir.
3. $\theta^2$'nin katsayıları $2(-1)^n/n^2$'dir, toplanabilirdir. $|\sin \theta|$'nın çift sayı olan $n$'deki katsayıları $-2/(\pi(n^2 - 1))$'dir, toplanabilirdir (@exr:fser-abs-sine). Testere dişinin katsayıları $(-1)^n i/n$'dir, toplanabilir değildir ve fonksiyonun bir sıçraması vardır.
:::

## Alıştırmalar

::: solution exr:fser-de-moivre
$\cos \theta = (e^{i\theta} + e^{-i\theta})/2$ ve $\sin \theta = (e^{i\theta} - e^{-i\theta})/(2i)$'dir. O zaman $\cos^2 \theta = \frac14 e^{2i\theta} + \frac12 + \frac14 e^{-2i\theta}$ olur; katsayılar $\pm 2$'de $\frac14$, $0$'da $\frac12$'dir. Küp alındığında şu elde edilir:
$$ \sin^3 \theta = \frac{e^{3i\theta} - 3 e^{i\theta} + 3 e^{-i\theta} - e^{-3i\theta}}{(2i)^3} , $$
ve $1/(2i)^3 = i/8$'dir. Katsayılar $c_3 = i/8$, $c_1 = -3i/8$, $c_{-1} = 3i/8$ ve $c_{-3} = -i/8$'dir. $\frac34 \sin \theta - \frac14 \sin 3\theta$ fonksiyonunun katsayıları $1$'de $\frac34 \cdot \frac{1}{2i} = -\frac{3i}{8}$, $3$'te $-\frac14 \cdot \frac{1}{2i} = \frac{i}{8}$, $-1$ ve $-3$'te ise bunların eşlenikleridir. İki trigonometrik polinomun katsayıları aynıdır, dolayısıyla polinomlar eşittir.
:::

::: solution exr:fser-pulse
1. $\hat f(0) = \frac{1}{2\pi} \cdot 2a = a/\pi$'dir. $n \ne 0$ için şu geçerlidir:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-a}^{a} e^{-i n \theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{e^{-i n a} - e^{i n a}}{-i n} = \frac{\sin n a}{\pi n} . $$
2. $p$, $a = \pi/2$ olan darbe olmak üzere $\mathbf{1}_{[0, \pi]}(\theta) = p(\theta - \pi/2)$'dir. Öteleme kuralı gereğince katsayıları $0$'da $\frac12$, $n \ne 0$ için $e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$'dir. $2 \cdot \mathbf{1}_{[0, \pi]} - 1$ kare dalgasının katsayısı $0$'da $2 \cdot \frac12 - 1 = 0$, $n \ne 0$ için $2 e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$'dir. Bu, çift sayı olan $n$ için $0$'dır. Tek sayı olan $n = 2m + 1$ için $e^{-i n \pi/2} = (-i)^n = (-1)^m (-i)$ ve $\sin(n\pi/2) = (-1)^m$'dir, dolayısıyla çarpım $-i$'dir. Katsayı, @ex:fser-three-waves örneğindeki gibi $-2i/(\pi n) = 2/(\pi i n)$'dir.
:::

::: solution exr:fser-exponential
1. $e^{\pm i n \pi} = (-1)^n$ olduğundan şu elde edilir:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{(a - i n)\theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{(-1)^n (e^{a\pi} - e^{-a\pi})}{a - i n} = \frac{(-1)^n \sinh(a\pi)}{\pi (a - i n)} . $$
2. $f$, $[-\pi, \pi]$ üzerinde $C^1$'dir ve $t_1 = \pi$'de tek bir sıçraması vardır: $J = f(-\pi^+) - f(\pi^-) = e^{-a\pi} - e^{a\pi} = -2 \sinh(a\pi)$. $f' = a f$ olduğundan @eq:fser-jumps içindeki integral $2\pi a \hat f(n)$'dir. Demek ki $n \ne 0$ için şu geçerlidir:
$$ 2\pi \hat f(n) = \frac{1}{i n} \big( -2 \sinh(a\pi) (-1)^n + 2\pi a \hat f(n) \big) . $$
$i n$ ile çarpın ve terimleri toplayın: $2\pi \hat f(n) (i n - a) = -2 (-1)^n \sinh(a\pi)$, bu da madde 1'dir. $n = 0$ için madde 1 doğrudan bir integraldir.
3. Madde 2'de $2\pi a \hat f(n)$ integral terimi $0$'a yakınsar, dolayısıyla $|n \hat f(n)| \to |J|/(2\pi) = \sinh(|a|\pi)/\pi \ne 0$ olur. Sıçrama, mertebenin $1/|n|$ olmasını zorunlu kılar. Madde 1 de bunu gösterir: $|\hat f(n)| = \sinh(|a|\pi) / (\pi \sqrt{a^2 + n^2})$.
:::

::: solution exr:fser-trig-poly
1. @eq:fser-orthogonality gereğince $\hat P(n) = \sum_{|m| \le N} c_m \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta$'dır; bu, $|n| \le N$ ise $c_n$, değilse $0$'dır. $M \ge N$ için $S_M P = \sum_{|n| \le M} \hat P(n) e_n = \sum_{|n| \le N} c_n e_n = P$ olur.
2. $\overline{P} = \sum \overline{c_n} e_{-n} = \sum \overline{c_{-n}} e_n$'dir. Madde 1 gereğince iki trigonometrik polinom ancak ve ancak katsayıları aynıysa eşittir. Demek ki $P = \overline{P}$, ancak ve ancak her $n$ için $c_n = \overline{c_{-n}}$ ise sağlanır.
:::

::: solution exr:fser-lean
`fourierCoeff_fourier`, birinci iddiayı `Fact (0 < T)` örneğiyle gelen her $T > 0$ periyodu için ifade eder. Bu içe aktarmayla Lean, $T = 2\pi$ için böyle bir örnek bulamaz; bu yüzden dosya onu `Real.two_pi_pos`'tan sağlar. İkinci iddia, `Pi.single n 1`'in $m \ne n$'deki değerini `Pi.single_eq_of_ne` ile hesaplar.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (n : ℤ) :
    fourierCoeff (T := 2 * π) (fourier n) = Pi.single n 1 :=
  fourierCoeff_fourier n

example (n m : ℤ) (h : m ≠ n) :
    fourierCoeff (T := 2 * π) (fourier n) m = 0 := by
  rw [fourierCoeff_fourier]
  exact Pi.single_eq_of_ne h 1
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:fser-translate-modulate
1. $f(\theta + a) = f(\theta - (-a))$'dır, dolayısıyla katsayıları $e^{i n a} \hat f(n)$'dir.
2. Madde 1 gereğince $g(\theta) = f(\theta + \pi)$ için $\hat g(n) = (-1)^n \hat f(n)$'dir. Hemen her yerde $g = -f$ ise $(-1)^n \hat f(n) = -\hat f(n)$'dir, dolayısıyla çift sayı olan $n$ için $\hat f(n) = 0$ olur. Tersine, çift sayı olan $n$ için $\hat f(n) = 0$ ise her $n$ için $\hat g(n) = -\hat f(n)$'dir ve @thm:fser-uniqueness gereğince hemen her yerde $g = -f$ olur. Kare dalga için $\theta \in (-\pi, 0)$ ise $\operatorname{sign}(\theta + \pi) = 1 = -\operatorname{sign} \theta$'dır ve $(0, \pi)$ üzerinde de aynısı geçerlidir. Çift numaralı katsayıları $0$'dır.
3. $\cos k\theta = (e_k + e_{-k})/2$ ve $\sin k\theta = (e_k - e_{-k})/(2i)$'dir. Modülasyon kuralı gereğince $f \cos k\theta$'nın katsayıları $\frac12 \big( \hat f(n - k) + \hat f(n + k) \big)$, $f \sin k\theta$'nınkiler $\frac{1}{2i} \big( \hat f(n - k) - \hat f(n + k) \big)$'dir.
:::

::: solution exr:fser-real-even
$f$ hemen her yerde gerçekse $f = \overline{f}$'dir ve eşlenik alma kuralı $\hat f(n) = \overline{\hat f(-n)}$ verir. Tersine, her $n$ için $\hat f(-n) = \overline{\hat f(n)}$ ise $\overline{f}$'nin katsayıları $\overline{\hat f(-n)} = \hat f(n)$'dir. Demek ki $f - \overline{f}$'nin bütün katsayıları $0$'dır ve @thm:fser-uniqueness gereğince hemen her yerde $f = \overline{f}$ olur.

$f$ çift fonksiyonsa yansıma kuralı $\hat f(n) = \hat f(-n)$ verir. Tersine, $\hat f(-n) = \hat f(n)$ ise $g(\theta) = f(-\theta)$ için $\hat g(n) = \hat f(-n) = \hat f(n)$'dir ve @thm:fser-uniqueness gereğince hemen her yerde $g = f$ olur. İki ifadede de katsayılardan fonksiyona giden yarı (“ise”) tekliği gerektirir; fonksiyondan katsayılara giden yarı (“ancak”) bir değişken değiştirmedir.
:::

::: solution exr:fser-abs-sine
1. $f$ çift fonksiyondur, dolayısıyla $\hat f(n) = \frac{1}{\pi} \int_0^\pi \sin\theta \cos n\theta \, d\theta$'dır ve $\sin \theta \cos n\theta = \frac12 \big( \sin(1 + n)\theta + \sin(1 - n)\theta \big)$'dır. $k \ne 0$ için $\int_0^\pi \sin k\theta \, d\theta = (1 - (-1)^k)/k$'dir. Çift sayı olan $n$ için $1 \pm n$ sayılarının ikisi de tek sayıdır ve şu elde edilir:
$$ \hat f(n) = \frac{1}{\pi} \Big( \frac{1}{1 + n} + \frac{1}{1 - n} \Big) = \frac{2}{\pi (1 - n^2)} = -\frac{2}{\pi (n^2 - 1)} . $$
$n = 0$'da bu $2/\pi$'dir. Tek sayı olan $n$ için $1 \pm n$ sayılarının ikisi de çift sayıdır ve her integral $0$'dır; $n = \pm 1$ için bunlardan biri $\int_0^\pi \sin 0 = 0$'dır.
2. $f$, $\mathbb{T}$ üzerinde süreklidir ve $\sum_{n \text{ çift}} 2/(\pi |n^2 - 1|) < \infty$'dur. @thm:fser-absolute-convergence gereğince $S_N f \to f$ yakınsaması düzgündür. $n = \pm 2m$'deki terimler birleşip $2 \hat f(2m) \cos 2m\theta = -\frac{4}{\pi} \frac{\cos 2m\theta}{4m^2 - 1}$ verir.
3. $\theta = 0$'da $0 = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{1}{4m^2 - 1}$ olur, dolayısıyla toplam $\frac12$'dir. Teleskopik olarak $\frac{1}{4m^2 - 1} = \frac12 \big( \frac{1}{2m - 1} - \frac{1}{2m + 1} \big)$'dir ve $\frac12 \big( 1 - \frac{1}{2M + 1} \big)$ kısmi toplamları $\frac12$'ye yakınsar.
:::

::: solution exr:fser-sawtooth-leibniz
1. $(-1)^n i/n$ katsayıları için $\sum 1/|n| = \infty$'dur. Hatta hiçbir teorem düzgün yakınsaklık veremez: kısmi toplamlar süreklidir, $\mathbb{T}$ üzerindeki testere dişinin ise $\pi$'de bir sıçraması vardır.
2. $\theta = \pi/2$'de $\sin(n\pi/2)$ terimi, çift sayı olan $n$ için $0$, $n = 2m + 1$ için $(-1)^m$'dir; bu durumda $(-1)^{n+1} = 1$'dir. Demek ki $2 \sum (-1)^{n+1} \sin(n\pi/2)/n$'nin kısmi toplamları, $1 - \frac13 + \frac15 - \dots$ serisininkilerin iki katıdır ve $\pi/2$'ye yakınsar. Leibniz serisinin toplamı $\pi/4$'tür.
:::

::: solution exr:fser-sine-cubes
1. @eq:fser-cosine-series ile verilen seri, $\sum 1/k^2$ ile M-testi gereğince $[0, 2\pi]$ üzerinde düzgün yakınsar. @thm:uniform-limit-integral gereğince $[0, x]$ üzerinde terim terim integral alabiliriz ve $\int_0^x \cos k t \, dt = \sin(k x)/k$'dir. Sağ tarafın integrali $\frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12}$'dir.
2. $x = \pi$'de sol taraf $0$, sağ taraf $\pi^3 \big( \frac16 - \frac14 + \frac{1}{12} \big) = 0$'dır.
3. $x = \pi/2$'de $\sin(k\pi/2)$, çift sayı olan $k$ için $0$, $k = 2m + 1$ için $(-1)^m$'dir. Sağ taraf $\frac{\pi^3}{12} - \frac{\pi^3}{16} + \frac{\pi^3}{96} = \frac{(8 - 6 + 1)\pi^3}{96} = \frac{\pi^3}{32} \approx 0.9689$'dur.
:::

::: solution exr:fser-poisson-convolution
@thm:fser-convolution teoreminin 2. maddesi ve @prop:fser-poisson-coefficients gereğince $\widehat{P_r * P_s}(n) = r^{|n|} s^{|n|} = (rs)^{|n|} = \hat P_{rs}(n)$'dir. Demek ki @thm:fser-uniqueness gereğince hemen her yerde $P_r * P_s = P_{rs}$ olur. İki taraf da süreklidir: $P_{rs}$ kapalı biçimi gereğince, $P_r * P_s$ ise $P_s$ sınırlı olduğundan 4. madde gereğince. Bir noktada farklı olan iki sürekli fonksiyon, ölçüsü pozitif olan bir açık yay üzerinde farklıdır. Demek ki her yerde eşittirler.

$g \in L^1(\mathbb{T})$ için hem $P_s * (P_r * g)$'nin hem de $P_{rs} * g$'nin katsayıları $s^{|n|} r^{|n|} \hat g(n) = (rs)^{|n|} \hat g(n)$'dir. @thm:fser-uniqueness gereğince hemen her yerde eşittirler; ikisi de 4. madde gereğince sürekli olduğundan (sınırlı çarpanın ikinci sırada durmasına izin veren 3. maddeyle birlikte) her yerde eşittirler.
:::

::: solution exr:fser-dft-square
1. $\theta_j = 2\pi j/M$ ile örnekler, $j = 0$ ve $j = M/2$'de $0$, $1 \le j < M/2$ için $1$ ve $M/2 < j < M$ için $-1$'dir. $z = e^{-2\pi i n/M}$ alın; o zaman $z^{M/2} = (-1)^n$ olur. İkinci aralık $M/2$ kadar kaydırıldığında şu elde edilir:
$$ c_n = \frac{1}{M} \big( 1 - (-1)^n \big) \sum_{j = 1}^{M/2 - 1} z^j . $$
Bu, çift sayı olan $n$ için $0$'dır. Tek sayı olan $n$ için $z \ne 1$ ve $z^{M/2} = -1$'dir, dolayısıyla geometrik toplam $(z - z^{M/2})/(1 - z) = (1 + z)/(1 - z)$'dir. $z = e^{-i\alpha}$ ve $\alpha = 2\pi n/M$ ile
$$ \frac{1 + z}{1 - z} = \frac{e^{i\alpha/2} + e^{-i\alpha/2}}{e^{i\alpha/2} - e^{-i\alpha/2}} = -i \cot \frac{\alpha}{2} , $$
olur, dolayısıyla $c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$'dir. Kare dalga için $\hat f(n) = 2/(\pi i n) = -2i/(\pi n)$'dir.
2. $x = \pi n/M$ ile $\frac{2}{M} \cot x = \frac{2}{\pi n} - \frac{2\pi n}{3 M^2} + O(n^3/M^4)$ olur. Demek ki $c_n - \hat f(n) = \frac{2\pi i n}{3 M^2} + O(n^3/M^4)$'tür ve büyüklüğü yaklaşık $2\pi |n| / (3 M^2)$'dir.
3. Test, en büyük hatayı $|n| \le 50$ olan en büyük tek sayı $|n|$'de, yani $n = \pm 49$'da, $9.8 \cdot 10^{-5}$ olarak bulur. Madde 2, $2\pi \cdot 49 / (3 \cdot 1024^2) \approx 9.79 \cdot 10^{-5}$ verir. Hata $n$ ile doğrusal olarak büyür; bu, yamuk kuralının bir sıçramadaki sapmasıdır.
:::

::: solution exr:fser-riemann-lebesgue-translation
1. Öteleme kuralı gereğince $g(\theta) = f(\theta - \pi/n)$ için $\hat g(n) = e^{-i n \pi/n} \hat f(n) = -\hat f(n)$'dir. Demek ki $\hat f(n) - \hat g(n) = 2 \hat f(n)$'dir ve sol taraf, $f - g$'nin $n$'deki katsayısı, yani gösterilen integraldir.
2. $f - g$'ye uygulanan @eq:fser-coefficient-bound gereğince $2 |\hat f(n)| \le \lVert f - f(\cdot - \pi/n) \rVert_1$'dir. $|n| \to \infty$ iken $\pi/n \to 0$ olur ve $p = 1$ ile @lem:fser-translation, sağ tarafın $0$'a yakınsamasını sağlar.
3. Her $\theta$ için $|f(\theta) - f(\theta - \pi/n)| \le C (\pi/|n|)^\alpha$'dır. Demek ki $\lVert f - f(\cdot - \pi/n) \rVert_1 \le C (\pi/|n|)^\alpha$ olur ve madde 2, $|\hat f(n)| \le \frac{C}{2} (\pi/|n|)^\alpha$ verir.
:::

::: solution exr:fser-convolution-proof
1. @eq:fser-convolution integralinin mutlak yakınsadığı bir $\theta$ sabitleyin ve $\psi = \theta - \varphi$ alın. Yeni $[\theta - \pi, \theta + \pi]$ aralığının uzunluğu $2\pi$'dir, dolayısıyla @eq:fser-shift gereğince şu elde edilir:
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\psi) \, g(\theta - \psi) \, d\psi = (g * f)(\theta) . $$
2. Tonelli teoremi ve @eq:fser-shift gereğince şu geçerlidir:
$$ \frac{1}{(2\pi)^3} \int \int \int |f(\theta - \varphi - \psi)| \, |g(\psi)| \, |k(\varphi)| \, d\psi \, d\varphi \, d\theta = \lVert f \rVert_1 \lVert g \rVert_1 \lVert k \rVert_1 < \infty . $$
Demek ki hemen her $\theta$ için $(\psi, \varphi) \mapsto f(\theta - \varphi - \psi) g(\psi) k(\varphi)$ fonksiyonu integrallenebilirdir. Teoremin 1. maddesi $f * g \in L^1(\mathbb{T})$ verir ve böyle $\theta$ için şu geçerlidir:
$$ \big( (f * g) * k \big)(\theta) = \frac{1}{(2\pi)^2} \int \int f(\theta - \varphi - \psi) g(\psi) k(\varphi) \, d\psi \, d\varphi . $$
İç integralde $\chi = \psi + \varphi$ alın ve @eq:fser-shift eşitliğini kullanın. Sonra Fubini teoremi sırayı değiştirir:
$$ \frac{1}{(2\pi)^2} \int f(\theta - \chi) \int g(\chi - \varphi) k(\varphi) \, d\varphi \, d\chi = \frac{1}{2\pi} \int f(\theta - \chi) (g * k)(\chi) \, d\chi = \big( f * (g * k) \big)(\theta) . $$
3. Her $\theta$ için, hemen her $\varphi$'de $|f(\theta - \varphi) g(\varphi)| \le \lVert g \rVert_\infty |f(\theta - \varphi)|$'dir ve @eq:fser-shift gereğince $\frac{1}{2\pi} \int |f(\theta - \varphi)| \, d\varphi = \lVert f \rVert_1$'dir. Demek ki integral yakınsar ve $|(f * g)(\theta)| \le \lVert f \rVert_1 \lVert g \rVert_\infty$ olur. Sonra şu elde edilir:
$$ |(f * g)(\theta) - (f * g)(\theta')| \le \frac{\lVert g \rVert_\infty}{2\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi) - f(\theta' - \varphi)| \, d\varphi . $$
$u = \theta' - \varphi$ ile integrant $|f(u + (\theta - \theta')) - f(u)|$'dur, dolayısıyla sağ taraf $\lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$'dur. $\theta' \to \theta$ iken @lem:fser-translation gereğince $0$'a yakınsar.
4. $p = 1$ için bu, madde 1; $p = \infty$ için madde 3'tür. $1 < p < \infty$ olsun ve $\mu$, kütlesi $\lVert f \rVert_1$ olan $|f(\varphi)| \, d\varphi / 2\pi$ ölçüsü olsun. Teoremin 3. maddesi gereğince $|(f * g)(\theta)| \le \int |g(\theta - \varphi)| \, d\mu(\varphi)$'dir ve $1$ ile $|g(\theta - \cdot)|$ için Hölder eşitsizliği gereğince şu elde edilir:
$$ |(f * g)(\theta)|^p \le \lVert f \rVert_1^{p - 1} \int |g(\theta - \varphi)|^p \, d\mu(\varphi) . $$
$d\theta/2\pi$ ile $\theta$ üzerinden integral alın ve Tonelli teoremi ile @eq:fser-shift eşitliğini kullanın: $\lVert f * g \rVert_p^p \le \lVert f \rVert_1^{p - 1} \lVert g \rVert_p^p \lVert f \rVert_1$.
:::

::: solution exr:fser-bv-proof
1. İspattaki gibi, $E_0 = E_K$ ile $R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$ olsun. O zaman şu geçerlidir:
$$ R = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 0}^{K - 1} f_{k+1} E_k = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 1}^{K} f_{k+1} E_k , $$
çünkü $f_1 E_0$ terimi $f_{K+1} E_K$'ye eşittir. Demek ki $|R| \le \frac{1}{|n|} \sum_{k = 1}^{K} |f_k - f_{k+1}|$ olur. Son terim $|f(\pi) - f(\theta_1)| = |f(-\pi) - f(\theta_1)|$'dir, dolayısıyla toplam $-\pi < \theta_1 < \dots < \theta_K = \pi$ bölüntüsü üzerinden alınır ve en çok $W$'dir. İspattaki Riemann toplamı kestirimi değişmez ve $2\pi |\hat f(n)| \le W/|n|$ olur.
2. $f(0) = f(\pm\pi) = 0$ ile değişim $1 + 2 + 1 = 4$'tür: $-\pi$'de $0$'dan $-1$'e, $0$ üzerinden geçerek $-1$'den $1$'e ve $\pi$'de $1$'den $0$'a. Demek ki $W/(2\pi |n|) = 2/(\pi |n|)$'dir ve bu, tek sayı olan $n$ için $|\hat f(n)|$'dir.
3. $[-\pi, \pi)$ üzerinde $\tilde g = g$ ve $\tilde g(\pi) = g(-\pi)$ olsun. Katsayıları $g$'ninkilerle aynıdır. $\tilde g$'nin $[-\pi, \pi]$'nin bir bölüntüsü üzerindeki değişim toplamında yalnızca son terim, en çok $|g(\pi) - g(-\pi)| \le V$ kadar değişir. Demek ki $\tilde g$'nin değişimi için $W \le 2V$'dir ve madde 1, $|\hat g(n)| \le 2V/(2\pi |n|) = V/(\pi |n|)$ verir.
:::

::: solution exr:fser-odd-fourth
1. $u = x - \pi$ ile, $|u| \le \pi$ için $g = \frac{u^2}{4} - \frac{\pi^2}{12}$ olur. O zaman şu elde edilir:
$$ \int_{-\pi}^{\pi} \Big( \frac{u^4}{16} - \frac{\pi^2 u^2}{24} + \frac{\pi^4}{144} \Big) du = 2\pi^5 \Big( \frac{1}{80} - \frac{1}{72} + \frac{1}{144} \Big) = \frac{2\pi^5}{180} , $$
dolayısıyla $\lVert g \rVert_2^2 = \pi^4/180$'dir. Katsayılar $0$'da $0$, öteki $n$'lerde $1/(2n^2)$'dir ve @thm:hilb-parseval, $\pi^4/180 = \sum_{n \ne 0} \frac{1}{4 n^4} = \frac12 \sum_{n \ge 1} \frac{1}{n^4}$ verir. Demek ki $\sum 1/n^4 = \pi^4/90$ olur; bu, @exr:hilb-basel-four alıştırmasındaki değerdir.
2. Çift numaralı terimler $\sum 1/(2m)^4 = \frac{1}{16} \cdot \frac{\pi^4}{90}$ verir, dolayısıyla tek numaralı terimler $\frac{15}{16} \cdot \frac{\pi^4}{90} = \frac{\pi^4}{96}$ verir.
3. $\lVert |\theta| \rVert_2^2 = \pi^2/3$'tür (@chk:fser-circle). Katsayılar $0$'da $\pi/2$, tek sayı olan $k$'de $-2/(\pi k^2)$'dir. Parseval, $\frac{\pi^2}{3} = \frac{\pi^2}{4} + 2 \sum_{k \text{ tek}, k > 0} \frac{4}{\pi^2 k^4}$ verir, dolayısıyla $\sum_{k \text{ tek}} 1/k^4 = \frac{\pi^2}{12} \cdot \frac{\pi^2}{8} = \frac{\pi^4}{96}$ olur.
:::

::: solution exr:fser-heat-ring
1. $\theta$'ya göre $j$, $t$'ye göre $l$ mertebeli bir türev, $n$ numaralı terimi $(i n)^j (-n^2)^l$ ile çarpar. $t \ge t_0$ için bunun büyüklüğü, @eq:fser-coefficient-bound gereğince en çok $\lVert f \rVert_1 |n|^{j + 2l} e^{-n^2 t_0}$'dır. Bu sınırlar toplanabilirdir, çünkü bir $C_m$ sabiti için $|n|^{m} e^{-n^2 t_0} \le C_m e^{-|n| t_0}$'dır. M-testi gereğince bütün bu seriler düzgün yakınsar ve gerçek ve sanal kısımlara uygulanan @thm:uniform-limit-derivative gereğince $u$'nun türevleridir. Her terim @eq:fser-heat denklemini çözer, dolayısıyla $u$ da çözer.
2. $n^2 \ge n$ olduğundan $|u(\theta, t) - \hat f(0)| \le \sum_{n \ne 0} \lVert f \rVert_1 e^{-n^2 t} \le 2 \lVert f \rVert_1 \sum_{n \ge 1} e^{-n t} = 2 \lVert f \rVert_1 \frac{e^{-t}}{1 - e^{-t}}$ olur. Bu, $t \to \infty$ iken $0$'a yakınsar.
3. @eq:fser-three-waves gereğince $\operatorname{sign}(y + \frac{\pi}{2}) \sim \frac{4}{\pi} \sum_{k \text{ tek}} \frac{\sin(k y + k\pi/2)}{k}$'dir. Tek sayı olan $k = 2m + 1$ için $\sin(k y + k\pi/2) = (-1)^m \cos k y$'dir. Demek ki Fourier'nin sol tarafı, $2\pi$ periyoduyla genişletilmiş $h(y) = \operatorname{sign}(y + \frac{\pi}{2})$'nin serisinin $\frac{\pi}{4}$ katıdır. $[-\pi, \pi]$ üzerinde $|y| < \frac{\pi}{2}$ için $h = 1$ ve $\frac{\pi}{2} < |y| \le \pi$ için $h = -1$'dir. Seri, $|y| < \frac{\pi}{2}$ üzerinde $\frac{\pi}{4}$'ü, $\frac{\pi}{2} < |y| \le \pi$ üzerinde $-\frac{\pi}{4}$'ü temsil eder ve $y = \pm\frac{\pi}{2}$'de $0$'dır.
:::

::: solution exr:fser-riemann-lemma
1. $I_j$'nin uzunluğu $2\pi/n$, yani $\cos n\theta$'nın tam bir periyodudur, dolayısıyla $\int_{I_j} \cos n\theta \, d\theta = 0$'dır. O zaman şu elde edilir:
$$ \Big| \int_{I_j} f(\theta) \cos n\theta \, d\theta \Big| = \Big| \int_{I_j} \big( f(\theta) - m_j \big) \cos n\theta \, d\theta \Big| \le \int_{I_j} (f - m_j) \le (M_j - m_j) \frac{2\pi}{n} . $$
$j$ üzerinden toplayın.
2. $\varepsilon > 0$ ve $B = \sup |f|$ olsun; @thm:riemann-criterion gereğince $P$, $k$ noktalı ve $U(f, P) - L(f, P) < \varepsilon$ olan bir bölüntü olsun. İç noktaları arasında $P$'nin hiçbir noktası bulunmayan $I_j$ aralıkları, $P$'nin aralıklarının içindedir. Böyle bir $I_j$ üzerinde $M_j - m_j$ salınımı, en çok $P$'nin onu içeren aralığındaki salınım kadardır. Demek ki bu $I_j$'lerin madde 1'deki toplama katkısı en çok $\varepsilon$'dur. İç noktaları arasında $P$'nin bir noktası bulunan en çok $k$ tane $I_j$ aralığı vardır ve bunların katkısı en çok $k \cdot 2B \cdot 2\pi/n$'dir. Demek ki toplam, büyük $n$ için $2\varepsilon$'dan küçüktür. Aynı akıl yürütme, $I_j$ üzerindeki integrali yine $0$ olan $\sin n\theta$ için de işler.
3. $|\theta|^{-1/2}$, $0$ yakınında sınırsızdır, dolayısıyla $0$'daki aralıkta $M_j = \infty$'dur ve madde 1'deki sınır sonsuzdur. Fonksiyon Riemann integrallenebilir değildir, yalnızca has olmayan anlamda integrallenebilirdir. @thm:fser-riemann-lebesgue ispatı yalnızca $f \in L^1(\mathbb{T})$ olmasını gerektirir: $f$'ye $L^1$'de basamak fonksiyonlarıyla yaklaşır ve gerisini $|\hat f(n) - \hat g(n)| \le \lVert f - g \rVert_1$ denetler.
:::
