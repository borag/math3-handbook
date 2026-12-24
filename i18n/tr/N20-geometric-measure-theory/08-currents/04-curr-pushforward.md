---
title: Görüntüler ve homotopiler
source: content/N20-geometric-measure-theory/08-currents/04-curr-pushforward.md
source_hash: "6842b8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüz bir dönüşüm formları geri çeker, bu yüzden akımları ileri iter. Dönüşüm hareket ederse görüntü, boyutu bir fazla olan bir akım süpürür. Bu, homotopi formülünü ve koniyi verir.

## Görüntüler

$V \subset \mathbb{R}^p$ açık ve $f \colon U \to V$ pürüzsüz olsun. $T \in \mathcal{D}_m(U)$ olsun ve $f$, $\operatorname{supp} T$ *üzerinde has* olsun: her kompakt $K \subset V$ için $f^{-1}(K) \cap \operatorname{supp} T$ kümesi kompakttır. $T$ kompakt destekli ise bu her $f$ için geçerlidir. $f_\# T \in \mathcal{D}_m(V)$ *görüntüsü* şudur:
$$ f_\# T(\omega) = T(\chi \, f^*\omega) , $$ {#eq:curr-image}
burada $\chi \in C_c^\infty(U)$, $f^{-1}(\operatorname{supp} \omega) \cap \operatorname{supp} T$ yakınında $1$'dir. Böyle iki $\chi$ aynı sayıyı verir, çünkü iki formun farkı $\operatorname{supp} T$ yakınında sıfırdır. $\mathcal{D}^m(V)$ içinde $\omega_j \to \omega$ ise bütün $j$'ler için aynı $\chi$ kullanılabilir, bu yüzden $f_\# T$ bir akımdır.

