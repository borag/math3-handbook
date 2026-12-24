---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/05-entropy-method/exercises.md
source_hash: "c378e503"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lsi-two-values {level=1}
$Y$, $a > 0$ değerini $p \in (0, 1)$ olasılıkla, aksi hâlde $0$ değerini alsın.

1. $\operatorname{Ent}(Y)$ değerini hesaplayın.
2. $m = pa$ ortalamasını sabit tutun. $p \to 0$ için ne olur? $\sqrt Y$'nin varyansı ile karşılaştırın.
:::

::: exercise exr:lsi-sum {level=1}
$f(x) = u_1(x_1) + \cdots + u_n(x_n)$ olsun ve $u_i(X_i)$ kare integrallenebilir olsun. @eq:lsi-efron-stein eşitsizliğinin iki tarafının eşit olduğunu gösterin.
:::

::: exercise exr:lsi-normal-laws {level=1}
$\nu = N(a, 1)$ ve $\mu = N(b, 1)$ olsun. $D(\nu \Vert \mu)$ değerini ve $d(x, y) = \lvert x - y \rvert$ için $W_1(\nu, \mu)$ değerini hesaplayın. $v = 1$ için @eq:lsi-otto-villani ile karşılaştırın.
:::

::: exercise exr:lsi-quadratic {level=1}
Doğru üzerinde $f(x) = \alpha x + \beta x^2$ için @eq:lsi-poincare eşitsizliğinin iki tarafını hesaplayın. Hangi $\alpha$ ve $\beta$ için iki taraf eşittir?
:::

::: exercise exr:lsi-two-points {level=2}
@lem:lsi-two-points lemmasını ispatlayın. $a = f(1)$ ve $b = f(-1)$ olsun.

1. $a \ge b > 0$ almanın yeterli olduğunu gösterin.
2. $b$'yi sabit tutun ve $h(a) = \frac12(a - b)^2 - \operatorname{Ent}(f(\varepsilon_1)^2)$ olsun. $h(b) = h'(b) = 0$ olduğunu ve $u = \frac{2a^2}{a^2 + b^2}$ olmak üzere $h''(a) = u - 1 - \log u$ olduğunu gösterin. İspatı tamamlayın.
3. Eşitliğin yalnızca $a = b$ için sağlandığını gösterin.
:::

::: exercise exr:lsi-poincare-from-log {level=2}
$Y$, $\mathbb{R}^n$ içinde bir rastgele vektör olsun ve gradyanı sınırlı olan bütün sınırlı, sürekli türevlenebilir $f$ için $\operatorname{Ent}(f(Y)^2) \le 2v \, \mathbb{E} \lvert \nabla f(Y) \rvert^2$ sağlansın. Bu $f$ fonksiyonları için $\operatorname{Var} f(Y) \le v \, \mathbb{E} \lvert \nabla f(Y) \rvert^2$ olduğunu gösterin. İpucu: eşitsizliği $1 + sf$ fonksiyonuna uygulayın ve $s \to 0$ alın.
:::

::: exercise exr:lsi-variational {level=2}
@thm:lsi-variational teoremini ispatlayın. İpucu: yoğunluğu $h$ olan bir $\nu$ dağılımı için @thm:lsi-entropy-dual içinde $T = f - \log \int e^f d\mu$ kullanın.
:::

::: exercise exr:lsi-different-values {level=2}
$X_1, \ldots, X_n$ bağımsız olsun ve değerlerini sayılabilir bir kümede alsın. $N$, bunların arasındaki farklı değerlerin sayısı olsun.

1. $\operatorname{Var} N$'nin, tam olarak bir kez görülen değerlerin ortalama sayısından büyük olmadığını gösterin.
2. $X_i$'ler $m$ değer üzerinde düzgün dağılımlı olsun. $\mathbb{E}N$'yi ve sınırı hesaplayın. Bunların $m = n = 100$ için değerlerini bulun. Bu durumda varyans $9.74$'tür.
:::

::: exercise exr:lsi-covariance {level=2}
$Y$, $\mathbb{R}^n$ içinde ortalaması $0$ ve kovaryans matrisi $\Sigma \ne 0$ olan bir Gauss vektörü olsun. $f$ sürekli türevlenebilir olsun; $f(Y)$ ve $\lvert \nabla f(Y) \rvert$ kare integrallenebilir olsun.

1. $\operatorname{Ent}(f(Y)^2) \le 2 \, \mathbb{E} \langle \Sigma \nabla f(Y), \nabla f(Y) \rangle$ olduğunu gösterin. İpucu: $Y$'nin dağılımı, $AA^{\mathsf T} = \Sigma$ olmak üzere $Ag$'nin dağılımıdır.
2. $f$, $L$-Lipschitz olsun, $L > 0$. $f(Y) - \mathbb{E}f(Y)$ için $\lVert \Sigma \rVert$ operatör normunu içeren bir kuyruk sınırı bulun.
:::

