---
title: İntegral olarak logaritma
source: content/N1-calculus/11-fundamental-theorem-calculus/06-ftc-logarithm.md
source_hash: "4bd5ca6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuvvet kuralı, $n \ne -1$ olan her tam sayı $n$ için $x^n$ fonksiyonunun bir ters türevini verir: $x^{n+1}/(n+1)$ fonksiyonu. $n = -1$ için bu formül 0'a böler ve $x$'in hiçbir kuvvetinin türevi $1/x$ değildir. Yine de birinci biçim, $(0, \infty)$ üzerinde $1/t$ için bir ters türev verir. Bu kısımda onu yalnızca bu bölümün araçlarıyla inceleyeceğiz. $x > 0$ için şu fonksiyonu tanımlayalım:
$$ \ell(x) = \int_1^x \frac{dt}{t} , $$ {#eq:ftc-log}
$x < 1$ için @eq:ri-additivity-any-order yön kuralını kullanırız. @fig:ftc-log-area, $\ell(x)$ değerini bir alan olarak gösteriyor. $x > 1$ için bu, $1/t$ grafiğinin altında 1'den $x$'e kadar olan alandır. $0 < x < 1$ için ise $x$'ten 1'e kadar olan alanın negatifidir.

::: figure fig:ftc-log-area {fig=n1-ftc-log-area width=0.8}
$y = 1/t$ grafiğinin $[0.25, 4]$ üzerindeki çizimi. 1'den $x = 2.5$'e kadar olan bölgenin alanı $\ell(2.5) \approx 0.9163$'tür. $0.4$'ten 1'e kadar olan gri bölgenin alanı aynıdır, bu yüzden $\ell(0.4) \approx -0.9163$'tür. Bu eşitlik bir rastlantı değildir, çünkü $0.4 = 1/2.5$.
:::

## Logaritmanın kuralları

$\ell$ fonksiyonunun çarpımları toplamlara çevirdiğini ispatlayalım. İspat, eksenin bir uzatmasını kullanır. $t = a s$ dönüşümü $[1, b]$ aralığını $[a, ab]$ aralığına götürür. Her genişliği $a$ ile çarpar ve $1/t$ fonksiyonunun her yüksekliğini $a$'ya böler, bu yüzden her alanı korur. @fig:ftc-log-product bunu dikdörtgenlerle gösteriyor.

::: figure fig:ftc-log-product {fig=n1-log-product width=1}
(a) $1/t$ altında 1'den $b = 2$'ye kadar olan bölge ve 8 eşit parça için alt toplamın dikdörtgenleri. (b) $a = 1.5$'ten $ab = 3$'e kadar olan bölge ve 8 eşit parça için alt toplamın dikdörtgenleri. (b) içindeki her dikdörtgen, (a) içindeki bir dikdörtgenin görüntüsüdür: genişliği $1.5$ katına çıkmış, yüksekliği $1.5$'e bölünmüştür. Bu yüzden iki alt toplam eşittir, iki üst toplam ve iki alan da eşittir.
:::

::: proposition prop:ftc-log-properties (Logaritmanın kuralları)
@eq:ftc-log içindeki $\ell : (0, \infty) \to \mathbb{R}$ fonksiyonunun şu özellikleri vardır.

1. $\ell(1) = 0$ olur; $\ell$, $(0, \infty)$ üzerinde türevlenebilirdir ve $\ell'(x) = 1/x$ olur.
2. $\ell$ kesin artandır.
3. Her $a, b > 0$ için $\ell(ab) = \ell(a) + \ell(b)$.
4. Her $a > 0$ ve her tam sayı $n$ için $\ell(1/a) = -\ell(a)$ ve $\ell(a^n) = n \, \ell(a)$.
5. $\tfrac12 \le \ell(2) \le 1$ olur ve $\ell$, $(0, \infty)$ aralığını $\mathbb{R}$ üzerine eşler.
:::

::: proof
1. $\ell(1) = \int_1^1 dt/t = 0$. $x > 0$ olsun ve $0 < c < \min(1, x)$, $d > \max(1, x)$ alalım. $1/t$ fonksiyonu $[c, d]$ üzerinde süreklidir. $[c, d]$ üzerinde $\ell$, $c$ taban noktalı integral fonksiyonundan $\int_c^1 dt/t$ sabitini çıkarmakla elde edilir. Bu yüzden @cor:ftc-continuous, $\ell'(x) = 1/x$ sonucunu verir.
2. $0 < x < y$ olsun. $[x, y]$ üzerinde $1/t \ge 1/y$ olur, bu yüzden @eq:ri-integral-bounds, $\ell(y) - \ell(x) = \int_x^y dt/t \ge (y - x)/y > 0$ sonucunu verir.
3. $a > 0$ sabit olsun. Toplamsallıkla $\ell(ab) = \ell(a) + \int_a^{ab} dt/t$ olur. $(0, \infty)$ üzerinde $f(u) = 1/u$ fonksiyonuna $c = a$ ile uygulanan @cor:ftc-linear-substitution uzatması şunu verir:
$$ \int_1^b \frac{ds}{a s} = \frac1a \int_a^{ab} \frac{du}{u} . $$
$a$ ile çarparız: $\int_a^{ab} du/u = \int_1^b ds/s = \ell(b)$. Böylece $\ell(ab) = \ell(a) + \ell(b)$ olur.
4. Madde 3'ten $0 = \ell(1) = \ell(a \cdot \tfrac1a) = \ell(a) + \ell(1/a)$ bulunur. $n \ge 1$ için madde 3 ve tümevarım, $\ell(a^n) = \ell(a^{n-1}) + \ell(a) = n \, \ell(a)$ sonucunu verir ve $\ell(a^0) = \ell(1) = 0$'dır. $n < 0$ için $\ell(a^n) = -\ell(a^{-n}) = n \, \ell(a)$ olur.
5. $[1, 2]$ üzerinde $\tfrac12 \le 1/t \le 1$ olur, bu yüzden @eq:ri-integral-bounds ile $\tfrac12 \le \ell(2) \le 1$ bulunur. $y \in \mathbb{R}$ olsun ve $n \ge 2|y|$ olan bir tam sayı $n$ alalım. O zaman $\ell(2^n) = n \, \ell(2) \ge n/2 \ge y$ ve $\ell(2^{-n}) = -n \, \ell(2) \le -n/2 \le y$ olur. $\ell$ fonksiyonu $[2^{-n}, 2^n]$ üzerinde sürekli olduğundan ara değer teoremi (@thm:intermediate-value) bu aralıkta $\ell(x) = y$ olan bir $x$ verir.
:::

::: lean prop:ftc-log-properties
:::

Madde 3'ün ikinci bir ispatı türevleri kullanır. $h(x) = \ell(a x) - \ell(x)$ fonksiyonunun $(0, \infty)$ üzerindeki türevi, zincir kuralıyla $a \cdot \frac{1}{ax} - \frac1x = 0$ olur. Böylece $h$ sabittir (@prop:zero-derivative-constant) ve $h(x) = h(1) = \ell(a)$ olur. @exr:ftc-log-characterization bu fikri kullanarak önermedeki kuralların $\ell$ fonksiyonunu bir çarpan farkıyla belirlediğini gösterir.

Madde 2 ve 5'e göre $\ell$, $(0, \infty)$ aralığını $\mathbb{R}$ üzerine eşleyen kesin artan bir fonksiyondur. Bu yüzden $\ell(e) = 1$ olan tek bir $e$ sayısı vardır. $\ell(2) \le 1$ ve $\ell(4) = 2\ell(2) \ge 1$ olduğundan $e$ sayısı $[2, 4]$ aralığındadır. Bölüm 16, üstel fonksiyonu serisiyle, doğal logaritma $\ln$ fonksiyonunu da onun tersi olarak tanımlar. Sonra $\ln = \ell$ olduğunu ve $e = \exp(1) \approx 2.71828$ olduğunu ispatlar. O zamana kadar yalnızca bu kısmın ispatladığı özellikleri kullanırız.

## Toplamlarla değerler

$x > 1$ için $1/t$ fonksiyonu $[1, x]$ üzerinde azalır. $[1, x]$ aralığının, genişliği $h = (x - 1)/n$ olan $n$ eşit parçaya bölüntüsünü alalım. $k$'inci parçada infimum sağ uçtaki değerdir, supremum ise sol uçtaki değerdir. Program iki toplamı da tam rasyonel aritmetikle hesaplar.

```go file=examples/N1/logarithm/logarithm.go region=bounds
one := big.NewRat(1, 1)
h := new(big.Rat).Sub(x, one)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
t := new(big.Rat).Set(one) // the left end of the current piece
for k := 1; k <= n; k++ {
    upper.Add(upper, new(big.Rat).Inv(t)) // M_k = 1/x_{k-1}
    t.Add(t, h)
    lower.Add(lower, new(big.Rat).Inv(t)) // m_k = 1/x_k
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

Toplamlar @thm:monotone-integrable ispatındaki gibi teleskopiktir. Farkları şudur:
$$ U - L = h \Big( 1 - \frac1x \Big) = \frac{(x - 1)(1 - 1/x)}{n} . $$
$x = 2$ için fark $1/(2n)$'dir. Tablo, iki toplamı altı basamağa yuvarlanmış olarak veriyor.

| $n$ | alt toplam | üst toplam | fark |
|---:|---:|---:|---:|
| 10 | 0.668771 | 0.718771 | 0.05 |
| 100 | 0.690653 | 0.695653 | 0.005 |
| 1000 | 0.692897 | 0.693397 | 0.0005 |

Böylece $0.69289 < \ell(2) < 0.69340$ olur. Bölüm 16'daki $\ln 2$ değeri $0.693147$'dir ve bu aralıktadır. $x = 3$ ve $n = 2$ için toplamlar $\tfrac56$ ve $\tfrac32$, $n = 4$ için $\tfrac{19}{20}$ ve $\tfrac{77}{60}$'tır. Böylece $0.95 < \ell(3) < 1.284$ olur. $n = 8$ ile alt toplam $\tfrac15 + \tfrac16 + \dots + \tfrac1{12} \approx 1.0199$ olur, yani $\ell(3) > 1 = \ell(e)$ ve $e < 3$ bulunur.

$x = 2$ için $n$ parçalı alt toplam şudur:
$$ \sum_{k=1}^{n} \frac1n \cdot \frac{1}{1 + k/n} = \sum_{k=1}^{n} \frac{1}{n + k} = \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} . $$
Demek ki bu ters sayıların toplamları $\ell(2)$ değerine yakınsar. Bu, Bölüm 10'un $\int_0^1 dx/(1 + x)$ integralini bulduğu @ex:ri-limit-of-sum örneğidir. $d = 1$ ile @cor:ftc-linear-substitution kaydırmasına göre bu integral $\int_1^2 dt/t = \ell(2)$'dir.

::: check chk:ftc-logarithm
1. $\ell(12)$ değerini $\ell(2)$ ve $\ell(3)$ cinsinden, $\ell(\tfrac{8}{9})$ değerini de aynı şekilde yazın.
2. $x \in \mathbb{R}$ için $\frac{d}{dx} \ell(x^2 + 1)$ değerini bulun.
3. Tabloyu kullanarak $\ell(4)$ değerini içeren, uzunluğu en çok $0.002$ olan bir aralık verin.
:::
