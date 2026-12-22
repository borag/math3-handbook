---
title: Yoneda lemması
source: content/F6-category-theory/04-yoneda/index.md
source_hash: "4cdbb39b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kategorinin nesnesinin içi yoktur. Bir kümenin elemanları, bir grubun çarpım tablosu vardır ama soyut bir kategorinin $X$ nesnesi, yalnızca okların girdiği ve çıktığı bir noktadır. Bu bölüm okların yeterli olduğunu gösterir. Bir nesne, izomorfizma farkıyla, kendisi dahil bütün nesnelerden ona giden morfizmalarla bilinir. @fig:yon-cayley içindeki resim bu fikri bir grup için çizer; grup için bu fikir Cayley teoremidir.

::: figure fig:yon-cayley {fig=f6-yon-cayley width=0.85}
$s = (1\,2)$ ve $t = (1\,2\,3)$ ile $S_3$ grubu, kendi altı elemanı üzerinde soldan çarpmayla etki eder. Solda: $h \mapsto s h$ permütasyonu. Sağda: $h \mapsto t h$ permütasyonu. Cayley teoreminde olduğu gibi her eleman, altı elemanın bir permütasyonudur. Program altı permütasyonun hepsini hesaplar ve $g \mapsto (h \mapsto g h)$ fonksiyonunun birebir bir $S_3 \to S_6$ homomorfizması olduğunu, ayrıca her soldan çarpmanın her sağdan çarpmayla değişmeli olduğunu kontrol eder.
:::

$X$'e giden morfizmalar, karşıt kategoriden $\mathsf{Set}$'e giden bir funktör olan $\operatorname{Hom}(-, X)$'i, yani bir ön demeti oluşturur. Yoneda lemması şunu söyler: $\operatorname{Hom}(-, X)$'ten herhangi bir $F$ ön demetine giden bir doğal dönüşüm, $F(X)$'in tek bir elemanıyla belirlenir ve her eleman bir doğal dönüşüm verir. İlk sonuç olarak, $X \mapsto \operatorname{Hom}(-, X)$ fonksiyonu, küçük bir kategoriden bir ön demetler kategorisine giden tam sadık bir funktördür. Buna Yoneda gömmesi denir. Bir grup için bu, Cayley teoremidir. Bir kısmi sıralı küme için bu gömme, kısmi sıralı kümeyi aşağı kümelerine gömer.

İkinci sonuç, evrensel özellikler için bir dildir. Önceki ciltler bunlardan birkaçını ispatladı: serbest grup, polinom halkası, kesirler cismi, bölüm halkası, tensör çarpımı, uzayların çarpımı ve bölüm uzayı. Her biri, $\mathsf{Set}$'e giden belirli bir funktörün bir hom-funktörüne izomorf olduğunu söyler. Yoneda lemması o zaman hepsi için bir kez şunu ispatlar: özelliği taşıyan nesne, tek bir izomorfizma farkıyla tektir.

Son kısımlar lemmayı bir teste ve bir hesaba dönüştürür. Bir ön demet, ancak ve ancak elemanlar kategorisinin bir son nesnesi var ise temsil edilebilirdir. Sonlu bir kategoride bir ön demet sonlu bir tablodur. Go dilindeki `yoneda` paketi, doğal dönüşümleri aramayla listeler ve sayılarını lemmanın verdiği sayıyla karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ön demetleri ve temsil edilebilir funktörleri tanımlamak; kuvvet kümesinin, açık kümelerin, bir halkanın tersinir elemanlarının ve bir grubun altta yatan kümesinin temsil edilebilir olduğunu göstermek;
- Yoneda lemmasını ifade etmek ve ispatlamak, birebir örten fonksiyonun hangi anlamda doğal olduğunu söylemek;
- Yoneda gömmesinin tam sadık olduğunu ispatlamak; Cayley teoremini ve bir kısmi sıralı kümenin aşağı kümelerine gömülmesini bunun iki durumu olarak okumak;
- bir evrensel özelliği bir temsil olarak yazmak ve temsil eden bir nesnenin tek bir izomorfizma farkıyla tek olduğunu ispatlamak;
- bir ön demetin elemanlar kategorisini kurmak ve onu ön demetin temsil edilebilir olup olmadığına karar vermek için kullanmak;
- sonlu bir kategorideki ön demetler arasındaki doğal dönüşümleri hesaplamak ve lemmanın verdiği sayıyı kontrol etmek.

## Ön koşullar

Bölüm 1'den [[category|kategoriler]], [[hom-set|hom-kümeleri]], bir [[preorder|ön sıralamanın]] kategorisi, [[opposite-category|karşıt kategori]] ve [[small-category|küçük kategoriler]] gerekir. Bölüm 2'den [[contravariant-functor|kontravaryant funktörler]], [[hom-functor|hom-funktörleri]], [[fully-faithful-functor|tam sadık funktörler]], [[natural-transformation|doğal dönüşümler]], [[natural-isomorphism|doğal izomorfizmalar]] ve [[functor-category|funktör kategorisi]] gerekir. Bölüm 3'ten [[equivalence-of-categories|kategorilerin denkliği]] gerekir. A3'ten [[group-action|grup etkileri]] ve Cayley teoremi (A3, Bölüm 4) ile [[free-group|serbest gruplar]] (A3, Bölüm 11) gerekir. A4'ten [[ring-unit|bir halkanın tersinir elemanları]] (A4, Bölüm 1), [[quotient-ring|bölüm halkaları]] (A4, Bölüm 2), [[field-of-fractions|kesirler cismi]] (A4, Bölüm 3) ve [[polynomial-ring|polinom halkaları]] (A4, Bölüm 5) gerekir. A2'den [[dual-space|dual uzay]] (A2, Bölüm 3) ve [[tensor-product|tensör çarpımı]] (A2, Bölüm 11) gerekir. G1'den [[topology|topolojiler]], [[sierpinski-space|Sierpiński uzayı]] (G1, Bölüm 1) ile [[product-topology|çarpım]] ve [[quotient-topology|bölüm]] topolojileri (G1, Bölüm 3) gerekir.
