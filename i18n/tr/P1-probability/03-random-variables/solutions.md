---
title: Çözümler
source: content/P1-probability/03-random-variables/solutions.md
source_hash: "3d76035a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rv-random-variables
1. $\{X = 1\} = \{\mathrm{HTT}, \mathrm{THT}, \mathrm{TTH}\}$ ve $\{Y = 2\} = \{\mathrm{THH}, \mathrm{THT}\}$. $\{X = Y\}$ olayı $\{\mathrm{TTT}, \mathrm{HTT}, \mathrm{THH}\}$ kümesidir. Ortak değerler 0, 1 ve 2'dir, bu yüzden $\mathbb{P}(X = Y) = \frac38$.
2. $X$ bir rastgele değişken değildir, çünkü $\{X \le 1\} = \{1\}$ kümesi $\mathcal{F}$ içinde değildir. $Y$, $\{1, 2\}$ üzerinde 1 değerini, $\{3, 4\}$ üzerinde 2 değerini alır. Bu yüzden her $\{Y \le y\}$ kümesi $\varnothing$, $\{1, 2\}$ ya da $\Omega$ olur ve $Y$ bir rastgele değişkendir. $Z$ sabiti de bir rastgele değişkendir, çünkü $\{Z \le z\}$ kümesi $\varnothing$ ya da $\Omega$'dır.
3. Tek noktalı $\{x\} = [x, x]$ kümesi kapalı bir aralıktır, dolayısıyla bir Borel kümesidir ve $\{X = x\} = X^{-1}(\{x\})$. Borel kümeleri kullanmadan: $\{X = x\} = \{X \le x\} \setminus \bigcup_n \{X \le x - \frac1n\}$.
:::

::: answer chk:rv-distributions
1. $\mu_S(\{2, 3, 12\}) = \frac{1 + 2 + 1}{36} = \frac19$ ve $\mu_S([0, 4.5]) = \mathbb{P}(S \le 4) = \frac{1 + 2 + 3}{36} = \frac16$.
2. $\mu_X([0.5, 1]) = \mathbb{P}(\frac14 \le \omega \le \frac12) = \frac14$ ve $\mu_X([1, 5]) = \mathbb{P}(\omega \ge \frac12) = \frac12$. Evet: her $I$ aralığı için $\mu_X(I)$, $I \cap [0, 2]$ uzunluğunun yarısıdır. Bu yüzden $\mu_X$ ile $[0, 2]$ üzerindeki düzgün olasılığın dağılım fonksiyonu aynıdır ve @thm:cdf-determines-distribution gereğince ikisi eşittir.
3. Örneğin $X(\omega) = \omega$ ve $Y(\omega) = 7 - \omega$. İkisi de $\{1, \ldots, 6\}$ üzerinde düzgündür, ama $X(1) = 1$ iken $Y(1) = 6$.
:::

::: answer chk:rv-distribution-functions
1. $F$, $(-\infty, 1)$ üzerinde 0, $[1, 2)$ üzerinde $\frac12$, $[2, 4)$ üzerinde $\frac56$ ve $[4, \infty)$ üzerinde 1'dir. Böylece $F(3) = \frac56$, $F(4) = 1$ ve $F(4-) = \frac56$.
2. $\mathbb{P}(1 < T \le 2) = F(2) - F(1) = e^{-1} - e^{-2} \approx 0.233$. $e^{-t} = \frac12$ denkleminden $t = \ln 2 \approx 0.693$ bulunur.
3. $G$ bir dağılım fonksiyonudur: sürekli ve artandır, limitleri 0 ve 1'dir. $H$ değildir, çünkü $[\frac{\pi}{2}, \frac{3\pi}{2}]$ üzerinde azalır ve $\pm \infty$'da limiti yoktur.
:::

