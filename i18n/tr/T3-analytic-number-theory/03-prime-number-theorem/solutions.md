---
title: "Çözümler"
source: content/T3-analytic-number-theory/03-prime-number-theorem/solutions.md
source_hash: "bd14e94a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anpt-opening
1. Yaklaşık $\frac{1000}{\log 10^8} = 54.3$.
2. $x = 10$'da hatalar $0.3$ ve $1.1$'dir, dolayısıyla $\frac{x}{\log x}$ daha iyidir. $10^2$'de de, $4.1$'e karşı $3.3$ ile, hâlâ daha iyidir. $10^3$ satırından başlayarak $\operatorname{li}(x)$ daha iyidir.
3. Beş değer bir limiti belirlemez. 1'in üzerinde olup inen değerlerin limiti 1 olabilir ve $10^3$'ten başlayarak bu değerler gerçekten iner.
:::

::: answer chk:anpt-equivalents
1. Bunlar $4, 8, 16, 32, 64$, sonra $9, 27, 81$, bir de $25$ ve $49$'dur. On tanedir.
2. $x = p_n$ alın. O zaman $n \ge \frac{c\, p_n}{\log p_n}$, dolayısıyla $\log n \ge \log p_n - \log \log p_n + \log c$ olur. Ayrıca $n \le p_n$'dir. $\log p_n$'ye bölün. $\frac{\log n}{\log p_n}$ için iki sınır da 1'e yakınsar.
3. $\frac{x}{\log x - a} = \frac{x}{\log x} \cdot \frac{1}{1 - a/\log x} = \frac{x}{\log x} + \frac{ax}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$. Demek ki $a = 1$'dir.
:::

::: answer chk:anpt-line
1. Rezidü $s = 1$'de 1'dir, katlılığı $m$ olan bir sıfırda $-m$'dir.
2. Bunu, $\frac{s}{s - 1}$'in $1 + it$ yakınında sınırlı olduğunu ve oradaki tekil kısmın yalnızca bir sıfırdan geldiğini söylerken kullanıyoruz. $t = 0$ için $\Phi$ fonksiyonu 1'de holomorftur. O zaman iki limit de 0'dır ve bu akıl yürütme hiçbir şey söylemez.
3. $(\sigma - 1)\, \lvert \Phi(\sigma + it) \rvert$'nin üst limiti en çok $\frac{\lvert 1 + it \rvert}{10} \le \frac{\sqrt{82}}{10} < 1$'dir. Limit aynı zamanda $m$'dir ve $m$ bir tam sayıdır. Demek ki $m = 0$'dır: böyle bir sıfır yoktur.
:::

::: answer chk:anpt-tauberian
1. $C_+$ üzerinde ve $g_T$ için $C_-'$ üzerinde gereklidir. O olmadan, integrali alınan fonksiyonun $C_+$ üzerindeki sınırı $\frac{B e^{-xT}}{x} \cdot e^{xT} \cdot \frac1R = \frac{B}{xR}$'dir. Bu, $\pm iR$ yakınında sınırlı değildir ve $C_+$ üzerindeki integrali ıraksar.
2. $g(z) = \frac{1}{z + 1}$'dir ve $z \ne -1$ için holomorftur. Fark $1 - (1 - e^{-T}) = e^{-T}$'dir.
3. $F(s) = \sum_{k \ge 0} 2^{-ks} = \frac{1}{1 - 2^{-s}}$'dir ve bütün kutuplarında $\sigma = 0$'dır. Demek ki varsayım $c = 0$ ile sağlanır. Burada $A(x) = \lfloor \frac{\log x}{\log 2} \rfloor + 1$ ve $\frac{A(x)}{x} \to 0$'dır.
:::

::: answer chk:anpt-wiener-ikehara
1. Çarpımlar $8$, $2 \cdot 4$, $4 \cdot 2$ ve $2 \cdot 2 \cdot 2$'dir, dolayısıyla $h(8) = 4$'tür. Kural $h(1) + h(2) + h(4) = 1 + 1 + 2 = 4$ verir. (Kuralda $d$, sonuncusu dışındaki bütün çarpanların çarpımıdır.)
2. Zayıf sınır için Adım 1'de ve Adım 4 ile 5'te. Adım 2 ve Adım 4, $A(x) \ge 0$ olduğunu kullanır.
3. Hayır. Her $c$ için $F(s) - \frac{c}{s - 1}$ fonksiyonu $s = 1$ yakınında sınırlı değildir, dolayısıyla bu noktaya sürekli bir genişlemesi yoktur.
:::

::: answer chk:anpt-mobius
1. Değerler $1, -1, -1, 0, -1, 1, -1, 0, 0, 1$ ve $M(10) = -1$'dir. İkinci toplam $1 - \frac12 - \frac13 - \frac15 + \frac16 - \frac17 + \frac{1}{10} = \frac{19}{210} = 0.0905$'tir.
2. Karesiz sayıların yoğunluğu $\frac{6}{\pi^2}$'dir. İki türden sayıların sayıları arasındaki fark $M(x) = o(x)$'tir. Demek ki her türün yoğunluğu $\frac{3}{\pi^2} = 0.304$'tür.
3. Yine $-2\gamma$, çünkü $\sum \frac{\mu(n)}{n}$ serisi 0'a yakınsar.
:::

::: answer chk:anpt-selberg
1. Değerler $0$, $\log^2 2$, $\log 2 \log 4 + \log^2 2 = 3 \log^2 2$, $2 \log 2 \log 3$ ve $0$'dır. $n = 6$ için $1, 2, 3, 6$ bölenleri üzerinden toplam $\log^2 2 + \log^2 3 + 2 \log 2 \log 3 = (\log 2 + \log 3)^2 = \log^2 6$'dır.
2. Farklı asal çarpanlarının sayısı tam olarak bir ya da tam olarak iki olan $n$'ler için.
3. $h(1) = 4\gamma^2 - 2\gamma = 0.178$ ve $\log^2 1 = 0$'dır. $h(2) = 2 \log 2 - 4\gamma + 4\gamma^2 = 0.410$ ve $\log^2 2 = 0.480$'dir. Genel olarak fonksiyonlar birbirine yakın değildir. Bir $n$ asalı için $h(n) = 2 \log n - 4\gamma + 4\gamma^2$'dir ve $n$ büyük olduğunda bu, $\log^2 n$'den çok daha küçüktür. Yalnızca toplamlar uyuşur.
:::

