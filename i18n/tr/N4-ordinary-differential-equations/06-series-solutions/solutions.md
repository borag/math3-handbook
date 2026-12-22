---
title: Çözümler
source: content/N4-ordinary-differential-equations/06-series-solutions/solutions.md
source_hash: "d951c671"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:frob-ordinary
1. $t(1 - t)$ ile bölününce katsayılar $\frac{1 - 2t}{t(1 - t)}$ ve $\frac{1}{t(1 - t)}$ olur. Bunlar $0$ ve $1$ dışında analitiktir. Tekil noktalar bu iki noktadır.
2. Burada $p = t$ ve $q = 1$ olduğundan @eq:frob-recurrence formülündeki toplamda yalnızca $k a_k$ ve $a_k$ terimleri vardır ve $a_{k+2} = -\frac{a_k}{k + 2}$ bulunur. Buradan $a_2 = -\frac{a_0}{2}$, $a_3 = -\frac{a_1}{3}$ ve $a_4 = \frac{a_0}{8}$ olur. $a_0 = 1$ ve $a_1 = 0$ için bunlar, bir çözüm olan $e^{-t^2/2} = 1 - \frac{t^2}{2} + \frac{t^4}{8} - \cdots$ serisinin $1, -\frac12, \frac18$ katsayılarıdır.
3. $\frac{1}{4 - t^2} = \frac14 \sum_m (t^2/4)^m$ katsayısının yarıçapı $2$'dir, bu yüzden çözümler en azından $|t| < 2$ için yakınsar.
:::

::: answer chk:frob-legendre
1. $n = 3$ için $a_3 = \frac{(1 - 3)(1 + 4)}{3 \cdot 2} a_1 = -\frac53$ ve $a_5 = 0$ olur. Böylece $y = t - \frac53 t^3$ ve $y(1) = -\frac23$ bulunur, $P_3 = -\frac32 y = \frac12 (5t^3 - 3t)$ olur.
2. $\int_{-1}^1 t \cdot \frac12 (5t^3 - 3t) \, dt = \frac12 \big( 5 \cdot \frac25 - 3 \cdot \frac23 \big) = 0$.
3. $P_2 = \frac32 t^2 - \frac12$ olduğundan $t^2 = \frac13 P_0 + \frac23 P_2$ bulunur.
:::

::: answer chk:frob-hermite-airy
1. $\mu = 4$ için $a_2 = \frac{2(0 - 4)}{2} a_0 = -4 a_0$, $a_4 = \frac{2(2 - 4)}{12} a_2 = \frac43 a_0$ ve $a_6 = 0$ olur. Polinom $a_0 (1 - 4t^2 + \frac43 t^4)$ biçimindedir. Baş katsayının $16$ olması için $a_0 = 12$ gerekir ve $H_4 = 16 t^4 - 48 t^2 + 12$ bulunur.
2. $u' = -t u$ ve $u'' = (t^2 - 1) u$ olduğundan $-u'' + t^2 u = u$ olur. Enerji $1$'dir, yani $n = 0$, $\mu = 0$ durumudur.
3. $\cos(\zeta - \frac{\pi}{4})$ fonksiyonunun ilk sıfırı $\zeta = \frac{3\pi}{4}$ noktasındadır, yani $\frac23 t^{3/2} = \frac{3\pi}{4}$ ve $t = (\frac{9\pi}{8})^{2/3} = 2.3203$ olur. Bu değer $2.33811$'in $\%0.8$ altındadır.
:::

::: answer chk:frob-regular-singular
1. $t^3 y'' + y = 0$ için tek tekil nokta $0$'dır ve $t^2 q(t) = \frac1t$ orada analitik değildir, bu yüzden $0$ düzgün olmayan bir tekil noktadır. İkinci denklemde $p = \frac{1}{t(1 - t)}$ ve $q = -\frac{1}{t^2 (1 - t)}$ olur, tekil noktalar $0$ ve $1$'dir. İkisi de düzgündür: $t p = \frac{1}{1 - t}$ ve $t^2 q = -\frac{1}{1 - t}$ fonksiyonları $0$'da analitiktir. $(t - 1) p = -\frac1t$ ve $(t - 1)^2 q = \frac{t - 1}{t^2}$ fonksiyonları $1$'de analitiktir.
2. Burada $p_0 = 3$ ve $q_0 = 1$ olduğundan $F(r) = r(r - 1) + 3r + 1 = (r + 1)^2$ olur. $-1$ üssü çift katlı köktür.
3. Bir adi noktada @eq:frob-second-order denkleminin $t^2$ ile çarpımı $t^2 y'' + t \, (t p(t)) \, y' + t^2 q(t) \, y = 0$ olur. $t p(t)$ ve $t^2 q(t)$ katsayıları $0$'da sıfır olur, yani $p_0 = q_0 = 0$ ve $F(r) = r(r - 1)$ bulunur, kökler $0$ ve $1$'dir.
:::

