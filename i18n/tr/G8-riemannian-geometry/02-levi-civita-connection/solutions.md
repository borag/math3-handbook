---
title: "Çözümler"
source: content/G8-riemannian-geometry/02-levi-civita-connection/solutions.md
source_hash: "1aae0687"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcc-opening
1. $\lvert \cos\varphi \rvert = 1/\sqrt{2}$ olanlar için, yani $\varphi = 45^\circ$ ve $\varphi = 135^\circ$ için.
2. $\partial_y = \sin\theta \, \partial_r + \frac{\cos\theta}{r} \, \partial_\theta$'dır. $\sin\theta$ ve $\cos\theta/r$ bileşenleri sabit değildir.
3. $f = 1 + y$. O zaman $[fX, Y] = -(Yf) X = -\partial_x$'tir, ama $[X, Y] = 0$'dır.
:::

::: answer chk:lcc-connections
1. Birincisi, @prop:lcc-affine gereğince, bir koneksiyondur: ek terim $X$'e ve $Y$'ye göre fonksiyonlar üzerinde doğrusaldır. İkincisi değildir. Çarpım kuralında $2(Xf) Y$ vardır.
2. @eq:lcc-change-of-frame içinde $a = e^h$ ile $\omega' = \omega + dh$'dir.
3. $\partial_r = e_1$ ve $\partial_\theta = r e_2$'dir. Demek ki $\nabla \partial_r = d\theta \, e_2 = \frac{1}{r} \, d\theta \, \partial_\theta$ ve $\nabla \partial_\theta = dr \, e_2 - r \, d\theta \, e_1 = \frac{1}{r} \, dr \, \partial_\theta - r \, d\theta \, \partial_r$'dir. Bu nedenle $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$ ve $\Gamma^r_{\theta\theta} = -r$'dir. Ötekiler $0$'dır.
:::

