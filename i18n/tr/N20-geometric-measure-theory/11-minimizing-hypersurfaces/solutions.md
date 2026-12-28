---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/solutions.md
source_hash: "2426239a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mnsr-opening
1. $1 - \sin \frac\theta2 = \frac12$ olması gerekir, dolayısıyla $\theta = 60°$.
2. $|a - b| < |a| + |b|$ üçgen eşitsizliği. Eşitsizlik kesindir, çünkü $0 < \theta < 180°$ olduğundan iki yön birbirine zıt değildir.
3. O zaman her iki sınırın da alanı sonsuzdur ve onları karşılaştıramayız. Yalnızca sınırlı bir kümede farklı olan kümeleri karşılaştırırız.
:::

::: answer chk:mnsr-minimizers
1. $\mathbb{R}^2$ içinde en küçükleyen değildir, çünkü $\emptyset$ çevresi $0$ olan bir rakiptir. Bir sınır noktasının çevresindeki küçük bir diskte sınır bir yaydır. Bu yayın bir parçasını, daha kısa olan kirişiyle değiştiririz. Dolayısıyla orada da en küçükleyen değildir.
2. Evet. $W \Subset V$ ise $W \Subset U$ olur ve $W$ içindeki rakipler aynıdır.
3. $E_j$ için @prop:mnsr-density ile verilen alt sınırları kullanır. $E_j = B(\frac1j e_1, \frac1j)$ diskleri için $0 \in \partial E_j$ ve $|E_j| \to 0$ olur.
:::

::: answer chk:mnsr-graphs
1. $\mathbb{R}^n$ içindeki bir rakip, $\partial D \times \mathbb{R}$ yakınında $E$'den farklı olabilir. Orada $X$ alanı tanımlı değildir.
2. @eq:mnsr-weak-equation zayıf denklemi. Burada $u'$, $x < 0$ için $-1$ ve $x > 0$ için $1$'dir. İntegral $\frac{1}{\sqrt2} \big( \int_0^\infty \varphi' - \int_{-\infty}^0 \varphi' \big) = -\sqrt2 \, \varphi(0)$ olur ve bunun her $\varphi$ için $0$ olduğu doğru değildir.
3. $(0, 0)$ üzerinde $\nabla u = 0$ ve $\nu = (0, 0, 1)$ olur. $(\frac\pi4, 0)$ üzerinde $\nabla u = (-1, 0)$ ve $\nu = \frac{1}{\sqrt2} (1, 0, 1)$ olur.
:::

::: answer chk:mnsr-epsilon
1. Normal, her sınır noktasında $\nu'$'dür ve sınırın yuvar içindeki alanı $\omega_{n-1}$'dir. Dolayısıyla fazlalık $\omega_{n-1} |\nu' - \nu|^2$ olur. Yalnızca $\nu' = \nu$ için $0$'dır.
2. Kütle için olan sınır. $B(0, r)$ içinde haçın uzunluğu $4r$, bir doğrunun uzunluğu $2r$'dir. Oran her $r$ için $2$'dir. Eğim fazlalığı da küçük değildir: $T$ olarak iki doğrudan biri alınırsa öbür doğru için $|P_S - P_T|^2 = 2$ olur.
3. Hayır. Bir sayının var olduğunu çelişkiyle gösterir. Kompaktlık teoremi yakınsama hızı vermez.
:::

::: answer chk:mnsr-cones
1. Artış $0$'dır. $y - x$ vektörü sınıra teğettir ve oran bütün yarıçaplar için $\omega_{n-1}$'dir.
2. Sınır, $Q \times \mathbb{R}$ içinde pürüzsüz bir grafiktir, dolayısıyla bütün noktalar regülerdir. Her büyütme konisi, normali yüzeyin o noktadaki normali olan bir yarı uzaydır.
3. @thm:mnsr-cones içindeki 1. madde gereğince $1$'den küçük bir değeri yoktur. Bir küçültme limiti, $0$'daki yoğunluğu $\Theta_\infty(E)$ olan en küçükleyen bir konidir. Yarı uzay değilse tekildir ve @exr:mnsr-density-gap alıştırması $\Theta_\infty(E) \ge 1 + \varepsilon$ verir. Dolayısıyla $1$ ile $1 + \varepsilon$ arasında bir değer yoktur.
:::

