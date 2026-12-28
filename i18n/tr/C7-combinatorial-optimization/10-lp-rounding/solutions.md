---
title: "Çözümler"
source: content/C7-combinatorial-optimization/10-lp-rounding/solutions.md
source_hash: "297588bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lpro-opening
1. b mahallesi 1 ve 3 numaralı yerlere yakındır ve $\frac23 + \frac13 = 1$'dir. g mahallesi 6 ve 7'ye yakındır ve $\frac12 + \frac12 = 1$'dir. 4 numaralı yer c ve d'den $\frac13 + \frac23 = 1$, 7 numaralı yer e ve g'den $\frac12 + \frac12 = 1$ alır.
2. a, b, c, d mahalleleri iki gerçek istasyon gerektirir, örneğin 1 ve 2 numaralı yerlerde, çünkü hiçbir yer dördüne birden yakın değildir. e, f, g mahalleleri programda $\frac32$, gerçekte iki istasyon gerektirir.
3. Şimdi a'nın yalnızca 2, b'nin yalnızca 3, c'nin yalnızca 4 numaralı yeri vardır. Demek ki $x_2 = x_3 = x_4 = 1$'dir ve değer $3 + \frac32 = \frac92$'dir.
4. En az 10 ve en çok 12'dir.
:::

::: answer chk:lpro-half-integral
1. Ortadaki köşe 1, iki uç 0 alır. Değer 1'dir ve bu optimaldir, çünkü tek bir ayrıt bile 1 toplamını gerektirir. $S$ kümesinde yalnızca ortadaki köşe vardır.
2. $L = 4$'tür. Merkezde 0, yapraklarda 1 olan çözümün değeri budur ve bu bir örtüdür. Ayrıtlar 1, 1 ve 2 ödeyebilir; $4 \le 5$ olduğundan merkezde buna izin verilir. Demek ki hiçbir çözüm daha ucuz değildir.
3. $L = 2$'dir; ağırlığı 1 olan iki köşede 1, üçüncüsünde 0 vardır. Bu optimaldir: üçüncü köşenin değeri $t \le 1$ ise iki ucuz köşenin her biri en az $1 - t$ gerektirir ve değer en az $2(1 - t) + 5t \ge 2$'dir. $S$ kümesinde iki ucuz köşe vardır ve $S$ bir en iyi örtüdür.
:::

::: answer chk:lpro-set-cover
1. Elemanlar ayrıtlardır ve bir köşenin kümesi bu köşedeki ayrıtları içerir. $f = 2$'dir ve $k$ en büyük derecedir. Derece 3 ise açgözlü algoritmanın oranı $H_3 = \frac{11}{6}$'dır ve bu 2'den iyidir.
2. Büyük kümenin eleman başına maliyeti şimdi $\frac{59}{5} = 11.8 < 12$'dir. Açgözlü algoritma onu alır ve bu optimaldir.
3. Oran $H_2 = \frac32$'dir. Eşit maliyetler için, iki elemanlı kümelerin çizgesinde bir en büyük eşleme, sonra örtülmemiş her eleman için bir küme daha alın. Bu bir en küçük ayrıt örtüsüdür.
:::

::: answer chk:lpro-random
1. $x$ doğruysa ağırlık $2 + 1 = 3$'tür. Optimum 3'tür, çünkü $x$ ve $\neg x$ hiçbir zaman ikisi birden doğru değildir. Hilesiz paranın değeri $1 + \frac12 + \frac34 = \frac94$'tür. İlk iki tümce programda en çok $2 y_1 + (1 - y_1) \le 2$ verir, dolayısıyla $L = 3$'tür.
2. Doğru tümcelerin beklenen sayısı $7 \cdot \frac78 > 6$'dır. Demek ki bazı doğruluk değerleri 6'dan çok tümceyi sağlar ve bunlar yedisinin tamamıdır.
3. Oran, bütün ağırlıkların toplamına göre de, $1 - \frac14 = \frac34$'tür.
:::

::: answer chk:lpro-primal-dual
1. cd yolu 2 öder ve c'nin bedeli ödenir. ad yolu 3 öder ve a ile d'nin bedeli ödenir. ab ve bc yollarının zaten bir nöbetçisi vardır. $\{a, c, d\}$ örtüsünün maliyeti 10, dual değer 5'tir. Son adım d'den geriye gider ve onu çıkarır. Kalan $\{a, c\}$'nin maliyeti 5'tir ve o optimaldir.
2. Ayrıtlar 1, 1 ve 2 öder ve her yaprağın bedeli ödenir. Merkez 5'in yalnızca 4'ünü almıştır. Yapraklardan oluşan örtünün maliyeti 4'tür ve bu, dual değerdir. Demek ki örtü optimaldir ve bu çalışmanın oranı 1'dir.
3. Yöntem iki ayrıttan birini alır. O zaman öbürünün iki ucu da bileşendedir. Sonraki hiçbir $\delta(U)$'da değildir ve hiçbir zaman alınmaz.
:::

