---
title: Çözümler
source: content/C4-optimization/08-newton-quasi-newton/solutions.md
source_hash: "4ca84fd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qnwt-newton
Burada $\nabla f(x, y) = (4x^3, 2y)$ ve $\nabla^2 f(x, y) = \operatorname{diag}(12x^2, 2)$. $(1, 1)$ noktasında gradyan $(4, 2)$, Hesse matrisi $\operatorname{diag}(12, 2)$ olur. Bu yüzden Newton adımı $p = (-\frac{4}{12}, -\frac22) = (-\frac13, -1)$ ve $x_1 = (\frac23, 0)$ bulunur. $x \ne 0$ olmak üzere $(x, 0)$ noktasında birinci koordinattaki adım $-4x^3 / (12x^2) = -\frac{x}{3}$ olur ve ikinci koordinat $0$ kalır. Böylece $x_{k+1} = \frac23 x_k$ ve $k \ge 1$ için $x_k = ((\frac23)^k, 0)$ olur. $\lVert x_k - 0 \rVert = (\frac23)^k$ hatası her adımda sabit $\frac23$ çarpanıyla küçülür: yakınsama karesel değil, doğrusaldır. Hesse matrisi her yuvarda Lipschitz'tir, yani bu varsayım sağlanır. Sağlanmayan varsayım, $\mu > 0$ için $\nabla^2 f(x^*) \succeq \mu I$ koşuludur: burada $\nabla^2 f(0) = \operatorname{diag}(0, 2)$ tekildir. Birinci koordinatta model, eğriliği minimum noktasında sıfır olan $x^4$ fonksiyonuna uydurulmuştur ve her adım yolun yalnızca üçte birini gider.
:::

::: answer chk:qnwt-damped
Burada $f'(x) = 1 - \frac1x$ ve $f''(x) = \frac{1}{x^2}$. $x_0 = 3$ noktasında $f'(3) = \frac23$ ve $f''(3) = \frac19$ bulunur. Bu yüzden Newton adımı $p = -f'(3) / f''(3) = -6$ ve $\lambda(x_0)^2 = f'(3)^2 / f''(3) = \frac49 \cdot 9 = 4$, yani $\lambda(x_0) = 2$ olur. Geri izleme $t = 1$ ile başlar; nokta $3 - 6 = -3$ olur ve orada $f = +\infty$ olduğundan test başarısız olur. $t = \frac12$ adımı $0$ noktasını verir ve orada yine $f = +\infty$ olur. $t = \frac14$ adımı $x_1 = \frac32$ verir. Test, $f(\frac32) \le f(3) - \alpha t \lambda^2 = f(3) - \frac14 \cdot \frac14 \cdot 4 = f(3) - \frac14$ ister. $f(3) = 3 - \log 3 \approx 1.901388$ ve $f(\frac32) = \frac32 - \log \frac32 \approx 1.094535 \le 1.651388$ olduğundan doğru araması $t = \frac14$ adımını kabul eder. $x_1 = \frac32$ noktasında $f'(x_1) = \frac13$ ve $f''(x_1) = \frac49$ olur. Böylece $\lambda(x_1)^2 = \frac19 \cdot \frac94 = \frac14$ ve $\frac12 \lambda(x_1)^2 = 0.125$ bulunur. Minimum noktası $x^* = 1$ ve $f^* = 1$ olduğundan gerçek fark $f(x_1) - f^* \approx 0.094535$ olur. $\frac12 \lambda^2$ kestirimi yaklaşık $\%30$ fazladır ama büyüklük olarak doğrudur. Newton adımının kendisinden başka bir maliyeti yoktur ve $f^*$ değerine ihtiyaç duymaz.
:::

::: answer chk:qnwt-modified
Burada $g = (-1.5, -2)$, $\lVert g \rVert = 2.5$ ve $B = \operatorname{diag}(1, 4)$. $\lVert p^U \rVert = 0.856 \ge 0.5 = \Delta$ olduğundan dogleg, Cauchy noktası $p^C = -0.5 \, g / 2.5 = (0.3, 0.4)$ noktasını alır. Model değeri $g^{\mathsf T} p^C + \frac12 (p^C)^{\mathsf T} B p^C = -1.25 + 0.365 = -0.885$ olur. $0.885$ azalması, @eq:qnwt-cauchy-decrease ile verilen $\frac12 \cdot 2.5 \cdot \min(0.5, 2.5/4) = 0.625$ sınırından büyüktür.
:::

::: answer chk:qnwt-bfgs
@eq:qnwt-bfgs-b gereğince $b_{k+1} = 2 - 4/2 + 9/3 = 3 = y_k / s_k$. $\sigma_k = \frac13$ ve $h_k = \frac12$ için @eq:qnwt-bfgs-h gereğince $h_{k+1} = (1 - 1)^2 \cdot \frac12 + \frac13 = \frac13 = 1 / b_{k+1}$ olur. $y_k = -1$ ise $b_{k+1} = 2 - 2 - 1 = -1 < 0$ olur: sonraki adım $-f'(x_{k+1}) / b_{k+1}$ yokuş yukarı gider. @eq:qnwt-curvature eğrilik koşulu $s_k y_k > 0$ verir ve bunu önler.
:::

::: answer chk:qnwt-lbfgs
Burada $\sigma_1 = \frac12$ ve $\gamma = 2/5$. Birinci döngü $a_1 = \frac12 s_1^{\mathsf T} g = \frac12$ ve $q_0 = (1, 1) - \frac12 (2, 1) = (0, \frac12)$ verir. Sonra $r_0 = (0, 0.2)$, $\sigma_1 y_1^{\mathsf T} r_0 = 0.1$ ve $r_1 = (0, 0.2) + 0.4 \, (1, 0) = (0.4, 0.2)$ bulunur. Açıkça, $V = I - \sigma_1 y_1 s_1^{\mathsf T}$ matrisinin satırları $(0, 0)$ ve $(-\frac12, 1)$'dir; $H = 0.4 \, V^{\mathsf T} V + \frac12 s_1 s_1^{\mathsf T}$ matrisinin satırları ise $(0.6, -0.2)$ ve $(-0.2, 0.4)$'tür. Böylece $H g = (0.4, 0.2) = r_1$ ve kiriş denkleminin istediği gibi $H y_1 = (1, 0) = s_1$ olur.
:::

