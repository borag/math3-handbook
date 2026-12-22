---
title: "Çözümler"
source: content/C8-classical-mechanics/08-canonical-transformations/solutions.md
source_hash: "f2156e39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cano-opening
1. $d(aq + bp) \wedge d(cq + dp) = (ad - bc)\,dq \wedge dp$'dir. Demek ki dönüşüm ancak ve ancak $ad - bc = 1$ olduğunda kanoniktir.
2. $\bar{q} = q/p$ alın. O zaman $d\bar{q} \wedge d\bar{p} = \bigl( \frac1pdq - \frac{q}{p^2}dp \bigr) \wedge p\,dp = dq \wedge dp$'dir. $p = \sqrt{2\bar{p}}$ ve $q = p\bar{q}$ olduğundan dönüşüm $p > 0$ üzerinde birebirdir. Burada $H = \bar{p}$'dir, dolayısıyla $\bar{q}' = 1$ ve $\bar{p}' = 0$'dır.
3. $\frac1cH \circ \Phi$ katı. $X$ onun alanı olsun. O zaman $\bar\omega(d\Phi X, d\Phi w) = c\,\omega(X, w) = d(H \circ \Phi)(w) = \bar\omega(X_H, d\Phi w)$'dir. $d\Phi_z$ bir izomorfizma olduğundan $d\Phi X = X_H$'dir. $z \mapsto 2z$ ve $H = \frac12(q^2 + p^2)$ için, @pit:cano-one-hamiltonian içindeki gibi, $c = 4$ ve $\frac14H \circ \Phi = H$'dir.
:::

::: answer chk:cano-poisson
1. $\{q, H\} = p/m$ ve $\{p, H\} = -U'(q)$'dur. Bunlar Hamilton denklemlerinin sağ taraflarıdır: $q' = \{q, H\}$ ve $p' = \{p, H\}$.
2. $\partial_q(qp)\,\partial_p(q^ap^b) - \partial_p(qp)\,\partial_q(q^ap^b) = p \cdot bq^ap^{b - 1} - q \cdot aq^{a - 1}p^b = (b - a)q^ap^b$'dir.
3. $p$'ye göre hiçbir türev geçmediğinden $\{f, g\} = 0$'dır. 2\. kural gereğince $\{f, p_ig\} = \{f, p_i\}g + p_i\{f, g\} = \frac{\partial f}{\partial q^i}g$'dir.
:::

::: answer chk:cano-integrals
1. $\{p_1 + p_2, H\} = -\frac{\partial H}{\partial q^1} - \frac{\partial H}{\partial q^2} = -U' + U' = 0$'dır.
2. Denklemler $(q^i)' = p_i$ ve $p_i' = -q^i$'dir. Demek ki $f' = -q^1p_2 - p_1q^2 + p_1q^2 + q^1p_2 = 0$ ve $g' = p_1p_2 - q^1q^2 - p_2p_1 + q^2q^1 = 0$'dır. @eq:cano-bracket-coordinates ile
$$ \{f, g\} = q^2 \cdot (-q^2) - p_2 \cdot p_2 + q^1 \cdot q^1 - p_1 \cdot (-p_1) = \bigl( p_1^2 + (q^1)^2 \bigr) - \bigl( p_2^2 + (q^2)^2 \bigr) . $$
Bu, iki osilatörün enerjilerinin farkının iki katıdır ve bir integraldir.
3. $\mathbf{M} \ne \mathbf{0}$ için $\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2H\lvert\mathbf{M}\rvert^2/m$'dir. Bu, $\mathbf{A} = -k\mathbf{q}/\lvert\mathbf{q}\rvert$ olan $\mathbf{M} = \mathbf{0}$ için de geçerlidir. $m/(-2H)$ ile çarpın: $\lvert\mathbf{D}\rvert^2 = mk^2/(-2H) - \lvert\mathbf{M}\rvert^2$.
:::

::: answer chk:cano-tests
1. $\{q + p^2, p\} = 1$'dir, dolayısıyla birinci dönüşüm kanoniktir. Bir sürüklenmedir. $\{qp, p\} = p$, $p > 0$'ın tümü üzerinde $1$ değildir, dolayısıyla ikincisi kanonik değildir.
2. $h'(q) = 3q^2$'dir, dolayısıyla $\hat{h}(q, p) = (q^3, p/(3q^2))$'dir. $\mathbb{R}$ üzerinde $h$ dönüşümü birebir örtendir, ama $h'(0) = 0$'dır. Tersi $0$'da türevlenebilir değildir, dolayısıyla $h$ bir difeomorfizma değildir.
3. Ötelemelerin üreteci sabit $\mathbf{a}$ alanıdır, dolayısıyla $M_\xi = \mathbf{a} \cdot \mathbf{p}$'dir. Ölçeklemelerin üreteci $\mathbf{q}$'dur, dolayısıyla $M_\xi = \mathbf{q} \cdot \mathbf{p}$'dir.
:::

::: answer chk:cano-darboux
1. $X = r$ ile $Y = r\theta$ alın: $dr \wedge d(r\theta) = r\,dr \wedge d\theta$. $Y = \theta$ ile $X = \frac12r^2$ alın. İki dönüşüm de verilen küme üzerinde birebirdir.
2. $X = x$ ve $Y = y + \frac13y^3$'tür.
3. Form kapalı değildir: $d\sigma = 2q^2\,dq^2 \wedge dq^1 \wedge dp_1$ ve bu, $q^2 \ne 0$ olan yerde $0$ değildir. Kanonik koordinatları olan bir form kapalıdır.
:::