$d(f^*\omega) = f^*d\omega$ olduğundan (@thm:dfm-pullback-d) ve desteğin ilgili parçasının yakınında $d\chi = 0$ olduğundan $\partial f_\# T = f_\# \partial T$ olur. Ayrıca iki taraf da tanımlıysa $(g \circ f)_\# T = g_\#(f_\# T)$ olur ve $\operatorname{supp} f_\# T \subset f(\operatorname{supp} T)$ sağlanır. @prop:curr-comass-rules içindeki madde 5 gereğince, sonlu kütleli $T$ için şu geçerlidir:
$$ \mathbf{M}(f_\# T) \le \int_U \lVert \Lambda_m Df \, \vec{T} \rVert \, d\lVert T \rVert \le \Big( \sup_{\operatorname{supp} T} \lVert Df \rVert \Big)^m \mathbf{M}(T) . $$ {#eq:curr-image-mass}

::: example ex:curr-cube-map (Küp alma dönüşümü altında birim çember)
$S$, saat yönünün tersine dolaşılan birim çember olsun ve $\mathbb{C} = \mathbb{R}^2$ üzerinde $f(z) = z^3$ olsun. $f$'nin $S$'ye kısıtlaması $\theta \mapsto 3\theta$ dönüşümüdür. $S$ üzerinde $\omega = a(\theta) \, d\theta$ olan bir $1$-form için $f_\#[\![S]\!](\omega) = \int_0^{2\pi} a(3\theta) \, 3 \, d\theta = 3 \int_0^{2\pi} a(\theta) \, d\theta$ olur. Böylece $f_\#[\![S]\!] = 3 [\![S]\!]$ elde edilir. Kütle $3 = \sup_S \lVert Df \rVert$ çarpanıyla büyür ve @eq:curr-image-mass bir eşitliktir. @fig:curr-multiplicity içinde bir eğrinin parçaları, bir doğruya izdüşüm altında birbirini götürür ya da toplanır.
:::

::: figure fig:curr-multiplicity {fig=n20-curr-multiplicity width=0.95}
(a) $z \mapsto z^3$ altında birim çember, çemberden biraz kaydırılarak çizilmiştir. Akım $3 [\![S]\!]$'dir. (b) S biçimli bir eğri ve bir doğruya izdüşümü. Orta parçanın üstünde eğri sağa, sola ve sağa gider. Oradaki katlılık $1 - 1 + 1 = 1$'dir.
:::

## Homotopi formülü

$J$, $[0, 1] \subset J$ olan bir açık aralık olsun. $J \times U$ üzerindeki bir form $\omega = \alpha_t + dt \wedge \beta_t$ biçimindedir; burada $\alpha_t$ ve $\beta_t$, $dt$ içermez ve $t$'ye pürüzsüz biçimde bağlıdır. $T \in \mathcal{D}_m(U)$ için şöyle tanımlayalım:
$$ ([\![0, 1]\!] \times T)(\omega) = \int_0^1 T(\beta_t) \, dt \qquad \text{şu formlar için: } \omega \in \mathcal{D}^{m+1}(J \times U) . $$ {#eq:curr-product}
$T(\beta_t)$ fonksiyonu $t$'ye göre süreklidir. Yönlendirilmiş bir $M$ yüzeyi için bu, $\partial_t$ yönü ilk sırada olmak üzere $[\![ [0, 1] \times M ]\!]$ akımıdır. $\omega$'nın derecesi $m$ olsun. O zaman $d\omega = d_x \alpha_t + dt \wedge ( \partial_t \alpha_t - d_x \beta_t )$ olur; burada $d_x$, $U$ içindeki türevdir. Böylece şunu buluruz:
$$ ([\![0, 1]\!] \times T)(d\omega) = \int_0^1 \frac{d}{dt} T(\alpha_t) \, dt - \int_0^1 \partial T(\beta_t) \, dt , $$
ve $([\![s]\!] \times T)(\omega) = T(\alpha_s)$ yazımıyla bu şudur:
$$ \partial( [\![0, 1]\!] \times T ) = [\![1]\!] \times T - [\![0]\!] \times T - [\![0, 1]\!] \times \partial T . $$ {#eq:curr-product-boundary}

::: theorem thm:curr-homotopy (Homotopi formülü) {lean="none: Mathlib has no currents"}
$h \colon J \times U \to V$ pürüzsüz ve $[0, 1] \times \operatorname{supp} T$ üzerinde has olsun. $f = h(0, \cdot)$ ve $g = h(1, \cdot)$ olsun. O zaman $T \in \mathcal{D}_m(U)$ için şu geçerlidir:
$$ g_\# T - f_\# T = \partial \, h_\#( [\![0, 1]\!] \times T ) + h_\#( [\![0, 1]\!] \times \partial T ) , $$ {#eq:curr-homotopy}
ve $m = 0$ için son terim $0$'dır. $T$'nin kütlesi sonlu ise şu da geçerlidir:
$$ \mathbf{M} \big( h_\#( [\![0, 1]\!] \times T ) \big) \le \int_0^1 \int_U |\partial_t h| \, \lVert D_x h \rVert^m \, d\lVert T \rVert \, dt . $$ {#eq:curr-homotopy-mass}
:::

::: proof
$[\![0, 1]\!] \times T$ akımının desteği $[0, 1] \times \operatorname{supp} T$ içindedir, bu yüzden görüntüler tanımlıdır. $h_\#$'yi @eq:curr-product-boundary eşitliğine uygulayın ve $h_\# \partial = \partial h_\#$ eşitliğini kullanın. $h$, $\{1\} \times U$ üzerinde $g$ ve $\{0\} \times U$ üzerinde $f$ olduğundan, ilk iki terim $g_\# T - f_\# T$ verir. Bu, @eq:curr-homotopy eşitliğidir.

Kütle için, $\omega$'nın kokütlesi en çok $1$ olsun. $h^*\omega$'nın $\beta_t$ parçası, $\xi \in \Lambda_m \mathbb{R}^n$ olmak üzere $\langle \beta_t, \xi \rangle = \langle h^*\omega, \partial_t \wedge \xi \rangle = \langle \omega, \partial_t h \wedge \Lambda_m D_x h \, \xi \rangle$ eşitliğini sağlar. @prop:curr-comass-rules içindeki madde 4 ve 5 gereğince bu en çok $|\partial_t h| \, \lVert D_x h \rVert^m \lVert \xi \rVert$ olur. $\xi = \vec{T}(x)$ koyun ve integral alın.
:::

::: example ex:curr-moving-segment (Hareket eden bir doğru parçası)
$\mathbb{R}^2$ üzerinde $h(t, x) = x + t e_2$ olsun. $T = [\![0, e_1]\!]$ için $Q = h_\#([\![0, 1]\!] \times T)$ akımının $2$-vektörü $e_2 \wedge e_1$'dir. Demek ki $Q$, saat yönünde yönlendirilmiş birim karedir. Sınırı şunları içerir: soldan sağa üst kenar, yani $g_\# T$; sağdan sola alt kenar, yani $-f_\# T$; aşağı doğru sağ kenar ve yukarı doğru sol kenar. Bu son iki kenar $-h_\#([\![0, 1]\!] \times \partial T)$'dir, çünkü $\partial T = [\![e_1]\!] - [\![0]\!]$. Bütün işaretler @eq:curr-homotopy ve @fig:curr-homotopy ile uyuşur.
:::

::: figure fig:curr-homotopy {fig=n20-curr-homotopy width=0.95}
(a) Bir $T$ eğrisi $g_\# T$'ye hareket eder. Eğri $Q = h_\#([\![0, 1]\!] \times T)$ akımını, uç noktaları da iki yan kenarı süpürür. Oklar saat yönünde bir eğri olan $\partial Q$'yu gösterir, bu yüzden alttaki eğride $T$'ye terstirler. (b) Kapalı bir $T$ eğrisi üzerindeki, tepe noktası $a$ olan koni.
:::

$h(t, x) = (1 - t) f(x) + t g(x)$ *afin homotopisi*nde $f$ ve $g$'nin $\operatorname{supp} T$ üzerindeki türevlerinin normu en çok $L$ olsun. O zaman orada $\lVert D_x h \rVert \le L$ olur ve şu geçerlidir:
$$ \mathbf{M} \big( h_\#( [\![0, 1]\!] \times T ) \big) \le \sup_{\operatorname{supp} T} |g - f| \; L^m \, \mathbf{M}(T) . $$ {#eq:curr-affine-homotopy}

::: corollary cor:curr-cone (Koni) {lean="none: Mathlib has no currents"}
$m \ge 1$ olsun ve $T \in \mathcal{D}_m(\mathbb{R}^n)$, $\overline{B}(a, R)$ kapalı yuvarı içinde kompakt desteğe sahip olsun. $h(t, x) = a + t(x - a)$ olsun ve $C_a(T) = h_\#([\![0, 1]\!] \times T)$, $T$ üzerindeki, tepe noktası $a$ olan *koni* olsun. $\partial T = 0$ ise $\partial C_a(T) = T$ olur. $T$'nin kütlesi sonlu ise $\mathbf{M}(C_a(T)) \le \frac{R}{m + 1} \mathbf{M}(T)$ olur.
:::

::: proof
Burada $f$ sabittir, bu yüzden derecesi $m \ge 1$ olan her form için $f^*\omega = 0$ ve $f_\# T = 0$ olur. $g$ dönüşümü özdeşliktir. Formül @eq:curr-homotopy eşitliğinden çıkar. @eq:curr-homotopy-mass eşitsizliğinde $|\partial_t h| = |x - a| \le R$ ve $\lVert D_x h \rVert = t$ olur, ayrıca $\int_0^1 t^m \, dt = \frac{1}{m + 1}$.
:::

$m = 0$ için aynı hesap $T - T(1) [\![a]\!] = \partial h_\#([\![0, 1]\!] \times T)$ verir. Demek ki kompakt destekli bir $0$-akım, ancak ve ancak $T(1) = 0$ ise kompakt destekli bir akımın sınırıdır. Destekler üzerindeki ikinci koşul olmadan bu yanlıştır: $\mathbb{R}$ üzerinde $[\![0]\!]$ noktası $[\![(-\infty, 0]]\!]$ akımının sınırıdır.

## Lipschitz dönüşümleri

Sınırlar, dönüşümlerin yalnızca birinci türevlerini içerir. Bu yüzden, akımın sınırının kütlesi de sonlu ise görüntüler Lipschitz dönüşümleri için de anlamlıdır.

::: proposition prop:curr-lipschitz-image (Lipschitz dönüşümleri altında görüntüler) {lean="none: Mathlib has no currents"}
$T \in \mathcal{D}_m(\mathbb{R}^n)$ kompakt destekli ve $\mathbf{M}(T) + \mathbf{M}(\partial T) < \infty$ olsun. $f \colon \operatorname{supp} T \to \mathbb{R}^p$, $L$ sabitiyle Lipschitz olsun. Öyle yalnız bir $f_\# T$ akımı vardır ki, $\operatorname{supp} T$ üzerinde $f$'ye düzgün yakınsayan ve $\sup_j \sup_{\operatorname{supp} T} \lVert D f_j \rVert < \infty$ koşulunu sağlayan bütün pürüzsüz $f_j \colon \mathbb{R}^n \to \mathbb{R}^p$ dönüşüm dizileri için $f_{j\#} T \to f_\# T$ olur. Bu akım şunları sağlar:
$$ \partial f_\# T = f_\# \partial T , \qquad \mathbf{M}(f_\# T) \le L^m \, \mathbf{M}(T) , \qquad \operatorname{supp} f_\# T \subset f(\operatorname{supp} T) . $$ {#eq:curr-lipschitz-image}
$g \colon f(\operatorname{supp} T) \to \mathbb{R}^q$ Lipschitz ise $(g \circ f)_\# T = g_\#(f_\# T)$ olur.
:::

::: proof
Böyle diziler vardır. $f$'yi aynı $L$ sabitiyle $\mathbb{R}^n$'ye genişletin (@thm:lipf-kirszbraun). $f_j = f * \rho_{1/j}$ yumuşatmaları $f$'ye düzgün yakınsar ve Lipschitz sabitleri $L$'dir.

$(f_j)$ ve $(g_j)$ iddiadaki gibi iki dizi olsun ve $L'$ bütün türevler için bir sınır olsun. $\delta_{ij}$, $|g_j - f_i|$'nin $\operatorname{supp} T$ üzerindeki supremumu olsun. $f_i$'den $g_j$'ye afin homotopi ve $T$ ile $\partial T$ için @eq:curr-affine-homotopy şunu verir:
$$ g_{j\#} T - f_{i\#} T = \partial Q + R , \quad \mathbf{M}(Q) \le \delta_{ij} L'^m \, \mathbf{M}(T) , \quad \mathbf{M}(R) \le \delta_{ij} L'^{m-1} \, \mathbf{M}(\partial T) , $$ {#eq:curr-cauchy}
burada $m = 0$ için $R = 0$'dır. Böylece her $\omega \in \mathcal{D}^m(\mathbb{R}^p)$ için şu geçerlidir:
$$ |g_{j\#} T(\omega) - f_{i\#} T(\omega)| \le \mathbf{M}(Q) \sup \lVert d\omega \rVert + \mathbf{M}(R) \sup \lVert \omega \rVert \to 0 \qquad (i, j \to \infty) . $$
$g_j = f_j$ alınırsa bu, $f_{j\#} T(\omega)$'nın bir Cauchy dizisi olduğunu gösterir. Genel durumda ise bütün dizilerin aynı $f_\# T(\omega)$ limitine sahip olduğunu gösterir. Yumuşatmalar için @eq:curr-image-mass gereğince $|f_\# T(\omega)| \le L^m \mathbf{M}(T) \sup \lVert \omega \rVert$ olur. Demek ki $f_\# T$, iddiadaki sınırı sağlayan bir akımdır. Akımın sınırı için formül limite geçer, çünkü $\partial T$ aynı türden bir akımdır. $\operatorname{supp} \omega$, $f(\operatorname{supp} T)$ kompakt kümesiyle kesişmiyorsa, büyük $j$ için $f_j(\operatorname{supp} T)$ ile de kesişmez ve $f_\# T(\omega) = 0$ olur.

Son iddia için $g_i$'ler, $g$'nin bir genişlemesinin yumuşatmaları olsun. $i$'yi sabit tutalım; $g_i \circ f_j$ dönüşümleri, türevleri sınırlı kalarak $g_i \circ f$'ye yakınsar. Böylece $g_{i\#}(f_\# T) = \lim_j g_{i\#}(f_{j\#} T) = \lim_j (g_i \circ f_j)_\# T = (g_i \circ f)_\# T$ olur. Sol taraf $i \to \infty$ için $g_\#(f_\# T)$'ye yakınsar. Sağda $j(i)$'yi o kadar büyük seçin ki $\operatorname{supp} T$ üzerinde $|g_i \circ f_{j(i)} - g_i \circ f| \le \frac1i$ olsun ve $(g_i \circ f_{j(i)})_\# T(\omega)$'nın $(g_i \circ f)_\# T(\omega)$'ya uzaklığı $\frac1i$'yi aşmasın. $g_i \circ f_{j(i)}$ dönüşümleri $g \circ f$'ye yakınsar, bu yüzden limit $(g \circ f)_\# T(\omega)$'dır.
:::

@eq:curr-homotopy formülü ve @eq:curr-affine-homotopy sınırı, aynı limitle, Lipschitz $f, g$ dönüşümleri ve böyle $T$ için de geçerlidir. Özel olarak $f_\# T$ yalnızca $f$'nin $\operatorname{supp} T$ üzerindeki değerlerine bağlıdır. $\mathbf{M}(\partial T) < \infty$ koşulu gereklidir. $\mathbb{R}^2$ üzerinde $T(\omega) = \omega_1(0)$ için görüntü, $f(0)$ noktasındaki $\partial_1 f(0)$ vektörü olmalıdır, oysa bir Lipschitz dönüşümünün bu türevi olması gerekmez.

::: check chk:curr-pushforward
1. $f(x, y) = (x, 0)$ olsun ve $S$ birim çember olsun. $f_\#[\![S]\!]$'yi iki yolla hesaplayın: üst ve alt yarım çemberden ve $f_\#[\![D]\!]$'nin sınırından.
2. Doğru parçası $e_1$'den $0$'a giderse @ex:curr-moving-segment içindeki hangi işaretler değişir?
3. @cor:curr-cone içinde koninin kütlesi için verilen üst sınır, bir çember ve merkezi için bir eşitlik midir? Peki bir kare ve merkezi için?
:::
