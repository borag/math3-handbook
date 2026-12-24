---
title: "Hesaplama ve erişilebilirlik"
source: content/G17-geometric-group-theory/05-ends-of-groups/08-gend-computing.md
source_hash: "4d0adb19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir Cayley çizgesinin yalnızca sonlu bir parçasını görür. Uçlar hakkında ne söyleyebilir?

::: algorithm alg:gend-components (Bir yuvarın dışındaki parçaları sayma)
Girdi: sonlu bir üreteç kümesi, elemanlar için bir normal biçim ve $n < R$. Çıktı: $B(R) \setminus B(n)$ kümesinin, uzunluğu $R$ olan bir eleman içeren bileşenlerinin sayısı $c(n, R)$.

1. $B(R)$ içindeki uzunlukları @alg:wmet-ball ile hesaplayın.
2. Uzunluğu $R$ olan ve henüz bir parçada bulunmayan her eleman için yeni bir parça başlatın. Yenileri olduğu sürece uzunluğu $n + 1, \dots, R$ olan komşuları ekleyin.
:::

$c(n)$, $X \setminus B(n)$ kümesinin sonsuz bileşenlerinin sayısı olsun. O zaman her $R$ için $c(n) \leq c(n, R)$ olur: sonsuz bir bileşende uzunluğu en az $R$ olan bir elemandan $1$'e doğru giden bir en kısa yol, $R$ uzunluğundan geçene kadar bileşenin içinde kalır. Aynı nedenle $c(n, R)$, $R$ ile artmaz. Büyük $R$ için iki sayı eşittir. Her parça, uzunluğu $n + 1$ olan sonlu sayıdaki elemandan birini içerir. Sonlu bir bileşen $R$ uzunluğuna ulaşmaz ve aynı bileşendeki iki eleman, bir $B(R)$ içinde kalan bir yolla birleştirilir. Ama program hangi $R$'nin yeterince büyük olduğunu bilmez. Bu yüzden $c(n, R) = 1$, $B(n)$ dışındaki en çok bir bileşenin sonsuz olduğunu ispatlar; daha büyük bir değer ise hiçbir şey ispatlamaz.

| $c(3, R)$ | $R = 4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 16 | 1 | 1 | 1 | 1 |
| $H(\mathbb{Z})$ | 82 | 24 | 1 | 1 | 1 |
| $BS(1, 2)$ | 36 | 1 | 1 | 1 | 1 |
| $L_2$ | 22 | 20 | 13 | 3 | 1 |
| $\mathbb{Z}/2 * \mathbb{Z}/3$ | 6 | 6 | 6 | 6 | 6 |

@fig:gend-components, küçük $n$ için $c(n)$ sayısını gösteriyor.

::: figure fig:gend-components {fig=g17-gend-components width=0.8}
Beş grup için, yarıçapı $n$ olan yuvarın dışındaki sonsuz bileşenlerin sayısı $c(n)$. $c(n)$'nin ölçeği logaritmiktir. $\mathbb{Z}^2$ ve $L_2$ için bu sayı her zaman $1$'dir.
:::

::: algorithm alg:gend-narrow (Dar kesimler)
Girdi: bir $X$ Cayley çizgesi ve $c(n, R) = c(n) \geq 2$ koşulunu sağlayan $n < R$. Çıktı: bir $k_n$ sayısı.

1. $X \setminus B(n)$ kümesinin sonsuz bileşenlerini boş olmayan iki sınıfa ayırın. $P$ ve $Q$, iki sınıftaki $R$ uzunluklu elemanların kümeleri olsun. $B(R)$ içinde $P$'den $Q$'ya giden ve ortak ayrıtı olmayan yolların en büyük sayısını akışlarla hesaplayın.
2. Bunu bütün ayırmalar için yapın ve $k_n$ en küçük sayı olsun.
:::

$P$'yi bir kaynağa, $Q$'yu bir kuyuya büzün ve her ayrıtın yerine kapasitesi $1$ olan zıt yönlü iki yay koyun. O zaman en büyük akış en küçük kesim teoremi (@thm:flw-max-flow-min-cut ve @thm:flw-integrality), adım 1'deki sayının, $B(R)$ içinde $P$'yi $Q$'dan ayıran ayrıtların en küçük sayısı olduğunu gösterir (bkz. @exr:flw-menger-undirected). Bu teorem D12, *Algoritmalar* cildinin Bölüm 9'undadır. Onu yalnızca bu program kullanır, bu yüzden bölümün geri kalanı D12'den hiçbir şey gerektirmez. $A$, $P$'nin bulunduğu taraf olsun. Uzunluğu $R$'den büyük olan her eleman iki sınıftan birinde bulunur ve birinci sınıftakileri $A$'ya ekleriz. Bu, $X$'in aynı sınıra sahip bir kesimini verir. Demek ki $k \leq k_n$ olur. Tersine, $A$, $X$'in bir kesimi olsun ve $\partial A$'nın her ayrıtının $B(n)$ içinde bir uç noktası bulunsun. O zaman $X \setminus B(n)$ kümesinin her bileşeni bir tarafta kalır, bu yüzden $A$ bir ayırma verir ve $k_n \leq |\partial A|$ olur. Demek ki bütün büyük $n$ için $k_n = k$ olur, ama program yine bunun ne zaman olduğunu bilmez. Program $k \leq k_n$ olduğunu ispatlar. @ex:gend-narrow içinde öbür yarı, ortak ayrıtı olmayan sonsuz yollardan gelmişti.

