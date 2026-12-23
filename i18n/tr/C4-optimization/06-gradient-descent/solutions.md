---
title: Çözümler
source: content/C4-optimization/06-gradient-descent/solutions.md
source_hash: "9ca5bdeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gdes-descent
Gradyan $\nabla f(x, y) = (2x, 4y)$ olduğundan $\nabla f(1, 1) = (2, 4)$ ve $\langle (2, 4), (1, -1) \rangle = -2 < 0$ olur. Demek ki $d$ bir iniş yönüdür. Hesse matrisi $\operatorname{diag}(2, 4)$ olduğundan $L = 4$ bulunur. @prop:gdes-one-step gereğince $0 < t < 2/L = \frac12$ için $f$ azalır; en iyi garanti $t = 1/L = \frac14$ iken elde edilir ve azalma en az $\lVert \nabla f \rVert^2 / (2L) = 20/8 = 2.5$ olur. Gerçekten de adım $(1, 1)$ noktasından $(1, 1) - \frac14 (2, 4) = (\frac12, 0)$ noktasına gider ve $f$, $3$ değerinden $\frac14$ değerine, yani $2.75$ kadar düşer.
:::

::: answer chk:gdes-convex
Teorem $f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2k) = 2 \cdot 9 / (2k) = 9/k$ verir. Bu değer $k \ge 900$ için en çok $10^{-2}$ olur. @prop:gdes-monotone-distance gereğince $\lVert x_k - x^* \rVert$ uzaklıkları hiç büyümez, bu yüzden bütün yinelemeler merkezi $x^*$ ve yarıçapı $3$ olan kapalı yuvarın içinde kalır. Başka bir minimum noktası için de aynı akıl yürütme, yarıçap olarak o noktanın kendi uzaklığı alınarak geçerlidir.
:::

::: answer chk:gdes-strong
Hesse matrisi her noktada $\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix}$ olup özdeğerleri $2$ ve $6$'dır. Yani $\mu = 2$, $L = 6$ ve $\kappa = 3$ olur. @prop:gdes-optimal-step gereğince en iyi sabit adım $2/(\mu + L) = \frac14$ olur ve uzaklık her adımda $(\kappa - 1)/(\kappa + 1) = \frac12$ çarpanıyla küçülür. $2^{-20} < 10^{-6} < 2^{-19}$ olduğundan yirmi adım uzaklığı $10^{-6}$ çarpanıyla azaltır. @cor:gdes-iteration-count sonucunun 3. maddesi $2 \log 10^6 \approx 27.6$ sınırını, yani $28$ adımı verir; bu biraz daha fazladır.
:::

::: answer chk:gdes-least-squares
$A$ matrisinin tekil değerleri $2$ ve $\frac12$'dir; bu yüzden $L = 4$, $\mu = \frac14$ ve $\kappa = 16$ olur, bu da $\kappa(A) = 4$ değerinin karesidir. Minimum noktası $A^{-1} b = (1, 2)$'dir. $t = \frac14$ için filtre çarpanları, $k \ge 1$ iken $1 - (1 - \frac14 \cdot 4)^k = 1$ ve $1 - (1 - \frac14 \cdot \frac14)^k = 1 - (\frac{15}{16})^k$ olur. Böylece $k \ge 1$ için $x_k = \big( 1, \, 2 (1 - (\frac{15}{16})^k) \big)$ bulunur: birinci koordinat bir adımdan sonra kesindir. İkinci koordinat, $(\frac{15}{16})^k \le \frac12$ olduğunda, yani $k \ge \log 2 / \log \frac{16}{15} \approx 10.7$ olduğunda en az $1$ olur; bu da $11$ adımdan sonradır.
:::

::: answer chk:gdes-line-search
Burada $g = f'(1) = 2$ ve $\lVert g \rVert^2 = 4$ olur. $t = 1$ denemesi $f(1 - 2) = 1$ verir; bu değer $1 - \frac12 \cdot 1 \cdot 4 = -1$ değerinden büyüktür, bu yüzden deneme reddedilir. $t = \frac12$ denemesi $f(0) = 0 \le 1 - \frac12 \cdot \frac12 \cdot 4 = 0$ verir, bu yüzden deneme kabul edilir ve minimum noktası olan $x_1 = 0$ bulunur. $L = 2$ için sınır $\min(t_0, 2\beta(1 - c)/L) = \min(1, \frac14) = \frac14$ olur ve kabul edilen $\frac12$ adımı bunun üstündedir. $\frac12$ adımı aynı zamanda önermenin 1. maddesinin garanti ettiği en büyük adım olan $2(1 - c)/L$ değeridir.
:::

