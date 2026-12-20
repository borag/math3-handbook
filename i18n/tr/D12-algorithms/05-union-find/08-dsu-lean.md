---
title: Lean'de birleştir-bul
source: content/D12-algorithms/05-union-find/08-dsu-lean.md
source_hash: "46460b40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de ayrık kümeler ve Ackermann fonksiyonu {#sec:dsu-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona dayanmaz. Batteries kütüphanesinde ranka göre birleştirme ve yol sıkıştırma kullanan bir ayrık küme ormanı vardır, Mathlib'de de Ackermann fonksiyonunun bir biçimi vardır. Aşağıdaki listeler, `import Mathlib` ve `set_option autoImplicit false` başlığıyla Lean 4.36.0 altında tek bir dosya olarak derlenir. $O(m \log^{*} n)$ ve $O(m \, \alpha(n))$ sınırları kütüphanelerde yoktur.

## Batteries yapısı

`Batteries.UnionFind`, her biri bir ebeveyn ve bir rank taşıyan düğümlerden oluşan bir dizi tutar. Yapı ayrıca iki ispat tutar: her ebeveyn dizinin bir indeksidir ve her rank, ebeveynin rankından küçüktür. İkinci ispat, @prop:dsu-rank-properties önermesinin 1. özelliğidir. İşlemlerin tipleri şunlardır:

```lean
UnionFind.union : (self : UnionFind) → Fin self.size → Fin self.size → UnionFind
UnionFind.find : (self : UnionFind) → Fin self.size → (s : UnionFind) × { _root // s.size = self.size }
UnionFind.Equiv : UnionFind → ℕ → ℕ → Prop
```

`Fin self.size` tipindeki argümanlar, aralıkta olduklarının ispatını taşıyan indekslerdir. Bir bulma işlemi yeni bir yapıyı, yani eski yapının yol sıkıştırmadan sonraki hâlini, kökle birlikte döndürür. Lean'de burada değiştirilebilir durum yoktur, bu yüzden her işlem değişmiş yapıyı döndürür. `Equiv u a b` bağıntısı, `a` ile `b`'nin aynı köke sahip olduğunu söyler. Bu, sınıfları kümeler olan denklik bağıntısıdır.

```lean
open Batteries

/-- Six sets {0}, {1}, ..., {5}. -/
def six : UnionFind := (List.replicate 6 ()).foldl (fun u _ => u.push) {}

/-- The unions of {0, 1}, {2, 3} and then {1, 3}. -/
def joined : UnionFind := ((six.union! 0 1).union! 2 3).union! 1 3

#eval (joined.rootD 0, joined.rootD 3, joined.rootD 4)          -- (3, 3, 4)
#eval ((joined.checkEquivD 0 3).2, (joined.checkEquivD 0 4).2)  -- (true, false)
#eval (joined.rank 0, joined.rank 1, joined.rank 2)             -- (0, 1, 0)

/-- After `union x y`, the elements `x` and `y` are equivalent. -/
example (u : UnionFind) (x y : Fin u.size) : (u.union x y).Equiv x y :=
  UnionFind.equiv_union.2 (Or.inr (Or.inl ⟨UnionFind.Equiv.rfl, UnionFind.Equiv.rfl⟩))

/-- Ranks grow from a node to its parent. -/
example (u : UnionFind) (i : ℕ) (h : u.parent i ≠ i) : u.rank i < u.rank (u.parent i) :=
  UnionFind.rank_lt h
```

`push` bir elemanlı yeni bir küme ekler. `union!` doğal sayılar alır ve aralığı çalışırken kontrol eder. Çıktı, 0 ve 3'ün kökünün 3 olduğunu, 4'ün ise hâlâ kendi kümesinde olduğunu gösterir. `rootD` ebeveynleri değiştirmeden izler, `checkEquivD` ise iki kökü karşılaştırır. `equiv_union` lemması, bir birleştirmeden sonraki bağıntıyı anlatır: `a` ile `b`, daha önce denkseler ya da biri `x` ile, öbürü `y` ile denkse denktir.

