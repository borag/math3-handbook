---
title: Ağaçlar ve ormanlar
source: content/D1-discrete-mathematics/11-trees/01-trees-forests.md
source_hash: "16b8f6f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ağaç, bir arada duran ve bir arada durmak için gerekenden fazlasını taşımayan bir çizgedir. Bu kısımda tanımı veriyor, ağaçların ve ormanların ayrıtlarını sayıyor ve bir ağacın altı betimlemesinin birbirine denk olduğunu ispatlıyoruz.

## Tanımlar

::: definition def:tree (Ağaç)
Döngüsü olmayan bağlantılı bir çizgeye **ağaç** (tree) denir.
:::

::: lean def:tree
:::

::: definition def:forest (Orman)
Döngüsü olmayan bir çizgeye **orman** (forest) denir. Döngüsü olmayan bir çizgeye [döngüsüz]{.idx} çizge de denir.
:::

::: lean def:forest
:::

Bir ormanın her bileşeni döngüsü olmayan bağlantılı bir çizgedir, yani bir ağaçtır. Bir orman, ortak köşesi olmayan ağaçların birleşimidir. $P_n$ yolu ve $K_{1,n-1}$ yıldızı ağaçtır. $C_n$ döngüsü ağaç değildir, $n \ge 3$ için $K_n$ de değildir. Tek köşeli çizge bir ağaçtır. Köşesi olmayan çizge ise ağaç değildir, çünkü hiç bileşeni yoktur ve ona bağlantılı demeyiz.

## Ayrıtları saymak

@prop:conn-edges-components gereğince $n$ köşeli, $m$ ayrıtlı ve $c$ bileşenli bir çizge için $c \ge n - m$ olur, yani $m \ge n - c$. Bu sınıra ulaşan çizgeler tam olarak ormanlardır.

::: proposition prop:tree-forest-edges (Bir ormanın ayrıtları)
$G$, $n$ köşeli, $m$ ayrıtlı ve $c$ bileşenli bir çizge olsun. $G$ bir orman ise $m = n - c$ olur. $G$ bir döngü içeriyorsa $m > n - c$ olur.
:::

::: proof
Bölüm 10'dan iki olgu kullanıyoruz. Bir ayrıt, ancak ve ancak köprü ise hiçbir döngü üzerinde değildir (@prop:conn-bridge-cycle). @prop:conn-edges-components önermesinin ispatı, yeni bir ayrıtın bileşen sayısını en çok 1 azalttığını gösterir. Bu yüzden bir köprüyü çıkarmak bileşen sayısını tam olarak 1 artırır.

$G$ bir orman olsun. $m$ üzerinden tümevarım kullanırız. $m = 0$ için her köşe bir bileşendir ve $c = n$ olur. $m \ge 1$ için bir $e$ ayrıtı alalım. Bu ayrıt hiçbir döngü üzerinde değildir, yani bir köprüdür. $G - e$, $m - 1$ ayrıtlı ve $c + 1$ bileşenli bir ormandır. Tümevarım gereğince $m - 1 = n - (c + 1)$ olur, dolayısıyla $m = n - c$.

$G$ bir döngü içersin ve $e$ bu döngünün bir ayrıtı olsun. O zaman $e$ köprü değildir, bu yüzden $G - e$ çizgesinin $n$ köşesi, $m - 1$ ayrıtı ve $c$ bileşeni vardır. @prop:conn-edges-components gereğince $c \ge n - (m - 1)$ olur, yani $m \ge n - c + 1$.
:::

::: lean prop:tree-forest-edges
:::

Ağaç, bağlantılı bir ormandır. Bu yüzden $n$ köşeli bir ağacın tam olarak $n - 1$ ayrıtı vardır. 20 köşe üzerinde 3 ağaçtan oluşan bir ormanın, ağaçların biçimi ne olursa olsun, 17 ayrıtı vardır.

## Bir ağacın altı betimlemesi

::: theorem thm:tree-characterizations (Bir ağacın betimlemeleri)
$G$, $n \ge 1$ köşeli ve $m$ ayrıtlı bir çizge olsun. Aşağıdaki önermeler denktir.

1. $G$ bağlantılıdır ve döngüsü yoktur.
2. Her $u$ ve $v$ köşe çifti için $G$ çizgesinde $u$'dan $v$'ye giden tek bir yol vardır.
3. $G$ bağlantılıdır ve $m = n - 1$.
4. $G$'nin döngüsü yoktur ve $m = n - 1$.
5. $G$ bağlantılıdır ve $G$'nin her ayrıtı bir köprüdür.
6. $G$'nin döngüsü yoktur ve komşu olmayan her $u$ ve $v$ köşe çifti için $G + uv$ bir döngü içerir.
:::

