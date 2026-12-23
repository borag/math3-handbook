---
title: "Çözümler"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/solutions.md
source_hash: "93a4f7e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chad-opening
1. Hayır. @eq:chad-expand gereğince $\exp_p$'nin türevi her $v$'de birebirdir ve eşlenik noktalar onun kritik değerleridir.
2. $t \mapsto (t, t)$ ve $t \mapsto (t, -t)$, ikisi de $t = \frac{1}{2}$'de, çünkü $(\frac{1}{2}, -\frac{1}{2})$ ve $(\frac{1}{2}, \frac{1}{2})$ aynı noktadır.
3. Birinci parça. $K > 0$ olan yerde Jacobi alanları yeniden bir araya gelebilir, dolayısıyla eşlenik noktalar olabilir. Örneğin dış ekvator, $K > 0$ olan ve $K$'si sabit olan bir jeodeziktir ve eşlenik noktaları vardır.
:::

::: answer chk:chad-theorem
1. $M$ tamdır: $\exp_p$, $T_pM$'nin tamamı üzerinde tanımlıdır ve $0$'dan geçen doğrular bütün zamanlar için sürer, dolayısıyla $\hat{g}$ tamdır. $K \le 0$: yalnızca @eq:chad-expand için, yani $\exp_p$ bir yerel difeomorfizma olsun diye.
2. Hayır. Basit bağlantılıdır, dolayısıyla $\mathbb{R}^3$'e difeomorf olurdu. Ama $H_2(S^2 \times \mathbb{R}) \cong \mathbb{Z}$'dir.
3. Boyutu $1$ olan tam ve bağlantılı bir manifoldun örtüsü $\mathbb{R}$'dir. Dolayısıyla $\mathbb{R}$'ye ya da bir çembere izometriktir.
:::

::: answer chk:chad-convexity
1. $D = \sqrt{2E}$ uzaklığı yalnızca pozitif olduğu yerde pürüzsüzdür. İki jeodezik buluşabilir ve orada $D$'nin bir köşesi olabilir. $\ell$ kirişiyle yapılan akıl yürütme aralıkları birleştirir.
2. $\mathbb{R}/\mathbb{Z}$ çemberi ya da düz simit. Çemberin $\frac{1}{2}$ noktasında $0$'dan uzaklığın bir köşesi vardır, karesinin de öyle.
3. Hayır. @thm:chad-cosine gereğince $180°$ toplamı düz bir üçgen ya da aynı jeodezik üzerinde üç nokta gerektirir. $\mathbb{H}^2$ üzerinde düz üçgen yoktur ve aynı jeodezik üzerindeki noktalar için açılar $0°$, $0°$ ve $180°$'dir.
:::

::: answer chk:chad-thin
1. Önce $d(a, z)$'ye bir sınır bulmak için $z$ noktası ve $xy$ kenarıyla. Sonra $a$ noktası ve $xz$ kenarıyla.
2. Hepsi için. $\mathbb{R}^n$'deki bir üçgen bir düzlemdedir ve kendi karşılaştırma üçgenidir.
3. Bir dik açı. $x$'ten $C$'nin noktalarına uzaklığın $\pi_C(x)$'te bir minimumu vardır, dolayısıyla birinci varyasyon orada sıfır olur.
:::

::: answer chk:chad-fixed
1. $x$'ten $y$'ye giden jeodeziğin $m$ orta noktası, $r = \frac{1}{2}d(x, y)$ ile. Her $z$ için $x$'e ve $y$'ye uzaklıklardan biri en az $r$'dir ve $m$ bu değeri alır. Merkez biriciktir.
2. Hiçbir yörünge sınırlı değildir. $x$'in tam sayılarla ötelemeler altındaki yörüngesi $x + \mathbb{Z}$'dir.
3. Hayır. Bir noktası çıkarılmış $\mathbb{R}P^3$'ün homotopi tipi $\mathbb{R}P^2$'ninkidir. Dolayısıyla grup $\mathbb{Z}/2$'dir; bu, @cor:chad-torsion-free ile çelişir.
:::

