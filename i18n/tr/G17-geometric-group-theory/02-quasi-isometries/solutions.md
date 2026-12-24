---
title: Çözümler
source: content/G17-geometric-group-theory/02-quasi-isometries/solutions.md
source_hash: "3707490c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qiso-opening
1. En çok $1$ kadar, çünkü her sayı en çok $\frac12$ kadar yer değiştirir.
2. Hayır. Eksenler üzerinde $n$ uzaklığı $|a|n$ ve $|b|n$ uzaklıklarına gider, dolayısıyla $|a| = |b| = 1$ olur. O zaman $(0, 0)$ ile $(n, n)$ arasındaki $2n$ uzaklığı $\sqrt2 \, n$ uzaklığına gider ve fark sınırlı değildir.
:::

::: answer chk:qiso-definition
1. Her koordinatı en yakın tam sayıya yuvarlayın. Bu, bir noktanın yerini en çok $\frac{\sqrt2}{2}$ kadar değiştirir.
2. Burada $D = 1$'dir ve $S_H$, $H$ içindeki $|h| \leq 3$ koşulunu sağlayan $h \neq 0$ elemanlarından oluşur, dolayısıyla $S_H = \{ 2, -2 \}$ olur. Sabitler $L = 3$ ve $C = 1$'dir. $H$'nin $2$ üreteci için $|h| = 2|h|_H$ olur, dolayısıyla $C = 0$ ile en iyi sabit $L = 2$'dir.
3. $1$, $3$ ve $5$ numaralı ayrıtların eşleme ayrıtları olduğu yollar için. Görüntünün uzunluğu $2$'dir.
:::

::: answer chk:qiso-svarc-milnor
1. $K = [-\frac12, \frac12]$ kompakt kümesi $D = \frac12$ verir. O zaman $S = \{ \pm 1, \pm 2 \}$ ve $L = 2D + 1 = 2$ olur.
2. $\epsilon = \pi$. $\pi$ yarıçaplı açık yuvar, bir noktası çıkarılmış çemberdir ve düzgün örtülür. Daha büyük bir yarıçap için yuvar bütün çemberdir ve bu, doğru tarafından düzgün örtülmez.
3. Evet. Dairesel halkanın temel grubu $\mathbb{Z}$'dir, dolayısıyla bu @cor:qiso-universal-cover sonucudur. Örtü bir $\mathbb{R} \times [0, 1]$ şerididir, ama metriği düzlemin metriği değildir.
:::

::: answer chk:qiso-surface
1. Şimdi $\cosh c = \cosh a \cosh b$ olur. Büyük $a$ için $\cosh a \approx \frac12 e^a$ olur, dolayısıyla $c \approx a + b - \log 2$. İki dik kenar boyunca giden yol neredeyse en kısa yoldur. Düzlemde $a = b$ için $c$, $\frac{1}{\sqrt2}(a + b)$ olurdu.
2. Sayılar $0, 3, 2, 1, 4, 7, 6, 5, 8, 11, 10, 9$ ve sonra yeniden $0$'dır.
3. Dik üçgenin iki eşit $\frac{\pi}{4g}$ açısı vardır, dolayısıyla iki dik kenarı eşittir. Dik kenarlardan biri iç teğet çemberin yarıçapı, öbürü ise bir kenarın yarısıdır.
:::

::: answer chk:qiso-invariants
1. Hayır. $\mathbb{Z} \times \mathbb{Z}/2$ grubunda böyle bir eleman vardır ve bu grup, indeksi $2$ olan $\mathbb{Z}$ alt grubuna kuazi izometriktir.
2. $K = 1$ ve $M = \max(\rho, 4)$. Dolayısıyla $R$, uzunluğu en çok $\max(\rho, 4)$ olan ve $G$ içinde $1$ olan bütün kelimelerden oluşur.
3. $61$ komşusu vardır: $2$ tanesi adımlarla, $59$ tanesi lambanın değiştirilmesiyle elde edilir.
:::

::: answer chk:qiso-quasigeodesics
1. Birincisi bir kuazi jeodeziktir. $\gamma(s)$ ile $\gamma(t)$ arasındaki uzaklık en az $|s - t|$'dir. Bu uzaklık en çok $|s - t| + \sqrt{|s - t|} \leq 2|s - t| + 1$'dir. İkincisi kuazi jeodezik değildir, çünkü $\gamma(n)$ ile $\gamma(n + 1)$ arasındaki uzaklık $2n$'den büyüktür.
2. Köşenin köşegene uzaklığı $\frac{n}{\sqrt2}$'dir.
:::