::: proof
1, 3 ve 4 denktir. 1 doğruysa $G$, $c = 1$ olan bir ormandır, bu yüzden @prop:tree-forest-edges gereğince $m = n - 1$ olur ve 3 ile 4 doğrudur. 3 doğruysa $c = 1$ ve $m = n - c$ olur, bu yüzden @prop:tree-forest-edges gereğince $G$'nin döngüsü yoktur. 4 doğruysa $G$ bir ormandır, dolayısıyla $m = n - c$ olur ve $m = n - 1$ eşitliği $c = 1$ verir.

1 ile 5 denktir, çünkü bir ayrıt ancak ve ancak hiçbir döngü üzerinde değilse köprüdür (@prop:conn-bridge-cycle).

2, 5'i gerektirir. 2 gereğince çizge bağlantılıdır. $uv$ bir ayrıt olsun. $(u, v)$ yolu, $u$'dan $v$'ye giden tek yoldur. Bu yüzden $G - uv$ çizgesinde $u$'dan $v$'ye yol yoktur ve $uv$ bir köprüdür.

5, 2'yi gerektirir. 5 gereğince çizge bağlantılıdır, bu yüzden $u$'dan $v$'ye bir yol vardır. $P$ ve $Q$, $u$'dan $v$'ye giden iki farklı yol olsun. İkisini de $u$'dan başlayarak izleyelim. $Q$'nun her köşesinde $Q$'dan yalnızca bir ayrıt devam eder. Bu yüzden $P$'nin bütün ayrıtları $Q$'nun ayrıtları olsaydı, $P$ adım adım $Q$'yu izlerdi ve $P = Q$ olurdu. Öyleyse $P$'nin, $Q$ üzerinde olmayan bir $xy$ ayrıtı vardır ve $P$ üzerinde $x$, $y$'den önce gelir. $G - xy$ çizgesinde $x$'ten $y$'ye bir yürüyüş vardır: $P$ boyunca $x$'ten $u$'ya geri dönülür, $Q$ boyunca $v$'ye gidilir ve $P$ boyunca $v$'den $y$'ye geri dönülür. Dolayısıyla $xy$ köprü değildir. Bu, 5 ile çelişir.

1 ile 6 denktir. 1 doğru olsun ve $u$, $v$ komşu olmayan köşeler olsun. $u$'dan $v$'ye giden bir yol ile yeni $vu$ ayrıtı, $G + uv$ çizgesinin bir döngüsünü oluşturur. Tersine, 6 doğru olsun ve $u$ ile $v$ farklı bileşenlerde bulunsun. $G$'nin döngüsü olmadığı için $G + uv$ çizgesinin bir döngüsü yeni ayrıtı kullanmak zorundadır ve döngünün geri kalanı $G$ içinde $u$'dan $v$'ye giden bir yoldur. Bu, $u$ ve $v$ seçimiyle çelişir. Demek ki $G$ bağlantılıdır ve 1 doğrudur.
:::

::: lean thm:tree-characterizations
:::

Madde 5, ağacın minimal bir bağlantılı çizge olduğunu söyler: hiçbir ayrıt çıkarılamaz. Madde 6 ise ağacın maksimal bir döngüsüz çizge olduğunu söyler: hiçbir ayrıt eklenemez. Sayarken kullanılacak olan madde 3, bir ağaçta yürürken kullanılacak olan ise madde 2'dir.

::: example ex:tree-check (Ağaç olup olmadığını sınamak)
Bir çizgenin köşeleri $1, \dots, 7$ ve ayrıtları $12$, $23$, $24$, $45$, $56$, $57$'dir. Çizgenin $6 = 7 - 1$ ayrıtı vardır ve 1'den başlayan bir arama bütün köşelere ulaşır, bu yüzden madde 3 gereğince bir ağaçtır. $36$ ayrıtını ekleyelim. Madde 6 gereğince artık bir döngü vardır: ağacın $(3, 2, 4, 5, 6)$ yolu, $63$ ayrıtıyla kapanır.
:::

::: pitfall pit:tree-edge-count (Bir koşul değil, iki koşul)
$n$ köşeli ve $n - 1$ ayrıtlı bir çizge ağaç olmak zorunda değildir. Bir üçgenle tek bir köşenin ayrık birleşiminin 4 köşesi ve 3 ayrıtı vardır, ama çizge ne bağlantılıdır ne de döngüsüzdür. Madde 3 ve 4'ün her birinin ikinci koşula da ihtiyacı vardır.
:::

::: check chk:tree-forests
1. Bir ormanın 50 köşesi ve 42 ayrıtı vardır. Kaç ağacı vardır?
2. Köşeleri $1, \dots, 6$ ve ayrıtları $12$, $13$, $23$, $45$, $56$ olan çizge bir ağaç mıdır? @thm:tree-characterizations teoremindeki hangi maddeler sağlanmaz?
3. En az bir ayrıtı olan bir ağacın iki parçalı olduğunu gösterin.
:::
