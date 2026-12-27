---
title: Çözümler
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/solutions.md
source_hash: "aef623be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hcov-opening
1. Her diskin çapı $2h$'dir ve alanı $\frac{3\sqrt3}{2} h^2$ olan her altıgen için bir disk vardır. Bu yüzden limit $4h^2 / \big( \frac{3\sqrt3}{2} h^2 \big) = \frac{8}{3\sqrt3} = 1.540$ olur, altıgenler için olanla aynıdır.
2. Çapın karesi $(1 + k^2) h^2$, alan $k h^2$'dir, bu yüzden limit $k + \frac1k$ olur. Bu sayı en az $2$'dir, eşitlik kare için geçerlidir ve sayı $k$ ile birlikte sonsuza ıraksar. Uzun ince parçalar pahalıdır.
3. $d$, döşeme parçalarının ortak çapı, diskler için ise en büyük çap olsun. O zaman $\sum_j d_j \ge \frac1d \sum_j d_j^2$ olur. Sağ taraftaki toplam $d^2/a > 0$ yakınında kalır ve $d \to 0$ olur.
:::

::: answer chk:hcov-normalized
1. $\omega_2 2^{-2} = \frac\pi4 = 0.785$ ve $\omega_3 2^{-3} = \frac{4\pi}{3 \cdot 8} = \frac\pi6 = 0.524$. Bir noktanın her iki ölçüsü de $0$'dır, çünkü nokta kendisini $0$ çapıyla örter.
2. $\mathcal{H}^0(A) = 2$, yani noktaların sayısıdır. $\delta < 1$ için örtünün bir kümesi noktalardan en çok birini içerir, bu yüzden $\mathcal{H}^0_\delta(A) = 2$ olur. $\delta = \infty$ için bir küme her ikisini de örter, bu yüzden $\mathcal{H}^0_\infty(A) = 1$ olur.
3. Yalnızca $\mathcal{H}^s(A) \le 1$. Diğerleri pozitif bir çarpan altında doğruluk değerlerini korur.
:::

::: answer chk:hcov-isodiametric
1. $0 \le x \le 1$ için $A_x$ yalnız $x$ noktasından oluşur, bu yüzden uzunluğu $0$'dır. Sonuç, $(0, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçasıdır. Alan önce de sonra da $0$'dır. Çap $\sqrt2$'den $1$'e iner, doğru parçasının uzunluğu da öyle. Simetrizasyon alanı korur ama uzunluğu korumaz.
2. Simetrizasyon, uzunluğu olan $A_x$ kümelerine ihtiyaç duyar ve lemması kompakt kümeler içindir. Kapanışın çapı $A$'nınkiyle aynıdır ve $|A| \le |K|$ olur. Bu yüzden eşitsizliği $K$ için ispatlamak yeterlidir.
3. $1 \le \frac\pi4 d^2$ eşitsizliği $d \ge \frac{2}{\sqrt\pi} = 1.128$ verir. Alanı $1$ olan diskin çapı budur.
4. İki sayının maksimumu en az aritmetik ortalamaları kadardır ve $\frac12 \big( (b - a) + (d - c) \big)$ ortalaması en az $0$'dır.
:::

::: answer chk:hcov-lebesgue
1. Yüzey, alanı $1$ olan ve doğru parçaları boyunca kesişen altı kareden oluşur. Bu yüzden $\mathcal{H}^2 = 6$ olur. Yüzey, hacim için bir sıfır kümesidir, bu yüzden $\mathcal{H}^3 = 0$ olur.
2. $\theta = \frac14 \cdot \frac19 \cdot \frac12 = \frac{1}{72}$. $(\frac{71}{72})^k < \frac12$ koşulunu sağlayan en küçük $k$, $50$'dir.
3. İzodiyametrik eşitsizlik $|A| \le \mathcal{H}^n_\delta(A)$ alt sınırını verir. @lem:hcov-fill arkasında Vitali lemması vardır ve bu lemma üst sınırı verir.
:::

::: answer chk:hcov-besicovitch
1. $x$ ve $y$ merkezler, $r$ de yarıçap olsun. O zaman $|x - y| > r$ olur ve her iki yuvar da $0$'ı içerdiği için $|x|, |y| \le r$ olur. $|x|$ ve $|y|$ sayılarının her ikisi de pozitiftir, çünkü aksi hâlde $|x - y| \le r$ olur. Bu yüzden $0, x, y$ üçgeninde $0$'ın karşısındaki kenar diğer iki kenarın her birinden uzundur. En uzun kenarın karşısındaki açı en büyük açıdır ve burada diğer iki açının her birinden kesin olarak büyüktür. Üç açının toplamı $180$ derecedir, bu yüzden $0$'daki açı $60$ dereceden büyüktür.
2. En büyük yarıçap $2$'dir, bu yüzden yarıçap $1.6$'dan büyük olmalıdır. Bu, yarıçapları $2$ ve $1.9$ olan $4$ ve $6$ merkezleri için geçerlidir. $9$ merkezinin yarıçapı tam olarak $1.6$'dır, bu yüzden ilk sırada gelemez.
3. Adım 2'de. Sonlu $F$ birleşimi kapalıdır, bu yüzden $U \setminus F$ açıktır ve $A \setminus F$ kümesinin her noktası, $\mathcal{F}$ ailesinin $U \setminus F$ içinde kalan küçük yuvarlarının merkezidir.
:::

::: answer chk:hcov-differentiation
1. $\operatorname{supp} \mu = \{ 0 \}$. $0$ noktasında bölüm $\frac{2r}{1}$'dir, bu yüzden $D_\mu \nu(0) = 0$ olur. Diğer bütün noktalar desteğin dışındadır, bu yüzden $S = \mathbb{R} \setminus \{ 0 \}$ ve $\nu = \nu \llcorner S$ olur.
2. $x \notin L$ için bölüm küçük $r$ değerlerinde $0$'dır, bu yüzden $D_\mu \nu(x) = 0$ olur. $x \in L$ için bölüm $\frac{2r}{\pi r^2} \to \infty$ olur. Bu yüzden $S = L$ olur ve $\nu$ tekildir.
3. Birincisi, yani $\nu(A) \le \sum_j \nu(\overline{B}_j)$. Yuvarlar $A$'yı yalnızca $\mu$'nün bir sıfır kümesi farkıyla dolduruyorsa, $A$'nın geri kalanının $\nu$ için ölçüsü pozitif olabilir.
:::