::: answer chk:lcc-curves
1. $D_t s = -(\sin t) u + (\cos t) v$'dir, yani $E_p$'deki alışılmış türevdir. Paralel kesitler sabit olanlardır.
2. Vektör bir turda $-2\pi\cos\varphi$ döner. Bu, $0 < \varphi < \pi$ için yalnızca $\varphi = 90^\circ$ ise $2\pi$'nin bir katıdır. İki turdan sonra koşul $2\cos\varphi \in \mathbb{Z}$'dir, dolayısıyla $\varphi = 60^\circ$, $90^\circ$ ya da $120^\circ$'dir.
3. $\dot{y} = -\alpha(c') y$ denklemi $P_c = e^{-\int_c \alpha}$'yı verir.
:::

::: answer chk:lcc-induced
1. Birim dönüşüm. 4\. kurala göre $(\nabla_X \mathrm{id})(s) = \nabla_X s - \nabla_X s = 0$'dır.
2. $(\nabla_{\partial_i} dx^k)(\partial_j) = \partial_i(\delta^k_j) - dx^k(\Gamma^l_{ij} \partial_l) = -\Gamma^k_{ij}$'dir. Demek ki $\nabla_{\partial_i} dx^k = -\Gamma^k_{ij} \, dx^j$'dir.
3. $P_c$, @prop:lcc-metric gereğince ortogonaldir. $c$ boyunca yönlendirilmiş bir ortonormal çatı alın. $c(a)$'dan $c(t)$'ye taşımanın bu çatıdaki determinantı $t$'ye göre süreklidir, $\pm 1$'dir ve $1$'den başlar. Demek ki sonda $1$'dir. $c(a) = c(b)$'deki iki çatı, determinantı $1$ olan bir dönüşümle birbirinden ayrılır, dolayısıyla $\det P_c = 1$'dir.
:::

::: answer chk:lcc-curvature
1. Yalnızca $A^1_2$, $0$'dan farklı olduğundan $A \wedge A = 0$'dır. Demek ki $\Omega^1_2 = dx \wedge dy$ ve öbür elemanlar $0$'dır.
2. $\omega$ çarpık simetriktir, dolayısıyla $d\omega$ da öyledir. Ayrıca $\omega^i_k \wedge \omega^k_j = \omega^k_i \wedge \omega^j_k = -\omega^j_k \wedge \omega^k_i$'dir, dolayısıyla $\omega \wedge \omega$ çarpık simetriktir. Demek ki $\Omega$ da öyledir.
3. Uzunluğu $1$ olan bir çatıda $1 \times 1$ matrisi $\omega$ çarpık simetriktir, dolayısıyla $0$'dır.
:::

::: answer chk:lcc-holonomy
1. Aşikâr koneksiyon için $\{ 1 \}$'dir. Möbius şeridi için $\{ 1, -1 \}$'dir.
2. Grubu $e^{-2\pi ia}$ üretir. Grup, ancak ve ancak $a$ rasyonel ise sonludur.
3. @thm:lcc-flat-bundles gereğince bunlar, eşlenik olma farkıyla, $B^2 = 1$ olan $B = \rho(\gamma)$ matrislerine karşılık gelir. Böyle bir matris köşegenleştirilebilirdir ve özdeğerleri $1$ ve $-1$'dir. $-1$'in katlılığı $0, 1, \dots, r$'dir, dolayısıyla $r + 1$ demet vardır.
:::

::: answer chk:lcc-levi-civita
1. $\langle X \times Y, Z \rangle + \langle Y, X \times Z \rangle = 0$ olduğundan metriktir. Burulması $X \times Y - Y \times X = 2 X \times Y$'dir.
2. $g$'ninkiyle aynı koneksiyon. @eq:lcc-koszul eşitliğinin iki tarafı da $c^2$ ile çarpılır.
3. $f = r$, $\Gamma^r_{\theta\theta} = -r$ ve $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$ verir; bunlar Kısım 2.2'dekilerle aynıdır.
:::

::: answer chk:lcc-frames
1. $d\theta^1 = \frac{1}{y^2} \, dx \wedge dy$ ve $d\theta^2 = 0$'dır. $\omega^2_1 = dx/y$ formu @eq:lcc-cartan-first denklemini sağlar: $\omega^2_1 \wedge \theta^2 = \frac{1}{y^2} \, dx \wedge dy$ ve $\omega^2_1 \wedge \theta^1 = 0$'dır.
2. $\operatorname{Hess} f(\partial_r, \partial_r) = 1$, $\operatorname{Hess} f(\partial_r, \partial_\theta) = 0$ ve $\operatorname{Hess} f(\partial_\theta, \partial_\theta) = -\Gamma^r_{\theta\theta} \, r = r^2$'dir. Demek ki $\operatorname{Hess} f = g$'dir.
3. $\Delta f$'nin $M$ üzerindeki integrali, @prop:lcc-divergence gereğince, $0$'dır; $1$'in integrali ise $M$'nin hacmidir ve bu pozitiftir.
:::

::: answer chk:lcc-computing
1. $\sin x + \varepsilon \cos x$ ve $1/x - \varepsilon/x^2$.
2. Hata yaklaşık $10^4$'e bölünür, dolayısıyla yaklaşık $3.9 \cdot 10^{-9}$'dur.
:::

## Alıştırmalar

::: solution exr:lcc-half-space
Burada $g_{ij} = \delta_{ij}/z^2$'dir ve yalnızca $\partial_z g_{ii} = -2/z^3$, $0$'dan farklıdır. $g^{ii} = z^2$ ile
$$ \Gamma^x_{xz} = \Gamma^x_{zx} = \Gamma^y_{yz} = \Gamma^y_{zy} = \Gamma^z_{zz} = -\frac{1}{z} , \qquad \Gamma^z_{xx} = \Gamma^z_{yy} = \frac{1}{z} , $$
ve ötekilerin hepsi $0$'dır.
:::

::: solution exr:lcc-meridian
@eq:lcc-sphere-forms gereğince $\partial_\varphi$ üzerinde $\omega = 0$'dır, dolayısıyla bir meridyen boyunca $e_1, e_2$ çatısı paraleldir. Ekvatorda $\cos\varphi = 0$'dır, dolayısıyla çatı orada da paraleldir. Demek ki vektörün güney yönüyle yaptığı açı bütün yol boyunca sabittir. Kutupta, ikinci meridyenin güney yönü, birincininkinin $\alpha$ kadar döndürülmüşüdür. Demek ki vektör $\alpha$ kadar dönmüştür. Bu, üçgenin alanıdır: $\alpha \int_0^{\pi/2} \sin\varphi \, d\varphi = \alpha$.
:::

::: solution exr:lcc-radial-divergence
Burada $\sqrt{G} = f$'dir, dolayısıyla @eq:lcc-divergence, $\frac{1}{f}(rf)' = 1 + rf'/f$ verir. Üç sonuç $2$, $1 + r \cot r$ ve $1 + r \coth r$'dir. $r = 0.8$'de bunlar $2$, $1.776972$ ve $2.204753$'tür.
:::

::: solution exr:lcc-three-operators
Birincisi bir koneksiyondur, çünkü $\langle X, Y \rangle \partial_x$ iki değişkenine göre de fonksiyonlar üzerinde doğrusaldır. İkincisi $Y$'ye göre toplamsal değildir: $Y = 0$ için $0$ değil, $X$ verir. Üçüncüsü $X$'e göre toplamsal değildir: $X$ ve $-X$ için $|X| Y$ terimlerinin toplamı $0$ değil, $2|X| Y$'dir.
:::

::: solution exr:lcc-prove-metric
*1 ve 3.* $(s_i)$ bir ortonormal çatı olsun. @eq:lcc-metric içinde $s = s_j$ ve $u = s_i$ koyun. Sol taraf $0$, sağ taraf $\langle \omega^k_j(X) s_k, s_i \rangle + \langle s_j, \omega^k_i(X) s_k \rangle = \omega^i_j(X) + \overline{\omega^j_i(X)}$'tir. Demek ki 1, 3'ü gerektirir. 3 geçerliyse @eq:lcc-metric çatının kesitleri için geçerlidir. $s$ ya da $u$ bir fonksiyonla çarpıldığında @eq:lcc-metric eşitliğinin iki tarafı aynı biçimde değişir, dolayısıyla eşitlik bütün kesitler için geçerlidir.

*3, 2'yi gerektirir.* $y$ ve $z$, $c$ boyunca iki paralel kesitin bir ortonormal çatıdaki bileşenleri ve $B = \omega(c')$ olsun. O zaman $\dot{y} = -By$ ve $\dot{z} = -Bz$'dir. Demek ki $\frac{d}{dt} \sum_i y^i \bar{z}^i = -\sum_{i,j} (B^i_j + \overline{B^j_i}) \, y^j \bar{z}^i = 0$'dır.

