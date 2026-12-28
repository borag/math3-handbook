---
title: Bölüm tipleri
source: content/F4-formal-mathematics/08-sets-functions-quotients/06-sfq-quotients.md
source_hash: "37724bf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Kısım 6.5, bir denklik bağıntısının $A/{\sim}$ bölüm kümesini kurdu (@def:quotient-set). Bu kümenin elemanları sınıflardır. Bu küme üzerindeki bir fonksiyon, denk elemanlarda aynı değeri verirse iyi tanımlıdır (@prop:well-defined-quotient-map). Lean'de bir sınıf, elemanlardan oluşan bir küme değildir. Bölüm kümesinin karşılığı yeni bir tiptir ve çekirdek bu tipi dört sabitle verir. Bu kısım bu sabitleri gösterir ve onlarla $n$ modülünde tam sayıları ve rasyonel sayıları kurar.

## Setoidler ve bölüm tipleri

::: definition def:sfq-setoid (Setoid) {lean="none: the class Setoid of Lean core"}
`α` tipi üzerinde bir **setoid**, bir `s : Setoid α` terimidir. Bu terim bir `s.r : α → α → Prop` bağıntısını ve bunun bir denklik bağıntısı olduğunu gösteren bir `s.iseqv` ispatını tutar. `a b : α` için `a ≈ b` gösterimi `s.r a b` anlamına gelir.
:::

::: definition def:sfq-quotient-type (Bölüm tipi) {lean="none: the constants Quot and Quotient of Lean core"}
`α` üzerindeki bir `s` setoidi için **bölüm tipi** (quotient type) `Quotient s`, bir `Quotient.mk s : α → Quotient s` dönüşümü olan bir tiptir. `a b : α` için `Quotient.sound` kuralı, `a ≈ b` önermesinden `Quotient.mk s a = Quotient.mk s b` sonucunu verir.
:::

`Quotient.mk s a` terimi F1'deki $[a]$ sınıfının yerini tutar ve `⟦a⟧` diye de yazılır. `Quotient.sound` kuralı, denk elemanların eşit sınıflar verdiğini söyler. Karşıtı `Quotient.exact` da geçerlidir: `⟦a⟧ = ⟦b⟧` önermesinden `a ≈ b` sonucunu verir. Tanımların altında `Quotient s`, `Quot s.r` tipidir ve `Quot` tipi çekirdeğin ilkellerinden biridir:

```lean
#print Quot
#check @Quot.mk
#check @Quot.ind
#print Quot.lift
#check @Quot.sound
```

```text
Quotient primitive Quot.{u} : {α : Sort u} → (α → α → Prop) → Sort u
@Quot.mk : {α : Sort u_1} → (r : α → α → Prop) → α → Quot r
@Quot.ind : ∀ {α : Sort u_1} {r : α → α → Prop} {β : Quot r → Prop}, (∀ (a : α), β (Quot.mk r a)) → ∀ (q : Quot r), β q
Quotient primitive Quot.lift.{u, v} : {α : Sort u} →
  {r : α → α → Prop} → {β : Sort v} → (f : α → β) → (∀ (a b : α), r a b → f a = f b) → Quot r → β
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
```

İlk dördü bir hesaplama kuralı olan sabitlerdir ve Lean onları bölüm tipleriyle birlikte ekler. Beşincisi olan `Quot.sound` bir aksiyomdur: Kısım 3.7'deki üç aksiyomdan biridir (@def:tac-standard-axioms). `Quot.ind`, bölüm tipinin her teriminin bir `Quot.mk r a` sınıfı olduğunu söyler. Böylece bütün sınıfların bir özelliği, bütün elemanların bir özelliğinden çıkar.

## Bir bölüm tipi üzerindeki fonksiyonlar

