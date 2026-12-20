---
title: Lean'de kardinaller
source: content/F3-set-theory/06-cardinals/08-crd-lean.md
source_hash: "c20bc722"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Mathlib'in bu bölümdeki olguları nasıl ifade ettiğini gösterir. Daha önce olduğu gibi, Lean çalıştırmadan da okuyabilirsiniz ve metin her satırı açıklar. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

Mathlib, kardinalleri başlangıç ordinalleri olarak kurmaz. `Cardinal` tipi, eşgüçlülük farkıyla bütün tiplerin tipidir ve `#α`, `α` tipinin sınıfıdır. Mathlib daha sonra `Cardinal.ord` ile her kardinalin bir başlangıç ordinalinin büyüklüğü olduğunu ispatlar. Yani sınıflardan ordinallere gider ve bu bizim sıramızın tersidir. $\aleph_o$ ve $\beth_o$ için `ℵ_ o` ve `ℶ_ o`, $\aleph_0$ için `ℵ₀`, $\omega_o$ başlangıç ordinali için `ω_ o`, $\mathfrak{c}$ için `𝔠` yazar. Her liste, kısa adların çalışması için `Cardinal` ad alanını açar.

## Büyüklükler ve karşılaştırma

```lean
open Cardinal in
example (α β : Type) (f : α → β) (hf : Function.Injective f) : #α ≤ #β :=
  mk_le_of_injective hf

example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg

open Cardinal in
example (a : Cardinal) : a < 2 ^ a := cantor a
```

İlk örnek, @prop:crd-compare içindeki madde 2'nin yarısıdır: bire bir bir fonksiyon $|A| \le |B|$ verir. İkincisi Schröder-Bernstein teoremidir, @thm:schroeder-bernstein. Zıt yönlerde iki bire bir fonksiyon verilir ve sonuç bir bire bir örten fonksiyondur. Üçüncüsü, Cantor teoreminin @sec:crd-exponentiation içindeki $\kappa < 2^\kappa$ biçimidir. Mathlib seçim aksiyomunu baştan sona varsaydığı için Lean'de `Cardinal` üzerindeki sıralama doğrusaldır.

## Hartogs ve alefler

```lean
open Cardinal in
example (α : Type) : ∃ o : Ordinal.{0}, ¬ (o.card ≤ #α) :=
  ⟨(Order.succ #α).ord, by rw [card_ord]; exact not_le.mpr (Order.lt_succ #α)⟩

open Cardinal in
example : ℵ_ 0 = ℵ₀ := aleph_zero

open Cardinal in
example (o₁ o₂ : Ordinal) : ℵ_ o₁ < ℵ_ o₂ ↔ o₁ < o₂ := aleph_lt_aleph

open Cardinal in
example (o : Ordinal) : ℵ_ (o + 1) = Order.succ (ℵ_ o) := (succ_aleph o).symm

open Cardinal Ordinal in
example (o : Ordinal) : (ℵ_ o).ord = ω_ o := ord_aleph o
```

İlk örnek, @thm:crd-hartogs içindeki gibi, `α` içine bire bir gönderilemeyen bir ordinaldir. `Order.succ #α` terimi $|A|^+$ ardıl kardinalidir ve `.ord` onun başlangıç ordinalidir. `card_ord` lemması bu ordinalin büyüklüğünü yeniden $|A|^+$ yapar, `Order.lt_succ` ise $|A| < |A|^+$ olduğunu söyler. İspat, Mathlib'in seçimle kurduğu ardıl kardinali kullanır. @thm:crd-hartogs için verdiğimiz ispat ise seçim kullanmaz. Sonraki üç örnek @def:crd-aleph tanımı ile @prop:crd-alephs içindeki madde 1'dir ve ardıl durumunu da içerir. Sonuncusu, bizim tanımımızdaki gibi, $\aleph_o$ kardinalinin başlangıç ordinalinin $\omega_o$ olduğunu söyler.

