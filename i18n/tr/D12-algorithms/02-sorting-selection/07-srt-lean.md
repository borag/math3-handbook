---
title: Lean ile sıralama
source: content/D12-algorithms/02-sorting-selection/07-srt-lean.md
source_hash: "a32a77b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de sıralı listeler {#sec:srt-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Lean kütüphanesinde listeler için eklemeli sıralama ve birleştirmeli sıralama ile bunların doğru olduğunu gösteren ispatlar vardır. Bir sıralama, sonucu sıralı olduğunda ve girdisinin bir permütasyonu olduğunda doğrudur. Lean bu iki parçayı da ifade eder. `l₁.Perm l₂` bağıntısı, `l₁` listesinin `l₂` listesinin bir permütasyonu olduğunu söyler. `l.Pairwise (· ≤ ·)` bağıntısı, `l` listesinin her elemanının kendinden sonraki her elemandan küçük ya da ona eşit olduğunu söyler. `l.SortedLE` aynı şeyi birleştirmeli sıralama için söyler.

```lean
#eval [5, 2, 4, 6, 1, 3].insertionSort (· ≤ ·)   -- [1, 2, 3, 4, 5, 6]
#eval [5, 2, 4, 6, 1, 3].mergeSort               -- [1, 2, 3, 4, 5, 6]

example (l : List ℕ) : (l.insertionSort (· ≤ ·)).Perm l :=
  List.perm_insertionSort _ l

example (l : List ℕ) : (l.insertionSort (· ≤ ·)).Pairwise (· ≤ ·) :=
  List.pairwise_insertionSort _ l

example (l : List ℕ) : l.mergeSort.Perm l :=
  List.mergeSort_perm l _

example (l : List ℕ) : l.mergeSort.SortedLE :=
  List.sortedLE_mergeSort
```

`List.perm_insertionSort`, `List.pairwise_insertionSort`, `List.mergeSort_perm` ve `List.sortedLE_mergeSort` adları kütüphane teoremleridir. Bunlar, D1'deki @prop:asy-insertion-correct ve @thm:merge-sort-correct sonuçlarını doğal sayı listeleri için ispatlar. `List.mergeSort` fonksiyonu sıralama bağıntısını bir Boole fonksiyonu olarak alır ve varsayılan olarak `≤` kullanır. `List.pair_sublist_mergeSort` kütüphane teoremi, fonksiyonun kararlı olduğunu söyler: girdide `a`, `b`'den önce geliyorsa ve `a ≤ b` ise, sonuçta da `a`, `b`'den önce gelir.

## İnversiyonlar

Kütüphane karşılaştırma sayısı hakkında bir şey söylemez. @def:srt-inversion içindeki inversiyon sayısını biz tanımlayabilir ve onun hakkında ilk bir olguyu kendimiz ispatlayabiliriz:

```lean
def inversions : List ℕ → ℕ
  | [] => 0
  | x :: xs => (xs.filter (· < x)).length + inversions xs

#eval inversions [5, 2, 4, 6, 1, 3]   -- 9

theorem inversions_eq_zero (l : List ℕ) (h : l.Pairwise (· ≤ ·)) :
    inversions l = 0 := by
  induction l with
  | nil => rfl
  | cons x xs ih =>
    rw [List.pairwise_cons] at h
    have hf : xs.filter (· < x) = [] := by
      rw [List.filter_eq_nil_iff]
      intro y hy
      have := h.1 y hy
      simp only [decide_eq_true_eq, not_lt]
      exact this
    simp [inversions, hf, ih h.2]

#eval ((List.range 4).permutations.map inversions).sum   -- 72
```

