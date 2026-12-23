---
title: "Çözümler"
source: content/T3-analytic-number-theory/01-dirichlet-series/solutions.md
source_hash: "5172a76a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ands-opening
1. $\zeta(s)^2$'de katsayı $\tau(12) = 6$'dır. $\zeta(s)^3$'te katsayı, $abc = 12$ olan $(a, b, c)$ üçlülerinin sayısıdır. 2 asalının 2 üssü üç sayı arasında 6 yolla, 3 asalının 1 üssü 3 yolla paylaşılır, dolayısıyla 18 tane vardır.
2. $\tau$'nun 205 yakınındaki ortalaması yaklaşık $\log 205 + 2\gamma = 6.48$'dir. Demek ki yaklaşık $1098 + 65 = 1163$ bekleriz.
3. $a^{-s}$ ile $b \cdot b^{-s}$'nin çarpımı $b\, (ab)^{-s}$'dir. Demek ki $n^{-s}$'nin katsayısı, $n$'nin $b$ bölenlerinin toplamıdır ve dizi $\sigma(n)$'dir.
:::

::: answer chk:ands-partial-summation
1. Sol taraf $1 + 4 + 9 = 14$'tür. Sağda $A(3) f(3) = 27$ ve $\int_1^3 \lfloor t \rfloor \cdot 2t\, dt = (4 - 1) + 2(9 - 4) = 13$'tür ve $27 - 13 = 14$'tür.
2. Birincisi $C = 6$ ile doğrudur. İkincisi yanlıştır, çünkü $5x$ sınırlı değildir. Üçüncüsü doğrudur, çünkü oran $1 + \frac5x$'tir.
3. $a_n = \frac1n$, $f(t) = \log t$ ve, $\lvert E(t) \rvert \le \frac1t$ olmak üzere, $H(t) = \log t + \gamma + E(t)$ alın. O zaman toplam $H(x) \log x - \int_1^x \frac{H(t)}{t}\, dt$'dir. $\gamma$'lı terimler birbirini götürür. Geriye kalanlar $\log^2 x - \frac12 \log^2 x = \frac12 \log^2 x$, $E(x) \log x = O(\frac{\log x}{x})$ terimi ve $-\int_1^x \frac{E(t)}{t}\, dt$'dir. Son integral yakınsar ve $x$'ten sonraki parçası en çok $\frac1x$'tir. Demek ki toplam, $x \ge 2$ için, $\frac12 \log^2 x + c + O(\frac{\log x}{x})$'tir.
:::

::: answer chk:ands-convergence
1. $1 \le \sigma_c \le 2$, dolayısıyla $1 \le \sigma_a \le 3$.
2. Terimler mutlak değerce en çok $5 n^{1/2 - \sigma}$'dır. Demek ki seri $\sigma > \frac32$ için yakınsar ve orada mutlak yakınsar.
3. Burada $0 \le A(x) \le 1$'dir. Demek ki mutlak değer en çok $\lvert s \rvert \int_1^\infty x^{-\sigma - 1}\, dx = \frac{\lvert s \rvert}{\sigma}$'dır.
:::

::: answer chk:ands-uniqueness
1. Fonksiyon $\zeta(s)$'dir, dolayısıyla dizi sabit 1'dir. Özdeşlik $\tau * \mu = \mathbf{1}$'dir; bu, $\tau = \mathbf{1} * \mathbf{1}$ için Möbius ters çevirmesidir.
2. Katsayılar $\mu * \mu$'nünkilerdir. Bunlar $1$, sonra $2\mu(1)\mu(2) = -2$ ve $2\mu(1)\mu(3) = -2$'dir; $n = 4$ için $2\mu(1)\mu(4) + \mu(2)^2 = 1$ elde ederiz.
3. Hayır. @thm:ands-uniqueness ispatının gösterdiği gibi, gerçek $s \to \infty$ için bir Dirichlet serisi $a_1$'e yakınsar. Ama $\sin s$'nin limiti yoktur.
:::

::: answer chk:ands-euler-product
1. Yalnızca 2'deki çarpan değişir: $\frac{1}{1 - 2^{-s}}$ yerine 1 olur. Seri $(1 - 2^{-s})\, \zeta(s)$'dir.
2. $k$ çift sayıysa $p^k$'de 1, $k$ tek sayıysa 0'dır. Demek ki fonksiyon karelerde 1, başka yerlerde 0'dır ve serisi $\zeta(2s)$'dir.
3. Seri $\zeta(s) \cdot \frac{1}{\zeta(2s)}$'dir. Demek ki $g(d^2) = \mu(d)$ ve $n$ bir kare değilse $g(n) = 0$ olmak üzere $\mu^2 = \mathbf{1} * g$'dir.
:::

