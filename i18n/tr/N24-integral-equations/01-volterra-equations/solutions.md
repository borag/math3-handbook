---
title: Çözümler
source: content/N24-integral-equations/01-volterra-equations/solutions.md
source_hash: "c939a29e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:volt-opening
1. Ortalama ömür 2'dir, dolayısıyla $h = \frac12$ tahmin ederiz. Sağ taraf $\frac12 e^{-t/2} + \int_0^t \frac12 e^{-(t-s)/2} \cdot \frac12 \, ds = \frac12 e^{-t/2} + \frac12 (1 - e^{-t/2}) = \frac12$'dir.
2. @eq:volt-lamps içindeki integral negatif değildir, dolayısıyla $h(t) \ge f(t)$'dir. Sözcüklerle: ilk ampulün bozulması, değiştirmelerden biridir.
3. Küçük $t$ için $f(t)$ ve $h(t)$ sayıları yaklaşık $t$'dir. İntegral yaklaşık $\int_0^t (t - s) s \, ds = \frac{t^3}{6}$'dır ve bu çok daha küçüktür.
:::

::: answer chk:volt-memory
1. 0'dan $t$'ye integral alın: $g(t) = u_0 + \int_0^t f(s) \, ds$ ile $u(t) = g(t) + \int_0^t p(s) u(s) \, ds$. Çekirdek $k(t, s) = p(s)$'dir.
2. Burada $p = 1$, $q = 0$ ve $f = 1$'dir, dolayısıyla $k = -1$ ve $g = 1$'dir. $v = e^{-t}$ için sağ taraf $1 - (1 - e^{-t}) = e^{-t}$'dir.
3. $(Ku)(0) = 0$'dır. Demek ki sürekli bir çözümü olan birinci tür bir denklem $f(0) = 0$ gerektirir.
:::

::: answer chk:volt-resolvent
1. $k_2(t, s) = \int_s^t b(x) b(s) \, dx = b(s) \int_s^t b(x) \, dx$ ve $k_n(t, s) = b(s) \frac{1}{(n-1)!} \big( \int_s^t b(x) \, dx \big)^{n-1}$'dir. Toplam $r(t, s) = b(s) \exp \int_s^t b(x) \, dx$'tir.
2. $u(t) = t - \int_0^t \sin(t - s) \, s \, ds = t - (t - \sin t) = \sin t$.
3. Bileşkede $x$ değişkeni yalnızca $s$'den $t$'ye gider. Bu, @eq:volt-iterated-bound içindeki $\frac{1}{(n-1)!}$ çarpanını verir. Bütün $[0, T]$ üzerindeki bir integral için sınır $M^n T^{n-1}$ olurdu ve seri ıraksayabilir.
:::

::: answer chk:volt-weak
1. $k_n$ çekirdeği, ancak ve ancak $n\beta \ge 1$ ise her $m$ için sınırlıdır. Demek ki cevap $n \ge 3$'tür. $m = 1$ için $k_2$ çekirdeği $(t - s)^{-1/3}$'ün pozitif bir sabit katıdır.
2. Serinin ilk terimi $\frac{\lambda t^\beta}{\Gamma(\beta + 1)}$'dir, dolayısıyla limit $\frac{\lambda}{\Gamma(\beta + 1)}$'dir.
3. $k_1(t, s) = -(t - s)$ ve $k_n(t, s) = (-1)^n \frac{(t - s)^{2n-1}}{(2n-1)!}$'dir, dolayısıyla $r(t, s) = -\sin(t - s)$'dir. Bu, @ex:volt-resolvents örneğinin 2. maddesidir.
:::

::: answer chk:volt-comparison
1. @cor:volt-gronwall gereğince $v(t) \le 2 E_1(3t) = 2 e^{3t}$'dir.
2. $k \ge 0$ ve $v \ge g + Kv$ ise $v \ge g + Rg$'dir. $-v$ fonksiyonu $-v \le -g + K(-v)$ eşitsizliğini sağlar. Demek ki @thm:volt-comparison $-v \le -g - Rg$ verir.
3. $\tilde k$'nin rezolvent çekirdeği negatif değildir, dolayısıyla $\tilde u = g + \tilde R g \ge 0$'dır. Bu yüzden $\tilde u = g + \tilde K \tilde u \ge g + K \tilde u$'dur. 2\. soru gereğince $\tilde u \ge g + Rg = u$'dur.
:::

