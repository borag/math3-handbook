---
title: "İlk kullanımlar"
source: content/T3-analytic-number-theory/03-prime-number-theorem/08-anpt-uses.md
source_hash: "4edcb14e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi(x)$ için bir asimptotik formül, Chebyshev'in sınırlarının açık bıraktığı soruları yanıtlar.

## Kısa aralıklardaki asallar

Bertrand postulatı $n$ ile $2n$ arasında bir asal verir. $(x, 1.1x]$ aralığındaki asalların sayısı $x = 10^4$ için 106, $x = 10^6$ için 7216'dır. Asal sayı teoremi bu sayıları açıklar.

::: corollary cor:anpt-short-intervals (x ile (1 + ε)x arasındaki asallar)
$\varepsilon > 0$ olsun. O zaman $x \to \infty$ iken $\pi((1 + \varepsilon)x) - \pi(x) \sim \frac{\varepsilon x}{\log x}$ olur. Demek ki öyle bir $x_0(\varepsilon)$ sayısı vardır ki her $x \ge x_0(\varepsilon)$ için $x < p \le (1 + \varepsilon)x$ olan bir $p$ asalı vardır.
:::

::: proof
$\log((1 + \varepsilon)x) \sim \log x$ olduğundan @thm:anpt-prime-number, $\pi((1 + \varepsilon)x) \cdot \frac{\log x}{x} \to 1 + \varepsilon$ verir. $\pi(x) \cdot \frac{\log x}{x} \to 1$'i çıkarın.
:::

Özel olarak $\frac{p_{n + 1}}{p_n} \to 1$'dir.

::: pitfall pit:anpt-short
Sonuçta $x \to \infty$ iken $\varepsilon$ sabit tutulur. Teorem $(x, x + \sqrt x]$ aralığı hakkında hiçbir şey söylemez, çünkü teoremin $o\big( \frac{x}{\log x} \big)$ hatası, bu aralıktaki asalların sayısından büyük olabilir.
:::

## En küçük ortak kat

T1 gereğince (@exr:cheb-lcm) $\psi(n) = \log \operatorname{lcm}(1, 2, \dots, n)$'dir. Demek ki $\psi(n) \sim n$, $\operatorname{lcm}(1, 2, \dots, n) = e^{n + o(n)}$ olduğunu ve bu sayının $n$. kökünün $e$'ye yakınsadığını söyler. $n = 100$ için en küçük ortak kat 41 basamaklıdır ve 100. kökü $e^{0.940453} = 2.561$'dir. $n = 10^6$ için kök $e^{0.99958660} = 2.7172$'dir. @prop:anpt-equivalents gereğince asal sayı teoremi bu limite denktir.

## Asallar arasındaki boşluklar

Bir asaldan sonrakine ne kadar uzaklık vardır? İlk $N$ boşluğun ortalaması $\frac{p_{N + 1} - 2}{N} \sim \log N$'dir, çünkü $p_{N + 1} \sim N \log N$'dir. $N = 78\,498$ için $p_{N + 1}$ asalı $1\,000\,003$ ve ortalama boşluk $12.739$'dur. Boşluklar teker teker ortalamadan uzaktır. $492\,113$ ile bir sonraki asal arasında 114 uzunluğunda bir boşluk vardır; bu, $10^6$'nın altındaki asallar için en büyüğüdür. 2 boşluğu da $10^6$ yakınında, $999\,959$ ve $999\,961$'deki gibi, hâlâ ortaya çıkar.

## İki asalın çarpımları

$x$'e kadar kaç tam sayı iki asalın çarpımıdır? $x = 30$ için bunlar $4, 6, 9, 10, 14, 15, 21, 22, 25, 26$, yani on sayıdır. Büyük $x$ için küçük olan $p$ asalı üzerinden toplarız. Her küçük $p$ için $pq \le x$ olan yaklaşık $\frac{x}{p \log x}$ tane $q$ asalı vardır ve $\sum \frac1p$ yaklaşık $\log \log x$'tir.