::: answer chk:rv-discrete
1. $\sum_{k \ge 0} 3^{-k} = \frac32$, bu yüzden $c = \frac23$. Sonra $\mathbb{P}(X \ge 2) = \frac23 \sum_{k \ge 2} 3^{-k} = \frac23 \cdot \frac19 \cdot \frac32 = \frac19$.
2. $\mathbb{P}(X \in \{0, 2, 4\}) = \frac{1 + 6 + 1}{16} = \frac12$.
3. $\max(X, \frac12)$ kesikli değildir. $\frac12$ değerini $\frac12$ olasılıkla alır, ama her sayılabilir $S$ kümesi için $\mathbb{P}(X \in S \cap (\frac12, 1]) = 0$ olduğundan $\mathbb{P}(\max(X, \frac12) \in S) \le \frac12$. Tam kısım $\lfloor 10X \rfloor$ kesiklidir ve $0, 1, \ldots, 10$ değerlerini alır.
:::

::: answer chk:rv-densities
1. $\int_{-\infty}^{\infty} e^{-2\lvert x \rvert} \, dx = 2 \cdot \frac12 = 1$, bu yüzden $c = 1$. Sonra $\mathbb{P}(X > 1) = \int_1^\infty e^{-2x} \, dx = \frac{e^{-2}}{2} \approx 0.068$.
2. $[0, 1]$ üzerinde $f(x) = 3x^2$ ve başka yerde $f = 0$. $\mathbb{P}(\frac12 < X < 1) = 1 - \frac18 = \frac78$.
3. Hayır. $\mathbb{P}(\min(T, 1) = 1) = \mathbb{P}(T \ge 1) = e^{-1} > 0$ ve yoğunluğu olan bir rastgele değişken her noktaya 0 olasılık verir.
:::

::: answer chk:rv-transformations
1. $Y$, $[2, 5]$ üzerinde düzgündür. Orada yoğunluğu $\frac13$, başka yerde 0'dır.
2. $y \ge 0$ için $\mathbb{P}(\sqrt{X} \le y) = \mathbb{P}(X \le y^2) = 1 - e^{-y^2}$. $y < 0$ için bu değer 0'dır.
3. $p(0) = 0.2$, $p(1) = 0.1 + 0.3 = 0.4$ ve $p(2) = 0.4$.
:::

::: answer chk:rv-quantiles
1. $0 < u < 1$ için $F^{-1}(u) = a + (b - a) u$.
2. $0 < u \le \frac12$ için $F_X^{-1}(u) = 1$, $\frac12 < u \le \frac56$ için $F_X^{-1}(u) = 2$ ve $\frac56 < u < 1$ için $F_X^{-1}(u) = 4$. Her $m \in [1, 2]$ bir ortancadır: $\mathbb{P}(X \le m) \ge \frac12$ ve $\mathbb{P}(X \ge m) \ge \frac12$. 2'den büyük bir sayı için $\mathbb{P}(X \ge m) \le \frac16$.
3. $2n = 8$ sayı şunlardır: $0.1$ noktasında $0.25 - 0.1$ ve $0.1 - 0$, $0.5$ noktasında $0.5 - 0.5$ ve $0.5 - 0.25$, $0.6$ noktasında $0.75 - 0.6$ ve $0.6 - 0.5$, $0.9$ noktasında $1 - 0.9$ ve $0.9 - 0.75$. En büyüğü $D_4 = 0.25$'tir ve $0.5$'in hemen solundadır.
:::

## Alıştırmalar

::: solution exr:rv-cdf-die
1. $x < 1$ için $F_X(x) = 0$, $1 \le x < 6$ için $F_X(x) = \frac{\lfloor x \rfloor}{6}$ ve $x \ge 6$ için $F_X(x) = 1$. Grafik, yüksekliği $\frac16$ olan altı basamaklı bir merdivendir.
2. $\mathbb{P}(2 < X \le 4) = F(4) - F(2) = \frac13$. $\mathbb{P}(X < 3.5) = F(3.5) = \frac12$, çünkü 3.5'te sıçrama yoktur. $\mathbb{P}(X \ge 5) = 1 - F(5-) = 1 - \frac46 = \frac13$.
3. $Y$, $X = 1, \ldots, 6$ için 2, 1, 0, 1, 2, 3 değerlerini alır. Böylece $p_Y(0) = \frac16$, $p_Y(1) = \frac26$, $p_Y(2) = \frac26$ ve $p_Y(3) = \frac16$. $F_Y$, $(-\infty, 0)$ üzerinde 0, $[0, 1)$ üzerinde $\frac16$, $[1, 2)$ üzerinde $\frac12$, $[2, 3)$ üzerinde $\frac56$ ve $[3, \infty)$ üzerinde 1'dir.
:::

