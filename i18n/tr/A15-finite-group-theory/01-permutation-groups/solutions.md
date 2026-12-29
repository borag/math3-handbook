---
title: Çözümler
source: content/A15-finite-group-theory/01-permutation-groups/solutions.md
source_hash: "831534fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prim-opening
1. $s(3) = 6$ ve $r(6) = 5$'tir, bu yüzden $rs$ 3 yerini 5 yerine gönderir. $r(3) = 8$ ve $s(8) = 7$'dir, bu yüzden $sr$ onu 7 yerine gönderir.
2. $r$ karıştırması altı transpozisyonun çarpımıdır, $s$ ise uzunluğu tek sayı olan bir devirdir. İkisi de çift permütasyondur, bu yüzden $G \le A_{12}$ olur. $12!$ dizilişin en çok yarısına ulaşılabilir.
3. Tabloya göre 0 ve 1'i sabit bırakan $95\,040/132 = 720$ eleman vardır. $G$ 2 kat geçişli olduğundan, 0 ile 1'in yerlerini değiştiren bir eleman vardır. Bunların yerlerini değiştiren elemanlar birinci alt grubun bir yan kümesini oluşturur, bu yüzden onlardan da 720 tane vardır.
:::

::: answer chk:prim-actions
1. Her alt grup için bir etki vardır, çünkü değişmeli bir grubun eşlenik alt grupları eşittir. Alt grupların mertebeleri 1, 2, 3, 4, 6 ve 12'dir, dolayısıyla altı etki vardır. Değişmeli bir grubun bir $H$ alt grubu $H$'nin her yan kümesini sabit bırakır. Demek ki yalnızca 12 nokta üzerindeki etki sadıktır.
2. Bir köşenin sabitleyeninin mertebesi 2'dir ve başka hiçbir köşeyi sabit bırakmaz. Demek ki merkezleyen aşikârdır.
3. $b = f(0)$ olsun. O zaman $f(x) = 2x + b$ olur. $x \mapsto 2x$ dönüşümü $\mathbb{Z}/5$'in bir otomorfizmasıdır ve $f$, bu otomorfizmanın ardından bir öteleme uygulamaktır. Verilen denklem, $f$ ile eşlemenin 1 ile ötelemeyi 2 ile ötelemeye götürdüğünü söyler.
:::

::: answer chk:prim-blocks
1. $\rho$ bir köşelik dönme, $\sigma$ da 0 ve 2'yi sabit bırakan yansıma olsun. $\langle \sigma \rangle$'yı içeren alt gruplar $\langle \sigma \rangle$, $\langle \rho^2, \sigma \rangle$ ve $D_4$'tür. Bloklar $\{0\}$, $\{0, 2\}$ ve bütün kümedir.
2. $B$ ve $B'$, $x$'i içeriyorsa, $G_x$'i içeren $H$ ve $H'$ alt gruplarına karşılık gelir. $x$'in $H \cap H'$ altındaki yörüngesi bir bloktur. Bu yörünge $B \cap B'$'nün içindedir ve bir $gx \in B \cap B'$ noktası için $g \in H \cap H'$ olur. Demek ki yörünge $B \cap B'$'dür. $|H \cap H' : G_x|$ büyüklüğü 3'ü ve 4'ü böler, dolayısıyla kesişim $\{x\}$'tir.
3. $N$ grubu 10 nokta üzerinde geçişlidir, bu yüzden mertebesi 10'un bir katıdır. Teorem 10, 20, 30 ve 40'ı bırakır.
:::

::: answer chk:prim-algorithm
1. 0 ve 8'i içeren en küçük blok $\{0, 4, 8\}$'dir, bu yüzden sonunda dört sınıf vardır. On iki sınıftan dört sınıfa 8 birleştirmeyle ineriz ve kuyruğa 8 çift girer.
2. Burada $|B| = 2$ ve $k = 3$'tür. Bir bloğun içindeki grup $S_2$'dir, üç çift üzerindeki grup $S_3$'tür. Demek ki $D_6$'nın mertebesi $2^3 \cdot 6 = 48$'i böler ve gerçekten 12, 48'i böler.
3. Her birinde 3 nokta olan beş blok vardır. En büyük grup, $6^5 \cdot 120 = 933\,120$ elemanı olan $S_3 \wr S_5$'tir.
:::

