---
title: Çözümler
source: content/F4-formal-mathematics/08-sets-functions-quotients/solutions.md
source_hash: "b2c92f49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:sfq-sets
1. Tipi `Set ℕ` olur. Tanım gereği `3 ∈ {x : ℕ | x < 5}`, `3 < 5` önermesidir.
2. Her küme tek bir tipte yaşar ve bütün elemanları o tipin terimleridir. `1 : ℕ` ve `{1} : Set ℕ` terimlerinin tipleri farklıdır, bu yüzden ikisini birden tutan bir tip yoktur.
3. Yeni bir `x : α` değişkeni için `x ∈ s ↔ x ∈ t` hedefi.
:::

::: answer chk:sfq-images
1. `y` ile `y ∈ f '' s` için bir ispatı tanıtır, bu ispatı `x` ve `hx : x ∈ s` olarak parçalar ve `y` yerine `f x` koyar. Hedef `f x ∈ t` olur.
2. İki taraf da `fun x => f x ∈ t₁ ∧ f x ∈ t₂` yüklemine açılır, bu yüzden hesaplamadan sonra aynı terimdir. Görüntü için yasanın iki tarafı `∃ a, (a ∈ s₁ ∨ a ∈ s₂) ∧ f a = y` ve `(∃ a ∈ s₁, f a = y) ∨ (∃ a ∈ s₂, f a = y)` biçimindedir. Bunlar denktir ama farklı terimlerdir ve denklik bir ispat ister.
3. `{0}` ve `{1}` ile `fun _ : ℕ => 0` sabit dönüşümü, Kısım 8.2'deki gibi. Bir başkası, F1'in @ex:fun-image-intersection örneğindeki gibi, `{-1}` ve `{1}` ile `ℝ` üzerinde kare almadır.
:::

::: answer chk:sfq-functions
1. `2 = 5`. Bu, `ℕ` içinde yanlış olduğundan `f 2 = f 5` olan bir fonksiyon bire bir değildir.
2. `F4.ofBij`, tersini çalıştırılacak kodu olmayan `Classical.choose` ile alır. `F4.shift` tersini `x - 1` formülüyle verir.
3. Bire birdir, çünkü $2a = 2b$ ise $a = b$ olur. Örten değildir: $2n$ çift olduğundan $1$ değerinin girdisi yoktur.
:::

::: answer chk:sfq-finite
1. `2` yazdırır. `{3, 1, 3}` finseti `{1, 3}` olur, çünkü `3`'ü ikinci kez eklemek hiçbir şeyi değiştirmez.
2. Toplam, elemanların bir listesi üzerinden `+` ile yapılan bir katlamadır. `+` birleşmeli ve değişmeli olduğundan listenin her sıralaması aynı sonucu verir, bu yüzden toplam listeye bağlı değildir. Kısım 8.6 bunu listelerden çoklu kümelere bir yükseltme olarak gösterir.
3. `Finset ℕ` bir veri tipidir. `Fintype ℕ` bir sınıftır, o da bir veri tipidir ve `ℕ` sonsuz olduğundan hiçbir terimi yoktur. `Set.Finite s` bir önermedir.
:::

::: answer chk:sfq-subtypes
1. `x.val : ℝ` sayıdır, `x.2 : x.val ∈ s` ise sayının `s` içinde olduğunun ispatıdır.
2. `F4.sq` değeri alt tipin bir terimidir, yani bir sayı ile sayının negatif olmadığının ispatından oluşan bir ikilidir. `ℝ` üzerindeki fonksiyon ise ispat olmadan bir gerçek sayı döndürür.
3. İkincisi. Birincisi yanlıştır, çünkü $(-1)^2 = 1^2$.
:::

::: answer chk:sfq-quotients
1. `Quotient.sound`, `a ≈ b` önermesinden `⟦a⟧ = ⟦b⟧` verir. `Quotient.exact` ters yöne gider ve `⟦a⟧ = ⟦b⟧` önermesinden `a ≈ b` verir.
2. Yükseltme, `a % 5 = b % 5 → a = b` ispatını ister ve bu $a = 0$, $b = 5$ için yanlıştır. `fun a => a % 5` dönüşümü yükseltilebilir ve `a % 5`, `a`'nın sınıfındadır, çünkü `(a % 5) % 5 = a % 5`.
3. Hayır. `⟨1, 2, _⟩` ve `⟨2, 4, _⟩` ikilileri bağıntılıdır ve paydaları farklıdır.
:::

