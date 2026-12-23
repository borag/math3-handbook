---
title: "Sıçramalardan ve saatlerden zincirler"
source: content/P4-stochastic-processes/06-chains-queues/02-ctq-construction.md
source_hash: "e261da11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S$ sayılabilir bir küme ve $Q$, $S$ üzerinde bir [[q-matrix|Q-matrisi]] olsun (@def:mkv-q-matrix). Yani $q(x, y) \ge 0$, $x$'ten $y \ne x$'e sıçramaların hızıdır ve $q(x) = -q(x, x) = \sum_{y \ne x} q(x, y)$ sonludur. $\sup_x q(x) = \infty$ olmasına izin veririz. $(Y_n)$ sıçrama zincirinin matrisi $\Pi$'dir ve sıçrama zinciri verildiğinde $S_1, S_2, \ldots$ kalma süreleri bağımsızdır, $S_n \sim \operatorname{Exp}(q(Y_{n-1}))$ ile (@def:mkv-jump-chain). Sıçrama zamanları $J_0 = 0$ ve $J_n = S_1 + \cdots + S_n$'dir.

$q(x) = 0$ olan bir $x$ durumu yutucudur. Orada kalma süresi $\infty$'dur. Sıçrama zinciri o zaman $x$'i tekrarlar, ama bu adımlar hiç görülmez.

## Patlama zamanı {#sec:ctq-explosion-time}

Sonlu bir kümede $J_n \to \infty$'dur. Sonsuz bir kümede kalma sürelerinin toplamı sonlu olabilir.

::: definition def:ctq-explosion-time (Patlama zamanı)
Zincirin **patlama zamanı** (explosion time) şudur:
$$ \zeta = \lim_{n \to \infty} J_n = \sum_{n=1}^{\infty} S_n \in (0, \infty] . $$
$\zeta < \infty$ ise yol patlar. Bir $x \in S$ için $\mathbb{P}_x(\zeta < \infty) > 0$ ise $Q$ Q-matrisi patlamalıdır, aksi hâlde patlamasızdır.
:::

::: lean def:ctq-explosion-time
:::

$\zeta$'da sonsuz sayıda sıçrama olmuştur ve hızlar zincirin nereye gitmesi gerektiğini söylemez. Zinciri orada durdururuz (@fig:ctq-construction).

::: definition def:ctq-minimal-chain (Minimal zincir)
$\partial$, $S$'nin dışında bir nokta olsun. Q-matrisi $Q$ olan **minimal zincir** (minimal chain) şu süreçtir:
$$ X_t = Y_n \ \text{ şu zamanlar için: } J_n \le t < J_{n+1}, \qquad X_t = \partial \ \text{ şu zamanlar için: } t \ge \zeta . $$
Geçiş matrisleri, $x, y \in S$ ve $t \ge 0$ için $P_t(x, y) = \mathbb{P}_x(X_t = y)$'dir.
:::

::: lean def:ctq-minimal-chain
:::

