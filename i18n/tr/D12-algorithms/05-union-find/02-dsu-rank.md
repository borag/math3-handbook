---
title: Ormanlar ve ranka göre birleştirme
source: content/D12-algorithms/05-union-find/02-dsu-rank.md
source_hash: "c1dc8bc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, her kümeyi köklü bir ağaç olarak tuttu (@alg:union-find). Her $x$ elemanı bir ebeveyn $p(x)$ saklar ve bir ağacın kökü $r$ için $p(r) = r$ olur. Kök, temsilcidir. $\mathrm{MakeSet}(x)$, $p(x) = x$ yapar. $\mathrm{Find}(x)$, $x$'ten başlayarak ebeveynleri izler ve köke çıkar. $\mathrm{Union}(x, y)$ iki kökü bulur ve birini ötekinin çocuğu yapar. Tek bir işaretçinin bu değişimine bağlama denir. Ağaçlar birlikte bir ormandır ve bir bulma işleminin maliyeti, yolundaki her düğüm için bir adımdır.

Dikkatsiz yapılan bir bağlama bir yol oluşturabilir. $k = 1, \dots, n - 1$ için $\{1, \dots, k\}$ kümesinin kökünü $k + 1$'in altına bağlayın. Ağaç, $n$ düğümlü bir yol olur. O zaman 1 düğümünde bir bulma işlemi $n$ adım tutar. D1 küçük ağacı büyük olanın altına astı (@prop:tree-union-size). Bu kısım aynı etkiyi veren farklı bir ölçü olan rankı kullanır, çünkü rank, @sec:dsu-log-star içindeki yol sıkıştırma altında daha iyi davranır.

## Ranka göre birleştirme

::: definition def:dsu-rank (Rank ve ranka göre birleştirme)
Ayrık küme ormanının her $x$ düğümünün bir tam sayı $\mathrm{rank}(x)$ değeri vardır. $\mathrm{MakeSet}(x)$, $\mathrm{rank}(x) = 0$ yapar. İki kök $r$ ve $s$ için **ranka göre birleştirme** (union by rank) ile yapılan bir bağlama, rankı küçük olan kökü öbür kökün çocuğu yapar. $\mathrm{rank}(r) = \mathrm{rank}(s)$ ise $s$'yi $r$'nin çocuğu yapar ve $\mathrm{rank}(r)$'ye 1 ekler.
:::

::: lean def:dsu-rank
:::

Yol sıkıştırma olmadan, bir düğümün rankı alt ağacının yüksekliğidir. Yol sıkıştırma yükseklikleri düşürür ama rankları değiştirmez, bu yüzden sonradan rank yalnızca yüksekliğin bir üst sınırıdır.

::: algorithm alg:dsu-union (Ranka göre birleştirme)
Girdi: ayrık küme ormanının iki elemanı $x$ ve $y$.

1. $r = \mathrm{Find}(x)$ ve $s = \mathrm{Find}(y)$ olsun
2. eğer $r = s$ ise: döndürün
3. eğer $\mathrm{rank}(r) < \mathrm{rank}(s)$ ise: $r$ ile $s$'nin yerini değiştirin
4. $p(s) = r$ olsun
5. eğer $\mathrm{rank}(r) = \mathrm{rank}(s)$ ise: $\mathrm{rank}(r)$'ye 1 ekleyin
:::

Birleştirme işlemi Go ile şöyle yazılır. Orman, ebeveynleri ve rankları uzunluğu $n$ olan iki dizide tutar:

```go file=examples/D12/unionfind/forest.go region=union
r, s := f.Find(x), f.Find(y)
if r == s {
    return false
}
if f.rank[r] < f.rank[s] { // the root of smaller rank goes below the other
    r, s = s, r
}
f.parent[s] = r
if f.rank[r] == f.rank[s] {
    f.rank[r]++
}
```

@fig:dsu-forest içindeki resim iki bağlamayı gösterir. Rankları farklı iki kökün bağlanması hiçbir rankı değiştirmez, rankları eşit iki kökün bağlanması ise yeni kökün rankını 1 artırır.

::: figure fig:dsu-forest {fig=d12-dsu-forest width=0.9}
Ranka göre yapılan iki birleştirmeden önce ve sonra bir orman. Her düğümdeki sayı onun rankıdır, kökler gölgelidir ve iki yeni bağlama renklidir. Rankı 1 olan kök, rankı 2 olan kökün altına gider ve hiçbir rank değişmez. Rankı 0 olan iki kök, kökünün rankı 1 olduğu bir ağaç oluşturur.
:::

## Rankların özellikleri

::: proposition prop:dsu-rank-properties (Rankların özellikleri)
$n$ eleman üzerinde, yol sıkıştırmalı ya da sıkıştırmasız, ranka göre birleştirmeyle herhangi bir işlem dizisi yapın. O zaman her anda:

