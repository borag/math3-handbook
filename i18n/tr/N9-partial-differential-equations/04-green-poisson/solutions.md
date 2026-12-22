---
title: "Çözümler"
source: content/N9-partial-differential-equations/04-green-poisson/solutions.md
source_hash: "496ef2ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pgn-opening
1. $n(n - 2)\omega_n = 4 \cdot 2 \cdot \frac{\pi^2}{2} = 4\pi^2$, dolayısıyla $\Phi(x) = \frac{1}{4\pi^2 |x|^2}$'dir.
2. Küçük kürenin alanının büyüklüğü $\varepsilon^{n-1}$ mertebesindedir. Adım 2'de integrantın büyüklüğü $\Phi$'ninkidir, yani $\varepsilon^{2-n}$'dir (ya da $|\log\varepsilon|$'dur) ve çarpım $0$'a yakınsar. Adım 4'te büyüklüğü $\nabla\Phi$'ninkidir, yani $\varepsilon^{1-n}$'dir ve çarpım $0$'a yakınsamaz.
3. Her yük, yuvarın neresinde olursa olsun, kendi büyüklüğünü ekler. Akı $2 - 1 = 1$'dir.
:::

::: answer chk:pgn-representation
1. $v = 1$ ile $\int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS$ elde ederiz. Demek ki $-\int_U f \, dx = \int_{\partial U} h \, dS$'dir: $U$'da üretilen ısı sınırdan çıkar.
2. Küre üzerinde $\Phi(y - x)$ bir $c$ sabitidir ve $\int \partial_\nu u \, dS = \int_{B(x, r)} \Delta u \, dy = 0$'dır. Ayrıca $-\partial_\nu\Phi = \frac{1}{n\omega_n r^{n-1}}$'dir. Demek ki @eq:pgn-representation, $u(x)$'in, $u$'nun küre üzerindeki ortalaması olduğunu söyler.
3. $G_2 \ge G_1$'dir. $y$'nin fonksiyonu olarak $G_2 - G_1$, iki $h_x$ fonksiyonunun farkıdır. Demek ki $U_1$ üzerinde harmonik ve $\bar U_1$ üzerinde süreklidir. $\partial U_1$ üzerinde $G_2 \ge 0$'a eşittir. Maksimum ilkesi $U_1$ üzerinde $G_2 - G_1 \ge 0$ verir.
:::

::: answer chk:pgn-half-space
1. Yoğunluk $-P(x, y) = -\frac{2a}{4\pi|x - y|^3}$'tür. Büyüklüğü, düzlemin yükün altındaki, $|x - y| = a$ olan noktasında en büyüktür. Orada yoğunluk $-\frac{1}{2\pi a^2}$'dir.
2. $\frac1\pi \int_{-x_2}^{x_2} \frac{x_2}{y^2 + x_2^2} \, dy = \frac2\pi \arctan 1 = \frac12$.
3. $\varepsilon > 0$ olsun ve $|y| \ge A$ için $|g(y)| \le \varepsilon$ olan bir $A$ seçin. Kütle $1$ olduğundan integralin $|y| \ge A$ üzerindeki parçası en çok $\varepsilon$'dur. $x = (0, x_n)$ için $P(x, y) \le \frac{2}{n\omega_n x_n^{n-1}}$'dir. Demek ki $|y| < A$ üzerindeki parça, $x_n \to \infty$ iken $0$'a yakınsar.
:::

::: answer chk:pgn-ball
1. $\tilde x = (0, 0, 2)$'dir ve oran $|x| = \frac12$ olmalıdır. Kuzey kutbu için uzaklıklar $\frac12$ ve $1$'dir. $(1, 0, 0)$ için $\frac{\sqrt5}{2}$ ve $\sqrt5$'tir.
2. Adım 4'te. Çekirdeğin, $x_0$'ın yakınında olmayan bütün $y$ noktalarında $0$'a yakınsamasını sağlar. Adım 1'de de gerekir, çünkü $|x - y|^{-n}$ tek başına harmonik değildir.
3. $x_1$'dir. $x_1$ fonksiyonu, sınır değerleri $y_1$ olan bir harmonik fonksiyondur ve çözüm biriciktir.
:::

::: answer chk:pgn-consequences
1. $R = 2$ ve $\rho = 1$ ile @eq:pgn-harnack gereğince $\frac29$ ile $6$ arasındadır.
2. @prop:pgn-reflection gereğince $v$, $\mathbb{R}^n$ üzerinde $|V(x)| \le 1 + |x|$ olan bir $V$ harmonik fonksiyonuna genişler. @cor:plp-liouville sonucunun 2. maddesi gereğince bu afindir. $x_n = 0$ düzlemi üzerinde $0$'dır, dolayısıyla $|c| \le 1$ olan bir $c$ sabitiyle $v = c \, x_n$'dir.
3. $x_3$'ün Kelvin dönüşümü $\frac{x_3}{|x|^3}$'tür. $|x| = 1$ için doğru değerleri alır ve $0$'a yakınsar.
:::

