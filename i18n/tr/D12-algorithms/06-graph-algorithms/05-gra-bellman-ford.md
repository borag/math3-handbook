---
title: En kısa yollar ve negatif yaylar
source: content/D12-algorithms/06-graph-algorithms/05-gra-bellman-ford.md
source_hash: "ec4dc53c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi her $(u, v)$ yayının, negatif de olabilen bir gerçek sayı olan bir $w(u, v)$ ağırlığı var. Negatif ağırlık bir kazançtır: bir güzergâhta geri ödeme ya da başladığından daha fazla parayla biten bir döviz işlemi. Bir yürüyüşün ağırlığı, yaylarının ağırlıklarının toplamıdır.

::: definition def:gra-shortest-weight (En kısa yol ağırlığı)
Ağırlıklı bir yönlü çizgede **en kısa yol ağırlığı** (shortest-path weight) $\delta(u, v)$, $u$'dan $v$'ye giden yürüyüşlerin ağırlıklarının infimumudur. $v$ köşesine $u$'dan ulaşılamıyorsa $\infty$, istenildiği kadar küçük ağırlıklı yürüyüşler varsa $-\infty$ olur. Ağırlığı negatif olan bir döngüye **negatif döngü** (negative cycle) denir. $u$'dan $v$'ye giden ve ağırlığı $\delta(u, v)$ olan bir yürüyüşe en kısa yol denir.
:::

::: lean def:gra-shortest-weight
:::

Negatif bir döngünün bir köşesinden geçen bir yürüyüş döngüyü $k$ kez dolaşabilir ve $k$ büyüdükçe ağırlığı $-\infty$'a ıraksar. Bu yüzden $u$'dan $v$'ye giden bir yürüyüş negatif bir döngüye uğruyorsa $\delta(u, v) = -\infty$ olur. Aksi hâlde $\delta(u, v)$, bir yolun ağırlığıdır. Bir köşeyi tekrarlayan bir yürüyüş, döngülere ayrılan bir kapalı yürüyüş içerir. Bu döngüler yürüyüşe uğradığı için ağırlıkları en az 0'dır ve kapalı yürüyüşü çıkarmak ağırlığı artırmaz. Yolların sayısı sonludur, bu yüzden en küçük ağırlığa ulaşılır. Özellikle en kısa olan bir yolun en çok $n - 1$ yayı vardır.

Bir en kısa yolun bir parçası da bir en kısa yoldur. $\delta(s, v)$ sonluysa ve $s = v_0, \dots, v_k = v$ yolunun ağırlığı $\delta(s, v)$ ise, $v_i$'ye kadar olan parçanın ağırlığı $\delta(s, v_i)$ olur. $v_i$'ye giden daha hafif bir yürüyüş ve ardından yolun geri kalanı, $v$'ye giden daha hafif bir yürüyüş olurdu.

## Gevşetme

Tek bir $s$ kaynağı için çalışan algoritmalar, her köşe için $\delta(s, v)$ değerinin bir $D(v)$ kestirimini ve bir $P(v)$ ebeveynini tutar. $D(s) = 0$, $v \ne s$ için $D(v) = \infty$ ile ve ebeveynsiz başlarlar. Sonra kestirimleri yalnızca tek bir adımla değiştirirler.

::: definition def:gra-relax (Gevşetme)
$(u, v)$ yayının **gevşetme**si (relaxation) şu adımdır: $D(u) + w(u, v) < D(v)$ ise $D(v) = D(u) + w(u, v)$ ve $P(v) = u$ yapın.
:::

::: lean def:gra-relax
:::

D1, Dijkstra algoritmasında ayrıtları aynı biçimde gevşetir (@alg:dijkstra, satır 5). Algoritmalar yalnızca gevşetmelerin sırasında birbirinden ayrılır.

::: proposition prop:gra-relaxation (Gevşetmenin özellikleri) {lean="none: this library has only part 1, not part 2 on relaxing the arcs of a shortest path in order"}
Yukarıdaki kestirimlerle başlayın ve yayları herhangi bir sırayla gevşetin. O zaman:

1. sonlu her $D(v)$, $s$'den $v$'ye giden bir yürüyüşün ağırlığıdır; dolayısıyla her an $D(v) \ge \delta(s, v)$ olur ve $D(v) = \delta(s, v)$ olduktan sonra değişmez;
2. $s$'den hiçbir negatif döngüye ulaşılamasın ve $s = v_0, v_1, \dots, v_k$ bir en kısa yol olsun; $(v_0, v_1), (v_1, v_2), \dots, (v_{k-1}, v_k)$ yayları bu sırayla gevşetilirse (aralarda başka gevşetmeler de olabilir), ardından $D(v_k) = \delta(s, v_k)$ olur.
:::

