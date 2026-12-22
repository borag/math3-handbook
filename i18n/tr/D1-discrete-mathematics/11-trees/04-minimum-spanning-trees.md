---
title: En küçük kapsayan ağaçlar
source: content/D1-discrete-mathematics/11-trees/04-minimum-spanning-trees.md
source_hash: "eb5b28a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki kasabalara ve kablolara dönelim. Her olası kablonun bir fiyatı vardır ve tüm kasabaları birleştiren en ucuz ağı istiyoruz. Bu kısım, açgözlü bir seçimin, yani zarar vermeyen en ucuz ayrıtın seçilmesinin, her zaman en ucuz ağı verdiğini gösterir.

## Problem

[Ağırlıklı çizge]{.idx}, her $e$ ayrıtı için $w(e)$ sayısına, yani $e$'nin ağırlığına sahip bir $G$ çizgesidir. Bir $H$ alt çizgesinin ağırlığı, ayrıtlarının ağırlıklarının toplamı olan $w(H)$'tır.

::: definition def:minimum-spanning-tree (En küçük kapsayan ağaç)
$G$'nin bütün kapsayan ağaçları arasında $w(T)$ ağırlığı en küçük olan $T$ kapsayan ağacına, bağlantılı ve ağırlıklı $G$ çizgesinin bir **en küçük kapsayan ağaç**ı (minimum spanning tree) denir.
:::

::: lean def:minimum-spanning-tree
:::

Bağlantılı bir çizgenin sonlu sayıda kapsayan ağacı vardır, bu yüzden bir en küçük kapsayan ağaç mevcuttur. Ağırlıklar eşit olduğunda birden çok olabilir. Ağırlıklar negatif olabilir ve aşağıda hiçbir şey onların pozitif olmasını gerektirmez.

$S \ne \emptyset$ ve $S \ne V$ olan bir $S$ köşe kümesi için, $S$'nin [kesim]{.idx}i, bir ucu $S$ içinde, bir ucu $S$ dışında olan ayrıtların kümesidir. Bir kapsayan ağaç her kesimden bir ayrıt içermelidir: ağaçta $S$'nin bir köşesinden $S$ dışındaki bir köşeye giden yol, $S$'den bir ayrıtta çıkar.

::: theorem thm:cut-property (Kesim özelliği)
$G$ bağlantılı ve ağırlıklı bir çizge olsun ve $F$, bir en küçük kapsayan ağaçta bulunan bir ayrıt kümesi olsun. $S$, $S \ne \emptyset$, $S \ne V$ olan ve $F$'nin hiçbir ayrıtının $S$'nin kesiminde olmadığı bir köşe kümesi olsun. $e$, $S$'nin kesimindeki en küçük ağırlıklı bir ayrıt ise $F \cup \{e\}$ bir en küçük kapsayan ağaçta bulunur.
:::

::: proof
$F$'yi içeren bir en küçük kapsayan ağaç $T$ olsun. $e \in T$ ise işimiz biter. Değilse $e = uv$ ve $u \in S$ olsun. @prop:tree-exchange gereğince, $e$ ile $T$ içindeki $u$'dan $v$'ye giden yol bir döngü oluşturur. Yol $S$ içinde başlar ve $S$ dışında biter, dolayısıyla $S$'nin kesiminde bir $f$ ayrıtı vardır. O zaman $T' = T + e - f$ bir kapsayan ağaçtır ve $e$ kesimdeki en küçük ağırlığa sahip olduğundan $w(T') = w(T) + w(e) - w(f) \le w(T)$ olur. Yani $T'$ de bir en küçük kapsayan ağaçtır. $e$'yi içerir ve $F$'yi de içerir, çünkü $f$ kesimdedir ve $F$'nin hiçbir ayrıtı kesimde değildir.
:::

::: lean thm:cut-property
:::

$F = \emptyset$ için teorem, herhangi bir kesimin en hafif ayrıtının bir en küçük kapsayan ağaçta bulunduğunu söyler. @fig:cut-property içindeki resim, en hafif ayrıtı çizgenin birçok ayrıtından daha ağır olan bir kesimi gösterir. İspatın argümanı daha fazlasını gösterir: kesimin en hafif ayrıtı yalnızca $e$ ise $e$'yi içermeyen her $T$ için $w(T') < w(T)$ olur, yani her en küçük kapsayan ağaç $e$'yi içerir.