::: answer chk:cano-integrators
1. $p_+ = p - hq$ ve $q_+ = q + hp - h^2q$'dur. $(q, p)$ sırasıyla matris $\begin{pmatrix} 1 - h^2 & h \\ -h & 1 \end{pmatrix}$'dir ve determinantı $1 - h^2 + h^2 = 1$'dir.
2. Fonksiyonu $p^2 + q(q - hp)$ olarak yazın. $q_+ - hp_+ = q$'dur. Demek ki yeni değer $p_+^2 + q_+q = p^2 - 2hpq + h^2q^2 + q^2 + hpq - h^2q^2 = p^2 - hpq + q^2$'dir.
3. $p^2 - hqp + q^2$ kuadratik formu ancak ve ancak $h < 2$ için pozitif tanımlıdır. O zaman noktalar bütün zamanlar için bir elips üzerinde kalır. $h = 2$ için matrisin izi $-2$'dir, matris $-I$ değildir ve noktalar doğrusal büyümeyle sonsuza gidebilir. $h > 2$ için $2 - h^2$ izi $-2$'den küçüktür. $-1$'den küçük bir özdeğer vardır ve noktaların çoğu üstel hızla sonsuza gider.
:::

::: answer chk:cano-link-c1
1. Oran $1.44 \cdot 10^{-2}/(4.58 \cdot 10^{-4}) \approx 31$'dir, $2^5$'e yakındır. Demek ki buradaki enerji hatası $th^5$ büyüklüğündedir. Bu, mertebesi $4$ olan bir yöntem için genel $th^4$ sınırından daha iyidir.
2. Düzey üzerinde $\tilde{H}$ sabittir ve başlangıçta $p = 0$'dır. Demek ki sınırlı süreler boyunca $H(z_k) - H(z_0) = \frac{h}{2}p\sin q + O(h^2)$'dir. Birinci mertebede, $p = 0$ olan yerde, yani iki dönüş noktasında, ve $q = 0$ olan yerde, yani en altta, $0$'dır.
:::

## Alıştırmalar

::: solution exr:cano-quarter-turn
$Q^i = p_i$ ve $P_i = -q^i$ ile $\sum dQ^i \wedge dP_i = -\sum dp_i \wedge dq^i = \sum dq^i \wedge dp_i$ elde ederiz. İki kez uygulamak $(q, p) \mapsto (-q, -p)$ verir. Dönüşümün matrisi $J$'dir ve $J^2 = -I$'dır.
:::

::: solution exr:cano-squares
$\frac{\partial q^2}{\partial q}\frac{\partial p^2}{\partial p} - \frac{\partial q^2}{\partial p}\frac{\partial p^2}{\partial q} = 2q \cdot 2p - 0 = 4qp$'dir. Kurallar aynısını verir: $\{q^2, p^2\} = 2q\{q, p^2\} = 2q \cdot 2p\{q, p\} = 4qp$.
:::

::: solution exr:cano-scaling
$\sum d(aq^i) \wedge d(bp_i) = ab\,\omega$'dır. Demek ki dönüşüm ancak ve ancak $ab = 1$ olduğunda kanoniktir. $a = c$ ve $b = 1/c$ ile bu geçerlidir.
:::

::: solution exr:cano-bracket-rules
1. @eq:cano-bracket gereğince parantez $\omega(X_f, X_g)$'dir. $df$ $f$'ye doğrusal bağlı ve $\omega$ dejenere olmadığından $X_f$ alanı $f$'ye doğrusal bağlıdır. Demek ki parantez çift doğrusaldır. $\omega$ antisimetrik olduğundan parantez de antisimetriktir.
2. $\{fg, h\} = d(fg)(X_h) = f\,dg(X_h) + g\,df(X_h) = f\{g, h\} + \{f, h\}g$'dir. Bir $c$ sabiti için $dc = 0$'dır, dolayısıyla $\{c, f\} = 0$ ve $\{f, c\} = -\{c, f\} = 0$'dır.
3. Zincir kuralı $d\bigl( F(f_1, \dots, f_k) \bigr) = \sum_j\frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,df_j$ verir. İki tarafı $X_h$'ye uygulayın.
:::

::: solution exr:cano-angular
@prop:triple-product gereğince $\mathbf{a} \cdot \mathbf{M} = \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a})$'dır. Demek ki $\mathbf{a} \cdot \mathbf{M}$'nin $\mathbf{q}$'ya göre gradyanı $\mathbf{p} \times \mathbf{a}$, $\mathbf{p}$'ye göre gradyanı $\mathbf{a} \times \mathbf{q}$'dur. Buradan
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = -(\mathbf{a} \times \mathbf{q}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q} , \qquad \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{p}\} = (\mathbf{p} \times \mathbf{a}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{p} . $$
$\mathbf{a} = \mathbf{e}_i$ ve $\mathbf{b} = \mathbf{e}_j$ ile $\mathbf{e}_i \times \mathbf{e}_j = \sum_k\varepsilon_{ijk}\mathbf{e}_k$'dir ve bunlar @eq:cano-angular içindeki ilk iki formüldür.

Vektörler için her bileşende olmak üzere $\delta f = \{\mathbf{a} \cdot \mathbf{M}, f\}$ olsun. Formüller $\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$ ve $\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$ der. Çarpım kuralı gereğince $\delta$, çarpımlara bir türev gibi etki eder. Demek ki, vektörel çarpımın Jacobi özdeşliği gereğince,
$$ \delta\mathbf{M} = (\mathbf{q} \times \mathbf{a}) \times \mathbf{p} + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = \mathbf{p} \times (\mathbf{a} \times \mathbf{q}) + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = -\mathbf{a} \times (\mathbf{q} \times \mathbf{p}) = \mathbf{M} \times \mathbf{a} , $$
O zaman $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = \mathbf{b} \cdot (\mathbf{M} \times \mathbf{a}) = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M}$'dir; bu, üçüncü formülü verir.

