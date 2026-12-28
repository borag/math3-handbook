---
title: Alıştırmalar
source: content/D14-computational-complexity/08-quantum/exercises.md
source_hash: "03f80c11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bqpc-hadamard {level=1}
$H H = I$, $H X H = Z$ ve $H Z H = X$ olduğunu gösterin.
:::

::: exercise exr:bqpc-measure {level=1}
İki kübit $\frac{1}{\sqrt6} (\lvert 00 \rangle + 2 \lvert 01 \rangle - \lvert 10 \rangle)$ durumundadır. (a) Birinci kübiti, (b) ikinci kübiti ölçün. Sonuçların olasılıklarını ve onlardan sonraki durumları verin.
:::

::: exercise exr:bqpc-product {level=1}
(a) $\frac12 (\lvert 00 \rangle - \lvert 01 \rangle + \lvert 10 \rangle - \lvert 11 \rangle)$'i iki durumun bir çarpımı olarak yazın. (b) İki kübitin genlikleri $a_{00}, a_{01}, a_{10}, a_{11}$ olan bir durumunun ancak ve ancak $a_{00} a_{11} = a_{01} a_{10}$ ise bir çarpım olduğunu gösterin.
:::

::: exercise exr:bqpc-cnot {level=1}
*Kontrollü işaret*, $\lvert ab \rangle \mapsto (-1)^{ab} \lvert ab \rangle$ kapısıdır. Ondan ve iki Hadamard kapısından kontrollü NOT'u kurun.
:::

::: exercise exr:bqpc-and {level=2}
$2$ modülüne göre $x_1 x_2 \cdots x_n$'yi bir $y$ kübitine ekleyen, $x$ kelimesini koruyan ve bütün çalışma kübitlerini oldukları gibi geri veren bir Toffoli kapıları devresi istiyoruz. Aşağıdakilerle böyle bir devre bulun:

(a) $n \geq 3$ için, $0$ olarak başlayan $n - 2$ çalışma kübiti ve $2n - 3$ kapı;

(b) $n \geq 3$ için, herhangi bir kelimeyle başlayan $n - 2$ çalışma kübiti ve $4 (n-2)$ kapı;

(c) $n \geq 5$ için, herhangi bir harfle başlayan bir çalışma kübiti ve $8 (n - 3)$ kapı. İpucu: $x$ ve $y$'nin, devrenin bir parçasının kullanmadığı kübitleri, (b) için o parçanın çalışma kübitleri olabilir.
:::

::: exercise exr:bqpc-closure {level=2}
$A, B \in \mathrm{BQP}$ olsun. (a) $A$'nın tümleyeninin ve (b) $A \cap B$'nin $\mathrm{BQP}$ içinde olduğunu gösterin. $A$'nın devresi, $1$ olarak başlayan iki kübiti değiştirebilir.
:::

::: exercise exr:bqpc-subroutine {level=2}
$B \in \mathrm{BQP}$ olsun. $\mathrm{BQP}^B = \mathrm{BQP}$ olduğunu gösterin. Demek ki $\mathrm{BQP}^{\mathrm{BQP}} = \mathrm{BQP}$ olur; burada sol taraf, bütün $B \in \mathrm{BQP}$ üzerinden $\mathrm{BQP}^B$'lerin birleşimidir. İpucu: bir $u$ sorusunun yerine $u$'nun bir kopyasını, $B$'nin bir devresinin kopya üzerinde bir çalışmasını, bir kontrollü NOT'u ve geriye doğru adımları koyun. Sonuç, sorudan sonraki durumdan ne kadar uzaktır?
:::

::: exercise exr:bqpc-deutsch-jozsa {level=2}
$n \geq 1$ olsun. Bir $f : \{0, 1\}^n \to \{0, 1\}$ fonksiyonu ya sabittir ya da $1$ değerini tam olarak $2^{n-1}$ kez alır. Bu, D. Deutsch ve R. Jozsa'nın problemidir. (a) İki durum arasında bir işaret sorusuyla ve hatasız karar verin. (b) Deterministik bir algoritma en çok kaç soru gerektirir ve neden daha azı yetmez? (c) $3$ soruluk rastgele bir algoritmanın hatasının en çok $\frac14$ olduğunu gösterin.
:::

