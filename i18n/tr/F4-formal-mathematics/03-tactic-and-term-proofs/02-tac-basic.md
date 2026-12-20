---
title: Temel taktikler
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/02-tac-basic.md
source_hash: "44e28b65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitabın ispatlarındaki işin büyük kısmını yaklaşık yirmi taktik yapar. Bu kısım onları mantık kurallarının sırasıyla, gruplar hâlinde gözden geçirir. Her taktik için hedefteki değişikliği ve taktiğin yazdığı terim parçasını verir. Terimler `show_term` komutundan gelir, onu Kısım 3.4 açıklar; burada terimleri okuyabilmeniz yeterlidir.

## intro, exact ve apply

$p \to r$ hedefi bir fonksiyon ister. `intro hp` taktiği bir fonksiyon başlatır: `fun hp => ?m` yazar ve `hp : p` hipotezini bağlama taşır, böylece yeni hedef `r` olur. `exact t` taktiği, `t` terimi amaç tipindeyse hedefi `t` terimiyle kapatır. `apply f` taktiği geriye doğru çalışır: `f : q → r` iken ve amaç `r` iken `f ?m` yazar ve argüman için `q` hedefini bırakır.

```lean
theorem F4.imp_trans (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  intro hp
  apply hqr
  apply hpq
  exact hp
```

`intro hp` ve `apply hqr` sonrasındaki hedefler şunlardır; @fig:tac-intro-apply değişikliği gösterir.

```text
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ r
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ q
```

::: figure fig:tac-intro-apply {fig=f4-tac-intro-apply width=1.0}
`intro hp` ve `apply hqr` öncesinde ve sonrasında hedef; `p q r : Prop` değişkenleri gösterilmemiştir. `intro`, okun sol tarafını bağlama taşır. `apply hqr`, `hqr : q → r` önermesinin sonundaki `r` ile amacı eşleştirir ve öncül `q`'yu yeni hedef olarak bırakır.
:::

`apply hpq` sonrasında hedef `p` olur ve `exact hp` onu kapatır. Terimde `intro` için bir `fun`, her `apply` için bir uygulama vardır:

```lean
#print F4.imp_trans
```

```text
theorem F4.imp_trans : ∀ (p q r : Prop), (p → q) → (q → r) → p → r :=
fun p q r hpq hqr hp => hqr (hpq hp)
```

`f` birkaç öncüle sahipse `apply f`, hedeften bulamadığı her öncül için bir hedef bırakır. Yani `apply`, F1'deki “$r$'yi ispatlamak için, $r$ ile biten bir teoremin öncüllerini ispatlamak yeter” kuralıdır. `intro` taktiği `∀ x, P x` hedefinde de çalışır, çünkü bu da bir fonksiyon tipidir: `intro x` yeni bir `x` değişkeni ve `P x` hedefini verir. `intro x hx` örneğindeki gibi aynı anda birkaç ad alır.

## constructor, refine ve use

`constructor` taktiği, amaç tipinin uyan ilk kurucusunu uygular ve her argüman için bir hedef bırakır. `p ∧ q` üzerinde, Kısım 3.1'deki gibi `And.intro ?left ?right` yazar. `p ↔ q` üzerinde `Iff.intro` yazar ve iki yönü hedef olarak bırakır.

`refine t` taktiği, boşluklarla `exact t` demektir: `t` içindeki her `?_` yeni bir hedef olur. Yani `refine ⟨?_, ?_⟩`, `p ∧ q` üzerinde `constructor` ile aynı işi yapar ve hedeflere `refine_1` ve `refine_2` adlarını verir. `refine` ile terimin bir kısmını verip geri kalanını bırakabilirsiniz.

`use w` taktiği, bir `∃ x, P x` hedefini `w` tanığıyla ispatlar. `P w` hedefini bırakır, ama önce onu `rfl` ile kapatmayı dener. Burada `7 * 7 = 49` hedefi hemen kapanır:

```lean
example : ∃ n : ℕ, n * n = 49 := by
  use 7
```

Terim `Exists.intro 7 (Eq.refl (7 * 7))` terimidir: tanık ve `7 * 7` ifadesinin kendisine eşit olduğunun ispatı. Bu, `7 * 7` ifadesi `49` olarak hesaplandığı için kontrolden geçer.

## Hipotezleri ayırmak: obtain ve rcases

`h : ∃ x, P x ∧ (Q x ∨ R x)` hipotezi üç parça taşır: bir tanık, `P x` ispatı ve bir `∨` ispatı. Bir örüntüyle kullanılan `obtain` taktiği onu tek satırda ayırır. `⟨x, hp, hq | hr⟩` örüntüsü parçaları adlandırır ve dik çizgi `∨` ifadesini iki duruma böler.

