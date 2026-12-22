---
title: "Univalence ve Lean"
source: content/F7-type-theory/11-identity-types/07-idty-lean.md
source_hash: "e4db8c0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 11.6, `Bool` tipinden kendisine giden iki denkliği saymıştı. Mathlib'li Lean'de bu sayım bir teoremdir. `notEquiv`, iki fonksiyonu da `not` olan denklik olsun.

::: proposition prop:idty-bool-equivs (Bool tipinin denklikleri)
`Bool ≃ Bool` tipinin tam olarak iki elemanı vardır: `Equiv.refl Bool` ve `notEquiv`. Bu ikisi birbirinden farklıdır.
:::

::: proof
İki denklik, fonksiyonları her noktada aynı değeri verdiğinde eşittir. Bu, `Equiv.ext` ile gösterilir. Bir `e` denkliği birebir olduğundan `e true` ile `e false` farklıdır. Bu iki değerin dört durumundan geriye ikisi kalır. `e true = true` ve `e false = false` ise `e`, her iki noktada birim fonksiyonla aynı değeri verir. `e true = false` ve `e false = true` ise `e`, `not` ile aynı değeri verir. Bu ikisi `true` noktasında farklı değerler aldığından birbirinden farklıdır. ∎
:::

::: lean prop:idty-bool-equivs
:::

Mathlib'li Lean 4.36.0 bu ispatı denetler:

```lean
def notEquiv : Bool ≃ Bool := ⟨not, not, Bool.not_not, Bool.not_not⟩

theorem refl_ne_not : Equiv.refl Bool ≠ notEquiv := fun h =>
  Bool.noConfusion (congrArg (fun e : Bool ≃ Bool => e true) h)

theorem bool_equivs (e : Bool ≃ Bool) : e = Equiv.refl Bool ∨ e = notEquiv := by
  cases ht : e true <;> cases hf : e false
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
  · exact Or.inr (Equiv.ext fun b => by cases b <;> simp [notEquiv, ht, hf])
  · exact Or.inl (Equiv.ext fun b => by cases b <;> simp [ht, hf])
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
```

Mathlib sayıyı da hesaplar: `Fintype.card (Bool ≃ Bool) = 2` eşitliği `rfl` ile sağlanır. Univalence ile bu iki denklik, $\mathrm{Bool}$'dan kendisine giden iki yol verir: $\mathrm{ua}(\mathrm{id})$ ve $\mathrm{ua}(\mathrm{not})$. Bu yollar birbirinden farklıdır, çünkü $\mathrm{idtoeqv}$ onları farklı denkliklere gönderir. @fig:idty-bool bunları çizer.

::: figure fig:idty-bool {fig=f7-idty-bool width=1.0}
$\mathrm{Bool}$ tipinin iki denkliği ve bunların verdiği iki ilmek. Solda birim fonksiyon ve değilleme, $\{\mathrm{false}, \mathrm{true}\}$ kümesinin iki kopyası arasında oklar olarak. Sağda $\mathrm{Bool}$ çevresindeki evren: $\mathrm{refl}$ olan $\mathrm{ua}(\mathrm{id})$ ilmeği ve $\mathrm{ua}(\mathrm{not})$ ilmeği.
:::

Lean'de `Bool = Bool` bir önermedir, bu yüzden iki farklı ispatı olamaz. Lean'de `Equiv.cast : α = β → α ≃ β` vardır. Bu, $\mathrm{idtoeqv}$ dönüşümüdür ve `Equiv.cast rfl`, tanım gereği `Equiv.refl`'dir. Bu nedenle `Equiv.cast` dönüşümünün `Bool` üzerindeki bir tersi Lean ile çelişir.

::: theorem thm:idty-not-lean (Univalence, Lean ile tutarsızdır)
`ua : (Bool ≃ Bool) → Bool = Bool` fonksiyonu her `e` için `Equiv.cast (ua e) = e` eşitliğini sağlasın. O zaman `False` elde edilir.
:::

::: proof
İspat ilgisizliği gereğince `ua notEquiv` ile `rfl`, `Bool = Bool` önermesinin aynı ispatıdır (@prop:idty-lean-uip). Bu yüzden hipotez `notEquiv` noktasında `Equiv.cast rfl = notEquiv` der. Bu da `Equiv.refl Bool = notEquiv` demektir ve @prop:idty-bool-equivs ile çelişir. Lean'de:

```lean
theorem not_univalence_bool (ua : (Bool ≃ Bool) → Bool = Bool)
    (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  refl_ne_not ((proof_irrel (ua notEquiv) rfl ▸ h notEquiv : Equiv.cast rfl = notEquiv))
```

∎
:::

::: lean thm:idty-not-lean
:::

Teorem, univalence'ın yalnızca `Bool` üzerinde $\mathrm{idtoeqv}$'yi örten yapan yarısına ihtiyaç duyar. `#print axioms not_univalence_bool` komutu `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını listeler. Bunlar, Lean'in, Bölüm 12'de incelenen üç aksiyomudur. İspatın argümanı bunların hiçbirini kullanmaz: işi gören adım, çekirdeğin bir kuralı olan ispat ilgisizliğidir. @fig:idty-lean, `Eq`'in nerede durduğunu gösterir.

::: figure fig:idty-lean {fig=f7-idty-lean width=1.0}
Lean'in `Eq` tipinin yeri. `Prop` evreni her terim çifti için `a = b` önermesini tutar. Bu önermelerin terimleri içeriksiz ispatlardır, bu yüzden `Eq` tanım gereği UIP ve K aksiyomunu sağlar. Onun üstünde `Type u` evrenleri, çok sayıda terimi olan `α ≃ β` tipini tutar. Univalence, `Prop` içindeki `Bool = Bool` ile `Type` içindeki `Bool ≃ Bool` tiplerini birleştirirdi ve iki büyüklük birbirinden farklıdır.
:::

Böylece Lean ile homotopi tip teorisi, Kısım 11.4'teki ilk seçimde ayrılır. Lean, `Eq` tipini `Prop` içine koyar ve UIP'yi, bölüm tiplerinden fonksiyon genişlemesini ve daha basit bir çekirdeği kazanır. Homotopi tip teorisi yolları korur ve univalence'ı kazanır. Mathlib, univalence'ın verdiklerinin bir kısmına başka araçlarla ulaşır. Bir tip hakkındaki bir ifade, veri olarak `Equiv` kullanılarak denk bir tipe elle taşınır. Mathlib'de bir yapıyı bir denklik boyunca taşıyan fonksiyonlar vardır. Örneğin `Equiv.group`, `β` üzerindeki bir grup yapısından ve `α ≃ β` denkliğinden `α` için bir grup yapısı verir. Univalence, bütün bu aktarımları yol boyunca taşıma ile verirdi.

::: check chk:idty-lean
1. @thm:idty-not-lean ispatı, `ua (Equiv.refl Bool)` hakkındaki bir hipotez için neden başarısız olur?
2. `Fintype.card (Bool ≃ Bool) = 2` eşitliği univalence ile tutarlı mıdır?
:::