::: answer chk:ands-landau
1. Hayır. $\lambda(n)$ sayıları istenildiği kadar büyük $n$ için her iki işareti de alır, dolayısıyla lemma uygulanamaz.
2. Sonlu bir $\sigma_c$ bir tekillik olurdu. Seri bir yerde yakınsar, çünkü $F$ onun toplamıdır. Demek ki $\sigma_c = -\infty$'dur ve seri her yerde yakınsar.
3. $b = \sigma_c + 1$ merkezi ve $c = \sigma_c - \delta$ noktası, $\sigma_c$'nin bir gerçek sayı olmasını gerektirir. $\sigma_c = -\infty$ ise fonksiyonun tekil olabileceği bir nokta yoktur.
:::

::: answer chk:ands-mean-values
1. Birinci toplam $\lfloor \frac{10}{1} \rfloor + \lfloor \frac{10}{2} \rfloor = 15$'tir. İkincisi $10 + 5 + 3 + 2 + 2 = 22$'dir. Çarpım $2 \cdot 5 = 10$'dur. Demek ki $D(10) = 15 + 22 - 10 = 27$'dir.
2. $n$ tek sayıysa $f(n) = 1$, $n$ çift sayıysa $f(n) = 1 - 1 = 0$'dır. Ortalama değer $1 - \frac12 = \frac12$'dir.
3. Chebyshev sınırları, $\Lambda$'nın ortalaması olan $\frac{\psi(x)}{x}$'in $x \ge 2$ için iki pozitif sabit arasında kaldığını söyler. Bir limiti olduğunu söylemezler. Limitin var ve 1 olduğu, Bölüm 3'ün asal sayı teoremidir.
:::

::: answer chk:ands-mertens
1. $\log \log 10^{100} + B = \log 230.26 + 0.2615 = 5.70$. Hata terimi küçüktür, çünkü $\frac{1}{\log x}$, $0.004$'tür.
2. Fark $\log \log x^2 - \log \log x + O(\frac{1}{\log x}) = \log 2 + O(\frac{1}{\log x})$'tir. Limit $\log 2$'dir.
3. Bu, $1 - \frac1p$'nin bu asallar üzerinden çarpımıdır, yani yaklaşık $\frac{\log 10^3}{\log 10^6} = \frac12$'dir. Kesin çarpım $0.5019$'dur.
:::

::: answer chk:ands-computing
1. $\sqrt{122}$'ye kadar olan asallar 2, 3, 5, 7 ve 11'dir. $120 = 2^3 \cdot 3 \cdot 5$ için geri kalan 1'dir; $\tau = 16$ ve $\mu = 0$'dır. $121 = 11^2$ için geri kalan 1'dir; $\tau = 3$ ve $\mu = 0$'dır, yalnız bir asal olduğu için de $\Lambda = \log 11$'dir. 122 için geri kalan 61'dir, bir asaldır, dolayısıyla $\tau = 4$ ve $\mu = 1$'dir.
2. $\tau(n)$ değeri $e$ üssünü gerektirir. Bütün bölmelerden sonra geri kalan, $\sqrt v$'nin üstünde bir asal daha olup olmadığını gösterir.
3. İki terim: $k = 2$ ve $k = 3$. $\frac1k \sum_{p > 1000} p^{-k}$ toplamı $k = 2$ için $6 \cdot 10^{-5}$, $k = 3$ için $2 \cdot 10^{-8}$'dir. $k = 4$ terimi 0'dır ve $k = 5$ terimi yaklaşık $7 \cdot 10^{-15}$'tir.
:::

## Alıştırmalar

::: solution exr:ands-abscissas
$a_n = (-1)^n$ için, ters işaretli alterne seri vardır, dolayısıyla $\sigma_c = 0$ ve $\sigma_a = 1$'dir.

$a_n = \log n$ için seri $s = 1$'de ıraksar, çünkü $n \ge 3$ için $\frac{\log n}{n} \ge \frac1n$'dir. $\sigma > 1$ için, $0 < \varepsilon < \sigma - 1$ olan bir $\varepsilon$ seçin. O zaman $\log n = O_\varepsilon(n^\varepsilon)$ olur ve seri mutlak yakınsar. Demek ki $\sigma_c = \sigma_a = 1$'dir.

$a_n = 2^{-n}$ için $2^{-n} n^{-\sigma}$ terimlerinin toplamı her gerçek $\sigma$ için yakınsar. Demek ki $\sigma_c = \sigma_a = -\infty$'dur.
:::

::: solution exr:ands-squarefree-series
Her iki fonksiyon da mutlak değeri en çok 1 olan çarpımsal fonksiyonlardır, dolayısıyla seriler $\sigma > 1$ için mutlak yakınsar. $X = p^{-s}$ ile çarpanlar şunlardır:
$$ 1 + X = \frac{1 - X^2}{1 - X} , \qquad 1 - X + X^2 - \cdots = \frac{1}{1 + X} = \frac{1 - X}{1 - X^2} . $$
Demek ki $\mu(n)^2$'nin serisi $\frac{\zeta(s)}{\zeta(2s)}$, $\lambda(n)$'nin serisi $\frac{\zeta(2s)}{\zeta(s)}$'dir. Çarpımları 1'dir. @thm:ands-product ve @thm:ands-uniqueness gereğince $\mu^2 * \lambda = \varepsilon$'dur, dolayısıyla iki fonksiyon evrişimde birbirinin tersidir.
:::