::: exercise exr:lsi-lean-sign {level=2 lean=true}
Tek bir rastgele işaretin bir fonksiyonunun varyansının $\frac14 (f(1) - f(-1))^2$ olduğunu Lean'de ispatlayın. İşe yarar adlar `ProbabilityTheory.variance_eq_integral`, `integral_add_measure` ve `integral_dirac` adlarıdır.

```lean
open MeasureTheory

example (f : ℝ → ℝ) (hf : Measurable f) :
    ProbabilityTheory.variance f
        ((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (f 1 - f (-1)) ^ 2 / 4 := by
  sorry
```
:::

::: exercise exr:lsi-best-constant {level=2 compute=true}
$n = 2$ için $\operatorname{Ent}(f^2) / \Delta$ oranını inceleyin; burada $\Delta$, @alg:lsi-cube içindeki gibidir.

1. Bu oranı bir köşenin gösterge fonksiyonu için ve $s = 0.5$, $0.1$, $0.01$ olmak üzere $1 + s(x_1 + x_2)$ için hesaplayın.
2. Rastgele $f$ fonksiyonlarıyla en büyük değeri arayın. Büyük değerler nerededir?
3. Supremum nedir? Bu bir maksimum mudur?
:::

::: exercise exr:lsi-subadditivity {level=3}
$S_1, \ldots, S_n$ sonlu kümeler olsun ve $X$, $S_1 \times \cdots \times S_n$ kümesinin dağılımı herhangi bir $p$ olan rastgele bir elemanı olsun. Koordinatların bağımsız olması gerekmez. $H(X) = - \sum_x p(x) \log p(x)$ olsun ve $X^{(-i)}$, $X$'in $i$ koordinatı çıkarılmış hâli olsun.

1. @thm:lsi-tensorization teoremini çarpım üzerindeki düzgün dağılıma ve $p$'nin yoğunluğuna uygulayın. $\sum_i \big( H(X) - H(X^{(-i)}) \big) \le H(X)$ sonucunu çıkarın.
2. $n = 2$ alın ve $H(X) \le H(X_1) + H(X_2)$ olduğunu ispatlayın. Buradan $H(X) \le \sum_i H(X_i)$ eşitsizliğini bütün $n$ için çıkarın.
:::

::: exercise exr:lsi-transport-product {level=3}
$S_1, \ldots, S_n$, metrikleri $d_i$ olan sonlu kümeler olsun. $S_i$ üzerindeki her $\mu_i$ dağılımı @eq:lsi-transport eşitsizliğini aynı $v$ sabitiyle sağlasın. $\mu_1 \otimes \cdots \otimes \mu_n$ dağılımının bu eşitsizliği $\sum_i d_i(x_i, y_i)$ metriği için $nv$ sabitiyle sağladığını gösterin. İpucu: @thm:lsi-marton teoreminin ispatını izleyin.
:::

::: exercise exr:lsi-convex-potential {level=3}
$\mu$, $\mathbb{R}$ üzerinde yoğunluğu $p = e^{-V}$ olan bir dağılım olsun; burada $V$ iki kez sürekli türevlenebilirdir ve $V'' \ge \kappa > 0$ sağlanır. $F$ bunun dağılım fonksiyonu, $\Phi$ ise $N(0, 1)$'in dağılım fonksiyonu olsun ve $T = F^{-1} \circ \Phi$ olsun. Böylece $T(g_1)$'in dağılımı $\mu$'dür.

1. $y \in \mathbb{R}$ ve $b = V'(y)/\sqrt\kappa$ olsun. $1 - F(y) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(b)}{\varphi(b)}$ ve $F(y) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{\Phi(b)}{\varphi(b)}$ olduğunu gösterin. Burada $\varphi = \Phi'$ alınır.
2. $(1 - \Phi)/\varphi$ fonksiyonunun azalan olduğunu gösterin. $0 < T' \le \kappa^{-1/2}$ sonucunu çıkarın. İpucu: $y = T(x)$ için $b \ge x$ ve $b \le x$ durumlarını ayrı ayrı ele alın.
3. $\operatorname{Ent}_\mu(f^2) \le \frac2\kappa \int f'^2 \, d\mu$ eşitsizliğinin, türevi sınırlı olan bütün sınırlı, sürekli türevlenebilir $f$ için sağlandığını gösterin.
:::

::: exercise exr:lsi-exponential-law {level=3}
$\mu$'nün yoğunluğu $(0, \infty)$ üzerinde $e^{-x}$ olsun. $0 < a < 1$ olmak üzere $f(x) = e^{ax/2}$ kullanarak şunu gösterin: öyle bir $v$ sabiti yoktur ki $\operatorname{Ent}_\mu(f^2) \le 2v \int f'^2 \, d\mu$ eşitsizliği, $f$ ve $f'$ kare integrallenebilir olmak üzere bütün sürekli türevlenebilir $f$ için sağlansın.
:::

