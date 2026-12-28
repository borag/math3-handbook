---
title: Monoton diziler
source: content/N1-calculus/03-completeness/01-cpl-monotone.md
source_hash: "81d09d02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yalnızca tek yönde ilerleyen bir dizi salınım yapamaz. Bir tavanın altında da kalıyorsa, en alçak tavana, yani supremumuna doğru gitmekten başka yapabileceği bir şey yoktur. Bu kısım bu resmi bir teoreme dönüştürür.

::: definition def:monotone-sequence (Monoton dizi)
Her $n$ için $a_n \le a_{n+1}$ ise $(a_n)$ dizisi **artan** (increasing) dizidir. Her $n$ için $a_n \ge a_{n+1}$ ise **azalan** (decreasing) dizidir. Dizi artan ya da azalan ise **monoton** (monotone) dizidir. Eşitsizlikler kesin ise kesin artan ve kesin azalan deriz.
:::

::: lean def:monotone-sequence
:::

Bazı kitaplar, bizim artan dediğimiz diziye “azalmayan” der. Sabit bir dizi hem artan hem azalandır. $1/n$ dizisi kesin azalan, $2n/(n + 1)$ dizisi kesin artan, $(-1)^n$ dizisi ise monoton değildir.

## Monoton yakınsaklık teoremi

::: theorem thm:monotone-convergence (Monoton yakınsaklık teoremi)
1. Üstten sınırlı artan bir dizi yakınsar ve limiti $\sup \{ a_n : n \ge 1 \}$ olur.
2. Alttan sınırlı azalan bir dizi yakınsar ve limiti $\inf \{ a_n : n \ge 1 \}$ olur.
:::

::: proof
1. $A = \{ a_n : n \ge 1 \}$ kümesi boş değildir ve üstten sınırlıdır. Bu yüzden tamlık aksiyomuna (@def:reals-complete-field) göre bir $s$ supremumu vardır. $\varepsilon > 0$ olsun. $s - \varepsilon$ sayısı $A$ için bir üst sınır değildir, dolayısıyla bir $N$ için $a_N > s - \varepsilon$ olur. $n \ge N$ için dizi artar ve $s$ bir üst sınırdır, bu yüzden şu sağlanır:
$$ s - \varepsilon < a_N \le a_n \le s . $$
Böylece her $n \ge N$ için $\lvert a_n - s \rvert < \varepsilon$ olur ve $a_n \to s$.
2. $(-a_n)$ dizisi artandır ve $-\inf A$ ile üstten sınırlıdır. Madde 1'e göre bu dizi $\sup(-A) = -\inf A$ değerine yakınsar. Bu yüzden @thm:limit-algebra gereğince $a_n \to \inf A$ olur.
:::

::: lean thm:monotone-convergence
:::

İspat, @fig:cpl-monotone-bounded içindeki resmin sözle anlatımıdır. $N$ indisi, supremumun yaklaşım özelliğinden (@prop:reals-sup-approx) gelir. Monotonluk da sınırı $a_N$ teriminden sonraki bütün terimlere taşır.

Teorem $\mathbb{Q}$ içinde geçerli değildir. $\sqrt{2}$ sayısının $1, 1.4, 1.41, 1.414, \dots$ ondalık kesmeleri rasyoneldir, artar ve 2'nin altında kalır, ama hiçbir rasyonel sayı bunların limiti değildir. Demek ki teorem, tamlığın bir biçimidir. @exr:cpl-mct-implies-complete alıştırması, Arşimet özelliği varsayıldığında bu teoremin tamlık aksiyomuna denk olduğunu gösterir.

::: corollary cor:cpl-monotone-infinity (Sınırlı olmayan monoton diziler)
Üstten sınırlı olmayan artan bir dizi sonsuza ıraksar. Dolayısıyla monoton bir dizi ancak ve ancak sınırlı ise yakınsar.
:::

::: proof
$M$ verilsin. $M$ bir üst sınır olmadığından bir $N$ için $a_N > M$ olur ve o zaman her $n \ge N$ için $a_n \ge a_N > M$ olur. İkinci iddia, @prop:convergent-bounded ve onun azalan diziler için simetriğiyle elde edilir.
:::

::: lean cor:cpl-monotone-infinity
:::

## Özyinelemeyle verilen diziler

