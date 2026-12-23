---
title: "Mertens teoremleri"
source: content/T3-analytic-number-theory/01-dirichlet-series/08-ands-mertens.md
source_hash: "9da4309b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac12 \cdot \frac23 \cdot \frac45 \cdot \frac67 = 0.2286$ çarpımı, tam sayıların, 7'ye kadar hiçbir asalın bölmediği kesridir. Bu çarpım, $x$'e kadar olan bütün asallar için ne kadar küçüktür? Peki $\frac1p$'nin toplamı ne kadar hızlı büyür?

| $x$ | $\sum_{p \le x} \frac{\log p}{p} - \log x$ | $\sum_{p \le x} \frac1p$ | $\sum_{p \le x} \frac1p - \log \log x$ | $e^\gamma \log x \prod_{p \le x} (1 - \frac1p)$ |
| --- | --- | --- | --- | --- |
| $10^2$ | $-1.23570$ | 1.80282 | 0.27564 | 0.98686 |
| $10^3$ | $-1.29824$ | 2.19808 | 0.26544 | 0.99613 |
| $10^4$ | $-1.31948$ | 2.48306 | 0.26273 | 0.99877 |
| $10^6$ | $-1.33193$ | 2.88733 | 0.26154 | 0.99996 |

$\frac1p$'nin bir milyonun altındaki 78 498 asal üzerinden toplamı 3 bile değildir, ama toplam $\log \log x$ gibi büyür. Öteki sütunların limitleri var gibi görünür.

