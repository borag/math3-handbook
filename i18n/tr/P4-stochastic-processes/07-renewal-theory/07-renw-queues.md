---
title: "Little yasası ve M/G/1 kuyruğu"
source: content/P4-stochastic-processes/07-renewal-theory/07-renw-queues.md
source_hash: "dae51883"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, varış sırasıyla ayrılan müşteriler için, $\lambda$ varış hızı ve sistemde geçirilen $W$ ortalama süresi limit olarak var olduğunda, $L = \lambda W$ Little yasasını ispatladı (@prop:mkv-little). Tekrar tekrar boşalan bir kuyruk için yenileme teorisi iki limitin de var olduğunu ispatlar ve sıraya ihtiyaç duymaz.

## Little yasası

$i$ müşterisi, $0 \le a_1 \le a_2 \le \cdots$ olmak üzere, $a_i$ anında gelir ve $W_i \ge 0$ süresince sistemdedir. $t$ anında sistemdeki sayı $Q_t = \#\{i : a_i \le t < a_i + W_i\}$'dir ve $A(t) = \#\{i : a_i \le t\}$ varışları sayar. Sistemin boşaldığında kendini yenilediğini varsayarız:

> $\mu < \infty$ olan bir $(S_n)$ yenileme süreci ve $\nu_n \ge 1$ doğal sayıları vardır, öyle ki $[S_{n-1}, S_n)$'de $\nu_n$ müşteri gelir ve hepsi $S_n$'ye kadar ayrılır. $V_n$, onların $W_i$ sürelerinin toplamı olsun. $(X_n, \nu_n, V_n)$ üçlüleri bağımsız ve aynı dağılımlıdır; $\mathbb{E}[\nu_1] < \infty$ ve $\mathbb{E}[V_1] < \infty$'dur.

Böyle bir sisteme *kendini yenileyen kuyruk* deriz. Sunucuların sayısı ve hizmet sırası serbesttir.

::: theorem thm:renw-little (Little yasası) {lean="none: the proof rests on the renewal reward theorem, which is not in Lean yet"}
Kendini yenileyen bir kuyrukta şu limitler hemen hemen kesin olarak vardır:
$$ \lambda = \lim_{t \to \infty} \frac{A(t)}{t} = \frac{\mathbb{E}[\nu_1]}{\mu} , \qquad W = \lim_{n \to \infty} \frac1n \sum_{i=1}^n W_i = \frac{\mathbb{E}[V_1]}{\mathbb{E}[\nu_1]} , \qquad L = \lim_{t \to \infty} \frac1t \int_0^t Q_s \, ds = \frac{\mathbb{E}[V_1]}{\mu} . $$ {#eq:renw-little}
Dolayısıyla $L = \lambda W$'dir. Bu, **Little yasası**dır (Little's law).
:::

::: proof
*Hız.* $A(t)$, $\nu_1 + \cdots + \nu_{N_t}$ ile bir sonraki terimi de içeren aynı toplamın arasındadır. $t$'ye bölündükten sonra iki toplamın limiti, @thm:renw-reward gereğince, $\mathbb{E}[\nu_1] / \mu$'dür, çünkü @prop:renw-regenerative önermesinin ispatındaki gibi $\nu_{N_t + 1} / t \to 0$'dır.

*Sayı.* $n$ döngüsünün müşterileri yalnızca $[S_{n-1}, S_n)$ boyunca sistemdedir. Dolayısıyla $\int_{S_{n-1}}^{S_n} Q_s \, ds$, onların sürelerinin toplamıdır; bu da $V_n$'dir. @prop:renw-regenerative önermesinin ispatındaki gibi limit $\mathbb{E}[V_1]/\mu$'dür.

*Sistemde geçirilen süre.* Zamanı değil, müşterileri sayın. $M_k = \nu_1 + \cdots + \nu_k$ toplamları, boşlukları $\nu_k$ olan bir yenileme sürecidir ve $V_k$, onun $k$ döngüsünün bir ödülüdür. $\sum_{i \le n} W_i$ toplamı, $n$'ye kadar tamamlanmış döngülerin ödülleri ile bir döngü daha içeren aynı toplamın arasındadır. Dolayısıyla @thm:renw-reward, $n$ doğal sayıları boyunca $\mathbb{E}[V_1] / \mathbb{E}[\nu_1]$ limitini verir.

