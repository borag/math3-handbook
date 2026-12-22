---
title: Altbölüntüler ve minörler
source: content/D3-graph-theory/12-kuratowski/02-kur-minors.md
source_hash: "c80acddc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemsel olmayan bir çizge içeren çizge de düzlemsel değildir. “İçermek” üç anlama gelebilir: alt çizge olarak, altbölüntü olarak ya da minör olarak. Bu kısım, üçünü $K_5$ ve $K_{3,3}$ için karşılaştırır.

## Altbölüntüler

::: definition def:kur-subdivision (Altbölüntü ve topolojik minör)
Bir $H$ çizgesinin her $uv$ ayrıtını $u$'dan $v$'ye giden bir yolla değiştirerek elde edilen çizgeye $H$'nin bir **altbölüntü**sü (subdivision) denir. Yolların iç köşeleri yenidir ve farklı yolların ortak bir iç köşesi yoktur. $H$'nin her köşesine altbölüntünün bir [dal köşesi]{.idx} denir. $G$'nin, $H$'nin bir altbölüntüsü olan bir alt çizgesi varsa, $H$ çizgesine $G$'nin bir **topolojik minör**ü (topological minor) denir.
:::

::: lean def:kur-subdivision
:::

Uzunluğu 1 olan bir yola izin verilir, bu yüzden $H$ kendisinin bir altbölüntüsüdür. Her yolu tek bir yay olarak okursak, $H$'nin bir altbölüntüsünün çizimi $H$'nin bir çizimidir. Bu yüzden düzlemsel olmayan bir topolojik minörü olan çizge düzlemsel değildir. $G$'nin bir [Kuratowski alt çizgesi]{.idx}, $K_5$'in ya da $K_{3,3}$'ün bir altbölüntüsü olan alt çizgesidir. @fig:kur-subdivision içindeki resim, Petersen çizgesinde böyle bir alt çizgeyi gösteriyor.

::: figure fig:kur-subdivision {fig=d3-kur-subdivision width=0.42}
Petersen çizgesinin kalın çizilmiş bir Kuratowski alt çizgesi. $K_{3,3}$'ün bir parçasının dal köşeleri noktalar, öbür parçanın dal köşeleri karelerdir. Kalın yolların bir ya da iki ayrıtı vardır. İçi boş köşe ve ondan çıkan, noktalı çizilmiş üç ayrıt kullanılmaz.
:::

$H$'nin bir altbölüntüsünde dal köşelerinin dereceleri $H$'dekilerle aynıdır, öbür köşelerin derecesi 2'dir. Petersen çizgesi kübiktir, bu yüzden dal köşelerinin derecesi 4 olması gereken $K_5$'in hiçbir altbölüntüsünü içermez.

## Minörler

::: definition def:kur-minor (Minör)
$G$'nin, $H$'nin her $h$ köşesi için bir tane olmak üzere, şu iki özelliği olan ayrık $V_h$ köşe kümeleri varsa $H$ çizgesine $G$'nin bir **minör**ü (minor) denir. Her $G[V_h]$ bağlantılıdır ve $H$'nin her $hk$ ayrıtı için $G$'nin bir ayrıtı $V_h$'yi $V_k$'ye bağlar. Her $V_h$ kümesine bir [dal kümesi]{.idx} denir.
:::

::: lean def:kur-minor
:::

Her dal kümesinin içindeki bütün ayrıtları daraltın, öbür köşeleri silin ve $H$'nin gerek duymadığı ayrıtları silin. Sonuç $H$'dir. Tersine, bir silme ve daraltma dizisi (@def:kcon-contraction) bir minör verir ve bu minörün dal kümeleri birleşen köşelerin kümeleridir. Bir minörün minörü de bir minördür: dal kümelerinin birleşimini alın.

$G$ içindeki bir $H$ altbölüntüsü, $H$'yi bir minör olarak verir. Bir dal kümesi için bir dal köşesini, ondan başlayan yolların iç köşeleriyle birlikte alın, ancak iç köşesi olan her yoldan bir iç köşeyi dışarıda bırakın. Böylece bir topolojik minör bir minördür. Karşıtı doğru değildir. @fig:kur-minor içindeki resimde Petersen çizgesinin beş kolu daraltılarak $K_5$ elde edilir, ama Petersen çizgesinin $K_5$'in hiçbir altbölüntüsü yoktur.

