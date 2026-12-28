---
title: Çözümler
source: content/C7-combinatorial-optimization/01-graph-problems/solutions.md
source_hash: "fd995830"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gopt-opening
1. Maliyeti 33'tür. 4 km'lik dört yol kalır ve bunların üçü BEH üçgenini oluşturur, dolayısıyla ağda en çok üçü bulunur. G kasabasının artık yalnızca 6 km'lik FG yolu vardır. Öbür üç yolun her birinin maliyeti en az 5'tir. Demek ki maliyet en az $3 \cdot 4 + 6 + 3 \cdot 5 = 33$'tür. BE, BH, DE, FG, AB, BC ve CF yolları buna ulaşır.
2. Her çiftte iki kasaba vardır, dolayısıyla bir eşleştirmenin kapsadığı kasabaların sayısı çift sayıdır.
3. Beş kasaba için $4!/2 = 12$ tur vardır. Dört kasaba için $3!/2 = 3$ tur A, B, C, D ile A, B, D, C ve A, C, B, D'dir.
:::

::: answer chk:gopt-instance
1. $E$ ayrıtların kümesi, $\mathcal{F}$ eşlemelerin ailesi, $c(e)$ sayısı $e$'nin ağırlığıdır ve amaç bir maksimumdur. Boş küme bir eşlemedir, dolayısıyla olurludur.
2. Evet. Negatif maliyetli bir ayrıt her ağı ucuzlatır, dolayısıyla en ucuz bir ağ bunların hepsini içerir. Bunlardan bazıları bir döngü oluşturuyorsa ağ bu döngüyü içerir.
3. $57 = 32 + 16 + 8 + 1$ sayısı 6 bittir. $2^{57}$ sayısı, 57 sıfırlı bir 1'dir, dolayısıyla 58 bittir.
:::

::: answer chk:gopt-good-algorithm
1. Evet. $n$ öğe için $n - 1$ karşılaştırma yapar ve çalışmadaki her sayı girdiden gelir.
2. İkinci koşul. Bütün $x_i$'ler 1 ise $y$'nin basamak sayısı her turda yaklaşık iki katına çıkar, dolayısıyla $n$ turdan sonra yaklaşık $2^n$'dir. Birinci koşul, $n$ sayı için $2n$ aritmetik adımla sağlanır.
3. Eleman, bir pivottan sonra 3. satırda ve 3. sütunda durur. @eq:gopt-entry gereğince, 1, 3 numaralı satırlar ile 1, 3 numaralı sütunların determinantının ilk pivota oranıdır. Bu $(2 \cdot 4 - 1 \cdot 1)/2 = \frac72$'dir.
:::

::: answer chk:gopt-characterization
1. a ve b işleri ile 4 numaralı kişi. 1, 2 ve 3 numaralı kişilerin yalnızca a ve b'ye ayrıtı vardır ve bütün öbür ayrıtlar 4'te biter.
2. $u = (1, 1, 1)$ çarpanları. Sol tarafların toplamı 0, sağ tarafların toplamı ise $1 - 1 - 1 = -1$'dir.
3. Önce sayın. İki tarafın büyüklükleri farklıysa sertifika budur. Aksi hâlde, kişilerinin hep birlikte $\lvert S \rvert$'den az olası işi olan bir $S$ kümesi ya da köşe sayısı kişi sayısından az olan bir köşe örtüsü isteyin. Program haklıysa @thm:hall ve @thm:konig gereğince ikisi de vardır.
:::

::: answer chk:gopt-value-to-solution
1. AH'nin artırması korunur, çünkü $\{AC, BH\}$'nin maliyeti hâlâ 10'dur; BC'nin artırması da öyle. AC ve BH'nin artırmaları geri alınır. AB ve CH'ninkiler korunur. Sonuç, öbür çözüm olan $\{AC, BH\}$'dir.
2. $\emptyset$ döndürür. Her artırmadan sonra boş kümenin maliyeti hâlâ 0'dır, dolayısıyla değer hiç değişmez ve bütün artırmalar korunur.
3. $c$ için değer tek bir sayıdır ve tek tek elemanlar hakkında hiçbir şey söylemez. Her eleman için, artırılmış maliyetin cevabı, kalan optimal çözümlerden birinin bu elemanı kullanmayıp kullanmadığını söyler. $S$ kümesi bu cevaplardan oluşur.
:::