::: answer chk:gdes-projected
Fonksiyon $C$ üzerinde artandır, çünkü minimum noktası olan $-1$, $C$'nin dışındadır. Dolayısıyla $C$ üzerindeki minimum noktası $x^* = 0$ olur ve $f'(0) = 1 \ne 0$ bulunur. @eq:kkt-variational koşulu sağlanır: her $y \ge 0$ için $f'(0) (y - 0) \ge 0$. $x = 0$ noktasında $P_C(0 - 1) = 0$ olur, yani $f'(0) = 1$ olduğu hâlde $G_1(0) = 0$ çıkar. $x = 2$ noktasında $f'(2) = 3$ ve $P_C(2 - 3) = 0$ olur, yani $G_1(2) = 2 < 3 = f'(2)$ bulunur. İzdüşümlü adım $2$ noktasından tek adımda $x^*$ noktasına gider ve her iki durumda da $\lvert G_1(x) \rvert \le \lvert f'(x) \rvert$ olur.
:::

::: answer chk:gdes-practice
Burada $\mu = 1$ ve $L = 100$ olur. @eq:gdes-stop-bounds gereğince test, $f(x_k) - f^* \le \frac12 (10^{-3})^2 = 5 \cdot 10^{-7}$ ve $\lVert x_k - x^* \rVert \le 10^{-3}$ sonuçlarını garanti eder. Hesse matrisi $\mathrm{diag}(1, 100)$ olduğundan Jacobi ölçeklemesi $D = \mathrm{diag}(1, \frac{1}{10})$ olur ve $DAD = I$ çıkar. $x = Dz$ ile, yani $z = (x, 10y)$ ile, ölçeklenmiş fonksiyon $h(z) = \frac12 (z_1^2 + z_2^2)$ olur ve $\kappa = 1$ bulunur. $t = 1$ ile gradyan inişi her $z$ noktasını $z - z = 0$ noktasına götürür, yani minimuma tek adımda ulaşır. $x$ değişkeninde bu, @eq:gdes-scaled eşitliğidir: $x - DD^{\mathsf T} \nabla f(x) = (x - x, \, y - 100y/100) = 0$.
:::

::: answer chk:gdes-link-c1
$A = 0.1 I + 0.9 \, \mathbf{1} \mathbf{1}^{\mathsf T}$ yazın. $\mathbf{1}$ vektörü $0.1 + 0.9 \cdot 3 = 2.8$ özdeğerli bir özvektördür. $\mathbf{1}$'e ortogonal her vektör de $0.1$ özdeğerli bir özvektördür. Bütün özdeğerler pozitif olduğundan $A$ pozitif tanımlıdır. $A$'nın köşegeni $I$ olduğundan $\mathrm{diag}(A)^{-1} A = A$ olur ve özdeğerleri $2.8$, $0.1$ ve $0.1$'dir. En büyüğü $2$'nin üstünde olduğundan Jacobi yönteminin yineleme matrisi $I - A$'nın $-1.8$ özdeğeri vardır. Yineleme, hatasının $\mathbf{1}$ doğrultusunda sıfırdan farklı bir bileşeni olan her başlangıçtan ıraksar. Bu bölümün diliyle, $t = 1$ adımı $2/L = 2/2.8$ değerinden uzundur. $A$ simetrik pozitif tanımlı olduğundan @prop:itm-gauss-seidel-spd gereğince Gauss-Seidel yöntemi her başlangıç için yakınsar.
:::

## Alıştırmalar

::: solution exr:gdes-one-step
Gradyan $\nabla f = (2x, 8y)$ olup $(1, 1)$ noktasında $(2, 8)$ eder. Adım $(1 - 0.2, \, 1 - 0.8) = (0.8, 0.2)$ verir ve $f$, $5$ değerinden $0.64 + 0.16 = 0.8$ değerine düşer. Hesse matrisi $\mathrm{diag}(2, 8)$ olduğundan $L = 8$ olur. @prop:gdes-one-step sınırı $5 - 0.1 \, (1 - 0.4) \cdot 68 = 0.92$ olur ve gerçekten $0.8 \le 0.92$ sağlanır. $g = (2, 8)$ ve Hesse matrisi $H$ ile kesin doğru araması $t = g^{\mathsf T} g / g^{\mathsf T} H g = 68/520 = 17/130 \approx 0.131$ alır. Bu adım $f = 5 - 68^2/(2 \cdot 520) = 36/65 \approx 0.554$ değerine ulaşır.
:::

