---
title: Poisson süreci
source: content/P3-probability-theory/12-markov-processes/04-mkv-poisson.md
source_hash: "4a003caa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Müşteriler bir tezgâha rastgele zamanlarda, dakikada ortalama üç kişi olarak gelir. Varışlar arasındaki boşlukları ortalaması $\frac13$ olan bağımsız üstel süreler olarak modelleyin (P1, @def:exponential-law) ve $t$ anına kadar gelenlerin sayısını $N_t$ ile gösterin. Go dilindeki `CountStats` fonksiyonu bunu $[0, 2]$ aralığında $10^5$ kez, $3$ tohumuyla çalıştırır. $N_1$ sayısının ortalaması $3.0089$, varyansı $2.9966$ çıkar. İki dakikanın sayılarının kovaryansı $-0.0068$'dir. $N_1 = 0, \ldots, 5$ için sıklıklar şunlardır:
$$ 0.0488, \ 0.1487, \ 0.2237, \ 0.2240, \ 0.1679, \ 0.1019 , $$
Poisson olasılıkları $e^{-3} 3^k / k!$ ise $0.0498$, $0.1494$, $0.2240$, $0.2240$, $0.1680$ ve $0.1008$'dir. Demek ki sayılar, ortalaması ve varyansı $3$ olan bir Poisson dağılımına benziyor ve iki dakika birbirinden bağımsız görünüyor.

::: definition def:mkv-poisson-process (Poisson süreci)
$\lambda > 0$ olsun. Hızı $\lambda$ olan bir **Poisson süreci** (Poisson process), değerleri $\{0, 1, 2, \ldots\}$ içinde olan ve aşağıdaki koşulları sağlayan $(N_t)_{t \ge 0}$ rastgele değişken ailesidir:

1. $N_0 = 0$ olur ve her $t \mapsto N_t$ yolu artan, sağdan sürekli olur ve yalnızca $1$ büyüklüğünde sıçramalarla yükselir;
2. $0 \le t_0 < t_1 < \cdots < t_k$ için $N_{t_1} - N_{t_0}, \ldots, N_{t_k} - N_{t_{k-1}}$ artımları bağımsızdır;
3. $s < t$ için $N_t - N_s \sim \operatorname{Poisson}(\lambda (t - s))$ olur.
:::

Sonlu boyutlu dağılımlar 2. ve 3. maddelerle belirlenir. Bu yüzden hızı $\lambda$ olan bütün Poisson süreçlerinin yollar üzerindeki dağılımı aynıdır. Kurulum, tezgâh örneğindeki gibidir. $G_1, G_2, \ldots$, $\operatorname{Exp}(\lambda)$ dağılımlı bağımsız değişkenler olsun. $T_n = G_1 + \cdots + G_n$ varış zamanları olsun ($T_0 = 0$) ve $N_t$ şöyle tanımlansın:
$$ N_t = \#\{n \ge 1 : T_n \le t\} . $$ {#eq:mkv-gaps}
Güçlü yasaya göre $T_n / n \to 1 / \lambda$ olur. Dolayısıyla hemen hemen kesin olarak $T_n \to \infty$ olur ve her $t$ için $N_t$ sonludur. 1. madde bu olay üzerinde sağlanır.

::: theorem thm:mkv-poisson-increments (Sayılar Poisson dağılımlıdır)
@eq:mkv-gaps ile verilen süreç, hızı $\lambda$ olan bir Poisson sürecidir. Ayrıca her $t \ge 0$ için kaydırılmış $N_{t+u} - N_t$, $u \ge 0$ süreci, hızı $\lambda$ olan bir Poisson sürecidir ve $\mathcal{F}_t = \sigma(N_s : s \le t)$'den bağımsızdır.
:::