## Toplamlar ve çarpımlar

```lean
open Cardinal in
example (α β : Type) : #(α ⊕ β) = #α + #β := by simp

open Cardinal in
example (α β : Type) : #(α × β) = #α * #β := by simp

open Cardinal in
example (c : Cardinal) (h : ℵ₀ ≤ c) : c * c = c := mul_eq_self h

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : b ≤ a) : a + b = a := by
  rw [add_eq_max ha, max_eq_left hb]

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
```

`α ⊕ β` tipi `α`'nın bir kopyasını ve `β`'nın bir kopyasını içerir, bu yüzden ilk örnek @def:crd-sum tanımıdır. İkincisi @def:crd-product tanımıdır. `simp` taktiği, Mathlib'in `mk_sum` ve `mk_prod` lemmalarını bulur. Üçüncü örnek olan `mul_eq_self`, @thm:crd-hessenberg teoremidir. Son ikisi @prop:crd-max önermesidir. `add_eq_max` lemması $a + b = \max(a, b)$ verir ve `max_eq_left`, $b \le a$ olduğunda $\max(a, b)$ ifadesini $a$ yapar.

## Kuvvetler ve süreklilik

```lean
open Cardinal in
example (α β : Type) : #α ^ #β = #(β → α) := power_def α β

open Cardinal in
example (α : Type) : #(Set α) = 2 ^ #α := mk_set

open Cardinal in
example (a b c : Cardinal) : a ^ (b + c) = a ^ b * a ^ c := power_add a b c

open Cardinal in
example (a b c : Cardinal) : a ^ (b * c) = (a ^ b) ^ c := power_mul

open Cardinal in
example : #ℝ = 𝔠 := mk_real

open Cardinal in
example : ℵ₀ ^ ℵ₀ = 𝔠 := by
  rw [power_self_eq le_rfl]; rfl
```

İlk örnek, `β` tipinden `α` tipine giden fonksiyonlarla, @def:crd-power tanımıdır. İkincisi $|\mathcal{P}(A)| = 2^{|A|}$ eşitliğidir, çünkü `Set α`, `α` tipinin alt kümelerinin tipidir. Sonraki iki örnek @prop:crd-power-laws içindeki madde 1 ve madde 2'dir. Son ikisi @prop:crd-continuum önermesidir. `power_self_eq` lemması, sonsuz $\kappa$ için $\kappa^\kappa = 2^\kappa$ olduğunu söyler. Hedef $2^{\aleph_0} = \mathfrak{c}$ olur ve bu `𝔠` tanımı gereğince doğrudur, bu yüzden `rfl` hedefi kapatır.

## Birleşimler ve bet sayıları

```lean
open Cardinal in
example {α ι : Type} (f : ι → Set α) : #(⋃ i, f i) ≤ #ι * ⨆ i, #(f i) := mk_iUnion_le f

open Cardinal in
example : ℶ_ 0 = ℵ₀ := beth_zero

open Cardinal in
example (o : Ordinal) : ℶ_ (o + 1) = 2 ^ ℶ_ o := beth_add_one o

open Cardinal in
example : ℶ_ 1 = 𝔠 := by
  rw [← zero_add (1 : Ordinal), beth_add_one, beth_zero, two_power_aleph0]
```

İlk örnek @thm:crd-union-bound teoremidir ve büyüklüklerin supremumu için `⨆ i, #(f i)` yazılmıştır. Sonraki iki örnek @def:crd-beth tanımının 1. ve 2. durumlarıdır. Sonuncuda `rw`, $1$'i $0 + 1$ olarak yazar, iki durumu uygular ve $2^{\aleph_0} = \mathfrak{c}$ olduğunu söyleyen `two_power_aleph0` ile biter. Mathlib'de @prop:crd-continuous-functions önermesindeki $|C(\mathbb{R})| = \mathfrak{c}$ için bir lemma yoktur ve bunun için bir liste vermiyoruz.