::: solution exr:gdes-largest-step
Gradyan $(x, 10y)$ olduğundan $x_k = (1 - t)^k x_0$ ve $y_k = (1 - 10t)^k y_0$ olur. İkisi de her başlangıç için ancak ve ancak $\lvert 1 - t \rvert < 1$ ve $\lvert 1 - 10t \rvert < 1$ ise, yani $0 < t < 0.2 = 2/L$ ise $0$'a yakınsar. $t = 0.2$ için birinci koordinat $0$'a yakınsar, ama $y_k = (-1)^k y_0$ değeri $y_0$ ile $-y_0$ arasında sıçrar ve $f(x_k) \to 5 y_0^2$ olur. $(10, 1)$ noktasından başlayınca değer, @fig:gdes-step-sizes içindeki gibi $5$'e yakınsar. $y_0 = 0$ olan bir başlangıç için yalnızca $1 - t$ çarpanı önemlidir ve yöntem her $t \in (0, 2)$ için yakınsar.
:::

::: solution exr:gdes-ls-constant
Burada şu eşitlik geçerlidir:
$$ A^{\mathsf T} A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} , $$
Bu matrisin izi $3$, determinantı $1$ olduğundan özdeğerleri $(3 \pm \sqrt5)/2 = \varphi^{\pm 2}$ olur. @prop:gdes-least-squares-constants gereğince $L = \varphi^2 \approx 2.618$, $\mu = \varphi^{-2} \approx 0.382$ ve $\kappa = \varphi^4 \approx 6.854$ bulunur. $A$'nın tekil değerleri $\varphi$ ve $\varphi^{-1}$ olduğundan $\kappa(A) = \varphi^2$ ve $\kappa = \kappa(A)^2$ olur.
:::

::: solution exr:gdes-quadratic-steps
$b = A x^*$ olduğundan gradyan $\nabla f(x) = A(x - x^*)$ olur ve $x_{k+1} - x^* = x_k - x^* - tA(x_k - x^*) = (I - tA)(x_k - x^*)$ bulunur. Tümevarım formülü verir. $x_0 - x^* = \sum_i c_i v_i$ yazın; burada $v_i$ vektörleri özvektörlerden oluşan ortonormal bir tabandır. O zaman şu eşitlik geçerlidir:
$$ x_k - x^* = \sum_{i=1}^n (1 - t\lambda_i)^k c_i v_i . $$
Bu ifade, bütün $c$ değerleri için ancak ve ancak her $i$ için $\lvert 1 - t \lambda_i \rvert < 1$ ise, yani $0 < t\lambda_i < 2$ ise $0$'a yakınsar. $0 < \lambda_i \le L$ olduğundan bu, $0 < t < 2/L$ demektir. $t > 2/L$ ise $1 - tL < -1$ olur. $x_0 - x^*$ vektörünün $L$ özdeğerine ait bir birim özvektör doğrultusunda sıfırdan farklı bir $c$ bileşeni varsa, $\lVert x_k - x^* \rVert \ge \lvert 1 - tL \rvert^k \lvert c \rvert$ normu sonsuza ıraksar.
:::

::: solution exr:gdes-optimal-step
1. $t_0 = 2/(\mu + L)$ olsun. $0 < t \le t_0$ için $t \le 1/\mu$ olur ve $1 - t\mu \ge 1 - tL$ ile $1 - t\mu \ge tL - 1$ sağlanır. Yani $q(t) = 1 - t\mu$ olur ve bu fonksiyon azalandır. $t \ge t_0$ için aynı karşılaştırmalar $q(t) = tL - 1$ verir ve bu fonksiyon artandır. Demek ki $q$, $t_0$ noktasında en küçüktür ve $q(t_0) = 1 - 2\mu/(\mu + L) = (L - \mu)/(L + \mu) = (\kappa - 1)/(\kappa + 1)$ olur.
2. @exr:gdes-quadratic-steps alıştırmasındaki gösterimle ve $q = q(t_0)$ için @prop:itm-quadratic şunu verir:
$$ f(x_k) - f^* = \frac12 \sum_i \lambda_i c_i^2 (1 - t_0 \lambda_i)^{2k} \le q^{2k} \cdot \frac12 \sum_i \lambda_i c_i^2 = q^{2k} \bigl( f(x_0) - f^* \bigr) . $$
3. $\varepsilon$ toleransı için adım sayıları yaklaşık olarak $\log(1/\varepsilon) / \bigl( -2 \log(1 - 1/\kappa) \bigr)$ ve $\log(1/\varepsilon) / \bigl( 2 \log \frac{\kappa + 1}{\kappa - 1} \bigr)$ olur. $\kappa \to \infty$ iken $-\log(1 - 1/\kappa) \sim 1/\kappa$ ve $\log \frac{\kappa + 1}{\kappa - 1} \sim 2/\kappa$ olduğundan oran $2$'ye yakınsar. $\kappa = 10$ için logaritmaların oranı $\log(11/9) / \log(10/9) \approx 1.90$ olur; bu, $52/28 \approx 1.86$ değerine yakındır.
:::