::: answer chk:qiso-cones
1. Limit $1$'dir. $(-1)^n = 1$ koşulunu sağlayan $n$'lerin kümesi $\omega$ içindedir.
2. $(0, 3) \in \mathbb{R}^2$ noktası, çünkü $\frac{\sqrt n}{n} \to 0$.
3. Koni, alışılmış uzaklıkla yine $[0, \infty)$'dur. İspat, @ex:qiso-cone-lattice örneğindeki ispattır.
:::

::: answer chk:qiso-rigidity
1. $n = 1$ ile birinci satır ve ayrıca ikinci satır. $G$'nin $\mathbb{Z}$'ye izomorf, sonlu indeksli bir alt grubu vardır. $\mathbb{Z} \times \mathbb{Z}/2$ ile sonsuz dihedral grubun gösterdiği gibi, $G$'nin kendisi $\mathbb{Z}$'ye izomorf olmak zorunda değildir.
2. $4$ ve $8$, $2$'nin kuvvetleridir, dolayısıyla $BS(1, 4)$ ile $BS(1, 8)$ kuazi izometriktir. $2$ ve $3$ aynı tam sayının kuvvetleri değildir, dolayısıyla $BS(1, 2)$ ile $BS(1, 3)$ kuazi izometrik değildir.
:::

## Alıştırmalar

::: solution exr:qiso-sine
$2 + \cos x$ türevi $1$ ile $3$ arasındadır. Ortalama değer teoremi gereğince $|x - y| \leq |f(x) - f(y)| \leq 3|x - y|$ olur. Bu, $L = 3$ ve $C = 0$ verir. Ayrıca $|\sin x - \sin y| \leq 2$'dir, dolayısıyla $2|x - y| - 2 \leq |f(x) - f(y)| \leq 2|x - y| + 2$ olur. Bu, $L = 2$ ve $C = 2$ verir. $f$ dönüşümü süreklidir ve ne üstten ne de alttan sınırlıdır, dolayısıyla örtendir.
:::

::: solution exr:qiso-square
$n$ ve $n + 1$ noktalarının uzaklığı $1$, görüntülerinin uzaklığı ise $2n + 1$'dir. $n > L + C$ için bu, $L \cdot 1 + C$'den büyüktür. Dolayısıyla hiçbir sabit çifti işe yaramaz.
:::