::: answer chk:chad-axes
1. $a \ne 0$ ile $(x, y) \mapsto (x + a, y)$ ötelemeleri. Her birinin eksenleri bütün $y = \text{sabit}$ doğrularıdır.
2. Hayır. @prop:chad-axis gereğince böyle bir güverte dönüşümü en küçük yer değiştirmesini alır, ama $z \mapsto z + 1$'in yer değiştirmesinin infimumu $0$'dır ve onu hiçbir zaman almaz.
3. $\mathbb{R}$ üzerinde sınırlı ve dışbükey bir fonksiyon sabittir. $[0, \infty)$ üzerinde, $\mathbb{H}^2$'nin iki asimptotik ışınının uzaklığının yaptığı gibi, azalabilir.
:::

::: answer chk:chad-preissmann
1. Değişmeli bir grupta bütün elemanlar bütün öbür elemanlarla değişmelidir, dolayısıyla @exr:chad-centre-trivial gereğince $\pi_1(M)$ aşikâr olurdu. Ama @cor:chad-group gereğince sonsuzdur.
2. Bir ötelemenin birçok ekseni vardır, dolayısıyla $\alpha$ ile değişmeli olan bir eleman bir ekseni bir başkasına götürebilir. O zaman $b(\beta)$ sayısı tanımlı değildir.
3. Hayır. Evrensel örtüsü $\mathbb{R}^3$ değildir (@ex:chad-no-metric), dolayısıyla $K \le 0$ bile olanaksızdır. Ayrıca @cor:chad-products içindeki gibi bir çarpımdır.
:::

::: answer chk:chad-infinity
1. Birim dönüşüm olarak. Bir öteleme bir ışının yönünü değiştirmez.
2. İki, $+\infty$ ve $-\infty$. $S^0$ küresinin iki noktası vardır.
3. $c$ bir eksen olmak üzere, $t \ge 0$ için $t \mapsto c(t)$'nin ve $t \mapsto c(-t)$'nin sınıfları. İzometri parametreyi $\ell$ kaydırır ve bu, sınıfı değiştirmez.
:::

::: answer chk:chad-computing
1. $\sinh(s - c)$ çarpanı $0$'a gider, dolayısıyla $\tan \frac{\gamma}{2} \to \infty$ ve $\gamma \to \pi$'dir. Limitte üç nokta aynı jeodezik üzerindedir.
2. $i = 10\,000$'de, $9999$ adımdan sonra durur.
3. Evet, $c_2$ iki noktanın ortasıdır. Hayır, $c_3$ için kural, noktalardan birine giden yolun üçte birini gider, dolayısıyla $c_3$ merkez değildir. Kural orada bulunduğunu fark etmez.
:::

## Alıştırmalar

::: solution exr:chad-which
$S^3$ ve $\mathbb{R}P^3$ kompakttır ve grupları sonludur, dolayısıyla $K \le 0$ olan bir metrikleri yoktur (@cor:chad-group). $T^3$'ün düz metriği vardır. @cor:chad-products gereğince $K < 0$ olan bir metriği yoktur. Demek ki üçünün hiçbirinin $K < 0$ olan bir metriği yoktur.
:::

::: solution exr:chad-hinge
$\sin^2 45° = \frac{1}{2}$ olduğundan @eq:chad-half gereğince $\sinh^2 \frac{c}{2} = \frac{1}{2} \sinh^2 2 = 6.5771$'dir. Dolayısıyla $\frac{c}{2} = \operatorname{arsinh} 2.5646 = 1.6710$ ve $c = 3.342$'dir. Düzlemde üçüncü kenar $2\sqrt{2} = 2.828$'dir.
:::

::: solution exr:chad-mobius
Gerçek doğru üzerindeki sabit noktalar $x(x + 1) = 2x + 1$ eşitliğini sağlar, dolayısıyla $x^2 - x - 1 = 0$ ve $x = \frac{1 \pm \sqrt{5}}{2}$'dir. $\mathbb{H}^2$'nin bir izometrisi bu iki noktayı $0$'a ve $\infty$'a götürür. O zaman matris, $\lambda = \frac{3 + \sqrt{5}}{2}$ ve $\lambda^{-1}$ özdeğerleri aynı kalarak köşegen olur ve dönüşüm $z \mapsto \lambda^2 z$ ya da onun tersi olur. @ex:chad-plane-isometries içindeki gibi tam olarak bir ekseni vardır ve $\ell = \log \lambda^2 = 2 \log \frac{3 + \sqrt{5}}{2} = 1.9248$'dir. $\varphi$'nin ekseni, merkezi $\frac{1}{2}$ ve yarıçapı $\frac{\sqrt{5}}{2}$ olan, $\frac{1 - \sqrt{5}}{2}$'den $\frac{1 + \sqrt{5}}{2}$'ye yarım çemberdir.

