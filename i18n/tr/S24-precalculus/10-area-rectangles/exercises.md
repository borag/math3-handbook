---
title: Alıştırmalar
source: content/S24-precalculus/10-area-rectangles/exercises.md
source_hash: "abf60f72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:are-four-sums {level=1}
$[0, 2]$ aralığında $f(x) = x^2 + 1$ için $n = 4$ şeritle $L_4$, $R_4$, $M_4$ ve $T_4$ değerlerini hesaplayın. Bunlardan hangileri alanın altında, hangileri üstünde kalır?
:::

::: exercise exr:are-line {level=1}
$[0, b]$ aralığında $f(x) = x$ için $n$ şeritli sağ ve sol toplamların $R_n = \frac{b^2}{2}\left(1 + \frac1n\right)$ ve $L_n = \frac{b^2}{2}\left(1 - \frac1n\right)$ olduğunu gösterin ve ortak limitlerini bulun. Bunu doğrunun altındaki üçgenin alanıyla karşılaştırın.
:::

::: exercise exr:are-how-many {level=1}
Sol ve sağ toplamlar arasındaki fark en çok $0.001$ olsun. Bunun için kaç şerit gerekir: (a) $[0, 1]$ aralığında $e^x$; (b) $[1, 10]$ aralığında $\frac1x$; (c) $[1, 2]$ aralığında $x^3$?
:::

::: exercise exr:are-areas {level=1}
Alanların tam değerini bulun: (a) $x^2$ eğrisinin altında 0'dan 6'ya kadar kalan alan; (b) $x^3$ eğrisinin altında 0'dan 2'ye kadar kalan alan; (c) $y = x$ doğrusu ile $y = x^2$ parabolü arasındaki alan; (d) $3x^2 + 2$ eğrisinin altında 0'dan 1'e kadar kalan alan. (d) için $3x^2 + 2$ toplamlarını $x^2$ toplamlarıyla karşılaştırın.
:::

::: exercise exr:are-segment {level=1}
$y = x^2$ parabolünden şu doğrunun ayırdığı kesitin alanını bulun: (a) $y = x + 2$ doğrusu; (b) $y = 4$ doğrusu.
:::

::: exercise exr:are-braking {level=2}
Bir araba fren yapıyor ve sürati her 2 saniyede bir okunuyor: $t = 0, 2, 4, 6, 8$ için 30, 26, 20, 12 ve 0 m/s. Fren mesafesi için bir alt ve bir üst sınır verin, ayrıca yamuk toplamından bir tahmin yapın. Sınırlar neden geçerlidir?
:::

::: exercise exr:are-negative {level=2}
$x^2$ eğrisinin altında $a$'dan $b$'ye kadar kalan alanın, $a < 0 < b$ olduğunda ve $a < b \le 0$ olduğunda $\frac{b^3 - a^3}{3}$ olduğunu ispatlayın. Parabolün simetrisini kullanın.
:::

::: exercise exr:are-sqrt-exact {level=2}
$\sqrt x$ eğrisinin altında 0'dan 4'e kadar kalan alanın $\frac{16}{3}$ olduğunu gösterin. Grafiğin altındaki bölge ile grafik ile $y$ ekseni arasındaki bölge birlikte bir dikdörtgeni doldurur. İkinci bölge de yan yatmış $x = y^2$ parabolünün altındaki bölgedir.
:::

::: exercise exr:are-signed-cube {level=2}
$x^3$ grafiği ile $x$ ekseni arasında $-1$'den 2'ye işaretli alanı ve aralarındaki toplam alanı bulun. İşaretli alanın $\frac{2^4 - (-1)^4}{4}$ değerine eşit olduğunu kontrol edin.
:::

::: exercise exr:are-sketch {level=2}
$A$, $f(t) = 2 - t$ fonksiyonunun 0'dan başlayan alan fonksiyonu olsun. $0 \le x \le 4$ için $A(x)$ değerini üçgenlerin alanlarından bulun ve grafiğini çizin. $A$ nerede artar, nerede azalır, nerede en büyüktür? Bunu $f$'nin işaretinden açıklayın.
:::

