---
title: "Dirichlet teoremi"
source: content/T3-analytic-number-theory/05-primes-in-progressions/05-anpr-dirichlet.md
source_hash: "4be33cf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

4 modülündeki iki sınıfın asalları üzerinden $\frac{\log p}{p}$'yi toplayın. Mertens'e göre bütün $p \le x$ asalları üzerinden toplam $\log x + O(1)$'dir.

| $x$ | 1 sınıfı, eksi $\frac12 \log x$ | 3 sınıfı, eksi $\frac12 \log x$ |
| --- | --- | --- |
| $10^2$ | $-1.0138$ | $-0.5685$ |
| $10^3$ | $-1.0860$ | $-0.5589$ |
| $10^4$ | $-1.0991$ | $-0.5670$ |
| $10^5$ | $-1.1083$ | $-0.5669$ |
| $10^6$ | $-1.1120$ | $-0.5665$ |

Sütunlar sınırlı kalır. Demek ki her sınıf $\log x$'in yarısını alır ve @fig:anpr-mertens içinde iki toplam, iki paralel doğruya yakındır. Teorem, bunun her modül için geçerli olduğunu söyler.

::: figure fig:anpr-mertens {fig=t3-anpr-mertens width=0.85}
$\frac{\log p}{p}$'nin 4 modülündeki 1 sınıfında (düz çizgi) ve 3 sınıfında (kesikli) bulunan $p \le x$ asalları üzerinden toplamı; $x$ ekseni logaritmiktir. Noktalı doğruların $\log x$'e göre eğimi $\frac12$'dir.
:::

::: theorem thm:anpr-dirichlet (Hızıyla birlikte Dirichlet teoremi)
$q \ge 1$ ve $\gcd(a, q) = 1$ olsun. O zaman $x \ge 2$ için şu geçerlidir:
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac{\log p}{p} = \frac{\log x}{\varphi(q)} + O_q(1) . $$ {#eq:anpr-dirichlet}
Özel olarak, $q$ modülündeki $a$ sınıfı sonsuz sayıda asal içerir.
:::

::: proof
*Adım 1: $\chi$ ve $\log$ içeren bir toplam.* $\chi \ne \chi_0$ olsun. @prop:anch-l-basic gereğince $L(s, \chi)$ serisi $\sigma > 0$ için yakınsar ve @thm:ands-convergence gereğince onun terim terim türevini alabiliriz. Demek ki $\sum \frac{\chi(n) \log n}{n}$ yakınsar ve kısmi toplamları $O_q(1)$'dir.

*Adım 2: $L(1, \chi)$ çarpanı ortaya çıkar.* $\log n = \sum_{d \mid n} \Lambda(d)$'dir (@ex:arf-mangoldt-inversion). $n = dm$ yazın ve $\chi(dm) = \chi(d) \chi(m)$ eşitliğini kullanın:
$$ \sum_{n \le x} \frac{\chi(n) \log n}{n} = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} \sum_{m \le x/d} \frac{\chi(m)}{m} . $$
$s = 1$ ile @eq:anch-l-tail gereğince iç toplam, en çok $\frac{q d}{x}$ hatayla $L(1, \chi)$'dir. @eq:anpt-psi-bound gereğince hataların toplamı en çok $\frac qx \sum_{d \le x} \Lambda(d) = \frac{q\, \psi(x)}{x} \le 4q$'dur. Demek ki
$$ L(1, \chi) \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} = O_q(1) . $$ {#eq:anpr-times-l}

*Adım 3: bölme.* @thm:anpr-nonvanishing gereğince $L(1, \chi) \ne 0$'dır. Buna ihtiyaç duyulan biricik yer burasıdır. Böleriz ve her $\chi \ne \chi_0$ için
$$ \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} = O_q(1) . $$ {#eq:anpr-chi-lambda}

*Adım 4: esas karakter.* Mertens'e göre (@eq:ands-mertens-first) $\frac{\Lambda(n)}{n}$'nin bütün $n \le x$ üzerinden toplamı $\log x + O(1)$'dir. $\gcd(n, q) > 1$ ve $\Lambda(n) \ne 0$ olan $n$'ler, $p \mid q$ asallarının kuvvetleridir. Bunların katkısı en çok $\sum_{p \mid q} \frac{\log p}{p - 1} = O_q(1)$'dir. Demek ki $\sum_{n \le x} \frac{\chi_0(n) \Lambda(n)}{n} = \log x + O_q(1)$ olur.

*Adım 5: bir sınıf.* @eq:anch-class-sum diklik bağıntısı şunu verir:
$$ \sum_{\substack{n \le x \\ n \equiv a \, (q)}} \frac{\Lambda(n)}{n} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_{n \le x} \frac{\chi(n) \Lambda(n)}{n} = \frac{\log x}{\varphi(q)} + O_q(1) . $$
$k \ge 2$ olan $p^k$ kuvvetlerinin katkısı en çok $\sum_p \frac{\log p}{p(p - 1)}$'dir ve bu sonlu bir sabittir. Bunlar olmadan @eq:anpr-dirichlet elde edilir. Sağ taraf sınırlı değildir, dolayısıyla sınıfta sonsuz sayıda asal vardır.
:::

::: example ex:anpr-four (q = 4 için bir sayfalık ispat)
$\chi = \chi_{-4}$ olsun; yani $n \equiv 1, 3 \pmod 4$ için $\chi(n) = 1, -1$ ve çift sayı olan $n$'ler için $\chi(n) = 0$'dır.

$\sum \frac{\chi(m)}{m} = 1 - \frac13 + \frac15 - \cdots$ serisi alternedir ve terimlerinin büyüklüğü azalır. Demek ki $L$ toplamı en az $1 - \frac13 = \frac23$'tür. $m > y$ olan parçanın büyüklüğü en çok atılan ilk terim kadardır, dolayısıyla en çok $\frac1y$'dir.

$\sum \frac{\chi(n) \log n}{n} = -\frac{\log 3}{3} + \frac{\log 5}{5} - \cdots$ serisi de alternedir. Terimlerinin büyüklüğü azalır, çünkü $\frac{\log t}{t}$, $t \ge e$ için azalır. Demek ki bütün kısmi toplamlar $-\frac{\log 3}{3}$ ile 0 arasındadır.

$\log n = \sum_{d \mid n} \Lambda(d)$ ve $T(x) = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d}$ yazın. Adım 2'deki gibi
$$ -\frac{\log 3}{3} \le \sum_{n \le x} \frac{\chi(n) \log n}{n} = L \, T(x) + R , \qquad |R| \le \sum_{d \le x} \frac{\Lambda(d)}{d} \cdot \frac dx = \frac{\psi(x)}{x} \le 4 . $$
Demek ki $|L\, T(x)| \le 4 + \frac{\log 3}{3} < 4.4$ ve her $x \ge 1$ için $|T(x)| \le \frac32 \cdot 4.4 = 6.6$ olur.

