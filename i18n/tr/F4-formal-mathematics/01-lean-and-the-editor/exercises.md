---
title: Alıştırmalar
source: content/F4-formal-mathematics/01-lean-and-the-editor/exercises.md
source_hash: "97f2c337"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ide-first-run {level=1 lean=true}
@sec:ide-install kısmındaki gibi Lean'i, VS Code'u ve Mathlib içeren bir proje kurun ya da web editörünü açın. Aşağıdaki dosyayı yazın, imleci her satırın üzerine getirin ve infoview'un ne gösterdiğini not edin.

```lean
#eval 2 + 2
#eval 2 ^ 100
#check 2 ^ 100
#eval "Lean" ++ " " ++ "4"
```

`2 ^ 100` cevabı 31 basamaklı olduğu hâlde neden kesindir?
:::

::: exercise exr:ide-type-symbols {level=1 lean=true}
Aşağıdaki üç satırı @fig:ide-unicode içindeki kısaltmalarla yazın. Klavyede olmayan on iki sembole ihtiyacınız var. İki Yunan harfini fare ile üzerine gelerek bulun ya da adlarından tahmin edin.

```lean
#check fun (f : ℝ → ℝ) (a : ℝ) ↦ ∀ ε > 0, ∃ δ > 0, ∀ x, |x - a| < δ → |f x - f a| < ε
#check ∀ s t : Set ℕ, s ∩ t ⊆ s ∪ t
#check fun (x : ℝ) ↦ x⁻¹
```

Sonra ilk satırı, $f$ fonksiyonu ve $a$ noktası hakkında bir önerme olarak sözcüklerle yazın.
:::

::: exercise exr:ide-predict {level=1 lean=true}
Her satırın ne yazdıracağını tahmin edin. Sonra satırları çalıştırın ve karşılaştırın.

```lean
#eval (7 : ℕ) / 2
#eval (7 : ℚ) / 2
#eval (7 : ℤ) % 3
#eval (-7 : ℤ) % 3
#eval (2 : ℕ) - 3 + 3
#check (1 : ℚ) < 2
```

Tahmininizin yanlış çıktığı her satır için Lean'in hangi kuralını bilmediğinizi söyleyin.
:::

::: exercise exr:ide-goal-steps {level=1 lean=true}
Aşağıdaki ispatın her satırından sonra hedefin ne olduğunu kâğıda yazın. Sonra ispatı yazın ve her hedefi infoview'da kontrol edin.

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  obtain ⟨l, hl⟩ := h2
  use k * l
  rw [hl, hk]
  ring
```

Mathlib'de `a ∣ b`, `b = a * c` olacak şekilde bir `c` olduğunu söyler.
:::

::: exercise exr:ide-fix-five {level=2 lean=true}
Aşağıdaki dosyaların her birinde bir hata var ve Lean'in iletisi çizgi satırının altında. Hatanın türünü söyleyin ve dosyayı çalıştırmadan önce iletinin yardımıyla düzeltin.

1. Bir ispat terimi.

   ```text
   example (a b : ℝ) (hab : a < b) : a ≤ b := hab
   ---
   Type mismatch
     hab
   has type
     a < b
   but is expected to have type
     a ≤ b
   ```

2. Bir lemma.

   ```text
   example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add_distrib a b c
   ---
   Unknown identifier `mul_add_distrib`
   ```

3. Bir yeniden yazma.

   ```text
   example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
     rw [h]
   ---
   Tactic `rewrite` failed: Did not find an occurrence of the pattern
     x + 0
   in the target expression
     x = 5
   ```

4. İki hedef.

   ```text
   example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
     constructor
     exact hq
   ---
   unsolved goals
   case right
   p q : Prop
   hp : p
   hq : q
   ⊢ p
   ```

5. Bir kare.

   ```text
   example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
     linarith
   ---
   linarith failed to find a contradiction
   x : ℝ
   hx : 2 ≤ x
   a✝ : x ^ 2 < 4
   ⊢ False
   failed
   ```
:::

::: exercise exr:ide-sorry-hunt {level=2 lean=true}
Aşağıdaki dosyada bir tane `sorry` var. Çalıştırmadan önce hangi teoremlerin uyarı aldığını ve hangilerinin `#print axioms` cevabında `sorryAx` bulunduğunu söyleyin. Sonra çalıştırın ve `sorry` yerine bir ispat yazın.

