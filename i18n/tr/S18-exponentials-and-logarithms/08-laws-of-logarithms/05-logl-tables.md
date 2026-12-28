---
title: Tablolar ve hesap cetvelleri
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/05-logl-tables.md
source_hash: "eccff041"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

350 yıl boyunca logaritmanın özellikleri günlük işlerin bir aracıydı. Denizciler, gökbilimciler, mühendisler ve bankacılar büyük sayıları bir tablo kitabıyla ya da bir cetvelle çarptı. Bu kısım bunu nasıl yaptıklarını gösteriyor.

## Toplayarak çarpmak

Çarpım kuralı bir çarpımı bir toplama dönüştürür: $\log(xy) = \log x + \log y$. Bir logaritma tablosu birçok sayının logaritmasını verir ve tablo tersinden de okunabilir. Böylece bir çarpım için üç adım gerekir:

1. $\log x$ ve $\log y$ değerlerini tabloda bulun.
2. Bunları toplayın.
3. Logaritması bu toplam olan sayıyı bulun.

Toplama, yazılı çarpmadan çok daha hızlıdır ve daha az hataya yol açar. Bölme yerine çıkarma, kök alma yerine bölme yaparız: $\log \sqrt[n]{x} = \frac{1}{n} \log x$.

## Kısa bir tablo neden yeter

Bir [[common-logarithm|onluk logaritma]] tablosunun yalnızca $1 \le x < 10$ sayılarının logaritmalarını vermesi yeter. Diğer her pozitif sayı, 1 ile 10 arasındaki bir sayının 10'un bir kuvvetiyle çarpımıdır. Çarpım kuralına göre bu sayının logaritması, bir tam sayı ile tablodaki bir logaritmanın toplamıdır:
$$ \log 28.6 = \log(10 \cdot 2.86) = 1 + \log 2.86 \approx 1 + 0.4564 = 1.4564. $$
Tam sayı basamakları sayar, ondalık kısmı tablo verir. Eski kitaplar tam sayıya karakteristik, ondalık kısma mantis der. 1'den küçük pozitif bir sayı için karakteristik negatiftir: $\log 0.0286 \approx -2 + 0.4564$. Briggs 10 tabanını bu nedenle seçti. Başka bir tabanda, örneğin 2 tabanında, 2.86 ile 28.6 sayılarının logaritmalarının ondalık kısımları farklı olurdu. @fig:logl-table böyle bir tablonun bir parçasını gösteriyor.

::: figure fig:logl-table {fig=s18-logl-table width=1}
Dört ondalık basamaklı bir onluk logaritma tablosunun bir parçası. 2.4 satırı ile 7 sütunu $\log 2.47 \approx 0.3927$ değerini verir. 2.8 satırı ile 6 sütunu $\log 2.86 \approx 0.4564$ değerini verir.
:::

::: example ex:logl-table-product (Tabloyla bir çarpım)
$2.47 \cdot 28.6$ çarpımını @fig:logl-table içindeki tabloyla hesaplayın.

Tablo $\log 2.47 \approx 0.3927$ ve $\log 28.6 \approx 1.4564$ değerlerini verir. Toplam $1.8491$ olur. Çarpım $10^{1.8491} = 10 \cdot 10^{0.8491}$ eder. Tam tablonun 7.0 satırı $\log 7.06 \approx 0.8488$ ve $\log 7.07 \approx 0.8494$ değerlerini verir, dolayısıyla $10^{0.8491} \approx 7.065$ olur. (Bu satır resimdeki tabloda yoktur.) Çarpım yaklaşık $70.65$'tir. Çarpımın tam değeri $70.642$'dir.
:::

::: example ex:logl-table-root (Tabloyla bir küpkök)
$\sqrt[3]{5}$ değerini hesaplayın.

Tablo $\log 5 \approx 0.6990$ verir. Bunun üçte biri $0.2330$ eder ve tablo $\log 1.71 \approx 0.2330$ verir. Böylece $\sqrt[3]{5} \approx 1.71$ olur. Kontrol edin: $1.71^3 \approx 5.000$.
:::

## Napier ve Briggs

İskoç toprak sahibi John Napier, ilk logaritma tablosunu 1614'te Latince adı Mirifici logarithmorum canonis descriptio olan bir kitapta yayımladı [@oconnor1998na]. Onun logaritmaları bugün kullandığımız hiçbir tabana göre değildi ve sayılar büyüdükçe küçülüyordu. Londra'da profesör olan Henry Briggs kitabı okudu ve 1615'te Napier ile görüşmek için Edinburgh'a gitti. Briggs 10 tabanını, Napier ise $\log 1 = 0$ koşulunu önerdi [@oconnor1999bg]. Bu ikisi birlikte $\log 10 = 1$ verir: bizim onluk logaritmamız budur. Napier 1617'de öldü. Aynı yıl Briggs 1'den 1000'e kadar olan sayıların logaritmalarını bastırdı. 1624'te Arithmetica logarithmica adlı kitabı, 1'den 20 000'e ve 90 000'den 100 000'e kadar olan sayıların logaritmalarını 14 ondalık basamakla verdi [@oconnor1999bg]. 1628'de Hollandalı matbaacı Adriaan Vlacq 20 000 ile 90 000 arasındaki boşluğu doldurdu. Bu çalışmaya dayanan tablolar üç yüzyıldan fazla kullanıldı.

