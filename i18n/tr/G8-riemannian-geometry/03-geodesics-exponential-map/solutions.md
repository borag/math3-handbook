---
title: "Çözümler"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/solutions.md
source_hash: "67e33c57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rgeo-opening
1. Yolun hızı sabittir ve yol düz bir doğrudur, dolayısıyla $\gamma'' = 0$'dır.
2. $c'' = 4\gamma''$ normaldir, dolayısıyla $c$ denklemi sağlar. $\gamma(t^2)$ eğrisi sağlamaz. İkinci türevinin teğet bileşeni $2\gamma'(t^2)$'dir.
3. Sabit hızlı bir çemberin ivmesi merkezine yönelir. Ekvator için bu, kürenin merkezidir, dolayısıyla ivme küreye normaldir. Öbür çemberler için ivmenin bir teğet bileşeni vardır.
:::

::: answer chk:rgeo-geodesics
1. $x \mapsto e^x$ dönüşümü, $\mathbb{R}$'nin metriğiyle $(0, \infty)$ üzerine bir izometridir. Dolayısıyla $x(t) = \log(at + b)$'dir ve $at + b > 0$ için tanımlıdır.
2. Hayır. İki hız vektörü farklı olabilir. @exr:rgeo-cone alıştırmasındaki, $\beta < \pi$ olan koni üzerinde bir jeodezik kendisini bir açıyla keser.
3. $\gamma_{3v}(t) = \gamma_v(3t)$ olduğundan $(-\frac13, 2)$ üzerinde.
:::

::: answer chk:rgeo-exp
1. $|v| = \pi$ için. Çemberin tamamı $-p$'ye gider. $|v| < \pi$ için türevin çarpanları $1$ ve $\sin|v|/|v| > 0$'dır.
2. $\varphi \circ \varphi$ de birim dönüşüm de $p$'yi sabit bırakır ve orada türevleri $1$'dir. Dolayısıyla @thm:rgeo-isometry-rigidity gereğince eşittirler.
3. Hayır. Boyutu $1$ olan bir bileşen tamamen jeodeziktir, dolayısıyla bir jeodeziktir. Bu çember ise jeodezik değildir.
:::

::: answer chk:rgeo-gauss
1. Burada $\exp_p v = p + v$'dir, dolayısıyla $A$ birim dönüşümdür.
2. @eq:rgeo-exp-sphere gereğince $|Aw|^2 = \sin^2(1) \, |w|^2 = 0.708 \, |w|^2$'dir. Dolayısıyla $A$, $v$ ile çarpımları korumasına karşın bir izometri değildir.
3. $\frac12$. $|v|, |w| < \frac12$ için $v - w$ farkı $1$'den kısadır, dolayısıyla kafesin sıfırdan farklı bir elemanı değildir. $(\pm\frac12, 0)$ vektörleri aynı noktayı verir.
:::

::: answer chk:rgeo-first-variation
1. $|\partial_t f|$ fonksiyonunun, $0$ olduğu yerde, genel olarak $s$'ye göre türevi yoktur. Formül ayrıca $\ell$'ye böler.
2. Uçlar, $V(a) = V(b)$ ile $\langle V(b), c'(b) \rangle - \langle V(a), c'(a) \rangle$ verir. Dolayısıyla kritik eğriler $c'(b) = c'(a)$ olan jeodeziklerdir: kapalı jeodezikler ve sabit eğriler.
3. $L = 1$ ve $E = \frac12 \int_0^1 4t^2 \, dt = \frac23$'tür. Dolayısıyla $L^2 = 1 \le 2E = \frac43$'tür. İki taraf farklıdır, çünkü hız sabit değildir.
:::

::: answer chk:rgeo-convex
1. Uzunluğu en çok $\pi$ olanlar. Daha uzun bir aralık karşılıklı iki nokta içerir ve bunların iki en kısa jeodeziği vardır.
2. Evet. Yuvar, $\mathbb{R}^2$'de yarıçapı $\frac14$ olan bir yuvarın görüntüsüdür. İki noktasının orada, uzaklıkları $\frac12 = \operatorname{inj}$'den küçük olan yükseltmeleri vardır ve yükseltmeler arasındaki doğru parçası yuvarın içindedir. Bunun görüntüsü biricik en kısa jeodeziktir.
3. $h(x) = \int_0^x \frac{d\tau}{1 - \tau^2} = \operatorname{artanh} x$.
:::

