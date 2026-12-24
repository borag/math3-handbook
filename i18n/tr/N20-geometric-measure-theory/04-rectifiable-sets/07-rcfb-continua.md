---
title: Sonlu uzunluklu bağlantılı kümeler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/07-rcfb-continua.md
source_hash: "da480a94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boyut $1$ iken bağlantılılık güçlü bir koşuldur. Burada boş olmayan kompakt bağlantılı bir kümeye *kontinuum* denir. Sonlu uzunluklu bir kontinuumun pozitif uzunluklu tamamen doğrultulamaz bir parçası yoktur, hatta böyle bir kontinuum tek bir Lipschitz eğrisidir. Sonra bunu uzunluğu en küçük yapmak için kullanırız.

::: lemma lem:rcfb-growth (Bağlantılı kümelerin her yuvarda uzunluğu vardır)
$E \subset \mathbb{R}^n$ bağlantılı olsun, $x \in E$ ve $r > 0$ olsun ve $E \not\subset B(x, r)$ olduğunu varsayalım. O hâlde $\mathcal{H}^1(E \cap \overline{B}(x, r)) \ge r$ olur. $E$ ayrıca kompakt ise $\mathcal{H}^1(E) \ge \operatorname{diam} E$ olur.
:::

::: proof
$u(y) = |y - x|$ fonksiyonunun Lipschitz sabiti $1$'dir. $u(E)$ kümesi @cor:mcon-ivt gereğince bir aralıktır ve $0$'ı ve $\ge r$ olan bir sayıyı içerir. Öyleyse $[0, r] \subset u(E \cap \overline{B}(x, r))$ olur ve @prop:haus-lipschitz sınırı verir. Son iddia için $|x - y| = \operatorname{diam} E$ olacak şekilde $x, y \in E$ seçin ve $r = |x - y|$ alın.
:::

## Bütün noktalardan geçen bir eğri

::: lemma lem:rcfb-first-path (Bir ilk eğri)
$E$, $0 < L = \mathcal{H}^1(E) < \infty$ koşulunu sağlayan bir kontinuum olsun. O hâlde $[0, 1]$ aralığından $E$ üzerine örten ve Lipschitz sabiti $8L$ olan bir $\gamma$ dönüşümü vardır.
:::

::: proof
@lem:rcfb-growth gereğince $\operatorname{diam} E \le L < \infty$ olur ve $E$'nin birden fazla noktası vardır. $0 < \varepsilon < \operatorname{diam} E$ olsun. Karşılıklı uzaklıkları en az $\varepsilon$ olan $x_1, \dots, x_N \in E$ noktalarını, olabildiğince çok sayıda, seçin. O zaman $E$'nin her noktasının en az bir $x_i$'ye uzaklığı $\varepsilon$'dan küçüktür. $r < \frac\varepsilon2$ olan hiçbir $B(x_i, r)$ yuvarı $E$'yi içermez. @lem:rcfb-growth gereğince, $r \to \frac\varepsilon2$ için, ayrık $B(x_i, \frac\varepsilon2)$ yuvarlarının her biri $E$'nin $\ge \frac\varepsilon2$ uzunluğunu içerir. Öyleyse $N \le \frac{2L}{\varepsilon}$ olur.

$|x_i - x_j| < 2\varepsilon$ ise $x_i$ ile $x_j$'yi bir ayrıtla birleştirin. Bu çizge bağlantılıdır. Aksi hâlde indisleri, aralarında ayrıt olmayan boş olmayan iki sınıfa ayırın. $E \cap B(x_i, \varepsilon)$ kümelerinin bir sınıf üzerindeki birleşimi ile öbür sınıf üzerindeki aynı birleşim $E$'de açıktır, ayrıktır ve $E$'yi örter. Bu olanaksızdır.

