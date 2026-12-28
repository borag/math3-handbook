---
title: Çözümler
source: content/N2-multivariable-calculus/07-extrema/solutions.md
source_hash: "00cb52c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ext-critical
1. $\nabla f = (2x + y, \ x + 2y - 3)$. İlk denklem $y = -2x$ verir ve ikinci denklem $x - 4x - 3 = 0$ olur. Böylece $x = -1$ ve $y = 2$ bulunur, ayrıca $f(-1, 2) = 1 - 2 + 4 - 6 = -3$.
2. Fonksiyon $\mathbb{R}^2$ açık kümesi üzerinde türevlenebilirdir ve gradyanı $(2, -1)$ hiçbir yerde sıfır değildir. @thm:fermat-rn gereğince yerel ekstremumu yoktur.
:::

::: answer chk:ext-quadratic
1. $D = 10 - 9 = 1 > 0$ ve $a = 2 > 0$: pozitif tanımlı.
2. $D = 4 - 4 = 0$: pozitif yarı tanımlı, tanımlı değil. Form $h^2 + 4hk + 4k^2 = (h + 2k)^2$ olur ve $(2, -1)$ noktasında 0'dır.
3. $D = -1 < 0$: belirsiz. Form $2hk$ olur, $(1, 1)$ noktasında $2$, $(1, -1)$ noktasında $-2$'dir.
:::

::: answer chk:ext-second-test
1. Hesse matrisi $\begin{bmatrix} 2 & 4 \\ 4 & 2 \end{bmatrix}$'dir ve $D = 4 - 16 = -12 < 0$. Orijin bir eyer noktasıdır.
2. $\nabla f = (4x^3, 2y)$ orijinde sıfırdır ve $H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$, dolayısıyla $D = 0$. Test sessiz kalır ama $f \ge 0 = f(\mathbf{0})$ ve eşitlik yalnızca orijinde sağlanır. Bu yüzden $f$ fonksiyonunun orada kesin bir minimumu vardır.
:::

::: answer chk:ext-saddle
1. Gradyan $(4x^3, -4y^3)$ orijinde sıfırdır. $x$ ekseninde $x \ne 0$ için $f = x^4 > 0$, $y$ ekseninde $y \ne 0$ için $f = -y^4 < 0$ olur. Bu yüzden orijin çevresindeki her yuvar, $f(\mathbf{0}) = 0$'dan hem büyük hem küçük değerler içerir.
2. Gradyan $(3x^2, 2y)$ orijinde sıfırdır. $x$ ekseninde $f = x^3$ olur ve bu fonksiyon 0'ın yakınında iki işareti de alır. Bu yüzden orijin bir eyer noktasıdır. Oradaki Hesse matrisi $\operatorname{diag}(0, 2)$'dir, çünkü $f_{xx} = 6x$, $f_{xy} = 0$ ve $f_{yy} = 2$.
:::

::: answer chk:ext-compact
1. Gradyan $(1, 1)$ hiçbir yerde sıfır değildir, bu yüzden iki ekstremum da çember üzerindedir. Orada $f = \cos\theta + \sin\theta = \sqrt2 \sin(\theta + \pi/4)$ olur. En büyük değer $(1/\sqrt2, 1/\sqrt2)$ noktasında $\sqrt2$, en küçük değer $(-1/\sqrt2, -1/\sqrt2)$ noktasında $-\sqrt2$'dir.
2. Hayır: $f(0, y) = -y^2$ ifadesi eksi sonsuza ıraksar. İkincisi için evet: $x^2 + y^2 - 10x = \lVert (x, y) - (5, 0) \rVert^2 - 25$ ve $\lVert (x, y) - (5, 0) \rVert \ge \lVert (x, y) \rVert - 5$ olur ve sağ taraf sonsuza ıraksar.
:::

::: answer chk:ext-least-squares
$E'(c) = 2\sum_{i=1}^{m} (c - y_i)$, $c = \bar y = (y_1 + \dots + y_m)/m$ için sıfırdır ve $E'' = 2m > 0$. Böylece $\bar y$ ortalaması $E$'yi en küçük yapar. Burada $A$, birlerden oluşan $m \times 1$ matristir ve $\mathbf{b} = (y_1, \dots, y_m)$. $A^{\mathsf T}A c = A^{\mathsf T}\mathbf{b}$ normal denklemi $mc = y_1 + \dots + y_m$ olarak yazılır.
:::