$i$ noktası için $|i - \frac{1}{2}|^2 = \frac{5}{4}$'tür, dolayısıyla eksenin üzerindedir. $\varphi(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$'dir. Dolayısıyla $\sinh^2 \frac{\delta(i)}{2} = \frac{|i - \frac{3 + i}{2}|^2}{4 \cdot \frac{1}{2}} = \frac{5/2}{2} = \frac{5}{4}$ ve $\delta(i) = 2 \log\big(\frac{\sqrt{5}}{2} + \frac{3}{2}\big) = \ell$'dir.
:::

::: solution exr:chad-plane-rays
1. Uzaklık $|x - x' + t(u - u')|$'dür. $t|u - u'| - |x - x'|$ ile $t|u - u'| + |x - x'|$ arasındadır. Demek ki ancak ve ancak $u = u'$ ise sınırlıdır.
2. @eq:rmet-half-space-distance gereğince $\sinh \frac{d}{2} = \frac{1}{2e^t}$'dir, dolayısıyla $d = 2\operatorname{arsinh}(\frac{1}{2}e^{-t})$'dir. $t \ge 0$ için sınırlıdır ve $0$'a gider. $t \to -\infty$ iken $\infty$'a gider.
:::

::: solution exr:chad-sphere-square
@ex:chad-hessian içindeki gibi, $w$ jeodeziğe ortogonal olmak üzere, $[0, 1]$ üzerinde $J(0) = 0$ ve $J(1) = w$ olan $J$ Jacobi alanı için $|J(t)| = \frac{\sin(rt)}{\sin r}|w|$'dir. Dolayısıyla $\langle J(1), J'(1) \rangle = r \cot r \, |w|^2$'dir. Jeodeziğin yönünde $J(t) = tw$'dir ve özdeğer $1$'dir. Demek ki özdeğerler $1$ ve $r \cot r$'dir.

$r \cot r$ sayısı $r < \frac{\pi}{2}$ için pozitif, $\frac{\pi}{2}$'de sıfır, $\frac{\pi}{2} < r < \pi$ için negatiftir. Demek ki $\operatorname{Hess} f \ge 0$, $R$ yarıçaplı yuvar üzerinde ancak ve ancak $R \le \frac{\pi}{2}$ ise geçerlidir. $0 < r < \frac{\pi}{2}$ için $\tan r > r$ olduğundan bütün $r \in (0, \pi)$ için $r \cot r < 1$'dir. Demek ki Hesse formu yalnızca $p$'nin kendisinde en az metrik kadardır.
:::

::: solution exr:chad-product
$H = H_1 \times H_2$ olsun. Bağlantılıdır ve @prop:fgrp-product gereğince basit bağlantılıdır. @exr:hori-product gereğince tamdır. $X = X_1 + X_2$ ve $Y = Y_1 + Y_2$ için çarpımın eğriliği bir toplamdır (@exr:lcc-product):
$$ \langle R(X, Y)Y, X \rangle = \langle R_1(X_1, Y_1)Y_1, X_1 \rangle + \langle R_2(X_2, Y_2)Y_2, X_2 \rangle . $$
Her terim en çok $0$'dır, dolayısıyla $K \le 0$'dır. Boyutları pozitif olan herhangi iki manifoldun bir çarpımı için, birinci çarpana teğet bir $X$ birim vektörü ve ikinciye teğet bir $Y$ birim vektörü alın. İki terim de $0$'dır, dolayısıyla bu düzlem için $K = 0$'dır.
:::

