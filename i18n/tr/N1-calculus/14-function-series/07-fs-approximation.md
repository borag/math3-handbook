---
title: Polinomlarla yaklaşım
source: content/N1-calculus/14-function-series/07-fs-approximation.md
source_hash: "926a6c25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Polinomlar, bir bilgisayarın yalnızca toplama ve çarpmayla hesaplayabildiği fonksiyonlardır. Bu yüzden şunu soruyoruz: $[a, b]$ üzerindeki her sürekli fonksiyon, polinomlarla istenen duyarlıkta düzgün olarak yaklaştırılabilir mi? Bölüm 9'un konusu olan Taylor polinomları türev ister ve $|x - \tfrac12|$ fonksiyonunun $\tfrac12$ noktasında türevi yoktur. Ama @sec:fs-continuity, $|t|$ fonksiyonuna düzgün olarak yakınsayan $p_n(t^2)$ polinomlarını bulmuştu. 1912'de Sergei Bernstein, her sürekli fonksiyon için işe yarayan bir formül verdi.

::: definition def:bernstein-polynomial (Bernstein polinomu)
$f : [0, 1] \to \mathbb{R}$ ve $n \ge 1$ olsun. $f$ fonksiyonunun $n$. dereceden **Bernstein polinomu** (Bernstein polynomial) şudur:
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) b_{n,k}(x) , \qquad b_{n,k}(x) = \binom nk x^k (1 - x)^{n-k} . $$
:::

::: lean def:bernstein-polynomial
:::

$B_n f$ yalnızca $f(0), f(\tfrac1n), \dots, f(1)$ olmak üzere $n + 1$ değeri kullanır ve en çok $n$ dereceli bir polinomdur. $x \in [0, 1]$ için $b_{n,k}(x)$ ağırlıkları en az 0'dır. Biraz olasılık biliyorsanız: $b_{n,k}(x)$, tura gelme olasılığı $x$ olan bir madenî paranın $n$ atışında tam $k$ kez tura gelme olasılığıdır. O zaman tura sayısı $nx$ civarındadır, yani $k/n$ sayısı $x$'e yakındır ve $B_n f(x)$, $x$'e yakın noktalardaki $f(k/n)$ değerlerinin bir ortalamasıdır. Sonraki lemma “yakın” sözünü kesinleştirir.

