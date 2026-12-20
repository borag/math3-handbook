---
title: Çözümler
source: content/N1-calculus/06-intervals/solutions.md
source_hash: "9da91c5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:int-ivt
1. $f(x) = x^3 + 2x - 5$ olsun. O zaman $f(1) = -2 < 0 < 7 = f(2)$ ve $f$ sürekli olduğu için @thm:intermediate-value ile $[1, 2]$ içinde bir kök vardır. Sonra $f(1.5) = 1.375 > 0$ olduğundan $[1, 1.5]$ bulunur ve $f(1.25) = -0.546875 < 0$ olduğundan $[1.25, 1.5]$ bulunur.
2. $4/2^n \le 10^{-3}$ olmalı, yani $2^n \ge 4000$. $2^{11} = 2048$ ve $2^{12} = 4096$ olduğundan cevap $n = 12$'dir.
3. Hayır. $[-1, 1] \setminus \{0\}$ tanım kümesi bir aralık değildir ve $1/x$, $[-1, 1]$ üzerinde sürekli değildir; 0'da tanımlı bile değildir.
:::

::: answer chk:int-roots-fixed-points
1. Baş katsayı dışındaki katsayılar $0, 4, -2$'dir, bu yüzden $S = 6$ ve $M = 12$. Sonra $p(12) = 1774 > 0$ ve $p(-12) = -1778 < 0$.
2. Dönüşüm $[0, 1]$'i $[0, 1]$ içine gönderir ve süreklidir, bu yüzden @prop:fixed-point-interval uygulanır. $g(x) = 1 - x^3 - x$ ile: $g(0.5) = 0.375 > 0$ ve $g(0.75) = -0.171875 < 0$, bu yüzden sabit nokta $[0.5, 0.75]$ içindedir.
3. Dönüşüm $[0, 1]$'i $[0, 1]$ içine göndermez: $f(1) = 2$. Önerme yeterli bir koşul verir; bu koşulu sağlamayan bir dönüşümün yine de bir sabit noktası olabilir.
:::

::: answer chk:int-evt
1. $x \in (-1, 2]$ için $x^2$ değerleri $[0, 4]$ içindedir; maksimum değer 4'tür ve $x = 2$'de, minimum değer 0'dır ve $x = 0$'da alınır. Aralık kapalı olmadığı için teorem uygulanmasa da ikisi de vardır.
2. $f(x) = \min(1, |4x - 2|)$ fonksiyonunun minimum değeri 0'dır ve $\tfrac12$'de alınır; maksimum değeri 1'dir ve her $x \ge \tfrac34$ noktasında alınır. $f(x) = x$ fonksiyonunun ikisi de yoktur.
3. $f(x_{n_k}) \to f(c)$ adımında, @cor:cont-sequential ile. @fig:int-evt-failures (c) içindeki fonksiyon için $x_n$ noktaları $c = 1$'e yakınsar ama $f(x_n) \to 1 \ne 0 = f(1)$.
:::

::: answer chk:int-uniform
1. $x, y \in [-1, 1]$ için $|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 3|x - y|$. Bu yüzden $\delta = 0.03/3 = 0.01$ işe yarar.
2. $x_n = n + 1/n$ ve $y_n = n$ alın. O zaman $x_n - y_n \to 0$ ve $x_n^3 - y_n^3 = 3n + 3/n + 1/n^3 \ge 3$.
3. Evet, @thm:heine-cantor ile. Doğrudan: $x, y \in [0.01, 1]$ için $|1/x - 1/y| = |x - y|/(xy) \le 10^4 |x - y|$, bu yüzden $\varepsilon = 1$ için $\delta = 10^{-4}$ işe yarar.
:::