::: answer chk:qnwt-gauss-newton
$x_0 = 1$ noktasında $r = (-3, -1)$ ve $J = (2, 1)^{\mathsf T}$ olur. Bu yüzden $J^{\mathsf T} J = 5$ ve $J^{\mathsf T} r = -7$ bulunur. Gauss-Newton adımı $d = 7/5$ olup $x_1 = 2.4$ verir ve $f = \frac12 (1.76^2 + 0.4^2) = 1.6288$ olur. Levenberg-Marquardt adımı $d = 7/(5 + 5) = 0.7$ olup $x_1 = 1.7$ verir ve $f = \frac12 (1.11^2 + 0.3^2) = 0.66105$ olur. İkisi de $f(1) = 5$ değerini düşürür; Gauss-Newton adımı $x^* = 2$ noktasını aştığı için burada kısa adım daha çok düşürür. $x^* = 2$ noktasında artık sıfırdır, dolayısıyla @thm:qnwt-gauss-newton içinde $\nu = 0$ olur ve yakınsama karesel olur.
:::

::: answer chk:qnwt-link-systems
Burada $f'(x) = x^3 - 1$ ve $f''(x) = 3x^2$, minimum noktası $x^* = 1$'dir. $f'(2) = 7$ ve $f'(1.5) = 2.375$ noktalarından geçen $f'$ kirişinin eğimi $9.25$ olur. Böylece $x_2 = 1.5 - 2.375/9.25 \approx 1.2432$ bulunur. $1.5$ noktasından Newton adımı $f''(1.5) = 6.75$ kullanır ve $1.5 - 2.375/6.75 \approx 1.1481$ verir; bu $1$'e daha yakındır. $n = 10^5$ için yoğun bir BFGS matrisinin $n^2 = 10^{10}$ elemanı vardır, yani $8 \cdot 10^{10}$ bayt ya da $80$ GB eder (simetri kullanılırsa bunun yarısı). $m = 10$ ile L-BFGS, $2mn = 2 \cdot 10^6$ sayı saklar, yani $16$ MB.
:::

## Alıştırmalar

::: solution exr:qnwt-one-step
Burada $f'(x) = 4x^3 - 3$ ve $f''(x) = 12x^2$ olduğundan $x_1 = 1 - 1/12 = 11/12 \approx 0.91667$ bulunur. Minimum noktası $x^* = (3/4)^{1/3} \approx 0.90856$ olup hata $0.091$ değerinden $0.0081$ değerine düşer. Değer $f(1) = -2$ değerinden $f(11/12) = 14641/20736 - 11/4 \approx -2.04393$ değerine düşer ve $f^* \approx -2.04426$ değerine yakındır. $x_0 = 0$ noktasında $f''(0) = 0$ olur: model doğrusaldır, minimum noktası yoktur ve Newton adımı tanımlı değildir. $x_0 = -1$ noktasından yinelemeler $-5/12$, $1.1622$, $0.9599$, $0.91126$, $0.90857$ olur. $0$ yakınında $12x^2$ eğriliği küçüktür, bu yüzden ikinci adım uzundur. Sonra yakınsama karesel olur.
:::

::: solution exr:qnwt-quadratic-one-step
Burada $\nabla f(x) = Ax - b$ ve $\nabla^2 f(x) = A$. Böylece $x_1 = x_0 - A^{-1}(A x_0 - b) = A^{-1} b = x^*$ olur. Bölüm 7'nin alt sınırları, yinelemeleri $x_0$ artı o ana kadarki gradyanların germesi içinde kalan @def:nest-first-order-model modelindeki yöntemler için geçerlidir. Newton adımı $A^{-1}$ uygular ve bu genel olarak o germede değildir. Yaklaşık $n^3/3$ flopluk bir ayrışım maliyeti vardır, bu yüzden bir adım, gradyan adımıyla kıyaslanamaz.
:::

::: solution exr:qnwt-decrement-quadratic
@def:qnwt-decrement gereğince $\lambda(x)^2 = (Ax - b)^{\mathsf T} A^{-1} (Ax - b) = \lVert Ax - b \rVert_{A^{-1}}^2$. $Ax - b = A(x - x^*)$ olduğundan bu $(x - x^*)^{\mathsf T} A (x - x^*)$ eder. Ayrıca minimum noktası $x^*$ olan bir kuadratik için $f(x) = f^* + \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$ olduğundan $f(x) - f^* = \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$ olur. Böylece $\lambda(x)^2/2 = f(x) - f^*$: model kesindir.
:::

::: solution exr:qnwt-sqrt-diverge
$f'(x) = x (1 + x^2)^{-1/2}$ ve $f''(x) = (1 + x^2)^{-3/2}$ olduğundan $x - f'(x)/f''(x) = x - x(1 + x^2) = -x^3$ bulunur. Dolayısıyla $\lvert x_k \rvert = \lvert x_0 \rvert^{3^k}$ olur. $\lvert x_0 \rvert < 1$ için yinelemeler $x^* = 0$ noktasına $3$ mertebesiyle yakınsar, çünkü $\lvert x_{k+1} \rvert = \lvert x_k \rvert^3$. $\lvert x_0 \rvert = 1$ için $1$ ile $-1$ arasında döner, $\lvert x_0 \rvert > 1$ için ıraksar.