::: answer chk:gopt-ratio
1. Büyüklüğü 50 ile 100 arasındadır. Eşlemenin 50 ayrıtı vardır, dolayısıyla her örtüde en az 50 köşe bulunur; döndürülen küme de bir örtüdür.
2. Maliyeti, $n/2$ çiftten oluşan bütün kümeler üzerinden minimize edin. Her eşleştirme böyle bir kümedir ve maliyetler aynıdır. Haritada beş çiftin uzaklığı 4'tür ve hiçbir uzaklık daha küçük değildir. Demek ki değer, en iyi eşleştirmenin 18'ine karşı $4 \cdot 4 = 16$'dır.
3. $\operatorname{opt} < 0$ ve $\rho > 1$ ise $\rho \operatorname{opt} < \operatorname{opt}$'tur. Hiçbir olurlu kümenin maliyeti en çok $\rho \operatorname{opt}$ değildir, dolayısıyla optimal bir çözümün bile bu oranı yoktur.
:::

::: answer chk:gopt-transform
1. $2 \cdot 8 = 16$ köşesi ve $2 \cdot 12 + 8 = 32$ ayrıtı vardır.
2. Ağırlıklar $-1$, $-10$ ve $-1$'dir, dolayısıyla ağırlığı 0 olan boş eşleme en iyisidir. Önerme $K = 1 + 12 = 13$ ister. O zaman dıştaki iki ayrıtın ağırlığı $12 + 12 = 24$'tür ve bunlar mükemmel eşlemedir.
3. S'den T'ye en kısa rota ya P ve Q üzerinden gider ve uzunluğu $4 + 3 + 1 = 8$'dir ya da R ve Q üzerinden $4 + 2 + 1 = 7$'dir. Demek ki uzaklık 7'dir. Q ve S için rotaların uzunlukları $3 + 4 = 7$ ve $2 + 4 = 6$'dır, dolayısıyla uzaklık 6'dır.
:::

::: answer chk:gopt-knapsack
1. $K = 41/5 = 8.2$'dir ve yuvarlanmış değerler 4, 2, 3, 1 ve 5'tir. Toplamları 15'tir, dolayısıyla tablonun 16 sütunu vardır.
2. Şimdi $n = 6$, $v_{\max} = 1000$ ve $K = \frac12 \cdot \frac{1000}{6} \approx 83.3$'tür. Sığan beş değerin hepsi $K$'den küçüktür ve 0'a yuvarlanır. Tablo, değeri 0 olan boş kümeyi döndürebilir.
3. Değerler sütunların numaralarıdır, dolayısıyla tam sayı olmalıdır. Ağırlıklar yalnızca toplanır ve karşılaştırılır; bu, bütün rasyonel sayılar için işe yarar.
:::

::: answer chk:gopt-computing
1. $2^{30} = 1\,073\,741\,824$ alt küme vardır.
2. Yanlış olmak zorunda değildir. Haritadaki gibi birkaç eşleştirme optimal olabilir. İki eşleştirmenin değerlerini karşılaştırın ve ikisinin de olurlu olduğunu kontrol edin.
3. Turlar için çarpan $20\,160 / 2520 = 8$'dir. Held ve Karp için $3592 / 1351 \approx 2.66$'dır.
:::

## Alıştırmalar

::: solution exr:gopt-k8
Birinci köşenin 7 olası eşi vardır, ondan sonraki ilk serbest köşenin 5, sonrakinin 3 olası eşi vardır ve son iki köşe bir çift oluşturur. Bu, $7 \cdot 5 \cdot 3 \cdot 1 = 105$ verir. $2k$ köşe için aynı sayım şunu verir:
$$
(2k - 1)(2k - 3) \cdots 3 \cdot 1 = \frac{(2k)!}{2^k\, k!} .
$$
:::

