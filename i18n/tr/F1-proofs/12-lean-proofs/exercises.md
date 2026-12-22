---
title: Alıştırmalar
source: content/F1-proofs/12-lean-proofs/exercises.md
source_hash: "60b551a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lp-find-goal {level=1}
Her iddia için hedefi “... olsun. O zaman ...” biçiminde yazın, ona uyan ispat yöntemini adlandırın ve bir ispatın ilk ve son cümlesini yazın.

1. Bütün $a$ ve $b$ tam sayıları için, $a \mid b$ ise $a^2 \mid b^2$ olur.
2. $f : \mathbb{R} \to \mathbb{R}$, $f(x) = 3x - 7$ fonksiyonu birebir örtendir.
3. Her $n \geq 1$ için $1 + 3 + \dots + (2n - 1) = n^2$.
4. En büyük çift tam sayı yoktur.
:::

::: exercise exr:lp-find-fault {level=1}
Her ispatta bir hata var. Hatalı satırı bulun, hatayı @sec:common-faults içindeki sözcüklerle adlandırın ve iddianın doğru olup olmadığını söyleyin.

1. İddia: $n^2$ tek sayı ise $n$ tek sayıdır. “İspat: $n$ tek sayı olsun, $n = 2k + 1$. O zaman $n^2 = 4k^2 + 4k + 1$ tek sayıdır.”
2. İddia: bütün $A$, $B$, $C$ kümeleri için $A \cup B = A \cup C$ ise $B = C$ olur. “İspat: iki taraftan da $A$'yı çıkarın.”
3. İddia: $x^2 - 5x + 6 = 0$ denkleminin çözümleri 2 ve 3'tür, başka çözüm yoktur. “İspat: $x^2 - 5x + 6 = (x - 2)(x - 3)$. $x - 2$ ile bölerek $x = 3$ bulunur, $x - 3$ ile bölerek $x = 2$ bulunur.”
4. İddia: her $x > 0$ gerçek sayısı için $y < x$ olan bir $y > 0$ gerçek sayısı vardır, o hâlde en küçük pozitif gerçek sayı vardır. “İspat: $x > 0$ olsun ve $y = x / 2$ alın.”
:::

::: exercise exr:lp-words {level=1}
Aşağıdaki ispatı @sec:writing-proofs içindeki sözcüklerle yeniden yazın: her cümlede bir iddia, her adım için bir gerekçe olsun ve sözcüklerin yerine semboller kullanılmasın. “$m$ tek $\Rightarrow$ $m = 2k+1$, $n$ tek $\Rightarrow$ $n = 2k+1$, $m + n = 4k + 2 = 2(2k+1)$ $\therefore$ çift.” Sonra bu ispatta sözcüklerle ilgili olmayan ikinci hatayı bulun.
:::

::: exercise exr:lp-lean-odd-square {level=1 lean=true}
Tek sayı olan bir tam sayının karesinin de tek sayı olduğunun ispatını tamamlayın. Mathlib, `Odd n` ifadesini “`n = 2 * k + 1` olan bir `k` vardır” diye yazar.

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use sorry
  rw [hk]
  ring
```

Tanığı önce kâğıt üzerinde bulun.
:::

::: exercise exr:lp-lean-subset-trans {level=1 lean=true}
$A \subseteq B$ ve $B \subseteq C$ ise $A \subseteq C$ olduğunu Lean'de ispatlayın. İspatı önce kâğıt üzerinde yazın, sonra `intro` ve `exact` kullanın.

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  sorry
```

İpucu: `h1`, bir `x ∈ A` ispatını bir `x ∈ B` ispatına götüren bir fonksiyondur.
:::

::: exercise exr:lp-rewrite-proof {level=2}
İşte bir ispatın ilk taslağı. Onu @sec:writing-proofs içindeki sıraya uyarak iyi bir biçimde yeniden yazın.

“İddia: $\sqrt{3}$ irrasyoneldir. $\sqrt3 \neq a/b$ göstermeliyiz. O hâlde $3b^2 = a^2$ yani $3 \mid a^2$ yani $3 \mid a$ (asal) yani $a = 3c$, $3b^2 = 9c^2$, $b^2 = 3c^2$ aynı şey yani $3 \mid b$, ama en sade biçim. Bitti.”

Hangi adımın Bölüm 8 veya Bölüm 9'dan bir bilgi kullandığını ve bu bilginin ne olduğunu söyleyin.
:::

::: exercise exr:lp-converse-proof {level=2}
Bir öğrenci “bütün gerçek $x$ için $x^2 + 1 \geq 2x$” iddiasını şu zincirle ispatlıyor: “$x^2 + 1 \geq 2x$, o hâlde $x^2 - 2x + 1 \geq 0$, o hâlde $(x - 1)^2 \geq 0$, doğru.”

1. Öğrenci neyi ispatlamıştır?
2. Doğru sırayla doğru bir ispat yazın.
3. Aynı biçimde bir iddia bulun. Aynı türden bir zincir doğru bir önermeyle bitsin, ama iddia yanlış olsun.
:::

