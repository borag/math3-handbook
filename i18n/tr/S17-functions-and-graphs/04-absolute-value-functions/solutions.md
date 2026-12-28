---
title: Çözümler
source: content/S17-functions-and-graphs/04-absolute-value-functions/solutions.md
source_hash: "78ed000b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:abs-distance
1. $x \ge -\frac52$ ise $|2x + 5| = 2x + 5$, $x < -\frac52$ ise $|2x + 5| = -2x - 5$.
2. $|-3.5 - 2| = 5.5$ ve $|-7 - (-12)| = 5$.
3. $|t - (-2)| \le 4$, yani $|t + 2| \le 4$.
4. $a = 3$ ve $b = -1$ için $|a + b| = 2 < 4$. $a = 2$ ve $b = 5$ için $|a + b| = 7 = |a| + |b|$.
:::

::: answer chk:abs-graphs
1. $3|x + 2| - 6 = 3|x - (-2)| - 6$: köşe $(-2, -6)$ noktasıdır, V yukarı doğru açılır ve eğimler 3 ile $-3$'tür. Kökler $|x + 2| = 2$ denklemini sağlar, bu yüzden $x = 0$ ya da $x = -4$.
2. $|4 - 2x| = |-2(x - 2)| = 2|x - 2|$, bu yüzden $y = 2|x - 2| + 1$.
3. $y = |x^2 - 1|$, $x^2 - 1$ eğrisinin $-1$ ile 1 arasındaki yayını yukarı doğru katlar. Kökler $\pm 1$'dir ve yerel tepesi $(0, 1)$ noktasıdır. $x^2 - 2|x|$ fonksiyonu çifttir. $x \ge 0$ için $x^2 - 2x = x(x - 2)$ olur. Kökler 0 ve $\pm 2$'dir, en alçak noktalar $(\pm 1, -1)$'dir.
4. $y = a|x - 2| + 5$ olur ve $a \cdot 2 + 5 = 1$ olmalıdır, bu yüzden $a = -2$ ve $y = -2|x - 2| + 5$.
:::

::: answer chk:abs-equations
1. $3x + 1 = 8$ ya da $3x + 1 = -8$, bu yüzden $x = \frac73$ ya da $x = -3$. $|3x + 1| = -8$ denkleminin çözümü yoktur.
2. $-7 \le 2x - 3 \le 7$ eşitsizliği $[-2, 5]$ aralığını verir. $x + 4 < -1$ ya da $x + 4 > 1$ eşitsizliği $(-\infty, -5) \cup (-3, \infty)$ kümesini verir.
3. $2x - 1 = x + 5$ denklemi $x = 6$ verir. $2x - 1 = -(x + 5)$ denklemi $x = -\frac43$ verir. İkisi de sağlar.
4. $x \ge -1$ için: $x + 1 = 3x - 5$, bu yüzden $x = 3$ ve bu değer aralıktadır. $x < -1$ için: $-x - 1 = 3x - 5$, bu yüzden $x = 1$ ve bu değer aralıkta değildir. Çözüm $x = 3$'tür. Kontrol: $|4| = 4 = 9 - 5$.
:::

::: answer chk:abs-pieces
1. $f(-1) = 4$, $f(1) = 2$ ve $f(2) = 5$. Sol parça $x = 1$'de 2 verir, sağ parça ise $1 + 1 = 2$ değerine yaklaşır. Böylece parçalar $(1, 2)$ noktasında birleşir.
2. $10 + 0.2(m - 100) = 25$ denkleminden $m - 100 = 75$ bulunur, bu yüzden $m = 175$ dakika.
3. $x < -1$ için: $(-x - 1) - 2(1 - x) = x - 3$. $-1 \le x \le 1$ için: $(x + 1) - 2(1 - x) = 3x - 1$. $x > 1$ için: $(x + 1) - 2(x - 1) = -x + 3$.
4. $\min(x, 4) = \frac{x + 4 - |x - 4|}{2}$.
:::

