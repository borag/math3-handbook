---
title: Lean'de indirgeme bağıntıları
source: content/D12-algorithms/08-dynamic-programming/08-dyp-lean.md
source_hash: "7fb1ef6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Mathlib'de Fibonacci sayıları {#sec:dyp-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Mathlib, `Nat.fib` fonksiyonunu, `FibTable`'ın yaptığı gibi bir sayı çiftini taşıyan bir döngüyle tanımlar ve `Nat.fib_add_two` indirgeme bağıntısını ispatlar. Aşağıdaki kod, çift kullanan sürümü `fibPair` olarak yeniden yazar ve onun `Nat.fib` değerini hesapladığını ispatlar. İspat $n$ üzerinde bir tümevarımdır ve tümevarım adımı indirgeme bağıntısıdır.

```lean
def fibPair : ℕ → ℕ × ℕ
  | 0 => (0, 1)
  | n + 1 => ((fibPair n).2, (fibPair n).1 + (fibPair n).2)

def fastFib (n : ℕ) : ℕ := (fibPair n).1

theorem fibPair_eq (n : ℕ) : fibPair n = (Nat.fib n, Nat.fib (n + 1)) := by
  induction n with
  | zero => simp [fibPair]
  | succ n ih => simp [fibPair, ih, Nat.fib_add_two]

theorem fastFib_eq (n : ℕ) : fastFib n = Nat.fib n := by
  simp [fastFib, fibPair_eq]

#eval fastFib 90
-- 2880067194370816120
```

`fibPair_eq` teoremi, @sec:dyp-subproblems içindeki döngünün döngü değişmezidir: $n$ adım sonra çift $(F_n, F_{n+1})$ değerlerini tutar. İkinci satırdaki her `fibPair` çağrısının argümanı aynı $n$'dir. Derlenmiş kod çifti her $n$ için bir kez hesaplar, bu yüzden `#eval fastFib 90` hemen sonuç verir.

## Pascal üçgeni ve Catalan sayıları

Pascal üçgeninin bir satırı, üstündeki satırdan hesaplanan bir tablodur. `pascalRow` fonksiyonu, satırı, bir konum kaydırılmış kendisiyle toplar. İlk örnek, 6. satırı `decide` ile `Nat.choose` değerleriyle karşılaştırır. İkincisi, bu tabloyu dolduran kural olan `Nat.choose_succ_succ` indirgeme bağıntısıdır. Üçüncüsü, Catalan sayılarının `catalan_succ` indirgeme bağıntısıdır; bu sayılar @sec:dyp-chains içindeki bir matris zincirinin sıralarını sayar.

```lean
def pascalRow : ℕ → List ℕ
  | 0 => [1]
  | n + 1 => List.zipWith (· + ·) (0 :: pascalRow n) (pascalRow n ++ [0])

#eval pascalRow 6
-- [1, 6, 15, 20, 15, 6, 1]

example : pascalRow 6 = (List.range 7).map (Nat.choose 6) := by decide

example (n k : ℕ) : (n + 1).choose (k + 1) = n.choose k + n.choose (k + 1) :=
  Nat.choose_succ_succ n k

example (n : ℕ) : catalan (n + 1) = ∑ i : Fin n.succ, catalan i * catalan (n - i) :=
  catalan_succ n

#eval (List.range 8).map catalan
-- [1, 1, 2, 5, 14, 42, 132, 429]
```

## Kaba kuvvetle ortak alt diziler

`lcsLength` tanımı @def:dyp-lcs tanımını doğrudan izler. `xs` dizisinin tüm $2^m$ alt dizisini `List.sublists` ile listeler, bunlardan `ys` dizisinin de alt dizisi olanları tutar ve en büyük uzunluğu alır. Bu, @thm:dyp-lcs teoreminin kaçındığı üstel aramadır, ama uzunluğu 7 olan kelimeler için @fig:dyp-lcs-table içindeki örneği kontrol etmeye yeter.

```lean
def lcsLength (xs ys : List Char) : ℕ :=
  ((xs.sublists.filter (fun s => decide (s.Sublist ys))).map List.length).foldr max 0

def x : List Char := ['A', 'L', 'G', 'E', 'B', 'R', 'A']
def y : List Char := ['L', 'I', 'B', 'R', 'A', 'R', 'Y']

#eval lcsLength x y
-- 4

example : ['L', 'B', 'R', 'A'].Sublist x ∧ ['L', 'B', 'R', 'A'].Sublist y := by decide

example : ∀ s ∈ x.sublists, s.Sublist y → s.length ≤ 4 := by decide +kernel

example (s : List Char) : s ∈ x.sublists ↔ s.Sublist x := List.mem_sublists
```

Mathlib, “$s$, $x$'in bir alt dizisidir” için `List.Sublist s x` yazar ve `List.mem_sublists`, `x.sublists` listesinin tam olarak bunları içerdiğini söyler. İlk örnek, LBRA'nın ALGEBRA ile LIBRARY'nin ortak alt dizisi olduğunu gösterir. İkincisi, ALGEBRA'nın 128 alt dizisinin hepsini kontrol eder ve 4'ten uzun hiçbirinin LIBRARY'nin alt dizisi olmadığını gösterir. Böylece @fig:dyp-lcs-table içindeki gibi $\operatorname{lcs}(\text{ALGEBRA}, \text{LIBRARY}) = 4$ olur. `decide +kernel` seçeneği, çekirdeğin karar yöntemini doğrudan değerlendirmesini sağlar ve bu arama için daha hızlıdır.