::: solution exr:gopt-independent
$E$ köşelerin kümesidir. Bir $F$ kümesi, hiçbir ayrıtın iki ucu birden $F$'de değilse olurludur. Her maliyet 1'dir ve amaç bir maksimumdur. Çizge, $n$ köşenin listesi ve bunlardan oluşan $m$ ikilinin bir listesidir. Örneğin büyüklüğü, çizgenin büyüklüğü artı her maliyet için sabit sayıda bittir. Aile hiçbir zaman boş değildir, çünkü $\emptyset$ bir bağımsız kümedir.
:::

::: solution exr:gopt-half-matching
Üç ayrıtlı bir yol alın. Ortadaki ayrıt maksimal bir eşlemedir, çünkü öbür ayrıtların her birinin onunla ortak bir ucu vardır. Dıştaki iki ayrıt da bir eşlemedir.

$M$ maksimal bir eşleme ve $M'$ herhangi bir eşleme olsun. @thm:gopt-vertex-cover-two gereğince $M$'nin $2 \lvert M \rvert$ ucu bir köşe örtüsüdür. $M'$'nün her ayrıtının bu örtüde bir ucu vardır ve bu uçlar farklıdır. Demek ki $\lvert M' \rvert \le 2 \lvert M \rvert$.
:::

::: solution exr:gopt-path-closure
Metrik kapanışın ayrıtları $ab = 2$, $bc = 3$, $cd = 1$, $ac = 5$, $bd = 4$ ve $ad = 6$'dır. Üç tur vardır. $a, b, c, d$ turunun maliyeti $2 + 3 + 1 + 6 = 12$, $a, b, d, c$ turununki $2 + 4 + 1 + 5 = 12$'dir. $a, c, b, d$ turunun maliyeti $5 + 3 + 4 + 6 = 18$'dir. Demek ki en kısa turların maliyeti 12'dir. İkisi de $a, b, c, d, c, b, a$ kapalı yürüyüşünü verir: öbür uca gidin ve geri dönün.
:::

::: solution exr:gopt-add-constant
Yeni $c(e) + a$ maliyetleriyle bir $F$ kümesinin maliyeti $c(F) + a \lvert F \rvert$'dir. Bütün olurlu kümelerin $k$ elemanı varsa her maliyet aynı $ak$ sayısı kadar artar ve kümelerin maliyete göre sırası aynı kalır.

Rota şu örnekte değişir. $xy = yz = 1$ ve $xz = 3$ olsun. $x$'ten $z$'ye en kısa yol $y$ üzerinden gider ve maliyeti 2'dir. Her ayrıta 2 ekleyin. Artık bu yolun maliyeti 6, doğrudan ayrıtın maliyeti ise 5'tir.

Çiftler güvendedir, çünkü her eşleştirmenin $n/2$ elemanı vardır. Tur güvendedir, çünkü her turun $n$ elemanı vardır. Öbür üç soru güvende değildir. Örnek bunu rota için gösterir. Ağ için haritanın her yoluna $-6$ ekleyin. O zaman hiçbir maliyet pozitif değildir ve on iki yolun hepsinin birlikte maliyeti $57 - 72 = -15$'tir. Eski çözümün maliyeti $31 - 42 = -11$'dir. Bölme için de $-6$ ekleyin. Boş bölmenin değeri 0, on yollu eski çözümün değeri ise $48 - 60 = -12$'dir.
:::

::: solution exr:gopt-rational-costs
$D$ bütün maliyetlerin paydalarının çarpımı olsun. $D c(e)$ maliyetleri tam sayıdır. Her $F$ kümesinin yeni maliyeti, $D > 0$ olmak üzere, $D c(F)$'dir, dolayısıyla optimal çözümler aynıdır. @alg:gopt-self-reduction algoritmasını $D c$ maliyetleri üzerinde çalıştırın. Tam sayıları 1 artırır, dolayısıyla her çağrının maliyetleri tam sayıdır ve en çok $\lvert E \rvert + 1$ çağrı yapar. Sonuç $D c$ için, dolayısıyla $c$ için de bir optimal çözümdür.

$L$, $c$ maliyetlerinin büyüklüğü olsun. O zaman $D$ en çok $L$ bit, $D c(e)$ en çok $2L$ bittir. Bir artırma en çok bir bit ekler. Demek ki bir çağrıdaki maliyetler birlikte en çok $\lvert E \rvert (2L + 1)$ bittir.
:::

