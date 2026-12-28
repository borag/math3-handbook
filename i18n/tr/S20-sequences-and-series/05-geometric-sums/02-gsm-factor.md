---
title: "Bir çarpanlara ayırma kuralı ve negatif oranlar"
source: content/S20-sequences-and-series/05-geometric-sums/02-gsm-factor.md
source_hash: "32684b49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:gsm-sum formülünü tersinden okuyun, çarpanlara ayırmak için bir kurala dönüşür. Bu kural, bazı büyük sayıların asal olmadığını uzun bir bölen aramadan gösterir. Terimden terime işareti değişen toplamları da çözer.

## $x^n - 1$ ifadesini çarpanlarına ayırmak

::: proposition prop:gsm-factor ($x^n - 1$ ifadesinin çarpanları)
Her $x$ sayısı ve her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ x^n - 1 = (x - 1)\left(x^{n-1} + x^{n-2} + \dots + x + 1\right). $$
:::

::: proof
Sağ tarafı çarpın. $x$ çarpanı parantezi $x^n + x^{n-1} + \dots + x$ yapar, $-1$ çarpanı da $-x^{n-1} - \dots - x - 1$ verir. $x^{n-1}, \dots, x$ terimleri bir kez $+$ ile, bir kez $-$ ile görünür, bu yüzden birbirini götürür. Geriye $x^n - 1$ kalır.
:::

$n = 2$ için bu, S15'teki [[difference-of-squares]] ifadesidir: $x^2 - 1 = (x - 1)(x + 1)$. $n = 3$ için $x^3 - 1 = (x - 1)(x^2 + x + 1)$ olur. İspat, @thm:gsm-sum ispatının aynısıdır ama bölme yapmaz, bu yüzden $x = 1$ için de geçerlidir.

::: proposition prop:gsm-difference ($x^n - y^n$ ifadesinin çarpanları)
Her $x$ ve $y$ sayısı ve her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ x^n - y^n = (x - y)\left(x^{n-1} + x^{n-2}y + \dots + xy^{n-2} + y^{n-1}\right). $$
Parantezin her teriminde iki üssün toplamı $n - 1$'dir.
:::

::: proof
$y = 0$ ise iki taraf da $x^n$ olur. $y \ne 0$ ise @prop:gsm-factor içinde $t = \frac{x}{y}$ alın:
$$ t^n - 1 = (t - 1)\left(t^{n-1} + \dots + t + 1\right). $$
İki tarafı $y^n = y \cdot y^{n-1}$ ile çarpın. Sol taraf $x^n - y^n$ olur. Sağ tarafta $y(t - 1) = x - y$ olur ve parantezin her terimi için $y^{n-1}t^k = x^k y^{n-1-k}$ olur.
:::

Yani $x$ ve $y$ doğal sayı olduğunda $x - y$, $x^n - y^n$ sayısını böler. Örneğin $7 - 3 = 4$, her $n$ için $7^n - 3^n$ sayısını böler: $7^2 - 3^2 = 40$ ve $7^3 - 3^3 = 316 = 4 \cdot 79$.

## Asal olmayan sayılar

$2^n - 1$ sayıları $1, 3, 7, 15, 31, 63, 127, \dots$ dizisidir. Bunlar, @prop:dbl-sum içindeki $1 + 2 + \dots + 2^{n-1}$ toplamlarıdır. Bazıları asaldır, bazıları değildir. Çarpanlara ayırma kuralı nereye bakacağınızı gösterir.

::: proposition prop:gsm-not-prime ($2^n - 1$ ne zaman asal değildir)
$n = km$ olsun; burada $k \ge 2$ ve $m \ge 2$ birer doğal sayıdır. O zaman $2^k - 1$, $2^n - 1$ sayısını böler ve $2^n - 1$ bir [[prime-number]] değildir.
:::

::: proof
@prop:gsm-factor içinde $n$ yerine $m$ yazın ve $x = 2^k$ alın:
$$ 2^n - 1 = \left(2^k\right)^m - 1 = \left(2^k - 1\right)\left(2^{k(m-1)} + \dots + 2^k + 1\right). $$
$k \ge 2$ olduğundan ilk çarpan en az 3'tür. $m \ge 2$ olduğundan ikinci çarpan en az $2^k + 1$'dir, yani o da 1'den büyüktür. Demek ki $2^n - 1$, 1'den büyük iki doğal sayının çarpımıdır.
:::

Örneğin $2^6 - 1 = 63$ ve hem $2^2 - 1 = 3$ hem $2^3 - 1 = 7$ sayısı 63'ü böler. Bunun karşıtı doğru değildir: 11 asaldır ama $2^{11} - 1 = 2047 = 23 \cdot 89$ olur. Yani önerme bazı sayıların asal olmadığını gösterir ama bir sayının asal olduğunu hiçbir zaman göstermez.

## Negatif oranlar

@thm:gsm-sum, $r \ne 1$ olan her oran için, negatif oran için de geçerlidir. O zaman terimlerin işaretleri terimden terime değişir.

::: example ex:gsm-negative (Değişen işaretler)
(a) $1 - 3 + 9 - 27 + 81$ toplamını bulun. Burada $a = 1$, $r = -3$ ve $n = 5$ olur:
$$ S_5 = \frac{1 - (-3)^5}{1 - (-3)} = \frac{1 + 243}{4} = 61. $$
(b) $n$ terimli $1 - \frac12 + \frac14 - \frac18 + \dots$ toplamını bulun. Burada $r = -\frac12$ olduğundan şu eşitlik geçerlidir:
$$ S_n = \frac{1 - \left(-\frac12\right)^n}{1 + \frac12} = \frac23\left(1 - \left(-\frac12\right)^n\right). $$
:::

\(b) için toplamlar $1, 0.5, 0.75, 0.625, 0.6875, \dots$ olur. $\frac23$'nin bir sağına, bir soluna sıçrarlar ve her sıçrama bir önceki sıçramanın yarısıdır. Böylece $\frac23$'ye iki yandan yaklaşırlar.

## Bir dizinin bir parçası

Bazen bir toplam, bir geometrik dizinin ortasından başlar. O zaman parçanın ilk terimini $a$ alın ve parçanın terimlerini sayın.

::: example ex:gsm-part ($2^{10}$ ile $2^{19}$ arası)
$2^{10} + 2^{11} + \dots + 2^{19}$ toplamının $19 - 10 + 1 = 10$ terimi, ilk terimi $2^{10}$ ve oranı 2'dir. Bu yüzden toplam $2^{10}\left(2^{10} - 1\right) = 1024 \cdot 1023 = 1\,047\,552$ olur.
:::

::: check chk:gsm-factor
1. @prop:gsm-factor ile $x^4 - 1$ ifadesini çarpanlarına ayırın, sonra çarpanlarına daha da ayırın.
2. Hesap makinesi kullanmadan $2^{15} - 1$ sayısının 1'den ve kendisinden başka bir bölenini bulun.
3. $2 - 6 + 18 - 54 + 162 - 486$ toplamını bulun.
4. $3^5 + 3^6 + \dots + 3^{12}$ toplamını bulun.
:::
