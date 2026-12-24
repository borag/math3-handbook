---
title: Genişleticiler
source: content/G17-geometric-group-theory/08-property-t/07-kazh-expanders.md
source_hash: "678f2d22"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İyi bir ağda, düğümlerin en çok yarısından oluşan her kümenin öbür düğümlere giden birçok kablosu vardır; oysa her düğümün yalnızca birkaç kablosu vardır. 1973'te Margulis bu türden ilk açık ağları buldu ve aracı (T) özelliğiydi [@margulis1973; @hoory2006].

::: definition def:kazh-expander (Genişletici ailesi)
Aşağıdaki özellikleri taşıyan sonlu bağlantılı çizgelerin bir $\Gamma_1, \Gamma_2, \dots$ dizisine **genişletici ailesi** (expander family) denir. Bütün çizgelerin bütün köşelerinin ayrıt sayısı aynı $d$ sayısıdır, köşelerin sayısı sonsuza gider ve öyle bir $c > 0$ vardır ki bütün $i$ için $\lambda_1(\Gamma_i) \geq c$ olur. Burada $\lambda_1$, $1 - A$'nın en küçük pozitif özdeğeridir ve $A$, $d$ komşu üzerinden ortalama alır.
:::

İlmeklere ve çoklu ayrıtlara izin verilir ve her biri sayılır. $\lambda_1$ sayısı çizgenin *boşluğudur*. $n$ köşeli döngünün boşluğu $1 - \cos\frac{2\pi}{n}$'dir ve bu $0$'a gider, bu yüzden döngüler bir genişletici ailesi değildir. Köşelerin bir $F$ kümesi için $\partial F$, $F$ ile tümleyeni arasındaki ayrıtların kümesi olsun.

::: proposition prop:kazh-boundary (Boşluk büyük sınırlar verir)
$\Gamma$, her köşesinde $d$ ayrıt bulunan sonlu bağlantılı bir çizge olsun ve $F$, köşelerinin en çok yarısından oluşan bir küme olsun. O zaman $|\partial F| \geq \frac{d}{2}\lambda_1|F|$ olur.
:::

::: proof
$V$ köşelerin kümesi ve $f = 1_F - \frac{|F|}{|V|}$ olsun. Bu fonksiyonun toplamı $0$'dır, bu yüzden $\langle (1 - A)f, f \rangle \geq \lambda_1\|f\|^2$ olur. @eq:kazh-link-energy eşitliğinde olduğu gibi sol taraf, ayrıtlar üzerinden $\frac1d \sum |f(x) - f(y)|^2$ toplamıdır ve bu $\frac1d|\partial F|$'ye eşittir. Ayrıca $\|f\|^2 = |F|\big( 1 - \frac{|F|}{|V|} \big) \geq \frac12|F|$ olur.
:::

Şimdi $G$, sonlu $S$ üreteç kümesi olan bir grup olsun ve $N$ sonlu indeksli bir normal alt grup olsun. $\Gamma(G/N)$, köşe kümesi $G/N$ olan ve her $s \in S$'nin her $x$ için $x$'ten $xs$'ye bir ayrıt verdiği çizge olsun. Böylece, bazı üreteçler $G/N$ içinde eşit hâle gelse de her köşenin $2|S|$ ayrıtı vardır.

