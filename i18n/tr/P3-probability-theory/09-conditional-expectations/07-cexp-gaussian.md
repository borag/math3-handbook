---
title: Gauss koşullaması ve Kalman filtresi
source: content/P3-probability-theory/09-conditional-expectations/07-cexp-gaussian.md
source_hash: "a8941c57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss vektörlerinde her koşullu beklenen değer afin bir fonksiyondur ve her koşullu dağılım Gauss dağılımıdır. Bu yüzden birkaç ortalama ve varyans bütün bilgiyi taşır. Bir örneklemle başlayalım.

## Kutulara ayrılmış bir örneklem

Go fonksiyonu `BinnedRegression`, $\rho = 0.8$ korelasyonlu standart normal değişkenlerden $100\,000$ tane $(X, Y)$ çifti çeker ve tohum olarak $2$ kullanır. Çiftleri $Y$'ye göre $[-2.5, -2), [-2, -1.5), \ldots, [2, 2.5)$ kutularına ayırır ve her kutuda $X$'in ortalamasını alır. On kutudan altısı şöyledir:

| $Y$'nin kutusu | $[-2.5, -2)$ | $[-1.5, -1)$ | $[-0.5, 0)$ | $[0, 0.5)$ | $[1, 1.5)$ | $[2, 2.5)$ |
| --- | --- | --- | --- | --- | --- | --- |
| $Y$'nin ortalaması | $-2.2145$ | $-1.2248$ | $-0.2456$ | $0.2470$ | $1.2226$ | $2.2049$ |
| $X$'in ortalaması | $-1.7659$ | $-0.9813$ | $-0.1968$ | $0.1943$ | $0.9680$ | $1.7775$ |
| $0.8 \times$ $Y$'nin ortalaması | $-1.7716$ | $-0.9799$ | $-0.1965$ | $0.1976$ | $0.9781$ | $1.7639$ |

Ortalamalar $x = 0.8 y$ doğrusunu izler. P1 bu doğruyu iki değişkenli normal yoğunluk için bulmuştu (@fig:ce-bvn-regression). @fig:cexp-gaussian dar bir kutuda $X$'in yayılımının kutuya bağlı olmadığını da ekliyor.

::: figure fig:cexp-gaussian {fig=p3-cexp-gaussian width=1.0 panels=2}
$\rho = 0.8$ olan bir Gauss çifti. (a) $1000$ nokta $(Y, X)$, $Y$'nin kutularında $X$'in ortalamaları (büyük noktalar) ve $x = 0.8 y$ doğrusu. (b) $100\,000$ noktadan $0.95 \le Y < 1.05$ olanlar için $X$'in histogramı ve ortalaması $0.8$, varyansı $0.36$ olan normal yoğunluk.
:::

## Teorem

$(X, Y)$, $\mathbb{R}^{1 + m}$ içinde bir Gauss vektörü olsun (@def:lind-gaussian-vector). Burada $X$ gerçek değerli ve $Y = (Y_1, \ldots, Y_m)$'dir. Ortalamalar için $\mu_X$ ve $\mu_Y$, $Y$'nin kovaryans matrisi için $\Sigma_{YY}$ yazalım. $c_j = \operatorname{Cov}(X, Y_j)$ elemanlarına sahip vektör $c \in \mathbb{R}^m$ olsun.

::: proposition prop:cexp-gaussian (Bir Gauss vektörünü koşullama)
$\Sigma_{YY}$ tersinir olsun, $a = \Sigma_{YY}^{-1} c$ ve $v = \operatorname{Var} X - \langle a, c \rangle$ olsun. O zaman

1. $\mathbb{E}[X \mid Y] = \mu_X + \langle a, Y - \mu_Y \rangle$;
2. $N\big(\mu_X + \langle a, y - \mu_Y \rangle, v\big)$ dağılımı, $Y = y$ verildiğinde $X$'in düzenli koşullu dağılımıdır.

Ayrıca $W = X - \mathbb{E}[X \mid Y]$ hatası $Y$'den bağımsızdır ve dağılımı $N(0, v)$'dir.
:::

::: proof
$W = X - \mu_X - \langle a, Y - \mu_Y \rangle$ olsun. $(W, Y)$ vektörü $(X, Y)$'nin afin bir görüntüsüdür, bu yüzden @prop:lind-gaussian-linear gereğince Gauss vektörüdür. Ortalaması $(0, \mu_Y)$'dir ve $\operatorname{Cov}(W, Y_j) = c_j - (\Sigma_{YY} a)_j = 0$'dır. @prop:lind-uncorrelated-independent gereğince $W$, $Y$'den bağımsızdır. Varyansı $\operatorname{Var} X - 2 \langle a, c \rangle + \langle a, \Sigma_{YY} a \rangle = \operatorname{Var} X - \langle a, c \rangle = v$'dir.