::: answer chk:lpro-steiner
1. A, B, D, G kasabaları etkindir. Uzunluğu 4 olan DG yolunun bedeli 2 anında ödenir ve D ile G durur. AB yolunun bedeli $\frac52$ anında ödenir. Maliyet $4 + 5 = 9$, dual değer $2 + 2 + \frac52 + \frac52 = 9$'dur. Demek ki orman optimaldir.
2. Kümeler, her birinden bir yol geçen $\{A\}$ ve $\{G\}$ ile her birinden iki yol geçen $\{C\}$ ve $\{F\}$'dir.
3. Bütün olaylar 0 anındadır. Algoritma maliyeti 0 olan bir Steiner ormanı ve $y = 0$ döndürür. İkisi de optimaldir.
:::

::: answer chk:lpro-facility
1. 3 ve 2 numaralı yerler açıktır. Açma maliyetleri 6, yollar $1 + 3 + 5 + 2 + 5 + 4 = 20$ eder. 26 olan maliyet dual değerdir, dolayısıyla plan optimaldir.
2. İki açık yerin ortak ödeyeni yoktur ve bedeli ödenmiş olup kapalı kalan her yer, açık bir yerle çakışır. Sıranın rolü yoktur: bu iki özelliği taşıyan her $O$ kümesi iş görür.
3. 5 numaralı dükkândan 3 numaralı yere, 1 numaralı dükkâna ve 1 numaralı yere giden dolambacın uzunluğu 9'dur ve $100 > 9$'dur. Demek ki @eq:lpro-detour yanlıştır ve problem metrik değildir.
:::

::: answer chk:lpro-corner
1. 2 numaralı iş 1 numaralı makineye, 4 numaralı iş 2 numaralı makineye gider. Yükler $4 + 2 + 6 = 12$ ve 5'tir. Tamamlanma süresi yine 12'dir.
2. En çok 3 iş bölünmüştür, dolayısıyla en az 97'si bütündür.
3. $T^* = 5$'tir, çünkü $T < 5$ için $p_{ij} \le T$ olan hiçbir ikili yoktur.
4. Eşleme bir makineye bir iş daha verir. Kural olmasaydı bu iş bu makinede $T$'den uzun sürebilirdi.
:::

::: answer chk:lpro-computing
1. Teorem, tutulan $F'$ kümesi hakkındadır. Satın alınan bütün ayrıtların $F$ kümesi için hiçbir şey söylemez.
2. Optimum en az 300, en çok 540'tır.
3. Steiner ağacı problemi, Steiner ormanı probleminin özel bir durumudur. Ormanlar için oranı belli olan bir algoritmanın ağaçlar için de bu oranı vardır.
:::

## Alıştırmalar

::: solution exr:lpro-complete
Değer $\frac n2$'dir. Her yerde $\frac12$ olan vektör olurludur ve değeri budur. Alt sınır için $\frac{n(n-1)}{2}$ ayrıtın hepsinin eşitsizliklerini toplayın. Her köşe $n - 1$ ayrıttadır, dolayısıyla $(n - 1) \sum_v x_v \ge \frac{n(n-1)}{2}$'dir.

Bir kümede iki köşe eksikse aralarındaki ayrıt örtülmemiştir. Demek ki bir örtünün en az $n - 1$ köşesi vardır ve $n - 1$ köşeli her küme bir örtüdür. Oran $\operatorname{opt} / L = 2 - \frac2n$'dir. Bütün çizgeler için $w(S) \le \rho L$ olduğunu gösteren bir ispat her $n$ için $\rho \ge 2 - \frac2n$, dolayısıyla $\rho \ge 2$ gerektirir.
:::

::: solution exr:lpro-five-sets
Başlangıçta yeni eleman başına maliyetler $1$, $1$, $\frac34$, $\frac32$ ve $1$'dir. Açgözlü algoritma $\{1,2,4,5\}$'i alır ve bu elemanların fiyatı $\frac34$'tür. 3 ve 6 elemanları kalır. $\{1,2,3\}$, $\{4,5,6\}$, $\{3,6\}$ ve $\{6\}$ kümeleri için maliyetler şimdi 3, 3, $\frac32$ ve 1'dir. Açgözlü algoritma, 6 elemanı için 1 fiyatıyla $\{6\}$'yı alır. 3 elemanı için 3 öder. Maliyet $3 + 1 + 3 = 7$'dir.

$\{1,2,3\}$ ve $\{4,5,6\}$ kümelerinin maliyeti 6'dır. İspat için $y = (1, 0, 2, 1, 1, 1)$ alın. Beş küme $1 + 0 + 2 = 3$, $1 + 1 + 1 = 3$, $1 + 0 + 1 + 1 = 3$, $2 + 1 = 3$ ve $1$ alır. Demek ki $y$, değeri 6 olan olurlu bir dual çözümdür ve hiçbir örtü daha ucuz değildir.
:::

::: solution exr:lpro-three-literals
1. Her tümce $\frac78$ olasılıkla doğrudur. Demek ki beklenen ağırlık toplam ağırlığın $\frac78$'idir ve oran beklenen değerde $\frac78$'dir.
2. $m < 8$ olsun. Yanlış tümcelerin beklenen sayısı $\frac m8 < 1$'dir. Demek ki bazı doğruluk değerleri hiçbir tümceyi yanlış yapmaz. Örnek için üç değişken ve her değişkeni, $\neg$ ile ya da $\neg$ olmadan, bir kez içeren sekiz tümcenin hepsini alın. Doğruluk değerlerinin her seçimi bu tümcelerin tam olarak birini yanlış yapar.
:::