::: answer chk:ext-convex
1. Hesse matrisi $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ sabittir ve pozitif tanımlıdır, bu yüzden @prop:ext-convex-hessian gereğince $f$ kesin dışbükeydir. @thm:convex-critical-global gereğince $(-1, 2)$ global minimum noktasıdır ve tek minimum noktasıdır. En küçük değer $-3$'tür.
2. Burada $A = \operatorname{diag}(1, 4)$, dolayısıyla $\lambda_{\max} = 4$ olur ve yöntem ancak ve ancak $0 < t < \tfrac12$ ise her başlangıçtan yakınsar.
:::

## Alıştırmalar

::: solution exr:ext-critical-practice
1. Tek kritik nokta, @chk:ext-critical gereğince $(-1, 2)$'dir. Hesse matrisi $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ için $D = 3 > 0$ ve $f_{xx} = 2 > 0$: kesin yerel minimum, değeri $-3$.
2. $\nabla f = (3x^2 - 3y, \ 3y^2 - 3x)$. Buradan $y = x^2$ gelir, sonra $x = y^2 = x^4$ olur ve $x = 0$ ya da $x = 1$ bulunur. Kritik noktalar $(0, 0)$ ve $(1, 1)$'dir. Hesse matrisi $\begin{bmatrix} 6x & -3 \\ -3 & 6y \end{bmatrix}$'dir. $(0, 0)$ noktasında $D = -9 < 0$: eyer noktası. $(1, 1)$ noktasında $D = 36 - 9 = 27 > 0$ ve $f_{xx} = 6 > 0$: kesin yerel minimum, değeri $1 + 1 - 3 = -1$.
3. $\nabla f = (3x^2 - 12, \ 2y + 4)$, $(2, -2)$ ve $(-2, -2)$ noktalarında sıfırdır. Hesse matrisi $\operatorname{diag}(6x, 2)$'dir. $(2, -2)$ noktasında $D = 24 > 0$ ve $f_{xx} = 12 > 0$: kesin yerel minimum, değeri $8 - 24 + 4 - 8 = -20$. $(-2, -2)$ noktasında $D = -24 < 0$: eyer noktası, değeri 12.
:::

::: solution exr:ext-definiteness-practice
1. $D = 6 - 1 = 5 > 0$ ve $a = 3 > 0$: pozitif tanımlı.
2. $D = 5 - 4 = 1 > 0$ ve $a = -1 < 0$: negatif tanımlı.
3. $D = 4 - 9 = -5 < 0$: belirsiz.
4. Öncü minörler $2$, $4 - 1 = 3$ ve $2(4 - 1) - 1(2 - 1) + 1(1 - 2) = 4$'tür ve hepsi pozitiftir: pozitif tanımlı. Gerçekten de $J$ bütün elemanları 1 olan matris olmak üzere bu matris $I + J$'dir ve $I + J$'nin özdeğerleri $4, 1, 1$'dir.
:::

::: solution exr:ext-compact-practice
1. Gradyan $(2x - 2, 2y)$ diskin içindeki $(1, 0)$ noktasında sıfırdır ve orada $f = -1$. $x = 2\cos\theta$, $y = 2\sin\theta$ çemberinde $f = 4 - 4\cos\theta$ olur; bu değer $(2, 0)$ noktasında 0'dan $(-2, 0)$ noktasında 8'e kadar uzanır. Böylece minimum $(1, 0)$ noktasında $-1$, maksimum $(-2, 0)$ noktasında 8'dir.
2. Gradyan $(1, 2)$ hiçbir yerde sıfır değildir. Çemberde Cauchy-Schwarz eşitsizliği gereğince $f = (1, 2) \cdot (x, y) \le \sqrt5$ olur ve eşitlik $(1, 2)/\sqrt5$ noktasında sağlanır. Aynı şekilde $f \ge -\sqrt5$ olur ve eşitlik $-(1, 2)/\sqrt5$ noktasında sağlanır. Bunlar maksimum ve minimumdur.
:::