::: answer chk:frob-method
1. $2$'ye bölünce denklemde $p = \frac12$ ve $q = -\frac12 - \frac{t}{2}$ olur. Böylece $F(r) = r^2 - \frac r2 - \frac12 = (r - 1)(r + \frac12)$ ve @eq:frob-frobenius-recurrence bağıntısı $a_k = \frac{a_{k-1}}{2F(r + k)}$ olur, burada $2F(r) = (r - 1)(2r + 1)$. $r = 1$ için $2F(1 + k) = k(2k + 3)$ ve $y_1 = t \big( 1 + \frac{t}{5} + \frac{t^2}{70} + \cdots \big)$ olur. $r = -\frac12$ için $2F(k - \frac12) = k(2k - 3)$ ve $y_2 = t^{-1/2} \big( 1 - t - \frac{t^2}{2} - \cdots \big)$ olur. Köklerin farkı $\frac32$ tam sayı olmadığından logaritma yoktur.
2. $F(r) = r^2 - 1$ ve kökler $1$ ile $-1$'dir. Yani $N = 2$, ikinci durumdur.
3. İspat, her $k \ge 1$ için $|F(r_2 + k)| \ge \delta k^2$ olacak biçimde bir $\delta > 0$ ister. $d = r_1 - r_2 = N$ için $F(r_2 + k) = k(k - N)$ çarpanı $k = N$ noktasında $0$ olur. Böyle bir $\delta$ yoktur ve indirgeme bağıntısı genel olarak $a_N$ için çözülemez.
:::

::: answer chk:frob-bessel
1. $J_2(x) = \frac{x^2}{8} - \frac{x^4}{96} + \frac{x^6}{3072} - \cdots$. Böylece $J_0 + J_2 = 1 - \frac{x^2}{4} + \frac{x^2}{8} + O(x^4) = 1 - \frac{x^2}{8} + O(x^4)$ ve $\frac2x J_1 = 1 - \frac{x^2}{8} + O(x^4)$ olur.
2. @eq:frob-bessel-derivative eşitliğindeki ilk bağıntı $\nu = 1$ için $(x J_1)' = x J_0$ olur.
3. $J_{1/2}$, $\sin x = 0$ olduğu yerlerde, yani $x = k\pi$ noktalarında; $J_{-1/2}$ ise $\cos x = 0$ olduğu yerlerde, yani $k \ge 1$ için $x = (k - \frac12)\pi$ noktalarında sıfırlanır. $\frac{\pi}{2} < \pi < \frac{3\pi}{2} < 2\pi < \cdots$ sıralamasında bu sıfırlar sırayla gelir.
:::

::: answer chk:frob-bessel-zeros
1. $\nu = 1$ için @eq:frob-bessel-normal denkleminin katsayısı $1 - \frac{3}{4x^2} < 1$ olur. Bu yüzden @sec:frob-bessel-zeros kısmındaki akıl yürütmeye göre ardışık sıfırlar en az $\pi$ uzaklıktadır. Tablo $3.18388$, $3.15788$ ve $3.15022$ uzaklıklarını verir, hepsi $\pi = 3.14159$ üzerindedir.
2. $J_0(100) \approx \sqrt{\frac{2}{100\pi}} \cos(100 - \frac{\pi}{4}) = 0.0201$; gerçek değer $0.0200$'dür. Yaklaşım $j_{1,10} \approx 10.25 \pi = 32.201$ verir; gerçek değer $32.190$'dır.
3. Frekans $j_{n,k}$ ile orantılıdır. $(1, 1)$ modunun frekansı $100 \cdot \frac{3.83171}{2.40483} = 159.3$ Hz, $(0, 2)$ modununki $100 \cdot \frac{5.52008}{2.40483} = 229.5$ Hz'dir.
:::

## Alıştırmalar

