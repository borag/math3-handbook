---
title: Menger teoremi
source: content/D3-graph-theory/01-graph-connectivity/05-kcon-menger.md
source_hash: "7e418cdd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kasaba arasındaki çok sayıda ayrık güzergâh, bu kasabaları birbirinden ayıran büyük bir kasaba kümesi gerektirir. Menger teoremi bunun karşıtını verir. Bu bölümün merkezî teoremidir ve D1'deki Kőnig ve Hall teoremleri onun özel durumlarıdır.

## Ayrık yollar

::: definition def:kcon-disjoint-paths (Ayrık yollar)
Bir $x$ köşesinden bir $y$ köşesine giden yolların herhangi ikisinin $x$ ve $y$ dışında ortak köşesi yoksa bu yollara **iç ayrık yollar** (internally disjoint paths) denir. $A, B \subseteq V(G)$ kümeleri için bir [$A$-$B$ yolu]{.idx}, ilk köşesi $A$ içindeki tek köşesi ve son köşesi $B$ içindeki tek köşesi olan bir yoldur. Her $A$-$B$ yolunun $X$ içinde bir köşesi varsa, bir $X$ köşe kümesi [$A$'yı $B$'den ayırır]{.idx}.
:::

::: lean def:kcon-disjoint-paths
:::

$A \cap B$ kümesinin her köşesi, tek başına, uzunluğu 0 olan bir $A$-$B$ yoludur. $A$'dan $B$'ye giden bir yürüyüş bir $A$-$B$ yolu içerir: onu bir yola kısaltın, sonra $A$ içindeki son köşesinden $B$ içindeki sonraki köşeye kadar olan parçayı alın.

$G$'nin $k$ tane ayrık $A$-$B$ yolu varsa, $A$'yı $B$'den ayıran bir kümenin bu yolların her birinde ayrı bir köşesi vardır, dolayısıyla kümenin en az $k$ köşesi vardır. @fig:kcon-menger, iki sayının da 3 olduğu bir durumu gösteriyor.

::: figure fig:kcon-menger {fig=d3-kcon-menger width=0.85}
$s$'den $t$'ye giden üç iç ayrık yol ve $s$'yi $t$'den ayıran, içi boş köşelerden oluşan $\{x_1, x_2, x_3\}$ kümesi.
:::

## Teorem

::: theorem thm:kcon-menger (Menger teoremi) {lean="none: Menger's theorem is not in Mathlib; the proof is long"}
1. Her $G$ çizgesi ve tüm $A, B \subseteq V(G)$ kümeleri için, $A$'yı $B$'den ayıran bir kümenin en küçük büyüklüğü, ayrık $A$-$B$ yollarının en büyük sayısına eşittir.
2. Komşu olmayan iki $x$ ve $y$ köşesi için, $x$'i $y$'den ayıran bir köşe kümesinin en küçük büyüklüğü, $x$'ten $y$'ye giden iç ayrık yolların en büyük sayısına eşittir.
:::

1\. maddenin aşağıdaki ispatı Göring'e aittir [@goring2000]. Ayrıt sayısı üzerinden tümevarımı ve Kısım 4'teki daraltmayı kullanır. Bir $e = xy$ ayrıtı için, $A$ ne $x$'i ne de $y$'yi içeriyorsa $A' = A$ olsun, aksi hâlde $A'$, $A \setminus \{x, y\}$ kümesine $v_e$ eklenerek elde edilen küme olsun. $B'$ kümesini aynı biçimde tanımlayın.

::: proof
$k$, $A$'yı $B$'den ayıran bir kümenin en küçük büyüklüğü olsun. $G$'nin $k$ tane ayrık $A$-$B$ yolu olduğunu ayrıt sayısı üzerinden tümevarımla gösteririz. $G$'nin ayrıtı yoksa $A$-$B$ yolları $A \cap B$ kümesinin tek tek köşeleridir. O zaman $A \cap B$ ayırır, yani $k = \lvert A \cap B \rvert$ olur ve bu köşeler $k$ tane ayrık yoldur.

