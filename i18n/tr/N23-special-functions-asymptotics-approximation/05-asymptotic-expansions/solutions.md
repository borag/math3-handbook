---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/solutions.md
source_hash: "473eb586"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:asxp-opening
1. $s_4(0.05) = 1 - 0.05 + 0.005 - 0.00075 = 0.95425$'tir. $S - s_4$ hatası pozitiftir ve en çok $4! \cdot 0.05^4 = 1.5 \cdot 10^{-4}$'tür.
2. $N$ ve $N - 1$ için sınırların oranı $0.2 N$'dir. $N = 5$ için 1'dir. Demek ki $N = 4$ ve $N = 5$'in ikisi de en küçük sınırı, $0.0384$'ü, verir.
3. Pozitiftir. @eq:asxp-euler-remainder gereğince işaret $(-1)^2$'dir.
:::

::: answer chk:asxp-definition
1. Birincisi bir ölçektir: sıfırı yoktur ve ardışık iki fonksiyonun oranı $\frac1x \to 0$'dır. İkincisinin istenildiği kadar büyük $x$'ler için sıfırları vardır, dolayısıyla ölçek değildir.
2. $\frac{1}{x - 2} = \frac1x \cdot \frac{1}{1 - 2/x} \sim \frac1x + \frac{2}{x^2} + \frac{4}{x^3} + \cdots$'tür. $e^{-\sqrt x}$ fonksiyonu bütün mertebelerin ötesindedir ve hiçbir şeyi değiştirmez.
3. @eq:asxp-coefficients gereğince $a_0$ gerçek sayıların bir limitidir; sonra sırayla $a_1, a_2, \dots$ de öyledir.
:::

::: answer chk:asxp-operations
1. $1 - 2x + (2 + 1 + 2) x^2 = 1 - 2x + 5x^2$.
2. $f(t) \sim t^{-2} - t^{-4} + t^{-6} - \cdots$'dür, dolayısıyla $\frac\pi2 - \arctan x \sim \frac1x - \frac{1}{3x^3} + \frac{1}{5x^5} - \cdots$ olur. Bu, $\arctan \frac1x$'tir ve seri $x > 1$ için yakınsar bile.
3. Önerme, bütün yönlerde düzgün olan bir açılım ister. $\operatorname{Re} z < 0$ için $e^{-z}$ fonksiyonu üstel olarak büyüktür.
:::

::: answer chk:asxp-borel-ritt
1. $F = 0$'dır. $G(z) = e^{-z^{-1/3}}$ fonksiyonunun açılımı aynıdır, çünkü $|\arg z| < \pi$ için $|G(z)| \le e^{-|z|^{-1/3}/2}$'dir.
2. Bütün $b_n = \frac12$'dir, dolayısıyla $F(z) = \frac{1 - e^{-z^{-1/3}/2}}{1 - z}$'dir. Çarpan $1 - e^{-z^{-1/3}/2}$'dir ve 1'den farkı bütün mertebelerin ötesinde olan bir fonksiyondur.
3. $\pi$'ye yakın $|\arg z|$ için $z^{-1/2}$'nin argümanı $\pm \frac\pi2$'ye yakındır. Demek ki $\operatorname{Re} z^{-1/2}$, bir sabit çarpı $|z|^{-1/2}$'den büyük ya da ona eşit kalmaz ve $e^{-b z^{-1/2}}$ düzgün olarak küçük değildir.
:::

::: answer chk:asxp-watson
1. $\cos t = \sum \frac{(-1)^n}{(2n)!} t^{2n}$'den $\lambda_n = 2n + 1$ ve $\frac{(-1)^n}{x^{2n+1}}$ terimleri çıkar. Bu, $\frac{x}{x^2 + 1} = \frac1x \cdot \frac{1}{1 + x^{-2}}$'nin geometrik serisidir. Burada seri $x > 1$ için yakınsar.
2. $e^{\sqrt t} = \sum \frac{t^{n/2}}{n!}$'dir, dolayısıyla $\lambda_n = \frac n2 + 1$ ve $a_n = \frac{1}{n!}$'dir. İlk terimler $\frac1x + \frac{\sqrt\pi}{2} x^{-3/2} + \frac{1}{2x^2}$'dir.
3. Ayrılmaz. İntegrallerin farkı $\int_5^\infty e^{-xt} \, dt = \frac{e^{-5x}}{x}$'ten küçüktür.
:::

