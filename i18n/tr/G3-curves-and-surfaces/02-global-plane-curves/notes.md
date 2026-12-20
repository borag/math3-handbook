---
title: Notlar
source: content/G3-curves-and-surfaces/02-global-plane-curves/notes.md
source_hash: "77ec2cce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İzoperimetrik eşitsizlik, bu bölümün en eski sonucudur. Adolf Hurwitz, ispatını 1902'de Fourier serileriyle verdi [@hurwitz1902] (@exr:gpc-wirtinger, @exr:gpc-hurwitz-paper). Eşitsizliği önce dışbükey eğriler için, sonra doğrultulabilir bütün kapalı eğriler için, eşitlik yalnızca çemberde sağlanacak biçimde ispatladı. @thm:gpc-isoperimetric ispatı, eğriyi iki paralel doğru arasındaki bir çemberle karşılaştırır. Bu ispat, [@docarmo2016, Kısım 1-7] içindeki gibi Erhard Schmidt'i izler.

Syamadas Mukhopadhyaya 1909'da dışbükey bir kapalı eğrinin en az dört tepe noktası olduğunu ispatladı [@mukhopadhyaya1909]. Adolf Kneser teoremi 1912'de bütün basit kapalı eğrilere genişletti. Robert Osserman 1985'te, kapsayan en küçük çemberi kullanan kısa ispatı verdi [@osserman1985] (@exr:gpc-four-vertex-survey). Karşıt önermeyi Herman Gluck 1971'de pozitif eğrilik fonksiyonları için ispatladı. Björn Dahlberg onu 1997'de genel durumda ispatladı. Ocak 1998'de öldü ve makalesi 2005'te yayımlandı [@dahlberg2005]. DeTurck, Gluck, Pomerleano ve Vick'in derlemesi bu hikâyeyi anlatır [@deturck2006].

Werner Fenchel 1929'da kapalı bir uzay eğrisinin toplam eğriliğinin en az $2\pi$ olduğunu ispatladı. Eşitlik yalnızca düzlemsel dışbükey eğrilerde sağlanır [@fenchel1929]. István Fáry 1949'da, John Milnor da 1950'de, birbirlerinden bağımsız olarak düğümlü bir eğrinin toplam eğriliğinin $4\pi$'den büyük olduğunu ispatladı [@fary1949; @milnor1950].

Heinz Hopf, dönen teğetler teoremi için ispatını 1935'te yayımladı [@hopf1935] (@exr:gpc-hopf-paper). Teoremi Riemann'a atfeder ve ilk açık ifadeyi ispatıyla birlikte 1916'da veren kişi olarak G. N. Watson'ı anar. @lem:gpc-secant içindeki kesen dönüşümü ve en alçak noktadan başlama fikri Hopf'a aittir. Hassler Whitney 1937'de dönme indeksinin regüler homotopinin tek değişmezi olduğunu ispatladı [@whitney1937] (@exr:gpc-whitney-paper). Teoremi ve ispatını W. C. Graustein'in önerdiğini söyler, bu yüzden teorem iki adı da taşır.

## Buradan nereye

Bölüm 8, yüzey üzerindeki bir eğrinin jeodezik eğriliğini tanımlar. Bu, $\kappa_s$'nin karşılığıdır. Bölüm 9, dönen teğetler teoremini bir yüzey yamasındaki eğrisel çokgene taşır. Orada jeodezik eğriliğin integrali ile dış açılar toplamı, $2\pi$ eksi Gauss eğriliğinin integraline eşit olur. Bu, yerel Gauss-Bonnet teoremidir ve @thm:gpc-hopf-piecewise bunun düz durumudur. Bölüm 10, bütün bir yüzey üzerindeki toplamı Euler karakteristiğine dönüştürür. Dönme indeksi ve dolanım sayısı, bir çembere giden dönüşümlerin dereceleridir. Topoloji bunları, kapalı manifoldlar arasındaki bir dönüşümün derecesine genelleştirir.

## Başka kitaplar

[@docarmo2016, Kısım 1-7], dönen teğetler teoremini ifade eder, izoperimetrik eşitsizliği Schmidt'in ispatıyla ve dört tepe noktası teoremini dışbükey eğriler için ispatlar. [@pressley2010, Bölüm 3], izoperimetrik eşitsizliği @exr:gpc-wirtinger içindeki gibi Wirtinger eşitsizliğiyle ve dört tepe noktası teoremini ispatlar. Mathlib'de @exr:gpc-lean içindeki `integral_cos` ve `integral_sin` integralleri vardır, ama eğrilerin eğriliği ve dönme indeksi yoktur [@mathlib2026].
