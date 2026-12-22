---
title: "Notlar"
source: content/C5-data-analysis/01-data-as-matrices/notes.md
source_hash: "d3025bf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. C. Mahalanobis uzaklığını 1936'da, insan gruplarını kafatası ve vücut ölçümlerinden karşılaştırmak için tanımladı; makalesi ölçümler arasındaki korelasyonları hesaba katar [@mahalanobis1936]. I. J. Schoenberg, Bölüm 3'ün ispatladığı, bir matrisin Öklid uzaklıklarının karelerinden oluşup oluşmadığının testini 1935'te buldu [@schoenberg1935]. D. B. Rubin, rastgele eksik ve rastgele gözlenmiş veriyi 1976'da tanımladı ve bir olabilirlikte mekanizmanın ne zaman göz ardı edilebileceğini gösterdi [@rubin1976]. J. W. Tukey'nin 1977 tarihli kitabı, elle çizilmiş grafiklerle, keşfedici veri analizini bir konu hâline getirdi [@tukey1977]. R. Bellman “boyut laneti”nden 1957 tarihli Dynamic Programming kitabında söz etti; uyarlamalı kontrol üzerine 1961 tarihli kitabı ise bu ifadeyi yaygınlaştırdı [@bellman1961].

Veri kümelerinin de kendi tarihleri vardır. R. A. Fisher, E. Anderson'ın iris ölçümlerini 1936'da doğrusal diskriminantını tanıtmak için kullandı [@fisher1936; @anderson1935]; J. C. Bezdek ve arkadaşları dolaşımdaki kopyalardaki hataları listeledi [@bezdek1999]. K. B. Gorman, T. D. Williams ve W. R. Fraser penguenleri 2007'den 2009'a kadar ölçtü [@gorman2014]. A. Azzalini ve A. W. Bowman, Old Faithful'un Ağustos 1985'teki püskürmelerini inceledi [@azzalini1990]. Kırmızı şaraplar P. Cortez ve arkadaşlarından [@cortez2009], tümörler W. N. Street, W. H. Wolberg ve O. L. Mangasarian'dan [@street1993] gelir. E. Alpaydin ve C. Kaynak rakamları topladı [@alpaydin1998], J. R. Quinlan ise Auto MPG'nin otomobillerini kullandı [@quinlan1993]. W. W. Zachary karate kulübünün bölünmesini izledi [@zachary1977]; şehirlerin konumları da GeoNames'ten gelir [@geonames].

## Buradan nereye

Bölüm 2, @sec:dmx-variables kısmının kodlamalarıyla otomobillere doğrusal modeller uydurur. Bölüm 3, standartlaştırılmış verinin temel bileşenlerini hesaplar ve çok boyutlu ölçekleme için Schoenberg teoremini ispatlar. Bölüm 5, Mahalanobis uzaklığıyla ve en yakın komşularla sınıflandırır; @thm:dmx-distance-concentration orada geri gelir. Bölüm 8 eksik beygir güçlerini EM ile doldurur, Bölüm 12 ise çok boşluğu olan bir matrisi tamamlar.

## Başka kitaplar

Jolliffe [@jolliffe2002], temel bileşenler için kovaryans matrisi ile korelasyon matrisi arasındaki seçimi uzun uzun tartışır. Strang [@strang2019] Gram matrisini ve uzaklık matrislerini doğrusal cebir açısından ele alır. Tukey [@tukey1977], veriye bakmak üzerine en iyi kitap olmayı sürdürür.