::: answer chk:prim-orbitals
1. 0'ın sabitleyeni $t \mapsto -t$ tarafından üretilir. Alt yörüngeler $\{0\}, \{1, 5\}, \{2, 4\}$ ve $\{3\}$'tür, dolayısıyla rank 4'tür. $\{1, 5\}$ için çizge altıgendir ve bağlantılıdır. $\{2, 4\}$ için çizge iki üçgenden, $\{3\}$ için çizge üç ayrıttan oluşur.
2. Örneğin $+2$ ve $+4$ adımlarıyla $1 \to 3 \to 0$. 7 bir asal olduğundan grup ilkeldir.
3. Derece $1 + 2 + 2 + 2 = 7$'dir. Yedi köşeli bir düzgün çokgenin köşeleri üzerindeki $D_7$ grubunun alt yörüngeleri bunlardır: $\{0\}$ ve $t = 1, 2, 3$ için $\{t, -t\}$.
:::

::: answer chk:prim-minimal-normal
1. Dönmeler, mertebesi 6 olan devirli bir $\langle \rho \rangle$ grubu oluşturur. $\langle \rho^2 \rangle$ ve $\langle \rho^3 \rangle$ alt grupları normaldir ve mertebeleri asaldır. Bir $\sigma$ yansımasını içeren normal bir alt grup $\rho\sigma\rho^{-1}\sigma^{-1} = \rho^2$'yi de içerir, bu yüzden minimal değildir. Dolayısıyla iki minimal normal alt grup vardır ve sokul $\langle \rho \rangle$'dur. @thm:prim-two-minimal gereğince, değişmeli bir minimal normal alt grubu olan ilkel bir grubun yalnızca bir minimal normal alt grubu vardır. Demek ki $D_6$'nın sadık ve ilkel bir etkisi yoktur.
2. Normal alt gruplar üç çarpanın bazılarının çarpımlarıdır, dolayısıyla $2^3 = 8$ tane vardır.
3. Beş nokta ve on çift üzerindeki $S_5$ için $N = A_5$ ve $C = 1$'dir; bu, 1. durumdur. $S_3$ için $N = A_3$ alt grubu kendi merkezleyenidir; bu, 2. durumdur.
:::

::: answer chk:prim-multiple
1. Grubun $8 \cdot 7 \cdot 6 = 336$ elemanı vardır. $b \ne 0$ olan altı $x \mapsto x + b$ dönüşümü yalnızca $\infty$'u sabit bırakır, dolayısıyla 48 eleman tam olarak bir noktayı sabit bırakır. $a \ne 0, 1$ olan $x \mapsto ax$ dönüşümleri tam olarak 0'ı ve $\infty$'u sabit bırakır. Bunlardan 5 tane vardır ve 28 nokta çifti vardır, dolayısıyla 140 eleman iki noktayı sabit bırakır. Birim eleman bütün noktaları sabit bırakır. Öbür $336 - 1 - 48 - 140 = 147$ eleman hiçbir noktayı sabit bırakmaz.
2. Bu $x \mapsto 1/x$'tir. 0 ile $\infty$'un yerlerini değiştiren bir dönüşüm $x \mapsto b/x$ biçimindedir ve $1 \mapsto 1$ koşulu $b = 1$ verir.
3. Hayır. Grup ilkeldir, bu yüzden mertebesi 9 olan normal bir alt grup geçişli, dolayısıyla düzenli olurdu. @thm:prim-regular-normal gereğince derece 4 olurdu.
:::

::: answer chk:prim-jordan
1. Permütasyonun karesi bir 5-devirdir, çünkü 2-devirler kaybolur. $5 \le 10 - 3$ olduğundan @thm:prim-jordan-prime uygulanır.
2. İki $y_1, y_2$ noktası için $Y$ üzerinde indüklenen grup $S_2$'dir. Bu grup değişmelidir ve 3-devir olarak etki eden bir komütatör yoktur.
3. Derece bir asaldır, bu yüzden grup ilkeldir. @thm:prim-jordan-three gereğince $S_7$'dir.
:::

