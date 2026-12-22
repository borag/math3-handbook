---
title: Çözümler
source: content/N6-measure/05-lebesgue-integral/solutions.md
source_hash: "6f93ede1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lint-simple
1. Standart biçim $4 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{(1, 4]}$ ifadesidir ve integrali $4 + 3 = 7$'dir. Çakışan kümelerle $3 \cdot 1 + 1 \cdot 4 = 7$ bulunur.
2. İntegraller $3$ ve $\infty$'dur.
3. Standart biçim, ölçüsü $\infty$ olan $\mathbb{R} \setminus [0, 1]$ kümesinde $0$ değerini alır. İntegralin $1$ olması için $0 \cdot \infty$ çarpımı $0$ olmalıdır.
:::

::: answer chk:lint-nonnegative
1. $n = 1$ için $1$'deki üst sınır etkilidir: $\varphi_1$, $[0, \frac14)$, $[\frac14, \frac12)$ ve $[\frac12, 1]$ üzerinde sırasıyla $0$, $\frac12$ ve $1$ değerlerini alır, bu yüzden $\int \varphi_1 \, dm = \frac58$. $n \ge 2$ için $n$'deki üst sınır rol oynamaz ve $k = 0, \dots, 2^{n+1} - 1$ için $[k/2^{n+1}, (k + 1)/2^{n+1})$ üzerinde $\varphi_n = 2^{-n} k$ olur. Böylece $\int \varphi_n \, dm = 2^{-n} \cdot 2^{-n-1} \sum k = 1 - 2^{-n-1}$ ve limit $1 = \int_0^1 2x \, dx$ olur.
2. $0 \le \int g \le \int f = 0$, bu yüzden $\int g \, d\mu = 0$.
3. $\varphi_n$ fonksiyonları $\mathbf{1}_{[0, \infty)}$ fonksiyonuna artarak yakınsar, bu yüzden $\int \mathbf{1}_{[0, \infty)} \, dm = \lim n = \infty$.
:::

::: answer chk:lint-examples
1. @prop:lint-counting gereğince $\sum \big( \frac1n - \frac{1}{n+1} \big) = 1$.
2. $(1 + 1) + (4 + 1) = 7$.
3. $\{f > 0\}$ kümesi, $\{f > 1/n\}$ kümelerinin birleşimidir. Bu yüzden bunlardan biri sayılamazdır, dolayısıyla sonsuzdur. O zaman $\int f \, d\mu \ge \frac1n \mu\{f > 1/n\} = \infty$.
:::

::: answer chk:lint-integrable
1. $f = x(x - 1)(x + 1)$, $(-1, 0) \cup (1, 2]$ üzerinde pozitiftir. Bu yüzden orada $f^+ = x^3 - x$, başka yerlerde $0$'dır. $[-2, -1) \cup (0, 1)$ üzerinde $f^- = x - x^3$, başka yerlerde $0$'dır.
2. Hayır: $\int_1^b \frac{dx}{x} = \log b \to \infty$. Evet: $\int_1^\infty \frac{dx}{x^2} = 1$. İkisi de @thm:lint-improper teoreminden çıkar.
3. $m\{|f| \ge 10\} \le \frac{5}{10} = \frac12$.
:::

::: answer chk:lint-riemann
1. Riemann integrallenebilir değildir (@prop:ri-dirichlet). Lebesgue integrali $m(\mathbb{Q} \cap [0, 1]) = 0$ olan bir basit fonksiyondur.
2. Evet. $|\cos x / x^2| \le 1/x^2$ olduğundan mutlak değerin has olmayan integrali yakınsar ve @thm:lint-improper uygulanır.
3. $k = \lfloor 2^n f(x_i) \rfloor$ olmak üzere her $k \, 2^{-n}$ terimi en çok $f(x_i)$ kadardır ve $f(x_i) - 2^{-n}$ değerinden büyüktür. Böylece Lebesgue toplamı, Riemann toplamının $2^{-n}$'den daha az altında kalır.
:::

::: answer chk:lint-functional
1. $2$; bu, $y = -5$ ile @prop:lint-translation önermesinin 2. maddesinden çıkar.
2. Madde 1 gereğince $\int y \, d(T_*m) = \int_0^1 x^2 \, dx = \frac13$.
3. $\delta = 0.0025$. $m(A) = a$ ise $\int_A x^{-1/2} \, dx \le \int_0^a x^{-1/2} \, dx = 2\sqrt{a}$ olur. Çünkü $A \setminus (0, a)$ ve $(0, a) \setminus A$ kümelerinin ölçüleri aynıdır, birincisinde $f \le a^{-1/2}$, ikincisinde $f \ge a^{-1/2}$ olur. $a < 0.0025$ için bu değer $0.1$'den küçüktür.
:::

