---
title: "Değişmez ölçüler"
source: content/P4-stochastic-processes/02-countable-chains/04-cmc-invariant.md
source_hash: "d8b34b88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir kümede indirgenemez bir zincirin tek bir durağan dağılımı vardır. P1 onu gezintilerden kurdu: $x$'ten bir gezintide $y$'ye yapılan ziyaretlerin beklenen sayısı, bölü ortalama dönüş zamanı (@thm:stationary-exists-unique). Sayılabilir bir kümede aynı beklenen sayılar hâlâ anlamlıdır, ama toplamları olan $m_x$ sonsuz olabilir. Bu yüzden toplam kütlenin $1$ olması koşulunu bırakıyoruz.

::: definition def:cmc-invariant-measure (Zincirin değişmez ölçüsü)
$P$, sayılabilir bir $S$ kümesi üzerinde bir geçiş matrisi olsun. Matrisi $P$ olan bir **zincirin değişmez ölçüsü** (invariant measure of a chain), özdeş olarak $0$ olmayan ve şu koşulu sağlayan bir $\lambda : S \to [0, \infty)$ fonksiyonudur:
$$ \sum_{x \in S} \lambda(x) \, P(x, y) = \lambda(y) \quad \text{her bir durum için: } y \in S . $$ {#eq:cmc-invariant}
Satır biçiminde bu, $\lambda P = \lambda$'dır.
:::

::: lean def:cmc-invariant-measure
:::

@eq:cmc-invariant içindeki toplamın terimleri $[0, \infty)$'dadır, dolayısıyla her $\lambda$ için $[0, \infty]$'da bir değeri vardır ve koşul bu değerin $\lambda(y)$ olmasını ister. $\sum_x \lambda(x) = 1$ olan bir değişmez ölçü bir durağan dağılımdır (@def:stationary-distribution). $\sum_x \lambda(x)$ sonluysa $\lambda / \sum_x \lambda(x)$ bir durağan dağılımdır. Toplam sonsuzsa $\lambda$'nın hiçbir katı bir dağılım değildir. $n$ üzerinden tümevarım her $n$ için $\lambda P^n = \lambda$ verir.

Bir $x$ durumunu sabitleyin ve $\tau_x^+$ onun ilk dönüş zamanı olsun (@def:cmc-return-time). $x$'in gezinti ölçüsü, $x$'ten ilk gezintide her duruma yapılan ziyaretleri sayar:
$$ \mu_x(y) = \mathbb{E}_x\Big[\sum_{k=0}^{\tau_x^+ - 1} \mathbf{1}_{\{X_k = y\}}\Big] = \sum_{k=0}^{\infty} \mathbb{P}_x(X_k = y, \ k < \tau_x^+) . $$ {#eq:cmc-excursion-measure}
İkinci biçim, negatif olmayan terimlerin toplamları için Tonelli teoreminden çıkar. $\mu_x(x) = 1$'dir, çünkü $\tau_x^+$'dan önce $x$'e yapılan biricik ziyaret $0$ anındadır. $y$ üzerinden toplamak $\tau_x^+$'dan önceki bütün anları sayar, dolayısıyla
$$ \sum_{y \in S} \mu_x(y) = \mathbb{E}_x[\tau_x^+] = m_x . $$ {#eq:cmc-excursion-mass}

::: theorem thm:cmc-invariant-measure (Gezinti ölçüsü değişmezdir) {lean="none: the invariant measure built from excursions needs recurrence theory for chains, which Mathlib does not have"}
$P$ indirgenemez ve kalıcı olsun ve $x \in S$ olsun. O zaman $\mu_x$, $\mu_x(x) = 1$ ve her $y$ için $0 < \mu_x(y) < \infty$ olan bir değişmez ölçüdür. Her $\lambda$ değişmez ölçüsü için $0 < \lambda(x) < \infty$ ve $\lambda = \lambda(x) \, \mu_x$'tir.
:::

::: proof
$\tau = \tau_x^+$ yazın. Zincir kalıcıdır, dolayısıyla $\mathbb{P}_x$ altında hemen hemen kesin olarak $\tau < \infty$ ve $X_\tau = x = X_0$'dır. Bu yüzden $0, \ldots, \tau - 1$ anlarında $y$'ye yapılan ziyaretlerle $1, \ldots, \tau$ anlarında yapılanların sayıları aynıdır ve
$$ \mu_x(y) = \sum_{n=1}^{\infty} \mathbb{P}_x(X_n = y, \ n \le \tau) . $$
$\{n \le \tau\} = \{\tau \le n - 1\}^c$ olayı $\mathcal{F}_{n-1}$'dedir. $n - 1$ anındaki Markov özelliği gereğince
$$ \mathbb{P}_x(X_n = y, \ n \le \tau) = \sum_{z \in S} \mathbb{P}_x(X_{n-1} = z, \ n - 1 < \tau) \, P(z, y) . $$
$n \ge 1$ üzerinden toplayın ve terimleri negatif olmayan toplamların sırasını değiştirin. @eq:cmc-excursion-measure ile bu, $\mu_x(y) = \sum_z \mu_x(z) P(z, y)$ verir, dolayısıyla $\mu_x P = \mu_x$'tir.

$y \in S$ olsun. İndirgenemezlik gereğince $P^n(x, y) > 0$ ve $P^m(y, x) > 0$ olan $n$ ve $m$ vardır. O zaman $\mu_x(y) = (\mu_x P^n)(y) \ge \mu_x(x) P^n(x, y) > 0$ ve $1 = \mu_x(x) = (\mu_x P^m)(x) \ge \mu_x(y) P^m(y, x)$'tir. Dolayısıyla $\mu_x(y) \le 1 / P^m(y, x) < \infty$'dur.

$\lambda$ bir değişmez ölçü olsun ve önce $\lambda(x) = 1$ olsun. @eq:cmc-invariant içindeki toplamı $z = x$'te ayırın ve aynısını $z \ne x$ olan her $\lambda(z)$ için yapın. Böyle $n$ adımdan sonra
$$ \lambda(y) = \sum_{k=1}^{n} \mathbb{P}_x(X_k = y, \ k \le \tau) + \sum_{z_1, \ldots, z_n \ne x} \lambda(z_n) P(z_n, z_{n-1}) \cdots P(z_1, y) \ge \sum_{k=1}^{n} \mathbb{P}_x(X_k = y, \ k \le \tau) , $$
çünkü ilk toplamın $k$-inci terimi, $P(x, z_{k-1}) P(z_{k-1}, z_{k-2}) \cdots P(z_1, y)$'nin $z_1, \ldots, z_{k-1} \ne x$ üzerinden toplamıdır. $n \to \infty$ olsun. İspatın ilk kısmı gereğince sağ taraf $\mu_x(y)$'ye yakınsar, dolayısıyla $\lambda \ge \mu_x$'tir. Şimdi $\nu = \lambda - \mu_x$, $[0, \infty)$'da değerler alır, $\nu P = \nu$ eşitliğini sağlar ve $\nu(x) = 0$'dır. Her $z$ için $P^m(z, x) > 0$ olan bir $m$ seçin. O zaman $0 = \nu(x) = (\nu P^m)(x) \ge \nu(z) P^m(z, x)$'tir, dolayısıyla $\nu(z) = 0$'dır. Demek ki $\lambda = \mu_x$'tir.

$\nu = \lambda$ ile aynı akıl yürütme, $\lambda(x) = 0$ olmasının $\lambda = 0$ olmasını zorunlu kıldığını gösterir; bu bir değişmez ölçü değildir. Dolayısıyla $\lambda(x) > 0$'dır ve $\lambda / \lambda(x)$'e uygulanan $\lambda(x) = 1$ durumu $\lambda = \lambda(x) \mu_x$ verir.
:::

Demek ki indirgenemez kalıcı bir zincirin, pozitif bir çarpan farkıyla, tek bir değişmez ölçüsü vardır. $x$'in seçimi yalnızca çarpanı değiştirir: $\mu_y = \mu_x / \mu_x(y)$. Program, gezintileri çalıştırıp ziyaretleri sayarak $\mu_x$'i kestirir.

::: algorithm alg:cmc-excursion-measure (Gezinti ölçüsünü kestirme) {lean="none: the proof that the method is correct rests on the fact that the excursions are independent and identically distributed, which is not in Lean yet"}
```go file=examples/P4/chains/chains.go region=excursion-measure
// ExcursionMeasure runs the chain from x until it has come back to x runs times. It returns the mean number of
// visits to each state y in one excursion, counting the time 0 and not the return, and the mean length of an
// excursion, which estimates the mean return time m_x.
func ExcursionMeasure(rng *rand.Rand, step Step, x, runs int) (mu map[int]float64, meanLen float64) {
    mu = map[int]float64{}
    steps := 0
    for r := 0; r < runs; r++ {
        y := x
        for {
            mu[y]++
            y = step(rng, y)
            steps++
            if y == x {
                break
            }
        }
    }
    for y := range mu {
        mu[y] /= float64(runs)
    }
    return mu, float64(steps) / float64(runs)
}
```
:::

::: example ex:cmc-reflected-invariant (Yansıtılmış yürüyüş)
@eq:cmc-reflected-walk yansıtılmış yürüyüşü için $r = p / (1 - p)$ olsun. $\lambda(k) = r^k$ ölçüsü değişmezdir. $y \ge 1$'de @eq:cmc-invariant içindeki toplam $r^{y-1} p + r^{y+1} (1 - p) = r^y \big((1 - p) + p\big) = r^y$'dir, $y = 0$'da ise $(1 - p) + r (1 - p) = 1$'dir. $p = 0.4$ için yürüyüş, @prop:cmc-birth-death önermesinin gösterdiği gibi, kalıcıdır, dolayısıyla @thm:cmc-invariant-measure gereğince $\mu_0(y) = (\frac23)^y$'dir. `ExcursionMeasure` fonksiyonu, $2$ tohumu ve $10^5$ gezintiyle, $\mu_0(1) \approx 0.6706$ ve $\mu_0(2) \approx 0.4441$ verir; kesin değerler $0.6667$ ve $0.4444$'tür. Verdiği $2.9996$ ortalama uzunluğu, @eq:cmc-excursion-mass ve @eq:cmc-reflected-m0 eşitliklerinin öngördüğü gibi, $m_0 = \sum_y (\frac23)^y = 3$'e yakındır (@fig:cmc-invariant).
:::

::: figure fig:cmc-invariant {fig=p4-cmc-invariant width=1.0}
$p = 0.4$ olan yansıtılmış yürüyüşün $0$'dan bir gezintisinde $y$'ye yapılan ziyaretlerin, numpy tohumu $4$ ile $20\,000$ gezintiden elde edilen ortalama sayısı (çubuklar) ve $\mu_0(y) = (\frac23)^y$ (noktalar). $m_0 = 3$'e bölündüğünde çubuklar $\pi(y) = \frac13 (\frac23)^y$ durağan dağılımını kestirir.
:::

Geçici bir zincirin de değişmez ölçüleri olabilir, ama bunlar birbirinin katı olmayabilir.

::: proposition prop:cmc-transient-invariant (Geçici bir yürüyüşün değişmez ölçüleri)
$p \ne \frac12$ ile $0 < p < 1$ ve $q = 1 - p$ olsun. $\mathbb{Z}$ üzerinde $P(x, x + 1) = p$ ve $P(x, x - 1) = q$ olan yürüyüş geçicidir. $\lambda_1(x) = 1$ ve $\lambda_2(x) = (p/q)^x$'in ikisi de değişmez ölçüdür ve hiçbiri ötekinin katı değildir.
:::

::: proof
Ortalaması $p - q \ne 0$ olan bağımsız ve aynı dağılımlı $\xi_k = \pm 1$ adımlarıyla $X_n = X_0 + \xi_1 + \cdots + \xi_n$ yazın. Güçlü yasa (@thm:slaw-kolmogorov) gereğince hemen hemen kesin olarak $X_n / n \to p - q$'dur. Dolayısıyla $\lvert X_n \rvert \to \infty$'dur ve yürüyüş $0$'ı sonlu kez ziyaret eder. @prop:markov-returns-geometric gereğince $0$ durumu geçicidir, her durum da öyledir. $y$'de @eq:cmc-invariant içindeki toplam $\lambda(y - 1) p + \lambda(y + 1) q$'dur. $\lambda_1$ için bu, $p + q = 1$'dir. $\lambda_2$ için $(p/q)^{y} (q + p) = (p/q)^y$'dir. $p \ne q$ olduğundan $\lambda_2 / \lambda_1$ oranı sabit değildir.
:::

::: lean prop:cmc-transient-invariant
:::

$p = \frac12$ için iki ölçü aynıdır ve yürüyüş kalıcıdır (@thm:polya-recurrence). O zaman @thm:cmc-invariant-measure gereğince sayma ölçüsü, bir çarpan farkıyla, onun biricik değişmez ölçüsüdür ve her $y$ için $\mu_0(y) = 1$'dir. Basit rastgele yürüyüşün $0$'dan bir gezintisi, $y$ ne kadar uzak olursa olsun, her $y$ durumunu ortalama bir kez ziyaret eder.

::: check chk:cmc-invariant
1. @eq:cmc-rain-chain yağmur zincirinin bütün değişmez ölçülerini bulun.
2. $\mathbb{Z}$ üzerinde $p = \frac12$ olan yürüyüşün durağan dağılımı olmadığını gösterin.
3. $\mathbb{N}$ üzerindeki bir zincir her $k$'den $k + 1$'e $1$ olasılıkla geçer. Değişmez ölçüsü olmadığını gösterin.
:::
