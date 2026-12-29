---
title: "Çözümler"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/solutions.md
source_hash: "44784e50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:taub-opening
1. $\psi(\frac xn)$'nin ortalaması, $q(y) = \psi(y)/y \to c$ ve $q$ sınırlı olmak üzere $\sum_{n \le x} \frac1n \, q \big( \frac xn \big)$'dir. Verilen $\varepsilon$ için, $y \ge Y$ iken $|q(y) - c| \le \varepsilon$'dur. $n > \frac xY$ olan terimlerin ağırlıklarının toplamı sınırlıdır, dolayısıyla ortalama, $|r(x)| \le \varepsilon \ln x + O(1)$ ile $c \ln x + r(x)$'tir. @eq:taub-factorial-mean gereğince aynı zamanda $\ln x + O(1)$'dir. Demek ki $c = 1$'dir.
2. $y = e^u$ ve $t = e^x$ ile $\int_{-\infty}^{x} e^{-(x - u)} h(u) \, du$'dur. Demek ki $v \ge 0$ için $k(v) = e^{-v}$ ve $v < 0$ için $k(v) = 0$'dır.
3. Hiçbiri için. Tek sayı olan $n$ için $n a_n = -n$'dir ve bunun bir alt sınırı yoktur.
:::

::: answer chk:taub-tauber
1. En çok $0.01 + 0.01 = 0.02$.
2. Abel ortalamaları $\frac12$'ye yakınsar. $\frac1n \sum_{k=1}^{n} k (-1)^k$ ortalaması çift sayı olan $n$ için $\frac12$, tek sayı olan $n$ için $-\frac{n + 1}{2n}$'dir. 0'a yakınsamaz, dolayısıyla seri yakınsamaz.
3. $-x$ ve $\lfloor x \rfloor$ fonksiyonları yavaş azalandır. $-x^2$ fonksiyonu değildir, çünkü $[x, x + \delta]$ üzerinde $2x\delta$'dan fazla düşer. $-\lfloor x \rfloor$ fonksiyonu değildir, çünkü her tam sayıda 1 düşer.
:::

::: answer chk:taub-karamata
1. $D(x) = \frac{1}{1 - x} + \frac{1}{1 + x}$'tir, dolayısıyla $(1 - x) D(x) \to 1 = A$ olur. Terimler $2, 0, 2, 0, \dots$'dır ve $\frac1N \sum_{n \le N} d_n \to 1$ olur.
2. $p(0) \le g(0) = 0$ ve $P(1) \ge g(1) = 1$'dir.
3. Uygulanamaz. $n a_n = (-1)^n \sqrt n$'dir ve bu alttan sınırlı değildir. Seri yakınsar, çünkü terimlerinin işaretleri dönüşümlüdür ve mutlak değerleri azalarak 0'a gider.
:::

::: answer chk:taub-division
1. Doğrusal parçanın ortasındaki değer olan $\frac12$'dir.
2. $0 \le A < 1$ için. @ex:taub-zero gereğince dönüşüm $\xi = \pm 1$'de 0'dır ve $|\xi| < 1$ olan bir sıfırı yoktur.
3. Bu aralığın dışında $\hat V$, 1 değildir ve $1 - \hat w = \hat k / \hat k(\xi_0)$ artık doğru değildir. Orada $\hat E = 0$ olduğunu görmek için $\hat G = 0$'ı kullanırız.
:::

::: answer chk:taub-wiener
1. $k(x) = e^{-|x|}$ için $\hat k(0) = 2$'dir, dolayısıyla $c = 3$'tür. Dönüşümün sıfırı yoktur. $[x, x + 1]$ üzerindeki ortalamanın çekirdeğinin integrali 1'dir, dolayısıyla limiti 3'tür.
2. Hayır. Düzgün sürekli bir fonksiyon yavaş azalandır.
3. Birinci yarısı, çünkü $\mathbf{1}_{[0, 1]}$'in dönüşümü $\xi = 1$'de 0'dır.
:::

::: answer chk:taub-littlewood
1. $v \ge 0$ için $k(v) = e^{-v}$ ile $\hat k(\xi) = \int_0^\infty e^{-v (1 + 2\pi i \xi)} \, dv = \frac{1}{1 + 2\pi i \xi}$'dir.
2. @prop:taub-abel-kernel ve @thm:taub-pitt gereğince $h(x) \to 2$ olur, çünkü $\hat k(0) = 1$'dir.
3. $(k * h)(x) = \operatorname{Re} \big( \hat k(1) e^{2\pi i x} \big)$'tir. Bu, $\pm 0.000325$ arasında salınır, $h$ ise $\pm 1$ arasında salınır. Abel ortalamalarının üç ondalık basamaklı bir tablosu yalnızca sıfırlar gösterirdi.
:::

::: answer chk:taub-prime
1. $2 (u - 2) - (u - a - 2) - (u - b - 2) = a + b$.
2. Ancak ve ancak $\frac ab$ irrasyonelse. $\xi \ne 0$'daki dönüşüm ancak ve ancak $e^{-2\pi i a \xi} = e^{-2\pi i b \xi} = 1$ ise, yani $a\xi$ ve $b\xi$ tam sayıysa 0'dır. $m, n \ge 1$ tam sayılarıyla $\frac ab = \frac mn$ ise $\xi = \frac ma = \frac nb$ böyle bir noktadır.
3. $\pi(2x) \frac{\ln x}{x} = \frac{\pi(2x) \ln 2x}{2x} \cdot 2 \cdot \frac{\ln x}{\ln 2x} \to 2$ olur. $\pi(x) \frac{\ln x}{x} \to 1$'i çıkarırız.
:::

::: answer chk:taub-ikehara
1. $F(s) = \sum_m m^{-2s} = \zeta(2s)$'dir. $\operatorname{Re} s \ge 1$ için süreklidir, dolayısıyla $c = 0$'dır. Sonuç, $x$'e kadar olan karelerin sayısının $x$'e oranının 0'a yakınsadığını söyler. Bu doğrudur, çünkü bunlardan $\lfloor \sqrt x \rfloor$ tane vardır.
2. Sol tarafta $\sigma \to 0+$ limitinde. $h$'li integrallerde integrali alınan fonksiyonlar $\ge 0$'dır ve artar, dolayısıyla $F_\lambda * h$'nin sonlu olduğunu henüz bilmediğimiz hâlde monoton yakınsaklık uygulanır. Adım 2, $F_1 \ge 0$'ı yeniden kullanır.
3. $S(t)$, $a_n = 1$ olan toplamdır, dolayısıyla $f(s) = \frac{\zeta(s)}{s}$'dir. O zaman $f(s) - \frac{1}{s - 1} = \frac1s \big( \zeta(s) - \frac{1}{s - 1} - 1 \big)$'dir ve bu, @thm:gz-zeta-continuation gereğince $\operatorname{Re} s \ge 1$ için süreklidir.
:::

