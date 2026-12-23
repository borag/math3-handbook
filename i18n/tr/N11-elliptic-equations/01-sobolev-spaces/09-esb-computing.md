---
title: "Enerjilerle hesap"
source: content/N11-elliptic-equations/01-sobolev-spaces/09-esb-computing.md
source_hash: "322632ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Diskte harmonik bir fonksiyonun enerjisi

$B$ birim disk olsun ve $g \in L^2(\partial B)$'nin Fourier serisi şu olsun:
$$ g(\theta) = \frac{a_0}{2} + \sum_{k=1}^\infty (a_k \cos k\theta + b_k \sin k\theta) . $$
Harmonik genişletmesi $u(r, \theta) = \frac{a_0}{2} + \sum_{k=1}^\infty r^k (a_k \cos k\theta + b_k \sin k\theta)$'dır. $g$'nin bir iz olup olmadığına katsayılardan karar verebiliriz.

::: proposition prop:esb-disc-energy (Çember üzerinde izler)
$Tv = g$ olan bir $v \in H^1(B)$ fonksiyonunun var olması, ancak ve ancak şu geçerliyse doğrudur:
$$ E(g) = \pi \sum_{k=1}^\infty k \, (a_k^2 + b_k^2) < \infty . $$ {#eq:esb-disc-energy}
Bu durumda $u$ harmonik genişletmesi $H^1(B)$'dedir, $Tu = g$ ve $\int_B |\nabla u|^2 \, dx = E(g)$'dir ve $Tv = g$ olan bütün $v \in H^1(B)$ için $\int_B |\nabla v|^2 \, dx \ge E(g)$'dir.
:::

::: proof
*Yeterlilik.* $u_N$, $k \le N$ olan terimlerin toplamı olsun. Terimler $L^2(B)$'de ortogonaldir, gradyanları da öyledir. @ex:pne-disc gereğince $u_N - u_M$'nin enerjisi $\pi \sum_{M < k \le N} k (a_k^2 + b_k^2)$'dir ve karesinin integrali en çok aynı sayıdır. Demek ki $E(g) < \infty$ ise $u_N$'ler $H^1(B)$'de bir Cauchy dizisi oluşturur. Limit, enerjisi $E(g)$ olan $u$'dur. $u_N$'lerin izleri $g$'nin kısmi toplamlarıdır, dolayısıyla $Tu = g$'dir.

*Gereklilik ve minimum.* $Tv = g$ olan $v \in H^1(B)$ alalım. Önce $v$, $\bar B$ üzerinde $C^1$ sınıfından olsun. @eq:pne-fourier-bound sınırının ispatı sinüsler için Bessel eşitsizliğini kullanır. Kosinüslerle de birlikte şunu verir:
$$ \int_B |\nabla v|^2 \, dx \ge \pi \sum_{k=1}^M k \, (a_k^2 + b_k^2) $$
ve bu, her $M$ için geçerlidir. Genel bir $v$ için, $v_j$'ler $\bar B$ üzerinde $C^1$ sınıfından olmak üzere $H^1(B)$'de $v_j \to v$ alın. @thm:esb-trace gereğince izler $L^2(\partial B)$'de yakınsar, dolayısıyla katsayılar yakınsar ve eşitsizlik $v$ için geçerlidir. $M \to \infty$ olsun.
:::

N8'in diliyle koşul, $g \in H^{1/2}(\mathbb{T})$ olduğunu söyler (@def:ltwo-sobolev). Bu, N9'un Dirichlet ilkesinin doğru fonksiyon sınıfıyla olan hâlidir: pürüzsüz sınır verisi gerektirmez ve hangi verilere izin olduğunu tam olarak söyler.

::: example ex:esb-three-data (Üç sınır fonksiyonu)
1. *Bir köşe.* $|\theta| \le \pi$ için $g(\theta) = |\theta|$ olsun. O zaman $k$ tek sayıysa $a_k = -\frac{4}{\pi k^2}$'dir ve $k \ge 1$ olan öteki katsayılar $0$'dır. Demek ki $E(g) = \frac{16}{\pi} \sum_{k \text{ tek sayı}} k^{-3} = \frac{14 \, \zeta(3)}{\pi} = 5.357$'dir.
2. *Bir sıçrama.* $0 < \theta < \pi$ için $g = 1$ ve $-\pi < \theta < 0$ için $g = -1$ olsun. O zaman $k$ tek sayıysa $b_k = \frac{4}{\pi k}$'dir ve $E(g) = \frac{16}{\pi} \sum_{k \text{ tek sayı}} \frac1k = \infty$'dur. $H^1(B)$'deki hiçbir fonksiyonun izi bu değildir. Sınırının bir yarısı sıcak, bir yarısı soğuk olan bir diskin sıcaklığının enerjisi sonsuzdur.
3. *Hadamard'ın fonksiyonu.* @prop:pne-hadamard önermesindeki $g = \sum_n n^{-2} \sin(n! \, \theta)$ için, $g$ sürekli olduğu hâlde, $E(g) = \pi \sum_n n! \, n^{-4} = \infty$'dur.
:::

Demek ki bir iz ancak ince bir biçimde süreksiz olabilir. Bir sıçrama fazladır, ama @ex:esb-loglog örneğinin bir yarım disk üzerinde gösterdiği gibi, $\theta = 0$'ın yakınında $\log \log \frac{e}{|\theta|}$'ya izin vardır. @fig:esb-trace birinci ve ikinci fonksiyonu karşılaştırıyor.

::: figure fig:esb-trace {fig=n11-esb-trace width=0.95}
İki sınır fonksiyonu için, diskteki harmonik genişletmenin düzey eğrileri. (a) $g = |\theta|$. Enerji $5.357$'dir. (b) İki noktada $-1$'den $1$'e sıçrama. Bütün düzey eğrileri bu noktalara gider. Bunların yakınında $|\nabla u|$, uzaklığın tersi gibi büyür ve enerji sonsuzdur.
:::

::: algorithm alg:esb-disc-energy (Diskte harmonik bir fonksiyonun enerjisi)
Girdi: $1 \le k \le K$ için $a_k, b_k$ katsayıları ve $r$'deki ve $\theta$'daki adımların $N$ ve $M$ sayıları. Çıktı: @eq:esb-disc-energy ile enerji ve $r_i = \frac iN$, $\theta_j = \frac{2\pi j}{M}$ ızgarası üzerinde $u$'nun farklarıyla enerji. Her hücre için, $r$'deki ve $\theta$'daki fark bölümlerinin karelerinin hücrenin alanıyla çarpımını toplama ekleyin.
:::

```go file=examples/N11/sobolev/sobolev.go region=series
// SeriesEnergy returns pi times the sum of k(a_k^2 + b_k^2). The slices hold
// the coefficients from k = 1 on, and they have the same length.
func SeriesEnergy(a, b []float64) float64 {
    sum := 0.0
    for i := range a {
        sum += float64(i+1) * (a[i]*a[i] + b[i]*b[i])
    }
    return math.Pi * sum
}
```

```go file=examples/N11/sobolev/sobolev.go region=grid
// GridEnergy adds the squares of the quotients of differences of u over the
// cells of a polar grid with n steps in r and m steps in theta.
func GridEnergy(u func(r, theta float64) float64, n, m int) float64 {
    h, k := 1/float64(n), 2*math.Pi/float64(m)
    sum := 0.0
    old := make([]float64, m+1) // the row for the radius r - h
    for j := range old {
        old[j] = u(0, float64(j)*k)
    }
    for i := 1; i <= n; i++ {
        r := float64(i) * h
        weight := 1.0
        if i == n {
            weight = 0.5 // the trapezoidal rule at r = 1
        }
        now := make([]float64, m+1)
        for j := range now {
            now[j] = u(r, float64(j)*k)
        }
        for j := 0; j < m; j++ {
            ur := (now[j] - old[j]) / h
            ut := (now[j+1] - now[j]) / k
            sum += (ur*ur*(r-h/2) + weight*ut*ut/r) * h * k
        }
        old = now
    }
    return sum
}
```

$k \le 6$ ile $a_k, b_k$'nin on rastgele seçimi ve $N = 400$, $M = 800$ için iki enerji üç basamağa kadar aynıdır. @ex:esb-three-data örneğinin köşesi ve sıçraması için ızgara, $M = 4N$ ile ve köşe için $k = 199$'a kadar olan terimlerle, şunları verir:

| $N$ | köşe | sıçrama |
| --- | --- | --- |
| $25$ | $5.362$ | $11.43$ |
| $50$ | $5.357$ | $13.20$ |
| $100$ | $5.357$ | $14.96$ |

Köşenin enerjisi hemen hazırdır. Sıçramanın enerjisi her satırda yaklaşık $1.77$ büyür ve hiç durmaz. $-1$'den $1$'e bir sıçramanın yakınında, $\rho$ uzaklığında gradyanın uzunluğu $\frac{2}{\pi\rho}$'dur, dolayısıyla en küçük uzaklığın her yarılanması iki sıçramanın her biri için $\frac{4}{\pi^2} \cdot \pi \log 2$, toplamda $\frac{8 \log 2}{\pi} = 1.765$ ekler.

## Sonlu mu, sonsuz mu

Bir ızgara üzerinde enerjileri toplayan bir program, $H^1$'de olmayan bir fonksiyon için de her zaman sonlu bir sayı döndürür. $\mathbb{R}^3$'ün birim yuvarında $u = |x|^{-a}$ için, $E_\varepsilon$, $B_\varepsilon$'un dışındaki enerji olsun. @eq:esb-power-energy hesabı gereğince şu geçerlidir:
$$ E_\varepsilon = 4\pi a^2 \int_\varepsilon^1 r^{-2a} \, dr , \qquad \frac{E_{\varepsilon/4} - E_{\varepsilon/2}}{E_{\varepsilon/2} - E_\varepsilon} = 2^{2a - 1} . $$ {#eq:esb-ratio}
Enerji ancak ve ancak bu oran $1$'den küçükse sonludur. O zaman artışlar yakınsak bir geometrik seri oluşturur ve toplamı, daha ne kadarının eksik olduğunu söyler.

::: algorithm alg:esb-power-energy (Küçük bir yuvarın dışında bir kuvvetin enerjisi)
Girdi: $a > 0$, bir $\varepsilon < 1$ yarıçapı ve bir $N$ çift sayısı. Çıktı: $n = 3$ için $E_\varepsilon$. $r = e^{-s}$ koyun; böylece $E_\varepsilon = 4\pi a^2 \int_0^{\log(1/\varepsilon)} e^{(2a - 1)s} \, ds$ olur. Simpson kuralını $N$ adımla kullanın.
:::

```go file=examples/N11/sobolev/sobolev.go region=power
// PowerEnergy returns the energy of |x|^(-a) in the unit ball of space outside
// the ball of radius eps, by Simpson's rule with n steps in s = log(1/r).
func PowerEnergy(a, eps float64, n int) float64 {
    h := math.Log(1/eps) / float64(n)
    sum := 0.0
    for i := 0; i <= n; i++ {
        weight := 2.0
        if i == 0 || i == n {
            weight = 1
        } else if i%2 == 1 {
            weight = 4
        }
        sum += weight * math.Exp((2*a-1)*float64(i)*h)
    }
    return 4 * math.Pi * a * a * sum * h / 3
}
```

$\varepsilon = 10^{-3}$ ile @eq:esb-ratio oranı $a = 0.4$ için $0.871$, $a = 0.5$ için $1.000$, $a = 0.6$ için $1.149$'dur. @exr:esb-compute-powers enerjileri ister.

::: pitfall pit:esb-grid-energy (Sonlu bir sayı ispat değildir)
$\varepsilon = 10^{-3}$'te $a = 0.45$ ve $a = 0.55$ için enerjiler $12.69$ ve $37.83$'tür. Birinci durumda $25.45$ olan enerjinin yarısı, ikincisinde sonsuz bir parçası hâlâ eksiktir. Enerjiyi üç ızgara üzerinde hesaplayın ve @eq:esb-ratio oranına bakın.
:::

::: check chk:esb-computing
1. Diskte sınır değerleri $\cos^2 \theta$ olan harmonik fonksiyonun enerjisini bulun.
2. $g$ sınır fonksiyonu için $a_k = \frac{1}{k}$ ve $b_k = 0$'dır. $g$, $H^1(B)$'deki bir fonksiyonun izi midir? Ya $a_k = \frac{1}{k \log(k + 1)}$ için?
3. Üç ızgara üzerinde bir fonksiyonun enerjisi $\varepsilon$, $\frac\varepsilon2$ ve $\frac\varepsilon4$ ile $3.00$, $3.40$ ve $3.60$'tır. Limiti tahmin edin.
:::
