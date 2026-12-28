---
title: Sonlu kümeler
source: content/F4-formal-mathematics/08-sets-functions-quotients/04-sfq-finite.md
source_hash: "9f85b71d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`Set α` tipinin bir terimi bir yüklemdir ve Lean bir yüklemin elemanlarını sayamaz. Saymak ve toplamak için Mathlib ikinci bir küme kavramı kullanır: elemanlarıyla verilen sonlu bir küme. Bu kısım o kavramı, sonlu tiplerin tip sınıfını ve F1'deki güvercin yuvası ilkesini, @cor:card-pigeonhole, gösterir.

## Finset

::: definition def:sfq-finset (Finset) {lean="none: the structure Finset of Mathlib, printed below"}
Bir `α` tipi için, bir **finset** `s : Finset α`, hiçbir elemanı iki kez içermeyen, `α` elemanlarından oluşan bir çoklu kümedir. Çoklu küme, elemanlarının sırası önemsenmeyen bir listedir.
:::

```lean
#print Finset
#print Multiset
```

```text
structure Finset.{u_3} (α : Type u_3) : Type u_3
number of parameters: 1
fields:
  Finset.val : Multiset α
  Finset.nodup : self.val.Nodup
constructor:
  Finset.mk.{u_3} {α : Type u_3} (val : Multiset α) (nodup : val.Nodup) : Finset α
def Multiset.{u} : Type u → Type u :=
fun α => Quotient (List.isSetoid α)
```

Yani bir finset iki adımda kurulur. `[3, 1, 4]` gibi bir listenin bir sırası vardır. `Multiset α` tipi, listelerden kurulan bir bölüm tipidir: biri ötekinin permütasyonuysa iki liste aynı çoklu kümeyi verir. Bölüm tiplerini Kısım 8.6 açıklar. Sonra bir finset, tekrarı olmadığının ispatıyla birlikte bir çoklu kümedir. @fig:sfq-finset iki adımı gösteriyor.

::: figure fig:sfq-finset {fig=f4-sfq-finset width=1.0}
Listelerden bir finsete. `[3, 1, 4]`, `[1, 4, 3]` ve `[4, 3, 1]` listeleri birbirinin permütasyonudur, bu yüzden tek bir çoklu küme ve tek bir `{3, 1, 4}` finseti verir. `[3, 1, 3]` listesi bir elemanı tekrarlar ve hiçbir finset vermez. Altta: bir finset üzerindeki toplam, listelerden herhangi biri boyunca bir katlamadır ve bütün sıralar 8 verir.
:::

Bir finset veridir, bu yüzden Lean onunla hesap yapar:

```lean
#eval ({1, 2, 2, 3} : Finset ℕ)
#eval ({1, 2, 2, 3} : Finset ℕ).card
#eval Finset.range 5
#eval ∑ i ∈ Finset.range 5, i
#eval (Finset.range 10).filter (fun n => n % 3 = 0)
```

```text
{1, 2, 3}
3
{0, 1, 2, 3, 4}
10
{0, 3, 6, 9}
```

`{1, 2, 2, 3}` gösterimi elemanları tek tek ekler ve ikinci `2` hiçbir şeyi değiştirmez. `Finset.range n`, `0`, ..., `n - 1` elemanlarını içerir. `∑ i ∈ s, f i` toplamı, `+` işleminin elemanlar boyunca bir katlamasıdır. `+` birleşmeli ve değişmeli olduğu için sonuç sıraya bağlı değildir. `α` içindeki eşitlik karar verilebilirse finsetlerin eşitliği de karar verilebilirdir:

```lean
example : ({1, 2, 3} : Finset ℕ) = {3, 2, 1} := by decide
example : (2 : ℕ) ∈ ({1, 2, 3} : Finset ℕ) := by decide
```

## Tümevarımla toplamlar

`Finset.sum_range_succ` lemması, `range (n + 1)` üzerindeki bir toplamın son terimini ayırır. Onunla tümevarım, F1, Bölüm 7'deki gibi toplam formüllerini ispatlar. İşte $0 + 1 + \dots + n$ toplamı, bölme içermeyen bir biçimde:

