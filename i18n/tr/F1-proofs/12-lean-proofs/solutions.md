---
title: Çözümler
source: content/F1-proofs/12-lean-proofs/solutions.md
source_hash: "c7708aee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:lp-read
1. Her $f \colon A \to B$ ve $g \colon B \to C$ için: $\forall y \in B \; \exists x \in A \; f(x) = y$ ve $\forall z \in C \; \exists y \in B \; g(y) = z$ ise $\forall z \in C \; \exists x \in A \; g(f(x)) = z$ olur.
2. İspatı “$p \leq n$ olduğunu varsayalım” cümlesi başlatır. “Bu, bir asal için imkânsızdır” cümlesi bitirir ve “Dolayısıyla $p > n$ olur” cümlesi ispatlananı söyler.
3. $m = 6! + 1 = 721 = 7 \cdot 103$. En küçük asal bölen $p = 7 > 6$'dır; ispat $p = 103$ ile de işler.
:::

::: answer chk:lp-write
1. “$n$ tek sayı olsun. O zaman bir $k$ tam sayısı için $n = 2k + 1$ olur. Demek ki $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$ ve $2k^2 + 2k$ bir tam sayı olduğundan $n^2$ tek sayıdır.”
2. “Varsayalım” (“çelişki elde etmek için” ile birlikte) ispatı açar, “bu ... ile çelişir” ispatı kapatır.
3. Üçüncü cümle: “$f$ örten olduğundan $f(x) = y$ olacak biçimde bir $x \in A$ vardır.”
:::

::: answer chk:lp-faults
1. Karşıtını ispatlıyor: “$n$ çift ise $n^2$ çifttir”. İddia için karşıt ters gerekir: $n$ tek ise $n^2$ tektir.
2. 2 asalı çifttir. İspat, $2k$'nin 2 böleninin sayının kendisi olabileceğini unutuyor.
3. Birincisi doğrudur: $\delta = \varepsilon / 2$ alın. İkincisi yanlıştır: her $\delta > 0$ için $\varepsilon = \delta$ seçimi başarısız olur.
:::

::: answer chk:lp-lean
1. Hedef `x ∈ A ∩ B` olur ve bağlamda `hA : x ∈ A` ile `hB : x ∈ B` vardır.
2. `rw [hk]` sonrasında hiçbir şey değişmez, çünkü `b` hedef olan `c = a * (k * l)` içinde geçmez ve `rw` yeniden yazacak bir şey bulamazsa hata verir. Önce `hl`, `b`'yi hedefe getirmelidir.
3. `use 3`.
:::

::: answer chk:lp-find
1. `mul_comm` ve `le_of_lt`.
2. İfadesi `Nat.succ_le_of_lt : n < m → n.succ ≤ m` biçimindedir: $n < m$ ise $n + 1 \leq m$ olur.
3. Hedefi değiştirin: daha genel bir önerme ispatlayın veya hedefi `constructor` veya `have` ile parçalara ayırın. Yeni hedefler bırakan lemmaları listeleyen `apply?` taktiğini deneyin. Belgelerde, Loogle'da veya LeanSearch'te önermenin biçimiyle arayın. Mathlib'de böyle bir lemma yoksa kendiniz ayrı bir `theorem` olarak ispatlayın.
:::

::: answer chk:lp-checks
1. Hayır. $n = 0$ için `ℕ` içinde `0 - 1` değeri `0`'dır ve `0 < 0` yanlıştır. Doğru bir önerme `∀ n : ℕ, 0 < n → n - 1 < n` olur ve `omega` bunu ispatlar.
2. Örneğin `theorem all_primes_odd : ∃ p : ℕ, p.Prime ∧ p % 2 = 1 := ⟨3, by norm_num⟩`. Bu, her asalın değil, bir asalın tek sayı olduğunu söyler.
3. 1 sayısı. 0 sayısı kabul edilmez: 2, 0'ı böler ve 2 ne 1'dir ne de 0.
:::

## Çözümler

::: solution exr:lp-find-goal
1. $a, b \in \mathbb{Z}$ ve $a \mid b$ olsun. O zaman $a^2 \mid b^2$ olur. Doğrudan ispat. İlk cümle: “$a \mid b$ olsun, yani $k \in \mathbb{Z}$ için $b = ak$.” Son cümle: “Demek ki $b^2 = a^2 k^2$ ve $a^2 \mid b^2$.”
2. $f(x) = 3x - 7$ olsun. O zaman $f$ birebir ve örtendir. İki doğrudan ispat veya $g(y) = (y + 7)/3$ tersiyle tek bir ispat. İlk cümle: “$g(y) = (y + 7)/3$ fonksiyonunun $f$'nin tersi olduğunu gösteririz.” Son cümle: “Demek ki $f$'nin bir tersi vardır ve $f$ birebir örtendir.”
3. $n \geq 1$ olsun. O zaman $1 + 3 + \dots + (2n - 1) = n^2$ olur. $n$ üzerinden tümevarım. İlk cümle: “$n = 1$'den başlayarak $n$ üzerinden tümevarım kullanırız.” Son cümle: “Tümevarımla, formül her $n \geq 1$ için geçerlidir.”
4. $m \geq n$ eşitsizliğini her çift $n$ için sağlayan bir çift $m$ yoktur. Çelişkiyle ispat. İlk cümle: “$m$ en büyük çift sayı olsun.” Son cümle: “$m + 2$ çift ve daha büyük olduğundan bu, $m$'nin seçimiyle çelişir.”
:::

