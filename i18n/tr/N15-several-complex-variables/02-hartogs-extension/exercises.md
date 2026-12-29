---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/02-hartogs-extension/exercises.md
source_hash: "211a1f82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hart-four-sets {level=1}
Şu Reinhardt bölgelerini $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde ve logaritmalar düzleminde çizin. Hangileri logaritmik dışbükeydir?

1. $\lvert z \rvert + \lvert w \rvert < 1$
2. $\sqrt{\lvert z \rvert} + \sqrt{\lvert w \rvert} < 1$
3. $\lvert z \rvert < \lvert w \rvert < 1$
4. $\max(\lvert z \rvert, \lvert w \rvert) < 1$ ve $\min(\lvert z \rvert, \lvert w \rvert) < \frac12$
:::

::: exercise exr:hart-double-power {level=1}
$\sum_{k \ge 0} z^k w^{2k}$ serisinin yakınsaklık bölgesini ve bu bölgenin logaritmalar düzlemindeki resmini bulun. Toplamın hangi $(z, w)$ sınır noktalarında bir genişlemesi vardır?
:::

::: exercise exr:hart-segment {level=1}
$n \ge 2$ olsun, $B \subset \mathbb{C}^n$ açık bir yuvar ve $K \subset B$ kapalı bir doğru parçası olsun.

1. $B \setminus K$'nin bağlantılı olduğunu ve her $f \in \mathcal{O}(B \setminus K)$'nin $B$'ye genişlediğini gösterin.
2. $K = \{ (z, w) \in B_2 : z = 0, w \in \mathbb{R} \}$ olsun. Bu küme kompakt değildir. @thm:hart-figure ile, her $f \in \mathcal{O}(B_2 \setminus K)$'nin yine de $B_2$'ye genişlediğini gösterin.
:::

::: exercise exr:hart-radial {level=1}
$f(\zeta) = \varphi(\lvert \zeta \rvert)$, $\mathbb{C}$ üzerinde sürekli ve kompakt destekli olsun. Cauchy dönüşümünün $z \ne 0$ için $u(z) = \frac2z \int_0^{\lvert z \rvert} \varphi(s) \, s \, ds$ olduğunu gösterin. @ex:hart-disc örneğini aynı hesapla kontrol edin.
:::

::: exercise exr:hart-zeros-compact {level=1}
$n \ge 2$ ve $f \in \mathcal{O}(\mathbb{C}^n)$ olsun ve $Z = \{ f = 0 \}$ boş olmasın. $Z$'nin kompakt olmadığını gösterin.
:::

::: exercise exr:hart-root-bound {level=2}
$f \in \mathcal{O}(\Delta^2 \setminus \{ z = 0 \})$ ve $\lvert f(z, w) \rvert \le \lvert z \rvert^{-1/2}$ olsun. $f$'nin $\Delta^2$'ye genişlediğini ve genişlemenin $\lvert f \rvert \le 1$'i sağladığını gösterin.
:::

::: exercise exr:hart-values {level=2}
$n \ge 2$ olsun, $f$, $S = \{ r < \lvert z \rvert < R \}$ kabuğu üzerinde holomorf olsun ve $F$, onun $B(0, R)$'ye genişlemesi olsun. $F$ ile $f$'nin değer kümelerinin aynı olduğunu gösterin. $n = 1$ için, $f$'nin bir genişlemesi olsa bile, bunun yanlış olduğunu gösterin.
:::

::: exercise exr:hart-triangle {level=2}
$T = \{ (z, w) : \lvert z \rvert < \lvert w \rvert < 1 \}$ ve $f \in \mathcal{O}(T)$ olsun; $f$'nin Laurent serisi $\sum c_{jk} z^j w^k$ olsun.

1. Hangi $(j, k)$'ler için böyle bütün $f$'lerde $c_{jk} = 0$'dır?
2. $f$ sınırlı olsun. $j + k < 0$ için de $c_{jk} = 0$ olduğunu gösterin.
3. $\frac{z^2}{w}$'nin $T$ üzerinde sınırlı olduğunu ve $T$ içinde $(z, w) \to (0, 0)$ için 0'a gittiğini gösterin. $\Delta^2$'ye holomorf bir genişlemesinin olmadığını gösterin.
:::

