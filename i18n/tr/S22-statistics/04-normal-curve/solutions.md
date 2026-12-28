---
title: Çözümler
source: content/S22-statistics/04-normal-curve/solutions.md
source_hash: "b4306aa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nor-density
1. Bölge, alanı $4 \times 0.25 = 1$ olan bir dikdörtgendir. 1 ile 2.5 arasındaki oran $1.5 \times 0.25 = 0.375$'tir.
2. Hayır. Eğrinin altındaki alan $3 \times 0.5 = 1.5$'tir, 1 değil.
3. Eğri $x = 5$ doğrusuna göre simetriktir, bu yüzden @prop:nor-symmetric-median önermesi gereğince ortanca 5 dakikadır. Kontrol: 5'in solundaki alan $5 \times 0.1 = 0.5$'tir.
:::

::: answer chk:nor-standard
1. $\varphi(2) = \frac{e^{-2}}{\sqrt{2\pi}} \approx \frac{0.1353}{2.5066} \approx 0.0540$.
2. Simetri nedeniyle $\varphi(-0.7) = \varphi(0.7)$ ve $z \ge 0$ için $\varphi$ azaldığından $\varphi(0.7) > \varphi(0.9)$. Yani $\varphi(-0.7)$ daha büyüktür.
3. Hayır. $\varphi$'nin en büyük değeri $\varphi(0) \approx 0.3989$'dur ve bu 0.5'ten küçüktür.
:::

::: answer chk:nor-areas
1. $-0.4$'ün solunda: $1 - \Phi(0.4) = 1 - 0.6554 = 0.3446$. $-0.4$'ün sağında: $1 - 0.3446 = 0.6554$. $-0.4$ ile $1.1$ arasında: $0.8643 - 0.3446 = 0.5197$.
2. $2\big(1 - \Phi(2.5)\big) = 2 \times 0.0062 = 0.0124$.
3. @prop:nor-rules önermesinin 3. maddesi gereğince $\Phi(-0.3) = 1 - \Phi(0.3)$. Nedeni $y$ eksenine göre yansımadır: bu yansıma, $-0.3$'ün solundaki alanı $0.3$'ün sağındaki alanın üzerine taşır.
:::

::: answer chk:nor-any
1. $184 = 170 + 2 \times 7$, yani ortalamanın iki standart sapma üstündedir. Yaklaşık %95, ortalamadan en çok iki standart sapma uzakta kalır ve kalan %5 iki kuyruk arasında eşit bölünür. Yani yaklaşık %2.5 184 cm'den uzundur.
2. Uçların $z$ değerleri $z = \frac{163 - 170}{7} = -1$ ve $z = \frac{180.5 - 170}{7} = 1.5$'tir. Oran $\Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 = 0.7745$'tir.
3. Bir yoğunluk eğrisinin yüksekliği bir oran değildir. $\sigma = 0.5$ olan eğri, standart eğrinin yarısı kadar geniş ve iki katı kadar yüksektir, bu yüzden alanı hâlâ 1'dir.
:::

::: answer chk:nor-data
1. “En çok 90”, 90.5'in solundaki alandır ve $z = \frac{90.5 - 100}{9.13} \approx -1.04$'tür. Tablo $\Phi(1.04) \approx 0.851$ verir, bu yüzden olasılık yaklaşık $1 - 0.851 = 0.149$'dur. Bir bilgisayar tam değeri 0.1487 olarak verir.
2. 100 değerinin $z$ değeri $z = \frac{100 - 85}{12} = 1.25$'tir. Normal eğri alanının $1 - \Phi(1.25) = 0.1056$ kadarını, hiçbir notun olamayacağı 100'ün üstüne koyar. Yani histogram normale yakın değildir; solda uzun bir kuyruğu vardır.
3. Bir sayım, 0'dan $n$'ye kadar her tam sayı değerini pozitif olasılıkla alır ve sütunu her iki yanda yarım birim kaplar. Bir yoğunluk eğrisinde tek bir sayının alanı 0'dır, bu yüzden düzeltilecek bir şey yoktur.
:::

## Alıştırmalar

::: solution exr:nor-density-check
(a) Evet: alan $5 \times 0.2 = 1$'dir. (b) Hayır: alan $3 \times 0.5 = 1.5$'tir. (c) Evet: $f \ge 0$ ve bölge, tabanı 2, yüksekliği 1 olan, alanı 1 olan bir üçgendir. (d) Hayır: bölge, alanı $\frac12 \times 1 \times 1 = \frac12$ olan bir üçgendir.
:::

::: solution exr:nor-uniform
(a) $4 \times \frac18 = 0.5$. (b) $1 \times \frac18 = 0.125$. (c) @prop:nor-point önermesi gereğince 0. (d) Eğri 4'e göre simetriktir, bu yüzden ortanca 4'tür.
:::

