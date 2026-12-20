---
title: Eşitlik ve yeniden yazma
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/05-tac-rewrite.md
source_hash: "8af8cef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hesabın adımlarının çoğu, bir terimi ona eşit olan başka bir terimle değiştirir. Lean'de bu adımlar yeniden yazmadır ve en çok kullandığınız taktik de `rw` taktiğidir. Bu kısım onu açar: eşitliğin Bölüm 2'deki tümevarımsal tiplerden biri olduğunu ve bir yeniden yazmanın onun eleme kuralının bir kullanımı olduğunu gösterir.

## Eq tipi

`a = b` önermesi `Eq a b` tipidir. Lean onu tek kurucusu olan bir tümevarımsal tip olarak tanımlar:

```lean
#print Eq
```

```text
inductive Eq.{u_1} : {α : Sort u_1} → α → α → Prop
number of parameters: 2
constructors:
Eq.refl : ∀ {α : Sort u_1} (a : α), a = a
```

Tek kurucu `Eq.refl a`, `a = a` önermesini ispatlar ve başka bir şey ispatlamaz. Bu yüzden, @sec:typ-defeq kısmındaki hesaplama da hesaba katılırsa, bir eşitliğin ispatını kurmanın tek yolu `rfl`'dir: `rfl : 2 + 2 = 4` kontrolü geçer, çünkü `2 + 2` hesaplanınca `4` olur. Bir eşitliğin bir lemma ya da `ring` ile yapılan her diğer ispatı, sonunda `rfl` ve eleme kuralından kurulmuş bir terimdir.

Eleme kuralı, `a = b` ispatının nasıl kullanılacağını söyler. Sözle: bir özellik `a` için doğruysa ve `a = b` ise, özellik `b` için de doğrudur. F1'in eşitlerin yerine koyulması dediği kural budur. Lean'de bu kuralın birkaç biçimi vardır. `rw`'nin kullandığı biçim `Eq.mpr`'dir ve `congrArg` ile birlikte çalışır:

```lean
#check @Eq.mpr
#check @congrArg
```

```text
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
@congrArg : ∀ {α : Sort u_1} {β : Sort u_2} {a₁ a₂ : α} (f : α → β), a₁ = a₂ → f a₁ = f a₂
```

`congrArg f h`, `h : a₁ = a₂` ispatını `f a₁ = f a₂` ispatına çevirir: eşit argümanlar eşit değerler verir. `Eq.mpr`, iki tip arasındaki `α = β` eşitliğini alır ve `β` tipindeki bir terimi `α` tipindeki bir terime çevirir. `α` ve `β` birer önerme olduğunda, yeni önermenin ispatını eski önermenin ispatına çevirir.

## rw ne kurar

Hedef `a + 1 = b + 1` ve `h : a = b` olsun. `rw [h]` taktiği hedefteki her `a` yerine `b` yazar. Böylece hedef `b + 1 = b + 1` olur ve `rw` her yeniden yazmadan sonra denediği `rfl` ile onu kapatır. `show_term` terimi gösterir:

```lean
example (a b : ℕ) (h : a = b) : a + 1 = b + 1 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a + 1 = b + 1) h)) (Eq.refl (b + 1))
```

Terimi içeriden okuyun. `fun _a => _a + 1 = b + 1` fonksiyonu, `a`'nın bulunduğu yerde bir boşluk olan hedeftir. Bu, yeniden yazmanın *motifidir*. `congrArg` onu `h`'ye uygular ve `(a + 1 = b + 1) = (b + 1 = b + 1)` ispatını verir. `id` hiçbir şeyi değiştirmez. Sonra `Eq.mpr`, yeni hedefin `Eq.refl (b + 1)` ispatını eski hedefin ispatına çevirir. @fig:tac-rewrite adımları gösteriyor.

::: figure fig:tac-rewrite {fig=f4-tac-rewrite width=1.0}
`rw [h]` taktiğinin `h : a = b` ile yaptığı iş. Hedeften `a` soyutlanarak bir motif elde edilir ve motifin `b`'ye uygulanmış hâli yeni hedeftir. Yeni hedefi `rfl` kapatır. Terimde motife ve `h`'ye uygulanan `congrArg`, eski hedefle yeni hedef arasında bir eşitliktir. Sonra `Eq.mpr`, yeni hedefin ispatını eski hedefin ispatına çevirir.
:::

