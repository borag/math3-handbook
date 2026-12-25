---
title: "Kolmogorov'dan Brown hareketi"
source: content/P4-stochastic-processes/10-brownian-construction/04-bmc-existence.md
source_hash: "7e1f9c67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, dağılımları doğru olan bir süreç verir, son kısım da onun yollarını onarır. Eksik olan yalnızca bir momenttir. $Z \sim N(0, 1)$ olsun. Kısmi integrasyon $\mathbb{E}[Z^{2m}] = (2m - 1) \, \mathbb{E}[Z^{2m - 2}]$ verir, dolayısıyla
$$ \mathbb{E}[Z^{2m}] = (2m - 1)!! = 1 \cdot 3 \cdot 5 \cdots (2m - 1) . $$ {#eq:bmc-double-factorial}
$X_t - X_s \sim N(0, \lvert t - s \rvert)$ ise artımın dağılımı $\lvert t - s \rvert^{1/2} Z$'ninkidir ve
$$ \mathbb{E} \lvert X_t - X_s \rvert^{2m} = (2m - 1)!! \, \lvert t - s \rvert^m . $$ {#eq:bmc-increment-moments}

::: theorem thm:bmc-existence (Brown hareketinin varlığı) {lean="none: a continuous Brownian motion needs the Kolmogorov-Chentsov theorem, and Mathlib has IsBrownianReal but no construction"}
Üzerinde, $B_0 = 0$ olan ve her yolu sürekli olan bir $(B_t)_{t \ge 0}$ Brown hareketi bulunan bir olasılık uzayı vardır.
:::

::: proof
$\min(s, t)$ fonksiyonu $[0, \infty)$ üzerinde pozitif yarı tanımlıdır (@eq:brown-min-psd). Dolayısıyla @cor:kext-existence gereğince ortalaması $0$ ve kovaryansı $\min(s, t)$ olan bir $X$ Gauss süreci vardır. Artımları $\operatorname{Var}(X_t - X_s) = t + s - 2 \min(s, t) = \lvert t - s \rvert$ eşitliğini sağlar. $m = 2$ ile @eq:bmc-increment-moments gereğince
$$ \mathbb{E} \lvert X_t - X_s \rvert^4 = 3 \lvert t - s \rvert^2 . $$ {#eq:bmc-fourth}
Bu, $\alpha = 4$, $\beta = 1$ ve $C_T = 3$ ile @eq:bmc-moment koşuludur. Dolayısıyla @thm:bmc-kolmogorov-chentsov, her yolu sürekli olan bir $\tilde X$ modifikasyonu verir. Bunun sonlu boyutlu dağılımları $X$'inkilerle aynıdır, dolayısıyla bir Brown hareketidir. Özel olarak hemen hemen kesin olarak $\tilde X_0 = 0$'dır. $B_t = \tilde X_t - \tilde X_0$ koyun. Bu süreç $\tilde X$'ten ayırt edilemez, $0$'da başlar ve bütün yolları süreklidir.
:::

İkinci moment yetmez: Poisson sürecindeki gibi, $\mathbb{E} \lvert X_t - X_s \rvert^2 = \lvert t - s \rvert$'nin üssü $1$'dir. $1$ hızında iki sürecin artımlarının varyansı aynıdır. Onları dördüncü moment ayırt eder, çünkü $1$ büyüklüğündeki seyrek bir sıçrama bütün momentlerini $\lvert t - s \rvert$ mertebesinde tutar.

$\alpha = 4$ ve $\beta = 1$ ile yolların Hölder mertebeleri $\frac14$'ün altındakilerdir. Daha yüksek momentler daha iyisini yapar.

::: corollary cor:bmc-holder (1/2'nin altındaki Hölder mertebeleri) {lean="none: the proof rests on the Kolmogorov-Chentsov theorem, which is not in Lean yet"}
$B$ bir Brown hareketi olsun. Hemen hemen kesin olarak, her $\gamma \in (0, \frac12)$ ve her $T > 0$ için $B$'nin yolu $[0, T]$ üzerinde $\gamma$ mertebesinden Hölder süreklidir.
:::

::: proof
$m \ge 2$ olsun. @eq:bmc-increment-moments gereğince @eq:bmc-moment, $\alpha = 2m$ ve $\beta = m - 1$ ile geçerlidir. Dolayısıyla $B$'nin, yolları her $[0, T]$ üzerinde $\frac{m - 1}{2m} = \frac12 - \frac1{2m}$'nin altındaki her mertebeden Hölder sürekli olan bir $\tilde B^{(m)}$ modifikasyonu vardır. $B$'nin hemen hemen her yolu süreklidir. Dolayısıyla @prop:bmc-indistinguishable gereğince $B$, $\tilde B^{(m)}$'den ayırt edilemez ve üzerinde iki yolun eşit olduğu, olasılığı $1$ olan bir $\Omega_m$ olayı vardır. $\frac12 - \frac{1}{2m} \to \frac12$ olduğundan, $\bigcap_{m \ge 2} \Omega_m$ üzerinde $B$'nin yolu $[0, T]$ üzerinde $\frac12$'nin altındaki her mertebeden Hölder süreklidir.
:::

Bir program ince bir ızgaranın bütün $s, t$ ikililerini kontrol edemez, ama bütün dyadik ızgaraların adımlarını kontrol edebilir. @eq:bmc-chain gereğince
$$ K_n(\gamma) = \max_{j \le n} 2^{j \gamma} M_j $$ {#eq:bmc-dyadic-quotient}
sayısı, yolun $D_n$ üzerindeki Hölder oranını, yalnızca $\gamma$'ya bağlı bir çarpan farkıyla denetler. $K_n(\gamma)$'nın kendisi de Hölder oranlarının bir maksimumudur. @fig:bmc-holder içindeki resim bunu tek bir yol için gösterir.

::: figure fig:bmc-holder {fig=p4-bmc-holder width=1.0}
$2^{20}$ adımlı, simüle edilmiş tek bir yolun $K_n(\gamma)$ dyadik Hölder oranı, numpy tohumu $2$ ile, $\gamma = 0.4$, $0.5$ ve $0.6$ mertebeleri için. $\gamma = 0.4$ için $n = 3$'ten itibaren $2.38$ değerini korur. $n = 4$'ten $n = 20$'ye, $\gamma = 0.5$ için $2.93$'ten $5.59$'a, $\gamma = 0.6$ için $3.61$'den $22.38$'e büyür.
:::

## İki inşa

Bu, Lévy'ninkinden sonra Brown hareketinin ikinci inşasıdır. Lévy'ninki, katsayıları bağımsız normal olan açıkça verilmiş fonksiyonların bir toplamıdır ve bir program onu izleyebilir: her düzey, bir öncekinin orta noktalarını doldurur.

::: algorithm alg:bmc-levy (Lévy'nin orta noktaları) {lean="none: this library has only the covariances of one step, not the joint law"}
Uzunluğu $h$ olan bir aralığın iki ucundaki değerler verildiğinde orta noktadaki değer, onların ortalaması artı bağımsız bir $N(0, h/4)$ değişkenidir. $n$ düzeyden sonra yol $k 2^{-n}$ anlarında, kesin ortak dağılımıyla bilinir.

```go file=examples/P4/brownian/brownian.go region=levy
// LevyPath returns a Brownian path at the times k/2^n. Level j fills the
// midpoints of the intervals of length h = 2^(1-j): the mean of the two ends
// plus a normal variable with the variance h/4.
func LevyPath(rng *rand.Rand, n int) []float64 {
    size := 1 << n
    b := make([]float64, size+1)
    b[size] = rng.NormFloat64()
    for gap := size; gap > 1; gap /= 2 {
        sd := math.Sqrt(float64(gap)/float64(size)) / 2
        for k := 0; k < size; k += gap {
            b[k+gap/2] = (b[k]+b[k+gap])/2 + sd*rng.NormFloat64()
        }
    }
    return b
}
```
:::

Bu kısmın inşası böyle bir tarif vermez. Buna karşılık yalnızca dağılımları ve bir moment sınırını gerektirir, dolayısıyla Kısım 10.8'in her süreci için işler. İki sürecin sürekli fonksiyonlar uzayı üzerindeki dağılımı aynıdır, çünkü orada bir dağılımı sonlu boyutlu dağılımları belirler. Bu dağılım Wiener ölçüsüdür (@def:brown-wiener-measure).

::: check chk:bmc-existence
1. $\mathbb{E} \lvert B_t - B_s \rvert^6$'yı ve onun verdiği Hölder mertebelerini bulun.
2. Kolmogorov-Chentsov teoreminden $0.45$ mertebesini elde etmek için hangi moment gerekir?
3. @cor:bmc-holder ispatı neden hemen $m = \infty$ alamaz?
:::