::: definition def:sfq-quotient-lift (Bölüme yükseltme) {lean="none: the constant Quotient.lift of Lean core"}
`s`, `α` üzerinde bir setoid olsun, `f : α → β` olsun ve `h`, `∀ a b, a ≈ b → f a = f b` önermesini ispatlasın. O zaman **bölüme yükseltme** (quotient lift) `Quotient.lift f h : Quotient s → β`, her `a` için `Quotient.lift f h ⟦a⟧ = f a` olan dönüşümdür.
:::

`h` ispatı, `f` fonksiyonunun sınıflar üzerinde iyi tanımlı olması koşuludur. Lean dönüşümü vermeden önce bunu ister. Bu yüzden bir bölüm tipi üzerinde iyi tanımlı olmayan bir fonksiyon hiç yazılamaz. @fig:sfq-quotient-lift dönüşümlerin üçgenini gösteriyor.

::: figure fig:sfq-quotient-lift {fig=f4-sfq-quotient-lift width=1.0}
Bir bölüm tipi üzerinde bir fonksiyon. `α` tipi, `s` setoidinin üç sınıfına bölünür ve `Quotient.mk` her elemanı kendi sınıfına gönderir. `f` dönüşümü her sınıf üzerinde sabittir. Yükseltme her sınıfı ortak değere gönderir ve üçgen değişmelidir: önce `Quotient.mk`, sonra yükseltme uygulanırsa `f` elde edilir.
:::

::: theorem thm:sfq-lift (Bölüm tipinin evrensel özelliği)
`f : α → β`, `s` setoidinin sınıfları üzerinde sabit olsun. O zaman `g ⟦a⟧ = f a` eşitliğini her `a : α` için sağlayan tek bir `g : Quotient s → β` vardır.
:::

::: proof
Varlık: `g = Quotient.lift f h` alınır ve `g ⟦a⟧ = f a`, yükseltmenin hesaplama kuralından gelir. Teklik: `g` bu özelliğe sahip olsun. Fonksiyon genişlemesi gereğince, her `q` için `g` ile yükseltmenin `q` noktasında aynı değeri aldığını göstermek yeterlidir. `Quot.ind` ile bunu her `⟦a⟧` için göstermek yeterlidir. Orada ikisi de `f a` olur.
:::

::: lean thm:sfq-lift
:::

Teklik ispatı Lean'de üç satırdır:

```lean
theorem F4.lift_unique {α β : Type} (s : Setoid α) (f : α → β)
    (h : ∀ a b, a ≈ b → f a = f b) (g : Quotient s → β)
    (hg : ∀ a, g (Quotient.mk s a) = f a) : g = Quotient.lift f h := by
  funext q
  induction q using Quotient.ind with
  | _ a => exact hg a
```

`#print axioms F4.lift_unique` çıktısı `[Quot.sound]` verir. Aksiyom, Kısım 8.7'nin açıkladığı gibi `funext`'ten gelir.

## $n$ modülünde tam sayılar

İşte F1'in @ex:rel-integers-mod-n örneği Lean'de. Bağıntı, kalanların eşitliğidir ve @prop:pc-same-remainder gereğince bu, $n$ modülünde denkliktir:

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a
```

`iseqv` ispatı yansıma, simetri ve geçişkenliği verir. Her biri `=` bağıntısının aynı özelliğinden gelir. @fig:sfq-zmod, $n = 5$ için sınıfları çiziyor.

::: figure fig:sfq-zmod {fig=f4-sfq-zmod width=0.6}
$-5$'ten $9$'a kadar olan tam sayılar, her beş sayıda bir kez dönen bir sarmal üzerinde. Aynı ışın üzerindeki sayıların 5 modülünde kalanı aynıdır. Bu yüzden her ışın `F4.modRel 5` bağıntısının bir sınıfıdır. `⟦2⟧` sınıfı $-3$, $2$ ve $7$'yi içerir.
:::

Bir sınıfın negatifi, negatifin sınıfıdır. `fun a => F4.Mod.mk n (-a)` fonksiyonunu yükseltmek için, denk sayıların negatiflerinin de denk olduğunu ispatlayın:

```lean
def F4.Mod.neg {n : ℤ} : F4.Mod n → F4.Mod n :=
  Quotient.lift (fun a => F4.Mod.mk n (-a)) (by
    intro a b h
    apply Quotient.sound
    exact Int.ModEq.neg h)