$x_0 = 2$ noktasından Newton adımı $p = -2 - 8 = -10$ ve $\lambda^2 = -f'(2) p = 20/\sqrt5 \approx 8.944$ olur, $f(2) = \sqrt5 \approx 2.236$. Doğru araması $t = 1$ ($f(-8) \approx 8.06$) ve $t = \frac12$ ($f(-3) \approx 3.16 > 2.236 - 1.118$) adımlarını reddeder. $t = \frac14$ adımını kabul eder: $f(-0.5) \approx 1.118 \le 2.236 - 0.559$. $-0.5$ noktasından $0.125$ noktasına tam adım testi geçer, sonraki tam adımlar da geçer. Sonra yinelemeler $3$ mertebesiyle yakınsar. Fonksiyon dışbükeydir ama $\mathbb{R}$ üzerinde kuvvetli dışbükey değildir, bu yüzden @thm:qnwt-damped uygulanmaz; yine de doğru araması işler.
:::

::: solution exr:qnwt-bfgs-positive-b
$B = B_k$, $s = s_k$, $y = y_k$ yazalım. $z \ne 0$ için @eq:qnwt-bfgs-b şunu verir:
$$ z^{\mathsf T} B_{k+1} z = \Bigl( z^{\mathsf T} B z - \frac{(s^{\mathsf T} B z)^2}{s^{\mathsf T} B s} \Bigr) + \frac{(y^{\mathsf T} z)^2}{y^{\mathsf T} s} . $$
$\langle u, v \rangle = u^{\mathsf T} B v$ için Cauchy-Schwarz eşitsizliğinden $(s^{\mathsf T} B z)^2 \le (s^{\mathsf T} B s)(z^{\mathsf T} B z)$ olur. Böylece parantez en az $0$'dır ve yalnızca $c \ne 0$ için $z = c s$ ise $0$ olur. Bu durumda son terim $c^2 (y^{\mathsf T} s)^2 / (y^{\mathsf T} s) = c^2 y^{\mathsf T} s > 0$ olur. Diğer durumda son terim en az $0$ ve parantez pozitiftir. Dolayısıyla $z^{\mathsf T} B_{k+1} z > 0$. Tersine, $B_{k+1}$ pozitif tanımlı ve $s \ne 0$ için $B_{k+1} s = y$ ise $s^{\mathsf T} y = s^{\mathsf T} B_{k+1} s > 0$ olur.
:::

::: solution exr:qnwt-secant-one-dim
Tek değişkende $B_{k+1}$ bir $b_{k+1}$ sayısıdır ve @eq:qnwt-secant bunu belirler: $b_{k+1} = (f'(x_{k+1}) - f'(x_k))/(x_{k+1} - x_k)$. Birim adım şudur:
$$ x_{k+2} = x_{k+1} - f'(x_{k+1}) \frac{x_{k+1} - x_k}{f'(x_{k+1}) - f'(x_k)} , $$
Bu, $f'$ fonksiyonu için @eq:nle-secant ile aynıdır. @thm:nle-secant-order teoremini $f'$ için uygulayın. Bunun için $f'$ iki kez sürekli türevlenebilir olmalıdır, yani $f$, $x^*$ yakınında $C^3$ sınıfından olmalıdır. $x^*$ çevresinde bir $I$ aralığında $\lvert f'' \rvert \ge m > 0$ ve $\lvert f''' \rvert \le M$ olmalı, başlangıç noktaları $I$ içinde ve $\frac{M}{2m} \max(\lvert e_0 \rvert, \lvert e_1 \rvert) < 1$ olmalıdır. $f''(x^*) > 0$ olan bir minimum noktasında bunlar küçük bir aralıkta sağlanır ve mertebe $(1 + \sqrt5)/2$ olur.
:::

::: solution exr:qnwt-sr1
1. $B_{k+1} s_k = B_k s_k + v (v^{\mathsf T} s_k)/(v^{\mathsf T} s_k) = B_k s_k + v = y_k$.
2. $(B_k + c u u^{\mathsf T}) s_k = y_k$ ise $c (u^{\mathsf T} s_k) u = v$ olur. $v \ne 0$ ise bir $\alpha \ne 0$ için $u = \alpha v$ olur ve $c \alpha^2 (v^{\mathsf T} s_k) v = v$ ifadesi $c \alpha^2 = 1/(v^{\mathsf T} s_k)$ verir. Böylece $c u u^{\mathsf T} = v v^{\mathsf T} / (v^{\mathsf T} s_k)$ olur.
3. Tek değişkende, $y_k \ne b_k s_k$ olduğu sürece $b_{k+1} = b_k + (y_k - b_k s_k)^2 / ((y_k - b_k s_k) s_k) = y_k/s_k$ olur, yani kiriş eğimi. Örneğin $b_k = 1$, $s_k = 1$ ve $y_k = 2$ için $b_{k+1} = 1 + 1/1 = 2$ bulunur. İki değişkende $B_k = I$, $s_k = (1, 0)$ ve $y_k = (\frac12, 2)$ alın. Bu durumda $s_k^{\mathsf T} y_k = \frac12 > 0$, $v = (-\frac12, 2)$ ve $v^{\mathsf T} s_k = -\frac12$ olur, dolayısıyla şu bulunur:
$$ B_{k+1} = I - 2 v v^{\mathsf T} = \begin{bmatrix} 1/2 & 2 \\ 2 & -7 \end{bmatrix} , $$
Bu matrisin determinantı $-7.5 < 0$'dır. $s_k^{\mathsf T} y_k > 0$ olduğu hâlde matris belirsizdir. Bunun nedeni $v^{\mathsf T} s_k < 0$ olmasıdır.
:::

