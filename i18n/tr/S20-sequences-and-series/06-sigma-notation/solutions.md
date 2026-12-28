---
title: Çözümler
source: content/S20-sequences-and-series/06-sigma-notation/solutions.md
source_hash: "29b5d4c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sig-symbol
1. $8 + 7 + 6 + 5 + 4 = 30$.
2. $\sum_{k=1}^{10} k^3$, çünkü $1000 = 10^3$.
3. $\sum_{k=1}^{6} \frac{1}{3^k}$, çünkü $729 = 3^6$.
4. Evet. İkisi de $1 + 8 + 27 + 64 + 125$ demektir. İndis yalnızca bir yer tutucudur.
:::

::: answer chk:sig-counting
1. $30 - 0 + 1 = 31$ terim ve $40 - 15 + 1 = 26$ terim.
2. 20 terim var, bu yüzden toplam $20 \cdot 5 = 100$ olur.
3. $k = j + 1$ koyun: $\sum_{j=0}^{7} 2^j$.
4. $k = j + 4$ koyun: $\sum_{j=1}^{16} \frac1j$.
:::

::: answer chk:sig-rules
1. $2 \cdot \frac{30 \cdot 31}{2} - 30 = 900$.
2. $\sum_{k=1}^{40} k - \sum_{k=1}^{20} k = 820 - 210 = 610$.
3. $4 \cdot 12 - 5 + 10 \cdot 1 = 53$.
4. Hayır. Sol taraf $4 + 9 + 16 + 25 = 54$, sağ taraf ise $30 + 4 = 34$. $k + 1$'in karesi $k^2 + 1$ değildir.
:::

::: answer chk:sig-known
1. $5 \cdot 820 - 80 = 4020$.
2. $\frac{3^8 - 1}{3 - 1} = 3280$.
3. $(2^6 - 1) - 21 = 42$.
4. $n^2 + 4n = 96$ denklemi $(n - 8)(n + 12) = 0$ verir, bu yüzden $n = 8$.
:::

::: answer chk:sig-telescoping
1. Ara terimler birbirini götürür ve toplam $\sqrt{21} - \sqrt{1} = \sqrt{21} - 1 \approx 3.58$ olur.
2. $1 - \frac{1}{10} = \frac{9}{10}$.
3. $\frac{1}{(k + 1)(k + 2)} = \frac{1}{k + 1} - \frac{1}{k + 2}$, bu yüzden toplam $\frac12 - \frac{1}{n + 2} = \frac{n}{2(n + 2)}$ olur.
4. $F(n) = n^2 + n$ olsun. O zaman $F(0) = 0$ ve $F(k) - F(k - 1) = k^2 + k - (k^2 - k) = 2k$ olur.
:::

## Alıştırmalar

::: solution exr:sig-expand
(a) $1 + 8 + 27 + 64 + 125 = 225$. (b) $5 + 8 + 11 + 14 + 17 = 55$. (c) $1 + 2 + 4 + 8 + 16 = 31$. (d) $-1 + 2 - 3 + 4 = 2$.
:::

::: solution exr:sig-write
(a) $\sum_{k=1}^{30} 3k$. (b) $\sum_{k=1}^{50} \frac1k$. (c) $\sum_{k=1}^{19} k(k + 1)$. (d) $\sum_{k=1}^{100} \frac{(-1)^{k+1}}{k}$. Başka biçimler de doğrudur, örneğin (c) için $\sum_{k=2}^{20} (k - 1)k$.
:::

::: solution exr:sig-count
(a) 40. (b) 41. (c) $25 - 7 + 1 = 19$. (d) $2m - m + 1 = m + 1$.
:::

::: solution exr:sig-const
(a) 60. (b) 8 terim var, bu yüzden 32. (c) $n$'ye eşit $n$ terim $n^2$ verir. (d) Terimler $n - 1, n - 2, \dots, 0$ olduğundan toplam $\frac{(n - 1)n}{2}$ olur. Kurallara göre bu, $n^2 - \frac{n(n + 1)}{2}$ ile de aynıdır.
:::

::: solution exr:sig-linear
(a) $4 \cdot 210 - 3 \cdot 20 = 780$. (b) $7 \cdot 30 - 2 \cdot 465 = -720$. (c) $465 - 55 = 410$.
:::

::: solution exr:sig-shift
(a) $k = j + 1$ koyun: $\sum_{j=0}^{9} j^2 = 285$. (b) $k = j + 3$ koyun: $\sum_{j=0}^{9} 2^j = 2^{10} - 1 = 1023$.
:::

