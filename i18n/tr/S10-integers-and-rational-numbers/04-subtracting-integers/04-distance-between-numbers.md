---
title: Sayılar arasındaki uzaklık
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/04-distance-between-numbers.md
source_hash: "cfe187a0"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir kış gününde bir kasabadaki en düşük sıcaklık $-3$ °C, en yüksek sıcaklık ise 5 °C. Hava durumu raporu günün açıklığını verir: en düşük sıcaklık ile en yüksek sıcaklık arasındaki derece sayısı. Açıklık 8 derecedir. Hangi sıcaklığın önce ölçüldüğü önemli değildir. Açıklık bir uzaklıktır ve bir uzaklık hiçbir zaman negatif olmaz.

## İki sayı arasındaki uzaklık

Bölüm 2'de $\lvert a \rvert$ [[absolute-value-as-distance|mutlak değeri]], 0'dan $a$'ya olan uzaklıktı. Şimdi herhangi iki sayı arasındaki uzaklığı ölçeceğiz.

::: definition def:isb-distance (İki sayı arasındaki uzaklık) {lean="none: the school name for |a - b|; Mathlib has dist and abs_sub_comm"}
$a$ ile $b$ gibi **iki sayı arasındaki uzaklık**, sayı doğrusunda $a$'dan $b$'ye kadar olan birim sayısıdır. Tam birimler de birimlerin parçaları da sayılır. Bu uzaklık hiçbir zaman negatif olmaz ve yalnızca $a = b$ olduğunda 0'dır.
:::

@fig:isb-distance iki örnek gösteriyor. $-3$ ile 5 arasındaki uzaklık 8'dir. $-7$ ile $-2$ arasındaki uzaklık 5'tir.

::: figure fig:isb-distance {fig=s10-isb-distance width=1}
(a) $-3$ ile 5 arasındaki uzaklık 8 birimdir. (b) $-7$ ile $-2$ arasındaki uzaklık 5 birimdir.
:::

## Farkla uzaklık bulmak

$5 - (-3)$ farkı, $-3$'ten 5'e harekettir ve bu hareket $+8$'dir. $-3 - 5$ farkı, 5'ten $-3$'e harekettir ve bu hareket $-8$'dir. @fig:isb-both-ways iki hareketi gösteriyor. Büyüklükleri aynı, 8; yönleri ise zıttır.

::: figure fig:isb-both-ways {fig=s10-isb-both-ways width=1}
$-3$'ten 5'e hareket $+8$'dir, bu yüzden $5 - (-3) = 8$. 5'ten $-3$'e hareket $-8$'dir, bu yüzden $-3 - 5 = -8$. İki fark ters işaretli sayılardır ve uzaklık 8'dir.
:::

::: proposition prop:isb-opposite-differences (İki sıralama, iki ters işaretli sayı)
Her $a$ ve $b$ sayısı için $a - b$ ve $b - a$ farkları ters işaretli sayılardır:
$$b - a = -(a - b).$$
:::

::: proof
İki farkı da toplamlara dönüştürelim: $a - b = a + (-b)$ ve $b - a = b + (-a)$. Bunları toplayalım. Değişme ve birleşme özelliklerine göre bu toplam $(a + (-a)) + (b + (-b))$ olur. Her parantez 0 olduğundan toplam 0 olur. Bölüm 3'ün son alıştırmalarına göre toplamı 0 olan iki sayı ters işaretli sayılardır. Böylece $b - a$, $a - b$'nin ters işaretli sayısıdır.
:::

::: proposition prop:isb-distance-abs (Uzaklık, farkın mutlak değeridir)
Her $a$ ve $b$ sayısı için bu iki sayı arasındaki uzaklık şudur:
$$\lvert a - b \rvert = \lvert b - a \rvert.$$
:::

::: proof
@prop:isb-move gereğince $a - b$ farkı, $b$'den $a$'ya harekettir. Bu hareketin büyüklüğü, $b$'den $a$'ya olan birim sayısıdır, yani uzaklıktır. Bir sayının büyüklüğü onun mutlak değeridir, bu yüzden uzaklık $\lvert a - b \rvert$ olur. @prop:isb-opposite-differences gereğince $b - a$, $a - b$'nin ters işaretli sayısıdır ve ters işaretli sayıların mutlak değerleri aynıdır. Böylece uzaklık $\lvert b - a \rvert$ olarak da yazılabilir.
:::

