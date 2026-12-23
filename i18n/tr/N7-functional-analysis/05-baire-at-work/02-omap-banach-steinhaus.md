---
title: "Banach-Steinhaus teoremi"
source: content/N7-functional-analysis/05-baire-at-work/02-omap-banach-steinhaus.md
source_hash: "a0694fb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Analizin birçok yöntemi bir $T$ operatörüne daha basit $T_n$ operatörleriyle yaklaşır: bir serinin kısmi toplamları, bir integral için kuadratür kuralları, bir integral operatörü için sonlu matrisler. Yöntem, her $x$ için $T_n x \to T x$ olduğunda işe yarar. Bu kısım, buna $T_n$'lerin normlarının karar verdiğini gösterir.

::: definition def:omap-strong-convergence (Kuvvetli yakınsama)
$X$ ve $Y$ normlu uzaylar ve $T_n, T \in B(X, Y)$ olsun. Her $x \in X$ için $T_n x \to T x$ ise $(T_n)$ dizisi $T$'ye kuvvetli yakınsar. $\lVert T_n - T \rVert \to 0$ ise $T$'ye normda yakınsar.
:::

::: lean def:omap-strong-convergence
:::

$\lVert T_n x - T x \rVert \le \lVert T_n - T \rVert \lVert x \rVert$ olduğundan normda yakınsama kuvvetli yakınsamayı verir. Karşıtı yanlıştır. $L$, $\ell^2$ üzerinde $(x_1, x_2, \ldots) \mapsto (x_2, x_3, \ldots)$ sola kaydırması olsun. O zaman her $x$ için $\lVert L^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$, dolayısıyla kuvvetli olarak $L^n \to 0$ olur. Ama $L^n e_{n+1} = e_1$, dolayısıyla her $n$ için $\lVert L^n \rVert = 1$'dir.

::: theorem thm:omap-banach-steinhaus (Banach-Steinhaus teoremi)
$X$ ve $Y$ Banach uzayları ve $T_n \in B(X, Y)$ olsun. Şu iki koşul denktir.

1. $T_n x$ dizisi her $x \in X$ için yakınsar.
2. $\sup_n \lVert T_n \rVert < \infty$'dur ve $T_n x$, $X$'in yoğun bir $D$ alt kümesindeki her $x$ için yakınsar.

Bu koşullar sağlanıyorsa $T x = \lim_n T_n x$, $\lVert T \rVert \le \liminf_n \lVert T_n \rVert$ olan bir $T \in B(X, Y)$ operatörü tanımlar ve kuvvetli olarak $T_n \to T$ olur.
:::

::: proof
1\. koşul sağlanıyorsa $(T_n x)$ dizisi her $x$ için sınırlıdır ve @thm:baire-uniform-boundedness normları sınırlar. 2\. koşul $D = X$ ile çıkar.

2\. koşul $C = \sup_n \lVert T_n \rVert$ ile sağlansın. $x \in X$ ve $\varepsilon > 0$ olsun ve $\lVert x - d \rVert < \varepsilon$ olan bir $d \in D$ seçin. O zaman şu geçerlidir:
$$ \lVert T_n x - T_m x \rVert \le \lVert T_n (x - d) \rVert + \lVert T_n d - T_m d \rVert + \lVert T_m (d - x) \rVert \le 2 C \varepsilon + \lVert T_n d - T_m d \rVert . $$
Son terim büyük $m$ ve $n$ için $\varepsilon$'dan küçüktür. Demek ki $(T_n x)$ bir Cauchy dizisidir ve $Y$ tam olduğundan yakınsar. $T$ limiti doğrusaldır ve $\lVert T x \rVert = \lim_n \lVert T_n x \rVert \le \liminf_n \lVert T_n \rVert \, \lVert x \rVert$ olur.
:::

::: lean thm:omap-banach-steinhaus
:::

$\lVert T \rVert$ için olan eşitsizlik kesin olabilir: sola kaydırmanın $L^n$ kuvvetlerinin normu $1$, limiti $0$'dır. 1'den 2'nin ispatı $X$'in tamlığını, 2'den 1'in ispatı $Y$'nin tamlığını kullanır. 2\. koşulda $D$ kümesinin yerine, doğrusal germesi yoğun olan bir küme konabilir, çünkü $T_n x$'in yakınsadığı $x$'lerin kümesi bir alt uzaydır. Bu, teoremin Banach ve Steinhaus'un 1927'de ispatladığı biçimidir ve ona **Banach-Steinhaus teoremi** (Banach-Steinhaus theorem) denir.

## Fourier kısmi toplamları

