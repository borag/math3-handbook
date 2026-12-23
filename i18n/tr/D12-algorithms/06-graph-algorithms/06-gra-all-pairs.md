---
title: Bütün çiftler
source: content/D12-algorithms/06-graph-algorithms/06-gra-all-pairs.md
source_hash: "fbf6b7e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün kasaba çiftleri arasındaki uzaklıkların bir tablosu ya da bir programın bütün ulaşılabilirlik bağıntıları, $n^2$ çiftin hepsi için $\delta(u, v)$ değerini ister. Bellman-Ford algoritmasını her köşeden çalıştırmak $O(n^2(n + m))$ adım sürer. Yoğun bir çizge için bu $O(n^4)$ eder. Bu kısım daha iyi iki yol verir.

## Floyd-Warshall algoritması

Köşeleri $1, \dots, n$ diye numaralayın. Bir yolun iç köşeleri, iki uç dışındaki köşeleridir. $D^{(k)}(i, j)$, iç köşelerinin hepsi $\{1, \dots, k\}$ içinde olan, $i$'den $j$'ye giden yolların en küçük ağırlığı olsun. $k = 0$ için iç köşe yoktur. Bu yüzden $D^{(0)}(i, j)$, $i = j$ ise $0$, bir yay varsa $w(i, j)$, diğer durumlarda $\infty$ olur. İç köşeleri $\{1, \dots, k\}$ içinde olan en iyi bir yol ya $k$'den geçmez ya da $k$'den bir kez geçer ve orada iç köşeleri $\{1, \dots, k - 1\}$ içinde olan iki yola ayrılır. Yani negatif döngü yoksa şu eşitlik geçerlidir:
$$
D^{(k)}(i, j) = \min\bigl(D^{(k-1)}(i, j), \; D^{(k-1)}(i, k) + D^{(k-1)}(k, j)\bigr),
$$
$k = n$ için bütün köşelere izin verilir ve $D^{(n)}(i, j) = \delta(i, j)$ olur. $D^{(1)}, \dots, D^{(n)}$ tablolarını, yerinde güncellediği tek bir tabloda hesaplayan algoritmaya **Floyd-Warshall algoritması** (Floyd-Warshall algorithm) denir.

::: algorithm alg:gra-floyd-warshall (Floyd-Warshall algoritması)
Girdi: $1, \dots, n$ köşeleri üzerinde ağırlıklı yönlü bir çizge.

1. $D(i, i) = 0$ yapın, her $(i, j)$ yayı için $D(i, j) = w(i, j)$ yapın, diğer çiftler için $D(i, j) = \infty$ yapın
2. $k = 1, \dots, n$ için:
3. $\quad$ her $i, j$ çifti için: $D(i, k) + D(k, j) < D(i, j)$ ise $D(i, j) = D(i, k) + D(k, j)$ yapın
4. bir $D(i, i) < 0$ varsa negatif döngü bildirin; yoksa $D$'yi döndürün
:::

```go file=examples/D12/graphs/shortest.go region=floyd-warshall
func (g *Digraph) FloydWarshall() ([][]int, bool) {
    n := g.N()
    d := make([][]int, n)
    for i := range n {
        d[i] = make([]int, n)
        for j := range n {
            d[i][j] = Inf
        }
        d[i][i] = 0
        for _, a := range g.Out[i] {
            d[i][a.To] = min(d[i][a.To], a.W)
        }
    }
    for k := range n { // now allow k as an inner vertex
        for i := range n {
            for j := range n {
                if d[i][k] < Inf && d[k][j] < Inf && d[i][k]+d[k][j] < d[i][j] {
                    d[i][j] = d[i][k] + d[k][j]
                }
            }
        }
    }
    for i := range n {
        if d[i][i] < 0 {
            return d, false
        }
    }
    return d, true
}
```

::: theorem thm:gra-floyd-warshall (Floyd-Warshall algoritması doğrudur) {lean="none: this library has not stated the Floyd-Warshall algorithm yet"}
@alg:gra-floyd-warshall $O(n^3)$ adım sürer. Çizgede negatif döngü yoksa bütün çiftler için $D(i, j) = \delta(i, j)$ döndürür. Çizgede negatif döngü varsa sonda bir $D(i, i) < 0$ olur ve algoritma bunu bildirir.
:::

::: proof
Sonlu her eleman, her zaman $i$'den $j$'ye giden bir yürüyüşün ağırlığıdır. Bu başlangıçta doğrudur ve satır 3, $i$'den $k$'ye giden bir yürüyüşle $k$'den $j$'ye giden bir yürüyüşü birleştirir. Elemanlar yalnızca azalır.

