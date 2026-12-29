---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/exercises.md
source_hash: "f8648bba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:jkbn-cubic {level=1}
1. $f(x) = x^3$ için $B_n f$'yi hesaplayın. Sonucu $x^3$ artı $\frac1n$'li ve $\frac{1}{n^2}$'li terimler olarak yazın.
2. Bunu Voronovskaya teoremiyle karşılaştırın.
:::

::: exercise exr:jkbn-second-moduli {level=1}
$0 < \delta \le \frac12$ için $[0, 1]$ üzerinde $\omega_2(f, \delta)$'yı $f(x) = x^2$ ve $f(x) = \sqrt x$ için hesaplayın.
:::

::: exercise exr:jkbn-sine-bounds {level=1}
$f(t) = |\sin t|$ olsun.

1. $0 < \delta \le \frac\pi2$ için $\omega(f, \delta) = \sin \delta$ olduğunu gösterin.
2. Jackson teoremi ve Favard eşitsizliği $E_4^*(f)$ için hangi sınırları verir? Her $n$ için hangisi daha iyidir? $0.0676209$ gerçek değeriyle karşılaştırın.
:::

::: exercise exr:jkbn-general-interval {level=1}
$p$, derecesi en çok $n$ olan ve $[a, b]$ üzerinde $|p| \le M$ olan bir polinom olsun.

1. $[a, b]$ üzerinde $|p'(x)| \le \frac{2n^2 M}{b - a}$ ve $a < x < b$ için $|p'(x)| \le \frac{nM}{\sqrt{(x - a)(b - x)}}$ olduğunu gösterin.
2. Derecesi 3 olan bir polinom $[0, 4]$ üzerinde $|p| \le 2$'yi sağlar. $|p'(0)|$ ve $|p'(2)|$ için sınırlar verin.
:::

::: exercise exr:jkbn-convex {level=2}
1. $f$, $[0, 1]$ üzerinde dışbükey ve $n \ge 2$ olsun. $B_n f$'nin dışbükey olduğunu gösterin. $(B_n f)''$'nü, $f$'nin $\frac kn$ noktalarındaki ikinci farklarıyla hesaplayın.
2. $f(x) = |x - \frac12|$ olsun ve $n$ çift sayı olsun. $B_n f - f$'nin $\frac12$'de en büyük olduğunu ve oradaki değerinin $2^{-n-1} \binom{n}{n/2}$ olduğunu gösterin.
:::

::: exercise exr:jkbn-second-zero {level=2}
$f$ sürekli olsun ve her $\delta > 0$ için $\omega_2(f, \delta) = 0$ olsun. Tanım kümesi $[a, b]$ ise $f$'nin doğrusal, tanım kümesi çember ise $f$'nin sabit olduğunu gösterin.
:::

::: exercise exr:jkbn-x-log {level=2}
$f$, periyodu $2\pi$ olan, $0 < |x| \le 1$ için $f(x) = x \ln |x|$ ve $f(0) = 0$ olan bir fonksiyon olsun ve $2\pi k$, $k \in \mathbb{Z}$, noktaları çıkarılmış $\mathbb{R}$ üzerinde iki sürekli türevi olsun. $f$'nin Zygmund sınıfında olduğunu ve bir Lipschitz fonksiyonu olmadığını gösterin. İpucu: $|x| \le 2h$ için $x = hu$ kullanın.
:::

::: exercise exr:jkbn-quarter {level=2}
$[-1, 1]$ üzerinde $f(x) = (1 - x)^{1/4}$ olsun. $E_n(f) = O(n^{-1/2})$ olduğunu ve her $\alpha > \frac12$ için $E_n(f) = O(n^{-\alpha})$'nın yanlış olduğunu gösterin. $f$'nin $[-1, 1]$ üzerindeki Hölder üssü hangi hızı verir?
:::

::: exercise exr:jkbn-jackson-kernel {level=2}
$n \ge 1$ için şöyle olsun:
$$ J_n(t) = c_n \Big( \frac{\sin (nt/2)}{\sin (t/2)} \Big)^4 , \qquad c_n = \frac{3}{n (2n^2 + 1)} . $$
Bu, Jackson çekirdeğidir. $J_n * f(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - t) J_n(t) \, dt$ yazarız.

1. $J_n$'nin, ortalaması 1 olan, $2n - 2$. dereceden bir trigonometrik polinom olduğunu gösterin.
2. $\frac{1}{2\pi} \int_{-\pi}^{\pi} |t| J_n(t) \, dt \le \frac{3\pi}{2n}$ olduğunu gösterin. @ex:jkbn-lacunary içindeki bir sınırı kullanın.
3. Periyodu $2\pi$ olan her sürekli $f$ için $\lVert f - J_n * f \rVert \le (1 + \frac{3\pi}{2}) \, \omega(f, \frac1n)$ olduğunu gösterin.
4. $f(t) = \cos t$ için hatanın en çok $\frac{6}{2n^2 + 1}$ olduğunu gösterin. Bu, Fejér ortalamalarıyla karşılaştırıldığında ne söyler?
:::

::: exercise exr:jkbn-square-mean {level=2}
$\lVert T \rVert_2 = \big( \frac{1}{2\pi} \int_0^{2\pi} |T|^2 \big)^{1/2}$ olsun. Derecesi en çok $n$ olan her trigonometrik polinom için $\lVert T' \rVert_2 \le n \lVert T \rVert_2$ olduğunu gösterin. Eşitlik ne zaman geçerlidir?
:::