*2, 1'i gerektirir.* $c$, $c'(0) = X_p$ olan bir eğri olsun. $E_p$'nin bir ortonormal tabanını $c$ boyunca taşıyın. 2'ye göre bu, ortonormal $u_i(t)$ paralel kesitlerini verir. $c$ boyunca $s = y^i u_i$ ve $u = z^i u_i$ yazın. O zaman $\langle s, u \rangle = \sum_i y^i \bar{z}^i$ ve $D_t s = \dot{y}^i u_i$, $D_t u = \dot{z}^i u_i$'dir. Toplamın $0$'daki türevi, $p$'deki @eq:lcc-metric eşitliğidir.
:::

::: solution exr:lcc-stereographic-frame
1. $u = \log 2 - \log(1 + x^2 + y^2)$ ile $\theta^1 = e^u dx$ ve $\theta^2 = e^u dy$ yazın. O zaman $d\theta^1 = -u_y e^u \, dx \wedge dy$ ve $d\theta^2 = u_x e^u \, dx \wedge dy$'dir. $\omega^2_1 = u_x \, dy - u_y \, dx$ formu @eq:lcc-cartan-first denklemini sağlar. Demek ki
$$ \omega^2_1 = \frac{2(y \, dx - x \, dy)}{1 + x^2 + y^2} , \qquad d\omega^2_1 = (u_{xx} + u_{yy}) \, dx \wedge dy = -\frac{4 \, dx \wedge dy}{(1 + x^2 + y^2)^2} = -\theta^1 \wedge \theta^2 . $$
2. @eq:lcc-sphere-curvature gereğince her ortonormal çatı için $d\omega^2_1 = \Omega^2_1 = -\theta^1 \wedge \theta^2$'dir, çünkü yönlendirmenin değişmesi iki tarafı da $-1$ çarpanıyla değiştirir. $S^2$'nin tamamı üzerinde bir çatının var olduğunu varsayın. O zaman $\omega^2_1$, $S^2$ üzerinde bir $1$-formdur ve @thm:stk-stokes gereğince $\int_{S^2} d\omega^2_1 = 0$'dır. Ama $\theta^1 \wedge \theta^2$, sabit bir işaretle $\pm$ alan formudur. Demek ki integral $\pm 4\pi$'dir ve bu bir çelişkidir.
:::