::: answer chk:rgeo-symmetry
1. Ötelemeler $\gamma'$'nün bileşenlerini verir. Çarpık simetrik $A$ ile $x \mapsto e^{tA} x$ dönmesi $\langle A\gamma, \gamma' \rangle$'yi, yani açısal momentumu verir.
2. $c = 3 \sin 30^\circ = 1.5$'tir ve $2 + \cos r = 1.5$, $r = \pm\frac{2\pi}{3}$ için geçerlidir.
3. $x + tv$ doğrularının görüntüleri. Tek parametreli alt gruplar $0$'dan geçen doğruların görüntüleridir.
:::

::: answer chk:rgeo-submersions
1. $F$'deki bileşeni sabit olanlar.
2. $t = 0$'dan $t = 2\pi$'ye olan yükseltme, kapalı jeodeziği iki kez dolanır. $t$ ve $t + \pi$'deki noktalar $\zeta$ ve $-\zeta$'dır ve bunlar aynı lifin üzerindedir.
3. $\frac{\pi}{2}$. @eq:rgeo-cpn gereğince $[z]$'den çıkan ve uzunluğu $s \in (\frac{\pi}{2}, \pi]$ olan bir jeodezik, öbür yönün $\pi - s$ uzunluğundan sonra ulaştığı bir noktada biter. Dolayısıyla hiçbir uzaklık $\frac{\pi}{2}$'den büyük değildir. @ex:rgeo-cpn gereğince $t < \frac{\pi}{2}$ olan $[\cos t \, z + \sin t \, w]$ noktalarının $[z]$'ye uzaklığı $t$'dir, dolayısıyla $[w]$'nin uzaklığı $\frac{\pi}{2}$'dir.
:::

::: answer chk:rgeo-computing
1. $|\gamma'|$ bir jeodezik boyunca sabittir. $(\dot{x}^1, \dot{x}^2)$'nin Öklid uzunluğu koordinatlara bağlıdır ve sabit değildir.
2. $2n + 1$ kez: türev için $2n$ kez ve yeni uç nokta için bir kez. İlk adım, ilk vektör için bir kez daha gerektirir.
3. $\exp_p v = p + v$'dir ve ilk adım tam olarak $v = q - p$ verir.
:::

## Alıştırmalar

::: solution exr:rgeo-cone
1. Dilimin bir jeodeziği düz bir doğrudur ve yapıştırılmış kenarların öbür tarafında devam eder. Koniyi düzlem üzerinde yuvarladığınızda jeodezik tek bir düz doğru olur. Tepeye çarpmıyorsa tepeye uzaklığı $\delta > 0$'dır. Tepeden bakıldığında doğru, karşılıklı iki yön arasındaki yönleri, yani uzunluğu $\pi$ olan bir açık aralığı kaplar.
2. Açıyı dikmenin ayağından ölçün. Doğrunun $\alpha_1 < \alpha_2$ açılarındaki noktaları ancak ve ancak tepeye uzaklıkları aynı ve bir $k \ge 1$ için $\alpha_2 - \alpha_1 = k\beta$ ise koninin aynı noktasıdır. Dolayısıyla $\alpha_2 = -\alpha_1 = k\beta/2$'dir ve bu, $\frac{\pi}{2}$'den küçük olmalıdır. Çift noktaların sayısı, $k\beta < 180^\circ$ olan $k \ge 1$'lerin sayısıdır. Bu, $\beta = 200^\circ$ için $0$, $90^\circ$ için $1$ ve $50^\circ$ için $3$'tür.
:::

::: solution exr:rgeo-half-circle
Bu jeodezik, merkezi $(m, 0)$ olan bir yarım çemberin bir yayıdır. $m^2 + 1 = (1 - m)^2 + 1$'den $m = \frac12$ ve $R = \frac{\sqrt5}{2}$ yarıçapını elde ederiz. Birim hızla yarım çember şudur:
$$ x = \tfrac12 + R \tanh t , \qquad y = \frac{R}{\cosh t} , $$
çünkü o zaman $x'^2 + y'^2 = R^2/\cosh^2 t = y^2$'dir. Uçlarda $\tanh t = \pm\frac{1}{\sqrt5}$'tir. Dolayısıyla uzunluk şudur:
$$ 2 \operatorname{artanh} \tfrac{1}{\sqrt5} = \log \frac{\sqrt5 + 1}{\sqrt5 - 1} = \log \frac{3 + \sqrt5}{2} = 0.9624 . $$
:::

