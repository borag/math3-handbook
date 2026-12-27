---
title: "Kritik doğrunun sağında ortalama değerler"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/07-anzf-mean-square.md
source_hash: "c241374f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\zeta(\sigma + it)$'nin olağan büyüklüğünü bulmak, en büyük değerini bulmaktan kolaydır. Tabloda $|\zeta(\sigma + it)|^2$'nin $1 \le t \le T$ üzerinden ortalaması vardır.

| $\sigma$ | $T = 10$ | $T = 100$ | $T = 1000$ | $\zeta(2\sigma)$ |
|---|---|---|---|---|
| $2$ | $0.988$ | $1.073$ | $1.082$ | $1.0823$ |
| $1$ | $0.965$ | $1.508$ | $1.623$ | $1.6449$ |
| $\frac34$ | $0.963$ | $1.954$ | $2.384$ | $2.6124$ |
| $\frac12$ | $0.971$ | $2.974$ | $5.216$ | yok |

İlk üç satırda ortalama $\zeta(2\sigma)$'ya yakınsar; küçük $\sigma$ için daha yavaş. Son satırda ortalama büyür. $\zeta(2\sigma) = \sum n^{-2\sigma}$ nereden gelir? Bu, karelerin bir toplamıdır. Farklı $n$'lerin $n^{-it}$ dalgaları dik vektörler gibi davranır ve Pisagor teoremi katsayıların karelerinin toplamını verir.