$e = xy$ bir ayrıt olsun ve $G$'nin $k$ tane ayrık $A$-$B$ yolu olmadığını varsayalım. O zaman $G/e$ çizgesinin de $k$ tane ayrık $A'$-$B'$ yolu yoktur. Gerçekten, bunlardan en çok biri $v_e$'den geçer ve $G$'de, $A$-$B$ yolları içeren ayrık yürüyüşlere dönüşürler. Tümevarımla, $k$'den az köşeli bir $Y$ kümesi $G/e$ içinde $A'$'yı $B'$'den ayırır. $v_e \notin Y$ ise $Y$, $G$ içinde $A$'yı $B$'den ayırır, çünkü bir $A$-$B$ yolunun $G/e$ içindeki görüntüsü bir $A'$-$B'$ yolu içerir. Bu, $k$'nin seçimiyle çelişir. Demek ki $v_e \in Y$ olur ve $X = (Y \setminus \{v_e\}) \cup \{x, y\}$ kümesi $G$ içinde $A$'yı $B$'den ayırır; $\lvert X \rvert = \lvert Y \rvert + 1 \le k$ olur. Dolayısıyla $\lvert X \rvert = k$ olur.

Şimdi $G - e$ çizgesini ele alalım. $S$, $G - e$ içinde $A$'yı $X$'ten ayırsın. $G$'nin bir $A$-$B$ yolu $P$, $X$ ile kesişir; $X$ içindeki ilk köşesine kadar olan parçası $e$'yi kullanmaz, çünkü $e$'nin iki ucu da $X$ içindedir. Bu parça $G - e$'nin bir $A$-$X$ yoludur, dolayısıyla $S$ ile kesişir. Böylece $S$, $G$ içinde $A$'yı $B$'den ayırır ve $\lvert S \rvert \ge k$ olur. Tümevarımla $G - e$'nin $k$ tane ayrık $A$-$X$ yolu vardır ve aynı biçimde $k$ tane ayrık $X$-$B$ yolu vardır. $X$'in her köşesi birinci yollardan birini bitirir ve ikinci yollardan birini başlatır.

Bir $A$-$X$ yolu $P$ ile bir $X$-$B$ yolu $Q$, $X$ dışında bir $u$ köşesini paylaşmaz. Aksi hâlde $P$'nin $u$'ya kadar olan kısmı, ardından $Q$'nun $u$'dan sonrası, $A$'dan $B$'ye giden ve $X$'e hiç uğramayan bir yürüyüş olurdu. Böylece $x \in X$ köşesinde biten $P$ yolu ile $x$'te başlayan $Q$ yolu yalnızca $x$'te buluşur ve birlikte $A$'dan $B$'ye giden bir yol oluştururlar. Bu biçimde oluşan $k$ yol ayrıktır ve her biri bir $A$-$B$ yolu içerir. Bu, varsayımımızla çelişir.

2\. madde için 1. maddeyi $G - \{x, y\}$ çizgesine, $A = N(x)$ ve $B = N(y)$ alarak uygulayın. $x$'ten $y$'ye giden bir yolun iç kısmı $A$'dan $B$'ye giden bir yürüyüştür ve bir $A$-$B$ yolu, $x$ ve $y$ eklenince $x$'ten $y$'ye giden bir yola dönüşür. Böylece ayırıcı kümeler ile ayrık yollar iki çizgede birbirine karşılık gelir.
:::

## Global biçimler

[[edge-connectivity|Ayrıt bağlantılılığı]] için teoremin kendi biçimi vardır. İki yol, hiçbir ayrıtı paylaşmıyorsa [ayrıt ayrık]{.idx} yollardır.

::: theorem thm:kcon-menger-edge (Ayrıtlar için Menger teoremi) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Bir çizgenin farklı iki $x$ ve $y$ köşesi için, kaldırıldığında $x$'ten $y$'ye hiç yol bırakmayan ayrıtların en küçük sayısı, $x$'ten $y$'ye giden ayrıt ayrık yolların en büyük sayısına eşittir.
:::

Kısım 6 bunu ispatlar, @exr:kcon-line-graph alıştırması da onu @thm:kcon-menger teoreminden türetir. Whitney, iki yerel biçimle $k$-bağlantılılığı yollar hakkında bir önermeye dönüştürdü [@whitney1932].

::: lemma lem:kcon-delete-edge (Bir ayrıtı silmek)
$G$, $k \ge 1$ için $k$-bağlantılı ve $e$ bir ayrıt ise $G - e$ çizgesi $(k - 1)$-bağlantılıdır.
:::

::: proof
$S$ en çok $k - 2$ köşeli olsun ve $G - e - S$ bağlantısız olsun. $G - S$ bağlantılı olduğundan $e = xy$, $G - S$ çizgesinin bir köprüsüdür ve $G - S - e$ çizgesinin $x \in X$ ve $y \in Y$ olan iki bileşeni vardır. Birlikte $n - \lvert S \rvert \ge 3$ köşeleri vardır, dolayısıyla bunlardan birinin, diyelim $X$'in, $x$ dışında bir köşesi vardır. O zaman $G - (S \cup \{x\})$ bağlantısızdır, oysa $S \cup \{x\}$ kümesinin $k$'den az köşesi vardır. Bu imkânsızdır.
:::

