---
title: Alıştırmalar
source: content/N1-calculus/02-sequences/exercises.md
source_hash: "b4c46154"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:seq-rational-limits {level=1}
Her limiti @thm:limit-algebra ile bulun. Önce pay ve paydayı $n$'nin en büyük kuvvetine bölün.

1. $\dfrac{3n^2 - n}{2n^2 + 5}$.
2. $\dfrac{n + 1}{n^2 + 1}$.
3. $\dfrac{2n - \sqrt{n}}{n + 3}$.
4. $\dfrac{(1 - 2n)^3}{n^3 + n}$.
:::

::: exercise exr:seq-epsilon-proofs {level=1}
Her limiti @def:sequence-limit kullanarak ispatlayın. Sonra $\varepsilon = 0.01$ için işe yarayan en küçük $N$'yi bulun.

1. $\dfrac{2n + 3}{n} \to 2$.
2. $\dfrac{n^2 - 1}{n^2 + 1} \to 1$.
3. $\dfrac{1}{n + \sqrt{n}} \to 0$.
:::

::: exercise exr:seq-negation {level=1}
1. $(a_n)$ dizisinin $L$'ye yakınsamamasının ne demek olduğunu niceleyicilerle eksiksiz yazın.
2. Yazdığınız önermeyi kullanarak $1/n$ dizisinin $0.1$'e yakınsamadığını gösterin. $\varepsilon$ değerini verin ve hiçbir $N$'nin işe yaramadığını açıklayın.
3. $5, 5, 5, \dots$ sabit dizisinin $5.01$'e yakınsamadığını gösterin.
:::

::: exercise exr:seq-standard-limits {level=1}
Her limiti @sec:seq-standard-limits içindeki sonuçlarla ve @thm:limit-algebra ile bulun.

1. $0.99^n \, n^5$.
2. $\sqrt[n]{5}$ ve $\sqrt[n]{n^2}$.
3. $\dfrac{n^3 + 2^n}{3^n}$.
4. $\dfrac{2^n + n}{2^n - n}$.
:::

::: exercise exr:seq-cesaro {level=2}
$a_n \to L$ olsun ve $s_n = (a_1 + a_2 + \dots + a_n)/n$ ilk $n$ terimin aritmetik ortalaması olsun.

1. $s_n \to L$ olduğunu ispatlayın. Toplamı, ondan sonra $\lvert a_k - L \rvert < \varepsilon/2$ sağlanan bir $K$ indisinde ikiye ayırın.
2. $a_n = (-1)^n$ ile $(a_n)$ ıraksarken $(s_n)$ dizisinin yakınsayabileceğini gösterin.
:::

::: exercise exr:seq-abs-limit {level=2}
1. $a_n \to L$ ise $\lvert a_n \rvert \to \lvert L \rvert$ olduğunu ispatlayın. $\big\lvert \lvert x \rvert - \lvert y \rvert \big\rvert \le \lvert x - y \rvert$ eşitsizliğini kullanın.
2. Karşıtının yanlış olduğunu gösterin.
3. $\lvert a_n \rvert \to 0$ ise $a_n \to 0$ olduğunu ispatlayın.
:::

::: exercise exr:seq-root-limit {level=2}
Her $n$ için $a_n \ge 0$ ve $a_n \to a$ olsun. $\sqrt{a_n} \to \sqrt{a}$ olduğunu ispatlayın. $a > 0$ ve $a = 0$ durumlarını ayrı ayrı ele alın. İlk durumda $\sqrt{x} - \sqrt{y} = (x - y)/(\sqrt{x} + \sqrt{y})$ eşitliğini kullanın.
:::

::: exercise exr:seq-sqrt-difference {level=2}
1. $\sqrt{n + 1} - \sqrt{n} \to 0$ olduğunu ispatlayın.
2. $\lim (\sqrt{n^2 + n} - n)$ değerini bulun. Önce $n = 100$ için terimi hesaplayın ve tahmin edin.
3. İkisi de $\infty - \infty$ biçiminde olduğu hâlde bu iki maddenin neden birbiriyle çelişmediğini açıklayın.
:::

::: exercise exr:seq-squeeze-roots {level=2}
1. $\sqrt[n]{2^n + 3^n} \to 3$ olduğunu ispatlayın. $3 \le a_n \le 3 \sqrt[n]{c}$ biçiminde sınırlar bulun.
2. $\sqrt[n]{n^2 + 5} \to 1$ olduğunu ispatlayın.
3. $n = 1, 5, 20$ için $\sqrt[n]{2^n + 3^n}$ değerini dört ondalık basamakla hesaplayın.
:::

::: exercise exr:seq-index-compute {level=2 compute=true}
$d_n = 1 + (-1)^n \, 10/n^2$ olsun, böylece $d_n \to 1$ olur.

1. $\varepsilon = 1/10$, $1/100$ ve $1/1000$ için, her $n \ge N$ için $\lvert d_n - 1 \rvert < \varepsilon$ olmasını sağlayan en küçük $N$'yi elle bulun.
2. $d_n$'yi `Seq` türünde bir fonksiyon olarak yazın ve cevaplarınızı @sec:seq-limit-definition içindeki `Index` ile, `max` değerini $100\,000$ alarak kontrol edin.
3. `max` değeri 20 iken `Index`, $\varepsilon = 1/1000$ için ne döndürür? Bu, $d_n$'nin ıraksadığını neden göstermez?
:::

