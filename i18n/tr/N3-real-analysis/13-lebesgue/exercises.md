---
title: Alıştırmalar
source: content/N3-real-analysis/13-lebesgue/exercises.md
source_hash: "14a30553"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:leb-covers {level=1}
1. $\{0, \frac12, 1\}$ kümesini, toplam uzunluğu $0.01$'den küçük olan açık aralıklarla örtün.
2. $A$, $[0, 1]$ içindeki $k / 2^n$ sayılarının kümesi olsun; burada $n \ge 0$ ve $0 \le k \le 2^n$. $A$'yı bir dizi olarak sıralayın ve toplam uzunluğu $\varepsilon$'dan küçük olan açık aralıklarla örtün.
3. Tam sayı katsayılı bütün polinomların gerçek köklerinin kümesinin ölçüsünün sıfır olduğunu gösterin. Bu kümenin sayılabilir olduğunu kullanın.
:::

::: exercise exr:leb-oscillations-practice {level=1}
Her $x$ noktasındaki $\omega_f(x)$ salınımını bulun.

1. $[0, 3]$ üzerinde $f(x) = \lfloor x \rfloor$.
2. $[-1, 1]$ üzerinde $f(x) = x \sin(1/x)$, $f(0) = 0$.
3. $[-1, 1]$ üzerinde, rasyonel $x$ için $f(x) = x$ ve irrasyonel $x$ için $f(x) = 0$.
4. $[0, 1]$ üzerinde, rasyonel $x$ için $f(x) = x$ ve irrasyonel $x$ için $f(x) = 1 - x$.
:::

::: exercise exr:leb-integrable-or-not {level=1}
Bu fonksiyonlardan hangilerinin $[0, 1]$ üzerinde Riemann integrallenebilir olduğuna karar vermek için @thm:leb-criterion kullanın.

1. @exr:leb-oscillations-practice alıştırmasının 3. maddesindeki fonksiyon.
2. $\sin(1/x) > 0$ ise $f(x) = 1$, aksi hâlde $f(x) = 0$; ayrıca $f(0) = 0$.
3. Cantor kümesinin gösterge fonksiyonu.
4. Şişman Cantor kümesinin gösterge fonksiyonu.
5. En sade biçimdeki bir $p/q$ kesri için $f(p/q) = 1/q$ ve irrasyonel $x$ için $f(x) = 1$.
:::

::: exercise exr:leb-interval-kinds {level=2}
1. Her $\varepsilon > 0$ için bir $A$ kümesinin, toplam uzunluğu $\varepsilon$'dan küçük olan sayılabilir çoklukta kapalı aralıkla örtülebildiğini varsayın. $A$'nın ölçüsünün sıfır olduğunu gösterin.
2. Aynısını $[c, d)$ biçimindeki yarı açık aralıklar için gösterin.
3. @def:leb-measure-zero tanımında, $A$'nın her noktası birleşim yerine birleşimin kapanışında yer alabiliyorsa, $k$ ve $n$ tam sayı olmak üzere $(k 2^{-n}, (k + 1) 2^{-n})$ biçiminde aralıklar istenebileceğini gösterin.
:::

::: exercise exr:leb-digit-seven {level=2}
$A$, $[0, 1]$ içinde ondalık açılımında $7$ basamağı bulunmayan sayıların kümesi olsun.

1. Her $n$ için $A$'nın, uzunluğu $10^{-n}$ olan $9^n$ kapalı aralığın birleşiminde yer aldığını gösterin.
2. $A$'nın ölçüsünün sıfır olduğunu çıkarın.
3. $A$'nın sayılamaz olduğunu gösterin. İpucu: köşegen yöntemini kullanın ya da Cantor kümesiyle karşılaştırın.
:::

::: exercise exr:leb-monotone-jumps {level=2}
$f$, $[a, b]$ üzerinde artan olsun.

1. $f$'nin, büyüklüğü en az $\frac1n$ olan en çok $n (f(b) - f(a))$ sıçraması olduğunu gösterin. $f$'nin en çok sayılabilir çoklukta süreksizlik noktası olduğunu ve $f$'nin integrallenebilir olduğunu çıkarın.
2. $r_1, r_2, \dots$, $(0, 1]$ içindeki rasyonel sayıları sıralasın ve $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$ olsun. $f$'nin artan olduğunu ve $(0, 1]$ içindeki her rasyonel noktada süreksiz olduğunu gösterin. Buna rağmen neden integrallenebilirdir?
:::

