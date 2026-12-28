---
title: "Bildiğiniz toplamlar"
source: content/S20-sequences-and-series/06-sigma-notation/04-sig-known.md
source_hash: "b2c8c79d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 ve 5 ile S18 kitabı birkaç toplam için formüller buldu. $\sum$ işaretiyle bunlar kısa satırlara dönüşür ve @sec:sig-rules kısmındaki kurallarla çok daha fazla toplam verir.

## Kısa bir tablo

| toplam | değer | nerede |
|---|---|---|
| $\displaystyle\sum_{k=1}^{n} 1$ | $n$ | @prop:sig-constant |
| $\displaystyle\sum_{k=1}^{n} k$ | $\dfrac{n(n + 1)}{2}$ | @prop:gau-first-n |
| $\displaystyle\sum_{k=1}^{n} (2k - 1)$ | $n^2$ | @prop:gau-odd |
| $\displaystyle\sum_{k=0}^{n-1} r^k$, $r \ne 1$ | $\dfrac{r^n - 1}{r - 1}$ | @prop:cmpd-sum |

Son satır, S18 kitabındaki kuvvetler toplamıdır. Bölüm 5 böyle bir toplama [[geometric-sum|geometrik seri]] der (@thm:gsm-sum) ve onu birikim ve krediler için kullanır. $r = 2$ için $\sum_{k=0}^{n-1} 2^k = 2^n - 1$ çıkar. Bu, @prop:dbl-sum önermesindeki ikiye katlama toplamıdır. İndisin nereden başladığına dikkat edin. $\sum_{k=0}^{n-1} r^k$ toplamının $1, r, \dots, r^{n-1}$ biçiminde $n$ terimi vardır. $\sum_{k=1}^{n} r^k$ toplamının $r, r^2, \dots, r^n$ biçiminde $n$ terimi vardır ve bu toplam, birinci toplamın $r$ katıdır.

## Doğrusal terimler

Bir [[arithmetic-sequence|aritmetik dizinin]] her terimi $a_k = a_1 + (k - 1)d$ biçimindedir. Böylece kurallar, @thm:gau-sum için üçüncü bir ispat verir:
$$ \sum_{k=1}^{n} \left(a_1 + (k - 1)d\right) = n a_1 + d \sum_{k=1}^{n} (k - 1) = n a_1 + d \cdot \frac{(n - 1)n}{2}. $$
Burada $\sum_{k=1}^{n} (k - 1) = \sum_{j=0}^{n-1} j$ eşitliği bir kaydırmayla gelir ve $j = 0$ terimi hiçbir şey eklemez. Kurallar sayesinde aritmetik serinin formülünü ezberlememiz gerekmez. Terimi, @fig:sig-linear içindeki gibi sabit bir parçaya ve $k$ içeren bir parçaya ayırırız.

::: figure fig:sig-linear {fig=s20-sig-linear width=0.65}
$k = 1$ ile 5 arasında $3k + 2$ terimleri, birer sütun olarak. Her sütunun yüksekliği 2 olan açık renkli bir tabanı ve yüksekliği $3k$ olan koyu renkli bir parçası var. Tabanlar $5 \cdot 2 = 10$ alanlı bir dikdörtgen oluşturur, koyu parçalar ise her biri $1 + 2 + 3 + 4 + 5 = 15$ olan üç merdiven oluşturur. Toplam $10 + 45 = 55$ eder.
:::

::: example ex:sig-arith-again (Koltuk sıraları)
Bir salonda 25 sıra var. $k$. sırada $14 + 2k$ koltuk var. Bütün koltukların sayısı şudur:
$$ \sum_{k=1}^{25} (14 + 2k) = 25 \cdot 14 + 2 \cdot \frac{25 \cdot 26}{2} = 350 + 650 = 1000. $$
:::

## Karışık terimler

Bir terim, tablodaki türleri karıştırabilir. Terimi parçalara ayırın ve her parça için tablonun bir satırını kullanın.

::: example ex:sig-mixed (Kuvvetler ve doğal sayılar)
$\sum_{k=1}^{10} \left(2^k + 4k\right)$ toplamını hesaplayın. @prop:sig-add gereğince toplam şudur:
$$ \sum_{k=1}^{10} 2^k + 4\sum_{k=1}^{10} k. $$
Birinci toplam $2 + 4 + \dots + 1024 = 2\sum_{k=0}^{9} 2^k = 2(2^{10} - 1) = 2046$ eder. İkinci parça $4 \cdot 55 = 220$ eder. Toplam 2266'dır.
:::

## Cevabı ikinci dereceden olan toplamlar

Bölüm 3'te @prop:gau-quadratic önermesi, bir aritmetik dizinin toplamlarının $S_n = pn^2 + qn$ kuralına uyduğunu göstermişti. Kurallar aynı gerçeği tek satırda verir. $a_k = ck + e$ ise şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} (ck + e) = c \cdot \frac{n(n + 1)}{2} + en = \frac{c}{2} n^2 + \left(\frac{c}{2} + e\right) n. $$

::: example ex:sig-find-n (Kaç terim?)
Hangi $n$ için $\sum_{k=1}^{n} (2k + 3) = 165$ olur? Kurallara göre toplam $n(n + 1) + 3n = n^2 + 4n$ eder. Böylece $n^2 + 4n - 165 = 0$ olur ve bu, $(n - 11)(n + 15) = 0$ biçiminde çarpanlarına ayrılır. Yalnızca $n = 11$ en az 1 olan bir doğal sayıdır. Kontrol edin: $5, 7, \dots, 25$ terimlerinin toplamı $\frac{11(5 + 25)}{2} = 165$ eder.

160 toplamı için denklem $n^2 + 4n - 160 = 0$ olur ve kökleri $-2 \pm \sqrt{164}$ sayılarıdır. Bunlar doğal sayı değildir, bu yüzden hiçbir $n$ için toplam 160 olmaz. Toplamlar $n = 10$ için 140'tan $n = 11$ için 165'e atlar.
:::

Tabloda $\sum k^2$ ya da $\sum k^3$ için henüz bir satır yok. Bu toplamları Bölüm 9 bulur. O zaman kurallar, $k$'ye göre derecesi en çok 3 olan her polinomun toplamını verir.

::: check chk:sig-known
1. $\sum_{k=1}^{40} (5k - 2)$ toplamını hesaplayın.
2. $\sum_{k=0}^{7} 3^k$ toplamını hesaplayın.
3. $\sum_{k=1}^{6} \left(2^{k-1} - k\right)$ toplamını hesaplayın.
4. Hangi $n$ için $\sum_{k=1}^{n} (2k + 3) = 96$ olur?
:::
