---
title: Alıştırmalar
source: content/N1-calculus/10-riemann-integral/exercises.md
source_hash: "257bb1fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ri-sums-by-hand {level=1}
1. $[0, 2]$ üzerinde $f(x) = 2x + 1$ ve $P = \{0, \tfrac12, 1, 2\}$ için $L(f, P)$ ve $U(f, P)$ değerlerini hesaplayın.
2. $P$'ye $\tfrac14$ noktasını ekleyin ve iki toplamı yeniden hesaplayın. Hangi toplam değişti ve ne kadar değişti?
3. $[-1, 1]$ üzerinde $f(x) = x^2$ ve $P = \{-1, -\tfrac12, 0, \tfrac12, 1\}$ için $L(f, P)$ ve $U(f, P)$ değerlerini hesaplayın.
:::

::: exercise exr:ri-integral-x {level=1}
Eşit parçalar ve @cor:ri-sequence-of-partitions sonucunu kullanın.

1. $b > 0$ için $\int_0^b x \, dx = b^2/2$ ve $\int_0^b x^2 \, dx = b^3/3$ olduğunu ispatlayın.
2. $c > 0$ için $\int_{-c}^0 x \, dx = -c^2/2$ ve $\int_{-c}^0 x^2 \, dx = c^3/3$ olduğunu ispatlayın.
3. @eq:ri-additivity-any-order ile her gerçek $a$ ve $b$ için şunu çıkarın:
$$ \int_a^b x \, dx = \frac{b^2 - a^2}{2} , \qquad \int_a^b x^2 \, dx = \frac{b^3 - a^3}{3} . $$
:::

::: exercise exr:ri-bounds {level=1}
1. $1 \le \int_0^1 \sqrt{1 + x^3} \, dx \le \sqrt2$ olduğunu gösterin. Sonra $\{0, \tfrac12, 1\}$ bölüntüsünü kullanarak integrali içeren daha kısa bir aralık bulun.
2. $\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$ olduğunu gösterin.
:::

::: exercise exr:ri-mean-values {level=1}
@exr:ri-integral-x alıştırmasını kullanın. Aşağıdakiler için ortalama değer $\mu$'yu ve @prop:mean-value-integral önermesindeki bütün $c$ noktalarını bulun:

1. $[0, 3]$ üzerinde $f(x) = x^2$;
2. $[0, 2]$ üzerinde $f(x) = 2x + 1$;
3. $[-1, 2]$ üzerinde $f(x) = x^2$.
:::

::: exercise exr:ri-change-one-point {level=2}
$f$, $[a, b]$ üzerinde integrallenebilir olsun ve $g$, $[a, b]$ içindeki sonlu sayıda noktada $f$'den farklı olsun. $g$'nin integrallenebilir olduğunu ve $\int_a^b g = \int_a^b f$ olduğunu ispatlayın. Sonlu sayıda nokta dışında 0 olan $h = g - f$ fonksiyonuyla başlayın.
:::

::: exercise exr:ri-step-functions {level=2}
$[a, b]$ üzerinde bir $s$ fonksiyonu, $[a, b]$'nin bir $\{x_0, \dots, x_n\}$ bölüntüsü ve $c_1, \dots, c_n$ sayıları için, açık $(x_{k-1}, x_k)$ parçasındaki her $x$ için $s(x) = c_k$ ise bir basamak fonksiyonudur. $x_k$ noktalarındaki değerleri keyfîdir. $s$'nin integrallenebilir olduğunu ve şu eşitliği ispatlayın:
$$ \int_a^b s = \sum_{k=1}^{n} c_k \, (x_k - x_{k-1}) . $$
:::

::: exercise exr:ri-abs-integral {level=2}
$f$, $[a, b]$ üzerinde integrallenebilir olsun.

1. $\big| \int_a^b f \big| \le \int_a^b |f|$ olduğunu ispatlayın.
2. Her $x$ için $|f(x)| \le B$ ise $\big| \int_a^b f \big| \le B(b - a)$ olduğunu çıkarın.
3. $D$, Dirichlet fonksiyonu olsun. $|2D - 1|$'in $[0, 1]$ üzerinde integrallenebilir olduğunu, ama $2D - 1$'in integrallenebilir olmadığını gösterin.
:::

::: exercise exr:ri-odd-even {level=2}
$c > 0$ olmak üzere $f$, $[-c, c]$ üzerinde integrallenebilir olsun.

