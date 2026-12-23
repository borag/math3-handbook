---
title: "Çözümler"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/solutions.md
source_hash: "09d2dfa3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hori-opening
1. Aralarındaki doğru parçası $0$'ı içeren $p, q$ ikilileri, yani $s > 0$ ile $q = -sp$. Öbür bütün ikililer için doğru parçası $M$'nin içindedir.
2. Bir en kısa eğri yoktur ve aynı akıl yürütmeyle $d(p, q) = 2|p|$'dir.
3. Hayır. $p$'den $q$'ya doğru parçası $|x| < 1$ açık diskiyle kesişiyorsa uzaklık, $\{|x| \ge 1\}$ içindeki, çemberin bir yayını içeren bir eğrinin uzunluğudur. $M$'deki hiçbir eğrinin uzunluğu bu değildir. Doğru parçası çembere yalnızca değiyorsa doğru parçasının kendisinin bir noktası eksiktir ve yine bir en kısa eğri yoktur.
:::

::: answer chk:hori-complete
1. Düzlemin metriğiyle tam değildir, çünkü $0$'dan çıkan ışınlar $1$ anında durur. $\mathbb{H}^2$'nin metriğiyle tamdır, çünkü $\mathbb{H}^2$ tamdır.
2. Yalnızca $a = 1$ için, yani delinmiş düzlem. $a \ne 1$ için çemberler boyunca taşımanın açısı $2\pi a$'dır. $a \notin \mathbb{Z}$ için bu birim dönüşüm değildir, ama düzlemin bir açık alt kümesinde birim dönüşümdür. $a = 2, 3, \dots$ için kutupsal koordinatlarda $(r, \theta) \mapsto (r, a\theta)$ dönüşümü düzleme bir yerel izometridir ve @thm:rgeo-isometry-rigidity gereğince öbür yerel izometrilerin her biri ondan bir hareketle ayrılır. Bu dönüşüm birebir değildir.
3. $\dim M \ge 1$ ise hayır. Kalan küme tam olsaydı, $M$'nin o noktayı içeren bileşeninin bir öz açık alt kümesine izometrik olurdu. Bu, @prop:hori-extension ile çelişir.
:::

::: answer chk:hori-theorem
1. $[\delta, r]$'nin bir parçası olan $A$'nın tanımında ve $s$'den $s + \delta' < r$'ye adımda.
2. $0 \le t < 1$ olan bütün $t$'ler: $(-1 + t, 0)$'dan $q$'ya uzaklık $2 - t$'dir. $t = 1$'de jeodezik durur.
3. Hayır. Teorem bağlantılı manifoldlar hakkındadır. Farklı bileşenlerdeki noktalar için ne bir eğri ne de bir uzaklık vardır.
:::