::: solution exr:chad-ideal
@eq:chad-tangent içinde $a = b = c$ olsun. O zaman $s = \frac{3a}{2}$ ve $s - a = \frac{a}{2}$'dir, dolayısıyla
$$ \tan^2 \tfrac{\alpha}{2} = \frac{\sinh \frac{a}{2}}{\sinh \frac{3a}{2}} = \frac{1}{1 + 2 \cosh a} , $$
çünkü $\sinh 3u = \sinh u \, (1 + 2 \cosh 2u)$'dur. $a \to 0$ için değer $\frac{1}{3}$'tür, dolayısıyla $\alpha \to \frac{\pi}{3}$'tür ve toplam, düzlemdeki gibi, $\pi$'ye gider. $a \to \infty$ için $\alpha \to 0$ elde ederiz ve toplam $0$'a gider. @prop:ccs-hyperbolic-area gereğince alan $\pi - 3\alpha$'dır, dolayısıyla $\pi$'ye gider.
:::

::: solution exr:chad-no-closed
1. Hızı pozitif olan her $c \colon \mathbb{R} \to H$ jeodeziği $d(c(0), c(t)) = |t| \, |c'|$ eşitliğini sağlar. Demek ki $c(0)$'a hiçbir zaman geri dönmez.
2. $dr^2 + f^2 d\theta^2$'nin bir jeodeziği $r'' = f(r) f'(r) \theta'^2$ eşitliğini sağlar. Kapalı ve hızı pozitif olsun. O zaman $r$ bir anda bir en büyük değer alır. Orada $r' = 0$'dır, dolayısıyla $\theta' \ne 0$'dır ve $r'' \le 0$, $f'(r) \le 0$ verir. Bu, $f' > 0$ için olanaksızdır. $f = \cosh$ için bu, $r$'nin en büyük değerinin en çok $0$ olduğunu söyler. $r$'nin en küçük değerinde $f'(r) \ge 0$ elde ederiz, dolayısıyla bu değer en az $0$'dır. Demek ki $r = 0$'dır. $f'(0) = 0$ olduğundan $r = 0$ çemberi bir jeodeziktir.
:::

::: solution exr:chad-finite-motions
1. $\mathbb{R}^n$ bir Hadamard manifoldudur ve sonlu bir $A$ yörüngesi sınırlıdır. @thm:chad-cartan-fixed-point teoreminin ispatı gereğince merkezi sabit kalır. Ortalama için, $A = \{a_1, \dots, a_k\}$ ile $m = \frac{1}{k} \sum_{i=1}^k a_i$ olsun. $\mathbb{R}^n$'nin bir $g$ izometrisi $g(x) = Bx + b$ biçimindedir, dolayısıyla $g(m) = \frac{1}{k} \sum g(a_i)$'dir. $g$, $a_i$ noktalarını permüte ettiğinden bu, $m$'dir.
2. Kümeyi içeren en küçük aralık $[0, 1]$'dir, dolayısıyla merkez $\frac{1}{2}$'dir. Ortalama $\frac{1}{3} \cdot \frac{5}{4} = \frac{5}{12}$'dir.
:::

::: solution exr:chad-projection
$p \ne q$ ile $p = \pi_C(x)$ ve $q = \pi_C(y)$ olsun. $c \colon [0, 1] \to C$, $p$'den $q$'ya giden jeodezik olsun. $s \in [0, 1]$ için $x_s$ ve $y_s$, $p$'den $x$'e ve $q$'dan $y$'ye giden, sabit olabilen jeodezikler olsun. $C$, $c$'yi içerdiğinden $d(x, c(t))$ fonksiyonu $t = 0$'da en küçüktür. $x \ne p$ için birinci varyasyon $\langle x_0', c'(0) \rangle \le 0$ verir; burada $x_0'$, $s = 0$'daki hız vektörüdür. Aynı biçimde $\langle y_0', c'(1) \rangle \ge 0$'dır. Sabit jeodezikler için iki sayı da $0$'dır.

$D(s) = d(x_s, y_s)$ olsun. @prop:chad-convex gereğince $D$ dışbükeydir. $s = 0$'da $T = c'$ ile birinci varyasyon gereğince
$$ D(0) D'(0) = \langle y_0', c'(1) \rangle - \langle x_0', c'(0) \rangle \ge 0 . $$
$D'(0) \ge 0$ olan dışbükey bir fonksiyon $[0, 1]$ üzerinde azalmaz. Demek ki $d(p, q) = D(0) \le D(1) = d(x, y)$'dir.
:::

