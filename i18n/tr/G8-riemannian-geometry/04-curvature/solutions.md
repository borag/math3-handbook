---
title: "Çözümler"
source: content/G8-riemannian-geometry/04-curvature/solutions.md
source_hash: "e416b6cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcur-opening
1. $9$ ikinci türev ve $8$ tane $c$ katsayısı vardır ve fark $1$'dir.
2. $c$ katsayıları $\partial_k \partial_l g_{ij}(0)$'a $c^j_{ikl} + c^i_{jkl}$ ekler. Dolayısıyla üç terim $c^2_{112} + c^1_{122}$, $-c^2_{112}$ ve $-c^1_{122}$ kadar değişir ve bunların toplamı $0$'dır.
:::

::: answer chk:rcur-tensor
1. Form ilk iki indise göre çarpık simetrik olduğundan $R_{1122} = 0$ ve $R_{1123} = 0$'dır. Öbür ikisi, bir düzlemin $\mp K$'si çarpı bir alanın karesidir.
2. $R$, tabanı $e_1 \wedge e_2$, $e_1 \wedge e_3$, $e_2 \wedge e_3$ olan $\Lambda^2$ üzerinde simetrik bir formdur. Dolayısıyla $R_{1212}, R_{1313}, R_{2323}, R_{1213}, R_{1223}, R_{1323}$ yeter.
3. Hayır. Düzlemin bir açık kümesinde her kapalı eğri boyunca taşıma birim dönüşümdür. Bir koninin tepesi çevresinde ise birim dönüşüm olmayan bir dönmedir.
:::

::: answer chk:rcur-sectional
1. $f = e^r$ ile $K = -f''/f = -1$ elde ederiz.
2. $0$'dan $1/r^2$'ye kadar bütün değerler.
3. $\beta = 90^\circ - \alpha$ alın. O zaman $K = 2 \sin^2\alpha \cos^2\alpha = \frac{1}{2} \sin^2 2\alpha$'dır ve bu, $\alpha = 22.5^\circ$ için $\frac{1}{4}$'tür.
:::

::: answer chk:rcur-ricci
1. $\operatorname{Ric}$, birinci çarpan üzerinde $S^2$'nin metriğidir, $\mathbb{R}$ üzerinde ise $0$'dır ve $\operatorname{scal} = 2$'dir. Einstein değildir.
2. $\operatorname{Ric} = \frac{3}{r^2} g$'dir, dolayısıyla $r = \sqrt{3}$'tür.
3. $d\lambda = \frac{n}{2} d\lambda$'dan $d\lambda = 0$'a geçilen adımda.
:::

::: answer chk:rcur-small
1. Daha uzundur. @eq:rcur-circle gereğince uzunluk yaklaşık $0.2\pi (1 + \frac{0.01}{6})$'dır, dolayısıyla fark yaklaşık $0.00105$'tir.
2. Hacimleri $\omega_4 r^4 (1 + O(r^4))$'tür. Manifold düz olmadığı hâlde ilk düzeltme sıfırdır.
3. $g_{ij} = \delta_{ij} - \frac{k}{3} \big( |x|^2 \delta_{ij} - x^i x^j \big) + O(|x|^3)$.
:::

::: answer chk:rcur-submanifolds
1. $\nu = (x, y, 0)$ olsun ve $\partial_\theta$ çemberler boyunca birim alan olsun. O zaman $\mathrm{II}(\partial_\theta, \partial_\theta) = -\nu$ ve $\mathrm{II}(\partial_\theta, \partial_z) = \mathrm{II}(\partial_z, \partial_z) = 0$'dır. Dolayısıyla $K = \langle -\nu, 0 \rangle - 0 = 0$'dır.
2. $\mathrm{II} = 0$ ile @eq:rcur-gauss-sectional gereğince $1$'dir.
3. Ortonormal bir taban için $\mathrm{II}(e_2, e_2) = -\mathrm{II}(e_1, e_1)$'dir. Dolayısıyla $K = -|\mathrm{II}(e_1, e_1)|^2 - |\mathrm{II}(e_1, e_2)|^2 \le 0$'dır.
:::

