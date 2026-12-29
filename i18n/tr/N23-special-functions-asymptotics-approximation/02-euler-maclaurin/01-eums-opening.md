---
title: On terimden altı basamak
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/01-eums-opening.md
source_hash: "ea438eec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yavaş yakınsayan bir toplam

@eq:gz-zeta-even gereğince bütün $1/k^2$'lerin toplamı $\pi^2/6 = 1.6449340668$'dir. Bunu bilmediğimizi ve on terim topladığımızı varsayalım:
$$ S_{10} = \sum_{k=1}^{10} \frac{1}{k^2} = 1.5497677312 . $$
Hata $0.0952$'dir, dolayısıyla ikinci basamak bile yanlıştır. Toplama yoluyla $10^{-6}$'dan küçük bir hata bir milyon terim gerektirir, çünkü $N$ terimden sonra dışarıda bıraktığımız terimlerin toplamı yaklaşık $1/N$'dir.

Ama eksik kalan parça hakkında çok daha fazlasını söyleyebiliriz. $\sum_{k > N} 1/k^2$ toplamı $\int_N^\infty x^{-2} \, dx = \frac1N$'ye yakındır. Bu, birinci düzeltme olarak $\frac{1}{10}$'u akla getirir. Sonra @fig:eums-staircase içindeki gibi yamuklar kullanırız ve bu, $-\frac12 \cdot \frac{1}{N^2} = -\frac{1}{200}$ düzeltmesini akla getirir. Aşağıdaki tabloda üçüncü düzeltme $\frac{1}{6 N^3} = \frac{1}{6000}$'dir. Bunun nereden geldiği bu bölümün sorusudur.

Bu bölümde bir yaklaşımın *hatası* her zaman kesin değer eksi yaklaşık değerdir. Demek ki pozitif bir hata, yaklaşık değerin fazla küçük olduğunu gösterir.

::: example ex:eums-basel (On terim ve düzeltmeleri)
$S_{10}$ ile başlar ve düzeltmeleri art arda ekleriz. Hata, $\frac{\pi^2}{6}$ eksi ikinci sütundaki sayıdır.

| Düzeltme | Şimdiye kadarki toplam | Hata |
| --- | --- | --- |
| yok | $1.549767731167$ | $9.5 \cdot 10^{-2}$ |
| $+ 1/10$ | $1.649767731167$ | $-4.8 \cdot 10^{-3}$ |
| $- 1/200$ | $1.644767731167$ | $1.66 \cdot 10^{-4}$ |
| $+ 1/6000$ | $1.644934397833$ | $-3.3 \cdot 10^{-7}$ |
| $- 1/(30 \cdot 10^5)$ | $1.644934064500$ | $2.3 \cdot 10^{-9}$ |
| $+ 1/(42 \cdot 10^7)$ | $1.644934066881$ | $-3.3 \cdot 10^{-11}$ |

On terim ve beş düzeltme on doğru ondalık basamak verir. $6, 30, 42$ paydaları $B_2 = \frac16$, $B_4 = -\frac1{30}$ ve $B_6 = \frac1{42}$ Bernoulli sayılarının paydalarıdır ve işaretler de uyuşur.
:::

Tablo bir olguyu daha gösterir. Her hata, mutlak değerce sonraki düzeltmeden biraz küçüktür ve işareti onunkiyle aynıdır. Demek ki kesin değeri bilmediğimiz hâlde sonraki düzeltme bize hatanın büyüklüğünü söyler. @thm:eums-sign-of-error teoreminde bunu geniş bir fonksiyon sınıfı için ispatlarız.

## Sembollerle bir hesap

Bütün düzeltmeleri bir anda bulan eski bir hesap vardır. Lagrange'a kadar gider ve bir ispat değildir. $D$, $f \mapsto f'$ operatörü olsun. Taylor formülü şunu söyler:
$$ f(x + 1) = f(x) + f'(x) + \frac{f''(x)}{2!} + \cdots = \Big( 1 + D + \frac{D^2}{2!} + \cdots \Big) f(x) = e^D f(x) . $$
Demek ki $f(x + 1) - f(x)$ farkı $(e^D - 1) f(x)$'tir. Toplam, farkın tersidir. Bu yüzden $\frac{1}{e^D - 1}$ operatörünü ararız ve onu, $D$ bir sayıymış gibi, seriye açarız (@eq:laur-bernoulli):
$$ \frac{1}{e^D - 1} = \frac1D \cdot \frac{D}{e^D - 1} = \frac1D - \frac12 + \frac{B_2}{2!} D + \frac{B_4}{4!} D^3 + \cdots . $$ {#eq:eums-symbols}
$\frac1D$ operatörü integral almaktır. Sonraki terim $-\frac12 f$'dir, ardından mertebesi tek sayı olan türevler gelir. $f(x) = 1/x^2$ için tek sayı olan $2j - 1$ mertebesindeki türev $-(2j)! \, x^{-2j-1}$'dir. $k > N$ üzerinden toplamın alt ucu $N$'dir, dolayısıyla türev eksi işaretiyle girer. $B_{2j}$'li düzeltme $-\frac{B_{2j}}{(2j)!} \cdot \big( -(2j)! \, N^{-2j-1} \big) = B_{2j} / N^{2j+1}$'dir. Bunlar tablodaki düzeltmelerdir.

Hesap formülü bulur, ama hata hakkında bir şey söylemez. Sayılar arasında bir eşitlik olarak doğru olamaz: $f(x) = 1/x^2$ için $\sum_j B_{2j} / N^{2j+1}$ serisi her $N$ için ıraksar, çünkü $|B_{2j}|$, $(2j)!/(2\pi)^{2j}$ gibi büyür. @fig:eums-corrections bunun uygulamada ne demek olduğunu gösterir. $N = 3$ ile hatalar önce azalır, dokuz düzeltmeden sonra büyür. $N = 10$ ile de aynısı olmak zorundadır, ama çok daha sonra.

::: figure fig:eums-corrections {fig=n23-eums-corrections width=0.85}
$N$ terimle, $\frac1N$ ve $-\frac{1}{2N^2}$ düzeltmeleriyle ve $1 \le j \le m$ için $m$ düzeltme $B_{2j}/N^{2j+1}$ daha eklenerek hesaplanan $1/k^2$ toplamı. $N = 3$ (daireler) ve $N = 10$ (noktalar) için hatanın mutlak değeri, logaritmik ölçekte, $m$'ye karşı. $N = 3$ için en küçük hata $m = 9$'dadır ve $2.3 \cdot 10^{-8}$'dir.
:::

Demek ki kalanı olan bir formül gerekir. Kalanın ne kadar büyük olduğunu ve ne zaman durmak gerektiğini görmeliyiz. İlk adım Bernoulli sayılarına daha yakından bakmaktır. Kalan, periyodik bir fonksiyon içeren bir integral olacaktır ve bu fonksiyon, 0'daki değerleri Bernoulli sayıları olan polinomlardan kurulur.

::: check chk:eums-opening
1. Tabloya göre $\frac1{10}$, $-\frac1{200}$ ve $\frac1{6000}$ düzeltmeleriyle toplamın kaç doğru ondalık basamağı vardır?
2. $\sum_{k > N} k^{-3}$ toplamı için $B_2$'li düzeltmeyi @eq:eums-symbols ile bulun.
3. $f(x) = x^2$ için @eq:eums-symbols eşitliğinin yalnızca sonlu sayıda terimi 0'dan farklıdır. Hesap $f(0) + f(1) + \dots + f(n - 1)$ için ne verir?
:::
