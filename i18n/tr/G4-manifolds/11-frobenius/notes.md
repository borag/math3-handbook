---
title: Notlar
source: content/G4-manifolds/11-frobenius/notes.md
source_hash: "5f8012f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pfaff problemi, bir $1$-formun ya da bir $1$-form sisteminin mümkün olduğunca az fonksiyonla nasıl yazılabileceğini ve bir $\theta = 0$ denkleminin ne zaman verilen boyutta integral manifoldları olduğunu sorar. Jacobi ve Clebsch bu problemi birinci mertebeden doğrusal kısmi diferansiyel denklem sistemleri üzerinden inceledi. Clebsch, operatörlerinin parantezleri bu operatörlerin birer doğrusal bileşimi olan bir sisteme tam dedi ve 1866'da tam sistemlerin nasıl integre edileceğini gösterdi [@clebsch1866]. Deahna, 1840'ta bir toplam denklemler sisteminin involütiflik koşulu altında integral manifoldları olduğunu zaten ispatlamıştı [@deahna1840] (@exr:frb-deahna1840).

Frobenius 1877'de bir $1$-formun çift doğrusal kovaryantını kullanarak tam bir inceleme verdi [@frobenius1877]. Bu kovaryant daha sonra $d\theta$ oldu. Bugün onun adını taşıyan teoremi ve $1$-formların normal biçimlerini ispatladı (@exr:frb-frobenius1877). Hawkins bu çalışmayı ve onun Cartan'ın dış formlar hesabı üzerindeki etkisini izler [@hawkins2005]. Cartan, dış diferansiyel sistemler teorisine Pfaff sistemleri üzerine yazdığı makalelerle başladı [@cartan1899; @cartan1901] ve teoriyi @eq:frb-differential-ideal sürümü üzerine kurdu. 1945 tarihli kitabı bu teoriyi bir araya getirir [@cartan1945].

Reeb, yapraklanmaların incelenmesini Ehresmann yanındaki tezinde kurdu. Tez 1948'de savunuldu ve 1952'de yayımlandı [@reeb1952]. Tez, @sec:frb-foliations kısmındaki $S^3$ yapraklanmasını ve @exr:frb-reeb1952 alıştırmasındaki kararlılık teoremini içerir. Rashevsky 1938'de [@rashevsky1938] ve Chow 1939'da [@chow1939] birbirinden bağımsız olarak şunu ispatladı: parantezler teğet uzayı geriyorsa, bir distribüsyona teğet eğriler herhangi iki noktayı birleştirebilir.

## Buradan nereye

Bölüm 12, bir Lie grubunun Lie cebiri verilmiş olan bağlantılı alt grubunu bulmak için Frobenius teoremini kullanır. Bir alt cebirde değer alan sol değişmez alanlar involütif bir distribüsyon gererler ve birim elemandan geçen yaprak alt gruptur. G8, vektör demetleri üzerine bağlantılar (connections) koyar. Bir bağlantı yatay düzlemlerden oluşan bir distribüsyon tanımlar ve eğriliği bu düzlemlerin involütif olmaktan ne kadar saptığını ölçer. Yerel modeli $\ker(dz - y \, dx)$ olan kontak yapılar, G16'daki kontak geometrisinin konusudur. @sec:frb-holonomy kısmındaki araba, C24'teki kontrol teorisinin ilk örneğidir. Orada Chow teoremi, kontrol edilebilirliğin temel testidir.

## Başka kitaplar

[@lee2013, Bölüm 19] en yakın kaynaktır. Yerel Frobenius teoremini değişmeli çatılarla, global teoremi ise yapraklarla ispatlar. [@arnold1989, Ek 4], mekaniğin geometrisini gözeterek kontak yapıları ve Pfaff problemini ele alır. Mathlib, normlu bir uzay üzerindeki vektör alanlarının Lie parantezini `VectorField.lieBracket` olarak ve onun Leibniz özdeşliğiyle (@exr:frb-lean) birlikte, manifoldlar üzerindeki parantezi ise `VectorField.mlieBracket` olarak içerir [@mathlib2026]. Mathlib'de henüz distribüsyonlar, yapraklanmalar ya da Frobenius teoremi yoktur.
