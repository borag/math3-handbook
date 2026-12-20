---
title: "Düzlemde bölgeler: birinci dereceden eşitsizlikler"
source: content/S14-linear-functions/11-half-planes/index.md
source_hash: "bd50efc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul kulübü en fazla 20 harcayabilir. Bir kalem 2, bir defter 5 tutuyor. Kulüp $x$ kalem ve $y$ defter alıyor, yani $2x + 5y$ harcıyor ve $2x + 5y \leq 20$ olmalı. Beş kalem ile iki defter tam 20 tutar, bu yüzden alınabilir. Üç kalem ile üç defter 21 tutar, bu yüzden alınamaz. Bölüm 10'da her tarife bir doğruydu. Burada tek bir eşitsizlik bir bölgenin tamamını verir ve @fig:hpl-opening bunu gösteriyor.

::: figure fig:hpl-opening {fig=s14-hpl-opening width=0.6}
En fazla 20 tutan kalem sayısı $x$ ve defter sayısı $y$ ikilileri. $2x + 5y = 20$ doğrusu $(10, 0)$ ve $(0, 4)$ noktalarından geçer. Kulübün alabileceği 29 doğal sayı ikilisi, doğrunun altındaki boyalı üçgenin içindeki noktalar ile doğrunun ve eksenlerin üzerindeki noktalardır.
:::

Alınabilecek bütün ikililer $2x + 5y = 20$ doğrusunun bir yanındadır. Bu bölümde, iki bilinmeyenli birinci dereceden bir eşitsizliğin çözümlerinin her zaman bir doğrunun bir yanındaki noktalar olduğunu ispatlıyoruz. Sonra birkaç eşitsizliği birleştiriyoruz ve bir hikâyedeki en iyi planı seçmek için bölgeleri kullanıyoruz.

::: note {for=teachers}
Bölüm yarı düzlemi ve sınır doğrusunu tanımlar ve $y > mx + b$ eşitsizliğinin çözümlerinin $y = mx + b$ doğrusunun üstündeki noktalar olduğunu ispatlar. İkinci kısım, her $px + qy < r$ eşitsizliğini bu biçime getirir; bunu yaparken S11'deki negatif bir sayıya bölmenin eşitsizliği ters çevirdiği kuralı kullanır ve deneme noktasını gerekçelendirir. Üçüncü kısım birkaç eşitsizliği aynı anda ele alır: bölge yarı düzlemlerin ortak parçasıdır, köşeleri iki denklemli sistemlerin çözümleridir ve bölge, kendi içindeki herhangi iki noktanın orta noktasını da içerir. Son kısım bir hikâyedeki en iyi planı bir köşede bulur. Sık görülen hatalar şunlardır: katı bir eşitsizlik için kesiksiz bir kenar, sınırın üzerinde bir deneme noktası, ters çevrilmemiş bir işaret ve koordinatları doğal sayı olmayan bir köşe.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktanın iki bilinmeyenli birinci dereceden bir eşitsizliğin çözümü olup olmadığına karar vermek;
- birinci dereceden bir eşitsizliğin yarı düzlemini, kesiksiz ya da kesikli sınır doğrusuyla çizmek;
- sınır doğrusunun hangi yanının seçileceğine deneme noktasıyla karar vermek;
- iki ya da daha fazla eşitsizliğin bölgesini çizmek ve köşelerini bulmak;
- bir hikâye için eşitsizlikler yazmak ve bölgenin bir köşesinde en iyi seçimi bulmak.

## Başlamadan önce

S11'den bir [[inequality|eşitsizlik]] ile onun [[solution-set|çözüm kümesi]]ni bilmeniz, bir [[linear-inequality|birinci dereceden eşitsizlik]] çözebilmeniz gerekir; negatif bir sayıyla çarpmanın ya da bölmenin eşitsizliği ters çevirdiği kuralı da bilmelisiniz. S10'dan [[coordinate-plane|koordinat düzlemi]]ni bilmeniz gerekir. Bölüm 3'ten [[slope-intercept-form|eğim-kesişim biçimi]]ni ve bir [[linear-equation-in-two-variables|iki bilinmeyenli birinci dereceden denklem]]in grafiğini bilmeniz gerekir. Bölüm 6, 7 ve 8'den [[system-of-equations|iki denklemli bir sistem]] çözmeyi bilmeniz gerekir.
