---
title: Vizing teoremi
source: content/D3-graph-theory/06-edge-coloring/03-ecol-vizing.md
source_hash: "c1e04b02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

V. G. Vizing 1964'te her basit çizgenin $\chi'(G) \le \Delta(G) + 1$ eşitsizliğini sağladığını ispatladı [@vizing1964]. D1 teoremi ifade etmişti (@thm:col-vizing). Biz onu J. Misra ve D. Gries'in 1992 tarihli [@misra1992] argümanıyla ispatlıyoruz. Bu argüman aynı zamanda bir algoritmadır. @sec:ecol-konig içindeki gibi ayrıtları tek tek boyarız, ama şimdi $1, \dots, \Delta + 1$ olmak üzere $\Delta + 1$ renkle. Her köşenin en çok $\Delta$ ayrıtı vardır, bu yüzden her köşede her an boş bir renk bulunur. Zorluk şudur: $u$ köşesindeki boş bir renk ile $v$ köşesindeki boş bir renk aynı olmak zorunda değildir ve Kőnig'in yol argümanı iki taraf olmadan çalışmaz.

## Yelpazeler

::: definition def:ecol-fan (Vizing yelpazesi)
$c$, $G$ çizgesinin kısmi bir ayrıt boyaması olsun ve $uv_0$ renksiz bir ayrıt olsun. $u$ köşesinde bir **Vizing yelpazesi** (Vizing fan), $u$'nun farklı komşularından oluşan bir $v_0, v_1, \dots, v_k$ dizisidir. Bu dizide $1 \le i \le k$ için $uv_i$ ayrıtının bir rengi vardır ve bu renk $v_{i-1}$ köşesinde boştur. Yelpaze, $u$'nun hiçbir komşusu sona eklenemiyorsa *maksimal*dir.
:::

::: lean def:ecol-fan
:::

@fig:ecol-fan, $k = 2$ olan bir yelpazeyi gösteriyor. Maksimal bir yelpaze bulmak kolaydır. $v_0$ ile başlayın. Yelpazede henüz bulunmayan bir $w$ için $uw$ ayrıtının rengi son köşede boşsa, $w$'yi ekleyin. Bunu sürdürün.

::: figure fig:ecol-fan {fig=d3-ecol-fan width=0.5}
$u$ köşesinde bir $v_0, v_1, v_2$ yelpazesi; dört renk ve $\Delta = 3$. $uv_0$ ayrıtı kesik çizgiyle gösterilmiştir: henüz rengi yoktur. Süslü parantezler boş renkleri verir. $uv_1$ ayrıtının 1 rengi $v_0$ köşesinde boştur, $uv_2$ ayrıtının 2 rengi de $v_1$ köşesinde boştur. Yelpaze maksimaldir, çünkü $v_2$ köşesinde boş olan tek renk 1'dir ve $uv_1$ zaten yelpazededir.
:::

Yelpaze, eksik rengi yelpaze boyunca kaydırmamızı sağlar. Her yelpaze ayrıtı bir sonrakinin rengini alır.

::: lemma lem:ecol-fan-rotation (Yelpazenin döndürülmesi) {lean="none: Mathlib has no partial edge colorings and no fans; the proof is long"}
$v_0, \dots, v_k$, $u$ köşesinde bir yelpaze olsun ve $d$, hem $u$ hem de $v_k$ köşesinde boş olan bir renk olsun. $1 \le i \le k$ için $uv_{i-1}$ ayrıtına $uv_i$ ayrıtının eski rengini verin ve $uv_k$ ayrıtına $d$ rengini verin. Sonuç, $uv_0$ ayrıtının bir renge sahip olduğu kısmi bir ayrıt boyamasıdır; başka hiçbir ayrıt renk kazanmaz ya da kaybetmez.
:::

@fig:ecol-rotation bir döndürmeyi gösteriyor. @exr:ecol-rotation lemmayı ispatlamanızı ister: renkleri $u$ köşesinde, $v_0, \dots, v_{k-1}$ köşelerinde ve $v_k$ köşesinde kontrol edin.

::: figure fig:ecol-rotation {fig=d3-ecol-rotation width=0.85}
Bir döndürme. Önce 4 rengi $u$ köşesinde ve $v_2$ köşesinde boştur. Sonra $uv_0$ ayrıtı $uv_1$ ayrıtının eski rengi 1'i, $uv_1$ ayrıtı $uv_2$ ayrıtının eski rengi 2'yi alır ve $uv_2$ ayrıtı 4 rengini alır.
:::

## Teorem

