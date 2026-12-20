---
title: Terim kipi
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/03-tac-terms.md
source_hash: "0c67f273"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taktik ispatı bir terim kurar. Terimi siz de `by` kullanmadan kendiniz yazabilirsiniz. Önermesinin biçimini izleyen kısa bir ispatta terim çoğu zaman taktiklerden daha kısadır ve aynı şeyi söyler. Bu kısım, ispatlarda en çok kullandığınız terim biçimlerini verir.

::: definition def:tac-term-proof (Terim ispatı) {lean="none: a form of Lean source, not a declaration"}
Bir $B$ önermesinin **terim ispatı** (term proof), `:=` işaretinden hemen sonra yazılan ve bir taktik listesiyle üretilmeyen, $B$ tipinde bir terimdir. Bunun içinde bir parça yine de `by tac` biçiminde bir taktikle verilebilir.
:::

İki biçim arasındaki çizgi keskin değildir. Bir terim ispatı bir parça için bir `by` bloğu içerebilir, bir taktik ispatı da `exact` sonrasında bir terim içerebilir. Sözcükler ispatın nereden başladığını söyler: bir terimle mi, yoksa `by` ile mi.

## Çiftler ve fonksiyonlar

Bölüm 2, bağlaçlar için terimleri verdi: $\to$ ve $\forall$ için bir fonksiyon, $\wedge$ ve $\exists$ için bir çift, $\vee$ için etiketli bir kurucu. İki gösterim bunları kısaltır. *Anonim kurucu* `⟨a, b⟩`, beklenen tipin tek kurucusunu, adı ne olursa olsun uygular: `And.intro`, `Exists.intro`, `Iff.intro` ya da bir yapının kurucusu. Lean hangisi olduğunu bulmak için beklenen tipe bakar. `fun` içindeki bir örüntü bir çifti hemen parçalarına ayırır.

```lean
example (p q : Prop) : p ∧ q → q ∧ p := fun ⟨hp, hq⟩ => ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

İlk satırda fonksiyonun argümanı `p ∧ q` önermesinin bir ispatıdır ve `⟨hp, hq⟩` örüntüsü onun iki parçasını adlandırır. İkinci satırda `h.1` ve `h.2`, `And.left h` ve `And.right h` olan iki izdüşümdür. Her iki ispat da `intro`, `obtain` ve `constructor` kullanan taktik ispatıyla aynı içeriğe sahiptir, ama tek satırdadır.

Anonim kurucu iç içe geçebilir. $\exists x, P\,x \wedge Q\,x$ için `⟨w, hp, hq⟩` terimi `⟨w, ⟨hp, hq⟩⟩` yerine geçer: açılı parantezler, önerme gibi, sağa doğru gruplanır.

## match ile durumlar

$p \vee q$ üzerinde durumlara ayırarak ispat, ispat üzerinde bir `match`'tir. `match`'in her satırı `Or`'un bir kurucusunu ve o durum için terimi verir.

```lean
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  match h with
  | .inl hp => .inr hp
  | .inr hq => .inl hq
```

`.inl` ve `.inr` adlarının önünde bir nokta vardır: Lean bunları beklenen tipin ad alanında, burada `Or` içinde bulur. Aynı `match` her tümevarımsal tip üzerinde, her kurucu için bir satırla çalışır. `ℕ` üzerinde satırlar `| 0 => ...` ve `| n + 1 => ...` olur, @sec:typ-recursion kısmındaki özyinelemeli tanımlarda olduğu gibi.

## ▸ ile yeniden yazma

`h : a = b` ve `P a` ispatından, `h ▸ ha` terimi `P b` önermesinin bir ispatıdır. Üçgen, `ha` tipini eşitlikle, tiplerin uyuşmasını sağlayan yönde yeniden yazar.

```lean
example (a b : ℕ) (P : ℕ → Prop) (h : a = b) (ha : P a) : P b := h ▸ ha
```

Üçgen, `rw` taktiğinin terim biçimidir. Kısım 3.5, bunun altında ne olduğunu gösterir: `Eq` tipinin eleme kuralının bir kez kullanılması.

## have ve show ile adımlar

Uzun bir terim, adlandırılmış adımlara bölündüğünde daha kolay okunur. `have h : A := t; u` terimi `A` önermesini `t` ile ispatlar, sonra `u` verir. `u` içinde `h`, bu ispatın adıdır. `show B from u` terimi, `u`'nun sahip olması gereken `B` tipini söyler. İkisi de kendi satırlarında durabilir:

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q :=
  have hqp : q ∧ p := ⟨hq, hp⟩
  show p ∧ q from ⟨hqp.2, hqp.1⟩
```

Bu, kâğıt üzerindeki bir ispattır ve terim olarak yazılmıştır: önce bir olgu, sonra hedef, her birinin gerekçesiyle. @sec:tac-basic kısmındaki `have` ve `show` taktikleri taktik kipinde aynı işi yapar ve aynı terimi kurar.

## Bir terimin içinde taktik

Bir terimin bir parçasını yazmak zorsa, onun yerine `by` ve bir taktik koyun. Burada tanık bir terimdir ve iki eşitsizlik `linarith`'e bırakılmıştır.

```lean
example (x y : ℝ) (h : x < y) : ∃ z, x < z ∧ z < y :=
  ⟨(x + y) / 2, by linarith, by linarith⟩
```

Lean terimi dıştan içe doğru ayrıntılandırır. Beklenen tipin bir `∃` olduğunu görür, bu yüzden açılı parantezler `Exists.intro` ve `And.intro` olur. Sonra her `by` bloğunun tipini bilir: `x < (x + y) / 2` ve `(x + y) / 2 < y`. Her `by` bloğu tek hedefli küçük bir taktik ispatıdır ve onun terimi bloğun yerini alır.

::: example ex:tac-two-forms (İki biçimde bir ispat)
$(p \to q) \to \neg q \to \neg p$ önermesi, F1'deki karşıt terstir. Terim olarak, üç argümanlı bir fonksiyondur, çünkü $\neg p$, $p \to$ `False` demektir:

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p :=
  fun hpq hnq hp => hnq (hpq hp)
```

Taktik kipinde aynı ispat, her argüman için bir `intro` ve bir `exact`'tir:

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

İki ispat aynı ispat terimini verir. Taktik ispatı yol boyunca hedefleri gösterir. Terim ispatı daha kısadır ve karşıt tersin fonksiyonların bir bileşkesi olduğunu gösterir.
:::

## Hangi biçim kullanılmalı

Uygulamada işe yarayan bir kural: ispat önermenin biçimini izliyorsa terim yazın, izlemiyorsa taktik kullanın. `⟨h.2, h.1⟩` terimi dört taktikten daha açıktır. Ama bir lemma araması, bir hesaplama ya da on adımlık yeniden yazma gerektiren bir ispat taktik kipinde daha açıktır, çünkü infoview her adımdan sonra geriye ne kaldığını gösterir. Mathlib iki biçimi de, çoğu zaman tek bir ispatta kullanır. Kısa terimler `exact` içinde ve lemmaların argümanlarında görünür, ispatın yapısını ise taktikler kurar.

::: check chk:tac-terms
1. `p ∧ q → p ∨ q` tipinde bir terim yazın.
2. Beklenen tip `∃ n : ℕ, n > 3` olduğunda anonim kurucu `⟨x, hx⟩` ne anlama gelir? Beklenen tip `{n : ℕ // n > 3}` olduğunda ne anlama gelir?
3. `⟨(x + y) / 2, by linarith, by linarith⟩` içinde Lean, ilk `by linarith` bloğunun hedefini nasıl bilir?
:::