::: answer chk:volt-first-kind
1. Burada $k(t, t) = 1$ ve $\partial_1 k = k$'dir. Demek ki $u + Ku = f' = 1$'dir ve $Ku = t$, $u = 1 - t$ verir. Kontrol: $\int_0^t e^{t - s} (1 - s) \, ds = e^t \big[ s e^{-s} \big]_0^t = t$.
2. @thm:volt-first-kind gereğince, $f(0) = 0$ olan mutlak sürekli $f$'ler için. $k(t, t) = 1$ ve $\partial_1 k = 1$ olduğundan denklem $u(t) + \int_0^t u(s) \, ds = f'(t)$'dir.
3. Burada $k(t, t) = -t$ ve $\partial_1 k = 1$'dir, dolayısıyla $-t u(t) + \int_0^t u(s) \, ds = f'(t)$'dir. Bölmeden sonra çekirdek $\frac1t$'dir. Bu çekirdek $\Delta$ üzerinde sürekli değildir, hatta $t = 0$ yakınında sınırlı bile değildir.
:::

::: answer chk:volt-convolution
1. $(1 * 1)(t) = t$ ve $(1 * 1 * 1)(t) = \frac{t^2}{2}$'dir. $a = 1$'in dönüşümü $\frac1z$'dir, dolayısıyla $\hat r(z) = \frac{1/z}{1 - 1/z} = \frac{1}{z - 1}$ ve $r(t) = e^t$'dir.
2. Her $c$ için $e^{-ct} e^{t^2}$ fonksiyonu $\infty$'a ıraksar ve integrali sonsuzdur. Ama $a \in L^1_{\mathrm{loc}}$'dir, dolayısıyla 1. madde gereğince bir rezolventi vardır.
3. @prop:volt-convolution-resolvent önermesinin ispatı gereğince her $T$ için $L^1(0, T)$'de $r = \sum_{n \ge 0} A^n a = a + a * a + a * a * a + \cdots$'dır. Bütün terimler $\ge 0$'dır, dolayısıyla hemen her yerde $r \ge a$'dır.
:::

::: answer chk:volt-paley-wiener
1. $\hat a(z) = \frac{\lambda}{(1 + z)^2}$, $(1 + z)^2 = \lambda$ ise 1'dir. $\lambda > 0$ için sıfırlar $-1 \pm \sqrt\lambda$'dır ve ikisinin de gerçek kısmı ancak ve ancak $\lambda < 1$ ise negatiftir. $\lambda < 0$ için sıfırlar $-1 \pm i \sqrt{|\lambda|}$'dır ve gerçek kısımları $-1$'dir. $\lambda = 0$ için sıfır yoktur. Demek ki çekirdek ancak ve ancak $\lambda < 1$ ise kararlıdır.
2. $[0, \infty)$ üzerinde $\hat a$ fonksiyonu gerçek ve süreklidir. 0'da 1'den büyüktür ve 0'a yakınsar. Demek ki bir $z > 0$'da 1'dir.
3. Artık $h \in \mathbb{R}$ olan bütün $f_h$ ötelemelerine izin vardır. Demek ki $|\chi(h)| \le 1$ ve $|\chi(-h)| \le 1$'dir ve $\chi(h) \chi(-h) = 1$, $|\chi(h)| = 1$ verir. $z$ sayısı salt sanaldır. Karakterler, $\varphi_\infty$ ve $\alpha + \hat f$'nin $\operatorname{Re} z = 0$ doğrusu üzerindeki değerleri, yani Fourier dönüşümünün değerleridir.
:::

::: answer chk:volt-renewal
1. $\lambda = 1$ için: $G = e^{-t}$, $c = 0$, $q = 0$ ve $p = e^{-t}$. Demek ki $h = e^{-t} + 1 - e^{-t} = 1$'dir. Her $\lambda$ için sabit $h = \lambda$ denklemi çözer, çünkü $\lambda e^{-\lambda t} + \int_0^t \lambda e^{-\lambda(t - s)} \lambda \, ds = \lambda$'dır.
2. $z \ne 0$ için, $e^{-zt} = 1$ olan bütün $t > 0$'ların kümesi sayılabilirdir. Yoğunluğu olan bir dağılım bu kümeye 0 olasılığını verir. Her zaman 2 olan bir ömür için $e^{-2z} = 1$ denkleminin çözümleri, $m \in \mathbb{Z}$ ile $z = \pi i m$'dir. Demek ki $\operatorname{Re} z = 0$ doğrusu üzerinde sonsuz çoklukta sıfır vardır.
3. Ortalama 2'dir ve $f$ sınırlıdır ve 0'a yakınsar. Demek ki limit $\frac12$'dir.
:::

## Alıştırmalar