::: solution exr:qnwt-gn-exp
$J(x)$ matrisinin $i$. satırı $(e^{x_2 t_i}, \, x_1 t_i e^{x_2 t_i})$ olur. $(1, 0)$ noktasında bu $(1, t_i)$ ve $r_i = 1 - y_i$ olur. $r_i(x + d)$ için doğrusal model $(1 + d_1) + d_2 t_i - y_i$ olur. Böylece Gauss-Newton adımı, $a = 1 + d_1$ ve $b = d_2$ ile $\sum_i (a + b t_i - y_i)^2$ ifadesini minimize eder ve $x_1 = (a, b)$ verinin regresyon doğrusudur. $\sum t_i = 45$, $\sum t_i^2 = 285$, $\sum y_i \approx 5.07874$ ve $\sum t_i y_i \approx 7.39011$ ile şunlar bulunur:
$$ J^{\mathsf T} J = \begin{bmatrix} 10 & 45 \\ 45 & 285 \end{bmatrix} , \qquad J^{\mathsf T} r \approx \begin{bmatrix} 4.92126 \\ 37.60989 \end{bmatrix} , $$
Böylece $d \approx (0.35138, -0.18745)$ ve $x_1 \approx (1.35138, -0.18745)$ bulunur, $f$ değeri $3.149$ değerinden $0.604$ değerine düşer. $(1, -1)$ noktasından $e^{-t}$ modeli $t \ge 2$ için $0$'a yakındır. Doğrusal model $e^{(x_2 + d_2) t}$ ifadesini $e^{x_2 t}(1 + t d_2)$ ile değiştirir ve bu yalnızca $t \lvert d_2 \rvert$ küçük kaldıkça doğrudur. Adım $d_2 \approx 1.6$ ister, bu yüzden $t = 9$ için model çok yanlıştır ve yeni nokta büyüyen bir üsteldir.
:::

::: solution exr:qnwt-affine-decrement
1. $H = \nabla^2 f(x)$ ile $\nabla g(y) = A^{\mathsf T} \nabla f(x)$ ve $\nabla^2 g(y) = A^{\mathsf T} H A$ olur. Böylece $\lambda_g(y)^2 = \nabla f^{\mathsf T} A (A^{\mathsf T} H A)^{-1} A^{\mathsf T} \nabla f = \nabla f^{\mathsf T} H^{-1} \nabla f = \lambda_f(x)^2$.
2. @prop:qnwt-affine-invariance ispatına göre Newton adımları $q = A^{-1} p$ sağlar, dolayısıyla her $t$ için $g(y + tq) = f(x + tp)$ olur. Armijo testi $f(x + tp) \le f(x) - \alpha t \lambda^2$, $\lambda$ aynı olduğundan $g$ için aynı eşitsizliktir. Bu yüzden arama aynı $t$ değerini kabul eder, $\lambda^2/2 \le \varepsilon$ durma testi aynıdır ve tümevarımla $x_k = A y_k + b$ olur.
3. Hayır: $\lVert \nabla g(y) \rVert = \lVert A^{\mathsf T} \nabla f(x) \rVert$ ve bu genel olarak $\lVert \nabla f(x) \rVert$ değerinden farklıdır. Her $f$ için eşitlik, her $v$ için $\lVert A^{\mathsf T} v \rVert = \lVert v \rVert$ ister, yani $A$ ortogonal olmalıdır.
:::

::: solution exr:qnwt-local-quadratic-proof
$e = x_k - x^*$ ve $A_k = \nabla^2 f(x_k)$ yazalım ve $x_k \in \bar B$ olsun, yani $\lVert e \rVert \le \mu / (2L)$. Simetrik bir $A$ matrisi ve bir birim vektör $v$ için $\lvert v^{\mathsf T} A v \rvert \le \lVert A \rVert$ olur. $x_k$ ve $x^*$ ikisi de $\bar B$ içinde olduğundan her birim vektör $v$ için şu olur:
$$ v^{\mathsf T} A_k v = v^{\mathsf T} \nabla^2 f(x^*) v + v^{\mathsf T} \big( A_k - \nabla^2 f(x^*) \big) v \ge \mu - L \lVert e \rVert \ge \frac{\mu}{2} . $$
Böylece $A_k \succeq \frac{\mu}{2} I$ olur. O zaman $A_k$ tersinirdir, $x_k$ noktasındaki Newton adımı tanımlıdır ve $A_k^{-1}$ matrisinin özdeğerleri $(0, \frac{2}{\mu}]$ içinde olduğundan $\lVert A_k^{-1} \rVert \le \frac{2}{\mu}$ olur.

$\bar B$ yuvarı dışbükeydir, bu yüzden $x^*$ noktasından $x_k$ noktasına doğru parçası $\bar B$ içinde kalır. $\nabla f(x^*) = 0$ olduğundan analizin temel teoremi $\nabla f(x_k) = \int_0^1 \nabla^2 f(x^* + s e) \, e \, ds$ verir. Dolayısıyla şu olur:
$$ x_{k+1} - x^* = e - A_k^{-1} \nabla f(x_k) = A_k^{-1} \int_0^1 \big( A_k - \nabla^2 f(x^* + s e) \big) e \, ds . $$
$x^* + s e$ noktası $x_k$ noktasından $(1 - s) \lVert e \rVert$ uzaklıktadır, bu yüzden Lipschitz koşulu integrandı $L (1 - s) \lVert e \rVert^2$ ile sınırlar. İntegralin normu en çok $L \lVert e \rVert^2 \int_0^1 (1 - s) \, ds = \frac{L}{2} \lVert e \rVert^2$ olur. $\lVert A_k^{-1} \rVert \le \frac{2}{\mu}$ ile şunu elde ederiz:
$$ \lVert x_{k+1} - x^* \rVert \le \frac{2}{\mu} \cdot \frac{L}{2} \lVert e \rVert^2 = \frac{L}{\mu} \lVert x_k - x^* \rVert^2 , $$
Bu, @eq:qnwt-quadratic eşitsizliğidir.

