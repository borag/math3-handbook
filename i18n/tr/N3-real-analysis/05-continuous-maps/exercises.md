---
title: Alıştırmalar
source: content/N3-real-analysis/05-continuous-maps/exercises.md
source_hash: "4d12d5b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mcont-epsilon-delta {level=1}
@prop:mcont-composition kullanmadan, $\varepsilon$ ve $\delta$ ile bu dönüşümlerin sürekli olduğunu ispatlayın.

1. $d_\infty$ ile $\mathbb{R}^2$ uzayından $\mathbb{R}$ uzayına giden $(x, y) \mapsto xy$ çarpım dönüşümü, $(a, b)$ noktasında. $xy - ab = (x - a) y + a (y - b)$ eşitliğini kullanın.
2. $(0, \infty)$ üzerinde $x \mapsto 1/x$ dönüşümü, $a$ noktasında. $\delta = \min(a/2, a^2 \varepsilon / 2)$ değerinin işe yaradığını gösterin.
3. $d_\infty$ ile $\mathbb{R}^2$ uzayından $\mathbb{R}$ uzayına giden $(x, y) \mapsto \max(x, y)$ dönüşümü. Bunun $1$ sabitli bir Lipschitz dönüşümü olduğunu gösterin.
:::

::: exercise exr:mcont-evaluation-lipschitz {level=1}
$C[0, 1]$ uzayı düzgün uzaklık $d_\infty$ ile donatılmış olsun.

1. $f \mapsto f(0) + f(1)$ dönüşümünün $2$ sabitli bir Lipschitz dönüşümü olduğunu ve daha küçük hiçbir sabitin işe yaramadığını gösterin.
2. $f \mapsto \max_{[0, 1]} f$ dönüşümünün $1$ sabitli bir Lipschitz dönüşümü olduğunu gösterin.
3. $f \mapsto \int_0^1 f(t)^2\, dt$ dönüşümünün sürekli olduğunu ve bir Lipschitz dönüşümü olmadığını gösterin. $f = c$ sabit fonksiyonlarını kullanın.
:::

::: exercise exr:mcont-half-line {level=1}
1. $x \mapsto x/(1 - x)$ dönüşümünün $(0, 1)$ aralığından $(0, \infty)$ aralığı üzerine bir homeomorfizma olduğunu gösterin ve tersini bulun.
2. Madde 1'deki dönüşümden ve logaritmadan kurulan, $(0, 1)$ aralığından $\mathbb{R}$ üzerine bir homeomorfizma bulun.
3. $\mathbb{R}^2$ içindeki açık birim diskin, $x \mapsto x/(1 - d_2(x, 0))$ dönüşümüyle $\mathbb{R}^2$ ile homeomorf olduğunu gösterin.
:::

::: exercise exr:mcont-distance-continuous {level=2}
$X$ bir metrik uzay olsun ve $X \times X$ uzayına $d_1((x, y), (x', y')) = d(x, x') + d(y, y')$ çarpım metriğini verin (@def:ms-product-metric).

1. $|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$ olduğunu gösterin. Buradan $d \colon X \times X \to \mathbb{R}$ uzaklığının $1$ sabitli bir Lipschitz dönüşümü olduğunu çıkarın.
2. $x_n \to x$ ve $y_n \to y$ ise $d(x_n, y_n) \to d(x, y)$ olduğunu çıkarın.
3. $\{ (x, x) : x \in X \}$ köşegeninin $X \times X$ içinde kapalı olduğunu gösterin.
:::

::: exercise exr:mcont-lipschitz-uniform {level=2}
1. $L_1$ sabitli bir Lipschitz dönüşümü ile $L_2$ sabitli bir Lipschitz dönüşümünün bileşkesinin $L_1 L_2$ sabitli bir Lipschitz dönüşümü olduğunu gösterin.
2. Bir $\alpha$ üssüyle Hölder sürekli olan bir dönüşümün düzgün sürekli olduğunu gösterin.
3. $f \colon [a, b] \to \mathbb{R}$ fonksiyonu, $\alpha > 1$ olmak üzere, $|f(x) - f(y)| \le C |x - y|^\alpha$ koşulunu sağlasın. $f$'nin türevlenebilir olduğunu ve $f' = 0$ olduğunu gösterin, buradan $f$'nin sabit olduğunu çıkarın.
4. Sınırlı bir metrik uzayda $\alpha$ üssüyle Hölder sürekli olan bir dönüşümün, her $\beta < \alpha$ üssüyle de Hölder sürekli olduğunu gösterin.
:::

