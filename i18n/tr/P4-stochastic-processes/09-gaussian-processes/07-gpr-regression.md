---
title: "Koşullama ve regresyon"
source: content/P4-stochastic-processes/09-gaussian-processes/07-gpr-regression.md
source_hash: "3e2a8d1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X = (X_t)_{t \in T}$, ortalaması $m$ ve kovaryans fonksiyonu $K$ olan bir Gauss süreci olsun. Onu $t_1, \ldots, t_n \in T$ anlarında gürültüyle gözlemleriz:
$$ Y_i = X_{t_i} + \varepsilon_i , \qquad i = 1, \ldots, n , $$ {#eq:gpr-observations}
Burada $\varepsilon_i$'ler bağımsızdır, ortalaması $0$ ve varyansı $\sigma^2 \ge 0$ olan normal değişkenlerdir ve $X$'ten bağımsızdır. $Y = (Y_1, \ldots, Y_n)$, $m_n = (m(t_i))_i$, $k(s) = (K(s, t_i))_i$ ve şunu yazın:
$$ A = \big( K(t_i, t_j) \big)_{i, j} + \sigma^2 I . $$

::: theorem thm:gpr-posterior (Gürültülü değerler verildiğinde Gauss süreci) {lean="none: the conditional law and the formula for the Gaussian density are long and are not in Lean yet"}
$A$ tersinir olsun. $\sigma^2 > 0$ ise bu geçerlidir. $y \in \mathbb{R}^n$ ve $s, t \in T$ için şunları tanımlayın:
$$ \hat m_y(s) = m(s) + \langle k(s), A^{-1} (y - m_n) \rangle , \qquad \hat K(s, t) = K(s, t) - \langle k(s), A^{-1} k(t) \rangle . $$ {#eq:gpr-posterior}

1. Bütün $s$'ler için $X_s = \hat m_Y(s) + R_s$'dir; burada $R$, kovaryansı $\hat K$ olan, $Y$'den bağımsız, merkezlenmiş bir Gauss sürecidir.
2. $\hat m_y + R$ yollarının dağılımları, $Y = y$ verildiğinde $X$'in bir düzenli koşullu dağılımıdır. Dolayısıyla $Y = y$ verildiğinde süreç, ortalaması $\hat m_y$ ve kovaryansı $\hat K$ olan bir Gauss sürecidir.
3. $Y$'nin $\mathbb{R}^n$ üzerinde bir yoğunluğu vardır ve bunun $y$'deki logaritması şudur:
$$ -\tfrac12 \langle y - m_n, A^{-1} (y - m_n) \rangle - \tfrac12 \ln \det A - \tfrac{n}{2} \ln(2\pi) . $$ {#eq:gpr-marginal}
:::

::: proof
$\sigma^2 > 0$ ise @eq:gpr-psd gereğince $a \ne 0$ için $\langle a, Aa \rangle \ge \sigma^2 |a|^2 > 0$'dır. Dolayısıyla $A$ tersinirdir.

1. $R_s = X_s - \hat m_Y(s)$ olsun. Sonlu sayıda $R_s$, $Y$ ile birlikte, koordinatları $X_{s_i}$, $X_{t_j}$, $\varepsilon_j$ olan bir vektörün afin bir görüntüsüdür. $X$ ve gürültü bağımsız olduğundan bu vektör bir Gauss vektörüdür. Dolayısıyla $R_s$'ler ve $Y$ birlikte bir Gauss vektörü oluşturur ve $\mathbb{E}[R_s] = 0$'dır. $Y$'nin kovaryans matrisi $A$'dır ve $\operatorname{Cov}(X_s, Y_j) = K(s, t_j)$'dir. Demek ki $R_s$'nin $Y$ ile kovaryanslarının satırı $k(s)^{\mathsf T} - k(s)^{\mathsf T} A^{-1} A = 0$'dır. @prop:lind-uncorrelated-independent ve @thm:indep-pi-system gereğince $R$, $Y$'den bağımsızdır. $\hat m_Y(t)$, $Y$'nin afin bir fonksiyonu olduğundan
$$ \operatorname{Cov}(R_s, R_t) = \operatorname{Cov}(R_s, X_t) = K(s, t) - \langle k(s), A^{-1} k(t) \rangle . $$

2. $(x, y) \mapsto \hat m_y + x$ dönüşümü $\mathbb{R}^T \times \mathbb{R}^n$'den $\mathbb{R}^T$'ye ölçülebilirdir. İddia, @prop:gpr-bridge ispatındaki gibi, Fubini teoremiyle madde 1'den çıkar.

3. $A$ simetrik ve pozitif tanımlıdır, dolayısıyla tersinir bir $L$ ile $A = LL^{\mathsf T}$'dir (@thm:cholesky). O zaman $Y$'nin dağılımı, standart normal bir $Z$ vektörüyle $m_n + LZ$'ninkidir. Determinantı $\det L = \sqrt{\det A}$ olan $y = m_n + Lz$ değişken değiştirmesi yoğunluğu verir.
:::

Tek bir $s$ anı için bu, @prop:cexp-gaussian önermesidir. $\hat m_y$ ve $\hat K$ ile yapılan öngörülere **Gauss süreci regresyonu** (Gaussian process regression) denir. Üç açıklama:

- $\hat K$, $y$ değerlerine bağlı değildir. $K$ ve $\sigma^2$ biliniyorsa bant, veri gelmeden önce bilinir.
- $\sigma^2 = 0$ için $\hat m_y(t_i) = y_i$ ve $\hat K(t_i, t_i) = 0$'dır: öngörü veri noktalarından geçer.
- Varyansı $\sigma^2$ olan bağımsız bir $\varepsilon$ ile yeni bir $X_s + \varepsilon$ gürültülü değerinin, veri verildiğindeki varyansı $\hat K(s, s) + \sigma^2$'dir. Gelecekteki ölçümler için bir bant bu sayıyı kullanmalıdır.

::: algorithm alg:gpr-posterior (Gürültülü değerler verildiğinde ortalama ve varyans)
$A$'nın tek bir Cholesky ayrışımı yaklaşık $n^3/6$ çarpmaya mal olur. Sonra her ortalama $n$, her varyans yaklaşık $n^2/2$ çarpmaya mal olur. Kod $m = 0$ içindir.

```go file=examples/P4/gaussproc/gaussproc.go region=posterior
// At returns the mean and the variance of X_s given the values y at the times
// p.t. Here p.L is the Cholesky factor of A, and p.alpha solves A alpha = y.
func (p *Posterior) At(s float64) (mean, variance float64) {
    c := make([]float64, len(p.t))
    for i, u := range p.t {
        c[i] = p.k(s, u)
        mean += c[i] * p.alpha[i]
    }
    variance = p.k(s, s)
    for _, w := range forward(p.L, c) {
        variance -= w * w
    }
    return mean, variance
}
```
:::

::: lean alg:gpr-posterior
:::

::: example ex:gpr-toy (Beş gözlem)
$m = 0$, $K(s, t) = e^{-(s - t)^2/2}$ ve $\sigma = 0.1$ alın. Uydurma veri, $0.5$, $1.2$, $2.5$, $3.2$, $4$ anlarındaki $0.6$, $1.1$, $0.2$, $-0.7$, $-0.5$ değerleridir (@fig:gpr-posterior). $1.2$ veri noktasında ortalama $1.09$, standart sapma $0.10$'dur. İki nokta arasında, $1.85$'te, bunlar $1.00$ ve $0.17$'dir. Veriden uzak olan $6$ anında $0.08$ ve $0.98$'dir; bunlar, verisi olmayan sürecin $0$ ve $1$ değerlerine hemen hemen eşittir.
:::

::: figure fig:gpr-posterior {fig=p4-gpr-posterior width=1.0}
@ex:gpr-toy örneğinin $\hat m_y$ ortalaması (düz çizgi), $1.96$ standart sapmalık bandıyla (standart sapma $\sqrt{\hat K(s, s)}$); beş veri noktası; ve koşullu dağılımın simüle edilmiş üç yolu (ince), numpy tohumu $3$ ile. Bant veriye yakın yerlerde dardır, veri olmayan yerlerde açılır.
:::

## Kovaryansın seçilmesi

Kovaryansın, bir varyans ve bir uzunluk gibi, $\theta$ parametreleri vardır. Olağan seçim, yoğunluğun logaritmasını, yani $A = A_\theta$ ile @eq:gpr-marginal ifadesini, $y$ verisinde maksimum yapar. Buna $\theta$'nın log-olabilirliği deriz. Birinci terim, veriyi açıklayan bir kovaryansı ödüllendirir. $-\frac12 \ln \det A$ terimi, her şeyi açıklayabilecek bir kovaryansı cezalandırır. @ex:gpr-toy örneğinde log-olabilirlik $1$ uzunluğu için $-4.23$, $0.1$ için $-5.78$ ve $10$ için $-34.54$'tür.

::: algorithm alg:gpr-fit (Parametreleri olabilirlikle uydurma)
Log-olabilirliğin birden çok yerel maksimumu olabilir, bu yüzden fonksiyon birçok başlangıçtan arar. `Minimize`, $l$ log-olabilirlik olmak üzere, $-l$ için bir yarı-Newton inişidir. Bulunan en iyi maksimum, global maksimum olmayabilir.

```go file=examples/P4/gaussproc/gaussproc.go region=fit
    for r := 0; r < restarts; r++ { // the first start is the given one
        u := make([]float64, len(start))
        for i := range u {
            u[i] = math.Log(start[i])
            if r > 0 {
                u[i] += 2*rng.Float64() - 1
            }
        }
        if u, v := Minimize(f, u); v < best { // f(u) = -l(exp u)
            best, bestU = v, u
        }
    }
```
:::

::: lean alg:gpr-fit
:::

## Mauna Loa kaydı

Aralık 2015'e kadarki $694$ ayı, $351.23$ ppm olan ortalamaları çıkarılmış olarak kullanır, 2016'dan 2025'e kadarki $120$ ayı ise dışarıda tutarız. Kovaryans, Carl Rasmussen ve Christopher Williams'ınkidir [@rasmussenwilliams2006, Kısım 5.4.3]. İki anın yıl cinsinden $d$ farkı için şudur:
$$ \theta_1^2 e^{-\frac{d^2}{2 \theta_2^2}} + \theta_3^2 \exp\Big( -\frac{d^2}{2 \theta_4^2} - \frac{2 \sin^2(\pi d)}{\theta_5^2} \Big) + \theta_6^2 \Big( 1 + \frac{d^2}{2 \theta_8 \theta_7^2} \Big)^{-\theta_8} + \theta_9^2 e^{-\frac{d^2}{2 \theta_{10}^2}} , $$ {#eq:gpr-mauna-loa}
Buna, varyansı $\theta_{11}^2$ olan bağımsız gürültü eklenir. Terimler yavaş eğilimin, mevsimin, birkaç yıl süren düzensizliklerin ve birkaç hafta süren hataların yerini tutar. İlk ikisi ve sonuncusu @prop:gpr-closure ve @ex:gpr-four-covariances gereğince kovaryans fonksiyonlarıdır. $\theta_8 = 1$ olarak sabitleriz. O zaman üçüncüsü, bir Laplace dağılımının karakteristik fonksiyonunun $\theta_6^2$ katıdır (@ex:chf-laplace-cauchy), dolayısıyla @thm:gpr-spectral uygulanır. $\theta_8$ serbest bırakıldığında, $\theta_8$ $0$'a giderken, log-olabilirlik yavaşça, yaklaşık $2$ kadar yükselir.

$1$ tohumundan $30$ başlangıçla `Fit`, üç farklı yerel maksimumda biter. Log-olabilirlik, bunların en iyisi olan ve $5$ başlangıçtan ulaşılan maksimumda $-162.09$, $23$ başlangıçtan ulaşılan ikincide $-162.27$ ve üçüncüde $-180.17$'dir. İlk ikisi başlıca eğilimde farklıdır.

| | en iyi maksimum | ikinci maksimum |
| --- | --- | --- |
| eğilim, $\theta_1$ büyüklüğü ve $\theta_2$ uzunluğu | $195$ ppm, $127$ yıl | $60$ ppm, $36$ yıl |
| mevsim, $\theta_3$ büyüklüğü ve $\theta_4$ uzunluğu | $2.8$ ppm, $146$ yıl | $2.8$ ppm, $144$ yıl |
| gürültü $\theta_{11}$ | $0.20$ ppm | $0.20$ ppm |
| 2015'ten 2016-2025: ortalama hata | $2.30$ ppm | $0.98$ ppm |
| $\%95$'lik bandın içindeki aylar | $120$ aydan $50$'si | $120$ aydan $117$'si |
| Aralık 2025: hata, bandın yarı genişliği | $3.98$, $3.01$ ppm | $1.86$, $5.72$ ppm |
| bir ay ilerisi: ortalama mutlak hata | $0.29$ ppm | $0.28$ ppm |

Hata, ölçülen değer eksi öngörüdür ve bantlar gürültülü değerler içindir. Kural, en iyi olabilirliği almaktı. Dolayısıyla 2015'in sonunda yaptığımız öngörü birinci sütundur ve bu öngörü başarısız olur (@fig:gpr-mauna-loa). Ortalama hatası, Kısım 9.1'deki formülün $2.03$ ppm'inin üzerindedir.

::: figure fig:gpr-mauna-loa {fig=p4-gpr-mauna-loa width=1.0 panels=2}
2016'dan 2025'e kadarki dönem için, Aralık 2015'e kadarki aylardan yapılan öngörü, $\%95$'lik bandıyla, ve dışarıda tutulan aylar (noktalar). (a) En iyi maksimumda ölçülen değerler banttan yukarıdan çıkar. (b) İkinci maksimumda bant daha geniştir ve $120$ aydan $117$'sini içerir.
:::

Geçmişi eşit derecede iyi açıklayan iki parametre kümesi gelecek konusunda neden anlaşamaz? Birincide eğilimin uzunluğu $127$ yıldır. Eğilim on yıl boyunca hemen hemen sabittir, bu yüzden bant dar kalır. İkincide eğilim birkaç on yıl içinde bükülebilir. $58$ yıllık veri böyle iki uzunluktan azını içerir ve log-olabilirlikteki $0.18$'lik bir fark hiçbirinin lehine kanıt değildir.

Bant, parametreleri ve çıkarılan ortalamayı biliniyor sayar, dolayısıyla dürüst bir kuşku için fazla dardır. $120$ ay da $120$ bağımsız test vermez. Bir öngörünün hataları tek bir eğilimin hatasını paylaşır, dolayısıyla $120$'de $117$ sayısı, şanslı tek bir denemeye yakındır.

Gelecek ay için öngörü daha iyi bir testtir. 2015'in parametreleriyle, dışarıda tutulan her ay için, ondan önceki bütün aylara koşullarız. Bandın yarı genişliği $0.58$ ppm'dir ve iki sütun hemen hemen aynı sonucu verir: $120$ aydan $107$'si ve $109$'u içeridedir, beklenen ise $114$ olurdu. On yıl için cevap, eğilim hakkında neye inanıldığına bağlıdır.

::: check chk:gpr-regression
1. Aynı $t_1 = t_2$ anında iki gözlem ve $\sigma^2 = 0$. Ne ters gider ve bu ne anlama gelir?
2. @ex:gpr-toy örneğinde öngörü $100$ anında ne yapar?
3. Bir öngörünün varyansı, bir $y_i$ değerinin aykırı değer olduğunu neden göstermez?
:::
