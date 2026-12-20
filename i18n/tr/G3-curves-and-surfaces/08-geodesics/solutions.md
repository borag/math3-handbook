---
title: Çözümler
source: content/G3-curves-and-surfaces/08-geodesics/solutions.md
source_hash: "c210a8f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:geo-covariant
1. Düzlemin normali her noktada $(0, 0, 1)$'dir. $\mathbf{w}$ alanı $xy$ düzleminde yer alır, bu yüzden $\mathbf{w}'$ de orada yer alır ve normal kısmı sıfırdır. Böylece $D\mathbf{w}/dt = \mathbf{w}'$.
2. $\mathbf{x}_v$ alanında $a = 0$ ve $b = 1$ vardır. $v_0 = 0$ ekvatorunda @ex:geo-transport-latitude içindeki sistem $a' = \tan 0 = 0$ ve $b' = 0$ verir, bu yüzden $\mathbf{x}_v$ paraleldir. $v = \pi/4$ üzerinde $a' = \tan(\pi/4) = 1 \ne 0$ verir, bu yüzden $\mathbf{x}_v$ orada paralel değildir.
3. Vektör $-2\pi\sin v_0$ kadar döner. $2\pi\sin v_0 = \pi$ olduğunda, yani $v_0 = \pi/6$ enleminde, vektör kendisinin negatifi olur.
:::

::: answer chk:geo-geodesic-curvature
1. Çemberin ivmesi düzlemde yer alır, bu yüzden $k_n = 0$. Bu durumda $\kappa_g = \pm 1/r$ olur. Çember $(0, 0, 1)$ noktasından bakıldığında saat yönünün tersine dönüyorsa $+1/r$ alınır, çünkü o zaman $\mathbf{N} \times \mathbf{T}$ merkeze doğru gösterir.
2. Birim küre üzerindeki her eğri için $\lvert k_n \rvert = 1$ olur. @eq:geo-split gereğince $\kappa_g^2 = \kappa^2 - k_n^2 = 4 - 1 = 3$, yani $\lvert \kappa_g \rvert = \sqrt{3}$.
3. Burada $u = r$, $v = \theta$, $E = 1$ ve $G = r^2$ olur, harita normali de $(0, 0, 1)$'dir. Işınlar $u$-çizgileridir ve $E_v = 0$ olduğundan $\kappa_g = 0$ çıkar. Çemberler $v$-çizgileridir ve $\kappa_g = 2r/(2r^2) = 1/r$ olur.
:::

::: answer chk:geo-geodesics
1. Hayır. $2t$ hızı sabit değildir, bu yüzden @prop:geo-constant-speed gereğince bir jeodezik değildir. İzi ekvatordur, bu da $(\cos t, \sin t, 0)$ jeodeziğinin izidir.
2. $\Gamma^1_{22} = -r$ ve $\Gamma^2_{12} = 1/r$ ile denklemler $r'' - r\theta'^2 = 0$ ve $\theta'' + 2r'\theta'/r = 0$ olur. $r = \sqrt{1 + t^2}$ için $r' = t/r$ ve $r'' = (r^2 - t^2)/r^3 = 1/r^3$ elde ederiz. Ayrıca $\theta' = -1/(1 + t^2) = -1/r^2$, dolayısıyla $r\theta'^2 = 1/r^3 = r''$.
3. Hepsi. $(\cos t, \sin t, c)$ çemberinin ivmesi $-(\cos t, \sin t, 0)$'dır, bu silindire normaldir ve hızı $1$'dir.
:::

::: answer chk:geo-clairaut
1. Burada $r = \cos v$. Enlem en yüksek olduğu yerde $\theta = 0$'dır, yani $\cos v = 1/2$ ve $v = \pi/3$. Jeodezik, düzlemi ekvator düzlemiyle $\pi/3$ açı yapan bir büyük çemberdir.
2. Silindirde her noktada $r = 1$'dir, bu yüzden $\cos\theta$ sabittir. Bir jeodezik bütün paralelleri aynı açıyla keser, dolayısıyla bir çember, bir doğru ya da bir helistir.
3. Başlangıçta $r = A + R = 2.8$, bu yüzden $c = 2.8\cos\theta$. Jeodezik $r \ge \lvert c \rvert$ olan yerde kalır ve iç ekvatorda $r = A - R = 1.2$'dir. İç ekvatora ancak ve ancak $\lvert \cos\theta \rvert < 1.2/2.8 = 3/7$ ise ulaşır. $\lvert \cos\theta \rvert = 3/7$ için iç ekvatora teğet olurdu, bu da bir jeodeziktir. Bu yüzden teklik gereğince ona yalnızca gitgide yaklaşır.
:::