::: solution exr:volt-golden
1. Burada $a(t) = 1 + t$'dir, dolayısıyla $\hat a(z) = \frac1z + \frac{1}{z^2}$ ve $\hat r(z) = \frac{z + 1}{z^2 - z - 1}$'dir. Paydanın sıfırları $\varphi = \frac{1 + \sqrt5}{2}$ ve $\psi = \frac{1 - \sqrt5}{2}$'dir. $\varphi + 1 = \varphi^2$ ve $\psi + 1 = \psi^2$ eşitliklerini sağlarlar. Basit kesirlere ayırma şunu verir:
$$ r(t, s) = \frac{1}{\sqrt5} \Big( \varphi^2 e^{\varphi(t - s)} - \psi^2 e^{\psi(t - s)} \Big) . $$
Köşegen üzerinde bu, $\frac{\varphi^2 - \psi^2}{\sqrt5} = \varphi + \psi = 1$'dir ve yine $k(t, t) = 1$'dir.
2. $u = 1 + 1 * r$'nin dönüşümü $\frac1z (1 + \hat r(z)) = \frac{z}{z^2 - z - 1}$'dir. Demek ki $u(t) = \frac{1}{\sqrt5} \big( \varphi e^{\varphi t} - \psi e^{\psi t} \big)$ ve $u(0) = 1$'dir. $u$'nun 0'daki türevleri $1, 1, 2, 3, 5, \dots$ Fibonacci sayılarıdır.
:::

::: solution exr:volt-oscillator
1. $q = 1$ ve $u_0 = u_1 = 0$ ile @prop:volt-from-ode önermesinin 2. maddesi gereğince, $g(t) = \int_0^t (t - s) f(s) \, ds$ olmak üzere $u(t) = g(t) - \int_0^t (t - s) u(s) \, ds$'dir.
2. $a(t) = -t$ olsun; rezolventi $r = -\sin t$'dir. Evrişim gösterimiyle $g = -a * f$'dir. Demek ki, $r = a + a * r$ olduğundan, $u = g + r * g = -(a + r * a) * f = -r * f$'dir. Bu, $\int_0^t \sin(t - s) f(s) \, ds$'dir.
:::

::: solution exr:volt-product-kernel
$k_2(t, s) = \int_s^t t x \cdot x s \, dx = t s \, \frac{t^3 - s^3}{3}$'tür. $k_n(t, s) = t s \frac{1}{(n-1)!} \big( \frac{t^3 - s^3}{3} \big)^{n-1}$ olsun. O zaman $k_{n+1}(t, s) = t s \int_s^t \frac{x^2}{(n-1)!} \big( \frac{x^3 - s^3}{3} \big)^{n-1} \, dx = t s \frac{1}{n!} \big( \frac{t^3 - s^3}{3} \big)^n$'dir, dolayısıyla formül her $n$ için geçerlidir. Toplam $r(t, s) = t s \, e^{(t^3 - s^3)/3}$'tür. Çözüm şudur:
$$ u(t) = t + t \int_0^t s^2 e^{(t^3 - s^3)/3} \, ds = t + t \, (e^{t^3/3} - 1) = t \, e^{t^3/3} . $$
:::

::: solution exr:volt-hyperbolic
*Bir diferansiyel denklemle.* $q = -1$, $f = 0$, $u_0 = 0$ ve $u_1 = 1$ ile @prop:volt-from-ode önermesinin 2. maddesi gereğince denklem $u'' = u$, $u(0) = 0$ ve $u'(0) = 1$ demektir. Demek ki $u = \sinh t$'dir.

*Yinelenmiş çekirdeklerle.* @ex:volt-resolvents örneğindeki gibi $k_n(t, s) = \frac{(t - s)^{2n-1}}{(2n-1)!}$ ve $r(t, s) = \sinh(t - s)$'dir. Demek ki $u(t) = t + \int_0^t \sinh(t - s) \, s \, ds = t + (\sinh t - t) = \sinh t$'dir.
:::

::: solution exr:volt-mittag-integers
1. $E_2(z^2) = \sum_n \frac{z^{2n}}{\Gamma(2n + 1)} = \sum_n \frac{z^{2n}}{(2n)!} = \cosh z$. $z = it$ için bu, $E_2(-t^2) = \cos t$'dir.
2. $\lambda (t - s)$ çekirdeği süreklidir. @eq:volt-beta-integral ile tümevarım gereğince $k_n(t, s) = \frac{\lambda^n (t - s)^{2n-1}}{(2n-1)!}$'dir. @thm:volt-resolvent gereğince çözüm $1 + \sum_{n \ge 1} \lambda^n \int_0^t \frac{(t - s)^{2n-1}}{(2n-1)!} \, ds = \sum_{n \ge 0} \frac{\lambda^n t^{2n}}{(2n)!} = E_2(\lambda t^2)$'dir.
3. $E_2(-t) = \cos \sqrt t$'dir, dolayısıyla sıfırlar $m = 0, 1, 2, \dots$ için $t = \pi^2 (m + \frac12)^2$'dir. İlki $\frac{\pi^2}{4} = 2.467$'dir.
:::