1. kök olmayan her $x$ düğümü için $\mathrm{rank}(x) < \mathrm{rank}(p(x))$ olur;
2. bir düğümün rankı, düğüm kök olmaktan çıktıktan sonra değişmez ve $\mathrm{rank}(p(x))$ hiçbir zaman küçülmez;
3. rankı $r$ olan bir kökün ağacında en az $2^r$ düğüm vardır;
4. her $x$ düğümü için $\mathrm{rank}(x) \le \lfloor \log_2 n \rfloor$ olur.
:::

::: proof
Ranklar yalnızca @alg:dsu-union algoritmasının 5. adımında değişir ve bu adım bir kökün rankına 1 ekler. Kök olmayan bir düğüm bir daha kök olmaz, bu yüzden rankı sabit kalır. Bu, özellik 2'nin ilk yarısını gösterir.

Özellik 1 için işlemler üzerinde tümevarım kullanın. Bir bağlama, $\mathrm{rank}(s) \le \mathrm{rank}(r)$ iken $s$'yi $r$'nin çocuğu yapar ve ikisi eşitse $\mathrm{rank}(r)$ 1 artar. Böylece yeni ikili özellik 1'i sağlar. Kök olmayan diğer düğümlerin rankları değişmez ve ebeveynler yalnızca rank kazanır. @sec:dsu-log-star içindeki yol sıkıştırma, $p(x)$'i $p(x)$'in bir atasına çevirir. Yol boyunca özellik 1 gereğince bu atanın rankı $p(x)$'inkinden büyüktür. Bu, özellik 1'i ve özellik 2'nin ikinci yarısını gösterir.

Özellik 3 için şuna dikkat edin: yol sıkıştırma hiçbir kümeyi değiştirmez, bu yüzden bir kökün ağacı o kökün kümesini tutar. Yeni bir kökün rankı 0'dır ve 1 düğümü vardır. Rankları $a > b$ olan köklerin bağlanması, $a$ rankını korur ve düğüm ekler. Rankı $r - 1$ olan iki kökün bağlanması $r$ rankını ve en az $2^{r-1} + 2^{r-1} = 2^r$ düğümü verir. Özellik 4 bundan çıkar, çünkü rankı $r$ olan bir düğümün kökken ağacında en az $2^r$ düğüm vardı ve $2^r \le n$ olur.
:::

::: lean prop:dsu-rank-properties
:::

Özellik 1, her bulma yolunun kesin artan ranklar boyunca yükselmesini sağlar ve özellik 4 rankları sınırlar. Bu yüzden sıkıştırmasız bir bulma işlemi en çok $\lfloor \log_2 n \rfloor + 1$ düğüm gezer ve $m$ işlemin maliyeti $O(m \log n)$ olur. @exr:dsu-log-path, bir bulma işleminin $\log_2 n + 1$ adım tuttuğu bir orman kurar, yani bu sınır sıkıştırma olmadan keskindir.

Sonraki lemma her ranktaki düğümleri sayar. Yol sıkıştırmalı bütün sınırların temeli budur.

::: lemma lem:dsu-rank-count (Yüksek rankta az düğüm)
Her anda en çok $n / 2^r$ düğümün rankı $r$ olur.
:::

::: proof
$F$ ormanını, aynı işlemlerin yol sıkıştırma olmadan kurduğu $F'$ ormanıyla karşılaştırın. Bir bağlama yalnızca iki köke ve onların ranklarına bağlıdır. Yol sıkıştırma ne kökleri ne de rankları değiştirir, bu yüzden $F$ ve $F'$ aynı bağlamaları yapar ve aynı rankları taşır.

$F'$ içinde bir düğüm alt ağacını yalnızca kök olduğu sürece değiştirir ve alt ağaç yalnızca büyür. Bir $x$ düğümü $r$ rankını aldığında, özellik 3 gereğince en az $2^r$ düğümlü bir köktür. Bu yüzden sonraki her anda $x$'in $F'$ içindeki alt ağacında en az $2^r$ düğüm vardır.

Belirli bir anda rankı $r$ olan iki farklı $x$ ve $y$ düğümü alın. $F'$ içinde hiçbiri ötekinin atası değildir, çünkü ranklar her yol boyunca kesin artar. Bu yüzden $F'$ içindeki alt ağaçları ayrıktır. Toplam $n$ düğüm vardır, bu yüzden en az $2^r$ düğümlü en çok $n / 2^r$ alt ağaç ayrık olabilir.
:::

::: lean lem:dsu-rank-count
:::

::: check chk:dsu-rank
1. $\{1\}, \dots, \{8\}$ kümelerinden başlayın ve ranka göre $\mathrm{Union}(1, 2)$, $\mathrm{Union}(3, 4)$, $\mathrm{Union}(1, 3)$ ve $\mathrm{Union}(5, 1)$ işlemlerini yapın. Eşitlikte birinci argümanın kökünü $r$ alın. Köklerin rankları kaçtır?
2. Rankı 3 olan bir kökün tam 9 düğümü olabilir mi? 7 düğümü olabilir mi?
3. $n = 1000$ için en büyük rank kaçtır ve en çok kaç düğümün rankı 5'tir?
:::