::: solution exr:frob-airy-recurrence
1. İndirgeme bağıntısı $a_2 = 0$ ile $a_{k+3} = \frac{a_k}{(k + 2)(k + 3)}$ olur. Bu yüzden indisi $3$ ile bölündüğünde $2$ kalan katsayılar $0$'dır. $y_1$ için $a_1 = 0$ ve $a_0 = 1$ başlangıcından her adım $k = 3m - 3$ için $\frac{1}{(3m - 1)(3m)}$ ile çarpar. $y_2$ için $a_0 = 0$ ve $a_1 = 1$ başlangıcından her adım $k = 3m - 2$ için $\frac{1}{(3m)(3m + 1)}$ ile çarpar.
2. Ardışık sıfırdan farklı terimlerin oranı $\frac{|t|^3}{(3m - 1)(3m)}$ ya da $\frac{|t|^3}{(3m)(3m + 1)}$ olur ve her $t$ için $0$'a yakınsar.
3. Kısmi toplamlar $y_1 \approx 1 + \frac16 + \frac{1}{180} = 1.172222$ ve $y_2 \approx 1 + \frac{1}{12} = 1.083333$ olur. $c_1 = 0.355028$ ve $c_2 = 0.258819$ ile toplam $0.135784$ bulunur ve bu, $\mathrm{Ai}(1)$'in $4.9 \cdot 10^{-4}$ üstündedir. İlk atılan terimler $c_1/12960$ ve $c_2/504$'tür.
:::

::: solution exr:frob-rodrigues-small
1. $\frac{1}{8} \frac{d^2}{dt^2} (t^4 - 2t^2 + 1) = \frac18 (12 t^2 - 4) = \frac12 (3t^2 - 1)$. Ayrıca $\frac{1}{48} \frac{d^3}{dt^3} (t^6 - 3t^4 + 3t^2 - 1) = \frac{1}{48} (120 t^3 - 72 t) = \frac12 (5t^3 - 3t)$.
2. $(t^2 - 1)^n$ fonksiyonu çifttir ve $n$-inci türevinin paritesi $n$'ninkiyle aynıdır: $g(-t) = g(t)$ ise $g^{(n)}(-t) = (-1)^n g^{(n)}(t)$ olur. $(t^2 - 1)^n$ fonksiyonunun baş terimi $t^{2n}$'nin $n$-inci türevi $\frac{(2n)!}{n!} t^n$ olduğundan $P_n$'in baş katsayısı $\frac{(2n)!}{2^n n! \, n!}$ olur.
:::

::: solution exr:frob-indicial-three
1. Tekil noktalar $0$ ve $1$'dir. $0$'da $t p = \frac{c - (a + b + 1) t}{1 - t}$ ve $t^2 q = -\frac{ab \, t}{1 - t}$ analitiktir, $p_0 = c$ ve $q_0 = 0$ olur. Böylece $F(r) = r(r - 1 + c)$ ve üsler $0$ ile $1 - c$ olur. $1$'de $(t - 1) p = \frac{(a + b + 1) t - c}{t}$ ve $(t - 1)^2 q = \frac{ab (t - 1)}{t}$ analitiktir, $p_0 = a + b + 1 - c$ ve $q_0 = 0$ olur. Böylece $F(r) = r(r + a + b - c)$ ve üsler $0$ ile $c - a - b$ olur.
2. Tek tekil nokta $0$'dır. Denklemi $t$ ile çarpınca $t^2 y'' + t (1 - t) y' + \lambda t \, y = 0$ olur, $p_0 = 1$ ve $q_0 = 0$. Böylece $F(r) = r^2$ ve $0$ çift katlı üstür.
:::

::: solution exr:frob-radius
1. $0$'da: $\frac{t}{4 - t^2} = \frac{t}{4} \sum_m (t^2/4)^m$ serisinin yarıçapı $2$'dir. $1$'de $s = t - 1$ ile $4 - t^2 = (1 - s)(3 + s)$ olur ve basit kesirlerle $\frac{1}{4 - t^2} = \frac14 \big( \frac{1}{1 - s} + \frac{1}{3 + s} \big)$ bulunur. İki terimin serilerinin yarıçapları $1$ ve $3$'tür, bu yüzden sınır $1$'dir.
2. $\frac{1}{1 + t^3} = \sum_m (-1)^m t^{3m}$ serisinin yarıçapı $1$'dir.
3. $e^{-t}$ fonksiyonunun yarıçapı $\infty$'dur, bu yüzden seriler her $t$ için yakınsar.
:::

