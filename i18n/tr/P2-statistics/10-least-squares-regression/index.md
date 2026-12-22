---
title: "En küçük kareler regresyonu"
source: content/P2-statistics/10-least-squares-regression/index.md
source_hash: "78e3d323"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzun boylu babaların oğulları da çoğunlukla uzun boyludur, ama en uzun babaların oğulları ortalamada babalarından daha kısadır. Francis Galton bunu 1886'da 928 yetişkin çocuğun ve ebeveynlerinin boyları üzerinde buldu ve ona ortalamaya doğru gerileme dedi [@galton1886]. @fig:ols-opening bu etkiyi simüle edilmiş verilerde gösteriyor. Noktalar bulutu bir elipstir. Kesikli doğru elipsin uzun ekseni boyunca uzanır. Düz çizgiyle çizilen doğru, yani en küçük kareler doğrusu, daha yataydır: babaların her boyu için oğulların ortalama boyunu verir.

::: figure fig:ols-opening {fig=p2-ols-opening width=1}
Korelasyonu 0.5 olan 150 simüle edilmiş baba ve oğul çiftinin santimetre cinsinden boyları. Kesikli standart sapma doğrusunun (SS doğrusu) eğimi $\frac{s_y}{s_x} = 1.12$'dir. En küçük kareler doğrusunun eğimi $r\frac{s_y}{s_x} = 0.59$'dur, bu yüzden bir oğul ortalamada ortalamaya babasından daha yakındır.
:::

A1, en küçük kareler doğrusunu bir doğrusal cebir problemi olarak buldu: yanıt vektörünü bir matrisin sütun uzayı üzerine izdüşürün (@prop:lsq-projection, @def:regression-line). Bu bölüm hatalar için bir model ekler. Yanıtlar rastgele olduğunda, uydurulan katsayılar birer kestiricidir. Bunların bir beklenen değeri ve bir kovaryans matrisi vardır ve normal hatalarla dağılımları kesindir. Bu dağılımlar standart hataları, katsayılar için aralıkları ve yeni bir yanıt için aralıkları verir.

Bir uyum, verisi kadar iyidir. Bölümün orta kısımları, tek bir noktanın doğruyu nasıl kaydırabileceğini, böyle noktaların şapka değerleri ve Cook uzaklığı ile nasıl bulunacağını ve yüksek bir $R^2$'nin neden hiçbir şeyi kanıtlamadığını gösterir. Korelasyonlu sütunlar katsayıları kararsız yapar ve ridge regresyonu küçük bir yanlılık karşılığında varyansta büyük bir düşüş sağlar. Çapraz doğrulama farklı büyüklükteki modeller arasında seçim yapar ve şapka değerlerini kullanan bir formül bunun maliyetini tek bir uyuma indirir. Son kısım, bir programın en küçük kareler problemlerini neden normal denklemlerle değil bir QR ayrışımı ile çözmesi gerektiğini açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tasarım matrisiyle, polinom terimleri, gösterge sütunları ve etkileşimler dahil, bir doğrusal regresyon modeli yazmak;
- en küçük kareler kestiricisini türetmek ve uyum değerlerini ve artıkları hesaplamak için şapka matrisini kullanmak;
- kestiricinin beklenen değerini ve kovaryans matrisini hesaplamak ve $s^2$'nin yansız olduğunu göstermek;
- hatalar normal olduğunda kestiricinin normal ve $s^2$'den bağımsız olduğunu ispatlamak ve bir katsayı, ortalama yanıt ve yeni bir yanıt için $t$ aralıkları vermek;
- artık grafikleri, şapka değerleri, standartlaştırılmış artıklar ve Cook uzaklığı ile alışılmadık noktaları bulmak;
- doğrusal bağlantıyı varyans şişirme faktörleriyle ölçmek ve ridge regresyonunun yanlılığını ve varyansını açıklamak;
- tek bir uyumdan hesaplanan birini dışarıda bırakan çapraz doğrulama ile bir model seçmek;
- Go'da Householder QR ile bir regresyon hesaplamak ve normal denklemlerdeki basamak kaybını açıklamak.

## Ön koşullar

A1'den en küçük kareleri ve normal denklemleri bilmeniz gerekir (@thm:normal-equations, @thm:ata-invertible, @thm:least-squares-unique, @prop:lsq-projection). Ayrıca izdüşüm matrislerini (@def:orthogonal-projection, @prop:orth-projection-matrix), regresyon doğrusunu (@def:regression-line, @prop:regression-line), Householder yansımalarıyla QR ayrışımını (@thm:least-squares-qr, @alg:householder-qr), tekil değer ayrışımını (@thm:svd) ve koşul sayısını (@def:condition-number) bilmeniz gerekir. Bölüm 2'den normal vektörleri ve izdüşümlerini (@thm:sdist-mvn-affine, @thm:sdist-projection-chi-squared) ve $t$ dağılımını (@def:sdist-t) bilmeniz gerekir. Bölüm 3'ten yanlılığı ve hata kareler ortalamasını (@def:pest-bias, @def:pest-mse, @thm:pest-bias-variance) bilmeniz gerekir. P1'den [[confidence-interval|güven aralığı]] ve [[standard-error|standart hata]] fikrini bilmeniz gerekir.
