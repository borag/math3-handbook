---
title: Çözümler
source: content/N1-calculus/04-series/solutions.md
source_hash: "11072609"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ser-partial-sums
1. $s_1 = -\tfrac13$, $s_2 = -\tfrac29$, $s_3 = -\tfrac{7}{27}$, $s_4 = -\tfrac{20}{81}$. Seri, $r = -\tfrac13$ olan geometrik serinin $-\tfrac13$ katıdır, bu yüzden toplamı $-\tfrac13 \cdot \frac{1}{1 + 1/3} = -\tfrac14$'tür.
2. $0.\overline{7} = \tfrac{7}{10} \cdot \frac{1}{1 - 1/10} = \tfrac79$. $0.1\overline{2} = \tfrac{1}{10} + \tfrac{2}{100} \cdot \frac{1}{1 - 1/10} = \tfrac{1}{10} + \tfrac{2}{90} = \tfrac{11}{90}$.
3. $a_1 = s_1 = 1$. $n \ge 2$ için $a_n = s_n - s_{n-1} = \frac{2}{n - 1} - \frac{2}{n} = \frac{2}{n(n - 1)}$. Toplam $\lim s_n = 3$'tür.
:::

::: answer chk:ser-terms-to-zero
1. Birincisi: terimleri $\tfrac12$'ye yakınsar. Üçüncüsü: terimleri sırayla $1$'e ve $-1$'e yakındır, bu yüzden 0'a yakınsamaz. $\sum 1/\sqrt n$ için terimler 0'a yakınsar ve önerme bir şey söylemez (seri @ex:ser-comparison gereğince ıraksar).
2. $k = 10$ için $s_{2^k} \ge 1 + k/2 \ge 6$ olur, bu yüzden $n = 1024$ işe yarar.
3. Blokta $n$ terim vardır ve her biri en çok $\frac{1}{n + 1} < \frac1n$ olduğundan blok 1'den küçüktür.
:::

::: answer chk:ser-nonnegative
1. $\frac{1}{n^2 + 5} \le \frac{1}{n^2}$: yakınsar. $\frac{n}{n^2 + 1} \ge \frac{n}{2n^2} = \frac{1}{2n}$: ıraksar. $n \ge 1$ için $3^n - 2 \ge 3^{n-1}$ olduğundan $\frac{1}{3^n - 2} \le \frac{1}{3^{n-1}}$: yakınsar.
2. $\sum_{j \ge 0} 2^j \cdot 2^{-3j/2} = \sum_{j \ge 0} (2^{-1/2})^j = \frac{1}{1 - 1/\sqrt2} = 2 + \sqrt 2$.
3. $p > 0$ için $\frac{n}{n^p + 1}$ teriminin $\frac{1}{n^{p-1}}$ terimine oranı $\frac{n^p}{n^p + 1} \to 1$'dir. Bu yüzden seri, üssü $p - 1$ olan $p$-serisi gibi davranır ve ancak ve ancak $p > 2$ ise yakınsar. $p \le 0$ için terimler 0'a yakınsamaz.
:::

::: answer chk:ser-ratio-root
1. $\frac{(n + 1)^2/2^{n+1}}{n^2/2^n} = \frac12 (1 + \frac1n)^2 \to \tfrac12$: yakınsar. $\frac{3}{n + 1} \to 0$: yakınsar. $\frac{n + 1}{2} \to \infty$: ıraksar.
2. $\frac{2n}{3n + 1} \to \tfrac23 < 1$: yakınsar.
3. Sınır $\frac{1/2^{n+1}}{1/2} = \frac{1}{2^n}$'dir ve bu değer ilk kez $n = 10$ için $10^{-3}$'ten küçük ya da ona eşit olur.
:::