::: answer chk:taub-remainder
1. $n = 6$ için: $\mu(3) \ln 2 + \mu(2) \ln 3 = -\ln 6$ ve $-\mu(6) \ln 6 = -\ln 6$. $n = 12$ için: $\Lambda(\frac nd) \ne 0$ olan bölenler $d = 6, 3, 4$'tür ve $\mu(6) \ln 2 + \mu(3) \ln 2 + \mu(4) \ln 3 = 0$'dır. $n = 8$ için: $(\mu(4) + \mu(2) + \mu(1)) \ln 2 = 0$.
2. $E(x)$ asal çarpanlarının sayısı çift sayı olanların, $U(x)$ asal çarpanlarının sayısı tek sayı olanların sayısı olsun. O zaman $E + U = Q$ ve $E - U = M$'dir. Demek ki $E = \frac12 (Q + M) = \frac12 \big( \frac{6}{\pi^2} + o(1) \big) x$'tir.
3. $R(y) = \psi(y) - \lfloor y \rfloor$ fonksiyonu $y \ge Y$ için mutlak değerce en çok $\varepsilon y + 1$'dir. Demek ki $d \le \frac xY$ olan terimlerin toplamı en çok $\varepsilon x (1 + \ln x) + \frac xY$'dir. $x \ln x$'e böler ve $|M(x)|/x$'in üst limitinin en çok $\varepsilon$ olduğunu görürüz.
:::

::: answer chk:taub-link-prime-numbers
1. $x = e^t$ ile integral $\int_1^\infty \frac{\psi(x) - x}{x^2} \, dx$'tir. $\psi$ azalmayan olduğundan integralin yakınsaması $\psi(x) \sim x$'i gerektirir.
2. “Sıfır yoktur” adımı. Formül $\hat K \big( \frac{\tau}{2\pi} \big) = 0$ verirdi ve Wiener teoremi $K$ için kullanılamazdı.
:::

## Çözümler

::: solution exr:taub-cosine
1. $f(x) = \sum_{n \ge 1} \frac{\cos n\theta}{n} x^n$ olsun. Yakınsaklık aralığının içinde terim terim türev alırız:
$$ f'(x) = \operatorname{Re} \sum_{n=1}^{\infty} e^{i n \theta} x^{n-1} = \operatorname{Re} \frac{e^{i\theta}}{1 - x e^{i\theta}} = \frac{\cos \theta - x}{1 - 2x \cos \theta + x^2} . $$
Bu, $-\frac12 \ln (1 - 2x \cos \theta + x^2)$'nin türevidir ve iki fonksiyon da $x = 0$'da 0'dır.
2. $x \to 1-$ iken fonksiyon $-\frac12 \ln (2 - 2 \cos \theta) = -\frac12 \ln \big( 4 \sin^2 \frac\theta2 \big) = -\ln \big( 2 \sin \frac\theta2 \big)$'ye yakınsar, çünkü $0 < \frac\theta2 < \pi$'dir. $n |a_n| \le 1$ olduğundan @cor:taub-littlewood bu değere yakınsaklık verir. Tauber'in birinci teoremi $n a_n = \cos n\theta \to 0$'ı gerektirir ve bu yanlıştır: $\cos n\theta$, 0'a yakınsa $\cos 2n\theta = 2 \cos^2 n\theta - 1$, $-1$'e yakındır.
3. $\theta = 0$ için fonksiyon $-\ln (1 - x)$'tir ve sonsuza ıraksar. Seri harmonik seridir ve ıraksar. $f$'nin limiti üzerine varsayım sağlanmaz.
:::

::: solution exr:taub-shift
1. Sınır aynıdır. Verilen $\varepsilon$ için aynı $\delta$'yı ve $X$'in yerine $X - a$'yı alırız.
2. İki fonksiyon için $\frac\varepsilon2$'ye $\delta_1, X_1$ ve $\delta_2, X_2$ karşılık geliyorsa toplam için $\varepsilon$'a $\delta = \min(\delta_1, \delta_2)$ ve $X = \max(X_1, X_2)$ karşılık gelir. Sınırlar toplanır.
3. @fig:taub-slowly içindeki gibi $h(x) = 1 - (x - \lfloor x \rfloor)$ olsun. $-h$ fonksiyonu her tam sayıda 1 düşer ve $\varepsilon < 1$ için hiçbir $\delta$ işe yaramaz. Sabit $-1$ fonksiyonu sınırlı ve yavaş azalandır ve $h$ ile çarpımı $-h$'dir. Demek ki çarpım yavaş azalan olmayabilir. Ayrıca $\ge 0$ olan iki fonksiyon için çarpım yavaş azalandır: $0 \le h_1, h_2 \le M$ ile $h_1(y) h_2(y) - h_1(x) h_2(x) = (h_1(y) - h_1(x)) h_2(y) + h_1(x) (h_2(y) - h_2(x)) \ge -2M\varepsilon$'dur.
:::

::: solution exr:taub-trapezoid-kernel
1. $x \ne 0$ için birinci çarpan çift fonksiyon olduğundan integral gerçektir. Kısmi integrasyonla
$$ 2 \int_0^\lambda \Big( 1 - \frac\xi\lambda \Big) \cos 2\pi x \xi \, d\xi = \frac{2}{\lambda} \int_0^\lambda \frac{\sin 2\pi x \xi}{2\pi x} \, d\xi = \frac{1 - \cos 2\pi \lambda x}{2 \pi^2 \lambda x^2} = \frac{\sin^2 \pi \lambda x}{\pi^2 \lambda x^2} = F_\lambda(x) . $$
$x = 0$ için üçgenin $\lambda = F_\lambda(0)$ alanıdır.
2. Madde 1 gereğince $F_\lambda(x) = \frac{1 - \cos 2\pi\lambda x}{2\pi^2 \lambda x^2}$'dir. Demek ki
$$ V_r(x) = \frac{2 (1 - \cos 4\pi r x)}{4 \pi^2 r x^2} - \frac{1 - \cos 2\pi r x}{2\pi^2 r x^2} = \frac{\cos 2\pi r x - \cos 4 \pi r x}{2\pi^2 r x^2} . $$
Ayrıca $V_r(0) = 2 \cdot 2r - r = 3r$'dir. $rx = \frac12$ için pay $-1 - 1 = -2$'dir, dolayısıyla $V_r \big( \frac{1}{2r} \big) = -\frac{4r}{\pi^2} < 0$'dır.
3. Hemen her yerde $v \ge 0$ olsun. O zaman $\int v = \hat v(0) = 1$ ve $\operatorname{Re} \hat v(r) = \int v(x) \cos 2\pi r x \, dx = 1$'dir. Demek ki $\int v(x) (1 - \cos 2\pi r x) \, dx = 0$'dır. İntegrali alınan fonksiyon $\ge 0$'dır ve $1 - \cos 2\pi r x$ yalnızca sayılabilir bir kümede 0'dır. Demek ki hemen her yerde $v = 0$'dır ve bu, $\int v = 1$ ile çelişir.
:::

::: solution exr:taub-alternating
1. $f(x) = \frac{1}{1 + x}$ ve $f(1 - \frac1N) = \frac{N}{2N - 1}$'dir. $s_N$ kısmi toplamı çift sayı olan $N$ için 1, tek sayı olan $N$ için 0'dır. Demek ki fark $\frac{N - 1}{2N - 1}$ ya da $-\frac{N}{2N - 1}$'dir ve sırayla $\frac12$'ye ve $-\frac12$'ye yaklaşır.
2. Kuvvet serisi $0 \le x < 1$ için yakınsar ve $f(x) \to \frac12$ olur. Demek ki ortalama üzerine varsayımlar sağlanır. $n a_n \to 0$ ve $n a_n \ge -C$ koşullarının ikisi de sağlanmaz, çünkü tek sayı olan $n$ için $n a_n = -n$'dir.
3. $f'(x) = -\frac{1}{(1 + x)^2}$ sınırlıdır, dolayısıyla $(1 - x) f'(x) \to 0$ olur. Varsayımı sağlanmadığı hâlde ispatın 1. adımının sonucu burada doğrudur. Adım 2 başarısız olur: $n a_n + C$ sayılarının hepsinin $\ge 0$ olduğu bir $C$ sabiti yoktur ve Karamata teoremi uygulanamaz. Sonucu da yanlıştır, çünkü $\frac1n \sum_{k \le n} k a_k$, $\pm \frac12$'ye yakındır.
:::