::: solution exr:ext-convex-practice
1. Hesse matrisi $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ pozitif tanımlıdır: kesin dışbükey.
2. Hesse matrisi $e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ pozitif yarı tanımlıdır: dışbükey. Kesin dışbükey değildir, çünkü her $x + y = s$ doğrusu üzerinde sabittir.
3. Dışbükey değil: $y$ ekseninde $-y^2$ olur ve bu dışbükey değildir.
4. Üçgen eşitsizliği gereğince, @sec:ext-convex kısmındaki gibi dışbükeydir. Kesin dışbükey değildir: $s \ge 0$ için $(s, 0)$ noktalarının ışını üzerinde $s$'ye eşittir, bu yüzden $(0, 0)$ noktasından $(2, 0)$ noktasına çizilen kiriş grafiğe $(1, 0)$ noktasında değer. Orijinde türevlenebilir değildir, bu yüzden Hesse testi orada uygulanmaz.
:::

::: solution exr:ext-descent-practice
1. $\nabla f = (2x, 6y)$. İlk adım $(1 - 0.2, \ 1 - 0.6) = (0.8, 0.4)$ verir, ikinci adım $(0.8 \cdot 0.8, \ 0.4 \cdot 0.4) = (0.64, 0.16)$ verir.
2. Koordinatlar $1 - 2t$ ve $1 - 6t$ ile çarpılır. İki çarpan da ancak ve ancak $0 < t < \tfrac13$ ise $(-1, 1)$ aralığında kalır.
3. Burada $f = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ ve $A = \operatorname{diag}(2, 6)$. En iyi adım $t = 2/(2 + 6) = \tfrac14$'tür ve çarpan $(6 - 2)/(6 + 2) = \tfrac12$'dir.
:::

::: solution exr:ext-triangle
*İç bölge.* $f_x = y(4 - 2x - y)$ ve $f_y = x(4 - x - 2y)$. $T$'nin içinde $x, y > 0$ olduğundan kritik noktalar $2x + y = 4$ ve $x + 2y = 4$ denklemlerini sağlar. Bu, $x = y = \tfrac43$ verir ve $f = \tfrac{16}{9} \cdot \tfrac43 = \tfrac{64}{27}$ olur.

*Sınır.* $x = 0$ ve $y = 0$ kenarlarında $f = 0$. $x + y = 6$ kenarında $0 \le x \le 6$ için $f = xy(-2) = -2x(6 - x)$ olur. Bu değer uçlarda 0'dır ve en küçük değerini $x = 3$ noktasında alır: $-18$.

*Karşılaştırma.* Değerler $\tfrac{64}{27}$, $0$ ve $-18$'dir. Böylece maksimum $(\tfrac43, \tfrac43)$ noktasında $\tfrac{64}{27}$, minimum $(3, 3)$ noktasında $-18$'dir.
:::

::: solution exr:ext-two-by-two-from-general
1. Özdeğerler $\det(H - \lambda I) = (a - \lambda)(c - \lambda) - b^2 = \lambda^2 - (a + c)\lambda + (ac - b^2)$ polinomunun kökleridir. Dolayısıyla çarpımları $ac - b^2$, toplamları $a + c$'dir. Spektral teorem (@thm:spectral-real) gereğince gerçektirler.
2. $D > 0$ ise $ac > b^2 \ge 0$ olur, yani $a$ ve $c$ sıfır değildir ve aynı işaretlidir. O zaman $\lambda_1 \lambda_2 = D > 0$ olduğundan özdeğerler aynı işaretlidir ve toplamları $a + c$, $a$ ile aynı işaretlidir. Yani her iki özdeğer de $a$ ile aynı işaretlidir.
3. $D > 0$ ve $a > 0$ ise iki özdeğer de pozitiftir, bu yüzden $H$ pozitif tanımlıdır ve @thm:second-derivative-test-rn kesin bir yerel minimum verir. $D > 0$ ve $a < 0$ ise ikisi de negatiftir ve kesin bir yerel maksimum elde ederiz. $D < 0$ ise $\lambda_1 \lambda_2 < 0$ olur, yani özdeğerlerin işaretleri zıttır, $H$ belirsizdir ve ekstremum yoktur.
:::

::: solution exr:ext-degenerate
1. $\nabla f = (2xy^2, 2x^2y)$ ve $H_f(\mathbf{0}) = 0$. $x^2y^2 \ge 0 = f(\mathbf{0})$ olduğundan orijin bir yerel minimumdur. Kesin değildir, çünkü iki eksen üzerinde de $f = 0$.
2. $\nabla f = (4x^3 - 8x, 4y^3)$ ve $H_f(\mathbf{0}) = \operatorname{diag}(-8, 0)$. $x$ ekseninde $0 < |x| < 2$ için $f = x^2(x^2 - 4) < 0$, $y$ ekseninde $y \ne 0$ için $f = y^4 > 0$. Eyer noktası.
3. $H_f(\mathbf{0}) = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$. Fonksiyon $\ge 0$'dır ve yalnızca $y = 0$ ve $x + y = 0$ olduğunda, yani orijinde 0'dır. Kesin yerel minimum.
4. $\nabla f = (3x^2, 3y^2)$ ve $H_f(\mathbf{0}) = 0$. $x$ ekseninde $f = x^3$ olur ve bu iki işareti de alır. Eyer noktası.
:::