::: answer chk:mnsr-dimension-reduction
1. $n = N$ için 3. madde, her $s > 0$ için $\mathcal{H}^s(\operatorname{sing}(E)) = 0$ olduğunu söylerdi. Bu özelliğe sahip bir kümenin yığılma noktaları olabilir, örneğin $\{ 0 \} \cup \{ \frac1j \}$. 2. madde bunları dışlar.
2. Son adımda. $\sigma > 0$ ile $\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$ olmasından bir $p \ne 0$ noktası elde ederiz. $\sigma = 0$ için $\{ 0 \}$ kümesinin ölçüsü pozitiftir ve böyle bir nokta bulunmayabilir.
3. Teoremin varsayımı yalnızca $N \le k$ için sağlanabilir. Dolayısıyla yöntem $n - k$'den daha iyi bir sınır vermez.
:::

::: answer chk:mnsr-low
1. Hayır. @ex:mnsr-strip gereğince şerit, düzlemde en küçükleyen değildir.
2. $C$ kümesi her ışının bir yanında kalır. Dolayısıyla her ışın, $C$ içindeki bir dilimi tümleyendeki bir dilimden ayırır. Bir tam turdan sonra ilk dilime geri döneriz, bu yüzden değişimlerin sayısı çifttir.
3. Her $n \ge 4$ için. $n = 4$ için tekil noktalar yalıtılmıştır ve $n \ge 5$ için bir noktanın boyutu $0 \le n - 4$'tür.
:::

::: answer chk:mnsr-almost
1. Evet. Bir küme ile tümleyeninin çevresi aynıdır ve $E^c \Delta F^c = E \Delta F$ olur.
2. Onarım, $F$'yi $B$ yuvarı içinde değiştirmemelidir. Yuvar, iki $B_i$ yuvarından biriyle kesişebilir; o zaman öbürünü kullanırız.
3. Hayır. 1. cevap gereğince $E$'nin köşedeki açısının $\theta < 180°$ olduğunu varsayabiliriz. Kenarlar doğru parçaları olsun. $t$ uzaklığındaki bir kesme $s(\theta) \, t$ kadar kazandırır ve alanı $\frac12 t^2 \sin \theta$ kadar değiştirir. Küçük $t$ için $s(\theta) \, t > \frac12 \Lambda t^2 \sin \theta$ olur. Eğri kenarlar için kazanılan uzunluk yalnızca $t$'ye göre küçük olan terimler kadar değişir.
:::

::: answer chk:mnsr-computing
1. $u_x$ ya da $u_y$ çarpanı içeren bütün terimler. Geriye $d_{xx} + d_{yy}$ kalır, dolayısıyla orada Newton yöntemi değişim için Laplace denklemini çözer.
2. $t$ uzunluğundaki her kenarın maliyeti $\sqrt2 \, t$'dir. Yatay olan ve uzunluğu $\sqrt2 \, t$ olan kirişin maliyeti de budur. Kesme $\sqrt2 \, t$ kadar kazandırır.
3. $Q$'nun kenarlarında fonksiyon sonlu değildir, dolayısıyla veri yoktur. Kenarların yakınında türevlerin bir sınırı yoktur ve merkezî farkların hatasının da bir sınırı yoktur.
:::

## Alıştırmalar

::: solution exr:mnsr-right-angle
Üçgenin alanı $a = \frac12 t^2$'dir, dolayısıyla $t = \sqrt{2a}$. @eq:mnsr-saved gereğince kesme $(2 - \sqrt2) \sqrt{2a} = 2(\sqrt2 - 1) \sqrt{a}$ kadar kazandırır; bu da yaklaşık $0.82843 \sqrt a$'dır.
:::

