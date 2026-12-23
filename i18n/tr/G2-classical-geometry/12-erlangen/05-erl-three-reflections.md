---
title: Üç geometride üç yansıma
source: content/G2-classical-geometry/12-erlangen/05-erl-three-reflections.md
source_hash: "71f8ac6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cilt üç yansıma teoremini üç kez ispatladı: düzlem için (@thm:ipl-three-reflections), küre için (@thm:sph-three-reflections) ve hiperbolik düzlem için (@thm:hyb-three-reflections). Üç ispatın biçimi aynıdır. Bir yansıma, bir taban noktasının görüntüsünü yeniden o noktaya götürür; geriye kalan, $\mathrm{O}(2)$ sabitleyeninin bir elemanıdır ve en çok iki yansıma daha gerektirir. @sec:erl-homogeneous kısmı bunun nedenini açıklar: üç düzlem, aynı $\mathrm{O}(2)$'ye sahip üç $G$ grubu için $G / \mathrm{O}(2)$'dir. Bu kısımda tek bir ispat üçünü birden kapsar.

$V$, $n$ boyutlu bir gerçek vektör uzayı ve $B$, $V$ üzerinde dejenere olmayan simetrik bir çift doğrusal form olsun (@def:form-nondegenerate). $\mathrm{O}(B)$ grubu, $V$'nin, her $x$ ve $y$ için $B(A x, A y) = B(x, y)$ olan $A$ doğrusal dönüşümlerinin kümesidir. $B(v, v) \ne 0$ ise $v$ vektörüne **anizotrop** (anisotropic) denir.

::: definition def:erl-form-reflection (Formun yansıması)
$v$ anizotrop olsun. $B$'nin $v$'ye göre yansıması şu doğrusal dönüşümdür:
$$r_v(x) = x - 2 \frac{B(x, v)}{B(v, v)} v.$$
Bu türden bir dönüşüme **formun yansıması** (reflection of a form) denir.
:::

::: lean def:erl-form-reflection
:::

$r_v$ dönüşümü $v$'yi $-v$'ye götürür ve $v^{\perp} = \{x : B(x, v) = 0\}$'nin her vektörünü sabit tutar. $B(v, v) \ne 0$ olduğundan her $x$, $\lambda = B(x, v) / B(v, v)$ ve $x'$, $v^{\perp}$ içinde olmak üzere $\lambda v + x'$ biçiminde yazılır. Böylece $r_v r_v$ birim dönüşümdür ve $\det r_v = -1$'dir. $B(r_v x, r_v y)$ ifadesini açın: ortadaki iki terim $-4 B(x, v) B(y, v) / B(v, v)$, son terim de $+4 B(x, v) B(y, v) / B(v, v)$ verir. Böylece $r_v$, $\mathrm{O}(B)$ içindedir. Standart iç çarpım için $r_v$, Householder yansımasıdır (@def:householder-reflection); $S^2$ üzerinde ise kutbu $v / |v|$ olan büyük çembere göre yansımadır (@def:sph-reflection). Lorentz formu ve uzay benzeri bir $v$ için @def:hyb-reflection tanımındaki hiperbolik yansımadır.

::: algorithm alg:erl-form-reflection (Formun yansımasının matrisi)
1. bir tabanda $B$'nin $G$ simetrik matrisi ve bir vektörün $v$ koordinatları verilince $w = G v$ ve $q = v^{\mathsf T} w$ değerlerini hesaplayın
2. $q = 0$ ise $v$'nin izotrop olduğunu ve yansımasının olmadığını bildirin
3. $I - \frac{2}{q} v w^{\mathsf T}$ matrisini döndürün
:::

Adım 3'teki matris $x$'i $x - 2 (w^{\mathsf T} x / q) v$'ye götürür ve $w^{\mathsf T} x = B(x, v)$'dir. Önceki üç ispatın hepsi sonraki lemmayı üç ayrı biçimde kullandı: @lem:ipl-bisector, @lem:sph-swap ve @lem:hyb-swap.

::: lemma lem:erl-reflection-moves-vector (Bir vektörü ötekine götüren yansıma)
$x$ ve $y$, $B(x, x) = B(y, y)$ ve $B(x - y, x - y) \ne 0$ olan vektörler olsun. O zaman $r_{x - y}$, $x$ ile $y$'nin yerini değiştirir.
:::

::: proof
$v = x - y$ olsun. O zaman $B(v, v) = B(x, x) - 2 B(x, y) + B(y, y) = 2 B(x, x) - 2 B(x, y) = 2 B(x, v)$ olur. Böylece $r_v(x) = x - v = y$ olur. $r_v r_v$ birim dönüşüm olduğundan $r_v(y) = x$'tir.
:::

::: lean lem:erl-reflection-moves-vector
:::

## Tek tip ispat

::: theorem thm:erl-three-reflections (Üç geometride üç yansıma) {lean="none: the proof needs the theorem of Cartan and Dieudonné, which Mathlib does not have"}
$B$, $\mathbb{R}^3$ üzerinde imzası $(3, 0)$ ya da $(2, 1)$ olan, dejenere olmayan simetrik bir çift doğrusal form olsun. $\mathrm{O}(B)$'nin her elemanı, $B$'nin en çok üç yansımasının çarpımıdır.
:::

