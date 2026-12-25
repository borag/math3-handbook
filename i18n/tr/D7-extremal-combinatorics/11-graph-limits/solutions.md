---
title: Çözümler
source: content/D7-extremal-combinatorics/11-graph-limits/solutions.md
source_hash: "13369cd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:glim-opening
1. Satırlar $0001$, $0011$, $0101$ ve $1110$'dır. 4 ayrıt vardır: $14$, $23$, $24$ ve $34$. Bu, $n = 4$ için $\frac{n^2}{4}$ ile uyuşur.
2. $12$, $13$ ve $23$ ayrıtlarının olasılıkları $\frac{1}{2}$, $\frac{1}{3}$ ve $\frac{2}{3}$'dir. Bunlar bağımsızdır, bu yüzden cevap $\frac{1}{9}$'dir.
3. Matrisin her elemanı 0 ya da 1'dir ve $\frac{1}{2}$'den farkı $\frac{1}{2}$'dir. Bu yüzden $L^1$ uzaklığı her çizge için $\frac{1}{2}$'dir.
:::

::: answer chk:glim-graphons
1. Çizgenin tek bir üçgeni vardır ve bu 6 dönüşüm verir, bu yüzden $t(K_3, G) = \frac{6}{125}$. Dereceler $2, 2, 3, 2, 1$'dir. $P$'nin bir dönüşümü, bir orta köşenin ve onun komşularından ikisinin tekrarlı olarak seçilmesidir. Bu yüzden $t(P, G) = \frac{4 + 4 + 9 + 4 + 1}{125} = \frac{22}{125}$.
2. Yıldız: @eq:glim-product-density gereğince yıldızın yoğunluğu $\frac{1}{5} \cdot \left( \frac{1}{2} \right)^4 = \frac{1}{80}$, 4-döngününki ise $\frac{1}{81}$'dir.
3. Yeni çizgenin $m n$ köşesi vardır. $H$'den ona giden bir dönüşüm, $H$'den $G$'ye giden bir dönüşüm ile birlikte $H$'nin her köşesi için $m$ seçenekten biridir. Bu yüzden $\hom$, $m^{v(H)}$ çarpanıyla büyür ve bütün dönüşümlerin sayısı da öyle büyür. (Gruplar aralıklarsa yeni çizgenin grafonu da aynı $W_G$ grafonudur.)
:::

