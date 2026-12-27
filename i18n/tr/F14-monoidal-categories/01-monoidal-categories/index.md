---
title: Vektör uzaylarından, kümelerden ve funktörlerden monoidal kategoriler
source: content/F14-monoidal-categories/01-monoidal-categories/index.md
source_hash: "9642b97a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç çarpanlı bir çarpım parantez ister ve parantezleri koymanın iki yolu iki farklı küme verir (@fig:mnct-brackets). Parantezleri birebir örten bir fonksiyonla kaydırırız ve sonra bunu unuturuz. Unutmak ne zaman güvenlidir?

::: figure fig:mnct-brackets {fig=f14-mnct-brackets width=0.9}
Üç kümenin çarpımını parantezlemenin iki yolu, ağaçlar olarak, ve bunların bir elemana yaptığı. Solda önce $x$ ile $y$ birleştirilir, sağda ise $y$ ile $z$. Birleştirici $\alpha$, $((x, y), z)$ elemanını $(x, (y, z))$ elemanına gönderir.
:::

Bu cilt, nesnelerin çarpılabildiği kategorileri inceler: kümeler, vektör uzayları, bir grubun temsilleri, funktörler. Çarpım yalnızca izomorfizmalar farkıyla birleşmelidir ve bu izomorfizmalar verinin bir parçasıdır. F6'daki tanım onlardan iki eşitlik ister: beşgen ve üçgen.

İki eşitlik yeterli midir? @sec:mnct-unit bunlardan $\lambda_I = \rho_I$ olduğunu ispatlar ve @sec:mnct-scalars, $I$'nın endomorfizmalarının değişmeli olduğu sonucunu çıkarır. Bu, $K \to K$ doğrusal dönüşümlerinin neden değişmeli olduğunu ve birim funktörün doğal endomorfizmalarının neden değişmeli olduğunu bir kerede açıklar.

@sec:mnct-functors ve @sec:mnct-equivalence monoidal kategorileri funktörlerle, eşlenik çiftlerle ve denkliklerle karşılaştırır. @sec:mnct-cocycle bir grupla derecelendirilmiş vektör uzaylarını alır ve birleştiriciyi skalerlerle çarpar. Daha iki elemanlı grupta bile, çarpımdaki hiçbir değişikliğin gideremediği bir işaret ortaya çıkar. Bir Go programı olan `cocycle`, böyle skalerler için beşgeni kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- on bir örnekte birleştiriciyi ve birim izomorfizmalarını yazmak;
- birim nesneyle ilgili eşitlikleri beşgenden ve üçgenden ispatlamak;
- bir monoidal kategorinin skalerlerinin değişmeli olduğunu ispatlamak;
- bir funktörün gevşek, oplax ya da güçlü monoidal olduğunu kontrol etmek ve böyle funktörlerin bileşkesini almak;
- bir monoidal yapıyı bir eşleniklik boyunca ve bir denklik boyunca taşımak;
- bir 3-koçevrimden bir monoidal kategori kurmak ve birleştiricisindeki bir işaretin giderilemeyeceğini ispatlamak.

## Ön koşullar

F6'dan şunlara ihtiyacınız var: [[monoidal-category|monoidal kategori]] (@def:mcc-monoidal) ve [[monoidal-functor|monoidal funktör]] (@def:mcc-monoidal-functor) tanımları, [[natural-transformation|doğal dönüşümler]] (@def:fnt-natural), birimleri ve kobirimleriyle birlikte [[adjunction|eşleniklikler]] (@thm:adj-unit-counit) ve [[equivalence-of-categories|denklikler]] (@thm:eqv-criterion). Örnekler, vektör uzaylarının [[tensor-product|tensör çarpımı]]nı (@thm:tp-universal), [[tensor-product-modules|modüllerin tensör çarpımı]]nı (@thm:tnsm-universal), [[bimodule|çift modül]]leri (@def:lmod-bimodule) ve [[group-representation|temsiller]]i (@def:rgal-representation) kullanır.
