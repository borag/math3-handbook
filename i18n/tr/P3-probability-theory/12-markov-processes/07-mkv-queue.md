---
title: M/M/1 kuyruğu
source: content/P3-probability-theory/12-markov-processes/07-mkv-queue.md
source_hash: "217d57c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Müşteriler tek bir sunucuya dakikada $\lambda = 2$ oranlı bir Poisson süreci olarak gelir. Hizmet süreleri bağımsızdır ve $\operatorname{Exp}(\mu)$, $\mu = 3$ dağılımına sahiptir. Müşteriler bir sırada bekler ve varış sırasına göre hizmet alır. Go dilindeki `MM1` fonksiyonu bu kuyruğu boş başlangıçtan, $9$ tohumuyla çalıştırır.

| çalıştırma süresi | ortalama sayı $L$ | ortalama süre $W$ | dakikadaki varış | sistemde $0, 1, 2, 3, 4$ kişi olan zaman oranı |
| --- | --- | --- | --- | --- |
| $10^3$ | $1.7278$ | $0.8762$ | $1.9720$ | $0.3682$, $0.2225$, $0.1473$, $0.0927$, $0.0626$ |
| $10^6$ | $1.9958$ | $0.9986$ | $1.9986$ | $0.3339$, $0.2222$, $0.1479$, $0.0986$, $0.0658$ |

Oranlar $\frac13 (\frac23)^k$ değerine yaklaşır, ortalama sayı $2$'ye yaklaşır ve ortalama süre $1$'e yaklaşır. İki çalıştırmada da varış oranı ile $W$'nin çarpımı $L$'ye $0.0002$'den daha yakındır. Bu kısım üç olguyu açıklar.

::: algorithm alg:mkv-mm1 (Olay güdümlü bir M/M/1 kuyruğu)
```go file=examples/P3/markov/markov.go region=mm1
// MM1 runs an M/M/1 queue that starts empty, with arrivals at rate lambda
// and service at rate mu, up to the time T. It serves the customers in
// order of arrival. It returns the time average of the number in the
// system, the mean time in the system of the customers who leave by T, the
// number of arrivals per unit time, and the fraction of time with k in the
// system for k = 0, ..., 4.
func MM1(rng *rand.Rand, lambda, mu, T float64) (meanQ, meanW, rate float64, frac [5]float64) {
    t := 0.0
    var queue []float64 // arrival times of the customers in the system
    nextA := rng.ExpFloat64() / lambda
    nextD := math.Inf(1)
    area, sumW, left, arrived := 0.0, 0.0, 0, 0
    for {
        next := math.Min(nextA, nextD)
        if next > T {
            next = T
        }
        n := len(queue)
        area += float64(n) * (next - t)
        if n < 5 {
            frac[n] += next - t
        }
        t = next
        if t >= T {
            break
        }
        if nextA <= nextD {
            queue = append(queue, t)
            arrived++
            if len(queue) == 1 {
                nextD = t + rng.ExpFloat64()/mu
            }
            nextA = t + rng.ExpFloat64()/lambda
        } else {
            sumW += t - queue[0]
            left++
            queue = queue[1:]
            if len(queue) > 0 {
                nextD = t + rng.ExpFloat64()/mu
            } else {
                nextD = math.Inf(1)
            }
        }
    }
    for i := range frac {
        frac[i] /= T
    }
    return area / T, sumW / float64(left), float64(arrived) / T, frac
}

```
:::

$Q_t$, $t$ anında sistemdeki müşteri sayısı olsun; hizmet alan müşteri de buna dâhildir. Bu, **M/M/1 kuyruğu** (M/M/1 queue) olarak adlandırılır: ilk M varışlerin belleksiz olduğunu, ikinci M hizmetlerin belleksiz olduğunu, $1$ ise sunucu sayısını söyler. $k \ge 1$ durumunda bir sonraki varış $\operatorname{Exp}(\lambda)$ dağılımlı bir süre sonra olur. Süren hizmet de bağımsız ve $\operatorname{Exp}(\mu)$ dağılımlı bir süre sonra biter. Bu, belleksiz özellikten çıkar (P1, @thm:exponential-memoryless). İkisinden ilki $\operatorname{Exp}(\lambda + \mu)$ dağılımlı bir süre sonra gelir ve $\lambda / (\lambda + \mu)$ olasılıkla bir varıştır (@prop:mkv-superposition). Demek ki $(Q_t)$, $\lambda_k = \lambda$ ve $\mu_k = \mu$ olan bir doğum-ölüm zinciridir. Oranları $\lambda + \mu$ ile sınırlıdır, bu yüzden @def:mkv-continuous-chain içindeki kurulum $\{0, 1, 2, \ldots\}$ sonsuz kümesinde de çalışır.

::: theorem thm:mkv-mm1 (M/M/1 kuyruğu)
$\rho = \lambda / \mu$ olsun. $\rho < 1$ ise $\pi Q = 0$ koşulunu sağlayan tek bir $\pi$ dağılımı vardır; bu, geometrik dağılımdır:
$$ \pi(k) = (1 - \rho) \rho^k \quad (k \ge 0) , $$
ortalaması $\rho / (1 - \rho) = \lambda / (\mu - \lambda)$'dır. $\rho \ge 1$ ise $\pi Q = 0$ koşulunu sağlayan hiçbir $\pi$ dağılımı yoktur.
:::