Sonra, $\delta\lvert\mathbf{q}\rvert^2 = 2\mathbf{q} \cdot (\mathbf{q} \times \mathbf{a}) = 0$'dır ve $\lvert\mathbf{p}\rvert^2$ için de aynıdır. Ayrıca $\delta(\mathbf{q} \cdot \mathbf{p}) = (\mathbf{q} \times \mathbf{a}) \cdot \mathbf{p} + \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a}) = \mathbf{a} \cdot (\mathbf{p} \times \mathbf{q}) + \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = 0$'dır. @eq:cano-bracket-chain gereğince bu üçünün bir $f$ fonksiyonu için $\delta f = 0$'dır. Son olarak $\delta\lvert\mathbf{M}\rvert^2 = 2\mathbf{M} \cdot (\mathbf{M} \times \mathbf{a}) = 0$'dır.
:::

::: solution exr:cano-linear
$\Phi(z) = Pz$ olsun. Türevi her noktada $P$'dir, dolayısıyla $(\Phi^*\omega)(u, w) = \omega(Pu, Pw) = u^{\mathsf T}P^{\mathsf T}JPw$'dir. Bu, ancak ve ancak $P^{\mathsf T}JP = J$ olduğunda bütün $u, w$ için $u^{\mathsf T}Jw$'dir. Demek ki 1 ve 2 denktir.

2 geçerli olsun. O zaman $(J^{-1}P^{\mathsf T}J)P = I$'dır. Demek ki $P$ kare matrisi tersinirdir ve $P^{-1} = J^{-1}P^{\mathsf T}J = -JP^{\mathsf T}J$'dir. $PP^{-1} = I$'dan $PJ^{-1}P^{\mathsf T}J = I$, dolayısıyla $PJ^{-1}P^{\mathsf T} = J^{-1}$ elde ederiz. $J^{-1} = -J$ olduğundan bu, 3'tür. $P$ için 3 koşulu, $P^{\mathsf T}$ için 2 koşuludur. $P^{\mathsf T}$'ye uygulanan yukarıdaki adım gereğince bu, $P^{\mathsf T}$ için 3 koşulunu gerektirir; bu da $P^{\mathsf T}JP = J$'dir.

$\Phi$ kanonikse $\Phi^*(\omega^n) = \omega^n$'dir. $\omega^n$ formu, koordinatların hacim formunun sıfırdan farklı sabit bir katıdır. Demek ki @prop:dfm-top-pullback $\det P = 1$ verir. $n = 1$ için $\Phi^*(dq \wedge dp) = \det P\,dq \wedge dp$'dir, dolayısıyla $\det P = 1$ yeterlidir.
:::

::: solution exr:cano-euler-canonical
@ex:cano-shears örneğinin yazımıyla adım $L_h \circ K_h$'dir. $K_h$ darbesi $W \times \mathbb{R}^n$'yi kendi üzerine, pürüzsüz $K_{-h}$ tersiyle gönderir. $L_h$ sürüklenmesi, tersi $L_{-h}$ olan, $\mathbb{R}^{2n}$'nin bir difeomorfizmasıdır. @ex:cano-shears gereğince ikisi de kanoniktir. Demek ki bileşke, $L_h(W \times \mathbb{R}^n)$ üzerine kanonik bir difeomorfizmadır ve bu küme açıktır.
:::

::: solution exr:cano-verlet-composition
$S_h = K_{h/2} \circ L_h \circ K_{h/2}$'dir: önce $p$'den $p_{1/2}$, sonra $q_+$, sonra $q_+$'daki gradyanla $p_+$. Adım, tam olarak $L_h(K_{h/2}(q, p))$'nin $W \times \mathbb{R}^n$'de olduğu yerde tanımlıdır ve bu küme açıktır. Üç dönüşüm açık kümeler üzerine kanonik difeomorfizmalardır, dolayısıyla $S_h$ de öyledir. Tersi $K_{h/2}^{-1} \circ L_h^{-1} \circ K_{h/2}^{-1} = K_{-h/2} \circ L_{-h} \circ K_{-h/2} = S_{-h}$'dir. $S_h$'nin görüntüsü üzerinde tanımlıdır: $(q_+, p_+)$'dan darbe $p_{1/2}$'ye, sürüklenme de $q \in W$'ye geri götürür.
:::

::: solution exr:cano-log-map
$Q_q = -1/q$, $Q_p = \cot p$, $P_q = \cot p$ ve $P_p = -q/\sin^2p$'dir. Demek ki
$$ \{Q, P\} = Q_qP_p - Q_pP_q = \frac1{\sin^2p} - \cot^2p = 1 , $$
ve @thm:cano-characterization gereğince dönüşüm kanoniktir. $e^Q = \sin p/q$ olduğundan $Pe^Q = \cos p$ elde ederiz. $(0, \pi)$ üzerinde kosinüs birebirdir, dolayısıyla $(Q, P)$ önce $p$'yi, sonra $q = e^{-Q}\sin p$'yi belirler.
:::

