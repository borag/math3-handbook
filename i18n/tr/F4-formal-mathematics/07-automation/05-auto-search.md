---
title: Mantık ve arama
source: content/F4-formal-mathematics/07-automation/05-auto-search.md
source_hash: "c9d4842a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki taktikler sabit bir sınıftaki hedeflere karar verir. Bu kısmın taktikleri ise arama yapar: kuralları hedefe uygularlar, hedefi bölerler ve bir dal başarısız olunca geri dönerler. Birçok biçimdeki hedefi ispatlayabilirler, ama bir başarısızlık hedefin yanlış olduğu anlamına gelmez.

## tauto

`tauto` taktiği, önermeler mantığının totolojilerini ispatlar. Bunlar F1, @sec:tautologies içindeki, harflerinin bütün doğruluk değerleri için doğru olan formüllerdir. Harfler herhangi bir önermenin yerine geçebilir:

```lean
example (p q : Prop) : (p → q) → (¬ q → ¬ p) := by tauto
example (p q r : Prop) : (p ∨ q) ∧ r ↔ (p ∧ r) ∨ (q ∧ r) := by tauto
example (p q : Prop) : (p → q) ∨ (q → p) := by tauto
```

Üçüncü hedef klasik mantığı gerektirir ve `tauto` onu kullanır. `tauto`, hipotezleri ve hedefi parçalarına ayırır ve her dalı bir hipotezle kapatır. Önermeler mantığı karar verilebilirdir, bu yüzden böyle hedeflerde `tauto` ancak ve ancak hedef bir totoloji ise başarılı olur. $(p \to q) \to (q \to p)$ üzerinde `Tactic tauto failed` hatasıyla başarısız olur ve $p$ yanlış, $q$ doğru değerleri bunun nedenini gösterir.

## aesop

`aesop` taktiği, bir kural kümesiyle ispat arar [@limperg2023aesop]. Bir kural tek bir hedefe etki eder ve sıfır ya da daha fazla yeni hedef verir. Üç tür kural vardır:

- normalleştirme kuralları her hedefte ilk önce çalışır. Başlıcası `simp_all` kuralıdır; hedefi ve bütün hipotezleri birbirleriyle sadeleştirir;
- güvenli kurallar ispatlanabilir bir hedefi asla kaybettirmez. Örneğin `p ∧ q` ifadesini `p` ve `q` olarak bölmek ya da bir değişken tanıtmak böyledir. Aesop bunları geri dönmeden uygular;
- güvenli olmayan kurallar çıkmaza götürebilir. Örneğin hipotezleri yanlış olabilecek bir lemmayı uygulamak böyledir. Her birinin $\%50$ gibi bir başarı olasılığı vardır.

Aesop, @fig:auto-aesop-search içindeki gibi bir hedef ağacı tutar. Her adımda, olasılığı en yüksek olan açık hedefi açar. Bir hedefin olasılığı, ona götüren güvenli olmayan kuralların olasılıklarının çarpımıdır. Bu bir en iyi öncelikli aramadır. Kök ispatlandığında biter: köke uygulanan bir kural, hepsi aynı yolla ispatlanan hedefler bırakır.

::: figure fig:auto-aesop-search {fig=f4-auto-aesop-search width=1.0}
`aesop` için bir arama ağacı. Her kutu bir hedeftir ve her ok olasılığıyla birlikte bir kuraldır. Arama önce olasılığı en yüksek açık hedefi açar: burada 0.5 olasılıklı soldaki hedef başarısız olur ve arama 0.25 olasılıklı hedefle sürer, bu hedef kapanır. Güvenli kuralların sayısı yoktur, çünkü arama onlara hiç geri dönmez.
:::

`simp?` gibi `aesop?` da bulduğu ispatı taktiklerden oluşan bir betik olarak yazdırır:

```lean
example {α : Type*} (s t : Set α) (x : α) (h : x ∈ s) : x ∈ s ∪ t := by
  simp_all only [Set.mem_union, true_or]
example {α : Type*} (p q : α → Prop) (h : ∀ x, p x → q x) (a : α) (ha : p a) :
    ∃ x, q x := by
  apply Exists.intro
  · apply h
    exact ha
```

Bunlar, `aesop?` taktiğinin iki hedef için yazdırdığı betiklerdir. İkincisinde `apply Exists.intro`, tanığı bir metadeğişken olarak açık bırakır. Sonra `apply h`, `p ?w` hedefini bırakır ve `exact ha` tanığı `a` olarak sabitler. Mathlib kendi kurallarını ekler: `@[aesop safe]` ya da `@[aesop unsafe 50%]` ile işaretlenen bir lemma, bir simp lemmasının simp kümesine katıldığı gibi kural kümesine katılır.

