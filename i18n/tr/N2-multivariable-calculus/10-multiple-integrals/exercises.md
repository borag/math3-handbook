---
title: Alıştırmalar
source: content/N2-multivariable-calculus/10-multiple-integrals/exercises.md
source_hash: "67d37ee5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mult-box-practice {level=1}
Ardışık integrallerle hesaplayın.

1. $\iint_{[0,2] \times [0,1]} (x^2 y + 3y^2) \, dA$.
2. $\iint_{[0,\pi] \times [0,\pi/2]} \sin x \cos y \, dA$.
3. $\iiint_{[0,1] \times [0,2] \times [0,3]} (x + y + z) \, dV$.
:::

::: exercise exr:mult-region-practice {level=1}
Bölgeyi çizin ve integrali hesaplayın.

1. $\iint_D (x + y) \, dA$, burada $D$ köşeleri $(0, 0)$, $(2, 0)$ ve $(0, 2)$ olan üçgendir.
2. $\iint_D y \, dA$, burada $D$ bölgesi $y = \sqrt{x}$, $y = 0$ ve $x = 4$ ile sınırlanmıştır.
3. $y = x^2$ ve $y = 2 - x^2$ parabolleri arasında kalan bölgenin alanı.
:::

::: exercise exr:mult-sums-practice {level=1}
$Q = [0, 2] \times [0, 2]$ karesi üzerinde $f(x, y) = x + 2y$ olsun ve $P$, $Q$'nun dört birim kareye bölüntüsü olsun.

1. Alt toplam $L(f, P)$'yi ve üst toplam $U(f, P)$'yi hesaplayın.
2. Orta nokta toplamını hesaplayın. Bu, her karenin merkezinin seçildiği Riemann toplamıdır.
3. $\iint_Q f \, dA$ değerini @thm:fubini-box ile hesaplayın. Değerin $L(f, P)$ ile $U(f, P)$ arasında olduğunu kontrol edin ve orta nokta toplamının bu değeri neden kesin olarak verdiğini açıklayın.
:::

::: exercise exr:mult-mass-practice {level=1}
İnce bir levha $[0, 1]^2$ karesini doldurur ve yoğunluğu $\rho(x, y) = 1 + x$'tir.

1. Levhanın kütlesini bulun.
2. Kütle merkezini bulun (@def:centre-of-mass). Kütle merkezi karenin merkezinin solunda mı sağında mı, nedenini açıklayın.
3. Levhaya dik olan ve orijinden geçen $z$ eksenine göre eylemsizlik momentini bulun (@def:moment-of-inertia).
:::

::: exercise exr:mult-order-practice {level=2}
İntegrasyon sırasını değiştirin, sonra hesaplayın.

1. $\int_0^1 \int_{\sqrt y}^1 \sqrt{1 + x^3} \, dx \, dy$.
2. $\int_0^2 \int_{y/2}^1 e^{x^2} \, dx \, dy$.
3. $\int_0^1 \int_x^1 \frac{\sin y}{y} \, dy \, dx$.
:::

::: exercise exr:mult-cone {level=2}
1. Köşeleri $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ olan dörtyüzlünün hacmini, $dz \, dy \, dx$ sırasıyla ardışık üç katlı integral olarak hesaplayın.
2. Bir koninin yüksekliği $h$ ve tabanı yarıçapı $r$ olan bir disktir. Tabana paralel dilimleri ve @eq:mult-slices eşitliğini kullanarak hacminin $\frac13 \pi r^2 h$ olduğunu gösterin. Yarıçapı $\rho$ olan bir diskin alanının $\pi \rho^2$ olduğunu kullanabilirsiniz.
3. Aynı yolla, tabanı kenarı $s$ olan bir kare olan ve yüksekliği $h$ olan bir piramidin hacmini bulun.
:::

::: exercise exr:mult-centroid {level=2}
1. $0 \le x \le \pi$ için $y = \sin x$ eğrisinin bir kemerinin altındaki bölgenin ağırlık merkezini bulun.
2. $x^2 + y^2 + z^2 \le 1$, $z \ge 0$ ile verilen dolu yarım yuvarın ağırlık merkezini bulun. $z$ yüksekliğindeki dilimleri ve yarım yuvarın $\frac23 \pi$ olan hacmini kullanın.
:::

::: exercise exr:mult-parallel-axis {level=2}
$D$, kütlesi $m$ ve kütle merkezi $\bar{\mathbf{x}}$ olan bir cisim olsun. $L$ bir eksen olsun ve $L_0$, $\bar{\mathbf{x}}$ noktasından geçen ve $L$'ye paralel olan, $L$'ye uzaklığı $s$ olan eksen olsun.