1. $f$ tek fonksiyon ise, yani her $x$ için $f(-x) = -f(x)$ ise, $\int_{-c}^{c} f = 0$ olduğunu ispatlayın. Etiketli bölüntülerin ayna görüntülerini ve @cor:ri-riemann-sequence sonucunu kullanın.
2. $f$ çift ise, yani $f(-x) = f(x)$ ise, $\int_{-c}^{c} f = 2\int_0^c f$ olduğunu ispatlayın.
3. $x^5$ ya da $x^3$ için bir ters türev kullanmadan $\int_{-2}^{2} (x^5 - 3x^3 + x^2) \, dx$ değerini hesaplayın.
:::

::: exercise exr:ri-sums-compute {level=2 compute=true}
$[0, 1]$ üzerinde $f(x) = x^3$ olsun.

1. @sec:ri-definition içindeki Go programını çalıştırın ya da kesin kesirlerle hesaplayın ve $n = 10$, $100$ ve $1000$ eşit parça için alt ve üst toplamları bulun.
2. $L_n = (n - 1)^2/(4n^2)$ ve $U_n = (n + 1)^2/(4n^2)$ olduğunu ispatlayın. $1^3 + 2^3 + \dots + m^3 = \big( m(m + 1)/2 \big)^2$ eşitliğini kullanın.
3. $\int_0^1 x^3 \, dx = \tfrac14$ olduğunu çıkarın ve $U_n - L_n < 10^{-6}$ olacak en küçük $n$'yi bulun.
4. Aynı $n$ değerleri için orta nokta toplamlarını hesaplayın ve hataları için bir formül tahmin edin. $\sum_{k=1}^{n} (k - \tfrac12)^3 = n^2(2n^2 - 1)/8$ eşitliğiyle bunu ispatlayın.
:::

::: exercise exr:ri-positive {level=2}
1. $f$, $[a, b]$ üzerinde sürekli olsun, $f \ge 0$ ve $\int_a^b f = 0$ olsun. Her $x$ için $f(x) = 0$ olduğunu ispatlayın.
2. $[0, 1]$ üzerinde $\int_0^1 f = 0$ olan, ama sıfır fonksiyonu olmayan, integrallenebilir bir $f \ge 0$ örneği verin.
3. $f$, $[a, b]$ üzerinde sürekli olsun ve $[a, b]$ üzerindeki her sürekli $g$ fonksiyonu için $\int_a^b f g = 0$ olsun. $f = 0$ olduğunu ispatlayın.
:::

::: exercise exr:ri-limits-of-sums {level=2}
Her limiti @cor:ri-riemann-sequence sonucuyla bir integral olarak yazın ve @exr:ri-integral-x alıştırmasıyla hesaplayın.

1. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k}{n^2}$.
2. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{(n + k)^2}{n^3}$.
3. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k(n - k)}{n^3}$.
:::

::: exercise exr:ri-product {level=3}
$f$ ve $g$, $[a, b]$ üzerinde integrallenebilir olsun. $fg$ çarpımının integrallenebilir olduğunu ispatlayın. @lem:ri-oscillation lemmasını ve $|f|, |g| \le B$ olacak bir $B$ sınırını kullanın.
:::

::: exercise exr:ri-thomae {level=3}
$T$, $[0, 1]$ üzerinde Thomae fonksiyonu olsun: $x = p/q$ en sade biçimde ve $q \ge 1$ ise $T(x) = 1/q$, $x$ irrasyonel ise $T(x) = 0$. $T$'nin $[0, 1]$ üzerinde integrallenebilir olduğunu ve $\int_0^1 T = 0$ olduğunu ispatlayın.
:::

::: exercise exr:ri-finitely-many-discontinuities {level=3}
$f$, $[a, b]$ üzerinde sınırlı olsun ve sonlu sayıda nokta dışında $[a, b]$'nin her noktasında sürekli olsun. $f$'nin $[a, b]$ üzerinde integrallenebilir olduğunu ispatlayın. Tek süreksizliğin $a$ ucunda olduğu durumla başlayın.
:::

::: exercise exr:ri-darboux-mesh {level=3}
$f$, $[a, b]$ üzerinde sınırlı olsun.

1. Her $\varepsilon > 0$ için şunu sağlayan bir $\delta > 0$ olduğunu ispatlayın: $\operatorname{mesh}(P) < \delta$ olan her $P$ bölüntüsü için $U(f, P) < U(f) + \varepsilon$ ve $L(f, P) > L(f) - \varepsilon$ olur. Bu, Darboux teoremidir.
2. $P_n$, $n$ eşit parçalı bölüntü olmak üzere, $f$'nin ancak ve ancak $U(f, P_n) - L(f, P_n) \to 0$ ise integrallenebilir olduğunu çıkarın.
:::