```lean
open Finset in
theorem F4.gauss (n : ℕ) : 2 * ∑ i ∈ range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [sum_range_succ, mul_add, ih]
    ring
```

Yeniden yazma hedefi `n * (n + 1) + 2 * (n + 1) = (n + 1) * (n + 1 + 1)` durumuna getirir ve `ring` onu ispatlar. 2 çarpanı, `ℕ` içindeki önermeyi bölmeden uzak tutar. Orada `/` aşağı yuvarlar.

## Sonlu tipler ve sonlu kümeler

Sonlu sayıda terimi olan bir tip, `Fintype` sınıfının bir örneğidir. Bu tip sınıfı örneği, bütün terimlerin `Finset.univ` finsetini ve her terimin onun içinde olduğunun ispatını taşır. O zaman `Fintype.card α`, bu finsetin boyutudur:

```lean
#eval (Finset.univ : Finset Bool)
example : Fintype.card Bool = 2 := rfl
example (n : ℕ) : Fintype.card (Fin n) = n := Fintype.card_fin n
```

```text
{true, false}
```

Bir `s : Set α` terimi için `s.Finite` önermesi, elemanların bir listesini vermeden `s`'nin sonlu sayıda elemanı olduğunu söyler. `s.Finite` ispatı `Set.Finite.toFinset` ile bir finset verir, sonra da boyutu verir:

```lean
example : (Set.finite_lt_nat 10).toFinset = Finset.range 10 := by
  ext
  simp
example : (Set.finite_lt_nat 10).toFinset.card = 10 := by simp
example : (Set.univ : Set ℕ).Infinite := Set.infinite_univ
```

Böylece Mathlib'de F1'in sonlu küme dediği üç kavram vardır: veri olan bir finset; veriyle birlikte gelen bir sınıf olan sonlu bir tip; ve `Set.Finite` ispatı olan bir küme. Hesap yapmak ve toplamak için finset kullanın. Zaten bir yüklem olan bir küme hakkındaki önerme için `Set.Finite` kullanın. F1'deki @def:finite-set, bir kümenin, $\{1, \dots, n\}$ ile arasında bir eşleme varsa sonlu olduğunu söyler. Mathlib'de bir tip için aynı olgu, `Fin n` ile bir `Equiv`'dir.

## Güvercin yuvası ilkesi

::: proposition prop:sfq-pigeonhole (Finsetler için güvercin yuvası)
`s : Finset α` ve `t : Finset β` için `t.card < s.card` olsun ve `f : α → β`, `s`'nin her elemanını `t` içine göndersin. O zaman `s` içinde `f x = f y` olan `x ≠ y` elemanları vardır.
:::

::: proof
`f`, `s` üzerinde birebir olsaydı `s`'nin görüntüsünün `s.card` tane elemanı olurdu ve hepsi `t` içinde olurdu, yani `s.card ≤ t.card` olurdu. Bu, F1'deki @cor:card-pigeonhole sonucudur. Mathlib'de bu önerme `Finset.exists_ne_map_eq_of_card_lt_of_maps_to` olarak geçer.
:::

::: lean prop:sfq-pigeonhole
:::

İşte kalanlar için kullanımı. Beş doğal sayıdan en az ikisinin 4 modülündeki kalanı aynıdır, çünkü dört kalan vardır:

```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ x % 4 = y % 4 := by
  have hc : (range 4).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 4 ∈ range 4 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  exact exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
```

İspat, lemmanın istediği iki olguyu verir: yuvaların finseti `range 4`, `s`'den küçüktür ve `s`'nin her elemanı bir yuvaya gider. Sonlu tipler için `Fintype.exists_ne_map_eq_of_card_lt` biçimi vardır. Hiçbir finset gerektirmez, çünkü güvercinler ve yuvalar tiplerin kendisidir:

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

::: check chk:sfq-finite
1. `#eval ({3, 1, 3} : Finset ℕ).card` ne yazdırır ve neden?
2. Finsetin bir sırası olmadığı hâlde, bir finset üzerindeki toplam neden iyi tanımlıdır?
3. `Finset ℕ`, `Fintype ℕ` ve `Set.Finite s` ifadelerinden hangisi veridir, hangisi bir önermedir?
:::