::: lean lem:kcon-delete-edge
:::

::: theorem thm:kcon-whitney-k-connected (Whitney teoremi) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
$G$'nin en az iki köşesi olsun.

1. $G$ ancak ve ancak herhangi iki köşesi $k$ tane iç ayrık yolla birleştiriliyorsa $k$-bağlantılıdır.
2. $G$ ancak ve ancak herhangi iki köşesi $k$ tane ayrıt ayrık yolla birleştiriliyorsa $k$-ayrıt-bağlantılıdır.
:::

::: proof
1. Herhangi iki köşenin $k$ tane iç ayrık yolla birleştirildiğini varsayalım. O zaman $G$'nin en az $k + 1$ köşesi vardır, çünkü en çok bir yolun iç köşesi yoktur. $k$'den az köşeli bir $S$ kümesi, $S$ dışındaki iki köşe arasındaki $k$ yoldan en az biriyle kesişmez, dolayısıyla $G - S$ bağlantılıdır. Tersine, $G$ $k$-bağlantılı ve $x \ne y$ olsun. $x$ ve $y$ komşu değilse, onları ayıran her kümenin en az $k$ köşesi vardır ve @thm:kcon-menger $k$ yol verir. $xy$ bir ayrıt ise, @lem:kcon-delete-edge gereğince $G - xy$ çizgesi $(k - 1)$-bağlantılıdır, dolayısıyla ilk durum gereğince $x$'ten $y$'ye giden $k - 1$ iç ayrık yolu vardır. $xy$ ayrıtı $k$'inci yoldur.
2. $k$'den az ayrıtlı bir küme, $k$ ayrıt ayrık yoldan en az birinin hiçbir ayrıtını içermez. Tersine, $G$ $k$-ayrıt-bağlantılı ise $k$'den az ayrıtlı hiçbir küme $x$'i $y$'ye yolsuz bırakmaz ve @thm:kcon-menger-edge $k$ tane ayrıt ayrık yol verir.
:::

::: example
[[petersen-graph|Petersen çizgesi]] 3-bağlantılıdır. Onu @fig:kcon-ears içindeki gibi numaralandırın: dış döngü $0, \dots, 4$, kollar $i\,(i+5)$ ve iç ayrıtlar $5\,7$, $7\,9$, $9\,6$, $6\,8$, $8\,5$. $i$ ve $5 + i$ üzerine uygulanan, 5 modülünde $i \mapsto i + 1$ ve $i \mapsto -i$ dönüşümleri farkıyla, komşu olmayan her köşe çifti $\{0, 2\}$, $\{5, 6\}$, $\{0, 6\}$ ve $\{0, 7\}$ çiftlerinden biridir. Her birini üç iç ayrık yol birleştirir: $0\,1\,2$, $0\,4\,3\,2$, $0\,5\,7\,2$; $5\,8\,6$, $5\,0\,1\,6$, $5\,7\,9\,6$; $0\,1\,6$, $0\,5\,8\,6$, $0\,4\,9\,6$; $0\,5\,7$, $0\,1\,2\,7$, $0\,4\,9\,7$. Dolayısıyla @thm:kcon-whitney-k-connected gereğince $\kappa = 3$ olur.
:::

## Yelpazeler ve döngüler

::: lemma lem:kcon-expansion (Genişletme lemması)
$G$ $k$-bağlantılı ve $G'$, $G$'nin en az $k$ köşesine komşu yeni bir $y$ köşesi eklenmiş hâli ise $G'$ de $k$-bağlantılıdır.
:::

::: proof
$S$'nin $k$'den az köşesi olsun. $y \in S$ ise $G' - S = G - (S \setminus \{y\})$ bağlantılıdır. $y \notin S$ ise $G - S$ bağlantılıdır ve $y$'nin $S$ dışında bir komşusu vardır. Ayrıca $G'$'nin $k + 1$'den fazla köşesi vardır.
:::

::: lean lem:kcon-expansion
:::

::: lemma lem:kcon-fan (Yelpaze lemması) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
$G$ $k$-bağlantılı olsun, $x$ bir köşe ve $U$, $x$'i içermeyen en az $k$ köşeli bir küme olsun. O zaman $G$'de $x$'ten $U$'ya giden, yalnızca $x$'i paylaşan ve $U$ ile yalnızca son köşelerinde kesişen $k$ yol vardır.
:::