::: exercise exr:mcont-square-not-uniform {level=2}
1. $n$ ve $n + 1/n$ noktalarını kullanarak $f(x) = x^2$ fonksiyonunun $\mathbb{R}$ üzerinde düzgün sürekli olmadığını gösterin.
2. $x^2$ fonksiyonunun $[-R, R]$ üzerindeki süreklilik modülünü bulun ve $0$'a yakınsadığını doğrulayın.
3. $\sin(1/x)$ fonksiyonunun $(0, 1]$ üzerinde düzgün sürekli olmadığını, $x \sin(1/x)$ fonksiyonunun ise düzgün sürekli olduğunu gösterin.
4. $\sqrt{x}$ fonksiyonunun $[0, \infty)$ üzerinde düzgün sürekli olduğunu ve orada bir Lipschitz fonksiyonu olmadığını gösterin.
:::

::: exercise exr:mcont-closed-graph {level=2}
$f \colon X \to Y$ dönüşümünün grafiği, $X \times Y$ içinde $d_1$ çarpım metriğiyle $G = \{ (x, f(x)) : x \in X \}$ kümesidir.

1. Sürekli bir dönüşümün grafiğinin kapalı olduğunu gösterin.
2. $x \ne 0$ için $f(x) = 1/x$ ve $f(0) = 0$ olsun. $f$'nin grafiğinin $\mathbb{R}^2$ içinde kapalı olduğunu ve $f$'nin sürekli olmadığını gösterin.
3. $Y$ kompakt olsun ve $f$'nin grafiği kapalı olsun. $f$'nin sürekli olduğunu gösterin. $x_n \to x$ alın ve $f(x_n)$ dizisinin her alt dizisinin, $f(x)$'e yakınsayan bir alt dizisi olduğunu gösterin.
:::

::: exercise exr:mcont-pasting {level=2}
1. $X = A \cup B$ olsun, $A$ ve $B$ kapalı olsun ve $f \colon X \to Y$ dönüşümü hem $A$ üzerinde hem $B$ üzerinde sürekli olsun. @thm:mcont-open-preimage teoreminin (3) maddesini kullanarak $f$'nin sürekli olduğunu gösterin.
2. $A$ ve $B$ açık olduğunda da aynı sonucun geçerli olduğunu gösterin.
3. $X = \mathbb{R}$ ile bir örnek vererek, $A$ kapalı ve $B$ açık olduğunda iddianın geçersiz olduğunu gösterin.
4. $[0, 1]$ üzerinde $x \mapsto x$, $[1, 2]$ üzerinde $x \mapsto 2 - x$ olan dönüşümün sürekli olduğunu gösterin.
:::

::: exercise exr:mcont-lean {level=2 lean=true}
Mathlib'de `Continuous f`, `f`'nin sürekli olduğunu söyler ve `LipschitzWith K f`, `f`'nin `K` sabitli bir Lipschitz dönüşümü olduğunu söyler. Bir metrik uzayda $x \mapsto d(x, p)$ dönüşümünün sürekli olduğunu `Continuous.dist` ile, uzaklığın $X \times X$ üzerinde sürekli olduğunu `continuous_dist` ile Lean'de ispatlayın. Bir Lipschitz dönüşümünün sürekli olduğunu `LipschitzWith.continuous` ile gösterin. Sonra sürekliliğin $\varepsilon$ ve $\delta$ biçimini `Metric.continuous_iff` ile türetin.
:::

::: lean exr:mcont-lean
:::

::: exercise exr:mcont-closed-map {level=3}
Bir $f \colon X \to Y$ dönüşümü, $X$'in her kapalı $F$ kümesi için $f(F)$ kümesi $Y$'de kapalı ise kapalıdır.

1. Kompakt bir uzaydan bir metrik uzaya giden sürekli bir dönüşümün kapalı olduğunu gösterin.
2. Kapalı ve sürekli bir birebir örten dönüşümün homeomorfizma olduğunu gösterin. Buradan @thm:mcont-compact-bijection teoremini yeniden çıkarın.
3. @ex:mcont-circle-bijection örneğindeki $f$ dönüşümünün, $[0, 2\pi)$ içindeki $[\pi, 2\pi)$ kapalı kümesini kullanarak kapalı olmadığını gösterin.
4. $\mathbb{R}^2$ uzayından $\mathbb{R}$ uzayına giden $(x, y) \mapsto x$ izdüşümünün, $xy = 1$ hiperbolünü kullanarak kapalı olmadığını gösterin. $K$ kompakt olduğunda bu izdüşümün $\mathbb{R} \times K$ üzerindeki kısıtlamasının kapalı olduğunu gösterin.
:::

::: exercise exr:mcont-heine-cantor-lebesgue {level=3}
@thm:mcont-heine-cantor teoremini bir Lebesgue sayısıyla ispatlayın. $f \colon K \to Y$ dönüşümü $K$ kompakt uzayı üzerinde sürekli olsun ve $\varepsilon > 0$ olsun.

