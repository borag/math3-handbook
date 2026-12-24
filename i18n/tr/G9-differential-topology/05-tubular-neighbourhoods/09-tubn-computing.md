---
title: Bir tüp ne kadar kalın olabilir?
source: content/G9-differential-topology/05-tubular-neighbourhoods/09-tubn-computing.md
source_hash: "d35cc8cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:tubn-tubular bir tüp verir ama tüpün ne kadar kalın olduğunu söylemez. $\mathbb{R}^n$'nin kompakt bir altmanifoldu için en büyük bir kalınlık vardır. Bu, hesaplayabildiğimiz ve bir programın sonlu bir nokta kümesinden sınırlayabildiği bir sayıdır.

## Erişim

$S \subset \mathbb{R}^n$ sınırı olmayan, boş olmayan kompakt bir altmanifold olsun. $d(y)$, $y$'nin $S$'ye uzaklığı, $U_r$ de $d(y) < r$ koşulunu sağlayan $y$ noktalarının kümesi olsun. $S$ kompakt olduğundan her $y$'nin bir en yakın noktası $z \in S$ vardır. O zaman $y - z$, $T_zS$'ye ortogonaldir, çünkü $z$, $S$ üzerinde $y$'ye uzaklığın bir kritik noktasıdır. Bir $y$ noktasının birkaç en yakın noktası olabilir: bir çemberin bütün noktaları, merkezine en yakın noktalardır.

