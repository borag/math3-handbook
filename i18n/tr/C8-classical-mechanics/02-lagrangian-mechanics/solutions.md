---
title: "Çözümler"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/solutions.md
source_hash: "ad54c981"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lagm-opening
1. $6$ koordinat ve bir denklem vardır, dolayısıyla boyut $5$'tir. Birinci noktanın konumunu ve birinci noktadan ikinciye giden birim vektörü alın. Bu, $Q = \mathbb{R}^3 \times S^2$ olduğunu gösterir.
2. $(2x, -2y)$ gradyanı yalnızca $(0, 0)$'da $\mathbf{0}$'dır. Bu nokta $g = 0$ üzerindedir, dolayısıyla $0$ bir regüler değer değildir ve cevap hayırdır. $g = 1$ üzerinde değildir, dolayısıyla $1$ bir regüler değerdir ve cevap evettir.
3. $\partial\mathbf{X}/\partial\theta = \ell(\cos\theta\cos\varphi, \cos\theta\sin\varphi, \sin\theta)$ ve $\partial\mathbf{X}/\partial\varphi = \ell(-\sin\theta\sin\varphi, \sin\theta\cos\varphi, 0)$'dır. $\mathbf{X}$ ile iç çarpımları $\ell^2(\cos\theta\sin\theta - \sin\theta\cos\theta) = 0$ ve $0$'dır. $\lvert\mathbf{x}\rvert^2$'nin gradyanı $2\mathbf{X}$'tir, dolayısıyla @eq:lagm-tangent gereğince her iki vektör de küreye teğettir.
:::

::: answer chk:lagm-dalembert
1. İvme düzleme teğettir, dolayısıyla $\mathbf{R}$, yer çekiminin normal bileşenini götürür. Büyüklüğü $mg\cos\alpha$'dır.
2. @eq:lagm-multiplier-system içinde $\nabla g_1 = 2\mathbf{x}$ ve $D^2g_1 = 2I$'dır, dolayısıyla $(4\ell^2/m)\lambda = -2v^2$ ve $\lambda = -mv^2/(2\ell^2)$'dir. O zaman $\mathbf{R} = 2\lambda\mathbf{x} = -(mv^2/\ell^2)\mathbf{x}$'tir. Merkeze doğru yönelir ve büyüklüğü $mv^2/\ell$'dir.
3. Düzlemdeki, eğime dik yatay vektör. Blok o yönde gitmese de gidebilirdi.
:::

