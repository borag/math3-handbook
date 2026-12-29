---
title: "Çözümler"
source: content/N15-several-complex-variables/05-l2-estimates/solutions.md
source_hash: "020237b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dbar-opening
1. $u = \bar z - 1$ alın. $\bar z$, 1 sabitine ortogonal olduğundan integral $\int \lvert z \rvert^2 e^{-\lvert z \rvert^2} d\lambda + \int e^{-\lvert z \rvert^2} d\lambda = 2\pi$'dir.
2. $u = \lvert z \rvert^2$ için sol taraf $\int \lvert z \rvert^4 e^{-\lvert z \rvert^2} d\lambda = 2\pi$, sağ taraf ise $\int \lvert z \rvert^2 e^{-\lvert z \rvert^2} d\lambda = \pi$'dir. Demek ki eşitsizlik bu $u$ için yanlıştır. Bu, soruya bir cevap değildir, çünkü başka bir çözüm daha küçük olabilir. Örneğin $\lvert z \rvert^2 - 1$'in integrali $(2 - 2 + 1) \pi = \pi$'dir.
3. Burada $T^* f = (f_1, 0)$ ve $\langle g, f \rangle = \bar f_2$'dir. Eşitsizlik, $\lvert f_2 \rvert > C \lvert f_1 \rvert$ olan hiçbir $f$ için geçerli değildir. $f = (0, 1)$ için hiçbir $C$ ile geçerli olmaz.
:::

::: answer chk:dbar-operators
1. $S$'nin kapalı olması, $\ker S$'nin kapalı bir alt uzay olmasını, dolayısıyla $f = f_1 + f_2$'nin olanaklı olmasını sağlar. $T$'nin kapalı olması, son adımda @lem:dbar-double-adjoint lemmasının 2. maddesiyle kullanılır.
2. Bütün $H_2$'dir, çünkü $\lvert (f, T u) \rvert \le \lVert f \rVert \, \lVert T \rVert \, \lVert u \rVert$'dur.
3. $T(u - P u) = T u = g$'dir. Her çözüm, $h \in \ker T$ olmak üzere, $u - P u + h$'dir. $u - P u$, $\ker T$'ye ortogonal olduğundan normunun karesi $\lVert u - P u \rVert^2 + \lVert h \rVert^2$'dir ve bu, $h = 0$ için en küçüktür.
:::

::: answer chk:dbar-one-variable
1. $\delta \alpha = \partial \bar z - \bar z \cdot \bar z = - \bar z^2$'dir. Ayrıca $\delta \bar\partial \alpha = \delta 1 = - \bar z$ ve $\bar\partial \delta \alpha = - 2 \bar z$'dir. Fark, $\varphi_{z \bar z} = 1$ ile, $\bar z = \varphi_{z \bar z} \, \alpha$'dır.
2. Başlangıçta $K$ üzerindeki pozitif minimumu verir; böylece $f$, $K$ üzerinde integrallenebilirdir. Dual eşitsizlikte $\sqrt{\varphi_{z \bar z}}$'ye böleriz. $N$'nin sonlu olması için de, $f$'nin 0 olmadığı yerde $\varphi_{z \bar z}$'nin 0 olmaması gerekir.
3. Yarıçapı $R$ olan disk üzerinde $t \lvert z \rvert^2 / R^2$ ağırlığını alın. O zaman $\varphi_{z \bar z} = t / R^2$'dir ve alan bir $R^2$ çarpanı daha verir. Demek ki sınır $(e^t - 1) \pi R^4 / t^2$'dir ve en küçük değeri, aynı $t$'de, $4.851 \, R^4$'tür.
:::

::: answer chk:dbar-weights
1. $\lvert f \rvert^2 = \lvert z_2 \rvert^2$'dir. $\bar\partial f = d\bar z_2 \wedge d\bar z_1 = - d\bar z_1 \wedge d\bar z_2$'dir, dolayısıyla $\lvert \bar\partial f \rvert^2 = 1$'dir.
2. $\sum_j \big( \bar z_j f_j - \partial_j f_j \big)$'dir, çünkü $e^{\varphi} \partial_j(e^{-\varphi} f_j) = \partial_j f_j - \bar z_j f_j$'dir.
3. Formül $- \partial (1 - z \bar z) = \bar z$ verir. Ayrıca $(f, T \bar z) = \int_\Delta (1 - \lvert z \rvert^2) \, d\lambda = \pi - \frac{\pi}{2} = \frac{\pi}{2}$'dir. Bu, $(\bar z, \bar z) = \int_\Delta \lvert z \rvert^2 d\lambda = \frac{\pi}{2}$'ye eşittir. Form sınırda 0'dır ve @ex:dbar-boundary-condition içindeki güçlük ortaya çıkmaz.
:::

::: answer chk:dbar-density
1. Adım 1'in iki hata teriminde de, yani hem $T^*$ hem de $S$ için. $\lvert f \rvert^2 e^{-\varphi_2}$ fonksiyonu bütün $\nu$'ler için ortak bir integrallenebilir sınırdır ve baskın yakınsaklık bunu gerektirir.
2. Türev evrişimle değişmelidir, dolayısıyla $R_\varepsilon v = a \big( D_j (v * \kappa_\varepsilon) - (D_j v) * \kappa_\varepsilon \big) = 0$'dır.
3. İkincisi. Onun hatası en çok $\int \lvert \bar\partial \eta_\nu \rvert^2 \lvert f \rvert^2 d\lambda$'dır. $\nu \to \infty$ iken $\lvert \bar\partial \eta_\nu \rvert$ fonksiyonları çemberin yakınında büyür ve bütün $\nu$'ler için integrallenebilir bir sınır yoktur. $n = 1$ için $S$ operatörü 0'dır, birinci terim ise baskın yakınsaklık gereğince 0'a yakınsar.
:::

::: answer chk:dbar-identity
1. $(0, 2)$-form olmadığından $n = 1$ için $\bar\partial f = 0$'dır. $f = \alpha \, d\bar z$ ile özdeşlik, @lem:dbar-identity-one lemmasının tam kendisidir.
2. Sol taraf 0'dır ve Levi formu 0'dır. Demek ki bütün $\bar\partial_k f_j$'ler 0'dır ve her $f_j$, 0 ile genişletildikten sonra, kompakt destekli bir tam fonksiyondur. Buradan $f = 0$ çıkar.
3. $T^* f = - \sum \delta_j f_j$, yani eşit ağırlıklar için olan formülü elde ederiz. Kestirimin son terimi 0'dır. $\varepsilon \to 0$ için Levi formunun integrali en çok $\lVert T^* f \rVert_\varphi^2 + \lVert S f \rVert_\varphi^2$'dir; bu, özdeşlikten de çıkar.
:::

