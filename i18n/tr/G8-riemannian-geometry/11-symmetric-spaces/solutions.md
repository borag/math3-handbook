---
title: "Çözümler"
source: content/G8-riemannian-geometry/11-symmetric-spaces/solutions.md
source_hash: "409af5d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsym-opening
1. $\langle s_p x, s_p y \rangle = 4\langle x, p \rangle \langle y, p \rangle - 2\langle x, p \rangle \langle p, y \rangle - 2\langle x, p \rangle \langle p, y \rangle + \langle x, y \rangle = \langle x, y \rangle$. Bir sabit nokta için $x = \langle x, p \rangle p$'dir, dolayısıyla $p$ ya da $-p$'dir.
2. Evet: noktadan geçen ve ekseni dik açıyla kesen doğru çevresinde $180°$'lik dönme.
3. $A \mapsto 16A^{-1}$. Bu, $A \mapsto \frac{1}{4}A$ izometrisinden sonra ve $A \mapsto 4A$'dan önce uygulanan $S$'dir.
:::

::: answer chk:rsym-definition
1. Sonda: yeni jeodezik $2t_0$'a kadar gider ve bu yalnızca $t_0 > \frac{b}{2}$ için $b$'den sonradır.
2. Hayır. Tam değildir; bu, @thm:rsym-homogeneous ile çelişir.
3. Ekvatorun ekseni çevresinde $t$ açısıyla dönme. $t \in 2\pi\mathbb{Z}$ için birim dönüşümdür.
:::

::: answer chk:rsym-local
1. Hayır. $R$ üç vektörü bir vektöre götürür, dolayısıyla dört işaret birbirini götürür ve hiçbir koşul çıkmaz.
2. $\pi_1(L(5, 1)) \cong \mathbb{Z}/5$ olduğundan $M$ basit bağlantılı değildir. $L$ dönüşümü eğriliği korur.
3. Hayır. Yerel simetriktir, ama temel grubu değişmeli değildir; bu, @exr:rsym-abelian ile çelişir.
:::

::: answer chk:rsym-pairs
1. İkincisi ve üçüncüsü bozulabilir. Birincisi her alt grup için geçerlidir.
2. $K$ gömülüdür, dolayısıyla $G$'de $h_i \to e$, $K$'de $h_i \to e$ verir. Kapalıdır, dolayısıyla $G/K$ bir Hausdorff uzayıdır. Kompaktlık yalnızca @thm:rsym-pair teoremindeki iç çarpım için kullanılır.
3. $(a, a)$ elemanı $x \mapsto axa^{-1}$ ile, dolayısıyla $T_1U$ üzerinde $\mathrm{Ad}(a)$ ile etki eder. $\mathrm{SU}(2)$ için bunlar $\mathbb{R}^3$'ün dönmeleridir.
:::

::: answer chk:rsym-curvature
1. $R(X, Y)Z$ aynı kalır ve $K$, $c$'ye bölünür.
2. Yalnızca $[\mathfrak{p}, \mathfrak{p}] = 0$ ise, çünkü $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$ ve $\mathfrak{k} \cap \mathfrak{p} = 0$'dır. Aynı biçimde bir Lie üçlü sistemi ancak ve ancak değişmeliyse bir alt cebirdir.
3. @eq:rcur-cpn gereğince ortonormal $u, v$ için $R(u, v)v = u + 3\langle u, iv \rangle iv$'dir. $u = e_1$ ve $v = \frac{1}{\sqrt{2}}(ie_1 + e_2)$ alın. O zaman $\langle u, iv \rangle \ne 0$'dır ve $iv = \frac{1}{\sqrt{2}}(-e_1 + ie_2)$, $u$ ile $v$'nin düzleminde değildir.
:::

::: answer chk:rsym-duality
1. Üçünden hiçbiri. Çarpanlar $M_+ = S^2$ ve $M_- = \mathbb{H}^2$'dir ve $M_0$ bir noktadır.
2. Düzdür, çünkü @prop:rsym-dual gereğince $R^* = 0$'dır.
3. $i \cdot 1$ matrisi $\mathfrak{k}$'nin içindedir ve $\mathfrak{p}$'nin bütün elemanlarıyla değişmelidir.
:::

