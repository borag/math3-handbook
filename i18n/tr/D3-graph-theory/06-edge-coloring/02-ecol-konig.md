---
title: Kőnig'in doğru boyama teoremi
source: content/D3-graph-theory/06-edge-coloring/02-ecol-konig.md
source_hash: "3400f676"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, $K_{3,3}$ çizgesinin ayrıtlarını üç renkle boyadı (@ex:col-index-examples) ve Bölüm 3, her $k$-düzenli iki parçalı çizgenin ayrıtlarını $k$ mükemmel eşlemeye ayırdı (@thm:fctr-regular-bipartite). D. Kőnig 1916'da her iki parçalı çizge için yalnızca $\Delta$ rengin yettiğini ispatladı [@konig1916]. İki ispat veriyoruz. Birincisi ayrıtları teker teker boyar ve bir algoritmadır. İkincisi düzenli duruma indirger.

## Kısmi boyamalar ve boş renkler

$k$ renkli bir [kısmi ayrıt boyaması]{.idx}, ayrıtlardan bazılarına $\{1, \dots, k\}$ içinden bir renk verir. Ortak ucu olan iki boyalı ayrıt farklı renk alır. Bir $v$ köşesinde, $v$'deki hiçbir boyalı ayrıt bir rengi taşımıyorsa o renk $v$'de *boştur*. $v$'nin derecesi en çok $k$ ise ve $v$'deki bir ayrıtın rengi yoksa, $v$'de en az bir renk boştur.

$\alpha$ ve $\beta$ iki renk olsun. Bu iki renkteki ayrıtlar, her köşenin derecesinin en çok 2 olduğu bir alt çizge oluşturur. Bu yüzden her bileşen, renkleri dönüşümlü olan bir yol ya da bir döngüdür. Bu bileşenler, D1'deki Kempe zincirleridir (@def:col-kempe-chain), şimdi ayrıtlar için. $\beta$ rengi $v$'de boşsa ve $\alpha$ boş değilse, $v$'yi içeren bileşen $v$'nin uç olduğu bir yoldur. Buna *$v$'den çıkan $\alpha\beta$-yolu* diyoruz. Böyle bir yolda $\alpha$ ile $\beta$'nın yerini değiştirmek yine bir kısmi ayrıt boyaması verir. Yolun her iç köşesi her renkten bir ayrıt tutar. İki uç bir rengi kaybeder, öbürünü kazanır. Değişimden sonra $\alpha$, $v$'de boştur.

## Teorem

