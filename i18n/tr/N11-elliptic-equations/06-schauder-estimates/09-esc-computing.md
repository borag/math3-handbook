---
title: "Ölçmek ve yürümek"
source: content/N11-elliptic-equations/06-schauder-estimates/09-esc-computing.md
source_hash: "97a3e570"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İntegrallerden bir üs

@thm:esc-campanato aynı zamanda bir ölçme yöntemidir. $J(g, B_r) / |B_r|$'nin kökü, $g$'nin ortalamasına olan uzaklığının karesinin ortalamasının köküdür. Bu, $r^\gamma$ gibi davranıyorsa $r$'yi yarıya indirmek onu $2^\gamma$'ya böler ve bir logaritma $\gamma$'yı gösterir.

::: algorithm alg:esc-oscillation (Bir fonksiyonun bir noktadaki üssü)
Girdi: $0$'ın çevresindeki bir disk üzerinde bir $g$ fonksiyonu ve bir $k$ tam sayısı. Çıktı: $r = 2^{-k}$ ölçeğinin gösterdiği üs. $r$ ve $r/2$ yarıçapları için salınımı kutupsal koordinatlarda orta nokta kuralıyla hesaplayın. Oranlarının $2$ tabanında logaritmasını döndürün.
:::

```go file=examples/N11/schauder/schauder.go region=oscillation
// Oscillation returns the root of J(g, B_r)/|B_r| for the disc B_r around 0:
// the root of the mean square distance of g to its mean. It uses the midpoint
// rule with m rings and 4m angles.
func Oscillation(g func(x, y float64) float64, r float64, m int) float64 {
    var area, sum, square float64
    for i := 0; i < m; i++ {
        s := (float64(i) + 0.5) * r / float64(m)
        for k := 0; k < 4*m; k++ {
            t := (float64(k) + 0.5) * math.Pi / float64(2*m)
            v := g(s*math.Cos(t), s*math.Sin(t))
            area += s
            sum += s * v
            square += s * v * v
        }
    }
    mean := sum / area
    return math.Sqrt(math.Max(square/area-mean*mean, 0))
}

// Exponent returns the slope of log Oscillation against log r between the
// radii 2^-k and 2^-(k+1): the Hölder exponent that this scale shows.
func Exponent(g func(x, y float64) float64, k int) float64 {
    r := math.Pow(2, -float64(k))
    return math.Log2(Oscillation(g, r, 60) / Oscillation(g, r/2, 60))
}
```

::: example ex:esc-exponents (İki aile, iki cevap)
@eq:esc-gamma-family fonksiyonları için program $\partial_{12} u$'yu fark bölümleriyle, sonra da üssünü hesaplar. $\gamma = 0.1, 0.2, \dots, 0.9$ için, $0.0001$'in altında bir hatayla $\gamma$'yı döndürür. İkinci türevler sağ taraf kadar pürüzsüzdür, daha az değil (@fig:esc-exponent).

$u = xy \sqrt{-\log r}$ için sayılar farklıdır. Tablo, $r = 2^{-k}$ olan $B_r$ üzerindeki salınımları ve üsleri verir.

| $k$ | $\Delta u$'nun sal. | üs | $\partial_{12} u$'nun sal. | üs |
| --- | --- | --- | --- | --- |
| $3$ | $0.4696$ | $0.1952$ | $0.1735$ | $0.1906$ |
| $6$ | $0.3382$ | $0.1068$ | $0.1258$ | $0.1052$ |
| $12$ | $0.2419$ | $0.0564$ | $0.0904$ | $0.0559$ |
| $24$ | $0.1721$ | $0.0291$ | $0.0644$ | $0.0289$ |
| $48$ | $0.1221$ | $0.0148$ | $0.0458$ | $0.0147$ |

İki üs de $0$'a, yaklaşık $0.7/k$ gibi, gider. Demek ki $\Delta u$ hiçbir Hölder uzayında değildir ve @thm:esc-interior bir şey söylemez. Son sütunun ikinci bir iletisi vardır. $\partial_{12} u$'nun salınımı, $\partial_{12} u$'nun kendisi sınırlı olmadığı hâlde, $0$'a gider: $B_r$ üzerindeki ortalaması büyür ve $J$ integrali ortalamayı görmez.
:::

::: figure fig:esc-exponent {fig=n11-esc-exponent width=0.9}
Programın $\partial_{12} u$ için ölçtüğü üsler. (a) @eq:esc-gamma-family ailesi için, $r = 2^{-6}$ ölçeğinde, $\gamma$'ya karşı. (b) $u = xy \sqrt{-\log r}$ için $r = 2^{-k}$ ölçeklerinde.
:::

Tek bir ölçek hiçbir şey ispatlamaz. $2^{-3}$ ölçeğinde ikinci fonksiyon, üssü $0.19$ olan bir fonksiyon gibi görünür. Ölçülen bir üs, ancak birçok ölçek boyunca aynı kalırsa bir değer taşır.

## Bir ızgarada yürüyüş