::: solution exr:ands-sqrt-sum
$a_n = 1$ ve $f(t) = \sqrt t$ alın. $\lfloor t \rfloor = t - \{t\}$ ile şunu elde ederiz:
$$ \sum_{n \le x} \sqrt n = \lfloor x \rfloor \sqrt x - \int_1^x \frac{\lfloor t \rfloor}{2 \sqrt t}\, dt = x^{3/2} - \{x\} \sqrt x - \frac{x^{3/2} - 1}{3} + \int_1^x \frac{\{t\}}{2 \sqrt t}\, dt . $$
Son integral 0 ile $\sqrt x - 1$ arasındadır. Demek ki toplam $\frac23 x^{3/2} + \frac13 - \{x\} \sqrt x + O(\sqrt x)$'tir; iddia budur. $x = 100$ için toplam $671.463$'tür ve $\frac23 \cdot 1000 = 666.667$'dir. $4.80$ farkı yaklaşık $\frac12 \sqrt x$'tir, çünkü $\{t\}$ ortalama olarak $\frac12$'dir.
:::

::: solution exr:ands-loglog
$a_n = \frac1n$, $m = 2$ ve $f(t) = \frac{1}{\log t}$ alın. O zaman $\lvert E(t) \rvert \le \frac1t$ olmak üzere $A(t) = H(t) - 1 = \log t + \gamma - 1 + E(t)$ ve $f'(t) = -\frac{1}{t \log^2 t}$'dir. Demek ki
$$ \sum_{2 \le n \le x} \frac{1}{n \log n} = \frac{A(x)}{\log x} + \int_2^x \frac{dt}{t \log t} + (\gamma - 1) \int_2^x \frac{dt}{t \log^2 t} + \int_2^x \frac{E(t)}{t \log^2 t}\, dt . $$
Birinci integral $\log \log x - \log \log 2$, ikincisi $\frac{1}{\log 2} - \frac{1}{\log x}$'tir. $\frac{\gamma - 1}{\log x}$'li iki terim birbirini götürür. Üçüncü integral $x \to \infty$ iken yakınsar ve $x$'ten sonraki parçası en çok $\frac{1}{\log^2 x} \int_x^\infty \frac{dt}{t^2} = \frac{1}{x \log^2 x}$'tir. Demek ki toplam $\log \log x + c + O(\frac{1}{x \log x})$'tir; burada
$$ c = 1 - \log \log 2 + \frac{\gamma - 1}{\log 2} + \int_2^\infty \frac{E(t)}{t \log^2 t}\, dt . $$
Bir program $c = 0.79468$ verir.
:::

::: solution exr:ands-gap
$\delta = 0$ için, $\sigma_c = \sigma_a = 1$ olan $\zeta(s)$'yi alın. $\delta = 1$ için alterne seriyi alın. $0 < \delta < 1$ için $a_n = (-1)^{n + 1} + n^{-\delta}$ olsun; bu, alterne seri ile $\zeta(s + \delta)$'nın toplamıdır.

Alterne seri $\sigma > 0$ için yakınsar; $\zeta(s + \delta)$'nın serisi $\sigma > 1 - \delta$ için yakınsar, $\sigma < 1 - \delta$ için ıraksar. Demek ki toplam $\sigma > 1 - \delta$ için yakınsar. $0 < \sigma < 1 - \delta$ için iki seriden biri yakınsar, öteki yakınsamaz, dolayısıyla toplam ıraksar. Bu, $\sigma_c = 1 - \delta$ verir. Büyük $n$ için $\frac12 \le \lvert a_n \rvert \le 2$'dir. Demek ki mutlak değerlerin serisi ancak ve ancak $\zeta(\sigma)$'nın serisi yakınsıyorsa yakınsar ve $\sigma_a = 1$'dir. Uzaklık $\delta$'dır.
:::

::: solution exr:ands-growth
$L$ sağdaki üst limit olsun.

Birincisi, $L \ge 0$'dır. $A(x) \to 0$ ise $\sum a_n$ yakınsar. Yakınsamadığına göre, sonsuz sayıda $n$ için $\lvert A(n) \rvert \ge c$ olan bir $c > 0$ vardır. Bu $n$'ler için oran en az $\frac{\log c}{\log n}$'dir ve bu 0'a yakınsar.

İkincisi, $L \le \sigma_c$'dir. $\sigma_c$'nin sonlu olduğunu varsayabiliriz. Her $\theta > \sigma_c \ge 0$ için, @prop:ands-integral-formula gereğince $A(x) = O(x^\theta)$'dır. Demek ki bütün bu $\theta$'lar için $L \le \theta$'dır.