::: answer chk:lagm-equations
1. $L = \frac12 m(r'^2 + r^2\theta'^2) - U(r)$. Denklemler $mr'' = mr\theta'^2 - U'(r)$ ve $(mr^2\theta')' = 0$'dır. İkincisi açısal momentumun korunumudur.
2. $\partial L/\partial v^2 = \theta_2' + \theta_1'\cos\Delta$'dır ve türevi $\theta_2'' + \theta_1''\cos\Delta - \theta_1'(\theta_1' - \theta_2')\sin\Delta$'dır. Ayrıca $\partial L/\partial\theta_2 = \theta_1'\theta_2'\sin\Delta - \sin\theta_2$'dir. $\theta_1'\theta_2'\sin\Delta$ çarpımları birbirini götürür ve geriye $\theta_2'' + \cos\Delta\,\theta_1'' = \sin\Delta\,\theta_1'^2 - \sin\theta_2$ kalır.
3. $m\ell^2\sin^2\theta\,\varphi'$ sabiti $0$'dır, dolayısıyla $\sin\theta \ne 0$ olduğu sürece $\varphi' = 0$'dır. Top, düzlem sarkacı gibi, düşey bir düzlemde salınır.
:::

::: answer chk:lagm-tq
1. $T = \theta_1'^2 + \frac12\theta_2'^2 + \theta_1'\theta_2'\cos\Delta$ ile $T = \frac12\sum g_{ij}v^iv^j$'dir. Demek ki $g_{11} = 2$, $g_{12} = g_{21} = \cos\Delta$ ve $g_{22} = 1$'dir. Bu, @eq:lagm-double-matrix matrisidir.
2. $W = 3v^2$, tam $v \ne 0$ olan yerde tersinirdir. Lagrange denklemi $\frac{d}{dt}v^3 = 0$'dır. Demek ki $q'^3$ sabittir, $q'$ sabittir ve hareketler düzgün hareketlerdir.
3. $x' = e^ss'$, $L = \frac12me^{2s}s'^2$ verir. Denklem $(e^{2s}s')' = e^{2s}s'^2$, yani $s'' + s'^2 = 0$'dır. Öte yandan $x'' = e^s(s'' + s'^2)$'dir, dolayısıyla $x'' = 0$ aynısını söyler.
:::

::: answer chk:lagm-energy
1. $E = v(v + a(q)) - L = \frac12v^2 + U(q)$. Doğrusal terim ortaya çıkmaz.
2. $\ell''$'lü terim $0$ olduğundan $\partial L/\partial t = m\ell\ell'v^2 + mg\ell'\cos q = m\ell'(\ell v^2 + g\cos q)$'dur. @eq:lagm-energy-rate gereğince $E$, $\ell'(\ell v^2 + g\cos q) < 0$ olduğunda büyür. Parantezin $m$ katı gerilmedir. Demek ki el, ipliği gergin olan bir sarkacı kısalttığında $E$ büyür.
3. $E = v^2/\sqrt{1 + v^2} - \sqrt{1 + v^2} = -1/\sqrt{1 + v^2}$. $L$ fonksiyonu $t$'ye bağlı değildir, dolayısıyla $E$ sabittir ve $\lvert q'\rvert$ sabittir. Mutlak değeri sabit olan sürekli bir fonksiyon sabittir.
:::

::: answer chk:lagm-rotating
1. Nokta $\mathbf{y}(t) = A(t)^{-1}\mathbf{x}_0$'dır. Eksenin etrafında bir çember üzerinde $-\Omega$ açısal hızıyla hareket eder, dolayısıyla $\mathbf{y}' = -\boldsymbol{\Omega} \times \mathbf{y}$ ve $\mathbf{y}'' = \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$'dir. @eq:lagm-frame-equation denkleminin sağ tarafı, $2\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$'nin $m$ katıdır; bu aynı vektördür. Coriolis kuvveti merkezkaç kuvvetinin iki katıdır ve eksene doğru yönelir.
2. Doğuya, yani sağ yana. $y_2' > 0$ ile, @eq:lagm-foucault denklemlerinin birincisinde $2\Omega\sin\beta\,y_2' > 0$ terimi vardır.
3. Düzlem $\Omega\sin\beta$ büyüklüğünde bir açısal hızla döner, dolayısıyla $24/\sin\beta = 48$ saat ve $\sin\beta = \frac12$'dir. Enlem, kuzey ya da güney, $30$ derecedir.
:::

::: answer chk:lagm-magnetic
1. Yol bir helistir. Düzlemde hız $3$ ve $c = 2$'dir, dolayısıyla yarıçap $\frac32$'dir. Yük, yukarıdan bakıldığında saat yönünde döner ve bir tur $\pi$ sürer. $z$ boyunca $1$ hızıyla hareket eder, dolayısıyla her turda $\pi$ kadar yükselir.
2. $\operatorname{curl}\mathbf{A}_1 = (0, 0, -\partial(-By)/\partial y) = (0, 0, B)$. Fark $\mathbf{A}_1 - \mathbf{A} = (-By/2, -Bx/2, 0)$'dır, dolayısıyla $\chi = -Bxy/2$'dir.
3. $\xi = x - ut$ koordinatında düzlemdeki hareket bir çemberdir ve yarıçapı $0$ olmalıdır. Demek ki $\xi' = 0$ ve $y' = 0$'dır: düzlemdeki hız vektörü $(E_0/B, 0)$'dır. $z$ boyunca herhangi bir hız eklenebilir.
:::

::: answer chk:lagm-numerics
1. $2a_1 + ca_2 = (2r_1 - 2cr_2 + 2cr_2 - c^2r_1)/D = r_1$ ve $ca_1 + a_2 = (cr_1 - c^2r_2 + 2r_2 - cr_1)/D = r_2$. Bunlar @eq:lagm-double-equations denklemleridir.
2. $P_k = v_k = (q_{k+1} - q_k)/h$ ve $G_k = 0$'dır. Demek ki $r_1 = (v_1 - v_0)/h = (q_2 - 2q_1 + q_0)/h^2$'dir; bu, noktaların ikinci farkıdır.
3. Uzaklık $20.5$ sürede 10'un $6$ kuvveti kadar büyür. $10^{-16}$'dan $10^{-2}$'ye 10'un $14$ kuvveti vardır, dolayısıyla süre $20.5 \cdot 14/6 \approx 48$'dir.
:::

## Alıştırmalar

::: solution exr:lagm-cart
Top $(x + \ell\sin q, -\ell\cos q)$'dadır ve hız vektörü $(x' + \ell q'\cos q, \ell q'\sin q)$'dur. Demek ki
$$ L = \tfrac12(m_0 + m)x'^2 + m\ell x'q'\cos q + \tfrac12m\ell^2q'^2 + mg\ell\cos q . $$
$x$ için Lagrange denklemi $\frac{d}{dt}\bigl( (m_0 + m)x' + m\ell q'\cos q \bigr) = 0$'dır. $q$ için $\pm m\ell x'q'\sin q$ terimleri birbirini götürür ve $m\ell$'ye böldükten sonra $\ell q'' + x''\cos q + g\sin q = 0$ elde ederiz. Sabit, araba ile topun yatay momentumu olan $(m_0 + m)x' + m\ell q'\cos q$'dur. $T + U$ enerjisi de @thm:lagm-energy gereğince sabittir.
:::

