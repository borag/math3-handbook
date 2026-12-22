---
title: "Notlar"
source: content/C5-data-analysis/04-ridge-lasso/notes.md
source_hash: "1f9e0b5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

A. Tikhonov, uzunluğun karesine uygulanan cezayı 1963'te kötü konumlanmış integral denklemler için önerdi [@tikhonov1963]. A. Hoerl ve R. Kennard onu 1970'te ridge regresyonu adıyla regresyona taşıdı [@hoerl1970]. Amaçları, korelasyonlu sütunlarda en küçük karelerin kararsızlığını gidermekti; her zaman, hata kareler ortalaması en küçük karelerinkinden küçük olan bir $\lambda > 0$ bulunduğunu gösterdiler. Bu, @thm:ols-ridge-mse sonucudur.

R. Tibshirani lassoyu 1996'da, 1-norm üzerinde bir sınır altında en küçük kareler olarak tanıttı [@tibshirani1996]. Ad, İngilizce “least absolute shrinkage and selection operator” (en küçük mutlak küçültme ve seçme operatörü) sözlerinin kısaltmasıdır. Tibshirani onu bir kuadratik program olarak çözdü; bu, çok sayıda sütun için yavaştı. 2004'te B. Efron, T. Hastie, I. Johnstone ve R. Tibshirani en küçük açı regresyonunu verdi [@efron2004]. Bu yöntem, @alg:rgl-lars içindeki değişiklikle, bütün yolu yaklaşık bir en küçük kareler uyumunun maliyetine hesaplar. Aynı yazarlar yolun parçalı doğrusal olduğunu da gösterdi.

P. Tseng 2001'de, pürüzsüz olmayan kısmı koordinatlar üzerinden bir toplam olan amaç fonksiyonları için devirli koordinat inişinin yakınsadığını ispatladı [@tseng2001]. J. Friedman, T. Hastie ve R. Tibshirani 2010'da bu sonucu temel aldı [@friedman2010]. Yöntemleri sıcak başlangıçları, bir aktif kümeyi ve eleme kurallarını kullanır; lassoyu, elastik ağı ve bunların genelleştirilmiş doğrusal modeller için sürümlerini uydurmanın standart yolu hâline geldi.

H. Zou ve T. Hastie elastik ağı 2005'te korelasyonlu sütun grupları için önerdi [@zou2005]. H. Zou, T. Hastie ve R. Tibshirani 2007'de, sıfırdan farklı katsayıların sayısının lassonun serbestlik derecesinin yansız bir kestirimi olduğunu gösterdi [@zou2007]. R. J. Tibshirani 2013'te lassonun uyumunun tek olduğunu ispatladı ve katsayıların hangi koşullarda tek olduğunu verdi [@tibshirani2013].

Desteği bulma teorisi aynı yıllarda gelişti. P. Zhao ve B. Yu temsil edilemezlik koşulunu 2006'da ifade etti [@zhao2006]. M. Wainwright Gauss tasarımları için keskin eşiği 2009'da buldu [@wainwright2009]. Aynı yıl P. Bickel, Y. Ritov ve A. Tsybakov kısıtlı özdeğer koşulunu tanıttı ve hızlı yakınsama hızını ispatladı [@bickel2009]. E. Candès, J. Romberg, T. Tao ve D. Donoho'nun sıkıştırılmış algılama üzerine ilgili çalışmaları aynı problemi gürültüsüz olarak inceledi.

## Buradan nereye

Sınıflandırma üzerine olan Bölüm 5 lojistik regresyonu uydurur. Aynı cezalar orada da uygulanır ve koordinat inişi onları, içinde ağırlıklı bir en küçük kareler adımıyla uydurur. Model seçimi üzerine olan Bölüm 6, $\lambda$'yı ayrı bir test kümesi olmadan seçen çapraz doğrulamayı ele alır. Çapraz doğrulama, @sec:rgl-choose kısmındaki yalnızca bir kez kullanılabilen test kümesinin yerini alır. Matris tamamlama üzerine olan Bölüm 12, bir vektörün 1-normunun yerine bir matrisin nükleer normunu, yani tekil değerlerinin toplamını kullanır. O zaman yumuşak eşikleme tekil değerlere uygulanır; gerçeğin seyrek olduğu ve tasarımın kısıtlı bir koşulu sağladığı fikirleri orada da geri gelir.

C4'ün proksimal gradyan yöntemleri bütün bu problemleri, proksimal adım olarak yumuşak eşiklemeyle, tek bir çerçevede çözer.

## Başka kitaplar

T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009], küçültme üzerine olan bölümlerinde ridge regresyonunu, lassoyu, en küçük açı regresyonunu ve elastik ağı birçok veri örneğiyle ele alır. M. Wainwright [@wainwright2019], seyrek doğrusal modeller üzerine bir bölümde yavaş ve hızlı yakınsama hızlarını, kısıtlı özdeğer koşulunu ve desteğin bulunmasını bütün sabitleriyle ispatlar.
