---
title: Çözümler
source: content/G9-differential-topology/01-sard-theorem/solutions.md
source_hash: "b365b6a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:msrd-opening
1. $df = 2x(y - 1) \, dx + x^2 \, dy$ olur. Bu, ancak ve ancak $x = 0$ ise $0$'dır. Demek ki kritik noktalar $x = 0$ doğrusunu oluşturur ve yalnız bir kritik değer vardır: $0$.
2. Cantor fonksiyonu süreklidir ama $C^1$ sınıfından değildir. $K$'nin noktalarında fark bölümleri sınırlı değildir, çünkü $n$'inci adımın bir aralığında $3^{-n}$ uzunluğu boyunca $2^{-n}$ kadar yükselir. Demek ki $K$'nin noktaları bir $C^1$ fonksiyonunun kritik noktaları değildir.
3. Evet. Sabit bir fonksiyon buna örnektir. Yalnızca bir açık küme üzerinde sabit olan bir fonksiyon da başka bir örnektir.
:::

::: answer chk:msrd-small-sets
1. Evet. $x, y \in A$ ve $x \neq y$ olsun. O zaman $|x^2 - y^2| = (x + y)|x - y|$ olur. İki sayının büyüğü $1/j$ ise $|x - y| \geq \frac1j - \frac{1}{j+1} \geq \frac{1}{2j^2}$ olur. Demek ki $|x - y| < \delta$ için $x + y \leq 2/j \leq 2\sqrt{2\delta}$ elde ederiz. Bu, küçük $\delta$ için en çok $\varepsilon$'dur.
2. Keyfî bir kümede, kümenin kendisi sıfır ölçülü olmadığı hâlde dilimler sıfır ölçülü olabilir: seçim aksiyomu böyle bir küme verir, hatta her dilimde en çok bir noktası olan bir küme verir. İspat @lem:pou-fubini sonucunu kullanır ve bu sonuç kompakt kümeler gerektirir: kompakt bir dilimin açık kutularla bir örtüsü, o dilime yakın bütün dilimleri de örter.
3. Sabit bir çarpan farkıyla, yaklaşık $s$ kare. $|f(x) - f(y)| \leq \varepsilon|x - y|$ ise görüntülerin uzunluklarının toplamı en çok $s \cdot \varepsilon/s = \varepsilon$ sayısının sabit bir katıdır. Demek ki $1$ üssü yeterlidir.
:::

::: answer chk:msrd-flat
1. $xy$ fonksiyonu $A$ üzerinde sıfırdır ve $d(xy) = y \, dx + x \, dy$ yalnızca orijinde $0$'dır. $f$, $A$ üzerinde sıfır olan herhangi bir $C^1$ fonksiyonu olsun. Her iki kısmi türev de orijinde $0$'dır. Demek ki $A''$ orijindir, $A'$ ise geri kalandır.
2. $K$'nin hiçbir noktası yalıtılmış değildir. Demek ki tümevarımın her iki adımında $A' = \varnothing$ olur ve parçalar, kompakt $B_i$ aralıkları ve $\psi_i$ içermeleri ile $K \cap B_i$ kümeleridir. $\mathbb{Z}$'nin bütün noktaları yalıtılmıştır, bu yüzden $A_0 = \mathbb{Z}$ olur ve başka parça yoktur.
3. $y$'den $x$'e giden doğru parçası boyunca integral alırken. Doğru parçası $B_i$ içinde kalmalıdır, çünkü $\psi_i$ yalnızca orada tanımlıdır.
:::

::: answer chk:msrd-theorem
1. $\det$ için $m = 9$ ve $n = 1$, dolayısıyla $k = 9$ olur. $\mathbb{R}^9 \to \mathbb{R}^8$ için iki türev yeterlidir.
2. @lem:msrd-slices kullanılırken. $f(S_r \cap V)$ görüntüsü, kompakt kümelerin sayılabilir bir birleşimi olmalıdır.
3. Orijinde $df = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ matrisinin rankı $1$'dir. Diğer kritik noktalarda ikinci sütun $0$'dır, birincisi değildir, bu yüzden rank yine $1$'dir.
4. Üs $k - 1 = 1$'dir ve $kn - m = 4 - 3 = 1$ olur.
:::