::: solution exr:chad-quadrilateral
*Toplam.* $x_1$'den $x_3$'e köşegeni çizin. İki vektör arasındaki açı, bunların üçüncü bir vektörle açılarının toplamından büyük değildir. Dolayısıyla $x_1$'deki açı, $x_1 x_2 x_3$ ve $x_1 x_3 x_4$ üçgenlerinde $x_1$'deki açıların toplamından büyük değildir ve $x_3$'te de aynısı geçerlidir. Bu nedenle dört açının toplamı, iki üçgenin bütün açılarının toplamından büyük değildir ve bu da @thm:chad-cosine gereğince en çok $2\pi$'dir.

*Eşitlik.* O zaman iki üçgenin de açı toplamı $\pi$'dir ve $x_1$'de ve $x_3$'te açılar toplanır. $i = 2, 3, 4$ için $v_i = \exp_{x_1}^{-1}(x_i)$ olsun. $v_2$ ile $v_4$'ün açısı, $v_2, v_3$'ün ve $v_3, v_4$'ün açılarının toplamıdır ve $x_2, x_1, x_4$ aynı jeodezik üzerinde olmadığından $\pi$'den küçüktür. Demek ki $v_3$, $v_2$ ile $v_4$'ün düzleminde, bunların arasındadır. @thm:chad-cosine teoreminin ispatı, $\exp_{x_1}$'in $\Delta_1 = 0 v_2 v_3$ ve $\Delta_2 = 0 v_3 v_4$ üçgenleri üzerinde uzaklıkları koruduğunu gösterir. Bunlar $0$'dan ve $v_3$'ten geçen doğrunun farklı taraflarındadır. $Q$ birleşimleri, düzlemde bir dörtgen olsun. Açıları $x_1, \dots, x_4$'ünkilerdir, çünkü $0$'da ve $v_3$'te açılar toplanır. Hepsi $\pi$'den küçüktür, dolayısıyla $Q$ dışbükeydir.

$\Phi = \exp_{x_1}|_Q$ ve $u, v \in Q$ olsun. $u$'dan $v$'ye doğru parçası $Q$'nun içindedir. $\Delta_1$ ve $\Delta_2$'deki en çok iki parçadan oluşur ve $\Phi$ bunların uzunluklarını korur. Dolayısıyla $d(\Phi(u), \Phi(v)) \le |u - v|$'dir. Ters yöndeki eşitsizlik @eq:chad-log eşitsizliğidir.
:::

::: solution exr:chad-centre-trivial
$\alpha \ne \mathrm{id}$, bütün öbürleriyle değişmeli olan bir güverte dönüşümü olsun ve $c$ onun ekseni olsun. @thm:chad-preissmann teoreminin ispatındaki gibi, her $\beta$ güverte dönüşümü $c(\mathbb{R})$ kümesini korur. Dolayısıyla $H$ üzerindeki $f(x) = d(x, c(\mathbb{R}))$ fonksiyonu bütün $\beta$'lar için $f \circ \beta = f$ eşitliğini sağlar. Bu nedenle $M$ üzerindeki sürekli bir fonksiyondan gelir. $M$ kompakt olduğundan $f$ sınırlıdır.

Ama $n \ge 2$ olduğundan $\sigma(0) = c(0)$ ve $\sigma'(0) \perp c'(0)$ olan birim hızlı bir $\sigma$ jeodeziği vardır. @thm:chad-cosine gereğince $d(\sigma(t), c(s))^2 \ge t^2 + s^2 \ge t^2$'dir. Dolayısıyla $t \ge 0$ için $f(\sigma(t)) = t$'dir ve $f$ sınırlı değildir. Bu bir çelişkidir.
:::