$C_{2\pi}$, $[-\pi, \pi]$ üzerinde $f(-\pi) = f(\pi)$ olan sürekli $f$ fonksiyonlarının maksimum normlu Banach uzayı ve $S_n f$, $f$'nin Fourier serisinin $n$-inci kısmi toplamı olsun. N3, $f \mapsto S_n f(0)$'ın normunun $L_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$ olduğunu gösterdi (@prop:baire-lebesgue-constants). $f$'nin bir ötelemesi $0$ noktasını başka herhangi bir noktaya taşır, dolayısıyla $C_{2\pi}$ üzerinde bir operatör olarak $\lVert S_n \rVert = L_n$ olur. Kısmi toplamlar, @cor:sw-trigonometric gereğince yoğun olan trigonometrik polinomlar üzerinde yakınsar. Ama @eq:baire-lebesgue-constants gereğince $L_n \ge \frac{4}{\pi^2} \log(n + 1)$'dir. Demek ki @thm:omap-banach-steinhaus gereğince bir $f \in C_{2\pi}$ için $S_n f$ düzgün yakınsamaz. Sıradaki algoritma $L_n$'yi hesaplar.

::: algorithm alg:omap-lebesgue (Lebesgue sabitleri)
1. girdi: $n \ge 1$ ve çift bir $m$ adım sayısı
2. $D_n(t) = \sin((n + \frac12) t) / \sin \frac{t}{2}$'nin $t_j = 2 \pi j / (2n + 1)$ sıfırları, $[0, \pi]$'yi $D_n$'nin tek bir işareti olduğu parçalara böler
3. $|D_n|$'nin her parça üzerindeki integralini $m$ adımlı Simpson kuralıyla alın
4. integrallerin toplamının $\pi$'ye bölümünü döndürün
:::

```go file=examples/N7/baire/baire.go region=lebesgue
total := 0.0
for j := 0; j <= n; j++ {
    a := 2 * math.Pi * float64(j) / float64(2*n+1)
    b := math.Min(2*math.Pi*float64(j+1)/float64(2*n+1), math.Pi)
    h := (b - a) / float64(m)
    s := math.Abs(dirichlet(n, a)) + math.Abs(dirichlet(n, b))
    for i := 1; i < m; i++ {
        c := 2.0
        if i%2 == 1 {
            c = 4
        }
        s += c * math.Abs(dirichlet(n, a+float64(i)*h))
    }
    total += s * h / 3
}
return total / math.Pi
```

Algoritma $L_{10} = 2.2234$, $L_{100} = 3.1388$ ve $L_{1000} = 4.0702$ verir. Sabitler $\frac{4}{\pi^2} \log n$ gibi büyür. Yavaş, ama sınırsız büyürler.

Kısmi toplamların ortalamaları daha iyi davranır. @eq:baire-dirichlet-kernel ve bir öteleme gereğince $S_k f(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - t) D_k(t) \, dt$ olur. $\sigma_n f = (S_0 f + \dots + S_n f)/(n + 1)$ Fejér ortalamaları, $K_n = (D_0 + \dots + D_n)/(n + 1)$ çekirdeğiyle aynı biçimdedir. $2 \sin \frac{t}{2} \sin (k + \frac12) t = \cos k t - \cos (k + 1) t$ özdeşliği toplamı teleskopik yapar ve şu elde edilir:
$$ K_n(t) = \frac{1}{n + 1} \, \frac{\sin^2 \big( (n + 1) t / 2 \big)}{\sin^2 (t/2)} \ge 0 . $$
$K_n \ge 0$ ve $\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n = 1$ olduğundan $\lVert \sigma_n \rVert = 1$ elde ederiz. $k \le n$ için $\sigma_n \cos k x = \big( 1 - \frac{k}{n + 1} \big) \cos k x$ olduğundan ve $\sin k x$ için de aynısı geçerli olduğundan, ortalamalar trigonometrik polinomlar üzerinde yakınsar. Demek ki @thm:omap-banach-steinhaus gereğince her $f \in C_{2\pi}$ için düzgün olarak $\sigma_n f \to f$ olur. Bu, Fejér teoremidir. Kısmi toplamlar, normları büyüdüğü için başarısız olur; ortalamalar, normları $1$'de kaldığı için başarılı olur. @fig:omap-kernels içindeki resim iki çekirdeği karşılaştırıyor.

::: figure fig:omap-kernels {fig=n7-omap-kernels width=0.95}
Aynı ölçekte $D_8$ Dirichlet çekirdeği (solda) ve $K_8$ Fejér çekirdeği (sağda). $D_n$'nin negatif dalgaları, $|D_n|$'nin ortalamasının $n$ ile büyümesine yol açar. $K_n$ çekirdeği pozitiftir, dolayısıyla $|K_n|$'nin ortalaması $1$'dir.
:::

