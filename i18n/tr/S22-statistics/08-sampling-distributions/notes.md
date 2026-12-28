---
title: Notlar
source: content/S22-statistics/08-sampling-distributions/notes.md
source_hash: "5e9a661d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Abraham de Moivre (1667-1754), Londra'da yaşayan Fransız bir matematikçiydi. 13 Kasım 1733 tarihli Latince bir broşürde, bir paranın çok sayıda atışı için binom dağılımının, bugün normal eğri dediğimiz bir eğriye yakın olduğunu gösterdi [@oconnor2004m]. Bu, normal eğrinin bir yaklaşım olarak ilk kullanımıdır. Sonucu, olasılık üzerine yazdığı kitabın sonraki basımlarında İngilizce olarak yayımladı [@demoivre1756]. Bu bölümün diliyle söylersek, $n$ atışta gelen turaların $X$ sayısının, $n$ büyük olduğunda normal biçimli bir dağılıma sahip olduğunu buldu.

Pierre-Simon Laplace (1749-1827), 1812'de Théorie analytique des probabilités adlı kitabını yazdı [@laplace1812; @oconnor1999la]. Çok sayıda küçük gözlem hatasının toplamlarını inceledi ve normal biçimi bu toplamlarda da buldu. Teoremin kesin koşulları daha sonra geldi. Fischer bu tarihi Laplace'tan modern olasılık teorisine kadar anlatır [@fischer2011].

1908'de Student takma adıyla yazan William Gosset, normal bir evrenden alınan küçük örneklemler için bir istatistiğin kesin örnekleme dağılımını buldu [@student1908]. Hikâyenin bu kısmını Bölüm 9 anlatır.

## Buradan nereye

Bölüm 9, @prop:sdi-95 önermesini tersine çevirir. Bütün örneklemlerin %95'inde $\hat{p}$ ile $p$ arasındaki fark en çok $1.96\operatorname{SE}$ ise, bütün örneklemlerin %95'inde $p$ ile $\hat{p}$ arasındaki fark da en çok $1.96\operatorname{SE}$ olur. Bu, güven aralığını verir. Bölüm 10, bir örneklem sonucunun, iddia edilen bir değerden standart hata cinsinden ne kadar uzak olduğunu sorar. İki bölüm de bu bölümdeki standart hataya ihtiyaç duyar. P1, bir toplamın varyansıyla ilgili kuralı ve büyük sayılar yasasını genel rastgele değişkenler için ispatlar. Merkezî limit teoremini de moment üreten fonksiyonlarla ilgili iki sonuçtan elde eder; P3 bu teoremi eksiksiz ispatlar.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007], standart hatayı bir kutu modeliyle açıklar: evren, biletlerle dolu bir kutudur ve bir örneklem, kutudan yapılan çekilişlerden oluşur. Karekök kuralı üzerine alıştırmaları iyi bir alıştırma kaynağıdır. Diez, Çetinkaya-Rundel ve Barr [@diez2019], $\hat{p}$ değerinin örnekleme dağılımını, Kısım 2'deki gibi simülasyonla kurar ve 10 başarı ile 10 başarısızlık kuralını verir. Stigler [@stigler1986], normal yaklaşımın tarihini de Moivre'dan Laplace'a ve sonrasına kadar anlatır.
