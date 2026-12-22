---
title: Notlar
source: content/C4-optimization/10-proximal-methods/notes.md
source_hash: "be8a85fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

N. Z. Shor ve Kiev'deki meslektaşları, 1960'larda büyük planlama ve ulaştırma problemleri için alt gradyan yöntemini geliştirdi [@shor1985]. J.-J. Moreau, mekaniği göz önünde tutarak Hilbert uzayındaki dışbükey fonksiyonları incelediği çalışmalarda proksimal operatörü ve zarfı 1962 ve 1965'te tanımladı [@moreau1965]. @prop:prox-moreau-decomposition ile verilen ayrışımı da orada ispatladı. B. Martinet, varyasyonel eşitsizlikleri çözmek için proksimal nokta yöntemini 1970'te önerdi [@martinet1970]. R. T. Rockafellar bu yöntemi 1976'da monoton operatörler için inceledi ve tam olmayan adımlarla yakınsamayı ispatladı [@rockafellar1976]. Yöntem dual probleme uygulanınca çarpanlar yöntemi ortaya çıkar.

ADMM, kısmi diferansiyel denklemlerin sayısal analizinden doğdu. R. Glowinski ile A. Marroco [@glowinski1975] ve D. Gabay ile B. Mercier [@gabay1976], sonlu elemanlarla ayrıklaştırılan doğrusal olmayan varyasyonel problemler için bu yöntemi önerdi. P.-L. Lions ile B. Mercier [@lions1979], iki monoton operatörün toplamı için ayırma yöntemlerini inceledi. Bunların arasında ileri-geri ayırma ve J. Douglas ile H. Rachford'un yöntemi vardır.

R. Tibshirani, katsayıları küçülten ve değişkenleri aynı adımda seçen bir regresyon yöntemi olarak lassoyu 1996'da önerdi [@tibshirani1996]. I. Daubechies, M. Defrise ve C. De Mol, 2004'te yinelemeli yumuşak eşiklemenin seyrek cezalı ters problemler için yakınsadığını ispatladı [@daubechies2004]. A. Beck ile M. Teboulle bu yönteme ISTA adını verdi, 2009'da Nesterov momentumunu ekledi ve $O(1/k^2)$ hızını ispatladı [@beck2009]. S. Boyd ve ortak yazarları 2011'de ADMM'nin istatistiğe ve çok sayıda bilgisayarda çalışan makine öğrenmesine uygun olduğunu gösterdi [@boyd2011] ve yöntem yeniden yaygın biçimde kullanılmaya başlandı.

## Buradan nereye

Bölüm 11, $f$ fonksiyonunun gradyanını rastgele bir kestirimle değiştirir. Burada tam gradyan adımını bir proksimal adım nasıl izliyorsa, böyle bir adımı da izleyebilir. Bu, çok örnekli öğrenme problemlerinde 1-normu gibi bir düzenlileştiriciyi ele almayı sağlar. Bölüm 12 dışbükey olmayan problemleri işler. Orada, o bölümdeki Kurdyka-Łojasiewicz eşitsizliği, proksimal gradyan yönteminin bir durağan noktaya yakınsadığını ispatlamak için olağan araçtır. Nükleer normun proksimal operatörü tekil değerleri eşikler. ADMM ise görüntülemede toplam değişimi verinin uyumundan ayırır.

## Başka kitaplar

N. Parikh ve S. Boyd [@parikh2014], proksimal operatörler üzerine kısa bir tarama sunar. Bu taramada yaygın fonksiyonların operatörlerinin bir kataloğu ve bunların üzerine kurulan yöntemler yer alır. A. Beck [@beck2017] bu yöntemlerin hızlarını özenle ispatlar: Bölüm 6 proksimal operatörü, Bölüm 10 proksimal gradyan yöntemini işler. S. Boyd ve ortak yazarları [@boyd2011] ADMM'yi, yakınsamasını ve lasso, uzlaşma ve paylaşım problemleri için kullanımını işler. Y. Nesterov [@nesterov2018, Bölüm 3], alt gradyan yöntemini ve pürüzsüz olmayan problemler için alt sınırları verir.