Monoton yakınsaklık, $a_{n+1} = f(a_n)$ biçimindeki bir özyineleme için standart araçtır. Plan üç adımlıdır: tümevarımla bir sınır ispatlayın, tümevarımla monotonluğu ispatlayın ve limiti $L = f(L)$ denkleminden bulun.

::: example ex:cpl-sqrt-recursion (İç içe bir karekök)
$a_1 = 1$ ve $a_{n+1} = \sqrt{2 + a_n}$ olsun. Terimler $1, 1.7321, 1.9319, 1.9829, 1.9957, \dots$ olur.

1. Sınır. $0 < a_n < 2$ ise $2 < 2 + a_n < 4$ olur, yani $0 < a_{n+1} < 2$. Tümevarımla her $n$ için $0 < a_n < 2$ olur.
2. Monotonluk. $a_{n+1}^2 - a_n^2 = 2 + a_n - a_n^2 = (2 - a_n)(1 + a_n) > 0$, dolayısıyla $a_{n+1} > a_n$.
3. Limit. @thm:monotone-convergence gereğince dizinin bir $L$ limiti vardır ve @prop:limit-preserves-le gereğince $1 \le L \le 2$ olur. Kaydırılmış $(a_{n+1})$ dizisinin limiti aynıdır. Bu yüzden limitlerin cebiri $a_{n+1}^2 = 2 + a_n$ eşitliğine uygulanınca $L^2 = 2 + L$ verir. Bu denklemin kökleri $2$ ve $-1$'dir, dolayısıyla $L = 2$.
:::

::: pitfall pit:cpl-limit-first (Önce limitin var olduğunu ispatlayın)
$L = f(L)$ denklemi yalnızca, bir limit varsa bunun ne olması gerektiğini söyler. $a_1 = 1$ ve $a_{n+1} = 2 a_n$ için $L = 2L$ denklemi $L = 0$ verir, ama $a_n = 2^{n-1} \to \infty$. Adım 3 ancak adım 1 ve 2'den sonra geçerlidir.
:::

## Heron yinelemesi