::: solution exr:rgeo-parallels
$r$ sabit ve $\theta' = 1/f$ için @eq:rgeo-geodesic denklemlerinin birincisi $0 = f f' \theta'^2$'dir ve ikincisi sağlanır. Dolayısıyla çember ancak ve ancak $f'(r) = 0$ ise bir jeodeziktir. Simit üzerinde bunlar $r = 0$ dış ekvatoru ve $r = \pi$ iç ekvatorudur. Katenoit üzerinde $f' = r/\sqrt{1 + r^2}$'dir, dolayısıyla yalnızca $r = 0$ boynu jeodeziktir.
:::

::: solution exr:rgeo-product
Çarpım koordinatlarında metrik bir blok matristir ve her blok yalnızca kendi çarpanının koordinatlarına bağlıdır. @eq:lcc-christoffel gereğince karışık Christoffel sembolleri $0$'dır. Dolayısıyla @eq:rgeo-geodesic her çarpan için ayrı bir sistemdir.

$S^2 \times \mathbb{R}$'nin jeodezikleri, $\sigma$ sabit hızlı bir büyük çember ya da bir nokta olmak üzere $(\sigma(t), \alpha t + \beta)$'dır. Kapalı bir jeodezik için $\alpha = 0$'dır. Demek ki kapalı jeodezikler $S^2 \times \{\beta\}$ kürelerindeki büyük çemberlerdir.
:::

::: solution exr:rgeo-cylinder
1. $\mathbb{R}^2$'den silindire $(s, z) \mapsto (\rho \cos\frac{s}{\rho}, \rho \sin\frac{s}{\rho}, z)$ dönüşümü bir yerel izometridir. İki noktanın görüntüsü ancak ve ancak farkları $(2\pi\rho, 0)$'ın bir katı ise aynıdır. Dolayısıyla $\exp_p$, $T_pM$ üzerinde bir yerel difeomorfizmadır. $B_{\pi\rho}(0)$ üzerinde birebirdir, çünkü oradaki iki vektörün farkı $2\pi\rho$'dan küçüktür. $(\pm\pi\rho, 0)$ vektörleri aynı noktayı verir.
2. $\gamma$'nın hızı $\ell$ olsun. O zaman $|r'| \le \ell$'dir, dolayısıyla sınırlı bir sürede $r$ kompakt bir $J$ aralığında kalır. $J \times S^1$ üzerindeki $\ell$ uzunluklu vektörler kompakt bir kümedir. @prop:vff-escape gereğince jeodezik bütün zamanlar için tanımlıdır.

Bir dönmeyle $\theta = 0$ olsun ve $p = (r, 0)$, $q = (r, \pi)$ olsun. Yarım çember $d(p, q) \le \pi e^{-r}$ verir. $d(p, q) < \operatorname{inj}(p)$ olduğunu varsayalım. O zaman $p$'den $q$'ya yalnız bir en kısa jeodezik vardır. $\theta \mapsto -\theta$ izometrisi $p$'yi ve $q$'yu sabit bırakır, dolayısıyla bu jeodeziği aynı zamanlarla kendisine götürür. Demek ki jeodezik sabit noktalardan oluşur. Ama sabit noktaların kümesi, kesişmeyen $\theta = 0$ ve $\theta = \pi$ doğrularının birleşimidir. Bu bir çelişkidir, dolayısıyla $\operatorname{inj}(p) \le d(p, q) \le \pi e^{-r}$'dir.
:::