::: answer chk:msrd-sharp
1. $C$ için aralıkların uzunluğu $\frac14 \cdot \frac13 = \frac1{12}$, boşlukların uzunluğu $\frac14 \cdot \frac1{12} = \frac1{48}$ olur. $K$ için uzunluklar $\frac19$ ve $\frac1{27}$'dir.
2. $1 = 0 + 1$ olur. $\frac54$ için $1$ ve $\frac14$ alın. $\frac14 = 2\sum_{j \geq 1} 9^{-j}$ sayısının üç tabanındaki basamakları $0, 2, 0, 2, \dots$ olur, bu yüzden bu sayı $K$'dedir.
3. O zaman $C = K$ olur, bütün eğimler $1$'dir ve türevin her boşluk üzerindeki maksimumu $2$'dir. $G$ türevi $C$'nin noktalarında sürekli değildir. Eğimler $0$'a gitmelidir.
4. Hayır. $(x, y)$ noktası ancak ve ancak $g'(x) = g'(y) = 0$ ise kritiktir. Buna, $(0, 1)$ dışındaki bütün $x, y$ değerleri de girer, çünkü orada $g$ sabittir.
5. $P = \frac1t + \frac1{1-t} = \frac{1}{t(1-t)}$ yazalım. O zaman $P^2 = w^2 + 4P$, dolayısıyla $P = 2 + \sqrt{w^2 + 4}$ olur. Buradan $-w' = \frac1{t^2} + \frac1{(1-t)^2} = P^2 - 2P = w^2 + 4 + 2\sqrt{w^2 + 4}$ ve $h' = -w'/\bigl(4\cosh^2(w/2)\bigr)$ elde ederiz. $2\cosh^2(w/2) = 1 + \cosh w \geq 2 + w^2/2$ ve $\sqrt{w^2 + 4} \leq 2 + w^2/4$ eşitsizliklerini kullanın. Bunlar $h' \leq (8 + \frac32 w^2)/(4 + w^2) \leq 2$ verir. $t = \frac12$ için $w = 0$ ve $h' = 2$ olur.
:::

::: answer chk:msrd-boundary
1. $q_1, q_2, \dots$ rasyonel sayılar olsun. $f$ pürüzsüz olsun, $x = j$ yakınında $f(x) = q_j$ olsun ve bu noktalar arasında $f$ sabitleri basamak fonksiyonlarıyla birleştirsin. Her rasyonel sayı bir kritik değerdir. Regüler değerler yoğundur ve hiçbir rasyonel sayı içermez, bu yüzden bir açık küme oluşturmazlar.
2. $c \neq \pm 1$ için. $\partial f$'nin çember üzerindeki kritik noktaları $(\pm 1, 0)$, buradaki değerler $\pm 1$'dir. $|c| < 1$ için ters görüntü iki uç noktası olan bir doğru parçasıdır, $|c| > 1$ için ise boştur. $c = \pm 1$ için çemberin bir noktasıdır. Bir nokta, sınırı olmayan bir manifolddur, ama $f^{-1}(c) \cap \partial X$ bu noktadır.
3. $M_c = f^{-1}([0, c])$, kompakt bir kümenin ters görüntüsüdür ($c < 0$ için boştur).
:::

::: answer chk:msrd-whitney
1. $F$ has ise görüntüsü kapalıdır (@thm:sie-proper-embedding). Görüntü kapalı ve $L \subseteq \mathbb{R}^N$ kompakt olsun. O zaman $L \cap F(M)$ kompakttır ve $F$, $F(M)$ üzerine bir homeomorfizmadır. Demek ki $F^{-1}(L)$ kompakttır.
2. Örneğin $(x, y) \mapsto \bigl( x, y, 1/(1 - x^2 - y^2) \bigr)$, yani birim çember üzerinde sonsuza yükselen bir kâse.
3. Bir ailenin fonksiyonlarının destekleri ayrıktır, bu yüzden her noktanın yakınında toplam, tek bir dönüşümden ibarettir. Tek aileyle, komşu iki katmanın dönüşümleri örtüştükleri yerde toplanırdı ve iki birebir daldırmanın toplamı birebir bir daldırma olmak zorunda değildir.
4. Tüketme fonksiyonunda. Bu fonksiyon vardır, çünkü $M$'nin, kapanışları kompakt olan kümelerle sayılabilir bir örtüsü vardır. @prop:pou-mini-sard kullanımı da sayılabilir sayıda harita gerektirir.
:::

::: answer chk:msrd-computing
1. $\frac12$ noktası, $0$'ıncı adımın $(\frac14, \frac34)$ boşluğunun ortasıdır. $t = \frac12$ ile $g(\frac12) = \frac13(1 + \frac12) = \frac12$ ve $g'(\frac12) = s_0 h'(\frac12) = \frac23 \cdot 2 = \frac43$ buluruz.
2. İkinci türevin $p$'den $z$'ye giden doğru parçası boyunca integralini alın. $df_p = 0$ olduğundan bu, $|df_z| \leq B|z - p| \leq Bh$ verir. Doğru parçası üzerindeki $q$ için aynı yolla $|df_q| \leq B|q - p|$ elde ederiz. İkinci bir integral alma $|f(z) - f(p)| \leq \frac12 B|z - p|^2$ verir.
3. Yozlaşmamış bir kritik nokta yalıtılmıştır, bu yüzden simit üzerinde bunlardan yalnızca sonlu sayıda vardır. Böyle bir $p$ noktasının yakınında $|df_z| \geq a|z - p|$ olur; burada hepsi için aynı $a > 0$ alınır. Bu komşulukların dışında $|df|$'nin pozitif bir minimumu vardır, çünkü simit kompakttır. Demek ki büyük $s$ için işaretlenen bütün $z$ noktaları bu komşuluklardadır ve her birinin bir $p$ kritik noktasına uzaklığı en çok $Bh/a$'dır. O zaman $|f(z) - f(p)| \leq \frac12 B(Bh/a)^2$ olur ve $f(z)$ çevresindeki aralığın uzunluğu $Bh^2$'dir. Her ikisi de $h^2$'nin sabit katıdır, yani $1/s^2$'nin sabit katıdır.
:::

