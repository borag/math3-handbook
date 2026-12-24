---
title: Ne kadar sürer?
source: content/S2-adding-and-subtracting/11-what-time/04-how-long.md
source_hash: "9394f743"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren ödevine 3:40'ta başlıyor ve 4:15'te bitiriyor. Ödevi ne kadar sürüyor? 415'ten 340'ı çıkaramazsınız, çünkü bir saatte 100 değil, 60 dakika vardır. Bunun yerine @fig:time-elapsed içindeki gibi bir zaman çizgisinde ileriye doğru sayın.

::: figure fig:time-elapsed {fig=s2-time-elapsed width=0.8}
3:40'tan 4:15'e: 4:00'e kadar 20 dakika, sonra 15 dakika daha. Toplam 35 dakika.
:::

3:40'tan bir sonraki tam saate, yani 4:00'e kadar 20 dakika vardır, çünkü $40 + 20 = 60$. 4:00'ten 4:15'e kadar 15 dakika vardır. Demek ki ödev $20 + 15 = 35$ dakika sürer. Bu, Bölüm 10'daki para üstü için yaptığımız ileriye doğru saymanın aynısıdır, ama bir sonraki “onluk” artık bir sonraki tam saattir.

::: proposition prop:time-count-up (Tam saate kadar sayın)
Bir andan daha sonraki bir ana kadar ne kadar zaman geçtiğini bulmak için ilk andan bir sonraki tam saate kadar, sonra da daha sonraki ana kadar ileriye doğru sayın. Adımları toplayın. Tam saate kadar olan adım, 60 eksi ilk andaki dakikadır.
:::

::: proof (Neden işe yarar)
Başlangıçtan bitişe kadar geçen zaman, parçalarının toplamıdır: tam saate kadar olan parça ve ondan sonraki parça. Tam saatte dakikalar yeniden 00'dan başlar. Bu yüzden ilk parça, 60'a tamamlamak için eksik olan dakikadır. İkinci parça ise daha sonraki anın dakikasıdır, üstüne yolda geçilen her tam saat için bir saat eklenir.
:::

::: example ex:time-later (Saat kaç olacak?)
Bir kek 2:50'de fırına giriyor ve 25 dakika pişiyor. Ne zaman hazır olur? 2:50'den 3:00'e kadar 10 dakika vardır. Geriye 15 dakika kalır, çünkü $10 + 15 = 25$. Demek ki kek 3:15'te, yani 3'ü çeyrek geçe hazır olur.
:::

::: pitfall pit:time-not-100 (Bir saat 100 dakika değildir)
Canan, 3:40 ile 4:15 arasındaki süreyi alt alta çıkarma ile buluyor: $415 - 340 = 75$. 75 dakika buluyor. Bu yanlıştır: doğrusu 35 dakikadır. Alt alta çıkarma, 100 dakikanın bir saat ettiğini varsayar. Bunun yerine tam saate kadar ileriye doğru sayın.
:::

## Oyun: Biraz sonra

Bu oyun iki kişiliktir. Akrep ve yelkovanı oynatılabilen bir saate ve birkaç karta ihtiyacınız var. Her karta eklenecek bir süre yazın: “10 dakika sonra”, “30 dakika sonra” ya da “1 saat sonra” gibi. Bir oyuncu saati 2:45 gibi bir zamana kurar. Öbür oyuncu bir kart alır ve saatin kaç olacağını söyler. Sonra akrep ve yelkovanı oynatarak kontrol eder. @fig:time-game içinde saat 2:45'i gösteriyor ve kartta 30 dakika sonra yazıyor. 2:45'ten 3:00'e kadar 15 dakika vardır, 15 dakika daha da 3:15 eder. Doğru cevap veren oyuncu kartı kazanır.

::: figure fig:time-game {fig=s2-time-game width=1}
Biraz sonra oyunu. Saat 2:45'i gösteriyor. Kartta 30 dakika sonra yazıyor. O zaman saat kaçı gösterir?
:::

::: check chk:time-how-long
1. Bir film 5:30'da başlıyor ve 7:00'de bitiyor. Film ne kadar sürer?
2. Bir yürüyüş 10:45'te başlıyor ve 30 dakika sürüyor. Ne zaman biter?
3. 8:50 ile 9:10 arası ne kadardır?
:::