::: solution exr:rgeo-reparametrize
1. $\tau' > 0$ ile $c = \gamma \circ \tau$ ise $c' = \tau' \gamma'(\tau)$ ve $D_t c' = \tau'' \gamma'(\tau) = (\tau''/\tau') \, c'$'dür. Tersine, $D_t c' = \lambda c'$ olsun. Burada $\lambda = \langle D_t c', c' \rangle/|c'|^2$ pürüzsüzdür. $\tau$, $\tau'' = \lambda \tau'$ denkleminin $\tau' = e^{\int \lambda} > 0$ olan bir çözümü olsun. $\gamma = c \circ \tau^{-1}$ için $c' = \tau' \gamma'(\tau)$'dur, dolayısıyla
$$ \lambda c' = D_t c' = \tau'' \gamma'(\tau) + \tau'^2 (D_t \gamma')(\tau) = \lambda c' + \tau'^2 (D_t \gamma')(\tau) . $$
Demek ki $D_t \gamma' = 0$'dır.
2. @eq:lcc-half-plane-gamma gereğince $D_t c'$'nün iki bileşeni şudur:
$$ \ddot{x} - \frac{2 \dot{x} \dot{y}}{y} = -\cos t + 2 \cos t = \cos t , \qquad \ddot{y} + \frac{\dot{x}^2 - \dot{y}^2}{y} = -\sin t + \frac{\sin^2 t - \cos^2 t}{\sin t} = -\frac{\cos^2 t}{\sin t} . $$
$c' = (-\sin t, \cos t)$ ile bu, $\lambda = -\cot t$ için $\lambda c'$'dür.
:::

::: solution exr:rgeo-parallel-gradient
1. $(f \circ \gamma)' = \langle \operatorname{grad} f, \gamma' \rangle$, $\gamma$ boyunca sabittir, çünkü iki alan da paraleldir.
2. Koneksiyon metrik ve $M$ bağlantılı olduğundan $|\operatorname{grad} f|$ uzunluğu sabittir. Bu, $0$ değildir, dolayısıyla her yerde $df \ne 0$'dır ve her seviye kümesi, teğet uzayları $\ker df$ olan gömülü bir altmanifolddur. $\gamma$ bir seviye kümesinde başlıyorsa ve $df(\gamma'(0)) = 0$ ise 1\. madde gereğince $f \circ \gamma$ sabittir.
3. Kompakt bir $M$ üzerinde fonksiyonun bir maksimumu vardır ve orada $\operatorname{grad} f = 0$'dır. Gradyanın uzunluğu sabittir, dolayısıyla her yerde $0$'dır.
:::

::: solution exr:rgeo-nearest
1. @thm:rgeo-locally-shortest gereğince $p$'den $q$'ya, uzunluğu $d(p, q)$ olan bir jeodezik vardır. $p$'den $S$'nin bir $q'$ noktasına giden her eğrinin uzunluğu en az $d(p, q') \ge d(p, q)$'dur. Dolayısıyla jeodezik, $\{p\}$ altmanifoldundan $S$'ye giden bir en kısa eğridir. @cor:rgeo-perpendicular gereğince $S$'ye ortogonaldir.
2. $(0, 1)$'den $(x, x^2)$'ye uzaklığın karesi $x^2 + (x^2 - 1)^2 = x^4 - x^2 + 1$'dir. Türevi olan $4x^3 - 2x$, $x = 0$ ve $x = \pm\frac{1}{\sqrt2}$ için $0$'dır. Değerler $1$ ve $\frac34$'tür. Demek ki en yakın noktalar $(\pm\frac{1}{\sqrt2}, \frac12)$'dir ve uzaklık $\frac{\sqrt3}{2}$'dir. Üç sıfırın hepsi, parabolü dik açıyla kesen doğrular verir. $(0, 0)$'a giden doğru da bunu yapar, ama en kısa değildir.
:::

::: solution exr:rgeo-one-parameter
1. @prop:lcc-killing gereğince $v \mapsto \nabla_v X$ çarpık simetriktir. Her $Y$ alanı için
$$ \langle \nabla_X X, Y \rangle = -\langle \nabla_Y X, X \rangle = -\tfrac12 \, Y |X|^2 = 0 . $$
Demek ki $\nabla_X X = 0$'dır ve bir $\gamma$ integral eğrisi boyunca $D_t \gamma' = \nabla_X X = 0$'dır.
2. $X^L$'nin $x$'ten çıkan integral eğrisi $x \exp(tX)$'tir. Dolayısıyla akış, izometri olan $x \mapsto x \exp(tX)$ sağ ötelemelerinden oluşur. Demek ki $X^L$ bir Killing alanıdır. Sol ötelemeler izometri olduğundan uzunluğu sabittir. 1\. madde gereğince $g \exp(tX)$ eğrisi bir jeodeziktir. $t = 0$'daki hız vektörü $dL_g X$'tir.
:::