Program, üreteçleri $1$ ve $2$ olan $\mathbb{Z}$ için $k_n = 3$ bulur. Merdiven için $2$, $F_2$ ve $\mathbb{Z}/2 * \mathbb{Z}/3$ için $1$ bulur. Bir ayrıttan geçen bütün dar kesimler @lem:gend-finitely-many ispatından elde edilir. Arama, ayrıtı siler, uç noktaları arasında bir en kısa yol alır ve yolun her ayrıtını dener.

```go file=examples/G17/ends/ends.go region=cuts
// Cuts returns each set A of vertices with e.U in A and e.V not in A whose
// boundary has k edges and whose two sides are connected.
func (g Graph) Cuts(e Edge, k int) [][]bool {
    var found [][]bool
    removed := map[Edge]bool{e.norm(): true}
    var search func()
    search = func() {
        edges, side := g.path(e.U, e.V, removed)
        if side != nil {
            if len(removed) == k && g.connectedSides(side, e.V, removed) && !contains(found, side) {
                found = append(found, side)
            }
            return
        }
        if len(removed) == k {
            return
        }
        for _, f := range edges {
            removed[f] = true
            search()
            delete(removed, f)
        }
    }
    search()
    return found
}
```

Sonlu bir çizge için liste eksiksizdir. Bir Cayley çizgesinin bir $B(R)$ yuvarında, $R$ büyükse liste $e$'den geçen her dar kesimi içerir, ama yuvarın, $X$'in kesimi olmayan kesimlerini de içerebilir.

## Erişilebilir gruplar

$G$'nin birden fazla ucu varsa @thm:gend-structure-tree içindeki gibi bir ağaç üzerinde etki eder. Köşelerin sabitleyenlerinin de yine birden fazla ucu olabilir ve onları da kesebiliriz. Bu bir yerde sona erer mi? Bölüm 6 bunu parçalanışlarla sorar, biz ise kesimlerle soruyoruz.

::: definition def:gend-accessible (Erişilebilir grup)
$G$ sonlu üreteçli bir grup ve $X$, onun sonlu bir üreteç kümesi için Cayley çizgesi olsun. Aşağıdaki özelliğe sahip bir $n$ sayısı varsa $G$'ye **erişilebilir grup** (accessible group) denir. $X$'in herhangi iki farklı ucu için $|\partial A| \leq n$ olan öyle bir $A$ kesimi vardır ki $A$ iki uçtan birini, $A^*$ ise öbürünü içerir.
:::

Bu, üreteç kümesine bağlı değildir. $S'$ başka bir üreteç kümesi olsun ve $C$, $S'$ elemanlarının eski üreteçlere göre en büyük uzunluğu olsun. Her yeni ayrıtın yerine en çok $C$ eski ayrıttan oluşan bir yol koyarız. Yeni ayrıt $A$'dan çıkıyorsa yolu $\partial A$'nın bir ayrıtını içerir. Her eski ayrıt bu yolların en çok $2C|S'|$ tanesinin üzerindedir. Demek ki $A$'nın yeni sınırında en çok $2C|S'|n$ ayrıt vardır.

En çok iki ucu olan bir grup erişilebilirdir. $F_2$ ve $\mathbb{Z}/2 * \mathbb{Z}/3$, $n = 1$ ile erişilebilirdir. Thomassen ve Woess, $G$'nin ancak ve ancak kesme işlemi duruyorsa erişilebilir olduğunu ispatladı: sonlu sayıda adım, en çok bir ucu olan gruplara götürür [@thomassenwoess1993]. Dunwoody'nin iki teoremini ispatsız olarak ifade ediyoruz.

::: theorem thm:gend-dunwoody (Dunwoody, ispatsız)
1. Her sonlu sunumlu grup erişilebilirdir [@dunwoody1985].
2. Erişilebilir olmayan sonlu üreteçli bir grup vardır [@dunwoody1993].
:::

Demek ki madde 2'deki grubun sonlu bir sunumu yoktur. Her $n$ için bu grubun Cayley çizgesinde, en çok $n$ ayrıtlı hiçbir kesimin ayırmadığı iki uç vardır.

::: pitfall
Bir dar kesim bazı uçları ayırır, ama hepsini ayırmaz. $(\mathbb{Z} \times \mathbb{Z}/2) * \mathbb{Z}/2$ grubunun çizgesi, birer ayrıtla birleştirilmiş merdivenlerden oluşur. Bu çizgenin bir ayrıtlı kesimleri vardır, ama bir merdivenin iki ucunu ayırmak için iki ayrıt gerekir.
:::

::: check chk:gend-computing
1. Program bir grup için $c(5, 9) = 4$ veriyor. $c(5)$ hakkında ve uçların sayısı hakkında ne biliyorsunuz?
2. Bir $(n, R)$ ikilisi için $c(n, R) = 1$ olması neden $G$'nin tek bir ucu olduğunun ispatı değildir?
3. Merdiven için @def:gend-accessible içinde hangi $n$ işe yarar?
:::