## Kuadratür kuralları

Bir kuadratür kuralı, $\int_0^1 f$ yerine, $[0, 1]$ içinde $x_0 < \dots < x_m$ düğümleri ve gerçek $w_j$ ağırlıklarıyla bir $Q f = \sum_{j=0}^{m} w_j f(x_j)$ toplamı koyar. $m_n + 1$ tane $x_{n, j}$ düğümü ve $w_{n, j}$ ağırlıkları olan $Q_n$ kurallarının bir dizisi, her $f \in C[0, 1]$ için $Q_n f \to \int_0^1 f$ ise yakınsar.

::: proposition prop:omap-quadrature (Pólya teoremi)
$Q_n$ kuralları ancak ve ancak şu iki koşul sağlanıyorsa yakınsar:

1. $\sup_n \sum_j |w_{n, j}| < \infty$ ve
2. her $p$ polinomu için $Q_n p \to \int_0^1 p$.
:::

::: proof
$Q_n$ kuralı, $C[0, 1]$ üzerinde $|Q_n f| \le \sum_j |w_{n, j}| \, \lVert f \rVert_\infty$ olan bir fonksiyoneldir. $f$, $f(x_{n, j}) = \operatorname{sign} w_{n, j}$ olan ve $[0, x_{n, 0}]$ ile $[x_{n, m_n}, 1]$ üzerinde sabit olan parçalı doğrusal fonksiyon olsun. O zaman $\lVert f \rVert_\infty \le 1$ ve $Q_n f = \sum_j |w_{n, j}|$ olur. Demek ki $\lVert Q_n \rVert = \sum_j |w_{n, j}|$'dir. Polinomlar @thm:sw-weierstrass gereğince $C[0, 1]$ içinde yoğundur ve $Y = \mathbb{R}$ ve $T f = \int_0^1 f$ ile @thm:omap-banach-steinhaus sonucu verir.
:::

::: lean prop:omap-quadrature
:::

Ağırlıklar pozitif ve $Q_n 1 = 1$ ise $\sum_j |w_{n, j}| = Q_n 1 = 1$'dir ve 1. koşul sağlanır. C1, Bölüm 6'nın gösterdiği gibi, Gauss kurallarının ağırlıkları pozitiftir ve $n$ düğümlü kural, derecesi $2n$'den küçük polinomlar için kesindir. @exr:omap-polya-1933 bunun yakınsaklık için sonucunu çıkarır. $n + 1$ düğümlü kapalı Newton-Cotes kuralı eşit aralıklı $j/n$ düğümlerini kullanır ve derecesi en çok $n$ olan polinomlar için kesindir. Demek ki 2. koşulu sağlar. Ağırlıkları sıradaki algoritmadan gelir.

::: algorithm alg:omap-weights (Newton-Cotes ağırlıkları)
1. girdi: $n \ge 1$
2. her $j = 0, \dots, n$ için $\ell_j(x) = \prod_{i \ne j} (n x - i)/(j - i)$ Lagrange polinomunun çarpımını kesin kesirlerle açın
3. $\int_0^1 x^k = 1/(k + 1)$'den bulunan $w_j = \int_0^1 \ell_j$ değerlerini döndürün
:::

```go file=examples/N7/baire/baire.go region=weights
w := make([]*big.Rat, n+1)
for j := 0; j <= n; j++ {
    // the coefficients of the Lagrange polynomial, lowest degree first
    p := []*big.Rat{big.NewRat(1, 1)}
    for i := 0; i <= n; i++ {
        if i == j {
            continue
        }
        // multiply by (x - i/n) / (j/n - i/n) = (n x - i) / (j - i)
        q := make([]*big.Rat, len(p)+1)
        for k := range q {
            q[k] = new(big.Rat)
        }
        d := big.NewRat(1, int64(j-i))
        for k, c := range p {
            t := new(big.Rat).Mul(c, d)
            q[k+1].Add(q[k+1], new(big.Rat).Mul(t, big.NewRat(int64(n), 1)))
            q[k].Sub(q[k], new(big.Rat).Mul(t, big.NewRat(int64(i), 1)))
        }
        p = q
    }
    // integrate over [0, 1]: x^k gives 1/(k + 1)
    w[j] = new(big.Rat)
    for k, c := range p {
        w[j].Add(w[j], new(big.Rat).Mul(c, big.NewRat(1, int64(k+1))))
    }
}
return w
```

