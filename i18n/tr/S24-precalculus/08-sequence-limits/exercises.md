---
title: Alıştırmalar
source: content/S24-precalculus/08-sequence-limits/exercises.md
source_hash: "d3359dfc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sql-terms {level=1}
Her dizinin ilk beş terimini yazın, noktalarını çizin ve bir limiti olup olmadığını söyleyin: (a) $a_n = \frac{n - 1}{n + 1}$; (b) $b_n = (-2)^n$; (c) $c_n = \cos(n\pi)$; (d) $d_n = \frac{n + (-1)^n}{n}$.
:::

::: exercise exr:sql-find-n {level=1}
$a_n = \frac{n + 2}{n}$ olsun. $|a_n - 1|$ değerini hesaplayın, her $n \ge N$ için $|a_n - 1| < 0.01$ olacak şekilde en küçük $N$ sayısını bulun ve $a_n \to 1$ olduğunu ispatlayın.
:::

::: exercise exr:sql-rational {level=1}
Limitleri bulun ya da neden limit olmadığını söyleyin: (a) $\frac{7n - 2}{3n + 4}$; (b) $\frac{n^2 + 1}{2n^3 - n}$; (c) $\frac{(2n + 1)^2}{n^2 + 5}$; (d) $\frac{n^3}{n^2 + 1}$.
:::

::: exercise exr:sql-cobweb-draw {level=1}
$x_{n+1} = \frac{x_n}{2} + 1$ dizisinin örümcek ağını $x_0 = 0$ ve $x_0 = 4$ için çizin ve her birinin ilk beş terimini yazın. İkisi de hangi sayıya yaklaşıyor? $x_n - 2$ farkının her adımda yarıya indiğini gösterin ve $x_n \to 2$ olduğu sonucuna varın.
:::

::: exercise exr:sql-heron5 {level=1}
$x_0 = 2$ ile başlayarak Heron kuralı $x_{n+1} = \frac12\left(x_n + \frac{5}{x_n}\right)$ ile $x_1$, $x_2$ ve $x_3$ değerlerini hesaplayın. Her biri $\sqrt5 = 2.236\,067\,977\ldots$ sayısının kaç ondalık basamağını doğru veriyor?
:::

::: exercise exr:sql-sign {level=2}
Her $n$ için $a_n \ge 0$ olsun ve $a_n \to L$ olsun. $L \ge 0$ olduğunu ispatlayın. $L < 0$ ise $\varepsilon = -L$ toleransını kullanın. Sonra şunu çıkarın: her $n$ için $a_n \le b_n$, $a_n \to A$ ve $b_n \to B$ ise $A \le B$ olur. Her $n$ için $a_n < b_n$ olmasının $A < B$ sonucunu vermediğini bir örnekle gösterin.
:::

::: exercise exr:sql-squeeze-use {level=2}
Sıkıştırma kuralını kullanarak limitleri bulun: (a) $\frac{2 + \sin n}{n^2}$; (b) $\frac{(-1)^n}{\sqrt{n}}$; (c) $\frac{n + \cos n}{n}$; (d) $\frac{\lfloor 10n/3 \rfloor}{n}$. Burada $\lfloor x \rfloor$, $x$'ten büyük olmayan en büyük tam sayıdır.
:::

::: exercise exr:sql-conjugate {level=2}
$\sqrt{n^2 + n} - n \to \frac12$ olduğunu gösterin. $\sqrt{n^2 + n} + n$ ile çarpıp bölün, sonra pay ve paydayı $n$'ye bölün. “$\sqrt{n^2 + n}$ ve $n$ ikisi de yaklaşık $n$'dir, o hâlde farkları 0'a yakınsar” diye düşünmek neden yanlıştır?
:::

::: exercise exr:sql-infinity {level=2}
$n^2 - 3n \to \infty$ olduğunu tanımdan ispatlayın. Sonra $\frac{n^2 + 1}{n + 1}$ ifadesini $n - 1 + \frac{2}{n + 1}$ biçiminde yazarak $\frac{n^2 + 1}{n + 1} \to \infty$ olduğunu gösterin.
:::

::: exercise exr:sql-geometric {level=2}
$|r| < 1$ olsun ve $S_n = a + ar + \dots + ar^{n-1} = \frac{a(1 - r^n)}{1 - r}$ olsun. $r^n \to 0$ olduğunu ve @thm:sql-rules teoremini kullanarak $S_n \to \frac{a}{1 - r}$ olduğunu ispatlayın. Bu, S20'deki @thm:igs-sum teoreminin kurallarla yeniden ispatıdır.
:::

::: exercise exr:sql-compare {level=2}
(a) Büyüme hızına göre sıralayın: $n^3$, $3^n$, $n!$, $\sqrt{n}$, $\log_2 n$, $1.5^n$, $n^n$. (b) $\frac{2^n}{n^5}$, $\frac{10^n}{n!}$ ve $\frac{n^2 \cdot 2^n}{3^n}$ ifadelerinin limitlerini bulun.
:::

