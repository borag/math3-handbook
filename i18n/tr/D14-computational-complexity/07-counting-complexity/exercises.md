---
title: Alıştırmalar
source: content/D14-computational-complexity/07-counting-complexity/exercises.md
source_hash: "c40c67ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:shrp-three-rows {level=1}
Şu matrisin permanentını ve determinantını hesaplayın:
$$ \begin{pmatrix} 1 & 2 & 0 \\ 3 & 1 & 1 \\ 0 & 2 & 1 \end{pmatrix} . $$
Yönlü çizgeyi çizin ve döngü örtülerini ağırlıklarıyla birlikte listeleyin.
:::

::: exercise exr:shrp-board {level=1}
$a_n$, bir $2 \times n$ tahtaya, herhangi ikisi örtüşmeyecek şekilde domino koymanın bütün yollarının sayısı olsun. Kareler boş kalabilir. $b_n$, üst satırda bir karesi daha olan tahta için aynı sayı olsun; böylece $a_0 = b_0 = 1$ olur. $n \geq 1$ için $b_n = a_n + b_{n-1}$ ve $n \geq 2$ için $a_n = 2 a_{n-1} + a_{n-2} + 2 b_{n-2}$ olduğunu gösterin. $a_4$'ü hesaplayın.
:::

::: exercise exr:shrp-sums {level=1}
$f, g \in \mathrm{\#P}$ olsun. $f + g$ ve $f \cdot g$ fonksiyonlarının $\mathrm{\#P}$ içinde olduğunu gösterin.
:::

::: exercise exr:shrp-fp {level=1}
Bir makine, değerleri ikili yazılışla verilen bir $f \colon \{0, 1\}^* \to \{0, 1, 2, \dots\}$ fonksiyonunu polinom zamanda hesaplıyor. $f \in \mathrm{\#P}$ olduğunu gösterin.
:::

::: exercise exr:shrp-pp-oracle {level=2}
$\mathrm{P}^{\mathrm{PP}} = \mathrm{P}^{\mathrm{\#P}}$ olduğunu gösterin; burada $\mathrm{P}^{\mathrm{PP}}$, $A \in \mathrm{PP}$ olmak üzere $\mathrm{P}^A$ sınıflarının birleşimidir. İpucu: $g \in \mathrm{\#P}$ için, $g(z) > k$ olan bütün $\langle z, k \rangle$ ikililerinin kümesi $\mathrm{PP}$ içindedir.
:::

::: exercise exr:shrp-mod-two {level=2}
(a) Her tam sayı matris için $\operatorname{perm} M \equiv \det M \pmod 2$ olduğunu ve bir makinenin bu kalanı polinom zamanda bulduğunu gösterin. (b) İki parçalı bir çizgenin mükemmel eşlemelerinin sayısının tek sayı olup olmadığına polinom zamanda karar verilebileceği sonucunu çıkarın.
:::

::: exercise exr:shrp-clause-table {level=2}
@lem:shrp-clause ispatını tamamlayın: en çok iki dış yaydan oluşan her $F$ kümesi için döngü örtüsünü bulun ve bunun tek örtü olduğunu gösterin.
:::

::: exercise exr:shrp-ryser {level=2}
Ryser'in @eq:shrp-ryser formülünü ispatlayın. İpucu: çarpımı, satırlardan sütunlara bütün fonksiyonlar üzerinde bir toplam olarak açın.
:::

::: exercise exr:shrp-parity-oracle {level=2}
$A \in \mathrm{\oplus P}$ olsun. Ancak ve ancak $\langle x, y \rangle \in B$ olan $y \in \{0,1\}^{q(|x|)}$ kelimelerinin sayısı tek sayı ise $x \in D$ olacak şekilde bir $q$ polinomu ve bir $B \in \mathrm{P}^A$ kümesi varsa, bir $D$ kümesi $\mathrm{\oplus P}^A$ içindedir. $\mathrm{\oplus P}^A \subseteq \mathrm{\oplus P}$ olduğunu gösterin. İpucu: kâhinin cevaplarını tahmin edin.
:::

::: exercise exr:shrp-two-sat {level=2}
@exr:shrp-independent-sets alıştırmasını kullanarak, her tümcesinde iki literal olan bir formülü sağlayan atamaların sayısının, bütün literaller değillenmiş değişkenler olduğunda bile, #P-tam olduğunu gösterin.
:::

::: exercise exr:shrp-naive {level=2}
$\varphi = (x_1 \wedge \dots \wedge x_{40}) \vee (x_{41} \wedge \dots \wedge x_{80})$ olsun. (a) Onu sağlayan atamaların $s$ sayısını hesaplayın. (b) $80$ değişkenin düzgün dağılımlı bir milyon atamasını seçiyoruz. Bunlardan en az birinin $\varphi$'yi sağlaması olasılığını üstten sınırlayın. (c) $\%10$ hata için @thm:shrp-karp-luby kaç örnek gerektirir?
:::

::: exercise exr:shrp-boxes {level=2}
Bir *kutu*, $a_j < b_j$ tam sayıları ile $d$ tane $[a_j, b_j]$ aralığının çarpımıdır. Sayılar ikili yazılışla verildiğinde, $m$ kutunun birleşiminin hacmi için tam polinom zamanlı rastgele bir yaklaşım şeması betimleyin. Hepsini çevreleyen büyük bir kutunun rastgele bir noktası neden işe yaramaz?
:::

::: exercise exr:shrp-sampling {level=2}
$\mathrm{\#SAT}$ kâhinli ve hilesiz paralar atan bir makine, sağlanabilir bir $\varphi$ formülünü ve $1^k$'yi alır. Makinenin polinom zamanda ya düzgün dağılımlı rastgele bir sağlayan atama verebileceğini ya da, en çok $2^{-k}$ olasılıkla, “sonuç yok” diyebileceğini gösterin.
:::

::: exercise exr:shrp-independent-sets {level=3}
Bir çizgenin bütün bağımsız kümelerinin sayısının #P-tam olduğunu gösterin.

1. $\Gamma$, her tarafında $n$ köşe olan iki parçalı bir çizge olsun. Birinci tarafın her köşesini, derecesi $1$ olan $k$ yeni köşeye birleştirin. Yeni çizgenin bütün eşlemelerinin sayısını, $\Gamma$'nın $i$ ayrıtlı eşlemelerinin $m_i$ sayılarıyla ifade edin.
2. $m_n$'yi bulmak için $k$'nin birkaç değerini kullanın.
3. Eşlemelerden bağımsız kümelere geçin.
:::

::: exercise exr:shrp-mod-four {level=3}
Bir makinenin, bir tam sayı matrisin $4$ modülüne göre permanentını polinom zamanda bulduğunu gösterin. İpucu: bir satırın bir katını başka bir satıra eklersek permanenta ne olur?
:::

::: exercise exr:shrp-average {level=3}
@cor:shrp-average sonucunu ispatlayın. Asalların sayısı için @lem:spcx-primes lemmasını kullanın.
:::

::: exercise exr:shrp-third-level {level=3}
$T \subseteq \{0, 1\}^M$, $M \geq 1$ ve $|T| \geq 1$ olan bir küme olsun. $k$ tane $a \cdot y = b$ denkleminden oluşan bir $h$ listesi için $h(y)$, $k$ tane $a \cdot y + b$ bitinin kelimesi olsun. $I(k)$ şu önerme olsun: $k$ denklemlik öyle $M$ liste vardır ki her $y \in T$ için bu listelerden en az biri, $z \neq y$ olan bütün $z \in T$ için $h(z) \neq h(y)$ koşulunu sağlar.

1. Şunu gösterin: $|T| \leq 2^{k-1}$ ise $I(k)$ doğrudur. $I(k)$ doğruysa $|T| \leq M \cdot 2^k$ olur.
2. $f \in \mathrm{\#P}$ olsun ve $p \geq 1$ bir polinom olsun. $\Sigma_2^p$ içinde bir kâhini olan, polinom zamanlı deterministik bir makinenin, her $x$ için @eq:shrp-stockmeyer eşitsizliklerini sağlayan bir $F$ sayısı hesapladığını gösterin.
:::

::: exercise exr:shrp-lipton-half {level=4}
$0 < \varepsilon \leq \frac12$ ve $N \geq \frac{2n+1}{\varepsilon} + \frac{3}{\varepsilon^2}$ olsun ve $p > N$ bir asal olsun. $\beta$, $\mathbb{F}_p$ üzerindeki bütün $n \times n$ matrislerin en az $\frac12 + \varepsilon$ oranındaki bir kısmında permanentla aynı değeri alsın. $\beta$'yı kâhin olarak kullanan olasılıksal bir makinenin, $N$ ve $\log p$ cinsinden polinom zamanda, her $A$ için $\operatorname{perm} A$ değerini en az $\frac23$ olasılıkla bulduğunu gösterin. Makine $\mathbb{F}_p$'nin düzgün dağılımlı elemanlarını seçebilir. İpucu: $A + tR + t^2 Q$ noktalarını ve @thm:bwd-welch teoremini alın.
:::

::: exercise exr:shrp-compute {level=2 compute=true}
(a) Bir $n \times n$ matrisin elemanları bağımsız hilesiz paralardır. Permanentının ortalaması nedir? (b) $1 \leq i, j \leq 18$ için, $i j$'nin $19$ modülüne göre kalanı en çok $9$ ise $m_{ij} = 1$, aksi hâlde $m_{ij} = 0$ olsun. Permanentı `examples/D14/counting` paketinin `Permanent` fonksiyonuyla hesaplayın ve ortalamayla karşılaştırın. (c) Bu matrisin determinantı nedir?
:::

::: exercise exr:shrp-lean-ryser {level=3 lean=true}
Ryser formülünü Lean'de ispatlayın. Burada `#Sᶜ`, $n - |S|$'dir.

```lean
import Mathlib.LinearAlgebra.Matrix.Permanent
import Mathlib.Algebra.BigOperators.Ring.Finset
import Mathlib.Combinatorics.Enumerative.InclusionExclusion
import Mathlib.Data.Fintype.Perm

open Finset Equiv

theorem ryser {n : ℕ} {R : Type*} [CommRing R] (M : Matrix (Fin n) (Fin n) R) :
    M.permanent = ∑ S : Finset (Fin n), (-1) ^ #Sᶜ * ∏ i, ∑ j ∈ S, M i j := by
  sorry
```
:::