::: solution exr:frob-bessel-half
1. $\nu = -\frac12$ için ispattaki çarpımın aynısıyla $\Gamma(m + \frac12) = \frac{(2m)!}{4^m m!} \sqrt{\pi}$ olur. Böylece $m! \, \Gamma(m + \frac12) = \frac{(2m)!}{4^m} \sqrt{\pi}$ ve @eq:frob-bessel-series serisinin $m$-inci terimi şudur:
$$ \frac{(-1)^m \, 4^m}{(2m)! \sqrt{\pi}} \cdot \frac{x^{2m - 1/2}}{2^{2m - 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m}}{(2m)!} . $$
Toplam $\sqrt{2/(\pi x)} \cos x$ eder.
2. @eq:frob-bessel-three-term eşitliğindeki ilk bağıntı $\nu = \frac12$ için $J_{-1/2} + J_{3/2} = \frac1x J_{1/2}$ olur. Buradan $J_{3/2} = \frac1x J_{1/2} - J_{-1/2} = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$ bulunur.
3. $x > 0$ için $J_{3/2}(x) = 0$, $\sin x = x \cos x$ demektir. Bir sıfırda $\cos x \ne 0$ olur, çünkü aksi hâlde $\sin x = 0$ da olurdu. Bu yüzden koşul $\tan x = x$ olur.
:::

::: solution exr:frob-bessel-recurrence
1. $J_0' = -J_1$ ve $\nu = 1$ ile @eq:frob-bessel-three-term gereğince $J_1' = J_0 - \frac1x J_1$ olur. Böylece $J_0'' = -J_0 + \frac1x J_1$ bulunur. Ayrıca $J_2 = \frac2x J_1 - J_0$ ve $J_3 = \frac4x J_2 - J_1 = \big( \frac{8}{x^2} - 1 \big) J_1 - \frac4x J_0$ olur.
2. @eq:frob-bessel-derivative gereğince $x J_0 = (x J_1)'$ ve $x^2 J_1 = (x^2 J_2)'$ olur. Kısmi integrasyon $\int x^2 \cdot x J_0 \, dx = x^3 J_1 - \int 2x \cdot x J_1 \, dx = x^3 J_1 - 2x^2 J_2 + C$ verir.
:::

::: solution exr:frob-hermite-recurrence
$E = e^{-t^2}$ olsun, böylece $E^{(n)} = (-1)^n e^{-t^2} H_n$ olur.

