---
title: "Sembolle hesaplama"
source: content/N11-elliptic-equations/07-lp-estimates/09-ecz-computing.md
source_hash: "305b6f3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ızgara üzerinde küpler

@sec:ecz-cubes kısmının kuruluşu, olduğu gibi bir algoritmadır. Bilgisayarda fonksiyonun, $2^k \times 2^k$ hücreli bir ızgaranın her hücresi üzerinde tek bir değeri vardır ve kesme tek hücrelerde biter.

::: algorithm alg:ecz-cubes (Durma küpleri)
Girdi: her kenarında $2^k$ hücre olan bir ızgara üzerinde bir $f$ fonksiyonu ve bir $t \ge |f|_{Q_0}$ yüksekliği. Çıktı: durma küpleri. Kareyi dörde kesin. Her parça için $|f|$'nin ortalamasını hesaplayın. $t$'nin üstündeyse parçayı listeye koyun. Değilse ve parçanın birden çok hücresi varsa onu aynı biçimde kesin.
:::

```go file=examples/N11/lp/lp.go region=cubes
// Cubes returns the stopping squares of f at the height t. The grid f has
// 2^k rows and columns with one value for each cell. The caller must take t
// at least as large as the mean of |f|.
func Cubes(f [][]float64, t float64) []Square {
    var out []Square
    var cut func(i, j, side int)
    cut = func(i, j, side int) {
        h := side / 2
        for _, c := range [][2]int{{i, j}, {i + h, j}, {i, j + h}, {i + h, j + h}} {
            m := mean(f, c[0], c[1], h)
            if m > t {
                out = append(out, Square{c[0], c[1], h, m}) // stop
            } else if h > 1 {
                cut(c[0], c[1], h)
            }
        }
    }
    cut(0, 0, len(f))
    return out
}

// mean returns the mean of |f| over a square of cells.
func mean(f [][]float64, i, j, side int) float64 {
    sum := 0.0
    for _, row := range f[i : i+side] {
        for _, v := range row[j : j+side] {
            sum += math.Abs(v)
        }
    }
    return sum / float64(side*side)
}
```

Her hücre, her boyuttan en çok bir karededir. Demek ki iş, $k$ boyutun her biri için en çok $4^k$ toplamadır. İyi parça listeden çıkar. Program, ortalamaların $t$ ile $4t$ arasında olduğunu, iyi parçanın en çok $4t$ olduğunu ve $t$'nin üstündeki hiçbir değerin dışarıda kalmadığını test eder.

## Çarpan