::: solution exr:rgeo-affine
$\varphi$ koneksiyonu koruduğundan $D_t$'yi ve paralel taşımayı da korur: $d\varphi_{c(b)} \circ P_c = P_{\varphi \circ c} \circ d\varphi_{c(a)}$. $q \in M$ olsun ve $c$, $p$'den $q$'ya giden bir eğri olsun. O zaman $d\varphi_q = P_{\varphi \circ c} \circ d\varphi_p \circ P_c^{-1}$'dir. Üç çarpanın hepsi iç çarpımı korur, dolayısıyla $d\varphi_q$ da korur. Demek ki $\varphi$ bir izometridir.

$\mathbb{R}^n$'nin $x \mapsto 2x$ dönüşümü koneksiyonu korur, çünkü bütün $\Gamma^k_{ij}$'ler $0$'dır. Bir izometri değildir.
:::

::: solution exr:rgeo-isometry-groups
$\varphi$ bir izometri olsun. Her durumda, bir $p$ noktasında $\psi(p) = \varphi(p)$ ve $d\psi_p = d\varphi_p$ olan, verilen biçimde bir $\psi$ dönüşümü ararız. O zaman @thm:rgeo-isometry-rigidity gereğince $\varphi = \psi$'dir.

1. $p = 0$, $A = d\varphi_0 \in \mathrm{O}(n)$ ve $b = \varphi(0)$ alın.
2. $e_1, \dots, e_n$, $T_pS^n$'nin ortonormal bir tabanı olsun. O zaman $p, e_1, \dots, e_n$ ve $\varphi(p), d\varphi(e_1), \dots, d\varphi(e_n)$, $\mathbb{R}^{n+1}$'in ortonormal tabanlarıdır. $\psi$, birincisini ikincisine götüren doğrusal dönüşüm olsun.
3. Aynı tabanlar için, Lorentz formuyla, $\langle p, p \rangle_* = -1$, $\langle e_i, e_j \rangle_* = \delta_{ij}$ ve $\langle p, e_i \rangle_* = 0$'dır ve görüntüleri için de böyledir. Dolayısıyla $\psi$ doğrusal dönüşümü formu korur. $\langle x, x \rangle_* = -1$ kümesini kendisine ve $\mathbb{H}^n$ kanadının bir noktasını bu kanada götürür. Kanat bağlantılıdır, dolayısıyla $\psi$ onu kendisine götürür.
:::

::: solution exr:rgeo-point-symmetry
1. $S^n$ üzerinde $s_p(x) = 2 \langle p, x \rangle p - x$ alın. $\mathbb{CP}^n$ üzerinde $p = [z]$, $|z| = 1$ ile, Hermitsel çarpım $\zeta$'ya göre doğrusal olmak üzere, $s_p([\zeta]) = [2 \langle z, \zeta \rangle_{\mathbb{C}} \, z - \zeta]$ alın. Bu dönüşüm $z$'nin doğrusu üzerinde $1$, tümleyeni üzerinde $-1$'dir, dolayısıyla üniterdir ve bir izometridir. İki durumda da $p$ sabittir. $p$'deki teğet vektörler $p$'ye, ya da $z$'ye, ortogonaldir ve negatiflerine gider. @thm:rgeo-isometry-rigidity gereğince böyle yalnız bir dönüşüm vardır.
2. $S^n$ üzerinde $\pm p$ noktaları; ikisinin de boyutu $0$'dır. $\mathbb{CP}^n$ üzerinde sabit noktalar, iki özuzaydan birinin içindeki doğrulardır: $p$ noktası ve boyutu $2n - 2$ olan $\{[\zeta] : \zeta \perp z\} \cong \mathbb{CP}^{n-1}$ kümesi. $n = 1$ için bu küme tek bir noktadır, küre üzerinde $p$'nin karşısındaki nokta.
3. $b < \infty$ ile $I_v = (a, b)$ olduğunu varsayalım. $2t_0 > b$ olan bir $t_0 \in (0, b)$ ve $s = s_{\gamma(t_0)}$ alın. $t \mapsto s(\gamma_v(2t_0 - t))$ eğrisi bir jeodeziktir. $t_0$'da $\gamma_v$ ile aynı noktası ve aynı hız vektörü vardır. Dolayısıyla ikisi birlikte bir jeodezik verir. Yeni eğri $2t_0 - t \in (a, b)$ için, dolayısıyla $t_0$'dan $2t_0 - a$'ya kadar bütün $t$'ler için tanımlıdır. $a < 0$ olduğundan bu, $b$'den büyüktür; bu bir çelişkidir. $a$ ucu için de aynısı geçerlidir.
:::