::: answer chk:hcov-densities
1. $0$ çevresindeki küçük bir yuvar, uzunluğu $r$ olan $m$ parça içerir, bu yüzden yoğunluk $\frac{mr}{2r} = \frac m2$ olur. $m \ge 3$ için bu, $1$'den büyüktür. Sınırlar hemen her nokta için geçerlidir ve bir noktanın $\mathcal{H}^1$ ölçüsü $0$'dır.
2. Bölüm $\frac{\omega_n}{\omega_s} r^{n - s}$'dir. Bu yüzden yoğunluk $s < n$ için $0$, $s = n$ için $1$, $s > n$ için $\infty$ olur.
3. $\omega_0 = 1$'dir ve $\overline{B}(x, r)$ yuvarının ölçüsü $\mu(\{ x \})$ sayısına yakınsar, bu yüzden $\Theta^0(\mu, x) = \mu(\{ x \})$ olur. $\mathcal{H}^0$ ölçüsü noktaları sayar. $A$'nın her noktasının kütlesi en az $t$ ise $\mu(A)$, nokta sayısının en az $t$ katıdır. Her noktanın kütlesi en çok $t$ ise $\mu(A)$, bu sayının en çok $t$ katıdır. Sayılamaz bir küme için ikinci sınır $\infty$'dur.
:::

::: answer chk:hcov-vector-measures
1. $|\nu| = 3 \delta_0 + 2 \delta_1$, $\sigma(0) = 1$ ve $\sigma(1) = -1$. Diğer noktalardaki değerlerin önemi yoktur.
2. $\int \varphi \, d\mu_j = \varphi(\frac1j) \to \varphi(0)$, bu yüzden $\mu = \delta_0$ olur. $[0, 1]$ için değerler $1 \to 1$ olur ve bu, sınır $0$'ı içerdiği hâlde $\mu([0, 1])$'e eşittir. @prop:hcov-weak-limits içindeki koşul yeterlidir ama gerekli değildir. $(0, 1]$ için $\mu_j(B) = 1$ ve $\mu(B) = 0$ olur, bu yüzden limit yanlıştır. $[-1, 1]$ için doğrudur.
3. Evet, $\nu = 0$ ile: $\varphi(\frac1j) - \varphi(0) \to 0$. $|\nu_j| = \delta_{1/j} + \delta_0$ değişimleri $2 \delta_0$'a yakınsar, ama $|\nu| = 0$ olur.
:::

::: answer chk:hcov-computing
1. Bir yuvar yalnızca merkezi seçilmiş bir yuvarın içindeyse atlanır. Aksi hâlde yuvarın kendisi seçilir ve kendi merkezini içerir.
2. İkincisi. Şimdi $i < j$ için $r_j \ge r_i$ olur ve $r_j / r_i$ için bir üst sınır yoktur. Birinci eşitsizlik kalır, çünkü seçilmiş hiçbir merkez daha önceki bir yuvarın içinde değildir. İspatın 3. adımı ikinci eşitsizliği kullanır. O olmadan yeni bir yuvar, @exr:hcov-greedy-random alıştırmasındaki gibi, istenen sayıda önceki yuvarla kesişebilir.
:::

## Alıştırmalar

::: solution exr:hcov-omega
$\Gamma(\frac32) = \frac{\sqrt\pi}{2}$, $\Gamma(2) = 1$, $\Gamma(\frac52) = \frac{3 \sqrt\pi}{4}$, $\Gamma(3) = 2$ ve $\Gamma(\frac72) = \frac{15 \sqrt\pi}{8}$. Buna göre şunları buluruz:
$$ \omega_1 = 2 , \quad \omega_2 = \pi , \quad \omega_3 = \frac{4\pi}{3} = 4.189 , \quad \omega_4 = \frac{\pi^2}{2} = 4.935 , \quad \omega_5 = \frac{8 \pi^2}{15} = 5.264 . $$
Yineleme için $\Gamma(\frac{n+2}{2} + 1) = \frac{n+2}{2} \, \Gamma(\frac n2 + 1)$ eşitliğini kullanın. O zaman şu elde edilir:
$$ \omega_{n+2} = \frac{\pi \cdot \pi^{n/2}}{\frac{n+2}{2} \, \Gamma(\frac n2 + 1)} = \frac{2\pi}{n+2} \, \omega_n . $$
:::

::: solution exr:hcov-polygon
Bir doğru üzerinde, dolayısıyla her kenar üzerinde, $\mathcal{H}^1$ uzunluktur. İki kenarın en çok bir ortak noktası vardır ve noktaların $\mathcal{H}^1$ ölçüsü $0$'dır. Bu yüzden $\mathcal{H}^1(\partial P) = \ell$ olur. $\mathcal{H}^1$ ölçüsü sonlu olan bir kümenin $\mathcal{H}^2$ ölçüsü $0$'dır, bu yüzden $\mathcal{H}^2(\partial P) = 0$ olur.

@thm:hcov-lebesgue gereğince $\mathcal{H}^2(P) = |P| = a$ olur. $P$'nin içi, kenarı bir $h > 0$ olan bir kare içerir. Bu kare, her $m$ için, uzunluğu $h$ olan $m$ tane ayrık paralel doğru parçası içerir. Bu yüzden her $m$ için $\mathcal{H}^1(P) \ge mh$ ve dolayısıyla $\mathcal{H}^1(P) = \infty$ olur.
:::