::: answer chk:abs-steps
1. 7, $-1$, $-6$, 8 ve 0.
2. $\lfloor x \rfloor = -2$ eşitliği ancak ve ancak $-2 \le x < -1$ ise sağlanır. $\lfloor 3x \rfloor = 4$ eşitliği ancak ve ancak $4 \le 3x < 5$, yani $\frac43 \le x < \frac53$ ise sağlanır.
3. $\left\lfloor \frac{250}{6} \right\rfloor = 41$, çünkü $6 \cdot 41 = 246$ ve $6 \cdot 42 = 252$.
4. $5.25 - 5 = 0.25$, $-5.25 - (-6) = 0.75$ ve $\frac{17}{3} - 5 = \frac23$.
:::

## Alıştırmalar

::: solution exr:abs-evaluate
(a) 7 (b) 5 (c) 10 (d) $\pi - 2$, çünkü $2 - \pi < 0$ (e) $3 - 5 = -2$ (f) $|2| = 2$
:::

::: solution exr:abs-without-bars
$x \ge -3$ ise $|x + 3| = x + 3$, $x < -3$ ise $-x - 3$. $x \le \frac52$ ise $|5 - 2x| = 5 - 2x$, $x > \frac52$ ise $2x - 5$.
:::

::: solution exr:abs-sentences
(a) $|x - 7| = 4$ (b) $|x + 3| < 1$ (c) $|x - 0.5| \ge 2$
:::

::: solution exr:abs-corners
(a) Köşe $(-4, 0)$, yukarı doğru, görüntü kümesi $[0, \infty)$. (b) Köşe $(1, 3)$, aşağı doğru, görüntü kümesi $(-\infty, 3]$. (c) Köşe $(0, -5)$, yukarı doğru, görüntü kümesi $[-5, \infty)$. (d) $|3x - 6| = 3|x - 2|$: köşe $(2, 0)$, yukarı doğru, eğimler $\pm 3$, görüntü kümesi $[0, \infty)$.
:::

::: solution exr:abs-basic-solve
(a) $x = 3$ ya da $x = 7$. (b) $-3 \le x + 2 \le 3$, bu yüzden $-5 \le x \le 1$. (c) $2x < -6$ ya da $2x > 6$, bu yüzden $x < -3$ ya da $x > 3$. (d) $x = 1$. (e) Çözüm yoktur, çünkü $|x| \ge 0$.
:::

::: solution exr:abs-floor-values
$\lfloor 2.5 \rfloor = 2$, $\lfloor -2.5 \rfloor = -3$, $\lfloor -0.01 \rfloor = -1$, $\lfloor \sqrt{10} \rfloor = 3$, çünkü $9 \le 10 < 16$, $\lceil -1.5 \rceil = -1$ ve $\lceil 4 \rceil = 4$.
:::

::: solution exr:abs-solve-cases
(a) $x \ge 3$ için: $x - 3 = 2x$ denkleminden $x = -3$ bulunur ve bu değer aralıkta değildir. $x < 3$ için: $3 - x = 2x$ denkleminden $x = 1$ bulunur ve bu değer aralıktadır. Kontrol: $|1 - 3| = 2 = 2 \cdot 1$. Çözüm $x = 1$'dir.

(b) $x \ge -\frac12$ için: $2x + 1 = x + 5$ denkleminden $x = 4$ bulunur ve bu değer aralıktadır. $x < -\frac12$ için: $-2x - 1 = x + 5$ denkleminden $x = -2$ bulunur ve bu değer aralıktadır. Kontrol: $|9| = 9 = 4 + 5$ ve $|-3| = 3 = -2 + 5$. Çözümler 4 ve $-2$'dir.
:::

::: solution exr:abs-closer
Uzaklıklarla: $x$'in 2'ye uzaklığı, $-4$'e uzaklığından küçüktür. 2 ile $-4$'ün orta noktası $-1$'dir, bu yüzden çözümler $x > -1$ olan sayılardır.

