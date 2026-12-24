---
title: Eratosthenes kalburu
source: content/S4-big-numbers/09-prime-numbers/03-prime-sieve.md
source_hash: "81d043a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayıları tek tek denemek uzun sürer. 100'e kadar olan bütün asal sayıları bulmanın daha hızlı bir yolu var. Bu yola Eratosthenes kalburu denir. Kalbur, küçük delikleri olan bir mutfak aletidir: un deliklerden düşer, topaklar kalburda kalır. Bu kalburda bileşik sayılar düşer, asal sayılar kalır.

## 30'a kadar kalbur

1'den 30'a kadar olan sayılarda küçük bir kalburla başlayın. Adımlar @fig:prime-sieve-steps içindeki resimde.

::: figure fig:prime-sieve-steps {fig=s4-prime-sieve-steps width=1}
1'den 30'a kadar olan sayılarda kalbur. (a) 1'in üstünü çizin, 2'yi daire içine alın ve 2'nin diğer katlarının üstünü çizin. (b) 3'ü daire içine alın ve katlarının üstünü çizin. (c) 5'i daire içine alın ve 25'in üstünü çizin. (d) Geriye kalan sayılar asal sayılardır.
:::

1. 1'in üstünü çizin, çünkü 1 asal değildir.
2. Geriye kalan ilk sayı 2'dir. Onu daire içine alın: 2 asaldır. Sonra ondan sonra gelen her ikinci sayının üstünü çizin: 4, 6, 8 ve böyle devam eder. Bunlar 2'nin katlarıdır ve asal değildir.
3. Geriye kalan sonraki sayı 3'tür. Onu daire içine alın. Ondan sonra gelen her üçüncü sayının üstünü çizin: 6, 9, 12 ve böyle devam eder. Bunlardan bazılarının üstü zaten çizilmiştir, örneğin 6 ve 12.
4. Geriye kalan sonraki sayı 5'tir, çünkü 4'ün üstü çizilmiştir. Onu daire içine alın ve katlarının üstünü çizin. Yalnızca 25 yenidir.
5. Geriye kalan sonraki sayı 7'dir. Onun yeni olan ilk katı $7 \times 7 = 49$'dur ve bu sayı 30'u geçer. Bu yüzden durabilirsiniz. Geriye kalan bütün sayılar asaldır.

30'a kadar olan asal sayılar 2, 3, 5, 7, 11, 13, 17, 19, 23 ve 29'dur. Bunlar on tanedir.

Daire içine alınan her sayının neden asal olması gerekir? Ona geldiğinizde üstü çizilmemiştir. Yani geriye kalan daha küçük hiçbir sayının katı değildir. 1 ile kendisi arasında hiçbir çarpanı yoktur, bu yüzden asaldır.

## 100'e kadar kalbur

Bir yüzlük tablo çizin ve aynısını yapın. 1'in üstünü çizin. Sonra 2'nin, 3'ün, 5'in ve 7'nin katlarının üstünü çizin. Sonuç @fig:prime-sieve içindeki resimde.

::: figure fig:prime-sieve {fig=s4-prime-sieve width=0.8}
1'den 100'e kadar olan sayılarda Eratosthenes kalburu. 25 asal sayı renklidir, diğer sayıların üstü çizilmiştir.
:::

100'e kadar 25 asal sayı vardır:

$$
2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97.
$$

Tablonun sütunlarına bakın. İlk satırdan sonra asal sayılar yalnızca 1, 3, 7 ve 9 sütunlarında yer alır. Diğer sütunlarda çift sayılar ya da 5'in katları vardır.

## Neden 7'den sonra durabiliriz

2, 3, 5 ve 7'nin katlarının üstünü çizmek neden yeterlidir? 11'in ya da 13'ün katları ne olacak? @fig:prime-square-10 içindeki resme bakın.

::: figure fig:prime-square-10 {fig=s4-prime-square-10 width=1}
(a) $7 \times 13$'ün 91 karosu: kısa kenar 7'dir. (b) 10'a 10'luk bir karede 100 karo vardır. Kesikli çizgiyle gösterilen 11'e 11'lik bir karede 121 karo vardır ve bu 100'den fazladır.
:::

::: proposition prop:prime-stop-at-7 (7'den sonra durun)
100'e kadar olan her bileşik sayı 2'nin, 3'ün, 5'in ya da 7'nin katıdır.
:::

::: proof (Neden işe yarar)
100'e kadar olan bir bileşik sayı alın. Karoları 2 ya da daha fazla satırlı bir dikdörtgen oluşturur. Dikdörtgenin kısa kenarına bakın. İki kenar da 11 ya da daha büyük olsaydı, dikdörtgende en az $11 \times 11 = 121$ karo olurdu, tıpkı @fig:prime-square-10 (b) içindeki gibi. Bu, 100'den fazladır. Bu yüzden kısa kenar 10 ya da daha küçüktür ve en az 2'dir. Sayı bu kısa kenarın katıdır. Kısa kenar 2, 3, 5 ya da 7 ise işimiz biter. Örneğin 91, on üçerlik 7 satır oluşturur, yani 7'nin katıdır. Kısa kenar 4, 6, 8 ya da 10 ise kısa kenar bir sayının 2 katıdır, bu yüzden sayı da 2'nin katıdır. Örneğin $4 \times 13 = 2 \times 2 \times 13$. Kısa kenar 9 ise sayı aynı biçimde 3'ün katıdır. Böylece sayı 2'nin, 3'ün, 5'in ya da 7'nin katıdır ve kalbur onun üstünü çizer.
:::

::: example ex:prime-91 (91 asal mı?)
Pek çok kişi 91'in asal olduğunu düşünür. Öyle mi?

*Cevap.* 91 tek sayıdır, bu yüzden 2 bir çarpan değildir. $91 \div 3 = 30$ kalan 1, bu yüzden 3 bir çarpan değildir. 0 ya da 5 ile bitmez, bu yüzden 5 bir çarpan değildir. Ama $91 \div 7 = 13$ ve kalan yoktur. Yani $91 = 7 \times 13$ ve 91 bileşiktir. Kalbur onun üstünü 7'nin katı olarak çizdi.
:::

::: pitfall pit:prime-cross-too-early (Daire içine alınan sayının üstünü çizmeyin)
Canan 3'ün katlarının üstünü çizerken 3'ün de üstünü çiziyor. Ama 3 asaldır. Bir asal sayının katlarının üstünü çizerken asal sayının 2 katından başlayın, asal sayının kendisinden değil.
:::

::: check chk:prime-sieve
1. 30 ile 50 arasındaki asal sayıları yazın.
2. 77 asal mı? Kalburun hangi adımı onun üstünü çizer?
3. 97 sayısı 2'nin, 3'ün, 5'in ya da 7'nin katı mı? Bu size ne söylüyor?
:::