::: solution exr:hcov-reuleaux-ratio
1. $1$ çapı için alanlar $\frac{\pi - \sqrt3}{2}$ ve $\frac\pi4$'tür. Bölüm $\frac{2 (\pi - \sqrt3)}{\pi} = 2 - \frac{2\sqrt3}{\pi} = 0.8973$ olur, yani $\%89.7$'dir. Bölüm her çap için aynıdır.
2. Reuleaux üçgeninin, yarıçapı $1$ ve açısı $\frac\pi3$ olan üç yayı vardır. Bunların toplam uzunluğu $\pi$'dir. Çapı $1$ olan çemberin uzunluğu da $\pi$'dir. Demek ki iki uzunluk eşittir ve yalnızca alanlar farklıdır.
:::

::: solution exr:hcov-half-disc
*$(1, 0)$ yönü.* $y \in [0, 1]$ yüksekliğindeki kiriş, $-\sqrt{1 - y^2}$'den $\sqrt{1 - y^2}$'ye giden doğru parçasıdır. Orta noktası zaten $x = 0$ ekseni üzerindedir, bu yüzden sonuç $H$'nin kendisidir.

*$(0, 1)$ yönü.* $x \in [-1, 1]$ üzerindeki kiriş $0$'dan $\sqrt{1 - x^2}$'ye gider. Bu yüzden sonuç $\{ |y| \le \frac12 \sqrt{1 - x^2} \}$ kümesidir. Bu, yarı eksenleri $1$ ve $\frac12$ olan $x^2 + 4y^2 \le 1$ elipsidir.

Üç alanın hepsi $\frac\pi2$'dir. Çap her seferinde $2$'dir: üç küme de kapalı birim diskin içindedir ve $(\pm 1, 0)$ noktalarını içerir.
:::

::: solution exr:hcov-besicovitch-line
1. $A$'yı örten, en az sayıda aralıktan oluşan bir alt aile seçin. $p$ noktasının bunlardan üçünün içinde olduğunu varsayalım. $I = [a, b]$ sol ucu en küçük olan, $J = [c, d]$ de sağ ucu en büyük olan aralık olsun. O zaman $I \cup J \supset [a, p] \cup [p, d] = [a, d]$ olur ve bu, üç aralığın hepsini içerir. Bu yüzden üçüncü bir aralığı, $I = J$ ise bunlardan ikisini çıkarabiliriz. Bu, seçimle çelişir.
2. Yine seçim gereği alt ailenin hiçbir aralığı bir başkasını içermez. Bu yüzden onları sol uçlarına göre $a_1 < a_2 < \dots < a_m$ diye sıralarsak $b_1 < b_2 < \dots < b_m$ de olur. $I_j$ ile $I_k$'nin $k \ge j + 2$ iken kesiştiğini varsayalım. O zaman $a_k \le b_j$ ve şu olur:
$$ a_j < a_{j+1} < a_k \le b_j < b_{j+1} . $$
Demek ki $a_k$; $I_j$, $I_{j+1}$ ve $I_k$ aralıklarının içindedir ve bu, madde 1 ile çelişir. Dolayısıyla tek numaralı aralıklar ayrıktır, çift numaralı aralıklar da öyle.
3. $A = \{ 0, 2 \}$ olsun ve $[-1, 1]$ ile $[1, 3]$ aralıklarını alalım. Her merkez yalnızca kendi aralığının içindedir, bu yüzden her ikisine de ihtiyacımız vardır ve bunların ortak noktası $1$'dir.
:::

::: solution exr:hcov-unbounded
1. Her $[0, 2k]$ aralığı $0$'ı içerir. Bu yüzden $\mathcal{F}$'nin ayrık aralıklarından oluşan bir ailenin en çok bir üyesi vardır. Sonlu sayıda ailenin hepsinde birlikte yalnızca sonlu sayıda aralık vardır ve bunların birleşimi sınırlıdır. Ama $A$ sınırsızdır. $[0, 2k]$ aralığının merkezi $k$, yarıçapı $k$'dir, bu yüzden yarıçaplar için sınır dışında @thm:hcov-besicovitch teoreminin bütün varsayımları sağlanır.
2. Teorem yine geçerlidir. $\mathcal{F}$'nin, merkezi $A$'da olan bir yuvarının yarıçapının $r \ge \operatorname{diam} A$ olduğunu varsayalım. Bu yuvar $A$'yı içerir ve bir yuvarlı bir aile yeterlidir. Aksi hâlde bütün yarıçaplar $\operatorname{diam} A < \infty$ değerinden küçüktür. O zaman teorem olduğu gibi uygulanır.
:::