::: proposition prop:tac-rw-is-eq-rec (Yeniden yazma, Eq tipinin eleme kuralının bir uygulamasıdır) {lean="none: a fact about the terms that a tactic builds; the show_term run above shows one case"}
`h : a = b` olsun ve hedef `P a` olsun. Burada `P`, her `a`'sı soyutlanmış hedeftir. O zaman `rw [h]` hedefi `P b` yapar ve eski hedefin yerine koyduğu terim `Eq.mpr (congrArg P h) ?new` olur. Burada `?new : P b` yeni hedeftir. `rw [← h]` ile `a` ve `b`'nin rolleri yer değiştirir.
:::

::: proof
`congrArg P h` terimi `P a = P b` tipindedir ve bu eşitlikle `Eq.mpr`, `P b` tipindeki bir terimi `P a` tipindeki bir terime çevirir. Böylece terim eski hedefin tipine sahiptir ve tek boşluğu yeni hedeftir. `Eq.mpr` kendisi `▸` ile tanımlanır ve üçgen, `Eq` tümevarımsal tipinin özyineleyicisi `Eq.rec`'in bir uygulamasını temsil eder. `rw [← h]` için taktik, `h` yerine `h.symm : b = a` eşitliğini kullanır.
:::

Aynı terimi elle de yazabilirsiniz. Motif `P` bir değişken olarak verildiğinde terim `id` gerektirmez:

```lean
theorem F4.rw_term (P : ℕ → Prop) (a b : ℕ) (h : a = b) (hb : P b) : P a :=
  Eq.mpr (congrArg P h) hb
```

Yeniden yazma listesi, her eşitlik için bir tane olmak üzere bu terimlerden oluşan bir zincirdir. `←` oku bir eşitliği sağdan sola kullanır:

```lean
example (a b c : ℕ) (h1 : a = b) (h2 : c = b) : a = c := by
  rw [h1, ← h2]
```

`rw [h1]` sonrasında hedef `b = c` olur. `rw [← h2]` sonrasında her `b` yerine `c` yazılır, hedef `c = c` olur ve `rfl` onu kapatır. Eşitliğin sol tarafı hedefte görünmüyorsa yeniden yazma başarısız olur. Ayrıca sol tarafın göründüğü her yeri yeniden yazar, bu da istediğinizden fazla yer olabilir. Bu önem taşıdığında yerleri `nth_rw` ve `conv` seçer.

## Eşit fonksiyonlar ve eşit kümeler

İki fonksiyon, her noktada aynı değeri verdiğinde eşittir. Bu, *fonksiyon genişlemesi* kuralıdır ve `funext x` taktiği onu uygular: `f = g` hedefini, yeni bir `x` değişkeni için `f x = g x` hedefine çevirir.

```lean
example : (fun x : ℕ => x + 0) = (fun x => x) := by
  funext x
  rfl
```

Lean 4'te fonksiyon genişlemesi bir teoremdir: `funext`. Bu teorem Kısım 3.7'deki `Quot.sound` aksiyomundan ispatlanır. Bölüm 2'deki, aksiyomsuz tip teorisinde ispatlanamaz.

Kümeler için `ext x` taktiği aynı işi yapar: iki küme aynı elemanlara sahipse eşittir. `A = B` hedefini `x ∈ A ↔ x ∈ B` hedefine çevirir. Bu, F1'deki “birinin her elemanı ötekinin de elemanıdır” ispatıdır.

```lean
example (A B : Set ℕ) : A ∩ B = B ∩ A := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨hb, ha⟩
  · rintro ⟨hb, ha⟩
    exact ⟨ha, hb⟩
```

`ext x` sonrasında hedef şudur:

```text
A B : Set ℕ
x : ℕ
⊢ x ∈ A ∩ B ↔ x ∈ B ∩ A
```