::: solution exr:cano-polar-lift
@prop:cano-cotangent-lift gereğince bir yükseltme $p_x\,dx + p_y\,dy = p_r\,dr + p_\theta\,d\theta$'yı sağlar. $x = r\cos\theta$ ve $y = r\sin\theta$ ile sol taraf $(p_x\cos\theta + p_y\sin\theta)\,dr + (-p_xr\sin\theta + p_yr\cos\theta)\,d\theta$'dır. Demek ki $p_r = (xp_x + yp_y)/r$ ve $p_\theta = xp_y - yp_x$'tir. $(p_x, p_y)$ vektörünün $(\cos\theta, \sin\theta)$ birim vektörü boyunca bileşeni $p_r$, $(-\sin\theta, \cos\theta)$ boyunca bileşeni $p_\theta/r$'dir. Demek ki $\frac12(p_x^2 + p_y^2) = \frac12\bigl( p_r^2 + p_\theta^2/r^2 \bigr)$'dir.
:::

::: solution exr:cano-jacobi
1. $X_fh = \{h, f\}$ olduğundan $[X_f, X_g]h = X_f(X_gh) - X_g(X_fh) = \{\{h, g\}, f\} - \{\{h, f\}, g\}$'dir. @eq:cano-bracket-fields gereğince bu $-X_{\{f, g\}}h = -\{h, \{f, g\}\}$'dir. Antisimetri gereğince $\{\{h, g\}, f\} = \{f, \{g, h\}\}$ ve $-\{\{h, f\}, g\} = \{g, \{h, f\}\}$'dir. Demek ki
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$

2. $\{g, h\}$ parantezi, $g$'nin bir birinci türevi ile $h$'nin bir birinci türevinin çarpımlarının bir toplamıdır. $f$ ile parantez onun bir türevini daha alır. Demek ki çarpım kuralından sonra her terim, bir sabit çarpı fonksiyonlardan birinin bir ikinci türevi çarpı öbür ikisinin birinci türevleridir. $S_f$, $S_g$, $S_h$, sırasıyla $f$'nin, $g$'nin ve $h$'nin bir ikinci türevini içeren terimlerin toplamları olsun. @eq:cano-jacobi eşitliğinin sol tarafı $S_f + S_g + S_h$'dir.

$S_f$'nin terimleri $\{g, \{h, f\}\} + \{h, \{f, g\}\}$'den gelir. $\{h, f\} = -X_hf$ ve $\{g, F\} = -X_gF$ olduğundan birincisi $X_g(X_hf)$'dir. Aynı biçimde $\{h, \{f, g\}\} = -X_h(X_gf)$'dir. Toplam $[X_g, X_h]f$'dir. @prop:vff-bracket-coordinates gereğince, ikinci türevler birbirini götürdüğünden, bu yalnızca $f$'nin birinci türevlerini içerir. Demek ki $S_f = 0$'dır. $f, g, h$'nin döngüsel permütasyonunda @eq:cano-jacobi eşitliğinin sol tarafı değişmez. Demek ki aynı biçimde $S_g = S_h = 0$'dır.
:::

::: solution exr:cano-characterization
$\Phi$ kanonik olsun. @prop:cano-fields ve @eq:cano-bracket-derivative gereğince
$$ \{f \circ \Phi, g \circ \Phi\} = df\bigl( d\Phi\,X_{g \circ \Phi} \bigr) = df(X_g) \circ \Phi = \{f, g\} \circ \Phi . $$
Şimdi $\Phi$ bütün parantezleri korusun. O zaman bütün $f$ ve $g$ ve bütün $z$ için $df\bigl( d\Phi_z X_{g \circ \Phi}(z) \bigr) = df\bigl( X_g(\Phi(z)) \bigr)$'dir. $\Phi(z)$'deki her kovektör bir $df$'nin değeridir, dolayısıyla iki vektör eşittir. Bu, her $g$ için @eq:cano-fields eşitliğidir ve @prop:cano-fields $\Phi$'nin kanonik olduğunu söyler.

Kanonik koordinatlarda $\omega$ ve $\bar\omega$'nın ikisinin de matrisi $J$'dir. Demek ki $(\Phi^*\bar\omega)_z(u, w) = \bar\omega(Du, Dw) = u^{\mathsf T}D^{\mathsf T}JDw$'dir ve $z$'de $\Phi^*\bar\omega = \omega$, ancak ve ancak $z$'de $D^{\mathsf T}JD = J$ olduğunda geçerlidir. Bir örtünün koordinatları her $z$'ye ulaşır, dolayısıyla bütün noktalarda 1. test @eq:cano-canonical eşitliğine denktir. $z$ noktasında 1. ve 2. testler, $D(z)$ matrisi için @prop:cano-linear gereğince denktir. $D$'nin satırları $\Phi^1, \dots, \Phi^{2n}$ bileşenlerinin, yani $Q^1, \dots, Q^n, P_1, \dots, P_n$'nin devrik gradyanlarıdır. Demek ki $DJD^{\mathsf T}$'nin $a$ satırı ve $b$ sütunundaki elemanı $(\nabla\Phi^a)^{\mathsf T}J\,\nabla\Phi^b = \{\Phi^a, \Phi^b\}$'dir. Bütün elemanlar birlikte, ancak ve ancak 3. test geçerli olduğunda $J$'ninkilere eşittir. $\{P_j, Q^i\} = -\delta^i_j$ elemanları antisimetriden çıkar.
:::

