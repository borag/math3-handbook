---
title: Alıştırmalar
source: content/D14-computational-complexity/06-circuits/exercises.md
source_hash: "c03c4b8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ckts-adder {level=1}
$n \geq 1$ ikili basamaklı iki sayı veriliyor. Toplamlarının $n + 1$ basamağını hesaplayan $5n - 3$ kapılı bir devre betimleyin.
:::

::: exercise exr:ckts-all-variables {level=1}
$f$, $n \geq 1$ değişkeninin hepsine bağlı olsun: her $i$ için, $x_i$ değişince $f(x)$'in değiştiği bir $x$ vardır. $f$'nin büyüklüğünün en az $n - 1$ olduğunu gösterin.
:::

::: exercise exr:ckts-parity {level=1}
(a) $n \geq 1$ bitin paritesinin büyüklüğünün $n - 1$ olduğunu gösterin. (b) $n \geq 2$ değişkenli ve bu büyüklükte başka iki fonksiyon söyleyin. (c) Devrenin derinliği en az kaç olabilir?
:::

::: exercise exr:ckts-undecidable {level=1}
(a) $\mathrm{P/poly}$'nin sayılamaz olduğunu gösterin. Buradan, onun hiçbir makinenin karar vermediği bir küme içerdiği sonucunu yeniden çıkarın. (b) $\{0, 1\}^*$'ın en az bir alt kümesinin $\mathrm{P/poly}$ içinde olmadığını gösterin.
:::

::: exercise exr:ckts-exp-hard {level=2}
$\mathrm{P} = \mathrm{NP}$ olsun. Öyle bir $A \in \mathrm{E}$ kümesi olduğunu gösterin ki bütün $n \geq 6$ için, uzunluğu $n$ olan kelimelerde $A$'ya karar veren her devrenin $2^n / (2n)$'den fazla kapısı vardır. İpucu: $N = 2^n$ değerli bir fonksiyonun tablosunu $N$ uzunluğunda bir kelime olarak alın.
:::

::: exercise exr:ckts-formula-depth {level=2}
Her kapısı en çok bir başka kapının ve yalnızca bir kez düğümü olan bir devreye *formül* denir. $s \geq 1$ kapılı bir formülün hesapladığı bir fonksiyonun, derinliği en çok $2 \lceil \log_{3/2} (s + 1) \rceil + 1$ olan bir devresi de olduğunu gösterin.
:::

::: exercise exr:ckts-monotone-cvp {level=2}
$\mathrm{MCVP}$, $C$'nin bütün kapıları $\wedge$ ya da $\vee$ olan bütün $\langle C, x \rangle \in \mathrm{CVP}$'lerin kümesi olsun. $\mathrm{MCVP}$'nin P-tam olduğunu gösterin.
:::

::: exercise exr:ckts-bpp-advice {level=2}
$M$, polinom zamanda çalışan olasılıksal bir makine, $q$ bir polinom ve $a_0, a_1, \dots$, $|a_n| \leq q(n)$ olan kelimeler olsun. $A$ öyle bir küme olsun ki her $x$ için $M$'nin $\langle x, a_{|x|} \rangle$ üzerinde “$x \in A$” sorusuna verdiği cevap en çok $\frac13$ olasılıkla yanlış olsun. $A \in \mathrm{P/poly}$ olduğunu gösterin.
:::

::: exercise exr:ckts-conp-advice {level=2}
$\mathrm{coNP} \subseteq \mathrm{NP/poly}$ olsun. $\mathrm{PH} = \Sigma_3^p$ olduğunu gösterin. İpucu: tavsiyeyi tahmin edin ve onu aynı uzunluktaki bütün kelimeler için test edin.
:::

::: exercise exr:ckts-pspace {level=2}
$\mathrm{PSPACE} \subseteq \mathrm{P/poly}$ ise $\mathrm{PSPACE} = \Sigma_2^p$ olduğunu gösterin.
:::

::: exercise exr:ckts-nc-closed {level=2}
$A \leq_{\ell} B$ ve bir $i \geq 1$ için $B \in \mathrm{NC}^i$ olsun. $j = \max(i, 2)$ ile $A \in \mathrm{NC}^j$ olduğunu gösterin.
:::

