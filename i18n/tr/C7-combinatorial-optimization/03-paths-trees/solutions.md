---
title: Çözümler
source: content/C7-combinatorial-optimization/03-paths-trees/solutions.md
source_hash: "f1350c58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spst-opening
1. G, 17 derinliğinde asılı durur. D düğümü artık $\min(6 + 7, 9 + 4) = 13$ derinliğinde, G ise $\min(13 + 4, 11 + 6) = 17$ derinliğindedir. Dört en kısa rota vardır: A, C, D, G ve A, B, E, D, G ve A, H, E, D, G ve A, C, F, G.
2. Evet, her yolun uzunluğu en az, iki ucundaki sayıların farkı kadardır. Liste, A'dan G'ye giden hiçbir rotanın 13'ten kısa olmadığını ispatlar. Bu doğrudur ama en iyi sınır değildir.
3. Bütün derinlikler yarıya iner ve aynı ipler gergin olur.
:::

::: answer chk:spst-potentials
1. A, H, E, D, G için bunlar 2, 0, 0, 0'dır, toplamları 2'dir ve rota 17 km'dir. D'den C'ye giden yay için $5 + 11 - 6 = 10$'dur.
2. Yaylar $\pi(w) - \pi(v) \le 3$ ve $\pi(v) - \pi(w) \le -2$ olmasını ister. Demek ki fark, uçlar dâhil 2 ile 3 arasındaki herhangi bir sayıdır. $-4$ maliyeti için en çok 3 ve en az 4 olmalıdır ki bu olanaksızdır. İki yay, maliyeti $-1$ olan bir döngü oluşturur.
3. Yalnızca A, C, D ve G. Bitmiş her $v$ kasabası için $\delta(A, v) + \delta(v, G) \le 15$'tir, dolayısıyla $v$ bir en kısa rotanın üzerindedir ve yalnızca bir en kısa rota vardır. Her anda yalnızca bir açık kasabanın toplamı 15'tir, dolayısıyla beraberlikler önemli değildir.
:::

::: answer chk:spst-cut-packing
1. A'dan uzaklıkların 9'a kadar olan katmanlarını alın: beş kez $\{A\}$, bir kez $\{A, B, H\}$ ve üç kez $\{A, B, C, H\}$.
2. Uzunluğu $2.5$ olan bir yay, kesimlerin en çok ikisinde bulunabilir. Demek ki tam sayılı paketlemenin sınırı, aşağı yuvarlanmış uzunluklar için olanla aynıdır; bunlar 4 ve 5 km'lik yollar için 2, 6 km'lik yollar için 3'tür. Bunlarla uzaklık $3 + 2 + 2 = 7$'dir, dolayısıyla 7 kesim sığar. Gerçek ağırlıklarla en büyük toplam, uzaklık olan $7.5$'tir.
3. Üç kez $\{A\}$, üç kez $\{A, B, H\}$, bir kez $\{A, B, C, H\}$, iki kez $\{A, B, C, E, H\}$, iki kez $\{A, B, C, E, F, H\}$ ve dört kez G dışında bütün kasabalar. Bunlar birlikte 15 kesimdir.
:::

::: answer chk:spst-mean-cycle
1. $c, d$ döngüsünün ortalaması artık $4/2 = 2$'dir. Demek ki $a, b, c$ döngüsünden $\mu^* = 5/3$ olur.
2. Bir en ucuz ayrıtın maliyetidir. Bu ayrıtın iki yayı, ortalaması bu olan bir döngü oluşturur ve herhangi bir döngünün ortalaması en az yaylarının en küçük maliyetidir.
3. $-c$ maliyetleri için ortalaması en küçük olan bir döngü bulun.
:::

