---
title: "Alıştırmalar"
source: content/N7-functional-analysis/08-spectrum/exercises.md
source_hash: "63a7f4e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sptr-integral-adjoint {level=1}
$k$, $[0, 1]^2$ üzerinde sürekli ve $L^2[0, 1]$ üzerinde $(T_k f)(x) = \int_0^1 k(x, y) f(y) \, dy$ olsun.

1. $T_k^*$'ın, çekirdeği $\overline{k(y, x)}$ olan integral operatörü olduğunu gösterin.
2. $V$ Volterra operatörü için $(V + V^*) f = \langle 1, f \rangle \, 1$ olduğunu gösterin; burada $1$ sabit fonksiyondur.
3. $2 \operatorname{Re} \langle f, V f \rangle = |\langle 1, f \rangle|^2$ olduğunu, dolayısıyla $W(V)$'nin $\operatorname{Re} z \ge 0$ yarı düzleminin içinde olduğunu çıkarın.
:::

::: exercise exr:sptr-diagonal {level=1}
$(d_k)$ karmaşık sayıların sınırlı bir dizisi ve $\ell^2$ üzerinde $D x = (d_1 x_1, d_2 x_2, \ldots)$ olsun.

1. $\sigma_p(D) = \{ d_k : k \ge 1 \}$ olduğunu gösterin.
2. $\sigma(D)$'nin bu kümenin kapanışı olduğunu gösterin. Kapanışın dışındaki $z$ için $(z - D)^{-1}$'i yazın.
3. $d_k = 1/k$ için $\sigma(D)$'nin üç parçasını bulun.
:::

::: exercise exr:sptr-isometry {level=1}
$T \in B(H)$ bir izometri olsun, yani her $x$ için $\lVert T x \rVert = \lVert x \rVert$ olsun.

1. Kutuplama özdeşliğiyle $T^* T = I$ olduğunu gösterin.
2. $T T^*$'ın, kapalı $T(H)$ alt uzayı üzerine ortogonal izdüşüm olduğunu gösterin.
3. $T$'nin ancak ve ancak $T(H) = H$ ise üniter olduğunu gösterin.
4. $S$ sağa kaydırması için $\sigma(S^* S)$ ve $\sigma(S S^*)$'ı bulun.
:::

::: exercise exr:sptr-shift-other-spaces {level=2}
$L x = (x_2, x_3, \ldots)$, $\ell^1$ ve $\ell^\infty$ üzerindeki sola kaydırma olsun.

1. $\ell^1$ üzerinde $\sigma_p(L) = \mathbb{D}$ ve $\sigma(L) = \overline{\mathbb{D}}$ olduğunu gösterin.
2. $\ell^\infty$ üzerinde $\sigma_p(L) = \overline{\mathbb{D}}$ olduğunu gösterin.
3. @ex:sptr-shift-ell1 gereğince $\ell^\infty$ üzerindeki sola kaydırma, $\ell^1$ üzerindeki $S$ sağa kaydırmasının dual dönüşümüdür. $S$'nin özdeğeri olmadığını ve $|z| \le 1$ için $z - S$'nin görüntü kümesinin $\ell^1$ içinde yoğun olmadığını gösterin. Görüntü kümesi üzerinde sıfır olan bir fonksiyonel kullanın.
:::

