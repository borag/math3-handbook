---
title: Çözümler
source: content/D3-graph-theory/02-general-matchings/solutions.md
source_hash: "1da468d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmat-odd-components
1. $K_{1,3}$ için $\nu = 1$ olur ve $S$ merkez alınınca $3 - 1 = 2$ bulunur, yani $\operatorname{def} = 2$. $P_5$ için $\nu = 2$ ve $S = \emptyset$ ile $\operatorname{def} = 1$ olur.
2. Değiştirme $ab$ ve $cd$ ayrıtlarını çıkarır, $rd$, $cb$ ve $af$ ayrıtlarını ekler. Yeni eşleme $\{rd, bc, af\}$ altı köşenin hepsini örter.
3. $G - S$ içindeki $n - \lvert S \rvert$ köşe bileşenlere ayrılır. Çift bileşenlerin toplamı çifttir, bu yüzden $\operatorname{odd}(G - S) \equiv n - \lvert S \rvert \equiv \lvert S \rvert \pmod 2$ olur.
:::

::: answer chk:gmat-tutte
1. Tek sayıda köşesi olan iki bileşen birleşip köşe sayısı çift olan bir bileşen olur. Öbür bileşenler değişmez.
2. $d$ köşesi $a$ ya da $c$ değildir, çünkü ikisi de $b$'ye komşudur. Bu yüzden $M_1$'in $d$ köşesindeki ayrıtı $ac$ değildir ve $G^*$'nin $ac$'den farklı bir ayrıtıdır.
3. Bir $uv$ ayrıtı çıkarılmış iki $K_4$ kopyası alın. Her kopyada $u$ ve $v$'ye komşu bir $z$ köşesi ekleyin ve iki $z$ köşesini bir ayrıtla, yani köprüyle birleştirin. Mükemmel bir eşleme köprüyü ve her kopyada $u$ ile $v$'yi öbür iki köşeye bağlayan iki ayrıtı alır.
:::

::: answer chk:gmat-tutte-berge
1. Değer $\nu = 1$ olur. Merkezden oluşan $S$ kümesi $\operatorname{def}_G(S) = k - 1 = (k + 1) - 2$ verir, yani bir engeldir.
2. $\{s_1 u_3, s_2 u_2, s_3 a, bc, de, gh\}$ eşlemesinin 6 ayrıtı vardır ve $u_1$'i örtmez.
3. Bu, @cor:gmat-barrier-maximum sonucunun 2. maddesidir: $S$'nin her köşesi tek bileşenlerden birine eşlenir.
:::

::: answer chk:gmat-factor-critical
1. $C_5$ için: $P_0 = v_1$ ve kapalı kulak $P_1 = C_5$. $K_5$ için: $P_0 = 1$, kapalı kulak $1\,2\,3\,1$, kapalı kulak $1\,4\,5\,1$ ve uzunluğu 1 olan kulaklar olarak diğer altı ayrıt.
2. $G - w$ çizgesinin mükemmel eşlemesi $\{xp, qy, st\}$'dir ve $G - t$ çizgesinin mükemmel eşlemesi $\{ws, xp, qy\}$'dir.
3. $v$'nin tek komşusu $u$ olsun ve $w$ üçüncü bir köşe olsun. $G - u$ içinde $v$ yalıtılmıştır, bu yüzden $G - u$ çizgesinin mükemmel eşlemesi yoktur.
:::

::: answer chk:gmat-gallai-edmonds
1. $K_{1,3}$ için: $D$ yaprakların kümesidir, $A$ merkezdir ve $C = \emptyset$. $P_4$ için: $D = A = \emptyset$ ve $C$, $P_4$'ün tamamıdır, çünkü $P_4$'ün mükemmel eşlemesi vardır.
2. Burada $n = 9$, $c(D) = 2$ ve $\lvert A \rvert = 1$, yani $\nu = (9 - 2 + 1)/2 = 4$.
3. $\{a_1 d_4, a_2 d_5, d_1 d_3, c_1 c_2, c_3 c_4\}$ eşlemesinin 5 ayrıtı vardır ve $d_2$'yi örtmez.
:::