Şimdi $x_0 \in \bar B$ olsun ve $r_k = \frac{L}{\mu} \lVert x_k - x^* \rVert$ koyalım. Tümevarımla her $k$ için $x_k \in \bar B$ olduğunu gösterelim. $x_k \in \bar B$ ise $r_k \le \frac12$ olur ve @eq:qnwt-quadratic, $\lVert x_{k+1} - x^* \rVert \le r_k \lVert x_k - x^* \rVert \le \frac12 \lVert x_k - x^* \rVert$ verir, yani $x_{k+1} \in \bar B$. @eq:qnwt-quadratic eşitsizliğini $\frac{L}{\mu}$ ile çarpınca $r_{k+1} \le r_k^2$ bulunur. Tümevarımla $r_k \le r_0^{2^k}$ ve $r_0 \le \frac12$ olduğundan $r_k \le 2^{-2^k}$ olur.
:::

::: solution exr:qnwt-damped-proof
Bir $k$ adımı sabitleyelim ve $x = x_k$, $g = \nabla f(x)$, $H = \nabla^2 f(x)$ ve $p = -H^{-1} g$ yazalım; böylece $\lambda^2 = g^{\mathsf T} H^{-1} g = p^{\mathsf T} H p$ ve $g^{\mathsf T} p = -\lambda^2$ olur. $H^{-1}$ matrisinin özdeğerleri $[\frac1M, \frac1\mu]$ içinde olduğundan şunlar olur:
$$ \frac{\lVert g \rVert^2}{M} \le \lambda^2 \le \frac{\lVert g \rVert^2}{\mu} , \qquad \lVert p \rVert \le \frac{\lVert g \rVert}{\mu} , \qquad \lVert p \rVert^2 \le \frac{p^{\mathsf T} H p}{\mu} = \frac{\lambda^2}{\mu} . $$
$g = 0$ ise $p = 0$ olur, test $t = 1$ adımını kabul eder ve iki madde de geçerlidir. Bu yüzden $g \ne 0$ alalım.

Birinci madde. $\nabla^2 f \preceq M I$ sınırı, iniş lemmasındaki (@thm:cvxf-descent-lemma) gibi şunu verir:
$$ f(x + t p) \le f(x) + t g^{\mathsf T} p + \frac{M}{2} t^2 \lVert p \rVert^2 \le f(x) - t \lambda^2 + \frac{M}{2\mu} t^2 \lambda^2 . $$
Sağ taraf, $t \le 2 (1 - \alpha) \mu / M$ olduğunda en çok $f(x) - \alpha t \lambda^2$ olur. $\alpha < \frac12$ olduğundan bu her $t \le \mu / M$ için geçerlidir. Böylece doğru araması durur. $t = 1$ kabul edilirse $t \ge \beta \mu / M$ olur. Edilmezse son reddedilen $t / \beta$ adımı $\mu / M$ değerinden büyüktür, yani yine $t > \beta \mu / M$. Kabul edilen adım şunu verir:
$$ f(x_{k+1}) \le f(x) - \alpha t \lambda^2 \le f(x) - \alpha \beta \frac{\mu}{M} \cdot \frac{\lVert g \rVert^2}{M} \le f(x) - \alpha \beta \eta^2 \frac{\mu}{M^2} = f(x) - \gamma $$
Bu, $\lVert g \rVert \ge \eta$ olduğunda geçerlidir.

İkinci madde. $\lVert g \rVert < \eta$ olsun ve $\varphi(t) = f(x + t p)$ koyalım. O zaman $\varphi(0) = f(x)$, $\varphi'(0) = g^{\mathsf T} p = -\lambda^2$ ve $\varphi''(t) = p^{\mathsf T} \nabla^2 f(x + t p) \, p$ olur. $t \ge 0$ için Lipschitz koşulu şunu verir:
$$ \varphi''(t) \le p^{\mathsf T} H p + \lVert \nabla^2 f(x + t p) - H \rVert \, \lVert p \rVert^2 \le \lambda^2 + t L \lVert p \rVert^3 \le \lambda^2 + t \frac{L \lambda^3}{\mu^{3/2}} . $$
$0$'dan başlayarak iki kez integral alınca $\varphi'(t) \le -\lambda^2 + t \lambda^2 + t^2 \frac{L \lambda^3}{2 \mu^{3/2}}$ ve sonra şu bulunur:
$$ \varphi(1) \le f(x) - \frac{\lambda^2}{2} + \frac{L \lambda^3}{6 \mu^{3/2}} . $$
$t = 1$ için test $\varphi(1) \le f(x) - \alpha \lambda^2$ ister. Yukarıdaki sınıra göre bu, $\frac{L \lambda^3}{6 \mu^{3/2}} \le (\frac12 - \alpha) \lambda^2$ olduğunda, yani $\lambda \le 3 (1 - 2\alpha) \mu^{3/2} / L$ olduğunda sağlanır. Bu doğrudur, çünkü
$$ \lambda \le \frac{\lVert g \rVert}{\sqrt{\mu}} < \frac{\eta}{\sqrt{\mu}} \le 3 (1 - 2\alpha) \frac{\mu^2}{L \sqrt{\mu}} = 3 (1 - 2\alpha) \frac{\mu^{3/2}}{L} . $$
Böylece doğru araması $t = 1$ alır ve $x_{k+1} = x + p$ olur. $g + H p = 0$ olduğundan şu olur:
$$ \nabla f(x + p) = \nabla f(x + p) - g - H p = \int_0^1 \big( \nabla^2 f(x + s p) - H \big) p \, ds , $$
Burada integrandın normu en çok $L s \lVert p \rVert^2$ olur. Dolayısıyla $\lVert \nabla f(x_{k+1}) \rVert \le \frac{L}{2} \lVert p \rVert^2 \le \frac{L}{2\mu^2} \lVert g \rVert^2$. $\frac{L}{2\mu^2}$ ile çarpınca ikinci maddedeki kare sınır bulunur. $\eta \le \mu^2 / L$ olduğundan $\frac{L}{2\mu^2} \lVert g \rVert < \frac12$ olur, yani $\lVert \nabla f(x_{k+1}) \rVert < \frac12 \lVert g \rVert < \eta$.