::: solution exr:lpro-steiner-cheaper
Her yaprak tek ayrıtına muhtaçtır, dolayısıyla yıldız, $n$ maliyetiyle en ucuz Steiner ağacıdır. Yaprakların metrik kapanıştaki bir kapsayan ağacının, maliyeti 2 olan $n - 1$ ayrıtı vardır. Maliyeti $2n - 2$'dir, yani $2 - \frac2n$ katıdır. $n = 2$ için ikisi eşittir. $n \ge 3$ için, kimsenin merkeze bağlanması gerekmediği hâlde merkez tasarruf sağlar.
:::

::: solution exr:lpro-set-round
$e$ bir eleman olsun. En çok $f$ kümededir ve bunların $x_i$ sayılarının toplamı en az 1'dir. Demek ki biri en az $\frac1f$'dir ve bu küme seçilir. Seçilen kümeler bir örtüdür. Seçilen her küme için $1 \le f x_i$ ve $c_i \ge 0$'dır. Demek ki maliyet en çok $\sum_i c_i f x_i = f \sum_i c_i x_i = f L$'dir.

İlk kısım her olurlu $x$ için doğrudur. Yalnızca son eşitlik $x$'in optimal olmasını gerektirir.

Örnek için bir eleman ve hepsi onu içeren, her birinin maliyeti 1 olan $f$ küme alın. Değer $L = 1$'dir ve bütün $i$'ler için $x_i = \frac1f$ bir optimal çözümdür. Yuvarlama $f$ kümenin hepsini alır.
:::

::: solution exr:lpro-set-coins
1. Paralar bağımsızdır. $1 - t \le e^{-t}$ ile, $e$'yi içeren hiçbir kümenin seçilmeme olasılığı şudur:
$$ \prod_{i \, : \, e \in S_i} (1 - x_i) \le \exp \Bigl( - \sum_{i \, : \, e \in S_i} x_i \Bigr) \le \frac1e . $$
2. Son adım sayesinde sonuç bir örtüdür. Bir turda beklenen maliyet $\sum_i c_i x_i = L$'dir. Demek ki $t$ turun beklenen maliyeti en çok $t L$'dir. $t$ bağımsız turdan sonra bir eleman en çok $e^{-t} \le \frac1n$ olasılıkla örtülmemiştir.

$e$ bir eleman ve $c(e)$ onu içeren bir en ucuz kümenin maliyeti olsun. O zaman $c(e) \le \sum_{i : e \in S_i} c(e) x_i \le \sum_{i : e \in S_i} c_i x_i \le L$'dir. Demek ki son adımın beklenen maliyeti en çok $\sum_e \frac1n c(e) \le n \cdot \frac1n \cdot L = L$'dir. Birlikte bu en çok $(\lceil \ln n \rceil + 1) L$'dir.
:::

::: solution exr:lpro-minimal-cover
1. Her adımdan sonra küme bir örtüdür. $v$ kalan bir köşe olsun. $v$'ye baktığımızda kalanlar örtü değildi. Demek ki $u$'su kümede olmayan bir $uv$ ayrıtı vardı. Küme sonradan yalnızca küçülür. Demek ki sonunda $u$ hâlâ $C'$'de değildir ve $uv$ ayrıtı $v$'yi gerektirir. O hâlde $C'$'den hiçbir köşe çıkarılamaz. Ağırlıklar en az 0'dır, dolayısıyla $w(C') \le w(C) \le 2 \sum_e y_e$'dir.
2. 1 ağırlıklarıyla $K_n$'yi alın. Her örtünün en az $n - 1$ köşesi vardır, dolayısıyla $w(C') \ge n - 1$'dir. Her olurlu $y$ için bütün köşeler üzerinden toplam $2 \sum_e y_e = \sum_v \sum_{e \in \delta(v)} y_e \le n$ verir. Demek ki $w(C') \ge \bigl( 2 - \frac2n \bigr) \sum_e y_e$'dir. Bir $\rho$ çarpanı bütün çizgeler için doğruysa bütün $n$'ler için $\rho \ge 2 - \frac2n$ ve $\rho \ge 2$'dir.
:::

::: solution exr:lpro-double-tree
$T$, $R$ için bir en ucuz Steiner ağacı olsun. $T$'de derinlik öncelikli arama her ayrıt boyunca bir kez ileri, bir kez geri gider. Bu, $T$'nin bütün köşelerini ziyaret eden, maliyeti $2c(T)$ olan kapalı bir yürüyüştür. $R$'nin her köşesi için ilk ziyaretini işaretleyin. $k$ işaret, kapalı yürüyüşü $k$ parçaya keser. En pahalı parçanın maliyeti en az $\frac{2 c(T)}{k}$'dir. Onu çıkarın. Öbür $k - 1$ parça $R$'nin köşelerini birbiri ardına bağlar ve maliyetleri en çok $\bigl( 2 - \frac2k \bigr) c(T)$'dir.