::: answer chk:lint-link-p1
1. $X = 1 \cdot \mathbf{1}_{\{X = 1\}} + 2 \cdot \mathbf{1}_{\{X = 2\}} + 3 \cdot \mathbf{1}_{\{X = 3\}}$, bu yüzden $\mathbb{E}[X] = \frac12 + \frac23 + \frac12 = \frac53$.
2. $\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$.
3. @prop:lint-zero-ae gereğince hemen hemen kesin olarak $X^2 = 0$, dolayısıyla hemen hemen kesin olarak $X = 0$.
:::

## Alıştırmalar

::: solution exr:lint-three-values
Lebesgue ölçüsü için $2 + 3 + \frac12 \cdot 4 = 7$. Tam sayı noktaları için $[0, 2)$ aralığında bunlardan $2$, $[2, 3)$ aralığında $1$, $[3, 7)$ aralığında $4$ tane vardır. Bu yüzden integral yine $2 + 3 + 2 = 7$ olur. $\delta_{5/2}$ için sonuç $\varphi(5/2) = 3$'tür.
:::

::: solution exr:lint-counting-finite
$f$ en çok $n$ değer alır ve her küme ölçülebilir olduğundan $f$ basittir. Standart biçimi $\sum_v v \, \mathbf{1}_{\{f = v\}}$ ifadesidir ve $\mu\{f = v\}$, $f(k) = v$ olan $k$'lerin sayısıdır. Böylece $\int f \, d\mu = \sum_v v \, \#\{k : f(k) = v\} = \sum_k f(k)$. Gerçek değerli $f$ için $\int |f| \, d\mu = \sum_k |f(k)| < \infty$. Son olarak $\int k^2 \, d\mu(k) = \frac{n(n + 1)(2n + 1)}{6}$.
:::

::: solution exr:lint-parts-sine
$[0, 2\pi]$ üzerinde $f^+$, $[0, \pi]$ üzerinde $\sin x$, sonrasında $0$'dır. $f^-$ ise $[\pi, 2\pi]$ üzerinde $-\sin x$, öncesinde $0$'dır. @thm:lint-riemann gereğince $\int f^+ = 2$, $\int f^- = 2$, $\int f = 0$ ve $\int |f| = 4$. $[0, \frac{3\pi}{2}]$ üzerinde $\int f^+ = 2$ ve $\int f^- = \int_\pi^{3\pi/2} (-\sin x) \, dx = 1$, bu yüzden $\int f = 1$ ve $\int |f| = 3$.
:::

::: solution exr:lint-form-independent
$A_i \cap B_j$ kümeleri ayrıktır ve $A_i$, $A_i \cap B_1, \dots, A_i \cap B_l$ kümelerinin birleşimidir. Bu yüzden $\mu(A_i) = \sum_j \mu(A_i \cap B_j)$ olur, $B_j$ için de aynısı geçerlidir. $A_i \cap B_j$ boş değilse içindeki bir nokta $a_i = b_j$ verir. Boşsa ölçüsü $0$'dır. İki durumda da $a_i \mu(A_i \cap B_j) = b_j \mu(A_i \cap B_j)$ olur, böylece
$$ \sum_i a_i \mu(A_i) = \sum_{i, j} a_i \mu(A_i \cap B_j) = \sum_{i, j} b_j \mu(A_i \cap B_j) = \sum_j b_j \mu(B_j) . $$
:::

::: solution exr:lint-markov-square
1. $\int_0^2 x^2 \, dx = \frac83$ ve $0 \le t \le 4$ için $m\{x^2 \ge t\} = m([\sqrt t, 2]) = 2 - \sqrt t$. $t = 1$ için kesin değer $1$, sınır $\frac83$'tür. $t = 3$ için kesin değer $2 - \sqrt3 \approx 0.268$, sınır $\frac89 \approx 0.889$'dur.
2. $h = g - t \mathbf{1}_{\{g \ge t\}} \ge 0$ olsun. @thm:lint-additive gereğince $\int g = \int h + t \mu\{g \ge t\}$ ve bütün terimler sonludur. Bu yüzden eşitlik ancak ve ancak $\int h = 0$ ise, yani @prop:lint-zero-ae gereğince hemen her yerde $h = 0$ ise sağlanır. Bir noktada ancak ve ancak orada $g = 0$ ya da $g = t$ ise $h = 0$ olur.
:::