::: exercise exr:jkbn-net {level=3}
$p$, derecesi en çok $n \ge 1$ olan gerçek ya da karmaşık bir polinom ve $\lVert p \rVert$, $|p|$'nin $[-1, 1]$ üzerindeki maksimumu olsun.

1. $S \subset [-1, 1]$, $[-1, 1]$'in her noktasının $S$'ye uzaklığı en çok $\frac{1}{2n^2}$ olan sonlu bir küme olsun. $\max_S |p| \ge \frac12 \lVert p \rVert$ olduğunu gösterin.
2. $N \ge \pi n$ ise aynısını $0 \le j \le N$ olan $\cos \frac{j\pi}{N}$ noktaları için gösterin. $n = 100$ için her madde kaç nokta gerektirir?
:::

::: exercise exr:jkbn-entire {level=2}
$f$, $\mathbb{C}$ üzerinde holomorf olsun ve $A, \sigma > 0$ sayılarıyla her $z$ için $|f(z)| \le A e^{\sigma |z|}$ olsun.

1. $n \ge \sigma$ için $E_n(f) \le 2A e^{\sigma/4} \big( \frac{e\sigma}{2n} \big)^n$ olduğunu gösterin. İpucu: $\rho = \frac{2n}{\sigma}$ alın.
2. $[-1, 1]$ üzerinde sürekli bir $f$ fonksiyonunun, ancak ve ancak $E_n(f)^{1/n} \to 0$ ise $\mathbb{C}$ üzerinde holomorf olan bir fonksiyonun kısıtlaması olduğunu gösterin.
:::

::: exercise exr:jkbn-equality {level=2}
$n \ge 1$ olsun, $T \in \mathcal{T}_n$ gerçek ve $\lVert T \rVert = 1$ olsun ve bir $t_0$ için $|T'(t_0)| = n$ olsun. $T(t) = \pm \sin n(t - t_0)$ olduğunu gösterin. İpucu: sıfırları katlılıklarıyla sayın.
:::

::: exercise exr:jkbn-dini-lipschitz {level=3}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon, $S_n f$ onun Fourier serisinin kısmi toplamları ve $L_n$ Lebesgue sabitleri olsun (@ex:fejr-lebesgue-bounds).

1. $\lVert S_n f - f \rVert \le (1 + L_n) \, E_n^*(f)$ olduğunu gösterin.
2. $\delta \to 0$ iken $\omega(f, \delta) \ln \frac1\delta \to 0$ ise $S_n f \to f$ yakınsamasının düzgün olduğunu gösterin.
:::

::: exercise exr:jkbn-absolute-convergence {level=3}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon olsun.

1. $j \ge 0$ için $\sum_{2^j < |k| \le 2^{j+1}} |\hat f(k)| \le 2^{(j+1)/2} E_{2^j}^*(f)$ olduğunu gösterin.
2. $\sum_{n \ge 1} n^{-1/2} E_n^*(f) < \infty$ olduğunu varsayın. $f$'nin Fourier serisinin mutlak yakınsadığını gösterin.
3. @exr:ltwo-bernstein-modulus alıştırmasında $\omega$ üzerine olan koşuldan 2. maddedeki koşulun çıktığını gösterin.
:::

::: exercise exr:jkbn-bernstein-saturation {level=4 source=devorelorentz1993}
$f \in C[0, 1]$ olsun ve $[0, 1]$ üzerinde $n(B_n f - f) \to 0$ yakınsamasının düzgün olduğunu varsayın. $f$'nin doğrusal olduğunu gösterin. İpucu: $f$ doğrusal değilse bir doğru çıkarın ve grafiğe $(0, 1)$'in bir noktasında yukarıdan değen bir $m + \varepsilon x(1 - x)$ parabolü bulun.
:::

::: exercise exr:jkbn-sine-compute {level=2 compute=true}
1. $n \le 20$ için $E_n^*(|\sin t|)$'yi çember üzerinde değişim yöntemiyle ya da başka bir yolla hesaplayın.
2. Sayıları $E_n(|x|)$ ile karşılaştırın ve gördüğünüzü açıklayın.
:::

::: exercise exr:jkbn-lean {level=1 lean=true}
$[0, 1]$ üzerinde $f \ge 0$ ise $x \in [0, 1]$ için $B_n f(x) \ge 0$ olduğunu Lean'de ispatlayın.
:::

## Konuşalım

- Bir programın bir fonksiyona $10^{-6}$ hatayla ihtiyacı var. $|x|$ için, $\sqrt{1 - x}$ için ve $\frac{1}{1 + 25 x^2}$ için bir polinomun hangi dereceye ihtiyacı olurdu? Her durumda bir polinom kullanır mıydınız?
- Ters teoremler, $E_n^*(f)$ hatalarının $f$'nin ne kadar pürüzsüz olduğunu bildiğini söyler. Bu, ölçüm verilerindeki gizli bir köşeyi bulmak için kullanılabilir mi? Gürültü ne yapar?
- Bernstein sabiti 50 basamakla biliniyor ve onun için hiçbir formül bulamadık. Bir sayının bilindiğini ne zaman söylersiniz?
