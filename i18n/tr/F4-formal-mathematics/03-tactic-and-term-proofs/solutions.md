---
title: Çözümler
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/solutions.md
source_hash: "6a4688ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:tac-state
1. İki tane: `?left : p` ve `?right : q`. Bunlar `And.intro ?left ?right` ifadesinin argümanlarıdır. İkisinin de bağlamı `p q : Prop`, `hp : p`, `hq : q` olur ve Lean bunları `case left` ve `case right` olarak gösterir.
2. Bir hata. `exact` ana hedefe etki eder, ana hedef `p`'dir ve `hq`'nun tipi `q`'dur. Lean, `hq`'nun uyacağı başka bir hedef aramaz.
3. Önerme `∀ (p q : Prop), p → q → p ∧ q` biçimindedir ve ispat terimi `p`, `q`, `hp` ve `hq` değişkenlerinin bir fonksiyonudur. Bir hedefin bağlamı, terimin o noktada kullanabileceği her adı, hangi tipte olursa olsun listeler. Bu yüzden `Prop` tipindeki değişkenler de listededir.
:::

::: answer chk:tac-basic
1. Sırayla `p` ve `q` olmak üzere iki hedef: `apply h`, `h ?m₁ ?m₂` yazar.
2. Hiçbir şey. `use 3` hedefi `3 + 2 = 5` olarak bırakır, sonra `rfl` dener ve `3 + 2` ifadesi `5`'e hesaplandığı için hedefi kapatır.
3. `obtain ⟨hp, hq⟩ | hr := h`. Dik çizgi `∨`'yi ayırır, açılı parantezler de sol durumda `∧`'yi ayırır.
:::

::: answer chk:tac-terms
1. `fun h => Or.inl h.1`.
2. Beklenen tip `∃ n : ℕ, n > 3` olduğunda terim `Exists.intro x hx` olur, burada `hx : x > 3`: bir ispattır. Beklenen tip `{n : ℕ // n > 3}` olduğunda terim `Subtype.mk x hx` olur: $3$'ten büyük olduğunun ispatını taşıyan bir doğal sayıdır ve `Type` içindeki bir tipin terimidir.
3. Beklenen tipten. Lean açılı parantezleri `∃ z, x < z ∧ z < y` önermesine karşı, tanık olarak `(x + y) / 2` ile ayrıntılandırır. Bu yüzden ikinci kısmın tipi `x < (x + y) / 2 ∧ (x + y) / 2 < y` olmalıdır ve ilk `by` bloğu sol yarısını alır.
:::

::: answer chk:tac-translate
1. Hiçbir yerde. `assumption` hipotezleri denedi ve birinci hedef için `hp`'yi, ikinci hedef için `hq`'yu buldu. Terime yalnızca bulduğu hipotezler girer.
2. Bir arama zaman alır ve Lean dosyayı her kontrol edişinde onu yeniden yapar. Öneri ayrıca lemmanın adını da verir, böylece okuyucu adımın nedenini görür. Mathlib'in sonraki bir sürümü de aramanın başka bir lemma bulmasına ya da hiçbir şey bulmamasına yol açabilir.
3. Sırayla `p` ve `r` hedefleri. Açılı parantezler `⟨?_, ⟨hq, ?_⟩⟩` yerine geçer.
:::

::: answer chk:tac-rewrite
1. Motif `fun _a => f _a = f (2 * a)` olur ve yeni hedef `f (2 * a) = f (2 * a)` olur, bunu `rfl` kapatır.
2. `rw [h]` hedefte sol taraf `x`'i arar, hedefte `x` yoktur, bu yüzden yeniden yazma bir hatayla başarısız olur. `rw [← h]`, `y`'yi `x` olarak yeniden yazar ve hedef `x + 1 = 3` olur.
3. `a < d`. `=` ve `≤` adımları arasındaki bir `<` adımı zinciri bir `<` yapar.
:::