::: proof
İlk iddia için gevşetme sayısı üzerinden tümevarım kullanın. Başlangıçta $D(s) = 0$, uzunluğu 0 olan yürüyüşün ağırlığıdır. Bir gevşetme $D(v) = D(u) + w(u, v)$ yapar; bu, $u$'ya giden bir yürüyüşün ardından $(u, v)$ yayının geldiği yürüyüşün ağırlığıdır. Bir kestirim yalnızca azalır ve $\delta(s, v)$'nin altına hiç inmez, bu yüzden $\delta(s, v)$'ye ulaştığında orada kalır.

İkinci iddia için hiçbir negatif döngüye ulaşılamaz, bu yüzden $\delta(s, s) = 0 = D(s)$ olur ve $D(s)$ 0 olarak kalır. $(v_{i-1}, v_i)$ gevşetildikten sonra $D(v_i) \le D(v_{i-1}) + w(v_{i-1}, v_i)$ olur. $i$ üzerinden tümevarımla, o anda $D(v_{i-1}) = \delta(s, v_{i-1})$ olur ve yolun $v_i$'ye kadar olan parçası bir en kısa yoldur. Böylece $D(v_i) \le \delta(s, v_i)$ olur, ilk iddia eşitliği verir ve eşitlik sonra da korunur.
:::

Dijkstra algoritması $w \ge 0$ olan yönlü çizgelerde çalışır. @thm:dijkstra-correct teoreminin ispatı, ayrıtların yerine yaylar konarak kelimesi kelimesine geçerlidir. Negatif bir yay varsa ispat bozulur.

::: pitfall pit:gra-dijkstra-negative (Negatif yaylı Dijkstra algoritması)
Ağırlığı 2 olan $sa$, ağırlığı 3 olan $sb$ ve ağırlığı $-2$ olan $ba$ yaylarını alın. Dijkstra algoritması önce $s$'yi $F$'ye koyar, sonra $D(a) = 2$ ile $a$'yı, sonra $b$'yi koyar. $a$ zaten $F$ içinde olduğu için $ba$ yayı gevşetilmez. Böylece $D(a) = 2$ olur, oysa $\delta(s, a) = 1$'dir. “$F$ içindeki bir köşe kesinleşmiştir” kuralı $w \ge 0$ ağırlıklarını ister. Her ağırlığa bir $c$ sabiti eklemek yardımcı olmaz: $k$ yaylı bir yol $kc$ kazanır, bu yüzden az yaylı yollar kayrılır.
:::

## Bellman-Ford algoritması

Her geçişte bütün yayları gevşeten algoritmaya **Bellman-Ford algoritması** (Bellman-Ford algorithm) denir. Bir en kısa yolun en çok $n - 1$ yayı vardır ve $i$. geçiş bu yolun $i$. yayını gevşetir; bu yüzden negatif döngü yoksa $n - 1$ geçiş yeter. Bir kestirimi hâlâ düşüren $n$. geçiş, negatif bir döngü olduğunu gösterir.

::: algorithm alg:gra-bellman-ford (Bellman-Ford algoritması)
Girdi: ağırlıklı bir yönlü çizge ve bir $s$ köşesi.

1. $D(s) = 0$, $v \ne s$ için $D(v) = \infty$ yapın; hiçbir köşenin ebeveyni olmasın
2. $\mathrm{pass} = 1, 2, \dots, n$ için:
3. $\quad$ $D(u) < \infty$ olan her $u$ köşesi için her $(u, v)$ yayını gevşetin
4. $\quad$ bu geçişte hiçbir kestirim değişmediyse $D$ ve $P$'yi döndürün
5. $s$'den negatif bir döngüye ulaşılabildiğini bildirin
:::

```go file=examples/D12/graphs/shortest.go region=bellman-ford
func (g *Digraph) BellmanFord(s int) (dist, parent []int, ok bool) {
    n := g.N()
    dist, parent = make([]int, n), make([]int, n)
    for v := range n {
        dist[v], parent[v] = Inf, -1
    }
    dist[s] = 0
    for pass := 1; pass <= n; pass++ {
        changed := false
        for u := range n {
            if dist[u] == Inf {
                continue
            }
            for _, a := range g.Out[u] {
                if dist[u]+a.W < dist[a.To] { // relax the arc (u, a.To)
                    dist[a.To] = dist[u] + a.W
                    parent[a.To] = u
                    changed = true
                }
            }
        }
        if !changed {
            return dist, parent, true
        }
    }
    return dist, parent, false // pass n changed an estimate: a negative cycle
}
```