::: solution exr:taub-power-weight
1. $t = e^{-v}$ ve ardından $y = (m + 1) v$ ile
$$ \int_0^1 t^m w(t) \, dt = \frac{1}{\Gamma(\alpha)} \int_0^\infty e^{-(m+1) v} v^{\alpha - 1} \, dv = \frac{1}{\Gamma(\alpha)} \cdot \frac{\Gamma(\alpha)}{(m + 1)^\alpha} = (m + 1)^{-\alpha} . $$
$q(t) = t^m$ ve $y = x^{m+1}$ için
$$ (1 - x)^\alpha \sum_{n=0}^{\infty} d_n x^{n (m+1)} = \Big( \frac{1 - x}{1 - x^{m+1}} \Big)^\alpha (1 - y)^\alpha D(y) \to \frac{A}{(m + 1)^\alpha} \qquad (x \to 1-) . $$
İddianın iki tarafı da $q$'ya göre doğrusaldır.
2. $0 < \eta \le \frac14$ ile $g$, $G_+$, $G_-$, @thm:taub-karamata ispatındaki gibi olsun ve $p$ ile $P$'yi oradaki gibi seçin. O zaman $p \le g \le P$ ve $P - p \le (G_+ - G_-) + 4\eta$'dır. $G_+ - G_-$ fonksiyonu en çok $e$'dir ve $[\frac1e - \eta, \frac1e + \eta]$ dışında 0'dır. $[\frac1e - \frac14, \frac1e + \frac14]$ üzerinde $w$ ağırlığı sınırlıdır ve madde 1 gereğince $\int_0^1 w \, dt = 1$'dir. Demek ki $\alpha$'ya bağlı bir sabitle $\int_0^1 (P - p) w \, dt = O(\eta)$'dır. Oradaki 2. adımda olduğu gibi, $(1 - e^{-1/N})^\alpha \sum_{n \le N} d_n$'nin limitleri $A \int p w$ ile $A \int P w$ arasındadır. Demek ki bu dizi şu sayıya yakınsar:
$$ A \int_0^1 g w \, dt = \frac{A}{\Gamma(\alpha)} \int_{1/e}^{1} \Big( \ln \frac1t \Big)^{\alpha - 1} \frac{dt}{t} = \frac{A}{\Gamma(\alpha)} \int_0^1 v^{\alpha - 1} \, dv = \frac{A}{\alpha \Gamma(\alpha)} = \frac{A}{\Gamma(1 + \alpha)} . $$
Son olarak $N^\alpha (1 - e^{-1/N})^\alpha \to 1$ olur.
3. Burada $d_n = n + 1$, $\alpha = 2$ ve $A = 1$'dir. Toplam $\frac{(N + 1)(N + 2)}{2}$'dir ve $N^2$'ye bölününce $\frac12 = \frac{1}{\Gamma(3)}$'e yakınsar.
:::

::: solution exr:taub-cesaro
1. Büyük $n$ için $m > n$'dir ve ortalama şudur:
$$ \frac{(m + 1) \sigma_m - (n + 1) \sigma_n}{m - n} = \sigma_m + \frac{n + 1}{m - n} (\sigma_m - \sigma_n) . $$
Burada $\frac{n + 1}{m - n} \to \frac{1}{\lambda - 1}$ sınırlı kalır ve $\sigma_m - \sigma_n \to 0$ olur. Demek ki limit $s$'dir.
2. $n < k \le m$ için $s_k - s_n = \sum_{j=n+1}^{k} a_j \ge -C \, \frac{k - n}{n} \ge -C (\lambda - 1)$'dir. $k$ üzerinden ortalama alır ve $s_n \le (\text{ortalama}) + C (\lambda - 1)$ elde ederiz. Demek ki $s_n$'nin üst limiti en çok $s + C (\lambda - 1)$'dir.
3. $l = \lfloor n / \lambda \rfloor$ olsun. $\frac{l + 1}{n - l} \to \frac{1}{\lambda - 1}$ olduğundan $s_k$'nin $l < k \le n$ üzerinden ortalaması, madde 1'deki gibi $s$'ye yakınsar. Bu $k$'ler için $s_n - s_k \ge -C \, \frac{n - k}{k + 1} \ge -C \, \frac{n - l}{l + 1}$'dir. $l + 1 > \frac n\lambda$ ve $n - l < n - \frac n\lambda + 1$ olduğundan bu, en az $-C \big( \lambda - 1 + \frac\lambda n \big)$'dir. Demek ki $s_n$'nin alt limiti en az $s - C (\lambda - 1)$'dir. İki sınır da her $\lambda > 1$ için geçerlidir, dolayısıyla $s_n \to s$ olur.
:::

::: solution exr:taub-fourier
1. @thm:bv-jordan gereğince $f$ fonksiyonu sınırlıdır ve tek yönlü limitleri vardır. $\theta$'yı sabit tutun; $a_0 = \hat f(0)$ ve $n \ge 1$ için $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$ olsun. $\sum a_n$'nin kısmi toplamları $S_N(\theta)$'dır ve $\sigma_N$ aritmetik ortalamaları Fejér'inkilerdir. @thm:fejr-fejer içindeki madde 3 gereğince $s = \frac12 (f(\theta+) + f(\theta-))$'ye yakınsarlar. @prop:fser-bounded-variation gereğince $n |a_n| \le \frac{2V}{\pi}$'dir. @exr:taub-cesaro alıştırmasını $C = \frac{2V}{\pi}$ ile gerçek kısımlara ve sanal kısımlara uygularız.
2. Şimdi @thm:fejr-fejer içindeki madde 1 gereğince $\sigma_N \to f$ düzgündür. $\varepsilon_n$, bütün $\theta$'lar ve bütün $N \ge n$'ler üzerinden $|\sigma_N(\theta) - f(\theta)|$'nın supremumu olsun. @exr:taub-cesaro çözümünde $n < k \le m$ üzerinden ortalamanın $s$'den farkı en çok $\varepsilon_n + 2 \varepsilon_n \frac{n + 1}{m - n}$'dir ve $C$ sabiti $\theta$'ya bağlı değildir. Aynısı $\varepsilon_l$ ile $l < k \le n$ üzerinden ortalama için de geçerlidir. Demek ki $C > 0$ ise her $\lambda > 1$ için öyle bir $n_0$ vardır ki bütün $n \ge n_0$'lar ve bütün $\theta$'lar için $S_n(\theta) - f(\theta)$'nın gerçek kısmı ve sanal kısmı mutlak değerce en çok $2C (\lambda - 1)$'dir. $C = 0$ için fonksiyon sabittir. Bu, düzgün yakınsaklıktır.
:::

