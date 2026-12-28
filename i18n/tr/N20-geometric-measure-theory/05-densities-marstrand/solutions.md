---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/05-densities-marstrand/solutions.md
source_hash: "bfa8362e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mdns-opening
1. $q(0, 1) = 2^{-s} = 0.6458$ ve $q(0, \frac23) = \frac12 (\frac34)^s = 4^{-s} = 0.4170$.
2. $C$'nin $[0, \frac13]$ içindeki parçası $\frac13 C$'dir ve kütlenin yarısını taşır. Payda da yarıya iner, çünkü $3^{-s} = \frac12$.
3. $r > 1$ için yuvar $C$'nin tamamını içerir, dolayısıyla $q(0, r) = (2r)^{-s}$ olur. Yoğunluk $r \to 0$ için bir limittir ve yalnızca küçük yarıçaplar önemlidir.
:::

::: answer chk:mdns-density
1. $1$'dir. Köşenin çevresindeki küçük bir yuvar $r$ uzunluğunda iki doğru parçası içerir, dolayısıyla bölüm $\frac{2r}{2r}$ olur.
2. $x \in F_k$ olan $i_1, i_2, \dots$ indislerinin seçiminde. O zaman $F_k$, $x$ çevresindeki yuvarın içinde kalır.
3. Hayır. @cor:hcov-density-bounds gereğince üst yoğunluk hemen her noktada en çok $1$'dir ve alt yoğunluk ondan büyük değildir.
:::

::: answer chk:mdns-tangent-measures
1. $\operatorname{Tan}(\mu, x) = \{ c \, \delta_0 : c > 0 \}$; burada $\delta_0$, $0$'daki nokta kütledir. $x$ noktasındaki bütün büyütmeler $\delta_0$'ın aynı katıdır.
2. $\nu$ limiti $0$ olabilir. O zaman bir teğet ölçü değildir ve $c_j = r_j^{-s}$ seçimi bu dizi için doğru seçim değildir.
3. $a_j$ noktalarının, $j$'ye bağlı olan kendi kötü ölçüleri vardır. Küçük bir $\mathcal{D}_l$ kümesinde bu ölçülerin hepsi $\nu_{y,1}$'e yakındır. Bu, bütün büyük $j$'ler için aynı çelişkiyi verir.
:::

::: answer chk:mdns-marstrand
1. Tümevarımın başlangıcında. $\mathbb{R}^0$ içinde bütün yuvarların kütlesi aynıdır ve bu yalnızca $s = 0$ için $c r^s$ olur. İki lemmada da bu varsayım vardır.
2. Birincisi, desteğin dışındaki bir yuvarın değdiği bir $y$ noktasında yapılır. Bir hiperdüzlemin bir tarafında duran bir düzgün ölçü verir. İkincisi desteği hiperdüzlemin içine taşır.
3. Sol taraf. Küçük $|y|$ için $|y|$'nin bir katı, $|y|^2$'nin bir katından büyüktür. Dolayısıyla böyle bir davranış olanaksızdır.
:::

::: answer chk:mdns-uniform
1. Yuvar öbür yaprağa ulaşmadığı sürece $\frac{4\pi}{3} r^3$'tür.
2. $r \ge \sqrt2$ için. Alt yaprağın bir noktasından uzaklığın karesi $2(\varrho - 1)^2 + 2 \varrho v + 4 \varrho = 2 \varrho^2 + 2 + 2 \varrho v \ge 2$ olur; eşitlik yalnızca tepe noktasında sağlanır.
3. $m = 1$ ile dört köşeli küme. Ölçüsünün @prop:mdns-self-similar gereğince pozitif bir alt yoğunluğu ve sonlu bir üst yoğunluğu vardır ve küme @thm:rcfb-four-corner gereğince tamamen doğrultulamazdır.
:::

::: answer chk:mdns-frostman
1. $0 < s \le \frac{\log 2}{\log 3}$ için. Eşitlik durumu için @exr:mdns-cantor-energy alıştırmasına bakın; daha küçük üsler $r \le 1$ için daha zayıf sınırlar verir. Daha büyük bir $s$, @thm:mdns-frostman gereğince olanaksızdır.
2. $A$'ya pozitif uzaklıkta olan sınırlı bir açık kümenin ölçüsü bütün büyük $k$'ler için $0$'dır, dolayısıyla limit için de öyledir. Kapalı $A$ kümesinin tümleyeni böyle kümelerin sayılabilir bir birleşimidir.
3. $x = L u$ ile $I_{1/2} = L^2 L^{-1/2} \cdot \frac83 = \frac83 L^{3/2}$ elde ederiz.
:::