::: answer chk:ser-alternating
1. Evet. Terimler azalır: $\frac{n + 1}{(n + 1)^2 + 1} \le \frac{n}{n^2 + 1}$ eşitsizliği $(n + 1)(n^2 + 1) \le n(n^2 + 2n + 2)$ ile, yani $1 \le n^2 + n$ ile aynıdır. Terimler 0'a yakınsar, bu yüzden test uygulanır.
2. $\frac{1}{n + 1} \le 5 \times 10^{-3}$ olmalıdır, bu yüzden $n = 199$ olur. $n$ tek sayı olduğundan $s_{199}$, $\ln 2$'nin üstündedir: tek numaralı toplamlar azalarak toplama yakınsar.
3. Evet, işaretler sırayla değişir. Ama $\frac{n + 1}{n}$ büyüklükleri 1'e yakınsar, bu yüzden seri @prop:ser-terms-to-zero gereğince ıraksar.
:::

::: answer chk:ser-absolute
1. $\sum \frac{(-1)^n}{n^{3/2}}$ mutlak yakınsar ($p = \tfrac32$). $\sum \frac{(-1)^n}{2n + 1}$ koşullu yakınsar: alterne seri testi uygulanır ve $\sum \frac{1}{2n + 1}$, $\sum \frac1n$ ile limit karşılaştırmasıyla ıraksar. $\sum \frac{(-1)^n n}{n + 1}$ ıraksar, çünkü terimleri 0'a yakınsamaz.
2. Üçlü gruplar $(1, -\tfrac12, -\tfrac14)$, $(\tfrac13, -\tfrac16, -\tfrac18)$, $(\tfrac15, -\tfrac1{10}, -\tfrac1{12})$'dir; onuncu yerde dördüncü grubun ilk terimi olan $\tfrac17$ vardır.
3. Hayır. Seri mutlak yakınsar, bu yüzden @prop:ser-rearrange-absolute gereğince her yeniden düzenlemenin toplamı serinin toplamına eşittir. @thm:alternating-series-test gereğince bu toplam $s_1 = -1$ ile $s_2 = -\tfrac34$ arasındadır, yani 5 değildir.
:::

::: answer chk:ser-cauchy-product
1. $c_0 = a_0 b_0$, $c_1 = a_0 b_1 + a_1 b_0$, $c_2 = a_0 b_2 + a_1 b_1 + a_2 b_0$, $c_3 = a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0$.
2. $c_n = \sum_{k=0}^n x^k (-x)^{n-k} = x^n \sum_{k=0}^n (-1)^{n-k}$, bu da $n$ çift iken $x^n$, $n$ tek iken 0'dır. Böylece çarpım $1 + x^2 + x^4 + \cdots = \frac{1}{1 - x^2}$ olur ve bu, $\frac{1}{1 - x} \cdot \frac{1}{1 + x}$ çarpımına eşittir.
3. $i, j \le 4$ ve $i + j \ge 5$ olan çarpımlar: karede 25 nokta, üçgende 15 nokta vardır, yani 10 çarpım vardır.
:::

## Alıştırmalar

::: solution exr:ser-first-partial-sums
$s_1 = 0.75$, $s_2 = 0.9375$, $s_3 = 0.984375$, $s_4 = 0.99609375$. @prop:ser-geometric gereğince $s_n = \frac34 \cdot \frac{1 - (1/4)^n}{1 - 1/4} = 1 - \frac{1}{4^n}$ ve toplam 1'dir. $s_n > 0.999$ demek $4^n > 1000$ demektir, bu yüzden $n \ge 5$ olmalıdır.
:::

::: solution exr:ser-decide-basic
1. Iraksar: terimler $\tfrac13$'e yakınsar (@prop:ser-terms-to-zero).
2. Yakınsar: $\frac{1}{n^2 + n + 1} \le \frac{1}{n^2}$ (@thm:comparison-test).
3. Yakınsar: $r = \tfrac12$ olan geometrik seri; toplam 5'tir.
4. Iraksar: $p = \tfrac13 \le 1$ olan $p$-serisi (@prop:p-series).
5. Yakınsar: $\frac{n + 1}{n^3} \big/ \frac{1}{n^2} = \frac{n + 1}{n} \to 1$, yani $\sum \frac1{n^2}$ ile limit karşılaştırması uygulanır.
:::