::: answer chk:tac-structure
1. `have` ile olgu önce gelir, kullanım sonra gelir:

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  have h' : 3 * 3 ≤ n * n := Nat.mul_le_mul h h
  rw [sq]
  exact h'
```

2. `constructor <;> assumption`, `constructor`'ın yaptığı hedeflerin her birinde `assumption` çalıştırır. `constructor; assumption` ifadesinde `;` yalnızca iki taktiği ayırır, yeni bir satırın yaptığı gibi. Bu yüzden `assumption` birinci hedefe etki eder ve ikinci hedef açık kalır.
3. `h : Even ((2 * k + 1) ^ 2)`. `rfl` örüntüsü, bütün hipotezlerde ve hedefte `n` yerine `2 * k + 1` koydu.
:::

::: answer chk:tac-kernel
1. Taktik bir terim kurar ve çekirdek bunu bildirim bittiğinde kontrol eder. Kontrol başarısız olur, Lean bildirimde bir hata bildirir ve teorem ortama girmez. Hatanın bedeli başarısız bir ispattır, yanlış bir teorem değil.
2. Yanlış bir terimin bir tipi olabilir, ama yanlış tipi. `Trust`'ın terimi $p \to q \to r$'nin değil, $p \to q \to q$'nun ispatıdır. Yalnızca terimin bir tipi olup olmadığını soran bir kontrol, başka bir önermenin ispatını kabul ederdi.
3. Hayır. `#print axioms`, ispatın kullandığı bütün lemmaların aksiyomlarını listeler ve yapıcı bir ispat varken bile bir lemma seçim aksiyomunu kullanabilir. `F4.prime_97`, `decide` ile yapılan bir hesaplamadır ama listesinde `Classical.choice` vardır; bu, Mathlib'in asallarla ilgili lemmalarından gelir. Liste, bu ispatın neyi kullandığını söyler, önermenin her ispatının neyi kullanması gerektiğini değil.
:::

## Çözümler

::: solution exr:tac-ten-facts
Taktik kipinde:

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp
example (p q : Prop) (h : p ∧ q) : p := by
  obtain ⟨hp, _⟩ := h
  exact hp
example (p q : Prop) (hp : p) : p ∨ q := by
  left
  exact hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := by
  rcases h with hp | hq
  · right
    exact hp
  · left
    exact hq
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := by
  intro hp
  exact h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := by
  intro hp
  exact hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := by
  intro hnp
  exact hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p := by
  constructor
  · rintro ⟨hp, hq⟩
    exact ⟨hq, hp⟩
  · rintro ⟨hq, hp⟩
    exact ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := by
  exact h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := by
  obtain ⟨n, _, hq⟩ := h
  exact ⟨n, hq⟩
```

Terim olarak:

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : p := h.1
example (p q : Prop) (hp : p) : p ∨ q := Or.inl hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := h.elim Or.inr Or.inl
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := fun hp => h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := fun hp => hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun ⟨hp, hq⟩ => ⟨hq, hp⟩, fun ⟨hq, hp⟩ => ⟨hp, hq⟩⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n :=
  let ⟨n, _, hq⟩ := h
  ⟨n, hq⟩
```

Dördüncü terim, iki gömmeyi ters sırayla vererek `Or.elim` kullanır. Son terimde, bir örüntüyle yazılan `let`, `obtain`'in yerini alır.
:::

::: solution exr:tac-read-state
(a) `induction n with` taktiği, `succ k ih` durumunda. Önerme `∀ n : ℕ, 2 ∣ n * (n + 1)` idi ve hedef, `k + 1` için olan önermedir. (b) `ih`'nin tipi, `k` için olan önermedir. Bu, tümevarım hipotezidir: özyineleyicinin adımı, `k` için ispatı bir argüman olarak alır. (c) Bir hedef, `succ` durumu. `zero` durumu kapatılmıştır ya da `induction n with` içinde kendine ait bir bloktadır ve Lean yalnızca imlecin içinde olduğu bloğun hedeflerini gösterir. (d) Başarısız olur. `ih`'nin tipi `k * (k + 1)` ile ilgilidir, hedef ise `(k + 1) * (k + 1 + 1)` ile ilgilidir ve iki tip tanımsal olarak eşit değildir. Bir ispat önce hedefi bir toplam olarak yazar:

```lean
example (n : ℕ) : 2 ∣ n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h : (k + 1) * (k + 1 + 1) = k * (k + 1) + 2 * (k + 1) := by ring
    rw [h]
    exact dvd_add ih (dvd_mul_right 2 _)
```
:::

::: solution exr:tac-intro-apply
```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := by
  intro hpqr hpq hp
  apply hpqr
  · exact hp
  · apply hpq
    exact hp
#print F4.ex_s
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := by
  intro n
  apply h
  exact hP n
#print F4.ex_all
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := by
  intro hq hp
  apply h hp
  exact hq
#print F4.ex_neg
```

```text
theorem F4.ex_s : ∀ (p q r : Prop), (p → q → r) → (p → q) → p → r :=
fun p q r hpqr hpq hp => hpqr hp (hpq hp)
theorem F4.ex_all : ∀ (P Q : ℕ → Prop), (∀ (n : ℕ), P n → Q n) → (∀ (n : ℕ), P n) → ∀ (n : ℕ), Q n :=
fun P Q h hP n => h n (hP n)
theorem F4.ex_neg : ∀ (p q : Prop), (p → ¬q) → q → ¬p :=
fun p q h hq hp => h hp hq
```

`F4.ex_s` içinde `intro`, `fun hpqr hpq hp =>` yazdı, `apply hpqr`, `hpqr ?_ ?_` yazdı, ilk `exact` birinci boşluğu `hp` ile doldurdu ve `apply hpq` ile onun `exact`'ı ikinci boşluğu `hpq hp` ile doldurdu. `F4.ex_neg` içinde `¬p` hedefi `p → False` demektir, bu yüzden `intro` `hp`'yi de alır ve `apply h hp`, `q` tipinde bir boşlukla `h hp ?_` yazar.
:::

::: solution exr:tac-rcases
```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := by
  obtain ⟨x, hp, hq⟩ := h
  exact ⟨x, hq, hp⟩
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := by
  obtain ⟨hp, _⟩ | ⟨hp, _⟩ := h
  · exact hp
  · exact hp
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := by
  obtain ⟨n, h0, h1⟩ := h
  omega
```

Son ispatta `omega`, hiçbir $n$ doğal sayısının $0 < n$ ve $n < 1$ koşullarını birlikte sağlamadığını bulur. Bunu nasıl yaptığını Bölüm 7 anlatır.
:::

::: solution exr:tac-show-term
Lean bu beş terimi yazdırır.

```text
Try this:
  [apply] exact And.casesOn h fun hp hq => ⟨hq, hp⟩
Try this:
  [apply] exact fun a => hq
Try this:
  [apply] exact Or.casesOn h (fun h1 => absurd h1 hp) fun h2 => h2
Try this:
  [apply] exact Eq.refl (n + 0)
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => b = _a) h)) (Eq.refl b)
```

(1) `obtain`, `And.casesOn h fun hp hq =>` yazdı ve `exact` ikiliyi yazdı. (2) `intro _`, Lean'in yaptığı bir adla `fun a =>` yazdı ve `exact`, `hq` yazdı. (3) `rcases`, `Or.casesOn h` ve iki fonksiyonu yazdı, her `exact` da bir fonksiyonun gövdesini yazdı. (4) `rfl`, `Eq.refl (n + 0)` yazdı: çekirdek bunu kabul eder, çünkü `n + 0`, `n`'ye indirgenir. (5) `rw [h]` terimin tamamını yazdı. Motif `fun _a => b = _a` idi ve yeniden yazmadan sonra `b = b` hedefi `Eq.refl b` ile kapatıldı.
:::