::: solution exr:gdes-exact-worst
Burada $A = \mathrm{diag}(1, \kappa)$ ve $g = \nabla f(\kappa, 1) = (\kappa, \kappa)$ olur. Kesin adım şudur:
$$ t = \frac{g^{\mathsf T} g}{g^{\mathsf T} A g} = \frac{2\kappa^2}{\kappa^2 + \kappa^3} = \frac{2}{\kappa + 1} . $$
Buradan $x_1 = \bigl( \kappa - \frac{2\kappa}{\kappa + 1}, \, 1 - \frac{2\kappa}{\kappa + 1} \bigr) = \frac{\kappa - 1}{\kappa + 1} (\kappa, -1)$ bulunur. $(x, y) \mapsto (x, -y)$ dönüşümü $f$'yi değiştirmez ve $f$, $2$. dereceden homojendir. Bu yüzden $(\kappa, -1)$ noktasından atılan adım, ilk adımın ayna görüntüsüdür ve $q = (\kappa - 1)/(\kappa + 1)$ için $x_k = q^k (\kappa, (-1)^k)$ olur. Dolayısıyla $f^* = 0$ ile $f(x_k) = q^{2k} f(x_0)$ bulunur: her adım @prop:gdes-exact-line-search sınırına ulaşır. $(1, 0)$ noktasında gradyan $(1, 0)$, adım $t = 1$ olur ve $x_1 = 0$ çıkar. $(0, 1)$ noktasında gradyan $(0, \kappa)$, adım $\kappa^2/\kappa^3 = 1/\kappa$ olur ve yine $x_1 = 0$ çıkar. Her iki durumda da gradyan, $A$'nın bir özvektörüdür.
:::

::: solution exr:gdes-box-two-steps
Gradyan $(x - 2, \, 4(y + \frac12))$, Hesse matrisi $\mathrm{diag}(1, 4)$ olduğundan $L = 4$ ve $t = \frac14$ olur. Kutuya izdüşüm her koordinatı $[0, 1]$ aralığına kırpar.

| $k$ | $x_k$ | $\nabla f(x_k)$ | $x_k - t \nabla f(x_k)$ | $f(x_k)$ |
| --- | --- | --- | --- | --- |
| $0$ | $(0, 1)$ | $(-2, 6)$ | $(0.5, -0.5)$ | $6.5$ |
| $1$ | $(0.5, 0)$ | $(-1.5, 2)$ | $(0.875, -0.5)$ | $1.625$ |
| $2$ | $(0.875, 0)$ | $(-1.125, 2)$ | $(1.15625, -0.5)$ | $1.1328$ |

Üçüncü izdüşüm $f = 1$ ile $x_3 = (1, 0)$ verir. $x^* = (1, 0)$ noktasında gradyan $(-1, 2)$ olur ve $x^* - t \nabla f(x^*) = (1.25, -0.5)$ noktası yine $(1, 0)$ noktasına izdüşer. Yani $G_t(x^*) = 0$ olur ve @exr:gdes-mapping-zero gereğince $x^*$ minimum noktasıdır. Oradaki eksi gradyan, @eq:kkt-variational koşulunun istediği gibi, iki aktif kenarda da kutunun dışını gösterir.
:::

::: solution exr:gdes-mapping-zero
1. $G_t(x) = 0$, $y = x - t \nabla f(x)$ ile $x = P_C(y)$ demektir. @thm:cvxs-projection teoreminin 2. maddesi gereğince $x \in C$ noktası, ancak ve ancak her $z \in C$ için $\langle y - x, z - x \rangle \le 0$ ise $P_C(y)$ olur. Burada $y - x = -t \nabla f(x)$ ve $t > 0$ olduğundan koşul, her $z \in C$ için $\langle \nabla f(x), z - x \rangle \ge 0$ biçimini alır. Bu, @eq:kkt-variational koşuludur. @thm:kkt-variational teoreminin 2. ve 3. maddeleri gereğince bu koşul, ancak ve ancak $x$, dışbükey $f$ fonksiyonunu $C$ üzerinde minimize ediyorsa sağlanır. Cevap $t$ değerine bağlı değildir.
2. $x \in C$ olduğundan $x = P_C(x)$ olur. Böylece $t G_t(x) = P_C(x) - P_C(x - t \nabla f(x))$ olur ve @prop:cvxs-nonexpansive gereğince $t \lVert G_t(x) \rVert \le \lVert t \nabla f(x) \rVert$ bulunur.
:::

