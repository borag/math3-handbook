---
title: Çözümler
source: content/N6-measure/06-convergence-theorems/solutions.md
source_hash: "2b7e80b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mct-escape
1. Her $x$, $[n, 2n]$ aralığında yalnızca $\frac{x}{2} \le n \le x$ için bulunur. Bu yüzden $n > x$ için $f_n(x) = 0$ olur ve $\int \lim_n f_n = 0$ çıkar. Ama $\int f_n = n \to \infty$. En küçük zarf $\sup_n f_n = \mathbf{1}_{[1, \infty)}$'dir, çünkü her $x \ge 1$ için $n = \lfloor x \rfloor$ iken $x \in [n, 2n]$ olur.
2. Hayır. Her $n$ için $\sup_{(0, 1]} |t_n - 0| = n$ olur ve bu $0$'a yakınsamaz.
3. $\int f_n = n^2 \cdot \frac1n = n \to \infty$, oysa $f_n$ her noktada $0$'a yakınsar. Kütle, iğnelerdeki gibi yukarı kaçar ve sınırsız büyür.
:::

::: answer chk:mct-monotone
1. $x^{-1/3} > n$ eşitsizliği ancak ve ancak $x < n^{-3}$ ise sağlanır. Bu yüzden integral $n \cdot n^{-3} + \int_{n^{-3}}^1 x^{-1/3} \, dx = n^{-2} + \frac32 (1 - n^{-2}) = \frac32 - \frac{1}{2n^2}$ olur ve limit $\frac32 = \int_0^1 x^{-1/3} \, dx$'tir.
2. Bu, $\psi_k \le \psi_{k + 1}$ sonucunu verir: $\psi_k$ maksimumunun her $\varphi_{n, k}$ terimi, $\psi_{k + 1}$'in $\varphi_{n, k + 1}$ teriminden büyük değildir. Bu olmadan $\psi_k$'ler artmak zorunda değildir ve @thm:lint-simple-increasing uygulanamaz.
3. $\nu([\frac12, 3]) = \int_{[1/2, 3]} 2 \cdot \mathbf{1}_{[0, 1]} \, dm = 2 \cdot \frac12 = 1$ ve @eq:mct-density gereğince $\int x \, d\nu = \int_0^1 2x \, dx = 1$ olur.
:::

::: answer chk:mct-fatou
1. $\liminf_n f_n = \min(\mathbf{1}_{[0, 1]}, 2 \cdot \mathbf{1}_{[0, 1/2]}) = \mathbf{1}_{[0, 1/2]}$ olur ve integrali $\frac12$'dir. Her $\int f_n = 1$'dir. Böylece @eq:mct-fatou, $\frac12 \le 1$ biçimini alır.
2. $g_k = \inf_{n \ge k} f_n$, ölçülebilir fonksiyonlar dizisinin infimumudur ve @thm:mfn-limits onu ölçülebilir yapar. $f_n$'nin limiti var olmayabilir, ama infimum her zaman vardır.
3. $\mathbb{R}$ üzerinde $f_n = n^2 \mathbf{1}_{(0, 1/n)}$. $x \le 0$ için her $f_n(x) = 0$'dır. $x > 0$ için $\frac1n \le x$ olur olmaz $f_n(x) = 0$ olur. İntegrali $n$'dir.
:::

::: answer chk:mct-dominated
1. $2nx \le 1 + n^2 x^2$ olduğundan fonksiyonlar en çok $\frac12$'dir. Bu, $[0, 1]$ üzerinde integrallenebilir bir zarftır. $x > 0$ için fonksiyonlar $0$'a yakınsar. Demek ki limit $0$'dır. Kontrol: integral $\frac{\ln(1 + n^2)}{2n} \to 0$'dır.
2. $\int 2g = \infty$ ise eşitsizlik $\infty \le \infty - \limsup_n \int |f_n - f|$ biçimini alır. Bu hiçbir şey söylemez ve $\infty - \infty$'un anlamı yoktur.
3. Evet: $m([0, 1]) = 1$, $|x^n| \le 1$ ve $x < 1$ için $x^n \to 0$ olur, yani hemen her yerde. $\int_0^1 x^n \, dx = \frac{1}{n + 1}$'in limiti $0$'dır.
:::

