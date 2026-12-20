---
title: Alıştırmalar
source: content/N6-measure/05-lebesgue-integral/exercises.md
source_hash: "5ced607c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lint-three-values {level=1}
$\mathbb{R}$ üzerinde $\varphi = \mathbf{1}_{[0, 2)} + 3 \cdot \mathbf{1}_{[2, 3)} + \frac12 \mathbf{1}_{[3, 7)}$ olsun. $\int \varphi \, d\mu$ değerini Lebesgue ölçüsü için, Borel kümeleri üzerinde $\mu(E) = \#(E \cap \mathbb{Z})$ ölçüsü için ve $\delta_{5/2}$ için hesaplayın.
:::

::: exercise exr:lint-counting-finite {level=1}
$X = \{1, \dots, n\}$ kümesi sayma ölçüsüyle verilsin. @def:lint-simple-integral tanımından yararlanarak her $f : X \to [0, \infty)$ fonksiyonunun basit olduğunu ve $\int f \, d\mu = \sum_{k=1}^n f(k)$ olduğunu, ayrıca her $f : X \to \mathbb{R}$ fonksiyonunun integrallenebilir olduğunu gösterin. $\int k^2 \, d\mu(k)$ değerini hesaplayın.
:::

::: exercise exr:lint-parts-sine {level=1}
$[0, 2\pi]$ üzerinde $f(x) = \sin x$ için $f^+$ ve $f^-$ fonksiyonlarını bulun. $\int f^+$, $\int f^-$, $\int f$ ve $\int |f|$ değerlerini hesaplayın. Aynısını $[0, \frac{3\pi}{2}]$ üzerinde yapın.
:::

::: exercise exr:lint-form-independent {level=2}
$\sum_{i=1}^k a_i \mathbf{1}_{A_i} = \sum_{j=1}^l b_j \mathbf{1}_{B_j}$ olsun. Burada $A_i$ kümeleri ayrık ve birleşimleri $X$, $B_j$ kümeleri ayrık ve birleşimleri $X$'tir ve bütün $a_i, b_j \ge 0$'dır. @prop:lint-well-defined önermesini kullanmadan $\sum_i a_i \mu(A_i) = \sum_j b_j \mu(B_j)$ olduğunu gösterin.
:::

::: exercise exr:lint-markov-square {level=2}
Lebesgue ölçüsüyle $[0, 2]$ üzerinde $f(x) = x^2$ olsun.

1. @prop:lint-markov önermesindeki sınırı, $t = 1$ ve $t = 3$ için $m\{f \ge t\}$ değerinin kesin değeriyle karşılaştırın.
2. $g \ge 0$ ölçülebilir olsun, $\int g \, d\mu < \infty$ olsun ve $t > 0$ olsun. $g$ için Markov eşitsizliğinde eşitliğin ancak ve ancak hemen her yerde $g \in \{0, t\}$ ise sağlandığını gösterin.
:::

::: exercise exr:lint-inverse-sqrt {level=2}
$s_n$, N3'teki @ex:leb-unbounded örneğinin basamak fonksiyonları olsun. Bunlar $(0, 1]$ üzerinde $f(x) = x^{-1/2}$ fonksiyonuna artarak yakınsar. $s_n$ fonksiyonlarının basit olduğunu gösterin. @thm:lint-simple-increasing teoremini ve $2\sqrt{N + 1} - 2 \le \sum_{k=1}^N k^{-1/2} \le 2\sqrt{N} - 1$ sınırlarını kullanarak $\int_{(0, 1]} f \, dm = 2$ olduğunu gösterin.
:::

::: exercise exr:lint-dirichlet {level=2}
$q_1, q_2, \dots$, $[0, 1]$ içindeki rasyonel sayıların bir listesi olsun ve $f_n = \mathbf{1}_{\{q_1, \dots, q_n\}}$ olsun. Her $f_n$ fonksiyonunun Riemann integrallenebilir olduğunu ve integralinin $0$ olduğunu, $f_n$ fonksiyonlarının Riemann integrallenebilir olmayan $\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ fonksiyonuna artarak yakınsadığını ve Lebesgue integrallerinin iyi davrandığını gösterin. $\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx$ değeri nedir?
:::

::: exercise exr:lint-dirac-sum {level=2}
$[0, 1]$ aralığının Borel kümeleri üzerinde $\mu = \sum_{k=1}^\infty 2^{-k} \delta_{1/k}$ olsun. $\mu([0, 1])$, $\int x \, d\mu$ ve $\int x^{-1} \, d\mu$ değerlerini hesaplayın; burada $0$ noktasında $x^{-1} = \infty$ alınır. $x^{-1}$ fonksiyonu $\mu$ için integrallenebilir mi? İrrasyonel sayılar kümesinde $\mu$ sıfıra eşit mi?
:::

::: exercise exr:lint-dilation {level=2}
$\int_{\mathbb{R}} e^{-x^2/2} \, dx = \sqrt{2\pi}$ eşitliğini ve @prop:lint-translation önermesini kullanarak $a \in \mathbb{R}$ ve $\sigma > 0$ için $\int_{\mathbb{R}} e^{-(x - a)^2/(2\sigma^2)} \, dx$ değerini hesaplayın. İlk integral neden bir Lebesgue integralidir?
:::

::: exercise exr:lint-finite-not-integrable {level=2}
@prop:lint-finite-ae önermesinin karşıtının geçersiz olduğunu gösterin: $\int f \, dm = \infty$ olan ölçülebilir bir $f : [0, 1] \to [0, \infty)$ bulun. $\mathbb{N}$ üzerindeki sayma ölçüsü için integrallenebilir olmayan ve $a_n \to 0$ olan bir $a$ dizisi bulun.
:::

