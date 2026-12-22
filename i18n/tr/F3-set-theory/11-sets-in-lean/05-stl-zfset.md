---
title: "ZFSet, Lean'de ZFC'nin bir modeli"
source: content/F3-set-theory/11-sets-in-lean/05-stl-zfset.md
source_hash: "45286f64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'in tipleri ZFC'nin kümeleri değildir. Ama Lean, ZFC'nin kümelerini nesne olarak kurabilir ve Mathlib bunu yapar. Sonuç, elemanları ZFC'nin aksiyomlarını sağlayan `ZFSet` tipidir. Bölüm 1, 2 ve 10'un Lean kısımlarında kullanılan tip budur.

## Ön kümeler

ZFC'nin bir kümesi, yine küme olan elemanlarıyla belirlenir. Böyle bir kümeyi bir ağaç betimler: kök kümedir ve bir düğümün çocukları onun elemanlarıdır. Mathlib bunu tanım olarak alır.

::: definition def:stl-pre-set (Ön küme)
`u` evrenindeki bir **ön küme** (pre-set) `PSet.mk α A` biçimindedir. Burada `α`, `Type u` içinde bir tiptir ve `A : α → PSet` her indis için bir ön küme verir. `A a` ön kümeleri elemanlardır. İki ön küme `PSet.mk α A` ve `PSet.mk β B`, her `A a` bir `B b` ile ve her `B b` bir `A a` ile genişleme anlamında eşit olduğunda genişleme anlamında eşittir ve bu $\approx$ ile yazılır.
:::

::: lean def:stl-pre-set
:::

$\approx$ tanımı ağaçlar üzerinde bir özyinelemedir. Ağaçların aşağı doğru sonsuz bir dalı olmadığı için bu özyineleme iyi temellidir. @fig:stl-pset-tree, ağaç olarak farklı ama genişleme anlamında eşit iki ön kümeyi gösteriyor.

::: figure fig:stl-pset-tree {fig=f3-stl-pset-tree width=0.7}
Çocukları bir tiple indislenen ağaçlar olarak ön kümeler. Solda indis tipi `Bool`'dur ve iki çocuk da boş ön kümedir. Sağda indis tipi `Unit`'tir ve tek çocuk vardır. İkisi genişleme anlamında eşittir, bu yüzden aynı `ZFSet`'i, yani $\{\emptyset\}$'i verirler.
:::

```lean
example : PSet.{0} := PSet.mk PEmpty (fun e => e.elim)
example (α : Type) (A : α → PSet.{0}) : PSet.{0} := PSet.mk α A
example (x : PSet) : PSet.mk x.Type x.Func = x := PSet.eta x
example : PSet.{0} := PSet.omega
```

İlk örnek boş ön kümedir: indis tipi `PEmpty`'nin elemanı yoktur, bu yüzden çocuğu da yoktur. Üçüncü örnek, her ön kümenin kendi indis tipi `x.Type` ve ailesi `x.Func` ile kurulmuş `PSet.mk` olduğunu söyler. `PSet.omega`, doğal sayılarla indislenen $\omega$ ön kümesidir.

## Bölüm kümesi

Bir ön küme henüz ZFC'nin bir kümesi değildir, çünkü aynı elemanlara sahip iki ön küme, @fig:stl-pset-tree içindeki gibi farklı olabilir. `ZFSet` tipi, ön kümelerin $\approx$ ile bölüm kümesidir.

```lean
example (α β : Type) (A : α → PSet.{0}) (B : β → PSet.{0}) :
    PSet.Equiv (PSet.mk α A) (PSet.mk β B) ↔
      (∀ a, ∃ b, PSet.Equiv (A a) (B b)) ∧ (∀ b, ∃ a, PSet.Equiv (A a) (B b)) := Iff.rfl
example : Type 1 := ZFSet.{0}
example (x y : PSet) : ZFSet.mk x = ZFSet.mk y ↔ PSet.Equiv x y := ZFSet.eq

example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = ZFSet.mk (PSet.mk Unit (fun _ => ∅)) :=
  ZFSet.sound ⟨fun _ => ⟨(), PSet.Equiv.rfl⟩, fun _ => ⟨true, PSet.Equiv.rfl⟩⟩
```

`PSet.Equiv`, $\approx$ bağıntısıdır ve ilk örnek onun tanımıdır. `ZFSet.mk` bir ön kümeyi sınıfına gönderir. Son örnek, @fig:stl-pset-tree içindeki resmin Lean'deki hâlidir. İspat, bir taraftaki her çocuk için diğer tarafta aynı değere sahip bir çocuk verir.

## Aksiyomlar teorem olarak

