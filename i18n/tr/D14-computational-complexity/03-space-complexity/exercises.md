---
title: Alıştırmalar
source: content/D14-computational-complexity/03-space-complexity/exercises.md
source_hash: "1bb02f13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spcx-palindromes {level=1}
$\{0, 1\}$ üzerindeki bütün palindromların kümesinin $\mathrm{L}$ içinde olduğunu gösterin. $n = 1000$ için sayaçlarınız kaç hücre ister?
:::

::: exercise exr:spcx-addition {level=1}
Girdi, her biri $n$ ikili basamaklı iki sayıdan, $x$ ve $y$'den oluşan bir ikilidir. $x + y$ toplamının basamaklarını, en yüksek basamak önce gelecek şekilde, logaritmik alanda hesaplayın.
:::

::: exercise exr:spcx-l-complement {level=1}
$A, B \in \mathrm{L}$ olsun. $A$'nın tümleyeninin, $A \cup B$ birleşiminin ve $A \cap B$ kesişiminin $\mathrm{L}$ içinde olduğunu gösterin. Bu üç ispattan hangisi $\mathrm{NL}$ için işlemez?
:::

::: exercise exr:spcx-tqbf-values {level=1}
Hangi formüller doğrudur? Her durumda E için ya da A için bir kazanma planı verin.

1. $\forall x \, \exists y \, \forall z \, \bigl( (x \vee \neg y \vee z) \wedge (\neg x \vee y) \bigr)$
2. $\forall x \, \exists y \, \forall z \, \bigl( (y \vee z) \wedge (x \vee \neg y \vee \neg z) \bigr)$
3. $\exists y \, \forall x \, \forall z \, \bigl( (x \vee \neg y \vee z) \wedge (\neg x \vee y) \bigr)$
:::

::: exercise exr:spcx-two-sat {level=2}
2-SAT'ın NL-tam olduğunu gösterin. @prop:ckl-two-sat içindeki gerektirme çizgesini ve @thm:spcx-immerman-szelepcsenyi teoremini kullanın.
:::

::: exercise exr:spcx-strongly-connected {level=2}
Yönlü bir çizgede her köşeden öbür köşelerin her birine bir yol varsa çizge güçlü bağlantılıdır. Güçlü bağlantılı çizgelerin kümesinin NL-tam olduğunu gösterin.
:::

::: exercise exr:spcx-loglog {level=2}
$w_m = \operatorname{bin}(1) \# \operatorname{bin}(2) \# \dots \# \operatorname{bin}(m) \#$ olsun; burada üç sembolün her biri iki bitle yazılır. $\{ w_m : m \geq 1 \}$ kümesinin $\mathrm{SPACE}(\log \log n)$ içinde olduğunu ve düzenli olmadığını gösterin. (Her zamanki gibi, bir logaritma en az $1$ demektir.)
:::

::: exercise exr:spcx-complete-sets {level=2}
1. $K_{\mathrm{P}}$, $M_\alpha$'nın $x$'i en çok $t$ adımda kabul ettiği bütün $\langle \langle \alpha, x \rangle, 1^t \rangle$ kelimelerinin kümesi olsun. $K_{\mathrm{P}} \in \mathrm{P}$ olduğunu ve her $A \in \mathrm{P}$ için $A \le_{\ell} K_{\mathrm{P}}$ olduğunu gösterin.
2. Buradan, $\mathrm{L} = \mathrm{P}$ eşitliğinin ancak ve ancak $K_{\mathrm{P}} \in \mathrm{L}$ ise geçerli olduğu sonucunu çıkarın.
3. $\mathrm{PATH}$ çizge problemini kullanmadan, makinelerle benzer bir NL-tam $K_{\mathrm{NL}}$ kümesi bulun. Makinenin hücre sayısını sınırlamak neden yetmez?
:::

::: exercise exr:spcx-nspace-hierarchy {level=2}
$g$, $g(n) \geq \log n$ koşulunu sağlayan ve alanda kurulabilir bir fonksiyon olsun; $f(n) \geq 1$ ve $f(n) = o(g(n))$ olsun. $\mathrm{NSPACE}(f) \subsetneq \mathrm{NSPACE}(g)$ olduğunu gösterin.
:::

::: exercise exr:spcx-padding {level=2}
$\mathrm{L} = \mathrm{NL}$ ise $\mathrm{SPACE}(n) = \mathrm{NSPACE}(n)$ olduğunu gösterin.
:::

::: exercise exr:spcx-mod-three-game {level=2}
$m \geq 1$ olsun. $\forall x_1 \, \exists x_2 \, \forall x_3 \, \exists x_4 \dots \forall x_{2m-1} \, \exists x_{2m}$ oyununda, $x_1 + x_2 + \dots + x_{2m}$ toplamı $3$'e bölünüyorsa E oyuncusu kazanır. Hangi $m$ değerleri için E'nin bir kazanma planı vardır? Her ikilide önce E seçerse, yani niceleyiciler $\exists x_1 \, \forall x_2 \dots \exists x_{2m-1} \, \forall x_{2m}$ olursa ne değişir?
:::