::: solution exr:ser-ratio-basic
$\frac{(n + 1)^3 / 3^{n+1}}{n^3 / 3^n} = \frac13 \bigl(1 + \frac1n\bigr)^3 \to \tfrac13$: yakınsar. $\frac{4^{n+1}/(n + 1)!}{4^n/n!} = \frac{4}{n + 1} \to 0$: yakınsar. $\frac{(n + 1)!/10^{n+1}}{n!/10^n} = \frac{n + 1}{10} \to \infty$: ıraksar. Test üçüne de karar verir.
:::

::: solution exr:ser-alternating-basic
$a_n = \frac{1}{2n - 1}$ terimleri azalır ve 0'a yakınsar, bu yüzden seri @thm:alternating-series-test gereğince yakınsar. $n$ terimden sonraki hata en çok $\frac{1}{2n + 1}$'dir ve bu, $2n + 1 \ge 100$ olduğunda, yani $n \ge 50$ iken $10^{-2}$'den küçük ya da ona eşittir. Bu yüzden 50 terim yeter.
:::

::: solution exr:ser-abs-cond
1. Koşullu: alterne seri testi uygulanır ve $\sum \frac{1}{\sqrt n}$ ıraksar.
2. Mutlak: $\sum \frac{1}{n^3}$ yakınsar.
3. Koşullu. $\frac{n}{n^2 + 1}$ büyüklükleri azalır (@chk:ser-alternating) ve 0'a yakınsar; $\sum \frac{n}{n^2 + 1}$ ise $\sum \frac1n$ ile limit karşılaştırmasıyla ıraksar.
4. Iraksar: $\frac{2^n}{n^2} \to \infty$ (oran $2\bigl(\frac{n}{n + 1}\bigr)^2 \to 2$), bu yüzden terimler 0'a yakınsamaz.
:::

::: solution exr:ser-telescoping-two
$\frac{1}{n(n + 2)} = \frac12\bigl(\frac1n - \frac1{n + 2}\bigr)$, yani $A = \tfrac12$ ve $B = -\tfrac12$. Kısmi toplamda $k \ge 3$ olan her $-\frac{1}{k}$, iki sıra önceki $+\frac1k$ terimini götürür; böylece şu elde edilir:
$$ s_n = \frac12\Bigl(1 + \frac12 - \frac{1}{n + 1} - \frac{1}{n + 2}\Bigr) \to \frac34 . $$
:::

::: solution exr:ser-nth-root-n
$n \ge 1$ olduğundan $\sqrt[n]{n} \ge 1$, yani $h_n \ge 0$ olur. Binom açılımının bütün terimleri negatif değildir, bu yüzden $n \ge 2$ için şu geçerlidir:
$$ n = (1 + h_n)^n \ge \binom{n}{2} h_n^2 = \frac{n(n - 1)}{2} h_n^2 . $$
Böylece $h_n^2 \le \frac{2}{n - 1}$ olur. $\varepsilon > 0$ verilsin ve $N > 1 + 2/\varepsilon^2$ alın; $n \ge N$ için $h_n^2 < \varepsilon^2$ olur, yani $0 \le h_n < \varepsilon$. Demek ki $h_n \to 0$ ve $\sqrt[n]{n} \to 1$ olur.
:::

::: solution exr:ser-limit-comparison
1. Iraksar. Seri teleskopiktir: $s_n = \sqrt{n + 1} - 1 \to \infty$.
2. Yakınsar. $\sqrt{n + 1} - \sqrt n = \frac{1}{\sqrt{n + 1} + \sqrt n} \le \frac{1}{2\sqrt n}$, bu yüzden terimler en çok $\frac{1}{2n^{3/2}}$'dir ve $p = \tfrac32 > 1$.
3. Iraksar. @exr:ser-nth-root-n gereğince $\frac{1}{n^{1 + 1/n}} \big/ \frac1n = \frac{1}{\sqrt[n]{n}} \to 1$, bu yüzden harmonik seriyle limit karşılaştırması uygulanır. $1 + 1/n$ üsleri 1'den büyüktür ama 1'e fazlasıyla yaklaşır.
:::