1. $x \in K$ için $U_x = f^{-1}(B(f(x), \varepsilon/2))$ kümelerinin $K$'nin bir açık örtüsünü oluşturduğunu gösterin.
2. $\delta$, bu örtünün bir Lebesgue sayısı olsun (@thm:cpt-lebesgue-number). $d(y, z) < \delta$ ise $d(f(y), f(z)) < \varepsilon$ olduğunu gösterin.
3. İspatın $(0, 1]$ üzerinde $f(x) = 1/x$ için neden işlemediğini açıklayın.
:::

::: exercise exr:mcont-circle-interval {level=3}
$S$, $\mathbb{R}^2$ içindeki birim çember olsun. Bu alıştırma, bir nokta çıkarma yöntemiyle, ikisi de kompakt olsa da $S$ ile $[0, 1]$ uzaylarının homeomorf olmadığını gösterir.

1. $h \colon S \to [0, 1]$ bir homeomorfizma olsun ve $p \in S$, $h(p) = \tfrac12$ olan nokta olsun. Görüntüsünde $p$ bulunmayan, $h(\gamma(0)) < \tfrac12$ ve $h(\gamma(1)) > \tfrac12$ olan sürekli bir $\gamma \colon [0, 1] \to S$ dönüşümü olduğunu gösterin. Çemberin bir yayını kullanın.
2. Ara değer teoremini (@thm:intermediate-value) $h \circ \gamma$ dönüşümüne uygulayın ve bir çelişkiye ulaşın.
3. Aynı yolla $\mathbb{R}^2$ ile $\mathbb{R}$ uzaylarının homeomorf olmadığını gösterin.
4. $[0, 1]$ ile $[0, 1)$ uzaylarının homeomorf olmadığını ve $(0, 1)$ ile $[0, 1)$ uzaylarının homeomorf olmadığını gösterin.
:::

::: exercise exr:mcont-totally-bounded-image {level=3}
1. $f \colon X \to Y$ düzgün sürekli olsun ve $A \subseteq X$ tümüyle sınırlı olsun. $f(A)$'nın tümüyle sınırlı olduğunu gösterin.
2. Sürekli bir dönüşümün tümüyle sınırlı bir kümeyi tümüyle sınırlı bir kümeye göndermesi gerekmediğini gösterin.
3. $\mathbb{R}^m$ içindeki sınırlı bir küme üzerinde düzgün sürekli bir fonksiyonun sınırlı olduğunu çıkarın.
4. $f \colon (0, 1) \to \mathbb{R}$ düzgün sürekli olsun. @thm:cmpl-extension teoremini kullanarak $f$'nin $[0, 1]$ üzerinde sürekli bir fonksiyona genişletilebildiğini gösterin.
:::

::: exercise exr:mcont-distance-compact-closed {level=3}
Bir metrik uzayın boş olmayan $A$ ve $B$ kümeleri için $d(A, B) = \inf \{ d(a, b) : a \in A, b \in B \}$ olsun.

1. $K$ ve $L$ boş olmayan kompakt kümeler olsun. $d(a, b) = d(K, L)$ olacak biçimde $a \in K$ ve $b \in L$ noktaları olduğunu gösterin.
2. $K$ kompakt, $F$ ise $\mathbb{R}^m$ içinde kapalı olsun ve ikisi de boş olmasın. $d(a, b) = d(K, F)$ olacak biçimde $a \in K$ ve $b \in F$ noktaları olduğunu gösterin. $F$'nin, $K$'ye uzaklığı en çok $d(K, F) + 1$ olan noktalarından oluşan kapalı ve sınırlı kümeyi kullanın.
3. Madde 2'nin $\ell^2$ içinde geçersiz olduğunu gösterin. $K = \{ 0 \}$ kümesini ve $(1 + 1/n) e^{(n)}$ noktalarını kullanın.
:::

::: exercise exr:mcont-tietze {level=4 source=tietze1915}
Tietze 1915'te, bir metrik uzayın kapalı bir kümesi üzerinde sürekli bir fonksiyonun bütün uzaya genişletilebildiğini, sınırlı olduğunda bunun aynı sınırlarla yapılabildiğini ispatladı. $A$, bir $X$ metrik uzayının boş olmayan kapalı bir kümesi olsun ve $f \colon A \to [-1, 1]$ sürekli olsun.