## Alıştırmalar

::: solution exr:msrd-cubic
$df = (3x^2 - 3) \, dx + 2y \, dy$ olur. Kritik noktalar $(1, 0)$ ve $(-1, 0)$, buradaki değerler $-2$ ve $2$'dir. Demek ki @prop:msrd-sublevel gereğince $f \leq c$, bütün $c \neq \pm 2$ için sınırı olan bir manifolddur.
:::

::: solution exr:msrd-constant
$\dim N \geq 1$ olsun. O zaman $df_p = 0$ örten değildir, bu yüzden $M$'nin her noktası kritiktir. Bir kritik değer vardır. $\dim N = 0$ ise $df_p$, $\{0\}$ uzayı üzerine örtendir ve kritik nokta yoktur. Teorem $k \geq \max(m - n + 1, 1)$ ister; $f$ ise pürüzsüzdür, dolayısıyla her sınıftandır.
:::

::: solution exr:msrd-saddle
Yalnız bir kritik nokta vardır: orijin; buradaki değer $0$'dır. Demek ki bütün $c \neq 0$ değerleri regülerdir. $c > 0$ için seviye kümesi, bir kolu $x > 0$ bölgesinde, bir kolu $x < 0$ bölgesinde olan bir hiperboldür. $c < 0$ için kollar $y > 0$ ve $y < 0$ bölgelerindedir. $0$'ın seviye kümesi $y = \pm x$ doğrularından, yani iki doğrudan oluşur. Bu küme bir manifold değildir. Orijinin bu küme içindeki küçük bağlantılı bir komşuluğu, orijini çıkarırsak dört parçaya ayrılır; bir aralık ise iki parçaya ayrılır.
:::

::: solution exr:msrd-determinant
$\det = x_{11}x_{22} - x_{12}x_{21}$ için kısmi türevler $x_{22}, -x_{21}, -x_{12}, x_{11}$ olur. Bunların hepsi yalnızca $0$ matrisinde $0$'dır. Demek ki yalnız bir kritik değer vardır, o da $0$'dır, ve $\det^{-1}(c)$ her $c \neq 0$ için $3$ boyutlu bir altmanifolddur. $c = 0$ için yalnızca rankı $1$ olan matrisler $3$ boyutlu bir altmanifold oluşturur.
:::

::: hint exr:msrd-line
$R, \varepsilon > 0$ olsun ve $E_j$, $|y - x| < 1/j$ olan her $y$ için $|f(y) - f(x)| \leq \varepsilon|y - x|$ koşulunu sağlayan $x \in [-R, R]$ noktalarının kümesi olsun. $E_j$'nin kapalı olduğunu gösterin. $E_j$'nin görüntüsü ne kadar uzun olabilir?
:::

::: solution exr:msrd-line
$R$, $\varepsilon$ ve $E_j$ ipucundaki gibi olsun. $f$ fonksiyonu süreklidir. $x_i \in E_j$ ve $x_i \to x$ olsun, ayrıca $|y - x| < 1/j$ olsun. O zaman büyük $i$ için $|y - x_i| < 1/j$ olur ve $|f(y) - f(x_i)| \leq \varepsilon|y - x_i|$ eşitsizliğinin limiti $x \in E_j$ olduğunu gösterir. Demek ki $E_j$ kompakttır, $f(E_j)$ de öyledir.

$[-R, R]$ aralığını, uzunluğu $1/j$'den küçük $I$ aralıklarına bölün. $x, y \in E_j \cap I$ için $|f(x) - f(y)| \leq \varepsilon|x - y|$ olur. Demek ki $f(E_j \cap I)$, uzunluğu $\varepsilon|I|$ olan bir aralığın içindedir ve $f(E_j)$'nin uzunluğu en çok $2R\varepsilon$'dur.

$|x| \leq R$ ve $f'(x) = 0$ ise bir $j$ için $x \in E_j$ olur. Kümeler $E_1 \subseteq E_2 \subseteq \cdots$ koşulunu sağlar. Demek ki söz konusu değerler, kompakt $f(E_j)$ kümelerinin artan birleşimindedir. Lebesgue ölçüsünün sayılabilir toplamsallığı gereğince bu birleşimin ölçüsü en çok $2R\varepsilon$'dur. Burada $\varepsilon$ keyfîdir, bu yüzden $[-R, R]$ noktalarındaki bu değerler sıfır ölçülüdür. Şu değerler üzerinden birleşim alın: $R = 1, 2, \dots$
:::

