---
title: Pólya torbası
source: content/P3-probability-theory/11-martingale-convergence/01-mconv-polya.md
source_hash: "b483c1ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir torbada $r$ kırmızı ve $b$ mavi top olsun; $r, b \ge 1$ tam sayılardır. Her adımda eşit olasılıkla bir top çekeriz ve onu, kendi renginden bir top daha ekleyerek geri koyarız. $n$ çekilişten sonra torbada $n + r + b$ top vardır, bunların $R_n$ tanesi kırmızıdır ve $M_n = R_n / (n + r + b)$ olur. Buna **Pólya torbası** (Pólya's urn) denir. @ex:mart-polya içindeki gibi, geçmiş verildiğinde sonraki çekiliş $M_n$ olasılıkla kırmızıdır, dolayısıyla
$$ \mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = \frac{R_n + M_n}{n + r + b + 1} = M_n , $$
ve $(M_n)$, değerleri $[0, 1]$ aralığında olan bir martingaldir.

## Çekilişlerin dağılımı

$k$ tanesi kırmızı olan $n$ çekilişlik bir dizi alalım. $i$-inci kırmızı çekiliş, torbada $r + i - 1$ kırmızı top varken gelir; $j$-inci mavi çekiliş de torbada $b + j - 1$ mavi top varken gelir. Çekilişlerin sırası ne olursa olsun, top sayıları $r + b, \ldots, r + b + n - 1$ değerlerinden geçer. Bu yüzden dizinin olasılığı
$$ \frac{r (r + 1) \cdots (r + k - 1) \cdot b (b + 1) \cdots (b + n - k - 1)}{(r + b)(r + b + 1) \cdots (r + b + n - 1)} = \frac{B(r + k, \, b + n - k)}{B(r, b)} , $$
olur; burada $B(x, y) = \Gamma(x) \Gamma(y) / \Gamma(x + y)$ beta fonksiyonudur. Bu olasılık yalnızca $k$'ye bağlıdır, yani çekilişler değiştirilebilirdir ve
$$ \mathbb{P}(R_n = r + k) = \binom{n}{k} \frac{B(r + k, \, b + n - k)}{B(r, b)} , \qquad k = 0, \ldots, n . $$ {#eq:mconv-beta-binomial}
Bu, beta-binom dağılımıdır. $B(x, y) = \int_0^1 \theta^{x - 1} (1 - \theta)^{y - 1} \, d\theta$ olduğundan, $k$ kırmızı çekilişli her dizinin olasılığı
$$ \int_0^1 \theta^k (1 - \theta)^{n - k} \, \beta_{r,b}(\theta) \, d\theta , \qquad \beta_{r,b}(\theta) = \frac{\theta^{r-1} (1 - \theta)^{b-1}}{B(r, b)} . $$ {#eq:mconv-mixture}
Yani çekilişler, yanlılığı $\Theta$ önce $\beta_{r,b}$ beta yoğunluğundan seçilen bir madenî paranın atışlarının dağılımına sahiptir. $r = b = 1$ için bu, @prop:cexp-random-bias içindeki düzgün yanlılıklı madenî paradır ve $\mathbb{P}(R_n = k + 1) = \frac{1}{n + 1}$ olur.

::: algorithm alg:mconv-polya (Pólya torbası ve kesin dağılımı)
```go file=examples/P3/mconv/mconv.go region=polya
// PolyaPath runs Pólya's urn from r red and b blue balls for n draws. Each
// draw picks a ball uniformly and returns it with one more ball of its
// colour. The result holds the fractions of red balls M_0, ..., M_n.
func PolyaPath(rng *rand.Rand, r, b, n int) []float64 {
    m := make([]float64, n+1)
    red, total := r, r+b
    m[0] = float64(red) / float64(total)
    for k := 1; k <= n; k++ {
        if rng.IntN(total) < red {
            red++
        }
        total++
        m[k] = float64(red) / float64(total)
    }
    return m
}

// BetaBinomial returns the probability that k of the first n draws of the urn
// from r red and b blue balls are red:
// C(n, k) B(r + k, b + n - k) / B(r, b), with B the beta function.
func BetaBinomial(r, b, n, k int) float64 {
    if k < 0 || k > n {
        return 0
    }
    return math.Exp(lchoose(n, k) + lbeta(r+k, b+n-k) - lbeta(r, b))
}

```
:::

Go testi, @eq:mconv-beta-binomial ifadesinin toplamının $1$ olduğunu ve $r = b = 1$ için düzgün olduğunu kontrol eder. `PolyaLimits` fonksiyonu, $1000$ çekiliş için $10^5$ torba çalıştırır. $2$ tohumu ve $r = b = 1$ ile $M_{1000}$ dağılımı ile düzgün dağılım arasındaki Kolmogorov uzaklığı $0.00292$'dir. $3$ tohumu, $r = 1$ ve $b = 2$ ile, $2(1 - x)$ yoğunluklu dağılıma uzaklık $0.00261$'dir. @fig:mconv-polya-limit, $r = 1$, $b = 2$ için dağılımı daha küçük bir çalıştırmada ve $r = 2$, $b = 3$ için dağılımı gösterir.

::: figure fig:mconv-polya-limit {fig=p3-mconv-polya-limit width=1.0 panels=2}
numpy tohumu $2$ ile $10\,000$ torbada kırmızı topların oranı $M_{1000}$, $\beta_{r,b}$ beta yoğunluğuyla birlikte bir histogram olarak. (a) $r = 1$ ve $b = 2$ ile başlayıp $2(1 - x)$ ile karşılaştırma; Kolmogorov uzaklığı $0.0067$'dir. (b) $r = 2$ ve $b = 3$ ile başlayıp $12 x (1 - x)^2$ ile karşılaştırma; uzaklık $0.0080$'dir.
:::

## Soru

@eq:mconv-beta-binomial eşitliğinden, $M_n$ dağılımı $\beta_{r,b}$ beta dağılımına yakınsar (@prop:mconv-polya). Bu, tek bir çalıştırma hakkında bir şey söylemez. Bağımsız düzgün değişkenler $U_1, U_2, \ldots$ dağılımda yakınsar, ama hiçbir yol yakınsamaz. @eq:mconv-mixture içindeki madenî para daha fazlasını düşündürür. $\Theta = \theta$ verildiğinde güçlü yasa $R_n / n \to \theta$ verir, bu yüzden her çalıştırmada $M_n \to \Theta$ bekleriz. @sec:mconv-doob kısmı, madenî para olmadan, yakınsamayı martingal özelliğinden ispatlar ve @prop:mconv-polya limitin dağılımını bulur.

::: check chk:mconv-polya
1. Torbada $2$ kırmızı ve $1$ mavi top var. İlk üç çekilişin sırasıyla kırmızı, mavi, kırmızı olma olasılığını bulun ve bir dizi için verilen formülle kontrol edin.
2. $r = b = 1$ için $\mathbb{P}(M_2 = \frac12)$ değerini bulun.
3. Torbanın çekilişleri neden bağımsız değildir?
:::
