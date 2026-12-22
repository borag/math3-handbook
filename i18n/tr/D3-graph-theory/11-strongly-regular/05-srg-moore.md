---
title: Moore çizgeleri
source: content/D3-graph-theory/11-strongly-regular/05-srg-moore.md
source_hash: "f4b088f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağlantılı bir çizgenin [çapı]{.idx}, köşelerinden ikisi arasındaki en büyük uzaklıktır (@def:graph-distance). Her düğümde az sayıda bağlantısı olan ve bütün düğümler arasında kısa yollar bulunan bir ağ, en büyük derecesi küçük ve çapı küçük olan bir çizgedir. Böyle bir çizgenin en çok kaç köşesi olabilir?

::: theorem thm:srg-moore-bound (Moore sınırı) {lean="none: the bound is short, but the case of equality with girth 5 is long"}
$G$, en büyük derecesi $k \ge 2$ ve çapı 2 olan bir çizge olsun. O zaman $n \le k^2 + 1$ olur. Eşitlik ancak ve ancak $G$ $k$-düzenli ve çevresi 5 ise sağlanır.
:::

::: proof
Bir $v$ köşesi seçin. Öbür her köşe ya $v$'nin bir komşusudur ya da bir komşusunun komşusudur. En çok $k$ komşu vardır ve her birinin $v$ dışında en çok $k - 1$ komşusu vardır. Böylece $n \le 1 + k + k(k - 1) = k^2 + 1$ olur.

$v$ köşesinde eşitlik ancak ve ancak $v$ ile komşularının derecesi $k$ ise, $v$'nin hiçbir iki komşusu komşu değilse ve uzaklığı 2 olan $k(k - 1)$ köşe birbirinden farklıysa sağlanır. Son iki koşul, $v$'den geçen hiçbir üçgenin ve hiçbir 4-döngünün olmadığını söyler. $n = k^2 + 1$ ise bu her $v$ için geçerlidir, bu yüzden $G$ $k$-düzenlidir ve uzunluğu 3 ya da 4 olan hiçbir döngüsü yoktur. En kısa bir $C$ döngüsünün uzunluğu en çok 5'tir. Aksi hâlde $C$ üzerinde aralarındaki uzaklık 3 olan iki köşe alın. Aralarında uzunluğu en çok 2 olan bir yol vardır ve $C$ ile bu yol birlikte daha kısa bir döngü içerir. Böylece çevre 5'tir. Tersine, $G$ $k$-düzenli ve çevresi 5 ise her köşede eşitlik sağlanır.
:::

@fig:srg-moore-tree içindeki resim, $k = 3$ ve $n = 10 = 3^2 + 1$ olan Petersen çizgesi için sayımı gösteriyor.

::: figure fig:srg-moore-tree {fig=d3-srg-moore-tree width=0.6}
$v$ köşesinden görülen Petersen çizgesi. 3 komşusu ve onların öbür 6 komşusu $1 + 3 + 6 = 10$ köşenin hepsini doldurur, bu yüzden Moore sınırı eşitlikle sağlanır. Kesik çizgiyle çizilen kalan ayrıtlar, uzaklığı 2 olan 6 köşeyi bir 6-döngü olacak biçimde birleştirir.
:::

::: definition def:srg-moore-graph (Moore çizgesi)
Çapı 2 ve çevresi 5 olan bir çizgeye **Moore çizgesi** (Moore graph) denir.
:::

::: lean def:srg-moore-graph
:::

::: theorem thm:srg-moore-srg (Moore çizgeleri güçlü düzenlidir) {lean="none: Mathlib has no Moore graphs; the proof is long"}
Bir Moore çizgesi, bir $k \ge 2$ için $k$-düzenlidir. $k^2 + 1$ köşesi vardır ve $(k^2 + 1, k, 0, 1)$ parametreleriyle güçlü düzenlidir.
:::

::: proof
$G$ bir Moore çizgesi olsun. Komşu olmayan iki köşenin, çap 2 olduğu için bir ortak komşusu vardır. 4-döngü olmadığı için de en çok bir ortak komşusu vardır. Komşu iki köşenin, üçgen olmadığı için ortak komşusu yoktur.

$u$ ve $v$ komşu olmasın ve ortak komşuları $w$ olsun. $N(u)$ içindeki $w$ dışındaki her $x$, $v$'ye komşu değildir. Bu yüzden $x$ ile $v$'nin $N(v)$ içinde bir ortak komşusu $\phi(x)$ vardır. O zaman $\phi(x) \ne w$ olur, çünkü aksi hâlde $u, x, w$ bir üçgen oluştururdu. $x \ne x'$ için $\phi(x) = \phi(x')$ ise $u, x, \phi(x), x'$ bir 4-döngü oluşturur. Böylece $\phi$, $N(u) \setminus \{w\}$ kümesinden $N(v) \setminus \{w\}$ kümesine birebir bir fonksiyondur ve $\deg u \le \deg v$ olur. Simetriden dolayı dereceler eşittir.

Bu yüzden derece, $\bar G$ tümleyeninin her ayrıtı boyunca sabittir. $\bar G$ bağlantısız olsun; bir $X$ bileşeni ve geri kalan $Y$ olsun. $G$ içinde $X$'in her köşesi $Y$'nin her köşesine komşudur. Her tarafta iki köşe olsaydı bir 4-döngü oluşurdu, bu yüzden bir taraf tek bir $w$ köşesidir. Öbür tarafta ayrıt yoktur, çünkü bir ayrıt $w$ ile üçgen oluştururdu. O zaman $G$ bir yıldızdır ve döngüsü yoktur, bu da yanlıştır. Böylece $\bar G$ bağlantılıdır ve $G$ $k$-düzenlidir. Çevre 5 olduğu için $k \ge 2$ olur ve @thm:srg-moore-bound $n = k^2 + 1$ verir.
:::