::: solution exr:lint-inverse-sqrt
Her $s_n$ sonlu sayıda değer alır ve her değeri sonlu sayıda aralığın ve noktanın birleşimi üzerinde alır, bu yüzden $s_n$ basittir. $s_n$ fonksiyonları her noktada $f$'ye artarak yakınsar ve $f(0) = 0$'dır. $((k - 1)/2^n, k/2^n)$ üzerinde değer $(k/2^n)^{-1/2}$'dir, bu yüzden $N = 2^n$ ile
$$ \int s_n \, dm = \sum_{k=1}^N 2^{-n} (k/2^n)^{-1/2} = 2^{-n/2} \sum_{k=1}^N k^{-1/2} . $$
Sınırlar, $\int_k^{k+1} x^{-1/2} \, dx \le k^{-1/2} \le \int_{k-1}^k x^{-1/2} \, dx$ eşitsizliğinden çıkar (ikincisi $k \ge 2$ için). Bunlar $2\sqrt{1 + 2^{-n}} - 2^{1 - n/2} \le \int s_n \le 2 - 2^{-n/2}$ sonucunu verir. İki taraf da $2$'ye yakınsar, dolayısıyla @thm:lint-simple-increasing gereğince $\int f \, dm = 2$.
:::

::: solution exr:lint-dirichlet
$f_n$, $n$ nokta dışında $0$'dır, bu yüzden Riemann integrali $0$'dır. Ayrıca $f_n \le f_{n+1}$. $x = q_k$ noktasında $n \ge k$ için $f_n(x) = 1$, irrasyonel bir $x$ için $f_n(x) = 0$ olur. Böylece $f_n \to \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ ve bu fonksiyon @prop:ri-dirichlet gereğince Riemann integrallenebilir değildir. $f_n$ fonksiyonları integrali $0$ olan basit fonksiyonlardır, bu yüzden @thm:lint-simple-increasing limit için Lebesgue integralini $0$ verir. $m(\mathbb{Q}) = 0$ olduğundan böyle olması gerekir. @thm:lint-linear gereğince $\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx = 1 - 0 = 1$.
:::

::: solution exr:lint-dirac-sum
@prop:lint-counting ispatı Borel kümeleri için de işler: basit bir $\varphi$ için $\int \varphi \, d\mu = \sum_k 2^{-k} \varphi(1/k)$ olur ve merdivenler bunu her ölçülebilir $f \ge 0$ için verir. Böylece $\mu([0, 1]) = \sum 2^{-k} = 1$, $\int x \, d\mu = \sum_k \frac{2^{-k}}{k} = \log 2$ ve $\int x^{-1} \, d\mu = \sum_k k \, 2^{-k} = 2$. Demek ki $x^{-1}$, $0$'da $\infty$ olsa da integrallenebilirdir: $0$ noktasının ölçüsü $0$'dır. Her $1/k$ rasyoneldir, bu yüzden irrasyonellerin $\mu$ ölçüsü $0$'dır.
:::

::: solution exr:lint-dilation
$g(x) = e^{-x^2/2}$ olsun. O zaman $e^{-(x - a)^2/(2\sigma^2)} = g((x - a)/\sigma)$. @prop:lint-translation önermesinin 2. maddesi gereğince $a$ kadar kaydırma integrali değiştirmez, $r = 1/\sigma$ ile madde 3 gereğince $\int g(x/\sigma) \, dx = \sigma \int g = \sigma \sqrt{2\pi}$. İlk integral, $[0, \infty)$ ve $(-\infty, 0]$ üzerinde @thm:lint-improper gereğince bir Lebesgue integralidir, çünkü $g \ge 0$ süreklidir ve has olmayan integrali yakınsar.
:::

::: solution exr:lint-finite-not-integrable
$x > 0$ için $f(x) = 1/x$ ve $f(0) = 0$ olsun. @thm:lint-improper gereğince $\int f \, dm = \lim_{c \to 0^+} \int_c^1 \frac{dx}{x} = \lim (-\log c) = \infty$. Sayma ölçüsü için $a_n = 1/n$ dizisinde $\int a \, d\mu = \sum 1/n = \infty$.
:::