::: answer chk:asxp-loop
1. Kutuplar $\pm i$'dir, dolayısıyla $\beta = \frac\pi2$'dir ve $f$, daha küçük her kapalı sektörde $|t| \ge 1$ için sınırlıdır. Açılım $|\operatorname{Arg} z| \le \pi - \delta$ için geçerlidir.
2. $f(t) = \sum (-1)^n t^{n-2}$'dir, dolayısıyla $\lambda_n = n - 1$ ve terimler $\frac{(-1)^n x^{1-n}}{\Gamma(2 - n)}$'dir. Yalnızca $n = 0$ ve $n = 1$ terimleri 0 değildir, dolayısıyla $J(x) \sim x - 1$'dir. 0'daki ve $-1$'deki rezidüler $J(x) = x - 1 + e^{-x}$ verir. Son terim bütün mertebelerin ötesindedir.
3. $t^{\lambda_0 - 1} = t^{-3/2}$ fonksiyonu 0'da integrallenebilir değildir, dolayısıyla integral ıraksar.
:::

::: answer chk:asxp-ode
1. $\rho = -1$ ve $a_k = -\frac{1}{2k} (-1 - k + 1)(-1 - k) \, a_{k-1} = -\frac{k + 1}{2} a_{k-1}$'dir. Demek ki $a_1 = -1$ ve $a_2 = \frac32$'dir.
2. Burada $\rho = 0$ ve $a_k = -\frac{1}{2k} (k(k - 1) - 2) \, a_{k-1}$'dir. Demek ki $a_1 = 1$ ve $a_2 = 0$'dır, sonraki bütün katsayılar da 0'dır. Toplam, $w_- = e^{-x} (1 + \frac1x)$ kesin çözümüdür.
3. $w_-$ fonksiyonu $w_+$'ya göre bütün mertebelerin ötesindedir. Demek ki $w_+ + \alpha w_-$'nin açılımı $w_+$'nınkiyle aynıdır.
:::

::: answer chk:asxp-stokes
1. $N = 25$ terim gerekir ve sınır $\frac{e}{0.2} \, e^{-25} = 1.9 \cdot 10^{-10}$'dur.
2. İki limit birbirinin eşleniğidir, dolayısıyla sanal kısım, sıçramanın yarısının $i$'ye bölümüdür. Bu, $-\frac{\pi}{0.2} \, e^{-5} = -0.1058$'dir.
3. Modül $\frac{2\pi}r e^{\cos \theta / r}$'dir. Ancak ve ancak $\cos \theta < 0$ ise, yani $\frac\pi2 < \theta < \frac{3\pi}2$ ve $\frac{5\pi}2 < \theta < 3\pi$ için 0'a yakınsar.
:::

::: answer chk:asxp-roots
1. $x_{10} \approx 31.4159265 + 0.0318310 = 31.4477575$'tir. Üçüncü terim $-4.3 \cdot 10^{-5}$'tir.
2. $\frac{1}{\tan x}$'in türevi $-\frac{1}{\sin^2 x}$'tir. Kökte $\sin^2 x_k = \frac{1}{1 + x_k^2}$'dir, dolayısıyla türev $-(1 + x_k^2)$'dir. Her adım hatayı bu çarpanla büyütür.
3. $W e^W = y$'nin logaritması $\ln W + W = \ln y$'dir. $1 \cdot e^1 = e$ ve $2 \cdot e^2 = 2e^2$ olduğundan $W(e) = 1$ ve $W(2e^2) = 2$'dir.
:::

::: answer chk:asxp-link-li
1. $\ln 10^{12} = 27.63$'tür, dolayısıyla $n = 27$'dir. Sınır $0.52$'dir, terim ise $0.48$'dir. Bu, $\operatorname{li}(10^{12}) = 3.8 \cdot 10^{10}$'un yanında küçüktür.
2. İki fonksiyonun farkı $1.045$ sabitidir ve bu, her $N$ için $O(x/(\ln x)^{N+1})$'dir. Demek ki ikisinin açılımı aynıdır.
:::

## Çözümler

::: solution exr:asxp-square-root
Binom serisi gereğince $\sqrt{x^2 + x} = x \big( 1 + \frac1x \big)^{1/2} \sim x + \frac12 - \frac{1}{8x} + \frac{1}{16 x^2} - \cdots$'dir. $x = 10$ için ilk üç terim $\sqrt{110} \approx 10.4875$ verir. Gerçek değer $10.4880885$'tir. Hata $5.9 \cdot 10^{-4}$'tür ve sonraki terim $6.3 \cdot 10^{-4}$'tür.
:::

::: solution exr:asxp-exponential
1. Her $N$ için $e^{-x} / x^{-N} = x^N e^{-x}$ oranı 0'a yakınsar. Demek ki bütün $a_n = 0$ ile $N$ terimden sonraki hata $O(x^{-N})$'dir.
2. Örneğin $\frac{x}{x - 1}$, $\frac{x}{x - 1} + e^{-x}$ ve $\frac{x}{x - 1} + e^{-\sqrt x} \sin x$.
:::

