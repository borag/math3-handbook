---
title: Çözümler
source: content/S14-linear-functions/11-half-planes/solutions.md
source_hash: "9c47a5d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:hpl-above
1. $(0, 0)$ için: $0 > -1$, çözümdür. $(1, 5)$ için: $5 > 1$, çözümdür. $(2, 3)$ için: $3 > 3$ yanlıştır, bu yüzden çözüm değildir. Sınır doğrusu üzerinde yer alır.
2. $y = 3$ yatay doğrusu ve altındaki noktalar, yani kapalı bir yarı düzlem.
3. $y > 2x + 1$.
4. $y \geq x - 4$ için kesiksiz çizgi, $y < 5x$ için kesikli çizgi.
:::

::: answer chk:hpl-test
1. $0 + 0 \geq 4$ yanlıştır, bu yüzden çözümler $x + 2y = 4$ doğrusunun $(0, 0)$ noktasını içermeyen tarafındadır, yani doğrunun yukarısındadır.
2. $2y < 8 - 4x$, yani $y < -2x + 4$. Çözümler sınır doğrusunun altındadır.
3. $x = -1$ düşey doğrusunun solundaki noktalar. Eşitsizlikte $<$ olduğu için doğru kesiklidir.
4. Burada $q = 3 > 0$ olduğundan $-x + 3y \leq 6$ alt tarafı verirdi. Eşitsizlikte $\geq$ var, bu yüzden çözümler öbür taraftadır, yani doğrunun kendisi ve yukarısıdır. Doğrudan: $3y \geq x + 6$ ifadesi $y \geq \frac{1}{3}x + 2$ verir.
:::

::: answer chk:hpl-systems
1. $(2, 2)$ için: $2 \geq 1$, $2 \leq 3$ ve $4 \leq 7$, bu yüzden çözümdür. $(5, 3)$ için: $5 + 3 = 8$ ve $8 \leq 7$ yanlıştır, bu yüzden çözüm değildir.
2. $(0, 0)$, $(8, 0)$ ve $(0, 4)$. Son ikisi, $x + 2y = 8$ doğrusunun eksenleri kestiği noktalardır.
3. Hayır. Bir çözüm için $2x + 1 \leq y \leq 2x - 3$ gerekirdi, yani $1 \leq -3$ olurdu ve bu yanlıştır.
4. Evet, @prop:hpl-midpoint gereği. Orta nokta $(3, 2)$'dir ve $3 + 2 = 5 \leq 5$.
:::

::: answer chk:hpl-stories
1. $3x + 5y \leq 60$, $x \geq 0$ ve $y \geq 0$; $x$ ve $y$ doğal sayıdır.
2. Orta nokta $(4, 8)$'dir ve kazanç $120 + 160 = 280$ liradır. Bu, $t = \frac{1}{2}$ için @prop:hpl-segment ile söylendiği gibi $240 + \frac{1}{2} \times (320 - 240)$ değerine eşittir.
3. Köşelerdeki $10x + 30y$ kazançları lira olarak şöyledir: 0, $(10, 0)$ için 100, $(8, 4)$ için 200 ve $(0, 12)$ için 360. En iyi köşe $(0, 12)$'dir: hiç masa yok, 12 sandalye.
4. Köşelerde $x + 2y$ değerleri 0, 6, 10 ve 10'dur. En büyük değer 10'dur ve $(4, 3)$ ile $(0, 5)$ noktalarında, @prop:hpl-segment gereği de aralarındaki kenarın her noktasında elde edilir.
:::

::: solution exr:hpl-points
$(0, 0)$ için: $0 \leq -2$ yanlıştır. $(1, 1)$ için: $1 \leq 1$ doğrudur. $(2, 5)$ için: $5 \leq 4$ yanlıştır. $(3, 0)$ için: $0 \leq 7$ doğrudur. Yani $(1, 1)$ ve $(3, 0)$ çözümdür.
:::

::: solution exr:hpl-solid-dashed
1. Kesikli, alt taraf.
2. Kesiksiz, doğrunun yukarısı.
3. Kesikli, $x = 4$ düşey doğrusunun sağı.
4. Kesiksiz, alt taraf.
:::

::: solution exr:hpl-graph1
$y > x - 2$ için $(0, -2)$ ve $(2, 0)$ noktalarından geçen doğruyu kesikli çizin ve yukarısını boyayın. $y \leq 3$ için $y = 3$ yatay doğrusunu kesiksiz çizin ve altını boyayın.
:::