::: answer chk:mct-parameter
1. $\partial_t e^{tx} = x e^{tx}$ olur ve $|t| < 1$ için bunun $[0, 1]$ üzerinde $e$ zarfı vardır. Böylece $F'(0) = \int_0^1 x \, dx = \frac12$ olur. Formülden, $F(t) = \frac{e^t - 1}{t} = 1 + \frac{t}{2} + \frac{t^2}{6} + \cdots$ olduğundan $F'(0) = \frac12$'dir.
2. Bütün $t > 0$ için geçerli bir zarf, en az $\sup_{t > 0} e^{-tx} |\sin x| = |\sin x|$ olmalıdır. Bu da $(0, \infty)$ üzerinde integrallenebilir değildir.
3. $t \in [0, 1]$ için $F(t) = t$ olur ve bu süreklidir. $t_0 = \frac12$ noktasında, $x \ne \frac12$ olan her $x$ için $t \mapsto \mathbf{1}_{[0, t]}(x)$ dönüşümü süreklidir, yani hemen her yerde süreklidir. $1$ sabiti de $[0, 1]$ üzerinde integrallenebilir bir zarftır. Demek ki teorem uygulanır.
:::

::: answer chk:mct-uniform-integrability
1. $M < 1$ için $\tau(M) = \sup_A \mu(A) = \mu(X)$ olur. $M \ge 1$ için $\{\mathbf{1}_A > M\} = \varnothing$ olduğundan $\tau(M) = 0$ olur. Aile düzgün integrallenebilirdir.
2. Evet. Her $n$ için $\int (n \mathbf{1}_{(0, 1/n^2)})^2 = n^2 \cdot \frac{1}{n^2} = 1$ olur. Bu yüzden ikinci olguya göre $\tau(M) \le \frac1M$ olur.
3. Burada $m([0, \infty)) = \infty$ olduğundan $2M$ sabiti integrallenebilir bir zarf değildir. Gerçekten de $M \ge 1$ için $\varphi_M(w_n) = w_n$ ve her $n$ için $\int |\varphi_M(w_n) - 0| = 1$ olur.
:::

::: answer chk:mct-series
1. Burada $\int_0^1 \frac{x^k}{k^2} \, dx = \frac{1}{k^2 (k + 1)}$ olur ve bunların toplamı sonludur. Bu yüzden integral $\sum_{k \ge 1} \frac{(-1)^k}{k^2 (k + 1)}$'dir.
2. $\frac{1}{N (N + 1)^N}$ sınırı, $N = 8$ için yaklaşık $2.9 \cdot 10^{-9}$, $N = 9$ için yaklaşık $1.1 \cdot 10^{-10}$'dur. Demek ki $N = 9$ terim gerekir.
3. $\sum_n \frac1n = \infty$. $x > 0$ noktası $[0, \frac1n]$ aralığında yalnızca $n \le \frac1x$ için bulunur, $0$ ise hepsinde bulunur. Bu yüzden $\limsup_n A_n = \{0\}$ olur ve ölçüsü $0$'dır. Iraksak bir toplam, $\limsup_n A_n$ kümesinin büyük olmasını gerektirmez.
:::

::: answer chk:mct-link-p1
1. $|X|$ zarfıyla baskın yakınsaklık: $|X_n| \le |X|$ ve $X_n \to X$ her sonuçta geçerlidir.
2. $\mathbb{E}[N] = 6$ ve $m = \frac72$ olduğundan toplamın ortalaması $21$'dir. Zar atışları bağımsızdır ve $N$ bir durma zamanıdır.
3. Orada $\{N \ge 2\} = \{X_2 = 1\}$ olur. Bu olay $X_2$'den bağımsız değildir.
:::

## Alıştırmalar

::: solution exr:mct-hypotheses
1. Fonksiyonlar $\mathbf{1}_{[0, \infty)}$'a artarak yakınsar ve $\int f_n = n \to \infty = \int f$ olur. Monoton yakınsaklık teoremi uygulanır. Baskın yakınsaklık teoremi uygulanmaz: en küçük zarf $\mathbf{1}_{[0, \infty)}$'dir ve integrallenebilir değildir.
2. $x < 1$ için $x^n \to 0$ olur, yani hemen her yerde $f = 0$ olur ve $\int_0^1 x^n \, dx = \frac{1}{n + 1} \to 0$ olur. $1$ sabiti $[0, 1]$ üzerinde integrallenebilir bir zarftır, bu yüzden baskın yakınsaklık teoremi uygulanır. Dizi azalandır, bu yüzden monoton yakınsaklık teoremi yazıldığı biçimde uygulanmaz, ama @exr:mct-decreasing uygulanır.
3. $x > 0$ için $e^{-nx} \to 0$ olur, yani hemen her yerde $f = 0$ olur ve $\int_0^\infty e^{-nx} \, dx = \frac1n \to 0$ olur. $e^{-x}$ zarfı integrallenebilirdir, bu yüzden baskın yakınsaklık teoremi uygulanır. Burada da dizi azalandır.
:::