::: answer chk:gmat-blossom
1. Döngü $r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$'dir ve tek köşeleri $a_1$, $a_2$ ve $a_3$'tür. Daraltmadan sonra çift olurlar.
2. Bir çiçek, daraltılmış çizgenin uzunluğu tek sayı olan bir döngüsüdür. Tümevarımla, köşelerinin her biri $G$'nin tek sayıda köşesini temsil eder ve tek sayıda tek sayının toplamı tek sayıdır.
3. Yol $B$'ye $c_4$'te girer. $b$'den $c_4$'e giden çift uzunluklu taraf $b\,c_1\,c_2\,c_3\,c_4$'tür, yani yükseltilmiş yol $r\,u\,b\,c_1\,c_2\,c_3\,c_4\,h\,g\,f$'dir.
:::

::: answer chk:gmat-gallai-identities
1. $P_5$ için: $\alpha = 3$, $\beta = 2$, $\nu = 2$ ve $\beta' = 3$. İki toplam da 5'tir.
2. Bir üçgenin herhangi bir ayrıtının iki ucu diğer iki ayrıtla örtülür, bu yüzden çıkarılabilir.
3. Her yaprağın kendi ayrıtı gerekir, yani $\beta' = k$. Ayrıca $\nu = 1$ ve $1 + k = n$.
:::

## Alıştırmalar

::: solution exr:gmat-tutte-small
1. $\nu = 1$ ve merkez, $\operatorname{def} = 4 - 1 = 3$ olan bir engeldir.
2. $\nu = 3$ ve $\emptyset$, $\operatorname{def} = 1$ olan bir engeldir.
3. $\nu = 3$: birleştiren ayrıt ve her üçgende bir ayrıt. Çizgenin mükemmel eşlemesi vardır, bu yüzden $\operatorname{def} = 0$ ve $\emptyset$ bir engeldir.
4. $\nu = 5$ ve $\{s, t\}$ bir engeldir: $G - \{s, t\}$ içinde $abc$, $def$, $hij$ ve $g$ olmak üzere tek sayıda köşesi olan dört bileşen vardır, yani $\operatorname{def} = 4 - 2 = 2$.
5. $\nu = 2$ ve iki köşeli parça, $\operatorname{def} = 5 - 2 = 3$ olan bir engeldir.

`Max` büyüklükleri verir ve her engel için `Odd`, $\nu = (n - \operatorname{odd} + \lvert S \rvert)/2$ değerini verir. `GallaiEdmonds` her durumda $A$ engelini verir.
:::

::: solution exr:gmat-find-barrier
$T$'nin her ayrıtının bir ucu $b$ ya da $d$'dir, bu yüzden bir eşlemenin en çok iki ayrıtı vardır ve $\{ab, de\}$ iki ayrıtlıdır. Yani $\nu(T) = 2$. $\{b, d\}$ kümesi çıkarılınca $a$, $f$, $c$, $e$ ve $g$ olmak üzere tek köşeli beş bileşen kalır, yani $\operatorname{def}_T(\{b, d\}) = 3 = 7 - 2 \cdot 2$. Bu bir engeldir.

@fig:gmat-gallai-edmonds içinde $n = 11$ ve $\nu = 5$, yani $\operatorname{def} = 1$. Çizge bağlantılıdır ve köşe sayısı tek sayıdır, bu yüzden $\operatorname{def}(\emptyset) = 1$. Çizgeden $a_1$ çıkarılınca $d_1 d_2 d_3$ ve diğer yedi köşe, tek sayıda köşesi olan bileşenlerdir, yani değer $2 - 1 = 1$. Çizgeden $a_1$ ve $a_2$ çıkarılınca $d_1 d_2 d_3$, $d_4$ ve $d_5$ tek sayıda köşesi olan bileşenlerdir ve $C$ çift sayıda köşesi olan bileşendir, yani değer $3 - 2 = 1$.
:::