$k$ üzerinden tümevarımla gösteririz: $k$. turdan sonra, iç köşeleri $\{1, \dots, k\}$ içinde olan, $x$'ten $y$'ye giden her $Q$ yolu ya da döngüsü için $D(x, y) \le w(Q)$ olur. $k = 0$ için böyle bir $Q$ tek bir köşe ya da tek bir yaydır ve satır 1 onu kapsar. $k \ge 1$ olsun. $k$, $Q$'nun iç köşesi değilse iddia $k - 1$. turdan sonra zaten doğruydu ve elemanlar yalnızca azalır. Aksi hâlde $Q$, $k$'den bir kez geçer ve orada $x$'ten $k$'ye giden bir $Q_1$ yoluna ve $k$'den $y$'ye giden bir $Q_2$ yoluna ayrılır. Bu yolların iç köşeleri $\{1, \dots, k - 1\}$ içindedir. $k$. tur $x, y$ ikilisini ele aldığında $D(x, k) \le w(Q_1)$ ve $D(k, y) \le w(Q_2)$ olur. Bu yüzden satır 3'ten sonra $D(x, y) \le w(Q_1) + w(Q_2) = w(Q)$ olur.

Negatif döngü olmasın. $\delta(i, j)$ sonluysa bir yolun ağırlığıdır, bu yüzden sonda $D(i, j) \le \delta(i, j)$ olur. Her eleman bir yürüyüşün ağırlığıdır, bu yüzden $D(i, j) \ge \delta(i, j)$ olur ve ikisi eşittir. $j$'ye $i$'den ulaşılamıyorsa $D(i, j)$, $\infty$ olarak kalır. Her $D(i, i)$ kapalı bir yürüyüşün ağırlığıdır ve bu en az 0'dır, bu yüzden hiçbir döngü bildirilmez. Şimdi $C$ negatif bir döngü olsun, $k$ onun en büyük köşesi olsun ve $i$, $C$'nin başka bir köşesi olsun. $C$'yi, iç köşeleri $\{1, \dots, k\}$ içinde olan, $i$'den $i$'ye giden bir döngü olarak okuyun. $k$. turdan sonra $D(i, i) \le w(C) < 0$ olur. $n$ turluk üç iç içe döngü $O(n^3)$ adım verir.
:::

@fig:gra-floyd-warshall, dört köşeli ve ağırlığı $-2$ olan $13$ negatif yayına sahip bir çizgenin beş tablosunu gösteriyor. 3. turda ağırlığı $1$ olan $1, 3, 2$ yolu, ağırlığı 6 olan $12$ yayının yerini alır ve 4. turda 2 köşesi 1'e ve 3'e 4 üzerinden ulaşır.

::: figure fig:gra-floyd-warshall {fig=d12-gra-floyd-warshall width=0.95}
Ağırlıkları $6, -2, 5, 2, 3, 0$ olan $12, 13, 23, 24, 32, 41$ yaylarına sahip çizge ve Floyd-Warshall algoritmasının $D^{(0)}, \dots, D^{(4)}$ tabloları. $k$. tur, yolların içinde $k$ köşesini kullanabilir. $k$. turun düşürdüğü elemanlar gölgelidir. $D^{(4)}$ tablosu bütün $\delta(i, j)$ değerlerini tutar ve köşegeni 0'dır.
:::

Aynı döngüler ulaşılabilirliği de yanıtlar. Aynı köşeler üzerinde olan ve $i = j$ durumu da dahil, $j$'ye $i$'den ulaşılabildiği her durumda $(i, j)$ yayını taşıyan $G^*$ yönlü çizgesine $G$'nin **geçişken kapanış**ı (transitive closure of a graph) denir. Warshall algoritması [@warshall1962], @alg:gra-floyd-warshall döngülerini doğru ve yanlış mantıksal değerleriyle çalıştırır. $i = j$ ya da $(i, j)$ bir yay olduğunda $T(i, j)$ doğru olarak başlar ve satır 3, $T(i, j) = T(i, j) \lor (T(i, k) \land T(k, j))$ olur. Algoritma $O(n^3)$ adım sürer; her satır $\ell$ bitlik kelimelerde bir bit vektörüyse $O(n^3 / \ell)$ adım sürer. Go paketinin `Closure` yöntemi bunu yapar ve testi onu genişlik öncelikli aramayla karşılaştırır.

## Johnson'ın yeniden ağırlıklandırması

Az yayı olan bir çizge için, yığınlı Dijkstra algoritmasını $n$ kez çalıştırmak $O(n m \log n)$ adım sürer. $m$, $n$'ye yakınsa bu $n^3$'ten çok daha azdır. Ama Dijkstra algoritması $w \ge 0$ ağırlıkları ister. **Johnson'ın yeniden ağırlıklandırması** (Johnson's reweighting) [@johnson1977], en kısa yolları değiştirmeden bütün ağırlıkları negatif olmayan hâle getirir.