::: answer chk:spst-tree-polytope
1. $U = \{B, E, H\}$ eşitsizliğini: kümenin üç yolunun toplamı 3'tür ve $\lvert U \rvert - 1 = 2$'dir.
2. BE, BH, DE, DG ve FG yolları 4 km'dir ve döngü oluşturmaz. AB ve BC ile birlikte 30 km'lik bir ağaç oluştururlar. $z_V = 5$ ve $U = \{B, D, E, F, G, H\}$ için $z_U = -1$ alın. Değer $5 \cdot 7 - 1 \cdot 5 = 30$'dur. $U$'nun dışında her yol en az 5 km, içinde en az 4 km'dir.
3. Öbürlerinden çıkar. $v$'deki bir ilmek için $U = \{v\}$, $x_e = 0$ verir. Başka bir ayrıt ve $n \ge 3$ için $U$ olarak $e$'nin iki ucunu alın. O zaman $x_e \le x(E[U]) \le 1$ olur. $n = 2$ için $x(E) = 1$'dir.
:::

::: answer chk:spst-cut-relaxation
1. $\frac n2$'dir. $x_e = \frac{1}{n-1}$ olan vektör olurludur, çünkü $k$ köşeli bir kümenin sınırını $k(n-k) \ge n - 1$ ayrıt geçer. Değeri $\frac{n(n-1)}{2} \cdot \frac{1}{n-1} = \frac n2$'dir. $y_{\{v\}} = \frac12$ dual çözümünün değeri aynıdır.
2. $e$ ayrıtı olmadan ağaç iki parçaya ayrılır. Aralarındaki kesim yalnızca $e$'yi içerir, dolayısıyla her ayrıt için $x_e \ge 1$ olur. Demek ki değer $c(E)$'dir. Üçgen için gevşetmenin değeri $\frac32$'dir ve bir kapsayan ağacın maliyeti 2'dir.
3. $19 \le 31 \le 2 \cdot \frac78 \cdot 19 = 33.25$.
:::

::: answer chk:spst-arborescences
1. $r \to 2$, $2 \to 3$, $3 \to 1$ ve $3 \to 4$ yaylı köklü yönlü ağaç hâlâ en ucuz olanlardan biridir. İlk daraltmadan sonra $w$'ye giren en ucuz yay, maliyeti $5 - 2 = 3$ olan $4 \to w$ yayıdır ve $w \to 4$ ile bir döngü oluşturur. İkinci daraltma $r \to 2$'ye $4 - 3 = 1$ maliyetini verir. Demek ki $y_{\{1\}} = 3$, $y_{\{2\}} = 2$, $y_{\{3\}} = 1$, $y_{\{4\}} = 4$, $y_{\{1,2,3\}} = 3$ ve $y_{\{1,2,3,4\}} = 1$ olur ve toplam 14'tür.
2. Her köklü yönlü ağacın $v$'ye giren tam olarak bir yayı vardır. Demek ki her birinin maliyeti 1 artar ve en ucuz olanlar aynı kalır.
3. @eq:spst-arborescence-bound zincirinin son adımında. Bir köklü yönlü ağaç, iki ya da daha çok köşeli bir kümeye birkaç kez girebilir. O zaman eşitsizlik için $y_U \ge 0$ gerekir.
:::

::: answer chk:spst-disjoint
1. Bir. $\{1\}$'e artık yalnızca $2 \to 1$ yayı girer, dolayısıyla iki tane yoktur. $r \to 2$, $2 \to 1$, $1 \to 3$ yayları bir tane oluşturur.
2. Üç. $r$, 1, 2, 3 yolunun üç kopyası, ortak yayı olmayan köklü yönlü ağaçlardır. Daha fazlası olanaksızdır, çünkü $\{1\}$'e yalnızca üç yay girer.
3. $r$, 1, 2 köşelerini, $r \to 1$ ve $2 \to 1$ yaylarını ve iki tane $1 \to 2$ yayını alın. 1'e iki yay, 2'ye iki yay girer, ama $\{1, 2\}$'ye yalnızca bir yay girer.
:::

::: answer chk:spst-computing
1. Evet. Liste olurludur, çünkü iki olurlu listenin ortalamasıdır. Yolun maliyeti 15'tir ve $15 - 0 = 15$'tir.
2. Optimalliğin ispatı yalnızca eşitsizlikleri ve iki toplamı kullanır ve denetleyici bunların hepsini test eder. $\pi$'nin nereden geldiği önemli değildir.
3. $7 \cdot 9 = 63 > 12 \cdot 5 = 60$, dolayısıyla küçük olan ortalama $12/9$'dur.
:::