::: answer chk:mdns-projections
1. $c_t < \infty$ önermesinde. $|\cos \theta|^{-t}$ fonksiyonu $\frac{\pi}{2}$ yakınında yalnızca $t < 1$ için integrallenebilirdir.
2. Yalnızca doğru parçasına ortogonal olan $\theta$ yönü istisnadır ve bu yöndeki izdüşüm bir noktadır. İstisna yönlerin kümesinin boyutu $0$'dır. Önerme her $u > 0$ için $u$ sınırını verir ve bu, burada $0$ olmasını gerektirir, çünkü küme bütün $u \in (0, 1]$ için aynıdır.
3. Hayır. Uzunluğun pozitif olduğunu söyler. Pozitif uzunluklu kompakt bir küme bir aralık içermek zorunda değildir.
:::

::: answer chk:mdns-furstenberg
1. $\dim_H A \le 1$ ise $u = \dim_H A$ için ikisi de $u$'dur. Daha küçük $u > 0$ için keskin sınır daha küçüktür, çünkü $2u - \dim_H A < u$. $\dim_H A > 1$ ise hiçbir $u > 0$ için aynı değildirler.
2. Terimler $1.5$, $1.25$ ve $1.5$'tir. En küçüğü ortadakidir.
3. Düzlem bütün doğruları içerir ve bu ailenin boyutu $2$'dir. Dolayısıyla $\mathbb{R}^2$ bütün $s \le 1$ ve $t \le 2$ için koşulu sağlar. Bir $E$ doğrusu, başka her doğruyla en çok bir noktada kesişir. Yalnızca tek elemanı $E$ olan aile $\dim_H(E \cap \ell) > 0$ verir ve bu ailenin boyutu $0$'dır. Dolayısıyla $E$ hiçbir $t > 0$ için koşulu sağlamaz.
:::

::: answer chk:mdns-computing
1. Kalanlar $\frac{5}{36}, \frac{5}{12}, \frac14, \frac34$ ve sonra yeniden $\frac14$'tür. Dolayısıyla $4$ farklı kalan vardır.
2. Kalanlar $\frac{1}{10}, \frac{3}{10}, \frac{9}{10}, \frac{7}{10}, \frac{1}{10}$, basamaklar $0, 0, 2, 2$'dir. Dolayısıyla $F(\frac{1}{10}) = \frac18 + \frac{1}{16} + \frac{1}{16} F(\frac{1}{10})$ ve $F(\frac{1}{10}) = \frac15$ olur.
3. Bu ikililer $\infty$ verir, çünkü her uç noktanın kütlesi pozitiftir. $\nu$ ölçüsünün nokta kütlesi yoktur, dolayısıyla $x = y$ ikilileri $\nu \times \nu$'nün bir sıfır kümesidir.
:::

## Alıştırmalar

::: solution exr:mdns-three-radii
Kütleler $F(\frac19) = \frac14$, $F(\frac29) = \frac14$ ve $F(\frac13) = \frac12$'dir. $9^s = 4$ ve $3^s = 2$ ile şunu elde ederiz:
$$ \begin{gathered} q(0, \tfrac19) = \tfrac14 \big( \tfrac92 \big)^s = 2^{-s} = 0.6458 , \quad q(0, \tfrac29) = \tfrac14 \big( \tfrac94 \big)^s = 4^{-s} = 0.4170 , \\ q(0, \tfrac13) = \tfrac12 \big( \tfrac32 \big)^s = 2^{-s} = 0.6458 . \end{gathered} $$
Bunlar @eq:mdns-extremes ile verilen iki uç değerdir.
:::

::: solution exr:mdns-three-segments
Ortak uçta küçük bir yuvar $r$ uzunluğunda üç doğru parçası içerir, dolayısıyla yoğunluk $\frac{3r}{2r} = \frac32$'dir. Öbür üç uçta yoğunluk $\frac12$'dir. $E$'nin bütün öbür noktalarında küçük bir yuvar $2r$ uzunluğunda bir doğru parçası içerir ve yoğunluk $1$'dir. Dört istisna nokta $\mathcal{H}^1$'in bir sıfır kümesini oluşturur. Dolayısıyla $E$ düzenlidir.
:::

::: solution exr:mdns-point-mass
$m > 0$ olmak üzere $\mu = m \, \delta_a$ olsun. $\mu \times \mu$ çarpım ölçüsü $(a, a)$ ikilisindeki $m^2$ kütlesidir ve orada $|x - y|^{-s} = \infty$ olur. Dolayısıyla her $s > 0$ için $I_s(\mu) = \infty$. $\mu = m \, \delta_a + \rho$ için enerji en az $(a, a)$ ikilisinin payı kadardır, dolayısıyla o da $\infty$ olur. Sonlu bir enerji nokta kütleleri dışlar.
:::

::: solution exr:mdns-segment-projection
$A$'nın noktaları $0 \le t \le 1$ olmak üzere $x_0 + t (\cos \alpha, \sin \alpha)$ noktalarıdır. Dolayısıyla $p_\theta(x) = p_\theta(x_0) + t \cos(\theta - \alpha)$ olur ve $p_\theta(A)$, uzunluğu $|\cos(\theta - \alpha)|$ olan bir aralıktır. $\cos(\theta - \alpha) \ne 0$ ise boyut $1$'dir. $A$'ya ortogonal olan tek bir $\theta \in [0, \pi)$ yönü için izdüşüm bir noktadır; uzunluğu $0$, boyutu $0$'dır.
:::

