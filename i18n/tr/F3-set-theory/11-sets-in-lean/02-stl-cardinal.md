---
title: Tiplerin bölümü olarak kardinaller
source: content/F3-set-theory/11-sets-in-lean/02-stl-cardinal.md
source_hash: "2f6f2ecb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'da bir kümenin kardinali, bir başlangıç ordinalidir (@def:crd-cardinal). Mathlib başka bir yol izler ve bu yol Cantor'un kendi fikrine yakındır: kardinal, eşgüçlü tiplerin ortak yanıdır. Tipleri sınıflara ayırır ve bir tipin sınıfı onun kardinalidir. @fig:stl-cardinal-quotient bu sınıflardan üçünü gösteriyor.

::: figure fig:stl-cardinal-quotient {fig=f3-stl-cardinal-quotient width=0.9}
Tipler, denkliklerle sınıflara ayrılmıştır. Bir ovalin içindeki tipler arasında kesikli çizgilerle gösterilen denklikler vardır, bu yüzden aynı kardinale sahiptirler. Buradaki ovaller $2$, $\aleph_0$ ve $2^{\aleph_0}$ sınıflarıdır.
:::

## Evrenler

Tiplerin kendileri de terimdir, bu yüzden onların da tipleri vardır. Lean bunun için bir evren dizisi kullanır.

::: definition def:stl-universe-level (Evren düzeyi)
Lean'de her **evren düzeyi** (universe level) `u` için bir `Type u` evreni vardır. Düzeyler $0, 1, 2, \dots$ sayıları ve onların yerine geçen değişkenlerdir. Her evren bir sonrakinin içinde bir tiptir: `Type u : Type (u + 1)`. `Type u` içindeki bütün tipler üzerinde niceleme yapan bir tip `Type (u + 1)` içinde yaşar.
:::

`Type` diye de yazılan `Type 0` evreni, `ℕ`, `ℝ` ve `Set ℕ` gibi günlük matematiğin tiplerini barındırır. `Type u` evreninin kendisinin elemanı olmaması kuralı, ZFC'deki bütün kümelerin sınıfının bir küme olmaması kuralının işlevini görür. @fig:stl-universes ilk üç evreni gösteriyor.

::: figure fig:stl-universes {fig=f3-stl-universes width=0.85}
`Type 0`, `Type 1` ve `Type 2` evrenleri. Renkli tipler olan `Ordinal.{0}`, `Cardinal.{0}` ve `ZFSet.{0}`, `Type 0` içindeki bütün tiplerden kurulur, bu yüzden `Type 1` içinde yaşarlar.
:::

```lean
universe u v
open Cardinal

example : Type (u + 1) := Type u
example : Type (u + 1) := Cardinal.{u}
example (α : Type u) : Cardinal.{u} := #α
```

## Bir tipin kardinali

`α` tipinin kardinali `Cardinal.mk α` ile gösterilir ve `#α` diye yazılır.

::: proposition prop:stl-cardinal-quotient (Bölüm olarak kardinaller)
`Type u` içindeki `α` ve `β` tipleri için “`α ≃ β` denkliği vardır” bağıntısı bir denklik bağıntısıdır ve `Cardinal.{u}`, `Type u` evreninin bu bağıntıya göre bölümüdür. Yani ancak ve ancak `α` tipinden `β` tipine bire bir örten bir fonksiyon varsa $\#\alpha = \#\beta$ olur. `Cardinal.{u}` tipi `Type (u + 1)` içinde yaşar.
:::

::: proof
`α ≃ β` denkliği, tersiyle birlikte verilen bire bir örten bir fonksiyondur. Özdeşlik fonksiyonu bir denkliktir, bir denkliğin tersi de bir denkliktir ve iki denklik bileşke yapılabilir. Böylece bağıntı yansıyan, simetrik ve geçişkendir. Mathlib, `Cardinal.{u}` tipini `Type u` evreninin bu bağıntıya göre bölümü olarak, `#α` ifadesini de `α` tipinin sınıfı olarak tanımlar. İki sınıf, ancak ve ancak tipleri ilişkiliyse eşittir ve iddia budur. Bölüm, `Type u` içindeki bütün tiplerden kurulur, bu yüzden `Type (u + 1)` içinde yaşar.
:::

::: lean prop:stl-cardinal-quotient
:::

```lean
example (α β : Type) (e : α ≃ β) : #α = #β := mk_congr e
example (α β : Type) : #α = #β ↔ Nonempty (α ≃ β) := Cardinal.eq
example (n : ℕ) : #(Fin n) = n := mk_fin n
example : #ℕ = ℵ₀ := mk_nat
```

İkinci örnek @prop:stl-cardinal-quotient önermesidir. `Nonempty (α ≃ β)` ifadesi, hiçbirini adlandırmadan bir denkliğin var olduğunu söyler. `Fin n` tipinin $0, \dots, n - 1$ olmak üzere $n$ elemanı vardır, bu yüzden kardinali, kardinal olarak görülen $n$ doğal sayısıdır.

## Yükseltme

`Cardinal.{0}` içindeki bir kardinal ile `Cardinal.{1}` içindeki bir kardinalin tipleri farklıdır, bu yüzden Lean onları doğrudan karşılaştıramaz. `Cardinal.lift` dönüşümü bir kardinali daha yüksek bir evrene taşır. `#α` ifadesini, `α` tipinin daha yüksek evrendeki bir kopyası olan `ULift α` tipinin kardinaline gönderir.

```lean
example (α : Type u) : Cardinal.lift.{v} #α = #(ULift.{v} α) := (mk_uLift α).symm
example (α : Type u) (β : Type v) :
    Cardinal.lift.{v} #α = Cardinal.lift.{u} #β ↔ Nonempty (α ≃ β) := lift_mk_eq'
example : Cardinal.lift.{1} ℵ₀ = ℵ₀ := lift_aleph0
```

İkinci örnek iki evrendeki tipleri karşılaştırır: iki kardinali de ortak bir evrene yükseltin. Üçüncü örnek, $\aleph_0$ sayısının her evrende aynı olduğunu söyler.

## Kardinalleri karşılaştırmak

```lean
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) := Function.Embedding.total α β
example (a b : Cardinal) : a ≤ b ∨ b ≤ a := le_total a b
```

Mathlib, `α` tipinden `β` tipine bire bir bir fonksiyon olduğunda $\#\alpha \le \#\beta$ diyerek kardinalleri sıralar. İlk örnek Schröder-Bernstein teoremidir, bu yüzden bu sıralama ters simetriktir. İkincisi kümelerin karşılaştırılabilirliğidir ve bunun için seçim gerekir (@thm:cho-equivalence). Seçimle birlikte, üçüncü örneğin söylediği gibi kardinaller üzerindeki sıralama tamdır.

::: check chk:stl-cardinal
1. `Cardinal.{2}` hangi evrende yaşar?
2. Lean neden `#ℕ = #(ULift.{1} ℕ)` ifadesini iki tarafı olduğu gibi bırakarak yazamaz?
3. Bu kısmın hangi teoremi seçimi kullanır?
:::