::: solution exr:rv-density-constant
1. $\int_0^2 x^2 \, dx = \frac83$, bu yüzden $c = \frac38$.
2. $x < 0$ için $F(x) = 0$, $0 \le x \le 2$ için $F(x) = \frac{x^3}{8}$ ve $x > 2$ için $F(x) = 1$.
3. $\mathbb{P}(X > 1) = 1 - \frac18 = \frac78$. Her nokta için olduğu gibi $\mathbb{P}(X = 1) = 0$. Ortanca $\frac{m^3}{8} = \frac12$ denklemini sağlar, yani $m = 4^{1/3} \approx 1.587$.
:::

::: solution exr:rv-events-preimage
1. $\omega = 1, \ldots, 6$ için değerler 4, 1, 0, 1, 4, 9'dur. Böylece $p_X(0) = \frac16$, $p_X(1) = \frac13$, $p_X(4) = \frac13$ ve $p_X(9) = \frac16$.
2. $\{X \le 1\} = \{2, 3, 4\}$ olayının olasılığı $\frac12$'dir. $\{X = 4\} = \{1, 5\}$ olayının olasılığı $\frac13$'tür. $\{X \in (0.5, 5)\} = \{1, 2, 4, 5\}$ olayının olasılığı $\frac23$'tür.
3. $B = \{4\}$ işe yarar. $\{X \in B\} = \{1\}$ olacak şekilde bir Borel kümesi yoktur, hiçbir küme de yoktur: $\{X \in B\}$ kümesi 1'i içeriyorsa $4 \in B$ olur ve böylece 5'i de içerir. $\{X \in B\}$ biçimindeki bir küme, $\{3\}$, $\{2, 4\}$, $\{1, 5\}$ ve $\{6\}$ kümelerinin bir birleşimidir.
:::

::: solution exr:rv-cdf-check
1. Evet. Sürekli ve artandır, limitleri 0 ve 1'dir. Sıçraması yoktur ve türevi $\frac{e^{-x}}{(1 + e^{-x})^2}$ bir yoğunluktur.
2. Hayır. 0'da sağdan sürekli değildir: $F(0) = 0$ ama her $x > 0$ için $F(x) = 1$. $F(0) = 1$ olsaydı 0 sabitinin dağılım fonksiyonu olurdu.
3. Evet. Sıçraması yoktur ve $\frac{1}{\pi(1 + x^2)}$ bir yoğunluktur.
4. Evet. Azalmayandır ve sağdan süreklidir, limitleri 0 ve 1'dir. 0'da $\frac14$, 1'de $1 - \frac12 = \frac12$ kadar sıçrar. Sıçramalar yüzünden yoğunluğu yoktur.
5. Evet. $x \to -\infty$ için $e^{-x} \to \infty$ ve $F(x) \to 0$; $x \to \infty$ için $F(x) \to e^0 = 1$. Artan ve süreklidir, ve $e^{-x} e^{-e^{-x}}$ bir yoğunluktur.
:::

::: solution exr:rv-pmf-constant
1. Kısmi toplamlar teleskopiktir: $\sum_{k=1}^{n} \big(\frac1k - \frac{1}{k+1}\big) = 1 - \frac{1}{n+1} \to 1$. Böylece $c = 1$.
2. Aynı şekilde $\mathbb{P}(X \ge n) = \sum_{k \ge n} \big(\frac1k - \frac{1}{k+1}\big) = \frac1n$.
3. $\mathbb{P}(X \le n) = 1 - \frac{1}{n+1} \ge 0.99$ eşitsizliği $n + 1 \ge 100$ olduğunda sağlanır, yani $n = 99$.
:::