::: exercise exr:leb-ae-examples {level=2}
$[0, 1]$ üzerindeki fonksiyonlarla ilgili her önermeyi ispatlayın ya da çürütün.

1. Hemen her yerde $f = g$ ve hemen her yerde $g = h$ ise hemen her yerde $f = h$ olur.
2. Her $n$ için hemen her yerde $f_n = g_n$ ise ve her noktada $f_n \to f$ ve $g_n \to g$ ise hemen her yerde $f = g$ olur.
3. $f$ sürekli ve hemen her yerde $f = 0$ ise her noktada $f = 0$'dır.
4. $f$ artan ve hemen her yerde $f = 0$ ise her noktada $f = 0$'dır.
5. $f$ hemen her yerde sürekli ve $g$ sürekli ise $g \circ f$ hemen her yerde süreklidir.
:::

::: exercise exr:leb-compute {level=2 compute=true}
@alg:leb-bad-intervals içindeki `oscillation` programını kullanın ya da kendi programınızı yazın.

1. Thomae fonksiyonunun $\beta_n(0.1)$ kötü uzunluğunu $n = 10^3, 10^4, 10^5$ için hesaplayın. Neden $n \beta_n(0.1) = 48$ olduğunu açıklayın. İpucu: $[0, 1]$ içinde paydası en çok $10$ olan $33$ kesir vardır ve bunlardan bazıları hücrelerin uç noktalarıdır.
2. Şişman Cantor kümesinin gösterge fonksiyonu için $n = 4^k$ hücreyle, $k = 2, \dots, 8$ olmak üzere $\beta_n(\frac12)$ değerini hesaplayın. $\beta_n(\frac12) - \frac12$ değerinin $2 / \sqrt n$'ye yakın olduğunu sayısal olarak gösterin.
3. $s = 4$ ile `Sampled` fonksiyonunu kullanarak, $[0, 1]$ üzerinde $\sin(1/x)$ için ($0$ noktasındaki değeri $0$ olsun) $n = 10^2, \dots, 10^5$ değerlerinde $\beta_n(0.5)$ değerini tahmin edin. $\sqrt n \, \beta_n(0.5)$ değerinin $1.1$'e yakın kaldığını sayısal olarak gösterin ve $\sqrt n$ çarpanını açıklayın. Tahmin neden tam değerden hiçbir zaman büyük olamaz?
:::

::: exercise exr:leb-lean {level=2 lean=true}
Mathlib'de $\mathbb{R}$'nin alt kümelerinin uzunluğu `volume` ölçüsüdür. @def:leb-measure-zero anlamında ölçüsü sıfır olan bir küme, `volume s = 0` olan bir `s` kümesidir. Lean'de şunları ifade edin ve ispatlayın:

1. rasyonel sayıların kümesinin, `((↑) : ℚ → ℝ)` dönüşümünün görüntü kümesi olarak, ölçüsü sıfırdır;
2. $[0, 1]$ içindeki irrasyonel sayıların kümesinin ölçüsü $1$'dir.

`Set.countable_range`, `Set.Countable.measure_zero`, `MeasureTheory.measure_sdiff_null` ve `Real.volume_Icc` kullanın.
:::

::: lean exr:leb-lean
:::

::: exercise exr:leb-bad-length {level=3}
$\beta_n(\varepsilon)$, $[0, 1]$ aralığının hücreleri için @prop:leb-bad-length içindeki kötü uzunluk olsun.

1. Thomae fonksiyonu için $N(\varepsilon)$, $1/q \ge \varepsilon$ olan $p/q \in [0, 1]$ kesirlerinin sayısı olsun. $\beta_n(\varepsilon) \le 2 N(\varepsilon) / n$ olduğunu gösterin.
2. Şişman Cantor kümesinin gösterge fonksiyonu için her $n$ ve her $\varepsilon \le 1$ değerinde $\beta_n(\varepsilon) \ge \frac12$ olduğunu gösterin.
3. $f$ sınırlı ve sonlu çoklukta süreksizlik noktası olan bir fonksiyon olsun. @thm:leb-criterion kullanmadan, doğrudan tanımdan her $\varepsilon > 0$ için $\beta_n(\varepsilon) \to 0$ olduğunu gösterin.
:::