::: solution exr:lcc-critical-hessian
1. @eq:lcc-hessian gereğince $\operatorname{Hess} f(X, Y) = X(Yf) - df(\nabla_X Y)$'dir ve $df_p = 0$'dır. Demek ki $p$'de $X(Yf)$'dir ve bu, metrik içermez.
2. $f(x) = x$ olsun. $dx^2$ metriği için Hesse formu $0$'dır. $h(x)^2 dx^2$ için sembol $h'/h$'dir, dolayısıyla $\operatorname{Hess} f(\partial_x, \partial_x) = -h'/h$'dir. $h = e^x$ ve $h = e^{-x}$ seçimleri $-1$ ve $1$ verir.
:::

::: solution exr:lcc-product
$X, X'$, $M$'den, $Y, Y'$ de $N$'den yükseltilmiş olsun. Bütün $[X, Y]$ parantezleri sıfırdır ve $\langle X, X' \rangle$, $N$ boyunca sabittir. @eq:lcc-koszul gereğince $\nabla_X X'$, $M$ üzerindeki alanın yükseltmesidir, $\nabla_Y Y'$, $N$ üzerindeki alanın yükseltmesidir ve $\nabla_X Y = \nabla_Y X = 0$'dır. Örneğin $2 \langle \nabla_X X', Y \rangle = -Y \langle X, X' \rangle = 0$'dır.

Demek ki $\nabla_X X'$, $M$'den yükseltildiğinden $R(X, Y) X' = \nabla_X \nabla_Y X' - \nabla_Y \nabla_X X' = 0 - 0$'dır. Aynı yolla $R(X, Y) Y' = 0$'dır. Yükseltilen alanlar her teğet uzayı gerer, dolayısıyla $R(X, Y) = 0$'dır.
:::

::: solution exr:lcc-conformal
1. $g'$ için @eq:lcc-koszul içinde birinci terim $X(e^{2u} \langle Y, Z \rangle) = e^{2u} \big( X \langle Y, Z \rangle + 2(Xu) \langle Y, Z \rangle \big)$'dir ve böyle devam eder. $2e^{2u}$'ya bölün:
$$ \langle \nabla'_X Y, Z \rangle = \langle \nabla_X Y, Z \rangle + (Xu) \langle Y, Z \rangle + (Yu) \langle Z, X \rangle - (Zu) \langle X, Y \rangle . $$
$Zu = \langle \operatorname{grad} u, Z \rangle$ olduğundan bu, @eq:lcc-conformal eşitliğidir.
2. Yalnızca sabit $u$ için. Koneksiyonlar uyuşuyorsa bir noktada $\langle X, X \rangle = 1$ olan $X = Y$ alın: $2(Xu) X = \operatorname{grad} u$'dur. $X$ ile iç çarpım $2 Xu = Xu$ verir, dolayısıyla her birim vektör için $Xu = 0$'dır.
:::