::: proposition prop:anpt-two-primes (İki asalın çarpımları)
$\pi_2(x)$, $p \le q$ asalları ile $n = pq$ biçimindeki $n \le x$ tam sayılarının sayısı olsun. $p^2$ kareleri de sayılır. $x \to \infty$ iken
$$ \pi_2(x) \sim \frac{x \log \log x}{\log x} . $$ {#eq:anpt-two-primes}
:::

::: proof
Küçük olan asal $p \le \sqrt x$'i sağlar ve böyle her $p$ için $q$ asalı $p$'den $\frac xp$'ye kadar dolaşır. Demek ki $\pi_2(x) = \sum_{p \le \sqrt x} \big( \pi(\frac xp) - \pi(p) + 1 \big)$'dir. $\sum_{p \le \sqrt x} (\pi(p) - 1)$ parçası en çok $\pi(\sqrt x)^2 = O\big( \frac{x}{\log^2 x} \big)$'tir. Bu, karelerin sayısını da sınırlar.

$\varepsilon > 0$ olsun. $p \le \sqrt x$ için $\frac xp \ge \sqrt x$'tir. Demek ki yeterince büyük $x$ için bu sayıların hepsi, $\pi(y)$'nin $\frac{y}{\log y}$'den farkının en çok $\varepsilon \frac{y}{\log y}$ olduğu bölgededir. $S(x) = \sum_{p \le \sqrt x} \frac{1}{p \log(x/p)}$ toplamına ihtiyacımız var. $u = \frac{\log p}{\log x} \le \frac12$ ile $\log \frac xp = (1 - u) \log x$ ve $1 \le \frac{1}{1 - u} \le 1 + 2u$ olur. @thm:ands-mertens gereğince $\sum_{p \le \sqrt x} \frac1p = \log \log \sqrt x + O(1) = \log \log x + O(1)$ ve $\sum_{p \le \sqrt x} \frac{\log p}{p} = O(\log x)$'tir. Demek ki
$$ S(x) = \frac{1}{\log x} \Big( \log \log x + O(1) + \frac{2}{\log x}\, O(\log x) \Big) = \frac{\log \log x}{\log x} + O\Big( \frac{1}{\log x} \Big) . $$
Demek ki $\pi_2(x)$, $O\big( \frac{x}{\log^2 x} \big)$ farkıyla, $(1 - \varepsilon)\, x S(x)$ ile $(1 + \varepsilon)\, x S(x)$ arasındadır. Bu, her $\varepsilon > 0$ ve yeterince büyük $x$ için geçerlidir ve iddia bundan çıkar.
:::

| $x$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| $\pi_2(x)$ | 34 | 299 | 2 625 | 23 378 | 210 035 |
| $\frac{x \log \log x}{\log x}$ | 33.2 | 279.8 | 2 410.7 | 21 223.7 | 190 061.2 |

$10^6$'da oran $1.105$'tir. Bir sonraki terim yalnızca $\log \log x$ çarpanı ölçüsünde küçüktür ve bu çarpan $10^6$'da $2.6$'dır. Demek ki iki asalın çarpımları asallardan daha sıktır, hem de yavaş büyüyen $\log \log x$ çarpanıyla. $k$ asalın çarpımları için @exr:anpt-k-primes alıştırmasına bakın.

::: check chk:anpt-uses
1. Tam 100 basamaklı yaklaşık kaç asal vardır?
2. $\sqrt[n]{p_1 p_2 \cdots p_{\pi(n)}}$'nin, yani $n$'ye kadar olan asalların çarpımının $n$. kökünün limiti nedir?
3. Kareler olmadan @eq:anpt-two-primes yine geçerli midir? $10^6$'ya kadar olan $210\,035$ çarpımın kaçı karedir?
:::