::: solution exr:hcov-jung
1. $f(x) = \max_{y \in K} |x - y|$ fonksiyonu süreklidir, çünkü $|f(x) - f(x')| \le |x - x'|$ olur. $|x| \to \infty$ için sonsuza ıraksar. Bu yüzden bir $\varrho$ minimumu vardır. $f$'nin bu değeri aldığı bir nokta merkezdir. Burada $\varrho > 0$ olur, çünkü $K$'nin çapı $1$'dir. Merkezi $0$'a kaydırırız.

2. $T = \{ y \in K : |y| = \varrho \}$ olsun. Bu küme kompakttır ve boş değildir. $0$'ın onun dışbükey örtüsünde olduğunu gösterelim. $\mathbb{R}^n$'de kompakt bir kümenin dışbükey örtüsü kompakttır. Bu örtü $0$'ı içermiyorsa, $p$ onun $0$'a en yakın noktası olsun ve $c = |p| > 0$ ile $e = p / c$ koyalım. O zaman bütün $y \in T$ için $e \cdot y \ge c$ olur. Merkezi, $0 < \varepsilon < c$ olmak üzere $\varepsilon e$ noktasına taşıyın. $e \cdot y > \frac c2$ olan $y \in K$ noktaları şunu sağlar:
$$ |y - \varepsilon e|^2 = |y|^2 - 2 \varepsilon \, e \cdot y + \varepsilon^2 \le \varrho^2 - \varepsilon c + \varepsilon^2 < \varrho^2 . $$
$y \in K$ noktalarından $e \cdot y \le \frac c2$ olanlar, $T$'nin hiçbir noktasını içermeyen kompakt bir küme oluşturur. Bu yüzden bu küme üzerinde bir $\varrho' < \varrho$ ile $|y| \le \varrho'$ geçerlidir ve $\varepsilon$ küçükse $|y - \varepsilon e| \le \varrho' + \varepsilon < \varrho$ olur. Böyle bir $\varepsilon$ için $f(\varepsilon e) < \varrho$ olur ve bu olanaksızdır.

Demek ki $x_i \in T$, $\lambda_i > 0$ ve $\sum_i \lambda_i = 1$ olmak üzere $0 = \sum_{i=1}^m \lambda_i x_i$ olur. Böyle toplamlardan $m$'si en küçük olan birini alın. $m > n + 1$ ise, hepsi birden $0$ olmayan ve $\sum_i \beta_i = 0$ ile $\sum_i \beta_i x_i = 0$ eşitliklerini sağlayan $\beta_i$ sayıları vardır, çünkü bunlar $m$ bilinmeyenli $n + 1$ doğrusal denklemdir. $t$, bütün $i$'ler için $\lambda_i - t \beta_i \ge 0$ olan en büyük sayı olsun. Bu sayı vardır, çünkü en az bir $\beta_i$ pozitiftir. O zaman $\lambda_i - t \beta_i$ sayılarından biri $0$'dır ve $0$, daha az sayıda noktanın bir dışbükey bileşimidir. Bu, $m$'nin seçimiyle çelişir.

3. $\sum_i \lambda_i x_i = 0$ olduğu için şu geçerlidir:
$$ \sum_i \lambda_i |x_i - x_k|^2 = \sum_i \lambda_i \big( 2 \varrho^2 - 2 x_i \cdot x_k \big) = 2 \varrho^2 . $$
$i = k$ olan terim $0$'dır, diğerleri en çok $\lambda_i$'dir. Bu yüzden $2 \varrho^2 \le 1 - \lambda_k$ olur. $k = 1, \dots, m$ üzerinden toplam $2 m \varrho^2 \le m - 1$ verir. Dolayısıyla şu elde edilir:
$$ \varrho^2 \le \frac{m - 1}{2m} = \frac12 - \frac{1}{2m} \le \frac12 - \frac{1}{2(n + 1)} = \frac{n}{2n + 2} . $$

4. $x_1, \dots, x_{n+1}$, kenarı $1$ olan bir düzgün simpleksin köşeleri olsun, örneğin $\mathbb{R}^{n+1}$ uzayının $\sum_i y_i = \frac{1}{\sqrt2}$ hiperdüzlemindeki $\frac{1}{\sqrt2} e_i$ noktaları. Merkezi $0$ olsun, yani $\sum_i x_i = 0$ ve bütün $i$'ler için $|x_i| = \varrho$ olsun. Madde 3'teki toplam, $\lambda_i = \frac{1}{n+1}$ ile şimdi $\frac{n}{n+1} = 2 \varrho^2$ olur, bu yüzden $\varrho^2 = \frac{n}{2n+2}$ olur. Her $z \in \mathbb{R}^n$ için şu geçerlidir:
$$ \sum_i |x_i - z|^2 = (n + 1) ( \varrho^2 + |z|^2 ) , $$
bu yüzden en az bir köşenin $z$'ye uzaklığı en az $\varrho$'dur. Yarıçapı daha küçük olan hiçbir yuvar simpleksi içermez.
:::

::: solution exr:hcov-isodiametric-equality
$n = 1$ için $K$ kümesi, uzunluğu $2$ olan bir aralıktır. Bu bir yuvardır. $n \ge 2$ olsun.

1. $K$ kompakt ve dışbükeydir, $K^s$ de birim yuvardır. Bu yüzden $|x| \le 1$ için $K_x$ kümesi, uzunluğu $2H(x)$ olan bir doğru parçasıdır ve $c(x) - H(x)$'ten $c(x) + H(x)$'e kadar olan sayılardan oluşur. $x + (c(x) + H(x)) e$ ve $-x + (c(-x) - H(x)) e$ noktaları $K$'ye aittir. $D = c(x) - c(-x)$ ile bunların uzaklığı şunu verir:
$$ 4 |x|^2 + (D + 2H(x))^2 \le 4 , \quad \text{yani} \quad (D + 2H(x))^2 \le 4H(x)^2 \quad \text{ve} \quad D \le 0 . $$
Aynı şey, $x$'in yerine $-x$ konulunca $-D \le 0$ verir. Bu yüzden $D = 0$ olur.

2. $H = H(x)$, $H' = H(z)$ ve $D = c(x) - c(z)$ olsun. $D \ge 0$ olduğunu varsayabiliriz. $x + (c(x) + H) e$ ve $-z + (c(-z) - H') e$ noktaları $K$'ye aittir ve $c(-z) = c(z)$ olur. Bu yüzden $|x + z|^2 + (D + H + H')^2 \le 4$ olur. $|x + z|^2 = 2|x|^2 + 2|z|^2 - |x - z|^2$ olduğu için $4 - |x + z|^2 = 2H^2 + 2H'^2 + |x - z|^2$ olur. Dolayısıyla şu geçerlidir:
$$ 2D (H + H') \le D^2 + 2D (H + H') \le 2H^2 + 2H'^2 - (H + H')^2 + |x - z|^2 = (H - H')^2 + |x - z|^2 . $$
$\rho < 1$ olan bir $\{ |x| \le \rho \}$ yuvarı üzerinde $H$ fonksiyonu Lipschitz'dir ve en az $\sqrt{1 - \rho^2} > 0$'dır. Bu yüzden öyle bir $M$ sayısı vardır ki bu yuvar üzerinde $|c(x) - c(z)| \le M |x - z|^2$ olur. $x$'ten $z$'ye giden doğru parçasını $k$ eşit parçaya bölün. O zaman $k \to \infty$ için $|c(x) - c(z)| \le k M (|x - z| / k)^2 \to 0$ olur. Bu yüzden $c$, $|x| < 1$ için bir $c_0$ sabitidir.

Böylece $K$, $|x| < 1$ ve $|t - c_0| \le H(x)$ olan $x + te$ noktalarını içerir. $K$ kapalı olduğu için $c_0 e$ çevresindeki kapalı birim yuvarı içerir. $K$'nin bu yuvarın dışında bir $y$ noktası olduğunu varsayalım. Yuvarın $y$'nin karşısındaki noktasının $y$'ye uzaklığı $2$'den büyüktür ve bu, $\operatorname{diam} K = 2$ ile çelişir. Demek ki $K$ bu yuvardır.

3. $K_0 = K$ olsun ve $K_i$, $K_{i-1}$ kümesinin $e_i$ yönündeki simetrizasyonu olsun. Bütün $K_i$ kümeleri kompakttır, $|K_i| = \omega_n$ ve $\operatorname{diam} K_i \le 2$ olur. Ayrıca dışbükeydirler: $A$ dışbükeyse $A_{(1 - t) x + t z}$ kümesi $(1 - t) A_x + t A_z$ kümesini içerir, bu yüzden $|A_x|$ uzunluğu $x$'in içbükey bir fonksiyonudur. @thm:hcov-isodiametric gereğince çaplar tam olarak $2$'dir.

Teoremin ispatı gereğince $K_n$, $0$ çevresindeki kapalı birim yuvarın içindedir. Kapalıdır ve hacmi yuvarın tüm hacmidir, bu yüzden bu yuvarın kendisidir. Yuvarın bir noktası eksik olsaydı, çevresindeki küçük bir yuvar da eksik olurdu ve bunun birim yuvar içinde hacmi pozitif olan bir parçası vardır.

Şimdi geriye doğru gidelim. $K_i$'nin, merkezi $w$ olan bir kapalı birim yuvar olduğunu varsayalım. $K_i$, $e_i^\perp$ alt uzayına göre yansıma altında simetrik olduğu için $w \in e_i^\perp$ olur. $-w$ kadar kaydırma, $e_i$ yönündeki simetrizasyon ile değişmelidir. Bu yüzden $K_{i-1} - w$ kümesinin simetrizasyonu $0$ çevresindeki kapalı birim yuvardır ve madde 2 gereğince $K_{i-1}$ kümesi bir yuvardır. $n$ adımdan sonra $K_0 = K$'nin bir yuvar olduğunu görürüz.
:::

::: solution exr:hcov-line-density
1. $x \in L$ için $\mu(\overline{B}(x, r)) = 2r$ olur, bu yüzden bölüm $\frac{2}{\omega_s} r^{1 - s}$'dir. Yoğunluk $s < 1$ için $0$, $s = 1$ için $1$, $s > 1$ için $\infty$ olur. $x \notin L$ için küçük yuvarlar $L$ ile kesişmez ve yoğunluk her $s$ için $0$'dır.
2. $r \ge a$ için yuvar, uzunluğu $2 \sqrt{r^2 - a^2}$ olan bir doğru parçası keser. Bu uzunluk ancak ve ancak $4 (r^2 - a^2) > r^2$, yani $r > \frac{2a}{\sqrt3} = 1.155 \, a$ ise $r$'den büyüktür. $r < a$ için ölçü $0$'dır.
:::

::: solution exr:hcov-different-densities
$\nu = \mu / \mu(C)$ olsun. Ölçekleme gereği $k$ düzeyindeki her aralığın $\nu$ ölçüsü $2^{-k}$'dir ve $(3^{-k})^s = 2^{-k}$ olur. $q(r) = \nu(\overline{B}(x, r)) / r^s$ bölümünün $r \to 0$ için üst ve alt limitlerinin farklı olduğunu gösterelim. $\mu$'nün yoğunlukları, aynı limitlerin $\mu(C) / \omega_s$ sabitiyle çarpımıdır.

*Uç noktalar.* $x$, $j$ düzeyindeki bir aralığın bir uç noktası olsun. Simetri gereği sol uç nokta olsun. $x$'in solunda uzunluğu en az $3^{-j}$ olan bir boşluk vardır. $k \ge j$ için yarıçapı $3^{-k}$ olan yuvar, $k$ düzeyinin $x$'te başlayan aralığını içerir, bu yüzden $q(3^{-k}) \ge 1$ olur. $k > j$ için $r = 2 \cdot 3^{-k-1}$ olsun. Yuvar, $k$ düzeyindeki bu aralığın sol üçte birini ve sağ üçte birinin yalnız bir noktasını içerir. Ölçüsü $2^{-k-1}$'dir, bu yüzden şu olur:
$$ q(r) = \frac{2^{-k-1}}{2^s \cdot 2^{-k-1}} = 2^{-s} = 0.6458 . $$
Demek ki alt limit en çok $0.6458$, üst limit en az $1$'dir.

*Diğer noktalar.* $x$'i $3$ tabanında $0$ ve $2$ rakamlarıyla yazın. $x$ bir uç nokta olmadığı için rakamlar bir yerden sonra sabit kalmaz. Bu yüzden sonsuz çoklukta $k$ için $k + 1$ ve $k + 2$ numaralı rakamlar $02$ ya da $20$'dir. $I$, $k$ düzeyinin $x$'i içeren aralığı olsun. O zaman $x$, $I$'yi her iki parçanın uzunluğu en çok $\frac79 \cdot 3^{-k}$ olacak biçimde böler. Yarıçapı $r = \frac79 \cdot 3^{-k}$ olan yuvar $I$'yi içerir, bu yüzden $q(r) \ge (\frac97)^s = 1.172$ olur.

Öte yandan $I$'nin yanındaki boşlukların uzunluğu en az $3^{-k}$'dir. Bu yüzden $r < 3^{-k}$ için yuvar $k$ düzeyindeki başka hiçbir aralıkla kesişmez ve $q(r) \le 2^{-k} / r^s$ olur. Bu, $r \to 3^{-k}$ için $1$'e yakınsar. Demek ki alt limit en çok $1$, üst limit en az $1.172$'dir.
:::

::: solution exr:hcov-spherical-segment
1. $\ell$, $E$'nin uzunluğu olsun. $E$'yi $m$ eşit parçaya bölün ve parçaların orta noktaları çevresinde, yarıçapı $\frac{\ell}{2m}$ olan kapalı yuvarları alın. Bunlar $E$'yi örter ve $\omega_1 \cdot m \cdot \frac{\ell}{2m} = \ell$ olur. $m \to \infty$ için çaplar $0$'a yakınsar, bu yüzden $\mathcal{S}^1(E) \le \ell$ olur.

Diğer yön için $U_j$ kümeleri $E$'yi örtsün. Her $E \cap U_j$, uzunluğu en çok $\operatorname{diam} U_j$ olan kapalı bir doğru parçasının içindedir. $E$'yi örten doğru parçalarının uzunluklarının toplamı en az $\ell$'dir. Dolayısıyla $\ell \le \mathcal{H}^1(E) \le \mathcal{S}^1(E) \le \ell$ olur.

2. $T \colon V \to \mathbb{R}^m$ bir izometri olsun. $\mathbb{R}^m$'nin, merkezleri $y_j$ ve yarıçapları $r_j$ olan yuvarları $T(A)$'yı örtsün. O zaman $\mathbb{R}^n$'nin, merkezleri $T^{-1} y_j$ olan ve aynı yarıçapları taşıyan yuvarları $A$'yı örter. Bu yüzden $\mathcal{S}^m(A) \le \mathcal{S}^m(T(A))$ olur. $\mathbb{R}^m$ içinde @thm:hcov-lebesgue gereğince sağ taraf $\mathcal{H}^m(T(A))$'ya eşittir ve $T$ bir izometri olduğu için bu, $\mathcal{H}^m(A)$'dır. @prop:hcov-spherical ile gelen $\mathcal{H}^m(A) \le \mathcal{S}^m(A)$ eşitsizliğiyle birlikte eşitliği elde ederiz.
:::

::: solution exr:hcov-lost-mass
1. $\varphi \in C_c((0, 1))$ olsun. Desteği bir $a > 0$ noktasında başlar, bu yüzden $\frac1j < a$ için $\int \varphi \, d\mu_j = 0$ olur. $\Omega$ içindeki limit $0$'dır. $\varphi \in C_c(\mathbb{R})$ için $j \int_0^{1/j} \varphi \, dx$ sayısı, $\varphi$'nin $0$ yakınındaki bir ortalamasıdır ve $\varphi(0)$'a yakınsar. $\mathbb{R}$ içindeki limit $\delta_0$'dır. $1$ kütlesi $\Omega$'nın sınırına gider.
2. @prop:hcov-weak-limits önermesinin 1. maddesi, $V = \Omega$ ile $\mu(\Omega) \le \liminf_j \mu_j(\Omega)$ verir. $\varepsilon > 0$ olsun ve $K$ kompakt kümesini alın. O zaman $\mu_j(\Omega) \le \mu_j(K) + \varepsilon$ olur ve önermenin 2. maddesi gereğince şu geçerlidir:
$$ \limsup_{j \to \infty} \mu_j(\Omega) \le \limsup_{j \to \infty} \mu_j(K) + \varepsilon \le \mu(K) + \varepsilon \le \mu(\Omega) + \varepsilon . $$
$\mu(K)$ sayısı sonludur, bu yüzden bütün bu limitler sonludur. $\varepsilon \to 0$ alın.
:::

::: solution exr:hcov-greedy-random
1. `examples/N20/covering` paketinde rastgele diskler için bir üreteç vardır. $1$ başlangıç değeriyle program şu sayıları bulur.

| $m$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- |
| seçilen diskler | $49$ | $76$ | $74$ |
| aileler | $3$ | $6$ | $6$ |

Başka başlangıç değerleri $m = 100$ için $3$ ya da $4$, daha büyük iki sayı için $5$ ya da $6$ aile verir. İspattaki sınır $81$'dir. Yarıçapı $0$'a yakın bir disk yalnızca daha büyük hiçbir disk merkezini örtmüyorsa seçilir, bu yüzden seçilen diskler arasında az sayıda küçük disk vardır.

2. $m$ diskin hepsi $0$ noktasını içerir, bu yüzden herhangi ikisi kesişir. $i$ numaralı disk yatay ekseni $[0, 2 \cdot 3^{-i}]$ aralığında keser.

*Önce en büyük.* İlk diskin merkezi $\frac13$, yarıçapı $\frac13$'tür. Bütün $3^{-j}$ noktalarını içerir. Program bir disk seçer ve bir aile yeterlidir.

*Önce en küçük.* $3^{-j}$ merkezi, numarası $i > j$ olan bir diskin içinde değildir, çünkü $3^{-j} \ge 3 \cdot 3^{-i} > 2 \cdot 3^{-i}$ olur. Bu yüzden program $m$ diskin hepsini seçer ve her birinin kendi ailesine ihtiyacı vardır. Ailelerin sayısını sınırlayan şey, büyüklüğe göre sıralamadır.
:::

::: solution exr:hcov-counting
1. $\kappa(B) = 0$ yalnızca $B = \varnothing$ için geçerlidir ve $\lambda(\varnothing) = 0$ olur.
2. Böyle bir $f$ olduğunu varsayalım. $B = \{ x \}$ için, her $x$'te $f(x) = \int_{\{ x \}} f \, d\kappa = \lambda(\{ x \}) = 0$ buluruz. Bu yüzden $f = 0$ ve $\lambda = 0$ olur ve bu yanlıştır.
3. Radon ve Nikodym'in teoremi $\sigma$-sonlu ölçülere ihtiyaç duyar. Sayma ölçüsü sonlu olan kümelerin sayılabilir bir birleşimi sayılabilirdir, bu yüzden $\kappa$, $\mathbb{R}$ üzerinde $\sigma$-sonlu değildir. @thm:hcov-differentiation bir Radon ölçüsüne ihtiyaç duyar. Ama $\kappa([0, 1]) = \infty$'dur ve $[0, 1]$ kompakttır.
:::

::: solution exr:hcov-cantor-densities
$\nu = \mu / \mu(C)$ ve $F(t) = \nu([0, t])$ olsun. O zaman şu geçerlidir:
$$ \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} = \frac{\nu(\overline{B}(x, r))}{(2r)^s} . $$
$k$ düzeyindeki bir aralığın uzunluğu $3^{-k}$, $\nu$ ölçüsü $2^{-k} = (3^{-k})^s$'dir. $0 \le t \le 1$ için $F(t) \le t^s$ eşitsizliğini kullanırız; bu, @exr:haus-hausdorff alıştırmasının bir parçasıdır.

