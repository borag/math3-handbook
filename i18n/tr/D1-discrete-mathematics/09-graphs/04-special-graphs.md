---
title: Özel çizgeler
source: content/D1-discrete-mathematics/09-graphs/04-special-graphs.md
source_hash: "d72f7891"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı çizgeler o kadar sık karşımıza çıkar ki adları vardır. Bu kısım, @fig:graph-gallery içindeki resimde görülen altı aileyi ve tek başına bir çizgeyi tanıtır. Her biri için köşeleri ve ayrıtları sayar, dereceleri buluruz. Bunlar, sonraki bölümlerin teoremleri için sınama örnekleridir.

::: figure fig:graph-gallery {fig=d1-graph-gallery width=1.0}
Adı olan altı çizge. $K_5$ tam çizgesinde 10 ikilinin hepsi ayrıttır. $C_6$ döngü çizgesi ve $P_4$ yol çizgesi, köşelerden oluşan bir halka ve bir sıradır. $K_{3,3}$ tam iki parçalı çizgesi, bir tarafın her köşesini öbür tarafın her köşesine bağlar. $Q_3$ küpünün 8 köşesi ve 12 ayrıtı vardır. Petersen çizgesinin 10 köşesi ve 15 ayrıtı vardır.
:::

## Tam çizgeler, yollar ve döngüler

::: definition def:graph-complete-path-cycle (Tam çizgeler, yollar, döngüler)
$n \ge 1$ olsun.

1. $n$ köşeli olup bu köşelerin her ikilisini ayrıt olarak içeren $K_n$ çizgesine **tam çizge** (complete graph) denir.
2. Köşeleri $v_1, \dots, v_n$, ayrıtları $v_1 v_2, v_2 v_3, \dots, v_{n-1} v_n$ olan $P_n$ çizgesine **yol çizgesi** (path) denir.
3. $n \ge 3$ için $P_n$ yol çizgesine bir ayrıt daha, $v_n v_1$ ayrıtını ekleyerek elde edilen $C_n$ çizgesine **döngü çizgesi** (cycle) denir.
:::

::: lean def:graph-complete-path-cycle
:::

$K_n$ çizgesinin $\binom{n}{2}$ ayrıtı vardır ve $(n - 1)$-düzenlidir. $P_n$ yol çizgesinin $n - 1$ ayrıtı vardır; $n \ge 3$ ise iki uç köşesinin derecesi 1, diğerlerinin derecesi 2'dir. $C_n$ döngü çizgesinin $n$ ayrıtı vardır ve 2-düzenlidir. Döngü için $n \ge 3$ gerekir: iki köşe olsaydı $v_2 v_1$ ayrıtı, $v_1 v_2$ ayrıtının ikinci kez yazılması olurdu. $n$ köşeli ve ayrıtsız çizgeye [boş çizge]{.idx} denir.

Bazı kitaplar yolu ayrıtlarıyla sayar ve $n$ ayrıtlı, $n + 1$ köşeli yol için $P_n$ yazar. Bu ciltte alt indis her zaman köşe sayısıdır. Bir yolun uzunluğu, yani ayrıt sayısı, Bölüm 10'da gelir.

## İki parçalı çizgeler

::: definition def:bipartite-graph (İki parçalı çizge)
$G = (V, E)$ çizgesinde $V$, iki ayrık $X$ ve $Y$ kümesinin birleşimiyse ve her ayrıtın bir ucu $X$'te, bir ucu $Y$'de ise $G$ çizgesine **iki parçalı çizge** (bipartite graph) denir. $(X, Y)$ ikilisi $G$'nin bir [iki parçalı bölüntü]{.idx}südür, $X$ ve $Y$ de onun [taraf]{.idx}larıdır.
:::

::: lean def:bipartite-graph
:::

İki parçalı bir çizgenin hiçbir ayrıtının iki ucu aynı tarafta değildir. @sec:graphs-as-models kısmındaki işçiler ve işler çizgesi iki parçalıdır: işçiler bir tarafta, işler öbür taraftadır. $P_n$ yol çizgesi iki parçalıdır: alt indisi tek sayı olan köşeleri $X$'e, çift sayı olanları $Y$'ye koyun. $C_n$ döngü çizgesi $n$ çiftse iki parçalıdır, $n$ tekse değildir. Bölüm 10 genel kuralı ispatlar: bir çizge ancak ve ancak uzunluğu tek sayı olan döngüsü yoksa iki parçalıdır.

::: definition def:graph-complete-bipartite (Tam iki parçalı çizge)
$p, q \ge 1$ olsun. $p$ köşeli $X$ ve $q$ köşeli $Y$ olmak üzere iki ayrık tarafı olan ve $x \in X$, $y \in Y$ olan $pq$ tane $xy$ ikilisinin hepsini ayrıt olarak içeren $K_{p,q}$ çizgesine **tam iki parçalı çizge** (complete bipartite graph) denir.
:::

::: lean def:graph-complete-bipartite
:::

$X$'in köşelerinin derecesi $q$, $Y$'nin köşelerinin derecesi $p$'dir. $K_{1,q}$ çizgesi bir [yıldız]{.idx}dır. $K_{3,3}$ çizgesi eski bir bulmacanın çizgesidir: üç evi üç kuyuya, her evi her kuyuya, hiçbir iki yol kesişmeden bağlayın. Bölüm 13, bunun düzlemde yapılamayacağını ispatlar.