$b = 0$ olduğunda kural $\lvert a - 0 \rvert = \lvert a \rvert$ eşitliğini verir. Bu, Bölüm 2'deki gibi 0'dan $a$'ya olan uzaklıktır.

::: example ex:isb-distance (Uzaklıklar)
1. $-3$ ile 5 arasında: $\lvert 5 - (-3) \rvert = \lvert 8 \rvert = 8$.
2. $-7$ ile $-2$ arasında: $\lvert -7 - (-2) \rvert = \lvert -5 \rvert = 5$.
3. $-4.5$ ile 2 arasında: $\lvert 2 - (-4.5) \rvert = \lvert 6.5 \rvert = 6.5$.
4. Bir martı deniz seviyesinin 12 m üzerinde uçuyor, bir balık da deniz seviyesinin 9 m altında, $-9$ m'de yüzüyor. Aralarındaki uzaklık $\lvert 12 - (-9) \rvert = 21$ m olur. @fig:isb-heights bunu gösteriyor.
:::

::: figure fig:isb-heights {fig=s10-isb-heights width=0.5}
12 m'de bir martı ve $-9$ m'de bir balık. Aralarındaki uzaklık $\lvert 12 - (-9) \rvert = 21$ m'dir.
:::

::: example ex:isb-distance-non (Örnek olmayan bir durum)
Leo, $-7$ ile $-2$ arasındaki uzaklığı $-7 - (-2) = -5$ olarak buluyor. Ama uzaklık asla negatif değildir. Leo, $-2$'den $-7$'ye hareketi bulmuştur; bu hareket 5 birim sola gider. Uzaklık bunun mutlak değeridir: $\lvert -5 \rvert = 5$. Mai başka bir hata yapıyor: büyüklükleri topluyor, $7 + 2 = 9$. Ama $-7$ ve $-2$, 0'ın aynı tarafındadır, bu yüzden 0'a olan uzaklıkları örtüşür.
:::

## Bir listenin açıklığı

::: example ex:isb-range (Bir haftanın açıklığı)
Bir dağ kasabasında bir haftanın en düşük sıcaklıkları $-6$, $-2$, $1$, $-9$, $-4$, $0$ ve $3$ °C. Haftanın açıklığını bulun.

Adım 1. En yüksek değeri bulun. Sayı doğrusunda en sağda 3 vardır.

Adım 2. En düşük değeri bulun. Sayı doğrusunda en solda $-9$ vardır.

Adım 3. En düşük değeri en yüksek değerden çıkarın: $3 - (-9) = 3 + 9 = 12$.

Adım 4. Açıklık iki değer arasındaki uzaklıktır, bu yüzden 12 derecedir. Pozitiftir, çünkü farkta önce en yüksek değer gelir.
:::

::: pitfall pit:isb-same-side (Aynı taraf ya da farklı taraflar)
İki sayı 0'ın farklı taraflarındaysa aralarındaki uzaklık, mutlak değerlerinin toplamıdır: $-3$ ile 5 arasında $3 + 5 = 8$. İki sayı 0'ın aynı tarafındaysa aralarındaki uzaklık, büyük mutlak değerden küçük mutlak değerin çıkarılmasıyla bulunur: $-7$ ile $-2$ arasında $7 - 2 = 5$. $\lvert a - b \rvert$ kuralı iki durumda da işe yarar, bu yüzden emin değilseniz onu kullanın.
:::

::: check chk:isb-distance-between-numbers
1. $-6$ ile 4, $-6$ ile $-1$ ve 2.5 ile $-1.5$ arasındaki uzaklıkları bulun.
2. Bir asansör $-3$. kattan 8. kata çıkıyor. Kaç kat yukarı çıkıyor?
3. $-1$'den uzaklığı 4 olan iki sayıyı bulun.
4. $a - b = -7$ olduğunu biliyorsunuz. $b - a$'yı ve $a$ ile $b$ arasındaki uzaklığı bulun.
:::
