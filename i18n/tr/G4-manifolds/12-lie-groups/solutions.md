---
title: Çözümler
source: content/G4-manifolds/12-lie-groups/solutions.md
source_hash: "aaa63cb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lgp-lie-groups
1. $(x, y, z)$ ve $(x', y', z')$ matrislerinin çarpımı $(x + x', y + y', z + z' + xy')$ matrisidir ve $(x, y, z)$'nin tersi $(-x, -y, xy - z)$'dir. İkisi de polinomdur, bu yüzden grup $\mathbb{R}^3$ manifoldu üzerinde bir Lie grubudur.
2. $(1 + i)(1 + j) = 1 + i + j + k$ ve $(1 + j)(1 + i) = 1 + i + j - k$. İkisinin de normu $2 = \sqrt{2} \cdot \sqrt{2}$'dir.
3. $L_{(a, b)}(x, y) = (ax, by)$ dönüşümünün diferansiyeli $\operatorname{diag}(a, b)$'dir, bu yüzden $E_1 = x \, \partial/\partial x$ ve $E_2 = y \, \partial/\partial y$.
:::

::: answer chk:lgp-matrix-groups
1. $6$, $8$ ve $9$.
2. $a = b = c = d = \frac{1}{2}$ için matris $\frac{1}{2}\begin{pmatrix} 1 + i & -1 - i \\ 1 - i & 1 - i \end{pmatrix}$'dir ve determinantı $\frac{1}{4}\big( (1 + i)(1 - i) + (1 + i)(1 - i) \big) = 1$'dir.
3. İki küme açıktır, ayrıktır ve $\mathrm{GL}_n(\mathbb{R})$'yi örter. İkincisi, birincinin $A \mapsto \operatorname{diag}(-1, 1, \dots, 1) A$ altındaki görüntüsüdür ve bu bir homeomorfizmadır, bu yüzden o da bağlantılıdır. Birim bileşen $\det > 0$ kümesidir.
:::

::: answer chk:lgp-lie-algebra
1. $L_a(x) = ax$, bu yüzden sol değişmez alanlar $c \, x \, \partial/\partial x$ alanlarıdır. $c = 1$ için $1$'den geçen integral eğrisi $x' = x$ denklemini çözer, yani $e^t$'dir.
2. $\mathbf{a} \times \mathbf{b} = (0, -1, 1)$ ve iki matrisin komütatörü, $\mathbf{w} = (0, -1, 1)$ vektörünün $\hat{\mathbf{w}}$ matrisidir.
3. $EF = \operatorname{diag}(1, 0)$ ve $FE = \operatorname{diag}(0, 1)$, bu yüzden $EF - FE = H$.
:::

::: answer chk:lgp-exponential
1. $\operatorname{diag}(e^t, e^{-t})$ ve $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$; çünkü ikinci matrisin karesi $0$'dır.
2. $\gamma(t) = (1, t)$: @eq:lgp-affine gereğince $(1, s)(1, t) = (1, s + t)$ ve $\gamma'(0) = \partial/\partial b$.
3. Hayır. İzi $-2$'dir ve @prop:lgp-sl2-not-onto ispatına göre izi $-2$ olan bir üstel $-I$'dır.
:::

::: answer chk:lgp-closed-subgroups
1. $\mathbf{x} \in \mathbb{R}^3$ için $R \hat{\mathbf{w}} R^{\mathsf{T}} \mathbf{x} = R(\mathbf{w} \times R^{\mathsf{T}}\mathbf{x}) = R\mathbf{w} \times RR^{\mathsf{T}}\mathbf{x} = R\mathbf{w} \times \mathbf{x}$.
2. Her $t$ için $e^{tX}$ köşegeninde $1$ olan bir üst üçgensel matris ise, türevi olan $X$ matrisi $t = 0$'da kesin üst üçgenseldir. Tersine $e^{tcE} = I + tcE$. Bu yüzden Lie cebirini $E$ gerer.
3. Evet: $e^{i\theta} \mapsto R_{2\theta}$ pürüzsüz ve çarpımsaldır. Türevi $i$'yi $2J_2$'ye gönderir ve çekirdeği $\{1, -1\}$'dir.
:::

::: answer chk:lgp-actions
1. Yörüngeler, sabitleyeni $SO(2)$ olan $\{0\}$ ve sabitleyenleri aşikâr olan $\lVert x \rVert = r > 0$ çemberleridir. Her çember $SO(2)/\{I\}$'dır ve nokta $SO(2)/SO(2)$'dir.
2. $\operatorname{Im}\frac{az + b}{cz + d} = \frac{\operatorname{Im} z}{|cz + d|^2} > 0$ ve dönüşümlerin bileşkesi matrislerin çarpımına karşılık gelir. $ai + b = i(ci + d)$ denklemi $a = d$ ve $b = -c$ verir, ayrıca $a^2 + b^2 = 1$ olur; bu bir dönme matrisidir. Boyutların farkı $3 - 1 = 2$'dir.
3. $\exp(tv_1) = (e^t, 0)$, $x \mapsto e^t x$ ile etki eder ve üreteci $V_1 = x \, \partial/\partial x$'tir. $\exp(tv_2) = (1, t)$, $x \mapsto x + t$ ile etki eder ve üreteci $V_2 = \partial/\partial x$'tir. O zaman $[V_1, V_2] = -\partial/\partial x = -V_2$, oysa $[v_1, v_2] = v_2$; @sec:lgp-actions kısmındaki kural da bunu söyler.
:::

::: answer chk:lgp-su2-so3
1. $q = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} j$, $e_2$ etrafında $\pi/2$ dönmesini verir. $a = c = 1/\sqrt{2}$ ve $b = d = 0$ için @eq:lgp-rotation-matrix, satırları $(0, 0, 1)$, $(0, 1, 0)$, $(-1, 0, 0)$ olan matrisi verir; bu matris $e_1$'i $-e_3$'e ve $e_3$'ü $e_1$'e gönderir.
2. $\pm\mathbf{n}$, $\mathbf{n}$ etrafında $\pi$ dönmesini, $\pm 1$ ise özdeşlik dönüşümünü verir.
3. $\mathbf{n}^2 = -1$ olduğundan $\varphi \mapsto \cos\varphi + \sin\varphi \, \mathbf{n}$ eğrisi, $e^{i\varphi}$'de olduğu gibi, hız vektörü $\mathbf{n}$ olan ve $S^3$'te bulunan tek parametreli bir alt gruptur. Yani bu eğri $\exp(\varphi\mathbf{n})$'dir. @thm:lgp-su2-so3 teoreminin 2. maddesi ve @eq:lgp-rodrigues gereğince $\rho(\exp(\frac{\theta}{2}\mathbf{n})) = R(\mathbf{n}, \theta) = \exp(\theta\hat{\mathbf{n}})$ ve $d\rho_1(\frac{\theta}{2}\mathbf{n}) = \theta\hat{\mathbf{n}}$.
:::