::: answer chk:pgn-perron
1. Adım 1'de maksimum, $v_k$ dizisini artan yapar. Adım 2'de, $S_g$'nin hem $V_k$'nin hem $w$'nin üstünde olan bir üyesini verir.
2. Harmonik fonksiyonlar afin fonksiyonlardır, alt harmonik fonksiyonlar dışbükey fonksiyonlardır. $v(0) \le g(0)$ ve $v(1) \le g(1)$ olan en büyük dışbükey fonksiyon $u_g(x) = (1 - x) g(0) + x \, g(1)$ kirişidir.
3. $B(0, 1)$ yuvarı kabukla kesişmez ve $x_0$ onun sınırındadır. Demek ki $a = 0$ ve $R = 1$ bir seçimdir.
:::

::: answer chk:pgn-irregular
1. Yine $0$'dır. Maksimum ilkesi gereğince $u_g \le 0$'dır. $\varepsilon > 0$ için, $0$'daki değeri $-1$ olan $\max\big( {-1}, -\varepsilon ( \frac{1}{|x|} - 1 ) \big)$ fonksiyonu $S_g$'ye aittir. $\varepsilon \to 0$ için her $x \in U$'da $0$'a yakınsar.
2. Evet, $0$ sabiti. Örnek, her $v \in S_g$'nin $U$ üzerinde, süreklilik gereğince $0$ noktasında da, en çok $0$ olduğunu gösterir.
3. $0 \le t < 1$ olan $t e_1$ noktaları düzenli değildir: böyle bir noktanın yakınında $U$'nun tümleyeni doğru parçasının bir parçasıdır, dolayısıyla serinin ileri terimlerinin hepsi $0$'dır. $e_1$ ucu birim küre üzerindedir. Orada $U$'nun bir dış yuvarı vardır ve nokta düzenlidir.
:::

::: answer chk:pgn-computing
1. Kesin sonuç $1$'dir. Demek ki kural, küreye yakın olduğu bundan anlaşılan bu $x$ için fazlasıyla kabadır. Bu $x$ ve $m$ için bütün sonuçlar işe yaramaz.
2. Bir yükün bulunduğu yerde $\Phi(x - s_j)$ sonsuzdur, dolayısıyla $v$, $U$ üzerinde harmonik ve $\bar U$ üzerinde sürekli olmazdı. O zaman maksimum ilkesi $v - u$'ya uygulanamaz.
3. Maksimum $\partial U$'nun tamamı üzerinden alındıysa merkezdeki hata en çok $2 \cdot 10^{-6}$'dır. Çok sayıda nokta üzerinden alınan bir maksimum bunu yalnızca akla yatkın kılar.
:::

::: answer chk:pgn-p4-link
1. Olasılık, $|x| = 1$ için $1$ ve $|x| = 2$ için $0$ olan harmonik fonksiyondur. Bu, $\frac{2}{|x|} - 1$'dir.
2. $\int G(x, y) \, dy$'dir, dolayısıyla yuvar üzerinde $-\Delta u = 1$ ve küre üzerinde $u = 0$'dır. Buradan $u = \frac16 (1 - |x|^2)$ ve $u(0) = \frac16$'dır.
:::

## Alıştırmalar

::: solution exr:pgn-harmonic
$\delta_{ij}$, $i = j$ için $1$, değilse $0$ olsun. $\partial_i \Phi = -\frac{1}{n\omega_n} x_i |x|^{-n}$ ve $\partial_j |x|^{-n} = -n x_j |x|^{-n-2}$'den şunu elde ederiz:
$$ \partial_j \partial_i \Phi(x) = -\frac{1}{n\omega_n} \Big( \frac{\delta_{ij}}{|x|^n} - \frac{n x_i x_j}{|x|^{n+2}} \Big) . $$
$j = i$ koyun ve toplayın. $\delta_{ii}$'lerin toplamı $n$, $x_i^2$'lerin toplamı $|x|^2$'dir. Demek ki $\Delta\Phi = -\frac{1}{n\omega_n} \big( n|x|^{-n} - n|x|^{-n} \big) = 0$'dır.
:::

::: solution exr:pgn-cube-flux
Küre üzerinde $\nabla\Phi \cdot \frac{x}{r} = -\frac{1}{n\omega_n r^{n-1}}$'dir ve alan $n\omega_n r^{n-1}$'dir. Çarpım $-1$'dir.