::: solution exr:gmat-ge-path-star
$n$ çiftse $P_n$'in mükemmel eşlemesi vardır, bu yüzden $C$, $P_n$'in tamamıdır. $n$ tek sayıysa köşeleri $1, \dots, n$ diye numaralayın. $P_n - v$ çizgesinin ancak ve ancak $v$ tek sayıysa mükemmel eşlemesi vardır, çünkü o zaman iki parçanın da köşe sayısı çifttir. Yani $D$ tek konumların kümesi, $A$ çift konumların kümesi ve $C = \emptyset$. $k \ge 2$ için $K_{1,k}$ çizgesinde her en büyük eşlemenin bir ayrıtı vardır ve bu eşleme, biri dışında hiçbir yaprağı örtmez. Merkez her zaman örtülür. Yani $D$ yaprakların kümesi ve $A$ merkezdir.
:::

::: solution exr:gmat-tree-unique
$M$ ve $M'$ bir ağacın mükemmel eşlemeleri olsun. $M \mathbin{\triangle} M'$ içinde her köşenin derecesi 0 ya da 2'dir, yani ayrıtları ayrık döngüler oluşturur. Bir ağacın döngüsü yoktur, bu yüzden $M \mathbin{\triangle} M' = \emptyset$ ve $M = M'$.
:::

::: solution exr:gmat-petersen-minus
Dış döngüyü $0, \dots, 4$, kolları $i \,(i + 5)$ ve iç döngüyü $5\,7\,9\,6\,8\,5$ diye numaralayın. @thm:match-petersen gereğince $P$'nin mükemmel eşlemesi vardır, bu yüzden $\nu(P - v) \ge 4$ ve $P - v$'nin 9 köşesi vardır, yani $\nu(P - v) = 4$.

Petersen çizgesinin çapı 2'dir. Otomorfizmaları her ayrıtı her ayrıta ve uzaklığı 2 olan her ikiliyi böyle her ikiliye taşır. $u$ ve $v$ komşuysa $P$'nin bir mükemmel eşlemesini ve onun bir ayrıtını $uv$'ye taşıyan bir otomorfizmayı alın. Görüntüden $uv$ çıkarılınca $P - u - v$'nin mükemmel eşlemesi elde edilir. $u = 0$ ve $v = 2$ için $\{1\,6, 3\,4, 5\,8, 7\,9\}$ eşlemesi $P - u - v$ içinde mükemmeldir.
:::