::: solution exr:nor-table
(a) $0.7257$. (b) $1 - 0.9192 = 0.0808$. (c) $1 - 0.9893 = 0.0107$. (d) $0.6915 - 0.1587 = 0.5328$. (e) $0.9332 - 0.6915 = 0.2417$. (f) $2(1 - 0.9641) = 0.0718$.
:::

::: solution exr:nor-phi-values
(a) $\varphi(0.5) \approx 0.3521$ ve $\varphi(-2.5) = \varphi(2.5) \approx 0.0175$.

(b) @thm:nor-shape teoreminin 2. maddesi gereğince $\varphi(-0.2) = \varphi(0.2)$ ve $\varphi(-1) = \varphi(1)$. 3. madde gereğince $z \ge 0$ için $\varphi$ azalır ve $0.2 < 0.3 < 1$'dir. Yani $\varphi(-0.2) > \varphi(0.3) > \varphi(-1)$.
:::

::: solution exr:nor-test-scores
(a) $130 = 100 + 2 \times 15$, bu yüzden yaklaşık $\frac{\%5}{2} = \%2.5$. (b) $\mu - \sigma$ ile $\mu + \sigma$ arasında: yaklaşık %68. (c) $70 = 100 - 2 \times 15$: yaklaşık %2.5. (d) $\mu$ ile $\mu + 3\sigma$ arasında: %99.7'nin yarısı, yaklaşık %49.85.
:::

::: solution exr:nor-apples
(a) $z = \frac{120 - 150}{20} = -1.5$ ve $\Phi(-1.5) = 1 - 0.9332 = 0.0668$. (b) $z = -0.5$ ve $z = 1.5$, sonuç $0.9332 - (1 - 0.6915) = 0.6247$. (c) $z = 2.5$ ve $1 - 0.9938 = 0.0062$.
:::

::: solution exr:nor-triangle-median
(a) $[0, 2]$ üzerinde $f(x) \ge 0$'dır ve grafiğin altındaki bölge, tabanı 2, yüksekliği $f(0) = 1$ olan bir üçgendir. Alanı $\frac12 \times 2 \times 1 = 1$'dir.

(b) $t$'nin solundaki bölge, paralel kenarları $f(0) = 1$ ve $f(t) = 1 - \frac{t}{2}$, genişliği $t$ olan bir yamuktur. Alanı $\frac{t}{2}\left(1 + 1 - \frac{t}{2}\right) = t - \frac{t^2}{4}$'tür.

(c) $t - \frac{t^2}{4} = \frac12$ denklemini çözün, yani $t^2 - 4t + 2 = 0$. Kökler $2 \pm \sqrt{2}$'dir ve yalnızca $2 - \sqrt{2} \approx 0.586$ değeri $[0, 2]$ içindedir. Ortanca 1'in solundadır, çünkü eğri solda daha yüksektir: alanın daha büyük kısmı oradadır.
:::

::: solution exr:nor-coin-400
189.5 ile 210.5 arasındaki alanı alın. Uçların $z$ değerleri $\pm\frac{10.5}{10} = \pm 1.05$'tir, bu yüzden tahmin $2 \times 0.8531 - 1 = 0.7062$'dir. Tam değerden 0.0001 farklıdır.
:::

::: solution exr:nor-same-for-all
(a) $\mu + \sigma$ değerinin $z$ değeri her $\mu$ ve $\sigma$ için 1'dir. @thm:nor-any teoremi gereğince onun üstündeki oran her durumda $1 - \Phi(1) = 0.1587$'dir.

(b) Uçların $z$ değerleri $-0.5$ ve $2$'dir, bu yüzden oran $\Phi(2) - \Phi(-0.5) = 0.9772 - 0.3085 = 0.6687$'dir.
:::

::: solution exr:nor-check-list
(a) 20'den sapmalar $-8, -5, -4, -2, -1, 0, 1, 2, 4, 13$'tür. Kareleri toplamı $64 + 25 + 16 + 4 + 1 + 0 + 1 + 4 + 16 + 169 = 300$'dür. Yani $\sigma^2 = \frac{300}{10} = 30$ ve $\sigma = \sqrt{30} \approx 5.48$.

(b) Ortalamadan en çok bir standart sapma uzakta, yani 14.52 ile 25.48 arasında, 15'ten 24'e kadar 8 değer vardır: %80. En çok iki standart sapma uzakta, yani 9.05 ile 30.95 arasında, 9 değer vardır: %90. Kural %68 ve %95 öngörür.

(c) 10 değerle bir değer yüzdeyi 10 kadar oynatır, bu yüzden karşılaştırma pek bir şey söylemez. 33 değeri diğerlerinden çok uzaktadır ve diğer dokuz değer yaklaşık olarak 18.5'e göre simetriktir. Karar veremeyiz; daha fazla veriye ihtiyacımız var.
:::