::: answer chk:geo-exponential
1. Düzlemin jeodezikleri $\mathbf{p} + t\mathbf{w}$ doğrularıdır, bu yüzden bütün $T_{\mathbf{p}}S$ üzerinde $\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$ olur. Jeodezik kutupsal koordinatlar $\mathbf{p}$ etrafındaki kutupsal koordinatlardır ve $G = \rho^2$.
2. @eq:geo-exp-sphere gereğince $\exp_{\mathbf{p}}(\pi/2, 0, 0) = \cos(\pi/2)\,\mathbf{p} + \sin(\pi/2)\,(1, 0, 0) = (1, 0, 0)$ ve $\exp_{\mathbf{p}}(2\pi, 0, 0) = \mathbf{p}$.
3. İki. $\mathbf{p}$ noktasından çıkan bir jeodezik bir helis, bir çember ya da bir doğrudur. Aynı yükseklikte bitmesi için çember olmalıdır ve çember boyunca iki yönde gidebilir.
:::

::: answer chk:geo-shortest
1. $d(\mathbf{p}, -\mathbf{p}) = \pi$. $\mathbf{p}$ ile $-\mathbf{p}$ arasındaki her yarım büyük çember en kısa eğridir, dolayısıyla $T_{\mathbf{p}}S$ içindeki her birim vektör için bir tane olmak üzere sonsuz sayıda vardır.
2. Uzunluk $1 + 2 = 3$ olur. Enerji $\frac12(1 + 4) = 5/2$'dir. Hız sabit olmadığından $L^2 = 9 < 2 \cdot 2 \cdot 5/2 = 10$ çıkar.
3. Uçlar hareket edebiliyorsa uzunluk, bir jeodezik boyunca bile, uçlarla birlikte değişir. İspatta kısmi integrasyon $a$ ve $b$ noktalarında $\langle \mathbf{W}, \boldsymbol{\alpha}' \rangle$ terimlerini verir ve bunlar yalnızca $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$ olduğunda sıfırlanır. Örneğin düzlemin bir doğru parçası, bir ucunu onun boyunca hareket ettirdiğimizde birinci mertebeden uzar.
:::

::: answer chk:geo-polar-curvature
1. $g_{\rho\rho} = -\sin\rho$ ve $K = 1$, yani $g_{\rho\rho} + Kg = 0$. Ayrıca $g(0) = 0$ ve $g_\rho(0) = 1$.
2. Burada $2\pi r = 0.628319$. @eq:geo-circumference gereğince $K(\mathbf{p}) \approx \frac{3}{\pi} \cdot \frac{0.628319 - 0.6280}{0.001} \approx 0.30$.
3. Burada $g = \rho + \rho^2$, yani $g_{\rho\rho} = 2$. Jeodezik kutupsal koordinatlarda @eq:geo-g-taylor gereğince $g_{\rho\rho}(0, \theta) = 0$ olmalıdır. Aynı şekilde @eq:geo-jacobi $K = -2/(\rho + \rho^2)$ verirdi ve bu $\mathbf{p}$ yakınında sınırlı değildir.
:::

::: answer chk:geo-numeric
1. Bir adım $\mathbf{f}$'nin dört değerini, yani sembollerin dört hesabını ister. @alg:geo-shooting algoritmasının bir yinelemesi, $\mathbf{w}$ ve $\mathbf{w} \pm \delta\mathbf{e}_j$ noktalarında beş jeodezik integre eder, bu yüzden $20n$ hesap gerekir.
2. @prop:geo-constant-speed gereğince bir jeodeziğin hızı sabittir. Kesin çözüm bilinmez, ama hesaplanan eğri boyunca hızın sapması integrasyonun hatasını gösterir. Yanlış bir sembol genellikle sabit hızı da bozar.
3. Bu durumda $\mathbf{F}(\mathbf{0}) = \mathbf{0}$ olur, bu yüzden yöntem hemen $\mathbf{w} = \mathbf{0}$ ve $0$ sapmayla durur. Jeodezik, $\mathbf{p}$ noktasındaki sabit eğridir.
:::

## Alıştırmalar