::: solution exr:lint-simple-increasing-egorov
Her basit $\psi \le f$ için $\lim \int \varphi_n \ge \int \psi$ olduğunu göstermeliyiz, çünkü diğer yön monotonluktan gelir. $\varphi_n$ ve $f$ gerçek değerlidir ve $\mu(X) < \infty$ olduğundan Egorov teoremi, $\mu(X \setminus E) < \varepsilon$ olan ve üzerinde $\varphi_n$'nin $f$'ye düzgün yakınsadığı bir $E$ verir. Yeterince büyük $n$ için $E$ üzerinde $\varphi_n \ge f - \varepsilon \ge \psi - \varepsilon$ olur. Böylece her yerde $\varphi_n + \varepsilon \mathbf{1}_E \ge \psi \mathbf{1}_E$ ve $\psi \le \psi \mathbf{1}_E + M \mathbf{1}_{X \setminus E}$. @prop:lint-well-defined gereğince
$$ \int \varphi_n \, d\mu \ge \int \psi \mathbf{1}_E \, d\mu - \varepsilon \mu(E) \ge \int \psi \, d\mu - M\varepsilon - \varepsilon \mu(X) . $$
Önce $n \to \infty$, sonra $\varepsilon \to 0$ yapın ve $\psi$ üzerinden supremum alın.
:::

::: solution exr:lint-linear-ae
$N = \{|f| = \infty\} \cup \{|g| = \infty\}$ olsun. @prop:lint-finite-ae gereğince $\mu(N) = 0$. $f \mathbf{1}_{N^c}$ ve $g \mathbf{1}_{N^c}$ fonksiyonları gerçek değerli ve integrallenebilirdir, hemen her yerde $f$ ve $g$'ye eşittir. Bu yüzden @prop:lint-zero-ae gereğince integralleri de aynıdır. Şimdi $h = f \mathbf{1}_{N^c} + g \mathbf{1}_{N^c}$ ve @thm:lint-linear, $\int h = \int f + \int g$ sonucunu verir.
:::

::: solution exr:lint-riemann-upper
$P_{n+1}$ bölüntüsünün bir parçası $P_n$ bölüntüsünün bir parçasının içindedir ve daha küçük bir küme üzerindeki supremum daha küçüktür. Böylece $S_1 \ge S_2 \ge \dots \ge f$ olur ve $S_1 - S_n \ge 0$ fonksiyonları basittir ve artar. $f$'nin hiçbir $P_n$ içinde olmayan her süreklilik noktasında $S_n \to f$. Böylece @thm:lint-riemann ispatındaki gibi, sıfır ölçülü bir $N$ kümesi dışında $S_1 - S_n \to S_1 - f$. Sonra $\mathbf{1}_{N^c}$ çarpanıyla uygulanan @thm:lint-simple-increasing şunu verir:
$$ \int (S_1 - f) \, dm = \lim_n \int (S_1 - S_n) \, dm = U(f, P_1) - \lim_n U(f, P_n) . $$
Bu sayıların hepsi sonludur ve @thm:lint-linear, $\int f \, dm = \lim_n U(f, P_n)$ sonucunu verir. Bu da @cor:ri-sequence-of-partitions gereğince Riemann integralidir.
:::

::: solution exr:lint-absolute-continuity-sequences
1. $\varepsilon > 0$ olsun ve @thm:lint-absolute-continuity içinden $\delta$ değerini alın. @prop:lint-markov gereğince $M > \int |f| / \delta$ olduğunda $\mu\{|f| > M\} \le \frac1M \int |f| \, d\mu < \delta$. O zaman $\int_{\{|f| > M\}} |f| \, d\mu < \varepsilon$.
2. $x < y$ için $F(y) - F(x) = \int_{(x, y]} f \, dt$ olur; bu, $x$ ve $y$ işaretlerinin her durumunda @thm:lint-linear teoreminden çıkar. Bu yüzden $y - x < \delta$ olduğunda $|F(y) - F(x)| \le \int_{(x, y]} |f| \, dt < \varepsilon$.
3. Her $\delta > 0$ için $\int_{(0, \delta)} \frac{dx}{x} = \infty$ ve $M \ge 1$ için $\{1/x > M\} = (0, 1/M)$. Bu yüzden iki önerme de geçersizdir.
:::

