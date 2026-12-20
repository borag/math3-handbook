---
title: Lean'de seçim
source: content/F3-set-theory/07-axiom-of-choice/07-cho-lean.md
source_hash: "cab4e448"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean, ZF'den farklı bir temeldir ve seçim ona farklı bir yoldan girer. Lean'in mantığında `Classical.choice` aksiyomu vardır. Bu aksiyom, bir tipin boş olmadığını gösteren bir ispatı alır ve tipin bir elemanını verir. Mathlib bu aksiyomu serbestçe kullanır. Bu yüzden Mathlib'de @thm:cho-equivalence içindeki önermelerin her biri bir teoremdir ve denkliğin ifade edilecek bir içeriği kalmaz: Mathlib, seçim olmayan bir teori üzerinde bu denkliği ispatlamaz. Bu kısım, Mathlib'in bu bölümdeki olguları nasıl ifade ettiğini gösterir. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

## Seçim fonksiyonları ve sağ tersler

```lean
example (ι α : Type) (A : ι → Set α) (h : ∀ i, (A i).Nonempty) :
    ∃ f : ι → α, ∀ i, f i ∈ A i :=
  ⟨fun i => (h i).some, fun i => (h i).some_mem⟩

example (α β : Type) (f : α → β) (hf : Function.Surjective f) :
    ∃ g : β → α, ∀ b, f (g b) = b :=
  ⟨Function.surjInv hf, Function.rightInverse_surjInv hf⟩
```

İlk örnek, `ι` ile indislenmiş bir aile için @prop:cho-forms içindeki madde 1'dir. `(h i).some` terimi, `Classical.choice` ile seçilmiş, `A i` kümesinin bir elemanıdır. `(h i).some_mem` ise bu elemanın `A i` içinde olduğunu söyler. İkincisi madde 3'tür: `Function.surjInv`, aynı aksiyomdan kurulan, bir örten fonksiyonun sağ tersi olan fonksiyondur.

## Zorn lemması

```lean
example (α : Type) [PartialOrder α]
    (h : ∀ c : Set α, IsChain (· ≤ ·) c → BddAbove c) :
    ∃ m : α, IsMax m :=
  zorn_le h

example (α : Type) (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
```

İlk örnek @thm:cho-zorn teoremidir. `IsChain (· ≤ ·) c` ifadesi $c$'nin bir zincir olduğunu, `BddAbove c` ifadesi onun bir üst sınırı olduğunu, `IsMax m` ifadesi de $m$'nin maksimal olduğunu söyler. İkincisi, Kısım 7.4 ve 7.5'in kullandığı, küme aileleri için olan biçimdir. $S$'nin elemanlarından oluşan her zincirin $S$ içinde bir üst sınırı varsa $S$'nin bir maksimal elemanı vardır.

## İyi sıralamalar ve karşılaştırılabilirlik

```lean
example (α : Type) : IsWellOrder α WellOrderingRel := inferInstance

example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) :=
  Function.Embedding.total α β
```

`WellOrderingRel`, her tip üzerinde bir iyi sıralamadır, dolayısıyla ilk örnek @thm:cho-well-ordering teoremidir. İkinci örnek @thm:cho-equivalence içindeki madde 4'tür: `α ↪ β`, `α`'dan `β`'ya olan bire bir fonksiyonların tipidir.

## Doğrusal genişlemeler ve sayılabilir birleşimler

```lean
example (α : Type) (r : α → α → Prop) [IsPartialOrder α r] :
    ∃ s : α → α → Prop, IsLinearOrder α s ∧ r ≤ s :=
  extend_partialOrder r

example (α : Type) (A : ℕ → Set α) (h : ∀ n, (A n).Countable) :
    (⋃ n, A n).Countable :=
  Set.countable_iUnion h
```

İlk örnek @thm:cho-szpilrajn teoremidir: `extend_partialOrder`, `r`'yi içeren bir tam sıralama olan `s`'yi verir. Burada `r ≤ s`, `r`'nin her ikilisinin `s`'nin de bir ikilisi olduğunu söyler. İkincisi @prop:cho-countable-union önermesidir. Mathlib bunu tam seçimle ispatlar, bu yüzden ispatın gerek duyduğu daha zayıf aksiyomu göstermez.
