---
title: "Möbius fonksiyonu"
source: content/T3-analytic-number-theory/03-prime-number-theorem/06-anpt-mobius.md
source_hash: "03ef048e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu(n)$ değerleri $1$, $-1$ ve 0'dır. $10^6$'ya kadar, $\mu(n) \ne 0$ olan $607\,926$ sayı vardır. İki işaret birbirini neredeyse götürür: toplam 212'dir.

::: definition def:anpt-mertens-function (Mertens fonksiyonu)
Gerçek $x \ge 1$ için **Mertens fonksiyonu** (Mertens function) $M(x) = \sum_{n \le x} \mu(n)$'dir.
:::

| $x$ | $M(x)$ | $y \le x$ için en büyük $\lvert M(y) \rvert$ | $\sum_{n \le x} \frac{\mu(n)}{n}$ | $\sum_{n \le x} \frac{\Lambda(n) - 1}{n}$ |
| --- | --- | --- | --- | --- |
| $10$ | $-1$ | 2 | $0.090476$ | $-1.234318$ |
| $10^2$ | $1$ | 4 | $0.031132$ | $-1.201753$ |
| $10^3$ | $2$ | 12 | $0.004412$ | $-1.156719$ |
| $10^4$ | $-23$ | 43 | $-0.002083$ | $-1.152967$ |
| $10^5$ | $-48$ | 132 | $-0.000487$ | $-1.153884$ |
| $10^6$ | $212$ | 368 | $0.000201$ | $-1.154834$ |

Dördüncü sütun 0'a, sonuncusu da $-1.1544$ yakınında bir sayıya yakınsıyor gibi görünüyor. Onu $2\gamma = 1.154431\ldots$ ile karşılaştırın.

::: theorem thm:anpt-mobius ($\mu$ ve $\Lambda$ ile üç toplam)
(a) $x \to \infty$ iken $M(x) = o(x)$.

(b) $\sum_{n = 1}^\infty \frac{\mu(n)}{n}$ serisi yakınsar ve toplamı 0'dır.

(c) $\sum_{n = 1}^\infty \frac{\Lambda(n) - 1}{n}$ serisi yakınsar ve toplamı $-2\gamma$'dır.
:::

::: proof
(a) $a_n = 1 + \mu(n)$ sayıları 0, 1 ya da 2'dir, dolayısıyla $a_n \ge 0$ ve $A(x) = \lfloor x \rfloor + M(x) = O(x)$ olur. @prop:ands-first-series gereğince seri $F(s) = \zeta(s) + \frac{1}{\zeta(s)}$'dir. @lem:anpt-log-derivative ispatında, $g(s) = (s - 1)\, \zeta(s)$'nin, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık $U$ kümesi üzerinde sıfırı olmadığını gördük. Demek ki $\frac{1}{\zeta(s)} = \frac{s - 1}{g(s)}$, $U$ üzerinde holomorftur ve $F(s) - \frac{1}{s - 1}$ de öyledir. @thm:anpt-tauberian gereğince $\lfloor x \rfloor + M(x) \sim x$ olur. Demek ki $\frac{M(x)}{x} \to 0$'dır.

(b) Önce serinin yakınsadığını gösteriyoruz. $\mu(n)$ terimleri ve $\frac1t$ fonksiyonu ile kısmi toplama $\sum_{n \le x} \frac{\mu(n)}{n} = \frac{M(x)}{x} + \int_1^x \frac{M(t)}{t^2}\, dt$ verir. Birinci terim (a) gereğince 0'a yakınsar. İntegral, $a_n = \mu(n)$ ve $c = 0$ ile @thm:anpt-tauberian teoreminin (a) maddesi gereğince yakınsar: bu madde işaret koşulu gerektirmez ve $\frac{1}{\zeta(s)}$, $U$ üzerinde holomorftur.

Şimdi de değer. $\sum \mu(n) n^{-s}$ serisinin $s = 1$'de yakınsadığını biliyoruz. @thm:ands-convergence gereğince seri $[1, 2]$'deki gerçek $s$'ler için düzgün yakınsar, dolayısıyla toplamı orada süreklidir. $s > 1$ için toplam $\frac{1}{\zeta(s)}$'dir. Demek ki $\sum \frac{\mu(n)}{n} = \lim_{s \to 1} \frac{1}{\zeta(s)} = 0$'dır.

(c) $a_n = \Lambda(n) - 1$ olsun. O zaman $A(x) = \psi(x) - \lfloor x \rfloor = O(x)$'tir ve seri $-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s)$'dir. @lem:anpt-log-derivative gereğince bu, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur ve 1'deki değeri $-2\gamma$'dır. Demek ki @thm:anpt-tauberian teoreminin (a) maddesi $c = 0$ ile uygulanır ve $\int_1^\infty \frac{A(t)}{t^2}\, dt$ yakınsar. Ayrıca asal sayı teoremi gereğince $\frac{A(x)}{x} \to 0$'dır. (b)'deki gibi, kısmi toplama serinin yakınsadığını, @thm:ands-convergence da toplamının, fonksiyonun $s \to 1$ iken limiti olan $-2\gamma$ olduğunu gösterir.
:::

