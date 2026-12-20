---
title: Lean'de kelimeler
source: content/D12-algorithms/10-strings/08-str-lean.md
source_hash: "95ab3e4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Önekler, sonekler ve kenarlıklar {#sec:str-lean-link link=F4}

Bu kısım bölümü F4'e bağlar; kitabın geri kalanı bu kısma dayanmaz. Mathlib kelimeleri liste olarak ele alır. `List.IsPrefix u w` için `u <+: w`, `List.IsSuffix u w` için `u <:+ w`, faktör olma bağıntısı olan `List.IsInfix u w` için `u <:+: w` yazar. `List.prefix_append`, `List.suffix_append` ve `List.infix_append` lemmaları, bir birleştirmenin parçaları için bu üç bağıntıyı verir. Bir programın çalıştırdığı şey `List.isPrefixOf` Boole testidir ve `List.isPrefixOf_iff_prefix` bu testin bağıntıya karar verdiğini söyler. Aşağıdaki kod kenarlıkları @def:str-border içindeki gibi tanımlar ve iki durumu `decide` ile kontrol eder.

```lean
-- prefixes, suffixes and factors of a word
example : [1, 2] <+: [1, 2, 3] := List.prefix_append [1, 2] [3]
example : [2, 3] <:+ [1, 2, 3] := List.suffix_append [1] [2, 3]
example : [2] <:+: [1, 2, 3] := List.infix_append [1] [2] [3]

-- the test isPrefixOf decides the relation of being a prefix
example (u w : List Char) : u.isPrefixOf w = true ↔ u <+: w := List.isPrefixOf_iff_prefix

-- a border of w is a proper prefix that is also a suffix
def IsBorder (u w : List Char) : Prop := u <+: w ∧ u <:+ w ∧ u.length < w.length

instance (u w : List Char) : Decidable (IsBorder u w) := by
  unfold IsBorder; infer_instance

example : IsBorder ['a', 'b', 'a'] ['a', 'b', 'a', 'c', 'a', 'b', 'a'] := by decide
example : ¬ IsBorder ['a', 'b'] ['a', 'b', 'a', 'c', 'a', 'b', 'a'] := by decide

-- two prefixes of the same word: the shorter one is a prefix of the longer one
example (u v w : List Char) (hu : u <+: w) (hv : v <+: w) (h : u.length ≤ v.length) :
    u <+: v :=
  List.prefix_of_prefix_length_le hu hv h
```

Son örnek, @prop:str-border-chain önermesinin dayandığı olgudur: bir kelimenin iki öneki karşılaştırılabilirdir ve kısa olan, uzun olanın önekidir. `List.prefix_of_prefix_length_le` lemması bunu her tipten liste için söyler.

## Periyotlar ve Fine ve Wilf teoremi

Mathlib, `List.HasPeriod w p` ifadesini `w <+: take p w ++ w` olarak tanımlar. $w$ kelimesi, $p$ yer sağa kaydırılıp önüne ilk $p$ harfi konmuş $w$ kelimesinin bir önekidir. Bu, @prop:str-period-border içindeki gibi, $w$ kelimesinin kendisiyle örtüşmesidir. `List.hasPeriod_iff_getElem?` lemması @def:str-period biçimini verir. Bölümden farklı olarak Mathlib $p = 0$ değerine izin verir ve bu değer her listenin bir periyodudur. `List.HasPeriod.gcd` teoremi, sınırı `p + q - p.gcd q ≤ w.length` olarak yazılmış hâliyle @thm:str-fine-wilf teoremidir. Mathlib'deki ispatı da Öklid algoritmasını izler.

```lean
-- periods: w has period p when w is a prefix of (take p w) ++ w
example : List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 3 := by
  unfold List.HasPeriod; decide
example : List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 5 := by
  unfold List.HasPeriod; decide
example : ¬ List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 1 := by
  unfold List.HasPeriod; decide

-- the theorem of Fine and Wilf, as stated in Mathlib
example {α : Type} (w : List α) (p q : ℕ) (hp : w.HasPeriod p) (hq : w.HasPeriod q)
    (len : p + q - p.gcd q ≤ w.length) : w.HasPeriod (p.gcd q) :=
  List.HasPeriod.gcd hp hq len

-- periods 5 and 3 on 7 letters force period 1
example {α : Type} (w : List α) (h5 : w.HasPeriod 5) (h3 : w.HasPeriod 3)
    (len : 7 ≤ w.length) : w.HasPeriod 1 := by
  have := List.HasPeriod.gcd h5 h3 (by norm_num; omega)
  simpa using this
```

`decide` ile yapılan üç kontrol, @fig:str-fine-wilf içindeki resimde görülen abaaba kelimesi üzerindedir. Son örnek teoremi 5 ve 3 periyotlarına uygular. $5 + 3 - \gcd(5, 3) \le n$ yan koşulu `norm_num` ile $7 \le n$ koşuluna iner ve `simpa`, `Nat.gcd 5 3` ifadesini 1 olarak yeniden yazar.

## Önek fonksiyonu ve sonek dizisi, tanımlarıyla

Bölümdeki algoritmalar Mathlib'de yoktur ama belirtimleri kısadır. `prefixFn` fonksiyonu $\pi(q)$ değerini @def:str-prefix-function tanımına göre hesaplar: her $k < q$ uzunluğunu dener ve ilk $k$ harfin son $k$ harfe eşit olduğu en büyük $k$ değerini tutar. `suffixArray` fonksiyonu konumları, soneklerine göre listelerin sözlük sırasında sıralar. Bu sıra, harflerin sırası için `List.Lex` ile verilir. İkisi de bölümün sınırlarının çok üstünde zaman alır ve kontrol için kullanılır.

```lean
-- the prefix function by its definition: the longest proper border of the first q letters
def prefixFn (p : List Char) (q : ℕ) : ℕ :=
  let w := p.take q
  ((List.range q).filter (fun k => w.take k == w.drop (q - k))).foldl max 0

#eval (List.range' 1 7).map (prefixFn "ababaca".toList)
-- [0, 0, 1, 2, 3, 0, 1]

-- the suffix array of banana: the start positions of the suffixes in sorted order
def suffixArray (s : List Char) : List ℕ :=
  (List.range s.length).mergeSort (fun i j => decide (s.drop i ≤ s.drop j))

#eval suffixArray "banana".toList
-- [5, 3, 1, 0, 4, 2]
```

Çıktılar @fig:str-automaton ve @fig:str-suffix-array ile uyuşur. @thm:str-kmp ve @thm:str-kasai sınırları ile hızlı algoritmaların doğruluğu Mathlib'de yoktur. @thm:str-kmp teoreminin Lean'deki bir ispatı, ispattaki $q = \sigma(t[0:i])$ değişmezini ifade edip onu döngü boyunca taşırdı.
