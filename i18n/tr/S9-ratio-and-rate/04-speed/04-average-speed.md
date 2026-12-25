---
title: Ortalama hız
source: content/S9-ratio-and-rate/04-speed/04-average-speed.md
source_hash: "f9bf1d76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo'nun ailesi bir göle 120 km yol gidiyor. Giderken yol açık ve sabit 60 km/sa hızla gidiyorlar. Dönerken trafik yoğun ve sabit 40 km/sa hızla gidiyorlar. Gidiş dönüşün tamamı için hızları nedir? Çoğu kişi 50 km/sa der, yani 60 ile 40'ın tam ortasındaki sayı. Bu kısım cevabın 48 km/sa olduğunu ve nedenini gösteriyor.

## Toplam yol bölü toplam zaman

Bu yolculukta sabit bir hız yoktur. Bu yüzden @fig:spd-not-steady içindeki otobüste olduğu gibi “bir saatte alınan yol” için tek bir cevap yoktur. Ama farklı bir soru sorabiliriz. Hangi sabit hız, aileyi aynı toplam zamanda aynı toplam yola götürürdü?

::: definition def:spd-average-speed (Ortalama hız) {lean="none: school language for total distance over total time; the hidden layer states the facts about the numbers"}
Bir yolculuğun **ortalama hız**ı, toplam yolunun toplam zamanına bölünmesiyle bulunur:

$$\text{ortalama hız} = \text{toplam yol} \div \text{toplam zaman}.$$

Bu, aynı toplam zamanda aynı toplam yolu alan sabit hızdır.
:::

Toplam zamana her duruş ve her yavaş bölüm dâhildir. Sabit hızla yapılan bir yolculukta ortalama hız, sabit hızın kendisidir, çünkü yolun zamana bölümü hızı verir (@prop:spd-three-facts).

::: example ex:spd-averages (Ortalama hızlar)
- @fig:spd-not-steady içindeki otobüs 5 dakikada 2.4 km gider. Ortalama hızı $2.4 \div 5 = 0.48$ km/dk, yani $0.48 \times 60 = 28.8$ km/sa'tir. Sabit 28.8 km/sa hızla giden bir araba 5 dakika boyunca otobüsle aynı yolu alırdı, ama dakika dakika aynı yolu almazdı.
- Mai bir dükkâna 1.2 km yürüyerek 15 dakikada gider, dükkânda 10 dakika kalır ve 1.2 km'yi 15 dakikada geri yürür. Toplam yol 2.4 km, toplam zaman 40 dakikadır, bu da $\tfrac{2}{3}$ saat eder. Ortalama hızı $2.4 \div \tfrac{2}{3} = 3.6$ km/sa'tir. Duruş olmasaydı 4.8 km/sa olurdu.
:::

## Eşit zamanlar ve eşit yollar

Şimdi göle dönelim. @fig:spd-there-back (a) yolculuğu saatlerden oluşan bir şerit olarak gösteriyor. Her saatin aldığı yol kendi kutusunun içindedir. Gidişteki 120 km, $120 \div 60 = 2$ saat sürer. Dönüşteki 120 km ise $120 \div 40 = 3$ saat sürer.

::: figure fig:spd-there-back {fig=s9-spd-there-back width=1}
60 km/sa ve 40 km/sa hızlarındaki yolculuklar, saatlerden oluşan şeritler olarak. Her kutu bir saattir ve içinde o saatin kilometreleri vardır. (a) Eşit yollar, her yönde 120 km: 5 saatte 240 km, ortalama 48 km/sa. (b) Eşit zamanlar, her hızda 1 saat: 2 saatte 100 km, ortalama 50 km/sa.
:::

Yolculuğun tamamı 5 saatte 240 km'dir. Bu yüzden ortalama hız $240 \div 5 = 48$ km/sa'tir, 50 km/sa değil. Kutular nedenini gösterir. Aile 40 km/sa hızla 3 saat, 60 km/sa hızla yalnızca 2 saat geçirir. Bu yüzden ortalama düşük hıza doğru çekilir.

@fig:spd-there-back (b) içinde zamanlar eşittir: 60 km/sa hızla 1 saat ve 40 km/sa hızla 1 saat. O zaman ortalama $100 \div 2 = 50$ km/sa olur, yani iki hızın tam ortasıdır. Sonraki iki önerme, iki hızın aritmetik ortalamasının, yani toplamlarının 2'ye bölümünün, ne zaman ortalama hız olduğunu söyler.

::: proposition prop:spd-equal-times (Eşit zamanlar)
Bir yolculuk iki bölümden oluşur. İlk bölüm $u$ sabit hızıyla, ikinci bölüm $v$ sabit hızıyla yapılır ve iki bölüm eşit zaman sürer. O zaman yolculuğun ortalama hızı, iki hızın aritmetik ortalaması olan $(u + v) \div 2$ sayısıdır.
:::