## Alıştırmalar

::: solution exr:spst-one-negative
$s, a, b, t$ yolunun maliyeti $2 + 3 + 2 = 7$'dir. $s$'den uzaklıklar $\pi(s) = 0$, $\pi(a) = 2$, $\pi(b) = 5$ ve $\pi(t) = 7$'dir. Bunlar bir olurlu potansiyel oluşturur: $s \to b$ yayında $5 \le 6$, $b \to a$ yayında $2 - 5 = -3 \le -2$, $a \to t$ yayında $5 \le 7$'dir. $s \to a$, $a \to b$ ve $b \to t$ yayları sıkıdır. Demek ki hiçbir yolun maliyeti 7'den küçük değildir.
:::

::: solution exr:spst-mean-shift
Her döngünün ortalaması 1 artar, dolayısıyla $\mu^*$ 1 artar ve en küçük ortalamalı döngüler aynıdır. En kısa yollar değişebilir, çünkü daha çok yayı olan bir yol daha çok artar. $s \to a$ ve $a \to t$'nin maliyeti 1, $s \to t$'ninki $2.5$ ise $a$ üzerinden giden yol en kısadır. Değişiklikten sonra onun maliyeti 4, tek yayınki $3.5$'tir.
:::

::: solution exr:spst-two-guesses
İkisine de izin vardır. İkisi de $t$'de 0'dır. Bir adım birinci tahmini tam olarak 1 değiştirir, yukarı ya da aşağı. Üçgen eşitsizliği gereğince düz doğru boyunca uzaklığı ise en çok 1 değiştirir. $s$'den $t$'ye uzaklık 20'dir ve $(-1, 0)$'ın $s$'den uzaklığı 1'dir. Birinci tahmin orada $11 + 10 = 21$'dir ve $1 + 21 > 20$ olduğundan @thm:spst-astar gereğince nokta hiçbir zaman bitirilmez. İkinci tahmin $\sqrt{11^2 + 10^2} = \sqrt{221} < 15$'tir ve $1 + 15 < 20$ olduğundan nokta bitirilir.

Izgaranın sonsuz çoklukta noktası vardır, ama yalnızca $\delta(s, v) \le 20$ olanlar rol oynar.
:::

::: solution exr:spst-k4
Köşeler kapsayan ağaçlardır ve $4^2 = 16$ tanedir (@thm:cayley-formula). Bunların dördü yıldızdır. Merkezden geçen üç üçgen yıldızın iki ayrıtını içerir, dolayısıyla üç eşitsizlik sıkıdır. Öbür on ikisi üç ayrıtlı yollardır. Bir $a, b, c, d$ yolunun $abc$ ve $bcd$ üçgenlerinde iki, öbürlerinde bir ayrıtı vardır. Demek ki iki eşitsizlik sıkıdır.
:::

::: solution exr:spst-max-potential
1. $\pi_1$ ve $\pi_2$ olurlu olsun ve $a = (v, w)$ bir yay olsun. O zaman $i = 1, 2$ için $\pi_i(w) \le \pi_i(v) + c(a) \le \max(\pi_1(v), \pi_2(v)) + c(a)$ olur, dolayısıyla maksimum olurludur. Minimum için $i$, $v$'deki değeri küçük olan indis olsun. O zaman $\min(\pi_1(w), \pi_2(w)) \le \pi_i(w) \le \pi_i(v) + c(a)$ olur.
2. $s$'den $v$'ye giden bir en kısa yol boyunca eşitsizlikleri toplamak $\pi(v) \le \delta(s, v)$ verir. $v$'den $t$'ye giden bir en kısa yol boyunca $\pi(t) - \pi(v) \le \delta(v, t)$, dolayısıyla $\pi(v) \ge \delta(s, t) - \delta(v, t)$ elde ederiz. İki sınırın kendileri de $s$ ve $t$'de doğru değerleri alan olurlu potansiyellerdir. Bunlar @fig:spst-opening içindeki iki resimdir.
:::