::: exercise exr:hart-three {level=2}
$\Omega$, merkezleri 0 ve yarıçapları $(1, 8)$, $(4, 4)$ ve $(8, 1)$ olan üç bidiskin birleşimi olsun. @thm:hart-reinhardt içindeki $\hat\Omega$'yı bulun ve iki hacmi de hesaplayın. Ortadaki bidiskin yarıçapları $(2, 2)$ ise cevap nedir?
:::

::: exercise exr:hart-moment-bumps {level=2}
$\varphi \in C^\infty_c(\mathbb{C})$ yalnızca $\lvert \zeta \rvert$'ye bağlı olsun, $\varphi \ge 0$ olsun ve $\varphi$ özdeş olarak 0 olmasın.

1. $k \ge 0$ için $f_k(\zeta) = \bar\zeta^k \varphi(\zeta)$'nın $m_j$ momentlerini bulun.
2. $f \in C^1_c(\mathbb{C})$ ve bütün $j > N$ için $m_j = 0$ olsun. $\frac{\partial v}{\partial \bar z} = f - \sum_{k=0}^N c_k f_k$'nin kompakt destekli bir çözümü olacak biçimde $c_0, \ldots, c_N$ sayılarını bulun.
3. $f_k$'lerin hiçbir sonlu toplamının yetmediği bir $f \in C^\infty_c(\mathbb{C})$ verin.
:::

::: exercise exr:hart-submanifold {level=2}
$M \subset \mathbb{C}^n$ kompakt, boş olmayan ve $k$ boyutlu bir karmaşık altmanifold olsun. $k = 0$ olduğunu ve $M$'nin sonlu olduğunu gösterin.
:::

::: exercise exr:hart-l2 {level=2}
$\int \lvert f \rvert^2 \, d\lambda < \infty$ ile $f \in \mathcal{O}(\Delta^2 \setminus \{ z = 0 \})$ olsun. $f$'nin $\Delta^2$'ye genişlediğini gösterin. $\int \lvert f \rvert \, d\lambda < \infty$ olması yeter mi?
:::

::: exercise exr:hart-points {level=2 compute=true}
@ex:hart-circle içindeki gibi $f(z, w) = \frac{e^{zw}}{2 - z - w}$ olsun.

1. @eq:hart-sum toplamının $(0.8, 0.3)$'teki hatalarını $N = 8, 16, 32$ ve $c = 0.6$ için, sonra $c = 0.7$ için hesaplayın.
2. Çekirdek $0.3 / c$ oranını, $f(0.8, \cdot)$'nin kutbu ise $c / 1.2$ oranını verir. Hangi $c$ için bu oranların büyük olanı olabildiğince küçüktür? Madde 1 ile karşılaştırın.
:::

::: exercise exr:hart-zero-q {level=3}
$1 \le q < n$ olsun ve $f$, $\mathbb{C}^n$ üzerinde $(0, q)$ tipinde, kompakt destekli ve $\bar\partial f = 0$ olan pürüzsüz bir form olsun. $(0, q - 1)$ tipinde, kompakt destekli ve $\bar\partial u = f$ olan pürüzsüz bir $u$ formu bulunduğunu gösterin. İpucu: $f = d\bar z_n \wedge g + h$ yazın, $g$'nin $z_n$'ye göre $G$ Cauchy dönüşümünü alın ve $\bar\partial G = f$ olduğunu gösterin. Sonra büyük $\lvert z_n \rvert$ için $q$ üzerinden tümevarım kullanın. $q = n$ için, böyle bir $u$'nun bulunmadığı bir $f$ verin.
:::