::: answer chk:lgp-link-g2
1. $RK_1 - K_1R = E_{23} + E_{32} = K_2$ ve $K_1K_2 - K_2K_1 = E_{12} - E_{21} = -R$; burada $E_{ij}$, $(i, j)$ yerinde $1$ olan matristir.
2. $[K_2 - R, K_2 + R] = 2[K_2, R] = -2[R, K_2] = 2K_1$, bu da $H$'nin görüntüsüdür.
3. $Q \in O(2)$ olmak üzere $\operatorname{diag}(Q, 1)$ matrisleri. $\det Q = -1$ olanlar, yani $e_3$'ten geçen düzlemlerdeki yansımalar, yönlendirmeyi tersine çevirir.
:::

## Alıştırmalar

::: solution exr:lgp-so4-dimension
$i < j$ olmak üzere $E_{ij} - E_{ji}$ matrisleri $\mathfrak{so}(4)$'ün bir tabanını oluşturur ve bunlardan $\binom{4}{2} = 6$ tane vardır. $\dim U(2) = 4$. $SL(2, \mathbb{C})$ grubu, gerçek boyutu $8$ olan $\mathrm{GL}_2(\mathbb{C})$'den $\det = 1$ karmaşık denklemiyle, yani iki gerçek denklemle ayrılır; bu yüzden boyutu $6$'dır. $SO(4)$ ve $U(2)$ grupları, matrislerin kapalı ve sınırlı kümeleri oldukları için kompakttır. $SL(2, \mathbb{C})$ kompakt değildir, çünkü her $t > 0$ için $\operatorname{diag}(t, 1/t)$ elemanını içerir.
:::