example : F4.Mod.neg (F4.Mod.mk 5 2) = F4.Mod.mk 5 3 := Quotient.sound rfl
example (n a : ℤ) : F4.Mod.neg (F4.Mod.mk n a) = F4.Mod.mk n (-a) := rfl
```

`apply Quotient.sound` işleminden sonra hedef `-a ≈ -b` olur, yani `-a % n = -b % n`. Bu, `Int.ModEq` tanımına göre `Int.ModEq n (-a) (-b)` önermesidir. Bu yüzden `Int.ModEq.neg` lemması onu kapatır. İlk örnek `Quotient.sound` ister, çünkü `⟦-2⟧` ile `⟦3⟧` yalnızca bağıntı yoluyla eşittir. İkincisi `rfl` ile sağlanır: yükseltme bir sınıf üzerinde hesaplanır. Toplama gibi iki sınıfın fonksiyonu için Lean'de `Quotient.lift₂` vardır ve @exr:sfq-mod-add bunu ister.

İyi tanımlı olmayan fonksiyonlar da vardır. `ℤ` üzerindeki `fun a => a` dönüşümü sınıflar üzerinde sabit değildir ve `Quotient.lift` için gereken ispat, yanlış olan `a % n = b % n → a = b` önermesinin ispatı olurdu. Bu, F1'in @ex:rel-not-well-defined örneğindeki durumdur. Her sınıftan bir eleman seçen bir dönüşüm, sınıfın bütün üyeleri için aynı elemanı seçmelidir. `fun a => a % n` kalan fonksiyonu bunu yapar ve yükseltilir.

Mathlib, $n$ modülünde tam sayıları bu yolla tanımlamaz. `ZMod n` tipini durumlara ayırarak tanımlar:

```lean
#print ZMod
```

```text
def ZMod : ℕ → Type :=
fun x =>
  match x with
  | 0 => ℤ
  | n.succ => Fin (n + 1)
```

Yani `ZMod 5`, 5 modülünde aritmetiği olan `Fin 5` tipidir ve hesaplanır: `#eval (3 : ZMod 5) + 4` çıktısı `2` verir. Bölüm tipiyle yapılan kurulum ile `ZMod n` tipi bir paketli eşlemeyle bağlanır: Mathlib'de `Int.quotientZMultiplesNatEquivZMod` vardır ve bu, `ℤ` tipinin $n$'nin katlarına göre bölüm tipini `ZMod n` ile özdeşleştirir. Bizim bölüm tipimizden `ZMod n` tipine giden dönüşüm de bir yükseltmedir:

```lean
def F4.Mod.toZMod (n : ℕ) : F4.Mod n → ZMod n :=
  Quotient.lift (fun a => (a : ZMod n)) (by
    intro a b h
    exact (ZMod.intCast_eq_intCast_iff' a b n).2 h)
```

## Rasyonel sayılar

