---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/01-kolmogorov-extension/exercises.md
source_hash: "eaa41ceb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kext-coin-cylinders {level=1}
$\{0, 1\}^{\mathbb{N}}$'de, $n \ge 1$ ve $B \subseteq \{0, 1\}^n$ olmak üzere, $\{\omega : (\omega(1), \ldots, \omega(n)) \in B\}$ silindirlerini alın.

1. Bu kümelerin bir cebir oluşturduğunu gösterin.
2. $\{\omega : \omega(k) = 1 \text{, en az bir } k \text{ için}\}$ kümesinin bunların sayılabilir bir birleşimi olduğunu, ama bunlardan biri olmadığını gösterin. Demek ki cebir bir σ-cebir değildir.
:::

::: exercise exr:kext-coins-consistent {level=1}
Her $t \in T$ için $p_t \in [0, 1]$ olsun. Farklı anlardan oluşan bir $t_1, \ldots, t_k$ listesi için $\nu_{t_1 \ldots t_k}$, $x \in \{0, 1\}^k$ noktasına $\prod_i p_{t_i}^{x_i} (1 - p_{t_i})^{1 - x_i}$ kütlesini versin. @eq:kext-permute ve @eq:kext-remove eşitliklerini doğrudan kontrol edin.
:::

::: exercise exr:kext-walk-positive {level=1}
Gauss yürüyüşü için $\mathbb{P}(S_1 > 0, \, S_2 > 0) = \frac38$ olduğunu gösterin. $(S_1, S_2 - S_1)$'in düzlemde, dağılımı dönmeler altında değişmeyen bir standart normal vektör olduğunu kullanın.
:::

::: exercise exr:kext-sup-not-measurable {level=1}
@thm:kext-countable-coordinates ile $\{\omega \in \mathbb{R}^{[0, 1]} : \sup_t \omega(t) \le 1\}$ kümesinin $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$'de olmadığını gösterin.
:::

::: exercise exr:kext-cylinder-product {level=2}
1. @prop:kext-cylinder-product önermesinin 2. maddesini ayrıntılı olarak ispatlayın: $E^T$'nin ölçülebilir silindirleri bir cebir oluşturur.
2. $T$'nin iki noktası varsa ve $\mathcal{E}$'nin $\varnothing$ ve $E$'den başka bir kümesi varsa $\pi_t^{-1}(B)$ tek noktalı silindirlerinin bir cebir oluşturmadığını gösterin. Onların sonlu kesişimlerinden oluşan hangi aile, $\mathcal{E}^{\otimes T}$'yi üreten bir π-sistemidir?
:::

::: exercise exr:kext-gaussian-consistent {level=2}
1. $(X_t)_{t \in T}$, her sonlu $J$ için $(X_t)_{t \in J}$ bir Gauss vektörü olan bir süreç olsun. $K(s, t) = \operatorname{Cov}(X_s, X_t)$'nin pozitif yarı tanımlı olduğunu ve sonlu boyutlu dağılımların, $m(t) = \mathbb{E} X_t$ ile @prop:kext-gaussian-consistent önermesindeki $\mathcal{N}(m_J, K_J)$ dağılımları olduğunu gösterin.
2. $K(s, t) = \cos(s - t)$'nin $\mathbb{R}$ üzerinde pozitif yarı tanımlı olduğunu, bağımsız standart normal $Z_1, Z_2$ için $X_t = Z_1 \cos t + Z_2 \sin t$ süreciyle gösterin.
:::

::: exercise exr:kext-markov-chain {level=2}
$P$, $\mathbb{N}$ üzerinde, $p \in [0, 1]$ olmak üzere, $P(0, 1) = 1$ ve $x \ge 1$ için $P(x, x + 1) = p$ ve $P(x, x - 1) = 1 - p$ olan çekirdek olsun.

1. @thm:kext-extension ve @ex:kext-markov-family ile, $\mu = \delta_0$ için dağılımları @eq:kext-markov-fdd ile verilen bir $(X_n)$ dizisi kurun. Burada ayrık metrikli $\mathbb{N}$ bir Polonya uzayıdır.
2. Hemen hemen kesin olarak $\mathbb{P}(X_{n+1} = y \mid X_0, \ldots, X_n) = P(X_n, y)$ olduğunu gösterin.
3. $\mathbb{P}(X_2 = 0)$ ve $\mathbb{P}(X_4 = 0)$ değerlerini bulun.
:::

::: exercise exr:kext-polya {level=2 compute=true}
$(X_n)_{n \ge 0}$, @ex:kext-polya-kernels içindeki Pólya torbasının çekilişleri olsun.

1. $k$ tanesi kırmızı olan $n$ çekilişlik bir dizinin olasılığının $k! \, (n - k)! / (n + 1)!$ olduğunu $n$ üzerinden tümevarımla gösterin. Çekilişlerin değiştirilebilir olduğu sonucunu çıkarın.
2. İlk $n$ çekiliş arasındaki kırmızı çekilişlerin sayısının $\{0, \ldots, n\}$ üzerinde düzgün dağıldığını gösterin.
3. Kırmızı topların oranı, P3, Bölüm 11 gereğince, hemen hemen kesin yakınsar. Limitinin $[0, 1]$ üzerinde düzgün dağıldığını gösterin.
4. `PolyaFraction` ve `KSUniform` fonksiyonlarını $10^3$ çekilişlik $10^3$ çalıştırma için çalıştırın ve Kolmogorov uzaklığını $10^4$ çalıştırmanınkiyle karşılaştırın.
:::

