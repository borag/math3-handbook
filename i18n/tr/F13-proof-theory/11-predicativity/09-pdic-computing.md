---
title: "Kodlarla ve ağaçlarla hesaplama"
source: content/F13-proof-theory/11-predicativity/09-pdic-computing.md
source_hash: "40429f05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her boyutta kaç kod vardır ve bunlar hangi sırada durur? Bütün terim listelerini üreten ve onlardan kod olanları tutan bir program şu tabloyu verir.

| boyut | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| kodlar | 1 | 1 | 3 | 9 | 32 | 117 | 463 |

Boyutu en çok 3 olan 14 kod, @alg:pdic-compare ile sıralanmış olarak, şunlardır:
$$ \begin{gathered} 0, \; 1, \; 2, \; 3, \; \omega, \; \omega + 1, \; \omega^2, \; \omega^{\omega}, \\ \varepsilon_0, \; \varepsilon_0 + 1, \; \varepsilon_1, \; \varphi_2(0), \; \varphi_{\omega}(0), \; \varphi_{\varepsilon_0}(0) . \end{gathered} $$
Boyut, sıralamadaki yer hakkında az şey söyler. Son kodda üç $\varphi$ işareti vardır ve bu kod, bütün indisleri sonlu olan her koddan büyüktür. Testler, boyutu 6'ya kadar olan 626 kodun hepsini sıralar ve her ikiliyi sıralı listeyle yeniden karşılaştırır.

Ağaçlar için ana soru, $S$'nin $T$'ye gömülebilir olup olmadığıdır. Düğümlerin bütün dönüşümlerini denemek çok uzun sürer, ama @lem:pdic-embedding-children hızlı bir yol verir.

::: algorithm alg:pdic-embedding (S, T'ye gömülebilir mi?) {lean="none: Mathlib does not have the theorem of Kruskal"}
Girdi: köklü sonlu $S$ ve $T$ ağaçları. Çıktı: evet ya da hayır.

1. $S$'nin düğümlerini ve $T$'nin düğümlerini, her düğüm çocuklarından sonra gelecek biçimde numaralayın.
2. $S$'nin bir $x$ düğümü ile $T$'nin bir $y$ düğümünden oluşan bütün ikilileri bu sırayla ele alın ve $E(x, y)$'yi doldurun. $y$'nin, $E(x, d)$'si evet olan bir $d$ çocuğu varsa ya da $x$'in $c$ çocukları, $E(c, d)$ evet olacak biçimde $y$'nin farklı $d$ çocuklarına gidebiliyorsa *evettir*. Değilse *hayırdır*.
3. İki kökteki $E$'yi döndürün.
:::

Lemma gereğince $E(x, y)$, $x$'teki alt ağacın $y$'deki alt ağaca gömülebilir olup olmadığını söyler. Adım 2'nin ikinci yarısı, her konuğun yalnızca bazı yerleri beğendiği durumda konukları yerlere oturtma problemidir. Konuklar tek tek oturtulur. Bir konuk yerini dolu bulursa öbür konuk boş bir yere taşınmaya çalışılır ve bu böyle sürer. Bunu `match` fonksiyonu yapar. Adım sayısı yalnızca düğüm sayısının bir kuvveti gibi büyür.

```go file=examples/F13/trees/trees.go region=embeds
// Embeds tells if s embeds in t (alg:pdic-embedding). It fills a table for all
// pairs of nodes x of s and y of t, from the leaves up:
// table[x][y] says if the subtree at x embeds in the subtree at y.
func Embeds(s, t Tree) bool {
    var a, b numbered
    rootS, rootT := a.add(s), b.add(t)
    table := make([][]bool, len(a))
    for x := range a {
        table[x] = make([]bool, len(b))
        for y := range b {
            inChild := slices.ContainsFunc(b[y], func(d int) bool { return table[x][d] })
            table[x][y] = inChild || match(a[x], b[y], table)
        }
    }
    return table[rootS][rootT]
}
```

Program bunu, en çok 6 düğümlü ağaçların bütün ikilileri için, bir gömmenin tanımıyla karşılaştırır. @thm:pdic-kruskal-gamma teoremini de küçük ağaçlar için kontrol eder. En çok 7 düğümlü 85 ağaç arasında, birincisi ikincisine gömülebilen 941 ikili vardır ve hiçbir ikilide birinci ordinal daha büyük değildir. Boyutu 4'e kadar olan 46 kodun hepsi ağaçlarından geri elde edilir. Böyle testler bir programdaki ya da bir tanımdaki hataları bulur. Bir ispat değildirler.

::: check chk:pdic-computing

1. 14 koddan hangileri $\varphi_0$'ın sabit noktasıdır?
2. $S$'nin *ve* $T$'nin düğümleri neden çocuklar önce gelecek biçimde numaralanmalıdır?
3. $x$'in her çocuğu $y$'nin ilk boş çocuğunu alır ve hiç yer değiştirmezse yanlış bir cevabın çıktığı, her biri dört düğümlü iki ağaç bulun.
:::