Her parça $R$'nin iki köşesi arasında bir yürüyüştür, dolayısıyla en az metrik kapanışta aralarındaki ayrıt kadar pahalıdır. Demek ki metrik kapanışta $R$'nin bütün köşelerinden geçen, maliyeti en çok bu kadar olan bir yol vardır. Bu yol $R$'nin bir kapsayan ağacıdır ve bir en ucuz kapsayan ağaç daha pahalı değildir. Ayrıtlarının yerine en kısa yolları koyarsak $R$'yi içeren bağlantılı bir ayrıt kümesi elde ederiz. Maliyet yükselmez, çünkü $G$'nin iki yolda geçen bir ayrıtının bedeli yalnızca bir kez ödenir.
:::

::: solution exr:lpro-tight-forest
Başlangıçta $k$ terminal etkin, merkez edilgendir. Döngünün bir ayrıtının bedeli, iki taraftan, $m$ anında ödenir. Merkeze giden bir ayrıt bir taraftan para alır ve bedeli $m + 1$ anında ödenirdi. Demek ki $m$ anında döngünün bütün ayrıtlarının bedeli ödenmiştir ve algoritma, hepsi aynı anda olmak üzere, bunların $k - 1$'ini alır. O zaman bütün terminaller bağlıdır. Ayrıtlar bütün terminallerden geçen bir yol oluşturur ve son adım hiçbir şey çıkarmaz. Maliyet $2m(k - 1)$'dir. $k$ hendeğin her birinin genişliği $m$'dir, dolayısıyla dual değer $km$'dir. Oran tam olarak $2 - \frac2k$'dir.

*Optimum.* Merkezin yıldızının maliyeti $k(m + 1)$'dir. $T$ herhangi bir Steiner ağacı olsun. Merkezi içermiyorsa döngünün en az $k - 1$ ayrıtını içerir ve maliyeti en az $2m(k - 1)$'dir. Şimdi $2m(k-1) - k(m+1) = m(k - 2) - k \ge 3(k - 2) - k = 2k - 6 \ge 0$'dır. $T$ merkezi içeriyorsa $k + 1$ köşesi ve $k$ ayrıtı vardır ve $2m \ge m + 1$ olduğundan her birinin maliyeti en az $m + 1$'dir. Demek ki optimum $k(m + 1)$'dir.

Algoritmanın maliyetinin optimuma oranı $\frac{2m(k-1)}{k(m+1)} = \bigl( 2 - \frac2k \bigr) \frac{m}{m+1}$'dir. Büyük $m$ için bu, $2 - \frac2k$'ye istediğimiz kadar yaklaşır. Demek ki @thm:lpro-steiner-forest içindeki oran bu algoritma için, dual değere göre de optimuma göre de küçültülemez.
:::

::: solution exr:lpro-nonmetric
Küme örtüsünün bir örneği verilsin. Her $S_i$ kümesi, açma maliyeti $c_i$ olan bir yer, her eleman bir müşteri olur. $M = 1 + \sum_i c_i$ olmak üzere, $j \in S_i$ ise $d_{ij} = 0$, değilse $d_{ij} = M$ koyun. Bir $I$ örtüsü, maliyeti $c(I)$ olan bir açık yerler kümesidir, çünkü her müşterinin uzaklığı 0'dır. Öbür yönde, bir müşterinin uzaklığının $M$ olduğu bir planın maliyeti en az $M$'dir ve bu, bütün yerleri açık olan planınkinden fazladır. Demek ki maliyeti $M$'nin altında olan bir plan, maliyeti aynı olan bir örtüdür. İki problemin optimumu aynıdır.

Tesis yerleştirme için bir algoritmanın oranı $n$ müşteri için $\rho(n)$ olsun. Onu yeni örnek üzerinde çalıştırın. Planın maliyeti en az $M$ ise yerine, daha ucuz olan bütün yerleri alın. Maliyeti optimumun en çok $\rho(n)$ katı olan bir örtü elde ederiz. Bütün adımlar polinom zamanlıdır. P $\neq$ NP ise küme örtüsünün $(1 - \varepsilon) \ln n$ oranlı polinom zamanlı bir algoritması yoktur [@dinursteurer2014]. Demek ki metriksiz tesis yerleştirmenin de yoktur.
:::

::: solution exr:lpro-dicut
Program şudur:
$$ \max \sum_a w_a z_a \quad \text{kısıtlar:} \quad z_a \le x_u , \ z_a \le 1 - x_v \ \text{ her yay için: } a = (u, v), \qquad 0 \le x_v \le 1 , \ z_a \ge 0 . $$
Bir $U$ kümesi olurlu bir nokta verir: $v \in U$ için $x_v = 1$, öbürleri için $x_v = 0$ ve tam olarak $U$'dan $V \setminus U$'ya giden yaylar için $z_a = 1$. Demek ki $L$ değeri optimum için bir üst sınırdır.

