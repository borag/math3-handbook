---
title: Sıra önemli olduğunda
source: content/N6-measure/07-fubini-tonelli/05-fub-counterexamples.md
source_hash: "69f4c369"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki teoremin her koşulu gereklidir. Bu kısım, iki ardışık integralin birbirinden farklı çıktığı üç örnek veriyor. İlk ikisinde $f$ her iki işareti de alır ve integrallenebilir değildir. Üçüncüsünde $f \ge 0$ olur ama ölçülerden biri σ-sonlu değildir.

## Bir çift seri

$m, n \ge 1$ için $m = n$ iken $a_{mn} = 1$, $m = n + 1$ iken $a_{mn} = -1$ ve diğer durumlarda $a_{mn} = 0$ olsun. @fig:fub-double-series içindeki resim bu dizilimi gösteriyor.

::: figure fig:fub-double-series {fig=n6-fub-double-series width=0.55}
$a_{mn}$ diziliminin $m, n \le 5$ köşesi: köşegende $1$, onun altındaki yerde $-1$, başka yerlerde $0$. Sağdaki satır toplamları $1, 0, 0, 0, 0$'dır. Alttaki sütun toplamlarının hepsi $0$'dır; 5. sütun, 6. satırdaki $-1$'i de içerir.
:::

::: proposition prop:fub-double-series
Bu dizilim için
$$ \sum_{m=1}^{\infty} \sum_{n=1}^{\infty} a_{mn} = 1, \qquad \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} a_{mn} = 0 . $$
:::

::: proof
Birinci satırda yalnızca $a_{11} = 1$ vardır. $m \ge 2$ olan satırda $a_{m, m-1} = -1$ ve $a_{mm} = 1$ vardır ve toplamları $0$'dır. Böylece satır toplamlarının toplamı $1$ olur. $n$. sütunda $a_{nn} = 1$ ve $a_{n+1, n} = -1$ vardır ve toplamları $0$'dır.
:::

Bu, $\mathbb{N} \times \mathbb{N}$ üzerindeki sayma ölçüsüne göre bir integraldir ve bu ölçü σ-sonludur. Terimler her iki işareti de aldığı için Tonelli teoremi uygulanmaz. $\sum_{m, n} |a_{mn}| = \infty$ olduğu için Fubini teoremi de uygulanmaz.

::: algorithm alg:fub-double-series (Çift dizilimin satırlara ve sütunlara göre toplamları)
1. girdi: bir $a$ dizilimi, satır ve sütun sayısı $M$ ve bir kesme sınırı $K$
2. $i = 1, \dots, M$ için
3. | $i$. satırın toplamı $r_i = \sum_{j \le K} a_{ij}$ ve $i$. sütunun toplamı $c_i = \sum_{j \le K} a_{ji}$ olsun
4. $\sum_{i \le M} r_i$ ve $\sum_{i \le M} c_i$ değerlerini döndürün
:::

Go paketi hesabı tam kesirlerle yapar:

```go file=examples/N6/fubini/fubini.go region=series
byRows, byCols = new(big.Rat), new(big.Rat)
for i := 1; i <= M; i++ {
    row, col := new(big.Rat), new(big.Rat)
    for j := 1; j <= K; j++ {
        row.Add(row, a(i, j)) // row i, column j
        col.Add(col, a(j, i)) // row j, column i
    }
    byRows.Add(byRows, row)
    byCols.Add(byCols, col)
}
return byRows, byCols
```

$K = M + 1$ iken her satır ve her sütun tamdır ve sonuçlar her $M$ için $1$ ve $0$'dır. $K = M$ iken iki toplam da aynı kare üzerindedir ve ikisi de $1$'dir: sonlu bir toplam herhangi bir sırayla alınabilir. Fark, Bölüm 6'daki gibi, köşegen boyunca sonsuza kaçan kütleden gelir.

## Birim kare üzerinde bir fonksiyon

::: proposition prop:fub-bad-function
$(0, 1]^2$ üzerinde $f(x, y) = \dfrac{x^2 - y^2}{(x^2 + y^2)^2}$ olsun. O zaman
$$ \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx = \frac{\pi}{4}, \qquad \int_0^1 \Big( \int_0^1 f(x, y) \, dx \Big) dy = -\frac{\pi}{4} , $$
ve $\int |f| \, dm_2 = \infty$ olur.
:::

