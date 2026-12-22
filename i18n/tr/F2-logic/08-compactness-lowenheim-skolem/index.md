---
title: Kompaktlık ve Löwenheim-Skolem teoremleri
source: content/F2-logic/08-compactness-lowenheim-skolem/index.md
source_hash: "2d986451"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, her tutarlı teorinin bir modeli olduğunu ispatladı. Bu bölüm bir teorinin modellerinin neye benzediğini sorar; cevaplar birinci mertebeden mantığın neyi söyleyebildiğini, neyi söyleyemediğini gösterir. İki araç cevapların çoğunu verir. Kompaktlık teoremi, bir cümle kümesinin her sonlu parçasının bir modeli varsa bütün kümenin de bir modeli olduğunu söyler. Löwenheim ve Skolem'in teoremleri, sonsuz bir modeli olan bir teorinin birçok sonsuz büyüklükte modeli olduğunu söyler.

İlk örnek yöntemi gösterir. Doğal sayılarda doğru olan bütün cümleleri alın, yeni bir $c$ sabiti ekleyin ve $c > 0$, $c > 1$, $c > 2$ gibi cümleleri de ekleyin. Bu kümenin her sonlu parçasının bir modeli vardır: $c$, parçanın andığı sonlu sayıda sayının hepsinden büyük bir sayı olmak üzere doğal sayılar. Kompaktlık gereğince bütün kümenin bir modeli vardır. Bu modelde $c$, $0, 1, 2, \dots$ sayılarının her birinden büyüktür, dolayısıyla model doğal sayılar değildir. Ama doğal sayıların sağladığı her cümleyi sağlar. @fig:lsk-opening içindeki resim bunu gösterir.

::: figure fig:lsk-opening {fig=f2-lsk-opening width=0.95}
$\mathbb{N}$ içinde doğru olan bütün cümlelerin bir modeli, bir eleman fazlasıyla. $\bar{0}, \bar{1}, \bar{2}, \dots$ sayı terimlerinin değerleri solda $\mathbb{N}$'nin bir kopyasını oluşturur. $c$ elemanı hepsinin üstünde durur. Teorinin $\{\bar{0} < c, \bar{1} < c, \bar{2} < c\}$ gibi her sonlu parçasının $\mathbb{N}$ içinde $c = 3$ ile bir modeli vardır ve kompaktlık bütün parçaların aynı anda bir modelini verir.
:::

@sec:lsk-compactness kısmı kompaktlığı tamlık teoreminden ispatlar, @sec:lsk-uses kısmı da onu uygular. @sec:lsk-ultraproducts kısmı türetim kullanmayan ikinci bir ispat verir: hangi cümlelerin doğru olacağına karar vermek için Bölüm 2'deki bir ultrafiltreyi kullanarak, bütün kümenin bir modelini sonlu parçalarının modellerinden kurar. @sec:lsk-elementary kısmı iki yapıyı sağladıkları formüllere göre karşılaştırır. @sec:lsk-downward ve @sec:lsk-upward kısımları Löwenheim ve Skolem'in iki teoremini ispatlar, @sec:lsk-limits kısmı ise birinci mertebeden mantığın neleri söyleyemediğini listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kompaktlık teoremini ifade etmek ve onu tamlık teoreminden ispatlamak;
- kompaktlığı kullanarak sonsuz modeller, büyük karakteristikli modellerden karakteristiği $0$ olan modeller ve sonsuz bir elemanı olan aritmetik modelleri kurmak;
- bir ultraçarpımı tanımlamak, Łoś teoremini ispatlamak ve kompaktlığı ikinci kez ispatlamak için kullanmak;
- elemanter denkliği, elemanter alt yapıları ve elemanter gömmeleri tanımlamak ve Tarski-Vaught testini uygulamak;
- aşağı doğru Löwenheim-Skolem teoremini Skolem fonksiyonlarıyla ispatlamak ve Skolem paradoksunu açıklamak;
- yukarı doğru Löwenheim-Skolem teoremini yeni sabitler ve kompaktlıkla ispatlamak;
- sonluluğun, iyi sıralamanın ve doğal sayıların yapısının birinci mertebeden cümlelerle söylenemeyeceğini göstermek.

## Ön koşullar

Bölüm 7'ye ihtiyacınız var: model varlığı teoremi ve tamlık teoremi (@thm:henk-model-existence, @thm:henk-completeness, @cor:henk-countable-model) ve her büyüklükteki diller için @prop:henk-any-language. Bölüm 6'dan @cor:fnd-consistent-if-model gerekir. Bölüm 5'ten yapılar, sağlama ve modeller (@def:fol-structure, @def:fol-satisfaction, @thm:fol-coincidence, @def:fol-model, @prop:fol-at-least-n), alt yapılar ve izomorfizmalar (@def:fol-substructure, @prop:fol-substructure-qf, @def:fol-isomorphism, @thm:fol-isomorphism-invariance) gerekir. Bölüm 2'den filtreler ve ultrafiltreler (@def:bool-filter, @def:bool-ultrafilter, @prop:bool-ultrafilter-char) ile ultrafiltre lemması (@thm:bool-ultrafilter-lemma) gerekir. F1'den [[countable-set|sayılabilir kümeler]] ve birleşimleri (@prop:card-product-countable, @prop:card-countable-union) ile büyüklüklerin karşılaştırılması (@def:card-at-most) gerekir.