::: answer chk:rsym-spd
1. $\sqrt{2}\log 4 \approx 1.961$ ve $\sqrt{3}\log 4 \approx 2.401$.
2. Doğrusal bağımsız $V, W$ için, ancak ve ancak $VW = WV$ ise, çünkü $\operatorname{tr}([V, W]^2) = -|[V, W]|^2$'dir.
3. İki durumda da evet. Jeodezikler $4^t \cdot 1$ ve $\operatorname{diag}(1, 4^t)$'dir ve doğru parçaları üzerinde ilerlerler.
:::

::: answer chk:rsym-rank
1. İkisinin de rankı $2$'dir. Her çarpanda birer jeodezik, $S^2 \times \mathbb{H}^2$'nin bir düz altmanifoldunu verir.
2. İki elemanı eşit olanlar. Bunlar köşegen olmayan matrislerle değişmelidir.
3. $\mathbb{R}$ çarpanı. $n - 1$ rankına $1$ ekler.
:::

::: answer chk:rsym-uses
1. Evet. $C \supseteq \mathrm{O}(n)$ kompakt olsun. $\mathcal{P}_n$ Hadamard manifoldunda bir $P$ sabit noktası vardır. @cor:rsym-maximal-compact içindeki gibi $P = c \cdot 1$'dir, dolayısıyla $g \in C$ için $gg^{\mathsf{T}} = 1$'dir.
2. Hayır. Eşit ağırlıklar için $f$, en küçük değerini iki noktada alır; bunlar, verilen iki noktanın tam ortasındaki iki noktadır.
3. Değişmelidirler, dolayısıyla kütle merkezi $\operatorname{diag}(\sqrt[3]{8}, \sqrt[3]{27}) = \operatorname{diag}(2, 3)$'tür.
:::

## Alıştırmalar

::: solution exr:rsym-cylinder
$s(e^{i\theta}, y) = (e^{i(2a - \theta)}, 2b - y)$, çarpımın, noktayı koruyan ve oradaki türevi $-1$ olan bir izometrisidir. Bir sabit nokta için $y = b$ ve $e^{i\theta} = \pm e^{ia}$'dır. Demek ki iki sabit nokta vardır.
:::

::: solution exr:rsym-diagonal
$A^{-1}B = \operatorname{diag}(2, 1, \frac{1}{4})$'tür. Logaritmalar $\log 2$, $0$ ve $-2\log 2$'dir, dolayısıyla $d = \sqrt{5}\log 2 \approx 1.550$'dir. Matrisler değişmelidir, dolayısıyla orta nokta $A^{1/2}B^{1/2} = \operatorname{diag}(\sqrt{2}, 2, 2)$'dir.
:::

::: solution exr:rsym-rank-products
$S^2 \times S^2$ için $\mathfrak{p} = \mathfrak{p}_1 \oplus \mathfrak{p}_2$'dir ve parçalar birbiriyle değişmelidir. Değişmeli bir alt uzayın $\mathfrak{p}_1$ ve $\mathfrak{p}_2$'deki görüntüleri değişmelidir. $S^2$ için $K = 1$ olduğundan bunların boyutu en çok $1$'dir. Demek ki rank $2$'dir ve iki büyük çemberin çarpımı bir maksimal düz altmanifolddur. Simit düzdür, dolayısıyla rankı $2$'dir ve maksimal düz altmanifold $T^2$'dir.
:::

::: solution exr:rsym-h2-brackets
$[E_1, E_2] = 2U$, $[U, E_1] = -2E_2$ ve $[U, E_2] = 2E_1$'dir. Burada $\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$ ve $\mathfrak{k} = \mathbb{R}U$'dur. Demek ki $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$, $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$ ve $[\mathfrak{k}, \mathfrak{k}] = 0$'dır.
:::

