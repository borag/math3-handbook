---
title: Lean'de matroidler
source: content/D12-algorithms/07-greedy/07-grd-lean.md
source_hash: "477b1a6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Mathlib'de aksiyomlar {#sec:grd-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona dayanmaz. Mathlib'de bir `α` tipi üzerinde `Matroid α` yapısı vardır. Bu yapının bir temel kümesi `M.E : Set α` ve bir yüklemi `M.Indep : Set α → Prop` vardır. `M.IsBase B` ifadesi `B`'nin bir taban olduğunu söyler. Temel küme sonsuz olabilir, bu yüzden Mathlib değiştirme aksiyomunu `Set.encard` ile ifade eder. `Set.encard`, bir kümenin büyüklüğünü $\mathbb{N} \cup \{\infty\}$ içinde bir sayı olarak verir. Aşağıdaki listede @def:grd-matroid ve @def:grd-matroid-base tanımlarındaki olgular ifade edilir ve her ispat Mathlib'den tek bir lemmadır.

```lean
example {α : Type*} (M : Matroid α) : M.Indep ∅ :=
  M.empty_indep

example {α : Type*} (M : Matroid α) {I J : Set α} (hJ : M.Indep J) (hIJ : I ⊆ J) :
    M.Indep I :=
  hJ.subset hIJ

example {α : Type*} (M : Matroid α) {I J : Set α} (hI : M.Indep I) (hJ : M.Indep J)
    (h : I.encard < J.encard) : ∃ e ∈ J \ I, M.Indep (insert e I) :=
  hI.exists_insert_of_encard_lt hJ h

example {α : Type*} (M : Matroid α) {I : Set α} (hI : M.Indep I) :
    ∃ B, M.IsBase B ∧ I ⊆ B :=
  hI.exists_isBase_superset

example {α : Type*} (M : Matroid α) {B₁ B₂ : Set α} (h₁ : M.IsBase B₁) (h₂ : M.IsBase B₂) :
    B₁.encard = B₂.encard :=
  h₁.encard_eq_encard_of_isBase h₂
```

İlk üç örnek, @def:grd-matroid tanımındaki üç özelliktir. `Matroid.Indep.exists_insert_of_encard_lt` lemması değiştirme aksiyomudur. Dördüncü örnek, her bağımsız kümenin bir tabanın içinde yer aldığını söyler. Beşincisi, bütün tabanların aynı büyüklükte olduğunu söyler. Mathlib bir matroidi bu üç özellikle tanımlamaz. Sonsuz bir temel küme için bu özellikler yetmez ve `Matroid` ayrıca maksimal bağımsız kümeler hakkında bir aksiyom ister.

## Bağımsız kümelerinden bir matroid

Sonlu bir matroid için üç özellik yeterlidir. `IndepMatroid.ofFinset` fonksiyonu, sonlu kümeler üzerinde bir yüklemden ve üç özelliğin ispatlarından bir matroid kurar. `.matroid` ise sonucu bir `Matroid`'e çevirir. Aşağıdaki listede `Fin n` üzerinde düzgün matroid $U_{k,n}$ kurulur.

```lean
def uniform (k n : ℕ) : IndepMatroid (Fin n) :=
  IndepMatroid.ofFinset Set.univ (fun I => I.card ≤ k)
    (by simp)
    (fun _ _ hJ hIJ => (Finset.card_le_card hIJ).trans hJ)
    (fun I J _ hJ hlt => by
      obtain ⟨e, heJ, heI⟩ := Finset.exists_mem_notMem_of_card_lt_card hlt
      exact ⟨e, heJ, heI, by rw [Finset.card_insert_of_notMem heI]; omega⟩)
    (fun _ _ => Set.subset_univ _)

theorem uniform_indep {k n : ℕ} (I : Finset (Fin n)) : (uniform k n).Indep I ↔ I.card ≤ k :=
  IndepMatroid.ofFinset_indep _ _ _ _ _ _

example : (uniform 2 5).Indep (({1, 3} : Finset (Fin 5)) : Set (Fin 5)) :=
  (uniform_indep _).2 (by decide)

example : ¬ (uniform 2 5).Indep (({0, 1, 3} : Finset (Fin 5)) : Set (Fin 5)) := by
  rw [uniform_indep]; decide

#check (uniform 2 5).matroid
-- (uniform 2 5).matroid : Matroid (Fin 5)
```

Değiştirme aksiyomunun ispatı, @sec:grd-matroids kısmındaki argümandır. $|I| < |J|$ ise `Finset.exists_mem_notMem_of_card_lt_card` lemması bir $e \in J \setminus I$ elemanı verir. O zaman $|I \cup \{e\}| = |I| + 1 \le |J| \le k$ olur ve `omega` sayımı bitirir. $\{1, 3\}$ kümesi, açgözlü algoritmanın $U_{2,5}$ için $3, 9, 1, 7, 5$ ağırlıklarıyla bulduğu tabandır. `uniform` tanımı ve `uniform_indep` teoremi yenidir, çünkü Mathlib'de bu yazıldığı sırada düzgün matroid yoktur.

## Ormanlar ve açgözlü bir çizelge

Mathlib'de bir `SimpleGraph` için ağaçlar ve döngüsüz çizgeler vardır, ama bu yazıldığı sırada çizgesel matroid yoktur. Aşağıdaki ilk örnek, bir ağacın ayrıt sayısını veren D1 sonucudur. `schedule` fonksiyonu @alg:grd-interval-scheduling algoritmasıdır. Aralıkları `List.mergeSort` ile bitiş zamanına göre sıralar ve bir katlama, son bitişte ya da sonra başlayan her aralığı tutar.

```lean
example {V : Type*} [Fintype V] (G : SimpleGraph V) [Fintype G.edgeSet] (h : G.IsTree) :
    G.edgeFinset.card + 1 = Fintype.card V :=
  h.card_edgeFinset

example {V : Type*} : (⊥ : SimpleGraph V).IsAcyclic :=
  SimpleGraph.isAcyclic_bot

def schedule (iv : List (ℕ × ℕ)) : List (ℕ × ℕ) :=
  ((iv.mergeSort (fun a b => a.2 ≤ b.2)).foldl
    (fun acc x => if acc.2 ≤ x.1 then (acc.1 ++ [x], x.2) else acc) ([], 0)).1

#eval schedule [(0, 4), (1, 3), (2, 7), (3, 5), (4, 8), (5, 7), (6, 10), (8, 11), (9, 13),
  (11, 14), (12, 17), (14, 16)]
-- [(1, 3), (3, 5), (5, 7), (8, 11), (11, 14), (14, 16)]
```

`SimpleGraph.IsAcyclic` çizgenin döngüsü olmadığını söyler, bu yüzden ayrıt kümesi çizgesel matroidde bağımsızdır. Boş küme bağımsız olduğu gibi, boş çizge `⊥` da döngüsüzdür. `schedule` fonksiyonu, @fig:grd-opening içindeki on iki aralık için resimdeki altı aralığı döndürür. Fonksiyon yenidir ve bu bir hesaplamadır, ispat değildir. Açgözlü algoritmanın optimalliği, @thm:grd-interval-scheduling, @thm:grd-huffman ve @thm:grd-rado-edmonds burada Lean'de ifade edilmemiştir.
