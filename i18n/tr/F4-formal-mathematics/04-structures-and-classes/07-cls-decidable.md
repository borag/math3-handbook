---
title: Karar verilebilir önermeler
source: content/F4-formal-mathematics/04-structures-and-classes/07-cls-decidable.md
source_hash: "cb8a91ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program bir Boolean değerine göre dallanabilir, ama bir önermeye göre dallanamaz. Lean'de `Prop` ve `Bool` farklı tiplerdir: bir önerme ispatların tipidir, bir Boolean ise iki değerden biridir. Yine de `if n % 2 = 0 then ... else ...` yazarsınız ve `if` sözcüğünden sonra bir önerme gelir. Bu kısım bunu mümkün kılan sınıfı ve hiçbir tip sınıfı örneği yokken ne olduğunu gösterir.

## Decidable sınıfı

```lean
#check @ite
#print Decidable
```

```text
@ite : {α : Sort u_1} → (c : Prop) → [h : Decidable c] → α → α → α
class Decidable (p : Prop) : Type
number of parameters: 1
fields:
  Decidable.decide : Bool
  Decidable.reflects_decide : (decide p).Reflects p
constructor:
  Decidable.intro {p : Prop} (decide : Bool) (reflects_decide : decide.Reflects p) : Decidable p
```

`ite` fonksiyonu Lean'deki `if` ifadesidir. Koşulu `c` bir önermedir ve `Decidable c` örneği alır. Bu örnek, `decide` adlı bir Boolean değeri ve bu Boolean değerinin `p`'yi yansıttığının ispatını taşır: `p` doğru olduğunda `true`, `p` yanlış olduğunda `false` olur. `if` bu Boolean değerine göre dallanır.

::: definition def:cls-decidable (Karar verilebilir önerme) {lean="none: the class Decidable of the core library"}
Bir $p$ önermesi, `Decidable p` örneği varsa **karar verilebilir** (decidable) olur: bir Boolean değeri ve bu değerin ancak ve ancak $p$ doğru ise `true` olduğunun ispatı. Bir yüklemin her değeri karar verilebilirse yüklem de karar verilebilirdir.
:::

Temel kütüphanede ve Mathlib'de, bir programın test edebileceği önermeler için örnekler vardır. Doğal sayıların eşitliği ve sıralaması karar verilebilirdir. Karar verilebilir önermelerin bağlaçları da öyledir:

```lean
#synth DecidableEq ℕ
#print instDecidableEqNat
#check @instDecidableAnd
#synth Decidable (3 < 5 ∧ 2 ∣ 8)
#synth Decidable (Nat.Prime 97)
```

```text
instDecidableEqNat
@[instance_reducible] def instDecidableEqNat : DecidableEq ℕ :=
Nat.decEq
@instDecidableAnd : {p q : Prop} → [dp : Decidable p] → [dq : Decidable q] → Decidable (p ∧ q)
instDecidableAnd
Nat.decidablePrime 97
```

`Nat.decEq`, iki doğal sayıyı karşılaştıran fonksiyondur. `instDecidableAnd` ise $p$ ve $q$ için verilen kararlardan $p \land q$ için bir karar üretir. Örnek arama, Kısım 4.4'teki modülü kurduğu gibi, bileşik bir önermenin kararını bu kurallardan kurar. @fig:cls-decidable bir önermeden bir Boolean değerine giden yolu gösterir.

::: figure fig:cls-decidable {fig=f4-cls-decidable width=1.0}
Bir önermeden bir Boolean değerine. Örnek arama bir `Decidable p` örneği verir. Bu örneğin `decide` alanı bir Boolean değeridir, ikinci alanı ise Boolean değerini `p`'ye bağlar. Bir `if` Boolean değerine göre dallanır. `decide` taktiği değerin `true` olduğunu kontrol eder ve `p` için bir ispat elde eder. `∀ x : ℝ, x = x` için arama başarısız olur ve iki adım da mümkün değildir.
:::

`decide` fonksiyonu karar verilebilir bir önermeyi bir Boolean değerine çevirir ve `#eval` bunu kendisi yapar:

```lean
#eval (10 : ℕ) ∣ 30
#eval decide ((7 : ℕ) < 3)
#eval decide (∃ n, n < 5 ∧ n * n = 9)
#eval decide (∀ n < 20, n * n ≠ 50)
def F4.parity (n : ℕ) : String := if n % 2 = 0 then "even" else "odd"
#eval F4.parity 7
```

```text
true
false
true
true
"odd"
```

Üçüncü ve dördüncü satırlarda niceleyiciler var. Bütün doğal sayılar üzerinde bir niceleyici genel olarak karar verilebilir değildir, ama sınırlı bir niceleyici karar verilebilirdir: örnek, sınırın altındaki her $n$ değerini test eder.

## decide taktiği

`decide` taktiği, karar verilebilir bir önermeyi hesaplayarak ispatlar. Tip sınıfı örneğinin Boolean değerini hesaplar ve bu değer `true` ise `reflects_decide` alanı bir ispat verir. `show_term` ile Lean, taktiğin ürettiği terimi yazdırır:

```lean
example : Nat.Prime 97 := by show_term decide
```

```text
Try this:
  [apply] exact of_decide_eq_true (id (Eq.refl true))
```

İspat, `true = true` olduğunun ispatı olan `Eq.refl true` terimidir. Çekirdek bunu `decide (Nat.Prime 97) = true` için bir ispat olarak kabul eder, çünkü iki taraf hesaplamayla eşittir. Sonra `of_decide_eq_true` lemması `Nat.Prime 97` sonucunu verir. Yani asallık testini, `Nat.decidablePrime` içindeki deneme bölmeleriyle birlikte, çekirdeğin kendisi çalıştırır. Çekirdek her adımı kontrol ettiği için bu güvenlidir. Büyük sayılarda yavaştır. Bölüm 3'te `native_decide` ile karşılaşmıştık: bu taktik çekirdek yerine derlenmiş kodu çalıştırır ve bir aksiyom ekler.

## Karar yokken

Gerçek sayıların eşitliği bir program tarafından karara bağlanamaz. Mathlib'de bir gerçek sayı, rasyonel sayıların Cauchy dizilerinden oluşan bir sınıftır. Hiçbir program iki dizinin aynı limite sahip olup olmadığını test edemez, çünkü sonsuz sayıda terime bakması gerekir. Bu yüzden örnek arama başarısız olur:

```text
#eval ∀ x : ℝ, x = x
```

```text
error: failed to synthesize
  Decidable (∀ (x : ℝ), x = x)

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

Yine de Mathlib, klasik mantıkla her önermenin karar verilebilir olduğunu belirtir:

```lean
#check @Classical.propDecidable
```

```text
Classical.propDecidable : (a : Prop) → Decidable a
```

Bu örnek seçim aksiyomunu kullanır. İçinde hiçbir program olmayan bir `Decidable p` değeri verir: Boolean değeri vardır ama onu hiçbir şey hesaplamaz. Mathlib `Real.decidableEq` örneğini bundan üretir. Bu yüzden gerçek sayılar üzerinde durumlara ayrılan bir tanım tip kontrolünden geçer ama çalıştırılamaz:

```text
def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1
```

```text
error: failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Real.decidableEq', which is 'noncomputable'
```

```lean
noncomputable def F4.g (x : ℝ) : ℕ := if x = 0 then 0 else 1
#check F4.g
```

```text
F4.g (x : ℝ) : ℕ
```

`noncomputable` sözcüğü Lean'e `F4.g` için kod üretmemesini söyler. Tanım yine bir fonksiyondur ve onun hakkında `F4.g 0 = 0` gibi olguları ispatlayabilirsiniz. Mathlib'deki analizin çoğu bu anlamda hesaplanamazdır. Karar verilebilir önermeler, matematikte ispatla hesaplamanın buluştuğu kısımdır ve `decide` taktiği orada çalışır.

::: check chk:cls-decidable
1. `Decidable p` örneğinin iki alanı nedir?
2. `#eval decide (∀ n < 20, n * n ≠ 50)` neden çalışır, ama bütün `ℕ` üzerinde bir niceleyici neden çalışmaz?
3. `def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1` neden başarısız olur ve `noncomputable` neyi değiştirir?
:::