1. Paralel eksen teoremini ispatlayın: $I_L = I_{L_0} + m s^2$. $L_0$'ı $z$ ekseni üzerine koyun, $L$'yi $(s, 0, 0)$ noktasından geçirin ve $\int_D x \rho = 0$ eşitliğini kullanın.
2. Yoğunluğu 1 olan $[0, 1]^3$ küpü için, $z$ ekseni üzerindeki ayrıta göre ve merkezinden geçen paralel eksene göre eylemsizlik momentini hesaplayın ve 1. maddeyi kontrol edin.
:::

::: exercise exr:mult-improper-practice {level=2}
@chk:mult-improper içindeki gibi, sürekli bir $f \ge 0$ fonksiyonunun $[1, \infty)^2$ üzerindeki integrali, bu limit sonluysa, $[1, a]^2$ kareleri üzerindeki integrallerinin $a \to \infty$ iken limitidir. $p > 0$ olsun.

1. $\iint_{[1,\infty)^2} (xy)^{-p} \, dA$ integralinin ancak ve ancak $p > 1$ ise sonlu olduğunu gösterin ve o zaman değerini bulun.
2. $\iint_{[1,\infty)^2} (x + y)^{-p} \, dA$ integralinin $p > 2$ için sonlu olduğunu ve $p = 3$ için $\frac14$ olduğunu gösterin.
3. $p = 2$ için, dolayısıyla her $p \le 2$ için 2. maddedeki integralin sonsuz olduğunu gösterin. Bölge üzerinde $x + y \le xy + 1 \le 2xy$ eşitsizliğini kullanarak, 2. maddedeki integralin neden 1. maddedekinden daha büyük bir kuvvet istediğini açıklayın.
:::

::: exercise exr:mult-differentiate-under {level=3}
$f$ ve $\partial f/\partial x$, $[a, b] \times [c, d]$ üzerinde sürekli olsun ve $F(x) = \int_c^d f(x, y) \, dy$ olsun. $F$'nin türevlenebilir olduğunu ve şu eşitliğin geçerli olduğunu ispatlayın:
$$ F'(x) = \int_c^d \frac{\partial f}{\partial x}(x, y) \, dy . $$
$G$ sağ taraf olsun. $G$'nin sürekli olduğunu gösterin, $\int_a^x G(t) \, dt$ integralini @thm:fubini-box ve analizin temel teoremi ile hesaplayın ve türevini alın. @lem:tech-differentiate-under ile karşılaştırın.
:::

::: exercise exr:mult-graph-content-zero {level=3}
1. $f \colon [a, b] \to \mathbb{R}$, N1 anlamında integrallenebilir olsun. $f$'nin grafiğinin $\mathbb{R}^2$ içinde içeriği sıfır olduğunu ispatlayın. @fig:mult-content-zero içindeki gibi $U(f, P) - L(f, P) < \varepsilon$ olan bir bölüntü kullanın.
2. $\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^2$ için $\lVert \boldsymbol{\gamma}(s) - \boldsymbol{\gamma}(t) \rVert \le K |s - t|$ olsun. $\boldsymbol{\gamma}$'nın görüntüsünün içeriğinin sıfır olduğunu ispatlayın. $[0, 1]$ aralığını $k$ eşit parçaya bölün ve her parçanın görüntüsünü bir kareyle örtün.
3. $D_1$ ve $D_2$ Jordan ölçülebilir olsun. $D_1 \cap D_2$ ve $D_1 \setminus D_2$ kümelerinin Jordan ölçülebilir olduğunu ispatlayın.
:::

::: exercise exr:mult-iterated-differ {level=3}
Orijin dışında $[0, 1]^2$ içindeki $(x, y)$ için $f(x, y) = \dfrac{x - y}{(x + y)^3}$ olsun.

1. $\frac{\partial}{\partial y} \frac{y}{(x + y)^2} = f(x, y)$ olduğunu gösterin ve $\int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$ integralini hesaplayın.
2. İntegrali diğer sırayla hesaplayın. Bu neden @thm:fubini-box ile çelişmez?
3. Her $\delta \in (0, 1)$ için $\iint_{[\delta, 1]^2} f \, dA = 0$ olduğunu gösterin. Yani $[\delta, 1]^2$ kareleri üzerindeki limit 0'dır, bu da üçüncü bir cevaptır.
:::

::: exercise exr:mult-cubature-compute {level=2 compute=true}
`examples/N2/cubature` içindeki `Product`, `MidpointRule` ve `MonteCarlo` fonksiyonlarını kullanın.

