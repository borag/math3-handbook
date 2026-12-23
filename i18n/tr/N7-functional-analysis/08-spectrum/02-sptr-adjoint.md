---
title: "Eşlenikler"
source: content/N7-functional-analysis/08-spectrum/02-sptr-adjoint.md
source_hash: "4dac7a55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2'de, sonlu boyutlu iç çarpım uzayları arasındaki bir doğrusal dönüşümün eşleniği, bir fonksiyonelin Riesz vektöründen gelir (@thm:cip-adjoint-exists). Aynı kuruluş, Riesz vektörünün yerine Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) konarak Hilbert uzayları arasındaki sınırlı bir operatör için de işler. Bu kısımda $H_1$ ve $H_2$ karmaşık Hilbert uzaylarıdır.

## Hilbert uzayı eşleniği

$T \in B(H_1, H_2)$ ve $y \in H_2$ olsun. $H_1$ üzerindeki $x \mapsto \langle y, T x \rangle$ fonksiyoneli doğrusaldır ve $|\langle y, T x \rangle| \le \lVert y \rVert \lVert T \rVert \lVert x \rVert$ olduğundan sınırlıdır.

::: definition def:sptr-hilbert-adjoint (Hilbert uzayı eşleniği)
$T \in B(H_1, H_2)$ olsun. Her $y \in H_2$ için $T^* y$, $H_1$'in şu koşulu sağlayan tek vektörü olsun:
$$ \langle T^* y, x \rangle = \langle y, T x \rangle \quad \text{şu uzaydaki her vektör için: } x \in H_1 , $$ {#eq:sptr-adjoint}
bu vektör @thm:hilb-riesz-frechet gereğince vardır. $T^* \colon H_2 \to H_1$ dönüşümüne $T$'nin **Hilbert uzayı eşleniği** (Hilbert space adjoint) denir.
:::

::: lean def:sptr-hilbert-adjoint
:::

@eq:sptr-adjoint eşitliğinin karmaşık eşleniği, yuvaları yer değiştirmiş aynı kuralı verir: $\langle x, T^* y \rangle = \langle T x, y \rangle$. $T^* y$'nin tekliği gereğince, $T^*$'ın yerinde @eq:sptr-adjoint eşitliğini sağlayan bir operatör $T^*$'a eşittir.

::: theorem thm:sptr-adjoint (Eşleniğin özellikleri)
$T, T_1, T_2$, aşağıdaki toplam ve çarpımların tanımlı olduğu sınırlı operatörler ve $c \in \mathbb{C}$ olsun.

1. $T^*$ doğrusal ve sınırlıdır ve $\lVert T^* \rVert = \lVert T \rVert$ olur.
2. $(T^*)^* = T$.
3. $(T_1 + T_2)^* = T_1^* + T_2^*$, $(c T)^* = \overline{c} \, T^*$, $(T_1 T_2)^* = T_2^* T_1^*$ ve $I^* = I$.
4. $\lVert T^* T \rVert = \lVert T \rVert^2$.
5. $T \in B(H_1, H_2)$ birebir örten ve tersi sınırlı ise $T^*$ da öyledir ve $(T^*)^{-1} = (T^{-1})^*$ olur.
:::

::: proof
$T^*$'ın doğrusallığı ve 3. maddenin kuralları, A2'deki gibi (@eq:cip-adjoint-rules), @eq:sptr-adjoint içindeki teklikten çıkar. Örneğin $\langle y, T_1 T_2 x \rangle = \langle T_1^* y, T_2 x \rangle = \langle T_2^* T_1^* y, x \rangle$ olur, dolayısıyla $T_2^* T_1^*$, $(T_1 T_2)^*$'ı tanımlayan kuralı sağlar.

Madde 1 için $y \in H_2$ alın. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lVert T^* y \rVert^2 = \langle T^* y, T^* y \rangle = \langle y, T T^* y \rangle \le \lVert y \rVert \lVert T \rVert \lVert T^* y \rVert . $$
Demek ki $\lVert T^* y \rVert \le \lVert T \rVert \lVert y \rVert$ ve $\lVert T^* \rVert \le \lVert T \rVert$ olur. Madde 2 için, yuvaları yer değiştirmiş $\langle T x, y \rangle = \langle x, T^* y \rangle$ kuralı, $T$'nin $(T^*)^*$'ı tanımlayan kuralı sağladığını söyler. O zaman $T^*$'a uygulanan 1. madde $\lVert T \rVert = \lVert T^{**} \rVert \le \lVert T^* \rVert$ verir.

Madde 4 için $\lVert T^* T \rVert \le \lVert T^* \rVert \lVert T \rVert = \lVert T \rVert^2$ olur. Tersine, her $x \in H_1$ için şu geçerlidir:
$$ \lVert T x \rVert^2 = \langle T x, T x \rangle = \langle T^* T x, x \rangle \le \lVert T^* T \rVert \lVert x \rVert^2 , $$
dolayısıyla $\lVert T \rVert^2 \le \lVert T^* T \rVert$ olur. Madde 5 için, 3. madde $T^* (T^{-1})^* = (T^{-1} T)^* = I$ ve $(T^{-1})^* T^* = (T T^{-1})^* = I$ verir.
:::

::: lean thm:sptr-adjoint
:::

Madde 4, normu çarpıma ve eşleniğe bağlar. Kısım 8.6 onu normal bir operatörün spektral yarıçapını bulmak için kullanır.

## Dört operatörün eşlenikleri

$\ell^2$ üzerindeki $S$ sağa kaydırmasının eşleniği, Bölüm 3'ün $S^*$'ı, yani sola kaydırmadır. $x, y \in \ell^2$ için şunlar geçerlidir:
$$ \langle y, S x \rangle = \sum_{k \ge 1} \overline{y_{k+1}} \, x_k = \langle S^* y, x \rangle , \qquad S^* y = (y_2, y_3, \ldots) . $$
$x$ gerçek olduğundan $M$ çarpma operatörü $\langle g, M f \rangle = \int_0^1 \overline{g(x)} \, x f(x) \, dx = \langle M g, f \rangle$ eşitliğini sağlar. Demek ki $M^* = M$'dir.

::: example ex:sptr-volterra-adjoint ($V$ operatörünün eşleniği)
$f, g \in L^2[0, 1]$ olsun. $\int_0^1 \!\! \int_0^1 |g(x)| |f(y)| \, dy \, dx = \lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$ olduğundan $\overline{g(x)} f(y)$ fonksiyonu $y < x$ üçgeni üzerinde integrallenebilirdir. Fubini teoremi gereğince şu geçerlidir:
$$ \langle g, V f \rangle = \int_0^1 \overline{g(x)} \int_0^x f(y) \, dy \, dx = \int_0^1 \Big( \overline{\int_y^1 g(x) \, dx} \Big) f(y) \, dy . $$
Demek ki $(V^* g)(y) = \int_y^1 g(x) \, dx$, yani $g$'nin $y$'den $1$'e integralidir. Aynı biçimde, $K$'nin $\min(x, y) - x y$ çekirdeği gerçek ve simetriktir ve $K^* = K$'dir.
:::

Bölüm 3, $V^* V$ operatörünün ele alınacağına söz vermişti. $f(x) = \cos(\pi x/2)$ için şunlar geçerlidir:
$$ V f(x) = \frac{2}{\pi} \sin \frac{\pi x}{2} , \qquad V^* V f(y) = \frac{2}{\pi} \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac{4}{\pi^2} \cos \frac{\pi y}{2} . $$
Demek ki $\cos(\pi x/2)$, $V^* V$'nin $4/\pi^2$ özdeğerli bir özfonksiyonudur. @thm:sptr-adjoint teoreminin 4. maddesi gereğince $\lVert V \rVert^2 = \lVert V^* V \rVert \ge 4/\pi^2$ olur. @ex:bop-volterra-norm ile birlikte, kesin olarak $\lVert V^* V \rVert = 4/\pi^2$'dir.

## Çekirdekler ve görüntü kümeleri

Eşlenik, $T$'nin görüntü kümesi üzerine soruları $T^*$'ın çekirdeği üzerine, çoğu zaman daha kolay olan sorulara dönüştürür.

::: proposition prop:sptr-kernel-range (Çekirdek ve görüntü kümesi)
$T \in B(H_1, H_2)$ olsun. O zaman şunlar geçerlidir:
$$ \ker T^* = T(H_1)^\perp , \qquad \overline{T(H_1)} = (\ker T^*)^\perp . $$
$T$ ile $T^*$ yer değiştirince de aynısı geçerlidir: $\ker T = T^*(H_2)^\perp$ ve $\overline{T^*(H_2)} = (\ker T)^\perp$.
:::

::: proof
Bir $y \in H_2$ vektörü, ancak ve ancak her $x \in H_1$ için $\langle T^* y, x \rangle = 0$ ise $\ker T^*$ içindedir. @eq:sptr-adjoint gereğince bu, her $x$ için $\langle y, T x \rangle = 0$ olduğunu, yani $y \in T(H_1)^\perp$ olduğunu söyler. İki yanın ortogonal tümleyenini alın. @prop:hilb-perp-perp gereğince $(T(H_1)^\perp)^\perp$, $T(H_1)$'in kapanışıdır. $T^{**} = T$ olduğundan son iki formül, ilk ikisini $T^*$'a uygulayarak çıkar.
:::

::: lean prop:sptr-kernel-range
:::

Demek ki $T$'nin görüntü kümesi, ancak ve ancak $T^*$ birebir ise yoğundur. Sağa kaydırma için $\ker S^*$, $(x_1, 0, 0, \ldots)$ dizilerinden oluşur ve gerçekten de $S$'nin görüntü kümesi, tümleyeni $e_1$ ile gerilen $\{ x : x_1 = 0 \}$ kapalı alt uzayıdır. $V$ için $V^* g = 0$, her $y$ için $\int_y^1 g = 0$ verir, dolayısıyla $g = 0$ olur. Böylece, @prop:bop-volterra-range önermesinin yaklaşımla bulduğu gibi, $V$'nin görüntü kümesi yoğundur.

## Banach uzayı eşleniği

Bir Banach uzayının iç çarpımı yoktur, ama duali vardır. A2'nin dual dönüşümü (@def:dual-map) her sınırlı operatöre bir eşlenik verir.

::: definition def:sptr-banach-adjoint (Banach uzayı eşleniği)
$X$ ve $Y$ Banach uzayları ve $T \in B(X, Y)$ olsun. $T' g = g \circ T$, yani $(T' g)(x) = g(T x)$ ile verilen $T' \colon Y^* \to X^*$ dönüşümüne $T$'nin **Banach uzayı eşleniği** (Banach space adjoint) denir.
:::