::: solution exr:volt-rank-one
1. $w(t, s) = \int_s^t p(x) q(x) \, dx$ olsun. O zaman $k_2(t, s) = \int_s^t p(t) q(x) p(x) q(s) \, dx = p(t) q(s) \, w(t, s)$'dir. Tümevarımla $k_n = p(t) q(s) \frac{w(t, s)^{n-1}}{(n-1)!}$'dir, çünkü $\frac{w(x, s)^n}{n!}$'in $x$'e göre türevi $p(x) q(x) \frac{w(x, s)^{n-1}}{(n-1)!}$'dir. Demek ki $r(t, s) = p(t) q(s) \, e^{w(t, s)}$'dir.
2. Burada $p(t) = \frac{1}{1 + t}$ ve $q(s) = 1 + s$'dir, dolayısıyla $r(t, s) = \frac{1 + s}{1 + t} e^{t - s}$'dir. $\int_0^t (1 + s) e^{-s} \, ds = 2 - (2 + t) e^{-t}$ olduğundan
$$ u(t) = 1 + \frac{2 e^t - 2 - t}{1 + t} = \frac{2 e^t - 1}{1 + t} . $$
Kontrol: $(1 + s) u(s) = 2 e^s - 1$'in $(0, t)$ üzerindeki integrali $2 e^t - 2 - t$'dir.
:::

::: solution exr:volt-bounded-data
1. $w$ sınırlı ve Borel ölçülebilir ise $\Delta$ üzerinde $k(t, s) w(s)$ de öyledir ve Fubini teoremi gereğince $Kw$ sınırlı ve Borel ölçülebilirdir. $|w(s)| \le C \frac{s^n}{n!}$ ise $|(Kw)(t)| \le M C \frac{t^{n+1}}{(n+1)!}$'dir. Demek ki her $n \ge 0$ için $|(K^n w)(t)| \le \frac{(Mt)^n}{n!} \sup |w|$'dir. $u = \sum_{n \ge 0} K^n g$ serisi düzgün yakınsar ve toplamı, $|u(t)| \le G e^{Mt}$ ile, Borel ölçülebilirdir. $K$'yi terim terim uygulayabiliriz, dolayısıyla $Ku = u - g$'dir. $w$ iki sınırlı çözümün farkıysa her $n$ için $w = Kw = K^n w$'dir. Sınır 0'a yakınsar, dolayısıyla $w = 0$'dır.
2. $T = 2$, $g = 1$ ve $t < 1$ için $k(t, s) = 0$, $t \ge 1$ için $k(t, s) = 1$ olsun. O zaman $[0, 1)$ üzerinde $u = 1$'dir ve $u(1) = 1 + \int_0^1 u(s) \, ds = 2$'dir.
:::

::: solution exr:volt-integro-differential
1. 0'dan $t$'ye integral alın. Fubini teoremi gereğince $\int_0^t \int_0^x e^{-(x - s)} u(s) \, ds \, dx = \int_0^t (1 - e^{-(t - s)}) u(s) \, ds$'dir. Demek ki $u(t) = 1 + \int_0^t \big( -1 + 1 - e^{-(t - s)} \big) u(s) \, ds$ ve $a(t) = -e^{-t}$'dir. $\lambda = -1$ ile @ex:volt-exponential-kernel gereğince $r(t) = -e^{-2t}$'dir. Demek ki $u(t) = 1 - \int_0^t e^{-2s} \, ds = \frac12 (1 + e^{-2t})$'dir. Öteki yönde, integral denklemi $u$'nun $C^1$'de olduğunu ve türevinin verilen denklemi verdiğini gösterir.
2. Limit $\frac12$'dir ve $\frac{1}{1 - \int_0^\infty a} = \frac{1}{1 + 1} = \frac12$'dir. @exr:volt-limit bunun genel bir kural olduğunu gösterir.
:::

::: solution exr:volt-third-derivative
1. $u \in C[0, T]$ ve $w(t) = \int_0^t \frac{(t - s)^2}{2} u(s) \, ds$ olsun. Bu, @eq:volt-beta-integral gereğince, $u$'dan 0'dan başlayan üç integral almayla elde ettiğimiz fonksiyondur. Demek ki $w \in C^3[0, T]$, $w''' = u$ ve $w(0) = w'(0) = w''(0) = 0$'dır. Tersine, $f(0) = f'(0) = f''(0) = 0$ olan bir $f \in C^3[0, T]$ fonksiyonunu $f'''$ belirler, dolayısıyla $u = f'''$ için $f = w$'dir. Doğru koşullar bunlardır ve çözüm $u = f'''$'dür.
2. $f(t) = \sin t - t$ için $f(0) = f'(0) = f''(0) = 0$'dır ve $u(t) = -\cos t$'dir. $f(t) = t^2$ için $f''(0) = 2$'dir, dolayısıyla $f$'nin her mertebeden türevi olduğu hâlde $C[0, T]$'de çözüm yoktur.
3. $u_n(t) = n \cos nt$ olsun. 0'dan başlayan üç integral alma önce $\sin nt$'yi, sonra $\frac{1 - \cos nt}{n}$'yi, sonra da $f_n(t) = \frac{t}{n} - \frac{\sin nt}{n^2}$'yi verir. Demek ki $|f_n| \le \frac{T + 1}{n}$ ve $\max |u_n| = n$'dir.
:::

