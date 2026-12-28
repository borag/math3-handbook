---
title: Çözümler
source: content/S24-precalculus/11-fitting-models/solutions.md
source_hash: "f91f6da8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fit-differences
1. Birinci farkların hepsi 3'tür ve $x = 0$ için $y = 5$'tir. Böylece $y = 3x + 5$.
2. Birinci farklar $8, 24, 40, 56$'dır ve ikinci farkların hepsi 16'dır. $h = 2$ ile $a = \frac{16}{2 \cdot 4} = 2$. $2x^2$ çıkarılınca $1, 1, 1, 1, 1$ kalır, bu yüzden $y = 2x^2 + 1$.
3. @prop:fit-degree gereğince hepsi $3! \cdot 1 \cdot 2^3 = 48$'dir.
4. $1, 2, 4, 8, 16$ dizisinin farkları $1, 2, 4, 8$'dir, yani aynı dizi yine ortaya çıkar. @prop:fit-exp-differences gereğince, $h = 1$ ile $2^x$'in farklarını almak diziyi $2 - 1 = 1$ ile çarpar, bu yüzden farklar hiçbir zaman sabit olmaz.
:::

::: answer chk:fit-ratios
1. Oranların hepsi 3'tür, bu yüzden $y = 5 \cdot 3^x$.
2. 2'lik adımlar için oranların hepsi $\frac14$'tür, bu yüzden $b = \left(\frac14\right)^{1/2} = \frac12$ ve $y = 80 \cdot \left(\frac12\right)^x$.
3. $a = 10^{0.3} \approx 2.0$ ve $b = 10^{0.05} \approx 1.122$, bu yüzden $y \approx 2 \cdot 1.122^x$. Her birimde büyüme yaklaşık $\%12$'dir ve ikiye katlanma süresi $\frac{\log 2}{0.05} \approx 6.0$ birimdir.
4. Kahve 0'a değil, oda sıcaklığı olan 20'ye yakınsar. Yalnızca $T - 20$ farkı sabit bir çarpanla küçülür.
:::

::: answer chk:fit-power-laws
1. @thm:fit-loglog gereğince $y = 10^{0.5}\,x^2 \approx 3.16\,x^2$.
2. @prop:fit-scaling gereğince $x$'i ikiye katlamak $y$'yi $2^3 = 8$ ile çarpar, $x$'i 10 ile çarpmak $y$'yi $10^3 = 1000$ ile çarpar.
3. $x$'in her ikiye katlanışı $y$'yi 4 ile, yani $2^2$ ile çarpar. Bu yüzden model $y = 3x^2$ kuvvet modelidir ve gerçekten $3 \cdot 8^2 = 192$.
4. Kepler yasası gereğince $T = 4^{3/2} = 8$ yıl.
:::

::: answer chk:fit-laws
1. @prop:fit-one-point gereğince $V = 113 \cdot 2^3 = 904$ cm³.
2. (a) Doğrusal. (b) Üstel. (c) Sinüs modeli. (d) Oda sıcaklığında düzleşen $R + (T_0 - R)\,b^t$ modeli.
3. $1.04^{1/12} \approx 1.0033$, ayda yaklaşık $\%0.33$.
4. $D = \frac{25 + 5}{2} = 15$ ve $A = \frac{25 - 5}{2} = 10$.
:::

::: answer chk:fit-residuals
1. Model 3, 5 ve 7 verir, bu yüzden artıklar $0.4$, $-0.2$ ve $0.3$'tür.
2. Artıkların bir örüntüsü var: uçlarda pozitif, ortada negatif, yani bir U. İkinci dereceden bir modeli ya da yarı logaritmik bir çizimi deneyin.
3. $10^{-0.02} \approx 0.955$, bu yüzden ölçülen değer modelin yaklaşık $\%4.5$ altındadır.
4. @prop:fit-mean-best gereğince $c$, $\frac{2 + 5 + 8 + 9}{4} = 6$ ortalamasıdır. En küçük değer $16 + 1 + 4 + 9 = 30$'dur.
:::

## Alıştırmalar

::: solution exr:fit-which-table
(a) Birinci farkların hepsi 3'tür: $y = 3x + 7$. (b) Oranların hepsi 3'tür: $y = 2 \cdot 3^x$. (c) Birinci farklar $-1, 3, 7, 11$'dir ve ikinci farkların hepsi 4'tür, bu yüzden $a = 2$. $2x^2$ çıkarılınca $5, 2, -1, -4, -7$ kalır, bu da $-3x + 5$'tir. Böylece $y = 2x^2 - 3x + 5$. (d) Oranların hepsi $0.75$'tir: $y = 64 \cdot 0.75^x$.
:::

