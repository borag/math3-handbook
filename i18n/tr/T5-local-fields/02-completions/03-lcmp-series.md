---
title: "Seriler"
source: content/T5-local-fields/02-completions/03-lcmp-series.md
source_hash: "001e4695"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yakınsaklık

$\mathbb{R}$'de $\frac1n$ terimleri 0'a yakınsar ve $\sum \frac1n$ toplamı sonsuzdur. Arşimetçi olmayan bir mutlak değeri olan bir tam cisimde bu olamaz. T2 bunu $\mathbb{Q}_p$ için ispatladı (@lem:padl-terms). Genel ispat aynıdır ve terimlerin sırası hakkında bir ifade ekliyoruz.

::: proposition prop:lcmp-series (Terimleri 0'a yakınsayan seriler)
$K$, Arşimetçi olmayan bir mutlak değerle tam olsun ve $a_0, a_1, a_2, \ldots \in K$ olsun.

1. $\sum a_n$ serisi ancak ve ancak $a_n \to 0$ ise yakınsar. O zaman $\lvert \sum a_n \rvert \leq \max_n \lvert a_n \rvert$ olur ve tam olarak bir terimin mutlak değeri en büyükse eşitlik vardır.
2. Seri yakınsarsa ve $n \mapsto \sigma(n)$ indislerin birebir örten bir dönüşümüyse $\sum a_{\sigma(n)}$ aynı toplama yakınsar.
:::

::: proof
1. $s_n = a_0 + \cdots + a_n$ olsun. $s_n \to s$ ise $a_n = s_n - s_{n - 1} \to 0$ olur. Tersine, $a_n \to 0$ ve $\varepsilon > 0$ olsun ve bütün $i > N$ için $\lvert a_i \rvert \leq \varepsilon$ olsun. $m > n \geq N$ için şu geçerlidir:
$$ \lvert s_m - s_n \rvert = \lvert a_{n + 1} + \cdots + a_m \rvert \leq \max_{n < i \leq m} \lvert a_i \rvert \leq \varepsilon . $$ {#eq:lcmp-cauchy}
Demek ki kısmi toplamlar bir Cauchy dizisi oluşturur ve yakınsar. $M = \max_n \lvert a_n \rvert$ olsun; bu, $a_n \to 0$ olduğundan vardır. Bütün kısmi toplamlar $\lvert s_n \rvert \leq M$ eşitsizliğini sağlar, limit de sağlar. Tam olarak bir $a_j$ terimi için $\lvert a_j \rvert = M$ ise öteki terimlerin toplamının mutlak değeri $M$'den küçüktür, çünkü maksimumları $M$'den küçüktür. O zaman @eq:padl-isosceles gereğince $\lvert s \rvert = M$ olur.

2. $\varepsilon$ ve $N$, 1. maddedeki gibi olsun ve $s$ toplam olsun. @eq:lcmp-cauchy gereğince $\lvert s - s_N \rvert \leq \varepsilon$'dur. Büyük $n$ için $\sigma(0), \ldots, \sigma(n)$ indisleri $0, \ldots, N$'nin hepsini içerir. Aralarındaki öteki terimler için $\lvert a_i \rvert \leq \varepsilon$'dur. Demek ki $a_{\sigma(0)} + \cdots + a_{\sigma(n)}$'nin $s_N$'den farkı en çok $\varepsilon$, $s$'den farkı da en çok $\varepsilon$'dur.
:::

::: lean prop:lcmp-series
:::

$K$ tam değilse terimleri 0'a yakınsayan bir serinin $\hat K$'de bir toplamı vardır ve bu toplam $K$'nin dışında olabilir.

::: example ex:lcmp-geometric (Geometrik seri)
$\lvert x \rvert < 1$ olsun. O zaman $(1 - x)(1 + x + \cdots + x^n) = 1 - x^{n + 1} \to 1$ olur, dolayısıyla şu geçerlidir:
$$ \sum_{n \geq 0} x^n = \frac{1}{1 - x} . $$ {#eq:lcmp-geometric}
$\mathbb{Q}_3$'te $x = -3$ ile kısmi toplamlar $1, -2, 7, -20, 61, \ldots$'dir ve toplam $\frac14$'tür. @fig:lcmp-series onları gösterir. $\frac14 - s_n = \frac{(-3)^{n + 1}}{4}$'tür, dolayısıyla her yeni terim kısmi toplamı, yarıçapı öncekinin üçte biri olan bir diske taşır. $\mathbb{R}$'de birçok küçük adım toplanıp büyük bir adım olabilir. Burada, büyüklüğü en çok $r$ olan adımların bir toplamı, yarıçapı $r$ olan diskte kalır.
:::

::: figure fig:lcmp-series {fig=t5-lcmp-series width=0.95}
$\mathbb{Z}_3$'te $\sum (-3)^n$'nin $s_0 = 1$, $s_1 = -2$, $s_2 = 7$, $s_3 = -20$ kısmi toplamları. Her çubuk bir disktir ve bir sonraki yarıçaptaki üç diskine bölünmüştür. $n$ satırındaki boyalı diskin merkezi $\frac14$, yarıçapı $3^{-n - 1}$'dir. $s_n$'den itibaren bütün kısmi toplamlar onun içindedir.
:::

::: example ex:lcmp-diverge (0'a yakınsamayan terimler)
$\mathbb{Q}_3$'te $\frac1n$ terimleri için $\lvert \frac1n \rvert \geq 1$'dir, dolayısıyla $\sum \frac1n$ orada da ıraksar. @sec:lcmp-laurent kısmının cismi olan $\mathbb{F}_3((t))$'de aynı formülün anlamı yoktur, çünkü $3 = 0$'dır. $\sum 2^n$ serisi $\mathbb{Q}_2$'de, toplamı $\frac{1}{1 - 2} = -1$ olmak üzere, yakınsar. $\mathbb{Q}_3$'te ıraksar, çünkü bütün $n$'ler için $\lvert 2^n \rvert = 1$'dir.
:::

## Çift katlı seriler ve çarpımlar

Çoğu zaman iki indisli $b_{ij}$ terimlerimiz vardır ve onları satır satır ya da sütun sütun toplamak isteriz. Bunun için her satırın ve her sütunun 0'a yakınsaması yeterli değildir.

::: lemma lem:lcmp-double-series (Çift katlı seriler)
$K$, Arşimetçi olmayan bir mutlak değerle tam olsun. $i, j \geq 0$ için $b_{ij} \in K$ olsun ve her $\varepsilon > 0$ için yalnızca sonlu sayıda $(i, j)$ çiftinde $\lvert b_{ij} \rvert > \varepsilon$ olduğunu varsayın. O zaman her $i$ için $\sum_j b_{ij}$ serisi, her $j$ için $\sum_i b_{ij}$ serisi ve bu toplamların serileri yakınsar ve şu geçerlidir:
$$ \sum_i \Bigl( \sum_j b_{ij} \Bigr) = \sum_j \Bigl( \sum_i b_{ij} \Bigr) . $$ {#eq:lcmp-double}
Her iki taraf da, herhangi bir sırayla tek bir seri olarak alınan bütün $b_{ij}$'lerin toplamıdır.
:::

::: proof
Sabit tutulan $i$ ve $j \to \infty$ için $b_{ij} \to 0$'dır, dolayısıyla $r_i = \sum_j b_{ij}$ vardır. Bütün çiftleri tek bir dizide yazın. Varsayım gereğince terimler 0'a yakınsar, dolayısıyla serinin bir $s$ toplamı vardır. $\sum_i r_i = s$ olduğunu göstermek yeterlidir, çünkü sütunlar için ispat aynıdır.

$\varepsilon > 0$ olsun ve $\lvert b_{ij} \rvert > \varepsilon$ olan bütün çiftlerde $i, j \leq N$ olacak biçimde bir $N$ seçin. $S = \sum_{i, j \leq N} b_{ij}$ sonlu toplamı olsun. Serinin geri kalanı, büyüklüğü en çok $\varepsilon$ olan terimlerden oluşur, dolayısıyla $\lvert s - S \rvert \leq \varepsilon$ olur. $n \geq N$ için $r_0 + \cdots + r_n$ toplamının $S$'den farkı, terimlerinin büyüklüğü en çok $\varepsilon$ olan $n + 1$ yakınsak serinin bir toplamıdır. Demek ki $\lvert r_0 + \cdots + r_n - S \rvert \leq \varepsilon$ ve $\lvert r_0 + \cdots + r_n - s \rvert \leq \varepsilon$ olur.
:::

::: lean lem:lcmp-double-series
:::

::: pitfall pit:lcmp-rows (0'a yakınsayan satırlar ve sütunlar)
$b_{ii} = 1$, $b_{i, i + 1} = -1$ ve öteki bütün $b_{ij} = 0$ olsun. Her satırda ve her sütunda 0 olmayan en çok iki terim vardır. Bütün satır toplamları 0'dır, dolayısıyla bunların toplamı 0'dır. Birinci sütunun toplamı 1, öteki bütün sütunların toplamı 0'dır, dolayısıyla bunların toplamı 1'dir. @lem:lcmp-double-series lemmasının varsayımı sağlanmaz, çünkü sonsuz sayıda terimin mutlak değeri 1'dir.
:::

::: corollary cor:lcmp-product (İki serinin çarpımı)
$K$, lemmadaki gibi olsun ve $a_n \to 0$ ve $b_n \to 0$ olsun. O zaman şu geçerlidir:
$$ \Bigl( \sum_i a_i \Bigr) \Bigl( \sum_j b_j \Bigr) = \sum_{n \geq 0} \; \sum_{i + j = n} a_ib_j . $$ {#eq:lcmp-cauchy-product}
:::

::: proof
$M$, bütün $\lvert a_i \rvert$ ve $\lvert b_j \rvert$'ler için ortak bir sınır olsun. $\lvert a_ib_j \rvert > \varepsilon$ ise $\lvert a_i \rvert > \frac{\varepsilon}{M}$ ve $\lvert b_j \rvert > \frac{\varepsilon}{M}$ olur ($M = 0$ için ispatlanacak bir şey yoktur). Bu, sonlu sayıda çift için geçerlidir. Lemma gereğince satır satır toplam, yani sol taraf, herhangi bir sırayla alınan toplamdır. Sağ tarafta çiftler $i + j$ sırasıyla gelir.
:::

::: lean cor:lcmp-product
:::

Gerçek seriler için iki çarpanın yakınsaması son formül için yeterli değildir. Burada yeterlidir. @sec:lcmp-opening kısmında onu kullandık ve bunu söylemedik: @fig:lcmp-opening içindeki $c_n$ toplamları, @eq:lcmp-cauchy-product eşitliğinin iç toplamlarıdır.

::: check chk:lcmp-series
1. $\mathbb{Q}_5$'te $1 + 5 + 25 + \cdots$ toplamını ve ilk dört basamağını bulun.
2. $\mathbb{Q}_3$'te $\lvert a_0 \rvert = \lvert a_1 \rvert = 1$ ve $n \geq 2$ için $\lvert a_n \rvert < 1$ ile $a_n \to 0$ olsun. Toplamın mutlak değeri $\frac13$ olabilir mi?
3. Arşimetçi olmayan bir mutlak değeri olan bir tam cisimde $\lvert x \rvert < 1$ için $\sum_{n \geq 1} nx^{n - 1} = \frac{1}{(1 - x)^2}$ olduğunu gösterin.
:::