::: solution exr:lint-lebesgue-1904
$\varphi = \sum_i y_{i-1} \mathbf{1}_{E_i}$ ve $\psi = \sum_i y_i \mathbf{1}_{E_i}$ olsun. $E_i$ kümeleri ölçülebilir ve ayrıktır, $[a, b]$ aralığını örter. Böylece $\varphi \le f < \psi$ ve $\psi - \varphi \le \max_i (y_i - y_{i-1})$. İkisi de sonlu ölçülü bir küme üzerinde sınırlıdır, bu yüzden integrallenebilirdir ve @thm:lint-linear gereğince $\int \varphi = s$ ve $\int \psi = S$. Monotonluk $s \le \int f \le S$ verir ve $S - s = \sum_i (y_i - y_{i-1}) m(E_i) \le (b - a) \max_i (y_i - y_{i-1})$. Lebesgue, $s$ ve $S$'nin ortak limitini integrali olarak aldı. Burada $s$ ve $S$, $f$'nin altındaki ve üstündeki basit fonksiyonların integralleridir. Sonlu ölçülü bir kümede sınırlı $f$ için iki limit, @def:lint-nonnegative içindeki supremumla uyuşur. Supremum, $f$ sınırlı olmadığında ya da $\mu(X) = \infty$ olduğunda da işler; bu durumlarda üst toplamlar sonsuz olabilir.
:::

::: solution exr:lint-daniell-1918
1. Basamak fonksiyonları basittir ve $[a, b]$ üzerinde integrallenebilirdir. $s_1 - s_n \ge 0$ fonksiyonları artar ve her noktada $s_1$'e yakınsar. @thm:lint-simple-increasing gereğince $\int (s_1 - s_n) \to \int s_1$, bu yüzden $\int s_n = \int s_1 - \int (s_1 - s_n) \to 0$.
2. Dini teoremi gereğince yakınsama kompakt $[a, b]$ üzerinde düzgündür, bu yüzden $\int_a^b h_n \le (b - a) \max h_n \to 0$.
3. $h_n(x) = \max(0, 1 - nx)$ olsun. O zaman $h_n \ge 0$ fonksiyonları sürekli ve sınırlıdır, her $x \in (0, 1]$ için $h_n \downarrow 0$ ve her $n$ için $I(h_n) = 1$. Böylece $I$ doğrusal ve pozitiftir ama Daniell koşulunu sağlamaz. Bölüm 6, bir ölçüye ait integralin bu koşulu sağladığını gösterir. Bu yüzden $I$, $(0, 1]$ üzerinde hiçbir ölçünün integrali değildir.
:::

::: solution exr:lint-level-compute
Riemann toplamının $0.378530$ kesin değerinden uzaklığı $6 \times 10^{-9}$'dan azdır. Lebesgue toplamları şunu verir:

| $n$ | kesin değer eksi Lebesgue toplamı | fark bölü $2^{-n}$ |
|---|---|---|
| $2$ | $0.1126$ | $0.450$ |
| $4$ | $0.0311$ | $0.497$ |
| $6$ | $7.70 \times 10^{-3}$ | $0.493$ |
| $8$ | $1.96 \times 10^{-3}$ | $0.501$ |
| $10$ | $4.89 \times 10^{-4}$ | $0.501$ |
| $12$ | $1.22 \times 10^{-4}$ | $0.500$ |
| $14$ | $3.05 \times 10^{-5}$ | $0.500$ |
| $16$ | $7.63 \times 10^{-6}$ | $0.500$ |

Bir hücredeki fark, $2^{-n}$ ile $2^n f(x_i)$ değerinin kesir kısmının çarpımıdır. Büyük $n$ için bu kesir kısımlar $[0, 1)$ üzerinde eşit dağılır, bu yüzden ortalamaları $\frac12$'ye yakınsar ve Lebesgue toplamının hatası yaklaşık $2^{-n-1}$ olur.
:::

::: solution exr:lint-lean
`lintegral_indicator_one`, ilk iddiayı ölçülebilir bir küme için ifade eder. Aralık için `Real.volume_Icc`, `ENNReal.ofReal (2 - 0)` ölçüsünü verir ve `norm_num` işi bitirir.

```lean
import Mathlib

open MeasureTheory

theorem lintegral_indicator_one_example {α : Type*} [MeasurableSpace α] (μ : Measure α)
    {s : Set α} (hs : MeasurableSet s) :
    ∫⁻ x, s.indicator 1 x ∂μ = μ s :=
  lintegral_indicator_one hs

example : ∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2 := by
  rw [lintegral_indicator_one measurableSet_Icc, Real.volume_Icc]
  norm_num
```
:::