::: solution exr:fit-quadratic-table
Birinci farklar $58, 98, 138, 178$'dir ve ikinci farkların hepsi 40'tır. $h = 10$ ile $a = \frac{40}{2 \cdot 100} = 0.2$. $0.2x^2$ çıkarılınca $6, 4, 2, 0, -2$ kalır; bunlar 10'luk her adımda 2 azalır. Bu, $-0.2x + 8$ doğrusudur. Böylece $y = 0.2x^2 - 0.2x + 8$.
:::

::: solution exr:fit-ball
Birinci farklar $4.775$, $2.325$, $-0.125$ ve $-2.575$'tir ve ikinci farkların hepsi $-2.45$'tir. $h = 0.5$ ile $a = \frac{-2.45}{2 \cdot 0.25} = -4.9$. Yüksekliklere $4.9t^2$ eklenince $1.5, 7.5, 13.5, 19.5, 25.5$ bulunur, bu da $12t + 1.5$'tir. Böylece $h = 1.5 + 12t - 4.9t^2$. Tepe noktası $t = \frac{12}{9.8} \approx 1.22$ saniyededir ve en yüksek nokta $1.5 + \frac{12^2}{4 \cdot 4.9} \approx 8.85$ metredir.
:::

::: solution exr:fit-iodine
Oranlar $0.841$, $0.841$, $0.842$ ve $0.840$'tır; hepsi 2 gün için yaklaşık $0.841$'dir. Bu yüzden günlük $b = 0.841^{1/2} \approx 0.917$. Sayı 8 günde 1000'den 500'e düşer, bu yüzden yarı ömür 8 gündür. Gerçekten $0.917^8 \approx 0.50$.
:::

::: solution exr:fit-semilog-read
Doğru $\log y = 1.2 + 0.08x$'tir. @thm:fit-semilog gereğince $a = 10^{1.2} \approx 15.8$ ve $b = 10^{0.08} \approx 1.202$. Böylece $y \approx 15.8 \cdot 1.202^x$, yani her adımda yaklaşık $\%20$ büyüme. İkiye katlanma süresi $\frac{\log 2}{0.08} \approx 3.76$'dır.
:::

::: solution exr:fit-power-table
Çarpanlar $\frac{14.1}{5} = 2.82$, $\frac{40}{14.1} = 2.84$ ve $\frac{113}{40} = 2.83$'tür. Hepsi $2^{1.5} \approx 2.83$'e yakındır. @prop:fit-scaling gereğince $k = 1.5$ ve $x = 1$ için $y = 5$ olduğundan $y = 5x^{1.5}$.
:::

::: solution exr:fit-moons
Eğim $\frac{\log(16.689/1.769)}{\log(1882.7/421.7)} = \frac{0.9747}{0.6498} \approx 1.500$'dür. $\frac{T^2}{a^3}$ değerleri $41.73$, $41.74$, $41.74$ ve $41.74$'tür, hepsi $10^{-9}$ ile çarpılmış. Kepler yasası $T^2 = Ca^3$, gezegenler için olduğu gibi Jüpiter'in uyduları için de geçerlidir; yalnızca $C$ sabiti farklıdır.
:::

::: solution exr:fit-soup
Fazlalık 10 dakikada 65'ten 40'a düşer, yani $\frac{40}{65}$ çarpanıyla. Çorba, fazlalık 20 olduğunda 40 derecededir, yani $\left(\frac{40}{65}\right)^{t/10} = \frac{20}{65}$ olduğunda. Logaritma alınca $t = 10 \cdot \frac{\log(20/65)}{\log(40/65)} \approx 24.3$ dakika.
:::

::: solution exr:fit-tide
@prop:fit-sine gereğince $D = \frac{5.2 + 1.0}{2} = 3.1$ ve $A = \frac{5.2 - 1.0}{2} = 2.1$. Kosinüs, girdisi 0 olduğunda en büyüktür, bu yüzden $t_0 = 3$ olur ve model şudur:
$$ h = 3.1 + 2.1\cos\left(\frac{2\pi}{12.4}(t - 3)\right). $$
Öğlen, $t = 12$ için yükseklik $3.1 + 2.1\cos(4.560) \approx 2.78$ m'dir. Bir sonraki met $t = 15.4$'te, yani 15:24'te gelir.
:::

::: solution exr:fit-six-points
Sol grubun ortalama noktası $(2, 5.033)$, sağ grubunki $(5, 10.967)$'dir. Bunlardan geçen doğru $y \approx 1.978x + 1.078$'dir. Artıklar $0.044$, $-0.233$, $0.189$, $-0.089$, $0.133$ ve $-0.044$'tür. Küçüktürler, toplamları 0'dır ve işaretleri sırayla değişir. Artık grafiğinde bir örüntü yoktur, bu yüzden doğru iyi bir modeldir.
:::