::: answer chk:rcur-computing
1. $f'' = 0$ için, dolayısıyla $f(r) = ar + b$.
2. $\Delta u = 4$'tür ve düzlem için $K = 0$'dır. Dolayısıyla $K' = -4 e^{-2(x^2 + y^2)}$'dir.
3. Böyle bir haritada $W = 0$'dır. Metrik Einstein'dır, dolayısıyla $R$, $g \odot g$'nin bir katı ve $K$ sabit olurdu. Ama $K$, $0$ ve $1$ değerlerini alır.
:::

::: answer chk:rcur-groups
1. $X = (X_1, X_2)$ ile $Y = (Y_1, Y_2)$'nin düzlemi, $[X_1, Y_1] = 0$ ve $[X_2, Y_2] = 0$ ise düzdür. $SU(2)$'nin Lie cebirinde bu, $X_i$ ile $Y_i$'nin orantılı olduğu anlamına gelir. Demek ki düz düzlemler, bir $(A, 0)$ ile bir $(0, B)$'nin gerdiği düzlemlerdir.
2. Onların üzerinde $K_M \le K_N \le 0$'dır.
3. $\operatorname{Ric}(e_1, e_1) = \operatorname{Ric}(e_2, e_2) = 4 - 2\varepsilon^2$ ve $\operatorname{Ric}(e_3, e_3) = 2\varepsilon^2$'dir. Dolayısıyla $\varepsilon < \sqrt{2}$ için.
:::

::: answer chk:rcur-gauss-bonnet
1. $\chi(\mathbb{R}P^2) = 1$'dir, dolayısıyla integral $2\pi$'dir.
2. $\chi < 0$ olanların. Bu; küreyi, $\mathbb{R}P^2$'yi, simidi ve Klein şişesini dışarıda bırakır.
3. Köşelerde indeksi $1$ olan $4$, kenarlarda indeksi $-1$ olan $6$ ve yüzlerde indeksi $1$ olan $4$ sıfır vardır. Toplam $2$'dir.
:::

## Alıştırmalar

::: solution exr:rcur-sphere-line
$w$, $\mathbb{R}$ boyunca birim vektör olsun ve $u, v$ düzlemin ortonormal bir tabanı olsun. @eq:rcur-product içindeki gibi $K = |u_1 \wedge v_1|^2$'dir; bu, $T S^2$'ye izdüşümün alanının karesidir. Bu $\langle \nu, w \rangle^2$'dir. $0$'dan $1$'e kadar bütün değerler ortaya çıkar.
:::

::: solution exr:rcur-sphere-ricci
$K = 1/r^2$'dir, dolayısıyla $\operatorname{Ric} = \frac{n-1}{r^2} g$ ve $\operatorname{scal} = \frac{n(n-1)}{r^2}$'dir. $r = \sqrt{n-1}$ için $\operatorname{Ric} = g$'dir.
:::

::: solution exr:rcur-r-fourth
$f = r^2$ ile $K = -f''/f = -2/r^2$ elde ederiz. $r \to 0$ iken bunun limiti yoktur, dolayısıyla metrik genişlemez. Kısım 1.3'ün $f'(0) = 1$ koşulu da sağlanmaz.
:::

::: solution exr:rcur-ball-scal
$\sin r \cos r = \frac{1}{2} \sin 2r = r - \frac{2}{3} r^3 + \frac{2}{15} r^5 - \frac{4}{315} r^7 + \dots$. Dolayısıyla oran $1 - \frac{1}{5} r^2 + \frac{2}{105} r^4 - \dots$'dir. @eq:rcur-ball gereğince $\frac{\operatorname{scal}}{6 \cdot 5} = \frac{1}{5}$ ve $\operatorname{scal} = 6$'dır.
:::