::: theorem thm:ands-mertens (Mertens teoremleri)
$x \ge 2$ için
$$ \sum_{n \le x} \frac{\Lambda(n)}{n} = \log x + O(1) , \qquad \sum_{p \le x} \frac{\log p}{p} = \log x + O(1) . $$ {#eq:ands-mertens-first}
Öyle bir $B$ sabiti vardır ki
$$ \sum_{p \le x} \frac1p = \log \log x + B + O\Big( \frac{1}{\log x} \Big) , $$ {#eq:ands-mertens-second}
ve
$$ \prod_{p \le x} \Big( 1 - \frac1p \Big) = \frac{e^{-\gamma}}{\log x} \Big( 1 + O\Big( \frac{1}{\log x} \Big) \Big) . $$ {#eq:ands-mertens-third}
:::

Bunlar, 1874'ten **Mertens teoremleri**dir (Mertens' theorems). Hata terimlerindeki bütün sabitler hesaplanabilir. $\log \lfloor x \rfloor !$'i iki yolla hesaplarız, sonra kısmi toplama $\log p$ çarpanını kaldırır. $e^{-\gamma}$ sabiti, $s = 1$ yakınında $\zeta(s)$'yi gerektirir.

::: proof
**Birinci formül.** @ex:arf-mangoldt-inversion gereğince $\log n = \sum_{d \mid n} \Lambda(d)$'dir. $n \le x$ üzerinden toplayın. $d$ sayısı bu $n$'lerin $\lfloor \frac xd \rfloor$ tanesini böler, dolayısıyla
$$ \log \lfloor x \rfloor ! = \sum_{d \le x} \Lambda(d) \Big\lfloor \frac xd \Big\rfloor = x \sum_{d \le x} \frac{\Lambda(d)}{d} + O(\psi(x)) . $$ {#eq:ands-factorial-lambda}
Bir $p \le x$ asalı $\psi(x)$'e her $p^k \le x$ kuvveti için $\log p$, toplamda en çok $\log x$ katkı yapar. Demek ki @ex:ands-theta-pi gereğince $\psi(x) \le \pi(x) \log x \le 4x$'tir. Sol taraf @prop:ands-basic-sums gereğince $x \log x + O(x)$'tir. $x$'e bölün.

@eq:ands-mertens-first içindeki iki toplam, $k \ge 2$ olan $p^k$ asal kuvvetleri kadar farklıdır. Bunların katkısı en çok $\sum_p \frac{\log p}{p(p - 1)}$'dir ve bu seri yakınsar.

**Terslerin toplamı.** $x \ge 2$ için $\lvert r(x) \rvert \le C$ olmak üzere $L(x) = \sum_{p \le x} \frac{\log p}{p} = \log x + r(x)$ olsun. Kısmi toplamayı, asallarda $a_n = \frac{\log n}{n}$ ve başka yerlerde 0 alarak, $f(t) = \frac{1}{\log t}$ ve $m = 2$ ile kullanın:
$$ \sum_{p \le x} \frac1p = \frac{L(x)}{\log x} + \int_2^x \frac{L(t)}{t \log^2 t}\, dt = 1 + \frac{r(x)}{\log x} + \int_2^x \frac{dt}{t \log t} + \int_2^x \frac{r(t)}{t \log^2 t}\, dt . $$ {#eq:ands-mertens-parts}
Birinci integral $\log \log x - \log \log 2$'dir. İkincisi $x \to \infty$ iken yakınsar, çünkü $\int \frac{dt}{t \log^2 t} = -\frac{1}{\log t}$'dir, ve $x$'ten sonraki parça en çok $\frac{C}{\log x}$'tir. Bu, $B = 1 - \log \log 2 + \int_2^\infty \frac{r(t)}{t \log^2 t}\, dt$ ile @eq:ands-mertens-second formülünü ispatlar.

**Çarpım.** $c = \sum_p \big( -\log(1 - \frac1p) - \frac1p \big)$ olsun. $p$'nin terimi $\sum_{k \ge 2} \frac{1}{k p^k}$'dir ve 0 ile $\frac{1}{p^2}$ arasındadır. Demek ki seri yakınsar ve $p > x$ olan parça $O(\frac1x)$'tir. O zaman $\sum_{p \le x} \log(1 - \frac1p) = -\sum_{p \le x} \frac1p - c + O(\frac1x) = -\log \log x - B - c + O(\frac{1}{\log x})$ olur. @lem:ands-mertens-constant gereğince $B + c = \gamma$'dır. Üstel fonksiyon @eq:ands-mertens-third formülünü verir.
:::

::: lemma lem:ands-mertens-constant (Sabit)
@eq:ands-mertens-second içindeki $B$ sabiti şudur:
$$ B = \gamma + \sum_p \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) . $$ {#eq:ands-mertens-constant}
:::

Euler sabiti, $H(x) = \log x + \gamma + O(\frac1x)$'te, tam sayılardan gelir, $B$ ise asallardan. Onları karşılaştırmak için, $P(e^u) = \sum_{p \le e^u} \frac1p$'nin $\log u + B$ gibi, $H(u)$'nun ise $\log u + \gamma$ gibi davrandığına dikkat edin. Her iki fonksiyonun $\delta e^{-\delta u}$ ağırlığıyla ortalamasını alırız.

::: proof
$0 < \delta < 1$ ve $P(x) = \sum_{p \le x} \frac1p$ olsun. Asallarda $a_n = \frac1n$ ve $f(t) = t^{-\delta}$ ile kısmi toplama, sonra $t = e^u$ değişken değişikliği şunu verir:
$$ \sum_p \frac{1}{p^{1 + \delta}} = \delta \int_1^\infty \frac{P(t)}{t^{1 + \delta}}\, dt = \delta \int_0^\infty P(e^u)\, e^{-\delta u}\, du . $$ {#eq:ands-mean-p}
$P(x) \le H(x)$ olduğu için $P(x) x^{-\delta}$ sınır terimi 0'a yakınsar. Aynı yolla, bütün $n$'ler için $a_n = \frac1n$ ve $f(u) = e^{-\delta u}$ ile,
$$ -\log(1 - e^{-\delta}) = \sum_{n = 1}^\infty \frac{e^{-\delta n}}{n} = \delta \int_0^\infty H(u)\, e^{-\delta u}\, du , $$ {#eq:ands-mean-h}
olur; burada $u < 1$ için $H(u) = 0$'dır. $\rho(u) = P(e^u) - H(u) - (B - \gamma)$ olsun. $u \ge 1$ için $e^u \ge 2$'dir, dolayısıyla @eq:ands-mertens-second ve @eq:ands-harmonic, $\lvert \rho(u) \rvert \le \frac Cu$ verir. $0 \le u \le 1$ için $\rho$ fonksiyonu sınırlıdır ve sınırı olarak aynı $C$'yi alabiliriz. Şimdi $\delta \int_0^\infty e^{-\delta u}\, du = 1$'dir, dolayısıyla iki integralin farkı şudur:
$$ \sum_p \frac{1}{p^{1 + \delta}} + \log(1 - e^{-\delta}) = B - \gamma + \delta \int_0^\infty \rho(u)\, e^{-\delta u}\, du . $$ {#eq:ands-compare-means}
Son integrali $1$'de ve $\frac1\delta$'da keseriz. Son terim mutlak değerce en çok $C\delta \big( 1 + \int_1^{1/\delta} \frac{du}{u} + \delta \int_{1/\delta}^\infty e^{-\delta u}\, du \big) \le C \delta ( 2 + \log \frac1\delta )$'dır ve bu, $\delta \to 0$ iken 0'a yakınsar.

@eq:ands-log-zeta gereğince sol taraftaki toplam $\log \zeta(1 + \delta) - \sum_p \sum_{k \ge 2} \frac{1}{k p^{k(1 + \delta)}}$'dır. Çift toplamda $p$'nin terimi bütün $\delta \ge 0$ için 0 ile $\frac{1}{p^2}$ arasındadır. Weierstrass testi (@prop:nsp-m-test) gereğince toplam $\delta$'ya göre süreklidir ve $\delta = 0$'daki değeri olan $c$'ye yakınsar. Son olarak $\delta\, \zeta(1 + \delta) \to 1$ ve $\frac{1 - e^{-\delta}}{\delta} \to 1$'dir, dolayısıyla bu iki sayının logaritmaları 0'a yakınsar. Bunların toplamı $\log \zeta(1 + \delta) + \log(1 - e^{-\delta})$'dır. Demek ki @eq:ands-compare-means eşitliğinin sol tarafı $-c$'ye, sağ tarafı $B - \gamma$'ya yakınsar. Bu, $B = \gamma - c$ demektir.
:::

@fig:ands-mertens, $\frac1p$'nin toplamının limitine ne kadar hızlı geldiğini gösterir.

::: figure fig:ands-mertens {fig=t3-ands-mertens width=0.85}
$2 \le x \le 10^6$ için, logaritmik bir eksen üzerinde $\sum_{p \le x} \frac1p - \log \log x$ farkı. Her asalda yukarı sıçrar ve asalların arasında düşer. Kesikli doğru $B = 0.26149\ldots$'dur.
:::

$2 \le x \le 10^7$ için hesabımız 0 ile $\frac{0.53}{\log x}$ arasında bir hata bulur. Bölüm 3, hatanın büyük $x$ için çok daha küçük olduğunu gösterecektir.

## φ'nin en küçük değerleri

$\frac{\varphi(n)}{n} = \prod_{p \mid n} (1 - \frac1p)$ sayısı, $n$'nin birçok küçük asal çarpanı olduğunda küçüktür. En iyi sayılar, ilk asalların $N$ çarpımlarıdır. Onlar için $\frac{\varphi(N)}{N} \log \log N$'yi hesaplayın.

| $N$ | $\frac{\varphi(N)}{N}$ | $\frac{\varphi(N)}{N} \log \log N$ |
| --- | --- | --- |
| $2 \cdot 3 \cdot 5 = 30$ | 0.26667 | 0.32643 |
| $2 \cdot 3 \cdots 17 = 510\,510$ | 0.18053 | 0.46502 |
| $2 \cdot 3 \cdots 59$ | 0.13378 | 0.52067 |

::: proposition prop:ands-phi-minimal (φ'nin en küçük büyüklüğü)
$$ \liminf_{n \to \infty} \frac{\varphi(n) \log \log n}{n} = e^{-\gamma} = 0.56145\ldots $$
:::

::: proof
$n$ büyük olsun. $n$'yi $p > \log n$ olan en çok $\frac{\log n}{\log \log n}$ asal böler, çünkü bunların çarpımı en çok $n$'dir. $1 - \frac1p$'nin bunlar üzerinden çarpımı en az $(1 - \frac{1}{\log n})^{\log n/\log \log n}$'dir ve bu 1'e yakınsar. $n$'yi bölen $p \le \log n$ asalları, $\log n$'ye kadar olan bütün asallardan bazılarıdır. Demek ki @eq:ands-mertens-third gereğince
$$ \frac{\varphi(n)}{n} \ge (1 + o(1)) \prod_{p \le \log n} \Big( 1 - \frac1p \Big) = (1 + o(1))\, \frac{e^{-\gamma}}{\log \log n} . $$
Bu, alt limitin en az $e^{-\gamma}$ olduğunu gösterir.

Öteki yön için $N$, bütün $p \le y$ asallarının çarpımı olsun. O zaman $\frac{\varphi(N)}{N} = \frac{e^{-\gamma}}{\log y} (1 + o(1))$ ve $\log N = \theta(y)$'dir. $\theta(y) \le \psi(y) \le 4y$'dir. $\sqrt y$'nin üstündeki asallar ve @thm:cheb-bounds, büyük bütün $y$'ler için $\theta(y) \ge \big( \pi(y) - \sqrt y \big) \log \sqrt y \ge \frac y7$ verir. Demek ki $\log \log N = \log y + O(1)$'dir ve $y \to \infty$ iken $\frac{\varphi(N) \log \log N}{N} \to e^{-\gamma}$ olur.
:::

::: pitfall pit:ands-phi
Bu bir alt limittir, her $n$ için bir sınır değildir. $\varphi(n) \ge e^{-\gamma} \frac{n}{\log \log n}$ eşitsizliği tablodaki sayıların hepsi için yanlıştır. $e^{-\gamma}$'nın yerine $e^{-\gamma} - \varepsilon$ konursa, her $\varepsilon > 0$ ve bütün $n \ge n_0(\varepsilon)$ için doğrudur.
:::

::: check chk:ands-mertens
1. $\frac1p$'nin bütün $p \le 10^{100}$ asalları üzerinden toplamını kestirin.
2. $x \to \infty$ iken $\sum_{x < p \le x^2} \frac1p$'nin limitini bulun.
3. Tam sayıların hangi kesrinin $10^3$ ile $10^6$ arasında asal çarpanı yoktur? @eq:ands-mertens-third formülünü kullanın.
:::