Bir renk $u$ köşesinde ve maksimal bir yelpazenin son köşesinde boşsa, lemma $uv_0$ ayrıtını boyar. Değilse önce bir yol değişimi böyle bir rengi boş yapar.

::: theorem thm:ecol-misra-gries (Misra-Gries adımı) {lean="none: rests on the rotation of fans and the swap along alternating paths; the proof is long"}
$G$, en büyük derecesi $\Delta$ olan bir çizge olsun, $c$, $G$'nin $\Delta + 1$ renkli kısmi bir ayrıt boyaması olsun ve $uv_0$ renksiz bir ayrıt olsun. O zaman, renkli ayrıtları $c$'nin ayrıtları ve $uv_0$ ayrıtı olan, $\Delta + 1$ renkli kısmi bir ayrıt boyaması vardır.
:::

::: proof
$F = v_0, \dots, v_k$, $u$ köşesinde maksimal bir yelpaze olsun. $c_0$, $u$ köşesinde boş bir renk, $d$ de $v_k$ köşesinde boş bir renk olsun. $d$ rengi $u$ köşesinde boşsa, $F$'yi @lem:ecol-fan-rotation ile döndürün.

Şimdi $d$ rengi $u$ köşesinde boş olmasın ve $uw$, $d$ renkli ayrıt olsun. $w$ yelpazede olmasaydı, $d$ rengi $v_k$ köşesinde boş olduğu için $w$ sona eklenebilirdi. Demek ki $0 \le j < k$ olan bir $j$ için $w = v_{j+1}$'dir ve yelpazenin tanımına göre $d$ rengi $v_j$ köşesinde boştur. $P$, $u$ köşesinden başlayan $c_0 d$-yolu olsun. Yol $uv_{j+1}$ ayrıtıyla başlar. $P$ üzerinde $c_0$ ile $d$ renklerinin yerini değiştirin. Artık $d$ rengi $u$ köşesinde boştur.

Bu değişim yalnızca $P$'nin ayrıtlarını ve yalnızca $c_0$ ile $d$ renklerini değiştirir. $u$ köşesinde boş olan $c_0$ rengini taşıyan hiçbir yelpaze ayrıtı yoktur. Bu yüzden değişen tek yelpaze ayrıtı $uv_{j+1}$'dir ve artık $c_0$ rengini taşır. $c_0$ ve $d$ dışındaki bir rengin bir köşede boş olup olmadığı değişmez. $d$ renginin boş olduğu bir köşenin $P$'de en çok bir ayrıtı vardır, yani ya $P$'nin bir ucudur ya da $P$ üzerinde değildir. $P$'nin iki ucu $u$ ve bir başka köşedir. İki durum vardır.

1. $P$'nin öbür ucu $v_j$ değildir. O zaman $d$ rengi $v_j$ köşesinde hâlâ boştur ve ayrıtları renklerini koruduğu için $v_0, \dots, v_j$ hâlâ bir yelpazedir. Bunu @lem:ecol-fan-rotation ile $d$ rengiyle döndürün.
2. $P$'nin öbür ucu $v_j$'dir. O zaman $k \ne j$ olduğu için $v_k$, $P$'nin bir ucu değildir, dolayısıyla $d$ rengi $v_k$ köşesinde hâlâ boştur. $d$ rengi $v_j$ köşesinde boş olduğu için yol $v_j$'ye $c_0$ renkli bir ayrıtla ulaşır. Değişimden sonra bu ayrıt $d$ rengini taşır, yani $c_0$ rengi $v_j$ köşesinde boştur. Böylece $uv_{j+1}$ ayrıtının yeni rengi $c_0$, $v_j$ köşesinde boştur ve $v_0, \dots, v_k$ hâlâ bir yelpazedir. Bunu $d$ rengiyle döndürün.
:::

@fig:ecol-path-swap, $j = 0$ olan 1. durumu gösteriyor: $u$ köşesinden başlayan yol $z$ köşesinde biter, yelpaze $v_0$'a kadar küçülür ve döndürme $uv_0$ ayrıtını $d$ ile boyar.

::: figure fig:ecol-path-swap {fig=d3-ecol-path-swap width=0.85}
@fig:ecol-fan içindeki yelpaze için yol değişimi. $c_0 = 3$ rengi $u$ köşesinde, $d = 1$ rengi $v_2$ köşesinde boştur ama $d$ rengi $u$ köşesinde boş değildir. $u v_1 y z$ yolu üzerindeki değişim $d$ rengini $u$ köşesinde boş yapar. Şimdi $d$ rengi $v_0$ köşesinde boştur ve $uv_0$ ayrıtı 1 rengini alır.
:::