::: solution exr:volt-uniform-life
1. $0 < t < 1$ için denklem $h(t) = 1 + \int_0^t h(s) \, ds$'dir, dolayısıyla $h(t) = e^t$'dir. $1 < t < 2$ için şudur:
$$ h(t) = \int_{t - 1}^t h(s) \, ds = \int_{t-1}^1 e^s \, ds + \int_1^t h(s) \, ds . $$
$[1, 2]$ üzerinde bu, sağ tarafı sürekli olan ikinci tür bir denklemdir, dolayısıyla yalnız bir integrallenebilir çözümü vardır. $e^t - t e^{t-1}$ fonksiyonu onu çözer. Birinci integral $e - e^{t-1}$'dir. $\big( (s - 1) e^{s-1} \big)' = s e^{s-1}$ olduğundan ikincisi $e^t - e - (t - 1) e^{t-1}$'dir. Toplam $e^t - t e^{t-1}$'dir.
2. Değer, 1'in sol tarafında $e$, sağ tarafında $e - 1$'dir. Demek ki $h$, 1 kadar aşağı sıçrar. Bu, $f$'nin sıçramasıdır: ilk ampul 1 anından sonra bozulamaz. Sonraki değiştirmelerin hızında sıçrama yoktur.
3. Ortalama $\mu = \frac12$'dir ve $f$ sınırlıdır ve 0'a yakınsar. @thm:volt-renewal gereğince limit 2'dir. $t = 2$'de $e^2 - 2e = 1.9525$ değeri zaten yakındır.
:::

::: solution exr:volt-erfc-lambda
1. $K$ denklemin operatörü olsun. @eq:volt-beta-integral gereğince $K^2$'nin çekirdeği $\frac{\lambda^2}{\pi} \cdot \Gamma(\frac12)^2 = \lambda^2$'dir ve $(K1)(t) = \lambda \int_0^t \frac{ds}{\sqrt{\pi (t - s)}} = 2 \lambda \sqrt{t/\pi}$'dir. Demek ki $u = 1 + K(1 + Ku)$ şunu söyler:
$$ u(t) = 1 + 2 \lambda \sqrt{\frac t\pi} + \lambda^2 \int_0^t u(s) \, ds . $$
$t > 0$ için türev alabiliriz: $u'(t) = \lambda^2 u(t) + \frac{\lambda}{\sqrt{\pi t}}$.
2. Demek ki $(e^{-\lambda^2 t} u(t))' = \frac{\lambda}{\sqrt{\pi t}} e^{-\lambda^2 t}$'dir. $u$ fonksiyonu $u(0) = 1$ ile süreklidir ve sağ taraf integrallenebilirdir. $w = \lambda \sqrt s$ ile
$$ e^{-\lambda^2 t} u(t) = 1 + \int_0^t \frac{\lambda}{\sqrt{\pi s}} e^{-\lambda^2 s} \, ds = 1 + \frac{2}{\sqrt\pi} \int_0^{\lambda \sqrt t} e^{-w^2} \, dw = \operatorname{erfc}(-\lambda \sqrt t) . $$
@thm:volt-weak-resolvent gereğince denklemin bir çözümü vardır ve çözümün bu fonksiyon olması gerektiğini göstermiş olduk.
3. $\lambda > 0$ için $\operatorname{erfc}(-\lambda \sqrt t) \to 2$'dir. Demek ki $u(t) e^{-\lambda^2 t} \to 2$'dir ve büyüme üsteldir.
:::

::: solution exr:volt-nonlinear
1. $D$ kümesi kompakttır. $M$, $D$ üzerinde $|k| \le M$ olan pozitif bir sayı olsun ve $L > 0$ olsun. $\tau = \min \big( T, \frac bM, \frac{1}{2L} \big)$ koyun. $X$, $|u - g| \le b$ olan bütün gerçek $u \in C[0, \tau]$'ların kümesi olsun. $X$, $C[0, \tau]$'da kapalıdır ve boş değildir, dolayısıyla $\max |u - v|$ uzaklığıyla tam bir metrik uzaydır. $u \in X$ için $(Nu)(t) = g(t) + \int_0^t k(t, s, u(s)) \, ds$ olsun. $s = t\sigma$ ile integral $t \int_0^1 k(t, t\sigma, u(t\sigma)) \, d\sigma$'dır ve bu, $t$'ye göre süreklidir. Ayrıca $|Nu - g| \le \tau M \le b$'dir, dolayısıyla $Nu \in X$'tir. $u, v \in X$ için $|(Nu)(t) - (Nv)(t)| \le \tau L \max |u - v| \le \frac12 \max |u - v|$'dir. @thm:cmap-banach gereğince $N$'nin $X$'te tam olarak bir sabit noktası vardır.
2. $C[0, T]$ üzerinde $\lVert u \rVert = \max_t e^{-2Lt} |u(t)|$ normunu alın. Bu norm olağan norma denktir, dolayısıyla uzay tamdır. Şimdi
$$ e^{-2Lt} |(Nu)(t) - (Nv)(t)| \le \int_0^t L \, e^{-2L(t - s)} \, e^{-2Ls} |u(s) - v(s)| \, ds \le \frac12 \lVert u - v \rVert , $$
ve @thm:cmap-banach bütün $C[0, T]$ üzerinde uygulanır.
3. Bir $u \in C[0, 1]$ çözümü, $u' = u^2$ ve $u(0) = 1$ ile $C^1[0, 1]$'dedir. Demek ki $u \ge 1$ ve $(1/u)' = -1$'dir. Bu, $\frac{1}{u(t)} = 1 - t$ verir ve $t = 1$'de bu 0'dır. Bu olanaksızdır. $x^2$ fonksiyonunun bütün $x$'ler için geçerli bir $L$ sınırı yoktur.
:::