::: solution exr:rv-linear-density
1. $a < 0$ olduğundan $a$'ya bölmek eşitsizliği çevirir: $\{aX + b \le y\} = \{X \ge \frac{y - b}{a}\}$. Böylece @thm:cdf-properties teoreminin 4. maddesi gereğince $F_Y(y) = 1 - \mathbb{P}(X < \frac{y - b}{a}) = 1 - F_X\big(\frac{y - b}{a} -\big)$.
2. $a > 0$ için bu @ex:rv-linear örneğidir. $a < 0$ için $F_X$ süreklidir, bu yüzden $F_Y(y) = 1 - F_X(\frac{y - b}{a})$. @prop:rv-density-facts önermesinin 3. maddesine ve zincir kuralına göre $F_Y$'nin her yerde sürekli türevi $-\frac1a f_X(\frac{y - b}{a}) = \frac{1}{\lvert a \rvert} f_X(\frac{y - b}{a})$ vardır ve @prop:rv-density-facts önermesindeki karşıt ifade bunu bir yoğunluk yapar.
3. Madde 1'de $a = -1$ ve $b = 0$ alınırsa, $F$ sürekli olduğundan $F_{-X}(y) = 1 - F(-y) = \int_{-y}^{\infty} f(t) \, dt$ bulunur. $t = -s$ değişken değiştirmesi bunu $\int_{-\infty}^{y} f(-s) \, ds = \int_{-\infty}^{y} f(s) \, ds = F(y)$ biçimine getirir. Böylece $-X$'in dağılım fonksiyonu $F$'dir ve @thm:cdf-determines-distribution gereğince $X$ ile aynı dağılıma sahiptir.
:::

::: solution exr:rv-square-density
1. $y \ge 0$ için $\{X^2 \le y\} = \{-\sqrt y \le X \le \sqrt y\}$ ve $\mathbb{P}(X = -\sqrt y) = 0$ olduğundan $\mathbb{P}(-\sqrt y \le X \le \sqrt y) = F_X(\sqrt y) - F_X(-\sqrt y)$.
2. $y > 0$ için zincir kuralı ve @prop:rv-density-facts önermesinin 3. maddesi şunu verir:
$$ F_Y'(y) = f_X(\sqrt y) \cdot \frac{1}{2\sqrt y} - f_X(-\sqrt y) \cdot \Big( -\frac{1}{2\sqrt y} \Big) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2\sqrt y} , $$
ve bu $(0, \infty)$ üzerinde süreklidir. $F_Y$ süreklidir ve $(-\infty, 0]$ üzerinde 0'dır. @prop:rv-density-facts önermesindeki karşıt ifade gereğince, tek istisna noktası 0 olmak üzere formül bir yoğunluktur. $[-1, 1]$ üzerinde düzgün olan ve orada $f_X = \frac12$ olan $X$ için, @ex:rv-square örneğindeki gibi $0 < y < 1$ için $\frac{1}{2\sqrt y}$, $y > 1$ için 0 verir. $f_X$'in $\pm 1$'de sıçramaları olması yalnızca $y = 1$ istisna noktasını ekler.
3. $y > 0$ için $f_T(\sqrt y) = e^{-\sqrt y}$ ve $f_T(-\sqrt y) = 0$, bu yüzden $f_{T^2}(y) = \frac{e^{-\sqrt y}}{2\sqrt y}$. $F_Y$'nin $y > 0$ noktasındaki türevi $f_T$'yi yalnızca $\pm \sqrt y$ yakınında kullanır. Bu noktalar 0 değildir ve $f_T$ orada süreklidir.
:::

::: solution exr:rv-max-uniforms
1. Maksimum ancak ve ancak her $U_i$ en çok $x$ ise en çok $x$'tir. Bağımsızlıktan dolayı $0 \le x \le 1$ için $F_M(x) = \mathbb{P}(U_1 \le x) \cdots \mathbb{P}(U_n \le x) = x^n$, solda $F_M = 0$ ve sağda $F_M = 1$. Bir yoğunluk, $[0, 1]$ üzerinde $n x^{n-1}$'dir.
2. $\{L > x\} = \{U_1 > x\} \cap \cdots \cap \{U_n > x\}$. Bağımsız olayların tümleyenleri bağımsızdır (@prop:cp-independent-complements), bu yüzden $\mathbb{P}(L > x) = (1 - x)^n$ ve $[0, 1]$ üzerinde $F_L(x) = 1 - (1 - x)^n$. Bir yoğunluk, $[0, 1]$ üzerinde $n (1 - x)^{n-1}$'dir.
3. $\mathbb{P}(M > 0.9) = 1 - 0.9^{10} \approx 0.651$ ve $\mathbb{P}(L > 0.1) = 0.9^{10} \approx 0.349$.
4. $1$, $2x$ ve $5x^4$ yoğunlukları olasılığı giderek daha çok 1'in yakınına koyar. Çok sayıda düzgün noktanın maksimumu yüksek bir olasılıkla 1'e yakındır.
:::

