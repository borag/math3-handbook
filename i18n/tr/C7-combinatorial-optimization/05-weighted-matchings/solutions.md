---
title: "Çözümler"
source: content/C7-combinatorial-optimization/05-weighted-matchings/solutions.md
source_hash: "e85afcc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wmat-opening
1. Yalnızca AB ve AH'nin kuralları, çünkü $4 + 2 > 5$'tir. AC için $4 + 2 = 6$ elde ederiz ve buna izin vardır.
2. Kurallar gevşer, bu yüzden çemberlere hâlâ izin vardır ve bunlar hâlâ 18 km gerektiğini ispatlar. Şimdi AB sıkı değildir. Demek ki 18 km olan tek eşleştirme AH, BE, CF, DG'dir; öbürü 19 km'dir.
3. $9 \cdot 7 \cdot 5 \cdot 3 = 945$.
4. Çiftler üzerinden toplamda her kasaba tam olarak bir kez geçer, bu yüzden işaretinin önemi yoktur. Hiçbir yarıçapın negatif olmadığını, aralarında yol olmayan iki kasaba için kullandık: güzergâhtaki kasabaların yarıçaplarını dışarıda bıraktık.
:::

::: answer chk:wmat-hungarian
1. Sıkı çiftler 1a, 1b, 1d, 2c, 3d ve 4b'dir. a işi yalnızca 1 numaralı kişi için sıkıdır. Demek ki 4 b'yi, 2 c'yi, 3 d'yi alır. İkinci bir atama yoktur.
2. $u = (-1, 0, 0)$ ve $v = (1, 1, 0)$ alın.
3. $u_2$ fiyatı 5 artar ve geri kalan her şey olduğu gibi kalabilir. Her atamanın maliyeti 5 artar, bu yüzden en iyisi aynıdır.
4. 1, 2 ve 3 numaralı kişilerin turlarında ve 4 numaralı kişinin ilk turunda. Böyle bir tur, fiyatlar değişmeden $J$'ye yeni bir iş koyar. Bu iş serbestse eşleme büyür.
:::

::: answer chk:wmat-time
1. $g, f, e, d, c, b, a, r$ yolunu. Köprüye ihtiyacı yoktur, çünkü $d$ baştan beri dış köşeydi.
2. Tabanlar eşitse iki uç aynı büzülmüş köşededir. O zaman ayrıt onun içindedir ve yeni bir döngü vermez, bu yüzden program onu atlar.
3. 10 tane: 7 iç köşenin eşleri ve 3 kök.
4. İspat, ilk yolda duran bir evreyi sayar.
:::

::: answer chk:wmat-dual
1. $s + t = 9$ olan bütün $s, t \ge 0$ için. Karşıya geçen bir yol $\frac12 + s + t + \frac12 = 10$ km'dir ve değer $3 + s + t = 12$'dir.
2. Yalnızca $\{a, b, c\}$ ve $\{d, e, f\}$ kümelerinin kesimlerini ve bunlar aynı kesimdir. Orada toplam 0'dır.
3. Böyle bir kümenin kesimi, dışarıda kalan köşeninkiyle aynıdır. Bu köşenin değişkeni aynı işi yapabilir, üstelik serbesttir.
4. Hiçbiri için. Fiyatlar köşelerin değişkenleridir.
:::

::: answer chk:wmat-blossom
1. $ac$, $bc$, $ad$, $be$ ve $cf$ ayrıtları sıkıdır, $ab$'nin gevşekliği 1'dir. Çözüm tek optimal çözüm değildir. Örneğin $y_a$'dan 1 çıkarın ve $y_d$'ye 1 ekleyin.
2. Sınır 2'de iki uç da dıştır, bu yüzden ayrıttaki toplam $2\varepsilon$ kadar büyür. Sınır 1'de yalnızca bir uç dıştır.
3. Yalnızca $p = q$ düğümü kalır ve o iç düğümdür. Öbür dördü, eşlenmiş iki çift olarak ağaçtan ayrılır.
4. Hayır. Döngüsündeki bütün ayrıtlar sıkıdır. Örnekte $ab$ ayrıtı aynı döngüyü hemen kapatırdı ve program sonsuza kadar büzüp açardı.
:::

::: answer chk:wmat-correct
1. $\varepsilon$ sayısı 0 olabilir. Gerçek sayı olan maliyetler için pozitif $\varepsilon$ sayıları da gittikçe küçülebilir ve değer bir sınırı hiç geçmeyebilir.
2. İkinci cevabı, çünkü 9 tek sayıdır. Çizge tam çizgeyse $G - A$'nın en çok bir bileşeni vardır. Bu, yalnızca $A = \emptyset$ için $\lvert A \rvert$'dan büyüktür.
3. Açmaların sayımında. Yeni bir çiçeğin köşeleri evre boyunca dış kalır. Bu yüzden çiçek bir sonraki evreden önce açılmaz ve yalnızca eski çiçekler sayılır.
4. İki. 7 köşeli bir çiçek ve onun içindeki bütün çiçekler en çok $(7 - 1)/2 = 3$ tanedir.
:::