::: solution exr:lagm-torus
$\theta \mapsto \mathbf{u}(\theta) = (\sin\theta, -\cos\theta)$ ile $S^1$'i birim çemberle özdeşleştirin. Dönüşüm $(\mathbf{u}_1, \mathbf{u}_2) \mapsto (\ell\mathbf{u}_1, \ell\mathbf{u}_1 + \ell\mathbf{u}_2)$'dir. $\lvert\mathbf{x}_1\rvert = \ell$ ve $\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert = \ell$ olduğundan görüntüsü $Q$'nun içindedir. $(\mathbf{x}_1, \mathbf{x}_2) \mapsto (\mathbf{x}_1/\ell, (\mathbf{x}_2 - \mathbf{x}_1)/\ell)$ dönüşümü $Q$'yu $S^1 \times S^1$'in içine götürür ve iki dönüşüm birbirinin tersidir.

İki dönüşüm de $\mathbb{R}^4$'ün doğrusal dönüşümlerinin kısıtlamalarıdır. $S^1 \times S^1$ ve $Q$ kümeleri $\mathbb{R}^4$'ün gömülü altmanifoldlarıdır, dolayısıyla her iki kısıtlama da pürüzsüzdür.
:::

::: solution exr:lagm-parabola
Hız vektörü $(x', 2kxx')$'dür, dolayısıyla $L = \frac12m(1 + 4k^2x^2)x'^2 - mgkx^2$'dir. Lagrange denklemi
$$ m(1 + 4k^2x^2)x'' + 8mk^2xx'^2 = 4mk^2xx'^2 - 2mgkx , $$
yani $(1 + 4k^2x^2)x'' + 4k^2xx'^2 + 2gkx = 0$'dır.
:::

::: solution exr:lagm-count
1. Boyut $3$'tür: çubuğun merkezinin $(x, y)$ konumu ve çubuğun $x$ ekseniyle yaptığı $\theta$ açısı.

2. Boyut $1$'dir: boncuğun telin sabit bir noktasına olan işaretli $r$ uzaklığı. Telin açısı $t$'nin verilen bir fonksiyonudur, dolayısıyla bir koordinat değildir ve kısıt hareket eder.

3. $9$ koordinat ve $3$ denklem vardır, dolayısıyla üç nokta bir doğru üzerinde olmadığında boyut $6$'dır. O zaman noktalar bir katı cisim oluşturur ve $Q = \mathbb{R}^3 \times SO(3)$'tür. Koordinatlar, kütle merkezinin konumu ve dönmenin üç koordinatıdır. Dönme için üçgenin normalinin iki açısını ve üçgenin kendi düzleminde döndürüldüğü açıyı alabiliriz.
:::

::: solution exr:lagm-spherical
@eq:lagm-spherical denklemlerine $\varphi' = \kappa/\sin^2\theta$ koyun. O zaman
$$ \theta'' = \frac{\kappa^2\cos\theta}{\sin^3\theta} - \frac{g}{\ell}\sin\theta = -V'(\theta) , $$
çünkü $\frac{\kappa^2}{2\sin^2\theta}$'nın türevi $-\kappa^2\cos\theta/\sin^3\theta$'dır. $\sin\theta$'ya bölebiliriz, çünkü $\kappa \ne 0$, hareket boyunca $\sin\theta \ne 0$ olmasını sağlar.