::: solution exr:rsym-product
$M$ ve $N$ simetrikse $(x, y) \mapsto (s_p(x), s_q(y))$, $(p, q)$'daki simetridir.

Tersine, $s$, $M \times N$'nin $(p, q)$'daki simetrisi olsun. @thm:rsym-homogeneous gereğince çarpım tamdır, dolayısıyla $M$ tamdır. Her $x \in M$, bir $v$ için $\exp_p v$'dir. @eq:rsym-exp gereğince $s(\exp_p v, q) = (\exp_p(-v), q)$'dur. Demek ki $s$, $M \times \{q\}$'yu kendisine götürür ve $s \circ s = \mathrm{id}$ olduğundan kendisinin üzerine götürür. Kısıtlama, $M$'nin, sabit noktası $p$ olan ve oradaki türevi $-1$ olan bir izometrisidir. Aynısı $N$ için de geçerlidir.
:::

::: solution exr:rsym-transport
$c$, $i = 1, \dots, m$ için $p_{i-1}$'den $p_i$'ye giden jeodeziklerden oluşsun. @prop:rsym-transvection gereğince $i$'inci jeodezik boyunca paralel taşıma, $\varphi_i(p_{i-1}) = p_i$ olan bir $\varphi_i$ transveksiyonunun $p_{i-1}$'deki türevidir. Demek ki $c$ boyunca taşıma, $\varphi_m \circ \dots \circ \varphi_1$'in $p$'deki türevidir. $q = p$ ise bu izometri $p$'yi sabit bırakır.

$S^2$ üzerinde üçgenin köşeleri $e_1, e_2, e_3$ olsun. Üç transveksiyon sırasıyla $e_3$, $e_1$ ve $e_2$ çevresinde $90°$'lik dönmelerdir. Birincisi $e_2$'yi $-e_1$'e götürür, ikincisi $-e_1$'i korur, üçüncüsü onu $e_3$'e götürür. Demek ki çarpım $e_1$'i sabit bırakır ve $e_2$'yi $e_3$'e götürür. Bu, $p = e_1$ çevresinde $90°$'lik dönmedir.
:::

::: solution exr:rsym-invariance
@thm:rsym-spd gereğince $A \mapsto A^{-1}$ ve $A \mapsto CAC^{\mathsf{T}}$ dönüşümleri izometridir, dolayısıyla $d$'yi korurlar. $P$, $A$'dan $B$'ye jeodeziğin orta noktası olsun. @eq:rsym-exp gereğince onun $X \mapsto PX^{-1}P$ simetrisi $A$ ile $B$'nin yerini değiştirir.
:::

::: solution exr:rsym-closed-geodesics
@prop:rsym-converse önermesindeki gibi $M = G/K$ yazın. @prop:hori-isometry-compact gereğince $G$ grubu kompakttır. $X \in \mathfrak{p}$ bir birim vektör ve $T$, $\{\exp(tX)\}$'in $G$'deki kapanışı olsun. Kompakt bağlantılı değişmeli bir gruptur ve @thm:lgp-closed-subgroup teoreminin ispatı gereğince bir Lie grubudur. $\sigma(\exp tX) = \exp(-tX)$ olduğundan bütün $a \in T$ için $\sigma(a) = a^{-1}$'dir. Demek ki $T$'nin Lie cebiri $\mathfrak{p}$'nin içindedir. Değişmelidir ve $X$'i içerir, rank da $1$'dir; dolayısıyla $\mathbb{R}X$'tir. Demek ki $T$, boyutu $1$ olan kompakt bağlantılı bir grup, yani bir çemberdir ve bir $t > 0$ için $\exp(tX) = e$'dir. Dolayısıyla $\exp(tX)o$ kapalı bir jeodeziktir.

$Y$, $\mathfrak{p}$'de başka bir birim vektör olsun. $\mathbb{R}X$ ve $\mathbb{R}Y$ doğruları maksimal değişmelidir. @thm:rsym-maximal-flats gereğince $\mathrm{Ad}(k)X = \pm Y$ olan bir $k \in K$ vardır. Demek ki $k$ bir jeodeziği, belki ters yönle, öbürüne götürür ve periyotlar eşittir. Başka noktalardan çıkan jeodezikler için $G$'nin geçişli olduğunu kullanın.
:::