$a = (u, v)$ olsun. $u \ne v$ olduğundan iki para bağımsızdır. Yay, $u \in U$ ve $v \notin U$ ise sayılır ve bunun olasılığı şudur:
$$ \Bigl( \frac14 + \frac{x_u}{2} \Bigr) \Bigl( 1 - \frac14 - \frac{x_v}{2} \Bigr) = \Bigl( \frac14 + \frac{x_u}{2} \Bigr) \Bigl( \frac14 + \frac{1 - x_v}{2} \Bigr) \ge \Bigl( \frac14 + \frac{z_a}{2} \Bigr)^2 . $$
$\bigl( \frac14 + \frac{z_a}{2} \bigr)^2 - \frac{z_a}{2} = \bigl( \frac14 - \frac{z_a}{2} \bigr)^2 \ge 0$'dır. Demek ki olasılık en az $\frac{z_a}{2}$'dir. Bütün yaylar üzerinden ağırlıklarıyla toplam en az $\frac12 L$ verir.
:::

::: solution exr:lpro-deletion
$\{s\}$ ve $\{t\}$ bileşenleri etkindir. $q$ ucuz ayrıt yalnızca $s$'den para alır ve bedelleri 1 anında ödenir. Algoritma onları birbiri ardına satın alır ve $s$'nin bileşeni etkin kalır. $st$ ayrıtı iki taraftan para alır ve bedeli $\frac32$ anında ödenir. Demek ki algoritma bütün ayrıtları $q + 3$'e satın alır ve yalnızca $st$'yi 3'e tutar. Dual değer $2 \cdot \frac32 = 3$'tür. Son adım olmadan oran $\frac{q + 3}{3}$'tür ve sınırı yoktur.

@lem:lpro-degrees lemmasının ispatındaki “Adım 4 gereğince $e$ ayrıtı, bir $i$ için $F$'de $s_i$ ile $t_i$ arasındaki yolun üzerindedir” cümlesi, $F'$'nün yerinde $F$ varken yanlıştır. 1 anından önce ucuz ayrıtlardaki yapraklar, $F$ için olan $H$ çizgesinde derecesi 1 olan edilgen bileşenlerdir. Etkin bileşenlerin dereceleri $q + 1$ ve 1'dir.
:::

::: solution exr:lpro-bad-family
*Açgözlü algoritma.* Tam olarak $1, \dots, j$ elemanlarının hâlâ yeni olduğunu varsayın. $i \le j$ olan $\{i\}$ kümesinin yeni elemanı için maliyeti $\frac1i \ge \frac1j$'dir ve yalnızca $\{j\}$, $\frac1j$'ye ulaşır. Büyük kümenin maliyeti $\frac{1 + \varepsilon}{j} > \frac1j$'dir. Demek ki açgözlü algoritma $\{j\}$'yi alır. Bu $j = k$ ile başlar ve $j = 1$'e kadar iner. Açgözlü örtünün maliyeti $H_k$'dir.

*Optimum ve program.* Büyük küme tek başına, maliyeti $1 + \varepsilon$ olan bir örtüdür, dolayısıyla $L \le \operatorname{opt} \le 1 + \varepsilon$'dur. Öbür yön için $i \ge 2$ olmak üzere $y_i = \frac1k$ ve $y_1 = \frac1k + \varepsilon$ dual çözümünü alın. $i \ge 2$ için $\{i\}$ kümesi $\frac1k \le \frac1i$ alır. $\{1\}$ kümesi, $\varepsilon$ üzerindeki koşul gereğince $\frac1k + \varepsilon \le 1$ alır. Büyük küme $1 + \varepsilon$ alır. Demek ki $y$ olurludur, değeri $1 + \varepsilon$'dur ve $L = \operatorname{opt} = 1 + \varepsilon$'dur.

Oran $H_k / (1 + \varepsilon)$'dur. $\rho < H_k$ olsun. Küçük bir $\varepsilon$ için oran $\rho$'dan büyüktür, dolayısıyla $\rho$ bu $k$ için doğru değildir.
:::

::: solution exr:lpro-routing
1. $\Pr(X_l = 1) = p_l$ olmak üzere $X = X_1 + \dots + X_r$ olsun. $t = \ln(1 + \delta) > 0$ koyun. Bağımsızlık ve $1 + u \le e^u$ gereğince
$$ \mathbb{E} \bigl[ e^{tX} \bigr] = \prod_{l=1}^{r} \bigl( 1 + p_l (e^t - 1) \bigr) \le e^{\delta \sum_l p_l} \le e^{\delta \mu} . $$
$X \ge (1 + \delta) \mu$ ise $e^{tX} \ge e^{t (1 + \delta) \mu}$'dür. Demek ki bunun olasılığı en çok şudur:
$$ e^{-t (1 + \delta) \mu} \, \mathbb{E} \bigl[ e^{tX} \bigr] \le e^{- \mu ( (1 + \delta) \ln (1 + \delta) - \delta )} . $$
Geriye $0 \le \delta \le 1$ için $h(\delta) = (1 + \delta) \ln (1 + \delta) - \delta - \frac{\delta^2}{3} \ge 0$ olduğunu göstermek kalır. $h(0) = 0$ ve $h'(\delta) = \ln (1 + \delta) - \frac{2 \delta}{3}$'tür. $h'$ fonksiyonu, $h'(0) = 0$ ve $h'(1) = \ln 2 - \frac23 > 0$ olan içbükey bir fonksiyondur. Demek ki $[0, 1]$ üzerinde $h' \ge 0$'dır ve $h$ azalmaz.
2. Programda her listedeki her $P$ yolu için bir $x_P \ge 0$ sayısı vardır. Program, her çağrının listesi için $\sum_P x_P = 1$ ve her $a$ yayı için $a \in P$ olan bütün $x_P$'lerin toplamı en çok $W$ olacak biçimde en küçük $W$'yi arar. Her yayda en çok $K$ yol olan bir yol seçimi $W = K$ için bir çözümdür, dolayısıyla $W$ değeri optimum için bir alt sınırdır.

