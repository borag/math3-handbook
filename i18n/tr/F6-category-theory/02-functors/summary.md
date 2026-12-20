---
title: Özet
source: content/F6-category-theory/02-functors/summary.md
source_hash: "882aa735"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü nesneleri nesnelere, morfizmaları morfizmalara gönderir ve kaynakları, hedefleri, birim morfizmaları ve bileşkeleri korur (@def:fnt-functor). Unutkan funktörler, serbest funktörler, değişmelileştirme, yol bileşenleri $\pi_0$, kuvvet kümesi ve monoton dönüşümler birer funktördür. Bir funktör izomorfizmaları izomorfizmalara gönderir (@prop:fnt-preserves-iso). Bu, iki nesnenin izomorf olmadığını göstermek için bir testtir.
- Kontravaryant bir funktör okları ters çevirir; $\mathcal{C}^{\mathrm{op}}$ kategorisinden çıkan bir funktördür (@def:fnt-contravariant). $T'$ dual dönüşümüyle birlikte dual uzay $V^{*}$, alt kümelerin ters görüntüsü, bir uzayın açık kümeleri ve $C(X, \mathbb{R})$ halkası kontravaryanttır. Her nesne bir kovaryant ve bir kontravaryant hom-funktörü verir (@def:fnt-hom-functors).
- Bir funktör her hom-kümesinde bire bir ise sadık, her hom-kümesinde örten ise tam, ikisi birden ise tam sadık olur (@def:fnt-full-faithful). Somut bir kategorinin $\mathsf{Set}$ kategorisine giden sadık bir funktörü vardır (@def:fnt-concrete). $\mathrm{Mat}_K \to \mathsf{Vect}_K$ funktörü tam sadıktır (@prop:fnt-mat-vect).
- Bir $\mathsf{B}G \to \mathsf{Set}$ funktörü, $G$ grubunun bir küme üzerindeki etkisidir (@prop:fnt-actions). $\mathsf{Vect}_K$ kategorisine giden bir funktör ise bir temsildir. Küçük bir kategoriden çıkan bir funktör, o biçimde bir diyagramdır (@ex:fnt-diagrams).
- Bir $\alpha \colon F \Rightarrow G$ doğal dönüşümü, kareleri değişmeli olan $\alpha_X \colon F(X) \to G(X)$ morfizmaları ailesidir (@def:fnt-natural). $G \to G/G'$ bölüm dönüşümleri, $V \to V^{**}$ dönüşümleri (@thm:fnt-double-dual) ve determinant (@prop:fnt-determinant) doğaldır. $\mathbb{Q}$ üzerinde, $V \to V^{*}$ izomorfizmalarından oluşan hiçbir aile doğal değildir (@thm:fnt-no-natural-dual).
- Bir doğal dönüşüm, ancak ve ancak her bileşeni bir izomorfizma ise bir doğal izomorfizmadır (@thm:fnt-componentwise-iso).
- Küçük bir $\mathcal{C}$ kategorisinden $\mathcal{D}$ kategorisine giden funktörler ve doğal dönüşümler, yerel olarak küçük bir $\mathcal{D}$ için $[\mathcal{C}, \mathcal{D}]$ funktör kategorisini oluşturur (@def:fnt-functor-category). $G$-kümeleri $[\mathsf{B}G, \mathsf{Set}]$ kategorisidir.
- Doğal dönüşümlerin yatay olarak da bileşkesi alınır, $\beta \ast \alpha$ (@def:fnt-horizontal), ve iki bileşke değiş tokuş kuralını sağlar (@thm:fnt-interchange).
- Küçük kategoriler ve funktörler $\mathsf{Cat}$ kategorisini oluşturur. İki değişkenli bir funktör, bir çarpım kategorisi üzerinde tanımlı bir funktördür ve kısmi funktörleri değişmeli olduğunda onlar tarafından belirlenir (@thm:fnt-bifunctor). Hom-kümeleri bir $\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$ funktörü oluşturur (@ex:fnt-hom-bifunctor).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi_0(X)$ | bir X uzayının yol bileşenlerinin kümesi, pi_0(X) biçiminde | @sec:fnt-functors |
| $\mathcal{P}(X)$ | bir kümenin kuvvet kümesi, alt kümelerinin kümesi | @sec:fnt-functors |
| $V^{*}$ | bir vektör uzayının dual uzayı | @sec:fnt-contravariant |
| $T'$ | bir doğrusal dönüşümün dual dönüşümü | @sec:fnt-contravariant |
| $C(X, \mathbb{R})$ | bir X uzayı üzerindeki sürekli gerçek fonksiyonların halkası, C(X, R) biçiminde | @sec:fnt-contravariant |
| $F \Rightarrow G$ | bir F funktöründen bir G funktörüne doğal dönüşüm, F => G biçiminde | @sec:fnt-natural |
| $[\mathcal{C}, \mathcal{D}]$ | C ve D kategorilerinin funktör kategorisi, nesneleri C'den D'ye giden funktörler olan kategori | @sec:fnt-functor-categories |
| $\beta \ast \alpha$ | iki doğal dönüşümün yatay bileşkesi | @sec:fnt-functor-categories |
| $\mathsf{Cat}$ | küçük kategorilerin ve funktörlerin kategorisi | @sec:fnt-cat |