İlk iki limitin çarpımı üçüncüsüdür.
:::

@fig:renw-little ispatın fikrini gösterir. Varışların ve ayrılışların merdivenleri arasındaki alan, $\int Q$'yu veren sütunlara ya da $\sum W_i$'yi veren satırlara kesilebilir.

::: figure fig:renw-little {fig=p4-renw-little width=1.0}
Tek sunuculu bir kuyruğun iki döngüsünde varışlar (üst merdiven) ve ayrılışlar (alt merdiven). Boyalı alanın $t$ anındaki bir sütununun yüksekliği $Q_t$'dir. Müşteriler varış sırasıyla ayrılırsa bir satırın uzunluğu $W_i$'dir. Her döngünün alanı $V_n$'dir.
:::

## M/G/1 kuyruğu

**M/G/1 kuyruğu**nun (M/G/1 queue) tek bir sunucusu vardır. Müşteriler, hızı $\lambda$ olan bir Poisson süreciyle gelir ve $B_1, B_2, \ldots$ hizmet süreleri bağımsız ve aynı dağılımlıdır; dağılımları $(0, \infty)$ üzerinde genel bir dağılımdır ve varışlardan bağımsızdırlar. Kuyruk boş başlar ve varış sırasına göre hizmet veririz. M belleksiz (memoryless), G genel (general) demektir. $\rho = \lambda \, \mathbb{E}[B_1]$ yükü tek bir hizmet sırasındaki varışların ortalama sayısıdır ve $\rho < 1$ varsayarız.