::: solution exr:msrd-square-curve
1. $L > 0$ ile $|\gamma'| \leq L$ olsun. $[0, 1]$ aralığını $s$ eşit parçaya bölün. Her parçanın görüntüsü, kenarı $2L/s$ olan bir karenin içindedir. Toplam alan en çok $s \cdot 4L^2/s^2 = 4L^2/s$'dir ve bu $0$'a gider.
2. $K$'nin iki noktası arasındaki uzaklık $3^{-2n}$'den küçükse ilk $2n$ basamakları aynıdır. O zaman görüntülerin her iki koordinatının ilk $n$ basamağı aynıdır ve her koordinat en çok $2^{-n}$ değişir. Demek ki dönüşüm $K$ üzerinde süreklidir. $[0, 1]^2$ üzerine örtendir, çünkü $[0, 1]$ içindeki her sayının bir ikili açılımı vardır. $K$'nin her $(a, b)$ boşluğunda, $a$ ve $b$'de verilen değerleri alan doğrusal dönüşümü alın. Değerleri karenin içindedir, çünkü kare dışbükeydir. Genişletme $K$'nin her noktasında süreklidir. Böyle bir noktanın yakınında, $K$'nin noktalarındaki bütün değerler o noktadaki değere yakındır. Noktaya yakın kısa bir boşlukta değerler, bunlardan ikisi arasındaki doğru parçası üzerindedir. Bir boşluğun uç noktasında doğrusal dönüşümün limiti doğru değerdir.
:::

::: solution exr:msrd-middle-parts
$n$'inci adımın, uzunluğu $\ell = r^n$ ve ilk noktaları $a$ ve $b$ olan iki aralığını ele alalım. Toplamları $[a + b, a + b + 2\ell]$ aralığıdır. Bunların $n + 1$'inci adımdaki parçalarının toplamları $a + b$'de, $a + b + (1 - r)\ell$'de (iki kez) ve $a + b + 2(1 - r)\ell$'de başlar. Uzunlukları $2r\ell$'dir.

$r \geq \frac13$ olsun. O zaman $2r \geq 1 - r$ olur, bu yüzden bu üç aralık $[a + b, a + b + 2\ell]$ aralığını örter. $c \in [0, 2]$ olsun. Adım adım, $n$'inci adımın öyle $I_n$ ve $J_n$ aralıklarını buluruz ki $c \in I_n + J_n$, $I_{n+1} \subseteq I_n$ ve $J_{n+1} \subseteq J_n$ olur. $I_n$'lerin ortak noktası $x$ ve $J_n$'lerin ortak noktası $y$, $K_r$'dedir. Bütün $n$ için $|x + y - c| \leq 2r^n$ olur, bu yüzden $x + y = c$'dir.

$r < \frac13$ olsun. Her adımda bir toplam aralığının yerini üç aralık alır. Demek ki $K_r + K_r$, uzunluğu $2r^n$ olan $3^n$ aralığın içindedir. $2(3r)^n$ toplam uzunluğu $0$'a gider.
:::

::: solution exr:msrd-onto
Görüntü sıfır ölçülüdür (@sec:msrd-small-sets). $N$ manifoldu boş değildir, bu yüzden bir harita bölgesi içerir; bunun görüntüsü $\mathbb{R}^n$'nin bir açık kümesidir ve sıfır ölçülü değildir. Demek ki görüntü $N$ değildir. İspat $M$'yi sayılabilir sayıda haritayla örter ve burada $M$'nin ikinci sayılabilir olmasını kullanır. $M$, ayrık topolojiyle $\mathbb{R}$ kümesi olsun. $0$ boyutlu bir manifoldun diğer koşullarını sağlar. $M \to \mathbb{R}$ özdeşlik dönüşümü yerel olarak sabittir, bu yüzden pürüzsüzdür ve örtendir.
:::

::: solution exr:msrd-polynomial
Türevin derecesi $d - 1$'dir ve türev $0$ değildir, bu yüzden en çok $d - 1$ kökü vardır. Çift $d$ için türevin derecesi tektir ve bir kökü vardır, bu yüzden bir kritik değer vardır. Tek $d$ için $x^d + x$ polinomunun türevi $dx^{d-1} + 1 > 0$'dır ve kritik değeri yoktur. Demek ki cevap şudur: çift $d$ için. $4$'üncü derece için $12x(x - 1)(x + 2) = 12x^3 + 12x^2 - 24x$ türevini alın. $3x^4 + 4x^3 - 12x^2$ polinomunun kritik değerleri şunlardır: $0$ (nokta $0$), $-5$ (nokta $1$) ve $-32$ (nokta $-2$).
:::

::: solution exr:msrd-shifts
$C_j \subseteq \mathbb{R}^n$, $f_j$'nin kritik değerlerinin kümesi olsun. Bu küme sıfır ölçülüdür; $q \in \mathbb{Q}^n$ olmak üzere her $C_j - q$ kümesi de öyledir. Sayılabilir sayıda $(j, q)$ ikilisi vardır. Demek ki $C_j - q$ kümelerinin birleşimi sıfır ölçülüdür ve bunun dışında bir $a$ noktası vardır. O zaman bütün $j$ ve $q$ için $a + q \notin C_j$ olur. Bir $f \colon M \to \mathbb{R}$ fonksiyonu için, $j \in \mathbb{Z}$ olmak üzere bütün $a + j$ seviyeleri regülerdir. Bunlar $M$'yi $a + j \leq f \leq a + j + 1$ parçalarına böler. $f$ ve $-f$ için @prop:msrd-sublevel gereğince her parça sınırı olan bir manifolddur, çünkü parçanın iki seviye kümesi ayrıktır.
:::