Her çağrı için listesinden bir yol seçin; $P$ yolu $x_P$ olasılıkla, farklı çağrılar için bağımsız olarak seçilsin. $a$ bir yay olsun. $a$ üzerindeki seçilmiş yolların $X$ sayısı, her çağrı için bir tane olmak üzere, değerleri 0 ve 1 olan bağımsız değişkenlerin bir toplamıdır ve $\mathbb{E}[X] = \sum_{P \ni a} x_P \le W$'dir. $\delta = \sqrt{6 \ln m / W}$ koyun. $m \ge 2$ ve $W \ge 6 \ln m$ olduğundan $0 < \delta \le 1$'dir. Madde 1, $\mu = W$ için, $X \ge W + \delta W$'nin olasılığının en çok $e^{-\delta^2 W / 3} = e^{-2 \ln m} = m^{-2}$ olduğunu söyler. Burada $\delta W = \sqrt{6 W \ln m}$'dir. $m$ yay vardır. Demek ki bunun bir yayda olma olasılığı en çok $m \cdot m^{-2} = \frac1m$'dir.
:::

::: solution exr:lpro-k-center
1. $r^*$, olabilecek en küçük en büyük uzaklık olsun. $r$ bir noktanın algoritmanın merkezlerine en büyük uzaklığı, $p$ de uzaklığı bu olan bir nokta olsun. Yeni bir merkez seçildiğinde o en uzak noktadır ve önceki merkezlere uzaklığı en az $p$'nin onlara uzaklığı kadar, yani en az $r$'dir. Demek ki $k$ merkez ile $p$, ikişer ikişer uzaklıkları en az $r$ olan $k + 1$ noktadır. Bir en iyi çözümde bu noktalardan ikisinin en yakın merkezi aynıdır. Üçgen eşitsizliği gereğince uzaklıkları en çok $2r^*$'dır. O hâlde $r \le 2r^*$'dır. İş polinom zamanlıdır.
2. Köşeleri $V$, ayrıtları $E$ olan ilmeksiz bir çizge ve $1 \le k \le \lvert V \rvert$ olan bir $k$ sayısı verilsin. En çok $k$ köşeli bir köşe örtüsünün olup olmadığına karar vermek NP-tamdır. Noktalar $V \cup E$'dir. İki farklı köşenin uzaklığı 1'dir. Köşe ayrıtın bir ucuysa bir köşe ile bir ayrıtın uzaklığı 1'dir. Farklı noktalardan oluşan öbür bütün ikililerin uzaklığı 2'dir. $2 \le 1 + 1$ olduğundan üçgen eşitsizliği geçerlidir.

$C$, en çok $k$ köşeli bir örtü olsun. $k$ köşesi olana kadar köşe ekleyin. Bu merkezlerle her noktanın uzaklığı en çok 1'dir. Öbür yönde, her noktanın uzaklığı en çok 1 olacak biçimde $k$ merkez verilsin. Ayrıt olan her merkezin yerine uçlarından birini koyun. $e$ çizgenin bir ayrıtı olsun. Ya $e$ bir merkezdi ve şimdi uçlarından biri seçilmiştir. Ya da $e$'nin 1 uzaklığında bir merkezi vardı ve bu, $e$'nin bir ucudur. Demek ki en çok $k$ köşeli bir örtümüz vardır.

Bütün uzaklıklar 0, 1 ya da 2'dir. Oranı $\rho < 2$ olan bir algoritma, ancak ve ancak en büyük uzaklığı en çok 1 olan bir çözüm varsa en büyük uzaklığı 2'nin altında, dolayısıyla en çok 1 olan bir çözüm döndürür. Demek ki köşe örtüsü problemine polinom zamanda karar verirdi.
:::

::: solution exr:lpro-facility-coins
1. $z_i = \max_j x_{ij}$ olduğunu varsayabiliriz. Daha küçük bir sayıya izin yoktur ve $z_i$'yi bu sayıya indirirsek maliyet yükselmez. O zaman $z_i \le 1$'dir. $z_i = 0$ olan yerler kullanılmaz ve onları sileriz. Bir $i$ yeri için $0 < a_1 < \dots < a_s = z_i$, $x_{ij}$'ler arasındaki farklı pozitif sayılar olsun. $i$'nin yerine, aynı noktada, açma maliyeti $f_i$ ve parçaları $a_1, a_2 - a_1, \dots, a_s - a_{s-1}$ olan $s$ kopya koyun. $x_{ij} = a_l$ olan bir müşteri ilk $l$ kopyayı bütünüyle kullanır, öbürlerini hiç kullanmaz. Parçaların toplamı $z_i$'dir ve $C_j$ aynı kalır. Demek ki $L$ değeri değişmez. $i$'nin her kopyası $\beta_{ij}$ sayılarını alırsa dual çözüm hâlâ olurludur ve değeri $L$'dir. Demek ki iki çözüm de yeni örnek için optimaldir. Yeni örnek için bir plan, eskisi için daha pahalı olmayan bir plan verir.