::: solution exr:lp-find-fault
1. İspat, “$n$ tek sayı ise $n^2$ tek sayıdır” karşıtını ispatlıyor. İddia doğrudur: karşıt tersi olan “$n$ çift ise $n^2$ çifttir” önermesinin doğrudan bir ispatı vardır.
2. “$A$'yı atın” birleşim için bir kural değildir; $\cup$ sanki $+$ imiş gibi sadeleştirir. İddia yanlıştır: $A = \{1\}$, $B = \{1\}$, $C = \varnothing$ için $A \cup B = A \cup C = \{1\}$ olur ama $B \neq C$.
3. $x - 2$'ye bölmek $x \neq 2$ varsayar, $x - 3$'e bölmek $x \neq 3$ varsayar. İddia doğrudur. Doğru bir ispat: bir çarpım ancak ve ancak çarpanlardan biri 0 ise 0'dır, bu yüzden $x = 2$ veya $x = 3$.
4. Niceleyicilerin sırası yanlıştır. İspat, doğru olan $\forall x > 0 \; \exists y > 0 \; y < x$ önermesini gösterir. En küçük pozitif gerçek sayıyı vermez ve böyle bir sayı yoktur: aynı ispat her pozitif sayının daha küçük bir pozitif sayısı olduğunu gösterir.
:::

::: solution exr:lp-words
“$m$ ve $n$ tek tam sayılar olsun. O zaman bazı $k$ ve $l$ tam sayıları için $m = 2k + 1$ ve $n = 2l + 1$ olur. Demek ki $m + n = 2k + 2l + 2 = 2(k + l + 1)$. $k + l + 1$ bir tam sayı olduğundan $m + n$ çifttir.” İkinci hata, iki sayı için de $k$ harfini kullanmaktır; bu, iddiayı yalnızca $m = n$ iken ispatlar (@pit:pf-same-letter).
:::

