---
title: "Alıştırmalar"
source: content/N7-functional-analysis/04-hahn-banach/exercises.md
source_hash: "be2e7883"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hahn-extensions-r3 {level=1}
$\mathbb{R}^3$ içinde $M$, $(1, 1, 0)$ noktasından geçen doğru ve $f(t, t, 0) = t$ olsun. Önce $\lVert \cdot \rVert_1$, sonra $\lVert \cdot \rVert_2$ için $\lVert f \rVert$ değerini ve $f$'nin $\mathbb{R}^3$'e aynı normlu bütün genişlemelerini bulun. $\lVert \cdot \rVert_1$ için, $x_0 = (0, 0, 1)$ ile @prop:hahn-one-step önermesindeki aralığı bulun ve karşılaştırın.
:::

::: exercise exr:hahn-gauge-square {level=1}
$[-1, 1]^2$ karesinin Minkowski fonksiyonelinin $\lVert \cdot \rVert_\infty$ olduğunu gösterin. Sonra $[-1, 2] \times [-3, 1]$ kutusunun Minkowski fonksiyonelini ve $(4, 0)$, $(-1, -1)$ ve $(1, 2)$ noktalarındaki değerlerini bulun. Bu bir yarı norm mudur?
:::

::: exercise exr:hahn-banach-limit-alternating {level=1}
$L$ bir Banach limiti olsun. $x = (1, 0, 1, 0, \ldots)$ için $L(x) = \frac12$ ve $y_k = (-1)^k$ için $L(y) = 0$ olduğunu gösterin. Yalnızca @def:hahn-banach-limit tanımındaki üç özelliği kullanın.
:::

::: exercise exr:hahn-sublinear-check {level=1}
$\ell^\infty$ üzerindeki şu dönüşümlerden hangileri alt doğrusaldır? Her biri için bir ispat ya da karşı örnek verin.

1. $p(x) = \sup_k x_k$.
2. $p(x) = \inf_k x_k$.
3. $p(x) = \limsup_k |x_k| + x_1$.
4. $p(x) = |x_1| - |x_2|$.
5. $p(x) = \sum_k 2^{-k} |x_k|$.
:::

::: exercise exr:hahn-complex-real {level=2}
1. $\mathbb{C}$'yi karmaşık bir vektör uzayı olarak düşünün ve $f(z) = (2 + i) z$ olsun. $u = \operatorname{Re} f$'yi, $z = x + i y$ olmak üzere $(x, y)$'nin gerçek bir fonksiyoneli olarak yazın ve $f(z) = u(z) - i u(i z)$ olduğunu kontrol edin.
2. $X$ karmaşık bir normlu uzay ve $f$, $X$ üzerinde sınırlı karmaşık bir doğrusal fonksiyonel olsun. $\lVert f \rVert = \lVert \operatorname{Re} f \rVert$ olduğunu gösterin. Bunu 1. madde için, $|z|$ normuyla kontrol edin.
3. @thm:hahn-norming teoremini karmaşık normlu uzaylar için ifade edin ve ispatlayın.
:::

::: exercise exr:hahn-dual-separable-apps {level=2}
1. $(\ell^\infty)^*$'ın ayrılabilir olmadığını gösterin.
2. $t \in [0, 1]$ için $C[0, 1]$ üzerinde $\delta_t(u) = u(t)$ olsun. $s \ne t$ için $\lVert \delta_s - \delta_t \rVert = 2$ olduğunu gösterin ve buradan, $C[0, 1]$ ayrılabilir iken $C[0, 1]^*$'ın ayrılabilir olmadığını çıkarın.
3. $\ell^1$'den ikinci dualine kanonik gömmenin örten olmadığını gösterin.
:::