::: solution exr:tac-calc
```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := by
  calc (a + b) ^ 2 = 2 * (a ^ 2 + b ^ 2) - (a - b) ^ 2 := by ring
    _ ≤ 2 * (a ^ 2 + b ^ 2) := by
      have h := sq_nonneg (a - b)
      linarith
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := by
  have hb : 0 ≤ b := ha.trans h
  calc a ^ 3 = a * a * a := by ring
    _ ≤ b * b * b := by gcongr
    _ = b ^ 3 := by ring
```

İkinci ispatta `gcongr`, adım için $0 \le b$ ve $0 \le b \cdot b$ koşullarına ihtiyaç duyar, çünkü iki eşitsizliğin çarpımı yalnızca negatif olmayan çarpanlar için geçerlidir. `have hb` satırı olmasa bu iki yan hedefi açık bırakır.
:::

::: solution exr:tac-ext
```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
```

`ext x` sonrasında hedef `x ∈ f ⁻¹' (A ∩ B) ↔ x ∈ f ⁻¹' A ∩ f ⁻¹' B` olur. İki taraf da `f x ∈ A ∧ f x ∈ B` biçimine açılır, bu yüzden iki yönün ispatı aynıdır. F1'in kâğıt üzerindeki ispatı da aynı iki yöne sahiptir.
:::

::: solution exr:tac-rw-term
```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 :=
  Eq.mpr (congrArg (fun x => x * 2 = b * 2) h) rfl
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a * 2 = b * 2) h)) (Eq.refl (b * 2))
```

İki terimin motifi aynıdır, yalnızca değişkenin adı farklıdır. `rw`'nin teriminde fazladan bir `id` vardır ve `b * 2 = b * 2` hedefini `rfl` yerine `Eq.refl (b * 2)` ile kapatır.
:::

::: solution exr:tac-structure
```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  · left
    exact ⟨hp, hq⟩
  · right
    exact ⟨hp, hr⟩
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) :=
  match h with
  | ⟨hp, .inl hq⟩ => .inl ⟨hp, hq⟩
  | ⟨hp, .inr hr⟩ => .inr ⟨hp, hr⟩
```

Noktalar, `obtain`'in iki hedef yaptığını ve her durumun iki satırlık bir ispatı olduğunu gösterir. `match` aynı iki durumu örüntü olarak gösterir.
:::

::: solution exr:tac-term-or-tactic
```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r := by
  intro h hp hq
  exact h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 :=
  h 1 (h 0 h0)
```

Birinci önermenin terimi daha kısadır ve ispatın tamamını tek satırda söyler: ikiliyi kurun ve `h`'yi ona uygulayın. İkincinin terimi de kısadır, ama okuyucu `apply`'ın birleştirmeyle bulduğu `1` ve `0` argümanlarını kendisi bulmalıdır. Bu tür adımların uzun bir zinciri için taktik ispatı daha kolay okunur, çünkü her adım kendi hedefini gösterir.
:::

::: hint exr:tac-push-neg
`push Not` sonrasında hipotez `y < x` olur. `h`'yi aralığın yarısına, $(x - y)/2$'ye uygulayın.
:::

::: solution exr:tac-push-neg
Kâğıt üzerinde: $x > y$ olsun. $\varepsilon = (x - y)/2 > 0$ alalım. O zaman $x \le y + (x - y)/2$ olur, yani $x - y \le (x - y)/2$ ve bu $x - y > 0$ için yanlıştır.

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := by
  by_contra hxy
  push Not at hxy
  have h1 := h ((x - y) / 2) (by linarith)
  linarith