::: solution exr:asxp-exponential-integral
1. Bir adım $\int_x^\infty e^{-t} t^{-n} \, dt = e^{-x} x^{-n} - n \int_x^\infty e^{-t} t^{-n-1} \, dt$'dir. $n = 1$ ile başlar ve bunu $N$ kez kullanırız:
$$ E(x) = e^{-x} \sum_{n=0}^{N-1} \frac{(-1)^n n!}{x^{n+1}} + (-1)^N N! \int_x^\infty \frac{e^{-t}}{t^{N+1}} \, dt . $$
2. Son integralde $t > x$ için $t^{-N-1} < x^{-N-1}$'dir. Demek ki integral $x^{-N-1} e^{-x}$'ten küçüktür.
3. Kalanın işareti $(-1)^N$'dir. Demek ki $E(10)$, dört terimli toplam olan $4.14955 \cdot 10^{-6}$ ile beş terimli toplam olan $4.16045 \cdot 10^{-6}$ arasındadır. Gerçek değer $4.15697 \cdot 10^{-6}$'dır.
:::

::: solution exr:asxp-tan-x
$0 < y < \frac\pi2$ olmak üzere $x_k = q - y$ olsun. O zaman $\tan x_k = \cot y$'dir, dolayısıyla denklem $\tan y = \frac{1}{q - y}$, yani $y = \arctan \frac{1}{q - y}$'dir. Bütün hatalar $q \to \infty$ içindir. Önce $y = O(\frac1q)$'dur, çünkü $q - y > q - \frac\pi2$'dir. Sonra $\frac{1}{q - y} = \frac1q + O(q^{-3})$ ve $y = \frac1q + O(q^{-3})$ olur. Sonraki adım şudur:
$$ \frac{1}{q - y} = \frac1q + \frac{y}{q^2} + O(q^{-5}) = \frac1q + \frac{1}{q^3} + O(q^{-5}) , \qquad y = \frac1q + \frac{1}{q^3} - \frac{1}{3q^3} + O(q^{-5}) . $$
$k = 1$ için $q = 4.712389$'dur ve üç terim $4.49381$ verir. Kesin kök $4.4934095$'tir.
:::

::: solution exr:asxp-erfc
1. $dv = \frac{du}{2 \sqrt{x^2 + u}}$ ile $v = \sqrt{x^2 + u}$ koyun. O zaman $\operatorname{erfc} x = \frac{1}{\sqrt\pi} \int_0^\infty \frac{e^{-x^2 - u}}{\sqrt{x^2 + u}} \, du$'dur. $\frac1x$'i dışarı alın.
2. @ex:asxp-watson içindeki gibi, $(1 + v)^{-1/2}$'nin binom serisinin $N$ terimden sonraki hatası atlanan ilk terimin işaretini taşır ve her $v > 0$ için ondan küçüktür. $v = \frac{u}{x^2}$ koyar, $e^{-u}$ ile çarpar ve integral alırız. $(-1)^n \frac{(1/2)_n}{n!} v^n$ terimi $(-1)^n (\frac12)_n x^{-2n}$ olur ve hatanın özelliği korunur.
3. $N$ ve $N - 1$ terim için atlanan ilk terimlerin oranı $\frac{N - 1/2}{x^2}$'dir. $x = 3$'te $N \le 9$ için 1'den küçüktür. Demek ki bu kurala göre en iyisi 9 terimdir. Bunlar seri için $0.9519006$ verir ve kesin çarpan $0.9518138$'dir. Böylece $9 \cdot 10^{-5}$ bağıl hatayla $\operatorname{erfc} 3 \approx 2.2093 \cdot 10^{-5}$ elde ederiz.
:::

::: solution exr:asxp-derivative
1. $f(x) = e^{-x} \sin(e^{2x})$ alın. O zaman $|f(x)| \le e^{-x}$'tir ve $f'(x) = 2 e^x \cos(e^{2x}) - e^{-x} \sin(e^{2x})$ sınırsızdır.
2. $f(x) - f(x_0) = \int_{x_0}^x f' \, dt = b_0 x + b_1 \ln x + O(1)$'dir, çünkü $f'(t) - b_0 - \frac{b_1}t = O(t^{-2})$'dir. Sol taraf sınırlıdır, dolayısıyla $b_0 = 0$ ve ardından $b_1 = 0$'dır. Şimdi @prop:asxp-integration, $a_0 - f(x) = \int_x^\infty f' \, dt \sim \sum_{n \ge 2} \frac{b_n}{n - 1} x^{1-n}$ verir. Teklik gereğince $n \ge 2$ için $a_{n-1} = -\frac{b_n}{n - 1}$'dir ve bu, $n \ge 1$ için $b_{n+1} = -n a_n$ demektir.
:::