::: exercise exr:kext-not-measurable-sets {level=2}
@thm:kext-countable-coordinates ile şu yol kümelerinden hiçbirinin $\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$'de olmadığını gösterin:

1. en az bir $t$ için $\omega(t) = 0$ olan yollar;
2. artan yollar;
3. sınırlı yollar;
4. $t$'nin Borel fonksiyonları olan yollar. Borel olmayan bir $V \subseteq [0, 1]$ kümesi kullanın.
:::

::: exercise exr:kext-bridge {level=2}
$(B_t)$ bir Brown hareketi ve $t \in [0, 1]$ için $X_t = B_t - t B_1$ olsun.

1. $\operatorname{Cov}(X_s, X_t) = \min(s, t) - st$ olduğunu gösterin. Bu fonksiyonun $[0, 1]$ üzerinde pozitif yarı tanımlı olduğu sonucunu çıkarın.
2. @cor:kext-existence ile bu sonlu boyutlu dağılımlara sahip bir süreç elde edin ve $t$ anındaki değerinin varyansını bulun. Varyans nerede en büyüktür?
:::

::: exercise exr:kext-ulam {level=3}
Ulam lemması tam bir metriğe ihtiyaç duyar. $V$'nin de $[0, 1] \setminus V$'nin de Lebesgue dış ölçüsü $1$ olan bir $V \subseteq [0, 1]$ kümesinin var olduğunu bilinen bir olgu olarak kabul edin. $V$'ye gerçek sayı doğrusunun metriğini ve Borel kümelerinin izini verin.

1. $B \subseteq [0, 1]$ Borel kümeleri için $\mu(B \cap V) = \lambda(B)$'nin, $V$'nin Borel kümeleri üzerinde iyi tanımlı bir olasılık olduğunu gösterin.
2. Her kompakt $K \subseteq V$ için $\mu(K) = 0$ olduğunu gösterin. Demek ki @lem:kext-ulam, ayrılabilir $V$ metrik uzayında geçersizdir.
3. @lem:kext-ulam ispatının hangi adımı $V$ için bozulur?
:::

::: exercise exr:kext-extension-from-it {level=3}
Ionescu-Tulcea teoreminin P3'teki genel biçimini (@thm:mkv-ionescu-tulcea) varsayın; onda $E$ üzerinde hiçbir koşul yoktur [@ionescutulcea1949]. $(\lambda_n)$, $\mathbb{R}^{n+1}$ üzerinde, $\lambda_{n+1}(C \times \mathbb{R}) = \lambda_n(C)$ olan dağılımlar olsun.

1. $(Y_0, \ldots, Y_{n+1})$'in dağılımı $\lambda_{n+1}$ olsun. @thm:cexp-regular-exists ile, $\mathbb{R}^{n+1}$'den $\mathbb{R}$'ye, $\lambda_{n+1}$'i @eq:kext-it-step ile veren bir $P_n$ çekirdeği bulun.
2. $S = \mathbb{R}$ ve $T = \mathbb{N}$ için @thm:kext-extension teoremini çıkarın.
:::