::: lean def:sptr-banach-adjoint
:::

$g \circ T$ fonksiyoneli doğrusal ve sınırlıdır ve $\lVert g \circ T \rVert \le \lVert g \rVert \lVert T \rVert$ olur. Demek ki $T'$ sınırlı bir operatördür ve $\lVert T' \rVert \le \lVert T \rVert$ olur. Gerçekte $\lVert T' \rVert = \lVert T \rVert$'dir. $T x \ne 0$ olan bir $x \in X$ alın. Kısım 4.3'ün normlayan fonksiyonelleri, karmaşık biçimleriyle (@exr:hahn-complex-real), $\lVert g \rVert = 1$ ve $g(T x) = \lVert T x \rVert$ olan bir $g \in Y^*$ verir. O zaman $\lVert T x \rVert = |(T' g)(x)| \le \lVert T' \rVert \lVert x \rVert$ olur.

$T'$ için kurallar dual dönüşümünkilerdir: $(T_1 + T_2)' = T_1' + T_2'$, $(T_1 T_2)' = T_2' T_1'$ ve, karmaşık eşlenik olmadan, $(c T)' = c \, T'$. Bir $H$ Hilbert uzayında iki eşlenik, @cor:hilb-dual sonucundaki $J y = \langle y, \cdot \rangle$ dönüşümüyle birbirinden ayrılır. $y \in H$ ve $x \in H$ için şu geçerlidir:
$$ (T' J y)(x) = \langle y, T x \rangle = \langle T^* y, x \rangle = (J T^* y)(x) , $$
dolayısıyla $T' J = J T^*$ olur.

::: example ex:sptr-shift-ell1 ($\ell^1$ üzerinde sağa kaydırma)
$S$, $\ell^1$ üzerindeki sağa kaydırma olsun. @thm:bop-dual-ell1 gereğince her $g \in (\ell^1)^*$, bir $b \in \ell^\infty$ için $g(x) = \sum_k b_k x_k$ biçimindedir. O zaman şu geçerlidir:
$$ (S' g)(x) = g(S x) = \sum_{k \ge 1} b_{k+1} x_k . $$
Demek ki $S'$, $\ell^\infty$ üzerindeki sola kaydırma, yani $(b_1, b_2, \ldots) \mapsto (b_2, b_3, \ldots)$ dönüşümüdür.
:::

::: check chk:sptr-adjoint
1. $\ell^2$ üzerinde $i S$'nin ve $S^2$'nin eşleniklerini bulun.
2. $V^* 1$ ve $V^* V 1$'i hesaplayın.
3. $T \in B(H_1, H_2)$ birebir olsun. $T^*$'ın görüntü kümesi yoğun olmak zorunda mıdır?
:::