Bir kapsayan ağaç alın. Ağaç boyunca giden kapalı bir yürüyüş $N - 1$ ayrıtın her birini iki kez kullanır (@fig:rcfb-continua). Uzunluğu $2(N - 1) \cdot 2\varepsilon < 8L$ değerinden küçüktür. $\gamma_\varepsilon \colon [0, 1] \to \mathbb{R}^n$ bu yürüyüşün sabit hızlı hâli olsun. Arzelà ve Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince $\varepsilon \to 0$ olan $\gamma_\varepsilon$'lardan oluşan bir dizi, sabiti $8L$ olan bir $\gamma$ dönüşümüne düzgün yakınsar. $\gamma_\varepsilon([0, 1])$ kümesinin noktalarının $E$'ye uzaklığı en çok $\varepsilon$'dur, bu yüzden $\gamma([0, 1]) \subset E$ olur. $E$'nin her noktasının $\gamma_\varepsilon([0, 1])$ kümesine uzaklığı $\varepsilon$'dan küçüktür. Öyleyse bu nokta kompakt $\gamma([0, 1])$ kümesinde bulunur.
:::

::: figure fig:rcfb-continua {fig=n20-rcfb-continua width=0.6}
Bir ağaç ve her ayrıt boyunca, her yanında bir kez olmak üzere, iki kez giden kapalı bir yol. Yol, ağacın iki kopyası kadar uzundur. En son eklenen yay kesikli çizilmiştir. Bir ucu eski kısımda bulunur ve yol bu yay boyunca bir sapma yapar.
:::

::: lemma lem:rcfb-arcs (En kısa yaylar)
$E$, $\mathcal{H}^1(E) < \infty$ koşulunu sağlayan bir kontinuum olsun ve $x \ne y$, $E$'nin noktaları olsun. $\gamma(0) = x$ ve $\gamma(1) = y$ koşullarını sağlayan $\gamma \colon [0, 1] \to E$ Lipschitz dönüşümleri arasında Lipschitz sabiti en küçük olan bir dönüşüm vardır; bu sabit $\ell$ olsun. Bu dönüşüm birebirdir ve her $I \subset [0, 1]$ aralığı için $\mathcal{H}^1(\gamma(I)) = \ell |I|$ olur.
:::

::: proof
@lem:rcfb-first-path gereğince böyle bir dönüşüm vardır: oradaki eğrinin bir parçasını alın. @thm:asc-arzela-ascoli gereğince sabitlerin $\ell$ infimumuna bir $\gamma$ dönüşümü ulaşır ve $\ell > 0$ olur. En az bir $s < t$ ikilisi için $\gamma(s) = \gamma(t)$ olduğunu varsayalım. $(s, t)$ aralığını çıkarın ve kalanı $[0, 1]$ aralığına uzatın. Yeni dönüşümün sabiti $\ell (1 - t + s) < \ell$ olur, bu bir çelişkidir. Öyleyse $\gamma$ birebirdir.

$\gamma$ eğrisinin uzunluğu en çok $\ell$'dir. Daha küçük olsaydı, sabit hızlı parametrizasyonunun sabiti daha küçük olurdu. Öyleyse uzunluğu $\ell$'dir. $\gamma$'nın bir $I$ aralığı üzerindeki uzunluğu en çok $\ell |I|$'dir ve uzunluklar toplanır. Öyleyse her $I$ için eşitlik vardır. @prop:arco-surfaces içindeki madde 1 gereğince birebir bir Lipschitz eğrisinin uzunluğu, görüntüsünün $\mathcal{H}^1$ ölçüsüdür.
:::

::: theorem thm:rcfb-continua (Sonlu uzunluklu kontinuumlar)
$E \subset \mathbb{R}^n$, $L = \mathcal{H}^1(E) < \infty$ koşulunu sağlayan boş olmayan kompakt bağlantılı bir küme olsun. O hâlde $[0, 1]$ aralığından $E$ üzerine örten, $\gamma(0) = \gamma(1)$ koşulunu sağlayan ve Lipschitz sabiti en çok $2L$ olan bir $\gamma$ dönüşümü vardır. Özel olarak $E$ $1$-doğrultulabilirdir ve $E$'nin herhangi iki farklı noktası $E$ içinde sonlu uzunluklu birebir bir eğriyle birleştirilir.
:::