$x_{ij} > 0$ ise tamamlayıcı gevşeklik (@prop:pldy-slackness) $\alpha_j - \beta_{ij} = d_{ij}$ verir ve $\beta_{ij} \ge 0$'dır. Demek ki $d_{ij} \le \alpha_j$'dir.

2. $j$ bir önderse kalan bütün müşterilerin kümeleri $N(j)$ ile kesişmez. Demek ki önderlerin $N(j)$ kümeleri ayrıktır. $\sum_{i \in N(j)} x_{ij} = 1$'dir, dolayısıyla “tam olarak bir yer, $i$ yeri $x_{ij}$ olasılıkla” mümkündür. Bir $i \in N(j)$ yeri $x_{ij} = z_i$ olasılıkla açıktır ve öbür bütün yerler de $z_i$ olasılıkla açıktır. Beklenen açma maliyeti $\sum_i f_i z_i$'dir.
3. $N(k)$'yi gruplara ayırın: $j$ önderleri için boş olmayan $N(k) \cap N(j)$ kümeleri ve bütün bu kümelerin dışındaki tek tek yerler. Bir grupta en çok bir yer açıktır. $N(k)$'de $x_{ik} = z_i$ olduğundan $c$ grubunun $p_c = \sum_{i \in c} x_{ik}$ olasılıkla açık bir yeri vardır. Gruplar bağımsızdır ve $\sum_c p_c = 1$'dir. Demek ki $q = \prod_c (1 - p_c) \le e^{-1}$ olasılıkla $N(k)$'nin hiçbir yeri açık değildir.

Bu olayın olasılığı pozitif olsun. O zaman $k$ önder değildir. $N(j) \cap N(k) \ne \emptyset$ olan bir $j$ önderi yüzünden silinmiştir ve önce $j$ seçildiği için $\alpha_j + C_j \le \alpha_k + C_k$'dir. $i$, $N(j)$'nin açık yeri olsun. Olayımızda $i$, $N(j) \setminus N(k)$'dedir. $D$, bu koşul altında $d_{ij}$'nin beklenen değeri olsun; bu, $d_{ij}$'nin $N(j) \setminus N(k)$ üzerinden $x_{ij}$ ağırlıklarıyla ortalamasıdır. Her $i' \in N(j) \cap N(k)$ için
$$ d_{ik} \le d_{i'k} + d_{i'j} + d_{ij} \le \alpha_k + d_{i'j} + d_{ij} . $$
$D \le C_j$ ise böyle herhangi bir $i'$ alın. O zaman $d_{i'j} \le \alpha_j$'dir ve $d_{ik}$'nin beklenen değeri en çok $\alpha_k + \alpha_j + C_j$'dir. $D > C_j$ ise $d_{i'j}$'nin $N(j) \cap N(k)$ üzerinden ortalaması $C_j$'nin altındadır, çünkü $N(j)$'nin tamamı üzerinden ortalama $C_j$'dir. Demek ki bir $i'$ için $d_{i'j} \le C_j$'dir. $d_{ij} \le \alpha_j$ ile yine en çok $\alpha_k + C_j + \alpha_j$ elde ederiz. İki durumda da bu en çok $2 \alpha_k + C_k$'dir.

4. $\bar d_c$, $d_{ik}$'nin $c$ grubu üzerinden $x_{ik}$ ağırlıklarıyla ortalaması olsun. O zaman $\sum_c p_c \bar d_c = C_k$'dir. Grupları $\bar d_1 \le \bar d_2 \le \dots$ olacak biçimde numaralayın. $N(k)$'nin bir yeri açıksa $k$'yi, açık yeri olan ilk gruptaki açık yere gönderin. $c$ grubu $a_c = p_c \prod_{b < c} (1 - p_b)$ olasılıkla ilk gruptur ve o zaman, gruplar bağımsız olduğundan, beklenen uzaklık $\bar d_c$'dir. $\sum_c a_c = 1 - q$'dur. Şunu iddia ediyoruz:
$$ \sum_c a_c \bar d_c \le (1 - q) C_k . $$
$\frac{a_c}{1 - q}$ sayılarının da $p_c$ sayılarının da toplamı 1'dir. $\frac{a_c}{(1 - q) p_c}$ oranı $c$ ile artmaz. Demek ki $c \le s$ için $\frac{a_c}{1 - q} \ge p_c$ ve $c > s$ için $\frac{a_c}{1 - q} \le p_c$ olan bir $s$ indisi vardır. O hâlde $\sum_c \bigl( \frac{a_c}{1 - q} - p_c \bigr) (\bar d_c - \bar d_s)$'nin her terimi en çok 0'dır ve toplam $\frac{1}{1 - q} \sum_c a_c \bar d_c - C_k$'dir. Bu, iddiayı ispatlar.

