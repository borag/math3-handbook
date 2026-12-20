---
title: Alıştırmalar
source: content/N10-dynamical-systems/12-area-preserving/exercises.md
source_hash: "f1e593b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:apm-symplectic-test {level=1}
Şu matrislerden hangileri simplektiktir?
$$ \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}, \quad \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} $$
Simplektik olanların her birinin tipini @prop:apm-trace ile bulun.
:::

::: exercise exr:apm-pi-type {level=1}
Her $K > 0$ için $T_K$ standart dönüşümünün $(\pi, 0)$ sabit noktasının tipini bulun. $K$, $4$'ü geçtiğinde özdeğerlerine ne olur?
:::

::: exercise exr:apm-circle-two {level=1}
Yarıçapı $1$ olan çemberdeki bilardonun periyodu $2$ olan bütün yörüngelerini bulun. Bunlardan birinde $B^2$'nin türevini $(s, \alpha)$ koordinatlarında hesaplayın ve tipini bulun.
:::

::: exercise exr:apm-inverse {level=2}
$T_K$ standart dönüşümünün tersini bulun, Jacobi determinantının $1$ olduğunu kontrol edin ve $\partial\theta'/\partial r < 0$ koşulunu sağladığını, yani öbür yöne burulduğunu gösterin.
:::

::: exercise exr:apm-origin {level=2}
$DT_K$'nin $(0, 0)$ sabit noktasındaki özdeğerlerini ve bu noktanın $K > 0$ ile $-4 < K < 0$ için tipini bulun.
:::

::: exercise exr:apm-pendulum {level=2}
$\varphi_t$, $\theta' = v$, $v' = -\sin\theta$ sarkacının akışı olsun.

1. Her $t$ için $\varphi_t$'nin alanı koruduğunu gösterin.
2. $(0, 0)$ ve $(\pi, 0)$ sabit noktalarında $D\varphi_t$'yi bulun ve bu noktaların tiplerini belirleyin.
3. $\varphi_t$'nin çeken sabit noktası olmadığını gösterin.
:::

::: exercise exr:apm-flip {level=2}
$K > 0$ olsun. $T_K$'nin yükseltmesinin, $\theta_k = \pi + (-1)^k u$, $u \in (0, \pi)$ açılarıyla $0/2$ tipinde bir yörüngesinin olmasının ancak ve ancak $K > 4$ ise gerçekleştiğini ve bu durumda $4u = K\sin u$ olduğunu gösterin. @exr:apm-pi-type ile karşılaştırın.
:::

::: exercise exr:apm-joachimsthal {level=2}
$A = \operatorname{diag}(1/a^2, 1/b^2)$ olsun, $x$ noktası $\langle Ax, x \rangle = 1$ elipsi üzerinde bulunsun ve $v$, $\langle Ax, v \rangle < 0$ koşulunu sağlayan bir birim vektör olsun.

1. $x$ noktasından $v$ boyunca giden kirişin $x' = x + \tau v$ noktasında bittiğini, burada $\tau = -2\langle Ax, v \rangle / \langle Av, v \rangle$ olduğunu ve $\langle Ax', v \rangle = -\langle Ax, v \rangle$ eşitliğinin geçerli olduğunu gösterin.
2. Elipsin $x'$ noktasındaki normali $Ax'$ vektörüdür. Yansıyan $v'$ hız vektörü için $\langle Ax', v' \rangle = -\langle Ax', v \rangle$ olduğunu gösterin ve $J$'nin her yörünge boyunca sabit olduğu sonucuna varın.
:::

::: exercise exr:apm-ellipse-two {level=2}
1. $x_1^2/a^2 + x_2^2/b^2 = 1$, $a > b$ elipsinin iki ekseninin periyodu $2$ olan yörüngeler olduğunu ve başka böyle yörünge bulunmadığını gösterin.
2. @thm:apm-billiard-two-periodic teoremindeki çap hangisidir, en dar kiriş hangisidir? @fig:apm-billiard-phase gereğince hangisi eliptiktir?
:::

::: exercise exr:apm-ellipse-compute {level=2 compute=true}
$x_1^2/4 + x_2^2 = 1$ elipsinin bilardo dönüşümünü @alg:apm-billiard içindeki gibi yazın. @fig:apm-ellipse içindeki yörüngeleri $1000$ sekme boyunca izleyin, $J$'nin $10^{-12}$'den az değiştiğini kontrol edin ve her kirişi @prop:apm-ellipse-caustic içindeki kostiğe karşı test edin. `symplectic` paketi $J = -0.439989324241$ ve $-0.681119179680$ değerlerini verir. İşlemi, birbirinden $10^{-10}$ uzakta olan iki yörünge için elipste ve stadyumda tekrarlayın.
:::