::: solution exr:rsym-determinant
$S = A^{-1/2}BA^{-1/2}$'nin özdeğerleri $\lambda_i > 0$ olsun. O zaman $\det\gamma(t) = \det A \, (\det S)^t = \det A \, (\frac{\det B}{\det A})^t$'dir. Bu, formüldür.

Doğru parçası üzerinde $(1 - t)A + tB = A^{1/2}((1 - t) + tS)A^{1/2}$'nin determinantı $\det A\prod_i(1 - t + t\lambda_i)$'dir. Logaritma içbükeydir, dolayısıyla $\log(1 - t + t\lambda_i) \ge t\log\lambda_i$'dir. $i$ üzerinden çarpım iddiayı verir. $0 < t < 1$ için logaritma yalnızca bütün $\lambda_i = 1$ ise eşitlik verir. Demek ki ikisi ancak ve ancak $A = B$ ya da $t \in \{0, 1\}$ ise eşittir.
:::

::: solution exr:rsym-abelian
*Her sınıf bir jeodezik ilmek içerir.* $\tilde{p}$, @cor:hori-covering-complete gereğince tam olan evrensel örtüde $p$'nin üzerinde olsun. $p$'deki bir $c$ ilmeği, $\tilde{p}$'den $p$'nin üzerindeki bir $\tilde{p}'$'ye bir yola yükselir. $\tilde{p}$'den $\tilde{p}'$'ye bir en kısa jeodeziğin uçları aynıdır, dolayısıyla görüntüsü $c$'nin sınıfında bir jeodezik ilmektir.

*Simetri onu ters çevirir.* $\gamma \colon \mathbb{R} \to M$, $\gamma(0) = \gamma(1) = p$ olan, sabit olmayan bir jeodezik olsun. Onun transveksiyonları için $\gamma(t + 1) = \tau_t\tau_1(p) = \tau_t(p) = \gamma(t)$'dir. Demek ki $s_p(\gamma(t)) = \gamma(-t) = \gamma(1 - t)$, yani ters yönde dolaşılan ilmektir.

Demek ki $\pi_1(M, p)$'nin $(s_p)_*$ homomorfizması $\alpha \mapsto \alpha^{-1}$'dir. Dolayısıyla bütün $\alpha, \beta$ için $\beta^{-1}\alpha^{-1} = (\alpha\beta)^{-1} = \alpha^{-1}\beta^{-1}$'dir ve grup değişmelidir.
:::

::: solution exr:rsym-cpn-dual
*Madde 1.* $\operatorname{Re} v^*w = 0$ olduğundan $\tau \in \mathbb{R}$ ile $v^*w = i\tau$'dur. Matrislerin çarpımı şunu verir:
$$ \begin{gathered} [X_v, X_w] = \begin{pmatrix} -2i\tau & 0 \\ 0 & wv^* - vw^* \end{pmatrix} , \\ [[X_v, X_w], X_w] = X_u \ \text{ burada } \ u = (wv^* - vw^*)w + 2i\tau w = 3i\tau w - v . \end{gathered} $$
@eq:rsym-curvature gereğince $K = \langle -u, v \rangle = 1 - 3\operatorname{Re}((i\tau w)^*v) = 1 + 3\tau^2$'dir. Burada $\tau^2 = \langle iw, v \rangle^2$'dir, dolayısıyla bu @eq:rcur-cpn eşitliğidir. Bütün $\tau \in [-1, 1]$ değerleri ortaya çıkar ve $1 \le K \le 4$'tür.

*Madde 2.* @prop:rsym-dual gereğince dual uzayın eğrilikleri $-4$'ten $-1$'e kadardır. $\tau = \pm 1$ için düzlem, $v$'nin karmaşık doğrusudur. $\tau = 0$ için $v^*w = 0$ olan bir düzlemdir. İki durumda da $u$ düzlemin içindedir, $X_v$ ile parantez de öyledir. Demek ki bu düzlemler Lie üçlü sistemleridir. $K = -4$ ve $K = -1$ olan tamamen jeodezik yüzeylere teğettirler (@prop:rsym-triple).
:::