::: exercise exr:are-simpson {level=3}
$[0, b]$ aralığında tek şerit için Simpson kuralı $\frac{2M_1 + T_1}{3}$, yani $\frac{b}{6}\left(f(0) + 4f\left(\frac b2\right) + f(b)\right)$ değeridir. Bu kuralın $f = 1$, $x$, $x^2$ ve $x^3$ için alanın tam değerini verdiğini gösterin. Bundan, $[0, b]$ üzerinde pozitif olan her $px^3 + qx^2 + rx + s$ üçüncü dereceden polinomu için tam sonucu verdiğini çıkarın.
:::

::: exercise exr:are-fourth {level=3}
$\sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}$ formülünü kullanarak $x^4$ eğrisinin altında 0'dan $b$'ye kadar kalan alanın $\frac{b^5}{5}$ olduğunu ispatlayın. @ex:are-fourth-power ile karşılaştırın.
:::

::: exercise exr:are-log3 {level=3}
$[1, 3]$ aralığında $\frac1x$ için $M_4$ ve $T_4$ değerlerini hesaplayın ve $\ln 3$ değerinin bunların arasında olduğunu gösterin. Sonra @prop:are-stretch sonucunu kullanarak $\frac1x$ eğrisinin altında 1'den 9'a kadar kalan alanın 1'den 3'e olan alanın iki katı olduğunu gösterin.
:::

::: exercise exr:are-harmonic {level=3}
$H_n = 1 + \frac12 + \dots + \frac1n$ toplamını, $\frac1x$ eğrisinin altında ve üstünde kalan genişliği 1 olan dikdörtgenlerle karşılaştırın ve şunu ispatlayın:
$$ \ln(n + 1) < H_n \le 1 + \ln n. $$
Bundan $H_n \to \infty$ olduğunu çıkarın ve $H_{1000}$ için bir tahmin yapın.
:::

::: exercise exr:are-circle {level=4}
Birim çemberin birinci bölgedeki çeyreği, $y = \sqrt{1 - x^2}$ eğrisinin altında 0'dan 1'e kadar kalan bölgedir ve alanı $\frac{\pi}{4}$'tür. $L_4$ ve $R_4$ değerlerini hesaplayın ve $\pi$ için sınırlar çıkarın. @prop:are-gap önermesine göre $\pi$ sayısını en fazla $0.01$ hatayla bulmak için kaç şerit gerekir? Orta nokta toplamının neden daha iyi sonuç verdiğini açıklayın.
:::

::: exercise exr:are-exp {level=4}
$[0, 1]$ aralığında $e^t$ için $n$ şeritli sağ toplamın şu olduğunu gösterin:
$$ R_n = (e - 1) \cdot \frac{h\,e^h}{e^h - 1}, \qquad h = \frac{1}{n}, $$
bunun için geometrik serinin toplamını veren @thm:gsm-sum teoremini kullanın. @prop:enum-chord önermesini kullanarak $R_n \to e - 1$ olduğunu ispatlayın. Aynı adımlar $e^t$ eğrisinin altında 0'dan $x$'e kadar kalan alanın $e^x - 1$ olduğunu gösterir. Bu alan fonksiyonunun $x$ noktasındaki eğimi nedir?
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Bir eğrinin altındaki alan, genişliği sıfır olan sonsuz sayıda dikdörtgenin toplamıdır.” Bunda doğru olan nedir, yanlış giden nedir? Bu bölüm bunu sonsuz küçük genişlikler kullanmadan nasıl söylüyor?
2. Bir arabanın yol sayacı gidilen mesafeyi gösterir. Bunun yerine konumdaki değişimi gösterebilir mi? Gidiş dönüş bir yolculuktan sonra ne gösterirdi?
3. Yamuk toplamını ne zaman, orta nokta toplamını ne zaman seçersiniz? Bir ölçüm tablosuyla verilen bir fonksiyonu düşünün.

Proje: Bir haritadan ya da fotoğraftan bir göl ya da yaprak gibi eğri kenarlı bir şekil seçin ve kareli kâğıda çizin. Alanını dört yolla tahmin edin: kareleri sayarak, bir doğrultu boyunca sol ve sağ toplamlarla, yamuk toplamıyla ve orta nokta toplamıyla. Şerit sayısını iki katına çıkarıp işlemi yineleyin. Tahminlerin bir tablosunu yapın ve hangi yöntemin en çabuk sabitlendiğini, nedenini de belirterek açıklayın.