::: solution exr:rgeo-euler
1. @eq:lcc-koszul içinde sol değişmez alanların bütün iç çarpımları sabittir, dolayısıyla
$$ 2 \langle \nabla_X X, Y \rangle = \langle [X, X], Y \rangle - \langle [X, Y], X \rangle - \langle [X, Y], X \rangle = 2 \langle [Y, X], X \rangle . $$
2. $D_t \gamma' = \sum_i \omega_i' E_i + \sum_{i,j} \omega_i \omega_j \nabla_{E_i} E_j$'dir. Sabit tutulan bir zamanda ikinci toplam, bu katsayılarla $X = \sum \omega_i E_i$ sol değişmez alanı için $\nabla_X X$'tir. $[E_1, X] = \omega_2 E_3 - \omega_3 E_2$'dir. Dolayısıyla $D_t \gamma'$'nün $E_1$ ile çarpımı şudur:
$$ I_1 \omega_1' + \langle [E_1, X], X \rangle = I_1 \omega_1' + (I_3 - I_2) \, \omega_2 \omega_3 . $$
Bu, ancak ve ancak birinci denklem sağlanıyorsa $0$'dır. Öbür ikisi, indisler kaydırılarak aynıdır.
3. $\sum I_i \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( (I_2 - I_3) + (I_3 - I_1) + (I_1 - I_2) \big) = 0$'dır. Dolayısıyla hız sabittir. Ayrıca $\sum I_i^2 \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( I_1 (I_2 - I_3) + I_2 (I_3 - I_1) + I_3 (I_1 - I_2) \big) = 0$'dır. $\exp(tX)$ eğrisinin $\omega_i$'leri sabittir. Bu eğri ancak ve ancak $\omega_2 \omega_3 = \omega_3 \omega_1 = \omega_1 \omega_2 = 0$ ise, yani $X$ tek bir $E_i$'nin katı ise bir jeodeziktir. Eşit $I_i$'ler için metrik iki yanlı değişmezdir ve @prop:rgeo-lie-group içindeki gibi bütün $\exp(tX)$'ler jeodeziktir.
:::

::: solution exr:rgeo-distance
1. $x(t)$, $c(t)$'nin normal koordinatları olsun. @thm:rgeo-locally-shortest gereğince küçük $|t|$ için $d(p, c(t)) = |x(t)|$'dir. $x(0) = 0$ olduğundan $|x(t)|/|t| \to |x'(0)|$ olur. Koordinatlar için $p$'de $\partial_i = e_i$'dir, dolayısıyla bu $|v|$'dir. Demek ki $d$ bütün uzunlukları ve $\langle u, v \rangle = \frac14 (|u + v|^2 - |u - v|^2)$ ile bütün iç çarpımları verir.
2. Normal koordinatlarda $f = \frac12 |x|^2$'dir; bu pürüzsüzdür ve $p$'de $df = 0$'dır. $p$'de bütün $\Gamma^k_{ij}$'ler $0$'dır, dolayısıyla $\operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f = \delta_{ij} = g_{ij}(0)$'dır.
:::