::: solution exr:lcc-same-curves
@prop:lcc-affine gereğince $A(X, Y) = \nabla'_X Y - \nabla_X Y$ bir tensördür. Burulmalar uyuşur, dolayısıyla $A(X, Y) - A(Y, X) = 0$'dır. $v \in T_pM$ olsun. Bir haritada $D_t c' = 0$, $c$ için ikinci mertebeden bir diferansiyel denklemdir, dolayısıyla $t = 0$'ın yakınında $c'(0) = v$ olan bir çözümü vardır. Varsayıma göre $D'_t c' = 0$ da geçerlidir. @eq:lcc-along-chart gereğince $0 = D'_t c' - D_t c' = A(c', c')$'dür. Demek ki her $v$ için $A(v, v) = 0$'dır. O zaman $2A(v, w) = A(v + w, v + w) - A(v, v) - A(w, w) = 0$'dır.
:::

::: solution exr:lcc-parallel-sections
1. $p$'yi sabit tutun. Bir $s$ paralel kesiti, $p$'den çıkan her $c$ eğrisi için $s(c(1)) = P_c \, s(p)$'yi sağlar. Demek ki $s \mapsto s(p)$ birebir doğrusal bir $\mathcal{P} \to E_p$ dönüşümüdür.
2. $\nabla$ düz ise, temel grup aşikâr olduğundan, $E$, koneksiyonuyla birlikte, @thm:lcc-flat-bundles gereğince $M \times \mathbb{R}^r$'dir. Sabit kesitler $\dim \mathcal{P} = r$ verir. Tersine, $s_1, \dots, s_r$, $\mathcal{P}$'nin bir tabanı olsun. 1. maddeye göre değerler her noktada bağımsızdır. Demek ki bunlar bir paralel çatıdır ve $\nabla$, @thm:lcc-flat gereğince düzdür.
3. $\rho(1) = -1$ olan Möbius şeridi. Bir paralel kesit için $s(p) = -s(p)$ olurdu.
:::

::: solution exr:lcc-line-bundle
1. @exr:lcc-parallel-sections gereğince $0$ olmayan bir paralel kesit vardır. $P_c$ bir izomorfizma olduğundan bu kesitin sıfırı yoktur. Hiçbir yerde sıfır olmayan bir kesit, doğru demetinin bir çatısıdır.
2. Bir doğru demeti üzerindeki bir metrik koneksiyonun $\Omega$ eğriliği saf sanaldır. Demek ki gerçek $\beta = \operatorname{Im} \alpha$ $1$-formuyla $\Omega = i \, d\beta$'dır. $\nabla' = \nabla - i\beta$ koneksiyonu metriktir ve @eq:lcc-structure gereğince eğriliği $\Omega - i \, d\beta = 0$'dır. Madde 1'i kullanın.
:::