::: proposition prop:gra-johnson (Yeniden ağırlıklandırma)
$h$, köşelerden gerçek sayılara giden herhangi bir fonksiyon olsun ve $w_h(u, v) = w(u, v) + h(u) - h(v)$ yazın. O zaman $u$'dan $v$'ye giden her $p$ yürüyüşü için $w_h(p) = w(p) + h(u) - h(v)$ olur. Yani iki ağırlığın en kısa yolları ve negatif döngüleri aynıdır. Şimdi, kendisinden her köşeye ağırlığı 0 olan bir yay giden yeni bir $q$ köşesi ekleyin ve $h(v) = \delta(q, v)$ olsun. $G$ çizgesinde negatif döngü yoksa her yay için $w_h(u, v) \ge 0$ olur.
:::

::: proof
$p = (u = v_0, \dots, v_k = v)$ boyunca $w_h$ toplamında her iç $h(v_i)$ bir kez $+$ ile, bir kez $-$ ile görünür. Yalnızca $h(v_0) - h(v_k)$ kalır. $u$'dan $v$'ye giden bütün yürüyüşler aynı miktarda değişir, bu yüzden ağırlığa göre sıraları değişmez ve kapalı bir yürüyüş ağırlığını korur. Yeni köşeye giren yay yoktur, bu yüzden hiçbir döngü üzerinde değildir ve $h(v)$ sonludur: $q$ her köşeye ulaşır. $u$'ya giden bir en kısa yürüyüş ve ardından $(u, v)$ yayı, $v$'ye giden bir yürüyüştür, bu yüzden $\delta(q, v) \le \delta(q, u) + w(u, v)$ olur. Bu da $w_h(u, v) \ge 0$ demektir.
:::

::: lean prop:gra-johnson
:::

::: algorithm alg:gra-johnson (Johnson algoritması)
Girdi: ağırlıklı yönlü bir çizge.

1. bir $q$ köşesi ve ağırlığı 0 olan $(q, v)$ yaylarını ekleyin ve $q$'dan @alg:gra-bellman-ford algoritmasını çalıştırın; negatif döngü bildirirse bunu bildirin ve durun
2. $h(v) = \delta(q, v)$ yapın ve $G$'nin her yayı için $w_h(u, v) = w(u, v) + h(u) - h(v)$ yapın
3. her $u$ köşesi için: $u$'dan $w_h$ ağırlıklarıyla Dijkstra algoritmasını çalıştırın ve $\delta(u, v) = D(v) - h(u) + h(v)$ yapın
:::

```go file=examples/D12/graphs/shortest.go region=johnson
func (g *Digraph) Johnson() ([][]int, bool) {
    n := g.N()
    q := New(n + 1) // g with a new vertex n and the arcs (n, v) of weight 0
    for u := range n {
        q.Out[u] = g.Out[u]
        q.AddArc(n, u, 0)
    }
    h, _, ok := q.BellmanFord(n)
    if !ok {
        return nil, false
    }
    r := New(n) // the same arcs with the weights w(u, v) + h(u) - h(v) >= 0
    for u := range n {
        for _, a := range g.Out[u] {
            r.AddArc(u, a.To, a.W+h[u]-h[a.To])
        }
    }
    d := make([][]int, n)
    for u := range n {
        d[u] = r.Dijkstra(u)
        for v := range n {
            if d[u][v] < Inf {
                d[u][v] += h[v] - h[u] // undo the reweighting
            }
        }
    }
    return d, true
}
```

Satır 1, $O(n(n + m))$ adım sürer; satır 3 ise @prop:dst-heap-ops içindeki yığınla her biri $O((n + m) \log n)$ adım süren $n$ çalıştırmadan oluşur. Toplamda Johnson algoritması $O(n(n + m) \log n)$ adım sürer. Bir Fibonacci yığını [@fredman1987] bunu $O(n^2 \log n + nm)$'e indirir. Go paketinin testi, kimi negatif döngülü rastgele çizgeler üzerinde, her köşeden Bellman-Ford'un, Floyd-Warshall'ın ve Johnson'ın aynı tabloları ve aynı kararları verdiğini kontrol eder.

::: check chk:gra-all-pairs
1. @fig:gra-floyd-warshall içinde $\delta(2, 1) = 2$ değerini hangi yol verir?
2. Ağırlığı $-1$ olan $ab$, ağırlığı $-2$ olan $bc$ ve ağırlığı 4 olan $ac$ yayları için $h$ ve $w_h$ değerlerini hesaplayın.
3. $n$ kez Dijkstra, ne zaman Floyd-Warshall'dan daha hızlıdır?
:::
