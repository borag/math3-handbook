---
title: "Notlar"
source: content/A9-lie-algebras/02-sl2-representations/notes.md
source_hash: "f8eb053a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

$V(m)$ modülleri Lie cebirlerinden eskidir. 19\. yüzyılda değişmezler teorisi, ikili formları, yani $x$ ve $y$'nin derecesi $m$ olan homojen polinomlarını, değişkenlerin doğrusal değişimleri altında inceledi. Sylvester, Kısım 2.9'un teoremini 1878'de bu dille ispatladı [@sylvester1878b]. $\mathfrak{sl}_2$'nin bölüntüler üzerindeki bir etkisiyle yapılan ispat Stanley'den gelir [@stanley1980]; Proctor ise yalnızca doğrusal cebir kullanan bir biçimini yazdı [@proctor1982].

Kuantum mekaniğinde aynı modüller spini ve açısal momentumu betimler. Orada $e$ ve $f$ merdiven operatörleridir, $\tfrac12 c$ toplam açısal momentumun karesidir ve @thm:sltw-clebsch-gordan iki açısal momentumu toplama kuralıdır [@hall2015]. Çeviriyi @exr:sltw-spin yapar.

## Buradan nereye

Bölüm 5, $c$ operatörünü her yarı basit Lie cebiri için tanımlar ve böyle bir cebirin sonlu boyutlu modüllerinin yarı basit olduğunu ispatlar. Bölüm 6 her kök için bir sl2-üçlüsü bulur. Kısım 2.4'ün tam sayıları o zaman Cartan matrisinin elemanları olur. Bölüm 11, ilk durum $V(m)$ olmak üzere, her yarı basit Lie cebirinin indirgenemez modüllerini en yüksek ağırlıklarla sınıflandırır.

Mathlib'de [@mathlib2026] bir sl2-üçlüsü `IsSl2Triple`, bir ilkel vektör `IsSl2Triple.HasPrimitiveVectorWith`'tir. @prop:sltw-primitive-exists önermesi `IsSl2Triple.exists_hasPrimitiveVectorWith`'tir. @thm:sltw-classification teoremindeki tam sayı ağırlık `IsSl2Triple.HasPrimitiveVectorWith.exists_nat`'tır. İndirgenemez modüllerin listesi, @thm:sltw-clebsch-gordan ve @prop:sltw-c-scalar henüz Mathlib'de değildir.

## Başka kitaplar

[@fultonharris1991], $\mathfrak{sl}_2(\mathbb{C})$'yi Ders 11'de, tensör kuvvetlerinin ve simetrik kuvvetlerin birçok ayrışımıyla işler ve onu $\mathfrak{sl}_3$ için model olarak kullanır. [@humphreys1972, Kısım 7] sınıflandırmayı yarı basit modüller hakkındaki genel teoremden sonra verir. [@erdmannwildon2006], bu bölümün yaptığı gibi, modülleri polinomlardan kurar. [@hall2015] aynı teoriyi $SU(2)$ ve $SO(3)$ gruplarıyla işler.