::: theorem thm:kazh-margulis (Margulis)
$(S, \varepsilon)$, $G$'nin bir Kazhdan çifti olsun. Sonlu indeksli her $N \neq G$ normal alt grubu için şu geçerlidir:
$$ \lambda_1(\Gamma(G/N)) \geq \frac{\varepsilon^2}{2|S|} . $$ {#eq:kazh-margulis}
Dolayısıyla $G$'nin sonlu indeksli $N_1, N_2, \dots$ normal alt grupları varsa ve indeks sonsuza gidiyorsa, $\Gamma(G/N_i)$ çizgeleri bir genişletici ailesi oluşturur.
:::

::: proof
@thm:kazh-generated gereğince $S$ kümesi $G$'yi üretir, bu yüzden çizge bağlantılıdır. $G$, toplamı $0$ olan $f \colon G/N \to \mathbb{C}$ fonksiyonları üzerinde $(\rho(g)f)(x) = f(xg)$ ile etki etsin. Sabit kalan bir fonksiyon sabittir, bu yüzden $0$'dır. Dolayısıyla her $f$ için bir $s_0 \in S$, $\|\rho(s_0)f - f\| \geq \varepsilon\|f\|$ eşitsizliğini sağlar. $A$ operatörü, $s \in S$ olmak üzere $2|S|$ tane $\rho(s)$ ve $\rho(s^{-1})$ operatörünün ortalamasıdır. @eq:grow-energy eşitliğinde olduğu gibi şu elde edilir:
$$ \langle (1 - A)f, f \rangle = \frac{1}{4|S|} \sum_{s \in S} \big( \|\rho(s)f - f\|^2 + \|\rho(s^{-1})f - f\|^2 \big) \geq \frac{2\varepsilon^2}{4|S|}\|f\|^2 , $$
çünkü $s_0$ ve $s_0^{-1}$, $f$'yi aynı uzunluk kadar hareket ettirir.
:::

::: example ex:kazh-sl3-gaps (SL(3, Z/p) grupları)
Bir $p$ asalı modunda indirgeme $SL(3, \mathbb{Z})$'yi $SL(3, \mathbb{Z}/p)$ üzerine örten olarak gönderir, çünkü elemanter matrisler bu grubu da üretir. Bu grubun mertebesi $p^3(p^3 - 1)(p^2 - 1)$'dir. Altı elemanter matrisle her köşenin $12$ ayrıtı olur. $p = 2$ için her $e_{ij}$ kendi tersidir ve ayrıtları iki katlıdır. Boşluklar bir programdan gelir ve yanlarında aynı sayıda köşesi olan döngülerin boşlukları durur (@fig:kazh-gaps).

| $p$ | köşe sayısı | $SL(3, \mathbb{Z}/p)$ için boşluk | döngünün boşluğu |
|---|---|---|---|
| $2$ | $168$ | 0.264 | $7.0 \cdot 10^{-4}$ |
| $3$ | $5616$ | 0.226 | $6.3 \cdot 10^{-7}$ |
| $5$ | $372\,000$ | 0.147 | $1.4 \cdot 10^{-10}$ |
| $7$ | $5\,630\,688$ | 0.123 | $6.2 \cdot 10^{-13}$ |

@eq:kazh-margulis sınırı $\varepsilon = \frac{1}{480}$ ile yalnızca $3.6 \cdot 10^{-7}$'dir, ama bütün $p$'ler için geçerlidir. [@kalubanowak2018] kaynağındaki bilgisayar ispatı, $SL(3, \mathbb{Z})$'nin bütün sonlu bölümleri için $0.0450$ verir.
:::

::: figure fig:kazh-gaps {fig=g17-kazh-gaps width=0.85}
Köşe sayısına karşı boşluk, her ikisi de logaritmik ölçekte. Döngülerin boşlukları $-2$ eğimiyle düşer. $p = 2, 3, 5, 7$ için $SL(3, \mathbb{Z}/p)$ gruplarının boşlukları $0.0450$ düzeyindeki kesikli çizginin üstünde kalır.
:::

::: algorithm alg:kazh-gap (Bir Cayley çizgesinin boşluğu)
Girdi: tersleri de içeren bir üreteç listesiyle birlikte sonlu bir grup ve bir $\tau$ toleransı. Çıktı: $\lambda_1$'in üstten bir yaklaşık değeri.

1. $1$'den başlayıp üreteçlerle çarparak bütün elemanları bulun ve her elemanın komşularının listesini saklayın.
2. Rastgele değerli bir $f$ fonksiyonuyla başlayın. Ortalamasını çıkarın ve onu normuna bölün.
3. $Af$'yi ve $E = \langle f, (1 - A)f \rangle$ enerjisini hesaplayın. $E$ son adımda $\tau$'dan daha az düştüyse $E$'yi döndürün.
4. $f$'nin yerine $\frac12(f + Af)$ koyun, onu adım 2'deki gibi normalleştirin ve adım 3'e gidin.
:::

$\frac12(1 + A)$'nın bütün özdeğerleri $[0, 1]$ içindedir. Toplamı $0$ olan fonksiyonlar üzerinde en büyüğü $1 - \frac12\lambda_1$'dir ve onun özvektörleri baskın çıkar. Her zaman $E \geq \lambda_1$ olur, bu yüzden yuvarlama dışında çıktı hiçbir zaman gereğinden küçük değildir.

```go file=examples/G17/property_t/gap.go region=gap
// Gap returns the least positive eigenvalue of 1 - A for a connected regular
// graph with a symmetric list of neighbours. It iterates (1 + A)/2 on the
// functions with sum 0.
func Gap(next [][]int32, tolerance float64) float64 {
    n := len(next)
    f, h := make([]float64, n), make([]float64, n)
    x := uint64(1)
    for i := range f { // a start with no symmetry
        x = x*6364136223846793005 + 1442695040888963407
        f[i] = float64(x>>40) / (1 << 24)
    }
    for old := math.Inf(1); ; {
        normalize(f)
        energy := 0.0
        for i, row := range next {
            mean := 0.0
            for _, j := range row {
                mean += f[j]
            }
            mean /= float64(len(row))
            energy += f[i] * (f[i] - mean)
            h[i] = (f[i] + mean) / 2
        }
        if old-energy < tolerance {
            return energy
        }
        old = energy
        f, h = h, f
    }
}
```

::: check chk:kazh-expanders
1. Hangi $n$'ler için $n$ köşeli döngünün boşluğu $\frac{1}{100}$'den küçüktür?
2. Her köşesinde $4$ ayrıt bulunan bir çizgenin $1000$ köşesi vardır ve boşluğu $0.1$'dir. $500$ köşeli bir kümeden en az kaç ayrıt çıkar?
3. $\mathbb{Z}$'nin sonlu bölümleri $\mathbb{Z}/n$'dir. @thm:kazh-margulis için verilen ispat bunlarda nerede işlemez?
:::
