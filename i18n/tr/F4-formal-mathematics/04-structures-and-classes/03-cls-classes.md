---
title: Tip sınıfları
source: content/F4-formal-mathematics/04-structures-and-classes/03-cls-classes.md
source_hash: "739ca7d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`a + b` ifadesini doğal sayılar, tam sayılar, gerçek sayılar, vektörler ve matrisler için yazarsınız ve toplama her seferinde başka bir fonksiyondur. Lean doğru fonksiyonu `a` ve `b` tiplerinden seçer. Bu mekanizmanın adı tip sınıfıdır: değerlerini Lean'in kendisinin bulduğu bir yapı.

## Sınıflar ve örnekler

```lean
namespace F4
class Double (α : Type) where
  double : α → α
instance : Double ℕ where
  double n := 2 * n
instance : Double String where
  double s := s ++ s
#eval Double.double 21
#eval Double.double "ab"
end F4
```

```text
42
"abab"
```

::: definition def:cls-type-class (Tip sınıfı) {lean="none: a command of Lean that declares a structure"}
`structure` yerine `class` ile tanımlanan yapıya **tip sınıfı** (type class) denir. Sınıfın izdüşümleri, yapının değerini köşeli parantezle yazılan bir örnek argümanı olarak alır ve bu argümanı Lean kendisi doldurur.
:::

::: definition def:cls-instance (Örnek) {lean="none: a command of Lean that declares a value"}
`instance` ile tanımlanan, `C α` tipindeki bir değere `C` sınıfı için **örnek** (instance) denir. Lean örnekleri bir tabloda tutar ve her örnek argümanını doldurmak için bu tabloda arama yapar.
:::

`Double.double` izdüşümünün köşeli parantez içinde bir sınıf değeri argümanı vardır:

```lean
namespace F4
#check @Double.double
def quad {α : Type} [Double α] (a : α) : α := Double.double (Double.double a)
#eval quad 5
end F4
```

```text
@Double.double : {α : Type} → [self : Double α] → α → α
20
```

`quad` gibi bir fonksiyon, örneği olan her tip için çalışır. `[Double α]` argümanı şunu söyler: çağıran bunu vermez, Lean bulur. `quad 5` için Lean `α` tipinin `ℕ` olduğunu görür ve tabloda `Double ℕ` tipinde bir değer arar. Hiçbiri yoksa bir hata bildirir:

```text
error: failed to synthesize instance of type class
  Double Float

Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
```

Bir sınıf ispatlar da tutabilir. Mathlib'in çoğu sınıfı, Kısım 4.1'deki yapıların yaptığı gibi, işlemleri ve onlarla ilgili aksiyomları tutar. Yapıdan tek farkı, değeri Lean'in bulmasıdır.

## Sınıflar aracılığıyla gösterim

Lean'deki `+`, bir sınıfın fonksiyonu için bir gösterimdir. `pp.notation false` ile Lean bu fonksiyonu gösterir, `pp.explicit true` ile de örnekleri gösterir:

```lean
set_option pp.notation false in
#check fun a b : ℕ => a + b
set_option pp.explicit true in
#check fun a b : ℕ => a + b
```

```text
fun a b => HAdd.hAdd a b : Nat → Nat → Nat
fun a b => @HAdd.hAdd Nat Nat Nat (@instHAdd Nat instAddNat) a b : Nat → Nat → Nat
```

@fig:cls-notation, `a + b` ifadesini doğal sayıların toplamasına kadar izler. `HAdd α β γ`, bir `α` ile bir `β` değerinin toplamının `γ` içinde sonuç verdiği toplama sınıfıdır. Bu sınıf, bir nokta ile bir vektör gibi iki farklı tipin toplamına izin verir. `instHAdd` örneği bir `Add α` değerinden bir `HAdd α α α` üretir ve `instAddNat`, temel kütüphanenin `Add ℕ` örneğidir. Alanı Bölüm 2'deki `Nat.add` fonksiyonudur.

::: figure fig:cls-notation {fig=f4-cls-notation width=1.0}
`a + b` ifadesinden `Nat.add a b` ifadesine giden yol. Gösterim `HAdd.hAdd a b` verir. Örnek arama, `HAdd ℕ ℕ ℕ` argümanını `instHAdd` ile doldurur. Bunun için bir `Add ℕ` gerekir ve tablo `instAddNat` verir. Örnekleri açınca Bölüm 2'deki fonksiyon elde edilir.
:::

Böylece kendi tipinize `Add` örneğiyle bir `+` kazandırırsınız. İşte Kısım 4.1'deki noktalar için:

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
instance : Add Point where
  add p q := ⟨p.x + q.x, p.y + q.y⟩
instance : Zero Point where
  zero := ⟨0, 0⟩
example (p q : Point) : (p + q).x = p.x + q.x := rfl
end F4
```

İspat `rfl`'dir: `p + q` örnekler aracılığıyla anonim kurucuya açılır ve onun `x` izdüşümü `p.x + q.x` olur.

## Sayı terimleri ve varsayılan örnekler

Bir sayı terimi de bir gösterimdir. `(2 : ℝ)`, `OfNat ℝ 2` sınıfının bir örneğiyle birlikte `OfNat.ofNat 2` ifadesidir:

```lean
set_option pp.explicit true in
#check (2 : ℝ)
```

```text
@OfNat.ofNat Real (nat_lit 2) (@instOfNatAtLeastTwo Real (nat_lit 2) Real.instNatCast ⋯) : Real
```

Bir sayı teriminin tipini hiçbir şey belirlemiyorsa Lean varsayılan bir örnek kullanır ve sayı terimleri için varsayılan `ℕ`'dir:

```lean
#check 2
#check 2 + 2
#check fun n => n + 1
#check (1 : ℝ) + 2
```

```text
2 : ℕ
2 + 2 : ℕ
fun n => n + 1 : ℕ → ℕ
1 + 2 : ℝ
```

Son satırda `1`'in tipi belirlidir ve `2`, `HAdd` aracılığıyla aynı tipi alır. Tipsiz bir sayı terimi, sürprizlerin sık görülen bir nedenidir. Aşağıdaki önermede sayılar doğal sayılardır ve `ℕ` üzerinde çıkarma `0`'da durduğu için önerme doğrudur:

```lean
example : 2 - 3 = 0 := rfl
```

::: check chk:cls-classes
1. `def quad {α : Type} [Double α] (a : α)` tanımında çağıran hangi argümanları verir, hangilerini Lean bulur?
2. Lean `#eval F4.quad (1.5 : Float)` için ne bildirir ve neden?
3. Başka hiçbir şey belirlemiyorsa `fun x => x * 3 + 1` ifadesinde `x`'in tipi nedir?
:::
