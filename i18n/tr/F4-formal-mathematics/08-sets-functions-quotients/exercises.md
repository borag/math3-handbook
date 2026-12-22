---
title: Alıştırmalar
source: content/F4-formal-mathematics/08-sets-functions-quotients/exercises.md
source_hash: "217af249"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sfq-membership {level=1 lean=true}
Her önermeyi iki kez ispatlayın: bir kez bir terimle ya da `intro` ile, bir kez de işe yaradıkları yerde `decide` ya da `simp` ile.

```text
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := sorry
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := sorry
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := sorry
```
:::

::: exercise exr:sfq-set-identities {level=1 lean=true}
`s t : Set α` kümeleri için `s ∩ (s ∪ t) = s` eşitliğini `simp` kullanmadan, `ext` ve `rintro` ile ispatlayın. Sonra `(s ∩ t)ᶜ = sᶜ ∪ tᶜ` ve `s \ t = s ∩ tᶜ` eşitliklerini istediğiniz yolla ispatlayın.
:::

::: exercise exr:sfq-finset-eval {level=1 lean=true}
Her satırın ne yazdıracağını tahmin edin. Sonra çalıştırın ve karşılaştırın.

```text
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```
:::

::: exercise exr:sfq-image-laws {level=2 lean=true}
@thm:sfq-image-preimage teoreminin 5. maddesini, yani `f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂` önermesini ispatlayın. Sonra `f '' s ⊆ t ↔ s ⊆ f ⁻¹' t` önermesini ispatlayın ve Mathlib'deki adını bulun.
:::

::: exercise exr:sfq-interval-images {level=2 lean=true}
`(fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2` eşitliğini ispatlayın. Sonra `(fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1` eşitliğini ispatlayın. İkincisinde `y` için girdi `Real.sqrt y` olur ve `Real.sq_sqrt`, `Real.sqrt_nonneg` ile `Real.sqrt_le_one` lemmalarına ihtiyacınız vardır.
:::

::: exercise exr:sfq-comp-injective {level=2 lean=true}
F1'deki @prop:comp-surjective önermesini Lean'de ispatlayın: örten fonksiyonların bileşkesi örtendir. Sonra `g ∘ f` birebir olduğunda `f`'nin birebir olduğunu ispatlayın ve `g ∘ f`'nin birebir, `g`'nin ise birebir olmadığı bir örneği sözle verin.
:::

::: exercise exr:sfq-bool-equiv {level=2 lean=true}
`false` değerini `0`'a, `true` değerini `1`'e götüren bir `F4.boolFin : Bool ≃ Fin 2` paketli eşlemesi kurun. `left_inv` özelliğini Boole değerinin durumlarına ayırarak, `right_inv` özelliğini `fin_cases` ile ispatlayın. `F4.boolFin true` ve `F4.boolFin.symm 0` ifadelerini `#eval` ile kontrol edin.
:::

::: exercise exr:sfq-odd-sum {level=2 lean=true}
`∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2` eşitliğini `n` üzerinde tümevarımla ispatlayın.
:::

::: exercise exr:sfq-finite-set {level=2 lean=true}
`{n : ℕ | n ^ 2 < 50}` kümesinin sonlu olduğunu ispatlayın. Önce kümenin `{n : ℕ | n < 8}` kümesinin bir alt kümesi olduğunu gösterin, sonra `Set.Finite.subset` lemmasını `Set.finite_lt_nat` ile birlikte kullanın.
:::

::: exercise exr:sfq-subtype-injon {level=2 lean=true}
`Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0}` ve `Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x}` önermelerini ispatlayın. Sonra ilk önermenin, Kısım 8.5'teki örnekten yeni bir ispat olmadan neden çıkmadığını açıklayın.
:::

::: exercise exr:sfq-propext {level=2 lean=true}
`p : Prop` için `(p ∨ False) = p` eşitliğini `propext` ile, bir kez de `simp` ile ispatlayın. Her ispatın hangi aksiyomları kullandığını `#print axioms` ile kontrol edin.
:::

::: exercise exr:sfq-mod-add {level=3 lean=true}
Kısım 8.6'daki tanımlarla `F4.Mod.add` ve `F4.Mod.mul` işlemlerini `Quotient.lift₂` ile tanımlayın. İyi tanımlı olduklarını `Int.ModEq.add` ve `Int.ModEq.mul` ile ispatlayın. Sonra `F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2` ve `F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2` eşitliklerini ispatlayın.
:::

::: exercise exr:sfq-frac-add {level=3 lean=true}
Kısım 8.6'daki tanımlarla `F4.Q` üzerinde `F4.Q.add` toplama işlemini $\frac{a}{b} + \frac{c}{d} = \frac{ad + cb}{bd}$ kuralıyla tanımlayın ve iyi tanımlı olduğunu ispatlayın. İspatı F1'deki @prop:rat-pair-field-ops önermesinin 1. maddesinin ispatıyla karşılaştırın.
:::

::: exercise exr:sfq-pigeonhole {level=3 lean=true}
(a) `s : Finset ℕ` kümesinin 6 elemanı olsun. `s` içinde `(5 : ℤ) ∣ (x : ℤ) - y` olacak şekilde `x ≠ y` elemanları bulunduğunu ispatlayın. (b) 5 elemanın yetmediğini gösterin: `Finset.range 5` kümesinin farklı elemanlarından hiçbir ikisinin 5 modülünde aynı kalanı vermediğini ispatlayın.
:::

::: exercise exr:sfq-parity-equiv {level=3 lean=true}
Kısım 8.6'daki tanımlarla bir `F4.Mod 2 ≃ Bool` paketli eşlemesi kurun. `Bool`'a giden dönüşüm, `fun a => decide (a % 2 = 1)` fonksiyonunun bölüme yükseltmesidir. Ters dönüşüm `false` değerini `0` sınıfına, `true` değerini `1` sınıfına götürür. `left_inv` için `Quotient.ind` ve `Int.emod_two_eq_zero_or_one` kullanın.
:::

::: exercise exr:sfq-multiset-sum {level=3 lean=true}
(a) Bir çoklu kümenin eleman sayısını, yani `F4.mlen : Multiset ℕ → ℕ` fonksiyonunu `List.length` fonksiyonunun bölüme yükseltmesi olarak tanımlayın ve `F4.mlen [3, 1, 4] = 3` eşitliğini ispatlayın. (b) İlk elemanı veren `List.head?` fonksiyonunun çoklu kümelerde iyi tanımlı olmadığını gösterin: birbirinin permütasyonu olan ve ilk elemanları farklı olan iki liste verin.
:::

::: exercise exr:sfq-funext {level=4 source=avigad2024tpil lean=true}
Fonksiyon genişlemesini `Quot.sound` kullanarak Lean'de, @prop:sfq-funext-from-quot önermesinin ispatını izleyerek ispatlayın. Önermeyi `α : Type` ve `β : α → Type` için `f g : (x : α) → β x` fonksiyonlarına göre `F4.funext'` olarak yazın ve `funext` teoremini ya da `funext` taktiğini kullanmayın. İspatınızın yalnızca `Quot.sound` aksiyomunu kullandığını `#print axioms` ile kontrol edin.
:::

::: exercise exr:sfq-cantor {level=4 source=mathlib2020 lean=true}
F1'deki @thm:cantor-power-set teoremini tipler için ispatlayın: hiçbir `f : α → Set α` fonksiyonu örten değildir. `{a | a ∉ f a}` kümesini kullanın. Sonra teoremi Mathlib'de bulun ve onun ifadesini kendi ifadenizle karşılaştırın.
:::
