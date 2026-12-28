---
title: "Çevremizdeki aritmetik diziler"
source: content/S20-sequences-and-series/02-arithmetic-sequences/05-ari-uses.md
source_hash: "83f121e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir nicelik her adımda aynı miktarda değiştiğinde bir aritmetik dizi ortaya çıkar. Bu kısımda böyle dört durumu modelleriz. Her seferinde $a_1$ ve $d$ değerlerini buluruz, sonra önceki kısımların sonuçlarını kullanırız.

## Bardak yığınları

Kâğıt bardaklar birbirinin içine yerleşir. Tek bir bardak 12 cm yüksekliğindedir. Yığına eklediğimiz her bardak yığını yalnızca 1.5 cm yükseltir. Bu, yeni bardağın alttaki bardağın dışında kalan kısmıdır (@fig:ari-cups).

::: figure fig:ari-cups {fig=s20-ari-cups width=0.7}
1, 2, 3 ve 6 kâğıt bardaktan oluşan yığınlar. Bir bardak 12 cm yüksekliğindedir ve her ek bardak 1.5 cm ekler. Yükseklikler 12, 13.5, 15 ve 19.5 cm'dir.
:::

::: example ex:ari-cups (Raf altındaki bardaklar)
$n$ bardaklık bir yığın ne kadar yüksektir? Masadan 45 cm yukarıdaki bir rafın altına kaç bardak sığar?

Yükseklikler $h_1 = 12$ ve $d = 1.5$ olan bir aritmetik dizi oluşturur, yani $h_n = 12 + 1.5(n - 1)$ cm. Yığın, $12 + 1.5(n - 1) \le 45$ olduğunda sığar. Buradan $n - 1 \le 22$ ve $n \le 23$ bulunur. 23 bardaklık bir yığın $12 + 33 = 45$ cm yüksekliğindedir ve sığar, ama 24 bardak sığmaz.
:::

Aynı model üst üste konan sandalyeler, bir yığındaki tabaklar ve bir tiyatronun sıraları için de geçerlidir. Her durumda bir şeyin sabit bir boyutu vardır ve eklenen her yeni şey ona sabit bir parça ekler.

## Basit faiz

S9'da [[simple-interest|basit faiz]] hesapladınız. Yıllık yüzde $r$ faizle yatırılan bir $P$ anaparası her yıl aynı faizi, yani $P \cdot \frac{r}{100}$ getirir. $t$ yıl sonra tutar şudur:
$$ A_t = P + P \cdot \frac{r}{100} \cdot t. $$
@thm:ari-linear gereğince $A_1, A_2, A_3, \dots$ tutarları, ortak farkı $d = P \cdot \frac{r}{100}$ olan, yani bir yıllık faize eşit olan bir aritmetik dizi oluşturur. $\%4$ faizle yatırılan 2000 lira için tutarlar $2080, 2160, 2240, \dots$ olur ve $d = 80$ eder.

Bileşik faizde S18'deki tutarlar $2000 \cdot 1.04^t$ olur. Her yıl tutara 80 eklenmez, tutar $1.04$ ile çarpılır. @fig:ari-interest bu iki türü gösteriyor. Basit faizli tutarlar bir doğru üzerinde yer alır, bileşik faizli tutarlar ise yukarı doğru kıvrılır. Bölüm 4, her adımda aynı çarpanın kullanıldığı dizileri inceler.

::: figure fig:ari-interest {fig=s20-ari-interest width=0.72}
Yıllık $\%4$ faizle 15 yıl boyunca 2000 lira. Basit faizde tutarlar her yıl 80 artar ve bir doğru üzerinde yer alır; 15 yıl sonra 3200'e ulaşır. Bileşik faizde tutarlar yukarı doğru kıvrılır ve yaklaşık 3601.89'a ulaşır.
:::

## Haftanın günleri

Bir haftada 7 gün vardır. Bu yüzden herhangi bir ayda, haftanın aynı gününe denk gelen günler $d = 7$ olan bir aritmetik dizi oluşturur.

::: example ex:ari-calendar (Ayın 30'u hangi gün?)
31 günlük bir ayda 4'ü cuma. Ayın hangi günleri cumadır? 30'u haftanın hangi günüdür?

Cumalar $4, 11, 18, 25$'tir. Bunlar @fig:ari-calendar içindeki takvimin bir sütunudur ve $a_1 = 4$, $d = 7$ olan bir aritmetik dizidir. Sonraki terim olan 32, ayın içinde değildir. 30'u, 4'ünden $30 - 4 = 26$ gün sonradır ve $26 = 3 \cdot 7 + 5$ eder. 3 tam hafta sonra yine cuma olur, 5 gün daha eklenince çarşamba olur.
:::

::: figure fig:ari-calendar {fig=s20-ari-calendar width=0.55}
Salı günü başlayan bir ay. 4, 11, 18 ve 25 cumaları takvimin bir sütunudur ve $d = 7$ olan bir aritmetik dizidir. 30'u çarşambadır.
:::

## Aynı kalanı veren sayılar

Takvim, 7'ye bölmedeki kalanları kullanır. Genel olarak, $m$'ye bölündüğünde $r$ kalanını veren doğal sayılar $r, r + m, r + 2m, \dots$ biçimindedir: bu, $d = m$ olan bir aritmetik dizidir. @prop:ari-count ile bunları sayarız.

::: example ex:ari-remainders (Kalan 3)
$1, 2, \dots, 1000$ sayılarından kaç tanesi 7'ye bölündüğünde 3 kalanını verir?

Bu sayılar $3, 10, 17, \dots$ biçimindedir. 1000'e kadar olan en büyüğü $997 = 7 \cdot 142 + 3$'tür. Demek ki liste $3, 10, \dots, 997$'dir ve $\frac{997 - 3}{7} + 1 = 142 + 1 = 143$ terimi vardır.
:::

Doğal sayılardan oluşan bazı aritmetik diziler çok sayıda asal sayıyla başlar. $5, 11, 17, 23, 29$ dizisi $d = 6$ ile art arda 5 asal sayı içerir. $7, 37, 67, 97, 127, 157$ dizisi ise $d = 30$ ile 6 asal sayı içerir. Ama asal sayıların böyle art arda gelmesi her zaman bir yerde biter: @exr:ari-primes, $d \ge 1$ olan ve doğal sayılardan oluşan sonsuz bir aritmetik dizinin yalnızca asal sayılardan oluşamayacağını ispatlamanızı ister. Notlar, bu dizilerdeki asal sayılar hakkında bilinenleri anlatır.

::: check chk:ari-uses
1. Plastik sandalyeler 80 cm yüksekliğindedir ve yığına eklenen her sandalye 6 cm ekler. 10 sandalyelik bir yığın ne kadar yüksektir?
2. 5000, yıllık $\%3$ basit faizle ödünç veriliyor. 1, 2 ve 3 yıl sonraki tutarları ve ortak farkı yazın.
3. Bir ayda 2'si pazartesi. 23'ü pazartesi midir? 29'u haftanın hangi günüdür?
4. 1'den 500'e kadar olan sayılardan kaç tanesi 6'ya bölündüğünde 1 kalanını verir?
:::