::: solution exr:chad-normal
$N \ne 1$, güverte dönüşümleri grubunun değişmeli bir normal alt grubu olsun ve $\alpha \in N$, $\alpha \ne \mathrm{id}$, ekseni $c$ olan bir eleman olsun. @thm:chad-preissmann teoreminin ispatı gereğince $N$'nin $\mathrm{id}$ dışındaki her elemanı $c$'nin noktalarını $c$ boyunca hareket ettirir, dolayısıyla $c(\mathbb{R})$, yönü farkıyla, onun da eksenidir. $\beta$ bir güverte dönüşümü olsun. O zaman $\beta\alpha\beta^{-1} \in N$, $\mathrm{id}$ değildir ve ekseni $\beta(c(\mathbb{R}))$'dir. Yalnız bir eksen vardır, dolayısıyla $\beta(c(\mathbb{R})) = c(\mathbb{R})$'dir. Demek ki bütün güverte dönüşümleri $c(\mathbb{R})$'yi korur ve @exr:chad-centre-trivial alıştırmasının çözümü bir çelişki verir.
:::

::: solution exr:chad-join
1. *Jacobi alanları.* $J$, $z$'den çıkan birim hızlı bir jeodezik boyunca $J(0) = 0$ ve $J \perp T$ olan, sıfır olmayan bir Jacobi alanı olsun ve $t > 0$ için $u = |J| > 0$ olsun. $|J|\,u' = \langle J, J' \rangle$ ve $K \le -1$ olduğundan
$$ u'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, T)T, J \rangle}{|J|} \ge u . $$
Dolayısıyla $(u' \sinh t - u \cosh t)' = (u'' - u) \sinh t \ge 0$'dır ve bu fonksiyon $t = 0$'da $0$'dır. Demek ki $u/\sinh t$ azalmaz. $0$'daki limiti $|J'(0)|$'dır, dolayısıyla $|J(t)| \ge \sinh(t) |J'(0)|$'dır.

*Karşılaştırma.* $\iota \colon T_zH \to T_o\mathbb{H}^n$ doğrusal bir izometri ve $\Psi = \exp_o \circ \iota \circ \exp_z^{-1} \colon H \to \mathbb{H}^n$ olsun. Gauss lemması gereğince $\Psi$, radyal vektörlerin uzunluğunu korur ve onlara ortogonal vektörleri ortogonal vektörlere götürür. $\mathbb{H}^n$'de eşitlik olduğundan, tahmin gereğince ikinci türden vektörlerin uzunluğunu artırmaz. Demek ki $\Psi$ eğrilerin uzunluğunu artırmaz ve $d(x, y) \ge d(\Psi(x), \Psi(y))$'dir. $o, \Psi(x), \Psi(y)$ noktaları, kenarları $a, b$ ve açısı $\gamma$ olan bir üçgen oluşturur. Üçüncü kenarını @eq:chad-law verir ve $\cosh$ artandır.

2. $h = 0$ için iddia geçerlidir. $q$, doğru parçasının $p$'ye en yakın noktası olsun, $h = d(p, q) > 0$ ile. $x$, iki uçtan biri olsun ve $p$'de $q$ ile $x$ arasındaki $\varphi$ açısı en az $\frac{\theta}{2}$ olacak biçimde seçilsin. Bu olanaklıdır, çünkü iki açının toplamı en az $\theta$'dır. $q$'nun kendisi bir uçsa öbür ucu alın. Demek ki $x \ne q$'dur ve birinci varyasyon gereğince $q$'da $p$ ile $x$ arasındaki açı en az $\frac{\pi}{2}$'dir. $e = d(q, x)$ olsun. $q$'da ve $p$'de 1\. madde gereğince
$$ \cosh s \ge \cosh h \cosh e, \qquad \cosh e \ge \cosh h \cosh s - \sinh h \sinh s \cos \varphi . $$
İkincisini birincisinde yerine koyun. $\cosh^2 h - 1 = \sinh^2 h$ ile bu, $\cosh h \sinh h \sinh s \cos \varphi \ge \sinh^2 h \cosh s$ verir. Dolayısıyla $\cos \frac{\theta}{2} \ge \cos \varphi \ge \tanh h \coth s \ge \tanh h$'dir.

3. *Varlık.* $p \in H$ olsun ve $\sigma$ ile $\rho$, $p$'den çıkan, $\xi$ ve $\eta$'daki ışınlar olsun. Aralarındaki $\theta$ açısı pozitiftir. $\theta = \pi$ ise iki ışın birlikte tek bir jeodezik oluşturur. Değilse $h_0 = \operatorname{artanh} \cos \frac{\theta}{2}$ olsun ve $c_s$, $\rho(s)$'den ve $\sigma(s)$'den bu yönde geçen birim hızlı jeodezik olsun; $c_s(0)$, bunların arasında $p$'ye en yakın nokta olsun. 2\. madde gereğince $d(p, c_s(0)) \le h_0$'dır. $c_s'(0)$ birim vektörleri kompakt bir kümededir, dolayısıyla $s \to \infty$ olan bir değerler dizisi için, bir $c$ jeodeziğiyle, $c_s'(0) \to c'(0)$'dır. $\sigma(s) = c_s(b_s)$ olsun. O zaman $|b_s - s| \le h_0$'dır. $p$'den $\sigma(s)$'ye ve $c_s(0)$'dan $\sigma(s)$'ye giden, ikisi de $[0, 1]$ parametreli jeodeziklerin uzaklığı, dışbükeylik gereğince en çok $h_0$'dır. Dolayısıyla sabit tutulan bir $t \ge 0$ ve büyük $s$ için
$$ d(c_s(t), \sigma(t)) \le h_0 + t \Big| 1 - \frac{s}{b_s} \Big| \le h_0 + \frac{t h_0}{b_s} . $$
$s \to \infty$ için $d(c(t), \sigma(t)) \le h_0$ elde ederiz. Demek ki $c$, $t \to \infty$ iken $\xi$'ye gider. Aynı biçimde $t \to -\infty$ iken $\eta$'ya gider.

*Teklik.* $c$ ve $c'$ böyle iki jeodezik olsun. O zaman $d(c(t), c'(t))$, $\mathbb{R}$ üzerinde sınırlıdır. @lem:chad-flat-strip gereğince ya bir kaydırma farkıyla eşittirler ya da düz bir şeridi sınırlarlar. İkincisi $K \le -1$ için olanaksızdır.
:::