::: answer chk:anpt-uses
1. $\pi(10^{100}) - \pi(10^{99})$ yaklaşık $\frac{10^{100}}{100 \log 10} - \frac{10^{99}}{99 \log 10} = 3.9 \cdot 10^{97}$'dir.
2. Kök $e^{\theta(n)/n}$'dir ve $e$'ye yakınsar.
3. Evet, çünkü yalnızca $\pi(\sqrt x)$ tane kare vardır. $x = 10^6$ için bunlardan $\pi(1000) = 168$ tane vardır.
:::

::: answer chk:anpt-computing
1. Burada $a = \pi(\sqrt{30}) = 3$'tür. $\phi(30, 1) = 15$, $\phi(30, 2) = 15 - \phi(10, 1) = 10$ ve $\phi(30, 3) = 10 - \phi(6, 2) = 10 - 2 = 8$ elde ederiz. Demek ki $\pi(30) = 8 + 3 - 1 = 10$'dur.
2. $V = \{100, 50, 33, 25, 20, 16, 14, 12, 11, 10, 9, 8, \dots, 1\}$. $p = 7$ için yalnızca $v \ge 49$ elemanları değişir; bunlar 100 ve 50'dir.
3. Döngü $p$'ye geldiğinde $p$'nin altındaki bütün asallar kullanılmıştır. Demek ki $p$'ye kadar olan her bileşik sayı, $p$'den küçük bir asal çarpanı olduğundan, çoktan çıkarılmıştır. O zaman $S(p) = \pi(p)$ ve $S(p - 1) = \pi(p - 1)$'dir. Bunlar ancak ve ancak $p$ asal ise farklıdır.
:::

## Alıştırmalar

::: solution exr:anpt-prime-sum
Asallarda 1 terimleri ve $f(t) = t$ ile kısmi toplama $\sum_{p \le x} p = x\, \pi(x) - \int_2^x \pi(t)\, dt$ verir. Birinci terim $\sim \frac{x^2}{\log x}$'tir.

Kısmi integrasyon $\int_2^x \frac{t}{\log t}\, dt = \frac{x^2}{2 \log x} - \frac{2}{\log 2} + \frac12 \int_2^x \frac{t}{\log^2 t}\, dt$ verir. Son integral $\sqrt x$'e kadar en çok $\frac{x}{\log^2 2}$, oradan sonra en çok $\frac{x^2}{\log^2 \sqrt x}$'tir. Demek ki $\int_2^x \frac{t}{\log t}\, dt \sim \frac{x^2}{2 \log x}$'tir. Bu, sonsuza ıraksar ve $\pi(t) \sim \frac{t}{\log t}$'dir, dolayısıyla $\int_2^x \pi(t)\, dt \sim \frac{x^2}{2 \log x}$ de geçerlidir. Fark $\sim \frac{x^2}{2 \log x}$'tir.

$x = 10^6$ için toplam $37\,550\,402\,023$ ve oran $1.0376$'dır.
:::

::: solution exr:anpt-log-square
Kısmi integrasyon $\int_2^x \frac{dt}{\log^2 t} = \frac{x}{\log^2 x} - \frac{2}{\log^2 2} + 2 \int_2^x \frac{dt}{\log^3 t}$ verir. Son integrali $\sqrt x$'te kesin. En çok $\frac{\sqrt x}{\log^3 2} + \frac{x}{\log^3 \sqrt x} = \frac{\sqrt x}{\log^3 2} + \frac{8x}{\log^3 x}$'tir. $x \ge 2$ için iki terim de sabit de $O\big( \frac{x}{\log^3 x} \big)$'tir.

$x = 10^6$ için integral $6247.0$ ve $\frac{x}{\log^2 x} = 5239.2$'dir. Hata hâlâ büyüktür, çünkü $\frac{2}{\log x}$, $0.14$'tür.
:::

::: solution exr:anpt-doubling
$\varepsilon = 1$ ile @cor:anpt-short-intervals, $\pi(2x) - \pi(x) \sim \frac{x}{\log x} \sim \pi(x)$ verir. $x = 10^6$ için $(x, 2x]$ aralığında $70\,435$ asal vardır ve $\frac{70\,435}{78\,498} = 0.897$'dir.
:::

::: solution exr:anpt-powers-of-two
Hayır. Bütün $n \ge n_0$ için bir tane olduğunu varsayın. Farklı $n$'ler farklı kuvvetler verir. $n \ge n_0$ ve $p_{n + 1} \le x$ olan $p_n, p_{n + 1}$ ikilileri, 2'nin $x$'e kadar en az $\pi(x) - n_0$ kuvvetini verirdi. Ama 2'nin $x$'e kadar yalnızca $\lfloor \frac{\log x}{\log 2} \rfloor + 1$ kuvveti vardır. $\pi(x) \sim \frac{x}{\log x}$ olduğundan, yeterince büyük $x$ için bu, $\pi(x) - n_0$'dan küçüktür.
:::

::: solution exr:anpt-transfer-log
@prop:anpt-transfer önermesini $E(x) = \frac{x}{\log^2 x}$ ile kullanın. $\frac{E(x)}{\log x} = \frac{x}{\log^3 x}$'tir ve $\frac{\sqrt x}{\log x}$ bunun bir sabit katından küçüktür. İntegral $\int_2^x \frac{dt}{\log^4 t}$'dir. Onu $\sqrt x$'te kesin: en çok $\frac{\sqrt x}{\log^4 2} + \frac{16x}{\log^4 x} = O\big( \frac{x}{\log^3 x} \big)$'tir.
:::

::: solution exr:anpt-minus-one
1. $\log x \ge 2 \lvert a \rvert$ için geometrik seri $\frac{x}{\log x - a} = \frac{x}{\log x} + \frac{ax}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$ verir. $K = 2$ ile @prop:anpt-li-expansion ve varsayım gereğince $\pi(x) = \frac{x}{\log x} + \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$'tir. Çıkarın. $a \ne 1$ için farkın büyüklüğü $\frac{x}{\log^2 x}$'tir, $a = 1$ için ise fark $O\big( \frac{x}{\log^3 x} \big)$'tir. Demek ki büyük $x$ için en iyisi $a = 1$'dir.
2. $\pi(x) - \frac{x}{\log x - a}$ farkları şöyledir.