::: solution exr:ext-descent-quadratic
1. $A\mathbf{x}^* = \mathbf{b}$ olduğundan $\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b} = A(\mathbf{x} - \mathbf{x}^*)$. Böylece $\mathbf{x}_{k+1} - \mathbf{x}^* = \mathbf{x}_k - \mathbf{x}^* - tA(\mathbf{x}_k - \mathbf{x}^*) = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$.
2. $\mathbf{x}_k - \mathbf{x}^*$ ifadesini $A$'nın özvektörlerinden oluşan bir ortonormal tabanda yazın. Her adımda, $\lambda$ özdeğerli bir özvektör yönündeki koordinat $1 - t\lambda$ ile çarpılır. Bütün koordinatlar, ancak ve ancak her özdeğer için $|1 - t\lambda| < 1$ ise her başlangıçtan 0'a yakınsar. $\lambda > 0$ ve $t > 0$ olduğundan $1 - t\lambda < 1$ her zaman sağlanır ve $1 - t\lambda > -1$ koşulu $t < 2/\lambda$ demektir. En güçlü koşul $t < 2/\lambda_{\max}$'dir. $t \ge 2/\lambda_{\max}$ ise, $\mathbf{q}$ bir $\lambda_{\max}$ özvektörü olmak üzere $\mathbf{x}^* + \mathbf{q}$ başlangıcında her adımda $1 - t\lambda_{\max} \le -1$ çarpanı vardır ve hata 0'a yakınsamaz.
3. Özdeğerler 2 ve 8'dir, bu yüzden yöntem $0 < t < \tfrac14$ için yakınsar. En iyi adım $t = 2/10 = \tfrac15$'tir ve çarpan $(8 - 2)/(8 + 2) = \tfrac35$'tir. Hata, $(3/5)^k \le 10^{-6}$ olduğunda, yani $k \ge 6\ln 10 / \ln(5/3) \approx 27.05$ olduğunda $10^{6}$'ya bölünmüş olur; bu da 28 adımdır.
:::

::: solution exr:ext-hessian-necessary
1. @thm:fermat-rn gereğince $\nabla f(\mathbf{a}) = \mathbf{0}$. $\mathbf{h} \in \mathbb{R}^n$ alın ve küçük $|t|$ için $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ olsun. O zaman $\varphi$ fonksiyonunun 0'da yerel minimumu vardır, $\varphi'(0) = 0$ ve @eq:hder-second-along-segment gereğince $\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$. $\varphi''(0) < 0$ ise N1'in testi (@thm:second-derivative-test) 0'da kesin bir yerel maksimum verir, yani küçük $t \ne 0$ için $\varphi(t) < \varphi(0)$ olur. Bu, minimumla çelişir. Böylece her $\mathbf{h}$ için $\mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} \ge 0$.
2. $x^2 + y^3$ için $\nabla f = (2x, 3y^2)$ orijinde sıfırdır ve $H_f(\mathbf{0}) = \operatorname{diag}(2, 0)$ pozitif yarı tanımlıdır. Ama $y < 0$ için $f(0, y) = y^3 < 0$, bu yüzden orijin bir yerel minimum değildir.
:::