::: solution exr:mct-nxn
$\int_0^1 n x^n \, dx = \frac{n}{n + 1} \to 1$. $x < 1$ için $n x^n \to 0$ olur, yani limit hemen her yerde $0$'dır. Kütle, bir iğne olarak $1$ noktasına taşınır. $1$'e yakın $x$ için $n = \lfloor \frac{1}{1 - x} \rfloor$ alırsak, $x^n \ge x^{1/(1-x)} \to e^{-1}$ olduğundan bir $c > 0$ sabiti için $n x^n \ge \frac{c}{1 - x}$ buluruz. Böylece $1$ yakınında $\sup_n n x^n \ge \frac{c}{1 - x}$ olur ve bunun integrali sonsuzdur.
:::

::: solution exr:mct-decreasing
$\int f_1 < \infty$ olduğundan $f_1$ hemen her yerde sonludur (@prop:lint-finite-ae). Bu sıfır ölçülü kümenin dışında $g_n = f_1 - f_n$ tanımlıdır, $0 \le g_1 \le g_2 \le \cdots$ olur ve $g_n \to f_1 - f$ olur. @thm:mct-monotone gereğince $\int (f_1 - f_n) \to \int (f_1 - f)$ olur. Bu integrallerin hepsi sonludur ve @thm:lint-additive gereğince $\int (f_1 - f_n) = \int f_1 - \int f_n$ olur, $f$ için de aynı biçimde. $\int f_1$'den çıkarın: $\int f_n \to \int f$. $f_n = \mathbf{1}_{[n, \infty)}$ için limit $0$'dır, ama her $\int f_n = \infty$'dur.
:::

::: solution exr:mct-dct-example
$[0, \infty)$ üzerinde $f_n(x) = (1 + \frac{x}{n})^{-n} \sin \frac{x}{n}$ olsun. $n \ge 2$ için $(1 + \frac{x}{n})^n \ge (1 + \frac{x}{2})^2$ olduğundan $|f_n(x)| \le (1 + \frac{x}{2})^{-2}$ olur ve bunun integrali $2$'dir. Her $x$ için $\sin \frac{x}{n} \to 0$ olur ve ilk çarpan en çok $1$'dir, bu yüzden $f_n(x) \to 0$ olur. @thm:mct-dominated gereğince limit $0$'dır.
:::

::: solution exr:mct-gaussian-derivative
$\partial_t e^{-t x^2} = -x^2 e^{-t x^2}$ ve $t > \delta$ için bunun $x^2 e^{-\delta x^2}$ zarfı vardır. Bu zarf $[0, \infty)$ üzerinde integrallenebilirdir. Her $\delta > 0$ için $(\delta, \infty)$ üzerinde @thm:mct-parameter-derivative gereğince şu olur:
$$ -\int_0^\infty x^2 e^{-t x^2} \, dx = F'(t) = -\frac{\sqrt \pi}{4} t^{-3/2} . $$
$t = 1$ için $\int_0^\infty x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{4} \approx 0.4431$ olur. Bir kez daha türev alın, bu kez $x^4 e^{-\delta x^2}$ zarfıyla: $\int_0^\infty x^4 e^{-t x^2} \, dx = \frac{3 \sqrt \pi}{8} t^{-5/2}$, yani $t = 1$ için $\frac{3 \sqrt \pi}{8} \approx 0.6647$ olur.
:::

::: solution exr:mct-fatou-strict
Her $x$ için $f_n(x)$ sonsuz sayıda $n$ için $1$ değerini alır ve hiçbir zaman daha küçük olmaz. Bu yüzden $\liminf_n f_n = 1$ olur, integrali $1$'dir, oysa her $\int f_n = \frac32$'dir. Demek ki $1 < \frac32$. İkinci soru için $[0, 1]$ üzerinde $f_n = 1 + n^2 \mathbf{1}_{(0, 1/n)}$ alın. O zaman her noktada $\liminf_n f_n = 1$ olur ve $\int f_n = 1 + n \to \infty$ olur.
:::

::: solution exr:mct-density-chain
Ölçülebilir $A$ için, @eq:mct-density eşitliği $\nu$ ölçüsü ve $f = h \mathbf{1}_A \ge 0$ ile $\rho(A) = \int_A h \, d\nu = \int h \mathbf{1}_A g \, d\mu = \int_A hg \, d\mu$ verir. Demek ki $\rho = (hg) \cdot \mu$. Örnekte $\rho([0, \frac12]) = \int_0^{1/2} 2x \, dx = \frac14$ olur.
:::

