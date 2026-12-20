---
title: Lean'de tümevarım
source: content/F1-proofs/07-induction/07-induction-in-lean.md
source_hash: "3ce4d55d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümdeki iki ispatı Lean'de yapar: Gauss toplamı ve tek sayıların toplamı. @sec:functions-in-lean kısmında olduğu gibi, bunu okumak için Lean'i çalıştırmanız gerekmez. Amaç, başlangıç adımını ve tümevarım adımını bir makinenin kontrol ettiği biçimde görmenizdir. Lean'in size verdiği iki hedefin biçimini de öğrenirsiniz.

## Lean'de doğal sayılar

Lean, doğal sayıları @def:natural-numbers tanımındaki gibi, sıfır ve ardıl ile tanımlar:

```lean
inductive Nat where
  | zero : Nat
  | succ (n : Nat) : Nat
```

Bu şunu söyler: bir doğal sayı ya `zero` ya da bir `n` doğal sayısı için `succ n` olur ve başka doğal sayı yoktur. Lean, `Nat` için `ℕ`, `zero` için `0` ve `succ n` için `n + 1` yazar. “Başka doğal sayı yoktur” sözü tümevarım aksiyomudur. Lean bu tanımdan `Nat.rec` adlı bir tümevarım ilkesini kendiliğinden üretir ve `ℕ` üzerinde özyinelemeyle yapılan tanımları kabul eder.

## Özyinelemeyle tanımlanan bir toplam

İşte $0 + 1 + \dots + n$ toplamı, @def:sum-notation tanımındaki gibi özyinelemeyle tanımlanmış:

```lean
def sumTo : ℕ → ℕ
  | 0 => 0
  | n + 1 => sumTo n + (n + 1)

#eval sumTo 100   -- 5050
```

`|` ile başlayan iki satır özyinelemenin iki denklemidir: 0'daki değer ve $n$'deki değerden $n + 1$'deki değer. Lean, sağ taraftaki her `sumTo` çağrısının daha küçük bir sayıda yapıldığını kontrol eder. Böylece tanım, @prop:recursion-unique önermesinin dediği gibi tek bir fonksiyonu belirler. `#eval` komutu, @sec:induction-proofs kısmındaki hikâyenin 5050 değerini hesaplar.

## induction taktiği

Şimdi bu fonksiyon için Gauss toplamı, @prop:gauss-sum. `ℕ` içinde bölme aşağı yuvarladığı için, onu bölmesiz, $2 \cdot \operatorname{sumTo}(n) = n(n + 1)$ olarak yazarız:

```lean
theorem two_mul_sumTo (n : ℕ) : 2 * sumTo n = n * (n + 1) := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [sumTo, mul_add, ih]
    ring
```

`induction n` taktiği, hedefe @thm:induction teoremini uygular. İki hedef bırakır, `ℕ` tanımının her satırı için bir tane.

- `zero` hedefi başlangıç adımıdır: `2 * sumTo 0 = 0 * (0 + 1)`. İki taraf da 0 olarak hesaplanır ve `rfl` (“yansıma”nın kısaltması) iki tarafı hesaplayarak eşit olduklarını kontrol eder.
- `succ k ih` hedefi tümevarım adımıdır. Lean ona bir `k` sayısı ve `ih : 2 * sumTo k = k * (k + 1)` tümevarım hipotezini verir. Hedef `2 * sumTo (k + 1) = (k + 1) * (k + 1 + 1)` olur.

`succ` sözcüğünden sonraki `k` ve `ih` adları bizim seçimimizdir. @sec:induction-proofs kısmındaki şablonda “$k \in \mathbb{N}$ olsun ve $P(k)$'yi varsayalım.” sözünün yerini tutarlar.