::: hint exr:msrd-sum-of-m
Madde 1'de bütün $i - mn$ üslerine bakın. Madde 2'de $K_i$'nin $n$'inci adımındaki bir boşluğun uzunluğunu $2^{-mn}$ ile karşılaştırın ve en yüksek mertebeden türevle başlayın.
:::

::: solution exr:msrd-sum-of-m
1. $0 \leq i \leq m - 1$ ve $n \geq 1$ için $mn - i$ sayısı $1, 2, 3, \dots$ değerlerinin her birini tam olarak bir kez alır. Demek ki $K_0 + \dots + K_{m-1}$'in elemanları, $\varepsilon_j \in \{0, 1\}$ olmak üzere $\sum_{j \geq 1} \varepsilon_j 2^{-j}$ toplamlarıdır. İkili açılım gereğince bunlar $[0, 1]$ içindeki sayılardır.
2. $\varepsilon_1, \dots, \varepsilon_n$ sabit tutulursa diğer terimlerin toplamları $0$ ile $\kappa_n = \sum_{j > n} 2^{i - mj} = 2^{i - mn}/(2^m - 1)$ arasındadır. Demek ki $K_i$, $[0, \kappa_0]$ içinde, $2^n$ tane $\kappa_n$ uzunluğunda aralığı $n$'inci adımda bulunan bir Cantor kümesidir. $n$'inci adımın boşluğu, $\varepsilon_{n+1} = 0$ olan toplamlarla $\varepsilon_{n+1} = 1$ olan toplamlar arasındadır. Uzunluğu şudur:
$$ d_n = 2^{i - m(n+1)} - \kappa_{n+1} = 2^{i - m(n+1)} \, \frac{2^m - 2}{2^m - 1} , \qquad 0 < d_n \leq 2^{-mn} . $$
   $b_n = 2^{-n}/((n+1)(n+2))$, $C$'nin $n$'inci adımındaki boşlukların uzunluğu olsun ve $h$, @lem:msrd-cantor-function içindeki basamak fonksiyonu olsun. $1 \leq j \leq m - 1$ için $G_j$, $C$ üzerinde ve $[0, 1]$ dışında $0$ olsun. $n$'inci adımın bir $(a, b)$ boşluğunda ise şöyle tanımlansın:
$$ G_j(x) = d_n b_n^{-j} \, h^{(j)}\Bigl( \frac{x - a}{b_n} \Bigr) . $$
   $c_j = \max |h^{(j)}|$ ile bu boşlukta şunu elde ederiz:
$$ |G_j| \leq c_j 2^{-mn} \bigl( 2^n(n+1)(n+2) \bigr)^j \leq c_j 2^{-n} \bigl( (n+1)(n+2) \bigr)^{m-1} $$
   Bu, $n \to \infty$ iken $0$'a gider. $h$'nin türevleri $0$ ve $1$ uçlarında $0$'a gider. Demek ki $G_j$, @lem:msrd-cantor-function için verilen ispattaki akıl yürütme gereğince süreklidir.

   $g_i(x) = \int_0^x G_1$ olsun. O zaman $g_i$, $C^1$ sınıfındandır ve $g_i' = G_1$ olur. $1 \leq j \leq m - 2$ için $G_j(x) = \int_0^x G_{j+1}$ olur. Her boşlukta $G_{j+1}$, $G_j$'nin türevidir ve bütün bir boşluk üzerindeki integrali $0$'dır, çünkü $G_j$ her iki uçta $0$'a gider. $C$ sıfır ölçülü olduğundan yalnızca $x$'i içeren boşluk bir katkı verir ve bu katkı $G_j(x)$'tir. Demek ki $G_j$, $C^1$ sınıfındandır ve türevi $G_{j+1}$'dir. Buradan $g_i$, $C^{m-1}$ sınıfındandır ve $1, \dots, m - 1$ mertebeli türevleri $C$ üzerinde $0$'dır. $G_1 \geq 0$ fonksiyonunun $n$'inci adımın bir boşluğu üzerindeki integrali $d_n$'dir. $K_i$'nin $n$'inci adımındaki aralıkların toplam uzunluğu $2^n\kappa_n \to 0$ olur. Demek ki lemmanın ispatındaki gibi $g_i$, $C$'nin her noktasını $K_i$'nin aynı adresli noktasına gönderir ve $g_i(C) = K_i$ olur.
3. $f(x) = g_0(x_1) + g_1(x_2) + \dots + g_{m-1}(x_m)$ olsun. $C^{m-1}$ sınıfındandır. $1$'inci mertebeden bütün kısmi türevleri $C^m = C \times \dots \times C$ üzerinde $0$'dır ve $f(C^m) = K_0 + \dots + K_{m-1} = [0, 1]$ olur.
:::

::: hint exr:msrd-planes
Birim normal vektörü $a$ olan bir düzlem $S$'ye $p$'de ancak ve ancak $a$, $p$'de $S$'ye normal ve $c = p \cdot a$ ise teğettir. Böyle kaç ikili vardır?
:::

