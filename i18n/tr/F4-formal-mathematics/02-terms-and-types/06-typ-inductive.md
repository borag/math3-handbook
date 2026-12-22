---
title: Tümevarımsal tipler
source: content/F4-formal-mathematics/02-terms-and-types/06-typ-inductive.md
source_hash: "b18a82f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki tipler Lean ile birlikte geldi: `ℕ`, `Bool`, fonksiyon tipleri. Bu kısımda yeni tipler yapıyoruz. Tek bir tanım biçimi olan tümevarımsal tip, doğal sayıları, listeleri, ağaçları ve ayrıca @sec:typ-propositions kısmındaki bağlaçları verir.

## Kurucular

F1, @sec:numbers-in-lean doğal sayıların bir kopyasını iki satırla yaptı: biri `zero` için, biri `succ` için. Her satır, yeni tipten bir terimi kurmanın bir yolunu adlandırır. Aynı biçim, sonlu her yol listesi için çalışır.

```lean
namespace F4

inductive Day where
  | mon | tue | wed | thu | fri | sat | sun
  deriving Repr

def Day.next : Day → Day
  | mon => tue | tue => wed | wed => thu | thu => fri
  | fri => sat | sat => sun | sun => mon

#eval Day.next Day.sun

end F4
```

```text
F4.Day.mon
```

::: definition def:typ-inductive-type (Tümevarımsal tip) {lean="none: a form of definition of the type theory, not one declaration"}
Bir $T$ **tümevarımsal tip**i (inductive type), **kurucu**lardan (constructor) oluşan sonlu bir listeyle verilir. Her kurucu, tipi $T$ ile biten bir fonksiyondur ve argümanları $T$'nin kendisinden terimler olabilir. $T$'nin terimleri, kurucuların sonlu sayıda uygulanmasıyla kurulan terimlerdir. Farklı kurucularla kurulan terimler farklıdır ve her kurucu birebirdir.
:::

`Day` tipinin argümansız yedi kurucusu vardır. Lean'in `Bool` tipi de aynıdır, yalnızca iki kurucusu vardır: `false` ve `true`. Doğal sayıların ise tanımlanan tipten bir argüman alan bir kurucusu vardır: `Nat.succ` bir doğal sayı alır ve bir doğal sayı verir. `#print` komutu tanımı gösterir.

```lean
#print Nat
```

```text
inductive Nat : Type
number of parameters: 0
constructors:
Nat.zero : ℕ
Nat.succ : ℕ → ℕ
```

`3` sayı terimi `Nat.succ (Nat.succ (Nat.succ Nat.zero))` terimini temsil eder, ancak Lean'in çekirdeği hız için sayıları ikilik tabanda saklar. @fig:typ-nat-tree terimi bir kurucu zinciri olarak çizer.

::: figure fig:typ-nat-tree {fig=f4-typ-nat-tree width=1.0}
`3 : ℕ` terimi, kurucuların bir ağacı olarak: `succ` üç kez uygulanmış ve en altta `zero` var. Tümevarımsal bir tipin terimi, düğümleri kurucular olan sonlu bir ağaçtır.
:::

@def:typ-inductive-type tanımının son cümlesi, Peano aksiyomlarının içeriğidir: `succ n ≠ zero` ve `succ m = succ n` ise `m = n`. Lean ikisini de tipin tanımından, hiçbir aksiyom kullanmadan ispatlar.

```lean
example (n : ℕ) : n + 1 ≠ 0 := Nat.succ_ne_zero n
example (m n : ℕ) (h : m + 1 = n + 1) : m = n := Nat.succ.inj h
```

## Parametreler: listeler ve seçenekler

Tümevarımsal bir tip, parametre olarak bir tip alabilir. `α` terimlerinin listeleri tipinin iki kurucusu vardır: boş liste ve bir listenin önüne konan bir terim.

```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

#check MyList.cons 1 (MyList.cons 2 MyList.nil)

end F4
```

```text
MyList.cons 1 (MyList.cons 2 MyList.nil) : MyList ℕ
```

Lean'in `List` tipinin de aynı iki kurucusu vardır: `List.nil` ve `List.cons`. Bunlar `[]` ve `a :: l` diye yazılır. Yani `[1, 2, 3]`, `1 :: 2 :: 3 :: []` terimidir ve @fig:typ-list-tree içindeki ağaçtır.