::: solution exr:gopt-cover-tight
Tarafları $X$ ve $Y$ olan $K_{k,k}$ tam iki parçalı çizgesini alın. Bağlantılıdır ve $2k$ köşesi vardır. $M$ maksimal bir eşleme olsun. $X$'in bir köşesi serbestse $Y$'nin de bir köşesi serbesttir, çünkü $M$ iki tarafta eşit sayıda köşe örter. İkisinin arasındaki ayrıt $M$'ye eklenebilirdi; bu bir çelişkidir. Demek ki $M$ bütün $2k$ köşeyi örter ve algoritma bunların hepsini döndürür.

$X$ tarafı $k$ köşeli bir örtüdür. Bir örtü, $M$'nin $k$ ayrıtının her birinin bir ucunu gerektirir. Demek ki $\beta(K_{k,k}) = k$'dir ve oran tam olarak 2'dir.
:::

::: solution exr:gopt-greedy-cover
$R_i$, $i$ sayısı için eklenen $\lfloor k/i \rfloor$ yeni köşenin kümesi olsun. Bunlar $i \lfloor k/i \rfloor \le k$ farklı komşu gerektirir, dolayısıyla çizge vardır. $R_i$'nin her köşesinin $i$ ayrıtı vardır ve $L$'nin her köşesinin her $R_i$'de en çok bir komşusu vardır.

Açgözlü algoritma önce $R_k$'yi, sonra $R_{k-1}$'i alabilir ve $R_2$'ye kadar böyle sürdürebilir. Bunu görmek için $j > i$ olan bütün $R_j$ kümelerinin silindiğini ve $R_i$'nin bir parçasının kaldığını varsayın. $L$'nin bir köşesinin artık $R_2, \dots, R_i$'nin her birinde en çok bir komşusu vardır, dolayısıyla en çok $i - 1$ ayrıtı vardır. $R_j$'nin bir köşesinin $j \le i$ ayrıtı vardır. Demek ki en çok ayrıt $R_i$'nin bir köşesindedir ve algoritma onu alabilir. Sonunda bütün yeni köşeleri almıştır ve hiç ayrıt kalmamıştır.

Sayıları şöyledir:
$$
\sum_{i=2}^{k} \Bigl\lfloor \frac{k}{i} \Bigr\rfloor \ge \sum_{i=2}^{k} \Bigl( \frac{k}{i} - 1 \Bigr) \ge k (H_k - 2) , \qquad H_k = 1 + \frac12 + \dots + \frac1k .
$$
$L$ kümesi $k$ köşeli bir örtüdür. Demek ki bu çizgedeki oran en az $H_k - 2$'dir ve bu, sınırsızca büyür. $k = 60$ için algoritma, 60 köşenin yettiği yerde 201 köşe alabilir.
:::

::: solution exr:gopt-integer-np
“Evet” için sertifika, sistemi çözen bir tam sayı vektörü $x$'tir. Her koordinat için $\lvert x_j \rvert \le U$'dur, dolayısıyla büyüklüğü en çok $U$'nunkidir. Demek ki $x$'in büyüklüğü polinomdur. Denetleyici, koordinatların $-U$ ile $U$ arasında tam sayılar olduğunu test eder, $Ax$'i hesaplar ve onu $b$ ile karşılaştırır. Bütün bunlar polinom zaman alır.

“Hayır” için bir sertifika $(2U + 1)^n$ vektörün hepsini dışlamalıdır. @prop:gopt-lp-certificate içindeki gibi bir $u$ vektörü bunu yalnızca sistemin hiç rasyonel çözümü yoksa yapar. $2x \le 1$, $-2x \le -1$ sisteminin rasyonel çözümü $\frac12$ vardır ve tam sayılı çözümü yoktur, dolayısıyla onun için böyle bir $u$ yoktur. Gerekçe başka bir kısa sertifika vermez.
:::