Sayım. $f$ kuvvetli dışbükeydir, bu yüzden @eq:cvxf-strong-lower gereğince büyük $\lVert x \rVert$ için en az $\frac{\mu}{2} \lVert x \rVert^2$ gibi büyür ve değeri $f^*$ olan bir minimum noktası vardır. İkinci maddeye göre $\lVert \nabla f(x_k) \rVert < \eta$ olduğunda bu, sonraki bütün adımlar için de doğru kalır. Bu yüzden $\lVert \nabla f(x_k) \rVert \ge \eta$ olan adımlar, bir $K \ge 0$ için $k = 0, \dots, K - 1$ adımlarıdır. Birinci maddeye göre bunların her biri $f$ değerini en az $\gamma$ kadar düşürür, dolayısıyla $K \gamma \le f(x_0) - f(x_K) \le f(x_0) - f^*$ ve $K \le (f(x_0) - f^*) / \gamma$.

$l \ge 0$ için $r_l = \frac{L}{2\mu^2} \lVert \nabla f(x_{K + l}) \rVert$ koyalım. O zaman $r_0 < \frac12$ ve ikinci maddeye göre $r_{l+1} \le r_l^2$ olur, yani $r_l < 2^{-2^l}$. @eq:cvxf-pl gereğince şu olur:
$$ f(x_{K + l}) - f^* \le \frac{1}{2\mu} \lVert \nabla f(x_{K + l}) \rVert^2 = \frac{1}{2\mu} \Big( \frac{2\mu^2}{L} \Big)^2 r_l^2 = \varepsilon_0 \, r_l^2 < \varepsilon_0 \, 2^{-2^{l+1}} . $$
Sağ taraf, $2^{l+1} \ge \log_2 (\varepsilon_0 / \varepsilon)$ olduğunda, yani $l \ge \log_2 \log_2 (\varepsilon_0 / \varepsilon) - 1$ olduğunda en çok $\varepsilon$ olur. $\varepsilon \le \varepsilon_0 / 2$ koşulu $\log_2 \log_2 (\varepsilon_0 / \varepsilon) \ge 0$ sağlar. Şimdi $k$, @eq:qnwt-count sayısından en az o kadar büyük olsun. O zaman $k \ge K$ ve $l = k - K \ge \log_2 \log_2 (\varepsilon_0 / \varepsilon)$ olur, dolayısıyla $f(x_k) - f^* \le \varepsilon$.
:::

::: solution exr:qnwt-wolfe-exists-proof
$\varphi(t) = f(x + tp)$ olsun. Bu fonksiyon sürekli türevlenebilirdir, $\varphi'(t) = \nabla f(x + tp)^{\mathsf T} p$ ve $\varphi'(0) < 0$. $\ell(t) = \varphi(0) + c_1 t \varphi'(0)$ ve $h = \varphi - \ell$ olsun.

Adım 1. $h(0) = 0$ ve $h'(0) = (1 - c_1) \varphi'(0) < 0$ olduğundan bir $\delta > 0$ vardır ve $(0, \delta]$ üzerinde $h < 0$ olur. $\varphi$ alttan sınırlı ve $\ell(t) \to -\infty$ olduğundan bir $T > \delta$ için $h(T) > 0$ olur. Ara değer teoremine göre $Z = \{ t > 0 : h(t) = 0 \}$ kümesi boş değildir. Bu küme kapalıdır ve $(\delta, \infty)$ içindedir, bu yüzden en küçük bir $t'$ elemanı vardır. $(0, t')$ üzerinde $h$ sıfır olmaz ve $h(\delta) < 0$ olduğundan $(0, t')$ üzerinde $h < 0$ olur.

Adım 2. Ortalama değer teoremine göre şu eşitliği sağlayan bir $t'' \in (0, t')$ vardır:
$$ \varphi'(t'') = \frac{\varphi(t') - \varphi(0)}{t'} = \frac{\ell(t') - \varphi(0)}{t'} = c_1 \varphi'(0) . $$
$c_1 < c_2$ ve $\varphi'(0) < 0$ olduğundan $c_2 \varphi'(0) < \varphi'(t'') < 0$ bulunur, yani $\lvert \varphi'(t'') \rvert < c_2 \lvert \varphi'(0) \rvert$.

Adım 3. $t''$ noktasında iki kuvvetli Wolfe koşulu da kesin olarak sağlanır: Adım 1'e göre $h(t'') < 0$ ve Adım 2'ye göre $\lvert \varphi'(t'') \rvert < c_2 \lvert \varphi'(0) \rvert$. $h$ ve $\lvert \varphi' \rvert$ sürekli olduğundan, $(t'' - \varepsilon, t'' + \varepsilon) \subset (0, t')$ üzerinde iki kesin eşitsizliğin de sağlandığı bir $\varepsilon > 0$ vardır. Böyle her $t$ ayrıca Wolfe koşullarını da sağlar, çünkü $\varphi'(t) \ge -\lvert \varphi'(t) \rvert \ge -c_2 \lvert \varphi'(0) \rvert = c_2 \varphi'(0)$.
:::

::: solution exr:qnwt-two-loop-proof
$V_i = I - \sigma_i y_i s_i^{\mathsf T}$, $H^{(0)} = \gamma I$ ve $i = 1, \dots, m$ için $H^{(i)} = V_i^{\mathsf T} H^{(i-1)} V_i + \sigma_i s_i s_i^{\mathsf T}$ yazalım; böylece $H = H^{(m)}$ olur. $0 \le i \le m$ için $W_i = V_{i+1} V_{i+2} \cdots V_m$ koyalım, $W_m = I$; böylece $V_i W_i = W_{i-1}$ olur.