1. $x$ çevresinde yarıçapı $3^{-k}$ olan yuvar, $k$ düzeyinin $x$'i içeren aralığını içerir. Bu yüzden $r = 3^{-k}$ için bölüm en az $2^{-k} / (2^s \cdot 2^{-k}) = 2^{-s}$'dir. $x = 0$ noktasında bölüm, her $r \le 1$ için $F(r) / (2r)^s \le 2^{-s}$ olur. Demek ki $0$'daki üst yoğunluk $2^{-s}$'dir.

2. $x \in C$ ve $0 < r < \frac13$ olsun. $I$, $\overline{B}(x, r) \cap C$ kümesini içeren, $k$ düzeyi en büyük olan aralık olsun. Bu aralık vardır, çünkü bu kümenin birden fazla noktası vardır. $I$'yi $[0, 1]$'e ölçekleyin. O zaman $\nu$, $2^k$ çarpanını alır, $r^s$ de aynı $3^{ks} = 2^k$ çarpanını alır, bu yüzden bölüm değişmez. Şimdi ölçeklenmiş yuvar $[0, \frac13]$ ve $[\frac23, 1]$ aralıklarının her ikisiyle $C$'nin noktalarında kesişir. Simetri gereği $x \le \frac13$ olsun ve ölçeklenmiş yarıçap için $r$ yazalım. O zaman $x + r \ge \frac23$ olur, bu yüzden $r \ge \frac13$ olur. Sağ üçte birde yuvar en çok $x + r - \frac23 \le r - \frac13$ uzunluğuna ulaşır. $v = \min(3r - 1, 1)$ ile bu şunu verir:
$$ \nu(\overline{B}(x, r)) \le \tfrac12 + \tfrac12 F(v) \le \tfrac12 (1 + v^s) \le \Big( \frac{1 + v}{2} \Big)^s \le \Big( \frac{3r}{2} \Big)^s , $$
çünkü $t^s$ içbükey bir fonksiyondur. Bu yüzden bölüm bütün $r < \frac13$ değerleri için en çok $(\frac34)^s = 0.8340$'tır.

