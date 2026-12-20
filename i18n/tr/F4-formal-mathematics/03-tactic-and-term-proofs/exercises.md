---
title: Alıştırmalar
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/exercises.md
source_hash: "8d473f57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tac-ten-facts {level=1 lean=true}
F1, Bölüm 1'deki her olguyu iki kez ispatlayın: bir kez taktik kipinde, bir kez de `by` kullanmadan bir terim olarak.

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := sorry
example (p q : Prop) (h : p ∧ q) : p := sorry
example (p q : Prop) (hp : p) : p ∨ q := sorry
example (p q : Prop) (h : p ∨ q) : q ∨ p := sorry
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := sorry
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := sorry
example (p : Prop) (hp : p) : ¬¬p := sorry
example (p q : Prop) : p ∧ q ↔ q ∧ p := sorry
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := sorry
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := sorry
```
:::

::: exercise exr:tac-read-state {level=1}
İşte bir taktik durumu.

```text
case succ
k : ℕ
ih : 2 ∣ k * (k + 1)
⊢ 2 ∣ (k + 1) * (k + 1 + 1)
```

(a) Bu hedefi hangi taktik oluşturdu ve önerme neydi? (b) `ih` hipotezinin tipi nedir ve neden burada? (c) Kaç hedef var? (d) `exact ih` burada ne yapar?
:::

::: exercise exr:tac-intro-apply {level=1 lean=true}
Her önermeyi yalnızca `intro`, `apply` ve `exact` ile ispatlayın. Sonra terimi `#print` ile yazdırın ve terimin her parçasını bir taktikle eşleştirin.

```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := sorry
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := sorry
```
:::

::: exercise exr:tac-rcases {level=1 lean=true}
Her önermeyi bir `obtain` ve birkaç taktik daha ile ispatlayın.

```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := sorry
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := sorry
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := sorry
```
:::

::: exercise exr:tac-show-term {level=2 lean=true}
Her taktik bloğunun önüne `show_term` koyun ve yazdırdığı terimi okuyun. Her biri için, terimin hangi parçasını hangi taktiğin yazdığını söyleyin.

```lean
example (p q : Prop) (h : p ∧ q) : q ∧ p := by
  obtain ⟨hp, hq⟩ := h
  exact ⟨hq, hp⟩
example (p q : Prop) (hq : q) : p → q := by
  intro _
  exact hq
example (p q : Prop) (h : p ∨ q) (hp : ¬p) : q := by
  rcases h with h1 | h2
  · exact absurd h1 hp
  · exact h2
example (n : ℕ) : n + 0 = n := by
  rfl
example (a b : ℕ) (h : a = b) : b = a := by
  rw [h]
```
:::

::: exercise exr:tac-calc {level=2 lean=true}
Her eşitsizliği bir `calc` zinciriyle ispatlayın. Her adıma kendi ispatını verin.

```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := sorry
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := sorry
```
:::

::: exercise exr:tac-ext {level=2 lean=true}
F1, Bölüm 5'teki şu önermeyi ispatlayın: bir kesişimin ters görüntüsü, ters görüntülerin kesişimidir. `ext x` ile başlayın ve `constructor` ile `rintro` kullanın.

```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := sorry
```
:::

::: exercise exr:tac-rw-term {level=2 lean=true}
Aşağıdaki önermeyi `Eq.mpr` ve `congrArg` kullanan, hiç taktik içermeyen bir terimle ispatlayın. Sonra `rw [h]` ile ispatlayın ve teriminizi `show_term` ile yazdırılan terimle karşılaştırın.

```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := sorry
```
:::

::: exercise exr:tac-structure {level=2 lean=true}
Aşağıdaki ispat doğrudur ama yapısı görünmüyor. Onu odak noktalarıyla yeniden yazın. Sonra `match` ile bir terim olarak yazın.

```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  left
  exact ⟨hp, hq⟩
  right
  exact ⟨hp, hr⟩
```
:::

::: exercise exr:tac-term-or-tactic {level=2 lean=true}
Birinci ispatı taktik kipinde, ikincisini terim olarak yazın. Her biri için hangi biçim daha açıktır ve neden?

```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r :=
  fun h hp hq => h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 := by
  apply h
  apply h
  exact h0
```
:::

::: exercise exr:tac-push-neg {level=3 lean=true}
`by_contra` ve `push Not` ile ispatlayın: her $\varepsilon > 0$ için en çok $y + \varepsilon$ olan bir $x$ gerçek sayısı en çok $y$'dir. İspatı önce F1'deki gibi kâğıt üzerinde yazın.

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := sorry
```
:::

::: exercise exr:tac-odd-sum {level=3 lean=true}
F1, Bölüm 7'deki ilk $n$ tek sayının toplamı formülünü tümevarımla ispatlayın. İspatınızın hedef ağacını @fig:tac-goal-tree içindeki gibi çizin.

```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := sorry
```
:::

::: exercise exr:tac-bernoulli {level=3 lean=true}
$x \ge -1$ için Bernoulli eşitsizliğini, yani $1 + nx \le (1 + x)^n$ eşitsizliğini $n$ üzerinden tümevarımla ispatlayın. Tümevarım adımını bir `calc` zinciri olarak yazın.

```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := sorry
```
:::

::: exercise exr:tac-axioms {level=3 lean=true}
Lean ve Mathlib'in şu beş teoremi üzerinde `#print axioms` çalıştırın. Her biri için hangi aksiyomları kullandığını söyleyin ve ispatının neden bunlara ihtiyaç duyduğuna ya da duymadığına bir gerekçe verin.

```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```
:::

::: exercise exr:tac-diaconescu {level=4 lean=true source=diaconescu1975}
Lean'in aksiyomlarından, Diaconescu'nun yöntemiyle üçüncü hâlin olmazlığını ispatlayın. `x : Prop` için `U x`, `x = True ∨ p` olsun ve `V x`, `x = False ∨ p` olsun. İkisi de bir `x` için doğrudur, bu yüzden `Classical.choose`, `U u` olan bir `u` ve `V v` olan bir `v` seçer. (a) İki olgudan `u ≠ v ∨ p` olduğunu gösterin. (b) `p` olduğunda `funext` ve `propext` ile `U = V` olduğunu, dolayısıyla `u = v` olduğunu gösterin. (c) `p ∨ ¬p` sonucuna varın. `#print axioms` ile ispatınızın üç aksiyomu kullandığını kontrol edin.

```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := sorry
```
:::

::: exercise exr:tac-native-decide {level=4 lean=true source=demoura2021}
`Nat.Prime 1000003` önermesini `native_decide` ile ve `norm_num` ile ispatlayın ve iki ispat için `#print axioms` çıktısını karşılaştırın. Sonra `decide` deneyin. `decide` ile neyin ters gittiğini ve çekirdeğin `native_decide` ispatını neden kendisinin kontrol edemediğini açıklayın. `native_decide` ispatını kabul etmek için neye güvenmelisiniz?
:::

::: exercise exr:tac-goal-engine {level=2 compute=true}
`examples/F4/goals` motorunda `Intro`, `Apply`, `Split` ve `Exact` taktikleri var. İlk hedefi, tipi amaç olan bir hipotezle kapatan ve böyle bir hipotez yoksa başarısız olan bir `Assumption` taktiği ekleyin. Bunu $(p \times q) \to p \to p$ önermesini ispatlamak için kullanın ve terimi `stlc.Check` ile kontrol edin. Motor, `Assumption` taktiğinin doğru olduğuna dair bir ispata neden ihtiyaç duymaz?
:::
