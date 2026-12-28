---
title: Sınırları hesaplamak
source: content/P7-mathematical-statistics/03-unbiased-estimation/10-unbi-computing.md
source_hash: "3dd611a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Simülasyonla bilgi

@eq:unbi-information integralinin kapalı bir biçimi yoksa modelden veri çeker ve ortalamalar alırız. Aynı çekilişler, skorun ortalamasının $0$ olup olmadığını da test eder.

::: algorithm alg:unbi-information (Bir log-yoğunluktan bilgi)
Girdi: $\ln p_\theta(x)$ için bir fonksiyon, bir $\theta \in \mathbb{R}^k$ noktası, $P_\theta$'dan $N$ çekiliş ve bir $\varepsilon > 0$ adımı. Çıktı: ortalama skor $\bar s$, bir $\hat I$ matrisi ve en büyük standartlaştırılmış ortalama $z$.

1. Her $x$ çekilişi için skoru, $e_i$ birim vektörleriyle, merkezî farklardan hesaplayın: $s_i = \frac{1}{2\varepsilon} ( \ln p_{\theta + \varepsilon e_i}(x) - \ln p_{\theta - \varepsilon e_i}(x) )$.
2. $\bar s$, $s$ vektörlerinin ortalaması ve $\hat I$, $s s^{\mathsf T}$ matrislerinin ortalaması olsun.
3. $z = \max_i \lvert \bar s_i \rvert \, ( (\hat I_{ii} - \bar s_i^2)/N )^{-1/2}$ olsun. $\bar s_i = 0$ olan bir terim $0$, $\bar s_i \ne 0$ ve $\hat I_{ii} = \bar s_i^2$ olan bir terim $\infty$ sayılır. $z > 4$ ise bir koşulun sağlanmıyor olabileceğini bildirin.
:::

```go file=examples/P7/bounds/bounds.go region=information
for range n {
    s := Score(logp, theta, draw(), step)
    for i := range s {
        mean[i] += s[i] / size
        for j := range s {
            info[i][j] += s[i] * s[j] / size
        }
    }
}
```

$a = 2$, $b = 1$ olan gama dağılımı ve $N = 200\,000$ çekiliş için program $z = 0.21$ verir; $\hat I$'nın elemanları da $0.6449$, $0.9996$ ve $1.9984$ çıkar. Doğruları $0.6449$, $1$ ve $2$'dir. $\theta = 1$ parametresiyle $(0, 1)$ üzerindeki düzgün dağılım için skor her çekilişte $-1$'dir. Program bunu bildirir. Küçük bir $z$ koşulları ispatlamaz.

## Üç sınır ve üç model

Tablo on değer içindir. Van Trees sınırı, her kestiricinin hata kareler ortalamasının, noktanın etrafındaki yarı uzunluğu $1$ olan aralıkta kosinüs önseli üzerinden ortalaması içindir.

| model ve hedef | Cramér-Rao | Hammersley-Chapman-Robbins | van Trees | en iyi yansız |
| --- | --- | --- | --- | --- |
| Poisson, $e^{-\lambda}$, $\lambda = 3.6$ noktasında | $2.69 \cdot 10^{-4}$ | $3.24 \cdot 10^{-4}$ | $0.67 \cdot 10^{-4}$ | $3.24 \cdot 10^{-4}$ |
| $N(\theta, 1)$, $\theta$, $0$ noktasında | $0.1$ | $0.1$ | $0.0503$ | $0.1$ |
| $(0, \theta)$ üzerinde düzgün, $\theta$, $1$ noktasında | yok | $0.00559$ | yok | $0.00833$ |

“Yok” sözcüğü koşulların sağlanmadığını belirtir.

## Jackknife'tan yansız bir kestirim

P2'deki [[jackknife]] her seferinde bir değeri dışarıda bırakır. $X_i$ olmadan değerleri $\hat\psi_{(i)}$ olan bir $\hat\psi$ istatistiği için şudur:
$$ \hat\psi_J = n \hat\psi - \frac{n - 1}{n} \sum_{i=1}^n \hat\psi_{(i)} . $$ {#eq:unbi-jackknife}
$\hat\psi$'nin yanlılığı bütün örneklem büyüklükleri için tam olarak $\frac an$ ise jackknife onu giderir (@thm:boot-jackknife-bias). Yanlılığın başka terimleri varsa bunların bir parçası kalır.

::: example ex:unbi-jackknife (Jackknife yanlılığı tam olarak gidermez)
$n$ Poisson sayımı için $\hat\psi = e^{-\bar X}$ olsun. Ortalaması $f(n) = \exp ( n \lambda (e^{-1/n} - 1) )$'dir ve jackknife'ın ortalaması $n f(n) - (n - 1) f(n - 1)$'dir. $n = 10$ ve $\lambda = 3.6$ için yanlılık $0.00520$'den $-0.00031$'e değişir. @eq:smod-counts içindeki sayımlar için jackknife $0.0242$ verir.
:::

::: check chk:unbi-computing
1. $\ln p_\theta(x)$, $\theta$'ya göre derecesi $2$ olan bir polinom olsun. Merkezî farkın skoru kesin olarak verdiğini gösterin. Bu, tablodaki hangi model için doğrudur?
2. $\ln p_\theta$ için yazılmış bir program, gama dağılımının $\frac{1}{b^a}$ çarpanını unutuyor. $a = 2$ ve $b = 1$ için @alg:unbi-information skorun ortalaması olarak ne bildirir?
3. Jackknife'ı iki değer $1$ ve $3$ için $\bar X^2$'ye uygulayın. Hangi U-istatistiğini elde edersiniz?
:::