::: proof
$L = 0$ ise $\operatorname{diam} E = 0$ olur ve $\gamma$ sabittir. $L > 0$ olsun. $E_1$, $E$ içinde iki farklı nokta arasındaki bir en kısa yayın görüntüsü olsun. Yayları birer birer ekleriz. $E_k \subset E$'nin yayların sonlu bir birleşimi olduğunu ve $E_k \ne E$ olduğunu varsayalım. $y_k$, $E$'nin $E_k$'ye $\delta_k$ uzaklığı en büyük olan bir noktası olsun. $E$ içinde $y_k$'den $E_k$'nin bir noktasına giden bir en kısa yay alın ve onu $E_k$ içindeki ilk $a_k$ noktasında durdurun. $\Gamma_k$, $y_k$'den $a_k$'ye kadar olan parça olsun ve $E_{k+1} = E_k \cup \Gamma_k$ olsun.

$\Gamma_k$ yayı $E_k$ ile yalnızca $a_k$ noktasında kesişir, bu yüzden $\mathcal{H}^1(E_{k+1}) = \mathcal{H}^1(E_k) + \mathcal{H}^1(\Gamma_k)$ olur. Ayrıca $\mathcal{H}^1(\Gamma_k) \ge |y_k - a_k| \ge \delta_k$ olur. Bütün bu uzunlukların toplamı en çok $L$'dir. Öyleyse $\delta_k \to 0$ olur ya da en az bir $k$ için $E_k = E$ olur.

$[0, 1]$ aralığından $E_k$ üzerine örten, sabit hızlı ve uzunluğu $2 \mathcal{H}^1(E_k)$ olan kapalı bir $\gamma_k$ yolu vardır. $E_1$ için yay boyunca gidin ve geri dönün. $\gamma_k$ verilmişse, $a_k$'de olduğu bir anda durun, $\Gamma_k$ boyunca $y_k$'ye gidip geri dönün ve devam edin. Bu, uzunluğa $2 \mathcal{H}^1(\Gamma_k)$ ekler. Sonra parametreyi sabit hız verecek şekilde değiştirin.

Bütün $\gamma_k$'lerin sabitleri en çok $2L$'dir. En az bir $k$ için $E_k = E$ ise ispat biter. Aksi hâlde bir alt dizi, $E$ içinde sabiti en çok $2L$ olan kapalı bir $\gamma$ yoluna düzgün yakınsar. Her $x \in E$ noktasının $\gamma_k([0, 1])$ kümesine uzaklığı en çok $\delta_k$'dir, bu yüzden $x \in \gamma([0, 1])$ olur.
:::

$2$ çarpanı keskindir. Uzunluğu $\frac1k$ olan $k$ doğru parçasından oluşan ve parçaları ortak bir uçta birleşen bir yıldız alın; böylece $L = 1$ olur. $k$ ucun hepsinden geçen bir yol, iki uç arasında en az $\frac2k$ uzunluğuna gerek duyar. Öyleyse yolun uzunluğu ve sabiti en az $2 - \frac2k$'dir.

## Kontinuumların limitleri

Bir limitin uzunluğu, uzunlukların limitinden küçük olabilir: uzunluğu $2$ olan zikzak yollar uzunluğu $1$ olan bir doğru parçasına yakınsar. Kümeler bağlantılı olmadığında daha büyük de olabilir. $\{ \frac1j, \frac2j, \dots, 1 \}$ kümelerinin uzunluğu $0$'dır ve bu kümeler Hausdorff uzaklığında (@def:cmap-hausdorff-distance) $[0, 1]$ aralığına yakınsar. Kontinuumlar için bu ikinci durum olanaksızdır.

::: lemma lem:rcfb-blaschke (Blaschke seçimi)
$X$ kompakt bir metrik uzay olsun. $X$'in boş olmayan kompakt alt kümelerinin her dizisinin, Hausdorff uzaklığında boş olmayan kompakt bir kümeye yakınsayan bir alt dizisi vardır. Dizinin bütün kümeleri bağlantılıysa limit de bağlantılıdır.
:::

