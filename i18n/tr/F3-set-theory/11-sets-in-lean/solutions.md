---
title: Çözümler
source: content/F3-set-theory/11-sets-in-lean/solutions.md
source_hash: "77879aa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stl-types-sets
1. Tipi `Set ℕ`'dir ve `6 ∈ {n | n % 3 = 0}`, tanım gereğince `6 % 3 = 0` önermesidir.
2. `A : Set α` kümesi `α` tipinin içinde yaşar, bu yüzden tümleyeni, `α` tipinin `A` içinde olmayan terimlerinin kümesidir. ZFC'de bir kümenin çevresinde sabit bir tip yoktur ve bir kümenin tümleyeni bir öz sınıf olurdu.
3. Hayır. `evens : Set ℕ` kümesinin elemanları doğal sayılardır ve `evens` bir doğal sayı değildir, bu yüzden `evens ∈ evens` tip kontrolünden geçmez.
:::

::: answer chk:stl-cardinal
1. `Type 3` içinde, @prop:stl-cardinal-quotient gereğince.
2. `#ℕ`, `Cardinal.{0}` içindedir ve `#(ULift.{1} ℕ)`, `Cardinal.{1}` içindedir. Lean yalnızca aynı tipteki terimleri karşılaştırır. Önce sol tarafı yükseltmelisiniz: `Cardinal.lift.{1} #ℕ = #(ULift.{1} ℕ)`.
3. Tiplerin karşılaştırılabilirliği olan `Function.Embedding.total` ve dolayısıyla kardinaller üzerindeki sıralamanın tamlığı.
:::

::: answer chk:stl-ordinal
1. $5$ ordinali: `Fin 5` üzerindeki sıralama, beş elemanlı sonlu bir doğrusal sıralamadır.
2. `α` tipinin `Type 0` içindeki bir tipe denk olması.
3. `Ordinal.univ.{0, 1}`, `Type 2` içinde yaşayan `Ordinal.{1}` tipinin bir terimidir. `Ordinal.{0}` ise `Type 1` içinde yaşar.
:::

::: answer chk:stl-choice
1. `Classical.choice` aksiyomundan gelen `h.some` kullanır ve Lean bu aksiyomdan bir değer hesaplayamaz.
2. `propext`, `Classical.choice` ve `Quot.sound`.
3. Hayır. `decide` bir karar yöntemini çalıştırır ve `#print axioms` böyle bir ispat için hiçbir aksiyom göstermez.
:::

::: answer chk:stl-zfset
1. Örneğin `A false = ∅` ve `A true = {∅}` olan `PSet.mk Bool A` ile `B 0 = ∅`, `B 1 = {∅}` ve `B 2 = ∅` olan `PSet.mk (Fin 3) B`. İkinci ağaç $\emptyset$ çocuğunu tekrarlar ve ikisi de $\{\emptyset, \{\emptyset\}\}$ verir.
2. Aynı elemanlara sahip iki ön küme, örneğin indis tipleri bakımından, ağaç olarak farklı olabilir. ZFC genişleme aksiyomunu ister, bu yüzden `ZFSet` onları özdeş sayar.
3. Temel aksiyomu (@def:zfc-foundation): boş olmayan her kümenin, kendisiyle ayrık bir elemanı vardır.
:::

::: answer chk:stl-milestone
1. `False`, `h : 2 ^ ℵ₀ = ℵ_ ω` varsayımıyla.
2. `cof_aleph_omega` lemması değişirdi. $\aleph_{\omega_1}$ kardinalinin kofinalitesi $\aleph_1$'dir, bu yüzden ispat $\aleph_0 < \aleph_1$ sonucunu verirdi ve bu bir çelişki değildir. Bir ispat başka bilgiye ihtiyaç duyar ve @cor:cof-continuum-not-aleph-omega bunu vermez.
3. `cof_omega` lemması, $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ eşitliğini yalnızca limit olan bir $\alpha$ için söyler. Ardıl olan bir $\alpha$ için $\omega_\alpha$ düzenlidir.
:::

::: answer chk:stl-comparison
1. `Type 1` içinde yaşayan `Ordinal.{0}` tipi.
2. `3 : ℕ` ve `π : ℝ` terimdir, küme değildir. `∈` işareti, sağında elemanları sol tarafın tipinde olan bir küme ister. `ℝ` için elemanlık örneği yoktur.
3. `Cardinal.{0}` tipinin kardinali, `Cardinal.{1}` tipinin bir kardinali olarak, sayılamaz, düzenli ve bir güçlü limittir.
:::

## Alıştırmalar