::: answer chk:sfq-extensionality
1. Toplama ikinci argümanı üzerinden özyineleme yapar. Bu yüzden `x + 0` hesaplanıp `x` olur ve iki terim aynı olur. `0 + x` içinde ikinci argüman `x` değişkenidir ve hesaplama durur.
2. `Quot.sound`, çünkü `funext` ondan ispatlanır.
3. Elemanları aynı olan iki kümenin yüklemleri her `x` için `↔` anlamında uyuşur. `propext` her `↔` işaretini `=` yapar, sonra `funext` yüklemlerin eşitliğini verir.
:::

## Çözümler

::: solution exr:sfq-membership
İlk önerme `6 % 3 = 0` önermesidir ve `rfl` ile sağlanır. İkincisi `7 % 2 = 0` önermesinin değillemesidir. Üçüncüde `x < 3` hipotezi `x < 5` verir.

```lean
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := rfl
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := by decide
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := fun h => absurd h (by decide)
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := by decide
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  have hx' : x < 3 := hx
  show x < 5
  omega
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  simp only [Set.mem_ofPred_eq] at hx ⊢
  omega
```

`decide` üçüncü önermede çalışmaz, çünkü önerme `ℕ`'nin tamamı üzerinde niceleme yapar.
:::

::: solution exr:sfq-set-identities
```lean
example (α : Type) (s t : Set α) : s ∩ (s ∪ t) = s := by
  ext x
  constructor
  · rintro ⟨hs, _⟩
    exact hs
  · intro hs
    exact ⟨hs, Or.inl hs⟩

example (α : Type) (s t : Set α) : (s ∩ t)ᶜ = sᶜ ∪ tᶜ := by
  ext x
  simp only [Set.mem_compl_iff, Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : s \ t = s ∩ tᶜ := rfl
```

Son özdeşlik tanım gereği geçerlidir: iki taraf da `{x | x ∈ s ∧ x ∉ t}` kümesidir. İkinci özdeşlik üçüncü hâlin olmazlığını ister ve `tauto` bunu kullanır.
:::

::: solution exr:sfq-finset-eval
```lean
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```

```text
{1, 5, 2}
3
{1, 3, 5}
14
{0, 1, 2}
```

Bir finsetin yazdırılma sırası içteki bir listenin sırasıdır ve bir anlam taşımaz. Toplam $0 + 1 + 4 + 9 = 14$'tür.
:::

::: solution exr:sfq-image-laws
```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂ := by
  rintro y ⟨x, ⟨h1, h2⟩, rfl⟩
  exact ⟨⟨x, h1, rfl⟩, ⟨x, h2, rfl⟩⟩

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := by
  constructor
  · intro h x hx
    exact h ⟨x, hx, rfl⟩
  · rintro h y ⟨x, hx, rfl⟩
    exact h hx

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := Set.image_subset_iff
```

`Set.image_subset_iff` adı sol tarafı okur: bir kümenin görüntüsü bir alt kümedir.
:::

::: solution exr:sfq-interval-images
```lean
example : (fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y - 1, ⟨by linarith, by linarith⟩, by ring⟩

example : (fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> nlinarith
  · rintro ⟨h0, h1⟩
    refine ⟨Real.sqrt y, ⟨?_, ?_⟩, Real.sq_sqrt h0⟩
    · linarith [Real.sqrt_nonneg y]
    · rw [Real.sqrt_le_one]
      exact h1
```

İkinci ispatta `nlinarith`, $-1 \le x \le 1$ koşulundan $(1 - x)(1 + x) \ge 0$ çarpımıyla $x^2 \le 1$ önermesini ispatlar.
:::

::: solution exr:sfq-comp-injective
```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (f ∘ g) := by
  intro c
  obtain ⟨b, rfl⟩ := hf c
  obtain ⟨a, rfl⟩ := hg b
  exact ⟨a, rfl⟩

example (α β γ : Type) (f : α → β) (g : β → γ)
    (h : Function.Injective (g ∘ f)) : Function.Injective f := by
  intro a₁ a₂ hf
  apply h
  show g (f a₁) = g (f a₂)
  rw [hf]
```

Örnek için, bir terimi olan bir tipin tek elemanını `f` ile `0 : ℕ` değerine gönderin ve `g : ℕ → ℕ` sabit olsun. O zaman `g ∘ f` fonksiyonunun tanım kümesinde tek eleman vardır, bu yüzden bire birdir ve `g` bire bir değildir.
:::

::: solution exr:sfq-bool-equiv
```lean
def F4.boolFin : Bool ≃ Fin 2 where
  toFun b := if b then 1 else 0
  invFun k := decide (k = 1)
  left_inv b := by cases b <;> rfl
  right_inv k := by fin_cases k <;> rfl

#eval F4.boolFin true
#eval F4.boolFin.symm 0
```

```text
1
false
```