::: solution exr:rsym-conjugate
@eq:rsym-curvature gereğince $R(Y, X)X = -[[Y, X], X] = -(\operatorname{ad} X)^2 Y$'dir. Sol taraf, $R$'nin simetrileri gereğince $Y$'ye göre simetriktir. $\gamma$ boyunca bir Jacobi alanını $j(t) \in \mathfrak{p}$ ile $J(t) = d(\exp tX)j(t)$ olarak yazın. $d(\exp tX)$ dönüşümleri paralel taşımadır ve $R$'yi korur. Demek ki $j'' = (\operatorname{ad} X)^2 j$'dir.

$\mathfrak{p}$'nin özvektörlerinden oluşan bir $e_1, \dots, e_N$ tabanında $j(0) = 0$ olan çözümler, $-\lambda^2$ özdeğeri için $\sin(\lambda t)e_j$'lerin, $0$ için $te_j$'lerin ve $\mu^2 > 0$ için $\sinh(\mu t)e_j$'lerin toplamlarıdır. Yalnızca birinci türün $t > 0$ olan sıfırları vardır ve bunlar $t = \frac{\pi m}{\lambda}$'dadır. $\gamma(t)$'nin katlılığı, özdeğeri $-\lambda^2 < 0$ ve $\lambda t \in \pi\mathbb{Z}$ olan $e_j$'lerin sayısıdır.

$S^n$ için $-1$ özdeğerinin katlılığı $n - 1$'dir ve eşlenik noktalar $\pi m$'dedir. $\mathbb{C}P^n$ ve $X = X_w$ için bir önceki çözüm, $iw$ üzerinde $-4$ özdeğerini, $v^*w = 0$ olan $2n - 2$ yön üzerinde $-1$ özdeğerini verir. Demek ki katlılık $\frac{\pi}{2}, \frac{3\pi}{2}, \dots$'de $1$, $\pi, 2\pi, \dots$'de $2n - 1$'dir. Kompakt olmayan tip için eğrilik $\le 0$'dır; bu, negatif özdeğer vermez ve eşlenik nokta yoktur.
:::

::: solution exr:rsym-polar
$A = gg^{\mathsf{T}}$ olsun. $1$'den $A$'ya jeodezik $A^t$'dir. $p = A^{1/2}$ onun orta noktası ve $k = p^{-1}g$ olsun. O zaman $kk^{\mathsf{T}} = p^{-1}Ap^{-1} = 1$'dir, dolayısıyla $k \in \mathrm{O}(n)$ ve $g = pk$'dir. Ayrıca $g = p'k'$ ise $p'^2 = gg^{\mathsf{T}} = A$'dır. Demek ki $p'$, $1$'den $A$'ya biricik jeodeziğin orta noktasıdır ve $p' = p$, $k' = k$'dir.

$(p, k) \mapsto pk$ dönüşümü pürüzsüzdür ve birebir örtendir. @thm:rsym-spd gereğince $\exp_1$ bir difeomorfizmadır, dolayısıyla $A^{1/2} = \exp_1(\frac{1}{2}\exp_1^{-1}(A))$, $A$'ya pürüzsüz olarak bağlıdır. Demek ki $p$ ve $k = p^{-1}g$, $g$'ye pürüzsüz olarak bağlıdır.
:::

::: solution exr:rsym-sl3
$V$'nin, özdeğerleri $\mu_1, \mu_2, \mu_3$ olan özvektörlerinden oluşan ortonormal bir taban alın. $[V, W]$'nin elemanları $(\mu_a - \mu_b)W_{ab}$'dir. Demek ki
$$ K(V, W) = -\tfrac{1}{4}|[V, W]|^2 = -\tfrac{1}{4}\sum_{a \ne b}(\mu_a - \mu_b)^2 W_{ab}^2 . $$
Burada $(\mu_a - \mu_b)^2 \le 2(\mu_a^2 + \mu_b^2) \le 2$ ve $\sum W_{ab}^2 \le 1$'dir, dolayısıyla $K \ge -\frac{1}{2}$'dir. @ex:rsym-spd2 örneğindeki düzlem, ilk iki koordinata yerleştirilince, $K = -\frac{1}{2}$ verir.