::: solution exr:spst-ratio
$\lambda^*$ en küçük oran olsun. Bir $\lambda$ sayısı için $c - \lambda \tau$ maliyetlerinin ancak ve ancak $\lambda^* < \lambda$ ise bir negatif döngüsü vardır. Her oran $-C$ ile $C$ arasındadır, çünkü her $C'$ döngüsü için $\lvert c(C') \rvert \le C \lvert C' \rvert \le C \tau(C')$ olur. İki farklı oranın paydaları en çok $nT$'dir, dolayısıyla aralarındaki fark en az $1/(nT)^2$'dir.

$-C$'den $C + 1$'e kadar olan aralıkla başlayın. $\lambda = C + 1$ için test bir döngü verir. Sonra tekrar tekrar orta noktayı test edin ve içinde $\lambda^*$ olan yarıyı tutun. Demek ki alt uç her zaman en çok $\lambda^*$'dır ve en son bulunan döngünün oranı üst ucun altındadır. Aralık $1/(nT)^2$'den kısa olunca durun. Son döngünün oranı ve $\lambda^*$ ikisi de aralıktadır, dolayısıyla eşittirler. Testlerin sayısı yaklaşık $\log_2 \bigl( (2C + 1)(nT)^2 \bigr)$'dir ve bu $O(1 + \log(nCT))$'dir. $\lambda$ sayıları, paydası 2'nin bir kuvveti olan kesirlerdir ve test, bir çarpmadan sonra tam sayılar kullanabilir.
:::

::: solution exr:spst-uniform
$k$ köşeli bir $U$ kümesinin $k(k-1)/2$ ayrıtı vardır, dolayısıyla $x(E[U]) = \frac{k(k-1)}{2} \cdot \frac 2n = \frac kn (k-1) \le k - 1$ olur. $k \ge 2$ için eşitlik yalnızca $k = n$ iken sağlanır ve bu, $x(E) = n - 1$ denklemidir. Demek ki en az iki köşeli bir $U \ne V$ kümesinin hiçbir eşitsizliği sıkı değildir. Bütün $\chi^T$ vektörlerinin ortalaması, simetri gereğince her ayrıtta aynı sayıdır ve toplamı $n - 1$'dir. Demek ki her eleman $(n - 1) / \frac{n(n-1)}{2} = \frac 2n$'dir ve $x$ bu ortalamadır.
:::

::: solution exr:spst-ring-corners
Döngünün bir kesiminde en az iki ayrıt vardır. İki $e \ne f$ ayrıtı için, ikisini de çıkarmak geriye iki parça bırakır ve aralarındaki kesim tam olarak $\{e, f\}$'dir. Demek ki ikişer ayrıtın kısıtları kesimler arasındadır ve $x \ge 0$ olduğundan öbürlerinin hepsini gerektirir.

$x$ bir köşe olsun. En çok bir koordinat $\frac12$'nin altındadır, çünkü böyle iki koordinatın toplamı 1'in altında olurdu. Önce bütün koordinatlar en az $\frac12$ olsun. Bazıları daha büyükse onları içeren bütün kısıtlar kesin eşitsizlik olarak sağlanır ve böyle bir koordinatı yukarı ve aşağı oynatabiliriz. Demek ki hepsi $\frac12$'dir. Şimdi $x_e < \frac12$ olsun. O zaman her $f \ne e$ için $x_f \ge 1 - x_e > \frac12$ olur. Böyle iki $f$ arasındaki kısıtlar kesin eşitsizlik olarak sağlanır, dolayısıyla bir köşede $x_f = 1 - x_e$ olur. $x_e > 0$ ise $x_e$'nin yerine $x_e \pm \varepsilon$ ve her $x_f$'nin yerine $x_f \mp \varepsilon$ koyabiliriz. Demek ki $x_e = 0$'dır ve öbür bütün koordinatlar 1'dir.

Tersine, bu $n + 1$ vektör köşedir. $n \ge 3$ olduğundan, bütün koordinatları $\frac12$ olan vektör, bütün ikililer için $x_e + x_f = 1$ sisteminin tek çözümüdür. Bir koordinatı 0 olan vektör, $x_e = 0$ ve bütün $f \ne e$ için $x_e + x_f = 1$ sisteminin tek çözümüdür. Bir koordinatı 0 olan $n$ vektör, kapsayan ağaçlardır.
:::

