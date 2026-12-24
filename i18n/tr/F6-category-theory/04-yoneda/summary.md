---
title: Özet
source: content/F6-category-theory/04-yoneda/summary.md
source_hash: "273bbe9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Cayley teoremi, bir grubun sol çarpmalarıyla bilindiğini söyler. Bu çarpmalar, sağ çarpmalarla değişmeli olan birebir örten fonksiyonlardır (@thm:yon-cayley). Bir kısmi sıralı kümenin bir elemanı, aşağı kümesiyle bilinir (@prop:yon-down-sets). Yoneda lemması, aynı ifadenin her kategori için geçerli olan hâlidir.
- $\mathcal{C}$ üzerinde bir ön demet, bir $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ funktörüdür (@def:yon-presheaf) ve bir $\operatorname{Hom}(-, X)$ hom-funktörüne doğal olarak izomorf olduğunda temsil edilebilirdir (@def:yon-representable). Alt kümeler $\{0, 1\}$ ile (@prop:yon-power-set), açık kümeler Sierpiński uzayı ile (@prop:yon-sierpinski), değişmeli halkaların tersinir elemanları ise $\mathbb{Z}[x, x^{-1}]$ ile temsil edilir (@prop:yon-ring-units).
- Yoneda lemması: $\operatorname{Hom}(-, X) \Rightarrow F$ doğal dönüşümleri, $\alpha \mapsto \alpha_X(1_X)$ ile $F(X)$ kümesinin elemanlarına karşılık gelir. Tersi $x \mapsto (f \mapsto F(f)(x))$ fonksiyonudur ve bu birebir örten fonksiyon hem $X$'te hem $F$'de doğaldır (@thm:yon-lemma). Kovaryant biçim, $\mathcal{C} \to \mathsf{Set}$ funktörleri için geçerlidir (@cor:yon-covariant).
- $\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ Yoneda gömmesi tam sadıktır (@thm:yon-embedding). Bu yüzden ancak ve ancak $\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, Y)$ ise $X \cong Y$ olur (@cor:yon-iso) ve her küçük kategori, bir ön demetler kategorisinin tam bir alt kategorisine denktir.
- $F$'nin bir evrensel elemanı, $F$'nin her elemanının tek bir $f$ için $F(f)(a)$ biçiminde olduğu, $a \in F(A)$ olan bir $(A, a)$ ikilisidir (@def:yon-universal-element). Evrensel elemanlar temsillerdir (@prop:yon-universal). Serbest gruplar, polinom halkaları, kesirler cisimleri, bölüm halkaları, tensör çarpımları, çarpımlar ve bölüm uzayları evrensel elemanlardır (@ex:yon-universal). Aynı funktörün herhangi iki evrensel elemanı, tek bir izomorfizma ile izomorftur (@thm:yon-unique).
- $\operatorname{el}(F)$ elemanlar kategorisinin nesneleri, $x \in F(X)$ olan $(X, x)$ ikilileridir (@def:yon-elements). Bu kategorinin son nesneleri $F$'nin evrensel elemanlarıdır, dolayısıyla $F$, ancak ve ancak $\operatorname{el}(F)$'nin bir son nesnesi var ise temsil edilebilirdir (@thm:yon-elements). Bir grup etkisi için bu kategori, etki grupoididir.
- Sonlu bir kategori üzerinde `yoneda` paketi ön demetleri kontrol eder, doğal dönüşümleri bir arama ile listeler ve elemanlar kategorisini kurar. Paketin testleri, rastgele çizgeler üzerinde @thm:yon-lemma ve @thm:yon-elements sonuçlarını kontrol eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Nat}(F, G)$ | $F$ funktöründen $G$ funktörüne doğal dönüşümlerin kümesi | @sec:yon-representable |
| $\mathsf{y}$ | bir $\mathcal{C}$ kategorisinin, $\mathcal{C}$ üzerindeki ön demetlere Yoneda gömmesi | @sec:yon-embedding |
| $\mathord{\downarrow} x$ | bir kısmi sıralı kümenin $x$ elemanının aşağı kümesi, yani $y \le x$ olan $y$'lerin kümesi | @sec:yon-cayley |
| $\operatorname{el}(F)$ | bir $F$ ön demetinin elemanlar kategorisi | @sec:yon-elements |
