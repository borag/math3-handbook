---
title: "Pozitif ve sıfır kalıcılık"
source: content/P4-stochastic-processes/02-countable-chains/05-cmc-positive.md
source_hash: "7130b5cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kalıcı bir durum $1$ olasılıkla geri döner, ama geri dönmenin ortalama zamanı sonsuz olabilir. P1, kalıcı bir duruma, $m_x$ ortalama dönüş zamanı sonlu olduğunda pozitif kalıcı dedi (@def:positive-recurrent). Öteki hâl burada kendi adını alır, çünkü sayılabilir bir kümede $\mathbb{Z}$ üzerindeki yürüyüş kadar basit zincirlerin başına gelir.

::: definition def:cmc-null-recurrent (Sıfır kalıcı durum)
Kalıcı bir $x$ durumuna, $m_x = \mathbb{E}_x[\tau_x^+] = \infty$ ise **sıfır kalıcı durum** (null recurrent state) denir.
:::

::: lean def:cmc-null-recurrent
:::

@eq:cmc-visit-fraction gereğince sıfır kalıcı bir durum sonsuz kez, ama $0$'a yakınsayan bir hızla ziyaret edilir. Bu kısmın teoremi pozitif kalıcılığı durağan dağılımlara bağlar.

::: theorem thm:cmc-positive-recurrence (Durağan dağılımlar ve pozitif kalıcılık) {lean="none: the proof needs recurrence theory and the strong Markov property for chains, which Mathlib does not have"}
$P$ indirgenemez olsun. Aşağıdakiler denktir.

1. En az bir durum pozitif kalıcıdır.
2. Her durum pozitif kalıcıdır.
3. $P$'nin bir durağan dağılımı vardır.

