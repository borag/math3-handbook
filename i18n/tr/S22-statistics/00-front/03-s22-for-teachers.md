---
title: Aileler ve öğretmenler için bir not
source: content/S22-statistics/00-front/03-s22-for-teachers.md
source_hash: "6ab99823"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, 11 ve 12. sınıf öğrencileri, yani yaklaşık 16-18 yaşındaki öğrenciler içindir. Bölüm 8-10, Türkiye'deki 12. sınıf programının ötesine geçer. S21'in devamıdır. Öğrenciler olasılıkları çarpma kuralıyla ve koşullu olasılıkla hesaplayabilir, binom dağılımını bilir. S13'ten beri verileri grafiklerle, ortalamayla, ortancayla ve çeyreklerle anlatabilir. Bir örneklemden hesaplanan bir sayının kendisinin de rastgele olduğu fikriyle henüz karşılaşmadılar.

## Kitap ne öğretiyor

Kitap istatistiksel düşünmeyi üç adımda kurar: verinin nasıl üretildiği, bir örneklemin nasıl değiştiği ve bir etkinin, şansın onu açıklayamaması için ne kadar büyük olması gerektiği. Bölüm 1 bir çalışmanın tasarımını anlatır, çünkü hiçbir hesap yanlı bir örneklemden gelen veriyi ya da kontrol grubu olmayan bir çalışmayı düzeltemez. Bölüm 2-5 tek bir değişkeni anlatır: şeklini, merkezini, yayılımını ve birçok dağılım için bir model olan normal eğriyi. Bölüm 6 ve 7 iki değişkeni korelasyon katsayısı ve en küçük kareler doğrusuyla anlatır. Bölüm 8-10 kitabın merkezidir: örnekleme dağılımı, güven aralığı ve anlamlılık testi. Bölüm 11 sık yapılan hataları bir araya toplar.

Kitabın sonunda öğrenci bir oran ya da bir ortalama için güven aralığını hesaplayıp açıklayabilir, basit bir hipotezi test edebilir, bir en küçük kareler doğrusu uydurup onu değerlendirebilir.

## Bu düzeyde ispatlar

Kitaptaki önermelerin, S20'deki toplamların cebiri ve S21'deki olasılık bilgisiyle yapılmış tam ispatları vardır. Örnekler şunlardır: ortalamadan sapmaların toplamı 0'dır, korelasyon katsayısı $-1$ ile 1 arasındadır ve en küçük kareler doğrusu ortalamalar noktasından geçer. En küçük kareler doğrusu analiz kullanılmadan, tam kareye tamamlama ile bulunur. Bir örneklem oranının standart hatası için formül binom dağılımından gelir.

Üç temel bilgi ispatsız kullanılır ve metin bunu her seferinde söyler: normal eğrinin formülü, altındaki alanın 1 olması ve merkezî limit teoremi. Bölüm 9 ayrıca küçük örneklemler için t dağılımını ispatsız kullanır. Bunların ispatları analiz ve P1'deki olasılık bilgisini gerektirir. Kitap bunları tablolar ve simülasyonlarla kontrol eder, böylece öğrenciler onları kullanmadan önce geçerli olduklarını görür.

## Dört sık güçlük

### Neden olarak okunan korelasyon

Öğrenciler güçlü bir korelasyon görür ve bir değişkenin ötekinin nedeni olduğu sonucuna varır. Bölüm 1, bir neden-sonuç ilişkisini göstermenin en güvenilir yolunun neden rastgele atama yapılan bir deney olduğunu açıklar; Bölüm 6 ise karıştırıcı değişkenlerle bu konuya geri döner. Bir korelasyon her göründüğünde “bunu başka ne açıklayabilir?” diye sorun ve öğrencilerden üçüncü bir değişken söylemelerini isteyin.

### Hipotezin doğru olma olasılığı olarak okunan p-değeri

0.03 olan bir p-değeri, sıfır hipotezinin doğru olma şansının %3 olduğunu söylemez. Şunu söyler: sıfır hipotezi doğru olsaydı, en az veri kadar uç bir sonuç 100 denemede yaklaşık 3 kez ortaya çıkardı. Bölüm 10 doğru okumayı tek bir cümleyle verir ve öğrencilerden onu kendi sözleriyle tekrar etmelerini ister. Bu karışıklık, S21'deki $P(A \mid B)$ ile $P(B \mid A)$ arasındaki karışıklığın aynısıdır ve Bölüm 11 bu bağı tıbbi test örneğiyle gösterir.

### Yanlı örneklem

Öğrenciler büyük bir örnekleme güvenir. Oysa yanlı büyük bir örneklem, yanlış cevabı büyük bir kesinlikle verir. Bölüm 1 bunu iki milyondan fazla kişilik ünlü bir anketle gösterir. Bölüm 9 ve 10'un formülleri yalnızca rastgele örneklemler için geçerlidir ve “Kendinizi sınayın” soruları çoğu zaman önce verinin nasıl toplandığını sorar.

### İki standart sapma

Hesap makinelerinde standart sapma için, bölenleri $n$ ve $n - 1$ olan iki tuş vardır. Bölüm 3, bir listenin standart sapmasını $n$ böleniyle, bir evrenin tahmini için kullanılan örneklem standart sapması $s$'yi ise $n - 1$ böleniyle tanımlar. Öğrencilere, büyük örneklemlerde iki sayının birbirine yakın olduğunu, seçimin küçük örneklemlerde önem taşıdığını söyleyin.

## Kitabı sınıfta nasıl kullanmalı

Her bölümün beş ya da altı kısmı vardır ve her kısım iki ya da üç derse uyar. Her kısmın sonundaki “Kendinizi sınayın” soruları bir sonraki ders için kısa bir başlangıç oluşturur. Bir ve iki yıldızlı alıştırmalar herkes için pekiştirmedir. Üç yıldızlı olanlar birlikte çalışan bir gruba uygundur. Her bölümün sonundaki “Konuşalım” soruları ikili ya da sınıf içi bir tartışma içindir. Her bölüm, öğrencilerin başkalarına gösterebileceği, gerçek verilerle yapılan küçük bir projeyle biter.

İstatistik en iyi, öğrencilerin kendi topladığı verilerle öğrenilir. Bir sınıf Bölüm 2-7 için boylarını ve kulaç uzunluklarını ölçebilir, Bölüm 8 için madenî para atabilir, Bölüm 9 ve 10 için okulda küçük bir anket yapabilir. Bir hesap tablosu hesapları hızlandırır, rastgele sayı üretebildiği için simülasyonları da kolaylaştırır.
