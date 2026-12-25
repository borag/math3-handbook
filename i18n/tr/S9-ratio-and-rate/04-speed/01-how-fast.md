---
title: Ne kadar hızlı?
source: content/S9-ratio-and-rate/04-speed/01-how-fast.md
source_hash: "0f8cdf33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki koşucu bir pistte antrenman yapıyor. Mai 800 m'yi 4 dakikada koşuyor. Leo 1500 m'yi 6 dakikada koşuyor. Hangisi daha hızlı koşuyor? Bu soru @fig:spd-opening ile gösterilen sorudan daha zor. Leo daha uzağa gidiyor ama daha çok zaman da harcıyor. Süreler farklı olduğu için yollar karşılaştırılamaz, yollar farklı olduğu için de süreler karşılaştırılamaz.

Çıkış yolu, iki koşucuyu aynı sürede karşılaştırmaktır. Bir dakika alın. Mai eşit tempoyla koşuyorsa her dakikada $800 \div 4 = 200$ m koşar. Leo her dakikada $1500 \div 6 = 250$ m koşar. Şimdi süreler aynı, yani bir dakika, ve Leo bu sürede daha uzağa gidiyor. Demek ki Leo daha hızlı.

## Birim oran olarak hız

Mai ile Leo'nun temposu eşittir: her dakika diğer dakikalarla aynıdır. @fig:spd-steady, her saatte 60 km giden bir arabayı çift sayı doğrusu olarak gösteriyor. Alt alta duran her sayı çifti yolculuğun bir anına aittir.

::: figure fig:spd-steady {fig=s9-spd-steady width=1}
60 km/sa sabit hızla giden bir araba. 1, 2 ve 3 saat sonra 60, 120 ve 180 km yol almıştır. Her çift $1 : 60$ oranındadır. Bir saatlik çift işaretlenmiştir.
:::

@fig:spd-steady içindeki süreler ve yollar $1 : 60$ oranındadır. Her saat, Bölüm 1'deki gibi, tekrar eden 1 saatlik ve 60 km'lik bir gruptur. Sabit hızdan kastettiğimiz budur.

::: definition def:spd-speed (Hız) {lean="none: school language for motion at a constant rate; the hidden layer states the facts about the numbers"}
Bir şey, yolculuğun her parçasında süre ile yol aynı oranda kalıyorsa **sabit hız**la hareket eder: eşit sürelerde eşit yollar alır. Bu durumda onun **hız**ı, bir zaman biriminde aldığı yoldur.
:::

Demek ki hız, Bölüm 3'teki gibi bir [[unit-rate|birim orandır]]: bir zaman birimi için yolun zamana [[rate|birimli oranıdır]]. Hızı, yol birimi, bir eğik çizgi ve zaman birimiyle yazarız. Araba her saatte 60 km gidiyor, bu yüzden hızı 60 km/sa olur ve “saatte 60 kilometre” diye okunur. “Saatte” sözü “her saatte” ya da “her saat için” demektir. Mai her dakikada 200 m koşuyor, bu yüzden hızı 200 m/dk'dır ve “dakikada 200 metre” diye okunur.

::: example ex:spd-speeds (Sabit hızlar)
- @fig:spd-opening içinde Mai her 3 dakikada 0.24 km yürüyor. 15 dakikada böyle 5 aralık vardır ve Mai 1.2 km yol alır. Bir dakikada $1.2 \div 15 = 0.08$ km, yani 80 m gider. Hızı 80 m/dk'dır.
- Leo 12 dakikada 3 km bisiklet sürüyor. Bir dakikada $3 \div 12 = 0.25$ km, yani 250 m gider. Hızı 250 m/dk'dır.
- Ses havada her saniyede yaklaşık 340 m gider. Hızı yaklaşık 340 m/s'dir ve “saniyede 340 metre” diye okunur.
:::

Gerçek yolculukların çoğu sabit değildir. Otobüs virajlarda yavaşlar, duraklarda yolcu almak için durur. @fig:spd-not-steady aynı beş dakikada bir arabayı ve bir otobüsü gösteriyor.

::: figure fig:spd-not-steady {fig=s9-spd-not-steady width=1}
Bir arabanın ve bir otobüsün her dakikadan sonra bulunduğu yerler, aynı ölçekle. Arabanın aralıkları eşittir: her dakikada 1 km gider. Otobüsün aralıkları eşit değildir ve ikinci dakikada hiç ilerlemez.
:::

