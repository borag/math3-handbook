---
title: Çözümler
source: content/S20-sequences-and-series/08-proof-by-induction/solutions.md
source_hash: "5c54eafe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dmn-patterns
1. $p(10) = 151$ ve $p(11) = 173$. İkisi de asaldır.
2. $p(41) = 41^2 + 41 + 41 = 41(41 + 2) = 41 \cdot 43$.
3. $3, 5, 17, 257$.
4. $n = 11$ için $11^2 - 11 + 11 = 121 = 11^2$ olur ve bu bir asal sayı değildir.
:::

::: answer chk:dmn-principle
1. $P(1)$ doğrudur ve her $n \ge 1$ için $P(n)$, $P(n + 1)$'i gerektirir.
2. $P(1)$: $2 = 1 \cdot 2$. $P(n)$: $2 + 4 + \dots + 2n = n(n + 1)$. $P(n + 1)$: $2 + 4 + \dots + 2n + 2(n + 1) = (n + 1)(n + 2)$.
3. Başlangıç adımı $2 = 2$'dir. Tümevarım adımında $P(n + 1)$'in sol tarafı, tümevarım hipotezi gereğince $n(n + 1) + 2(n + 1) = (n + 1)(n + 2)$ olur.
4. 1'den 500'e kadar olan dominolar devrilir. 501. domino ve ondan sonrakiler ayakta kalır.
:::

::: answer chk:dmn-sums
1. Başlangıç adımı: $2 = 2^2 - 2$. Adım: $2 + \dots + 2^n + 2^{n + 1} = 2^{n + 1} - 2 + 2^{n + 1} = 2^{n + 2} - 2$.
2. $(n + 1)(n + 2)$.
3. $\frac12 + \frac16 + \frac1{12} = \frac34$ ve $\frac{3}{3 + 1} = \frac34$.
4. $M_1, \dots, M_5 = 1, 3, 7, 15, 31$ ve $2^5 - 1 = 31$.
:::

::: answer chk:dmn-divisibility
1. Başlangıç adımı: $3 - 1 = 2$. Adım: $3^{n + 1} - 1 = 3(3^n - 1) + 2$, yani iki çift sayının toplamı.
2. $(n + 1)^3 - (n + 1) = (n^3 - n) + 3n(n + 1)$. İkinci parça 3'e bölünebilir. $n(n + 1)$ çift olduğu için 6'ya da bölünebilir.
3. $n = 1, 4, 5, 6$ için doğru, $n = 2, 3$ için yanlıştır ($9 = 9$ ve $27 < 28$). İspat $m = 4$'ten başlardı.
4. $m = 7$: $1 \cdot 2 \cdots 6 = 720 < 729 = 3^6$ ama $1 \cdot 2 \cdots 7 = 5040 > 2187 = 3^7$.
:::

::: answer chk:dmn-pitfalls
1. $n = n + 1$ ise iki tarafa 1 ekleyin: $n + 1 = n + 2$, bu da $P(n + 1)$'dir. Ama $P(1)$ önermesi $1 = 2$ der, yani başlangıç adımı yoktur.
2. $n \ge 2$ için, $n + 1 \ge 3$ atlık grupta ortada bir at olduğunda.
3. $84 = 4 \cdot 21$, $4 = 2 \cdot 2$, $21 = 3 \cdot 7$, dolayısıyla $84 = 2 \cdot 2 \cdot 3 \cdot 7$.
4. $F_{10} F_8 - F_9^2 = 55 \cdot 21 - 34^2 = 1155 - 1156 = -1$ ve $(-1)^9 = -1$.
:::

## Alıştırmalar

::: solution exr:dmn-write
(a) $P(1)$: $1 = 1 \cdot 1$. $P(n + 1)$: $1 + 5 + \dots + (4n - 3) + (4n + 1) = (n + 1)(2n + 1)$. (b) $P(1)$: 6 sayısı 6'ya bölünebilir. $P(n + 1)$: $7^{n + 1} - 1$ sayısı 6'ya bölünebilir. (c) $P(1)$: $3 \ge 3$. $P(n + 1)$: $3^{n + 1} \ge 2n + 3$.
:::

::: solution exr:dmn-three-step
Başlangıç adımı: $1 = \frac{1 \cdot 2}{2}$. Adım: $\frac{n(3n - 1)}{2} + (3n + 1) = \frac{3n^2 + 5n + 2}{2} = \frac{(n + 1)(3n + 2)}{2}$. Bu, $n + 1$ için formüldür.
:::

::: solution exr:dmn-product
$2 \cdot \frac32 \cdot \frac43 = 4$. Tahmin: $n$ çarpanlı çarpım $n + 1$'dir. Başlangıç adımı: $1 + 1 = 2$. Adım: $(n + 1)\left(1 + \frac1{n + 1}\right) = (n + 1) + 1 = n + 2$.
:::

::: solution exr:dmn-find-error
Linh, göstermesi gereken $P(n + 1)$'den başlıyor ve $P(n)$'ye ulaşıyor. Bu, “$P(n + 1)$, $P(n)$'yi gerektirir” önermesini ispatlar ve yön yanlıştır. Doğru adım, tümevarım hipotezine göre şudur: $2 + \dots + 2n + 2(n + 1) = n(n + 1) + 2(n + 1) = (n + 1)(n + 2)$.
:::