$K = 0$, ancak ve ancak $V$ ile $W$ değişmeliyse, yani aynı ortonormal tabanda köşegenseler geçerlidir. Bunlar, $1$'den geçen maksimal düz altmanifoldların teğet düzlemleridir.

$e^{tV}$'yi içeren bir maksimal düz altmanifold, $V \in \mathfrak{a}$ olan bir maksimal değişmeli alt uzaya, dolayısıyla $V$'nin üç ortogonal özdoğrusuna karşılık gelir. $\mu_a$'lar birbirinden farklıysa yalnız bir tane vardır. İkisi eşitse, onların düzlemindeki her ortogonal doğru çifti bir düz altmanifold verir ve bunlardan sonsuz sayıda vardır.
:::

::: solution exr:rsym-tori
Metrik, $\mathfrak{u}$ üzerinde $\mathrm{Ad}(U)$'nun koruduğu bir iç çarpım verir. Demek ki her $\operatorname{ad} A$ çarpık simetriktir ve $\langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$'dir.

*Madde 1.* $A \in \mathfrak{t}$ için $(\operatorname{ad} A)^2$ dönüşümleri simetriktir ve birbiriyle değişmelidir. Demek ki $\mathfrak{u}$'nun, $(\operatorname{ad} A)^2 e_j = q_j(A)e_j$ olan bir $e_j$ tabanı vardır ve $q_j(A)|e_j|^2 = -|[A, e_j]|^2$'dir. $q_j = 0$ ise $e_j$, $\mathfrak{t}$ ile değişmelidir, dolayısıyla maksimallik gereğince $e_j \in \mathfrak{t}$'dir. Öbür $q_j$ kuadratik formlarının sıfırları $\mathfrak{t}$'yi örtmez. $H$'yi bu sıfırların dışında seçin. $X = \sum x_j e_j$ için $[H, X] = 0$ ise bütün $j$'ler için $q_j(H)x_j = 0$'dır. Demek ki $X \in \mathfrak{t}$'dir.

*Madde 2.* $\varphi(u) = \langle \mathrm{Ad}(u)X, H \rangle$'nin kompakt $U$ grubu üzerindeki maksimumu $u$'da olsun ve $Y = \mathrm{Ad}(u)X$ olsun. Her $Z \in \mathfrak{u}$ için $\varphi(\exp(tZ)u)$'nun $t = 0$'daki türevi $0 = \langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$'dir. Demek ki $[Y, H] = 0$ ve $Y \in \mathfrak{t}$'dir.

*Madde 3.* $T$ ve $T'$, Lie cebirleri $\mathfrak{t}$ ve $\mathfrak{t}'$ olan maksimal simitler olsun. Bu cebirler maksimal değişmelidir: değişmeli bir $\mathfrak{s} \supseteq \mathfrak{t}$ için $\exp\mathfrak{s}$'nin kapanışı, Kısım 11.8'deki gibi, $T$'yi içeren bir simittir. $H' \in \mathfrak{t}'$, madde 1'deki gibi olsun. Madde 2 gereğince $\mathrm{Ad}(u)H' \in \mathfrak{t}$ olan bir $u$ vardır. $\mathfrak{t}$'nin bütün elemanları $\mathrm{Ad}(u)H'$ ile değişmelidir, dolayısıyla $\mathfrak{t} \subseteq \mathrm{Ad}(u)\mathfrak{t}'$'dür. İkisi de maksimaldir, dolayısıyla eşittirler ve $T = uT'u^{-1}$'dir.

