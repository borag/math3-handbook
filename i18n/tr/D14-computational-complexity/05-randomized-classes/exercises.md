---
title: Alıştırmalar
source: content/D14-computational-complexity/05-randomized-classes/exercises.md
source_hash: "9df958b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bppr-freivalds-error {level=1}
Freivalds testinde $r$'nin elemanlarını $\{0, 1\}$ yerine $\{0, 1, \dots, 2^b - 1\}$ içinden düzgün dağılımla alın.

1. Bir testin bir hatayı en çok $2^{-b}$ olasılıkla kaçırdığını gösterin.
2. $n = 1000$ için $b = 30$ ile bir testi ve $b = 1$ ile $30$ testi karşılaştırın: her biri kaç çarpma yapar?
:::

::: exercise exr:bppr-rp-closure {level=1}
$A, B \in \mathrm{RP}$ olsun. $A \cup B$ ve $A \cap B$ kümelerinin $\mathrm{RP}$ içinde olduğunu gösterin.
:::

::: exercise exr:bppr-bpp-complement {level=1}
$\mathrm{BPP}$ ve $\mathrm{ZPP}$ sınıflarının tümleyen altında kapalı olduğunu gösterin. Aynı ispat $\mathrm{RP}$ ve $\mathrm{PP}$ için neden geçersizdir?
:::

::: exercise exr:bppr-runs {level=1}
Bir makinenin her çalıştırması en çok $\frac13$ olasılıkla yanlıştır. Çoğunluğun en çok $10^{-9}$ olasılıkla yanlış olması için, Hoeffding eşitsizliğine göre kaç çalıştırma yeter? `VoteError` fonksiyonuyla, yeterli olan ve tek sayı olan en küçük çalıştırma sayısını bulun.
:::

::: exercise exr:bppr-weak-rp {level=2}
Polinom zamanda çalışan bir makine bir $x \notin A$ kelimesini hiçbir zaman kabul etmiyor. Uzunluğu $n \geq 1$ olan her $x \in A$ kelimesini en az $\frac1n$ olasılıkla kabul ediyor, dolayısıyla hatası $1 - \frac1n$ kadar büyük olabilir.

1. $A \in \mathrm{RP}$ olduğunu gösterin.
2. Bir $c \geq 1$ tam sayısı için, $\frac1n$ yerine $n^{-c}$ ile aynısını gösterin.
3. $\frac1n$ yerine $2^{-n}$ konursa ne ters gider?
:::

::: exercise exr:bppr-zpp-root {level=2}
$p$, tek sayı olan bir asal olsun. $1, \dots, p - 1$ sayılarının tam yarısı $p$ modülüne göre kare değildir ve $z$ ancak ve ancak $z^{(p - 1)/2} \equiv -1 \pmod p$ ise bunlardan biridir. $p$'den, bir $a$ karesinden ve kare olmayan bir $z$ sayısından $a$'nın $p$ modülüne göre bir karekökünü hesaplayan, polinom zamanda çalışan deterministik bir algoritma (Tonelli) vardır.

1. $2^\tau$, ikinin $2^\tau \geq p$ olan en küçük kuvveti olsun. $z$'yi $\{0, \dots, 2^\tau - 1\}$ içinden düzgün dağılımla seçin. $z < p$ olmasının ve $z$'nin $p$ modülüne göre kare olmamasının birlikte en az $\frac16$ olasılıklı olduğunu gösterin.
2. $p$ tek sayı olan bir asal ve $a$, $p$ modülüne göre sıfırdan farklı bir kare olsun. $r$, $a$'nın $\{1, \dots, p - 1\}$ içindeki iki karekökünden küçüğü olsun. $A$, $r$'nin $i$ numaralı ikili basamağı $1$ olan bu türden $\langle p, a, i \rangle$ üçlülerinin kümesi olsun. $A \in \mathrm{ZPP}$ olduğunu gösterin.
3. Saati olmayan bir makinede $z$ seçimlerinin beklenen sayısını sınırlayın.
:::