Aesop, küçük bir adımın yardımcı olduğu yerde başarısız olabilir. `h : s ⊆ t` varken `s ∩ u ⊆ t ∩ u` hedefinde, hedef Mathlib'in bir lemması olduğu hâlde `failed to prove the goal after exhaustive search` hatasıyla durur. `intro x hx` sonrasında `aesop` onu ispatlar. Kuralları, `intro` bir elemana ad verene kadar kümelerin elemanlarına ulaşmadı.

## grind

`grind` taktiği, hipotezlerdeki olguları ve hedefin değillemesini toplar ve bir çelişki arar. Merkezinde kongrüans kapanışı (congruence closure) vardır [@nelson1980]. Terimleri, birbirine eşit olduğu bilinen terimlerden oluşan sınıflarda tutar ve sınıfları iki kuralla birleştirir. $s = t$ hipotezi, $s$'nin ve $t$'nin sınıflarını birleştirir. $s$ ve $t$ aynı sınıftaysa $f(s)$ ve $f(t)$ de aynı sınıftadır. İşte bir örnek:

```lean
example (f : ℕ → ℕ) (a b c : ℕ) (h1 : f a = b) (h2 : f b = c) (h3 : a = b) :
    f c = c := by grind
```

`h3` ile $a$ ve $b$ aynı sınıftadır ve `h1` ile $f(a)$ da öyledir. $a$ ve $b$ eşit olduğu için $f(a)$ ve $f(b)$ eşittir ve `h2` ile sınıfa $c$ girer. Şimdi sınıf $a, b, c, f(a), f(b)$ terimlerini tutar. $c$ ve $a$ eşit olduğundan $f(c)$, $f(a)$ sınıfına katılır, yani $f(c) = c$ olur. Bu, değillenmiş hedef olan $f(c) \ne c$ ile çelişir.

Bu merkezin çevresinde `grind`, `ℤ` üzerinde ve sıralı cisimler üzerinde doğrusal aritmetik için, değişmeli halkalar için ve daha fazlası için çözücülere sahiptir. Ayrıca `@[grind]` ile işaretlenen lemmaların kalıpları terimler arasında göründüğünde onları somutlaştırır. Sabitlenmiş sürümdeki `grind` belgeleri, doğrusal tam sayı aritmetiği çözücüsünün tam olduğunu söyler ve Kısım 7.6, `grind` taktiğinin ispatladığı ama `omega` taktiğinin ispatlamadığı bir hedef gösterir.

```lean
example (x y : ℤ) (h1 : x ≤ y) (h2 : y < x + 1) : x = y := by grind
example (xs : List ℕ) (h : xs ≠ []) : 0 < xs.length := by grind
```

`grind?`, kullandığı lemmalarla birlikte bir `grind only [...]` çağrısı yazdırır. Kütüphaneden yalnızca kendisi için işaretlenen lemmaları kullanır. `simp` taktiğinin Mathlib'in bir simp lemmasıyla ispatladığı $\sin^2 x + \cos^2 x = 1$ hedefinde başarısız olur.

## fun_prop ve süreklilik

`fun_prop` taktiği, bileşke altında kapalı olan fonksiyon özelliklerini ispatlar: süreklilik, türevlenebilirlik, ölçülebilirlik. Fonksiyonu parçalarına ayırır ve her parça için ve parçaları birleştirmenin her yolu için lemmaları kullanır.

```lean
example : Continuous (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Differentiable ℝ (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Continuous (fun x : ℝ => Real.exp (x ^ 2) * Real.cos x) := by fun_prop
```

Bir parça bir koşul gerektirdiğinde `fun_prop` hangisi olduğunu söyler:

```text
example : Continuous (fun x : ℝ => 1 / x) := by fun_prop
error: `fun_prop` was unable to prove `Continuous fun x => 1 / x`

Issues:
  Failed to prove necessary assumption `∀ (x : ℝ), x ≠ 0` when applying theorem `Continuous.div₀`.
```

$1/x$ fonksiyonu, $1/0 = 0$ olan Mathlib anlamında $0$ noktasında sürekli değildir. Daha eski `continuity` taktiği, süreklilik için `fun_prop` ile aynı işi `aesop` aramasıyla yapar. Daha yavaştır ve yeni kod `fun_prop` kullanır.

::: check chk:auto-search
1. `(p → q) → (¬ p → ¬ q)` bir totoloji midir? `tauto` onunla ne yapar?
2. Yukarıdaki `grind` örneğinde `h3`'ü çıkarırsanız hangi terim sınıflarını elde edersiniz? Hedef hâlâ ispatlanabilir mi?
3. `aesop` neden doğru bir hedefte başarısız olabilir, `tauto` ise bir totolojide neden başarısız olamaz?
:::