Üçüncüsü, $\sigma_c \le L$'dir. $L$'nin sonlu olduğunu varsayabiliriz. $\sigma > \theta > L$ olsun. O zaman $\theta > 0$'dır ve büyük bütün $x$'ler için $\lvert A(x) \rvert \le x^\theta$'dır. Demek ki bütün $x \ge 1$ için $\lvert A(x) \rvert \le C x^\theta$'dır. Şu eşitlikte
$$ \sum_{n \le x} \frac{a_n}{n^\sigma} = \frac{A(x)}{x^\sigma} + \sigma \int_1^x \frac{A(u)}{u^{\sigma + 1}}\, du $$
birinci terim 0'a yakınsar ve integral yakınsar. Demek ki seri her gerçek $\sigma > L$'de yakınsar.

$a_n = 2^{-n}$ için toplam yakınsar ve $A(x) \to 1$'dir. Demek ki sağ taraf 0'dır, ama $\sigma_c = -\infty$'dur. Yakınsak bir seri için, @eq:ands-tail-formula eşitliğindeki gibi, $A(x)$'in yerini $\sum_{n > x} a_n$ kuyruğu almalıdır.
:::

::: solution exr:ands-phi-mean
1. @prop:arf-phi-mobius gereğince $\frac{\varphi(n)}{n} = \sum_{d \mid n} \frac{\mu(d)}{d}$'dir. Demek ki $g(d) = \frac{\mu(d)}{d}$ ile @thm:ands-mean-value teoreminin durumundayız ve @eq:ands-mean-sum gereğince
$$ \sum_{n \le x} \frac{\varphi(n)}{n} = x \sum_{d \le x} \frac{\mu(d)}{d^2} + O\Big( \sum_{d \le x} \frac1d \Big) = \frac{6}{\pi^2}\, x + O(\log x) . $$
Burada $\sum_{d > x} \frac{1}{d^2} \le \frac2x$'tir, dolayısıyla tam seri yalnızca $O(1)$'e mal olur. $x$'e bölün.

2. $x \ge 2$ için $E(x) = O(\log x)$ ve $E$, $[1, 2]$ üzerinde sınırlı olmak üzere, $P(x) = \frac{6}{\pi^2} x + E(x)$, madde 1'deki toplam olsun. $f(t) = t$ ile kısmi toplama şunu verir:
$$ \sum_{n \le x} \varphi(n) = x P(x) - \int_1^x P(t)\, dt = \frac{6}{\pi^2} \Big( x^2 - \frac{x^2 - 1}{2} \Big) + O(x \log x) = \frac{3}{\pi^2}\, x^2 + O(x \log x) . $$
$x = 1000$ için toplam 304 192, ana terim ise 303 963.6'dır.
:::

::: solution exr:ands-two-omega-sum
1. @ex:ands-two-omega gereğince $2^{\omega(n)}$'nin serisi $\zeta(s)^2 \cdot \frac{1}{\zeta(2s)}$'dir. Birinci çarpan $\tau$'nun serisidir. İkincinin katsayısı $d^2$'de $\mu(d)$, başka yerlerde 0'dır. Çarpım evrişime karşılık gelir ve katsayılar biriciktir.

