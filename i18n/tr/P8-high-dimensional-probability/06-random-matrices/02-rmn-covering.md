---
title: Yuvarlarla sayma
source: content/P8-high-dimensional-probability/06-random-matrices/02-rmn-covering.md
source_hash: "fe3a299e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir metrik uzaydaki bir $T$ kümesinin [[epsilon-net|$\varepsilon$-ağı]], $\varepsilon$ yarıçaplı açık yuvarları $T$'yi örten bir kümedir. Noktaları $T$'nin dışında olabilir (N3, @def:cpt-epsilon-net). Bu bölümde $T$'nin içinde ağlar istiyoruz ve onların noktalarını sayıyoruz.

::: definition def:rmn-covering (Örtme ve paketleme sayıları) {lean="none: Mathlib's Metric.coveringNumber and Metric.packingNumber use closed balls"}
$T$, uzaklığı $d$ olan bir metrik uzayın boş olmayan bir alt kümesi olsun ve $\varepsilon > 0$ olsun.

1. $N(T, d, \varepsilon)$ **örtme sayısı** (covering number), $T$'nin her noktasının, seçilen noktalardan en az birine uzaklığı $\varepsilon$'dan küçük olacak şekilde $T$'den seçilen noktaların en küçük sayısıdır.
2. $P(T, d, \varepsilon)$ **paketleme sayısı** (packing number), $T$'nin noktalarından oluşan ve herhangi iki noktası arasındaki uzaklık en az $\varepsilon$ olan sonlu kümelerin eleman sayılarının supremumudur.

Sonlu bir sınır yoksa bu sayıların her biri $\infty$ olur. Uzaklık Öklid uzaklığıysa $d$'yi yazmayız.
:::