::: exercise exr:leb-fat-cantor-general {level=3}
$r_1, r_2, \dots > 0$ ve $c = \sum_k 2^{k-1} r_k < 1$ olsun. $k$. aşamada uzunluğu $r_k$ olan orta aralıklar çıkarılarak @sec:leb-consequences kısmındaki gibi $S$ kümesini oluşturun.

1. Her aşamanın yapılabildiğini, $S$'nin kapalı olduğunu ve hiçbir aralık içermediğini, ayrıca $S$'nin ölçüsünün sıfır olmadığını gösterin.
2. @sec:leb-next anlamında $\lambda(S) = 1 - c$ olduğunu gösterin.
3. $m = 2, 3, \dots$ için $c = 1/m$ alınan bu tür kümeleri kullanarak, iç noktası olmayan ve birleşiminin $[0, 1]$ içindeki tümleyeninin ölçüsü sıfır olan $F_1, F_2, \dots$ kapalı kümelerini bulun. @thm:baire-category ile karşılaştırın: bir küme Baire anlamında küçük, ölçü anlamında büyük olabilir.
:::

::: exercise exr:leb-composition-fails {level=3}
1. $f(0) = 0$ ve $y \ne 0$ için $f(y) = 1$ olsun, $T$ de Thomae fonksiyonu olsun. $f$ ve $T$'nin $[0, 1]$ üzerinde integrallenebilir olduğunu, ama $f \circ T$'nin integrallenebilir olmadığını gösterin.
2. $g(x)$, $x$'in şişman Cantor kümesi $S$'ye uzaklığı olsun. $g$'nin sürekli olduğunu ve $f \circ g$'nin integrallenebilir olmadığını gösterin. Demek ki $g$ sürekli ve $f$'nin tek bir süreksizlik noktası olsa bile $f \circ g$ integrallenebilir olmayabilir.
:::

::: exercise exr:leb-zero-integral {level=3}
1. $f \ge 0$, $[a, b]$ üzerinde Riemann integrallenebilir ve $\int_a^b f = 0$ olsun. $f$'nin sürekli olduğu her noktada $f = 0$ olduğunu, dolayısıyla hemen her yerde $f = 0$ olduğunu gösterin.
2. Riemann integrallenebilir $f$ ve $g$ için ancak ve ancak hemen her yerde $f = g$ ise $d_1(f, g) = 0$ olduğunu çıkarın.
3. $f$, $[a, b]$ üzerinde bir fonksiyon olsun ve ölçüsü sıfır olan bir küme dışında $f = 0$ olsun. $f$ sınırsız olsa bile $f$'nin Lebesgue integrallenebilir olduğunu ve integralinin $0$ olduğunu gösterin.
:::

::: exercise exr:leb-upper-not-symmetric {level=3}
Şişman Cantor kümesi $S$ için $G = [0, 1] \setminus S$ olsun. @sec:leb-riesz-integral kısmında $\mathbf 1_G$'nin bir üst fonksiyon olduğu gösterildi.

1. $\varphi$, hemen her yerde $\varphi \le -\mathbf 1_G$ olan bir basamak fonksiyonu olsun. Sonlu sayıda nokta dışında $\varphi \le -1$ olduğunu gösterin.
2. $-\mathbf 1_G$'nin bir üst fonksiyon olmadığını çıkarın.
3. $\mathbf 1_S$ bir üst fonksiyon mudur?
:::

::: exercise exr:leb-improper {level=3}
$0 < s$ olsun ve $0 < x \le 1$ için $f(x) = x^{-s}$, $f(0) = 0$ olsun.