::: exercise exr:hart-meromorphic {level=3}
Oranlar da bir Hartogs şeklinden genişler. $D \subseteq \mathbb{C}$ bir bölge, $D_0 \subseteq D$ açık ve boş olmayan bir küme, $0 \le b < 1$ olsun ve $f$, $D \times \{ b < \lvert w \rvert < 1 \}$ üzerinde, Laurent serisi $f(z, w) = \sum_{k \in \mathbb{Z}} a_k(z) w^k$ olan holomorf bir fonksiyon olsun. $m \ge 0$ olsun. Her $z \in D_0$ için, $q_z(w) f(z, w)$, $w \in \Delta$'nın holomorf bir fonksiyonuna genişleyecek biçimde, $w$'ye göre derecesi en çok $m$ olan bir $q_z \ne 0$ polinomu bulunduğunu varsayın.

1. $q_z(w) = \sum_{i=0}^m q_i w^i$ olsun. Bütün $k \ge 1$'ler için $\sum_{i=0}^m q_i \, a_{-k-i}(z) = 0$ olduğunu gösterin.
2. Hepsi birden özdeş olarak 0 olmayan öyle $q_0, \ldots, q_m \in \mathcal{O}(D)$ fonksiyonları bulunduğunu gösterin ki $Q(z, w) = \sum_i q_i(z) w^i$ ile $Q f$ bir $G \in \mathcal{O}(D \times \Delta)$ fonksiyonuna genişlesin. Demek ki $Q \ne 0$ olan yerde $f = \frac GQ$'dur. İpucu: $a_{-k-i}(z)$ sayılarının hangi determinantları $D_0$ üzerinde 0'dır?
3. $g, h \in \mathcal{O}(D_0 \times \Delta)$ olsun, $h$'nin $\lvert w \rvert > b$ olan sıfırı olmasın ve $z \in D_0$ ve $b < \lvert w \rvert < 1$ için $f = \frac gh$ olsun. Varsayımın daha küçük bir $D_0$ kümesi üzerinde bir $m$ ile geçerli olduğunu gösterin.
:::

::: exercise exr:hart-bochner {level=3}
$n \ge 2$ ve $\Omega = \mathbb{C}^n \setminus \{0\}$ olsun. Bir çarpanın üzerindeki şapka, onun atlandığı anlamına gelir. Şu form verilsin:
$$ f = \sum_{j=1}^n (-1)^{j-1} \frac{\bar z_j}{\lvert z \rvert^{2n}} \, d\bar z_1 \wedge \cdots \wedge \widehat{d\bar z_j} \wedge \cdots \wedge d\bar z_n . $$

1. $n = 2$ için @eq:hart-form ile karşılaştırın ve $\bar\partial f = 0$ olduğunu gösterin.
2. $\chi$, $\mathbb{R}$ üzerinde $s \le 1$ için $\chi(s) = 1$ ve $s \ge 2$ için $\chi(s) = 0$ olan pürüzsüz bir fonksiyon ve $\varphi(z) = \chi(\lvert z \rvert)$ olsun. $\bar\partial \varphi \wedge f$'yi ve katsayısının $\mathbb{C}^n$ üzerinden integralini hesaplayın.
3. $\Omega$ üzerinde $\bar\partial u = f$ olan pürüzsüz bir $u$ formunun bulunmadığını gösterin.
:::

::: exercise exr:hart-lines {level=4 source=maneelon2015}
Bir $F = \sum_\nu c_\nu z^{\nu_1} w^{\nu_2}$ biçimsel kuvvet serisi $w = tz$ doğrusuna kısıtlanabilir. $P_k(z, w) = \sum_{i + j = k} c_{ij} z^i w^j$ ile bu, tek değişkenli $\sum_k P_k(1, t) z^k$ serisini verir. $E(F)$, bu serinin yakınsaklık yarıçapının pozitif olduğu bütün $t \in \mathbb{C}$'lerin kümesi olsun.