::: solution exr:taub-closure-l2
1. $T$, doğrusal birleşimler kümesinin kapanışı olsun. @thm:hilb-decomposition gereğince ancak ve ancak bütün ötelemelere dik olan tek $g \in L^2(\mathbb{R})$ 0 ise $T = L^2(\mathbb{R})$'dir. $k(\cdot - y)$'nin dönüşümü $e^{-2\pi i y \xi} \hat k(\xi)$'dir. @thm:plch-plancherel gereğince $g$'nin $k(\cdot - y)$ ile iç çarpımı şudur:
$$ \int_{\mathbb{R}} \hat g(\xi) \, \overline{\hat k(\xi)} \, e^{2\pi i y \xi} \, d\xi . $$
$H = \hat g \, \overline{\hat k}$ fonksiyonu $L^1(\mathbb{R})$'dedir ve integral $\hat H(-y)$'dir. Demek ki $g$ ancak ve ancak $\hat H = 0$ ise, yani hemen her yerde $H = 0$ ise (@cor:ftr-injective) bütün ötelemelere diktir. Hemen her yerde $\hat k \ne 0$ ise hemen her yerde $\hat g = 0$ ve $g = 0$'dır. Pozitif ölçülü bir kümede $\hat k = 0$ ise onun sonlu pozitif ölçülü bir $B$ alt kümesini alın ve $g$, $\hat g = \mathbf{1}_B$ olan fonksiyon olsun. Bu fonksiyon bütün ötelemelere diktir ve 0 değildir.
2. @ex:taub-zero gereğince dönüşüm yalnızca $\xi \ne 0$ tam sayılarında 0'dır ve bunlar 0 ölçülü bir kümedir. Demek ki birleşimler $L^2(\mathbb{R})$'de yoğundur. @thm:taub-closure gereğince $L^1(\mathbb{R})$'de yoğun değildir.
:::

::: solution exr:taub-pi-psi
Bir $p \le x$ asalı $\psi(x)$'e her $p^j \le x$ kuvveti için, $\vartheta(x)$'e ise yalnızca $j = 1$ için $\ln p$ katar. $j \ge 2$ olan bir kuvvet yalnızca $p \le \sqrt x$ için vardır. Böyle bir asalın farka katkısı $\lfloor \frac{\ln x}{\ln p} \rfloor \ln p \le \ln x$'ten küçüktür ve böyle en çok $\sqrt x$ asal vardır. Bu, $0 \le \psi(x) - \vartheta(x) \le \sqrt x \ln x$ verir. $x$'e bölününce fark 0'a yakınsar. Demek ki ilk iki ifade denktir.

$\vartheta$ ve $\pi$ için, $0 < \alpha < 1$ ve $x > 1$ iken şu geçerlidir:
$$ \alpha \Big( \frac{\pi(x) \ln x}{x} - \frac{\ln x}{x^{1 - \alpha}} \Big) \le \frac{\vartheta(x)}{x} \le \frac{\pi(x) \ln x}{x} . $$
Sağ taraf geçerlidir, çünkü her $\ln p$ en çok $\ln x$'tir. Sol taraf için yalnızca $p > x^\alpha$ olan asalları tutarız. Bunlardan en az $\pi(x) - x^\alpha$ tane vardır ve her biri için $\ln p > \alpha \ln x$'tir. $\pi(x) \ln x/x \to 1$ ise $\vartheta(x)/x$'in üst limiti en çok 1, alt limiti her $\alpha < 1$ için en az $\alpha$'dır. $\vartheta(x)/x \to 1$ ise $\pi(x) \ln x/x$'in alt limiti en az 1, üst limiti her $\alpha < 1$ için en çok $\frac1\alpha$'dır.
:::

::: solution exr:taub-nth-prime
1. $x = p_n$ için teorem $\frac{n \ln p_n}{p_n} \to 1$ der. Logaritma alırız: $\ln n + \ln \ln p_n - \ln p_n \to 0$. $\ln p_n \to \infty$'a böler ve $\frac{\ln \ln p_n}{\ln p_n} \to 0$'ı kullanırız. Bu, $\frac{\ln n}{\ln p_n} \to 1$ verir. Demek ki
$$ \frac{p_n}{n \ln n} = \frac{p_n}{n \ln p_n} \cdot \frac{\ln p_n}{\ln n} \to 1 . $$
2. $x \ge 2$ için $n = \pi(x)$ olsun, yani $p_n \le x < p_{n+1}$. Varsayım gereğince $\frac{p_n}{n \ln n} \to 1$ olur; $\frac{(n + 1) \ln (n + 1)}{n \ln n} \to 1$ olduğundan $\frac{p_{n+1}}{n \ln n} \to 1$ de olur. Demek ki $x \to \infty$ iken $\frac{x}{n \ln n} \to 1$'dir. Logaritma almak $\ln x - \ln n - \ln \ln n \to 0$ ve $\frac{\ln x}{\ln n} \to 1$ verir. Bu yüzden $\frac{\pi(x) \ln x}{x} = \frac{n \ln n}{x} \cdot \frac{\ln x}{\ln n} \to 1$ olur.
3. Oranlar $1.175$, $1.146$ ve $1.137$'dir. 1'e yakın değildirler ve yavaş azalırlar. $\frac{\ln p_n}{\ln n}$ çarpanı daha küçük terimler farkıyla $1 + \frac{\ln \ln n}{\ln n}$'dir ve bu, 1'e ancak yavaşça yakınsar. $n (\ln n + \ln \ln n - 1)$ yaklaşımı daha iyidir: $n = 10\,000$ için asalın ona oranı $1.004$'tür.
:::

::: solution exr:taub-phi
1. $\operatorname{Re} s > 1$ için $\zeta(s + 1) = \sum m^{-1-s}$ ve $\sum \varphi(n) n^{-1-s}$ serileri mutlak yakınsar, çünkü $\varphi(n) \le n$'dir. Çarpımları şudur:
$$ \sum_{N=1}^{\infty} N^{-1-s} \sum_{n \mid N} \varphi(n) = \sum_{N=1}^{\infty} N \cdot N^{-1-s} = \zeta(s) . $$
@thm:gz-euler-product gereğince $\zeta(s + 1) \ne 0$'dır ve bölebiliriz.
2. $\operatorname{Re} s \ge 1$ için $\frac{1}{\zeta(s + 1)}$ fonksiyonu holomorftur, çünkü $\operatorname{Re}(s + 1) \ge 2$'dir. @thm:gz-zeta-continuation gereğince $c = \frac{1}{\zeta(2)} = \frac{6}{\pi^2}$ ile $\frac{\zeta(s)}{\zeta(s + 1)} - \frac{c}{s - 1}$, $\operatorname{Re} s \ge 1$ olan her noktanın yakınında holomorf bir fonksiyona genişler. $\frac{\varphi(n)}{n}$ sayıları $\ge 0$'dır, dolayısıyla @cor:taub-ikehara-dirichlet iddiayı verir. $x = 10^4$ için ortalama $0.607938$'dir ve $\frac{6}{\pi^2} = 0.607927$'dir.
3. $\frac{r(t)}{t} \to 0$ ile $B(t) = \sum_{n \le t} \frac{\varphi(n)}{n} = c t + r(t)$ olsun. $n = x - \int_n^x dt$ olduğundan
$$ \sum_{n \le x} \varphi(n) = \sum_{n \le x} n \, \frac{\varphi(n)}{n} = x B(x) - \int_0^x B(t) \, dt = c x^2 - \frac{c x^2}{2} + x r(x) - \int_0^x r(t) \, dt . $$
Son iki terimin $x^2$'ye oranı 0'a yakınsar. Demek ki limit $\frac c2 = \frac{3}{\pi^2}$'dir.
:::