::: solution exr:rgeo-ellipsoid-jacobi
1. Önce, noktalar elipsoidin üzerindedir: $\mu$'nün bir fonksiyonu olarak, basit kesirlere ayırmayla,
$$ \frac{(\mu - u)(\mu - v)}{(\mu - a)(\mu - b)(\mu - c)} = \frac{x^2/a}{\mu - a} + \frac{y^2/b}{\mu - b} + \frac{z^2/c}{\mu - c} , $$
$\mu$ ile çarpın ve $\mu \to \infty$ olsun: üç payın toplamı $1$'dir. $\partial_u \log x^2 = -1/(a - u)$'dan $\partial_u x = -\frac{x}{2(a - u)}$, $\partial_u y = \frac{y}{2(u - b)}$, $\partial_u z = \frac{z}{2(u - c)}$ ve $u$ yerine $v$ ile aynılarını elde ederiz. Dolayısıyla
$$ g_{uv} = \frac14 \Big( \frac{x^2}{(u - a)(v - a)} + \frac{y^2}{(u - b)(v - b)} + \frac{z^2}{(u - c)(v - c)} \Big) = \frac14 \sum_{a, b, c} \frac{a}{(a - b)(a - c)} = 0 . $$
Toplamda sırayla $a$'nın, $b$'nin ve $c$'nin terimleri vardır. Toplam $0$'dır, çünkü ortak payı $a(b - c) - b(a - c) + c(a - b) = 0$'dır. $g_{uu}$ için basit kesirleri $\mu$ ile çarpın. $\frac{\mu}{\mu - a} = 1 + \frac{a}{\mu - a}$ ile sağ taraf $1 + \sum \frac{x^2}{\mu - a}$ olur. $\mu = u$'daki türev $-\sum \frac{x^2}{(u - a)^2} = -4g_{uu}$'dur. Sol tarafta orada yalnızca $\mu - u$ çarpanının türevini almak gerekir ve bu türev şudur:
$$ \frac{u (u - v)}{(u - a)(u - b)(u - c)} . $$
Demek ki $g_{uu} = (u - v) A(u)$'dur. Aynı biçimde $g_{vv} = \frac{v(u - v)}{4(v - a)(v - b)(v - c)} = (u - v) B(v)$'dir.
2. $P = (u - v) A u'$ olsun. Eğri enerji için kritiktir, dolayısıyla $u$ için Euler-Lagrange denklemi şudur:
$$ P' = \tfrac12 \, \partial_u g(\gamma', \gamma') = \tfrac12 \big( A u'^2 + B v'^2 \big) + \tfrac12 (u - v) A'(u) \, u'^2 . $$
Şimdi $(u - v)^2 A u'^2 = P^2/A$'dır ve
$$ \Big( \frac{P^2}{A} \Big)' = 2(u - v) u' P' - (u - v)^2 A' u'^3 = u' \, (u - v)(A u'^2 + B v'^2) = u' . $$
Son adımda hız $1$'dir. Dolayısıyla $u - P^2/A = \kappa$ sabittir. Hız ayrıca $(u - v)^2 A u'^2 + (u - v)^2 B v'^2 = u - v$ verir. $(u - v)^2 B v'^2 = \kappa - v$'yi elde etmek için $u - \kappa$'yı çıkarın.
3. 2\. madde gereğince $\sqrt{A} \, |u'| = \sqrt{u - \kappa}/(u - v)$ ve $\sqrt{B} \, |v'| = \sqrt{\kappa - v}/(u - v)$'dir. $\gamma$ boyunca, $u' \ne 0$ ve $v' \ne 0$ olan yerde, birincisini $\sqrt{u - \kappa}$'ya, ikincisini $\sqrt{\kappa - v}$'ye bölün. O zaman iki sağ taraf da $1/(u - v)$'dir. Demek ki $\int \sqrt{A/(u - \kappa)} \, du \mp \int \sqrt{B/(\kappa - v)} \, dv$, $\gamma$'nın $u'$ ile $v'$'nün işaretlerini koruduğu her parçası üzerinde sabittir. Bu, eğrinin bir değişkenli iki integralle verilen bir denklemidir.
:::