İskenderiyeli Heron, birinci yüzyılda karekökleri şu kuralla hesapladı [@heath1921]. $\sqrt{c}$ değerini bulmak için bir $x > 0$ tahminiyle başlayın. $x$ çok büyükse $c/x$ çok küçüktür, tersi de doğrudur, çünkü çarpımları $c$'dir. Bu yüzden sonraki tahmin olarak ikisinin ortalamasını alın:
$$ x_{n+1} = \frac{1}{2} \Bigl( x_n + \frac{c}{x_n} \Bigr) . $$ {#eq:cpl-heron}
Her tahmin, alanı $c$ olan bir dikdörtgenin kenarıdır ve sonraki dikdörtgen kareye daha yakındır. @fig:cpl-heron-iteration, $c = 2$ ve $x_1 = 2$ için iki resmi de gösteriyor.

::: figure fig:cpl-heron-iteration {fig=n1-heron-iteration width=1}
$x_1 = 2$ ile başlayan, $\sqrt{2}$ için Heron yinelemesi. (a) $x_n$ terimleri (dolu noktalar) $\sqrt{2}$'ye doğru düşer, $2/x_n$ sayıları (boş noktalar) ona doğru yükselir. Bu ölçekte $n = 3$'ten itibaren iki nokta üst üste biner. (b) Kenarları $x_n$ ve $2/x_n$ olan, alanı 2 olan dikdörtgenler: $2 \times 1$, sonra $\tfrac32 \times \tfrac43$, sonra kareye yakın olan $\tfrac{17}{12} \times \tfrac{24}{17}$.
:::

::: proposition prop:cpl-heron (Heron yinelemesi yakınsar)
$c > 0$, $x_1 > 0$ olsun ve $x_{n+1}$ terimlerini @eq:cpl-heron ile tanımlayın. O zaman $n \ge 2$ için $x_n \ge \sqrt{c}$ olur, dizi $n = 2$'den itibaren azalır ve $x_n \to \sqrt{c}$ olur. Ayrıca şu eşitlik sağlanır:
$$ x_{n+1} - \sqrt{c} = \frac{(x_n - \sqrt{c})^2}{2 x_n} . $$ {#eq:cpl-heron-error}
:::

::: proof
Tümevarımla bütün terimler pozitiftir. Kareyi açın:
$$ x_{n+1}^2 - c = \frac{1}{4} \Bigl( x_n^2 + 2c + \frac{c^2}{x_n^2} \Bigr) - c = \frac{1}{4} \Bigl( x_n - \frac{c}{x_n} \Bigr)^2 \ge 0 . $$
Demek ki $n \ge 2$ için $x_n^2 \ge c$. O zaman $c/x_n \le x_n$ olur ve bu iki sayının ortalaması olan $x_{n+1}$, $x_n$'den büyük değildir. Dizi $n = 2$'den itibaren azalır ve 0 ile alttan sınırlıdır, bu yüzden @thm:monotone-convergence gereğince bir $L$ limiti vardır. $x_n^2 \ge c$ eşitsizliğinden $L^2 \ge c$ çıkar, yani $L > 0$. Limitlerin cebiri, $2 x_n x_{n+1} = x_n^2 + c$ eşitliğine uygulanınca $2L^2 = L^2 + c$ verir. Böylece $L^2 = c$ ve $L = \sqrt{c}$ olur. @eq:cpl-heron-error için $2 x_n (x_{n+1} - \sqrt{c}) = x_n^2 + c - 2 x_n \sqrt{c} = (x_n - \sqrt{c})^2$.
:::

::: lean prop:cpl-heron
:::

@eq:cpl-heron-error gereğince hatanın her adımda, $1/(2x_n) \approx 0.35$ çarpanı farkıyla, karesi alınır. Uygulamada doğru basamak sayısı her adımda iki katına çıkar. $c = 2$ ve $x_1 = 2$ için:

| $n$ | $x_n$ | Ondalık olarak $x_n$ | $x_n^2 - 2$ |
| --- | --- | --- | --- |
| 1 | $2$ | $2$ | $2$ |
| 2 | $3/2$ | $1.5$ | $1/4$ |
| 3 | $17/12$ | $1.41667$ | $1/144$ |
| 4 | $577/408$ | $1.4142157$ | $1/166464$ |
| 5 | $665857/470832$ | $1.41421356237469$ | yaklaşık $4.5 \times 10^{-12}$ |

$n = 2$'den itibaren her $x_n = p/q$ için $p^2 - 2q^2 = 1$ olur, dolayısıyla $x_n^2 - 2 = 1/q^2$. Her terim rasyoneldir, limit ise değildir. Bu, Bölüm 1'deki boşluğun bir kez daha karşımıza çıkmasıdır: yineleme $\mathbb{Q}$ içinde yaşar ve ona bir limit veren şey yalnızca $\mathbb{R}$'nin tamlığıdır.

::: algorithm alg:cpl-heron (Heron yinelemesi)
1. girdi: $c > 0$, bir başlangıç değeri $x > 0$ ve bir adım sayısı $n$
2. $n$ kez tekrarlayın
3. | $x = (x + c/x)/2$ olsun
4. $x$'i döndürün
:::

Aşağıdaki Go fonksiyonu, @alg:cpl-heron içindeki adımları `math/big` ile kesin rasyonel sayılar üzerinde çalıştırır ve bütün terimleri saklar. $c = 2$ ve $x_1 = 2$ için tablodaki kesirleri döndürür ve testler her biri için $x_n^2 - 2 = 1/q^2$ eşitliğini kontrol eder. Kesirler hızla büyür: $x_n$ teriminin paydası, $x_{n-1}$ teriminin paydasının yaklaşık iki katı kadar basamağa sahiptir. Bu yüzden kesin aritmetik birkaç adım için iyidir, ondan sonra kayan noktalı aritmetik devralır.

```go file=examples/N1/heron/heron.go region=heron
x := new(big.Rat).Set(x1)
out := []*big.Rat{x}
for k := 0; k < n; k++ {
    q := new(big.Rat).Quo(c, x) // c/x lies on the other side of the root
    next := new(big.Rat).Add(x, q)
    next.Quo(next, two) // the mean of x and c/x
    out = append(out, next)
    x = next
}
return out
```

::: check chk:cpl-monotone
1. $a_n = n/(n^2 + 1)$ dizisi monoton mudur? Cevabınızı ispatlayın.
2. $c = 3$ için, $x_1 = 2$ ile başlayarak Heron yinelemesinin ilk üç terimini hesaplayın.
3. $a_1 = 3$ ve $a_{n+1} = (a_n + 4)/2$ olsun. $(a_n)$ dizisinin yakınsadığını gösterin ve limitini bulun.
:::