::: exercise exr:bqpc-bernstein-vazirani {level=2}
@eq:bqpc-hadamard-all içindeki gibi, $s \in \{0, 1\}^n$ ve $f(x) = s \cdot x$ olsun. (a) $s$'yi bir işaret sorusuyla ve hatasız bulun. (b) $q \leq n$ soruluk her rastgele algoritma için, onun en çok $2^{q-n}$ olasılıkla bulduğu bir $s$ olduğunu gösterin.
:::

::: exercise exr:bqpc-no-message {level=2}
Alice'te bir durumun ilk $k$ kübiti, Bob'da öbür $l$ kübiti vardır. Durum dolanık olabilir. Bob kübitlerini ölçer. Sonuçlarının olasılıklarının şu durumlarda aynı olduğunu gösterin: (a) Alice önce kendi kübitlerine ortogonal bir matris uygularsa, (b) Alice önce onları ölçer ve sonucu ona söylemezse.
:::

::: exercise exr:bqpc-grover {level=2}
Grover algoritmasında, $n \geq 1$ olmak üzere $N = 2^n$ yerden biri işaretlenmiş olsun ve $\sin \theta = \frac{1}{\sqrt N}$ ile $0 < \theta < \frac{\pi}{2}$ olsun. (a) $t$ adımdan sonra işaretlenmiş yerin olasılığının $\sin^2 ((2t + 1) \theta)$ olduğunu gösterin. (b) $t = \lfloor \frac{\pi}{4 \theta} \rfloor$ için bunun en az $1 - \frac1N$ olduğunu ve $t \leq \frac{\pi}{4} \sqrt N$ olduğunu gösterin.
:::

::: exercise exr:bqpc-unknown {level=2}
Şimdi $N = 2^n$ yerin $M$ tanesi işaretlenmiştir; $1 \leq M < N$'dir ve $M$ bilinmemektedir. $0 < \theta < \frac{\pi}{2}$ ile $\sin \theta = \sqrt{M / N}$ olsun. (a) $t \in \{0, \dots, m - 1\}$ sayısını rastgele seçin ve $t$ adım yapın. Bir ölçümün işaretlenmiş bir yeri şu olasılıkla verdiğini gösterin:
$$ \frac12 - \frac{\sin (4 m \theta)}{4 m \sin (2 \theta)} . $$
(b) Her $M \geq 1$ için işaretlenmiş bir yeri en az $\frac14$ olasılıkla bulan, en çok $\sqrt N + 2$ soruluk bir algoritma verin.
:::

::: exercise exr:bqpc-garbage {level=2}
(a) $f : \{0, 1\}^n \to \{0, 1\}^n$ bir değeri iki kez alsın. Hiçbir ortogonal matrisin bütün $x$ için $\lvert x \rangle \mapsto \lvert f(x) \rangle$ koşulunu sağlamadığını gösterin. (b) Simon algoritmasının bir turunda sorunun yerine $\lvert x \rangle \lvert y \rangle \lvert z \rangle \mapsto \lvert x \rangle \lvert y \oplus f(x) \rangle \lvert z \oplus x \rangle$ olan bir kapı koyun; burada $z$, $0^n$ olarak başlar. Sonuçların olasılıkları şimdi nedir?
:::

::: exercise exr:bqpc-parity {level=3}
$N \geq 1$ olsun. Bir devre, bir $X \in \{0, 1\}^N$ kelimesinin harflerini $T$ tane $\lvert i \rangle \lvert b \rangle \mapsto \lvert i \rangle \lvert b \oplus X_i \rangle$ sorusuyla sorar. (a) Kabul olasılığının, $\{0, 1\}^N$ üzerinde, $X_1, \dots, X_N$'nin derecesi en çok $2T$ olan bir polinomu olduğunu gösterin. (b) $P$, derecesi $N$'den küçük bir polinom olsun. $\sum_X (-1)^{X_1 + \dots + X_N} P(X) = 0$ olduğunu gösterin. (c) Devrenin her $X$ için $X_1 + \dots + X_N$'nin paritesini en az $\frac23$ olasılıkla bulduğunu varsayın. $T \geq \frac{N}{2}$ olduğunu gösterin. (d) Pariteyi $\lceil \frac N2 \rceil$ soruyla ve hatasız bulun.
:::

