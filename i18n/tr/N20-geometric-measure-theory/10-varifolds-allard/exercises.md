---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/10-varifolds-allard/exercises.md
source_hash: "d700a161"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alıştırma başka bir şey söylemedikçe bütün varifoldlar bir $U \subset \mathbb{R}^n$ açık kümesindedir ve boyutları $m$'dir.

::: exercise exr:vrfd-position {level=1}
$X(y) = y$ alanı için ve $A$ bir matris olmak üzere $X(y) = Ay$ için $\operatorname{div}_S X$'i bulun.
:::

::: exercise exr:vrfd-segment {level=1}
@eq:vrfd-segment eşitliğini, @prop:vrfd-smooth kullanmadan, @eq:vrfd-delta eşitliğinden ispatlayın.
:::

::: exercise exr:vrfd-five-rays {level=1}
Düzlemde $0$'dan çıkan beş ışının yönleri $e_1$, $\pm e_2$ ve $\frac{1}{\sqrt2}(-1, \pm 1)$'dir. Son dördünün ağırlığı $1$'dir. Varifold durağan ise ilk ışının ağırlığı ne olmalıdır? Varifoldun $0$ noktasındaki yoğunluğu nedir?
:::

::: exercise exr:vrfd-cone-density {level=1}
$M \subset \mathbb{R}^3$, yarı açıklığı $\beta \in (0, 90°)$ olan $\{ x_3 = |x| \cos \beta \}$ konisi olsun. $\mathbf{v}(M)$'nin $0$ noktasındaki yoğunluğunu bulun. $\mathbf{v}(M)$ durağan mıdır?
:::

::: exercise exr:vrfd-line {level=2}
$m = n = 1$ olsun ve $V$, $U$ aralığında durağan bir varifold olsun. $V = 0$ olduğunu ya da bir $c > 0$ sabitiyle $V = \mathbf{v}(U, c)$ olduğunu gösterin.
:::

::: exercise exr:vrfd-far-line {level=2}
$V$, $\mathbb{R}^2$ içinde $x$'e uzaklığı $d > 0$ olan bir doğru olsun. @thm:vrfd-monotonicity içindeki kesin formülün iki tarafını da $\rho < d < \sigma$ için hesaplayın.
:::

::: exercise exr:vrfd-no-compact {level=2}
$\mathbb{R}^n$ içinde durağan bir $V \ne 0$ varifoldunun desteğinin kompakt olmadığını gösterin.
:::

::: exercise exr:vrfd-hull {level=2}
$V$, $\mathbb{R}^n$ içinde kompakt destekli bir varifold ve desteği $M$ olsun. $K$ da $V$'nin $\mathbb{R}^n \setminus K$ içinde durağan olduğu kompakt bir küme olsun. $M$'nin $K$'nin dışbükey örtüsünün içinde kaldığını gösterin. Bu örtünün, $K$'yi içeren bütün kapalı yuvarların kesişimi olduğunu kullanın.
:::

::: exercise exr:vrfd-sphere {level=2}
@eq:vrfd-smooth-curvature eşitliğinden yararlanarak $\mathbb{R}^n$ içindeki $R$ yarıçaplı küre için $\vec H$'yi bulun. Sabiti $X(y) = y$ alanıyla kontrol edin.
:::

::: exercise exr:vrfd-many-planes {level=2}
$k \ge 1$ için $V_k$, $\mathbb{R}^3$ içindeki $\{ x_3 = \frac ik \}$ düzlemlerinin, $1 \le i \le k$, her biri $\frac1k$ katlılığıyla alınan toplamı olsun. $V$ limitini bulun. Bu limit durağan mıdır, doğrultulabilir midir? Bu neden @thm:vrfd-rectifiability ve @thm:vrfd-integral-compactness ile çelişmez?
:::

::: exercise exr:vrfd-union {level=2}
İki durağan varifoldun toplamının durağan olduğunu gösterin. $\mathbf{v}(M_1)$ ve $\mathbf{v}(M_2)$ durağan olsun. $\mathbf{v}(M_1 \cup M_2)$ durağan mıdır? Bir ispat ya da bir örnek verin.
:::

::: exercise exr:vrfd-minimal-equation {level=2}
$u$, bir $B(0, r) \subset \mathbb{R}^m$ yuvarı üzerinde $\operatorname{div} \frac{\nabla u}{W} = 0$ koşulunu sağlayan bir $C^2$ fonksiyonu olsun; burada $W = \sqrt{1 + |\nabla u|^2}$'dir. $\varphi \in C_c^1(B(0, r))$ için ve her $c$ sayısı için şunu gösterin:
$$ \int \varphi^2 \frac{|\nabla u|^2}{W} \, dx \le 4 \int |\nabla \varphi|^2 \, \frac{(u - c)^2}{W} \, dx . $$
:::