::: solution exr:cano-darboux-planar
$(x, y) \in R$ için $(x, y_0)$'dan $(x, y)$'ye giden doğru parçası $R$'dedir, dolayısıyla $Y$ tanımlıdır. $s = y_0 + \tau(y - y_0)$ değişken değiştirmesi şunu verir:
$$ Y(x, y) = (y - y_0)\int_0^1f\bigl( x, y_0 + \tau(y - y_0) \bigr)\,d\tau . $$
İntegrand $(\tau, x, y)$'ye göre pürüzsüzdür. @lem:li-differentiate-under gereğince integralin sürekli kısmi türevleri vardır ve bunlar aynı türden integrallerdir. Tümevarımla $Y$ pürüzsüzdür. Analizin temel teoremi $\partial Y/\partial y = f$ verir. Demek ki
$$ dX \wedge dY = dx \wedge \Bigl( \frac{\partial Y}{\partial x}\,dx + f\,dy \Bigr) = f\,dx \wedge dy = \sigma . $$
$(X, Y)$ dönüşümü birebirdir: $X$, $x$'i verir ve sabit tutulan $x$ için $f(x, \cdot)$ fonksiyonu bir aralık üzerinde sürekli ve sıfırsızdır, dolayısıyla tek işaretlidir ve $Y(x, \cdot)$ kesin monotondur. Türevinin determinantı $f \ne 0$'dır. @thm:inverse-function gereğince dönüşüm bir yerel difeomorfizmadır. Birebir bir yerel difeomorfizma, açık bir küme üzerine bir difeomorfizmadır.

$f = y$ ve $y_0 = 0$ için $Y = \frac12y^2$ elde ederiz. O zaman $dX \wedge dY = \sigma$'dır, ama $(x, y)$ ve $(x, -y)$ noktalarının görüntüsü aynıdır.
:::

::: solution exr:cano-kepler-algebra
$\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$ kuralı $\mathbf{p} \times \mathbf{M} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p} = \mathbf{W}$ verir. Demek ki $m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$'dur. $s = \lvert\mathbf{p}\rvert^2$, $\sigma = \mathbf{q} \cdot \mathbf{p}$, $r = \lvert\mathbf{q}\rvert$ ve $N_{ij} = q^ip_j - q^jp_i = \sum_k\varepsilon_{ijk}M_k$ koyun.

Önce $\mathbf{M}$ ile parantezler. @exr:cano-angular alıştırmasının çözümünde $\delta = \{\mathbf{a} \cdot \mathbf{M}, \cdot\}$, $\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$ ve $\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$'yı sağlar ve $s$, $\sigma$ ve $r$ üzerinde $0$'dır. $\mathbf{A}$ vektörü $\mathbf{q}$ ve $\mathbf{p}$'nin, katsayıları $s$, $\sigma$ ve $r$'nin fonksiyonları olan bir bileşimidir. Demek ki $\delta\mathbf{A} = \mathbf{A} \times \mathbf{a}$ ve $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{A}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{A}$'dır.

Sonra $\mathbf{W}$'nin parantezleri. @eq:cano-bracket-coordinates ile
$$ \{q^i, s\} = 2p_i , \quad \{q^i, \sigma\} = q^i , \quad \{p_i, \sigma\} = -p_i , \quad \{s, \sigma\} = -2s , \quad \{s, p_i\} = 0 . $$
Çarpım kuralıyla şunları elde ederiz:
$$ \{sq^i, sq^j\} = 2s(p_iq^j - q^ip_j) = -2sN_{ij} , \qquad \{\sigma p_i, \sigma p_j\} = -\sigma p_ip_j + \sigma p_ip_j = 0 , $$
$$ \{sq^i, \sigma p_j\} = sq^ip_j + s\sigma\delta_{ij} - 2sq^ip_j = s\sigma\delta_{ij} - sq^ip_j . $$
Demek ki $\{W_i, W_j\} = -2sN_{ij} - \{sq^i, \sigma p_j\} + \{sq^j, \sigma p_i\} = -2sN_{ij} + s(q^ip_j - q^jp_i) = -sN_{ij}$'dir.

Şimdi karışık parantezler. $u_j$ fonksiyonu yalnızca $\mathbf{q}$'ya bağlıdır ve $\partial u_j/\partial q^l = (\delta_{jl} - u_ju_l)/r$'dir. Ayrıca $\partial W_i/\partial p_l = 2p_lq^i - q^lp_i - \sigma\delta_{il}$'dir. $\sum_lq^l(\delta_{jl} - u_ju_l) = 0$ olduğundan
$$ \{W_i, u_j\} = -\sum_l\frac{\partial W_i}{\partial p_l}\frac{\partial u_j}{\partial q^l} = -\frac1r\bigl( 2q^ip_j - \sigma u_iu_j - \sigma\delta_{ij} \bigr) , $$
burada $2q^iu_j(\mathbf{u} \cdot \mathbf{p}) = 2\sigma u_iu_j$ kullanıldı. Son iki terim $i$ ve $j$'ye göre simetriktir. Demek ki $\{W_i, u_j\} + \{u_i, W_j\} = \{W_i, u_j\} - \{W_j, u_i\} = -\frac2rN_{ij}$'dir. $\{u_i, u_j\} = 0$ olduğundan
$$ m^2\{A_i, A_j\} = -sN_{ij} + mk\,\frac2rN_{ij} = -2m\Bigl( \frac{s}{2m} - \frac kr \Bigr)N_{ij} = -2mH\,N_{ij} . $$
Bu, @eq:cano-lenz-brackets içindeki ikinci formüldür.

Ölçeklenmiş vektör için: $M_i$ ve $A_i$ fonksiyonları bütün hareketler boyunca sabittir, dolayısıyla @prop:cano-first-integral gereğince $\{M_i, H\} = \{A_i, H\} = 0$'dır. $N_-$ üzerinde $H$'nin pürüzsüz bir fonksiyonu olan $c = \sqrt{m/(-2H)}$ ile $\mathbf{D} = c\mathbf{A}$ yazın. @eq:cano-bracket-chain gereğince $c$'nin $M_i$, $A_i$ ve $c$ ile bütün parantezleri $0$'dır. Demek ki $\{M_i, D_j\} = c\{M_i, A_j\}$ ve $\{D_i, D_j\} = c^2\{A_i, A_j\} = \frac{m}{-2H} \cdot \frac{-2H}{m}N_{ij} = N_{ij}$'dir. Ayrıca $\{D_i, H\} = 0$'dır.