::: answer chk:prim-computing
1. $10 < 13 \le 17$'dir. Demek ki grup iki durumda da $A_{20}$'yi içerir. $13 \cdot 4 \cdot 2 \cdot 1$ tipi çift permütasyon verir, bu yüzden bu eleman $A_{20}$ ile $S_{20}$ arasında karar vermez. $13 \cdot 6 \cdot 1$ tipi tek permütasyon verir, dolayısıyla o zaman grup $S_{20}$'dir.
2. $4.5 < p \le 6$ olan tek $p$ asalı 5'tir, bu yüzden $\beta(9) = 0.2$ olur. $\log(100)/0.2 = 23.03$ olduğundan deneme sayısı 24'tür.
3. Yalnızca, test edilen elemanların hiçbirinin, $15 < p \le 27$ olan bir $p$ asalı için uzunluğu $p$ olan bir devri olmadığı. $G \ge A_{30}$ ise bu sonucun olasılığı en çok $\varepsilon$ idi. Bu, $G$'nin küçük olduğunun bir ispatı değildir.
:::

## Alıştırmalar

::: solution exr:prim-cyclic-twelve
Etki düzenlidir, bu yüzden @thm:prim-blocks gereğince 0'ı içeren bloklar $\mathbb{Z}/12$'nin alt gruplarıdır. Büyüklükleri 1, 2, 3, 4, 6 ve 12'dir. Blok sistemleri yan kümelere ayıran altı bölüntüdür ve bunların dördü aşikâr değildir. 0, 3 ve 9'u içeren en küçük blok, bunların ürettiği alt grup olan $\{0, 3, 6, 9\}$'dur. 0, 4 ve 6 sayıları, altı çift sayıdan oluşan alt grubu üretir.
:::

::: solution exr:prim-abelian-regular
@lem:prim-transitive gereğince bütün nokta sabitleyenleri eşleniktir ve değişmeli bir grupta eşlenik alt gruplar eşittir. Demek ki bir noktayı sabit bırakan bir eleman bütün noktaları sabit bırakır ve 1'dir. Dolayısıyla her $x$ için $G_x = 1$ olur ve $G$ düzenlidir. $\langle (1\ 2), (3\ 4) \rangle$ grubu değişmelidir ve mertebesi 4'tür, ama düzenli değildir, çünkü $(1\ 2)$, 3'ü sabit bırakır. Bu grup geçişli değildir.
:::

::: solution exr:prim-rank-pairs
$\{1, 2\}$'nin sabitleyeni $1, 2$'yi ve $3, \dots, n$'yi serbestçe permüte eder. Yörüngeleri $\{\{1, 2\}\}$, $\{1, 2\}$'de tam olarak bir elemanı olan $2(n - 2)$ çift ve ondan ayrık olan $\binom{n - 2}{2}$ çifttir. $n \ge 4$ için bunların hiçbiri boş değildir, dolayısıyla rank 3'tür.

@thm:prim-higman teoremini kullanalım. Ortak elemanı olan çiftlerin çizgesinde $\{a, b\}$ ve $\{c, d\}$, $\{b, c\}$ üzerinden geçen yolla birleşir, bu yüzden çizge bağlantılıdır. Ayrık çiftlerin çizgesinde $n \ge 5$ olsun. Ortak bir elemanı olan $\{a, b\}$ ve $\{a, c\}$ çiftlerinin ikisi de, $d$ ve $e$ başka iki nokta olmak üzere $\{d, e\}$'den ayrıktır. Demek ki birinci çizgedeki komşular bu çizgede bir yolla birleşir ve bu çizge de bağlantılıdır. $n = 4$ için bu çizge birbirinden ayrı üç ayrıttan oluşur. Demek ki etki ancak ve ancak $n \ge 5$ ise ilkeldir.
:::

::: solution exr:prim-pairings
Bir 3-devir $12|34$, $13|24$, $14|23$ eşleştirmelerini devirli olarak permüte eder, $(1\ 2)$ transpozisyonu ise birincisini sabit bırakır ve öbür ikisinin yerlerini değiştirir. Demek ki görüntü $S_3$'tür. Çekirdeğin mertebesi $24/6 = 4$'tür. Çekirdek $(1\ 2)(3\ 4)$'ü ve onun iki eşleniğini içerir, dolayısıyla $V_4$'tür. $12|34$'ün sabitleyeninin mertebesi 8'dir. Bu, köşegenleri $12$ ve $34$ olan karenin $D_4$ grubudur. 3 bir asal olduğundan etki ilkeldir. Demek ki @cor:prim-maximal gereğince $D_4$ alt grubu $S_4$'te maksimaldir.
:::