Bu durumda $\pi$ durağan dağılımı biriciktir ve
$$ \pi(x) = \frac{1}{m_x} \quad \text{her bir durum için: } x \in S . $$ {#eq:cmc-kac}
:::

::: proof
$x$ pozitif kalıcı olsun. @prop:markov-recurrence-class gereğince bütün durumlar kalıcıdır. @thm:cmc-invariant-measure gereğince $\mu_x$ değişmezdir ve @eq:cmc-excursion-mass gereğince toplam kütlesi $m_x < \infty$'dur. Dolayısıyla $\mu_x / m_x$ bir durağan dağılımdır ve 1, 3'ü gerektirir.

$\pi$ bir durağan dağılım olsun. Önce zincirin geçici olduğunu varsayın. Bütün $x$ ve $y$'ler için ilk geçiş ayrışımı (@eq:mkv-first-passage) $\sum_n P^n(x, y) \le 1 + \sum_n P^n(y, y)$ verir; bu, @thm:recurrence-criterion gereğince sonludur. Dolayısıyla $n \to \infty$ iken $P^n(x, y) \to 0$'dır. $\pi(y) = \sum_x \pi(x) P^n(x, y)$'de her terim en çok $\pi(x)$'tir ve $\sum_x \pi(x) = 1$'dir. Toplamlar için baskın yakınsaklıkla her $y$ için $\pi(y) = 0$'dır; bu olanaksızdır. Demek ki zincir kalıcıdır. $x$'i sabitleyin. @thm:cmc-invariant-measure gereğince, $\pi(x) > 0$ ile, $\pi = \pi(x) \mu_x$'tir. @eq:cmc-excursion-mass ile $S$ üzerinden toplayın: $1 = \pi(x) m_x$. Dolayısıyla her $x$ için $m_x = 1/\pi(x) < \infty$'dur ve 3, 2'yi gerektirir. Aynı özdeşlik @eq:cmc-kac eşitliğini ve tekliği verir. İfade 2, ifade 1'i hemen gerektirir.
:::

@eq:cmc-kac formülüne **Kac formülü** (Kac's formula) denir: bir duruma ortalama dönüş zamanı, onun durağan olasılığının tersidir. P1 bunu sonlu zincirler için ispatladı (@thm:stationary-exists-unique). Yağmur zinciri için, @ex:cmc-rain-excursions örneğinin gezintilerden hesapladığı gibi, $m_{\text{yağışlı}} = 1343/269 \approx 4.993$ ve $m_{\text{kuru}} = 1343/1074 \approx 1.2505$ verir.

@thm:cmc-positive-recurrence gereğince pozitif kalıcılık bir sınıf özelliğidir, sıfır kalıcılık da öyledir. Dolayısıyla indirgenemez bir zincir üç türden yalnız birindendir: geçici, sıfır kalıcı ya da pozitif kalıcı. Teorem bir test de verir. İndirgenemez kalıcı bir zincir ancak ve ancak bir değişmez ölçünün toplam kütlesi sonluysa pozitif kalıcıdır, çünkü bütün değişmez ölçüleri bunlardan birinin katlarıdır (@thm:cmc-invariant-measure).

## Basit rastgele yürüyüş

$\mathbb{Z}$ üzerindeki basit rastgele yürüyüş için $\lambda(x) = 1$ değişmez ölçüsünün toplam kütlesi sonsuzdur, dolayısıyla yürüyüş, @ex:markov-walk-null örneğindeki gibi, sıfır kalıcıdır. Dönüş zamanının kuyruğu, onun ne kadar yavaş geri döndüğünü gösterir.

::: proposition prop:cmc-srw-null (Z üzerindeki yürüyüşün dönüş zamanı) {lean="none: this library has not stated the null recurrence and the law of the return time yet"}
$\mathbb{Z}$ üzerindeki basit rastgele yürüyüş ve her $n \ge 1$ için
$$ \mathbb{P}_0(\tau_0^+ > 2n) = \binom{2n}{n} 4^{-n} , \qquad \frac{1}{2 \sqrt{n}} \le \binom{2n}{n} 4^{-n} \le \frac{1}{\sqrt{2n + 1}} . $$ {#eq:cmc-srw-tail}
Özel olarak $m_0 = \infty$'dur ve $0$ sıfır kalıcıdır.
:::

::: proof
$u_n = P^{2n}(0, 0) = \binom{2n}{n} 4^{-n}$ ve $g_n = \mathbb{P}_0(\tau_0^+ = 2n)$ olsun. Dönüş zamanı çift sayıdır ve ilk geçiş ayrışımı (@eq:mkv-first-passage) $n \ge 1$ için $u_n = \sum_{m=1}^{n} g_m u_{n-m}$ biçimini alır. $0 \le s < 1$ için $U(s) = \sum_{n \ge 0} u_n s^n$ ve $G(s) = \sum_{n \ge 1} g_n s^n$ ile bu, $U = 1 + G U$ der. Newton'un binom serisi $\binom{2n}{n} 4^{-n} = (-1)^n \binom{-1/2}{n}$ verir, dolayısıyla $U(s) = (1 - s)^{-1/2}$ ve $G(s) = 1 - (1 - s)^{1/2}$'dir. $t_n = \mathbb{P}_0(\tau_0^+ > 2n) = 1 - g_1 - \cdots - g_n$ olsun. O zaman
$$ \sum_{n \ge 0} t_n s^n = \frac{1 - G(s)}{1 - s} = (1 - s)^{-1/2} = U(s) , $$
ve katsayılar uyuşur: $t_n = u_n$.

Sınırlar için $u_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$ yazın. $(2k - 1)(2k + 1) \le (2k)^2$ olduğundan $u_n^2$'nin her çarpanı $\big(\frac{2k - 1}{2k}\big)^2 \le \frac{2k - 1}{2k + 1}$ eşitsizliğini sağlar ve sağ tarafların çarpımı teleskopik olarak $\frac{1}{2n + 1}$'e sadeleşir. $(2k - 1)^2 \ge 2k (2k - 2)$ olduğundan $k \ge 2$ olan her çarpan en az $\frac{2k - 2}{2k} = \frac{k - 1}{k}$'dir ve $k = 1$ olan çarpan $\frac14$'tür. Dolayısıyla $u_n^2 \ge \frac14 \cdot \frac1n$'dir. Özel olarak $\mathbb{P}_0(\tau_0^+ = \infty) = \lim_n t_n = \lim_n u_n = 0$'dır, dolayısıyla $0$ kalıcıdır. Son olarak $m_0 = \sum_{k \ge 0} \mathbb{P}_0(\tau_0^+ > k) \ge \sum_{n \ge 1} \frac{1}{2\sqrt{n}} = \infty$'dur.
:::

Stirling formülü $\binom{2n}{n} 4^{-n} \sim 1/\sqrt{\pi n}$ verir (@fig:cmc-return-tail). Demek ki yürüyüş, $2n$ adımdan sonra, yaklaşık $1/\sqrt{\pi n}$ olasılıkla hâlâ $0$'dan uzaktadır. Gezintilerin yarısı $2$ anına kadar geri döner, ama yaklaşık $56$'da biri $2000$ adımdan sonra hâlâ uzaktadır.

::: figure fig:cmc-return-tail {fig=p4-cmc-return-tail width=1.0}
Basit rastgele yürüyüşün dönüş zamanının $\mathbb{P}_0(\tau_0^+ > 2n)$ kuyruğu, logaritmik ölçeklerde. Çizgi, $\binom{2n}{n} 4^{-n}$ kesin değeridir ve büyük $n$ için, eğimi $-\frac12$ olan bir doğruya, $1/\sqrt{\pi n}$'ye yaklaşır. Noktalar, numpy tohumu $6$ ile $10^5$ gezintiden $2n$'den uzun sürenlerin oranlarıdır.
:::

## Doğum-ölüm zincirleri

$\mathbb{N}$ üzerindeki bir doğum-ölüm zinciri her adımda en çok $1$ kadar hareket eder. Bu zincir için
$$ P(k, k + 1) = p_k , \qquad P(k, k - 1) = q_k , \qquad P(k, k) = 1 - p_k - q_k , $$ {#eq:cmc-birth-death}
ayrıca $q_0 = 0$, $k \ge 0$ için $p_k > 0$, $k \ge 1$ için $q_k > 0$ ve bütün $k$'ler için $p_k + q_k \le 1$'dir (@fig:cmc-birth-death). Zincir indirgenemezdir. @eq:cmc-reflected-walk yansıtılmış yürüyüşü $p_k = p$, $q_k = 1 - p$ durumudur. P3, aynı zincirlerin sürekli zamandaki durağan dağılımlarını buldu (@prop:mkv-birth-death-stationary).

::: figure fig:cmc-birth-death {fig=p4-cmc-birth-death width=1.0}
$\mathbb{N}$ üzerinde bir doğum-ölüm zinciri. $k$'den $p_k$ olasılıkla yukarı, $q_k$ olasılıkla aşağı adım atar ve $r_k = 1 - p_k - q_k$ olasılıkla kalır.
:::

::: proposition prop:cmc-birth-death (Doğum-ölüm zincirlerinin pozitif kalıcılığı) {lean="none: this library has not stated the part on positive recurrence yet"}
$w_0 = 1$ ve $k \ge 1$ için $w_k = \prod_{j=1}^{k} p_{j-1} / q_j$ olsun. O zaman $w$, @eq:cmc-birth-death zincirinin bir değişmez ölçüsüdür. Zincir ancak ve ancak $\sum_k w_k < \infty$ ise pozitif kalıcıdır ve o zaman $\pi(k) = w_k / \sum_j w_j$'dir.
:::

::: proof
Tanım gereğince her $k \ge 0$ için $w_k p_k = w_{k+1} q_{k+1}$'dir. $y \ge 1$'de @eq:cmc-invariant içindeki toplam
$$ w_{y-1} p_{y-1} + w_y (1 - p_y - q_y) + w_{y+1} q_{y+1} = w_y q_y + w_y (1 - p_y - q_y) + w_y p_y = w_y , $$
$y = 0$'da ise $w_0 (1 - p_0) + w_1 q_1 = w_0$'dır. Dolayısıyla $w$ değişmezdir. $\sum_k w_k < \infty$ ise $w / \sum_k w_k$ bir durağan dağılımdır ve zincir @thm:cmc-positive-recurrence gereğince pozitif kalıcıdır. Tersine, zincir, durağan dağılımı $\pi$ ile, pozitif kalıcı olsun. Zincir kalıcıdır, dolayısıyla @thm:cmc-invariant-measure gereğince bir $c > 0$ için $w = c \pi$ ve $\sum_k w_k = c$'dir.
:::

Yansıtılmış yürüyüş için, $r = p/(1 - p)$ ile, $w_k = r^k$'dir. Dolayısıyla ancak ve ancak $p < \frac12$ ise pozitif kalıcıdır ve $\pi(k) = (1 - r) r^k$'dir; bu, $p = 0.4$ için $\frac13 (\frac23)^k$'dir. @eq:cmc-kac gereğince, @eq:cmc-reflected-m0 eşitliğinin gezintilerden bulduğu gibi, $m_0 = 1/(1 - r) = (1 - p)/(1 - 2p)$'dir.

$w_k$'lerin toplamının kapalı biçimi olmadığında onu bir $K$ durumunda keseriz. Her $k \ge K$ için $p_k / q_{k+1} \le r < 1$ ise orada $w_{k+1} \le r \, w_k$'dir ve $\sum_{k > K} w_k$ kuyruğu en çok $T = w_K r / (1 - r)$'dir. $W = w_0 + \cdots + w_K$ olsun ve $\pi_K$, $\{0, \ldots, K\}$ üzerindeki $w_k / W$ dağılımı olsun. O zaman $\{0, \ldots, K\}$ üzerinde $\pi_K \ge \pi$'dir ve toplam varyasyon uzaklığı $d_{TV}(\pi_K, \pi) = 1 - W / \sum_j w_j \le T / (W + T)$'dir.

::: algorithm alg:cmc-stationary-truncated (Bir doğum-ölüm zincirinin kesilmiş durağan dağılımı)
```go file=examples/P4/chains/chains.go region=stationary-truncated
// StationaryTruncated returns the stationary law of the birth and death chain on {0, 1, 2, ...} with the up
// probabilities p(k) and the down probabilities q(k), cut at the state K, and a bound on its total variation
// distance from the true law. The caller gives r < 1 with p(k) / q(k+1) <= r for each k >= K. The weights are
// w_0 = 1 and w_k = w_{k-1} p(k-1) / q(k); their tail beyond K is at most T = w_K r / (1 - r), and the distance is
// at most T / (W + T), where W = w_0 + ... + w_K.
func StationaryTruncated(p, q func(k int) float64, K int, r float64) (pi []float64, bound float64) {
    w := make([]float64, K+1)
    w[0] = 1
    W := 1.0
    for k := 1; k <= K; k++ {
        w[k] = w[k-1] * p(k-1) / q(k)
        W += w[k]
    }
    for k := range w {
        w[k] /= W
    }
    T := w[K] * W * r / (1 - r)
    return w, T / (W + T)
}
```
:::

::: lean alg:cmc-stationary-truncated
:::

::: example ex:cmc-birth-death-truncated (Geri çekilen bir zincir)
$k \ge 0$ için $p_k = 1/(k + 2)$ ve $k \ge 1$ için $q_k = \frac12$ olsun. O zaman $w_k = 2^k / (k + 1)!$ ve $\sum_k w_k = (e^2 - 1)/2$'dir, dolayısıyla $\pi(0) = 2/(e^2 - 1) \approx 0.31304$'tür. $k \ge 10$ için $p_k / q_{k+1} = 2/(k + 2) \le \frac16$'dır. $K = 10$ ve $r = \frac16$ ile `StationaryTruncated`, $\pi_K(0) \approx 0.31304$ verir ve uzaklığın üzerindeki sınır $2 \cdot 10^{-6}$'nın altındadır. $p = 0.4$ olan yansıtılmış yürüyüş için $r = \frac23$ ile sınır $(\frac23)^{K+1}$'dir; bu, kesin uzaklıktır.
:::

::: check chk:cmc-positive
1. $p = 0.25$ olan yansıtılmış yürüyüşün $0$'a ortalama dönüş zamanını bulmak için @eq:cmc-kac eşitliğini kullanın.
2. $k \ge 1$ için $p_k = p$ ve $q_k = q$ olsun; ayrıca $p_0 = p$ ve $p + q \le 1$ olsun. @eq:cmc-birth-death zinciri hangi $p$ ve $q$'lar için pozitif kalıcıdır?
3. @eq:cmc-srw-tail ile, basit rastgele yürüyüş için $\mathbb{P}_0(\tau_0^+ > 200)$'ün bir üst sınırını verin.
:::
