---
title: Akışlara daha fazla indirgeme
source: content/D12-algorithms/09-network-flows/07-flw-applications.md
source_hash: "185bf1e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Akışlardan hiç söz etmeyen birçok problem, küçük bir kurgudan sonra bir akış problemine dönüşür. Kalıp her seferinde aynıdır. Bir ağ kurun, tam değerli akışlarının ya da kesimlerinin problemin nesneleri olduğunu ispatlayın ve @thm:flw-max-flow-min-cut ile @thm:flw-integrality teoremlerini uygulayın. Bu kısım dört örnek verir. Alıştırmalar bunlara köşelerdeki kapasiteleri, birden çok kaynak ve kuyuyu ve yaylardaki alt sınırları ekler.

## Ayrık yollar ve Menger teoremi

Yönlü bir çizgede $s$'den $t$'ye, hiçbir yayı ortak olmayan kaç yol vardır? Ve hiç yol kalmaması için kaç yayın bozulması gerekir? K. Menger 1927'de bu iki sayının eşit olduğunu, teoremin köşeler için olan biçiminde ispatladı [@menger1927]. D3, Bölüm 1 teoremi ayrıt sayısı üzerinden tümevarımla ispatlar. Burada teorem, birim kapasiteli akışlardan çıkar.

::: theorem thm:flw-menger-arcs (Yaylar için Menger teoremi) {lean="none: the proof needs integral flows and their decomposition into paths, which this library has not stated yet"}
$s$ ve $t$, yönlü bir $G$ çizgesinin iki farklı köşesi olsun. $s$'den $t$'ye giden ve ikişer ikişer hiçbir yayı ortak olmayan yolların en büyük sayısı, kaldırıldıklarında $s$'den $t$'ye hiç yol bırakmayan yayların en küçük sayısına eşittir.
:::

::: proof
$k$, bu tür yolların en büyük sayısı olsun ve $F$, $s$'den $t$'ye giden her yolun bir yayını içeren bir yay kümesi olsun. $k$ yolun her biri $F$'nin bir yayını içerir ve bu yaylar birbirinden farklıdır. Bu yüzden $|F| \ge k$ olur.

Her yaya 1 kapasitesini verin ve @thm:flw-integrality gereğince $f$ tam değerli bir en büyük akış olsun. Her yay 0 ya da 1 taşır. $f$'den $|f|$ tane yol çıkaracağız. Akışı 1 olan yaylar bir döngü içeriyorsa döngü üzerindeki akışı 0 yapın. Döngünün her köşesi giren akıştan 1, çıkan akıştan 1 kaybeder, bu yüzden bu yine aynı değerli bir akıştır ve akışlı yaylarının sayısı daha azdır. Akışı 1 olan yaylar döngü içermeyene kadar bunu yineleyin. $|f| > 0$ ise aldığından fazlasını gönderen $s$'den başlayın ve akışı 1 olan yayları izleyin. Yürüyüşün girdiği her $v \ne s, t$ köşesinden çıkan akış, ona giren akışa eşittir, bu yüzden yürüyüş bu köşeden çıkabilir. Döngü olmadığı için yürüyüş hiçbir köşeye ikinci kez uğramaz, dolayısıyla $t$'de biter. Bu bir $P$ yolu verir. $P$ üzerindeki akışı 0 yapmak, değeri $|f| - 1$ olan ve yine döngü içermeyen bir akış verir. Bunu yineleyin. Bulunan $|f|$ yolun hiçbir yayı ortak değildir, çünkü her yay bir birim taşır. Bu yüzden $k \ge |f|$ olur.

@thm:flw-max-flow-min-cut gereğince $c(S, T) = |f|$ olan bir $(S, T)$ kesimi vardır. Bu kesimin ileri yayları $|f|$ yaydan oluşan bir $F$ kümesidir ve $s$'den $t$'ye giden her yol $S$'den bu yaylardan biriyle çıkar. Bu yüzden böyle bir kümenin en küçük büyüklüğü en çok $|f| \le k$ olur. İlk kısımla birlikte iki sayı da $k$'ye eşittir.
:::

İspat $O(nm)$ adımlık bir algoritmadır, çünkü $|f| \le n - 1$ ve her artırma değeri 1 yükseltir. Her akış aynı yolla yollara ve döngülere ayrılır (@exr:flw-decomposition). Menger teoreminin köşeler için olan biçimi, her köşeyi ikiye bölen bir kurgudan çıkar (@exr:flw-vertex-capacities).

## Talepli dolaşımlar

Bazı problemlerde, her birinin sabit bir arzı ya da talebi olan çok sayıda kaynak ve çok sayıda kuyu vardır.

::: definition def:flw-circulation (Talepli dolaşım)
$G = (V, E)$, $c$ kapasiteleri verilmiş yönlü bir çizge olsun ve her $v$ köşesine bir gerçek sayı olan bir $d(v)$ talebi verin. Köşe ikilileri üzerinde tanımlı, bütün ikililer için $0 \le f(u, v) \le c(u, v)$ olan ve şu koşulu sağlayan bir $f$ fonksiyonuna **talepli dolaşım** (circulation with demands) denir:
$$f(V, v) - f(v, V) = d(v) \quad \text{şu değerlerin her biri için: } v \in V.$$
:::