$U_r$'nin her noktasının $S$ içinde yalnız bir en yakın noktası olacak şekildeki $r > 0$ sayılarının en küçük üst sınırı $\tau$'ya, $S$ için **altmanifoldun erişimi** (reach of a submanifold) denir. Tek noktalı bir küme için $\tau = \infty$ olur. Şöyle tanımlayalım:
$$ E(z, v) = z + v , \qquad N_r = \{ (z, v) : z \in S, \ v \perp T_zS, \ |v| < r \} . $$ {#eq:tubn-normal-discs}

$S$'nin iki farklı $x$ ve $y$ noktası için $d(y - x, T_xS)$, $y - x$'in $T_xS$'ye ortogonal olan kısmının uzunluğu olsun. Şunu tanımlayalım:
$$ \varrho(x, y) = \frac{|y - x|^2}{2 \, d(y - x, T_xS)} , $$ {#eq:tubn-federer}
payda $0$ ise de $\varrho(x, y) = \infty$ olsun. Bu sayının $x$'i, $y$'yi ve $y - x$'in normal kısmını içeren düzlemde bir anlamı vardır. $y$'den geçen ve $T_xS$'ye $x$'te teğet olan çemberin yarıçapıdır.

::: theorem thm:tubn-reach (Erişim) {lean="none: Mathlib has no reach of a set"}
$S \subset \mathbb{R}^n$ kompakt, boş olmayan ve sınırı olmayan bir altmanifold, erişimi de $\tau$ olsun.

1. $\tau > 0$.
2. $E \colon N_\tau \to U_\tau$ dönüşümü bir difeomorfizmadır.
3. Hiçbir $r > \tau$ için $E$, $N_r$ üzerinde birebir değildir. Dolayısıyla $\tau$, normal disklerden oluşan bir tüpün en büyük sabit yarıçapıdır.
4. $\tau$, $\varrho(x, y)$ sayılarının $S$'nin farklı noktalarından oluşan bütün ikililer üzerindeki en büyük alt sınırıdır. Bu, Federer'in bir formülüdür [@federer1959].
:::

::: proof
*Madde 1.* @thm:vbd-tubular gereğince $E$, bir $\varepsilon > 0$ için $N_\varepsilon$ üzerinde birebirdir. $z$ ve $z'$, $y$'nin en yakın noktaları ve $d(y) < \varepsilon$ ise $E(z, y - z) = E(z', y - z')$ olur, dolayısıyla $z = z'$. Buna göre $\tau \geq \varepsilon$.

*Madde 2.* $w \in U_\tau$ için $\pi(w)$ en yakın nokta olsun. $\pi$ dönüşümü süreklidir: $w_j \to w$ ise $\pi(w_j)$ dizisinin kompakt $S$ içindeki her yığılma noktası $w$'nin bir en yakın noktasıdır, dolayısıyla $\pi(w)$'dir. $U_\tau$'dan $N_\tau$'ya giden $G(w) = (\pi(w), w - \pi(w))$ dönüşümü süreklidir ve $E \circ G = \mathrm{id}$ sağlanır. Dolayısıyla birebirdir ve her iki taraf $n$-manifold olduğundan açıktır (@thm:exc-invariance-domain).

$G$ örtendir. $z \in S$ olsun ve $u$, $T_zS$'ye ortogonal bir birim vektör olsun. $T$, $(z, tu) \in G(U_\tau)$ koşulunu sağlayan $t \in [0, \tau)$ sayılarının kümesi olsun. Bu küme $0$'ı içerir ve açıktır. Ayrıca $[0, \tau)$ içinde kapalıdır. Bunu görmek için $t_j \in T$ olmak üzere $t_j \to t$ olsun. O zaman bütün $s \in S$ için $|z + t_ju - s| \geq t_j$ olur, dolayısıyla $|z + tu - s| \geq t$. Buna göre $z$, $z + tu$'nun bir en yakın noktasıdır ve $t < \tau$ olduğundan başka en yakın nokta yoktur. Dolayısıyla $T = [0, \tau)$. Böylece $G$ birebir örtendir ve $E$ onun tersidir.

$E$'nin diferansiyeli tersinirdir. $a \mapsto x(a)$, $S$'nin $x(\mathbf{0}) = z$ koşulunu sağlayan bir yerel parametrelemesi olsun ve $(z, v) \in N_\tau$ olsun. $a \mapsto |z + v - x(a)|^2$ fonksiyonunun $\mathbf{0}$'da bir minimumu vardır, dolayısıyla ikinci türevlerinin matrisi orada pozitif yarı tanımlıdır:
$$ g_{ij} - \langle x_{ij}, v \rangle \geq 0 , \qquad g_{ij} = \langle x_i, x_j \rangle . $$ {#eq:tubn-focal}
Burada indisler $\mathbf{0}$'daki kısmi türevlerdir. Bu, uzunluğu $\tau$'dan küçük olan bütün normal vektörler için geçerlidir, dolayısıyla bir $\lambda > 1$ ile $\lambda v$ için de geçerlidir. $v$'nin matrisi, $(1 - \frac1\lambda) \, g$ ile $\lambda v$'nin matrisinin $\frac1\lambda$ katının toplamıdır, dolayısıyla pozitif tanımlıdır. $n_1(a), n_2(a), \dots$, $x(a)$'daki normal uzayın $a$'ya pürüzsüz biçimde bağlı bir tabanı olsun ve $E = x(a) + \sum c_k n_k(a)$ için $(a, c)$ koordinatlarını kullanalım. $c_k$ yönlerindeki türevler normal uzayı gerer. $a_i$ yönündeki türevin $x_j$ ile iç çarpımı şudur:
$$ g_{ij} + \sum_k c_k \langle \partial_i n_k, x_j \rangle = g_{ij} - \langle v, x_{ij} \rangle , $$ {#eq:tubn-focal-differential}
çünkü bütün $a$ için $\langle n_k, x_j \rangle = 0$. Bu matris tersinirdir, dolayısıyla $dE$, $(z, v)$'de tersinirdir. Buna göre $E$ bir difeomorfizmadır.

*Madde 3.* $r > \tau$ ise iki en yakın noktası $z$ ve $z'$ olan bir $w \in U_r$ noktası vardır. O zaman $E(z, w - z) = E(z', w - z')$.

*Madde 4.* $x \neq y$ ve $\varrho = \varrho(x, y) < \infty$ olsun. $u$, $y - x$'in normal kısmı yönündeki birim vektör ve $a = \langle y - x, u \rangle = d(y - x, T_xS)$ olsun. $t > 0$ için
$$ |x + tu - y|^2 = t^2 - 2ta + |y - x|^2 , $$ {#eq:tubn-ball}
ve bu sayı ancak ve ancak $t > \varrho$ ise $t^2$'den küçüktür. Dolayısıyla $t > \varrho$ için $x$ noktası $x + tu$'ya en yakın nokta değildir. $\varrho < \tau$ ise $t$'yi ikisinin arasında alalım: bu, $x = \pi(x + tu)$ olduğunu söyleyen madde 2 ile çelişir. Dolayısıyla bütün ikililer için $\tau \leq \varrho(x, y)$.

Şimdi $r > \tau$ olsun. $d(w) < r$ koşulunu sağlayan ve iki en yakın noktası $x$ ve $y$ olan bir $w$ noktası vardır. $v = w - x$ olsun. Bu vektör $x$'te $S$'ye normaldir ve $|v| = |w - y| = d(w) > 0$. Dolayısıyla $|y - x|^2 = 2 \langle y - x, v \rangle \leq 2 \, d(w) \, d(y - x, T_xS)$ ve $\varrho(x, y) \leq d(w) < r$. Buna göre en büyük alt sınır en çok $\tau$'dur.
:::

## Eğrilik ve darboğazlar

Bir tüpü iki şey sınırlar: $S$ bir noktada fazla bükülebilir ya da $S$'nin iki parçası birbirine yaklaşabilir. @fig:tubn-reach her ikisini bir elips üzerinde gösteriyor.

::: figure fig:tubn-reach {fig=g9-tubn-reach width=0.95}
Yarı eksenleri $2$ ve $1$ olan elips. (a) Uzunluğu $1/2$ olan normal doğru parçaları. Bunlar kesişmez ve yalnızca uzun eksen üzerindeki ikisi sınır değere dokunur. (b) Uzun eksenin ucuna yakın noktaların daha uzun normalleri: komşular yaklaşık $1/2$ uzaklıkta kesişir. (c) Kısa eksen bir darboğazdır ve normalleri $1$ uzaklıkta kesişir.
:::

$\dim S \geq 1$ olsun. Bir $e \in T_zS$ birim vektörü için $S$ içinde $\gamma(0) = z$ ve $\gamma'(0) = e$ koşullarını sağlayan bir $\gamma$ eğrisi alalım ve $k_z(e)$, $\gamma''(0)$'ın $T_zS$'ye ortogonal olan kısmı olsun. $e = \sum e_i x_i$ olan bir yerel parametrelemede bu, $\sum e_ie_j x_{ij}$'nin normal kısmıdır, dolayısıyla $\gamma$'ya bağlı değildir. $\kappa$, $|k_z(e)|$'nin bütün $z$ ve $e$ üzerindeki maksimumu olsun. Bir eğri için bu, en büyük eğriliktir. $S$'nin iki farklı noktası arasındaki, her iki ucunda $S$'ye ortogonal olan bir doğru parçasına *darboğaz* denir. Aralarındaki uzaklık en büyük olan iki nokta bir darboğaz verir. $\beta$, darboğazların uzunluklarının en büyük alt sınırı olsun.

::: proposition prop:tubn-bottleneck (Erişim, eğrilik ve darboğazlar) {lean="none: Mathlib has no reach of a set"}
$S \subset \mathbb{R}^n$ kompakt ve sınırı olmayan bir altmanifold, $\dim S \geq 1$ olsun. O zaman $\kappa > 0$, $\beta > 0$ ve
$$ \tau = \min \Bigl( \frac{1}{\kappa}, \ \frac{\beta}{2} \Bigr) . $$ {#eq:tubn-reach-formula}
:::

::: proof
*Eğrilik sıfır değildir.* $z$, $S$'nin $|z|$ değeri en büyük olan bir noktası olsun. $S$'nin birden fazla noktası olduğundan bu nokta $\mathbf{0}$ değildir. Yukarıdaki gibi bir $\gamma$ eğrisi için $|\gamma(s)|^2$ fonksiyonunun $s = 0$'da bir maksimumu vardır. Dolayısıyla birinci türevi $2\langle e, z \rangle$ bütün $e$ için $0$'dır ve $z$ vektörü $z$ noktasında $S$'ye normaldir. İkinci türev $2 + 2\langle k_z(e), z \rangle \leq 0$ verir. Buna göre $|k_z(e)| \geq 1/|z|$ ve $\kappa > 0$.

*Erişim daha büyük değildir.* Uçları $x$ ve $y$ olan bir darboğaz için $y - x$ vektörü $x$'te normaldir, dolayısıyla $\varrho(x, y) = |y - x|/2$ ve $\tau \leq \beta/2$. $\gamma$, $S$ içinde yukarıdaki gibi bir eğri olsun. O zaman $|\gamma(s) - z|^2 = s^2 + O(s^3)$ ve $\gamma(s) - z$'nin $T_zS$'ye uzaklığı $\frac12 s^2 |k_z(e)| + O(s^3)$ olur. Dolayısıyla $\varrho(z, \gamma(s))$, $s \to 0$ için $1/|k_z(e)|$'ye yakınsar ve $\tau \leq 1/\kappa$. Özel olarak $\beta > 0$.

*Minimuma götüren bir dizi.* $(x_j, y_j)$, $\varrho(x_j, y_j) \to \tau$ koşulunu sağlayan ikililer olsun. Kompaktlık gereğince $x_j \to x$ ve $y_j \to y$ olduğunu varsayabiliriz.

*$x = y$ durumu.* $x$'in yakınında $S$'yi teğet uzayları $T_{x'}S$'nin her biri üzerinde bir grafik olarak yazalım: noktalar, $w \in T_{x'}S$ olmak üzere $x' + w + \phi_{x'}(w)$ biçimindedir. Taylor formülü, $x$'e yakın bütün $x'$ için aynı $c$ sabitiyle $|\phi_{x'}(w)| \leq \frac12 \kappa |w|^2 + c|w|^3$ verir. Dolayısıyla
$$ \varrho(x_j, y_j) \geq \frac{|w_j|^2}{\kappa |w_j|^2 + 2c|w_j|^3} . $$ {#eq:tubn-near-diagonal}
Buna göre $\tau \geq 1/\kappa$.

*$x \neq y$ durumu.* O zaman $\varrho(x, y) = \tau$, çünkü $\varrho$ paydasının $0$ olmadığı yerde süreklidir ve paydalar $0$'dan uzak kalır. $u$, @eq:tubn-ball eşitliğindeki gibi olsun ve $w = x + \tau u$ olsun. Bu formül gereğince $|w - y| = \tau = |w - x|$, @thm:tubn-reach içindeki madde 2 ve süreklilik gereğince de $d(w) = \tau$. Dolayısıyla $x$ ve $y$, $w$'nin en yakın noktalarıdır ve $w - x$ ile $w - y$, $S$'ye normaldir.

$\tau \geq 1/\kappa$ ise ispat biter. Değilse @eq:tubn-focal ile verilen matris, uzunluğu $\tau$ olan bütün normal vektörler için pozitif tanımlıdır, çünkü $e$ birim vektörleri için $|\langle k_z(e), v \rangle| \leq \kappa\tau < 1$. Dolayısıyla $E$, $(x, w - x)$'te ve $(y, w - y)$'de bir yerel difeomorfizmadır. $w$'ye yakın $w'$ için $S$'ye giden öyle pürüzsüz $x(w')$ ve $y(w')$ dönüşümleri vardır ki $w' - x(w')$, $x(w')$'de $S$'ye normaldir ve aynısı $y$ için de geçerlidir. Bu normal vektörlerin $d_x$ ve $d_y$ uzunluklarının $w$'deki gradyanları şunlardır:
$$ g_x = \frac{w - x}{\tau} , \qquad g_y = \frac{w - y}{\tau} , $$ {#eq:tubn-two-gradients}
çünkü $x(w')$ ve $y(w')$'nin türevleri normal vektörlere ortogonaldir. $g_x + g_y \neq \mathbf{0}$ olduğunu varsayalım. $-(g_x + g_y)$ yönünde her iki fonksiyonun türevi $-(1 + \langle g_x, g_y \rangle) < 0$ olur. Dolayısıyla $w$'nin yakınında $d_x(w') < \tau$ ve $d_y(w') < \tau$ koşullarını sağlayan bir $w'$ noktası vardır. Bu noktanın $N_\tau$ içinde iki ters görüntüsü $(x(w'), w' - x(w'))$ ve $(y(w'), w' - y(w'))$ vardır ve bu, @thm:tubn-reach içindeki madde 2 ile çelişir. Buna göre $g_x = -g_y$. $w$ noktası $x$ ile $y$'nin ortasıdır, doğru parçası bir darboğazdır ve uzunluğu $2\tau$'dur. Dolayısıyla $\tau \geq \beta/2$.
:::

::: example ex:tubn-ellipse (Elips)
$S$, $x(\theta) = (2 \cos \theta, \sin \theta)$ elipsi olsun. Eğriliği şudur:
$$ \kappa(\theta) = \frac{2}{(4 \sin^2 \theta + \cos^2 \theta)^{3/2}} . $$ {#eq:tubn-ellipse-curvature}
Eğrilik, uzun eksenin $(\pm 2, 0)$ uçlarında en büyüktür ve oradaki değeri $2$'dir. Bir darboğazın iki ucunda teğetler paraleldir, dolayısıyla uçlar karşılıklı $P$ ve $-P$ noktalarıdır ve $P$'deki normal merkezden geçer. Bu yalnızca eksenler üzerinde olur. Darboğazların uzunlukları $4$ ve $2$'dir, dolayısıyla $\beta/2 = 1$. Buna göre $\tau = \min(\frac12, 1) = \frac12$. Belirleyici olan bükülmedir, kısa eksen değil.
:::

::: example ex:tubn-torus-reach (Simit)
$S$, yarıçapı $2$ olan bir çembere uzaklığı $1$ olan noktaların oluşturduğu simit olsun. Küçük çemberin $\varphi$ açısında iki asli eğrilik, işaret farkıyla, $1$ ve $\cos \varphi / (2 + \cos \varphi)$'dir. Dolayısıyla $\kappa = 1$. Bir $x$ noktasındaki normal doğru, $x$'in küçük çemberinin merkezinden geçer ve $x$ ile simidin ekseninden geçen düzlemde bulunur. Dolayısıyla bir darboğazın her iki ucu, eksenden geçen bir düzlemde bulunur. Orada $S$, merkezleri arasındaki uzaklık $4$ olan $1$ yarıçaplı iki çemberden oluşur. Her iki ucunda ortogonal olan doğru parçaları, iki çemberin $2$ uzunluğundaki çapları ile merkezler doğrusu üzerindeki $2$, $4$ ve $6$ uzunluğundaki doğru parçalarıdır. Dolayısıyla $\beta = 2$. Buna göre $\tau = \min(1, 1) = 1$. Bu simitte eğrilik, ince gövde ve dar delik aynı sınırı verir.
:::

## Bir örneklemden sınır

$S$'nin sonlu sayıda noktasını ve oralardaki teğet uzayları bildiğimizi varsayalım. @thm:tubn-reach içindeki madde 4 gereğince her ikili erişim için bir üst sınır verir.

::: algorithm alg:tubn-reach (Erişim için üst sınır)
Girdi: $S$'nin $x_1, \dots, x_m$ noktaları ve $T_{x_i}S$ teğet uzaylarının ortonormal tabanları.

1. $i \neq j$ olan her $(i, j)$ sıralı ikilisi için $w = x_j - x_i$ vektörünü ve $w^\perp$ normal kısmını hesaplayın; bu, $w$ eksi $w$'nin $T_{x_i}S$ üzerine izdüşümüdür.
2. $\varrho_{ij} = |w|^2 / (2|w^\perp|)$ olsun, $w^\perp = \mathbf{0}$ ise $\infty$ olsun.

Çıktı: en küçük $\varrho_{ij}$ ve bu değere ulaşılan bir ikili.
:::

İş miktarı $m^2$ ile orantılıdır. Çıktı, yuvarlama hataları dışında, hiçbir zaman $\tau$'dan küçük değildir. Örneklemler $S$ içinde yoğun hâle gelirse çıktılar $\tau$'ya yakınsar: $\varepsilon > 0$ için $\varrho(x, y) < \tau + \varepsilon$ koşulunu sağlayan bir ikili vardır ve $x$ ile $y$'ye yakın örneklem noktaları neredeyse aynı değeri verir. Hiçbir sonlu örneklem bir alt sınır vermez, çünkü $S$ iki örneklem noktası arasında keskin bir biçimde bükülebilir. Teğet uzaylar kesin olmalıdır. Noktalardan kestirilirlerse çıktı $\tau$'dan küçük olabilir.

```go file=examples/G9/tubes/reach.go region=reach
// Sample is a point of a submanifold with an orthonormal basis of the
// tangent space at this point.
type Sample struct {
    Point   Vec
    Tangent []Vec
}

// Federer returns |y - x|^2 / (2 d), where d is the distance from y - x to
// the tangent space at the point x of p.
func Federer(p Sample, y Vec) float64 {
    w := y.Sub(p.Point)
    normal := w
    for _, e := range p.Tangent {
        normal = normal.Add(-w.Dot(e), e)
    }
    return w.Dot(w) / (2 * normal.Norm())
}

// Reach returns the smallest quotient over all ordered pairs, and the pair.
func Reach(s []Sample) (tau float64, i, j int) {
    tau = math.Inf(1)
    for k, p := range s {
        for l, q := range s {
            if k == l {
                continue
            }
            if r := Federer(p, q.Point); r < tau {
                tau, i, j = r, k, l
            }
        }
    }
    return tau, i, j
}
```

@ex:tubn-ellipse içindeki elips üzerinde $\theta$'nın eşit adımlarıyla alınan $2000$ nokta için program, $0$ ve $1$ numaralı noktalarda $0.5000037$ bulur. Bu sayıyı elle kontrol edebiliriz. $(2, 0)$ noktası ile $x(\theta)$ noktası şunu verir:
$$ \varrho = \frac{4(1 - \cos \theta)^2 + \sin^2 \theta}{4(1 - \cos \theta)} = \frac12 + \frac34 (1 - \cos \theta) , $$ {#eq:tubn-ellipse-pair}
ve ilk adım $\theta = \pi/1000$ için bu değer $0.5000037$'dir. Simit üzerindeki $1800$ nokta için çıktı, yuvarlama hataları dışında, $1$'dir, çünkü örneklem küçük çemberlerin karşılıklı noktalarını içerir.

## Çevreleyen uzayın bir izotopisi, sayılarla

@thm:tubn-isotopy-extension için verilen ispat aynı zamanda bir yöntemdir. Düzlemde merkezi $c(t)$, yarıçapı $\rho(t)$ olan bir çember alalım. İzotopi, $|u| = 1$ için $F_t(u) = c(t) + \rho(t)u$ ile verilir. $y = F_t(u)$ noktasındaki hızı $c'(t) + \rho'(t)u$'dur ve bu formül düzleme genişler:
$$ V_t(y) = \eta\Bigl( \frac{|y - c(t)|}{\rho(t)} \Bigr) \Bigl( c'(t) + \frac{\rho'(t)}{\rho(t)} \, (y - c(t)) \Bigr) . $$ {#eq:tubn-circle-field}
Burada $\eta$, $1$'in yakınında $1$, $[\frac12, \frac32]$ dışında $0$ olan pürüzsüz bir fonksiyondur.

::: algorithm alg:tubn-flow (Çevreleyen uzayın izotopisi, integrasyonla)
Girdi: $S$'nin $\mathbb{R}^n$ içinde bir $F_t$ izotopisi, bunun hızını genişleten kompakt destekli bir $V_t$ alanı, bir $y$ noktası, adım sayısı $N$.

1. $y_0 = y$ ve $\Delta = 1/N$ olsun.
2. $j = 0, \dots, N - 1$ için $y_{j+1}$'i $y_j$'den, $y' = V_t(y)$ için Runge-Kutta yönteminin $t = j\Delta$ anındaki $\Delta$ uzunluğunda bir adımıyla hesaplayın.

Çıktı: $y_N$, yani $\Phi_1(y)$'nin bir yaklaşık değeri. Aynı adımlar, $-\Delta$ ile ve $1$'den $0$'a giden zamanlarla, $\Phi_1^{-1}(y)$'nin yaklaşık değerini verir.
:::

```go file=examples/G9/tubes/flow.go region=flow
// Field is the velocity of the moving circle, extended to the plane. The
// extension is the scaling around the centre near the circle, and it is zero
// at the distances from the centre outside [r/2, 3r/2].
func (m Moving) Field(y Vec, t float64) Vec {
    c, dc := m.Centre(t)
    r, dr := m.Radius(t)
    w := y.Sub(c)
    cut := 1 - step(4*math.Abs(w.Norm()/r-1)-1)
    return Vec{}.Add(cut, dc.Add(dr/r, w))
}

// Flow moves the point y from the time a to the time b with n steps of the
// method of Runge and Kutta. Its inverse is the flow from b to a.
func (m Moving) Flow(y Vec, a, b float64, n int) Vec {
    h := (b - a) / float64(n)
    for i := 0; i < n; i++ {
        t := a + float64(i)*h
        k1 := m.Field(y, t)
        k2 := m.Field(y.Add(h/2, k1), t+h/2)
        k3 := m.Field(y.Add(h/2, k2), t+h/2)
        k4 := m.Field(y.Add(h, k3), t+h)
        y = y.Add(h/6, k1).Add(h/3, k2).Add(h/3, k3).Add(h/6, k4)
    }
    return y
}
```

$c(t) = (3t, t)$ ve $\rho(t) = 1 - t/2$ olsun. Orijin etrafındaki birim çember, $(3, 1)$ etrafındaki $\frac12$ yarıçaplı çembere taşınır. $V_t$'nin desteği, $c(t)$ etrafındaki $\frac32 \rho(t)$ yarıçaplı diskte bulunur, dolayısıyla noktalarının normu en çok $\sqrt{10} \, t + \frac32 - \frac34 t$'dir. Bu sayı $t = 1$ için en büyüktür ve değeri $\sqrt{10} + \frac34 < 4$'tür. Dolayısıyla bütün alanların desteği, orijin etrafındaki $4$ yarıçaplı yuvarın içindedir. Program çemberin $100$ noktasını $100$ adımla taşır. Sondaki en büyük hata $2.5 \cdot 10^{-14}$'tür. Program ayrıca $[-5, 5]^2$ karesinin $0.1$ aralıklı bir ızgarasını taşır. Yuvarın dışındaki $5188$ ızgara noktası hiç hareket etmez. Zamanda geriye giden dönüşüm, $200$ adımla ve en çok $2.4 \cdot 10^{-7}$ hatayla bütün ızgara noktalarını geri getirir. Böylece program teoremin söylediğini gösterir: bütün düzlemin bir difeomorfizması birinci çemberi ikincisine taşır ve uzakta hiçbir şey olmaz.

::: check chk:tubn-computing
1. $\mathbb{R}^n$ içinde yarıçapı $r$ olan kürenin erişimi nedir? Bütün ikililer için $\varrho(x, y)$'yi hesaplayın.
2. Bir düzlemde, merkezleri arasındaki uzaklık $3$ olan $1$ yarıçaplı iki çemberin birleşiminin erişimi nedir?
3. Bir program, bir eğrinin $10$ noktasını kesin teğetleriyle alıyor ve $0.7$ yazdırıyor. Erişim hakkında ne biliyorsunuz?
4. @prop:tubn-bottleneck içindeki iki sayıdan hangisi, yarı eksenleri $a > b$ olan elips için belirleyicidir?
:::
