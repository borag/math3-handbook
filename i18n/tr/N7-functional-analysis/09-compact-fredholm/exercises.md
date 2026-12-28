---
title: "Alıştırmalar"
source: content/N7-functional-analysis/09-compact-fredholm/exercises.md
source_hash: "0b4bfc09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fred-degenerate-rank {level=1}
$a_1, \dots, a_m, b_1, \dots, b_m$, $[0, 1]$ üzerinde sürekli ve $T$, $L^2[0, 1]$ üzerinde çekirdeği $\sum_{i=1}^m a_i(x) b_i(y)$ olan integral operatörü olsun.

1. $T$'nin görüntü kümesinin $a_1, \dots, a_m$'nin germesinin içinde olduğunu ve $b_1, \dots, b_m$ doğrusal bağımsız ise ona eşit olduğunu gösterin.
2. Çekirdeği $(x + y)^2$ olan integral operatörünün rankını bulun.
3. $K$'nin görüntü kümesinin sonsuz boyutlu olduğunu gösterin.
:::

::: exercise exr:fred-diagonal {level=1}
$d = (d_n)$ sınırlı bir dizi ve $1 \le p < \infty$ olmak üzere $\ell^p$ üzerinde ya da $c_0$ üzerinde $T_d x = (d_1 x_1, d_2 x_2, \ldots)$ olsun. $T_d$'nin ancak ve ancak $d_n \to 0$ ise kompakt olduğunu gösterin.
:::

::: exercise exr:fred-distance-compact {level=1}
1. Her kompakt $T \in B(\ell^2)$ için $\lVert S - T \rVert \ge 1$ olduğunu gösterin. @prop:fred-weak-to-norm önermesini kullanın.
2. $L^2[0, 1]$ içinde $u_n = \sqrt{n} \, \mathbf{1}_{[1 - 1/n, 1]}$ olsun. $u_n \rightharpoonup 0$ ve $\lVert M u_n \rVert \to 1$ olduğunu gösterin. $L^2[0, 1]$ üzerindeki her kompakt $T$ için $\lVert M - T \rVert \ge 1$ olduğunu çıkarın.
:::

::: exercise exr:fred-sum-kernel {level=2}
Gerçek skalerler alın ve $T$, $C[0, 1]$ üzerinde çekirdeği $x + y$ olan integral operatörü olsun.

1. $f - \lambda T f = 1$ denklemini çözün. Hangi $\lambda$ için çözüm yoktur ya da birden çok çözüm vardır?
2. $\lambda_0 = 4 \sqrt3 - 6$ olsun. $I - \lambda_0 T$'nin çekirdeğini bulun. $f - \lambda_0 T f = a + b x$ hangi $a, b \in \mathbb{R}$ için çözülebilir?
:::

::: exercise exr:fred-shift-powers {level=2}
$\ell^2$ üzerinde:

1. $\operatorname{ind} S^k = -k$ ve $\operatorname{ind} (S^*)^k = k$ olduğunu gösterin.
2. $j, k \ge 0$ için $S^j (S^*)^k$'nin bir Fredholm operatörü olduğunu gösterin ve indeksini bulun. $j = k$ iken çekirdeğini bulun.
3. $k \ge 1$ ve her kompakt $T$ için $S^k + T$'nin tersinir olmadığını gösterin.
:::

::: exercise exr:fred-ideal-hilbert {level=2}
$H$, @def:sptr-hilbert-adjoint tanımındaki $T^*$ eşleniğiyle bir Hilbert uzayı olsun.

1. $T \in B(H)$'nin ancak ve ancak $T^* T$ kompakt ise kompakt olduğunu gösterin. $\lVert T x \rVert^2 = \langle x, T^* T x \rangle$ eşitliğini kullanın.
2. $\mathcal{J} \ne \{0\}$, $B(\ell^2)$'nin iki yanlı bir ideali olsun. $\mathcal{J}$'nin her $x \mapsto \langle u, x \rangle v$ operatörünü, dolayısıyla sonlu ranklı her operatörü içerdiğini gösterin.
3. $B(\ell^2)$'nin kapalı, iki yanlı her $\mathcal{J} \ne \{0\}$ idealinin bütün kompakt operatörleri içerdiğini çıkarın.
:::

::: exercise exr:fred-rank-two-spectrum {level=2}
Karmaşık skalerler alın. $T$, $L^2[0, 1]$ üzerinde, sürekli $a_i, b_i$ ve doğrusal bağımsız $a_1, \dots, a_m$ ile çekirdeği $\sum_{i=1}^m a_i(x) b_i(y)$ olan integral operatörü olsun. Kısım 9.1'deki gibi $B_{ij} = \int_0^1 b_i a_j$ olsun.

