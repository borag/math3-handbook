---
title: Lean'de akışlar
source: content/D12-algorithms/09-network-flows/08-flw-lean.md
source_hash: "90f5342f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Fin n üzerinde ağlar {#sec:flw-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Mathlib'de bu yazının yazıldığı sırada ağ akışları yoktur. `Fin n` üzerindeki bir ağda kapasiteler ve akış, köşe ikilileri üzerinde tanımlı fonksiyonlardır. Kod tam sayı değerler kullanır; bu, @thm:flw-integrality teoremindeki ağlara uygundur. Toplamlar `Finset.sum` ile alınır ve `∑ u ∈ S, ...` diye yazılır. `Sᶜ` ise `Fin n` içinde sonlu bir `S` kümesinin tümleyenidir.

```lean
open Finset

structure Network (n : ℕ) where
  cap : Fin n → Fin n → ℤ
  s : Fin n
  t : Fin n

def IsFlow {n : ℕ} (N : Network n) (f : Fin n → Fin n → ℤ) : Prop :=
  (∀ u v, 0 ≤ f u v ∧ f u v ≤ N.cap u v) ∧
    ∀ v, v ≠ N.s → v ≠ N.t → ∑ u, f u v = ∑ w, f v w

def value {n : ℕ} (N : Network n) (f : Fin n → Fin n → ℤ) : ℤ :=
  ∑ v, (f N.s v - f v N.s)

def netFlow {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) : ℤ :=
  ∑ u ∈ S, ∑ v ∈ Sᶜ, (f u v - f v u)

def capacity {n : ℕ} (N : Network n) (S : Finset (Fin n)) : ℤ :=
  ∑ u ∈ S, ∑ v ∈ Sᶜ, N.cap u v
```

`IsFlow`, kapasite koşulu ve korunumla birlikte @def:flw-flow tanımıdır; `value` ise $|f|$ değeridir. Bir `S` kümesi için `netFlow f S`, $T = S^c$ olmak üzere $f(S, T) - f(T, S)$ değeridir ve `capacity N S`, @def:flw-cut içindeki $c(S, T)$ değeridir.

## Bir kesimden geçen net akış

@lem:flw-cut-flow lemmasının ispatı iki adımdan oluşur. $S \times S$ üzerindeki toplam sadeleşir ve $S \times V$ üzerindeki toplam, $S$ ve $T$ üzerindeki parçalara ayrılır. Kod iki adımı da herhangi bir `f` fonksiyonu için ispatlar.

```lean
theorem inside_zero {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) :
    ∑ u ∈ S, ∑ v ∈ S, (f u v - f v u) = 0 := by
  simp only [Finset.sum_sub_distrib]
  rw [Finset.sum_comm]
  exact sub_self _

theorem out_minus_in {n : ℕ} (f : Fin n → Fin n → ℤ) (S : Finset (Fin n)) :
    ∑ u ∈ S, ∑ v, (f u v - f v u) = netFlow f S := by
  have h : ∀ u, ∑ v, (f u v - f v u) =
      ∑ v ∈ S, (f u v - f v u) + ∑ v ∈ Sᶜ, (f u v - f v u) :=
    fun u => (Finset.sum_add_sum_compl S _).symm
  rw [Finset.sum_congr rfl (fun u _ => h u), Finset.sum_add_distrib, inside_zero, zero_add]
  rfl

def ex : Network 4 :=
  { cap := fun u v => match u.val, v.val with
      | 0, 1 => 3 | 0, 2 => 2 | 1, 2 => 1 | 1, 3 => 2 | 2, 3 => 3 | _, _ => 0
    s := 0, t := 3 }

def exFlow : Fin 4 → Fin 4 → ℤ := fun u v => match u.val, v.val with
  | 0, 1 => 3 | 0, 2 => 2 | 1, 2 => 1 | 1, 3 => 2 | 2, 3 => 3 | _, _ => 0

#eval (value ex exFlow, netFlow exFlow {0}, netFlow exFlow {0, 1}, netFlow exFlow {0, 2},
  capacity ex {0}, capacity ex {0, 1}, capacity ex {0, 2})
-- (5, 5, 5, 5, 5, 5, 6)

example : IsFlow ex exFlow := by
  refine ⟨fun u v => ?_, fun v hs ht => ?_⟩
  · fin_cases u <;> fin_cases v <;> decide
  · fin_cases v <;> simp_all [ex, exFlow, Fin.sum_univ_four]
```