::: solution exr:volt-small-kernel
1. $c = 0$ ile @prop:volt-convolution-resolvent önermesinin 3. maddesi $r \in L^1(0, \infty)$ olduğunu söyler. $r = a + a * r$ ve @prop:fub-convolution-l1 gereğince $\lVert r \rVert_1 \le q + q \lVert r \rVert_1$'dir. $\lVert r \rVert_1$ sonlu olduğundan $\lVert r \rVert_1 \le \frac{q}{1 - q}$'dur.
2. $u = g + r * g$'dir, dolayısıyla $|u(t)| \le \big( 1 + \lVert r \rVert_1 \big) \sup |g| \le \big( 1 + \frac{q}{1 - q} \big) \sup |g| = \frac{1}{1 - q} \sup |g|$'dir.
3. $a(t) = q e^{-t}$ olsun. @ex:volt-exponential-kernel gereğince $r(t) = q e^{(q - 1) t}$ ve $\lVert r \rVert_1 = \frac{q}{1 - q}$'dur. $g = 1$ için $u(t) = 1 + \int_0^t r(s) \, ds \to \frac{1}{1 - q}$'dur.
:::

::: solution exr:volt-mass-one
1. @chk:volt-convolution içindeki 3. soru gereğince $r \ge 0$'dır. $r$ integrallenebilirse $r = a + a * r$'nin $(0, \infty)$ üzerindeki integralini Tonelli teoremiyle alırız. Bu, $\int r = 1 + 1 \cdot \int r$ verir ve bu yanlıştır.
2. $r \ge 0$ olduğundan $u(t) = 1 + \int_0^t r(s) \, ds$ artandır. 1\. madde gereğince $\infty$'a ıraksar.
3. $c \ge 0$ için $\varphi(c) = \int_0^\infty e^{-ct} a(t) \, dt$ olsun. Baskın yakınsaklık gereğince $\varphi$ süreklidir ve $c \to \infty$ iken $\varphi(c) \to 0$'dır. $a$ hemen her yerde 0 olmadığından $\varphi$ kesin azalandır. $\varphi(0) > 1$ olduğundan $\varphi(c) = 1$ olan tam olarak bir $c > 0$ vardır. $r = a + a * r$'yi $e^{-ct}$ ile çarpın. Bu, $e^{-ct} r = e^{-ct} a + (e^{-ct} a) * (e^{-ct} r)$ verir. Demek ki $e^{-ct} r$, integrali 1 olan bir çekirdeğin, yani $e^{-ct} a$'nın rezolventidir. 1\. madde gereğince integrallenebilir değildir.
:::