1. Türev alın: $E^{(n+1)} = (-1)^n e^{-t^2} (H_n' - 2t H_n)$, yani $H_{n+1} = (-1)^{n+1} e^{t^2} E^{(n+1)} = 2t H_n - H_n'$. $H_0 = 1$ olduğundan tümevarım, $H_n$'nin baş katsayısı $2^n$ olan $n$-inci dereceden bir polinom olduğunu gösterir: $2t H_n$ terimi dereceyi artırır ve baş katsayıyı ikiye katlar, $H_n'$ ise daha düşük derecelidir.
2. Leibniz kuralıyla $E^{(n+1)} = \frac{d^n}{dt^n} (-2t E) = -2t E^{(n)} - 2n E^{(n-1)}$ olur. $(-1)^{n+1} e^{t^2}$ ile çarpınca $H_{n+1} = 2t H_n - 2n H_{n-1}$ bulunur. Madde 1 ile karşılaştırınca $H_n' = 2n H_{n-1}$ olur.
3. Madde 1'deki eşitliğin türevini alın: $H_{n+1}' = 2 H_n + 2t H_n' - H_n''$. Madde 2 gereğince $H_{n+1}' = 2(n + 1) H_n$ olur. Böylece $H_n'' - 2t H_n' + 2n H_n = 0$ bulunur. @eq:frob-hermite denkleminin $\mu = n$ için polinom çözümü bir çarpan farkıyla tektir ve baş katsayılar uyuşur.
:::

::: solution exr:frob-irregular
1. $\ln y_1 = -\ln t - \frac1t$ olduğundan $y_1' = y_1 \frac{1 - t}{t^2}$ ve $y_1'' = y_1 \frac{1 - 4t + 2t^2}{t^4}$ olur. Buradan şu bulunur:
$$ t^2 y_1'' + (3t - 1) y_1' + y_1 = \frac{y_1}{t^2} \big( (1 - 4t + 2t^2) + (3t - 1)(1 - t) + t^2 \big) = 0 . $$
$s = 1/t$ ile her $r$ için $s \to \infty$ iken $y_1/t^r = s^{r+1} e^{-s} \to 0$ olur.
2. $y'' + p y' + q y = 0$ biçiminde $p = \frac{3}{t} - \frac{1}{t^2}$ olur. Böylece $w(t) = \exp\big( -\int_1^t p \big) = e \, t^{-3} e^{-1/t}$ ve $w / y_1^2 = e \cdot \frac{e^{1/t}}{t}$ bulunur. Sabit çarpan atılınca şu bulunur:
$$ y_2(t) = \frac{e^{-1/t}}{t} \int_1^t \frac{e^{1/s}}{s} \, ds . $$
3. $0 < t < 1$ için $X = 1/t$ ve $u = 1/s$ alın. Bu durumda $\int_1^t \frac{e^{1/s}}{s} \, ds = -\int_1^X \frac{e^u}{u} \, du$ ve $\frac{e^{-1/t}}{t} = X e^{-X}$ olur, yani şu eşitlik geçerlidir:
$$ y_2 = -\frac{\int_1^X e^u u^{-1} \, du}{e^X / X} . $$
$X \to \infty$ iken pay da payda da sonsuza ıraksar. Türevlerinin oranı $\frac{e^X / X}{e^X (X - 1) / X^2} = \frac{X}{X - 1} \to 1$ olur, bu yüzden l'Hôpital kuralıyla $t \to 0^+$ iken $y_2(t) \to -1$ olur. @sec:frob-regular-singular kısmındaki ıraksak $-\sum_k k! \, t^k$ serisi bu çözümü $0$ yakınında asimptotik açılım olarak betimler ve bunu N23 açıklar.
:::

::: solution exr:frob-legendre-second
$\lambda = 2$ için indirgeme bağıntısı $a_{k+2} = \frac{k(k + 1) - 2}{(k + 2)(k + 1)} a_k = \frac{k - 1}{k + 1} a_k$ olur. $a_0 = 1$ ile $a_2 = -1$, $a_4 = -\frac13$, $a_6 = -\frac15$ elde ederiz ve tümevarımla genel olarak $m \ge 1$ için $a_{2m} = -\frac{1}{2m - 1}$ olur. Böylece $|t| < 1$ için şu bulunur:
$$ y = 1 - t \Big( t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots \Big) = 1 - \frac{t}{2} \ln \frac{1 + t}{1 - t} , $$
Burada @ex:frob-legendre-zero örneğindeki seri kullanılmıştır. Bu, $-Q_1$'dir. İki uçta da $-\infty$'a ıraksar, oysa $P_1 = t$ sınırlıdır.
:::

::: solution exr:frob-analytic-direct
1. Sabit $A$ için $A_0 = A$ ve $m \ge 1$ için $A_m = 0$ olduğundan @eq:frob-system-recurrence bağıntısı $(k + 1) \mathbf{x}_{k+1} = A \mathbf{x}_k$ olur. Tümevarımla $\mathbf{x}_k = A^k \mathbf{x}_0 / k!$ bulunur ve seri $e^{tA} \mathbf{x}_0$ olur.
2. $\lVert A_m \rVert \le M r^{-m}$ koşulu $m = 0$ için $M = \lVert A \rVert$ ile, $m \ge 1$ için ise $A_m = 0$ olduğundan her $r$ için sağlanır. İspat, $|t| < r$ için $\lVert e^{tA} \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_0 \rVert (1 - |t|/r)^{-\lVert A \rVert r}$ verir. $r \to \infty$ iken $-r \ln(1 - |t|/r) \to |t|$ olduğundan sınır $\lVert \mathbf{x}_0 \rVert e^{\lVert A \rVert |t|}$ değerine yakınsar.
:::

::: solution exr:frob-j0-compute
1. $16$ basamağa kadar $J_0(1) = 0.7651976865579666$, $J_0(5) = -0.1775967713143383$, $J_0(10) = -0.2459357644513483$ ve $J_0(20) = 0.1670246643405832$ bulunur. `BesselJ` bu dört noktada da bunlarla $10^{-16}$ hassasiyetinde uyuşur. Kayan noktalı seri $x = 1$ ve $x = 5$ için $2 \cdot 10^{-16}$ hassasiyetinde uyuşur, ama hatası $x = 10$ için $2.6 \cdot 10^{-14}$, $x = 20$ için $2.6 \cdot 10^{-10}$ olur; yaklaşık yedi basamak kaybı vardır. $x = 20$ için en büyük terim $7.6 \cdot 10^6$'dır ve yuvarlama hatası yaklaşık $10^{-9}$'dur.
2. $[2, 3]$, $[5, 6]$ ve $[8, 9]$ üzerinde ikiye bölme yöntemi $j_{0,1} = 2.404825558$, $j_{0,2} = 5.520078110$ ve $j_{0,3} = 8.653727913$ verir ve bunlar tabloyla uyuşur. $(k - \frac14)\pi$ yaklaşımı $2.356$, $5.498$ ve $8.639$ verir, hatalar $0.049$, $0.022$ ve $0.014$'tür.
:::

::: solution exr:frob-lean
`hasDerivAt_pow` lemması, `HasDerivAt.const_mul`, `HasDerivAt.sub_const` ve `HasDerivAt.div_const` ile birlikte her noktada birinci türevi $3s$ olarak verir ve `HasDerivAt.deriv` bunu `deriv` hakkında bir ifadeye çevirir. İkinci türev $3$, `simp` ile çıkar ve `ring`, $(1 - t^2) \cdot 3 - 2t \cdot 3t + 3(3t^2 - 1) = 0$ özdeşliğini kontrol eder. Dosya Mathlib ile kontrol edildi.

```lean
open Real

theorem frob_legendre_p2 (t : ℝ) :
    (1 - t ^ 2) * deriv (deriv fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      - 2 * t * deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      + 6 * ((3 * t ^ 2 - 1) / 2) = 0 := by
  have h1 : deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) = fun s => 3 * s := by
    funext s
    have h : HasDerivAt (fun s : ℝ => (3 * s ^ 2 - 1) / 2) (3 * s) s := by
      have h0 := (((hasDerivAt_pow 2 s).const_mul 3).sub_const 1).div_const 2
      convert h0 using 1
      ring
    exact h.deriv
  have h2 : deriv (fun s : ℝ => 3 * s) t = 3 := by
    simp
  rw [h1, h2]
  ring
```
:::

::: solution exr:frob-legendre-norm
1. $u = (t - 1)^n (t + 1)^n$ fonksiyonunun $1$ ve $-1$ noktalarında $n$-inci mertebeden bir sıfırı vardır. Leibniz kuralıyla $k < n$ için $u^{(k)}$ ifadesinin her terimi $i \le k < n$ olmak üzere bir $(t - 1)^{n - i}$ çarpanı içerir, dolayısıyla $u^{(k)}(1) = 0$ olur ve aynı şekilde $u^{(k)}(-1) = 0$ olur.
2. Bir türevi birinci çarpandan ikinciye aktararak kısmi integrasyon uygulayın:
$$ \int_{-1}^1 u^{(n)} u^{(n)} \, dt = \Big[ u^{(n-1)} u^{(n)} \Big]_{-1}^1 - \int_{-1}^1 u^{(n-1)} u^{(n+1)} \, dt . $$
Sınır terimi Madde 1 gereğince $0$'dır. $n$ adım sonra integral $(-1)^n \int_{-1}^1 u \, u^{(2n)} \, dt$ olur. $u$ polinomunun derecesi $2n$ ve baş katsayısı $1$ olduğundan $u^{(2n)} = (2n)!$ olur. $(-1)^n u = (1 - t^2)^n$ olduğundan sonuç $(2n)! \, I_n$ olur.
3. $I_n = \int (1 - t^2)(1 - t^2)^{n-1} \, dt = I_{n-1} - \int t \cdot t (1 - t^2)^{n-1} \, dt$. Son integralde $t (1 - t^2)^{n-1}$, $-\frac{(1 - t^2)^n}{2n}$ fonksiyonunun türevidir ve kısmi integrasyon $\frac{1}{2n} I_n$ verir. Böylece $I_n (1 + \frac{1}{2n}) = I_{n-1}$, yani $I_n = \frac{2n}{2n + 1} I_{n-1}$ olur. $I_0 = 2$ ile şu bulunur:
$$ I_n = 2 \cdot \frac{2n \cdot (2n - 2) \cdots 2}{(2n + 1)(2n - 1) \cdots 3} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} . $$
Rodrigues formülü gereğince $P_n = u^{(n)} / (2^n n!)$ olduğundan $\int_{-1}^1 P_n^2 \, dt = \frac{(2n)! \, I_n}{(2^n n!)^2} = \frac{2 \, (2n)!}{(2n + 1)!} = \frac{2}{2n + 1}$ olur. $n = 0$ için formül doğrudan sağlanır.
:::

