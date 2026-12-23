---
title: Çözümler
source: content/G3-curves-and-surfaces/11-minimal-surfaces/solutions.md
source_hash: "552af31f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:msf-variation
1. Burada $\mathbf{x}^t(u, v) = (u, v, t)$ paralel bir düzlemdir. Her $\mathbf{x}^t$ için alan elemanı aynı ve $1$'dir, bu yüzden $A(t)$ sabittir ve $A'(0) = 0$ olur. Bu, $H = 0$ ile uyumludur.
2. $N = (\cos u, \sin u, 0)$ olan $(r\cos u, r\sin u, v)$ haritasında $E = r^2$, $F = 0$, $G = 1$, $e = -r$ ve $f = g = 0$ bulunur. Böylece $H = -r/(2r^2) = -1/(2r)$ olur. Bu durumda $A'(0) = \iint \sqrt{EG - F^2} \, du \, dv / r > 0$ olur, yani $t < 0$ alanı küçültür: silindir büzülür.
3. $h = x^2 - y^2$ için @eq:msf-minimal-equation denkleminin sol tarafı $2(1 + 4y^2) - 2(1 + 4x^2) = 8(y^2 - x^2)$ olur. Bu, orijinde $0$, $(1, 0)$ noktasında $-8$ eder, yani grafik minimal değildir.
:::

::: answer chk:msf-examples
1. Silindir, $\rho = 1$ profilinin dönel yüzeyidir ve $\rho\rho'' - 1 - \rho'^2 = -1 \ne 0$ olur. @lem:msf-revolution-mean gereğince $H = -\frac12$ bulunur.
2. $z = 0$ için yarıçap $a$ olduğundan $a = 2$ olur. $z = 1$ için $a\cosh(1/a) = 2$ gerekir. $2$'ye bölün: $a/2$ sayısı, $\pm\frac12$ yüksekliklerindeki $1$ yarıçaplı halkalardan geçen bir katenoidin parametresidir. @sec:msf-plateau kısmına göre $a/2 = 0.848338$ ya da $0.235095$ olur, yani $a \approx 1.6967$ ya da $a \approx 0.4702$.
3. Toplam $\log(\cos y/\cos x) + \log(\cos x/\cos y) = 0$ olur.
:::

::: answer chk:msf-isothermal
1. Harita, @eq:rsf-stereo-metric gereğince $E = G = \lambda^2 = 4/(1 + r^2)^2$ değerlerine sahiptir. Bir hesap $\Delta\mathbf{x} = -8\mathbf{x}/(1 + r^2)^2 = -2\lambda^2 \mathbf{x}$ verir. $\mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ normali, $H = 1$ olan iç normal $-\mathbf{x}$'tir. Böylece $2\lambda^2 H N = -2\lambda^2\mathbf{x}$ olur ve @eq:msf-laplace eşitliği de bunu söyler.
2. O zaman $p = q = 0$, $W = 1$, $F_1 = x$ ve $F_2 = y$ olur (sabitler farkıyla), yani $\boldsymbol{\psi}(x, y) = (2x, 2y)$ bulunur. Yeni harita $E = G = \frac14$ değerlerine sahiptir ve bu, $W^2/(2W + 2)$ ile uyumludur.
3. Birim küre üzerinde $\Delta\ell = 4\lambda^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 - 4\lambda^2 = 0$ olur, çünkü $\Delta\mathbf{x} \ne \mathbf{0}$ olur. Böylece $\ell$ sabittir ve bir çelişki yoktur.
:::

::: answer chk:msf-weierstrass
1. Burada $\phi = (1, i, 0)$ ve $\Phi = (z, iz, 0)$ olur, yani $\mathbf{x}(u, v) = (u, -v, 0)$ bulunur. Bu, $z = 0$ düzlemidir.
2. Eşlenik yüzey $(2i, 0)$ verisinden gelir; $\Phi = (iz, -z, 0)$ ve $\mathbf{x}^*(u, v) = (-v, -u, 0)$ olur. Bu, başka bir haritayla aynı düzlemdir.
3. Toplam $1^2 + i^2 + 0^2 = 0$ olur. Soru 1'deki $(u, -v, 0)$ haritası bu $\phi_k$ değerlerine sahiptir.
:::