::: answer chk:int-inverse
1. $x < y$ için $x^3 < y^3$ ve $x < y$, bu yüzden $f(x) < f(y)$. @cor:int-image-interval ile görüntü bir aralıktır. $f(n) \ge n$ olduğundan üstten sınırlı değildir, $f(-n) \le -n$ olduğundan alttan sınırlı değildir, bu yüzden görüntü $\mathbb{R}$'dir. Ters fonksiyon @thm:continuous-inverse ile süreklidir.
2. $f(1) = 2$ ve $f(2) = 10$, bu yüzden $f^{-1}(2) = 1$ ve $f^{-1}(10) = 2$.
3. $x < \tfrac12$ için $f(x) = x$ ve $x \ge \tfrac12$ için $f(x) = x + 1$. Görüntüsü $[0, \tfrac12) \cup [\tfrac32, 2]$ bir aralık değildir.
:::

## Alıştırmalar

::: solution exr:int-roots-intervals
1. $f(x) = x^3 + x - 1$ için $f(0) = -1$ ve $f(1) = 1$. Sonra $f(0.5) = -0.375$ ve $f(0.75) = 0.171875$, bu yüzden bir kök $[0.5, 0.75]$ içindedir.
2. $g(x) = x^4 - x - 1$ için $g(1) = -1$ ve $g(2) = 13$.
3. $h(x) = x^2 - \sqrt{x + 1}$, @thm:composition-continuous ile $[1, 2]$ üzerinde süreklidir ve $h(1) = 1 - \sqrt2 < 0$, $h(2) = 4 - \sqrt3 > 0$.

Her durumda çözümü @thm:intermediate-value verir.
:::

::: solution exr:int-bisection-steps
1. $2^{-n} \le 10^{-6}$ olmalı, yani $2^n \ge 10^6$. $2^{19} = 524\,288$ ve $2^{20} = 1\,048\,576$ olduğundan cevap 20'dir. $10^{-12}$ için cevap 40'tır, çünkü $2^{39} \approx 5.5 \times 10^{11}$ ve $2^{40} \approx 1.1 \times 10^{12}$.
2. $1.5^2 = 2.25 < 3$ olduğundan $[1.5, 2]$; $1.75^2 = 3.0625 > 3$ olduğundan $[1.5, 1.75]$; $1.625^2 = 2.640625 < 3$ olduğundan $[1.625, 1.75]$; $1.6875^2 = 2.84765625 < 3$ olduğundan $[1.6875, 1.75]$ bulunur. Aralıklar $\sqrt3 = 1.7320\dots$ sayısına yaklaşır.
:::

::: solution exr:int-fixed-check
1. $0 \le x \le 1$ için değerler $[\tfrac14, \tfrac34]$ içindedir, bu yüzden önerme uygulanır. $x^2/2 - x + \tfrac14 = 0$ denkleminin kökleri $1 \pm 1/\sqrt2$'dir ve yalnızca $1 - 1/\sqrt2 \approx 0.293$ değeri $[0, 1]$ içindedir.
2. Uygulanır. Tek sabit nokta $\tfrac12$'dir.
3. Uygulanmaz, çünkü $f(1) = \tfrac32$. Sabit nokta yoktur: $x^2 - x + \tfrac12 = (x - \tfrac12)^2 + \tfrac14 > 0$.
4. Uygulanır. Sabit noktalar 0 ve 1'dir, yani $\sqrt x = x$ denkleminin çözümleridir.
:::

::: solution exr:int-evt-which
1. Maksimum değer 1'dir ve 0'da alınır; minimum değer $-1$'dir ve $-2$'de alınır. Teorem uygulanır.
2. $1 + x^2 \ge 2x$ olduğundan değerler en çok $\tfrac12$'dir ve bu, 1'deki değerdir: maksimum. Değerler en az 0'dır ve bu, 0'daki değerdir: minimum. Aralık sınırlı olmasa da ikisi de vardır.
3. Minimum değer 0'dır ve 0, 1 ve 2'de alınır. Değerler 1'in ve 2'nin yakınında 1'e aşağıdan yaklaşır ve 1'e hiç ulaşmaz, bu yüzden maksimum yoktur. Fonksiyon 1'de ve 2'de sürekli değildir.
4. Maksimum değer 1'dir ve 1'de alınır. $1/x$ değerleri pozitiftir ve 0'a yaklaşır, bu yüzden minimum yoktur. Aralık sınırlı değildir.
:::

