---
title: Çözümler
source: content/S20-sequences-and-series/05-geometric-sums/solutions.md
source_hash: "bed062e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gsm-formula
1. Son terim $2 \cdot 5^7$ olduğu için 8 terim vardır ve toplam $2 \cdot \frac{5^8 - 1}{4} = 195\,312$ olur.
2. $4 \cdot \frac{3^n - 1}{2} = 4372$ eşitliğinden $3^n = 2187 = 3^7$ bulunur, yani $n = 7$.
3. $S_n = 2\left(2^n - 1\right)$ olduğu için, @prop:gsm-sums-rule ile $c = 2$ ve $r = 2$ alınca $a_1 = 2$ ve oran 2 bulunur.
:::

::: answer chk:gsm-factor
1. $x^4 - 1 = (x - 1)\left(x^3 + x^2 + x + 1\right)$. Ayrıca $x^3 + x^2 + x + 1 = x^2(x + 1) + (x + 1)$ olduğundan $x^4 - 1 = (x - 1)(x + 1)\left(x^2 + 1\right)$ olur.
2. $15 = 3 \cdot 5$ olduğu için, @prop:gsm-not-prime gereği $2^3 - 1 = 7$ ve $2^5 - 1 = 31$ sayılarının ikisi de $2^{15} - 1 = 32\,767$ sayısını böler.
3. $a = 2$, $r = -3$, $n = 6$: $2 \cdot \frac{1 - (-3)^6}{1 + 3} = \frac{2(1 - 729)}{4} = -364$.
4. $a = 3^5$ ve $r = 3$ ile sekiz terim: $243 \cdot \frac{3^8 - 1}{2} = 243 \cdot 3280 = 797\,040$.
:::

::: answer chk:gsm-savings
1. $n = 20$ çeyrek yıl: $250 \cdot \frac{1.01^{20} - 1}{0.01} \approx 5504.75$.
2. $P = \frac{30\,000 \cdot 0.04}{1.04^{10} - 1} \approx 2498.73$.
3. $g = i$ için $q$ oranı 1 olur ve @thm:gsm-sum teoremindeki kesirli formül kullanılamaz. $n$ terimin her biri $D(1 + i)^{n-1}$ olduğu için plandaki birikim $nD(1 + i)^{n-1}$ olur.
:::

::: answer chk:gsm-loans
1. $5000 \cdot 1.03^{-4} \approx 4442.44$.
2. $300 \cdot \frac{1 - 1.005^{-60}}{0.005} \approx 15\,517.67$.
3. $P = \frac{9000 \cdot 0.01}{1 - 1.01^{-24}} \approx 423.66$. İlk satır: faiz 90.00, kapatılan borç 333.66, kalan borç 8666.34.
4. $3547.93 \cdot 1.06^4 \approx 4479.18$ olur ve bu, yuvarlama farkıyla tabloyla uyuşur.
:::

::: answer chk:gsm-how-long
1. $n = -\frac{\log(1 - \frac{50}{150})}{\log 1.01} \approx 40.7$, yani 41 ödeme.
2. Bir aylık faiz 160'tır ve bu, ödemeden fazladır. @prop:gsm-how-many gereği borç hiçbir zaman azalmaz, tersine büyür.
3. B teklifinin bugünkü değeri $3600 \cdot \frac{1 - 1.04^{-3}}{0.04} \approx 9990.33$'tür, yani B teklifi biraz daha ucuzdur.
:::

## Alıştırmalar

::: solution exr:gsm-sums
(a) Sekiz terim: $5 \cdot \frac{3^8 - 1}{2} = 16\,400$. (b) Yedi terim: $\frac{1 - 3^{-7}}{1 - \frac13} = \frac{3}{2} \cdot \frac{2186}{2187} = \frac{1093}{729}$. (c) $1024 = 2 \cdot 2^9$ olduğu için $r = -2$ ile 10 terim vardır: $2 \cdot \frac{1 - (-2)^{10}}{3} = -682$.
:::

::: solution exr:gsm-count-terms
(a) $2916 = 4 \cdot 3^6$ olduğu için 7 terim vardır ve toplam $4 \cdot \frac{3^7 - 1}{2} = 4372$ olur. (b) $31.25 = 1000 \cdot \left(\frac12\right)^5$ olduğu için 6 terim vardır ve toplam $2000\left(1 - \frac{1}{64}\right) = 1968.75$ olur.
:::

::: solution exr:gsm-st-ives
$7 + 49 + 343 + 2401 = 7 \cdot \frac{7^4 - 1}{6} = 2800$. Bu, $2801 - 1$ demektir: papirüsteki 2801 sayısı, önüne 1 terimi eklenmiş aynı toplamdır. Adam da sayılırsa toplam 2801 olur.
:::

::: solution exr:gsm-annuity-values
(a) $150 \cdot \frac{1.0035^{180} - 1}{0.0035} \approx 37\,523.42$. (b) $1.0035 \cdot 37\,523.42 \approx 37\,654.75$. Canan $180 \cdot 150 = 27\,000$ öder, bu yüzden (a) maddesindeki 10 523.42 faizdir.
:::

