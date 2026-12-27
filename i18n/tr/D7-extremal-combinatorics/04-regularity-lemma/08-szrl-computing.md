---
title: Hesaplama
source: content/D7-extremal-combinatorics/04-regularity-lemma/08-szrl-computing.md
source_hash: "31ee35c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ikili için test

Bir $(A, B)$ ikilisinin $\varepsilon$-düzenli olup olmadığına tanımdan karar vermek için $A$ ve $B$'nin bütün alt kümelerini denememiz gerekirdi. Ama ortak komşuları saymak kolaydır ve bunlar bütün büyük kümelerin yoğunluklarını denetler.

$A$ ve $B$ boş olmayan köşe kümeleri olsun; $a = \lvert A \rvert$, $b = \lvert B \rvert$ ve $d = d(A, B)$ olsun. $u, v \in A$ için $c(u, v) = \lvert N(u) \cap N(v) \cap B \rvert$ olsun. Rastgele bir ikilide $c(u, v) \approx d^2 b$ olur, burada $u \ne v$. Sapmaların toplamı şudur:
$$ \sigma(A, B) = \sum_{u, v \in A} \big\lvert c(u, v) - d^2 b \big\rvert . $$ {#eq:szrl-sigma}

::: proposition prop:szrl-codegree-test (Ortak komşular testi)
$A$ ve $B$ bir çizgenin boş olmayan köşe kümeleri olsun; $a$, $b$, $d$ ve $\sigma(A, B)$ yukarıdaki gibi olsun.

1. $0 < \varepsilon \le 1$ olsun. $\sigma(A, B) \le \frac{\varepsilon^5}{4} a^2 b$ ise $(A, B)$ ikilisi $\varepsilon$-düzenlidir.
2. $0 < \eta \le 1$ olsun. $\sigma(A, B) > \eta a^2 b$ ise öyle $X \subseteq A$ ve $Y \subseteq B$ vardır ki $\lvert X \rvert \ge \frac{\eta}{8} a$, $\lvert Y \rvert \ge \frac{\eta}{8} b$ ve $\lvert d(X, Y) - d \rvert > \frac{\eta}{8}$ olur. Burada $Y$ ya $B$'dir ya da bir $N(v) \cap B$ kümesidir, $v \in A$.
:::

::: proof
Plan: madde 1 için bir yoğunluğun sapmasını $B$ üzerinde bir toplam olarak yazar ve karesini alırız, böylece ortak komşular ortaya çıkar. Madde 2 için çok sayıda kötü $u$ eşi olan bir $v$ köşesi tanığı verir.

*Madde 1.* $X \subseteq A$ ve $Y \subseteq B$ kümeleri $\lvert X \rvert \ge \varepsilon a$ ve $\lvert Y \rvert \ge \varepsilon b$ koşullarını sağlasın. $d(X, Y)$ yoğunluğundan $d(A, Y)$ yoğunluğuna, sonra da $d$'ye geçeriz. $u \in A$ için $w(u) = \frac{1}{\lvert X \rvert} - \frac{1}{a}$ olsun, eğer $u \in X$ ise; değilse $w(u) = -\frac{1}{a}$ olsun. Bu sayıların toplamı 0'dır ve $\lvert w(u) \rvert \le \frac{1}{\lvert X \rvert} \le \frac{1}{\varepsilon a}$ olur. $y \in B$ için $f(y)$, $w(u)$ sayılarının bütün $u \in N(y) \cap A$ üzerinden toplamı olsun. O zaman $d(X, Y) - d(A, Y)$, $f$'nin $Y$ üzerindeki ortalamasıdır. Bütün $w(u) w(v)$ çarpımlarının toplamı 0 olduğundan şunu elde ederiz:
$$ \sum_{y \in B} f(y)^2 = \sum_{u, v \in A} w(u) w(v) \, c(u, v) = \sum_{u, v \in A} w(u) w(v) \big( c(u, v) - d^2 b \big) \le \frac{\sigma(A, B)}{\varepsilon^2 a^2} \le \frac{\varepsilon^3 b}{4} . $$
Cauchy ve Schwarz eşitsizliğiyle şunu buluruz:
$$ \lvert d(X, Y) - d(A, Y) \rvert \le \Big( \frac{1}{\lvert Y \rvert} \sum_{y \in B} f(y)^2 \Big)^{1/2} \le \Big( \frac{\varepsilon^3 b}{4 \varepsilon b} \Big)^{1/2} = \frac{\varepsilon}{2} . $$
Şimdi $g(y) = \frac{1}{a} \lvert N(y) \cap A \rvert - d$ olsun, burada $y \in B$. $g$'nin $B$ üzerindeki ortalaması 0'dır ve şu geçerlidir:
$$ \sum_{y \in B} g(y)^2 = \frac{1}{a^2} \sum_{u, v \in A} c(u, v) - d^2 b = \frac{1}{a^2} \sum_{u, v \in A} \big( c(u, v) - d^2 b \big) \le \frac{\sigma(A, B)}{a^2} \le \frac{\varepsilon^5 b}{4} . $$
Önceki gibi, $g$'nin $Y$ üzerindeki ortalaması mutlak değerce en çok $\big( \frac{\varepsilon^5 b}{4 \varepsilon b} \big)^{1/2} = \frac{\varepsilon^2}{2} \le \frac{\varepsilon}{2}$ olur ve bu ortalama $d(A, Y) - d$ sayısıdır. İki adım birlikte $\lvert d(X, Y) - d \rvert \le \varepsilon$ verir.

*Madde 2.* $v \in A$ için $d_B(v) = \lvert N(v) \cap B \rvert$ olsun. $D^+$, $v \in A$ köşelerinden $d_B(v) > (d + \frac{\eta}{8}) b$ olanların kümesi, $D^-$ ise $d_B(v) < (d - \frac{\eta}{8}) b$ olanların kümesi olsun. Bu kümelerden birinin en az $\frac{\eta}{8} a$ elemanı varsa, $X$ bu kümedir ve $Y = B$ olur.

Aksi hâlde $D^+ \cup D^-$ kümesinin eleman sayısı $\frac{\eta}{4} a$ sayısından azdır. @eq:szrl-sigma toplamının her terimi en çok $b$'dir, bu yüzden $v \in D^+ \cup D^-$ olan terimlerin toplamı en çok $\frac{\eta}{4} a^2 b$ olur. Öbür terimlerin toplamı $\frac{3\eta}{4} a^2 b$ sayısından büyüktür. Demek ki $D^+ \cup D^-$ dışında öyle bir $v \in A$ köşesi vardır ki $\sum_{u \in A} \big\lvert c(u, v) - d^2 b \big\rvert > \frac{3 \eta}{4} ab$ olur. $X^+$, $u \in A$ köşelerinden $c(u, v) - d^2 b > \frac{\eta}{4} b$ olanların kümesi, $X^-$ ise $c(u, v) - d^2 b < -\frac{\eta}{4} b$ olanların kümesi olsun. $X^+ \cup X^-$ dışındaki köşelerin son toplama katkısı en çok $\frac{\eta}{4} ab$'dir, bu yüzden $\lvert X^+ \rvert + \lvert X^- \rvert > \frac{\eta}{2} a$ olur ve iki kümeden birinin eleman sayısı $\frac{\eta}{4} a$ sayısından fazladır. $X$ bu kümedir ve $Y = N(v) \cap B$ olur.

$v \notin D^+ \cup D^-$ olduğundan $d \lvert Y \rvert = d \cdot d_B(v)$ sayısının $d^2 b$ sayısından farkı en çok $\frac{\eta}{8} b$'dir. $u \in X^+$ için bu, $\lvert N(u) \cap Y \rvert = c(u, v) > d \lvert Y \rvert + \frac{\eta}{8} b$ verir. Özel olarak $\lvert Y \rvert > \frac{\eta}{8} b$ olur ve $u \in X^+$ üzerinden ortalama $d(X^+, Y) - d > \frac{\eta b}{8 \lvert Y \rvert} \ge \frac{\eta}{8}$ verir. $u \in X^-$ için aynı yolla $c(u, v) < d \lvert Y \rvert - \frac{\eta}{8} b$ olur. $c(u, v) \ge 0$ olduğundan yine $\lvert Y \rvert > \frac{\eta}{8} b$ ve $d - d(X^-, Y) > \frac{\eta}{8}$ olur.
:::

İki madde arasında bir boşluk vardır. Testi geçen bir ikili $\varepsilon$-düzenlidir. Testi $\eta = \frac{\varepsilon^5}{4}$ ile geçemeyen bir ikili yine de $\varepsilon$-düzenli olabilir. Bu, düzenlilik lemması için yeterince iyidir, çünkü bir başarısızlık enerjiyi artıran kümeler verir. Kesin bir test umamayız: verilen bir ikilinin $\varepsilon$-düzenli olup olmadığına karar vermek, NP-tamlık teorisi anlamında zor bir problemdir [@alonduke1994].

`Witness` fonksiyonu ispatın ikinci maddesini izler. Bütün $v$ köşelerini dener ve enerjiyi en çok büyüten kümeleri saklar.

```go file=examples/D7/regularity/regularity.go region=test
var more, less []int // vertices with a degree that is too large or too small
for _, a := range as {
    if t := g.Density([]int{a}, bs) - d; t > eta/8 {
        more = append(more, a)
    } else if t < -eta/8 {
        less = append(less, a)
    }
}
try(more, bs)
try(less, bs)
for i, row := range g.Common(as, bs) {
    var near, up, down []int // the neighbors of as[i], and the vertices with too many or too few of them
    for _, y := range bs {
        if g[as[i]][y] {
            near = append(near, y)
        }
    }
    for j, c := range row {
        if t := float64(c) - d*d*b; t > eta*b/4 {
            up = append(up, as[j])
        } else if t < -eta*b/4 {
            down = append(down, as[j])
        }
    }
    try(up, near)
    try(down, near)
}
```

Burada `d` ve `b`, $d$ ve $\lvert B \rvert$ sayılarıdır, `Common` bütün $c(u, v)$ sayılarının matrisini döndürür, `try` ise $\lvert X \rvert \lvert Y \rvert (d(X, Y) - d)^2$ sayısını o ana kadarki en iyi değerle karşılaştırır.

## Algoritma

::: algorithm alg:szrl-partition (Düzenli bir bölüntü)
Girdi: köşe kümesi $V$ olan bir çizge ve bir $0 < \varepsilon \le 1$ sayısı. $\eta = \frac{\varepsilon^5}{4}$ olsun.

1. $\mathcal{P} = \{V\}$ bölüntüsüyle başlayın.
2. $j \le i$ olmak üzere her $V_i, V_j$ parça ikilisi için $\sigma(V_i, V_j)$ sayısını hesaplayın. $\sigma(V_i, V_j) > \eta \, \lvert V_i \rvert^2 \, \lvert V_j \rvert$ ise ikili *başarısız olur*. Başarısız olan her ikili için @prop:szrl-codegree-test içindeki gibi $X \subseteq V_i$ ve $Y \subseteq V_j$ bulun.
3. Başarısız olan bütün ikililerin, her iki sıralamayla, ağırlığı en çok $\varepsilon$ ise durun. Sonuç $\mathcal{P}$ bölüntüsüdür.
4. Aksi hâlde her parçayı, adım 2'de bulunan ve o parçanın içinde kalan bütün kümelerle kesin. Bu, yeni $\mathcal{P}$ bölüntüsünü verir. Adım 2'ye gidin.
:::

::: proposition prop:szrl-algorithm (Algoritma doğrudur)
@alg:szrl-partition, $2^{20} \, \varepsilon^{-21}$ sayısından daha az kesme turundan sonra durur ve sonucu $\varepsilon$-düzenli bir bölüntüdür.
:::

::: proof
Algoritma durduğunda, başarısız olmayan bütün ikililer @prop:szrl-codegree-test içindeki madde 1 gereğince $\varepsilon$-düzenlidir ve ötekilerin ağırlığı en çok $\varepsilon$ olur. Bir kesme turunda başarısız olan ikililerin ağırlığı $\varepsilon$ sayısından büyüktür. Bunların her biri için madde 2, $\lvert X \rvert \lvert Y \rvert (d(X, Y) - d)^2 > \left( \frac{\eta}{8} \right)^4 \lvert V_i \rvert \lvert V_j \rvert$ verir. @lem:szrl-energy-boost ispatı, tanıkların yerine bu kümeler konduğunda, enerjinin $\varepsilon \left( \frac{\eta}{8} \right)^4 = \varepsilon \left( \frac{\varepsilon^5}{32} \right)^4 = 2^{-20} \varepsilon^{21}$ sayısından daha fazla büyüdüğünü gösterir. Enerji en çok 1'dir.
:::

Bir ikili için bütün $c(u, v)$ sayılarını bulmak yaklaşık $a^2 b$ adım sürer ve bütün parça ikilileri üzerinden toplam, tur başına en çok $n^3$ olur. Demek ki sabit $\varepsilon$ için süre $n$ cinsinden polinomdur. `Step` fonksiyonu bir tur yapar.

## Uygulamada ne olur

$\eta = \frac{\varepsilon^5}{4}$ sayısı çok küçüktür: $\varepsilon = 0.25$ için yaklaşık $0.00024$'tür. @eq:szrl-sigma toplamının $u = v$ olan terimlerinin toplamı en az $a (d - d^2) b$ olur. Bu, $a < \frac{d - d^2}{\eta}$ ise $\eta a^2 b$ sayısından büyüktür; yani $d = \frac{1}{2}$ için $A$ içinde en çok 1000 köşesi olan her ikili başarısız olur. Bu yüzden küçük çizgeler için programı daha büyük bir $\eta$ sayısıyla çalıştırır ve enerjiye bakarız.

@fig:szrl-iteration içindeki, 80 köşelik üç gizli grubu olan çizgeyi alın. Gizli gruplara bölüntünün enerjisi $0.3107$'dir. Tablo, `Partition` fonksiyonunu $\varepsilon = 0.1$ ve $\eta = 0.02$ ile gösteriyor.

| tur | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| parça sayısı | 1 | 4 | 29 | 240 |
| enerji | 0.2209 | 0.2625 | 0.3159 | 0.4700 |

İki turdan sonra program yapıyı bulmuştur. Üçüncü tur sonucu bozar: küçük parçalardaki rastgele farklar yapı gibi görünür ve her köşe kendi başına bir parça olur. O zaman enerji, çizgenin yoğunluğu olan $0.4700$'dür.

`Greedy` fonksiyonu daha dikkatlidir. Her turda yalnızca bir ikiliyi, en büyük artışı veren ikiliyi keser. @fig:szrl-iteration bu fonksiyonun altı adımını gösteriyor. Üç adımdan sonra enerjisi $0.3098$ olan 8 parça vardır ve bu, gizli gruplara yakındır. Sonraki üç adımın toplam kazancı $0.004$'ten azdır. Böyle düzleşen bir eğri, yapının bulunduğunun uygulamadaki işaretidir.

::: pitfall pit:szrl-practice (Düzenlilik lemması ve veriler)
Bir hesaplamayı planlamak için lemmanın sabitlerini kullanmayın. Fikir yine de yararlıdır: ortak komşuların en çok saptığı yerde kesin ve enerji büyümeyi bıraktığında durun.
:::

::: check chk:szrl-computing
1. $A$ ve $B$ kümelerinin her birinin $k$ köşesi olsun ve aralarındaki ayrıtlar bir mükemmel eşleme oluştursun. $\sigma(A, B)$ sayısını bulun.
2. Test bir ikiliyi $\eta = 0.02$ ile kabul ediyor. Bu durumda @prop:szrl-codegree-test hangi $\varepsilon$ için ikilinin $\varepsilon$-düzenli olduğunu söyler?
3. @alg:szrl-partition algoritmasının 3. adımı ikililerin her iki sıralamayla ağırlığını kullanır. $(V_i, V_j)$ ikilisinin $j < i$ için testi neden $(V_j, V_i)$ hakkında da bir şey söyler?
:::
