---
title: Aileler ve öğretmenler için bir not
source: content/S19-trigonometry/00-front/03-s19-for-teachers.md
source_hash: "9d3c0574"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, okulun onuncu ve on birinci yıllarındaki, yaklaşık 15 ile 17 yaşındaki öğrenciler içindir. S16 ve S17'nin devamıdır. Öğrenciler benzer üçgenler hakkındaki önermeleri ispatlayabilir, Pisagor bağıntısını kullanabilir, bir fonksiyonun grafiğini öteleyebilir, uzatabilir ve ters çevirebilir. Henüz bir açıyla bir fonksiyonun girdisi olarak karşılaşmamışlardır.

## Kitap ne öğretiyor

Kitap dik üçgenle başlar ve bütün gerçek sayılar üzerinde tanımlı fonksiyonlarla biter. Bölüm 1 ve 2 bir dar açının sinüsünü, kosinüsünü ve tanjantını kenarların oranı olarak tanımlar ve bu oranların yalnızca açıya bağlı olduğunu ispatlar. Bölüm 3 ve 4 bunları yükseklikleri ve uzaklıkları ölçmek için kullanır ve sinüs teoremi ile kosinüs teoremi yardımıyla her üçgeni çözer. Bölüm 5 ile 7 tanımları birim çember ile bütün açılara genişletir, radyanı tanıtır ve dalga grafiklerini çizer. Bölüm 8 ile 10 özdeşlikleri ispatlar; bunların merkezinde toplam formülleri vardır. Bölüm 11 ve 12 fonksiyonları tersine çalıştırır ve denklemleri çözer.

Kitabın sonunda öğrenci, her üçgeni, onu belirleyen üç elemanından çözebilir. Öğrenci ayrıca sinüs ve kosinüs için toplam formüllerini ispatlayabilir ve temel trigonometrik denklemlerin bütün çözümlerini bulabilir.

## Bu düzeyde ispatlar

Kitaptaki her önermenin eksiksiz bir ispatı vardır. İlk dört bölümdeki ispatlar benzer üçgenleri, alanları ve Pisagor bağıntısını kullanır. Bölüm 5'ten itibaren birim çember üzerindeki $(\cos\theta, \sin\theta)$ noktası ispatları taşır ve S16'daki uzaklık formülü, açılar hakkındaki bir önermeyi bir hesaba dönüştürür. Bölüm 9'daki toplam formüllerinin ispatı kitabın doruk noktasıdır. Tek bir fikre dayanır: merkez etrafındaki bir dönme, bir kirişin uzunluğunu değiştirmez.

Kitap analiz kullanmaz. $0 < x < \frac{\pi}{2}$ için $\sin x < x < \tan x$ eşitsizliği Bölüm 6'da alanlarla ispatlanır. Notlar, $\frac{\sin x}{x} \to 1$ limitini sonraki kitapların konusu olarak gösterir.

## Dört sık güçlük

### Hesap makinesinde derece ve radyan

Yanlış kipteki bir hesap makinesi uyarı vermeden yanlış değer verir: radyan kipinde $\sin$ tuşuna ve sonra 30'a basmak yaklaşık $-0.988$ verir. Öğrenciler bu hatayla Bölüm 1'de bir kez karşılaşır ve sonra unutur. Her dersin başında kipi, $\sin 30^\circ = \frac{1}{2}$ ya da $\sin \frac{\pi}{2} = 1$ gibi bilinen bir değerle kontrol etmelerini isteyin. Bölüm 6'dan itibaren derece işareti olmayan bir açı radyan cinsindedir.

### $\sin(a + b)$ ifadesini $\sin a + \sin b$ diye yazmak

Bu, S15 ve S17'deki hatanın yeni bir biçimidir: öğrenci her parantezi “açar”. Tek bir örnek bunu giderir: $\sin(30^\circ + 60^\circ) = \sin 90^\circ = 1$, ama $\sin 30^\circ + \sin 60^\circ = \frac{1 + \sqrt{3}}{2} \approx 1.37$. Bölüm 9 bu örnekle başlar. Öğrencilerden her yeni formülü, değerlerini bildikleri iki açıyla denemelerini isteyin.

### $\sin^{-1} x$ ifadesini $\frac{1}{\sin x}$ diye okumak

$\sin^2 x$ içindeki üs bir kare anlamına gelir, bu yüzden öğrenciler $-1$ üssünün bir çarpmaya göre ters anlamına geldiğini bekler. Bu kitapta ters fonksiyon $\arcsin x$ diye yazılır ve $\sin^{-1} x$ gösterimi yalnızca Bölüm 11'de, hesap makinesi tuşlarının etiketi olarak geçer. S17'de olduğu gibi, bir ters fonksiyon fonksiyonu geri alır çarpmaya göre ters ise yeni bir fonksiyondur. Bir sayıyla kontrol edin: $\arcsin 1 = \frac{\pi}{2}$, ama $\frac{1}{\sin 1} \approx 1.19$.

### İlk periyodun dışında kaybolan çözümler ve KKA durumunun iki üçgeni

Bir hesap makinesi sinüsün her değeri için tek bir açı verir. $\sin x = \frac{1}{2}$ gibi bir denklemin sonsuz çoklukta çözümü vardır ve bunlardan ikisi $0$ ile $2\pi$ arasındadır. Bölüm 12, öğrencilerin kaç çözüm bekleyeceklerini görmesi için hesaptan önce grafiğin ve $y = \frac{1}{2}$ doğrusunun kabaca çizilmesini ister. Aynı hata Bölüm 4'te de görülür: iki kenar ve bunlardan birinin karşısındaki bir açı iki üçgen verebilir, çünkü $0^\circ$ ile $180^\circ$ arasındaki iki açının sinüsü aynıdır. Öğrencilerden hesaplamadan önce iki üçgeni pergelle çizmelerini isteyin.

## Kitabı sınıfta nasıl kullanmalı

Her bölümde dört ya da beş kısım vardır ve her kısım iki ya da üç derse uygundur. Her kısmın sonundaki “Kendinizi sınayın” soruları, bir sonraki ders için kısa bir başlangıç oluşturur. Bir ve iki yıldızlı alıştırmalar herkes için pekiştirmedir. Üç yıldızlı olanlar birlikte çalışan bir gruba uygundur. Her bölümün sonundaki “Konuşalım” soruları ikili ya da sınıf tartışması içindir ve her bölüm, öğrencilerin başkalarına gösterebileceği küçük bir projeyle biter.

Bölüm 3 sınıf dışında çalışmak için iyi bir yerdir. Bir cetvele yapıştırılmış ve ipi sarkan bir açıölçer, yükselme açılarını ölçmeye yeter. Bir okul binası ya da bir ağaç, şerit metreyle kontrol edilecek bir yükseklik sağlar.