::: solution exr:rgeo-all-closed
1. Kutuplardan uzakta $g$ pürüzsüz ve pozitiftir, çünkü $1 + h > 0$'dır. $r = 0$'ın yakınında düzlemin kutupsal koordinatlarını kullanın. $g = dr^2 + \sin^2 r \, d\theta^2 + (2h + h^2) \, dr^2$'dir. İlk iki terim yuvarlak metriktir. $h(\cos r)$ sayısı, $r^2$'nin $r = 0$'da sıfır olan pürüzsüz bir fonksiyonudur. Dolayısıyla pürüzsüz bir $k$ ile $2h + h^2 = r^2 k(r^2)$'dir ve $r^2 k \, dr^2 = k(r^2)(x \, dx + y \, dy)^2$ pürüzsüzdür. $h(-1) = -h(1) = 0$ olduğundan $r = \pi$'de de aynısı geçerlidir.
2. $\partial_\theta$ alanı bir Killing alanıdır, dolayısıyla @prop:rgeo-killing-clairaut gereğince $c$ sabittir. Hız $(1 + h)^2 r'^2 = 1 - c^2/\sin^2 r$ verir. $ds = (1 + h) \, dr$ olan yeni $s$ koordinatıyla bu, $f = \sin r$ ile @ex:rgeo-revolution örneğidir. Dolayısıyla $r$, $\sin r_0 = |c|$ olmak üzere $r_0$ ile $\pi - r_0$ arasında inip çıkar.
3. $r$'nin arttığı bir parça üzerinde $dt = \frac{(1 + h) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr$'dir. Dolayısıyla uzunluk ve $\theta$'nın değişimi şunlardır:
$$ \int_{r_0}^{\pi - r_0} \frac{(1 + h(\cos r)) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr , \qquad \int_{r_0}^{\pi - r_0} \frac{c \, (1 + h(\cos r))}{\sin r \sqrt{\sin^2 r - c^2}} \, dr . $$
$h$'li terimler $0$'dır, çünkü $r \mapsto \pi - r$ altında $h(\cos r)$ işaret değiştirir. Dolayısıyla iki integral de $h = 0$ için olanla aynıdır. Yuvarlak küre üzerinde bunlar $\pi$ ve $\pm\pi$'dir, yani bir büyük çemberin yarısı. Bir sonraki minimumdan sonra uzunluk $2\pi$'dir ve $\theta$, $\pm 2\pi$ kadar değişmiştir, dolayısıyla jeodezik kapalıdır. $c = 0$ için jeodezik, uzunluğu $2 \int_0^\pi (1 + h) \, dr = 2\pi$ olan bir meridyen çiftidir. $|c| = 1$ için ekvatordur.
4. $s$ koordinatında eğrilik, $f_s = \cos r/(1 + h)$ ile $K = -f_{ss}/f$'dir. Bu şunu verir:
$$ K = \frac{1 + h(x) - x h'(x)}{(1 + h(x))^3} , \qquad x = \cos r . $$
Ekvatorda $x = 0$ ve $K = 1$'dir. $x = 1$ kutbunda $h = 0$ ve $h' = -1$'dir, dolayısıyla $K = 2$'dir. $x = -1$'de $K = 0$ elde ederiz. Eğrilik sabit değildir, dolayısıyla küre yuvarlak değildir.
:::

::: solution exr:rgeo-twenty-pairs
1. Program şu uzunlukları bulur. `TestTwentyPairs`'in normal çalıştırılması $1$ ve $6$ numaralı ikilileri kontrol eder, `GEODESICS_ALL=1` ile ise yirmisini de kontrol eder.

| İkililer | 1\. | 2\. | 3\. | 4\. | 5\. |
| --- | --- | --- | --- | --- | --- |
| $1$-$5$ | $0.5638$ | $3.2154$ | $1.9075$ | $0.6881$ | $2.7925$ |
| $6$-$10$ | $1.5209$ | $0.5097$ | $2.9307$ | $1.4095$ | $3.6594$ |
| $11$-$15$ | $1.9337$ | $0.9761$ | $3.3523$ | $2.3852$ | $1.5979$ |
| $16$-$20$ | $3.1721$ | $2.0668$ | $0.5803$ | $3.1843$ | $1.8386$ |

$\theta$ ve $\theta - 2\pi$ koordinatları aynı noktaya aittir. Koordinatlardaki Newton yöntemi bunlardan birini arar, dolayısıyla programın elipsoidi iki taraftan da dolaşabilmesi için ikisi de gerekir. Yirmi durumun hepsinde, bulduğu en kısa jeodezik $\theta$'ya gider.

2. Bulduğu eğri, adımların hatası farkıyla, bir jeodeziktir, dolayısıyla uzunluğu $d(p, q)$ için bir üst sınırdır. Yirmi durumun hepsinde bu eğri, koordinatlardaki düz doğru parçasının görüntüsünden daha kısadır. Program, başka hiçbir jeodeziğin daha kısa olmadığını ispatlamaz. $1$, $6$, $11$ ve $16$ numaralı ikililer için $24$ yönde başlangıçlar aynı uzunlukları verir. Bu bir kanıttır, bir ispat değildir.
:::

::: solution exr:rgeo-lean
$|v|^2$'nin türevi $2 \langle v, a \rangle = 0$'dır, dolayısıyla $|v|^2$ sabittir. Sonra kökleri karşılaştırın.

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  have hd : ∀ s, HasDerivAt (fun s => ‖v s‖ ^ 2) 0 s := fun s => by
    simpa [h s] using (hv s).norm_sq
  have e : ‖v t‖ ^ 2 = ‖v 0‖ ^ 2 :=
    is_const_of_deriv_eq_zero (fun s => (hd s).differentiableAt) (fun s => (hd s).deriv) t 0
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).mp e
```
:::
