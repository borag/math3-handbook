---
title: Yüklem olarak kümeler
source: content/F4-formal-mathematics/08-sets-functions-quotients/01-sfq-sets.md
source_hash: "f20072aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Bölüm 4 bir kümeyi nesnelerin bir topluluğu olarak ele aldı ve eleman bağıntısını temel kavram saydı. Lean'de ayrı bir küme kavramı yoktur. Doğal sayılardan oluşan bir küme, doğal sayıların bir özelliğidir: elemanlar için sağlanır, diğerleri için sağlanmaz. Bu kısım Mathlib'in kümeleri bu fikir üzerine nasıl kurduğunu ve F1'in özdeşliklerinin nasıl kısa ispatlara dönüştüğünü gösteriyor.

## Küme, bir tip üzerinde bir yüklemdir

Bu kitabın sabitlediği sürümde Mathlib, `Set`'i tek alanlı bir yapı olarak tanımlar:

```lean
#print Set
```

```text
structure Set.{u} (α : Type u) : Type u
number of parameters: 1
fields:
  Set.Mem : α → Prop
constructor:
  Set.ofPred.{u} {α : Type u} (Mem : α → Prop) : Set α
```

::: definition def:sfq-set-as-predicate (Yüklem olarak küme) {lean="none: the structure Set of Mathlib, printed above"}
Bir `α` tipi için `α` üzerinde **yüklem olarak küme** (set as a predicate), bir `s : Set α` terimidir. Bu terim bir `s.Mem : α → Prop` yüklemi taşır ve `x ∈ s`, `s.Mem x` demektir. `{x | p x}` küme oluşturucu terimi `Set.ofPred p` terimidir.
:::

Her küme tek bir tipin içinde yaşar. Çift sayılar kümesi `Set ℕ` tipinde bir terimdir ve bütün elemanları doğal sayıdır. F1'dekinin aksine, hem 1 sayısını hem de $\{1\}$ kümesini içeren bir küme yoktur, çünkü `1 : ℕ` ile `{1} : Set ℕ` terimlerinin tipleri farklıdır. F3, matematiği kümeler üzerine başka türlü kurar: eleman bağıntısı tek temel kavramdır.

Bu bölümün başındaki @fig:sfq-opening bir kümeyi üç biçimde çiziyor: tipin bir bölgesi olarak, bir yüklem olarak ve kendi başına bir tip olarak (Kısım 8.5).

Mathlib'in eski sürümleri ve Lean üzerine yazılmış birçok metin, `Set α`'yı doğrudan `α → Prop` fonksiyon tipi olarak tanımlar. O zaman bir küme bir elemana uygulanabilir ve `s x`, `x ∈ s` ile aynıdır. Sabitlenmiş sürümde `s x` bir hatadır:

```text
error: Function expected at
  s
but this term has type
  Set α

Note: Expected a function because this term is being applied to the argument
  x
```

`s x` yerine `x ∈ s` yazın. Fikir iki sürümde de aynıdır: küme bir yüklemdir ve bir küme vermek, elemanlarının özelliğini vermektir.

## Üyelik ve küme oluşturucu gösterimi

`{x | p x}` kümesine üyelik, tanım gereği `p x` ifadesidir. Dolayısıyla `p x` ispatı, üyelik ispatıdır:

```lean
example : (4 : ℕ) ∈ {x : ℕ | Even x} := ⟨2, rfl⟩
example : (4 : ℕ) ∈ {x : ℕ | Even x} := by decide
example (p : ℕ → Prop) (x : ℕ) : (x ∈ {y | p y}) = p x := rfl
```

İlk ispat, `Even 4` ifadesinin `∃ r, 4 = r + r` olarak tanımını kullanır. Küme oluşturucu bir kümeye üyeliği özelliğe çeviren lemma `Set.mem_ofPred_eq` lemmasıdır. Eski adı `Set.mem_setOf_eq` sabitlenmiş sürümde hâlâ çalışır, ama kullanımdan kalktığını söyleyen bir uyarı verir:

```text
warning: `Set.mem_setOf_eq` has been deprecated: Use `Set.mem_ofPred_eq` instead
```

Bu, Kısım 6.6'daki durumdur: Mathlib'in başka bir sürümünü kullanan bir araç ya da kitap, sabitlenmiş sürümden farklı bir ad verebilir. Burada uyarı yeni lemmayı adıyla söyler.

## Kapsama, birleşim, kesişim