::: solution exr:mdns-square-corner
*Alan.* $r^{-2} \mu_{0,r}$ ölçüsü $[0, \frac1r]^2$ üzerindeki Lebesgue ölçüsüdür. $r \to 0$ için $W = [0, \infty)^2$ dörtte bir düzlemi üzerindeki Lebesgue ölçüsüne yakınsar. @prop:mdns-tangent-exists gereğince $\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{L}^2 \llcorner W : c > 0 \}$ olur; burada $\mathcal{L}^2$ Lebesgue ölçüsüdür. Bu ölçü düzgün değildir: $0$ çevresindeki bir yuvarın kütlesi $\frac{\pi}{4} r^2$, $W$'nin bir iç noktası çevresindeki küçük bir yuvarın kütlesi ise $\pi r^2$'dir.

*Uzunluk.* Sınır, $0$ yakınında eksenler üzerindeki iki doğru parçasından oluşur. @ex:mdns-corner örneğindeki gibi, $V$ iki ışının, $[0, \infty) \times \{ 0 \}$ ile $\{ 0 \} \times [0, \infty)$ ışınlarının birleşimi olmak üzere $\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{H}^1 \llcorner V : c > 0 \}$ olur. Bu ölçü düzgün değildir. $0$ çevresindeki $\sqrt2$ yarıçaplı yuvardaki uzunluk $2\sqrt2 = 2.83$'tür. $(1, 0)$ çevresindeki aynı yarıçaplı yuvardaki uzunluk $(\sqrt2 + 1) + 1 = 3.41$'dir.
:::

::: solution exr:mdns-line-uniform
$\nu$, $\mathbb{R}$ üzerinde $c$ sabitiyle $1$-düzgün olsun. $\operatorname{supp} \nu \ne \mathbb{R}$ olduğunu varsayalım. O zaman @thm:mdns-marstrand ispatındaki ikinci durum bir nokta üzerinde $1$-düzgün bir ölçü verir; böyle bir ölçü yoktur. Dolayısıyla $\operatorname{supp} \nu = \mathbb{R}$ olur ve $a < b$ olan her $[a, b]$ aralığı, desteğin bir noktası çevresindeki bir yuvardır. Buna göre $\nu([a, b]) = \frac c2 (b - a)$ olur ve $\nu$, Lebesgue ölçüsünün $\frac c2$ katıdır.

$\mathbb{Z}$'nin sayma ölçüsü için bir $k$ tam sayısı çevresindeki $\overline{B}(k, r)$ yuvarının kütlesi $2 \lfloor r \rfloor + 1$'dir. Bu $k$'ye bağlı değildir, dolayısıyla ölçü düzgün dağılımlıdır. $r < 1$ için kütle $1$'dir. Bu, $s > 0$ ile $c r^s$ değildir.
:::

::: solution exr:mdns-uniform-support
$c$, $\nu$'nün sabiti ve $t = c/\omega_s$ olsun. $x \in S$ için $\nu(\overline{B}(x, r))/(\omega_s r^s)$ bölümü bütün $r$'ler için $t$'dir, dolayısıyla $\Theta^s(\nu, x) = t$. $A = S \cap \overline{B}(x, r)$ kümesi kompakttır ve kütlesi $c r^s \in (0, \infty)$'dur. @thm:hcov-density-comparison gereğince şu sağlanır:
$$ t \, \mathcal{H}^s(A) \le \nu(A) \le 2^s t \, \mathcal{H}^s(A) . $$
Dolayısıyla $0 < \mathcal{H}^s(A) < \infty$ ve $\dim_H A = s$ olur. $S$ kümesi, $k \ge 1$ için $S \cap \overline{B}(x, k)$ kümelerinin birleşimidir. @prop:haus-countable-stability gereğince $\dim_H S = s$.
:::

::: solution exr:mdns-lower-upper
@sec:mdns-opening kısmına göre alt yoğunluk $\liminf_{r \to 0} q(x, r)$'dir. $L \ge 1$ olsun. Hemen her $x \in C$ için, ardından $L$ tane $0$ basamağı gelen sonsuz çoklukta $m$ yeri bulunduğunu gösterelim. $i = 1, \dots, J$ için $M + (i - 1)L + 1, \dots, M + iL$ yerlerinden oluşan ayrık blokları alalım. $M + JL$ adımının, bu bloklardan hiçbirinin sıfır olmadığı aralıklarının toplam kütlesi $(1 - 2^{-L})^J$'dir. Bu, $J \to \infty$ için $0$'a yakınsar. Dolayısıyla her $M$ için hemen her $x$'in $M$ yerinden sonra böyle bir bloğu vardır. Bütün $M$ ve $L$ için sıfır kümelerinin birleşimi bir sıfır kümesidir.

