---
title: Derinlik öncelikli arama ve köprüler
source: content/D1-discrete-mathematics/10-connectivity/04-depth-first-search.md
source_hash: "85b2c14e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir labirentte elinde bir yumak ip olan kişi, önceki kısımdaki dalgadan başka bir strateji kullanır. Kullanmadığı bir koridor bulduğu sürece ilerler. Sıkıştığında ipi izleyerek yeni bir koridoru olan son yere döner. Buna **derinlik öncelikli arama** (depth-first search) denir. Genişlik öncelikli arama ile aynı köşeleri bulur. Ama ağacı, öbür ağacın sahip olmadığı bir özelliğe sahiptir ve bu özellik bir çizgenin zayıf ayrıtlarını bulmayı sağlar.

## Arama

Derinlik öncelikli arama, kendini çağıran bir fonksiyon olarak en kısa biçimde yazılır.

::: algorithm alg:dfs (s köşesinden derinlik öncelikli arama)
1. $\mathrm{visit}(s)$ çağrısını yapın. Burada $\mathrm{visit}(u)$ şunu yapar:
2. $\quad$ $u$'yu görülmüş olarak işaretleyin
3. $\quad$ $u$'nun görülmemiş her komşusu $v$ için:
4. $\quad\quad$ $\mathrm{parent}(v) = u$ yapın ve $\mathrm{visit}(v)$ çağrısını yapın
:::

::: lean alg:dfs
:::

```go file=examples/D1/dfs/dfs.go region=dfs
var visit func(u int)
visit = func(u int) {
    seen[u] = true
    order = append(order, u)
    for _, v := range g.Neighbors(u) {
        if !seen[v] {
            parent[v] = u // the edge uv goes into the tree
            visit(v)      // go deeper before the next neighbour of u
        }
    }
}
visit(s)
```

$\mathrm{visit}(v)$ çağrısı, daha önce görülmemiş köşeler üzerinden ulaşabildiği her köşe görülene kadar bitmez. Sonra $u$ köşesindeki döngü bir sonraki komşuyla devam eder. Arama her köşeyi bir kez işaretler ve her komşuluk listesini bir kez okur. Bu yüzden çalışma süresi, genişlik öncelikli aramada olduğu gibi $n + m$ ile orantılıdır. Arama tam olarak $s$ köşesinden erişilebilen köşeleri bulur, dolayısıyla bileşenleri de bulur.

$v\,\mathrm{parent}(v)$ ağaç ayrıtları [derinlik öncelikli ağaç]{.idx}ı oluşturur. Bu ağacı, @fig:dfs-tree içindeki gibi $s$ üstte ve her köşe ebeveyninin altında olacak şekilde çizeriz. $a$ köşesi, $v$ köşesinden $s$ köşesine ebeveynler boyunca çıkan yolun üzerindeyse $a$, $v$'nin bir [ata]{.idx}sıdır. $\mathrm{visit}(a)$ çağrısının işaretlediği köşeler, $a$ ve onun altındaki köşelerdir. Bunlar $a$'nın [torun]{.idx}larıdır.

::: figure fig:dfs-tree {fig=d1-dfs-tree width=0.5}
$s$ köşesinden derinlik öncelikli arama. Her köşenin komşuları artan sırayla alınmıştır. Sayılar, aramanın köşeleri işaretleme sırasını verir. Ağaç ayrıtları renklidir. Kesikli çizgili her ayrıt, bir köşeyi bir atasına bağlar.
:::

::: proposition prop:conn-dfs-ancestor (Çapraz ayrıt yoktur)
$T$, bağlantılı bir $G$ çizgesinde yapılan bir derinlik öncelikli aramanın ağacı olsun. $G$ çizgesinin her $uv$ ayrıtı için $u$ ve $v$ köşelerinden biri ötekinin atasıdır.
:::

::: proof
Aramanın $u$ köşesini $v$ köşesinden önce işaretlediğini varsayalım. $\mathrm{visit}(u)$ başladığında $v$ görülmemiştir. $\mathrm{visit}(u)$ çağrısı bitmeden önce komşusu $v$'ye bakar. O anda ya $v$ zaten görülmüştür ve bu durumda $\mathrm{visit}(u)$ sırasında işaretlenmiştir, ya da görülmemiştir ve bu durumda $\mathrm{visit}(u)$, $\mathrm{visit}(v)$ çağrısını yapar. Her iki durumda da $v$, $\mathrm{visit}(u)$ sırasında işaretlenir. Yani $v$, $u$'nun torunudur.
:::

::: lean prop:conn-dfs-ancestor
:::

Genişlik öncelikli aramada ters özellik geçerlidir: ağaçta olmayan ayrıtları aynı katmandaki ya da komşu iki katmandaki köşeleri birleştirir. Bir köşeyi, iki ya da daha fazla katman yukarıdaki atasına asla bağlamaz.

## Köprüler

Bazı ayrıtlar bir çizgeyi öbürlerinden daha çok bir arada tutar. @fig:components içinde, ortadaki yolun herhangi bir ayrıtını çıkarmak bileşeni ikiye böler. Soldaki döngünün bir ayrıtını çıkarmak ise bölmez.

::: definition def:bridge (Köprü)
$G - e$ çizgesinin bileşen sayısı $G$ çizgesininkinden fazlaysa, $G$ çizgesinin $e$ ayrıtına **köprü** (bridge) denir.
:::

::: lean def:bridge
:::

