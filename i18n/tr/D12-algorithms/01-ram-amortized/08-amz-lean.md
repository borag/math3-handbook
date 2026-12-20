---
title: Lean'de maliyet
source: content/D12-algorithms/01-ram-amortized/08-amz-lean.md
source_hash: "12bb25eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean, kelime RAM'i bilmez ve Mathlib'de bir programın çalışma süresi diye bir kavram yoktur. Bunun olağan çaresi, adımların sayısını algoritmanın yanına bir fonksiyon olarak yazmak ve bu fonksiyon hakkındaki olguları ispatlamaktır. Bu kısım bunu Öklid algoritması ve ikili sayaç için yapar, sonra dinamik dizinin kopyalarının toplamını kontrol eder. Buradaki kodlar Lean 4.36.0 ve Mathlib ile derlenir. Bu bölümdeki potansiyel yöntemi ve sınırlar Mathlib'de yoktur.

## Bir adım sayacı

`euclidSteps a b` fonksiyonu, @alg:euclid içindeki döngünün geçişlerini sayar. Döngünün yaptığı gibi kendini $(b, a \bmod b)$ üzerinde çağırır. Lean özyinelemeyi ancak her çağrıda azalan bir ölçüyle kabul eder ve bu ölçü, @prop:amz-euclid-variant içindeki varyanttır. `termination_by b` satırı varyantı adlandırır, `decreasing_by` ise $b \neq 0$ iken $a \bmod b < b$ olduğunu ispatlar.

```lean
/-- The number of passes of Euclid's loop on `(a, b)`. -/
def euclidSteps (a b : ℕ) : ℕ :=
  if h : b = 0 then 0 else 1 + euclidSteps b (a % b)
termination_by b
decreasing_by exact Nat.mod_lt a (Nat.pos_of_ne_zero h)

#eval euclidSteps 89 55   -- 9

theorem euclidSteps_le (a b : ℕ) : euclidSteps a b ≤ b := by
  induction b using Nat.strong_induction_on generalizing a with
  | _ b ih =>
    rw [euclidSteps]
    split_ifs with h
    · omega
    · have hr := Nat.mod_lt a (Nat.pos_of_ne_zero h)
      have := ih (a % b) hr b
      omega
```

Ardışık Fibonacci sayılarından oluşan (89, 55) ikilisi 9 geçiş alır. Teorem, @prop:amz-euclid-variant içindeki ilk sınırdır: en çok $b$ geçiş. $b$ üzerinde güçlü tümevarımla (@thm:strong-induction) ispatlanır. `rw [euclidSteps]` taktiği tanımın bir adımını açar, `split_ifs` ise $b = 0$ ve $b \neq 0$ olmak üzere iki durum verir. İkinci durumda $a \bmod b < b$ için tümevarım varsayımı, ilk geçişten sonra en çok $a \bmod b$ geçiş olduğunu söyler ve `omega` 1'i ekler. $2 \lfloor \log_2 b \rfloor + 2$ sınırı için @prop:div-euclid-halving ve her seferinde iki geçiş üzerinden bir tümevarım gerekir.

## Sayaç

Sayaç, en düşük bit önce gelen bir bit listesidir. `incr` fonksiyonu yeni listeyi ve çevrilen bit sayısını döndürür, `run n` ise $n$ artırmadan sonraki bitleri ve çevirmelerin toplam sayısını döndürür.

```lean
/-- One increment of a binary counter, lowest bit first.
It returns the new bits and the number of bits flipped. -/
def incr : List Bool → List Bool × ℕ
  | [] => ([true], 1)
  | false :: bs => (true :: bs, 1)
  | true :: bs => (false :: (incr bs).1, (incr bs).2 + 1)

/-- The bits after `n` increments from zero, and the total number of flips. -/
def run : ℕ → List Bool × ℕ
  | 0 => ([], 0)
  | n + 1 => ((incr (run n).1).1, (run n).2 + (incr (run n).1).2)

#eval run 16   -- ([false, false, false, false, true], 31)

example : ∀ n < 65, (run n).2 + (run n).1.count true = 2 * n := by decide
```

Çıktı, 16 artırmanın 10000 bitlerini bıraktığını ve @fig:amz-counter içindeki gibi 31 bit çevirdiğini söyler. Son satır, @thm:amz-counter teoreminin $\text{çevirme} + s(n) = 2n$ biçimidir. Burada `count true`, birlerin sayısı olan $s(n)$'dir. `decide` taktiği ifadeyi her $n < 65$ için değerlendirir ve böylece 65 durumu kontrol eder. Bu bir testtir, tüm $n$ için bir ispat değildir. Tüm $n$ için bir ispat, birlerin sayısını $\Phi$ olarak alan @ex:amz-counter-potential içindeki potansiyel argümanını izlerdi.

## Logaritmalar ve dizinin kopyaları

Mathlib'de doğal sayılar üzerinde iki ikili logaritma vardır. `Nat.log 2 n` değeri $\lfloor \log_2 n \rfloor$, `Nat.clog 2 n` değeri ise $\lceil \log_2 n \rceil$'dir. @thm:amz-dynamic-array ispatı, $2^j \le n - 1$ olan $1 + 2 + \dots + 2^j$ kopyalarını toplar ve sonraki kod bu toplamın $2n$'den küçük olduğunu kontrol eder.

```lean
/-- 1 + 2 + 4 + ⋯ + 2^(k-1) = 2^k - 1. -/
theorem sum_pow_two (k : ℕ) : ∑ j ∈ Finset.range k, 2 ^ j + 1 = 2 ^ k := by
  induction k with
  | zero => simp
  | succ k ih => rw [Finset.sum_range_succ, pow_succ]; omega

/-- The doubling array copies 2^j items for each 2^j ≤ n - 1: fewer than 2n in all. -/
theorem copies_lt (n : ℕ) (hn : 2 ≤ n) :
    ∑ j ∈ Finset.range (Nat.log 2 (n - 1) + 1), 2 ^ j < 2 * n := by
  have h1 : ∑ j ∈ Finset.range (Nat.log 2 (n - 1) + 1), 2 ^ j < 2 ^ (Nat.log 2 (n - 1) + 1) :=
    Nat.geomSum_lt le_rfl (fun k hk => Finset.mem_range.mp hk)
  have h2 : 2 ^ Nat.log 2 (n - 1) ≤ n - 1 := Nat.pow_log_le_self 2 (by omega)
  rw [pow_succ] at h1
  omega

example (n : ℕ) : n < 2 ^ (Nat.log 2 n + 1) := Nat.lt_pow_succ_log_self (by norm_num) n
example (n : ℕ) : n ≤ 2 ^ Nat.clog 2 n := Nat.le_pow_clog (by norm_num) n

#eval (Nat.log 2 1000, Nat.clog 2 1000)   -- (9, 10)
```

İlk teorem, `Finset.sum_range_succ` ile tümevarımla elde edilen geometrik toplamdır. İkincisi onu kullanmaz. `Nat.geomSum_lt` sınırını alır; bu sınır, $j < k$ olan farklı $2^j$ kuvvetlerinin toplamının $2^k$'den küçük olduğunu söyler. Ayrıca $2^{\lfloor \log_2 m \rfloor} \le m$ olgusunu veren `Nat.pow_log_le_self` kullanılır. Sonra `omega` bitirir, çünkü en büyük $j$ için $2^{j+1} = 2 \cdot 2^j \le 2(n - 1)$ olur. İki örnek, taban ve tavan fonksiyonlarının Mathlib'in diliyle tanımlarıdır ve son satır $2^9 \le 1000 \le 2^{10}$ olduğunu gösterir.