::: proof
$U$'nun tamamına komşu bir $y$ köşesi ekleyin. Yeni çizge @lem:kcon-expansion gereğince $k$-bağlantılıdır ve $x$ ile $y$ komşu değildir, dolayısıyla @thm:kcon-menger, $x$'ten $y$'ye giden $k$ iç ayrık yol verir. Her birinden $y$'yi çıkarın ve her yolu $U$ içindeki ilk köşesinde kesin.
:::

Böyle bir yol kümesine $x$'ten $U$'ya bir [yelpaze]{.idx} denir. @fig:kcon-fan, 4-bağlantılı bir çizgede bir yelpaze gösteriyor.

::: figure fig:kcon-fan {fig=d3-kcon-fan width=0.5}
Her köşenin her iki yanda en yakın iki köşeye komşu olduğu, on köşeli 4-bağlantılı çizgede $x = 0$'dan $U = \{4, 5, 6, 7\}$ kümesine bir yelpaze. $0\,2\,4$, $0\,1\,3\,5$, $0\,8\,6$ ve $0\,9\,7$ dört yolu yalnızca $0$'ı paylaşır.
:::

::: corollary cor:kcon-two-paths (İki küme arasındaki yollar) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
$G$ $k$-bağlantılı ve $A, B \subseteq V(G)$ kümelerinin her birinin en az $k$ köşesi varsa, $G$'nin $k$ tane ayrık $A$-$B$ yolu vardır.
:::

::: proof
$X$'in $k$'den az köşesi olsun. O zaman $G - X$ bağlantılıdır ve $A$'dan bir, $B$'den bir köşesi vardır, dolayısıyla bir $A$-$B$ yolu vardır. Bu nedenle böyle hiçbir $X$, $A$'yı $B$'den ayırmaz ve @thm:kcon-menger $k$ yol verir.
:::

Dirac, @thm:kcon-whitney-two-connected teoremini iki köşeden $k$ köşeye genişletti [@dirac1960].

::: proposition prop:kcon-dirac-cycle (Döngüler üzerine Dirac teoremi) {lean="none: rests on Menger's theorem and the fan lemma"}
$k \ge 2$ olsun. $k$-bağlantılı bir çizgede herhangi $k$ köşe ortak bir döngü üzerinde bulunur.
:::

::: proof
$k$ üzerinden tümevarım kullanırız; $k = 2$ durumu @thm:kcon-whitney-two-connected teoremidir. $k \ge 3$ olsun, $S$ $k$ köşeli bir küme ve $x \in S$ olsun. Çizge $(k - 1)$-bağlantılıdır, dolayısıyla bir $C$ döngüsü $S \setminus \{x\}$ kümesini içerir. $x \in C$ ise işimiz biter.

$x \notin C$ olsun ve $C$'nin en az $k$ köşesi olsun. @lem:kcon-fan gereğince, $x$'ten $V(C)$'ye giden, yalnızca $x$'i paylaşan ve $C$ ile yalnızca $C$ üzerindeki sıralarına göre numaralanmış $u_1, \dots, u_k$ uçlarında kesişen $k$ yol vardır. Bu uçlar $C$'yi $k$ yaya böler ve $S$'nin yalnızca $k - 1$ köşesi $C$ üzerinde bulunur, dolayısıyla bir yayın içinde $S$'nin hiçbir köşesi yoktur. Bu yayı, uçlarından $x$'e giden iki yelpaze yoluyla değiştirin. Yeni döngü $S$'yi içerir.

$C$'nin $k$'den az köşesi varsa $V(C) = S \setminus \{x\}$ olur. @lem:kcon-fan lemmasını $k - 1$ için kullanarak $x$'ten $V(C)$'ye giden $k - 1$ yollu bir yelpaze alın. Uçlardan ikisi $C$ üzerinde komşudur; aralarındaki ayrıtı iki yelpaze yoluyla değiştirin.
:::

::: check chk:kcon-menger
1. $Q_3$ küpünün iki karşıt köşesi arasında üç iç ayrık yol bulun.
2. @thm:kcon-menger teoreminin 2. maddesinde $x$ ve $y$ neden komşu olmamalıdır?
3. @fig:kcon-fan içinde $0$'dan $\{3, 4, 5, 6\}$ kümesine bir yelpaze bulun.
:::
