---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/13-donsker/exercises.md
source_hash: "f6f302d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dnsk-separable {level=1}
Stone-Weierstrass teoremi olmadan $C[0, 1]$'in ayrılabilir olduğunu gösterin. $\frac kn$ anlarındaki değerleri rasyonel olan çokgenleri kullanın.
:::

::: exercise exr:dnsk-continuous {level=1}
$C[0, 1]$ üzerindeki bu fonksiyoneller hangi yollarda süreklidir? $B$ hemen hemen kesin olarak böyle bir yol mudur?

1. $h(x) = \int_0^1 x(t)^2 \, dt$
2. $h(x) = \mathbf{1}\{\max_t x(t) \ge 1\}$
3. $h(x) = \mathbf{1}\{x(t) = 0 \text{ şunlardan en az biri için: } t \in [\frac12, 1]\}$
:::

::: exercise exr:dnsk-minimum {level=1}
Adımlar $[-\sqrt 3, \sqrt 3]$ üzerinde düzgün dağılımlı olsun. $\mathbb{P}(\min_{k \le n} S_k \ge -\sqrt n)$ ve $\mathbb{P}(\min_{k \le n} S_k \le -2 \sqrt n)$'nin limitlerini bulun.
:::

::: exercise exr:dnsk-converse {level=2}
1. $C[0, 1]$ üzerinde $X_n \Rightarrow X$ olsun. Dönüşüm teoremi ve @thm:dnsk-tightness ile $X_n$'lerin dağılımlarının sıkı olduğunu gösterin.
2. $T$, $[0, 1]$ üzerinde düzgün dağılımlı ve $X_n(t) = \max(0, 1 - n \lvert t - T \rvert)$ olsun. Sonlu boyutlu dağılımların $0$ yolununkilere yakınsadığını gösterin. Dizi sıkı mıdır?
:::

::: exercise exr:dnsk-half {level=2}
$\widetilde{W}_n$, @thm:dnsk-donsker teoremindeki gibi olsun.

1. $\mathbb{P}(S_n > 0, \, S_{2n} > 0) \to \frac38$ olduğunu gösterin.
2. $\frac{1}{\sigma^2 n^2} \sum_{k=1}^n S_k^2 \Rightarrow \int_0^1 B_t^2 \, dt$ olduğunu gösterin ve limitin ortalamasını bulun.
:::

::: exercise exr:dnsk-etemadi {level=2}
$\xi_1, \ldots, \xi_n$ bağımsız olsun, momentler üzerinde hiçbir koşul olmasın. Etemadi eşitsizliği, $\lambda > 0$ için şunu söyler:
$$ \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 3 \lambda\big) \le 3 \max_{k \le n} \mathbb{P}(\lvert S_k \rvert \ge \lambda) . $$

1. Bunu ispatlayın. $\lvert S_k \rvert \ge 3 \lambda$ olan ilk $k$'ye göre ayırın.
2. @lem:dnsk-maximal lemmasının 2. maddesini bundan türetin.
:::

::: exercise exr:dnsk-joint {level=2}
$\sigma = 1$ ve $M_n = \max_{k \le n} S_k$ olsun. $(M_n, S_n) / \sqrt n$'nin dağılımda yakınsadığını gösterin ve $\mathbb{P}(M_n \ge \sqrt n, \, S_n \le 0)$'ın limitini bulun.
:::

::: exercise exr:dnsk-uniform-embedding {level=2}
$[-1, 1]$ üzerindeki düzgün dağılımı @thm:dnsk-skorokhod-embedding teoremindeki gibi gömün.

1. $(U, V)$'nin yoğunluğunu bulun ve integralinin $1$ olduğunu kontrol edin.
2. $\mathbb{P}(V > \frac12)$ olasılığını hesaplayın. Neden $\frac12$'den büyüktür?
3. $\tau$'nun, $(-1, 1)$'den çıkış zamanından büyük olmadığını gösterin. $\mathbb{E}[\tau]$'yu bulun.
:::

::: exercise exr:dnsk-last-zero {level=2}
$S$, adımları $\pm 1$ olan basit yürüyüş olsun.

1. @lem:dnsk-simple-walk ile $\mathbb{P}(S_1 \ge 0, \ldots, S_{2m} \ge 0) = u_{2m}$ ve $\mathbb{P}(S_1 \ne 0, \ldots, S_{2m} \ne 0) = u_{2m}$ olduğunu gösterin.
2. $2k$, $S$'nin $2n$ anına kadarki son sıfırının zamanı olsun. Dağılımının $u_{2k} u_{2n-2k}$, $0 \le k \le n$, olduğunu gösterin.
:::

::: exercise exr:dnsk-bounded-steps {level=3}
1. $X_n$, $C[0, 1]$'in, $X_n(0) = 0$ olan ve her bir $\varepsilon > 0$ için aşağıdakini sağlayan rastgele elemanları olsun:
$$ \lim_{\delta \to 0} \limsup_{n \to \infty} \ \sup_{0 \le s \le 1 - \delta} \frac1\delta \, \mathbb{P}\big(\max_{s \le t \le s + \delta} \lvert X_n(t) - X_n(s) \rvert \ge \varepsilon\big) = 0 . $$
Dağılımlarının sıkı olduğunu gösterin.
2. $\xi_1, \xi_2, \ldots$ bağımsız, dağılımları belki farklı, ortalaması $0$, varyansı $1$ ve $\lvert \xi_k \rvert \le c$ olsun. $\widetilde{W}_n$'yi onların toplamlarından, $\sigma = 1$ ile, @def:dnsk-rescaled-walk tanımındaki gibi tanımlayın. $\widetilde{W}_n \Rightarrow B$ olduğunu gösterin.
:::