::: answer chk:hori-consequences
1. Evet: $\lambda > 0$ ve $A \in O(n)$ ile $x \mapsto \lambda A x$ dönüşümleri izometridir ve geçişlidir. Dolayısıyla @prop:hori-homogeneous gereğince tamdır. ($x \mapsto (\log|x|, x/|x|)$ ile $\mathbb{R} \times S^{n-1}$'e izometriktir.)
2. Hepsi, çünkü kompakt bir manifold üzerindeki her metrik tamdır.
3. $\rho(x, y) = y$ ve örneğin $f = 2/y$.
:::

::: answer chk:hori-length-spaces
1. Evet. $x$'ten $y$'ye bir doğru parçasının uzunluğu $|x_1 - y_1| + |x_2 - y_2|$'dir. En kısa eğriler biricik değildir: bir dikdörtgenin iki kenarı boyunca giden bir yolun uzunluğu, köşegeninin uzunluğuyla aynıdır.
2. Hayır. $\mathbb{Q}$'daki sürekli bir eğri sabittir, dolayısıyla farklı noktalar arasında eğri yoktur.
3. $R$ yarıçaplı yuvarın kompakt olduğunun ispatında. Tam bir uzayın kapalı bir alt kümesi tamdır ve sonlu örtüleri olan bir uzay yalnızca tamsa kompakttır.
:::

::: answer chk:hori-coverings
1. O noktada yalnızca, $N$'nin tek bir $F(x)$ noktasından çıkan jeodeziklerinin bütün zamanlar için tanımlı olduğunu biliyoruz.
2. Evet. Örneğin $M$, uzunlukları $1$ ve $2$ olan iki çemberin ayrık birleşimi, $N$ ise uzunluğu $1$ olan çember olsun. Her bileşen üzerinde $F$ bir örtüdür; yaprak sayıları bir ve ikidir.
3. Hayır: açık diskin düzleme içerme dönüşümü bir yerel izometridir.
:::

::: answer chk:hori-closed
1. Evet. $\mathbb{R}^3$'te kapalı bir yüzeydir, dolayısıyla tamdır ve kompakt değildir. @prop:hori-ray gereğince her noktasından bir ışın çıkar.
2. İlmekler ortak bir kompakt kümede kalmaz, dolayısıyla Ascoli teoremi bir limit vermez. Ayrıca bütün noktalar için işe yarayan bir $\delta > 0$ da yoktur.
3. Hiçbir şey. Sınıf aşikârdır ve içindeki en kısa ilmekler sabittir.
:::

::: answer chk:hori-myers-steenrod
1. $\varphi$ dönüşümü, $\mathbb{R}^n$ Riemann manifoldunun bir izometrisidir. Demek ki $A \in O(n)$ ile $\varphi(x) = Ax + b$'dir.
2. $y \notin \varphi(M)$ olduğunu varsayalım. $\varphi(M)$ kümesi kompakttır, dolayısıyla $y$'nin ona bir $\eta > 0$ uzaklığı vardır. $y_0 = y$ ve $y_{k+1} = \varphi(y_k)$ olsun. $k > j$ için $d(y_j, y_k) = d(y_0, y_{k-j}) \ge \eta$'dır. Demek ki $(y_k)$'nin limiti olan bir alt dizisi yoktur ve bu, $M$'nin kompakt olmasıyla çelişir.
3. $\iota \circ \varphi_k$ dönüşümleri sınırlı olmak zorunda değildir. $k e_1$ kadar ötelemelerin limiti olan bir alt dizisi yoktur.
:::

::: answer chk:hori-computing
1. Noktaları kapalı jeodezik boyunca hareket ettirir. Küme olarak ilmek değişmez.
2. Noktalar bu paralelin üstündeki kapalı kalotta kalır, çünkü kalot, birbirine yakın iki noktası arasındaki en kısa jeodeziği içerir. @prop:hori-shorten gereğince limitler ya kapalı jeodeziktir ya da sabittir. Kalot hiçbir büyük çember içermez, dolayısıyla limitler sabittir ve uzunluklar $0$'a gider.
3. $g \ge dx^2 + dy^2$ olduğundan alt sınır $\sqrt5 = 2.236$'dır. Bir kez $y = 0$ boyunca, iki kez $x = 0$ boyunca dolaşan ilmek bu sınıftadır ve bu doğrular üzerinde $h = 0$ olduğundan uzunluğu $3$'tür.
:::

## Alıştırmalar

::: solution exr:hori-ball
$B$ tam değildir. (b) $B$ kümesi $B$'de kapalı ve sınırlıdır, ama kompakt değildir. (c) $(1 - \frac1k) e_1$ noktaları, $B$'de limiti olmayan bir Cauchy dizisi oluşturur. (d) $t \mapsto te_1$ jeodeziği $1$ anında durur.
:::

::: solution exr:hori-closed-subset
$N$, parametresi $x > 0$ olan, $1$ boyutlu bağlantılı bir manifolddur. Kompakt olmayan, $1$ boyutlu bağlantılı bir manifold için birim hızlı jeodezikler, parametresi yay uzunluğu olan eğrilerdir. Demek ki $N$ ancak ve ancak uzunluğu iki yönde de sonsuzsa tamdır. $x \to \infty$ iken uzunluk en az $x$ değerlerinin farkıdır. $x \to 0$ iken $\sin(1/x)$ fonksiyonu $1$ ve $-1$ değerlerini sırayla sonsuz kez alır ve böyle iki nokta arasında uzunluk en az $2$'dir. Demek ki $N$ tamdır ve $\mathbb{R}$'ye izometriktir. $N$'nin $(\frac{1}{k\pi}, 0)$ noktaları $(0, 0) \notin N$'ye yakınsar, dolayısıyla $N$ kapalı değildir.
:::

::: solution exr:hori-lattice
@ex:hori-torus-classes içindeki gibi, $w \in \Lambda$'nın sınıfındaki en kısa ilmeğin uzunluğu $|w|$'dir. Uzunluklar $1$, $\frac{\sqrt5}{2} = 1.118$ ve $(\frac32, 1)$ toplamı için $\frac{\sqrt{13}}{2} = 1.803$'tür. $\Lambda$'nın vektörleri $m, k \in \mathbb{Z}$ ile $(m + \frac{k}{2}, k)$'dir. $k = 0$ ve $m \ne 0$ için uzunluk en az $1$'dir. $k \ne 0$ için $1$'den büyüktür, çünkü $|k| \ge 1$'dir ve $|k| = 1$ için $m + \frac{k}{2} \ne 0$'dır. Demek ki en küçük uzunluk $1$'dir.
:::

::: solution exr:hori-two-planes
$h$, $\mathbb{R}^2$'ye difeomorf olan disk modeli üzerinde $\mathbb{H}^2$'nin metriği olsun. $r > 0$ için $r^2 h$ metriğinin jeodezikleri, parametrenin sabit bir çarpanla değişmesi farkıyla, $h$'ninkilerle aynıdır, dolayısıyla tamdır. Eğriliği $-\frac{1}{r^2}$'dir. Bir izometri $K$'yi korur, dolayısıyla bu metriklerin hiçbir ikisi izometrik değildir ve hiçbiri düz metriğe izometrik değildir.
:::

::: solution exr:hori-bounded-distance
$M$ kompakt ise $M \times M$ üzerindeki sürekli $d$ fonksiyonu sınırlıdır. $d$ sınırlı ve $M$ tam ise $M$, $M$'nin kapalı ve sınırlı bir alt kümesidir. @thm:hori-hopf-rinow (b) gereğince kompakttır.
:::

::: solution exr:hori-divergent
$M$ tam olsun. $c \colon [0, \infty) \to M$'nin uzunluğunun sonlu bir $\ell$ olduğunu varsayalım. O zaman bütün $t$'ler için $d(c(0), c(t)) \le \ell$'dir. Demek ki $c$, kompakt olan $\bar{B}_\ell(c(0))$'da kalır ve her kompakt kümeyi terk eden bir eğri değildir.

$M$ tam olmasın. En büyük aralığının sağ ucu $b < \infty$ olan birim hızlı bir $\gamma$ jeodeziği vardır ve $0$'ın aralıkta olduğunu varsayabiliriz. $[0, b)$ üzerinde $\gamma$'nın her kompakt kümeyi terk ettiğini iddia ediyoruz. Etmiyorsa kompakt bir $K$ ve $\gamma(t_k) \in K$ olan $t_k \to b$ zamanları vardır. Bir alt diziye geçtikten sonra $\gamma(t_k) \to x \in K$'dir. @thm:hori-hopf-rinow teoreminin ispatındaki (c)'den (d)'ye adımdaki gibi, $x$'te @lem:rgeo-uniformly-normal, $\gamma$'nın $b$'den sonra da tanımlı olduğunu gösterir; bu bir çelişkidir. Demek ki $c(t) = \gamma(\frac{bt}{1 + t})$, $t \ge 0$, her kompakt kümeyi terk eden pürüzsüz bir eğridir ve uzunluğu $b$'dir.
:::

::: solution exr:hori-product
@exr:rgeo-product gereğince $M \times N$'nin jeodezikleri, $M$'nin ve $N$'nin jeodeziklerinin $(\gamma, \sigma)$ ikilileridir. İki çarpan da tamsa her ikili bütün zamanlar için tanımlıdır. Çarpım tam olsun, $\gamma$, $M$'nin bir jeodeziği olsun ve $\sigma$ sabit olsun. $(\gamma, \sigma)$ jeodeziği $\mathbb{R}$'ye genişler ve birinci bileşeni $\gamma$'yı genişletir. Demek ki $M$ tamdır ve aynı biçimde $N$ de tamdır.
:::

::: solution exr:hori-larger
$M$'nin her bileşeni $g'$ için tamdır, dolayısıyla $M$ bağlantılı olsun. Her eğri $g$ için en az $g'$ için olduğu kadar uzundur, dolayısıyla $d \ge d'$'dür. $d$ için bir Cauchy dizisi, $d'$ için de bir Cauchy dizisidir. Dolayısıyla $M$'nin topolojisinde bir noktaya yakınsar. $d$ uzaklığı aynı topolojiyi verir, dolayısıyla dizi $d$ için yakınsar. @thm:hori-hopf-rinow gereğince $g$ tamdır.
:::

::: solution exr:hori-killing
$c$ bir integral eğrisi olsun. $X$'in $\varphi_s$ yerel akışı izometrilerden oluşur ve $d\varphi_s$, $X_{c(t)}$'yi $X_{c(t + s)}$'ye götürür. Demek ki $|X|$, $c$ boyunca sabittir; değerine $a$ diyelim. $c$'nin en büyük aralığının sağ ucunun $b < \infty$ olduğunu varsayalım. $0 \le t < b$ için $c$'nin $[0, t]$ üzerindeki uzunluğu $at \le ab$'dir. Demek ki $[0, b)$ üzerinde $c$, kendi bileşeninde $c(0)$ çevresindeki $ab$ yarıçaplı kapalı yuvarda kalır. Bu yuvar @thm:hori-hopf-rinow gereğince kompakttır. Ama @prop:vff-escape gereğince $c$ her kompakt kümeyi terk eder; bu bir çelişkidir. Sol uç için $-X$'i kullanın.
:::

::: solution exr:hori-isotropic
*Tam.* $\gamma$, en büyük aralığı $(a, b)$ üzerinde birim hızlı bir jeodezik olsun ve $b < \infty$ olduğunu varsayalım. $b - t_0 < t_0 - a$ olan bir $t_0 \in (a, b)$ seçin. $M$ izotrop olduğundan $\varphi(\gamma(t_0)) = \gamma(t_0)$ ve $d\varphi(\gamma'(t_0)) = -\gamma'(t_0)$ olan bir $\varphi$ izometrisi vardır. $t \mapsto \varphi(\gamma(2t_0 - t))$ eğrisi bir jeodeziktir. $t_0$'da noktası ve hız vektörü $\gamma$'nınkilerle aynıdır, dolayısıyla $\gamma$ ile uyuşur. $t < 2t_0 - a$ için tanımlıdır ve $2t_0 - a > b$'dir. Bu bir çelişkidir. Sol uç için $\gamma$'yı ters çevirin.

*Homojen.* $p \ne q$ olsun. @thm:hori-hopf-rinow gereğince $p$'den $q$'ya giden birim hızlı bir $\gamma \colon [0, r] \to M$ jeodeziği vardır. $\gamma(\frac{r}{2})$'yi sabit bırakan ve $\gamma$'yı orada ters çeviren $\varphi$ izometrisi $\varphi(\gamma(t)) = \gamma(r - t)$ eşitliğini sağlar. Demek ki $\varphi(p) = q$'dur.
:::

::: solution exr:hori-no-conjugate
$M$ tam olduğundan $\exp_p$, $T_pM$ üzerinde tanımlıdır. @thm:jac-conjugate-critical gereğince türevi her $v \ne 0$'da tersinirdir, çünkü $\exp_p v$, $t \mapsto \exp_p(tv)$ boyunca $p$'ye eşlenik değildir. $0$'da türev birim dönüşümdür. Demek ki $h = \exp_p^* g$, $T_pM$ üzerinde bir Riemann metriğidir ve $\exp_p$, $(T_pM, h)$'den $M$'ye bir yerel izometridir. $t \mapsto tv$ eğrileri jeodeziklere gider, dolayısıyla $h$'nin jeodezikleridir. Bütün zamanlar için tanımlıdırlar ve $h$'nin $0$'dan geçen jeodeziklerinin hepsi bunlardır. @thm:hori-hopf-rinow, (a)'dan (d)'ye, gereğince $(T_pM, h)$ tamdır.

@thm:hori-covering gereğince $\exp_p \colon T_pM \to M$ bir örtü dönüşümüdür. $M$ basit bağlantılı ve $T_pM$ bağlantılıdır, dolayısıyla bu bir homeomorfizmadır (@cor:covr-simply-connected-lift). Birebir örten bir yerel difeomorfizma bir difeomorfizmadır.

$|v| = 1$, $t > 0$ ve $q = \exp_p(tv)$ olsun. $p$'den $q$'ya bir en kısa jeodezik vardır, dolayısıyla $|w| = d(p, q)$ ile $q = \exp_p w$'dir. $\exp_p$ birebir olduğundan $w = tv$ ve $d(p, q) = t$'dir. $0 \le s \le t$ için üçgen eşitsizliği, $\gamma(t) = \exp_p(tv)$ ile $d(\gamma(s), \gamma(t)) \ge t - s$ verir, $\gamma$'nın uzunluğu da karşı yöndeki eşitsizliği verir. Demek ki $\gamma$ bir ışındır.
:::

::: solution exr:hori-line
$M$ bağlantılı olduğundan ve $M \setminus K$ bağlantılı olmadığından $K$ boş değildir. $K$'ye uzaklıkları $\infty$'a giden $p_k \in U$ ve $q_k \in V$ seçin. $U$ ve $V$, $M \setminus K$'nin farklı bileşenleri olduğundan, $p_k$'den $q_k$'ye bir en kısa jeodezik $K$ ile karşılaşır. $\gamma_k \colon [-a_k, b_k] \to M$, birim hızla ve $\gamma_k(0) \in K$ ile bu jeodezik olsun. O zaman $a_k \ge d(p_k, K) \to \infty$'dur ve aynı biçimde $b_k \to \infty$'dur.

$K$'nin noktalarındaki birim vektörler kompakt bir küme oluşturur. Dolayısıyla bir alt diziye geçtikten sonra $\gamma_k'(0) \to v$'dir; burada $v$, $K$'nin bir noktasındaki bir birim vektördür. $t \in \mathbb{R}$ için $\gamma(t) = \gamma_v(t)$ olsun. @thm:rgeo-geodesic-flow gereğince $\gamma_w(t)$ noktası $w$'nin ve $t$'nin sürekli bir fonksiyonudur, dolayısıyla her $t$ için $\gamma_k(t) \to \gamma(t)$'dir. $s, t \in \mathbb{R}$ ve büyük $k$ için $d(\gamma_k(s), \gamma_k(t)) = |s - t|$'dir. Limitte $d(\gamma(s), \gamma(t)) = |s - t|$'dir, dolayısıyla $\gamma$ bir jeodezik doğrudur.
:::

::: solution exr:hori-deck
*Bir sınıf.* $\tilde{M}$'de $z$'den $\tau(z)$'ye giden bir eğri $M$'de bir ilmek verir. Bütün $z$'ler için bütün bu ilmekler aynı $\mathcal{C}$ sınıfındadır. Gerçekten, $c_0$, $z$'den $\tau(z)$'ye, $c_1$, $w$'den $\tau(w)$'ye gitsin ve $\alpha$, $z$'den $w$'ye giden bir eğri olsun. $\tilde{M}$ basit bağlantılı olduğundan, kenarları $c_0$, $c_1$, $\alpha$ ve $\tau \circ \alpha$ olan kare bir $H(s, t)$ dönüşümüyle doldurulabilir. $\pi \circ \tau = \pi$ olduğundan $\pi \circ H(s, \cdot)$ dönüşümleri ilmektir.

Tersine, $H$, $M$'de ilmeklerin $\pi \circ c_0$ ilmeğiyle başlayan bir homotopisi olsun ve onu $\tilde{H}(0, \cdot) = c_0$ ile $\tilde{H}$'ye yükseltin. $s \mapsto \tilde{H}(s, 1)$ ve $s \mapsto \tau(\tilde{H}(s, 0))$ eğrileri aynı eğrinin aynı başlangıçlı yükseltmeleridir, dolayısıyla eşittir. Demek ki $\mathcal{C}$'nin her ilmeğinin bir $z$'den $\tau(z)$'ye giden bir yükseltmesi vardır. $\mathcal{C}$ aşikâr olsaydı sabit bir ilmeğin böyle bir yükseltmesi olur ve $\tau$ bir noktayı sabit bırakırdı. Ama o zaman $\tau = 1$ olur.

1. @thm:hori-closed-geodesic gereğince $\mathcal{C}$, uzunluğu en küçük olan ve bu uzunluğu $\ell > 0$ olan bir ilmek içerir. Bu ilmeğin bir $z_0$'dan $\tau(z_0)$'a giden bir yükseltmesi vardır, dolayısıyla $d(z_0, \tau(z_0)) \le \ell$'dir. Her $z$ için $d(z, \tau(z))$ uzaklığı, ilmekleri $\mathcal{C}$'de olan eğrilerin uzunluklarının infimumudur, dolayısıyla en az $\ell$'dir.
2. $[0, \ell]$ üzerindeki $\pi \circ \gamma$ ilmeği $\mathcal{C}$'dedir ve uzunluğu $\ell$'dir. Dolayısıyla teorem gereğince bir kapalı jeodeziktir: bütün $t$'ler için $\pi(\gamma(t + \ell)) = \pi(\gamma(t))$'dir. $t \mapsto \gamma(t + \ell)$ ve $t \mapsto \tau(\gamma(t))$ eğrileri aynı eğrinin yükseltmeleridir ve $t = 0$'da ikisinin de değeri $\tau(z)$'dir. Demek ki eşittirler.
:::

::: solution exr:hori-unit-balls
Hayır. $(x_k)$ bir Cauchy dizisi olsun. Öyle bir $m$ vardır ki bütün $k \ge m$ için $d(x_m, x_k) \le 1$'dir. Bu noktalar kompakt $\bar{B}_1(x_m)$ kümesindedir, dolayısıyla bir alt dizi yakınsar ve o zaman dizinin tamamı yakınsar. @thm:hori-hopf-rinow gereğince $M$ tamdır.
:::

::: solution exr:hori-every-metric
\(i), (ii)'yi ve (iii)'ü gerektirir: kompakt bir manifold her metrik için tamdır ve $M \times M$ üzerindeki sürekli $d$ fonksiyonu sınırlıdır.

\(ii), (i)'i gerektirir. Her manifoldun bir metriği vardır, dolayısıyla @thm:hori-nomizu-ozeki teoreminin 2\. maddesi gereğince $M$'nin uzaklığı sınırlı bir metriği vardır. (ii) gereğince bu metrik tamdır. @exr:hori-bounded-distance gereğince $M$ kompakttır.

\(iii), (i)'i gerektirir. Aynı teoremin 1\. maddesi gereğince $M$'nin tam bir metriği vardır. (iii) gereğince onun uzaklığı sınırlıdır, dolayısıyla $M$ kompakttır.
:::

::: solution exr:hori-ambrose
1. $\mathbb{R}^2 \to \mathbb{R}^2/\mathbb{Z}^2$ izdüşümü bir yerel izometridir, bir açık kümeye kısıtlaması da öyledir. Simidin her noktası, $|x_1|, |x_2| \le \frac12$ olan bir $x$'in görüntüsüdür ve $|x| \le \frac{1}{\sqrt2} < 1$'dir. Demek ki $F$ örtendir. $D$'de $\mathbb{Z}^2$'nin biricik noktası $0$'dır, dolayısıyla $(0, 0)$'ın görüntüsünün üzerinde yalnız bir nokta vardır. $(\frac12, \frac12)$'nin görüntüsünün üzerinde dört $(\pm\frac12, \pm\frac12)$ noktası vardır ve bu sınıfın öbür bütün noktalarının normu $1$'den büyüktür. Bağlantılı bir uzay üzerindeki bir örtü dönüşümünün bütün liflerinin nokta sayısı aynıdır. Demek ki $F$ bir örtü dönüşümü değildir.
2. $dF_x$ türevi birebirdir ve $\dim M = \dim N$'dir, dolayısıyla $F$ bir yerel difeomorfizmadır. $g$ ve $h$, $M$'nin ve $N$'nin metrikleri olsun ve $g' = F^* h$ olsun. Bu, $M$ üzerinde $g'(v, v) = |dF v|^2 \ge g(v, v)$ olan bir Riemann metriğidir. @exr:hori-larger gereğince $g'$ tamdır. $F \colon (M, g') \to N$ dönüşümü bir yerel izometridir, dolayısıyla @thm:hori-covering iki iddiayı da verir.
:::

::: solution exr:hori-bump
1. Uzunluklar $1$, $1$ ve $1.4679$'dur. İlk iki ilmek $y = 0$ ve $x = 0$ doğrularıdır. Üçüncüsü tümseğin çevresinden dolaşır, örneğin $(-0.21, 0.21)$ noktasından geçer.
2. $(x, y) \mapsto (\pm x, \pm y)$ dönüşümleri $h$'yi değiştirmez, dolayısıyla simidin izometrileridir. $(1, 1)$ sınıfını $(\pm 1, \pm 1)$ sınıflarına götürürler. Demek ki bu dört sınıfın en kısa uzunluğu aynıdır.
3. $(0, 0)$'dan $y = 0$ boyunca $(1, 0)$'a, sonra $x = 1$ boyunca $(1, 1)$'e gidin. Bu ilmek $(1, 1)$ sınıfındadır. İki doğru üzerinde de yükseklik $0$'dır, dolayısıyla uzunluk $2$'dir.
:::

::: solution exr:hori-lean
`h` varsayımı, $X$'in Mathlib'deki anlamıyla bir has uzay (proper space) olduğunu söyler. Gerisi kütüphanededir: bir has uzay tamdır ve kapalı ve sınırlı kümeleri kompakttır.

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  haveI : ProperSpace X := ⟨h⟩
  exact ⟨fun _ hc hb => Metric.isCompact_of_isClosed_isBounded hc hb, inferInstance⟩
```
:::