::: exercise exr:bqpc-threshold {level=3}
(a) Her $A \in \mathrm{BQP}$ için öyle bir $g \in \mathrm{\#P}$ olduğunu gösterin ki polinom zamanlı deterministik bir makine, $x \in A$ olup olmadığına tek bir $g(x)$ sorusuyla karar versin. (b) @def:bqpc-bqp tanımını değiştirin: şimdi $x \in A$ ancak ve ancak sonuç $\frac12$'nin üstünde bir olasılıkla $1$ ise geçerli olsun. Bunun $\mathrm{PP}$ sınıfını verdiğini gösterin.
:::

::: exercise exr:bqpc-space {level=4}
$n$ kübit üzerindeki bir devre $d$ katmandan oluşuyorsa ve bir katmanın kapıları farklı kübitler üzerinde etki ediyorsa devrenin *derinliği* $d$'dir. $2 \leq d \leq 2^n$ olsun. Bir makine devreyi, bir başlangıç kelimesini ve çıktı kübitini alır ve sonucun ya en az $\frac23$ ya da en çok $\frac13$ olasılıkla $1$ olduğunu bilir. Hangi durumun geçerli olduğuna $O(n \log d)$ alanda ve $d^{O(n)}$ zamanda karar verdiğini gösterin. İpucu: Savitch teoreminin ispatındaki gibi devreyi ortadan kesin. Genlikler kaç bit gerektirir? Matrislerin hatalarını normda ölçün.
:::

::: exercise exr:bqpc-random-circuit {level=2 compute=true}
$p_x$, `examples/D14/quantum` paketinin `RandomCircuit(10, 1000, rand.New(rand.NewPCG(8, 1)))` çağrısından sonra $1024$ kelimenin olasılıkları olsun. (a) Durumun uzunluğunu, en büyük $p_x$'i ve $\sum_x p_x^2$'yi hesaplayın. (b) Birim kürenin düzgün dağılımlı rastgele bir $(a_1, \dots, a_N)$ noktası, bağımsız standart normal $g_i$'lerle $\frac{1}{|g|} (g_1, \dots, g_N)$'dir ve $|g|$'den bağımsızdır. $\sum a_i^4$'ün ortalamasını hesaplayın ve (a) ile karşılaştırın.
:::

::: exercise exr:bqpc-lean {level=3 lean=true}
Üniter matrislerin bir çarpımının üniter olduğunu Lean'de ispatlayın ve kopyalanamazlık teoreminin $r = 0$ durumunu karmaşık genliklerle ispatlayın. Burada `tens u v` iki durumun çarpımı, `star ψ ⬝ᵥ φ` ise iç çarpımdır.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.LinearAlgebra.UnitaryGroup

open Matrix

variable {m : Type*} [Fintype m] [DecidableEq m]

/-- The product of two vectors, as a vector on pairs. -/
def tens (u v : m → ℂ) : m × m → ℂ := fun p => u p.1 * v p.2

theorem mul_unitary {U V : Matrix m m ℂ} (hU : U ∈ unitaryGroup m ℂ)
    (hV : V ∈ unitaryGroup m ℂ) : U * V ∈ unitaryGroup m ℂ := by
  sorry

theorem no_cloning {U : Matrix (m × m) (m × m) ℂ} (hU : U ∈ unitaryGroup (m × m) ℂ)
    {e ψ φ : m → ℂ} (he : star e ⬝ᵥ e = 1)
    (hψ : U *ᵥ tens ψ e = tens ψ ψ) (hφ : U *ᵥ tens φ e = tens φ φ) :
    star ψ ⬝ᵥ φ = 0 ∨ star ψ ⬝ᵥ φ = 1 := by
  sorry
```
:::