::: solution exr:asxp-log-laplace
1. 0 yakınında $\ln(1 + t) = \sum_{n \ge 1} \frac{(-1)^{n-1}}{n} t^n$'dir ve $\ln (1 + t) \le t$'dir. Burada $\lambda = n + 1$'dir, dolayısıyla Watson lemması gereğince
$$ F(x) \sim \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n} \cdot \frac{n!}{x^{n+1}} = \frac{1}{x^2} - \frac{1}{x^3} + \frac{2!}{x^4} - \frac{3!}{x^5} + \cdots . $$
2. Kısmi integrasyonla $F(x) = \frac1x \int_0^\infty \frac{e^{-xt}}{1 + t} \, dt$'dir ve bu integral @eq:asxp-integral-laplace gereğince $\frac1x S(\frac1x)$'tir. Demek ki @prop:asxp-euler-error geçerlidir: hata, atlanan ilk terimin işaretini taşır ve ondan küçüktür.
3. $x = 10$'da sınır 9 ve 10 terim için en küçüktür ve on terimin toplamı $0.0091545632$'dir. $F(10) = 0.0091563334$ olduğundan hata (toplam eksi değer) $-1.8 \cdot 10^{-6}$'dır.
:::

::: solution exr:asxp-arctan-laplace
1. $u = t^2$ ile @eq:asxp-geometric gereğince $\sum_{n<N} (-1)^n t^{2n}$'nin hatası $\frac{(-1)^N t^{2N}}{1 + t^2}$'dir. Modülü en çok $t^{2N}$'dir. Demek ki $N$ terimden sonraki hata en çok $\int_0^\infty e^{-xt} t^{2N} \, dt = \frac{(2N)!}{x^{2N+1}}$'dir.
2. $N$ ve $N - 1$ için sınırların oranı $\frac{2N(2N - 1)}{100}$'dür. $N = 5$ için $0.9$ ve $N = 6$ için $1.32$'dir. Demek ki $N = 5$'tir. Toplam $0.1 - 0.002 + 0.00024 - 0.000072 + 0.00004032 = 0.09820832$'dir. Gerçek değer $0.09819104$'tür, dolayısıyla hata (toplam eksi değer) $1.7 \cdot 10^{-5}$'tir. Sınır $3.6 \cdot 10^{-5}$'tir.
3. İntegral işareti altında türev alma $G'' = \int_0^\infty e^{-xt} \frac{t^2}{1 + t^2} \, dt$ verir, dolayısıyla $G'' + G = \int_0^\infty e^{-xt} \, dt = \frac1x$'tir. Ayrıca $G' = -\int_0^\infty e^{-xt} \frac{t}{1 + t^2} \, dt$'dir. Watson lemması gereğince $G \sim \sum g_n x^{-n}$, $G'$ ve $G''$ fonksiyonlarının hepsinin açılımı vardır. İki kez kullanılan @exr:asxp-derivative gereğince $G'' \sim \sum n(n + 1) g_n x^{-n-2}$'dir. $x^{-1}$, $x^{-2}$ ve $x^{-n-2}$'nin katsayıları $g_1 = 1$, $g_2 = 0$ ve $g_{n+2} = -n(n + 1) g_n$ verir. Demek ki $g_{2n+1} = (-1)^n (2n)!$'dir ve ötekiler 0'dır.
:::

::: solution exr:asxp-borel
$F$, @thm:asxp-borel-ritt içindeki, $\frac{a_n}{n!}$ katsayıları için olan fonksiyon olsun. $0 < x < 1$ için gerçektir. $\zeta = \frac1z$ değişkeninde @thm:asxp-differentiation teoremini kullanabiliriz. $\frac{d}{dz} = -\zeta^2 \frac{d}{d\zeta}$ olduğundan bu, $z \to 0$ iken daha küçük bir sektörde düzgün olarak $F'(z) \sim \sum_{n \ge 1} \frac{a_n}{(n-1)!} z^{n-1}$ verir. Tümevarımla $F^{(m)}(z)$'nin açılımı $\sum_{n \ge m} \frac{a_n}{(n - m)!} z^{n-m}$'dir. Özel olarak $x \to 0+$ iken $F^{(m)}(x) \to a_m$'dir.

$F_1$, $(-1)^n \frac{a_n}{n!}$ katsayıları için olan fonksiyon olsun. $(0, 1)$ üzerinde $h(x) = F(x)$, $h(0) = a_0$ ve $(-1, 0)$ üzerinde $h(x) = F_1(-x)$ tanımlayın. O zaman $h$, $x \ne 0$ için pürüzsüzdür ve bütün $m$'ler için, iki yandan da $x \to 0$ iken $h^{(m)}(x) \to a_m$'dir. Tümevarımla $h^{(m)}(0) = a_m$ olduğunu gösteriyoruz. $m = 0$ için bu, tanımdır. $m$ için geçerliyse $h^{(m)}$, 0'da süreklidir. Ortalama değer teoremi gereğince, 0 ile $x$ arasında bir $\xi$ ile $\frac{h^{(m)}(x) - h^{(m)}(0)}{x} = h^{(m+1)}(\xi)$'dir. Bu, $a_{m+1}$'e yakınsar. Demek ki $h$, $(-1, 1)$ üzerinde pürüzsüzdür.

