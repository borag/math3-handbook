---
title: "Notlar"
source: content/G12-lie-groups/07-peter-weyl-theorem/notes.md
source_hash: "87c6c177"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schur, 1905'te sonlu grupların karakter teorisine yeni bir temel verdi [@schur1905]. Onun lemması Kısım 7.2'nin başlangıcıdır. Hurwitz'in integraliyle [@hurwitz1897] aynı ispatlar kompakt Lie grupları için geçerlidir. Weyl bunu yarı basit gruplar için kullandı [@weyl1925]. 1927'de Peter ve Weyl, kapalı sürekli bir grubun temsillerinin tamlığını ispatladı [@peterweyl1927]. Tannaka'nın 1939 tarihli makalesi, değişmeli olmayan topolojik gruplar için bir dualite teoremi üzerinedir [@tannaka1939]. @exr:pewe-tannaka bu türden bir teoremdir.

Diaconis ve Shahshahani, permütasyonlar üzerindeki bir yürüyüşün hızını bulmak için karakterleri kullandı: kaç rastgele transpozisyon bir iskambil destesini karıştırır [@diaconisshahshahani1981]? [@diaconis1988] kitabı, olasılık ve istatistikte grup temsilleri üzerinedir. Rosenthal yöntemi, rastgele düzlemlerde sabit bir açı kadar dönmelerle, $SO(n)$'ye taşıdı [@rosenthal1994]. Bazı durumlarda bir kesilme bulur: Haar ölçüsüne uzaklık uzun süre en büyük değerinin yakınında kalır, sonra kısa sürede düşer.

## Yeni çalışmalar

Bizim sınırımız, eşleme altında değişmez bir dağılım gerektirir. Bunun yerine her adımın, $a_1, \dots, a_k$ ve bunların terslerinden eşit olasılıkla seçilen, sonlu sayıda dönmeden biri olduğunu varsayın. O zaman hiçbir zaman bir yoğunluk yoktur (@pit:pewe-finite-steps). Ama $L^2(SU(2))$ üzerinde $h \mapsto \frac1{2k}\sum_i (R_{a_i}h + R_{a_i^{-1}}h)$ operatörüne bakabiliriz. Ortalaması $0$ olan fonksiyonlar üzerinde normu $1$'den küçükse bu operatörün bir spektral aralığı vardır. O zaman her $h \in L^2$'nin ortalamaları üstel hızla yakınsar. Bourgain ve Gamburd, serbest bir alt grup üreten ve elemanları cebirsel olan grup elemanları için bu aralığı ispatladı [@bourgaingamburd2008]. Teoremlerinin varsayımı daha zayıftır: değişmeli olmayan bir Diofant özelliği.

## Başka kitaplar

[@broeckertomdieck1985, Bölüm III] temsil fonksiyonları üzerinedir; [@knapp2023, Bölüm IV] ve [@duistermaatkolk2000, Bölüm 4] kompakt Lie gruplarını ele alır. [@folland2016], soyut harmonik analiz üzerine bir derstir. Sonlu gruplar için A8'e bakın. Üniter temsillerin genel teorisi N26'nın konusudur.

Mathlib'de kompakt operatörler `IsCompactOperator`, sonlu bir grubun karakterlerinin ortogonalliği ise `FDRep.char_orthonormal` olarak vardır [@mathlib2026].

Bölüm 8 kompakt bağlantılı bir grubun maksimal simitlerini inceler; Bölüm 9 da onun bütün indirgenemez temsillerinin karakterlerini bulur.