::: exercise exr:lp-lean-dvd-trans {level=2 lean=true}
@ex:lp-dvd-trans ispatını, bütün $a$, $b$ ve $c$ tam sayıları için “$a \mid b$ ise $a \mid bc$” önermesini ispatlayacak biçimde değiştirin.

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  sorry
```

`use` ile hangi tanığı verirsiniz?
:::

::: exercise exr:lp-lean-decide-omega {level=2 lean=true}
Her önermeyi `decide` taktiğinin mi, `omega` taktiğinin mi ispatladığına, yoksa ikisinin de mi ispatlamadığına karar verin, sonra cevabınızı Lean'de test edin.

1. `∀ n < 10, n ^ 2 % 3 ≠ 2`
2. `∀ n : ℕ, n % 6 = 5 → n % 3 = 2`
3. `∀ n : ℕ, n ^ 2 % 3 ≠ 2`
4. `(2 : ℕ) ^ 10 = 1024`

İkisinin de ispatlamadığı önerme için kâğıt üzerinde bir ispat verin.
:::

::: exercise exr:lp-lean-fix-statement {level=2 lean=true}
Aşağıdaki Lean önermelerinin her biri, yorumunun söylediğini söylemiyor. Nedenini söyleyin ve düzeltin.

```lean
-- n - 2 + 2 = n for each natural number n
theorem s1 (n : ℕ) : n - 2 + 2 = n := sorry
-- the square of each real number is at least 0, and 0 only for 0
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 := sorry
-- there are infinitely many even numbers
theorem s3 : ∃ n : ℕ, Even n := sorry
-- a / b * b = a for rational numbers
theorem s4 (a b : ℚ) : a / b * b = a := sorry
```
:::

::: exercise exr:lp-formalize-three {level=3 lean=true}
Her önermeyi Lean'de yazın ve ispatlayın.

1. Her $n$ doğal sayısı için $3 \mid n^3 + 2n$. Bölüm 7'deki gibi tümevarım kullanın.
2. Her $n$ doğal sayısı için $n^2 \bmod 3 \neq 2$. @thm:division-algorithm içindeki gibi $n$'nin kalanının üç durumunu kullanın.
3. Bütün $d$, $a$, $b$, $u$ ve $v$ tam sayıları için, $d \mid a$ ve $d \mid b$ ise $d \mid ua + vb$. Bu, @prop:divides-rules önermesinin 3. maddesidir.

Her ispatı önce kâğıt üzerinde yazın, sonra ikisini karşılaştırın.
:::

::: exercise exr:lp-intent {level=3}
Her önerme için sözcüklerle ne söylediğini ve adının söylediğini söyleyip söylemediğini bulun. Söylemiyorsa daha iyi bir önerme yazın.

1. `theorem sqrt_two_irrational : ¬ ∃ q : ℚ, q = 2 * q`
2. `theorem cantor (f : ℕ → Set ℕ) : ∃ A : Set ℕ, A = A`
3. `theorem pigeonhole (f : Fin 5 → Fin 4) : ∃ i j, f i = f j`
4. `theorem div_cancel (a b : ℕ) : a * b / b = a`
:::

::: exercise exr:lp-find-lemmas {level=3 lean=true}
Bu bilgilerin Mathlib adlarını bulmak için `exact?`, `#check` veya belgeleri kullanın ve her birini `#check` ile test edin.

1. Doğal sayılar için $a \mid b$ ve $b \mid a$ ise $a = b$.
2. Tam sayılar için $\gcd(a, b) \mid a$.
3. İki pozitif gerçek sayının çarpımı pozitiftir.
4. Her $n \geq 2$ doğal sayısının bir asal böleni vardır.
5. $f$ ve $g$ birebir ise $g \circ f$ de birebirdir.
:::

::: exercise exr:lp-infinitely-many-primes {level=4 lean=true source=joyce1996b}
Asal sayıların sonsuz sayıda olduğunu, `Nat.exists_infinite_primes` ve `Nat.infinite_setOf_prime` kullanmadan Lean'de ispatlayın. @ex:lp-euclid içindeki biçimde Öklid'i (*Elemanlar*, IX. kitap, 20. önerme) izleyin.

1. Her `n` için `∃ p, n < p ∧ p.Prime` önermesini ispatlayın. `p` olarak en küçük asal çarpan olan `(n.factorial + 1).minFac` sayısını alın. `Nat.minFac_prime`, `Nat.minFac_dvd`, `Nat.dvd_factorial`, `Nat.dvd_add_right` ve `Nat.dvd_one` kullanabilirsiniz.
2. `{p : ℕ | p.Prime}` kümesinin sonsuz olduğunu ispatlayın. Üst sınırı olmayan bir doğal sayı kümesinin sonsuz olduğunu söyleyen `Set.infinite_of_not_bddAbove` kullanın.
:::

::: exercise exr:lp-my-prime {level=4 lean=true}
@sec:what-lean-checks içindeki `MyPrime` tanımını $2 \leq p$ koşulunu ekleyerek düzeltin ve yeni tanımın Mathlib'inkiyle aynı olduğunu ispatlayın:

```lean
def MyPrime' (p : ℕ) : Prop := 2 ≤ p ∧ ∀ d, d ∣ p → d = 1 ∨ d = p

example (p : ℕ) : MyPrime' p ↔ p.Prime := by
  sorry
```

`Nat.prime_def` lemmasını bulun ve önce önermesini okuyun. Sonra `MyPrime` ile `MyPrime'` tanımlarının yalnızca $p = 1$ noktasında ayrıldığını Lean'de yazın ve ispatlayın.
:::

## Konuşalım

- Önceki bir bölümden bir ispat alın. Bir kişi onu satır satır sesli okusun, öbürü her satırdan sonra bunun neden doğru olduğunu söylesin. Sonra yer değiştirin.
- Her biriniz @sec:common-faults içindeki hatalardan birini taşıyan yanlış bir ispat yazsın. Yer değiştirin ve öbürünün hatasını bulun.
- Sizin için hangisi daha zor: kâğıt üzerinde bir ispat yazmak mı, yoksa anladığınız bir ispatı Lean'e kabul ettirmek mi? Neden?
- Lean ispatları kontrol eder ama önermeleri kontrol etmez. Bir Lean kütüphanesinin önermelerini kim ve nasıl kontrol eder?