Son olarak $H$, @exr:tay-bump içindeki, $(-\infty, 0]$ üzerinde $H = 0$ ve $[1, \infty)$ üzerinde $H = 1$ olan pürüzsüz fonksiyon olsun. $\chi(x) = H(3 - 4|x|)$ fonksiyonu $|x| \le \frac12$ için 1, $|x| \ge \frac34$ için 0'dır ve pürüzsüzdür. Demek ki $|x| \ge 1$ için değeri 0 olan $f = \chi h$, $\mathbb{R}$ üzerinde pürüzsüzdür ve 0 yakınında $h$'ye eşittir.
:::

::: solution exr:asxp-liouville
1. $\frac{d\xi}{dx} = x^{1/2}$'dir. Demek ki $W'$, $\xi$'ye göre türev olmak üzere $w' = x^{1/4} W' - \frac14 x^{-5/4} W$'dir ve
$$ w'' = x^{3/4} W'' + \Big( \frac14 - \frac14 \Big) x^{-3/4} W' + \frac{5}{16} x^{-9/4} W . $$
Bu, $xw = x^{3/4} W$ olmalıdır. Demek ki $W'' = \big( 1 - \frac{5}{16 x^3} \big) W$'dir ve $x^3 = \frac94 \xi^2$ eşitliği $\frac{5}{16 x^3} = \frac{5}{36 \xi^2}$ verir.
2. @thm:asxp-irregular içinde $q_1 = 0$ ve $q_2 = -\frac{5}{36}$'dır. $\kappa = -1$ için @eq:asxp-ode-recurrence, $a_1 = \frac{q_2}{2} = -\frac{5}{72}$ ve $a_2 = -\frac14 (2 - q_2) a_1 = \frac{385}{10\,368}$ verir. Demek ki azalan bir çözüm şudur:
$$ w(x) = x^{-1/4} e^{-\xi} \Big( 1 - \frac{5}{72 \xi} + \frac{385}{10368 \xi^2} + O(\xi^{-3}) \Big) , \qquad \xi = \tfrac23 x^{3/2} . $$
3. $t = -x > 0$ olsun. Denklem $\frac{d^2 w}{dt^2} = -tw$'dir. $\xi = \frac23 t^{3/2}$ ve $w = t^{-1/4} W(\xi)$ ile aynı hesap $W'' = \big( -1 - \frac{5}{36 \xi^2} \big) W$ verir. $q_1 = 0$ ile @cor:asxp-oscillating gereğince gerçek çözümler, $A$ ve $\phi$ sabitleriyle $w = t^{-1/4} \big( A \cos(\xi + \phi) + O(\xi^{-1}) \big)$'dir. Gittikçe daha hızlı salınırlar ve genlik yavaş azalır.
:::

::: solution exr:asxp-x-to-x
1. $v = \ln x > 0$ olsun. $x^x = y$'nin logaritması $x \ln x = L$, yani $v e^v = L$'dir. Demek ki $v = W(L)$ ve $x = e^v = \frac{L}{v}$'dir.
2. $L$ noktasında @prop:asxp-lambert gereğince $W(L) = \ell - m + O(\frac m\ell)$'dir. Büyük $y$ için $m \ge 1$ olduğundan $\frac{\ell}{W(L)} = \frac{1}{1 - m/\ell + O(m/\ell^2)} = 1 + \frac m\ell + O \big( \frac{m^2}{\ell^2} \big)$'dir.
3. $L = 23.0259$, $\ell = 3.13662$ ve $m = 1.14315$'tir. Bir terim $7.341$, iki terim $10.016$ verir. Çözüm $x = 10$'dur.
:::