::: solution exr:prim-regular-centralizer
$R$ geçişli ve sabitleyenleri aşikâr olduğundan @thm:prim-centralizer, $C$'nin yarı düzenli ve $R$'ye izomorf olduğunu söyler. Demek ki $|C| = |X|$'tir ve mertebesi bu olan yarı düzenli bir grup düzenlidir. $C$'nin merkezleyeni $R$'yi içerir. Düzenli $C$ grubu için aynı akıl yürütmeyle mertebesi $|X| = |R|$'dir, dolayısıyla $R$'dir. $C = R$ ise $R$'nin elemanları birbiriyle değişmelidir. $R$ değişmeliyse $R \le C$'dir ve ikisinin mertebesi aynıdır.
:::

::: solution exr:prim-two-cosets
$G_x g G_x$ kümesi, $ax \in G_x(gx)$ olan $a$ elemanlarından oluşur. Gerçekten, $h \in G_x$ olmak üzere $ax = hgx$, $a \in hgG_x$ demektir. Demek ki ancak ve ancak her $ax \ne x$ noktası $gx$'in $G_x$ altındaki yörüngesinde ise $G = G_x \cup G_xgG_x$ olur. $G$ geçişli olduğundan $ax$ noktaları bütün noktalardır. Demek ki koşul, $G_x$'in $X \setminus \{x\}$ üzerinde geçişli olduğunu söyler ve @lem:prim-one-point-more gereğince bu, $G$'nin 2 kat geçişli olması demektir.
:::

::: solution exr:prim-derived
$G$ değişmeli olmadığından $G' \ne 1$'dir ve $G'$ normaldir. Demek ki @thm:prim-normal-transitive gereğince geçişlidir. Üç nokta üzerindeki mertebesi 3 olan grup ilkel ve değişmelidir ve komütatör alt grubu aşikârdır. Şimdi $G$ ayrıca çözülebilir olsun. @thm:prim-minimal-normal ve @cor:prim-solvable ispatı gereğince $G$'nin minimal normal bir $N$ alt grubu değişmelidir. @thm:prim-two-minimal gereğince $N$ düzenlidir, bu yüzden mertebesi dereceye eşittir ve $N$ tek minimal normal alt gruptur. $G' \ne 1$ normal alt grubu $G$'nin minimal normal bir alt grubunu içerir ve bu $N$ olmalıdır.
:::

::: solution exr:prim-wreath-maximal
$B$, $W$'nin en az iki noktalı bir bloğu olsun, $x \in B$ olsun ve $P$, $x$'i içeren parça olsun. $x$'in $W$ içindeki sabitleyeni $P \setminus \{x\}$ üzerinde ve $X \setminus P$ üzerinde de geçişlidir. Bunun nedeni, $W$'nin her parçayı koruyan bütün permütasyonları içermesi ve $P$'den farklı herhangi iki parçanın yerlerini değiştirebilmesidir. $B$'nin $P$ dışında bir noktası varsa $X \setminus P$'yi ve $x$'i içerir. Bu, $X$'in yarısından fazladır, çünkü $|X \setminus P| = m(k - 1) \ge mk/2$'dir. Bir bloğun büyüklüğü $|X|$'i böler, bu yüzden $B = X$ olur. $B$'nin $P$ dışında noktası yoksa $P$'nin ikinci bir noktasını içerir ve dolayısıyla $B = P$ olur.

$W < M \le \operatorname{Sym}(X)$ olsun. $M$'nin bir bloğu $W$'nin de bir bloğudur. $P$, $M$'nin bir bloğu olsaydı $M$, $P$'nin görüntülerini, yani parçaları permüte ederdi ve $M \le W$ olurdu. Demek ki $M$'nin yalnızca aşikâr blokları vardır ve $M$ ilkeldir. $M$, bir parçanın iki noktasının bir transpozisyonunu içerir. @thm:prim-jordan-three gereğince $M = \operatorname{Sym}(X)$ olur. Ayrıca parçalar aşikâr olmayan bloklar olduğundan $W \ne \operatorname{Sym}(X)$'tir. Demek ki $W$ maksimaldir.
:::