Her durum kapalı terimlerle yapılan bir hesaplamadır, bu yüzden `rfl` onu ispatlar.
:::

::: solution exr:sfq-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Yeniden yazmadan sonra hedef, değişmeli halkaların bir özdeşliği olan `k ^ 2 + (2 * k + 1) = (k + 1) ^ 2` olur.
:::

::: solution exr:sfq-finite-set
```lean
example : {n : ℕ | n ^ 2 < 50}.Finite := by
  apply (Set.finite_lt_nat 8).subset
  intro n hn
  have hn' : n ^ 2 < 50 := hn
  show n < 8
  by_contra h
  have h8 : 8 ≤ n := not_lt.mp h
  nlinarith
```

$n \ge 8$ ise $n^2 \ge 64$ olur ve `nlinarith`, `h8` önermesinin kendisiyle çarpımını bulur.
:::

::: solution exr:sfq-subtype-injon
```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0} := by
  intro x hx y hy h
  have hx' : x ≤ 0 := hx
  have hy' : y ≤ 0 := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x} := by
  intro x _
  show (0 : ℝ) ≤ x ^ 2
  positivity
```

Kısım 8.5'teki örnek `{x | 0 ≤ x}` kümesi hakkındadır ve bir küme üzerindeki `Set.InjOn`, başka bir küme hakkında bir şey söylemez. İki ispat da aynı fikri kullanır: $x^2 = y^2$ ise $(x - y)(x + y) = 0$ olur ve $x + y$ yalnızca $x = y = 0$ iken sıfırdır.
:::

::: solution exr:sfq-propext
```lean
theorem F4.or_false' (p : Prop) : (p ∨ False) = p :=
  propext ⟨fun h => h.elim id False.elim, fun h => Or.inl h⟩

theorem F4.or_false'' (p : Prop) : (p ∨ False) = p := by simp

#print axioms F4.or_false'
#print axioms F4.or_false''
```

```text
'F4.or_false'' depends on axioms: [propext]
'F4.or_false''' depends on axioms: [propext]
```

İki ispat da `propext` kullanır: birincisi adıyla, ikincisi simp kümesindeki, önermeler arasında bir eşitlik olan `or_false` lemmasının içinde.
:::

::: solution exr:sfq-mod-add
Önce Kısım 8.6'daki tanımlar gelir.

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a

def F4.Mod.add {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a + b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.add ha hb)

def F4.Mod.mul {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a * b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.mul ha hb)

example : F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
example : F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
```

`Quotient.lift₂` hipotezi, bağıntılı elemanlardan oluşan iki çift alır: `a₁ ≈ a₂` ve `b₁ ≈ b₂`. Örneklerde `Quotient.sound`, `7 % 5 = 2 % 5` ve `12 % 5 = 2 % 5` önermelerini ister ve `rfl` ikisini de hesaplar.
:::

::: solution exr:sfq-frac-add
```lean
structure F4.Frac where
  num : ℤ
  den : ℤ
  den_ne : den ≠ 0

def F4.fracRel : Setoid F4.Frac where
  r p q := p.num * q.den = q.num * p.den
  iseqv := by
    refine ⟨fun p => rfl, fun h => h.symm, ?_⟩
    intro p q r h1 h2
    have hq := q.den_ne
    have : (p.num * r.den) * q.den = (r.num * p.den) * q.den := by
      linear_combination r.den * h1 + p.den * h2
    exact mul_right_cancel₀ hq this

def F4.Q : Type := Quotient F4.fracRel

def F4.Q.add : F4.Q → F4.Q → F4.Q :=
  Quotient.lift₂
    (fun p q => Quotient.mk F4.fracRel
      ⟨p.num * q.den + q.num * p.den, p.den * q.den, mul_ne_zero p.den_ne q.den_ne⟩)
    (by
      intro p₁ q₁ p₂ q₂ hp hq
      apply Quotient.sound
      change (p₁.num * q₁.den + q₁.num * p₁.den) * (p₂.den * q₂.den)
        = (p₂.num * q₂.den + q₂.num * p₂.den) * (p₁.den * q₁.den)
      have hp' : p₁.num * p₂.den = p₂.num * p₁.den := hp
      have hq' : q₁.num * q₂.den = q₂.num * q₁.den := hq
      linear_combination (q₁.den * q₂.den) * hp' + (p₁.den * p₂.den) * hq')
