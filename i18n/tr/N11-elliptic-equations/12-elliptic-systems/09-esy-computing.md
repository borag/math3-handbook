---
title: "Sistemlerle hesap"
source: content/N11-elliptic-equations/12-elliptic-systems/09-esy-computing.md
source_hash: "9f51fefe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir çözümü kontrol etmek

$\frac n2 \big( 1 - \frac{1}{\sqrt{(2n-2)^2+1}} \big)$ gibi bir üs, işaret hatalarına davetiye çıkarır. Bir program onu, türevler için hiçbir formül olmadan kontrol edebilir.

::: algorithm alg:esy-residual (Bir sistemin farklarla artığı)
Girdi: $A \xi = \xi + (B : \xi) B$ katsayılarını veren bir $B$ matris fonksiyonu, bir $u$ alanı, bir $x \ne 0$ noktası ve bir $h$ adımı. Çıktı: $\operatorname{div}(A \nabla u)(x)$'in bir yaklaşımı; her denklem için bir sayı.
1. Her $\partial_i g(y)$ türevine $\frac{1}{12h} \big( g(y - 2he_i) - 8 g(y - he_i) + 8 g(y + he_i) - g(y + 2he_i) \big)$ ile yaklaşın. Pürüzsüz $g$ için hatası en çok $C h^4$'tür.
2. Bu kuralla $\nabla u(y)$'yi ve $\nabla u + (B : \nabla u) B$ akısını $y = x \pm he_i$ ve $y = x \pm 2he_i$ noktalarında hesaplayın.
3. Kuralı akının diverjansı için yeniden kullanın.
:::

```go file=examples/N11/systems/systems.go region=residual
// stencil is the difference quotient of order 4: points and weights.
var stencil = [4][2]float64{{-2, 1. / 12}, {-1, -8. / 12}, {1, 8. / 12}, {2, -1. / 12}}

func shifted(x []float64, j int, d float64) []float64 {
    y := append([]float64(nil), x...)
    y[j] += d
    return y
}

// Gradient has the entry d_i u^a in the row a and the column i.
func Gradient(u Field, x []float64, h float64) [][]float64 {
    g := zero(len(x))
    for i := range x {
        for _, s := range stencil {
            for a, v := range u(shifted(x, i, s[0]*h)) {
                g[a][i] += s[1] * v / h
            }
        }
    }
    return g
}

// Flux is A grad u = grad u + (B : grad u) B.
func Flux(b Coupling, u Field, x []float64, h float64) [][]float64 {
    g, m := Gradient(u, x, h), b(x)
    c := dot(m, g)
    for a := range g {
        for i := range g[a] {
            g[a][i] += c * m[a][i]
        }
    }
    return g
}

// Residual is the divergence of the flux at x, one number for each equation.
func Residual(b Coupling, u Field, x []float64, h float64) []float64 {
    r := make([]float64, len(x))
    for i := range x {
        for _, s := range stencil {
            for a, row := range Flux(b, u, shifted(x, i, s[0]*h), h) {
                r[a] += s[1] * row[i] / h
            }
        }
    }
    return r
}
```

