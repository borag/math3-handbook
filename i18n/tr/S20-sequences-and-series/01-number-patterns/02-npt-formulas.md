---
title: "n. terim için bir formül"
source: content/S20-sequences-and-series/01-number-patterns/02-npt-formulas.md
source_hash: "4dca0cc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın kumbarasında 5 lira var ve Canan her hafta 3 lira ekliyor. “5'ten başlayın ve 3 ekleyin” adım kuralı 5, 8, 11, 14, ... sayılarını verir. 100. haftanın terimini bulmak için adım kuralı 99 toplama ister. Bir formül ise bunu tek satırda verir.

## Formüller

Bir $a_n$ terimini $n$ indisinden veren formüle **genel terim** formülü denir. Canan'ın kumbarası için $a_n = 3n + 2$ olur. Her adım 3 ekler ve $3 \cdot 1 + 2 = 5$ ilk terimdir. Böylece önceki terimlere hiç ihtiyaç duymadan $a_{100} = 302$ bulunur.

Formül, S8'deki [[general-rule|genel kuraldır]]; burada $n$ indisiyle yazılır. İşte bazı formüller ve ilk terimleri.

| formül | $a_1$ | $a_2$ | $a_3$ | $a_4$ | $a_5$ |
|---|---|---|---|---|---|
| $a_n = 2n - 1$ | 1 | 3 | 5 | 7 | 9 |
| $a_n = n^2$ | 1 | 4 | 9 | 16 | 25 |
| $a_n = \frac1n$ | 1 | $\frac12$ | $\frac13$ | $\frac14$ | $\frac15$ |
| $a_n = (-1)^n$ | $-1$ | 1 | $-1$ | 1 | $-1$ |
| $a_n = \frac{n}{n + 1}$ | $\frac12$ | $\frac23$ | $\frac34$ | $\frac45$ | $\frac56$ |

$(-1)^n$ kuvveti çift $n$ için 1, tek $n$ için $-1$'dir. Her adımda değişen işaretler için kullanışlı bir araçtır.

::: example ex:npt-guess (Terimlerden formüle)
Her dizinin $n$. terimi için bir formül bulun.

(a) $4, 7, 10, 13, \dots$ (b) $1, -\frac12, \frac13, -\frac14, \dots$ (c) $2, 6, 12, 20, 30, \dots$

(a) Her terim kendinden önceki terimden 3 fazladır. Bu yüzden $a_n$, $3n$ ile sabit bir sayının toplamıdır ve $a_1 = 4$ olduğundan $a_n = 3n + 1$ bulunur.

(b) İşaretler olmadan terimler $\frac1n$'dir. İşaret tek $n$ için $+$, çift $n$ için $-$'dir ve bunu $(-1)^{n+1}$ sağlar. Böylece $a_n = \frac{(-1)^{n+1}}{n}$ olur.

(c) Terimler $1 \cdot 2$, $2 \cdot 3$, $3 \cdot 4$, $4 \cdot 5$ ve $5 \cdot 6$'dır. Böylece $a_n = n(n + 1)$ olur.
:::

@ex:npt-guess içindeki her cevap gördüğümüz terimlere uyar. İyi bir tahmindir ama olası tek kural değildir. @sec:npt-many-rules bu soruya geri döner.

## Bir dizinin grafiği

Bir dizi bir fonksiyondur, bu yüzden bir grafiği vardır. $(a_n)$ dizisinin grafiği, $(n, a_n)$ noktalarının kümesidir. Her pozitif tam sayı $n$ için tek bir nokta vardır, bu yüzden grafik bir doğru ya da eğri değil, ayrı ayrı noktalardan oluşan bir sıradır.

::: example ex:npt-dots
$a_n = n^2 - 6n + 10$ dizisini $n = 1, \dots, 7$ için çizin.

Terimler $a_1 = 1 - 6 + 10 = 5$, $a_2 = 2$, $a_3 = 1$, $a_4 = 2$, $a_5 = 5$, $a_6 = 10$ ve $a_7 = 17$'dir. @fig:npt-dots yedi noktayı gösteriyor.
:::

::: figure fig:npt-dots {fig=s20-npt-dots width=0.6}
$a_n = n^2 - 6n + 10$ dizisi yedi nokta olarak. Kesikli çizgili $y = x^2 - 6x + 10$ parabolü bu noktalardan geçer ama diziye yalnızca noktalar aittir.
:::