::: solution exr:rcur-pair-symmetry
$R(x, y, z, w)$ için $xyzw$ yazın. $x, y, z, w$'nin dört devirli sırası için özellik 2 şunu söyler:
$$ \begin{aligned} xyzw + yzxw + zxyw &= 0 , & \quad yzwx + zwyx + wyzx &= 0 , \\ zwxy + wxzy + xzwy &= 0 , & \quad wxyz + xywz + ywxz &= 0 . \end{aligned} $$
Dördünü de toplayın. Form son iki argümana göre çarpık simetrik olduğundan $xyzw + xywz = 0$'dır ve aynı biçimde $yz$, $zw$ ve $wx$ ile başlayan terimler götürülür. Geriye $zxyw + xzwy + wyzx + ywxz = 0$ kalır. Özellik 1 gereğince $xzwy = zxyw$ ve $wyzx = ywxz = -ywzx$'tir. Dolayısıyla $2 \, zxyw - 2 \, ywzx = 0$'dır; bu, $z, x, y, w$ için özellik 3'tür.
:::

::: solution exr:rcur-einstein-three
$\operatorname{Ric} = \lambda g$ olsun ve ortonormal bir taban için $K_{ij} = K(e_i, e_j)$ olsun. O zaman $K_{12} + K_{13} = K_{12} + K_{23} = K_{13} + K_{23} = \lambda$'dır. Dolayısıyla $K_{12} = K_{13} = K_{23} = \frac{\lambda}{2}$'dir. Her düzlemi böyle bir tabanın ilk iki vektörü gerer, dolayısıyla onun için $K = \frac{\lambda}{2}$'dir. Tanım gereğince $\lambda$ bir sabittir.
:::

::: solution exr:rcur-product
1. @exr:lcc-product gereğince $R(X, Y)Z = R_1(X_1, Y_1)Z_1 + R_2(X_2, Y_2) Z_2$'dir. Dolayısıyla $\operatorname{Ric}(Y, Z) = \operatorname{Ric}_1(Y_1, Z_1) + \operatorname{Ric}_2(Y_2, Z_2)$ ve $\operatorname{scal} = \operatorname{scal}_1 + \operatorname{scal}_2$'dir.
2. Ancak ve ancak aynı $\lambda$ sabitiyle $\operatorname{Ric}_1 = \lambda g_1$ ve $\operatorname{Ric}_2 = \lambda g_2$ ise.
3. Çarpım metriği için olamaz: $M_1$'e teğet $X$ ve $M_2$'ye teğet $Y$ için $R(X, Y)Y = 0$, dolayısıyla $K(X, Y) = 0$'dır.
:::

::: solution exr:rcur-torus-four
$x_s = (-\sin s, \cos s, 0, 0)$ ve $x_t = (0, 0, -\sin t, \cos t)$ alanları ortonormaldir. $x_{ss} = -(\cos s, \sin s, 0, 0)$ ve $x_{tt} = -(0, 0, \cos t, \sin t)$ ikinci türevleri simide normaldir ve $x_{st} = 0$'dır. Dolayısıyla $\mathrm{II}(x_s, x_s) = x_{ss}$, $\mathrm{II}(x_t, x_t) = x_{tt}$, $\mathrm{II}(x_s, x_t) = 0$ ve $\vec{H} = -x$'tir. Demek ki $K = \langle x_{ss}, x_{tt} \rangle - 0 = 0$'dır.
:::

::: solution exr:rcur-so-three
1. Birim elemandaki metrik, $3$ boyutlu bir uzay olan Lie cebiri üzerinde, bütün $\operatorname{Ad}(h)$'lerin koruduğu bir iç çarpımdır. @thm:lgp-su2-so3 gereğince bu dönüşümler, @ex:rmet-su2 içindeki iç çarpım için bütün dönmelerdir. Onun birim küresi üzerinde geçişlidirler. Dolayısıyla yeni norm bu küre üzerinde sabittir ve metrik, $S^3$ birim küresinin metriğinin sabit bir $c^2$ katıdır. Onun için $K = 1/c^2$'dir.
2. Eksenler etrafındaki dönmelerin, $E_i v = e_i \times v$ olan üç $E_i$ matrisi ortonormaldir ve devirli kopyalarıyla birlikte $[E_1, E_2] = E_3$'tür. Ortonormal $X, Y$ için parantez, uzunluğu $1$ olan vektörel çarpımdır. Dolayısıyla $K = \frac{1}{4}$'tür. Demek ki geri çekilmiş metrikle $SU(2)$, yarıçapı $2$ olan bir küredir ve hacmi $2\pi^2 \cdot 8$'dir. $SO(3)$'ü iki kez örter, dolayısıyla $SO(3)$'ün hacmi $8\pi^2$'dir.
:::