::: solution exr:prim-agl-two
$u, v, w$ farklı üç vektör olsun. $u$ ile ötelemeden sonra bunlar $0$, $v + u$ ve $w + u$ olur. Son ikisi birbirinden farklıdır ve 0 değildir. $\mathbb{F}_2$ üzerinde böyle iki vektör doğrusal bağımsızdır, çünkü bir vektörün katları yalnızca 0 ve kendisidir. Doğrusal bir dönüşüm bunları belirli bir tabanın ilk iki vektörüne gönderir. Demek ki her üçlü belirli bir üçlüye gönderilebilir ve grup 3 kat geçişlidir.

$n = 2$ için grup dört nokta üzerindeki $S_4$'tür ve 4 kat geçişlidir. $n \ge 3$ için değildir. Afin bir dönüşüm $u + v + w + z = 0$ denklemini korur, çünkü öteleme kısmı dört kez geçer. Üç $u, v, w$ vektörü için bu denklemi sağlayan tek bir dördüncü vektör vardır ve onu sağlamayan başka vektörler de vardır.
:::

::: solution exr:prim-s5-in-s6
1. Uzunluğu 5 olan $24$ devir vardır ve mertebesi 5 olan her alt grup bunların 4 tanesini içerir. Demek ki altı alt grup vardır. @thm:syl-second gereğince bunlar eşleniktir, bu yüzden etki geçişlidir. Çekirdek, bir noktanın sabitleyeninin içinde olan normal bir alt gruptur ve bu sabitleyenin mertebesi $120/6 = 20$'dir. @cor:alt-normal-sn gereğince $S_5$'in normal alt gruplarının mertebeleri 1, 60 ve 120'dir. Demek ki çekirdek 1'dir.
2. $P = \langle c \rangle$'nin sabitleyeni normalleyenidir. Noktaları, $\mathbb{Z}/5$ üzerinde $c(x) = x + 1$ olacak biçimde numaralayın. @thm:prim-holomorph gereğince normalleyen $x \mapsto ax + b$ dönüşümlerinden oluşur. Bunların mertebesi 2 olanları $x \mapsto -x + b$ dönüşümleridir ve devir tipleri $2 \cdot 2 \cdot 1$'dir. Demek ki hiçbir transpozisyon altı alt grubun hiçbirini sabit bırakmaz. Altı nesne üzerinde, mertebesi 2 olan sabit noktasız bir permütasyonun tipi $2 \cdot 2 \cdot 2$'dir.
3. $M$'nin indeksi 6'dır. Altı yan küme üzerindeki etkinin çekirdeği, $S_6$'nın $M$ içinde olan normal bir alt grubudur. Mertebesi en çok 120'dir, bu yüzden @cor:alt-normal-sn gereğince 1'dir. Demek ki birebir bir $S_6 \to \operatorname{Sym}(S_6/M)$ homomorfizmamız vardır. İki grubun da $720$ elemanı vardır, dolayısıyla bu bir izomorfizmadır. $M$ yan kümesinin sabitleyeni olan $M$'yi, altı nesnenin simetrik grubunda bir noktanın sabitleyenine gönderir. Bu sabitleyen $S_5$'e izomorftur.
:::

::: solution exr:prim-suborbit-two
$\Delta$, $|\Delta(x)| = 2$ olan orbital olsun, $y \in \Delta(x)$ olsun ve $D = G_x \cap G_y$ olsun. $y$'nin $G_x$ altındaki yörüngesinin iki noktası vardır, bu yüzden $D$'nin $G_x$ içindeki indeksi 2'dir. $G$ geçişli olduğundan $|G_x| = |G_y|$'dir ve dolayısıyla $D$'nin $G_y$ içindeki indeksi de 2'dir. İndeksi 2 olan bir alt grup normaldir. Demek ki $D$, $\langle G_x, G_y \rangle$'de normaldir. $G_x$, $y$'yi yerinden oynattığı için $G_x \ne G_y$'dir. $G_x$ maksimal bir alt grup olduğundan $\langle G_x, G_y \rangle = G$ olur. Demek ki $D$, $G$'de normaldir ve bir noktayı sabit bırakır. 1'den farklı normal bir alt grup geçişlidir, bu yüzden $D = 1$'dir.