::: answer chk:dbar-theorem
1. Adım 1'de. Levi formu pozitif tanımlı olan $p$ fonksiyonu, $\Omega$ sözde dışbükey olduğu için, @thm:plsh-exhaustion gereğince vardır. Adım 2, $\lvert \partial \psi \rvert^2$'yi soğurmak için onun Levi formunu kullanır.
2. Varsayım $\lvert f \rvert_\varphi^2$ üzerinedir, bize ise $f \in L^2_{(0,1)}(\Omega, \varphi_2)$ gerekir. $\lvert f \rvert^2 / \lvert f \rvert_\varphi^2$ oranı $\Lambda$ kadar büyük olabilir ve $\Lambda$'nın $\Omega$ üzerinde sınırlı olması gerekmez.
3. Matris köşegendir ve köşegen elemanları 1 ile 2'dir. Demek ki $\lvert f \rvert_\varphi^2 = \frac{9}{1} + \frac{16}{2} = 17$'dir.
4. Koşul, bütün $w$'ler için $\lvert \bar f_1 w_1 + \bar f_2 w_2 \rvert^2 \le H \lvert w_1 \rvert^2$ olmasıdır. $w = (0, 1)$ ile $f_2 = 0$ elde ederiz. $f = a \, d\bar z_1$ için en küçük fonksiyon $H = \lvert a \rvert^2$'dir.
:::

::: answer chk:dbar-higher
1. $(0, 3)$-form yoktur, dolayısıyla $a \wedge f = 0$'dır. $K = (1)$ ve $K = (2)$ üzerinden toplam $\lvert \bar a_2 f_{21} \rvert^2 + \lvert \bar a_1 f_{12} \rvert^2 = \lvert a \rvert^2 \lvert f_{12} \rvert^2$'dir. Demek ki eşitlik $0 = \lvert a \rvert^2 \lvert f \rvert^2 - \lvert a \rvert^2 \lvert f \rvert^2$'dir.
2. $K = (1)$ için yalnızca $j = k = 2$ sayılır ve $3 \lvert f_{12} \rvert^2$ verir. $K = (2)$ için $1 \cdot \lvert f_{12} \rvert^2$ elde ederiz. Toplam $4 \lvert f_{12} \rvert^2$'dir. Burada $c = 1$ ve $q c = 2$'dir, dolayısıyla $q c$ en iyi çarpan değildir. En iyisi, iki özdeğerin toplamıdır.
3. En küçük normlu çözümün normu, en çok teoremdeki çözümün normu kadardır.
:::

::: answer chk:dbar-singular
1. $s \ge 1$ için. $e^{-\varphi} = \lvert z \rvert^{-2s}$'dir ve $\int_0^r \varrho^{1 - 2s} d\varrho$ ancak ve ancak $s \ge 1$ ise sonsuzdur. $s < 1$ için $u = 1$ fonksiyonunun integrali sonludur.
2. $\bar\partial u = g \, d\bar z$ olan bir $u \in C^\infty(\mathbb{C})$ vardır. Kompakt destekli olması zorunlu değildir. Bir çözüm kompakt destekliyse $\int g \, d\lambda = \int \frac{\partial u}{\partial \bar z} d\lambda = 0$'dır. Demek ki $\int g \, d\lambda \ne 0$ için böyle bir çözüm yoktur.
3. $u_m$ için olan sınırın ağırlığı $\varphi_{\varepsilon_m}$'dir ve $e^{-\varphi_{\varepsilon_m}} \le e^{-\varphi}$'dir. Demek ki $\lvert u_m \rvert^2 e^{-\varphi}$'nin integrallerinin sınırlı olduğunu bilmiyoruz. Bunlar her $m$ için sonsuz olabilir.
:::

## Alıştırmalar

::: solution exr:dbar-gauss-adjoint
1. @eq:dbar-delta-one gereğince $- \delta \alpha = \bar z \alpha - \partial \alpha = z^k \bar z^{m+1} - k z^{k-1} \bar z^m$'dir; burada son terim $k = 0$ için 0'dır.
2. 1\. madde gereğince $- \delta \alpha = \bar z^2$'dir. Sağ taraf $(\bar z^2, \bar z^2)_\varphi = \int \lvert z \rvert^4 e^{-\lvert z \rvert^2} d\lambda = 2\pi$'dir. Sol taraf $(\bar z, 2 \bar z)_\varphi = 2 \int \lvert z \rvert^2 e^{-\lvert z \rvert^2} d\lambda = 2\pi$'dir. Fonksiyonlar kompakt destekli değildir, ama kısmi integrasyondan gelen, büyük bir çember üzerindeki integraller 0'a yakınsar.
:::

::: solution exr:dbar-bar-form
Bir çözüm $u = \frac12 \bar z^2$'dir. Bir $h$ tam fonksiyonu için $\overline{h} \, \bar z^2$ çarpımı, 0 çevresindeki her çember üzerindeki ortalaması 0 olan $z^2 h$'nin eşleniğidir. Demek ki $u$, uzaydaki tam fonksiyonlara ortogonaldir ve minimaldir.
$$ \int_{\mathbb{C}} \lvert z \rvert^{2m} e^{-t \lvert z \rvert^2} \, d\lambda = \frac{\pi \, m!}{t^{m+1}} $$
eşitliğiyle sol taraf $\frac14 \cdot \frac{2\pi}{t^3} = \frac{\pi}{2t^3}$, sağ taraf $\frac1t \cdot \frac{\pi}{t^2} = \frac{\pi}{t^3}$'tür. Oran $\frac12$'dir. $z \to z / \sqrt t$ değişken değiştirmesi ağırlığı $e^{-\lvert z \rvert^2}$'ye dönüştürür ve iki tarafı $t$'nin aynı kuvvetiyle çarpar.
:::

