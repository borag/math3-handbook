---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/04-l2-regularity/exercises.md
source_hash: "d88818cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U$, $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir ve $D_k^h$, @eq:edq-quotient fark bölümüdür.

::: exercise exr:edq-square-root {level=1}
$h > 0$ için, $\mathbb{R}$ üzerindeki $u(x) = x |x|$'in $D^h u$ fark bölümünü hesaplayın. Bunun $2 |x|$'e düzgün yakınsadığını gösterin. $u$'nun zayıf anlamda ikinci türevi nedir?
:::

::: exercise exr:edq-angles {level=1}
$s$, @eq:edq-corner köşe fonksiyonu olsun. Hangi $\omega$ açıları için $\nabla s$, $S_\omega$'nın kapanışı üzerinde süreklidir? Hangi açılar için $s \in H^3(S_\omega)$'dır? $s$'nin bir polinom olduğu açıları unutmayın.
:::

::: exercise exr:edq-saddle {level=1}
Düzlemde $u = x_1^2 - x_2^2$, $A = I$, $f = 0$, $m = 0$, $\rho = r$ ve $R = 2r$ için @eq:edq-caccioppoli eşitsizliğinin iki tarafını da hesaplayın. Sağ taraf solun kaç katıdır?
:::

::: exercise exr:edq-line {level=1}
$f \in L^2(0, 1)$ olsun ve $u \in H_0^1(0, 1)$, $-u'' = f$'nin zayıf çözümü olsun. $u' \in H^1(0, 1)$ olduğunu doğrudan zayıf türevin tanımından gösterin. Sonra $f(x) = x^{-1/4}$ için $u$'yu bulun ve $u \in C^2[0, 1]$ olup olmadığına karar verin.
:::

::: exercise exr:edq-fourier {level=2}
@prop:edq-quotients önermesinin 2. maddesini $U = \mathbb{R}^n$ ve $p = 2$ için Fourier dönüşümüyle ispatlayın. Sınırı yalnızca bir $h_j \to 0$ dizisi için varsayın. Ayrıca $\partial_k u \in L^2(\mathbb{R}^n)$ ise $h \to 0$ iken $\lVert D_k^h u \rVert \to \lVert \partial_k u \rVert$ olduğunu gösterin.
:::

::: exercise exr:edq-rectangle {level=2}
$U = (0, a) \times (0, b)$ olsun. Her $u \in H^2(U) \cap H_0^1(U)$ için $\int_U |D^2 u|^2 \, dx = \int_U (\Delta u)^2 \, dx$ olduğunu ispatlayın. Önce sinüs çarpımlarının sonlu bir toplamını alın.
:::

::: exercise exr:edq-liouville {level=2}
$u$, $\mathbb{R}^n$ üzerinde sınırlı bir harmonik fonksiyon olsun. $u$'nun sabit olduğunu göstermek için Caccioppoli eşitsizliğini $u$ ve türevleri için kullanın.
:::