::: solution exr:stl-read
1. Aynı tipteki her $A$ ve $B$ kümesi için $A \cap B \subseteq A$. Bu, kesişimin tanımından gelen bir F1 olgusudur.
2. $\mathbb{N}$ kümesinin kuvvet kümesinin kardinali $2^{\aleph_0}$'dır. İspat önce $\#\mathcal{P}(\mathbb{N})$ ifadesini $2^{\#\mathbb{N}}$ olarak, sonra $\#\mathbb{N}$ ifadesini $\aleph_0$ olarak yeniden yazar. Bu, @prop:crd-continuum önermesinin bir kısmıdır.
3. Her $c$ kardinali $2^c$ kardinalinden küçüktür: Cantor teoremi.
:::

::: solution exr:stl-names
```lean
example (c : Cardinal) : c < 2 ^ c := cantor c
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := Function.Embedding.schroeder_bernstein hf hg
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

Bunlar sırasıyla Cantor teoremi, Schröder-Bernstein teoremi, @thm:crd-hessenberg ve @prop:stl-not-small biçimindeki Burali-Forti paradoksudur.
:::

::: solution exr:stl-set-ops
```lean
def threes : Set ℕ := {n | n % 3 = 0}
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := ⟨rfl, rfl⟩
example : 4 ∉ evens' ∩ threes := fun h => absurd (show 4 % 3 = 0 from h.2) (by decide)
example : 3 ∈ evens' ∪ threes := Or.inr rfl
```

Bir kesişimin elemanı bir ispat ikilisidir, bu yüzden `⟨rfl, rfl⟩`, `6 % 2 = 0` ve `6 % 3 = 0` önermelerini ispatlar. İkincisinde `h.2`, `4 % 3 = 0` önermesini ispatlardı ve `decide` bunu çürütür. Bir birleşimin elemanı, iki taraftan birinin ispatıdır. `Or.inr` sağ tarafı alır.
:::

::: solution exr:stl-card-bool
```lean
example : #Bool = 2 := by simp
example : #(Fin 2) = #Bool := mk_congr finTwoEquiv
```

`simp`, sonlu bir tipin kardinalini bilir. `finTwoEquiv`, `Fin 2` ile `Bool` arasındaki denkliktir ve `mk_congr` onu, @prop:stl-cardinal-quotient gereğince, kardinaller arasında bir eşitliğe çevirir.
:::

::: solution exr:stl-set-ext
```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  ext x
  simp
```

`ext x` adımından sonra hedef `x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∨ x ∈ A ∩ C` olur. `simp only` adımı elemanlıkları “ve” ve “veya” ifadelerine çevirir ve `tauto`, geriye kalan mantık yasasını ispatlar. İkincisinde `simp` iki adımı birlikte yapar.
:::

::: solution exr:stl-set-diff
```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := fun _ hx => hx.1
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_sdiff, Set.mem_empty_iff_false, iff_false]
  tauto
```

`x ∈ A \ B` önermesinin ispatı, `x ∈ A` ispatı ile `x ∉ B` ispatından oluşan bir ikilidir, bu yüzden `hx.1` birincisidir. İkincisinde `simp only` adımından sonra hedef `¬ ((x ∈ A ∧ x ∉ B) ∧ x ∈ B)` olur.
:::

::: solution exr:stl-card-fin
```lean
example (n : ℕ) : #(Fin n) = n := by simp
example : #(Fin 3 × Fin 4) = 12 := by simp
```

`simp`, `mk_fin` ve $\#(\alpha \times \beta) = \#\alpha \cdot \#\beta$ kuralını kullanır ve kardinaller arasında $3 \cdot 4 = 12$ hesabını yapar.
:::

::: solution exr:stl-aleph0
```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := aleph0_add_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := aleph0_mul_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := mul_eq_self le_rfl
```

Üçüncü ispatta `mul_eq_self` için $\aleph_0 \le \aleph_0$ gerekir ve `le_rfl` bunu verir.
:::

::: solution exr:stl-card-set-nat
```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : #ℕ < #(Set ℕ) := by rw [mk_set]; exact cantor _
```

`rw [mk_set]` adımından sonra hedef $\#\mathbb{N} < 2^{\#\mathbb{N}}$ olur ve bu Cantor teoremidir.
:::

::: solution exr:stl-continuum-omega-omega
```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega (isSuccLimit_add ω isSuccLimit_omega0),
    cof_add _ omega0_ne_zero, cof_omega0]
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega_add] at key
  exact lt_irrefl _ key
```

$\omega + \omega$ ordinali, `isSuccLimit_add` gereğince bir limittir, bu yüzden $\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf}(\omega + \omega)$. `cof_add` gereğince $\operatorname{cf}(\omega + \omega) = \operatorname{cf} \omega = \aleph_0$. Geri kalanı, $\omega$ yerine $\omega + \omega$ konmuş hâliyle Kısım 11.6'daki ispattır.
:::

::: solution exr:stl-omega-transitive
```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  induction n generalizing z with
  | zero => exact absurd hz (ZFSet.notMem_empty z)
  | succ n ih =>
    have e : ZFSet.mk (PSet.ofNat (n + 1)) =
        insert (ZFSet.mk (PSet.ofNat n)) (ZFSet.mk (PSet.ofNat n)) := rfl
    rw [e, ZFSet.mem_insert_iff] at hz
    rcases hz with rfl | hz
    · exact ⟨⟨n⟩, PSet.Equiv.rfl⟩
    · exact ih z hz

