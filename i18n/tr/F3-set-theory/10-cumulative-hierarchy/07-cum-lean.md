---
title: Lean'de hiyerarşi
source: content/F3-set-theory/10-cumulative-hierarchy/07-cum-lean.md
source_hash: "5355c322"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib, kümülatif hiyerarşiyi ZFC'nin `ZFSet` modeli içinde kurar. Bu modeli Bölüm 11 anlatır. $V_\alpha$ aşaması `ZFSet.vonNeumann α` ile gösterilir, gösterimi `V_ α` biçimindedir. Bir kümenin rankı `ZFSet.rank` ile verilir. Bütün kod parçaları Lean 4 ve Mathlib ile kontrol edildi.

## Aşamalar

```lean
example : V_ 0 = ∅ := ZFSet.vonNeumann_zero

example (o : Ordinal) : V_ (o + 1) = ZFSet.powerset (V_ o) := ZFSet.vonNeumann_add_one o

example (o : Ordinal) (h : IsSuccPrelimit o) : V_ o = ⋃ a : Set.Iio o, V_ a.1 :=
  ZFSet.vonNeumann_of_isSuccPrelimit h

example (o : Ordinal) : (V_ o).IsTransitive := ZFSet.isTransitive_vonNeumann o

example (a b : Ordinal) (h : a ≤ b) : V_ a ⊆ V_ b := ZFSet.vonNeumann_subset_of_le h
```

İlk üç örnek, @eq:cum-stages ile verilen üç durumdur. Mathlib limit durumunu, $0$ dâhil, `IsSuccPrelimit o` koşulunu sağlayan her `o` için ifade eder. Son iki örnek, @prop:cum-stage-transitive önermesinin madde 1 ve 2'sidir.

## Rank

```lean
example (x : ZFSet) (o : Ordinal) : x ⊆ V_ o ↔ ZFSet.rank x ≤ o := ZFSet.subset_vonNeumann

example (x : ZFSet) (o : Ordinal) : x ∈ V_ o ↔ ZFSet.rank x < o := ZFSet.mem_vonNeumann

example (x : ZFSet) : ∃ o, x ∈ V_ o := ZFSet.exists_mem_vonNeumann x

example (x : ZFSet) : ZFSet.rank (ZFSet.powerset x) = succ (ZFSet.rank x) := ZFSet.rank_powerset x

example (x y : ZFSet) (h : y ∈ x) : ZFSet.rank y < ZFSet.rank x := ZFSet.rank_lt_of_mem h
```

Mathlib `ZFSet.rank` kavramını, @prop:cum-rank-properties önermesinin madde 3'ündeki gibi, ∈-özyinelemesiyle tanımlar. O hâlde ilk örnek, @def:cum-rank ile verdiğimiz tanımın aynı rankı verdiğini söyler. İkinci örnek @prop:cum-rank-properties önermesinin madde 1'idir, üçüncü örnek @thm:cum-foundation-hierarchy teoremidir. Dördüncü örnek @exr:cum-rank-powerset alıştırmasıdır.

## Temel aksiyomu ve ∈-tümevarımı

```lean
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h

example (p : ZFSet → Prop) (h : ∀ x, (∀ y ∈ x, p y) → p x) (x : ZFSet) : p x :=
  ZFSet.inductionOn x h

example (x : ZFSet) : x ∉ x := fun h => lt_irrefl _ (ZFSet.rank_lt_of_mem h)
```

`ZFSet.regularity`, temel aksiyomu olup `ZFSet` modeli hakkında bir teoremdir. `ZFSet.inductionOn`, bir `p` yüklemi için @thm:cum-epsilon-induction teoremidir. Sonuncusu @ex:cum-no-cycles örneğidir ve rank ile tek satırda ispatlanır.

## Erişilemez kardinaller

```lean
example (κ : Cardinal) : κ.IsInaccessible ↔ ℵ₀ < κ ∧ κ.IsRegular ∧ κ.IsStrongLimit :=
  Cardinal.isInaccessible_def

example (κ : Cardinal) (h : κ.IsInaccessible) (μ : Cardinal) (hμ : μ < κ) : 2 ^ μ < κ :=
  h.isStrongLimit.isStrongPrelimit hμ

example (κ : Cardinal.{0}) (h : κ.IsInaccessible) : ZFSet.card (V_ κ.ord) = κ := by
  rw [ZFSet.card_vonNeumann, h.preBeth_ord]

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

İlk örnek @def:cum-inaccessible tanımıdır. Üçüncü örnek, Kısım 10.5'teki gibi $|V_\kappa| = \kappa$ eşitliğini hesaplar. `κ.ord`, $\kappa$ kardinalinin başlangıç ordinalidir. Son örnek Lean'in bir özelliğini gösterir. `Cardinal.univ.{0, 1}` kardinali, `Type 0` evrenindeki bütün kardinallerin tipinin büyüklüğüdür. Bu kardinal bir sonraki evrende yaşar ve orada erişilemezdir. Böylece Lean'in evrenleri, Kısım 10.5'teki erişilemez kardinallerin yerini tutar. Bölüm 11 bu noktaya geri döner.

Yansıma ilkesi her formül için bir teorem içeren bir şemadır ve Mathlib onu ifade etmez. Bir ifade için formüllerin bir tipi ve `V_ o` içinde doğruluğun bir tanımı gerekir. F2 bunları birinci mertebeden mantık için verir.