::: exercise exr:edq-lipschitz-wall {level=2}
$(0, 1)$ üzerinde $-(a u')' = 0$'ı $u(0) = 0$, $u(1) = 1$ ve $a(x) = 1 + |x - \frac12|$ ile çözün. $u \in H^2(0, 1)$ olduğunu, $u$'nun $C^2$ sınıfından olmadığını ve $u \notin H^3(0, 1)$ olduğunu gösterin. Bu örnek, bu bölümün hangi teoremini tamamlar?
:::

::: exercise exr:edq-neumann {level=2}
$U = \{ x_n > 0 \}$ ve $f \in L^2(U)$ olsun ve $u \in H^1(U)$, her $v \in H^1(U)$ için $\int_U (\nabla u \cdot \nabla v + uv) \, dx = \int_U f v \, dx$'i sağlasın.

1. $l < n$ için $v = -D_l^{-h} D_l^h u$ ile test edin ve $\lVert \partial_l \nabla u \rVert \le \lVert f \rVert$ olduğunu gösterin.
2. $u \in H^2(U)$ olduğunu ve izler anlamında $\partial U$ üzerinde $\partial_n u = 0$ olduğunu gösterin.
:::

::: exercise exr:edq-hole {level=3}
$n \ge 2$ olsun, $A$, $B_R$ üzerinde @eq:ewk-elliptic koşulunu sağlasın ve $u \in H^1(B_R)$, $-\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümü olsun. $A$ matrisi yalnızca ölçülebilirdir.

1. $2\rho \le R$ için $\int_{B_\rho} |\nabla u|^2 \, dx \le C_1 \int_{B_{2\rho} \setminus B_\rho} |\nabla u|^2 \, dx$ olan ve yalnızca $n$'ye, $a_0$'a ve $a_1$'e bağlı bir $C_1$ sabitinin var olduğunu gösterin.
2. İki tarafa da $C_1 \int_{B_\rho} |\nabla u|^2 \, dx$ ekleyin (“deliği doldurun”). Şunu sağlayan bir $C$ ve bir $\alpha > 0$ olduğu sonucunu çıkarın:
$$ \int_{B_r} |\nabla u|^2 \, dx \le C \Big( \frac rR \Big)^{2\alpha} \int_{B_R} |\nabla u|^2 \, dx \qquad (0 < r \le R) . $$
:::

::: exercise exr:edq-curvature-neumann {level=3}
$U \subset \mathbb{R}^2$ sınırlı ve sınırı $C^2$ sınıfından olsun ve $v$, $\bar U$ üzerinde $C^3$ sınıfından ve $\partial U$ üzerinde $\partial_\nu v = 0$ olsun. @eq:edq-curvature eşitliğinin, $\partial_\nu v$'nin yerine $\partial_\tau v$ teğet türevi konunca geçerli olduğunu gösterin. Dışbükey bölgelerde Neumann problemi için bundan ne çıkar?
:::

::: exercise exr:edq-mixed {level=3}
Bir $S_\omega$ diliminin köşesinde, $\theta = 0$ kenarı üzerinde $u = 0$ ve $\theta = \omega$ kenarı üzerinde $\partial_\nu u = 0$ olsun. Bu koşullarla ve en küçük $\beta > 0$ ile $r^\beta g(\theta)$ harmonik fonksiyonunu bulun. Hangi $\omega$ için $H^2(S_\omega)$'dadır? Koşulun bir türden ötekine değiştiği düz bir kenarda ($\omega = \pi$) ne olur?
:::

::: exercise exr:edq-drift {level=3}
$b$ ölçülebilir ve $B_R$ yuvarında $|b| \le M$ olsun ve $u \in H^1(B_R)$, $-\Delta u + b \cdot \nabla u = 0$'ın bir zayıf çözümü olsun. Yalnızca $n$'ye bağlı bir $C$ sabitiyle
$$ \int_{B_{R/2}} |D^2 u|^2 \, dx \le C \Big( M^2 + \frac{1}{R^2} \Big) \int_{B_R} |\nabla u|^2 \, dx $$
olduğunu gösterin. @thm:edq-interior teoremini yalnızca ikinci türevlerin var olması için, sınır için ise @lem:ewk-hessian lemmasını kullanın. Sonra $1$ boyutta, iç yuvarda $u \notin H^3$ olan bir örnek verin.
:::

::: exercise exr:edq-plate {level=3}
$U$ sınırlı, $f \in L^2(U)$ olsun ve $u \in H_0^2(U)$, ankastre levha için $\Delta^2 u = f$'nin zayıf çözümü olsun (@prop:ewk-plate). Her $V \Subset U$ için $u \in H^4(V)$ olduğunu gösterin. Önce, yalnızca $L^2(U)$'da olan $w = \Delta u$'yu ele alın ve onu yumuşatın.
:::

::: exercise exr:edq-nirenberg {level=4 source=nirenberg1955}
Nirenberg fark bölümlerini, mertebesi herhangi bir $2m$ çift sayısı olan denklemler için kullandı. $W$ sınırlı ve açık olsun ve $|\alpha| = |\gamma| = m$ için $a_{\alpha\gamma}$, $\mathbb{R}^n$ üzerinde sınırlı ve Lipschitz olsun. $a(u, v) = \sum_{\alpha, \gamma} \int a_{\alpha\gamma} \, \partial^\alpha u \, \partial^\gamma v \, dx$ koyun ve $c_0 > 0$ ile, her $v \in H_0^m(W)$ için $a(v, v) \ge c_0 \lVert v \rVert_{H^m}^2 - C_0 \lVert v \rVert^2$ Gårding eşitsizliğini varsayın. $f \in L^2(W)$ olsun ve $u \in H^m(W)$, her $v \in H_0^m(W)$ için $a(u, v) = \int_W f v \, dx$'i sağlasın.

1. $\zeta \in C_c^\infty(W)$ ve $w = \zeta u$ olsun. $K = C ( \lVert u \rVert_{H^m(W)} + \lVert f \rVert_{L^2(W)} )$ olmak üzere, her $v \in H_0^m(W)$ için $|a(w, v)| \le K \lVert v \rVert_{H^{m-1}}$ olduğunu gösterin.
2. $v = D_k^{-h} D_k^h w$ ile test edin ve $\lVert D_k^h w \rVert_{H^m}$'yi $h$'ye bağlı olmayan bir sabitle sınırlayın.
3. Her $V \Subset W$ için $u \in H^{m+1}(V)$ olduğu sonucunu çıkarın.
:::

::: exercise exr:edq-polygon {level=4 source=grisvard1985}
Bu, Grisvard'ın çokgenler için teorisinin ilk adımıdır. $\pi < \omega < 2\pi$ ve $\alpha = \frac\pi\omega$ olsun. $f \in L^2(S_\omega)$ olsun ve $u \in H_0^1(S_\omega)$, $-\Delta u = f$'nin zayıf çözümü olsun. $r > \frac12$ için $u = 0$ olduğunu varsayın. $u - c \, s \in H^2(S_\omega)$ olan bir $c$ sayısının var olduğunu gösterin.

1. $\beta_j = j\alpha$ olsun ve $u = \sum_j u_j(r) \sin \beta_j \theta$ açılımını yapın, $f$'yi de aynı biçimde açın. $r = e^t$, $u_j = r y_j$ ve $g_j = r f_j$ koyun. $\big( (\partial_t + 1)^2 - \beta_j^2 \big) y_j = -g_j$ olduğunu gösterin.
2. $\beta_j^2 \tilde y_j$, $\beta_j \tilde y_j'$ ve $\tilde y_j''$ için $L^2(\mathbb{R})$'de $j$'ye bağlı olmayan sınırlarla birlikte bir $\tilde y_j \in L^2(\mathbb{R})$ çözümü bulmak için $t$'ye göre Fourier dönüşümünü kullanın.
3. $j \ge 2$ için $\tilde y_j = y_j$ olduğunu gösterin. $j = 1$ için farklı olan nedir?
:::

::: exercise exr:edq-grading {level=2 compute=true}
1. L biçimli bölgenin köşesindeki $\alpha$ üssünü, @ex:edq-rates örneğindeki düzgün ağların enerji hatalarından bulun.
2. $1 < g < \frac32$ için @eq:edq-graded ifadesinden enerji normunda hangi mertebeyi beklersiniz? `examples/N11/regularity` içindeki fonksiyonlarla $g = 1.25$ ve $g = 1.5$ için hataları hesaplayın ve karşılaştırın.
:::

::: exercise exr:edq-lean-parts {level=2 lean=true}
@eq:edq-parts kuralını tam sayılar üzerinde, $1$ adımıyla, Lean'de ispatlayın. $v \colon \mathbb{Z} \to \mathbb{R}$ sonlu bir kümenin dışında $0$ ise her $u \colon \mathbb{Z} \to \mathbb{R}$ için $\sum_x u(x) ( v(x + 1) - v(x) ) = \sum_x v(x) ( u(x - 1) - u(x) )$'tir. `finsum` kullanın.
:::

## Konuşalım

- Her noktada tek bir sayı, yani Laplasyen, bütün ikinci türevleri denetlemeye neden yeter, ama neden yalnızca ortalamada?
- @thm:edq-interior teoreminin ispatının hangi adımları dalga denklemi için, hangileri ısı denklemi için bozulur?
- Bir mühendis şöyle diyor: “Hata yeterince küçük olana dek ağı her yerde inceltirim.” Bu ne zaman bir israftır ve hesaplanan sayılardan bu nasıl görülür?
- Proje: lastik ya da kumaş bir tabakadan bir L kesin ve iki ucundan çekin. İlk kıvrımlar ya da çatlaklar nerede ortaya çıkar? Bunu yuvarlatılmış bir iç köşeyle yineleyin.
