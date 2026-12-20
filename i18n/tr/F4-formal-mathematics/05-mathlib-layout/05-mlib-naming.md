---
title: Adlandırma kuralları
source: content/F4-formal-mathematics/05-mathlib-layout/05-mlib-naming.md
source_hash: "94b3ca29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hiç kimse 270 000 teoremin adını öğrenemez. Ama Mathlib'de bir teoremin adı, önermesinden sabit kurallarla türetilir. Bu yüzden hiç görmediğiniz bir adı çoğu zaman tahmin edebilir, bir önermeyi de addan okuyabilirsiniz. Bu kurallar adlandırma kurallarıdır.

::: definition def:mlib-naming-convention (Adlandırma kuralı) {lean="none: a rule for writers and reviewers, not a declaration"}
Mathlib'in **adlandırma kuralları** (naming conventions), bir bildirime türünden ve önermesinden bir ad veren kurallardır. Bir teoremin adı `snake_case` ile yazılır. Ad, sonucundaki sembollerin sözcüklerinden soldan sağa okunarak oluşur. Bunların ardından `_of_` ve hipotezlerinin sözcükleri gelir.
:::

## Bir adın yazım biçimi

Bir adın yazım biçimi, bildirimin ne tür bir şey olduğunu söyler.

- Teoremlerin ve önermelerin bütün ispatlarının adları `snake_case` ile yazılır: `mul_comm`, `le_of_lt`.
- Tiplerin, önermelerin, yapıların ve sınıfların adları `UpperCamelCase` ile yazılır: `Finset`, `LinearMap`, `Module`.
- Bir fonksiyon, döndürdüğü şeyin yazım biçimini alır. `Nat.Prime` bir önerme döndürür, bu yüzden `UpperCamelCase` ile yazılır. `Nat.succ` ve `Finset.card` sayı döndürür, bu yüzden `lowerCamelCase` ile yazılır.
- Bir teorem adının parçası olan `UpperCamelCase` bir ad, `lowerCamelCase` ile yazılır: `Nat.prime_def_lt`, `Nat.Prime` hakkında bir teoremdir.

## Semboller sözcük olarak

Bir teoremin adında, önermenin her sembolü bir sözcüğe dönüşür. Tablo sık kullanılanları veriyor.

| Sembol | Sözcük | Sembol | Sözcük | Sembol | Sözcük |
| --- | --- | --- | --- | --- | --- |
| `+` | `add` | `≤` | `le` | `0` | `zero` |
| `*` | `mul` | `<` | `lt` | `1` | `one` |
| `-` (ikili) | `sub` | `=` | `eq` | `⊆` | `subset` |
| `-` (tekli) | `neg` | `≠` | `ne` | `∣` | `dvd` |
| `/` | `div` | `¬` | `not` | `∈` | `mem` |
| `⁻¹` | `inv` | `↔` | `iff` | `∑` | `sum` |
| `^` | `pow` | `∧`, `∨` | `and`, `or` | `∘` | `comp` |

$0$ ile ilgili bazı olguların kendi sözcükleri vardır: `0 < a` için `pos`, `0 ≤ a` için `nonneg`, `a < 0` için `neg`, `a ≤ 0` için `nonpos` ve `a ≠ 0` için `ne_zero`. Mathlib olguları `≥` ve `>` ile değil `≤` ve `<` ile yazar, bu yüzden `ge` ya da `gt` içeren bir ad seyrektir: `ne_of_gt` bunlardan biridir ve hipotezi `b < a` olur. Yasalar için sözcükler kısadır: `comm`, `assoc`, `refl`, `symm`, `trans`, `antisymm`, `cancel`, `inj`.

Sözcükler sembollerin sırasını izler. Bu yüzden `mul_add`, `a * (b + c)` hakkındadır, `add_mul` ise `(a + b) * c` hakkındadır. Bir eşitlik için ad çoğu zaman yalnızca sol tarafı anlatır: `zero_add` teoremi `0 + a = a`, `two_mul` teoremi ise `2 * n = n + n` önermesidir.

## Sonuçlar ve hipotezler

Ad önce sonucu söyler. Hipotezler `_of_` sonrasında, göründükleri sırayla gelir. @fig:mlib-name-parts iki adı parçalarına ayırıyor.

::: figure fig:mlib-name-parts {fig=f4-mlib-name-parts width=0.65}
Sözcüklere ayrılmış iki Mathlib adı. `Nat.succ_le_iff`, `Nat` ad alanındadır ve sözcükleri sol tarafının sembolleri, ardından `iff`'tir. `le_of_lt` sonucunu `le` ile adlandırır, sonra `of`, sonra hipotezi `lt` gelir.
:::

Önermesi `↔` olan bir teorem, sol tarafını ve ardından `iff` sözcüğünü söyler. Sol taraf teoremi ayırt etmeye yetmediğinde iki tarafı da söyler. Pek çok ad, bağlamdan anlaşılan hipotezleri atlar. Bu tablo, sabitlemeden adları, `#check` komutunun yazdırdığı önermeleriyle birlikte veriyor.

