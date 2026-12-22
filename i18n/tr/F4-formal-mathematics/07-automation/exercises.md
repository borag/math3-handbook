---
title: Alıştırmalar
source: content/F4-formal-mathematics/07-automation/exercises.md
source_hash: "8a7c0ada"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:auto-one-tactic {level=1 lean=true}
Her hedefi bu bölümdeki tek bir taktikle ispatlayın. Her biri için hangi taktiği seçtiğinizi ve nedenini söyleyin.

```text
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := sorry
example : (7 : ℝ) / 2 - 1 / 2 = 3 := sorry
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := sorry
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := sorry
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := sorry
example (p q : Prop) : p ∧ q → q ∧ p := sorry
example : Continuous (fun x : ℝ => Real.exp x * x) := sorry
example : Nat.Prime 101 := sorry
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := sorry
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := sorry
```
:::

::: exercise exr:auto-simp-question {level=1 lean=true}
Bu hedeflerde `simp?` çalıştırmadan önce hangi lemmaları yazdıracağını tahmin edin. Sonra çalıştırın ve karşılaştırın. Değişkenler doğal sayıdır, `xs` doğal sayılardan oluşan bir listedir ve `s` bir kümedir.

```text
example (xs : List ℕ) : xs ++ [] = xs := by simp?
example (a : ℕ) : (a * 1 + 0) ^ 1 = a := by simp?
example (n : ℕ) : 0 < n + 1 := by simp?
example {α : Type*} (s : Set α) : s ∩ s = s := by simp?
example (a b : ℕ) : ¬ (a ≠ b) ↔ a = b := by simp?
```
:::

::: exercise exr:auto-which-tactic {level=2 lean=true}
Her hedef için `ring`, `linarith`, `omega` ve `positivity` taktiklerinden hangilerinin onu ispatladığını, her cevabın nedeniyle birlikte söyleyin. Sonra cevaplarınızı Lean'de kontrol edin. Hiçbirinin ispatlamadığı hedef için ispatlayan bir taktik bulun.

```text
(a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2
(x y : ℝ) (h : x ≤ y) : 2 * x ≤ x + y
(n : ℕ) : n - 3 ≤ n
(x y : ℝ) : 0 ≤ x ^ 2 + y ^ 2
(n : ℤ) : n % 2 = 0 ∨ n % 2 = 1
(x : ℤ) (h : x < 3) : x ≤ 2
(n : ℕ) : 0 < 2 ^ n
(a : ℝ) : a / 2 + a / 2 = a
(x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1
(n : ℕ) : n * 0 + 5 = 5
```
:::

::: exercise exr:auto-simp-lemma {level=2 lean=true}
`F4.triple (n : ℕ) : ℕ := 3 * n` tanımını yapın. `F4.triple (a + b) = F4.triple a + F4.triple b` olduğunu söyleyen `F4.triple_add` lemmasını yazıp ispatlayın ve onu `@[simp]` ile etiketleyin. Sonra `F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c` eşitliğini `simp` ile ispatlayın ve `simp?` ile yazdırılan satırı okuyun. Lemmanın bu yönü `simp` için neden doğru yöndür ve aynı simp kümesinde diğer yön neyi bozardı?
:::

::: exercise exr:auto-linear-combination {level=2 lean=true}
Katsayıları bulun ve her hedefi `linear_combination` ile ispatlayın. (a) $x + 2y = 5$ ve $3x - y = 1$ eşitliklerinden $x = 1$ olduğunu ispatlayın. (b) $a = b + 1$ ve $b^2 = 4$ eşitliklerinden $a^2 - 2a + 1 = 4$ olduğunu ispatlayın. (b)'de bir katsayı sayı değildir.
:::

::: exercise exr:auto-casts {level=2 lean=true}
`n : ℕ` için her önermeyi ispatlayın. (a) `((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n`. (b) `1 ≤ n` hipoteziyle `((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1`; bir kez `push_cast` ile, bir kez `omega` ile. (c) (b)'nin hipotez olmadan yanlış olduğunu gösterin. (d) `h : ((n : ℝ) - 1) ^ 2 = 0` hipotezinden `n = 1` olduğunu ispatlayın.
:::

::: exercise exr:auto-gcongr {level=2 lean=true}
`gcongr` ile ispatlayın: (a) $0 \le x$ ve $x \le y$ koşullarından $x^3 + 1 \le y^3 + 1$; (b) $0 < b$ ve $b \le c$ koşullarından $1/c \le 1/b$; (c) $x \le y$ koşulundan $e^x \le e^y$. (b)'de $0 < b$ hipotezini kaldırın ve `gcongr`'ın bıraktığı hedefi okuyun. Önerme hipotez olmadan hâlâ doğru mu?
:::

::: exercise exr:auto-congruence-by-hand {level=2 lean=true}
$f : \mathbb{N} \to \mathbb{N}$ için $f(f(f(a))) = a$ ve $f(f(f(f(f(a))))) = a$ olsun. $f(a) = a$ olduğunu kâğıt üzerinde, yalnızca eşit argümanların eşit değerler verdiği kuralıyla ispatlayın. Sonra `grind` ile, bir kez daha da iki yeniden yazmayla ispatlayın.
:::