::: answer chk:msf-gauss-map
1. $z = 0$ noktasında, $f = 1$, $g = z$ ile @eq:msf-curvature denklemi $K = -16$ verir.
2. $(v\cos u, v\sin u, cu)$ helikoidi, eksen etrafında $2\pi$ döndüren ve eksen boyunca $2\pi c$ kaydıran vida hareketiyle kendi üzerine dönüşür. Bu hareket normali değiştirmez, bu yüzden $(u, v)$ ve $(u + 2\pi, v)$ noktalarının normali aynıdır.
3. $4\pi R^2/(1 + R^2) = 2\pi$ gerekir, yani $R = 1$ olur.
:::

::: answer chk:msf-plateau
1. Çemberin içindeki düzlem bölgesi. İki çember tek bir kapalı eğri değildir ve onları birleştiren zarlar, yani katenoitler, disk tipinde değil, dairesel halka tipindedir.
2. $c = 0.6$ için geniş katenoidin $a = 0.745071$ değeri ve $6.99964$ alanı vardır. Bu alan, iki diskin $2\pi \approx 6.28319$ alanından büyüktür. Yani disklerin alanı daha küçüktür.
3. O zaman $p = q = 0$ ve $d^2 h_{xy} = 0$ olur, yani $A = C = 1$ ve @eq:msf-relax denklemi $\frac14(h_{i+1,j} + h_{i-1,j} + h_{i,j+1} + h_{i,j-1})$ verir.
:::

## Alıştırmalar

::: solution exr:msf-helicoid
1. $\mathbf{x}_u = (-v\sin u, v\cos u, c)$ ve $\mathbf{x}_v = (\cos u, \sin u, 0)$ olduğundan $E = v^2 + c^2$, $F = 0$ ve $G = 1$ bulunur.
2. Vektörel çarpım $\mathbf{x}_u \times \mathbf{x}_v = (-c\sin u, c\cos u, -v)$ olur ve uzunluğu $\sqrt{v^2 + c^2}$'dir. $\mathbf{x}_{uu} = (-v\cos u, -v\sin u, 0)$, $\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$ ve $\mathbf{x}_{vv} = \mathbf{0}$ ile $e = \langle \mathbf{x}_{uu}, N \rangle = 0$, $f = c/\sqrt{v^2 + c^2}$ ve $g = 0$ bulunur.
3. O zaman $H = (eG - 2fF + gE)/(2(EG - F^2)) = 0$ ve $K = (eg - f^2)/(EG - F^2) = -c^2/(v^2 + c^2)^2$ olur. $\lvert K \rvert$ değeri en büyük olarak $v = 0$ ekseninde alınır ve orada $1/c^2$'dir.
:::

::: solution exr:msf-catenoid-isothermal
1. Şunlar vardır:
   $$ \begin{gathered} \mathbf{x}_u = (-a\cosh(z/a)\sin u, a\cosh(z/a)\cos u, 0), \\ \mathbf{x}_z = (\sinh(z/a)\cos u, \sinh(z/a)\sin u, 1) . \end{gathered} $$
   Böylece $E = a^2\cosh^2(z/a)$, $F = 0$ ve $G = 1 + \sinh^2(z/a) = \cosh^2(z/a)$ bulunur. O zaman ancak ve ancak $a = 1$ ise $E = G$ olur.
2. $z = av$ ile harita $a(\cosh v\cos u, \cosh v\sin u, v)$ olur; bu, @exr:msf-catenoid-harmonic alıştırmasındaki $\mathbf{c}$ haritasının $a$ katıdır. Böylece $E = G = a^2\cosh^2 v$ ve $F = 0$ olur.
3. $\mathbf{x}(u, \zeta(v))$ haritası için $E = \rho(\zeta)^2$, $F = 0$ ve $G = (1 + \rho'(\zeta)^2)\zeta'^2$ olur. Harita, $\zeta' = \rho(\zeta)/\sqrt{1 + \rho'(\zeta)^2}$ olduğunda izotermaldir.
:::