Sabit $\theta = \theta_0$ için @eq:lagm-spherical denklemlerinin birincisi $\cos\theta_0\,\varphi'^2 = g/\ell$ verir. Demek ki $\varphi' = \pm\sqrt{g/(\ell\cos\theta_0)}$'dır ve bu, $\cos\theta_0 > 0$, yani $\theta_0 < \pi/2$ gerektirir. Nedeni, çubuğun kendi doğrultusunda çekmesidir. Bu kuvvetin düşey bileşeni ağırlığı taşımalıdır, dolayısıyla top sabit noktanın altında asılı olmalıdır.
:::

::: solution exr:lagm-atwood
$y_1, y_2$, kütlelerin makaranın altındaki derinlikleri olsun; $y_1 + y_2 = \ell$'dir. $q = y_1$ alın. O zaman
$$ L = \tfrac12(m_1 + m_2)q'^2 + m_1gq + m_2g(\ell - q) , \qquad q'' = \frac{m_1 - m_2}{m_1 + m_2}\,g . $$
Gerilme için $\nabla g_1 = (1, 1)$ ve $D^2g_1 = 0$ ile $g_1(y_1, y_2) = y_1 + y_2$ olsun. Bilinen kuvvet $(m_1g, m_2g)$'dir. @eq:lagm-multiplier-system sistemi $\bigl( \frac1{m_1} + \frac1{m_2} \bigr)\lambda = -2g$'dir, dolayısıyla
$$ \lambda = -\frac{2m_1m_2g}{m_1 + m_2} . $$
Her kütle üzerindeki kuvvet derinlik yönünde $\lambda$'dır, dolayısıyla yukarı yönelir. Gerilme $2m_1m_2g/(m_1 + m_2)$'dir. Eşit kütleler için $m_1g$'dir.
:::

::: solution exr:lagm-gauge
$\Lambda(q, v, t) = \partial f/\partial t + \sum_j(\partial f/\partial q^j)v^j$ eklenen terim olsun. O zaman $\partial\Lambda/\partial v^i = \partial f/\partial q^i$'dir ve bir eğri boyunca
$$ \frac{d}{dt}\frac{\partial\Lambda}{\partial v^i} = \frac{\partial^2f}{\partial t\,\partial q^i} + \sum_j\frac{\partial^2f}{\partial q^j\,\partial q^i}(q^j)' . $$
Öte yandan
$$ \frac{\partial\Lambda}{\partial q^i} = \frac{\partial^2f}{\partial q^i\,\partial t} + \sum_j\frac{\partial^2f}{\partial q^i\,\partial q^j}(q^j)' . $$
Pürüzsüz bir fonksiyonun karışık kısmi türevleri sıraya bağlı değildir, dolayısıyla ikisi her eğri için eşittir. Lagrange denklemleri $L$'ye göre doğrusaldır, dolayısıyla $\tilde{L} = L + \Lambda$'nın denklemleri $L$'ninkilerdir.
:::

::: solution exr:lagm-hoop
@eq:lagm-hoop-potential gereğince
$$ V'(q) = \sin q\Bigl( \frac{g}{R} - \Omega^2\cos q \Bigr) , \qquad V''(q) = \frac{g}{R}\cos q - \Omega^2\cos 2q . $$
*Denge noktaları.* $\sin q = 0$ ya da $\cos q = g/(R\Omega^2)$ olduğunda $V'(q) = 0$'dır. Birincisi $0$ ve $\pi$'yi verir. İkincisinin $0$'dan başka çözümleri ancak ve ancak $\Omega^2 > g/R$ ise vardır ve o zaman bunlar $\pm q_*$'dır.

*Kararsız olanlar.* Her zaman $V''(\pi) = -g/R - \Omega^2 < 0$'dır; $\Omega^2 > g/R$ olduğunda da $V''(0) = g/R - \Omega^2 < 0$'dır. @thm:phpl-energy teoreminin 3. maddesi gereğince bu denge noktaları eyerdir. Bir eyerin pozitif bir özdeğeri vardır, dolayısıyla çözümler ondan uzaklaşır ve eyer kararsızdır.

*Kararlı olanlar.* $p$, $V$'nin kesin bir yerel minimumunun bulunduğu bir denge noktası olsun. O zaman $\frac12v^2 + V(q) - V(p)$, $(p, 0)$'da $0$'dır, ona yakın bütün öteki noktalarda pozitiftir ve her çözüm boyunca sabittir. Demek ki bir Lyapunov fonksiyonudur ve @thm:lyap-stability gereğince $(p, 0)$ kararlıdır. Geriye kesin minimumları bulmak kalır.

