---
title: Çözümler
source: content/N1-calculus/01-real-numbers/solutions.md
source_hash: "3855cc7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rationals-not-enough
1. $p = (82/29 + 2)/(41/29 + 2) = 140/99 \approx 1.41414$. $140^2 = 19600 < 19602 = 2 \cdot 99^2$ olduğu için $140/99$'un karesi 2'den küçüktür, yani $140/99 \in A$.
2. Evet: $1.415^2 = 2.002225 > 2$ olduğundan her $q \in A$ için $q^2 < 2 < 1.415^2$ ve $q < 1.415$ olur. Dönüşüm daha küçük bir üst sınır olan $966/683 \approx 1.41435$ değerini verir. Daha basit bir üst sınır $1.4143$'tür, çünkü $1.4143^2 = 2.00024449$.
3. Evet. Küme $\{ q \in \mathbb{Q} : -2 < q < 2 \}$ kümesidir ve en küçük üst sınırı 2 rasyonel sayısıdır.
:::

::: answer chk:ordered-field
1. O3: $0 < 1$ eşitsizliğinin iki tarafına $x$ ekleyin.
2. $-1 \le x + 2 \le 1$, yani $-3 \le x \le -1$.
3. Örneğin $x = 5$ ve $y = -4$.
:::

::: answer chk:completeness-axiom
1. Küme $\{-1, \tfrac12, -\tfrac13, \tfrac14, \dots\}$ kümesidir. Supremumu $\tfrac12$, infimumu $-1$'dir. İkisi de kümenin içindedir.
2. 0 ile alttan sınırlıdır. @thm:reals-archimedean gereğince üstten sınırlı değildir.
3. $\sup A = 1$ olduğundan $0.99 < a < 1$ olan her $a$ işe yarar, örneğin $a = 0.995$.
:::

::: answer chk:archimedean
1. $n > 1/0.0007 \approx 1428.6$ olmalı, yani $n = 1429$.
2. $\lfloor -0.5 \rfloor = -1$, $\lfloor 7 \rfloor = 7$, $\lfloor 10/3 \rfloor = 3$.
3. Fark $0.05$'tir, bu yüzden $1/n < 0.05$ koşulunu sağlayan en küçük $n$ değeri $n = 21$'dir. O zaman $nx = 4.2$, $m = 5$ ve $q = 5/21 \approx 0.238$.
:::

::: answer chk:real-roots
1. $t = x/(1+x)$ sayısı $0 < t < 1$ koşulunu sağlar, bu yüzden $t^n \le t$ olur. $1 + x > 1$ olduğundan $t < x$ olur. Böylece $t^n < x$.
2. $m = 1.5$ ve $2.25 < 3$, bu yüzden aralık $[1.5, 2]$ olur. Sonra $m = 1.75$ ve $3.0625 \ge 3$, bu yüzden aralık $[1.5, 1.75]$ olur.
3. $2^{-k} < 10^{-6}$ olmalı. $2^{20} = 1048576$ olduğundan $k = 20$ adım yeter.
:::

::: answer chk:nested-intervals
1. $[2.5, 3.5]$ ve $(-2, 2)$.
2. $\{0\}$ kümesi: 0 her aralığın içindedir ve $2/n$ uzunlukları her $\varepsilon > 0$ sayısından küçük olur.
3. $[0.6, 0.7]$, $[0.66, 0.67]$ ve $[0.666, 0.667]$.
:::