::: solution exr:lgp-so3-commutator
$\mathbf{a} \times \mathbf{b} = (2 \cdot (-1) - 0 \cdot 1, \ 0 \cdot 0 - 1 \cdot (-1), \ 1 \cdot 1 - 2 \cdot 0) = (-2, 1, 1)$. Matrislerin çarpımı $\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}} = \begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & 2 \\ -1 & -2 & 0 \end{pmatrix}$ verir; bu, $\mathbf{w} = (-2, 1, 1)$ için $\hat{\mathbf{w}}$'dir.
:::

::: solution exr:lgp-rotation-exp
$J_2^{2m} = (-1)^m I$ ve $J_2^{2m+1} = (-1)^m J_2$, bu yüzden $e^{tJ_2} = \cos t \, I + \sin t \, J_2 = R_t$. $sJ_2$ ve $tJ_2$ değişmeli olduğundan $e^{sJ_2}e^{tJ_2} = e^{(s + t)J_2}$ olur ve $R_t = I$ ancak ve ancak $t \in 2\pi\mathbb{Z}$ ise geçerlidir.
:::

::: solution exr:lgp-gl-bracket
$g = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$ için $(p, q, r, s)$ koordinatlarında $A^L = (0, p, 0, r)$ ve $B^L = (q, 0, s, 0)$. O zaman $D B^L \, A^L = (p, 0, r, 0)$ ve $D A^L \, B^L = (0, q, 0, s)$, bu yüzden $[A^L, B^L] = (p, -q, r, -s)$. Bu, $H = AB - BA = \operatorname{diag}(1, -1)$ olmak üzere $gH$'dir. Sağ değişmez alanlar için $A^R = (r, s, 0, 0)$ ve $B^R = (0, 0, p, q)$, bu yüzden $[A^R, B^R] = (0, 0, r, s) - (p, q, 0, 0) = (-p, -q, r, s)$, bu da $-Hg$'dir. İşaret tersine döner.
:::

::: solution exr:lgp-log-rotation
1. @lem:smf-axis gereğince $0 \le \theta \le \pi$ için $R = R(\mathbf{n}, \theta)$. @eq:lgp-rodrigues eşitliğinden $\operatorname{tr} R = 3 + (1 - \cos\theta) \operatorname{tr} K^2 = 3 - 2(1 - \cos\theta) = 1 + 2\cos\theta$, çünkü $\operatorname{tr} K^2 = -2$. Koşullar $\theta = 0$ ve $\theta = \pi$ durumlarını dışarıda bırakır. $I$ ve $K^2$ terimleri simetrik, $K$ ters simetriktir, bu yüzden $R - R^{\mathsf{T}} = 2\sin\theta \, K$.
2. Matrisin sütunları $e_2, e_3, e_1$ ve izi $0$'dır, bu yüzden $\cos\theta = -\frac{1}{2}$ ve $\theta = 2\pi/3$. O zaman $\mathbf{w} = (1, 1, 1)$ için $R - R^{\mathsf{T}} = \hat{\mathbf{w}}$ ve $\mathbf{n} = (1, 1, 1)/\sqrt{3}$.
:::

::: solution exr:lgp-det-diagonal
Seriden $e^A = P e^D P^{-1}$, bu yüzden $\det e^A = \det e^D = \prod e^{d_i} = e^{\sum d_i} = e^{\operatorname{tr} D} = e^{\operatorname{tr} A}$. $n$ farklı özdeğeri olan bir matris köşegenleştirilebilirdir ve her matris, üçgensel biçiminin köşegeninde yapılan küçük bir değişiklikle, bu tür matrislerin limitidir. $\det e^A$ ve $e^{\operatorname{tr} A}$ ifadelerinin ikisi de $A$'da süreklidir, bu yüzden özdeşlik kapanışta, yani bütün $M(n, \mathbb{C})$'de geçerlidir.
:::

::: solution exr:lgp-unitary-sphere
1. Her birim vektör $z$, bir üniter matrisin son sütunudur: onu Gram-Schmidt ile $\mathbb{C}^n$'nin ortonormal bir tabanına tamamlayın. $Ae_n = e_n$ ise diğer sütunlar $e_n$'e ortogonaldir, bu yüzden $B \in U(n - 1)$ olmak üzere $A = \operatorname{diag}(B, 1)$.
2. $n^2 - (n - 1)^2 = 2n - 1$.
3. @eq:lgp-su2 gereğince $SU(2)$'nin bir matrisi ilk sütunu $(\alpha, \beta)$ ile belirlenir ve bu sütun $\mathbb{C}^2$'nin herhangi bir birim vektörü olabilir. Yani $A \mapsto Ae_1$ bir birebir örten $SU(2) \to S^3$ dönüşümüdür ve $e_1$'in sabitleyeni $\{I\}$'dır.
:::