::: solution exr:gsm-present-values
$2000 \cdot \frac{1 - 1.04^{-8}}{0.04} \approx 13\,465.49$. Son ödemenin tek başına bugünkü değeri $2000 \cdot 1.04^{-8} \approx 1461.38$'dir.
:::

::: solution exr:gsm-loan-payment
$P = \frac{15\,000 \cdot 0.006}{1 - 1.006^{-48}} \approx 360.59$. Ödemelerin toplamı $48 \cdot 360.59 = 17\,308.32$ olur, yani faiz yaklaşık 2308.32'dir.
:::

::: solution exr:gsm-table
$P = \frac{6000 \cdot 0.08}{1 - 1.08^{-3}} \approx 2328.20$. 1. yıl: faiz 480.00, kapatılan borç 1848.20, kalan borç 4151.80. 2. yıl: faiz 332.14, kapatılan borç 1996.06, kalan borç 2155.74. 3. yıl: faiz 172.46, kapatılan borç 2155.74, kalan borç 0.00. Borcu kapatan kısımlar 1.08 çarpanıyla büyür.
:::

::: solution exr:gsm-factor-numbers
(a) $12 = 2 \cdot 6 = 3 \cdot 4 = 4 \cdot 3 = 6 \cdot 2$. @prop:gsm-not-prime gereği $2^2 - 1 = 3$, $2^3 - 1 = 7$, $2^4 - 1 = 15$ ve $2^6 - 1 = 63$ sayıları $2^{12} - 1$ sayısını böler. (b) $2^{12} - 1 = 4095 = 63 \cdot 65 = 3^2 \cdot 5 \cdot 7 \cdot 13$.
:::

::: solution exr:gsm-find-ratio
$3\left(1 + r + r^2\right) = 39$ eşitliğinden $r^2 + r - 12 = 0$ bulunur, yani $(r - 3)(r + 4) = 0$. $r = 3$ için: $3 + 9 + 27$. $r = -4$ için: $3 - 12 + 48$.
:::

::: solution exr:gsm-from-sums
$S_n = 1 \cdot \left(4^n - 1\right)$ olduğu için, @prop:gsm-sums-rule ile $c = 1$ ve $r = 4$ alınca $a_1 = 3$ ve oran 4 bulunur. Sonra $a_6 = 3 \cdot 4^5 = 3072$. Kontrol: $S_2 - S_1 = 15 - 3 = 12 = 3 \cdot 4$.
:::

::: solution exr:gsm-divides
@prop:gsm-difference gereği $x - y$, $x^n - y^n$ sayısını böler. (a) $7 - 1 = 6$. (b) $11 - 4 = 7$. (c) $n$ tek sayı ise $5^n + 1 = 5^n - (-1)^n$ olur ve $5 - (-1) = 6$ bunu böler.
:::

::: solution exr:gsm-pension
(a) Emekli maaşının bugünkü değeri: $30\,000 \cdot \frac{1 - 1.003^{-240}}{0.003} \approx 5\,127\,228.18$. (b) $P \cdot \frac{1.004^{420} - 1}{0.004} = 5\,127\,228.18$ eşitliğinden $P \approx 4717.29$ bulunur, yani ayda 4717.29 lira.
:::

::: solution exr:gsm-how-long-loan
İlk ayın faizi 60'tır. 400 ile: $n = -\frac{\log 0.85}{\log 1.005} \approx 32.6$, yani 33 ödeme. 250 ile: $n = -\frac{\log 0.76}{\log 1.005} \approx 55.0$, yani 56 ödeme. Başlangıçta borcu yalnızca faizi aşan kısım kapatır: 340 liraya karşılık 190 lira, yani neredeyse iki katı.
:::

::: solution exr:gsm-phone
Ödemelerin bugünkü değeri $2000 \cdot \frac{1 - 1.01^{-24}}{0.01} \approx 42\,486.77$ liradır ve bu 45 000 liradan azdır, yani aylık ödemek daha ucuzdur. Ödemelerin toplamı 48 000 liradır ama bu hesap, paranın her ödeme gününe kadar kazandığı faizi hesaba katmaz.
:::

::: hint exr:gsm-perfect
$N = 2^{n-1}p$ sayısının bölenleri $k = 0, 1, \dots, n - 1$ için $2^k$ ve $2^k p$ sayılarıdır. Hepsini @thm:gsm-sum ile toplayın ve toplamın $2N$ olduğunu gösterin.
:::

::: hint exr:gsm-weighted-sum
$T - xT$ değerini hesaplayın. Sonuç, bir geometrik seriden bir terim çıkarılarak elde edilir. Cevap $T = \frac{1 - (n + 1)x^n + nx^{n+1}}{(1 - x)^2}$ olur.
:::

::: hint exr:gsm-bound
Eklenen her ödeme pozitif bir bugünkü değer ekler. @thm:gsm-present teoreminde $(1 + i)^{-n}$ sayısı pozitiftir. $\frac{P}{i}$ tutarındaki bir fon her dönem $P$ faiz öder ve hiçbir zaman azalmaz.
:::
