---
title: Tipler ve kümeler
source: content/F3-set-theory/11-sets-in-lean/01-stl-types-sets.md
source_hash: "2988c662"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

ZFC'de her şey bir kümedir ve herhangi iki $x$ ve $y$ kümesi bir $x \in y$ önermesi verir. Lean başka türlü çalışır. Her terimin tek bir tipi vardır ve bir terim hakkındaki önerme, o terimin tipine uymalıdır. `3 : ℕ` doğal sayısı ile `π : ℝ` gerçek sayısı farklı tiplerin terimleridir ve `3 ∈ π` hiçbir şekilde bir önerme değildir. Yani bir tip, ZFC'deki bir küme değildir. Günlük matematikte “doğal sayı” ya da “gerçek sayı” ne ise, tip de ona, yani bir nesne türüne daha yakındır.

## Yüklem olarak kümeler

Lean'in yine de doğal sayı kümelerine, gerçek sayı kümelerine ve benzerlerine ihtiyacı vardır. Mathlib, bir `α` tipi için `Set α` yapısını tek alanlı bir yapı olarak tanımlar: bu alan `α` üzerinde bir yüklemdir, yani `α`'dan önermelerin tipi olan `Prop`'a giden bir fonksiyondur. `Set.ofPred` kurucusu, bir `p` yükleminden bir küme yapar ve `x ∈ A`, `A`'nın yükleminin `x` noktasında verdiği önermedir. @fig:stl-set-as-predicate, çift sayılar kümesini böyle bir fonksiyon olarak gösteriyor.

::: figure fig:stl-set-as-predicate {fig=f3-stl-set-as-predicate width=0.6}
$\mathbb{N}$'nin bir alt kümesi, `Prop`'a giden bir fonksiyon olarak. Çift sayılar kümesi $n$'yi `n % 2 = 0` önermesine gönderir. Renkli gösterilen elemanlar, önermesi doğru olan sayılardır.
:::

```lean
example (p : ℕ → Prop) (n : ℕ) : n ∈ Set.ofPred p ↔ p n := Iff.rfl

def evens : Set ℕ := {n | n % 2 = 0}

example : 4 ∈ evens := show 4 % 2 = 0 from rfl

example : 3 ∉ evens := by simp [evens]
```

İlk satır, `Set.ofPred p` kümesinin elemanlarının `p n` olan `n` sayıları olduğunu söyler. `Iff.rfl` ispatı, Lean'den tanımları açmasını ister. `{n | n % 2 = 0}` küme oluşturma gösterimi, `n`'yi `n % 2 = 0` önermesine gönderen yüklemin `Set.ofPred`'idir. Bu yüzden `4 ∈ evens` önermesi `4 % 2 = 0` önermesidir ve `rfl` bunu hesaplayarak ispatlar. `3 ∉ evens` için `simp` taktiği `evens`'i açar ve `3 % 2`'yi hesaplar.

## İşlemler

Kümeler üzerindeki işlemler, önermeler üzerindeki işlemlerdir ve her noktada ayrı ayrı uygulanır.

```lean
variable {α : Type} (A B C : Set α) (x : α)

example : x ∈ A ∩ B ↔ x ∈ A ∧ x ∈ B := Iff.rfl
example : x ∈ A ∪ B ↔ x ∈ A ∨ x ∈ B := Iff.rfl
example : x ∈ A \ B ↔ x ∈ A ∧ x ∉ B := Iff.rfl
example : x ∈ Aᶜ ↔ x ∉ A := Iff.rfl
example : A ⊆ B ↔ ∀ y, y ∈ A → y ∈ B := Iff.rfl
```

Her ispat `Iff.rfl`'dir: iki taraf tanım gereğince eşittir. Kesişim “ve”dir, birleşim “veya”dır, fark “ve değil”dir ve `Aᶜ` tümleyeni “değil”dir. Tümleyen burada, ZFC'den farklı olarak, anlamlıdır, çünkü `Set α` tipindeki bir küme sabit `α` tipinin içinde yaşar.

## Genişleme ve kuvvet kümesi

```lean
example (h : ∀ y, y ∈ A ↔ y ∈ B) : A = B := Set.ext h
example : A ∈ 𝒫 B ↔ A ⊆ B := Set.mem_powerset_iff A B
example : A ∩ (B ∪ C) = A ∩ B ∪ A ∩ C := Set.inter_union_distrib_left A B C
```

İlk örnek, `Set α` için genişleme aksiyomudur (@def:zfc-extensionality). Lean'de bu bir teoremdir, yani `Set.ext`'tir ve Lean'in iki aksiyomundan çıkar: değerleri eşit olan fonksiyonlar eşittir ve denk önermeler eşittir. `𝒫 B` kuvvet kümesinin tipi `Set (Set α)`'dır. Son örnek bir dağılma özelliğidir ve Mathlib onu bütün tipler için bir kez ispatlar.

## Tipli elemanlık

```lean
example : evens ∈ ({evens, Set.univ} : Set (Set ℕ)) := Or.inl rfl
example (s : Set ℕ) : s ∈ (Set.univ : Set (Set ℕ)) := trivial
```

Doğal sayı kümelerinin kümesinin tipi `Set (Set ℕ)`'dır ve elemanları doğal sayı kümeleridir. Tipler düzeyleri birbirinden ayrı tutar. `Set ℕ` tipindeki bir küme sayıları içerir, hiçbir zaman bir sayı kümesini içermez. Bu yüzden “$3 \in 3$ mü?” gibi bir soru ortaya çıkamaz. F1, Bölüm 12 `Set α` hakkındaki olguları `intro`, `exact` ve `ext` ile ispatlamıştı. Bu kısım o kümelerin ne olduğunu açıklıyor. Bunun bedeli şudur: her `α` tipi için `Set.univ : Set α` evrensel kümesi vardır, oysa ZFC'de evrensel küme yoktur (@thm:zfc-no-universal-set). Bu iki olgu çelişmez: `Set.univ` yalnızca `α` tipinin terimlerini içerir.

::: check chk:stl-types-sets
1. `{n | n % 3 = 0}` ifadesinin tipi nedir ve `6 ∈ {n | n % 3 = 0}` önermesi tanım gereğince hangi önermedir?
2. Lean bir kümenin `Aᶜ` tümleyenini neden oluşturabiliyor, ZFC'de ise bir kümenin tümleyeni neden yok?
3. Lean'de `evens ∈ evens` yazabilir misiniz? Nedenini söyleyin.
:::