$\pm q_*$'da, $C = \cos q_* = g/(R\Omega^2)$ ile
$$ V''(q_*) = \Omega^2C^2 - \Omega^2(2C^2 - 1) = \Omega^2(1 - C^2) = \Omega^2\sin^2q_* > 0 . $$
Demek ki $V$'nin orada kesin bir minimumu vardır ve $q_*$'daki doğrusal denklemin frekansı $\sqrt{V''(q_*)} = \Omega\sin q_*$'dır. $0$'da, $\Omega^2 < g/R$ ile, $V''(0) > 0$'dır. $\Omega^2 = g/R$ olduğunda $V''(0) = 0$'dır ve ikinci türev karar vermez. Ama $\cos q + \frac12\sin^2q = 1 - \frac12(1 - \cos q)^2$'dir, dolayısıyla
$$ V(q) - V(0) = \frac{g}{2R}(1 - \cos q)^2 , $$
bu da $0 < \lvert q\rvert \le \pi$ için pozitiftir. Minimum bu durumda da kesindir.
:::

::: solution exr:lagm-lorentz
$\mathbf{x} = (x_1, x_2, x_3)$ yazın. O zaman $\partial L/\partial v_i = mv_i + eA_i$'dir ve bir eğri boyunca
$$ \frac{d}{dt}\frac{\partial L}{\partial v_i} = mx_i'' + e\frac{\partial A_i}{\partial t} + e\sum_j\frac{\partial A_i}{\partial x_j}x_j' , \qquad \frac{\partial L}{\partial x_i} = e\sum_j\frac{\partial A_j}{\partial x_i}x_j' - e\frac{\partial\phi}{\partial x_i} . $$
Demek ki Lagrange denklemleri şunlardır:
$$ mx_i'' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jx_j'\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
Birinci parantez, elektrik alanının $E_i$ elemanıdır. $i = 1$ için toplam
$$ x_2'\Bigl( \frac{\partial A_2}{\partial x_1} - \frac{\partial A_1}{\partial x_2} \Bigr) - x_3'\Bigl( \frac{\partial A_1}{\partial x_3} - \frac{\partial A_3}{\partial x_1} \Bigr) = x_2'B_3 - x_3'B_2 , $$
yani $\mathbf{x}' \times \mathbf{B}$'nin birinci elemanıdır. Öteki ikisi indislerin döngüsel değişimiyle çıkar.
:::

::: solution exr:lagm-leave-sphere
$\alpha$ tepeden ölçülen açı olsun, dolayısıyla @eq:lagm-tension içinde $\theta = \pi - \alpha$'dır. Nokta küre üzerinde olduğu sürece küresel bir sarkaç gibi hareket eder. Enerji $\lvert\mathbf{x}'\rvert^2 = 2g\ell(1 - \cos\alpha)$ verir. O zaman
$$ \mathbf{R} = -m\bigl( 2g(1 - \cos\alpha) - g\cos\alpha \bigr)\frac{\mathbf{x}}{\ell} = mg(3\cos\alpha - 2)\frac{\mathbf{x}}{\ell} . $$
Küre dışa doğru itebilir, dolayısıyla küre üzerindeki hareket $3\cos\alpha \ge 2$ gerektirir. Nokta küreden $\cos\alpha = \frac23$'te, yani tepeden $48.19$ derecede ayrılır. Açı $m$'ye, $g$'ye ya da $\ell$'ye bağlı değildir.
:::

::: solution exr:lagm-coordinate-free
$\tilde{v}^j = \sum_k(\partial\tilde{q}^j/\partial q^k)v^k$ olsun. İki özdeşlik çıkar. Birincisi,
$$ \frac{\partial\tilde{v}^j}{\partial v^i} = \frac{\partial\tilde{q}^j}{\partial q^i} . $$
İkincisi, bir eğri boyunca
$$ \frac{d}{dt}\frac{\partial\tilde{q}^j}{\partial q^i} = \sum_k\frac{\partial^2\tilde{q}^j}{\partial q^k\,\partial q^i}(q^k)' = \frac{\partial\tilde{v}^j}{\partial q^i} \quad \text{şurada: } v = q' . $$
$L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$ için zincir kuralı şunu verir:
$$ \frac{\partial L}{\partial v^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{q}^j}{\partial q^i} , \qquad \frac{\partial L}{\partial q^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{q}^j}\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
Birinci formülün eğri boyunca türevini alın ve ikinci özdeşliği kullanın:
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i} = \sum_j\Bigl( \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} \Bigr)\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
$\partial L/\partial q^i$'yi çıkarın. $\partial\tilde{v}^j/\partial q^i$'li toplamlar birbirini götürür ve geriye $\sum_j(\partial\tilde{q}^j/\partial q^i)\,\tilde{\mathcal{E}}_j$ kalır. Bu, @eq:lagm-covector eşitliğidir. $\tau$'nun Jacobi matrisi tersinirdir, dolayısıyla bütün $\mathcal{E}_i$'ler ancak ve ancak bütün $\tilde{\mathcal{E}}_j$'ler sıfırsa sıfırdır.
:::

