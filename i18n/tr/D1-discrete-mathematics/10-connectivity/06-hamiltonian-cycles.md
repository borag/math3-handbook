---
title: Hamilton döngüleri
source: content/D1-discrete-mathematics/10-connectivity/06-hamiltonian-cycles.md
source_hash: "62841015"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler'in sorusu, her ayrıtı bir kez kullanan bir tur ister. Aynı soruyu köşeler için sorarsak, her köşeyi bir kez ziyaret eden bir tur isteriz. Bu soru Euler'in sorusunun ikizi gibi görünür ama çok daha zordur. Bir programın hızlı sınayabileceği bir koşul bilinmiyor ve en iyi genel sonuçlar yeterli olan ama gerekli olmayan koşullar verir.

## Hamilton'un oyunu

::: definition def:hamiltonian-cycle (Hamilton döngüsü)
Bir $G$ çizgesinin her köşesini içeren döngüye $G$'nin bir **Hamilton döngüsü** (Hamiltonian cycle) denir. Her köşeyi içeren yola [Hamilton yolu]{.idx} denir. Hamilton döngüsü olan çizgeye [Hamilton çizgesi]{.idx} denir.
:::

::: lean def:hamiltonian-cycle
:::

1857'de Hamilton, bir düzgün on iki yüzlünün köşeleri üzerinde İkosyen oyununu icat etti. Oyuncu, ayrıtlar boyunca 20 köşenin hepsini ziyaret eden bir tur bulmalıdır. @fig:hamilton-dodecahedron içindeki resim, çizgeyi düzlemde ve bir çözümle birlikte gösterir. $n \ge 3$ için $K_n$ ve $C_n$ çizgeleri Hamilton çizgesidir. $d \ge 2$ için $Q_d$ hiperküpü de Hamilton çizgesidir. Bunun için, ardışık herhangi iki kelimenin yalnızca bir yerde farklı olduğu bir ikili kelime listesi kullanılır (@exr:conn-gray-code).

::: figure fig:hamilton-dodecahedron {fig=d1-hamilton-dodecahedron width=0.4}
Düzgün on iki yüzlünün çizgesi: 20 köşe ve 30 ayrıt var, her köşenin derecesi 3. Renkli ayrıtlar bir Hamilton döngüsü oluşturur.
:::

Bir çizgenin Hamilton çizgesi olduğunu göstermek için bir döngü verin. Olmadığını göstermek için köşelerin $n!$ sıralamasının hepsini taramak yalnızca küçük $n$ için işe yarar. Bazı çizgelerde bir sayma argümanı yardımcı olur.

::: proposition prop:conn-hamilton-components (Hamilton çizgesinden köşe çıkarmak)
$G$ bir Hamilton çizgesi ve $S$, $k$ köşeli boş olmayan bir küme olsun. O zaman $G - S$, yani $S$'nin köşeleri ve ayrıtları çıkarılmış çizge, en çok $k$ bileşene sahiptir.
:::

::: proof
$C$ bir Hamilton döngüsü olsun. $S$'nin $k$ köşesini $C$'den çıkarın. Döngü, her biri bir yol ya da boş olan en çok $k$ parçaya ayrılır ve bu yollar $G - S$'nin bütün köşelerini içerir. Her yol $G - S$'nin tek bir bileşeninde yer alır, bu yüzden en çok $k$ bileşen vardır.
:::

::: lean prop:conn-hamilton-components
:::

Demek ki $p < q$ olan $K_{p,q}$ Hamilton çizgesi değildir: küçük taraftaki $p$ köşeyi çıkarırsak geriye $q$ yalıtılmış köşe kalır. Tek sayıda köşesi olan bir iki parçalı çizge de Hamilton çizgesi değildir, çünkü bir döngü iki taraf arasında dönüşümlü gider ve uzunluğu çifttir. Petersen çizgesi Hamilton çizgesi değildir ama bu iki sınama bunu göstermez. @exr:conn-petersen-hamilton alıştırması durumlara ayırarak bir ispat verir.

Bir çizgenin Hamilton çizgesi olup olmadığına karar vermek, NP-tam denen problemler sınıfına girer. Bunun için hızlı bir algoritma, binlerce başka problem için de hızlı algoritmalar verirdi ve böyle bir algoritmanın olup olmadığını kimse bilmiyor. Bu, sonraki bir ciltte ele alınan P-NP problemidir.