::: solution exr:dbar-monomials
1. $u = \frac{1}{k+1} \bar z^{k+1}$ fonksiyonu bir çözümdür. $z^{k+1} h$'nin çemberler üzerindeki ortalaması 0 olduğundan, uzaydaki bütün $h$ tam fonksiyonlarına ortogonaldir. Demek ki minimaldir ve şu geçerlidir:
$$ \lVert u \rVert_\varphi^2 = \frac{\pi \, (k+1)!}{(k+1)^2} = \frac{\pi \, k!}{k + 1} . $$
Sınır $\int \lvert z \rvert^{2k} e^{-\lvert z \rvert^2} d\lambda = \pi \, k!$'dir. Bu, normun karesinin $k + 1$ katıdır.
2. $k = 0$ için @sec:dbar-opening kısmına bakın. $k \ge 1$ olsun. Bütün çözümler, $h$ bir tam fonksiyon olmak üzere, $z^k \bar z + h$'dir. $u = z^k \bar z - c z^{k-1}$'i deneyelim. $h = \sum c_m z^m$ bir tam fonksiyon olsun. $\bar h \, u$'nun $r$ yarıçaplı çember üzerindeki ortalaması $\bar c_{k-1} (r^{2k} - c \, r^{2k-2})$'dir. Bunun ağırlıkla integrali $\pi \bar c_{k-1} (k! - c \, (k-1)!)$'dir ve bu, $c = k$ için 0'dır. Demek ki $u = z^k \bar z - k z^{k-1}$ minimaldir. $u$, $z^{k-1}$'e ortogonal olduğundan şu geçerlidir:
$$ \lVert u \rVert_\varphi^2 = \lVert z^k \bar z \rVert_\varphi^2 - k^2 \lVert z^{k-1} \rVert_\varphi^2 = \pi (k+1)! - k^2 \pi (k-1)! = \pi \, k! . $$
Bu, @eq:dbar-one-bound eşitsizliğinin sağ tarafıdır. Demek ki 1 sabiti her $z^k$ için keskindir.
:::

::: solution exr:dbar-log-levi
$\bar\partial \varphi = z / (1 + \lvert z \rvert^2)$'dir ve şu geçerlidir:
$$ \varphi_{z \bar z} = \frac{(1 + \lvert z \rvert^2) - z \bar z}{(1 + \lvert z \rvert^2)^2} = \frac{1}{(1 + \lvert z \rvert^2)^2} . $$
Demek ki ters $(1 + \lvert z \rvert^2)^2$'dir ve $\lvert f \rvert_\varphi^2 = (1 + \lvert z \rvert^2)^2 \lvert f \rvert^2$'dir. Teorem, şunu sağlayan bir çözüm verir:
$$ \int_{\mathbb{C}} \frac{\lvert u \rvert^2}{1 + \lvert z \rvert^2} \, d\lambda \le \int_{\mathbb{C}} \lvert f \rvert^2 (1 + \lvert z \rvert^2) \, d\lambda . $$
Verilen fonksiyonlar için, $\varphi_{z \bar z}$'nin hesabındaki gibi, $\bar\partial u = f$'dir. $s = \lvert z \rvert^2$ ile sol taraf $\pi \int_0^\infty \frac{s}{(1+s)^3} ds = \pi (1 - \frac12) = \frac{\pi}{2}$, sağ taraf $\pi \int_0^\infty \frac{ds}{(1+s)^3} = \frac{\pi}{2}$'dir. İkisi eşittir.
:::