::: exercise exr:sptr-dual-spectrum {level=2}
$X$ karmaşık bir Banach uzayı ve $T \in B(X)$ olsun. $\sigma(T') = \sigma(T)$ olduğunu gösterin. $(z - T)'$'nün tersi için @thm:sptr-adjoint teoremini örnek alın, öteki kapsama için @thm:bop-closed-range teoremini kullanın.
:::

::: exercise exr:sptr-multiplication-continuous {level=2}
$g$, $[0, 1]$ üzerinde sürekli ve $L^2[0, 1]$ üzerinde $M_g f = g f$ olsun.

1. $M_g^* = M_{\overline{g}}$ ve $\sigma(M_g) = g([0, 1])$ olduğunu gösterin.
2. $z$'nin, ancak ve ancak $\{ g = z \}$ kümesinin uzunluğu pozitif ise $M_g$'nin bir özdeğeri olduğunu gösterin.
3. $g(x) = \min(2x, 1)$ için $\sigma(M_g)$'nin üç parçasını bulun.
:::

::: exercise exr:sptr-weighted-shift {level=2}
$(a_k)$ pozitif sayıların sınırlı bir dizisi ve $\ell^2$ üzerinde $Z x = (0, a_1 x_1, a_2 x_2, \ldots)$ olsun.

1. $a_k = 1/k$ için $\lVert Z^n \rVert = 1/n!$ olduğunu, $\sigma(Z) = \{ 0 \}$ olduğunu ve $Z$'nin özdeğeri olmadığını gösterin. Spektrumun hangi parçası $0$'ı içerir?
2. $2, 1, 2, 1, \ldots$ ağırlıkları için $\lVert Z^n \rVert$ ve $r(Z)$'yi bulun.
:::

::: exercise exr:sptr-bilateral-shift {level=2}
$\ell^2(\mathbb{Z})$, $\sum_k |x_k|^2 < \infty$ olan iki yönlü $(x_k)_{k \in \mathbb{Z}}$ dizilerinin Hilbert uzayı ve $(U x)_k = x_{k-1}$ olsun.

1. $U$'nun üniter olduğunu ve $U^*$'ın $(U^* x)_k = x_{k+1}$ kaydırması olduğunu gösterin.
2. $\sigma(U)$'nun birim çember üzerinde olduğunu gösterin. $|z| < 1$ için $z - U = - U (I - z U^*)$ yazın.
3. $U$'nun özdeğeri olmadığını gösterin.
4. $|z| = 1$ olsun ve $x$'in terimleri $1 \le k \le n$ için $z^{-k}/\sqrt{n}$, öteki yerlerde $0$ olsun. $\lVert (z - U) x \rVert$ değerini hesaplayın ve $\sigma(U) = \sigma_c(U)$'nun birim çember olduğunu çıkarın. @prop:sptr-shift önermesiyle karşılaştırın.
:::

::: exercise exr:sptr-jordan-three {level=2}
$J$, köşegenin hemen üstündeki elemanları $1$ ve öteki elemanları $0$ olan $3 \times 3$ matris olsun.

1. $e^{it} J$'nin $J$'ye üniter denk olduğunu gösterin ve $W(J)$'nin $0$ merkezli kapalı bir disk olduğunu çıkarın.
2. Bu diskin yarıçapının $\frac12 (J + J^*)$'ın en büyük özdeğeri olduğunu gösterin ve onu bulun.
:::

::: exercise exr:sptr-products {level=3}
$X \ne \{0\}$ karmaşık bir Banach uzayı ve $A, C \in B(X)$ olsun.

1. $I - A C$'nin tersi $E$ olsun. $I + C E A$'nın $I - C A$'nın tersi olduğunu gösterin.
2. $\sigma(A C) \cup \{ 0 \} = \sigma(C A) \cup \{ 0 \}$ olduğunu çıkarın.
3. $A C - C A \ne I$ olduğunu gösterin. Aksini varsayın ve boş olmayan kompakt $\sigma(C A)$ kümesinin gerçek kısmı en küçük olan noktası ile gerçek kısmı en büyük olan noktasını karşılaştırın.
:::

::: exercise exr:sptr-radius-rules {level=3}
$X$ karmaşık bir Banach uzayı ve $A, C \in B(X)$ olsun.

1. Gelfand formülüyle $r(A C) = r(C A)$ olduğunu gösterin.
2. $A C = C A$ olsun. $r(A C) \le r(A) r(C)$ ve $r(A + C) \le r(A) + r(C)$ olduğunu gösterin. Toplam için $\lVert (A + C)^n \rVert$'yi binom teoremiyle sınırlayın.
3. $r(A) = r(C) = 0$ ve $r(A + C) = r(A C) = 1$ olan $2 \times 2$ $A$ ve $C$ matrisleri bulun.
:::

::: exercise exr:sptr-self-adjoint {level=3}
@thm:sptr-self-adjoint teoremini ispatlayın. $T$ öz-eşlenik, $a$ ve $b$ oradaki gibi olsun.

1. $t \ne 0$ ile $z = s + i t$ olsun. $\langle x, (z - T) x \rangle$'in sanal kısmından $\lVert (z - T) x \rVert \ge |t| \lVert x \rVert$ olduğunu gösterin.
2. Her $z \in \mathbb{C}$ için $\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \lVert x \rVert$ olduğunu gösterin.
3. 2\. maddeden ve @prop:sptr-kernel-range önermesinden, $z \notin [a, b]$ için $z - T$'nin tersinir olduğunu çıkarın.
4. $P = b - T$ olsun; böylece $\langle x, P x \rangle \ge 0$ olur. $|\langle y, P x \rangle|^2 \le \langle x, P x \rangle \langle y, P y \rangle$ olduğunu gösterin. $\langle x_n, P x_n \rangle \to 0$ olan $x_n$ birim vektörlerini ve $y = P x_n$'yi alın ve $b$'nin bir yaklaşık özdeğer olduğunu gösterin. $a$'yı aynı biçimde ele alın.
:::

::: exercise exr:sptr-boundary {level=3}
@prop:sptr-boundary önermesini ispatlayın. $z$, $\sigma(T)$'nin bir sınır noktası olsun ve $z_n \notin \sigma(T)$ sayıları $z$'ye yakınsasın.

1. $\lVert R(z_n) \rVert \to \infty$ olduğunu gösterin.
2. $\lVert R(z_n) y_n \rVert \ge \frac12 \lVert R(z_n) \rVert$ olan $y_n$ birim vektörlerini seçin ve $x_n = R(z_n) y_n / \lVert R(z_n) y_n \rVert$ olsun. $(z - T) x_n \to 0$ olduğunu gösterin.
3. $\ell^2$ üzerindeki $S$ sağa kaydırması için $\lVert (z - S) x \rVert \ge |1 - |z|| \, \lVert x \rVert$ olduğunu gösterin. $\sigma(S)$'nin sınırının birim çember üzerinde olduğunu ve, $0 \in \sigma(S)$ olduğundan, $\sigma(S) = \overline{\mathbb{D}}$ olduğunu çıkarın.
:::

::: exercise exr:sptr-numerical-range-operators {level=3}
Bir operatör için $W(T)$ kapalı olmak zorunda değildir.

1. $L^2[0, 1]$ üzerindeki $M$ çarpma operatörü için $W(M) = (0, 1)$ olduğunu gösterin. $0 < t < 1$ için, uzunluğu $1/n$ ve orta noktası $t$ olan bir $I$ aralığıyla $\sqrt{n} \, \mathbb{1}_I$ fonksiyonunu kullanın.
2. $\ell^2$ üzerinde $T = S + S^*$ olsun. $\langle x, T x \rangle = 2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$ olduğunu ve her $x$ birim vektörü için $|\langle x, T x \rangle| < 2$ olduğunu gösterin.
3. $u$'nun terimleri $k \le n$ için $1/\sqrt{n}$, öteki yerlerde $0$ ve $v_k = (-1)^k u_k$ olsun. $\langle u, T u \rangle$ ve $\langle v, T v \rangle$ değerlerini bulun. $W(T) = (-2, 2)$ olduğunu çıkarın. $u$'dan $v$'ye bir yol üzerindeki birim vektörleri kullanın.
4. $-2$ ve $2$'nin $\sigma(T)$ içinde olduğunu, ama $T$'nin özdeğerleri olmadığını çıkarın.
:::

::: exercise exr:sptr-toeplitz-hausdorff {level=4 source=toeplitz1918}
$H$ karmaşık bir Hilbert uzayı ve $T \in B(H)$ olsun.

1. $W(T)$'nin dışbükey olduğunu ispatlayın [@hausdorff1919]. $u$ ve $v$ birim vektörlerini alın, $E$ bunların germesi ve $P$, $E$ üzerine ortogonal izdüşüm olsun ve @exr:cip-numerical-range alıştırmasını $E$ üzerindeki $P T$ operatörüne uygulayın.
2. $z$'nin $\overline{W(T)}$ kapanışına uzaklığı $d > 0$ olsun. $\lVert (z - T) x \rVert \ge d \lVert x \rVert$ ve $\lVert (\overline{z} - T^*) x \rVert \ge d \lVert x \rVert$ olduğunu gösterin.
3. $\sigma(T) \subseteq \overline{W(T)}$ olduğunu çıkarın.
4. Sağa kaydırma için $\overline{W(S)} = \overline{\mathbb{D}}$ ve $W(S) = \mathbb{D}$ olduğunu gösterin.
:::

::: exercise exr:sptr-gelfand-ring {level=4 source=gelfand1941}
$A$, $1$ birimli karmaşık bir Banach cebiri olsun. Yani $A$, $\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$ ve $\lVert 1 \rVert = 1$ olan, birleşmeli çift doğrusal bir çarpımı bulunan bir Banach uzayıdır. $\sigma(a)$, $z 1 - a$'nın $A$ içinde tersi olmayan $z$'lerin kümesi olsun.

1. $\sigma(a)$'nın kompakt olduğunu ve $\lVert a \rVert$ yarıçaplı diskin içinde olduğunu gösterin.
2. $\sigma(a)$'nın boş olmadığını ve $\max \{ |z| : z \in \sigma(a) \} = \lim_n \lVert a^n \rVert^{1/n}$ olduğunu gösterin. $f(\cdot \, x)$ yerine $f \in A^*$ fonksiyonellerini kullanın.
3. $A$, birim çember üzerindeki sürekli fonksiyonların maksimum normlu cebiri ve $B$, $z$'nin polinomlarının $A$ içindeki kapanışı olsun. $z$ fonksiyonunun spektrumunun $A$ içinde çember, $B$ içinde ise $\overline{\mathbb{D}}$ kapalı diski olduğunu gösterin. Maksimum modül ilkesini kullanın.
:::

::: exercise exr:sptr-volterra-compute {level=2 compute=true}
$L^2[0, 1]$ üzerindeki $V$'yi $N = 800$ eşit hücrenin orta noktalarında ayrıklaştırın: $V_N$'nin elemanları köşegenin altında $h = 1/N$, köşegende $h/2$ ve köşegenin üstünde $0$ olsun.

1. $n \le 20$ için $\lVert V_N^n \rVert$'yi $(V_N^n)^* V_N^n$ üzerinde kuvvet yöntemiyle hesaplayın ve @prop:bop-volterra-powers önermesinin $1/n!$ sınırıyla karşılaştırın.
2. $r(V)$'nin $\lVert V_N^n \rVert^{1/n}$ kestirimlerini $(1/n!)^{1/n}$ ile yan yana bir tabloda gösterin ve $0$'a ne kadar hızlı yakınsadıklarını betimleyin.
3. $n! \lVert V_N^n \rVert$ için bir tablo yapın. Ne gözlemliyorsunuz?
:::

::: exercise exr:sptr-lean {level=2 lean=true}
Mathlib'de `spectrum ℂ a`, karmaşık bir cebirin bir $a$ elemanının spektrumudur ve `spectrum.nonempty a`, aşikâr olmayan karmaşık bir Banach cebiri için onun boş olmadığını söyler.

1. Her $a$ için `¬ IsUnit (algebraMap ℂ A z - a)` olan bir $z \in \mathbb{C}$ bulunduğunu Lean'de ifade edin ve `spectrum.nonempty a` ile ispatlayın.
2. `spectrum.nonempty`'nin hangi varsayımı @thm:sptr-nonempty teoreminin $X \ne \{0\}$ koşuluna, hangisi $X$'in tamlığına karşılık gelir? Sonucu $A = B(X)$'e uygulayın.
:::

::: lean exr:sptr-lean
:::
