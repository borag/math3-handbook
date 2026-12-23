---
title: "Schauder teoremi"
source: content/N7-functional-analysis/09-compact-fredholm/03-fred-schauder.md
source_hash: "0149dadf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1, $f - 3 A f = g$'yi çözme koşulunun, devrik çekirdeğin homojen denklemini içerdiğini buldu. Bir Banach uzayında $T$'nin devriği onun $T' \colon Y^* \to X^*$ Banach uzayı eşleniğidir ve $(T' g)(x) = g(T x)$'tir (@def:sptr-banach-adjoint). Bu kısım, $T$ kompakt iken $T'$'nün kompakt olduğunu ispatlar. Sonra Kısım 9.5, kompakt operatörlerin teorisini $T$'ye olduğu gibi $T'$'ye de uygular.

::: example ex:fred-adjoint-a ($A$ operatörünün $C[0, 1]$ üzerindeki eşleniği)
Gerçek skalerler alın. @thm:rmk-dual gereğince $C[0, 1]$'in duali, $\nu(f) = \int f \, d\nu$ ile, $[0, 1]$ üzerindeki $\nu$ işaretli Radon ölçülerinden oluşur. Kısım 9.1'in $A$ operatörü için şu geçerlidir:
$$ (A' \nu)(f) = \nu(A f) = \int_0^1 x \, d\nu(x) \cdot \int_0^1 y \, f(y) \, dy . $$
Demek ki $A' \nu$, $c = \int_0^1 x \, d\nu(x)$ olmak üzere, yoğunluğu $c \, y$ olan ölçüdür. $A'$ eşleniğinin rankı $1$'dir ve $\delta_{1/2}$ Dirac ölçüsü gibi ölçüleri, yoğunluğu sürekli olan ölçülere gönderir.
:::

::: theorem thm:fred-schauder (Eşlenik üzerine Schauder teoremi)
$X$ ve $Y$ Banach uzayları ve $T \in B(X, Y)$ olsun. $T$, ancak ve ancak $T'$ kompakt ise kompakttır.
:::

::: lean thm:fred-schauder
:::

Bu, **eşlenik üzerine Schauder teoremi**dir (Schauder's theorem on the adjoint). Teoremin ileri yönünün ispatı, $Y^*$'ın birim yuvarındaki fonksiyonelleri kompakt bir metrik uzay üzerinde sürekli fonksiyonlara dönüştürür ve Arzelà-Ascoli teoremini kullanır.

::: proof
$T$ kompakt olsun ve $B_X$, $X$'in kapalı birim yuvarı olmak üzere $L$, $T(B_X)$'in kapanışı olsun. O zaman $L$ kompakt bir metrik uzaydır ve $y \in L$ için $\lVert y \rVert \le \lVert T \rVert$ olur. $(g_n)$, $Y^*$'ın kapalı birim yuvarında bir dizi ve $u_n$, $g_n$'nin $L$'ye kısıtlaması olsun. O zaman $y, y' \in L$ için $|u_n(y)| \le \lVert T \rVert$ ve $|u_n(y) - u_n(y')| \le \lVert y - y' \rVert$ olur. Demek ki $\{ u_n \}$, $C(L)$ içinde sınırlı ve eş süreklidir. Karmaşık skalerlerde gerçek ve sanal kısımlara uygulanan @thm:asc-arzela-ascoli gereğince bir $(u_{n_k})$ alt dizisi $L$ üzerinde düzgün yakınsar, dolayısıyla $L$ üzerindeki sup normuna göre bir Cauchy dizisidir. Şimdi şu geçerlidir:
$$ \lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} | g_{n_k}(T x) - g_{n_j}(T x) | \le \sup_{y \in L} | u_{n_k}(y) - u_{n_j}(y) | . $$
Demek ki $(T' g_{n_k})$, $X^*$ Banach uzayında bir Cauchy dizisidir ve yakınsar. Böylece $T'$ kompakttır.

Tersine, $T'$ kompakt olsun. Birinci kısım gereğince $T'' \colon X^{**} \to Y^{**}$ kompakttır. $J_X$ ve $J_Y$ kanonik gömmeler olsun (@def:hahn-bidual). $x \in X$ ve $g \in Y^*$ için şu geçerlidir:
$$ (T'' J_X x)(g) = (J_X x)(T' g) = (T' g)(x) = g(T x) = (J_Y T x)(g) . $$
Demek ki $J_Y(T(B_X)) = T''(J_X(B_X))$ kümesi, $X^{**}$'ın birim yuvarının $T''$ altındaki görüntüsünün içindedir ve tümüyle sınırlıdır. $J_Y$ bir izometri olduğundan (@prop:hahn-bidual-isometry) $T(B_X)$, $Y$ içinde tümüyle sınırlıdır. $Y$ tam olduğundan kapanışı kompakttır (@cor:cpt-closed-totally-bounded).
:::

Bir $H$ Hilbert uzayında, Bölüm 8'in $T^*$ Hilbert uzayı eşleniği (@def:sptr-hilbert-adjoint), Riesz-Fréchet teoremi üzerinden okunan $T'$'dür: $R y = \langle y, \cdot \rangle$, $H$'nin $H^*$ üzerine izometrisi olmak üzere (@thm:hilb-riesz-frechet) $T^* = R^{-1} T' R$'dir. $R$ eşlenik doğrusaldır, ama sınırlı dizileri sınırlı dizilere, yakınsak dizileri yakınsak dizilere gönderir. Demek ki $T$, ancak ve ancak $T^*$ kompakt ise kompakttır. Örneğin $(V^* f)(x) = \int_x^1 f(y) \, dy$ olan $V^*$, $L^2[0, 1]$ üzerinde kompakttır.

::: check chk:fred-schauder
1. $D$, $c_0$ üzerinde, elemanları $1/n$ olan köşegen operatör olsun. $\ell^1 = c_0^*$ üzerindeki $D'$'yü bulun. Kompakt mıdır?
2. @ex:fred-adjoint-a örneğinin $A$ operatörü için $A' \delta_{1/2}$'yi bulun.
3. $\ell^2$ üzerindeki $S$ sağa kaydırması kompakt değildir. @thm:fred-schauder, $S^*$ hakkında ne söyler?
:::