1. $z \ne 0$'ın, ancak ve ancak $B$ matrisinin bir özdeğeri ise $T$'nin bir özdeğeri olduğunu ve özuzayların boyutlarının aynı olduğunu gösterin.
2. Madde 1, $[0, 2\pi]$ üzerinde, integraller $[0, 2\pi]$ üzerinden alınarak geçerlidir. $L^2[0, 2\pi]$ üzerinde çekirdeği $\cos(x - y)$ olan integral operatörünün spektrumunu ve özuzaylarını bulun.
:::

::: exercise exr:fred-power-compact {level=3}
$X$ karmaşık bir Banach uzayı ve $T \in B(X)$, bir $m \ge 1$ için $T^m$ kompakt olan bir operatör olsun. $z \ne 0$ olsun.

1. $z^m - T^m = (z - T) Q = Q (z - T)$ olan ve $T$'nin bir polinomu olan bir $Q$ operatörü bulun.
2. $z - T$'nin, indeksi $0$ olan bir Fredholm operatörü olduğunu gösterin. @prop:fred-open önermesini $0 \le t \le 1$ için $z - t T$ yolu boyunca kullanın.
3. $z - T$'nin ancak ve ancak örten ise birebir olduğunu ve $\sigma(T)$'nin sayılabilir olduğunu, olabilecek tek yığılma noktasının $0$ olduğunu çıkarın.
4. $\ell^2 \times \ell^2$ üzerinde $T(x, y) = (y, 0)$ olsun. $T$'nin kompakt olmadığını, $T^2 = 0$ ve $\sigma(T) = \{0\}$ olduğunu gösterin.
:::

::: exercise exr:fred-alternative-index {level=3}
Bu alıştırma @thm:fred-alternative teoremini indeksle ispatlar. $T \in B(X)$ kompakt olsun.

1. $I - T$'nin görüntü kümesinin koboyutunun sonlu olduğunu gösterin. Yalnızca @thm:fred-schauder ve @thm:fred-riesz teoremlerini ve @prop:fred-solvability önermesinin 2. maddesinin ispatının birinci yarısını kullanın.
2. $I - t T$ yolu boyunca uygulanan @prop:fred-open önermesinden $\operatorname{ind} (I - T) = 0$ olduğunu çıkarın.
3. @thm:fred-alternative teoreminin 1. maddesini çıkarın.
4. $I - T$'nin görüntü kümesinin koboyutunun $\dim \ker(I - T')$ olduğunu gösterin ve @thm:fred-alternative teoreminin 2. maddesini çıkarın. Hiçbir adımın teoremi kullanmadığını kontrol edin.
:::

::: exercise exr:fred-schauder-weak-star {level=3}
Bu alıştırma @thm:fred-schauder teoremini zayıf-yıldız topolojiyle ispatlar. $T \in B(X, Y)$ kompakt ve $(g_n)$, $Y^*$ içinde sınırlı bir dizi olsun.

1. $T(X)$'in $Y_0$ kapanışının ayrılabilir olduğunu gösterin.
2. Bir $(g_{n_k})$ alt dizisinin $Y_0$'ın her noktasında yakınsadığını gösterin. @prop:wtop-sequential önermesini kullanın.
3. $(g_{n_k})$'nin, $T(\overline{B}_X)$'in kompakt kapanışı üzerinde düzgün yakınsadığını gösterin ve $(T' g_{n_k})$'nin $X^*$ içinde yakınsadığını çıkarın.
4. $S \in B(X, Y)$, $S'$ kompakt olan bir operatör olsun. 1, 2 ve 3. maddeleri $S'$'ye uygulayın ve $S$'nin kompakt olduğunu çıkarın.
:::

::: exercise exr:fred-coordinate-projections {level=3}
$X$, $1 \le p < \infty$ olmak üzere $\ell^p$ ya da $c_0$ ve $P_n x = (x_1, \dots, x_n, 0, \ldots)$ olsun.

1. Her kompakt $L \subseteq X$ kümesinde, $y \in L$ için $P_n y \to y$ yakınsamasının düzgün olduğunu gösterin.
2. $Z$ bir Banach uzayı olmak üzere her kompakt $T \in B(Z, X)$'in, sonlu ranklı $P_n T$ operatörlerinin normda limiti olduğunu çıkarın.
3. $\ell^1$ üzerinde $T x = (\sum_k x_k) e_1$ olsun. Her $n$ için $\lVert T - T P_n \rVert = 1$ olduğunu gösterin.
:::

::: exercise exr:fred-fredholm1903 {level=4 source=fredholm1903}
Fredholm teorisini bir determinant üzerine kurdu. $k$, $[0, 1]^2$ üzerinde sürekli ve karmaşık değerli olsun ve şöyle tanımlansın:
$$ c_n = \int_0^1 \!\! \cdots \! \int_0^1 \det \big( k(x_i, x_j) \big)_{i, j \le n} \, dx_1 \cdots dx_n , \qquad d(\lambda) = \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} \, c_n , $$
burada $c_0 = 1$'dir.