::: solution exr:spst-dimension
Önce $b = 1$ olsun. Bütün $\chi^T$ vektörleri için $ax = \beta$ sağlansın. $m = 1$ ise bir ağaç vardır ve boyut $0 = m - b$'dir. Aksi hâlde $e \ne f$ iki ayrıt ve $C$ ikisinden de geçen bir döngü olsun. $C \setminus \{e\}$ yolu bir $T$ kapsayan ağacının içindedir. O zaman $T' = (T \setminus \{f\}) \cup \{e\}$ de bir kapsayan ağaçtır, çünkü $f$, $e$'nin kapattığı döngünün üzerindedir. Demek ki $a_e - a_f = a(\chi^{T'} - \chi^T) = 0$ olur. Dolayısıyla bütün $a_e$'ler eşittir ve her denklem $x(E) = n - 1$'in bir katıdır. @lem:pldy-dimension gereğince boyut $m - 1$'dir.

Genel durumda her döngü bir bloğun içindedir. Demek ki bir ayrıt kümesi, ancak ve ancak her bloktaki parçası o bloğun bir kapsayan ağacıysa $G$'nin bir kapsayan ağacıdır. Politop, blokların politoplarının çarpımıdır ve boyutlar toplanarak $\sum_i (m_i - 1) = m - b$ verir.
:::

::: solution exr:spst-free-root
$S = \sum_a \lvert c(a) \rvert$ ve $M = 2S + 1$ olsun. Bir $q$ köşesi ve $q$'dan her köşeye maliyeti $M$ olan bir yay ekleyin ve $q$ köklü bir en ucuz köklü yönlü ağaç bulun. $D$'nin, kökü bir $v$ köşesi olan bir $F$ köklü yönlü ağacı varsa $F$ ile $q \to v$ yayının toplam maliyeti en çok $M + S$'dir. $q$'dan çıkan $j \ge 2$ yayı olan bir köklü yönlü ağacın maliyeti en az $2M - S > M + S$'dir. Demek ki en ucuz olanın bir $q \to v$ yayı vardır ve geri kalanı, bütün kökler üzerinden $D$'nin bir en ucuz köklü yönlü ağacıdır. Sonuçta $q$'dan çıkan iki ya da daha çok yay varsa hiçbir kök mümkün değildir.
:::

::: solution exr:spst-acyclic
Her $v \ne r$ için ona giren bir yay seçin. $D$'de döngü olmadığından bu yaylar arasında da döngü yoktur. Demek ki @alg:spst-edmonds-arborescence algoritmasından önceki gözlem gereğince her seçim bir köklü yönlü ağaçtır. (İlmek yoktur ve $r$'ye giren bir yay bir döngü kapatırdı, çünkü her köşeye $r$'den ulaşılabilir.) Tersine, her köklü yönlü ağaç böyle bir seçimdir. Maliyet köşeler üzerinden bir toplamdır ve her köşenin yayı bir en ucuz yay olduğunda en küçüktür. En ucuz köklü yönlü ağaçların sayısı, $v$'ye giren en ucuz yayların sayılarının bütün $v \ne r$ üzerinden çarpımıdır.
:::

::: solution exr:spst-menger
Yollar varsa her birinin $U$'ya giren bir yayı vardır ve bu yaylar farklıdır. Tersine, koşul sağlansın. $t$'den, $r$ ve $t$ dışındaki her köşeye $k$ yay ekleyin. $U$, $r$'yi içermeyen ve boş olmayan bir küme olsun. $t \in U$ ise varsayım gereğince $U$'ya en az $k$ yay girer. $t \notin U$ ise $t$'den $U$'nun bir köşesine giden $k$ yeni yay $U$'ya girer. @thm:spst-disjoint-arborescences gereğince yeni yönlü çizgenin, $r$ köklü ve ortak yayı olmayan $k$ köklü yönlü ağacı vardır. Bunların her biri $r$'den $t$'ye bir yol içerir. Bu yol $t$'de bittiği için $t$'den çıkan hiçbir yayı kullanmaz. Demek ki bütün yayları eskidir ve $k$ yolun ortak yayı yoktur.
:::