::: solution exr:gopt-fractions
Bir adım, bir $\frac{a}{b}$ elemanının yerine şunu koyar:
$$
\frac{a}{b} - \Bigl( \frac{p}{q} \Big/ \frac{s}{t} \Bigr) \cdot \frac{e}{f} = \frac{a\, q s f - b\, p t e}{b\, q s f} .
$$
Burada $\frac{p}{q}$, $\frac{s}{t}$ pivotunun altında, $\frac{e}{f}$ ise pivot satırında durur. Pay ve payda, dört eski sayının çarpımlarından oluşur. Bütün eski sayılar en çok $\beta$ bitse, dört tanesinin çarpımı en çok $4 \beta$ bit, fark da en çok $4 \beta + 1$ bittir. Demek ki sınır her pivotta $\beta$'dan $4 \beta + 1$'e gider. $k$ pivottan sonra $4^k \ell + (4^k - 1)/3$ olur ve bu, $k$'ye göre üsteldir.

@fig:gopt-squaring içindeki uzunluklar 5, 11, 32, 113, 437, 1741, 6955 ve 27 809'dur. Üçüncü pivottan başlayarak oranlar 3.5, 3.87, 3.98, 3.99 ve 4.00'dır. Demek ki sınır, olanı iyi betimler.

Aynı matris için @thm:gopt-gauss, @eq:gopt-det-size, $r = 8$ ve $B = 9$ ile birlikte, pay için en çok $8 \log_2 72 + 3 < 53$ bit verir, payda için de aynısını. Demek ki en sade biçimdeki bir eleman için 106 bit yeterlidir. Çalışma 37 bit gerektirir.
:::

::: solution exr:gopt-value-table
Değerlerin toplamı 9'dur. Boş bir yer $\infty$ demektir.

| $i$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | | | | | | | | | |
| 1 | 0 | | | 4 | | | | | | |
| 2 | 0 | | 3 | 4 | | 7 | | | | |
| 3 | 0 | | 3 | 4 | 6 | 7 | 9 | 10 | | 13 |

Son satırda, ağırlığı en çok 9 olan en büyük değer 6'dır. Geriye yürüyün: $L(3, 6) \ne L(2, 6)$, dolayısıyla 3 numaralı öğe kümededir ve 2 değeri kalır. $L(2, 2) \ne L(1, 2)$, dolayısıyla 2 numaralı öğe kümededir ve hiçbir şey kalmaz. 2 ve 3 numaralı öğelerin toplam değeri 6, toplam ağırlığı 9'dur.
:::

::: solution exr:gopt-greedy-knapsack
Bütün öğeler sığıyorsa bütün öğelerin kümesi optimaldir. Aksi hâlde $g$, $j$'den önceki öğelerin değeri olsun. Öğelerin parçalarına izin verin. O zaman en iyi değere, $j$'den önceki öğeler ve $j$ öğesinin bir parçası ile ulaşılır (@prop:grd-fractional-knapsack). Demek ki bu değer en çok $g + v_j$'dir. Bu, problemin bir gevşetmesidir, dolayısıyla $\operatorname{opt} \le g + v_j \le 2 \max(g, v_j)$. $w_j \le W$ olduğundan iki küme de olurludur ve algoritma, değeri $\max(g, v_j)$ olan bir küme döndürür.

Beş öğe için oranlar 5.14, 5.75, 4.83, 4.67 ve 5.125'tir. Demek ki sıra 2, 1, 5, 3, 4'tür. 2 ve 1 numaralı öğeler sığar; toplam değerleri 59, toplam ağırlıkları 11'dir. 5 numaralı öğe artık sığmaz ve değeri 41'dir. Algoritma, değeri 59 olan 1 ve 2 numaralı öğeleri döndürür; bu, 78'in $\%76$'sıdır.
:::

::: solution exr:gopt-bareiss
$i, j > k$ için $D^{(k)}_{ij}$, $A$'nın $1, \dots, k, i$ satırlarının ve $1, \dots, k, j$ sütunlarının determinantı olsun. Bu bir tam sayıdır; $D^{(0)}_{ij} = a_{ij}$, $D^{(k-1)}_{kk} = d_k$ ve $D^{(n-1)}_{nn} = \det A$'dır. Demek ki bütün $k$'ler için $a^{(k)}_{ij} = D^{(k)}_{ij}$ olduğunu ispatlamak yeterlidir.