3. $m \ge 1$ olsun. $x$'in $3$ tabanındaki rakamlarının $k$ numaralı yerden sonra $0$ ve ardından $m$ kez $2$ olduğunu varsayalım. $k$ düzeyinin $x$'i içeren $I$ aralığını $[0, 1]$'e ölçekleyin. O zaman $\frac13 - 3^{-m-1} \le x \le \frac13$ olur. Ölçeklenmiş yarıçapı $\frac23$ olan yuvar $[0, \frac13]$'ü ve $[\frac23, 1 - 3^{-m-1}]$'i içerir. Ölçüsü $2^{-m-1}$ olan en çok bir aralığı kaçırır. Bu yüzden bölüm en az şudur:
$$ \frac{1 - 2^{-m-1}}{(4/3)^s} = \big( \tfrac34 \big)^s \big( 1 - 2^{-m-1} \big) . $$
$x$'in rakamları $\nu$ için bağımsızdır ve her biri $\frac12$ olasılıkla $0$ ya da $2$'dir. Yerleri $m + 1$ uzunluğunda bloklara bölün. Bir blok $2^{-m-1}$ olasılıkla $0$ ve ardından $m$ kez $2$'dir. Verilen bir yerden sonraki blokların hiçbirinin bu biçimde olmaması olasılığı $\prod (1 - 2^{-m-1}) = 0$'dır. Bu yüzden $\nu$'ye göre hemen her $x$ için böyle sonsuz çoklukta $k$ vardır ve bu, bütün $m$'ler için aynı anda geçerlidir. $\frac23 \cdot 3^{-k}$ yarıçapları $0$'a yakınsar. Dolayısıyla her $m$ için $\Theta^{*s}(\mu, x) \ge (\frac34)^s (1 - 2^{-m-1})$ olur ve $m \to \infty$, madde 2'de eşitliği verir.