::: lean def:flw-circulation
:::

$d(v) > 0$ olan bir köşe $d(v)$ birim tüketir, $d(v) < 0$ olan bir köşe $-d(v)$ birim sağlar. Koşulu bütün $v$ köşeleri üzerinden toplamak, @sec:flw-networks kısmındaki gibi $0 = \sum_v d(v)$ verir. Bu yüzden toplam arz, $D = \sum_{d(v) > 0} d(v)$ toplam talebine eşit olmalıdır ve bundan sonra bunu varsayıyoruz. Burada çizgenin kaynağı ya da kuyusu yoktur. Bunları ekleyin.

::: proposition prop:flw-circulation (Bir akışla dolaşımlar) {lean="none: this library has only one direction, not the existence of a circulation from the condition on the cuts"}
$\sum_v d(v) = 0$ olsun. $G$'ye bir $s^*$ kaynağı ve $d(v) < 0$ olan her $v$ için kapasitesi $-d(v)$ olan bir $(s^*, v)$ yayı ekleyin. Ayrıca bir $t^*$ kuyusu ve $d(v) > 0$ olan her $v$ için kapasitesi $d(v)$ olan bir $(v, t^*)$ yayı ekleyin. O zaman ancak ve ancak $s^*$'dan $t^*$'a en büyük akışın değeri $D$ ise talepli bir dolaşım vardır. Bu da ancak ve ancak şu koşul sağlanırsa olur:
$$\sum_{v \in A} d(v) \le c(V \setminus A, A) \quad \text{şu kümelerin her biri için: } A \subseteq V.$$
Bütün kapasiteler ve talepler tam sayıysa ve bir dolaşım varsa, tam değerli bir dolaşım da vardır.
:::

::: proof
Bir $f$ dolaşımı, değeri $D$ olan bir akış verir: her $(s^*, v)$ yayına $-d(v)$, her $(v, t^*)$ yayına $d(v)$ koyun. O zaman her köşeye giren akış, ondan çıkan akışa eşit olur. Tersine, değeri $D$ olan bir akış $s^*$ ve $t^*$ köşelerindeki bütün yayları doldurur, çünkü bu yayların kapasitelerinin toplamı iki tarafta da $D$'dir. Bu akışın $G$'ye kısıtlaması bir dolaşımdır.

Yeni ağın $S = \{s^*\} \cup (V \setminus A)$ olan kesiminin kapasitesi şudur:
$$\sum_{v \in A,\, d(v) < 0} \bigl( -d(v) \bigr) + \sum_{v \notin A,\, d(v) > 0} d(v) + c(V \setminus A, A).$$
Bu kapasite ancak ve ancak $c(V \setminus A, A) \ge \sum_{v \in A} d(v)$ ise en az $D$'dir. Yeni ağın her kesimi, bir $A$ için bu biçimdedir. $T = \{t^*\}$ olan kesimin kapasitesi $D$'dir, bu yüzden en büyük akış en çok $D$'dir. @thm:flw-max-flow-min-cut gereğince en büyük akış ancak ve ancak bütün kesimlerin kapasitesi en az $D$ ise $D$'ye eşittir. Son iddia @thm:flw-integrality teoremidir.
:::

Koşul, her $A$ kümesinin talebinin en çok $A$'ya akabilecek miktar kadar olduğunu söyler. $A = V$ ve $A = \emptyset$ için koşul $0 \le 0$ olur. Yayların akışı üzerindeki alt sınırlar da taleplere indirgenir (@exr:flw-lower-bounds).

## Proje seçimi

Bir firma, kârları $10, 7, 1, 3$ olan dört proje, $P_1, \dots, P_4$ yürütebilir. Projeler, maliyetleri $4, 8, 5$ olan $T_1, T_2, T_3$ araçlarına ihtiyaç duyar ve bir araç, ona ihtiyaç duyan bütün projelere hizmet eder. Firma hangi projeleri yürütmelidir? Bir $A$ proje kümesini seçmek, $A$'daki bir projenin ihtiyaç duyduğu her aracı satın almayı zorunlu kılar. Net kâr, $A$'nın kârı eksi bu araçların maliyetidir.

Kaynağı $s$, her proje ve her araç için birer köşesi ve kuyusu $t$ olan bir ağ kurun. Ağın, kapasitesi $p_i$ kârı olan bir $(s, P_i)$ yayı, kapasitesi $c_j$ maliyeti olan bir $(T_j, t)$ yayı ve $P_i$ projesi $T_j$ aracına ihtiyaç duyduğunda kapasitesi $\infty$ olan bir $(P_i, T_j)$ yayı vardır. Uygulamada $\infty$, $\sum_i p_i$'den büyük herhangi bir sayıdır.

::: proposition prop:flw-project-selection (Bir en küçük kesimle proje seçimi) {lean="none: the statement uses the network of a project selection problem, which this library has not stated yet"}
$P = \sum_i p_i$ olsun. Bir proje kümesinin net kârının en büyük değeri, bir en küçük $(S, T)$ kesimi için $P - c(S, T)$'ye eşittir ve $S$ içindeki projeler en iyi bir küme oluşturur.
:::