```lean
theorem t1 (n : ℕ) : n ≤ n * n := by
  sorry

theorem t2 (n : ℕ) : n ≤ n * n + 1 := le_trans (t1 n) (Nat.le_succ _)

theorem t3 (n : ℕ) : 0 ≤ n := Nat.zero_le n

theorem t4 : 5 ≤ 5 * 5 + 1 := t2 5

#print axioms t2
#print axioms t3
#print axioms t4
```
:::

::: exercise exr:ide-bullets {level=2 lean=true}
Aşağıdaki ispat doğrudur ama hangi satırın hangi parçayı ispatladığını görmek zordur. İspatı her hedef için bir nokta `·` kullanarak yeniden yazın, öyle ki ispatın biçimi üç parçayı göstersin. Lean'in ispatı yine kabul ettiğini kontrol edin.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  exact hp
  constructor
  exact hq
  exact hr
```
:::

::: exercise exr:ide-mwe {level=2 lean=true}
Aşağıdaki dosya son satırında hata veriyor. Hatanın en küçük çalışan örneğini yapın: aynı türden hatayı gösteren, en çok dört satırlık ve kendi tanımınızı içermeyen bir dosya. Sonra @sec:ide-errors kısmındaki taktiklerden önermeyi ispatlayan birini bulun.

```text
import Mathlib

def u (n : ℕ) : ℕ := 3 * n + 1

theorem u_pos (n : ℕ) : 0 < u n := by
  unfold u
  omega

theorem u_le_sq (n : ℕ) : u n ≤ u n ^ 2 := by
  linarith
```
:::

::: exercise exr:ide-read-docs {level=2 lean=true}
Aşağıdaki üç satırı çalıştırın ve her lemmanın önermesini sözcüklerle yazın. Sonra ilk lemmayı Mathlib belgelerinde bulun ve bulunduğu dosyanın adını söyleyin.

```lean
#check @Finset.sum_range_succ
#check @Nat.lt_two_pow_self
#check @Nat.lt_add_one_of_le
```
:::

::: exercise exr:ide-project {level=3 lean=true}
Mathlib içeren, bu kitabın sürümünde kendi Lake projenizi yapın: `lakefile.toml` ve `lean-toolchain` dosyaları başka bir sürümü gösteriyorsa onları değiştirin ve `lake update` ile `lake exe cache get` komutlarını çalıştırın. İki dosya ekleyin.

1. `MyProject/Odd.lean`, @sec:ide-file kısmındaki `oddSum` tanımını ve `oddSum_eq` teoremini içerir.
2. `MyProject/OddUse.lean`, `MyProject.Odd` dosyasını içe aktarır ve `oddSum 100 = 10000` önermesini hesaplamayla değil, `oddSum_eq` ile ispatlar.

İki dosyayı da `MyProject.lean` içinde içe aktarın ve `lake build` çalıştırın. `Odd.lean` dosyası `MyProject.OddUse` dosyasını da içe aktarırsa ne olur?
:::

::: exercise exr:ide-twice-sum {level=3 lean=true}
$0 + 1 + \dots + n$ toplamının iki katının $n(n + 1)$ olduğunu Lean'de ispatlayın. Model olarak `oddSum_eq` ispatını kullanın ve her satırdan sonra hedefi okuyun.

```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  sorry
```

Önerme neden 2'ye bölme ile değil, 2 çarpanıyla yazılmıştır?
:::

::: exercise exr:ide-source {level=3 lean=true}
`Finset.sum_range_succ` lemmasının kaynağını, projenizden adına tıklayarak (Ctrl ya da Cmd basılı tutarak) açın. Mathlib'in hangi dosyasındadır? Editörün gösterdiği satır toplamlarla değil, çarpımlarla ilgilidir. Onun üstündeki satırı okuyun ve nedenini tahmin edin. Hemen ondan önce hangi teorem gelir? Dosyanın başındaki docstring'i okuyun ve dosyanın ne hakkında olduğunu tek cümleyle söyleyin.
:::

::: exercise exr:ide-release-notes {level=4 source=demoura2021}
Lean'in her sürümü için `lean-lang.org` adresindeki dil başvurusunda sürüm notları vardır. Birkaç ay arayla iki Lean sürümü seçin. Aradaki her sürümün notlarını okuyun ve daha önce çalışan bir dosyayı bozabilecek değişiklikleri listeleyin: adı değişen bir ad, artık farklı davranan bir taktik, varsayılanı değişen bir seçenek. Her değişiklik için bir kullanıcının bir dosyanın etkilendiğini nasıl öğreneceğini ve dosyanın nasıl düzeltileceğini söyleyin. Bir ispat asistanı neden her eski adı ve her eski davranışı sonsuza kadar koruyamaz?
:::