::: solution exr:ext-distance-lines
1. $t(1, 1, 0)$ ile $(1, s, s)$ arasındaki uzaklığın karesi şudur:
$$ g(s, t) = (t - 1)^2 + (t - s)^2 + s^2 . $$
Buradan $g_t = 2(t - 1) + 2(t - s)$ ve $g_s = -2(t - s) + 2s$. Bunları sıfıra eşitlemek $2t - s = 1$ ve $t = 2s$ verir, yani $s = \tfrac13$ ve $t = \tfrac23$. En küçük uzaklık karesi $g = \tfrac19 + \tfrac19 + \tfrac19 = \tfrac13$, en küçük uzaklık $1/\sqrt3$'tür.
2. En yakın noktalar $P = (\tfrac23, \tfrac23, 0)$ ve $Q = (1, \tfrac13, \tfrac13)$'tür ve $Q - P = (\tfrac13, -\tfrac13, \tfrac13)$. Bu vektörün $(1, 1, 0)$ ve $(0, 1, 1)$ ile iç çarpımlarının ikisi de 0'dır. Bu bir rastlantı değildir: $g_t = -2(Q - P) \cdot (1, 1, 0)$ ve $g_s = 2(Q - P) \cdot (0, 1, 1)$ olduğundan kritik noktanın denklemleri tam olarak $Q - P$'nin iki doğruya da ortogonal olduğunu söyler.
3. $g$ fonksiyonu, $(s, t)$ değişkenlerinde sabit Hesse matrisi $\begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$ olan ikinci dereceden bir polinomdur. Bu matris pozitif tanımlıdır, bu yüzden @prop:ext-convex-hessian gereğince $g$ kesin dışbükeydir ve kritik noktası, @thm:convex-critical-global gereğince global minimumdur.
:::

::: solution exr:ext-second-test-full
1. Cauchy-Schwarz eşitsizliği ve @prop:operator-norm-bound gereğince $|\mathbf{h}^{\mathsf T} B \mathbf{h}| = |\mathbf{h} \cdot B\mathbf{h}| \le \lVert \mathbf{h} \rVert \, \lVert B\mathbf{h} \rVert \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$.
2. $f$'nin ikinci kısmi türevleri $\mathbf{a}$ noktasında süreklidir, bu yüzden $\mathbf{c} \to \mathbf{a}$ iken $H_f(\mathbf{c}) - H$ matrisinin her elemanı 0'a yakınsar, $\lVert H_f(\mathbf{c}) - H \rVert_F$ de öyle. $B(\mathbf{a}, \delta) \subseteq U$ olacak ve $\mathbf{c} \in B(\mathbf{a}, \delta)$ için $\lVert H_f(\mathbf{c}) - H \rVert_F \le \tfrac{m}{2}$ olacak biçimde $\delta > 0$ seçin. 1. madde gereğince şu olur:
$$ \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} = \mathbf{h}^{\mathsf T} H \mathbf{h} + \mathbf{h}^{\mathsf T} \big(H_f(\mathbf{c}) - H\big) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 - \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 . $$
3. $\lVert \mathbf{h} \rVert < \delta$ olsun. Yuvar dışbükeydir, bu yüzden $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ doğru parçası onun içindedir. @eq:hder-taylor-lagrange ve $\nabla f(\mathbf{a}) = \mathbf{0}$ gereğince, doğru parçasının bir $\mathbf{c}$ noktası için $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$ olur ve 2. madde bunun en az $\tfrac{m}{4} \lVert \mathbf{h} \rVert^2$ olduğunu verir.
4. $\lVert \mathbf{u} \rVert = 1$ alabiliriz. $q = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ olsun ve $B(\mathbf{a}, \delta)$ üzerinde $\lVert H_f(\mathbf{c}) - H \rVert_F \le q/2$ olacak biçimde $\delta$ seçin. $0 < |t| < \delta$ için Lagrange biçimi gereğince $\mathbf{a}$ ile $\mathbf{a} + t\mathbf{u}$ arasında öyle bir $\mathbf{c}$ noktası vardır ki
$$ f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a}) = \tfrac12 t^2 \, \mathbf{u}^{\mathsf T} H_f(\mathbf{c}) \mathbf{u} \ge \tfrac12 t^2 \big(q - \tfrac{q}{2}\big) = \tfrac14 q t^2 > 0 . $$
5. 2\. madde, $B(\mathbf{a}, \delta)$ yuvarının her $\mathbf{c}$ noktasında $H_f(\mathbf{c})$'nin pozitif tanımlı olduğunu söyler. Yuvar açık ve dışbükeydir, bu yüzden @prop:ext-convex-hessian gereğince $f$ onun üzerinde kesin dışbükeydir. O zaman @thm:convex-critical-global, $\mathbf{a}$'nın $f$'nin yuvar üzerindeki tek minimum noktası olduğunu bir kez daha gösterir.
:::