::: exercise exr:hahn-distance-plane {level=2}
1. $X$ bir normlu uzay ve $f \in X^*$, $f \ne 0$ olsun. Her $x_0 \in X$ için $\operatorname{dist}(x_0, \ker f) = |f(x_0)|/\lVert f \rVert$ olduğunu gösterin. @prop:hahn-distance önermesini ve $\ker f$'nin sıfırlayanını kullanın.
2. $\mathbb{R}^2$ içinde $f(x, y) = x + 2 y$ ve $x_0 = (3, 1)$ olsun. $x_0$'ın $x + 2 y = 0$ doğrusuna uzaklığını $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ için bulun.
3. Üç normun her biri için, doğru üzerinde $x_0$'a en yakın bir nokta bulun.
:::

::: exercise exr:hahn-banach-limit-periodic {level=2}
1. $x = (0, 1, 2, 0, 1, 2, \ldots)$ olsun. Her $L$ Banach limiti için $L(x) = 1$ olduğunu gösterin.
2. $x$, $n$ periyoduyla periyodik olsun, yani her $k$ için $x_{k+n} = x_k$ olsun. Her Banach limitinin $(x_1 + \dots + x_n)/n$ ortalamasını verdiğini gösterin.
3. $L$ bir Banach limiti olsun. $L(x y) = L(x) L(y)$ eşitliğinin bazı $x, y \in \ell^\infty$ için bozulduğunu, dolayısıyla $L$'nin çarpımsal olmadığını gösterin.
:::

::: exercise exr:hahn-unique-strictly-convex {level=2}
1. $X$, $X^*$ duali kesin dışbükey olan (@def:bsp-uniformly-convex) bir normlu uzay olsun. $X$'in bir alt uzayı üzerindeki her sınırlı fonksiyonelin $X$'e aynı normlu tek bir genişlemesi olduğunu gösterin.
2. $1 < p < \infty$ için $\ell^p$'de genişlemenin tek olduğunu çıkarın. @prop:bsp-clarkson önermesini kullanın.
3. $\ell^1$ içinde $M$, $e_1$'den geçen doğru ve $f(t e_1) = t$ olsun. $f$'nin aynı normlu bütün genişlemelerini bulun.
:::

::: exercise exr:hahn-projection-norm {level=2}
1. $x_0 \ne 0$, bir $X$ normlu uzayının vektörü olsun. $X$'ten $\mathbb{R} x_0$ doğrusu üzerine, $\lVert P \rVert = 1$ olan bir $P$ izdüşümü olduğunu gösterin.
2. Maksimum normlu $C[0, 1]$ içinde $x_0(t) = t$ olsun. $\mathbb{R} x_0$ üzerine normu $1$ olan bir izdüşüm bulun.
3. $P u = 2 \big( \int_0^1 u \big) x_0$'ın da $\mathbb{R} x_0$ üzerine bir izdüşüm olduğunu gösterin ve normunu bulun.
:::

::: exercise exr:hahn-compute {level=2 compute=true}
@alg:hahn-gauge, @alg:hahn-one-step ve @alg:hahn-separate algoritmalarının paketini kullanın.

1. Köşeleri $(2, 0)$, $(1, 2)$, $(-1, 1)$, $(-1, -1)$ ve $(1, -2)$ olan beşgenin ölçerini $(3, 3)$, $(-2, 0)$, $(1, 1)$ ve $(0, -3)$ noktalarında hesaplayın. Bir değeri elle kontrol edin.
2. $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^3$ içinde, $(1, 1, 0)$ noktasından geçen doğru üzerinde $f(t, t, 0) = t$ olsun. $x_0 = (0, 0, 1)$ ve $x_0 = (1, 0, 0)$ için bir adımın aralığını hesaplayın ve $f$'nin aynı normlu bütün genişlemelerini bulun.
3. $P = \{ (0, 0), (3, 0), (0, 3), (2, 2) \}$ ve $Q = \{ (4, 3), (5, 1), (6, 4), (3, 5) \}$ olsun. İki dışbükey örtüyü kesin olarak ayıran bir doğruyu ve örtüler arasındaki uzaklığı bulun. Sonra $(2, 1)$ noktasını $Q$'ya ekleyin ve programın yanıtını açıklayın.
:::