Karelerle: iki taraf da pozitif ya da 0'dır, bu yüzden eşitsizlik ancak ve ancak $(x - 2)^2 < (x + 4)^2$ ise sağlanır. Bu, $x^2 - 4x + 4 < x^2 + 8x + 16$ demektir, yani $-12 < 12x$, ya da $x > -1$.
:::

::: solution exr:abs-sum-graph
(a) $x < 0$ için: $f(x) = -2x + 4$. $0 \le x \le 4$ için: $f(x) = 4$. $x > 4$ için: $f(x) = 2x - 4$. Grafik $-2$ eğimiyle alçalır, $[0, 4]$ üzerinde 4 yüksekliğinde yataydır ve 2 eğimiyle yükselir.

(b) $f(x) = 6$: $-2x + 4 = 6$ denkleminden $x = -1$, $2x - 4 = 6$ denkleminden $x = 5$ bulunur. $f(x) = 4$ eşitliği $[0, 4]$ içindeki her $x$ için sağlanır. $f(x) = 3$ denkleminin çözümü yoktur, çünkü $f$'nin en küçük değeri 4'tür.
:::

::: solution exr:abs-three-pieces
(a) $f(-3) = 0$, $f(-1) = 2$, $f(0) = 1$, $f(1) = 2$ ve $f(3) = -2$.

(b) Sol parça, $(-1, 2)$ noktasına yaklaşan bir ışındır. Orta parça, $(-1, 2)$ noktasından $(0, 1)$ noktasına inen ve $(1, 2)$ noktasına çıkan bir parabol yayıdır. Sağ parça, $(1, 2)$ noktasından aşağı doğru giden bir ışındır. $x = -1$'de sol parça $-1 + 3 = 2 = f(-1)$ değerine yaklaşır, $x = 1$'de sağ parça $4 - 2 = 2 = f(1)$ değerine yaklaşır. Böylece parçalar birleşir.

(c) Sol parça 2'den küçük bütün değerleri, orta parça $[1, 2]$ içindeki değerleri, sağ parça da 2'den küçük bütün değerleri verir. Görüntü kümesi $(-\infty, 2]$'dir.
:::

::: solution exr:abs-find-v
Köşeden $h = -1$ ve $k = 3$ bulunur. Sonra $a|1 + 1| + 3 = -1$ denkleminden $2a = -4$, yani $a = -2$ ve $y = -2|x + 1| + 3$ olur. Kökler $|x + 1| = \frac32$ denklemini sağlar, bu yüzden $x = \frac12$ ya da $x = -\frac52$.
:::

::: solution exr:abs-fold-ex
$x^2 - 2x - 3 = (x - 3)(x + 1)$, $-1$ ile 3 arasında negatiftir ve en küçük değeri $x = 1$'de $-4$'tür. $|x^2 - 2x - 3|$ fonksiyonunun grafiğinin kökleri $-1$ ve 3'tür, bu noktalarda köşeleri vardır ve yerel tepesi $(1, 4)$ noktasıdır.

$x^2 - 2|x| - 3$ fonksiyonu çifttir. $x \ge 0$ için $(x - 3)(x + 1)$ olur, kökü 3'tür ve en alçak noktası $(1, -4)$'tür. Böylece kökler $\pm 3$'tür, en alçak noktalar $(\pm 1, -4)$'tür ve grafik $y$ eksenini $-3$'te, orada bir köşe oluşturarak keser.
:::

::: solution exr:abs-floor-eq
(a) $3 \le \frac x2 < 4$, bu yüzden $6 \le x < 8$. (b) $4 \le x + \frac12 < 5$, bu yüzden $3.5 \le x < 4.5$. (c) $\lfloor x \rfloor = 2$ ya da $\lfloor x \rfloor = -2$, bu yüzden $2 \le x < 3$ ya da $-2 \le x < -1$.
:::

::: solution exr:abs-parking
(a) $P(0.5) = 30$, $P(2) = 60$, $P(2.1) = 90$, $P(4.5) = \min(150, 150) = 150$ ve $P(10) = \min(300, 150) = 150$.