::: solution exr:rcur-zero-weyl
$k$ sabit eğriliği için $R = \frac{k}{2} g \odot g$'dir. Bu, $P = \frac{k}{2} g$ ile $P \odot g$'dir, dolayısıyla @prop:rcur-decomposition içindeki teklik gereğince $W = 0$'dır.

$\mathbb{R}^n \setminus \{ 0 \}$'ın metriği, $t = \log r$ ile $dr^2 + r^2 ds^2 = r^2 (dt^2 + ds^2)$'dir. Dolayısıyla $\mathbb{R} \times S^{n-1}$'in $dt^2 + ds^2$ metriği, düz bir metriğin $e^{-2t}$ katıdır ve @prop:rcur-conformal gereğince $W = 0$'dır. $S^1 \times S^{n-1}$ çarpımı $\mathbb{R} \times S^{n-1}$'e yerel olarak izometriktir.

$S^2 \times \mathbb{H}^2$ için $g_1$ ve $g_2$, çarpım üzerinde formlar olarak, çarpanların metrikleri olsun. O zaman $R = \frac{1}{2} g_1 \odot g_1 - \frac{1}{2} g_2 \odot g_2 = \frac{1}{2} (g_1 - g_2) \odot (g_1 + g_2)$'dir. Dolayısıyla $P = \frac{1}{2}(g_1 - g_2)$ ile $R = P \odot g$ ve $W = 0$'dır.

$S^2 \times S^2$ için $\operatorname{Ric} = g$'dir, dolayısıyla $P$, $g$'nin bir katıdır. $W$, $0$ olsaydı $K$ sabit olurdu. Ama $K$, $0$ ve $1$ değerlerini alır.
:::

::: solution exr:rcur-motions
1. $(z_0, \varphi_0)$ ile sol öteleme $(z, \varphi) \mapsto (e^{i\varphi_0} z + z_0, \varphi + \varphi_0)$'dır. Karmaşık sayılar olarak $E_1 = e^{i\varphi}$ ve $E_2 = i e^{i\varphi}$'dir ve diferansiyel onları $e^{i\varphi_0}$ ile çarpar. Dolayısıyla görüntü noktasındaki aynı alanlara giderler, $E_3$ de öyle. $E_1, E_2$ döndürülmüş bir taban olduğundan metrik $dx^2 + dy^2 + d\varphi^2$'dir. Bu düzdür.
2. $[E_1, E_2] = 0$, $[E_3, E_1] = E_2$ ve $[E_2, E_3] = E_1$'dir. $e_1 = E_1$, $e_2 = \frac{1}{c} E_2$, $e_3 = E_3$ için bu $[e_2, e_3] = \frac{1}{c} e_1$, $[e_3, e_1] = c \, e_2$, $[e_1, e_2] = 0$'dır. @exr:rcur-milnor alıştırmasının gösterimiyle $\mu_1 = \frac{1}{2}(c - \frac{1}{c}) = -\mu_2$ ve $\mu_3 = \frac{1}{2}(c + \frac{1}{c})$'dir. Dolayısıyla $\operatorname{Ric}$'in matrisi, elemanları $-\frac{1}{2}(c^2 - c^{-2})$, $\frac{1}{2}(c^2 - c^{-2})$ ve $-\frac{1}{2}(c - \frac{1}{c})^2$ olan köşegen bir matristir. Metrik yalnızca $c = 1$ için düzdür.
:::

