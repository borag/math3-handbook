---
title: Lean ile ispatlar
source: content/F1-proofs/03-proofs/07-proofs-in-lean.md
source_hash: "13925a23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümdeki bazı ispatları Lean ile yazar. Listeleri yavaş yavaş okuyun ve her satırı kâğıt üzerindeki ispatla karşılaştırın. Şimdilik bunları çalıştırmanız gerekmez. Lean'de taktik kipindeki bir ispat, `by` sözcüğünden sonra gelen bir komut listesidir. Bu komutlara taktik denir. Her taktik, ispatlanması gereken kısmı değiştirir.

## Hedef ve bağlam

Bir ispatın her noktasında Lean iki şey gösterir: elinizdeki nesnelerin ve hipotezlerin listesi olan bağlamı ve hâlâ ispatlamanız gereken şey olan hedefi. Hedef `⊢` işaretinden sonra gelir. @fig:pf-lean-goal içindeki resim bunları iki çift tam sayının toplamı için gösterir.

::: figure fig:pf-lean-goal {fig=f1-lean-goal-view width=0.9}
Lean'de bağlam ve hedef. (a) `intro` sonrası: iki tam sayı, iki hipotez ve `Even (m + n)` hedefi. (b) İki hipotez üzerinde `rcases` sonrası: $r$ ve $s$ tam sayıları ve $m$ ile $n$'nin yerine karşılıklarının yazıldığı hedef.
:::

Lean için matematik kütüphanesi olan Mathlib'de `Even` ve `Odd` sözcükleri vardır. `Even n` ifadesini “$n = r + r$ olacak şekilde bir $r$ vardır” diye yazar; bu, $n = 2r$'nin başka bir biçimidir. `Odd n` ifadesini ise @def:odd gibi “$n = 2k + 1$ olacak şekilde bir $k$ vardır” diye yazar.

## intro, rcases ve exact

@prop:sum-of-odds-even önermesi Lean'de şöyle yazılır.

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

Satır satır:

1. `intro m n hm hn`, “$m$ ve $n$ tam sayı olsun ve bunların tek sayı olduğunu varsayalım” demektir. Hedefteki “her” niceleyicisini ve hipotezleri bağlama taşır.
2. `rcases hm with ⟨k, hk⟩`, “$m$ tek sayıdır” hipotezini parçalar. Bir `k` tanığı ve `hk : m = 2 * k + 1` bilgisini verir. Bu, “@def:odd gereğince $m = 2k + 1$ olacak şekilde bir $k$ tam sayısı vardır” demektir.
3. Sonraki satır aynı işi `l` harfiyle $n$ için yapar. Lean de iki harfe ihtiyaç duyar (@pit:pf-same-letter).
4. `exact ⟨k + l + 1, by omega⟩`, “$m + n$ çifttir” için $k + l + 1$ tanığını ve $m + n = (k + l + 1) + (k + l + 1)$ denkleminin ispatını verir. `omega` taktiği, `hk` ve `hl` hipotezlerinden yola çıkarak tam sayılarla ilgili bu türden denklemleri ve eşitsizlikleri ispatlar.

`exact` sözcüğü şunu söyler: işte hedefin eksiksiz bir ispatı. İspat hedefe uymazsa Lean bir hata bildirir ve ispat kabul edilmez.

## apply

`apply` taktiği, hükmü hedefle eşleşen bir teoremi kullanır. Geriye kalan hedefler, teoremin hipotezleridir. Mathlib'de `Odd.mul`, @prop:pf-odd-product gibi iki tek sayının çarpımının tek sayı olduğunu söyler.

```lean
example (n : ℤ) (h : Odd n) : Odd (n * n) := by
  apply Odd.mul
  · exact h
  · exact h
```

`apply Odd.mul` sonrasında her çarpan için bir tane olmak üzere iki hedef vardır: `Odd n` ve `Odd n`. Her `·` noktası bir hedefin ispatını başlatır.

## Durumlar

`rcases` taktiği bir “veya”yı da durumlara ayırır. Mathlib, @prop:even-or-odd önermesini `Int.even_or_odd` olarak ispatlar. İşte @fig:pf-cases-tree içindeki iki durumla @prop:pf-consecutive-product.

```lean
example (n : ℤ) : Even (n * (n + 1)) := by
  rcases Int.even_or_odd n with ⟨k, hk⟩ | ⟨k, hk⟩
  · exact ⟨k * (2 * k + 1), by rw [hk]; ring⟩
  · exact ⟨(2 * k + 1) * (k + 1), by rw [hk]; ring⟩
```

`|` çubuğu iki durumu ayırır. İlk durumda `hk : n = k + k`, ikinci durumda `hk : n = 2 * k + 1` olur. `rw [hk]` taktiği, `hk`'nin sağ tarafını $n$'nin yerine koyar. `ring` ise denklemi cebir kurallarıyla ispatlar.

## Karşıt tersle ispat ve çelişkiyle ispat

`by_contra h` taktiği bir çelişkiyle ispat başlatır. Hedefin değillemesini `h` olarak bağlama ekler ve yeni hedef `False` olur. İşte @prop:square-even-iff önermesinin zor yönü.

```lean
example (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  rw [Int.not_even_iff_odd] at hn
  have h2 : Odd (n ^ 2) := hn.pow
  rw [← Int.not_even_iff_odd] at h2
  exact h2 h
```

İkinci satır, kâğıt üzerinde @prop:even-or-odd önermesinin yaptığı gibi “$n$ çift değildir” ifadesini “$n$ tektir” ifadesine çevirir. Üçüncü satır, tek sayı olan bir tam sayının karesinin tek sayı olduğunu söyler. Dördüncü satır bunu “$n^2$ çift değildir” ifadesine çevirir. Son satır bunu, $n^2$'nin çift olduğunu söyleyen `h` ile birleştirir. Bir önerme ve onun değillemesi birlikte `False` ispatlar.

@sec:proof-by-contradiction kısmındaki teorem, Mathlib'de `irrational_sqrt_two` olarak bulunur. Önermesi `Irrational √2`'dir. Burada `Irrational x`, $x$'in hiçbir rasyonel sayıya eşit olmadığı anlamına gelir. Mathlib'deki ispatı, asal sayılarla ilgili daha genel olguları kullanır.

## Bir karşı örnek

Lean'de bir karşı örnek, bir değillemenin ispatıdır. `¬ ∀ n, ...` hedefi, “bu her $n$ için doğruysa `False`” demektir. Bu yüzden önermeyi varsayarız ve karşı örneğe uygularız.

```lean
example : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h40 := h 40
  norm_num at h40
```

Burada `h 40`, $40^2 + 40 + 41$ sayısının asal olduğunu söyler. `norm_num` taktiği bu sayıyı hesaplar, 41 çarpanını bulur ve böylece `h40`'ı `False`'a çevirir. Bu, @ex:pf-euler-fails örneğinin üç satırda yazılmış hâlidir.

::: check chk:pf-lean
1. İlk listede, `rcases hn with ⟨l, hl⟩` satırından sonra bağlam ve hedef nedir?
2. İlk listede önermeyi `Even (m - n)` olarak değiştirin. Hangi satırın da değişmesi gerekir ve nasıl?
3. `apply` içeren listede, `apply Odd.mul` sonrasında neden iki hedef vardır?
:::