$x^{(k)}_{ij}$, satır değişimi olmayan bilinen yok etmenin elemanları olsun. @eq:gopt-entry gereğince $x^{(k)}_{ij} = D^{(k)}_{ij} / d_k$'dir. Özel olarak $k < n$ için $k$. pivot $x^{(k-1)}_{kk} = d_k / d_{k-1} \ne 0$'dır, dolayısıyla hiçbir değişim gerekmez. Yok etmenin bir adımı şudur:
$$
x^{(k)}_{ij} = x^{(k-1)}_{ij} - \frac{x^{(k-1)}_{ik}\, x^{(k-1)}_{kj}}{x^{(k-1)}_{kk}} .
$$
$d_k = x^{(k-1)}_{kk}\, d_{k-1}$ ile çarpın ve $x^{(k-1)} = D^{(k-1)} / d_{k-1}$ koyun. Bu şunu verir:
$$
D^{(k)}_{ij} = d_{k-1} \bigl( x^{(k-1)}_{kk} x^{(k-1)}_{ij} - x^{(k-1)}_{ik} x^{(k-1)}_{kj} \bigr) = \frac{D^{(k-1)}_{kk} D^{(k-1)}_{ij} - D^{(k-1)}_{ik} D^{(k-1)}_{kj}}{d_{k-1}} .
$$
Demek ki $D^{(k)}$ sayılarının başlangıcı ve kuralı $a^{(k)}$ sayılarınınkilerle aynıdır ve $k$ üzerinden tümevarımla bunlar eşittir.

@ex:gopt-elimination matrisi için üç aşama şunlardır:
$$
\begin{pmatrix} 5 & 3 & -1 \\ 1 & 7 & 1 \\ 1 & -1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} 16 & 3 \\ -4 & 3 \end{pmatrix}, \qquad \begin{pmatrix} 12 \end{pmatrix} .
$$
İkinci aşama 2'ye böler, örneğin $(5 \cdot 7 - 1 \cdot 3)/2 = 16$. Sonuncusu $(16 \cdot 3 - (-4) \cdot 3)/5 = 12$, yani $A$'nın determinantıdır.
:::

::: solution exr:gopt-some-towns
*Algoritma.* $G$'nin bütün uzaklıklarını ve en kısa yollarını $O(n^3)$ adımda hesaplayın (@thm:gra-floyd-warshall). Maliyetleri uzaklıklar olan, $T$ üzerindeki tam çizgeyi alın. $k \ge 3$ için bunun en kısa bir turunu $O(2^k k^2)$ adımda bulun (@thm:dyp-held-karp). $k = 2$ için öbür köşeye giden ve geri dönen yolu alın. Her ayrıtın yerine $G$'de en kısa bir yol koyun.

*İspat.* Sonuç, $T$'den geçen, maliyeti turunki olan bir kapalı yürüyüştür. Şimdi $W$, $T$'nin bütün köşelerini ziyaret eden herhangi bir kapalı yürüyüş olsun ve bunlardan birinde başlasın. $W$'yi $T$'nin köşelerinin ilk ziyaretlerinde kesin. Her parça $T$'nin iki köşesi arasında bir yürüyüştür ve maliyeti en az bunların uzaklığıdır. Parçalar $T$'nin bir turunu verir, dolayısıyla $W$'nin maliyeti en az bu turunki kadar, dolayısıyla en az en kısa bir turunki kadardır. $k = 2$ için iki parçanın her birinin maliyeti en az uzaklıktır.

*Örnek.* Üç kasaba için yalnızca bir tur vardır. Uzunluğu $AF + FH + HA = 11 + 14 + 5 = 30$'dur. Bir kapalı yürüyüş, $6 + 5 + 5 + 5 + 4 + 5 = 30$ km ile A, C, F, C, B, H, A'dır.
:::