::: solution exr:spst-path-polyhedron
$R$ çözüm kümesi, $D$ de bütün $p + q$ vektörlerinin kümesi olsun. @thm:spst-partition teoreminin ispatını izleriz. $s$'den $t$'ye giden bir yolun her kesimde bir yayı vardır, dolayısıyla $D \subseteq R$ olur. $D$ kümesi, $a \ge 0$ olan sonlu sayıda $ax \ge \beta$ eşitsizliğiyle betimlenir. @thm:spst-cut-packing teoreminin @sec:spst-cut-packing kısmındaki gerçek sayılı biçimi gereğince, her $a \ge 0$ için $ax$'in $R$ üzerindeki minimumuna köşe tekrarı olmayan bir yolla ulaşılır. Onun vektörü $D$'dedir, dolayısıyla minimum en az $\beta$'dır. Demek ki $R \subseteq D$ olur.

$D$'nin bir köşesinde $q = 0$'dır ve bu, dışbükey örtünün bir köşesidir, yani bir $\chi^P$ vektörüdür. Tersine, $y, z \in R$ olmak üzere $\chi^P = \frac12(y + z)$ olsun. $P$'nin dışında $y$ ve $z$'nin ikisi de 0'dır. $P$'nin her $a$ yayı için $U$, $P$ üzerinde bu yaydan önceki köşelerin kümesi olsun. $P$'nin yalnızca bir yayı $U$'dan çıkar, dolayısıyla $y_a \ge 1$ ve $z_a \ge 1$ olur. Demek ki $y = z = \chi^P$ olur ve $\chi^P$ bir köşedir.
:::

::: solution exr:spst-few-cuts
$v \ne r$ olan $n - 1$ tane $\{v\}$ kümesine ve bir köşeye daraltılan kümelere birer sayı verilir. Her daraltma en az bir köşeyi kaldırır. Başta $n$ köşe vardır ve sonda en az ikisi, $r$ ve bir köşe daha, kalır. Demek ki en çok $n - 2$ daraltma ve en çok $(n - 1) + (n - 2) = 2n - 3$ küme vardır.

Örnek için köşeler, $m = n - 1$ olmak üzere, $r, 1, \dots, m$ olsun. $1 \le i < m$ için maliyeti 1 olan $i \to i + 1$ ve maliyeti $i$ olan $i + 1 \to 1$ yaylarını, ayrıca maliyeti $n$ olan $r \to 1$ yayını alın. $m = 1$ için bir küme vardır. $m \ge 2$ olsun. 1. turda her köşeye giren en ucuz yayın maliyeti 1'dir, dolayısıyla her $\{v\}$ 1 sayısını alır. $1 \to 2$ ve $2 \to 1$ yayları tek döngüyü oluşturur. Çıkarmadan sonra $i \to i + 1$ yaylarının maliyeti 0, $i + 1 \to 1$ yaylarınınki $i - 1$, $r \to 1$'inki $n - 1$'dir. 2. turda $\{1, 2\}$ kümesi bir köşedir. Ona giren en ucuz yay 3'ten çıkar, maliyeti 1'dir ve $2 \to 3$ yayıyla bir döngü oluşturur. Böylece $i < m$ olan $i$. tur, $\{1, \dots, i\}$'ye 1 sayısını verir, 1'e giren ve kalan her yayın maliyetini 1 düşürür ve $\{1, \dots, i + 1\}$'i daraltır. $m$. turda $\{1, \dots, m\}$'ye yalnızca $r \to 1$ girer ve maliyeti $n - (m - 1) = 2$'dir. Demek ki tek köşeli $m$ kümenin ve daha büyük $m - 1$ kümenin sayıları pozitiftir ve $2m - 1 = 2n - 3$'tür.
:::