::: solution exr:int-odd-degree-bound
2'ye bölün: $x^3 - 3.5x + 15$. O zaman $S = 0 + 3.5 + 15 = 18.5$ ve $M = 37$. $p(37) = 101\,077 > 0$ ve $p(-37) = -101\,017 < 0$ bulunur. $p(-3) = -3$ ve $p(-2) = 28$ olduğundan bir kök $(-3, -2)$ içindedir. $x^2 + 1$ için sınır, $|x| \ge M$ olan her iki tarafta $x^2(1 + r(x)) > 0$ verir, çünkü $(-M)^2 > 0$. İşaret değişmez.
:::

::: solution exr:int-onto-coincidence
$g$ örten olduğundan $g(s) = 0$ ve $g(t) = 1$ olan $s, t \in [0, 1]$ vardır. $h = f - g$ olsun; $h$ süreklidir. O zaman $h(s) = f(s) \ge 0$ ve $h(t) = f(t) - 1 \le 0$. $s$ ile $t$ arasındaki aralıkta @thm:intermediate-value, $h(c) = 0$ olan bir $c$ verir. Örtenlik olmadan sonuç geçersiz olabilir: $f(x) = 0$ ve $g(x) = \tfrac12$ hiçbir noktada eşit değildir.
:::

::: solution exr:int-sqrt-uniform
1. $x \ge y \ge 0$ olsun. Kare alarak $\sqrt y + \sqrt{x - y} \ge \sqrt x$ olduğu görülür: sol tarafın karesi $y + 2\sqrt{y(x - y)} + x - y \ge x$. Bu yüzden $\sqrt x - \sqrt y \le \sqrt{x - y}$ ve $\sqrt x - \sqrt y \ge 0$.
2. $|x - y| < \varepsilon^2$ ise $|\sqrt x - \sqrt y| \le \sqrt{|x - y|} < \varepsilon$.
3. $y = 0$ ve $x = 1/n^2$ alın. O zaman $|\sqrt x - \sqrt y| = 1/n$ ve $K|x - y| = K/n^2$. $1/n \le K/n^2$ eşitsizliği $n > K$ için sağlanmaz.
:::

::: solution exr:int-bisection-cubic
1. $2^{-n} \le 10^{-10}$ olmalı. $2^{33} \approx 8.6 \times 10^9$ ve $2^{34} \approx 1.7 \times 10^{10}$ olduğundan tahmin 34 adımdır ve `FindRoot` 34 bildirir.
2. Son aralık $[1.324717957235\dots, 1.324717957293\dots]$'dir ve uzunluğu $2^{-34} \approx 5.8 \times 10^{-11}$'dir. Orta nokta $1.3247179572645$ ile bir kök arasındaki uzaklık en çok $2^{-35} \approx 2.9 \times 10^{-11}$'dir. Kök $1.3247179572447\dots$ sayısıdır.
3. $0 \le x < 1$ için $x^3 \le x$, bu yüzden $f(x) \le -1$. $-1 \le x < 0$ için $x^3 - x = |x|(1 - x^2) < 1$, çünkü iki çarpan da en çok 1'dir ve ikisi birden 1 değildir. $x < -1$ için $x^3 - x = x(x^2 - 1) < 0$. Böylece $x < 1$ için $f(x) < 0$. $1 \le y < x$ için $f(x) - f(y) = (x - y)(x^2 + xy + y^2 - 1) > 0$, çünkü $x^2 + xy + y^2 \ge 3$. Bu yüzden $f$'nin $[1, \infty)$ içinde en çok bir kökü vardır ve 1'in altında kökü yoktur.
4. İki uç en çok $10^{-17}$ kadar farklı olmalı, ama $[1, 2]$ içindeki iki farklı `float64` sayısı en az $2^{-52}$ kadar farklıdır. Program, ikinci durdurma kuralıyla iki komşu sayıda durur.
:::

