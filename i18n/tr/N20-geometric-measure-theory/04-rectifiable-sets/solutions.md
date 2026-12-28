---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/solutions.md
source_hash: "d314070b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcfb-opening
1. Kenarı $4^{-k}$ olan $4^k$ kare vardır. Kenarların toplamı her $k$ için $1$'dir.
2. $h$ dönüşümü uzaklıkları $\sqrt5$ çarpanıyla uzatabilir. Bu yüzden yalnızca $\sqrt5 \, \mathcal{H}^1(F) \ge 3$ elde ederiz.
3. $x$ ekseni işe yarar. İzdüşüm $C$'dir ve her $k$ için uzunluğu $4^{-k}$ olan $2^k$ aralık onu örter. $y$ ekseni de işe yarar, @sec:rcfb-unrectifiable kısmında gördüğümüz gibi köşegen de işe yarar.
:::

::: answer chk:rcfb-definition
1. $\mathbb{Q}^2$ kümesi sayılabilirdir, dolayısıyla $\mathcal{H}^1(\mathbb{Q}^2) = 0$ olur ve küme $1$-doğrultulabilirdir. Düzlem ise değildir. Düzlemin $\mathcal{H}^1$ ölçüsü σ-sonlu değildir, çünkü $\mathcal{H}^1(A) < \infty$ olan bir kümenin alanı $0$'dır.
2. Hepsi. $f_1$ olarak $\mathbb{R}^n$'nin özdeşlik dönüşümünü alın.
3. @thm:lipf-lusin kullanılır ve $f$'nin $Z$ sıfır kümesini bir sıfır kümesine götürdüğü kullanılır. Sürekli bir dönüşüm bir sıfır kümesini bir karenin üzerine örten biçimde götürebilir.
:::

::: answer chk:rcfb-tangent
1. $0$'dan geçen ve $E$'nin yönünde olan doğru. Bir noktanın uzunluğu $0$'dır ve $x$ noktasının $E$'de olması gerekmez.
2. $\varphi$'nin, $0$'dan çıkan ve doğru parçasının yönünde olan ışın üzerindeki integrali. Bu yüzden bir uç noktada yaklaşık teğet doğru yoktur. Oradaki yoğunluk $\frac12$'dir.
3. $1$ fonksiyonunun desteği kompakt değildir. $T$ üzerindeki integral sonsuz olurdu, sol taraf ise $r^{-m} \mathcal{H}^m(E)$ olurdu ve bu, $x$'in yakınındaki noktalara bakmaz.
:::

::: answer chk:rcfb-area
1. Teğetsel türev $(\cos \alpha, \sin \alpha)$ birim vektörünü $\cos \alpha$'ya götürür. Bu yüzden $J^E f = |\cos \alpha|$ olur.
2. $x_3 = \pm 1$ olan iki kutupta. Orada teğet düzlem $e_3$'e ortogonaldir.
3. Koalan formülü için $E$'nin dilimlerini $\mathbb{R}^m$'deki dilimlerle karşılaştırırız ve $g_i$ dönüşümü bir dilimin $\mathcal{H}^{m-k}$ ölçüsünü bir çarpanla değiştirir. Bu çarpan yalnızca küçük $\varepsilon$ için $1$'e yakındır. Alan formülü ise herhangi bir $\varepsilon$ ile $g$ ve $f \circ g$ için kesin bir özdeşliktir.
:::

::: answer chk:rcfb-cones
1. $m = n$ için $T = \mathbb{R}^n$ ve $T^\perp = \{0\}$ olur, dolayısıyla $X(x, T, a) = \mathbb{R}^n$. Lemma, $E$'nin $\mathbb{R}^n$'den $\{0\}$'a giden fonksiyonun grafiğinde bulunduğunu söyler ve bu grafik $\mathbb{R}^n$'dir.
2. Bir grafik üzerinde. $x, y \in E$ için koşul $|P_{T^\perp}(y - x)| \le |P_T(y - x)|$ olduğunu söyler. Bu yüzden $E$, $P_T(E)$ üzerinde Lipschitz sabiti $1$ olan bir fonksiyonun grafiğidir ve bu fonksiyon $T$'ye genişler.
3. $\mu(\overline{B}(y_i, \frac{\rho_i}{4})) \ge \frac1j (\frac{\rho_i}{4})^m$ sınırı bütün $i$ için aynı $j$'yi gerektirir. $y_i \in E'$ için $j$ sayısı $i$ ile birlikte büyüyebilirdi.
:::