Tanım, listenin başı `x` için kendinden sonra gelen ve `x`'ten küçük olan elemanları sayar ve kuyruk için bulunan sayıyı ekler. Teorem, sıralı bir listede inversiyon olmadığını söyler. Adımda `List.pairwise_cons`, varsayımı iki olguya ayırır: `x` kendinden sonraki her elemandan küçük ya da ona eşittir ve kuyruk sıralıdır. Bu yüzden `x`'ten küçük sonraki eleman yoktur ve süzgeç boş listeyi verir. Son satır, $0, 1, 2, 3$ sayılarının $4! = 24$ permütasyonundaki inversiyonları toplar. 72 toplamı $24 \cdot 4 \cdot 3/4$ değeridir; @prop:srt-insertion-inversions ve onun ortalaması da bunu öngörür. Bu satır tek bir $n$ için yapılmış bir hesaptır, bir ispat değildir.

## Karar ağaçları

@sec:srt-lower-bound içindeki alt sınır, ağaçlarla ilgili tek bir olguya dayanır: yüksekliği $h$ olan bir ikili ağacın en çok $2^h$ yaprağı vardır. İkili ağaçları tümevarımsal bir tip olarak tanımlarız ve bu olguyu ispatlarız. $n$ anahtar için bir sıralama yöntemi, en az $n!$ yaprağı olan bir ağaç verir, bu yüzden ağacın yüksekliği en az $\log_2 n!$ olur:

```lean
inductive DTree
  | leaf : DTree
  | node : DTree → DTree → DTree

namespace DTree

def leaves : DTree → ℕ
  | leaf => 1
  | node l r => l.leaves + r.leaves

def height : DTree → ℕ
  | leaf => 0
  | node l r => max l.height r.height + 1

theorem leaves_le (t : DTree) : t.leaves ≤ 2 ^ t.height := by
  induction t with
  | leaf => simp [leaves, height]
  | node l r ihl ihr =>
    have hl : 2 ^ l.height ≤ 2 ^ max l.height r.height :=
      Nat.pow_le_pow_right (by norm_num) (le_max_left _ _)
    have hr : 2 ^ r.height ≤ 2 ^ max l.height r.height :=
      Nat.pow_le_pow_right (by norm_num) (le_max_right _ _)
    simp only [leaves, height, pow_succ]
    omega

theorem factorial_le (t : DTree) (n : ℕ) (h : n.factorial ≤ t.leaves) :
    n.factorial ≤ 2 ^ t.height :=
  h.trans t.leaves_le

end DTree

example : ¬ (Nat.factorial 5 ≤ 2 ^ 6) := by decide

#eval (List.range 13).map fun n => Nat.clog 2 n.factorial
-- [0, 0, 1, 3, 5, 7, 10, 13, 16, 19, 22, 26, 29]
```

`leaves_le` adımında iki alt ağacın en çok $2^{h_l}$ ve $2^{h_r}$ yaprağı vardır ve her iki kuvvet de $2^{\max(h_l, h_r)}$ değerinden küçük ya da ona eşittir. Sonra `omega` taktiği iki sınırı toplar. `example`, 6 karşılaştırmanın 5 anahtarı sıralayamayacağını kontrol eder, çünkü $5! = 120 > 64$. `Nat.clog 2 m`, $\lceil \log_2 m \rceil$ değeridir ve son satır, $n \le 12$ için @sec:srt-lower-bound içindeki $\lceil \log_2 n! \rceil$ alt sınırlarını verir.

`DTree` tipinin içinde anahtar ve karşılaştırma yoktur. @thm:comparison-lower-bound sonucunu Lean'de ispatlamak için bir karşılaştırma yöntemini, düğümleri konum ikililerini tutan bir ağaç olarak tanımlamamız ve yapraklarının farklı permütasyonlar için farklı cevaplar vermesi gerektiğini ispatlamamız gerekir. Kütüphane bu bölümdeki karşılaştırma sayısı sınırlarını ifade etmez, bu yüzden bunların Lean ispatı yeni bir iş olur. Yukarıdaki `inversions` fonksiyonu ve `DTree` tipi de yenidir ve kütüphanede yoktur.