::: solution exr:int-uniform-sequences
1. Düzgün süreklidir: $[-2, 2]$ üzerinde $|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 12|x - y|$, bu yüzden $\delta = \varepsilon/12$.
2. Düzgün sürekli değildir: $x_n = 1/n$ ve $y_n = 1/(n + 1)$ için $|f(x_n) - f(y_n)| = 2n + 1 \ge 3$.
3. Düzgün süreklidir: $\left|\dfrac{x}{1 + x} - \dfrac{y}{1 + y}\right| = \dfrac{|x - y|}{(1 + x)(1 + y)} \le |x - y|$, bu yüzden $\delta = \varepsilon$.
4. Düzgün süreklidir: fark $\dfrac{|x - y|\,|x + y|}{(1 + x^2)(1 + y^2)}$ ifadesidir ve $|x| \le \tfrac12(1 + x^2)$ eşitsizliği $|x + y| \le (1 + x^2)(1 + y^2)$ verir. Bu yüzden $\delta = \varepsilon$ işe yarar.
:::

::: solution exr:int-images
1. $f(x) = \min(1, |4x - 1|)$, $(0, 1)$ üzerinde süreklidir; $f(\tfrac14) = 0$ ve $x \ge \tfrac12$ için $f(x) = 1$; değerleri $[0, 1]$ içindedir, bu yüzden @cor:int-image-interval ile görüntü $[0, 1]$'dir. $4x(1 - x)$ fonksiyonunun değerleri $(0, 1]$ içindedir, $\tfrac12$'de değeri 1'dir ve $x$ 0'a yakınken değerleri 0'a yakındır; @cor:int-image-interval ile görüntü $(0, 1]$'dir.
2. $f(x) = \dfrac{2x - 1}{x(1 - x)}$. $(0, 1)$ üzerinde süreklidir. $x \to 0^+$ iken $-\infty$'a, $x \to 1^-$ iken sonsuza ıraksar, bu yüzden görüntü iki yandan da sınırlı olmayan bir aralıktır, yani $\mathbb{R}$'dir.
3. @cor:int-image-closed ile $[0, 1]$'in görüntüsü kapalı ve sınırlı bir $[m, M]$ aralığıdır. $(0, 1)$ de $\mathbb{R}$ de bu biçimde değildir.
:::

::: solution exr:int-uniform-pieces
1. $\varepsilon > 0$ olsun ve $\delta_1$ ile $\delta_2$, $\varepsilon/2$ için sırasıyla $[a, b]$ ve $[b, c]$ üzerinde işe yarasın. $\delta = \min(\delta_1, \delta_2)$ alın ve $x < y$, $|x - y| < \delta$ olsun. İki nokta da aynı parçadaysa sınır açıktır. $x \le b \le y$ ise $|x - b| < \delta$ ve $|b - y| < \delta$, bu yüzden $|f(x) - f(y)| \le |f(x) - f(b)| + |f(b) - f(y)| < \varepsilon$.
2. @thm:heine-cantor ile $f$, $[0, 1]$ üzerinde düzgün süreklidir. Madde 1'deki akıl yürütme $[0, 1]$ ve $[1, \infty)$ için aynı biçimde işler.
3. $\sqrt x$, $[0, \infty)$ üzerinde süreklidir. $[1, \infty)$ üzerinde $|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12|x - y|$, bu yüzden orada düzgün süreklidir. Sonucu madde 2 verir.
:::

::: hint exr:int-injective-path
Madde 1 için: $I$ bir aralık olduğundan $f$'nin iki argümanı $I$'nın noktalarıdır ve farkları $(1 - t)(x' - x) + t(y' - y) > 0$'dır. Yani birbirinden farklıdırlar ve bire birlik $g(t) \ne 0$ verir. Madde 2 için: $g(0)$ ve $g(1)$ zıt işaretli olsaydı @thm:intermediate-value, $g$'nin bir sıfırını verirdi. Madde 3 için bir $x < x'$ çiftini sabitleyin; o zaman bütün çiftlerde $f(y') - f(y)$ aynı işaretlidir.
:::

