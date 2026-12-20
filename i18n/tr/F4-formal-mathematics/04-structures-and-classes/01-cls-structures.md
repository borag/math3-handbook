---
title: Yapılar
source: content/F4-formal-mathematics/04-structures-and-classes/01-cls-structures.md
source_hash: "b937350e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin bir noktası iki gerçek sayıdır. Bir kesir ise bir tam sayı, bir doğal sayı ve bu doğal sayının sıfır olmadığının ispatıdır. Lean'de bunların her biri bir yapıdır: tek kurucusu olan ve argümanlarının adları bulunan bir tümevarımsal tip.

## Alanlar, kurucu ve izdüşümler

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
#check Point.mk
#check Point.x
end F4
```

```text
F4.Point.mk (x y : ℝ) : Point
F4.Point.x (self : Point) : ℝ
```

::: definition def:cls-structure (Yapı) {lean="none: a command of Lean that declares an inductive type"}
Tek kurucusu olan tümevarımsal tipe **yapı** (structure) denir. Kurucunun argümanları yapının alanlarıdır ve her alanın bir adı ve bir tipi vardır. Her alan için Lean bir izdüşüm tanımlar: yapıdan alanın tipine giden bir fonksiyon.
:::

Lean, `F4.Point.mk` kurucusunu ve her alan için bir izdüşümü, yani `F4.Point.x` ve `F4.Point.y` izdüşümlerini oluşturur. Bir noktayı yazmanın üç yolu vardır: kurucuyla, açılı parantezlerle ya da alanların adlarıyla. Nokta gösteriminde `p.x`, `Point.x p` demektir.

```lean
namespace F4
def p₀ : Point := Point.mk 1 2
def p₁ : Point := ⟨3, -1⟩
def p₂ : Point := { x := 0, y := 5 }
example : p₀.x = 1 := rfl
example (p : Point) : p = ⟨p.x, p.y⟩ := rfl
end F4
```

Son satır `rfl` ile geçerlidir. Bir nokta, izdüşümlerinin geri verdiği noktayla aynıdır: bu, yapıların eta kuralıdır ve çekirdek bunu bir tanımsal eşitlik olarak kullanır. `@[ext]` özniteliğiyle Lean ayrıca alanları eşit olan iki yapının eşit olduğunu da ispatlar ve `ext` taktiği bu lemmayı kullanır.

```lean
namespace F4
@[ext] structure Vec2 where
  x : ℝ
  y : ℝ
#check Vec2.ext
end F4
```

```text
F4.Vec2.ext {x y : Vec2} : x.x = y.x → x.y = y.y → x = y
```

## Alanlardaki ispatlar

Bir alanın tipi `Prop` içinde olabilir. O zaman yapının her değeri bir ispat taşır ve ispat olmadan bir değer oluşturamazsınız.

```lean
namespace F4
structure Frac where
  num : ℤ
  den : ℕ
  den_pos : 0 < den
#print Frac
def half : Frac := ⟨1, 2, by norm_num⟩
end F4
```

```text
structure F4.Frac : Type
number of parameters: 0
fields:
  F4.Frac.num : ℤ
  F4.Frac.den : ℕ
  F4.Frac.den_pos : 0 < self.den
constructor:
  F4.Frac.mk (num : ℤ) (den : ℕ) (den_pos : 0 < den) : Frac
```

Üçüncü alanın tipi ikinciye bağlıdır: `self.den`, değerin kendisinin `den` alanıdır. Yani bir yapı, Bölüm 2'deki gibi, adları olan bağımlı bir ikilidir. @fig:cls-structure-box, `F4.Frac` yapısını Lean'in rasyonel sayılarının yanında çizer. `#print Rat` çıktısı iki veri alanı ve iki ispat gösterir:

```text
structure Rat : Type
number of parameters: 0
fields:
  Rat.num : ℤ
  Rat.den : ℕ :=
    1
  Rat.den_nz : self.den ≠ 0 := by
    decide
  Rat.reduced : self.num.natAbs.Coprime self.den := by
    decide
constructor:
  Rat.mk' (num : ℤ) (den : ℕ) (den_nz : den ≠ 0 := by decide) (reduced : num.natAbs.Coprime den := by decide) : ℚ
```