::: answer chk:rcfb-unrectifiable
1. Sıfır kümeleri farkıyla, $R$ doğru parçasıdır ve $U$, doğru parçasının noktaları çıkarılmış $F$'dir. $F$ kümesi doğru parçasıyla $C \times \{0\}$'da kesişir ve bu bir sıfır kümesidir.
2. Evet. $U' \subset U$ ise $\mathcal{H}^m(U' \cap f(\mathbb{R}^m)) \le \mathcal{H}^m(U \cap f(\mathbb{R}^m)) = 0$ olur.
3. Teorem hemen her $\theta$ hakkındadır. İstisnai yönler bir sıfır kümesi oluşturur ve $\arctan 2$ bunlardan biridir.
:::

::: answer chk:rcfb-continua
1. Bir örnek, $\sin \frac1x$ fonksiyonunun $(0, 1]$ üzerindeki grafiğinin $E$ kapanışıdır. Bu küme kompakt ve bağlantılıdır. $[0, 1]$'in sürekli bir dönüşüm altındaki görüntüsünde herhangi iki nokta, görüntünün içindeki bir yolla birleştirilir; oysa $E$ içindeki hiçbir yol $(0, 0)$ ve $(1, \sin 1)$ noktalarını birleştirmez. @thm:rcfb-continua gereğince uzunluğu sonsuzdur.
2. @lem:rcfb-growth içinde, küçük yuvarlardaki uzunluğun alt sınırı için. Sonra Adım 3'te; orada iki eksik nokta arasındaki bir boşluk $E_j$'yi bölerdi. Ayrıca @lem:rcfb-blaschke, $E$'nin bağlantılı olduğunu göstermek için buna ihtiyaç duyar.
3. Evet. $\mathcal{H}^1(E_j)$'nin alt limitine yakınsadığı bir alt dizi alın. Alt dizinin sonsuz sayıda $j$'si için $E_j$ bağlantılıysa, teoremi bu $j$'ler için kullanın. Aksi hâlde alt dizinin bütün büyük $j$'leri için $E_j$'nin $A_j$ ve $B_j$ diye iki parçası vardır. @lem:rcfb-blaschke gereğince, bu alt dizinin bir alt dizisi için $A_j \to A$ ve $B_j \to B$ olur; burada $E = A \cup B$'dir. O zaman $\mathcal{H}^1(E) \le \mathcal{H}^1(A) + \mathcal{H}^1(B) \le \liminf_j (\mathcal{H}^1(A_j) + \mathcal{H}^1(B_j))$ olur.
:::

::: answer chk:rcfb-beta
1. Bir doğrunun alt kümeleri için. $E$ bir doğrunun içinde değilse, $E$ aynı doğru üzerinde olmayan üç nokta içerir. $Q = [0, 2^k)^n$ olsun. O zaman $3Q$, $[-2^k, 2^k)^n$ küpünü içerir. Büyük $k$ için üç nokta bu küpün içindedir ve $\beta_E(Q) > 0$ olur.
2. Küçük küpler için $3Q$, $E$'nin en çok bir noktasını içerir, dolayısıyla $\beta_E(Q) = 0$ olur. Büyük küpler için metindeki sınır vardır ve bu sınırın bütün düzeyler üzerindeki toplamı sonludur. Bunların arasında $E \cap 3Q \ne \emptyset$ olan sonlu sayıda küp vardır.
3. Evet. Küme iki doğru parçasının birleşimi üzerinde bulunur ve bu birleşim sonlu uzunluklu bir kontinuumdur.
:::

::: answer chk:rcfb-computing
1. $Q'$ karesinin bir $y$ noktası, ancak ve ancak $Q$, $Q'$ ya da onun sekiz komşusundan biri ise $3Q$'dadır.
2. $p_\theta(F_k)$ kümeleri kompakttır ve azalır. Kesişimleri $p_\theta(F)$'dir: $t$ bunların hepsindeyse, $\{ x \in F_k : p_\theta(x) = t \}$ kompakt kümeleri boş değildir ve azalır, dolayısıyla ortak bir noktaları vardır. Kesişimin uzunluğu, uzunlukların limitidir.
3. Son cümle. Dört noktanın hepsi bir doğru üzerindedir, bu yüzden örtünün yalnızca iki köşesi vardır.
:::

## Alıştırmalar

::: solution exr:rcfb-union
$E = \bigcup_j E_j$ olsun ve $f_{j,i}$ dönüşümleri $E_j$'yi bir $Z_j$ sıfır kümesi farkıyla örtsün. Bütün $f_{j,i}$ birlikte sayılabilir sayıda dönüşümdür ve $E$'yi $\bigcup_j Z_j$ sıfır kümesi farkıyla örter. $E$ kümesi, ölçülebilir kümelerin sayılabilir birleşimi olarak ölçülebilirdir. Ölçülebilir bir $E' \subset E$ alt kümesi için $E$'nin dönüşümleri de işe yarar, çünkü $E' \setminus \bigcup_i f_i(\mathbb{R}^m) \subset E \setminus \bigcup_i f_i(\mathbb{R}^m)$ olur.
:::