2. ve 3. Formülü $n \le x$ üzerinden toplayın. Sabit tutulan $d$ için $n = d^2 k$ yazın. O zaman @thm:ands-divisor ile
$$ \sum_{n \le x} 2^{\omega(n)} = \sum_{d \le \sqrt x} \mu(d)\, D\Big( \frac{x}{d^2} \Big) = x \sum_{d \le \sqrt x} \frac{\mu(d)}{d^2} \big( \log x - 2 \log d + 2\gamma - 1 \big) + O\Big( \sum_{d \le \sqrt x} \frac{\sqrt x}{d} \Big) . $$
Hata $O(\sqrt x \log x)$'tir. $d$ üzerinden toplamları bütün $d$'lere genişletiriz. $d > \sqrt x$ olan parçalar $\frac{1}{d^2}$ için $O(\frac{1}{\sqrt x})$, $\frac{\log d}{d^2}$ için $O(\frac{\log x}{\sqrt x})$'tir. $x$ ve $\log x$ ile çarptıktan sonra bu yine $O(\sqrt x \log x)$'tir. $\sum \mu(d) d^{-s} = \frac{1}{\zeta(s)}$ serisinin türevi $-\sum \mu(d) (\log d) d^{-s} = -\frac{\zeta'(s)}{\zeta(s)^2}$'dir. Demek ki
$$ \sum_{n \le x} 2^{\omega(n)} = \frac{6}{\pi^2}\, x \Big( \log x + 2\gamma - 1 - \frac{2\zeta'(2)}{\zeta(2)} \Big) + O(\sqrt x \log x) . $$
$\zeta'(2) = -0.93755$ ile ikinci terim $0.78687\, x$'tir. $x = 10^6$ için toplam 9 185 685'tir. $\frac{6}{\pi^2} x \log x$'i çıkarın ve $x$'e bölün: sonuç $0.78686$'dır.
:::

::: solution exr:ands-circle
$R = \sqrt x \ge 1$ olsun ve $N$, $\lvert P \rvert \le R$ olan $P$ kafes noktalarının sayısı olsun. Bunların her birinin çevresine, merkezi $P$ olan ve kenarları eksenlere paralel, kenarı 1 olan kareyi koyun. Kareler yalnızca sınırlarında örtüşür, dolayısıyla $U$ birleşimlerinin alanı $N$'dir. Bir karenin bir noktasının merkezine uzaklığı en çok $\frac{\sqrt2}{2}$'dir.

Demek ki $U$, $R + \frac{\sqrt2}{2}$ yarıçaplı diskin içindedir ve $N \le \pi (R + \frac{\sqrt2}{2})^2$'dir.

$Q$, $\lvert Q \rvert \le R - \frac{\sqrt2}{2}$ olan bir nokta olsun. Koordinatlarını en yakın tam sayılara yuvarlayın. Bu, karesi $Q$'yu içeren bir $P$ kafes noktası verir ve $\lvert P \rvert \le \lvert Q \rvert + \frac{\sqrt2}{2} \le R$'dir. Demek ki $Q$, $U$'nun içindedir. O zaman $U$, $R - \frac{\sqrt2}{2}$ yarıçaplı diski içerir ve $N \ge \pi (R - \frac{\sqrt2}{2})^2$'dir. Birlikte
$$ \lvert N - \pi x \rvert \le \pi \Big( \sqrt2\, R + \frac12 \Big) \le \pi \Big( \sqrt2 + \frac12 \Big) \sqrt x < 6.02 \sqrt x . $$
$n = 1$'den başlayan toplam $N - 1$'dir. $1 \le \sqrt x$ olduğundan bunun hatası $7.02 \sqrt x$'ten küçüktür.
:::

::: solution exr:ands-omega-mean
$\omega(n)$ sayısı, $n$'yi bölen $p$ asallarını sayar. Toplamların sırasını değiştirin:
$$ \sum_{n \le x} \omega(n) = \sum_{p \le x} \Big\lfloor \frac xp \Big\rfloor = x \sum_{p \le x} \frac1p + O(\pi(x)) . $$
@thm:cheb-bounds gereğince $\pi(x) = O(\frac{x}{\log x})$'tir. $x$'e bölün ve @eq:ands-mertens-second formülünü kullanın. $x = 10^6$ için ortalama $2.8537$'dir ve $\log \log x + B = 2.8873$'tür.
:::

::: solution exr:ands-turan
1. $p$ ve $q$ asallar olmak üzere $\omega(n)^2 = \sum_{p \mid n} \sum_{q \mid n} 1$'dir. $p \ne q$ ise, ikisi de $n$'yi ancak ve ancak $pq$ böldüğünde böler ve bu, $n \le x$ sayılarının en çok $\frac{x}{pq}$ tanesi için geçerlidir. $p = q$ olan ikililer en çok $\frac xp$ verir. Demek ki toplam en çok $x \sum_{p, q \le x} \frac{1}{pq} + x \sum_{p \le x} \frac1p = x(P^2 + P)$'dir.

2. $x \ge 16$ için $L > 1$'dir. Mertens'e göre $P = L + O(1)$'dir, dolayısıyla $x(P^2 + P) = xL^2 + O(xL)$'dir. @exr:ands-omega-mean gereğince $\sum_{n \le x} \omega(n) = xL + O(x)$'tir. Demek ki
$$ \sum_{n \le x} (\omega(n) - L)^2 = \sum_{n \le x} \omega(n)^2 - 2L \sum_{n \le x} \omega(n) + L^2 \lfloor x \rfloor \le xL^2 - 2xL^2 + xL^2 + O(xL) = O(xL) . $$
$L^2$'li terimler birbirini götürür. İspatın bütün özü budur.

3. Her istisna, madde 2'deki toplama $L^{3/2}$'den fazla katkı yapar. Demek ki en çok $O(xL)/L^{3/2} = O(x/\sqrt L)$ istisna vardır. $x$'e bölününce bu 0'a yakınsar.

Olasılık dilinde bu, bir varyans için Chebyshev eşitsizliğidir. Limit yavaştır: $x = 10^6$'da $L = 2.63$ ve $L^{3/4} = 2.06$'dır ve tam sayıların $\%4.5$'i istisnadır.
:::

::: solution exr:ands-lcm
@eq:ands-mertens-first gereğince öyle bir $C_0$ sabiti vardır ki bütün $x \ge 1$ için $\big\lvert \sum_{m \le x} \frac{\Lambda(m)}{m} - \log x \big\rvert \le C_0$'dır. Demek ki $1 \le u < v$ için
$$ \log \frac vu - 2C_0 \le \sum_{u < m \le v} \frac{\Lambda(m)}{m} \le \log \frac vu + 2C_0 . $$

Alt sınır. $K = e^{2C_0 + 1}$ ve $n \ge K$ olmak üzere $v = n$ ve $u = \frac nK$ alın. Toplam en az $\log K - 2C_0 = 1$'dir. Her terim en çok $\frac Kn \Lambda(m)$'dir. Demek ki $\psi(n) \ge \frac nK$'dir ve $c = \frac1K$ olanaklıdır.

Üst sınır. $x \ge 2$ olmak üzere $v = x$ ve $u = \frac x2$ alın. Her terim en az $\frac{\Lambda(m)}{x}$'tir, dolayısıyla $\psi(x) - \psi(\frac x2) \le x(\log 2 + 2C_0)$'dır. Bunu, sayı en az 2 olduğu sürece, $x = n, \frac n2, \frac n4, \dots$ için kullanın ve $t < 2$ için $\psi(t) = 0$ olduğuna dikkat edin. Toplam en çok $n(1 + \frac12 + \frac14 + \cdots)(\log 2 + 2C_0)$'dır, dolayısıyla $C = 2(\log 2 + 2C_0)$ olanaklıdır.

@eq:ands-mertens-first formülünün ispatımız Chebyshev'in bir üst sınırını kullandı. Demek ki buradaki yeni bilgi alt sınırdır: $\frac{\Lambda(m)}{m}$'nin ortalamaları, asalsız uzun boşluklara izin vermez.
:::

::: solution exr:ands-tau-size
1. $n$'yi bölen asallar üzerinden $n = \prod p^k$ yazın; demek ki $k \ge 1$'dir. O zaman $\frac{\tau(n)}{n^\delta} = \prod \frac{k + 1}{p^{k\delta}}$'dır. $p^\delta \ge 2$ ise $p^{k\delta} \ge 2^k \ge k + 1$'dir ve çarpan en çok 1'dir. $p^\delta < 2$ ise $p < 2^{1/\delta}$'dır, dolayısıyla böyle asalların sayısı $2^{1/\delta}$'dan küçüktür. Onlar için
$$ p^{k\delta} \ge 2^{k\delta} = e^{k\delta \log 2} \ge k \delta \log 2 , \qquad \frac{k + 1}{p^{k\delta}} \le \frac{k}{p^{k\delta}} + 1 \le \frac{1}{\delta \log 2} + 1 . $$

2. $\varepsilon > 0$ olsun ve büyük $n$ için $\delta = \frac{(1 + \varepsilon) \log 2}{\log \log n}$ alın. O zaman $2^{1/\delta} = (\log n)^{1/(1 + \varepsilon)}$'dur. Madde 1 şunu verir:
$$ \log \tau(n) \le (1 + \varepsilon) \log 2 \cdot \frac{\log n}{\log \log n} + (\log n)^{1/(1 + \varepsilon)} \log \Big( 1 + \frac{\log \log n}{(1 + \varepsilon) \log^2 2} \Big) . $$
İkinci terimin $\frac{\log n}{\log \log n}$'ye oranı 0'a yakınsar. $\varepsilon$ keyfî olduğundan iddia budur.

3. $N = \prod_{p \le y} p$ olsun. O zaman $\tau(N) = 2^{\pi(y)}$ ve $\log N = \theta(y) \le \pi(y) \log y$'dir. @prop:ands-phi-minimal ispatında $\log \log N = \log y + O(1)$ olduğunu gördük. Demek ki
$$ \log \tau(N) = \pi(y) \log 2 \ge \log 2 \cdot \frac{\log N}{\log y} = (1 + o(1)) \log 2 \cdot \frac{\log N}{\log \log N} . $$
:::

::: solution exr:ands-zeros
1. $a_n$'lerden en az birinin 0'dan farklı olduğunu varsayın ve $m$, $a_m \ne 0$ olan en küçük indis olsun. Gerçek bir $\sigma_1 > \sigma_a$ seçin. $\sigma \ge \sigma_1$ ve her $t$ için, @thm:ands-uniqueness ispatındaki kestirim şunu verir:
$$ \lvert m^s F(s) - a_m \rvert \le \Big( \frac{m}{m + 1} \Big)^{\sigma - \sigma_1} \sum_{n > m} \lvert a_n \rvert \Big( \frac mn \Big)^{\sigma_1} . $$
Sağ taraf $t$'ye bağlı değildir ve $\sigma \to \infty$ iken 0'a yakınsar. $s = s_k$'de sol taraf her $k$ için $\lvert a_m \rvert > 0$'dır. $\sigma_k \to \infty$ olduğundan bu bir çelişkidir.

2. $1 - 2^{-s}$ fonksiyonu, katsayıları $1, -1, 0, 0, \dots$ olan bir Dirichlet serisidir. Her yerde yakınsar ve her $k$ tam sayısı için $s = \frac{2\pi i k}{\log 2}$'de 0'dır. Bu sıfırlar $\sigma > -1$ yarı düzlemindedir. Yığılma noktaları yoktur, dolayısıyla özdeşlik teoremiyle çelişmezler ve gerçek kısımları büyümez.
:::

::: solution exr:ands-dirichlet-paper
1. Bu madde okumadır. Bakılacak noktalar şunlardır. Kaynak hangi niceliği iki yolla sayar? Toplamı nerede keser ve iki kez sayılan ikililerle ne yapar? $\frac1a$'nın toplamını nasıl ele alır ve Euler sabiti nerede işe girer? $\varphi$ için, kaynağın $\mu$ fonksiyonunu mu, yoksa $\varphi$'nin toplamları arasında bir eşitliği mi kullandığına bakın. $\tau$ için kaynak, en küçük $m \ge \sqrt n$ tam sayısını ve $k = \lfloor \frac nm \rfloor$'yi alır ve $\lfloor \frac nd \rfloor$'si aynı olan terimleri bir araya getirir. Bu, $y = m$ ve $z = \frac nm$ ile lemmamızı verir ve $mk$ çarpımı bir kez çıkarılır.

2. $0 \le r < d$ olmak üzere $n = qd + r$ yazın. $\lfloor \frac{2n}{d} \rfloor - 2 \lfloor \frac nd \rfloor$ sayısı $r \ge \frac d2$ ise 1, $r < \frac d2$ ise 0'dır. Demek ki $r \ge \frac d2$ olan $d \le n$ sayılarının sayısı şudur:
$$ \sum_{d \le n} \Big\lfloor \frac{2n}{d} \Big\rfloor - 2 \sum_{d \le n} \Big\lfloor \frac nd \Big\rfloor = \big( D(2n) - n \big) - 2 D(n) . $$
Birinci toplamda $n + 1$'den $2n$'ye kadar olan $d$'leri dışarıda bıraktık ve bunların her biri için $\lfloor \frac{2n}{d} \rfloor = 1$'dir. @thm:ands-divisor gereğince bu şudur:
$$ 2n \log 2n + 2(2\gamma - 1) n - n - 2n \log n - 2(2\gamma - 1) n + O(\sqrt n) = (2 \log 2 - 1)\, n + O(\sqrt n) . $$
Demek ki $r < \frac d2$ olan kesir $2 - 2 \log 2 + O(\frac{1}{\sqrt n})$'dir. $n = 1000$ için böyle 620 tane, $n = 10^6$ için 613 772 tane $d$ vardır.
:::

::: solution exr:ands-mertens-paper
1. $\lvert r(t) \rvert \le C$ olmak üzere $L(t) = \sum_{p \le t} \frac{\log p}{p} = \log t + r(t)$ olsun ve $f(t) = \frac{1}{t^\delta \log t}$ olsun. Bu fonksiyon azalarak 0'a yakınsar. $p > x$ asalları üzerinden kısmi toplama şunu verir:
$$ \sum_{p > x} \frac{1}{p^{1 + \delta}} = -\int_x^\infty \big( L(t) - L(x) \big) f'(t)\, dt = -\int_x^\infty (\log t - \log x) f'(t)\, dt - \int_x^\infty \big( r(t) - r(x) \big) f'(t)\, dt . $$
Sonsuzdaki sınır terimi 0'dır, çünkü $L(t) f(t) \to 0$'dır. Kısmi integrasyon yapın: birinci integral $\int_x^\infty \frac{f(t)}{t}\, dt = \int_x^\infty \frac{dt}{t^{1 + \delta} \log t}$'dir. İkincisi mutlak değerce en çok $2C \int_x^\infty \lvert f'(t) \rvert\, dt = 2C f(x) \le \frac{2C}{\log x}$'tir.

2. $\log t = \frac v\delta$ ve $a = \delta \log x$ koyun. İntegral $\int_a^\infty \frac{e^{-v}}{v}\, dv = -e^{-a} \log a + \int_a^\infty e^{-v} \log v\, dv$'ye dönüşür. $\delta \to 0$ iken $a \to 0$'dır, dolayısıyla bu, $J = \int_0^\infty e^{-v} \log v\, dv$ ile, $-\log \delta - \log \log x + J + o(1)$'dir.

$J$'yi bulmak için @eq:ands-mean-h eşitliğini $H(u) = \log u + \gamma + \rho_1(u)$ ile kullanın. Burada $u \ge 1$ için $\lvert \rho_1(u) \rvert \le \frac1u$, $0 < u < 1$ için $\lvert \rho_1(u) \rvert \le \lvert \log u \rvert + 1$'dir. @lem:ands-mertens-constant ispatındaki gibi $\delta \int_0^\infty \rho_1(u) e^{-\delta u}\, du \to 0$ olur. $v = \delta u$ değişken değişikliği $\delta \int_0^\infty e^{-\delta u} \log u\, du = J - \log \delta$ verir. Demek ki $-\log(1 - e^{-\delta}) = J - \log \delta + \gamma + o(1)$'dir. Sol taraf $-\log \delta + o(1)$'dir. Demek ki $J = -\gamma$'dır.

3. $c = \sum_p \sum_{k \ge 2} \frac{1}{k p^k}$ olsun. @eq:ands-log-zeta gereğince $\delta \to 0$ iken $\sum_p p^{-1 - \delta} = -\log \delta - c + o(1)$'dir. Madde 2'yi, madde 1'in hatasıyla birlikte çıkarın. $\log \delta$'lı terimler birbirini götürür:
$$ \sum_{p \le x} \frac{1}{p^{1 + \delta}} = \log \log x + \gamma - c + O\Big( \frac{1}{\log x} \Big) + o(1) . $$
Sol taraf sonlu bir toplamdır, dolayısıyla $\delta \to 0$ alabiliriz. $x \to \infty$ iken @eq:ands-mertens-second ile karşılaştırın: sabit $B = \gamma - c$'dir ve bu @lem:ands-mertens-constant lemmasıdır.

4. Bu madde okumadır. $\sum_{p \le x} \frac1p$'nin hatası için açık bir sınır arayın: kaynakta, $n = \lfloor x \rfloor$ ile, $\frac{4}{\log(n + 1)} + \frac{2}{n \log n}$ vardır. Bunu @sec:ands-mertens kısmındaki tabloyla karşılaştırın. $x = 10^6$ için sınır $0.29$, gerçek hata $0.00004$'tür.
:::

::: solution exr:ands-circle-error
$n \le 10^6$ için bir $r_2(n)$ tablosu doldurun: $a^2 + b^2 \le 10^6$ olan her $a, b \ge 0$ ikilisi için $a^2 + b^2$'ye 4, sayılardan biri 0 ise 2, ikisi de 0 ise 1 ekleyin. Sonra tabloyu soldan toplayın ve $\pi x$ ile karşılaştırın. Bu yaklaşık $8 \cdot 10^5$ ikili gerektirir.

$\lvert E(x) \rvert\, x^{-1/2}$'nin en büyük değeri $2.37$'dir ve daha $x = 5$'te ortaya çıkar. Demek ki ispatımızdaki $6.02$ sabiti en iyisi değildir ve $\sqrt x$ büyük $x$ için fazla büyüktür. $\lvert E(x) \rvert\, x^{-1/4}$'ün rekorları yavaş büyür.

| $x$ | 5183 | 40 320 | 201 600 | 574 560 |
| --- | --- | --- | --- | --- |
| $\lvert E(x) \rvert\, x^{-1/4}$ | 5.41 | 6.21 | 6.99 | 7.28 |

Şimdi $m(x)$, $E(n)^2$'nin $1 \le n \le x$ tam sayıları üzerinden ortalamasının karekökü olsun.

| $x$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $m(x)\, x^{-1/4}$ | 1.556 | 1.356 | 1.323 | 1.306 | 1.301 | 1.302 |

Hatanın tipik büyüklüğü bir sabit çarpı $x^{1/4}$'tür. En büyük hatalar biraz daha büyüktür; bu, $O_\varepsilon(x^{1/4 + \varepsilon})$ sanısıyla uyuşur. Bir hesap bunu ispatlamaz.
:::

::: solution exr:ands-lean
Birinci ifade Mathlib'de, her $n$ doğal sayısı için, `vonMangoldt_sum` olarak vardır ($n = 0$ için iki taraf da 0'dır). İkincisi için $\log n$'yi, bir koşulla, bütün $d \le N$'ler üzerinden bir toplam olarak yazın, toplamların sırasını değiştirin ve $d$'nin katlarını `Nat.Ioc_filter_dvd_card_eq_div` ile sayın.

```lean
import Mathlib

open Finset ArithmeticFunction

theorem sum_divisors (n : ℕ) : ∑ d ∈ n.divisors, Λ d = Real.log n :=
  vonMangoldt_sum

theorem sum_log (N : ℕ) :
    ∑ n ∈ Icc 1 N, Real.log n = ∑ d ∈ Icc 1 N, Λ d * (N / d : ℕ) := by
  have h : ∀ n ∈ Icc 1 N, Real.log n = ∑ d ∈ Icc 1 N, if d ∣ n then Λ d else 0 := by
    intro n hn
    rw [mem_Icc] at hn
    rw [← vonMangoldt_sum, ← sum_filter]
    apply sum_congr _ (fun _ _ => rfl)
    ext d
    simp only [Nat.mem_divisors, mem_filter, mem_Icc]
    constructor
    · rintro ⟨hd, h0⟩
      exact ⟨⟨Nat.pos_of_dvd_of_pos hd hn.1, (Nat.le_of_dvd hn.1 hd).trans hn.2⟩, hd⟩
    · rintro ⟨_, hd⟩
      exact ⟨hd, by omega⟩
  rw [sum_congr rfl h, sum_comm]
  apply sum_congr rfl
  intro d hd
  rw [← sum_filter, sum_const, nsmul_eq_mul, mul_comm]
  congr 2
  have := Nat.Ioc_filter_dvd_card_eq_div N d
  rw [← this]
  congr 1
```

İfadede `(N / d : ℕ)` doğal sayıların bölmesidir ve bu $\lfloor \frac Nd \rfloor$'dir.
:::