::: exercise exr:auto-farkas-two {level=3 lean=true}
(a) $2x \ge 3$ ve $x \le 1$ koşullarından $c > 0$ ile $c \le 0$ çelişkisini veren negatif olmayan katsayılar bulun. (b) Aynısını $x + y \ge 4$, $x - y \le 0$ ve $y \le 1$ için yapın. (c) (b) sistemindeki $y$'yi Fourier ve Motzkin yöntemiyle elle yok edin ve çelişkiyi $x$ cinsinden görün. (a) ve (b)'yi `linarith` ile kontrol edin.
:::

::: exercise exr:auto-simp-loop {level=3 lean=true}
`add_comm` lemması `a + b` ifadesini `b + a` olarak yeniden yazar, bu yüzden `simp [add_comm]` döngüye girecek gibi görünür. Doğal sayılar için `simp [add_comm]` taktiğinin `a + b = b + a` eşitliğini ispatladığını kontrol edin ve neden durduğunu açıklayın. Sonra bunun neden Kısım 7.1'deki `F4.f_eq` ve `F4.g_eq` için işe yaramadığını açıklayın ve `F4.f n = n` eşitliğini `simp` ile ve döngüye girmeyen bir lemma kümesiyle ispatlayın.
:::

::: exercise exr:auto-omega-linarith {level=3 lean=true}
$a, b$ doğal sayıları için her hedefte hem `omega` hem `linarith` deneyin: (a) $a \le (a - b) + b$; (b) $b \le a$ hipoteziyle $(a - b) + b = a$; (c) $a - (a - b) = \min(a, b)$. Sonuçları, her taktiğin doğal sayılarda çıkarma hakkında bildiklerinden yola çıkarak açıklayın. Mathlib'in hangi lemması (b)'yi tek adımda ispatlar?
:::

::: exercise exr:auto-ringnf-compute {level=3 compute=true}
Kısım 7.3'teki `examples/F4/ringnf` programıyla, $1 \le k \le 4$ ve $1 \le n \le 6$ için $(x_1 + \dots + x_k)^n$ ifadesinin normal biçimindeki tek terimli sayısını ve katsayıların toplamını hesaplayın. Formülleri tahmin edin ve ispatlayın. Bu formüller, @fig:auto-timing içinde `ring` taktiğinin $(a + b + c)^n$ üzerindeki süresi hakkında ne söylüyor?
:::

::: exercise exr:auto-fm-compute {level=3 compute=true}
Kısım 7.6'daki sistemi alın: $27 \le 11x + 13y \le 45$ ve $-10 \le 7x - 9y \le 4$. `examples/F4/fm` programıyla ya da elle, $y$'yi Fourier ve Motzkin yöntemiyle yok edin ve rasyonel çözümler için $x$'in aralığını bulun. Sonra bu aralıktaki her tam sayı $x$ için bir tam sayı $y$ olup olmadığını kontrol edin. Bu ne gösteriyor ve `linarith` bunu neden bulamaz?
:::

::: exercise exr:auto-nlinarith-hints {level=3 lean=true}
Gerçek sayılar için her eşitsizliği `nlinarith` ile ve olabildiğince az ipucuyla ispatlayın. Her ipucunun arkasındaki özdeşliği yazın. (a) $ab \le ((a + b)/2)^2$. (b) $ab + bc + ca \le a^2 + b^2 + c^2$. (c) $a, b \ge 0$ için $a^3 + b^3 \ge a^2 b + a b^2$. (b)'nin ipucu olmadan başarısız olduğunu kontrol edin.
:::

::: exercise exr:auto-aesop-rule {level=3 lean=true}
Tek sayıları tümevarımsal bir yüklem olarak tanımlayın:

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)
```

`aesop` taktiğinin `F4.Od 5` hedefini ispatlamadığını gösterin ve iletisini okuyun. `(add safe constructors F4.Od)` tümcesiyle başarılı olmasını sağlayın ve `aesop?` ile yazdırılan betiği okuyun. Bu yüklemin bir kurucusu neden güvenli bir kuraldır?
:::

::: exercise exr:auto-omega-shadows {level=4 source=pugh1991}
Pugh'un makalesindeki karanlık gölge ve gri gölge anlatımını okuyun. $a, b > 0$ olmak üzere $l \le a y$ alt sınırı ve $b y \le u$ üst sınırı için gerçek gölgenin eşitsizliği $b l \le a u$, karanlık gölgenin eşitsizliği ise $a u - b l \ge (a - 1)(b - 1)$ olur. @exr:auto-fm-compute sistemi için iki gölgeyi de hesaplayın. Bu sistemin neden gri gölgeye ihtiyaç duyduğunu ve bu kitabın sabitlediği sürümdeki Lean `omega` taktiğinin onda neden başarısız olduğunu açıklayın.
:::

::: exercise exr:auto-grind-congruence {level=4 source=nelson1980}
Nelson ve Oppen'in kongrüans kapanışı algoritmasını okuyun. Algoritmayı @exr:auto-congruence-by-hand üzerinde elle çalıştırın: terimleri listeleyin, her terim için bir sınıfla başlayın ve her birleştirmeden sonra sınıfları yazın. Sonra algoritmanın sağlam olduğunu ispatlayın: aynı sınıftaki iki terim arasındaki her eşitlik, hipotezlerden yansıma, simetri, geçişkenlik ve kongrüans ile çıkar.
:::