::: proof
@prop:mkv-birth-death-stationary gereğince $\pi Q = 0$ koşulunu sağlayan bir dağılım için $\pi(k) = \pi(0) \rho^k$ olur. $\sum_k \rho^k$ toplamı ancak ve ancak $\rho < 1$ ise sonludur ve bu durumda $\pi(0) = 1 - \rho$'dur. Ortalama $\sum_k k (1 - \rho) \rho^k = \rho / (1 - \rho)$ olur.
:::

$\lambda = 2$ ve $\mu = 3$ için $\rho = \frac23$, $\pi(k) = \frac13 (\frac23)^k$ ve ortalama $2$'dir; tablodaki gibi. Sunucu zamanın $1 - \pi(0) = \rho$ kadarında meşguldür. $\rho > 1$ için kuyruk sonsuza ıraksar. $\rho = 1$ için kuyruk tekrar tekrar $0$'a döner ama dönüş için ortalama süre sonsuzdur. @fig:mkv-queue bir yolu ve zaman oranlarını gösteriyor.

::: figure fig:mkv-queue {fig=p3-mkv-queue width=1.0 panels=2}
$\lambda = 2$ ve $\mu = 3$ olan M/M/1 kuyruğu, numpy tohumu $9$ ile. (a) Boş bir kuyruktan başlayarak $t = 100$'e kadar, zamana karşı sistemdeki sayı. (b) $t = 100\,000$'e kadar bir çalıştırmada, $k \le 8$ için sistemde $k$ kişi olan zaman oranları; $\frac13 (\frac23)^k$ geometrik dağılımı noktalarla gösterilmiştir.
:::

Uzun bir çalıştırmanın zaman oranları $\pi$'ye yakınsar. Bu, sürekli zamanlı zincirler için ergodik teoremdir ve P4 bunu ispatlar [@norris1997, Bölüm 3]. Sistemdeki ortalama süre, hemen her kuyruk için geçerli olan bir kuraldan çıkar.

::: proposition prop:mkv-little (Little yasası)
Boş başlayan ve müşterilerin varış sırasıyla ayrıldığı bir kuyruğu düşünün; tek sunuculu kuyrukta olduğu gibi. $a_n$, $n$ numaralı müşterinin varış zamanı, $W_n$ onun sistemde geçirdiği süre olsun ve $Q_t$, $t$ anında sistemdeki sayı olsun. Bir yol boyunca $a_n / n \to 1 / \lambda$ ve $\frac1n \sum_{i=1}^{n} W_i \to W$ olsun; burada $0 < \lambda, W < \infty$. O zaman
$$ L = \lim_{T \to \infty} \frac1T \int_0^T Q_t \, dt \quad \text{vardır ve} \quad L = \lambda W . $$
:::

::: proof
$i$ numaralı müşteri $[a_i, a_i + W_i)$ aralığında sistemdedir, bu yüzden $Q_t$, $t$'yi bu aralıkta tutan $i$ sayısını sayar. $A(T)$, $T$'ye kadar gelenlerin sayısı ve $D(T)$, $T$'ye kadar ayrılanların sayısı olsun. Ayrılış sırası gereğince bunlar ilk $D(T)$ müşteridir. $Q_t$'yi $[0, T]$ üzerinde integre etmek, her müşterinin $T$'den önce sistemde geçirdiği süreyi toplar, dolayısıyla
$$ \sum_{i \le D(T)} W_i \le \int_0^T Q_t \, dt \le \sum_{i \le A(T)} W_i . $$
$a_n / n \to 1 / \lambda$ olduğundan $A(T) / T \to \lambda$ olur, bu yüzden sağ tarafın $T$'ye oranı $\lambda W$'ye yakınsar. $\frac1n \sum_{i \le n} W_i$ yakınsadığı için $W_n / n \to 0$ olur, dolayısıyla ayrılış zamanları $a_n + W_n$ için de $(a_n + W_n) / n \to 1 / \lambda$ sağlanır. Böylece $D(T) / T \to \lambda$ olur ve sol tarafın $T$'ye oranı da $\lambda W$'ye yakınsar.
:::

$\rho < 1$ olan M/M/1 kuyruğu için $L = \rho / (1 - \rho)$'dır ve varış oranı $\lambda$'dır. P4'ün ergodik teorisi, sistemdeki sürelerin $W$ ortalamasının var olduğunu da gösterir. Bunu kabul edersek önerme şunu verir:
$$ W = \frac{L}{\lambda} = \frac{1}{\mu - \lambda} . $$
$\lambda = 2$ ve $\mu = 3$ için bu değer $1$'dir; uzun çalıştırmada $0.9986$ bulunmuştu. İspattaki eşitsizlikler her $T$ için geçerlidir, bu yüzden $L$ ile varış oranı ve $W$'nin çarpımı yalnızca $T$ anında hâlâ sistemde olan müşteriler kadar farklıdır. Tabloda bu kadar yakın çıkmalarının nedeni budur.

P4 daha da ileri gider. Bir sunucudan ayrılan müşterilerin başka bir sunucuya katıldığı kuyruk ağlarını ve genel varış ve hizmet dağılımlı kuyrukları ele alır. Bunlar Markov zinciri değildir ve Q-matrisinin yerini yenileme teorisi alır.

::: check chk:mkv-queue
1. $\lambda = 2$ ve $\mu = 3$ için, rastgele bir anda gelen bir gözlemcinin en az $3$ müşteri görme olasılığını bulun.
2. $\lambda$, $\mu$'ye yükseldikçe $L$ ve $W$'ye ne olur? $\rho = 0.9$ ve $\rho = 0.99$ için $L$'yi bulun.
3. Bir dükkânın içinde ortalama $10$ müşteri var ve saatte $40$ müşteri giriyor. Bir müşteri ortalama ne kadar kalır?
:::
