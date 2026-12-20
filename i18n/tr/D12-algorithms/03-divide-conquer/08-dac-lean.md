---
title: Lean'de böl ve yönet
source: content/D12-algorithms/03-divide-conquer/08-dac-lean.md
source_hash: "2a19791a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lean'de indirgeme bağıntıları ve dönüşümler {#sec:dac-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Lean kütüphanesinde Akra-Bazzi teoremi, karmaşık sayılardaki birim kökler, $N$ modülündeki tam sayılar üzerinde bir dönüşüm ve Lagrange interpolasyonu vardır. Aşağıdaki listeler, `import Mathlib` ve `set_option autoImplicit false` başlığıyla tek bir dosya olarak derlenir.

## Akra-Bazzi teoremi

`AkraBazziRecurrence T g a b r` yapısı, doğal sayılar üzerindeki bir `T` fonksiyonu için @def:dac-akra-bazzi-recurrence içindeki varsayımları tutar. Parçalar sonlu bir `α` tipiyle indekslenir, çağrı büyüklükleri `r i n` ile gösterilir ve `h_rec` alanı, büyük `n` için `T n = (∑ i, a i * T (r i n)) + g n` indirgeme bağıntısıdır. `dist_r_b` alanı, `r i n - b i * n` değerinin `n / (log n) ^ 2` değerinden daha yavaş büyüdüğünü söyler. Bu, taban ve tavan fonksiyonlarına izin verir.

```lean
open Asymptotics Filter in
example {α : Type*} [Fintype α] [Nonempty α] {T : ℕ → ℝ} {g : ℝ → ℝ}
    {a b : α → ℝ} {r : α → ℕ → ℕ} (R : AkraBazziRecurrence T g a b r) :
    T =Θ[atTop] AkraBazziRecurrence.asympBound g a b :=
  R.isTheta_asympBound

example {T : ℕ → ℝ} {g : ℝ → ℝ} {r : Fin 2 → ℕ → ℕ}
    (R : AkraBazziRecurrence T g ![1, 1] ![1/3, 2/3] r) :
    AkraBazziRecurrence.p ![1, 1] ![1/3, 2/3] = 1 := by
  apply R.injective_sumCoeffsExp
  show ∑ i, _ * _ ^ AkraBazziRecurrence.p _ _ = ∑ i, _ * _ ^ (1 : ℝ)
  rw [R.sumCoeffsExp_p_eq_one]
  simp [Fin.sum_univ_two]
  norm_num

example : AkraBazziRecurrence.GrowsPolynomially (fun x => x) :=
  AkraBazziRecurrence.growsPolynomially_id
```

İlk örnek @thm:dac-akra-bazzi teoremidir. `asympBound g a b n` sınırı, integralin yerine bir toplam içeren $n^p + n^p \sum_{u < n} g(u)/u^{p+1}$ ifadesidir ve `p a b` üstür. İkinci örnek, @ex:dac-third-recurrence içindeki indirgeme bağıntısı için $p = 1$ bulur. Kütüphane, $p \mapsto \sum_i a_i b_i^p$ fonksiyonunun bire bir olduğunu ispatlar ve `sumCoeffsExp_p_eq_one` toplamın `p a b` noktasında 1 olduğunu söyler. Bu yüzden toplamın $p = 1$ noktasında 1 olduğunu göstermek yeterlidir. Son örnek, @def:dac-polynomial-growth anlamında birim fonksiyonun polinom büyümeye sahip olduğunu söyler.

## Birim kökler, dönüşümler ve interpolasyon