::: solution exr:msf-scherk-graph
1. Kosinüs çift fonksiyondur, bu yüzden $h(-x, y) = h(x, -y) = h(x, y)$ olur ve $h(y, x) = \log(\cos x/\cos y) = -h(x, y)$ bulunur.
2. Köşegenler üzerinde $\lvert y \rvert = \lvert x \rvert$ olduğundan $\cos y = \cos x$ ve $h = 0$ olur. Grafik, $Q$ üzerinde $y = \pm x$, $z = 0$ doğrularını içerir. Orijinde $h_x = \tan 0 = 0$ ve $h_y = 0$ olduğundan teğet düzlem $z = 0$'dır.
3. $x = \pm\pi/2$ kenarlarının ortasında $\cos x \to 0$ ve $\cos y \to 1$ olur, yani $h \to +\infty$. $y = \pm\pi/2$ kenarlarının ortasında $h \to -\infty$ olur. Bir köşegen boyunca $h = 0$ olduğundan, bir köşede köşegen boyunca limit $0$'dır.
:::

::: solution exr:msf-catenoid-harmonic
1. $\cosh v\cos u$ için ikinci türevler $u$'ya göre $-\cosh v\cos u$, $v$'ye göre $\cosh v\cos u$ olur ve toplamları $0$'dır. Aynısı $\cosh v\sin u$ için de geçerlidir ve $v$ harmoniktir.
2. $\Delta\mathbf{x} = (-\cos u, -\sin u, 0)$ ve $\lambda = 1$ olur. $N = (\cos u, \sin u, 0)$ ile @lem:msf-revolution-mean gereğince $H = -\frac12$ olur ve $2\lambda^2 H N = -N = \Delta\mathbf{x}$ bulunur.
3. $\mathbf{x}$ minimalse üçüncü koordinatı $\zeta(v)$ harmoniktir, yani $\zeta'' = 0$ ve $\zeta = bv + b_0$ olur. $b = 0$ ise yüzey $z = b_0$ düzleminde yatar. $b \ne 0$ ise @exr:msf-catenoid-isothermal koşulu, profil boyunca $\rho/\sqrt{1 + \rho'^2} = \zeta' = b$ değerinin sabit olduğunu söyler. @exr:msf-catenoid-proof alıştırması gereğince profil bir zincir eğrisidir.
:::

::: solution exr:msf-catenoid-data
1. $\sin w = \sin u\cosh v + i\cos u\sinh v$ ve $\cos w = \cos u\cosh v - i\sin u\sinh v$ ile @sec:msf-weierstrass kısmındaki $\phi^{\mathbf c}$ formülü $(-\sin w, \cos w, -i)$ verir.
2. @eq:msf-weierstrass eşitliğinden $\phi_1 - i\phi_2 = \frac12 f(1 - g^2) + \frac12 f(1 + g^2) = f$ ve $\phi_3/f = g$ olur. Tersine, $\phi$, @eq:msf-isotropic koşulunu sağlasın ve $f = \phi_1 - i\phi_2$, $g = \phi_3/f$ alalım. O zaman $(\phi_1 - i\phi_2)(\phi_1 + i\phi_2) = \phi_1^2 + \phi_2^2 = -\phi_3^2$ olur, yani $\phi_1 + i\phi_2 = -fg^2$. Toplayıp çıkarmak $\phi_1 = \frac12 f(1 - g^2)$ ve $\phi_2 = \frac{i}{2} f(1 + g^2)$ verir.
3. Burada $f = -\sin w - i\cos w = -i(\cos w - i\sin w) = -ie^{-iw}$ ve $g = -i/f = e^{iw} = e^{-v}e^{iu}$ olur. O zaman @eq:msf-normal ifadesi $(2e^{-v}\cos u, 2e^{-v}\sin u, e^{-2v} - 1)/(1 + e^{-2v}) = (\cos u, \sin u, -\sinh v)/\cosh v$ olur. Bu vektörün uzunluğu $1$'dir ve $\mathbf{c}_u$ ile $\mathbf{c}_v = (\sinh v\cos u, \sinh v\sin u, 1)$ vektörlerine diktir.
4. $\lvert f \rvert = e^v$, $\lvert g \rvert = \lvert g' \rvert = e^{-v}$ olduğundan $4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) = 4e^{-2v}/(1 + e^{-2v})^2 = 1/\cosh^2 v$ ve $K = -1/\cosh^4 v$ olur. Toplam eğrilik $\int_0^{2\pi} \int_{-\infty}^{\infty} -\cosh^{-4} v \cdot \cosh^2 v \, dv \, du = -2\pi \big[ \tanh v \big]_{-\infty}^{\infty} = -4\pi$ bulunur.
:::

::: solution exr:msf-critical-distance
1. $\tau'(t) = (\cosh t - t\sinh t)/\cosh^2 t$ olur ve işareti $1 - t\tanh t$ ile aynıdır. $t\tanh t$ fonksiyonu $[0, \infty)$ üzerinde $0$'dan $\infty$'a artar, bu yüzden $t^*$'dan önce $\tau' > 0$, sonra $\tau' < 0$ olur. Ayrıca $\tau(0) = 0$ ve $t \to \infty$ iken $\tau(t) \to 0$ olur.
2. Halkalardan geçen bir $a\cosh(z/a)$ katenoidi için $a\cosh(c/a) = 1$, yani $\tau(c/a) = c$ olur. Madde 1 gereğince bu denklemin $0 < c < c^* = \tau(t^*)$ için iki $t$ çözümü, $c = c^*$ için bir çözümü ve $c > c^*$ için hiç çözümü yoktur.
3. $1/R$ ile ölçekleyin. Halkaların yarıçapı $1$, yarı uzaklık $\ell/(2R)$ olur, yani katenoit ancak $\ell/(2R) \le c^*$ ise vardır.
4. $a^*\cosh(c^*/a^*) = 1$ ve $c^*/a^* = t^*$ olduğundan $a^* = 1/\cosh t^* = c^*/t^* \approx 0.5524$ bulunur. Bu, $z = 0$ noktasındaki bel yarıçapıdır.
:::

::: solution exr:msf-graph-equation
1. $r = h_{xx}$, $s = h_{xy}$, $t = h_{yy}$ ile $W_x = (pr + qs)/W$ olur, yani $\partial_x(p/W) = (rW^2 - p^2 r - pqs)/W^3 = ((1 + q^2)r - pqs)/W^3$ bulunur. Aynı biçimde $\partial_y(q/W) = ((1 + p^2)t - pqs)/W^3$ olur. Toplamları $M/W^3$'tür.
2. İntegralin içinde türev alın: $J'(0) = \iint_D (p\psi_x + q\psi_y)/W \, dx \, dy$. $\psi$ sınır yakınında $0$ olduğundan, diverjans teoremi türevleri $p/W$ ve $q/W$'ye taşır ve istenen eşitliği verir.
3. $M = 0$ ise her $\psi$ için $J'(0) = 0$ olur. $M(x_0, y_0) \ne 0$ ise, $(x_0, y_0)$ yakınında küçük bir desteği olan ve $\psi(x_0, y_0) > 0$ olan bir $\psi \ge 0$ alın. O zaman $J'(0) \ne 0$ olur. Alıştırma normal varyasyonları değil, $(x, y, h + s\psi)$ düşey varyasyonlarını kullanır.
:::

::: solution exr:msf-catenoid-proof
1. $w = \sqrt{1 + \rho'^2}$ ile $(\rho/w)' = \rho'/w - \rho\rho'\rho''/w^3 = \rho'(w^2 - \rho\rho'')/w^3 = 0$ olur.
2. Sabit $a = \rho/w > 0$'dır. O zaman $\rho^2 = a^2(1 + \rho'^2)$ olur, yani $\rho'^2 = (\rho^2 - a^2)/a^2$ bulunur.
3. Denklem $\rho'' = (1 + \rho'^2)/\rho > 0$ verir, bu yüzden $\rho'$ kesin artandır ve en çok bir $z_0$ noktasında $0$ olur. Madde 2 gereğince $\rho = a$ eşitliği ancak ve ancak $\rho' = 0$ ise sağlanır. $\rho' > 0$ olan bir aralıkta $dz = a \, d\rho/\sqrt{\rho^2 - a^2}$ olur, yani $z - b = a\operatorname{arcosh}(\rho/a)$ ve $\rho = a\cosh((z - b)/a)$ bulunur. $\rho' < 0$ olan yerde aynı hesap $z < b'$ için $\rho = a\cosh((z - b')/a)$ verir. $z_0$ varsa iki formül de $z_0$ noktasında $\rho = a$ verir, yani $b = b' = z_0$ olur.
4. $r = a\cosh(z/a)$ katenoidi üzerinde eğrilik $K = -1/(a^2\cosh^4(z/a)) = -a^2/r^4$ olur. Düzlem parçasının katenoit parçasıyla buluştuğu bir noktanın yakınında $r$ sınırlı kalır, bu yüzden katenoit tarafında $K \le -\delta < 0$ olur, düzlem tarafında ise $K = 0$ olur. Bu, $K$'nin sürekliliğiyle çelişir.
:::

::: solution exr:msf-no-compact-proof
1. $\lVert \mathbf{p} \rVert^2$ fonksiyonunun $S$ üzerinde $\mathbf{p}_0$ noktasında bir maksimumu vardır, bu yüzden $2\langle \mathbf{p}_0, \cdot \rangle$ diferansiyeli $T_{\mathbf{p}_0}S$ üzerinde $0$'dır.
2. $\lVert \alpha(s) \rVert^2$ fonksiyonunun $s = 0$ noktasında bir maksimumu vardır, bu yüzden ikinci türevi $2\lVert \alpha'(0) \rVert^2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle = 2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle$ en çok $0$'dır.
3. $\alpha'(0)$ doğrultusundaki normal eğrilik $\langle \alpha''(0), N \rangle = -\langle \alpha''(0), \mathbf{p}_0 \rangle/R \ge 1/R$ olur. Böylece $k_1, k_2 \ge 1/R$ ve $K = k_1 k_2 \ge 1/R^2$ bulunur.
4. Minimal bir yüzeyde @prop:msf-nonpositive gereğince $K \le 0$ olur, bu yüzden $S$ minimal değildir.
:::

::: solution exr:msf-gauss-map-proof
1. $g' = \alpha + i\beta$ yazın. @eq:msf-polynomial gereğince $(\operatorname{Re} g, \operatorname{Im} g)$ dönüşümünün kısmi türev matrisi $\begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix}$ olur ve bu, $\lvert g' \rvert$ çarpı bir dönmedir.
2. @eq:rsf-stereo-metric gereğince $\boldsymbol{\sigma}$ uzunlukları $2/(1 + \lvert w \rvert^2)$ ile çarpar ve açıları korur. $N \circ \mathbf{x} = \boldsymbol{\sigma} \circ g$ bileşkesi uzunlukları $\nu = 2\lvert g' \rvert/(1 + \lvert g \rvert^2)$ ile çarpar. $\mathbf{x}$ haritasında $E = G = \lambda^2$ ve $F = 0$ olduğundan, harita uzunlukları $\lambda$ ile çarpar.
3. $\mathbf{a} = a_1\mathbf{x}_u + a_2\mathbf{x}_v$ için $dN(\mathbf{a}) = a_1(N \circ \mathbf{x})_u + a_2(N \circ \mathbf{x})_v$ olur. Böylece $\langle dN(\mathbf{a}), dN(\mathbf{b}) \rangle = \nu^2 (a_1 b_1 + a_2 b_2) = (\nu/\lambda)^2 \langle \mathbf{a}, \mathbf{b} \rangle$ bulunur. İç çarpımları $\mu^2$ ile çarpan doğrusal bir dönüşümün determinantı $\pm\mu^2$'dir. Gauss eğriliği $\det dN$'dir ve Madde 4, işaretin $-$ olduğunu gösterir; yani $K = -(\nu/\lambda)^2$ olur. Bu, @eq:msf-gauss-conformal ve @eq:msf-curvature eşitliklerini verir.
4. Bir hesap $\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v = -\frac{4}{(1 + r^2)^2} \boldsymbol{\sigma}$ verir. $g$ dönüşümü düzlemin yönlendirmesini korur, çünkü determinantı $\alpha^2 + \beta^2 > 0$'dır. Böylece $(N \circ \mathbf{x})_u \times (N \circ \mathbf{x})_v$ vektörü $\boldsymbol{\sigma}(g) = N$'nin negatif bir katıdır, oysa $\mathbf{x}_u \times \mathbf{x}_v = \lambda^2 N$ olur.
:::

::: solution exr:msf-associate-isometry
1. $\partial_u \phi = \mathbf{x}_{uu} - i\mathbf{x}_{uv}$ olduğundan $\langle \partial_u \phi, N \rangle = e - if$ olur. @thm:msf-harmonic gereğince $\mathbf{x}_{uu} + \mathbf{x}_{vv} = \mathbf{0}$ olduğundan $g = \langle \mathbf{x}_{vv}, N \rangle = -e$ bulunur.
2. $\mathbf{x}_t$ haritası için $\phi_t = e^{it}\phi$ olur ve @prop:msf-associate-family gereğince normal aynı $N$'dir. Böylece $e_t - if_t = \langle \partial_u \phi_t, N \rangle = e^{it}(e - if)$ olur. $t = \pi/2$ için bu $i(e - if) = f + ie$ olur, yani $e_{\pi/2} = f$ ve $f_{\pi/2} = -e$ bulunur.
3. $E = G$ olduğundan, $\mathbf{x}_u$ ile $\theta$ açısı yapan doğrultunun normal eğriliği $(e\cos 2\theta + f\sin 2\theta)/\lambda^2$ olur. Bu, $-e\sin 2\theta + f\cos 2\theta = 0$ olan yerde ekstremdir. Eşlenik yüzey için normal eğrilik $(f\cos 2\theta - e\sin 2\theta)/\lambda^2$ olur ve aynı $\theta$ için $0$'dır. Yani $\mathbf{x}$'in asli doğrultuları, eşlenik yüzeyin asimptotik doğrultularıdır. Eşlenik yüzeyin eşleniği $-\mathbf{x}$'tir ve bu, karşıtını verir.
4. $u = \text{sabit}$ meridyenleri ve $v = \text{sabit}$ paralelleri katenoidin eğrilik çizgileridir. $\mathbf{h}$ helikoidi üzerinde $u = \text{sabit}$ eğrileri ana doğrular, $v = \text{sabit}$ eğrileri helislerdir. $\mathbf{h}$ için $e = g = 0$ olduğundan ikisi de asimptotik eğrilerdir.
:::

::: solution exr:msf-lagrange-source
1. $P\,dx + Q\,dy$ formu, $\partial_y P = \partial_x Q$ olduğunda kapalıdır. $P = q/W$ ve $Q = -p/W$ için bu, diverjans biçimi olan $\partial_y(q/W) = -\partial_x(p/W)$ olur. Lagrange kritik koşulu varyasyon yöntemiyle bulur ve bu türden bir ifadenin tam diferansiyel olması koşulu olarak ifade eder.
2. $r^2 = x^2 + y^2$ ile $h_x = -y/r^2$, $h_y = x/r^2$, $h_{xx} = 2xy/r^4$, $h_{yy} = -2xy/r^4$ ve $h_{xy} = (y^2 - x^2)/r^4$ olur. @eq:msf-minimal-equation denkleminin sol tarafı $\frac{2xy}{r^4}\big( (1 + \frac{x^2}{r^4}) - (1 + \frac{y^2}{r^4}) \big) + \frac{2xy}{r^4} \cdot \frac{y^2 - x^2}{r^4} = 0$ olur. Grafik, $(v\cos u, v\sin u, u)$ helikoidinin $v > 0$ ve $\lvert u \rvert < \pi/2$ olan yarısıdır.
3. Sürekli bir genişletme, $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerinde kutup açısının sürekli bir seçimi olurdu ve böyle bir seçim yoktur: açı, orijin etrafındaki bir çember boyunca $2\pi$ kadar artar. Helikoit bütün düzlem üzerinde bir grafik değildir, bu yüzden @thm:msf-bernstein ile çelişmez.
:::

::: solution exr:msf-meusnier-source
1. $\rho = a\cosh(z/a)$ için profilin eğriliği $\lvert \rho'' \rvert/(1 + \rho'^2)^{3/2} = 1/(a\cosh^2(z/a))$ olur, yani eğrilik yarıçapı $a\cosh^2(z/a)$'dır. Normal doğru eksenle $\rho\sqrt{1 + \rho'^2} = a\cosh^2(z/a)$ uzunluğundan sonra kesişir.
2. Paralel, $\rho$ yarıçaplı bir çemberdir ve düzlemi, yüzeyin normaliyle kosinüsü $1/\sqrt{1 + \rho'^2}$ olan bir açı yapar. Meusnier teoremi gereğince bu doğrultudaki normal eğrilik mutlak değerce $1/(\rho\sqrt{1 + \rho'^2})$'dir ve bu, Madde 1'deki uzunluğun tersidir. Profil eksenden uzağa, paralel ise eksene doğru bükülür, bu yüzden iki asli eğrilik zıt işaretli ve mutlak değerce eşittir.
3. $h = F(r)$ için $\nabla h = F'(r) \, (x, y)/r$ ve $\operatorname{div}(\nabla h/W) = \frac1r \big( rF'/\sqrt{1 + F'^2} \big)'$ olur. @exr:msf-graph-equation alıştırması gereğince grafik, ancak ve ancak $rF'/\sqrt{1 + F'^2} = a$ sabit olduğunda minimaldir. O zaman $F'^2(r^2 - a^2) = a^2$ olur, yani $F' = a/\sqrt{r^2 - a^2}$ ve (bir sabit farkıyla) $F = a\operatorname{arcosh}(r/a)$ bulunur. Bu, $r = a\cosh(z/a)$ katenoidinin üst yarısıdır.
:::

::: solution exr:msf-douglas-source
1. $\sqrt{EG - F^2} \le \sqrt{EG} \le \frac12(E + G)$ olur; birinci adımda eşitlik ancak ve ancak $F = 0$ ise, ikincisinde ancak ve ancak $E = G$ ise geçerlidir. İntegral alın.
2. $m$ dönüşümü $\mu$ çarpanıyla konformsa, $\mathbf{x} \circ m$ için $E + G$, $\mathbf{x}$'in $m$ noktasındaki $E + G$ değerinin $\mu^2$ katıdır ve $\mu^2$, $m$'nin Jacobi determinantıdır. Değişken değiştirme $D(\mathbf{x} \circ m) = D(\mathbf{x})$ verir. Alan, aynı değişken değiştirmeyle bütün difeomorfizmalar altında değişmezdir.
3. Diskin konform difeomorfizmaları, üç gerçek parametreli ve kompakt olmayan bir grup oluşturur. Bir $\mathbf{x} \circ m_k$ dizisi aynı enerjiye sahip olup diskin içinde sabit bir dönüşüme çökebilir. Üç noktanın görüntülerini sabitlemek bu serbestliği ortadan kaldırır. $\mathbf{x}_0$, $D$'yi minimize ediyorsa ve $\mathbf{y}$ herhangi bir rakipse, $\mathbf{y}$'yi izotermal olacak biçimde yeniden parametrize edin. O zaman $A(\mathbf{x}_0) \le D(\mathbf{x}_0) \le D(\mathbf{y}) = A(\mathbf{y})$ olur. Bunu $\mathbf{x}_0$'ın kendisinin izotermal bir yeniden parametrizasyonuna uygulamak $D(\mathbf{x}_0) = A(\mathbf{x}_0)$ verir, yani Madde 1 gereğince $\mathbf{x}_0$ izotermaldir.
:::

::: solution exr:msf-costa-source
1. Düzlemin $\gamma = 0$ değeri ve $I = 1$ olan bir ucu vardır; formül $2\pi(2 - 2) = 0$ verir. Katenoidin $I = 1$ olan iki ucu vardır ve formül, @exr:msf-catenoid-data alıştırmasındaki gibi $2\pi(2 - 4) = -4\pi$ verir. Enneper yüzeyinin $I = 3$ olan bir ucu vardır ve formül, @prop:msf-enneper-total önermesindeki gibi $2\pi(2 - 4) = -4\pi$ verir.
2. Bütün $I_j = 1$ ise formül $2\pi(2 - 2\gamma - 2r) = -4\pi(\gamma + r - 1)$ verir. @sec:msf-gauss-map kısmındaki Osserman teoremi gereğince toplam eğrilik, Gauss dönüşümünün $m$ derecesi için $-4\pi m$'dir, yani $m = \gamma + r - 1$ olur.
3. Costa yüzeyinin $\gamma = 1$ ve $r = 3$ değerleri vardır, yani toplam eğriliği $-12\pi$'dir ve Gauss dönüşümünün derecesi $3$'tür.
:::

::: solution exr:msf-relax-compute
1. Sınırda iki fonksiyon aynıdır. $x^2 - y^2$ için @eq:msf-minimal-equation denkleminin sol tarafı $8(y^2 - x^2)$ olur ve bu, köşegenler dışında $0$ değildir.
2. Program $n = 16$, $32$ ve $64$ için sırasıyla $734$, $2209$ ve $4799$ tarama ister. En büyük fark dört basamağa kadar $0.1424$, $0.1432$ ve $0.1433$'tür ve $(\pm 0.78, 0)$ ile $(0, \pm 0.78)$ noktalarına en yakın ızgara noktalarında alınır. $(\pm 0.78, 0)$ yakınında zar $x^2 - y^2$'den daha aşağıdadır; $n = 64$ için değeri $0.610$'a karşılık $0.467$'dir.
3. Çerçeve $(x, y) \mapsto (-x, y)$ ve $(x, y) \mapsto (x, -y)$ dönüşümleri altında değişmez ve $(x, y) \mapsto (y, x)$ altında işaret değiştirir. Denklem bu dönüşümler ve $h \mapsto -h$ altında değişmez. Böylece $-h(y, x)$ aynı problemi çözer. Problemin yalnızca bir çözümü vardır; bunu burada ispatlamıyoruz. Bu yüzden $h(y, x) = -h(x, y)$ olur ve $h(0, 0) = 0$ bulunur. Program $\lvert h(0, 0) \rvert < 10^{-5}$ verir.
4. Farklar $n = 16$'dan $32$'ye $8 \cdot 10^{-4}$, $32$'den $64$'e $10^{-4}$ kadar değişir. Yaklaşık $0.143$ değerine yakınsarlar ve değişimler, @sec:msf-plateau kısmındaki Scherk yüzeyinde olduğu gibi en az $d^2$ kadar hızlı azalır.
:::

::: solution exr:msf-lean
Birinci kısım, `field_simp` $a$'yı sadeleştirdikten sonra $\cosh^2 = 1 + \sinh^2$ eşitliğine indirgenir. İkinci kısım, $t \mapsto t/a$ ve $\cosh$ için zincir kuralıdır.

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  refine ⟨?_, ?_⟩
  · have h := Real.cosh_sq_sub_sinh_sq (z / a)
    rw [show a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = Real.cosh (z / a) ^ 2 by field_simp]
    linarith
  · have h1 : HasDerivAt (fun t : ℝ => t / a) (1 / a) z := (hasDerivAt_id z).div_const a
    have h2 := h1.cosh.const_mul a
    rw [h2.deriv]
    field_simp
```

İspat, `Mathlib.Analysis.SpecialFunctions.Trigonometric.DerivHyp` import'unu kullanır. @thm:msf-harmonic teoreminin bir ifadesi için $\mathbb{R}^3$ içinde parametrize bir yüzey, onun birim normali ve ortalama eğriliği ile $E = G$, $F = 0$ koşulu gerekir. Mathlib'de bir iç çarpım uzayı üzerindeki fonksiyonlar için `InnerProductSpace.HarmonicOnNhd` vardır ve bu, harmonik koordinatları kapsar, ama bir yüzeyin ortalama eğriliği yoktur.
:::