`inside_zero` içinde `Finset.sum_sub_distrib` lemması, farkların toplamını iki çift toplamın farkına ayırır. `Finset.sum_comm` lemması birincisinde toplama sırasını değiştirir ve sonra iki toplam birbirine eşit olur. `out_minus_in` içinde `Finset.sum_add_sum_compl`, `Fin n` üzerindeki her iç toplamı `S` ve `Sᶜ` üzerindeki parçalara ayırır ve `Finset.sum_add_distrib` parçaları toplar. Korunumla birlikte `out_minus_in` eşitliğinin sol tarafı $|f|$ olur ve bu, @lem:flw-cut-flow sonucunu verir.

`ex` ağının köşeleri $0, 1, 2, 3$, kaynağı 0, kuyusu 3'tür ve beş yayı vardır. `exFlow` akışı her yayı doldurur ve değeri 5'tir. `#eval` üç kesimden geçen net akışın 5 olduğunu gösterir; lemma da bunu söyler. Kapasiteler 5, 5 ve 6'dır; bu yüzden ilk iki kesim en küçük kesimlerdir ve @prop:flw-weak-duality gereğince akış bir en büyük akıştır. Son `example`, `exFlow` fonksiyonunun bir akış olduğunu bütün ikililer üzerinde `fin_cases` ve `decide` ile ispatlar. Tanımlar ve iki teorem yenidir. @thm:flw-max-flow-min-cut ve @thm:flw-integrality bu yazının yazıldığı sırada Mathlib'de yoktur ve burada ispatlamıyoruz.

## Mathlib'de Hall teoremi

Mathlib, Hall teoremini iki biçimde ispatlar. Birincisi, `t : ι → Finset α` sonlu kümeler ailesi içindir. `#s ≤ #(s.biUnion t)` koşulu, her `s` alt ailesinin en az `#s` elemanı kapsadığını söyler ve her `x` için `f x ∈ t x` olan bire bir bir `f` fonksiyonu, farklı temsilcilerden oluşan bir sistemdir. İkinci biçim, iki parçalı bir `SimpleGraph` içindir ve bir mükemmel eşleme verir.

```lean
example {ι α : Type*} [DecidableEq α] (t : ι → Finset α) :
    (∀ s : Finset ι, #s ≤ #(s.biUnion t)) ↔
      ∃ f : ι → α, Function.Injective f ∧ ∀ x, f x ∈ t x :=
  Finset.all_card_le_biUnion_card_iff_exists_injective t

example {V : Type*} {G : SimpleGraph V} [G.LocallyFinite] {p₁ p₂ : Set V}
    (h₁ : G.IsBipartiteWith p₁ p₂) (h₂ : ∀ s : Set V, s.ncard ≤ (⋃ x ∈ s, G.neighborSet x).ncard) :
    ∃ M : G.Subgraph, M.IsPerfectMatching :=
  SimpleGraph.exists_isPerfectMatching_of_forall_ncard_le h₁ h₂
```

Birinci örnek, $U = \iota$, $W = \alpha$ ve $N(\{x\}) =$ `t x` için @prop:flw-hall önermesidir. Mathlib bunu akışlarla değil, ailenin büyüklüğü üzerinden tümevarımla ispatlar. İkinci örnekte koşul, her iki tarafta da bütün $X$ köşe kümeleri için $|N(X)| \ge |X|$ olmasını ister ve sonuç bir mükemmel eşlemedir.