Dolayısıyla $|G_x| = |G_y| = 2$ ve $|G| = 2n$ olur. $G_x = \langle a \rangle$ ve $G_y = \langle b \rangle$ olsun. O zaman $G = \langle a, b \rangle$'dir. $\rho = ab$ alın. O zaman $a \rho a^{-1} = ba = \rho^{-1}$'dir, bu yüzden $\langle \rho \rangle$, $G$'de normaldir ve $G = \langle \rho \rangle \cup a \langle \rho \rangle$ olur. $a \in \langle \rho \rangle$ ise $G$ devirlidir, $\langle a \rangle$ alt grubu normaldir ve $x$'i sabit bırakır; bu, önceki gibi olanaksızdır. Demek ki $\langle \rho \rangle$'nun indeksi 2, mertebesi $n$'dir ve $G$ dihedraldir.

Geriye $n$'nin bir asal olduğunu göstermek kalır. $q$, $n$'nin bir asal böleni olsun. $\langle \rho \rangle$'nun mertebesi $q$ olan alt grubu onda karakteristiktir, bu yüzden $G$'de normaldir ve dolayısıyla geçişlidir. Demek ki $n = q$ olur. $x$ ve alt yörüngenin iki noktası birbirinden farklı olduğundan $n \ge 3$'tür.
:::

::: solution exr:prim-rank-bound
$\Delta$, $|\Delta(x)| = d$ olan orbital olsun. @thm:prim-higman gereğince çizgesi bağlantılıdır ve @prop:prim-strongly-connected gereğince $x$'ten her noktaya yaylar boyunca giden bir yolla ulaşılır. $D_j$, kendisine giden böyle en kısa yolda $j$ yay bulunan noktaların kümesi olsun. Her noktadan $d$ yay çıkar, bu yüzden $|D_j| \le d^j$ olur. $G_x$'in elemanları $x$'ten başlayan yolların uzunluklarını korur, bu yüzden $D_j$ alt yörüngelerin bir birleşimidir. $r$ alt yörünge vardır ve $D_0 = \{x\}$ bunlardan biridir. $D_j$ boş değilse $i < j$ olan hiçbir $D_i$ boş değildir. Demek ki $j \ge r$ için $D_j = \varnothing$ ve $n = \sum_{j < r} |D_j| \le 1 + d + \dots + d^{r-1}$ olur.

On çift üzerindeki $S_5$ için, $r = 3$ ve $d = 3$ ile, bu $10 \le 13$ der. $r = 4$ ve $d = 2$ olan $D_7$ için $7 \le 15$ der.
:::

::: solution exr:prim-cycle-n-1
$c$ bu devir ve $x$ onun sabit noktası olsun. O zaman $\langle c \rangle \le G_x$ öbür $n - 1$ nokta üzerinde geçişlidir. $G$ geçişli olduğundan @lem:prim-one-point-more gereğince 2 kat geçişlidir. $G$'nin ilkel olmasına ihtiyacımız olmadı.

Derecesi 8 olan $\mathrm{AGL}(\mathbb{F}_2^3)$ grubu @exr:prim-agl-two gereğince ilkeldir. $8 \cdot 168 = 1344$ elemanı vardır, bu yüzden $A_8$'i içermez. Cauchy teoremi gereğince $\mathrm{GL}_3(2)$'nin mertebesi 7 olan bir elemanı vardır. Bu eleman 0'ı sabit bırakır ve öbür yedi vektörü permüte eder, dolayısıyla bir 7-devirdir. @thm:prim-jordan-prime $p \le n - 3 = 5$ olmasını ister, burada ise $p = n - 1$'dir.
:::