Bağımsızlığı göstermek için $N_-$ üzerinde $\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} = 0$ olsun. $\lvert\mathbf{A}\rvert = ke$ olduğundan (@cor:nwtn-orbit-from-a) çembersel yörüngeler üzerindeki durumlar için $\mathbf{A} = \mathbf{0}$'dır. Orada $\mathbf{M}$ her yönü alır, dolayısıyla $\mathbf{a} = \mathbf{0}$'dır. $\mathbf{p} = \mathbf{0}$ olan durumlar için $H = -k/r < 0$ ve $\mathbf{A} = -k\mathbf{u}$'dur. Demek ki $\mathbf{D}$ her yönü alır ve $\mathbf{b} = \mathbf{0}$'dır.

Geriye izomorfizmayı bulmak kalır. @eq:cano-so4 gereğince gerilen uzay parantez altında kapalıdır ve
$$ \{\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D}, \; \mathbf{a}' \cdot \mathbf{M} + \mathbf{b}' \cdot \mathbf{D}\} = (\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}') \cdot \mathbf{M} + (\mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}') \cdot \mathbf{D} . $$
$R(\mathbf{a}, \mathbf{b})$ matrisleri tam olarak çarpık simetrik $4 \times 4$ matrislerdir. $RR' - R'R$'de sol üst blok $[\hat{\mathbf{a}}, \hat{\mathbf{a}}'] - (\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})$'dir. $(\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})\mathbf{x} = \mathbf{b}(\mathbf{b}' \cdot \mathbf{x}) - \mathbf{b}'(\mathbf{b} \cdot \mathbf{x}) = -(\mathbf{b} \times \mathbf{b}') \times \mathbf{x}$ olduğundan ve @prop:lgp-so3-cross gereğince bu blok $\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}'$ vektörüne aittir. Sağ üst blok $\mathbf{a} \times \mathbf{b}' - \mathbf{a}' \times \mathbf{b} = \mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}'$'dür. Demek ki $\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} \mapsto R(\mathbf{a}, \mathbf{b})$ parantezi komütatöre taşır. Bağımsızlık gereğince iyi tanımlıdır ve birebir örtendir. Demek ki $\mathfrak{so}(4)$ üzerine bir izomorfizmadır. Özel olarak gerilen uzay, @thm:cano-jacobi-identity gereğince zorunlu olduğu gibi, Jacobi özdeşliğini sağlar.
:::

::: solution exr:cano-moser
1. $\int_M(\mu_1 - \mu_0) = 0$'dır. @thm:drc-top-cohomology gereğince $\mu_1 - \mu_0$'ın $H^n(M)$'deki sınıfı $0$'dır, dolayısıyla pürüzsüz bir $\alpha$ $(n - 1)$-formu için $\mu_1 - \mu_0 = d\alpha$'dır. $0 \le t \le 1$ için $\mu_t = (1 - t)\mu_0 + t\mu_1$ formu pozitiftir. $M$ kompakt olduğundan, $[0, 1]$'i içeren açık bir $I$ aralığındaki bütün $t$'ler için pozitiftir. Bir $p$ noktasında, $T_pM$'den alterne $(n - 1)$-formlara giden $Z \mapsto i_Z\mu_t$ doğrusal dönüşümü, $\mu_t \ne 0$ olduğundan birebirdir. İki uzayın da boyutu $n$'dir, dolayısıyla dönüşüm birebir örtendir. Haritalarda $Z_t$, $(t, p)$'ye pürüzsüz bağlı, tersinir bir matrisi olan bir doğrusal sistemin çözümüdür. Demek ki $Z_t$ vardır, biriciktir ve $(t, p)$'ye göre pürüzsüzdür.

2. $I \times M$ üzerinde $\hat{Z} = \partial_t + Z_t$ olsun. İntegral eğrileri, zamanın bir kaydırılmasıyla, $(t, \psi_t(p))$'dir. $t$, $[0, 1]$'de olduğu sürece kompakt $[0, 1] \times M$ kümesinde kalırlar. Demek ki bütün bu anlar için, ileriye ve geriye doğru, vardırlar. @thm:vff-fundamental-flows gereğince $\psi_t$, $0 \le t \le 1$ için $M$'nin bir difeomorfizmasıdır.

$\hat\mu$, $I \times M$ üzerinde, $(t, p)$'de $\mu_t$'nin katsayılarını taşıyan ve $dt$ içermeyen $n$-form olsun. $j_t(p) = (t, p)$ ve $\Theta$, $\hat{Z}$'nin akışı olsun. O zaman $\Theta_t \circ j_0 = j_t \circ \psi_t$ ve $j_t^*\hat\mu = \mu_t$'dir. Demek ki $\psi_t^*\mu_t = j_0^*\Theta_t^*\hat\mu$'dür ve @lem:tlie-flow-derivative gereğince
$$ \frac{d}{dt}\psi_t^*\mu_t = j_0^*\Theta_t^*\mathcal{L}_{\hat{Z}}\hat\mu = \psi_t^*\bigl( j_t^*\mathcal{L}_{\hat{Z}}\hat\mu \bigr) . $$
Burada $i_{\hat{Z}}\hat\mu$, $dt$ içermeyen $i_{Z_t}\mu_t$'dir ve $d\mu_t$ $M$ üzerinde alınmak üzere $d\hat\mu = dt \wedge \partial_t\mu_t + d\mu_t$'dir. Cartan formülü (@thm:dfm-cartan) ve $j_t^*dt = 0$ şunu verir:
$$ j_t^*\mathcal{L}_{\hat{Z}}\hat\mu = d(i_{Z_t}\mu_t) + \partial_t\mu_t + i_{Z_t}d\mu_t = -d\alpha + (\mu_1 - \mu_0) + 0 = 0 . $$
Demek ki $\psi_t^*\mu_t$, $t$'ye bağlı değildir. $t = 0$'da $\mu_0$, $t = 1$'de $\psi_1^*\mu_1$'dir.