::: answer chk:reals-uncountable
1. $I_4 = [\tfrac{90}{243}, \tfrac{93}{243}]$ aralığının üçte birlerinin uzunluğu $\tfrac{1}{243}$'tür ve $0.38$ sonuncusunun içindedir: $[\tfrac{92}{243}, \tfrac{93}{243}] \approx [0.3786, 0.3827]$. Bu yüzden $I_5$ ilk üçte birdir: $[\tfrac{90}{243}, \tfrac{91}{243}]$.
2. Üçte birler kapalıdır ve iki komşu bir uç noktayı paylaşır, bu yüzden $x_n$ bu uç nokta olabilir. İlk ve son üçte bir birbirine değmez, bu yüzden $x_n$ üçünün de içinde olamaz.
3. Evet. $q \ge 0$ olan rasyonel sayıları $q_1, q_2, \dots$ diye sıralayın. O zaman $\sqrt{q_1}, -\sqrt{q_1}, \sqrt{q_2}, -\sqrt{q_2}, \dots$ listesi bütün kökleri sıralar.
:::

::: answer chk:constructions-of-r
1. Hayır. 3. kural sağlanmaz: 1, kümenin en büyük elemanıdır.
2. $(r + s)^*$ kesimi.
3. $x$'in kendisinden küçük rasyonel sayıların supremumu olduğu adımda: her $\varepsilon > 0$ için $x - \varepsilon$ ile $x$ arasında bir rasyonel sayı vardır.
:::

## Alıştırmalar

::: solution exr:reals-abs-inequalities
1. $-3 < x + 1 < 3$, yani $x \in (-4, 2)$.
2. $3x - 2 \ge 4$ ya da $3x - 2 \le -4$, yani $x \ge 2$ ya da $x \le -\tfrac23$: küme $(-\infty, -\tfrac23] \cup [2, \infty)$.
3. İki taraf da en az 0'dır, bu yüzden karesini alın: $x^2 < x^2 - 8x + 16$, yani $x < 2$. Küme $(-\infty, 2)$'dir: 0'a 4'ten daha yakın olan noktalar.
4. $x \ge 1$ için toplam $2x + 1 \le 5$, yani $x \le 2$. $-2 \le x < 1$ için toplam $(1 - x) + (x + 2) = 3 \le 5$ olur ve her zaman doğrudur. $x < -2$ için toplam $-2x - 1 \le 5$, yani $x \ge -3$. Küme $[-3, 2]$'dir.
:::

::: solution exr:reals-sup-inf-sets
1. $\sup = 1 = \max$. @cor:reals-one-over-n gereğince $\inf = 0$'dır ve 0 kümenin içinde olmadığından minimum yoktur.
2. Terimler $1 - 2/(n + 1)$'dir. $n = 1$ için $\inf = 0 = \min$ olur. $\sup = 1$: her terim 1'den küçüktür ve $b < 1$ için $2/(n+1) < 1 - b$ olan bir $n$ vardır. Maksimum yoktur.
3. $x^2 < 3x$ eşitsizliği $x(x - 3) < 0$ demektir, yani $0 < x < 3$. Bu yüzden $\sup = 3$ ve $\inf = 0$'dır ve ikisi de kümenin içinde değildir.
4. $n$ çift olan terimler $1 - 1/n$'dir ve supremumları 1'dir. $n$ tek olan terimler $-(1 - 1/n)$'dir ve infimumları $-1$'dir. Bu yüzden $\sup = 1$ ve $\inf = -1$ olur ve ikisi de kümenin elemanı değildir.
5. $t \mapsto t^3$ artan olduğundan $x^3 < 8$ eşitsizliği $x < 2$ demektir. Bu yüzden $\sup = 2$ olur ve bu sayı kümenin elemanı değildir. Küme alttan sınırlı değildir: infimumu yoktur.
:::