## Ackermann fonksiyonu

Sıradaki liste, $A_k(j)$ fonksiyonunu @def:dsu-ackermann tanımındaki gibi tanımlar. `f^[i]` gösterimi, `f`'nin $i$-inci yinelemesidir. Liste, @prop:dsu-ackermann-values önermesindeki $A_1$ ve $A_2$ formüllerini ispatlar ve @sec:dsu-ackermann kısmındaki değerler için $\alpha(n)$ değerini hesaplar.

```lean
/-- Ackermann's function in the form of the chapter. -/
def A : ℕ → ℕ → ℕ
  | 0, j => j + 1
  | k + 1, j => (A k)^[j + 1] j

theorem A_zero : A 0 = Nat.succ := funext fun _ => rfl

theorem A_one (j : ℕ) : A 1 j = 2 * j + 1 := by
  rw [A, A_zero, Nat.succ_iterate]; omega

theorem A_one_iterate (i j : ℕ) : (A 1)^[i] j + 1 = 2 ^ i * (j + 1) := by
  induction i with
  | zero => simp
  | succ i ih => rw [Function.iterate_succ_apply', A_one, pow_succ, mul_comm (2 ^ i) 2, mul_assoc, ← ih]; ring

theorem A_two (j : ℕ) : A 2 j + 1 = 2 ^ (j + 1) * (j + 1) := by
  rw [A]; exact A_one_iterate (j + 1) j

#eval (List.range 4).map (fun k => A k 1)   -- [2, 3, 7, 2047]

/-- The inverse α(n), the least k with n ≤ A k 1; it gives 4 for all n ≤ A 4 1. -/
def alpha (n : ℕ) : ℕ := ((List.range 4).find? (fun k => n ≤ A k 1)).getD 4

#eval [1, 2, 3, 4, 7, 8, 2047, 2048].map alpha   -- [0, 0, 1, 2, 2, 3, 3, 4]
```

`Nat.succ_iterate`, $j + 1$ fonksiyonunun $i$ kez uygulanmasının $j + i$ verdiğini söyler. `A_one_iterate` ispatı, çıkarmayı önleyen $A_1^{(i)}(j) + 1 = 2^i(j + 1)$ özdeşliğiyle @prop:dsu-ackermann-values önermesindeki tümevarımdır. `alpha` fonksiyonu, hiçbir bilgisayarın tutamayacağı $A_4(1)$ değerini hesaplamaz.

## Mathlib fonksiyonu

Mathlib'deki `ack` iki argümanlıdır: `ack 0 n = n + 1`, `ack (m + 1) 0 = ack m 1` ve `ack (m + 1) (n + 1) = ack m (ack (m + 1) n)`. Satırları $A_k$ satırları gibi büyür, ama değerleri farklıdır.

```lean
#check (ack_three : ∀ n, ack 3 n = 2 ^ (n + 3) - 3)
#check (ack_strictMono_left : ∀ n, StrictMono fun m => ack m n)
#check (not_primrec₂_ack : ¬Primrec₂ ack)
#eval (ack 3 5, ack 4 0)   -- (253, 13)
```

`ack_three` satır 3'ü kapalı biçimde verir. `ack_strictMono_left` ise her sütunun satırla birlikte kesin olarak büyüdüğünü söyler, tıpkı $j \ge 1$ için @prop:dsu-ackermann-values önermesinin özellik 2'si gibi. `not_primrec₂_ack`, @sec:dsu-ackermann kısmındaki teoremdir: `ack`, iki argümanlı bir ilkel özyinelemeli fonksiyon değildir. Mathlib'deki ispatı, her ilkel özyinelemeli fonksiyonun `ack`'in bir satırının altında kaldığını gösterir.