::: solution exr:gmat-edge-through
$G' = G - x - y$ olsun ve $S' \subseteq V(G')$ alın. $S = S' \cup \{x, y\}$ yazın. @cor:gmat-petersen-again ispatındaki gibi, $G - S$'nin tek sayıda köşesi olan her bileşeni $S$'ye en az 3 ayrıt gönderir. $S$'nin köşelerinin en çok $3\lvert S \rvert$ ayrıt ucu vardır ve $xy$ ayrıtı bunların ikisini $S$ içinde kullanır. Yani $3 \operatorname{odd}(G - S) \le 3\lvert S \rvert - 2$ ve $\operatorname{odd}(G - S) \le \lvert S \rvert - 1$. $G$'nin köşe sayısı çifttir, bu yüzden $\operatorname{odd}(G - S)$ ile $\lvert S \rvert$ aynı pariteye sahiptir ve $\operatorname{odd}(G - S) \le \lvert S \rvert - 2$ olur. $G' - S' = G - S$ olduğundan bu, $\operatorname{odd}(G' - S') \le \lvert S' \rvert$ demektir. @thm:gmat-tutte gereğince $G'$'nin mükemmel eşlemesi vardır ve $xy$ ile birlikte $G$'nin mükemmel eşlemesi olur.
:::

::: solution exr:gmat-blossom-run
1\. tur: kökler 1, 2 ve 3'tür. 1 köşesi, başka bir ağaçta çift olan 2'yi tarar. Değiştirme $M = \{12, 45, 67, 89\}$ verir.

2\. tur: kök, tek serbest köşe olan 3'tür. 2, 4 ve 7'yi tarar. Bunlar tek olur, 1, 5 ve 6 çift olur. 1 köşesi yalnızca eşini tarar. 5 köşesi kendi ağacında çift olan 6'yı tarar. 5 ve 6'dan yukarı giden yollar 3'te buluşur, bu yüzden tabanı 3 olan $3\,4\,5\,6\,7$ çiçeği daraltılır ve 4 ile 7 çift olur. 6 köşesi yalnızca çiçeğin köşelerini tarar. 4 köşesi 8'i tarar, 8 tek olur ve 9 çift olur. 7 ve 9 köşeleri bir şey eklemez ve kuyruk boşalır.

Tek köşeler $A = \{2, 8\}$ verir ve $\nu = 4$. $G - A$ çizgesinin tek bileşenleri $\{1\}$, $\{3, 4, 5, 6, 7\}$ ve $\{9\}$'dur. Yani $\operatorname{def}(A) = 3 - 2 = 1 = 9 - 2 \cdot 4$ ve @eq:gmat-tutte-berge sağlanır.
:::

::: solution exr:gmat-cube-gallai
$Q_3$ küpü, 4'er köşeli iki parçası olan iki parçalı bir çizgedir ve mükemmel eşlemesi vardır. Yani $\nu = 4$, Kőnig teoremiyle $\beta = 4$, $\alpha = 8 - 4 = 4$ ve $\beta' = 8 - 4 = 4$.

Petersen çizgesinin mükemmel eşlemesi vardır, bu yüzden $\nu = 5$ ve $\beta' = 5$. Bir bağımsız kümenin dış 5-döngüsünde en çok 2, iç döngüde en çok 2 köşesi vardır ve $\{0, 2, 8, 9\}$ bağımsızdır. Yani $\alpha = 4$ ve $\beta = 10 - 4 = 6$.
:::

::: solution exr:gmat-factor-critical-condition
$G$ faktör-kritik, $S$ boş değil ve $v \in S$ olsun. $G - v$ için @thm:gmat-tutte gereğince $\operatorname{odd}(G - S) = \operatorname{odd}((G - v) - (S - v)) \le \lvert S \rvert - 1$. Tersine, koşul sağlansın ve $v$ bir köşe olsun. $S' \subseteq V(G - v)$ için $S = S' \cup \{v\}$ yazın. O zaman $\operatorname{odd}((G - v) - S') = \operatorname{odd}(G - S) \le \lvert S' \rvert$, yani @thm:gmat-tutte gereğince $G - v$'nin mükemmel eşlemesi vardır.
:::

::: solution exr:gmat-tutte-berge-from-tutte
@prop:gmat-deficiency-parity gereğince $d \equiv n \pmod 2$, bu yüzden $G'$'nin köşe sayısı $n + d$ çifttir. $S' \subseteq V(G')$ olsun. $S'$ yeni bir köşeyi içermiyorsa o köşe diğer hepsine komşudur, bu yüzden $G' - S'$ bağlantılıdır ya da boştur. Köşe sayısının paritesi $n + d - \lvert S' \rvert$ sayısınınkiyle aynıdır, bu da $\lvert S' \rvert$ sayısının paritesidir. Tek sayıysa $\lvert S' \rvert \ge 1$ ve $\operatorname{odd}(G' - S') \le 1 \le \lvert S' \rvert$ olur. Değilse $\operatorname{odd}(G' - S') = 0$. $S'$ bütün yeni köşeleri içeriyorsa $S = S' \cap V(G)$ olsun. O zaman $G' - S' = G - S$ ve $d$'nin tanımı gereğince $\operatorname{odd}(G - S) \le \lvert S \rvert + d = \lvert S' \rvert$.
:::

::: solution exr:gmat-factor-critical-ears
$P$'nin $H$ içindeki uçları $x$ ve $y$ olsun (kapalı kulak için $x = y$) ve iç köşeleri $x$'ten başlayarak sırayla $p_1, \dots, p_{2k}$ olsun. $v$, $H \cup P$'nin bir köşesi olsun. $v \in H$ ise $H - v$'nin bir mükemmel eşlemesi ile $p_1 p_2, \dots, p_{2k-1} p_{2k}$ ayrıtları işe yarar. $v = p_i$ ve $i$ tek sayıysa $p_1 p_2, \dots, p_{i-2} p_{i-1}$ ve $p_{i+1} p_{i+2}, \dots, p_{2k-2} p_{2k-1}$ ayrıtlarını, $p_{2k} y$ ayrıtını ve $H - y$'nin bir mükemmel eşlemesini alın. $i$ çiftse $x p_1$, $p_2 p_3, \dots, p_{i-2} p_{i-1}$ ve $p_{i+1} p_{i+2}, \dots, p_{2k-1} p_{2k}$ ayrıtlarını ve $H - x$'in bir mükemmel eşlemesini alın.
:::

::: solution exr:gmat-stability
$a \notin D(G)$ olduğundan $G$'nin her en büyük eşlemesi $M$, $a$'yı örter. $M$'nin $a$'daki ayrıtı çıkarılınca $G - a$'nın $\nu(G) - 1$ ayrıtlı bir eşlemesi kalır. $G - a$'nın $\nu(G)$ ayrıtlı bir eşlemesi, $G$'nin $a$'yı örtmeyen bir en büyük eşlemesi olurdu. Yani $\nu(G - a) = \nu(G) - 1$. Bu akıl yürütme, $v \in D(G)$'yi örtmeyen bir $M$'ye uygulanırsa $v \in D(G - a)$ olduğunu gösterir.

Şimdi $v \in D(G - a)$ olsun ve ipucundaki gibi $M'$, $b$ ve $N$'yi alın. $b = v$ ise iş biter. $M'$ $b$'yi örtmüyorsa $M' + ab$, $G$'nin $v$'yi örtmeyen bir en büyük eşlemesidir. Aksi hâlde $b$, $M' \mathbin{\triangle} N$ içinde $M'$'nin bir ayrıtıyla başlayan bir $Q$ yolunun ucudur. $Q$'nun ayrıt sayısı tek sayı olsaydı $N \mathbin{\triangle} Q$, $N$'den büyük bir eşleme olurdu. Yani $Q$'nun ayrıt sayısı çifttir ve öbür ucu $z$, $M'$ tarafından örtülmez. $z = a$ ise $N \mathbin{\triangle} Q$, $G$'nin $a$'yı örtmeyen bir en büyük eşlemesi olurdu. Yani $Q$, $a$'dan geçmez. $z \ne v$ ise $(M' \mathbin{\triangle} Q) + ab$, $G$'nin $v$'yi örtmeyen bir en büyük eşlemesidir. $z = v$ ise $N \mathbin{\triangle} Q$ böyledir. Her durumda $v \in D(G)$.