::: solution exr:qiso-bounded
$X$ içindeki bütün uzaklıklar en çok $D$ ise, $X$'ten bir noktaya giden dönüşüm $d(x, x') - D \leq 0 \leq d(x, x') + D$ eşitsizliklerini sağlar ve örtendir. Dolayısıyla $(1, D)$ sabitleriyle bir kuazi izometridir. Öbür yön için $X$ bir noktaya kuazi izometrik olsun. O zaman @prop:qiso-inverse gereğince $X$'ten bir noktaya bir kuazi izometri vardır. Bunun alt sınırı $\frac1L d(x, x') - C \leq 0$'dır, dolayısıyla bütün uzaklıklar en çok $LC$'dir.
:::

::: solution exr:qiso-translations
Hiçbir $v$ için. $v = 0$ ise her $n$ her noktayı sabit bırakır ve @def:qiso-geometric-action tanımındaki 2 numaralı özellik sağlanmaz. $v \neq 0$ ise $K$ kompakt olsun. O zaman bütün $K + nv$ kümeleri $\mathbb{R}v$ doğrusundan sabit bir uzaklık içinde kalır. Bunlar düzlemi örtmez ve 3 numaralı özellik sağlanmaz.
:::

::: solution exr:qiso-composite
$d = d(x, x')$ olsun. İki üst sınır şunu verir:
$$ d(f_2(f_1(x)), f_2(f_1(x'))) \leq L_2(L_1 d + C_1) + C_2 = L_1L_2 \, d + (L_2C_1 + C_2) . $$
İki alt sınır, en az $\frac{1}{L_2} \big( \frac{1}{L_1} d - C_1 \big) - C_2 = \frac{1}{L_1L_2} d - \frac{C_1}{L_2} - C_2$ değerini verir. $L_2 \geq 1$ olduğundan $\frac{C_1}{L_2} \leq L_2C_1$ olur.

Şimdi her iki dönüşüm de kuazi izometri ve $z \in Z$ olsun. $d(f_2(y), z) \leq C_2$ olacak şekilde bir $y \in Y$ ve $d(f_1(x), y) \leq C_1$ olacak şekilde bir $x \in X$ vardır. O zaman $d(f_2(f_1(x)), f_2(y)) \leq L_2C_1 + C_2$ olur, dolayısıyla $f_2(f_1(x))$ noktasının $z$'ye uzaklığı en çok $L_2C_1 + 2C_2$'dir.
:::

::: solution exr:qiso-half-line
$f \colon \mathbb{R} \to [0, \infty)$, $(L, C)$ sabitleriyle bir kuazi izometrik gömme olsun. $m \geq 0$ tam sayıları için $|f(\pm m) - f(0)| \geq \frac{m}{L} - C$ olur. Değerler negatif olmadığından $m \to \infty$ için $f(m) \to \infty$ ve $f(-m) \to \infty$ olur.

$n \geq 0$ ve $v = f(n) \geq f(0)$ olsun. $f(-m) \geq v$ koşulunu sağlayan en küçük $m \geq 0$ sayısını alalım. $m = 0$ ise $f(0) = v$ olur. $m > 0$ ise $f(-(m - 1)) < v$ olur ve bir adım $f$'yi en çok $L + C$ kadar değiştirir. Her iki durumda da $|f(-m) - f(n)| \leq L + C$ olur. Alt sınır şunu verir:
$$ n \leq n + m = |n - (-m)| \leq L(L + C + C) . $$
Bu, büyük $n$ için yanlıştır. Başka bir ispat konileri kullanır. @thm:qiso-cone-invariant gereğince $|\hat f(s) - \hat f(t)| \geq \frac1L |s - t|$ koşulunu sağlayan sürekli ve birebir bir $\hat f \colon \mathbb{R} \to [0, \infty)$ dönüşümü elde ederiz. Bu dönüşüm monotondur, dolayısıyla $\mathbb{R}$'nin bir yarısında sınırlıdır. Bu bir çelişkidir.
:::

::: solution exr:qiso-dihedral
İki dönüşümün bileşkesi $x \mapsto x + 1$ ya da onun tersidir. $D_\infty$'un bütün elemanları $n \in \mathbb{Z}$ olmak üzere $x \mapsto \pm x + n$ biçimindedir.

Birinci yol: $x \mapsto x + n$ dönüşümleri, indeksi $2$ olan ve $\mathbb{Z}$'ye izomorf bir alt gruptur. @prop:qiso-first önermesinin 2 numaralı maddesini kullanın.

İkinci yol: $D_\infty$, $\mathbb{R}$ üzerinde izometrilerle etki eder ve $[0, 1]$ aralığının ötelenmişleri $\mathbb{R}$'yi örter. $B$, $x$ merkezli $r$ yarıçaplı yuvar olsun. $\gamma(y) = \pm y + n$ ise ve $\gamma B$ ile $B$ kesişiyorsa $|\pm x + n - x| \leq 2r$ olur ve bu, sonlu sayıda $n$ için geçerlidir. Dolayısıyla etki geometriktir. @thm:qiso-svarc-milnor gereğince $D_\infty$, $\mathbb{R}$'ye ve dolayısıyla $\mathbb{Z}$'ye kuazi izometriktir.
:::

::: solution exr:qiso-polygon
$n \geq 5$ olduğundan $\cot \frac{\pi}{n} > 1$ olur. $\cosh r = \cot \frac{\pi}{n}$ olsun ve iki dik kenarının uzunluğu $r$ olan bir dik üçgen alalım. Dar açıları eşittir ve @eq:qiso-right-triangle gereğince $\cot \alpha = \cosh r$ eşitliğini sağlarlar, dolayısıyla $\alpha = \frac{\pi}{n}$ olur. Bir noktanın çevresine, her biri bir sonrakinin ayna görüntüsü olan $2n$ kopya yerleştirelim. Bu noktadaki açıların toplamı $2n \cdot \frac{\pi}{n} = 2\pi$'dir. Her köşesindeki açısı $\frac{2\pi}{n}$ olan bir düzgün $n$-gen elde ederiz ve toplam $2\pi$'dir. Bir kenarın yarısı bir dik kenardır, dolayısıyla $\cosh \frac s2 = \cot \frac{\pi}{n}$ olur. Çevrel çemberin yarıçapı hipotenüstür, dolayısıyla $\cosh R = \cot^2 \frac{\pi}{n}$ olur.

Cins $3$ için $n = 12$ ve $\cot \frac{\pi}{12} = 2 + \sqrt3 = 3.7321$ olur. Dolayısıyla $s = 2 \cdot 1.9917 = 3.9833$'tür ve $\cosh R = 7 + 4\sqrt3 = 13.928$ eşitliği $R = 3.3258$ verir. Büyük $n$ için kenar sınırlı değildir: $\cot \frac{\pi}{n} \approx \frac{n}{\pi}$, dolayısıyla $s \approx 2 \log \frac{2n}{\pi}$.
:::

::: solution exr:qiso-heisenberg
$f \colon H(\mathbb{Z}) \to \mathbb{Z}^3$, $(L, C)$ sabitleriyle bir kuazi izometrik gömme olsun. $m \geq 1$ için $z^r y^q x^p$ elemanlarına bakalım; burada $|p|, |q| \leq m$ ve $|r| \leq m^2$'dir. Bunlar birbirinden farklıdır ve sayıları $(2m + 1)^2(2m^2 + 1) \geq 8m^4$'tür. @prop:wmet-heisenberg-centre gereğince uzunlukları en çok $(4m + 4) + 2m = 6m + 4$'tür. Dolayısıyla görüntüleri, $f(1)$ merkezli $\varrho = L(6m + 4) + C$ yarıçaplı yuvarın içindedir. Bu yuvarda en çok $(2\varrho + 1)^3 \leq cm^3$ nokta vardır; buradaki $c$ sabiti $m$'ye bağlı değildir.

Görüntüsü aynı olan iki elemanın uzaklığı en çok $LC$'dir. Dolayısıyla en çok $M$ elemanın görüntüsü aynıdır; burada $M$, $H(\mathbb{Z})$ içindeki $LC$ yarıçaplı yuvarın eleman sayısıdır. Buradan bütün $m$ için $8m^4 \leq M c m^3$ elde edilir. Bu, büyük $m$ için yanlıştır.
:::

::: solution exr:qiso-tree-plane
$f \colon \mathbb{H}^2 \to T_3$, $(L, C)$ sabitleriyle bir kuazi izometrik gömme olsun; burada $T_3$'ün ayrıtlarının uzunluğu $1$'dir. $\ell$, $p \in \mathbb{H}^2$ noktasından geçen bir doğru olsun ve $x, x'$, $\ell$'nin $p$'ye uzaklığı $\varrho$ olan iki noktası olsun. $m$, $T_3$ içinde $f(x)$'ten $f(x')$'ne giden jeodeziğin orta noktası olsun.

*Her iki yay da $m$'nin yakınına gelir.* $x$'ten $x'$'ne giden üst yay üzerinde, adımları en çok $1$ olan noktalar seçelim. Görüntülerinin adımları en çok $L + C$'dir. Bir ağaçta $m$, $f(x)$'i $f(x')$'nden ayırır. Dolayısıyla komşu iki görüntü arasındaki jeodezik $m$'yi içerir. Üst yay üzerinde $d(f(u), m) \leq L + C$ koşulunu sağlayan bir $u$ noktası ve aynı şekilde alt yay üzerinde bir $w$ noktası elde ederiz. Dolayısıyla şu geçerlidir:
$$ d(u, w) \leq L \big( 2(L + C) + C \big) = E , $$
ve $E$, $\varrho$'ya bağlı değildir.

*$u$, $x$ ve $x'$ noktalarından uzaktır.* $d(m, f(x)) = \frac12 d(f(x), f(x')) \geq \frac{\varrho}{L} - \frac C2$ olur. Dolayısıyla $d(f(u), f(x)) \geq \frac{\varrho}{L} - \frac{C}{2} - L - C$ ve $d(u, x) \geq \frac1L \big( d(f(u), f(x)) - C \big)$ olur. Bu, $\varrho$ ile birlikte sonsuza gider ve aynısı $x'$ için de geçerlidir. $\varrho$'yu, her iki uzaklık da $2E$'den fazla olacak kadar büyük alalım.

*Çelişki.* $u$'dan $w$'ye giden jeodezik $\ell$ ile bir $c$ noktasında kesişir. $x$, iki uçtan $p$'nin $c$ ile aynı tarafında olanı olsun. O zaman şu geçerlidir:
$$ d(c, x) = |\varrho - d(p, c)| = |d(p, u) - d(p, c)| \leq d(u, c) . $$
Dolayısıyla $d(u, x) \leq 2d(u, c) \leq 2d(u, w) \leq 2E$ olur. Bu bir çelişkidir. Aynı ispat Öklid düzlemi için de geçerlidir.
:::

::: solution exr:qiso-tree-cone
$T = T_k$ ve $Q = \operatorname{Cone}_\omega(T)$ olsun. $\xi = [x_n]$ ve $\eta = [y_n]$, $Q$'nun farklı noktaları olsun. $c_n \colon [0, 1] \to T$, $x_n$'den $y_n$'ye giden jeodezik üzerinde sabit hızla ilerlesin. O zaman $c(t) = [c_n(t)]$, $d_\omega(c(s), c(t)) = |s - t| \, d_\omega(\xi, \eta)$ eşitliğini sağlar, dolayısıyla $I$ görüntüsü $\xi$'den $\eta$'ya giden bir yaydır.

*$0 < t < 1$ olmak üzere bir $m = c(t)$ noktası, $\xi$'den $\eta$'ya giden her yolun üzerindedir.* Bir yolun $m$'den geçmediğini varsayalım. Yol kompakttır, dolayısıyla bütün noktalarının $m$'ye uzaklığı en az $\epsilon > 0$'dır. Yol üzerinde $d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$ olacak şekilde $\xi = \zeta_0, \zeta_1, \dots, \zeta_q = \eta$ noktalarını seçelim ve $z^0_n = x_n$ ile $z^q_n = y_n$ olmak üzere $\zeta_i = [z^i_n]$ olsun. Ağaçta $x_n$'den $y_n$'ye giden jeodezik, $z^{i-1}_n$'den $z^i_n$'ye giden jeodeziklerin birleşiminin içindedir. Dolayısıyla her $n$ için öyle bir $i$ vardır ki $m_n = c_n(t)$, $z^{i-1}_n$'den $z^i_n$'ye giden jeodezik üzerindedir. Sonlu sayıda $i$ olduğundan, $\omega$ içindeki bir kümenin bütün $n$'lerine aynı $i$ karşılık gelir. Bu $n$'ler için $d(m_n, z^i_n) \leq d(z^{i-1}_n, z^i_n)$ olur. Dolayısıyla $d_\omega(m, \zeta_i) \leq d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$ olur. Bu bir çelişkidir.

*Tek bir yay.* $A$, $\xi$'den $\eta$'ya giden bir yay olsun. O zaman $I \subseteq A$ olur. İç noktalarından biri çıkarılmış bir yay bağlantılı değildir ve uçları farklı parçalardadır. $I$ bağlantılıdır ve her iki ucu da içerir, dolayısıyla $I = A$ olur.

*Üç bileşen.* $\xi = [x_n]$, $Q$'nun herhangi bir noktası olsun. $x_n$'leri köşe olarak alabiliriz, çünkü en çok $\frac12$ kadar bir değişiklik önemli değildir. $x_n$ köşesinin üç farklı komşusu vardır. Bunların her birinden geçerek, geri dönmeden, $x_n$'ye uzaklığı $n$ olan $y^1_n, y^2_n, y^3_n$ köşelerine gidelim. O zaman $i \neq j$ için $x_n$, $y^i_n$'den $y^j_n$'ye giden jeodeziğin orta noktasıdır. Dolayısıyla $\xi$, $[y^i_n]$'den $[y^j_n]$'ye giden yayın orta noktasıdır ve bu noktalar arasındaki her yol $\xi$'den geçer. Bu üç nokta, $\xi$ çıkarılmış $Q$'nun üç farklı yol bileşenindedir.
:::

::: solution exr:qiso-volume
$G = \pi_1(M)$, $X$ üzerinde güverte dönüşümleriyle etki etsin ve $S$ sonlu bir üreteç kümesi olsun. $q \colon X \to M$ örtü dönüşümü olsun. Bu bir yerel izometridir, dolayısıyla yolların uzunluklarını korur ve $X$'in uzaklığı @cor:qiso-universal-cover sonucundaki metriktir. Dolayısıyla etki geometriktir. Güverte dönüşümleri Riemann metriğini koruduğundan etki hacimleri korur.

*Birinci kestirim.* $\mu$, $s \in S$ için $d(x_0, sx_0)$ değerlerinin en büyüğü olsun. 2 numaralı özellik gereğince $x_0$ yakınında yalnızca sonlu sayıda $gx_0$ noktası vardır, dolayısıyla $r = \frac12 \min \{ d(x_0, gx_0) : g \neq 1 \}$ pozitiftir. ($G$ aşikâr ise $r = 1$ alın.) $gx_0$ noktaları merkezli $r$ yarıçaplı açık yuvarlar ayrıktır ve hepsinin hacmi aynı $v > 0$ sayısıdır. $|g| \leq s$ için bunlar $x_0$ merkezli $\mu s + r$ yarıçaplı yuvarın içindedir. Dolayısıyla $b(s) \, v \leq V(\mu s + r)$ olur.

*İkinci kestirim.* $D$, $X$'in her noktasının $x_0$'ın yörüngesine uzaklığı en çok $D$ olacak şekilde seçilsin ve $(L, C)$ yörünge dönüşümü için sabitler olsun. $d(x, x_0) \leq s$ ise $d(x, gx_0) \leq D$ olacak şekilde bir $g$ alalım. O zaman $d(x_0, gx_0) \leq s + D$ olur, dolayısıyla $|g| \leq L(s + D + C)$ olur. Dolayısıyla $s$ yarıçaplı yuvar, hacmi $V(D)$ olan $b(L(s + D + C))$ tane yuvarla örtülür ve $V(s) \leq V(D) \, b(L(s + D + C))$ olur.

$A$; $\mu$, $r$, $\frac1v$, $V(D)$ ve $L(D + C + 1)$ sayılarının en büyüğü olsun. $b$ ve $V$ azalmayan olduğundan her iki iddia da elde edilir. Milnor bu karşılaştırmayı $M$'nin eğriliğinden $\pi_1(M)$'nin büyümesine geçmek için kullanır [@milnor1968].
:::

::: solution exr:qiso-orbit-constants
Uzunluğu en çok $4$ olan $3193$ eleman vardır, dolayısıyla liste uzunluğu $5$ olan $1807$ elemanı da içerir. Program şunu verir:

| $C$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| en iyi $L$ | $3.0571$ | $2.8571$ | $2.6571$ | $2.4571$ |

Listedeki en küçük $\frac{d(0, \gamma 0)}{|\gamma|}$ oranı $1.2242$'dir. Dolayısıyla @eq:qiso-embedding ifadesinin alt tarafı $L = 1$ ve $C = 0$ ile geçerlidir ve üst taraf belirleyicidir. $5$ uzunluğu için en büyük uzaklık $5 \cdot 2r = 15.2857$'dir, dolayısıyla $2r = 3.0571$ olmak üzere $L = 2r - \frac{C}{5}$ olur.

Bütün grup için daha büyük bir $C$ işe yaramaz. Karşılıklı kenarları tekrar tekrar geçersek merkezler bir doğru üzerinde durur ve uzunluğu en çok $n$ olan bir eleman $0$'ı $2rn$ kadar taşır. $d(0, \gamma 0) \leq 2r|\gamma|$ olduğundan bu elemanın uzunluğu $n$'dir. Dolayısıyla bütün $n$ için $2rn \leq Ln + C$ ve $L \geq 2r$ olur. $C = 0$ ve $L = 2r$ ile üst taraf bütün elemanlar için geçerlidir. Program alt tarafı yalnızca listedeki elemanlar için test etti.
:::

::: solution exr:qiso-lean-composite
$f_2$ için üst sınır $f_1(x)$ ve $f_1(x')$ noktalarında kullanılır. $f_1$ için sınır $L_2 \geq 0$ ile çarpılır. Geri kalanı doğrusaldır.

```lean
example {X Y Z : Type*} [PseudoMetricSpace X]
    [PseudoMetricSpace Y] [PseudoMetricSpace Z]
    {f₁ : X → Y} {f₂ : Y → Z} {L₁ C₁ L₂ C₂ : ℝ} (hL₂ : 0 ≤ L₂)
    (h₁ : ∀ x x', dist (f₁ x) (f₁ x') ≤ L₁ * dist x x' + C₁)
    (h₂ : ∀ y y', dist (f₂ y) (f₂ y') ≤ L₂ * dist y y' + C₂)
    (x x' : X) :
    dist (f₂ (f₁ x)) (f₂ (f₁ x'))
      ≤ L₁ * L₂ * dist x x' + (L₂ * C₁ + C₂) := by
  have h := mul_le_mul_of_nonneg_left (h₁ x x') hL₂
  linarith [h₂ (f₁ x) (f₁ x')]
```
:::