::: solution exr:rv-products
1. $y < 0$ için $\{X^2 \le y\} = \varnothing$. $y \ge 0$ için $\{X^2 \le y\} = \{X \le \sqrt y\} \setminus \{X < -\sqrt y\}$ ve $\{X < x\} = \bigcup_n \{X \le x - \frac1n\}$ bir olaydır. Bu yüzden @prop:rv-halflines gereğince $X^2$ bir rastgele değişkendir.
2. @prop:rv-sums gereğince $X + Y$ ve $X - Y = X + (-1) Y$ rastgele değişkenlerdir. Madde 1 gereğince kareleri de öyledir ve @prop:rv-sums yine $\frac14 \big( (X + Y)^2 - (X - Y)^2 \big) = XY$ rastgele değişkenini verir.
3. $t \ne 0$ için $g(t) = \frac1t$ ve $g(0) = 0$ olsun. Bu fonksiyon tek bir nokta dışında süreklidir, bu yüzden @prop:rv-function-of-rv sonrasındaki notta söylendiği gibi $g(Y)$ bir rastgele değişkendir. O zaman madde 2 gereğince $X / Y = X \cdot g(Y)$ bir rastgele değişkendir.
:::

::: solution exr:rv-broken-stick
1. Kısa parça $S = \min(U, 1 - U)$'dur. $0 \le s \le \frac12$ için $\{S \le s\} = \{U \le s\} \cup \{U \ge 1 - s\}$ olayının olasılığı $2s$'dir. Böylece $S$, $[0, \frac12]$ üzerinde düzgündür. $\frac12 \le x \le 1$ için $\mathbb{P}(L \le x) = \mathbb{P}(S \ge 1 - x) = 1 - 2(1 - x) = 2x - 1$, yani $L$, $[\frac12, 1]$ üzerinde düzgündür.
2. $s \mapsto \frac{s}{1 - s}$ dönüşümü $[0, \frac12]$ üzerinde artandır ve $\frac{s}{1 - s} \le r$ eşitsizliği $s \le \frac{r}{1 + r}$ demektir. Böylece $0 \le r \le 1$ için şu bulunur:
$$ F_R(r) = \mathbb{P}\Big(S \le \frac{r}{1 + r}\Big) = \frac{2r}{1 + r} , $$
$r < 0$ için $F_R = 0$ ve $r > 1$ için $F_R = 1$. Bir yoğunluk, $[0, 1]$ üzerinde $\frac{2}{(1 + r)^2}$'dir.
3. $\frac{2r}{1 + r} = \frac12$ denkleminden $r = \frac13$ bulunur. $S$ ve $L$'nin ortancaları $\frac14$ ve $\frac34$'tür ve oranları da $\frac13$'tür. Nedeni, $R$, $S$ ve $L$'nin tek bir $S$ rastgele değişkeninin monoton fonksiyonları olmasıdır. Genel olarak bir oranın ortancası, ortancaların oranı değildir.
:::

::: solution exr:rv-lean-cdf-limits
İlk ifade, iki Mathlib teoreminin çiftidir. `Mathlib/Probability/CDF.lean` dosyasında ölçü açık bir argümandır. İkincisi için, $\infty$'daki limit, yeterince büyük her $x$ için $\frac12 < F(x)$ olduğunu söyler, çünkü $(\frac12, \infty)$ kümesi 1'in bir komşuluğudur ve yeterince büyük her $x$ için doğru olan bir özellik en az bir $x$ için doğrudur.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) :=
  ⟨tendsto_cdf_atTop μ, tendsto_cdf_atBot μ⟩

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x :=
  ((tendsto_cdf_atTop μ).eventually (lt_mem_nhds (by norm_num : (1 / 2 : ℝ) < 1))).exists
