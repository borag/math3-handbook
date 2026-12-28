---
title: Notlar
source: content/S12-geometry-and-transformations/04-slides-flips-turns/notes.md
source_hash: "48a91688"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

MÖ 300 civarında yazılan Öklid'in Elemanlar'ı, bir hareketi daha o zaman kullanır. I. Kitabın 4. önermesi, iki kenarı ve bu kenarlar arasındaki açısı eşit olan iki üçgenin tabanlarının da eşit olduğunu söyler. Öklid bunu bir üçgeni öbürünün üzerine koyarak ispatlar: birinci üçgen ikincisine uygulanır ve köşeleri ikincinin köşelerinin üzerine düşer [@joyce1996c]. 4. ortak kavram, birbiriyle çakışan şeylerin birbirine eşit olduğunu söyler [@joyce1996c]. Demek ki bir şeklin üzerine oturan bir kopya, geometrinin başından beri bir araçtı.

Öklid bu yöntemi seyrek kullandı ve sonraki okurlar bir ispatın bir şekli hareket ettirmeye hakkı olup olmadığını sordu. Felix Klein 1872'de bu bölümün izlediği cevabı verdi. Erlangen programında, her geometrinin bir hareket ailesinin koruduğu özellikleri incelediğini söyledi [@kleiner1986]. Bu kitabın geometrisinde hareketler izometrilerdir ve onların koruduğu özellikler uzunluklar, açılar, doğrular ve paralel doğrulardır. Hareket ailesi, grubun ilk örneklerinden biri oldu [@kleiner1986].

::: note {for=history}
Biliyor musunuz? Öklid, I. Kitabın 4. önermesinde bir üçgeni hareket ettirir ama diğer ispatların çoğunda hareketten kaçınır. I. Kitabın 2. önermesi, bir doğru parçasını verilen bir noktaya çemberler çizerek kopyalar [@joyce1996c]. Bugün biz doğru parçasını aydınger kâğıdıyla oraya kaydırırdık.
:::

## Buradan nereye

Bölüm 5, bir izometri bir şekli öbürünün üzerine götürüyorsa iki şekle eş der. Eş üçgenlerin eşit kenarları ve eşit açıları o zaman @prop:mov-basic sonucundan gelir. Bölüm 6, izometri olmayan bir hareket ekler: bir noktadan büyütme. Bu hareket açıları korur ve bütün uzunlukları aynı oranda değiştirir. S14'te @prop:mov-quarter-turn içindeki $(x, y) \mapsto (-y, x)$ çeyrek dönüşü, dik doğrular için testi verir. S16 hareketleri kullanmaz: bu bölümün temel bilgisi yerine, eş üçgenler için KAK kuralını aksiyom olarak alır. S23'te bir öteleme bir vektörün eklenmesine dönüşür ve düzlemin hareketleri grupların ilk örnekleri olur.

## Başka kitaplar

Coxeter ve Greitzer [@coxeter1967] dönüşümler üzerine bir bölüm içerir. Bu bölüm ötelemeleri, dönmeleri, yarım dönüşleri, yansımaları ve büyütmeleri ele alır ve bunları üçgenlerle ilgili problemleri çözmek için kullanır. Jacobs [@jacobs2003] de dönüşümler üzerine bir bölüm içerir. @thm:mov-two-flips gibi, ötelemeleri ve dönmeleri iki yansımadan kurar. Kiselev [@kiselev2006], eş üçgenlerle ilgili bilgileri Öklid'in yöntemiyle, bir üçgeni öbürünün üzerine koyarak ispatlar. Armstrong [@armstrong1988], şekillerin simetrilerinden yola çıkar ve onları gruplara dönüştürür. Bu, sonraki çalışmalar için bir kitaptır.