::: answer chk:wmat-variants
1. $Y = (\frac12, \frac32, \frac32, \frac12)$'nin toplamı 4'tür ve dıştaki iki ayrıtın ağırlığı 4'tür.
2. Bir ayrıtın maliyeti, uçlarındaki en ucuz iki ayrıtın toplam maliyetinden büyük olabilir. Ağırlığı en büyük olan bir eşleme onu hiçbir zaman içermez: bu ayrıt olmadan ağırlık daha büyüktür.
3. En büyük büyüklük, her ayrıtın uçlarından ve onu içeren köşe sayısı tek olan kümelerden en az 1 aldığı durumlarda $\sum_v Y_v + \sum_S \frac{\lvert S \rvert - 1}{2} z_S$ toplamının en küçük değeridir.
4. Maliyeti 2 olan iki ayrıt. Sağ tarafta $m_v$'lerin toplamı 3'tür ve her ayrıtın ağırlığı 1'dir. Bu $3 - 1 = 2$ verir.
:::

::: answer chk:wmat-t-join
1. Yol 1, 2, 3, 4 olsun. Tek $T$-birleşimi $\{12, 23\}$'tür.
2. A'dan $x$'e giden bir yürüyüşte iki kez kullanılan ayrıtlar, $T \mathbin{\triangle} \{A, x\}$ için bir birleşim oluşturur. En iyi bitişler, EH yolunun iki kez kullanıldığı D ile DE yolunun iki kez kullanıldığı H'dir. İki yürüyüş de $57 + 4 = 61$ km'dir.
3. $c(J) \le d(N)$ adımında ve $J'$'nün yolların dışındaki ayrıtlarının dışarıda bırakıldığı yerde.
4. $G$ çizgesi bağlantılıdır ve yalnızca ayrıt ekleriz.
:::

::: answer chk:wmat-computing
1. Bir mükemmel eşlemenin, köşe sayısı çift olan bir kümenin kesiminde hiç ayrıtı olmayabilir. Bu yüzden böyle bir kümedeki pozitif bir sayı, sınıra hiçbir eşlemenin ödemediği bir şey eklerdi.
2. Zayıf dualite gereğince hiçbir dual çözümün değeri bu eşlemeninki değildir. Bu yüzden denetleyici, iki değerin farklı olduğunu ya da bir ayrıtın fazla taşıdığını bildirir.
3. Bir mükemmel eşlemenin $n/2$ ayrıtı vardır, bu yüzden iki maliyeti arasındaki fark en çok $\frac n2 \delta$'dır. Bunu bir kez bulduğumuz eşleme için, bir kez de en iyi eşleme için kullanırız.
:::

## Alıştırmalar

::: solution exr:wmat-two-assignments
Başlangıçta $u = (2, 1, 2)$ ve $v = (0, 0, 0)$'dır ve sıkı çiftler 1a, 2a ve 3c'dir. 1 numaralı kişi a'yı alır. 2 numaralı kişinin evresinde ilk turda $\varepsilon = 0$'dır ve tur, 1'e ait olan a'ya ulaşır. Şimdi $P = \{2, 1\}$ ve $J = \{a\}$ olur. En küçük gevşeklik 2b'de ve 1b'de 1'dir. Bu yüzden $u = (3, 2, 2)$ ve $v = (-1, 0, 0)$ olur. b işi serbesttir ve onu 1 ve 2 numaralı kişilerden biri alır. 3 numaralı kişi c'yi alır. Maliyet 6'dır ve fiyatların toplamı $7 - 1 = 6$'dır.

Bir en ucuz atamada yalnızca sıkı çiftler vardır. Bunlar şimdi 1a, 1b, 2a, 2b ve 3c'dir. Demek ki 3 c'yi alır ve tam olarak iki en ucuz atama vardır: $2 + 2 + 2$ saatle 1a, 2b, 3c ve $3 + 1 + 2$ saatle 1b, 2a, 3c.
:::

::: solution exr:wmat-four-towns
Uzaklıklar AB 5, AC 6, AD 11, BC 5, BD 8 ve CD 5'tir. AB ve CD çiftleri 10 km'dir. A, B, C, D için yarıçapları 3, 2, 3, 2 olan çemberlerin toplamı 10'dur. Bütün kuralları sağlarlar: AB, BC ve CD için $3 + 2 \le 5$, AC için $3 + 3 \le 6$, AD için $3 + 2 \le 11$ ve BD için $2 + 2 \le 8$.