::: proof
Boş olmayan kompakt alt kümelerin Hausdorff uzaklığıyla oluşturduğu $\mathcal{K}(X)$ uzayı tamdır (@thm:cmap-hausdorff-complete). Bu uzay tümüyle sınırlıdır: $N$, $X$'in her noktasının $N$'ye uzaklığı en çok $\varepsilon$ olacak şekilde sonlu bir küme olsun. $K \in \mathcal{K}(X)$ için $N$'nin $K$'ye uzaklığı en çok $\varepsilon$ olan bütün noktalarının kümesinin $K$'ye Hausdorff uzaklığı en çok $\varepsilon$'dur. Öyleyse $N$'nin sonlu sayıdaki boş olmayan alt kümeleri yeterlidir. @thm:cpt-sequential-equivalence gereğince $\mathcal{K}(X)$ uzayı kompakttır.

$K_j$'ler bağlantılı olmak üzere $K_j \to K$ olsun ve ayrık, boş olmayan, kompakt $A$ ve $B$ kümeleriyle $K = A \cup B$ olduğunu varsayalım. $3\delta$ bu kümelerin uzaklığı olsun. Büyük $j$ için $K_j$ kümesi, $A$ ve $B$'nin açık $\delta$-komşuluklarının birleşiminde bulunur. Bu komşuluklar ayrıktır ve $K_j$ her ikisiyle de kesişir. Bu olanaksızdır.
:::