::: example ex:spd-bus (Sabit olmayan bir yolculuk)
@fig:spd-not-steady içindeki beş dakikada otobüs 0.5, 0, 0.8, 0.3 ve 0.8 km gidiyor. Eşit sürelerde farklı yollar alıyor, bu yüzden otobüs sabit hızla hareket etmiyor. Otobüs için “bir dakikadaki yol”un tek bir cevabı yoktur. @sec:average-speed kısmında böyle bir yolculuk için hangi hızın verileceğini görürsünüz.
:::

## Hızlı olan daha uzağa gider ve daha erken varır

Leo'nun hızı daha büyükse Leo'nun Mai'den daha hızlı olduğunu söyleriz: her zaman biriminde daha uzağa gider. Aşağıdaki önerme, bunun insanların günlük hayatta karşılaştırma yaptığı iki yolla uyuştuğunu gösteriyor.

::: proposition prop:spd-faster (Hızlı olan daha uzağa gider ve daha erken varır)
Mai ve Leo sabit hızlarla hareket ediyor ve Leo'nun hızı Mai'nin hızından büyük. O zaman Leo her sürede Mai'den daha uzağa gider. Ayrıca her yol için Leo'nun ihtiyacı olan süre Mai'nin ihtiyacı olan süreden azdır.
:::

::: proof
Zaman birimi olarak dakikayı alın. 7 gibi doğal sayıda dakikada her biri, bir dakikalık yolunun 7 grubunu alır (@prop:rat-groups). Büyük bir sayının yedi grubu, küçük bir sayının yedi grubundan fazladır, bu yüzden Leo daha uzağa gider. Bir dakikanın bir parçası için gerekçe aynıdır. Sabit hızda bir dakikanın üçte biri, bir dakikalık yolun üçte birini verir ve büyük yolun üçte biri daha büyüktür. Böylece her sürede Leo daha uzağa gider.

Şimdi ikisi de kapıdan okula kadar olduğu gibi aynı yolu gitsin. Mai'nin okula vardığı ana bakın. O ana kadar Leo, Mai'den daha uzağa gitmiştir, yani okulu çoktan geçmiştir. Demek ki Leo oraya önce vardı: daha az süreye ihtiyacı var.
:::

## Bir hızı bulmak

Bir hızı bulmak için bir zaman birimindeki yolu bulun. İki hareketli için de aynı zaman birimini ve aynı yol birimini kullanın, yoksa sayılar karşılaştırılamaz.

::: example ex:spd-compare (Hangisi daha hızlı?)
Bir tren sabit hızla 3 saatte 270 km gidiyor. Bir otobüs sabit hızla 4 saatte 340 km gidiyor. Hangisi daha hızlı?

Adım 1. Her birinin yolunu ve süresini yazın. Tren 3 saatte 270 km gidiyor. Otobüs 4 saatte 340 km gidiyor.

Adım 2. Yolu zaman birimi sayısına bölün. Tren her saatte $270 \div 3 = 90$ km gidiyor. Otobüs her saatte $340 \div 4 = 85$ km gidiyor.

Adım 3. Hızları birimleriyle karşılaştırın. Tren 90 km/sa, otobüs 85 km/sa hızla gidiyor, bu yüzden tren daha hızlı. Kontrol edin: 3 saatte otobüs $3 \times 85 = 255$ km gider ve bu, trenin 270 km'sinden azdır.
:::

::: pitfall pit:spd-farther (Daha uzun yol, daha yüksek hız demek değildir)
Mai'nin babası işe 20 km araba kullanıyor. Leo okula 3 km bisiklet sürüyor. Leo “Demek ki araba daha hızlı” diyor. Yollar bunu ispatlamaz: sürüş yoğun trafikte 2 saat sürdüyse araba 10 km/sa hızla gitmiştir. Aynı şekilde daha kısa bir süre de tek başına daha yüksek bir hızı ispatlamaz. Bir hız için iki sayıya da ihtiyaç vardır: yola ve süreye.
:::

::: check chk:spd-how-fast
1. Bir bisikletçi sabit hızla 3 saatte 45 km gidiyor. Hızı km/sa cinsinden bulun.
2. Bir kaplumbağa eşit tempoyla 4 dakikada 12 m yürüyor. Hızını m/dk cinsinden bulun.
3. A koşucusu 400 m'yi 2 dakikada koşuyor. B koşucusu 1000 m'yi 4 dakikada koşuyor. İkisi de eşit tempoyla koşuyor. Hangisi daha hızlı?
4. Bir asansör 3 kat yukarı çıkıyor, 30 saniye duruyor, sonra 5 kat yukarı çıkıyor. Sabit hızla hareket ediyor mu? Nedenini söyleyin.
:::
