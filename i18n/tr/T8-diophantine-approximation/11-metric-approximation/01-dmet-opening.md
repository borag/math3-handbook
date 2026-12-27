---
title: Rastgele bir sayı üzerine bahis
source: content/T8-diophantine-approximation/11-metric-approximation/01-dmet-opening.md
source_hash: "be069ed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir arkadaşınız $[0, 1)$ aralığından rastgele bir $\xi$ seçiyor. $q \geq 2$ olan sonsuz sayıda $\frac pq$ kesri için $\lvert\xi - \frac pq\rvert < \frac1{q^2\log q}$ ise siz kazanıyorsunuz. Bahse girer misiniz? Peki $q^2\log q$ yerine $q^2(\log q)^2$ olursa? Dirichlet teoremi gereğince (T1, @prop:cfr-dirichlet) $\frac1{q^2}$ hatası her irrasyonel sayı için mümkündür. Bahis bundan biraz daha fazlasını istiyor.

Bu bölümde $\alpha$, $\beta$, $\gamma$ ve $\xi$ gerçek sayılardır ve hiçbir harf cebirsel bir sayının yerine geçmez. Bir $\psi$ fonksiyonu, her $q \geq 1$ tam sayısı için bir $\psi(q) \geq 0$ sayısı verir. $E$'nin Lebesgue ölçüsü için $\operatorname{leb}(E)$ yazarız. $1$'den $q$'ya kadar olan tam sayılardan $q$ ile aralarında asal olanların sayısı için de $\varphi(q)$ yazarız.

