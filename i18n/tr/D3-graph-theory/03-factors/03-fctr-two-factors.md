---
title: 2-faktörler
source: content/D3-graph-theory/03-factors/03-fctr-two-factors.md
source_hash: "9a05bb05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çift dereceli bir düzenli çizgenin köşe sayısı tek sayı olabilir ve o zaman çizgenin 1-faktörü yoktur. 2-faktör için böyle bir engel yoktur. Petersen, çift dereceli her düzenli çizgenin bir 2-faktörü olduğunu ispatladı. Onun fikri Euler devrelerini Kőnig teoremiyle birleştirir.

## Petersen'in 2-faktör teoremi

::: theorem thm:fctr-petersen-two-factor (Petersen'in 2-faktör teoremi) {lean="none: needs Euler tours and Kőnig's theorem on regular bipartite graphs; the proof is long"}
$k \ge 1$ olsun. Her $2k$-düzenli çizgenin bir 2-faktörü vardır.
:::

::: proof
$G$'nin her köşesinin derecesi çifttir, bu yüzden @thm:euler-trail gereğince $G$'nin her bileşeninin bir Euler devresi vardır. Bu devreler boyunca yürüyün ve her ayrıtı yürüyüşün yönünde yönlendirin. Bir köşeden her geçiş köşeye bir kez girer ve köşeden bir kez çıkar; devre kapalı olduğu için bu, başlangıç köşesinde de geçerlidir. Böylece her köşeden $k$ yay çıkar ve her köşeye $k$ yay girer.

Her $v$ köşesinin iki kopyası $v^+$ ve $v^-$ olacak biçimde iki parçalı bir $H$ çizgesi kurun. $u$'dan $v$'ye giden her yay için $u^+$ ile $v^-$'yi birleştirin. $H$'nin her köşesinin derecesi $k$'dir, bu yüzden @cor:match-regular gereğince $H$'nin bir $N$ mükemmel eşlemesi vardır.

Her $u$ köşesi için $N$ eşlemesi bir $u^+ v^-$ ayrıtı ve bir $w^+ u^-$ ayrıtı içerir. Bunlar, $u$'dan çıkan bir $u v$ yayından ve $u$'ya giren bir $w u$ yayından gelir. Bunlar $G$'nin farklı ayrıtlarıdır: aynı ayrıt olsalardı $v = w$ olurdu ve $uv$ ayrıtı her yönde bir tane olmak üzere iki yay taşırdı. Bu yüzden $G$'nin $N$'den gelen ayrıtlarıyla her köşenin derecesi tam olarak 2 olur. Bu ayrıtlar bir 2-faktör oluşturur.
:::

@fig:fctr-euler-split içindeki resim ispatı sekizyüzlü üzerinde izliyor, @fig:fctr-two-factor içindeki resim ise sonucu gösteriyor.

::: figure fig:fctr-euler-split {fig=d3-fctr-euler-split width=0.8}
Solda: 4-düzenli bir çizge olan sekizyüzlü ve oklarla gösterilen $0\,1\,3\,5\,1\,2\,3\,4\,5\,0\,2\,4\,0$ Euler devresi. Sağda: $u$'dan $v$'ye giden her ok için bir $u^+ v^-$ ayrıtı olan $H$ çizgesi. $H$ 2-düzenlidir ve kalın ayrıtlar onun bir mükemmel eşlemesini oluşturur.
:::

::: figure fig:fctr-two-factor {fig=d3-fctr-two-factor width=0.4}
@fig:fctr-euler-split içindeki mükemmel eşleme $0 \to 2 \to 4 \to 0$ ve $1 \to 3 \to 5 \to 1$ oklarını verir, bu yüzden 2-faktör iki üçgendir (düz çizgi). Öbür ayrıtlar $0\,1\,2\,3\,4\,5$ altıgenini (kesikli çizgi), yani ikinci bir 2-faktörü oluşturur.
:::

::: corollary cor:fctr-two-factorable (Çift dereceli düzenli çizgeler) {lean="none: rests on Petersen's 2-factor theorem"}
$k \ge 1$ için her $2k$-düzenli çizge 2-faktörize edilebilir.
:::

::: proof
$k$ üzerinden tümevarım. @thm:fctr-petersen-two-factor gereğince bir $F$ 2-faktörü alın. O zaman $G - F$, $2(k - 1)$-düzenlidir. $k = 1$ için hiç ayrıtı yoktur. $k \ge 2$ için tümevarımla 2-faktörize edilebilir ve $F$ faktörizasyonu tamamlar.
:::

## Algoritma

İspat bir algoritmadır ve kod D1'in iki programını yeniden kullanır.

::: algorithm alg:fctr-two-factor (Bir Euler devresinden 2-faktör)
1. @alg:hierholzer ile her bileşenin bir Euler devresini bulun
2. bir devrenin $u$'dan $v$'ye giden her adımı için iki parçalı bir $H$ çizgesine $u^+ v^-$ ayrıtını ekleyin
3. @alg:bipartite-matching ile $H$'nin bir $N$ mükemmel eşlemesini bulun
4. $G$'nin $u^+ v^- \in N$ koşulunu sağlayan $uv$ ayrıtlarını döndürün
:::

Bu, `examples/D3/factors` içindeki `TwoFactor` fonksiyonudur. $H$'nin sol parçası $u^+$ köşelerini, sağ parçası $v^-$ köşelerini tutar.

```go file=examples/D3/factors/factors.go region=twofactor
n := g.N()
b := matching.Graph{L: n, R: n, Adj: make([][]int, n)}
for _, comp := range components(g) {
    local := make(map[int]int, len(comp)) // the number of each vertex inside its component
    for i, v := range comp {
        local[v] = i
    }
    var edges [][2]int
    for _, e := range g.Edges() {
        if i, ok := local[e[0]]; ok {
            edges = append(edges, [2]int{i, local[e[1]]})
        }
    }
    walk := euler.Circuit(len(comp), edges)
    for s := 0; s+1 < len(walk); s++ { // the step u -> v of the circuit
        u, v := comp[walk[s]], comp[walk[s+1]]
        b.Adj[u] = append(b.Adj[u], v)
    }
}
matchL, _, _ := matching.Max(b)
factor := make([][2]int, n)
for u, v := range matchL {
    factor[u] = [2]int{u, v} // u leaves by the edge uv
}
return factor
```

D1'deki sonuçlara göre Euler devresi ve iki parçalı eşleme en çok $nm$ ile orantılı sürede bulunur. `TwoFactorization` fonksiyonu, @cor:fctr-two-factorable içindeki gibi, `TwoFactor` fonksiyonunu $k$ kez çağırır ve her faktörü çıkarır. Test, rastgele Hamilton döngülerinin birleşimi olarak 300 rastgele $2k$-düzenli çizge kurar; bunların bazıları iki bileşenlidir. Faktörlerin 2-düzenli olduğunu ve ayrıtları bölüntülediğini kontrol eder.

## Hamilton ayrışımları

En iyi 2-faktörizasyon yalnızca Hamilton döngülerini kullanır.

::: definition def:fctr-hamiltonian-decomposition (Hamilton ayrışımı)
Bir çizgenin **Hamilton ayrışımı** (Hamiltonian decomposition), her 2-faktörün bir Hamilton döngüsü olduğu bir 2-faktörizasyondur.
:::

::: lean def:fctr-hamiltonian-decomposition
:::

$K_{2k+1}$ tam çizgesi $2k$-düzenlidir ve Walecki 1880'lerde onun bir Hamilton ayrışımını buldu. $2k$ köşeyi bir çemberin üzerine, bir $\infty$ köşesini de merkeze yerleştirin. Çemberin içinden geçen paralel kirişlerden oluşan ve $\infty$ üzerinden kapanan bir zikzak bir Hamilton döngüsüdür. @fig:fctr-walecki içindeki gibi, bu döngünün $k$ dönmüş hâli her ayrıtı bir kez kullanır.

::: figure fig:fctr-walecki {fig=d3-fctr-walecki width=0.85}
$K_7$'nin Walecki ayrışımıyla üç Hamilton döngüsüne ayrılışı; 6 köşesi $\infty$ yerine geçer. $i$. döngü 6'dan $i$'ye gider, altıgenin içinde paralel kirişler boyunca zikzak çizerek $i + 3$'e varır ve 6'ya döner. 6 köşesi merkezin biraz dışındadır, böylece hiçbir çap ondan geçmez.
:::

::: theorem thm:fctr-walecki (Walecki) {lean="none: Mathlib has no Hamiltonian decompositions; the explicit construction is long"}
Her $k \ge 1$ için $K_{2k+1}$ tam çizgesinin bir Hamilton ayrışımı vardır.
:::

::: proof
$\infty$ köşesini ve $0, 1, \dots, 2k - 1$ köşelerini alın, aritmetiği $2k$ modülünde yapın. $i = 0, \dots, k - 1$ için $P_i$ şu yol olsun:
$$ i,\ i + 1,\ i - 1,\ i + 2,\ i - 2,\ \dots,\ i - (k - 1),\ i + k . $$
Bu yol, $0 \le j \le k$ için $i + j$ köşelerinden ve $1 \le j \le k - 1$ için $i - j$ köşelerinden geçer. Bunlar $2k$ modülünde $2k$ farklı sayıdır, bu yüzden $P_i$, $0, \dots, 2k - 1$ köşeleri üzerinde uçları $i$ ve $i + k$ olan bir Hamilton yoludur. Ayrıtları, toplamı $2i$ olan $\{i + j, i - j\}$ ayrıtları ile toplamı $2i + 1$ olan $\{i - j, i + j + 1\}$ ayrıtlarıdır. $P_i$'nin $\infty i$ ve $\infty (i + k)$ ayrıtlarıyla kapatılmasından elde edilen Hamilton döngüsüne $C_i$ diyelim.

$a, b \ne \infty$ olan bir $ab$ ayrıtı $P_i$ içinde yalnızca $a + b \equiv 2i$ ya da $a + b \equiv 2i + 1$ ise bulunur. $i = 0, \dots, k - 1$ için $\{2i, 2i + 1\}$ ikilileri ayrıktır, bu yüzden hiçbir ayrıt iki yolda birden bulunmaz. Bir $\infty a$ ayrıtı $C_i$ içinde yalnızca $a \equiv i$ ya da $a \equiv i + k$ ise bulunur ve bu yalnızca bir $i$ için geçerlidir. Demek ki döngülerin ortak ayrıtı yoktur. Toplam $k(2k + 1)$ ayrıtları vardır ve bu, $K_{2k+1}$'in ayrıt sayısıdır. Böylece döngüler ayrıtları bölüntüler.
:::

Toplamı $a + b$ aynı olan kirişler çizimde paraleldir ve bu, @fig:fctr-walecki içindeki zikzakları açıklar.

::: algorithm alg:fctr-walecki (Walecki yapısı)
1. köşeleri $0, 1, \dots, 2k$ diye numaralayın, $2k$ köşesi $\infty$ yerine geçsin
2. $i = 0, \dots, k - 1$ için $2k,\ i,\ i + 1,\ i - 1,\ \dots,\ i + k$ döngüsünü döndürün; öbür köşeler $2k$ modülünde alınır
:::

```go file=examples/D3/factors/factors.go region=walecki
m := 2 * k
cycles := make([][]int, k)
for i := 0; i < k; i++ {
    c := []int{m, i} // the extra vertex, then the zigzag from i
    for j := 1; j < k; j++ {
        c = append(c, (i+j)%m, (i-j+m)%m)
    }
    cycles[i] = append(c, (i+k)%m)
}
return cycles
```

Test, $k = 1, \dots, 15$ için her döngünün Hamilton döngüsü olduğunu ve döngülerin her ayrıtı bir kez kullandığını kontrol eder. D1'deki turnuva programını da $K_2, K_4, \dots, K_{20}$ için aynı biçimde kontrol eder.

::: check chk:fctr-two-factors
1. @fig:fctr-euler-split içinde $H$'nin başka bir mükemmel eşlemesini bulun. Bu eşleme hangi 2-faktörü verir?
2. $k = 1$ olsun, yani $G$ ayrık döngülerin birleşimi olsun. İspattaki $H$ çizgesi nedir ve ispat hangi 2-faktörü döndürür?
3. $k = 3$ için Walecki yapısının $C_1$ döngüsünü yazın ve onu @fig:fctr-walecki ile karşılaştırın.
:::
