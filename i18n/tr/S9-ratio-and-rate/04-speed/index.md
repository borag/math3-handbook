---
title: "Ne kadar hızlı? Hız, yol ve zaman"
source: content/S9-ratio-and-rate/04-speed/index.md
source_hash: "bd7fb630"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai ve Leo aynı okula gidiyor. Mai okula 1.2 km yürüyor ve yürüyüş 15 dakika sürüyor. Leo daha uzakta oturuyor ve 3 km'yi 12 dakikada bisikletle gidiyor. @fig:spd-opening, ikisinin de her 3 dakikada nerede olduğunu gösteriyor. Hangisi daha hızlı? Leo daha uzağa gidiyor ve daha az zaman harcıyor, o hâlde daha hızlı olmalı. Peki ne kadar daha hızlı? Leo 3 km'yi 20 dakikada ya da 40 dakikada gitseydi hangisi daha hızlı olurdu?

::: figure fig:spd-opening {fig=s9-spd-opening width=1}
Mai yürüyerek, Leo bisikletle okula gidiyor. Her nokta, arkadaşın 3, 6, 9 ve daha fazla dakika sonra nerede olduğunu aynı yol ölçeğiyle gösterir. Her 3 dakikada Mai 0.24 km, Leo 0.75 km gider.
:::

@fig:spd-opening içindeki noktalar arasındaki aralıklara bakın. Mai'nin bütün aralıkları 0.24 km, Leo'nun bütün aralıkları 0.75 km'dir. Bir aralık 3 dakikalık yoldur, bu yüzden Leo her 3 dakikada Mai'nin üç katından fazla yol gider. Bir birim zamanda alınan yol, birinin ne kadar hızlı gittiğini söyleyen sayıdır. Bu bölümde bu sayıya hız demeyi ve onu bir yolu ya da bir süreyi bulmak için kullanmayı öğreneceksiniz. Yolda hız değiştiğinde hızın ne anlama geldiğini ve bir yolculuğu grafik olarak nasıl çizeceğinizi de öğreneceksiniz.

::: note {for=teachers}
Bu bölüm hızı, Bölüm 3'teki birim oran olarak ele alır: sabit bir hızda, her birim zaman için bir yol. Sabit hızla yapılan bir yolculuk, Bölüm 1'deki gibi, tekrar eden bir gruptur (bir saat ve onun kilometreleri). Bu yüzden yol, hız ve zamanı birbirine bağlayan üç bağıntı ispatlanır ve üçgen yalnızca bir hatırlatma aracıdır. Yaygın hatalar inatçıdır. Öğrenciler 1 saat 30 dakikayı 1.30 saat diye yazar. km/sa'i m/s'ye çevirirken bölmeleri gereken yerde çarpar. Gidiş dönüş bir yolculuğun hızını iki hızın aritmetik ortalaması olarak bulur. Yol-zaman grafiğini yolun resmi gibi okur, böylece yukarı çıkan bir çizgiyi tepe sanar. Her hata için metinde bir Dikkat kutusu vardır. Öğrenciden her cevabı birimleriyle söylemesini ve mantıkla sınamasını isteyin. Wu [@wu2016], bir birimli oranın anlam kazanması için neden sabit bir hıza ihtiyaç olduğunu açıklar. Van de Walle, Karp ve Bay-Williams [@vandewalle2019], yolculuk grafikleriyle ilgili etkinlikler sunar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sabit hızın ne olduğunu söylemek ve hızı bir birim zamandaki yol olarak bulmak;
- yolu, zamanı ya da hızı diğer ikisinden bulmak ve her bağıntının neden doğru olduğunu söylemek;
- saat ve dakika cinsinden bir zamanı ondalık gösterim ya da saatin kesri olarak yazmak;
- bir hızı km/sa, m/s ve m/dk arasında çevirmek;
- farklı hızlarda parçaları olan bir yolculuğun ortalama hızını bulmak ve bunun genel olarak hızların aritmetik ortalaması olmadığını açıklamak;
- yol-zaman grafiğini çizmek ve okumak, ondan hızı bulmak ve iki yolcunun nerede karşılaştığını bulmak.

## Başlamadan önce

[[ratio|Oranlara]] ve tekrar eden grup fikrine (Bölüm 1), kilogram başına fiyat gibi birim başına birimli oranlara (Bölüm 3) ihtiyacınız var. Ondalık gösterimleri çarpmayı ve bölmeyi bilmeniz gerekir (S6, Bölüm 5 ve 6). Dakikaları saatin parçaları olarak yazmayı bilmeniz gerekir, örneğin 45 dakikayı saatin $\tfrac{3}{4}$'ü olarak (S2, Bölüm 11 ve S6, Bölüm 1). Ayrıca iki eksen üzerinde nokta işaretlemeyi ve bu noktalardan geçen bir doğru çizmeyi bilmeniz gerekir (S8, Bölüm 5 ve 6).
