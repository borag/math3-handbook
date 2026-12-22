---
title: "Rastgele çizgenin iki modeli"
source: content/D4-probabilistic-method/04-random-graphs/01-gnp-opening.md
source_hash: "5e6993a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D3, Bölüm 5, $[n] = \{1, \dots, n\}$'nin $N = \binom{n}{2}$ ikilisinin her biri için bir para atarak bir rastgele çizge kurdu. @lem:vcol-random-pairs gereğince, $f$ ikiliden oluşan sabit bir kümenin ikililerinin hepsi $p^f$ olasılıkla ayrıttır. Burada asıl nesne bu uzaydır; yanında, ayrıt sayısını sabitleyen ikinci bir model vardır.

::: definition def:gnp-model (Binom ve düzgün rastgele çizgeler)
$n \ge 1$ ve $N = \binom{n}{2}$ olsun.

1. $0 \le p \le 1$ olsun. $[n]$ üzerinde, $N$ ikilinin her birinin öteki ikililerden bağımsız olarak $p$ olasılıkla ayrıt olduğu $G(n, p)$ rastgele çizgesine **binom rastgele çizge** (binomial random graph) denir.
2. $m$, $0 \le m \le N$ olan bir tam sayı olsun. $[n]$ üzerindeki $m$ ayrıtlı $\binom{N}{m}$ çizge arasından düzgün dağılımla seçilen $G(n, m)$ çizgesine **düzgün rastgele çizge** (uniform random graph) denir.

$[n]$ üzerindeki çizgelerin bir özelliği, köşe kümesi $[n]$ olan çizgelerden oluşan bir $Q$ kümesidir. $\mathbb{P}_p(Q) = \mathbb{P}(G(n, p) \in Q)$ yazarız.
:::

::: lean def:gnp-model
:::

Binom modeli E. N. Gilbert'in, düzgün model P. Erdős ve A. Rényi'nindir. [Erdős-Rényi rastgele çizgesi]{.idx} adı çoğu zaman ikililerin bağımsız olduğu birinci modeli gösterir.

## Ayrıtların sayısı