::: theorem thm:stl-zfset-axioms (ZFSet, ZFC'nin bir modelidir)
Ön kümelerin verdiği elemanlık bağıntısıyla birlikte `ZFSet.{u}` tipi, ZFC'nin her aksiyomunu sağlar (@def:zfc-zfc). Mathlib her aksiyomu `ZFSet` hakkında bir teorem olarak ispatlar.
:::

::: proof
Kuruluşları anlatırız. Teoremlerin adlarını aşağıdaki listeler verir. Genişleme aksiyomu geçerlidir, çünkü `ZFSet` genişleme anlamında eşitliğe göre bir bölüm kümesidir. Boş küme, boş ön kümedir. $x$ ve $y$ çifti, iki elemanlı bir tiple indislenir. `PSet.mk α A` kümesinin birleşimi, `A`'nın bir indisi ile onun elemanının bir indisinden oluşan ikililerle indislenir. `PSet.mk α A` kümesinin kuvvet kümesi `Set α` ile indislenir: indislerin her alt kümesi bir ön küme verir. Ayırma, elemanı özelliği sağlayan indisleri tutar. Sonsuzluk, `ZFSet.omega` için geçerlidir. Değiştirme için, bir kümenin bir $f$ fonksiyonu altındaki görüntüsü, kümenin indisleriyle indislenir. Mathlib bunu, ön kümelere taşıyabildiği her $f$ fonksiyonu için ifade eder ve seçimle bu her fonksiyondur. Temel aksiyomu ağaçlar üzerinde tümevarımdan çıkar. Seçim, `Classical.choice`'tan çıkar.
:::

::: lean thm:stl-zfset-axioms
:::

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y := ZFSet.ext h
example (x : ZFSet) : x ∉ (∅ : ZFSet) := ZFSet.notMem_empty x
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b := ZFSet.mem_pair
example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z := ZFSet.mem_sUnion
example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A := ZFSet.mem_powerset
example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y := ZFSet.mem_sep
```

Bunlar, Bölüm 1'deki sırayla genişleme, boş küme, çiftleme, birleşim, kuvvet kümesi ve ayırmadır. Bunlar yine Kısım 1.8'deki listelerdir.

```lean
example : ∅ ∈ ZFSet.omega := ZFSet.omega_zero
example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega := ZFSet.omega_succ h
example (f : ZFSet → ZFSet) [ZFSet.Definable₁ f] (x y : ZFSet) :
    y ∈ ZFSet.image f x ↔ ∃ z ∈ x, f z = y := ZFSet.mem_image
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h
example (x : ZFSet) (h : ∅ ∉ x) : ZFSet.IsFunc x x.sUnion (ZFSet.choice x) :=
  ZFSet.choice_isFunc x h
```

İlk iki örnek `ZFSet.omega`'nın tümevarımsal olduğunu söyler (@def:zfc-inductive) ve bu sonsuzluk aksiyomudur. Üçüncü örnek değiştirmedir. `Definable₁ f` örneği, `f`'nin ön kümeler üzerindeki bir fonksiyondan geldiğini söyler. Dördüncü örnek temel aksiyomudur. Beşincisi seçimdir: $x$'in hiçbir elemanı boş değilse `ZFSet.choice x`, $x$'ten $\bigcup x$'e giden ve her elemandan bir eleman seçen bir fonksiyondur.

## Sınıflar ve ordinaller

```lean
example : ZFClass.{0} = Set ZFSet.{0} := rfl
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example (o : Ordinal) : o.toZFSet.IsOrdinal := ZFSet.isOrdinal_toZFSet o
example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b := Ordinal.toZFSet_mem_toZFSet_iff
```

ZFC'nin bir sınıfı, bir formülle verilen kümeler topluluğudur (@def:zfc-class). Mathlib hepsini alır: `ZFClass`, `Set ZFSet`'tir. Bir `A` sınıfı, `B` içinde olan bir kümenin elemanlarından oluşan sınıf olduğunda `B` sınıfının elemanıdır ve bu `A ᶜ∈ B` ile yazılır. İkinci örnek, bütün kümelerin sınıfının kendisinin elemanı olmadığını söyler. `Ordinal.toZFSet` dönüşümü, Kısım 11.3'teki her ordinali `ZFSet` içindeki von Neumann kümesine gönderir. Son iki örnek, sonucun Bölüm 3 anlamında bir ordinal olduğunu ve ordinallerin sıralamasını elemanlık bağıntısına çevirdiğini söyler. Böylece ordinalin iki tanımı uyuşur.

::: check chk:stl-zfset
1. `ZFSet` olarak $\{\emptyset, \{\emptyset\}\}$ kümesini veren iki ön kümeyi ağaç olarak çizin.
2. `ZFSet` neden ön kümelerin tipinin kendisi değil de bir bölüm kümesidir?
3. `ZFSet.regularity`, ZFC'nin hangi aksiyomunu verir?
:::
