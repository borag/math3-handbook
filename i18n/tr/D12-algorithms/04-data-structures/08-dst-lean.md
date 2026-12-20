---
title: Lean'de veri yapıları
source: content/D12-algorithms/04-data-structures/08-dst-lean.md
source_hash: "a0b22b64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de sözlükler {#sec:dst-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Lean'in standart kütüphanesinde bir özet tablosu ve dengeli bir arama ağacı vardır. İşlemlerinin ne yaptığına dair lemmalar da bulunur. `Std.HashMap α β`, `α` tipindeki anahtarlardan `β` tipindeki değerlere giden ve bir özet tablosunda saklanan bir sözlüktür. `Std.TreeMap α β`, dengeli bir arama ağacında saklanan ve anahtarların bir karşılaştırmasına göre sıralanan bir sözlüktür.

```lean
def ages : Std.HashMap String ℕ :=
  ((∅ : Std.HashMap String ℕ).insert "ada" 36).insert "alan" 41 |>.insert "ada" 37

#eval ages["ada"]?    -- some 37
#eval ages["kurt"]?   -- none
#eval ages.size       -- 2

example (m : Std.HashMap String ℕ) (a b : String) (v : ℕ) (h : a ≠ b) :
    (m.insert a v)[b]? = m[b]? := by
  rw [Std.HashMap.getElem?_insert]
  simp [h]

def years : Std.TreeMap ℕ String :=
  Std.TreeMap.ofList [(1962, "AVL"), (1972, "B-tree"), (1959, "Dijkstra"), (1978, "red-black")]

#eval years.toList
-- [(1959, "Dijkstra"), (1962, "AVL"), (1972, "B-tree"), (1978, "red-black")]
#eval years.minKey?   -- some 1959
```

`ages` sözlüğüne üç ekleme yapılır. `"ada"` anahtarının ikinci eklenişi, @def:dst-dictionary içindeki Insert işleminin yaptığı gibi 36 değerinin yerine geçer. `m[k]?` araması Search işlemidir: `some v` ya da `none` verir. Kütüphanedeki `Std.HashMap.getElem?_insert` lemması şunu söyler: `k == a` ise `(m.insert k v)[a]?` değeri `some v` olur, değilse `m[a]?` olur. `example` bu lemmayı iki farklı anahtar için kullanır: bir ekleme başka bir anahtardaki değeri değiştirmez. Ağaç sözlüğü çiftlerini, @prop:dst-inorder ile öngörüldüğü gibi anahtar sırasıyla listeler ve en küçük anahtarı bulur.

## Yığınlar

Mathlib'in kullandığı Batteries kütüphanesinde bir dizi içinde duran ikili bir en büyük yığın ve @sec:dst-priority-queues içindeki binom yığınları vardır:

```lean
#eval #[5, 2, 8, 1, 9, 3].heapSort   -- #[1, 2, 3, 5, 8, 9]

def h1 : Batteries.BinaryHeap ℕ := #[5, 2, 8, 1, 9, 3].toBinaryHeap
#eval h1.max                -- some 9
#eval h1.popMax.max         -- some 8
#eval (h1.insert 11).max    -- some 11
#eval h1.size               -- 6

def b1 : Batteries.BinomialHeap ℕ (· ≤ ·) :=
  Batteries.BinomialHeap.ofList (· ≤ ·) [12, 7, 25, 15, 28, 33, 41]
def b2 : Batteries.BinomialHeap ℕ (· ≤ ·) :=
  Batteries.BinomialHeap.ofList (· ≤ ·) [18, 3, 37, 10, 8, 29]
#eval (b1.merge b2).head?   -- some 3
#eval (b1.merge b2).size    -- 13
#eval ((b1.merge b2).deleteMin.map fun p => p.2.head?)   -- some (some 7)
#eval (b1.merge b2).toList
-- [3, 7, 8, 10, 12, 15, 18, 25, 28, 29, 33, 37, 41]
```

`Array.heapSort`, bir diziyi bir yığınla sıralar. `Batteries.BinaryHeap`, `insert`, `max` ve `popMax` işlemleri olan bir en büyük yığındır. `popMax` en büyük anahtarı çıkarır. `Batteries.BinomialHeap`, `le` sırasını parametre olarak alır, bu yüzden `≤` ile bir en küçük yığındır. `b1` ve `b2` yığınları @fig:dst-binomial-heap içindeki anahtarları tutar. `merge` Union işlemidir, `head?` Min işlemidir ve `deleteMin` ExtractMin işlemidir; bu işlem en küçük anahtarı ve yığının geri kalanını verir. 3 çıkarıldıktan sonra en küçük anahtar 7'dir. Bunlar tek bir girdi üzerindeki hesaplamalardır. Batteries'te DecreaseKey işlemi olan bir ikili yığın tipi yoktur ve kütüphane bu işlemlerin adım sayısına ilişkin hiçbir sınır vermez.

## AVL ağaçlarının Fibonacci sınırı