1. $h(y) = \mu_X + \langle a, y - \mu_Y \rangle$ için $X = W + h(Y)$ yazın. @prop:cexp-independent gereğince $\mathbb{E}[W \mid Y] = 0$ ve $\mathbb{E}[h(Y) \mid Y] = h(Y)$'dir.

2. $A$ ve $B$ Borel kümeleri için $(W, Y)$'nin çarpım dağılımı (@prop:indep-product-law) ve Tonelli teoremi şunu verir:
$$ \mathbb{P}(X \in B, Y \in A) = \int_A \mathbb{P}\big(W + h(y) \in B\big) \, \mathbb{P}_Y(dy) . $$
$W + h(y)$'nin dağılımı $N(h(y), v)$'dir, yani bu, @eq:cexp-regular eşitliğidir.
:::

$m = 1$ ve korelasyonu $\rho$ olan standart değişkenler için $a = \rho$ ve $v = 1 - \rho^2$ bulunur. $\rho = 0.8$ için bu, tablodaki doğru ve @fig:cexp-gaussian içindeki $0.36$ varyansıdır. Koşullu varyans $v$, $y$'ye bağlı değildir ve $c = 0$ olmadıkça $\operatorname{Var} X$'ten küçüktür. Gauss bir ölçüm her zaman yardımcı olur ve ne gösterirse göstersin aynı miktarda yardımcı olur.

1\. madde daha fazlasını gösterir. $\mathbb{E}[X \mid Y]$, $Y$'ye göre afin olduğu için @thm:cexp-l2-projection izdüşümünün tüm $L^2(\sigma(Y))$ üzerindeki hâli ile $1, Y_1, \ldots, Y_m$ tarafından gerilen $m + 1$ boyutlu uzay üzerindeki hâli aynıdır. Gauss vektörlerinde en iyi tahmin, en iyi afin tahmindir ve onu doğrusal cebir hesaplar.

## Kalman filtresi

Gizli bir nicelik rastgele hareket eder ve her adımda onu gürültüyle ölçeriz:
$$ X_k = X_{k-1} + W_k , \qquad Y_k = X_k + V_k , \qquad k = 1, 2, \ldots $$
Burada $X_0 \sim N(m_0, p_0)$, $W_k \sim N(0, q)$ ve $V_k \sim N(0, r)$ ve $q, r > 0$'dır, hepsi bağımsızdır. $\mathcal{Y}_k = \sigma(Y_1, \ldots, Y_k)$ olsun ve $\mathcal{Y}_0 = \{\emptyset, \Omega\}$ alalım. $X_j$ ve $Y_j$'lerin her sonlu ailesi bağımsız normal değişkenlerin afin bir görüntüsüdür, dolayısıyla bir Gauss vektörüdür. Amaç, $\mathcal{Y}_k$ verildiğinde $X_k$'nin koşullu dağılımıdır. @prop:cexp-gaussian gereğince bu dağılım $N(m_k, p_k)$'dir; burada $m_k = \mathbb{E}[X_k \mid \mathcal{Y}_k]$ ve $p_k$ bir sayıdır.