::: solution exr:rcur-heisenberg
1. $\theta^3 = dz - \frac{1}{2}(x \, dy - y \, dx)$ olsun. $(a, b, c)$ ile sol öteleme altında $dz$ formu $dz + \frac{1}{2}(a \, dy - b \, dx)$ olur, $\frac{1}{2}(x \, dy - y \, dx)$ ise $\frac{1}{2}((a + x) dy - (b + y) dx)$ olur. Dolayısıyla $\theta^3$ değişmez, $dx$ ve $dy$ de değişmez. $dx, dy, \theta^3$'ün dual çatısı $E_1 = \partial_x - \frac{y}{2} \partial_z$, $E_2 = \partial_y + \frac{x}{2} \partial_z$, $E_3 = \partial_z$'dir. Bunun sıfırdan farklı biricik parantezi $[E_1, E_2] = \frac{1}{2} \partial_z + \frac{1}{2} \partial_z = E_3$'tür.
2. Bu, @exr:rcur-milnor alıştırmasının, $\mu_1 = \mu_2 = \frac{1}{2}$ ve $\mu_3 = -\frac{1}{2}$ ile $\lambda_1 = \lambda_2 = 0$, $\lambda_3 = 1$ durumudur. Dolayısıyla $K(E_1, E_2) = -\frac{3}{4}$ ve $K(E_1, E_3) = K(E_2, E_3) = \frac{1}{4}$'tür. $\operatorname{Ric}$, $-\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}$ ile köşegendir. İki işaret de ortaya çıkar.
3. $\partial_z$'li terimler götürüldüğünden $(at, bt, 0)$'daki hız vektörü $a \partial_x + b \partial_y = aE_1 + bE_2$'dir. Koszul formülü gereğince $\nabla_{E_1} E_1 = \nabla_{E_2} E_2 = 0$ ve $\nabla_{E_1} E_2 = \frac{1}{2} E_3 = -\nabla_{E_2} E_1$'dir. Dolayısıyla $aE_1 + bE_2$'nin kendisi boyunca türevi $\frac{1}{2} ab E_3 - \frac{1}{2} ab E_3 = 0$'dır.
:::

::: solution exr:rcur-flat-hypersurface
$M \subseteq \mathbb{R}^{n+1}$ kompakt olsun ve $p \in M$, $|x|$'in en büyük olduğu bir nokta olsun. O zaman $M$'nin birden çok noktası olduğundan $p \ne 0$'dır. $v \in T_pM$ bir birim vektör ve $\gamma$, $M$'de $\gamma(0) = p$, $\gamma'(0) = v$ olan bir eğri olsun. $|\gamma|^2$ fonksiyonunun $0$'da bir maksimumu vardır. Dolayısıyla $\langle p, v \rangle = 0$ ve $0 \ge \frac{1}{2} (|\gamma|^2)''(0) = |v|^2 + \langle \gamma''(0), p \rangle$'dir. Birincisi $\nu = -p/|p|$'nin bir birim normal vektör olduğunu söyler. İkincisi, $\langle \gamma''(0), \nu \rangle = \langle \mathrm{II}(v, v), \nu \rangle$ olduğundan, $\langle \mathrm{II}(v, v), \nu \rangle \ge \frac{1}{|p|}$ olduğunu söyler. Demek ki $S_\nu$'nün $p$'deki bütün $\kappa_i$ özdeğerleri pozitiftir. @eq:rcur-hypersurface gereğince $K(e_1, e_2) = \kappa_1 \kappa_2 > 0$'dır ve $M$ düz değildir.
:::