::: exercise exr:sql-nth-root {level=3}
$n^{1/n} \to 1$ olduğunu ispatlayın. $n^{1/n} = 1 + d_n$ yazın ($d_n \ge 0$) ve $(1 + d_n)^n$ için [[binomial-theorem-school|binom teoremi]]nin tek bir terimini tutarak $n \ge 2$ için $n \ge \frac{n(n - 1)}{2}\,d_n^2$ olduğunu gösterin.
:::

::: exercise exr:sql-nested {level=3}
$x_1 = 1$ ve $x_{n+1} = \sqrt{2 + x_n}$ olsun. Her $n$ için $1 \le x_n < x_{n+1} < 2$ olduğunu tümevarımla ispatlayın. Limiti bulmak için @thm:sql-monotone teoremini ve @ex:sql-fixed örneğini kullanın. $x_1 = 3$ olursa ne değişir?
:::

::: exercise exr:sql-e-squared {level=3}
@prop:sql-e-limit önermesini ve kuralları kullanarak $\left(1 + \frac1n\right)^{2n}$ ve $\left(1 + \frac{1}{2n}\right)^{n}$ ifadelerinin limitlerini bulun. İkincisi için önce $a_n = \left(1 + \frac1n\right)^n$ olmak üzere $a_{2n} \to e$ olduğunu gösterin.
:::

::: exercise exr:sql-fibonacci {level=3}
$F_n$, [[fibonacci-sequence|Fibonacci sayıları]] olsun ve $r_n = \frac{F_{n+1}}{F_n}$ olsun; yani $r_1 = 1$, $r_2 = 2$, $r_3 = 1.5$. $r_{n+1} = 1 + \frac{1}{r_n}$ ve $r_n \ge 1$ olduğunu gösterin. $\varphi = \frac{1 + \sqrt5}{2}$ olsun, yani [[golden-number|altın sayı]]; böylece $\varphi = 1 + \frac{1}{\varphi}$ olur. $|r_{n+1} - \varphi| \le \frac{|r_n - \varphi|}{\varphi}$ olduğunu ispatlayın ve $r_n \to \varphi$ sonucuna varın.
:::

::: exercise exr:sql-outside {level=3}
Birim çemberin dışına çizilmiş, kenarlarının orta noktalarında çembere değen $n$ kenarlı düzgün bir çokgenin çevresinin yarısı $q_n = n\tan\frac{\pi}{n}$ değeridir. $q_6$ ve $q_{96}$ değerlerini hesaplayın. @prop:sql-pi ve @prop:sql-inside önermelerini kullanarak $q_n \to \pi$ olduğunu ispatlayın. Arşimet, $q_{96}$ değerinden $\pi < 3\frac17$ sonucunu bulmuştu. $q_{96} < 3\frac17$ olduğunu kontrol edin.
:::

::: exercise exr:sql-cesaro {level=4}
$a_n \to 0$ olsun ve $m_n = \frac{a_1 + a_2 + \dots + a_n}{n}$ olsun. $m_n \to 0$ olduğunu ispatlayın. Sonra $a_n \to L$ ise $m_n \to L$ olduğunu gösterin ve $m_n$'nin limiti olduğu hâlde $a_n$'nin limiti olmayan bir örnek verin.
:::

::: exercise exr:sql-sine-button {level=4}
Sinüs düğmesine tekrar tekrar basın: herhangi bir $x_0$ ile $x_{n+1} = \sin x_n$. $x_n \to 0$ olduğunu ispatlayın. @thm:nfo-sinc teoreminden çıkan, $0 < x \le 1$ için $0 < \sin x < x$ eşitsizliğini kullanın. $x_0 = 1$ ile başlayınca terimler $x_{10} = 0.463$ ve $x_{100} = 0.169$ olur. Bu hızı @prop:sql-cos önermesindeki kosinüs düğmesiyle karşılaştırın ve farkı ispatlardan yola çıkarak açıklayın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “$0.999\ldots$ hiçbir zaman 1'e ulaşmaz, yalnızca daha da yaklaşır.” Limit tanımını ve $1 - 10^{-n}$ dizisini kullanarak $0.999\ldots$ ondalık gösteriminin ne anlama geldiğini ve neden 1'e eşit olduğunu açıklayın.
2. Bir dizinin ilk bir milyon terimi, limitini bilmek için yeterli midir? @pit:sql-table uyarısını ve büyüme merdivenini tartışın.
3. Limit tanımı neden önce “her $\varepsilon$ için”, sonra “bir $N$ vardır” der? Sıra değişirse, yani “öyle bir $N$ vardır ki her $\varepsilon$ için” dersek, tanım ne anlama gelirdi?

Proje: Bir elektronik tabloyla $\sqrt{10}$ sayısını hesaplamanın dört yolunu karşılaştırın: $x_0 = 3$ ile Heron kuralı, $x_{n+1} = \frac{10}{x_n}$ kuralı, $x_{n+1} = \frac{x_n + 10}{x_n + 1}$ kuralı ve $[3, 4]$ aralığında ikiye bölme. Her biri için 1, 2, 5 ve 10 adımdan sonra doğru ondalık basamak sayısını kaydedin. İndirgeme bağıntılarının örümcek ağlarını çizin ve resimlere bakarak hangi kuralların yakınsadığını, hangilerinin yakınsamadığını ve Heron kuralının neden en hızlı olduğunu açıklayın.