::: solution exr:sig-tele-basic
@thm:sig-telescope gereğince: (a) $51^2 - 1^2 = 2600$. (b) $2^{31} - 2 = 2\,147\,483\,646$. (c) $1 - \frac{1}{10} = \frac{9}{10}$.
:::

::: solution exr:sig-true-false
(a) Doğru; @prop:sig-factor önermesi gereğince. (b) Yanlış: 1 sayısı $n$ kez eklenir, bu yüzden sağ taraf $+n$ ile bitmelidir. $n = 2$ ve $a_1 = a_2 = 0$ için sol taraf 2, sağ taraf 1'dir. (c) Yanlış: $a_1 = a_2 = 1$ için sol taraf 2, sağ taraf 4'tür. (d) Doğru, bir kaydırmayla. (e) Yanlış: sol taraf $a_2 + \dots + a_{n+1}$'dir, $a_1$ yoktur. Doğru kural $\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1} - a_1$'dir.
:::

::: solution exr:sig-from-data
(a) $2 \cdot 50 - 3 \cdot 30 + 20 = 30$. (b) $(a_k + 2)^2 = a_k^2 + 4a_k + 4$, bu yüzden toplam $400 + 4 \cdot 50 + 20 \cdot 4 = 680$ olur.
:::

::: solution exr:sig-up-to-2n
$\sum_{k=1}^{n} 2k = 2 \cdot \frac{n(n + 1)}{2} = n(n + 1)$. Aralığı bölme kuralına göre $\sum_{k=n+1}^{2n} k = \frac{2n(2n + 1)}{2} - \frac{n(n + 1)}{2} = \frac{n(3n + 1)}{2}$. $n = 3$ için: $4 + 5 + 6 = 15 = \frac{3 \cdot 10}{2}$.
:::

::: solution exr:sig-alternating
(a) $j = 1$ ile $n$ arasında $(-(2j - 1) + 2j)$ çiftlerinin her biri 1'dir, bu yüzden toplam $n$ olur. (b) $j = 1$ ile 50 arasında $(2j - 1)^2 - (2j)^2 = 1 - 4j$ çiftleri $50 - 4 \cdot 1275 = -5050$ verir.
:::

::: solution exr:sig-tele-odd
Fark $\frac12 \cdot \frac{(2k + 1) - (2k - 1)}{(2k - 1)(2k + 1)} = \frac{1}{(2k - 1)(2k + 1)}$ olur. $b_k = \frac{1}{2k - 1}$ ile toplam $\frac12\left(b_1 - b_{n+1}\right) = \frac12\left(1 - \frac{1}{2n + 1}\right) = \frac{n}{2n + 1}$ olur.
:::

::: solution exr:sig-roots
Payı ve paydayı $\sqrt{k + 1} - \sqrt{k}$ ile çarpın. Payda $(k + 1) - k = 1$ olur. Bu yüzden toplam $\sqrt{100} - \sqrt{1} = 9$ olur.
:::

::: solution exr:sig-factorial
$(k + 1)! - k! = (k + 1)k! - k! = k \cdot k!$. $b_k = k!$ ile toplam $(n + 1)! - 1! = (n + 1)! - 1$ olur. $n = 3$ için: $1 + 4 + 18 = 23 = 24 - 1$.
:::

::: solution exr:sig-terms-from-sums
$a_1 = 2$ ve $a_2 = 12 - 2 = 10$. $k \ge 1$ için $a_k = k^2(k + 1) - (k - 1)^2 k = 3k^2 - k$. @prop:sig-guess önermesiyle kontrol edin: $F(n) = n^2(n + 1)$ için $F(0) = 0$ ve aynı hesapla $F(k) - F(k - 1) = 3k^2 - k$ olur.
:::

::: hint exr:sig-tele-three
$b_k = \frac{1}{k(k + 1)}$ koyun. Cevap $\frac14 - \frac{1}{2(n + 1)(n + 2)}$'dir.
:::

::: hint exr:sig-factorial-fraction
Toplamlar $\frac12$, $\frac56$, $\frac{23}{24}$'tür. $\frac{k}{(k + 1)!} = \frac{1}{k!} - \frac{1}{(k + 1)!}$ olduğunu gösterin.
:::

::: hint exr:sig-k-two-k
$2S = \sum_{k=2}^{n+1} (k - 1)2^k$. $2S - S$ içinde $k = 2$ ile $n$ arasındaki terimler $-\sum_{k=2}^{n} 2^k$ verir.
:::
