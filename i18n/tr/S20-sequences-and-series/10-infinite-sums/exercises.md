---
title: Alıştırmalar
source: content/S20-sequences-and-series/10-infinite-sums/exercises.md
source_hash: "e54a1e5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:inf-first-sums {level=1}
Her serinin $S_1, S_2, S_3, S_4$ kısmi toplamlarını yazın. Hangilerinin bir sayının yakınında yerleşiyor gibi göründüğünü söyleyin. (a) $\frac1{10} + \frac1{100} + \frac1{1000} + \dots$ (b) $1 + 2 + 3 + 4 + \dots$ (c) $1 - 2 + 3 - 4 + \dots$
:::

::: exercise exr:inf-tolerance {level=1}
$\frac12 + \frac14 + \frac18 + \dots$ serisi için, $\varepsilon = 0.1$, $\varepsilon = 0.01$ ve $\varepsilon = 0.0001$ hata payları için @def:inf-sum tanımında işe yarayan en küçük $N$ değerini bulun.
:::

::: exercise exr:inf-decimals {level=1}
$0.555\dots$ ve $0.1212\dots$ ondalık gösterimlerini seri olarak yazın. Kısmi toplamlar için @thm:gsm-sum teoremini kullanın ve her ondalık gösterimi bir kesir olarak yazın.
:::

::: exercise exr:inf-use-rules {level=1}
@prop:inf-rules ile her serinin toplamını bulun. (a) $\sum_{k=1}^{\infty} \frac7{2^k}$ (b) $\sum_{k=1}^{\infty} \frac4{k(k + 1)}$ (c) $\sum_{k=1}^{\infty} \left(\frac1{2^k} - \frac1{k(k + 1)}\right)$
:::

::: exercise exr:inf-which-test {level=1}
Her seri için @thm:inf-term-test teoreminin size ne söylediğini belirtin. (a) $\sum_{k=1}^{\infty} \frac{k + 1}{k}$ (b) $\sum_{k=1}^{\infty} (-1)^k \cdot 3$ (c) $\sum_{k=1}^{\infty} \frac1{k + 5}$
:::

::: exercise exr:inf-down {level=1}
$10 + 7 + 4 + 1 - 2 - \dots$ serisinin kısmi toplamlarının her sayının altına indiğini gösterin. Seri ıraksak mıdır?
:::

::: exercise exr:inf-hare {level=2}
Bir tavşan $8$ m/s hızla, bir kaplumbağa $0.8$ m/s hızla koşuyor. Kaplumbağa $72$ m önden başlıyor. Zenon'un kovalamacasının ilk üç aşamasının sürelerini yazın, toplam süreyi bir serinin toplamı olarak bulun ve bir denklemle kontrol edin.
:::

::: exercise exr:inf-odd-pairs {level=2}
Bölüm 8, @ex:dmn-guess örneğinde $\sum_{k=1}^{n} \frac1{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$ eşitliğini ispatladı. Sonsuz serinin toplamını bulun ve $\varepsilon = 0.01$ hata payı için en küçük $N$ değerini bulun.
:::

::: exercise exr:inf-gap-two {level=2}
$\frac2{k(k + 2)} = \frac1k - \frac1{k + 2}$ eşitliğini gösterin. $\sum_{k=1}^{\infty} \frac2{k(k + 2)}$ serisinin kısmi toplamlarını ve serinin toplamını bulun.
:::

::: exercise exr:inf-three-factors {level=2}
$\frac1{k(k + 1)(k + 2)} = \frac12\left(\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)}\right)$ eşitliğini gösterin ve $\sum_{k=1}^{\infty} \frac1{k(k + 1)(k + 2)}$ serisinin toplamını bulun.
:::

::: exercise exr:inf-upper {level=2}
$\frac12 + \frac13$ terimlerini, sonra $\frac14 + \dots + \frac17$ terimlerini ve böyle devam ederek gruplayın. Her $m \ge 0$ için $H_{2^{m+1} - 1} \le m + 1$ olduğunu tümevarımla ispatlayın ve $H_{2^m} \le 1 + m$ sonucuna varın.
:::

::: exercise exr:inf-doubling {level=2}
Tom şöyle yazıyor: “$S = 1 + 2 + 4 + 8 + \dots$ olsun. O zaman $S = 1 + 2(1 + 2 + 4 + \dots) = 1 + 2S$ olur, yani $S = -1$.” Hatayı bulun ve serinin bir toplamı olup olmadığına karar verin.
:::

::: exercise exr:inf-odd-harmonic {level=2}
$1 + \frac13 + \frac15 + \frac17 + \dots$ serisinin ıraksak olduğunu gösterin. Terimlerini $\frac1{2k}$ ile karşılaştırın ve @prop:inf-rules önermesini kullanın.
:::

::: exercise exr:inf-decide {level=2}
Her serinin bir toplamı olup olmadığına karar verin ve bir gerekçe verin. (a) $\sum_{k=1}^{\infty} \frac1{k \cdot 2^k}$ (b) $\sum_{k=1}^{\infty} \frac1{2k + 1}$ (c) $\sum_{k=1}^{\infty} \frac{k}{k^2 + 1}$ (d) $\sum_{k=1}^{\infty} \frac{k}{k + 1000}$
:::

::: exercise exr:inf-root-sum {level=3}
Her $n \ge 1$ için $\frac1{\sqrt1} + \frac1{\sqrt2} + \dots + \frac1{\sqrt n} \ge \sqrt n$ olduğunu gösterin. Bunu kullanarak, harmonik seriyi kullanmadan $\sum \frac1{\sqrt k}$ serisinin ıraksak olduğunu yeniden ispatlayın.
:::

::: exercise exr:inf-five-thirds {level=3}
$k \ge 2$ için $\frac1{k^2} < \frac1{k - \frac12} - \frac1{k + \frac12}$ olduğunu gösterin. $\sum \frac1{k^2}$ serisinin her kısmi toplamının $\frac53$'ten küçük olduğunu ispatlayın ve $\frac{\pi^2}{6}$ ile karşılaştırın.
:::

::: exercise exr:inf-squares-of-terms {level=3}
Her $k$ için $a_k \ge 0$ olsun ve $\sum a_k$ serisinin bir toplamı olsun. $\sum a_k^2$ serisinin de bir toplamı olduğunu ispatlayın.
:::

## Konuşalım

1. Zenon, bir koşucunun sonsuz sayıda işi tamamlaması gerektiğini söyledi. $\frac12 + \frac14 + \dots = 1$ toplamı ona bir cevap verir mi? Sorusunun hangi kısmı sayılarla, hangi kısmı zaman ve hareketle ilgilidir?
2. Bazı öğrenciler $0.999\dots$ sayısının 1'den küçük olması gerektiğini düşünür. Onlara, kısmi toplamlarla, ikisinin neden eşit olduğunu açıklayın.