Torus üzerinde $T$ operatörü, Fourier katsayılarının bir çarpılmasıdır. $f$, $x$ ve $y$'ye göre $1$ periyoduyla periyodik ve ortalaması $0$ olsun ve $-\Delta u = f$ olsun. $k \in \mathbb{Z}^2$, $k \ne 0$ için katsayılar şunu sağlar:
$$ \widehat{\partial_{ij} u}(k) = -\frac{k_i k_j}{|k|^2} \, \hat f(k) . $$ {#eq:ecz-torus}
Çarpan yalnızca $k$'nin yönüne bağlıdır (@fig:ecz-symbol). Yüksek ve düşük frekanslar aynı biçimde ele alınır. Ölçeklemenin hiçbir $p$ üssünü dışlamamasının nedeni budur. Hesabın kararlı olmasının nedeni de budur: en büyük çarpan $1$'dir.

::: algorithm alg:ecz-symbol (Sağ taraftan ikinci türevler)
Girdi: $f$'nin $N \times N$ noktalı bir ızgara üzerindeki değerleri ve $i$, $j$. Çıktı: $\partial_{ij} u$'nun değerleri. $f$'yi dönüştürün, @eq:ecz-torus içindeki çarpanlarla çarpın, $k = 0$'a $0$ koyun ve geri dönüştürün.
:::

```go file=examples/N11/lp/lp.go region=symbol
// Second returns the second derivative number (a, b), with a and b in {0, 1},
// of the periodic solution of -Laplace u = f on the unit square. The values
// f[i][j] belong to the points (i/n, j/n), n is a power of 2, and the mean of
// f is taken to be 0.
func Second(f [][]float64, a, b int) [][]float64 {
    n := len(f)
    z := Transform2(toComplex(f), -1)
    for i := range z {
        for j := range z[i] {
            xi := [2]float64{freq(i, n), freq(j, n)}
            if i == 0 && j == 0 || a != b && (2*i == n || 2*j == n) {
                z[i][j] = 0
                continue
            }
            m := -xi[a] * xi[b] / (xi[0]*xi[0] + xi[1]*xi[1])
            z[i][j] *= complex(m/float64(n*n), 0)
        }
    }
    return toReal(Transform2(z, 1))
}

// freq returns the frequency of the index i: 0, 1, ..., n/2, ..., -2, -1.
func freq(i, n int) float64 {
    if 2*i > n {
        i -= n
    }
    return float64(i)
}
```

$\frac N2$ ve $-\frac N2$ frekansları ızgara üzerinde aynıdır. $i \ne j$ için çarpanın bunlardaki işaretleri zıttır, dolayısıyla program orada $0$ alır. Pürüzsüz $f$ için bunun önemi yoktur, çünkü katsayı çok küçüktür.

::: figure fig:ecz-symbol {fig=n11-ecz-symbol width=0.95}
\(a) @eq:ecz-torus içindeki çarpanlar, birim çember üzerinde, açıya karşı: $\partial_{11} u$ için $-\cos^2\theta$ ve $\partial_{12} u$ için $-\cos\theta \sin\theta$. (b) $u = \exp(\sin 2\pi x + \cos 2\pi(x + y))$ için hesaplanan $\partial_{12} u$'nun en büyük bağıl hatası, $N$'ye karşı, @alg:ecz-symbol ile (kesiksiz) ve fark bölümleriyle (kesikli).
:::

Pürüzsüz bir fonksiyon için hata $N$'nin her kuvvetinden daha hızlı düşer. Her yönde $32$ noktayla zaten en büyük değerin $10^{-11}$'inin altındadır. Fark bölümleri, $N$ iki katına çıkarıldığında yalnızca bir $4$ çarpanı kazandırır.

## Eşitsizliğin bozulmasını izlemek

Şimdi sınırlı olan ama sürekli olmayan bir sağ taraf alın.
$$ f(x, y) = -\frac{\sin 2\pi x \, \sin 2\pi y}{\sin^2 \pi x + \sin^2 \pi y} $$ {#eq:ecz-bounded-f}
fonksiyonunun periyodu $1$, ortalaması $0$'dır. $0$'ın yakınında $-\frac{4xy}{r^2}$'ye yakındır, bu da $-\Delta(xy \log r)$'dir. Demek ki $\partial_{12} u$'nun $\log r$ gibi davranması beklenir.

::: example ex:ecz-grid-log (Izgara üzerinde logaritma)
Tablo @alg:ecz-symbol çıktısını gösteriyor. Son üç sütun, birim kare üzerindeki $\lVert \partial_{12} u \rVert_p / \lVert f \rVert_p$ oranlarıdır.

| $N$ | $\max \lvert f \rvert$ | $\max \lvert \partial_{12} u \rvert$ | $p = 2$ | $p = 4$ | $p = 16$ |
| --- | --- | --- | --- | --- | --- |
| $64$ | $1.9952$ | $3.3448$ | $0.4746$ | $0.6448$ | $1.3470$ |
| $128$ | $1.9988$ | $4.0383$ | $0.4745$ | $0.6530$ | $1.4999$ |
| $256$ | $1.9997$ | $4.7315$ | $0.4745$ | $0.6561$ | $1.6223$ |
| $512$ | $1.9999$ | $5.4247$ | $0.4745$ | $0.6572$ | $1.7198$ |
| $1024$ | $2.0000$ | $6.1179$ | $0.4745$ | $0.6576$ | $1.7964$ |

En büyük değer her satırda $0.693 = \log 2$ büyür. Bu, tekilliğinden $\frac1N$ uzaklıkta görülen logaritmadır. $p = 2$ ve $p = 4$ için oranlar hemen, $p = 16$ için yavaşça yerine oturur. $p = 2$ için oran, olması gerektiği gibi, $\frac12$'nin altındadır (@exr:ecz-symbol).
:::

Tek bir fonksiyon, @thm:ecz-inequality teoremindeki sabit için bir alt sınır verir. Daha iyi fonksiyonlar daha iyi sınırlar verir. $u = xy \, r^{-\beta}$ fonksiyonlarının ikinci türevleri $-\beta$ dereceden homojendir. Bir kesme fonksiyonuyla, aşağıdan $\beta \to \frac2p$ için, $|\partial_{12} u|^p$ ve $|\Delta u|^p$'nin $0$ yakınındaki integralleri sonsuza gider. Demek ki limitte yalnızca açı sayılır ve
$$ \lVert T_{12} \rVert_p \ge \frac{ \big\lVert 1 - \beta + \frac14 \beta (\beta + 2) \sin^2 2\theta \big\rVert_p }{ \frac12 \beta (4 - \beta) \, \lVert \sin 2\theta \rVert_p } , \qquad \beta = \frac2p , $$ {#eq:ecz-power-bound}
burada normlar çemberin $L^p$'sindedir (@exr:ecz-power-bound). Kesin norm bilinmektedir: $p \ge 2$ için $\frac12 (p - 1)$ ve $p \le 2$ için $\frac12 (p' - 1)$'dir [@geiss2010]. Bunu ispatsız ifade ediyoruz.

| $p$ | $2$ | $3$ | $4$ | $8$ | $16$ | $64$ |
| --- | --- | --- | --- | --- | --- | --- |
| @eq:ecz-power-bound sınırı | $0.433$ | $0.715$ | $0.997$ | $2.084$ | $4.172$ | $16.345$ |
| $T_{12}$'nin normu | $0.5$ | $1$ | $1.5$ | $3.5$ | $7.5$ | $31.5$ |

Büyük $p$ için basit fonksiyonlar normun yaklaşık yarısına ulaşır. $p$ ile büyümenin doğrusal olduğunu gösterirler. Yaklaşık $1.9$'un altındaki $p$'ler için $r$'nin kuvvetleri daha iyisini yapar (@exr:ecz-power-bound).

## N13 ile bağlantı {#sec:ecz-n13-link link=N13}

N13, @thm:ecz-weak-bound teoreminden sonra sıralanan üç özelliği bir tanım olarak alır ve böyle bütün operatörleri, $x - y$'ye bağlı olması gerekmeyen çekirdeklerle, bir arada inceler. Orada @lem:ecz-stopping-cubes lemmasının ayrılması genel biçimini alır ve @lem:ecz-exponential lemmasının fonksiyonları bir uzay olur; bu uzay, birbirini götürmesi olan integrallenebilir fonksiyonların bir uzayının dualidir. O zaman @thm:ecz-inequality teoreminin eksik uç noktaları da teorem olur.

::: check chk:ecz-computing
1. $4$ hücreli bir ızgara üzerinde $0, 1, 2, 9$ değerlerini alan fonksiyonun $t = 4$ yüksekliğindeki iyi parçasını hesaplayın.
2. Torus üzerinde $f$'nin ortalaması neden $0$ olmalıdır?
3. $\partial_{11} u$ için çarpan $-1$ ile $0$ arasındadır. Bu, $\int f \, \partial_{11} u \, dx$ hakkında ne söyler?
4. @ex:ecz-grid-log örneğinin tablosunda $N = 4096$ için $\max |\partial_{12} u|$'yu öngörün.
:::