::: proposition prop:anzf-mean-dirichlet (Bir Dirichlet serisinin kareler ortalaması)
$\sum_n |a_n| n^{-\sigma} < \infty$ ve $F(t) = \sum_n a_n n^{-\sigma - it}$ olsun. O zaman
$$ \lim_{T \to \infty} \frac1T \int_1^T |F(t)|^2 \, dt = \sum_{n = 1}^\infty |a_n|^2 n^{-2\sigma} . $$ {#eq:anzf-mean-dirichlet}
:::

::: proof
$F(t) \overline{F(t)} = \sum_{m, n} a_m \overline{a_n} (mn)^{-\sigma} \big( \frac nm \big)^{it}$ çift serisi mutlak ve $t$'ye göre düzgün yakınsar, dolayısıyla onu terim terim integralleyebiliriz. $m = n$ için dalganın ortalaması $1$'e yakınsar. $m \neq n$ için $(\frac nm)^{it}$'nin integrali mutlak değerce en çok $\frac{2}{|\log(n/m)|}$'dir, dolayısıyla ortalama $0$'a yakınsar. Bütün ortalamalar mutlak değerce en çok $1$'dir. $T$ değişkenindeki M-testi gereğince limit terim terim alınabilir.
:::

Bu, birinci satırı ve bütün $\sigma > 1$'leri ispatlar. $\sigma \le 1$ için seri mutlak yakınsamaz. Bunun yerine @lem:anzf-approximation içindeki sonlu toplamı alır ve $m \neq n$ olan terimleri hesaba katarız.

::: lemma lem:anzf-off-diagonal (Köşegen dışındaki terimler)
$\frac12 < \sigma \le 1$ ve $X \ge 2$ olsun. O zaman
$$ D(X) = \sum_{1 \le m < n \le X} \frac{1}{(mn)^\sigma \log(n/m)} = O\big( X^{2 - 2\sigma} \log^2 X \big) $$
ve buradaki sabit mutlaktır.
:::

::: proof
*$m < \frac n2$ olan terimler.* Burada $\log\frac nm > \log 2$'dir. $n \le X$ için $n^{-\sigma} = n^{1 - \sigma} \cdot \frac1n \le \frac{X^{1 - \sigma}}{n}$'dir. Demek ki bu terimler en çok $\frac{1}{\log 2} \big( \sum_{n \le X} n^{-\sigma} \big)^2 \le \frac{1}{\log 2} X^{2 - 2\sigma} (1 + \log X)^2$ ekler.

*$\frac n2 \le m < n$ olan terimler.* $1 \le r \le \frac n2$ olmak üzere $m = n - r$ koyun. O zaman $\log\frac nm = -\log(1 - \frac rn) \ge \frac rn$ ve $m^{-\sigma} \le 2 n^{-\sigma}$'dır. Demek ki bu terimler en çok şunu ekler:
$$ \sum_{n \le X} \frac{2}{n^{2\sigma}} \sum_{r \le n} \frac nr \le 2 (1 + \log X) \sum_{n \le X} \frac{n^{2 - 2\sigma}}{n} \le 2 X^{2 - 2\sigma} (1 + \log X)^2 . $$
:::

::: theorem thm:anzf-mean-square (Kritik doğrunun sağında kareler ortalaması)
Sabit tutulan her $\sigma > \frac12$ için,
$$ \lim_{T \to \infty} \frac1T \int_1^T |\zeta(\sigma + it)|^2 \, dt = \zeta(2\sigma) . $$ {#eq:anzf-mean-square}
:::

::: proof
$\frac12 < \sigma \le 1$ olsun. Bütün sabitler $\sigma$'ya bağlı olabilir. $T \ge 2$ için $[T, 2T]$ üzerindeki integrali hesaplar, sonra böyle aralıkları toplarız.

*Bir aralık.* $T \le t \le 2T$ için @lem:anzf-approximation lemmasını $x = T$ ile kullanın. $\frac{T^{1 - s}}{s - 1}$ teriminin büyüklüğü en çok $\frac{T^{1 - \sigma}}{T}$'dir. Demek ki $P(t) = \sum_{n \le T} n^{-\sigma - it}$ ve $E(t) = O(T^{-\sigma})$ ile $\zeta(\sigma + it) = P(t) + E(t)$'dir. $|P|^2 = P \overline{P}$ çarpımını açın ve integralleyin. $m = n$ olan terimler $T \sum_{n \le T} n^{-2\sigma} = T \zeta(2\sigma) + O(T^{2 - 2\sigma})$ verir. $m \neq n$ olan terimler mutlak değerce en çok $4 D(T)$ verir, çünkü $(\frac nm)^{it}$'nin her integrali $m < n$ için mutlak değerce en çok $\frac{2}{\log(n/m)}$'dir. @lem:anzf-off-diagonal ve $2 - 2\sigma < 1$ gereğince
$$ \int_T^{2T} |P(t)|^2 \, dt = T \zeta(2\sigma) + O\big( T^{2 - 2\sigma} \log^2 T \big) = T \zeta(2\sigma) + o(T) . $$
Üstelik $\int_T^{2T} |E|^2 = O(T^{1 - 2\sigma})$'dır. Cauchy ve Schwarz eşitsizliği gereğince karışık terimler en çok $2 \big( \int |P|^2 \int |E|^2 \big)^{1/2} = O(T^{1 - \sigma})$'dır. Demek ki $\int_T^{2T} |\zeta(\sigma + it)|^2 \, dt = T \zeta(2\sigma) + o(T)$'dir.

*Bütün aralıklar.* $\varepsilon > 0$ olsun ve $U_0$'ı, $U \ge U_0$ için $[U, 2U]$'nun hatası en çok $\varepsilon U$ olacak biçimde seçin. $[1, T]$'yi, sol uç $U$ en az $U_0$ olduğu sürece, $[\frac T2, T], [\frac T4, \frac T2], \dots$ aralıklarına kesin. Uzunlukların toplamı $T + O_\varepsilon(1)$'dir, hataların toplamı en çok $\varepsilon T$'dir ve integralin geri kalanı $O_\varepsilon(1)$'dir. Demek ki büyük $T$ için ortalamanın $\zeta(2\sigma)$'dan farkı en çok $2\varepsilon$'dur. $\sigma > 1$ için $a_n = 1$ ile @prop:anzf-mean-dirichlet önermesini kullanın.
:::

Demek ki büyük değerler seyrektir. $|\zeta(\sigma + it)| \ge V$ olan $t \in [1, T]$'lerin kümesinin uzunluğu en çok $\big( \zeta(2\sigma) + o(1) \big) \frac{T}{V^2}$'dir. $\sigma = \frac12$ için ispat iki yerde çöker: $\sum n^{-2\sigma}$, $\log T$ gibi büyür ve $D(T)$ için sınır $T$'den büyüktür. Kısım 10.6, daha ince bir araçla, $[1, T]$ üzerindeki integralin $T \log T$'ye asimptotik olarak eşit olduğunu ispatlar.

::: check chk:anzf-mean-square
1. Büyük $T$ için $|\zeta(2 + it)|^2$'nin ortalaması $\pi$ cinsinden nedir?
2. İspatta $x = T$ neden bütün $t \le 2T$'ler için yeterince büyüktür?
3. @prop:anzf-mean-dirichlet içindeki hangi $a_n$'ler $1/|\zeta(2 + it)|^2$'nin ortalamasını verir?
:::