::: solution exr:ser-condensation-log
$n \ge 2$ için $a_n = \frac{1}{n \ln n}$ terimleri pozitiftir ve azalır, çünkü $n \ln n$ artar. Yoğunlaştırma $n = 1$'den başlayan bir seri ister; $a_1 = a_2$ alın, bu ne yakınsaklığı (@prop:ser-tail) ne de azalmayı değiştirir. Yoğunlaştırılmış terimler $k \ge 1$ için $2^k a_{2^k} = \frac{2^k}{2^k \cdot k \ln 2} = \frac{1}{\ln 2} \cdot \frac1k$'dir; bu, ıraksayan harmonik serinin bir katıdır. $a_n = \frac{1}{n (\ln n)^2}$ için yoğunlaştırılmış terimler $\frac{1}{(\ln 2)^2} \cdot \frac{1}{k^2}$'dir ve $\sum \frac{1}{k^2}$ yakınsar. Böylece birinci seri ıraksar, ikincisi yakınsar.
:::

::: solution exr:ser-brackets
$\sum b_k$ serisinin kısmi toplamları $B_k = b_1 + \dots + b_k = s_{n_k}$'dir. Yani $(B_k)$, $(s_n)$ dizisinin bir alt dizisidir (@def:subsequence) ve yakınsak bir dizinin alt dizisi aynı limite sahiptir. Böylece $B_k \to L$ olur. Karşıtı yanlıştır: $(1 - 1) + (1 - 1) + \cdots$ serisinin bütün terimleri 0'dır ve toplamı 0'dır, ama $1 - 1 + 1 - \cdots$ ıraksar (@ex:ser-grandi).
:::

::: solution exr:ser-error-compute
1. Terimler $a(k) = \frac{1}{2k - 1}$'dir ve program, $\frac{1}{2n + 1} \le$ tol olan ilk $n$'de durur.

| tolerans | $n$ | $s_n$ | sınır | gerçek hata |
|---|---|---|---|---|
| $10^{-2}$ | 50 | 0.78039866 | $9.9 \times 10^{-3}$ | $5.0 \times 10^{-3}$ |
| $10^{-4}$ | 5000 | 0.78534816 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |
| $10^{-6}$ | 500 000 | 0.78539766 | $1.0 \times 10^{-6}$ | $5.0 \times 10^{-7}$ |

$\ln 2$ örneğinde olduğu gibi gerçek hata sınırın yaklaşık yarısıdır ve her yeni ondalık basamak on katı kadar terim ister.