Küpten $\bar B(0, \frac12)$ yuvarını çıkarın. Kalan üzerinde $\nabla\Phi$'nin diverjansı $0$'dır. Diverjans teoremi gereğince küpten dışarıya akı, küreden dışarıya akıya eşittir, dolayısıyla $-1$'dir. $\Phi$'yi değiştirmeyen dönmeler ve yansımalar altı yüzü birbirine götürür. Demek ki bir yüzden dışarıya akı $-\frac16$'dır.
:::

::: solution exr:pgn-quarter-plane
1. $y_2 = 0$ için $y$ noktasının $(a, b)$ ve $(a, -b)$'ye uzaklıkları eşittir; $(-a, b)$ ve $(-a, -b)$'ye uzaklıkları da eşittir. Demek ki oran $1$, logaritma $0$'dır. $y_1 = 0$ için çiftler $(a, b), (-a, b)$ ve $(a, -b), (-a, -b)$'dir.
2. $\theta$ kutupsal açısı, logaritmanın sanal kısmı olarak, çeyrek düzlem üzerinde harmoniktir. $x_2 = 0$ kenarında $0$, $x_1 = 0$ kenarında $\frac\pi2$'dir. Demek ki $u = 1 - \frac{2\theta}{\pi}$ sınırlıdır ve doğru değerleri alır. $(\sqrt3, 1)$'de açı $\frac\pi6$'dır ve $u = \frac23$'tür.
:::

::: solution exr:pgn-center
$K(0, y) = \frac{r^2}{n\omega_n r \cdot r^n} = \frac{1}{n\omega_n r^{n-1}}$'dir; bu, $1$ bölü kürenin alanıdır. Demek ki $x = 0$'da Poisson formülü ortalama değer özelliğidir. $x \ne 0$ ise $|x - y|$, $y$'ye bağlıdır, dolayısıyla $K(x, y)$ de bağlıdır. Demek ki bu özellik yalnızca $x = 0$'da vardır.
:::

::: solution exr:pgn-shell
@ex:pgn-uniform-ball örneğindeki gibi, $s$ yarıçaplı ince kabuk $\frac{s^2}{\max(s, |x|)} \, ds$ ekler. $\rho = |x|$ ile:

- $\rho \le a$ için $u = \int_a^b s \, ds = \frac{b^2 - a^2}{2}$.
- $a \le \rho \le b$ için $u = \int_a^\rho \frac{s^2}{\rho} \, ds + \int_\rho^b s \, ds = \frac{b^2}{2} - \frac{\rho^2}{6} - \frac{a^3}{3\rho}$.
- $\rho \ge b$ için $u = \int_a^b \frac{s^2}{\rho} \, ds = \frac{b^3 - a^3}{3\rho}$.

Potansiyel boşlukta sabittir, dolayısıyla alan orada $0$'dır. İki yarıçap arasında alan $-u' = \frac{\rho}{3} - \frac{a^3}{3\rho^2}$'dir ve artar. Dışarıda $\frac{b^3 - a^3}{3\rho^2}$'dir ve azalır. Demek ki en şiddetli olduğu yer, $\rho = b$ dış yüzeyidir.
:::

::: solution exr:pgn-symmetry
*Madde 1.* Her $x$ için $h_x$ fonksiyonu bir Dirichlet problemini çözer ve @cor:plp-uniqueness gereğince yalnızca bir çözüm vardır.

*Madde 2.* Bir $x$ alın, sabit kalsın ve $v(y) = G(x, y)$ yazın. $y \to x$ iken $\Phi(y - x) \to \infty$ olur ve $h_x$ sınırlıdır, dolayısıyla $v \to \infty$ olur. Buradan, küçük $\varepsilon$ için $\bar B(x, \varepsilon) \setminus \{x\}$ üzerinde $v > 0$'dır. $U \setminus \bar B(x, \varepsilon)$ üzerinde $v$ fonksiyonu harmoniktir. Kapanış üzerinde süreklidir ve sınırda $0$ ya da pozitiftir. Maksimum ilkesi $v \ge 0$ verir.

Şimdi $U$ bağlantılı olsun. O zaman $n \ge 2$ olduğundan $U \setminus \{x\}$ de bağlantılıdır. $U$'daki bir $y \ne x$ için $v(y) = 0$ olduğunu varsayalım. O zaman $v \ge 0$ harmonik fonksiyonunun $y$'de bir minimumu vardır. $-v$ için @thm:plp-strong-maximum gereğince $U \setminus \{x\}$ üzerinde $0$'dır. Ama $x$'in yakınında $v > 0$'dır.