::: solution exr:taub-zero-constant
1. $t \ge 0$ için $h(t) = e^{-t} S(t)$, $t < 0$ için $h(t) = 0$ olsun ve $\kappa = \frac{\lambda}{2\pi}$ olsun. @thm:taub-wiener-ikehara ispatının $c = 0$ ve $F_\kappa$ çekirdeğiyle 1. adımında $f(1 + \sigma + 2\pi i \xi)$'nin yalnızca $|\xi| \le \kappa$, yani $|\tau| \le \lambda$ olan değerleri bulunur. Demek ki $x \to \infty$ iken $(F_\kappa * h)(x) = J_\kappa(x) \to 0$ olur. $S$ azalmayan olduğundan $x \le t \le x + 1$ için $h(t) \ge e^{-1} h(x)$'tir. Oradaki 2. adımda olduğu gibi
$$ h(x) \le \frac{e}{b} \, (F_\kappa * h) \big( x + \tfrac12 \big) , \qquad b = \int_{-1/2}^{1/2} F_\kappa(y) \, dy > 0 , $$
ve sağ taraf 0'a yakınsar.
2. $F(s) = \sum a_n n^{-s}$ serisi $\operatorname{Re} s \ge 1$ için düzgün yakınsar, çünkü $|a_n n^{-s}| \le \frac{a_n}{n}$'dir. Demek ki $F$ orada süreklidir. $S(t) = \sum_{n \le e^t} a_n$ için $f(s) = \frac{F(s)}{s}$'dir ve bu, $1 \le \operatorname{Re} s \le 2$, $|\operatorname{Im} s| \le 1$ için düzgün süreklidir. Madde 1, $e^{-t} S(t) \to 0$ verir. Doğrudan ispat: $x \ge Y \ge 1$ için
$$ \frac1x \sum_{n \le x} a_n \le \frac1x \sum_{n \le Y} a_n + \sum_{n > Y} \frac{a_n}{n} . $$
Son toplam büyük $Y$ için küçüktür ve o zaman birinci terim büyük $x$ için küçüktür.
:::

::: solution exr:taub-stieltjes
1. $q(t) = t^m$ için $x^\alpha \int_0^\infty e^{-xt} q(e^{-xt}) \, dU(t) = x^\alpha \omega((m + 1) x) \to A (m + 1)^{-\alpha}$ olur. @exr:taub-power-weight alıştırmasındaki $w$ ağırlığıyla, $\tau$, $(0, 1)$'deki değişken olmak üzere, limit her $q$ polinomu için $A \int_0^1 q w \, d\tau$'dur. $p \le g \le P$ o çözümün polinomları olsun ve $x = \frac1T$ olsun. $0 \le t \le T$ için $e^{-xt} \ge \frac1e$'dir ve
$$ e^{-xt} p(e^{-xt}) \le 1 \le e^{-xt} P(e^{-xt}) . $$
$t > T$ için $p(e^{-xt}) \le 0 \le P(e^{-xt})$'dir ve süreklilik gereğince bu, $t = T$'de de geçerlidir. $U$ azalmayan olduğundan bu eşitsizliklerin $[0, T]$ ve $[T, R]$ üzerinde integralini alır, $R \to \infty$ yapar ve şunu elde ederiz:
$$ \int_0^\infty e^{-xt} p(e^{-xt}) \, dU(t) \le U(T) - U(0) = U(T) \le \int_0^\infty e^{-xt} P(e^{-xt}) \, dU(t) . $$
$x^\alpha = T^{-\alpha}$ ile çarparız. Dıştaki taraflar $A \int p w$'ye ve $A \int P w$'ye yakınsar ve ikisinin de $A \int g w = \frac{A}{\Gamma(1 + \alpha)}$'dan farkı $O(\eta)$'dır.
2. $\lambda > 1$ olsun. $u$ azalmayan olduğundan $(\lambda - 1) T u(T) \le U(\lambda T) - U(T)$ ve $(1 - \frac1\lambda) T u(T) \ge U(T) - U(\frac T\lambda)$'dır. $T^\alpha$'ya böler ve madde 1'i kullanırız. $T^{1 - \alpha} u(T)$'nin üst limiti en çok $B \, \frac{\lambda^\alpha - 1}{\lambda - 1}$, alt limiti en az $B \, \frac{1 - \lambda^{-\alpha}}{1 - \lambda^{-1}}$'dir. $\lambda \to 1$ için iki sayı da $\alpha B = \frac{A}{\Gamma(\alpha)}$'ya yakınsar.
3. Madde 2'nin başındaki iki eşitsizlik bunu gerektirir. $j = 0, 1, 2, \dots$ ile $2j \le t < 2j + 1$ için $u(t) = 2$, aksi hâlde $u(t) = 0$ olsun. O zaman $|U(T) - T| \le 1$'dir ve $x \omega(x) = x^2 \int_0^\infty U(t) e^{-xt} \, dt \to 1$ olur, dolayısıyla $\alpha = 1$ ve $A = 1$'dir. Ama $u(T)$'nin limiti yoktur.
:::

::: solution exr:taub-lambert
1. $\ell$ fonksiyonu pozitif, sürekli ve azalandır ve $w \to \infty$ iken $\ell(w) \to 0$ olur. Gerçekten de $\frac{1}{\ell(w)} = \frac{e^w - 1}{w} = \sum_{j \ge 0} \frac{w^j}{(j + 1)!}$ artandır. $a_n \ge -\frac Cn$ ve $\sum \frac1n \ell(nw) < \infty$ olduğundan $L(w)$'nin negatif terimlerinin toplamı sonludur. Seri yakınsar, dolayısıyla pozitif terimlerin toplamı da sonludur. $\ell(\frac nt) = -\int_n^\infty \ell'(\frac yt) \, \frac{dy}{t}$ ve @thm:fub-fubini ile
$$ L \Big( \frac1t \Big) = \sum_{n=1}^{\infty} a_n \, \ell \Big( \frac nt \Big) = - \int_0^\infty s(y) \, \ell' \Big( \frac yt \Big) \, \frac{dy}{t} . $$
$t = e^x$ ve $y = e^u$ ile bu, $\int k(x - u) h(u) \, du$'dur. Ayrıca $k \ge 0$ ve $\int k \, dv = -\int_0^\infty \ell'(y) \, dy = \ell(0) = 1$'dir.
2. $y = e^{-v}$ ile, $z = 2\pi i \xi$ için $\hat k(\xi) = -\int_0^\infty \ell'(y) \, y^{z} \, dy$'dir. Önce $0 < \operatorname{Re} z < 1$ olsun. Kısmi integrasyonla ve $\frac{1}{e^y - 1} = \sum_{m \ge 1} e^{-my}$ ile @thm:fub-fubini kullanarak
$$ -\int_0^\infty \ell'(y) \, y^z \, dy = z \int_0^\infty \frac{y^{z}}{e^y - 1} \, dy = z \sum_{m=1}^{\infty} \frac{\Gamma(1 + z)}{m^{1 + z}} = z \, \Gamma(1 + z) \, \zeta(1 + z) . $$
Şimdi $z = \sigma + 2\pi i \xi$ ve $\sigma \to 0+$ olsun. Solda $|\ell'(y) y^z| \le |\ell'(y)| (1 + y)$'dir ve bu integrallenebilirdir, dolayısıyla baskın yakınsaklık uygulanır. Sağda @thm:gz-zeta-continuation teoremini, $\xi = 0$ için $z \zeta(1 + z) \to 1$ biçiminde kullanırız. Bu, iki formülü de ispatlar. $\xi \ne 0$ için $z$, $\Gamma(1 + z)$ ve $\zeta(1 + z)$ çarpanları @cor:gz-gamma-no-zeros ve @thm:gz-no-zeros-line gereğince 0 değildir.
3. $E = e^{nw}$ için $\frac{1}{E - 1} - \frac{2}{E^2 - 1} = \frac{1}{E + 1}$'dir. $nw \, a_n$ ile çarpar ve $n$ üzerinden toplarız. $w \to 0+$ iken $L(w) \to s$ olur. Demek ki $0 < w \le w_0$ için $|L(w) - L(2w)| \le 1$ ve $|L(w)| \le |s| + 1$ olan bir $w_0 \in (0, 1]$ vardır. Ayrıca $w \sum_{n \ge 1} \frac{C}{e^{nw} + 1} \le \frac{Cw}{e^w - 1} \le C$'dir. Demek ki $d_n = n a_n + C \ge 0$ için
$$ w \sum_{n=1}^{\infty} \frac{d_n}{e^{nw} + 1} \le 1 + C \qquad (0 < w \le w_0) . $$
$w = \frac1t$ olsun. $n \le t$ için payda en çok $e + 1$'dir. Demek ki $t \ge \frac{1}{w_0}$ için $\sum_{n \le t} d_n \le (e + 1)(1 + C) \, t$'dir. $1 \le t \le \frac{1}{w_0}$ için toplam sınırlıdır.
4. $w > 0$ için $0 \le 1 - \ell(w) \le \frac w2$'dir, çünkü $\ell(w) + \frac w2 = \frac w2 \cdot \frac{e^{w/2} + e^{-w/2}}{e^{w/2} - e^{-w/2}} \ge 1$'dir. Ayrıca $n |a_n| \le d_n + C$'dir. $t \ge \frac{1}{w_0}$ için
$$ \Big| s(t) - L \Big( \frac1t \Big) \Big| \le \sum_{n \le t} \frac{d_n + C}{n} \cdot \frac{n}{2t} + \sum_{n > t} \frac{d_n + C}{n} \cdot \frac{n/t}{e^{n/t} - 1} . $$
Birinci toplam madde 3 gereğince $\frac{1}{2t} \sum_{n \le t} (d_n + C) = O(1)$'dir. İkinci toplamda $\frac nt > 1$'dir, dolayısıyla $\frac{1}{e^{n/t} - 1} \le \frac{e + 1}{e - 1} \cdot \frac{1}{e^{n/t} + 1}$'dir ve madde 3 gereğince toplam en çok $\frac{e + 1}{e - 1} (1 + 2C)$'dir. Demek ki $s(t)$, $t \ge \frac{1}{w_0}$ için sınırlıdır, çünkü $|L(\frac1t)| \le |s| + 1$'dir. Daha küçük $t$'ler için $s(t)$ fonksiyonunun yalnızca sonlu sayıda değeri vardır.