Yani $D(G - a) = D(G)$. $G - a$'nın bir köşesi, ancak ve ancak $D$ dışında olup $D$'de bir komşusu varsa $A(G - a)$ içindedir, bu yüzden $A(G - a) = A(G) - a$ ve geri kalan $C(G)$'dir.
:::

::: solution exr:gmat-dulmage-mendelsohn
1. @thm:gmat-gallai-edmonds gereğince $G[D]$'nin her bileşeni faktör-kritiktir. İki parçalı bir faktör-kritik çizge tek bir köşedir, bu yüzden $D$ bağımsızdır.
2. $D$ içinde ayrıt yoktur ve hiçbir ayrıt $D$'yi $C$'ye bağlamaz. $C$ içindeki bir ayrıtın bir ucu $C \cap X$ içindedir. Diğer bütün ayrıtların bir ucu $A$ içindedir. Yani $A \cup (C \cap X)$ bir köşe örtüsüdür. $G[C]$'nin mükemmel eşlemesi vardır ve her ayrıtın bir ucu $X$ içindedir, bu yüzden $\lvert C \cap X \rvert = \lvert C \rvert / 2$. $c(D) = \lvert D \rvert$ olduğundan @thm:gmat-gallai-edmonds teoreminin 3. maddesi $\nu = (\lvert A \rvert + \lvert C \rvert + \lvert A \rvert)/2 = \lvert A \rvert + \lvert C \cap X \rvert$ verir. Yani $\beta \le \nu$ ve $\nu \le \beta$ her zaman geçerlidir.
:::