$C_5$ döngü çizgesi $k = 2$ için, Petersen çizgesi $k = 3$ için bir Moore çizgesidir. Özdeğerler, başka hangi derecelerin mümkün olduğunu belirler.

::: theorem thm:srg-hoffman-singleton (Hoffman-Singleton teoremi) {lean="none: rests on the eigenvalues and multiplicities of strongly regular graphs"}
Bir Moore çizgesinin derecesi $k \in \{2, 3, 7, 57\}$ olur.
:::

::: proof
@thm:srg-moore-srg gereğince çizgenin parametreleri $(k^2 + 1, k, 0, 1)$'dir. Böylece $a - c = -1$ ve $\Delta = 1 + 4(k - 1) = 4k - 3$ olur. @eq:srg-multiplicities gereğince $(f - g)\sqrt\Delta = k^2 - 2k$ olur.

$f = g$ ise $k^2 = 2k$ ve $k = 2$ olur. $f \ne g$ ise @thm:srg-integrality gereğince bir $d$ tam sayısı için $\Delta = d^2$ olur ve $k = (d^2 + 3)/4$ çıkar. O zaman
$$ k^2 - 2k = \frac{(d^2 + 3)(d^2 - 5)}{16} , \qquad \text{yani} \qquad 16(f - g)d = d^4 - 2d^2 - 15 . $$
Sol taraf ve $d^4 - 2d^2$, $d$'nin katlarıdır, bu yüzden $d$, 15'i böler. Böylece $d \in \{1, 3, 5, 15\}$ ve $k \in \{1, 3, 7, 57\}$ olur. $k \ge 2$ olduğu için $k = 1$ değeri dışarıda kalır.
:::

$k = 3$ için @thm:srg-moore-bound ispatı daha fazlasını yapar. Çizgeyi kurar.

::: corollary cor:srg-petersen-unique (Petersen çizgesi tektir) {lean="none: needs an isomorphism to the Petersen graph; the proof is long"}
Derecesi 3 olan her Moore çizgesi Petersen çizgesine izomorftur.
:::

::: proof
Komşuları $x_1, x_2, x_3$ olan bir $v$ köşesi seçin. Her $x_i$'nin iki komşusu daha vardır. Bu altı köşe birbirinden farklıdır ve çizgenin geri kalanını doldurur. Altısının her birinin derecesi 3'tür ve yalnızca bir ayrıtı yukarıya, ebeveyni olan $x_i$ köşesine gider. Başka bir $x_j$'ye ayrıtı yoktur, çünkü bu $v$'den geçen bir 4-döngü yapardı. Böylece altı köşenin ürettiği alt çizge 2-düzenlidir. Bu alt çizgenin üçgeni yoktur, bu yüzden bir 6-döngüdür. Aynı $x_i$'nin iki çocuğu bu döngüde komşu değildir, çünkü bu bir üçgen yapardı. Bu döngü üzerinde aralarındaki uzaklık 2 de değildir, çünkü bu bir 4-döngü yapardı. Bu yüzden 6-döngüde karşılıklıdırlar. Bu, çizgeyi köşelerin adları farkıyla belirler ve Petersen çizgesi derecesi 3 olan bir Moore çizgesidir.
:::

$k = 7$ için tek bir Moore çizgesi vardır [@hoffmansingleton1960]. Bu, 50 köşeli **Hoffman-Singleton çizgesi**dir (Hoffman-Singleton graph). Her biri $0, \dots, 4$ köşeleri üzerinde olan beş beşgen $P_0, \dots, P_4$ ve beş tane beş köşeli yıldız $Q_0, \dots, Q_4$ alın. $P_h$ içinde $j$ köşesi $j \pm 1$'e, $Q_i$ içinde $j \pm 2$'ye komşudur. $P_h$'nin $j$ köşesini, $Q_i$'nin $hi + j$ köşesine 5 modülünde bağlayın (@fig:srg-hoffman-singleton). Her köşenin kendi beşgeninde ya da beş köşeli yıldızında 2, öbür sıradaki 5 komşusu vardır, bu yüzden derece 7'dir. `examples/D3/srg` içindeki testler, bu çizgenin parametrelerinin $(50, 7, 0, 1)$ olduğunu, çevresinin 5 olduğunu ve spektrumunun @sec:srg-eigenvalues kısmındaki tablodaki spektrum olduğunu kontrol eder.

::: figure fig:srg-hoffman-singleton {fig=d3-srg-hoffman-singleton width=0.95}
Hoffman-Singleton çizgesi. Üst sırada $P_0, \dots, P_4$ beşgenleri, alt sırada $Q_0, \dots, Q_4$ beş köşeli yıldızları vardır. $P_h$'nin $j$ köşesi, $Q_i$'nin $hi + j$ köşesine komşudur. 125 ayrıttan yalnızca $P_1$'in 0 köşesinden $Q_i$'nin $i$ köşesine giden 5 ayrıt çizilmiştir.
:::

::: check chk:srg-moore
1. Derecesi 57 olan bir Moore çizgesi için $f$ ve $g$ katlılıklarını ve köşe sayısını bulun.
2. @thm:srg-hoffman-singleton ispatı neden $k = 4$'e izin vermez?
3. Hoffman-Singleton çizgesinde, $P_0$'ın 0 köşesi ile $P_1$'in 0 köşesinin ortak komşusunu bulun.
:::