::: figure fig:typ-list-tree {fig=f4-typ-list-tree width=1.0}
`[1, 2, 3]` listesi, kurucuların bir ağacı olarak. Her `cons` düğümünün iki çocuğu vardır: baş, yani `ℕ` tipinden bir terim, ve kuyruk, yani `List ℕ` tipinden bir terim. Son kuyruk `nil`'dir.
:::

`Option α` tipinin kurucuları `none` ve `some a`'dır. Eksik olabilen bir değerin tipidir: örneğin bir doğal sayının öncülü, çünkü `0`'ın öncülü yoktur.

```lean
def F4.pred? : ℕ → Option ℕ
  | 0 => none
  | n + 1 => some n

#eval (F4.pred? 0, F4.pred? 5)
```

```text
(none, some 4)
```

## Örüntü eşleme

Tümevarımsal bir tipten çıkan fonksiyon, `Day.next` ve `F4.pred?` gibi, her kurucu için bir durumla tanımlanır. Lean durumların her kurucuyu kapsadığını kontrol eder ve eksik olanı hata olarak bildirir. Her düğümünde bir sayı bulunan bir ikili ağaç, iki özyinelemeli argümanlı biçimi gösterir.

```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

#eval (BTree.node (.node .leaf 1 .leaf) 2 .leaf).sum

end F4
```

```text
3
```

`sum` ve `mirror` fonksiyonları, `l` ve `r` alt ağaçları üzerinde kendilerini çağırır. Böyle bir tanım özyinelemedir ve Lean'in onu neden kabul ettiğini @sec:typ-recursion anlatır.

## Tümevarımsal tipler olarak mantık

@sec:typ-propositions kısmındaki bağlaçlar da `Prop` içinde tümevarımsal tiplerdir. `Or a b` tipinin iki kurucusu vardır, `False` tipinin ise hiç yoktur.

```lean
#print Or
#print False
```

```text
inductive Or : Prop → Prop → Prop
number of parameters: 2
constructors:
Or.inl : ∀ {a b : Prop}, a → a ∨ b
Or.inr : ∀ {a b : Prop}, b → a ∨ b
inductive False : Prop
number of parameters: 0
constructors:
```

Bu, kuralları açıklar. `a ∨ b` ispatı iki kurucudan biriyle kurulmuştur, bu yüzden onu kullanmak için her biri için bir durum verirsiniz (@fig:typ-or-cases). `False` ispatı bir kurucuyla kurulurdu ve hiç kurucu yoktur. Bu yüzden `False` tipinden çıkan bir fonksiyon için durum gerekmez ve her tipe sahiptir. `And a b` tipinin iki argümanlı tek bir kurucusu vardır. `Exists P` tipinin ise bir tanık `w` ile `P w` ispatını alan tek bir kurucusu vardır. Eşitlik, tek kurucusu `Eq.refl` olan tümevarımsal bir tiptir ve `rfl` bunu kullanır.

::: figure fig:typ-or-cases {fig=f4-typ-or-cases width=1.0}
`a ∨ b` ispatı iki kutudan biridir: `Or.inl ha` ya da `Or.inr hb`. Bundan `c` ispatlamak için her kutudan `c`'ye bir fonksiyon verin. İki ok `c`'de buluşur ve bu `Or.elim`'dir.
:::

Tek kurucusu olan bir tip bir *yapıdır*. Argümanları onun alanlarıdır ve Lean her alana bir ad ve bir izdüşüm verir; `And` için `h.1` ve `h.2` gibi. Bölüm 4 cebirin yapılarını bu biçimde kurar.

Tümevarımsal bir tip, terimlerle indekslenen bir tip ailesi de olabilir. `ℕ` üzerindeki `m ≤ n` sıralaması, iki kurucusu olan `Nat.le m n` ailesidir: biri `n ≤ n` verir, öteki `n ≤ m` ifadesinden `n ≤ m + 1` ifadesine geçer. @exr:typ-even çift sayıları bu biçimde tanımlar.

::: check chk:typ-inductive
1. Hiçbiri argüman almayan `a`, `b` ve `c` kurucularına sahip tümevarımsal bir tipin kaç terimi vardır?
2. `Option Bool` tipinin kurucularını yazın ve bütün terimlerini listeleyin.
3. `False` tipinden çıkan bir fonksiyon neden hiç durum olmadan tanımlanabilir?
:::