::: solution exr:rcfb-koch-length
Uzunluk $4^k \cdot 3^{-k} = (\frac43)^k$'dir. $k > \frac{\log 100}{\log (4/3)} = 16.007\ldots$ olması gerekir. Bu yüzden $k = 17$'dir. Gerçekten de $(\frac43)^{16} = 99.77$ ve $(\frac43)^{17} = 133.03$ olur.
:::

::: solution exr:rcfb-circle-tangent
$x = (\cos \alpha, \sin \alpha)$ olsun. $x$'in yakınında çember, $T = \{ v : v \cdot x = 0 \}$ doğrusu üzerinde bir $C^1$ fonksiyonun grafiğidir ve $x$'in altındaki noktada türev $0$'dır. Çemberin öbür yarısının $x$'e uzaklığı pozitiftir, bu yüzden limitte önemi yoktur. @thm:rcfb-tangent ispatındaki Adım 1 gereğince yaklaşık teğet doğru her $x \in E$ noktasında vardır. Bu doğru $T_xE = T$'dir, yani $x$'e ortogonal vektörlerin kümesidir.

$x \notin E$ ise bir $B(x, \delta)$ yuvarı $E$ ile kesişmez. $B(0, R)$ dışında $\varphi = 0$ ise, @eq:rcfb-tangent içindeki integral $Rr < \delta$ için $0$'dır. Limit $0$'dır ve bu, her $\varphi$ için bir doğru üzerindeki integral değildir. Bu yüzden yaklaşık teğet doğru yoktur.
:::

::: solution exr:rcfb-countable
$\mathcal{H}^1(D) = 0$ olur. Bu yüzden $D$ ölçülebilirdir ve herhangi bir $f_1$ dönüşümüyle $1$-doğrultulabilirdir. Ayrıca her $f$ için $\mathcal{H}^1(D \cap f(\mathbb{R})) = 0$ olur, dolayısıyla $D$ tamamen $1$-doğrultulamazdır. Her $x \in \mathbb{R}^n$ noktasında @eq:rcfb-tangent içindeki integral bütün $r$ ve $\varphi$ için $0$'dır. $\varphi$'nin $0$'dan geçen bir $T$ doğrusu üzerindeki integrali, $\varphi \ge 0$ ve $\varphi(0) > 0$ ise pozitiftir. Bu yüzden $D$'nin hiçbir noktada yaklaşık teğet doğrusu yoktur.
:::

::: solution exr:rcfb-product
*Sıfır kümeleri.* $\mathcal{H}^m(Z) = 0$ ve $\varepsilon > 0$, $\delta \in (0, 1)$ olsun. $Z$'yi örten $Z_j$ kümeleri ve $d_j \in (0, \delta)$ sayıları vardır, öyle ki $\operatorname{diam} Z_j \le d_j$ ve $\sum_j d_j^m < \varepsilon$ olur. (Çapları yeterince küçük olan bir örtü alın ve her çapa küçük bir sayı ekleyin.) $[0, 1]$'i, uzunluğu en çok $d_j$ olan en çok $\frac{1}{d_j} + 1 \le \frac{2}{d_j}$ tane $I$ aralığına bölün. $Z_j \times I$ kümeleri $Z \times [0, 1]$'i örter ve çapları en çok $\sqrt2 \, d_j$'dir. Kuvvetlerin toplamı en çok şudur:
$$ \sum_j \frac{2}{d_j} (\sqrt2 \, d_j)^{m+1} = 2^{(m+3)/2} \sum_j d_j^m < 2^{(m+3)/2} \varepsilon . $$
Burada $\delta$ ve $\varepsilon$ keyfîdir. Bu yüzden $\mathcal{H}^{m+1}(Z \times [0, 1]) = 0$ olur.

*$E \times [0, 1]$ kümesi.* @lem:rcfb-pieces gereğince, kompakt $K_i$ kümeleri ve bir $Z$ sıfır kümesiyle $E = Z \cup \bigcup_i K_i$ olur. Bu yüzden $E \times [0, 1]$, $K_i \times [0, 1]$ kompakt kümeleri ile bir sıfır kümesinin birleşimidir ve ölçülebilirdir. $f_i$ Lipschitz dönüşümleri $E$'yi bir $Z'$ sıfır kümesi farkıyla örtüyorsa, $\mathbb{R}^{m+1}$'den $\mathbb{R}^{n+1}$'e giden $(u, t) \mapsto (f_i(u), t)$ dönüşümleri Lipschitz'dir. Bunlar $E \times [0, 1]$'i, $Z' \times [0, 1]$'in bir alt kümesi farkıyla örter ve $Z' \times [0, 1]$ bir sıfır kümesidir.
:::

