---
title: Lean'de filtreler ve club'lar
source: content/F3-set-theory/09-filters-clubs/08-club-lean.md
source_hash: "100f8346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib'de filtreler, ultrafiltreler, club'lar ve durağan kümeler vardır ve Fodor lemması ispatlanmıştır. Mathlib'in tanımları bizimkilerden iki noktada ayrılır ve bunları bilmeniz gerekir. Bu kısım, bölümün ifadelerini Mathlib'de gösterir. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

## Filtreler

`F : Filter α` terimi, `α` tipindeki kümelerden oluşan ve `Set.univ` kümesini içeren, üst kümeler ve kesişimler altında kapalı bir ailedir. Mathlib `∅ ∉ F` koşulunu istemez. Bütün kümelerin ailesi de bir filtredir ve filtreler sıralamasının en küçük elemanı `⊥` budur. `F.NeBot` sınıfı `F ≠ ⊥` olduğunu söyler. Bu, @def:club-filter içindeki özellik 2'dir. Sıralama bizimkinin tersidir: `F ≤ G`, `G` filtresinin her elemanının `F` filtresinin de elemanı olduğu anlamına gelir. Yani daha küçük bir filtrenin daha çok elemanı vardır.

```lean
example (S : Set ℕ) : S ∈ Filter.principal S := Filter.mem_principal_self S

example (A : Set ℕ) : A ∈ (Filter.cofinite : Filter ℕ) ↔ Aᶜ.Finite :=
  Filter.mem_cofinite

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (hB : B ∈ F) : A ∩ B ∈ F :=
  Filter.inter_mem hA hB

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (h : A ⊆ B) : B ∈ F :=
  Filter.mem_of_superset hA h
```

`Filter.principal S`, @def:club-principal içindeki $\langle S \rangle$ esas filtresidir ve ilk örnek onun $S$ kümesini içerdiğini söyler. `Filter.cofinite`, @def:club-frechet içindeki Fréchet filtresidir ve `Aᶜ`, `A` kümesinin tümleyenidir. Son iki örnek, @def:club-filter içindeki özellik 4 ve 3'tür.

## Ultrafiltreler

```lean
example (U : Ultrafilter ℕ) (A : Set ℕ) : A ∈ U ∨ Aᶜ ∈ U :=
  Ultrafilter.mem_or_compl_mem U A

example (U : Ultrafilter (Fin 5)) : ∃ a, U = pure a :=
  Ultrafilter.eq_pure_of_finite U

example (F : Filter ℕ) [F.NeBot] : ∃ U : Ultrafilter ℕ, ↑U ≤ F :=
  Ultrafilter.exists_le F

example (F : Filter ℕ) [F.NeBot] : ↑(Ultrafilter.of F) ≤ F :=
  Ultrafilter.of_le F

example (A : Set ℕ) (h : A.Finite) : A ∉ Filter.hyperfilter ℕ :=
  Filter.notMem_hyperfilter_of_finite h
```

`Ultrafilter α`, `NeBot` olan ve Mathlib'in sıralamasında minimal, yani bizim sıralamamızda maksimal olan bir filtredir. İlk örnek @def:club-ultrafilter tanımıdır. İkincisi, beş noktalı `Fin 5` kümesi üzerinde @prop:club-finite-principal önermesidir: `pure a`, `a` noktasındaki esas ultrafiltredir. Üçüncüsü @thm:club-ultrafilter-exists teoremidir. Sıralama ters olduğu için `↑U ≤ F`, `U` filtresinin `F` filtresinin her elemanını içerdiğini söyler. `Ultrafilter.of F`, `Classical.choice` ile seçilmiş böyle bir ultrafiltreyi adlandırır. `Filter.hyperfilter ℕ`, sonlu tümleyenler filtresi için `Ultrafilter.of` ifadesidir: `ℕ` üzerinde hiçbir sonlu kümeyi içermeyen, esas olmayan bir ultrafiltre.

## Club'lar ve durağan kümeler

Mathlib club'ları, her boş olmayan kümesinin bir en küçük elemanı bulunan doğrusal sıralı bir `α` tipi için tanımlar. Bu, `WellFoundedLT α` sınıfıdır. Bizim $\kappa$ sayımız, $\kappa$ altındaki ordinallerin tipidir. `IsClub s`, `s` kümesinin kofinal (yani sınırsız) ve kapalı olmasını ister: `s` kümesinin, `α` içinde bir supremumu bulunan her yönlendirilmiş alt kümesinin bu supremumu `s` içinde olmalıdır. `Order.cof α ≠ ℵ₀` hipotezi, $\operatorname{cf} \kappa > \omega$ koşulunun yerini alır. `IsStationary s`, `s` kümesinin her club ile kesiştiğini söyler.

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] (s t : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) (ht : IsClub t) :
    IsClub (s ∩ t) :=
  IsClub.inter h hs ht

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (hf : Order.IsNormal f) : IsClub (Set.range f) :=
  hf.isClub_range

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hf : Order.IsNormal f) :
    IsClub (Function.fixedPoints f) :=
  Order.IsNormal.isClub_fixedPoints h hf

example {α : Type} [LinearOrder α] [WellFoundedLT α] [Nonempty α] (s : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) : IsStationary s :=
  hs.isStationary h
```

İlk örnek, @thm:club-club-filter içindeki iki club durumudur. Mathlib'de ayrıca `Order.cof α` sayısından az club için `IsClub.sInter` vardır. İkinci ve üçüncü örnekler @prop:club-fixed-points önermesidir: `Order.IsNormal f`, `f` fonksiyonunun normal olduğunu söyler ve `Function.fixedPoints f`, onun sabit noktalarının kümesidir. Son örnek, her club'ın durağan olduğunu söyler.

## Fodor lemması

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] [IsRegularCardinalOrder α]
    (s : Set α) (f : α → α) (hcof : Order.cof α ≠ Cardinal.aleph0)
    (hs : IsStationary s) (hf : ∀ x ∈ s, f x < x) :
    ∃ a, IsStationary (s ∩ f ⁻¹' {a}) :=
  exists_isStationary_preimage_singleton hcof hs hf
```

Bu, @thm:club-fodor teoremidir. `IsRegularCardinalOrder α` sınıfı, `α` tipinin sıra tipinin düzenli bir kardinal olduğunu söyler ve `hcof` bu kardinalin $\aleph_0$ olmadığını söyler. `hf` hipotezi, `f` fonksiyonunun `s` üzerinde regresif olduğunu söyler ve `s ∩ f ⁻¹' {a}`, `s` kümesinin `f` fonksiyonunun `a` noktasına gönderdiği noktalarının kümesidir. Mathlib, her `x ∈ s` için `f x < x` olmasını ister. O zaman `s` kümesi `α` tipinin en küçük noktasını içeremez, bu yüzden bizim $\alpha > 0$ koşulumuza gerek yoktur. Mathlib'de @thm:club-ulam teoreminin bir ifadesini bilmiyoruz.