```

İlk `linarith`, `hxy`'den $(x - y)/2 > 0$ olduğunu ispatlar, ikincisi `hxy` ve `h1` içindeki çelişkiyi bulur.
:::

::: solution exr:tac-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Ağaç, @fig:tac-goal-tree ile aynı biçimdedir. `induction` iki hedef yapar. `simp`, toplamın boş olduğu `zero` durumunu kapatır. `succ` durumunda yeniden yazma hedefi `k ^ 2 + (2 * k + 1) = (k + 1) ^ 2` yapar ve `ring` onu kapatır.
:::

::: hint exr:tac-bernoulli
Adımda tümevarım hipotezini $1 + x \ge 0$ ile çarpın. Fazladan gelen $k x^2$ terimi negatif değildir.
:::

::: solution exr:tac-bernoulli
```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h1 : 0 ≤ 1 + x := by linarith
    have h2 : 0 ≤ (k : ℝ) * x ^ 2 := by positivity
    calc 1 + ((k + 1 : ℕ) : ℝ) * x ≤ (1 + k * x) * (1 + x) := by
          push_cast
          nlinarith
      _ ≤ (1 + x) ^ k * (1 + x) := by gcongr
      _ = (1 + x) ^ (k + 1) := by ring
```

İlk adım $1 + (k+1)x \le 1 + (k+1)x + kx^2 = (1 + kx)(1 + x)$ eşitsizliğidir. `push_cast`, `k + 1`'in zorlamasını `ℝ` içinde `k + 1` yapar ve `nlinarith`, `h2`'yi kullanır. İkinci adım `ih`'yi $1 + x$ ile çarpar ve `gcongr`, yan hedef için `h1`'i kullanır.
:::

::: solution exr:tac-axioms
```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```

```text
'Nat.mul_comm' does not depend on any axioms
'Finset.sum_range_succ' depends on axioms: [propext, Classical.choice, Quot.sound]
'Nat.exists_infinite_primes' depends on axioms: [propext, Classical.choice, Quot.sound]
'funext' depends on axioms: [Quot.sound]
'Set.ext' depends on axioms: [propext, Quot.sound]
```

`Nat.mul_comm`, tanımlardan yapılan bir tümevarım ispatıdır, bu yüzden hiçbir aksiyoma ihtiyaç duymaz. `funext`, Lean'de `Quot.sound`'dan ispatlanan bir teoremdir: bir fonksiyon, eşit değerler bağıntısı altındaki sınıfıyla aynıdır. `Set.ext`, yüklemler için `funext`'i, iki denk önermeyi eşit yapmak için de `propext`'i kullanır. Diğer ikisi, bir yerde `Classical.choice` kullanan Mathlib lemmalarını kullanır. Her birinin seçimsiz bir ispatı vardır, ama `#print axioms` bu ispatın neyi kullandığını gösterir, @chk:tac-kernel içinde olduğu gibi.
:::

::: hint exr:tac-diaconescu
\(a) için hem `U u` hem de `V v` ifadesini ayırın. `u = True` ve `v = False` ise `u ≠ v` olur. Diğer her durumda `p` geçerlidir. (b) için `U = V` olduktan sonra, `Classical.choose`'un iki terimi yalnızca bir ispatta farklıdır ve bir önermenin iki ispatı eşittir.
:::

::: solution exr:tac-diaconescu
```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := by
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have u_def : U (Classical.choose exU) := Classical.choose_spec exU
  have v_def : V (Classical.choose exV) := Classical.choose_spec exV
  have not_uv_or_p : Classical.choose exU ≠ Classical.choose exV ∨ p := by
    rcases u_def with hut | hp
    · rcases v_def with hvf | hp
      · left
        rw [hut, hvf]
        exact true_ne_false
      · exact Or.inr hp
    · exact Or.inr hp
  have p_implies_uv : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hpred : U = V := by
      funext x
      exact propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have h₀ : ∀ eU eV, @Classical.choose _ U eU = @Classical.choose _ V eV := by
      rw [hpred]
      intros
      rfl
    exact h₀ _ _
  rcases not_uv_or_p with hne | hp
  · exact Or.inr (fun hp => hne (p_implies_uv hp))
  · exact Or.inl hp
#print axioms F4.em'
```