$U(x)$, $\frac{\Lambda(n)}{n}$'nin tek sayı olan $n \le x$ üzerinden toplamı olsun. Bu, $\log x + O(1)$'dir, çünkü 2'nin kuvvetleri en çok $\log 2$ verir. 1 ve 3 sınıfları üzerinden toplamlar $\frac12 (U(x) \pm T(x))$'tir, dolayısıyla ikisi de $\frac12 \log x + O(1)$'dir. $k \ge 2$ olan $p^k$ kuvvetlerinin toplamı sonludur, dolayısıyla iki sınıfın her biri sonsuz sayıda asal içerir.
:::

## 1/p'nin toplamı

::: corollary cor:anpr-mertens (Bir sınıf için ikinci Mertens teoremi)
$q \ge 1$ ve $\gcd(a, q) = 1$ olsun. Öyle bir $B(q, a)$ gerçek sabiti vardır ki $x \ge 2$ için şu geçerlidir:
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac1p = \frac{\log\log x}{\varphi(q)} + B(q, a) + O_q\Big( \frac{1}{\log x} \Big) . $$ {#eq:anpr-mertens}
:::

::: proof
$S(t)$, @eq:anpr-dirichlet içindeki $t$'ye kadar olan toplam olsun ve $t \ge 2$ için $\rho(t) = O_q(1)$ olmak üzere $S(t) = \frac{\log t}{\varphi(q)} + \rho(t)$ yazın. $\frac{1}{\log t}$ fonksiyonuyla kısmi toplama (@thm:ands-partial-summation) gereğince
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac1p = \frac{S(x)}{\log x} + \int_2^x \frac{S(t)}{t \log^2 t} \, dt = \frac{1}{\varphi(q)} + \frac{\rho(x)}{\log x} + \frac{\log\log x - \log\log 2}{\varphi(q)} + \int_2^x \frac{\rho(t)}{t \log^2 t} \, dt . $$
Son integral $x \to \infty$ için yakınsar ve $x$'in üstündeki parça $O_q\big( \frac{1}{\log x} \big)$'tir. Demek ki @eq:anpr-mertens, $B(q, a) = \frac{1 - \log\log 2}{\varphi(q)} + \int_2^\infty \frac{\rho(t)}{t \log^2 t}\, dt$ ile geçerlidir.
:::

$q = 4$ için sabitler $B(4, 1) = -0.286742\ldots$ ve $B(4, 3) = 0.048239\ldots$'dur (@sec:anpr-computing). Bütün $B(q, a)$'ların toplamı, Mertens'in $B = 0.261497\ldots$ sabitiyle, $B - \sum_{p \mid q} \frac1p$'dir.

::: pitfall pit:anpr-rate
@eq:anpr-dirichlet eşitliği, sınıfların $x$'e kadar olan asallardaki paylarının eşit olduğunu göstermez. $\frac x{10}$ ile $x$ arasındaki asallar, bütün sınıflar üzerinden toplama yalnızca yaklaşık $\log 10$ ekler, dolayısıyla bir $O_q(1)$ hatası onları gizleyebilir. Sonraki kısım $s = 1$ noktasından fazlasını gerektirir.
:::

::: check chk:anpr-dirichlet
1. Bir $\chi$ için $L(1, \chi) = 0$ ise @thm:anpr-dirichlet teoreminin ispatının hangi parçası bozulur? Hangi eşitlikler doğru kalır?
2. @cor:anpr-mertens sonucundan, $\sum_{p \le x} \frac{\chi_{-4}(p)}{p}$'nin bir limiti olduğunu çıkarın. Bu limit nedir?
3. @thm:anpr-dirichlet teoreminde $\gcd(a, q) = 1$ neden gereklidir?
:::