::: exercise exr:dnsk-exponential-ks {level=3}
$E_1, E_2, \ldots$, ortalaması $1$ olan bağımsız üstel değişkenler olsun ve $T_k = E_1 + \cdots + E_k$ olsun.

1. $(T_1, \ldots, T_n) / T_{n+1}$'in dağılımının, $[0, 1]$ üzerinde bağımsız, düzgün dağılımlı $n$ noktanın $(U_{(1)}, \ldots, U_{(n)})$ sıra istatistiklerinin dağılımı olduğunu gösterin.
2. $F_n$ bu noktaların ampirik dağılım fonksiyonu ve $D_n = \sup_t \lvert F_n(t) - t \rvert$ olsun. $\lvert D_n - \max_{i \le n} \lvert U_{(i)} - \frac{i}{n+1} \rvert \rvert \le \frac{1}{n+1}$ olduğunu gösterin.
3. @thm:dnsk-donsker teoreminden $\sqrt n \, D_n \Rightarrow \max_{t \le 1} \lvert B_t - t B_1 \rvert$ sonucunu çıkarın.
:::

::: exercise exr:dnsk-embedding-rate {level=3}
$\mathbb{E}[\xi_1^4] < \infty$ ve $\sigma = 1$ olsun ve $\tau_n$, @thm:dnsk-skorokhod-embedding teoremindeki gibi olsun.

1. $\mathbb{E}[\tau_1^2] \le 4 \, \mathbb{E}[\xi_1^4]$ olduğunu gösterin. $B_t^4 - 6 t B_t^2 + 3 t^2$ martingalini ve Cauchy-Schwarz eşitsizliğini kullanın.
2. Her bir $\eta > 0$ için, $\mathbb{P}(\lvert B_{\tau_n} - B_n \rvert > C n^{1/4}) \le \eta$ eşitsizliğini bütün $n$'ler için sağlayan bir $C$ olduğunu gösterin.
:::

::: exercise exr:dnsk-limit-points {level=3}
Hemen hemen kesin olarak $S_n / (\sigma \psi(n))$'nin limit noktalarının kümesinin $[-1, 1]$ aralığı olduğunu gösterin.
:::

::: exercise exr:dnsk-donsker-paper {level=4 source=donsker1951}
Donsker'in makalesini [@donsker1951] okuyun.

1. Teoremini hangi fonksiyoneller için ve adımlar üzerinde hangi koşullar altında ifade eder? @cor:dnsk-functionals ile karşılaştırın.
2. Sıkılığı kullanır mı? Makalesinin hangi adımı @lem:dnsk-maximal lemmasının işini görür?
:::

::: exercise exr:dnsk-strassen {level=4 source=strassen1964}
1. $\sigma = 1$ ve $S_k = B_{\tau_k}$ olsun. Hemen hemen kesin olarak $\max_{k \le n} \lvert S_k - B_k \rvert / \psi(n) \to 0$ olduğunu gösterin.
2. $x_n$, $C[0, 1]$'deki $x_n(t) = \sqrt n \, \widetilde{W}_n(t) / \psi(n)$ yolu olsun. Strassen'in makalesini [@strassen1964] okuyun. @exr:dnsk-limit-points içindeki aralığın yerini hangi yollar kümesi alır?
:::

::: exercise exr:dnsk-distance {level=2 compute=true}
$n = 10, 100, 1000$ için $\mathbb{P}(\max_{k \le n} S_k \le a \sqrt n)$ ile $2 \Phi(a) - 1$ arasındaki, $a$ üzerinden en büyük uzaklığı hesaplayın. Bunu $\pm 1$ adımları için kesin olarak, $E - 1$ adımları için simülasyonla yapın. Uzaklık ne kadar hızlı azalır ve bu en büyük değere nerede ulaşılır?
:::

::: exercise exr:dnsk-lean {level=2 lean=true}
$C[0, 1]$ üzerindeki dağılımlar için Prokhorov teoremini Lean'de ispatlayın: dağılımların bir kümesi ancak ve ancak kapanışı kompaktsa sıkıdır. Mathlib'de genel uzaylar için iki yön de vardır.

```lean
import Mathlib.MeasureTheory.Measure.Prokhorov
import Mathlib.MeasureTheory.Constructions.BorelSpace.ContinuousMap
import Mathlib.Topology.ContinuousMap.Compact
open MeasureTheory

example [MeasurableSpace C(unitInterval, ℝ)] [BorelSpace C(unitInterval, ℝ)]
    (S : Set (ProbabilityMeasure C(unitInterval, ℝ))) :
    IsTightMeasureSet {((μ : ProbabilityMeasure C(unitInterval, ℝ)) :
      Measure C(unitInterval, ℝ)) | μ ∈ S} ↔ IsCompact (closure S) := by
  sorry
```
:::

::: exercise exr:dnsk-change-point {level=2 compute=true}
$x_1, \ldots, x_n$, varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $S_k$ onların kısmi toplamları olsun. $R_n = \max_{k \le n} \lvert S_k - \frac kn S_n \rvert / (\hat\sigma \sqrt n)$ olsun; burada $\hat\sigma^2 = \frac1n \sum_{k \le n} \big(x_k - \frac1n S_n\big)^2$'dir.

1. $R_n \Rightarrow \max_{t \le 1} \lvert B_t - t B_1 \rvert$ olduğunu gösterin. Ortalamanın $0$ olması gerekmez.
2. @ex:ppp-coal örneğindeki kömür madeni felaketleri arasındaki $190$ boşluğu alın. $R_n$'yi ve maksimumun $k$ indisini hesaplayın. Boşlukların hepsinin dağılımı aynı mıdır?
:::
