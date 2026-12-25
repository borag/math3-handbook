---
title: İşaretli sayıların aritmetik ortalaması
source: content/S10-integers-and-rational-numbers/06-dividing-integers/04-mean-of-signed-numbers.md
source_hash: "1d5da363"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir dağ köyünde beş kış gününün en düşük sıcaklıkları $-6$, $-2$, $1$, $-4$ ve $-4$ dereceydi. Bu sıcaklıkların aritmetik ortalaması kaçtı? Önceki kitaplarda olduğu gibi değerleri toplayın ve değer sayısına bölün. Toplam şöyledir:
$$-6 + (-2) + 1 + (-4) + (-4) = -15.$$
5 değer var, bu yüzden aritmetik ortalama $(-15) \div 5 = -3$ derecedir. @fig:idv-mean, beş değeri ve aritmetik ortalamayı sayı doğrusunda gösteriyor.

::: figure fig:idv-mean {fig=s10-idv-mean width=0.8}
Beş günün en düşük sıcaklıkları. Günlerin ikisinde sıcaklık $-4$ dereceydi. Aritmetik ortalama olan $-3$, doğrunun altında işaretlenmiştir.
:::

Bir sayı listesinin aritmetik ortalaması, sayıların toplamının sayı adedine bölümüdür. İşaretli sayılarda toplam negatif ya da 0 olabilir. Bu yüzden aritmetik ortalama da negatif ya da 0 olabilir.

::: proposition prop:idv-mean-balance (Aritmetik ortalama listeyi dengeler)
$n$ sayıdan oluşan bir listenin aritmetik ortalaması $m$ olsun. Listedeki her sayıdan $m$'yi çıkarın. O zaman farkların toplamı 0 olur.
:::

::: proof
Sayıların toplamına $S$ deyin. O zaman $m = S \div n$ olur, bu yüzden $m \times n = S$. Farkların toplamı, sayıların toplamından $m$'nin $n$ katı çıkarılarak bulunur. Bu da $S - n \times m = S - S = 0$ olur.
:::

Sıcaklıkların $-3$'ten farkları $-3$, $1$, $4$, $-1$ ve $-1$'dir. Bunların toplamı 0'dır. Aritmetik ortalamanın altındaki ve üstündeki değerler, tahterevallideki ağırlıklar gibi birbirini dengeler.

::: example ex:idv-mean (Negatif sayılarla aritmetik ortalamalar)
1. $-2$, $-5$, $-3$ ve $-6$ sayılarının aritmetik ortalaması $(-16) \div 4 = -4$'tür.
2. $-7$, $3$, $-1$ ve $5$ sayılarının aritmetik ortalaması $0 \div 4 = 0$'dır.
3. Bir gölün seviyesi dört haftada $3$, $-8$, $-1$ ve $-2$ cm değişiyor. Ortalama değişim haftada $(-8) \div 4 = -2$ cm'dir.
4. $-1.5$, $-0.5$ ve $0.5$ sayılarının aritmetik ortalaması $(-1.5) \div 3 = -0.5$'tir.
:::

::: example ex:idv-mean-non (Örnek olmayan bir durum)
Leo, $-6$, $-2$, $1$, $-4$ ve $-4$ sayılarının aritmetik ortalamasını buluyor. İşaretleri atıyor ve $6 + 2 + 1 + 4 + 4 = 17$ buluyor. Sonra bölüyor: $17 \div 5 = 3.4$. Ama günler soğuktu ve beş değerin dördü 0'ın altındaydı. 3.4 derecelik bir aritmetik ortalama doğru olamaz. İşaretler sayıların bir parçasıdır ve doğru aritmetik ortalama $-3$'tür.
:::

## Verilmeyen bir değeri bulmak

::: example ex:idv-method-mean (Verilmeyen bir sıcaklık)
Dört günde saat 06:00'daki sıcaklıkların aritmetik ortalaması $-2$ dereceydi. Günlerin üçünde sıcaklıklar $-5$, $1$ ve $-3$ dereceydi. Dördüncü günün sıcaklığını bulun.

Adım 1. Aritmetik ortalamanın gerektirdiği toplamı bulun: $4 \times (-2) = -8$.

Adım 2. Bilinen üç değeri toplayın: $-5 + 1 + (-3) = -7$.

Adım 3. Dördüncü değer farktır: $-8 - (-7) = -8 + 7 = -1$. Sıcaklık $-1$ dereceydi.

Adım 4. Kontrol edin: $-5 + 1 + (-3) + (-1) = -8$ ve $(-8) \div 4 = -2$.
:::

::: pitfall pit:idv-zero-counts (0 değeri de sayılır)
$-6$, $0$ ve $3$ sayılarının aritmetik ortalaması $(-3) \div 3 = -1$'dir, $(-3) \div 2$ değil. Sıcaklığın 0 derece olduğu bir gün de bir gündür. Bölerken sıfırlar dâhil bütün değerleri sayın.
:::

::: check chk:idv-mean-of-signed-numbers
1. $-8$, $-3$, $2$ ve $-7$ sayılarının aritmetik ortalamasını bulun.
2. $4$, $-9$, $0$, $-2$ ve $7$ sayılarının aritmetik ortalamasını bulun.
3. Üç sayının aritmetik ortalaması $-5$'tir. Bunlardan ikisi $-9$ ve $2$'dir. Üçüncü sayıyı bulun.
4. Aritmetik ortalaması 0 olan üç farklı sayı verin.
:::