::: solution exr:reals-order-axioms
1. $z = x > 0$ ile O4'ü $x < 1$ eşitsizliğine uygulayınca $x \cdot x < 1 \cdot x$ bulunur, yani $x^2 < x$. $x \neq 0$ olduğundan @prop:reals-order-rules içindeki madde 3 $x^2 > 0$ verir.
2. O3'ü $x < y$ eşitsizliğine uygulayınca $x + x < x + y$ ($x$ ekleyin) ve $x + y < y + y$ ($y$ ekleyin) bulunur. Burada $2 = 1 + 1 > 0$ olduğundan madde 5'ten $\tfrac12 > 0$ olur. $z = \tfrac12$ ile O4 şunu verir: $x < (x + y)/2 < y$.
3. $x \ge y$ olsun. $y = 0$ ise $y^2 = 0 \le x^2$ olur. $y > 0$ ise $x > 0$ olur ve O4 $x \cdot x \ge y \cdot x$ ve $x \cdot y \ge y \cdot y$ verir, bu yüzden O2 gereğince $x^2 \ge y^2$ olur. İki durum da $x^2 < y^2$ ile çelişir, bu yüzden O1 gereğince $x < y$.
:::

::: solution exr:reals-floor
1. $3$, $-4$, $14$ ($100/7 \approx 14.29$ olduğu için) ve $-15$.
2. $k = \lfloor x \rfloor$ olsun. O zaman $k \le x < k + 1$, yani $k + n \le x + n < k + n + 1$. $k + n$ tam sayısı, $\lfloor x + n \rfloor$'i tanımlayan özelliğe sahiptir, bu yüzden $\lfloor x + n \rfloor$'e eşittir.
3. $x = y = 0.5$: $\lfloor x + y \rfloor = 1$ ve $\lfloor x \rfloor + \lfloor y \rfloor = 0$.
:::

::: solution exr:reals-sup-sum
$s = \sup A$ ve $t = \sup B$ olsun. $a \in A$, $b \in B$ olan her $a + b$ için $a + b \le s + t$ olur, bu yüzden $s + t$ sayısı $A + B$ kümesinin bir üst sınırıdır. $\varepsilon > 0$ olsun. @prop:reals-sup-approx gereğince $a > s - \varepsilon/2$ olan bir $a \in A$ ve $b > t - \varepsilon/2$ olan bir $b \in B$ vardır. O zaman $a + b > s + t - \varepsilon$ olur. @prop:reals-sup-approx bir kez daha uygulanırsa $s + t = \sup (A + B)$ bulunur.
:::

::: solution exr:reals-irrationals-dense
$\sqrt{2} > 0$ olduğundan $x/\sqrt{2} < y/\sqrt{2}$. $0$, $(x/\sqrt{2}, y/\sqrt{2})$ aralığında değilse $q$, bu aralıkta bir rasyonel sayı olsun. Aksi hâlde $q$, $(0, y/\sqrt{2})$ aralığında bir rasyonel sayı olsun. İki durumda da $q \neq 0$ ve $x < q\sqrt{2} < y$ olur. $z = q\sqrt{2}$ sayısı irrasyoneldir: $z = r$ rasyonel olsaydı $\sqrt{2} = r/q$ rasyonel olurdu.
:::

::: solution exr:reals-reverse-triangle
@thm:reals-triangle gereğince $\lvert x \rvert = \lvert (x - y) + y \rvert \le \lvert x - y \rvert + \lvert y \rvert$, yani $\lvert x \rvert - \lvert y \rvert \le \lvert x - y \rvert$. $x$ ile $y$'nin yerini değiştirin: $\lvert y \rvert - \lvert x \rvert \le \lvert x - y \rvert$. @prop:reals-abs-rules içindeki madde 4 iki eşitsizliği birleştirir. $x = 1$, $y = -1$ için sol taraf 0, sağ taraf 2'dir. Eşitlik ancak ve ancak $x$ ve $y$ 0'ın aynı tarafında ise, yani $xy \ge 0$ ise sağlanır.
:::

::: solution exr:reals-sup-scaled
$c > 0$ ve $s = \sup A$ olsun. $a \le s$ eşitsizliğinden $ca \le cs$ çıkar, bu yüzden $cs$ sayısı $cA$ kümesinin bir üst sınırıdır. $b$ sayısı $cA$ kümesinin bir üst sınırı ise $b/c$ sayısı $A$ kümesinin bir üst sınırıdır, bu yüzden $s \le b/c$ ve $cs \le b$ olur. Böylece $\sup(cA) = cs$.