::: solution exr:ext-least-squares-line
1. $\partial E/\partial c = 2\sum (c + dt_i - y_i)$ ve $\partial E/\partial d = 2\sum t_i (c + dt_i - y_i)$. Bunları sıfıra eşitlersek şu denklemler bulunur:
$$ 4c + 6d = 9, \qquad 6c + 14d = 18 , $$
Bunun nedeni $\sum t_i = 6$, $\sum t_i^2 = 14$, $\sum y_i = 9$ ve $\sum t_i y_i = 0 + 2 + 4 + 12 = 18$ olmasıdır. Satırları $(1, t_i)$ olan $A$ matrisi için $A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$ ve $A^{\mathsf T}\mathbf{y} = (9, 18)$. Bunlar aynı denklemlerdir.
2. İlk denklemden $c = (9 - 6d)/4$. İkincisi $13.5 - 9d + 14d = 18$ olur, yani $d = 0.9$ ve $c = 0.9$. Doğru $y = 0.9 + 0.9t$'dir. $y_i - (0.9 + 0.9t_i)$ hataları $0.1$, $0.2$, $-0.7$ ve $0.4$'tür ve en küçük değer $E = 0.01 + 0.04 + 0.49 + 0.16 = 0.7$'dir.
3. $E$'nin Hesse matrisi $2A^{\mathsf T}A = \begin{bmatrix} 8 & 12 \\ 12 & 28 \end{bmatrix}$'dir ve $D = 224 - 144 = 80 > 0$, $E_{cc} = 8 > 0$. Bu yüzden nokta kesin bir yerel minimumdur. @prop:least-squares-minimum gereğince ya da $E$ dışbükey olduğu için (@thm:convex-critical-global) global minimumdur.
4. Burada $\bar t = 1.5$ ve $\bar y = 2.25$. Sonra $\sum (t_i - \bar t)(y_i - \bar y) = \sum t_i y_i - 4\bar t \bar y = 18 - 13.5 = 4.5$ ve $\sum (t_i - \bar t)^2 = 14 - 9 = 5$. @prop:regression-line formülleri $\hat d = 4.5/5 = 0.9$ ve $\hat c = 2.25 - 0.9 \cdot 1.5 = 0.9$ verir; sonuç öncekiyle aynıdır.
:::

::: solution exr:ext-one-critical-point
1. $f_x = 2x + 3y^2(1 + x)^2$ ve $f_y = 2y(1 + x)^3$. İkincisi $y = 0$ ya da $x = -1$ olduğunda sıfırdır. $y = 0$ ise $f_x = 2x = 0$ orijini verir. $x = -1$ ise $f_x = -2 \ne 0$. Yani tek kritik nokta orijindir. Orada $f_{xx} = 2 + 6y^2(1 + x) = 2$, $f_{xy} = 6y(1 + x)^2 = 0$ ve $f_{yy} = 2(1 + x)^3 = 2$. Dolayısıyla $D = 4 > 0$ ve $f_{xx} > 0$: kesin yerel minimum, değeri 0.
2. $f(-2, 3) = 4 + 9 \cdot (-1) = -5 < 0 = f(0, 0)$.
3. Bir $b > c$ için $g(b) \le g(c)$ olduğunu varsayın. $c$ kesin bir yerel minimum olduğundan, $g(s) > g(c)$ olan bir $s \in (c, b)$ vardır. $[c, b]$ üzerinde $g$ bir en büyük değer alır (@thm:extreme-value) ve bu değer en az $g(s)$'dir. Yani $g(c)$'den ve $g(b)$'den büyüktür ve $(c, b)$ içindeki bir noktada alınır. Orada $g$'nin yerel bir maksimumu vardır, dolayısıyla @thm:fermat-extremum gereğince $g' = 0$. Bu ikinci bir kritik noktadır ve çelişkidir. $b < c$ durumu aynıdır. Düzlemde bu akıl yürütme bozulur, çünkü daha küçük değerli bir noktaya tepenin çevresinden dolaşan bir yolla ulaşılabilir ve tepeyi kesmek zorunda olan tek bir aralık yoktur. Burada tüm $y$ için $f(-1, y) = 1$ olduğundan $f$ koersif değildir ve @exr:ext-mountain-pass uygulanmaz.
:::