::: definition def:dmet-approximable ($W(\psi)$ kümesi) {lean="none: Mathlib has this set on the circle as AddCircle.addWellApproximable"}
$q \geq 1$ için $A_q$, $q$ ile aralarında asal olan ve aşağıdaki eşitsizliği sağlayan bir $a$ tam sayısının bulunduğu bütün $\xi \in [0, 1)$ sayılarının kümesi olsun:
$$ \Bigl\lvert\xi - \frac aq\Bigr\rvert < \frac{\psi(q)}q . $$ {#eq:dmet-approximable}
$W(\psi)$, sonsuz sayıda $q$ için $A_q$ içinde bulunan bütün $\xi$ sayılarının kümesi olsun. Bu kümedeki sayılara $\psi$-yaklaşılabilir denir. $\psi(q) = q^{1-\tau}$ durumunda $W(\tau)$ yazarız.
:::

Verilen $\xi$ ve $q$ için yalnızca sonlu sayıda $a$, @eq:dmet-approximable eşitsizliğini sağlar. Demek ki $W(\psi)$, @eq:dmet-approximable eşitsizliğini sağlayan sonsuz sayıda sadeleşmiş $\frac aq$ kesri bulunan $\xi$ sayılarının kümesidir. $a$ tam sayısı negatif ya da $q$'dan büyük olabilir. $[0, 1)$ aralığının uçlarını birleştirip bir çember yapın. O zaman $A_q$, uzunluğu $2\psi(q)/q$ olan $\varphi(q)$ aralığın birleşimidir ve her sadeleşmiş kesrin çevresinde bir aralık vardır (@fig:dmet-intervals). Merkezler arasındaki uzaklıklar en az $\frac1q$ olur. Bu yüzden $\psi(q) \leq \frac12$ için aralıklar ayrıktır ve şu geçerlidir:
$$ \operatorname{leb}(A_q) = \frac{2\psi(q)\varphi(q)}q . $$ {#eq:dmet-measure}
$\psi(q) > \frac12$ için aralıklar örtüşebilir ve o zaman sağ taraf yalnızca bir üst sınırdır.

::: figure fig:dmet-intervals {fig=t8-dmet-intervals width=0.95}
$3 \leq q \leq 12$ için $A_q$ kümeleri, her $q$ için bir satır. Solda: $\psi(q) = \frac1{q\log q}$. Sağda: $\psi(q) = \frac1{q(\log q)^2}$. Bir sayının dikey doğrusu sonsuz sayıda satırla bir aralıkta kesişiyorsa o sayı bahsi kazanır.
:::

::: proposition prop:dmet-convergence (Yakınsak yarı) {lean="none: Mathlib has the first Borel-Cantelli lemma behind it as MeasureTheory.measure_limsup_atTop_eq_zero; the tie is not made yet"}
$\sum_q \psi(q)\frac{\varphi(q)}q < \infty$ ise $\operatorname{leb}(W(\psi)) = 0$ olur.
:::

::: proof
@eq:dmet-measure gereğince $\operatorname{leb}(A_q)$ ölçülerinin toplamı sonludur. Bu yüzden Borel-Cantelli lemması gereğince (N6, @prop:mct-borel-cantelli) hemen hemen her $\xi$ yalnızca sonlu sayıda $A_q$ içinde bulunur.
:::

::: example ex:dmet-bet (Bahsin iki toplamı)
İkinci bahis için $\psi(q) = \frac1{q(\log q)^2}$ olur. $\varphi(q) \leq q$ olduğundan @prop:dmet-convergence içindeki toplam en çok $\sum\frac1{q(\log q)^2} < \infty$ olur. Bu bahse girmeyin: hemen hemen her $\xi$ kaybeder.

Birinci bahis için toplam $\sum\frac{\varphi(q)}{q^2\log q}$ olur. $\frac{\varphi(q)}q$ çarpanı bazı $q$ değerleri için küçüktür ama ortalamada küçük değildir. $\Phi(x) = \sum_{n\leq x}\varphi(n)$ olsun. $\Phi(x) = \frac3{\pi^2}x^2 + O(x\log x)$ olduğundan (T1, @prop:arf-phi-sum) şunu elde ederiz:
$$ \Phi(2n) - \Phi(n) \geq \frac{n^2}2 \quad \text{bütün büyük değerler için: } n, $$ {#eq:dmet-phi-block}
çünkü $\frac9{\pi^2} = 0.91\ldots$. Bu yüzden $2^k < q \leq 2^{k+1}$ olan $q$ değerleri toplama en az $\frac{4^k}2 \cdot \frac1{4^{k+1}(k+1)\log2}$ ekler ve bu, bir sabit çarpı $\frac1{k+1}$ eder. Toplam ıraksar. Önerme şimdi hiçbir şey söylemez.

Aşağıda $q = 10$'dan $Q$'ya kadar uzunlukların toplamları ve aralıkların birleşiminin ölçüsü var. Aşağıdaki program bir alt sınır ve bir üst sınır verir ve bunlar yazılan bütün basamaklarda aynıdır.

| $Q$ | toplam, birinci | birleşim, birinci | toplam, ikinci | birleşim, ikinci |
| --- | --- | --- | --- | --- |
| $10$ | $0.0347\ldots$ | $0.0347\ldots$ | $0.0150\ldots$ | $0.0150\ldots$ |
| $30$ | $0.4989\ldots$ | $0.4864\ldots$ | $0.1808\ldots$ | $0.1808\ldots$ |
| $100$ | $0.8649\ldots$ | $0.7254\ldots$ | $0.2735\ldots$ | $0.2711\ldots$ |
| $300$ | $1.1250\ldots$ | $0.8260\ldots$ | $0.3244\ldots$ | $0.3150\ldots$ |
| $1000$ | $1.3578\ldots$ | $0.8833\ldots$ | $0.3615\ldots$ | $0.3442\ldots$ |

```go file=examples/T8/metric/dmet_union.go region=union
// UnionBounds returns a lower and an upper bound for the measure of the union
// of A_q for from <= q <= to. All ends are integers in units of 2^-52, rounded
// inwards for the lower bound and outwards for the upper bound. The intervals
// must lie in (0, 1).
func UnionBounds(from, to int, psi func(int) float64) (lo, hi float64) {
    const unit = 1 << 52
    var in, out [][2]int64
    for q := from; q <= to; q++ {
        w := psi(q) / float64(q) * unit
        less, more := int64(w*(1-1e-12)), int64(w*(1+1e-12))+1
        for a := 1; a < q; a++ {
            if gcd(a, q) == 1 {
                floor := int64(a) * unit / int64(q)
                in = append(in, [2]int64{floor + 1 - less, floor + less})
                out = append(out, [2]int64{floor - more, floor + 1 + more})
            }
        }
    }
    return float64(length(in)) / unit, float64(length(out)) / unit
}

// length returns the length of a union of intervals: sort them by their left
// ends, and add what each interval has to the right of all earlier ones.
func length(v [][2]int64) (sum int64) {
    slices.SortFunc(v, func(x, y [2]int64) int { return cmp.Compare(x[0], y[0]) })
    end := int64(math.MinInt64)
    for _, x := range v {
        sum += max(0, x[1]-max(x[0], end))
        end = max(end, x[1])
    }
    return sum
}
```
:::

Birinci birleşim çemberi dolduruyor gibi görünüyor. İspatlamamız gereken budur ve ıraksak bir toplam bunun için yeterli değildir. Bütün $A_q$ kümeleri ölçüsü $\frac12$ olan aynı küme olsaydı, toplam ıraksardı ve sayıların yarısı kaybederdi. İki olgu yardımcı olur. $W(\psi)$ kümesinin ölçüsü yalnızca $0$ ya da $1$ olabilir (@sec:dmet-zero-one) ve $A_q$ ile $A_r$ kümeleri ortalamada fazla örtüşmez (@sec:dmet-duffin-schaeffer).

::: check chk:dmet-opening
1. Bütün $q$ için $\psi(q) = 1$ olsun. $W(\psi)$ kümesini bulun.
2. $\frac12$ sayısı, $W(\psi)$ kümesinde midir? Burada $\psi(q) = \frac1{q\log q}$, $q \geq 2$.
3. $q$ sayısı $2$'nin bir kuvveti ise $\psi(q) = \frac1{100}$, diğer durumlarda $\psi(q) = 0$ olsun. @prop:dmet-convergence içindeki toplam yakınsar mı?
:::
