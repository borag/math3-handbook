---
title: İzdüşümlü gradyan
source: content/C4-optimization/06-gradient-descent/06-gdes-projected.md
source_hash: "26196f4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem, kutu ya da simpleks gibi kapalı bir dışbükey $C$ kümesi üzerinde $f$ fonksiyonunun minimumunu ister. Gradyan inişinin bir adımı $C$'nin dışına çıkabilir; en basit çare, $C$'nin en yakın noktasına geri dönmektir. @sec:gdes-convex kısmındaki hızlar bu değişiklikten sonra da geçerli kalır.

## Yöntem

Bu kısım boyunca $C \subseteq \mathbb{R}^n$ kapalı, dışbükey ve boş olmayan bir kümedir. $P_C$, $C$ üzerine izdüşümdür (@def:cvxs-projection) ve @thm:cvxs-projection teoremindeki @eq:cvxs-obtuse geniş açı eşitsizliğiyle nitelenir.

::: definition def:gdes-projected-gradient (İzdüşümlü gradyan yöntemi)
$f$ türevlenebilir olsun ve $t > 0$ alalım. $x_0 \in C$ noktasından başlayıp şu adımları atan yönteme **izdüşümlü gradyan yöntemi** (projected gradient method) denir:
$$ x_{k+1} = P_C \big( x_k - t \nabla f(x_k) \big) , \qquad k = 0, 1, 2, \dots $$ {#eq:gdes-projected}
:::

::: lean def:gdes-projected-gradient
:::

Yöntemi 1964'te A. Goldstein önerdi [@goldstein1964]; 1966'da E. Levitin ve B. Polyak inceledi [@levitin1966]. $C = \mathbb{R}^n$ olduğunda yöntem gradyan inişidir. @prop:kkt-fixed-point gereğince yöntemin sabit noktaları @eq:kkt-variational koşulunu sağlayan noktalardır; bu yüzden dışbükey bir $f$ için sabit noktalar, $f$'nin $C$ üzerindeki minimum noktalarıdır.

::: algorithm alg:gdes-projected (İzdüşümlü gradyan yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $P_C$ izdüşümü, bir $x_0$ başlangıç noktası, bir $t > 0$ adımı ve bir $n$ adım sayısı.
1. $x = P_C(x_0)$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $g = \nabla f(x)$ ve $y = x - t g$ olsun
4. | $x^{+} = P_C(y)$ olsun ve $f(x)$ ile $\lVert x - x^{+} \rVert / t$ değerlerini kaydedin
5. | $x = x^{+}$ olsun
6. $x$ ve kaydı döndürün
:::

`Projected` fonksiyonu izdüşümü bir Go fonksiyonu olarak alır; örneğin @alg:cvxs-project-box-ball ya da @alg:cvxs-project-simplex algoritmalarından birini. Adım şudur:

```go file=examples/C4/gradient/gradient.go region=projected
for i := range x {
    y[i] = x[i] - t*g[i] // a step of gradient descent
}
xn := proj(y) // back to the nearest point of C
```

## Gradyan dönüşümü

$C$'nin sınırındaki bir minimum noktasında gradyanın sıfır olması gerekmez; bu yüzden $\lVert \nabla f(x_k) \rVert$ ilerlemeyi ölçemez. Ölçeklenmiş adım ise ölçebilir.

::: definition def:gdes-gradient-mapping (Gradyan dönüşümü)
$f$ türevlenebilir olsun ve $t > 0$ alalım. $f$'nin $C$ üzerindeki **gradyan dönüşümü** (gradient mapping) şudur:
$$ G_t(x) = \frac{1}{t} \Big( x - P_C \big( x - t \nabla f(x) \big) \Big) , \qquad x \in C . $$ {#eq:gdes-gradient-mapping}
:::

::: lean def:gdes-gradient-mapping
:::

O hâlde @eq:gdes-projected, $x_{k+1} = x_k - t \, G_t(x_k)$ demektir ve $C = \mathbb{R}^n$ iken $G_t = \nabla f$ olur. Dışbükey bir $f$ için, ancak ve ancak $x$, $f$'yi $C$ üzerinde minimize ediyorsa $G_t(x) = 0$ olur. Ayrıca @prop:cvxs-nonexpansive gereğince $\lVert G_t(x) \rVert \le \lVert \nabla f(x) \rVert$ olur (@exr:gdes-mapping-zero). Sonraki eşitsizlik @eq:gdes-basic yerine geçer.

::: proposition prop:gdes-gradient-mapping (İzdüşümlü gradyan yönteminin bir adımı) {lean="none: Mathlib has no results on the gradient mapping, and the proof needs a long chain of bounds"}
$f$, $\mathbb{R}^n$ üzerinde dışbükey ve L-pürüzsüz olsun. $t = 1/L$, $x \in C$, $G = G_t(x)$ ve $x^{+} = x - t G$ alalım. O zaman her $z \in C$ için şu eşitsizlik geçerlidir:
$$ f(x^{+}) \le f(z) + \langle G , x - z \rangle - \frac{t}{2} \lVert G \rVert^2 . $$ {#eq:gdes-key}
:::

::: proof
$g = \nabla f(x)$ olsun. @eq:cvxf-descent iniş lemması, $x^{+} - x = -tG$ ve $L t^2 = t$ ile şunu verir:
$$ f(x^{+}) \le f(x) - t \langle g , G \rangle + \frac{t}{2} \lVert G \rVert^2 . $$
@eq:cvxf-first-order içindeki $f(x) \le f(z) + \langle g , x - z \rangle$ dışbükeylik sınırını ekleyin. $x - z - tG = x^{+} - z$ olduğundan şu elde edilir:
$$ f(x^{+}) \le f(z) + \langle g , x^{+} - z \rangle + \frac{t}{2} \lVert G \rVert^2 . $$
Şimdi $x^{+} = P_C(x - tg)$ ve $(x - tg) - x^{+} = t (G - g)$ olduğundan @eq:cvxs-obtuse, $z \in C$ için $\langle g , x^{+} - z \rangle \le \langle G , x^{+} - z \rangle$ eşitsizliğini verir. Bunu son sınırda yerine koyun ve $\langle G , x^{+} - z \rangle = \langle G , x - z \rangle - t \lVert G \rVert^2$ eşitliğini kullanın.
:::

::: theorem thm:gdes-projected-rate (İzdüşümlü gradyan yönteminin hızı) {lean="none: Mathlib has no convergence rates for the projected gradient method"}
$f$, $\mathbb{R}^n$ üzerinde dışbükey ve L-pürüzsüz olsun. $x^*$, $f$'yi $C$ üzerinde minimize etsin ve $f^* = f(x^*)$ olsun. İzdüşümlü gradyan yöntemini $t = 1/L$ ile $x_0 \in C$ noktasından çalıştırın.

1. $f(x_k)$ değerleri artmaz ve $k \ge 1$ için şu eşitsizlik geçerlidir:
$$ f(x_k) - f^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$
2. $f$ ayrıca $\mu$-kuvvetli dışbükey ise şu eşitsizlik geçerlidir:
$$ \lVert x_k - x^* \rVert^2 \le \Big( 1 - \frac{\mu}{L} \Big)^k \lVert x_0 - x^* \rVert^2 . $$
:::

::: proof
1. @eq:gdes-key eşitsizliğini $x = x_j$ için uygulayın. O zaman $x^{+} = x_{j+1}$ ve $G = G_t(x_j)$ olur. $z = x_j$ ile $f(x_{j+1}) \le f(x_j) - \frac{t}{2} \lVert G \rVert^2$ çıkar, yani değerler artmaz. $z = x^*$ ile, $x_j - tG = x_{j+1}$ eşitliği kullanılarak karenin açılımından şu elde edilir:
$$ f(x_{j+1}) - f^* \le \langle G , x_j - x^* \rangle - \frac{t}{2} \lVert G \rVert^2 = \frac{L}{2} \Big( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 \Big) , $$
Bu, @eq:gdes-basic eşitsizliğidir. @thm:gdes-convex-rate ispatındaki gibi $j = 0, \dots, k - 1$ üzerinden toplayın: sağ taraf teleskopik olarak sadeleşip en çok $\frac{L}{2} \lVert x_0 - x^* \rVert^2$ olur, sol taraf ise en az $k \big( f(x_k) - f^* \big)$ olur.
2. Kuvvetli dışbükeylik @eq:gdes-key eşitsizliğine $-\frac{\mu}{2} \lVert x - z \rVert^2$ terimini ekler; aynı hesap $z = x^*$ ile $1 - \mu/L$ çarpanını verir (@exr:gdes-projected-rate-proof).
:::

Kısıtın bedeli adım başına bir izdüşümdür. `Projected`, @sec:gdes-practice kısmındaki durdurma testi için $\lVert G_t(x_k) \rVert$ değerini kaydeder.

## Bir üçgen üzerinde örnek

$C$, $x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeni olsun ve şu fonksiyonu alalım:
$$ f(x, y) = \frac12 \big( (x - 1)^2 + 4 (y - 0.8)^2 \big) . $$
Burada $L = 4$ ve $t = \frac14$ olur. $C$ üzerindeki minimum noktası $x^* = (0.36, 0.64)$'tür. Bu noktada $(-0.64, -0.64)$ gradyanı $x + y = 1$ kenarına diktir. $x_0 = (0, 0)$ noktasından adım $y_0 = (0.25, 0.8)$ verir. İzdüşüm onu kenar üzerindeki $x_1 = (0.225, 0.775)$ noktasına geri getirir ve yinelemeler bundan sonra kenarda kalır. Sonra $x_2 \approx (0.3094, 0.6906)$ ve $x_3 \approx (0.3410, 0.6590)$ olur. $k = 0, \dots, 3$ için $f(x_k) - f^*$ farkı $1.524$, $0.0456$, $6.41 \cdot 10^{-3}$, $9.0 \cdot 10^{-4}$ değerlerini alır (`TestProjectedTriangle`). Kenar boyunca $f$'nin eğriliği $\frac52$'dir. Bu yüzden $x^*$'a olan uzaklık her adımda $1 - \frac52 t = \frac38$ çarpanıyla küçülür ve bu, madde 2'deki çarpandan daha hızlıdır (@fig:gdes-projected).

::: figure fig:gdes-projected {fig=c4-gdes-projected width=0.95}
$C$ üçgeni üzerinde $t = \frac14$ ile izdüşümlü gradyan yöntemi. (a) $f$'nin düzey kümeleri; $f^*$ düzeyi $C$'ye $x^*$ noktasında değer. Kesikli ok $x_0$'dan $y_0$'a giden adımdır, sürekli doğru parçası $x_1$'e geri götüren izdüşümdür. (b) Kenara yakınken her adım kenardan $y_k$ noktasına çıkar ve izdüşüm dik açıyla geri döner.
:::

$f(x) = \frac12 \lVert Ax - b \rVert^2$ ve $C = \{ x \ge 0 \}$ ile yöntem, negatif olmayan en küçük kareler problemini yalnızca $A$ ve $A^{\mathsf T}$ ile çarpımlar kullanarak çözer; oysa Lawson ve Hanson yönteminin (@alg:cvxs-nnls-cone) her adımı bir en küçük kareler problemi çözer [@lawson1974].

## Frank-Wolfe yöntemi

İzdüşüm pahalı olduğunda, $C$ üzerindeki bir doğrusal problem çoğu zaman ucuzdur. M. Frank ve P. Wolfe 1956'da yalnızca bu tür problemleri kullanan bir yöntem önerdi [@frank1956]. Kompakt ve dışbükey bir $C$ için **Frank-Wolfe yöntemi** (Frank-Wolfe method), diğer adıyla koşullu gradyan yöntemi, $x_0 \in C$ noktasından başlar ve şu adımları atar:
$$ s_k \in \operatorname*{arg\,min}_{s \in C} \, \langle \nabla f(x_k) , s \rangle , \qquad x_{k+1} = x_k + \gamma_k (s_k - x_k) , \qquad \gamma_k = \frac{2}{k + 2} . $$ {#eq:gdes-frank-wolfe}
$x_{k+1}$ noktası $C$ içinde kalır. Standart simpleks üzerinde $s_k$, gradyanın en küçük elemanına karşılık gelen $e_j$ köşesidir.

::: algorithm alg:gdes-frank-wolfe (Simpleks üzerinde Frank-Wolfe yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $\mathbb{R}^n$'nin standart simpleksinde bir $x_0$ başlangıç noktası ve bir $N$ adım sayısı.
1. $x = x_0$ olsun
2. $k = 0, 1, \dots, N - 1$ için:
3. | $g = \nabla f(x)$ olsun ve $g_j = \min_i g_i$ olacak şekilde $j$ seçin
4. | $\gamma = 2/(k + 2)$ olsun ve $\langle g , x \rangle - g_j$ boşluğunu kaydedin
5. | $x = (1 - \gamma) x + \gamma e_j$ olsun
6. $x$ ve kaydı döndürün
:::

Paketteki `FrankWolfe` fonksiyonu algoritmayı izler:

```go file=examples/C4/gradient/gradient.go region=frank-wolfe
j := 0
for i := range g {
    if g[i] < g[j] {
        j = i // the vertex e_j minimizes <g, s> over the simplex
    }
}
gamma := 2 / float64(k+2)
gap := convex.Dot(g, x) - g[j] // <g, x − e_j>
for i := range x {
    x[i] *= 1 - gamma // x_{k+1} = (1 − γ) x_k + γ e_j
}
x[j] += gamma
```

Burada $x^*$, $f$'yi $C$ üzerinde minimize eder ve $f^* = f(x^*)$ olur. $\langle \nabla f(x_k) , x_k - s_k \rangle$ Frank-Wolfe boşluğu ek bir maliyet getirmez ve dışbükeylik ile $s_k$ seçimi gereğince hatayı sınırlar:
$$ f(x_k) - f^* \le \langle \nabla f(x_k) , x_k - x^* \rangle \le \langle \nabla f(x_k) , x_k - s_k \rangle . $$ {#eq:gdes-fw-gap}

::: proposition prop:gdes-frank-wolfe (Frank-Wolfe yönteminin hızı) {lean="none: Mathlib has no convergence rate for the Frank Wolfe method"}
$C$, çapı $D = \max_{x, y \in C} \lVert x - y \rVert$ olan kompakt ve dışbükey bir küme olsun. $f$ dışbükey ve L-pürüzsüz olsun ve $f^* = \min_C f$ olsun. @eq:gdes-frank-wolfe Frank-Wolfe yöntemi $k \ge 1$ için şunu sağlar:
$$ f(x_k) - f^* \le \frac{2 L D^2}{k + 2} . $$
:::

::: proof
$h_k = f(x_k) - f^*$ olsun. @eq:cvxf-descent iniş lemması, $x_{k+1} - x_k = \gamma_k (s_k - x_k)$ ve $\lVert s_k - x_k \rVert \le D$ ile şunu verir:
$$ f(x_{k+1}) \le f(x_k) - \gamma_k \langle \nabla f(x_k) , x_k - s_k \rangle + \frac{L D^2}{2} \gamma_k^2 . $$
@eq:gdes-fw-gap gereğince iç çarpım en az $h_k$'dir; bu yüzden $h_{k+1} \le (1 - \gamma_k) h_k + \frac{L D^2}{2} \gamma_k^2$ olur. $k = 0$ için adım $\gamma_0 = 1$'dir, yani $h_1 \le \frac{L D^2}{2} \le \frac{2 L D^2}{3}$. Bir $k \ge 1$ için $h_k \le 2 L D^2/(k + 2)$ ise $\gamma_k = 2/(k + 2)$ ile şu elde edilir:
$$ h_{k+1} \le \frac{k}{k + 2} \cdot \frac{2 L D^2}{k + 2} + \frac{2 L D^2}{(k + 2)^2} = 2 L D^2 \, \frac{k + 1}{(k + 2)^2} \le \frac{2 L D^2}{k + 3} , $$
Çünkü $(k + 1)(k + 3) = (k + 2)^2 - 1$ olur. $k$ üzerinden tümevarım iddiayı verir.
:::

Hız kuvvetli dışbükeylik altında iyileşmez, ama her adım ucuzdur [@beck2017]. `TestFrankWolfe`, üçgeni $\mathbb{R}^3$ içindeki simpleks olarak yazar ve $(0, 0)$ köşesinden başlar. İlk adım $x_1 = (0, 1)$ köşesine gider; sonra yinelemeler kenar boyunca sıçrar: $x_2 = (\frac23, \frac13)$, $x_3 = (\frac13, \frac23)$, $x_4 = (\frac35, \frac25)$. $L = 4$ ve $D^2 = 2$ ile sınır $16/(k + 2)$ olur. Hata $k = 3$ için $1.78 \cdot 10^{-3}$, $k = 4$ için ise $0.144$ olur, yani monoton değildir; $k = 100$ için $3.4 \cdot 10^{-4}$ olur (@fig:gdes-frank-wolfe).

::: figure fig:gdes-frank-wolfe {fig=c4-gdes-frank-wolfe width=0.95}
@fig:gdes-projected içindeki problemde Frank-Wolfe yöntemi. (a) Yinelemeler kenar boyunca sırayla iki köşeye doğru sıçrar ve $x^*$'a gittikçe yaklaşır. Sıçramalar üst üste binmesin diye kenarın iki yanında yaylar olarak çizilmiştir. (b) Logaritmik ölçeklerde: $f(x_k) - f^*$ hatası, onun üstündeki Frank-Wolfe boşluğu ve $16/(k + 2)$ sınırı.
:::

::: check chk:gdes-projected
$C = \{ x \in \mathbb{R} : x \ge 0 \}$ ve $f(x) = \frac12 (x + 1)^2$ olsun; yani $L = 1$ ve $t = 1$. $f$'nin $C$ üzerindeki $x^*$ minimum noktasını ve $f'(x^*)$ değerini bulun. $G_1(x)$ gradyan dönüşümünü $x = 0$ ve $x = 2$ için hesaplayın ve $f'(x)$ ile karşılaştırın.
:::