S15'in parabolü, bütün gerçek sayılar üzerinde tanımlı bir fonksiyonun grafiğidir. Dizi ise onun yalnızca $1, 2, 3, \dots$ noktalarındaki değerlerini kullanır. $(2.5, 1.25)$ noktası parabolün üzerindedir ama dizinin bir noktası değildir, çünkü 2.5 bir konum değildir.

## Bir sayı terim midir?

Bir formül ters soruyu da cevaplar: bir sayı verildiğinde bu sayı dizinin bir terimi midir? $c$ sayısı, $a_n = c$ denkleminin pozitif tam sayı olan bir $n$ çözümü varsa bir terimdir.

::: example ex:npt-is-term-linear
100 ve 101, $a_n = 3n + 2$ dizisinin terimleri midir?

$3n + 2 = 100$ denklemi $n = \frac{98}{3}$ verir ve bu bir doğal sayı değildir. Yani 100 bir terim değildir. $3n + 2 = 101$ denklemi $n = 33$ verir, bu yüzden $101 = a_{33}$ olur. @fig:npt-term-test 100'e yakın terimleri gösteriyor: 100 sayısı $a_{32} = 98$ ile $a_{33} = 101$ arasına düşer.
:::

::: figure fig:npt-term-test {fig=s20-npt-term-test width=0.9}
$a_n = 3n + 2$ dizisinin $a_{28} = 86$ ile $a_{34} = 104$ arasındaki terimleri bir sayı doğrusunda. Aralarında 3 birim vardır. 100'deki içi boş nokta iki terimin arasında durur, bu yüzden 100 bir terim değildir.
:::

İkinci dereceden bir formülde denklem, $n$ cinsinden bir [[quadratic-equation]] olur. İki çözümü olabilir ve yalnızca $n \ge 1$ olan bir doğal sayı çözümü bir konumdur.

::: example ex:npt-is-term-quad
132 ve 100, $a_n = n^2 + n$ dizisinin terimleri midir?

132 için $n^2 + n - 132 = 0$ denklemini çözeriz. Denklem $(n - 11)(n + 12) = 0$ biçiminde çarpanlarına ayrılır, yani $n = 11$ ya da $n = -12$ olur (@thm:zp-zero-product). Yalnızca $n = 11$ bir konumdur, bu yüzden $132 = a_{11}$ olur.

100 için $n^2 + n - 100 = 0$ denklemini çözeriz. Kök formülü $n = \frac{-1 \pm \sqrt{401}}{2}$ verir (@thm:qf-formula). $20^2 = 400 < 401 < 441 = 21^2$ olduğundan $\sqrt{401}$ bir doğal sayı değildir ve çözümlerin hiçbiri doğal sayı değildir. Yani 100 bir terim değildir. Bunu terimlerden de görebiliriz: $a_9 = 90$ ve $a_{10} = 110$'dur, terimler büyüyor, bu yüzden hiçbir terim 100 değildir.
:::

::: pitfall pit:npt-shift (Sonraki terim, terimin 1 fazlası değildir)
$a_n = n^2$ için Kenji $a_{n+1} = n^2 + 1$ yazıyor. Bu yanlıştır. $a_{n+1}$ simgesi, formülde $n$'nin yerine $n + 1$ koyun demektir. Bu yüzden $a_{n+1} = (n + 1)^2 = n^2 + 2n + 1$ olur. Aynı şekilde $a_{2n} = (2n)^2 = 4n^2$ olur, $2n^2$ değil. Önce yeni indisi parantez içine alın, sonra hesaplayın.
:::

::: check chk:npt-formulas
1. $a_n = 5n - 3$ ve $b_n = \frac{(-1)^n}{n^2}$ dizilerinin ilk dört terimini yazın.
2. $6, 11, 16, 21, \dots$ dizisinin ve $\frac12, \frac14, \frac18, \frac1{16}, \dots$ dizisinin $n$. terimi için bir formül bulun.
3. 200 sayısı, $a_n = 4n - 3$ dizisinin bir terimi midir? Ya 201?
4. $a_n = n^2 - n$ olsun. $a_{n+1}$ ve $a_{2n}$ ifadelerini $n$ cinsinden formüller olarak yazın.
:::