3. Noktanın $0$ olduğu bir harita alın. @thm:form-symplectic-basis gereğince onu, $0$ noktasında $\omega = \omega_0 = \sum dq^i \wedge dp_i$ olacak biçimde doğrusal olarak değiştirebiliriz. $\omega_t = \omega_0 + t(\omega - \omega_0)$ olsun. $0$'da her $t$ için $\omega_0$'dır, dolayısıyla determinantı orada $0$ değildir. Determinant $(t, z)$'ye göre süreklidir ve $[0, 1]$ kompakttır. Demek ki $0$ etrafında bir $B$ yuvarı ve $[0, 1]$'i içeren açık bir $I$ aralığı vardır ki $t \in I$ için $\omega_t$, $B$ üzerinde dejenere değildir.

$\omega - \omega_0$ formu kapalıdır. @thm:drc-poincare-lemma gereğince $B$ üzerinde $d\alpha$'dır. $\alpha$'dan, katsayıları $\alpha$'nın $0$'daki sabit katsayıları olan formu çıkarın. Bu form kapalıdır, dolayısıyla $d\alpha$ değişmez ve artık $0$'da $\alpha = 0$'dır. $i_{Z_t}\omega_t = -\alpha$ olsun. $\omega_t$ dejenere olmadığından bunun biricik ve pürüzsüz bir çözümü vardır ve $Z_t(0) = 0$'dır.

$\psi_t(0) = 0$ eğrisi $0 \le t \le 1$ için vardır. $\hat{Z}$'nin akışının tanım kümesi açıktır ve $[0, 1] \times \{(0, 0)\}$'ı içerir. Demek ki $\psi_1$, $0$'ın bir $V$ komşuluğu üzerinde tanımlıdır ve $0$'ın açık bir komşuluğu üzerine bir difeomorfizmadır. $d\omega_t = 0$ olduğundan 2. maddenin hesabı $\mu_t$'nin yerinde $\omega_t$ ile geçerlidir. $V$ üzerinde $\psi_1^*\omega = \omega_0$ verir. Demek ki haritayla bileşkesi alınan $\psi_1^{-1}$, noktanın yakınında $\omega$ için kanonik koordinatlar verir.
:::

::: solution exr:cano-modified-hamiltonian
1. @eq:cano-bracket-derivative gereğince $\mathsf{A}$, $X_T$ boyunca türevdir. $X_T$'nin $s$ süresindeki akışı $L_s$ sürüklenmesidir, dolayısıyla $\frac{d}{ds}(G \circ L_s) = (\mathsf{A}G) \circ L_s$'dir. Buradan $G \circ L_s$'nin Taylor serisi $\sum\frac{s^j}{j!}\mathsf{A}^jG = e^{s\mathsf{A}}G$ olur. Aynı biçimde $G \circ K_s$'nin serisi $e^{s\mathsf{B}}G$'dir. Şimdi $G \circ S_h = ((G \circ K_{h/2}) \circ L_h) \circ K_{h/2}$'dir. Demek ki ilk $K_{h/2}$ dönüşümünün operatörü en son uygulanır ve seri, $E(h) = e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}$ ile, $E(h)G$'dir.

2. $E(h) = \sum h^jE_j$ yazın. O zaman $E_0 = 1$, $E_1 = \mathsf{A} + \mathsf{B}$ ve $E_2 = \frac12(\mathsf{A} + \mathsf{B})^2$'dir ve
$$ E_3 = \frac{\mathsf{A}^3}{6} + \frac{\mathsf{B}^3}{6} + \frac{\mathsf{A}^2\mathsf{B} + \mathsf{B}\mathsf{A}^2}{4} + \frac{\mathsf{B}^2\mathsf{A} + \mathsf{A}\mathsf{B}^2}{8} + \frac{\mathsf{B}\mathsf{A}\mathsf{B}}{4} . $$
$(\mathsf{A} + \mathsf{B})G = \{G, H\}$'dir, dolayısıyla $E_1H = E_2H = 0$'dır. $G = \mathsf{A}H = \{U, T\} = U'p$ olsun. O zaman $\mathsf{B}H = -G$'dir ve
$$ E_3H = \Bigl( \frac16 - \frac14 \Bigr)\mathsf{A}^2G + \Bigl( \frac18 - \frac16 \Bigr)\mathsf{B}^2G - \frac18\mathsf{A}\mathsf{B}G + \Bigl( \frac14 - \frac14 \Bigr)\mathsf{B}\mathsf{A}G . $$
$T = \frac12p^2$ için operatörler $\mathsf{A} = p\,\partial_q$ ve $\mathsf{B} = -U'\,\partial_p$'dir. Demek ki $\mathsf{A}^2G = U'''p^3$, $\mathsf{B}G = -U'^2$, $\mathsf{B}^2G = 0$ ve $\mathsf{A}\mathsf{B}G = -2U'U''p$'dir. Bu şunu verir:
$$ E_3H = -\frac1{12}U'''p^3 + \frac14U'U''p . $$
$E(h)\tilde{H}_h - \tilde{H}_h$'de $h^3$'ün katsayısı $E_3H + (\mathsf{A} + \mathsf{B})H_2$'dir. Şunu alın:
$$ H_2 = \frac1{12}p^2U'' - \frac1{24}U'^2 . $$
O zaman $\mathsf{A}H_2 = \frac1{12}p^3U''' - \frac1{12}pU'U''$ ve $\mathsf{B}H_2 = -\frac16pU'U''$'dür. Toplam $\frac1{12}U'''p^3 - \frac14U'U''p = -E_3H$'dir. Demek ki $h^3$'ün katsayısı $0$'dır. $U = -\cos q$ için bu, @eq:cano-modified-verlet eşitliğidir.