::: solution exr:msrd-planes
1. $f_a \colon S \to \mathbb{R}$, $f_a(p) = p \cdot a$ olsun. Sard teoremi gereğince hemen her $c$ bir regüler değerdir. O zaman $f_a^{-1}(c)$ boştur ya da pürüzsüz bir eğridir (@thm:sie-regular-level-set) ve $S$ ile düzlemin kesişimidir.
2. $(a, c)$'nin düzlemi $S$'ye $p$'de ancak ve ancak $p \cdot a = c$ ve $a \perp T_pS$ ise teğettir. $S$'yi, her birinin pürüzsüz bir $\nu_i$ birim normal alanı olan sayılabilir sayıda $V_i$ açık kümesiyle örtün. O zaman söz konusu ikililer, şu dönüşümlerin görüntülerinin noktalarıdır:
$$ V_i \to S^2 \times \mathbb{R} , \qquad p \mapsto \bigl( \pm\nu_i(p), \, \pm p \cdot \nu_i(p) \bigr) . $$
   Bunlar, yüzeylerden $3$ boyutlu bir manifolda giden sayılabilir sayıda pürüzsüz dönüşümdür. @prop:pou-mini-sard gereğince görüntüler sıfır ölçülüdür.
:::

::: solution exr:msrd-one-more
1. $M = \varnothing$ ise gösterilecek bir şey yoktur. $\rho$ pürüzsüz bir tüketme fonksiyonu olsun (@prop:pou-exhaustion). $(F, \rho) \colon M \to \mathbb{R}^{N+1}$ dönüşümü birebirdir ve türevi de birebirdir, çünkü $F$ bu özelliklere sahiptir. Kompakt bir kümenin ters görüntüsü, kompakt bir $\rho \leq R$ kümesinin kapalı bir alt kümesidir, bu yüzden kompakttır. Has bir birebir daldırma, görüntüsü kapalı olan bir gömmedir (@thm:sie-proper-embedding).
2. İçerme dönüşümü bir gömmedir. $F \colon \mathbb{R}^2 \setminus \{0\} \to \mathbb{R}^2$'nin, görüntüsü kapalı olan bir gömme olduğunu varsayalım. Boyutlar aynıdır, bu yüzden $F$ bir yerel difeomorfizmadır ve görüntü açıktır. Görüntü aynı zamanda kapalıdır ve boş değildir, bu yüzden $\mathbb{R}^2$'dir. O zaman $\mathbb{R}^2 \setminus \{0\}$, $\mathbb{R}^2$'ye homeomorftur. Bu yanlıştır, çünkü bunlardan yalnız biri basit bağlantılıdır.
:::

::: hint exr:msrd-dense-embeddings
$e \colon M \to \mathbb{R}^q$ bir gömme olmak üzere $(f, e) \colon M \to \mathbb{R}^{N+q}$ ile başlayın ve son koordinatları birbiri ardına çıkarın. Bir adım için $(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$, $N' \geq 2n + 1$ olan birebir bir daldırma olsun. Hangi $a \in \mathbb{R}^{N'}$ için $g + sa$ birebir bir daldırma değildir?
:::