::: proof
$A$ bir proje kümesi ve $R(A)$ bu projelerin ihtiyaç duyduğu araçların kümesi olsun. $S = \{s\} \cup A \cup R(A)$ olan kesimin kapasitesi $\infty$ olan bir ileri yayı yoktur, çünkü $A$'nın ihtiyaç duyduğu her araç $S$ içindedir. Bu kesimin kapasitesi şudur:
$$\sum_{P_i \notin A} p_i + \sum_{T_j \in R(A)} c_j = P - \Bigl( \sum_{P_i \in A} p_i - \sum_{T_j \in R(A)} c_j \Bigr),$$
yani $P$ eksi $A$'nın net kârı. Tersine, kapasitesi sonlu olan bir kesimin $S$'den $T$'ye giden bir $(P_i, T_j)$ yayı yoktur. Bu yüzden $S$ içindeki projelerin $A$ kümesi için $R(A) \subseteq S$ olur ve kapasite en az $P$ eksi $A$'nın net kârıdır. Dolayısıyla bir kesimin en küçük kapasitesi, $P$ eksi en büyük net kârdır.
:::

@fig:flw-project-selection içindeki resim bu örneği gösteriyor. En küçük kesimin kapasitesi $1 + 3 + 4 + 8 = 16$'dır ve $P = 21$'dir. En iyi plan $P_1$ ile $P_2$'yi yürütür, $T_1$ ile $T_2$'yi satın alır ve $17 - 12 = 5$ kazanır. J.-C. Picard bu problemin genel biçimini, yani yönlü bir çizgede ağırlığı en büyük olan kapalı bir kümeyi bulmayı, bir en küçük kesimle çözdü [@picard1976].

::: figure fig:flw-project-selection {fig=d12-flw-project-selection width=0.95}
Kârları $10, 7, 1, 3$ olan projeler ve maliyetleri $4, 8, 5$ olan araçlar, bir ağ olarak. Bir projeden ihtiyaç duyduğu araçlara giden gri yayların kapasitesi sonsuzdur. Gölgeli tarafıyla gösterilen en küçük kesim, vurgu renginde gösterilen ve toplam kapasitesi 16 olan dört yayı keser. En iyi plan $P_1$ ile $P_2$'yi yürütür ve $21 - 16 = 5$ kazanır.
:::

## Bir takımın elenmesi

Bir ligde her maç, iki takımdan birine bir galibiyet verir. $i$ takımının şimdiye kadar $w_i$ galibiyeti vardır ve $j$ takımına karşı $g_{ij}$ maçı kalmıştır. $k$ takımı ligi, öteki her takım kadar ya da ondan daha çok galibiyetle bitirebilir mi? $W = w_k + \sum_j g_{kj}$ olsun; bu, $k$ bütün maçlarını kazanırsa ulaşacağı galibiyet sayısıdır. Bir $i$ için $w_i > W$ ise $k$ elenmiştir. Öteki durumda kaynağı $s$, $k$ dışındaki takımların her $\{i, j\}$ ikilisi için birer köşesi, her $i \ne k$ takımı için birer köşesi ve kuyusu $t$ olan bir ağ kurun. Ağın yayları şunlardır:

- kapasitesi $g_{ij}$, yani $i$ ile $j$ arasında kalan maç sayısı olan $(s, \{i, j\})$;
- böyle her maçın galibi için, kapasitesi $\infty$ olan $(\{i, j\}, i)$ ve $(\{i, j\}, j)$;
- kapasitesi $W - w_i$, yani $i$ takımının daha ekleyebileceği galibiyet sayısı olan $(i, t)$.

$s$'deki bütün yayları dolduran tam değerli bir akış, kalan her maça bir galip atar ve her $i$ takımını en çok $W$ galibiyette tutar. Tersine, maçların böyle sonuçları böyle bir akış verir. Bu yüzden $k$ takımı ancak ve ancak en büyük akışın değeri $\sum_{\{i, j\}} g_{ij}$ ise ligi birinci sırada ya da birinciliği paylaşarak bitirebilir. B. L. Schwartz bu yöntemi 1966'da verdi [@schwartz1966]. Bir en küçük kesim, bir takımın neden elendiğini de açıklar. Kesimin $S$ tarafı, kendi aralarındaki maçlar onlara ortalamada $W$'den çok galibiyet veren bir $R$ takım kümesini gösterir (@exr:flw-elimination).

::: check chk:flw-applications
1. Yönlü bir çizgenin yayları $sa$, $sb$, $ab$, $at$, $bt$'dir. $s$'den $t$'ye giden yay ayrık yolların en büyük sayısını ve bütün yolları kesen, aynı büyüklükte bir yay kümesini bulun.
2. @prop:flw-circulation içindeki ağda, değeri $D$ olan bir akış neden $s^*$'daki her yayı doldurur?
3. @fig:flw-project-selection içindeki örnekte, dört projenin hepsini yürüten planın net kârını verin.
:::