::: solution exr:chad-byers
$G \ne 1$, evrensel örtünün güverte dönüşümlerinden oluşan çözülebilir bir grup olsun. $N$, $G, G' = [G, G], G'' = [G', G'], \dots$ gruplarının aşikâr olmayan sonuncusu olsun. O zaman $N$ değişmelidir ve $G$'de normaldir. @exr:chad-normal alıştırmasının çözümündeki gibi, $N$'nin $\mathrm{id}$ dışındaki bütün elemanlarının ekseni aynı $c(\mathbb{R})$'dir ve her $\beta \in G$ bu kümeyi korur. Dolayısıyla $\beta(c(t)) = c(\pm t + b)$'dir. $-$ işareti bir $c(\frac{b}{2})$ sabit noktası verir; bu olanaksızdır. Demek ki $\beta(c(t)) = c(t + b(\beta))$'dır. @thm:chad-preissmann teoreminin ispatındaki gibi, $b \colon G \to \mathbb{R}$ birebir bir homomorfizmadır ve bir $\varepsilon > 0$ sayısıyla $\beta \ne \mathrm{id}$ için $|b(\beta)| \ge \varepsilon$'dur. Demek ki $G \cong \mathbb{Z}$'dir.
:::

::: solution exr:chad-milnor
1. Kesit eğriliği, $M$'nin bütün teğet düzlemlerinin kompakt uzayı üzerinde süreklidir. Demek ki $M$ üzerinde ve $H$ üzerinde $K \le -a^2$ olan bir $a > 0$ vardır. @exr:chad-join alıştırmasının çözümündeki gibi, $\sinh t$ yerine $\sinh(at)/a$ ile, $J(0) = 0$ olan bir $J \perp T$ Jacobi alanı için $|J(t)| \ge \frac{\sinh(at)}{a} |J'(0)|$'dır. Demek ki boyutları $n - 1$ olan uzayların $J'(0) \mapsto J(t)$ doğrusal dönüşümü her vektörü en az bu çarpanla uzatır, dolayısıyla determinantı en az $(\sinh(at)/a)^{n-1}$'dir. $\omega$, $S^{n-1}$ birim küresinin hacmi olmak üzere @eq:jac-polar-volume gereğince, bir $C_1 > 0$ ile,
$$ \operatorname{vol} B_r(p) \ge \omega \int_0^r \Big( \frac{\sinh(at)}{a} \Big)^{n-1} dt \ge C_1 e^{(n-1)ar} \qquad \text{şu yarıçaplar için: } r \ge 1, $$
$D$, $M$'nin çapı olsun. $M$'deki bir en kısa eğri $H$'ye yükseldiğinden, her $x \in H$ için $d(x, \gamma p) \le D$ olan bir $\gamma$ güverte dönüşümü vardır. $d(p, x) \le r - D$ için bu $\gamma$, $d(p, \gamma p) \le r$ eşitsizliğini sağlar. Demek ki $r - D$ yarıçaplı kapalı yuvar, hepsinin hacmi aynı olan $N(r)$ tane $\gamma \bar{B}_D(p)$ yuvarının birleşimindedir. Dolayısıyla $N(r) \ge \operatorname{vol} \bar{B}_{r-D}(p) / \operatorname{vol} \bar{B}_D(p)$'dir ve bu, $r \ge D + 1$ için $\lambda = (n - 1)a$ ile en az $Ce^{\lambda r}$'dir. Daha küçük $r$ için $N(r) \ge 1$'dir, dolayısıyla daha küçük bir $C$ yeter.