2. $a_n = \frac{1}{n^2 2^n}$ için her $n \ge 1$ değerinde $\frac{a_{n+1}}{a_n} = \frac12 \bigl(\frac{n}{n + 1}\bigr)^2 \le \frac12$ olur, bu yüzden $q = \tfrac12$ ve $m = 1$ geçerlidir. Program $n = 24$'te durur; $s = 0.582240526376$ ve sınır $9.5 \times 10^{-11}$'dir. (Toplam $0.5822405264650\ldots$'dir, yani gerçek hata $8.9 \times 10^{-11}$'dir; burada sınır keskindir, çünkü oranlar $\tfrac12$'ye yakındır.)
:::

::: solution exr:ser-mertens-check
$c_n = \sum_{k=0}^n \frac{(-1)^k}{k + 1} \cdot \frac{1}{2^{n-k}}$. İlk terimler $c_0 = 1$, $c_1 = 0$, $c_2 = \tfrac13$, $c_3 = -\tfrac1{12}$'dir. Bir program $C_{10} = 1.413832$, $C_{100} = 1.389568$ ve $C_{1000} = 1.386627$ verir; bunlar $2 \ln 2 = 1.386294$ değerine yaklaşır. $c_n$ terimleri yalnızca bir sabitin $\frac1n$ katı gibi küçülür (örneğin $c_{1000} \approx 0.00067$), bu yüzden yakınsama yavaştır. $\sum a_n$ yalnızca koşullu yakınsak olduğundan @thm:cauchy-product uygulanmaz. $\sum b_n$ mutlak yakınsak olduğundan Mertens teoremi (@rem:ser-mertens) uygulanır.
:::

::: hint exr:ser-root-stronger
1. $\frac{a_{n+1}}{a_n} = 2^{-1 - 2(-1)^n}$, bu da $n$ çift iken $\tfrac18$, $n$ tek iken $2$'dir. Kök $2^{-1 + (-1)^n/n}$'dir. Seri, örneğin $\sum 2 \cdot 2^{-n}$ ile karşılaştırmayla yakınsar. 2. $0 < \varepsilon < q$ için, $k \ge N$ olduğunda $q - \varepsilon < a_{k+1}/a_k < q + \varepsilon$ olacak bir $N$ vardır, bu yüzden $n > N$ için $a_N (q - \varepsilon)^{n-N} < a_n < a_N (q + \varepsilon)^{n-N}$ olur. $n$. dereceden kökleri alın ve her $c > 0$ için $\sqrt[n]{c} \to 1$ olduğunu kullanın.
:::

::: hint exr:ser-rearrange-infinity
Toplam 1'i geçene kadar $1, \tfrac13, \tfrac15, \dots$ pozitif terimlerini alın, sonra bir negatif terim alın, sonra toplam 2'yi geçene kadar pozitif terimler alın, sonra bir sonraki negatif terimi alın ve böyle sürdürün. Her aşama biter, çünkü $\sum \frac{1}{2k - 1} = \infty$. Toplam $k$'yi geçtikten sonra bir daha $k - \tfrac12$'nin altına düşmez.
:::

::: hint exr:ser-pos-neg-parts
$0 \le a_n^{\pm} \le |a_n|$ karşılaştırmayla bir yönü verir, $|a_n| = a_n^+ + a_n^-$ ise öbür yönü verir. Son madde için $a_n^+ = a_n + a_n^-$ ve $a_n^- = a_n^+ - a_n$; iki seriden biri yakınsasaydı öbürü de yakınsardı ve o zaman $\sum |a_n|$ yakınsardı.
:::

::: hint exr:ser-sqrt-terms
Gerçek $x, y$ için $xy \le \frac12 (x^2 + y^2)$, çünkü $(x - y)^2 \ge 0$. Bunu $x = \sqrt{a_n}$ ve $y = \frac1n$ ile uygulayın. Örnek için $a_n = \frac{1}{n^2}$ alın.
:::

::: hint exr:ser-n-an
$\lfloor n/2 \rfloor + 1$ ile $n$ arasındaki terimlerin bloğu için, her terimin en az $a_n$ olduğunu kullanın; böylece blok en az $\frac{n}{2} a_n$ olur. @prop:ser-cauchy gereğince blok 0'a yakınsar. Örnek için $n$ bir kare sayı olduğunda $a_n = \frac1n$, aksi hâlde $a_n = \frac{1}{n^2}$ alın.
:::

::: hint exr:ser-primes
1. $1, \dots, N$ sayılarından en çok $N/p$ tanesi $p$'nin katıdır, bu yüzden büyük bir asal çarpanı olanların sayısı en çok $\sum_{i > k} N/p_i < N/2$'dir. 2. $m \le \sqrt N$ sayısının en çok $\sqrt N$ seçeneği vardır ve $r$, $k$ küçük asaldan hangilerini içerdiğiyle belirlenir, yani $2^k$ seçenek vardır. 3. $N = 2^{2k + 2}$ alın. O zaman $2^k \sqrt N = N/2$ olur ve madde 1 ile 2 toplam $N$'den az sayı sayar, ama 1'den $N$'ye kadar her sayı sayılmıştır.
:::