A, B, E, H için uzaklıklar AB 5, AH 5, AE 9'dur; BE, BH ve EH için 4'tür. AB, EH çiftleri ve AH, BE çiftleri 9 km'dir. A için 3, öbür üçü için 2 yarıçapı bunu ispatlar.
:::

::: solution exr:wmat-blocks
Kavşaklar $0 \le x \le 3$ ve $0 \le y \le 2$ olan $(x, y)$ noktaları olsun. $(1,0)$, $(2,0)$, $(1,2)$, $(2,2)$, $(0,1)$ ve $(3,1)$ noktalarının, yani altı noktanın derecesi 3'tür; öbür altısının dereceleri 2 ve 4'tür. @thm:wmat-postman ve @thm:wmat-t-join gereğince bu altı noktanın, uzaklıklarıyla bir en ucuz eşlemesine ihtiyacımız var.

$(0,1)$ ile $(3,1)$ noktalarının arası 3'tür ve her birinin öbür dört noktaya uzaklığı en az 2'dir. İkisi eşse eşlemenin maliyeti en az $3 + 1 + 1 = 5$'tir. Değillerse en az $2 + 2 + 1 = 5$'tir. $(1,0)(2,0)$, $(1,2)(2,2)$ ve $(0,1)(3,1)$ çiftlerinin maliyeti $1 + 1 + 3 = 5$'tir. Demek ki en kısa yürüyüşün uzunluğu $17 + 5 = 22$'dir.
:::

::: solution exr:wmat-no-join
Bir $T$-birleşimi varsa $a$ ve $b$'nin bulunduğu bileşen, @lem:wmat-join-paths gereğince $T$'nin çift sayıda köşesini içerir. $T = \{a, c\}$ için bir tane içerir. Dört ayrıt kümesi vardır. Bunlar $\emptyset$, $\{a, b\}$, $\{c, d\}$ ve $\{a, b, c, d\}$ için $T$-birleşimleridir. Demek ki bu dört kümenin her biri için tam olarak bir $T$-birleşimi vardır, öbürleri için hiç yoktur.
:::

::: solution exr:wmat-price-change
1. Ağaçtaki bir çift için $i \in P$ ve $j \in J$'dir. $u_i$ fiyatı $\varepsilon$ kadar artar, $v_j$ de $\varepsilon$ kadar azalır. Demek ki toplam aynı kalır.
2. Fiyatların toplamı $\varepsilon \lvert P \rvert - \varepsilon \lvert J \rvert = \varepsilon$ kadar değişir, çünkü $\lvert P \rvert = \lvert J \rvert + 1$'dir. Toplam başlangıçta satırların en küçük elemanlarının toplamı, sonda ise en küçük maliyettir. Demek ki bütün $\varepsilon$'ların toplamı bu iki sayının farkıdır. Kısım 5.2'de bu $6 - 4 = 2$'dir ve çalıştırmada iki kez $\varepsilon = 1$ vardı.
:::

::: solution exr:wmat-bottleneck
Bir $t$ sayısı için $G_t$, $s_{ij} \ge t$ olan bütün çiftlerin iki parçalı çizgesi olsun. En küçük kalitesi en az $t$ olan bir atama ancak ve ancak $G_t$'nin bir mükemmel eşlemesi varsa vardır. $t$ büyürse $G_t$ ayrıt kaybeder. Bu yüzden en çok $n^2$ farklı değeri sıralayın ve en büyük iyi $t$ değerini listeyi ikiye bölerek arayın. En küçük değer her zaman iyidir. Bunun için en çok $\lceil \log_2 n^2 \rceil + 1 = O(\log n)$ test gerekir ve her biri bir en büyük eşleme aramasıdır. Son iyi $G_t$'nin mükemmel eşlemesi cevaptır.
:::

::: solution exr:wmat-greedy-half
$M$ açgözlü yöntemin eşlemesi, $M^*$ da ağırlığı en büyük olan bir eşleme olsun. $e \in M^*$ alın. Açgözlü yöntem ancak her ayrıtın $M$'nin bir ayrıtıyla ortak bir köşesi varsa ya da ayrıt $M$'deyse durur. $g(e)$, yöntemin aldığı ayrıtlardan, $e$ olan ya da $e$ ile ortak bir köşesi olan ilk ayrıt olsun. Bu anda $e$ hâlâ alınabilirdi, bu yüzden $w_{g(e)} \ge w_e$'dir. $M$'nin bir ayrıtının iki ucu vardır ve her uç $M^*$'ın en çok bir ayrıtındadır. Bu yüzden $M$'nin her ayrıtı en çok iki $e$ ayrıtı için $g(e)$'dir. Hiçbir ağırlık negatif değildir, bu yüzden $w(M^*) \le 2 w(M)$ olur.