::: figure fig:kur-minor {fig=d3-kur-minor width=0.42}
Bir $K_5$ minörünün beş dal kümesiyle Petersen çizgesi, her küme için bir renk. Her dal kümesi, bir dış köşeyi bir iç köşeye bağlayan bir koldur. Herhangi iki dal kümesi, dış döngünün ya da içteki beş köşeli yıldızın bir ayrıtıyla bağlanır.
:::

Bir çizge ailesi, kendi çizgelerinin her minörünü içeriyorsa bu aileye **minör-kapalı** (minor-closed) denir.

::: theorem thm:kur-minor-closed (Düzlemsel çizgeler minör-kapalıdır) {lean="none: needs graph minors and planarity, which Mathlib does not have"}
Düzlemsel bir çizgenin her minörü düzlemseldir.
:::

::: proof
$G$'nin bir çizimi, $G - v$ ve $G - e$ çizimlerini içerir. Bu yüzden @def:kur-minor sonrasındaki açıklamaya göre, bir düzlem çizgesi $G$'nin $e = xy$ ayrıtı için $G/e$'yi çizmek yeter. $A$, $e$'nin yayı olsun. $A$'ya yeterince yakın noktalar, $A$'nın çevresinde ince bir bant oluşturur. Bu bant yalnızca $x$ ve $y$ köşelerindeki ayrıtlarla, her biriyle uç noktasına yakın kısa bir parçada kesişir. $A$'yı silin. $z \ne x$ olan her $yz$ ayrıtı artık banda girdiği noktada biter. Onu bandın içinde $A$ boyunca $x$'e kadar sürdürün ve devamları $A$'dan farklı uzaklıklarda, $y$ çevresindeki ayrıtların sırasına göre tutun. Bunlar kesişmez ve $x$ köşesi artık $G/e$'nin yeni köşesinin rolünü oynar. İki ayrıtın artık $x$'i aynı köşeye bağladığı yerde, bunlardan birini silin.
:::

En büyük derecesi 3 olan iki çizge için iki kavram örtüşür. İspat, bağlantılı bir çizgede üç köşe hakkındaki şu lemmayı kullanır.

::: lemma lem:kur-tripod (Bağlantılı bir çizgede üç köşe) {lean="none: Mathlib has no internally disjoint paths; the proof is long"}
$D$ bağlantılı bir çizge ve $a, b, c$ de $D$'nin köşeleri olsun. O zaman $D$'nin bir $z$ köşesi ve $z$'den $a$, $b$ ve $c$'ye giden, yalnızca $z$'de buluşan üç yolu vardır. Bir yolun uzunluğu 0 olabilir.
:::

::: proof
$D$ içinde $a$'dan $b$'ye giden bir $P$ yolu ve $c$'den $P$'nin bir köşesine giden en kısa bir $Q$ yolu alın. $z$, $Q$'nun $P$ üzerindeki ucu olsun. $P$'nin $z$'den $a$'ya ve $b$'ye giden iki parçası ile $Q$'nun $z$'den $c$'ye giden parçası yalnızca $z$'de buluşur, çünkü $Q$'nun $P$ üzerinde yalnızca $z$ vardır.
:::

::: theorem thm:kur-k5-k33-minor (Kuratowski çizgelerinin minörleri ve altbölüntüleri) {lean="none: needs graph minors and subdivisions, which Mathlib does not have"}
1. $K_{3,3}$, $G$'nin bir minörü ise $G$'nin $K_{3,3}$'ün bir altbölüntüsü vardır.
2. $K_5$, $G$'nin bir minörü ise $G$'nin $K_5$'in ya da $K_{3,3}$'ün bir altbölüntüsü vardır.

Böylece $G$'nin ancak ve ancak bir Kuratowski alt çizgesi varsa bir $K_5$ ya da $K_{3,3}$ minörü vardır.
:::

