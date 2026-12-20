---
title: Lean'de seçim
source: content/F3-set-theory/11-sets-in-lean/04-stl-choice.md
source_hash: "9672b7dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

ZFC'de seçim, diğerleri arasında bir aksiyomdur (@def:zfc-choice). Lean'de ise Mathlib'in tip teorisine eklediği üç aksiyomdan biridir ve Mathlib'in büyük kısmı onu kullanır.

## Aksiyom

`Classical.choice` aksiyomu, bir tipin boş olmadığının ispatını alır ve tipin bir elemanını döndürür.

```lean
noncomputable example (α : Sort _) (h : Nonempty α) : α := Classical.choice h
example (p : Prop) : p ∨ ¬ p := Classical.em p

noncomputable def pick (s : Set ℕ) (h : s.Nonempty) : ℕ := h.some
example (s : Set ℕ) (h : s.Nonempty) : pick s h ∈ s := h.some_mem
```

`Nonempty α` ispatı, `α` tipinin bir elemanı olduğunu söyler ama bu elemanı belirtmez. Aksiyom yine de birini belirtir ve seçimin içeriği budur. İkinci örnek, üçüncü hâlin olmazlığı ilkesidir. Lean'in çekirdek kütüphanesi bunu Diaconescu'nun argümanıyla seçimden ispatlar, yani Lean'deki klasik mantık seçimden gelir.

Seçim kullanan bir tanım hesaplanamaz ve Lean, ilk örnekte ve `pick` için olduğu gibi, onu `noncomputable` olarak işaretlemenizi ister. `pick` fonksiyonu, boş olmayan bir doğal sayı kümesinin bir elemanını döndürür ve son örnek, değerin kümede olduğunu söyler. Lean `pick` değerini hesaplayamaz ama onun hakkındaki olguları ispatlayabilir.

## Üç aksiyom

`#print axioms` komutu, bir teoremin ispatının çağırdığı bütün lemmalar dâhil, teoremin kullandığı aksiyomları listeler.

```lean
theorem two_ne_three : (2 : ℕ) ≠ 3 := by decide
#print axioms two_ne_three

theorem em_example (p : Prop) : p ∨ ¬ p := Classical.em p
#print axioms em_example
```

`two_ne_three` için Lean, teoremin hiçbir aksiyoma bağlı olmadığını söyler: `decide` cevabı hesaplar. `em_example` için `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını listeler. Bunlar Mathlib'in üç aksiyomudur. Birincisi, denk önermelerin eşit olduğunu söyler. Üçüncüsü, ilişkili elemanların bir bölümde aynı sınıfa sahip olduğunu söyler ve Lean bundan, değerleri eşit olan fonksiyonların eşit olduğunu ispatlar. Kısım 11.2, 11.3 ve 11.5'teki bölümler ona dayanır.

## Zorn lemması

```lean
example {α : Type} (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
#print axioms Function.Embedding.total
```

İlk örnek, küme aileleri için Zorn lemmasıdır (@thm:cho-zorn). Bölüm 7, seçimin, Zorn lemmasının ve iyi sıralama teoreminin ZF üzerinde denk olduğunu ispatladı (@thm:cho-equivalence). Mathlib seçimi kabul eder, bu yüzden diğer ikisini ispatlar ve denkliği ifade etmez. Son satır, Kısım 11.2'deki tiplerin karşılaştırılabilirliğinin üç aksiyomun hepsini kullandığını gösterir.

::: check chk:stl-choice
1. `pick` tanımı neden `noncomputable` olarak işaretlenmelidir?
2. `#print axioms` komutunun Mathlib'in çoğu teoremi için gösterdiği üç aksiyomu söyleyin.
3. Doğal sayılar hakkındaki bir önermenin `decide` ile ispatı seçimi kullanır mı?
:::
