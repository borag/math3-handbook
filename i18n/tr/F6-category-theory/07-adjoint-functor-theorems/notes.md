---
title: Notlar
source: content/F6-category-theory/07-adjoint-functor-theorems/notes.md
source_hash: "403a1bf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kan, eşlenik funktörleri 1958'de tanımladı [@kan1958] ve limitleri ile kolimitleri köşegen funktörün eşlenikleri olarak açıkladı. Karşıt soru, yani limitleri koruyan bir funktörün ne zaman bir eşleniği olduğu sorusu, Freyd'in Abel kategorileri üzerine yazdığı kitapta yanıtlandı [@freyd1964]. Freyd, çözüm kümesi koşuluyla genel eşlenik funktör teoremini ve koayırıcı bir kümeyle özel teoremi ispatladı. Bunları, pek çok kategoride serbest nesneleri tek seferde kurmak için kullandı. @thm:aft-freyd-preorder da ona aittir. Bu teorem, çözüm kümesi koşulunun doğru biçimde bir koşul olduğunu gösterir: tam bir kategori, bir ön sıralama dışında küçük olamaz.

Aynı yıl Gaifman ile Hales, tam Boole cebirlerinin sayılabilir bir küme üzerinde serbest nesnesi olmadığını bağımsız olarak ispatladı [@gaifman1964; @hales1964]. Sonuçları, limitleri koruyan ve sol eşleniği olmayan ilk doğal funktörlerden birini verir. @thm:aft-gaifman-hales için sonraki ispatlar, küme teorisindeki zorlama yöntemini kullanır ve daha kısadır.

## Buradan nereye

Bölüm 8, bir eşleniklikten başlar ve sağ eşleniğin hedef kategorisi üzerinde bir monad kurar. Bu bölümün teoremleriyle birlikte, cebirde limitleri koruyan ve bir büyüklük sınırını sağlayan her unutkan funktör bir monad verir. Serbest grup için bu monadın cebirleri gruplardır. Bölüm 12, bir ön demetin demetini bir yansıma olarak kurar. Bu da bir içerme funktörünün başka bir sol eşleniğidir.

`aft` paketi, sonlu kafesler arasındaki fonksiyonların sol eşleniklerini @alg:aft-poset ile, zayıf başlangıç kümelerinden başlangıç nesnelerini @alg:aft-initial ile, sonlu gruplara giden fonksiyonların çözüm kümelerini @alg:aft-solution-set ile hesaplar. Testleri $3$ nokta üzerindeki $29$ topolojinin hepsinde kapanışı ve bir ya da iki elemanın ürettiği $S_3$ ile $S_4$ alt gruplarını kontrol eder; küçük kafesler arasındaki rastgele monoton fonksiyonlarda da sonuçları `galois` paketininkilerle karşılaştırır.

## Mathlib

Mathlib'de [@mathlib2026] @def:aft-solution-set içindeki çözüm kümesi koşulu `CategoryTheory.SolutionSetCondition` olarak geçer. İndis kümesi, parametre olan bir `w` evrenindedir. Teorem, $\mathcal{D}$ içinde `w` büyüklüğünde limitler ve `w` bakımından küçük hom-kümeleri ister. @thm:aft-general, `isRightAdjoint_of_preservesLimits_of_solutionSetCondition` teoremidir ve karşıtı `solutionSetCondition_of_isRightAdjoint` teoremidir. $(X \downarrow G)$ virgül kategorisi `CategoryTheory.StructuredArrow X G` olarak geçer ve ispat, @lem:aft-comma-initial olan `isRightAdjointOfStructuredArrowInitials` üzerinden yürür. @thm:aft-initial, iki lemmadır: bir kümeden tek bir nesneye giden `has_weakly_initial_of_weakly_initial_set_and_hasProducts` ve tek bir nesneden bir başlangıç nesnesine giden `hasInitial_of_weakly_initial_and_hasWideEqualizers`. Alt nesneler `CategoryTheory.Subobject` ile, iyi kuvvetli kategori `CategoryTheory.WellPowered` sınıfıyla, koayırıcı küme ise `CategoryTheory.ObjectProperty.IsCoseparating` ile ifade edilir. @thm:aft-special, `isRightAdjoint_of_preservesLimits_of_isCoseparating` teoremidir ve @exr:aft-cocomplete, `hasColimits_of_hasLimits_of_isCoseparating` teoremidir. `stoneCechAdjunction` eşlenikliği, tiplerden Stonean uzaylara, yani ekstremal bağlantısız (extremally disconnected) kompakt Hausdorff uzaylarına gider. Uzayların kompakt Hausdorff uzaylarına yansıması ise `topToCompHaus` ile verilir.

## Başka kitaplar

[@maclane1998, Bölüm V], genel ve özel eşlenik funktör teoremlerini @thm:aft-general ve @thm:aft-special ile aynı adımlarla ispatlar ve temsil edilebilirlik teoremini ele alır. [@riehl2016, Bölüm 4], teoremleri çok sayıda örnekle ifade eder. [@leinster2014, Bölüm 6], eşleniklerin, temsil edilebilir funktörlerin ve limitlerin etkileşimini ele alır ve genel teoremi ifade eder.