::: solution exr:frob-generating
1. $G = \exp\big( \frac{x}{2} (z - \frac1z) \big)$ olsun. Bu durumda $\partial G / \partial z = \frac{x}{2} (1 + z^{-2}) G$ olur. Her $z \ne 0$ için yakınsayan bir Laurent serisi terim terim türetilebilir, dolayısıyla şu eşitlik geçerlidir:
$$ \sum_n n J_n z^{n-1} = \frac{x}{2} \sum_n J_n (z^n + z^{n-2}) . $$
$z^{n-1}$ katsayıları $n J_n = \frac{x}{2} (J_{n-1} + J_{n+1})$ verir.
2. $z = e^{i\theta}$ ile $z - 1/z = 2i \sin\theta$ olur, yani $e^{ix \sin\theta} = \sum_n J_n(x) e^{in\theta}$. @eq:frob-bessel-series serisinin her terimi mutlak değerce en çok $\frac{(x/2)^n}{n!} \frac{(x/2)^{2m}}{m!}$'dir ve bu sınırı verir. Böylece $\sum_n |J_n(x)|$ yakınsar ve seri $\theta$ değişkenine göre düzgün yakınsar. $e^{-in\theta}$ ile çarpıp $[-\pi, \pi]$ üzerinde terim terim integralini alın. Yalnızca $n$ terimi kalır:
$$ J_n(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i(x \sin\theta - n\theta)} \, d\theta = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , $$
çünkü sanal kısım $\theta$ değişkenine göre tek, gerçek kısım çifttir.
3. İntegrandın mutlak değeri en çok $1$'dir, dolayısıyla $n \ge 0$ için $|J_n(x)| \le 1$ olur ve $J_{-n} = \pm J_n$ negatif $n$ değerlerini kapsar.
:::

