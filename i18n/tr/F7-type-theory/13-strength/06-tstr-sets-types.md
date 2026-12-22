---
title: "Bağlantı: küme teorileri ve tip teorileri"
source: content/F7-type-theory/13-strength/06-tstr-sets-types.md
source_hash: "8c19f1f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, F3'teki küme teorisini tip teorisiyle karşılaştırır. Sonraki bölümler bu kısma bağlı değildir.

## Küme teorileri ve tip teorileri {#sec:tstr-link-f3 link=F3}

F3, [[zfc|ZFC]] aksiyomlarını yazdı ve kümülatif hiyerarşiyi kurdu: her kümeyi içeren $V_\alpha$ aşamaları (@def:cum-stage). [[inaccessible-cardinal|Erişilemez kardinal]] tanımını verdi (@def:cum-inaccessible) ve $\kappa$ erişilemez olduğunda $V_\kappa$'nin ZFC'nin bir modeli olduğunu gösterdi (@thm:cum-inaccessible-model). Dolayısıyla ZFC tutarlıysa, @thm:inc-second gereğince bir erişilemez kardinalin var olduğunu ispatlayamaz ve her erişilemez kardinal tutarlılık gücünü artırır.

Lean'in evrenleri, @sec:univ-sizes kısmında söylendiği gibi erişilemez kardinallerdeki aşamalara karşılık gelir, ama yalnızca kısmen. ZFC'de üyelik, herhangi iki küme arasında bir bağıntıdır ve $x \in y$ önermesi yanlış olabilir. Lean'de $a : A$, çekirdeğin denetlediği bir yargıdır ve her terimin tanımsal eşitlik farkıyla tek bir tipi vardır. Bir küme birçok kümenin elemanı olabilir, ama `Nat` tipinin bir terimi `Int` tipinin bir terimi değildir ve onu bir zorlama eşlemelidir. ZFC'nin hiyerarşisi, tanımı gereği kümülatiftir, çünkü $\alpha < \beta$ için $V_\alpha \subseteq V_\beta$ olur. Lean'de `Type u`, `Type (u + 1)` tipinin bir alt tipi değildir ve bir tipi yukarı taşıyan şey `ULift`'tir.

Werner'in teoremlerine, onun öngördüğü Teorem 20'ye ve @sec:tstr-strength kısmındaki Carneiro'nun iddiasına göre iki temel iç içe geçer: her $\mathsf{ZFC}_n$ bir $\mathrm{CIC}_m$'nin altındadır ve her $\mathrm{CIC}_m$ bir $\mathsf{ZFC}_n$'nin altındadır. Bu yüzden hiçbir hiyerarşi, bütün olarak alındığında öbüründen güçlü değildir ve seçim çoğunlukla işin biçimiyle ilgilidir.

Küme teorisi, kümeler evreninin incelenmesine uygundur: büyük kardinaller, zorlama yöntemi ve F3'ün bağımsızlık sonuçları. Tip teorisi, bir makinenin denetlediği ispatlara uygundur. Mathlib ikisini de kullanır: tip teorisinde yazılmıştır ve `ZFSet`, tip teorisinin içinde küme teorisinin bir modelini verir.

::: check chk:tstr-link-f3
1. Lean evrenlerinin hiyerarşisi neden F3'teki anlamda kümülatif değildir?
2. ZFC'deki bir ispat bir erişilemez kardinal kullanıyor. Bu ispat Lean'de yeni bir aksiyom olmadan yazılabilir mi?
:::