::: hint exr:int-exactly-twice
$f$'nin her değeri tam iki kez aldığını varsayın. $f(a) = f(b) = y$ olan $a < b$ alın. O zaman $(a, b)$ üzerinde $f(x) \ne y$, yani $f - y$ orada işaret değiştirmez; $f$ yerine $-f$ almak varsayımı korur, bu yüzden $f > y$ diyelim. @thm:extreme-value gereğince $f$'nin $[a, b]$ üzerinde bir $M > y$ maksimum değeri vardır. $M$, $(a, b)$ içinde $c_1 < c_2$ noktalarında iki kez alınıyorsa, $M$'nin biraz altındaki değerler $(a, c_1)$, $(c_1, c_2)$ ve $(c_2, b)$ içinde alınır. $M$, $[a, b]$ içinde bir $c$ noktasında bir kez alınıyorsa, $[a, b]$ dışında bir $d$ noktasında bir kez daha alınır; $d > b$ diyelim. O zaman $M$'nin biraz altındaki değerler $(a, c)$, $(c, b)$ ve $(b, d)$ içinde alınır. İki durum da üç kez alınan bir değer verir. Üç kez için bir zikzak işe yarar: her $[k, k + 1]$ üzerinde doğrusal olan ve tam sayılarda uygun değerler alan sürekli bir fonksiyon.
:::

::: hint exr:int-periodic
$f(x) = f(x - \lfloor x \rfloor)$ olduğundan $f$'nin her değeri $[0, 1]$ üzerindeki bir değerdir. $[0, 1]$ üzerinde @thm:extreme-value uygulanabilir. Düzgün süreklilik için $[0, 2]$ üzerinde @thm:heine-cantor kullanın ve $\delta \le 1$ seçin. $|x - y| < \delta$ ise iki noktayı aynı tam sayı kadar kaydırın ki küçük olan $[0, 1]$ içinde kalsın; o zaman ikisi de $[0, 2]$ içindedir.
:::

::: hint exr:int-monotone-ivp
@prop:cont-monotone-one-sided ile $f$'nin her $c$ noktasında tek yönlü limitleri vardır ve $f(c^-) \le f(c) \le f(c^+)$. $f(c^-) < f(c^+)$ ise $f$'nin hiçbir değeri $(f(c^-), f(c))$ ve $(f(c), f(c^+))$ açık aralıklarında değildir, ama bunlardan biri boş değildir ve $f$'nin iki değeri arasında yer alır. $I$'nın bir ucunda yalnızca bir taraf kullanın. İkinci madde için, $f^{-1}$ artandır ve görüntüsü $I$ aralığıdır.
:::

::: hint exr:int-uc-extension
Madde 1 için $\varepsilon$'a karşılık gelen $\delta$'yı alın; $(x_n)$ bir Cauchy dizisi olduğundan büyük $m, n$ için $|x_m - x_n| < \delta$. Madde 2 için iki diziyi terimlerini sırayla alarak tek bir dizide birleştirin; birleştirilmiş dizi $a$'ya yakınsar, bu yüzden değerleri yakınsar ve iki limit eşittir. Sonra @thm:sequential-criterion ile sonuca varın. Madde 3 için bir yön, iki uca uygulanan madde 2'dir; öbür yön $[a, b]$ üzerinde @thm:heine-cantor ile gelir. $1/x$ fonksiyonunun $0^+$'da sonlu limiti yoktur.
:::

::: hint exr:int-universal-chord
Madde 1 için $[0, 1 - \tfrac1n]$ üzerinde $g(x) = f(x + \tfrac1n) - f(x)$ olsun. $g(0) + g(\tfrac1n) + \dots + g(\tfrac{n-1}{n})$ toplamı teleskopik olarak $f(1) - f(0) = 0$ eder. Bu yüzden ya bir terim 0'dır ya da iki terim zıt işaretlidir ve aralarında @thm:intermediate-value uygulanır. Madde 2 için $\sin^2$ fonksiyonunun periyodu $\pi$'dir, bu yüzden $\sin^2(\pi(x + h)/h) = \sin^2(\pi x/h)$ ve $f(x + h) - f(x) = -h \sin^2(\pi/h)$. $1/h$ bir tam sayı olmadığından bu 0 değildir. Sonuç Paul Lévy'ye aittir [@levy1934]; ayrıca bkz. [@boas1996].
:::