::: solution exr:nor-rule-reverse
Aralık $\mu \pm 2\sigma$'dır, bu yüzden $\mu = \frac{40 + 80}{2} = 60$ ve $4\sigma = 40$, $\sigma = 10$. 70 değeri $\mu + \sigma$'dır, bu yüzden onun üstündeki oran yaklaşık $\frac{\%100 - \%68}{2} = \%16$'dır.
:::

::: solution exr:nor-two-machines
(a) A için $z = \frac{990 - 1000}{8} = -1.25$. B için $z = \frac{990 - 1005}{12} = -1.25$. İkisi de torbalarının $1 - \Phi(1.25) = 0.1056$ kadarını 990 g'ın altında üretir, yani oran aynıdır.

(b) A için $z = \frac{20}{8} = 2.5$ ve oran $1 - 0.9938 = 0.0062$'dir. B için $z = \frac{15}{12} = 1.25$ ve oran 0.1056'dır. B makinesi çok daha fazla ağır torba üretir.
:::

::: solution exr:nor-set-mean
En düşük %2.5, $z = -1.96$'nın altındadır, çünkü $\Phi(-1.96) = 1 - 0.975 = 0.025$. Bu yüzden $\frac{1000 - \mu}{8} = -1.96$ olmalıdır, bu da $\mu = 1000 + 1.96 \times 8 = 1015.68$ verir. Ortalamayı yaklaşık 1016 g'a ayarlayın.
:::

::: solution exr:nor-small-sigma
(a) @thm:nor-any teoreminin 2. maddesi gereğince tepe noktasının yüksekliği $\frac{1}{\sigma\sqrt{2\pi}}$'dir. Bu değer, ancak ve ancak $\sigma\sqrt{2\pi} < 1$ ise, yani $\sigma < \frac{1}{\sqrt{2\pi}} \approx 0.399$ ise 1'den büyüktür.

(b) Eğri, standart eğrinin $\sigma$ genişlik çarpanıyla sıkıştırılıp $\frac{1}{\sigma}$ yükseklik çarpanıyla uzatılmış hâlidir. Altındaki her ince dikdörtgen alanını korur, bu yüzden toplam alan 1 kalır (@thm:nor-any teoreminin 3. maddesi).
:::

::: solution exr:nor-ten-coins
(a) $P(X \le 3) = \frac{\binom{10}{0} + \binom{10}{1} + \binom{10}{2} + \binom{10}{3}}{2^{10}} = \frac{1 + 10 + 45 + 120}{1024} = \frac{176}{1024} \approx 0.1719$.

(b) 3.5'in solundaki alanı alın; $z = \frac{3.5 - 5}{\sqrt{2.5}} \approx -0.95$'tir. Tahmin $0.1711$'dir.

(c) $p = \frac12$ için binom dağılımı, $\binom{n}{k} = \binom{n}{n - k}$ olduğundan $\frac{n}{2}$'ye göre simetriktir ve normal eğri de öyledir. @pit:nor-small-p kutusundaki çarpıklık, $p$ olasılığının $\frac12$'den uzak olmasından gelir ve o zaman çok daha fazla denemeye ihtiyaç vardır.
:::

::: hint exr:nor-rectangles
Orta noktalar 0.1, 0.3, 0.5, 0.7 ve 0.9'dur ve oradaki yükseklikler yaklaşık 0.3970, 0.3814, 0.3521, 0.3123 ve 0.2661'dir. Toplamlarını 0.2 ile çarpın. Yaklaşık 0.3418 bulmalısınız; bu, $0.8413 - 0.5 = 0.3413$'e yakındır.
:::

::: hint exr:nor-mirror-general
@prop:nor-symmetric-median önermesinin ispatını izleyin. $x = c$ doğrusuna göre yansıma, $c - t$'nin solundaki bölgeyi $c + t$'nin sağındaki bölgenin üzerine taşır. (b) için iki kuyruğu toplam alan 1'den çıkarın.
:::

::: hint exr:nor-chebyshev
$n\sigma^2 = \sum_{i=1}^{n} (x_i - \bar{x})^2$ yazın. Ortalamadan en çok $2\sigma$ uzaktaki değerlerin terimlerini atın; bunlar negatif değildir. Kalan $m$ terimin her biri $(2\sigma)^2 = 4\sigma^2$'den büyüktür.
:::

::: hint exr:nor-galton-board
(a) $X$, $n = 10$ ve $p = \frac12$ ile binom dağılımına sahiptir, bu yüzden $P(X = k) = \binom{10}{k} 2^{-10}$ ve $\binom{10}{k} = \binom{10}{10 - k}$. (b) $\binom{n}{k + 1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}$ eşitliğini kullanın. Oran, ancak ve ancak $k < 4.5$ ise 1'den büyüktür. (c) $P(X = 5) = \frac{252}{1024} \approx 0.2461$ ve 4.5 ile 5.5 arasındaki normal alan yaklaşık 0.2482'dir. $P(X \le 2) = \frac{56}{1024} \approx 0.0547$ ve 2.5'in solundaki normal alan yaklaşık 0.0569'dur.
:::