::: solution exr:gdes-pl-nonconvex
1. $f''(x) = 2 + 6 \cos 2x$, değerlerini $[-4, 8]$ aralığında alır ve $f''(\pi/2) = -4 < 0$ olduğundan $f$ dışbükey değildir. $\lvert f'' \rvert \le 8$ olduğundan ortalama değer teoremi, $f'$ fonksiyonunun $8$-Lipschitz olduğunu gösterir. $s = 2x$ alın; o zaman $f'(x) = s + 3 \sin s$ olur. $0 < s \le \pi$ için $-3 \sin s \le 0 < s$ olur, $s > \pi$ için $\lvert 3 \sin s \rvert \le 3 < s$ olur. Yani $x > 0$ için $f'(x) > 0$, $f'$ tek fonksiyon olduğundan $x < 0$ için $f'(x) < 0$ olur. Tek kritik nokta $0$'dır ve $f \ge x^2$ olduğundan $f(0) = 0 = f^*$ olur.
2. $x \ne 0$ için $r(x) = f'(x)^2 / (2 f(x))$ olsun. Bu fonksiyon süreklidir ve madde 1 gereğince pozitiftir. $0$ yakınında $f'(x) = 8x + O(x^3)$ ve $f(x) = 4x^2 + O(x^4)$ olduğundan $r(x) \to 8$ olur. $\lvert x \rvert \to \infty$ iken $f'(x) \sim 2x$ ve $f(x) \sim x^2$ olduğundan $r(x) \to 2$ olur. $\mathbb{R} \setminus \{0\}$ üzerinde sürekli, pozitif, $0$'da ve $\pm\infty$'da pozitif limitleri olan bir fonksiyonun pozitif bir $\mu$ infimumu vardır; o zaman @eq:cvxf-pl sağlanır. İnce bir ızgarada yapılan hesap, en küçük değeri $x \approx \pm 2.20$ noktasında $r \approx 0.1755$ olarak verir; dolayısıyla $\mu = 0.175$ uygundur.
3. @thm:gdes-strong-rate ispatı yalnızca @eq:cvxf-sufficient-decrease eşitsizliğini (bu, $L$-pürüzsüzlüğü ister) ve @eq:cvxf-pl eşitsizliğini kullanır. İkisi de burada sağlanır, yani $f(x_{k+1}) - f^* \le f(x_k) - f^* - \frac{1}{16} f'(x_k)^2 \le (1 - \mu/8) \bigl( f(x_k) - f^* \bigr)$ olur. Dolayısıyla $f(x_k) \le (1 - 0.175/8)^k f(x_0) \approx 0.978^k f(x_0)$ bulunur ve $\lvert x_k \rvert \le \sqrt{f(x_k)}$ de doğrusal olarak $0$'a yakınsar. Uygulamada çalıştırma daha hızlıdır. $x_0 = 3$ noktasından ilk adımlar $f$ değerini yavaşça düşürür: $9.06$'dan $7.05$'e, $6.71$'e ve $6.39$'a. $0$ yakınında $f''(0) = 8 = L$ olduğundan $1/8$ adımı orada bir Newton adımına yakındır ve $\lvert x_{10} \rvert < 10^{-17}$ olur.
:::

::: solution exr:gdes-convex-rate-proof
$g_j = \nabla f(x_j)$ yazın. $Lt \le 1$ olduğundan @prop:gdes-one-step, $f(x_{j+1}) \le f(x_j) - t(1 - Lt/2) \lVert g_j \rVert^2 \le f(x_j) - \frac{t}{2} \lVert g_j \rVert^2$ verir. Özel olarak değerler artmaz. Dışbükeylik, yani $y = x^*$ ile @eq:cvxf-first-order, $f(x_j) \le f^* + \langle g_j, x_j - x^* \rangle$ verir. Böylece karenin açılımıyla şu elde edilir:
$$ f(x_{j+1}) \le f^* + \langle g_j, x_j - x^* \rangle - \frac{t}{2} \lVert g_j \rVert^2 = f^* + \frac{1}{2t} \bigl( \lVert x_j - x^* \rVert^2 - \lVert x_j - x^* - t g_j \rVert^2 \bigr) , $$
$x_j - t g_j = x_{j+1}$ olduğundan bu, tek adımlık eşitsizliktir. Bunu $j = 0, \dots, k-1$ üzerinden toplayın. Sağ taraf teleskopik olarak sadeleşir:
$$ \sum_{j=1}^{k} \bigl( f(x_j) - f^* \bigr) \le \frac{1}{2t} \bigl( \lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2 \bigr) \le \frac{\lVert x_0 - x^* \rVert^2}{2t} . $$
Değerler artmadığından sol taraf en az $k \bigl( f(x_k) - f^* \bigr)$ olur. $t = 1/L$ ile bu, @thm:gdes-convex-rate teoremidir.
:::