::: proof
Sabit bir $x > 0$ için $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$ olduğundan $\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$ bulunur ve bunun $x$ üzerinden integrali $\arctan 1 = \frac{\pi}{4}$ olur. $f(y, x) = -f(x, y)$ olduğu için öbür sıra $-\frac{\pi}{4}$ verir. $0 < y < \frac{x}{2}$ olan kümede $x^2 - y^2 \ge \frac34 x^2$ ve $x^2 + y^2 \le \frac54 x^2$ olur, dolayısıyla $f \ge \frac{12}{25 x^2}$ bulunur. O zaman Tonelli teoremi şunu verir:
$$ \int |f| \ge \int_0^1 \frac{x}{2} \cdot \frac{12}{25 x^2} \, dx = \frac{6}{25} \int_0^1 \frac{dx}{x} = \infty . $$
:::

@fig:fub-bad-function nedenini gösteriyor. Orijin yakınında $|f|$ büyüktür: $y$, $0$'a yakınken $f(x, y)$ değeri $\frac{1}{x^2}$'ye, $x$, $0$'a yakınken ise $-\frac{1}{y^2}$'ye yakındır. Köşegenin altında pozitif, üstünde negatiftir. İki sırada bu parçalar farklı biçimlerde birbirini götürür.

::: figure fig:fub-bad-function {fig=n6-fub-bad-function width=0.95}
Solda: birim kare üzerinde $c = \pm 1, \pm 2, \pm 4, \pm 8$ için $f = c$ düzey eğrileri. Köşegenin altında $f > 0$, üstünde $f < 0$ olur. Sağda: $\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$ ve $\int_0^1 f(x, y) \, dx = -\frac{1}{1 + y^2}$ iç integralleri, alanları $\frac{\pi}{4}$ ve $-\frac{\pi}{4}$ ile birlikte.
:::

## σ-sonlu olmayan bir ölçü

Borel kümeleriyle birlikte $X = Y = [0, 1]$ olsun. $X$ üzerinde $\mu$ sayma ölçüsünü, $Y$ üzerinde $m$ Lebesgue ölçüsünü alın. $D = \{(x, x)\}$ köşegeni kapalıdır, bu yüzden @prop:fub-borel-plane gereğince çarpım σ-cebirindedir. @fig:fub-diagonal içindeki resimde görüldüğü gibi her kesit tek bir noktadır. Böylece $m(D_x) = 0$ ve $\mu(D^y) = 1$ olur ve
$$ \int_X m(D_x) \, d\mu(x) = 0, \qquad \int_Y \mu(D^y) \, dm(y) = 1 . $$
$f = \mathbf{1}_D \ge 0$ için Tonelli teoremi bozulur. Sağlanmayan koşul σ-sonluluktur: $[0, 1]$, sonlu kümelerin sayılabilir bir birleşimi değildir.

::: figure fig:fub-diagonal {fig=n6-fub-diagonal width=0.8}
Birim karenin köşegeni. Solda: $x$'ten geçen düşey doğru köşegenle tek bir noktada kesişir; bu, $y$ ekseninin Lebesgue ölçüsü $0$ olan bir noktasıdır. Sağda: $y$'den geçen yatay doğru köşegenle tek bir noktada kesişir; bu, $x$ ekseninin sayma ölçüsü $1$ olan bir noktasıdır.
:::

Dördüncü bir örnek daha derindir. Sierpiński, süreklilik hipotezi altında, bütün düşey kesitleri sayılabilir ve bütün yatay kesitlerinin tümleyenleri sayılabilir olan bir $E \subseteq [0, 1]^2$ kümesi kurdu [@sierpinski1920]. İki çarpanda da Lebesgue ölçüsü alındığında $\mathbf{1}_E$ fonksiyonunun iki ardışık integrali $0$ ve $1$ olur. Burada iki ölçü de sonludur ve her kesit ölçülebilirdir. Dolayısıyla @thm:fub-complete gereğince $E$, düzlemde Lebesgue ölçülebilir değildir.

::: check chk:fub-counterexamples
1. Dizilimi değiştirin: $m = n$ iken $b_{mn} = 1$, $n = m + 1$ iken $b_{mn} = -1$ olsun. İki ardışık toplamı da bulun.
2. @prop:fub-bad-function içinde $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$ olduğunu kontrol edin.
3. Köşegen için $\int_X m(D_x) \, d\mu$ ve $\int_Y \mu(D^y) \, dm$ integrallerinden hangisine $D$'nin alanı derdiniz?
:::