::: solution exr:asxp-gamma-quotient
1. $|\operatorname{Im} t| < \pi$ için $e^t - 1$ sayısı yalnızca $t$ gerçek ve $t \le 0$ ise gerçek ve $\le 0$'dır. Demek ki $(e^t - 1)^{s-1}$ esas kuvveti bu şeritte, $(-\infty, 0]$ dışında holomorftur. $\operatorname{Re} t \to -\infty$ iken sınırlıdır, dolayısıyla integral $x + a > 0$ için yakınsar. Önce $s > 0$ olsun. Yolu negatif eksenin iki yanına kaydırırız. 0'ın çevresindeki küçük çemberin katkısı en çok bir sabit çarpı $r^s \to 0$'dır. Üst yandaki $t = -u$ için $e^t - 1 = (1 - e^{-u}) e^{i\pi}$'dir, alt yanda ise $(1 - e^{-u}) e^{-i\pi}$'dir. Demek ki sağ taraf şudur:
$$ \frac{e^{-i\pi(s-1)} - e^{i\pi(s-1)}}{2\pi i} \int_0^\infty e^{-(x+a)u} (1 - e^{-u})^{s-1} \, du = \frac{\sin \pi s}{\pi} \cdot \frac{\Gamma(x + a) \Gamma(s)}{\Gamma(x + a + s)} . $$
Son integral, $v = e^{-u}$ değişken değiştirmesinden sonra beta fonksiyonudur (@prop:gz-beta-gamma). Yansıma formülü (@thm:gz-reflection) gereğince $\frac{\sin \pi s}{\pi} \Gamma(s) = \frac{1}{\Gamma(1 - s)}$'dir ve $x + a + s = x + b$'dir. Sabit $x + a > 0$ için iddianın iki tarafı da $s$'nin tam fonksiyonlarıdır, dolayısıyla bütün $s$'ler için uyuşurlar (@thm:cif-identity).
2. İntegrand $e^{xt} f(t)$'dir; burada 0 yakınında $f(t) = e^{at} (e^t - 1)^{s-1} = \sum c_n t^{n + s - 1}$'dir, dolayısıyla $\lambda_n = n + s$'dir. $|t| \le 1$ için $\operatorname{Arg} t = \mp (\pi - \eta)$ ışınları üzerinde gelen ve ayrılan, sonra iki yatay doğru üzerinde $-\infty$'a giden yolu alırız. @thm:asxp-loop teoreminin ispatı bu yol için de işler: yalnızca $|t| \ge T$ olan parça farklıdır ve o da yine üstel olarak küçüktür. $n$ numaralı terim $\frac{c_n x^{-n-s}}{\Gamma(1 - s - n)}$'dir ve $\frac{\Gamma(1 - s)}{\Gamma(1 - s - n)} = (-s)(-s - 1) \cdots (-s - n + 1) = (-1)^n (s)_n$'dir. $\Gamma(1 - s)$ ile çarpın.
3. $e^{at} \big( 1 + \frac t2 + \cdots \big)^{s-1}$ açılımı $c_1 = a + \frac{s - 1}{2} = \frac{a + b - 1}{2}$ verir. Demek ki oran $x^{-s} \big( 1 - \frac{s(a + b - 1)}{2x} + O(x^{-2}) \big)$'dir. $a = \frac13$ ve $b = -\frac13$ için $s = -\frac23$'tür ve $x = 10$'da parantez $1 - \frac{1}{30} = 0.96667$'dir. Kesin çarpan $0.96655$'tir.
:::

::: solution exr:asxp-series-ends
1. Burada $\rho = 0$, $q_2 = a$'dır ve @eq:asxp-ode-recurrence şudur: $a_k = \frac{k(k - 1) - a}{2 \kappa k} \, a_{k-1}$. Seri, ancak ve ancak bir $k \ge 1$ tam sayısı için $a = k(k - 1)$ ise sona erer. Demek ki $a \in \{0, 2, 6, 12, \dots\}$'dir, yani $m \ge 0$ ile $m(m + 1)$ sayılarıdır ve $m + 1$ terim vardır. Sonlu toplam kesin bir çözümdür, çünkü @eq:asxp-compare içindeki bütün katsayılar uyuşur.
2. $a = 0$, $2$, $6$ için $w_-$ çözümleri $e^{-x}$, $e^{-x} \big( 1 + \frac1x \big)$ ve $e^{-x} \big( 1 + \frac3x + \frac{3}{x^2} \big)$'dir.
3. Öteki bütün durumlarda hiçbir $a_k$ 0 değildir ve $\big| \frac{a_k x^{-k}}{a_{k-1} x^{1-k}} \big| = \frac{|k(k - 1) - a|}{2k |x|} \to \infty$'dur. Demek ki terimler 0'a yakınsamaz.
:::

::: solution exr:asxp-half
$x = \frac1N$ ile @eq:asxp-euler-remainder şudur: $R_N(\frac1N) = \frac{(-1)^N}{N^N} \int_0^\infty t^N e^{-t} \, \frac{N}{N + t} \, dt$. Son çarpanı, $t = N$'deki değeri olan $\frac12$ ile karşılaştırırız:
$$ \Big| \frac{N}{N + t} - \frac12 \Big| = \frac{|N - t|}{2 (N + t)} \le \frac{|t - N|}{2N} . $$
$\int_0^\infty t^{N+j} e^{-t} \, dt = (N + j)!$ olduğundan, $\frac{1}{N!} t^N e^{-t}$ ağırlığıyla $(t - N)^2$'nin ortalaması $(N + 1)(N + 2) - 2N(N + 1) + N^2 = N + 2$'dir. Cauchy-Schwarz eşitsizliği gereğince $|t - N|$'nin ortalaması en çok $\sqrt{N + 2}$'dir. Demek ki $|\eta| \le \frac{\sqrt{N + 2}}{2N}$ olmak üzere $R_N(\frac1N) = (-1)^N \frac{N!}{N^N} \big( \frac12 + \eta \big)$ ve $\eta_N = 2 \eta$'dır.