::: solution exr:fit-salary
$n$ yıl sonra A işi $600\,000 + 30\,000n$, B işi $600\,000 \cdot 1.04^n$ öder. 11 yıl sonra 930 000 ve yaklaşık 923 672 lira, 12 yıl sonra 960 000 ve yaklaşık 960 619 lira öderler. Yani B işi ilk kez 12 yıl sonra daha çok öder. A işindeki artış her zaman 30 000 liradır, B işindeki artış ise büyüyen bir maaşın $\%4$'üdür. Maaş 750 000 lirayı geçince bu artış 30 000 liradan büyüktür ve büyümeye devam eder, bu yüzden B, A'yı geçmek zorundadır.
:::

::: hint exr:fit-room
$T_0 - R$, $T_1 - R$ ve $T_2 - R$ fazlalıkları geometrik bir dizi oluşturur, bu yüzden ortadakinin karesi diğer ikisinin çarpımına eşittir.
:::

::: solution exr:fit-room
@prop:fit-newton gereğince fazlalıkların oranları eşittir, bu yüzden $(50 - R)^2 = (80 - R)(35 - R)$. Bu $2500 - 100R = 2800 - 115R$ verir, yani $15R = 300$ ve $R = 20$. Genel olarak $(T_1 - R)^2 = (T_0 - R)(T_2 - R)$ ifadesi $T_1^2 - 2T_1R = T_0T_2 - (T_0 + T_2)R$ verir, yani $R(T_0 + T_2 - 2T_1) = T_0T_2 - T_1^2$. $T_0 + T_2 - 2T_1$ çarpanı sıcaklıkların ikinci farkıdır. Fazlalıklar oranı 1'den farklı bir geometrik dizi oluşturduğu için bu çarpan 0 değildir.
:::

::: hint exr:fit-wrong-plot
Log-log noktaları $(\log x, \log y)$'dir. $\log 2 \approx 0.301$ ile bütün logaritmalar $0.301$'in katlarıdır.
:::

::: solution exr:fit-wrong-plot
$(\log x, \log 2^x)$ noktaları $(0, 0.301)$, $(0.301, 0.602)$, $(0.602, 1.204)$ ve $(0.903, 2.408)$'dir. Üç parçanın eğimleri 1, 2 ve 4'tür, bu yüzden noktalar yukarı doğru bükülen bir eğri üzerindedir. $y = x^2$ için yarı logaritmik noktalar $(x, \log x^2)$, $(1, 0)$, $(2, 0.602)$, $(3, 0.954)$ ve $(4, 1.204)$'tür. Eğimler $0.602$, $0.352$ ve $0.250$'dir, bu yüzden bu noktalar aşağı doğru bükülen bir eğri üzerindedir.
:::

::: hint exr:fit-hooke
Her $(y_i - mx_i)^2$ karesini açın. Sonuç $m$'nin ikinci dereceden bir fonksiyonudur ve en küçük değeri tepe noktasındadır.
:::

::: solution exr:fit-hooke
$(y_i - mx_i)^2 = y_i^2 - 2mx_iy_i + m^2x_i^2$. $i$ üzerinden toplamak $S(m)$ formülünü verir. Bu, $m$'nin baş katsayısı pozitif ($\sum x_i^2$) olan ikinci dereceden bir fonksiyonudur; bu yüzden en küçük değeri $m = \frac{2\sum x_iy_i}{2\sum x_i^2} = \frac{\sum x_iy_i}{\sum x_i^2}$ tepe noktasındadır. Yay için $\sum x_iy_i = 2.0 + 8.2 + 17.7 + 32.4 = 60.3$ ve $\sum x_i^2 = 30$, bu yüzden newton başına $m = 2.01$ cm olur.
:::

::: hint exr:fit-converse
$k$ üzerinden tümevarım kullanın. $a = \frac{s}{k!\,h^k}$ ile $ax^k$'yi çıkarın ve geriye kalanın $k$. farklarına bakın.
:::

::: solution exr:fit-converse
$k \ge 0$ üzerinden tümevarımla ispatlıyoruz: bütün $k$. farklar $s$'ye eşitse, noktalar derecesi en çok $k$ olan bir polinom üzerindedir; $s \ne 0$ ise derecesi tam olarak $k$'dir. $k = 0$ için değerlerin hepsi $s$'dir, yani sabit bir polinom.

$k \ge 1$ olsun ve $a = \frac{s}{k!\,h^k}$ diyelim. $z_i = y_i - ax_i^k$ koyalım. İki tablonun farkının farkları, tabloların farklarının farkıdır. @prop:fit-degree gereğince $ax_i^k$'nin bütün $k$. farkları $k!\,a\,h^k = s$'dir, bu yüzden $z_i$'lerin bütün $k$. farkları 0'dır. O zaman $z_i$'lerin $(k-1)$. farkları hep aynı sayıdır. Tümevarımla $z_i$'ler, derecesi en çok $k - 1$ olan bir $q$ polinomunun değerleridir. Böylece $y_i = ax_i^k + q(x_i)$ olur; $a \ne 0$, yani $s \ne 0$ ise bu, $k$ dereceden bir polinomdur.
:::
