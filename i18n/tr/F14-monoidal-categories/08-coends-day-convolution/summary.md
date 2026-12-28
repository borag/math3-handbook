---
title: Özet
source: content/F14-monoidal-categories/08-coends-day-convolution/summary.md
source_hash: "3cbc68a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir uç, çarpımların bir eşitleyicisidir (@prop:cody-existence). Bir hom-funktörü, birinci yerindeki bir koucu bir uca dönüştürür (@prop:cody-hom) ve iki uç ya da iki kouç yer değiştirebilir (@thm:cody-fubini).
- Bir koucun altındaki bir hom-funktörü kaldırılabilir: $\int^x \mathcal{C}(x, a) \times F(x) \cong F(a)$ (@thm:cody-co-yoneda). Bu kuralla sol Kan genişlemesi bir kouçtur (@prop:cody-kan).
- Bir ön demet ile bir funktörün tensör çarpımı $w f \otimes x = w \otimes f x$ kuralına uyar (@def:cody-tensor). Bir hom-funktörünün sol eşleniğidir (@prop:cody-tensor-hom). $\operatorname{Hom}_K(V, V)$'nin koucu, evrensel dönüşümü iz olmak üzere, $K$'dir (@prop:cody-trace).
- Profunktörlerin bileşkesi, ortadaki kategori üzerinden bir kouçla alınır (@def:cody-profunctor, @prop:cody-composition). Bir funktör, profunktörlerin bir eşlenik çiftini verir (@prop:cody-representable).
- Karoubi zarfı her idempotent için bir görüntü ekler ve bu özellikle evrenseldir (@thm:cody-karoubi). Küçük bir kategorinin bütün idempotentleri ancak ve ancak $\mathsf{1}$'den bir profunktör olarak sağ eşleniği olan her ön demet temsil edilebilir ise parçalanır (@prop:cody-cauchy).
- Day evrişimi, küçük bir monoidal kategori üzerindeki funktörleri bir kapalı monoidal kategori yapar (@thm:cody-day). Monoidleri gevşek monoidal funktörlerdir (@thm:cody-day-monoids). Türler için bir kümeyi iki parçaya ayırır (@prop:cody-species).
- Bir $\mathcal{A} \to \mathcal{E}$ monoidal funktörü, genişlemenin kolimitleri koruması istenirse, $\mathcal{A}$ üzerindeki ön demetlere izomorfizma farkıyla tek bir yolla genişler (@thm:cody-day-universal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\int_c T(c, c)$, $\int^c T(c, c)$ | $T$'nin ucu ve koucu | @sec:cody-ends |
| $S \cdot E$ | $S$ kümesinin her elemanı için bir tane olmak üzere $E$'nin kopyalarının koçarpımı | @sec:cody-co-yoneda |
| $W \otimes_{\mathcal{C}} F$ | bir $W$ ön demeti ile bir $F$ funktörünün tensör çarpımı | @sec:cody-tensor |
| $Q \circ P$ | iki profunktörün bileşkesi | @sec:cody-profunctors |
| $H_{\mathcal{A}}$ | $\mathcal{A}$'nın birim profunktörü, yani hom-funktörü | @sec:cody-profunctors |
| $F_*$ | bir $F$ funktörünün $(b, a) \mapsto \mathcal{B}(b, F(a))$ profunktörü | @sec:cody-profunctors |
| $F^*$ | bir $F$ funktörünün $(a, b) \mapsto \mathcal{B}(F(a), b)$ profunktörü | @sec:cody-profunctors |
| $\operatorname{Kar}(\mathcal{C})$ | $\mathcal{C}$'nin Karoubi zarfı | @sec:cody-karoubi |
| $\mathcal{C}^{\oplus}$ | $\mathcal{C}$'nin nesnelerinin sonlu dizilerinin, morfizmaları matrisler olan kategorisi | @sec:cody-karoubi |
| $F * G$ | $F$ ile $G$'nin Day evrişimi | @sec:cody-day |
| $x * y$ | $F * G$'nin $x \in F(a)$ ve $y \in G(b)$'ye karşılık gelen üreteci | @sec:cody-day |
| $J$ | Day evrişiminin $\mathcal{A}(I, -)$ birimi | @sec:cody-day |
| $\widehat{F}$ | bir $F$ monoidal funktörünün ön demetlere genişlemesi | @sec:cody-universal |