$g \in U$ olsun. @cor:hori-group-exp gereğince bir $X \in \mathfrak{u}$ için $g = \exp X$'tir. Madde 2'deki $u$ ile $ugu^{-1} = \exp(\mathrm{Ad}(u)X) \in T$'dir. Demek ki $g$, $u^{-1}Tu$ maksimal simidinin içindedir.
:::

::: solution exr:rsym-negative
$M$ manifoldu tamdır, dolayısıyla $\tilde{M}$ tam, basit bağlantılı ve yerel simetriktir. @thm:rsym-global gereğince bir simetrik uzaydır. $K < 0$ ve $\dim \ge 2$ olduğundan $\operatorname{Ric} < 0$'dır. Demek ki kompakt olmayan tiptendir. Boyutu $2$ olan bir düz altmanifoldu olsaydı, @lem:rsym-flats ve @eq:rsym-curvature gereğince düz altmanifoldun teğet düzlemleri için $K = 0$ olurdu. Demek ki rank $1$'dir.

$X, Y$, $\mathfrak{p}$'de birim vektörler olsun. $\mathbb{R}X$ ve $\mathbb{R}Y$ doğruları maksimal değişmelidir, dolayısıyla @thm:rsym-maximal-flats gereğince bir $k \in K$ için $\mathrm{Ad}(k)X = \pm Y$'dir. İşaret $-1$ ise $k$'nin ardından $s_o$ simetrisini uygulayın. Demek ki $o$'yu sabit bırakan izometriler $o$'daki birim vektörler üzerinde geçişlidir. Uzay homojendir, dolayısıyla izometriler bütün birim teğet vektörler üzerinde geçişlidir.

Listeyi ispatsız ifade ediyoruz. Ölçek farkıyla $\tilde{M}$, $\mathbb{H}^n$'dir ya da $n \ge 2$ için $\mathbb{C}P^n$ karmaşık projektif uzayının ya da kuaterniyonik projektif uzayın dualidir ya da boyutu $16$ olan Cayley düzleminin dualidir [@helgason2001].
:::

::: solution exr:rsym-newton
$X$'te $L_i = \log(X^{-1/2}A_iX^{-1/2}) = U_i\operatorname{diag}(\mu)U_i^{\mathsf{T}}$ olsun. Gradyanın eksi işaretlisi $S = \sum w_iL_i$'dir. @exr:rsym-sl3 gereğince, $A_i$'ye giden jeodezik boyunca, $(a, b)$ elemanının yönündeki eğrilik ile uzunluğun karesinin çarpımı $-\kappa^2$'dir. Demek ki Jacobi alanları $\sinh$'nin katlarıdır ve bu, $\kappa\coth\kappa$ çarpanını verir. Bir Newton adımı, simetrik bir $D$ için $\sum w_iU_i(m_i \circ (U_i^{\mathsf{T}}DU_i))U_i^{\mathsf{T}} = S$ doğrusal denklemlerini çözer. Burada $m_i$ çarpanların matrisi, $\circ$ ise eleman eleman çarpımdır. Sonra $X$ yerine $X^{1/2}e^DX^{1/2}$ koyar.

`examples/G8/symmetric` içindeki `Newton` fonksiyonu bunu yapar. On rastgele matris ve $A_1$ başlangıcı için gradyanın uzunlukları şöyledir.

| Adım | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| Newton | $3.43$ | $0.399$ | $1.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-8}$ | $< 10^{-14}$ |
| @alg:rsym-mean | $3.43$ | $0.951$ | $0.549$ | $0.332$ | $0.210$ |

Demek ki Newton $10^{-12}$ hatası için $4$ adım, @alg:rsym-mean ise $68$ adım gerektirir. $CA_iC^{\mathsf{T}}$ matrislerinin ortalaması ile $CXC^{\mathsf{T}}$, @prop:rsym-mean önermesinin 3\. maddesinin söylediği gibi, en çok $10^{-9}$ farkla uyuşur.
:::

::: solution exr:rsym-lean
`neg_lie` ve `lie_neg` gereğince iki işaret birbirini götürür.

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  rw [LieHom.map_lie, hX, hY, neg_lie, lie_neg, neg_neg]
```
:::