::: solution exr:gdes-strong-rate-proof
$t = 2/(\mu + L)$, $x^+ = x - t \nabla f(x)$ ve $g = \nabla f(x) - \nabla f(x^*) = \nabla f(x)$ olsun. O zaman şu eşitlik geçerlidir:
$$ \lVert x^+ - x^* \rVert^2 = \lVert x - x^* \rVert^2 - 2t \langle g, x - x^* \rangle + t^2 \lVert g \rVert^2 . $$
Verilen eşitsizlik $y = x^*$ ile orta terimi sınırlar ve şu elde edilir:
$$ \lVert x^+ - x^* \rVert^2 \le \Bigl( 1 - \frac{2t\mu L}{\mu + L} \Bigr) \lVert x - x^* \rVert^2 + t \Bigl( t - \frac{2}{\mu + L} \Bigr) \lVert g \rVert^2 . $$
Bizim $t$ değerimiz için son terim $0$'dır ve $1 - 4\mu L/(\mu + L)^2 = \bigl( (L - \mu)/(L + \mu) \bigr)^2$ olur. Böylece $\lVert x^+ - x^* \rVert \le \frac{\kappa - 1}{\kappa + 1} \lVert x - x^* \rVert$ olur ve tümevarım iddiayı verir. Yalnızca birinci türevler kullanıldı.
:::

::: solution exr:gdes-backtracking-proof
$g_j = \nabla f(x_j)$ yazın. @thm:gdes-backtracking gereğince kabul edilen her adımda $t_j \ge t_{\min}$ olur ve $c = \frac12$ ile Armijo koşulu $f(x_{j+1}) \le f(x_j) - \frac{t_j}{2} \lVert g_j \rVert^2$ verir. Yani değerler artmaz. @exr:gdes-convex-rate-proof alıştırmasındaki gibi dışbükeylik şunu verir:
$$ f(x_{j+1}) - f^* \le \frac{1}{2 t_j} D_j , \qquad D_j = \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 . $$
Bu adım $t_j \le 1/L$ koşulunu değil, Armijo koşulunu kullanır. Sol taraf en az $0$ olduğundan $D_j \ge 0$ olur. O zaman $t_j \ge t_{\min}$ olduğundan $\frac{1}{2t_j} D_j \le \frac{1}{2 t_{\min}} D_j$ bulunur. Artık $D_j$ önündeki çarpan bütün $j$ değerleri için aynıdır ve $D_j$ toplamı teleskopik olarak $\lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2$ olur. Önceki gibi $k \bigl( f(x_k) - f^* \bigr) \le \lVert x_0 - x^* \rVert^2 / (2 t_{\min})$ elde edilir.
:::

::: solution exr:gdes-projected-rate-proof
1. $g = \nabla f(x)$ ve $y = x - tg$ yazın; o zaman $x^+ = P_C(y) = x - tG$ olur. Üç eşitsizlik geçerlidir. @eq:cvxf-descent iniş lemması $f(x^+) \le f(x) + \langle g, x^+ - x \rangle + \frac{L}{2} \lVert x^+ - x \rVert^2$ verir. @eq:cvxf-strong-lower kuvvetli dışbükeylik eşitsizliği $f(x) \le f(z) + \langle g, x - z \rangle - \frac{\mu}{2} \lVert x - z \rVert^2$ verir. @thm:cvxs-projection teoreminin 2. maddesi $\langle y - x^+, z - x^+ \rangle \le 0$ verir. $y - x^+ = t(G - g)$ olduğundan sonuncusu $\langle g, x^+ - z \rangle \le \langle G, x^+ - z \rangle$ der. İlk ikisini toplayın:
$$ f(x^+) \le f(z) + \langle g, x^+ - z \rangle + \frac{L}{2} \lVert x^+ - x \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 \le f(z) + \langle G, x^+ - z \rangle + \frac{L t^2}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x - z \rVert^2 . $$
Şimdi $\langle G, x^+ - z \rangle = \langle G, x - z \rangle - t \lVert G \rVert^2$ ve $L t^2 / 2 = t/2$ olur; bu, iddiayı verir. $\mu = 0$ için bu, @prop:gdes-gradient-mapping önermesidir.
2. $x = x_k$ ve $z = x^*$ alın. $f(x_{k+1}) \ge f^*$ olduğundan şu elde edilir:
$$ 0 \le \langle G, x_k - x^* \rangle - \frac{t}{2} \lVert G \rVert^2 - \frac{\mu}{2} \lVert x_k - x^* \rVert^2 = \frac{1}{2t} \bigl( \lVert x_k - x^* \rVert^2 - \lVert x_{k+1} - x^* \rVert^2 \bigr) - \frac{\mu}{2} \lVert x_k - x^* \rVert^2 , $$
Bu, @exr:gdes-convex-rate-proof alıştırmasındaki açılımın aynısıyla elde edilir. $2t$ ile çarpın: $\lVert x_{k+1} - x^* \rVert^2 \le (1 - \mu t) \lVert x_k - x^* \rVert^2 = (1 - \mu/L) \lVert x_k - x^* \rVert^2$.
:::