::: answer chk:glim-cut-distance
1. Bir bloğun integrali $\frac{1}{4}$'dir. $I, J \subseteq \{1, 2\}$ için değerlerin $I \times J$ üzerindeki toplamı $\pm 1$ ya da $0$'dır. Bu yüzden kesim normu $\frac{1}{4}$'dir.
2. @thm:glim-counting gereğince ayrıt yoğunluğu $0.49$ ile $0.51$ arasındadır ve üçgenin yoğunluğunun $\frac{1}{8}$'den farkı en çok $3 \cdot 0.01 = 0.03$'tür.
3. $W_{G'} - W_G$ farkı negatif değildir, bu yüzden en büyük integral bütün kare üzerindekidir. Fark, alanı $\frac{1}{n^2}$ olan $2m$ blok üzerinde 1'dir.
:::

::: answer chk:glim-compactness
1. $x$'in iki yarıdaki ortalaması $\frac{1}{4}$ ve $\frac{3}{4}$'tür. Bu yüzden $W_{\mathcal{P}}$'nin değerleri $\frac{1}{16}$, $\frac{3}{16}$, $\frac{3}{16}$ ve $\frac{9}{16}$'dur. Bunların ortalaması $\frac{1}{4} = t(K_2, W)$'dir.
2. Numaraları $1$ ve $n$ olan basamakları birbiriyle değiştiren $\varphi$ dönüşümü bir yeniden düzenlemedir ve hemen her yerde $W_1^\varphi = W_n$ olur. Bu yüzden $\delta_\square(W_n, W_1) = 0$. $n \ne m$ için $S$, $n$ ve $m$ numaralı basamakları $0$ ve $0$ olan $x$'lerin kümesi, $T$ de bu basamakları $0$ ve $1$ olan $y$'lerin kümesi olsun. $S \times T$ üzerinde $W_n = 1$ ve $W_m = 0$'dır ve alan $\frac{1}{16}$'dir. Bu yüzden hiçbir alt dizi kesim normunda yakınsamaz.
3. Enerjinin en çok 1 olduğu zayıf lemmada. Basamak fonksiyonlarının değerlerinin yakınsak bir alt diziye ihtiyaç duyduğu 3. adımda. 3. ve 4. adımlarda, sınırlı yakınsaklık için ve martingalin yakınsaması için.
:::

::: answer chk:glim-sampling
1. @eq:glim-sample-density gereğince olasılık $t(K_3, W) = \frac{1}{27}$'dir. Ayrıt sayısının beklenen değeri $\binom{n}{2} \cdot \frac{1}{4}$'dir.
2. Her köşe, bağımsız olarak ve her biri $\frac{1}{2}$ olasılıkla, iki taraftan birindedir. Taraflar arasındaki bütün ayrıtlar vardır, başka ayrıt yoktur. Bu yüzden çizge, taraflarının büyüklükleri rastgele olan bir tam iki parçalı çizgedir.
3. Hayır. Ayrıt yoğunlukları her iki tür için de $\frac{1}{2}$'e yakınsar. Ama üçgenin yoğunluğu çift $n$ için $\frac{1}{4}$'e yakınsar, tek $n$ için ise 0'dır.
:::

::: answer chk:glim-applications
1. O zaman $Z$'nin küçük ama pozitif bir pay aldığı bir blok ayrıtlarını korurdu ve “iyi bloklara giden bir $\theta$ dönüşümü $t(H, W) > 0$ verir” adımı geçersiz olurdu. Böyle bloklarda $x_u, x_v$ rastgele noktaları hemen hemen her zaman $Z$'nin dışında kalabilir, bu yüzden $G_k$'nin geri kalanı hâlâ $H$ içerebilirdi.
2. $K_3$'ün grafonu: uzunluğu $\frac{1}{3}$ olan üç aralık, köşegen bloklarda 0 ve başka yerlerde 1. Ayrıt yoğunluğu $\frac{2}{3}$, üçgenin yoğunluğu $\frac{6}{27} = \frac{2}{9}$'dir.
3. $p = \frac{1}{2}$ için uygulanan @prop:glim-quasirandom gereğince çizgeler $\frac{1}{2}$ sabitine yakınsar. Bu yüzden limit $\frac{1}{8}$'dir.
:::

::: answer chk:glim-sidorenko
1. Yol bir ağaçtır, bu yüzden özelliği taşır. 5-döngü iki parçalı değildir, bu yüzden özelliği taşımaz. Bir ayrıtı çıkarılmış $K_{3,3}$'te her tarafın iki köşesi hâlâ öbür tarafın tamamına komşudur, bu yüzden @thm:glim-cfs uygulanır. $14$ köşegeni eklenmiş $1, \dots, 6$ 6-döngüsünde 1 köşesi 2, 4 ve 6'ya komşudur ve bu bütün bir taraftır, bu yüzden @thm:glim-cfs uygulanır.
2. Bir yaprağın noktası üzerinden integral alın. Bu $p$ çarpanını verir ve geriye bir ayrıtı eksik olan bir ağaç kalır. $e(T)$ adımdan sonra sonuç $p^{e(T)}$ olur.
3. Burada $p = \frac{2000}{10\,000} = \frac{1}{5}$'dir, bu yüzden $t(K_{2,3}, G) \ge \left( \frac{1}{5} \right)^6 = 0.000064$. $100^5 = 10^{10}$ dönüşüm vardır, bu yüzden bunların en az $640\,000$ tanesi homomorfizmadır.
:::

::: answer chk:glim-status
1. Bir $F$ ormanı için eşitlik, dereceleri hep eşit olan her grafon için geçerlidir. Örneğin sabit olmayan $K_2$ grafonu için geçerlidir.
2. $W(x, y) W(y, z) W(z, x)$'in integralini alın. $r_1$, $r_2$ ve $r_1 r_2$'nin integralleri 0'dır ve $r_1^2 = r_2^2 = 1$'dir. Bu yüzden $W$'nin üç teriminin bir çarpımının integrali, üç terimin hepsi aynı türden olmadıkça 0'dır. Geriye $\frac{1}{8} + \frac{1}{64} - \frac{1}{64} = \frac{1}{8}$ kalır ve $t(K_2, W) = \frac{1}{2}$'dir.
3. $\xi_i$ değişkenleri $x_i$ noktalarıdır ve $\lambda_{ij}$, $ij$'nin bir ayrıt olup olmadığını belirler. Çizge simetriktir, bu yüzden satırlar ve sütunlar aynı noktaları kullanır. $W$ sabit tutulduğu için $\alpha$ değişkeni ortaya çıkmaz.
:::

::: answer chk:glim-computing
1. Döngü üzerindeki sırada $3 \le v \le 6$ için $S_v = \{1, v - 1\}$'dir, bu yüzden kümelerin en çok 2 elemanı vardır. Bir tarafın üç köşesi önce gelirse $S_4$ bunların üçünü de içerir.
2. $J = \{1, 2\}$ için her iki satır toplamı da 0'dır, bu yüzden $I$ boştur ve arama 0 ile biter. $J = \{1\}$ için arama, pozitif işaret için $I = \{1\}$'i, negatif işaret için $I = \{2\}$'yi ve $\frac{1}{4}$ değerini bulur. Bu değer kesim normudur. Aramanın birkaç rastgele başlangıcının olmasının nedeni budur.
3. $t(K_2, G) = \frac{2 e(G)}{400}$'dür ve $e(G)$'nin ortalaması $\frac{190}{4}$'dır. Bu yüzden ortalama $\frac{95}{400} = 0.2375$'tir. $1 - \frac{1}{20}$ çarpanı köşegenden gelir.
:::

## Alıştırmalar

::: solution exr:glim-two-blocks
$t(K_2, W) = \frac{1}{4} \left( 1 + \frac{1}{2} + \frac{1}{2} + 0 \right) = \frac{1}{2}$. Üçgen için blokların 8 seçimi vardır. Üç noktanın hepsi birinci bloktaysa çarpım 1'dir. Noktalardan yalnız biri ikinci bloktaysa, ki bu 3 yolla olur, çarpım $1 \cdot \frac{1}{2} \cdot \frac{1}{2}$'dir. Aksi hâlde en az iki nokta ikinci bloktadır ve çarpım 0'dır. Bu yüzden $t(K_3, W) = \frac{1}{8} \left( 1 + \frac{3}{4} \right) = \frac{7}{32}$.
:::

::: solution exr:glim-constant
İntegrali alınan fonksiyon $p^{e(H)}$ sabitidir, bu yüzden $t(H, W) = p^{e(H)}$. Bu, ancak ve ancak $H$'nin hiç ayrıtı yoksa bütün $p$ için aynıdır. O zaman değeri 1'dir.
:::

::: solution exr:glim-path-c5
Orta köşeyi 5 yolla, her ucu 2 yolla seçin. Bu $5 \cdot 2 \cdot 2 = 20$ dönüşüm verir. Bunların $5 \cdot 2 \cdot 1 = 10$ tanesinde uçlar farklıdır ve birebir dönüşümler bunlardır. Bu yüzden $t(P, C_5) = \frac{20}{125} = \frac{4}{25}$.
:::

::: solution exr:glim-complete-bipartite
Grafon $[0, \frac{1}{2})^2$ ve $[\frac{1}{2}, 1]^2$ üzerinde 0, başka yerlerde 1'dir. Bu, $K_2$'nin grafonudur. Bu yüzden $t(K_2, W) = \frac{2}{4} = \frac{1}{2}$. 4-döngünün 16 dönüşüm arasında $K_2$'ye 2 homomorfizması vardır, bu yüzden $t(C_4, W) = \frac{1}{8}$. Üçgenin hiç homomorfizması yoktur, bu yüzden $t(K_3, W) = 0$.
:::

::: solution exr:glim-cut-l1
1. Bütün $S$ ve $T$ için $\lvert \int_{S \times T} U \rvert \le \int_{S \times T} \lvert U \rvert \le \lVert U \rVert_1$ olur. $U \ge 0$ ise $S = T = [0, 1]$ eşitliği verir.
2. Her yerde $\lvert U \rvert = 1$'dir, bu yüzden $\lVert U \rVert_1 = 1$. İki farklı $j$ ve $l$ sütunu için $\sum_i u_{ij} u_{il} = \sum_i (-1)^{i \cdot (j + l)} = 0$ olur, çünkü $j$ ve $l$ bir konumda farklıdır ve $i$'nin bu konumdaki basamağını değiştirmek işareti değiştirir. $j = l$ için toplam $n$'dir. Bu yüzden adlardan oluşan $I$ ve $J$ kümeleri için şu geçerlidir:
$$ \Big\lvert \sum_{i \in I} \sum_{j \in J} u_{ij} \Big\rvert \le \lvert I \rvert^{1/2} \Big( \sum_i \Big( \sum_{j \in J} u_{ij} \Big)^2 \Big)^{1/2} = \lvert I \rvert^{1/2} \big( n \lvert J \rvert \big)^{1/2} \le n^{3/2} . $$
@eq:glim-cut-steps gereğince $n^2$'ye böleriz ve $\lVert U \rVert_\square \le \frac{1}{\sqrt{n}}$ elde ederiz.
:::

::: solution exr:glim-cut-functions
1. Değerleri $[0, 1]$'de olan pozitif ve negatif kısımlarla $f = f^+ - f^-$ ve $g = g^+ - g^-$ yazın. İntegral, işaretli dört integralin toplamıdır ve @lem:glim-cut-functions içindeki 1. madde gereğince bunların her birinin mutlak değeri en çok $\lVert U \rVert_\square$'dir.
2. $U$, uzunluğu $\frac{1}{2}$ olan iki bloklu, köşegen bloklarda $1$ ve öbürlerinde $-1$ değerini alan basamak fonksiyonu olsun. $[0, \frac{1}{2})$ üzerinde $f = g = 1$ ve başka yerlerde $f = g = -1$ olsun. O zaman her yerde $f(x) U(x, y) g(y) = 1$'dir, bu yüzden integral 1'dir. @sec:glim-cut-distance kısmının ilk sorusu gereğince kesim normu $\frac{1}{4}$'dir.
:::

::: solution exr:glim-distance-zero
1. $\varphi$, $[\frac{1}{4}, \frac{1}{2})$ ve $[\frac{1}{2}, \frac{3}{4})$ aralıklarını bir kaydırmayla birbiriyle değiştirsin. Bu, $x$'in ilk iki ikili basamağını birbiriyle değiştirir. $U(x, y) = 1$, sıfır ölçülü bir küme farkıyla, ilk basamakların eşit olduğu anlamına gelir. Bu yüzden hemen her yerde $U^\varphi = W$ ve $\delta_\square(U, W) = 0$ olur. $U$ ve $W$ fonksiyonları, iki basamaktan yalnız biri $x$ ve $y$ için aynıysa farklıdır. Bunun olasılığı $\frac{1}{2}$'dir, bu yüzden $\lVert U - W \rVert_1 = \frac{1}{2}$.
2. $[0, 1)$'i $1 \le l \le 2n$ için $K_l = [\frac{l-1}{2n}, \frac{l}{2n})$ aralıklarına bölün. $\varphi$, $1 \le l \le n$ için $K_{2l-1}$'i $K_l$'ye ve $K_{2l}$'yi $K_{n+l}$'ye kaydırsın. $x \in K_{2l-1} \cup K_{2l} = [\frac{l-1}{n}, \frac{l}{n})$ için $\{2\varphi(x)\}$ sayısı aynı $[\frac{l-1}{n}, \frac{l}{n})$ aralığındadır. Bu yüzden $\lvert \{2 \varphi(x)\} - x \rvert \le \frac{1}{n}$ ve $\lvert W^\varphi(x, y) - xy \rvert \le \frac{2}{n}$ olur. Bu, her $n$ için $\delta_\square(U, W) \le \frac{2}{n}$ verir.

   Şimdi bir $\varphi$ yeniden düzenlemesi için $\lVert U - W^\varphi \rVert_\square = 0$ olduğunu varsayalım. O zaman hemen her yerde $U = W^\varphi$'dir. $y$ üzerinden integral alırız. $\int_0^1 \{2 \varphi(y)\} \, dy = \int_0^1 \{2y\} \, dy = \frac{1}{2}$ olduğundan hemen her $x$ için $x = \{2\varphi(x)\}$ elde ederiz. Bu yüzden $\varphi(x) = \frac{x}{2}$ ya da $\varphi(x) = \frac{x + 1}{2}$'dir. $A$, birinci durumdaki $x$'lerin kümesi olsun. $\varphi$ ölçüyü koruduğundan $\lvert A \rvert = \lvert \varphi^{-1}([0, \frac{1}{2})) \rvert = \frac{1}{2}$ olur. $S = \{ \frac{x}{2} : x \in A \}$ kümesinin ölçüsü $\frac{1}{4}$'dir. Ama $\varphi^{-1}(S)$, sıfır ölçülü bir küme farkıyla $A$'dır ve ölçüsü $\frac{1}{2}$'dir. Bu bir çelişkidir.
:::

::: solution exr:glim-stars
1. Merkezin sabit tutulan bir $x$ noktası için $r$ yaprağın noktaları bağımsızdır ve bir yaprak üzerinden alınan her integral $d_W(x)$ verir.
2. $q = \int_0^1 d_W = t(K_2, W)$ olsun. $u^{r/2}$ fonksiyonu ve $u^2$ fonksiyonu için Jensen eşitsizliği gereğince $\int d_W^r \ge \left( \int d_W^2 \right)^{r/2} \ge q^r$. İki uç eşitse $\int d_W^2 = q^2$, yani $\int (d_W - q)^2 = 0$ olur. Bu yüzden hemen her yerde $d_W = q$'dur. $d_W$ sabitse her iki taraf da $q^r$'dir.
3. $d_W(x) = x$'tir, bu yüzden yoğunluk $\int_0^1 x^r \, dx = \frac{1}{r+1}$'dir.
:::

::: solution exr:glim-c4-equality
@eq:glim-four-cycle içindeki her iki adım da eşitliktir. İkincisi $\int d_W^2 = p^2 = \left( \int d_W \right)^2$ verir. Bu yüzden $\int (d_W - p)^2 = 0$ ve hemen her yerde $d_W = p$ olur. $U = W - p$ için bu, hemen her $x$ için $\int U(x, y) \, dy = 0$ demektir.

$t(C_4, W)$ içinde $W = p + U$ yazar ve çarpımı açarız. Her terim, 4-döngünün $U$ çarpanını taşıyan ayrıtlarının bir $E$ kümesine aittir ve öbür ayrıtlar $p$ taşır. $E$ ne boş ne de bütün döngü ise, bir köşe $E$'nin yalnız bir ayrıtı üzerindedir ve onun noktası üzerinden alınan integral 0'dır. Bu yüzden $p^4 = t(C_4, W) = p^4 + t(C_4, U)$ ve $t(C_4, U) = 0$ olur.

$K(x, y) = \int_0^1 U(x, z) U(y, z) \, dz$ olsun. O zaman $\int K^2 = t(C_4, U) = 0$'dır, bu yüzden hemen her yerde $K = 0$ olur. Bir $S$ kümesi için şu geçerlidir:
$$ \int_0^1 \Big( \int_S U(x, z) \, dx \Big)^2 dz = \int_{S \times S} K = 0 . $$
Bu yüzden hemen her $z$ için $\int_S U(x, z) \, dx = 0$ ve bütün $S$ ve $T$ kümeleri için $\int_{S \times T} U = 0$ olur. Bu yüzden $\lVert U \rVert_\square = 0$ ve, @def:glim-cut-norm sonrasında gördüğümüz gibi, hemen her yerde $U = 0$ olur.
:::

::: solution exr:glim-triangle-fails
Blokların 8 seçiminden 2'si üç noktanın hepsini aynı bloğa koyar ve çarpım $a^3$ olur. Öbür 6 seçimde iki nokta bir blokta, üçüncüsü öbür bloktadır ve çarpım $a b^2$ olur. Bu yüzden şu elde edilir:
$$ t(K_3, W) = \frac{2a^3 + 6ab^2}{8} = \frac{(a+b)^3 + (a-b)^3}{8} = p^3 + \Big( \frac{a-b}{2} \Big)^3 . $$
$0 < p < 1$ olan her $p$ için küçük bir $\eta > 0$ ile $a = p - \eta$ ve $b = p + \eta$ alın. O zaman üçgenin yoğunluğu $p^3 - \eta^3 < p^3$'tür.
:::

::: solution exr:glim-bipartite
$H$ iki parçalı değilse $H$'den $K_2$'ye hiçbir homomorfizma yoktur. Bu yüzden $t(H, K_2) = 0$'dır ve $H$'nin en az bir ayrıtı vardır. Ama $t(K_2, K_2)^{e(H)} = 2^{-e(H)} > 0$'dır. Bu yüzden $H$ özelliği taşımaz.

Şimdi $W(x, y) = \mathbf{1}_S(x) \mathbf{1}_S(y)$ ve $s = \lvert S \rvert$ olsun. $r$, $H$'nin yalıtılmış olmayan köşelerinin sayısı olsun. İntegrali alınan fonksiyon, bütün bu köşelerin noktaları $S$'deyse 1, aksi hâlde 0'dır, bu yüzden $t(H, W) = s^r$. Derecelerin toplamı $2 e(H)$'dir, bu yüzden $r \le 2 e(H)$. $0 \le s \le 1$ olduğundan $t(H, W) = s^r \ge s^{2 e(H)} = t(K_2, W)^{e(H)}$ elde ederiz.
:::

::: solution exr:glim-c6
1. $C_k$'den $G$'ye bir homomorfizma, $k$ adımlı bir kapalı yürüyüştür. Bu yürüyüşlerin sayısı, $A$ komşuluk matrisi olmak üzere, $A^k$'nin izidir ve bu iz $\sum_i \lambda_i^k$'dir. $n^k$'ye bölün.
2. $\mathbf{1}$, bütün elemanları 1 olan vektör olsun. Spektral teorem gereğince $\lambda_1 \ge \frac{\mathbf{1}^{\mathsf T} A \mathbf{1}}{n} = \frac{2 e(G)}{n} = n \, t(K_2, G) \ge 0$. Bütün $\lambda_i^6$ terimleri en az 0'dır, bu yüzden $t(C_6, G) \ge \left( \frac{\lambda_1}{n} \right)^6 \ge t(K_2, G)^6$. @def:glim-sidorenko sonrasında gördüğümüz gibi, bütün çizgeler için eşitsizlik bütün grafonlar için eşitsizliği verir.
3. $q_i = \lambda_i^2$ olsun. En büyük $q_i$ en çok $\left( \sum_i q_i^2 \right)^{1/2}$'dir. Bu yüzden $\sum_i q_i^3 \le \left( \sum_i q_i^2 \right)^{1/2} \sum_i q_i^2 = \left( \sum_i \lambda_i^4 \right)^{3/2}$. Bu, $t(C_6, G)^2 \le t(C_4, G)^3$ demektir. Bir $W$ grafonu için $\delta_\square(G_n, W) \to 0$ olan $G_n$ çizgelerini alın (@thm:glim-sampling). Her iki yoğunluk da @thm:glim-counting gereğince yakınsar.
:::

::: solution exr:glim-weak
1. $R$, $\mathcal{P}$'nin iki parçasının alanı pozitif olan bir çarpımı olsun. $R$, $\mathcal{P}'$'nün bloklarının bir birleşimidir. Bu yüzden $\int_R W_{\mathcal{P}'} = \int_R W = \int_R W_{\mathcal{P}}$. $W_{\mathcal{P}}$, $R$ üzerinde sabit olduğundan $\int_R W_{\mathcal{P}'} W_{\mathcal{P}} = \int_R W_{\mathcal{P}}^2$ de olur. Bütün $R$ üzerinden toplam $\int W_{\mathcal{P}'} W_{\mathcal{P}} = q(\mathcal{P})$ ve böylece $\int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2 = q(\mathcal{P}') - 2 q(\mathcal{P}) + q(\mathcal{P})$ verir.
2. $\mathcal{P}'$ yeni bölüntü olsun. $S$ ve $T$ onun parçalarının birleşimleridir, bu yüzden $\int_{S \times T} W = \int_{S \times T} W_{\mathcal{P}'}$. Cauchy ve Schwarz eşitsizliğiyle şu elde edilir:
$$ \varepsilon^2 < \Big( \int_{S \times T} (W_{\mathcal{P}'} - W_{\mathcal{P}}) \Big)^2 \le \lvert S \rvert \lvert T \rvert \int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2 \le q(\mathcal{P}') - q(\mathcal{P}) . $$
3. $\mathcal{P}_0$ ile başlayın. $\lVert W - W_{\mathcal{P}} \rVert_\square > \varepsilon$ olduğu sürece 2. maddedeki gibi $S$ ve $T$ kümeleri vardır ve her parçayı en çok 4 parçaya böleriz. $s$ adımdan sonra $1 \ge q(\mathcal{P}) \ge s \varepsilon^2$ olur, çünkü $0 \le W_{\mathcal{P}} \le 1$'dir. Bu yüzden süreç en çok $\frac{1}{\varepsilon^2}$ adımdan sonra, en çok $m_0 \, 4^{1/\varepsilon^2}$ parçayla durur. İspat yalnızca ortalamaları ve Cauchy ve Schwarz eşitsizliğini kullanır, limitler üzerine hiçbir önerme kullanmaz. Bu yüzden döngüsel bir akıl yürütme yoktur.
:::

::: solution exr:glim-not-l1-compact
$D_k$, @exr:glim-cut-l1 alıştırmasının 2. maddesindeki $U$ fonksiyonunun $n = 2^k$ için hâli olsun ve $W_k = \frac{1}{2} (1 + D_k)$ olsun. Bu, değerleri 0 ve 1 olan bir grafondur. Her $\varphi$ yeniden düzenlemesi için $\lVert W_k^\varphi - \frac{1}{2} \rVert_\square = \frac{1}{2} \lVert D_k \rVert_\square \le \frac{1}{2} \cdot 2^{-k/2}$ ve $\lVert W_k^\varphi - \frac{1}{2} \rVert_1 = \frac{1}{2}$ olur.

Bir alt dizi için $\lVert W_{k_j}^{\varphi_j} - U \rVert_1 \to 0$ olduğunu varsayalım. O zaman yakınsama kesim normunda da geçerlidir ve $\lVert U - \frac{1}{2} \rVert_\square \le \lVert U - W_{k_j}^{\varphi_j} \rVert_\square + \lVert W_{k_j}^{\varphi_j} - \frac{1}{2} \rVert_\square \to 0$ olur. Bu yüzden hemen her yerde $U = \frac{1}{2}$'dir. Ama o zaman bütün $j$ için $\lVert W_{k_j}^{\varphi_j} - U \rVert_1 = \frac{1}{2}$ olur, bu bir çelişkidir.
:::

::: solution exr:glim-disjoint-copies
1. @eq:glim-disjoint-union gereğince $t(kH, W) = t(H, W)^k$'dir ve $e(kH) = k \, e(H)$'dir. $u, v \ge 0$ sayıları için $u^k \ge v^k$, ancak ve ancak $u \ge v$ ise geçerlidir. Bunu $u = t(H, W)$ ve $v = t(K_2, W)^{e(H)}$ için kullanın.
2. $V(H)$'den $V(G) \times V(G')$'ye bir dönüşüm bir dönüşüm ikilisidir ve ancak ve ancak her iki dönüşüm de homomorfizma ise $G \times G'$'ye bir homomorfizmadır. Bu yüzden $t(H, G \times G') = t(H, G) \, t(H, G')$ olur ve aynısı $K_2$ için de geçerlidir. $G^k$, $G$'nin $k$ kopyasının çarpımı olsun. $G^k$ için varsayım $t(H, G)^k \ge c \, t(K_2, G)^{k e(H)}$ der. $k$. dereceden kök alırız ve $k \to \infty$ yaparız. $c^{1/k} \to 1$ olduğundan her $G$ çizgesi için $t(H, G) \ge t(K_2, G)^{e(H)}$ elde ederiz. @def:glim-sidorenko sonrasında gördüğümüz gibi, bundan özellik elde edilir.
:::

::: solution exr:glim-growing
1. $P_n$, $I_i \times I_j$ blokları üzerinde, $i \ne j$ için $\left( \frac{\min(i, j)}{\max(i, j)} \right)^s$ ve $i = j$ için 0 değerini alan basamak fonksiyonu olsun. $G_n$'nin matrisinin $i < j$ için elemanları bağımsızdır ve beklenen değerleri $P_n$'nin değerleridir. Bu yüzden @eq:glim-sample-tail sınırı aynı ispatla geçerlidir ve hemen hemen kesin olarak $\lVert W_{G_n} - P_n \rVert_\square \to 0$ olur. Şimdi $0 < x < y \le 1$ olsun ve $i$ ile $j$, $n$'ye bağlı olmak üzere, $x \in I_i$ ve $y \in I_j$ olsun. O zaman $\frac{i}{n} \to x$ ve $\frac{j}{n} \to y$ olur. Büyük $n$ için $i < j$ ve $P_n(x, y) = \left( \frac{i}{j} \right)^s \to \left( \frac{x}{y} \right)^s = W(x, y)$ olur. Simetri gereğince hemen her yerde $P_n \to W$ ve @cor:mct-bounded gereğince $\lVert P_n - W \rVert_1 \to 0$ olur. $\lVert P_n - W \rVert_\square \le \lVert P_n - W \rVert_1$ olduğundan iddia elde edilir.
2. @thm:glim-counting gereğince limit şudur:
$$ t(K_2, W) = 2 \int_0^1 \int_0^y \Big( \frac{x}{y} \Big)^s dx \, dy = 2 \int_0^1 \frac{y}{s+1} \, dy = \frac{1}{s+1} . $$
Bu, $s = 1$ için, yani @sec:glim-opening kısmındaki büyüyen çizge için $\frac{1}{2}$'dir. $s \to 0$ için 1'e yakınsar: neredeyse bütün ikililer ayrıttır. $s \to \infty$ için 0'a yakınsar: yeni bir köşe çoğunlukla kendisinden çok daha yaşlı olmayan köşelere bağlanır ve bunlar azdır.
:::

::: solution exr:glim-cube
1. Dönüşüm $010$'ı $100$ ile ve $011$'i $101$ ile değiştirir. $x_1, x_2, x_3, x_4$, $000, 001, 110, 111$'in noktaları olsun. Bu dört köşe arasında $000$'dan $001$'e ve $110$'dan $111$'e giden ayrıtlar vardır. $100$ ve $101$ köşeleri birbirine komşudur, $100$ köşesi $000$ ve $110$'a komşudur ve $101$ köşesi $001$ ve $111$'e komşudur. $100$ ve $101$'in $u$ ve $v$ noktaları üzerinden alınan integral şudur:
$$ k = \int W(u, x_1) W(u, x_3) W(u, v) W(v, x_2) W(v, x_4) \, du \, dv . $$
$010$ ve $011$'in noktaları aynı integrali verir ve hiçbir ayrıt iki ikiliyi birleştirmez. Bu yüzden $2 + 5 + 5 = 12$ ayrıt vardır ve formül geçerlidir.
2. $w = W(x_1, x_2) W(x_3, x_4)$ olsun. O zaman $\int w = p^2$'dir. $\int w k$ integrali, $x_1 u x_3$ ve $x_2 v x_4$ yolları ile $x_1 x_2$, $uv$ ve $x_3 x_4$ ayrıtlarından oluşan çizgeye aittir. Bu, $a, b, c = x_1, u, x_3$ ve $a', b', c' = x_2, v, x_4$ ile $R$'dir. $\sqrt{w}$ ve $\sqrt{w} \, k$ için Cauchy ve Schwarz eşitsizliği $t(R, W)^2 = \left( \int w k \right)^2 \le \int w \cdot \int w k^2 = p^2 \, t(Q_3, W)$ verir.
3. $a$'yı $c$ ile ve $a'$'yü $c'$ ile değiştiren dönüşüm $R$'nin bir simetrisidir ve $b$ ile $b'$'yü sabit bırakır. $y$ ve $y'$, $b$ ve $b'$'nün noktaları olsun ve $l(y, y') = \int W(y, u) W(u, v) W(v, y') \, du \, dv$ olsun. O zaman $t(R, W) = \int W(y, y') \, l(y, y')^2 \, dy \, dy'$ ve $t(C_4, W) = \int W(y, y') \, l(y, y') \, dy \, dy'$ olur. Cauchy ve Schwarz gereğince $t(C_4, W)^2 \le p \, t(R, W)$. @eq:glim-four-cycle ile şu elde edilir:
$$ t(Q_3, W) \ge \frac{t(R, W)^2}{p^2} \ge \frac{t(C_4, W)^4}{p^4} \ge \frac{p^{16}}{p^4} = p^{12} . $$
$p = 0$ için eşitsizlik aşikârdır. Bu yüzden $Q_3$ Sidorenko özelliğini taşır.
4. $Q_3$'ün her tarafında 4 köşe vardır ve her köşenin derecesi 3'tür. Bu yüzden hiçbir köşe bir tarafın tamamına komşu değildir.
:::

::: solution exr:glim-ten-graphs
Tohumu 1 olan bir üretecin ilk örneklemi ikinci satırı verir.

| çizge | $K_2$ | $P_2$ | $P_3$ | $K_{1,3}$ | $K_3$ |
| --- | --- | --- | --- | --- | --- |
| örneklem | 0.2812 | 0.1047 | 0.0388 | 0.0429 | 0.0489 |
| limit | 0.2500 | 0.0833 | 0.0278 | 0.0313 | 0.0370 |

| çizge | $C_4$ | $C_5$ | $C_6$ | $K_4$ | $K_{2,3}$ |
| --- | --- | --- | --- | --- | --- |
| örneklem | 0.0194 | 0.0070 | 0.0026 | 0.0057 | 0.0044 |
| limit | 0.0123 | 0.0041 | 0.0014 | 0.0039 | 0.0023 |

Burada $P_e$, $e$ ayrıtlı yoldur. Bu örneklemde noktalar her zamankinden büyüktür ve on yoğunluğun hepsi birlikte fazla büyüktür: aynı 100 nokta hepsinde yer alır.

Birçok örneklem üzerinden ortalama, limit değildir, çünkü birebir olmayan dönüşümlerin ortalaması başkadır. $K_2$ için böyle dönüşümler 0 verir, bu yüzden ortalama $0.99 \cdot \frac{1}{4} = 0.2475$'tir. $C_4$ için dört farklı köşeli dönüşümler $0.99 \cdot 0.98 \cdot 0.97 \cdot \frac{1}{81} \approx 0.01162$ verir. Karşılıklı köşelerin bir ikilisini özdeşleştiren dönüşümler $2 \cdot \frac{0.99 \cdot 0.98}{100} \cdot \frac{1}{12} \approx 0.00162$ verir, her iki ikiliyi de özdeşleştirenler $\frac{0.99}{100^2} \cdot \frac{1}{4} \approx 0.00002$ verir. Ortalama yaklaşık $0.0133$'tür, bu da $\frac{1}{81} \approx 0.0123$'ten büyüktür. Fark, $\frac{1}{n}$ gibi 0'a yakınsar.
:::

::: solution exr:glim-lean-walks
Bir ayrıtlı yürüyüşlerin sayısı bütün derecelerin toplamıdır ve iki ayrıtlı yürüyüşlerin sayısı derecelerin karelerinin toplamıdır. Bu yüzden iddia, dereceler için Cauchy ve Schwarz eşitsizliğidir. Bu aynı zamanda @exr:glim-stars alıştırmasının $W_G$ için $r = 2$ durumudur: $t(K_{1,2}, G) \ge t(K_2, G)^2$, yürüyüşlerin $w_1$ ve $w_2$ sayıları için $\frac{w_2}{n^3} \ge \frac{w_1^2}{n^4}$ demektir.

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Combinatorics.SimpleGraph.Finite
import Mathlib.Tactic

open Finset

variable {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]

def walks1 : Finset (V × V) := univ.filter fun e => G.Adj e.1 e.2

def walks2 : Finset (V × V × V) :=
  univ.filter fun t => G.Adj t.2.1 t.1 ∧ G.Adj t.2.1 t.2.2

theorem degree_sum (v : V) : G.degree v = ∑ w, if G.Adj v w then 1 else 0 := by
  rw [← G.card_neighborFinset_eq_degree, G.neighborFinset_eq_filter, card_filter]

theorem card_walks1 : (walks1 G).card = ∑ v, G.degree v := by
  simp only [walks1, card_filter, Fintype.sum_prod_type, degree_sum]

theorem card_walks2 : (walks2 G).card = ∑ v, G.degree v ^ 2 := by
  simp only [walks2, card_filter, Fintype.sum_prod_type, degree_sum]
  rw [sum_comm]
  refine sum_congr rfl fun v _ => ?_
  rw [sq, sum_mul_sum]
  refine sum_congr rfl fun u _ => sum_congr rfl fun w _ => ?_
  split_ifs <;> simp_all

theorem walks (G : SimpleGraph V) [DecidableRel G.Adj] :
    (walks1 G).card ^ 2 ≤ Fintype.card V * (walks2 G).card := by
  rw [card_walks1, card_walks2]
  exact sq_sum_le_card_mul_sum_sq
```

`walks2` içinde üçlünün birinci bileşeni $u$, ikincisi $v$ ve üçüncüsü $w$'dir ve $uv$ koşulu `G.Adj v u` olarak yazılır.
:::
