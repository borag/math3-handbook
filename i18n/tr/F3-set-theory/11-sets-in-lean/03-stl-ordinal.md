---
title: İyi sıralamaların bölümü olarak ordinaller
source: content/F3-set-theory/11-sets-in-lean/03-stl-ordinal.md
source_hash: "ceaa9ffd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib ordinalleri kardinalleri kurduğu gibi kurar ve Bölüm 3'ün sıra tiplerini tanımlama biçimini (@def:wo-order-type) izler. Bir ordinal, izomorf iyi sıralamaların ortak olarak sahip olduğu şeydir.

## Bir iyi sıralamanın tipi

Bir `α` tipi üzerindeki iyi sıralama, `IsWellOrder α r` örneğine sahip bir `r` bağıntısıdır. Onun ordinali `Ordinal.type r` ile gösterilir.

::: proposition prop:stl-ordinal-quotient (Bölüm olarak ordinaller)
`Type u` içindeki `α` üzerinde `r` ve `β` üzerinde `s` iyi sıralamaları, ancak ve ancak bir sıra izomorfizması `r ≃r s` varsa aynı ordinale sahiptir. `Ordinal.{u}` tipi, `Type u` içindeki iyi sıralamaların sıra izomorfizmasına göre bölümüdür ve `Type (u + 1)` içinde yer alır.
:::

::: proof
İyi sıralamaların izomorfizması, tiplerin denkliklerinde olduğu gibi yansıyan, simetrik ve geçişkendir. Mathlib, `Ordinal.{u}` tipini bu bağıntıya göre bölüm olarak, `type r` değerini de `r` sıralamasının sınıfı olarak tanımlar. İki sınıf ancak ve ancak iyi sıralamaları izomorfsa eşittir. Bölüm, `Type u` içindeki bütün tiplerden kurulur, bu yüzden `Type (u + 1)` içinde yer alır.
:::

::: lean prop:stl-ordinal-quotient
:::

```lean
open Ordinal

example {α : Type} (r : α → α → Prop) [IsWellOrder α r] : Ordinal.{0} := type r
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type r = type s ↔ Nonempty (r ≃r s) := type_eq
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt
```

İkinci örnek @prop:stl-ordinal-quotient önermesidir. Üçüncüsü, $\mathbb{N}$ üzerindeki olağan sıranın tipinin $\omega$ olduğunu söyler.

## Başlangıç dilimleri

Bölüm 3'te her ordinal, kendinden küçük ordinallerin kümesidir ve bir iyi sıralamanın $a$ elemanı, $a$'nın altındaki dilimin sıra tipini verir. Mathlib bu ordinale `typein r a` der. `enum r` dönüşümü ters yöne gider: `type r` altındaki bir ordinali, o yerdeki elemana götürür.

```lean
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r := typein_lt_type r a
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a b : α) :
    typein r a < typein r b ↔ r a b := typein_lt_typein r
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (o : Ordinal) (h : o < type r) :
    typein r (enum r ⟨o, h⟩) = o := typein_enum r h
```

İlk örnek, @prop:wo-no-segment-iso önermesinde olduğu gibi, bir öz başlangıç diliminin daha küçük bir tipe sahip olduğunu söyler. İkincisi, `typein r` dönüşümünün `r` sıralamasının ordinallere bir gömmesi olduğunu, üçüncüsü ise `enum r` dönüşümünün onun tersi olduğunu söyler.

## Burali-Forti paradoksu

ZFC içinde ordinaller bir küme oluşturmaz (@thm:wo-burali-forti). Lean içinde `Type 0` ordinalleri `Ordinal.{0}` adlı bir tip oluşturur, ama bu tip `Type 1` içinde yer alır. Paradoks, evrenler hakkında bir önermeye dönüşür. Bir tip, `Type u` içindeki bir tipe denkse `Small.{u}` olur.

::: proposition prop:stl-not-small (Lean içinde Burali-Forti)
`Ordinal.{u}` tipi, `Type u` içindeki hiçbir tipe denk değildir.
:::

::: proof
`e : Ordinal.{u} ≃ α` olsun ve `α`, `Type u` içinde olsun. Ordinallerin sıralamasını `e` boyunca `α` üzerine taşıyalım. Bu, `α` üzerinde bir iyi sıralama verir. Böylece `Ordinal.{u}` içinde, `Ordinal.{u}` tipinin bütün ordinallerinin tipi olan bir $o$ ordinali elde ederiz. $o$'dan küçük ordinaller bu sıralamanın bir öz başlangıç dilimini oluşturur ve onun tipi, @thm:wo-burali-forti ispatında olduğu gibi, $o$'nun kendisidir. Yani sıralama, kendisinin bir öz başlangıç dilimine izomorftur ve @prop:wo-no-segment-iso bunu yasaklar.
:::

::: lean prop:stl-not-small
:::

```lean
example : Type 1 := Ordinal.{0}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Ordinal.univ.{0, 1} = type ((· < ·) : Ordinal.{0} → Ordinal.{0} → Prop) :=
  type_lt_ordinal.symm
example (c : Cardinal.{0}) : Cardinal.lift.{1} c < Cardinal.univ.{0, 1} := Cardinal.lift_lt_univ c
```

İkinci örnek, $u = 0$ için @prop:stl-not-small önermesidir. Son iki örnek, `Ordinal.{0}` tipinin tamamının sıralamasına `Type 1` içinden bakar. Bu sıralamanın tipi, `Ordinal.univ.{0, 1}` adlı, `Ordinal.{1}` içindeki bir ordinaldir. Aynı biçimde `Cardinal.{1}` içindeki `Cardinal.univ.{0, 1}` kardinali, `Cardinal.{0}` tipinin kardinalidir ve `Cardinal.{0}` içindeki her kardinal, `Cardinal.{1}` içine taşındığında onun altında yer alır. Bölüm 3'ün ispatı bir çelişki buldu; Lean ise bunun yerine daha büyük bir evren bulur.

::: check chk:stl-ordinal
1. `type ((· < ·) : Fin 5 → Fin 5 → Prop)` nedir?
2. `Small.{0} α` bir `α` tipi hakkında ne söyler?
3. `Ordinal.univ.{0, 1}` hangi evrende, `Ordinal.{0}` hangi evrende yer alır?
:::