```

F1 bir seferde yalnızca bir çifti değiştirir, `Quotient.lift₂` ise iki değişikliği birden ister. `change` satırı hedefi tam sayılar arasında bir eşitlik olarak yazar. İki hipotez, paydaların uygun çarpımlarıyla çarpılıp toplandığında bu eşitliği verir ve `linear_combination` bunu `ring` ile kontrol eder.
:::

::: solution exr:sfq-pigeonhole
```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 6) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ (5 : ℤ) ∣ (x : ℤ) - y := by
  have hc : (range 5).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 5 ∈ range 5 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  obtain ⟨x, hx, y, hy, hne, hxy⟩ := exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
  have h' : x % 5 = y % 5 := hxy
  exact ⟨x, hx, y, hy, hne, by omega⟩

example : ¬ ∃ x ∈ Finset.range 5, ∃ y ∈ Finset.range 5, x ≠ y ∧ x % 5 = y % 5 := by
  decide
```

Yuvalar beş kalandır. `omega`, `%` ve sayısal bir değerle `∣` işlemini bildiği için kalanların eşitliğini bölünebilirliğe çevirir. (b) maddesinde 5'ten küçük her sayı kendi kalanıdır ve `decide` 25 çifti kontrol eder.
:::

::: solution exr:sfq-parity-equiv
Bu çözüm, @exr:sfq-mod-add çözümündeki tanımları kullanır.

```lean
def F4.parity : F4.Mod 2 ≃ Bool where
  toFun := Quotient.lift (fun a => decide (a % 2 = 1)) (by
    intro a b h
    have h' : a % 2 = b % 2 := h
    simp only [h'])
  invFun b := F4.Mod.mk 2 (if b then 1 else 0)
  left_inv q := by
    induction q using Quotient.ind with
    | _ a =>
      apply Quotient.sound
      show (if decide (a % 2 = 1) then (1 : ℤ) else 0) % 2 = a % 2
      rcases Int.emod_two_eq_zero_or_one a with h | h <;> simp [h]
  right_inv b := by
    cases b <;> rfl
```

`left_inv` için `a`'nın sınıfı geri gelmelidir. `Quotient.sound` bunu kalanlar arasındaki bir eşitliğe indirger ve `a % 2` için iki durum işi bitirir. `right_inv` için yükseltme, `0` ve `1` sınıfları üzerinde hesaplanır.
:::

::: solution exr:sfq-multiset-sum
```lean
def F4.mlen : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.length) (by
    intro l₁ l₂ h
    exact List.Perm.length_eq h)

example : F4.mlen ([3, 1, 4] : Multiset ℕ) = 3 := rfl

example : ¬ ∀ l₁ l₂ : List ℕ, l₁.Perm l₂ → l₁.head? = l₂.head? := by
  intro h
  have := h [1, 2] [2, 1] (List.Perm.swap 2 1 [])
  simp at this
```

`[1, 2]` ve `[2, 1]` listeleri tek bir çoklu küme verir ve ilk elemanları `1` ile `2`'dir. Bu yüzden `Quotient.lift` için bir ispat yoktur ve Mathlib'de çoklu kümeler üzerinde “ilk eleman” fonksiyonu yoktur.
:::

::: solution exr:sfq-funext
```lean
theorem F4.funext' {α : Type} {β : α → Type} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g := by
  let r : ((x : α) → β x) → ((x : α) → β x) → Prop := fun f g => ∀ x, f x = g x
  let app (q : Quot r) (x : α) : β x := Quot.lift (fun f => f x) (fun _ _ h => h x) q
  show app (Quot.mk r f) = app (Quot.mk r g)
  exact congrArg app (Quot.sound h)

#print axioms F4.funext'
```

```text
'F4.funext'' depends on axioms: [Quot.sound]
```

`show` satırı kabul edilir, çünkü `app (Quot.mk r f)` hesaplanıp `fun x => f x` olur ve bu da `f`'dir. İspat, Kısım 8.7'de yazdırılan, Lean çekirdeğindeki `funext` ispatıdır ve *Theorem Proving in Lean 4* kitabında bölüm tiplerini anlatan bölüm onu açıklar.
:::

::: solution exr:sfq-cantor
```lean
theorem F4.cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  have h1 : a ∈ f a ↔ a ∉ f a := by
    constructor
    · intro h
      rw [ha] at h
      exact h
    · intro h
      rw [ha]
      exact h
  by_cases h : a ∈ f a
  · exact (h1.1 h) h
  · exact h (h1.2 h)

#check @Function.cantor_surjective
```

```text
@Function.cantor_surjective : ∀ {α : Type u_1} (f : α → Set α), ¬Function.Surjective f
```

`{x | x ∉ f x}` kümesi, F1'deki $D$ kümesidir. `f a` bu küme ise `a ∈ f a` önermesi kendi değillemesine denk olur ve iki durum da bir çelişki verir. Mathlib'deki önerme, herhangi bir evrendeki bir tip için aynıdır.
:::