```

Burada `lt_mem_nhds`, $\frac12$'nin üstündeki noktaların 1'in bir komşuluğunu oluşturduğunu söyler ve `Filter.Eventually.exists`, “yeterince büyük her $x$ için” ifadesinden bir nokta alır. @prop:rv-quantile-switch önermesi $u = \frac12$ ile uygulandığında, $\frac12 \le F(x)$ olan her $x$ için $F^{-1}(\frac12) \le x$ olur.
:::

::: solution exr:rv-ecdf-compute
@sec:rv-quantiles kısmındaki paketin iki bölgesi işi yapar.

1. Testler @sec:rv-quantiles kısmındaki tabloyu verir: $D_n$, yaklaşık $\frac{1}{\sqrt n}$ hızıyla 0'a gider. Başka tohumlar aynı büyüklükte başka sayılar verir.
2. $-\frac12 \ln(1 - u)$ ile noktaların dağılım fonksiyonu, @thm:quantile-transform gereğince $G(x) = 1 - e^{-2x}$ olur. O zaman $F_n$, $F$'ye değil $G$'ye yaklaşır ve $D_n$, $\sup_x (G(x) - F(x)) = \sup_x (e^{-x} - e^{-2x})$ değerine gider. $t = e^{-x}$ ile bu, $t - t^2$'nin en büyük değeridir ve $t = \frac12$'de $\frac14$'tür. `TestWrongQuantile` testi $n = 1000$ için $D_n = 0.2762$, $n = 10^5$ için $D_n = 0.2502$ ölçtü.
3. Sıralanmış iki örnek noktasının arasında $F_n$ sabittir ve $F$ azalmayandır. Bu yüzden $F_n - F$ en büyük değerini, $F_n$'nin yukarı sıçradığı sol uçta, $F - F_n$ ise bir sonraki sıçramadan hemen önceki sağ uçta alır. İlk noktanın solunda ve son noktanın sağında aynı şey $F_n = 0$ ve $F_n = 1$ ile geçerlidir.
:::

::: hint exr:rv-cdf-determines
1. Her aralık olasılığı $F(b) - F(a)$, $F(b) - F(a-)$, $F(b-) - F(a)$ ya da $F(b-) - F(a-)$ biçimindedir ($a = -\infty$ ya da $b = \infty$ olabilir) ve bu sayıların hepsi yalnızca $F$'ye bağlıdır.
2. Aralıkların sonlu bir birleşimi, aralıkların sonlu ve ayrık bir birleşimidir. Toplamsallığı kullanın.
3. Bir açık küme, uçları rasyonel olan açık aralıkların sayılabilir bir birleşimidir. Bunları $I_1, I_2, \ldots$ diye listeleyin, $A_n = I_1 \cup \cdots \cup I_n$ alın ve aşağıdan sürekliliği kullanın.
:::

::: hint exr:rv-probability-integral
1. $\{F = u\}$ kümesi ara değer teoremi gereğince boş değildir, $F$ sürekli olduğundan kapalıdır ve $F \to 1$ olduğundan üstten sınırlıdır. $x$ bu kümenin en büyük noktası olsun. O zaman $F$ azalmayan olduğundan ve $x$'in sağında $F > u$ olduğundan, ancak ve ancak $X \le x$ ise $F(X) \le u$ olur.
2. Küçük $u$ için aynı argümanla $\mathbb{P}(F(X) \le 0) = \mathbb{P}(F(X) = 0) = 0$ ve her zaman $F(X) \le 1$.
3. $F(0) = \frac12$ ve $F(1) = 1$, bu yüzden $F(X)$, $\frac12$ ve 1 değerlerini alır ve her birinin olasılığı $\frac12$'dir.
:::

::: hint exr:rv-jumps-countable
1. $x_1 < \cdots < x_m$ büyüklüğü $\frac1n$'den fazla olan sıçrama noktalarıysa, sıçramaların toplamı en çok $F(x_m) - F(x_1 -) \le 1$ olur, bu yüzden $\frac{m}{n} < 1$.
2. Bütün sıçramaların kümesi, 1. maddedeki sonlu kümelerin $n$ üzerinden birleşimidir.
3. Rasyonelleri $q_1, q_2, \ldots$ diye listeleyin ve $F(x) = \sum_{n \,:\, q_n \le x} 2^{-n}$ alın. Bu, $\mathbb{P}(X = q_n) = 2^{-n}$ olan bir rastgele değişkenin dağılım fonksiyonudur.
:::

::: hint exr:rv-halflines-other
1. @prop:rv-halflines önermesinin ispatında yarı doğrular ailesini değiştirin. $\{X < x\}$ kümesinden $\{X \le x\} = \bigcap_n \{X < x + \frac1n\}$ elde edersiniz.
2. $\{X > x\}$, $\{X \le x\}$ kümesinin tümleyenidir.
3. Her gerçek sayı $x$ için, $q_n \downarrow x$ olan rasyoneller üzerinden $\{X \le x\} = \bigcap_n \{X \le q_n\}$.
:::

::: hint exr:rv-quantile-properties
1. $u \le v$ için $\{F \ge v\}$ kümesi $\{F \ge u\}$ içinde kalır. Soldan süreklilik için $u_n \uparrow u$ olsun ve $q = \lim F^{-1}(u_n)$ alın. Değiştirme kuralına göre her $n$ için $u_n \le F(q)$, bu yüzden $u \le F(q)$ ve $F^{-1}(u) \le q$.
2. @prop:rv-quantile-switch önermesini $u = F(x)$ için uygulayın. Kesin eşitsizlik için @fig:rv-quantile içinde $x = 3$ alın: $F^{-1}(F(3)) = F^{-1}(0.8) = 2$.
3. $F$, $x$ noktasında $a$'dan $b$'ye sıçrıyorsa her $u \in (a, b)$ için $F^{-1}(u) = x$ ve $F(F^{-1}(u)) = b > u$. $F$ sürekliyse $q = F^{-1}(u)$ için $y < q$ iken $F(y) < u$, bu yüzden $F(q) = F(q -) \le u$.
4. $F^{-1}(F(x)) < x$ yalnızca $F$, $y < x$ olan bir $[y, x]$ aralığında sabit olduğunda olur. Mümkün olduğunca büyük alınan bu aralıklar ayrıktır, bu yüzden sayılabilir çoklukta olurlar ve her birinin olasılığı 0'dır.
:::

::: hint exr:rv-cantor
1. Kısmi toplamlar $X_n$ rastgele değişkenlerdir, $X$'e artarak yaklaşırlar ve $\{X \le x\} = \bigcap_n \{X_n \le x\}$.
2. İlk $n$ atış verildiğinde, $X$ bir $[x, x + 3^{-n}]$ aralığında yer alır ve $x = \sum_{k \le n} 2 B_k 3^{-k}$'dır, çünkü toplamın geri kalanı en çok $\sum_{k > n} 2 \cdot 3^{-k} = 3^{-n}$'dir. Bunlar $C_n$'in $2^n$ aralığıdır.
3. $X = x$ olması ilk $n$ atışı belirler ve bunun olasılığı her $n$ için $2^{-n}$'dir.
4. $f$ bir yoğunluk olsaydı ve $C_n$ yakınında $K$ ile sınırlı olsaydı, $1 = \mathbb{P}(X \in C_n) = \int_{C_n} f \le K (\frac23)^n \to 0$ olurdu. Sonlu sayıda noktanın yakınında sınırsız olan bir $f$ için önce bu noktaların etrafındaki küçük aralıkları çıkarın.
5. Atış dizisi sözlük sıralamasında $(b_k)$'den önce geliyorsa, olasılığı 0 olan bir küme farkıyla $X \le x$ olur. @thm:cp-coin-tossing ile sayın. Kaynak, Cantor'un kurduğu yapıdır [@cantor1884] ve Cantor kümesine olasılıksal bakış Lebesgue'e uzanır [@lebesgue1904].
:::