::: proof
Her bölüm $t$ zamanı sürsün. İlk bölümde $u \times t$, ikinci bölümde $v \times t$ yol alınır (@prop:spd-three-facts). İki bölüm birlikte $u \times t + v \times t = (u + v) \times t$ yol alır. Toplam zaman $2 \times t$'dir. Bu yüzden ortalama hız $(u + v) \times t \div (2 \times t)$ olur. $t$ zamanı hem yolda hem zamanda bulunur, bu yüzden sadeleşir ve ortalama hız $(u + v) \div 2$ olur.
:::

::: proposition prop:spd-equal-distances (Eşit yollar)
Bir yolculuk, yolları eşit olan iki bölümden oluşur. İlk bölüm $u$ sabit hızıyla, ikinci bölüm $v$ sabit hızıyla yapılır ve $v$, $u$'dan küçüktür. O zaman yolculuğun ortalama hızı, iki hızın aritmetik ortalamasından küçüktür.
:::

::: proof
İki bölümün yolu aynıdır ve ikinci bölüm daha yavaştır, bu yüzden daha çok zaman alır (@prop:spd-faster). Yavaş bölümü iki parçaya ayırın. İlk parça hızlı bölümle aynı zamanı alır. İkinci parça fazladan zamandır.

Hızlı bölümün ve yavaş bölümün ilk parçasının zamanları eşittir. Bu yüzden @prop:spd-equal-times gereği bunların ortalama hızı $m = (u + v) \div 2$ aritmetik ortalamasıdır. Yolculuk fazladan zaman boyunca da $m$ hızıyla sürseydi ortalaması yine $m$ kalırdı. Ama fazladan zamanda $m$'den küçük olan $v$ hızıyla gider, yani bu sürede $m$ hızıyla alacağından daha kısa bir yol alır. Bu yüzden yolculuğun tamamı, aynı toplam zamanda sabit $m$ hızıyla yapılan yolculuktan daha kısa bir yol alır. Toplam yolun toplam zamana bölümü $m$'den küçüktür.
:::

Demek ki iki hızın aritmetik ortalaması, süreler eşit olduğunda ortalama hıza eşittir. Yollar eşit olduğunda, gidiş dönüş yolculuğunda olduğu gibi, fazla büyük çıkar.

::: example ex:spd-there-back (Gidiş dönüş)
Mai bir yokuşu 12 km boyunca 8 km/sa hızla bisikletle çıkıyor ve aynı yoldan 24 km/sa hızla geri iniyor. Ortalama hızını bulun.

Adım 1. Her bölümün zamanını bulun. Yokuş yukarı: $12 \div 8 = 1.5$ saat. Yokuş aşağı: $12 \div 24 = 0.5$ saat.

Adım 2. Toplam yolu ve toplam zamanı bulun. Yol $12 + 12 = 24$ km'dir. Zaman $1.5 + 0.5 = 2$ saattir.

Adım 3. Bölün. Ortalama hız $24 \div 2 = 12$ km/sa'tir.

Adım 4. Kontrol için aritmetik ortalamayla karşılaştırın. 8 ile 24'ün aritmetik ortalaması 16'dır. 12 km/sa olan ortalama hız bundan küçüktür, tıpkı @prop:spd-equal-distances'in söylediği gibi. Mai düşük hızla 1.5 saat, yüksek hızla yalnızca 0.5 saat gider.
:::

::: pitfall pit:spd-mean-of-speeds (Hızların aritmetik ortalamasını almak)
Leo'nun annesi 60 km'yi 30 km/sa hızla, sonra 60 km'yi 90 km/sa hızla gidiyor. Leo, ortalama hızının $(30 + 90) \div 2 = 60$ km/sa olduğunu söylüyor. Ama ilk bölüm 2 saat, ikinci bölüm yalnızca $\tfrac{2}{3}$ saat sürer. Yolculuk $2\tfrac{2}{3}$ saatte 120 km'dir ve $120 \div 2\tfrac{2}{3} = 45$ km/sa'tir. Zamanlar eşit değilse hızların aritmetik ortalamasını almayın. Duruşlar dâhil toplam yolu ve toplam zamanı bulun ve bölün.
:::

::: check chk:spd-average
1. Bir araba 2 saatte 150 km gidiyor, 30 dakika duruyor, sonra 30 dakikada 50 km daha gidiyor. Yolculuğun tamamı için ortalama hızını bulun.
2. Bir tekne 1 saat boyunca 10 km/sa hızla, sonra 1 saat boyunca 20 km/sa hızla gidiyor. Ortalama hızını bulun.
3. Bir tekne 20 km'yi 10 km/sa hızla, sonra 20 km'yi 20 km/sa hızla gidiyor. Ortalama hızını bulun.
4. İkinci ve üçüncü soruların cevapları neden farklıdır?
:::
