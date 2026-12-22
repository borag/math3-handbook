---
title: "Bağımsız kümeler"
source: content/D4-probabilistic-method/02-alterations/02-altr-independent.md
source_hash: "6b6ae730"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ayrıtı az olan bir çizgenin büyük bir [[independent-set|bağımsız kümesi]] vardır: küçük bir rastgele köşe kümesi az ayrıt içerir ve her birinin bir ucunu çıkarırız.

::: theorem thm:altr-independent (Silmeyle bağımsız kümeler) {lean="none: the deletion proof uses a random subset with a real probability; the proof is long"}
$G$, $n$ köşeli ve ortalama derecesi $d \ge 1$ olan bir çizge olsun. O zaman
$$ \alpha(G) \ge \frac{n}{2d} . $$
:::

::: proof
Çizgenin $m = nd/2$ ayrıtı vardır. $0 < p \le 1$ olsun ve her köşeyi, öteki köşelerden bağımsız olarak $p$ olasılıkla bir $S$ kümesine koyun. $X = \lvert S \rvert$ olsun ve $Y$, iki ucu da $S$'de olan ayrıtların sayısı olsun. Her köşe $p$ olasılıkla $S$'dedir ve her ayrıtın iki ucu $p^2$ olasılıkla birlikte $S$'dedir. Beklenen değerin doğrusallığı gereğince
$$ \mathbb{E}[X - Y] = np - m p^2 = np - \frac{nd}{2} p^2 . $$
$p = 1/d$ alın; bu en çok 1'dir. O zaman $\mathbb{E}[X - Y] = n/d - n/(2d) = n/(2d)$. Demek ki $X - Y \ge n/(2d)$ olan bir sonuç vardır. Böyle bir $S$ sabitleyin ve $S$'nin içindeki her ayrıtın bir ucunu çıkarın. En çok $Y$ köşe gider. Kalan kümenin en az $X - Y \ge n/(2d)$ köşesi vardır ve hiçbir ayrıtın iki ucu birden onda değildir.
:::

$p = 1/d$ seçimi bu ispat için en iyisidir. $np - ndp^2/2$, $p$'nin bir fonksiyonu olarak en büyük değerini, $n - ndp$ türevinin sıfır olduğu $p = 1/d$'de alır. @fig:altr-independent iki adımı küçük bir çizge üzerinde gösteriyor.

::: figure fig:altr-independent {fig=d4-altr-independent width=1}
16 köşeli ve 24 ayrıtlı bir çizge, yani $d = 3$. (a) $p = 1/3$ ile rastgele bir $S$ kümesi, vurgu renginde, ve $S$'nin içindeki kalın çizilmiş üç ayrıt. (b) Her kalın ayrıtın bir ucu çıkarılmıştır (içi boş). Kalan dört köşe bağımsız bir küme oluşturur.
:::

D3 daha iyi bir sınır ispatladı. Caro ve Wei teoremi (@thm:tur-caro-wei) gereğince
$$ \alpha(G) \ge \sum_{v} \frac{1}{\deg(v) + 1} \ge \frac{n}{d + 1} , $$
ve ikinci adım @cor:tur-independence sonucudur. Büyük $d$ için bu, @thm:altr-independent teoreminin sınırının yaklaşık iki katıdır. $K_{d + 1}$'in $n/(d + 1)$ ayrık kopyasının birleşimi, $n/(d + 1)$'in olabilecek en iyi sınır olduğunu gösterir.

Öyleyse neden daha zayıf ispat? Çünkü o yalnızca iki sayımın beklenen değerini ister ve hiçbir sıralama argümanının bilinmediği yerlerde de işler. @exr:altr-hypergraph-independent üç köşeli kümeler için olan biçimini verir ve @sec:altr-girth kısmındaki çevre ispatı döngüleri aynı yolla yok eder.

::: example ex:altr-independent-small (İki küçük çizge)
Petersen çizgesinde $n = 10$ ve $d = 3$'tür. @thm:altr-independent $\alpha \ge 10/6$, dolayısıyla $\alpha \ge 2$ verir; Caro ve Wei'nin sınırı $\alpha \ge 10/4$, dolayısıyla $\alpha \ge 3$ verir. Gerçek değer $\alpha = 4$'tür. $C_{12}$ döngüsünde $d = 2$'dir. İki sınır 3 ve 4 verir, gerçek değer ise 6'dır. Sınırlar bu çizgeler için zayıftır, çünkü bütün çizgeler için geçerlidirler ve en kötü durum $K_{d+1}$ kopyalarının birleşimidir.
:::

$G$'nin bir bağımsız kümesi, $\overline{G}$ tümleyeninin bir [[clique|kliğidir]], çünkü iki köşe $\overline{G}$'de ancak ve ancak $G$'de komşu değilse komşudur. Demek ki @thm:altr-independent, $\overline{G}$'nin en az $n/(2d)$ köşeli bir kliğini de verir. @exr:altr-lean-complement bu olguyu Lean'de ifade eder.

::: check chk:altr-independent
1. İspat $d \ge 1$ koşulunu nerede kullanıyor?
2. Bir çizgenin 1000 köşesi ve 3000 ayrıtı vardır. @thm:altr-independent ve Caro ve Wei'nin sınırı $\alpha(G)$ için ne verir?
3. İspatta, $S$'nin içindeki ortak köşeli iki ayrıt neden yalnızca bir çıkarmaya mal olabilir?
:::