$c < 0$ ve $t = \inf A$ olsun. $a \ge t$ eşitsizliğinden, @prop:reals-order-rules içindeki madde 4 gereğince, $ca \le ct$ çıkar, bu yüzden $ct$ sayısı $cA$ kümesinin bir üst sınırıdır. $b$ sayısı $cA$ kümesinin bir üst sınırı ise $ca \le b$ eşitsizliği her $a$ için $a \ge b/c$ verir, bu yüzden $b/c$ sayısı $A$ kümesinin bir alt sınırıdır ve $b/c \le t$ olur. $c < 0$ ile çarpın: $b \ge ct$. Böylece $\sup(cA) = ct$.
:::

::: solution exr:reals-epsilon-room
1. $x > y$ olsun ve $\varepsilon = (x - y)/2 > 0$ alın. O zaman $x \le y + (x - y)/2$ eşitsizliği $(x - y)/2 \le 0$ verir ve bu bir çelişkidir. Bu yüzden $x \le y$.
2. Her $\varepsilon$ için $x - y < \varepsilon$ olduğundan madde 1 $x \le y$ verir. $y - x < \varepsilon$ ise $y \le x$ verir. Böylece $x = y$.
3. Evet. İspat yalnızca $\varepsilon = (x - y)/2$ değerini kullanır ve $x$ ile $y$ rasyonel olduğunda bu değer de rasyoneldir.
:::

::: solution exr:reals-complex-not-ordered
$\mathbb{C}$ kümesinin böyle bir sıralaması olduğunu varsayın. $i \neq 0$ olduğundan @prop:reals-order-rules içindeki madde 3 $i^2 > 0$, yani $-1 > 0$ verir. Madde 3 ayrıca $1 > 0$ verir ve madde 2 bunu $-1 < 0$ hâline getirir. O1, hem $-1 > 0$ hem $-1 < 0$ olmasına izin vermez.
:::

::: solution exr:reals-interval-uncountable
$f(t) = a + (b - a)t$ dönüşümü $[0, 1]$ aralığından $[a, b]$ aralığına birebir örten bir fonksiyondur ve tersi $x \mapsto (x - a)/(b - a)$'dır. $x_1, x_2, \dots$ listesi $[a, b]$ aralığını sıralasaydı, $f^{-1}(x_1), f^{-1}(x_2), \dots$ listesi $[0, 1]$ aralığını sıralardı ve @thm:reals-uncountable buna izin vermez. $y_1, y_2, \dots$ listesi $(a, b)$ aralığını sıralasaydı, $a, b, y_1, y_2, \dots$ listesi $[a, b]$ aralığını sıralardı. Bu yüzden iki aralık da sayılamazdır.
:::

::: solution exr:reals-sqrt-digits
1. 30 basamaktan emin olmak için $10^{-32}$'den kısa bir aralık isteriz. $2^{-107} \approx 6.2 \cdot 10^{-33}$ olduğundan 107 adım yeter. Sonuç, 30. basamağa yuvarlanmış $\sqrt{2} = 1.414213562373095048801688724210$ değeridir. Örneklerdeki `TestSqrtDigits` testi bu değeri kontrol eder.
2. 2'nin küpkökü, 20. basamağa yuvarlanmış $1.25992104989487316477$ değeridir. $1 < 2 \le 8$ olduğundan $[1, 2]$ aralığı başlangıç için uygundur.
3. 10, 50 ve 100 adımdan sonra sol ucun paydası 3, 16 ve 30 basamaklıdır: $2^7$, $2^{50}$ ve $2^{99}$. Basamak sayısı adımlarla orantılı artar, her adımda yaklaşık $\log_{10} 2 \approx 0.3$ kadar.
:::