::: exercise exr:spcx-power-sums {level=2}
$p$ bir asal sayı ve $i \geq 0$ olsun. $0^0 = 1$ kabul ederek $\sum_{\lambda \in \mathbb{F}_p} \lambda^i$ toplamını hesaplayın. Sonra tek değişkenli $P(x) = x^{p-1}$ için $P(\lambda \tau + v)$ değerlerinin $\lambda = 1, \dots, p - 1$ üzerinden toplamını bulun.
:::

::: exercise exr:spcx-squaring {level=3}
Sonlu bir $\Delta$ alfabesi üzerindeki düzenli ifadeler, harflerden ve $\varepsilon$'dan birleşim, art arda ekleme ve yıldız işlemleriyle kurulur. Burada $EE$ anlamına gelen $E^2$ karesine de izin veriyoruz. $\mathrm{EQ}_\Delta$, bu tür ifadelerin aynı dili betimleyen bütün ikililerinin kümesi olsun.

1. $\mathrm{EQ}_\Delta$ kümesine $2^{O(n)}$ alanda karar verilebildiğini gösterin.
2. Tek şeritli bir makine $A$'ya karar versin ve $N = n + c$ olmak üzere şeridinin yalnızca ilk $2^N$ hücresini kullansın. Yalnızca makineye bağlı bir $\Delta$ alfabesi seçin. Uzunluğu $n \geq 1$ olan bir $x$ girdisinden, $\Delta$ üzerinde, uzunluğu $O(n^2)$ olan ve ancak ve ancak $x \in A$ ise $\Delta^*$'ın tamamını betimleyen bir $E_x$ ifadesi kurun. Bu ifade, reddeden bir çalışmanın konfigürasyonlarının listesi *olmayan* kelimeleri betimler.
3. Buradan, en az bir $\Delta$ için $\mathrm{EQ}_\Delta \notin \mathrm{SPACE}(2^{n^{1/3}})$ olduğu sonucunu çıkarın. Demek ki bu $\Delta$ için $\mathrm{EQ}_\Delta \notin \mathrm{PSPACE}$ olur.
:::

::: exercise exr:spcx-three-registers {level=3}
Üç yazmaç, $R_1, R_2, R_3$, birer bit tutar. Bir komut, $2$ modülüne göre $R_i \leftarrow R_i + R_j \cdot c$ biçimindedir; burada $i \neq j$'dir ve $c$, bir $x_l$ değişkeni ya da $1$ sabitidir. Bir formül, değişkenlerden ve $1$ sabitinden $\wedge$, $\oplus$ ($2$ modülüne göre toplam) ve $\neg$ ile kurulur. Derinliği $d$ olan bir $f$ formülü ve $i \neq j$ alın. $R_i$'ye $R_j \cdot f(x)$ ekleyen ve öbür iki yazmacı baştaki hâliyle bırakan, en çok $4^d$ komutlu bir programın var olduğunu gösterin. Programı çalıştırmak ne kadar bellek ister?
:::

::: exercise exr:spcx-one-tape-tree {level=3}
$M$, girdisi üzerinde yazılı olan tek bir şeridi bulunan bir makine olsun ve $A$'ya $T(n) \geq n$ zamanda karar versin.

1. @thm:spcx-williams ispatını $M$ için baştan sona izleyin. Her aralığın en çok iki çocuğu olduğunu gösterin.
2. $T \geq 16$ için, hiçbir $b \geq 2$ seçiminin $b + \frac Tb \log b$ sınırını $\frac12 \sqrt{T \log T}$'den küçük yapmadığını gösterin. Demek ki daha az çocuk, teoremi iyileştirmeye yetmez.
:::

::: exercise exr:spcx-one-tape-root {level=4}
$M$, @exr:spcx-one-tape-tree içindeki gibi olsun. $\operatorname{bin}(T(n))$ değerinin $O(\sqrt{T(n)})$ alanda hesaplanabildiğini varsayın. $A \in \mathrm{SPACE}(\sqrt T)$ olduğunu gösterin. Şeridi, aralarındaki uzaklık yaklaşık $\sqrt T$ olan sınırlardan kesin; sınırları, kafa onları toplamda en çok yaklaşık $\sqrt T$ kez geçecek şekilde seçin. Bu geçişlerdeki durumları listeleyin ve şeridin her parçasını kendi başına denetleyin.
:::

::: exercise exr:spcx-count-calls {level=2 compute=true}
`examples/D14/space` paketindeki `Registers` tipini kullanarak, $p = 5$ ile, yüksekliği $0$'dan $4$'e kadar olan tam ikili ağaçlar için `Add` çağrılarını sayın. Sayılar için bir formül bulun. Sonra $p = 3$ deneyin ve sonucun yanlış olduğu, iki yapraklı bir köşe bulun.
:::

::: exercise exr:spcx-lean-sum {level=2 lean=true}
@lem:spcx-dirty-sum lemmasını tek değişkenli polinomlar için, $\tau = 1$ ve $v = 0$ ile Lean'de ispatlayın.

```lean
import Mathlib.Algebra.Polynomial.Eval.Degree
import Mathlib.FieldTheory.Finite.Basic

open Polynomial

theorem sum_eval (p : ℕ) [Fact p.Prime] (P : (ZMod p)[X]) (h : P.natDegree < p - 1) :
    ∑ x ∈ Finset.univ.erase 0, P.eval x = -P.eval 0 := by
  sorry
```
:::