::: figure fig:cut-property {fig=d1-cut-property width=0.5}
$S = \{c, f\}$ kümesinin kesiminde koyu ve renkli dört ayrıt vardır. Ağırlığı 7 olan renkli $ac$ ayrıtı bunların en hafifidir, bu yüzden her en küçük kapsayan ağaçta bulunur. Çizgenin altı ayrıtı 7'den hafiftir ama hiçbiri kesimde değildir.
:::

## Kruskal algoritması

Kruskal algoritması ayrıtlara ağırlıklarının sırasıyla bakar ve bir ayrıtı, daha önce alınan ayrıtlarla bir döngü kapatmıyorsa alır.

::: algorithm alg:kruskal (Kruskal algoritması)
1. ayrıtları $w(e_1) \le w(e_2) \le \dots \le w(e_m)$ olacak biçimde sıralayın; $F = \emptyset$ alın
2. $i = 1, \dots, m$ için:
3. $\quad$ $e_i$'nin uçları $(V, F)$ çizgesinin farklı bileşenlerindeyse:
4. $\quad\quad$ $e_i$'yi $F$'ye ekleyin
5. $F$'yi döndürün
:::

::: lean alg:kruskal
:::

@fig:kruskal-steps içindeki resim bir çalıştırmayı gösterir. Algoritma 1, 2, 3, 4 ve 5 ağırlıklı ayrıtları alır, $b$ ve $d$ zaten bağlı olduğu için 6'yı reddeder, 7'yi alır ve geri kalanların hepsini reddeder. Ağacın ağırlığı $1 + 2 + 3 + 4 + 5 + 7 = 22$'dir.

::: figure fig:kruskal-steps {fig=d1-kruskal-steps width=1.0}
Dört karede Kruskal algoritması. Alınan ayrıtlar renkli, reddedilen ayrıtlar kesikli, henüz bakılmamış ayrıtlar gridir. Reddedilen her ayrıtın iki ucu, o ana kadar alınan ormanın aynı ağacındadır.
:::

::: theorem thm:kruskal-correct (Kruskal algoritması doğrudur)
Bağlantılı ve ağırlıklı bir $G$ çizgesi için Kruskal algoritması bir en küçük kapsayan ağaç döndürür.
:::

::: proof
Her adımdan sonra $F$'nin bir en küçük kapsayan ağaçta bulunduğunu gösteriyoruz. Bu, $F = \emptyset$ iken başlangıçta doğrudur. Algoritma $e_i = uv$'yi almadan önce bunun doğru olduğunu varsayalım. $S$, $(V, F)$ içinde $u$'nun bileşeninin köşe kümesi olsun. $F$'nin hiçbir ayrıtı $S$'nin kesiminde değildir; $v \notin S$ olduğundan $e_i$ kesimdedir. $j < i$ olan her $e_j$ ya alınmıştır, yani $F$ içindedir, ya da reddedilmiştir, yani o sırada uçları ormanın aynı bileşenindeydi. Bileşenler yalnızca büyür, bu yüzden reddedilen bir ayrıtın uçları hâlâ aynı bileşendedir ve bu ayrıt $S$'nin kesiminde değildir. Böylece kesimin her ayrıtı $j \ge i$ olan bir $e_j$'dir ve $e_i$ en hafiflerinden biridir. @thm:cut-property gereğince $F \cup \{e_i\}$ bir en küçük kapsayan ağaçta bulunur.

Sonunda $F$, bir $T$ en küçük kapsayan ağacında bulunur. $F \ne T$ olduğunu varsayalım. O zaman $(V, F)$, $n - 1$'den az ayrıtı olan bir ormandır, dolayısıyla @prop:tree-forest-edges gereğince en az iki bileşeni vardır. $G$ bağlantılı olduğundan $G$'nin bir ayrıtı bunlardan ikisini birleştirir. Algoritma bu ayrıta baktığında ayrıtın uçları, şimdiki bileşenlerin içinde kalan daha küçük ve farklı bileşenlerdeydi, bu yüzden algoritma onu almıştır. Bu bir çelişkidir, dolayısıyla $F = T$.
:::

::: lean thm:kruskal-correct
:::

## Birleştir-bul