1. $\sum_{i=1}^m a_i(x) b_i(y)$ çekirdeği ve Kısım 9.1'in $B$ matrisi için, $c_n$'nin, $B$'nin $n$ boyutlu esas minörlerinin toplamının $n!$ katı olduğunu gösterin. $d(\lambda) = \det(I - \lambda B)$ olduğunu çıkarın.
2. $1 + x y$ çekirdeği için $d$'yi iki yoldan hesaplayın.
3. $|k| \le \beta$ olsun. $|\det(v_1, \dots, v_n)| \le \prod_i |v_i|$ Hadamard eşitsizliğiyle $|c_n| \le n^{n/2} \beta^n$ olduğunu gösterin. Her sürekli çekirdek için $d$'nin, $\lambda$'nın bir tam fonksiyonu olduğunu çıkarın.
:::

::: exercise exr:fred-riesz1918 {level=4 source=riesz1918}
$X$ bir Banach uzayı ve $T \in B(X)$ kompakt olsun; $N_k$ ve $R_k$, Kısım 9.4'ün zincirleri olsun. $p$ ve $q$, @prop:fred-chains önermesinin en küçük tam sayıları olsun.

1. $p = q$ olduğunu gösterin.
2. $X = N_p \oplus R_p$ olduğunu ve $T$'nin $N_p$'yi ve $R_p$'yi kendi içlerine gönderdiğini gösterin.
3. $I - T$'nin $R_p$'yi, sınırlı bir tersle, kendi üzerine gönderdiğini ve $N_p$ üzerinde $(I - T)^p = 0$ olduğunu gösterin.
4. @ex:fred-chains-example örneğinde $p$, $N_p$ ve $R_p$'yi bulun.
:::

::: exercise exr:fred-nystrom-compute {level=2 compute=true}
$\lambda = 1$, $2$ ve $2.9$ ve $n = 10$, $100$ ve $1000$ düğümle, $f - \lambda A f = 1$ için @alg:fred-nystrom algoritmasını yamuk kuralıyla kullanın.

1. $x = 1$'deki hatayı tabloda gösterin. Hatanın $C h^2$ gibi davrandığını gösterin ve $C$'yi $\lambda$'nın bir fonksiyonu olarak bulun.
2. $\lambda = 2.9$ için hatanın neden $\lambda = 1$ için olduğundan çok daha büyük olduğunu açıklayın.
:::

::: exercise exr:fred-lean {level=2 lean=true}
Lean'de Mathlib ile, `X` karmaşık bir Banach uzayı, `T : X →L[ℂ] X` kompakt ve `c ≠ 0` olsun. @thm:fred-spectrum teoremindeki gibi, `c`'nin `T`'nin bir özdeğeri olduğunu ya da rezolvent kümesinde olduğunu ispatlayın. `hT.hasEigenvalue_or_mem_resolventSet hc` kullanın.
:::

::: lean exr:fred-lean
:::

::: exercise exr:fred-completely-continuous {level=3}
$x_n \rightharpoonup x$ olması normda $T x_n \to T x$ veriyorsa $T \in B(X, Y)$ operatörü tümüyle süreklidir.

1. $X$ refleksif olsun. Tümüyle sürekli her $T$'nin kompakt olduğunu gösterin. @thm:wtop-reflexive-ball teoremini kullanın.
2. $\ell^1$'in özdeşliğinin tümüyle sürekli olduğunu ve kompakt olmadığını gösterin. Kısım 7.2'nin Schur teoremini kullanın.
:::

::: exercise exr:fred-diagonal-fredholm {level=2}
1. @exr:fred-diagonal alıştırmasının gösterimiyle $\ell^2$ üzerinde, $T_d$'nin ancak ve ancak $0$ olan $d_n$'lerin sayısı sonlu ve $\liminf |d_n| > 0$ ise bir Fredholm operatörü olduğunu gösterin. İndeksi bulun.
2. $L^2[0, 1]$ üzerinde $M$'nin bir Fredholm operatörü olmadığını gösterin.
:::

::: exercise exr:fred-bifurcation {level=2}
Gerçek skalerler ve $\lambda \in \mathbb{R}$ alın. $u \in C[0, 1]$ için $u(x) = \lambda x \int_0^1 y \sin u(y) \, dy$ denklemini ele alın.

1. $\varphi(a) = \int_0^1 y \sin(a y) \, dy$ olmak üzere, her çözümün $a = \lambda \varphi(a)$ ile $u = a x$ olduğunu gösterin.
2. $|\lambda| \le 3$ için tek çözümün $u = 0$ olduğunu gösterin.
3. Her $\lambda > 3$ için bir $u \ne 0$ çözümü olduğunu gösterin.
:::