::: solution exr:mct-series-limit
Sayma ölçüsüyle $\mathbb{N}$ üzerinde bir fonksiyon bir dizidir ve integrali onun toplamıdır (@prop:lint-counting). $k \mapsto a_{n, k}$ fonksiyonları her noktada $k \mapsto a_k$'ya yakınsar ve $k \mapsto b_k$ bunların bir zarfıdır. $\sum_k b_k < \infty$ olduğundan bu zarf integrallenebilirdir. Böylece @thm:mct-dominated, $\sum_k a_{n, k} \to \sum_k a_k$ sonucunu verir.

Örnek için $k \le n$ iken $a_{n, k} = \binom{n}{k} n^{-k}$, $k > n$ iken $0$ olsun. O zaman
$$ a_{n, k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} , $$
yani $0 \le a_{n, k} \le \frac{1}{k!}$ ve $a_{n, k} \to \frac{1}{k!}$ olur. $b_k = \frac{1}{k!}$ ile $\sum_k a_{n, k} = (1 + \frac1n)^n$ toplamları $\sum_k \frac{1}{k!} = e$'ye yakınsar.
:::

::: solution exr:mct-second-dream
$(0, 1]$ üzerinde $x^x = e^{x \ln x} = \sum_{k \ge 0} \frac{(x \ln x)^k}{k!}$ olur. @prop:mct-sophomore ispatındaki gibi $\int_0^1 \frac{|x \ln x|^k}{k!} \, dx = \frac{1}{(k + 1)^{k + 1}}$ olur ve bunların toplamı sonludur. $(x \ln x)^k = (-1)^k |x \ln x|^k$ olduğundan @cor:mct-series-signed gereğince şu olur:
$$ \int_0^1 x^x \, dx = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)^{k + 1}} = \sum_{n \ge 1} \frac{(-1)^{n + 1}}{n^n} . $$
Terimler mutlak değerce $0$'a azalır, bu yüzden $N$ terimden sonraki hata en çok sonraki terim olan $(N + 1)^{-(N + 1)}$'dir. $N = 8$ için bu $9^{-9} \approx 2.6 \cdot 10^{-9}$, $N = 9$ için $10^{-10}$'dur. Kısmi toplam $N = 8$ için $0.7834305082$, $N = 9$ için $0.7834305108$ olur. Demek ki sekiz basamak doğrulukla $\int_0^1 x^x \, dx = 0.78343051$.
:::

::: solution exr:mct-lean
Mathlib bu lemmayı herhangi bir ölçü için, ölçülerin toplamını $[0, \infty]$ içinde alarak ifade eder.