@alg:kruskal algoritmasının 3. adımı, iki köşenin o ana kadar kurulan ormanın aynı bileşeninde olup olmadığını sorar. Cevabın bir aramadan gelmesi gerekmez. Bir [birleştir-bul]{.idx} yapısı, $V$'nin bloklara bir bölüntüsünü iki işlemle tutar: $\mathrm{Find}(x)$, $x$'in bloğu için bir ad döndürür ve $\mathrm{Union}(x, y)$, $x$ ile $y$'nin bloklarını birleştirir. 3. adım $\mathrm{Find}(u) \ne \mathrm{Find}(v)$ olup olmadığını sorar ve 4. adım $\mathrm{Union}(u, v)$'yi çağırır.

::: algorithm alg:union-find (Büyüklüğe göre birleştirme ve yol sıkıştırma ile birleştir-bul)
1. her blok köklü bir ağaçtır; her $x$ elemanı $\mathrm{parent}(x)$'i saklar ve kökte $\mathrm{parent}(r) = r$ olur
2. $\mathrm{Find}(x)$: $x$'ten başlayıp ebeveynleri izleyerek $r$ köküne gidin; sonra yol üzerindeki her $y$ için $\mathrm{parent}(y) = r$ yapın; $r$'yi döndürün
3. $\mathrm{Union}(x, y)$: $r$ ve $s$ köklerini bulun; $r \ne s$ ise küçük ağacın kökünü öbür kökün altına asın
:::

::: lean alg:union-find
:::

$x$'in bloğu, ağacının köküyle adlandırılır. 2. adımdaki ebeveynleri yeniden ayarlama, @fig:union-find içindeki resimde görülen [yol sıkıştırma]{.idx}dır. `examples/D1/mst` içindeki `Find` ve `Union` fonksiyonları bu adımları yapar:

```go file=examples/D1/mst/mst.go region=unionfind

// Find returns the root of the tree of x, and hangs each vertex on the way directly below the root.
func (uf *UnionFind) Find(x int) int {
    root := x
    for uf.parent[root] != root {
        root = uf.parent[root]
    }
    for uf.parent[x] != root { // path compression
        next := uf.parent[x]
        uf.parent[x] = root
        x = next
    }
    return root
}

// Union joins the blocks of x and y, and reports whether they were different blocks.
func (uf *UnionFind) Union(x, y int) bool {
    rx, ry := uf.Find(x), uf.Find(y)
    if rx == ry {
        return false
    }
    if uf.size[rx] < uf.size[ry] { // the smaller tree goes below the root of the larger
        rx, ry = ry, rx
    }
    uf.parent[ry] = rx
    uf.size[rx] += uf.size[ry]
    return true
}

```

::: figure fig:union-find {fig=d1-union-find width=0.7}
Bir birleştir-bul ağacı. Solda: $\mathrm{Find}(5)$ renkli yoldan 1 köküne tırmanır. Sağda: çağrıdan sonra o yoldaki elemanlar doğrudan köke bakar ve daha sonra onlardan herhangi birinden başlatılan bir $\mathrm{Find}$ tek adım atar.
:::

::: proposition prop:tree-union-size (Büyüklüğe göre birleştirme ağaçları yassı tutar)
Büyüklüğe göre birleştirmede, yüksekliği $h$ olan her ağacın en az $2^h$ elemanı vardır. Bu yüzden $\mathrm{Find}$ en çok $\log_2 n$ adım yukarı çıkar.
:::

::: proof
Birleştirme sayısı üzerinden tümevarım kullanıyoruz ve yol sıkıştırma yalnızca yükseklikleri düşürür. Başlangıçta her ağacın yüksekliği 0'dır ve 1 elemanı vardır. Bir birleştirme, büyüklüğü $b$ ve yüksekliği $h_s$ olan küçük ağacın $s$ kökünü, büyüklüğü $a \ge b$ olan bir ağacın $r$ kökünün altına asar. Yeni yükseklik en çok $h_r$ ile $h_s + 1$ değerlerinin büyüğü kadardır. Yeni ağacın $a + b \ge 2b \ge 2 \cdot 2^{h_s}$ elemanı vardır ve ayrıca en az $2^{h_r}$ elemanı vardır. Dolayısıyla yeni $h$ yüksekliği için en az $2^{h}$ elemanı vardır. Bir ağacın en çok $n$ elemanı vardır, yani $2^h \le n$.
:::

::: lean prop:tree-union-size
:::

