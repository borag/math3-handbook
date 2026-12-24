---
title: Daha büyük daireler
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/05-disc-bigger.md
source_hash: "3d5d2571"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

30 cm'lik bir pizzanın alanı, 20 cm'lik iki pizzanın alanından fazladır. Bu kısımda nedenini göreceksiniz. Yarıçap 2 ya da 3 kat uzadığında alana ne olduğunu bulacaksınız.

## İki katı yarıçap

@fig:disc-double içindeki resme bakın. Resim, 1 cm'lik karelerin üzerinde yarıçapı 1 cm, 2 cm ve 3 cm olan daireleri gösteriyor. Her dairenin çevresinde bir kare vardır.

::: figure fig:disc-double {fig=s7-disc-double width=0.75}
1 cm'lik karelerin üzerinde yarıçapı 1 cm, 2 cm ve 3 cm olan daireler. Çevrelerindeki karelerde 4, 16 ve 36 küçük kare vardır.
:::

Yarıçap 1 cm'den 2 cm'ye iki katına çıkınca dairenin çevresindeki kare 4 küçük kareden 16 küçük kareye çıkar, çünkü kare iki kat uzun ve iki kat geniştir. Daire de aynı biçimde büyür: alanı $3.14\ \text{cm}^2$'den $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$'ye çıkar. Bu, ilk alanın 4 katıdır. Yarıçap 3 kat uzun olunca alan $3.14 \times 3 \times 3 = 28.26\ \text{cm}^2$ olur. Bu, ilk alanın 9 katıdır.

::: proposition prop:disc-scale (Büyük yarıçap, büyük alan)
Bir dairenin yarıçapı bir $k$ sayısıyla çarpılırsa alan $k \times k$ ile çarpılır. Yarıçapın iki katı alanın 4 katını, yarıçapın üç katı alanın 9 katını verir.
:::

::: proof (Neden işe yarar)
Yarıçapı $r$ olan dairenin alanı $3.14 \times r \times r$'dir. Yarıçapı $k \times r$ olan dairenin alanı $3.14 \times (k \times r) \times (k \times r)$'dir. Çarpanları istediğimiz sırayla çarpabiliriz, bu yüzden bu alan $k \times k \times (3.14 \times r \times r)$ olur. Bu, birinci dairenin alanının $k \times k$ katıdır.
:::

Şimdi pizzalar anlam kazanıyor. Büyük pizzanın yarıçapı 15 cm'dir. Bu, küçük pizzanın yarıçapının 1.5 katıdır. Bu yüzden alanı, küçük pizzanın alanının $1.5 \times 1.5 = 2.25$ katıdır. Bu, 2 küçük pizzadan fazladır.

## Çemberin uzunluğu ve alan

Bir çemberin uzunluğu $2 \times 3.14 \times r$'dir (Bölüm 8), dairenin alanı ise $3.14 \times r \times r$'dir. Yarıçap büyüdüğünde ikisi de büyür ama aynı biçimde büyümez. Tablo bazı daireleri gösteriyor.

| yarıçap | çemberin uzunluğu | alan |
|---|---|---|
| 1 cm | 6.28 cm | 3.14 cm$^2$ |
| 2 cm | 12.56 cm | 12.56 cm$^2$ |
| 3 cm | 18.84 cm | 28.26 cm$^2$ |
| 4 cm | 25.12 cm | 50.24 cm$^2$ |
| 10 cm | 62.8 cm | 314 cm$^2$ |

Yarıçap 2 cm'den 4 cm'ye iki katına çıkınca çemberin uzunluğu da iki katına çıkar: 12.56 cm'den 25.12 cm'ye. Alan 4 katına çıkar: $12.56\ \text{cm}^2$'den $50.24\ \text{cm}^2$'ye. Çemberin uzunluğu bir uzunluktur, bu yüzden yarıçap gibi büyür. Alan ise yarıçapın karesi gibi büyür.

::: pitfall pit:disc-units (Uzunluk ile alan aynı türden şeyler değildir)
Yarıçap 2 cm olduğunda tablo 12.56 sayısını iki kez gösteriyor. Bu, çemberin uzunluğunun ve alanın eşit olduğu anlamına gelmez. Biri 12.56 cm olan bir uzunluk, öbürü $12.56\ \text{cm}^2$ olan bir alandır. Milimetreyle ölçerseniz bu iki sayı artık aynı olmaz.
:::

## Aynı çitle en çok alan

Eren'in keçileri için bir ağıl yapmaya yetecek 62.8 m çiti var. Keçilere en çok otu hangi şekil verir? @fig:disc-same-fence içindeki resme bakın.

::: figure fig:disc-same-fence {fig=s7-disc-same-fence width=0.85}
Her birinin çiti 62.8 m olan üç ağıl, aynı ölçekle çizilmiş. (a) 21.4 m'ye 10 m'lik bir dikdörtgen. (b) Kenarları 15.7 m olan bir kare. (c) Yarıçapı 10 m olan bir daire.
:::

::: example ex:disc-fence (Üç ağıl)
(a) 21.4 m'ye 10 m'lik bir dikdörtgenin çiti $2 \times (21.4 + 10) = 62.8$ m'dir. Alanı $214\ \text{m}^2$'dir. (b) Kenarları $62.8 \div 4 = 15.7$ m olan bir karenin alanı $15.7 \times 15.7 = 246.49\ \text{m}^2$'dir. (c) Çemberinin uzunluğu 62.8 m olan bir dairenin yarıçapı 10 m'dir, çünkü $2 \times 3.14 \times 10 = 62.8$. Alanı $314\ \text{m}^2$'dir ve üçü arasında en büyüğüdür.
:::

Bölüm 6'da, çevre uzunluğu aynı olan dikdörtgenler arasında en çok alanın karede olduğunu görmüştünüz. Daire daha da iyisini yapar: çevresinin uzunluğu aynı olan bütün şekiller arasında en çok alan dairededir. İspatı, bu kitabın sunduğundan daha fazla matematik ister. Bunu kareli kâğıt üzerinde bir ip halkayla deneyebilirsiniz: şekil ne kadar yuvarlaksa o kadar çok kareyi kaplar.

::: check chk:disc-bigger
1. Bir dairenin alanı $20\ \text{cm}^2$'dir. Yarıçapı bunun 3 katı olan bir dairenin alanı kaçtır?
2. Yuvarlak bir halının yarıçapı 1 m'dir. İkinci bir halının yarıçapı 2 m'dir. İkinci halı için birincinin kaç katı kumaş gerekir?
3. Bir çemberin uzunluğu 31.4 cm'dir. Yarıçapını ve dairenin alanını bulun. Bir karenin çevre uzunluğu da 31.4 cm'dir. Karenin alanını bulun.
:::