::: exercise exr:ri-cauchy-schwarz {level=3}
$f$ ve $g$, $[a, b]$ üzerinde integrallenebilir olsun.

1. Cauchy-Schwarz eşitsizliğini ispatlayın:
$$ \Big( \int_a^b f g \Big)^2 \le \int_a^b f^2 \cdot \int_a^b g^2 . $$
2. $[0, 1]$ üzerinde integrallenebilir her $f$ için $\big( \int_0^1 f \big)^2 \le \int_0^1 f^2$ olduğunu çıkarın.
:::

::: exercise exr:ri-lebesgue-criterion {level=4 source=lebesgue1902}
Lebesgue ölçütünü (@rem:ri-lebesgue) ispatlayın: $[a, b]$ üzerinde sınırlı bir $f$ fonksiyonu, ancak ve ancak süreksizlik kümesi sıfır ölçülü ise integrallenebilirdir. Şu adımları izleyin.

1. $f$'nin $x$ noktasındaki salınımı $\omega(x) = \lim_{\delta \to 0^+} \sup \{ |f(y) - f(z)| : y, z \in [a, b], |y - x| < \delta, |z - x| < \delta \}$ olsun. Limitin var olduğunu ve $f$'nin ancak ve ancak $\omega(x) = 0$ ise $x$'te sürekli olduğunu ispatlayın.
2. $\varepsilon > 0$ için $D_\varepsilon = \{ x : \omega(x) \ge \varepsilon \}$ olsun. Süreksizlik kümesinin $D_{1/m}$ kümelerinin birleşimi olduğunu ve sıfır ölçülü kümelerin sayılabilir bir birleşiminin sıfır ölçülü olduğunu ispatlayın.
3. $f$'nin integrallenebilir olduğunu varsayın. Bir $P$ bölüntüsünün iç kısmı $D_{1/m}$ ile kesişen parçalarının toplam genişliğinin en çok $m \, (U(f, P) - L(f, P))$ olduğunu gösterin ve $D_{1/m}$'in sıfır ölçülü olduğunu çıkarın.
4. Süreksizlik kümesinin sıfır ölçülü olduğunu varsayın. $D_\varepsilon$'un kapalı olduğunu ve sıfır ölçülü, kapalı ve sınırlı bir kümenin, toplam uzunluğu verilen her $\eta > 0$'dan küçük olan sonlu sayıda açık aralıkla örtülebileceğini ispatlayın. @thm:bolzano-weierstrass teoremini kullanın.
5. Parçaları ya bu sonlu sayıda aralığın içinde kalan ya da salınımı $2\varepsilon$'dan küçük olan bir bölüntü kurun ve @thm:riemann-criterion ile sonuçlandırın.
:::

## Konuşalım

- Okulda $f$'nin integrali “bir ters türevin değişimi”dir. Bu bölümün tanımının buna ne kattığını bir arkadaşınızla tartışın ve integrali olan, ama okul kuralıyla integralini alamayacağınız bir fonksiyon verin.
- @fig:ri-refinement ile bir bölüntüye eklenen yeni bir noktanın üst toplamı neden yalnızca azaltabileceğini ve bunun her alt toplamı her üst toplamdan neden küçük yaptığını bir arkadaşınıza açıklayın.
- Darboux tanımı supremumları ve infimumları, Riemann tanımı ise etiketlerdeki değerleri kullanır. Hangisinin ispat için, hangisinin bilgisayar için daha kolay olduğunu ve @thm:riemann-sums-converge teoreminin bu seçim hakkında ne söylediğini tartışın.
- Sonsuz sayıda sıçraması olan bir fonksiyon integrallenebilir olabilir, ama Dirichlet fonksiyonu olamaz. Farkı neyin yarattığını ve bir kümenin büyüklüğünün aralıklarla ölçülüp ölçülemeyeceğini @rem:ri-lebesgue ile tartışın.
- Küçük bir proje: $n = 10, 100, 1000, 10000$ için, $[0, 1]$ üzerinde $\sqrt{x}$ fonksiyonunun $n$ eşit parçalı Riemann toplamlarını, etiket olarak sol uçları, sağ uçları ve orta noktaları alarak hesaplayan bir program yazın. İntegral, Bölüm 11'in gösterdiği gibi $\tfrac23$'tür. Her toplamın hatasını $n$'ye karşı logaritmik ölçekte çizin ve eğimleri $x^2$ için bulunanlarla karşılaştırın.