*Madde 3.* $x \ne y$, $v = G(x, \cdot)$ ve $w = G(y, \cdot)$ olsun. $\varepsilon$, $x$ ve $y$ çevresindeki $\varepsilon$ yarıçaplı kapalı yuvarlar ayrık olacak ve $U$ içinde kalacak kadar küçük olsun. $V_\varepsilon$, bu yuvarları çıkarılmış $U$ olsun. $\bar V_\varepsilon$'un yakınında iki fonksiyon da $C^2$ sınıfındandır ve $V_\varepsilon$ üzerinde harmoniktirler. $\partial U$ üzerinde ikisi de $0$'dır. Demek ki $V_\varepsilon$ üzerindeki ikinci özdeşlik şudur:
$$ 0 = \int_{\partial B(x, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS + \int_{\partial B(y, \varepsilon)} (v \, \partial_\nu w - w \, \partial_\nu v) \, dS , $$
burada $\nu$ yuvarların içine doğrudur. $x$'in yakınında $w$ fonksiyonu $C^2$ sınıfındandır ve $v = \Phi(\cdot - x) - h_x$'tir. @thm:pgn-representation teoreminin ispatının 2. adımındaki gibi, $\varepsilon \to 0$ iken birinci integral $-w(x)$'e yakınsar. $h_x$'li parça, integrantı sınırlı olduğundan $0$'a yakınsar. İkinci küre üzerinde $v$ ve $w$ rollerini değiştirir ve integral $+v(y)$'ye yakınsar. Demek ki $v(y) = w(x)$'tir, yani $G(x, y) = G(y, x)$'tir.
:::

::: solution exr:pgn-harnack-three
Önce $u$, kapalı yuvarın çevresindeki bir açık küme üzerinde harmonik olsun. $|x| = \frac12$ ve $|y| = 1$ için uzaklık $\frac12$ ile $\frac32$ arasındadır. Demek ki şu geçerlidir:
$$ 4\pi K(x, y) = \frac{3/4}{|x - y|^3} \quad \text{şu iki sayının arasındadır:} \quad \frac{3/4}{27/8} = \frac29 \quad \text{ve} \quad \frac{3/4}{1/8} = 6 . $$
$u(y) \ge 0$ ile çarpın ve küre üzerindeki ortalamayı alın; bu ortalama, $1$ çarpanı için $u(0)$'dır. Genel durumda, ispatı daha küçük yuvarlar ve bir limit kullanan @prop:pgn-harnack önermesini uygulayın.

$u(x) = \frac{1 - |x|^2}{|x - e_1|^3}$ olsun; bu, $4\pi K(x, e_1)$'dir. Pozitif ve harmoniktir; $u(0) = 1$'dir. $\frac12 e_1$'de $\frac{3/4}{1/8} = 6$, $-\frac12 e_1$'de $\frac{3/4}{27/8} = \frac29$'dur.
:::

::: solution exr:pgn-half-ball
1. $|y| = 1$, $y_n \ge 0$ için $g(y) = u(y)$, $y_n < 0$ için $g(y) = -u(y^*)$ olsun. $y_n = 0$ için $u = 0$ olduğundan $g$ süreklidir. $V$ onun Poisson integrali olsun. $|x^* - y| = |x - y^*|$'dır ve yansıma $dS$'yi değiştirmez. Demek ki şu geçerlidir:
$$ V(x^*) = \int K(x^*, y) g(y) \, dS(y) = \int K(x, y^*) g(y) \, dS(y) = \int K(x, y) g(y^*) \, dS(y) = -V(x) . $$
   Buradan $x_n = 0$ için $V = 0$'dır. $B^+$'nın sınırı üzerinde $V$ ve $u$ fonksiyonları uyuşur. Teklik gereğince $B^+$ üzerinde $V = u$'dur ve $V$, aranan genişlemedir.
2. $V$ fonksiyonu yuvar üzerinde harmoniktir ve $x_n = 0$ için $V = \partial_n V = 0$'dır. $V$'nin bütün türevlerinin, $x_n = 0$ olan noktalarda $0$ olduğunu gösteriyoruz. $V$'nin ve $\partial_n V$'nin $e_1, \dots, e_{n-1}$ yönlerindeki türevleri orada $0$'dır. En az iki $\partial_n$ çarpanı olan bir türev, tekrar tekrar kullanılan $\partial_n^2 V = -(\partial_1^2 + \dots + \partial_{n-1}^2) V$ ile bunlara indirgenir. Demek ki $V$'nin $0$'daki Taylor serisi $0$'dır. @prop:plp-analytic ve ondan sonraki açıklama gereğince yuvar üzerinde $V = 0$'dır.
:::

::: solution exr:pgn-half-ball-green
$G$, yuvarın $r = 1$ için @eq:pgn-ball-green ile verilen Green fonksiyonu olsun. $x \in B^+$ için $G^+(x, y) = G(x, y) - G(x^*, y)$ olduğunu ileri sürüyoruz.

$y$'nin fonksiyonu olarak $G(x^*, y)$, $B^+$ üzerinde harmonik ve $\bar B^+$ üzerinde süreklidir, çünkü $x^*$ kutbu düzlemin altındadır. Demek ki $h$, $\bar B^+$ üzerinde sürekli ve $B^+$ üzerinde harmonik olmak üzere $G^+ = \Phi(y - x) - h(y)$'dir. $|y| = 1$ için iki terim de $0$'dır. $y_n = 0$ için $y = y^*$'dır. $G$'nin formülünde yalnızca uzaklıklar geçer, dolayısıyla $G(x^*, y) = G(x, y^*) = G(x, y)$'dir. Demek ki $B^+$'nın bütün sınırı üzerinde $G^+ = 0$'dır ve teklik gereğince bu, Green fonksiyonudur.

$n = 3$ için dört yük vardır: $x$'te $1$, $\tilde x = \frac{x}{|x|^2}$'de $-\frac{1}{|x|}$, $x^*$'da $-1$ ve $\tilde x$'in yansımasında $+\frac{1}{|x|}$.
:::

::: solution exr:pgn-kelvin
$\rho = |x|$ olsun. O zaman, $\delta_{ij}$, $i = j$ için $1$'e, değilse $0$'a eşit olmak üzere, $J_{ij} = \partial_j \sigma_i = \rho^{-2} \big( \delta_{ij} - \frac{2 x_i x_j}{\rho^2} \big)$'dir. Parantez içindeki matris bir yansımadır, dolayısıyla $J$ simetriktir ve $J J^{\mathsf T} = \rho^{-4} I$'dır. Radyal Laplasyen (@eq:plp-radial-laplacian) $\Delta \rho^{-2} = (-2)(n - 4) \rho^{-4}$ verir. Dolayısıyla şu geçerlidir:
$$ \Delta \sigma_i = x_i \, \Delta \rho^{-2} + 2 \, \partial_i \rho^{-2} = \big( {-2(n - 4)} - 4 \big) x_i \rho^{-4} = (4 - 2n) \, x_i \rho^{-4} . $$

$w(x) = u(\sigma(x))$ olsun; $\sigma(x)$'teki değerler için $\nabla u$ ve $\Delta u$ yazın. Zincir kuralı şunları verir:
$$ \Delta w = \sum_{i, j} (J J^{\mathsf T})_{ij} \, \partial_i \partial_j u + \nabla u \cdot \Delta\sigma = \rho^{-4} \Delta u + (4 - 2n) \rho^{-4} \, x \cdot \nabla u , $$
$$ x \cdot \nabla w = (J x) \cdot \nabla u = -\rho^{-2} \, x \cdot \nabla u . $$
$\rho^{2-n}$ fonksiyonu harmoniktir ve gradyanı $(2 - n) \rho^{-n} x$'tir. Demek ki şu geçerlidir:
$$ \Delta(\rho^{2-n} w) = \rho^{2-n} \Delta w + 2 (2 - n) \rho^{-n} \, x \cdot \nabla w = \rho^{-n-2} \Delta u + \big( (4 - 2n) - 2(2 - n) \big) \rho^{-n-2} \, x \cdot \nabla u . $$
Son parantez $0$'dır ve bu, @eq:pgn-kelvin-laplacian eşitliğidir. $\rho^{-n-2}$ çarpanı hiçbir zaman $0$ değildir ve $\sigma$, $U^\circ$'yi $U$ üzerine götürür. Demek ki $\mathcal{K}u$, ancak ve ancak $u$ harmonikse harmoniktir.

Son olarak $\sigma(\sigma(x)) = x$ ve $|\sigma(x)| = \frac1\rho$'dur. Demek ki $\mathcal{K}(\mathcal{K}u)(x) = \rho^{2-n} \cdot \rho^{n-2} \, u(x) = u(x)$'tir.
:::

::: solution exr:pgn-half-space
*Harmoniklik.* @eq:pgn-gradient gereğince, düzlemdeki $y$ için $P(x, y) = -2 \, \partial_n \Phi(x - y)$'dir. Bir harmonik fonksiyonun türevi harmoniktir, dolayısıyla $P$, $x$'e göre harmoniktir. $x$, bir $\bar B \subset \mathbb{R}^n_+$ kapalı yuvarında kalsın. Orada $P$'nin ve $x$'e göre birinci ve ikinci türevlerinin mutlak değerleri, $\bar B$'ye bağlı bir $C$ sabitiyle, en çok $C (1 + |y|)^{-n}$'dir. Bu, $\mathbb{R}^{n-1}$ üzerinde integrallenebilirdir ve $g$ sınırlıdır. @thm:mct-parameter-derivative gereğince integralin altında iki kez türev alabiliriz, dolayısıyla $\Delta u = 0$'dır.

*Sınırlılık.* $P > 0$'ın integrali @eq:pgn-half-space-mass gereğince $1$'dir. Demek ki $|u| \le \sup|g|$'dir.

*Sınır değerleri.* $M = \sup |g|$, $y_0 \in \mathbb{R}^{n-1}$ ve $\varepsilon > 0$ olsun. $|y - y_0| < \delta$ için $|g(y) - g(y_0)| \le \varepsilon$ olan bir $\delta$ seçin. $|x - (y_0, 0)| < \frac\delta2$ olsun. $|y - y_0| \ge \delta$ için $|x - y| \ge |y - y_0| - \frac\delta2 \ge \frac12 |y - y_0|$'dır. Demek ki şu geçerlidir:
$$ |u(x) - g(y_0)| \le \varepsilon + 2M \cdot \frac{2 x_n}{n\omega_n} \int_{|y - y_0| \ge \delta} \frac{2^n \, dy}{|y - y_0|^n} . $$
Son integral sonludur, çünkü $n$ kuvveti $n - 1$ boyutundan büyüktür. Bu üst sınır, $x_n \to 0$ iken $\varepsilon$'a yakınsar.

*Teklik.* $w$, iki sınırlı çözümün farkı olsun; düzlem üzerinde $w = 0$'dır. $W = \mathbb{R}^n$ ile @prop:pgn-reflection gereğince $\mathbb{R}^n$ üzerinde harmonik bir fonksiyona genişler ve genişleme sınırlıdır. @cor:plp-liouville gereğince sabittir ve bu sabit $0$'dır.
:::

::: solution exr:pgn-exterior-ball
1. Bu, @exr:plp-exterior alıştırmasının 2. maddesidir.
2. $v$, birim yuvarda $g$ verisiyle Dirichlet problemini çözsün (@thm:pgn-dirichlet-ball). $u = \mathcal{K}v$ olsun, dolayısıyla $|x| \ge 1$ için $u(x) = \frac{1}{|x|} v\big( \frac{x}{|x|^2} \big)$'dir. $|x| > 1$ için harmonik, $|x| \ge 1$ için sürekli ve $|x| = 1$ için $g$'ye eşittir. $|v| \le \max|g|$ olduğundan sonsuzda $0$'a yakınsar.
   $|y| = 1$ için @eq:pgn-ratio $\big| \frac{x}{|x|^2} - y \big| = \frac{|x - y|}{|x|}$ verir. Demek ki şu geçerlidir:
$$ u(x) = \frac{1}{|x|} \cdot \frac{1 - |x|^{-2}}{4\pi} \int \frac{|x|^3 g(y)}{|x - y|^3} \, dS(y) = \frac{|x|^2 - 1}{4\pi} \int_{|y| = 1} \frac{g(y)}{|x - y|^3} \, dS(y) . $$
3. $|x| \, u(x) = v\big( \frac{x}{|x|^2} \big) \to v(0)$ olur; bu, $g$'nin küre üzerindeki ortalamasıdır. Uzaktan bakıldığında küre, bir $4\pi v(0)$ nokta yükü gibi görünür.
:::

::: solution exr:pgn-punctured-disc
1. $u$'nun böyle bir fonksiyon olduğunu varsayalım ve $C = \max u$ olsun. $\varepsilon > 0$ için $q(x) = \varepsilon \log \frac{1}{|x|}$ fonksiyonu $0 < |x| < 1$ için harmoniktir ve çember üzerinde $0$'dır. Bütün küçük $s$'ler için $|x| = s$ üzerinde $q \ge C$'dir. $s < |x| < 1$ üzerindeki maksimum ilkesi orada $u \le q$ verir, dolayısıyla $0 < |x| < 1$ için $u \le q$'dur. $\varepsilon \to 0$ olsun. O zaman $0 < |x| < 1$ için $u \le 0$'dır ve süreklilik gereğince $u(0) \le 0$'dır. Bu, $u(0) = 1$ ile çelişir.
2. @prop:plp-radial gereğince çözüm $\frac{\log |x|}{\log \delta}$'dır. $\delta = 10^{-6}$ ve $|x| = \frac12$ için bu, $\frac{\log 2}{6 \log 10} = 0.0502$'dir. $\delta \to 0$ iken $0$'a yakınsar, ama yavaşça.
:::

::: solution exr:pgn-exterior-cone
1. $\alpha < \pi$ alabiliriz. $s = \frac12$ ve $\beta = r^{1/2} \cos\frac\theta2$ olsun. Bu, $\sqrt z$'nin gerçek kısmıdır, dolayısıyla $\theta = \pi$ ışınının dışında harmoniktir. $U \cap B(0, \rho)$'da $|\theta| \le \pi - \alpha$'dır ve aynısı $\bar U \cap B(0, \rho)$'nun $0$ dışındaki bütün noktaları için geçerlidir. Orada $\cos\frac\theta2 \ge \cos\frac{\pi - \alpha}{2} > 0$'dır. Demek ki $\beta$ süreklidir, $0$'da $0$'dır ve $\bar U \cap \bar B(0, \frac\rho2)$'nin başka yerlerinde pozitiftir. $0$'ın yakınında bir engeldir ve @lem:pgn-barrier, $0$'ın düzenli olduğunu gösterir.
2. Doğru parçası $\theta = \pi$, $0 \le r \le \rho$ olacak biçimde döndürün. $s = \frac14$ ve $\beta = r^{1/4} \cos\frac\theta4$ alın. $\theta = \pi$ ışınının dışında, dolayısıyla $U \cap B(0, \rho)$ üzerinde harmoniktir. $\theta$'ya göre çift fonksiyondur, dolayısıyla ışının iki yanından limitleri uyuşur ve $\beta$, $\mathbb{R}^2$ üzerinde süreklidir. $\cos\frac\theta4 \ge \cos\frac\pi4 > 0$ olduğundan $0$ dışında pozitiftir. Demek ki $0$'ın yakınında bir engeldir.

$\mathbb{R}^3$'te bu doğru değildir: @ex:pgn-spine örneğinde $U$'nun tümleyeni $0$'da biten bir doğru parçası içerir ve $0$ düzenli değildir.
:::

::: solution exr:pgn-green-essay
1. $y \in \partial U$ ve küçük $t > 0$ için $G(x, y - t\nu) \ge 0 = G(x, y)$'dir. Demek ki $\partial_\nu G(x, y) \le 0$'dır. @eq:pgn-green-solution formülünde $f = 0$ ve $g = 1$ ile $u = 1$ koyun. Bu, $1 = -\int_{\partial U} \partial_\nu G(x, y) \, dS(y)$ verir, dolayısıyla toplam yük $-1$'dir. Duvar tam olarak karşıt yükü alır.
2. $\Gamma = 4\pi G$ ile formül $u(x) = -\frac{1}{4\pi} \int_{\partial U} u(y) \, \partial_\nu \Gamma(x, y) \, dS(y)$'dir. Madde 1 gereğince $u(x)$ değeri, sınır değerlerinin bir ortalamasıdır. $y$'deki ağırlık, $x$'teki bir birim yükün $y$'ye çektiği yükün ters işaretli yoğunluğudur. Demek ki $x$'teki bir yükle yapılan bir deney, $u(x)$'i bütün sınır değerleri için verir.
3. $0 < |x| < 1$ olan bir $x$ alın, sabit kalsın. $h_x$'in var olduğunu varsayalım. $h$, bütün yuvar için @def:pgn-green tanımındaki fonksiyon olsun. O zaman $w = h_x - h$ kapalı yuvar üzerinde sürekli, $0 < |y| < 1$ için harmonik ve küre üzerinde $0$'dır. $\varepsilon > 0$ için $\pm w$'yi, @ex:pgn-punctured-ball örneğindeki gibi, $\varepsilon (\frac{1}{|y|} - 1)$ ile karşılaştırın. Bu, $w = 0$ verir; süreklilik gereğince $0$'da da böyledir. Demek ki $G$, yuvarın Green fonksiyonu olmak üzere, $h_x(0) = h(0) = \Phi(x) - G(x, 0)$'dır ve $G(x, 0) > 0$'dır. Ama @def:pgn-green, $h_x(0) = \Phi(x)$ olmasını ister. Bu bir çelişkidir. Fiziksel olarak, bir nokta, üzerinde yük tutmaz.
:::

::: solution exr:pgn-perron-1923
1. Bir $w$ fonksiyonu, ancak ve ancak $-w$, $S_{-g}$'ye aitse, $\partial U$ üzerinde $w \ge g$ olan bir üst harmonik fonksiyondur. Demek ki $\bar u_g = \inf w = -\sup(-w) = -u_{-g}$'dir. @thm:pgn-perron gereğince harmoniktir. $v \in S_g$ ve $w$ yukarıdaki gibiyse $v - w$ alt harmoniktir ve $\partial U$ üzerinde en çok $0$'dır. Demek ki $U$ üzerinde $v \le w$'dir. $v$ üzerinden supremum, $w$ üzerinden infimum alın.
2. @thm:pgn-regular gereğince problemin bir $h$ çözümü vardır. @thm:pgn-perron gereğince $h = u_g$'dir ve $-g$ için aynı teorem $-h = u_{-g}$ verir. Demek ki $\bar u_g = h = u_g$'dir.
3. Orada $u_g = 0$'dır, dolayısıyla $\bar u_g \ge 0$'dır. $\varepsilon > 0$ için, $w(0) = 1$ ile $w = \min\big( 1, \varepsilon ( \frac{1}{|x|} - 1 ) \big)$ olsun. Kapalı yuvar üzerinde süreklidir ve iki harmonik fonksiyonun minimumu olarak $U$ üzerinde üst harmoniktir. $\partial U$ üzerinde $g$'ye eşittir. Demek ki $0 \le \bar u_g \le w$'dir ve $\varepsilon \to 0$, $\bar u_g = 0$ verir.

Demek ki ortak fonksiyon problemi çözmese de iki kurma yolu burada uyuşur.
:::

::: solution exr:pgn-ellipsoid-square
$q = 1 - x_1^2 - \frac{x_2^2}{0.64} - \frac{x_3^2}{0.36}$ olsun. $\partial U$ üzerinde $0$'dır ve $\Delta q = -2 \big( 1 + \frac{1}{0.64} + \frac{1}{0.36} \big)$'dır. $x_1^2 + c \, q$ fonksiyonu $\frac1c = 1 + \frac{1}{0.64} + \frac{1}{0.36}$ için harmoniktir, dolayısıyla $c = 0.18725618$'dir. Bu, aynı zamanda merkezdeki değerdir.

Program, önce sınırda, sonra içeride olmak üzere şu hataları verir.

| $k$ | $s = 1.5$ | $s = 2$ | $s = 3$ | $s = 4$ |
| --- | --- | --- | --- | --- |
| $25$ | $8.0 \cdot 10^{-2}$, $6.0 \cdot 10^{-2}$ | $4.3 \cdot 10^{-2}$, $3.5 \cdot 10^{-2}$ | $1.8 \cdot 10^{-2}$, $1.5 \cdot 10^{-2}$ | $8.6 \cdot 10^{-3}$, $7.1 \cdot 10^{-3}$ |
| $50$ | $3.1 \cdot 10^{-2}$, $2.1 \cdot 10^{-2}$ | $1.2 \cdot 10^{-2}$, $9.4 \cdot 10^{-3}$ | $2.9 \cdot 10^{-3}$, $2.2 \cdot 10^{-3}$ | $8.8 \cdot 10^{-4}$, $6.7 \cdot 10^{-4}$ |
| $100$ | $1.2 \cdot 10^{-2}$, $7.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-3}$, $1.8 \cdot 10^{-3}$ | $2.5 \cdot 10^{-4}$, $1.3 \cdot 10^{-4}$ | $3.6 \cdot 10^{-5}$, $1.7 \cdot 10^{-5}$ |
| $200$ | $2.0 \cdot 10^{-3}$, $1.1 \cdot 10^{-3}$ | $1.9 \cdot 10^{-4}$, $1.0 \cdot 10^{-4}$ | $4.8 \cdot 10^{-6}$, $2.2 \cdot 10^{-6}$ | $2.3 \cdot 10^{-7}$, $1.0 \cdot 10^{-7}$ |

@eq:pgn-error-bound ile söylendiği gibi, her durumda içerideki hata sınırdaki hatadan küçüktür. Bu veriler için daha büyük olan yüzey daha iyidir. Çözüm bir polinomdur, dolayısıyla bütün uzay üzerinde harmoniktir ve uzaktaki yüklerin potansiyeli daha pürüzsüzdür. $s = 2$ ve $k = 200$ için program merkezde $0.18725632$ verir.
:::

::: solution exr:pgn-lean-radial
$s \mapsto s^{-1}$'in birinci türevi, $0^{-1} = 0$ olan Mathlib'de, bütün gerçek $s$'ler için $-(s^2)^{-1}$'dir.

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Inv
import Mathlib.Analysis.Calculus.Deriv.Pow
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.Positivity

theorem one_div_radial {r : ℝ} (hr : 0 < r) :
    deriv (deriv fun s : ℝ => s⁻¹) r + 2 / r * deriv (fun s : ℝ => s⁻¹) r = 0 := by
  have h1 : (deriv fun s : ℝ => s⁻¹) = fun s => -(s ^ 2)⁻¹ := by
    funext s
    exact deriv_inv
  have h : HasDerivAt (fun s : ℝ => -(s ^ 2)⁻¹) (2 / r ^ 3) r := by
    have h2 := HasDerivAt.fun_inv (hasDerivAt_pow 2 r) (by positivity)
    refine HasDerivAt.congr_deriv (HasDerivAt.fun_neg h2) ?_
    norm_num
    field_simp
  rw [h1, h.deriv]
  field_simp
  ring
```

Kâğıt üzerinde $w' = -\frac{1}{r^2}$ ve $w'' = \frac{2}{r^3}$'tür, dolayısıyla $w'' + \frac2r w' = \frac{2}{r^3} - \frac{2}{r^3} = 0$'dır.
:::