```lean
import Mathlib.MeasureTheory.Measure.Basic
import Mathlib.MeasureTheory.OuterMeasure.BorelCantelli

open MeasureTheory Filter ENNReal

theorem borel_cantelli_one {α : Type*} [MeasurableSpace α] (μ : Measure α)
    (s : ℕ → Set α) (hs : ∑' i, μ (s i) ≠ ∞) :
    μ (limsup s atTop) = 0 :=
  measure_limsup_atTop_eq_zero hs
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:mct-sinc-limit
1. Kısmi integrasyon şunu verir:
$$ \int_R^S h(x) \sin x \, dx = h(R) \cos R - h(S) \cos S + \int_R^S h'(x) \cos x \, dx . $$
$h' \le 0$ olduğundan son integralin mutlak değeri en çok $\int_R^S |h'| = h(R) - h(S)$'dir. Bu yüzden bütün ifade en çok $h(R) + h(S) + h(R) - h(S) = 2 h(R)$ olur.
2. $h(x) = \frac1x$ ile 1. madde, $S > R$ için $\big| \int_R^S \frac{\sin x}{x} \, dx \big| \le \frac2R$ verir. Böylece $(0, R]$ üzerindeki integraller, $R \to \infty$ iken bir Cauchy ailesi oluşturur ve $I$ vardır, ayrıca $\big| I - \int_0^R \frac{\sin x}{x} \, dx \big| \le \frac2R$ olur. Azalan ve $h(R) \le \frac1R$ olan $h(x) = \frac{e^{-tx}}{x}$ ile 1. madde $\big| \int_R^S e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$ verir. $S \to \infty$ olsun. @eq:mct-sinc-laplace integrali mutlak yakınsaktır, bu yüzden $(0, S]$ üzerindeki integraller $F(t)$'ye yakınsar ve sınır elde edilir.
3. $(0, R]$ üzerinde $e^{-tx} \frac{\sin x}{x}$ fonksiyonları $t \to 0$ iken $\frac{\sin x}{x}$'e yakınsar ve sonlu ölçülü bir küme üzerinde $1$ bunların bir zarfıdır. @cor:mct-bounded herhangi bir $t_n \to 0$ dizisi boyunca uygulanırsa integrallerin yakınsadığını verir. Böylece her $R$ için şu olur:
$$ \limsup_{t \to 0} |F(t) - I| \le \frac2R + 0 + \frac2R . $$
Demek ki $F(t) \to I$. Ama $F(t) = \frac{\pi}{2} - \arctan t \to \frac{\pi}{2}$. Dolayısıyla $I = \frac{\pi}{2}$.
:::

::: solution exr:mct-vitali-converse
$\varepsilon > 0$ olsun. $n > N$ için $\int |f_n - f| < \varepsilon$ olacak biçimde $N$ seçin. Sonlu sayıdaki $f, f_1, \dots, f_N$ fonksiyonları integrallenebilirdir. @thm:lint-absolute-continuity gereğince öyle bir $\delta > 0$ vardır ki $\mu(A) < \delta$ olduğunda bu $N + 1$ fonksiyonun her biri, yani her $g$ için $\int_A |g| < \varepsilon$ olur. $\int |f_n| \le \int |f| + \int |f_n - f|$ olduğundan $\int |f_n|$ integralleri bir $C$ ile sınırlıdır. @prop:lint-markov gereğince $M > \frac{C}{\delta}$ için $\mu(\{|f_n| > M\}) \le \frac{C}{M} < \delta$ olur. O zaman $n \le N$ için $\int_{\{|f_n| > M\}} |f_n| < \varepsilon$ olur. $n > N$ için, $A = \{|f_n| > M\}$ ile şu olur:
$$ \int_A |f_n| \le \int_A |f_n - f| + \int_A |f| < \varepsilon + \varepsilon . $$
Böylece $M > \frac{C}{\delta}$ olan her $M$ için $\tau(M) \le 2\varepsilon$ olur.
:::

::: solution exr:mct-ui-equivalent
$\mathcal{F}$ düzgün integrallenebilir olsun. Madde 1, @sec:mct-uniform-integrability kısmındaki üçüncü olgudur. Madde 2 için $\tau(M) < \frac{\varepsilon}{2}$ olacak biçimde $M$ seçin ve $\delta = \frac{\varepsilon}{2M}$ alın. $\mu(A) < \delta$ ise şu olur:
$$ \int_A |f| \le \int_{A \cap \{|f| \le M\}} |f| + \int_{\{|f| > M\}} |f| \le M \mu(A) + \tau(M) < \varepsilon . $$
Tersine, madde 1 ve 2 geçerli olsun ve her $f \in \mathcal{F}$ için $\int |f| \le C$ olsun. $\varepsilon$ verildiğinde madde 2'den $\delta$ alın. @prop:lint-markov gereğince $M > \frac{C}{\delta}$ ve her $f$ için $\mu(\{|f| > M\}) \le \frac{C}{M} < \delta$ olur. Böylece her $f$ için $\int_{\{|f| > M\}} |f| < \varepsilon$ olur ve $\tau(M) \le \varepsilon$ çıkar.
:::

::: solution exr:mct-densities-converge
$(f - f_n)^+ \le f$ olduğundan, $f$ integrallenebilir olduğundan ve hemen her yerde $(f - f_n)^+ \to 0$ olduğundan @thm:mct-dominated, $\int (f - f_n)^+ \to 0$ verir. Bir $y$ gerçek sayısı için $|y| = 2 y^+ - y$ olur, yani $|f_n - f| = 2 (f - f_n)^+ - (f - f_n)$ olur ve şu elde edilir:
$$ \int |f_n - f| = 2 \int (f - f_n)^+ + \int f_n - \int f \to 0 + 0 . $$
İğnelerde $\int t_n = 1$ ama limit olan $0$'ın integrali $0$'dır, bu yüzden orada $\int f_n \to \int f$ sağlanmaz. $\int f_n \to \int f$ koşulu, kütlenin kaçmasını engelleyen şeyin tam kendisidir.
:::

::: solution exr:mct-levi
$G = \sum_k g_k$ olsun. @prop:mct-series gereğince $\int G = \sum_k \int g_k < \infty$ olur. Demek ki $G$ integrallenebilirdir ve @prop:lint-finite-ae gereğince hemen her yerde sonludur.

İkinci soru için $g_k = \frac1k \mathbf{1}_{[0, 1]}$ olsun. O zaman $\int g_k = \frac1k \to 0$, ama $\sum_k g_k$, $[0, 1]$'in her noktasında $\infty$'dur.
:::