example : ZFSet.omega.IsTransitive := by
  intro y hy z hz
  induction y using Quotient.inductionOn with
  | h x =>
    obtain ⟨⟨n⟩, h⟩ := hy
    rw [ZFSet.mk_eq, ZFSet.sound h] at hz
    exact mem_ofNat_mem_omega n z hz
```

Kâğıt üzerinde: $\omega$ kümesinin elemanları $n$ kümeleridir ve $n + 1 = n \cup \{n\}$ kümesinin elemanları $n$ ile $n$'nin elemanlarıdır. $n$ üzerinde tümevarımla, $n$'nin her elemanı $\omega$'nın bir elemanıdır. Lean'de `PSet.ofNat 0` kümesi, elemanı olmayan boş kümedir. Adımda eleman, ya `n` indisinde `ZFSet.omega` içinde olan `PSet.ofNat n` kümesidir ya da tümevarım hipotezi gereğince onun bir elemanıdır. Teorem için `ZFSet.omega` kümesinin bir `y` elemanı, bir `PSet.ofNat n` kümesine genişleme anlamında eşittir, bu yüzden `y` kümesinin bir `z` elemanı o kümenin bir elemanıdır.
:::

::: solution exr:stl-not-small
```lean
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  rintro ⟨α, ⟨e⟩⟩
  exact not_small_ordinal (Small.mk' e)
```

`Type 0` içindeki bir tiple kurulan denklik, `Small.mk'` gereğince `Ordinal.{0}` tipini küçük yapar ve bu `not_small_ordinal` ile çelişir. Bölüm 3'te çelişki, ordinallerin bir küme oluşturacak olmasıydı. Burada `Type 0` içindeki bütün ordinallerin tipi vardır ama `Type 0` içinde bir tip olamaz. Bu, bir düzey yukarıdaki aynı argümandır (@prop:stl-not-small).
:::

::: solution exr:stl-pset-equal
```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  apply ZFSet.ext
  intro z
  rw [ZFSet.mem_singleton]
  induction z using Quotient.inductionOn with
  | h x =>
    rw [ZFSet.mk_eq, ZFSet.mk_mem_iff]
    constructor
    · rintro ⟨b, h⟩
      exact ZFSet.sound h
    · intro h
      exact ⟨true, ZFSet.exact h⟩
```

Genişleme gereğince, bir `z` kümesinin ancak ve ancak `z = ∅` ise sol tarafın elemanı olduğunu göstermek yeter. `z` kümesini bir `x` ön kümesinin kümesi olarak yazın. O zaman `x`, ön kümenin iki çocuğundan birine genişleme anlamında eşitse ön kümenin elemanıdır ve iki çocuk da `∅` kümesidir. Yani elemanlık, `x` ön kümesinin `∅` kümesine genişleme anlamında eşit olduğunu söyler ve bu `ZFSet.mk x = ∅` önermesidir. `ZFSet.sound` ve `ZFSet.exact` iki biçim arasında geçiş yapar.
:::

::: solution exr:stl-axioms
```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```

Mathlib üzerine yazılan makale, kütüphanenin bağımlı tipli temellere ve klasik matematiğe odaklandığını söyler. Lean'in mantığı bir tip teorisidir ve kütüphane onun üzerine üç aksiyom ekler. `pow_example` için Lean, `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını listeler. Kardinaller üzerine olan teoremlerin çoğu üçünü de gösterir, çünkü kardinaller üzerindeki sıralama seçimi kullanır: tamlığı `Function.Embedding.total` teoreminden gelir (Kısım 11.2). Kısım 11.4'teki `two_ne_three` gibi, doğal sayılar üzerinde `decide` ile ispatlanan bir teorem hiçbir aksiyom kullanmaz.
:::

::: solution exr:stl-ch-formal
```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```

Han ve van Doorn, Lean içinde birinci mertebeden mantığın formüllerini ve ZFC teorisini bu tür formüllerin bir kümesi olarak tanımlar. Süreklilik hipotezi, o dilin bir formülüdür. Teoremleri, ne onun ne de değillemesinin ZFC'den bir biçimsel ispatı olduğunu söyler ve bunu Lean içinde zorlamayla kurulan Boole değerli modellerle gösterirler. Buradaki `CH` önermesi o dilin bir formülü değildir: `Cardinal.{0}` tipi hakkında bir Lean önermesidir. Yani onların teoremi biçimsel ZFC teorisinde ispatlanabilirlik hakkındadır ve tek başına `CH` önermesini Lean'de karara bağlamaz.
:::
