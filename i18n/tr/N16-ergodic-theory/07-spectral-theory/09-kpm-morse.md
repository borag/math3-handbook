---
title: "Thue-Morse dizisi, ispatla ve hesapla"
source: content/N16-ergodic-theory/07-spectral-theory/09-kpm-morse.md
source_hash: "c36d6f08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_\zeta$, $T$ kaydırmasıyla Thue-Morse yerine koymasının sistemi (@ex:uqe-thue-morse) ve $f(x) = (-1)^{x_0}$ olsun. @eq:uqe-any-place gereğince her kelimenin $s_0, s_1, \dots$ parite dizisinde bir sıklığı vardır ve bu, kelimenin $X_\zeta$ içindeki ölçüsüne eşittir. Demek ki @eq:kpm-correlation limitleri vardır ve $\sigma = \sigma_f$ ile $\gamma(n) = \hat\sigma(n)$'dir.

$\gamma(2n)$'yi $s_{2k+2n}s_{2k} = s_{k+n}s_k = s_{2k+1+2n}s_{2k+1}$ eşitliğinden hesaplarız. $\gamma(2n+1)$ için $2k$ ve $2k + 1$ yerlerindeki çarpımlar $-s_{k+n}s_k$ ve $-s_{k+n+1}s_k$'dir. Demek ki
$$ \gamma(2n) = \gamma(n) , \qquad \gamma(2n + 1) = -\tfrac12 \big( \gamma(n) + \gamma(n + 1) \big) \qquad (n \ge 0) . $$ {#eq:kpm-morse-rules}
$n = 0$ için ikinci kural $3\gamma(1) = -1$ der.

::: algorithm alg:kpm-morse (Thue-Morse dizisinin korelasyonları)
Girdi: bir $N \ge 1$ sayısı. Çıktı: $\gamma(0), \dots, \gamma(N)$ kesirleri.

1. $\gamma(0) = 1$ ve $\gamma(1) = -\frac13$ alın.
2. $i = 2, \dots, N$ için $k = \lfloor \frac i2 \rfloor$ olsun. $i$ çift sayıysa $\gamma(i) = \gamma(k)$ alın. $i$ tek sayıysa $\gamma(i) = -\frac12(\gamma(k) + \gamma(k + 1))$ alın.
:::

Tek sayı olan $i \ge 3$ için $k + 1 < i$'dir, dolayısıyla adım 2 bilinen değerleri kullanır. $n = 9, \dots, 17$ için değerler $\frac16, 0, -\frac16, \frac13, -\frac16, 0, \frac16, -\frac13, \frac1{12}$'dir. $N = 16, 64, 256, 1024, 4096$ için $\gamma(n)^2$'nin $0 \le n < N$ üzerinden ortalamaları $0.11806$, $0.04384$, $0.01685$, $0.00663$ ve $0.00265$'tir. Bunlar $0$'a yakınsıyor gibi görünür. Bu sayılar bunu ispatlayamaz, ama kurallar ispatlayabilir.

::: theorem thm:kpm-morse (Thue-Morse dizisinin spektral ölçüsü)
$\sigma$ ölçüsünün atomu yoktur ve $\sigma$, Lebesgue ölçüsüne göre tekildir.
:::

::: proof
*Atom yoktur.* $S(N) = \sum_{n<N} \gamma(n)^2$ ve $C(N) = \sum_{n<N} \gamma(n)\gamma(n + 1)$ olsun. @eq:kpm-morse-rules gereğince
$$ S(2N) = S(N) + \tfrac14 \sum_{n<N} \big( \gamma(n) + \gamma(n + 1) \big)^2 = \tfrac32 S(N) + \tfrac12 C(N) + \tfrac14 \big( \gamma(N)^2 - 1 \big) $$ {#eq:kpm-morse-sum}
ve $C(2N) = \sum_{n<N} \gamma(2n + 1) (\gamma(n) + \gamma(n + 1)) = -\frac12 \sum_{n<N} (\gamma(n) + \gamma(n + 1))^2 \le 0$'dır. $\lvert \gamma(N) \rvert \le 1$ olduğundan, çift sayı olan her $N$ için $S(2N) \le \frac32 S(N)$ elde ederiz. Demek ki $\frac1N S(N)$ ortalaması $N$'den $2N$'ye geçerken en çok $\frac34$ ile çarpılır ve $2$'nin kuvvetleri boyunca $0$'a yakınsar. @thm:kpm-wiener gereğince atom yoktur.

*Ölçü için iki kural.* $\mathbb{T}$ üzerinde $D(x) = 2x$ olsun. $D_*\sigma$'nın katsayıları $\hat\sigma(2n) = \hat\sigma(n)$'dir, dolayısıyla @thm:kpm-herglotz gereğince $D_*\sigma = \sigma$'dır. $x \in [0, 1)$ ve $i = 0, 1$ için $\tau_i(x) = \frac{x + i}{2}$ ve $\rho = \frac12 \big( (\tau_0)_*\sigma + (\tau_1)_*\sigma \big)$ olsun. O zaman $\hat\rho(2n) = \hat\sigma(n)$ ve $\hat\rho(2n + 1) = 0$'dır. $(1 - \cos 2\pi x)\rho$ ölçüsünün katsayıları $\hat\rho(k) - \frac12 ( \hat\rho(k - 1) + \hat\rho(k + 1) )$'dir. @eq:kpm-morse-rules gereğince bunlar $\hat\sigma(k)$ sayılarıdır, dolayısıyla
$$ \sigma = (1 - \cos 2\pi x) \cdot \tfrac12 \big( (\tau_0)_*\sigma + (\tau_1)_*\sigma \big) . $$ {#eq:kpm-morse-measure}

*Tekillik.* $\sigma_a \ll m$ ve $\sigma_s \perp m$ ile $\sigma = \sigma_a + \sigma_s$ olsun (@thm:radn-lebesgue-decomposition). $D$ dönüşümü $m$'nin sıfır kümelerini sıfır kümelerine gönderir, dolayısıyla $D_*\sigma_s \perp m$'dir. $D$, $m$'yi korur, dolayısıyla $D_*\sigma_a \ll m$'dir ve teklik gereğince $D_*\sigma_a = \sigma_a$'dır. Lebesgue ölçüsü $D$ için ergodiktir (@prop:mps-doubling), dolayısıyla @lem:uqe-continuous gereğince bir $c \ge 0$ sayısıyla $\sigma_a = cm$'dir. @eq:kpm-morse-measure eşitliğinin sağ tarafı da $\ll m$ olan ölçüleri böyle ölçülere, $\perp m$ olan ölçüleri de böyle ölçülere gönderir. Demek ki $\sigma_a$ aynı eşitliği sağlar. $\sigma_a = cm$ için bu, $cm = (1 - \cos 2\pi x)cm$ der. Buna göre $c = 0$'dır.
:::

Demek ki $\sigma$ ne nokta kütlelerinin bir toplamıdır ne de bir yoğunluktur. Bu, tek bir fonksiyonun ölçüsüdür ve onun maksimal spektral tip olduğunu ileri sürmüyoruz. $\gamma(n)$ sayıları $0$'a yakınsamaz (@exr:kpm-morse-limit).

## Verilerden ölçüler

Verilen bir dizinin ölçüsünü nasıl görebiliriz? $s_0, \dots, s_{N-1}$ sayıları için *periodogram* şudur:
$$ I_N(x) = \frac1N \Big\lvert \sum_{k<N} s_k e^{-2\pi i k x} \Big\rvert^2 . $$ {#eq:kpm-periodogram}

::: proposition prop:kpm-periodogram (Periodogramlar yakınsar)
$(s_k)$, @eq:kpm-correlation korelasyonları bütün $n \ge 0$ için var olan sınırlı bir gerçek dizi olsun. $\mathbb{T}$ üzerinde $\hat\sigma(n) = \gamma(n)$ olan yalnız bir $\sigma$ ölçüsü vardır ve her $\varphi \in C(\mathbb{T})$ için $\int \varphi I_N \, dm \to \int \varphi \, d\sigma$ olur.
:::

::: proof
$n \ge 0$ için $e_n I_N$ ve $e_{-n}I_N$'nin integralleri $\frac1N \sum_{k<N-n} s_{k+n}s_k$'dir ve bu, $\gamma(n)$'ye yakınsar. @eq:kpm-square gereğince $I_N m$'nin katsayıları pozitif tanımlıdır, dolayısıyla $\gamma(\lvert n \rvert)$ listesi de öyledir ve @thm:kpm-herglotz, $\sigma$'yı verir. Yakınsama trigonometrik polinomlar için, kütleler sınırlı olduğundan @cor:sw-trigonometric gereğince de her $\varphi$ için geçerlidir.
:::

Thue-Morse dizisi ve $N = 2^n$ için, $k < 2^j$ iken $s_{k + 2^j} = -s_k$ olduğundan, @eq:kpm-periodogram içindeki toplam $n$ çarpanın bir çarpımıdır:
$$ \sum_{k<2^n} s_k e^{-2\pi i k x} = \prod_{j=0}^{n-1} \Big( 1 - e^{-2\pi i 2^j x} \Big) , \qquad I_{2^n}(x) = \prod_{j=0}^{n-1} 2 \sin^2(\pi 2^j x) . $$ {#eq:kpm-morse-product}
$x = \frac13$'te ve $x = \frac23$'te yoğunluk $(\frac32)^n$'dir, kütlesi ise $1$ kalır (@fig:kpm-morse-density).

::: figure fig:kpm-morse-density {fig=n16-kpm-morse-density width=0.95}
Thue-Morse dizisinin $n = 3$, $6$ ve $9$ için $I_{2^n}$ yoğunlukları. Yüksekliklerin ölçekleri farklıdır.
:::

::: algorithm alg:kpm-periodogram (Periodogram)
Girdi: $s_0, \dots, s_{N-1}$ sayıları ve ikinin bir $K \ge N$ kuvveti. Çıktı: $0 \le j < K$ için $I_N(\frac jK)$.

1. $N \le k < K$ için $s_k = 0$ alın.
2. $A_j = \sum_{k<K} s_k e^{-2\pi i jk/K}$'yi ikiye bölerek hesaplayın: çift numaralı ve tek numaralı yerler için $\frac K2$ uzunluğundaki $E_j$ ve $O_j$ toplamlarıyla $A_j = E_j + e^{-2\pi i j/K}O_j$ ve $A_{j + K/2} = E_j - e^{-2\pi i j/K}O_j$'dir.
3. $\frac1N \lvert A_j \rvert^2$'yi döndürün.
:::

Bu, hızlı Fourier dönüşümüdür. Her birinde $K$ toplama olan $\log_2 K$ düzeyi vardır. `Transform` fonksiyonu adım 2'dir.

```go file=examples/N16/spectral/spectral.go region=transform
// Transform returns the sums of a[k] e^(-2 pi i j k / n) over k, for
// 0 <= j < n. The length n of a must be a power of 2.
func Transform(a []complex128) []complex128 {
    n := len(a)
    if n == 1 {
        return []complex128{a[0]}
    }
    even := make([]complex128, n/2)
    odd := make([]complex128, n/2)
    for k := range n / 2 {
        even[k], odd[k] = a[2*k], a[2*k+1]
    }
    e, o := Transform(even), Transform(odd)
    out := make([]complex128, n)
    for j := range n / 2 {
        w := cmplx.Rect(1, -2*math.Pi*float64(j)/float64(n)) * o[j]
        out[j], out[j+n/2] = e[j]+w, e[j]-w
    }
    return out
}
```

$K$ değerin ortalaması $\frac1N \sum s_k^2$'dir. Tablo, @fig:kpm-opening içindeki üç diziyi $K = 2N$ ile gösteriyor. Birinci sayı en büyük değerdir. İkincisi, değerlerin en büyük yüzde birinin toplam içindeki oranıdır; bu yüzde bir, tam bir değer sayısına aşağı yuvarlanır. @fig:kpm-periodogram içindeki resim, $N = 2^{10}$ için periodogramları gösteriyor.

| $N$ | dönme | para | parite |
| --- | --- | --- | --- |
| $2^6$ | $25.9$, $0.203$ | $4.77$, $0.037$ | $10.8$, $0.084$ |
| $2^{10}$ | $391$, $0.860$ | $5.78$, $0.052$ | $55.0$, $0.255$ |
| $2^{14}$ | $6273$, $0.980$ | $9.91$, $0.056$ | $279$, $0.451$ |

::: figure fig:kpm-periodogram {fig=n16-kpm-periodogram width=0.95}
Üç dizinin $N = 1024$ için, $[0, \frac12]$ içindeki $\frac{j}{2048}$ noktalarında periodogramları. Yüksekliklerin ölçekleri farklıdır.
:::

Dönme için en büyük değer, bir nokta kütlesi için olduğu gibi, $N$ gibi büyür. Para için yavaş büyür ve oran küçük kalır. Burada periodogram, @prop:kpm-periodogram önermesinin integralleri anlamında $1$ yoğunluğuna yakınsar. Bir noktada bu bozulabilir: bağımsız hilesiz işaretler için $I_N(0)$'ın ortalaması $1$, ikinci momenti $3 - \frac2N$'dir, dolayısıyla kareler ortalamasında $1$'e yakınsamaz. Parite dizisi için en büyük değer $N$'den daha yavaş büyür ve oran büyür. Bu, @thm:kpm-morse ile uyumludur. Ama sonlu sayıda terimin tablosu küçük bir atomu ya da küçük bir yoğunluğu dışlayamaz.

## Bölümün sistemleri

Tablo bulduklarımızı bir araya getiriyor. Burada $\alpha$ irrasyoneldir.

| Sistem | $U$ üniter mi | Özdeğerler | $L^2_0(\mu)$ üzerinde $\sigma_f$ ölçüleri | Kronecker çarpanı |
| --- | --- | --- | --- | --- |
| $\alpha$ kadar dönme | evet | $e^{2\pi i k\alpha}$ | nokta kütlelerinin toplamları | sistemin kendisi |
| ikiye katlama dönüşümü | hayır | $1$ | yoğunluklar | tek bir nokta |
| iki yönlü Bernoulli kaydırması | evet | $1$ | yoğunluklar, sayılabilir Lebesgue spektrumu | tek bir nokta |
| kedi dönüşümü | evet | $1$ | yoğunluklar, sayılabilir Lebesgue spektrumu | tek bir nokta |
| @ex:kpm-skew örneğindeki çarpık çarpım | evet | $e^{2\pi i k\alpha}$ | nokta kütleleri artı yoğunluklar | $\alpha$ kadar dönme |

::: check chk:kpm-morse
1. $\gamma(18)$ ve $\gamma(19)$'u hesaplayın.
2. Parite dizisinin $I_4(x)$ değerini $x = \frac12$'de ve $x = \frac13$'te hesaplayın.
3. $\pm 1$ olan $N$ terimli bir periodogramın en büyük değeri en çok $N$'dir. Neden ve ne zaman $N$ olur?
:::