$\partial$ noktası bir durum değildir ve $P_t$ matrisleri ondan söz etmez. Dolayısıyla satır toplamları $1$'den küçük olabilir:
$$ \sum_{y \in S} P_t(x, y) = \mathbb{P}_x(\zeta > t) \le 1 . $$ {#eq:ctq-row-sum}
Bütün satır toplamları bütün $t$'ler için ancak ve ancak $Q$ patlamasız ise $1$'dir. “Minimal” sözcüğünü @thm:ctq-backward açıklar.

::: figure fig:ctq-construction {fig=p4-ctq-construction width=1.0}
Minimal zincirin bir yolu. $Y_0, Y_1, \ldots$ sıçrama zinciri basamakların yüksekliklerini, $S_1, S_2, \ldots$ kalma süreleri uzunluklarını verir. Yol sağdan sürekli olduğundan, dolu noktalar yola aittir.
:::

Tanım bir algoritmadır. @alg:mkv-gillespie sonlu matrisli bir zinciri çalıştırır. Sayılabilir bir küme için, bir durumdan çıkan sıçramaları bir fonksiyon listeler. `visit` fonksiyonu çalıştırmayı, örneğin yüksek bir düzeyde, bitirebilir. Patlamalı bir zincir buna ihtiyaç duyar, çünkü döngü ufka hiç ulaşmazdı.

::: algorithm alg:ctq-gillespie (Sayılabilir bir küme üzerinde bir zinciri çalıştırma)
```go file=examples/P4/queues/queues.go region=gillespie
// Rates lists the states that a chain can jump to from x, and the rate of each jump.
type Rates[S any] func(x S) (to []S, rate []float64)

// Run follows the minimal chain from x. It calls visit with each state, the time of entry and the time of the next
// jump. It stops at the horizon, in a state of rate 0, or when visit returns false.
func Run[S any](rates Rates[S], x S, horizon float64, rng *rand.Rand, visit func(x S, in, out float64) bool) {
    for t := 0.0; t < horizon; {
        to, rate := rates(x)
        q := 0.0
        for _, r := range rate {
            q += r
        }
        out := horizon
        if q > 0 {
            out = min(t+rng.ExpFloat64()/q, horizon)
        }
        if !visit(x, t, out) || out == horizon {
            return
        }
        u := rng.Float64() * q
        i := 0
        for ; i < len(rate)-1 && u >= rate[i]; i++ {
            u -= rate[i]
        }
        t, x = out, to[i]
    }
}
```
:::

::: lean alg:ctq-gillespie
:::

## Markov özelliği {#sec:ctq-markov}

$\mathcal{F}_t$, $s \le t$ olan $X_s$'lerin ürettiği $\sigma$-cebiri olsun.

::: lemma lem:ctq-markov (Minimal zincirin Markov özelliği) {lean="none: Mathlib has no continuous-time Markov chains and no Markov property for them"}
$s \ge 0$ ve $x \in S$ olsun. $\mathcal{F}_s$ ve $X_s = x$ verildiğinde $(X_{s+t})_{t \ge 0}$ süreci, $x$'ten başlayan, Q-matrisi $Q$ olan bir minimal zincirdir. Dolayısıyla $P_{s+t} = P_s P_t$'dir. Ayrıca $h \ge 0$ ve $x, y \in S$ için
$$ P_h(x, x) \ge e^{-q(x) h}, \qquad |P_{t+h}(x, y) - P_t(x, y)| \le 1 - e^{-q(x) h} . $$ {#eq:ctq-continuity}
:::

::: proof
$A$, $s$'ye kadar olan sonlu sayıda zamanda $X_{s_1}, \ldots, X_{s_k}$ değerlerini belirleyen bir olay olsun. Böyle olaylar $\mathcal{F}_s$'yi üretir ve kesişim altında kapalıdır. $B_n = \{J_n \le s < J_{n+1}, Y_n = x\}$ üzerinde $A$ olayı yalnızca $Y_0, \ldots, Y_n$ ve $S_1, \ldots, S_n$'ye bağlıdır. Bu değişkenler, $J_n \le s$ ve $Y_n = x$ ile, verildiğinde $B_n$ olayı $S_{n+1} > s - J_n$ olduğunu söyler. $S_{n+1}$ kalma süresinin dağılımı $\operatorname{Exp}(q(x))$'tir. Belleksizlik özelliği (@thm:exponential-memoryless) gereğince, $B_n$ üzerinde geriye kalan $S_{n+1} - (s - J_n)$'nin dağılımı yine $\operatorname{Exp}(q(x))$'tir. $q(x) = 0$ ise ikisi de $\infty$'dur. Sonraki sıçramalar ve kalma süreleri $S_{n+1}$'e bağlı değildir ve $Y_n = x$'ten başlayan kuruluşun kurallarını izler. Dolayısıyla $A \cap B_n$ üzerinde $s$'den sonraki süreç $x$'ten başlayan bir minimal zincirdir. $n$ üzerinden toplayın.

$A$ bütün uzay ve $X_0 = x$ iken bu, $P_{s+t}(x, y) = \sum_z P_s(x, z) P_t(z, y)$ verir. @eq:ctq-continuity içindeki birinci sınır geçerlidir, çünkü $S_1 > h$ olan bir zincir $h$ anında hâlâ $x$'tedir. İkincisi için şunu yazın:
$$ P_{t+h}(x, y) - P_t(x, y) = \big(P_h(x, x) - 1\big) P_t(x, y) + \sum_{z \ne x} P_h(x, z) P_t(z, y) . $$
Birinci terim $[-(1 - P_h(x, x)), 0]$'da, ikincisi $[0, 1 - P_h(x, x)]$'tedir.
:::

Demek ki her $x, y$ çifti için $t \mapsto P_t(x, y)$ fonksiyonu süreklidir ve bütün $t$'ler için $P_t(x, x) > 0$'dır. Rastgele zamanlarda bir yeniden başlatmaya da ihtiyacımız var. $H$ bir $J_N$ sıçrama zamanı olsun; burada $N$, $(Y_n, S_n)$ çiftlerinin dizisinin bir [[stopping-time|durma zamanıdır]]. Bu çiftler ayrık zamanlı bir Markov zinciri oluşturur. Ayrık zamandaki [[strong-markov-property|güçlü Markov özelliği]] (@thm:mkv-strong-markov) gereğince, $\{H < \infty\}$ üzerinde $H$'den sonraki süreç, $X_H$ verildiğinde, $X_H$'den başlayan ve $H$'ye kadarki geçmişten bağımsız olan bir minimal zincirdir.

::: example ex:ctq-first-rates (Akılda tutulacak iki zincir)
$\{1, 2, 3, \ldots\}$ üzerindeki bir saf doğum zinciri yalnızca $n$'den $n + 1$'e, $b_n > 0$ hızıyla sıçrar. $b_n = n$ için bu, hızı $1$ olan **Yule süreci**dir (Yule process) ve $(N_t)$ ile yazılır: $n$ bireyin her biri, ötekilerden bağımsız olarak, $1$ hızıyla ikiye bölünür. İkinci zincirde $b_n = n^2$'dir. Her iki hâlde de $Y_n = Y_0 + n$'dir ve bütün rastgelelik saatlerdedir.
:::

::: check chk:ctq-construction
1. $x$ durumu için $q(x) = 0$'dır. Bütün $y$ ve $t$'ler için $P_t(x, y)$'yi bulun.
2. $Q$, $x$'ten başlayarak patlamalı ise, $P_t$'nin $x$ satırının toplamı hangi $t$'ler için $1$'in altında olabilir?
3. Bir zincirde $q(x) = 2$'dir. $0.1$ uzunluğunda bir sürede $P_t(x, y)$'nin olabilecek en büyük değişimi nedir?
:::