::: solution exr:geo-sphere-equations
1. Sıfır olmayan semboller $\Gamma^1_{12} = -\tan v$ ve $\Gamma^2_{11} = \sin v\cos v$'dir. Böylece @eq:geo-equations denklemi $u'' - 2\tan v\,u'v' = 0$ ve $v'' + \sin v\cos v\,u'^2 = 0$ olur.
2. $(t, 0)$ üzerinde $u'' = v'' = 0$ ve $\sin 0 = 0$'dır. $(u_0, t)$ üzerinde $u' = 0$ ve $v'' = 0$'dır. Her iki denklem de sağlanır.
3. $(u'\cos^2 v)' = \cos^2 v\,u'' - 2\sin v\cos v\,u'v' = \cos^2 v\,(u'' - 2\tan v\,u'v')$. Bu yüzden birinci denklem $u'\cos^2 v = \varphi^2 u'$ ifadesinin sabit olduğunu söyler. Bu, $\varphi = \cos v$ için @eq:geo-clairaut-integral ile verilen Clairaut bağıntısıdır.
:::

::: solution exr:geo-torus-kg
1. $\varphi = A + R\cos v$ olsun. Bu durumda $E = \varphi^2$, $G = R^2$ ve $E_v = -2R\varphi\sin v$. @eq:geo-kg-lines gereğince $\kappa_g = 2R\varphi\sin v_0/(2\varphi^2R) = \sin v_0/(A + R\cos v_0)$.
2. $\sin v_0 = 0$ olan paraleller: dış ekvator $v_0 = 0$ ve iç ekvator $v_0 = \pi$.
3. $\kappa = 1/(A + R\cos v_0)$, bu yüzden $k_n^2 = \kappa^2 - \kappa_g^2 = \cos^2 v_0/(A + R\cos v_0)^2$. Yani $\lvert k_n \rvert = \lvert \cos v_0 \rvert/(A + R\cos v_0)$. Paraleller simidin eğrilik çizgileridir ve bu, paraleller doğrultusundaki asli eğriliğin mutlak değeridir.
:::

::: solution exr:geo-cylinder-transport
1. $E = G = 1$ ve $F = 0$ sabittir, bu yüzden @prop:egr-christoffel-formulas gereğince bütün semboller sıfırdır. Doğrudan: $\mathbf{x}_{uu} = -(\cos u, \sin u, 0)$ normaldir ve $\mathbf{x}_{uz} = \mathbf{x}_{zz} = \mathbf{0}$.
2. Semboller sıfır olunca @eq:geo-transport-system $a' = b' = 0$ der. Yani bir alan ancak ve ancak bileşenleri sabitse paraleldir. Çember boyunca $\mathbf{x}_u$, $\mathbf{x}_z$ tabanı başlangıcına döner, bu yüzden her vektör kendisine döner.
3. Helis, teğeti $\mathbf{x}_u + \mathbf{x}_z$ olan, yani $a = b = 1$ olan $\mathbf{x}(t, t)$'dir. $\mathbf{x}_z$ alanında $a = 0$ ve $b = 1$'dir. İkisinin de bileşenleri sabittir, bu yüzden ikisi de paraleldir. Birinci olgu, helisin bir jeodezik olduğunu bir kez daha söyler.
:::

::: solution exr:geo-helix
1. $\boldsymbol{\gamma}(0) = \mathbf{p}$ olan bir $(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt)$ jeodeziğinde $z_0 = 0$ ve $u_0 \in 2\pi\mathbb{Z}$ olur, ve $u_0 = 0$ alabiliriz. Bu durumda $\boldsymbol{\gamma}(1) = \mathbf{q}$ koşulu $b = h$ ve $k \in \mathbb{Z}$ için $a = 2\pi k$ verir. Hız $\sqrt{a^2 + b^2}$'dir, dolayısıyla $L(\boldsymbol{\gamma}_k) = \sqrt{4\pi^2k^2 + h^2}$.
2. $\boldsymbol{\alpha} = (\cos u, \sin u, z)$ olsun, $u$ sürekli ve parçalı pürüzsüz olsun. Hızı $\sqrt{u'^2 + z'^2} \ge \lvert z' \rvert$'dir, bu yüzden $L(\boldsymbol{\alpha}) \ge \int \lvert z' \rvert \ge z(b) - z(a) = h$. $L(\boldsymbol{\gamma}_0) = h$ olduğundan $\boldsymbol{\gamma}_0$ doğru parçası en kısadır, diğerleri daha uzundur. Yani yalnızca $\boldsymbol{\gamma}_0$ en kısa eğridir.
3. Şimdi $a = (2k + 1)\pi$ ve uzunluklar $\sqrt{(2k + 1)^2\pi^2 + h^2}$'dir. En küçüğü, $k = 0$ ve $k = -1$ için $\sqrt{\pi^2 + h^2}$'dir. $\mathbf{p}$'den $\mathbf{q}'$'ye giden bir $\boldsymbol{\alpha}$ eğrisi için $(u, z)$ düzlem eğrisi, bir $m \in \mathbb{Z}$ ile $(0, 0)$ noktasından $((2m + 1)\pi, h)$ noktasına gider. Bu eğri $\boldsymbol{\alpha}$ ile aynı uzunluktadır, bu yüzden $L(\boldsymbol{\alpha}) \ge \sqrt{(2m + 1)^2\pi^2 + h^2} \ge \sqrt{\pi^2 + h^2}$. Eşitlik, $m \in \{0, -1\}$ olan bir doğru parçası ister, dolayısıyla iki helisin yarıları olan tam iki en kısa eğri vardır.
:::

::: solution exr:geo-holonomy
1. $\boldsymbol{\gamma}$ bir jeodezik olsun ve $\mathbf{w}$ onun boyunca paralel olsun. $\boldsymbol{\gamma}'$ ve $\mathbf{w}$ ikisi de paraleldir, bu yüzden @thm:geo-transport-isometry gereğince $\langle \mathbf{w}, \boldsymbol{\gamma}' \rangle$, $\lVert \mathbf{w} \rVert$ ve $\lVert \boldsymbol{\gamma}' \rVert$ sabittir. Dolayısıyla aralarındaki açı sabittir.
2. İlk $(\sin t, 0, \cos t)$ yayında $(1, 0, 0)$ vektörü $\mathbf{n}$'deki teğettir, bu yüzden birim teğet olarak kalır ve $\mathbf{a}$'ya $(0, 0, -1)$ olarak varır. İkinci $(\cos t, \sin t, 0)$ yayının $\mathbf{a}$'daki teğeti $(0, 1, 0)$'dır ve $(0, 0, -1)$ ona ortogonaldir. Madde 1 gereğince alan, teğete ortogonal bir birim vektör olarak kalır ve süreklilik gereğince $(0, 0, -1)$ olarak kalır, bu da ekvator boyunca küreye teğettir. Üçüncü $(0, \cos t, \sin t)$ yayında $(0, 0, -1)$ vektörü $\mathbf{b}$'deki teğetin negatifidir. Yani teğetin negatifi olarak kalır ve $\mathbf{n}$'de $-(0, -1, 0) = (0, 1, 0)$ olur.
3. $\pi/2$ kadar dönmüştür. Üçgen kürenin sekizde biridir, dolayısıyla alanı da $4\pi/8 = \pi/2$'dir. Bölüm 9, bunun bir rastlantı olmadığını gösterir.
:::

::: solution exr:geo-cone-clairaut
1. Burada $\varphi = v\sin\alpha$ ve $G = 1$, dolayısıyla @eq:geo-clairaut-integral denklemi $v\sin\alpha\cos\theta = v^2\sin^2\alpha\,u' = c$ olur. $c = 0$ ise her zaman $u' = 0$'dır ve jeodezik koninin doğrularından biridir. @exr:geo-clairaut-region alıştırmasının 1. maddesi gereğince, ya da $\lvert \cos\theta \rvert \le 1$ olduğundan, $v\sin\alpha \ge \lvert c \rvert$ elde ederiz.
2. $E\,du^2 = v^2\sin^2\alpha\,du^2 = v^2\,d\psi^2$ ve $G = 1$. Yani $(v, \psi) \mapsto (v\cos\psi, v\sin\psi)$ dönüşümü, bu soyut yüzeyden orijini çıkarılmış düzleme bir yerel izometridir. @prop:geo-isometry gereğince jeodezikleri jeodeziklere, yani doğrulara götürür. Koninin doğrularından biri olmayan bir jeodezik, orijinden geçmeyen bir doğruya gider. Kutupsal koordinatlarda böyle bir doğru $v\cos(\psi - \psi_0) = d$ olur; burada $d > 0$ doğrunun orijine uzaklığıdır ve onun boyunca $\psi - \psi_0$, $(-\pi/2, \pi/2)$ aralığını doldurur.
3. Jeodeziğin iki zamanı, aynı $v$'ye sahipse ve $u$ değerleri $k \ne 0$ için $2\pi k$ kadar farklıysa, koninin aynı noktasını verir. Eşit $v$, $\psi = \psi_0 \pm \delta$ demektir, bu yüzden $u$ değerleri $2\delta/\sin\alpha$ kadar farklıdır. Böylece jeodezik, bir $k \ge 1$ tam sayısı için $\delta = \pi k\sin\alpha < \pi/2$ olduğunda, yani $k < 1/(2\sin\alpha)$ olduğunda kendini keser. Böyle bir $k$ ancak ve ancak $\sin\alpha < 1/2$ ise vardır. Jeodezik, böyle her $k$ için bir kez kendini keser, yani $1 \le k < 1/(2\sin\alpha)$ olan tam sayı $k$ sayısı kadar.
:::

::: solution exr:geo-energy-length
1. $\lVert \boldsymbol{\alpha}' \rVert$ ve $1$ fonksiyonları için Cauchy-Schwarz eşitsizliğiyle $L^2 = \big( \int_a^b \lVert \boldsymbol{\alpha}' \rVert \cdot 1\,dt \big)^2 \le (b - a)\int_a^b \lVert \boldsymbol{\alpha}' \rVert^2\,dt = 2(b - a)\,\mathcal{E}$. Eşitlik ancak ve ancak $\lVert \boldsymbol{\alpha}' \rVert$, sonlu sayıdaki köşeler dışında $1$'in bir sabit katıysa geçerlidir.
2. $\tilde{\boldsymbol{\alpha}}$, $\boldsymbol{\alpha}$ eğrisinin $[a, b]$ üzerinde sabit hızlı yeniden parametrizasyonu olsun. Uzunluğu aynıdır, bu yüzden $\mathcal{E}(\tilde{\boldsymbol{\alpha}}) = L^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\alpha})$. $\boldsymbol{\alpha}$ en küçük enerjiye sahip olduğundan eşitlik geçerlidir ve madde 1 gereğince $\boldsymbol{\alpha}$'nın hızı sabittir. $\mathbf{p}$'den $\mathbf{q}$'ya giden, parçaları regüler olan her $\boldsymbol{\beta}$ eğrisi için $L(\boldsymbol{\alpha})^2 = 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha}) \le 2(b - a)\,\mathcal{E}(\tilde{\boldsymbol{\beta}}) = L(\boldsymbol{\beta})^2$.
3. Madde 2'deki her $\boldsymbol{\beta}$ eğrisi için, madde 1'i iki kez kullanarak $\mathcal{E}(\boldsymbol{\alpha}) = L(\boldsymbol{\alpha})^2/(2(b - a)) \le L(\boldsymbol{\beta})^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\beta})$ buluruz.
:::