::: proposition prop:graph-bipartite-sides (İki taraftaki dereceler)
$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{x \in X} \deg(x) = \sum_{y \in Y} \deg(y) = \lvert E \rvert . $$
Özel olarak, $G$ çizgesi $k \ge 1$ için $k$-düzenliyse $\lvert X \rvert = \lvert Y \rvert$ olur.
:::

::: proof
Her ayrıtın tek bir ucu $X$'tedir. Bu yüzden $x \in X$ ve $x \in e$ olan $(x, e)$ ikilileri ayrıtlarla birebir eşlenir ve sayıları $\lvert E \rvert$'dir. Köşelere göre sayıldığında bu sayı, $X$'teki derecelerin toplamıdır. Aynısı $Y$ için de geçerlidir. $G$ çizgesi $k$-düzenliyse iki toplam $k \lvert X \rvert$ ve $k \lvert Y \rvert$ olur ve $k \ge 1$ olduğundan $k$'ye bölebiliriz.
:::

::: lean prop:graph-bipartite-sides
:::

## Hiperküpler ve Petersen çizgesi

::: definition def:graph-hypercube (Hiperküp)
$d \ge 1$ olsun. Köşeleri uzunluğu $d$ olan $2^d$ ikili kelime olan ve iki kelimenin tek bir yerde farklı olduklarında komşu olduğu $Q_d$ çizgesine **hiperküp** (hypercube) denir.
:::

::: lean def:graph-hypercube
:::

@fig:graph-gallery içindeki $Q_3$ küpünün köşelerinde $000, 001, \dots, 111$ kelimeleri bulunur. Kelimenin her yeri uzaydaki bir yöne karşılık gelir. Her kelimenin tam olarak $d$ komşusu vardır: değiştirebileceğimiz her yer için bir tane. Bu yüzden $Q_d$ çizgesi $d$-düzenlidir ve @thm:handshake gereğince $d \, 2^d / 2 = d \, 2^{d-1}$ ayrıtı vardır. Hiperküp iki parçalıdır: $X$, çift sayıda 1 içeren kelimeler, $Y$ de tek sayıda 1 içeren kelimeler olsun. Bir yerin değişmesi 1'lerin sayısını bir değiştirir, bu yüzden her ayrıt $X$ ile $Y$'yi bağlar. Bir ağdaki bilgisayarlar bazen $Q_d$ çizgesinin köşeleri gibi bağlanır. Böylece her birinin yalnızca $d$ bağlantısı olur ve her ileti en çok $d$ adım gerektirir.

::: definition def:graph-petersen (Petersen çizgesi)
Köşeleri $\{1, 2, 3, 4, 5\}$ kümesinin 2 elemanlı alt kümeleri olan ve iki köşenin ayrık olduklarında komşu olduğu çizgeye **Petersen çizgesi** (Petersen graph) denir.
:::

::: lean def:graph-petersen
:::

$\binom{5}{2} = 10$ köşe vardır. Bir $\{a, b\}$ alt kümesi, öbür üç elemanın 2 elemanlı $\binom{3}{2} = 3$ alt kümesiyle ayrıktır. Bu yüzden çizge 3-düzenlidir ve 15 ayrıtı vardır. @fig:graph-gallery içindeki çizim onu beş köşeli bir dış döngü, beş köşeli bir iç yıldız ve bunları birleştiren beş ayrıt olarak gösterir. Örneğin dış döngü $12, 34, 51, 23, 45$ olabilir ve her biri bir sonrakiyle ayrıktır. İç köşeler $35, 52, 24, 41, 13$'tür ve her biri, kendisiyle ayrık olan dış köşeye bağlıdır. Petersen çizgesinde üçgen yoktur ve 4 uzunluğunda döngü de yoktur. Çizgeler hakkındaki birçok sanı ilk önce onda çürür ve Petersen çizgesi Bölüm 10 ile 13'te karşı örnek olarak görünür.

::: example ex:graph-k4-q3 (Ayrıtları üç yolla saymak)
$K_4$ çizgesinin $\binom{4}{2} = 6$ ayrıtı vardır. El sıkışma lemmasıyla da $4 \cdot 3 / 2 = 6$ bulunur. Bu aynı zamanda 4 köşeli ve 6 ayrıtlı dörtyüzlünün çizgesidir. $Q_3$ çizgesinin $3 \cdot 2^2 = 12$ ayrıtı vardır, bu bir küpün 12 ayrıtıdır. $K_{3,3}$ çizgesinin ise $3 \cdot 3 = 9$ ayrıtı vardır.
:::

::: check chk:graph-special
1. $K_{10}$, $C_{10}$, $P_{10}$ ve $K_{4,6}$ çizgelerinin kaçar ayrıtı vardır?
2. $K_3$ iki parçalı mıdır? $K_{1,5}$ iki parçalı mıdır? $Q_1$ iki parçalı mıdır?
3. Petersen çizgesinde $\{1, 2\}$ köşesinin komşuları hangi köşelerdir? $\{1, 2\}$ ile $\{1, 3\}$ köşelerinin ortak komşuları hangileridir?
:::