::: hint exr:reals-bisection-proof
Adımlar $a_k^2 < x \le b_k^2$ koşulunu korur ve $a_k \le y \le b_k$ eşitsizliği $a_k^2 \le y^2 \le b_k^2$ verir. Bu yüzden hem $x$ hem $y^2$, $[a_k^2, b_k^2]$ aralığındadır ve $\lvert y^2 - x \rvert \le b_k^2 - a_k^2 = (b_k - a_k)(b_k + a_k) \le 2(1 + x)^2 / 2^k$ olur. @exr:reals-epsilon-room ile bitirin.
:::

::: hint exr:reals-nested-implies-complete
İkiye bölerken “$a_k$ sayısı $A$ kümesinin üst sınırı değildir ve $b_k$ sayısı bir üst sınırdır” kuralını koruyun. Arşimet özelliği $(b - a)/2^k$ değerini her $\varepsilon > 0$ sayısından küçük yapar, bu yüzden aralıklar tek bir $s$ noktasında kesişir. Bazı $a \in A$ için $a > s$ olsaydı, $s$ çevresindeki kısa bir $[a_k, b_k]$ aralığı $b_k < a$ verirdi. $s$'den küçük bir $b$ üst sınırı olsaydı, büyük $k$ için $a_k > b$ olurdu ve $a_k$ bir üst sınır olurdu.
:::

::: hint exr:reals-rational-functions
Madde 1 için $rp$ çarpımının baş katsayısı, $r$ ile $p$'nin baş katsayılarının çarpımıdır. Madde 2 için pozitif elemanlar toplama ve çarpmaya göre kapalıdır ve her $f \neq 0$ için $f$ ve $-f$ elemanlarından tek biri pozitiftir. O1'den O4'e kadar olan aksiyomlar bu iki olgudan çıkar. Madde 3 için $t - n$ polinomunun baş katsayısı 1'dir. $g$, $\mathbb{N}$ kümesinin bir en küçük üst sınırı olsaydı, $g - 1$ de bir üst sınır olurdu.
:::

::: hint exr:reals-diagonal
$y$ sayısının basamakları 4 ve 5'tir, bu yüzden @sec:nested-intervals kısmındaki kesme kuralı $y$ için tam da bu basamakları verir. Kesme kuralı her sayı için tek bir gösterim verir. $y = x_n$ olsaydı iki gösterim eşit olurdu ama $n$. basamakta farklıdırlar. Koşul olmasaydı, $y = 0.1999\dots$ ve $x_n = 0.2000\dots$ iki farklı basamak listesi olan tek bir sayı olabilirdi.
:::

::: hint exr:reals-unique-outline
Madde 1 için $\phi(0) = \phi(0 + 0)$ ve $\phi(x) + \phi(-x) = \phi(0)$ eşitliklerini kullanın. Madde 2 için önce tümevarımla $n \in \mathbb{N}$ için $\phi(n) = n$, sonra $n \phi(m/n) = \phi(m)$. Madde 3 için $x \ge 0$ ise $x = (\sqrt{x})^2$ ve $\phi(x) = \phi(\sqrt{x})^2 \ge 0$ olur. Bir $x$ için $\phi(x) < x$ olsaydı, $\phi(x) < q < x$ olan bir rasyonel $q$ seçip $\phi$'yi $q < x$ eşitsizliğine uygulayın.
:::

::: hint exr:reals-dedekind
$\alpha < \beta$ ifadesini $\alpha \subsetneq \beta$ olarak tanımlayın ve önce O1'i kontrol edin: iki kesimden biri diğerini içerir. $\alpha$ kesiminin negatifi, bir $r > 0$ rasyonel sayısı için $-p - r \notin \alpha$ olan $p$ sayılarının kümesidir. Pozitif kesimlerin çarpımını önce @sec:constructions-of-r kısmındaki gibi tanımlayın ve işaretlerle genişletin. Tamlık ispatı kesimlerin birleşimidir.
:::