::: proposition prop:rmn-packing (Örtme ve paketleme) {lean="none: Mathlib has it for closed balls, as Metric.coveringNumber_le_packingNumber"}
Her $\varepsilon > 0$ için şu geçerlidir:
$$ P(T, d, 2 \varepsilon) \le N(T, d, \varepsilon) \le P(T, d, \varepsilon) . $$ {#eq:rmn-packing}
:::

Birinci eşitsizlik için: ağın bir yuvarı, uzaklıkları en az $2 \varepsilon$ olan bir kümenin en çok bir noktasını içerir. İkincisi için: uzaklıkları en az $\varepsilon$ olan ve hiçbir nokta eklenemeyen bir küme bir ağdır. @exr:rmn-packing ayrıntıları sorar. Mathlib'de bir ağın yuvarları kapalıdır ve bir paketlemenin noktaları arasındaki uzaklıklar $\varepsilon$'dan büyüktür [@mathlib2026]. Her iki değişiklikle birlikte @eq:rmn-packing yine geçerlidir.

$\mathbb{R}^n$ içinde hacimler her iki sayı için de sınırlar verir. @fig:rmn-net üst sınırın nedenini gösteriyor: bir paketlemenin noktalarının çevresinde yarısı kadar yarıçaplı ayrık yuvarlar vardır.

::: figure fig:rmn-net {fig=p8-rmn-net width=0.85 panels=2}
Birim diskin, uzaklıkları en az $\varepsilon = 0.5$ olan ve hiçbir nokta eklenemeyen $12$ noktalı bir kümesi. (a) Noktaların çevresindeki $\varepsilon$ yarıçaplı diskler, kalın çizgiyle çizilen birim diski örter. (b) $\varepsilon/2$ yarıçaplı diskler ayrıktır. Bunlar, kesikli çizgiyle çizilen $1 + \varepsilon/2$ yarıçaplı diskin içindedir.
:::

::: proposition prop:rmn-volume (Yuvarın ve kürenin ağları) {lean="none: a tie would need a proof from MeasureTheory.Measure.addHaar_ball"}
$B$, $\mathbb{R}^n$'nin kapalı birim yuvarı olsun ve $\varepsilon > 0$ olsun.

1. Boş olmayan her $T \subseteq B$ için, dolayısıyla $T = B$ ve $T = S^{n-1}$ için de, şu geçerlidir:
$$ N(T, \varepsilon) \le P(T, \varepsilon) \le \Big( 1 + \frac2\varepsilon \Big)^n . $$ {#eq:rmn-volume}
2. $N(B, \varepsilon) \ge \varepsilon^{-n}$.
:::

::: proof
$v$, $B$'nin hacmi olsun. O hâlde $r$ yarıçaplı bir yuvarın hacmi $r^n v$'dir. $x_1, \ldots, x_k \in T$ noktalarının arasındaki uzaklıklar en az $\varepsilon$ olsun. Bu noktaların çevresindeki $\varepsilon/2$ yarıçaplı açık yuvarlar ayrıktır ve $0$ çevresindeki $1 + \varepsilon/2$ yarıçaplı yuvarın içindedir. Dolayısıyla $k (\varepsilon/2)^n v \le (1 + \varepsilon/2)^n v$ olur ve bu, madde 1'dir. $\varepsilon$ yarıçaplı $k$ yuvar $B$'yi örtüyorsa $k \varepsilon^n v \ge v$ olur ve bu, madde 2'dir.
:::

Yuvar için iki sınır arasında $(2 + \varepsilon)^n$ çarpanı kadar fark vardır. @fig:rmn-volume bu sınırları $n = 2$ için gösteriyor.

::: figure fig:rmn-volume {fig=p8-rmn-volume width=0.72}
Birim disk için @prop:rmn-volume ile verilen sınırlar: üstte $(1 + 2/\varepsilon)^2$, altta $\varepsilon^{-2}$. Noktalar, açgözlü bir seçimle elde edilen ve uzaklıkları en az $\varepsilon$ olan kümelerin eleman sayılarıdır. Her iki eksen de logaritmiktir.
:::

Dolayısıyla $\log N(B, \varepsilon)$, $\varepsilon \le \frac12$ için $n \log(1/\varepsilon)$ mertebesindedir. Kürenin, $\varepsilon = \frac14$ için en çok $9^n$ noktalı bir ağı vardır ve bu ağ bütün bölüm için yeterlidir.

Aynı sayma, $d_H$ Hamming uzaklığıyla, yani iki noktanın farklı olduğu yerlerin sayısıyla birlikte $\{-1, 1\}^n$ ya da $\{0, 1\}^n$ küpü için de işler. $r$ yarıçaplı bir kapalı yuvarda $V(n, r) = \sum_{j \le r} \binom nj$ nokta vardır.

::: example ex:rmn-cube (On işaret)
$n = 10$ olsun ve uzaklıkları en az $3$ olan noktalar arayalım. Böyle bir en büyük kümenin noktalarının çevresindeki $2$ yarıçaplı kapalı yuvarlar küpü örter, dolayısıyla $P(\{-1, 1\}^{10}, d_H, 3) \ge 1024/V(10, 2) = 1024/56 > 18$ olur. $1$ yarıçaplı olanlar ayrıktır, dolayısıyla sayı en çok $1024/V(10, 1) = 1024/11 < 94$ olur. Sayı $19$ ile $93$ arasındadır.
:::

Alt sınır Gilbert'e aittir [@gilbert1952]. @exr:rmn-cube, uzaklıkları en az $n/4$ olan üstel sayıda nokta bulur.

::: check chk:rmn-covering
1. Bütün uzaklıkları $1$'e eşit olan $k$ noktalı bir $T$ kümesi için $N(T, d, \varepsilon)$ ve $P(T, d, \varepsilon)$ sayılarını bulun. $\varepsilon \le 1$ ve $\varepsilon > 1$ durumlarını ayırın.
2. @prop:rmn-volume, $S^{99}$'un $\varepsilon = \frac14$ olan bir ağı için kaç noktaya izin verir? Sayıyı $10$'un bir kuvveti olarak yazın.
3. Her $T \subseteq B$ için $N(T, \varepsilon) \le N(B, \varepsilon)$ midir? Bir çapın iki uç noktasını deneyin.
:::