$B$'nin genel bir dağılımı için sistemdeki sayı bir Markov süreci değildir, çünkü süren hizmetin geçmişi önemlidir. Kendall, kuyruğa yalnızca müşterilerin ayrıldığı anlarda baktı [@kendall1951]. $D_n$, $n$ müşterisinin geride bıraktığı müşterilerin sayısı olsun. Bir sonraki ayrılacak müşteriye bundan sonra hizmet verilir ve bu hizmet sırasında $J_{n+1}$ yeni müşteri gelir. Dolayısıyla
$$ D_{n+1} = \max(D_n - 1, 0) + J_{n+1} , \qquad D_0 = 0 . $$ {#eq:renw-departures}
$J_n$'ler ayrık hizmet dönemlerindeki varışları saydığından bağımsız ve aynı dağılımlıdır. $B = b$ verildiğinde $J$ sayısı, ortalaması $\lambda b$ olan Poisson dağılımına sahiptir. Demek ki $(D_n)$, $\mathbb{N}$ üzerinde bir Markov zinciridir; buna *gömülü zincir* denir. Bölüm 3 onu, hizmet süresinin sabit olduğu hâl olan Poisson $J$ için inceledi. Burada
$$ \mathbb{E}[J] = \rho , \qquad \mathbb{E}[J(J - 1)] = \lambda^2 \, \mathbb{E}[B^2] . $$ {#eq:renw-arrival-moments}

::: proposition prop:renw-pollaczek-khinchine (Pollaczek-Khinchine formülü) {lean="none: the proof rests on the ergodic theory of Markov chains, which is not in Lean yet"}
$\rho < 1$ ve $\mathbb{E}[B^2] < \infty$ olsun. Gömülü zincir indirgenemez, aperiyodik ve pozitif kalıcıdır. $\pi$ durağan dağılımı için $\pi(0) = 1 - \rho$'dur ve ortalaması şudur:
$$ \sum_{j \ge 0} j \, \pi(j) = \rho + \frac{\lambda^2 \, \mathbb{E}[B^2]}{2 (1 - \rho)} . $$ {#eq:renw-pk}
Bu ortalama aynı zamanda sistemdeki uzun vadeli $L$ ortalama sayısıdır.
:::

::: proof
*Kalıcılık.* $B > 0$ olduğundan $J$'nin her değerinin olasılığı pozitiftir. Dolayısıyla zincir $0$'dan her duruma tek adımda ulaşır ve $j \ge 1$'den $j - 1$'e tek adımda pozitif olasılıkla gider. Zincir indirgenemezdir ve $P(0, 0) > 0$ olduğundan aperiyodiktir. $V(j) = j$ ve $j \ge 1$ için sürüklenme $PV(j) - V(j) = \rho - 1 < 0$ ve $PV(0) = \rho$'dur. Foster ölçütü (@thm:drift-foster) gereğince zincir pozitif kalıcıdır.

*Durağan dağılım.* $0 \le s < 1$ için $G(s) = \sum_j \pi(j) s^j$ ve $K(s) = \mathbb{E}[s^J]$ olsun. $D$'nin dağılımı $\pi$ ise ve $D$, $J$'den bağımsızsa, $\max(D - 1, 0) + J$'nin dağılımı $\pi$'dir. $0 < s < 1$ için bu şöyle okunur:
$$ G(s) = \Big( \pi(0) + \frac{G(s) - \pi(0)}{s} \Big) K(s) , \qquad \text{dolayısıyla} \qquad G(s) \, \big( K(s) - s \big) = \pi(0) (1 - s) K(s) . $$ {#eq:renw-pk-transform}
$u = 1 - s$ olsun. @eq:renw-arrival-moments gereğince, $\kappa = \lambda^2 \mathbb{E}[B^2]$ ile, $u \to 0$ iken $K(1 - u) = 1 - \rho u + \frac12 \kappa u^2 + o(u^2)$'dir. Dolayısıyla $K(s) - s = (1 - \rho) u + \frac12 \kappa u^2 + o(u^2)$'dir. @eq:renw-pk-transform eşitliğini $u$'ya bölün ve $u \to 0$ alın: $G(1) = 1$, $1 - \rho = \pi(0)$ verir. Sonra
$$ \frac{1 - G(s)}{u} = \frac{K(s) - s - (1 - \rho) u K(s)}{u \, (K(s) - s)} = \frac{\frac12 \kappa u^2 + \rho (1 - \rho) u^2 + o(u^2)}{(1 - \rho) u^2 + o(u^2)} \to \rho + \frac{\kappa}{2 (1 - \rho)} . $$
Sol taraf $\sum_j \pi(j) (1 + s + \cdots + s^{j-1})$'dir ve monoton yakınsaklık gereğince $s \to 1$ iken artarak $\sum_j j \, \pi(j)$'ye yakınsar. Bu, @eq:renw-pk eşitliğini ispatlar.

*Kuyruk kendini yeniler.* $S_n$, sunucunun $n$-inci kez boşta kaldığı an olsun. $S_n$'den sonraki varışlar geçmişten bağımsız yeni bir Poisson sürecidir ve gelecekteki hizmet süreleri yenidir. Dolayısıyla döngüler bağımsız ve aynı dağılımlıdır. Bir döngüdeki müşterilerin $\nu_1$ sayısı, gömülü zincirin $0$'a dönüş zamanıdır, dolayısıyla @eq:cmc-kac gereğince $\mathbb{E}[\nu_1] = 1/\pi(0) = 1/(1 - \rho)$'dur. Bir döngü, ortalaması $1/\lambda$ olan bir boşta kalma süresinden ve $\nu_1$ hizmetten oluşur. $\{\nu_1 \ge i\}$ olayı, $i$ müşterisinin hizmeti başlamadan önce belirlenir, dolayısıyla Wald özdeşliğindeki gibi $\mu = \frac1\lambda + \mathbb{E}[B] \, \mathbb{E}[\nu_1] = \frac{1}{\lambda (1 - \rho)}$'dur. Demek ki @eq:renw-little içindeki varış hızı $\mathbb{E}[\nu_1]/\mu = \lambda$'dır.

*İki ortalama uyuşur.* $i$ müşterisinin geride bıraktığı müşteriler, $W_i$ süresi boyunca gelenlerdir. Bu süre yalnızca $a_i$'ye kadarki varışlara ve $B_1, \ldots, B_i$ hizmetlerine bağlıdır; $\{\nu_1 \ge i\}$ olayı da öyledir. Sonraki varışlar ikisinden de bağımsızdır. Dolayısıyla $\mathbb{E}[D_i \mathbf{1}_{\{\nu_1 \ge i\}}] = \lambda \, \mathbb{E}[W_i \mathbf{1}_{\{\nu_1 \ge i\}}]$'dir ve $i$ üzerinden toplam $\mathbb{E}[\sum_{i=1}^{\nu_1} D_i] = \lambda \, \mathbb{E}[V_1]$ verir. $D_0 = D_{\nu_1} = 0$ olduğundan sol taraf, @eq:cmc-excursion-measure ve @thm:cmc-invariant-measure gereğince, $\mathbb{E}[\nu_1] \sum_j j \, \pi(j)$'dir. Bu sonludur, dolayısıyla $\mathbb{E}[V_1] < \infty$'dur ve @thm:renw-little uygulanır. O hâlde $\sum_j j \, \pi(j) = \lambda \, \mathbb{E}[V_1] / \mathbb{E}[\nu_1] = \lambda W = L$'dir.
:::

Hizmet dağılımı yalnızca ilk iki momentiyle işe karışır. Aynı yükte, düzensiz hizmetler daha uzun bir sıra oluşturur (@fig:renw-mg1); nedeni denetim paradoksudur. Sunucuyu meşgul bulan bir müşteri, çoktan başlamış bir hizmetin geri kalanını bekler ve bu geri kalanın ortalaması $\mathbb{E}[B^2] / (2 \mathbb{E}[B])$'dir. $1/(1 - \rho)$ çarpanı öndeki müşterilerden gelir (@exr:renw-pk-wait).

::: algorithm alg:renw-mg1 (Bir M/G/1 kuyruğunu simüle etme)
Durum, sistemdeki müşterilerin ayrılış zamanlarının listesidir. Program $L$'yi bir alan, $W$'yi müşteriler üzerinden bir ortalama olarak bulur.

```go file=examples/P4/renewal/renewal.go region=mg1
// MG1 returns the mean number L in the system up to the arrival of customer n, and the mean time W in the system of
// the n customers. The arrivals have the rate lambda.
func MG1(rng *rand.Rand, lambda float64, service Law, n int) (L, W float64) {
    arrival, free, area := 0.0, 0.0, 0.0
    var leave []float64 // the departure times of the customers in the system, in order
    for range n {
        next := arrival + rng.ExpFloat64()/lambda
        area += float64(len(leave)) * (next - arrival)
        for len(leave) > 0 && leave[0] <= next {
            area -= next - leave[0]
            leave = leave[1:]
        }
        arrival = next
        free = max(free, arrival) + service(rng) // the server is free again
        leave = append(leave, free)
        W += free - arrival
    }
    return area / arrival, W / float64(n)
}
```
:::

::: lean alg:renw-mg1
:::

Ortalaması 1 olan hizmetler ve $\lambda = 0.8$ varış hızı için, 4 tohumuyla, bir milyon müşterili bir çalıştırma şunu verir:

| hizmetin dağılımı | $\mathbb{E}[B^2]$ | @eq:renw-pk ile $L$ | $L$, simüle edilmiş | $\lambda W$, simüle edilmiş |
| --- | --- | --- | --- | --- |
| sabit | $1$ | $2.4$ | $2.404$ | $2.402$ |
| üstel | $2$ | $4$ | $3.963$ | $3.964$ |
| şekli $\frac12$ olan gama | $3$ | $5.6$ | $5.609$ | $5.609$ |

Son iki sütun aynı yoldan gelir, dolayısıyla birbirleriyle, formülle olduğundan daha iyi uyuşurlar.

::: figure fig:renw-mg1 {fig=p4-renw-mg1 width=0.9}
Ortalaması aynı olan üç hizmet dağılımı için, bir M/G/1 kuyruğundaki $L$ ortalama sayısının $\rho$ yüküne göre grafiği. Noktalar tablonun simüle edilmiş değerleridir.
:::

::: check chk:renw-queues
1. Bir hastaneye günde 40 hasta gelir ve bir hasta ortalama 6 gün kalır. Ortalama kaç yatak kullanımdadır?
2. $\rho = 0.5$ olan bir M/G/1 kuyruğunda, sabit ve üstel hizmetler için $L$'yi karşılaştırın.
3. Little yasasını bütün kuyruğa değil, yalnızca sunucuya uygulayın. Sunucunun meşgul olduğu zamanın oranı hakkında ne söyler?
:::
