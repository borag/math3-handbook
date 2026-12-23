---
title: Yol sıkıştırma ve log* n sınırı
source: content/D12-algorithms/05-union-find/03-dsu-log-star.md
source_hash: "bc2967ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bulma işlemi bir düğümden köküne kadar bir yolu tırmanır. Tırmanıştan sonra bulma işlemi kökü bilir ve yolun her düğümünü doğrudan kökün altına asabilir. Buna **yol sıkıştırma** (path compression) denir. Bulma işleminin maliyetini en çok iki katına çıkarır ve bu düğümlerden sonra yapılan bulma işlemleri bir adım sürer.

::: algorithm alg:dsu-find (Yol sıkıştırmalı bulma)
Girdi: ayrık küme ormanının bir $x$ elemanı.

1. $r = x$ olsun
2. $p(r) \neq r$ iken: $r = p(r)$ olsun
3. $p(x) \neq r$ iken:
4. $\quad$ $y = p(x)$ olsun, sonra $p(x) = r$, sonra $x = y$ olsun
5. $r$ değerini döndürün
:::

Satır 1 ve 2 köke tırmanır. Satır 3 ve 4 yolu ikinci kez tırmanır ve yoldaki her düğümün ebeveynini kök olarak değiştirir. @fig:dsu-compression içindeki resim, beş düğümlü bir yol üzerindeki etkiyi gösterir. Bulma işlemi Go dilinde şöyledir:

```go file=examples/D12/unionfind/forest.go region=find
root := x
f.Steps++
for f.parent[root] != root { // climb to the root
    root = f.parent[root]
    f.Steps++
}
for f.parent[x] != root { // path compression: hang each node of the path below the root
    next := f.parent[x]
    f.parent[x] = root
    f.Changes++
    x = next
}
return root
```

::: figure fig:dsu-compression {fig=d12-dsu-compression width=0.9}
$x_0$ düğümünde yapılan bir bulma işleminin yol sıkıştırmadan önceki ve sonraki hâli. $x_0, x_1, x_2, x_3, x_4$ yolu $x_4$ köküne tırmanır ve $T_0, \dots, T_3$ alt ağaçları ona asılıdır. Bulma işleminden sonra yolun her düğümü kökün çocuğudur. Düğümlerdeki rank değerleri değişmez.
:::

Yol sıkıştırma ile @sec:dsu-rank içindeki sınır hâlâ geçerlidir, çünkü sıkıştırma rankları değiştirmez. Sınır artık keskin olmaktan çok uzaktır. Açılıştaki resim, $n = 10^6$ için bir bulma işleminin ortalama yolunun 2 düğüm civarında kaldığını gösterir. Bu kısım, J. E. Hopcroft ve J. D. Ullman'ın $O(m \log^{*} n)$ sınırını ispatlar [@hopcroft1973b]. @sec:dsu-alpha kısmı daha iyi olan $O(m \, \alpha(n))$ sınırını ispatlar.

## Yinelenen logaritma

::: definition def:dsu-log-star (Yinelenen logaritma ve kule)
$\log_2^{(i-1)} x > 0$ olduğu sürece $\log_2^{(0)} x = x$ ve $\log_2^{(i)} x = \log_2 \log_2^{(i-1)} x$ olsun. Bir $x \geq 1$ gerçek sayısının **yinelenen logaritma**sı (iterated logarithm) şudur:
$$ \log^{*} x = \min \{ i \geq 0 : \log_2^{(i)} x \le 1 \} . $$
Kule fonksiyonu $t(0) = 1$ ve $j \geq 1$ için $t(j) = 2^{t(j-1)}$ ile tanımlanır.
:::

::: lean def:dsu-log-star
:::

Yinelenen logaritma, $x$'i en çok 1'e indirmek için $\log_2$ fonksiyonunun kaç kez uygulanması gerektiğini sayar. Kule $1, 2, 4, 16, 65\,536, 2^{65536}$ diye başlar ve $t(5)$ sayısının onluk tabanda 19 729 basamağı vardır. İki fonksiyon şu anlamda birbirinin tersidir: ancak ve ancak $x \le t(j)$ ise $\log^{*} x \le j$ olur. Bunu görmek için $j$ üzerinde tümevarım kullanın. $j = 0$ durumu tanımın kendisidir. $x > 1$ için $\log^{*} x = 1 + \log^{*}(\log_2 x)$ olur ve ancak ve ancak $x \le t(j)$ ise $\log_2 x \le t(j - 1)$ olur.

Böylece $17 \le x \le 65\,536$ için $\log^{*} x = 4$, $65\,536 < x \le 2^{65536}$ için $\log^{*} x = 5$ olur. Gözlemlenebilir evrendeki atom sayısı yaklaşık $10^{80} < 2^{266}$ olduğundan, bir bilgisayarın tutabileceği her sayının $\log^{*}$ değeri en çok 5'tir.

## Rank blokları

Hopcroft ve Ullman rankları bloklara böler. $r \geq 1$ için $r$ rankı $B(r) = \log^{*} r$ bloğundadır ve 0 rankı 0 bloğundadır. Yani 0 bloğu $\{0, 1\}$ kümesidir ve $j \geq 1$ için $j$ bloğu $t(j - 1) + 1$'den $t(j)$'ye kadar olan aralıktır. @fig:dsu-rank-blocks ilk beş bloğu gösterir.