Ayrıtların sayısı $e(G(n, p))$, beklenen değeri $p$ olan $N$ bağımsız göstergenin toplamıdır, dolayısıyla
$$ \mathbb{E}\, e(G(n, p)) = pN , \qquad \operatorname{Var} e(G(n, p)) = N p (1 - p) . $$ {#eq:gnp-edges}
$pN$ büyük olduğunda standart sapma beklenen değerin yanında küçüktür ve $G(n, p)$, $m$ değeri $pN$'ye yakın olan $G(n, m)$'ye benzer.

::: lemma lem:gnp-conditional (Ayrıt sayısı verildiğinde binom modeli) {lean="none: conditional laws of `G(n, p)`; Mathlib has no API for them"}
$0 < p < 1$ ve $0 \le m \le N$ için, $e(G(n, p)) = m$ verildiğinde $G(n, p)$'nin dağılımı $G(n, m)$'nin dağılımıdır.
:::

::: proof
$m$ ayrıtlı her çizgenin $G(n, p)$ içindeki olasılığı $p^m (1 - p)^{N - m}$'dir ve bu, hepsi için aynıdır.
:::

::: example ex:gnp-edge-count (G(100, 0.05)'in ayrıtları)
$n = 100$ ve $p = 0.05$ olsun. O zaman $N = 4950$, ayrıtların beklenen sayısı $247.5$ ve varyans $4950 \cdot 0.05 \cdot 0.95 = 235.125$'tir, dolayısıyla standart sapma yaklaşık $15.3$'tür. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince
$$ \mathbb{P}\big( \lvert e(G(100, 0.05)) - 247.5 \rvert \ge 50 \big) \le \frac{235.125}{50^2} < 0.095 . $$
Demek ki örneklerin $\%90$'ından fazlasının ayrıt sayısı 198 ile 297 arasındadır. Normal yaklaşım, 218 ile 277 arası için yaklaşık $\%95$ verir.
:::

## Asimptotik önermeler

Teoremler, $p = p(n)$ ve $m = m(n)$ ile, $n \to \infty$ durumu hakkındadır. Bir olay, olasılığı 1'e yakınsadığında yüksek olasılıkla (whp) gerçekleşir. O zaman bir $Q$ özelliği, $Q_n$ özelliklerinin bir dizisidir.

Modeller uyuşmayabilir: “tam olarak $m$ ayrıt” özelliği $G(n, m)$'de 1 olasılıkla, $pN = m$ olan $G(n, p)$'de ise yaklaşık $1 / \sqrt{2 \pi m (1 - p)}$ olasılıkla sağlanır. Modeller, artan $Q$ özellikleri için uyuşur: $Q$ içindeki bir çizgeye ayrıt eklemek $Q$ içinde bir çizge verir.

::: lemma lem:gnp-process (Bir ayrıt ekleme) {lean="none: the random graph process is not modeled"}
$0 \le m < N$ olsun ve $G'$, ayrıt olmayan $N - m$ ikiliden düzgün dağılımla seçilen bir ayrıt daha eklenmiş $G(n, m)$ olsun. O zaman $G'$'nün dağılımı $G(n, m + 1)$'in dağılımıdır. Dolayısıyla artan bir $Q$ özelliği için $\mathbb{P}(G(n, m) \in Q) \le \mathbb{P}(G(n, m + 1) \in Q)$ olur.
:::

::: proof
$m + 1$ ayrıtlı bir $F$ çizgesi, $m$ ayrıtlı $m + 1$ çizgeden elde edilir. Bunların her biri $1 / \binom{N}{m}$ olasılıkla $G(n, m)$'dir ve o zaman eksik ayrıt $1/(N - m)$ olasılıkla seçilir. Dolayısıyla
$$ \mathbb{P}(G' = F) = \frac{m + 1}{\binom{N}{m} (N - m)} = \frac{1}{\binom{N}{m + 1}} , $$
ve bu, her $F$ için aynıdır. $G'$, $G(n, m)$'yi içerdiğinden, artan $Q$ için $G(n, m) \in Q$ ise $G' \in Q$ olur.
:::

İspat, $G(n, m)$'yi aynı olasılık uzayında $G(n, m + 1)$'in içine koyar; bu bir [[coupling|bağlaşımdır]] (@def:coupling).

::: proposition prop:gnp-models (Bir modelden ötekine) {lean="none: asymptotic comparison of the two models; the proof is long"}
$\omega = \omega(n) \to \infty$ ve $Q = (Q_n)$ bir özellikler dizisi olsun.

1. $0 < p < 1$, $n$'ye bağlı olsun. $\lvert k - pN \rvert \le \omega \sqrt{pN}$ olan $k$ tam sayıları için düzgün olarak $\mathbb{P}(G(n, k) \in Q_n) \to 1$ ise $\mathbb{P}_p(Q_n) \to 1$ olur.
2. $Q$ artan olsun ve $m = m(n)$, $\omega \le \sqrt{m}$ ve $m < N$ koşullarını sağlasın. $p = (m - \omega \sqrt{m})/N$ koyun. $\mathbb{P}_p(Q_n) \to 1$ ise $\mathbb{P}(G(n, m) \in Q_n) \to 1$ olur.
:::

::: proof
$X = e(G(n, p))$ olsun. @lem:gnp-conditional ve toplam olasılık kuralı gereğince
$$ \mathbb{P}_p(Q_n) = \sum_{k = 0}^{N} \mathbb{P}(X = k) \, \mathbb{P}(G(n, k) \in Q_n) . $$ {#eq:gnp-total}

Madde 1. $W$, $\lvert k - pN \rvert \le \omega \sqrt{pN}$ olan $k$'lerin kümesi, $\mu$ de $k \in W$ üzerinden $\mathbb{P}(G(n, k) \in Q_n)$ değerlerinin en küçüğü olsun. Varsayım gereği $\mu \to 1$'dir. @eq:gnp-total ve Chebyshev eşitsizliği gereğince
$$ \mathbb{P}_p(Q_n) \ge \mu \, \mathbb{P}(X \in W) \ge \mu \Big( 1 - \frac{N p (1 - p)}{\omega^2 p N} \Big) \ge \mu \Big( 1 - \frac{1}{\omega^2} \Big) \to 1 . $$

Madde 2. @lem:gnp-process gereğince $k \le m$ için $\mathbb{P}(G(n, k) \in Q_n) \le \mathbb{P}(G(n, m) \in Q_n)$ olur. @eq:gnp-total toplamını $k = m$'de ayırın:
$$ \mathbb{P}_p(Q_n) \le \mathbb{P}(G(n, m) \in Q_n) + \mathbb{P}(X > m) . $$
$X$'in beklenen değeri $m - \omega \sqrt{m}$, varyansı en çok $m$'dir, dolayısıyla Chebyshev eşitsizliği gereğince $\mathbb{P}(X > m) \le 1/\omega^2$ olur. Demek ki $\mathbb{P}(G(n, m) \in Q_n) \ge \mathbb{P}_p(Q_n) - 1/\omega^2 \to 1$.
:::

Bundan sonra $G(n, p)$'de çalışırız; 2. madde sonuçları $G(n, m)$'ye taşır.

## G(n, p)'den örnek alma

Her ikili için bir para atmak $N$ süre tutar. $p = c/n$ olduğunda yalnızca yaklaşık $cn/2$ ayrıt vardır, bu yüzden ayrıt olmayan ikililerin üzerinden atlarız. İkililerin sabit bir sırasında, bir sonraki ayrıttan önceki ayrıt olmayan ikililerin sayısı $J$'nin dağılımı, her ayrıttan sonra bağımsız olarak, $\mathbb{P}(J = j) = (1 - p)^j p$'dir. $U$, $(0, 1]$ üzerinde düzgün dağılımlıysa $\lfloor \ln U / \ln(1 - p) \rfloor$'nin dağılımı budur, çünkü
$$ \mathbb{P}\Big( \Big\lfloor \frac{\ln U}{\ln (1 - p)} \Big\rfloor \ge j \Big) = \mathbb{P}\big( U \le (1 - p)^j \big) = (1 - p)^j . $$

::: algorithm alg:gnp-sample (Geometrik atlamalarla G(n, p)'den örnek alma)
1. ikilileri $0 \le w < v < n$ olmak üzere $\{w, v\}$ olarak, önce $v$'ye sonra $w$'ye göre sıralayarak listeleyin ve ilk ikilinin öncesinden başlayın
2. tekrarlayın: $(0, 1]$ üzerinde düzgün dağılımlı bir $U$ çekin ve $\lfloor \ln U / \ln (1 - p) \rfloor$ ikili atlayın; geriye bir ikili kaldıysa bir sonraki ikiliyi ayrıt olarak alın, kalmadıysa durun
3. ayrıtları döndürün
:::

`Sample` programı konumu $\{w, v\}$ ikilisi olarak tutar; $w$, $v - 1$'i geçince bir sonraki $v$'ye geçer. Çok küçük bir $p$, $\ln(1 - p) = 0$ vermesin diye `Log1p` kullanır ve bir atlama bütün ikilileri geçince durur.

```go file=examples/D4/gnp/gnp.go region=sample
lq := math.Log1p(-p)
pairs := float64(n) * float64(n-1) / 2
v, w := 1, -1
for v < n {
    r := 1 - rng.Float64() // r lies in (0, 1]
    s := math.Floor(math.Log(r) / lq)
    if s >= pairs { // the skip passes the last pair
        break
    }
    w += 1 + int(s)
    for w >= v && v < n {
        w -= v
        v++
    }
    if v < n {
        edges = append(edges, Edge{w, v})
    }
}
```

İç döngünün her geçişi $v$'yi artırır, dış döngünün öteki her geçişi de bir ayrıt verir; dolayısıyla süre yaklaşık $n + pN$'dir: $n = 10^6$ ve $p = 2/n$ için $5 \cdot 10^{11}$ yerine yaklaşık $2 \cdot 10^6$ adım.

::: check chk:gnp-opening
1. $G(4, 1/2)$'nin hiç ayrıtı olmaması olasılığı kaçtır? $G(4, 3)$'ün bir üçgen olması olasılığı kaçtır?
2. “Çizgenin en çok 10 ayrıtı vardır” özelliği artan mıdır? @prop:gnp-models önermesinin hangi maddesi ona uygulanır?
3. $p = 1/2$ ile @alg:gnp-sample algoritmasında ilk iki ikilinin atlanması ve üçüncüsünün ayrıt olması olasılığı kaçtır?
:::