F1 rasyonel sayıları ikililerin sınıfları olarak kurdu (@def:rat-pair). Lean'de ikinci bileşeni sıfırdan farklı bir ikili bir yapıdır ve bağıntı çapraz çarpımdır:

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
```

Geçişkenlik ispatı F1'deki ispattır: çarpın, birleştirin ve sıfırdan farklı `q.den` ifadesini `mul_right_cancel₀` ile sadeleştirin. “Birleştirin” adımı tek bir `linear_combination` ile yapılır (Kısım 7.3). @fig:sfq-rationals sınıfları doğrular olarak gösteriyor.

::: figure fig:sfq-rationals {fig=f4-sfq-rationals width=0.6}
`F4.Frac` tipinin `⟨a, b, _⟩` ikilileri, $(b, a)$ noktalarında çizilmiştir. İki ikilinin noktaları orijinden geçen bir doğru üzerindeyse `F4.fracRel` ile bağıntılıdır. Bu yüzden her doğru `F4.Q` tipinin bir sınıfıdır. $1/2$, $2$ ve $-1$ sınıflarının doğruları çizilmiştir. Hiçbir ikili kesikli düşey eksen üzerinde değildir, çünkü `den_ne` $b = 0$ durumunu dışarıda bırakır.
:::

Bir kesrin Mathlib'deki rasyonel sayı olarak değeri iyi tanımlıdır ve ispat paydaları yok eder:

```lean
def F4.Q.toRat : F4.Q → ℚ :=
  Quotient.lift (fun p => (p.num : ℚ) / p.den) (by
    intro p q h
    have h' : p.num * q.den = q.num * p.den := h
    have hp : (p.den : ℚ) ≠ 0 := by exact_mod_cast p.den_ne
    have hq : (q.den : ℚ) ≠ 0 := by exact_mod_cast q.den_ne
    rw [div_eq_div_iff hp hq]
    exact_mod_cast h')
```

Pay iyi tanımlı değildir. $(1, 2)$ ve $(2, 4)$ ikilileri bağıntılıdır ve payları farklıdır:

```lean
example : ¬ ∀ p q : F4.Frac, F4.fracRel.r p q → p.num = q.num := by
  intro h
  have := h ⟨1, 2, by norm_num⟩ ⟨2, 4, by norm_num⟩
    (by show (1 : ℤ) * 4 = 2 * 2; norm_num)
  norm_num at this
```

Mathlib'in `ℚ` tipi bu bölüm tipi değildir. En sade biçimde ve pozitif paydalı bir kesir tutan bir yapıdır. Bu yüzden her rasyonel sayının tek bir gösterimi vardır (F1'in @prop:nq-lowest-terms önermesi). Böyle bir tipte eşitlik, alanların eşitliğidir ve bir program bunu test edebilir. Bir kurulumun var olduğunu ispatlamak için bölüm tipi doğru araçtır. Hesaplama için ise çoğu zaman bir normal biçim daha iyidir.

## Çoklu kümeler

Kısım 8.4, `Multiset α` tanımını `Quotient (List.isSetoid α)` olarak yazdırdı: bağıntı `List.Perm`, yani “bir permütasyonudur”. Böylece çoklu küme üzerindeki bir fonksiyon, sıraya bağlı olmayan bir liste fonksiyonudur. Toplam böyle bir fonksiyondur:

```lean
def F4.msum : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.sum) (by
    intro l₁ l₂ h
    exact List.Perm.sum_eq h)

example : F4.msum ([3, 1, 4] : Multiset ℕ) = 8 := rfl
example : ([3, 1, 4] : Multiset ℕ) = [4, 3, 1] := by decide
```

`List.Perm.sum_eq` ispatı, bir permütasyonun toplamı değiştirmediğini söyler. İlk örnek `rfl` ile hesaplanır, çünkü yükseltme bir sınıf üzerinde hesaplanır. İkincisi karar verilebilirdir, çünkü Mathlib iki listenin birbirinin permütasyonu olup olmadığına karar verir.

::: check chk:sfq-quotients
1. `Quotient.sound` ile `Quotient.exact` arasındaki fark nedir?
2. `Quotient.lift (fun a => a)` neden bir `F4.Mod 5 → ℤ` dönüşümü vermez? Hangi `ℤ → ℤ` dönüşümü yükseltilir ve her sınıfı kendi elemanlarından birine gönderir?
3. `fun p : F4.Frac => p.den` paydası `F4.Q` üzerinde iyi tanımlı mı? Bir gerekçe verin.
:::