```lean
example (P Q R : ℕ → Prop) (h : ∃ x, P x ∧ (Q x ∨ R x)) :
    ∃ x, P x ∧ (R x ∨ Q x) := by
  obtain ⟨x, hp, hq | hr⟩ := h
  · exact ⟨x, hp, Or.inr hq⟩
  · exact ⟨x, hp, Or.inl hr⟩
```

`obtain` sonrasında, @fig:tac-rcases-pattern gösterdiği gibi, `∨` ifadesinin her tarafı için bir tane olmak üzere iki hedef vardır:

```text
case inl
P Q R : ℕ → Prop
x : ℕ
hp : P x
hq : Q x
⊢ ∃ x, P x ∧ (R x ∨ Q x)

case inr
P Q R : ℕ → Prop
x : ℕ
hp : P x
hr : R x
⊢ ∃ x, P x ∧ (R x ∨ Q x)
```

::: figure fig:tac-rcases-pattern {fig=f4-tac-rcases-pattern width=1.0}
`⟨x, hp, hq | hr⟩` örüntüsünün `h : ∃ x, P x ∧ (Q x ∨ R x)` önermesini nasıl ayırdığı. Açılı parantezler `∃` ve `∧` ifadelerini üç parçaya böler ve adlandırır. Dik çizgi `∨` ifadesini `inl` ve `inr` adlı iki hedefe böler; bunlar yalnızca son hipotezde farklıdır.
:::

Terim, üç tipin eleyicilerini iç içe kullanır:

```text
Try this:
  [apply] exact Exists.casesOn h fun x h =>
    And.casesOn h fun hp right =>
      Or.casesOn right (fun hq => Exists.intro x ⟨hp, Or.inr hq⟩) fun hr => Exists.intro x ⟨hp, Or.inl hr⟩
```

`rcases h with ⟨x, hp, hq | hr⟩` taktiği `obtain` satırıyla aynıdır. `obtain ⟨x, hx⟩ := t` biçimi, henüz hipotez olmayan bir `t` terimini de ayırır; örneğin argümanlara uygulanmış bir lemma gibi.

## left, right ve exfalso

`p ∨ q` hedefinde `left` taktiği sol tarafı, `right` sağ tarafı seçer. Bunlar `Or.inl ?m` ve `Or.inr ?m` yazar. Herhangi bir hedefte `exfalso`, amacı `False` yapar: `False.elim ?m` yazar, çünkü `False` ispatı her şeyi ispatlar.

```lean
example (p q : Prop) (hq : q) : p ∨ q := by
  right
  exact hq
example (p q : Prop) (hp : p) (hnp : ¬p) : q := by
  exfalso
  exact hnp hp
```

Terimler `Or.inr hq` ve `False.elim (hnp hp)` terimleridir. İkinci ispatta `hnp : ¬p`, `p` ispatlarından `False` ispatlarına giden bir fonksiyondur, dolayısıyla `hnp hp : False` olur.

## by_contra ve push Not

`by_contra h` taktiği çelişkiyle ispat başlatır: amacın değillemesini `h` olarak ekler ve amacı `False` yapar. Burada, her pozitif $\varepsilon$ değerinin altında kalan bir sayının en çok $0$ olduğunu ispatlar.

```lean
example (x : ℝ) (h : ∀ ε > 0, x ≤ ε) : x ≤ 0 := by
  by_contra hx
  push Not at hx
  have h2 := h (x / 2) (by linarith)
  linarith
```

`by_contra hx` sonrasında hipotez `hx : ¬x ≤ 0` olur. `push Not at hx` taktiği, F1'deki değilleme kurallarına göre değillemeyi içeri iter ve `hx : 0 < x` verir:

```text
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : ¬x ≤ 0
⊢ False
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : 0 < x
⊢ False
```

Sonra `h2 : x ≤ x / 2`, `h` önermesinden $\varepsilon = x/2$ için gelir ve `linarith`, $0 < x$ ile çelişkiyi bulur. `push Not` taktiğine Mathlib'in önceki sürümlerinde `push_neg` deniyordu. Bu kitabın sürümünde `push_neg` hâlâ çalışır, ama `push Not` isteyen bir uyarı verir.

`by_contra` taktiğinin terimi `Classical.byContradiction fun hx => ?m` terimidir; önermenin bir karar yöntemi varsa `Decidable.byContradiction` olur. Burada `ℝ` üzerindeki sıralamanın, klasik mantık sayesinde, bir karar yöntemi vardır. Bu ispatın geri kalanının terimi uzundur. `show_term` onun için 200 satır yazdırır; satırların neredeyse hepsi `linarith` ve `ring` taktiklerinin bulduğu adımlardır. Kısa bir taktik, uzun bir terimin yerini tutabilir.