1. $t_1, t_2, \ldots$, $\mathbb{C}$ içinde yoğun olan farklı sayılar ve $F = \sum_{k \ge 0} k! \prod_{i=1}^k (w - t_i z)$ olsun. Bütün $t_j$'lerin $E(F)$ içinde olduğunu gösterin.
2. Bu $F$'nin 0 merkezli hiçbir yuvar üzerinde yakınsamadığını ve hiçbir $\varepsilon > 0$ için $B(0, \varepsilon)$ üzerinde Taylor serisi $F$ olan holomorf bir fonksiyon bulunmadığını gösterin.
3. $F$, $E(F)$ bir disk içerecek biçimde herhangi bir biçimsel kuvvet serisi olsun. $F$'nin bir yuvar üzerinde yakınsadığını gösterin. İpucu: bütün $k \ge 1$'ler için $\lvert P_k(1, t) \rvert \le m^k$ olan bütün $t$'lerin kümeleri için @thm:baire-category teoremini, sonra $P_k(1, t)$ polinomları için Cauchy kestirimlerini kullanın.
4. Hiçbir yuvar üzerinde yakınsamayan bir seri için $E(F)$ kümesinin, iç noktası olmayan kapalı kümelerin sayılabilir bir birleşimi olduğunu gösterin.
:::

::: exercise exr:hart-lean {level=2 lean=true}
$f(z, \zeta)$, bir $U$ açık kümesindeki $z$'ler ve $C(0, c)$ çemberi üzerindeki $\zeta$'lar için bir fonksiyon olsun. Lean'de, $\int_{C(0,c)} \frac{f(z, \zeta)}{\zeta - w} \, d\zeta$ integralinin sabit $z$ için $w$'ye göre, sabit $w$ için $z$'ye göre holomorf olduğunu ispatlayın. İkinci teoremde $f'$, $f$'nin $z$'ye göre türevidir. Hem $f$ hem $f'$ sürekli fonksiyonlar olarak verilmiştir. Holomorf bir $f$ için bu, @thm:hsev-equivalent gereğince geçerlidir. $w$ için Mathlib'in `hasFPowerSeriesOn_cauchy_integral` teoremi yardımcı olur. $z$ için `intervalIntegral.hasDerivAt_integral_of_dominated_loc_of_deriv_le` teoremini kullanın.

```lean
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.Complex.CauchyIntegral

open Metric Set MeasureTheory

theorem cauchy_holomorphic_right {g : ℂ → ℂ} {c : ℝ} (hc : 0 < c)
    (hg : ContinuousOn g (sphere 0 c)) :
    DifferentiableOn ℂ (fun w => ∮ ζ in C(0, c), (ζ - w)⁻¹ * g ζ) (ball 0 c) := by
  sorry

theorem cauchy_holomorphic_left {U : Set ℂ} (hU : IsOpen U) {c : ℝ} (hc : 0 < c)
    {f f' : ℂ → ℂ → ℂ}
    (hf : ContinuousOn (fun p : ℂ × ℂ => f p.1 p.2) (U ×ˢ sphere 0 c))
    (hf' : ContinuousOn (fun p : ℂ × ℂ => f' p.1 p.2) (U ×ˢ sphere 0 c))
    (hd : ∀ z ∈ U, ∀ ζ ∈ sphere (0 : ℂ) c, HasDerivAt (fun z => f z ζ) (f' z ζ) z)
    {w : ℂ} (hw : w ∈ ball 0 c) :
    DifferentiableOn ℂ (fun z => ∮ ζ in C(0, c), (ζ - w)⁻¹ * f z ζ) U := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “$\mathbb{C}^2$ üzerinde $\frac{1}{z}$, tekilliği olan bir fonksiyondur, dolayısıyla @cor:hart-isolated yanlıştır.” Ne cevap verirsiniz?
- $n \ge 2$ için bir noktanın kaldırılabildiğinin üç ispatı var: @thm:hart-figure ile, @thm:hart-extension ile ve @prop:hart-codim2 ile. Hangisini ilk olarak gösterirdiniz ve her biri fazladan ne söyler?
- $n = 1$ için kompakt destekli denklem sonsuz çoklukta koşul gerektirir. $n \ge 2$ için $\bar\partial f = 0$ gerekir. Bu tek koşul daha mı zayıftır, daha mı güçlüdür?