::: pitfall pit:anpt-abel
(b) ve (c)'de sıra önemlidir. $s \to 1$ iken $\frac{1}{\zeta(s)} \to 0$ olması, $\sum \frac{\mu(n)}{n}$'nin yakınsadığını göstermez. $a_n = (-1)^{n + 1}$ için $\sum a_n n^{-s}$ fonksiyonu $s \to 0$ iken $\frac12$'ye yakınsar, ama $1 - 1 + 1 - \cdots$ serisi ıraksar. Fonksiyonun değeri, toplamı ancak serinin yakınsadığını bildikten sonra verir.
:::

## Geri dönüş

Teoremin her maddesi asal sayı teoremini geri verir, dolayısıyla bu ifadelerin hepsi aynı güçtedir.

(c)'yi varsayın ve limiti $\ell$ olan $L(x) = \sum_{n \le x} \frac{\Lambda(n) - 1}{n}$ olsun. $t$ fonksiyonu ile kısmi toplama $\psi(x) - \lfloor x \rfloor = x L(x) - \int_1^x L(t)\, dt$ verir. Sağdaki iki terim de $\ell x + o(x)$'tir. Demek ki $\psi(x) \sim x$ olur. $\ell$'nin değerinin hiçbir rolü yoktur. Aynı yolla $m(x) = \sum_{n \le x} \frac{\mu(n)}{n}$ ile $M(x) = x\, m(x) - \int_1^x m(t)\, dt$ olur, dolayısıyla (b), (a)'yı verir.

(a)'dan $\psi(x) \sim x$'e olan adım daha uzundur, çünkü $\mu$ ve $\Lambda$ farklı fonksiyonlardır. Köprü şu özdeşliktir:
$$ \Lambda(n) - 1 = \sum_{ab = n} \mu(a)\, f(b) - 2\gamma\, \varepsilon(n) , \qquad f = \log - \tau + 2\gamma , $$ {#eq:anpt-mobius-bridge}
burada $\varepsilon(1) = 1$ ve $n > 1$ için $\varepsilon(n) = 0$'dır. Özdeşlik, $\mu * \log = \Lambda$, $\mu * \tau = \mathbf{1}$ ve $\mu * \mathbf{1} = \varepsilon$ olduğu için geçerlidir. @eq:ands-log-factorial ve @thm:ands-divisor gereğince $f(b)$'nin $x$'e kadar toplamı yalnızca $O(\sqrt x)$'tir. Demek ki hiperbol yöntemi (@lem:ands-hyperbola), $\mu$'nün küçük toplamlarını ve $f$'nin küçük toplamlarını birlikte kullanabilir. Bunu @exr:anpt-mobius-to-psi alıştırmasında yaparsınız.

## M(x) ne kadar küçüktür?

Tabloda $M(x)$'in altı değeri var, @fig:anpt-mobius içinde ise $10^6$'ya kadar bütün değerleri.

::: figure fig:anpt-mobius {fig=t3-anpt-mobius width=0.95}
$x \le 10^6$ için Mertens fonksiyonu $M(x)$ ve $\sqrt x$ ile $-\sqrt x$ eğrileri (kesikli). Bu aralıkta bütün $x > 1$ için $\lvert M(x) \rvert < \sqrt x$'tir.
:::

Resim $M(x) = o(x)$'ten çok daha fazlasını gösteriyor. Ne sonuç çıkarabiliriz? Her $\varepsilon > 0$ için bir $M(x) = O_\varepsilon(x^{1/2 + \varepsilon})$ sınırı, $\frac{1}{\zeta(s)} = s \int_1^\infty M(x)\, x^{-s - 1}\, dx$ integralinin $\sigma > \frac12$ için yakınsadığını gösterirdi. O zaman $\zeta(s)$'nin orada sıfırı olmazdı. Bu, Riemann hipotezidir ve Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, bir ispat öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Bölüm 12, $M(x)$'e geri döner ve $10^6$'ya kadar bir tablonun zayıf bir kanıt olduğunu gösterir.

::: check chk:anpt-mobius
1. $M(10)$'u ve $\sum_{n \le 10} \frac{\mu(n)}{n}$'yi elle hesaplayın.
2. $\mu(n)$'nin ortalama değeri 0'dır. Bu, asal çarpanlarının sayısı çift olan ve tek olan karesiz sayılar hakkında ne söyler?
3. $\Lambda(n) - 1$'in yerine $\Lambda(n) - 1 - \mu(n)$ koyarsanız (c)'de hangi sabiti elde edersiniz?
:::