::: solution exr:gdes-cauchy
1. Doğrusal kısım $u - \theta \lVert \nabla u \rVert^2$, $\theta = u / \lVert \nabla u \rVert^2$ için sıfırdır. $\nabla u = 0$ olan bir noktada formül sıfıra bölünür ve yöntem durur. Böyle bir noktada $u > 0$ olabilir; bu nokta o zaman $u$'nun hiçbir denklemi çözmeyen bir kritik noktasıdır. $\mathbb{R}$ üzerinde $F(x) = x^2 + 1$ için $u = (x^2 + 1)^2$ fonksiyonunda $u'(0) = 0$ ve $u(0) = 1$ olur. Bir kareler toplamı üzerinde gradyan inişi, $u$'nun çözüm olmayan bir yerel minimumunda durabilir.
2. Burada $u = (x^2 - 2)^2$ ve $u' = 4x(x^2 - 2)$ olduğundan $\theta u' = u/u' = (x^2 - 2)/(4x)$ olur. Adım $x - (x^2 - 2)/(4x)$ olur; $x^2 - 2 = 0$ için Newton yöntemi ise $x - (x^2 - 2)/(2x)$ alır. Dönüşüm $g(x) = 3x/4 + 1/(2x)$ olur ve şu eşitlik geçerlidir:
$$ g(x) - \sqrt2 = \frac{(x - \sqrt2)(3x - \sqrt2)}{4x} . $$
$x > 0$ için ortalamalar eşitsizliğiyle $g(x) \ge 2\sqrt{3/8} = \sqrt{3/2}$ olur. Yani $k \ge 1$ için $x_k \ge \sqrt{3/2}$ olur. Böyle $x$ için $(3x - \sqrt2)/(4x) = \frac34 - \sqrt2/(4x)$ oranı $(0.46, 0.75)$ aralığındadır. Böylece $\lvert x_{k+1} - \sqrt2 \rvert \le 0.75 \lvert x_k - \sqrt2 \rvert$ olur, yinelemeler $\sqrt2$'ye yakınsar ve oran $\frac34 - \frac14 = \frac12$ değerine yakınsar.
3. $\nabla u = 2M^{\mathsf T}(Mx - c)$ ve $\nabla^2 u = 2 M^{\mathsf T} M$ olur. Böylece @prop:gdes-least-squares-constants önermesindeki gibi $L = 2\sigma_{\max}(M)^2$, $\mu = 2\sigma_{\min}(M)^2$ ve $\kappa = \kappa(M)^2$ olur. Kesin doğru araması $u$'yu, aynı ışın üzerindeki $1/L$ adımının azalttığı kadar ya da daha fazla azaltır. Bu yüzden @thm:gdes-strong-rate sınırı geçerlidir: $u^* = 0$ olduğundan $u(x_k) \le (1 - 1/\kappa(M)^2)^k u(x_0)$ olur. $M$ kötü koşullu olduğunda, $\kappa(M)$'nin karesi yüzünden yöntem yavaştır.
:::

::: solution exr:gdes-armijo-rule
1. $t \le 1/L$ için @prop:gdes-one-step şunu verir: $f(x_k - t g_k) \le f(x_k) - t(1 - Lt/2) \lVert g_k \rVert^2 \le f(x_k) - \frac{t}{2} \lVert g_k \rVert^2$; yani koşul sağlanır. Denemeler adımı yarıya böler. Bu yüzden kabul edilen ilk adım ya $t_0$'dır ya da başarısız olmuş bir adımın yarısından büyüktür; başarısız olan bir adım ise $1/L$'den büyüktür. Yani $t_k \ge \min(t_0, 1/(2L))$ olur. $t_0$'ı $1/L$'nin altına indirmek için sonlu sayıda yarılama yeter.
2. $t_{\min} = \min(t_0, 1/(2L))$ ile koşul $f(x_{k+1}) \le f(x_k) - \frac{t_{\min}}{2} \lVert g_k \rVert^2$ verir. $k = 0, \dots, N - 1$ üzerinden toplayın: $\frac{t_{\min}}{2} \sum_{k<N} \lVert g_k \rVert^2 \le f(x_0) - f(x_N) \le f(x_0) - \inf f$. Böylece seri yakınsar ve $g_k \to 0$ olur. $x_{k_j} \to \bar x$ ise, $\nabla f$ sürekli olduğundan $\nabla f(\bar x) = \lim_j g_{k_j} = 0$ olur.
3. Değerler artmadığından bütün $x_k$ noktaları sınırlı $\{ f \le f(x_0) \}$ kümesinde kalır. Her alt dizinin yakınsayan bir alt dizisi vardır ve madde 2 gereğince onun limiti bir kritik noktadır. Dışbükey bir $f$ için kritik nokta bir minimum noktasıdır, yani limit $x^*$ olur. Yakınsak alt dizilerinin hepsinin limiti $x^*$ olan sınırlı bir dizi, $x^*$'a yakınsar.
:::