Demek ki $h$ sınırlıdır, @eq:taub-slowly-sums gereğince yavaş azalandır, $(k * h)(x) \to s = s \, \hat k(0)$ olur ve $\hat k$'nin sıfırı yoktur. @thm:taub-pitt, $h(u) \to s$ verir.
:::

::: solution exr:taub-mobius-sum
1. $\sum_{n, m \ge 1} \mu(n) x^{nm}$ çift serisi mutlak yakınsar, çünkü $\sum_n \frac{x^n}{1 - x^n} \le \frac{x}{(1 - x)^2}$'dir. $x^N$'nin katsayısı $\sum_{n \mid N} \mu(n)$'dir ve bu, @prop:taub-mobius ispatının 2. adımında gördüğümüz gibi $N = 1$ için 1, $N > 1$ için 0'dır.
2. $a_n = \frac{\mu(n)}{n}$ olsun. $x = e^{-w}$ ile
$$ L(w) = \sum_{n=1}^{\infty} \frac{\mu(n)}{n} \cdot \frac{nw}{e^{nw} - 1} = w \sum_{n=1}^{\infty} \mu(n) \, \frac{x^n}{1 - x^n} = w e^{-w} \to 0 \qquad (w \to 0+) . $$
Ayrıca $n a_n = \mu(n) \ge -1$'dir. Demek ki $C = 1$ ile @exr:taub-lambert, $\sum a_n$'nin 0'a yakınsadığını söyler.
3. $m(t) = \sum_{n \le t} \frac{\mu(n)}{n} \to 0$ olsun. @exr:taub-phi alıştırmasındaki gibi $M(x) = \sum_{n \le x} n \, \frac{\mu(n)}{n} = x \, m(x) - \int_0^x m(t) \, dt$'dir. İki terimin de $x$'e oranı 0'a yakınsar. İspat, $\zeta$'nın $\operatorname{Re} s = 1$ doğrusu üzerinde sıfırı olmadığını @exr:taub-lambert alıştırmasının 2. maddesinde kullanır. Asal sayı teoremini kullanmaz. Toplamlar daha başta da küçüktür: $m(10^3) = 0.0044$ ve $m(10^6) = 0.0002$.
:::

::: solution exr:taub-other-shifts
1. $v \ge \max(1, \theta)$ için $k(v) = 1 - e^{-v} (e^v - \lfloor e^v \rfloor)$ içindeki sabitler birbirini götürür ve $|K_\theta(v)| \le (2 + e + e^\theta) e^{-v}$'dir. Daha küçük $v$ için sınırlıdır ve $v < 0$ için 0'dır. Demek ki $K_\theta \in L^1(\mathbb{R})$'dir. @lem:taub-ingham gereğince $h * K_\theta$, $2 (u - 2) - (u - 3) - (u - \theta - 2) = 1 + \theta$'ya yakınsar. @lem:taub-kernel-transform lemmasındaki gibi
$$ \hat K_\theta(\xi) = \big( 2 - e^{-z} - e^{-\theta z} \big) \, \frac{\zeta(1 + z)}{1 + z} \quad (z = 2\pi i \xi \ne 0) , \qquad \hat K_\theta(0) = 1 + \theta . $$
Birinci çarpanın $\xi \ne 0$ olan bir sıfırı, $\xi$ ve $\theta \xi$'nin tam sayı olmasını gerektirir ve o zaman $\theta$ rasyoneldir.
2. $\xi = q$'da hem $e^{-2\pi i q}$ hem $e^{-2\pi i \theta q} = e^{-2\pi i p}$, 1'dir, dolayısıyla $\hat K_\theta(q) = 0$'dır. $h_1(x) = \cos 2\pi q x$ fonksiyonu sınırlı ve düzgün süreklidir ve $(K_\theta * h_1)(x) = \operatorname{Re} \big( \hat K_\theta(q) e^{2\pi i q x} \big) = 0$'dır. Limiti yoktur.
3. $a > 0$ için $k_a(v) = k(v) - k(v - a)$ olsun. Madde 1'deki gibi $k_a \in L^1(\mathbb{R})$'dir, $(h * k_a)(u) \to (u - 2) - (u - a - 2) = a$ olur ve
$$ \hat k_a(\xi) = \big( 1 - e^{-az} \big) \, \frac{\zeta(1 + z)}{1 + z} \quad (\xi \ne 0) , \qquad \hat k_a(0) = a . $$
$\hat k_a$'nın sıfırları, $m \ne 0$ tam sayılarıyla $\frac ma$ noktalarıdır. $a = 1$ ve $a = \sqrt2$ için ortak sıfır yoktur, çünkü $\frac{m}{\sqrt2}$ tam sayı değildir. Demek ki @thm:taub-pitt teoreminin 2. koşulu $c = 1$ ile $\mathcal{K} = \{k_1, k_{\sqrt2}\}$ için sağlanır ve $h(u) \to 1$ olur.
:::