$n \le 12$ için negatif ağırlıklar, ancak ve ancak $n = 8$ ya da $n \ge 10$ ise vardır. @fig:omap-quadrature içindeki resmin gösterdiği gibi, $9$ düğümle ortadaki ağırlık $-\frac{454}{2835}$'tir. $\sum_j |w_j|$ toplamları $n = 8$ için $1.4512$, $n = 10$ için $3.0648$, $n = 12$ için $7.5317$, $n = 16$ için $58.46$, $n = 20$ için $544.18$ ve $n = 24$ için $5626.4$'tür. Pólya, Newton-Cotes kurallarının, giderek daha çok polinom için kesin oldukları hâlde, bazı sürekli $f$'ler için yakınsamadığını ispatladı [@polya1933]. @prop:omap-quadrature gereğince bu, yukarıdaki sayıların düşündürdüğü gibi, $\sum_j |w_{n, j}|$ toplamlarının sınırlı olmadığı anlamına gelir.

::: figure fig:omap-quadrature {fig=n7-omap-quadrature width=0.95}
$[0, 1]$ üzerinde $9$ ve $11$ düğümlü kapalı Newton-Cotes kurallarının (düz çizgi) ve aynı sayıda düğümlü Gauss kurallarının (kesikli çizgi) ağırlıkları. Newton-Cotes ağırlıkları işaret değiştirir ve mutlak değerleri büyür. Gauss ağırlıkları pozitiftir.
:::

## Zayıf sınırlı kümeler ve çift doğrusal dönüşümler

İlke, operatör dizisi olmayan ailelere de uygulanır. Bir $X$ normlu uzayındaki bir $A$ kümesi, her $f \in X^*$ için $\sup_{x \in A} |f(x)| < \infty$ ise zayıf sınırlıdır.

::: proposition prop:omap-weakly-bounded (Zayıf sınırlı kümeler sınırlıdır)
$X$ bir normlu uzay olsun. Her zayıf sınırlı $A \subseteq X$ kümesi sınırlıdır.
:::

::: lean prop:omap-weakly-bounded
:::

@exr:omap-weakly-bounded, önermeyi $X$'ten $X^{**}$ içine kanonik gömmeyle ispatlamanızı ister. Özel olarak, her $f \in X^*$ için $f(x_n)$ yakınsak olan bir $(x_n)$ dizisi sınırlıdır. Örneğin $\ell^2$'nin $e_n$ birim vektörleri için, her $f \in (\ell^2)^*$'da $f(e_n) \to 0$ olur, çünkü @thm:hilb-riesz-frechet gereğince bir $y \in \ell^2$ için $f(e_n) = \langle y, e_n \rangle = y_n$'dir. Önermenin dediği gibi sınırlıdırlar, ama $n \ne m$ için $\lVert e_n - e_m \rVert = \sqrt2$ olduğundan hiçbir alt dizi normda yakınsamaz.

::: proposition prop:omap-bilinear (Ayrı ayrı sürekli çift doğrusal dönüşümler)
$X$ bir Banach uzayı, $Y$ ve $Z$ normlu uzaylar ve $b \colon X \times Y \to Z$ çift doğrusal olsun. Her $y$ için $x \mapsto b(x, y)$ sınırlı ve her $x$ için $y \mapsto b(x, y)$ sınırlı olsun. O zaman $\lVert b(x, y) \rVert \le C \lVert x \rVert \lVert y \rVert$ olan bir $C$ sabiti vardır ve $b$ süreklidir.
:::

::: proof
$\lVert y \rVert \le 1$ için $T_y x = b(x, y)$ olsun. Sabit bir $x$ için, bütün bu $y$'lerde $\lVert T_y x \rVert \le \lVert b(x, \cdot) \rVert$ olur. @thm:baire-uniform-boundedness gereğince $C = \sup_{\lVert y \rVert \le 1} \lVert T_y \rVert$ sonludur. Demek ki $\lVert y \rVert \le 1$ için $\lVert b(x, y) \rVert \le C \lVert x \rVert$ olur ve sınır ölçekleme ile çıkar. O zaman $(x, y) \to (x_0, y_0)$ iken $b(x, y) - b(x_0, y_0) = b(x - x_0, y) + b(x_0, y - y_0)$, $0$'a yakınsar.
:::

::: lean prop:omap-bilinear
:::

::: check chk:omap-banach-steinhaus
1. $\ell^2$ üzerinde $T_n x = x_n e_1$ olsun. $T_n$ kuvvetli yakınsar mı? Normda yakınsar mı?
2. Bir kural dizisi için $Q_n 1 = 1$ ve $\sum_j |w_{n, j}| \le 3$'tür ve $Q_n$, derecesi en çok $n$ olan polinomlar için kesindir. Bu dizi her sürekli $f$ için yakınsar mı?
3. $\ell^2$'nin $\{ n e_n : n \ge 1 \}$ kümesi zayıf sınırlı mıdır?
:::