2. $\gamma$ için $d(p, \gamma p) \le r$ olsun. Jeodezik üzerinde, komşularının uzaklığı en çok $1$ olan ve $k \le r + 1$ olan $p = x_0, x_1, \dots, x_k = \gamma p$ noktalarını seçin. $\gamma_0 = \mathrm{id}$ ve $\gamma_k = \gamma$ ile, $d(x_i, \gamma_i p) \le D$ olan $\gamma_i$'leri seçin. O zaman $d(p, \gamma_{i-1}^{-1}\gamma_i p) \le 2D + 1$'dir. $p$'yi en çok $2D + 1$ uzağa götüren bütün güverte dönüşümlerinin $S_0$ kümesi sonludur, çünkü kompakt bir yuvar yörüngenin yalnızca sonlu sayıda noktasını içerir. Demek ki $\gamma$, $S_0$'ın en çok $r + 1$ elemanının çarpımıdır. $S_0$'ın her elemanı, aynı $m$ sayısıyla, $S \cup S^{-1}$'den en çok $m$ çarpanın çarpımıdır. Demek ki en çok $m(r + 1)$ çarpanın çarpımlarının sayısı en az $N(r)$'dir. 1\. madde gereğince en az üstel olarak büyür.
:::

::: solution exr:chad-hundred-centres
Program, `examples/G8/hadamard` paketinin `TestTenPoints` testidir; tohumu $(8, 11)$'dir ve $A$ noktaları `cloud(r, 10, 2)`'den gelir. Başlangıç, her kümenin ilk noktasıdır.

1. $100$ yuvarın $42$'sini iki nokta, öbür $58$'ini üç nokta belirler. `Ball` ortalama $2.47$, en çok $4$ tur gerektirir.
2. $500$ adımlık yürüyüşlerde ortalama $151$ adım, en büyük sayı $211$'dir. @prop:chad-rate gereğince $A$'daki bir başlangıç $d(c_i, c) \le r/\sqrt{i}$ verir, dolayısıyla $(r/0.01)^2$ adım her zaman yeter. $r = 1.5$ için bu $22\,500$ adımdır. Demek ki bu kümelerde kural sınırdan çok daha hızlıdır.
:::

::: solution exr:chad-lean
$z - m = \frac{1}{2}((z - x) + (z - y))$ ve $x - y = (z - y) - (z - x)$ yazın. $z - x$ ve $z - y$ vektörleri için paralelkenar yasası iddiadır.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  have h := parallelogram_law_with_norm ℝ (z - x) (z - y)
  have h₁ : z - (1 / 2 : ℝ) • (x + y) = (1 / 2 : ℝ) • ((z - x) + (z - y)) := by module
  have h₂ : (z - x) - (z - y) = -(x - y) := by abel
  rw [h₂, norm_neg] at h
  rw [h₁, norm_smul, mul_pow]
  norm_num
  linarith
```
:::