::: solution exr:gmat-nested-blossoms
Daraltmalar üzerinden tümevarım kullanın. Yeni bir çiçek, daraltılmış çizgede uzunluğu tek sayı olan bir $X_1, \dots, X_{2k+1}$ döngüsüdür ve her $X_j$ ya $G$'nin bir köşesidir ya da tümevarımla faktör-kritik bir alt çizge üreten bir kümedir. $x \in X_i$ olsun. Döngü boyunca $X_{i+1}$'den başlayarak gidin ve $X_{i+1}$'i $X_{i+2}$ ile, $X_{i+3}$'ü $X_{i+4}$ ile eşleyin, böyle devam edin. Her çift için döngünün ayrıtını veren bir $G$ ayrıtı alın. $j \ne i$ olan her $X_j$, seçilen ayrıtlardan tek birini bir $w_j$ köşesinde karşılar. Her $j \ne i$ için $X_j - w_j$'nin ve $X_i - x$'in bir mükemmel eşlemesini ekleyin. Sonuç, birleşimden $x$ çıkarılmış çizgenin mükemmel bir eşlemesidir. Son çiçekler $G[D]$'nin bileşenleri olduğundan bu, @thm:gmat-gallai-edmonds teoreminin 1. maddesiyle uyumludur.
:::

::: solution exr:gmat-tutte-matrix
$\det T = \sum_\sigma \operatorname{sgn}(\sigma) \prod_i T_{i \sigma(i)}$ yazın. Bir terim yalnızca her $i$ için $i\,\sigma(i)$ bir ayrıtsa sıfırdan farklı olabilir. $\sigma$ sıfırdan farklı bir terim versin ve uzunluğu tek sayı olan bir devri bulunsun. $T_{ii} = 0$ olduğundan $\sigma$'nın sabit noktası yoktur, bu yüzden uzunluğu tek sayı olan devirlerinin uzunluğu en az 3'tür. $\sigma'$, uzunluğu tek sayı olan devirler üzerindeki en küçük köşeyi içeren devri ters yönde dolaşsın. O zaman $\sigma'$ aynı devir tipine ve işarete sahiptir ve $\sigma'' = \sigma$. Çarpımı aynı değişkenleri içerir ve devirdeki tek sayıda elemanın her biri işaret değiştirir, bu yüzden iki terim birbirini götürür. Kalan terimler, bütün devirleri çift uzunlukta olan $\sigma$'lardan gelir. Her çift uzunluktaki devirden ayrıtları birer atlayarak almak mükemmel bir eşleme verir. Yani $G$'nin mükemmel eşlemesi yoksa $\det T = 0$.

Tersine, $M$ mükemmel bir eşleme olsun ve $\sigma_M$, $M$'nin her ayrıtının iki ucunu birbiriyle değiştirsin. Terimi $\pm \prod_{e \in M} x_e^2$'dir. Bu tek terimliyi veren bir permütasyon, $M$'nin her $ij$ ayrıtını $\sigma(i) = j$ ve $\sigma(j) = i$ olarak iki kez kullanır. Yani bunu veren tek permütasyon $\sigma_M$'dir ve tek terimlinin $\det T$ içindeki katsayısı $\pm 1$'dir.
:::

::: solution exr:gmat-anderson
$n$ üzerinden tümevarım kullanın. $S = \emptyset$ için Tutte koşulu $n$'yi çift yapar, bu yüzden $\operatorname{odd}(G) = 0$ ve en büyük bir $S$ vardır. $G$'nin köşesi varsa $S \ne \emptyset$ olur, çünkü çift bileşen bırakmayan $S = \emptyset$ hiç köşe bırakmaz. @prop:gmat-deficiency-parity içindeki parite gereğince bütün $S'$ için $\operatorname{odd}(G - S') \equiv \lvert S' \rvert$.