(b) $P(t) = \min(30\lceil t \rceil, 150)$. Ücret ancak ve ancak $30\lceil t \rceil \ge 150$ ise 150 liradır, yani $\lceil t \rceil \ge 5$, bu da $t > 4$ demektir.

(c) Grafikte $(0, 1]$, $(1, 2]$, $(2, 3]$ ve $(3, 4]$ üzerinde 30, 60, 90 ve 120 yüksekliklerinde basamaklar, $(4, 6]$ üzerinde 150 yüksekliğinde bir basamak vardır. Her basamağın sol ucunda içi boş, sağ ucunda içi dolu bir nokta bulunur.
:::

::: hint exr:abs-reverse
$a = (a - b) + b$ yazın ve $|a| - |b| \le |a - b|$ elde etmek için @thm:abs-triangle kullanın. $a$ ile $b$'nin yerlerini değiştirin ve $\le$ ile @prop:abs-basic kullanın. Görüntü kümesi için $a = x$ ve $b = x - 2$ alın.
:::

::: hint exr:abs-ceiling
(a) $n = -\lfloor -x \rfloor$ olsun. $\lfloor -x \rfloor \le -x < \lfloor -x \rfloor + 1$ eşitsizliğinden $n - 1 < x \le n$ bulunur. Böylece $n$, $x$'ten küçük olmayan bir tam sayıdır ve ondan küçük hiçbir tam sayı $x$'e eşit ya da $x$'ten büyük değildir. (b) Burada $\lfloor x \rfloor < x < \lfloor x \rfloor + 1$ olur.
:::

::: hint exr:abs-min-sum
Parçalar hâlinde: $x < 1$ için $9 - 3x$, $[1, 2]$ üzerinde $7 - x$, $[2, 6]$ üzerinde $x + 3$ ve $x > 6$ için $3x - 9$. Üçgen eşitsizliğiyle: $|x - 1| + |x - 6| \ge |(x - 1) - (x - 6)| = 5$ ve $|x - 2| \ge 0$. En küçük değer 5'tir ve yalnızca $x = 2$'de elde edilir.
:::

::: hint exr:abs-hermite
$n = \lfloor x \rfloor$ ve $0 \le r < 1$ olmak üzere $x = n + r$ olsun. $r < \frac12$ ve $r \ge \frac12$ durumlarını ayrı ayrı inceleyin. İlk durumda iki taraf da $2n$'dir, ikinci durumda iki taraf da $2n + 1$'dir.
:::

::: hint exr:abs-write-abs
Kırılma noktalarıyla ayrılan parçalarda mutlak değer işaretlerini kaldırın: (a)'da $0$ ve 2, (b)'de $-1$, 0 ve 1. (b)'de iki tarafın da çift olduğunu kullanıp yalnızca $x \ge 0$ için kontrol edebilirsiniz.
:::

::: hint exr:abs-gauss
(a) $\left\lfloor \frac{100}{2^k} \right\rfloor$, 100'e kadar olan sayılardan $2^k$'nin katı olanları sayar (@ex:abs-floor-count). Tam olarak $j$ tane 2 çarpanı olan bir sayı $k = 1, \dots, j$ için sayılır, yani $j$ kez. Toplam $50 + 25 + 12 + 6 + 3 + 1 = 97$'dir. (b) Sondaki bir sıfır için bir 2 çarpanı ve bir 5 çarpanı gerekir. 5 çarpanlarının sayısı $20 + 4 = 24$'tür ve bu, 97'den azdır, bu yüzden 24 sıfır vardır. (c) $m = \lfloor x \rfloor$ ve $q = \left\lfloor \frac mn \right\rfloor$ olsun. O zaman $m$ bir tam sayı olduğundan $qn \le m \le (q + 1)n - 1$ olur. Böylece $qn \le x < m + 1 \le (q + 1)n$.
:::