::: theorem thm:gra-bellman-ford (Bellman-Ford algoritması doğrudur) {lean="none: this library has relaxation, but not the passes of the Bellman-Ford algorithm"}
$G$ çizgesinin $n$ köşesi, $m$ yayı ve ağırlıkları olsun ve $s$ bir köşe olsun. $s$'den hiçbir negatif döngüye ulaşılamıyorsa @alg:gra-bellman-ford her $v$ köşesi için $D(v) = \delta(s, v)$ döndürür ve ebeveynler en kısa yolları verir. $s$'den negatif bir döngüye ulaşılabiliyorsa algoritma bunu bildirir. Algoritma $O(n(n + m))$ adım sürer.
:::

::: proof
Hiçbir kestirimin değişmediği bir geçiş bütün kestirimleri olduğu gibi bırakır, bu yüzden sonraki her geçiş de hiçbir şeyi değiştirmez. Hiçbir negatif döngüye ulaşılamasın. $\delta(s, v) < \infty$ olan her $v$ için en çok $n - 1$ yaylı bir en kısa yol vardır. $i$. geçiş bütün yayları gevşetir, bu yüzden bu yolun $i$. yayını öncekilerden sonra gevşetir. @prop:gra-relaxation gereğince $n - 1$. geçişten sonra $D(v) = \delta(s, v)$ olur. $s$'nin ulaşamadığı köşeler $D(v) = \infty = \delta(s, v)$ olarak kalır. Böylece $n$. geçiş hiçbir şeyi değiştirmez ve algoritma en geç $n$. geçişte döner. Erken dönse de dönmese de o anda $D(v) = \delta(s, v)$ olur. $D(v)$ sonlu olan $v \ne s$ için $D(v)$'yi değiştiren son gevşetme $D(v) = D(P(v)) + w(P(v), v)$ verir, bu yüzden ebeveynler $s$'ye geri giden bir en kısa yolu izler.

Şimdi $v_0, v_1, \dots, v_k = v_0$ döngüsünün ağırlığı negatif olsun ve $s$'den bu döngüye ulaşılabilsin. Bir geçişin hiçbir şeyi değiştirmediğini varsayın. O zaman $D(u) < \infty$ olan her yay için $D(v) \le D(u) + w(u, v)$ olur. $D(s) = 0$ olduğundan $s$'nin ulaştığı bütün köşelerin kestirimleri sonludur ve döngünün köşeleri de bunların arasındadır. $i = 1, \dots, k$ için $D(v_i) \le D(v_{i-1}) + w(v_{i-1}, v_i)$ eşitsizliklerini toplayın. İki taraftaki $D$ toplamları eşittir, bu yüzden $0 \le w(v_0, \dots, v_k) < 0$ olur ve bu bir çelişkidir. Demek ki her geçiş bir kestirimi değiştirir ve satır 5 döngüyü bildirir. Her geçiş bütün listeleri $O(n + m)$ adımda okur ve en çok $n$ geçiş vardır.
:::

@fig:gra-bellman-ford, köşeleri $s, a, b, c, d$ sırasıyla alan bir çalıştırmayı gösteriyor. 1. geçiş negatif $ba$ yayını şimdiden kullanır ve 3. geçiş hiçbir şeyi değiştirmez. $b, a, c, d, b$ döngüsünün ağırlığı $-3 + 3 - 1 + 2 = 1$'dir, bu yüzden negatif döngü yoktur.

::: figure fig:gra-bellman-ford {fig=d12-gra-bellman-ford width=0.95}
Solda: $s$ kaynağı ve ağırlığı $-3$ olan negatif $ba$ yayı olan bir çizge. Sağda: geçişler $s, a, b, c, d$ köşelerinin listelerini bu sırayla gevşettiğinde her geçişten sonraki $D$ kestirimleri. Değişen elemanlar gölgelidir. 3. geçiş hiçbir şeyi değiştirmez ve son sütun $\delta(s, \cdot)$ değerleridir. En kısa yol ağacının yayları vurgu renginde gösterilmiştir.
:::

Bir geçiş içindeki yayların sırası doğruluğu değil, hızı etkiler. Döngüsüz bir çizgede, kuyruklarının topolojik sırasına göre alınan yaylar için tek bir geçiş yeter: bu, $O(n + m)$ adımlık @alg:gra-dag-paths algoritmasıdır. `BellmanFord` yöntemi erken döner, bu yüzden birçok çizgede $n$ geçişten çok daha azına ihtiyaç duyar.

::: check chk:gra-bellman-ford
1. @alg:gra-bellman-ford algoritmasını ağırlığı 2 olan $sa$, ağırlığı 3 olan $sb$ ve ağırlığı $-2$ olan $ba$ yayları üzerinde çalıştırın. Kaç geçiş yapar?
2. Algoritmayı, $a$ kaynağıyla, ağırlığı 1 olan $ab$ ve ağırlığı $-2$ olan $ba$ yayları üzerinde çalıştırın. Neyi bildirir ve hangi geçişten sonra?
3. $s$'nin ulaşamadığı bir köşe neden hiçbir gevşetmeye katılmaz?
:::