::: exercise exr:ckts-matrix-product {level=2}
$\mathbb{F}_2$ üzerinde $n$ satırlı ve $n$ sütunlu $n \geq 2$ matris verilsin. Derinliği $\lceil \log n \rceil (1 + \lceil \log n \rceil)$ ve büyüklüğü polinom olan bir devrenin, bunların çarpımının bütün elemanlarını hesapladığını gösterin.
:::

::: exercise exr:ckts-a-four {level=2}
$A_4$, $\{1, 2, 3, 4\}$'ün $12$ çift permütasyonunun grubu olsun. (a) Bütün $p, q \in A_4$ için $p \, q \, p^{-1} q^{-1}$'in birim permütasyon ya da $(1\,2)(3\,4)$ gibi iki ayrık yer değiştirmenin çarpımı olduğunu gösterin. (b) Buradan, $A_4 \setminus \{e\}$ içindeki permütasyonlardan oluşan boş olmayan hiçbir kümenin, @lem:ckts-commutator içindeki 5-devirlerin özelliğini taşımadığı sonucunu çıkarın.
:::

::: exercise exr:ckts-log-advice {level=3}
$S$, $\varphi$'nin $m$ değişkenli bir formül olduğu, $|u| \leq m$ olan ve $\varphi$'yi sağlayan en az bir atamanın $u$ ile başladığı bütün $\langle \varphi, u \, 1 \, 0^{m - |u|} \rangle$'lerin kümesi olsun. Bu küme $\mathrm{SAT}$'ın yerini tutar, çünkü o zaman aynı $\varphi$ hakkındaki bütün sorular aynı uzunluktadır. Bir $D \in \mathrm{P}$ kümesi, bir $c$ sabiti ve $n \geq 1$ için $|a_n| \leq c \log n + c$ olan $a_n$ kelimeleri olduğunu ve bütün $w$'ler için $w \in S \iff \langle w, a_{|w|} \rangle \in D$ olduğunu varsayın. $\mathrm{P} = \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:ckts-kannan-both {level=3}
(a) @thm:ckts-kannan içindeki $A$ kümesinin $\Sigma_2^p \cap \Pi_2^p$ içinde seçilebileceğini gösterin. (b) Öyle bir $k$ olduğunu varsayın ki $\mathrm{P}$ içindeki her kümeye en çok $c \, n^k + c$ kapılı devreler karar verir; burada $c$ kümeye bağlı olabilir. $\mathrm{P} \neq \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:ckts-two-ones {level=4 source=schnorr1974}
$x$'in $n \geq 2$ bitinden en az ikisi $1$ ise $T_n(x) = 1$ olsun. $T_n$'nin büyüklüğünün en az $2n - 3$ olduğunu gösterin. İpucu: kapı sayısı en az olan bir devre alın ve girdileri $x_i$ ve $x_j$ olan bir ilk kapıya bakın. Bu iki girdiden en az biri başka bir kapının da düğümüdür.
:::

::: exercise exr:ckts-compute {level=2 compute=true}
`examples/D14/circuits` paketindeki `Least` ve `Formulas` fonksiyonlarını kullanın. (a) Bir kapının değeri yalnızca bir kez kullanılabiliyorsa üç değişkenli bir fonksiyona daha çok kapı gerekir mi? (b) Şimdi $\oplus$ ve $\leftrightarrow$ kapılarını yasaklayın ve her değeri yalnızca bir kez kullanın. Kaç fonksiyona $0, 1, 2, \dots$ kapı gerekir? Üç bitin paritesine kaç kapı gerekir?
:::

::: exercise exr:ckts-lean {level=2 lean=true}
$D$ sonlu bir betimlemeler kümesi olsun, örneğin en çok $S$ kapılı devreler, ve `eval d`, $d$'nin betimlediği fonksiyon olsun. Lean'de ispatlayın: $2 |D| < 2^{2^n}$ ise $n$ değişkenli bütün Boole fonksiyonlarının yarısından fazlasının betimlemesi yoktur.

```lean
import Mathlib.Data.Fintype.BigOperators

open Finset Classical in
theorem half_hard {n : ℕ} {D : Type*} [Fintype D]
    (eval : D → (Fin n → Bool) → Bool) (h : 2 * Fintype.card D < 2 ^ 2 ^ n) :
    2 ^ 2 ^ n < 2 * #{f : (Fin n → Bool) → Bool | ∀ d, eval d ≠ f} := by
  sorry
```
:::