$G - S$'nin köşe sayısı çift olan bir $K$ bileşeni olsaydı $v \in K$ ve $S' = S \cup \{v\}$ alın. O zaman $K - v$'nin köşe sayısı tek sayıdır ve tek sayıda köşesi olan en az bir bileşeni vardır, yani $\operatorname{odd}(G - S') \ge \lvert S \rvert + 1 = \lvert S' \rvert$. Tutte koşuluyla bu eşitliktir ve $S$ en büyük olmazdı.

$K$, tek sayıda köşesi olan bir bileşen ve $v \in K$ olsun. $K - v$, bir $T$ için Tutte koşulunu sağlamıyorsa parite gereğince $\operatorname{odd}(K - v - T) \ge \lvert T \rvert + 2$. $S' = S \cup \{v\} \cup T$ için $\operatorname{odd}(G - S') \ge \lvert S \rvert - 1 + \lvert T \rvert + 2 = \lvert S' \rvert$, yani yine $S$ en büyük olmazdı. Demek ki $K - v$ Tutte koşulunu sağlar ve tümevarımla mükemmel bir eşlemesi vardır. Yani $K$ faktör-kritiktir.

$H$, tek bileşenlerle $S$ arasındaki iki parçalı çizge olsun; $s$'nin $K$ içinde bir komşusu varsa $K$ ile $s$ komşudur. Komşuları $N \subseteq S$ olan bir $\mathcal{K}$ bileşen kümesi $G - N$'nin tek bileşenlerinden oluşur. Yani $\lvert \mathcal{K} \rvert \le \operatorname{odd}(G - N) \le \lvert N \rvert$ ve Hall teoremi bütün bileşenleri $S$ içine eşler. İki parçanın da $\lvert S \rvert$ elemanı vardır, bu yüzden bu mükemmel bir eşlemedir. Her $K$'yi, ucu $v_K \in K$ olan bir ayrıtla $S$'deki köşesine eşleyin ve her $K - v_K$ için mükemmel bir eşleme ekleyin.
:::

::: solution exr:gmat-blocks
$G$ faktör-kritik, $B$ bir blok ve $v \in B$ olsun. $B$ içinde $G$'nin $c \ne v$ olan bir kesim köşesi $c$ için $G_c$, $c$ ile $c$'nin $B - c$'den ayırdığı köşelerden oluşsun. $M_v$ ve $M_c$, $G - v$ ve $G - c$ çizgelerinin mükemmel eşlemeleri olsun. $G_c - c$'nin köşelerinin $G_c$ dışında komşusu yoktur. $M_c$ içinde bunlar kendi aralarında eşlenir, bu yüzden $\lvert G_c \rvert$ tek sayıdır. $M_v$, $c$'yi $G_c$ içine eşleseydi $G_c$ kendi içinde eşlenmiş olurdu ve $\lvert G_c \rvert$ çift olurdu. Yani $M_v$, $B - v$'nin her köşesini $B$'nin bir köşesine eşler ve onun $B$ içindeki ayrıtları $B - v$'nin mükemmel bir eşlemesini oluşturur. Faktör-kritik bir çizge, @sec:gmat-factor-critical kısmında gösterildiği gibi bağlantılıdır.

Tersine, $G$ bağlantılı olsun ve blokları faktör-kritik olsun. Blokları teker teker ekleyin; her yeni $B$ bloku, önceki blokların birleşimiyle tek bir $c$ kesim köşesinde kesişir. @thm:gmat-factor-critical-ears gereğince $B$'nin $P_0 = c$ olan tek kulak ayrışımı vardır. Kulakları, o âna kadarki birleşimin kulakları ya da kapalı kulaklarıdır, bu yüzden $G$'nin tek kulak ayrışımı vardır ve $G$ faktör-kritiktir.
:::