## specialize, have ve show

`specialize h a` taktiği, `h : ∀ x, P x` hipotezini `h : P a` ile değiştirir. Yeni bir terim yazmaz: son terimde, ispatın `h` kullandığı yerde `h a` durur.

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n = n + 1) : f 2 = 3 := by
  specialize h 2
  exact h
```

`specialize h 2` sonrasında hipotez `h : f 2 = 2 + 1` olur ve `exact h`, `f 2 = 3` hedefini kapatır, çünkü `2 + 1` ifadesi `3` olarak hesaplanır. Terim `h 2` terimidir.

`have h : A := t` taktiği, `t` ispatıyla bir `h : A` hipotezi ekler; `have h : A := by tac` ise taktik ispatıyla bir hipotez ekler. `show B` taktiği amacı `B` yapar; `B`, hesaplama yapıldığında amaçla aynı olmalıdır. Bu, okuyucu için bir kontroldür ve `B` amaç değilse başarısız olur:

```lean
example (a b : ℕ) (h1 : a ≤ b) (h2 : b ≤ a + 0) : a = b := by
  have h3 : b ≤ a := by simpa using h2
  show a = b
  omega
```

`show a = b` yerine `show b = a` yazılırsa Lean durur:

```text
error: `show` tactic failed, pattern
  b = a
is not definitionally equal to target
  a = b
```

## cases ve induction

`cases n` taktiği, `n`'nin tipinin kurucularına göre durumlara ayırır. Bir doğal sayı için durumlar `zero` ve `succ k` durumlarıdır. `induction n` taktiği aynısını yapar ve `succ` durumuna tümevarım hipotezini ekler. Terimi, @sec:typ-recursion kısmındaki özyineleyicinin bir uygulamasıdır; `#print`, `Nat.rec` biçimlerinden biri olan `Nat.recAux` gösterir. `induction n with` biçiminde her satır bir durumu ve değişkenlerini adlandırır:

```lean
theorem F4.lt_two_pow (n : ℕ) : n < 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

`succ` durumunda, yeniden yazmadan önceki ve sonraki hedef şudur:

```text
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ (k + 1)
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ k * 2
```

`pow_succ` lemması $a^{n+1} = a^n \cdot a$ eşitliğini söyler. Yeniden yazmadan sonra `omega`, `2 ^ k` ifadesini tek bir $y$ bilinmeyeni olarak görür. $k < y$ eşitsizliğinden $k + 1 \le y$ çıkarır ve $y \ge 1$ eşitsizliği $k + 1 < 2y$ sonucunu verir. `cases` taktiği her tümevarımsal tipte ve hipotezlerde de çalışır: `h : p ∨ q` üzerinde `cases h`, `inl` ve `inr` olmak üzere iki durum verir.

## Taktikler ve terimleri

Tablo, bu kısmın taktiklerini her birinin yazdığı terim parçasıyla listeler. `?m` boşluğu yeni bir hedeftir.

| taktik | önceki hedef | terim parçası |
| --- | --- | --- |
| `intro h` | `A → B` | `fun h => ?m` |
| `exact t` | `A` | `t` |
| `apply f` | `B`, `f : A → B` ile | `f ?m` |
| `constructor` | `A ∧ B` | `And.intro ?left ?right` |
| `refine ⟨?_, ?_⟩` | `A ∧ B` | `⟨?m₁, ?m₂⟩` |
| `use w` | `∃ x, P x` | `Exists.intro w ?m` |
| `obtain ⟨x, hx⟩ := h` | herhangi | `Exists.casesOn h fun x hx => ?m` |
| `left`, `right` | `A ∨ B` | `Or.inl ?m`, `Or.inr ?m` |
| `exfalso` | herhangi | `False.elim ?m` |
| `by_contra h` | `A` | `byContradiction fun h => ?m` |
| `specialize h a` | herhangi | `h` yerine `h a` |
| `induction n` | `P n` | `Nat.rec` uygulaması |

`rw` ve `calc` taktikleri Kısım 3.5'te, `simp`, `linarith` ve `omega` gibi arama yapan taktikler Bölüm 7'dedir. Terimleri kısa değildir, ama fikir aynıdır: bir taktik boşluklarla bir terim yazar ve boşluklar yeni hedeflerdir.

::: check chk:tac-basic
1. `h : p → q → r` iken ve amaç `r` iken `apply h` sonrasında hangi hedefler kalır?
2. Amaç `∃ n : ℕ, n + 2 = 5` iken `use 3` ne bırakır?
3. `h : (p ∧ q) ∨ r` önermesini iki duruma ayıran bir `obtain` örüntüsü yazın.
:::