::: solution exr:spst-forest-system
$c$ maliyetleri tam sayı olsun ve $cx$'in en büyüğünü arayın. Dual programda, her ayrıt için $\sum_{U : \, e \in E[U]} z_U \ge c_e$ olan $z_U \ge 0$ sayıları vardır ve program $\sum_U (\lvert U \rvert - 1) z_U$'nun en küçüğünü arar. Kruskal algoritmasını $c_e > 0$ olan ayrıtlar üzerinde azalan maliyet sırasıyla çalıştırın. $f_1, \dots, f_k$, $F$ ormanının ayrıtları olsun ve $U_i$ ile $p(i)$, @thm:spst-tree-polytope teoreminin ispatındaki gibi olsun. $z_{U_i} = c(f_i) - c(f_{p(i)})$ alın; $U_i$ sonraki hiçbir kümenin içinde değilse $z_{U_i} = c(f_i)$ alın. Bunlar negatif olmayan tam sayılardır.

$e$'nin maliyeti $c_e > 0$ ise ve $e$ bir ilmek değilse sonda iki ucu da aynı bileşendedir. $U_i$, bunları içeren ilk küme olsun. $e$ için toplam teleskopiktir ve $c(f_i)$ verir; $c(f_i) \ge c_e$ olur ve $e = f_i$ için eşitlik vardır. $c_e \le 0$ olan bir ayrıt hiçbir şey gerektirmez, çünkü $z \ge 0$'dır. $v$'deki pozitif maliyetli bir ilmek için $z_{\{v\}}$'yi yeterince büyük alın. Amaç fonksiyonundaki çarpanı 0'dır. Önceki gibi $c(F) = \sum_U (\lvert U \rvert - 1) z_U$ olur. Demek ki $F$ ve $z$ optimaldir ve $z$ bir tam sayılı çözümdür. Dolayısıyla sistem tümüyle dual tam sayılıdır.

Tam sayılar olmadan aynı akıl yürütme, her gerçek $c$ için $cx$'in sistem üzerindeki maksimumuna bir ormanla ulaşıldığını gösterir. @thm:spst-tree-polytope teoreminin ispatındaki gibi, sistem ormanların dışbükey örtüsünü betimler.
:::

::: solution exr:spst-tree-facets
$Q$ politop olsun. $b = 1$ ile @exr:spst-dimension gereğince boyutu $m - 1$'dir; burada $m = \lvert E \rvert$. $H = (U, E[U])$ olsun ve $K$, $U$ bir $u$ köşesine daraltılıp $H$'nin ayrıtları silindiğinde $G$'den elde edilen çizge olsun. $S$, $Q$'nun $x(E[U]) = \lvert U \rvert - 1$ yüzü olsun.

$H$ bağlantılı değilse hiçbir kapsayan ağacın $E[U]$'da $\lvert U \rvert - 1$ ayrıtı yoktur, dolayısıyla $S$ boştur ve faset değildir. Şimdi $H$ bağlantılı olsun. Bir $T$ kapsayan ağacı ancak ve ancak $T \cap E[U]$, $H$'nin bir kapsayan ağacıysa $S$'dedir ve o zaman $T$'nin öbür ayrıtları $K$'nin bir kapsayan ağacını oluşturur. Tersine, $H$'nin bir kapsayan ağacı ile $K$'nin bir kapsayan ağacı birlikte $G$'nin bir kapsayan ağacını oluşturur. Demek ki $S$, $H$ ve $K$'nin politoplarının çarpımıdır. @exr:spst-dimension gereğince boyutu $\lvert E[U] \rvert - b(H) + (m - \lvert E[U] \rvert) - b(K) = m - b(H) - b(K)$'dir; burada $b$ blokları sayar. Demek ki $S$ ancak ve ancak $b(H) = b(K) = 1$ ise bir fasettir. $H$ için bu, $H$'nin kesim köşesi olmadığı anlamına gelir.

$K$ için önce bir $v \ne u$ köşesine bakın. $G - v$ çizgesi bağlantılıdır ve $K - v$ ondan bir daraltmayla elde edilir. Demek ki $K - v$ bağlantılıdır ve $v$ kesim köşesi değildir. $K - u$ çizgesi $G - U$'dur. Demek ki $K$'nin ancak ve ancak $G - U$ bağlantılıysa kesim köşesi yoktur.
:::

::: solution exr:spst-frank
*Koşullar gereklidir.* Bir dallanmanın her köşeye en çok bir yayı girer. İki ucu da $U$'da olan en çok $\lvert U \rvert - 1$ yayı vardır, çünkü bu yaylar döngü içermez: $U$'nun bir köşesine bunların hiçbiri girmez. Bunu $k$ dallanma için toplayın.