::: solution exr:lgp-section
1. $A$, $e_1$'i sabitler ve $e_2 \mapsto e_3$, $e_3 \mapsto -e_2$ gönderir, bu yüzden $\operatorname{tr} A = 1$, $A_{32} = 1$ ve $A_{23} = -1$. O zaman $a = \frac{1}{2}\sqrt{2}$, $b = 2/(4a) = \frac{1}{2}\sqrt{2}$ ve $c = d = 0$. Böylece $s(A) = (1 + i)/\sqrt{2} = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} i$; teoremin 2. maddesi de $\mathbf{n} = i$ ve $\theta = \pi/2$ için bunu verir.
2. $M(3, \mathbb{R})$'nin $1 + \operatorname{tr} A > 0$ olan açık kümesinde @eq:lgp-section formülleri pürüzsüzdür, çünkü karekök $(0, \infty)$ üzerinde pürüzsüzdür ve $4a > 0$. Yani $s$, pürüzsüz bir dönüşümün $V_I$ altmanifolduna kısıtlamasıdır.
3. $S$ var olsaydı $t \mapsto S(\gamma(t))$, $q_0 = S(I)$ noktasından başlayan ve $t = 2\pi$'de aynı $S(I)$ değerini alan, $\gamma$'nın sürekli bir yükseltmesi olurdu. $q_0 \tilde{\gamma}(t)$ yükseltmesi de $q_0$'dan başlar, bu yüzden @lem:lgp-lifting içindeki teklik gereğince ikisi aynıdır. Ama $q_0 \tilde{\gamma}(2\pi) = -q_0 \ne q_0$.
:::

::: solution exr:lgp-right-invariant
$R_{(c, d)}(a, b) = (ac, ad + b)$, bu yüzden $v_1^R(c, d) = c \, \partial/\partial a + d \, \partial/\partial b$ ve $v_2^R = \partial/\partial b$. @prop:vff-bracket-coordinates gereğince $[v_1^R, v_2^R] = -\partial/\partial b = -v_2^R$, oysa $[E_1, E_2] = E_2$. Genel iddia için $\iota \circ L_g = R_{g^{-1}} \circ \iota$ ve $\iota(\exp tv) = \exp(-tv)$ olduğundan $d\iota_e = -\mathrm{id}$. Böylece $d\iota_g\big( v^L(g) \big) = d(R_{g^{-1}})_e(-v) = -v^R(g^{-1})$: $v^L$ alanı, $-v^R$ ile $\iota$-ilişkilidir. @thm:vff-bracket-jacobi teoreminin 4. maddesi gereğince $[v, w]^L$, $[-v^R, -w^R] = [v^R, w^R]$ ile $\iota$-ilişkilidir ve aynı zamanda $-[v, w]^R$ ile de $\iota$-ilişkilidir. Yani $[v^R, w^R] = -[v, w]^R$.
:::

::: solution exr:lgp-gl2-not-onto
1. $-I = e^{\pi J_2}$, burada $J_2$, @exr:lgp-rotation-exp alıştırmasındaki matristir. $X$'in gerçek bir $\lambda$ özdeğeri varsa $e^X$'in $e^\lambda > 0$ özdeğeri vardır, bu yüzden $e^X \ne -I$.
2. $X$, kendisinin her kuvvetiyle, dolayısıyla $e^X = g$ ile değişmelidir. $g = -I + E$ olduğundan $E$ ile de değişmelidir. $X = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$ yazılırsa $XE = EX$ bağıntısı $r = 0$ ve $p = s$ verir, bu yüzden $X = pI + qE$.
3. O zaman $e^X = e^p(I + qE)$ ve özdeğeri $e^p > 0$'dır. Ama $g$'nin özdeğeri $-1$'dir.
:::