::: solution exr:frob-bessel-y0
1. $L y = x^2 y'' + x y' + x^2 y$ olsun. $(J_0 \ln x)'' = J_0'' \ln x + \frac{2}{x} J_0' - \frac{1}{x^2} J_0$ ile $L(J_0 \ln x) = \ln x \, L J_0 + 2x J_0' = 2x J_0'$ buluruz. Ayrıca $L x^k = k^2 x^k + x^{k+2}$ olur. Böylece $L y_2 = 0$ koşulu şu demektir:
$$ \sum_{k \ge 1} (k^2 b_k + b_{k-2}) x^k = -2x J_0'(x) = \sum_{m \ge 1} \frac{(-1)^{m+1} \, 4m}{4^m (m!)^2} x^{2m} , $$
Burada $b_0 = b_{-1} = 0$ alınmıştır. Sağ tarafta yalnızca çift kuvvetler vardır. $k = 1$ için $b_1 = 0$ bulunur ve sonra tek indisli bütün $b_k$ sıfırlanır. $k = 2$ için $4 b_2 = 1$; $k = 4$ için $16 b_4 + \frac14 = -\frac18$, yani $b_4 = -\frac{3}{128}$. Genel formül için $m$ üzerinden tümevarım: $b_{2m-2}$ iddia edildiği gibiyse şu bulunur:
$$ (2m)^2 b_{2m} = \frac{(-1)^{m+1} 4m}{4^m (m!)^2} - b_{2m-2} = \frac{(-1)^{m+1}}{4^m (m!)^2} \big( 4m + 4m^2 H_{m-1} \big) = \frac{(-1)^{m+1} \, 4m^2 H_m}{4^m (m!)^2} , $$
Son adımda $4m + 4m^2 H_{m-1} = 4m^2 (H_{m-1} + \frac1m)$ kullanılmıştır.
2. Madde 1 gereğince $\sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} (\frac{x}{2})^{2m} = y_2 - J_0 \ln x$ olur. Böylece @eq:frob-y0 formülündeki parantez $(\ln x - \ln 2 + \gamma) J_0 + y_2 - J_0 \ln x = y_2 + (\gamma - \ln 2) J_0$ olur.
:::