*Koşullar yeterlidir.* $U = \{v\}$ için ikinci koşul, ilmek olmadığını söyler. Bir $r$ köşesi ve her $v \in V$ için $r$'den $v$'ye $k - \lvert \delta^-(v) \rvert \ge 0$ yay ekleyin. Şimdi her $v \in V$ köşesine tam olarak $k$ yay girer. $U \subseteq V$ boş olmasın. Bitişi $U$'da olan yayların sayısı $k \lvert U \rvert$'dur. İki ucu da $U$'da olanlar en çok $k(\lvert U \rvert - 1)$ tanedir, dolayısıyla $U$'ya en az $k$ yay girer. @thm:spst-disjoint-arborescences gereğince $r$ köklü ve ortak yayı olmayan $k$ köklü yönlü ağaç vardır. Her birinin $\lvert V \rvert$ yayı vardır, dolayısıyla birlikte $k \lvert V \rvert$ yayları vardır ve bu, bütün yayların sayısıdır. Demek ki bütün yayları örterler. $r$'yi ve yaylarını silin. Her köklü yönlü ağaçtan geriye kalan bir dallanmadır ve $k$ dallanma $A$'yı örter.
:::

::: solution exr:spst-random-potentials
Bir $(v, w)$ yayı ve her $u$ için $\delta(u, w) \le \delta(u, v) + c(v, w)$ olur. $u$ üzerinden minimum almak $\pi(w) \le \pi(v) + c(v, w)$ verir. Tahmin $h(v) = \pi(t) - \pi(v)$'dir. $t$'de 0'dır ve $-h$, $\pi$'den bir sabit kadar farklıdır.

Paketin programından dört tahmin, bitirilen kasabalar sırasıyla verilerek, aşağıdadır.

| A'dan H'ye kadar $\pi$ | bitirilen kasabalar | sayı |
| --- | --- | --- |
| 16, 15, 11, 16, 15, 16, 20, 11 | A, B, E, H, C, D, G | 7 |
| 7, 6, 1, 6, 7, 6, 7, 3 | A, B, E, H, C, D, F, G | 8 |
| 18, 15, 12, 7, 11, 9, 3, 14 | A, B, H, C, E, F, D, G | 8 |
| 1, 6, 5, 7, 10, 9, 3, 6 | A, B, E, H, C, F, D, G | 8 |

1000 tahminin 24'ü dört kasaba, 33'ü beş, 135'i altı, 364'ü yedi ve 444'ü sekiz kasabanın hepsini bitirir. Hiçbir zaman dörtten az değildir. Arama bir en kısa yol döndürür, yolun bütün köşeleri bitmiştir ve tek en kısa rota olan A, C, D, G'nin dört kasabası vardır.
:::

::: solution exr:spst-lean-potential
İspat, yürüyüş üzerinden bir tümevarımdır. Ayrıtı olmayan bir yürüyüşün maliyeti 0'dır ve $s = t$'dir. Daha uzun bir yürüyüşün bir ilk ayrıtı vardır ve bu ayrıtın eşitsizliği ile geri kalanın eşitsizlikleri toplanır.

```lean
import Mathlib

variable {V : Type*} {G : SimpleGraph V}

/-- The cost of a walk is the sum of the costs of its steps. -/
def walkCost (c : V → V → ℝ) : {s t : V} → G.Walk s t → ℝ
  | _, _, .nil => 0
  | s, _, .cons (v := v) _ p => c s v + walkCost c p

theorem potential_le_walkCost (c : V → V → ℝ) (π : V → ℝ)
    (h : ∀ v w, G.Adj v w → π w - π v ≤ c v w) {s t : V} (p : G.Walk s t) :
    π t - π s ≤ walkCost c p := by
  induction p with
  | nil => simp [walkCost]
  | @cons u v w huv p ih =>
    have := h u v huv
    simp only [walkCost]
    linarith
```

Bir yönlü çizgedeki bir yürüyüş için de aynı yöntem işler.
:::