::: solution exr:lagm-rolling-disk
1. İzin verilen hız vektörleri şunların bileşimleridir:
$$ X_1 = \frac{\partial}{\partial\varphi} , \qquad X_2 = r\cos\varphi\frac{\partial}{\partial x} + r\sin\varphi\frac{\partial}{\partial y} + \frac{\partial}{\partial\psi} . $$
İki alan her noktada bağımsızdır, dolayısıyla $\mathcal{D} = \operatorname{span}(X_1, X_2)$, rankı $2$ olan bir distribüsyondur. Parantez
$$ X_3 = [X_1, X_2] = -r\sin\varphi\frac{\partial}{\partial x} + r\cos\varphi\frac{\partial}{\partial y} . $$
$\partial/\partial\psi$ ve $\partial/\partial\varphi$ bileşenleri yoktur, dolayısıyla yalnızca $0$ ise $\mathcal{D}$'dedir ve hiçbir yerde $0$ değildir. Demek ki $\mathcal{D}$ involütif değildir ve @thm:frb-frobenius gereğince integrallenebilir değildir.

2. $X_1$ ve $X_2$'nin akışları izin verilen hareketlerdir: disk olduğu yerde döner ya da dosdoğru ileri yuvarlanır. Demek ki $M$ üzerinde $X_1f = 0$ ve $X_2f = 0$'dır. O zaman $X_3f = X_1(X_2f) - X_2(X_1f) = 0$'dır. Aynı yolla, şu alan için $X_4f = 0$'dır:
$$ X_4 = [X_1, X_3] = -r\cos\varphi\frac{\partial}{\partial x} - r\sin\varphi\frac{\partial}{\partial y} . $$
Her noktada $X_1 = \partial/\partial\varphi$ ve $X_2 + X_4 = \partial/\partial\psi$'dir; $X_3, X_4$ de $\partial/\partial x$ ve $\partial/\partial y$'nin düzlemini gerer. Demek ki dört alan teğet uzayı gerer ve $df = 0$'dır. $M$ manifoldu bağlantılıdır, dolayısıyla $f$ sabittir. Aynı alanlar, $df \ne 0$ olan hiçbir $f = c$ denkleminin, onun üzerinde başlayan, izin verilen bütün hareketlerce korunmadığını gösterir. Yoksa $X_1$ ve $X_2$, $f = c$ yüzeyine teğet olurdu, $X_3$ ve $X_4$ parantezleri de öyle. Ama dört bağımsız vektör, yüzeyin $3$ boyutlu teğet uzaylarına sığmaz.
:::

::: solution exr:lagm-foucault
*Denklemler.* Zeminde, eksenler doğu, kuzey ve yukarı olmak üzere, $\boldsymbol{\Omega} = \Omega(0, \cos\beta, \sin\beta)$'dır. $-2\,\boldsymbol{\Omega} \times \mathbf{y}'$'nün ilk iki elemanı şunlardır:
$$ 2\Omega\sin\beta\,y_2' - 2\Omega\cos\beta\,y_3' , \qquad -2\Omega\sin\beta\,y_1' . $$
Top bir küre üzerindedir, dolayısıyla en alçak noktanın üstündeki yüksekliği yaklaşık $(y_1^2 + y_2^2)/(2\ell)$'dir. Demek ki $y_3'$, küçük $y_1, y_2, y_1', y_2'$ niceliklerine göre ikinci mertebedendir ve onu atarız. Gerilme, $mg$ artı birinci mertebeden terimlerdir. Yatay bileşeni $-mg\,y_i/\ell$ artı ikinci mertebeden terimlerdir. Bu, @eq:lagm-foucault denklemlerini verir.