| Ad | Önerme | Okunuşu |
| ------------------------ | ---------------------------------- | ------------------------------------ |
| `le_of_lt` | `a < b → a ≤ b` | `le`, `lt`'den |
| `lt_of_le_of_lt` | `a ≤ b → b < c → a < c` | `lt`, `le` ve `lt`'den |
| `mul_pos` | `0 < a → 0 < b → 0 < a * b` | `a * b` pozitiftir |
| `sq_nonneg` | `0 ≤ a ^ 2` | bir kare negatif değildir |
| `ne_of_gt` | `b < a → a ≠ b` | `ne`, `gt`'den |
| `Nat.succ_le_iff` | `m.succ ≤ n ↔ m < n` | sol taraf, sonra `iff` |
| `not_lt` | `¬a < b ↔ b ≤ a` | sol taraf, sonra hiçbir şey |
| `lt_iff_le_and_ne` | `a < b ↔ a ≤ b ∧ a ≠ b` | iki taraf |
| `Nat.pos_of_ne_zero` | `n ≠ 0 → 0 < n` | `pos`, `ne_zero`'dan |
| `Finset.card_le_card` | `s ⊆ t → s.card ≤ t.card` | yalnızca sonuç |
| `Nat.Prime.two_le` | `Nat.Prime p → 2 ≤ p` | hipotezin ad alanında |
| `Odd.add_odd` | `Odd a → Odd b → Even (a + b)` | ilk hipotezin ad alanında |

Son iki satır, nokta gösterimi için yapılmış adları gösterir: teorem, ilk hipotezinin tipinin ad alanındadır. Böylece Kısım 5.4'teki gibi `hp : p.Prime` için `hp.two_le` çalışır.

Bu kurallarla bir tahminden ispat yazabilirsiniz ve tahmin yanlışsa Lean size hemen söyler:

```lean
example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
example (a : ℝ) : 0 ≤ a ^ 2 := sq_nonneg a
example (m n : ℕ) (h : m < n) : m.succ ≤ n := Nat.succ_le_iff.mpr h
example (a b : ℤ) (h : a < b) : a ≤ b := le_of_lt h
example (a b c : ℝ) (hc : 0 < c) (h : a * c ≤ b) : a ≤ b / c := (le_div_iff₀ hc).mpr h
```

## Sol, sağ, üs işaretleri ve alt indisler

İki teorem yalnızca bir terimin tarafında farklılaşıyorsa `left` ve `right` sözcükleri hangi tarafın söz konusu olduğunu söyler. Çıkarmanın iki sadeleştirme yasası:

```lean
#check add_sub_cancel_left
#check add_sub_cancel_right
```

```text
add_sub_cancel_left.{u_3} {G : Type u_3} [AddCommGroup G] (a b : G) : a + b - a = b
add_sub_cancel_right.{u_1} {G : Type u_1} [AddGroup G] (a b : G) : a + b - b = a
```

Sözcüğün hangi terime gönderme yaptığı, bir teorem ailesinden ötekine değişen bir seçimdir ve bir seçim değişebilir. 2023'ün sonunda `add_le_add_left`, sabit terim `a` solda olacak biçimde `b ≤ c → a + b ≤ a + c` önermesini söylüyordu. Sabitlemede ise öbür biçimi söylüyor:

```lean
#check add_le_add_left
```

```text
add_le_add_left.{u_1} {α : Type u_1} {b c : α} [Add α] [LE α] [i : AddRightMono α] (bc : b ≤ c) (a : α) :
  b + a ≤ c + a
```

Bu yüzden `left` ya da `right` içeren bir adı kullanmadan önce kontrol edin. `'` üs işareti, adı bu işaretsiz olan bir teoremin bir çeşidini belirtir. Bu çeşit çoğu zaman başka hipotezlere ya da daha zayıf bir sınıfa sahiptir. `₀` alt indisi, sıfırı olan bir yapı için, örneğin bir cisim ya da sıfırlı bir grup için bir sürümü belirtir: `le_div_iff₀` için `0 < c` gerekir ve teorem sıralı herhangi bir `GroupWithZero` için ifade edilmiştir.

## Bir ad bulmak

Kurallar var olmayan bir ad verdiğinde Lean `Unknown identifier` der. O zaman Kısım 1.6'daki `exact?` taktiği, kütüphanede hedefi kapatan bir teorem arar. Bölüm 6 bu aramayı ve diğerlerini verir: bir önermenin biçimine göre arama ve sözcüklerle verilen bir önermeye göre arama.

::: check chk:mlib-naming
1. `a * b = b * a` teoreminin adını ve `0 ≤ a → 0 ≤ b → 0 ≤ a + b` teoreminin adını tahmin edin.
2. `Nat.lt_succ_iff` teoreminin önermesini okuyun.
3. `div_self` ne söylüyor ve hangi hipoteze sahip olmalı?
:::