Süreklilik yöntemi bilgisayarda olduğu gibi çalıştırılabilir. Sınır değerleri sıfır olmak üzere $(0, 1)$ aralığını, $L_0 u = -u''$'yü ve şunları alırız:
$$ L_1 u = -\big( 1 + 2 \, |x - \tfrac12|^{1/2} \big) u'' + 3x \, u' + 5u , \qquad f = \sqrt x . $$ {#eq:esc-walk}
$u''$'nün katsayısı $\frac12$ üssüyle Hölder süreklidir ve $\frac12$'de türevi yoktur. $n$ iç noktası olan bir ızgarada merkezi farklar $L_0$ ve $L_1$'i matrislere dönüştürür. $L_0$'ın tersi bilinir: Green fonksiyonunun değerlerinden oluşur.

::: algorithm alg:esc-continuation (Süreklilik yöntemi)
Girdi: $L_0$, $L_1$ ve $L_0^{-1}$. Çıktı: $L_1^{-1}$. $t = 0$ ile başlayın. $t < 1$ olduğu sürece $E = (L_0 - L_1) L_t^{-1}$ olsun ve $d \, \lVert E \rVert \le \frac12$ olan olabildiğince büyük bir $d \le 1 - t$ seçin. @eq:esc-walk-series ile $L_{t+d}^{-1}$'i hesaplayın ve yeni $t$ olarak $t + d$'yi alın.
:::

Bir adımdan sonraki ters, eskisi cinsinden bir seridir:
$$ L_{t+d}^{-1} = L_t^{-1} \sum_{i \ge 0} (dE)^i . $$ {#eq:esc-walk-series}
Program $i = 50$'ye kadar olan terimleri toplar, dolayısıyla bağıl hata en çok $2^{-50}$'dir.

```go file=examples/N11/schauder/schauder.go region=continuation
// Continue returns the inverse of l1 and the number of steps, from the inverse
// inv of l0. A step of the length d goes from t to t + d, with d so small that
// the operator d (l0 - l1) L_t^-1 has the norm 1/2 at most. It stops with the
// inverse at t < 1 if the steps are used up.
func Continue(l0, l1, inv Matrix, steps int) (Matrix, float64, int) {
    n := len(l0)
    zero := New(n, func(i, j int) float64 { return 0 })
    diff := New(n, func(i, j int) float64 { return l0[i][j] - l1[i][j] })
    t, k := 0.0, 0
    for ; t < 1 && k < steps; k++ {
        e := AddMul(zero, 1, diff, inv)
        d := math.Min(1-t, 1/(2*e.Norm()))
        next := inv
        for i := 0; i < 50; i++ { // the Neumann series up to the power 50
            next = AddMul(inv, d, next, e)
        }
        inv, t = next, t+d
    }
    return inv, t, k
}
```

::: example ex:esc-walk-arrives (Dört adım)
@eq:esc-walk için yürüyüş, $n = 15$, $31$ ve $47$ noktanın üçüyle de, $4$ adımdan sonra varır. Çözümün Gauss yok etmesinin sonucundan farkı $10^{-15}$'ten azdır ve $u(\frac12)$ sırasıyla $0.041$, $0.040$ ve $0.040$'tır. @ex:esc-walk-stops örneğindeki aile için yürüyüş $1$ adımdan sonra $t = 0.2000$'de, $5$ adımdan sonra $0.4544$'te, $10$ adımdan sonra $0.4899$'da ve $20$ adımdan sonra $0.4931$'dedir. $\frac{\pi^2}{20} \approx 0.4935$'i hiçbir zaman geçmez ve $n = 31$ ile tersin normu $1$ adımdan sonraki $0.2$'den $20$ adımdan sonra $3000$'e çıkmıştır.
:::

$E$'deki çarpanların sırası önemlidir. @thm:esc-continuity teoreminin ispatı, $X$ üzerinde etki eden $L_t^{-1} (L_0 - L_1)$ operatörünü kullanır. Program onu $u$'nun maksimum normunda ölçerse $n = 15$, $31$ ve $63$ için $13$, $19$ ve $28$ adım gerekir. Sayı ızgarayla büyür, çünkü $L_0 - L_1$, $u''$'yü içerir ve $|u|$'nun maksimumu $u''$'yü sınırlamaz. Bu, $X$ üzerinde yanlış normdur. $(L_0 - L_1) L_t^{-1}$ operatörü $Y$ üzerinde etki eder: bir sağ tarafı, çözümünün ikinci türevlerine götürür. $1$ boyutunda maksimum normunda sınırlıdır, çünkü $u''$'yü denklemin kendisi verir. $2$ boyutunda bu, @prop:esc-counterexample gereğince bozulur. Izgaraya bağlı olmayan bir sınır orada Hölder normlarını gerektirir ve Schauder kestiriminin içeriği budur.

::: check chk:esc-computing
1. `Exponent` doğrusal bir fonksiyon için ne döndürür, $g = |x|^{1/2} + 5$ için ne döndürür?
2. Bir program, $g$'nin sıçradığı bir noktada $0$ üssünü döndürüyor. Neden?
3. @eq:esc-walk-series eşitliğini $L_{t+d} = (I - dE) L_t$'den gösterin.
4. Bütün $t$'ler için $\lVert (L_0 - L_1) L_t^{-1} \rVert \le M$ olsun. Yürüyüş en çok kaç adım gerektirir?
:::