1. $s < 1$ için @ex:leb-unbounded örneğindeki gibi $f$'nin bir üst fonksiyon olduğunu ve $\int_0^1 f = 1/(1 - s)$ olduğunu gösterin.
2. $s \ge 1$ için $f$'nin Lebesgue integrallenebilir olmadığını gösterin. İpucu: $f$'yi $\min(f, N)$ ile karşılaştırın ve hemen her yerde $f \ge g$ olmasının $\int f \ge \int g$ verdiğini kullanın.
3. $f$, $[0, 1]$ üzerinde Lebesgue integrallenebilir ve $(0, 1]$ üzerinde sürekli olsun. @thm:leb-dominated-convergence kullanarak $\delta \to 0$ iken $\int_\delta^1 f \to \int_0^1 f$ olduğunu gösterin.
:::

::: exercise exr:leb-volterra {level=4 source=volterra1881}
Bu alıştırma @rem:leb-volterra içindeki $V$ fonksiyonunu oluşturur. $x > 0$ için $h(x) = x^2 \sin(1/x)$ ve $h(0) = 0$ olsun.

1. $h$'nin $[0, \infty)$ üzerinde türevlenebilir olduğunu, $h'(0) = 0$ olduğunu, $0 \le x \le 1$ için $|h'(x)| \le 3$ olduğunu ve $h'$'nin $0$ noktasında salınımının $2$ olduğunu gösterin.
2. Uzunluğu $\ell \le 1$ olan bir $[\alpha, \beta]$ aralığı için $c$, $(0, \ell/2]$ içinde $h'(c) = 0$ olan en büyük nokta olsun. $[\alpha, \alpha + c]$ üzerinde $\psi(x) = h(x - \alpha)$, $[\alpha + c, \beta - c]$ üzerinde $\psi(x) = h(c)$ ve $[\beta - c, \beta]$ üzerinde $\psi(x) = h(\beta - x)$ olsun. $\psi$'nin türevlenebilir olduğunu, $|\psi'| \le 3$ olduğunu ve $|\psi(x)| \le \min(x - \alpha, \beta - x)^2$ olduğunu gösterin.
3. $V$, şişman Cantor kümesi $S$'nin çıkarılan her aralığında o aralık için oluşturulan $\psi$'ye, $S$ üzerinde ise $0$'a eşit olsun. $V$'nin her $x \in S$ noktasında türevlenebilir olduğunu ve $V'(x) = 0$ olduğunu gösterin. İpucu: $|V(y)| \le |y - x|^2$.
4. $V'$'nin, çıkarılan her aralığın her ucunda salınımının en az $2$ olduğunu gösterin. Aynısının $S$'nin her noktasında da geçerli olduğunu göstermek için @prop:leb-oscillation-closed kullanın. $V'$'nin sınırlı olduğunu ve Riemann integrallenebilir olmadığını çıkarın.
:::

::: exercise exr:leb-l1-complete {level=4 source=riesznagy1955}
Bu alıştırma @thm:leb-l1-complete teoremini yakınsaklık teoremlerinden ispatlar.

1. $(f_n)$, $d_1$ için bir Cauchy dizisi olsun. $d_1(f_{n_k}, f_{n_{k+1}}) < 2^{-k}$ olacak biçimde $n_1 < n_2 < \dots$ seçin.
2. $g_m = |f_{n_1}| + \sum_{k < m} |f_{n_{k+1}} - f_{n_k}|$ olsun. Bir Lebesgue integrallenebilir $g$ için hemen her yerde $g_m \to g$ olduğunu göstermek üzere @thm:leb-monotone-convergence kullanın.
3. $f_{n_k}$'nin hemen her yerde, $|f| \le g$ olan bir $f$ fonksiyonuna yakınsadığını çıkarın. $|f_{n_k} - f| \le 2 g$ sınırıyla @thm:leb-dominated-convergence kullanarak $f$'nin integrallenebilir olduğunu ve $d_1(f_{n_k}, f) \to 0$ olduğunu gösterin.
4. Bütün dizi için $d_1(f_n, f) \to 0$ olduğunu gösterin.
5. $u$, $\varphi_n \uparrow u$ olacak biçimde $\varphi_n$ basamak fonksiyonları olan bir üst fonksiyon olsun. $d_1(\varphi_n, u) \to 0$ olduğunu gösterin. Basamak fonksiyonlarının $L^1[a, b]$ içinde yoğun olduğunu çıkarın.
:::