| $x$ | $a = 1$ | $a = 1.08366$ |
| --- | --- | --- |
| $10^6$ | $467.6$ | $-45.2$ |
| $10^{12}$ | $57\,718\,368$ | $-60\,615\,397$ |

$10^6$'da Legendre'ın değeri on kat daha iyidir. $10^{12}$'de ikisi neredeyse eşittir ve $a = 1$ biraz daha iyidir.
:::

::: solution exr:anpt-dense
$0 < a < b$ olsun. $a < \frac pq < b$ olan asallar arıyoruz. $\varepsilon = \frac{b - a}{2a}$ olsun; o zaman $(1 + \varepsilon)\, a = \frac{a + b}{2} < b$ olur. $aq \ge x_0(\varepsilon)$ olacak kadar büyük bir $q$ asalı alın. @cor:anpt-short-intervals gereğince $aq < p \le (1 + \varepsilon)\, aq < bq$ olan bir $p$ asalı vardır. $q$'ya bölün.
:::

::: solution exr:anpt-reciprocal-log
1. $p_n \sim n \log n$ olduğundan yeterince büyük $n$ için $p_n \ge \frac12 n \log n$ ve ayrıca $p_n \ge n$'dir. Demek ki yeterince büyük $n$ için $\frac{1}{p_n \log p_n} \le \frac{2}{n \log^2 n}$'dir. $\sum \frac{1}{n \log^2 n}$ serisi yakınsar, çünkü $\int_2^\infty \frac{dt}{t \log^2 t}$ sonludur.
2. $f(t) = \frac{1}{t \log t}$ olsun; o zaman $-f'(t) = \frac{\log t + 1}{t^2 \log^2 t}$ olur. $x$ ile $Y$ arasında kısmi toplama ve ardından $Y \to \infty$ şunu verir:
$$ \sum_{p > x} \frac{1}{p \log p} = -\frac{\pi(x)}{x \log x} + \int_x^\infty \pi(t)\, \frac{\log t + 1}{t^2 \log^2 t}\, dt . $$
Birinci terim $O\big( \frac{1}{\log^2 x} \big)$'tir. İntegrali alınan fonksiyon $t \to \infty$ iken $\frac{1 + o(1)}{t \log^2 t}$'dir, dolayısıyla integral $\frac{1 + o(1)}{\log x}$'tir.

$x = 10^7$ için $\frac{1}{\log x} = 0.0620$'dir. Demek ki bütün toplam yaklaşık $1.5746 + 0.0620 = 1.6366$'dır. Seri yavaş yakınsar: $10^7$'ye kadar olan asallar geriye $0.06$'lık bir hata bırakır. Asal sayı teoremi bu hatayı verir.
:::

::: solution exr:anpt-mobius-to-psi
$f = \log - \tau + 2\gamma$ ile $F(y) = \sum_{n \le y} f(n)$ olsun. @eq:ands-log-factorial ve @thm:ands-divisor gereğince üç toplamın ana terimleri $y \log y - y$, $-y \log y - (2\gamma - 1)\, y$ ve $2\gamma y$'dir. Bunların toplamı 0'dır. Demek ki öyle bir $C$ sabiti vardır ki $y \ge 1$ için $\lvert F(y) \rvert \le C \sqrt y$'dir.

@eq:anpt-mobius-bridge eşitliğini $n \le x$ üzerinden toplayın ve $z \ge 1$ sabit tutulmak, $x \ge z$ olmak üzere, @lem:ands-hyperbola lemmasını $\frac xz$ ve $z$ ile kullanın:
$$ \psi(x) - \lfloor x \rfloor = \sum_{a \le x/z} \mu(a)\, F\Big( \frac xa \Big) + \sum_{b \le z} f(b)\, M\Big( \frac xb \Big) - M\Big( \frac xz \Big)\, F(z) - 2\gamma . $$
Birinci toplamın mutlak değeri en çok $C \sqrt x \sum_{a \le x/z} \frac{1}{\sqrt a} \le C \sqrt x \cdot 2 \sqrt{\frac xz} = \frac{2Cx}{\sqrt z}$'dir. İkinci toplamın sonlu sayıda terimi vardır ve $M(x) = o(x)$ olduğundan ve $b$ sınırlı olduğundan $x \to \infty$ iken her biri $o(x)$'tir. Üçüncü terim de $o(x)$'tir. Demek ki
$$ \limsup_{x \to \infty} \frac{\lvert \psi(x) - \lfloor x \rfloor \rvert}{x} \le \frac{2C}{\sqrt z} $$
her $z \ge 1$ için geçerlidir. $z \to \infty$ yapın. Üst limit 0'dır ve $\psi(x) \sim x$ olur.
:::

::: solution exr:anpt-k-primes
$k = 1$ için bu, asal sayı teoremidir. $k \ge 2$ ve $j = k - 1$ olsun, $l = \log \log x$ olsun. Bütün sabitler $k$'ye bağlıdır.