::: proof
@thm:form-real-classification gereğince, $\varepsilon = 1$ ya da $\varepsilon = -1$ olmak üzere $B$'nin matrisinin $J = \operatorname{diag}(1, 1, \varepsilon)$ olduğu bir $e_1, e_2, e_3$ tabanı vardır. $e_1$ ve $e_2$'nin gerdiği $e_3^{\perp}$ düzleminde $B$ iki durumda da standart iç çarpımdır. $A$, $\mathrm{O}(B)$ içinde olsun ve $w = A e_3$ olsun; böylece $B(w, w) = B(e_3, e_3) = \varepsilon$ olur.

Adım 1. $w \ne e_3$ ise $v = w - e_3$ anizotroptur. Gerçekten de $B(v, v) = 2 \varepsilon - 2 B(w, e_3)$'tür. $\varepsilon = 1$ için form standart iç çarpımdır ve Cauchy-Schwarz eşitsizliği $B(w, e_3)^2 \le 1$ verir. $\varepsilon = -1$ için $e_3$ vektörü zaman benzeridir ve @thm:hyb-reverse-cauchy-schwarz teoremi $B(w, e_3)^2 \ge 1$ verir. İki durumda da eşitlik yalnızca $w = \pm e_3$ için sağlanır. $B(v, v) = 0$ ise $B(w, e_3) = \varepsilon$ olur, yani eşitlik sağlanır ve $w = \pm e_3$ olur; $w = -e_3$ ise $B(w, e_3) = -\varepsilon$ verirdi. Böylece $w = e_3$ olur, oysa bunu dışarıda bırakmıştık. @lem:erl-reflection-moves-vector gereğince $r_v(w) = e_3$ olur ve $A_1 = r_v A$, $e_3$'ü sabit tutar. $w = e_3$ ise $A_1 = A$ olsun.

Adım 2. $e_3^{\perp}$ içindeki $y$ için $B(A_1 y, e_3) = B(A_1 y, A_1 e_3) = B(y, e_3) = 0$ olur. Böylece $A_1$, $e_3^{\perp}$ düzlemini kendi içine götürür ve bu düzlemde standart iç çarpımı korur. $e_1, e_2, e_3$ tabanında matrisi, $Q$, $\mathrm{O}(2)$ içinde olmak üzere $\operatorname{diag}(Q, 1)$'dir, çünkü üçüncü sütunu $e_3$'tür ve $i = 1, 2$ için $B(A_1 e_i, e_3) = 0$'dır.

Adım 3. @prop:ipl-o2 gereğince $Q$ bir $S_\varphi$ yansıması ya da bir $R_\theta = S_{\theta/2} S_0$ dönmesidir. $e_3^{\perp}$'nin bir $u$ birim vektörü için $B$'nin $r_u$ yansımasının matrisi, $H_u$, $\mathbb{R}^2$'nin Householder yansıması olmak üzere $\operatorname{diag}(H_u, 1)$'dir ve her $S_\varphi$ böyle bir $H_u$'dur. Böylece $A_1$ en çok iki $r_u$ yansımasının, $A = r_v A_1$ de en çok üç yansımanın çarpımıdır.
:::

İspat daha fazlasını verir. $A$, $e_3$'ü sabit tutuyorsa en çok iki yansıma yeter ve yansıma sayısı ancak ve ancak $\det A = 1$ ise çifttir.

**Küre.** $\varepsilon = 1$ için $\mathrm{O}(B) = \mathrm{O}(3)$, $S^2$'nin izometri grubudur (@thm:sph-isometries) ve teorem, @thm:sph-three-reflections teoremine dönüşür. Adım 1, $e_3$ ile $w$'nin arasını ikiye bölen büyük çembere göre yansımadır.

**Hiperbolik düzlem.** $\varepsilon = -1$ için $B$ Lorentz formudur. $A$, $\mathrm{O}^+(2,1)$ içinde olsun. O zaman $w$, $\mathbf{H}^2$ içindedir, $B(v, v) = 2 (\cosh d(w, e_3) - 1) > 0$ olur ve $v$ uzay benzeridir. Adım 3'teki $u$ vektörleri de uzay benzeridir. Böylece bütün yansımalar hiperbolik yansımalardır ve teorem, @thm:hyb-three-reflections teoremine dönüşür. $\mathrm{O}^+(2,1)$ dışındaki bir $A$ için $w$ alt kanattadır, $v$ zaman benzeridir ve $r_v$ iki kanadın yerini değiştirir.