::: solution exr:ext-strongly-convex
1. $\mathbf{h} = \mathbf{y} - \mathbf{x}$ olsun. @eq:hder-taylor-lagrange gereğince doğru parçasının bir $\mathbf{c}$ noktası için $f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$ olur ve son terim en az $\tfrac{m}{2} \lVert \mathbf{h} \rVert^2$'dir.
2. $\mathbf{x} = \mathbf{0}$ için 1. madde ve Cauchy-Schwarz eşitsizliği $f(\mathbf{y}) \ge f(\mathbf{0}) - \lVert \nabla f(\mathbf{0}) \rVert \, \lVert \mathbf{y} \rVert + \tfrac{m}{2} \lVert \mathbf{y} \rVert^2$ verir ve bu ifade sonsuza ıraksar. Yani $f$ koersiftir ve @prop:ext-coercive-min gereğince bir minimum noktası vardır. Hesse matrisi her yerde pozitif tanımlıdır, bu yüzden $f$ kesin dışbükeydir (@prop:ext-convex-hessian) ve minimum noktası @thm:convex-critical-global gereğince tektir.
3. $d = \lVert \mathbf{x} - \mathbf{x}^* \rVert$ olsun. $\nabla f = \mathbf{0}$ olan $\mathbf{x}^*$ noktasında 1. madde $f(\mathbf{x}) \ge f(\mathbf{x}^*) + \tfrac{m}{2} d^2$ verir. $\mathbf{x}$ noktasında 1. madde $f(\mathbf{x}^*) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + \tfrac{m}{2} d^2$ verir. İki eşitsizliği toplayın: $0 \ge \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + m d^2 \ge -\lVert \nabla f(\mathbf{x}) \rVert d + m d^2$. $d > 0$ için $d$'ye bölün.
4. Orijinde Hesse matrisi $\operatorname{diag}(12x^2, 12y^2)$ sıfırdır, bu yüzden her $m > 0$ ve $\mathbf{h} \ne \mathbf{0}$ için $\mathbf{h}^{\mathsf T} H_f(\mathbf{0}) \mathbf{h} = 0 < m\lVert \mathbf{h} \rVert^2$. $\mathbf{x} = (s, 0)$ noktasında $\nabla f = (4s^3, 0)$ ve $\mathbf{x}^* = \mathbf{0}$. $|s| \le 4|s|^3/m$ sınırı $0 < |s| < \sqrt{m}/2$ için sağlanmaz. Yani orijinin yakınında gradyan, minimum noktasına olan uzaklıktan çok daha küçüktür.
:::

::: solution exr:ext-mountain-pass
1. Kesin bir yerel minimum, $0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r_0$ için $f(\mathbf{x}) > f(\mathbf{p})$ olan bir $r_0 > 0$ verir; $r < \min(r_0, \lVert \mathbf{q} - \mathbf{p} \rVert)$ alın. $\boldsymbol{\gamma} \in \Gamma$ için sürekli $s \mapsto \lVert \boldsymbol{\gamma}(s) - \mathbf{p} \rVert$ fonksiyonu $s = 0$ noktasında 0'dır ve $s = 1$ noktasında $r$'den büyüktür. Ara değer teoremi gereğince bir yerde $r$'ye eşittir. $\mathbf{p}$ çevresindeki $r$ yarıçaplı $S_r$ küresi kompakttır, bu yüzden $f$ onun üzerinde bir en küçük değer $\mu$ alır ve $\mu > f(\mathbf{p})$. Böylece her yol için $\max f \circ \boldsymbol{\gamma} \ge \mu$ ve $c \ge \mu > f(\mathbf{p})$ olur. Aynı akıl yürütme $\mathbf{q}$ çevresinde $c > f(\mathbf{q})$ verir. $\mathbf{p}$ ile $\mathbf{q}$ arasındaki doğru parçası bir yoldur, bu yüzden $c$ sonludur.
2. $K$ kümesi, sürekli bir fonksiyon altında $(-\infty, c + 1]$ aralığının ters görüntüsü olarak kapalıdır (@prop:top-preimages). $f$ koersif olduğundan, $B(\mathbf{0}, R)$ dışında $f > c + 1$ olan bir $R$ vardır, yani $K$ sınırlıdır. @thm:heine-borel gereğince kompakttır. $\max f \circ \boldsymbol{\gamma} \le c + 1$ olan bir yolun bütün noktaları, $K$'nin tanımı gereğince $K$ içindedir.
3. Aksi hâlde, $|f(\mathbf{x}_k) - c| \le 1/k$ ve $\lVert \nabla f(\mathbf{x}_k) \rVert < 1/k$ olan $\mathbf{x}_k$ noktaları vardır. Bunlar $K$ içindedir, bu yüzden @thm:bolzano-weierstrass-rn gereğince bir alt dizi bir $\bar{\mathbf{x}}$ noktasına yakınsar. Süreklilik gereğince $f(\bar{\mathbf{x}}) = c$ ve $\nabla f(\bar{\mathbf{x}}) = \mathbf{0}$ olur ve bu varsayıma aykırıdır. Ayrıca $\varepsilon \le 1$ ve $c - \varepsilon > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$ alabiliriz.
4. $G$, $K$ üzerinde $\lVert \nabla f \rVert$ için bir üst sınır olsun ve $K'$, $K$'ye uzaklığı en çok 1 olan noktaların kümesi olsun. Bu küme kompakttır, bu yüzden $\nabla f$ onun üzerinde düzgün süreklidir. $\tau G \le 1$ olacak ve $\mathbf{x} \in K$, $\mathbf{z} \in K'$, $\lVert \mathbf{z} - \mathbf{x} \rVert \le \tau G$ olduğunda $\lVert \nabla f(\mathbf{z}) - \nabla f(\mathbf{x}) \rVert \le \alpha/2$ olacak biçimde $\tau > 0$ seçin. Ayrıca $\tau \alpha^2 / 16 < \varepsilon/2$ alın. Sonra $\eta = \min(\varepsilon, \tau\alpha^2/2)$ olsun ve $\max f \circ \boldsymbol{\gamma} < c + \eta$ olan bir $\boldsymbol{\gamma}$ yolu alın. Bu yol $K$ içindedir.