::: exercise exr:lsi-hypercontractive {level=3}
$f : \{-1, 1\}^n \to \mathbb{R}$ ve $s \ge 0$ için $P_s f(x) = \mathbb{E}f(Y)$ olsun. $Y$'nin koordinatları bağımsızdır, $\frac12(1 + e^{-s})$ olasılıkla $Y_i = x_i$, aksi hâlde $Y_i = -x_i$ olur. $p > 1$, $q(s) = 1 + (p - 1)e^{2s}$ ve $\lVert f \rVert_p = (\mathbb{E} \lvert f(\varepsilon) \rvert^p)^{1/p}$ olsun. $\lVert P_s f \rVert_{q(s)} \le \lVert f \rVert_p$ olduğunu ispatlayın.

1. $f > 0$ almanın yeterli olduğunu ve $u = P_s f$ fonksiyonunun $\frac{d}{ds} u(x) = -\frac12 \sum_i (u(x) - u(x^{(i)}))$ eşitliğini sağladığını gösterin. Burada $x^{(i)}$, $x$'in $i$ numaralı işareti ters çevrilmiş hâlidir.
2. $(a^{q/2} - b^{q/2})^2 \le \frac{q^2}{4(q - 1)} (a^{q-1} - b^{q-1})(a - b)$ eşitsizliğini $a, b > 0$ ve $q > 1$ için ispatlayın.
3. $q^2 \, \mathbb{E}u^q \, \frac{d}{ds} \log \lVert u \rVert_q = q' \operatorname{Ent}(u^q) + q^2 \, \mathbb{E}\big[ u^{q-1} \frac{du}{ds} \big]$ olduğunu ve bunun @thm:lsi-cube gereğince en çok $0$ olduğunu gösterin.
:::

::: exercise exr:lsi-gaussian-matrix {level=3}
$R$, $r_{ij}$, $i \le j$, elemanları bağımsız olan rastgele simetrik bir $n \times n$ matris olsun. $r_{ij}$'nin dağılımı $i < j$ için $N(0, 1)$, $i = j$ için $N(0, 2)$ olsun. $\operatorname{Var} \lambda_1(R) \le 2$ olduğunu ve $t \ge 0$ için $\mathbb{P}(\lambda_1(R) - \mathbb{E}\lambda_1(R) \ge t) \le e^{-t^2/4}$ olduğunu gösterin.
:::

::: exercise exr:lsi-superconcentration {level=4 source=talagrand1994}
$f : \{-1, 1\}^N \to \mathbb{R}$ için $D_i f = \frac12 (f(\varepsilon) - f(\varepsilon^{(i)}))$ olsun. Talagrand, öyle bir $C$ sabitinin var olduğunu ispatladı ki
$$ \operatorname{Var} f(\varepsilon) \le C \sum_{i=1}^N \frac{\lVert D_i f \rVert_2^2}{1 + \log \big( \lVert D_i f \rVert_2 / \lVert D_i f \rVert_1 \big)} $$
eşitsizliği bütün $N$ ve $f$ için sağlanır; burada $D_i f = 0$ olan terimler $0$'dır [@talagrand1994]. Bunu kullanarak $\operatorname{Var} \max_{k \le n} g_k \le \frac{2C}{\log n}$ eşitsizliğini $n \ge 2$ için gösterin.

1. $S_1, \ldots, S_n$, her biri $m$ işaretin normalleştirilmiş toplamı olan bağımsız değişkenler ve $M = \max_k S_k$ olsun. $D$, $S_1$ içindeki bir işaret için $D_iM$ farkı olsun. $\lvert D \rvert \le m^{-1/2}$ olduğunu ve $p_m = \mathbb{P}(S_1 \ge \max_{k \ge 2} S_k - 2m^{-1/2})$ olmak üzere $\mathbb{P}(D \ne 0) \le p_m$ olduğunu gösterin.
2. $\operatorname{Var} M \le C n p_m / (1 + \frac12 \log \frac1{p_m})$ olduğunu gösterin.
3. $m \to \infty$ alın.
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Varyansın neden tek tek koordinatlar üzerinden alınan varyansların toplamından büyük olmadığını @fig:lsi-opening ile açıklayın. Sonra bu toplamın çok fazla büyük kaldığı bir fonksiyon çizin.
- **Tartışın.** Elinizde bağımsız verilerin bir fonksiyonu var ve değeri için bir aralığa ihtiyacınız var. Fonksiyon hakkındaki hangi sorular Bölüm 3-5'teki yöntemler arasında karar verdirir?
- **Proje.** Birkaç boyut için, elemanları işaretler olan rastgele simetrik matrislerin en büyük özdeğerini hesaplayın. Standart sapması $n$ ile nasıl değişir ve bu, sınırlarla karşılaştırıldığında nasıl bir sonuç verir?
