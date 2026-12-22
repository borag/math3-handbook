---
title: Lean'de kofinalite
source: content/F3-set-theory/08-cofinality-konig/07-cof-lean.md
source_hash: "5968a6d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib, bir ordinalin kofinalitesini, düzenli ve güçlü limit kardinalleri tanımlar ve König teoremini ve sonuçlarını ispatlar. Bu kısım, bölümün sonuçlarını Mathlib'de ifade eder ve @cor:cof-continuum-not-aleph-omega sonucunu beş satırda ispatlayarak biter. Bütün listeler Lean 4 ve Mathlib ile kontrol edildi.

## Bir ordinalin kofinalitesi

```lean
open Cardinal Ordinal

example : Ordinal.cof 0 = 0 := cof_zero
example (α : Ordinal) : (α + 1).cof = 1 := cof_add_one α
example : Ordinal.cof ω = ℵ₀ := cof_omega0
example (α : Ordinal) : α.cof ≤ α.card := cof_le_card α

theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

Mathlib'de `Ordinal.cof α` bir ordinal değil, bir kardinaldir: `α`'nın kofinal alt kümelerinin büyüklüklerinin en küçüğüdür. Bu, @prop:cof-cof-cof gereğince @def:cof-cofinality ile aynı şeydir. Dört örnek, $0$'ın, bir ardılın ve $\omega$'nın kofinalitesini ve $\operatorname{cf} \alpha \le |\alpha|$ sınırını verir. Teoremde `ord_aleph`, `(ℵ_ ω).ord` ifadesini $\omega_\omega$ başlangıç ordinaline çevirir ve `cof_omega`, bir limit $\alpha$ için $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ olduğunu söyler. Bu, @prop:cof-aleph-omega önermesidir.

## Düzenli kardinaller

```lean
open Cardinal

example : Cardinal.IsRegular ℵ₀ := isRegular_aleph0
example : (ℵ_ 1).IsRegular := isRegular_aleph_one
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : (Order.succ κ).IsRegular :=
  isRegular_succ h
```

`Cardinal.IsRegular κ`, @def:cof-regular içindeki gibi, $\kappa$'nın sonsuz olduğunu ve $\kappa \le \operatorname{cf} \kappa$ olduğunu söyler. Üçüncü örnek @thm:cof-successor-regular teoremidir: `Order.succ κ`, $\kappa$'nın üstündeki en küçük kardinaldir, yani ardıl kardinal $\kappa^+$'dır.

## König teoremi

```lean
open Cardinal

example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ :=
  sum_lt_prod κ μ h

example (κ : Cardinal) : κ < 2 ^ κ := cantor κ
```

İlk örnek @thm:cof-konig teoremidir. `Cardinal.sum` ve `Cardinal.prod`, bir kardinal ailesinin toplamı ve çarpımıdır (@def:crd-family-sum). İkincisi, @prop:cof-cantor-special önermesinin König teoreminden türettiği Cantor teoremidir.

## Sonuçlar

```lean
open Cardinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < κ ^ κ.ord.cof :=
  lt_power_cof_ord h

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

İlk örnek @thm:cof-power-cof teoremidir. `cof` ordinaller üzerinde tanımlı olduğu için Mathlib, `κ.ord` başlangıç ordinalinin kofinalitesini alır. İkincisi, $2^\kappa$ için @cor:cof-cof-power sonucudur: $2^\kappa$'nın kofinalitesi $\kappa$'dan büyüktür.

## Süreklilik alef omega değildir

```lean
open Cardinal

theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key
```

Bu, @cor:cof-continuum-not-aleph-omega sonucudur ve ispat Kısım 8.4'teki ispattır. $2^{\aleph_0} = \aleph_\omega$ olduğunu varsayın. König teoreminin sonucu $\aleph_0 < \operatorname{cf} 2^{\aleph_0}$ verir. Yeniden yazma, sağ tarafı önce $\operatorname{cf} \aleph_\omega$ ifadesine, sonra da ilk listedeki `cof_aleph_omega` teoremi gereğince $\aleph_0$'a çevirir. Böylece $\aleph_0 < \aleph_0$ olur ve bu yanlıştır.