::: solution exr:lp-lean-odd-square
Kâğıt üzerinde, $(2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$ olduğundan tanık $2k^2 + 2k$ olur:

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use 2 * k ^ 2 + 2 * k
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-subset-trans
Kâğıt üzerinde: $x \in A$ olsun. $A \subseteq B$ olduğundan $x \in B$ olur, $B \subseteq C$ olduğundan da $x \in C$ olur.

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  intro x hx
  exact h2 (h1 hx)
```

Burada `h1 hx`, `x ∈ B` için bir ispattır ve `h2 (h1 hx)`, `x ∈ C` için bir ispattır.
:::

::: solution exr:lp-rewrite-proof
*İddia.* $\sqrt3$ irrasyoneldir.

*İspat.* Çelişki elde etmek için $\sqrt3 = \frac{a}{b}$ olduğunu varsayalım; burada $a$ ve $b > 0$ tam sayılardır ve kesir en sade biçimdedir. O zaman $a^2 = 3b^2$ olur, yani $3 \mid a^2$. 3 asal olduğundan $3 \mid a$ çıkar. $a = 3c$ olsun. O zaman $9c^2 = 3b^2$, yani $b^2 = 3c^2$ olur ve aynı yolla $3 \mid b$ bulunur. Demek ki 3, hem $a$'yı hem $b$'yi böler; bu, en sade biçim seçimiyle çelişir. Demek ki $\sqrt3$ irrasyoneldir.

“$3 \mid a^2$ ise $3 \mid a$” adımı, bir çarpımı bölen asalın bir çarpanı böldüğünü kullanır (@thm:euclid-lemma). Bu olmadan, @thm:division-algorithm içindeki gibi $a$'nın 3'e göre üç kalanına bakılabilir: 3'ün katı olmayan bir sayının karesinin kalanı 1'dir. En sade biçimin varlığı, Bölüm 8'deki en büyük ortak böleni kullanır.
:::

::: solution exr:lp-converse-proof
1. Öğrenci şunu ispatladı: $x^2 + 1 \geq 2x$ ise $(x - 1)^2 \geq 0$.
2. *İspat.* $x \in \mathbb{R}$ olsun. O zaman bir kare negatif olmadığından $(x - 1)^2 \geq 0$ olur. Açınca $x^2 - 2x + 1 \geq 0$ elde edilir ve $2x$ eklenince $x^2 + 1 \geq 2x$ bulunur.
3. İddia: her gerçek $x$ için $x = -x$. Zincir: “$x = -x$, o hâlde $x^2 = (-x)^2$, o hâlde $x^2 = x^2$, doğru.” Her adım doğrudur ama iddia $x = 1$ için yanlıştır. İlk adım tersine çevrilemez: $a^2 = b^2$ ise $a = b$ çıkmaz. İki tarafı 0 ile çarpan bir adım da aynı biçimde başarısız olur.
:::

::: solution exr:lp-lean-dvd-trans
Kâğıt üzerinde: $b = ak$ ise $bc = a(kc)$ olur, yani tanık $kc$'dir.

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  rcases h with ⟨k, hk⟩
  use k * c
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-decide-omega
1. `decide` ispatlar: on durum vardır ve her biri bir hesaptır.
2. `omega` ispatlar: bu, kalanlı doğrusal bir aritmetiktir ve $n \bmod 6 = 5$ iken $n = 6q + 5 = 3(2q + 1) + 2$ olur.
3. İkisi de ispatlayamaz: `decide` sonsuz sayıda durumu kontrol edemez ve `omega`, doğrusal olmayan $n^2$ ifadesini ele almaz. Kâğıt üzerinde: $n$'nin 3'e göre kalanı 0, 1 veya 2'dir ve o zaman $n^2$'nin kalanı 0, 1 veya 1 olur.
4. `decide` ispatlar, çünkü iki taraf da hesaplanır. (`norm_num` de ispatlar.)
:::

::: solution exr:lp-lean-fix-statement
1. `s1`, `n - 2` değerinin 0 olduğu $n = 0$ ve $n = 1$ için yanlıştır. `(h : 2 ≤ n)` hipotezini ekleyin; o zaman `omega` ispatlar.
2. `s2` yalnızca ilk yarıyı söyler. İkincisini ekleyin: `0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0)`.
3. `s3`, bir çift sayının var olduğunu söyler. Sonsuz sayıda çift sayı olduğunu söyleyen önerme: `∀ n : ℕ, ∃ m, n < m ∧ Even m`.
4. `s4`, `a / 0 * 0 = 0` olan $b = 0$ için yanlıştır. `(hb : b ≠ 0)` hipotezini ekleyin.

Düzeltilmiş önermeler, ispatlarıyla:

```lean
theorem s1 (n : ℕ) (h : 2 ≤ n) : n - 2 + 2 = n := by omega
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0) := ⟨sq_nonneg x, by simp⟩
theorem s3 : ∀ n : ℕ, ∃ m, n < m ∧ Even m :=
  fun n => ⟨2 * n + 2, by omega, ⟨n + 1, by ring⟩⟩
theorem s4 (a b : ℚ) (hb : b ≠ 0) : a / b * b = a := by field_simp
```
:::

## İpuçları

::: hint exr:lp-formalize-three
1. Kâğıt üzerinde, $(k + 1)^3 + 2(k + 1) = (k^3 + 2k) + 3(k^2 + k + 1)$. Lean'de `rcases ih with ⟨c, hc⟩` sonrasında `use c + k ^ 2 + k + 1` yazın ve `ring` ile ispatlanan bu özdeşlikle yeniden yazın:

```lean
theorem three_dvd (n : ℕ) : 3 ∣ n ^ 3 + 2 * n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rcases ih with ⟨c, hc⟩
    use c + k ^ 2 + k + 1
    rw [show (k + 1) ^ 3 + 2 * (k + 1) = (k ^ 3 + 2 * k) + 3 * (k ^ 2 + k + 1) by ring, hc]
    ring
```

2. `omega` ile üç kalana ayırın ve `Nat.pow_mod` ile sadeleştirin:

```lean
theorem sq_mod_three (n : ℕ) : n ^ 2 % 3 ≠ 2 := by
  rcases (by omega : n % 3 = 0 ∨ n % 3 = 1 ∨ n % 3 = 2) with h | h | h <;>
    simp [Nat.pow_mod, h]
```

`<;>` işareti, sonraki taktiği üç hedefin her birinde çalıştırır.

3. @ex:lp-dvd-trans ispatının iki tanıklı ve `use u * k + v * l` kullanan biçimi:

```lean
theorem dvd_lin (d a b u v : ℤ) (ha : d ∣ a) (hb : d ∣ b) : d ∣ u * a + v * b := by
  rcases ha with ⟨k, hk⟩
  rcases hb with ⟨l, hl⟩
  use u * k + v * l
  rw [hk, hl]
  ring