::: solution exr:dmn-neighbours
Başlangıç adımı: $2 = \frac{1 \cdot 2 \cdot 3}{3}$. Adım: $\frac{n(n + 1)(n + 2)}{3} + (n + 1)(n + 2) = \frac{(n + 1)(n + 2)(n + 3)}{3}$.
:::

::: solution exr:dmn-guess-thirds
$S_1 = \frac14$, $S_2 = \frac27$, $S_3 = \frac3{10}$. Tahmin: $S_n = \frac{n}{3n + 1}$. Adım: $\frac{n}{3n + 1} + \frac1{(3n + 1)(3n + 4)} = \frac{3n^2 + 4n + 1}{(3n + 1)(3n + 4)} = \frac{(3n + 1)(n + 1)}{(3n + 1)(3n + 4)} = \frac{n + 1}{3n + 4}$.
:::

::: solution exr:dmn-six
Başlangıç adımı: $1 + 5 = 6$. Adım: $(n + 1)^3 + 5(n + 1) = (n^3 + 5n) + 3n(n + 1) + 6$. $n(n + 1)$ çift olduğu için $3n(n + 1)$ sayısı 6'ya bölünebilir. Diğer iki parça da 6'ya bölünebilir.
:::

::: solution exr:dmn-cubes
$2^9 = 512 < 729 = 9^3$ ve $2^{10} = 1024 > 1000 = 10^3$. $n \ge 10$ için adım: $2^{n + 1} > 2n^3 > \left(\frac{n + 1}{n}\right)^3 n^3 = (n + 1)^3$, çünkü $\left(\frac{n + 1}{n}\right)^3 \le 1.1^3 = 1.331 < 2$.
:::

::: solution exr:dmn-recursive
$a_2 = 4$, $a_3 = 10$, $a_4 = 28$, dolayısıyla $a_n = 3^{n - 1} + 1$. Başlangıç adımı: $3^0 + 1 = 2$. Adım: $a_{n + 1} = 3(3^{n - 1} + 1) - 2 = 3^n + 1$.
:::

::: solution exr:dmn-fib-bound
Başlangıç adımları: $F_1 = 1 < 2$ ve $F_2 = 1 < 4$. Adım: $F_n < 2^n$ ve $F_{n + 1} < 2^{n + 1}$ ise $F_{n + 2} = F_{n + 1} + F_n < 2^{n + 1} + 2^n < 2^{n + 1} + 2^{n + 1} = 2^{n + 2}$.
:::

::: solution exr:dmn-lines
Bir doğru $2 = 1 + 1$ bölge oluşturur. Yeni $n + 1$. doğru, eski $n$ doğruyu $n$ farklı noktada keser ve bu noktalar onu $n + 1$ parçaya ayırır. Her parça eski bir bölgeyi ikiye böler, yani $n + 1$ yeni bölge oluşur: $1 + \frac{n(n + 1)}{2} + (n + 1) = 1 + \frac{(n + 1)(n + 2)}{2}$.
:::

::: solution exr:dmn-coins
$8 = 3 + 5$, $9 = 3 + 3 + 3$ ve $10 = 5 + 5$. $n + 1 \ge 11$ için $n - 2$ tutarı en az 8'dir, dolayısıyla hipotezle ödenebilir. Buna 3'lük bir madenî para ekleyin.
:::

::: hint exr:dmn-binary
Başlangıç adımı: $1 = 2^0$. Adım: $2^k$, 2'nin $2^k \le n + 1$ koşulunu sağlayan en büyük kuvveti olsun. $n + 1 = 2^k$ ise işimiz bitti. Değilse $n + 1 - 2^k$ sayısı 1 ile $n$ arasındadır ve $2^k$'den küçüktür, dolayısıyla onun yazılışındaki 2 kuvvetlerinin hepsi $2^k$'den farklıdır.
:::

::: hint exr:dmn-fib-add
$m = 3$, $n = 4$ için: $F_7 = 13 = 1 \cdot 3 + 2 \cdot 5$. Başlangıç adımları: $n = 1$ için $F_{m + 1} = F_{m - 1} + F_m$, $n = 2$ için $F_{m + 2} = F_{m - 1} + 2F_m = F_{m + 1} + F_m$. Adım: $n$ ve $n + 1$ için eşitlikleri toplayın.
:::

::: hint exr:dmn-all-equal
$n = 1$, $a = 2$ ve $b = 1$ deneyin. O zaman $b - 1 = 0$ olur ve bu sayı $\ge 1$ olan bir doğal sayı değildir, dolayısıyla $P(1)$ uygulanamaz.
:::

::: hint exr:dmn-squares-bound
“$< 2$” önermesinden adım yalnızca “$< 2 + \frac1{(n + 1)^2}$” sonucunu verir. Daha güçlü önerme için $2 - \frac1n + \frac1{(n + 1)^2} \le 2 - \frac1{n + 1}$ olduğunu gösterin. Bu, $n^2 + 2n \le (n + 1)^2$ eşitsizliğine iner.
:::