::: solution exr:prim-bochert
1. $\alpha$ ortak nokta, $\gamma = s(\alpha)$ ve $\beta = t(\alpha)$ olsun. $u = ts^{-1}t^{-1}$ permütasyonu, $\alpha$'nın yerine $\beta$ konulmuş $s^{-1}$'dir, çünkü $t$, $s$'nin yerinden oynattığı öbür bütün noktaları sabit bırakır. $su$'yu hesaplayalım. $\alpha$ noktası $u$ altında sabittir ve $\gamma$'ya gider. $\gamma$ noktası $u$ altında $\beta$'ya gider ve $s$, $\beta$'yı sabit bırakır. $\beta$ noktası $u$ altında $s^{-1}(\alpha)$'ya ve sonra $\alpha$'ya gider. $s$'nin yerinden oynattığı öbür her $z$ noktası $s^{-1}(z)$'ye gider ve $z$'ye geri döner. Öbür bütün noktalar sabittir. Demek ki $su = (\alpha\ \gamma\ \beta)$'dır.
2. $|Y| > n/2$ olduğunu varsayalım. O zaman $X \setminus Y$'nin noktaları $Y$'ninkilerden azdır. $Y$'nin seçimine göre $G$'nin bir $s \ne 1$ elemanı $X \setminus Y$'nin her noktasını sabit bırakır, bu yüzden yalnızca $Y$'nin noktalarını yerinden oynatır. $\alpha \in Y$, $s(\alpha) \ne \alpha$ olan bir nokta olsun. $Y \setminus \{\alpha\}$ kümesinin noktaları da $Y$'ninkilerden azdır, bu yüzden $G$'nin bir $t \ne 1$ elemanı onun her noktasını sabit bırakır. $t$, $\alpha$'yı sabit bıraksaydı $t \in G_{(Y)} = 1$ olurdu. Demek ki $t$, $\alpha$'yı yerinden oynatır ve $Y$'nin başka hiçbir noktasını oynatmaz. O zaman $s$ ile $t$'nin ikisinin de yerinden oynattığı tek nokta $\alpha$'dır. Madde 1 gereğince $G$ bir 3-devir içerir ve @thm:prim-jordan-three gereğince $\operatorname{Alt}(X)$'i içerir. Bu bir çelişkidir.
3. $L$, $\operatorname{Sym}(X)$'in, $Y$'nin her noktasını sabit bırakan alt grubu olsun. $(n - |Y|)!$ elemanı vardır ve $L \cap G = G_{(Y)} = 1$'dir. Demek ki $a \in L$ olan $aG$ yan kümeleri birbirinden farklıdır ve $G$'nin indeksi en az $(n - |Y|)!$'dir. Madde 2 gereğince $n - |Y| \ge n/2$'dir. En az $n/2$ olan en küçük tam sayı $\lfloor (n + 1)/2 \rfloor$'dir.
:::

::: solution exr:prim-sharply-four
@lem:prim-one-point-more gereğince $G$'nin mertebesi $n(n - 1)(n - 2)(n - 3)$'tür. $n = 5$ için bu $120 = 5!$'dir, dolayısıyla $G = S_5$ olur. $n = 6$ için $360$'tır, dolayısıyla $G$'nin $S_6$ içindeki indeksi 2'dir ve $G$ normaldir. @cor:alt-normal-sn gereğince $A_6$'dır. İki grup da metinde gördüğümüz gibi kesin 4 kat geçişlidir.

$n = 7$ için $G$ 4 kat geçişli olsun. O zaman 840, $|G|$'yi böler ve $j = |S_7 : G|$ indeksi 6'yı böler. $S_7$ grubu $G$'nin $j$ yan kümesi üzerinde etki eder. $7! > j!$ olduğundan çekirdek 1 değildir. Demek ki @cor:alt-normal-sn gereğince çekirdek $A_7$'yi içerir ve çekirdek $G$'nin içindedir. Dolayısıyla derecesi 7 olan 4 kat geçişli bir grup $A_7$ ya da $S_7$'dir. Hiçbirinin eleman sayısı 840 değildir, dolayısıyla ikisi de kesin 4 kat geçişli değildir.
:::

::: solution exr:prim-two-transitive-normal
$G$ grubu @prop:prim-two-transitive gereğince ilkeldir. İki minimal normal alt grubu olduğunu varsayalım. @thm:prim-two-minimal gereğince bunlar düzenlidir ve değişmeli değildir. Ama 2 kat geçişli bir grubun düzenli bir normal alt grubu @thm:prim-regular-normal gereğince elemanter değişmelidir. Bu bir çelişkidir. Demek ki @thm:prim-two-minimal teoreminin 1. ya da 2. durumu geçerlidir ve bunlar istenen iki ifadedir.

$n$ bir asalın kuvveti değilse $N$ hem elemanter değişmeli hem düzenli olamaz. Demek ki $C_G(N) = 1$'dir. $N$'nin $G$'nin elemanlarıyla eşlenmesi, çekirdeği $C_G(N) = 1$ olan bir $G \to \operatorname{Aut}(N)$ homomorfizmasıdır. $N$'nin görüntüsü $N$'nin iç otomorfizmalarından oluşur.