::: lemma lem:fs-bernstein-moments (Üç toplam)
$n \ge 1$ ve her $x$ için
$$ \sum_{k=0}^n b_{n,k}(x) = 1 , \qquad \sum_{k=0}^n \frac kn\, b_{n,k}(x) = x , \qquad \sum_{k=0}^n \left( \frac kn - x \right)^2 b_{n,k}(x) = \frac{x(1 - x)}{n} . $$ {#eq:fs-moments}
:::

::: proof
İlk toplam, binom teoremiyle $(x + (1 - x))^n = 1$ olur. Diğerleri için $k\binom nk = n\binom{n-1}{k-1}$ ve $k(k - 1)\binom nk = n(n - 1)\binom{n-2}{k-2}$ eşitliklerini kullanırız. Bunlarla ve $n - 1$ ile $n - 2$ için binom teoremiyle şunları buluruz:
$$ \sum_{k=0}^n k\, b_{n,k}(x) = nx \sum_{j=0}^{n-1} b_{n-1,j}(x) = nx , \qquad \sum_{k=0}^n k(k-1)\, b_{n,k}(x) = n(n-1)x^2 . $$
Birincisini $n$'ye bölmek ikinci toplamı verir. Üçüncü için $\sum k^2 b_{n,k} = n(n-1)x^2 + nx$ olduğundan şunu buluruz:
$$ \sum_{k=0}^n (k - nx)^2 b_{n,k}(x) = n(n-1)x^2 + nx - 2nx \cdot nx + n^2x^2 = nx(1 - x) , $$
sonra $n^2$'ye böleriz.
:::

::: lean lem:fs-bernstein-moments
:::

::: example ex:fs-bernstein-small (Basit fonksiyonların Bernstein polinomları)
1. @eq:fs-moments gereğince $B_n 1 = 1$ ve $B_n x = x$ olur, dolayısıyla her doğrusal $f$ için $B_n f = f$ olur.
2. $f(x) = x^2$ için $(k/n)^2 = (k/n - x)^2 + 2x(k/n) - x^2$ açılımını yazın. O zaman @eq:fs-moments, $B_n f(x) = x^2 + x(1 - x)/n$ verir. Hata $x(1 - x)/n$ olup $x = \tfrac12$ noktasında en büyüktür, yani $\lVert B_n f - f \rVert = 1/(4n)$.
3. $f(x) = |x - \tfrac12|$ ve $n = 2$ için $B_2 f(x) = \tfrac12(1 - x)^2 + 0 + \tfrac12 x^2$ olur ve $B_2 f(\tfrac12) = \tfrac14$.
:::

İkinci örnek, farklı türden bir karşı örnektir de: $B_n$ ikinci dereceden polinomları yeniden üretmez ve $1/(4n)$ hatası yavaştır. Bernstein polinomları ispatlar ve eğri çizimi için bir araçtır, verilen bir derece için en iyi yaklaşım değildir. @fig:fs-bernstein bunları $|x - \tfrac12|$ için gösteriyor.

::: figure fig:fs-bernstein {fig=n1-bernstein width=1}
(a) $f(x) = |x - \tfrac12|$ (gri) ve $n = 5$ (noktalı), $20$ (kesikli) ve $80$ (düz) için $B_n f$. Her $B_n f$, $f$'nin üstünde kalır. (b) $B_n f - f$ hataları. Her biri $x = \tfrac12$ noktasında en büyüktür ve değerleri $0.1875$, $0.0881$ ve $0.0445$'tir. Dereceyi dört katına çıkarmak hatayı yarıya indirir.
:::

::: theorem thm:weierstrass-approximation (Weierstrass yaklaşım teoremi)
$f$, $[a, b]$ üzerinde sürekli olsun. Her $\varepsilon > 0$ için $\lVert f - p \rVert_{[a, b]} < \varepsilon$ olan bir $p$ polinomu vardır. $[0, 1]$ üzerinde $B_n f \to f$ yakınsaklığı düzgündür.
:::

::: proof
Önce $[a, b] = [0, 1]$ olsun. @lem:int-bounded gereğince $[0, 1]$ üzerinde $|f| \le M$ olan bir $M$ vardır. $\varepsilon > 0$ olsun. @thm:heine-cantor gereğince, $|x - y| < \delta$ olduğunda her zaman $|f(x) - f(y)| < \varepsilon/2$ olan bir $\delta > 0$ vardır. $x \in [0, 1]$ sabit olsun. @eq:fs-moments içindeki ilk toplamdan şunu elde ederiz:
$$ f(x) - B_n f(x) = \sum_{k=0}^n \left( f(x) - f\!\left(\frac kn\right) \right) b_{n,k}(x) . $$
$k$ indislerini iki gruba ayırın. $|k/n - x| < \delta$ için $f(x) - f(k/n)$ çarpanının mutlak değeri $\varepsilon/2$'nin altındadır ve bu ağırlıkların toplamı en çok 1'dir, bu yüzden bu grup en çok $\varepsilon/2$ katkı yapar. $|k/n - x| \ge \delta$ için $1 \le (k/n - x)^2/\delta^2$ olduğundan şunu buluruz:
$$ \left| f(x) - f\!\left(\frac kn\right) \right| \le 2M \le \frac{2M}{\delta^2} \left( \frac kn - x \right)^2 , $$
ve @eq:fs-moments içindeki üçüncü toplama göre bu grup en çok $\dfrac{2M}{\delta^2} \cdot \dfrac{x(1 - x)}{n} \le \dfrac{M}{2n\delta^2}$ katkı yapar. Böylece şunu buluruz:
$$ \lVert f - B_n f \rVert_{[0, 1]} \le \frac\varepsilon2 + \frac{M}{2n\delta^2} , $$ {#eq:fs-bernstein-bound}
ve bu, $n > M/(\varepsilon\delta^2)$ olan her $n$ için $\varepsilon$'nin altındadır. Sınır $x$'e bağlı değildir, dolayısıyla $B_n f \to f$ yakınsaklığı düzgündür.

Genel bir $[a, b]$ için $t \in [0, 1]$ olmak üzere $g(t) = f(a + t(b - a))$ alın. O zaman $g$ süreklidir ve ispatın ilk yarısı, $\lVert g - q \rVert_{[0, 1]} < \varepsilon$ olan bir $q$ polinomu verir. $p(x) = q\big((x - a)/(b - a)\big)$ fonksiyonu bir polinomdur ve $x \in [a, b]$ için $t = (x - a)/(b - a)$ sayısı $[0, 1]$ içinde kalır, dolayısıyla $|f(x) - p(x)| = |g(t) - q(t)| < \varepsilon$ olur.
:::

::: lean thm:weierstrass-approximation
:::

$B_n f(x)$ değerini hesaplamak için binom katsayılarını açmamız gerekmez. Otomobil üreticisi Citroën'de mühendis olan Paul de Casteljau, 1959'da yinelenen ortalamalardan oluşan bir şema buldu. Bu şema, bilgisayar grafiğinde Bézier eğrilerini çizmenin standart yoludur.

::: algorithm alg:bernstein ($B_n f(x)$ için de Casteljau algoritması)
1. girdi: $k = 0, \dots, n$ için $c_k = f(k/n)$ değerleri ve $x \in [0, 1]$
2. $r = 1, 2, \dots, n$ için:
3. | $k = 0, 1, \dots, n - r$ için:
4. | | $c_k = (1 - x)c_k + x c_{k+1}$ olsun
5. $c_0$ değerini döndürün
:::

::: lean alg:bernstein
:::

::: proposition prop:fs-de-casteljau (de Casteljau algoritması doğrudur)
@alg:bernstein algoritmasının $r$. turundan sonra, $k = 0, \dots, n - r$ için $c_k = \sum_{j=0}^r f\big(\tfrac{k+j}n\big) b_{r,j}(x)$ olur. Özel olarak algoritma $B_n f(x)$ değerini döndürür.
:::

::: proof
$r = 0$ için formül $c_k = f(k/n)$ olur, yani girdidir. $j < 0$ ve $j > r$ için $b_{r,j} = 0$ alın. Formülün $r$. turdan sonra geçerli olduğunu varsayın. $r + 1$. tur şunu verir:
$$ (1 - x)c_k + x c_{k+1} = \sum_{j=0}^{r+1} f\!\left(\frac{k + j}n\right) \big( (1 - x) b_{r,j}(x) + x\, b_{r,j-1}(x) \big) . $$
Pascal kuralı $\binom{r+1}{j} = \binom rj + \binom r{j-1}$ gereğince parantez içi $\big(\binom rj + \binom r{j-1}\big) x^j (1 - x)^{r+1-j} = b_{r+1,j}(x)$ olur. $n$. turdan sonra $k = 0$ için formül, $B_n f(x)$ tanımının kendisidir.
:::

::: lean prop:fs-de-casteljau
:::

Algoritma $n(n+1)/2$ adım sürer ve her adımda iki çarpma vardır. $x \in [0, 1]$ için her adım iki sayıyı onların ağırlıklı ortalamasıyla değiştirir, bu yüzden bütün ara değerler en küçük ve en büyük $f(k/n)$ değerleri arasında kalır ve büyük sayılar birbirini götürmez. Go sürümü @alg:bernstein algoritmasını satır satır izler.

```go file=examples/N1/bernstein/bernstein.go region=casteljau
b := make([]float64, len(c))
copy(b, c)
n := len(b) - 1
for r := 1; r <= n; r++ {
    for k := 0; k <= n-r; k++ {
        b[k] = (1-x)*b[k] + x*b[k+1] // weighted mean of two neighbours
    }
}
return b[0] // after n rounds one value is left: B_n f(x)
```

Testler sonucu @def:bernstein-polynomial içindeki toplamla karşılaştırır, 201 noktada $B_n x^2 - x^2 = x(1 - x)/n$ eşitliğini kontrol eder ve $|x - \tfrac12|$ için hatayı 2001 noktalık bir ızgarada ölçer. Test makinemizdeki çalıştırma şunu yazdırdı:

```text
    n        error         at x 1/sqrt(2pi n)
    5    0.1875000       0.5000    0.1784124
   20    0.0880985       0.5000    0.0892062
   80    0.0444639       0.5000    0.0446031
  320    0.0222841       0.5000    0.0223016
```

Hata $1/\sqrt{2\pi n}$ gibi davranır: yarıya indirmek için dereceyi 4 ile çarpın. @exr:fs-bernstein-lipschitz bu $f$ için $1/(2\sqrt n)$ sınırını ispatlar.

::: pitfall pit:fs-weierstrass-domain
Teorem kapalı ve sınırlı bir aralık ister. $(0, 1]$ üzerinde $1/x$ fonksiyonu süreklidir ama hiçbir polinom ona 1'den yakın değildir: bir $p$ polinomu $[0, 1]$ üzerinde bir $K$ sayısıyla sınırlıdır ve o zaman $0 < x < 1/(K + 1)$ için $1/x > K + 1$ olması $|1/x - p(x)| > 1$ verir. Ayrıca teorem tek bir kuvvet serisi vermez: farklı $n$ değerleri için $B_n f$ polinomlarının katsayıları farklıdır ve bunlar tek bir serinin kısmi toplamları değildir. Bölüm 15, kuvvet serilerinin toplamlarının çok daha küçük bir sınıf oluşturduğunu gösterir.
:::

::: check chk:fs-approximation
1. $f(x) = |x - \tfrac12|$ için $B_2 f$ ve $B_3 f$ değerlerini $x = \tfrac12$ noktasında hesaplayın.
2. @alg:bernstein algoritmasını $n = 2$, $(c_0, c_1, c_2) = (\tfrac12, 0, \tfrac12)$ ve $x = \tfrac12$ için elle çalıştırın.
3. @eq:fs-moments denklemini kullanarak $f(x) = 3 - 2x$ için $B_n f$ ifadesini bulun.
:::