::: solution exr:lgp-so4
1. $|p x \bar{q}| = |x|$, bu yüzden $F_{(p, q)}$ ortogonaldir ve $F_{(p, q)}F_{(p', q')}(x) = pp' x \bar{q}' \bar{q} = F_{(pp', qq')}(x)$. Elemanlar polinomdur ve bağlantılı $S^3 \times S^3$ üzerinde $\det F = 1$'dir, çünkü $(1, 1)$'de $1$'dir.
2. Her $x$ için $p x \bar{q} = x$ ise $x = 1$ için $p = q$ olur ve o zaman $p$ bütün $x$'lerle değişmelidir, bu yüzden $p = \pm 1$. Çekirdek $\{(1, 1), (-1, -1)\}$'dir.
3. Türev, saf $u$ ve $w$ için $(u, w) \mapsto (x \mapsto ux - xw)$ dönüşümüdür. Her $x$ için $ux = xw$ ise $x = 1$ için $u = w$ olur ve o zaman $u$ bütün $x$'lerle değişmelidir, bu yüzden $u = 0$. Yani türev, boyutu $6$ olan bir uzaydan boyutu $6$ olan $\mathfrak{so}(4)$'e birebirdir.
:::

::: solution exr:lgp-closed-real
1. Küme $\mathbb{R}$'nin doğrusal bir alt uzayıdır, bu yüzden $\{0\}$ ya da $\mathbb{R}$'dir.
2. $x_k \ne 0$ ve $x_k \to 0$ olan $x_k \in H$ olsaydı, her $t$ için, $m_k$ değeri $t/x_k$'nin tam kısmı olmak üzere $m_k x_k$ katları $H$'de bulunur ve $t$'ye yakınsardı. Yani $t \in H$ olur ve 1. maddedeki küme $\mathbb{R}$'dir. Dolayısıyla ilk durumda $H \cap (-\varepsilon, \varepsilon) = \{0\}$ ve $H$ ayrıktır. $H \ne \{0\}$ ise $c$, $H$'nin en küçük pozitif elemanı olsun; $H$ kapalı ve ayrık olduğu için böyle bir eleman vardır. $h \in H$ için $h - c\lfloor h/c \rfloor \in H \cap [0, c)$, bu yüzden $0$'dır ve $H = c\mathbb{Z}$. İkinci durumda $H = \mathbb{R}$.
3. $S^1$'in kapalı bir alt grubunun $t \mapsto e^{it}$ altındaki ters görüntüsü $\mathbb{R}$'de kapalı bir $H$ kümesidir ve $2\pi\mathbb{Z}$'yi içerir. Bu yüzden $H = \mathbb{R}$ ya da $2\pi = mc$ olmak üzere $H = c\mathbb{Z}$'dir; görüntü $S^1$ ya da mertebesi $m$ olan devirli gruptur.
:::

::: solution exr:lgp-lie1888
1. $e^{tE}$, $x \mapsto x + t$ ile, $e^{tH}$, $x \mapsto e^{2t}x$ ile ve $e^{tF}$, $x \mapsto x/(tx + 1)$ ile etki eder. $t = 0$'daki türevleri $1$, $2x$ ve $-x^2$'dir.
2. Doğru üzerinde $[f\,\partial/\partial x, g\,\partial/\partial x] = (fg' - gf')\,\partial/\partial x$. Bu yüzden $[V_E, V_H] = 2V_E$, $[V_F, V_H] = -2V_F$ ve $[V_E, V_F] = -2x\,\partial/\partial x = -V_H$. Her biri, @eq:lgp-sl2-brackets içindeki parantezin $-V$'sidir; bu, sol etkinin işaretidir.
3. $[x^2\,\partial/\partial x, x^3\,\partial/\partial x] = (3x^4 - 2x^4)\,\partial/\partial x = x^4\,\partial/\partial x$, bu da bu alanların gerdiği uzayda değildir.
:::

::: solution exr:lgp-vonneumann1929
1. $\gamma$ süreklidir ve $\gamma(0) = I$; $\log$'un tanım kümesi de $I$'nın bir komşuluğudur.
2. $\gamma(t/2)^2 = \gamma(t)$ ve hem $2\log\gamma(t/2)$ hem $\log\gamma(t)$, $\gamma(t)$'nin küçük logaritmalarıdır; bu yüzden $\exp$'in $0$ yakınında birebir olması gereğince eşittirler. Tümevarımla $\log\gamma(t/2^k) = 2^{-k}\log\gamma(t)$ ve $m/2^k \le 1$ iken $\log\gamma(mt/2^k) = m 2^{-k} \log\gamma(t)$; çünkü $\gamma(mt/2^k) = \gamma(t/2^k)^m$ ifadesi $I$'ya yakın kalır.
3. Küçük bir $t_0$ seçin ve $A = \log\gamma(t_0)/t_0$ olsun. O zaman $[0, 1]$ içinde ikili rasyonel olan $r$ için $s = rt_0$ iken $\gamma(s) = e^{sA}$ olur; süreklilikle bu, $[0, t_0]$ içindeki her $s$ için, homomorfizma özelliğiyle de her $s$ için geçerlidir.
:::