::: solution exr:hpl-write
Eğim $\frac{0 - 2}{4 - 0} = -\frac{1}{2}$ ve $y$-keseni 2'dir. Yani eşitsizlik $y \leq -\frac{1}{2}x + 2$ ya da $x + 2y \leq 4$'tür.
:::

::: solution exr:hpl-solve-y
1. $3y < 9 - 6x$, yani $y < -2x + 3$.
2. $-2y \geq 8 + 4x$. $-2$'ye bölmek eşitsizliğin yönünü değiştirir: $y \leq -2x - 4$.
:::

::: solution exr:hpl-test1
$5x - y \geq 10$ için: $0 \geq 10$ yanlıştır, bu yüzden çözümler $(0, 0)$ noktasını içermeyen taraftadır, yani doğrunun kendisi ve altıdır. $x + y < 3$ için: $0 < 3$ doğrudur, bu yüzden çözümler $(0, 0)$ noktasının tarafındadır.
:::

::: solution exr:hpl-bag
$2x + y \leq 12$, $x \geq 0$ ve $y \geq 0$. 4 kitap ve 3 şişe için $8 + 3 = 11 \leq 12$, yani olur. 5 kitap ve 3 şişe için $10 + 3 = 13$, yani olmaz.
:::

::: solution exr:hpl-count
Bölge, köşeleri $(0, 0)$, $(5, 0)$ ve $(0, 5)$ olan üçgendir. $y = 0, 1, 2, 3, 4, 5$ için sırasıyla $6, 5, 4, 3, 2, 1$ nokta vardır, yani koordinatları doğal sayı olan toplam 21 nokta.
:::

::: solution exr:hpl-corners
Bölge, $y = x - 2$ doğrusu ile yukarısı, $y = 4$ doğrusu ile altı, $x = 0$ doğrusu ile sağı arasındaki ortak bölgedir. Doğruların kendisi de bölgeye aittir. $y = x - 2$ ve $y = 4$ doğruları $(6, 4)$ noktasında kesişir. $y = x - 2$ doğrusu $x = 0$ doğrusunu $(0, -2)$ noktasında, $y = 4$ doğrusu ise $(0, 4)$ noktasında keser. Bölge, bu üç köşeli üçgendir.
:::

::: solution exr:hpl-empty
1. Çözüm yok: $2x + 3 < y < 2x + 1$ gerekirdi, yani $3 < 1$ olurdu.
2. Çözümler, $y = 2x + 1$ ve $y = 2x + 3$ paralel doğrularının arasındaki noktalardır (doğruların kendi noktaları hariç), yani bir şerittir.
3. Çözümler $x + y = 2$ doğrusunun noktalarıdır.
:::

::: solution exr:hpl-from-corners
$(6, 0)$ noktasından $(0, 3)$ noktasına giden kenar $x + 2y = 6$ doğrusu üzerindedir. Üçgen, $x \geq 0$, $y \geq 0$ ve $x + 2y \leq 6$ koşullarının bölgesidir.
:::

::: solution exr:hpl-strip
$y > x$ ve $y < x + 4$. $(1, 3)$ noktası çözümdür, çünkü $3 > 1$ ve $3 < 5$. $(1, 6)$ noktası çözüm değildir, çünkü $6 < 5$ yanlıştır.
:::

::: solution exr:hpl-midpoint
$2 + 7 = 9 \leq 10$ ve $10 + 0 = 10 \leq 10$. Orta nokta $\left(3, \frac{7}{2}\right)$'dir ve $6 + \frac{7}{2} = \frac{19}{2} \leq 10$.
:::

::: solution exr:hpl-tickets
$10x + 4y \leq 120$, $x \geq 2$ ve $y \geq 0$. Köşeler $(2, 0)$, $10x = 120$ olan $(12, 0)$ ve $20 + 4y = 120$ olan $(2, 25)$'tir. 6 yetişkin ve 15 çocuk için $60 + 60 = 120 \leq 120$ ve $6 \geq 2$, yani evet, gidebilirler ve bütün bütçeyi kullanırlar.
:::

::: solution exr:hpl-workshop2
Köşeler aynıdır: $(0, 0)$, $(10, 0)$, $(8, 4)$ ve $(0, 12)$. $40x + 10y$ kazançları 0, 400, 360 ve 120 liradır. En iyi plan 10 masa yapmak ve hiç sandalye yapmamaktır, kazanç 400 liradır.
:::

