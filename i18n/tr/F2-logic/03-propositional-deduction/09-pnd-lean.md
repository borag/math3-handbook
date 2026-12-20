---
title: Lean'de doğal çıkarım
source: content/F2-logic/03-propositional-deduction/09-pnd-lean.md
source_hash: "f6b545a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kurallar Lean terimleri olarak {#sec:pnd-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona bağlı değildir. Lean'de bir önerme bir tiptir ve onun ispatı o tipten bir terimdir ([[propositions-as-types]], @def:typ-propositions-as-types). Doğal çıkarımın her kuralı bir terim kurmanın bir yolu olur ve bir türetim bir terim ispatına dönüşür (@def:tac-term-proof). Tablo, @fig:pnd-rule-chart içindeki kuralları, `hp : p`, `hq : q` ve benzeri hipotezler için Lean biçimleriyle verir.

| Kural | Lean terimi |
| --- | --- |
| ${\wedge}\mathrm{I}$ | `And.intro hp hq` |
| ${\wedge}\mathrm{E}$ | `h : p ∧ q` için `h.left`, `h.right` |
| ${\to}\mathrm{I}$ | `fun hp => ...`, varsayımın bir fonksiyonu |
| ${\to}\mathrm{E}$ | `h : p → q` için `h hp`, fonksiyonun uygulanması |
| ${\vee}\mathrm{I}$ | `Or.inl hp`, `Or.inr hq` |
| ${\vee}\mathrm{E}$ | `f : p → r`, `g : q → r` için `Or.elim h f g` |
| ${\bot}\mathrm{E}$ | `h : False` için `False.elim h` ya da `absurd hp hnp` |
| RAA | `h : ¬p → False` için `Classical.byContradiction h` |

${\to}\mathrm{I}$ kuralı bir fonksiyondur: `fun hp => t`, `p` önermesinin bir `hp` ispatını alır ve `q` önermesinin `t` ispatını döndürür. `hp` adı etiketin rolünü oynar ve varsayım `fun` ifadesinin bittiği yerde kapatılır. Lean'de `¬p`, @sec:pnd-or-negation kısmındaki gibi `p → False` demektir. ${\vee}\mathrm{E}$ kuralı iki durumu iki fonksiyon olarak alır ve her fonksiyon kendi varsayımını kapatır.

İşte @fig:pnd-opening içindeki türetimin bir terim olarak yazılışı. `h3`, `h2` ve `h1` adları şekildeki etiketlerle eşleşir:

```lean
theorem contra (p q : Prop) : (p → q) → (¬q → ¬p) :=
  fun h3 h2 h1 => h2 (h3 h1)
```

Terimi içeriden okuyun. `h3 h1`, $p \to q$ ve $p$ önermelerinden ${\to}\mathrm{E}$ uygulamasıdır, yani $q$'nun bir ispatıdır. `h2 (h3 h1)`, $\neg q$ ve $q$ önermelerinden ${\to}\mathrm{E}$ uygulamasıdır, yani `False` önermesinin bir ispatıdır. Üç `fun`, ${\to}\mathrm{I}$ kuralının üç adımıdır. `#print axioms contra` komutu, ispatın hiçbir aksiyoma dayanmadığını bildirir: ispat sezgicidir.

F1'in taktikleri (@def:tactic) aynı terimi adım adım kurar. `intro` taktiği, aşağıdan yukarıya okunan ${\to}\mathrm{I}$ kuralıdır ve `exact` terimin geri kalanını verir:

```lean
example (p q : Prop) : (p → q) → (¬q → ¬p) := by
  intro h3 h2 h1
  exact h2 (h3 h1)
```

@fig:pnd-raa içindeki sağ ağaç aksiyomsuz bir terimdir. Peirce yasası ise `Classical.choice` aksiyomuna dayanan `Classical.byContradiction` terimini gerektirir:

```lean
example (p : Prop) : ¬¬(p ∨ ¬p) :=
  fun h1 => h1 (Or.inr fun h2 => h1 (Or.inl h2))

example (p q : Prop) : ((p → q) → p) → p :=
  fun h1 => Classical.byContradiction fun h2 => h2 (h1 fun h3 => absurd h3 h2)
```

İkinci terimde `h2 : ¬p`, RAA kuralının kapattığı varsayımdır ve `fun h3 => absurd h3 h2`, @prop:pnd-peirce ispatındaki gibi ${\bot}\mathrm{E}$ ile bu varsayımdan $p \to q$ türetimidir. Türetimlerle terimlerin bu eşleşmesi, W. A. Howard'ın [@howard1980] tip olarak önermeler eşlemesidir. Terim, teoremin ispat terimidir (@def:tac-proof-term) ve Lean'in denetleyicisi @alg:pnd-check algoritmasının rolünü oynar.