```text
'F4.em'' depends on axioms: [propext, Classical.choice, Quot.sound]
```

\(b) maddesinde `rw [hpred]`, bütün `eU` ve `eV` ispatları hakkındaki `h₀` önermesinde `U`'yu `V` yapar. Bundan sonra iki taraf da `V`'nin, `∃ x, V x` önermesinin iki ispatıyla alınmış `Classical.choose` değeridir ve `rfl`, ispatların tanımsal eşitliğiyle hedefi kapatır. (c) için: `u ≠ v` ise `p` geçersizdir, çünkü `p`, `u = v` sonucunu verir. Lean'in `Classical.em` için kendi ispatı da aynı planı izler.
:::

::: solution exr:tac-native-decide
```lean
theorem F4.prime_nd : Nat.Prime 1000003 := by native_decide
theorem F4.prime_nn : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_nd
#print axioms F4.prime_nn
```

```text
'F4.prime_nd' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_nd._native.native_decide.ax_1_1]
'F4.prime_nn' depends on axioms: [propext, Classical.choice, Quot.sound]
```

`decide` ile Lean durur:

```text
error: maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

`decide`, çekirdekten asallık testini tanımsal eşitlik kurallarıyla `true`'ya indirgemesini ister. Test birçok böleni tek tek dener. Her adım çekirdeğin terimlerinde yavaştır ve indirgeme özyineleme sınırını aşar. `native_decide` testi makine koduna derler ve çalıştırır. Çekirdek bu çalıştırmayı kontrol edemez: yalnızca yeni bir aksiyom görür, burada testin `true` verdiğini söyleyen `F4.prime_nd._native.native_decide.ax_1_1`. İspatı kabul etmek için Lean'in derleyicisine, çağırdığı koda ve makineye güvenmeniz gerekir. `norm_num`, Mathlib lemmalarından ve küçük aritmetik adımlardan bir ispat kurar ve çekirdek bunun hepsini kontrol eder. Bu yüzden listesinde yalnızca olağan üç aksiyom vardır.
:::

::: solution exr:tac-goal-engine
Taktik, Lean'in `assumption`'ının yaptığı gibi hipotezleri sondan başa doğru arar.

```go file=examples/F4/goals/goals.go region=assumption
// Assumption closes the first goal with a hypothesis whose type is the
// target. It searches the context from the last hypothesis to the first.
func (s *State) Assumption() error {
    g, err := s.first()
    if err != nil {
        return err
    }
    for i := len(g.Hyps) - 1; i >= 0; i-- {
        if stlc.Equal(g.Hyps[i].Type, g.Target) {
            s.fill[g.Hole] = stlc.Var(g.Hyps[i].Name)
            s.Goals = s.Goals[1:]
            return nil
        }
    }
    return fmt.Errorf("assumption: no hypothesis has type %s", g.Target)
}
```

```go file=examples/F4/goals/goals_test.go region=assumption-run
target := stlc.Arrow(stlc.Prod(p, q), stlc.Arrow(p, p))
s := Start(target)
s.Intro("h")
s.Intro("hp")
err := s.Assumption()
term, _ := s.Term()
a, _ := stlc.Check(stlc.Context{}, term)
fmt.Println(err, Show(term), stlc.Equal(a, target))
```

```text
<nil> fun h => fun hp => hp true
```

Motor, `Assumption`'ın doğru olduğuna dair bir ispata ihtiyaç duymaz, çünkü son adım terimi `stlc.Check` ile kontrol eder. `Assumption` boşluğa yanlış bir ad koysaydı, kontrol başarısız olur ya da başka bir tip verirdi, @sec:tac-kernel kısmındaki `trust` testinde olduğu gibi.
:::
