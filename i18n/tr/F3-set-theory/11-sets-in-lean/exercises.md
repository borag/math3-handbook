---
title: Alıştırmalar
source: content/F3-set-theory/11-sets-in-lean/exercises.md
source_hash: "6caedf8c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her alıştırma, doldurulacak yerlerde `sorry` bulunan bir Lean parçasıdır. Çözümler, en üstte `open Cardinal Ordinal` ile Lean 4 ve Mathlib'de derlenir.

::: exercise exr:stl-read {level=1 lean=true compute=true}
Her Lean önermesini sözcüklerle ifade edin ve bu önermenin bu cildin hangi teoremi olduğunu söyleyin.

```lean
example (α : Type) (A B : Set α) : A ∩ B ⊆ A := Set.inter_subset_left
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : ∀ c : Cardinal, c < 2 ^ c := cantor
```
:::

::: lean exr:stl-read
:::

::: exercise exr:stl-names {level=1 lean=true compute=true}
Her sonucun Mathlib'deki adını bulun ve her `sorry` yerine onu yazın. Bölüm 3, 6 ve 8'in Lean kısımlarını ya da F1, Bölüm 12'deki gibi Mathlib'de bir arama kullanın.

```lean
example (c : Cardinal) : c < 2 ^ c := sorry
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := sorry
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := sorry
example : ¬ Small.{0} Ordinal.{0} := sorry
```
:::

::: lean exr:stl-names
:::

::: exercise exr:stl-set-ops {level=1 lean=true compute=true}
$\mathbb{N}$ içindeki $3$'ün katlarının `threes` kümesini küme oluşturucu gösterimiyle tanımlayın. Sonra üç önermeyi ispatlayın. Burada `evens'`, çift sayıların kümesidir.

```lean
def threes : Set ℕ := sorry
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := sorry
example : 4 ∉ evens' ∩ threes := sorry
example : 3 ∈ evens' ∪ threes := sorry
```
:::

::: lean exr:stl-set-ops
:::

::: exercise exr:stl-card-bool {level=1 lean=true compute=true}
`Bool` tipinin kardinalinin $2$ olduğunu ve `Fin 2` ile `Bool` tiplerinin aynı kardinale sahip olduğunu ispatlayın. İkincisi için Mathlib'de bir denklik bulun.

```lean
example : #Bool = 2 := sorry
example : #(Fin 2) = #Bool := sorry
```
:::

::: lean exr:stl-card-bool
:::

::: exercise exr:stl-set-ext {level=2 lean=true compute=true}
Dağılma özelliğini ve De Morgan kurallarından birini `ext` ve `simp` ile ispatlayın. `simp` saf mantıkta bir hedef bırakırsa `tauto` onu kapatır.

```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  sorry
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  sorry
```
:::

::: lean exr:stl-set-ext
:::

::: exercise exr:stl-set-diff {level=2 lean=true compute=true}
Kümelerin farkı hakkında iki olguyu ispatlayın: birincisini bir terimle, ikincisini `ext` ile.

```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := sorry
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  sorry
```
:::

::: lean exr:stl-set-diff
:::

::: exercise exr:stl-card-fin {level=2 lean=true compute=true}
`Fin n` tipinin bir kardinal olarak $n$ elemanı olduğunu ispatlayın ve `Fin 3 × Fin 4` tipinin kardinalini hesaplayın.

```lean
example (n : ℕ) : #(Fin n) = n := sorry
example : #(Fin 3 × Fin 4) = 12 := sorry
```
:::

::: lean exr:stl-card-fin
:::

::: exercise exr:stl-aleph0 {level=2 lean=true compute=true}
Mathlib ile $\aleph_0 + \aleph_0 = \aleph_0$ ve $\aleph_0 \cdot \aleph_0 = \aleph_0$ eşitliklerini ispatlayın. İkincisi için iki ispat verin: biri $\aleph_0$ hakkında bir lemma ile, biri de @thm:stl-milestone teoreminin madde 1'i ile.

```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
```
:::

::: lean exr:stl-aleph0
:::

::: exercise exr:stl-card-set-nat {level=2 lean=true compute=true}
$\#\mathcal{P}(\mathbb{N}) = 2^{\aleph_0}$ olduğunu ve $\mathbb{N}$'nin kendi kuvvet kümesinden küçük olduğunu ispatlayın.

```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := sorry
example : #ℕ < #(Set ℕ) := sorry
```
:::

::: lean exr:stl-card-set-nat
:::

::: exercise exr:stl-continuum-omega-omega {level=3 lean=true compute=true}
$2^{\aleph_0} \ne \aleph_{\omega + \omega}$ olduğunu ispatlayın. Önce $\aleph_{\omega + \omega}$ kardinalinin kofinalitesini hesaplayın, sonra `continuum_ne_aleph_omega` ispatını izleyin. `Ordinal.cof_add` lemması işinize yarayabilir.

```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  sorry
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  sorry
```
:::

::: lean exr:stl-continuum-omega-omega
:::

::: exercise exr:stl-omega-transitive {level=3 lean=true compute=true}
`ZFSet.omega` kümesinin geçişken olduğunu ispatlayın. Mathlib bunu, `n` indisindeki elemanı `PSet.ofNat n` olan `PSet.omega` ön kümesinin sınıfı olarak tanımlar ve `PSet.ofNat (n + 1) = insert (PSet.ofNat n) (PSet.ofNat n)` olur. Önce lemmayı `n` üzerinde tümevarımla ispatlayın.

```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  sorry
example : ZFSet.omega.IsTransitive := by
  sorry
```
:::

::: lean exr:stl-omega-transitive
:::

::: exercise exr:stl-not-small {level=3 lean=true compute=true}
`Ordinal.{0}` tipinin küçük olmadığını, sonra da `Type 0` içindeki hiçbir tipin ona denk olmadığını ispatlayın. İkinci önermenin neden Bölüm 3'teki Burali-Forti paradoksu olduğunu açıklayın.

```lean
example : ¬ Small.{0} Ordinal.{0} := sorry
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  sorry
```
:::

::: lean exr:stl-not-small
:::

::: exercise exr:stl-pset-equal {level=3 lean=true compute=true}
`PSet.mk Bool (fun _ => ∅)` ön kümesinin iki çocuğu vardır. Bunun, genişleme ile, $\{\emptyset\}$ `ZFSet` kümesini verdiğini ispatlayın.

```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  sorry
```
:::

::: lean exr:stl-pset-equal
:::

::: exercise exr:stl-axioms {level=4 source=mathlib2020 lean=true compute=true}
Mathlib makalesindeki Lean ve mantığı anlatan kısmı okuyun. Sonra aşağıdaki teoreme ve bu cildin Lean kısımlarından seçtiğiniz iki teoreme `#print axioms` uygulayın. Hangileri `Classical.choice` kullanıyor? Kullanan birinde, ispatın onu nerede kullandığını bulun.

```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```
:::

::: lean exr:stl-axioms
:::

::: exercise exr:stl-ch-formal {level=4 source=han2020 lean=true compute=true}
`Cardinal.{0}` için süreklilik hipotezi bir Lean önermesidir. Onu bir tanım olarak yazın ve ikinci satırı kontrol edin. Sonra Han ve van Doorn'un süreklilik hipotezinin bağımsızlığının biçimsel ispatı hakkındaki makalesini okuyun. Bu sonucun neden birinci mertebeden mantıkta bir teori olarak ZFC hakkında olduğunu ve aşağıdaki `CH` önermesi hakkında olmadığını açıklayın.

```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```
:::

::: lean exr:stl-ch-formal
:::