::: exercise exr:hahn-lean {level=2 lean=true}
Lean'de Mathlib ile `E` gerçek bir normlu uzay olsun. `x ≠ 0` olan her `x : E` için, @thm:hahn-norming teoremindeki gibi, `‖g‖ = 1` ve `g x = ‖x‖` olan bir `g : StrongDual ℝ E` fonksiyoneli olduğunu ispatlayın. Sonra, @cor:hahn-separates-points sonucundaki gibi, iki farklı `x ≠ y` noktası için `g x ≠ g y` olan bir `g` fonksiyoneli olduğunu ispatlayın.
:::

::: lean exr:hahn-lean
:::

::: exercise exr:hahn-minimal-sublinear {level=3}
Bu alıştırma, @thm:hahn-dominated teoreminin, Zorn lemmasının alt doğrusal fonksiyonellere uygulandığı ikinci bir ispatını verir. $p$, $M$ ve $f$ teoremdeki gibi olsun.

1. $p'(x) = \inf_{m \in M} \big( p(x - m) + f(m) \big)$ olsun. $p'$'nün, $p' \le p$ ve $M$ üzerinde $p' = f$ olan gerçek değerli alt doğrusal bir fonksiyonel olduğunu gösterin. $F \le p'$ olan her doğrusal $F$'nin $f$'yi genişlettiğini gösterin.
2. $q \le p'$ olan alt doğrusal $q$ fonksiyonellerinin, her noktada $q_1 \le q_2$ ile sıralandığında, bir minimal elemanı olduğunu gösterin. Bir zincirin noktasal infimumu bir alt sınırdır.
3. $q$ minimal, $x_0 \in X$ ve $q_1(y) = \inf_{t \ge 0} \big( q(y + t x_0) - t q(x_0) \big)$ olsun. $q_1$'in alt doğrusal ve $q_1 \le q$ olduğunu gösterin. $q(x_0) + q(-x_0) = 0$ olduğunu çıkarın.
4. $q$'nun doğrusal olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:hahn-hilbert-strict {level=3}
$H$ bir Hilbert uzayı, $A$ boş olmayan kapalı ve dışbükey bir alt küme, $B$ boş olmayan kompakt ve dışbükey bir alt küme ve $A \cap B = \emptyset$ olsun.

1. $K = B - A$'nın kapalı ve dışbükey olduğunu ve $0 \notin K$ olduğunu gösterin.
2. $z$, $K$'nin $0$'a en yakın noktası olsun (@thm:bsp-nearest-point). Her $k \in K$ için $\langle z, k \rangle \ge \lVert z \rVert^2$ olduğunu gösterin.
3. Buradan, $f = \langle z, \cdot \rangle$ ile, Hahn-Banach teoremi olmadan, $H$ içinde @thm:hahn-separation-strict teoremini çıkarın ve $\inf_B f - \sup_A f = \lVert z \rVert^2$ olduğunu gösterin.
:::

::: exercise exr:hahn-ellinfty-annihilator {level=3}
Bu alıştırma, @cor:hahn-ellinfty-dual sonucunun ikinci bir ispatını verir ve $\ell^\infty$'un bütün dualini betimler.

1. $c_0$ üzerinde $g = 0$, $g(\mathbf{1}) = 1$ ve $\lVert g \rVert = 1$ olan bir $g \in (\ell^\infty)^*$ olduğunu gösterin.
2. $g$'nin, $b \in \ell^1$ olmak üzere $\varphi_b$ biçiminde olmadığını gösterin.
3. $f \in (\ell^\infty)^*$ ve $b_k = f(e_k)$ olsun. $b \in \ell^1$, $\lVert b \rVert_1 \le \lVert f \rVert$ ve $f - \varphi_b \in c_0^0$ olduğunu gösterin. Demek ki her $f$, $b \in \ell^1$ ve $h \in c_0^0$ olmak üzere tek bir biçimde $\varphi_b + h$'dir.
:::