$S_6$ için @cor:alt-normal-sn gereğince $N = A_6$ elde ederiz. $\mathrm{PGL}_2(5)$ grubu @exr:prim-s5-in-s6 gereğince $S_5$'e izomorftur, dolayısıyla $N$ onun indeksi 2 olan ve $A_5$'e izomorf olan alt grubudur.
:::

::: solution exr:prim-random-pairs
Sayımı `examples/A15/permgroup` paketinin `TestTwoRandom` testi yapar. Her ikili için önce yörüngeleri, sonra @alg:prim-minimal-block ile blokları hesaplar. Grup ilkelse @alg:prim-giant algoritmasını, geri kalan durumlarda da bir sabitleyen zincirini kullanır. 100 000 ikiliyle bir çalıştırma (`PAIRS=100000`) şu sayıları verdi.

| Grup | İkili sayısı |
| --- | --- |
| $S_{12}$ | 67 818 |
| $A_{12}$ | 22 627 |
| geçişli değil | 9349 |
| geçişli, ilkel değil | 190 |
| ilkel, ama $A_{12}$ ya da $S_{12}$ değil | 16 |

Demek ki durumların yaklaşık $\%90$'ında bir dev ortaya çıkar ve dört devden üçü $S_{12}$'dir. Bu beklenen bir şeydir: rastgele iki permütasyonun ikisinin de çift permütasyon olma olasılığı $1/4$'tür. Geçişli ama ilkel olmayan grupların, 48'den, $S_6 \wr S_2$'nin mertebesi olan $1\,036\,800 = 2 \cdot 720^2$'ye kadar 17 farklı mertebesi vardı. 16 ilkel gruptan 15'inin mertebesi karıştırma grubununki olan 95 040, birinin mertebesi 7920 idi.

Kesin değer için $t_n$, $S_n$'de geçişli bir grup üreten ikililerin sayısı olsun. Bütün ikilileri 1 noktasının yörüngesine göre sınıflandırın. Yörüngenin $k$ noktası varsa onu seçmenin $\binom{n - 1}{k - 1}$ yolu vardır. O zaman
$$
(n!)^2 = \sum_{k = 1}^{n} \binom{n - 1}{k - 1} \, t_k \, ((n - k)!)^2 .
$$
Bu, $t_1, t_2, \dots$ sayılarını birbiri ardından verir ve noktadan sonra altı basamağa kadar $t_{12}/(12!)^2 = 0.904844$ olur. Çalıştırmada $90\,651$ geçişli ikili vardı; bu, $0.9065$'lik bir orandır.
:::

::: solution exr:prim-lean-two-transitive
Mathlib'de ilkel bir etki geçişlidir ve her blok ya en çok bir noktalıdır ya da bütün kümedir. İkinci parça için bloğun iki farklı $x, y$ noktasını ve başka herhangi bir $z$ noktasını alın. Bir $g$, $x$'i sabit bırakır ve $y$'yi $z$'ye gönderir. $x$ blokta kaldığından $g$ bloğu kendisine götürür.

```lean
import Mathlib

open MulAction Pointwise

theorem two_transitive_primitive {G X : Type*} [Group G] [MulAction G X]
    [Nontrivial X]
    (h : ∀ x y z w : X, x ≠ y → z ≠ w → ∃ g : G, g • x = z ∧ g • y = w) :
    IsPreprimitive G X where
  exists_smul_eq x z := by
    obtain ⟨y, hy⟩ := exists_ne x
    obtain ⟨w, hw⟩ := exists_ne z
    obtain ⟨g, hg, _⟩ := h x y z w hy.symm hw.symm
    exact ⟨g, hg⟩
  isTrivialBlock_of_isBlock := by
    intro B hB
    -- a block has at most one point, or it is everything
    refine or_iff_not_imp_left.mpr fun hs => ?_
    obtain ⟨x, hx, y, hy, hxy⟩ := Set.not_subsingleton_iff.mp hs
    refine Set.eq_univ_of_forall fun z => ?_
    by_cases hz : z = x
    · exact hz ▸ hx
    · obtain ⟨g, hgx, hgy⟩ := h x y x z hxy (Ne.symm hz)
      have hB' : g • B = B :=
        isBlock_iff_smul_eq_of_mem.mp hB hx (hgx.symm ▸ hx)
      rw [← hB', ← hgy]
      exact Set.smul_mem_smul_set hy
```
:::