**Öklid düzlemi.** Düzlem dejenere olmayan bir formun kuadriği değildir, ama ispat afin harita aracılığıyla yine işler. $\varepsilon = \pm 1$ için $J^2 = I$'dır ve $m = J v$ kovektörüyle $B(x, v) = m \cdot x$ ve $B(v, v) = m^{\mathsf T} J m$ olur. Böylece şu eşitlik geçerlidir:
$$r_v(x) = x - 2 \frac{m \cdot x}{m^{\mathsf T} J m} \, J m,$$
ve bu, $m \cdot x = 0$ düzlemini sabit tutan yansımadır. Bu formül, $m_1^2 + m_2^2 \ne 0$ olduğu sürece $J = \operatorname{diag}(1, 1, 0)$ ile $\varepsilon = 0$ için de anlamlıdır. $x = (u, 1)$ haritasında şunu verir:
$$(u, 1) \mapsto \Big( u - 2 \frac{m_1 u_1 + m_2 u_2 + m_3}{m_1^2 + m_2^2} (m_1, m_2), \ 1 \Big),$$
ve bu, $\mathbb{R}^2$'nin $m_1 u_1 + m_2 u_2 + m_3 = 0$ doğrusuna göre yansımasıdır (@def:ipl-reflection). Adım 1'in kovektörü $m = J(w - e_3) = (w_1, w_2, \varepsilon (w_3 - 1))$'dir. $S^2$ ve $\mathbf{H}^2$ üzerinde $w_1^2 + w_2^2 = \varepsilon (1 - w_3^2)$ olduğundan $w_3 \ne -1$ için şu eşitlik geçerlidir:
$$m = \Big( w_1, \ w_2, \ -\frac{w_1^2 + w_2^2}{1 + w_3} \Big). \qquad (\ast)$$
$\varepsilon = 0$ için bir $u \mapsto Q u + t$ izometrisinin matrisinin satırları $(Q, t)$ ve $(0, 1)$'dir ve $w = (t, 1)$'dir. O zaman $(\ast)$, $m = (t, -|t|^2/2)$ verir; bunun $t \cdot u = |t|^2 / 2$ doğrusu, $0$ ile $t$'nin orta dikmesidir. Adım 2 ve 3 değişmez, çünkü taban noktasından geçen doğrulara göre yansımalarda $m_3 = 0$'dır ve bunlar $\varepsilon$'u görmez. Böylece aynı üç adım @thm:ipl-three-reflections teoremini ispatlar ve ilk ayna için $(\ast)$ formülü, üç düzlem için tek bir formüldür.

::: example ex:erl-milestone (Üç düzlemde bir izometri)
$S$, $x_2 = 0$ doğrusuna göre yansıma, $R$ taban noktası etrafında $1$ açısıyla dönme ve $T$, $x_2 = 0$ doğrusu boyunca $1$ uzaklığı kadar öteleme olsun. Yani $T$, $S^2$ üzerinde $e_3$'ü $(\sin 1, 0, \cos 1)$'e götüren, $e_2$ etrafındaki dönme; $\mathrm{E}^2$ içinde $(1, 0)$ kadar öteleme; $\mathbf{H}^2$ üzerinde de @def:hyb-translation tanımındaki $B_1$ hiperbolik ötelemesidir. Her düzlemde $f = T R S$ olsun; böylece $w = (\sin 1, 0, \cos 1)$, $(1, 0, 1)$ ya da $(\sinh 1, 0, \cosh 1)$ olur. $(\ast)$ formülü ilk aynayı şöyle verir:
$$m_1 = (0.8415, 0, -0.4597), \qquad (1, 0, -0.5), \qquad (1.1752, 0, -0.5431).$$
O zaman $A_1 = r_{m_1} f$, $e_3$ etrafında $\pi - 1$ açısıyla dönmedir, bu yüzden öteki iki ayna üç düzlemde de aynıdır: $m_2 = (-\cos \tfrac12, \sin \tfrac12, 0)$ ve $m_3 = (0, 1, 0)$. @fig:erl-three-reflections içindeki resim bunları çizer.
:::

::: figure fig:erl-three-reflections {fig=g2-erl-three-reflections width=1.0}
@ex:erl-milestone örneğindeki $f = T R S$ izometrisi $S^2$ üzerinde, $\mathrm{E}^2$ içinde ve $\mathbf{H}^2$ içinde (Klein modelinde çizilmiş), $T_0$ üçgeni ve onun $f(T_0)$ görüntüsüyle birlikte. İlk ayna $m_1$, $o$ taban noktası ile $f(o)$'nun tam ortasındadır. $m_2$ ve $m_3$ aynaları $o$'dan geçer ve üç resimde de aynı denklemlere sahiptir.
:::

::: check chk:erl-three-reflections
1. $\mathbb{R}^3$ üzerindeki standart iç çarpım ve $v = (1, 1, 0)$ için $r_v$'nin matrisini yazın.
2. Lorentz formu için $v = (1, 0, 1)$ olan bir $r_v$ yansıması var mı?
3. @ex:erl-milestone örneğinde $m_1 = (1, 0, -\tfrac12)$'nin $\mathrm{E}^2$ içinde $u_1 = \tfrac12$ doğrusu olduğunu ve $m_1$'in $\mathbf{H}^2$ içindeki doğrusunun Klein modelinin $u_1 = \tanh \tfrac12$ kirişi olduğunu kontrol edin.
:::