1. $c > 0$ için $u \colon A \to [-c, c]$ sürekli olsun. $|u(x) - v(x)| \le 2c/3$ eşitsizliğini her $x \in A$ için sağlayan sürekli bir $v \colon X \to [-c/3, c/3]$ dönüşümü olduğunu gösterin. $u \le -c/3$ ve $u \ge c/3$ olan kümeler için @prop:mcont-urysohn önermesini kullanın ve bunlardan birinin boş olduğu durumu da ele alın.
2. Madde 1'i önce $f$'ye, sonra hatalara tekrar tekrar uygulayın ve $|v_n| \le \tfrac13 (\tfrac23)^{n-1}$ olan, $A$ üzerinde de $|f - (v_1 + \dots + v_n)| \le (\tfrac23)^n$ koşulunu sağlayan sürekli $v_n \colon X \to \mathbb{R}$ dönüşümleri elde edin.
3. $F = \sum_n v_n$ fonksiyonunun $X$ üzerinde $[-1, 1]$ değerli sürekli bir fonksiyon olduğunu ve $A$ üzerinde $F = f$ olduğunu gösterin. Süreklilik için $F$'yi bir yuvar üzerinde bir kısmi toplamla karşılaştırın ve bir $\varepsilon/3$ akıl yürütmesi kullanın.
4. $f \colon A \to \mathbb{R}$ sürekli olsun ve sınırlı olmasın. $f$'nin $X$ üzerinde sürekli bir fonksiyona genişletilebildiğini gösterin. Madde 3'ü, $\mathbb{R}$'den $(-1, 1)$ üzerine bir homeomorfizma ile $f$'nin bileşkesine uygulayın ve genişlemeyi, $\pm 1$ değerlerini aldığı kapalı küme üzerinde düzeltin.
:::

::: exercise exr:mcont-hilbert-curve {level=4 source=hilbert1891}
Hilbert 1891'de $[0, 1]$ aralığından $Q = [0, 1]^2$ karesi üzerine sürekli bir dönüşüm verdi. $n \ge 0$ için $Q$'yu kenarı $2^{-n}$ olan $4^n$ kapalı kareye, $[0, 1]$ aralığını da $I_{n,k} = [k 4^{-n}, (k + 1) 4^{-n}]$ biçimindeki $4^n$ aralığa bölün. Hilbert kareleri $Q_{n,0}, \dots, Q_{n,4^n - 1}$ diye, ardışık numaralı iki kare bir kenarı paylaşacak ve $Q_{n,k}$, $Q_{n+1,4k}, \dots, Q_{n+1,4k+3}$ karelerinin birleşimi olacak biçimde sıralar. Böyle bir sıralamayı verilmiş kabul edin.

1. Her $n$ için $h_n \colon [0, 1] \to Q$, her $k$ için $h_n(I_{n,k}) \subseteq Q_{n,k}$ olan sürekli bir dönüşüm olsun; örneğin karelerin merkezlerinden geçen çokgen. $m \ge n$ ve her $t$ için $d_2(h_m(t), h_n(t)) \le \sqrt 2 \cdot 2^{-n}$ olduğunu gösterin.
2. $h_n$ dizisinin sürekli bir $h \colon [0, 1] \to Q$ dönüşümüne düzgün yakınsadığını ve $h(I_{n,k}) \subseteq Q_{n,k}$ olduğunu çıkarın.
3. $h$'nin örten olduğunu gösterin. @thm:mcont-compact-image teoremini kullanın ve $h([0, 1])$ kümesinin kapalı olduğunu ve her $Q_{n,k}$ karesiyle kesiştiğini gösterin.
4. $|s - t| \le 4^{-n}$ olduğunda $d_2(h(s), h(t)) \le \sqrt 5 \cdot 2^{-n}$ olduğunu gösterin. Buradan $h$'nin $\tfrac12$ üssüyle Hölder sürekli olduğunu çıkarın.
5. @thm:mcont-compact-bijection teoremini ve @exr:mcont-circle-interval alıştırmasının yöntemini kullanarak $h$'nin birebir olmadığını gösterin.
:::

::: exercise exr:mcont-modulus-compute {level=2 compute=true}
1. @alg:mcont-modulus için bir program yazın. Programı $\sqrt{x}$ üzerinde $i/1024$, $i = 0, \dots, 1024$ noktalarında, $\omega(\delta) = \sqrt{\delta}$ ile ve rastgele veride bütün çiftlerin denetimiyle karşılaştırarak sınayın.
2. $[0, 1]$ üzerinde $f(x) = x \log x$ olsun ve $f(0) = 0$ olsun. $\delta = 2^{-k}$, $k = 2, \dots, 10$ adımları için $i/4096$ noktalarındaki örneklerin modülünü hesaplayın. Onu $\delta \log(1/\delta)$ ile karşılaştırın ve $(\log \delta, \log \omega(\delta))$ noktalarına bir doğru uydurun. $f$ bir Lipschitz fonksiyonu mudur? $\tfrac12$ üssüyle Hölder sürekli midir?
3. $W(x) = \sum_{k=0}^{11} 2^{-k/2} \cos(2^k \pi x)$ olsun. Madde 2'yi $W$ için tekrarlayın ve eğimi $\tfrac12$ ile karşılaştırın.
:::