Açılım. $j$ üzerinde aşağı doğru tümevarımla şunu gösterelim:
$$ H = W_j^{\mathsf T} H^{(j)} W_j + \sum_{i=j+1}^m \sigma_i W_i^{\mathsf T} s_i s_i^{\mathsf T} W_i . $$
$j = m$ için bu $H = H^{(m)}$ olur. $j$ için doğruysa, içine $H^{(j)} = V_j^{\mathsf T} H^{(j-1)} V_j + \sigma_j s_j s_j^{\mathsf T}$ koyun ve $V_j W_j = W_{j-1}$ kullanın. Bu, $j - 1$ için iddiayı verir. $j = 0$ için şu bulunur:
$$ H g = W_0^{\mathsf T} (\gamma W_0 g) + \sum_{i=1}^m \sigma_i (s_i^{\mathsf T} W_i g) \, W_i^{\mathsf T} s_i . $$

Birinci döngü. $i = m, \dots, 1$ için $q_i = W_i g$ ve $a_i = \sigma_i s_i^{\mathsf T} W_i g$, ayrıca $q_0 = W_0 g$ olduğunu gösterelim. Önce $q_m = g = W_m g$. $q_i = W_i g$ ise $a_i = \sigma_i s_i^{\mathsf T} q_i = \sigma_i s_i^{\mathsf T} W_i g$ olur ve şu bulunur:
$$ q_{i-1} = q_i - \sigma_i y_i (s_i^{\mathsf T} q_i) = V_i q_i = V_i W_i g = W_{i-1} g . $$
Dolayısıyla $H g = W_0^{\mathsf T} (\gamma q_0) + \sum_{i=1}^m a_i W_i^{\mathsf T} s_i$.

İkinci döngü. $V_j^{\mathsf T} r = r - \sigma_j (y_j^{\mathsf T} r) s_j$ olduğundan ikinci döngü $r_j = V_j^{\mathsf T} r_{j-1} + a_j s_j$ olur. $j$ üzerinde tümevarımla şunu gösterelim:
$$ r_j = V_j^{\mathsf T} \cdots V_1^{\mathsf T} (\gamma q_0) + \sum_{i=1}^j a_i V_j^{\mathsf T} \cdots V_{i+1}^{\mathsf T} s_i . $$
$j = 0$ için bu $r_0 = \gamma q_0$ olur. $r_{j-1}$ formülüne $V_j^{\mathsf T}$ uygulayıp $a_j s_j$ eklemek, $r_j$ formülünü verir. $j = m$ için $V_m^{\mathsf T} \cdots V_1^{\mathsf T} = W_0^{\mathsf T}$ ve $V_m^{\mathsf T} \cdots V_{i+1}^{\mathsf T} = W_i^{\mathsf T}$ olur. Böylece $r_m = H g$.

Sayım. $\sigma_i$ ve $\gamma$ verilmişken birinci döngünün bir adımı $s_i^{\mathsf T} q_i$ için $n$ çarpma, $a_i$ için bir ve $a_i y_i$ için $n$ çarpma alır. İkinci döngünün bir adımı $y_i^{\mathsf T} r_{i-1}$ için $n$, $\sigma_i$ çarpanı için bir ve $s_i$ katı için $n$ çarpma alır. $\gamma q_0$ ölçeklemesi $n$ alır. Toplam $2m(2n + 1) + n = 4mn + n + 2m$ olur ve bu $O(mn)$'dir.
:::

::: solution exr:qnwt-four-papers
1. [@nocedal2006, Kısım 6.1] içindeki en küçük değişim problemi, $W s_k = y_k$ olan herhangi bir simetrik pozitif tanımlı $W$ için, $H y_k = s_k$ koşulunu sağlayan simetrik $H$ üzerinde $\lVert W^{1/2} (H - H_k) W^{1/2} \rVert_F$ ifadesini minimize etmektir. Çözümü @eq:qnwt-bfgs-h olur. Kiriş denklemini kontrol etmek için $(I - \sigma_k y_k s_k^{\mathsf T}) y_k = y_k - \sigma_k y_k (s_k^{\mathsf T} y_k) = 0$ olduğuna dikkat edin. Böylece @eq:qnwt-bfgs-h ifadesinin ilk terimi $y_k$ vektörünü $0$'a gönderir ve $H_{k+1} y_k = \sigma_k s_k (s_k^{\mathsf T} y_k) = s_k$ olur.
2. Aynı biçimde $(I - \sigma_k s_k y_k^{\mathsf T}) s_k = 0$ olur, dolayısıyla $B^{\mathrm{DFP}} s_k = \sigma_k y_k (y_k^{\mathsf T} s_k) = y_k$. @eq:qnwt-bfgs-b ifadesinden $B^{\mathrm{BFGS}} s_k = B_k s_k - B_k s_k + y_k = y_k$ olur. Kiriş denklemi matriste doğrusaldır, bu yüzden her $\phi B^{\mathrm{DFP}} + (1 - \phi) B^{\mathrm{BFGS}}$ bileşimi onu sağlar. $\phi = 0$ değeri BFGS'yi, $\phi = 1$ değeri DFP'yi verir. Bu, Broyden sınıfıdır [@nocedal2006, Kısım 6.3].
3. Adım $p_k = -H_k \nabla f(x_k)$ olur. $H_k$ kötü koşullu ise gradyandaki küçük hatalar ve yuvarlama hataları adımı çok değiştirir; adımlar bazı yönlerde kısa, bazılarında uzun olur. Bu durumda doğru araması onları düzeltmek zorunda kalır. Shanno böyle bir ailenin üyelerini matrislerin koşullanmasına göre karşılaştırdı ve bu, onu aynı güncellemeye götürdü [@shanno1970].
:::