$x$'in $m + 1, \dots, m + L$ yerlerindeki basamakları $0$ olsun. $a$, $m$ adımının $x$'i içeren aralığının sol ucu olsun. O zaman $0 \le x - a \le 3^{-m-L}$ olur. Şunu alalım:
$$ r = \tfrac23 \cdot 3^{-m} - 3^{-m-L} . $$
Sağda $x + r \le a + \frac23 \cdot 3^{-m}$ olur. Dolayısıyla yuvar, aralığın sağ yarısıyla en çok bir noktada kesişir. $a$'nın solunda uzunluğu en az $3^{-m} > r$ olan bir boşluk vardır. Dolayısıyla yuvarın kütlesi en çok $\frac12 \cdot 2^{-m}$'dir. $(3^{-m})^s = 2^{-m}$ ile şunu elde ederiz:
$$ q(x, r) \le \frac{2^{-m}/2}{(2r)^s} = \frac12 \Big( \frac43 - 2 \cdot 3^{-L} \Big)^{-s} . $$
Bu, sonsuz çoklukta $m$ için geçerlidir, dolayısıyla alt yoğunluğu sınırlar. $L \to \infty$ olsun. Sınır $\frac12 (\frac34)^s = 4^{-s}$ değerine yakınsar.

@exr:hcov-cantor-densities alıştırmasına göre üst yoğunluk hemen her noktada $(\frac34)^s = 2 \cdot 4^{-s}$'dir. Dolayısıyla ikisi arasında en az $2$ çarpanı kadar fark vardır.
:::

::: solution exr:mdns-sum-uniform
1. $S$ ortak destek, $c_1$, $c_2$ de sabitler olsun. Toplamın desteği $S$'dir ve $x \in S$ için $\overline{B}(x, r)$ yuvarının kütlesi $(c_1 + c_2) r^s$'dir.
2. Doğrulardan birinin bir noktası çevresindeki yuvarın kütlesi $r < 1$ için $2r$'dir. $r \ge 1$ için kütlesi $2r + 2 \sqrt{r^2 - 1}$'dir. Bu, noktaya bağlı değildir, dolayısıyla toplam düzgün dağılımlıdır. $1$-düzgün değildir, çünkü $r$'ye bölümü sabit değildir.
3. Kesişme noktası çevresinde yuvarın kütlesi $4r$'dir. Başka bir nokta çevresinde küçük $r$ için kütlesi $2r$'dir. Dolayısıyla toplam ne düzgün dağılımlıdır ne de $1$-düzgündür.
:::

::: solution exr:mdns-energy-levels
Bütün $x, y$ için $|x - y|^{-s} = s \int_{|x - y|}^\infty r^{-s-1} \, dr$ olur; bu, iki tarafın da $\infty$ olduğu $x = y$ için de geçerlidir. @thm:fub-tonelli gereğince $r$ ve $y$ üzerindeki integrallerin sırasını değiştirebiliriz:
$$ \int \frac{d\mu(y)}{|x - y|^s} = s \int_0^\infty \mu \{ y : |x - y| \le r \} \, \frac{dr}{r^{s+1}} . $$
$x$ üzerinden integral alın. Formül budur.

$I_s(\mu) < \infty$ olsun. O zaman $\mu$-hemen her $x$ için içteki integral sonludur. Böyle bir $x$ için $[r, 2r]$ üzerindeki integral $r \to 0$ için $0$'a yakınsar. Yuvarın kütlesi yarıçapla birlikte artar, dolayısıyla şu sağlanır:
$$ s \int_r^{2r} \frac{\mu(\overline{B}(x, \varrho))}{\varrho^{s+1}} \, d\varrho \ge \mu(\overline{B}(x, r)) \, \big( r^{-s} - (2r)^{-s} \big) = (1 - 2^{-s}) \, \frac{\mu(\overline{B}(x, r))}{r^s} . $$
Buna göre $r^{-s} \mu(\overline{B}(x, r)) \to 0$.
:::

::: solution exr:mdns-product-energy
$z = (x, y) \in \mathbb{R}^n \times \mathbb{R}^k$ için $|z| \ge |x|$ ve $|z| \ge |y|$ olur. Dolayısıyla $|z|^{-(s+t)} = |z|^{-s} |z|^{-t} \le |x|^{-s} |y|^{-t}$; burada paydadaki bir sıfır $\infty$ verir. @thm:fub-tonelli gereğince şu sağlanır:
$$ I_{s+t}(\mu \times \nu) \le \int \int \int \int \frac{d\mu(x) \, d\mu(x') \, d\nu(y) \, d\nu(y')}{|x - x'|^s \, |y - y'|^t} = I_s(\mu) \, I_t(\nu) . $$