F1'deki işlemler, elemanlarının mantığıyla tanımlanır. Aşağıdaki her satır `Iff.rfl` ile ispatlanır, yani her biri tanım gereği geçerlidir:

```lean
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∪ t ↔ x ∈ s ∨ x ∈ t := Iff.rfl
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∩ t ↔ x ∈ s ∧ x ∈ t := Iff.rfl
example (α : Type) (s : Set α) (x : α) : x ∈ sᶜ ↔ x ∉ s := Iff.rfl
example (α : Type) (s t : Set α) : s ⊆ t ↔ ∀ x, x ∈ s → x ∈ t := Iff.rfl
```

`sᶜ` tümleyeni, `α` tipinin içinde alınır. F1'de bir tümleyen için bir evrensel küme gerekir. Burada evrensel küme tipin kendisidir. Tipin tamamı `Set.univ : Set α` terimidir ve boş küme `∅`'dir.

`s ⊆ t` ifadesini ispatlamak için bir eleman ve onun `s` içinde olduğunun bir ispatı alınır:

```lean
example (α : Type) (s t : Set α) : s ∩ t ⊆ s ∪ t := by
  intro x hx
  exact Or.inl hx.1
```

`hx : x ∈ s ∩ t` ispatı bir tümel evetleme ispatıdır, dolayısıyla `hx.1 : x ∈ s`. Sonra `Or.inl`, `x ∈ s ∨ x ∈ t` tikel evetlemesinin sol tarafını verir.

## Genişleme ve F1'in özdeşlikleri

İki küme, aynı elemanlara sahip olduklarında eşittir. Lean'de bu, `Set.ext` lemmasıdır:

```lean
#check @Set.ext
```

```text
@Set.ext : ∀ {α : Type u_1} {a b : Set α}, (∀ (x : α), x ∈ a ↔ x ∈ b) → a = b
```

`ext x` taktiği bu lemmayı uygular ve `x`'i tanıtır. O zaman hedef tek bir eleman hakkında bir denklik olur ve Bölüm 3'ün mantığı onu ispatlar. İşte F1'deki dağılma yasası (@prop:distributive-sets), önce elle ispatlanmış hâliyle:

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  constructor
  · rintro ⟨hs, ht | hu⟩
    · exact Or.inl ⟨hs, ht⟩
    · exact Or.inr ⟨hs, hu⟩
  · rintro (⟨hs, ht⟩ | ⟨hs, hu⟩)
    · exact ⟨hs, Or.inl ht⟩
    · exact ⟨hs, Or.inr hu⟩
```

`rintro` kalıpları ispatları parçalarına ayırır: `⟨hs, ht | hu⟩` önce bir tümel evetlemeyi, sonra bir tikel evetlemeyi iki duruma ayırır. İspat, F1'in ispatını satır satır izler. Mantık sıradan olduğunda Bölüm 7'nin taktikleri işi yapar:

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : (s ∪ t)ᶜ = sᶜ ∩ tᶜ := by
  ext x
  simp
```

İlk `simp only` üyelikleri `∧` ve `∨` ifadelerine çevirir ve `tauto`, geriye kalan önermeler mantığı önermesini ispatlar. De Morgan yasası için yalnızca `simp` yeter. Mathlib'de bu yasaların her biri bir lemma olarak vardır, örneğin `Set.inter_union_distrib_left` ve `Set.compl_union`. Bölüm 6 onları nasıl bulacağınızı gösterir.

`Set.ext` neden geçerlidir? Bir küme tek alanlı bir yapıdır, dolayısıyla iki küme, yüklemleri eşit olduğunda eşittir. İki yüklem her `x` için eşit olduklarında eşittir ve `x` için iki önerme denk olduklarında eşittir. Bu iki adım, fonksiyonların ve önermelerin genişlemesidir ve Kısım 8.7'nin konusudur. Lean, `Set.ext` ispatının iki aksiyom kullandığını bulur:

```lean
#print axioms Set.ext
```

```text
'Set.ext' depends on axioms: [propext, Quot.sound]
```

::: check chk:sfq-sets
1. `{x : ℕ | x < 5}` ifadesinin tipi nedir ve `3 ∈ {x : ℕ | x < 5}` önermesi tanım gereği nedir?
2. Lean'de hem `1` hem de `{1}` içeren bir küme neden yoktur?
3. `s t : Set α` olmak üzere `s = t` hedefinde `ext x` uygulandıktan sonra yeni hedef nedir?
:::