::: solution exr:geo-half-plane
1. Semboller $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = -1/v$ ve $\Gamma^2_{22} = -1/v$'dir, diğer üçü sıfırdır. Böylece denklemler $u'' - 2u'v'/v = 0$ ve $v'' + (u'^2 - v'^2)/v = 0$ olur. $(u_0, e^t)$ için $u' = 0$ ve $v'' = e^t = v'^2/v$'dir. Hızı $\sqrt{v'^2/v^2} = 1$'dir.
2. $(u'/v^2)' = (u''v - 2u'v')/v^3 = (u'' - 2u'v'/v)/v^2 = 0$.
3. $s = 1/\cosh t$ olsun. Bu durumda $u' = Rs^2$, $v = Rs$ ve $v' = -Rs\tanh t$. $s^2 + \tanh^2 t = 1$ olduğundan hız $\sqrt{u'^2 + v'^2}/v = Rs\sqrt{s^2 + \tanh^2 t}/(Rs) = 1$'dir. Ayrıca $u'/v^2 = 1/R$ sabittir ve $u'' = -2Rs^2\tanh t = 2u'v'/v$. İkinci denklem için $v'' = Rs(\tanh^2 t - s^2)$, $u'^2/v = Rs^3$ ve $v'^2/v = Rs\tanh^2 t$ olur ve toplam sıfırdır. İz $(u - a)^2 + v^2 = R^2(\tanh^2 t + s^2) = R^2$'yi sağlar. Her $(u_0, v_0)$ noktasından ve her doğrultuda bu eğrilerden biri geçer. Dikey doğrultu yarım doğruyu, diğer her doğrultu ise merkezi, doğrultuya normal üzerinde $u$-ekseninde olan yarım çemberi verir. @thm:geo-existence içindeki teklik gereğince her jeodezik bunlardan birinin üzerinde ilerler.
:::

::: solution exr:geo-area-proof
1. $(0, r) \times (\theta_0, \theta_0 + 2\pi)$ üzerindeki $\mathbf{x}(\rho, \theta)$ kutupsal haritası, $\mathbf{p}$ noktası ve bir radyal jeodezik dışında diski örter. Alan elemanı $\sqrt{EG - F^2} = \sqrt{G} = g$'dir. Işın ve nokta, bir doğru parçasının pürüzsüz bir dönüşüm altındaki görüntüsüdür, bu yüzden alanları sıfırdır ve $A(r) = \int_0^{2\pi}\!\int_0^r g\,d\rho\,d\theta$.
2. @eq:geo-g-taylor gereğince $\int_0^r g\,d\rho = r^2/2 - K(\mathbf{p})r^4/24 + O(r^5)$, $\theta$'ya göre düzgün biçimde. $\theta$ üzerinden integre edince $A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})r^4 + O(r^5)$ elde ederiz. Ayrıca $g = \lVert \mathbf{x}_\theta \rVert$ olduğundan $A'(r) = \int_0^{2\pi} g(r, \theta)\,d\theta = C(r)$. Formülün türevi $2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3$'tür, bu da @eq:geo-circumference formülüdür.
3. $2\pi(1 - \cos r) = 2\pi(r^2/2 - r^4/24 + \dots) = \pi r^2 - \pi r^4/12 + \dots$, bu da $K = 1$ ile formüldür.
:::

::: solution exr:geo-clairaut-region
1. @eq:geo-clairaut-angle gereğince $\lvert c \rvert = \varphi\lvert \cos\theta \rvert \le \varphi$. Eşitlik ancak ve ancak $\cos\theta = \pm 1$ ise, yani $\boldsymbol{\gamma}'$, $\mathbf{x}_u$'ya paralelse geçerlidir.
2. Burada $\varphi = \cosh v$ ve $G = \sinh^2 v + 1 = \cosh^2 v$. Birim hız $\varphi^2u'^2 + Gv'^2 = 1$ verir ve $\varphi^2u'^2 = c^2/\varphi^2$'dir. Böylece $\lvert c \rvert < 1$ için $Gv'^2 = 1 - c^2/\cosh^2 v \ge 1 - c^2 > 0$. Bu durumda $v'$ hiç sıfırlanmaz ve $v$ monotondur, diyelim artandır. Katenoit $\mathbb{R}^3$ içinde kapalıdır, bu yüzden jeodezik her $t$ için tanımlıdır. $t \to \infty$ iken $v(t)$'nin sonlu bir $v_\infty$ limiti olsaydı, büyük $t$ için $v'^2 \ge (1 - c^2)/\cosh^2 v_\infty$ olurdu ve $v$ sınırsız büyürdü. Demek ki $v \to \infty$ ve aynı şekilde $t \to -\infty$ iken $v \to -\infty$.
3. $\lvert c \rvert > 1$ için madde 1 $\cosh v \ge \lvert c \rvert > 1$ verir, bu yüzden $v$ hiç sıfırlanmaz. Diyelim $v \ge v_1 > 0$, $\cosh v_1 = \lvert c \rvert$ olsun. @eq:geo-equations ve @eq:geo-revolution-symbols gereğince $v'' = (\varphi\varphi'/G)\,u'^2 - (G'/2G)\,v'^2$. $v' = 0$ olan yerde bu $\varphi\varphi'u'^2/G > 0$ olur, bu yüzden $v'$'nün her sıfırı $v$'nin kesin bir minimumudur. İki kesin minimum arasında bir maksimum gerekir, dolayısıyla $v'$'nün en fazla bir sıfırı vardır. $v'$'nün sıfırı olmasaydı, diyelim $v' < 0$, $v$ için $t \to \infty$ iken bir $v_\infty \ge v_1$ limiti olurdu. $v_\infty > v_1$ için madde 2'deki bağıntı $v'^2$'yi $0$'dan uzak tutar. $v_\infty = v_1$ için $v' \to 0$ ve büyük $t$ için $v'' \ge \delta > 0$ elde ederiz. İkisi de imkânsızdır. Yani $v'$ işaretini tek bir kez değiştirir: jeodezik uzaktan gelir, $v = v_1$ paralelinde bir kez döner ve geri gider. $\lvert c \rvert = 1$ için boyna değen bir jeodezik ona teğettir, yani boynun kendisidir ve bu bir jeodeziktir. $\lvert c \rvert = 1$ olan diğer her jeodezikte $v' \ne 0$'dır ve madde 2'deki gibi, bir ucunda boynun etrafında dolanarak boyna gitgide yaklaşır.
:::

::: solution exr:geo-sphere-shortest
1. $\mathbf{e} = (\boldsymbol{\alpha} - \cos\psi\,\mathbf{p})/\sin\psi$ vektörü her parçada pürüzsüzdür. Bu durumda $\boldsymbol{\alpha}' = \psi'(-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}) + \sin\psi\,\mathbf{e}'$. $\langle \mathbf{e}, \mathbf{e} \rangle = 1$ ve $\langle \mathbf{e}, \mathbf{p} \rangle = 0$ olduğundan $\langle \mathbf{e}', \mathbf{e} \rangle = \langle \mathbf{e}', \mathbf{p} \rangle = 0$ elde ederiz. Yani $\mathbf{e}'$, $-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}$ birim vektörüne ortogonaldir ve formül çıkar.
2. $t_0$, $\psi = 0$ olan son zaman olsun. $t_0$'dan sonra bir zamanda $\psi = \pi$ ise, ilk böyle zaman $t_1$ olsun. İkisinin arasında $0 < \psi < \pi$ ve madde 1 $L(\boldsymbol{\alpha}) \ge \int_{t_0}^{t_1} \lvert \psi' \rvert\,dt \ge \pi > r$ verir. Değilse $(t_0, b]$ üzerinde $0 < \psi < \pi$ ve $L(\boldsymbol{\alpha}) \ge \int_{t_0}^b \psi'\,dt = \psi(b) - \psi(t_0) = r$.
3. $L(\boldsymbol{\alpha}) = r$ ise madde 2'deki ikinci durum geçerlidir, $[a, t_0]$ üzerinde $\boldsymbol{\alpha} = \mathbf{p}$'dir ve $(t_0, b]$ üzerinde $\mathbf{e}' = \mathbf{0}$ ve $\psi' \ge 0$'dır. Yani $\mathbf{e}$ sabittir ve $\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$, $\mathbf{p}$ ve $\mathbf{e}$'den geçen büyük çember boyunca, $\psi$ $0$'dan $r$'ye artarak ilerler. Bu, $\mathbf{q}$'ya giden kısa yaydır. $r = \pi$ için aynı ispat $L \ge \pi$ verir, ama $\mathbf{q} = -\mathbf{p}$ olduğunda $\mathbf{e}$ vektörü belirlenmez ve her yarım büyük çember en kısa eğridir.
:::

::: solution exr:geo-clairaut1733
1. Oskülatör düzlem $\mathbf{T}$ ve $\mathbf{n}$ ile gerilir. $\mathbf{T}$'ye ortogonal olan $\mathbf{N}$ bu düzlemde yer alıyorsa $\mathbf{n} = \pm\mathbf{N}$ olur. Yani $\kappa\mathbf{n}$ normaldir ve @eq:geo-split $\kappa_g = 0$ verir. Birim hızla eğri, @prop:geo-constant-speed gereğince bir jeodeziktir.
2. Meridyen doğrultusu $\mathbf{x}_v$, $\mathbf{x}_u$'ya ortogonaldir. Bu yüzden $0 \le \theta \le \pi/2$ için meridyenle açı $\psi = \pi/2 - \theta$'dır ve $r\cos\theta = r\sin\psi$.
3. Burada $r = \varphi(v) = a\cos v$ ve $G = a^2\sin^2 v + b^2\cos^2 v$, yani $b^2 \le G \le a^2$. Başlangıçta $\theta = 0$, bu yüzden $c = a\cos v_0$. @exr:geo-clairaut-region alıştırmasının 1. maddesi gereğince $a\cos v \ge a\cos v_0$, yani $\lvert v \rvert \le v_0$. Semboller $u$'ya bağlı değildir ve $\lvert u' \rvert = c/r^2 \le 1/(a\cos v_0)$ ve $v'^2 \le 1/b^2$'dir, bu yüzden $(v, u', v')$ durumu kompakt bir kümede kalır. @thm:geo-existence teoreminin 3. maddesi gereğince, bu maddedeki $V$ komşuluklarından $\lvert v \rvert \le v_0$ bölgesini örten sonlu tanesi kullanılarak jeodezik her noktasından sabit bir süre uzatılabilir, dolayısıyla her $t$ için tanımlıdır. @eq:geo-turning gereğince $v''(0) = c^2\varphi'(v_0)/(\varphi^3 G) < 0$, çünkü $\varphi'(v_0) = -a\sin v_0 < 0$. Yani $(0, t_1]$ üzerinde $v' < 0$ olan ve $v_1 = v(t_1) < v_0$ olan bir $t_1 > 0$ vardır. $Gv'^2 = 1 - c^2/r^2 = 1 - \cos^2 v_0/\cos^2 v$ hız bağıntısı, $\lvert v \rvert < v_0$ iken $v' \ne 0$ olduğunu gösterir, bu yüzden $v > -v_0$ olduğu sürece $t_1$'den sonra $v' < 0$'dır. $\lvert v \rvert < v_0$ içinde kesin olarak yer alan $\lvert v \rvert \le v_1$ aralığında $m^2 = 1 - \cos^2 v_0/\cos^2 v_1 > 0$ ile $v'^2 \ge m^2/a^2$ çıkar. Yani $v$, $t_1$'den sonra $a v_1/m$ süre içinde $v_1$'den $0$'a düşer ve jeodezik ekvatora ulaşır. Orada $r = a$ ve $\cos\theta = a\cos v_0/a = \cos v_0$'dır, yani ekvatoru $v_0$ açısıyla keser.
:::

::: solution exr:geo-gauss1827
1. Bir normal komşuluk içinde $\mathbf{p}$'den çıkan radyal jeodezikler, @thm:geo-locally-shortest gereğince noktalarına giden en kısa eğrilerdir. $r$ uzunluğundaki uçları, $r$ yarıçaplı jeodezik çemberi oluşturur. @thm:geo-gauss-lemma gereğince jeodezik kutupsal koordinatlarda $F = 0$'dır, bu yüzden jeodezik çember her radyal jeodeziği dik açıyla keser.
2. Kosinüs teoremiyle $CB'^2 = BC^2 + BB'^2 - 2\,BC \cdot BB'\sin\omega = BC^2 + BC^2\sin^2\omega - 2BC^2\sin^2\omega = BC^2\cos^2\omega$. Böylece $AC + CB' = AB - BC + BC\cos\omega = AB' - BC(1 - \cos\omega)$, bu da en kısa çizgi olan $AB'$'den daha kısadır. Kesin olmayan adım $BB'C$ düzlem üçgenidir. Yüzeyde kenarları düzlem değerlerinden $BB'$'ye göre daha yüksek mertebeden terimlerle ayrılır, oysa $BC(1 - \cos\omega)$ kazancı, $BC = BB'/\sin\omega$ ve $\omega$ sabit olduğundan $BB'$'ye göre birinci mertebedendir.
3. Gauss'un $m$ fonksiyonu $g = \sqrt{G}$ fonksiyonudur ve formülü @eq:geo-jacobi denklemidir. $p = 0$'daki koşulları, @eq:geo-g-taylor ispatından $g(0, \theta) = 0$ ve $g_\rho(0, \theta) = 1$'dir. Bu durumda $\int_0^P k\,m\,dp = -\int_0^P m_{pp}\,dp = -(m_p(P, q) - m_p(0, q)) = 1 - m_p(P, q)$.
:::

::: solution exr:geo-bertrand1848
1. Radyal bir $\boldsymbol{\gamma}$ jeodeziğinde $\kappa_g = 0$'dır, bu yüzden @eq:geo-split gereğince $O$'da $\boldsymbol{\gamma}'' = k_n\mathbf{N}$ olur ve @eq:gmap-kn-second gereğince $k_n$ yalnızca doğrultuya bağlıdır. Taylor açılımıyla $\boldsymbol{\gamma}(s) = s\mathbf{T} + \frac{s^2}{2}k_n\mathbf{N} + \frac{s^3}{6}\boldsymbol{\gamma}'''(0) + O(s^4)$. Her zaman $\langle \boldsymbol{\gamma}'', \mathbf{T} \rangle = 0$ olduğundan $O$'da $\langle \boldsymbol{\gamma}''', \mathbf{T} \rangle = -\lVert \boldsymbol{\gamma}'' \rVert^2 = -k_n^2$. Yani izdüşüm, teğet düzlemde $\mathbf{b} \perp \mathbf{T}$ olmak üzere $(s - k_n^2s^3/6)\mathbf{T} + \mu s^3\mathbf{b} + O(s^4)$'tür. Uzunluğu $s - k_n^2s^3/6 + O(s^4)$'tür ve kutupsal açısı $\omega$'dan $O(s^2)$ kadar farklıdır, bu da $\rho$'yu yalnızca $s^5$ mertebesinde değiştirir.
2. Uzunluk $\int \sqrt{\rho^2 + \rho_\omega^2 + h_\omega^2}\,d\omega$'dır ve $\rho_\omega = O(s^3)$'tür, bu yüzden bu mertebeye kadar $\int (\rho + h_\omega^2/(2s))\,d\omega$ olur. $\int_0^{2\pi}\cos^4\omega\,d\omega = \int_0^{2\pi}\sin^4\omega\,d\omega = 3\pi/4$ ve $\int_0^{2\pi}\cos^2\omega\sin^2\omega\,d\omega = \pi/4$ ile $\int k_n^2\,d\omega = \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2$ elde ederiz. Ayrıca $\partial_\omega k_n = (k_2 - k_1)\sin 2\omega$ ve $\int (\partial_\omega k_n)^2\,d\omega = \pi(k_2 - k_1)^2$. Böylece uzunluk $2\pi s - \frac{s^3}{6}\big( \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2 \big) + \frac{\pi s^3}{8}(k_2 - k_1)^2 = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$ olur. Kareler sadeleşir ve yalnızca $k_1k_2 = K$ çarpımı kalır.
3. $2\pi s - 2\pi\sin s = \frac{\pi}{3}s^3 - \frac{\pi}{60}s^5 + O(s^7)$, bu yüzden tahmin $1 - s^2/20 + O(s^4)$'tür ve hatası $s^2/20 + O(s^4)$'tür.
:::

::: solution exr:geo-shooting-compute
1. $(1.5, 2.0 - 2\pi)$ hedefi için Newton yöntemi $9$ adımdan sonra $\mathbf{w} = (0.499762000, -5.219585790)$ noktasında, $6.8 \cdot 10^{-15}$ sapmayla durur. Bu jeodezik tüpün çevresini ters yönde dolanır ve uzunluğu $4.398259$'dur, yani testteki $3.346648$'den daha uzundur. $(1.5 - 2\pi, 2.0)$ hedefi için yöntem bu başlangıç tahmininden yakınsamaz: $20$ adımdan sonra sapma hâlâ $2.10$'dur. Tahmin, eksenin çevresini neredeyse tam dolanan bir jeodezik ister ve böyle bir aralıkta uç nokta $\mathbf{w}$'nin doğrusal bir fonksiyonundan çok uzaktır, bu yüzden Newton adımları sıçrar.
2. $n = 800$ için bulunan değere uzaklıklar şunlardır:

| $n$ | $25$ | $50$ | $100$ | $200$ | $400$ |
|---|---|---|---|---|---|
| $\mathbf{w}$ hatası | $2.35 \cdot 10^{-6}$ | $1.49 \cdot 10^{-7}$ | $9.34 \cdot 10^{-9}$ | $5.83 \cdot 10^{-10}$ | $3.43 \cdot 10^{-11}$ |

Oranlar $15.8$, $15.9$, $16.0$ ve $17.0$'dır. Runge-Kutta yönteminin mertebesi $4$'tür, bu yüzden uç noktanın hatası $h^4 = n^{-4}$ mertebesindedir ve hesaplanan $\mathbf{F}$'nin $\mathbf{w}$ kökü, $\mathbf{F}'$ tersinir olduğundan aynı mertebede kayar. Son oran, $n = 800$ için değerin kendi hatası ($2 \cdot 10^{-12}$ civarı) yüzünden sapar.
3. Jeodeziğin hızı $3.346648$'dir, bu yüzden birim hız için sabit $\varphi^2u'/\lVert \boldsymbol{\gamma}' \rVert = 1.570476$'dır. $401$ noktada $2 \cdot 10^{-11}$ kadar değişir ve hız $3 \cdot 10^{-11}$ kadar değişir.
:::

::: solution exr:geo-lean
Her iki örnekte de iç çarpımın türevi, `HasDerivAt.inner` ve `h` hipotezi gereğince sıfırdır. Sonra `is_const_of_deriv_eq_zero` sabit bir fonksiyon verir. Birinci örnekte sabit $\lVert \mathbf{v} \rVert^2$'dir ve `sq_eq_sq₀` karekökü alır. Aşağıdaki ispatlar Mathlib ile derlenir.

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (v t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hv x)
    have h' : inner ℝ (a x) (v x) = 0 := by rw [real_inner_comm]; exact h x
    simp only [h x, h', add_zero] at this
    exact this
  have hc : ∀ x y, inner ℝ (v x) (v x) = inner ℝ (v y) (v y) := by
    intro x y
    exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt)
      (fun x => (hd x).deriv) x y
  have h2 : ‖v s‖ ^ 2 = ‖v t‖ ^ 2 := by
    rw [← real_inner_self_eq_norm_sq, ← real_inner_self_eq_norm_sq]
    exact hc s t
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).1 h2

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (w t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hw x)
    rwa [add_comm, h x] at this
  exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt) (fun x => (hd x).deriv) s t
```
:::