::: solution exr:frob-hermite-orthogonal
1. $(e^{-t^2} y')' = e^{-t^2} (y'' - 2t y')$ olduğundan denklem $(e^{-t^2} H_n')' + 2n e^{-t^2} H_n = 0$ olur. @thm:frob-legendre-orthogonal teoreminin ispatındaki gibi şu eşitlik geçerlidir:
$$ \big( e^{-t^2} (H_n' H_m - H_m' H_n) \big)' = 2(m - n) e^{-t^2} H_m H_n . $$
$[-T, T]$ üzerinde integralini alıp $T \to \infty$ yapın. Sol taraf, $T$'nin bir polinomu ile $e^{-T^2}$ çarpımını verir ve bu $0$'a yakınsar. Böylece $m \ne n$ için $\int H_m H_n e^{-t^2} \, dt = 0$ olur.
2. $\int H_n^2 e^{-t^2} \, dt = (-1)^n \int H_n \, \frac{d^n}{dt^n} e^{-t^2} \, dt$. $n$ kez kısmi integrasyon uygulayın. Sınır terimleri polinomlarla $e^{-t^2}$ çarpımıdır ve $\pm\infty$'da sıfırlanır, her adım işareti değiştirir. Sonuç $\int H_n^{(n)} e^{-t^2} \, dt = 2^n n! \int e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$ olur, çünkü baş katsayı gereğince $H_n^{(n)} = 2^n n!$.
:::

::: solution exr:frob-frobenius-paper
1. $0$. mertebeden Bessel denklemi için $F(r) = r^2$ ve indirgeme bağıntısı $a_{-1} = 0$ ile $(r + k)^2 a_k = -a_{k-2}$ olur. Böylece tek sayı olan $k$'ler için $a_k = 0$ ve $a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$ olur. Logaritmik türevi $-\sum_{j=1}^m \frac{2}{r + 2j}$ olur ve bu $r = 0$'da $-H_m$ eder. $a_{2m}(0) = \frac{(-1)^m}{4^m (m!)^2}$ ile şu bulunur:
$$ a_{2m}'(0) = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} = b_{2m} . $$
Böylece $\partial Y / \partial r$ ifadesinin $r = 0$'daki değeri, @exr:frob-bessel-y0 alıştırmasındaki $y_2$ çözümüdür.
2. Burada $F(r) = r(r - 1)$ ve $F(r + k) a_k = a_{k-1}$ olur, yani $a_k(r) = \prod_{j=1}^k \frac{1}{(r + j)(r + j - 1)}$. @sec:frob-method kısmındaki gibi $t^2 Y_{tt} - t Y = F(r) t^r$ olur ve $r$ ile çarpınca $t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$ elde edilir. $r$ çarpanı $a_k$'nın $r = 0$'daki kutbunu götürür:
$$ Z(t, r) = r t^r + \sum_{k \ge 1} c_k(r) t^{r+k} , \qquad c_k(r) = \frac{1}{(r + 1)} \prod_{j=2}^k \frac{1}{(r + j)(r + j - 1)} . $$
$r = 0$'da $c_k(0) = \frac{1}{k! \, (k - 1)!}$ ve $Z(t, 0) = \sum_{k \ge 1} \frac{t^k}{k! (k - 1)!} = y_1(t)$ olur. $r^2 (r - 1) t^r$ ifadesinin $r$'ye göre türevi $r = 0$'da sıfırlanır, dolayısıyla $\partial Z / \partial r$ ifadesinin $r = 0$'daki değeri bir çözümdür:
$$ \frac{\partial Z}{\partial r}(t, 0) = 1 + y_1(t) \ln t + \sum_{k \ge 1} c_k'(0) t^k . $$
$c_1 = \frac{1}{r + 1}$ ve $c_2 = \frac{1}{(r + 1)^2 (r + 2)}$ ifadelerinden $c_1'(0) = -1$ ve $c_2'(0) = \frac12 \big( -2 - \frac12 \big) = -\frac54$ bulunur. Çözüm, @ex:frob-log-needed örneğindeki gibi $b_0 = 1$ ve $c = 1$ ile @prop:frob-log-case önermesindeki biçimdedir.
:::

::: solution exr:frob-watson-paper
1. $\frac{dM}{dE} = 1 - e \cos E \ge 1 - e > 0$ olduğundan $M$, $E$'nin artan bir fonksiyonudur ve $\mathbb{R}$'den $\mathbb{R}$'ye örtendir, artan bir $E(M)$ tersi vardır. Özdeşlikler $M(E)$ için geçerlidir: $M(E + 2\pi) = M(E) + 2\pi$, $M(-E) = -M(E)$, $M(0) = 0$ ve $M(\pi) = \pi$. Bu yüzden ters için de geçerlidir.
2. Katsayılar $A_n = \frac{2}{\pi} \int_0^{\pi} (E - M) \sin(nM) \, dM$ ifadesidir. $\sin(nM)$'nin ters türevi olarak $-\frac{\cos(nM)}{n}$ ile kısmi integrasyon uygulayın. $E - M$, $M = 0$ ve $M = \pi$ noktalarında $0$ olduğundan sınır terimi sıfırlanır. Böylece şu bulunur:
$$ A_n = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, \frac{d(E - M)}{dM} \, dM = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dE - \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dM . $$
Son integral $0$'dır. İlkinde $E$'yi değişken alın: $nM = nE - ne \sin E$, dolayısıyla Bessel integrali gereğince bu integral $\pi J_n(ne)$ olur. Bu yüzden $A_n = \frac{2}{n} J_n(ne)$ olur. $E - M$ fonksiyonu sürekli ve parçalı pürüzsüzdür, dolayısıyla Fourier serisi ona yakınsar.
3. $E = M + e \sin E$ yinelemesi $E = M$ ile başlatılınca $E = 1.498701$ verir. Serinin ilk $60$ teriminin `BesselJ` ile toplamı bununla $10^{-14}$ hassasiyetinde uyuşur.
:::