::: exercise exr:bppr-np-in-bpp {level=2}
$\mathrm{NP} \subseteq \mathrm{BPP}$ ise $\mathrm{NP} = \mathrm{RP}$ olduğunu gösterin. (Sağlayan bir atamayı her seferinde bir değişken için bulun.)
:::

::: exercise exr:bppr-pp-complement {level=2}
$M$, $A \in \mathrm{PP}$ için $x$ üzerinde $m \geq 2$ para kullanan bir makine olsun. Yeni bir makine $M$'yi çalıştırır, sonra $m$ para daha atar. Bunların hepsi $0$ ise reddeder. Aksi hâlde $M$'nin cevabını verir.

1. Yeni makinenin $x$'i, $x \in A$ ise $\frac12$'den büyük olasılıkla, $x \notin A$ ise $\frac12$'den *küçük* olasılıkla kabul ettiğini gösterin.
2. Buradan $\mathrm{PP}$'nin tümleyen altında kapalı olduğu sonucunu çıkarın.
:::

::: exercise exr:bppr-promise {level=2}
1. @prop:bppr-promise-complete önermesini ispatlayın.
2. Önermedeki $Y$ bir kelime kümesidir. İspatın neden $Y \in \mathrm{BPP}$ olduğunu göstermediğini açıklayın.
:::

::: exercise exr:bppr-bpp-bpp {level=2}
$\mathrm{BPP}^{A}$, $A$ kâhinli bir olasılıksal makinenin (@def:phie-relativized) polinom zamanda $\mathrm{BPP}$'nin hatalarıyla karar verdiği kümelerin sınıfı olsun. Her $A \in \mathrm{BPP}$ için $\mathrm{BPP}^A = \mathrm{BPP}$ olduğunu gösterin. Kısaca, $\mathrm{BPP}^{\mathrm{BPP}} = \mathrm{BPP}$.
:::

::: exercise exr:bppr-mixing-same {level=2}
$G$, $n$ köşeli $d$-düzenli bir çizge ve $\lambda = \lambda(G)$ olsun.

1. Boş olmayan bir $S$ kümesinin bir köşesinden $S$'nin köşelerine, bir ilmek bir kez sayılmak üzere, ortalama en çok $\lambda + (d - \lambda) \frac{|S|}{n}$ ayrıt gittiğini gösterin.
2. Bunu, $x = 0$ olan beş köşe için @ex:bppr-mixing içindeki sayımla karşılaştırın.
3. $G$'nin ilmeği ve paralel ayrıtı olmasın. $n > d - \lambda$ ise bir tam alt çizgenin köşe sayısı için hangi sınır çıkar?
:::

::: exercise exr:bppr-diameter {level=2}
$G$, $n \geq 2$ köşeli $d$-düzenli bir çizge ve $0 < \sigma < 1$ olmak üzere $\sigma = \lambda(G)/d$ olsun.

1. $\sigma^t < \frac1n$ ise herhangi iki köşe arasında tam olarak $t$ adımlık bir yürüyüş olduğunu gösterin.
2. Buradan, herhangi iki köşe arasındaki uzaklığın en çok $\frac{\ln n}{\ln (1/\sigma)} + 1$ olduğu sonucunu çıkarın.
3. @sec:bppr-gabber-galil kısmındaki, bir milyon köşeli $G_{1000}$ çizgesi için hangi sınırı elde edersiniz?
:::

::: exercise exr:bppr-independent {level=2}
$S$, $n$ köşeli $d$-düzenli bir çizgede $e(S, S) = 0$ olan bir köşe kümesi olsun.