$\delta > 0$ olmak üzere ağırlıkları $1, 1 + \delta, 1$ olan bir yolda açgözlü yöntem ortadaki ayrıtı alır. Çarpan $(1 + \delta)/2$'dir ve bu, $\frac12$'ye istediğimiz kadar yaklaşır.
:::

::: solution exr:wmat-concave
$M$, $k - 1$ ayrıtlı bir en iyi eşleme, $M'$ de $k + 1$ ayrıtlı bir en iyi eşleme olsun. $(V, M \mathbin{\triangle} M')$'de her köşenin derecesi en çok 2'dir. Bu yüzden bileşenler yollar ve döngülerdir ve ayrıtları sırayla $M$'de ve $M'$'dedir. Bir döngüde $M'$'nün ayrıtları $M$'ninkiler kadardır, bir yolda ise bu sayılar arasındaki fark en çok 1'dir. $M'$'nün iki ayrıtı fazla olduğundan, $M'$'nün ayrıtlarının bir fazla olduğu bir $P$ yolu vardır. Şimdi $M \mathbin{\triangle} P$ ve $M' \mathbin{\triangle} P$ eşlemelerdir ve ikisinin de $k$ ayrıtı vardır. Birlikte, $M$ ile $M'$'nün birlikte içerdiği ayrıtları aynı katlılıkla içerirler. Demek ki $f(k-1) + f(k+1) = w(M) + w(M') \le 2 f(k)$ olur.

İspat, çizgenin iki parçalı olduğunu kullanmadı. İddia her çizgede doğrudur.
:::

::: solution exr:wmat-undirected-path
Sonlu sayıda $\{s, t\}$-birleşimi vardır ve en az biri vardır, bu yüzden bir en ucuz $J$ birleşimi vardır. @lem:wmat-join-paths gereğince $s$'den $t$'ye giden bir $P$ yolu içerir. $J \setminus P$'de her derece çifttir, bu yüzden bu küme ortak ayrıtı olmayan döngülerden oluşur. Her döngünün maliyeti en az 0'dır, bu yüzden $c(P) \le c(J)$ olur. $s$'den $t$'ye giden herhangi bir $Q$ yolunun ayrıtları bir $\{s, t\}$-birleşimi oluşturur. Demek ki $c(P) \le c(J) \le c(Q)$ olur ve $P$ bir en ucuz yoldur.

$J$'yi hesaplamak için @eq:wmat-join-negative eşitliğini kullanın: maliyeti negatif olan ayrıtların $E^-$ kümesini alın, @thm:wmat-t-join ile $\lvert c_e \rvert$ maliyetleri için bir en ucuz $(\{s, t\} \mathbin{\triangle} T^-)$-birleşimi bulun ve onun $E^-$ ile simetrik farkını alın. Sonra $J$'nin ayrıtlarını $s$'den $t$'ye ulaşana kadar izleyin ve yolun her kapalı parçasını dışarıda bırakın.
:::

::: solution exr:wmat-join-exists
Bir $T$-birleşimi varsa sayılar @lem:wmat-join-paths gereğince çifttir. Şimdi sayılar çift olsun. Her bileşende $T$'nin köşelerini çiftlere ayırın ve her çift için bir yol seçin. @eq:wmat-join-sum gereğince bütün bu yolların simetrik farkı bir $T$-birleşimidir.

$G$ bir ağaç, $J$ bir $T$-birleşimi ve $e$ bir ayrıt olsun. $e$ olmadan ağacın iki parçası vardır. $K$ bunlardan biri olsun. $(V, J)$'deki derecelerin $K$'nin köşeleri üzerinden toplamı, $J$'nin $K$ içindeki her ayrıtını iki kez, $e \in J$ ise $e$'yi bir kez sayar. Toplamın paritesi $\lvert T \cap K \rvert$'ninkiyle aynıdır. Demek ki ancak ve ancak $\lvert T \cap K \rvert$ tek sayıysa $e \in J$'dir. Bu, $J$'yi bütünüyle betimler, bu yüzden en çok bir tane vardır.
:::

::: solution exr:wmat-directed-postman
Kapalı bir yürüyüş $a$ sokağını tam olarak $k_a \ge 1$ kez kullansın ve $f_a = k_a - 1 \ge 0$ koyun. Yürüyüş her $v$ kavşağına, ondan çıktığı kadar girer. Bu yüzden $v$'den fazladan çıkışların sayısı eksi $v$'ye fazladan girişlerin sayısı $b_v$'dir; $b_v$, $v$'ye giren sokakların sayısı eksi $v$'den çıkan sokakların sayısıdır. Bu $f$, $v$'deki arzı $b_v$ olan tam sayılı bir akıştır. Bütün $b_v$'lerin toplamı 0'dır.

Böyle bir akış yönlü yollara ve döngülere ayrılabilir; $b_v > 0$ olan her $v$'de $b_v$ yol başlar, $b_v < 0$ olan her $v$'de $-b_v$ yol biter. Döngülerin maliyeti en az 0'dır ve bir yolun maliyeti en az uçlarının uzaklığı kadardır. Bu yüzden $b_v > 0$ olan her $v$ için $b_v$ kişi, $b_v < 0$ olan her $v$ için $-b_v$ iş oluşturun. Bir çiftin maliyeti bir en kısa yönlü yolun uzunluğudur. Bu uzunluklar sonludur, çünkü her kavşağa her başka kavşaktan ulaşılabilir. Her akışın maliyeti en az bir en ucuz atamanınki kadardır. Öte yandan, bir en ucuz atamanın en kısa yolları, maliyeti bu olan bir akış verir; @thm:wmat-egervary gereğince bu akış tam sayılıdır. Bir yolun $a$'yı her kullanışı için $a$'nın bir kopyasını ekleyin. Şimdi her kavşağa giren sokakların sayısı çıkanlarınkiyle aynıdır ve çizge bağlantılıdır. @thm:dig-euler-directed gereğince bütün sokaklardan ve kopyalardan geçen kapalı bir yürüyüş vardır.

Bir sokak üç kez kullanılabilir. $x$'ten $y$'ye giden üç sokak ve $y$'den $x$'e giden bir sokak alın. O zaman bütün sokakları kullanan her kapalı yürüyüş $y$'den $x$'e en az üç kez gider.
:::

::: solution exr:wmat-town-cover
En küçük maliyetler A, C ve F için 5, B, D, E, G ve H için 4'tür. Toplam 35'tir. CF yolunun ağırlığı $5 + 5 - 5 = 5$, FG'ninki $5 + 4 - 6 = 3$'tür. Bütün öbür yolların ağırlığı 4'tür. Bir eşlemenin en çok dört ayrıtı vardır, bu yüzden ağırlığı en çok $5 + 3 \cdot 4 = 17$'dir. AB, CF, DG ve EH çiftleri buna ulaşır. Demek ki bir en ucuz ayrıt örtüsünün maliyeti $35 - 17 = 18$ km'dir.

Bu, @ex:wmat-towns içindeki bir eşleştirmenin en küçük uzunluğudur ve örtü bu eşleştirmedir. Çemberler bunu yeniden ispatlar: her kasabada bir yol gerekir ve hiçbir yarıçap negatif değildir.
:::

::: solution exr:wmat-laminar
1. $S = \{1,2,3\}$ ve $S = \{3,4,5\}$ için $y_S = 1$, bütün öbür değişkenler için 0 koyun. Her ayrıt tam olarak maliyetini taşır, bu yüzden bütün ayrıtlar sıkıdır. Değer 2'dir. 12, 36, 45 eşlemesinin maliyeti $0 + 2 + 0 = 2$'dir, demek ki çözüm optimaldir. İki kümenin 3 köşesi ortaktır ve hiçbiri öbürünü içermez.

2. Çizgenin bir mükemmel eşlemesi vardır. Bu yüzden $n$ çifttir ve dual değerlerin bir üst sınırı vardır. Dualite gereğince bir optimal dual çözüm vardır. Bir $r$ köşesini sabitleyin. $r \in S$ ve $y_S > 0$ ise $V \setminus S$'nin değişkenine $y_S$ ekleyin ve $y_S = 0$ koyun. $V \setminus S$ tek bir $u$ köşesiyse onu $y_u$'ya ekleyin. Kısıtlarda ve değerde hiçbir şey değişmez, çünkü kesim aynıdır. Demek ki yalnızca $r$'yi içermeyen kümeler için $y_S > 0$ olan optimal çözümler vardır. Bunlar boş olmayan bir çokyüzlü oluşturur. Onun üzerinde
$$ \Phi(y) = \sum_S y_S \lvert S \rvert \lvert V \setminus S \rvert $$
doğrusal fonksiyonu negatif değildir, bu yüzden bir en küçük değeri vardır. $y$, $\Phi$'si en küçük olan bir çözüm olsun.

$R$ ve $S$'nin değişkenlerinin pozitif olduğunu, ortak bir köşelerinin olduğunu ve hiçbirinin öbürünü içermediğini varsayın. $\eta > 0$, $y_R$ ve $y_S$'nin küçük olanı olsun. İkisinden de $\eta$ çıkarın.

*Durum 1: $\lvert R \cap S \rvert$ tek sayı.* O zaman $\lvert R \cup S \rvert$ de tek sayıdır. $R \cap S$'nin ve $R \cup S$'nin değişkenlerine $\eta$ ekleyin. Değer aynı kalır. Bir ayrıt $\delta(R \cap S)$'de ya da $\delta(R \cup S)$'de ise $\delta(R)$'de ya da $\delta(S)$'dedir; ilk iki kesimin ikisinde birden ise son iki kesimin de ikisinde birdendir. Demek ki hiçbir ayrıt öncekinden fazlasını taşımaz. İki büyüklüğün toplamı aynıdır, ama öncekine göre küçük olan daha küçük, büyük olan daha büyüktür. $k \mapsto k(n - k)$ fonksiyonu kesin içbükeydir. Demek ki $\Phi$ küçülür. $R \cap S$ tek bir köşeyse değişkeni $\Phi$'de sayılmaz ve $\Phi$ daha da küçülür.

*Durum 2: $\lvert R \cap S \rvert$ çift sayı.* O zaman $R \setminus S$ ve $S \setminus R$'nin köşe sayıları tektir. Onların değişkenlerine $\eta$ ekleyin. Değer yine aynı kalır ve hiçbir ayrıtın öncekinden fazlasını taşımadığını aynı yolla kontrol edebilirsiniz. $\lvert R \rvert = a$, $\lvert S \rvert = b$ ve $\lvert R \cap S \rvert = t > 0$ olsun. O zaman $\Phi$, en az $\eta$ çarpı şu kadar küçülür:
$$ a(n-a) + b(n-b) - (a-t)(n-a+t) - (b-t)(n-b+t) = 2t(n - a - b + t) = 2t(n - \lvert R \cup S \rvert) . $$
Bu pozitiftir, çünkü $r \notin R \cup S$'dir.

İki durumda da kümelerinde $r$ olmayan ve $\Phi$'si daha küçük olan bir optimal çözüm elde ederiz. Bu, $y$'nin seçimiyle çelişir.
:::

::: solution exr:wmat-negative-join
1. Bir $e$ ayrıtına bakın. $c_e \ge 0$ ise $e \notin E^-$'dir. $e \in J$ ise sol tarafta $c_e$ sayılır ve sağ tarafta ayrıt aynı durumda $J \mathbin{\triangle} E^-$'dedir. $c_e < 0$ ise $c(E^-)$, $c_e$'yi içerir. $e \in J$ ise $e \notin J \mathbin{\triangle} E^-$'dir ve iki tarafta da $c_e$ vardır. $e \notin J$ ise $e \in J \mathbin{\triangle} E^-$'dir ve iki tarafta da $c_e + \lvert c_e \rvert = 0$ vardır. Bütün ayrıtlar üzerinden toplam @eq:wmat-join-negative eşitliğidir.

$J \mapsto J \mathbin{\triangle} E^-$ dönüşümü $T$-birleşimlerini $(T \mathbin{\triangle} T^-)$-birleşimlerine götürür ve aynı dönüşüm onları geri götürür. $c(E^-)$ sayısı sabittir. Demek ki $J$, ancak ve ancak $J \mathbin{\triangle} E^-$ öbür küme ve $\lvert c_e \rvert$ maliyetleri için bir en ucuz birleşimse $c$ için bir en ucuz $T$-birleşimidir. Bu maliyetler negatif değildir ve @thm:wmat-t-join böyle bir birleşim bulur.

2. $J$ bir en ucuz $T$-birleşimi ve $C$ bir döngü olsun. @eq:wmat-join-sum gereğince $J \mathbin{\triangle} C$ kümesi bir $T$-birleşimidir. Maliyeti $c(J) - c(C \cap J) + c(C \setminus J)$'dir ve bu en az $c(J)$'dir. Şimdi koşul her döngü için geçerli ve $J'$ herhangi bir $T$-birleşimi olsun. $J \mathbin{\triangle} J'$'de her derece çifttir. Bu yüzden ortak ayrıtı olmayan $C_1, \dots, C_k$ döngülerinden oluşur. $C_i$'de $J$'nin dışındaki ayrıtlar $J'$'nün ayrıtlarıdır. Demek ki
$$ c(J') - c(J) = \sum_{i=1}^{k} \bigl( c(C_i \setminus J) - c(C_i \cap J) \bigr) \ge 0 . $$
:::

::: solution exr:wmat-triangle-inequality
$u, v, w$ farklı üç köşe olsun. $c_{uv} \le c_{uw} + c_{wv}$ ile $c_{uw} \le c_{uv} + c_{vw}$'yi toplayın. Bu $0 \le 2 c_{vw}$ verir. Demek ki hiçbir maliyet negatif değildir ve bütün değişkenler en küçük maliyetin yarısıyla başlar; bu en az 0'dır.

Bir turdan önce hiçbir $y_v$'nin negatif olmadığını varsayın. Bir $y_v$ değişkeni yalnızca $v$ tek bir köşe olan bir iç düğümse küçülür. O zaman $v$'nin ağacında dış olan bir ebeveyni ve dış olan bir çocuğu vardır. $u$ ve $w$, bu iki ayrıtın ebeveyndeki ve çocuktaki uçları olsun. $uv$ ve $vw$ ayrıtları sıkıdır. @prop:wmat-half-integral içindeki $p$ sayılarıyla bu, $p(u) + y_v = c_{uv}$ ve $y_v + p(w) = c_{vw}$ demektir. Ebeveyn ile çocuk, en dıştaki farklı düğümlerdir. Demek ki $uw$ ayrıtının gevşekliği şudur:
$$ c_{uw} - p(u) - p(w) \le c_{uv} + c_{vw} - p(u) - p(w) = 2 y_v . $$
Bu ayrıt iki dış düğümü birleştirir, bu yüzden sınır 2, $\varepsilon \le y_v$ verir. Turdan sonra $y_v - \varepsilon \ge 0$'dır. Algoritmanın sonunda hiçbir yarıçap negatif değildir.
:::

::: solution exr:wmat-planar-cut
1. Bir döngüyü dolaşın. $\delta(U)$'nun bir ayrıtı sizi $U$'dan dışarıya ya da geri götürür ve sonda başladığınız yerdesinizdir. Demek ki bu ayrıtların sayısı çifttir. Şimdi her döngünün $F$'de çift sayıda ayrıtı olsun. Bir kapsayan ağaç ve bir kök seçin. $U$, ağaçta kökten kendisine giden yolun $F$'de tek sayıda ayrıtı olan köşelerin kümesi olsun. Ağacın bir ayrıtı ancak ve ancak uçları farklı taraflardaysa $F$'dedir. Ağacın dışındaki bir $uv$ ayrıtı ağaçla bir döngü kapatır. Bu döngünün $F$'de çift sayıda ayrıtı vardır. Demek ki ancak ve ancak $u$'ya ve $v$'ye giden yolların paritesi farklıysa $uv \in F$'dir. Bir ilmek için iki ifade de yanlıştır. O hâlde $F = \delta(U)$'dur.

2. Bir $f$ yüzünün $F^* = \{ e^* : e \in F \}$'deki derecesi, $F$'nin ayrıtlarının $f$'de bulunan yanlarının sayısıdır. $f$'nin sınırı $G$'de tek bir kapalı yürüyüştür, çünkü $G$ bağlantılıdır ve yürüyüş her ayrıtı $f$'deki her yanı için bir kez kullanır. $F = \delta(U)$ ise bu yürüyüş $U$'nun içi ile dışı arasında çift sayıda kez geçer, bu yüzden derece çifttir. Şimdi bütün dereceler çift ve $C$ bir döngü olsun. $C$'nin içindeki bütün yüzlerin derecelerini toplayın. $F$'nin $C$'nin içindeki her ayrıtı iki kez, $C$ üzerindeki her ayrıtı bir kez sayılır. Toplam çifttir, bu yüzden $\lvert F \cap C \rvert$ çifttir.

3. $J = E \setminus F$ olsun. Her yüzde $F^*$'daki ve $J^*$'daki derecelerin toplamı $G^*$'daki derecedir. Demek ki ancak ve ancak $J^*$'da derecesi tek sayı olan yüzler tam olarak $T$'nin yüzleriyse $F^*$'daki bütün dereceler çifttir. Bu, $J^*$'ın bir $T$-birleşimi olduğunu söyler. Bir ilmek iki kez sayılır ve parite için önemi yoktur. $w(F) = w(E) - w(J)$ olduğundan bir en büyük kesim bir en ucuz $T$-birleşimine karşılık gelir.

Onu hesaplamak için $G^*$'ın her ilmeğini, ağırlığı negatifse $J$'ye koyun, değilse dışarıda bırakın. Öbür ayrıtlar için @eq:wmat-join-negative ve @thm:wmat-t-join kullanın. $G^*$ çizgesinin en çok $m + 1$ köşesi ve $m$ ayrıtı vardır, bu yüzden süre polinomdur.

4. Haritanın yüzleri üç yollu ABC, ABH ve BEH, dört yollu BCDE ve CDGF ile yedi yolu AC, CF, FG, GD, DE, EH ve HA olan dış yüzdür. Demek ki $T$'de ilk üç yüz ve dış yüz vardır. En ucuz birleşimde 9 km ile AB ve EH yolları vardır: AB, ABC ile ABH yüzlerini, EH de BEH ile dış yüzü birleştirir. Demek ki en büyük kesim $57 - 9 = 48$ km'dir. Tarafları A, B, D, F ve C, E, G, H'dir; AB ve EH dışındaki bütün yollar karşıya geçer.
:::

::: solution exr:wmat-thirty-points
Testimizin noktaları, tohumu sabit olan bir üreteçten gelir. Bir en ucuz eşlemenin maliyeti 2274'tür ve programa 54 tur gerekir. Dual çözümün değeri aynıdır ve 10 hendeği vardır; denetleyici onu kabul eder. Yukarı yuvarlanmış uzaklıklar üçgen eşitsizliğini sağlar, çünkü $\lceil a + b \rceil \le \lceil a \rceil + \lceil b \rceil$'dir. Demek ki @exr:wmat-triangle-inequality gereğince hiçbir yarıçap negatif değildir. Çalıştırmamızda en küçüğü $\frac32$'dir. Başka noktalar başka sayılar verir, ama yarıçaplar hiçbir zaman negatif olmaz.

Resim için önce her noktanın çevresine bir çember, sonra içten dışa doğru hendekleri çizin. Yuvarlama maliyetleri uzaklıklardan biraz büyük yapar, bu yüzden iki bölge çok küçük bir miktar örtüşebilir.
:::

::: solution exr:wmat-lean-duality
Eleman sayısı tek olan bir $S$ kümesi için $f(v) \notin S$ olan bir $v \in S$ vardır, çünkü öyle olmasaydı $f$, $S$'nin elemanlarını çiftlere ayırırdı. O zaman $v$'nin ve $f(v)$'nin terimlerinin ikisi de $z_S$ içerir. Demek ki her küme, bütün $v$'ler üzerinden toplama en az $2 z_S$ verir. $v$ üzerinden toplam eşlemenin her ayrıtını iki kez sayar ve 2 çarpanının nedeni budur.

```lean
import Mathlib

open Finset

variable {V : Type*} [DecidableEq V]

/-- A perfect matching leaves each odd set at least once. -/
theorem exists_crossing (f : V → V) (hf : ∀ v, f (f v) = v) (h0 : ∀ v, f v ≠ v)
    (S : Finset V) (hS : Odd S.card) : ∃ v ∈ S, f v ∉ S := by
  by_contra! h
  have h2 : ∑ _v ∈ S, (1 : ZMod 2) = 0 :=
    Finset.sum_involution (fun v _ => f v) (fun _ _ => by decide)
      (fun v _ _ => h0 v) (fun v hv => h v hv) (fun v _ => hf v)
  rw [Finset.sum_const, nsmul_one, ZMod.natCast_eq_zero_iff_even] at h2
  exact (Nat.not_even_iff_odd.mpr hS) h2

theorem weak_duality [Fintype V] (f : V → V) (hf : ∀ v, f (f v) = v) (h0 : ∀ v, f v ≠ v)
    (c : V → V → ℝ) (y : V → ℝ) (O : Finset (Finset V)) (hO : ∀ S ∈ O, Odd S.card)
    (z : Finset V → ℝ) (hz : ∀ S ∈ O, 0 ≤ z S)
    (h : ∀ v, y v + y (f v) + ∑ S ∈ O, (if (v ∈ S ↔ f v ∈ S) then 0 else z S)
      ≤ c v (f v)) :
    2 * (∑ v, y v + ∑ S ∈ O, z S) ≤ ∑ v, c v (f v) := by
  have hy : ∑ v, y (f v) = ∑ v, y v :=
    Equiv.sum_comp (Function.Involutive.toPerm f hf) y
  have hS : ∀ S ∈ O, 2 * z S ≤ ∑ v, (if (v ∈ S ↔ f v ∈ S) then 0 else z S) := by
    intro S hS
    obtain ⟨v, hv, hfv⟩ := exists_crossing f hf h0 S (hO S hS)
    have hsub : ∑ w ∈ ({v, f v} : Finset V), (if (w ∈ S ↔ f w ∈ S) then 0 else z S)
        ≤ ∑ w, (if (w ∈ S ↔ f w ∈ S) then 0 else z S) := by
      apply Finset.sum_le_sum_of_subset_of_nonneg (Finset.subset_univ _)
      intro w _ _
      split_ifs
      · exact le_rfl
      · exact hz S hS
    rw [Finset.sum_pair (h0 v).symm] at hsub
    simp only [hf, hv, hfv, true_iff, iff_true, ite_false] at hsub
    linarith
  have hsum := Finset.sum_le_sum fun v (_ : v ∈ univ) => h v
  rw [Finset.sum_add_distrib, Finset.sum_add_distrib, hy, Finset.sum_comm] at hsum
  have := Finset.sum_le_sum hS
  rw [← Finset.mul_sum] at this
  linarith
```
:::