@eq:esy-dg-divergence ve @eq:esy-dg-polynomial gereğince $x \, |x|^{-p}$'nin De Giorgi'nin sistemindeki kesin artığı şudur:
$$ |\operatorname{div}(A \nabla u)| = |x|^{-p-1} \, \big| (n - 1)^2 (n - 2p)^2 - p (n - p) \big| . $$ {#eq:esy-residual}
Demek ki hesaplanan artığı $|x|^{1+p}$ ile çarparız. Sonuç $x$'e bağlı değildir.

::: example ex:esy-residual-table (Üssün yakınında artık)
$h = 10^{-3} |x|$ ve $\frac14 \le |x| \le 1$'deki rastgele noktalarla program, $p = \gamma + t$ için şu değerleri verir.

| $n$ | $t = -0.05$ | $t = -0.02$ | $t = 0$ | $t = 0.02$ | $t = 0.05$ |
| --- | --- | --- | --- | --- | --- |
| $3$ | $0.6610$ | $0.2542$ | $10^{-6}$'nın altında | $0.2406$ | $0.5760$ |
| $4$ | $1.3091$ | $0.5014$ | $10^{-6}$'nın altında | $0.4718$ | $1.1241$ |
| $5$ | $2.1781$ | $0.8322$ | $10^{-6}$'nın altında | $0.7802$ | $1.8531$ |

$p \le \frac n2$ için artık yalnızca $p = \gamma$'da $0$'dır ve $\gamma$'nın yakınında iki yanda da neredeyse doğrusal olarak büyür. Aynı program @prop:esy-giusti-miranda önermesini $n = 3, \dots, 6$ için, $10^{-6}$'nın altında bir artıkla doğrular.
:::

::: pitfall pit:esy-zero-residual (Sıfır artık henüz bir zayıf çözüm değildir)
Program yalnızca $x \ne 0$ noktalarını görür. $x \, |x|^{-(n - \gamma)}$ alanının artığı da orada $0$'dır, çünkü $n - \gamma$, @eq:esy-dg-identity denkleminin öteki köküdür. Ama enerjisi sonsuzdur ve $B_1$'de bir zayıf çözüm değildir.
:::

## Küçük yuvarlardaki enerji

Hesaplanacak ikinci büyüklük @eq:esy-scaled-energy içindeki $E(x, r)$'dir. $n = 3$ için program $|\nabla u|^2$'yi $x$'in çevresindeki küresel koordinatlarda bir ızgara üzerinde toplar.

::: example ex:esy-energies (Düzenli ve tekil noktalar)
$0$'da $\frac{x}{|x|}$ kirpisi için, $|e| = 1$ olan bir $e$ noktasında kirpi için ve $0$'da De Giorgi'nin alanı için kesin değerler, yuvarlanmış olarak, şöyledir.

| $r$ | kirpi, $E(0, r)$ | kirpi, $E(e, r)$ | De Giorgi, $E(0, r)$ |
| --- | --- | --- | --- |
| $\frac12$ | $25.13$ | $2.212$ | $42.11$ |
| $\frac14$ | $25.13$ | $0.530$ | $50.86$ |
| $\frac18$ | $25.13$ | $0.131$ | $61.43$ |

Hesaplanan değerler ilk iki sütunla üç basamağa kadar uyuşur. İkinci sütunda yarıçap yarıya indirilirse enerji, $r^2$'nin yaptığı gibi, $4$ çarpanıyla düşer. Son sütunda $E(0, r) = 4\pi \, \frac{2 + (1 - \gamma)^2}{3 - 2\gamma} \, r^{2 - 2\gamma}$'dır ve bu sonsuza ıraksar.
:::

## Elastik bir levha

Düzlemde doğrusal elastisite için Bölüm 3'teki gibi doğrusal elemanlar kullanırız. Bilinmeyenler yer değiştirmenin her köşedeki iki bileşenidir ve @thm:esy-korn matrisin pozitif olduğunu gösterir.

::: algorithm alg:esy-elastic (Doğrusal elemanlarla düzlem elastisitesi)
Girdi: $\lambda$ ve $\mu$ sayıları, bir $f$ yükü ve $N$. Birim kare, kenarı $h = \frac1N$ olan $N^2$ kareye, her kare iki üçgene bölünür. Çıktı: sınır ankastreyse köşelerdeki yer değiştirme.
1. Her üçgen için $u$'nun sabit gradyanını üç köşesinden, sonra gerinimi ve $\sigma = \lambda (\operatorname{div} u) I + 2\mu e(u)$ gerilmesini hesaplayın.
2. $k$ köşesindeki kuvvet, $\psi_k$ şapka fonksiyonu olmak üzere, $k$'deki üçgenler üzerinden $|T| \, \sigma \nabla \psi_k$'nın toplamıdır. Sınırda onu $0$ yapın.
3. Kuvvetler $=$ yükler $h^2 f$ sistemini eşlenik gradyanlarla çözün. Her adım yalnızca 2. adımın kuvvetlerini gerektirir.
:::

```go file=examples/N11/systems/systems.go region=elastic
// element adds the forces of one triangle to w. Its nodes are k, v is the
// displacement, and g has the gradients of the three hat functions times h.
func (p Body) element(w, v [][2]float64, k [3]int, g [3][2]float64) {
    var d [2][2]float64
    for c := 0; c < 3; c++ {
        for a := 0; a < 2; a++ {
            d[a][0] += v[k[c]][a] * g[c][0]
            d[a][1] += v[k[c]][a] * g[c][1]
        }
    }
    tr, sh := p.Lambda*(d[0][0]+d[1][1]), p.Mu*(d[0][1]+d[1][0])
    s := [2][2]float64{{tr + 2*p.Mu*d[0][0], sh}, {sh, tr + 2*p.Mu*d[1][1]}}
    for c := 0; c < 3; c++ {
        for a := 0; a < 2; a++ { // the area is h^2/2, the factors h cancel
            w[k[c]][a] += (s[a][0]*g[c][0] + s[a][1]*g[c][1]) / 2
        }
    }
}
```

::: example ex:esy-elastic-error (Çözümü bilinen bir test)
$\lambda = 1.5$ ve $\mu = 1$ olsun. $u = (\sin \pi x_1 \sin \pi x_2, 0)$ yer değiştirmesi için yük şudur:
$$ f = \pi^2 \big( (\lambda + 3\mu) \sin \pi x_1 \sin \pi x_2 , \ -(\lambda + \mu) \cos \pi x_1 \cos \pi x_2 \big) . $$
İkinci yönde hiçbir şey hareket etmediği halde bu yönde bir kuvvet gerekir. Köşelerdeki en büyük hata şudur:

| $N$ | $8$ | $16$ | $32$ | $64$ |
| --- | --- | --- | --- | --- |
| hata | $0.0250$ | $0.00627$ | $0.00157$ | $0.00039$ |

Hata, çözümü pürüzsüz olan bir tek denklem için olduğu gibi her adımda $4$ çarpanıyla düşer. İç köşelerde rastgele yer değiştirmelerle yapılan bir test, elemanlar için Korn eşitsizliğini gösterir: $\int |\nabla v|^2 \, dx$ enerjisi hiçbir zaman $2 \int |e(v)|^2 \, dx$'ten fazla değildir.
:::

::: check chk:esy-computing
1. @ex:esy-residual-table örneğinde $h$ adımı neden $|x|$ ile büyür?
2. $n = 3$ için artığın $t = 0$'daki eğimini @eq:esy-residual eşitliğinden türetin ve tabloyla karşılaştırın.
3. De Giorgi'nin alanı için $E(0, \frac{1}{16})$'yı $\frac18$'deki değerden hesaplayın.
:::