Tümevarım adımında `rw [sumTo]`, `sumTo (k + 1)` ifadesini tanımın ikinci denklemiyle yeniden yazar. Böylece hedef `2 * (sumTo k + (k + 1)) = ...` olur. Sonra `mul_add` parantezi açar ve `2 * sumTo k + 2 * (k + 1)` elde edilir. Şimdi `rw [ih]` tümevarım hipotezini kullanır ve `2 * sumTo k` ifadesini `k * (k + 1)` ile değiştirir. Geriye kalan denklem
$$ k(k + 1) + 2(k + 1) = (k + 1)(k + 2) , $$
okul cebiridir. `ring` taktiği, değişmeli bir halkanın kurallarından çıkan denklemleri ispatlar ve hedefi kapatır. Bu, @prop:gauss-sum önermesinin ispatındaki adımlar zinciridir. $k + 1$'e kadar olan toplam, $k$'ye kadar olan toplama bir terim eklenmiş hâlidir, hipotez $k$'ye kadar olan toplamın yerini alır ve gerisini cebir yapar.

## Mathlib'de toplamlar

Mathlib, $\sum_{i=0}^{n-1} f(i)$ toplamını `∑ i ∈ Finset.range n, f i` diye yazar. Burada `Finset.range n`, $n$ elemanlı $\{0, 1, \dots, n - 1\}$ sonlu kümesidir. `Finset.sum_range_succ` lemması, @def:sum-notation tanımındaki özyinelemeli kuraldır:
$$ \sum_{i=0}^{n} f(i) = \left( \sum_{i=0}^{n-1} f(i) \right) + f(n) . $$
Bu lemmayla, Mathlib toplamı için Gauss toplamının ispatı aynı biçimi alır:

```lean
theorem gauss_sum (n : ℕ) :
    2 * (∑ i ∈ Finset.range (n + 1), i) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

Başlangıç adımı artık `2 * (∑ i ∈ Finset.range 1, i) = 0 * (0 + 1)` olur ve `simp` taktiği iki tarafı da 0'a sadeleştirir. Tek sayıların toplamı, @ex:ind-odd-sum, farklı bir terimle aynı ispattır:

```lean
theorem odd_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Burada toplam $1 + 3 + \dots + (2n - 1)$ biçiminde $n$ terimlidir, bu yüzden ifade bir kaydırma gerektirmez. Tümevarım adımında iki yeniden yazımdan sonra hedef $k^2 + (2k + 1) = (k + 1)^2$ olur ve `ring` onu ispatlar.

Mathlib, bu bölümün sonuçlarının çoğunu kendi adlarıyla içerir. Gauss toplamı, $(\sum_{i < n} i) \cdot 2 = n(n - 1)$ biçiminde `Finset.sum_range_id_mul_two` adını taşır. Geometrik toplam @prop:finite-geometric-sum, `geom_sum_eq` adını taşır. Binom teoremi `add_pow` adını taşır. Faktöriyel, Fibonacci sayıları ve binom katsayıları için adlar sırasıyla `Nat.factorial`, `Nat.fib` ve `Nat.choose`'tur. Mathlib `Nat.choose` fonksiyonunu, @def:binomial-coefficient gibi, Pascal kuralıyla tanımlar ve Pascal kuralı `Nat.choose_succ_succ` lemmasıdır. @cor:ind-start-at-m sonucundaki gibi bir $m$ başlangıcından tümevarım `Nat.le_induction`, güçlü tümevarım ise `Nat.strong_induction_on` adını taşır. Bir doğal sayının sahip olduğu bir özellik için @thm:well-ordering teoremindeki en küçük eleman `Nat.find` fonksiyonudur.

::: check chk:ind-lean
1. `induction n` taktiği, `P n` ifadesi için hangi iki hedefi bırakır?
2. `two_mul_sumTo` ispatında `rw [sumTo, mul_add, ih]` işleminden sonra hedef ne söyler?
3. `two_mul_sumTo` ifadesi neden $\operatorname{sumTo}(n) = n(n + 1)/2$ yerine $2 \cdot \operatorname{sumTo}(n)$ kullanır?
:::