## Dirac teoremi

Çok ayrıtı olan bir çizgenin Hamilton çizgesi olması beklenir. Dirac bunu 1952'de kesin hâle getirdi [@dirac1952].

::: theorem thm:dirac (Dirac teoremi)
$G$, $n \ge 3$ köşeli ve $\delta(G) \ge n/2$ olan bir çizge olsun. O zaman $G$ bir Hamilton çizgesidir.
:::

::: proof
$n/2 \ge (n - 1)/2$ olduğundan, @ex:conn-large-degree örneği gereğince $G$ bağlantılıdır. $P = (v_1, \dots, v_k)$, $G$'deki en uzun yollardan biri olsun. $v_1$'in her komşusu $P$ üzerindedir, çünkü aksi hâlde o komşudan başlayan daha uzun bir yol olurdu. Aynısı $v_k$ için de geçerlidir. Böylece $k \ge \delta(G) + 1 \ge n/2 + 1$ olur ve $n \ge 3$ olduğundan $k \ge 3$ olur.

$A$, $v_1 v_{i+1} \in E$ olan $i \in \{1, \dots, k - 1\}$ sayılarının kümesi, $B$ de $v_i v_k \in E$ olan $i \in \{1, \dots, k - 1\}$ sayılarının kümesi olsun. O zaman $\lvert A \rvert = \deg(v_1) \ge n/2$ ve $\lvert B \rvert = \deg(v_k) \ge n/2$ olur. İkisi de $k - 1 < n$ elemanlı bir kümenin alt kümesidir, bu yüzden ortak bir $i$ elemanları vardır. Bu $i$ için şu liste $P$'nin $k$ köşesinin hepsinden geçen bir döngüdür:
$$ C = (v_1, v_2, \dots, v_i, v_k, v_{k-1}, \dots, v_{i+1}, v_1) $$
@fig:dirac-rotation içindeki resim bu döngüyü gösterir.

$k < n$ olduğunu varsayalım. $G$ bağlantılı olduğundan, $C$'nin dışındaki bir $w$ köşesi, $C$'nin bir $v_j$ köşesine komşudur. $w$'den başlayın, $v_j$'ye gidin, sonra $C$ üzerinde $v_j$'nin bir yöndeki komşusuna kadar döngüyü dolaşın. Bu yolun $k + 1$ köşesi vardır ve bu, $P$'nin seçimiyle çelişir. Demek ki $k = n$ ve $C$ bir Hamilton döngüsüdür.
:::

::: lean thm:dirac
:::

::: figure fig:dirac-rotation {fig=d1-dirac-rotation width=0.75}
Dirac teoreminin ispatındaki adım. En uzun $v_1, \dots, v_k$ yolu doğru üzerindedir. $v_1 v_{i+1}$ ve $v_i v_k$ ayrıtları, kesikli $v_i v_{i+1}$ ayrıtının yerini alır ve sonuç, yolun bütün köşelerinden geçen bir döngüdür.
:::

$n/2$ sınırı daha aşağı inemez. $K_{k, k+1}$ çizgesinin $n = 2k + 1$ köşesi ve $\delta = k = (n - 1)/2$ vardır ve @prop:conn-hamilton-components gereğince Hamilton çizgesi değildir. Ore aynı ispatla daha güçlü bir teorem buldu [@ore1960], Bondy ve Chvátal ise bunun da daha güçlüsünü buldu [@bondy1976]. @exr:conn-ore-closure alıştırması ikisini de adım adım ele alır.

::: pitfall pit:conn-dirac-converse (Dirac koşulu gerekli değildir)
Teorem yeterli olan bir koşul verir, gerekli olan bir koşul değil. $C_{100}$ döngüsü Hamilton çizgesidir ve $\delta = 2$'dir. Bir çizge Dirac koşulunu sağlamıyorsa henüz hiçbir şey bilmiyorsunuz.
:::

::: check chk:conn-hamilton
1. $K_{3,3}$ bir Hamilton çizgesi midir? $K_{3,4}$ öyle midir?
2. Dirac teoremi $Q_3$'ün Hamilton çizgesi olduğunu gösterir mi? $Q_3$ Hamilton çizgesi midir?
3. 10 köşeli bir çizgede bütün dereceler en az 5'tir. Bu çizgenin neden bir Hamilton yolu olduğunu açıklayın.
:::