::: solution exr:hpl-segment
$v_A = 0 + 12 = 12$ ve $v_B = 12 + 3 = 15$. $A$'dan $B$'ye giden yolun üçte biri $\left(0 + \frac{1}{3} \times 6, 4 + \frac{1}{3} \times (-3)\right) = (2, 3)$ noktasıdır ve burada $v = 4 + 9 = 13$. @prop:hpl-segment gereği $v = 12 + \frac{1}{3} \times (15 - 12) = 13$, aynı sonuç.
:::

::: solution exr:hpl-garden
Eşitsizlikler $x + y \leq 20$, $3x + y \leq 36$, $x \geq 0$ ve $y \geq 0$'dır. Köşeler $(0, 0)$, $3x = 36$ olan $(12, 0)$, $y = 20$ olan $(0, 20)$ ve $x + y = 20$ ile $3x + y = 36$ doğrularının kesişme noktasıdır. Denklemleri çıkarmak $2x = 16$ verir, yani $x = 8$ ve $y = 12$.

Köşelerde $5x + 3y$ değeri 0, 60, 60 ve $40 + 36 = 76$'dır. En iyi plan, 8 metrekare domates ve 12 metrekare fasulyedir ve getirisi 76 liradır.
:::

::: hint exr:hpl-cross
İlk madde için $x = 0$ noktasına bakın. İkinci madde için, $nx + c$ değerinin $mx + b$ değerinden 1 büyük olduğu bir $x$ bulun.
:::

::: solution exr:hpl-cross
$x = 0$ noktasında iki eşitsizlik $y > b$ ve $y > c$ olur. $k$, $b$ ve $c$ değerlerinden büyüğünden 1 fazla olmak üzere $(0, k)$ noktası ikisini de sağlar.

$m \neq n$ olmak üzere $y > mx + b$ ve $y < nx + c$ için $(nx + c) - (mx + b) = (n - m)x + (c - b)$ farkına bakın. $n - m \neq 0$ olduğundan bu fark $x_1 = \frac{1 - (c - b)}{n - m}$ noktasında 1'dir. $y_1 = mx_1 + b + \frac{1}{2}$ alın. O zaman $y_1 > mx_1 + b$ ve $y_1 < mx_1 + b + 1 = nx_1 + c$ olur. Yani $(x_1, y_1)$ ortak bir noktadır ve cevap evettir. $m = n$ için cevap, @exr:hpl-empty ile gösterildiği gibi $b$ ve $c$ değerlerine bağlıdır.
:::

::: hint exr:hpl-band
İlk sistem için $x = 0$ deneyin. İkincisi için iki eşitsizliği birleştirin.
:::

::: solution exr:hpl-band
$\left(0, \frac{c + d}{2}\right)$ noktası $y - mx = \frac{c + d}{2}$ verir. $c < d$ olduğundan $c < \frac{c + d}{2} < d$ olur, bu yüzden nokta ilk sistemi sağlar.

İkinci sistemin bir çözümü $d < y - mx < c$ verirdi, yani $d < c$ olurdu. Bu yanlıştır, çünkü $c < d$. Demek ki ikinci sistemin çözümü yoktur.
:::

::: hint exr:hpl-whole-corner
Bölüm 8'deki, bir denklem sisteminin çözüm formülünü kullanın.
:::

::: solution exr:hpl-whole-corner
$ae - bd \neq 0$ olduğundan Bölüm 8'deki formül tek kesişme noktasını verir:
$$x = \frac{ce - bf}{ae - bd}, \qquad y = \frac{af - cd}{ae - bd}.$$
Paylar tam sayıdır ve payda 1 ya da $-1$'dir. Yani $x$ ve $y$ tam sayıdır.

İlk atölye için $2x + y = 20$ ve $x + y = 12$ denklemleri $ae - bd = 2 \times 1 - 1 \times 1 = 1$ verir, bu yüzden $(8, 4)$ köşesinin koordinatları doğal sayıdır. İkincisi için $3x + y = 20$ ve $x + 2y = 16$ denklemleri $3 \times 2 - 1 \times 1 = 5$ verir. Formül bu durumda 5'e böler ve $\left(\frac{24}{5}, \frac{28}{5}\right)$ köşesinin koordinatları doğal sayı değildir.
:::