::: solution exr:mnsr-half-space
$X = \nu$ alanının uzunluğu $1$, diverjansı $0$'dır ve alan $\partial H$ üzerinde $\nu_H$'ye eşittir. $F$, $W$ içinde $P(F; W) < \infty$ olan bir rakip ve $A = \overline{H \Delta F}$ olsun. $0 \le \zeta \le 1$ ve $A$ yakınında $\zeta = 1$ olan bir $\zeta \in C_c^\infty(W)$ alın. $A$ üzerinde $\operatorname{div}(\zeta \nu) = 0$ olduğundan her iki küme de $\operatorname{div}(\zeta \nu)$ için aynı integrali verir. Dolayısıyla
$$ \int \zeta \, d|D1_H| = \int \zeta \, \nu \cdot \nu_F \, d|D1_F| \le \int \zeta \, d|D1_F| . $$
$A$ dışında iki ölçü aynıdır. Buradan $P(H; A) \le P(F; A)$ çıkar ve bu, @eq:mnsr-compact-form eşitsizliğidir.
:::

::: solution exr:mnsr-complement
$F$, $W$ içinde $E^c$ için bir rakipse $F^c$ de $E$ için bir rakiptir, çünkü $E \Delta F^c = E^c \Delta F$ olur. Tümleyen alınca çevre değişmez. Dolayısıyla $P(E^c; W) = P(E; W) \le P(F^c; W) = P(F; W)$. @eq:mnsr-boundary koşulu da değişmez.

Kesişim genel olarak en küçükleyen değildir. @ex:mnsr-strip içindeki şerit, iki yarı düzlemin kesişimidir.
:::

::: solution exr:mnsr-saddle
$s = |x|$ ile $|\nabla u|^2 = 4x_1^2 + 4x_2^2 = 4s^2$ olur. Dolayısıyla alan şudur:
$$ 2\pi \int_0^\rho s \sqrt{1 + 4s^2} \, ds = \frac\pi6 \Big( (1 + 4\rho^2)^{3/2} - 1 \Big) = \pi\rho^2 + \pi\rho^4 + O(\rho^6) . $$
Burada $(1 + q)^{3/2} = 1 + \frac32 q + \frac38 q^2 + O(q^3)$ açılımını $q = 4\rho^2$ ile kullandık.
:::

::: solution exr:mnsr-two-planes
Sınır, her birinin alanı $\omega_{n-1} R^{n-1}$ olan iki disk kaybeder. Silindirin, alanı $(n-1) \omega_{n-1} R^{n-2} d$ olan yan yüzeyini kazanır. Çevre ancak ve ancak $2R > (n-1) d$ ise azalır, yani
$$ \frac Rd > \frac{n-1}{2} . $$
Dolayısıyla $E$, $\mathbb{R}^n$ içinde en küçükleyen değildir. $n = 2$ için $2R > d$ koşulu, @ex:mnsr-strip içindeki koşulun $L = 2R$ hâlidir.
:::

::: solution exr:mnsr-upper-bound
$B_\rho = B(x, \rho)$ olsun. $E$ ve tümleyeni için @eq:mnsr-cap-bound gereğince, hemen her $\rho < r$ için
$$ P(E; B_\rho) \le \mathcal{H}^{n-1}(E \cap \partial B_\rho) , \qquad P(E; B_\rho) \le \mathcal{H}^{n-1}(\partial B_\rho \setminus E) $$
olur. Sağ tarafların toplamı $n \omega_n \rho^{n-1}$'dir. Dolayısıyla $P(E; B_\rho) \le \frac12 n \omega_n \rho^{n-1}$. $\rho$ böyle yarıçaplar boyunca $r$'ye artsın. O zaman $P(E; B_\rho) \to P(E; B_r)$ olur, çünkü $B_\rho$ yuvarları $B_r$'yi doldurur.

$n = 2$ için sınır $\pi r$'dir, yani çemberin yarısıdır. Bir yarı düzlem için bu değer, çap olan $2r$'dir.
:::

