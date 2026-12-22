---
title: Bağımsız değişkenlerin toplamları
source: content/P1-probability/09-generating-functions-and-transforms/02-gf-sums.md
source_hash: "13f134bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki hilesiz zar atın ve $X$ ile $Y$ iki sayı olsun. $(1, 6), (2, 5), \ldots, (6, 1)$ altı ikilisinde $X + Y$ toplamı 7'dir, bu yüzden $\mathbb{P}(X + Y = 7) = \frac{6}{36}$. Şimdi iki zarın pgf'lerini çarpın:
$$ G(s)^2 = \tfrac{1}{36} (s + s^2 + \cdots + s^6)(s + s^2 + \cdots + s^6) . $$
Çarpımı açtığımızda her $(i, j)$ ikilisi bir $s^i s^j = s^{i+j}$ terimi verir. Böylece $s^7$'nin katsayısı toplamı 7 olan ikilileri sayar ve $\frac{6}{36}$'dır. $G(s)^2$'nin her katsayısı toplamın bir olasılığıdır. @fig:gf-sum-of-dice bu kaydı ve onun verdiği iki ve üç zarın toplamlarının dağılımlarını gösteriyor.

::: figure fig:gf-sum-of-dice {fig=p1-sum-of-dice-pgf width=1}
Pgf'leri çarparak zar toplamları. (a) $(s + \cdots + s^6)^2$ açılımındaki 36 çarpım $s^i s^j$, her hücrede $i + j$ üssü ile. Üssü 7 olan altı hücre vurgu renginde tek bir köşegen üzerindedir. (b) $G(s)^2$'nin katsayıları, iki zarın toplamının dağılımı. (c) $G(s)^3$'ün katsayıları, üç zarın toplamının dağılımı; en büyük değerler 10 ve 11'de $\frac{27}{216}$'dır.
:::

## Çarpım kuralı

Zarlar genel bir kuralın örneğidir. Bağımsız değişkenler için toplamın pgf'si, pgf'lerin çarpımıdır.

