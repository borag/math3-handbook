---
title: Basamak tablosu
source: content/S4-big-numbers/02-reading-big-numbers/01-grp-chart.md
source_hash: "80ea4578"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayının her rakamı bir basamakta durur. Basamak, rakamın ne kadar değerli olduğunu söyler. S2'de üç basamaklı bir [[place-value-chart|basamak tablosu]] kullandınız: yüzler, onlar ve birler. Şimdi tablo sola doğru büyüyor.

## Bir rakamın değeri nedir?

@fig:s4-grp-chart-4752 içindeki (a) resminde 4752 sayısına bakın. Sayının dört rakamı var, bu yüzden tabloda dört basamak gerekir: binler, yüzler, onlar ve birler.

::: figure fig:s4-grp-chart-4752 {fig=s4-grp-chart-4752 width=1}
(a) Bir basamak tablosunda 4752 sayısı. Her rakamın altında değeri yazılı: 4000, 700, 50 ve 2. (b) 7 yüzler basamağındadır, bu yüzden 100'lük 7 plakayı gösterir.
:::

7 rakamı yüzler basamağındadır, bu yüzden 7 yüzlüğü gösterir. (b) resmi 100'lük 7 plaka gösteriyor. Yani 7'nin değeri $7 \times 100 = 700$'dür.

Aynı biçimde 4 binler basamağındadır, bu yüzden değeri 4 binlik, yani 4000'dir. 5'in değeri 5 onluk, yani 50'dir. 2'nin değeri 2 birlik, yani 2'dir.

::: proposition prop:grp-digit-value (Bir rakamın değeri)
Bir rakamın basamak değeri, rakam ile bulunduğu basamağın değerinin çarpımıdır. Sayı, rakamlarının basamak değerlerinin toplamıdır. Örneğin 4752'de 7'nin değeri $7 \times 100 = 700$'dür ve
$$4752 = 4000 + 700 + 50 + 2.$$
:::

::: proof (Neden işe yarar)
Bir basamak tek bir büyüklükteki şeyleri sayar. Binler basamağı 1000'lik büyük küpleri, yüzler basamağı 100'lük plakaları, onlar basamağı 10'luk çubukları, birler basamağı da küçük küpleri sayar. Yüzler basamağındaki 7, 7 plaka demektir. 100'lük 7 plaka da $7 \times 100$ eder, @fig:s4-grp-chart-4752 içindeki (b) resminde olduğu gibi. Sayı bütün blokların toplamıdır, bu yüzden rakamlarının değerlerinin toplamıdır.
:::

::: example ex:grp-what-worth (Her rakamın değeri nedir?)
3510'da 3 rakamının değeri nedir? 1350'de? 5103'te?

*Cevap.* 3510'da 3 binler basamağındadır, bu yüzden değeri 3000'dir. 1350'de 3 yüzler basamağındadır, bu yüzden değeri 300'dür. 5103'te 3 birler basamağındadır, bu yüzden değeri 3'tür. Rakam aynıdır ama basamağı aynı değildir. Bu yüzden değeri de aynı değildir.
:::

::: pitfall pit:grp-digit-or-value (Rakam ve değeri)
Eren, “4752'deki 7'nin basamak değeri 7'dir,” diyor. Ama 7 birler basamağında değil. Yüzler basamağında, bu yüzden basamak değeri 7 yüzlük, yani 700'dür. 7 ise bu rakamın sayı değeridir. Bir rakamın değerini söylemeden önce her zaman basamağına bakın.
:::

## Solda daha çok basamak

Her basamak, sağındaki basamağın 10 katı değerindedir. On birlik bir onluk, on onluk bir yüzlük, on yüzlük de bir binlik eder. Bölüm 1'de devam ettiniz: on tane binlik on bin, on tane on binlik yüz bin, on tane yüz binlik de [[million|bir milyon]] eder. @fig:s4-grp-places birlerden milyonlara kadar basamakları gösteriyor.

::: figure fig:s4-grp-places {fig=s4-grp-places width=1}
Milyonlardan birlere kadar basamaklar. Sola doğru her sıçrama 10 ile çarpar. Üç sıçrama 1000 ile çarpar: bir bin 1000 birliktir, bir milyon da 1000 tane binliktir.
:::

Böylece tablo sola doğru istediğiniz kadar büyüyebilir. On binler basamağındaki bir rakam, o kadar on binlik değerindedir.

::: example ex:grp-big-worth (Büyük bir sayıdaki rakamlar)
$5\,384\,926$'da 5, 3 ve 8 rakamlarının değeri nedir?

*Cevap.* Sayının yedi rakamı var. Basamakları sağdan sayın: birler, onlar, yüzler, binler, on binler, yüz binler, milyonlar. 5 milyonlar basamağındadır, bu yüzden değeri $5\,000\,000$'dur. 3 yüz binler basamağındadır, bu yüzden değeri $300\,000$'dir. 8 on binler basamağındadır, bu yüzden değeri $80\,000$'dir.
:::

::: check chk:grp-chart
1. 4752'de 5 rakamının basamak değeri kaçtır? 4 rakamının basamak değeri kaçtır?
2. 6 rakamının 6081'deki, $16\,200$'deki ve $604\,300$'deki değerini yazın.
3. Hangi sayıda 9'un basamak değeri 9000'dir: 1940'ta mı, $19\,400$'de mi, $94\,000$'de mi?
:::