@prop:conn-edges-components önermesinin ispatı gereğince, bir ayrıtı çıkarmak bileşen sayısını en çok 1 artırır. Yani bir $uv$ köprüsü bir bileşeni tam olarak iki parçaya böler: biri $u$ köşesini, öbürü $v$ köşesini içerir.

::: proposition prop:conn-bridge-cycle (Köprüler ve döngüler)
Bir $e = uv$ ayrıtı ancak ve ancak $G$ çizgesinin hiçbir döngüsü $e$ ayrıtını içermiyorsa köprüdür.
:::

::: proof
Bir döngünün $e$ ayrıtını içerdiğini varsayalım. Döngünün geri kalanı, $G - e$ çizgesinde $u$ köşesinden $v$ köşesine giden bir yoldur. $G$ çizgesinde $e$ ayrıtını kullanan her yürüyüş, onun yerine bu yoldan gidebilir. Bu yüzden $G - e$ çizgesinin erişilebilirlik bağıntısı $G$ çizgesininkiyle aynıdır ve $e$ bir köprü değildir.

$e$ ayrıtının bir köprü olmadığını varsayalım. O zaman $u$ ve $v$ köşeleri $G - e$ çizgesinin aynı bileşenindedir, çünkü $G$ çizgesinde aynı bileşendedirler ve $G$ çizgesinin bileşenleri bütün kalır. Yani $G - e$ çizgesinde $v$ köşesinden $u$ köşesine giden bir $(v, \dots, u)$ yolu vardır. Bu yol $uv$ ayrıtıyla birlikte bir döngüdür: köşeleri birbirinden farklıdır ve uzunluğu en az 3'tür, çünkü yol $e$ ayrıtını kullanmaz ve bu yüzden uzunluğu en az 2'dir.
:::

::: lean prop:conn-bridge-cycle
:::

Bütün dereceleri çift sayı olan bir çizgede köprü yoktur: @exr:conn-bridge-even alıştırmasında bunu iki parçadaki tek sayı olan dereceleri sayarak gösterirsiniz. Köprüsü olmayan bir yol ağı, herhangi bir yolun kapatılmasına dayanır.

## Köprüleri tek bir aramada bulmak

Bütün köprüleri bulmak için her ayrıtı $G - e$ çizgesinde bir aramayla sınayabilirsiniz. Bu, $m(n + m)$ ile orantılı bir sürede gerçekleşir. Oysa Tarjan'ın bir fikriyle [@tarjan1972] tek bir derinlik öncelikli arama yeter. @prop:conn-dfs-ancestor gereğince, ağaçta olmayan her ayrıt bir köşeden yukarıya, bir atasına gider ve ikisi arasındaki ağaç yoluyla birlikte bir döngü kapatır. $v$ köşesinin altından $v$ köşesinin üstüne giden böyle bir [geri ayrıt]{.idx}, $v$ köşesinden ebeveynine giden ağaç ayrıtını bir döngünün üzerine koyar. Tersine, $v$ köşesinin torunlarından $v$ köşesinin üstündeki bir köşeye çıkan hiçbir geri ayrıt olmadığını varsayalım. O zaman $v$ köşesinin torunlarından çizgenin geri kalanına giden tek ayrıt, $v$ köşesinin ebeveynine giden ağaç ayrıtıdır ve bu ayrıt bir köprüdür.

Bu yüzden arama, köşeleri işaretleme sırasına göre numaralandırır. Her $v$ için $\mathrm{low}(v)$ değerini hesaplar. Bu değer, $v$ köşesinin torunlarının tek bir geri ayrıtla ulaştığı en küçük numaradır. $v$ köşesinin kendi numarası daha küçükse $\mathrm{low}(v)$ bu numaradır. $u$ köşesinden $v$ köşesine inen ağaç ayrıtı ancak ve ancak $\mathrm{low}(v)$ değeri $u$ köşesinin numarasından büyükse köprüdür. `examples/D1/dfs` içindeki `Bridges` fonksiyonu, $\mathrm{low}(v)$ değerini $\mathrm{visit}(v)$ çağrısının sonunda, $v$ köşesinin çocuklarının değerlerinden ve $v$ köşesindeki geri ayrıtlardan hesaplar. @fig:dfs-tree içinde, 3 numaralı köşeden 4 numaralı köşeye ve 2 numaralı köşeden 8 numaralı köşeye inen ağaç ayrıtları köprülerdir.

::: pitfall pit:conn-dfs-deep (Çok fazla iç içe çağrı)
Özyinelemeli arama, $\mathrm{visit}$ içinde $\mathrm{visit}$ çağırır. Ağaçta kökten başlayan en uzun yolun her köşesi için bir kez çağırır. Bir milyon köşeli bir yolda bu, bir milyon çağrı demektir. Go yığıtını gerektiğinde büyütür ama birçok dil bir hatayla durur. Kendi yığıtını tutan bir arama bu sorunu önler.
:::

::: check chk:conn-dfs
1. $C_5$ çizgesinde bir köşeden başlayarak derinlik öncelikli arama yapın. Hangi ayrıt ağaçta değildir ve hangi köşeleri birleştirir?
2. $P_n$ çizgesinin hangi ayrıtları köprüdür? $C_n$ çizgesinin hangi ayrıtları köprüdür?
3. $n$ köşeli, $m$ ayrıtlı ve $c$ bileşenli bir çizgede, bütün bileşenlerin derinlik öncelikli ağaçlarının toplam kaç ayrıtı vardır?
:::