::: solution exr:volt-mittag-positive
1. $a(t) = -\frac{t^{\beta-1}}{\Gamma(\beta)}$ olsun. Gerçek $z > 0$ için $\hat a(z) = -z^{-\beta}$'dır. $c > 0$ ile $e^{-ct} a$ fonksiyonlarına uygulanan @lem:volt-half-plane gereğince iki taraf da $\operatorname{Re} z > 0$ için holomorftur. Demek ki @thm:cif-identity gereğince orada eşittirler. $c > 1$ için $\int_0^\infty e^{-ct} |a| \, dt = c^{-\beta} < 1$'dir ve @prop:volt-convolution-resolvent, $\operatorname{Re} z > 1$ için $\hat r = \hat a / (1 - \hat a)$ verir. @prop:volt-mittag-leffler gereğince $F = 1 + 1 * r$'dir. Demek ki
$$ \hat F(z) = \frac1z \big( 1 + \hat r(z) \big) = \frac{1}{z (1 - \hat a(z))} = \frac{1}{z (1 + z^{-\beta})} = \Phi(z) . $$
2. Yarıklı düzlemdeki $\zeta$ için $\zeta^\beta$'nın argümanı $(-\pi\beta, \pi\beta)$'dadır, dolayısıyla $\zeta^\beta \ne -1$'dir ve $\Phi$ holomorftur. Yarığın her iki yanında $\Phi$ yarığa sürekli olarak genişler. $z > 0$ olsun. $|\zeta| = R$ çemberini yarığın alt yanından üst yanına bir kez dolaşan ve sonra üst yan boyunca $-\varepsilon$'a giden konturu alın. Kontur $|\zeta| = \varepsilon$ çemberini negatif yönde dolaşır ve alt yan boyunca geri döner. Küçük $\varepsilon$ ve büyük $R$ için Cauchy formülü, $\Phi(z)$'nin, $\frac{\Phi(\zeta)}{\zeta - z}$'nin integralinin $\frac{1}{2\pi i}$ katı olduğunu söyler. Bunu görmek için iki yanı önce, $\Phi$'nin holomorf olduğu, açıları $\pm(\pi - \delta)$ olan ışınlar üzerinde alın ve $\delta \to 0$ olsun. Büyük çember üzerinde $|\Phi(\zeta)| \le \frac{R^{\beta - 1}}{R^\beta - 1}$'dir ve integralin bu parçası 0'a yakınsar. Küçük çember üzerinde integrali alınan fonksiyon en çok $\varepsilon^{\beta - 1}$'in bir sabit katıdır ve uzunluk $2\pi\varepsilon$'dur. Demek ki bu parça da 0'a yakınsar.

   $x > 0$ için $\Phi_\pm(x)$, $\Phi$'nin $-x = x e^{\pm i\pi}$'deki değerleri olsun. Yarığın iki yanı $\Phi(z) = -\frac{1}{2\pi i} \int_0^\infty \frac{\Phi_+(x) - \Phi_-(x)}{x + z} \, dx$ verir. Burada
$$ \Phi_+(x) = \frac{-x^{\beta-1} e^{i\pi\beta}}{1 + x^\beta e^{i\pi\beta}} = \frac{-x^{\beta - 1} (e^{i\pi\beta} + x^\beta)}{|1 + x^\beta e^{i\pi\beta}|^2} , \qquad \Phi_- = \overline{\Phi_+} . $$
   Demek ki $\Phi_+ - \Phi_- = 2i \operatorname{Im} \Phi_+ = -2i \, \frac{x^{\beta-1} \sin \pi\beta}{x^{2\beta} + 2 x^\beta \cos \pi\beta + 1}$'dir. Bu, formüldür.
3. $\varrho(x) = \frac{\sin \pi\beta}{\pi} \cdot \frac{x^{\beta - 1}}{x^{2\beta} + 2 x^\beta \cos \pi\beta + 1}$ olsun. Payda $|1 + x^\beta e^{i\pi\beta}|^2 > 0$'dır. $\varrho$ fonksiyonu 0 yakınında $x^{\beta - 1}$ gibi, büyük $x$ için ise $x^{-\beta - 1}$ gibidir. Demek ki $\varrho > 0$ integrallenebilirdir. $w(t) = \int_0^\infty e^{-xt} \varrho(x) \, dx$ fonksiyonu $t \ge 0$ için sınırlı ve süreklidir. Tonelli teoremi ve 2. madde gereğince $z > 0$ için $\hat w(z) = \int_0^\infty \frac{\varrho(x)}{x + z} \, dx = \Phi(z)$'dir. Demek ki gerçek $z > 1$ için, sonra @thm:cif-identity gereğince $\operatorname{Re} z > 1$ için $\hat w = \hat F$'dir. Dönüşüm fonksiyonu belirler, dolayısıyla hemen her yerde $F = w$'dir. İkisi de süreklidir, dolayısıyla $(0, \infty)$ üzerinde $F = w$'dir. Bu, @eq:volt-mittag-integral eşitliğidir. İntegrali alınan fonksiyon pozitiftir, $t$'ye göre azalır ve baskın yakınsaklık gereğince $t \to \infty$ iken $w(t) \to 0$'dır. $E_\beta(-t) = F(t^{1/\beta})$ olduğundan iddialar çıkar.
:::

