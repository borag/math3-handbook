---
title: "Kısmi toplama"
source: content/T3-analytic-number-theory/01-dirichlet-series/02-ands-partial-summation.md
source_hash: "d17f9f83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dizinin $A(x) = \sum_{n \le x} a_n$ toplamlarını biliyorsunuz ve pürüzsüz bir $f$ fonksiyonu için $a_n f(n)$'nin toplamlarını istiyorsunuz. Örneğin $a_n = 1$ ve $f(t) = \frac1t$ bir harmonik toplam ister. Kısmi integrasyon bunu integraller için yapar. @fig:ands-partial-summation aynısını toplamlar için gösterir.

::: figure fig:ands-partial-summation {fig=t3-ands-partial-summation width=1}
$f(t) = 4/(t + 1)$ için $\sum_{n \le 6} \tau(n) f(n)$ toplamı bir alan olarak. (a) Genişliği $\tau(n)$ ve yüksekliği $f(n)$ olan sütunlar yan yana durur. (b) Aynı alan yatay şeritler hâlinde. $f(6)$ ve $f(1)$ yükseklikleri arasında, $f(t)$ yüksekliğindeki bir şeridin uzunluğu $A(t)$'dir, $f(6)$'nın altında ise $A(6)$'dır (açık renkli).
:::

(b)'de açık renkli dikdörtgenin alanı $A(6) f(6)$'dır. Geri kalanın alanı $\int A(t)\, \lvert f'(t) \rvert\, dt$'dir, çünkü $t$'den $t + dt$'ye küçük bir adım yüksekliği $\lvert f'(t) \rvert\, dt$ kadar düşürür.

::: theorem thm:ands-partial-summation (Kısmi toplama)
$m \ge 1$ bir tam sayı, $a_m, a_{m+1}, \dots$ karmaşık sayılar ve $A(t) = \sum_{m \le n \le t} a_n$ olsun. $x \ge m$ gerçek olsun ve $f \colon [m, x] \to \mathbb{C}$'nin sürekli bir türevi olsun. O zaman
$$ \sum_{m \le n \le x} a_n f(n) = A(x) f(x) - \int_m^x A(t) f'(t)\, dt . $$ {#eq:ands-partial-summation}
:::

::: proof
$m \le n \le x$ için $f(n) = f(x) - \int_n^x f'(t)\, dt$'dir. $a_n$ ile çarpın ve $n$ üzerinden toplayın. $f(x)$'li terimler $A(x) f(x)$ verir. İntegrallerde $n$ terimi, integranda tam olarak $t \ge n$ noktaları için $a_n f'(t)$ katkısını yapar. Demek ki bunların toplamı, $[m, x]$ üzerinde, integrandı $f'(t) \sum_{m \le n \le t} a_n = A(t) f'(t)$ olan tek bir integraldir.
:::

Bu, **kısmi toplama**dır (partial summation). Onu gerçek sayılar için @prop:bv-abel-summation önermesinden biliyorsunuz. Bize, $f(t) = t^{-s}$'de olduğu gibi, karmaşık $a_n$ ve $f$ gerekir.

## Kestirimler ve işaretleri

$g(x) > 0$ olsun. Öyle bir $C$ sabiti varsa ki bütün $x \ge x_0$ için $\lvert f(x) \rvert \le C g(x)$ olsun, $x \ge x_0$ için $f(x) = O(g(x))$ yazarız. $H(x) = \log x + \gamma + O(\frac1x)$ gibi bir eşitlik, $H(x)$ ile $\log x + \gamma$'nın farkının $O(\frac1x)$ olduğunu söyler. $x \to \infty$ iken $f(x)/g(x) \to 0$ ise $f(x) = o(g(x))$, $f(x)/g(x) \to 1$ ise $f(x) \sim g(x)$ yazarız. Sabit, bir harfe bağlıysa o harf indis olur. Örneğin $x \ge 1$ ve her $\varepsilon > 0$ için, $\frac{1}{e\varepsilon}$ sabitiyle, $\log x = O_\varepsilon(x^\varepsilon)$'dir.

Üç kural tekrar tekrar kullanılır. Her biri tanımdan çıkar.

- $t \ge x_0$ için $f(t) = O(g(t))$ ise $\int_{x_0}^x f(t)\, dt = O\big( \int_{x_0}^x g(t)\, dt \big)$ olur. Aynısı bir toplam için de geçerlidir.
- $t \ge x_0$ için $f(t) = O(g(t))$ ise ve $\int_{x_0}^\infty g(t)\, dt$ yakınsıyorsa, $c = \int_{x_0}^\infty f(t)\, dt$ sabitiyle $\int_{x_0}^x f(t)\, dt = c + O\big( \int_x^\infty g(t)\, dt \big)$ olur. $\gamma$ gibi bir sabit böyle ortaya çıkar.
- $f(x) = O(g(x))$ ise ve $g$ sınırlıysa $e^{f(x)} = 1 + O(g(x))$ olur.