@thm:dst-avl-height teoreminin ispatında Lean'de kontrol edebileceğimiz bir aritmetik kısım vardır. `minAVL h` fonksiyonu, $h$ yüksekliğindeki bir AVL ağacının en küçük büyüklüğü $N(h)$'dir ve @sec:dst-avl içindeki indirgeme bağıntısıyla tanımlanır:

```lean
def minAVL : ℕ → ℕ
  | 0 => 1
  | 1 => 2
  | h + 2 => minAVL (h + 1) + minAVL h + 1

#eval (List.range 10).map minAVL   -- [1, 2, 4, 7, 12, 20, 33, 54, 88, 143]

theorem minAVL_add_one : ∀ h, minAVL h + 1 = Nat.fib (h + 3)
  | 0 => rfl
  | 1 => rfl
  | h + 2 => by
    have h1 : minAVL (h + 1) + 1 = Nat.fib (h + 4) := minAVL_add_one (h + 1)
    have h0 : minAVL h + 1 = Nat.fib (h + 3) := minAVL_add_one h
    have e : Nat.fib (h + 5) = Nat.fib (h + 3) + Nat.fib (h + 4) := Nat.fib_add_two
    show minAVL (h + 1) + minAVL h + 1 + 1 = Nat.fib (h + 5)
    omega

theorem gold_pow_le_fib : ∀ n, Real.goldenRatio ^ n ≤ Nat.fib (n + 2)
  | 0 => by simp
  | 1 => by
    have h3 : Nat.fib 3 = 2 := by decide
    rw [h3]
    have := Real.goldenRatio_lt_two
    simp only [pow_one, Nat.cast_ofNat]
    linarith
  | n + 2 => by
    have h1 : Real.goldenRatio ^ (n + 1) ≤ Nat.fib (n + 3) := gold_pow_le_fib (n + 1)
    have h0 : Real.goldenRatio ^ n ≤ Nat.fib (n + 2) := gold_pow_le_fib n
    have e : Nat.fib (n + 4) = Nat.fib (n + 2) + Nat.fib (n + 3) := Nat.fib_add_two
    have s : Real.goldenRatio ^ (n + 2) =
        Real.goldenRatio ^ (n + 1) + Real.goldenRatio ^ n := by
      rw [pow_add, Real.goldenRatio_sq]; ring
    show Real.goldenRatio ^ (n + 2) ≤ ((Nat.fib (n + 4) : ℕ) : ℝ)
    rw [e, s]
    push_cast
    linarith

theorem avl_size (h n : ℕ) (hn : minAVL h ≤ n) : Real.goldenRatio ^ (h + 1) ≤ n + 1 := by
  have a : Real.goldenRatio ^ (h + 1) ≤ Nat.fib (h + 3) := gold_pow_le_fib (h + 1)
  have b : (minAVL h : ℝ) + 1 = Nat.fib (h + 3) := by exact_mod_cast minAVL_add_one h
  have c : (minAVL h : ℝ) ≤ n := by exact_mod_cast hn
  linarith
```

`minAVL_add_one` teoremi, @thm:dst-avl-height teoreminin ilk iddiasıdır: $N(h) + 1 = F_{h+3}$. İspatı `minAVL` fonksiyonunun özyinelemesini izler. $h = 0$ ve $h = 1$ durumları hesaplamayla doğrudur. Adım ise teoremi $h + 1$ ve $h$ için, kütüphanedeki `Nat.fib_add_two` lemmasını ($F_{k+2} = F_k + F_{k+1}$) ve doğrusal aritmetik için `omega` taktiğini kullanır. `gold_pow_le_fib` teoremi, Binet formülünün yerine $\phi^n \le F_{n+2}$ sınırını koyar. Adımı `Real.goldenRatio_sq` lemmasını ($\phi^2 = \phi + 1$) kullanır, böylece $\phi^{n+2} = \phi^{n+1} + \phi^n$ olur ve $n + 1$ ile $n$ için olan iki sınır toplanır. $n = 1$ durumu `Real.goldenRatio_lt_two` lemmasını kullanır. `avl_size` teoremi ikisini birleştirir: $n \ge N(h)$ düğümlü, $h$ yüksekliğindeki bir ağaç için $\phi^{h+1} \le n + 1$ olur, yani $h \le \log_\phi(n + 1) - 1 < 1.441 \log_2(n + 1)$.

`minAVL` fonksiyonu ve üç teorem yenidir ve kütüphanede yoktur. Yalnızca aritmetiği ispatlarlar. Mathlib'de AVL ağacı yoktur, bu yüzden $h$ yüksekliğindeki en küçük AVL ağacının $N(h)$ düğümü olduğu iddiası Lean'de ifade edilmemiştir. Kırmızı-siyah ağaçların yüksekliğine ilişkin sınırlar da ifade edilmemiştir. @thm:dst-chaining, @thm:dst-universal ve @thm:dst-open-addressing içindeki özetleme sınırları da öyledir. Bunların Lean'de ispatı yeni bir çalışma olurdu.