::: solution exr:qnwt-levenberg
@prop:qnwt-levenberg-marquardt ispatındaki gibi $J^{\mathsf T} J = Q \operatorname{diag}(\theta_i) Q^{\mathsf T}$ ve $c = Q^{\mathsf T} J^{\mathsf T} r$ yazalım; $w_i = 1/(\theta_i + \lambda)$ ve $a_j = \sum_i c_i^2 w_i^j$ koyalım.

1. $\lambda_1 < \lambda_2$ olsun. Önermenin 3. maddesine göre $\lVert d(\lambda_2) \rVert \le \lVert d(\lambda_1) \rVert$ olur. Önermenin 2. maddesine göre $d(\lambda_1)$, yarıçapı $\lVert d(\lambda_1) \rVert$ olan ve $d(\lambda_2)$ noktasını içeren yuvar üzerinde $\lVert J d + r \rVert$ ifadesini minimize eder. Dolayısıyla $\lVert J d(\lambda_1) + r \rVert \le \lVert J d(\lambda_2) + r \rVert$.
2. Burada $-\nabla f = -Q c$ ve $d(\lambda) = -Q \operatorname{diag}(w_i) c$ olur, bu yüzden açının kosinüsü $a_1 / (\lVert c \rVert \sqrt{a_2})$ olur. $dw_i/d\lambda = -w_i^2$ olduğundan $a_1' = -a_2$ ve $a_2' = -2 a_3$ bulunur ve şu olur:
$$ \frac{d}{d\lambda} \frac{a_1}{\sqrt{a_2}} = \frac{a_1 a_3 - a_2^2}{a_2^{3/2}} \ge 0 , $$
Bu eşitsizlik, Cauchy-Schwarz eşitsizliğinden gelen $a_2^2 = \bigl( \sum (c_i w_i^{1/2})(c_i w_i^{3/2}) \bigr)^2 \le a_1 a_3$ sonucudur. Yani kosinüs artar ve açı azalır. $\lambda \to \infty$ iken $\lambda w_i \to 1$ olur ve kosinüs $\lVert c \rVert^2 / \lVert c \rVert^2 = 1$ değerine gider. Tam sütun ranklı durumda $\lambda \to 0$ iken $d(\lambda)$ Gauss-Newton adımına, açı da onun açısına gider.
3. $x = S z$ olsun. $z$ cinsinden Jacobi matrisi $J S$, gradyan $S J^{\mathsf T} r$ ve $S J^{\mathsf T} J S$ matrisinin köşegeni $S D S$ olur. Böylece $z$ cinsinden adım şudur:
$$ d_z = -(S J^{\mathsf T} J S + \lambda S D S)^{-1} S J^{\mathsf T} r = -S^{-1} (J^{\mathsf T} J + \lambda D)^{-1} J^{\mathsf T} r , $$
Burada $S d_z$, $x$ cinsinden adımdır. Bunun için $D$ tersinir olmalıdır, yani $J$ matrisinin sıfır sütunu olmamalıdır. $D$ yerine $I$ olursa $S$ çarpanı sadeleşmez.
:::

::: solution exr:qnwt-rosenbrock-counts
$\lVert \nabla f \rVert < 10^{-8}$ olana kadar, geri izlemeli gradyan inişi $19435$ adım, BFGS $33$, sönümlü Newton $21$ ve dogleg güven bölgesi $24$ adım ister (`TestRosenbrock`). Sönümlü Newton, $21$ adımında $f$ değerini $50$ kez kullanır. Kaydı tutulan BFGS çalıştırması $10^{-10}$ değerine kadar sürer ve $34$ adımda $99$ değer kullanır. Bu sayılar koddaki her $f$ çağrısını, aynı noktadaki tekrarlı çağrılar dâhil, sayar. İki değişkende bir Hesse matrisi ve bir $2 \times 2$ Cholesky ayrışımı yaklaşık bir gradyan kadar maliyetlidir. Bu yüzden süre değer sayılarını izler ve gradyan inişi açık farkla en yavaştır. Büyük $n$ için bir Newton adımı yaklaşık $n^3/3$ flop, bir BFGS adımı $O(n^2)$ maliyetlidir ve o zaman daha az adım daha kısa süre anlamına gelmez. Süreler makineye bağlıdır.
:::

::: solution exr:qnwt-lbfgs-memory
$m = 3$, $10$ ve $30$ belleğiyle L-BFGS sırasıyla $74$, $59$ ve $49$ adım ile $151$, $124$ ve $103$ kez $f$ ve gradyan değeri ister. Geri izlemeli gradyan inişi $6988$ adım ister (`TestLBFGSLogistic`). Hepsi $f^* \approx 0.3039082522$ değerine ulaşır. Bir gradyan, sıfırdan farklı $2000 \cdot 20 = 40\,000$ elemanı olan veri matrisiyle yaklaşık iki çarpıma mal olur. İki döngülü indirgeme yaklaşık $4mn$ çarpma tutar: $m = 3$ için $1.2 \cdot 10^5$, $m = 30$ için $1.2 \cdot 10^6$. $m = 30$ için indirgeme bir gradyandan çok daha pahalıdır, bu yüzden $m = 30$ ile $49$ adım, $m = 3$ ile $74$ adımdan daha uzun sürebilir. Süreler makineye bağlıdır.
:::

::: solution exr:qnwt-lean-newton-linear
Paydayı temizleyin; $a \ne 0$ olduğundan payda sıfırdan farklıdır. Sonra polinomları karşılaştırın.

```lean
import Mathlib

theorem qnwt_newton_linear (a b x : ℝ) (ha : a ≠ 0) :
    x - (a * x - b) / a = b / a := by
  field_simp
  ring
```
:::