::: exercise exr:lint-simple-increasing-egorov {level=3}
$\mu(X) < \infty$ ve $f$ sonlu değerli olduğunda @thm:lint-simple-increasing teoremi için ikinci bir ispat verin. $\psi \le f$ basit bir fonksiyon ve $\varepsilon > 0$ olsun. Egorov teoremini (@thm:mfn-egorov) kullanarak $\lim_n \int \varphi_n \, d\mu \ge \int \psi \, d\mu - \varepsilon (M + \mu(X))$ olduğunu gösterin; burada $M = \max \psi$'dir.
:::

::: exercise exr:lint-linear-ae {level=3}
$f$ ve $g$, $\overline{\mathbb{R}}$ değerli integrallenebilir fonksiyonlar olsun. O zaman $f + g$ bazı noktalarda tanımsız olabilir. $f$ ve $g$'nin ikisi de sonlu olduğu yerde $h = f + g$, başka yerlerde $h = 0$ olsun. $h$'nin integrallenebilir olduğunu ve $\int h \, d\mu = \int f \, d\mu + \int g \, d\mu$ olduğunu gösterin.
:::

::: exercise exr:lint-riemann-upper {level=3}
@thm:lint-riemann teoremindeki formül için üst basamak fonksiyonlarıyla ikinci bir ispat verin. $S_n$, $P_n$'nin her açık parçasında $f$'nin supremumu, $P_n$'nin noktalarında ise $f$ olsun. $S_1 - S_n$ basit fonksiyonlarının hemen her yerde $S_1 - f$ fonksiyonuna artarak yakınsadığını gösterin ve $\int f \, dm = \lim_n U(f, P_n)$ sonucunu çıkarın.
:::

::: exercise exr:lint-absolute-continuity-sequences {level=3}
$f$ integrallenebilir olsun.

1. $M \to \infty$ iken $\int_{\{|f| > M\}} |f| \, d\mu \to 0$ olduğunu gösterin. @prop:lint-markov önermesini ve @thm:lint-absolute-continuity teoremini kullanın.
2. $f$, $\mathbb{R}$ üzerinde integrallenebilir olduğunda $F(x) = \int_0^x f(t) \, dt$ fonksiyonunun $\mathbb{R}$ üzerinde düzgün sürekli olduğunu gösterin.
3. $(0, 1]$ üzerinde $f(x) = 1/x$ için madde 1'in ve @thm:lint-absolute-continuity teoreminin geçersiz olduğunu gösterin.
:::

::: exercise exr:lint-lebesgue-1904 {level=4 source=lebesgue1904}
Lebesgue'in 1904 tarihli dersleri, sınırlı bir fonksiyonun görüntü kümesini parçalara böler [@lebesgue1904]. $f$, $[a, b]$ üzerinde ölçülebilir olsun ve $l \le f < L$ olsun. $l = y_0 < y_1 < \dots < y_n = L$ için $E_i = \{y_{i-1} \le f < y_i\}$ olsun ve şu iki toplamı alın:
$$ s = \sum_{i=1}^n y_{i-1} \, m(E_i), \qquad S = \sum_{i=1}^n y_i \, m(E_i) . $$
$s \le \int_a^b f \, dx \le S$ ve $S - s \le (b - a) \max_i (y_i - y_{i-1})$ olduğunu gösterin. Böylece parçalar küçüldükçe iki toplam da integrale yakınsar; Lebesgue'in tanımı budur. Bunu @def:lint-nonnegative ile karşılaştırın.
:::

::: exercise exr:lint-daniell-1918 {level=4 source=daniell1918}
Daniell, bir fonksiyon uzayı üzerindeki doğrusal bir $I$ dönüşümünden, tek bir koşulla bir integral kurdu: her noktada $h_n \ge 0$ ve $h_n \downarrow 0$ ise $I(h_n) \to 0$ olmalıdır [@daniell1918].

1. $s_n \ge 0$, $[a, b]$ üzerinde her noktada $s_n \downarrow 0$ olan basamak fonksiyonları olsun. @thm:lint-simple-increasing teoremini kullanarak $\int_a^b s_n \to 0$ olduğunu gösterin.
2. $[a, b]$ üzerinde $h_n \ge 0$ sürekli ve $h_n \downarrow 0$ ise aynısını Dini teoremiyle gösterin.
3. $(0, 1]$ üzerinde limiti var olan sınırlı sürekli fonksiyonlar için $I(h) = \lim_{x \to 0^+} h(x)$ dönüşümünde koşulun neden sağlanmadığını açıklayın.
:::

::: exercise exr:lint-level-compute {level=2 compute=true}
@alg:lint-level-sum algoritmasını $[0, 1]$ üzerinde $f(x) = x \sin(1/x)$ için $M = 2^{20}$ hücre ve $n = 2, 4, \dots, 16$ ile çalıştırın. Lebesgue toplamının hatasını ve iki toplam arasındaki farkın $2^{-n}$'ye oranını bir tabloda gösterin. Oranın limitini açıklayın.
:::

::: exercise exr:lint-lean {level=2 lean=true}
Mathlib ile Lean'de bir $X \to [0, \infty]$ fonksiyonunun integrali `∫⁻ x, f x ∂μ` ile yazılır. Ölçülebilir bir `s` kümesinin gösterge fonksiyonunun integralinin `lintegral_indicator_one` ile `μ s` olduğunu ispatlayın. Sonra Lebesgue ölçüsü `volume` için `∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2` eşitliğini ispatlayın.
:::