*Çözüm.* $\rho = \Omega\sin\beta$ ve $z = y_1 + iy_2$ olsun. İki denklem $z'' + 2i\rho z' + \nu^2z = 0$'dır. $z = e^{-i\rho t}w$ koyun. O zaman $z' = e^{-i\rho t}(w' - i\rho w)$ ve $z'' = e^{-i\rho t}(w'' - 2i\rho w' - \rho^2w)$'dir. $w'$'lü terimler birbirini götürür ve
$$ w'' + \mu^2w = 0 , \qquad \mu = \sqrt{\nu^2 + \rho^2} , \qquad z = e^{-i\rho t}\bigl( c_1e^{i\mu t} + c_2e^{-i\mu t} \bigr) . $$
$e^{-i\rho t}$ çarpanı düzlemi $-\rho = -\Omega\sin\beta$ açısal hızıyla döndürür. Onunla birlikte dönen düzlemde top $w$ hareketini yapar; bu, orijin etrafında, frekansı $\mu$ olan bir elipstir. $w'(0)$, $w(0)$'ın gerçek bir katı olduğunda elips bir doğru parçasıdır ve top, $-\Omega\sin\beta$ açısal hızıyla dönen bir düzlemde salınır. Durgun hâlden bir başlangıç için $w'(0) = i\rho w(0)$'dır ve elipsin yarı eksenleri $\lvert w(0)\rvert$ ve $\lvert w(0)\rvert\,\rho/\mu$'dür. Dünya için $\rho/\mu$ o kadar küçüktür ki elips bir doğru parçası gibi görünür.
:::

::: solution exr:lagm-time-energy
$\partial L/\partial v = e^{\gamma t}v$ ve $\partial L/\partial q = -e^{\gamma t}q$'dur, dolayısıyla denklem $q'' + \gamma q' + q = 0$'dır; bu, sönümlü bir osilatördür. Enerji fonksiyonu $E = e^{\gamma t}\bigl( \frac12v^2 + \frac12q^2 \bigr)$'dir ve @thm:lagm-energy gereğince $E' = -\partial L/\partial t = -\gamma L$'dir.

$E$ bir hareket boyunca sabit olsun. O zaman $L = 0$'dır, dolayısıyla her anda $q'^2 = q^2$'dir. Türev alın: $2q'q'' = 2qq'$ ve denklemle birlikte $q'(-\gamma q' - 2q) = 0$. Bir anda $q \ne 0$ ise $q' = \pm q \ne 0$'dır, dolayısıyla $\gamma q' = -2q$ ve $\gamma = 2$'dir. Ama $\gamma < 2$'dir. Demek ki her anda $q = 0$'dır.

Son olarak, $q'' = -\gamma q' - q$ ile
$$ \frac{d}{dt}\Bigl( \frac{\gamma}{2}e^{\gamma t}qq' \Bigr) = \frac{\gamma}{2}e^{\gamma t}\bigl( \gamma qq' + q'^2 + qq'' \bigr) = \frac{\gamma}{2}e^{\gamma t}(q'^2 - q^2) = \gamma L . $$
Demek ki $E + \frac{\gamma}{2}e^{\gamma t}qq'$'nün türevi $-\gamma L + \gamma L = 0$'dır.
:::

::: solution exr:lagm-lagrange1788
1. Kısıtların izin verdiği yer değiştirmeler $\mathbf{w} = (\delta\mathbf{x}_1, \dots, \delta\mathbf{x}_N) \in T_{\mathbf{x}}Q$ vektörleridir. $\mathbb{R}^d$'nin iç çarpımı, noktaların iç çarpımlarının toplamıdır. Demek ki formül $(m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0$'dır; bu, @eq:lagm-dalembert eşitliğidir.

2. $t$'ye ve $s$'ye göre türevler değişmelidir, dolayısıyla $(\delta\mathbf{x}_i)' = \delta(\mathbf{x}_i')$'dür. Çarpım kuralı şunu verir:
$$ \frac{d}{dt}\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i + \sum_im_i\mathbf{x}_i' \cdot \delta(\mathbf{x}_i') . $$
Son toplam $\delta\bigl( \frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2 \bigr) = \delta T$'dir.