::: solution exr:rcur-warped-einstein
1. $f'^2 + kf^2$'nin türevi $2f'(f'' + kf) = 0$'dır. @eq:rcur-warped-ricci gereğince $\operatorname{Ric}(\partial_r, \partial_r) = (n-1)k$ ve $\operatorname{Ric}(\partial_r, X) = 0$'dır. $TN$ üzerinde şunu elde ederiz:
$$ \operatorname{Ric} = \big( (n-2)(f'^2 + kf^2) + kf^2 - (n-2) f'^2 \big) g_N = (n-1) k f^2 g_N . $$
Dolayısıyla $\operatorname{Ric} = (n-1) k \, g$'dir.
2. $0 < r < \pi$ için $n = 5$, $k = 1$ ve $f = \sin r$ alın. Koşul $\operatorname{Ric}_N = 3 g_N$'dir. Her çarpan için $K = 3$ olduğundan $N = S^2(\frac{1}{\sqrt{3}}) \times S^2(\frac{1}{\sqrt{3}})$ çarpımı bunu sağlar. O zaman $\operatorname{Ric} = 4g$'dir. Her çarpandan birer yön içeren bir düzlem için $K_N = 0$'dır, dolayısıyla @eq:rcur-warped gereğince onun için $K = -\cot^2 r \ne 1$'dir. Ama $\partial_r$'li düzlemler için $K = 1$'dir.
:::

::: solution exr:rcur-milnor
1. Dual formlar için $d\theta^1 = -\lambda_1 \theta^2 \wedge \theta^3$ ve devirli kopyaları geçerlidir. $\mu_1 + \mu_2 = \lambda_3$'tür ve öbürleri de böyledir. $\omega^1_2 = -\mu_3 \theta^3$, $\omega^2_3 = -\mu_1 \theta^1$, $\omega^3_1 = -\mu_2 \theta^2$ formları birinci yapı denklemini sağlar:
$$ -\omega^1_2 \wedge \theta^2 - \omega^1_3 \wedge \theta^3 = \mu_3 \, \theta^3 \wedge \theta^2 - \mu_2 \, \theta^2 \wedge \theta^3 = -\lambda_1 \, \theta^2 \wedge \theta^3 . $$
O zaman $\Omega^1_2 = d\omega^1_2 + \omega^1_3 \wedge \omega^3_2 = \mu_3 \lambda_3 \, \theta^1 \wedge \theta^2 + \mu_2 \mu_1 \, \theta^2 \wedge \theta^1$'dir. Dolayısıyla $K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$'dir. Aynı biçimde $K(e_1, e_3) = \mu_2 (\mu_1 + \mu_3) - \mu_1 \mu_3$'tür. Toplam $\operatorname{Ric}(e_1, e_1) = 2\mu_2 \mu_3$'tür. Her $\Omega^i_j$ yalnızca $\theta^i \wedge \theta^j$'yi içerir, dolayısıyla $i \ne j$ için $\operatorname{Ric}(e_i, e_j) = 0$'dır.
2. Üç sayının çarpımı $8 (\mu_1 \mu_2 \mu_3)^2 \ge 0$'dır. Hiçbir $\mu_i$, $0$ değilse bunlardan çift sayıda negatif olan vardır: $(+, +, +)$ ya da $(+, -, -)$. Yalnızca $\mu_3 = 0$ ise $2\mu_1 \mu_2 \ne 0$'dır ve öbür ikisi sıfırdır. $\mu_i$'lerin ikisi $0$ ise üç sayının hepsi sıfırdır.
3. $\mu_i$'lerden ikisinin toplamı bir $\lambda_k > 0$'dır, dolayısıyla en çok bir $\mu_i$ için $\mu_i \le 0$'dır. Hepsi pozitifse $(+, +, +)$ elde ederiz, örneğin $\lambda = (1, 1, 1)$ için. Biri negatifse $(+, -, -)$ elde ederiz, örneğin $\lambda = (1, 1, 3)$ için. Biri $0$ ise $(+, 0, 0)$ elde ederiz, örneğin $\lambda = (1, 1, 2)$ için. Öbür iki durum ortaya çıkmaz.
4. $\mu = (1, -1, 0)$, yani $\lambda = (-1, 1, 0)$, $(-, 0, 0)$ verir. $\mu = (1, 0, 0)$, yani $\lambda = (0, 1, 1)$, $(0, 0, 0)$ verir. Sıra farkıyla bu, @exr:rcur-motions alıştırmasındaki düz metriktir. Jacobi özdeşliği bütün $\lambda_i$'ler için geçerlidir, çünkü $[[e_1, e_2], e_3] = \lambda_3 [e_3, e_3] = 0$'dır ve devirli kopyalar da sıfırdır.
:::

::: solution exr:rcur-chern
1. $(f_1, f_2)$, $U \subseteq M$ üzerinde pozitif bir ortonormal çatı ve $\beta = \langle \nabla f_1, f_2 \rangle$ olsun. $U$ üzerindeki her birim vektör $e = \cos\psi \, f_1 + \sin\psi \, f_2$'dir, dolayısıyla $\pi^{-1}(U)$'nun koordinatları $U$'nun koordinatları ve $\psi$ açısıdır. Bir eğri boyunca $D_t e = (\psi' + \beta(\pi \circ e)') Je$'dir. Dolayısıyla $\alpha = d\psi + \pi^* \beta$'dır. Bu pürüzsüzdür ve @lem:rcur-index-sum ispatındaki gibi $d\alpha = \pi^* d\beta = -\pi^*(K \, dA)$'dır. Bir lif üzerinde $\alpha = d\psi$'dir ve integrali $2\pi$'dir.
2. $U$'yu $p_j$ çevresinde alın ve $C_r$, bir haritada $p_j$ çevresinde $r$ yarıçaplı pozitif çember olsun. O zaman $X^* \alpha = d(\psi \circ X) + \beta$'dır. Birinci terimin integrali, bütün küçük $r$'ler için, $X$'in $p_j$'deki indeksinin $2\pi$ katıdır. $\beta$'nın $C_r$ üzerindeki integrali $0$'a yakınsar.
3. $M_r$, $r$ yarıçaplı açık diskler çıkarılmış $M$ olsun. $\pi \circ X$ birim dönüşüm olduğundan $d(X^* \alpha) = X^* d\alpha = -K \, dA$'dır. Stokes teoremi $\int_{M_r} K \, dA = \sum_j \int_{C_r} X^* \alpha$ verir; burada çemberler disklerin yönlendirmesini taşır. $r \to 0$ iken sol taraf $\int_M K \, dA$'ya, sağ taraf $2\pi \sum_j \operatorname{ind}_{p_j}(X)$'e yakınsar. $X$, yalıtılmış sıfırları olan pürüzsüz bir alan ise bunu $X/|X|$'e uygulayın.
:::

::: solution exr:rcur-schwarzschild
1. Program, en çok $10^{-12}$ hatayla, $\operatorname{scal} = 0$ verir. Bir birim vektör için $\operatorname{Ric}$'in değerleri $\partial_r$ yönünde $-\frac{2}{r^3}$, kürelere teğet olarak $\frac{1}{r^3}$'tür. Bütün $m$'ler için tahmin $-\frac{2m}{r^3}$ ve $\frac{m}{r^3}$'tür.
2. $\rho$, $d\rho = (1 - \frac{2m}{r})^{-1/2} dr$ olan yay uzunluğu olsun ve $f(\rho) = r$ olsun. O zaman $f' = (1 - \frac{2m}{r})^{1/2}$'dir ve $(f'^2)' = \frac{2m}{r^2} f'$ olduğundan $f'' = \frac{m}{r^2}$'dir. $K_N = 1$ ile @eq:rcur-warped gereğince $\partial_\rho$'lu düzlemler için $K = -\frac{m}{r^3}$, kürelere teğet düzlemler için $K = \frac{1 - f'^2}{f^2} = \frac{2m}{r^3}$'tür. Toplamlar $-\frac{2m}{r^3}$ ve $-\frac{m}{r^3} + \frac{2m}{r^3} = \frac{m}{r^3}$'tür ve $\operatorname{scal} = 0$'dır.
:::

::: solution exr:rcur-lean
@exr:rcur-pair-symmetry alıştırmasının $y, z, x, w$ vektörleri için çözümü, özellik 2'nin dört örneğini ve özellik 1'in sekiz örneğini toplar. Katsayıları `linarith` taktiği bulur.

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  linarith [h₃ y z x w, h₃ z x w y, h₃ x w y z, h₃ w y z x, h₂ z x y w, h₂ x w y z,
    h₂ w y z x, h₂ y z x w, h₁ x y z w, h₂ y x z w, h₁ w z x y, h₂ z w x y]
```
:::