::: solution exr:mnsr-infinite-volume
$\partial E = \emptyset$ ise $\mathbb{R}^n$, Kısım 11.2'deki ayrık $U_1$ ve $U_0$ açık kümelerinin birleşimidir. $\mathbb{R}^n$ bağlantılıdır ve $|E| > 0$'dır, dolayısıyla $U_1 = \mathbb{R}^n$ olur ve $E$'nin tümleyeni bir sıfır kümesidir. Bir $x \in \partial E$ noktası varsa @prop:mnsr-density gereğince her $r > 0$ için $|E| \ge |E \cap B(x, r)| \ge c_n r^n$ olur. Her iki durumda da $|E| = \infty$.
:::

::: solution exr:mnsr-revolution
1. $g$ pürüzsüz ve kompakt destekli olsun. $\rho + \varepsilon g$'nin alanının $\varepsilon = 0$'daki türevi şudur:
$$ 2\pi \int \Big( g \sqrt{1 + \rho'^2} + \frac{\rho \rho' g'}{\sqrt{1 + \rho'^2}} \Big) ds = 2\pi \int g \, \Big( \sqrt{1 + \rho'^2} - \Big( \frac{\rho \rho'}{\sqrt{1 + \rho'^2}} \Big)' \, \Big) ds . $$
Dolayısıyla parantez $0$'dır. $\big( \rho' (1 + \rho'^2)^{-1/2} \big)' = \rho'' (1 + \rho'^2)^{-3/2}$ olur. Dolayısıyla parantez $(1 + \rho'^2)^{-3/2} \big( (1 + \rho'^2)^2 - \rho'^2 (1 + \rho'^2) - \rho \rho'' \big)$'dür ve bu $(1 + \rho'^2)^{-3/2} (1 + \rho'^2 - \rho\rho'')$ eder. Bu, denklemi verir.

$q = \rho (1 + \rho'^2)^{-1/2}$ fonksiyonunun türevi $\rho' (1 + \rho'^2)^{-3/2} (1 + \rho'^2 - \rho\rho'') = 0$'dır. Dolayısıyla bir $a > 0$ sabitiyle $q = a$ ve $\rho \ge a$ olur. Denklem $\rho'' = \frac{1 + \rho'^2}{\rho} = \frac{\rho}{a^2}$ verir. Dolayısıyla $\rho(s) = c_1 e^{s/a} + c_2 e^{-s/a}$. $\rho^2 - a^2 \rho'^2 = a^2$ koşulu $4 c_1 c_2 = a^2$ verir, $\rho > 0$ ise $c_1, c_2 > 0$ verir. $c_1 = \frac a2 e^{-b/a}$ ile bu, $\rho(s) = a \cosh \frac{s-b}{a}$ olur. Böyle her fonksiyon bir çözümdür.

2. Hayır. @cor:mnsr-low gereğince $\mathbb{R}^3$ içinde sınırı boş olmayan bir en küçükleyen, bir yarı uzaydır.
:::

::: solution exr:mnsr-arc
1. $g > 0$ bir çözüm olsun. $\sin \frac{\pi\varphi}{\theta}$ ile çarpın ve iki kez kısmi integrasyon yapın. Sınır terimleri sıfır olur ve $\lambda \int g \sin \frac{\pi\varphi}{\theta} = \frac{\pi^2}{\theta^2} \int g \sin \frac{\pi\varphi}{\theta}$ elde edilir. İntegral pozitiftir, dolayısıyla $\lambda = \frac{\pi^2}{\theta^2}$. Bu $\lambda$ için çözüm, $c > 0$ olmak üzere $g = c \sin \frac{\pi\varphi}{\theta}$'dır.
2. Kutupsal koordinatlarda $\Delta u = r^{\alpha-2} (\alpha^2 g + g'')$ olur. Dolayısıyla $-g'' = \alpha^2 g$ ve 1. madde $\alpha = \pm\frac\pi\theta$ verir. Derece yalnızca $\alpha = 1$, yani $\theta = \pi$ için $1$'dir. O zaman fonksiyon, yarı düzlemin kenarına olan uzaklığın bir katıdır.
:::

::: solution exr:mnsr-plane
@cor:mnsr-low gereğince $\operatorname{sing}(E) = \emptyset$. Her noktanın yakınında $\partial E$, teğet doğrusu üzerinde bir grafiktir ve @thm:mnsr-lipschitz-smooth gereğince fonksiyon afindir. Dolayısıyla $\partial E$, noktalarının her birinin yakınında bir doğru parçasıdır. Böyle bir parçanın $l$ doğrusu üzerinde bulunan ve yakınında $\partial E$'nin $l$'nin bir parçası olduğu $\partial E$ noktalarının kümesi, $l$ içinde açık ve kapalıdır. Dolayısıyla $l \subset \partial E$ olur ve $\partial E$ doğruların bir birleşimidir. Bunların herhangi ikisi kesişemez, çünkü ortak nokta tekil değildir. Dolayısıyla bütün doğrular paraleldir.

En az iki doğru olduğunu varsayalım. Bunlar yığılmaz, çünkü $\partial E$'nin her noktasının yalnız bir parça içeren bir komşuluğu vardır. Dolayısıyla bunlardan ikisi komşudur ve aralarındaki şerit $E$ içinde ya da tümleyende kalır. Şeridin $E$ içinde kaldığını varsayabiliriz, çünkü $E$'nin tümleyeni de bir en küçükleyendir. $d$ şeridin genişliği olsun. $E$'den, kapalı şerit içindeki, uzunluğu $L > d$ olan bir dikdörtgeni çıkarın. Bu, @ex:mnsr-strip içindeki gibi $2L - 2d > 0$ kadar kazandırır. Bu bir çelişkidir, dolayısıyla $\partial E$ tek bir doğrudur. $E$ kümesi onun bir yanında kalır ve bir yarı düzlemdir.
:::

::: solution exr:mnsr-difference
$G(p) = \sqrt{1 + |p|^2}$ ve $p_s = \nabla u + s \nabla w$ olsun. O zaman
$$ \nabla G(\nabla v) - \nabla G(\nabla u) = \int_0^1 \frac{d}{ds} \nabla G(p_s) \, ds = A \nabla w , \qquad A(z) = \int_0^1 D^2G(p_s(z)) \, ds . $$
Sol tarafın diverjansı $0$'dır, çünkü $u$ ve $v$ denklemi çözer. Şu matris simetriktir:
$$ D^2G(p) = \frac{1}{\sqrt{1 + |p|^2}} \Big( I - \frac{p p^T}{1 + |p|^2} \Big) $$
Özdeğeri $p$ yönünde $(1 + |p|^2)^{-3/2}$, $p$'ye ortogonal yönlerde $(1 + |p|^2)^{-1/2}$'dir. Dolayısıyla $A(z)$ simetrik ve pozitif tanımlıdır.
:::

::: solution exr:mnsr-limit
1. Her kompakt küme, büyük $j$ için $B(0, R_j)$ içinde kalır. Dolayısıyla $U = \mathbb{R}^n$ ile @thm:mnsr-compactness, limiti $E$ olan bir alt dizi verir ve $E$, $\mathbb{R}^n$ içinde bir en küçükleyendir. $x_j = 0$ ile 4. madde gereğince $0 \in \partial E$ olur. Dolayısıyla her $r$ için $|E \cap B(0, r)| \ge c_n r^n$ ve $|B(0, r) \setminus E| \ge c_n r^n$ olur ve her iki hacim de sonsuzdur.
2. $E_j = B(\frac1j e_1, \frac1j)$ yuvarları için $0 \in \partial E_j$ ve $P(E_j) = n \omega_n j^{1-n} \to 0$ olur. Bunlar boş kümeye yakınsar.
:::

::: solution exr:mnsr-ball-almost
Boş küme, büyük bir yuvarda bir rakiptir ve $P(\emptyset) = 0 < P(B)$ olur. Dolayısıyla $B$ en küçükleyen değildir.

$X$ alanı Lipschitz'dir, $|X| \le 1$ sağlar ve $\partial B$ üzerinde $X = \nu_B$ olur. Diverjansı $|y| < \rho$ için $\frac n\rho$, $|y| > \rho$ için $\frac{n-1}{|y|}$'dir. Dolayısıyla hemen her yerde $0 \le \operatorname{div} X \le \frac n\rho$ olur. $X_h$, $X$'in bir yumuşatıcıyla evrişimi olsun. Bu alan pürüzsüzdür, aynı sınırları sağlar ve düzgün olarak $X_h \to X$ olur. $F$, $W$ yuvarı içinde $B$ için $P(F; W) < \infty$ olan bir rakip olsun ve $0 \le \zeta \le 1$ ile $\overline{B \Delta F}$ yakınında $\zeta = 1$ koşullarını sağlayan bir $\zeta \in C_c^\infty(W)$ alın. @eq:fper-normal gereğince
$$ \int \zeta \, d|D1_F| - \int \zeta X_h \cdot \nu_B \, d|D1_B| \ge \int_F \operatorname{div}(\zeta X_h) \, dy - \int_B \operatorname{div}(\zeta X_h) \, dy . $$
İki küme yalnızca $\zeta = 1$ olan yerde farklıdır. Dolayısıyla sağ taraf şudur:
$$ \int_{F \setminus B} \operatorname{div} X_h \, dy - \int_{B \setminus F} \operatorname{div} X_h \, dy \ge -\frac n\rho |B \setminus F| . $$
$h \to 0$ olsun. O zaman $\int \zeta \, d|D1_B| \le \int \zeta \, d|D1_F| + \frac n\rho |B \Delta F|$ olur ve $\overline{B \Delta F}$ dışında iki ölçü aynıdır. Bu, her yarıçap için $\Lambda = \frac n\rho$ ile @eq:mnsr-almost eşitsizliğidir.

Büyük bir yuvarda $F = \emptyset$ için @eq:mnsr-almost, $n \omega_n \rho^{n-1} \le \Lambda \omega_n \rho^n$, yani $\Lambda \ge \frac n\rho$ olduğunu söyler.
:::

::: solution exr:mnsr-scherk-newton
Program aşağıdaki en büyük hataları verir.

| bir kenardaki adım sayısı | $L = 1$ | $L = 1.3$ | $L = 1.5$ |
| --- | --- | --- | --- |
| $8$ | $0.00069$ | $0.0101$ | $0.110$ |
| $16$ | $0.00018$ | $0.0036$ | $0.078$ |
| $32$ | $0.00005$ | $0.0009$ | $0.029$ |

Newton yöntemi $\tau = 10^{-10}$ için $4$, $5$ ve $6$ adım gerektirir. $L = 1.3$ için hataların son oranı $3.94$'tür, dolayısıyla $2$ mertebesi görülür. $L = 1.5$ için oranlar $1.4$ ve $2.7$'dir ve ızgara bu kural için fazla kabadır. En büyük gradyan, köşelerde $\sqrt2 \tan L$'dir. Bu değer $L = 1$ için $2.2$, $L = 1.3$ için $5.1$ ve $L = 1.5$ için $19.9$'dur. Farkların hatasını belirleyen yüksek mertebeden türevler daha da hızlı büyür. $L \to \frac\pi2$ için bunların bir sınırı yoktur.
:::

::: solution exr:mnsr-monotone
$B_r = B(0, r)$ olsun. $\partial E \setminus \{ 0 \}$ üzerinde $|y|$'ye uygulanan Sard teoremi gereğince $\partial B_r$ küresi, hemen her $r$ için $\partial E$ ile transversal olarak kesişir. Böyle bir $r$ alırız ve $p$'nin $r$'de türevlenebilir olmasını da isteyebiliriz. O zaman $\Gamma = \partial E \cap \partial B_r$, kürenin kompakt ve pürüzsüz bir hiperyüzeyidir. $F$, $B_r$ dışında $E$ ile aynı olsun ve $B_r$ içinde $\{ sy : y \in E \cap \partial B_r, \, 0 < s < 1 \}$ konisi olsun. Kürenin her iki yanında $F$'nin izi $E \cap \partial B_r$'dir. Dolayısıyla küre, $F$'nin çevresinden hiç pay taşımaz. $B_r$ içindeki sınır, $\Gamma$ üzerindeki konidir ve alanı şudur:
$$ P(F; B_r) = \int_0^r \Big( \frac sr \Big)^{n-2} \mathcal{H}^{n-2}(\Gamma) \, ds = \frac{r}{n-1} \, \mathcal{H}^{n-2}(\Gamma) . $$
$F$ kümesi bir rakiptir, dolayısıyla $p(r) \le P(F; B_r)$.

$\nabla^T |y|$, $\partial E$ üzerindeki teğetsel gradyan olsun. Uzunluğu en çok $1$'dir. $\partial E$'nin bu gradyanın $0$ olmadığı parçası üzerinde koalan formülü şunu verir:
$$ p(\sigma) - p(\rho) \ge \int_\rho^\sigma \int_{\partial E \cap \partial B_r} \frac{1}{\big| \nabla^T |y| \big|} \, d\mathcal{H}^{n-2} \, dr \ge \int_\rho^\sigma \mathcal{H}^{n-2}(\partial E \cap \partial B_r) \, dr . $$
Dolayısıyla hemen her $r$ için $p'(r) \ge \mathcal{H}^{n-2}(\partial E \cap \partial B_r)$ olur. Birlikte $p \le \frac{r}{n-1} p'$ elde edilir.

@prop:mnsr-density gereğince $p > 0$. $\log p$ fonksiyonu azalmaz, dolayısıyla $\rho < \sigma$ için
$$ \log p(\sigma) - \log p(\rho) \ge \int_\rho^\sigma \frac{p'}{p} \, dr \ge (n-1) \log \frac\sigma\rho . $$
Bu, $\rho^{1-n} p(\rho) \le \sigma^{1-n} p(\sigma)$ olduğunu söyler.
:::

::: solution exr:mnsr-density-gap
@thm:mnsr-cones içindeki 1. madde gereğince $\Theta(E, x) \ge 1$. Böyle bir $\varepsilon$ olmadığını varsayalım. O zaman $U_j \subset \mathbb{R}^n$ açık kümelerinde öyle $E_j$ en küçükleyenleri ve öyle $x_j \in \operatorname{sing}(E_j)$ noktaları vardır ki $\Theta(E_j, x_j) \to 1$ olur. $C_j$, $E_j$'nin $x_j$'deki bir büyütme konisi olsun. @lem:mnsr-singular-limits gereğince bu, tekil bir en küçükleyen konidir ve her $s > 0$ için $P(C_j; B(0, s)) = \Theta(E_j, x_j) \, \omega_{n-1} s^{n-1}$ olur.

@thm:mnsr-compactness gereğince $C_j$'nin bir alt dizisi, $\mathbb{R}^n$ içindeki bir $C$ en küçükleyenine yakınsar. @lem:mnsr-singular-limits gereğince $0 \in \operatorname{sing}(C)$ olur. Sayılabilir sayıda değer dışında bütün $s$ için $P(C; \partial B(0, s)) = 0$ ve dolayısıyla $P(C; B(0, s)) = \lim_j P(C_j; B(0, s)) = \omega_{n-1} s^{n-1}$ olur. Buradan $\Theta(C, 0) = 1$ çıkar ve @cor:mnsr-regular-cone gereğince $0$, $C$'nin regüler bir noktasıdır. Bu bir çelişkidir. $\mathbb{R}^n$ içinde tekil en küçükleyen yoksa gösterilecek bir şey yoktur ve her $\varepsilon$ işe yarar.
:::

::: solution exr:mnsr-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.Tactic

theorem cut_saves (a b c : ℝ) (ha : 0 < a) (hb : 0 < b) (hc : -1 < c) :
    Real.sqrt (a ^ 2 + b ^ 2 - 2 * a * b * c) < a + b := by
  rw [Real.sqrt_lt' (by positivity)]
  nlinarith [mul_pos (mul_pos ha hb) (by linarith : (0 : ℝ) < 1 + c)]
```
İspat kareleri karşılaştırır: $(a + b)^2 - (a^2 + b^2 - 2abc) = 2ab(1 + c) > 0$. $c = \cos \theta$ ile sol taraf, iki ışın üzerinde $a$ ve $b$ uzaklıklarındaki noktalar arasındaki kirişin uzunluğudur. Dolayısıyla $0 < \theta < 180°$ olan bir köşeden geçen her kesme, uzaklıklar farklı olduğunda da bir şey kazandırır.
:::

::: solution exr:mnsr-plane-of-singular-points
1. @thm:mnsr-dimension-reduction içindeki 2. madde gereğince $\operatorname{sing}(C)$ kümesinin yığılma noktası yoktur. Bu küme homotetiler altında değişmezdir, dolayısıyla $0$ dışında nokta içermez ve $\operatorname{sing}(C) = \{ 0 \}$ olur. @lem:mnsr-product sonucunu iki kez kullanırız: $E$ bir en küçükleyendir ve $\operatorname{sing}(E) = \{ 0 \} \times \mathbb{R}^2$. Kapalı birim yuvarda bu bir disktir ve ölçüsü $\pi$'dir. Boyut $2 = (N + 2) - N$'dir. Dolayısıyla sınıra ulaşılır.
2. $E$ kümesi, $(0, q)$ ile ötelemeler altında ve homotetiler altında değişmez. Dolayısıyla her $r$ için $E_{(0,q),r} = E$ olur ve yalnız bir büyütme konisi vardır, o da $E$'dir. $y \ne 0$ olan $(y, q)$ noktaları regülerdir, dolayısıyla orada büyütme konisi $\{ (z, q') : z \cdot \nu_C(y) < 0 \}$ yarı uzayıdır.
3. $0$ noktası $\mathcal{H}^2$ için bir sıfır kümesidir. Dolayısıyla @lem:mnsr-content gereğince $p \ne 0$ olan bir $p \in \operatorname{sing}(K)$ ve $p$'de $\mathcal{H}^2(\operatorname{sing}(K^*)) > 0$ olan bir $K^*$ büyütme konisi vardır. @lem:mnsr-split gereğince, bir dönmeden sonra $K^* = K' \times \mathbb{R}$ ve $\operatorname{sing}(K^*) = \operatorname{sing}(K') \times \mathbb{R}$ olur; burada $K'$, $\mathbb{R}^{N+1}$ içinde en küçükleyen bir konidir. $\mathcal{H}^1(\operatorname{sing}(K')) = 0$ ise $\sigma = 2$ ile @eq:mnsr-product-cover, $\mathcal{H}^2(\operatorname{sing}(K^*)) = 0$ verir. Dolayısıyla $\mathcal{H}^1(\operatorname{sing}(K')) > 0$ olur ve $\operatorname{sing}(K')$ içinde bir $q \ne 0$ noktası vardır. @lem:mnsr-split gereğince $K'$'nün $q$'daki bir büyütme konisi, $\mathbb{R}^N$ içindeki tekil bir en küçükleyen $C'$ konisiyle $C' \times \mathbb{R}$'dir. Aynı yarıçaplar, $K^* = K' \times \mathbb{R}$'nin $(q, 0)$ noktasında $C' \times \mathbb{R} \times \mathbb{R} = C' \times \mathbb{R}^2$ büyütme konisini verir.
4. $\operatorname{sing}(K) = \{ 0 \}$ ise $p \ne 0$ olan bir nokta yoktur ve $0$'daki büyütme yine $K$'dir. Hiçbir adım boyutu küçültmez.
:::