::: solution exr:lcc-small-square
Karenin düzleminde, $p = (0, 0)$ olan $(\sigma, \tau)$ koordinatlarını kullanın. $E_p$'nin bir tabanını alın, onu $\tau = 0$ boyunca ve sonra her $(\sigma, 0)$ noktasından $\tau$ yönünde taşıyın. Bu çatıda her yerde $\omega(\partial_\tau) = 0$, $\tau = 0$ için de $\omega(\partial_\sigma) = 0$'dır. Demek ki $(\omega \wedge \omega)(\partial_\sigma, \partial_\tau) = 0$'dır ve @eq:lcc-structure şunu verir:
$$ \Omega(\partial_\sigma, \partial_\tau) = -\partial_\tau \big( \omega(\partial_\sigma) \big) , \qquad \omega(\partial_\sigma)(\sigma, \tau) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau)(\sigma, \tau') \, d\tau' . $$
Demek ki $\tau = t$ kenarı üzerinde, ikinci mertebeden terimler farkıyla $\omega(\partial_\sigma) = -t \, \Omega_p(X, Y)$'dir. İlk iki kenar boyunca ve son kenar boyunca taşıma bu çatıda birim dönüşümdür. Üçüncü kenarda eğrinin hız vektörü $-\partial_\sigma$'dır, dolayısıyla $s$ süresince $\dot{y} = \omega(\partial_\sigma) y$'dir. Bu, üçüncü mertebeden terimler farkıyla $y \mapsto y - st \, \Omega_p(X, Y) y$'yi verir.

Öteki yön ters dönüşümü verir; bu, üçüncü mertebeden terimler farkıyla $1 + st \, R(X, Y)$'dir. Birinci yön için, $X = \partial_\varphi$ ve $Y = \partial_\theta$ ile küre üzerinde, @eq:lcc-sphere-curvature, $e_1 \mapsto e_1 + st \sin\varphi \, e_2$ verir. Bu, @fig:lcc-loop içindeki dönmedir.
:::

::: solution exr:lcc-lie-group
1. Sol değişmez alanlar için $\langle Y, Z \rangle$ sabittir ve @prop:lcc-biinvariant ispatındaki gibi $c \langle [X, Y], Z \rangle + c \langle Y, [X, Z] \rangle = 0$'dır. Demek ki $\nabla^c$ metriktir. Burulma $c[X, Y] - c[Y, X] - [X, Y] = (2c - 1)[X, Y]$'dir.
2. Jacobi özdeşliğine göre $[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$'dir. Demek ki
$$ R(X, Y) Z = c^2 [[X, Y], Z] - c[[X, Y], Z] = (c^2 - c) [[X, Y], Z] . $$
Bu, $c = 0$ ve $c = 1$ için sıfırdır. Bu eğriliğin her $G$ üzerinde sıfır olduğu başka bir $c$ yoktur, çünkü $\mathrm{SU}(2)$ üzerinde bazı $X, Y, Z$ için $[[X, Y], Z] \ne 0$'dır. $c = \frac{1}{2}$ için $-\frac{1}{4} [[X, Y], Z]$'dir.
3. $c = 0$ için sol değişmez alanların bir tabanı paraleldir. $c = 1$ için sağ değişmez alanlar alın. Sol değişmez $E_j$'lerle $Z = h^j E_j$ ve $X$ sol değişmez olsun. O zaman $\nabla^1_X Z = (Xh^j) E_j + h^j [X, E_j] = [X, Z]$'dir. Bu, sağ değişmez bir $Z$ için $0$'dır, çünkü $X$ ve $Z$'nin akışları sağ ve sol çarpmalardır ve bunlar değişmelidir.
:::

::: solution exr:lcc-ambrose-singer
1. Kare üzerindeki $F^*E$ demeti aşikârdır ve bir $\omega$ koneksiyon formu vardır. Sınırın çevresinde taşıma, integral sınır üzerinden alınmak üzere $e^{-\int \omega}$'dır ve Stokes teoremine göre $\int_{\partial} \omega = \int F^* \Omega$'dır. Üç kenar, taşıması $1$ olan sabit eğrilerdir. Demek ki $P_c^{\pm 1} = \exp \int F^*\Omega$'dır; burada işaret üst kenarın yönüne bağlıdır.
2. $c$'nin ardından izlenen, $q$'dan çıkan bir eğri, $p$'den çıkan bir eğridir. Bu, birinci iddiayı verir. $\mathfrak{h}_q$'nun bir tabanını bir haritada $q$'dan çıkan ışınlar boyunca taşıyın. Bu, $q$'nun yakınında $\mathfrak{h}_x$ uzaylarının pürüzsüz bir çatısıdır. Demek ki bunlar, $\operatorname{End} E$'nin, taşımanın koruduğu pürüzsüz bir altdemetini oluşturur. @prop:lcc-from-transport gereğince $\nabla_X$ onun kesitlerini kendi kesitlerine gönderir. Demek ki onun bir $A$ kesiti için $\operatorname{End} E$'nin eğriliği, @prop:lcc-induced içindeki 4. kurala göre, değerleri altdemette olan $[R(X, Y), A]$'yı verir. Demek ki $A \in \mathfrak{h}_q$ için $[R(u, v), A] \in \mathfrak{h}_q$'dur. $P_c$ ile eşleyin: o zaman $A \in \mathfrak{h}_p$ için $[P_c^{-1} R(u, v) P_c, A] \in \mathfrak{h}_p$'dir.
3. $F^*E$ üzerindeki koneksiyon için, $(\sigma, \tau) \in [0, 1]^2$ koordinatlarında, @exr:lcc-small-square çözümündeki çatıyı alın. Bu çatıda $\omega(\partial_\tau) = 0$ ve $\omega(\partial_\sigma) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau) \, d\tau'$'dür. Çatı $p$'den eğriler boyunca taşınmıştır, dolayısıyla $\Omega$'nın her değeri bu çatıda bir $P^{-1} R(u, v) P \in \mathfrak{h}_p$ dönüşümüdür. Demek ki $\omega(\partial_\sigma) \in \mathfrak{h}_p$'dir. Üst kenarda $\sigma = 0$'dan taşıma, $Y' = -\omega(\partial_\sigma) Y$ ve $Y(0) = 1$ olan $Y(\sigma)$ matrisidir. Madde 2 ve @prop:lgp-subalgebra gereğince $H$ grubu vardır: $g \, \mathfrak{h}_p$ düzlemlerinin $1$'den geçen yaprağıdır (tam ispat [@lee2013] içindedir). Ters matris $(Y^{-1})' = Y^{-1} \omega(\partial_\sigma)$'yı sağlar, dolayısıyla hız vektörü bu düzlemlerdedir. Demek ki $Y^{-1}$, $H$ yaprağında kalır, $Y$ de öyle. $\sigma = 0$ ve $\sigma = 1$ kenarları $M$'de sabit eğrilerdir ve çatı onlar boyunca sabittir. Demek ki $P_c = Y(1) \in H$'dir.
4. Madde 3 parçalı pürüzsüz bir eğriyi de kapsar. Köşelerde duran bir parametre değişimi onu pürüzsüz yapar ve $P_c$ aynı kalır. Burada $\mathfrak{h}_p \subseteq \mathfrak{so}(2)$'dir ve $\mathfrak{so}(2)$'nin boyutu $1$'dir. $R = 0$ ise $\operatorname{Hol}_p$, $\{ 1 \}$'dir. Bir noktada $R \ne 0$ ise $\mathfrak{h}_p = \mathfrak{so}(2)$ ve $\operatorname{Hol}_p = \mathrm{SO}(2)$'dir.
:::

::: solution exr:lcc-weyl
1. @thm:lcc-levi-civita ispatında $X \langle Y, Z \rangle = \langle \nabla^\varphi_X Y, Z \rangle + \langle Y, \nabla^\varphi_X Z \rangle - 2\varphi(X) \langle Y, Z \rangle$ koyun. İspat, $X \langle Y, Z \rangle$'nin yerine $X \langle Y, Z \rangle + 2\varphi(X) \langle Y, Z \rangle$ ile işler. @exr:lcc-conformal alıştırmasındaki gibi sonuç şudur:
$$ \nabla^\varphi_X Y = \nabla_X Y + \varphi(X) Y + \varphi(Y) X - \langle X, Y \rangle \varphi^\sharp , $$
burada $\varphi^\sharp$, $\langle \varphi^\sharp, Z \rangle = \varphi(Z)$ olan alandır. Tersine, bu koneksiyon iki özelliği de taşır.
2. $c$ boyunca paralel $V$ ve $W$ için $\frac{d}{dt} \langle V, W \rangle = -2\varphi(c') \langle V, W \rangle$'dir. Demek ki bütün iç çarpımlar $e^{-2\int_c \varphi}$ ile çarpılır. Açılar aynı kalır, uzunluklar $e^{-\int_c \varphi}$ ile çarpılır. Tersine, $\nabla'$ için taşıma $g$'yi bir çarpanla çarpsın. $T^*M \otimes T^*M$'nin $g$ kesiti için @prop:lcc-from-transport gereğince her noktada bir $\mu(X)$ sayısıyla $\nabla'_X g = \mu(X) \, g$'dir. Bir ortonormal çatıda $\mu(X) = \frac{1}{n} \sum_i (\nabla'_X g)(e_i, e_i)$'dir, dolayısıyla $\mu$ pürüzsüz bir $1$-formdur. Madde 1'e göre $\varphi = -\frac{1}{2} \mu$ ile $\nabla' = \nabla^\varphi$'dir. Başka bir $\varphi$ olamaz, çünkü $\nabla^\varphi g$, $\varphi$'yi belirler.
3. $\nabla^\varphi_X(e^{2u} g) = (2Xu - 2\varphi(X)) \, e^{2u} g$'dir. Demek ki form $\varphi - du$'dur ve $d(\varphi - du) = d\varphi$'dir.
4. $d\varphi = 0$ ise her noktanın yakınında $\varphi = du$'dur. Madde 3'e göre $e^{2u} g$'ye ait olan form $0$'dır. Demek ki $\nabla^\varphi$, $e^{2u} g$ için metriktir ve burulmasızdır. Tersine, $\nabla^\varphi$, $e^{2u} g$'nin koneksiyonu ise orada $\varphi - du = 0$'dır.
:::

::: solution exr:lcc-ellipsoid
1. $300$ adımla iki sayı altı ondalık basamağa kadar uyuşur.

| $p$ | Açı | $p$ | Açı |
| --- | --- | --- | --- |
| 0.6 | 0.156850 | 1.6 | 0.907580 |
| 0.8 | 0.267248 | 1.8 | 0.801095 |
| 1.0 | 0.437101 | 2.0 | 0.590360 |
| 1.2 | 0.656210 | 2.2 | 0.380879 |
| 1.4 | 0.847387 | 2.4 | 0.229550 |

2. $p = 1.6$ için en büyüktür. Elipsoidin eğriliği en uzun eksenin uçlarında, $\varphi = \pi/2 = 1.571$ ve $\theta = 0$ ya da $\theta = \pi$'de en büyüktür. Orada $K = 2^2/(1.5^2 \cdot 1^2) = 1.778$'dir. İntegral için daha fazlası gerekir, çünkü $dA$ da değişir. Bu elipsoit üzerinde
$$ K \, dA = \frac{\sin\varphi}{3h^3} \, d\varphi \, d\theta , \qquad h^2 = \sin^2\varphi \Big( \frac{\cos^2\theta}{4} + \frac{\sin^2\theta}{2.25} \Big) + \cos^2\varphi . $$
Her $\theta$ için birinci çarpan $\varphi = \pi/2$ çevresinde simetriktir ve $\sin\varphi$ azaldığı, $h$ arttığı için iki yanda azalır. On disk yalnızca $\varphi$'deki bir kaydırmayla birbirinden ayrılır. Demek ki $p$'si $\pi/2$'ye en yakın olan diskin açısı en büyüktür ve bu, $p = 1.6$'dır.
:::

::: solution exr:lcc-lean
İki kuralı sırayla altı kez kullanın. Altı denklem $S(x, y, z) = -S(x, y, z)$ verir.

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  ext x y z
  have a := h₂ x y z
  have b := h₁ x z y
  have c := h₂ z x y
  have d := h₁ z y x
  have e := h₂ y z x
  have f := h₁ y x z
  simp only [LinearMap.zero_apply]
  linarith
```
:::