::: figure fig:cls-structure-box {fig=f4-cls-structure-box width=0.85}
Alan kutuları olarak iki yapı. Veri çizginin üstünde, ispatlar altındadır. `Rat` içinde `den` alanının varsayılan değeri `1`'dir. İki ispatın varsayılanı `by decide`'dır ve siz bunları yazmazsanız Lean onu çalıştırır.
:::

Bir `Rat` değeri en sade biçimdeki bir kesirdir, bu yüzden eşit iki rasyonel sayının alanları da eşittir. Mathlib'in `reduced` ispatını yapının içine koymasının nedeni budur: rasyonel sayıların eşitliği böylece alanların eşitliği olur ve bir program bunu test edebilir. İspatlar çalışma zamanında yer tutmaz, çünkü Lean derlerken önermelerin terimlerini siler.

## Bir yapıyı genişletmek

Bir yapı başka bir yapıyı genişletebilir. Üst yapının alanlarını alır ve Lean üst yapıya bir izdüşüm ekler.

```lean
namespace F4
structure Point3 extends Point where
  z : ℝ
def q : Point3 := { x := 1, y := 2, z := 3 }
#check q.x
#check q.toPoint
end F4
```

```text
q.x : ℝ
q.toPoint : Point
```

Bir yapı, ortak bir alanı olan iki üst yapıyı genişletebilir. O zaman bu alan bir kez görünür. @fig:cls-extends, Mathlib'in ilk karşılaştığı durumu gösterir: bir monoid, çarpması birleşmeli olan bir yarı gruptur ve aynı çarpma için bir birimi vardır.

```lean
namespace F4
structure Semigroup' (α : Type) where
  mul : α → α → α
  mul_assoc : ∀ a b c, mul (mul a b) c = mul a (mul b c)
structure Unital' (α : Type) where
  mul : α → α → α
  one : α
  one_mul : ∀ a, mul one a = a
  mul_one : ∀ a, mul a one = a
structure Monoid' (α : Type) extends Semigroup' α, Unital' α
#print Monoid'
end F4
```

```text
structure F4.Monoid' (α : Type) : Type
number of parameters: 1
parents:
  F4.Monoid'.toSemigroup' : Semigroup' α
  F4.Monoid'.toUnital' : Unital' α
fields:
  F4.Semigroup'.mul : α → α → α
  F4.Semigroup'.mul_assoc : ∀ (a b c : α), self.mul (self.mul a b) c = self.mul a (self.mul b c)
  F4.Unital'.one : α
  F4.Unital'.one_mul : ∀ (a : α), self.mul self.one a = a
  F4.Unital'.mul_one : ∀ (a : α), self.mul a self.one = a
constructor:
  F4.Monoid'.mk {α : Type} (toSemigroup' : Semigroup' α) (one : α) (one_mul : ∀ (a : α), toSemigroup'.mul one a = a)
    (mul_one : ∀ (a : α), toSemigroup'.mul a one = a) : Monoid' α
field notation resolution order:
  F4.Monoid', F4.Semigroup', F4.Unital'
```

::: figure fig:cls-extends {fig=f4-cls-extends width=0.9}
`Monoid'`, `Semigroup'` ve `Unital'` yapılarını genişletir. `mul` alanı iki üst yapıda da vardır ve `Monoid'` içinde bir kez görünür. Kurucu, bütün bir `Semigroup'` değerini ve `Unital'` yapısının onda bulunmayan alanlarını alır.
:::

İki üst yapıya aynı biçimde davranılmaz. Birinci üst yapı kurucunun bir alanıdır, bu yüzden `toSemigroup'` bir izdüşümdür. İkinci üst yapı birinciyle örtüşür, bu yüzden Lean onun diğer alanlarını saklar ve `toUnital'` fonksiyonunu, bu alanlardan bir `Unital'` değeri oluşturan bir fonksiyon olarak tanımlar. `one_mul` ve `mul_one` ispatları birinci üst yapının `mul` işlemi hakkında konuşur. Bu, bir yapıya giden iki yolun aynı değeri vermesi gereken Kısım 4.4'te önem kazanır.

::: check chk:cls-structures
1. `F4.Point` tipindeki $(2, 3)$ noktasını bu kısımdaki üç yolla yazın.
2. `example : (⟨1, 2⟩ : F4.Point).y = 2 := rfl` neden geçerlidir?
3. `den := 0` ile bir `F4.Frac` değeri oluşturabilir misiniz? Sizi ne engeller?
:::