::: theorem thm:pgf-sum-independent (Bağımsız değişkenlerin toplamının pgf'si)
$X$ ve $Y$, $\{0, 1, 2, \ldots\}$ içinde değer alan bağımsız rastgele değişkenler olsun. O zaman iki pgf'nin de mutlak yakınsadığı her $s$ için, özellikle $|s| \le 1$ için şu eşitlik geçerlidir:
$$ G_{X+Y}(s) = G_X(s) \, G_Y(s) $$
:::

::: proof
$p_k = \mathbb{P}(X = k)$ ve $r_j = \mathbb{P}(Y = j)$ olsun. $\{X + Y = n\}$ olayı, $k = 0, \ldots, n$ için $\{X = k, Y = n - k\}$ olaylarının ayrık birleşimidir. Bağımsızlık gereğince (@def:independent-random-variables) şu bulunur:
$$ \mathbb{P}(X + Y = n) = \sum_{k=0}^{n} p_k \, r_{n-k} . $$
Bu, $\sum p_k s^k$ ve $\sum r_j s^j$ serilerinin çarpımında $s^n$'nin katsayısıdır. İki seri de mutlak yakınsadığında, çarpım serisi toplamların çarpımına mutlak yakınsar (@prop:ps-product). Böylece $G_X(s) G_Y(s) = \sum_n \mathbb{P}(X + Y = n) s^n = G_{X+Y}(s)$.
:::

::: lean thm:pgf-sum-independent
:::

İkinci ispat tek satırdır. $s^X$ ve $s^Y$ değişkenleri bağımsız değişkenlerin fonksiyonlarıdır, bu yüzden bağımsızdırlar (@prop:jd-functions-independent). $|s| \le 1$ için sınırlıdırlar ve bağımsız değişkenlerin çarpımının beklenen değeri beklenen değerlerin çarpımıdır (@thm:expectation-product-independent). Böylece $\mathbb{E}[s^{X+Y}] = \mathbb{E}[s^X s^Y] = \mathbb{E}[s^X] \, \mathbb{E}[s^Y]$.

$X_1 + \cdots + X_{n-1}$ toplamı ilk $n - 1$ değişkenin bir fonksiyonudur, bu yüzden $X_1, \ldots, X_n$ bağımsız olduğunda $X_n$'den bağımsızdır (Bölüm 7). $n$ üzerinden tümevarımla teorem $n$ terime genişler.

::: corollary cor:gf-pgf-sum-many (Çok terim)
$X_1, \ldots, X_n$, $\{0, 1, 2, \ldots\}$ içinde değer alan bağımsız değişkenler olsun ve $S = X_1 + \cdots + X_n$ olsun. O zaman $|s| \le 1$ için $G_S(s) = G_{X_1}(s) \cdots G_{X_n}(s)$. Bütün $X_i$ aynı $G$ pgf'sine sahipse $G_S = G^n$.
:::

::: lean cor:gf-pgf-sum-many
:::

Pgf'lerin tekliğiyle birlikte (@prop:gf-pgf-properties, madde 3), çarpım kuralı bir toplamın dağılımını belirler. Bu, Bölüm 5'te emek isteyen sonuçların kısa ispatlarını verir.

::: example ex:gf-sum-laws (Örnek: klasik dağılımların toplamları)
$X$ ve $Y$ bağımsız olsun ve $q = 1 - p$ olsun.

1. $X \sim \operatorname{Bin}(m, p)$ ve $Y \sim \operatorname{Bin}(n, p)$ ise $G_{X+Y}(s) = (q + ps)^m (q + ps)^n = (q + ps)^{m+n}$. Yani $X + Y \sim \operatorname{Bin}(m + n, p)$. $m = n = 1$ ve tümevarımla, $n$ bağımsız $\operatorname{Ber}(p)$ değişkeninin toplamı $\operatorname{Bin}(n, p)$'dir.
2. $X \sim \operatorname{Poisson}(\lambda)$ ve $Y \sim \operatorname{Poisson}(\mu)$ ise $G_{X+Y}(s) = e^{\lambda(s-1)} e^{\mu(s-1)} = e^{(\lambda + \mu)(s-1)}$. Yani $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$.
3. $T_1, \ldots, T_r$ bağımsız ve $\operatorname{Geom}(p)$ olsun. Toplamlarının pgf'si $|s| < 1/q$ için $\big( ps / (1 - qs) \big)^r = p^r s^r (1 - qs)^{-r}$'dir. Binom serisi (@thm:binomial-series) $|x| < 1$ için $(1 - x)^{-r} = \sum_{j \ge 0} \binom{r + j - 1}{j} x^j$ verir. $x = qs$ ve $n = r + j$ ile, $s^n$'nin katsayısı $n \ge r$ için $\binom{n-1}{r-1} p^r q^{n-r}$'dir. Yani toplam $\operatorname{NegBin}(r, p)$'dir; @prop:dl-negative-binomial-sum bunu sayarak göstermişti.
:::

::: example ex:gf-three-dice (Örnek: üç zar)
Üç hilesiz zarın toplamının 10 olma olasılığını bulun. Toplamın pgf'si şudur:
$$ G(s)^3 = \frac{1}{216} (s + \cdots + s^6)^3 = \frac{s^3}{216} \Big( \frac{1 - s^6}{1 - s} \Big)^3 = \frac{s^3}{216} (1 - 3s^6 + 3s^{12} - s^{18}) (1 - s)^{-3} . $$
Binom serisi $(1 - s)^{-3} = \sum_{j \ge 0} \binom{j + 2}{2} s^j$ verir. $s^{10}$'un katsayısı gerekir, yani $s^3$ çarpanından sonra $s^7$'nin katsayısı. $1 - 3s^6 + \cdots$ ifadesinin yalnızca ilk iki terimi katkı verir: $\binom{9}{2} - 3 \binom{3}{2} = 36 - 9 = 27$. Yani $\mathbb{P}(\text{toplam} = 10) = \frac{27}{216} = \frac18$. Üçlüleri elle saymak, daha çok emekle aynı 27'yi verir.
:::

## Terim sayısı rastgele olan toplamlar

Bir böcek $N$ yumurta bırakır ve her yumurta, diğer yumurtalardan ve $N$'den bağımsız olarak $p$ olasılığıyla çatlar. Çatlayan yumurtaların sayısı $S$, $N$ göstergenin toplamı $X_1 + \cdots + X_N$'dir ve $N$ rastgeledir. Bölüm 8 böyle bir toplamın beklenen değerini bulmuştu (@thm:wald-identity). Üreten fonksiyonlar bunun bütün dağılımını verir.

::: proposition prop:gf-random-sum (Rastgele bir toplamın pgf'si)
$X_1, X_2, \ldots$, $\{0, 1, 2, \ldots\}$ içinde değer alan ve ortak bir $G_X$ pgf'sine sahip rastgele değişkenler olsun. $N$, $\{0, 1, 2, \ldots\}$ içinde değer alan ve pgf'si $G_N$ olan bir rastgele değişken olsun ve $N, X_1, X_2, \ldots$ bağımsız olsun. $S = X_1 + \cdots + X_N$ olsun ve $N = 0$ iken $S = 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ G_S(s) = G_N\big( G_X(s) \big) , \qquad |s| \le 1 . $$
:::

::: proof
$S_n = X_1 + \cdots + X_n$ olsun ve $S_0 = 0$ olsun. $\{N = n\}$ olayında $S = S_n$. $S_n$ değişkeni $X_1, \ldots, X_n$'nin bir fonksiyonudur, bu yüzden $N$'den bağımsızdır. Sayılabilir toplamsallıkla şu bulunur:
$$ \mathbb{P}(S = k) = \sum_{n \ge 0} \mathbb{P}(N = n, \, S_n = k) = \sum_{n \ge 0} \mathbb{P}(N = n) \, \mathbb{P}(S_n = k) . $$
$s^k$ ile çarpın ve $k$ üzerinden toplayın. $|s| \le 1$ için çift seri mutlak yakınsar, çünkü terimlerinin mutlak değerlerinin toplamı en çok $\sum_{n, k} \mathbb{P}(N = n) \mathbb{P}(S_n = k) = 1$'dir. Bu yüzden önce $k$ üzerinden toplayabiliriz:
$$ G_S(s) = \sum_{n \ge 0} \mathbb{P}(N = n) \sum_{k \ge 0} \mathbb{P}(S_n = k) s^k = \sum_{n \ge 0} \mathbb{P}(N = n) \, G_X(s)^n = G_N\big( G_X(s) \big) , $$
Burada @cor:gf-pgf-sum-many kullanıldı. Son adım $|G_X(s)| \le 1$ olduğunu kullanır, bu yüzden $G_N$ serisi $G_X(s)$ noktasında yakınsar.
:::

::: lean prop:gf-random-sum
:::

::: example ex:gf-eggs (Örnek: çatlayan yumurtalar)
$N \sim \operatorname{Poisson}(\lambda)$ ve $X_i \sim \operatorname{Ber}(p)$ olsun, $q = 1 - p$ ile. O zaman şu bulunur:
$$ G_S(s) = G_N(q + ps) = e^{\lambda (q + ps - 1)} = e^{\lambda p (s - 1)} . $$
Bu, $\operatorname{Poisson}(\lambda p)$'nin pgf'sidir, yani $S \sim \operatorname{Poisson}(\lambda p)$. Bir böcek ortalama 50 yumurta bırakıyor ve her biri 0.1 olasılıkla çatlıyorsa, yavru sayısı $\operatorname{Poisson}(5)$'tir.
:::

Zincir kuralı beklenen değeri yeniden verir. $0 \le s < 1$ için $G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$. $s \to 1$ iken $G_X(s) \to 1$ olur ve @prop:gf-pgf-moments, $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$ sonucunu verir. Bu, $\{0, 1, 2, \ldots\}$ içinde değer alan değişkenler için Wald özdeşliğidir.

## Bir pgf tablosu

Tablo, Bölüm 5'teki dağılımların pgf'lerini, serinin $R$ yarıçapıyla ve $G'(1)$ beklenen değeriyle birlikte toplar. Önceki gibi $0 < p < 1$, $q = 1 - p$ ve $\lambda > 0$.

| dağılım | $G_X(s)$ | $R$ | $\mathbb{E}[X] = G'(1)$ |
|---|---|---|---|
| $\operatorname{Ber}(p)$ | $q + ps$ | $\infty$ | $p$ |
| $\operatorname{Bin}(n, p)$ | $(q + ps)^n$ | $\infty$ | $np$ |
| $\operatorname{Geom}(p)$ | $\dfrac{ps}{1 - qs}$ | $1/q$ | $1/p$ |
| $\operatorname{NegBin}(r, p)$ | $\Big( \dfrac{ps}{1 - qs} \Big)^r$ | $1/q$ | $r/p$ |
| $\operatorname{Hyp}(N, K, n)$ | $\sum_{k=0}^{n} \binom{K}{k} \binom{N-K}{n-k} s^k / \binom{N}{n}$ | $\infty$ | $nK/N$ |
| $\operatorname{Poisson}(\lambda)$ | $e^{\lambda(s-1)}$ | $\infty$ | $\lambda$ |

Hipergeometrik pgf, daha kısa kapalı bir biçimi olmayan bir polinomdur. $n$ eşit çarpanın çarpımı değildir, çünkü geri koymadan yapılan çekilişler bağımsız değildir.

::: pitfall pit:gf-independence-needed (Çarpım kuralı bağımsızlık ister)
$X \sim \operatorname{Ber}(\frac12)$ ve $Y = X$ olsun. O zaman $X + Y = 2X$, 0 ve 2 değerlerini alır ve $G_{X+Y}(s) = \frac12 (1 + s^2)$'dir. $G_X(s) G_Y(s) = \frac14 (1 + s)^2$ çarpımı ise farklı bir dağılım olan $\operatorname{Bin}(2, \frac12)$'nin pgf'sidir. Pgf'leri çarpmadan önce terimlerin bağımsız olduğunu kontrol edin.
:::

::: check chk:gf-sums
1. $X \sim \operatorname{Bin}(3, \frac12)$ ve $Y \sim \operatorname{Bin}(5, \frac12)$ bağımsız olsun. $X + Y$'nin dağılımı nedir?
2. $X \sim \operatorname{Poisson}(1)$ ve $Y \sim \operatorname{Poisson}(2)$ bağımsız olsun. $\mathbb{P}(X + Y = 1)$ değerini bulun.
3. Bir kutuda $N \sim \operatorname{Bin}(10, \frac12)$ mektup var ve her mektup bağımsız olarak $\frac13$ olasılıkla saklanıyor. Saklanan mektupların sayısının pgf'sini ve dağılımını bulun.
:::