1. $|S| \leq \frac{\lambda}{d + \lambda} \, n$ olduğunu gösterin.
2. Bu, @sec:bppr-gabber-galil kısmındaki $G_5$ çizgesi için hangi sınırı verir? Gerçek en büyük değeri bulun. ($G_5$'in hangi köşelerinde ilmek yoktur?)
:::

::: exercise exr:bppr-matching {level=3}
$X$, değişkenlerden oluşan $m \times m$ bir matris olsun. $k \leq m$ için $e_k$, $X$'in $k$ farklı özdeğerinin çarpımlarının toplamı ve $p_i$, $X^i$'nin izi olsun.

1. $k \, e_k = \sum_{i = 1}^k (-1)^{i - 1} e_{k - i} \, p_i$ olduğunu gösterin. ($\prod_j (1 + x_j t)$'nin logaritmik türevine bakın.)
2. $m! \det X$ için, büyüklüğü $m$'ye göre polinom olan, bölmesiz bir aritmetik devre bulun.
3. @thm:gmx-tutte-matrix ve @thm:bppr-pit teoremlerini kullanarak, mükemmel eşlemesi olan çizgelerin kümesinin $\mathrm{RP}$ içinde olduğunu gösterin. @alg:gmx-tutte-test algoritmasına göre hangi farkları görüyorsunuz?
:::

::: exercise exr:bppr-gap-diameter {level=3}
$G$, $n \geq 2$ köşeli bağlantılı $d$-düzenli bir çizge ve $\Delta$, iki köşe arasındaki en büyük uzaklık olsun.

1. $A$'nın birinci dışındaki her $\mu$ özdeğerinin $d - \mu \geq \frac{1}{n \Delta}$ koşulunu sağladığını gösterin.
2. Her köşede bir ilmek olduğunu varsayın. $d + \mu \geq 2$ olduğunu gösterin ve $\lambda(G)$ için bir sınır verin.
3. Küçük bir $\Delta$ büyük bir aralık vermez. $m \geq 4$ için $m$ köşeli iki tam çizge alın, birinciden bir $uv$ ayrıtını, ikinciden bir $u'v'$ ayrıtını kaldırın ve $uu'$ ile $vv'$ ayrıtlarını ekleyin. $\Delta = 3$ olduğunu, ama birinci dışındaki en az bir $\mu$ özdeğeri için $d - \mu \leq \frac4m$ olduğunu gösterin.
:::

::: exercise exr:bppr-lower-bound {level=4 source=nilli1991}
$d \geq 3$ sabit olsun ve $G$, ilmeklere ve paralel ayrıtlara izin verilmek üzere, $n$ köşeli $d$-düzenli bir çizge olsun. Yalnızca $n$ ve $d$'ye bağlı olan ve $n \to \infty$ iken $0$'a yakınsayan $\varepsilon_n$ sayılarıyla şunu gösterin:
$$ \lambda(G) \geq 2 \sqrt{d - 1} \, \bigl( 1 - \varepsilon_n \bigr) $$
(Başlangıcına dönen $2k$ uzunluğundaki yürüyüşleri sayın ve $A^{2k}$'nin iziyle karşılaştırın.)
:::

::: exercise exr:bppr-eigenvalues {level=2 compute=true}
@sec:bppr-gabber-galil kısmındaki çizgeler için $n = 2, \dots, 40$ olmak üzere $\lambda(G_n)$'yi hesaplayın. Değerler $n$ ile artar mı? En büyüğü, $5 \sqrt 2$ ile karşılaştırıldığında ne kadar büyüktür?
:::

::: exercise exr:bppr-lean {level=2 lean=true}
@thm:bppr-amplification teoremindeki oylama sınırını Lean'de ispatlayın. Mathlib'de değişkenlerin toplamları için Hoeffding eşitsizliği `ProbabilityTheory.HasSubgaussianMGF.measure_sum_range_ge_le_of_iIndepFun` adıyla, sınırlı tek bir değişken için olanı da `ProbabilityTheory.hasSubgaussianMGF_of_mem_Icc` adıyla bulunur.

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory

theorem vote_error {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hind : iIndepFun X μ) (hm : ∀ i, Measurable (X i))
    (h01 : ∀ i ω, X i ω ∈ Set.Icc (0 : ℝ) 1) (p : ℝ) (hp : p ≤ 1 / 2)
    (hX : ∀ i, μ[X i] ≤ p) (k : ℕ) :
    μ.real {ω | (k : ℝ) / 2 ≤ ∑ i ∈ Finset.range k, X i ω} ≤
      Real.exp (-2 * k * (1 / 2 - p) ^ 2) := by
  sorry
```
:::
