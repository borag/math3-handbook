---
title: Birebir ve örten fonksiyonlar, paketli eşlemeler
source: content/F4-formal-mathematics/08-sets-functions-quotients/03-sfq-functions.md
source_hash: "fcced061"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'de bir fonksiyon, Bölüm 1'deki gibi `α → β` tipinin bir terimidir. Bu kısım F1, Kısım 5.4 içindeki özellikleri Lean'de ifade eder, sonra F1, Kısım 10.9 içinde eşlemeleri veri olarak vermek için kullanılan `Equiv` yapısıyla tanışır. Yeni olan, birebir örten bir fonksiyondan bir `Equiv` yapısına geçiştir: bu geçiş seçim aksiyomunu gerektirir.

## Üç özellik

Mathlib üç özelliği `Function` ad alanında tanımlar:

```lean
#print Function.Injective
#print Function.Surjective
#print Function.Bijective
```

```text
def Function.Injective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ ⦃a₁ a₂ : α⦄, f a₁ = f a₂ → a₁ = a₂
def Function.Surjective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ (b : β), ∃ a, f a = b
def Function.Bijective.{u₁, u₂} : {α : Sort u₁} → {β : Sort u₂} → (α → β) → Prop :=
fun {α} {β} f => Function.Injective f ∧ Function.Surjective f
```

Bunlar F1 içindeki @def:injective, @def:surjective ve @def:bijective tanımlarıdır. `⦃a₁ a₂⦄` parantezleri iki argümanı katı örtük yapar: Lean bunları yalnızca `f a₁ = f a₂` eşitliğinin ispatı ardından geldiğinde doldurur. Yani `hf : Function.Injective f` ve `h : f x = f y` için `hf h` terimi `x = y` önermesini ispatlar.

İşte F1'deki @prop:comp-injective önermesi (birebir fonksiyonların bileşkesi birebirdir):

```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (f ∘ g) := by
  intro a₁ a₂ h
  exact hg (hf h)
```

`h : (f ∘ g) a₁ = (f ∘ g) a₂` hipotezi tanım gereği `f (g a₁) = f (g a₂)` demektir. Sonra `hf h : g a₁ = g a₂` olur ve `hg` buna uygulanınca `a₁ = a₂` elde edilir. Mathlib bu lemmaya `Function.Injective.comp` der.

Somut bir dönüşümün birebir olduğunu ispatlamak için eşitliği varsayın ve çözün. Örten olduğunu ispatlamak için, F1'in @ex:fun-surjective-linear örneğinde yaptığı gibi girdiyi adlandırın:

```lean
example : Function.Injective (fun x : ℤ => x + 1) := by
  intro a b h
  simpa using h

example : Function.Surjective (fun x : ℤ => x + 1) := by
  intro b
  exact ⟨b - 1, by simp⟩

example : ¬ Function.Surjective (fun n : ℕ => n + 1) := by
  intro h
  obtain ⟨n, hn⟩ := h 0
  simp at hn
```

Son ispatta `h 0`, `n + 1 = 0` olacak şekilde bir `n` verir ve `simp` bu eşitliğin `ℕ` içinde yanlış olduğunu bilir. Aynı dönüşüm `ℤ` üzerinde örtendir, `ℕ` üzerinde değildir: dönüşümün tipi önermenin bir parçasıdır, tıpkı F1'deki @pit:fun-domain-codomain-matter içinde olduğu gibi.

## Paketli eşlemeler

`Function.Bijective f` ispatı her `b` için bir girdi olduğunu söyler ama girdileri bir fonksiyon olarak vermez. Mathlib bir eşlemeyi, iki yönü de tutan bir yapı olarak saklar.

::: definition def:sfq-equiv (Paketli eşleme) {lean="none: the structure Equiv of Mathlib, printed below"}
`α` ve `β` tipleri için **paketli eşleme** (bundled bijection) `e : α ≃ β`, `Equiv α β` yapısının bir terimidir. Bir `e.toFun : α → β` dönüşümünü, bir `e.invFun : β → α` dönüşümünü ve her dönüşümün ötekinin etkisini geri aldığını söyleyen `left_inv` ve `right_inv` ispatlarını tutar.
:::

```lean
#print Equiv
```

```text
structure Equiv.{u_1, u_2} (α : Sort u_1) (β : Sort u_2) : Sort (max (max 1 u_1) u_2)
number of parameters: 2
fields:
  Equiv.toFun : α → β
  Equiv.invFun : β → α
  Equiv.left_inv : Function.LeftInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
  Equiv.right_inv : Function.RightInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
constructor:
  Equiv.mk.{u_1, u_2} {α : Sort u_1} {β : Sort u_2} (toFun : α → β) (invFun : β → α)
    (left_inv : Function.LeftInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl)
    (right_inv : Function.RightInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl) :
    α ≃ β
```

`:=` işaretinden sonraki alanların varsayılan ispatları vardır: bunları yazmazsanız Lean `rfl` dener. İşte tam sayıların bir kaydırılması ve tersi:

```lean
def F4.shift : ℤ ≃ ℤ where
  toFun x := x + 1
  invFun x := x - 1
  left_inv x := by simp
  right_inv x := by simp

#eval F4.shift 5
#eval F4.shift.symm 5
#eval (F4.shift.trans F4.shift) 5
```

```text
6
4
7
```

Bir `Equiv` zorlama ile fonksiyona dönüşür, bu yüzden `F4.shift 5` ifadesi `toFun` alanını uygular. Ters `F4.shift.symm`, bileşke ise `F4.shift.trans F4.shift` ifadesidir. @fig:sfq-equiv iki dönüşümü ve iki ispatı çizer.