::: solution exr:gopt-small-values
Şemayı, $q(L) \ge \operatorname{opt} \ge 0$ olmak üzere, $\varepsilon = 1 / (q(L) + 1)$ ile çalıştırın. Döndürdüğü $F$ kümesinin maliyeti için şu geçerlidir:
$$
c(F) \ge \operatorname{opt} - \varepsilon \operatorname{opt} \ge \operatorname{opt} - \frac{q(L)}{q(L) + 1} > \operatorname{opt} - 1 .
$$
Hem $c(F)$ hem $\operatorname{opt}$ tam sayıdır ve $c(F) \le \operatorname{opt}$'tur, dolayısıyla $c(F) = \operatorname{opt}$. Süre $L$'nin ve $1/\varepsilon = q(L) + 1$'in bir polinomudur, dolayısıyla $L$'nin bir polinomudur.

En büyük bağımsız küme için bütün maliyetler 1'dir ve $\operatorname{opt}$ en çok köşelerin sayısıdır, o da en çok $L$'dir. Boş küme olurludur. Demek ki tam polinom zamanlı bir şema bu problemi polinom zamanda çözerdi. Problem NP-zordur (@prop:ckl-independent-set), dolayısıyla P ile NP eşit olmadıkça böyle bir şema yoktur.
:::

::: solution exr:gopt-three-families
1. $\mathcal{F}_1$ ve $\mathcal{F}_2$ için her köşeden çıkan ya da her köşeye giren yayları sayın. $\mathcal{F}_3$ için yönsüz çizgede bir döngü arayın; burada aynı iki köşe arasındaki iki yay bir döngüdür. Yayları silerseniz hiçbir sayı artmaz ve hiçbir döngü ortaya çıkmaz. Demek ki bir üyenin bütün alt kümeleri üyedir.
2. $\mathcal{F}_1$ için yaylardan sırayla geçin ve ilk köşesinin henüz yayı yoksa yayı alın. Sonuçta, çıkan bir yayı olan her köşe için bir yay vardır ve hiçbir üyede daha fazlası yoktur. $\mathcal{F}_3$ için açgözlü algoritma, eşit maliyetli Kruskal algoritmasındaki gibi, en büyük bir orman bulur.
3. Yönler olmadan $\mathcal{F}_3$'ün bir üyesi bir ormandır. $\mathcal{F}_1 \cap \mathcal{F}_2$'de bir köşenin en çok iki yayı vardır, biri giren, biri çıkan. Her köşesinin en çok iki ayrıtı olan bir ağaç bir yoldur. Her iç köşede bir yay girer ve öbürü çıkar, dolayısıyla yol yönlüdür. $n$ köşeli ve $r$ ağaçlı bir ormanın $n - r$ ayrıtı vardır. Demek ki küme ancak ve ancak bütün köşelerden geçen bir yönlü yolsa $n - 1$ yaylıdır.
4. $D$'nin $n \ge 2$ köşesi olsun ve bir köşeden kendisine giden bütün yayları silin. Bir $s$ köşesi seçin. Yerine iki köşe koyun: $s'$, $s$'den çıkan bütün yayları, $s''$ ise $s$'ye giren bütün yayları alsın. Yeni $D'$ çizgesinin $n + 1$ köşesi vardır. $D$'nin bir Hamilton döngüsü, $s'$'den $s''$'ye giden ve $D'$'nün bütün köşelerinden geçen bir yönlü yola dönüşür. Tersine, $P$, $D'$'nün bütün köşelerinden geçen bir yönlü yol olsun. $s'$'ye hiçbir yay girmez, dolayısıyla $P$ orada başlar ve $s''$'den hiçbir yay çıkmaz, dolayısıyla $P$ orada biter. $s'$ ile $s''$'yi yeniden birleştirin; $P$, $D$'nin bir Hamilton döngüsüne dönüşür. Madde 3 gereğince böyle bir yol, $(n + 1) - 1$ yaylı ortak bir üyedir.
5. En büyük bir ortak üye için polinom zamanlı bir algoritma madde 4'teki soruyu cevaplardı, dolayısıyla $D$'nin bir Hamilton döngüsü olup olmadığına karar verirdi. Bu problem NP-zordur. Üç ailenin her biri bir matroiddir (@def:grd-matroid). Bölüm 8, iki matroid için durumun farklı olduğunu gösterir: ikisinin en büyük bir ortak üyesi için polinom zamanlı bir algoritma vardır.
:::