$\mathbf{x}$ yolun bir noktası, $\mathbf{g} = \nabla f(\mathbf{x})$ ve $\mathbf{y} = \mathbf{x} - \tau\rho(\mathbf{x})\mathbf{g}$ olsun. @prop:chain-mvt-scalar gereğince $[\mathbf{x}, \mathbf{y}]$ doğru parçasının bir $\mathbf{z}$ noktası için $f(\mathbf{y}) - f(\mathbf{x}) = -\tau\rho(\mathbf{x}) \nabla f(\mathbf{z}) \cdot \mathbf{g}$ olur. Burada $\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert^2 - \tfrac{\alpha}{2} \lVert \mathbf{g} \rVert \ge -\alpha^2/16$, yani her durumda $f(\mathbf{y}) \le f(\mathbf{x}) + \tau\alpha^2/16$. $f(\mathbf{x}) \le c - \varepsilon/2$ ise bu $f(\mathbf{y}) < c$ verir. $f(\mathbf{x}) > c - \varepsilon/2$ ise $\rho(\mathbf{x}) = 1$ ve 3. madde gereğince $\lVert \mathbf{g} \rVert \ge \alpha$ olur, dolayısıyla $\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert (\lVert \mathbf{g} \rVert - \alpha/2) \ge \alpha^2/2$. O zaman $f(\mathbf{y}) \le f(\mathbf{x}) - \tau\alpha^2/2 < c + \eta - \tau\alpha^2/2 \le c$.

$\mathbf{p}$ ve $\mathbf{q}$ uçlarında $f < c - \varepsilon$ olduğundan orada $\rho = 0$ olur ve bu uçlar sabit kalır. Yeni yol süreklidir, bu yüzden $\Gamma$ içindedir ve maksimumu $c$'den küçüktür. Bu, $c$'nin tanımıyla çelişir. Yani bir kritik noktanın değeri $c$'dir ve $c > f(\mathbf{p}), f(\mathbf{q})$ olduğundan bu nokta ne $\mathbf{p}$ ne de $\mathbf{q}$'dur.

5. $\nabla f = (4x(x^2 - 1), 2y)$, $(-1, 0)$, $(0, 0)$ ve $(1, 0)$ noktalarında sıfırdır. Fonksiyon $\ge 0$'dır ve iki minimum olan $(\pm 1, 0)$ noktalarında 0'dır. Koersiftir, çünkü $f \ge y^2$ ve $f \ge (x^2 - 1)^2$. $(-1, 0)$ noktasından $(1, 0)$ noktasına giden her yol $y$ eksenini bir $(0, y)$ noktasında keser ve orada $f = 1 + y^2 \ge 1$ olur; $x$ ekseni boyunca giden yolun maksimumu $f(0, 0) = 1$'dir. Yani $c = 1$, orijindeki değerdir. Orada $H_f = \operatorname{diag}(-4, 2)$ belirsizdir, dolayısıyla üçüncü kritik nokta bir eyer noktasıdır: dağ geçidi.
:::