Demek ki en iyi kısmi toplama atlanan ilk terimin yarısını eklemek iyi bir düşüncedir. $x = 0.1$'de bu, $0.91545632 + 0.00018144 = 0.91563776$ verir. Hata artık $-1.77 \cdot 10^{-4}$ yerine $4.4 \cdot 10^{-6}$'dır.
:::

::: solution exr:asxp-log-factor
1. @eq:asxp-laplace-power eşitliğinin iki tarafı da $\lambda$'ya göre türevlenebilir. Sağ tarafın türevi $\Gamma'(\lambda) z^{-\lambda} - \Gamma(\lambda) z^{-\lambda} \operatorname{Log} z$'dir. İntegral işareti altında türev alabiliriz (@lem:gmfn-parameter) ve $\frac{d}{d\lambda} t^{\lambda - 1} = t^{\lambda - 1} \ln t$'dir.
2. İddia şudur:
$$ \int_0^\infty e^{-zt} f(t) \, dt = \sum_{n=0}^{N-1} a_n z^{-\lambda_n} \big( \Gamma'(\lambda_n) - \Gamma(\lambda_n) \operatorname{Log} z \big) + O \big( |z|^{-\lambda_N} \ln |z| \big) . $$
@thm:asxp-watson teoreminin ispatı, $(0, T)$ üzerindeki integral dışında aynı kalır. $p = |z| \sin \delta > 1$ ve $u = pt$ ile bu integral en çok şudur:
$$ K \int_0^\infty e^{-pt} t^{\lambda_N - 1} |\ln t| \, dt \le K p^{-\lambda_N} \int_0^\infty e^{-u} u^{\lambda_N - 1} (|\ln u| + \ln p) \, du . $$
3. Burada $\lambda_n = n + 1$ ve $a_n = (-1)^n$'dir. $\Gamma'(1) = -\gamma$ ve $\Gamma'(2) = 1 - \gamma$ ile iki terim $-\frac{\gamma + \operatorname{Log} z}{z} - \frac{1 - \gamma - \operatorname{Log} z}{z^2}$'dir. $z = 10$'da $-0.28798 + 0.01880 = -0.26918$ verirler. İntegral $-0.27145$'tir.
:::

::: solution exr:asxp-watson-unique
1. *Üstel bir sınır.* $0 < A |z| \le 1$ olsun ve $N = \lfloor \frac{1}{A|z|} \rfloor$ alın. @prop:asxp-euler-error önermesinin ispatında $x = A|z|$ için $N! \, x^N \le e x^{-1/2} e^{-1/x}$ olduğunu gördük. Demek ki $|f(z)| \le C e \, (A|z|)^{-1/2} e^{-1/(A|z|)}$'dir. $b = \frac{1}{2A}$ olsun. $x^{-1/2} e^{-1/(2x)}$ fonksiyonu sınırlıdır, dolayısıyla bir $C'$ sabitiyle $|f(z)| \le C' e^{-b/|z|}$'dir.

*Bir yarı düzlem.* $R > \max(\frac1r, A)$ olsun. $\operatorname{Re} w \ge 0$ için $G(w) = f \big( \frac{1}{w + R} \big)$ olsun. $w + R$ noktasının gerçek kısmı $\ge R$'dir, dolayısıyla $G$, kapalı yarı düzlemin bir komşuluğunda holomorftur ve $|G(w)| \le C' e^{-b|w + R|} \le C' e^{-b|w|}$'dir.

*Phragmén ve Lindelöf.* $0 < \theta < \pi$ ve $\kappa = b / \cos \frac\theta2$ olsun. $\arg w = \pm \frac\theta2$ ışınları üzerinde $G(w) e^{\kappa w}$ fonksiyonunun modülü en çok $C' e^{-b|w|} e^{\kappa |w| \cos(\theta/2)} = C'$'dür. Aralarındaki sektörde en çok $C' e^{\kappa |w|}$'dir. Sektörün açıklığı $\theta$'dır ve $1 < \frac\pi\theta$'dır. Demek ki @prop:uncp-phragmen-lindelof, bir dönmeden sonra, bütün sektörde $|G(w) e^{\kappa w}| \le C'$ verir. Gerçek $u > 0$ için bu, $|G(u)| \le C' e^{-\kappa u}$ olduğunu söyler. Şimdi $\theta \to \pi$ olsun. O zaman $\kappa \to \infty$ olur ve $G(u) = 0$ çıkar. Özdeşlik teoremi gereğince $f = 0$'dır.

İki fonksiyonun katsayıları aynıysa ve böyle sınırları varsa, farkları varsayımı başka $C$ ve $A$ sabitleriyle sağlar. Demek ki fark 0'dır. İspat yalnızca $\operatorname{Re} \frac1z \ge R$ noktalarını kullanır ve bu, sanal eksene 0'da teğet olan bir disktir.

2. $|\arg z| < \frac\pi2 - \delta$ için $|e^{-1/z}| = e^{-\cos(\arg z)/|z|} \le e^{-\sin \delta / |z|}$'dir. $u > 0$ için $e^u \ge \frac{u^N}{N!}$ olduğundan bu, her $N$ için en çok $N! \, \big( \frac{|z|}{\sin \delta} \big)^N$'dir. Demek ki varsayım $C = 1$ ve $A = \frac{1}{\sin \delta}$ ile geçerlidir ve fonksiyon 0 değildir.
:::

::: solution exr:asxp-table
1. `examples/N23/asymptotics` paketinde terimler `Euler`, integral ise `S` adıyla bulunur.

| $N$ | $s_N(0.05)$ | $s_N(0.1)$ | $s_N(0.2)$ |
| --- | --- | --- | --- |
| $1$ | $1$ | $1$ | $1$ |
| $2$ | $0.95$ | $0.9$ | $0.8$ |
| $5$ | $0.9544$ | $0.9164$ | $0.8704$ |
| $10$ | $0.9543706788$ | $0.9154563200$ | $0.7309926400$ |
| $15$ | $0.9543709324$ | $0.9161481144$ | $11.429$ |
| $20$ | $0.9543708985$ | $0.9076137084$ | $-5059.9$ |
| $25$ | $0.9543709303$ | $1.3551800935$ | $8.6 \cdot 10^6$ |

2. @eq:asxp-integral içinde $t = \exp(u - e^{-u})$ koyun. Yeni integrand iki uçta da hızlı azalır ve adımı $\frac{1}{64}$ olan yamuk kuralı tam doğruluk verir. Değerler $S(0.05) = 0.954370909919$, $S(0.1) = 0.915633339398$ ve $S(0.2) = 0.852110881424$'tür.
3. En iyi $N$ sırasıyla 20, 10 ve 5'tir. $s_N - S$ hataları $-1.15 \cdot 10^{-8}$, $-1.77 \cdot 10^{-4}$ ve $1.83 \cdot 10^{-2}$'dir. $x = 0.05$ için yalnızca $N = 1$, yüzde 1'in üstünde bir hata verir. $x = 0.1$ için bunlar $N = 1$, $N = 2$ ve 21'den 25'e kadar bütün $N$'lerdir. $x = 0.2$ için her $N$ böyledir.
:::

::: solution exr:asxp-lean
$N$ üzerinde tümevarım yapılır. $n < N$ için $a_n = b_n$ ise, $N + 1$ için iki varsayımın farkı $(a_N - b_N) x^{-N} = O(x^{-N-1})$ olduğunu söyler. $x^N$ ile çarparız. Demek ki $a_N - b_N$ sabiti $O(\frac1x)$'tir ve 0'a yakınsar.

```lean
import Mathlib.Analysis.Asymptotics.Lemmas
import Mathlib.Topology.Algebra.Order.Field

open Filter Asymptotics Finset

theorem expansion_unique (f : ℝ → ℝ) (a b : ℕ → ℝ)
    (ha : ∀ N, (fun x => f x - ∑ n ∈ range N, a n * x⁻¹ ^ n)
      =O[atTop] fun x => x⁻¹ ^ N)
    (hb : ∀ N, (fun x => f x - ∑ n ∈ range N, b n * x⁻¹ ^ n)
      =O[atTop] fun x => x⁻¹ ^ N) : a = b := by
  funext N
  induction N using Nat.strong_induction_on with
  | _ N ih =>
    have hs (x : ℝ) : ∑ n ∈ range N, a n * x⁻¹ ^ n
        = ∑ n ∈ range N, b n * x⁻¹ ^ n :=
      sum_congr rfl fun n hn => by rw [ih n (mem_range.1 hn)]
    have h1 : (fun x : ℝ => (a N - b N) * x⁻¹ ^ N)
        =O[atTop] fun x => x⁻¹ ^ (N + 1) := by
      refine ((hb (N + 1)).sub (ha (N + 1))).congr_left fun x => ?_
      rw [sum_range_succ, sum_range_succ, hs x]
      ring
    have h2 : (fun _ : ℝ => a N - b N) =O[atTop] fun x : ℝ => x⁻¹ := by
      refine (h1.mul (isBigO_refl (fun x : ℝ => x ^ N) atTop)).congr' ?_ ?_
      · filter_upwards [eventually_gt_atTop 0] with x hx
        rw [mul_assoc, ← mul_pow, inv_mul_cancel₀ hx.ne', one_pow, mul_one]
      · filter_upwards [eventually_gt_atTop 0] with x hx
        rw [pow_succ', mul_assoc, ← mul_pow, inv_mul_cancel₀ hx.ne', one_pow,
          mul_one]
    have h3 := tendsto_const_nhds_iff.1 (h2.trans_tendsto tendsto_inv_atTop_zero)
    linarith
```
:::