::: pitfall pit:ands-exponential
0'a yakınsamayan bir hatanın üstelini alamazsınız. $\log F(x) = G(x) + O(1)$'den yalnızca, $F(x)/e^{G(x)}$'in iki pozitif sabit arasında olduğunu elde edersiniz. Bir kestirimin türevini de alamazsınız.
:::

## Geri gelen iki toplam

Tablo, $H(x) = \sum_{n \le x} \frac1n$ harmonik toplamını $\log x + \gamma$ ile, bir faktöriyelin logaritmasını ise $x \log x - x$ ile karşılaştırır.

| $x$ | $H(x)$ | $\log x + \gamma$ | $\log x!$ | $x \log x - x$ |
| --- | --- | --- | --- | --- |
| $10$ | 2.92897 | 2.87980 | 15.10 | 13.03 |
| $10^2$ | 5.18738 | 5.18239 | 363.74 | 360.52 |
| $10^3$ | 7.48547 | 7.48497 | 5912.13 | 5907.76 |

Birinci hata yaklaşık $\frac{1}{2x}$'tir. İkincisi satırdan satıra yaklaşık $\frac12 \log 10$ kadar büyür.

::: proposition prop:ands-basic-sums (İki temel toplam)
Gerçek $x \ge 1$ için
$$ \sum_{n \le x} \frac1n = \log x + \gamma + O\Big( \frac1x \Big) , $$ {#eq:ands-harmonic}
ve $x \ge 2$ için
$$ \log \lfloor x \rfloor ! = \sum_{n \le x} \log n = x \log x - x + O(\log x) . $$ {#eq:ands-log-factorial}
Birinci formülde hata mutlak değerce en çok $\frac1x$'tir.
:::

::: proof
$a_n = 1$ alın; o zaman, $0 \le \{t\} < 1$ kesir kısmı olmak üzere, $A(t) = \lfloor t \rfloor = t - \{t\}$ olur. $f(t) = \frac1t$ ile şunu elde ederiz:
$$ \sum_{n \le x} \frac1n = \frac{\lfloor x \rfloor}{x} + \int_1^x \frac{\lfloor t \rfloor}{t^2}\, dt = 1 - \frac{\{x\}}{x} + \log x - \int_1^x \frac{\{t\}}{t^2}\, dt . $$
@ex:bv-harmonic gereğince $\gamma = 1 - \int_1^\infty \frac{\{t\}}{t^2}\, dt$'dir. Demek ki toplam ile $\log x + \gamma$'nın farkı $\int_x^\infty \frac{\{t\}}{t^2}\, dt - \frac{\{x\}}{x}$'tir. Her iki terim de 0 ile $\frac1x$ arasındadır, dolayısıyla farkları mutlak değerce en çok $\frac1x$'tir.

$f(t) = \log t$ ile şunu elde ederiz:
$$ \sum_{n \le x} \log n = (x - \{x\}) \log x - \int_1^x \frac{t - \{t\}}{t}\, dt = x \log x - x + 1 - \{x\} \log x + \int_1^x \frac{\{t\}}{t}\, dt . $$
Son üç terim $1 - \log x$ ile $1 + \log x$ arasındadır.
:::

::: example ex:ands-theta-pi (π'den θ'ya)
$n$ bir asal olduğunda $a_n = 1$, aksi hâlde $a_n = 0$ olsun. O zaman $A(t) = \pi(t)$ olur. $f(t) = \log t$ ve $m = 2$ ile $\theta(x) = \sum_{p \le x} \log p = \pi(x) \log x - \int_2^x \frac{\pi(t)}{t}\, dt$ elde ederiz.

@thm:cheb-bounds gereğince $t \ge 2$ için $\pi(t) \le \frac{4t}{\log t}$'dir. (T1'de bu tam sayılar içindir ve gerçek $t$ için de bundan çıkar.) Demek ki integral en çok $\int_2^x \frac{4\, dt}{\log t}$'dir. Onu $\sqrt x$'te kesin. Birinci parça en çok $\frac{4 \sqrt x}{\log 2}$, ikincisi en çok $\frac{4x}{\log \sqrt x}$'tir. Demek ki $x \ge 2$ için $\theta(x) = \pi(x) \log x + O\big( \frac{x}{\log x} \big)$ olur. $x = 10^6$ için iki terim $\pi(x) \log x = 1\,084\,490$ ve $\theta(x) = 998\,484$'tür ve integral olmadan hata neredeyse $\%9$'dur.
:::

::: check chk:ands-partial-summation
1. @eq:ands-partial-summation eşitliğini $a_n = 1$, $f(t) = t^2$, $m = 1$ ve $x = 3$ için elle kontrol edin.
2. $x \ge 1$ için $x^2 + 5x = O(x^2)$ midir? $x^2 + O(1)$ midir? $x^2 + 5x \sim x^2$ midir?
3. $\sum_{n \le x} \frac{\log n}{n}$'yi, bir $O\big( \frac{\log x}{x} \big)$ hatası ve hesaplamanız gerekmeyen bir sabit farkıyla bulun.
:::
