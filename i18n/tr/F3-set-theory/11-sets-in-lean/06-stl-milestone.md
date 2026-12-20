---
title: Lean'de kilometre taşı
source: content/F3-set-theory/11-sets-in-lean/06-stl-milestone.md
source_hash: "232cb559"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin kilometre taşı, $2^{\aleph_0} \ne \aleph_\omega$ olduğunu söyleyen teoremdir (@cor:cof-continuum-not-aleph-omega). Teorem, önceki bölümlerin iki sonucuna dayanır: sonsuz $\kappa$ için $\kappa \cdot \kappa = \kappa$ (@thm:crd-hessenberg) ve König teoremi (@thm:cof-konig). Mathlib üçünü de ispatlar.

::: theorem thm:stl-milestone (Mathlib'de kilometre taşı)
Mathlib şu üç teoremi ispatlar.

1. Her sonsuz $\kappa$ kardinali için $\kappa \cdot \kappa = \kappa$.
2. Her $i \in I$ için $\kappa_i < \mu_i$ ise $\sum_{i \in I} \kappa_i < \prod_{i \in I} \mu_i$.
3. $2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
Bu kısmın listeleri ispatları verir: ilk ikisi Mathlib'in `Cardinal.mul_eq_self` ve `Cardinal.sum_lt_prod` teoremleridir, üçüncüsü ise aşağıdaki `continuum_ne_aleph_omega` teoremidir.
:::

::: lean thm:stl-milestone
:::

## Bir kardinalin kendisiyle çarpımı

```lean
open Cardinal Ordinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
example (a b : Cardinal) (ha : ℵ₀ ≤ a) : a + b = max a b := add_eq_max ha
```

İlk örnek, @thm:stl-milestone teoreminin madde 1'idir. Mathlib bunu, Bölüm 6'da yapıldığı gibi, ikililer üzerinde bir iyi sıralama ile ispatlar. Diğer iki örnek ise o bölümün sonucudur (@prop:crd-max).

## König teoremi

```lean
example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ := sum_lt_prod κ μ h
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

İlk örnek, @thm:stl-milestone teoreminin madde 2'sidir. İkincisi, 2'nin kuvvetleri için bu teoremin sonucudur (@cor:cof-cof-power): $2^\kappa$ sayısının kofinalitesi $\kappa$'dan büyüktür. `cof` ordinaller üzerinde tanımlı olduğu için Mathlib, `(2 ^ κ).ord` başlangıç ordinalinin kofinalitesini alır.

## Alef omeganın kofinalitesi

```lean
theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

Bu, @prop:cof-aleph-omega önermesidir. İspat üç kez yeniden yazar. Önce `ord_aleph`, $\aleph_\omega$ sayısının başlangıç ordinalini $\omega_\omega$ yapar. Sonra `cof_omega`, bir limit $\alpha$ için $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ olduğunu söyler. `isSuccLimit_omega0` ise $\omega$ sayısının bir limit olduğunu söyler. Son olarak `cof_omega0`, $\operatorname{cf} \omega = \aleph_0$ olduğunu söyler.

## Süreklilik alef omega değildir

```lean
theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key

#print axioms continuum_ne_aleph_omega
```

Bu, @thm:stl-milestone teoreminin madde 3'üdür ve @fig:stl-milestone-proof içindeki resim ispatın adımlarını gösterir. İspat, Bölüm 8'deki ispatın satır satır aynısıdır.

::: figure fig:stl-milestone-proof {fig=f3-stl-milestone-proof width=0.75}
$2^{\aleph_0} \ne \aleph_\omega$ sonucunu ispatlayan Mathlib lemmalarının zinciri. Her ok ispatın bir adımıdır ve o adımı veren lemma ya da varsayımla etiketlenmiştir. Son adım bir çelişkiye ulaşır.
:::

1. `intro h`, $2^{\aleph_0} = \aleph_\omega$ eşitliğini `h` adıyla varsayar ve hedefi `False` olarak bırakır.
2. `have key` satırı, König teoreminin sonucunu $\kappa = \aleph_0$ için uygular. Bu, $\aleph_0 < \operatorname{cf}(2^{\aleph_0})$ eşitsizliğini verir. `le_rfl` argümanı $\aleph_0 \le \aleph_0$ eşitsizliğini, `one_lt_two` ise $1 < 2$ eşitsizliğini ispatlar.
3. `h` ile yeniden yazmak $2^{\aleph_0}$ yerine $\aleph_\omega$ koyar, `cof_aleph_omega` ile yeniden yazmak da $\operatorname{cf}(\aleph_\omega)$ yerine $\aleph_0$ koyar. Şimdi `key`, $\aleph_0 < \aleph_0$ der.
4. `lt_irrefl`, hiçbir kardinalin kendisinden küçük olmadığını söyler ve hedefi kapatır.

Son satır, ispatın hangi aksiyomları kullandığını sorar. Lean `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını listeler. İspat, Bölüm 8'deki ispatın König teoremi aracılığıyla yaptığı gibi, seçimi kullanır.

::: check chk:stl-milestone
1. `continuum_ne_aleph_omega` içinde `intro h` satırından sonra hedef nedir?
2. $\aleph_\omega$ yerine $\aleph_{\omega_1}$ koysaydınız ispatın hangi lemması değişirdi ve ispat onun yerine neye ihtiyaç duyardı?
3. `cof_aleph_omega` ispatı, $\omega$ sayısının bir limit olduğu bilgisine neden ihtiyaç duyar?
:::
