---
title: Bilgisayarda çizgeler
source: content/D1-discrete-mathematics/09-graphs/07-adjacency.md
source_hash: "f739b1d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonraki beş bölümün algoritmaları bir çizgeyi okur, bir köşenin komşularına bakar ve iki köşenin komşu olup olmadığını sorar. Bu kısım, bir çizgeyi saklamanın iki yolunu verir ve maliyetlerini karşılaştırır. Sonra Bölüm 9 ile 14 arasındaki programların ortak kullandığı çizge tipini verir.

## Listeler ve tablolar

Köşeleri bir programın yaptığı gibi $0, 1, \dots, n - 1$ diye numaralandırırız. Çizgeyi saklamanın ilk yolu, her köşe için komşularının listesini tutar.

::: definition def:adjacency-list (Komşuluk listeleri)
Bir $v$ köşesinin **komşuluk listesi** (adjacency list), $v$'nin komşularının herhangi bir sırayla yazıldığı listedir. Her köşe için böyle bir liste varsa çizge komşuluk listeleriyle saklanmış olur.
:::

::: lean def:adjacency-list
:::

Her $uv$ ayrıtı iki kez görünür: bir kez $u$'nun listesinde, bir kez $v$'nin listesinde. @thm:handshake gereğince listeler birlikte $\sum_v \deg v = 2m$ eleman tutar. İkinci yol, $n$ satırlı ve $n$ sütunlu bir tablodur. $uv$ bir ayrıtsa $u$ satırı ve $v$ sütunundaki yere 1, değilse 0 yazılır. Buna [komşuluk tablosu]{.idx} diyoruz. $uv$ ve $vu$ aynı ayrıt olduğu için tablo simetriktir, ilmek olmadığı için köşegenindeki elemanlar 0'dır. $v$ satırının toplamı $\deg v$'dir. @fig:adjacency içindeki resim, @ex:graph-small örneğindeki çizge için iki yolu da gösterir.

::: figure fig:adjacency {fig=d1-adjacency width=1.0}
Solda: 1'den 5'e kadar köşeleri ve $12$, $13$, $23$, $34$, $45$ ayrıtları olan çizge. Ortada: komşuluk listeleri. Sağda: komşuluk tablosu, her 1 için renkli bir hücreyle. $2, 2, 3, 2, 1$ satır toplamları hem dereceler hem de listelerin uzunluklarıdır.
:::

İki yolun bellek ve zaman maliyetleri farklıdır. Aşağıdaki tablo, $n$ köşeli ve $m$ ayrıtlı bir çizge için adımları sayar.

| İş | Komşuluk listeleri | Komşuluk tablosu |
|---|---|---|
| bellek | $n + 2m$ | $n^2$ |
| $uv$ bir ayrıt mı? | en çok $\deg u$ adım | 1 adım |
| $v$'nin komşularını listelemek | $\deg v$ adım | $n$ adım |
| bütün ayrıtları gezmek | $n + 2m$ adım | $n^2$ adım |

Uygulamada karşılaştığımız çizgeler çoğu zaman [seyrek]{.idx} olur: $m$, $n^2$'den çok küçüktür. Bir milyon kavşağı olan bir ülkenin yol haritasında yaklaşık iki üç milyon yol vardır, çünkü bir kavşakta az sayıda yol buluşur. Listeleri birkaç milyon eleman tutar, tablosu ise $10^{12}$ eleman tutardı. Bölüm 10 ile 12 arasındaki algoritmalar her köşeyi ve her ayrıtı sabit sayıda kez ziyaret eder, bu yüzden listelerle $n + m$ ile orantılı sürede çalışırlar. Tablo, $m$'nin $\binom{n}{2}$'ye yakın olduğu [yoğun]{.idx} bir çizge için ve çok sayıda “$uv$ bir ayrıt mı?” sorusu soran bir program için daha iyidir.

## Çizge tipi

Bölüm 9 ile 14 arasındaki programlar, `examples/D1/graphs` içindeki tek bir çizge tipini ortak kullanır. Bu tip komşuluk listelerini ve ayrıt sayısını saklar. `AddEdge` fonksiyonu bir ilmeği, zaten var olan bir ayrıtı ve var olmayan bir köşeyi reddeder. Böylece bir `Graph` her zaman bir basit çizgedir.

```go file=examples/D1/graphs/graphs.go region=type
// Graph is a simple graph: no loops and no multiple edges.
type Graph struct {
    adj [][]int // adj[v] lists the neighbours of v
    m   int     // the number of edges
}

// New returns the graph with the vertices 0, ..., n-1 and no edges.
func New(n int) *Graph {
    return &Graph{adj: make([][]int, n)}
}

// AddEdge adds the edge {u, v}. It refuses a loop, an edge that is already
// there and a vertex that does not exist, so the graph stays simple.
func (g *Graph) AddEdge(u, v int) error {
    switch {
    case u < 0 || v < 0 || u >= len(g.adj) || v >= len(g.adj):
        return fmt.Errorf("edge %d %d: no such vertex", u, v)
    case u == v:
        return fmt.Errorf("edge %d %d: a loop", u, v)
    case g.HasEdge(u, v):
        return fmt.Errorf("edge %d %d: already there", u, v)
    }
    g.adj[u] = append(g.adj[u], v) // the edge goes in both lists
    g.adj[v] = append(g.adj[v], u)
    g.m++
    return nil
}

```

