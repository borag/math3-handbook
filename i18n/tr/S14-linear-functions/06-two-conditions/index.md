---
title: "Aynı anda iki koşul: denklem sistemleri"
source: content/S14-linear-functions/06-two-conditions/index.md
source_hash: "6dac221d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin elinde 10 puan kartı var. Bunların bir kısmı 2 puanlık, geri kalanı 5 puanlık ve hepsi birlikte 32 puan ediyor. Mai'nin her türden kaç kartı var? 2 puanlık kartların sayısına $x$, 5 puanlık kartların sayısına $y$ deyin. Birinci bilgi $x + y = 10$ denklemini verir. İkinci bilgi $2x + 5y = 32$ denklemini verir. İki denklemin grafikleri @fig:tcs-opening içindeki resimde.

::: figure fig:tcs-opening {fig=s14-tcs-opening width=0.6}
$x + y = 10$ ve $2x + 5y = 32$ denklemlerinin grafikleri. Her doğru, bir bilgiye uyan bütün ikilileri içerir. İki doğru tek bir noktada kesişir, $(6, 4)$ noktasında: 6 tane 2 puanlık ve 4 tane 5 puanlık kart.
:::

Her bilginin birçok çözümü vardır. Altı tane 2 puanlık ve dört tane 5 puanlık kart 10 kart eder, ama üç ve yedi de eder. $(6, 4)$ ve $(1, 6)$ ikililerinin ikisinin de değeri 32 puan, ama $(1, 6)$ yalnızca 7 karttır. İki bilgiye birden yalnızca bir ikili uyar: $(6, 4)$. Kontrol edin: $6 + 4 = 10$ ve $2 \times 6 + 5 \times 4 = 12 + 20 = 32$. Resimde bu ikili, iki doğrunun kesiştiği noktadır.

Birlikte sağlanması gereken iki denklem bir sistem oluşturur. Bu bölüm sistemleri ve çözümlerini tanımlıyor, onları tablolarla ve grafiklerle çözüyor. Ayrıca iki birinci dereceden denklemden oluşan bir sistemin ya tam olarak bir çözümü olduğunu ya hiç çözümü olmadığını ya da sonsuz sayıda çözümü olduğunu ispatlıyor. Sonra Bölüm 7 ve 8, tam çözümü her zaman bulan iki yöntem veriyor.

::: note {for=teachers}
Bölüm, iki bilinmeyenli iki birinci dereceden denklemden oluşan bir sistemi ve onun çözümünü, yani iki denklemi de sağlayan bir ikiliyi tanımlar. $x + y = s$, $ax + by = c$ sistemlerini bir tabloyla çözer ve $ax + by$ değerinin ilk doğru boyunca her adımda $a - b$ kadar değiştiğini ispatlar. Sonra çözümlerin iki grafiğin ortak noktaları olduğunu ispatlar ve sistemleri grafikle çözüp sonucu kontrol eder. Üçüncü kısım, eğimler farklıysa tam olarak bir çözüm olduğunu, doğrular paralelse hiç çözüm olmadığını, iki denklem de aynı doğruyu veriyorsa sonsuz sayıda çözüm olduğunu ispatlar. Ayrıca bir sistemin hiçbir zaman tam olarak iki çözümü olmadığını da ispatlar. Son kısım hikâyeleri sisteme dönüştürür. Sık görülen hatalar şunlardır: ikilinin yalnızca bir denklemde kontrol edilmesi, grafikten okunan yaklaşık bir noktanın tam çözüm sanılması ve $y$-kesenlerine bakmadan “eğimler aynı, o hâlde çözüm yok” denmesi. Öğrenciler ayrıca bir hikâyenin iki denkleminde birimleri karıştırır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki bilgiden iki denklemli bir sistem yazmak ve bir ikilinin bu sistemin çözümü olup olmadığını kontrol etmek;
- denklemlerden biri $x + y = s$ olduğunda bir sistemi tabloyla çözmek;
- bir sistemi grafikle çözmek ve noktayı iki denklemde de kontrol etmek;
- grafikten okunan bir noktanın neden yanlış olabileceğini ve grafiğin ne zaman yalnızca bir tahmin verdiğini açıklamak;
- eğimlere ve $y$-kesenlerine bakarak bir sistemin tek bir çözümü mü, hiç çözümü mü, yoksa sonsuz sayıda çözümü mü olduğuna karar vermek;
- iki birinci dereceden denklemden oluşan bir sistemin neden hiçbir zaman tam olarak iki çözümü olmadığını açıklamak;
- iki bilinmeyenli bir hikâyeyi sisteme dönüştürmek, çözmek ve cevabı hikâyede kontrol etmek.

## Başlamadan önce

Bölüm 3'ten $px + qy = r$ biçimindeki [[linear-equation-in-two-variables|iki bilinmeyenli birinci dereceden denklemleri]] ve böyle bir denklemin grafiğinin bir doğru olduğunu bilmeniz gerekir. Ayrıca $y = mx + b$ [[slope-intercept-form|biçimini]], [[slope-of-line|eğimi]] ve [[y-intercept|y-kesenini]] bilmeniz gerekir. Bölüm 4'ten, iki farklı noktadan tam olarak bir doğrunun geçtiğini bilmeniz gerekir. Bölüm 5'ten, düşey olmayan iki farklı doğrunun ancak ve ancak eğimleri aynıysa paralel olduğunu söyleyen teorem gerekir. S11'den bir denklemin [[solution|çözümünü]] ve tek bilinmeyenli [[linear-equation|birinci dereceden denklemleri]] çözen adımları bilmeniz gerekir.