::: proposition prop:cexp-kalman (Kalman özyinelemesi)
$p_k^- = p_{k-1} + q$ ve $g_k = p_k^-/(p_k^- + r)$ olsun. O zaman
$$ m_k = m_{k-1} + g_k (Y_k - m_{k-1}) , \qquad p_k = (1 - g_k) \, p_k^- . $$ {#eq:cexp-kalman}
:::

::: proof
$X_{k-1} - m_{k-1}$ değerinin ortalamasının $0$, varyansının $p_{k-1}$ olduğunu ve $\mathcal{Y}_{k-1}$'den bağımsız olduğunu varsayalım. Bu, $k = 1$ için doğrudur. İspatın son adımı, $X_k - m_k$ için de aynı üç özelliğin $p_k$ varyansıyla geçerli olduğunu gösterir, böylece tümevarım sürer.

$e = X_k - m_{k-1} = (X_{k-1} - m_{k-1}) + W_k$ hatasının ortalaması $0$, varyansı $p_k^-$'dir. İki terim de $Y_1, \ldots, Y_{k-1}$'den bağımsız olduğu için $e$ onlarla korelasyonsuzdur. $I = Y_k - m_{k-1} = e + V_k$ yeniliği de onlarla korelasyonsuzdur ve $\operatorname{Var} I = p_k^- + r$, $\operatorname{Cov}(e, I) = p_k^-$'dir.

$Z = m_{k-1} + g_k I$ olsun; bu $\mathcal{Y}_k$-ölçülebilirdir. O zaman $X_k - Z = e - g_k I$'nin ortalaması $0$'dır, $Y_1, \ldots, Y_{k-1}$ ile korelasyonsuzdur ve
$$ \operatorname{Cov}(e - g_k I, I) = p_k^- - g_k (p_k^- + r) = 0 . $$
$Y_k = I + m_{k-1}$ olduğundan ve $m_{k-1}$, $Y_1, \ldots, Y_{k-1}$'in afin bir fonksiyonu olduğundan, $X_k - Z$ aynı zamanda $Y_k$ ile de korelasyonsuzdur. $(X_k - Z, Y_1, \ldots, Y_k)$ vektörü Gauss olduğu için $X_k - Z$, $\mathcal{Y}_k$'den bağımsızdır (@prop:lind-uncorrelated-independent). @prop:cexp-independent gereğince $\mathbb{E}[X_k - Z \mid \mathcal{Y}_k] = 0$ olur, yani $m_k = Z$'dir. Son olarak $p_k = \operatorname{Var}(e - g_k I) = p_k^- - 2 g_k p_k^- + g_k^2 (p_k^- + r) = (1 - g_k) p_k^-$'dir.
:::

Adımın iki yarısı vardır. Öngörü, hareketin varyansı $q$'yu ekler. Güncelleme, kestirimi ölçüme doğru $g_k$ oranında, yani kazanç kadar kaydırır. Öngörü belirsiz ve ölçüm kesinse kazanç büyüktür. Bu, P1, Kısım 8.5'teki sensörün her adımda bir kez uygulanmasıdır. @alg:cexp-kalman özyinelemeyi çalıştırır.

::: algorithm alg:cexp-kalman (Bir boyutta Kalman filtresi)
```go file=examples/P3/condexp/condexp.go region=kalman
// Kalman runs the Kalman filter for the hidden walk X_k = X_{k-1} + W_k and
// the observations Y_k = X_k + V_k, with W_k ~ N(0, q), V_k ~ N(0, r) and
// X_0 ~ N(m0, p0), all independent. It returns the means m_k = E[X_k | Y_1,
// ..., Y_k] and the variances p_k of the conditional laws, for k = 1, ..., n.
func Kalman(y []float64, q, r, m0, p0 float64) (m, p []float64) {
    m = make([]float64, len(y))
    p = make([]float64, len(y))
    mean, v := m0, p0
    for k, obs := range y {
        v += q                   // predict: the law of X_k given Y_1, ..., Y_{k-1}
        g := v / (v + r)         // the gain
        mean += g * (obs - mean) // update with Y_k
        v *= 1 - g
        m[k], p[k] = mean, v
    }
    return m, p
}
```
:::

Testler özyinelemeyi doğrudan bir hesapla karşılaştırır. $q = 1$, $r = 4$, $m_0 = 0$, $p_0 = 1$ ve $Y_1 = 1.3$, $Y_2 = -0.4$ ölçümleri için @eq:cexp-kalman şunu verir: $m_1 = 0.433333$, $p_1 = \frac43$ ve $m_2 = 0.126316$, $p_2 = \frac{28}{19} = 1.473684$. Aynı sayılar, özyineleme olmadan, $(X_2, Y_1, Y_2)$ vektörü için @prop:cexp-gaussian önermesinden de çıkar.

$p_k$ varyansları ölçümlere bağlı değildir. $p \mapsto (p + q) r/(p + q + r)$ fonksiyonunun sabit noktasına, yani $p^2 + qp - qr = 0$ denkleminin pozitif köküne yakınsar. $q = 1$ ve $r = 4$ için bu $p_\infty = 1.5616$'dır ve kazanç $0.3904$'tür. @fig:cexp-kalman bir çalıştırmayı gösterir. Tohum $3$, $200$ adım ve başlangıç $X_0 = 0$, yani $m_0 = p_0 = 0$ ile ham ölçümlerin karesel ortalama hatası $1.9462$'dir ve $\sqrt{r} = 2$'ye yakındır. Filtrenin hatası $1.3186$'dır ve $\sqrt{p_\infty} = 1.2496$'ya yakındır.

::: figure fig:cexp-kalman {fig=p3-cexp-kalman width=1.0 panels=2}
$q = 1$ ve $r = 4$ için Kalman filtresi. (a) Gizli bir yürüyüş $X_k$ (ince çizgi), $Y_k$ ölçümleri (noktalar) ve $m_k \pm 2\sqrt{p_k}$ bandıyla $m_k$ kestirimi. (b) $p_0 = 0$ ve $p_0 = 10$ başlangıçlarından $p_k$ varyansının $k$'ye göre grafiği. İkisi de $p_\infty = 1.5616$ değerine (kesikli çizgi) yaklaşır.
:::

::: check chk:cexp-gaussian
1. $(X, Y)$ Gauss olsun; $\operatorname{Var} X = 4$, $\operatorname{Var} Y = 1$, $\operatorname{Cov}(X, Y) = 1$ ve ortalamalar $0$ olsun. $\mathbb{E}[X \mid Y]$ ve koşullu varyansı bulun.
2. Kalman filtresinde $r \to 0$ iken $g_k$ ve $m_k$'nin limitleri nedir?
3. Her $k \ge 1$ için $p_k \le r$ olduğunu gösterin.
:::
