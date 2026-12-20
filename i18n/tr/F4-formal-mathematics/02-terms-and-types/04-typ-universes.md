---
title: Evrenler
source: content/F4-formal-mathematics/02-terms-and-types/04-typ-universes.md
source_hash: "615eed08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her terimin bir tipi vardır ve bir tip de bir terimdir. Yani bir tipin de bir tipi vardır. Bu kısım tiplerin tiplerinin ne olduğunu ve tüm tiplerin tipi olan bir tipin neden bulunmadığını anlatır.

## Tiplerin tipleri

@sec:typ-terms kısmında `#check ℕ` komutunun cevabı `ℕ : Type` idi. `Type` tipi, gündelik nesnelerin tiplerini tutar: `ℕ`, `ℝ`, `Bool`, `List ℕ`, `ℕ → ℝ`. Ama `Type` de bir terimdir.

```lean
#check Type
#check Type 1
#check Prop
#check Type → Type
#check List
```

```text
Type : Type 1
Type 1 : Type 2
Prop : Type
Type → Type : Type 1
List.{u} (α : Type u) : Type u
```

::: definition def:typ-universe (Evren) {lean="none: the universes Sort u are primitives of the type theory"}
Terimleri tipler olan bir tipe **evren** (universe) denir. Lean'de her $u = 0, 1, 2, \dots$ düzeyi için bir tane olmak üzere `Sort u` evrenleri vardır ve `Sort u : Sort (u + 1)` olur. `Sort 0` evreni `Prop` diye, `Sort (u + 1)` evreni `Type u` diye yazılır. Yani `Type`, `Type 0` demektir ve bu da `Sort 1`'dir.
:::

@fig:typ-universe-ladder evrenleri bir yığın olarak çiziyor. Her evren, üstündeki evrenin bir terimidir. `Type → Type` fonksiyon tipi, `Type` düzeyinin bir üstünde yer alır, çünkü tipleri alan fonksiyonların tipidir. `List` tanımı, herhangi bir `Type u` evreninden bir `α` tipi alır ve aynı evrende bir tip verir. `u` adı bir *evren değişkenidir* ve `List.{u}` bunu gösterir.

::: figure fig:typ-universe-ladder {fig=f4-typ-universe-ladder width=1.0}
Lean'in evrenleri, bantlardan oluşan bir yığın olarak. Her bant bir evrendir ve adı solda yazılıdır: `Prop` evreni `Sort 0`, `Type` evreni `Sort 1` ve böyle devam eder. `Prop` bandı `2 + 2 = 4` ve `∀ n : ℕ, n + 0 = n` önermelerini, altında da bunların ispatlarını tutar. `Type` bandı `ℕ`, `ℝ` ve `ℕ → ℝ` tiplerini, altında da `3` ve `2.5` terimlerini tutar. Kesikli bir çizgi her bant adını, o adı bir terim olarak tutan üstteki banda bağlar.
:::

## Prop

En alttaki evren olan `Prop`, **önermeler tipi**dir (type of propositions). Terimleri `2 + 2 = 4`, `∀ n : ℕ, n + 0 = n` ve `False` gibi önermelerdir. Bir önerme bir tiptir ve terimleri onun ispatlarıdır. Böylece üç düzey vardır: bir `h` ispatı, onun ispatladığı `p` önermesi ve `Prop`.

```lean
example : Prop := 2 + 2 = 4
example : 2 + 2 = 4 := rfl
#check (rfl : 2 + 2 = 4)
```

```text
rfl : 2 + 2 = 2 + 2
```

İlk satır `Prop` tipinin bir terimini, yani önermeyi verir. İkinci satır önermenin bir terimini, yani bir ispatı verir. Üçüncü satır `rfl` teriminin tipini `2 + 2 = 2 + 2` olarak yazdırır, çünkü `rfl`, `a = a` önermesini ispatlar. Lean bunu `2 + 2 = 4` için kabul eder, çünkü `4` ile `2 + 2` aynı değere hesaplanır (@sec:typ-defeq). Bir sonraki kısım mantığın her bağlacını bu biçimde okur. `Prop`, `Type`'tan iki kuralla ayrılır. Değerleri `Prop` içinde olan bir fonksiyon tipi, argümanı nereden gelirse gelsin yine `Prop` içindedir: `∀ α : Type, α = α` tüm tipler üzerinde niceleme yapsa da bir önermedir. Ayrıca aynı önermenin iki ispatı eşittir (@prop:typ-proof-irrelevance).

## Tüm tiplerin tipi yok

Neden `Type : Type` olan tek bir `Type` evreni olmasın? O zaman her tip onun içinde olurdu ve yığının tek bir düzeyi olurdu. Martin-Löf'ün 1971 tarihli ilk tip teorisinde bu kural vardı. Girard 1972'de teorinin bu durumda tutarsız olduğunu gösterdi: `False` tipinde bir terim vardır. Bu akıl yürütme, tüm iyi sıralamaların topluluğuna ilişkin Burali-Forti paradoksunu izler. Bu paradoks, kendisinin elemanı olmayan tüm kümelerin kümesine ilişkin Russell paradoksunun yakın akrabasıdır.

::: proposition prop:typ-no-type-in-type (Tüm tiplerin tipi yok) {lean="none: a fact about type theories, not a statement inside Lean"}
Bağımlı fonksiyon tipleri ve `U : U` olan bir `U` evreni içeren bir tip teorisi tutarsızdır: boş tipte kapalı bir terimi vardır.
:::

::: proof
İspatı F7 verir. Girard'ın fikrini izleyen ve Hurkens'in kısa biçimiyle [@hurkens1995] anlatılan düşünce şudur. `U : U` ile, tüm iyi temelli sıralamaların tipi kurulabilir, bu tip “başlangıç parçasıdır” bağıntısıyla sıralanabilir ve bu sıralamanın kendisinin iyi temelli olduğu gösterilebilir. O zaman bu sıralama kendisinin has bir başlangıç parçası olur ve bu, iyi temelli bir sıralamada imkânsızdır. Her adım bir terimdir ve son adım `False` tipinde bir terimdir.
:::

Lean düzeylerin yığınını korur ve Lean'de `Type : Type` terimi yoktur. `example : Type := Type` komutunu deneyin, bir tip uyuşmazlığı alırsınız: `Type` terimi `Type` tipinde değil, `Type 1` tipindedir. Russell aynı sorunla 1908'de karşılaştı ve onun cevabı da tiplerin bir hiyerarşisi oldu [@russell1908].

Düzeylerin pratikte maliyeti azdır. Mathlib'in çoğu tanımı, `List.{u}` gibi, tiplerini bir `u` evren değişkeni için `Type u` içinden alır ve böylece her düzeyde çalışır. Bir düzeyi kendiniz nadiren yazarsınız.

::: check chk:typ-universes
1. `ℕ → Prop`, `Prop → Prop` ve `Type → Prop` tiplerinin tipleri nelerdir?
2. `∀ α : Type, α → α` terimi `Prop` tipinde midir, `Type 1` tipinde midir? Peki `(α : Type) → α → α` terimi?
3. Lean neden `example : Type := Type` komutunu reddeder?
:::
