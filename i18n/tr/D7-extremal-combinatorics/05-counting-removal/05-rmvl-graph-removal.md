---
title: Her çizge için sayma ve çıkarma
source: content/D7-extremal-combinatorics/05-counting-removal/05-rmvl-graph-removal.md
source_hash: "85649aeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $H$ herhangi bir çizge olsun; onu sabit tutalım. Köşeleri $1, \dots, h$ olsun. $H$'yi düzenli ikililerde bulmak, kopyalarını saymak ve bu kopyaları yok etmek istiyoruz. İlk lemma bir kopya bulur ve dereceleri küçük olduğu sürece $H$ büyük olsa bile işe yarar.

## Bir kopya bulmak

::: lemma lem:rmvl-embedding (Gömme lemması)
$H$, köşeleri $1, \dots, h$ ve en büyük derecesi $\Delta \ge 1$ olan bir çizge olsun. $0 < \varepsilon < d \le 1$ olsun ve şu koşul sağlansın:
$$ (d - \varepsilon)^{\Delta} \ge 2 \Delta \varepsilon . $$ {#eq:rmvl-embedding-condition}
$V_1, \dots, V_h$, bir $G$ çizgesinin köşelerinden oluşan, birbirinden farklı olmaları gerekmeyen kümeler olsun. $H$'nin her $ij$ ayrıtı için $(V_i, V_j)$ ikilisi $\varepsilon$-düzenli ve yoğunluğu en az $d$ olsun. Her $i$ için $\lvert V_i \rvert \ge \frac{h}{\Delta \varepsilon}$ ise öyle $h$ farklı $x_i \in V_i$ köşesi vardır ki $x_i x_j$, $H$'nin her $ij$ ayrıtı için $G$'nin bir ayrıtıdır.
:::

Bu lemmaya **gömme lemması** (embedding lemma) denir. $x_1, x_2, \dots, x_h$ köşelerini birbiri ardına seçeriz. $H$'nin henüz görüntüsü olmayan her $j$ köşesi için bir $C_j \subseteq V_j$ *adaylar* kümesi tutarız. Adaylar, o ana kadar seçilmiş ve $ij \in E(H)$ koşulunu sağlayan bütün $x_i$ köşelerine komşu olan köşelerdir. Her seçim bu kümelerin bazılarını küçültür ve seçimi hiçbir küme fazla küçülmeyecek şekilde yaparız. @fig:rmvl-embedding bir 4-döngü için adayları gösteriyor.

::: figure fig:rmvl-embedding {fig=d7-rmvl-embedding width=1}
Köşeleri 1, 2, 3, 4 olan 4-döngü yerleştirilirken aday kümeleri. Her panelde dört küme, $V_1, \dots, V_4$ vardır ve bir kümenin boyalı kısmı adaylarını gösterir. (a) $x_1$ seçildikten sonra $V_2$ ve $V_4$ içindeki adaylar $x_1$'in komşularıdır. (b) $x_2$'nin seçimi $V_3$ içindeki adayları azaltır. (c) $x_3$'ün seçimi $V_4$ içindeki adayları yarıya indirir; bu adaylar $x_1$'e ve $x_3$'e komşu olmalıdır. Orada kalan herhangi bir köşe $x_4$ olabilir.
:::

::: proof
Başlangıçta $C_j = V_j$'dir. $x_i$ seçildiğinde $i$'nin her $j > i$ komşusu yeni $C_j \cap N(x_i)$ kümesini alır. Şu özelliği koruruz:
$$ \lvert C_j \rvert \ge (d - \varepsilon)^{s_j} \lvert V_j \rvert , $$ {#eq:rmvl-candidates}
burada $s_j$, $j$'nin görüntüsü seçilmiş olan komşularının sayısıdır. $s_j \le \Delta$ ve $0 < d - \varepsilon < 1$ olduğu için @eq:rmvl-embedding-condition koşulu her an $\lvert C_j \rvert \ge 2 \Delta \varepsilon \lvert V_j \rvert$ verir.

$x_1, \dots, x_{i-1}$ köşelerinin seçilmiş olduğunu varsayalım. $j > i$, $i$'nin bir komşusu olsun. $C_j$ kümesinin en az $\varepsilon \lvert V_j \rvert$ köşesi vardır. Bu yüzden @lem:szrl-degrees gereğince $V_i$'nin $\varepsilon \lvert V_i \rvert$ sayısından az sayıda köşesinin $C_j$ içinde $(d - \varepsilon) \lvert C_j \rvert$ sayısından az komşusu vardır. Böyle en çok $\Delta$ tane $j$ vardır. Bu yüzden $\Delta \varepsilon \lvert V_i \rvert$ sayısından az sayıda $V_i$ köşesi en az bir $j$ için kötüdür. Ayrıca $x_1, \dots, x_{i-1}$ köşelerini yeniden kullanmamalıyız. $C_i$ kümesinde kötü olmayan ve kullanılmamış olan köşelerin sayısı hâlâ şundan fazladır:
$$ 2 \Delta \varepsilon \lvert V_i \rvert - \Delta \varepsilon \lvert V_i \rvert - (h - 1) \ge h - (h - 1) = 1 $$
$x_i$'yi bu köşelerin arasından seçelim. O zaman @eq:rmvl-candidates yeniden sağlanır. $x_i \in C_i$ köşesi, $j < i$ ve $ij \in E(H)$ olan bütün $x_j$ köşelerine komşudur.
:::

$V_i$ kümeleri eşit olabilir, örneğin $H$'nin komşu olmayan iki köşesi için. Böylece çok köşeli bir çizge az sayıda parçaya sığar. $d$, $\varepsilon$ ve $\Delta$ sabitken $h$ sayısı parçaların büyüklükleriyle orantılı olarak bile büyüyebilir.

## Kopyaları saymak

Gömme lemması bir kopya verir. Sıradaki teorem kopyaların sayısını üstten ve alttan verir.

::: theorem thm:rmvl-counting (Sayma lemması)
$H$, köşeleri $1, \dots, h$ olan bir çizge olsun, $\varepsilon > 0$ olsun ve $V_1, \dots, V_h$, bir $G$ çizgesinin köşelerinden oluşan, boş olmayan ve birbirinden farklı olmaları gerekmeyen kümeler olsun. $H$'nin her $ij$ ayrıtı için $(V_i, V_j)$ ikilisi $\varepsilon$-düzenli ve yoğunluğu $d_{ij}$ olsun. $H$'nin her $ij$ ayrıtı için $x_i x_j$, $G$'nin bir ayrıtı olacak şekildeki $(x_1, \dots, x_h) \in V_1 \times \dots \times V_h$ sıralı $h$-lilerinin sayısı $N$ olsun. O zaman
$$ \Bigl\lvert N - \prod_{ij \in E(H)} d_{ij} \cdot \prod_{i=1}^{h} \lvert V_i \rvert \Bigr\rvert \le \varepsilon \, e(H) \prod_{i=1}^{h} \lvert V_i \rvert . $$
:::

Bu teoreme **sayma lemması** (counting lemma) denir. Burada $x_i$ köşelerinin birbirinden farklı olması gerekmez. İspatın planı şudur: $H$'nin ayrıtlarının yerine birbiri ardına yoğunluklarını koyarız. Her değiştirme sayıyı en çok $\varepsilon \prod \lvert V_i \rvert$ kadar değiştirir.

::: proof
*Bir ikili.* $(A, B)$ ikilisi $\varepsilon$-düzenli ve yoğunluğu $d$ olsun. O zaman bütün $X \subseteq A$ ve $Y \subseteq B$ için
$$ \bigl\lvert e(X, Y) - d \lvert X \rvert \lvert Y \rvert \bigr\rvert \le \varepsilon \lvert A \rvert \lvert B \rvert . $$ {#eq:rmvl-one-pair}
$\lvert X \rvert \ge \varepsilon \lvert A \rvert$ ve $\lvert Y \rvert \ge \varepsilon \lvert B \rvert$ ise düzenlilik gereğince sol taraf en çok $\varepsilon \lvert X \rvert \lvert Y \rvert$ olur. İki kümeden biri daha küçükse $\lvert X \rvert \lvert Y \rvert \le \varepsilon \lvert A \rvert \lvert B \rvert$ olur. $e(X, Y)$ ve $d \lvert X \rvert \lvert Y \rvert$ sayılarının her ikisi de 0 ile $\lvert X \rvert \lvert Y \rvert$ arasındadır, bu yüzden farkları en çok $\varepsilon \lvert A \rvert \lvert B \rvert$ olur.

*Bir değiştirme.* $xy$, $G$'nin bir ayrıtıysa $E(x, y) = 1$, değilse $E(x, y) = 0$ yazalım. $e_1, \dots, e_m$, $H$'nin ayrıtları olsun ve bir $e_s = ij$ ayrıtı için $E_s(x) = E(x_i, x_j)$ ve $d_s = d_{ij}$ yazalım. $0 \le s \le m$ için şöyle tanımlayalım:
$$ N_s = \sum_{x \in V_1 \times \dots \times V_h} d_1 \cdots d_s \cdot E_{s+1}(x) \cdots E_m(x) . $$
O zaman $N_0 = N$ ve $N_m = \prod d_{ij} \prod \lvert V_i \rvert$ olur. $N_{s-1}$ ile $N_s$'yi karşılaştıralım. $e_s = ij$ olsun. Şu eşitlik vardır:
$$ N_{s-1} - N_s = \sum_x d_1 \cdots d_{s-1} \, \bigl( E(x_i, x_j) - d_{ij} \bigr) \, E_{s+1}(x) \cdots E_m(x) . $$
$x$'in, $x_i$ ve $x_j$ dışındaki bütün koordinatlarını sabit tutalım. $e_{s+1}, \dots, e_m$ ayrıtlarından hiçbiri $i$ ile $j$'nin ikisini birden içermez. Bu yüzden $E_{s+1} \cdots E_m$ çarpımı, her biri 0 ya da 1'e eşit olan, $x_i$ için bir çarpan ile $x_j$ için bir çarpanın ve bir sabitin çarpımıdır. Bu iki çarpan $X \subseteq V_i$ ve $Y \subseteq V_j$ kümeleri üzerinde 1'dir. Bu yüzden $x_i$ ve $x_j$ üzerinden toplam, $e(X, Y) - d_{ij} \lvert X \rvert \lvert Y \rvert$ ile 0 ve 1 arasındaki bir sayının çarpımıdır. @eq:rmvl-one-pair gereğince bu toplamın mutlak değeri en çok $\varepsilon \lvert V_i \rvert \lvert V_j \rvert$ olur. Öbür koordinatlar üzerinden toplam $\lvert N_{s-1} - N_s \rvert \le \varepsilon \prod \lvert V_i \rvert$ verir.

$s = 1, \dots, m$ üzerinden toplam teoremi ispatlar.
:::

::: example ex:rmvl-cycle-count (Bir ikilideki 4-döngüler)
$(A, B)$ ikilisi $\varepsilon$-düzenli ve yoğunluğu $d$ olsun. $H = C_4$ ile birlikte $V_1 = V_3 = A$ ve $V_2 = V_4 = B$ alalım. $x_1 = x_3$ ya da $x_2 = x_4$ olmasına izin verildiğinde, bir 4-döngüyü dolaşan $(x_1, x_2, x_3, x_4)$ dörtlülerinin sayısı $(d^4 - 4 \varepsilon) \lvert A \rvert^2 \lvert B \rvert^2$ ile $(d^4 + 4 \varepsilon) \lvert A \rvert^2 \lvert B \rvert^2$ arasındadır. $d = \frac{1}{2}$ ve $\varepsilon = \frac{1}{100}$ için bu, bütün dörtlülerin $0.0225$ katı ile $0.1025$ katı arasındadır.
:::

::: pitfall pit:rmvl-epsilon-small ($\varepsilon$ çarpıma göre küçük olmalıdır)
@thm:rmvl-counting içindeki alt sınır yalnızca $\varepsilon \, e(H)$ yoğunlukların çarpımından küçükse pozitiftir. Üç yoğunluğun her biri $\frac{2}{5}$ ve $\varepsilon = \frac{1}{20}$ ise bu sınır $0.064 - 0.15 < 0$ olur, oysa @lem:rmvl-triangle-counting hâlâ $0.038$ verir. Lemma hataları çarpar, teorem ise toplar. Bu yüzden $\varepsilon$, $d$ ve $H$'den sonra seçilir.
:::

## Çıkarma

::: theorem thm:rmvl-graph-removal (Çizge çıkarma lemması)
$H$, $h$ köşesi ve en az bir ayrıtı olan bir çizge olsun. Her $\varepsilon > 0$ için, yalnızca $H$ ve $\varepsilon$'a bağlı olan ve şu özelliği taşıyan bir $\delta > 0$ vardır. Bütün $n \ge 1$ sayıları için, $n$ köşeli olan ve $H$'nin en çok $\delta n^h$ kopyasını içeren her çizge, en çok $\varepsilon n^2$ ayrıt silinerek $H$ içermeyen bir çizgeye dönüştürülebilir.
:::

Bu teoreme **çizge çıkarma lemması** (graph removal lemma) denir. Üçgenler için bu, @thm:rmvl-triangle-removal ile verilen teoremdir. İspatın planı aynıdır. Yeni olan bir nokta vardır: $H$'nin bir kopyasının iki köşesi aynı parçada bulunabilir. Bu yüzden sayma lemması eşit $V_i$ kümeleriyle kullanılır ve bir köşenin iki kez kullanıldığı çokluları çıkarırız.

::: proof
$\varepsilon \le 1$ olduğunu varsayabiliriz. $m = e(H) \ge 1$ olsun ve $\eta$ sayısını şöyle tanımlayalım:
$$ \eta = \frac{\varepsilon^m}{2m} \le \frac{\varepsilon}{2} . $$
$M$, @lem:rmvl-cleaning içindeki sayının $\eta$ için değeri olsun. Şöyle tanımlayalım:
$$ \kappa = \frac{\varepsilon^m}{2 (2M)^h} , \qquad n_1 = \max\left( M, \left\lceil \frac{h^2}{\kappa} \right\rceil \right) , \qquad \delta = \min\left( \frac{\kappa}{4 \, h!}, \frac{1}{2 \, n_1^h} \right) . $$
$G$, $n$ köşeli ve $H$'nin en çok $\delta n^h$ kopyasını içeren bir çizge olsun. $n < n_1$ ise $\delta n^h < 1$ olur, bu yüzden $G$ çizgesi $H$ içermez.

$n \ge n_1$ olsun. @lem:rmvl-cleaning ile verilen bölüntüyü ve $G'$ çizgesini $\eta$ ve $\rho = \varepsilon$ için alalım. En çok $(\eta + \frac{\varepsilon}{2}) n^2 \le \varepsilon n^2$ ayrıt silinir. $G'$ çizgesinin $H$'nin köşeleri $y_1, \dots, y_h$ olan bir kopyasını içerdiğini varsayalım ve $U_i$, $y_i$'yi içeren parça olsun. $H$'nin her $ij$ ayrıtı için $(U_i, U_j)$ ikilisi $G$ içinde $\eta$-düzenlidir ve yoğunluğu en az $\varepsilon$'dur. @thm:rmvl-counting gereğince $U_1 \times \dots \times U_h$ içinde $H$'nin bütün ayrıtlarını taşıyan çokluların sayısı en az şu kadardır:
$$ (\varepsilon^m - m \eta) \prod_{i=1}^{h} \lvert U_i \rvert \ge \frac{\varepsilon^m}{2} \left( \frac{n}{2M} \right)^h = \kappa n^h . $$
En çok $\binom{h}{2} n^{h-1}$ çoklu bir köşeyi iki kez kullanır. $n \ge \frac{h^2}{\kappa}$ için bu sayı en çok $\frac{\kappa}{2} n^h$ olur. Bu yüzden en az $\frac{\kappa}{2} n^h$ çoklunun köşeleri birbirinden farklıdır ve bunların her biri $H$'nin $G$ içinde bir kopyasını verir. Bir kopyanın $h$ köşesi vardır, bu yüzden kopya en çok $h!$ çokludan gelir. Bu yüzden $G$, $H$'nin en az $\frac{\kappa}{2 h!} n^h > \delta n^h$ kopyasını içerir, bu bir çelişkidir. Demek ki $G'$ çizgesi $H$ içermez.
:::

$H$ iki parçalıysa teorem kolaydır: $H$'nin az sayıda kopyasını içeren bir çizgenin aşırı doygunluk gereğince (@thm:esst-supersaturation) en çok $\varepsilon n^2$ ayrıtı vardır ve bunların hepsini sileriz. Teoremin gücü, kromatik sayısı daha büyük olan çizgelerde görülür.

::: pitfall pit:rmvl-deletion (Silme yeni kopya oluşturmaz)
$H$ içermeyen bir çizgenin alt çizgesi de $H$ içermez. Bu yüzden ispatta bir ayrıt sildiğimizde hiçbir zaman yeni kopya oluşturmayız. Bu, üretilmiş kopyalar için yanlıştır: bir tam çizgeden bir ayrıt silersek 3 köşeli bir üretilmiş yol elde ederiz. @sec:rmvl-testing kısmındaki, üretilmiş alt çizgeler için çıkarma lemması daha zor bir ispat gerektirir.
:::

::: check chk:rmvl-graph-removal
1. @lem:rmvl-embedding içinde $H = K_3$ ve $d = \frac{1}{2}$ olsun. $\varepsilon = \frac{1}{20}$ yeterince küçük müdür? $\varepsilon = \frac{1}{10}$ yeterince küçük müdür?
2. @thm:rmvl-counting ile verilen teoremi tek bir ayrıtı olan bir $H$ çizgesine uygulayın. Teorem ne söyler ve en iyi sınır nedir?
3. Birbirinden farklı köşelerden oluşan kaç çoklu $C_4$'ün aynı kopyasını verir?
:::