::: solution exr:taub-littlewood-best
1. $\varphi > 0$ ve $\varphi(n) \to \infty$ olduğundan $m \ge n$ üzerinden infimuma erişilir ve infimum pozitiftir. $n$'ye göre azalmayandır ve sonsuza ıraksar. Aynısı $1 + \ln n$ için doğrudur, dolayısıyla $\Phi$ için de geçerlidir. $\omega$ fonksiyonu bu değerleri doğru parçalarıyla birleştirir. $\ln n$ noktaları 0'da başlar ve sonsuza ıraksar, dolayısıyla $\omega$, $[0, \infty)$ üzerinde tanımlıdır ve öne sürülen özellikleri taşır.
2. $n = 1$ için $s_1 = \cos G(0) = 1$ ve $a_1 = 0$'dır. $n \ge 2$ için $I_n = [\ln (n - 1), \ln n]$ olsun. $|\cos \alpha - \cos \beta| \le |\alpha - \beta|$ ve $\omega$ azalmayan olduğundan
$$ |a_n| \le \int_{I_n} \omega(v) \, dv \le \omega(\ln n) \ln \frac{n}{n - 1} \le \frac{\omega(\ln n)}{n - 1} \le \frac{2 \, \omega(\ln n)}{n} . $$
Ayrıca $2 \omega(\ln n) = 2\Phi(n) \le \varphi(n)$'dir. $G(\ln n)$ sayıları artarak sonsuza gider. Adımları en çok $\frac{2\omega(\ln n)}{n} \le \frac{1 + \ln n}{n}$'dir ve bu 0'a yakınsar. Demek ki $G(\ln n)$, $2\pi j$ sayılarına ve $2\pi j + \pi$ sayılarına tekrar tekrar, istediğimiz kadar yaklaşır. Bu yüzden $s_n$ tekrar tekrar $1$'e ve $-1$'e yaklaşır ve yakınsamaz.
3. $G$ fonksiyonunun türevi $\omega > 0$'dır. Demek ki $\int_x^y \cos G(u) \, du = \int_x^y \frac{1}{\omega(u)} \, \omega(u) \cos G(u) \, du$'dur. Birinci çarpan monotondur, ikincisi $\sin G$'nin türevidir. @prop:bv-second-mean-value gereğince bir $\xi \in [x, y]$ için integral şudur:
$$ \frac{\sin G(\xi) - \sin G(x)}{\omega(x)} + \frac{\sin G(y) - \sin G(\xi)}{\omega(y)} . $$
$A = \sin G(x)$, $B = \sin G(\xi)$, $D = \sin G(y)$ ve $0 < \frac{1}{\omega(y)} \le \frac{1}{\omega(x)}$ ile bu, $\frac{B - A}{\omega(x)} + \frac{D - B}{\omega(y)} = \big( \frac{1}{\omega(x)} - \frac{1}{\omega(y)} \big) B - \frac{A}{\omega(x)} + \frac{D}{\omega(y)}$'dir. Mutlak değeri en çok $\frac{1}{\omega(x)} - \frac{1}{\omega(y)} + \frac{1}{\omega(x)} + \frac{1}{\omega(y)} = \frac{2}{\omega(x)}$'tir.
4. $T > 0$ ve $I(u) = \int_u^T \cos G(v) \, dv$ olsun, dolayısıyla $|I(u)| \le \frac{2}{\omega(u)}$'dur. Kısmi integrasyonla
$$ \int_0^T e^u \cos G(u) \, du = I(0) + \int_0^T e^u I(u) \, du , $$
ve mutlak değer en çok $\frac{2}{\omega(0)} + \int_0^T \frac{2 e^u}{\omega(u)} \, du$'dur. $\frac{1}{\omega(u)} \to 0$ olduğundan bunun $e^T$'ye oranı $T \to \infty$ iken 0'a yakınsar. $t = e^T$ ve $y = e^u$ ile $\frac1t \int_1^t \cos G(\ln y) \, dy \to 0$ elde ederiz.

$n \le y < n + 1$ için $\cos G(\ln y)$ ile $s_n$ sayılarının farkı en çok $G(\ln (n + 1)) - G(\ln n)$'dir ve bu, madde 2 gereğince 0'a yakınsar. Demek ki $\frac1n \sum_{j=1}^{n-1} s_j \to 0$ da olur ve $\sigma_n$ aritmetik ortalamaları 0'a yakınsar. @prop:fejr-cesaro-abel gereğince 0'a (C, 1) toplanabilir bir seri 0'a Abel toplanabilirdir.
:::

::: solution exr:taub-least-value
1. Izgarada en küçük değer $\xi = 12$'de $0.0017$'dir. Minimum dar olduğundan bu, en küçük değerin 34 katından fazladır. Daha ince ızgaralardaki en derin üç minimum, $\xi = 12.0122$'de $4.996 \cdot 10^{-5}$, $\xi = 16.9827$'de $8.988 \cdot 10^{-5}$ ve $\xi = 4.9705$'te $7.169 \cdot 10^{-4}$'tür.
2. $|e^{i\alpha} - e^{i\beta}| \le |\alpha - \beta|$ olduğundan fark en çok $2\pi \, |\xi - \xi'| \int_0^\infty v \, |K(v)| \, dv$'dir. İntegral en çok
$$ \int_0^{\sqrt2} 2v \, dv + \big( e + e^{\sqrt2} \big) \int_{\sqrt2}^\infty v e^{-v} \, dv = 2 + \big( e + e^{\sqrt2} \big) (1 + \sqrt2) \, e^{-\sqrt2} < 6.02 , $$
ve $2\pi \cdot 6.02 < 38$'dir.
3. Madde 2 gereğince, $d = \frac{|\hat K(\xi)| - m}{38}$ ile $[\xi, \xi + d]$ üzerinde $|\hat K| \ge m$'dir. Demek ki program tekrar tekrar $x$'ten $x + d$'ye gider. Adımlar $|\hat K|$'nin büyük olduğu yerde uzun, 0'a yakın bir minimumun yakınında kısadır.

```go file=examples/N23/tauber/kernel.go region=above
for x := a; x < b; steps++ {
    next := x + (f(x)-m)/L
    if next <= x {
        return steps, false
    }
    x = next
}
return steps, true
```

$m = 4.99 \cdot 10^{-5}$ ile 0'dan 20'ye yürüyüş $76\,486$ adım gerektirir. $m = 5.01 \cdot 10^{-5}$ ile $12.012$ yakınında durur. $[-20, 0]$ aralığı yeni bir hesap gerektirmez, çünkü $K$ gerçektir ve dolayısıyla $|\hat K(-\xi)| = |\hat K(\xi)|$'dir. $\zeta$'lı formülün ve toplamaların $10^{-13}$'e yakın yuvarlama hataları vardır, dolayısıyla bu dikkatli bir hesaptır, bir ispat değildir.

4. $\xi = 28.99495$'te $6.529 \cdot 10^{-6}$'dır. Orada $\sqrt2 \, \xi = 41.0050$'dir, dolayısıyla $\xi$ ve $\sqrt2 \, \xi$'nin ikisi de tam sayılara yakındır.
:::

::: solution exr:taub-lean
Birinci teorem tek bir $N$ için kestirimdir. $n < N$ üzerinden toplam Bernoulli eşitsizliğini kullanır, geri kalanı ise bir geometrik seriyle karşılaştırılır. İkinci teorem $x = 1 - \frac1N$'yi ve her biri $\frac\varepsilon3$'ten küçük olan üç sayıyı alır.