::: exercise exr:seq-even-odd {level=2}
$k \to \infty$ iken $a_{2k} \to L$ ve $a_{2k+1} \to L$ olsun. $a_n \to L$ olduğunu ispatlayın. Sonra $a_{2k}$ ve $a_{2k+1}$ yakınsadığı hâlde $(a_n)$ dizisinin ıraksadığı bir örnek verin.
:::

::: exercise exr:seq-infinity-rules {level=2}
1. $(n^2 - 3n)/(n + 1) \to \infty$ olduğunu @def:tends-to-infinity kullanarak ispatlayın.
2. $2^n/n^2 \to \infty$ olduğunu @prop:seq-power-over-exp ve @prop:seq-reciprocal-infinity ile ispatlayın.
3. $a_n \to \infty$ ve $b_n \to \infty$ iken $a_n / b_n$ oranının sırasıyla 0'a yakınsadığı, 5'e yakınsadığı ve sonsuza ıraksadığı diziler verin.
:::

::: exercise exr:seq-nth-root-amgm {level=3}
Aritmetik ve geometrik ortalamalar eşitsizliği, $x_1, \dots, x_n \ge 0$ için $\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$ olduğunu söyler. Bu eşitsizliği $\sqrt{n}, \sqrt{n}, 1, 1, \dots, 1$ biçimindeki $n$ sayıya uygulayarak şunu ispatlayın:
$$ 1 \le \sqrt[n]{n} < 1 + \frac{2}{\sqrt{n}} \qquad (n \ge 2) . $$
Buradan @prop:seq-nth-root-n sonucunu yeniden çıkarın. Bu sınırı $n = 100$ için $1 + \sqrt{2/(n - 1)}$ sınırıyla karşılaştırın.
:::

::: exercise exr:seq-golden-ratio {level=3}
$a_1 = 1$, $a_{n+1} = 1 + 1/a_n$ ve $\varphi = (1 + \sqrt{5})/2$ olsun; böylece $\varphi = 1 + 1/\varphi$ olur.

1. $a_1$'den $a_6$'ya kadar olan terimleri hesaplayın ve $\varphi \approx 1.618034$ ile karşılaştırın. Kesirlerde hangi sayılar görünüyor?
2. Her $n$ için $a_n \ge 1$ olduğunu ispatlayın.
3. $\lvert a_{n+1} - \varphi \rvert \le \lvert a_n - \varphi \rvert / \varphi$ olduğunu ispatlayın ve buradan $\lvert a_n - \varphi \rvert \le \varphi^{-(n-1)}$ sonucunu çıkarın.
4. $a_n \to \varphi$ olduğu sonucuna varın.
:::

::: exercise exr:seq-ratio-limit {level=3}
Her $n$ için $a_n > 0$ olsun ve $q < 1$ olmak üzere $a_{n+1}/a_n \to q$ olsun. $a_n \to 0$ olduğunu ispatlayın. Sonucu kullanarak $n^5/2^n$ ve $10^n/n!$ dizilerinin limitlerini bulun. $a_n = 1/n$ ve $a_n = n$ ile $q = 1$ durumunun hiçbir sonuç vermediğini gösterin.
:::

::: exercise exr:seq-root-ratio {level=3}
Her $n$ için $a_n > 0$ olsun ve $q > 0$ olmak üzere $a_{n+1}/a_n \to q$ olsun. $\sqrt[n]{a_n} \to q$ olduğunu ispatlayın. Sonucu kullanarak $\lim \sqrt[n]{n}$ değerini bir kez daha ve $\lim \sqrt[n]{\binom{2n}{n}}$ değerini bulun.
:::

::: exercise exr:seq-sine-iteration {level=4 source=polya1972}
$0 < a_1 < \pi$ ve $a_{n+1} = \sin a_n$ olsun. $a_n \to 0$ ve $\sqrt{n} \, a_n \to \sqrt{3}$ olduğunu ispatlayın. Bu problem Pólya ile Szegő'nün problem derlemesinde yer alır [@polya1972, Birinci Kesim]. $x > 0$ için $\sin x < x$ eşitsizliğini ve $x > 0$ için $\lvert \sin x - x + x^3/6 \rvert \le x^5/120$ sınırını kullanabilirsiniz.
:::

## Konuşalım

- “Her $\varepsilon$ için” ile “öyle bir $N$ vardır ki” ifadelerinin sırasının neden önemli olduğunu bir arkadaşınıza açıklayın. Gündelik hayattan, bu iki ifadenin yeri değişince anlamı değişen bir cümle bulun.
- @sec:seq-limit-definition içindeki oyunu bir arkadaşınızla $(3n + 1)/(n + 2)$ dizisi için oynayın. Biri $\varepsilon$ seçsin, öbürü bir $N$ ve bir gerekçeyle cevap versin.
- Bir bilgisayarın bir dizinin yakınsadığını ispatlayıp ispatlayamayacağını tartışın. `Index` neyi gösterir, neyi açık bırakır?
- $\sqrt[n]{n} \to 1$ olduğunu gösteren iki ispatı, yani binom teoremiyle ve ortalamalar eşitsizliğiyle yapılanı karşılaştırın. Hangi sınır daha iyi, hangi ispatı hatırlamak daha kolay?
- Küçük bir proje: Grabiner'in $\varepsilon$ ve $\delta$ dilinin kökenleri üzerine yazdığı makalenin ilk sayfalarını okuyun [@grabiner1983]. Cauchy'nin ne yazdığı ve Weierstrass'ın neyi eklediği üzerine yarım sayfa yazın.
