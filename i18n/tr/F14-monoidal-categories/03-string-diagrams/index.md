---
title: İp diyagramları ve neden doğru oldukları
source: content/F14-monoidal-categories/03-string-diagrams/index.md
source_hash: "d938fa30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $f \colon A \to A'$ morfizmasını, üstünde bir $A$ ipi, altında bir $A'$ ipi olan bir kutu olarak çizin. İkinci bir $g \colon B \to B'$ kutusunu $f$'nin sağına koyun. @fig:strd-interchange bu ikilinin üç resmini gösteriyor.

::: figure fig:strd-interchange {fig=f14-strd-interchange width=0.95}
Yan yana iki kutu; resimler yukarıdan aşağıya okunur. Solda: $f$ daha yukarıdadır, dolayısıyla $f$ önce gelir. Ortada: $g$ önce gelir. Sağda: kutular aynı yüksekliktedir ve hiçbir sıra görünmez. Üç resmin üçü de $f \otimes g$'yi gösterir.
:::

Soldaki resim $(1_{A'} \otimes g) \circ (f \otimes 1_B)$ formülüdür, ortadaki ise $(f \otimes 1_{B'}) \circ (1_A \otimes g)$ formülüdür. Yer değiştirme yasası gereğince her ikisi de $f \otimes g$'ye eşittir. Uzun bir hesapta adımların birçoğu yalnızca parantezleri, birimleri ve parçaların sırasını değiştirir. Bir resim bunları göstermez, dolayısıyla bu adımlar ortadan kalkar.

Bir çizim bir ispat mıdır? Bu bölüm bir teoremle cevap verir. Bir resim, katmanlardan oluşan bir liste olarak kaydedilir ve böyle listeler üzerindeki bir tek hamle yer değiştirme yasasının yerini tutar. @sec:strd-value, kaynağın ve hedefin parantezleri bir kez seçildikten sonra her resmin tam olarak bir değeri olduğunu ve bu hamlenin genel olarak geçerli olan bütün eşitlikleri bulduğunu ispatlar. Bundan sonra bir resim zinciri bir ispattır ve cildin geri kalanı birçok ispatı bu yolla yazar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir resmi katmanlardan oluşan bir liste olarak yazmak ve bir formülün resmini çizmek;
- komşu iki katmanın yer değiştirip değiştiremeyeceğine sözcüklerle karar vermek;
- diyagramların, hamle farkıyla, kutuları üzerindeki serbest katı monoidal kategoriyi oluşturduğunu ispatlamak;
- bir resmin değerini, katı olmayan bir monoidal kategoride hesaplamak;
- eşitlikleri bir resim zinciriyle ispatlamak, örneğin bir eşlenikliğin monad yasalarını.

## Ön koşullar

F6'dan [[monoidal-category|monoidal kategorileri]] (@def:mcc-monoidal), katı [[monoidal-functor|monoidal funktörleri]] (@def:mcc-monoidal-functor) ve [[monoid-object|monoid nesnelerini]] (@def:mcc-monoid-object) bilmeniz gerekir. Bölüm 1'den skalerlere (@cor:mnct-scalars) ve onların iki etkisine (@prop:mnct-two-actions), Bölüm 2'den ise parantezli sözcüklere (@def:mlch-word) ve [[coherence-theorem|tutarlılık teoremine]] (@thm:mlch-coherence) ihtiyacınız var. @sec:strd-functors, [[adjunction|eşleniklikleri]] (@def:adj-adjunction) ve [[monad|monadları]] (@def:mnd-monad) kullanır.