```lean
import Mathlib.Analysis.Asymptotics.SpecificAsymptotics
import Mathlib.Analysis.SpecificLimits.Normed

open Filter Finset Topology

theorem tauber_bound (a : ℕ → ℝ) (N : ℕ) (hN : 1 ≤ N) (S : ℝ)
    (hS : ∀ n, N ≤ n → (n : ℝ) * |a n| ≤ S)
    (hs : Summable fun n => a n * (1 - (N : ℝ)⁻¹) ^ n) :
    |∑ n ∈ range N, a n - ∑' n, a n * (1 - (N : ℝ)⁻¹) ^ n|
      ≤ (N : ℝ)⁻¹ * ∑ n ∈ range N, (n : ℝ) * |a n| + S := by
  have hN' : (1 : ℝ) ≤ N := by exact_mod_cast hN
  have hpos : (0 : ℝ) < N := by linarith
  have hi : (0 : ℝ) < (N : ℝ)⁻¹ := inv_pos.mpr hpos
  have hi1 : (N : ℝ)⁻¹ ≤ 1 := inv_le_one_of_one_le₀ hN'
  have hx0 : 0 ≤ 1 - (N : ℝ)⁻¹ := by linarith
  have hx1 : 1 - (N : ℝ)⁻¹ < 1 := by linarith
  have head : |∑ n ∈ range N, a n * (1 - (1 - (N : ℝ)⁻¹) ^ n)|
      ≤ (N : ℝ)⁻¹ * ∑ n ∈ range N, (n : ℝ) * |a n| := by
    rw [mul_sum]
    refine (abs_sum_le_sum_abs _ _).trans (sum_le_sum fun n _ => ?_)
    have hb := one_add_mul_le_pow (a := -(N : ℝ)⁻¹) (by linarith) n
    have hp : (1 - (N : ℝ)⁻¹) ^ n ≤ 1 := pow_le_one₀ hx0 hx1.le
    have hb' : 1 - (1 - (N : ℝ)⁻¹) ^ n ≤ n * (N : ℝ)⁻¹ := by
      rw [← sub_eq_add_neg] at hb
      linarith
    rw [abs_mul, abs_of_nonneg (by linarith : 0 ≤ 1 - (1 - (N : ℝ)⁻¹) ^ n)]
    calc |a n| * (1 - (1 - (N : ℝ)⁻¹) ^ n)
        ≤ |a n| * (n * (N : ℝ)⁻¹) :=
          mul_le_mul_of_nonneg_left hb' (abs_nonneg _)
      _ = (N : ℝ)⁻¹ * (n * |a n|) := by ring
  have tail : |∑' n, a (n + N) * (1 - (N : ℝ)⁻¹) ^ (n + N)| ≤ S := by
    have hg := (hasSum_geometric_of_lt_one hx0 hx1).mul_left (S * (N : ℝ)⁻¹)
    have he : S * (N : ℝ)⁻¹ * (1 - (1 - (N : ℝ)⁻¹))⁻¹ = S := by
      field_simp
      ring
    rw [he] at hg
    rw [← Real.norm_eq_abs]
    refine tsum_of_norm_bounded hg fun n => ?_
    have h1 : (N : ℝ) * |a (n + N)| ≤ S := by
      refine le_trans ?_ (hS (n + N) (Nat.le_add_left N n))
      have : (N : ℝ) ≤ ((n + N : ℕ) : ℝ) := by exact_mod_cast Nat.le_add_left N n
      exact mul_le_mul_of_nonneg_right this (abs_nonneg _)
    have h2 : |a (n + N)| ≤ S * (N : ℝ)⁻¹ := by
      rw [← div_eq_mul_inv, le_div_iff₀ hpos]
      linarith
    have h3 : (1 - (N : ℝ)⁻¹) ^ (n + N) ≤ (1 - (N : ℝ)⁻¹) ^ n :=
      pow_le_pow_of_le_one hx0 hx1.le (Nat.le_add_right n N)
    rw [Real.norm_eq_abs, abs_mul, abs_of_nonneg (pow_nonneg hx0 _)]
    exact mul_le_mul h2 h3 (pow_nonneg hx0 _) ((abs_nonneg _).trans h2)
  have split := hs.sum_add_tsum_nat_add N
  have heq : ∑ n ∈ range N, a n - ∑' n, a n * (1 - (N : ℝ)⁻¹) ^ n
      = ∑ n ∈ range N, a n * (1 - (1 - (N : ℝ)⁻¹) ^ n)
        - ∑' n, a (n + N) * (1 - (N : ℝ)⁻¹) ^ (n + N) := by
    rw [← split]
    simp only [mul_sub, mul_one, sum_sub_distrib]
    ring
  rw [heq]
  exact (abs_sub _ _).trans (add_le_add head tail)

theorem tauber_first (a : ℕ → ℝ) (s : ℝ)
    (hs : ∀ x : ℝ, 0 ≤ x → x < 1 → Summable fun n => a n * x ^ n)
    (hf : Tendsto (fun x : ℝ => ∑' n, a n * x ^ n) (𝓝[<] 1) (𝓝 s))
    (ha : Tendsto (fun n : ℕ => (n : ℝ) * a n) atTop (𝓝 0)) :
    Tendsto (fun N => ∑ n ∈ range N, a n) atTop (𝓝 s) := by
  have hb : Tendsto (fun n : ℕ => (n : ℝ) * |a n|) atTop (𝓝 0) := by
    have h := ha.abs
    simpa [abs_mul] using h
  have hx : Tendsto (fun N : ℕ => 1 - (N : ℝ)⁻¹) atTop (𝓝[<] 1) := by
    refine tendsto_nhdsWithin_iff.mpr ⟨?_, ?_⟩
    · simpa using (tendsto_inv_atTop_nhds_zero_nat (𝕜 := ℝ)).const_sub 1
    · filter_upwards [eventually_ge_atTop 1] with N hN
      have : (0 : ℝ) < (N : ℝ)⁻¹ := by positivity
      simpa using this
  have hF := hf.comp hx
  have hc := hb.cesaro
  rw [Metric.tendsto_atTop] at hF hb hc ⊢
  intro ε hε
  obtain ⟨N₁, h₁⟩ := hF (ε / 3) (by linarith)
  obtain ⟨N₂, h₂⟩ := hb (ε / 3) (by linarith)
  obtain ⟨N₃, h₃⟩ := hc (ε / 3) (by linarith)
  refine ⟨max 1 (max N₁ (max N₂ N₃)), fun N hN => ?_⟩
  simp only [max_le_iff] at hN
  obtain ⟨hN0, hN1, hN2, hN3⟩ := hN
  have hN' : (1 : ℝ) ≤ N := by exact_mod_cast hN0
  have hi : (0 : ℝ) < (N : ℝ)⁻¹ := inv_pos.mpr (by linarith)
  have hi1 : (N : ℝ)⁻¹ ≤ 1 := inv_le_one_of_one_le₀ hN'
  have key := tauber_bound a N hN0 (ε / 3)
    (fun n hn => by
      have h := h₂ n (hN2.trans hn)
      rw [Real.dist_eq, sub_zero] at h
      exact (le_abs_self _).trans h.le)
    (hs _ (by linarith) (by linarith))
  have e1 := h₁ N hN1
  have e3 := h₃ N hN3
  rw [Real.dist_eq] at e1 e3 ⊢
  rw [sub_zero] at e3
  have e3' := (le_abs_self _).trans_lt e3
  simp only [Function.comp] at e1
  rw [abs_lt] at e1 ⊢
  rw [abs_le] at key
  constructor <;> linarith [key.1, key.2, e1.1, e1.2]
```
:::
