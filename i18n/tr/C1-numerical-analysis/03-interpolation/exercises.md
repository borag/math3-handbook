---
title: Alıştırmalar
source: content/C1-numerical-analysis/03-interpolation/exercises.md
source_hash: "84ea5f31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:itp-three-forms {level=1}
Düğümler $0, 1, 2, 3$ ve değerler $1, 0, 3, 4$ olsun.

1. Vandermonde sistemini çözerek $p$'nin tek terimli tabandaki katsayılarını bulun.
2. $p$'yi @eq:itp-lagrange-form ile verilen Lagrange biçiminde ve @eq:itp-newton ile verilen Newton biçiminde yazın.
3. Üç biçimi de $x = 1.5$ noktasında hesaplayın ve sonuçların aynı olduğunu kontrol edin.
:::

::: exercise exr:itp-weights-three {level=1}
1. $-1, 0, 2$ düğümlerinin barisentrik ağırlıklarını hesaplayın.
2. @eq:itp-bary ile verilen ikinci biçimi kullanarak $3, 1, 3$ değerleri için $p(1)$'i bulun.
3. $p$'yi tek terimli tabanda bulun ve değerinizi kontrol edin.
:::

::: exercise exr:itp-table-power {level=1}
1. $f(x) = 2^{x}$ fonksiyonunun $0, 1, 2, 3$ noktalarındaki bölünmüş fark tablosunu kurun.
2. Newton biçimini kullanarak $2^{1.5}$ değerini kestirin ve sonucu $\sqrt{8}$ ile karşılaştırın.
3. Bu $f$ ve $0, 1, \dots, k$ düğümleri için bölünmüş farkın $1/k!$ olduğunu gösterin.
:::

::: exercise exr:itp-lebesgue-small {level=1}
1. $[a, b]$ üzerinde herhangi iki $a < b$ noktası için $\Lambda_1 = 1$ olduğunu gösterin.
2. $-1, 0, 1$ noktalarının Lebesgue fonksiyonunu hesaplayın ve $\Lambda_2 = \frac{5}{4}$ olduğunu gösterin.
:::

::: exercise exr:itp-vandermonde-columns {level=2}
@prop:itp-vandermonde-det için ikinci bir ispat verin. $j = n, n - 1, \dots, 1$ için bu sırayla, $j$. sütundan $j - 1$. sütunun $x_0$ katını çıkarın ve ilk satır boyunca açın.
:::

::: exercise exr:itp-sin-five {level=2}
$\sin$ fonksiyonunu $[0, \frac{\pi}{2}]$ aralığındaki eşit aralıklı beş noktada interpole edin.

1. @eq:itp-error-bound ve @prop:itp-ell-equispaced kullanarak $[0, \frac{\pi}{2}]$ üzerindeki hatayı sınırlayın.
2. En büyük hata $2.2 \cdot 10^{-4}$'tür. Sınırın neden bunun yaklaşık 2 katı olduğunu açıklayın.
:::

::: exercise exr:itp-powers {level=2}
$x_0, \dots, x_n$ birbirinden farklı olsun.

1. $f(x) = x^{n}$ için $f[x_0, \dots, x_n] = 1$ olduğunu, $m < n$ olmak üzere $f(x) = x^{m}$ için $f[x_0, \dots, x_n] = 0$ olduğunu gösterin.
2. $f(x) = x^{n + 1}$ için $f[x_0, \dots, x_n] = x_0 + x_1 + \dots + x_n$ olduğunu gösterin. $x^{n + 1} - \ell(x)$ polinomunu kullanın.
:::

::: exercise exr:itp-cheb-first {level=2}
Birinci tür Chebyshev noktaları $x_j = \cos \theta_j$, $\theta_j = (2j + 1)\pi/(2n + 2)$, $j = 0, \dots, n$ olup $T_{n + 1}$'in sıfırlarıdır.

1. Düğüm polinomlarının $\ell = 2^{-n} T_{n + 1}$ olduğunu ve dolayısıyla $[-1, 1]$ üzerinde $\lvert \ell \rvert \le 2^{-n}$ olduğunu gösterin.
2. Barisentrik ağırlıkların $(-1)^{j} \sin \theta_j$ ile orantılı olduğunu gösterin.
:::

::: exercise exr:itp-spline-three {level=2}
1. $(0, 0)$, $(1, 1)$, $(2, 0)$ noktalarından geçen doğal kübik spline $s$'i bulun.
2. $\int_0^2 s''^2$ değerini hesaplayın ve üç noktanın ikinci dereceden interpolasyon polinomu için aynı integralle karşılaştırın; @thm:itp-holladay teoremi sonucu önceden söyler.
:::

::: exercise exr:itp-hermite-recip {level=2}
$f(x) = 1/(1 + x)$ olsun.