Ayrıtın zaten var olup olmadığını sınamak en çok $\deg u$ adım sürer. Bu, bu kitabın çizgeleri için yeterince hızlıdır. Bir çizge, düz bir biçimdeki metin dosyasından gelir. İlk satır $n$'yi verir, sonraki her satır bir ayrıtı iki sayı olarak verir. `#` ile başlayan satır bir yorumdur. $0, 1, 2$ yolu, `3`, `0 1` ve `1 2` olmak üzere üç satırdan oluşan dosyadır.

::: algorithm alg:graph-type (Bir çizgeyi okuyun)
1. boş olmayan ve yorum olmayan ilk satırı okuyun; bu satır $n$'yi verir
2. $n$ tane boş komşuluk listesi oluşturun
3. boş olmayan ve yorum olmayan sonraki her satır için:
4. $\quad$ $u$ ve $v$ olmak üzere iki sayı okuyun
5. $\quad$ $u$ ya da $v$, $\{0, \dots, n - 1\}$ kümesinde değilse ya da $u = v$ ise ya da $uv$ zaten bir ayrıtsa hatayla durun
6. $\quad$ $v$'yi $u$'nun listesine, $u$'yu $v$'nin listesine ekleyin
:::

::: lean alg:graph-type
:::

`Read` fonksiyonu bu adımları izler. Paket ayrıca @sec:special-graphs içindeki çizgeleri, tümleyeni, üretilmiş alt çizgeleri ve komşuluk tablosunu oluşturur. `String` ise bir çizgeyi metin biçiminde yazar.

::: pitfall pit:graph-zero-based (Köşe numaraları 0'dan başlar)
Bu kitabın metni köşeleri $1, \dots, n$ diye adlandırır, programlar ise $0, \dots, n - 1$ diye. Kitaptaki bir çizgeyi dosyaya yazarken her addan 1 çıkarın. $n$ adını kullanan bir dosya “no such vertex” hatasını verir.
:::

::: check chk:graph-adjacency
1. Köşeleri bu sırayla $1, 2, 3, 4$ olan $C_4$ döngü çizgesinin komşuluk listelerini ve komşuluk tablosunu yazın.
2. Bir çizgenin 1000 köşesi ve 3000 ayrıtı var. Komşuluk listeleri birlikte kaç eleman tutar, komşuluk tablosunun kaç hücresi vardır?
3. Ayrıt sayısını komşuluk tablosundan nasıl okuyabilirsiniz?
:::

## Tablonun kuvvetleri {#sec:graph-walks-link link=A1}

Bu kısım A1'deki matrisleri kullanır. Bir çizgenin komşuluk tablosu onun [[adjacency-matrix|komşuluk matrisi]] $A$'dır ve $A$'nın kendisiyle [[matrix-product|matris çarpımı]] çizgede sayma yapar. $A^2$'nin $(u, v)$ elemanı şudur:
$$ (A^2)_{uv} = \sum_{w} a_{uw} a_{wv} , $$
burada $w$ için terim, $w$ hem $u$ hem $v$ ile komşuysa 1, değilse 0'dır. Yani $(A^2)_{uv}$, $u$ ile $v$'nin ortak komşularının sayısıdır. $u = v$ için bu, $v$'nin komşu sayısıdır, yani $\deg v$'dir.

Daha genel olarak, $k$ uzunluğunda bir [yürüyüş]{.idx}, listedeki ardışık herhangi iki köşenin komşu olduğu bir $v_0, v_1, \dots, v_k$ köşe listesidir. A1, $(A^k)_{uv}$'nin $u$'dan $v$'ye $k$ uzunluğundaki yürüyüşlerin sayısı olduğunu ispatlar, Bölüm 10 ise yürüyüşleri matris kullanmadan inceler. $v$'den yine $v$'ye giden 3 uzunluğundaki bir yürüyüş, $v$'den geçen bir üçgenin iki yönünden biriyle dolaşılmasıdır. Yani $(A^3)_{vv}$, $v$'deki üçgen sayısının iki katıdır. Her üçgenin üç köşesi olduğundan, $A^3$'ün köşegeninin toplamı üçgen sayısının $6$ katıdır. @fig:adjacency içindeki çizge için şunu buluruz:
$$ A^2 = \begin{bmatrix} 2 & 1 & 1 & 1 & 0 \\ 1 & 2 & 1 & 1 & 0 \\ 1 & 1 & 3 & 0 & 1 \\ 1 & 1 & 0 & 2 & 0 \\ 0 & 0 & 1 & 0 & 1 \end{bmatrix} , $$
köşegende de dereceler bulunur. $A^3$'ün köşegeni $(2, 2, 2, 0, 0)$'dır ve toplamı $6$'dır; bu da tek üçgen olan $\{1, 2, 3\}$ içindir.