::: solution exr:gdes-step-counts
$(1, 1)$ noktasından $f(x_0) - f^* = (1 + \kappa)/2$ olur. $1/L$ adımıyla ilk adım $y$'yi yok eder ve $f(x_k) = \frac12 (1 - 1/\kappa)^{2k}$ olur. $2/(\mu + L)$ adımıyla iki koordinat da $q = (\kappa - 1)/(\kappa + 1)$ için $\pm q$ ile çarpılır ve $f(x_k) = q^{2k} (1 + \kappa)/2$ olur. $f < 10^{-6}$ için adım sayıları ve doğal logaritmayla $\kappa \log \bigl( (f(x_0) - f^*)/\varepsilon \bigr)$ sınırı:

| $\kappa$ | $1/L$ adımı | $2/(\mu + L)$ adımı | sınır |
| --- | --- | --- | --- |
| $10$ | $63$ | $39$ | $156$ |
| $100$ | $653$ | $444$ | $1774$ |
| $1000$ | $6558$ | $5008$ | $20\,032$ |

$653$ sayısı `TestFixedKappa100` testindeki sayıdır. Sınır, $f$ için her kuvvetli dışbükey $L$-pürüzsüz fonksiyonda geçerli olan $1 - 1/\kappa$ çarpanını kullanır. Kuadratik bir fonksiyonda $1/L$ adımı $(1 - 1/\kappa)^2$ çarpanını verir; bu yüzden yaklaşık yarı kadar adım ister ve $f(x_0)$ değerinin $\kappa/2$ kısmını bir kerede yok eder. $2/(\mu + L)$ adımı $q^2 \approx 1 - 4/\kappa$ çarpanını verir, yani sınırın hızının dört katını, ama $f(x_0)$ değerinin tamamından başlar.
:::

::: solution exr:gdes-hilbert
$H$ matrisinin en büyük ve en küçük tekil değerleri $1.7519$ ve $1.09 \cdot 10^{-13}$'tür. Gürültünün göreli büyüklüğü $\lVert e \rVert / \lVert H \bar x \rVert = 0.01$ olur. @eq:gdes-filter filtre çarpanlarıyla $\lVert x_k - \bar x \rVert$ hatası şöyledir:
$$ \begin{gathered} \sqrt{10} \approx 3.16 \ (k = 0) , \quad 1.23 \ (10) , \quad 0.542 \ (100) , \quad 0.339 \ (1000) , \\ 0.321 \ (10^4) , \quad 1.16 \ (10^5) , \quad 4.77 \ (10^6) . \end{gathered} $$
En küçük hata $k = 2949$ için $0.191$'dir; `TestSemiconvergence` aynı sayıları kontrol eder. $\sigma_i$ değerinin filtre çarpanı, $k \sigma_i^2 / L \gg 1$ olduğunda $1$'e yakındır, ondan önce $k \sigma_i^2 / L$'ye yakındır. $k$ büyüdükçe yineleme önce $\bar x$ vektörünün büyük tekil değerler doğrultusundaki bileşenlerine uyar. Sonra gürültünün $\sigma_i$ ile bölündüğü küçük tekil değerlere ulaşır. $k \to \infty$ limiti, hatası yaklaşık $2.9 \cdot 10^{11}$ olan en küçük kareler çözümü $H^{-1} b$'dir. $k = 3000$ civarında durmak bir düzenlileştirmedir ve parametresi adım sayısıdır.
:::

::: solution exr:gdes-lean-step
$L > 0$ olduğundan sıfırdan farklı olan paydaları temizleyin, sonra polinomları karşılaştırın.

```lean
import Mathlib

theorem descent_step (f g L : ℝ) (hL : 0 < L) :
    f - g * (g / L) + L / 2 * (g / L) ^ 2 = f - g ^ 2 / (2 * L) := by
  field_simp
  ring
```
:::