::: figure fig:dsu-rank-blocks {fig=d12-dsu-rank-blocks width=0.9}
0'dan 65 536'ya kadar olan ranklar, $\log^{*}$ bloklarına bölünmüş olarak. $j \geq 1$ bloğu $t(j - 1) + 1$'den $t(j)$'ye kadar uzanır ve 2, 3 ve 4 numaralı blokların genişlikleri rankın $\log_2 \log_2$ değerini izler. Her bloğun altında, @lem:dsu-rank-count ile elde edilen düğümlerine ait $n/t(j)$ sınırı ve her düğüme yapılan yüklemelere ait $t(j)$ sınırı vardır.
:::

@prop:dsu-rank-properties gereğince her rank en çok $\log_2 n$ olur. $n \geq 2$ için en büyük blok en çok $\log^{*}(\log_2 n) = \log^{*} n - 1$ olur, yani ranklar en çok $\log^{*} n$ blok kullanır. $j \ge 1$ bloğu, @lem:dsu-rank-count gereğince az sayıda düğüm içerir:
$$ \sum_{r = t(j-1)+1}^{t(j)} \frac{n}{2^r} < \frac{n}{2^{t(j-1)}} = \frac{n}{t(j)} . $$

::: theorem thm:dsu-log-star (Hopcroft ve Ullman) {lean="none: the proof needs the cost of path compression over a sequence of operations, which this library has not stated yet"}
$n \geq 2$ eleman üzerinde ranka göre birleştirme ve yol sıkıştırma kullanın. O zaman $m$ işlem, bulma yollarında en çok $2m(\log^{*} n + 1) + n \log^{*} n$ düğüm ziyaret eder, dolayısıyla $O(m \log^{*} n)$ adıma mal olur.
:::

::: proof
Her işlem en çok iki bulma yapar ve işlemin geri kalanı $O(1)$ adıma mal olur. Yolu $x_0, x_1, \dots, x_s$ olan bir bulma işlemi alın; burada $x_s$ köktür. Yolun her düğümünü ya bulma işlemine ya da düğümün kendisine yükleyin.

$x_s$ kökünü ve çocuğu $x_{s-1}$'i bulma işlemine yükleyin. Ebeveyni $x_{i+1}$ başka bir blokta olan her $x_i$ düğümünü de bulma işlemine yükleyin. @prop:dsu-rank-properties gereğince ranklar yol boyunca artar, bu yüzden blok en çok $\log^{*} n - 1$ kez değişir. Böylece her bulma işleminin en çok $\log^{*} n + 1$ yüklemesi olur ve bütün bulma işlemlerinin en çok $2m(\log^{*} n + 1)$ yüklemesi olur.

Diğer her $x_i$ düğümünü düğümün kendisine yükleyin. Böyle bir düğüm ve ebeveyni kök değildir ve ikisi aynı bloktadır. Yol sıkıştırma, $x_s$ kökünü $x_i$'nin yeni ebeveyni yapar. Eski ebeveyn $x_{i+1}$ kök olmadığından, $x_i$'nin ebeveyninin rankı en az 1 artar.

Şimdi rankı $r$ olan bir $x$ düğümüne yapılan yüklemeleri sayın. $x$ kök olmadığından $r$ sabit kalır. Her yükleme, $\mathrm{rank}(p(x))$ değeri $r$'nin bloğunda olduğunda gelir ve her yükleme $\mathrm{rank}(p(x))$ değerini yükseltir. 0 bloğunda 2 rank vardır, bu yüzden $r$ o blokta ise $x$ en çok 1 yükleme alır. $r$ rankı $j \geq 1$ bloğundaysa blokta $r$'den büyük $t(j)$'den az rank vardır, bu yüzden $x$, $t(j)$'den az yükleme alır.

Yükleme alan düğümler sonunda kök değildir ve ranklarını korurlar. Yukarıdaki toplama göre $j \geq 1$ bloğu bunlardan $n/t(j)$'den azını içerir, bu yüzden hepsi birlikte $n$'den az yükleme alır. 0 bloğu en çok $n$ düğüm içerir ve her birinin en çok 1 yüklemesi vardır. En çok $\log^{*} n$ blok olduğundan düğümler en çok $n \log^{*} n$ yükleme alır. Bulma işlemlerine yapılan yüklemeleri ekleyin ve $n \le m$ olduğunu kullanın.
:::

İspat, işlemlerin sırasını kullanmaz. Yalnızca üç olguya ihtiyaç duyar: ranklar yollar boyunca artar, yüksek ranklı düğümler azdır ve bir düğüme yapılan her yükleme ebeveyninin rankını yükseltir. @sec:dsu-alpha içindeki ispat aynı üç olguyu kullanır, ama ebeveynin rankındaki artışı kuleden çok daha hızlı büyüyen bir fonksiyonla ölçer.

::: check chk:dsu-log-star
1. $\log^{*} 3$, $\log^{*} 16$, $\log^{*} 17$ ve $\log^{*} 10^{9}$ değerlerini hesaplayın.
2. 1, 2, 5 ve 20 rankları hangi bloklardadır?
3. İspatta $x_s$ kökü neden bir düğüme değil de bulma işlemine yüklenir?
:::