::: solution exr:msrd-dense-embeddings
$(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$, $N' \geq 2n + 1$ olan birebir bir daldırma olsun. $g + sa$'nın hemen her $a \in \mathbb{R}^{N'}$ için birebir bir daldırma olduğunu gösterelim.

*Birebir.* $p \neq q$ ile $g(p) + s(p)a = g(q) + s(q)a$ olsun. $s(p) = s(q)$ ise $g(p) = g(q)$ olur ve bu olanaksızdır. Demek ki $a = -(g(p) - g(q))/(s(p) - s(q))$ olur. Bu vektörler, $M \times M$'nin $s(p) \neq s(q)$ açık kümesi üzerindeki pürüzsüz bir dönüşümün görüntüsünü oluşturur; bu kümenin boyutu $2n < N'$'dür. Görüntü sıfır ölçülüdür.

*Daldırma.* $v \neq 0$ ile $dg(v) + ds(v)a = 0$ olsun. $ds(v) = 0$ ise $dg(v) = 0$ olur ve bu olanaksızdır. Demek ki $v$'yi $ds(v) = 1$ olacak şekilde ölçekleyebiliriz ve o zaman $a = -dg(v)$ olur. $TM$ üzerindeki $ds$ fonksiyonunun $1$ değeri regülerdir, çünkü $v$'den geçen ışın boyunca türevi orada $1$'dir. Demek ki $ds(v) = 1$ olan vektörler $2n - 1 < N'$ boyutlu bir manifold oluşturur ($n = 0$ için böyle vektör yoktur). Bunun $v \mapsto -dg(v)$ altındaki görüntüsü sıfır ölçülüdür.

Şimdi $(f, e) \colon M \to \mathbb{R}^{N+q}$ ile başlayalım. Bu, birebir bir daldırmadır, çünkü $e$ öyledir (@prop:pou-compact-embedding). Son koordinatı $q$ kez çıkarırız. Her seferinde yeni hedefin boyutu en az $N \geq 2n + 1$'dir, bu yüzden istediğimiz kadar küçük, uygun bir $a$ vardır. Fonksiyonlar kompakt $M$ manifoldu üzerinde sınırlıdır. Demek ki her adımda ilk $N$ koordinat, uzunluğu $\varepsilon/q$'dan küçük bir vektör kadar değişir. Sonunda $|F - f| < \varepsilon$ olan birebir bir $F \colon M \to \mathbb{R}^N$ daldırması elde ederiz. $M$ kompakt olduğundan $F$ hastır, dolayısıyla bir gömmedir (@thm:sie-proper-embedding).
:::

::: solution exr:msrd-connected
1. $f$ fonksiyonu süreklidir, bu yüzden $f(A)$ bağlantılıdır, yani bir aralıktır, bir noktadır ya da boştur. $n = 1$ ve $k = m$ ile @thm:msrd-morse-sard gereğince sıfır ölçülüdür. Demek ki en çok bir nokta içerir.
2. $\gamma \colon [0, 1] \to U$, görüntüsü $A$ ve uzunluğu $L$ olan sürekli bir eğri olsun. Öyle bir $r > 0$ vardır ki $A$'ya uzaklığı en çok $r$ olan noktaların $B$ kümesi, $U$'nun kompakt bir alt kümesidir. $B$ üzerinde $df$ türevi düzgün süreklidir. $\varepsilon > 0$ olsun ve $0 < \delta < r$, $z$'nin $A$'nın bir noktasına uzaklığı $\delta$'dan küçük olduğunda $|df_z| \leq \varepsilon$ olacak şekilde seçilsin. $|x - y| < \delta$ olan $x, y \in A$ için $x$'ten $y$'ye giden doğru parçası bu bölgededir, bu yüzden $|f(x) - f(y)| \leq \varepsilon|x - y|$ olur. $0 \leq t < t' \leq 1$ ve $|\gamma(t_j) - \gamma(t_{j-1})| < \delta$ koşulunu sağlayan $t = t_0 < \dots < t_l = t'$ noktalarını alın. O zaman şu elde edilir:
$$ |f(\gamma(t')) - f(\gamma(t))| \leq \varepsilon \sum_{j=1}^{l} |\gamma(t_j) - \gamma(t_{j-1})| \leq \varepsilon L . $$
   Burada $\varepsilon$ keyfîdir, bu yüzden $f$, $A$ üzerinde sabittir.
:::

::: hint exr:msrd-hoelder
@lem:msrd-flat için verilen ispatı yineleyin. $A$ üzerinde sıfır olan $C^{k,\beta}$ sınıfından fonksiyonların parçalar üzerinde $|f(\psi_i(x))| \leq c|x - y|^{k+\beta}$ eşitsizliğini sağladığını gösterin. Kapalı fonksiyon teoremindeki $h$ fonksiyonu hangi sınıftandır?
:::

::: solution exr:msrd-hoelder
$k = 0$ için $C^{0,\beta}$, her noktanın yakınında $\beta$ üslü bir Hölder koşulunu sağlayan fonksiyonlar olsun. Kompakt bir $L$ kümesi üzerinde böyle bir fonksiyon, bir $c$ sabitiyle $|f(x) - f(y)| \leq c|x - y|^\beta$ eşitsizliğini sağlar. Yakın noktalar için bu, sonlu bir örtüden, diğer noktalar için ise $f$'nin $L$ üzerindeki sınırından çıkar.

*Lemmanın bir biçimi.* İddia: bütün $m, k \geq 0$ için ve her $A \subseteq U \subseteq \mathbb{R}^m$ için, @lem:msrd-flat içindeki gibi, şu özelliği taşıyan $A_i$ parçaları ve $\psi_i$ gömmeleri vardır. $U$ üzerinde $C^{k,\beta}$ sınıfından olan ve $A$ üzerinde $f = 0$ koşulunu sağlayan her $f$ için şunu sağlayan $c_i$ sabitleri vardır:
$$ |f(\psi_i(x))| \leq c_i|x - y|^{k+\beta} \qquad \text{bütün şu noktalar için: } x, y \in B_i \text{ öyle ki } \psi_i(y) \in A_i . $$
@lem:msrd-flat için verilen ispatı bu $\mathcal{F}$ fonksiyon sınıfıyla baştan sona izleyelim. $m = 0$ durumu aynıdır. $k = 0$ için iddia, $B_i$ üzerindeki Hölder koşuludur. Tümevarım adımında $A''$'nün noktaları bir değişiklik gerektirmez: kısmi türevler $C^{k-1,\beta}$ sınıfındandır ve $A''$ üzerinde sıfırdır, bu yüzden $\psi_i$ boyunca en çok $c|z - y|^{k-1+\beta}$'dır. Doğru parçası üzerindeki integral $c'|x - y|^{k+\beta}$ verir.

$A'$'nün noktaları için, $\varphi(w) = (w, h(w))$ olmak üzere $f \circ \varphi$'nin $C^{k,\beta}$ sınıfından olması gerekir. $C^{j,\beta}$ sınıfından fonksiyonların toplamı ve çarpımı bu sınıftandır, $u \neq 0$ için $1/u$ da öyledir. $u$, $C^{0,\beta}$ sınıfından ve $\varphi$, $C^1$ sınıfından ise $u \circ \varphi$, $C^{0,\beta}$ sınıfındandır. Zincir kuralı ve $j$ üzerinde tümevarım gereğince, $u$ ve $\varphi$ böyleyse $u \circ \varphi$ fonksiyonu $C^{j,\beta}$ sınıfındandır; burada $j \geq 1$'dir. $h$ fonksiyonu için şu geçerlidir:
$$ \partial_i h(w) = -\frac{\partial_i g(w, h(w))}{\partial_m g(w, h(w))} , \qquad 1 \leq i \leq m - 1 . $$
$g$'nin kısmi türevleri $C^{k-1,\beta}$ sınıfındandır ve $h$, $C^1$ sınıfındandır. $h$, bir $1 \leq j \leq k - 1$ için $C^{j,\beta}$ sınıfından ise ya da $j = 0$ ise, sağ taraf $C^{j,\beta}$ sınıfındandır. Demek ki $h$, $C^{j+1,\beta}$ sınıfındandır. $k$ adımdan sonra $h$, $C^{k,\beta}$ sınıfındandır. Bu, iddiayı ispatlar.

*Değerler.* Şimdi $f$ ve $A$ alıştırmadaki gibi olsun. $\partial_j f$ fonksiyonları $C^{k-1,\beta}$ sınıfındandır ve $A$ üzerinde sıfırdır. İddiayı $k - 1$ ile uygularız. Sayılabilir $A_0$ kümesinin görüntüsü sayılabilirdir. $A_i$, $\psi = \psi_i$ ve $B = B_i$ ile başka bir parça olsun. @eq:msrd-rank-zero eşitsizliğindeki gibi integral almak şunu verir:
$$ |f(\psi(x)) - f(\psi(y))| \leq c|x - y|^{k+\beta} \qquad \text{şu noktalar için: } x, y \in B , \ \psi(x), \psi(y) \in A_i . $$
Öyle bir $\mu > 0$ vardır ki $|\psi(x) - \psi(y)| \geq \mu|x - y|$ eşitsizliği bütün $x, y \in B$ için sağlanır. Böyle olmasaydı $B$ içinde $|\psi(x_l) - \psi(y_l)|/|x_l - y_l| \to 0$ koşulunu sağlayan $x_l \neq y_l$ noktaları olurdu. Alt dizilere geçtikten sonra $x_l \to x$ ve $y_l \to y$ olur. O zaman $\psi(x) = \psi(y)$, dolayısıyla $x = y$ olur. Ama $\psi$'yi genişleten bir dönüşüm için ters fonksiyon teoremi gereğince, bölümün $(x, x)$ yakınında pozitif bir alt sınırı vardır. Bu bir çelişkidir. Demek ki şu geçerlidir:
$$ |f(p) - f(q)| \leq c\mu^{-k-\beta}|p - q|^{k+\beta} \qquad \text{bütün şu noktalar için: } p, q \in A_i . $$
$\varepsilon > 0$ olsun ve $D_j$, varsayımdaki kümeler olsun. O zaman $f(A_i \cap D_j)$, uzunluğu $c\mu^{-k-\beta}(\operatorname{diam} D_j)^{k+\beta}$ olan bir aralığın içindedir. Çap $0$ ise bu bir noktadır. Bu uzunlukların toplamı $c\mu^{-k-\beta}\varepsilon$'dan küçüktür. Demek ki $f(A_i)$ sıfır ölçülüdür, $f(A)$ da öyledir.

Norton'ın makalesi bu durumu ve başka durumları aynı tümevarımla ele alır [@norton1986].
:::

::: solution exr:msrd-random
`examples/G9/sard` programı her fonksiyon için Newton yöntemini $24 \times 24$ noktadan başlattı.

1. Fonksiyonların $10$ ile $34$ arasında, ortalama $21.8$ kritik noktası vardı. En sık görülen sayı $20$ idi. Her fonksiyon için @alg:msrd-critical-values içindeki adım 3'te bulunan toplam $0$ idi.
2. En küçük fark yaklaşık $5.5 \cdot 10^{-5}$ idi. Demek ki her fonksiyonun bütün kritik değerleri birbirinden farklıydı. Başka rastgele sayılarla aynı türden başka sayılar elde edersiniz.
3. Ekstremum noktalarının sayısı eksi eyer noktalarının sayısı $0$'dır. Demek ki iki sayı eşittir ve iki eşit tam sayının toplamı çifttir.
:::

::: solution exr:msrd-lean
Lemma, her noktada $s$ içinde bir türevi ve bu türevin determinantını ister. Türev, $\mathbb{R}$'nin $t \mapsto t \cdot 0$ doğrusal dönüşümüdür ve determinantı $0$'dır.

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  refine addHaar_image_eq_zero_of_det_fderivWithin_eq_zero volume
    (fun x hx => (h x hx).hasFDerivWithinAt) fun x _ => ?_
  simp
```

Önerme sürekli bir türev istemez, bu yüzden @exr:msrd-line alıştırmasını da çözer.
:::