::: exercise exr:apm-lean {level=2 lean=true}
Standart dönüşümün `!![1 + K * Real.cos θ, 1; K * Real.cos θ, 1]` Jacobi matrisinin determinantının $1$ olduğunu Lean'de `Matrix.det_fin_two_of` ve `ring` ile ispatlayın.
:::

::: exercise exr:apm-eigenvalues-proof {level=3}
@thm:apm-eigenvalues teoreminin 1. ve 2. maddelerini her $m$ için ispatlayın. 2. madde için $M$ ile $M^{-1} = J^{-1} M^{\mathsf T} J$ matrislerinin karakteristik polinomlarını karşılaştırın.
:::

::: exercise exr:apm-recurrence-flow {level=3}
$f$, $\mathbb{R}^n$ üzerinde $\det Df = 1$ koşulunu sağlayan ve sınırlı, Jordan ölçülebilir bir $D$ kümesini kendi içine gönderen bir difeomorfizma olsun.

1. @thm:apm-recurrence teoremini, alan yerine hacim alarak $f$ için ispatlayın.
2. $X$, $\mathbb{R}^n$ üzerinde $\operatorname{div} X = 0$ koşulunu sağlayan, $C^1$ sınıfından bir vektör alanı olsun ve akışı $D$'yi kendi içine göndersin. $D$'nin Jordan içeriği anlamında hemen her noktasının kendisine yakın bir yere döndüğünü göstermek için @thm:dep-liouville teoremini kullanın.
:::

::: exercise exr:apm-generating-converse {level=3}
$F(x, y) = (x', y')$, $C^2$ sınıfından olsun ve $\partial x'/\partial y > 0$ koşulunu sağlasın; böylece her noktanın yakınında $y$ ile $y'$, $(x, x')$ ikilisinin fonksiyonları olur.

1. Her noktanın yakınında $y = -\partial_1 h$ ve $y' = \partial_2 h$ olacak şekilde bir $h$ fonksiyonunun bulunmasının ancak ve ancak $-\partial y/\partial x' = \partial y'/\partial x$ ise gerçekleştiğini gösterin.
2. Bunun ancak ve ancak $\det DF = 1$ ise geçerli olduğunu gösterin. Bu, @thm:apm-generating-function teoreminin karşıtıdır.
:::

::: exercise exr:apm-period-three {level=3}
$\Gamma$, @def:apm-billiard tanımındaki bir masa olsun.

1. $\Gamma$'ya içten çizilmiş, çevresi en büyük olan bir üçgenin, masanın çevresinde bir kez dolanan, periyodu $3$ olan bir yörünge olduğunu gösterin.
2. Bu üçgenleri çember için ve bunlar boyunca $\alpha$ açısını bulun.
:::

::: exercise exr:apm-greene-compute {level=3 compute=true}
$T_K$'nin $\theta = \pi$ noktasından geçen $F_{n-1}/F_n$ tipindeki yörüngelerini, $F_n$ en çok $377$ olan Fibonacci sayıları için, @eq:apm-lagrange üzerinde Newton yöntemiyle ve bunların @eq:apm-residue rezidülerini hesaplayın. @sec:apm-kam kısmındaki tabloyu kontrol edin ve $144/233$ tipindeki yörüngenin rezidüsünün $0.25$ olduğu $K$ değerini ikiye bölme yöntemiyle bulun.
:::

::: exercise exr:apm-last-geometric {level=4 source=birkhoff1913a}
Birkhoff'un Poincaré'nin son geometrik teoremi için verdiği ispatı okuyun.

1. İspat, $F$'nin alanı korumasını nerede kullanıyor?
2. @rem:apm-poincare-birkhoff açıklamasındaki gibi, iki sınır çemberini zıt yönlere döndüren ve sabit noktası olmayan, $\mathbb{S} \times [0, 1]$ dairesel halkasının bir homeomorfizmasını verin.
:::

::: exercise exr:apm-chirikov {level=4 source=chirikov1979}
$r = 0$ yakınında standart dönüşüm, $H = \frac12 r^2 + K\cos\theta$ sarkacının birim zaman dönüşümüne yakındır.

1. Bu sarkacın ayırıcı eğrisinin $|r| = 2\sqrt K$ değerine ulaştığını gösterin.
2. Aynısı $r = 2\pi$ yakınında da geçerlidir. $K > \pi^2/4$ olduğunda iki ayırıcı eğri bölgesinin örtüştüğünü gösterin ve Greene'in $0.9716$ değeriyle karşılaştırın. Chirikov'un kestirimi nasıl iyileştirdiğini okuyun.
:::