::: solution exr:rcfb-image
@lem:rcfb-pieces içindeki gibi $E = Z \cup \bigcup_i K_i$ olsun. O zaman $f(E) = f(Z) \cup \bigcup_i f(K_i)$ olur. $f(K_i)$ kümeleri kompakttır ve $\mathcal{H}^m(f(Z)) \le \operatorname{Lip}(f)^m \mathcal{H}^m(Z) = 0$ olur. Bu yüzden $f(E)$ ölçülebilirdir. $f_i$ dönüşümleri $E$'yi bir $Z'$ sıfır kümesi farkıyla örtüyorsa, $f \circ f_i$ Lipschitz dönüşümleri $f(E)$'yi, $f(Z')$ sıfır kümesinin bir alt kümesi farkıyla örter.

Sorunun cevabı hayırdır. @thm:rcfb-four-corner gereğince $F$ tamamen $1$-doğrultulamazdır. $(x, y) \mapsto (x + 2y, 0)$ Lipschitz dönüşümü onu $[0, 3] \times \{0\}$ doğru parçasının üzerine örten biçimde götürür. Bu doğru parçası $1$-doğrultulabilirdir ve uzunluğu $3$'tür.
:::

::: solution exr:rcfb-infinite
$E$ kümesi, $q \in \mathbb{Q}$ olmak üzere $\mathbb{R} \times \{q\}$ doğrularının birleşimidir. Her biri, $\mathbb{R}$'nin $t \mapsto (t, q)$ Lipschitz dönüşümü altındaki görüntüsüdür. Bu yüzden $E$ $1$-doğrultulabilirdir.

$x = (x_1, x_2)$ ve $r > 0$ olsun. $|q - x_2| < \frac r2$ olan sonsuz sayıdaki rasyonel $q$'nun her biri için $\mathbb{R} \times \{q\}$ doğrusu, $B(x, r)$ ile uzunluğu $2\sqrt{r^2 - (q - x_2)^2} > \sqrt3 \, r$ olan bir doğru parçasında kesişir. Bu yüzden $\mathcal{H}^1(E \cap B(x, r)) = \infty$ olur. $\varphi \in C_c(\mathbb{R}^2)$ fonksiyonu $\varphi \ge 0$ ve $B(0, 1)$ üzerinde $\varphi = 1$ koşullarını sağlasın. $\varphi(\frac{y - x}{r})$'nin $E$ üzerindeki integrali en az $\mathcal{H}^1(E \cap B(x, r)) = \infty$ olur.
:::