::: proof
1. $V_h$ dal kümeleri olsun. $K_{3,3}$'ün her $hk$ ayrıtı için $G$'nin $V_h$'den $V_k$'ye giden bir ayrıtını seçin. Her $V_h$ kümesi, $V_h$'nin birbirinden farklı olmaları gerekmeyen $a$, $b$ ve $c$ köşelerinde üç seçilmiş ayrıtla buluşur. $G[V_h]$ içinde @lem:kur-tripod, $a$, $b$ ve $c$'ye giden, yalnızca $z_h$'de buluşan üç yolu olan bir $z_h$ köşesi verir. $z_h$ köşeleri, yollar ve seçilmiş ayrıtlar, dal köşeleri $z_h$ olan bir $K_{3,3}$ altbölüntüsü oluşturur.

2. Dal kümeleri arasındaki ayrıtları daha önce olduğu gibi seçin. Şimdi her $V_h$ kümesi, $a, b, c, d$ köşelerinde dört seçilmiş ayrıtla buluşur. @lem:kur-tripod, $G[V_h]$ içinde $a$, $b$ ve $c$'ye giden, yalnızca $z$'de buluşan yolları olan bir $z$ köşesi verir. $d$'den bu üç yolun bir $y$ köşesine giden en kısa bir $Q$ yolu alın. $y = z$ ise $z$'den $a, b, c, d$'ye giden, yalnızca $z$'de buluşan dört yol vardır; bu durumda $V_h$'ye yıldız deyin. Beş dal kümesinin hepsi yıldızsa, 1. maddedeki gibi $K_5$'in bir altbölüntüsünü elde ederiz.

Aksi hâlde bir $V_v$ yıldız değildir ve $y \ne z$ üç yoldan birinin, örneğin $c$'ye giden yolun üzerindedir. $x = z$ alın ve $R$, bu yolun $x$'ten $y$'ye giden parçası olsun. O zaman $x$'ten $a$ ve $b$'ye iki yol, $y$'den $c$ ve $d$'ye iki yol gider ve bu yollar ile $R$ yalnızca uçlarında buluşur. $a_1, a_2$, seçilmiş ayrıtların $x$ tarafında eriştiği iki dal kümesi, $b_1, b_2$ ise $y$ tarafında eriştiği iki dal kümesi olsun. $V_{a_1}, V_{a_2}, V_{b_1}, V_{b_2}$ kümelerinin her birinde @lem:kur-tripod, üç yollu bir merkez verir: $V_{a_i}$ içinde $V_v$, $V_{b_1}$ ve $V_{b_2}$'ye giden seçilmiş ayrıtlara, $V_{b_i}$ içinde ise $V_v$, $V_{a_1}$ ve $V_{a_2}$'ye giden seçilmiş ayrıtlara. Bu, $\{x, b_1, b_2\}$ ve $\{y, a_1, a_2\}$ parçalarıyla bir $K_{3,3}$ altbölüntüsüdür; burada $b_i$ ve $a_i$ merkezleri gösterir. $R$ yolu, $x$'ten $y$'ye giden ayrıtı verir.

Son iddia, yukarıdaki açıklamalara göre bir Kuratowski alt çizgesi bir minör verdiği için çıkar.
:::

::: lemma lem:kur-contraction (Daraltma Kuratowski alt çizgelerini korur) {lean="none: needs edge contraction and subdivisions, which Mathlib does not have"}
$G/e$ çizgesinin bir Kuratowski alt çizgesi varsa $G$'nin de vardır.
:::

::: proof
@thm:kur-k5-k33-minor gereğince $G/e$ çizgesinin bir minörü $K_5$ ya da $K_{3,3}$'tür. $G/e$'nin bir minörü $G$'nin de bir minörüdür. Böylece $G$'nin de aynı minörü vardır ve @thm:kur-k5-k33-minor, $G$'nin bir Kuratowski alt çizgesini verir.
:::

::: check chk:kur-minors
1. $K_4$, $Q_3$ küpünün bir minörü müdür? Topolojik minörü müdür?
2. $C_6$ döngüsünün iki karşıt ayrıtını daraltırsanız hangi çizgeyi elde edersiniz?
3. $K_5$'in bir altbölüntüsünün derecesi 4 olan en az beş köşesi neden vardır?
:::