Yol sıkıştırma da kullanıldığında Tarjan, $n$ eleman üzerindeki $k$ işlemin $k \, \alpha(n)$ ile orantılı bir sürede yapıldığını ispatladı. Burada $\alpha$ o kadar yavaş büyür ki bir bilgisayara sığan her $n$ için $\alpha(n) \le 4$'tür [@tarjan1975]. O zaman ayrıtları sıralamak geri kalan işlerden daha pahalıdır ve Kruskal algoritması $m \log m$ ile orantılı sürede çalışır. `examples/D1/mst` içindeki `Kruskal` fonksiyonu ayrıtları sıralar ve sonra şunu yapar:

```go file=examples/D1/mst/mst.go region=kruskal
uf := NewUnionFind(n)
var tree []Edge
total := 0.0
for _, e := range sorted { // the edges by increasing weight
    if uf.Union(e.U, e.V) { // the ends lie in different trees: take e
        tree = append(tree, e)
        total += e.W
    }
}
```

## Prim algoritması

Prim algoritması bir başlangıç köşesinden tek bir ağaç büyütür. Her adımda ağaçtan çıkan en hafif ayrıtı ekler.

::: algorithm alg:prim (Prim algoritması)
1. $S = \{s\}$ ve $F = \emptyset$ alın
2. $S \ne V$ iken:
3. $\quad$ $e = uv$, $u \in S$ olacak biçimde $S$'nin kesimindeki en küçük ağırlıklı bir ayrıt olsun
4. $\quad$ $e$'yi $F$'ye, $v$'yi $S$'ye ekleyin
5. $F$'yi döndürün
:::

::: lean alg:prim
:::

Prim algoritması aynı argümanla doğrudur. Her adımdan önce $F$, köşe kümesi $S$ olan bir ağaçtır, dolayısıyla $F$'nin hiçbir ayrıtı $S$'nin kesiminde değildir ve @thm:cut-property seçilen ayrıta uygulanır. @fig:kruskal-steps içindeki çizgede $s = a$ ile başlayınca $ad$, $de$, $eg$, $ab$, $ac$ ve $cf$'yi alır; bu, başka bir sırayla aynı ağaçtır. Bir [yığın]{.idx}, ağaçtan çıkan ayrıtları tutar ve en hafif olanı hızlı verir. `Prim` fonksiyonu her ayrıtı, ilk ucu ağaca katıldığında yığına koyar. Yığından iki ucu da ağaçta olan bir ayrıt çıkarsa onu atlar:

```go file=examples/D1/mst/mst.go region=prim
in := make([]bool, n) // in[v]: v is a vertex of the tree
h := &edgeHeap{}
add := func(v int) {
    in[v] = true
    for _, e := range adj[v] {
        if !in[e.V] {
            heap.Push(h, e)
        }
    }
}
var tree []Edge
total := 0.0
add(0)
for h.Len() > 0 {
    e := heap.Pop(h).(Edge) // the lightest edge in the heap
    if in[e.V] {            // both ends are in the tree by now
        continue
    }
    tree = append(tree, e)
    total += e.W
    add(e.V)
}
```

Her ayrıt yığına en çok bir kez girer ve her yığın işlemi $\log m$ ile orantılı zaman alır, bu yüzden Prim algoritması da $m \log m$ ile orantılı sürede çalışır.

::: pitfall pit:tree-mst-paths (Bir en küçük kapsayan ağaç en kısa yolları vermez)
Bir en küçük kapsayan ağaçta iki kasaba arasındaki yol, çizgedeki en kısa güzergâhtan çok daha uzun olabilir. Bütün ağırlıkların 1 olduğu $C_n$ içinde bir en küçük kapsayan ağaç bir yoldur ve uçlarındaki iki komşu ağaçta $n - 1$ adım, çizgede ise 1 adım uzaktadır. Bir en küçük kapsayan ağaç toplam ağırlığı en aza indirir, uzaklıkları değil.
:::

::: check chk:tree-mst
1. @fig:kruskal-steps içindeki çizgede hangi ayrıtlar her en küçük kapsayan ağaçta bulunur? Tek köşeli bir $S$ kümesiyle kesim özelliğini kullanın.
2. Aynı çizgede Prim algoritmasını $g$'den başlayarak çalıştırın. Ayrıtları hangi sırayla alır?
3. Bütün ağırlıklar farklıysa en küçük kapsayan ağacın tek olduğunu gösterin.
:::