::: exercise exr:hahn-separable-dominated {level=3}
$X$ ayrılabilir bir normlu uzay ve $p$, $X$ üzerinde, bir $C$ sabiti ve her $x$ için $p(x) \le C \lVert x \rVert$ olan alt doğrusal bir fonksiyonel olsun.

1. $|p(x) - p(y)| \le C \lVert x - y \rVert$ olduğunu gösterin.
2. $M$ bir alt uzay ve $f$, $M$ üzerinde $f \le p$ olan doğrusal bir fonksiyonel olsun. $f$'nin $X$'e doğrusal bir $F \le p$ genişlemesi olduğunu Zorn lemması olmadan ispatlayın.
3. $c_0$ üzerinde $p(x) = \sup_k x_k$ olsun. $F \le p$ olan bütün $F \in c_0^*$ fonksiyonellerini bulun.
:::

::: exercise exr:hahn-moments-1927 {level=4 source=hahn1927}
Hahn'ın 1927 tarihli makalesi, bir fonksiyonel için bir doğrusal denklem sisteminin ne zaman, normu üzerinde verilen bir sınırla bir çözümü olduğunu sordu [@hahn1927]. $X$ bir normlu uzay, $x_1, \dots, x_n \in X$, $c_1, \dots, c_n$ gerçek sayılar ve $K \ge 0$ olsun.

1. Bir $f \in X^*$ için, her $i$'de $f(x_i) = c_i$ ve $\lVert f \rVert \le K$ olduğunu varsayın. Bütün gerçek $a_1, \dots, a_n$ için $\big| \sum_i a_i c_i \big| \le K \big\lVert \sum_i a_i x_i \big\rVert$ olduğunu gösterin.
2. Karşıtını ispatlayın.
3. Maksimum normlu $C[0, 1]$ üzerinde, $\lVert f \rVert \le 1$ olan bir $f$'nin $f(1) = 1$ ve $f(t) = c$ sağladığı bütün $c$'leri bulun.
4. $\lVert f \rVert \le 1$ olan hiçbir $f \in C[0, 1]^*$ için $f(1) = 1$, $f(t) = \frac12$ ve $f(t^2) = 0$ olmadığını gösterin.
:::

::: exercise exr:hahn-invariant-mean-1923 {level=4 source=banach1923}
Banach, doğrunun bütün sınırlı alt kümeleri üzerinde, öteleme altında değişmez olan ve her aralığa uzunluğunu veren sonlu toplamsal bir ölçü kurdu [@banach1923]. Bu alıştırma, daha sonraki ve daha kısa bir yol olan Hahn-Banach teoremiyle, çember üzerinde böyle bir ölçü kurar. $X$, $f(x + 1) = f(x)$ olan sınırlı $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonlarının sup normlu uzayı olsun. Gerçek bir $a$ için $(\tau_a f)(x) = f(x + a)$ olsun. $f \in X$ için şunu tanımlayın:
$$ p(f) = \inf \sup_x \frac1n \sum_{i=1}^n f(x + a_i) , $$
burada infimum, bütün $n \ge 1$ ve bütün gerçek $a_1, \dots, a_n$ üzerinden alınır.

1. $p$'nin alt doğrusal ve $p(f) \le \sup f$ olduğunu gösterin. Alt toplamsallık için $n m$ tane $a_i + b_j$ sayısını kullanın.
2. Her $f \in X$ ve her $a$ için $p(f - \tau_a f) \le 0$ olduğunu gösterin. $a_i = i a$ kullanın.
3. $X$ üzerinde, bütün $f$ ve $a$ için $\inf f \le L(f) \le \sup f$ ve $L(\tau_a f) = L(f)$ olan doğrusal bir $L$ olduğunu çıkarın.
4. Her $A \subseteq [0, 1)$ kümesi için $\mu(A) = L(1_A)$ olsun; burada $1_A$, $1$ periyoduyla genişletilmiştir. $\mu$'nün sonlu toplamsal ve çemberin dönmeleri altında değişmez olduğunu ve $0 \le r \le n$ tam sayıları için $\mu([0, r/n)) = r/n$ olduğunu gösterin.
:::