$N(k)$'nin hiçbir yeri açık değilse 3. madde en çok $2 \alpha_k + C_k$ olan bir beklenen uzaklık verir. Birlikte $k$'nin beklenen uzaklığı en çok şudur:
$$ (1 - q) C_k + q (2 \alpha_k + C_k) = C_k + 2 q \alpha_k \le C_k + \frac2e \alpha_k . $$
Açma maliyetlerini ve bütün müşterileri toplayın. İki programın da değeri $L$ olduğundan beklenen maliyet en çok $\sum_i f_i z_i + \sum_k C_k + \frac2e \sum_k \alpha_k = \bigl( 1 + \frac2e \bigr) L$'dir. Bu yaklaşık $1.736 L$'dir.
:::

::: solution exr:lpro-mean-ratios
`examples/C7/approx/instances.go` içindeki `MeasureSets` fonksiyonu bunu her $n$ için 30 aileyle yapar. `Prune` metodu seçilmiş kümelerin üzerinden, en pahalıları önce olmak üzere, geçer ve gerekmeyen her kümeyi çıkarır.

| $n$ | Açgözlü | Yuvarlama | Açgözlü, sonra çıkarma | Yuvarlama, sonra çıkarma |
| ---: | ---: | ---: | ---: | ---: |
| 5 | 1.065 | 1.000 | 1.010 | 1.000 |
| 10 | 1.100 | 1.029 | 1.048 | 1.008 |
| 20 | 1.160 | 1.682 | 1.093 | 1.057 |

Çıkarmadan önce $n = 20$ için yuvarlama daha kötü yöntemdir. Çıkarmadan sonra üç büyüklüğün hepsinde daha iyisidir. Yuvarlama fazla küme alır, ama aldığı kümeler iyidir. Sizin sayılarınız rastgele ailelere bağlıdır, ama aynı resmi göstermelidir.
:::

::: solution exr:lpro-lean-cover
$S$'de bir köşe ile ondaki bir ayrıttan oluşan ikilileri iki yolla sayın. $S = C$ için her ayrıt en çok iki kez sayılır. $S = D$ için en az bir kez sayılır.

```lean
import Mathlib

open Finset in
/-- Weighted vertex cover: vertices that are paid completely cost at most twice as much as any cover. -/
theorem weight_le_two_mul_cover {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V)
    [DecidableRel G.Adj] (w : V → ℝ) (y : Sym2 V → ℝ) (hy : ∀ e, 0 ≤ y e)
    (hw : ∀ v, ∑ e ∈ G.incidenceFinset v, y e ≤ w v) (C D : Finset V)
    (hC : ∀ v ∈ C, ∑ e ∈ G.incidenceFinset v, y e = w v) (hD : G.IsVertexCover (D : Set V)) :
    ∑ v ∈ C, w v ≤ 2 * ∑ v ∈ D, w v := by
  have count (S : Finset V) : ∑ v ∈ S, ∑ e ∈ G.incidenceFinset v, y e
      = ∑ e ∈ G.edgeFinset, (#{v ∈ S | v ∈ e} : ℝ) * y e := by
    rw [sum_comm' (t' := G.edgeFinset) (s' := fun e => {v ∈ S | v ∈ e})]
    · simp
    · intro v e
      simp [SimpleGraph.mem_incidenceFinset, SimpleGraph.incidenceSet]
      tauto
  have two (e : Sym2 V) : #{v ∈ C | v ∈ e} ≤ 2 := by
    induction e with
    | _ a b =>
      calc #{v ∈ C | v ∈ s(a, b)} ≤ #{a, b} := card_le_card fun v hv => by simpa using (mem_filter.mp hv).2
        _ ≤ 2 := card_le_two
  have one (e : Sym2 V) (he : e ∈ G.edgeFinset) : 1 ≤ #{v ∈ D | v ∈ e} := by
    induction e with
    | _ a b =>
      rw [Nat.one_le_iff_ne_zero, ← Nat.pos_iff_ne_zero, card_pos]
      rcases hD (by simpa using he : G.Adj a b) with h | h
      · exact ⟨a, by simpa using h⟩
      · exact ⟨b, by simpa using h⟩
  calc ∑ v ∈ C, w v = ∑ e ∈ G.edgeFinset, (#{v ∈ C | v ∈ e} : ℝ) * y e := by
        rw [← count, sum_congr rfl hC]
    _ ≤ ∑ e ∈ G.edgeFinset, 2 * ((#{v ∈ D | v ∈ e} : ℝ) * y e) := by
        refine sum_le_sum fun e he => ?_
        have h₁ : (#{v ∈ C | v ∈ e} : ℝ) ≤ 2 := by exact_mod_cast two e
        have h₂ : (1 : ℝ) ≤ #{v ∈ D | v ∈ e} := by exact_mod_cast one e he
        nlinarith [mul_le_mul_of_nonneg_right h₁ (hy e), mul_le_mul_of_nonneg_right h₂ (hy e)]
    _ = 2 * ∑ v ∈ D, ∑ e ∈ G.incidenceFinset v, y e := by rw [count, mul_sum]
    _ ≤ 2 * ∑ v ∈ D, w v := by gcongr with v; exact hw v
```
:::
