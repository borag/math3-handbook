---
title: Hesaplama
source: content/P8-high-dimensional-probability/05-entropy-method/09-lsi-computing.md
source_hash: "c0995d24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{-1, 1\}^n$ küpünde bu bölümdeki bütün nicelikler sonlu toplamlardır. Bir fonksiyon, $2^n$ sayıdan oluşan bir tablodur. Köşeleri $n$ bitli sayılar olarak yazın. O zaman bir işaretin çevrilmesi, bir bitin değişmesidir.

::: algorithm alg:lsi-cube (Küpte varyans, entropi ve farklar)
Girdi: küpün $2^n$ köşesi $x$ için $f(x)$ değerleri.

1. $f(x)$'in ortalaması $m_1$'i, $f(x)^2$'nin ortalaması $m_2$'yi ve $f(x)^2 \log f(x)^2$'nin ortalaması $q$'yu hesaplayın; burada $0 \log 0 = 0$ alınır.
2. $\sum_i (f(x) - f(x^{(i)}))^2$ toplamının $x$ üzerinden ortalaması $\Delta$'yı hesaplayın; burada $x^{(i)}$, $x$'in $i$ biti değiştirilmiş hâlidir.
3. $\operatorname{Var} f = m_2 - m_1^2$, $\operatorname{Ent}(f^2) = q - m_2 \log m_2$ ve $\Delta$ değerlerini döndürün.
:::

Algoritma yaklaşık $n 2^n$ işlem gerektirir.

```go file=examples/P8/entropy/entropy.go region=cube
// Cube takes the table of a function f on {-1, 1}^n. The bit i of an index x
// is 1 if the sign i is +1, so f has 2^n entries. It returns the variance of
// f, the entropy Ent(f^2), and the sum over i of the means of
// (f(x) - f(x with the sign i flipped))^2, all for the uniform law.
func Cube(f []float64) (variance, ent, energy float64) {
    size := float64(len(f))
    n := bits.Len(uint(len(f))) - 1
    var m1, m2, mlog float64
    for x, y := range f {
        m1 += y
        m2 += y * y
        mlog += XLogX(y * y)
        for i := 0; i < n; i++ {
            d := y - f[x^(1<<i)]
            energy += d * d
        }
    }
    m1, m2 = m1/size, m2/size
    return m2 - m1*m1, mlog/size - XLogX(m2), energy / size
}
```

Testler @eq:lsi-cube-poincare ve @eq:lsi-cube eşitsizliklerini $\{-1, 1\}^8$ üzerindeki $600$ rastgele fonksiyon için kontrol eder. Aşağıdaki tabloda $n = 10$ alınmıştır. Son satır, bir köşenin göstergesinin $32$ ile çarpılmış hâlidir.

| $f(\varepsilon)$ | $\operatorname{Var} f$ | sınır $\frac14 \Delta$ | $\operatorname{Ent}(f^2)$ | sınır $\frac12 \Delta$ |
| --- | --- | --- | --- | --- |
| $(\varepsilon_1 + \cdots + \varepsilon_n)/\sqrt n$ | $1$ | $1$ | $0.708$ | $2$ |
| $\lvert \varepsilon_1 + \cdots + \varepsilon_n \rvert / \sqrt n$ | $0.394$ | $1$ | $0.708$ | $2$ |
| $\varepsilon_1 \varepsilon_2 \cdots \varepsilon_n$ | $1$ | $10$ | $0$ | $20$ |
| $32 \cdot \mathbf{1}_{\varepsilon = (1, \ldots, 1)}$ | $0.999$ | $5$ | $6.931$ | $10$ |

Doğrusal fonksiyonlar varyans için iyi durumdur. Bir köşenin göstergesi de entropi için neredeyse o kadar iyidir. $2^{n/2}$ çarpanıyla entropisi $n \log 2$, sınır ise $n$'dir; bu yüzden oran her $n$ için $\log 2 = 0.693$ olur.

## Yöntemlerin karşılaştırılması

Bölüm 3-5, $f(X)$'i en az $0.95$ olasılıkla içeren bir pencere bulmak için dört yol verir. Aşağıdaki tablo, dört fonksiyon için bu pencerelerin yarı genişliklerini gösterir. Pencere, ortalamanın ya da, dışbükey uzaklık söz konusu olduğunda, ortancanın çevresinde yer alır.

| Fonksiyon | Sınırlı farklar | Dönme, @thm:cms-gauss | Dışbükey uzaklık | Bu bölüm | Simülasyon |
| --- | --- | --- | --- | --- | --- |
| $10^4$ işaretin toplamı, bölü $100$ | $2.72$ | | $8.37$ | $2.72$ | $1.96$ |
| $1000$ Gauss değişkeninin en büyüğü | | $4.27$ | | $2.72$ | $0.7$ |
| $10^4$ noktanın en uzun zinciri | $136$ | | $67.5$ | $38.9$ | $8$ |
| işaretlerden oluşan $100 \times 100$ bir matrisin $\lambda_1$ değeri | $193$ | | $11.8$ | $8.9$ | yaklaşık $1$ |

Boş bir yer, yöntemin uygulanamadığı anlamına gelir. Tablodaki değerler @thm:lsi-bounded-differences, @thm:cms-gauss, @thm:tcd-convex, @cor:tcd-increasing, @exr:tcd-eigenvalue, @thm:lsi-herbst ve @thm:lsi-self-bounding sonuçlarından gelir. Matris için, simetrik matrisin her elemanı $\lambda_1$'i en çok $2$ değiştirir. $8.9$ değeri Chebyshev eşitsizliğinden gelir. $K = 1$ ile @ex:lsi-eigenvalue örneğinde bir işaretin kopyası $\frac12$ olasılıkla o işarete eşittir, bu yüzden varyansın sınırı $4$ olur ($8$ yerine).

Hiçbir satırda başka bir sınır bu bölümün sınırından daha küçük değildir, ama son üç satırda bütün sınırlar simülasyondan uzaktır. Matris ve $0.99$ olasılığı için Chebyshev eşitsizliği $20$, dışbükey uzaklık ise $13.8$ verir.

::: check chk:lsi-computing
$\operatorname{Ent}(f^2)$ neden ilk tablonun ilk iki satırında aynı sayıdır?
:::