4. Madde 3 gereğince üst yoğunluk $C$'nin hemen her noktasında $t = (\frac34)^s$'dir. Diğer noktalar $\mu$ için ve $\mathcal{H}^s$ için bir sıfır kümesi oluşturur. Bu yüzden teorem şunu verir:
$$ 0.8340 \cdot \mathcal{H}^s(C) \le \mu(C) \le 2^s \big( \tfrac34 \big)^s \, \mathcal{H}^s(C) = \big( \tfrac32 \big)^s \, \mathcal{H}^s(C) = 1.2915 \cdot \mathcal{H}^s(C) . $$
Gerçekte $\mu(C) = \mathcal{H}^s(C)$ olur. Demek ki sabitlerin hiçbiri $1$ değildir ve her iki yönde de bir kayıp olabilir.
:::

::: solution exr:hcov-cubes
1. $Q(x, r)$, $|x|_\infty = \max_i |x_i|$ normu için kapalı yuvardır. @thm:hcov-besicovitch teoreminin ispatı yalnızca aşağıdaki olguları kullanır.

- Adım 1, 2, 3 ve 5, üçgen eşitsizliğini ve $|tx| = |t| \, |x|$ eşitliğini kullanır. Adım 3'te $y_i = 2 x_i / |x_i|$ ve $z = \rho x_j / |x_j|$ noktaları her norm için tanımlıdır ve $|x_j - z| = |x_j| - \rho$ her norm için geçerlidir.
- Adım 2 ve 3, yarıçapı $r$ olan bir yuvarın hacminin birim yuvarın hacminin $r^n$ katı olduğunu kullanır. Küpün hacmi $(2r)^n$'dir.