3. $q(t, s)$ ailesi için $\delta q^k$, $s$'ye göre türev olsun. O zaman $\delta\mathbf{x} = \sum_k(\partial\mathbf{X}/\partial q^k)\,\delta q^k$'dir ve @prop:lagm-lagrange-equations önermesinin ispatındaki gibi $\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_k(\partial T/\partial v^k)\,\delta q^k$'dir. Ayrıca $\delta T = \sum_k\bigl( (\partial T/\partial q^k)\,\delta q^k + (\partial T/\partial v^k)(\delta q^k)' \bigr)$'dür. Demek ki 2. madde şu hâle gelir:
$$ \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \sum_k\Bigl( \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} \Bigr)\delta q^k . $$
Kuvvetler $\sum_i\mathbf{F}_i \cdot \delta\mathbf{x}_i = -\delta U = -\sum_k(\partial U/\partial q^k)\,\delta q^k$ verir. Lagrange'ın formülü, iki tarafın bütün $\delta q$'lar için eşit olduğunu söyler. $\delta q^k$ sayıları her anda serbesttir, dolayısıyla her $k$ için
$$ \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} + \frac{\partial U}{\partial q^k} = 0 . $$
$L = T - U$ ve $\partial U/\partial v^k = 0$ ile bunlar Lagrange denklemleridir.
:::

::: solution exr:lagm-cycloid
1. Hız vektörü $a s'(1 + \cos s, \sin s)$'dir ve uzunluğunun karesi $2a^2(1 + \cos s)s'^2 = 4a^2\cos^2(s/2)\,s'^2$'dir. Bu, $\sigma = 4a\sin(s/2)$ için $\sigma'^2$'dir. Yükseklik $y = 2a\sin^2(s/2) = \sigma^2/(8a)$'dır. Demek ki
$$ L = \tfrac12m\sigma'^2 - \frac{mg}{8a}\sigma^2 , \qquad \sigma'' = -\frac{g}{4a}\sigma . $$
Bu bir harmonik osilatördür ve $\lvert\sigma\rvert < 4a$ olan her hareketin periyodu $2\pi\sqrt{4a/g} = 4\pi\sqrt{a/g}$'dir.

2. $C(u) = \bigl( a(u - \sin u), a(3 + \cos u) \bigr)$ sağ yanağını alın. $C(0) = (0, 4a)$ sivri noktasında başlar ve
$$ C'(u) = a(1 - \cos u, -\sin u) = 2a\sin(u/2)\bigl( \sin(u/2), -\cos(u/2) \bigr) . $$
Sivri noktadan $C(u)$'ya uzunluk $\int_0^u2a\sin(r/2)\,dr = 4a(1 - \cos(u/2))$'dir. Demek ki ipliğin serbest parçasının uzunluğu $4a\cos(u/2)$'dir ve bu parça $\bigl( \sin(u/2), -\cos(u/2) \bigr)$ birim teğeti boyuncadır. Topun yeri şudur:
$$ \begin{aligned} x &= a(u - \sin u) + 4a\cos(u/2)\sin(u/2) = a(u + \sin u) , \\ y &= a(3 + \cos u) - 4a\cos^2(u/2) = a(1 - \cos u) . \end{aligned} $$
Bu, $s = u$ ile sikloittir. Öteki yanak, yansımayla $s = -u$ verir. Top, serbest ipliğe ortogonal olan $\bigl( \cos(u/2), \sin(u/2) \bigr)$ yönünde hareket eder, dolayısıyla ipliğin çekmesi ideal bir kısıt kuvvetidir. Hareket, 1. maddedeki harekettir.
:::

::: solution exr:lagm-compute
İki başlangıcı da aynı adımla çalıştırın ve $(\theta_1, \theta_2)$'nin farkının uzunluğu $10^{-2}$'den büyük olduğunda durun. Paketin `SeparationTime` fonksiyonu bunu yapar. Zamanlar şunlardır:

| adım $h$ | $0.01$ | $0.005$ | $0.001$ |
| --- | --- | --- | --- |
| $(2.5, 2)$'den | $20.55$ | $20.545$ | $20.542$ |
| $(1, 1)$'den | $40$'tan fazla | $40$'tan fazla | $40$'tan fazla |

Birinci satırın üç zamanı $0.01$ duyarlıkla aynıdır, dolayısıyla zaman adımdan kaynaklanmaz. $(1, 1)$'den başlayınca enerji daha düşüktür ve uzaklık yavaş büyür. $t = 40$'a kadar $10^{-2}$'ye ulaşmaz.
:::

::: solution exr:lagm-lean
$v^2/2$'nin türevi kuvvet kuralından, $U(x)$'inki zincir kuralından gelir. Son adım $v \cdot (-U'(x)) + U'(x)\,v = 0$ toplamını yapar.

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  have hT := ((hv t).pow 2).div_const 2
  have hP := (hU (x t)).comp t (hx t)
  refine (hT.add hP).congr_deriv ?_
  push_cast
  ring
```
:::