::: exercise exr:kext-countable-functions {level=3}
1. $f \colon E^T \to \mathbb{R}$, $\mathcal{E}^{\otimes T}$'ye göre ölçülebilir olsun. $\omega$ ve $\omega'$, $T_0$ üzerinde uyuştuğunda hep $f(\omega) = f(\omega')$ olan sayılabilir bir $T_0 \subseteq T$ bulunduğunu gösterin. Rasyonel $q$'lar için $\{f < q\}$ kümelerini kullanın.
2. $(X_t)_{t \in [0, 1]}$, yollarının hepsi sürekli olan bir süreç olsun. $\sup_t X_t$'nin bir rastgele değişken olduğunu gösterin ve bunun neden @exr:kext-sup-not-measurable ile çelişmediğini açıklayın.
:::

::: exercise exr:kext-uncountable-coins {level=3}
$\mu$, $\{0, 1\}^{[0, 1]}$ üzerinde, bağımsız hilesiz $X_t$, $t \in [0, 1]$, madenî paralarının dağılımı olsun.

1. $\mu$'nün neden var olduğunu açıklayın.
2. $\{\omega : \omega(t) = 1 \text{, en az bir } t \text{ için}\}$ kümesinin çarpım σ-cebirinde olmadığını ve çarpım σ-cebirinin olasılığı $1$ olan bir kümesini içerdiğini gösterin.
3. $(t, \omega) \mapsto X_t(\omega)$'nın $\mathcal{B}[0, 1] \otimes \mathcal{F}$'ye göre ölçülebilir olduğunu varsayın. Her $A \subseteq [0, 1]$ aralığı için $\mathbb{E}\big[\big(\int_A (X_t - \frac12) \, dt\big)^2\big]$ değerini Fubini teoremiyle bulun. Hemen hemen her yol için, hemen hemen her $t$'de $X_t = \frac12$ olduğu sonucunu çıkarın; bu yanlıştır. Demek ki böyle hiçbir süreç ortak ölçülebilir değildir.
:::

::: exercise exr:kext-doob1953 {level=4 source=doob1953}
Doob'un 1953 tarihli kitabı bir süreci sonlu boyutlu dağılımlarından kurar. Bunu nerede yaptığını bulun ve durum uzayı üzerinde neyi varsaydığını not edin. Sonra bir varsayımın gerekli olduğunu gösterin. $[0, 1]$'in, Lebesgue dış ölçüleri $\lambda^*(V_k) = 1$ olan $V_1, V_2, \ldots$ kümelerinin ayrık birleşimi olduğunu bilinen bir olgu olarak kabul edin. $A_n = \bigcup_{k \ge n} V_k$ olsun ve Borel kümelerinin iziyle alınsın.

1. $B \subseteq [0, 1]$ Borel kümeleri için $P_n(B \cap A_n) = \lambda(B)$'nin $A_n$ üzerinde iyi tanımlı bir olasılık olduğunu gösterin.
2. $\mu_n$, $P_n$'nin $A_1 \times \cdots \times A_n$ içine giden $x \mapsto (x, \ldots, x)$ altındaki görüntüsü olsun. $\mu_n$'lerin tutarlı olduğunu gösterin.
3. $\prod_n A_n$ üzerindeki hiçbir olasılığın görüntülerinin $\mu_n$'ler olmadığını gösterin. $\{\omega_1 = \cdots = \omega_n\}$ olaylarını kullanın.

Burada $A_n$ uzayları birbirinden farklıdır, oysa @def:kext-projective-family tanımında tek bir $E$ vardır. Tanım ve @thm:kext-extension, aynı ispatla, farklı Polonya uzaylarının çarpımlarına taşınır.
:::

::: exercise exr:kext-daniell1919 {level=4 source=daniell1919}
Daniell'in 1919 tarihli makalesi, sonsuz sayıda boyutlu bir uzayda bir integrali, sonlu sayıda boyuttaki integrallerden kurar. Bunu nasıl yaptığını okuyun ve @eq:kext-mu0 ile karşılaştırın. Sonra kompakt bir $S$ metrik uzayı ve $T = \mathbb{N}$ için @thm:kext-extension teoremini fonksiyonların integralleriyle ispatlayın:

1. $S^{\mathbb{N}}$'nin kompakt bir metrik uzay olduğunu gösterin.
2. $\mathcal{C}$, sonlu bir $J$ ve $g \in C(S^J)$ ile $g \circ \pi_J$ fonksiyonlarının kümesi olsun. @thm:sw-stone-weierstrass ile $\mathcal{C}$'nin $C(S^{\mathbb{N}})$'de yoğun olduğunu gösterin.
3. $\Lambda(g \circ \pi_J) = \int g \, d\mu_J$'nin $\mathcal{C}$ üzerinde iyi tanımlı, pozitif ve doğrusal olduğunu ve $\lvert \Lambda f \rvert \le \lVert f \rVert_\infty$ koşulunu sağladığını gösterin. Onu $C(S^{\mathbb{N}})$'ye genişletin ve @thm:rmk-riesz teoremini uygulayın.
:::

::: exercise exr:kext-brownian-grid {level=2 compute=true}
`CovMatrix`, `Cholesky` ve `GaussianSample` fonksiyonlarını, $\min(s, t)$ kovaryansıyla, $1000$ tane $k / 1000$ anında kullanın.

1. $L$ çarpanının köşegen üzerindeki ya da altındaki her elemanının $\sqrt{1/1000}$ olduğunu kontrol edin.
2. $1$ tohumuyla $2000$ vektör örnekleyin ve $1000$ artımın her birinin örneklem varyansını hesaplayın. Bunların ortalamasını, en küçüğünü ve en büyüğünü $\frac{1}{1000}$ ile karşılaştırın.
3. Madde 2'deki yayılmayı, $2000$ normal değerin örneklem varyansının dağılımıyla açıklayın.
:::

::: exercise exr:kext-lean-unique {level=2 lean=true}
Mathlib, bir çarpım üzerindeki sonlu bir ölçünün, sonlu alt çarpımlar üzerindeki görüntüleriyle belirlendiğini `MeasureTheory.IsProjectiveLimit.unique` olarak ispatlar. @prop:kext-fdd-determine önermesinin biçimini bir $\mu$ olasılığı için ispatlayın.

```lean
open MeasureTheory

example {ι : Type*} {α : ι → Type*} [∀ i, MeasurableSpace (α i)]
    (μ ν : Measure (∀ i, α i)) [IsProbabilityMeasure μ]
    (h : ∀ I : Finset ι, μ.map I.restrict = ν.map I.restrict) : μ = ν := by
  sorry
```
:::