::: theorem thm:ecol-konig (Kőnig'in ayrıt boyama teoremi) {lean="none: Mathlib has no chromatic index; the swap along alternating paths is long"}
Her iki parçalı $G$ çizgesi için $\chi'(G) = \Delta(G)$ olur.
:::

::: proof
$\chi'(G) \ge \Delta(G)$ alt sınırı @eq:col-index-lower ile verilir. Üst sınır için $\Delta = \Delta(G)$ olsun. Ayrıtları teker teker $1, \dots, \Delta$ renkleriyle boyarız ve kısmi boyamayı uygun tutarız. $uv$ rengi olmayan bir ayrıt olsun. $u$'nun en çok $\Delta - 1$ boyalı ayrıtı vardır, bu yüzden bir $\alpha$ rengi $u$'da boştur. Aynı biçimde bir $\beta$ rengi $v$'de boştur. $\alpha$ rengi $v$'de de boşsa $uv$'ye $\alpha$ rengini verin.

Değilse $P$, $v$'den çıkan $\alpha\beta$-yolu olsun. Ayrıtlarının renkleri $v$'den başlayarak sırayla $\alpha, \beta, \alpha, \dots$ olur. $P = x_0 x_1 \dots x_r$ yazalım ve $x_0 = v$ olsun. $x_i$ köşesi, $i$ çiftse $v$'nin tarafındadır, $i$ tekse $u$'nun tarafındadır. $u = x_i$ ise $i$ tek sayıdır ve $i - 1$ çift olduğundan $x_{i-1} x_i$ ayrıtının rengi $\alpha$'dır. Ama $\alpha$, $u$'da boştur. Demek ki $u$, $P$ üzerinde değildir. $P$ üzerinde $\alpha$ ile $\beta$'nın yerini değiştirin. Şimdi $\alpha$ rengi $v$'de boştur ve $u$'da hâlâ boştur. $uv$'ye $\alpha$ rengini verin.
:::

@fig:ecol-konig bir adımı gösteriyor. İspat, yalnızca her köşedeki renkleri kullandığı için iki parçalı çoklu çizgeler için de işler.

::: figure fig:ecol-konig {fig=d3-ecol-konig width=0.85}
İspatın bir adımı. 1 rengi $u$'da, 2 rengi $v$'de boştur. $v$'den 1 ve 2 renkleriyle çıkan yol $u$'ya ulaşamaz ve değişim 1 rengini $v$'de boş bırakır.
:::

::: algorithm alg:ecol-bipartite (Kőnig'in ayrıt boyaması)
1. her $uv$ ayrıtı için sırayla: $1, \dots, \Delta$ içinden $\alpha$, $u$'da boş bir renk ve $\beta$, $v$'de boş bir renk olsun
2. $\alpha$ rengi $v$'de boş değilse, $v$'den çıkan $\alpha\beta$-yolunda $\alpha$ ile $\beta$'nın yerini değiştirin
3. $uv$'ye $\alpha$ rengini verin
:::

`examples/D3/edgecolor` içinde boyama, `c[u][v]` değerinin $uv$ ayrıtının rengi olduğu, renk yoksa 0 olduğu bir `c` matrisidir. `swapPath` fonksiyonu `v`'den çıkan yolu izler.

```go file=examples/D3/edgecolor/edgecolor.go region=bipartite
u, v := e[0], e[1]
a := freeColor(g, c, u, k) // free at u, since uv has no color yet
b := freeColor(g, c, v, k) // free at v
if !free(g, c, v, a) {
    swapPath(g, c, v, a, b) // the ab-path from v cannot reach u
}
c[u][v], c[v][u] = a, a
```

Bir yolun en çok $n$ köşesi vardır. Her köşe ve her renk için o renkteki ayrıtı veren bir tabloyla bir adım $O(n)$ zaman alır ve algoritmanın tamamı $O(mn)$ zaman alır. Testler en çok 120 köşeli rastgele iki parçalı çizgeleri boyar ve sonucu `Proper` ile kontrol eder.

## Düzenli bir üst çizgeyle ikinci ispat

::: proof
İki parçalı bir $G$ çizgesi için, tarafları $X$ ve $Y$ olmak üzere, $\chi'(G) \le \Delta$ eşitsizliğini ikinci bir yolla ispatlıyoruz. Küçük tarafa yalıtılmış köşeler ekleyin, böylece $|X| = |Y|$ olsun. Her ayrıtın bir ucu $X$'te, bir ucu $Y$'dedir, bu yüzden
$$ \sum_{x \in X} d(x) = m = \sum_{y \in Y} d(y) . $$
$X$'in bir köşesinin derecesinin $\Delta$'dan küçük olduğunu varsayın. O zaman $X$ üzerindeki toplam $\Delta |X|$'ten küçüktür, bu yüzden $Y$ üzerindeki toplam da $\Delta |Y|$'den küçüktür ve $Y$'nin bir köşesinin derecesi $\Delta$'dan küçüktür. Bu iki köşeyi, eski bir ayrıta paralel olabilen yeni bir ayrıtla birleştirin. Her köşenin derecesi $\Delta$ olana kadar tekrarlayın. Sonuç, $G$'yi içeren $\Delta$-düzenli bir iki parçalı çoklu çizge $H$'dir. Çoklu çizgeler için de geçerli olan @thm:fctr-regular-bipartite gereğince $H$'nin ayrıtları $\Delta$ mükemmel eşlemeye ayrılır. Bunların $G$'ye kısıtlamaları, $G$'nin ayrıtlarını örten $\Delta$ eşlemedir.
:::

İkinci ispat Hall teoremini @thm:fctr-regular-bipartite aracılığıyla kullanır. Birinci ispat bir algoritma verir ve eşlemeler üzerine bir teoreme ihtiyaç duymaz. Her ispat yan ürün olarak eşlemeler hakkında bir olgu verir.

::: corollary cor:ecol-regular-bipartite (En büyük dereceli köşelerden geçen bir eşleme) {lean="none: rests on Kőnig's line coloring theorem"}
En az bir ayrıtı olan her iki parçalı $G$ çizgesinin, derecesi $\Delta(G)$ olan bütün köşeleri örten bir eşlemesi vardır. Ayrıtları böyle $\Delta(G)$ eşlemeye ayrılır.
:::

::: proof
@thm:ecol-konig ile ayrıtları $\Delta = \Delta(G)$ renkle boyayın. Derecesi $\Delta$ olan bir köşe, renkleri birbirinden farklı $\Delta$ ayrıtın ucudur, bu yüzden her renk sınıfından bir ayrıtı vardır. Böylece $\Delta$ renk sınıfının her biri, derecesi $\Delta$ olan bütün köşeleri örten bir eşlemedir.
:::

$k$-düzenli bir iki parçalı çizge için sonuç @thm:fctr-regular-bipartite teoremini geri verir: her renk sınıfı bir mükemmel eşlemedir.

::: check chk:ecol-konig
1. @thm:ecol-konig ispatında, $u$'nun derecesi $\Delta$ olabilse de $u$'da neden bir renk boştur?
2. İspat $K_3$ üçgeni için neden başarısız olur? İki parçalılık nerede kullanılıyor?
3. $Q_3$ küpünün ayrıtlarını üç renkle boyayın.
:::
