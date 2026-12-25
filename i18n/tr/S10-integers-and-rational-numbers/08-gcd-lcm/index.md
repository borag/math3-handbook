---
title: En büyük ortak bölen ve en küçük ortak kat
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/index.md
source_hash: "73269349"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir zemin 18 birim uzunluğunda ve 12 birim genişliğindedir. Onu aynı büyüklükte kare karolarla kaplamak istiyorsunuz ve hiçbir karoyu kesmek istemiyorsunuz. Hangi karolar kullanılabilir ve en büyüğü hangisidir? Kenarı 4 olan bir karo, @fig:gcl-opening içinde gösterildiği gibi, 12 birimlik genişliğe uyar ama 18 birimlik uzunluğa uymaz. Bir karonun kenarı hem 18'i hem de 12'yi bölmelidir. Her iki sayıyı da bölen sayılar 1, 2, 3 ve 6'dır. Böylece en büyük karonun kenarı 6 olur ve zemini 6 karo kaplar.

::: figure fig:gcl-opening {fig=s10-gcl-opening width=0.9}
Solda: kenarı 6 olan karolar, 18 birime 12 birimlik zemini hiç kesme yapmadan kaplar. Sağda: kenarı 4 olan karolar genişliğe uyar ama uzunluğa uymaz ve bir şerit açıkta kalır.
:::

İşte ikinci bir soru. A otobüsü istasyondan her 4 dakikada bir, B otobüsü de her 6 dakikada bir kalkar. İkisi de 08:00'de kalkar. Bir sonraki sefer ne zaman birlikte kalkarlar? A otobüsünün kalkışları 08:00'den 4, 8, 12, 16, ... dakika sonra, B otobüsünün kalkışları ise 08:00'den 6, 12, 18, ... dakika sonradır. İki listede de yer alan ilk zaman 12'dir. Böylece bir dahaki sefere 08:12'de birlikte kalkarlar.

Birinci soru, iki sayıyı da bölen en büyük sayıyı sorar. İkinci soru ise her iki sayının da böldüğü en küçük sayıyı sorar. Bu bölüm bu sayılara ad verir, onları bulmanın üç yolunu gösterir ve bunları kesirler için kullanır.

::: note {for=teachers}
Bu bölüm, en büyük ortak böleni ve en küçük ortak katı listelerden yola çıkarak tanımlar. Böylece yöntemlere geçmeden önce anlam netleşir. Sonra bunları asal çarpanlara ayırma yoluyla (Bölüm 7), en son da Öklid'in çıkarma ve kalanlar yöntemiyle bulur. Öklid'in yöntemi, bilgisayarların kullandığı yöntemdir ve çarpanlara ayırma gerektirmez. $\operatorname{EBOB}(a, b) \times \operatorname{EKOK}(a, b) = a \times b$ eşitliği, üslere dayanan bir gerekçeyle verilir. Yaygın hatalar şunlardır: iki kavramı karıştırmak, en küçük ortak katın her zaman çarpım olduğunu düşünmek ve “aralarında asal” ifadesini “ikisi de asal” sanmaktır. Bu bölüm doğal sayılarla çalışır. Negatif sayılar için aynı fikirler sonraki kitaplarda ele alınır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki sayının ortak bölenlerini ve en büyük ortak bölenini bulmak, iki sayının aralarında asal olup olmadığına karar vermek;
- en büyük ortak bölen yardımıyla bir kesri en sade hâline getirmek;
- iki sayının ortak katlarını ve en küçük ortak katını bulmak ve bunu ortak payda bulmak için kullanmak;
- en büyük ortak böleni ve en küçük ortak katı asal çarpanlara ayırma yoluyla bulmak ve $\operatorname{EBOB}(a, b) \times \operatorname{EKOK}(a, b) = a \times b$ eşitliğini kullanmak;
- iki sayının en büyük ortak bölenini Öklid'in yöntemiyle bulmak.

## Başlamadan önce

Bölüm 7'deki [[factorization-into-primes|asal çarpanlara ayırma]] konusunu bilmeniz gerekir. Ayrıca önceki kitaplarda gördüğünüz bölenleri, katları, kalanlı bölmeyi ve denk kesirleri bilmeniz gerekir. Bu bölümde, metin başka bir şey söylemedikçe, “sayı” 0'dan büyük bir doğal sayı demektir.