::: solution exr:gopt-own-map
Her haritanın kendi cevapları vardır. Karşılaştırabileceğiniz bir tanesi şudur: DG yolu olmadan @fig:gopt-opening içindeki harita. Program şu değerleri bulur.

| Soru | Değer | Bir optimal çözüm |
| --- | --- | --- |
| A'dan G'ye rota | 17 | A, C, F, G |
| ağ | 33 | BE, BH, DE, AB, BC, CF, FG |
| çiftler | 20 | AB, CD, EH, FG |
| tur | 50 | A, B, C, F, G, D, E, H |
| bölme | 44 | bir tarafta C, E, G, H |

G kasabasının artık yalnızca bir yolu vardır, dolayısıyla tur G'den D'ye 16 uzaklığını kullanır ve 12 artar. Rota ve ağ için elle bulduğunuz cevaplar muhtemelen kesindir, çünkü @sec:gopt-opening kısmındaki gibi bir alt sınır ispatlayabilirsiniz. Tur ve bölme için böyle bir ispatınız yoktur ve hatalar gizli kalır.
:::

::: solution exr:gopt-lean-cover
```lean
import Mathlib

variable {V : Type*} {G : SimpleGraph V} {M : G.Subgraph}

/-- The vertices of a matching are at most twice as many as the vertices of a cover. -/
theorem card_verts_le [DecidableEq V] (hM : M.IsMatching) {C : Finset V}
    (hC : G.IsVertexCover C) : M.verts.ncard ≤ 2 * C.card := by
  have h1 : ∀ v ∈ M.verts, ∃ w, M.Adj v w ∧ ∀ y, M.Adj v y → y = w := fun v hv => hM hv
  choose! p hp using h1 -- `p v` is the partner of `v`
  have hsub : M.verts ⊆ ↑(C ∪ C.image p) := by
    intro v hv
    have hvw : M.Adj v (p v) := (hp v hv).1
    rcases hC (M.adj_sub hvw) with h | h
    · simpa using Or.inl h
    · have hv' : v = p (p v) := (hp _ (M.edge_vert hvw.symm)).2 v hvw.symm
      simpa using Or.inr ⟨p v, h, hv'.symm⟩
  calc M.verts.ncard ≤ (C ∪ C.image p).card := by
        rw [← Set.ncard_coe_finset]
        exact Set.ncard_le_ncard hsub (Finset.finite_toSet _)
    _ ≤ C.card + (C.image p).card := Finset.card_union_le _ _
    _ ≤ 2 * C.card := by have := Finset.card_image_le (s := C) (f := p); omega

/-- If no larger matching contains `M`, then the vertices of `M` are a cover. -/
theorem isVertexCover_verts (hM : M.IsMatching)
    (hmax : ∀ N : G.Subgraph, N.IsMatching → M ≤ N → N = M) : G.IsVertexCover M.verts := by
  intro u v huv
  by_contra! h
  have hN : (M ⊔ G.subgraphOfAdj huv).IsMatching := by
    refine hM.sup (.subgraphOfAdj huv) ?_
    rw [hM.support_eq_verts, (SimpleGraph.Subgraph.IsMatching.subgraphOfAdj huv).support_eq_verts]
    simp [Set.disjoint_right, h.1, h.2]
  have hu : u ∈ (M ⊔ G.subgraphOfAdj huv).verts := by simp
  rw [hmax _ hN le_sup_left] at hu
  exact h.1 hu
```
Birinci teorem, $M$'nin her köşesini, köşe $C$'deyse kendisine, değilse eşine gönderir; o zaman eşi $C$'dedir. Demek ki $M$'nin köşeleri, $C$ ile $C$'nin eşlerinin birleşimindedir ve bunlar en çok $2 \lvert C \rvert$ köşedir. İkinci teoremde, $M$'de ucu olmayan bir ayrıt daha büyük `M ⊔ G.subgraphOfAdj huv` eşlemesini verir. İkisi birlikte şunu söyler: maksimal bir eşlemenin köşeleri bir örtüdür ve hiçbir örtünün köşe sayısı bunun yarısından az değildir.
:::
