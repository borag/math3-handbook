---
title: "Bir satranç tahtasındaki taneler"
source: content/S18-exponentials-and-logarithms/01-doubling/01-dbl-chessboard.md
source_hash: "a977b6fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tahtanın karelerini 1'den 64'e kadar numaralandırın. 1. karede 1 tane, 2. karede 2 tane vardır ve her karede, bir önceki karedekinin iki katı kadar tane bulunur.

## Bir karedeki taneler

Bir kareden sonrakine geçen her adım sayıyı 2 ile çarpar. 1. kareden $n$. kareye kadar $n - 1$ adım vardır, bu yüzden $n$. karede şu kadar tane vardır:
$$ 1 \cdot \underbrace{2 \cdot 2 \cdots 2}_{n - 1 \text{ çarpan}} = 2^{n-1} \text{ tane}. $$
1\. kare de bu kurala uyar, çünkü $2^0 = 1$ ([[zero-exponent]]). Son karede $2^{63}$ tane vardır. 2'nin kuvvetleri hızla büyür ve onları tahmin etmek için bir bilgi işe yarar: $2^{10} = 1024$, bu da $10^3$'e yakındır.

::: example ex:dbl-last-square
$2^{63}$ sayısını ve son karedeki pirincin kütlesini tahmin edin. Bir pirinç tanesinin kütlesi yaklaşık 25 mg'dır.

$2^{63} = 2^3 \cdot \left(2^{10}\right)^6 \approx 8 \cdot \left(10^3\right)^6 = 8 \times 10^{18}$ yazarız. Gerçek değer $2^{63} = 9\,223\,372\,036\,854\,775\,808 \approx 9.2 \times 10^{18}$'dir. Tahmin biraz düşüktür, çünkü $1024$, $1000$'den biraz büyüktür.

Kütle yaklaşık $9.2 \times 10^{18} \cdot 25 \text{ mg} = 2.3 \times 10^{20} \text{ mg}$ olur. Bir ton $10^9$ mg olduğu için bu, $2.3 \times 10^{11}$ ton eder. Bütün dünya bir yılda $10^9$ tondan az pirinç yetiştirir. Yalnızca son kare için bütün dünyanın 200 yıldan uzun bir sürede yetiştirdiği pirinç gerekir.
:::

## Bütün tahtadaki taneler

İlk karelerde $1, 2, 4, 8, 16$ tane vardır. Bunları bir tabloda satır satır toplayın:

| kareler | 1 | 1-2 | 1-3 | 1-4 | 1-5 |
|---|---|---|---|---|---|
| toplam tane | 1 | 3 | 7 | 15 | 31 |

Her toplam, 2'nin bir kuvvetinden bir eksiktir: $3 = 4 - 1$, $7 = 8 - 1$, $15 = 16 - 1$. İlk $n$ karedeki toplam, $n + 1$. karedeki sayıdan bir eksik gibi görünüyor. İspatı şöyledir.

::: proposition prop:dbl-sum (2'nin kuvvetlerinin toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1 + 2 + 4 + \dots + 2^{n-1} = 2^n - 1. $$
:::

::: proof
Bu toplamı $S$ ile gösterelim. Onu 2 ile çarpın. Her terim, kendinden sonraki terime dönüşür:
$$ 2S = 2 + 4 + 8 + \dots + 2^{n-1} + 2^n. $$
$2S$ ve $S$ toplamlarında $2, 4, \dots, 2^{n-1}$ terimleri ortaktır. $2S$'den $S$'yi çıkardığımızda bu terimler yok olur. Yalnızca $2S$'den gelen $2^n$ ve $S$'den gelen $1$ kalır:
$$ S = 2S - S = 2^n - 1. $$
:::

@fig:dbl-sum aynı bilgiyi şeritlerle gösterir. Sonucu söylemenin ikinci bir yolunu da verir: her karede, kendinden önceki bütün karelerdeki toplamdan bir tane fazla pirinç vardır.

::: figure fig:dbl-sum {fig=s18-dbl-sum width=0.85}
Şeritlerle 2'nin kuvvetlerinin toplamı. 1, 2, 4 ve 8 uzunluğundaki şeritler, 16 uzunluğundaki bir şeridi bir birim dışında doldurur. Aynı biçimde $1 + 2 + \dots + 2^{n-1}$ toplamı $2^n$'den 1 eksik kalır.
:::

Tahta için $n = 64$ olur ve toplam şudur:
$$ 2^{64} - 1 = 18\,446\,744\,073\,709\,551\,615 \approx 1.8 \times 10^{19} \text{ tane}. $$
Bu yaklaşık $4.6 \times 10^{11}$ ton pirinçtir, yani 500 yıldan fazla sürecek bir hasat. Kral ödeyemezdi.

## Kâğıt katlamak

İkiye katlanma yalnızca bir hikâye değildir. Bir kâğıt tabakasını tekrar tekrar ortadan katlayın. Her katlama kat sayısını iki katına çıkarır, bu yüzden $n$ katlamadan sonra yığın $2^n$ kattan oluşur (@fig:dbl-fold).

::: figure fig:dbl-fold {fig=s18-dbl-fold width=0.9}
Tekrar tekrar ortadan katlanan bir kâğıt, yandan görünüşü. 0, 1, 2, 3 ve 4 katlamadan sonra yığın 1, 2, 4, 8 ve 16 kattan oluşur. Her katlamada genişlik yarıya iner, kalınlık iki katına çıkar.
:::

::: example ex:dbl-paper-moon
Bir kâğıt tabakası 0.1 mm kalınlığındadır. Bu kadar çok katlayabilseydik, 42 katlamadan sonra yığın ne kadar kalın olurdu?

Yığın $2^{42}$ kattan oluşur ve $2^{42} = 4\,398\,046\,511\,104 \approx 4.4 \times 10^{12}$'dir. Kalınlığı $4.4 \times 10^{12} \cdot 0.1 \text{ mm} = 4.4 \times 10^{11} \text{ mm}$ olur. Bir kilometre $10^6$ mm olduğu için yığın yaklaşık $440\,000$ km kalınlığındadır. Ay, Dünya'dan yaklaşık $384\,000$ km uzaktadır. Yığın Ay'ı geçerdi.
:::

Uygulamada kimse bir kâğıdı yaklaşık on iki kezden fazla katlamaz, çünkü yığın fazla kalın ve fazla kısa olur. Sayılar nedenini gösterir: 12 katlamadan sonra yığın 4096 kattan oluşur.

::: check chk:dbl-chessboard
1. Tahtanın 10. karesinde kaç tane var? 1. kareden 10. kareye kadar hepsinde birlikte kaç tane var?
2. Bu toplam için bulduğumuz kuralı kullanarak $1 + 2 + 4 + \dots + 1024$ toplamını hesaplayın.
3. $2^{10} \approx 10^3$ ile $2^{30}$ sayısını tahmin edin. Gerçek değer tahminden büyük mü, küçük mü?
4. Canan kumbarasına 1. gün 1 lira, 2. gün 2 lira, 3. gün 4 lira atıyor ve böyle sürdürüyor. Kumbaradaki para ilk kez hangi gün 1000 lirayı geçer?
:::