::: theorem thm:ecol-vizing (Vizing teoremi) {lean="none: this library has only the lower bound, not the upper bound of the theorem"}
Her basit $G$ çizgesi için $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$ sağlanır.
:::

::: proof
Alt sınır @eq:col-index-lower ile verilir. Üst sınır için hiç renkli ayrıt olmadan başlayın ve her ayrıt için bir kez @thm:ecol-misra-gries uygulayın.
:::

İspat basit bir çizge ister: yelpaze, $u$'nun farklı komşularını kullanır ve her birine bir ayrıt gider. @sec:ecol-multigraphs, çoklu çizgelerin daha çok renge ihtiyaç duyabileceğini gösterir.

## Algoritma

::: algorithm alg:ecol-misra-gries (Misra-Gries algoritması)
1. her $uv$ ayrıtı için sırayla: $u$ köşesinde maksimal bir $v_0 = v, v_1, \dots, v_k$ yelpazesi kurun
2. $c_0$, $u$ köşesinde boş bir renk ve $d$, $v_k$ köşesinde boş bir renk olsun; $d$ rengi $u$ köşesinde boş değilse, $u$ köşesinden başlayan $c_0 d$-yolu üzerinde $c_0$ ile $d$'nin yerini değiştirin
3. $v_w$, $d$ renginin boş olduğu ve $v_0, \dots, v_w$ dizisinin hâlâ bir yelpaze olduğu ilk yelpaze köşesi olsun
4. $v_0, \dots, v_w$ dizisini döndürün ve $uv_w$ ayrıtına $d$ rengini verin
:::

İspat, 3. adımın her zaman bir köşe bulduğunu gösterir. `examples/D3/edgecolor` içinde program $c_0$ ve $d$ renklerine `a` ve `b` adlarını verir.

```go file=examples/D3/edgecolor/edgecolor.go region=misragries
u := e[0]
fan := []int{e[1]} // a maximal fan at u that starts with the uncolored edge uv
for grown := true; grown; {
    grown = false
    last := fan[len(fan)-1]
    for _, w := range g.Neighbors(u) {
        if x := c[u][w]; x != 0 && free(g, c, last, x) && !contains(fan, w) {
            fan, grown = append(fan, w), true
            break
        }
    }
}
a := freeColor(g, c, u, k)               // free at u
b := freeColor(g, c, fan[len(fan)-1], k) // free at the last vertex of the fan
if !free(g, c, u, b) {
    swapPath(g, c, u, b, a) // now b is free at u
}
w := -1 // the first fan vertex with b free that ends a fan
for i := range fan {
    if i > 0 && !free(g, c, fan[i-1], c[u][fan[i]]) {
        break // the edge colors of the fan were changed by the swap
    }
    if free(g, c, fan[i], b) {
        w = i
        break
    }
}
if w < 0 {
    panic("no fan vertex with the color free") // the proof of Vizing's theorem excludes this
}
for i := 0; i < w; i++ { // rotate: each fan edge takes the color of the next
    x := c[u][fan[i+1]]
    c[u][fan[i]], c[fan[i]][u] = x, x
}
c[u][fan[w]], c[fan[w]][u] = b, b
```

Bir yelpazenin en çok $\Delta$ köşesi, bir yolun en çok $n$ köşesi vardır. Misra ve Gries, uygun tablolarla bir adımın $O(n)$ sürede yapılabileceğini gösterdi, bu yüzden algoritma $O(mn)$ sürede çalışır. Testler `MisraGries` fonksiyonunu en çok 200 köşeli 60 rastgele çizgede, Petersen çizgesinde, $K_9$, $K_{10}$ ve $Q_5$ küpünde çalıştırır. Her seferinde `Proper`, sonucun $\Delta + 1$ renkli bir ayrıt boyaması olduğunu kontrol eder.

Algoritma, $\Delta$ rengin yetip yetmediğine karar vermez. İki parçalı bir çizgede $\Delta + 1$ renk kullanabilir; oysa @alg:ecol-bipartite $\Delta$ renk kullanır. @sec:ecol-classes, bu kararın zor olduğunu gösterir.

::: check chk:ecol-vizing
1. @fig:ecol-fan içinde $v_2$ köşesi neden bir yelpazede $v_0$'dan sonraki ilk köşe olamaz?
2. @thm:ecol-misra-gries ispatında, $u$ köşesinden başlayan $c_0 d$-yolu neden $d$ renkli bir ayrıtla başlar?
3. @alg:ecol-misra-gries algoritmasını iki ayrıtlı $P_3$ yolunda ve $K_3$ çizgesinde elle çalıştırın.
:::