::: solution exr:volt-limit
1. @thm:volt-paley-wiener gereğince $r \in L^1(0, \infty)$ ve $\int_0^\infty r = \hat r(0) = \frac{\hat a(0)}{1 - \hat a(0)}$'dır. $g = g_\infty + g_0$ yazın. O zaman $g_0$ sınırlıdır ve 0'a yakınsar ve
$$ g(t) + (r * g)(t) = g_\infty \Big( 1 + \int_0^t r(s) \, ds \Big) + g_0(t) + (r * g_0)(t) . $$
@cor:volt-bounded gereğince son iki terim 0'a yakınsar. İlki $g_\infty (1 + \hat r(0)) = \frac{g_\infty}{1 - \hat a(0)}$'a yakınsar ve $\hat a(0) = \int_0^\infty a(t) \, dt$'dir.
2. $V$, $[0, \infty)$ üzerindeki bütün sınırlı sürekli $g$ fonksiyonlarının, $\sup |g|$ normuyla, Banach uzayı olsun. $t > 0$ için $T_t g = (r * g)(t) = \int_0^t r(s) g(t - s) \, ds$ olsun. Bu, sınırlı bir doğrusal $V \to \mathbb{C}$ dönüşümüdür. $\lVert T_t \rVert = \int_0^t |r(s)| \, ds$ olduğunu gösterelim. $\le$ sınırı açıktır. Öteki için, $(0, t)$ üzerinde $r(s) \ne 0$ olan yerde $\sigma(s) = \overline{r(s)} / |r(s)|$, başka yerde $\sigma(s) = 0$ olsun. @thm:lsp-dense gereğince $L^1(\mathbb{R})$'de $\sigma$'ya yakınsayan sürekli $c_n$ fonksiyonları vardır. Bir alt dizi hemen her yerde yakınsar. $c_n$'nin yerine $c_n / \max(1, |c_n|)$ koyun. O zaman $|c_n| \le 1$'dir ve $|\sigma| \le 1$ olduğundan alt dizi yine hemen her yerde $\sigma$'ya yakınsar. $x \ge 0$ için $g_n(x) = c_n(t - x)$ olsun. O zaman $|g_n| \le 1$'dir ve $T_t g_n = \int_0^t r(s) c_n(s) \, ds$, baskın yakınsaklık gereğince alt dizi boyunca $\int_0^t |r|$'ye yakınsar.

   $g \in V$ için çözüm $u = g + r * g$'dir. Bu çözüm süreklidir ve hipotez gereğince sınırlıdır. Demek ki her $g \in V$ için $\sup_t |T_t g| < \infty$'dur. @thm:baire-uniform-boundedness gereğince $\sup_t \lVert T_t \rVert < \infty$'dur. Demek ki $\int_0^\infty |r| < \infty$'dur ve @thm:volt-paley-wiener @eq:volt-pw-condition koşulunu verir.
:::

::: solution exr:volt-normal-life
1. Normal dağılımın pozitif bir sayı verme olasılığı $\frac12 \operatorname{erfc} \big( -\frac{2}{\sigma \sqrt2} \big)$'dir ve $c \sigma \sqrt{2\pi}$ bunun çarpmaya göre tersidir. Bu, $\sigma = \frac12$ için $1.000032$, $\sigma = 1$ için $1.023280$'dir. $\int_0^\infty (t - 2) f(t) \, dt = c \sigma^2 e^{-2/\sigma^2}$ olduğundan ortalamalar $\mu = 2.000067$ ve $\mu = 2.055248$'dir.
2. `examples/N24/volterra` içindeki `RenewalDensity` fonksiyonu şu değerleri verir. $0.01$ ve $0.005$ adımları aynı dört basamağı verir.

| $t$ | 1 | 2 | 3 | 4 | 6 | 8 | 10 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h$, $\sigma = \frac12$ | 0.1080 | 0.8082 | 0.3167 | 0.5966 | 0.5256 | 0.5046 | 0.4998 | 0.5000 |
| $h$, $\sigma = 1$ | 0.2643 | 0.5071 | 0.5101 | 0.4737 | 0.4878 | 0.4867 | 0.4865 | 0.4866 |

3. $\frac1\mu$ sayıları $0.49998$ ve $0.48656$'dır ve $t = 20$'deki değerler onlarla dört basamağa kadar uyuşur. $\sigma = 1$ için hız önce yerine oturur. $n$ numaralı değiştirmenin zamanının standart sapması yaklaşık $\sigma \sqrt n$'dir. Daha büyük $\sigma$ için farklı değiştirmelerin zamanları daha erken örtüşür ve dalgalar kaybolur.
:::

::: solution exr:volt-lean
Sınırların toplamı $M \sum_n \frac{(MT)^n}{n!} = M e^{MT}$'dir. Mathlib'de üstel seri `NormedSpace.expSeries_div_hasSum_exp`'tir. Karşılaştırma testi `Summable.of_norm_bounded`'dır ve `tsum_of_norm_bounded` toplam için sınırı verir.

```lean
import Mathlib.Analysis.SpecialFunctions.Exponential

open Nat

theorem resolvent_series (a : ℕ → ℝ) (M T : ℝ)
    (h : ∀ n : ℕ, |a n| ≤ M ^ (n + 1) * T ^ n / n !) :
    Summable a ∧ |∑' n, a n| ≤ M * Real.exp (M * T) := by
  have hs : HasSum (fun n : ℕ => M ^ (n + 1) * T ^ n / n !)
      (M * Real.exp (M * T)) := by
    have h1 := (NormedSpace.expSeries_div_hasSum_exp (M * T)).mul_left M
    rw [← Real.exp_eq_exp_ℝ] at h1
    refine h1.congr_fun ?_
    intro n
    ring
  have hb : ∀ n, ‖a n‖ ≤ M ^ (n + 1) * T ^ n / n ! := h
  exact ⟨.of_norm_bounded hs.summable hb, tsum_of_norm_bounded hs hb⟩
```
:::