::: solution exr:dbar-derivative-domains
$u, v \in H^1$ için Fubini teoremi şu kuralı verir:
$$ \int_0^1 (\bar v \, u' + \overline{v'} \, u) \, dx = \overline{v(1)} \, u(1) - \overline{v(0)} \, u(0) . $$
*$A_0$ operatörü.* Tanım kümesi $C^\infty_c(0, 1)$'i içerir, dolayısıyla yoğundur. $f \in H^1$ ise kural, $u \in H^1_0$ için $(f, u') = (- f', u)$ verir. Demek ki $f \in \operatorname{dom} A_0^*$ ve $A_0^* f = - f'$'dir. Şimdi $f \in \operatorname{dom} A_0^*$, $g = A_0^* f$ ve $G(x) = \int_0^x g \, dt$ olsun. $u \in H^1_0$ için, kural gereğince, $(f, u') = (g, u) = - (G, u')$'dir. Demek ki $f + G$, $u \in H^1_0$ olan bütün $u'$'lara ortogonaldir. Bunlar, $\int_0^1 h \, dx = 0$ olan bütün $h \in L^2(0, 1)$'lerdir, yani sabitlerin ortogonal tümleyenidir. Demek ki $f + G$ bir sabittir ve $f \in H^1$'dir.

*$A$ operatörü.* $\operatorname{dom} A \supseteq \operatorname{dom} A_0$ olduğundan her $f \in \operatorname{dom} A^*$, $\operatorname{dom} A_0^* = H^1$'dedir ve $A^* f = - f'$'dir. O zaman kural, bütün $u \in H^1$ için $\overline{f(1)} \, u(1) - \overline{f(0)} \, u(0) = 0$ olduğunu söyler. $u = x$ ve $u = 1 - x$ ile $f(1) = f(0) = 0$ elde ederiz. Demek ki $f \in H^1_0$'dır. Tersine, $f \in H^1_0$ için kural $f \in \operatorname{dom} A^*$ verir.

*Karşılaştırma.* İki eşlenik de aynı $- \frac{d}{dx}$ formülüyle verilir. $A$'nın daha büyük tanım kümesi, $A^*$'ın tanım kümesine bir sınır koşulu getirir. $f = 1$ fonksiyonu $\operatorname{dom} A_0^*$'dadır, ama $\operatorname{dom} A^*$'da değildir. @ex:dbar-boundary-condition içindeki $T$ operatörünün tanım kümesi, $A$'nınki gibi, olabilecek en büyük tanım kümesidir ve $f = 1$'in rolünü $d\bar z$ oynar.
:::

::: solution exr:dbar-double-adjoint
*Tanım kümesi yoğundur.* $g \in H_2$, $\operatorname{dom} T^*$'a ortogonal olsun. O zaman bütün $f \in \operatorname{dom} T^*$ için $(T^* f, 0) = 0 = (f, g)$'dir. @lem:dbar-double-adjoint lemmasının 2. maddesi gereğince, $u = 0$ ile, $g = T 0 = 0$ elde ederiz. Demek ki @thm:hilb-decomposition gereğince $\operatorname{dom} T^*$ yoğundur.

*Eşitlik.* Artık $T^{**} = (T^*)^*$ tanımlıdır. $u \in \operatorname{dom} T$ ve $f \in \operatorname{dom} T^*$ için $(u, T^* f) = (T u, f)$'dir. Bu, mutlak değerce en çok $\lVert T u \rVert \, \lVert f \rVert$'dir, dolayısıyla $u \in \operatorname{dom} T^{**}$ ve $T^{**} u = T u$'dur. $u \in \operatorname{dom} T^{**}$ ve $g = T^{**} u$ ise bütün $f \in \operatorname{dom} T^*$ için $(g, f) = (u, T^* f)$'dir. Karmaşık eşlenik alır ve lemmanın 2. maddesini kullanırız: $u \in \operatorname{dom} T$ ve $T u = g$'dir.
:::

::: solution exr:dbar-range-not-closed
Görüntü, $e_k$'lerin bütün sonlu toplamlarını içerir, dolayısıyla yoğundur. $g$ vektörünün normunun karesi $\sum k^{-2} < \infty$'dur. $T u = g$ ise bütün $k$'ler için $u_k = 1$'dir ve bu $u$, $\ell^2$'de değildir. Demek ki $g$ görüntüde değildir. Bütün uzay olmayan yoğun bir alt uzay kapalı değildir.

*Eşitsizlikle.* $T$ sınırlıdır ve $T^* = T$'dir; $S = 0$ alabiliriz. $f = \sum_{k \le m} k \, e_k$ için $(g, f) = m$ ve $\lVert T^* f \rVert = \lVert \sum_{k \le m} e_k \rVert = \sqrt m$'dir. Demek ki @eq:dbar-dual-bound, bütün $m$'ler için $C \ge \sqrt m$ gerektirir ve hiçbir $C$ olanaklı değildir. Eşitsizlik bir çözüm için gereklidir.
:::

::: solution exr:dbar-parts
1. Gerçek $\varphi$ için $\partial_j(e^{-\varphi} v)$'nin karmaşık eşleniği $\bar\partial_j(e^{-\varphi} \bar v)$'dir. Demek ki çarpım kuralı şunu verir:
$$ \bar\partial_j \big( \bar v \, w \, e^{-\varphi} \big) = \bar v \, (\bar\partial_j w) \, e^{-\varphi} + \overline{\delta_j v} \; w \, e^{-\varphi} . $$
Soldaki fonksiyon, $C^1$ sınıfından kompakt destekli bir fonksiyonun türevidir, dolayısıyla integrali 0'dır. Bu, birinci formüldür. $v$ ile $w$'nin yerini değiştirir ve karmaşık eşlenik alırız: $(\bar\partial_j v, w)_\varphi = - (v, \delta_j w)_\varphi$. Bu, ikinci formüldür.
2. $\eta \in C^\infty_c(\mathbb{C}^n)$ gerçek ve 0 yakınında $\eta = 1$ olsun; $\eta_R(z) = \eta(z / R)$ olsun. $\eta_R v$ ve $w$ için 1. madde şunu söyler:
$$ (\eta_R v, \bar\partial_j w)_\varphi = - (\eta_R \, \delta_j v, w)_\varphi - ((\partial_j \eta_R) \, v, w)_\varphi . $$
Buradaki bütün fonksiyonlar, polinomlarla sınırlı fonksiyonların çarpımıdır ve $\lvert \partial_j \eta_R \rvert \le C / R$'dir. Bir polinomla $e^{-\lvert z \rvert^2}$'nin çarpımı integrallenebilirdir. Demek ki $R \to \infty$ iken son terim 0'a yakınsar ve ötekiler @thm:mct-dominated gereğince yakınsar. İkinci formül aynı yolla çıkar.
:::

::: solution exr:dbar-zero-origin
$D = \mathbb{C} \setminus \{0\}$ üzerinde $\varphi = \lvert z \rvert^2 + \log \lvert z \rvert^2$ olsun. Logaritma $D$ üzerinde harmoniktir, dolayısıyla $\varphi_{z \bar z} = 1$'dir ve $e^{-\varphi} = \lvert z \rvert^{-2} e^{-\lvert z \rvert^2}$'dir. @thm:dbar-one-variable gereğince $D$ üzerinde bir $u$ fonksiyonu vardır; $D$ üzerinde $\bar\partial u = f$ ve $\int_D \lvert u \rvert^2 e^{-\varphi} d\lambda \le I$'dır. @thm:dbar-smooth teoreminin 1. maddesi gereğince $D$ üzerinde pürüzsüzdür.

*0 noktası.* @cor:hart-polydisc gereğince $\bar\partial v = f$ olan bir $v \in C^\infty(\mathbb{C})$ vardır. $h = u - v$ fonksiyonu $D$ üzerinde holomorftur. $\lvert z \rvert < 1$ için $\lvert u \rvert^2 \le e \, \lvert u \rvert^2 e^{-\varphi}$'dir, dolayısıyla $h \in L^2(\Delta)$'dır. $0 < \lvert z \rvert < \frac12$ için $z$ çevresindeki $\lvert z \rvert$ yarıçaplı disk $D$'nin içindedir ve @eq:hsev-l2-mean gereğince şu geçerlidir:
$$ \pi \lvert z \rvert^2 \, \lvert h(z) \rvert^2 \le \int_{\lvert \zeta \rvert < 2 \lvert z \rvert} \lvert h \rvert^2 \, d\lambda \to 0 \qquad (z \to 0) . $$
Demek ki $z \, h(z) \to 0$'dır ve @thm:laur-riemann-removable, $h$'yi 0'a genişletir. O hâlde $u = v + h$, $\mathbb{C}$ üzerinde pürüzsüzdür ve $\bar\partial u = f$'dir. 0 yakınında $e^{-\varphi} \ge e^{-1} \lvert z \rvert^{-2}$'dir ve bu, 0'ın hiçbir komşuluğunda integrallenebilir değildir. @lem:dbar-vanish gereğince $u(0) = 0$'dır.
:::

::: solution exr:dbar-poincare
$\Omega \subseteq B(a, R)$ ve $t > 0$ ile $\varphi = - t \lvert z - a \rvert^2$ olsun. @eq:dbar-parts ve @eq:dbar-commutator-n gereğince, @lem:dbar-identity-one lemmasının ispatındaki gibi, şu geçerlidir:
$$ \lVert \delta_j \alpha \rVert_\varphi^2 = \lVert \bar\partial_j \alpha \rVert_\varphi^2 + \int_\Omega \varphi_{j \bar j} \, \lvert \alpha \rvert^2 e^{-\varphi} \, d\lambda = \lVert \bar\partial_j \alpha \rVert_\varphi^2 - t \, \lVert \alpha \rVert_\varphi^2 . $$
Sol taraf $\ge 0$'dır. $j$ üzerinden toplar ve $n t \, \lVert \alpha \rVert_\varphi^2 \le \lVert \bar\partial \alpha \rVert_\varphi^2$ elde ederiz. $\Omega$ üzerinde $1 \le e^{-\varphi} \le e^{t R^2}$'dir, dolayısıyla şu geçerlidir:
$$ \int_\Omega \lvert \alpha \rvert^2 \, d\lambda \le \frac{e^{t R^2}}{n t} \int_\Omega \lvert \bar\partial \alpha \rvert^2 \, d\lambda . $$
$t = 1/R^2$ için çarpan $e R^2 / n$'dir ve bu, çarpanın en küçük değeridir.
:::

::: solution exr:dbar-strip
$z = x + i y$ ve $t > 0$ ile $\varphi = 2 t y^2$ olsun. O zaman $\varphi_{z \bar z} = \frac14 \cdot 4 t = t$'dir ve şerit üzerinde $e^{-2t} \le e^{-\varphi} \le 1$'dir. @thm:dbar-one-variable gereğince şu geçerlidir:
$$ \int_D \lvert u \rvert^2 \, d\lambda \le e^{2t} \int_D \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \frac{e^{2t}}{t} \int_D \lvert f \rvert^2 \, d\lambda . $$
$e^{2t} / t$ fonksiyonunun en küçük değeri, $t = \frac12$'de, $2 e$'dir.

Dikdörtgen için $\lvert z \rvert^2 < M = L^2 + 1$'dir. $t \lvert z \rvert^2$ ağırlığı $e^{tM} / t$ çarpanını verir; bunun en küçük değeri, $t = 1 / M$'de, $e (L^2 + 1)$'dir. Bu, uzunlukla birlikte büyür. $2 t y^2$ ağırlığı ise yalnızca şeridin sınırlı olduğu yönde büyüktür.
:::

::: solution exr:dbar-ball
@lem:dbar-weyl gereğince bütün çözümler, $h \in \mathcal{O}(B_n)$ olmak üzere, $\bar z_1 + h$'dir. $h \in \mathcal{O}(B_n) \cap L^2(B_n)$ olsun. $z_1 h$ fonksiyonu holomorf ve integrallenebilirdir ve 0'da 0'dır. @eq:hsev-mean gereğince $\int_{B_n} z_1 h \, d\lambda = 0$'dır. Demek ki $\bar z_1$, $h$'ye ortogonaldir ve $\bar z_1$ minimal çözümdür. Simetri gereğince ve $\lambda(B_n) = \frac{\pi^n}{n!}$, dolayısıyla $\lambda(\{ \lvert z \rvert < r \}) = \frac{\pi^n}{n!} r^{2n}$ olmasıyla, şu geçerlidir:
$$ \int_{B_n} \lvert z_1 \rvert^2 \, d\lambda = \frac1n \int_{B_n} \lvert z \rvert^2 \, d\lambda = \frac1n \cdot \frac{\pi^n}{n!} \int_0^1 r^2 \cdot 2n \, r^{2n - 1} \, dr = \frac{\pi^n}{n!} \cdot \frac{2}{2n + 2} = \frac{\pi^n}{(n+1)!} . $$
$n = 1$ için bu, $\frac{\pi}{2}$'dir.
:::

::: solution exr:dbar-compute
1. $(e^t - 1)/t^2$'nin türevi ancak ve ancak $t e^t = 2 (e^t - 1)$ ise 0'dır. $t e^t - 2 (e^t - 1)$ fonksiyonu 0'da 0'dır. Türevi olan $(t - 1) e^t$, $t < 1$ için negatif, $t > 1$ için pozitiftir. Demek ki $t > 0$ olan tam olarak bir sıfır vardır ve bu, 1'den büyüktür. İkiye bölme yöntemi $t = 1.594$'ü ve $4.851$ sınırını verir. Genel bir $f$ için $t \lvert z \rvert^2$ ağırlığı $\int_\Delta \lvert u \rvert^2 \le \frac{e^t}{t} \int_\Delta \lvert f \rvert^2$ verir ve en küçük çarpan, $t = 1$'de, $e = 2.718$'dir.
2. $u = \sum_j \frac{a_j}{j+1} \bar z \lvert z \rvert^{2j}$ fonksiyonu bir çözümdür. $h \in \mathcal{O}(\Delta)$ için $\bar h u$'nun her çember üzerindeki ortalaması 0'dır. Demek ki $u$ minimaldir ve şu geçerlidir:
$$ \int_\Delta \lvert u \rvert^2 \, d\lambda = \pi \sum_{j,k=0}^m \frac{a_j \bar a_k}{(j+1)(k+1)(j+k+2)} , \qquad \int_\Delta \lvert f \rvert^2 \, d\lambda = \pi \sum_{j,k=0}^m \frac{a_j \bar a_k}{j + k + 1} . $$
En büyük oran, iki toplamın $A$ ve $B$ matrisleri için $B^{-1} A$'nın en büyük özdeğeridir. Program onu kuvvet yöntemiyle bulur.

```go file=examples/N15/dbar/dbar.go region=bound
// Bound is the right side of the estimate for f = 1 on the disc.
func Bound(t float64) float64 { return math.Pi * math.Expm1(t) / (t * t) }

// BestT finds the zero of the derivative of Bound: t e^t = 2 (e^t - 1).
func BestT() float64 {
    lo, hi := 1.0, 2.0
    for range 60 {
        t := (lo + hi) / 2
        if t*math.Exp(t) < 2*math.Expm1(t) {
            lo = t
        } else {
            hi = t
        }
    }
    return lo
}

// Quotient returns the largest value of ∫|u|² / ∫|f|² on the disc for the
// least solutions u and f = Σ a_j |z|^(2j) with j <= m.
func Quotient(m int) float64 {
    x := make([]float64, m+1)
    x[0] = 1
    q := 0.0
    for range 200 { // power iteration for B⁻¹A
        y := make([]float64, m+1)
        rows := make([][]float64, m+1)
        for j := range rows {
            rows[j] = make([]float64, m+1)
            for k := range x {
                y[j] += x[k] / float64((j+k+2)*(j+1)*(k+1))
                rows[j][k] = 1 / float64(j+k+1)
            }
        }
        x = solve(rows, y)
        q = 0
        for _, v := range x {
            q = max(q, math.Abs(v))
        }
        for j := range x {
            x[j] /= q
        }
    }
    return q
}
```

$m = 0, \ldots, 4$ için $0.5$, $0.68958$, $0.69166$, $0.69166$, $0.69166$ verir. $f = 1$ için 1. maddenin sınırı, $0.5$ yerine, $4.851 / \pi = 1.544$'tür. Bütün $f$'ler için $t \lvert z \rvert^2$ ağırlıkları $e = 2.718$ çarpanını verir; bu, buradaki en büyük oranın yaklaşık $3.9$ katıdır.

Aynı paket, $z$ ve $\bar z$'nin her $f$ polinomu için minimal çözümleri kesin kesirlerle bulur. $z$'nin kuvvetleri, disk üzerinde de $e^{-\lvert z \rvert^2}$ ağırlığıyla düzlem üzerinde de birbirine ortogonaldir, dolayısıyla izdüşüm bir toplamdır.

```go file=examples/N15/dbar/dbar.go region=least
// Poly is a polynomial in z and z̄: the key {a, b} stands for z^a z̄^b.
type Poly map[[2]int]*big.Rat

func (p Poly) add(a, b int, c *big.Rat) {
    k := [2]int{a, b}
    if p[k] == nil {
        p[k] = new(big.Rat)
    }
    if p[k].Add(p[k], c); p[k].Sign() == 0 {
        delete(p, k)
    }
}

// Moment gives the integral of |z|^(2k) divided by π.
type Moment func(k int) *big.Rat

// Disc is the moment for the unit disc, Plane for the weight exp(-|z|²).
func Disc(k int) *big.Rat { return big.NewRat(1, int64(k)+1) }

func Plane(k int) *big.Rat {
    return new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(k)))
}

// Least returns the solution of du/dz̄ = f that is orthogonal to all powers
// of z. The powers of z are orthogonal to each other.
func Least(f Poly, mu Moment) Poly {
    u := Poly{}
    for k, c := range f {
        a, b := k[0], k[1]+1
        c = new(big.Rat).Mul(c, big.NewRat(1, int64(b)))
        u.add(a, b, c)
        if m := a - b; m >= 0 { // subtract the projection to z^m
            q := new(big.Rat).Quo(mu(a), mu(m))
            u.add(m, 0, q.Neg(q.Mul(q, c)))
        }
    }
    return u
}

// Norm2 returns the integral of |p|² divided by π.
func Norm2(p Poly, mu Moment) *big.Rat {
    s := new(big.Rat)
    for k, c := range p {
        for l, d := range p {
            if k[0]+l[1] == k[1]+l[0] {
                t := new(big.Rat).Mul(c, d)
                s.Add(s, t.Mul(t, mu(k[0]+l[1])))
            }
        }
    }
    return s
}
```

Testleri, düzlem üzerinde $f = 1$ için $\pi, \pi$ değerlerini, düzlem üzerinde $f = \bar z$ için $\frac{\pi}{2}, \pi$ değerlerini ve disk üzerinde $f = 1$ için $\frac{\pi}{2}, \pi$ değerlerini verir.
:::

::: solution exr:dbar-bounded
$a \in \Omega$ ve $\varphi = \lvert z - a \rvert^2 / R^2$ olsun. O zaman $\varphi - \lvert z \rvert^2 / R^2$, 1. dereceden bir polinomun gerçek kısmıdır, dolayısıyla çoklu alt harmoniktir. $c = 1 / R^2$ ile @thm:dbar-higher gereğince şunu sağlayan bir çözüm vardır:
$$ \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \frac{R^2}{q} \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda . $$
$\Omega$ üzerinde $\lvert z - a \rvert \le R$'dir, dolayısıyla $e^{-1} \le e^{-\varphi} \le 1$'dir. Buradan $\int_\Omega \lvert u \rvert^2 d\lambda \le e \int_\Omega \lvert u \rvert^2 e^{-\varphi} d\lambda \le \frac{e R^2}{q} \int_\Omega \lvert f \rvert^2 d\lambda$ çıkar.
:::

::: solution exr:dbar-exact-q
1. $f$'nin katsayıları sabittir, dolayısıyla formül $(T^* f)_K = - \sum_j \delta_j f_{jK} = \sum_j \bar z_j f_{jK}$ verir. Bu, yalnızca $K = \{1, \ldots, q\} \setminus \{ i \}$ ve $j = i$ için 0'dan farklıdır ve o zaman $f_{iK} = (-1)^{i-1}$'dir. Demek ki $T^* f = \sum_i (-1)^{i-1} \bar z_i \, d\bar z_K = q u$'dur.
2. $\eta \in C^\infty_c(\mathbb{C}^n)$ gerçek, değerleri $[0, 1]$'de ve 0 yakınında $\eta = 1$ olsun; $\eta_\nu(z) = \eta(z / \nu)$ olsun. $\eta_\nu f$ formu pürüzsüz ve kompakt desteklidir, dolayısıyla $\operatorname{dom} T^*$'dadır ve şu geçerlidir:
$$ (\eta_\nu f, f)_\varphi = (\eta_\nu f, \bar\partial v)_\varphi = (T^*(\eta_\nu f), v)_\varphi . $$
$T^*(\eta_\nu f)$'nin katsayıları $\eta_\nu (T^* f)_K - \sum_j (\partial_j \eta_\nu) f_{jK}$'dir. $\lvert \partial_j \eta_\nu \rvert \le C / \nu$ olduğundan bu formlar $L^2_{(0,q-1)}(\mathbb{C}^n, \varphi)$'de $T^* f = q u$'ya yakınsar. $\nu \to \infty$ için $(f, f)_\varphi = (q u, v)_\varphi$ elde ederiz.
3. @ex:dbar-sharp-q gereğince $(f, f)_\varphi = \int e^{-\lvert z \rvert^2} d\lambda = \pi^n$ ve $\lVert u \rVert_\varphi^2 = \frac{\pi^n}{q}$'dir. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \pi^n = q \, (u, v)_\varphi \le q \, \Big( \frac{\pi^n}{q} \Big)^{1/2} \lVert v \rVert_\varphi , \qquad \text{dolayısıyla} \quad \lVert v \rVert_\varphi^2 \ge \frac{\pi^n}{q} . $$
Eşitlik durumunda, bir $s$ sayısıyla, $v = s u$'dur ve $\bar\partial v = f = \bar\partial u$, $s = 1$ verir. Demek ki $u$ minimal çözümdür ve @eq:dbar-higher içinde $\frac{1}{qc}$'den küçük hiçbir sabit olanaklı değildir.
:::

::: solution exr:dbar-entire-value
$r \le 1$ ile $e^{-\varphi}$, $B(a, r)$ üzerinde integrallenebilir olsun. Özel olarak $\varphi$, özdeş olarak $- \infty$ değildir. $0 \le \chi \le 1$ olan ve $B(a, \frac r2)$ üzerinde $\chi = 1$ olan bir $\chi \in C^\infty_c(B(a, r))$ alalım. $f = \bar\partial \chi$ için $\bar\partial u = f$'yi şu ağırlıkla çözüyoruz:
$$ \Phi = \varphi + 2n \log \lvert z - a \rvert . $$
Bu, @ex:plsh-standard gereğince çoklu alt harmoniktir. $f$ formu $\lvert z - a \rvert < \frac r2$ için ve $B(a, r)$'nin dışında 0'dır. İkisinin arasında $\lvert z - a \rvert^{-2n} \le (2/r)^{2n}$'dir. Demek ki $\int \lvert f \rvert^2 e^{-\Phi} d\lambda \le C \int_{B(a, r)} e^{-\varphi} d\lambda < \infty$'dur. @thm:dbar-smooth teoreminin 3. maddesi, şunu sağlayan pürüzsüz bir $u$ verir:
$$ \int_{\mathbb{C}^n} \lvert u \rvert^2 e^{-\varphi} \, \lvert z - a \rvert^{-2n} \, (1 + \lvert z \rvert^2)^{-2} \, d\lambda < \infty . $$
$a$ yakınında $\varphi$ fonksiyonu üstten sınırlıdır, dolayısıyla orada $c > 0$ ile $e^{-\Phi} \ge c \, \lvert z - a \rvert^{-2n}$'dir. $(1 + \lvert z \rvert^2)^{-2}$ çarpanının $a$ yakınında pozitif bir alt sınırı vardır. @lem:dbar-vanish gereğince $u(a) = 0$'dır.

$F = \chi - u$ olsun. O zaman $\bar\partial F = 0$'dır, dolayısıyla $F$ bir tam fonksiyondur ve $F(a) = 1$'dir. Bütün $z$'ler için $\lvert z - a \rvert^{2n} \le C' (1 + \lvert z \rvert^2)^n$ olan bir $C'$ vardır. Demek ki şu geçerlidir:
$$ \int_{\mathbb{C}^n} \lvert u \rvert^2 e^{-\varphi} \, (1 + \lvert z \rvert^2)^{-n-2} \, d\lambda \le C' \int_{\mathbb{C}^n} \lvert u \rvert^2 e^{-\varphi} \, \lvert z - a \rvert^{-2n} \, (1 + \lvert z \rvert^2)^{-2} \, d\lambda < \infty . $$
$\lvert \chi \rvert^2 e^{-\varphi}$'nin integrali, $r$'nin seçimi gereğince sonludur. $\lvert F \rvert^2 \le 2 \lvert \chi \rvert^2 + 2 \lvert u \rvert^2$ olduğundan iddia çıkar.
:::

::: solution exr:dbar-donnelly-fefferman
$g$ $(0, 1)$-formları için $\lVert g \rVert_*^2 = \int_\Omega \lvert g \rvert_\psi^2 e^{-\varphi} d\lambda$ yazıyoruz. Her noktada $\lvert \cdot \rvert_\psi$ bir iç çarpımın normudur, dolayısıyla $\lVert \cdot \rVert_*$ üçgen eşitsizliğini sağlar. Fonksiyonlar için $\lVert u \rVert^2 = \int_\Omega \lvert u \rvert^2 e^{-\varphi} d\lambda$ olsun.

1. $\bar\partial \psi = \frac{z}{1 - \lvert z \rvert^2} d\bar z$ ve $\psi_{z \bar z} = \frac{1}{(1 - \lvert z \rvert^2)^2}$'dir. Demek ki $\lvert \bar\partial \psi \rvert_\psi^2 = \lvert z \rvert^2 < 1$'dir. $\varphi = 0$ için teorem, disk üzerinde şunu sağlayan bir çözüm verir:
$$ \int_\Delta \lvert u \rvert^2 \, d\lambda \le 4 \int_\Delta \lvert f \rvert^2 (1 - \lvert z \rvert^2)^2 \, d\lambda . $$
Burada $f$ çemberin yakınında büyüyebilir ve $L^2(\Delta)$'da olması gerekmez.
2. $\psi$ sınırlı olduğundan, bütün gerçek $s$'ler için $L^2(\Omega, \varphi + s\psi)$ uzayları aynı fonksiyonlardan oluşur. $\varphi + t\psi$'nin Levi formu en az $t L_\psi$'dir, dolayısıyla @lem:dbar-levi-norm lemmasındaki ikinci betimleme gereğince $\lvert f \rvert_{\varphi + t\psi}^2 \le \frac1t \lvert f \rvert_\psi^2$'dir. @thm:dbar-hormander gereğince bu uzayda bir çözüm vardır, dolayısıyla bir $u$ minimal çözümü de vardır. Çarpım kuralı $v = u e^{t\psi}$ için $\bar\partial v = e^{t\psi} (f + t u \, \bar\partial \psi)$ verir. Uzaydaki her $h \in \mathcal{O}(\Omega)$ için şu geçerlidir:
$$ \int_\Omega \bar h \, v \, e^{-\varphi - 2t\psi} \, d\lambda = \int_\Omega \bar h \, u \, e^{-\varphi - t\psi} \, d\lambda = 0 . $$
Demek ki $v$, $\varphi + 2t\psi$ ağırlığı için minimal çözümdür.
3. $\varphi + 2t\psi$'nin Levi formu en az $2t L_\psi$'dir. Minimal çözüm @thm:dbar-hormander teoreminin sınırını sağlar, dolayısıyla şu geçerlidir:
$$ \lVert u \rVert^2 = \int_\Omega \lvert v \rvert^2 e^{-\varphi - 2t\psi} \, d\lambda \le \frac{1}{2t} \int_\Omega \lvert f + t u \, \bar\partial \psi \rvert_\psi^2 \, e^{-\varphi} \, d\lambda \le \frac{1}{2t} \big( \lVert f \rVert_* + t \lVert u \rVert \big)^2 , $$
çünkü $\lvert \bar\partial \psi \rvert_\psi \le 1$'dir. Bütün bu sayılar sonludur. Karekök alır ve $\lVert u \rVert$'yu çekeriz:
$$ \big( \sqrt{2t} - t \big) \, \lVert u \rVert \le \lVert f \rVert_* . $$
$0 < t < 2$ için çarpan pozitiftir. En büyük değeri, $t = \frac12$'de, $\frac12$'dir. Demek ki $\lVert u \rVert^2 \le 4 \lVert f \rVert_*^2$'dir.
4. $p$, @thm:plsh-exhaustion teoremindeki fonksiyon ve $\Omega_m = \{ p < m \}$ olsun. Bu kümeler @prop:plsh-operations önermesinin 5. maddesi gereğince sözde dışbükeydir ve $\psi$ her birinin üzerinde sınırlıdır. 3\. madde gereğince $\Omega_m$ üzerinde $\int_{\Omega_m} \lvert u_m \rvert^2 e^{-\varphi} d\lambda \le 4 \lVert f \rVert_*^2$ olan $u_m$ çözümleri vardır. @thm:dbar-hormander teoreminin ispatının 4. adımındaki gibi, bir alt dizi bütün $b$'ler için $L^2(\Omega_b, \varphi)$'de zayıf yakınsar. Limit, aynı sınırı sağlayan bir çözümdür.
:::

::: solution exr:dbar-lean
Birinci teorem, @lem:dbar-functional lemmasının ispatının birinci kısmıdır. İkincisinde `s`, $T^*$'ın görüntüsündeki her `y` için $T^* s(y) = y$ olan bir vektör seçen doğrusal bir dönüşümdür.

```lean
import Mathlib.Analysis.InnerProductSpace.Adjoint
import Mathlib.Analysis.InnerProductSpace.Projection.Basic
import Mathlib.Analysis.Normed.Module.HahnBanach

open ContinuousLinearMap InnerProductSpace

variable {H₁ H₂ H₃ : Type*}
  [NormedAddCommGroup H₁] [InnerProductSpace ℂ H₁] [CompleteSpace H₁]
  [NormedAddCommGroup H₂] [InnerProductSpace ℂ H₂] [CompleteSpace H₂]
  [NormedAddCommGroup H₃] [InnerProductSpace ℂ H₃]

theorem bound_all (T : H₁ →L[ℂ] H₂) (S : H₂ →L[ℂ] H₃) (hST : ∀ u, S (T u) = 0)
    {g : H₂} (hg : S g = 0) {C : ℝ}
    (h : ∀ f, S f = 0 → ‖inner ℂ g f‖ ≤ C * ‖adjoint T f‖) (f : H₂) :
    ‖inner ℂ g f‖ ≤ C * ‖adjoint T f‖ := by
  have : CompleteSpace (LinearMap.ker S.toLinearMap) := S.isClosed_ker.completeSpace_coe
  obtain ⟨f₁, h₁, f₂, h₂, rfl⟩ :=
    (LinearMap.ker S.toLinearMap).exists_add_mem_mem_orthogonal f
  have hT : adjoint T f₂ = 0 := by
    refine ext_inner_right ℂ fun u => ?_
    rw [adjoint_inner_left, inner_zero_left]
    exact (Submodule.mem_orthogonal' _ _).1 h₂ (T u) (hST u)
  have hf : inner ℂ g f₂ = 0 := (Submodule.mem_orthogonal _ _).1 h₂ g hg
  rw [inner_add_right, hf, add_zero, map_add, hT, add_zero]
  exact h f₁ h₁

theorem exists_solution (T : H₁ →L[ℂ] H₂) (S : H₂ →L[ℂ] H₃) (hST : ∀ u, S (T u) = 0)
    {g : H₂} (hg : S g = 0) {C : ℝ} (hC : 0 ≤ C)
    (h : ∀ f, S f = 0 → ‖inner ℂ g f‖ ≤ C * ‖adjoint T f‖) :
    ∃ u, T u = g ∧ ‖u‖ ≤ C := by
  have hb := bound_all T S hST hg h
  let A : H₂ →ₗ[ℂ] H₁ := (adjoint T).toLinearMap
  obtain ⟨s, hs⟩ := A.rangeRestrict.exists_rightInverse_of_surjective A.range_rangeRestrict
  have hs' : ∀ y, adjoint T (s y) = y := fun y =>
    congrArg Subtype.val (LinearMap.congr_fun hs y)
  let ℓ : LinearMap.range A →L[ℂ] ℂ :=
    ((innerSL ℂ g).toLinearMap ∘ₗ s).mkContinuous C fun y => by
      have := hb (s y)
      rw [hs'] at this
      exact this
  obtain ⟨L, hL, hn⟩ := exists_extension_norm_eq (LinearMap.range A) ℓ
  refine ⟨(toDual ℂ H₁).symm L, ?_, ?_⟩
  · refine ext_inner_right ℂ fun f => ?_
    rw [← adjoint_inner_right, toDual_symm_apply]
    have h1 : L (adjoint T f) = inner ℂ g (s ⟨adjoint T f, f, rfl⟩) := hL ⟨adjoint T f, f, rfl⟩
    have h2 := hb (s ⟨adjoint T f, f, rfl⟩ - f)
    rw [map_sub, hs', sub_self, norm_zero, mul_zero, inner_sub_right] at h2
    rw [h1]
    exact sub_eq_zero.1 (norm_le_zero_iff.1 h2)
  · rw [LinearIsometryEquiv.norm_map, hn]
    exact LinearMap.mkContinuous_norm_le _ hC _
```

Fonksiyonelin genişletilmesi, Hahn-Banach teoremidir. Bir Hilbert uzayında görüntünün kapanışı ve ortogonal izdüşüm aynı işi görürdü.
:::