`rintro` taktiği, `intro` ve ardından yeni hipotez üzerinde `rcases` uygulamaktır: `x ∈ A ∩ B` bir ikilidir, bu yüzden `⟨ha, hb⟩` örüntüsü iki parçasını adlandırır. `ext` taktiği, Mathlib'de genişleme lemması olan her tip için çalışır: fonksiyonlar, kümeler, ikililer, matrisler, doğrusal dönüşümler.

`congr` taktiği ters yönde gider. `congrArg` ile `f x = f y` hedefini `x = y` hedefine çevirir. Bir sayı verildiğinde o kadar düzey aşağı iner:

```lean
example (f : ℕ → ℕ) (a b : ℕ) (h : a = b) : f (a + 1) = f (b + 1) := by
  congr 1
  rw [h]
```

`congr 1` sonrasında hedef `a + 1 = b + 1` olur. Yalın bir `congr` daha ileri gider, `a = b` hedefine ulaşır ve onu `h` hipoteziyle kapatır. Fonksiyonlar aynı değilse `congr` kullanırken dikkat edin: `f x = g y` hedefinden `f = g` ve `x = y` hedeflerini üretir ve eşitlik doğru olsa bile ilki yanlış olabilir.

## calc ile zincirler

Kâğıt üzerindeki bir hesap, her adımın gerekçesi olan bir $a = b \le c = d$ zinciridir. Lean'de aynı zincir bir `calc` bloğudur. Her satır sıradaki terimi, bağıntıyı ve adımın ispatını verir:

```lean
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  calc 2 * a * b = 2 * a * b + 0 := by ring
    _ ≤ 2 * a * b + (a - b) ^ 2 := by gcongr; positivity
    _ = a ^ 2 + b ^ 2 := by ring
```

Bir satırın başındaki `_`, önceki satırın sağ tarafının yerine geçer. Lean adımları, her bağıntı çiftinin geçişkenlik lemmalarıyla birleştirir: `=` ile ardından gelen `≤`, `≤` verir; `≤` ile ardından gelen `<`, `<` verir. @fig:tac-calc-chain zinciri gösteriyor. Ortadaki adım `gcongr` kullanır; bu, $2ab + 0 \le 2ab + (a - b)^2$ hedefini $0 \le (a - b)^2$ hedefine indirger. `positivity` ise bir karenin negatif olmadığını ispatlar.

::: figure fig:tac-calc-chain {fig=f4-tac-calc-chain width=1.0}
$2ab \le a^2 + b^2$ için `calc` ispatı. Her satırda bir bağıntı, bir terim ve onun ispatı vardır. İlk ve son adımlar `ring` ile ispatlanan eşitliklerdir, ortadaki adım bir eşitsizliktir. Eşitlikler arasındaki tek bir `≤`, bütün zinciri `≤` yapar.
:::

Bir adım bir terim de olabilir. Sıradaki ispatta iki adım, hipotezlere uygulanan Mathlib lemmalarıdır:

```lean
example (a b : ℝ) (hab : 0 ≤ a) (h : a ≤ b) : a * a ≤ b * b :=
  calc a * a ≤ b * a := mul_le_mul_of_nonneg_right h hab
    _ ≤ b * b := mul_le_mul_of_nonneg_left h (hab.trans h)
```

İlk adım `a ≤ b` eşitsizliğini sağdan `a ≥ 0` ile çarpar, ikinci adım soldan `b ≥ 0` ile çarpar. Burada `hab.trans h : 0 ≤ b` geçişkenlikten gelir. Bir `calc` bloğu bir terimdir, bu yüzden bu ispatta `by` yoktur. Kâğıt üzerindeki bir hesaba en yakın ispat biçimi budur.

::: check chk:tac-rewrite
1. Hedef `f (a + a) = f (2 * a)` ve `h : a + a = 2 * a` olsun. `rw [h]` taktiğinin motifi nedir ve yeni hedef nedir?
2. `h : x = y` iken `rw [h]` neden `y + 1 = 3` hedefinde başarısız olur? `rw [← h]` ne verirdi?
3. `a < b`, `b = c`, `c ≤ d` zinciri hangi bağıntıyı ispatlar?
:::