$R(h) = E(h)\tilde{H}_h - \tilde{H}_h$ olsun ve $ch^4$ onun $4$ dereceli terimi olsun. Daha düşük dereceli terimler $0$'dır. $E(-h)E(h) = 1$ ve $\tilde{H}_{-h} = \tilde{H}_h$ olduğundan
$$ E(-h)R(h) = \tilde{H}_h - E(-h)\tilde{H}_h = -R(-h) . $$
$4$ dereceli terimler $c = -c$ verir, dolayısıyla $c = 0$'dır. $(h, z) \mapsto \tilde{H}_h(S_h(z)) - \tilde{H}_h(z)$ fonksiyonu pürüzsüzdür ve $h$'ye göre $4$. mertebeye kadar olan türevleri $h = 0$'da $0$'dır. Taylor formülü, kompakt bir kümedeki $z$ ve $0 \le h \le 1$ için $Ch^5$ sınırını verir.

3. $C_1h^5$, 2. maddenin kompakt küme üzerindeki sınırı olsun ve orada $\lvert H_2 \rvert \le C_2$ olsun. $kh \le t$ olan $k$ adımdan sonra $\tilde{H}_h$ en çok $kC_1h^5 \le C_1th^4$ kadar değişmiştir. Ayrıca $H = \tilde{H}_h - h^2H_2$'dir, dolayısıyla $\lvert H(S_h^kz_0) - H(z_0) \rvert \le C_1th^4 + 2C_2h^2$'dir.

Demek ki $h^{-2}$ büyüklüğündeki sürelere kadar hata $O(h^2)$'dir ve bu mertebede büyüme yoktur. Serinin daha büyük bir kısmı daha uzun süreler verir ve @eq:cano-long-time üstel olarak uzun süreler için bu türden bir sonuçtur.

4. $h^2$ mertebesine kadar, bir $(q, p)$ noktasındaki enerji hatası $-h^2\bigl( H_2(q, p) - H_2(1, 0) \bigr)$'dir ve noktalar $O(h^2)$ farkıyla $\frac12p^2 = \cos q - \cos 1$ üzerindedir. $[\cos 1, 1]$'deki $c = \cos q$ ile
$$ H_2(q, p) - H_2(1, 0) = \frac{c(c - \cos 1)}{6} - \frac{1 - c^2}{24} + \frac{\sin^21}{24} . $$
Bu, $c = \cos 1$'de $0$'dır ve $c > 0$ ile artar. Demek ki en büyük değer $c = 1$'de, en alttadır:
$$ \frac{1 - \cos 1}{6} + \frac{\sin^21}{24} \approx 0.1061 . $$
$0.1061h^2$ öngörüsü $h = 0.1$ için $0.00106$, $h = 0.2$ için $0.00424$'tür. @ex:cano-pendulum-energy içindeki tabloda $t = 10$'a kadar aynı değerler vardır.
:::

::: solution exr:cano-compute
`EnergyError` fonksiyonunu `ExplicitEuler`, `SymplecticEuler`, `StormerVerlet` ve `RK4` yöntemleriyle çağırın.

| Yöntem | $h$ | $t = 10$ | $t = 10^3$ | $t = 10^4$ |
| --- | --- | --- | --- | --- |
| açık Euler | $0.1$ | $0.540$ | $40$'tan çok | $100$'den çok |
| açık Euler | $0.2$ | $1.32$ | $40$'tan çok | $100$'den çok |
| simplektik Euler | $0.1$ | $0.0226$ | $0.0226$ | $0.0226$ |
| simplektik Euler | $0.2$ | $0.0473$ | $0.0473$ | $0.0473$ |
| Störmer-Verlet | $0.1$ | $0.00106$ | $0.00106$ | $0.00106$ |
| Störmer-Verlet | $0.2$ | $0.00424$ | $0.00425$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.59 \cdot 10^{-5}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.46 \cdot 10^{-3}$ | $1.44 \cdot 10^{-2}$ |

Açık Euler'in ve RK4'ün hataları $t$ ile büyür. $10^3$'ten $10^4$'e RK4'ün hatası $10$'a yakın bir çarpanla büyür. İki simplektik yöntemin hataları büyümez. $h$ yarıya indirildiğinde $t = 10^4$'teki hata, simplektik Euler için yaklaşık $2.1$'e, Störmer-Verlet için $4.0$'a ve RK4 için yaklaşık $31$'e bölünür. Paketin testi bu sayıları kontrol eder.
:::

::: solution exr:cano-lean
Mathlib'de iki olgu da her sonlu indis tipi ve her değişmeli halka için vardır.

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 :=
  Matrix.J_squared (Fin 2) ℝ

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ :=
  Matrix.J_transpose (Fin 2) ℝ
```

$J$'nin yerine $-J$ konursa her denklemin iki tarafı ya aynı kalır ya da birlikte işaret değiştirir.
:::