::: solution exr:rcfb-bv
$v$ fonksiyonu artandır, bu yüzden $s$ kesin artandır. $S = s([a, b])$ olsun. Bu küme, uzunluğu $b - a + V$ olan $[s(a), s(b)] = [a, b + V]$ aralığının bir alt kümesidir. $x < x'$ için değişimler toplanır (@prop:bv-additive), dolayısıyla $|u(x') - u(x)| \le v(x') - v(x)$ olur ve şu elde edilir:
$$ |(x', u(x')) - (x, u(x))| \le (x' - x) + |u(x') - u(x)| \le s(x') - s(x) . $$
Bu yüzden $\gamma(s(x)) = (x, u(x))$ ile verilen $\gamma \colon S \to \mathbb{R}^2$ dönüşümünün Lipschitz sabiti $1$'dir ve $\gamma(S) = G$ olur. @thm:lipf-kirszbraun gereğince bu dönüşüm $\mathbb{R}$ üzerinde bir Lipschitz dönüşümüne genişler.

$u$ fonksiyonu, artan iki fonksiyonun, $v$ ile $v - u$'nun farkıdır. Bu yüzden bir Borel fonksiyonudur ve $G$ grafiği bir Borel kümesidir. Dolayısıyla $G$ $1$-doğrultulabilirdir. @prop:haus-lipschitz gereğince $\mathcal{H}^1(G) \le \mathcal{H}^1(S) \le b - a + V$ olur.
:::

::: solution exr:rcfb-touching
$T$, $x$ ekseni olsun. İki parabolün her biri, $T$ üzerinde $0$'daki türevi $0$ olan bir $C^1$ fonksiyonun grafiğidir. Yalnızca $0$ noktasında kesişirler. $0$'ın yakınında her birine uygulanan @eq:rcfb-smooth-blow-up gereğince limit $2 \int_T \varphi \, d\mathcal{H}^1$'dir. $\varphi(0) > 0$ olan ve yalnızca $|x|$'e bağlı olan bir $\varphi \ge 0$ alın. O zaman $0$'dan geçen bütün doğrular aynı pozitif sayıyı verir ve limit bu sayının iki katıdır. Bu yüzden $E$'nin $0$'da yaklaşık teğet doğrusu yoktur. Oradaki yoğunluk $2$'dir.

$E$'nin diğer her noktasında teğet doğru vardır. Sonuç gereğince iki parabolün teğet doğruları hemen her ortak noktada aynıdır. Tek ortak nokta $0$'dır, yani bir sıfır kümesidir; bu yüzden sonuç burada hiçbir şey söylemez. Teğet doğrular yine de aynıdır.
:::

::: solution exr:rcfb-diagonal
$C$ kümesi $\frac14 C$ ile $\frac14 C + \frac34$'ün birleşimidir. İki benzerliğin oranı $\frac14$'tür ve bunlar $(0, 1)$ açık aralığını ayrık $(0, \frac14)$ ve $(\frac34, 1)$ alt aralıklarına götürür. @thm:haus-self-similar gereğince $C$'nin $s$ boyutu $2 \cdot 4^{-s} = 1$ eşitliğini sağlar, dolayısıyla $s = \frac12$ olur.

Bir $(t, t)$ noktası ancak ve ancak $t \in C$ ise $F = C \times C$'dedir. Bu yüzden birinci köşegen $F$ ile, $C$'nin $t \mapsto (t, t)$ dönüşümü altındaki görüntüsünde kesişir ve bu dönüşüm uzaklıkları $\sqrt2$ ile çarpar. Bu görüntünün boyutu $\frac12$'dir.

$C$ kümesi $1 - C = C$ eşitliğini sağlar: $\sum_j 3 \cdot 4^{-j} = 1$ olduğundan $1 - \sum_j a_j 4^{-j}$ sayısı $\sum_j (3 - a_j) 4^{-j}$'dir ve basamakları yine $\{0, 3\}$'tedir. Bu yüzden bir $(t, 1 - t)$ noktası ancak ve ancak $t \in C$ ise $F$'dedir ve ikinci köşegen aynı biçimde $\frac12$ boyutunu verir.
:::

::: solution exr:rcfb-arctan2
1. $F \subset F_k \subset [0, 1]^2$ olur. Bu yüzden @eq:rcfb-onto gereğince $[0, 3] = h(F) \subset h(F_k) \subset h([0, 1]^2) = [0, 3]$ olur.
2. Bir $z = (x, y) \in F$ noktasının basamakları $a_j, b_j \in \{0, 3\}$'tür ve bunlar $z$ tarafından belirlenir. Gerçekten de ilk basamak $x \le \frac14$ mü yoksa $x \ge \frac34$ mü olduğunu söyler ve bu böyle devam eder. $3c_j = a_j + 2b_j$ olmak üzere $h(z) = 3 \sum_j c_j 4^{-j}$ olur. $(a_j, b_j) \mapsto c_j$ dönüşümü $\{0, 1, 2, 3\}$ üzerine birebir örtendir. $\frac t3$'ün $4$ tabanında yalnızca bir açılımı varsa, $t$ bütün $c_j$'leri ve dolayısıyla $z$'yi belirler. $[0, 1]$'de iki açılımı olan sayılar, $i$ ve $k$ doğal sayı ve $0 < i < 4^k$ olmak üzere $i 4^{-k}$ sayılarıdır. $N$, $3i4^{-k}$ sayılarının sayılabilir kümesi olsun.
3. Hayır. $A \subset F$ için $\mathcal{H}^1(A) > 0$ olduğunu ve $g(h(z)) = z$ olan bir $g \colon h(A) \to A$ Lipschitz dönüşümünün bulunduğunu varsayalım. @thm:lipf-kirszbraun gereğince bu dönüşüm bir $g \colon \mathbb{R} \to \mathbb{R}^2$ Lipschitz dönüşümüne genişler. O zaman $A \subset F \cap g(\mathbb{R})$ olur. Bu bir sıfır kümesidir, çünkü $F$ tamamen $1$-doğrultulamazdır. Bu bir çelişkidir.
:::

::: solution exr:rcfb-circles
Böyle çemberlerden sayılabilir sayıda vardır. Merkezi $c$ ve yarıçapı $\rho > 0$ olan çember, $\mathbb{R}$'nin $t \mapsto c + \rho (\cos t, \sin t)$ Lipschitz dönüşümü altındaki görüntüsüdür. Bu yüzden $E$ $1$-doğrultulabilirdir.

$B(x, r)$ bir yuvar olsun. $|c - x| < \frac r4$ olan rasyonel bir $c$ merkezi seçin. Sonsuz sayıdaki rasyonel $\rho \in (\frac r4, \frac r2)$'nin her biri için $c$ merkezli ve $\rho$ yarıçaplı çember $B(x, r)$'nin içindedir ve uzunluğu $\frac{\pi r}{2}$'den fazladır. Bu çemberler ayrıktır. Bu yüzden $\mathcal{H}^1(E \cap B(x, r)) = \infty$ olur.

Parabolün $(x - c_1)^2 + (y - c_2)^2 = \rho^2$ çemberi üzerindeki noktaları $(x - c_1)^2 + (x^2 - c_2)^2 = \rho^2$ denklemini sağlar. Bu, $x$ için $4$. dereceden bir polinom denklemidir, dolayısıyla böyle en çok dört nokta vardır. Bu yüzden parabol $E$ ile sayılabilir bir kümede kesişir.
:::

::: solution exr:rcfb-projection-length
Paketin `Length(6, 1, q)` fonksiyonu şu sayıları verir.

| $q$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| uzunluk | $0.2517$ | $1.3416$ | $0.5040$ | $0.2302$ | $0.3884$ | $0.5712$ | $0.6125$ | $0.7442$ |

$q = 8$ için uzunluk, $1$ ile $6$ arasındaki her aşamada $0.7442$'dir. $F$'nin bu yöndeki izdüşümünü bulalım. $e_j, f_j \in \{0, 1\}$ ve $a_j = 3e_j$, $b_j = 3f_j$ olsun. O zaman şu olur:
$$ x + 8y = 3 \sum_{j \ge 1} (e_j + 8 f_j) 4^{-j} = 6 f_1 + 3 \sum_{j \ge 1} (e_j + 2 f_{j+1}) 4^{-j} , $$
çünkü $8 \cdot 4^{-j} = 2 \cdot 4^{-(j-1)}$'dir. $e_j + 2f_{j+1}$ basamakları $\{0, 1, 2, 3\}$'teki bütün değerleri alır ve $f_1$'e bağlı değildir. Bu yüzden $F$'nin görüntüsü $[0, 3] \cup [6, 9]$'dur ve uzunluğu $6$'dır. İzdüşümün uzunluğu $\frac{6}{\sqrt{65}} = 0.7442$'dir. $F \subset F_k$ olduğundan aşamaların uzunluğu en az bu kadardır ve $1$ aşamasının uzunluğu $\frac{24}{4 \sqrt{65}} = \frac{6}{\sqrt{65}}$'tir. Aşamalar azaldığından, $1$'den başlayarak bütün aşamaların uzunluğu budur.
:::

::: solution exr:rcfb-half
$L_j = \mathcal{H}^1(E_j)$ ve $\ell = \liminf_j L_j$ olsun. $\ell < \infty$ olduğunu ve bir alt dizi için $L_j \to \ell$ olduğunu varsayabiliriz. @thm:rcfb-continua gereğince $[0, 1]$'den $E_j$ üzerine, sabitleri $2L_j$ olan örten $\gamma_j$ dönüşümleri vardır. Bütün $E_j$ kümeleri aynı yuvarın içindedir. Arzelà ve Ascoli teoremi gereğince bir alt dizi bir $\gamma$ dönüşümüne düzgün yakınsar ve $\gamma$'nın sabiti $2\ell$'dir.

$\gamma([0, 1]) = E$ olduğunu gösterelim. Bir $\gamma(t)$ noktası $\gamma_j(t) \in E_j$ noktalarının limitidir, dolayısıyla $E$'ye uzaklığı $0$'dır. $x \in E$ olsun. $x_j \to x$ olan $x_j \in E_j$ noktaları vardır ve $x_j = \gamma_j(t_j)$ olur. Bir alt dizi için $t_j \to t$ olur ve o zaman yakınsama düzgün olduğundan $\gamma_j(t_j) \to \gamma(t)$ olur. Bu yüzden $x = \gamma(t)$'dir. @prop:haus-lipschitz gereğince $\mathcal{H}^1(E) \le 2\ell \, \mathcal{H}^1([0, 1]) = 2\ell$ olur.
:::

::: solution exr:rcfb-normal-cone
1. Küme şu olsun:
$$ E = [0, 1] \times \{0\} \; \cup \; \bigcup_{k \ge 1} \Big\{ \Big( \frac{i}{k 2^k}, 2^{-k} \Big) : i = 0, 1, \dots, k 2^k \Big\} . $$
Doğru parçasının dışındaki noktalar sayılabilir sayıdadır, bu yüzden $E$ $1$-doğrultulabilirdir ve $\mathcal{H}^1(E) = 1$ olur. Küme sınırlıdır. Kapalıdır: $E$'de doğru parçasının dışında bulunan farklı noktalardan oluşan bir dizinin her yükseklikte yalnızca sonlu sayıda noktası vardır, dolayısıyla yükseklikleri $0$'a yakınsar ve yığılma noktaları doğru parçasındadır. $0 < t < 1$ olmak üzere $x = (t, 0)$ noktasındaki yaklaşık teğet doğru $T$ ile gösterilen $x$ eksenidir, çünkü eklenen noktalar bir sıfır kümesidir.

Her $k$ için $|\frac{i}{k 2^k} - t| \le \frac{1}{k 2^k}$ olan bir $i$ vardır. Bu $y$ noktası için $|P_T(y - x)| \le \frac1k 2^{-k} = \frac1k |P_{T^\perp}(y - x)|$ ve $|y - x| \le 2 \cdot 2^{-k}$ olur. Büyük $k$ için $\frac1k \le \varepsilon$ ve $|y - x| < r$ olur.

2. $E$, $0 < \mathcal{H}^1(E) < \infty$ olan bir kontinuum olsun. Hemen her $x \in E$ noktasında $T = T_xE$ doğrusu vardır ve @thm:rcfb-golab ispatındaki Adım 2, her $\varepsilon \in (0, \frac14)$ ve bütün $r < r_0(\varepsilon)$ için @eq:rcfb-strip bağıntısını gösterir. $0 < |y - x| < 2r_0$ olan bir $y \in E$ alalım ve $r = \frac12 |y - x|$ olsun. O zaman $|P_{T^\perp}(y - x)| \le \varepsilon r = \frac\varepsilon2 |y - x| < \frac18 |y - x|$ olur. Bu yüzden $|P_T(y - x)| > |P_{T^\perp}(y - x)|$ olur ve özellik $x$'te $\varepsilon = 1$ ve $r = 2r_0$ için sağlanmaz.
:::

::: solution exr:rcfb-density-set
@thm:rcfb-tangent gereğince $\mathcal{H}^1 \llcorner E$'nin yoğunluğu hemen her $x \in E$ noktasında $1$'dir. Bu yüzden $D(E)$ bir sıfır kümesidir.

$t \in [0, 1]$ için $g(t) = d(t, C)$, ayrıca $S = [0, 1] \times \{0\}$ olsun ve $G$, $g$'nin grafiği olsun. $g$ fonksiyonunun Lipschitz sabiti $1$'dir ve $g$ yalnızca $C$'nin noktalarında, bunların da hepsinde $0$'dır. $E = S \cup G$ kümesi kompakttır, $1$-doğrultulabilirdir ve $\mathcal{H}^1(E) \le 1 + \sqrt2$ olur. $G \cap S = C \times \{0\}$ olur ve bu bir sıfır kümesidir.

$0 < c < 1$ olan bir $c \in C$ alalım, $x = (c, 0)$ olsun ve $r$, $(c - r, c + r) \subset [0, 1]$ olacak kadar küçük olsun. $|t - c| \le \frac{r}{\sqrt2}$ için $0 \le g(t) \le |t - c| \le \frac{r}{\sqrt2}$ olur. Bu yüzden $(t, g(t))$ noktası $\overline{B}(x, r)$'dedir. $x$ eksenine izdüşüm uzunlukları artırmaz, bu yüzden $G$'nin bu parçasının uzunluğu en az $\sqrt2 \, r$'dir. Hepsi birlikte şunu verir:
$$ \frac{\mathcal{H}^1(E \cap \overline{B}(x, r))}{2r} \ge \frac{2r + \sqrt2 \, r}{2r} = 1 + \frac{1}{\sqrt2} . $$
Bu yüzden $x$'teki yoğunluk, varsa, $1$ değildir. $C$ kümesi sayılabilir değildir, çünkü $\{0, 3\}$'teki basamaklardan oluşan farklı diziler farklı sayılar verir. Bu yüzden $D(E)$ sayılabilir değildir.
:::

::: solution exr:rcfb-lean
```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

open MeasureTheory MeasureTheory.Measure
open scoped NNReal ENNReal

variable {X Y : Type*} [MetricSpace X] [MetricSpace Y] [MeasurableSpace X] [BorelSpace X]
  [MeasurableSpace Y] [BorelSpace Y]

theorem image_null {K d : ℝ≥0} {f : X → Y} (hf : LipschitzWith K f) (s : Set X)
    (hd : dimH s < d) : μH[(d : ℝ)] (f '' s) = 0 := by
  have h0 : μH[(d : ℝ)] s = 0 := hausdorffMeasure_of_dimH_lt hd
  have h := hf.hausdorffMeasure_image_le d.coe_nonneg s
  rw [h0, mul_zero] at h
  exact le_antisymm h zero_le

theorem dim_image_le {K : ℝ≥0} {f : X → Y} (hf : LipschitzWith K f) (s : Set X) :
    dimH (f '' s) ≤ dimH s := by
  by_contra! h
  obtain ⟨d, h1, h2⟩ := ENNReal.lt_iff_exists_nnreal_btwn.mp h
  have h3 : μH[(d : ℝ)] (f '' s) = ⊤ := hausdorffMeasure_of_lt_dimH h2
  rw [image_null hf s h1] at h3
  exact ENNReal.zero_ne_top h3
```

Birinci teoremde `h0`, `s`'nin `d` boyutundaki ölçüsünün `0` olduğunu söyler. Kütüphanenin `hausdorffMeasure_image_le` teoremi @prop:haus-lipschitz önermesidir: görüntünün ölçüsü en çok `K ^ d` çarpı `s`'nin ölçüsüdür. İkinci teoremde görüntünün boyutunun daha büyük olduğunu varsayarız. O zaman iki boyutun kesin olarak arasında bir `d` sayısı vardır. Görüntünün `d` boyutundaki ölçüsü sonsuzdur, çünkü `d` onun boyutunun altındadır; birinci teorem gereğince ise ölçüsü `0`'dır.

Kütüphanenin ölçüsü, $\omega_s 2^{-s}$ çarpanı olmadan, N6'daki ölçüdür. Bu çarpan bir ölçünün $0$ ya da sonsuz olmasını değiştirmez.
:::

::: solution exr:rcfb-inner
$x$'ten $y$'ye giden bir $\gamma \colon [0, 1] \to E$ Lipschitz dönüşümüne, sabiti $d_E(x, y)$ ise *en kısa* diyelim. @lem:rcfb-arcs gereğince $x \ne y$ için böyle bir dönüşüm vardır.

1. $d_E(x, y)$ sayısı sonludur ve $|x - y| = |\gamma(1) - \gamma(0)| \le d_E(x, y)$ olur. Bu yüzden $d_E(x, y) = 0$ yalnızca $x = y$ için olur. Ters yönde gidilen $t \mapsto \gamma(1 - t)$ eğrisi $d_E(y, x) = d_E(x, y)$ olduğunu gösterir. Üçgen eşitsizliği için, üç farklı nokta alalım ve $\gamma$, $x$'ten $y$'ye en kısa, $\sigma$ da $y$'den $z$'ye en kısa olsun. $a = d_E(x, y)$ ve $b = d_E(y, z)$ olsun. $\frac{a}{a + b}$ sürede $\gamma$ boyunca, sonra $\frac{b}{a + b}$ sürede $\sigma$ boyunca gidin. Her iki parçanın sabiti $a + b$'dir. Bu yüzden $d_E(x, z) \le a + b$ olur. Noktalardan ikisi eşitse, eşitsizlik ilk ifadelerden çıkar.

2. Madde 1 gereğince $d_E(x_j, x) \to 0$ ise $|x_j - x| \to 0$ olur. Karşıtı için, $x_j \to x$ olduğunu ama bir alt dizi için $d_E(x_j, x) \ge \delta > 0$ olduğunu varsayalım. @thm:rcfb-continua gereğince $[0, 1]$'den $E$ üzerine, sabiti $2L$ olan örten bir $\gamma$ dönüşümü vardır. $x_j = \gamma(t_j)$ olsun. Bir başka alt dizi için $t_j \to t$ ve $\gamma(t) = \lim_j x_j = x$ olur. $\gamma$'nın $t_j$ ile $t$ arasındaki parçası, $[0, 1]$'e uzatıldığında, $x_j$'yi $x$'e $2L |t_j - t|$ sabitiyle birleştirir. Bu yüzden $d_E(x_j, x) \le 2L |t_j - t| \to 0$ olur ve bu bir çelişkidir.

3. $\gamma$, $x$'ten $y$'ye en kısa ve sabiti $\ell = d_E(x, y)$ olsun; ayrıca $0 \le s < t \le 1$ olsun. $\gamma$'nın $[s, t]$ üzerindeki parçasının, $[0, 1]$'e uzatıldığında, sabiti $\ell(t - s)$'dir. Bu yüzden $d_E(\gamma(s), \gamma(t)) \le \ell (t - s)$ olur ve aynısı $[0, s]$ ve $[t, 1]$ üzerinde de geçerlidir. Üçgen eşitsizliği gereğince şu olur:
$$ \ell \le d_E(x, \gamma(s)) + d_E(\gamma(s), \gamma(t)) + d_E(\gamma(t), y) \le \ell s + \ell (t - s) + \ell (1 - t) = \ell . $$
Bu yüzden üç eşitsizliğin hepsi eşitliktir.
:::