## Gunter'in cetveli

Logaritmik bir ölçek, @sec:logl-product kısmındaki gibi her $x$ sayısını 1 işaretinden $k \log x$ uzaklığa yerleştirir. Bu ölçekte çarpım kuralı uzunluklar hakkında bir kurala dönüşür: 1'den $xy$'ye uzunluk, 1'den $x$'e uzunluk ile 1'den $y$'ye uzunluğun toplamıdır. 1620 dolaylarında İngiliz gökbilimci Edmund Gunter böyle bir ölçeği olan bir cetvel yaptı ve onu 1623'te anlattı [@oconnor2017gu]. Kullanıcı bir pergelle 1'den $y$'ye olan uzunluğu ölçer ve $x$ işaretine ekler (@fig:logl-gunter).

::: figure fig:logl-gunter {fig=s18-logl-gunter width=1}
$2 \cdot 3$ için Gunter'in yöntemi. Pergel 1'den 3'e olan uzunluğu alır ve 2 işaretine koyar. Uzunluğun ucu 6 işaretindedir, çünkü $\log 2 + \log 3 = \log 6$.
:::

## Hesap cetveli

İngiliz matematik öğretmeni William Oughtred iki logaritmik ölçeği yan yana koydu, böylece bir ölçek ötekinin üzerinde kayabiliyordu. Pergel gerekmiyordu. Richard Delamain 1630'da dairesel bir hesap cetvelini anlattı. Oughtred'in 1632 tarihli The Circles of Proportion adlı kitabı dairesel bir cetveli ve bir çift düz cetveli anlattı [@oconnor2017o]. İki adam fikrin kime ait olduğu konusunda uzun yıllar tartıştı.

Modern bir hesap cetvelinde sabit ölçek D ölçeği, kayan ölçek C ölçeğidir. İkisi de 1'den 10'a kadar uzanır. $x$ ile $y$'yi çarpmak için C ölçeğini, 1'i D ölçeğindeki $x$ işaretinin üstüne gelecek biçimde kaydırın. Sonra C ölçeğindeki $y$ işaretinin altında D ölçeğini okuyun (@fig:logl-slide).

::: figure fig:logl-slide {fig=s18-logl-slide width=1}
$2 \cdot 3.5 = 7$ için ayarlanmış bir hesap cetveli. C ölçeğinin (üstte) 1'i, D ölçeğinin (altta) 2'sinin üstündedir. C ölçeğinin 3.5'inin altında D ölçeği 7'yi gösterir. Aynı konumda cetvel $2 \cdot 2 = 4$, $2 \cdot 3 = 6$ ve $2 \cdot 4.5 = 9$ değerlerini de gösterir.
:::

::: proposition prop:logl-slide (Hesap cetveli çarpar)
Birimi $k$ olan iki ölçekte, C ölçeğinin 1 işaretini D ölçeğinin $x$ işaretine koyun. O zaman $xy \le 10$ olan her $y$ için C ölçeğinin $y$ işareti, D ölçeğinin $xy$ işaretindedir.
:::

::: proof
C ölçeğinin $y$ işareti, D ölçeğinin 1 işaretinden $k \log x + k \log y$ uzaklıktadır. Çarpım kuralına göre bu uzaklık $k \log(xy)$ olur ve bu, $xy$ işaretinin D ölçeğindeki konumudur.
:::

Bir hesap cetveli yaklaşık üç anlamlı basamak verir; ondalık noktanın yerini kullanıcı belirler. $20 \cdot 350$ için cetvel 7'yi gösterir ve kaba bir tahmin 7000 verir. Aynı ayar bölme de yapar: D ölçeği $3.5$'in altında $7$'yi gösterir, yani $\frac{7}{3.5} = 2$ olur ve bu, C ölçeğinin 1'inin altındaki sayıdır. Mühendisler hesap cetvellerini, elektronik hesap makineleri onların yerini alana kadar, 1970'lere dek kullandı. Bir hesap makinesi tablo kullanmaz ama programlarında yine logaritmanın özelliklerinden yararlanır.

::: check chk:logl-tables
1. @fig:logl-table içindeki tabloyla $\log 2.93$ ve $\log 0.0293$ değerlerini bulun.
2. Tabloyu kullanarak $\log 2.2 + \log 2.5$ toplamını hesaplayın. Toplamı $\log 5.5 \approx 0.7404$ ile karşılaştırın ve sonucu açıklayın.
3. Bir hesap cetvelinde C ölçeğinin 1'i, D ölçeğinin 3'ünün üstündedir. C ölçeğinin 2.5'inin altında D ölçeğinin hangi sayısı vardır?
4. Bir hesap cetvelinin ölçeği neden eşit aralıklı değildir, yani 1 ile 2 arasındaki uzaklık neden 9 ile 10 arasındakinden büyüktür?
:::