::: figure fig:sfq-equiv {fig=f4-sfq-equiv width=1.0}
`F4.shift : ℤ ≃ ℤ` paketli eşlemesi. Düz oklar 1 ekleyen `toFun`, kesikli oklar 1 çıkaran `invFun` alanıdır. `left_inv` alanı, sağa gidip geri dönmenin başlangıca getirdiğini söyler. `right_inv` alanı, geri gidip sağa dönmek için aynı şeyi söyler.
:::

Bir `Equiv` veridir, önerme değildir. `α ≃ β` tipinin iki terimi farklı olabilir: `ℤ ≃ ℤ` tipinde birim fonksiyon, kaydırma ve işaret değiştirme ($x \mapsto -x$) vardır ve hepsi farklı paketli eşlemelerdir. `Equiv.ext` lemması, iki paketli eşlemenin `toFun` dönüşümleri her noktada eşitse kendilerinin de eşit olduğunu söyler.

## Birebir örten dönüşümden paketli eşlemeye

F1, @thm:bijective-iff-inverse teoremini ispatladı: bir fonksiyon ancak ve ancak tersi varsa birebir örtendir. Lean'de tersten birebir örten dönüşüme giden yön, verilen dönüşümler hakkında bir ispattır. Öbür yön ise ters dönüşümü kurmak zorundadır.

::: theorem thm:sfq-bijective-equiv (Birebir örten dönüşüm paketli eşleme verir)
`f : α → β` birebir örten olsun. O zaman öyle bir `e : α ≃ β` vardır ki her `a` için `e a = f a` olur.
:::

::: proof
Her `b` için örtenlik, `∃ a, f a = b` önermesinin bir ispatını verir. Seçim aksiyomu, `Classical.choose` olarak, bu ispattan bir girdi alır. `invFun b` bu girdi olsun. O zaman `Classical.choose_spec` gereği `f (invFun b) = b` olur ve bu `right_inv` alanıdır. `left_inv` için, `invFun (f a)` girdisinin görüntüsü `a`'nın görüntüsüyle aynıdır, bu yüzden birebirlik gereği o girdi `a`'dır.
:::

::: lean thm:sfq-bijective-equiv
:::

Lean'de ispat tanımın kendisidir:

```lean
noncomputable def F4.ofBij {α β : Type} (f : α → β) (hf : Function.Bijective f) :
    α ≃ β where
  toFun := f
  invFun b := Classical.choose (hf.2 b)
  left_inv a := hf.1 (Classical.choose_spec (hf.2 (f a)))
  right_inv b := Classical.choose_spec (hf.2 b)

example {α β : Type} (f : α → β) (hf : Function.Bijective f) (a : α) :
    F4.ofBij f hf a = f a := rfl

#print axioms F4.ofBij
```

```text
'F4.ofBij' depends on axioms: [Classical.choice]
```

`noncomputable` sözcüğü gereklidir. Onsuz Lean tanımı reddeder:

```text
error(lean.dependsOnNoncomputable): failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Classical.choose', which is 'noncomputable'
```

`∃ a, f a = b` ifadesi bir önermedir ve ispat ilgisizliği (Kısım 3.7) gereği bütün ispatları eşittir. Bu yüzden hiçbir program tanığı ondan okuyamaz ve `Classical.choose` için `#eval` komutunun çalıştırabileceği bir kod yoktur. Mathlib bu tanımı `Equiv.ofBijective` adıyla içerir. Tersi `F4.shift` örneğindeki gibi bir formülle yazılabiliyorsa `Equiv` yapısını elle yazın: o zaman hesaplanır ve `#eval` çalışır.

Mathlib ayrıca birebir bir dönüşümün görüntü kümesi üzerindeki tersini de içerir: `Function.invFun`, yine seçimle. Boş olmayan bir `α` ve birebir bir `f` için `Function.leftInverse_invFun` lemması `Function.invFun f (f a) = a` der.

`Fin 2 × Fin 3` ve `Fin 6` tiplerinin ikisinin de altı terimi vardır. Açık bir paketli eşleme `(a, b)` çiftini `3a + b` sayısı olarak yazar, `k` sayısını da 3'e bölmenin sonucu ve kalanından oluşan çift olarak yazar:

```lean
def F4.e : Fin 2 × Fin 3 ≃ Fin 6 where
  toFun p := ⟨3 * p.1.val + p.2.val, by omega⟩
  invFun k := (⟨k.val / 3, by omega⟩, ⟨k.val % 3, by omega⟩)
  left_inv p := by
    obtain ⟨⟨a, ha⟩, ⟨b, hb⟩⟩ := p
    ext <;> simp <;> omega
  right_inv k := by
    obtain ⟨k, hk⟩ := k
    ext
    simp
    omega

#eval F4.e (1, 2)
#eval F4.e.symm 4
```

```text
5
(1, 1)
```

Her `by omega`, `a < 2` ve `b < 3` önermelerinden `3 * a + b < 6` gibi bir sınırı ispatlar. Mathlib aynı paketli eşlemeyi her boyut için `finProdFinEquiv` adıyla içerir.

::: check chk:sfq-functions
1. `hf : Function.Injective f` ve `h : f 2 = f 5` için `hf h` neyi ispatlar?
2. `F4.shift` hesaplanabilirken `F4.ofBij` neden `noncomputable` olmak zorundadır?
3. `fun n : ℕ => 2 * n` dönüşümü birebir mi? Örten mi? Örtenlik ispatının ihtiyaç duyacağı girdiyi ya da girdisi olmayan değeri verin.
:::