1. Birim disk $D$ üzerinde $\iint_D e^{-(x^2 + y^2)} \, dA$ integralini tahmin edin. Bölüm 11'e göre kesin değeri $\pi(1 - e^{-1})$'dir. Fonksiyonu $[-1, 1]^2$ üzerine 0 ile genişletin. $k = 10, 30, 100, 300, 1000$ için $N = k^2$ nokta ile orta nokta kuralının ve Monte Carlo'nun hatalarını tablo hâlinde gösterin.
2. $\int_{[0,1]^6} e^{x_1 + \dots + x_6} \, d\mathbf{x} = (e - 1)^6$ integralini, $k = 2, \dots, 6$ için orta nokta kuralıyla ($N = k^6$) ve aynı $N$ ile Monte Carlo ile tahmin edin. Bağıl hataları $N$'ye karşı logaritmik ölçekte çizin ve eğimleri tahmin edin. Hangi yöntem kazanıyor ve hangi $N$'den itibaren?
:::

::: exercise exr:mult-fubini-lean {level=2 lean=true}
Mathlib'de integral, Lebesgue integralidir (@rem:mult-lebesgue) ve $[a, b] \times [c, d]$ dikdörtgeni `Set.Icc a b ×ˢ Set.Icc c d` ile yazılır. `f : ℝ × ℝ → ℝ` sürekli olsun. Lean'de, `f`'nin dikdörtgen üzerindeki integralinin ardışık integrale eşit olduğunu `MeasureTheory.setIntegral_prod` ile ispatlayın. Sonra iki ardışık integralin eşit olduğunu `MeasureTheory.integral_integral_swap` ile ispatlayın. Her iki durumda da önce `f`'nin dikdörtgen üzerinde integrallenebilir olduğunu gösterin, çünkü `f` kompakt bir küme üzerinde süreklidir.
:::

::: lean exr:mult-fubini-lean
:::

::: exercise exr:mult-basel {level=4 source=beukers1993}
Bu alıştırma, Beukers, Calabi ve Kolk'un izinden, $\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$ eşitliğini bir çift katlı integralle ispatlar. 4. maddede Bölüm 11'deki değişken değiştirme teoremini kullanır (@thm:change-of-variables).

1. $0 < a < 1$ olsun. $\frac{1}{1 - xy}$ ifadesini geometrik seri olarak açın ve $\iint_{[0,a]^2} \frac{dA}{1 - xy} = \sum_{n=1}^\infty \frac{a^{2n}}{n^2}$ olduğunu ispatlayın. $a \to 1$ alarak $\iint_{[0,1]^2} \frac{dA}{1 - xy} = \sum_{n \ge 1} \frac{1}{n^2}$ eşitliğini has olmayan integral olarak elde edin.
2. Aynı yolla $\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$ olduğunu gösterin.
3. $\sum_{n \ge 1} \frac{1}{n^2} = \frac43 \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$ olduğunu gösterin.
4. $T$, $u > 0$, $v > 0$, $u + v < \pi/2$ ile verilen açık üçgen olsun. $\Phi(u, v) = \big( \frac{\sin u}{\cos v}, \frac{\sin v}{\cos u} \big)$ dönüşümünün $T$'yi $(0, 1)^2$ açık karesi üzerine birebir örten biçimde gönderdiğini ve görüntü noktası $(x, y)$ için Jacobi determinantının $1 - x^2 y^2$ olduğunu gösterin. $\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2}$ integralinin $T$'nin alanı, yani $\pi^2/8$ olduğu sonucuna varın.
5. $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$ olduğu sonucuna varın.
:::

## Konuşalım

- @exr:mult-iterated-differ alıştırmasında aynı fonksiyonun iki ardışık integrali birbirinden farklıdır. @thm:fubini-box teoreminin hangi varsayımı bozuluyor? Yalnızca ardışık integralleri hesaplayan bir programın hiçbir uyarı vermeden nasıl yanlış cevap verebileceği üzerine konuşun.
- Karenin iki koordinatı da rasyonel olan noktalarının kümesinin bu bölümün anlamında alanı yoktur (@pit:mult-not-jordan), ama bu küme sayılabilir bir kümedir. Alanının 0 olması gerekip gerekmediğini ve @rem:mult-lebesgue açıklamasının bu konuda ne söylediğini tartışın.
- Çarpım orta nokta kuralı $n$ boyutunda $k^n$ nokta ister. Monte Carlo ise her boyutta, $\varepsilon$ standart hatası için yaklaşık $\sigma^2 / \varepsilon^2$ nokta ister. Monte Carlo'nun kazanmaya başladığı boyut üzerine konuşun.
- @ex:mult-order-swap örneğinde integrasyon sırasının nasıl değiştirileceğini bir arkadaşınıza öğretin. Bölgeyi çizin, önce düşey doğrularla, sonra yatay doğrularla dilimleyin ve yeni sınırları çizimden okuyun.
- Küçük proje: düzlemde bir bölgeyi küçük karelerden oluşan bir ızgarayla örten ve merkezi bölgenin içinde kalan karelerin alanlarını toplayan bir program yazın. Bunu birim diskin ve $y = x^2$ ile $y = 2 - x^2$ arasındaki bölgenin alanını tahmin etmek için kullanın ve kareler küçüldükçe hatanın nasıl azaldığını gösterin.