::: solution exr:lgp-hamilton1844
1. $v$ saf olmak üzere $q = a + v$ için $q\bar{q} = (a + v)(a - v) = a^2 - v^2 = a^2 + |v|^2$. Yani $q \cdot \bar{q}/|q|^2 = 1$.
2. $p = a + bi + cj + dk$ ve $q = e + fi + gj + hk$ yazın ve $|p|^2 |q|^2 = |pq|^2$ ifadesini açın. $pq$'nun gerçek kısmı $ae - bf - cg - dh$'dir ve diğer kısımlar Euler özdeşliğini verir: $(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2) = (ae - bf - cg - dh)^2 + (af + be + ch - dg)^2 + (ag - bh + ce + df)^2 + (ah + bg - cf + de)^2$.
3. $q = a + v$ için $q^2 = a^2 - |v|^2 + 2av$. $q^2 = -1$ ise $av = 0$ ve $a^2 - |v|^2 = -1$. $v = 0$ durumu $a^2 = -1$ verir, bu imkânsızdır; bu yüzden $a = 0$ ve $|v| = 1$.
:::

::: solution exr:lgp-rodrigues1840
1. $\cos\frac{\theta}{2}(1 + \tan\frac{\theta}{2}\mathbf{n}) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ ve @thm:lgp-su2-so3 teoreminin 2. maddesi uygulanır.
2. $c_i = \cos\frac{\theta_i}{2}$ olmak üzere @eq:lgp-pure-product gereğince $q_2 q_1 = c_1 c_2 (1 + \mathbf{r}_2)(1 + \mathbf{r}_1) = c_1 c_2 (1 - \mathbf{r}_2 \cdot \mathbf{r}_1 + \mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1)$. Vektör kısmının gerçek kısmına oranı $\mathbf{r}$'dir.
3. $\mathbf{r}_1 = e_1$ ve $\mathbf{r}_2 = e_2$ için $\mathbf{r} = e_1 + e_2 - e_3$. Yani $\tan\frac{\theta}{2} = \sqrt{3}$ ve bu, $(1, 1, -1)/\sqrt{3}$ etrafında $2\pi/3$ dönmesidir.
:::

::: solution exr:lgp-compute
1. $\mathbf{w} = (1, 2, 2)$ için iki matris yaklaşık $10^{-15}$ içinde örtüşür. $t = 10, 100, 1000$ için farklar yaklaşık $2 \cdot 10^{-14}$, $2 \cdot 10^{-13}$ ve $10^{-12}$'dir. Hata, kare almalardan dolayı yaklaşık $\lVert t\mathbf{w} \rVert$ ile orantılı büyür ve görünür herhangi bir hatanın çok altında kalır.
2. $\mathbb{C}^2$'nin $(x_1, y_1, x_2, y_2)$ gerçek koordinatlarında, @sec:lgp-matrix-groups kısmındakilerden yeniden sıralanmış olarak, $\operatorname{diag}(i, -i)$'nin gerçek biçimi $\operatorname{diag}(J_2, -J_2)$ blok matrisidir ve üsteli $\operatorname{diag}(R_t, R_{-t})$'dir. Bu matris ilk kez $t = \pi$'de $-I$, ilk kez $t = 2\pi$'de $I$ olur; program bunu aramasının adım inceliğinde bulur.
3. $7$ tohumlu rastgele matris için iki taraf da $1.82005310643$'tür ve göreli fark $6 \cdot 10^{-15}$ civarındadır. $q = \frac{1}{2}(1 + i - j + k)$ için $q$ ve $-q$ matrisleri tamamen örtüşür, çünkü her eleman iki koordinatın çarpımıdır.
:::

::: solution exr:lgp-lean
```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := inferInstance

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) :=
  contMDiff_inv (𝓡 1) ω

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) :=
  contMDiff_const.mul contMDiff_id
```
Örnek, bunu ispatlayan küreler dosyasından `inferInstance` ile bulunur. Ters almanın analitik olması, her Lie grubunda geçerli olan `contMDiff_inv` ile elde edilir. Bir sol öteleme, sabit bir dönüşümün ve özdeşlik dönüşümünün çarpımıdır, bu yüzden `ContMDiff.mul` uygulanır. Dosya Mathlib'e karşı kontrol edildi.
:::