*İki toplam.* $\Omega(m)$, $m$'nin katlılığıyla sayılan asal çarpanlarının sayısı, $S(x) = \sum \frac1m$ de $\Omega(m) = j$ olan bütün $m \le x$ üzerinden toplam olsun. $S(x) = \frac{l^j}{j!} + O(l^{j - 1})$ olduğunu gösteriyoruz. $P(x) = \sum_{p \le x} \frac1p = l + O(1)$ olsun (@thm:ands-mertens). $j$ farklı asalı olan bir $m$, asalların tam olarak $j!$ sıralı $j$'lisinden, başka herhangi bir $m$ ise daha azından gelir. Demek ki $j!\, S(x) \ge P(x^{1/j})^j = (l + O(1))^j$ olur. Öbür yandan, asalları farklı olan $m$'ler $j!\, S(x)$'e en çok $P(x)^j$ ekler. Ötekiler ($j = 1$ için hiç yoktur) $\Omega(m') = j - 2$ ile $p^2 m'$ biçimindedir ve en çok $j! \sum_p \frac{1}{p^2} \cdot P(x)^{j - 2} = O(l^{j - 1})$ ekler.

Aynı yolla, sıralı $j$'liler ve $\log m = \log p_1 + \dots + \log p_j$ ile
$$ \sum_{m \le x,\ \Omega(m) = j} \frac{\log m}{m} \le j \sum_{p \le x} \frac{\log p}{p} \cdot P(x)^{j - 1} = O(l^{j - 1} \log x) . $$

*Üst sınır.* $q$, $n$'nin en büyük asal çarpanı olmak üzere $n = mq$ yazın. O zaman $\Omega(m) = j$'dir ve $m$'deki her asal en çok $q \le \frac xm$'dir. Demek ki $m \le \big( \frac xm \big)^{k - 1}$'dir ve bu, $m \le x^{1 - 1/k}$ ve $\frac xm \ge x^{1/k}$ verir. Demek ki bu $m$'ler üzerinden $\pi_k(x) \le \sum_m \pi(\frac xm)$ olur. $\varepsilon > 0$ olsun. Yeterince büyük $x$ için her $\pi(\frac xm)$ en çok $(1 + \varepsilon) \frac{x}{m \log(x/m)}$'dir. $u = \frac{\log m}{\log x} \le 1 - \frac1k$ ile $\log \frac xm = (1 - u) \log x$ ve $\frac{1}{1 - u} = 1 + \frac{u}{1 - u} \le 1 + ku$ olur. Demek ki
$$ \pi_k(x) \le \frac{(1 + \varepsilon)\, x}{\log x} \Big( S(x) + \frac{k}{\log x} \sum_{m \le x,\ \Omega(m) = j} \frac{\log m}{m} \Big) = \frac{(1 + \varepsilon)\, x}{\log x} \Big( \frac{l^j}{j!} + O(l^{j - 1}) \Big) . $$

*Alt sınır.* Yalnızca $\Omega(m) = j$ olan $m \le y = x^{1/(2k)}$'leri ve $y < q \le \frac xm$ olan $q$ asallarını alın. O zaman $q$, $mq$'nun en büyük asal çarpanıdır, dolayısıyla farklı ikililer farklı $n$'ler verir. Bu, yeterince büyük $x$ için $\pi_k(x) \ge \sum_{m \le y} \big( \pi(\frac xm) - y \big) \ge (1 - \varepsilon) \frac{x}{\log x}\, S(y) - y^2$ verir. Burada $y^2 \le \sqrt x$ ve $\log \log y = l - \log 2k$'dir. Demek ki $S(y) = \frac{l^j}{j!} + O(l^{j - 1})$'dir. $\varepsilon$ herhangi bir pozitif sayı olduğundan iddia çıkar.
:::

::: solution exr:anpt-newman-power
$0 < R < 1$ olan bir $R$'yi, kapalı $\lvert w - 1 \rvert \le R$ diski açık kümenin içinde olacak biçimde seçin. Bu disk üzerinde $\lvert f(w) \rvert \le B$ olsun. $f_N(w) = \sum_{n < N} a_n w^n$ olsun ve
$$ K(w) = \frac{(w - w_+)(w - w_-)}{R^2} , \qquad K(1) = \frac{\lvert 1 - w_+ \rvert^2}{R^2} = 1 . $$
0 noktası diskin dışındadır. Demek ki $C$, $\lvert w - 1 \rvert = R$ çemberi olmak üzere, rezidü teoremi şunu verir:
$$ f(1) - f_N(1) = \frac{1}{2\pi i} \oint_C \big( f(w) - f_N(w) \big)\, w^{-N} K(w)\, \frac{dw}{w - 1} . $$

*Çarpan.* $w = 1 + Re^{i\varphi}$ ve $w_\pm = 1 + Re^{\pm i\varphi_0}$ olsun. O zaman $\lvert w \rvert^2 = 1 + 2R \cos \varphi + R^2$'dir ve bu, $\varphi = \varphi_0$ için 1'dir. Demek ki $\lvert w \rvert^2 - 1 = 2R(\cos \varphi - \cos \varphi_0)$ olur. Ayrıca $(e^{i\varphi} - e^{i\varphi_0})(e^{i\varphi} - e^{-i\varphi_0}) = e^{i\varphi}(2 \cos \varphi - 2 \cos \varphi_0)$'dır. Demek ki
$$ \lvert K(w) \rvert = \lvert 2 \cos \varphi - 2 \cos \varphi_0 \rvert = \frac{\big\lvert \lvert w \rvert^2 - 1 \big\rvert}{R} . $$
$r = \lvert w \rvert$ yazıyoruz. $C$ üzerinde $\frac{\lvert dw \rvert}{\lvert w - 1 \rvert} = d\varphi$'dir, dolayısıyla integrali alınan fonksiyonun, $\frac{dw}{w - 1}$ olmadan, bir $b$ sınırı en çok $b$ kadar bir katkı verir.

*Birim çemberin içinde.* $\varepsilon_N$, $n \ge N$ için $\lvert a_n \rvert$'lerin en küçük üst sınırı olsun. $r < 1$ için $\lvert f(w) - f_N(w) \rvert \le \varepsilon_N \frac{r^N}{1 - r}$'dir. Sınır $\frac{\varepsilon_N}{1 - r} \cdot \frac{1 - r^2}{R} \le \frac{2\varepsilon_N}{R}$'dir ve bu 0'a yakınsar.

*Dışında, $f$'li parça.* $r > 1$ için $r \le 1 + R \le 2$'dir, dolayısıyla $\lvert K(w) \rvert \le \frac{3(r - 1)}{R}$ olur. $j \ge 1$ için $r^j \ge 1 + j(r - 1)$'dir, dolayısıyla $r^{-j}(r - 1) \le \frac1j$ olur. $j = N$ ile sınır $\frac{3B}{RN}$'dir ve bu 0'a yakınsar.

*Dışında, $f_N$'li parça.* Sınır $\frac3R \sum_{n < N} \lvert a_n \rvert\, r^{-(N - n)}(r - 1)$'dir. Bir $H$ sayısını sabit tutun ve $N > H$ olsun. $n \ge H$ olan terimler en çok $\varepsilon_H \sum_{j \ge 1} r^{-j}(r - 1) = \varepsilon_H$ ekler. $n < H$ olan terimler en çok $\frac{\varepsilon_0 H}{N - H}$ ekler. $N \to \infty$ iken bu parçanın üst limiti en çok $\frac{3 \varepsilon_H}{R}$'dir. Bu, her $H$ için geçerlidir ve $\varepsilon_H \to 0$'dır. Demek ki limit 0'dır.

Bütün parçalar 0'a yakınsar ve $f_N(1) \to f(1)$ olur. $a_n \to 0$ koşulu gereklidir: $a_n = (-1)^n$ için $\frac{1}{1 + w}$ fonksiyonu 1'de holomorftur, ama seri ıraksar.
:::

::: solution exr:anpt-liouville
*Birinci yol.* $1 + \lambda(n)$ sayıları 0 ya da 2'dir ve toplamları $\lfloor x \rfloor + L(x) = O(x)$'tir. @exr:ands-squarefree-series gereğince $\lambda(n)$'nin serisi $\frac{\zeta(2s)}{\zeta(s)}$'dir. $\zeta(2s)$ fonksiyonu $\sigma > \frac12$ için, $\frac{1}{\zeta(s)}$ de $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur. Demek ki $\zeta(s) + \frac{\zeta(2s)}{\zeta(s)}$, @thm:anpt-tauberian teoreminin varsayımını $c = 1$ ile sağlar. Bu, $\lfloor x \rfloor + L(x) \sim x$, dolayısıyla $L(x) = o(x)$ verir.

*İkinci yol.* $n = d^2 m$ yazın. $\lambda$ için formül $L(x) = \sum_{d \le \sqrt x} M\big( \frac{x}{d^2} \big)$ verir. $\varepsilon > 0$ olsun. Öyle bir $C_\varepsilon$ sabiti vardır ki bütün $y \ge 1$ için $\lvert M(y) \rvert \le \varepsilon y + C_\varepsilon$'dur. Demek ki $\lvert L(x) \rvert \le \varepsilon x \sum_d \frac{1}{d^2} + C_\varepsilon \sqrt x$ ve $\limsup \frac{\lvert L(x) \rvert}{x} \le \varepsilon\, \zeta(2)$ olur. Bu, her $\varepsilon > 0$ için geçerlidir.

Değerler $L(10^2) = -2$, $L(10^4) = -94$ ve $L(10^6) = -530$'dur.
:::

::: solution exr:anpt-one-sided
1. $b_n = a_n + 1 \ge 0$ olsun. Toplamlar $A(x) + \lfloor x \rfloor = O(x)$, seri $F(s) + \zeta(s)$ ve sabit $c + 1$'dir. (b) maddesi gereğince $\frac{A(x) + \lfloor x \rfloor}{x} \to c + 1$ olur. $\frac{\lfloor x \rfloor}{x} \to 1$'i çıkarın.
2. $K > 0$ varsayabiliriz. $\overline{a_n}$'nin serisi $\overline{F(\bar s)}$'dir. Aynı biçimde, açık kümenin ayna görüntüsüne, $\bar c$ sabitiyle genişler. Demek ki $\operatorname{Re} a_n = \frac12 (a_n + \overline{a_n})$'nin serisinin sabiti $\operatorname{Re} c$, $\operatorname{Im} a_n$'nin serisinin sabiti $\operatorname{Im} c$'dir. $\frac{\operatorname{Re} a_n}{K}$ ve $\frac{\operatorname{Im} a_n}{K}$ sayıları gerçektir ve en az $-1$'dir. Her biri için 1. maddeyi kullanın ve $K$ ile çarpın.
3. Çift sayı olan $n$'ler için terimler $a_n = -n$'dir. Bunların alt sınırı yoktur, dolayısıyla dizinin hiçbir pozitif katı 1. maddenin koşulunu sağlamaz.
:::

::: solution exr:anpt-ordered-products
1. Gerçek $s > 1$ için, $n \ge 2$ olan her $n^{-s}$ terimi azalır, dolayısıyla $\zeta$ kesin azalan ve süreklidir. $s \to 1$ iken sonsuza ıraksar, $s \to \infty$ iken 1'e yakınsar. Demek ki 2 değerini tam olarak bir kez alır. $\sigma > \rho$ için $\lvert \zeta(s) - 1 \rvert \le \zeta(\sigma) - 1 < 1$'dir. $n$'nin $k$ çarpanlı çarpımlarının sayısı, $(\zeta(s) - 1)^k$ içinde $n^{-s}$'nin katsayısıdır. Gerçek $\sigma$ noktasında bütün terimler $\ge 0$'dır ve $k$ üzerinden toplam sonludur. Demek ki $s$'de $n$ ve $k$ üzerinden toplamların sırasını değiştirebiliriz ve @eq:anpt-ordered-series, $\sigma > \rho$ için geçerlidir.
2. $\zeta(\rho + it) = 2 = \zeta(\rho)$ olduğunu varsayın. Farkın gerçek kısmı $\sum_{n \ge 1} n^{-\rho} \big( 1 - \cos(t \log n) \big) = 0$'dır. Bütün terimler $\ge 0$'dır, dolayısıyla hepsi 0'dır. $n = 2$ ve $n = 3$ için bu, $a$ ve $b$ tam sayıları ile $t \log 2 = 2\pi a$ ve $t \log 3 = 2\pi b$ demektir. $t \ne 0$ ise $a$ ve $b$, 0 değildir ve işaretleri aynıdır. O zaman $a \log 3 = b \log 2$, dolayısıyla $3^{\lvert a \rvert} = 2^{\lvert b \rvert}$ olur. Bu, asal çarpanlara ayırmanın tek türlü olmasıyla çelişir. Demek ki $t = 0$'dır.
3. $\zeta'(\rho) = -\sum \frac{\log n}{n^\rho} < 0$'dır, dolayısıyla $2 - \zeta(s)$'nin $\rho$'da basit bir sıfırı vardır. Madde 1 ve 2 gereğince $\sigma \ge \rho$ olan başka sıfırı yoktur. Demek ki $c = -\frac{1}{\zeta'(\rho)}$ ile $F(s) - \frac{c}{s - \rho}$, $\sigma \ge \rho$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur. Özel olarak doğruya kadar, doğru da dâhil, $C^1$'dir. @prop:ands-integral-formula ve @cor:anpt-ikehara-power gereğince $C = \frac c\rho = -\frac{1}{\rho\, \zeta'(\rho)}$ ile $\sum_{n \le x} h(n) \sim C x^\rho$ olur. $\rho = 1.728647$ ve $\zeta'(\rho) = -1.81815$ ile bu, $C = 0.318174$'tür.
:::

::: solution exr:anpt-elementary
$O$ içindeki sabitler mutlaktır. $y \ge 1$ için $\psi(y) \le 4y$'yi ve $\sum_{n \le x} \frac{\Lambda(n)}{n} = \log x + O(1)$'i (@thm:ands-mertens) kullanıyoruz.

*Madde 1.* Kısmi toplama gereğince $\sum_{n \le x} \Lambda(n) \log n = \psi(x) \log x + O(x)$'tir. Bunu ve $\psi(y) = y + R(y)$'yi @eq:anpt-selberg-lambda içine koyun. Ana terimler birbirini götürür ve $x \ge 1$ için
$$ R(x) \log x + \sum_{n \le x} \Lambda(n)\, R\Big( \frac xn \Big) = O(x) . $$
Buna (A) deyin. $x \ge 2$ olsun. (A)'yı $\log x$ ile çarpın. Sonra (A)'yı $\frac xm$'de alın, $\Lambda(m)$ ile çarpın ve $m \le x$ üzerinden toplayın:
$$ \sum_{m \le x} \Lambda(m)\, R\Big( \frac xm \Big) \log \frac xm + \sum_{mn \le x} \Lambda(m) \Lambda(n)\, R\Big( \frac{x}{mn} \Big) = O\Big( x \sum_{m \le x} \frac{\Lambda(m)}{m} \Big) = O(x \log x) . $$
İkinci eşitliği birincisinden çıkarın. $\log x - \log \frac xm = \log m$ olduğundan
$$ R(x) \log^2 x = -\sum_{n \le x} \Lambda(n) \log n\; R\Big( \frac xn \Big) + \sum_{ab \le x} \Lambda(a) \Lambda(b)\, R\Big( \frac{x}{ab} \Big) + O(x \log x) . $$
Mutlak değerleri alın. İki ağırlığın toplamı $\Lambda_2(n)$'dir.

*Madde 2.* $b_1 = 0$ ve $n \ge 2$ için $b_n = \Lambda_2(n) - 2 \int_{n - 1}^n \log t\, dt$ olsun. @eq:anpt-selberg-lambda gereğince $\beta(y) = \sum_{n \le y} b_n$ toplamları $O(y)$'dir. $G(y) = \psi(y) + y$ olsun. Bu fonksiyon artandır, $G(y) \le 5y$'dir ve
$$ \big\lvert \lvert R(y) \rvert - \lvert R(y') \rvert \big\rvert \le G(y) - G(y') \qquad (y \ge y' \ge 1) . $$
$N = \lfloor x \rfloor$ olsun. Kısmi toplama şunu verir:
$$ \sum_{n \le x} b_n \Big\lvert R\Big( \frac xn \Big) \Big\rvert = \sum_{n < N} \beta(n) \Big( \Big\lvert R\Big( \frac xn \Big) \Big\rvert - \Big\lvert R\Big( \frac{x}{n + 1} \Big) \Big\rvert \Big) + \beta(N) \Big\lvert R\Big( \frac xN \Big) \Big\rvert . $$
$\lvert \beta(n) \rvert \le Cn$ ile bu en çok $C \sum_{n < N} n \big( G(\frac xn) - G(\frac{x}{n + 1}) \big) + O(x)$'tir. $n$ üzerinden toplam en çok $\sum_{n \le N} G(\frac xn) \le 5x \sum_{n \le N} \frac1n = O(x \log x)$'tir. Demek ki $\Lambda_2(n)$'nin yerine $2 \int_{n - 1}^n \log t\, dt$ koyabiliriz.

$n - 1 \le t \le n$ için $\lvert R(\frac xn) \rvert$ ve $\lvert R(\frac xt) \rvert$ sayılarının farkı en çok $G(\frac{x}{n - 1}) - G(\frac xn)$'dir. Ağırlık en çok $2 \log n \le 2(n - 1)$'dir. Demek ki integral altında $R(\frac xn)$'nin yerine $R(\frac xt)$ koyduğumuzda hatayı aynı toplam sınırlar. İntegralin $N$'den $x$'e geri kalanı $O(\log x)$'tir. Sonuç şudur:
$$ \lvert R(x) \rvert \log^2 x \le 2 \int_1^x \Big\lvert R\Big( \frac xt \Big) \Big\rvert \log t\, dt + O(x \log x) . $$
$x = e^\xi$ ve $t = e^{\xi - u}$ olsun. O zaman $\lvert R(\frac xt) \rvert\, dt$, $e^u \lvert V(u) \rvert\, e^{\xi - u}\, du = e^\xi \lvert V(u) \rvert\, du$ olur. $e^\xi$'ye bölün. $\xi \ge 1$ için iddia budur.

*Madde 3.* $t = e^u$ ve kısmi toplama ile
$$ \int_0^\xi V(u)\, du = \int_1^x \frac{\psi(t)}{t^2}\, dt - \log x = \sum_{n \le x} \frac{\Lambda(n)}{n} - \frac{\psi(x)}{x} - \log x = O(1) . $$
$[a, b]$ üzerindeki integral böyle iki integralin farkıdır, dolayısıyla mutlak değeri bir $C_0$ sabitinden büyük değildir.

$2 \le x < y \le 2x$ olsun. @eq:anpt-selberg-lambda eşitliğinin $y$'de ve $x$'teki farkını alın. Bütün terimler $\ge 0$'dır, dolayısıyla
$$ (\psi(y) - \psi(x)) \log x \le 2y \log y - 2x \log x + O(x) = 2(y - x) \log x + 2y \log \frac yx + O(x) . $$
Demek ki $0 \le \psi(y) - \psi(x) \le 2(y - x) + O\big( \frac{x}{\log x} \big)$'tir. $y - x$'i çıkarın: $\lvert R(y) - R(x) \rvert \le (y - x) + O\big( \frac{x}{\log x} \big)$. $x = e^u$ ve $y = e^{u + v}$ ile $e^{u + v}$'ye bölün:
$$ \lvert V(u + v) \rvert \le \lvert V(u) \rvert + (1 - e^{-v}) + O\Big( \frac1u \Big) \le \lvert V(u) \rvert + v + O\Big( \frac1u \Big) . $$
$1 \le u$ için $x \ge e$'dir, dolayısıyla bu, iddiayı kapsar.

*Madde 4.* $V$ sınırlıdır, dolayısıyla $\alpha$ sonludur. $\beta = \limsup_{\xi \to \infty} \frac1\xi \int_0^\xi \lvert V(u) \rvert\, du$ olsun.

*Önce $\alpha \le \beta$.* $\int_0^\xi (\xi - u)\, \lvert V(u) \rvert\, du = \int_0^\xi \big( \int_0^w \lvert V(u) \rvert\, du \big)\, dw$'dir. $\varepsilon > 0$ için içteki integral en çok $(\beta + \varepsilon)\, w + O_\varepsilon(1)$'dir. Demek ki 2. madde $\xi^2 \lvert V(\xi) \rvert \le (\beta + \varepsilon)\, \xi^2 + O_\varepsilon(\xi)$ ve her $\varepsilon > 0$ için $\alpha \le \beta + \varepsilon$ verir.

*Sonra, $\alpha > 0$ ise $\beta < \alpha$.* $\ell = \min\big( \frac\alpha2, \log 2 \big)$ olsun ve $L\alpha \ge C_0 + \frac32 \ell\alpha$ olan bir $L$ seçin. Bu sayılar $\varepsilon$'a bağlı değildir. $0 < \varepsilon < 1$ olsun. Yeterince büyük bütün $a$'lar için $[a, a + L]$ üzerinde $\lvert V(u) \rvert \le \alpha + \varepsilon$'dur. Şunu gösteriyoruz:
$$ \int_a^{a + L} \lvert V(u) \rvert\, du \le L(\alpha + 2\varepsilon) - \frac{\ell\alpha}{2} . $$
Durum 1: $V$, $[a, a + L - \ell]$ üzerinde işaret değiştirmez. O zaman $\lvert V \rvert$'nin bu aralık üzerindeki integrali $\lvert \int V \rvert \le C_0$'dır. Geri kalanı en çok $\ell(\alpha + \varepsilon)$'dur. Toplam en çok $L\alpha - \frac32 \ell\alpha + \ell\alpha + \ell\varepsilon$'dur ve $\ell < L$'dir.

Durum 2: $V$ orada işaret değiştirir. $V$, $u = \log n$ noktalarındaki, yüksekliği $\frac{\Lambda(n)}{n}$ olan sıçramalar dışında süreklidir. Demek ki $[a, a + L - \ell]$'de, $V(u_0) = 0$ olan ya da $V$'nin bir işaretten ötekine sıçradığı bir $u_0$ noktası vardır. İki durumda da büyük $a$ için $\lvert V(u_0) \rvert \le u_0 e^{-u_0} \le \varepsilon$'dur. Madde 3 gereğince $0 \le v \le \ell$ ve büyük $a$ için $\lvert V(u_0 + v) \rvert \le v + 2\varepsilon$ olur. Demek ki $[u_0, u_0 + \ell]$ üzerindeki integral en çok $\frac{\ell^2}{2} + 2\varepsilon\ell \le \frac{\ell\alpha}{4} + 2\varepsilon\ell$'dir. $[a, a + L]$'nin geri kalanı en çok $(L - \ell)(\alpha + \varepsilon)$ verir. Toplam en çok $L(\alpha + 2\varepsilon) - \frac34 \ell\alpha$'dır.

Şimdi $[a, \xi]$'yi $L$ uzunluğundaki aralıklarla örtün. Sonuç, $0 < \varepsilon < 1$ olan her $\varepsilon$ için $\beta \le \alpha + 2\varepsilon - \frac{\ell\alpha}{2L}$'dir. Demek ki $\beta \le \alpha - \frac{\ell\alpha}{2L} < \alpha$'dır. Bu, $\alpha \le \beta$ ile çelişir. Demek ki $\alpha = 0$'dır; bu da $\psi(x) - x = o(x)$ demektir.

*Madde 5.* Selberg, $\psi$ yerine $\theta$ ile ve integraller yerine toplamlarla çalışır. Onun (2.14) eşitsizliği, $O\big( \frac{x \log \log x}{\log x} \big)$ hatasıyla $\lvert R(x) \rvert \le \frac{1}{\log x} \sum_{n \le x} \lvert R(\frac xn) \rvert$'dir. Bir dipnot, çarpanı $\frac{2}{\log^2 x}$ ve hatası $O\big( \frac{x}{\log x} \big)$ olan bir biçimden söz eder; bu, bizim 2. maddemize yakındır. Makalesinin Kısım 3'ünde bizim 3. maddemizin iki olgusu da vardır. Selberg her $(x, e^{K/\delta} x)$ aralığında, üzerinde $\lvert R(z) \rvert < 4\delta z$ olan daha kısa bir aralık bulur. Bu, bizim $u_0$ noktamızla ondan sonraki aralıktır. Makalesinin Kısım 4'ünde bir $\lvert R(x) \rvert < \alpha x$ sınırı daha iyisini verir ve bu adımı yineler. Biz üst limiti kullandık, dolayısıyla bir adım yeter. Giriş, Erdős'ün $x$ ile $x + \delta x$ arasındaki asallar üzerine teoremini kullanan ilk ispatı anlatır. Bu teorem için [@erdos1949]'u okuyun.
:::

::: solution exr:anpt-zagier
1. $\Phi(s) = \sum_p \frac{\log p}{p^s}$ olsun. İlk üç adım şunlardır: (I) $\zeta(s)$'nin Euler çarpımı, (II) $\zeta(s) - \frac{1}{s - 1}$'in $\sigma > 0$'a devamı ve (III) $\theta(x) = O(x)$. Adım (IV), $\zeta(s)$'nin $\sigma \ge 1$ olan sıfırı olmadığını ve $\Phi(s) - \frac{1}{s - 1}$'in orada holomorf olduğunu söyler. Adım (V), $\int_1^\infty \frac{\theta(x) - x}{x^2}\, dx$'in yakınsadığını söyler ve (VI), $\theta(x) \sim x$'tir. Bu kitapta (I) @thm:ands-euler-product, (II) @thm:gz-zeta-continuation teoremidir ve (III) @thm:cheb-bounds teoreminden çıkar. (IV) için @thm:gz-no-zeros-line teoremine ve @lem:anpt-log-derivative lemmasına bakın. (V) ve (VI), @thm:anpt-tauberian teoreminin (a) ve (b) maddeleridir. @thm:anpt-newman, analitik teoremdir.
2. $\sigma > 1$ için $-\frac{\zeta'(s)}{\zeta(s)} = \sum_p \sum_{j \ge 1} \frac{\log p}{p^{js}} = \sum_p \frac{\log p}{p^s - 1}$'dir. $\Phi(s)$ ile fark $\sum_p \frac{\log p}{p^s (p^s - 1)}$'dir. $\sigma \ge \sigma_0 > \frac12$ olsun. O zaman $\lvert p^s - 1 \rvert \ge p^{\sigma_0} - 1 \ge \big( 1 - 2^{-1/2} \big)\, p^{\sigma_0}$'dır. Demek ki terimlerin mutlak değeri en çok $4\, p^{-2\sigma_0} \log p$'dir ve bu sınırların toplamı sonludur. Seri $\sigma \ge \sigma_0$ için düzgün yakınsar ve toplamı $\sigma > \frac12$ için holomorftur.
3. $\alpha \ne 0$ gerçek olsun ve $\zeta$'nın $1 + i\alpha$'da katlılığı $m \ge 0$, $1 + 2i\alpha$'da katlılığı $\nu \ge 0$ olan sıfırları olsun. $1 - i\alpha$ ve $1 - 2i\alpha$ noktalarının katlılıkları aynıdır. Madde 2 gereğince $\varepsilon\, \Phi(1 + \varepsilon + i\beta)$, $\varepsilon \to 0$ iken, $\beta$'nın $0$, $\pm \alpha$ ve $\pm 2\alpha$ olmasına göre sırasıyla $1$, $-m$ ve $-\nu$'ye yakınsar. Şimdi
$$ \sum_{r = -2}^2 \binom{4}{2 + r}\, \Phi(1 + \varepsilon + ir\alpha) = \sum_p \frac{\log p}{p^{1 + \varepsilon}} \big( p^{i\alpha/2} + p^{-i\alpha/2} \big)^4 \ge 0 , $$
çünkü parantez $2 \cos \frac{\alpha \log p}{2}$ gerçek sayısıdır. $\varepsilon$ ile çarpın ve $\varepsilon \to 0$ yapın. Bu, $6 - 8m - 2\nu \ge 0$ verir. $m$ bir tam sayı olduğundan $m = 0$'dır. Eşitsizlik bilinen eşitsizliktir: $\big( 2 \cos \frac\alpha2 \big)^4 = (2 + 2 \cos \alpha)^2 = 2(3 + 4 \cos \alpha + \cos 2\alpha)$.
4. Kaynak, $g$'li integralin $C_-$ üzerinde 0'a yakınsadığını söyler, çünkü $e^{zT}$, $\operatorname{Re} z < 0$ içindeki kompakt kümeler üzerinde hızlı ve düzgün olarak 0'a yakınsar. Ama $C_-$ böyle bir küme değildir: $\pm iR$'de biter. Eksik ayrıntı, bu noktaların yakınındaki kısa yaylar için bir sınırdır. İntegrali alınan fonksiyonun geri kalanı orada en çok $M$'dir. Demek ki yayların $-\eta \le \operatorname{Re} z \le 0$ olan parçaları her $T$ için en çok $M\eta$'nın bir sabit katı kadar katkı yapar. $C_-$'nin geri kalanı üzerinde yakınsama düzgündür. Önce küçük bir $\eta$, sonra büyük bir $T$ alın. Bizim ispatımız yaylar üzerindeki integrali hesaplar ve $\frac{2M}{\pi T}$ sınırını elde eder.
:::

::: solution exr:anpt-count-program
@sec:anpt-computing kısmındaki `PrimeCount` fonksiyonu böyle bir programdır. Tablonun $4, 25, 168, 1229, 9592, 78\,498$ değerlerini ve $\pi(10^{10}) = 455\,052\,511$'i verir. $x = 10^8$ için $614\,552$, $x = 10^{10}$ için $15\,697\,618$ çıkarma gerektirir.

İki sayının oranı $25.5$'tir. $x^{3/4}$ sınırı $100^{3/4} = 31.6$ verirdi. Sayı daha küçüktür, çünkü bütün tam sayılar değil, yalnızca $p$ asalları çıkarma gerektirir. Asalların yoğunluğu $\frac{1}{\log x}$ büyüklüğünde bir çarpan verir ve $31.6 \cdot \frac{8}{10} = 25.3$'tür.
:::

::: solution exr:anpt-lean
Sınır, $x \ge 1$ için $\lvert \psi(x) - \theta(x) \rvert \le 2 \sqrt x \log x$ olduğunu söyler. Demek ki fark $O(\sqrt x \log x)$'tir ve bu $o(x)$'tir. $\psi \sim x$ ifadesi $\psi(x) - x$'in $o(x)$ olması demektir ve $\psi(x) - x$, $\psi(x) - \theta(x)$ ile $\theta(x) - x$'in toplamıdır.

```lean
import Mathlib.NumberTheory.LSeries.WeakPNT

open Filter Asymptotics Chebyshev

theorem psi_of_theta (h : θ ~[atTop] (id : ℝ → ℝ)) : ψ ~[atTop] (id : ℝ → ℝ) := by
  have hb : (fun x ↦ ψ x - θ x) =O[atTop] fun x ↦ √x * Real.log x := by
    refine IsBigO.of_bound 2 ?_
    filter_upwards [eventually_ge_atTop 1] with x hx
    have h1 := abs_psi_sub_theta_le_sqrt_mul_log hx
    have h2 : 0 ≤ √x * Real.log x := mul_nonneg (Real.sqrt_nonneg x) (Real.log_nonneg hx)
    rw [Real.norm_eq_abs, Real.norm_eq_abs, abs_of_nonneg h2]
    linarith
  have hl : (fun x ↦ √x * Real.log x) =o[atTop] (id : ℝ → ℝ) := by
    have h1 := (isBigO_refl (fun x : ℝ ↦ √x) atTop).mul_isLittleO
      (isLittleO_log_rpow_atTop (r := 1 / 2) (by norm_num))
    refine h1.congr' EventuallyEq.rfl ?_
    filter_upwards [eventually_ge_atTop 0] with x hx
    rw [← Real.sqrt_eq_rpow, Real.mul_self_sqrt hx, id]
  have hs : ψ - (id : ℝ → ℝ) = (fun x ↦ ψ x - θ x) + (θ - id) := by
    ext x
    simp
  rw [IsEquivalent, hs]
  exact (hb.trans_isLittleO hl).add h
```

Mathlib'de ilk yarı `Chebyshev.isLittleO_psi_sub_theta_id` olarak da vardır ve bu, ispatı çok daha kısaltır: `(isLittleO_psi_sub_theta_id.add h).congr_left fun x ↦ by simp`.
:::