::: theorem thm:rcfb-golab (Gołąb teoremi)
$E_j \subset \mathbb{R}^n$, Hausdorff uzaklığında boş olmayan kompakt bir $E$ kümesine yakınsayan boş olmayan kompakt bağlantılı kümeler olsun. O hâlde $E$ bağlantılıdır ve şu sağlanır:
$$ \mathcal{H}^1(E) \le \liminf_{j \to \infty} \mathcal{H}^1(E_j) . $$ {#eq:rcfb-golab}
:::

Üç adımlı bir ispat, **Gołąb teoremi** (Gołąb's theorem) için gereklidir. İlk adım bir $2$ çarpanı kaybeder ve $E$'nin teğet doğruları onu geri kazandırır.

::: proof
Bütün kümeler ortak bir kapalı yuvarda bulunur, bu yüzden $E$ @lem:rcfb-blaschke gereğince bağlantılıdır. $\ell$ alt limit olsun. $\ell < \infty$ ve $\operatorname{diam} E > 0$ olduğunu ve, bir alt dizi için, $\mathcal{H}^1(E_j) \to \ell$ olduğunu varsayabiliriz. $\mu_j = \mathcal{H}^1 \llcorner E_j$ ölçüleri sınırlıdır. @thm:hcov-weak-compactness gereğince bunların bir $\mu$ Radon ölçüsüne zayıf yıldız yakınsadığını varsayabiliriz. @prop:hcov-weak-limits gereğince $\mu(\mathbb{R}^n) \le \ell$ olur ve bütün kapalı yuvarlar için $\mu(\overline{B}(x, r)) \ge \limsup_j \mu_j(\overline{B}(x, r))$ olur.

*Adım 1: $\mathcal{H}^1(E) \le 2\ell$.* $x \in E$ ve $0 < s < r < \frac12 \operatorname{diam} E$ olsun. $x_j \to x$ olacak şekilde $x_j \in E_j$ noktaları vardır. Büyük $j$ için $E_j$'nin çapı $2s$'den büyüktür, bu yüzden $E_j \not\subset B(x_j, s)$ olur ve $\overline{B}(x_j, s) \subset \overline{B}(x, r)$ olur. @lem:rcfb-growth gereğince $\mu_j(\overline{B}(x, r)) \ge s$ olur. Dolayısıyla $\mu(\overline{B}(x, r)) \ge s$ olur ve $s \to r$ için $\mu(\overline{B}(x, r)) \ge r$ elde ederiz. Öyleyse $E$ üzerinde $\Theta^{*1}(\mu, x) \ge \frac12$ olur ve @thm:hcov-density-comparison $\frac12 \mathcal{H}^1(E) \le \mu(E) \le \ell$ sonucunu verir.

*Adım 2: ince şeritler.* Artık $E$ sonlu uzunluklu bir kontinuumdur. @thm:rcfb-continua gereğince $1$-doğrultulabilirdir ve bu yüzden hemen her noktada bir yaklaşık teğet doğrusu vardır. $x$ böyle bir nokta olsun, $T = T_xE$ olsun, $e$ $T$'nin bir birim vektörü olsun ve $0 < \varepsilon < \frac14$ olsun. Bütün küçük $r$ değerleri için şunu iddia ediyoruz:
$$ E \cap \overline{B}(x, 2r) \subset \{ y : |P_{T^\perp}(y - x)| \le \varepsilon r \} . $$ {#eq:rcfb-strip}
$r_i \to 0$ sayılarının ve şeritlerin dışında kalan $y_i \in E \cap \overline{B}(x, 2r_i)$ noktalarının var olduğunu varsayalım. @lem:rcfb-growth gereğince $\overline{B}(y_i, \frac12 \varepsilon r_i)$ yuvarı $E$'nin en az $\frac12 \varepsilon r_i$ uzunluğunu içerir. Bu yuvar, kompakt $K = \{ w : |w| \le 3, \ |P_{T^\perp} w| \ge \frac\varepsilon2 \}$ kümesi için $x + r_i K$ içinde bulunur. Ama $K \cap T$ boştur ve bu yüzden @prop:hcov-weak-limits gereğince $r_i^{-1} \mathcal{H}^1(E \cap (x + r_i K)) \to 0$ olur. Bu bir çelişkidir.

Ayrıca bütün küçük $r$ değerleri ve $|i\varepsilon| \le 1 - \varepsilon$ olan bütün $i$ tam sayıları için $E$ kümesi $B(x + i\varepsilon r e, \varepsilon r)$ açık yuvarıyla kesişir. Çünkü $\mathcal{H}^1 \llcorner \eta_{x,r}(E)$ ölçüleri $\mathcal{H}^1 \llcorner T$ ölçüsüne yakınsar ve $T$'nin her $B(i\varepsilon e, \varepsilon)$ yuvarında pozitif uzunluğu vardır.

*Adım 3: $E_j$ kümeleri yuvarı boydan boya geçer.* Böyle bir $r < \frac14 \operatorname{diam} E$ sayısını sabit tutalım. Büyük $j$ için şunlar sağlanır. $E_j$ kümesi $\overline{B}(x, r)$ tarafından içerilmez. Sonlu sayıdaki $B(x + i\varepsilon r e, \varepsilon r)$ yuvarlarının her biriyle kesişir. Ve her $y \in E_j \cap \overline{B}(x, r)$ için $|P_{T^\perp}(y - x)| \le 2\varepsilon r$ olur, çünkü $E$'nin bir noktası $y$'ye en çok $\varepsilon r$ uzaklıkta bulunur.

$p(y) = (y - x) \cdot e$ olsun, $A = p(E_j \cap \overline{B}(x, r))$ olsun, ki bu kompakt bir kümedir, ve $\rho = \sqrt{1 - 4\varepsilon^2} \, r$ olsun. $(-\rho, \rho) \setminus A$ kümesinin boş ya da bir aralık olduğunu iddia ediyoruz. $a \in A$ ve $s, t \in (-\rho, \rho) \setminus A$ olmak üzere $s < a < t$ olduğunu varsayalım. Şu kümeyi ele alalım:
$$ S = \{ y \in E_j \cap \overline{B}(x, r) : s \le p(y) \le t \} = \{ y \in E_j \cap \overline{B}(x, r) : s < p(y) < t \} . $$
Bu küme kompakttır ve boş değildir. Her $y \in S$ için $|y - x|^2 < \rho^2 + 4\varepsilon^2 r^2 = r^2$ sağlanır. Öyleyse $S = \{ y \in E_j \cap B(x, r) : s < p(y) < t \}$ kümesi $E_j$'de açıktır da. $E_j$ bağlantılı olduğundan $S = E_j$ olur. Ama $E_j \not\subset \overline{B}(x, r)$ olduğundan bu bir çelişkidir.

Eksik kalan aralığın uzunluğu en çok $3\varepsilon r$'dir. Daha uzun bir $(a, b) \subset (-r, r)$ aralığı için $(a + \varepsilon r, b - \varepsilon r)$ aralığı $\varepsilon r$'den uzundur ve $|i\varepsilon| \le 1 - \varepsilon$ olan bir $i\varepsilon r$ sayısını içerir. $E_j$ kümesinin $B(x + i\varepsilon r e, \varepsilon r) \subset B(x, r)$ içinde bir noktası vardır ve bu noktanın $p$ altındaki görüntüsü $(a, b)$ aralığında bulunur.

$p$ dönüşümünün Lipschitz sabiti $1$'dir. Öyleyse büyük $j$ için $\mu_j(\overline{B}(x, r)) \ge |A| \ge 2\rho - 3\varepsilon r$ olur ve şu sağlanır:
$$ \frac{\mu(\overline{B}(x, r))}{2r} \ge \sqrt{1 - 4\varepsilon^2} - \tfrac32 \varepsilon \qquad \text{bütün küçük değerler için: } r . $$
$\varepsilon \to 0$ için hemen her $x \in E$ noktasında $\Theta_*^1(\mu, x) \ge 1$ elde ederiz. @thm:hcov-density-comparison gereğince $\mathcal{H}^1(E) \le \mu(E) \le \ell$ olur.
:::

::: corollary cor:rcfb-steiner (En kısa ağlar)
$p_1, \dots, p_k$, $\mathbb{R}^n$'nin noktaları olsun. Bu noktaları içeren bütün kompakt bağlantılı kümeler arasında $\mathcal{H}^1$ uzunluğu en küçük olan bir küme vardır.
:::

::: proof
$p_1$'den öbür noktalara giden doğru parçaları sonlu uzunluklu böyle bir küme oluşturur, bu yüzden uzunlukların $\ell$ infimumu sonludur. $\mathcal{H}^1(E_j) \to \ell$ ve $\mathcal{H}^1(E_j) \le \ell + 1$ olan $E_j$ kümelerini alın. @lem:rcfb-growth gereğince bütün $E_j$'ler $\overline{B}(p_1, \ell + 1)$ içinde bulunur. @lem:rcfb-blaschke gereğince bir alt dizi kompakt bağlantılı bir $E$ kümesine yakınsar. Bu küme $p_i$ noktalarını içerir ve @thm:rcfb-golab gereğince $\mathcal{H}^1(E) \le \ell$ olur. Öyleyse $E$ söz konusu kümelerden biridir ve uzunluğu en küçük olandır.
:::

::: example ex:rcfb-square-net (Bir karenin köşeleri)
Birim karenin üç kenarı, uzunluğu $3$ olan bir ağ oluşturur. İki köşegenin uzunluğu birlikte $2\sqrt2 = 2.828\ldots$ olur. Daha kısa bir ağın $\big( \frac{1}{2\sqrt3}, \frac12 \big)$ ve $\big( 1 - \frac{1}{2\sqrt3}, \frac12 \big)$ noktalarında iki kavşağı vardır. Her köşenin yakın olan kavşağa uzaklığı $\sqrt{\frac{1}{12} + \frac14} = \frac{1}{\sqrt3}$'tür. Kavşakların arasındaki uzaklık $1 - \frac{1}{\sqrt3}$'tür. Öyleyse uzunluk şudur:
$$ \frac{4}{\sqrt3} + 1 - \frac{1}{\sqrt3} = 1 + \sqrt3 = 2.732\ldots $$
Her kavşakta üç doğru parçası $120$ derecelik açılarla buluşur. Yukarıdaki sonuç, en kısa bir ağın var olduğunu söyler. Bu ağın en kısa ağ olduğunu söylemez ve bunu burada ispatlamıyoruz.
:::

::: check chk:rcfb-continua
1. Sonsuz uzunluklu hangi kontinuum, hiçbir sürekli dönüşüm altında $[0, 1]$ aralığının görüntüsü değildir?
2. @thm:rcfb-golab için verilen ispat, $E_j$'lerin bağlantılı olduğunu nerede kullanır?
3. $E_j$'lerin her birinin en çok iki bağlantılı parçası olsun. @eq:rcfb-golab yine de sağlanır mı?
:::
