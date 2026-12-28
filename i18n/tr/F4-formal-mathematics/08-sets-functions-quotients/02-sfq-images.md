---
title: Görüntüler ve ters görüntüler
source: content/F4-formal-mathematics/08-sets-functions-quotients/02-sfq-images.md
source_hash: "a93190ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Kısım 5.2, kümelerin bir fonksiyon altındaki $f(S)$ görüntüsünü ve $f^{-1}(T)$ ters görüntüsünü tanımladı ve bunların yasalarını ispatladı. Bu kısım Lean biçimlerini verir, yasaları yeniden ispatlar ve çoğunun ihtiyaç duyduğu tek ispat kalıbını gösterir.

## İki tanım

`f : α → β`, `s : Set α` ve `t : Set β` için Mathlib, görüntüyü `f '' s`, ters görüntüyü `f ⁻¹' t` diye yazar. `''` ve `⁻¹'` işaretleri bunları `f x` değerinden ve bir ters fonksiyondan ayırır. Sabitlenmiş sürümdeki tanımlar şunlardır:

```lean
#print Set.image
#print Set.preimage
```

```text
def Set.image.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set α → Set β :=
fun {α} {β} f s => {x | ∃ a ∈ s, f a = x}
@[implicit_reducible] def Set.preimage.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set β → Set α :=
fun {α} {β} f s => {x | f x ∈ s}
```

Bunlar F1'deki @def:fun-image ve @def:preimage tanımlarıdır. `s` kümesinin görüntüsü, `f a = x` olacak biçimde bir `a ∈ s` bulunan `x` elemanlarının kümesidir. `t` kümesinin ters görüntüsü, `f x ∈ t` olan `x` elemanlarının kümesidir. @fig:sfq-image-preimage iki küçük küme arasındaki bir dönüşüm için ikisini de gösteriyor.

::: figure fig:sfq-image-preimage {fig=f4-sfq-image-preimage width=1.0}
Aynı `f` dönüşümü altında görüntü ve ters görüntü. Solda: `s = {1, 3}` kümesi ve görüntüsü `f '' s = {a, b}`. Sağda: `t = {a, d}` kümesi ve ters görüntüsü `f ⁻¹' t = {1, 2}`. Hiçbir eleman `d`'ye gitmez, bu yüzden ters görüntünün görüntüsü `{a}` olur ve `t`'den küçüktür.
:::

`f`'nin görüntü kümesi `Set.range f`, yani bütün değerlerinin kümesidir. Bu, tipin tamamının görüntüsüdür: `Set.image_univ`, `f '' Set.univ = Set.range f` der.

## Tek bir ispat kalıbı

`y ∈ f '' s` önermesini ispatlamak için `s` içinden bir eleman ve eşitliği verin. `hy : y ∈ f '' s` hipotezini kullanmak için onu bir `x`'e, `hx : x ∈ s` ispatına ve `f x = y` ispatına ayırın. `rintro` içindeki `rfl` kalıbı daha fazlasını yapar: `y`'yi her yerde `f x` ile değiştirir. F1'deki @prop:fun-image-preimage önermesinin ilk kapsaması şöyledir:

```lean
example (α β : Type) (f : α → β) (t : Set β) : f '' (f ⁻¹' t) ⊆ t := by
  rintro y ⟨x, hx, rfl⟩
  exact hx
```

`rintro` sonrasında hedef `f x ∈ t` olur ve `hx : x ∈ f ⁻¹' t`, ters görüntünün tanımı gereği aynı önermedir. İkinci kapsama, bir görüntüye üyelik kurar:

```lean
example (α β : Type) (f : α → β) (s : Set α) : s ⊆ f ⁻¹' (f '' s) := by
  intro x hx
  exact ⟨x, hx, rfl⟩
```

`x ∈ f ⁻¹' (f '' s)` hedefi `f x ∈ f '' s` demektir ve `⟨x, hx, rfl⟩` üçlüsü `x` elemanını, onun `s` içinde olduğunun ispatını ve `f x = f x` ispatını verir.

## Yasalar

::: theorem thm:sfq-image-preimage (Görüntü ve ters görüntü yasaları)
`f : α → β`, `s s₁ s₂ : Set α` ve `t t₁ t₂ : Set β` olsun. O zaman:

1. `f '' (f ⁻¹' t) ⊆ t` ve `s ⊆ f ⁻¹' (f '' s)`;
2. `f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂` ve `f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂`;
3. `f ⁻¹' tᶜ = (f ⁻¹' t)ᶜ`;
4. `f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂`;
5. `f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂`.
:::

::: proof
Madde 1 yukarıda ispatlandı. Madde 2 ve 3, F1'in açıkladığı gibi tanım gereği geçerlidir: bir ters görüntüye üyelik `f x` elemanının üyeliğidir, bu yüzden her `∨`, `∧` ve `¬` aynen geçer. Lean ispat olarak `rfl` kabul eder:

```lean
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂ := rfl
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂ := rfl
```

Madde 4, ispat kalıbını iki yönde de gerektirir:

```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂ := by
  ext y
  constructor
  · rintro ⟨x, hx | hx, rfl⟩
    · exact Or.inl ⟨x, hx, rfl⟩
    · exact Or.inr ⟨x, hx, rfl⟩
  · rintro (⟨x, hx, rfl⟩ | ⟨x, hx, rfl⟩)
    · exact ⟨x, Or.inl hx, rfl⟩
    · exact ⟨x, Or.inr hx, rfl⟩
```

Madde 5, @exr:sfq-image-laws alıştırmasının konusudur.
:::

::: lean thm:sfq-image-preimage
:::

Mathlib'de bu maddeler `Set.image_preimage_subset`, `Set.subset_preimage_image`, `Set.preimage_union`, `Set.preimage_inter`, `Set.preimage_compl`, `Set.image_union` ve `Set.image_inter_subset` adlarını taşır. Adlar, Kısım 5.5'in kurallarını izler: ad, önermenin sol tarafını okur ve `subset` bir kapsamayı belirtir.

Madde 5 bir eşitlik değil, bir kapsamadır. Sabit dönüşüm bunu gösterir: `{0}` ve `{1}` kümelerinin kesişimi boştur, ama her birinin görüntüsü `{0}` olur.

```lean
example : ∃ (s₁ s₂ : Set ℕ),
    (fun _ : ℕ => 0) '' (s₁ ∩ s₂) ≠ (fun _ : ℕ => 0) '' s₁ ∩ (fun _ : ℕ => 0) '' s₂ := by
  refine ⟨{0}, {1}, ?_⟩
  intro h
  have : (0 : ℕ) ∈ (fun _ : ℕ => 0) '' ({0} ∩ {1}) := by
    rw [h]
    exact ⟨⟨0, rfl, rfl⟩, ⟨1, rfl, rfl⟩⟩
  obtain ⟨x, ⟨h0, h1⟩, -⟩ := this
  simp at h0 h1
  omega
```

İspat, `h` eşitliğini varsayar, `0`'ın bu durumda sol tarafta olduğunu gösterir ve bu üyeliği ayırır. Bu, `x = 0` ve `x = 1` olan bir `x` verir ve `omega` çelişkiyi bulur.

## Somut kümelerin görüntüleri

Somut bir dönüşüm ve somut bir küme için görüntü bir hesaptır. $[0, 1]$ aralığının $x \mapsto 2x$ altındaki görüntüsü $[0, 2]$ aralığıdır:

```lean
example : (fun x : ℝ => 2 * x) '' Set.Icc 0 1 = Set.Icc 0 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y / 2, ⟨by linarith, by linarith⟩, by ring⟩
```

İlk yön, değerlerin $[0, 2]$ içinde olduğunu kontrol eder. İkinci yön asıl işi yapar: her `y` için ona giden `y / 2` elemanını adlandırır. Bu, $[0, 2]$ üzerine örtenlik ispatıyla aynı iştir ve @exr:sfq-interval-images bundan daha fazlasını ister.

::: check chk:sfq-images
1. `rintro y ⟨x, hx, rfl⟩`, `f '' s ⊆ t` hedefiyle ne yapar?
2. `f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂` neden `rfl` ile ispatlanır, ama `f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂` ispatlanmaz?
3. `f '' (s₁ ∩ s₂)` kümesinin `f '' s₁ ∩ f '' s₂` kümesinden küçük olduğu bir dönüşüm ve iki küme verin.
:::