$A$ ve $B$ kompakt olsun ve boş olmasın. Her iki boyut da pozitifse $0 < s < \dim_H A$ ve $0 < t < \dim_H B$ olsun. @cor:mdns-energy-dimension gereğince $A$ üzerinde $\mu \ne 0$ ve $B$ üzerinde $\nu \ne 0$ sonlu ölçüleri vardır ve $I_s(\mu)$ ile $I_t(\nu)$ enerjileri sonludur. $\mu \times \nu$ ölçüsü kompakt $A \times B$ kümesi üzerinde yaşar ve $s + t$ mertebesinden enerjisi sonludur. Dolayısıyla $\dim_H(A \times B) \ge s + t$. Şimdi $s$ ve $t$ artarak boyutlara yaklaşsın. Boyutlardan biri $0$ ise, örneğin $\dim_H B = 0$ ise, $A$'nın $A \times B$ içindeki izometrik kopyası $A \times \{ b \}$ eşitsizliği verir.
:::

::: solution exr:mdns-infinite-measure
@exr:mdns-energy-levels alıştırmasına göre $\mu(A') = \mu(A) > 0$ olan ve bütün $x \in A'$ için $\Theta^{*s}(\mu, x) = 0$ sağlayan bir $A' \subset A$ Borel kümesi vardır. Her $t > 0$ için @thm:hcov-density-comparison teoreminin ikinci maddesi $\mu(A') \le 2^s t \, \mathcal{H}^s(A')$ verir. Dolayısıyla her $t > 0$ için $\mathcal{H}^s(A') \ge \frac{\mu(A')}{2^s t}$ olur. $t \to 0$ olsun. O zaman $\mathcal{H}^s(A) \ge \mathcal{H}^s(A') = \infty$.
:::

::: solution exr:mdns-four-corner
1. $r < 3$ için $\overline{B}(0, \frac r4)$ yuvarının yarıçapı $\frac34$'ten küçüktür. Dolayısıyla birinci düzeyin karelerinden yalnızca $0$'daki kareyle kesişir. Orada $F$, kütlenin dörtte birini taşıyan $\frac14 F$'dir. Buna göre $\lambda(\overline{B}(0, \frac r4)) = \frac14 \lambda(\overline{B}(0, r))$ olur ve $2 \cdot \frac r4$'e bölümü $Q(r)$'dir.

2. $[0, \frac14]^2$ karesi $\frac34$ yarıçaplı yuvarın içindedir. Öbür kareler bu yuvarla en çok $(\frac34, 0)$ ve $(0, \frac34)$ noktalarında kesişir; bu noktaların kütlesi yoktur. Dolayısıyla $Q(\frac34) = \frac14/\frac32 = \frac16$. $\frac{\sqrt{17}}{4} = 1.0308$ sayısı $0$'ın $(1, \frac14)$ noktasına uzaklığıdır; bu nokta $[\frac34, 1] \times [0, \frac14]$ karesinin $0$'a en uzak noktasıdır. Dolayısıyla bu yuvar üç kare içerir ve $Q(\frac{\sqrt{17}}{4}) \ge \frac34 / \frac{\sqrt{17}}{2} = \frac{3}{2\sqrt{17}} = 0.3638$ olur.

   Madde 1 gereğince her iki değer de yarıçapların $4^k$'ye bölünmesiyle elde edilen yarıçaplarda yinelenir. $\mathcal{H}^1 \llcorner F$ ölçüsü, $0 < \mathcal{H}^1(F) < \infty$ olmak üzere $\mathcal{H}^1(F) \, \lambda$'dır. Dolayısıyla $0$'daki alt yoğunluğu en çok $\frac16 \mathcal{H}^1(F)$, üst yoğunluğu en az $0.3638 \, \mathcal{H}^1(F)$'dir. Yoğunluk yoktur.

3. `examples/N20/densities` içindeki `Corner` fonksiyonu birim kareyle başlar. Bir kare yuvarın içindeyse kütlesini ekler. Çember kareyi kesiyorsa dört küçük kareyle devam eder. Son düzeyde kesilen kareler, alt sınır ile üst sınır arasındaki farkı verir. Bir periyot içindeki yarıçaplardan oluşan bir ızgara, en küçük değer olarak $0.167$ ve en büyük değer olarak $0.364$ verir. Bunlar madde 2'deki iki değerdir.
:::

::: solution exr:mdns-cantor-energy
$r \ge 1$ için kütle en çok $1 \le 4 r^s$'dir. $k \ge 0$ olmak üzere $3^{-k-1} \le r < 3^{-k}$ olsun. $k$ adımının aralıklarının uzunluğu $3^{-k}$'dir ve aralarındaki boşlukların uzunluğu en az bu kadardır. Bunların üçüyle kesişen bir aralığın uzunluğu en az $3 \cdot 3^{-k}$'dir. Yuvarın uzunluğu $2r < 2 \cdot 3^{-k}$'dir, dolayısıyla bunların en çok ikisiyle kesişir. Buna göre şu sağlanır:
$$ \nu(\overline{B}(x, r)) \le 2 \cdot 2^{-k} = 4 \cdot (3^{-k-1})^s \le 4 r^s . $$

$0 < t < s$ için @lem:mdns-energy lemmasının birinci maddesi, $M = 1$ ve $b = 4$ ile $I_t(\nu) \le 1 + \frac{4t}{s - t} < \infty$ verir. $I_s(\nu)$ sonlu olsaydı @exr:mdns-infinite-measure alıştırmasına göre $\mathcal{H}^s(C) = \infty$ olurdu. Ama $\mathcal{H}^s(C)$ sonludur.
:::

::: solution exr:mdns-plane-lines
1. $y \in S$ için $y$ çevresindeki bir yuvarın kütlesi yalnızca yarıçapa bağlıdır. Katmanlı pasta formülü gereğince bütün $y \in S$ için $\int e^{-t|z - y|^2} d\nu(z) = \int_0^\infty 2tr \, e^{-tr^2} c r \, dr = I(t)$ olur ve $0 < I(t) < \infty$ sağlanır. $|z - y|^2 = |z|^2 - 2 z \cdot y + |y|^2$ ile formül budur.

   $P_t$, $e^{-t|z|^2} \nu/I(t)$ olasılık ölçüsü ve $E$ onun beklenen değeri olsun. $\overline{B}(0, r)$'nin kütlesi $cr$'dir. Dolayısıyla $|z|$'nin bir fonksiyonu için integrali $c \, dr$ ile alabiliriz ve $u = \sqrt{t} \, r$ değişken değiştirmesi, $\sqrt{t} \, |z|$'nin dağılımının $t$'ye bağlı olmadığını gösterir. Bu dağılımın $[0, \infty)$ üzerindeki yoğunluğu $\frac{2}{\sqrt{\pi}} e^{-u^2}$'dir ve $E|z|^2 = \frac{1}{2t}$ olur. Şimdi $h = 2t z \cdot y$ için $|e^h - 1 - h - \frac{h^2}{2}| \le |h|^3 e^{|h|}$ eşitsizliğini kullanalım. Sabit $y$ ve $t \le 1$ için hatanın beklenen değeri en çok şudur:
$$ 8 t^{3/2} |y|^3 \, E \big[ (\sqrt{t} |z|)^3 e^{2 \sqrt{t} |z| |y|} \big] = O(t^{3/2}) . $$
$b_t = E z$ olsun ve $M_t$, elemanları $2t \, E(z_i z_j)$ olan matris olsun. Bu matris simetriktir, $M_t \ge 0$ sağlanır ve izi $2t \, E|z|^2 = 1$'dir. Formül şu biçimi alır:
$$ 1 + 2t \, b_t \cdot y + t \, y \cdot M_t y + O(t^{3/2}) = e^{t|y|^2} = 1 + t|y|^2 + O(t^2) , $$
dolayısıyla her $y \in S$ için $2 b_t \cdot y + y \cdot M_t y \to |y|^2$ olur. $M_t$ matrisleri sınırlıdır. Dolayısıyla $b_t \cdot y$ her $y \in S$ için sınırlıdır. $S$ kümesi iki bağımsız vektör içerir, çünkü $0$'ı içerir ve hiçbir doğrunun içinde değildir. Dolayısıyla $b_t$ sınırlıdır. Bir $t_j \to 0$ dizisi, denklemi sağlayan $b$ ve $M$ limitlerini verir.

2. $M$'nin, elemanları $1 - \kappa$ ve $\kappa$ olan köşegen bir matris olduğu koordinatlarda denklem $\kappa y_1^2 + (1 - \kappa) y_2^2 = 2 b \cdot y$ olur. $0 < \kappa < 1$ ise $S$ sınırlıdır. Bu olanaksızdır, çünkü $\nu(\overline{B}(0, r)) = cr$ sınırsızdır. Öbür durumda, koordinatların yerlerini değiştirdikten sonra $\kappa = 1$ olsun. O zaman $y_1^2 = 2 b_1 y_1 + 2 b_2 y_2$ olur. $b_2 \ne 0$ için bu bir paraboldür. $b_2 = 0$ için $y_1 \in \{ 0, 2b_1 \}$ olduğunu söyler ve $S$ bir ya da iki paralel doğrunun içindedir. Tek doğru durumu burada dışlanmıştır.

3. $\Gamma$ parabol ya da doğru çifti olsun. $\Theta^1(\nu, y)$ yoğunluğu bütün $y \in S$ için $\frac c2$'dir. @thm:hcov-density-comparison gereğince $\nu$, $S$'nin uzunluğu $0$ olan alt kümelerinde sıfırdır. @thm:rcfb-tangent gereğince $\mathcal{H}^1 \llcorner S$'nin yoğunluğu $S$'nin hemen her noktasında $1$'dir. Dolayısıyla $\nu$'nün $\mathcal{H}^1 \llcorner S$'ye göre türevi hemen her yerde $\frac c2$'dir ve @thm:hcov-differentiation teoremi $\nu = \frac c2 \mathcal{H}^1 \llcorner S$ verir. Buna göre bütün $y \in S$ ve $r > 0$ için $\mathcal{H}^1(S \cap \overline{B}(y, r)) = 2r$ olur.

   $\Gamma$'nın bir bileşeni hem $S$'nin noktalarını hem de başka noktalar içersin. O zaman $\Gamma \setminus S$'nin açık bir yayının bir $y \in S$ uç noktası vardır. Küçük $r$ için $y$ çevresindeki yuvar, $\Gamma$'nın $y$'den çıkan ve her birinin uzunluğu en çok $\frac32 r$ olan iki yayını içerir ve bunlardan birinde $S$'nin $y$ dışında noktası yoktur. Dolayısıyla $2r \le \frac32 r$ olur, bu bir çelişkidir. Buna göre $S$, $\Gamma$'nın bileşenlerinin bir birleşimidir ve hiçbir doğrunun içinde olmadığı için $S = \Gamma$ olur. $\Gamma$, aralarındaki uzaklık $d$ olan bir doğru çiftiyse, $S$'nin bir noktası çevresindeki $r > d$ yarıçaplı bir yuvardaki uzunluk $2r + 2\sqrt{r^2 - d^2} > 2r$'dir. $\Gamma$ bir parabolse $y$'den çıkan her iki kol da yuvarı terk eder. Her birinin yuvar içindeki uzunluğu en az $r$'dir ve kol eğri olduğu için $r$'den fazladır. Her iki durum da $2r$ uzunluğuyla çelişir.

   Dolayısıyla $S$ bir doğrunun içindedir. Düzlemin bu doğrunun noktaları çevresindeki yuvarlarının doğruyla kesişimleri aralıklardır ve $\nu$, doğru üzerinde $1$-düzgün bir ölçüdür. @exr:mdns-line-uniform alıştırmasına göre $S$ doğrunun tamamıdır ve $\nu = \frac c2 \mathcal{H}^1 \llcorner S$ olur.
:::

::: solution exr:mdns-frostman-line
$h = \mathcal{H}^s_\infty(A)$ olsun. $\varphi$ fonksiyonu artandır, $A$'nın solunda $0$, $A$'nın sağında $h$'dir. $a < b$ için içeriğin alt toplamsallığı şunu verir:
$$ 0 \le \varphi(b) - \varphi(a) \le \mathcal{H}^s_\infty(A \cap (a, b]) \le \frac{\omega_s}{2^s} (b - a)^s . $$
Dolayısıyla $\varphi$ süreklidir. @thm:omeas-stieltjes gereğince $\mu((a, b]) = \varphi(b) - \varphi(a)$ olan bir $\mu$ Borel ölçüsü vardır. Bu ölçünün nokta kütlesi yoktur ve toplam kütlesi $h$'dir.

$A$'nın tümleyeni $(a, b)$ açık aralıklarının sayılabilir bir birleşimidir. $a < a' < b' < b$ için $A \cap (a', b']$ kümesi boştur, dolayısıyla $\mu((a', b']) = 0$. Buna göre $\mu(\mathbb{R} \setminus A) = 0$. Bir yuvar için şu sağlanır:
$$ \mu(\overline{B}(x, r)) = \varphi(x + r) - \varphi(x - r) \le \frac{\omega_s}{2^s} (2r)^s = \omega_s r^s . $$

$\mu/\omega_s$ ölçüsü @eq:mdns-frostman koşulunu $h/\omega_s$ kütlesiyle sağlar. @thm:mdns-frostman teoreminin $n = 1$ için verdiği sınır $h/(2^{1+s} \omega_s)$'dir. Dolayısıyla doğrunun sıralaması $2^{1+s}$ çarpanı kadar daha iyi bir sabit verir ve ölçülerin limitine gerek duymaz.
:::

::: solution exr:mdns-lean
```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

open MeasureTheory MeasureTheory.Measure
open scoped NNReal ENNReal

variable {X : Type*} [MetricSpace X] [MeasurableSpace X] [BorelSpace X]

theorem mass_le {μ : Measure X} {d : ℝ} {b ε : ℝ≥0∞} (hb0 : b ≠ 0) (hb : b ≠ ⊤)
    (hε : 0 < ε) (h : ∀ U : Set X, Metric.ediam U ≤ ε → μ U ≤ b * Metric.ediam U ^ d)
    (E : Set X) : μ E ≤ b * μH[d] E := by
  have h1 : b⁻¹ • μ ≤ μH[d] := by
    refine le_hausdorffMeasure d _ ε hε fun U hU => ?_
    calc b⁻¹ * μ U ≤ b⁻¹ * (b * Metric.ediam U ^ d) := by gcongr; exact h U hU
      _ = Metric.ediam U ^ d := by
        rw [← mul_assoc, ENNReal.inv_mul_cancel hb0 hb, one_mul]
  have h2 : b⁻¹ * μ E ≤ μH[d] E := h1 E
  calc μ E = b * (b⁻¹ * μ E) := by
        rw [← mul_assoc, ENNReal.mul_inv_cancel hb0 hb, one_mul]
    _ ≤ b * μH[d] E := by gcongr

theorem le_dim {μ : Measure X} {d : ℝ≥0} {b ε : ℝ≥0∞} (hb0 : b ≠ 0) (hb : b ≠ ⊤)
    (hε : 0 < ε)
    (h : ∀ U : Set X, Metric.ediam U ≤ ε → μ U ≤ b * Metric.ediam U ^ (d : ℝ))
    {E : Set X} (hE : μ E ≠ 0) : (d : ℝ≥0∞) ≤ dimH E := by
  refine le_dimH_of_hausdorffMeasure_ne_zero fun h0 => hE ?_
  have h1 := mass_le hb0 hb hε h E
  rw [h0, mul_zero] at h1
  exact le_antisymm h1 zero_le
```

Birincisi @thm:haus-mass-distribution teoremidir. Kütüphanede `1` sabiti için `le_hausdorffMeasure` teoremi vardır: küçük çaplı bütün kümeler için `μ U ≤ ediam U ^ d` ise `μ ≤ μH[d]` olur. Bunu `b⁻¹ • μ` ölçüsü için kullanır ve sonunda `b` ile çarparız. Burada `b ≠ 0` ve `b ≠ ⊤`, `ℝ≥0∞` içinde `b * b⁻¹ = 1` verir. İkinci teoremde `μH[d] E = 0` olması `μ E = 0` olmasını gerektirirdi. Dolayısıyla `E` kümesinin Hausdorff ölçüsü `0` değildir ve `d` en çok boyut kadardır.

Kütüphanenin ölçüsü N6'daki ölçüdür, $\omega_s 2^{-s}$ çarpanını içermez. Dolayısıyla buradaki sabit `b`, bu ciltte ise $b \, 2^s/\omega_s$'dir.
:::

::: solution exr:mdns-lines-in-space
1. $z \ne 0$ olsun ve $\beta$, $z$ ile $e$ arasındaki açı olsun. $z$ ekseni çevresindeki küresel koordinatlarda yüzey ölçüsü $\sin \beta \, d\beta \, d\varphi$'dir. $u = \cos \beta$ ile şunu elde ederiz:
$$ \int_{S^2} \frac{d\sigma(e)}{|z \cdot e|^t} = \frac{2\pi}{|z|^t} \int_{-1}^1 \frac{du}{|u|^t} = \frac{4\pi}{1 - t} \cdot \frac{1}{|z|^t} . $$

2. $p_e$ dönüşümünün Lipschitz sabiti $1$'dir ve değerleri $\mathbb{R}$ içindedir, dolayısıyla $\dim_H p_e(A) \le \min(\dim_H A, 1)$. $0 < t < \min(\dim_H A, 1)$ olsun ve $A$ üzerinde $I_t(\mu) < \infty$ olan bir $\mu \ne 0$ sonlu ölçüsü alalım (@cor:mdns-energy-dimension). $\mu_e$, bu ölçünün $p_e$ altındaki görüntüsü olsun. @thm:fub-tonelli ve madde 1 gereğince şu sağlanır:
$$ \int_{S^2} I_t(\mu_e) \, d\sigma(e) = \frac{4\pi}{1 - t} \, I_t(\mu) < \infty . $$
Dolayısıyla hemen her $e$ için $I_t(\mu_e) < \infty$ ve $\dim_H p_e(A) \ge t$ olur. $\min(\dim_H A, 1)$ değerine artarak yakınsayan bir $t$ dizisi alın.

3. $A$ üzerinde $I_1(\mu) < \infty$ olan bir $\mu \ne 0$ alalım. Madde 1'deki hesap $\sigma \{ e : |z \cdot e| \le r \} \le 4\pi r/|z|$ olduğunu gösterir. @thm:mdns-projections ispatının ikinci kısmındaki gibi, Fatou lemması şunu verir:
$$ \int_{S^2} \int \liminf_{j \to \infty} \frac{\mu_e(\overline{B}(u, 1/j))}{2/j} \, d\mu_e(u) \, d\sigma(e) \le 2\pi \, I_1(\mu) < \infty . $$
Hemen her $e$ için $\mu_e$'nin alt türevi $\mu_e$-hemen her yerde sonludur. @lem:hcov-derivative-bounds gereğince $\mu_e$ sıfır kümelerinde sıfırdır. $\mu_e(p_e(A)) > 0$ olduğundan $p_e(A)$ kümesinin uzunluğu pozitiftir.

4. $A$, $v \in S^2$ yönünde, uzunluğu $1$ olan bir doğru parçası olsun. Boyutu $1$'dir. $p_e(A)$ izdüşümü, uzunluğu $|v \cdot e|$ olan bir aralıktır. Bu izdüşüm ancak ve ancak $e$, $v$'ye ortogonal ise bir noktadır. Bu $e$'ler bir büyük çember oluşturur ve bu çemberin boyutu $1$'dir.
:::
