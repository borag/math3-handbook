---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/10-max-min/notes.md
source_hash: "a1d872e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümdeki en eski en büyük değer problemi, MÖ 300 dolayında yazılan Öklid'in Elemanlar adlı eserindedir. Öklid, VI. Kitap 27. Önerme'de bir doğru parçasının bir bölümü üzerine kurulabilen şekilleri karşılaştırır. Doğru parçasının yarısı üzerindeki kare, bu türden en büyük dikdörtgendir [@joyce1996vi27]. Bizim sözlerimizle: $x(s - x)$ biçimindeki bütün çarpımlar içinde en büyüğü $\frac{s}{2} \cdot \frac{s}{2}$ çarpımıdır. @exr:mm-euclid bunu bu bölümün yöntemleriyle ispatlar. Öklid'in sayılar için harfleri ve grafikleri yoktu. O, şekillerin alanlarını karşılaştırdı.

Fransa'da avukat olan Pierre de Fermat, 1620'li yılların ikinci yarısında Bordeaux'ya taşındı ve orada en büyük ve en küçük değerler üzerinde önemli çalışmalar yaptı. Daha sonra “En Büyük ve En Küçük Değerleri ve Eğrilere Teğetleri Belirleme Yöntemi” adlı metni Paris'teki matematikçilere ulaştı. René Descartes yönteme saldırdı ve Desargues'dan hakemlik yapmasını istedi. Fermat haklı çıktı ve Descartes bunu kabul etti [@oconnor2002f]. Fermat'nın fikri yalnızca ikinci dereceden fonksiyonlar için değil, birçok fonksiyon için işe yarar. Bu fikir, analizin türevine doğru atılan ilk adımdır.

## Buradan nereye

Bir parabolün tepe noktası, grafiğin bir anlığına yatay olduğu yerdir. Analiz (N1 cildi) bunu türevle kesin hâle getirir: bir aralığın içindeki en büyük ya da en küçük değerde türev 0'dır. $ax^2 + bx + c$ için türev $2ax + b$'dir ve $x = -\frac{b}{2a}$ noktasında 0 olur. Bu, bizim tepe noktamızdır.

@prop:mm-mean içindeki eşitsizlik, aritmetik ortalama ile bir çarpımın kökü arasındaki genel bir eşitsizliğin iki sayı için olan hâlidir. Bu genel eşitsizlik, istenen sayıda pozitif sayı için geçerlidir. @exr:mm-cauchy içindeki eşitsizliğin de, istenen sayıda ikili için genel bir biçimi vardır. Bölüm 12 diskriminantı yeniden kullanır: bir doğru ile bir parabol iki noktada buluşur, bir noktada buluşur ya da hiç buluşmaz.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], ikinci dereceden bir fonksiyonun en küçük değerini tam kareye tamamlama ile bulur ve bunu birkaç problemde kullanır. Rusczyk [@rusczyk2007], ikinci dereceden fonksiyonların en büyük ve en küçük değerlerini @prop:mm-mean içindeki eşitsizlikle birlikte ele alır. Jacobs [@jacobs1979] çit, atılan cisim ve fiyat problemleri verir. 9. sınıf için yazılmış Japon kitabı [@kodaira1992b], $y = ax^2$ fonksiyonunu ve değerlerinin değişimini inceler.