1. $f$'nin $0$ ve $1$ noktalarındaki kübik Hermite interpolasyon polinomu $p$'yi, çakışan düğümlü bir tabloyla bulun.
2. $f(\frac{1}{2}) - p(\frac{1}{2})$ değerini hesaplayın ve @eq:itp-hermite-error ile karşılaştırın.
3. $x = \frac{1}{2}$ için @thm:itp-hermite teoremindeki $\xi$ değerini bulun.
:::

::: exercise exr:itp-abs-rate {level=2 compute=true}
Go paketi `interp`'i kullanarak $f(x) = \lvert x \rvert$ fonksiyonunu, $1000$'e kadar çift $n$ değerleri için $n$. dereceden Chebyshev noktalarında interpole edin. Bunun için `ChebyshevWeights` ve `Barycentric` kullanın. En büyük hatayı $0$ yakınında sık olan bir ızgarada ölçün.

1. $\lVert f - p_n \rVert_\infty \approx C n^{-\alpha}$ uydurun ve $C$ ile $\alpha$'yı verin.
2. Hata $[-1, 1]$ içinde nerede en büyüktür? Nedenini $f$'nin pürüzsüzlüğüyle açıklayın.
:::

::: exercise exr:itp-holladay-clamped {level=3}
$s$, $s(x_i) = y_i$, $s'(a) = \alpha$ ve $s'(b) = \beta$ koşullarını sağlayan kenetli kübik spline olsun. $g(x_i) = y_i$, $g'(a) = \alpha$, $g'(b) = \beta$ koşullarını sağlayan her $g \in C^2[a, b]$ için $\int_a^b s''^2 \le \int_a^b g''^2$ olduğunu ve eşitliğin yalnızca $g = s$ için sağlandığını ispatlayın.
:::

::: exercise exr:itp-lebesgue-lower {level=3}
$n \ge 1$ olmak üzere $x_j = jh$, $j = 0, \dots, n$ olsun. $\Lambda_n \ge 2^{n}/(8 n^2)$ olduğunu ispatlayın. Lebesgue fonksiyonunu $x = h/2$ noktasında hesaplayın ve $\binom{2n}{n} \ge 4^{n}/(2n + 1)$ eşitsizliğini kullanın.
:::

::: exercise exr:itp-derivative-node {level=3}
$f \in C^{n + 1}[a, b]$ olsun, $p_n$ de $f$'yi $[a, b]$ içindeki farklı $x_0, \dots, x_n$ düğümlerinde interpole etsin ve $0 \le k \le n$ olsun. Öyle bir $\xi \in [a, b]$ bulunduğunu ispatlayın ki
$$ f'(x_k) - p_n'(x_k) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell'(x_k) . $$
:::

::: exercise exr:itp-clamped-system {level=3}
1. @sec:itp-splines içindeki uç satırlarla kurulan kenetli spline sisteminin kesin olarak köşegen baskın olduğunu ve dolayısıyla kenetli spline'ın var ve tek olduğunu gösterin.
2. $\alpha = f'(a)$ ve $\beta = f'(b)$ olmak üzere, bir kübik $f$'nin kenetli spline'ının $f$ olduğunu gösterin.
:::

::: exercise exr:itp-runge-region {level=4 source=runge1901}
Runge'nin makalesini izleyin. $[-1, 1]$ üzerinde eşit aralıklı düğümler ve $n \to \infty$ için, yakınsaklık bölgesini sınırlayan karmaşık düzlemdeki eğriyi tanımlayın ve $1/(1 + 25 x^2)$ için interpolasyon polinomlarının ancak ve ancak $\lvert x \rvert < 0.7267$ ise yakınsadığını gösterin.
:::

::: exercise exr:itp-bary-stability {level=4 source=higham2004}
Higham'ın, birinci barisentrik biçimin geriye doğru kararlı olduğunu, her $f_j$ için $O(nu)$ büyüklüğünde bir bağıl bozulmayla gösteren sonucunu ispatlayın ve ikinci biçim için ileri hata sınırını $\Lambda_n$ cinsinden türetin.
:::

## Konuşalım

- Vandermonde matrisi ile barisentrik formül aynı polinomu tanımlar. Neden biri 20 eşit aralıklı düğümde bütün basamaklarını kaybederken öbürü kaybetmez?
- Chebyshev noktalarında interpolasyon, sürekli olmaktan biraz daha pürüzsüz olan her fonksiyon için yakınsar. Öyleyse insanlar neden hâlâ ölçülmüş verilerden spline geçirir?
- Runge fonksiyonu bütün gerçek sayı doğrusu üzerinde analitiktir. Gerçek sayı doğrusunda görünmeyen hangi özelliği, eşit aralıklı noktalardaki yakınsaklığı belirler?
- Küçük proje: eşit aralıklı bir ızgarada ölçülmüş değerlerin bir tablosunu okuyan, bir doğal spline ile bir “düğüm değil” spline uyduran ve uçlara yakın yerlerde aralarındaki farkı çizen bir Go programı yazın.