```
:::

::: hint exr:lp-intent
1. Hiçbir rasyonel $q$ için $q = 2q$ olmadığını söyler; bu yanlıştır ($q = 0$) ve $\sqrt2$ ile ilgili değildir. Daha iyisi: `Irrational (Real.sqrt 2)` veya `¬ ∃ q : ℚ, q * q = 2`.
2. Doğrudur, çünkü her $A$ kümesi için $A = A$ olur ve $f$ hakkında hiçbir şey söylemez. Daha iyisi: `∃ A : Set ℕ, ∀ n, f n ≠ A` veya `¬ Function.Surjective f`.
3. $i = j$ ile doğrudur. Daha iyisi: `∃ i j, i ≠ j ∧ f i = f j`.
4. `a * 0 / 0 = 0` olan $b = 0$ için yanlıştır. Daha iyisi: `(hb : 0 < b)` ekleyin.
:::

::: hint exr:lp-find-lemmas
`#check` komutunun yazdırdığı önermelerle birlikte adlar:

```text
@Nat.dvd_antisymm : ∀ {m n : ℕ}, m ∣ n → n ∣ m → m = n
Int.gcd_dvd_left : ∀ (a b : ℤ), ↑(a.gcd b) ∣ a
@mul_pos : ∀ {α : Type u_1} [inst : MulZeroClass α] {a b : α} [inst_1 : Preorder α]
  [PosMulStrictMono α], 0 < a → 0 < b → 0 < a * b
@Nat.exists_prime_and_dvd : ∀ {n : ℕ}, n ≠ 1 → ∃ p, Nat.Prime p ∧ p ∣ n
@Function.Injective.comp : ∀ {α : Sort u_1} {β : Sort u_2} {γ : Sort u_3} {g : β → γ}
  {f : α → β}, Function.Injective g → Function.Injective f → Function.Injective (g ∘ f)
```

İkinci maddede, Mathlib'in iki tam sayının en büyük ortak böleni bir doğal sayıdır ve `↑` oku onu tam sayıya çevirir. 3. maddede, lemma her sıralı halkada geçerlidir, bu yüzden köşeli parantez içinde Lean'in kendisinin bulduğu birçok argümanı vardır. 4. maddede hipotez $n \neq 1$'dir ve bu, $n \geq 2$'den daha zayıftır: 0 sayısının da bir asal böleni vardır.
:::

::: hint exr:lp-infinitely-many-primes
Birinci madde, @ex:lp-euclid ispatının adım adım yazılmış hâlidir. `by_contra h` taktiği `h : ¬ n < p` verir ve `not_lt.mp h` bunu `p ≤ n` yapar:

```lean
theorem exists_prime_gt' (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hm : n.factorial + 1 ≠ 1 := by
    have := Nat.factorial_pos n
    omega
  have hp := Nat.minFac_prime hm
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial :=
    Nat.dvd_factorial hp.pos (not_lt.mp h)
  have h2 : (n.factorial + 1).minFac ∣ n.factorial + 1 := Nat.minFac_dvd _
  have h3 : (n.factorial + 1).minFac ∣ 1 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

`refine ⟨(n.factorial + 1).minFac, ?_, hp⟩` satırı tanığı ve asallık ispatını verir, eşitsizliği hedef olarak bırakır. 2. madde için kümenin bir $N$ üst sınırı olduğunu varsayalım ve 1. maddeyi $N$'ye uygulayın:

```lean
theorem primes_infinite' : {p : ℕ | p.Prime}.Infinite := by
  apply Set.infinite_of_not_bddAbove
  rintro ⟨N, hN⟩
  rcases exists_prime_gt' N with ⟨p, hlt, hp⟩
  have := hN hp
  omega
```

`#print axioms primes_infinite'` yalnızca üç standart aksiyomu gösterir.
:::

::: hint exr:lp-my-prime
`Nat.prime_def`, `p.Prime` ifadesinin `2 ≤ p ∧ ∀ m, m ∣ p → m = 1 ∨ m = p` olduğunu söyler. Bu yüzden `rw [Nat.prime_def]` hedefi `MyPrime'` tanımına çevirir ve `rfl` onu kapatır. Alıştırmanın ikinci yarısı için `MyPrime 0`, $d = 2$ noktasında başarısız olur:

```lean
theorem myPrime_iff (p : ℕ) (hp : p ≠ 1) : MyPrime p ↔ MyPrime' p := by
  constructor
  · intro h
    refine ⟨?_, h⟩
    by_contra h2
    have h0 : p = 0 := by omega
    have h3 := h 2 (by rw [h0]; exact dvd_zero 2)
    omega
  · intro h
    exact h.2
```
:::