```lean
open Complex in
example (n : ℕ) (hn : 1 < n) :
    ∑ k ∈ Finset.range n, exp (2 * Real.pi * I / n) ^ k = 0 :=
  (isPrimitiveRoot_exp n (by omega)).geom_sum_eq_zero hn

open Complex in
example (m : ℕ) (hm : 0 < m) :
    IsPrimitiveRoot (exp (2 * Real.pi * I / (2 * m : ℕ)) ^ 2) m :=
  (isPrimitiveRoot_exp (2 * m) (by omega)).pow (by omega) rfl

open ZMod in
example (N : ℕ) [NeZero N] (Φ : ZMod N → ℂ) :
    𝓕 (𝓕 Φ) = fun j => (N : ℂ) • Φ (-j) :=
  dft_dft Φ

example (s : Finset ℕ) (v r : ℕ → ℚ) (hv : Set.InjOn v s) (i : ℕ)
    (hi : i ∈ s) : (Lagrange.interpolate s v r).eval (v i) = r i :=
  Lagrange.eval_interpolate_at_node r hv hi

example (s : Finset ℕ) (v r : ℕ → ℚ) (hv : Set.InjOn v s) :
    (Lagrange.interpolate s v r).degree < s.card :=
  Lagrange.degree_interpolate_lt r hv
```

`Complex.isPrimitiveRoot_exp`, $e^{2\pi i/n}$ sayısının ilkel bir $n$. dereceden birim kök olduğunu söyler. `IsPrimitiveRoot.geom_sum_eq_zero` ise kuvvetlerinin toplamını verir. Bu, @prop:dac-inverse-transform ifadesinin arkasındaki olgudur. İkinci örnek @lem:dac-halving lemmasıdır. `𝓕` ile yazılan `ZMod.dft`, $N$ modülündeki tam sayılar üzerinde tanımlı bir $\Phi$ fonksiyonunu $k \mapsto \sum_j e^{-2\pi i jk/N} \Phi(j)$ fonksiyonuna götürür. Kökü, bizim kökümüzün tersi olan $\omega^{-1}$ değeridir. `ZMod.dft_dft`, iki dönüşümün $N \Phi(-j)$ verdiğini söyler ve bu, tersine çevirmedir. Son iki örnek, @prop:dac-interpolation önermesinin varlık yarısıdır: `Lagrange.interpolate s v r` polinomu, `v i` noktalarında `r i` değerlerini alır ve derecesi nokta sayısından küçüktür.

## Maliyetler

Kütüphane, bir algoritmanın işlem sayısı hakkında hiçbir şey söylemez. @thm:dac-karatsuba ve @thm:dac-fft içindeki sayıları indirgeme bağıntılarıyla tanımlayıp çözebiliriz:

```lean
/-- Digit products of Karatsuba's method on `2 ^ k` digits. -/
def karatsubaCount : ℕ → ℕ
  | 0 => 1
  | k + 1 => 3 * karatsubaCount k

theorem karatsubaCount_eq (k : ℕ) : karatsubaCount k = 3 ^ k := by
  induction k with
  | zero => rfl
  | succ k ih => rw [karatsubaCount, ih, pow_succ, mul_comm]

/-- Additions of the FFT on `2 ^ k` inputs. -/
def fftAdds : ℕ → ℕ
  | 0 => 0
  | k + 1 => 2 * fftAdds k + 2 ^ (k + 1)

theorem fftAdds_eq (k : ℕ) : fftAdds k = k * 2 ^ k := by
  induction k with
  | zero => rfl
  | succ k ih => rw [fftAdds, ih, pow_succ]; ring

#eval (List.range 8).map fun k => (4 ^ k, karatsubaCount k)
-- [(1, 1), (4, 3), (16, 9), (64, 27), (256, 81), (1024, 243), (4096, 729), (16384, 2187)]
#eval (List.range 8).map fftAdds
-- [0, 2, 8, 24, 64, 160, 384, 896]
```

İlk `#eval`, $n = 2^k$ için $n^2 = 4^k$ ve $3^k$ değerlerini listeler. Bunlar @fig:dac-karatsuba içindeki iki sayıdır. İkincisi $n \log_2 n$ değerlerini listeler. `karatsubaCount` ve `fftAdds` tanımları ile bunların iki teoremi yenidir ve kütüphanede yoktur. Bunlar bir programın değil, indirgeme bağıntılarının sayılarını ifade eder. Bir programın bu sayıda işlem yaptığını gösteren bir Lean ispatı için bir maliyet modeli gerekir ve bu yeni bir çalışma olurdu.