::: exercise exr:vrfd-best-plane {level=2}
$Q = \int_{B(x, r) \times \mathbf{G}(n, m)} P_S \, dV$ olsun. $T$, $Q$'nun en büyük $m$ özdeğerine ait özvektörlerle gerildiğinde $E(x, r, T)$'nin en küçük olduğunu gösterin. $x$'ten çıkan ve aralarındaki açılar $120°$ olan üç doğru parçası için en küçük fazlalığı hesaplayın.
:::

::: exercise exr:vrfd-rectangle {level=2 compute=true}
Bir dikdörtgenin dört köşesi verilsin; dikdörtgenin genişliği $w$, yüksekliği $1$'dir. @alg:vrfd-gradient algoritmasını @fig:vrfd-network içindeki iki hücre listesiyle de kullanın. $w = 1.5$ için uzunlukları bulun. Hangi $w$ değerleri için her iki ağ da vardır ve hangisi daha kısadır?
:::

::: exercise exr:vrfd-isoperimetric {level=3}
$M$, $\vec H = 0$ ve $\partial M \subset \partial B(0, R)$ koşullarını sağlayan, sınırı olan, kompakt bir $C^2$ altmanifold olsun ve $M \subset \overline{B}(0, R)$ olsun. $A = \mathcal{H}^m(M)$ ve $L = \mathcal{H}^{m-1}(\partial M)$ olsun.

1. $A \le \frac Rm L$ olduğunu gösterin. Eşitlik ne zaman geçerlidir?
2. $0 \in M$ olsun. $L \ge m \, \omega_m^{1/m} A^{(m-1)/m}$ olduğunu, yani $m$ boyutlu yuvarın izoperimetrik eşitsizliğini gösterin.
:::

::: exercise exr:vrfd-lean {level=3 lean=true}
$u, v, w$, gerçek bir iç çarpım uzayında $u + v + w = 0$ koşulunu sağlayan birim vektörler olsun. $u \cdot v = -\frac12$ olduğunu Lean'de ispatlayın. Demek ki açı $120°$'dir.
:::

::: exercise exr:vrfd-density-limit {level=3}
$U$ içinde $V_j \to V$ olsun, hepsinin ortalama eğriliği $\Lambda$ ile sınırlı olsun ve $U$ içinde $x_j \to x$ olsun. $\limsup_j \Theta^m(\lVert V_j \rVert, x_j) \le \Theta^m(\lVert V \rVert, x)$ olduğunu gösterin. Eşitsizliğin kesin olduğu bir örnek verin.
:::

::: exercise exr:vrfd-harmonic-decay {level=4 source=simon1983a}
$h$, $\mathbb{R}^m$'nin kapalı birim yuvarının bir komşuluğunda harmonik olsun ve $l(z) = h(0) + \nabla h(0) \cdot z$ olsun. $0 < \theta < 1$ için şunu gösterin:
$$ \theta^{-m} \int_{B(0, \theta)} |\nabla h - \nabla l|^2 \, dz \le \theta^2 \int_{B(0, 1)} |\nabla h - \nabla l|^2 \, dz , $$ {#eq:vrfd-best-decay}
ayrıca eşitliğin ancak ve ancak $h$, derecesi en çok $2$ olan bir polinom ise geçerli olduğunu gösterin. Bu, @thm:vrfd-decay içindeki üs hakkında ne söyler?
:::

## Konuşalım

1. Sonlu çevreli bir küme, bir akım ve bir varifold, üçü de bir sabun baloncuğunu betimleyebilir. Her biri neyi unutur?
2. @thm:vrfd-allard içindeki $\delta$ sabiti çelişkiyle ispatlardan gelir. Bir bilgisayar, verilen bir yüzeyin pürüzsüz olduğunu kontrol etmek için bu teoremi kullanabilir mi?
3. Denge, birinci mertebeden bir koşuldur. Bu bölümün hangi resimleri dengededir ama en küçük uzunluğa sahip değildir?

Proje: telden çerçeveler bükün, örneğin bir küp ve bir prizma, ve bunları sabunlu suya daldırın. Üç zarın buluştuğu ayrıtların fotoğraflarını çekin ve açıları ölçün. Sonra çerçevelerden birini bir üçgen listesi olarak kurun ve zarı @alg:vrfd-gradient algoritmasına buldurun.