::: proof
$(G_1, \ldots, G_{n+1})$ vektörünün $(0, \infty)^{n+1}$ üzerindeki yoğunluğu $\lambda^{n+1} e^{-\lambda (g_1 + \cdots + g_{n+1})}$'dir. $(T_1, \ldots, T_{n+1})$'e giden doğrusal dönüşümün determinantı $1$'dir. Bu yüzden $(T_1, \ldots, T_{n+1})$'in $\{0 < t_1 < \cdots < t_{n+1}\}$ üzerindeki yoğunluğu $\lambda^{n+1} e^{-\lambda t_{n+1}}$'dir. $t > 0$ sabitleyin. $\{N_t = n\}$ olayında, yani $\{T_n \le t < T_{n+1}\}$ olayında $T_{n+1} = t + R$ yazın. O zaman $(T_1, \ldots, T_n, R, G_{n+2}, G_{n+3}, \ldots, G_{n+m})$ vektörünün yoğunluğu
$$ \lambda^n e^{-\lambda t} \, \mathbf{1}_{\{0 < t_1 < \cdots < t_n < t\}} \cdot \lambda e^{-\lambda r} \cdot \prod_{j=2}^{m} \lambda e^{-\lambda g_{n+j}} $$ {#eq:mkv-poisson-density}
olur; burada $r > 0$ ve $g_{n+j} > 0$'dır. Önce $r$ ve $g_{n+j}$ üzerinden integral alın: $\lambda e^{-\lambda r}$ ve $\lambda e^{-\lambda g_{n+j}}$ çarpanlarının her biri $1$ olarak integrallenir. Geriye $\{0 < t_1 < \cdots < t_n < t\}$ simpleksi üzerinde $\lambda^n e^{-\lambda t}$ yoğunluğu kalır. Sonra hacmi $t^n / n!$ olan simpleks üzerinden integral alın. Bu, $\mathbb{P}(N_t = n) = \lambda^n e^{-\lambda t} \cdot t^n / n!$ verir. Demek ki $N_t \sim \operatorname{Poisson}(\lambda t)$ olur.

@eq:mkv-poisson-density yoğunluğu bir çarpımdır. Bu yüzden $N_t = n$ verildiğinde $R, G_{n+2}, G_{n+3}, \ldots$ süreleri $\operatorname{Exp}(\lambda)$ dağılımlı ve bağımsızdır, ayrıca $(T_1, \ldots, T_n)$'den bağımsızdır. Kaydırılmış sürecin varış zamanları $R$, $R + G_{n+2}$ ve böyle devam eder. Yani süreç, @eq:mkv-gaps ile yeni bağımsız üstel boşluklardan kurulur ve $N_t$ ile $(T_1, \ldots, T_{N_t})$'den bağımsızdır. Bu değişkenler her $s \le t$ için $N_s$'yi belirler ve $\mathcal{F}_t$'yi üretir. Bu, ikinci iddiayı ispatlar. @def:mkv-poisson-process tanımının 3. maddesi buradan çıkar, çünkü $N_t - N_s$, $s$ kadar kaydırılmış sürecin $t - s$ anına kadarki sayısıdır. 2. madde için ikinci iddiayı $t_{k-1}$ anında uygulayın: son artım, $\mathcal{F}_{t_{k-1}}$ için ölçülebilir olan önceki artımlardan bağımsızdır. $k$ üzerinden tümevarım ispatı tamamlar.
:::

İspat, sayılardan fazlasını verdi. $\{N_t = n\}$ olayında $(T_1, \ldots, T_n)$'in yoğunluğu, $R$ üzerinden integral alındıktan sonra simpleks üzerinde $\lambda^n e^{-\lambda t}$ sabitidir. $\mathbb{P}(N_t = n)$'e bölün.

::: proposition prop:mkv-order-statistics (Sayı verildiğinde varışlar)
$N_t = n$ verildiğinde $(T_1, \ldots, T_n)$ varış zamanlarının $\{0 < t_1 < \cdots < t_n < t\}$ üzerindeki yoğunluğu $n! / t^n$'dir. Bu, $[0, t]$ aralığından seçilen $n$ bağımsız düzgün noktanın artan sıraya dizilmesiyle elde edilen dağılımdır.
:::

$n$ bağımsız düzgün noktanın sıralanışı $n!$ sıralanış üzerinde düzgündür ve sıralanmış vektörün simpleks üzerindeki yoğunluğu $n! / t^n$'dir. Demek ki süreci $[0, t]$ üzerinde kurmanın ikinci bir yolu şudur: $N_t \sim \operatorname{Poisson}(\lambda t)$ çekin, sonra $N_t$ tane düzgün nokta çekin ve sıralayın. Go kodu süreci her iki yolla kurar.

::: algorithm alg:mkv-poisson (Boşluklarla ve sıra istatistikleriyle Poisson süreci)
```go file=examples/P3/markov/markov.go region=poisson
// PoissonByGaps returns the arrival times in [0, T] of a Poisson process of
// rate lambda, built from independent exponential gaps.
func PoissonByGaps(rng *rand.Rand, lambda, T float64) []float64 {
    var t []float64
    s := rng.ExpFloat64() / lambda
    for s <= T {
        t = append(t, s)
        s += rng.ExpFloat64() / lambda
    }
    return t
}

// PoissonByOrder returns the arrival times in [0, T] of a Poisson process of
// rate lambda: first the number N of arrivals, with the Poisson law of mean
// lambda T, then N uniform points of [0, T] in increasing order.
func PoissonByOrder(rng *rand.Rand, lambda, T float64) []float64 {
    n := PoissonSample(rng, lambda*T)
    t := make([]float64, n)
    for i := range t {
        t[i] = T * rng.Float64()
    }
    sort.Float64s(t)
    return t
}

// PoissonSample draws from the Poisson law of mean m by inversion of its
// distribution function.
func PoissonSample(rng *rand.Rand, m float64) int {
    u := rng.Float64()
    k, p := 0, math.Exp(-m)
    cdf := p
    for u > cdf && p > 0 {
        k++
        p *= m / float64(k)
        cdf += p
    }
    return k
}

```
:::

$4$ tohumuyla ikinci yöntem, baştaki örneğin sayıları için $3.0026$ ortalamasını, $3.0100$ varyansını ve $0.0123$ kovaryansını verir. Sıklıkların Poisson dağılımından farkı en çok $0.003$'tür. @fig:mkv-poisson sürecin yollarını ve $N_{10}$'un dağılımını gösterir. @fig:mkv-order-statistics ise @prop:mkv-order-statistics önermesini test eder.

::: figure fig:mkv-poisson {fig=p3-mkv-poisson width=1.0 panels=2}
Üstel boşluklardan kurulan, hızı $1$ olan Poisson süreci (numpy tohumu $3$). (a) $[0, 20]$ üzerinde $N_t$'nin üç yolu; kesikli çizgi $t$ doğrusudur. (b) $10\,000$ çalıştırmada $N_{10}$'un sıklıkları; noktalar $\operatorname{Poisson}(10)$ olasılıklarıdır.
:::

::: figure fig:mkv-order-statistics {fig=p3-mkv-order-statistics width=1.0 panels=2}
$[0, 1]$ üzerinde hızı $10$ olan süreçler (numpy tohumu $14$); yalnızca $N_1 = 10$ olanlar tutulmuştur. Çalıştırmaların yaklaşık $0.127$'si tutulur; $\mathbb{P}(N_1 = 10) = 0.125$'tir. (a) Tutulan sekiz çalıştırmanın varışları. (b) Tutulan $10\,000$ çalıştırmanın birleştirilmiş varışları; kesikli çizgi düzgün yoğunluktur. Düzgün dağılıma Kolmogorov uzaklığı $0.0036$'dır.
:::

Küçük sayılar yasası aynı süreci ikinci bir yoldan verir. $[0, t]$ aralığını $t / m$ uzunluğunda $m$ parçaya bölün ve her parçaya, birbirinden bağımsız olarak, $\lambda t / m$ olasılıkla bir varış koyun. $[0, t]$ içindeki sayı $\operatorname{Bin}(m, \lambda t / m)$ dağılımlıdır ve bu, $m \to \infty$ iken $\operatorname{Poisson}(\lambda t)$'ye yakınsar (P1, @thm:poisson-limit). Ayrık aralıklardaki sayılar ayrık parçaları kullanır, bu yüzden bağımsızdır. Bu anlamda Poisson süreci, çok sayıda nadir ve bağımsız varış şansının limitidir.

::: check chk:mkv-poisson
1. $\mathbb{P}(T_1 > t)$ olasılığını @eq:mkv-gaps eşitliğinden ve $N_t \sim \operatorname{Poisson}(\lambda t)$'den bulun. Sonuçlar uyuşuyor mu?
2. $s < t$ için $\mathbb{E}[N_t N_s]$ değerini bulun. İpucu: $N_t = N_s + (N_t - N_s)$.
3. $N_1 = 1$ verildiğinde $T_1$'in dağılımı nedir? $N_1 = 2$ verildiğinde $\mathbb{E}[T_1]$ kaçtır?
:::