Bu yüzden ispat, $|\cdot|$ yerine $|\cdot|_\infty$ konularak kelimesi kelimesine geçerlidir ve yine $9^n$ verir.

2. @thm:hcov-fill-radon teoreminin ispatı örtü teoremini kullanır, bir de açık bir kümenin bir noktası çevresindeki küçük kapalı yuvarların bu kümenin içinde olduğunu kullanır. Bu yüzden küpler için geçerlidir. @lem:hcov-derivative-bounds ve @thm:hcov-differentiation ispatları yalnızca doldurma teoremini ve genel ölçü teorisini kullanır. $\mu$'nün desteği küpler için ve yuvarlar için aynı kümedir, çünkü her küp aynı merkezli bir yuvar içerir ve bunun tersi de geçerlidir. Borel fonksiyonlarıyla ilgili kısımdaki limit de geçerlidir: $x_k \to x$ için $\limsup_k 1_{Q(x_k, r)} \le 1_{Q(x, r)}$ olur.

Bu yüzden $D'(x) = \lim_{r \to 0} \nu(Q(x, r)) / \mu(Q(x, r))$ limiti $\mu$'ye göre hemen her $x$ için vardır. Küpler için @eq:hcov-decomposition gereğince $D'$, mutlak sürekli $\nu_a$ kısmının $\mu$'ye göre bir yoğunluğudur ve aynı şey $D_\mu \nu$ için de doğrudur. @thm:radn-radon-nikodym gereğince böyle bir yoğunluk, $\mu$'nün bir sıfır kümesi farkıyla biriciktir.
:::

::: solution exr:hcov-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Gamma.BohrMollerup
import Mathlib.MeasureTheory.Measure.Hausdorff

open MeasureTheory Measure

theorem square : (μH[2] : Measure (Fin 2 → ℝ)) = volume := by
  have h := hausdorffMeasure_pi_real (ι := Fin 2)
  simpa using h

theorem factor : Real.pi ^ ((2 : ℝ) / 2) / Real.Gamma ((2 : ℝ) / 2 + 1) / 2 ^ (2 : ℝ)
    = Real.pi / 4 := by
  norm_num [Real.Gamma_two]
```

1. Mathlib'in `hausdorffMeasure_pi_real` teoremi, herhangi bir sonlu indis tipiyle `ι → ℝ` içindir ve burada indis tipinin iki elemanı vardır. Uzaklık, $|x_1 - y_1|$ ve $|x_2 - y_2|$ sayılarının maksimumudur ve yuvarları karelerdir. Bu uzaklık için çapı $d$ olan bir küme, kenarı $d$ olan bir karenin içindedir, bu yüzden alanı en çok $d^2$'dir. Karenin çapı budur ve kareler düzlemi döşer. Bu yüzden hiçbir çarpan ortaya çıkmaz.
2. Sol taraf, $s = 2$ için $\pi^{s/2} / \Gamma(\frac s2 + 1) / 2^s$'dir ve $\Gamma(2) = 1$ olur.
:::

::: solution exr:hcov-many-balls
$\kappa$ sayısı sonludur, çünkü $P$'nin noktaları çevresinde yarıçapı $\frac12$ olan yuvarlar ayrıktır ve sınırlı bir kümenin içindedir.

1. $A = P$ alın ve $\mathcal{F}$, merkezleri $P$'de olan kapalı birim yuvarlardan oluşsun. $p$ noktası kendi yuvarından başka hiçbir yuvarın içinde değildir, çünkü uzaklıklar $1$'den büyüktür. Bu yüzden $A$'yı örtmek için $\kappa$ yuvarın hepsi gerekir. Hepsi $0$'ı içerir, bu yüzden ayrık yuvarlardan oluşan bir ailenin en çok bir üyesi vardır. Bu, $N(n) \ge \kappa$ verir.
2. $|y| = 1$ olsun. Bütün $p \in P$ için $|y - p| > 1$ olsaydı, $P \cup \{ y \}$ aynı türden daha büyük bir küme olurdu. Bu yüzden $|y - p| \le 1$ olan bir $p \in P$ vardır. $\gamma$, $y$ ile $p$ arasındaki açıysa $1 \ge |y - p|^2 = 2 - 2 \cos \gamma$ olur. Bu yüzden $\cos \gamma \ge \frac12$ ve $\gamma \le 60$ derece olur.
3. $x$ koniye ait olsun, yani $x \cdot p \ge \frac12 |x|$ olsun ve $|x| = t \le 1$ olsun. O zaman şu geçerlidir:
$$ \big| x - \tfrac12 p \big|^2 = t^2 - x \cdot p + \tfrac14 \le t^2 - \tfrac t2 + \tfrac14 \le \tfrac34 . $$
Son adım geçerlidir, çünkü dışbükey $t^2 - \frac t2$ fonksiyonu en çok, $[0, 1]$'in uçlarındaki $0$ ve $\frac12$ değerlerinin büyüğü kadardır. Bu yüzden birim yuvarın bu parçası, merkezi $\frac12 p$ ve yarıçapı $\frac{\sqrt3}{2}$ olan yuvarın içindedir. Madde 2 gereğince $\kappa$ koni bütün uzayı örter. Bu yüzden yarıçapı $\frac{\sqrt3}{2}$ olan $\kappa$ yuvar birim yuvarı örter. Hacimler $\kappa \, (\frac{\sqrt3}{2})^n \ge 1$ verir ve böylece $N(n) \ge \kappa \ge (\frac{2}{\sqrt3})^n$ olur.
:::
