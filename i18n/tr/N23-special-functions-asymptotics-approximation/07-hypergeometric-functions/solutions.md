---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/solutions.md
source_hash: "caf4f84a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hygf-opening
1. Burada $k^2 = \sin^2 30^\circ = \frac14$ ve $1 + \frac{1}{16} + \frac{9}{1024} = 1.071289$'dur. Değer $1.073182$'dir.
2. Oran $\frac{2n + 1}{2n + 3} z = \frac{(n + 1/2)(n + 1)}{(n + 3/2)(n + 1)} z$'dir. Demek ki $a = \frac12$, $b = 1$, $c = \frac32$'dir.
3. Üç parametreli biçimde değildir. Oran $\frac{n^2 + 1}{(n + 1)^2 + 1} z = \frac{(n + i)(n - i)(n + 1)}{(n + 1 + i)(n + 1 - i)(n + 1)} z$'dir. Üstte üç çarpanı, altta ise $n + 1$'in yanında iki çarpanı vardır. Demek ki seri, @def:hygf-general gösterimiyle ${}_3F_2(i, -i, 1; 1 + i, 1 - i; z)$'dir.
:::

::: answer chk:hygf-series
1. $\frac{\Gamma(4) \Gamma(1)}{\Gamma(2) \Gamma(3)} = \frac{6}{2} = 3$.
2. $\operatorname{Re} c > 3$ için. @eq:hygf-coefficient-size gereğince terimlerin büyüklüğü, $|z| = 1$ çemberinin tamamında $n^{2 - \operatorname{Re} c}$'dir.
3. @eq:hygf-raise-b onu $F(a, \frac12; 2; z)$ ve $F(a + 1, \frac12; 3; z)$ ile yazar. İkisi için de $\operatorname{Re} c > \operatorname{Re} b > 0$'dır.
:::

::: answer chk:hygf-transformations
1. İlk terim $1$, oran $\frac{(k - 10)(k - 5)}{(k + 1)(k + 1)}$'dir. Demek ki toplam $F(-5, -10; 1; 1) = \frac{(11)_5}{5!} = 3003 = \binom{15}{5}$'tir.
2. Burada $c - a - b = -\frac32$'dir. Kuvvet $(1 - x)^{-3/2}$, çarpan $\frac{\Gamma(1/2) \Gamma(3/2)}{\Gamma(1)^2} = \frac\pi2$'dir.
3. $\ln 2 = F(1, 1; 2; -1) = \frac12 F(1, 1; 2; \frac12) = \sum_{n \ge 0} \frac{1}{(n + 1) \, 2^{n+1}}$.
:::

::: answer chk:hygf-ode
1. $z (1 - z) w'' + (1 - 2z) w' - \frac14 w = 0$. 0'daki iki üs de 0'dır. Demek ki $F$ bir çözümdür, bir çarpan farkıyla tek holomorf çözümdür ve ikinci çözüm $\ln z$ içerir.
2. Katsayı $\frac{ab}{c} \big( (b - a) + (a + 1) - (b + 1) \big) = 0$'dır.
3. $F(1, \frac12; \frac12; z) = \frac{1}{1 - z}$ ve $z^{1/2} F(\frac32, 1; \frac32; z) = \frac{\sqrt z}{1 - z}$.
:::

::: answer chk:hygf-connection
1. $\frac\pi2 \cdot \frac{\Gamma(1) \Gamma(1)}{\Gamma(3/2) \Gamma(1/2)} = 1$ ve bu $\int_0^{\pi/2} \cos \varphi \, d\varphi$'dir. Teorem uygulanmaz, çünkü $c - a - b = 1$ bir tam sayıdır.
2. @eq:hygf-connection-infinity gereğince daha küçük parametre $\frac13$, baş terim $\frac{\Gamma(2) \Gamma(2/3)}{\Gamma(1) \Gamma(5/3)} \, x^{-1/3} = \frac32 \, x^{-1/3}$'ü verir.
3. Sabit $-(2 \psi(1) + 2 \gamma) = 0$'dır. Kapalı biçim $-\frac{\ln(1 - x)}{x} + \ln(1 - x) = -\frac{(1 - x) \ln(1 - x)}{x} \to 0$ verir.
:::

::: answer chk:hygf-quadratic
1. $0.8$ modülü için tümleyen modül $0.6$'dır ve $k = \frac{1 - 0.6}{1 + 0.6} = \frac14$'tür. Demek ki $K(0.8) = \frac54 \, K(\frac14)$'tür.
2. Sol taraf, $x = 4z - 8z^2 + \cdots$ ile $1 + \frac x2 + \frac{x^2}{3} + \cdots$'dür, dolayısıyla katsayıları $2$ ve $-4 + \frac{16}{3} = \frac43$'tür. Sağ taraf $(1 + 2z + z^2)(1 + \frac{z^2}{3} + \cdots)$'dür ve katsayıları aynıdır.
3. $1 + 2 e^{-\pi} + 2 e^{-4\pi} = 1.086434811$. Kalan $2 e^{-9\pi} + \cdots \approx 1.1 \cdot 10^{-12}$'dir.
:::

::: answer chk:hygf-confluent
1. $\operatorname{erf} x = \frac{2x}{\sqrt\pi} \, e^{-x^2} M(1, \frac32, x^2) = \frac{2x}{\sqrt\pi} \, e^{-x^2} \big( 1 + \frac{2x^2}{3} + \frac{4x^4}{15} + \cdots \big)$.
2. $M(2, 5, -x) = e^{-x} M(3, 5, x)$'tir, dolayısıyla baş terim $\frac{\Gamma(5)}{\Gamma(3)} \, x^{-2} = \frac{12}{x^2}$'dir.
3. $a - c + 1$, $\{0, -1, -2, \dots\}$ içindeyse sona erer. O zaman $(1 + t)^{c - a - 1}$ bir polinomdur ve @eq:hygf-kummer-u içindeki integral, gama integrallerinin sonlu bir toplamıdır. $a - c + 1 = 0$ için $U = z^{-a}$'dır.
:::

::: answer chk:hygf-barnes
1. $0 < \delta < 2$ için. Birinci kümenin kutupları $-2, -3, \dots$'dir. Metin $\delta < 1$ alır.
2. Yol, 0'ın solunda düşey bir doğrudur. $\Gamma(-s) \, x^s$'nin $n$'deki rezidüsü $-\frac{(-x)^n}{n!}$'dir. Yolu sağa kaydırırız ve kutuplar yolun sağında olduğundan eksi işareti yok olur.
3. @eq:hygf-barnes-lemma içinde $a = c = 1$ ve $b = d = 2$ olsun. İntegral $2 \pi \, \frac{\Gamma(2) \Gamma(3)^2 \Gamma(4)}{\Gamma(6)} = 2 \pi \cdot \frac{24}{120} = \frac{2\pi}{5}$'tir.
:::

::: answer chk:hygf-saalschutz
1. $n = k + 1$ ile ilk terim 1, oran $\frac{(k + 1)^2}{(k + 2)^2} = \frac{(k + 1)^3}{(k + 2)^2 (k + 1)}$'dir. Demek ki toplam ${}_3F_2(1, 1, 1; 2, 2; 1)$'dir.
2. $z = -4$ için $\frac{1}{1 - z} = 0.2$'yi alır. $z = 2 + i$ için mutlak değeri $0.447$ olan $\frac1z$'yi alır. $z = 0.9 + 0.1i$ için mutlak değeri $0.141$ olan $1 - z$'yi alır.
3. Sabit $k$ için $\frac{(-n)_k}{(1 + a + b - c - n)_k} \to 1$'dir. $\frac{(x)_n}{(y)_n} \sim \frac{\Gamma(y)}{\Gamma(x)} n^{x - y}$ gereğince sağ taraf $\frac{\Gamma(c) \Gamma(c - a - b)}{\Gamma(c - a) \Gamma(c - b)}$'ye yakınsar ve bu, Gauss'un değeridir. Bir ispat için ayrıca limit ile toplamın yer değiştirebileceğini göstermek gerekir.
:::

::: answer chk:hygf-link-q-vandermonde
1. Sol taraf $\binom31_q = 1 + q + q^2$'dir. Sağda $j = 0$ terimi $\binom11_q = 1$, $j = 1$ terimi $q \binom21_q = q (1 + q)$'dur.
2. $\binom31_2 = 1 + 2 + 4 = 7$.
:::

## Çözümler

::: solution exr:hygf-arctan
1. Seri $\frac12 \operatorname{Log} \frac{1 + z}{1 - z} = z \sum \frac{z^{2n}}{2n + 1}$'dir. İki terimin oranı $\frac{2n + 1}{2n + 3} z^2 = \frac{(n + 1/2)(n + 1)}{(n + 3/2)(n + 1)} z^2$'dir. $z$ yerine $ix$ ile seri $i \sum \frac{(-1)^n x^{2n+1}}{2n + 1} = i \arctan x$ olur. Demek ki $|x| < 1$ için $\arctan x = x \, F(\frac12, 1; \frac32; -x^2)$'dir ve özdeşlik teoremi gereğince bu bütün gerçek $x$'ler için doğrudur.
2. $z = \frac13$ için $\frac{1 + z}{1 - z} = 2$'dir. Demek ki $\ln 2 \approx \frac23 \big( 1 + \frac{1}{27} + \frac{1}{405} + \frac{1}{5103} \big) = 0.6931348$'dir. Hata $-1.2 \cdot 10^{-5}$'tir.
3. @eq:hygf-pfaff dönüşümünü $F(1, \frac12; \frac32; -x^2)$ için kullanırız. Yeni değişken $\frac{-x^2}{-x^2 - 1} = \frac{x^2}{1 + x^2}$'dir, dolayısıyla $\arctan x = \frac{x}{1 + x^2} F(1, 1; \frac32; \frac{x^2}{1 + x^2})$'dir. Katsayılar $\frac{n!}{(3/2)_n}$'dir; burada $(\frac32)_n = \frac{3 \cdot 5 \cdots (2n + 1)}{2^n} = \frac{(2n + 1)!}{4^n \, n!}$'dir. $x = \frac12$ için bu $0.4 \big( 1 + \frac23 \cdot 0.2 + \frac{8}{15} \cdot 0.04 + \frac{16}{35} \cdot 0.008 \big) = 0.463330$'dur ve değer $0.463648$'dir.
:::

::: solution exr:hygf-derivative
1. $|z| < 1$ için her terimin türevini alırız. Türevde $z^m$'nin katsayısı $\frac{(a)_{m+1} (b)_{m+1}}{(c)_{m+1} \, m!}$'dir ve $(a)_{m+1} = a \, (a + 1)_m$'dir. Bu, formülü verir ve özdeşlik teoremi onu genişletir. $n$ adımdan sonra $F^{(n)}(a, b; c; z) = \frac{(a)_n (b)_n}{(c)_n} F(a + n, b + n; c + n; z)$'dir.
2. $\frac{dK}{dk} = \frac\pi2 \cdot \frac14 \cdot 2k \, F(\frac32, \frac32; 2; k^2) = \frac{\pi k}{4} F(\frac32, \frac32; 2; k^2)$.
:::

::: solution exr:hygf-erf
1. $\int_0^x e^{-t^2} \, dt = \sum \frac{(-1)^n x^{2n+1}}{n! \, (2n + 1)}$ ve $\frac{(1/2)_n}{(3/2)_n} = \frac{1/2}{n + 1/2} = \frac{1}{2n + 1}$'dir.
2. Aynı yolla integral $x \, M(\frac12, \frac32, x^2)$'dir. @eq:hygf-m-asymptotic gereğince $x \cdot \frac{\Gamma(3/2)}{\Gamma(1/2)} \, e^{x^2} (x^2)^{-1} = \frac{e^{x^2}}{2x}$ gibi davranır.
:::

::: solution exr:hygf-incomplete
1. $t^{a-1} e^{-t}$'nin serisinin terim terim integralini alırız: $\gamma(a, x) = \sum \frac{(-1)^n x^{a+n}}{n! \, (a + n)}$ ve $\frac{(a)_n}{(a + 1)_n} = \frac{a}{a + n}$'dir. İkinci biçim Kummer dönüşümüdür.
2. $\Gamma(a, x) = \int_x^\infty s^{a-1} e^{-s} \, ds$ içinde $s = x (1 + t)$ olsun. Bu, $x^a e^{-x} \int_0^\infty e^{-xt} (1 + t)^{a-1} \, dt = x^a e^{-x} \, U(1, a + 1, x)$ verir. @eq:hygf-u-asymptotic gereğince
$$ \Gamma(a, x) \sim x^{a-1} e^{-x} \sum_{n=0}^{\infty} (1 - a)_n (-x)^{-n} = x^{a-1} e^{-x} \Big( 1 + \frac{a - 1}{x} + \frac{(a - 1)(a - 2)}{x^2} + \cdots \Big) . $$
:::

::: solution exr:hygf-legendre-poly
1. $t = \frac{1 - x}{2}$ ve $P_n(x) = w(t)$ olsun. O zaman $1 - x^2 = 4t (1 - t)$, $P_n' = -\frac12 w'$ ve $P_n'' = \frac14 w''$'dür. $\lambda = n (n + 1)$ ile @eq:frob-legendre Legendre denklemi $t (1 - t) w'' + (1 - 2t) w' + n (n + 1) w = 0$ olur. Bu, $a = -n$, $b = n + 1$, $c = 1$ için @eq:hygf-ode denklemidir. @prop:hygf-ode gereğince $w$, $F(-n, n + 1; 1; t)$'nin bir katıdır ve $P_n(1) = 1$ olduğundan $t = 0$'da ikisi de 1'dir.
2. $P_n(-1) = F(-n, n + 1; 1; 1) = \frac{(-n)_n}{(1)_n} = (-1)^n$.
3. $x > -1$ için @eq:hygf-pfaff dönüşümünü $1 - t = \frac{1 + x}{2}$ ve $\frac{t}{t - 1} = \frac{x - 1}{x + 1}$ ile kullanırız:
$$ P_n(x) = \Big( \frac{1 + x}{2} \Big)^n F \Big( -n, -n; 1; \frac{x - 1}{x + 1} \Big) = \Big( \frac{1 + x}{2} \Big)^n \sum_{k=0}^{n} \binom nk^2 \Big( \frac{x - 1}{x + 1} \Big)^k . $$
İddianın iki tarafı da polinomdur, dolayısıyla bütün $x$'ler için geçerlidir.
:::

::: solution exr:hygf-hermite
$y = H_{2n}$ polinomu $y'' - 2xy' + 4ny = 0$'ı sağlar (@exr:frob-hermite-recurrence) ve çift fonksiyondur. Demek ki $u = x^2$ ve bir $w$ polinomu ile $y = w(u)$'dur. $y' = 2x w'$ ve $y'' = 2w' + 4u w''$'den $u w'' + (\frac12 - u) w' + n w = 0$ elde ederiz. Bu, $a = -n$, $c = \frac12$ ile @eq:hygf-kummer-equation denklemidir. $(k + 1)(k + c) u_{k+1} = (k + a) u_k$ indirgeme bağıntısı, 0'da holomorf olan her çözümün $M(-n, \frac12, u)$'nun bir katı olduğunu gösterir. Çarpan $H_{2n}(0)$'dır. Bu, $e^{-x^2}$'nin 0'daki $2n$. mertebeden türevidir, dolayısıyla $(2n)!$ çarpı $x^{2n}$'nin $\frac{(-1)^n}{n!}$ katsayısıdır.

$H_{2n+1}$ polinomu tek fonksiyondur, dolayısıyla $x \, w(x^2)$'dir. $y'' - 2xy' + (4n + 2) y = 0$ denklemi $u w'' + (\frac32 - u) w' + n w = 0$ olur. Demek ki $w = w(0) \, M(-n, \frac32, u)$ ve $w(0) = H_{2n+1}'(0)$'dır. $g$, $e^{-x^2}$'nin $2n + 1$. mertebeden türevi olmak üzere $H_{2n+1} = -e^{x^2} g$'dir ve $g(0) = 0$'dır. Demek ki
$$ H_{2n+1}'(0) = -g'(0) = -\frac{(-1)^{n+1} (2n + 2)!}{(n + 1)!} = (-1)^n \, \frac{2 (2n + 1)!}{n!} . $$
:::

::: solution exr:hygf-powers
1. $z = \sinh t$, $s = -\sinh^2 t$ ve $y(t) = F(a, -a; \frac12; s)$ olsun. O zaman $(\frac{ds}{dt})^2 = 4 \sinh^2 t \cosh^2 t = -4s (1 - s)$ ve $\frac{d^2 s}{dt^2} = -2 (\cosh^2 t + \sinh^2 t) = -2 (1 - 2s)$'dir. Demek ki
$$ y'' = -4 \Big( s (1 - s) F'' + \big( \tfrac12 - s \big) F' \Big) = -4 \cdot (-a^2) \, F = 4a^2 y , $$
Burada $a + b + 1 = 1$ ile @eq:hygf-ode denklemini kullandık. Ayrıca $y(0) = 1$ ve $y'(0) = 0$'dır. Demek ki $y = \cosh 2at = \frac12 (e^{2at} + e^{-2at})$ ve $e^{\pm t} = \sqrt{1 + z^2} \pm z$'dir.
2. $s = \sin^2 \varphi$ ile aynı hesap $y'' = 4ab \, y = -4a^2 y$ verir, dolayısıyla $y = \cos 2a\varphi$'dir. $|\varphi| < \frac\pi2$ için $s$ değişkeni $[0, 1)$ içindedir.
3. $\sin^2 \frac\varphi2 = \frac{1 - \cos \varphi}{2}$ ile, $a = n$ alır ve $\varphi$ yerine $\frac\varphi2$ koyarız. Bu, formülü $|\varphi| < \pi$ için ispatlar. $F$ burada bir polinom olduğundan iki taraf da $\varphi \in \mathbb{C}$'nin holomorf fonksiyonlarıdır. Demek ki formül bütün $\varphi$'ler için geçerlidir. $n = 3$ için polinom, $s = \frac{1 - x}{2}$ ile $1 - 18s + 48s^2 - 32s^3$'tür ve bu, $x = \cos \varphi$ için $4x^3 - 3x$'tir.
:::

::: solution exr:hygf-ellipse
1. @sec:hygf-opening kısmındaki gibi, binom serisi $\sqrt{1 - k^2 \sin^2 \varphi} = \sum \frac{(-1/2)_n}{n!} k^{2n} \sin^{2n} \varphi$ verir. $\sin^{2n} \varphi$'nin integrali $\frac\pi2 \cdot \frac{(1/2)_n}{n!}$'dir. Demek ki $E(k) = \frac\pi2 F(-\frac12, \frac12; 1; k^2)$'dir.
2. @thm:hygf-quadratic teoremini $a = -\frac12$, $b = \frac12$ ve $z = h$ ile kullanırız. $1 + h = \frac{2\alpha}{\alpha + \beta}$'dır ve
$$ \frac{4h}{(1 + h)^2} = \frac{4 (\alpha - \beta)}{\alpha + \beta} \cdot \frac{(\alpha + \beta)^2}{4 \alpha^2} = \frac{\alpha^2 - \beta^2}{\alpha^2} = e^2 . $$
Demek ki $F(-\frac12, \frac12; 1; e^2) = (1 + h)^{-1} F(-\frac12, -\frac12; 1; h^2)$ ve $\frac{2 \pi \alpha}{1 + h} = \pi (\alpha + \beta)$'dır.
3. Burada $h^2 = \frac19$ ve $3 \pi \big( 1 + \frac14 \cdot \frac19 + \frac{1}{64} \cdot \frac{1}{81} + \frac{1}{256} \cdot \frac{1}{729} \big) = 9.6884459$'dur. Değer $9.6884482$'dir. $\beta \to 0$ için $h \to 1$'dir. @thm:hygf-gauss gereğince fonksiyon 1'de süreklidir ve oradaki değeri @ex:hygf-gauss-values içindeki $\frac4\pi$'dir. Demek ki uzunluk $\pi \alpha \cdot \frac4\pi = 4\alpha$'ya yakınsar. Elips, iki kez geçilen, uzunluğu $2\alpha$ olan bir doğru parçasına dönüşür.
:::

::: solution exr:hygf-kummer-sum
$c = a - b + 1$ olsun.

1. Değeri $F(b, a; c; -1)$ olarak yazarız. O zaman $c - a = 1 - b$'dir ve Euler integrali yakınsar. $u = t^2$ ile integral şudur:
$$ \frac{\Gamma(c)}{\Gamma(a) \Gamma(1 - b)} \int_0^1 t^{a-1} (1 - t^2)^{-b} \, dt = \frac{\Gamma(c)}{\Gamma(a) \Gamma(1 - b)} \cdot \frac12 \cdot \frac{\Gamma(\frac a2) \, \Gamma(1 - b)}{\Gamma(\frac a2 - b + 1)} . $$
Şimdi $\frac12 \Gamma(\frac a2) = \frac1a \Gamma(\frac a2 + 1)$ ve $a \Gamma(a) = \Gamma(a + 1)$'dir.
2. İkileme formülü (@thm:gz-duplication) $\Gamma(a + 1) = \frac{2^a}{\sqrt\pi} \, \Gamma(\frac{a+1}{2}) \, \Gamma(\frac a2 + 1)$ olduğunu söyler. Demek ki madde 1'in sonucu @eq:hygf-kummer-sum biçimindedir. Önce $\operatorname{Re} a > 0$ olan $a$'yı sabit tutarız. @thm:hygf-continuation teoreminin 2. maddesi gereğince iki taraf da $a + 1, a + 2, \dots$ çıkarılmış düzlemde $b$'ye göre holomorftur. $\operatorname{Re} b < 1$ için uyuşurlar, dolayısıyla bütün bu $b$'ler için uyuşurlar. Sonra $b$'yi sabit tutarız. İki taraf da $b - 1, b - 2, \dots$ çıkarılmış düzlemde $a$'ya göre holomorftur ve $\operatorname{Re} a > 0$ için uyuşur.
3. Toplam $F(-n, -n; 1; -1) = \frac{\sqrt\pi \; 2^n}{\Gamma(\frac{1 - n}{2}) \, \Gamma(\frac n2 + 1)}$'dir. $n$ tek sayı ise bu 0'dır. $n = 2m$ için yansıma formülü $\Gamma(\frac12 - m) = \frac{(-1)^m \pi}{\Gamma(m + 1/2)}$ verir ve toplam $(-1)^m \, \frac{4^m (1/2)_m}{m!} = (-1)^m \binom{2m}{m}$'dir.
:::

::: solution exr:hygf-gauss-second
1. $c = \frac{a + b + 1}{2}$ ve $b' = c - b = \frac{a - b + 1}{2}$ olsun. $z = \frac12$'de @eq:hygf-pfaff içindeki değişken $\frac{z}{z - 1} = -1$'dir, dolayısıyla $F(a, b; c; \frac12) = 2^a F(a, b'; c; -1)$'dir. $a - b' + 1 = c$'dir, dolayısıyla $b$ yerine $b'$ ile @eq:hygf-kummer-sum uygulanır. $\frac a2 - b' + 1 = \frac{b + 1}{2}$ olduğundan bu, iddiadır.
2. $K(\frac{1}{\sqrt2}) = \frac\pi2 F(\frac12, \frac12; 1; \frac12) = \frac{\pi^{3/2}}{2 \, \Gamma(3/4)^2} = 1.8540746773$.
:::

::: solution exr:hygf-binomial
$m \ge r$ olsun. İlk terim $\binom mr$, iki terimin oranı $\frac{(k - n)(k + m + 1)}{(k + 1)(k + m - r + 1)}$'dir. @eq:hygf-vandermonde gereğince toplam şudur:
$$ \binom mr F(-n, m + 1; m - r + 1; 1) = \binom mr \, \frac{(-r)_n}{(m - r + 1)_n} . $$
$n > r$ için 0'dır. $n \le r$ için $(-r)_n = \frac{(-1)^n r!}{(r - n)!}$ ve $(m - r + 1)_n = \frac{(m - r + n)!}{(m - r)!}$'dir ve toplam $\frac{(-1)^n m!}{(r - n)! \, (m - r + n)!} = (-1)^n \binom{m}{r - n}$'dir.

$m < r$ için oran kullanılamaz, çünkü bazı terimler 0'dır. Ama $\binom{m + k}{r}$ ve $\binom{m}{r - n}$, $m$'nin polinomlarıdır. Sabit $n$ ve $r$ için iki taraf da $m$'nin, bütün $m \ge r$ için uyuşan polinomlarıdır, dolayısıyla bütün $m$'ler için uyuşurlar.
:::

::: solution exr:hygf-wronskian
1. @lem:gmfn-parameter gereğince integral işareti altında türev alabiliriz: $U'(a, c, z) = -\frac{1}{\Gamma(a)} \int_0^\infty e^{-zt} t^a (1 + t)^{c-a-1} \, dt = -\frac{\Gamma(a + 1)}{\Gamma(a)} U(a + 1, c + 1, z)$. Seriden $M' = \frac ac M(a + 1, c + 1, z)$ çıkar.
2. $W = MU' - M'U$ olsun. O zaman @eq:hygf-kummer-equation gereğince $z W' = M \cdot zU'' - zM'' \cdot U = (z - c) W$'dir. Demek ki $W = C z^{-c} e^z$'dir. $x \to \infty$ iken @thm:hygf-confluent-asymptotic şunu verir:
$$ M' U \sim \frac ac \cdot \frac{\Gamma(c + 1)}{\Gamma(a + 1)} \, e^x x^{a-c} \cdot x^{-a} = \frac{\Gamma(c)}{\Gamma(a)} \, e^x x^{-c} , \qquad M U' \sim -\frac{\Gamma(c)}{\Gamma(a)} \, a \, e^x x^{-c-1} . $$
Demek ki $C = -\frac{\Gamma(c)}{\Gamma(a)}$'dır.
3. Wronskiyen 0 değildir, dolayısıyla $(0, \infty)$ üzerinde $w = \alpha M + \beta U$'dur. $e^{-x} x^{c-a}$ ile çarpar ve $x \to \infty$ yaparız. $U$'lu terim 0'a, $M$'li terim $\alpha \frac{\Gamma(c)}{\Gamma(a)}$'ya yakınsar. Demek ki $\alpha = 0$'dır.
:::

::: solution exr:hygf-legendre-relation
$k$'deki değerler için $K, E$, $k'$'deki değerler için $K', E'$ yazarız. Burada üs işareti bir türev değildir.

1. İntegral işareti altında türev almak şunu verir:
$$ \frac{dE}{dk} = -\int_0^{\pi/2} \frac{k \sin^2 \varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} \, d\varphi = \frac1k \int_0^{\pi/2} \frac{(1 - k^2 \sin^2 \varphi) - 1}{\sqrt{1 - k^2 \sin^2 \varphi}} \, d\varphi = \frac{E - K}{k} . $$
$K$ için, @eq:hygf-neighbors içindeki üçüncü formülü $a = b = \frac12$, $c = 1$ ve $z = k^2$ ile kullanırız. O zaman $\theta = \frac k2 \frac{d}{dk}$'dir. $\frac\pi2$ ile çarpar ve $\frac12 E = k'^2 \cdot \frac k2 \frac{dK}{dk} + \frac12 k'^2 K$ elde ederiz.
2. $\frac{dk'}{dk} = -\frac{k}{k'}$ olduğundan, $k'$'deki 1. madde $\frac{dE'}{dk} = -\frac{k (E' - K')}{k'^2}$ ve $\frac{dK'}{dk} = -\frac{E' - k^2 K'}{k k'^2}$ verir. Sol tarafın türevi çarpı $k k'^2$ şudur:
$$ \begin{aligned} & k'^2 (E - K) K' - E (E' - k^2 K') - k^2 (E' - K') K + E' (E - k'^2 K) \\ & \quad - (E - k'^2 K) K' + K (E' - k^2 K') . \end{aligned} $$
$EK'$'nün katsayısı $k'^2 + k^2 - 1 = 0$, $E'K$'ninki $-k^2 - k'^2 + 1 = 0$'dır. $KK'$'nün katsayısı $-k'^2 + k^2 + k'^2 - k^2 = 0$'dır ve $EE'$'lü terimler birbirini götürür.
3. Sol taraf $(E - K) K' + E' K$'dir. $k \to 0$ iken seriden $E - K = O(k^2)$, @eq:hygf-k-logarithm gereğince $K' = O(|\ln k|)$'dır. Demek ki birinci terim 0'a yakınsar. Ayrıca $E' \to E(1) = 1$ ve $K \to \frac\pi2$'dir.
4. $k = k'$ için bağıntı $2EK - K^2 = \frac\pi2$'dir. Demek ki $E(\frac{1}{\sqrt2}) = \frac{\pi/2 + K^2}{2K} = 1.3506438810$'dur.
:::

::: solution exr:hygf-cubes
1. $P = T_C(k)$ olsun. Her $m$ tam sayısı için, negatif $m$'ler için de, $\frac{1}{m!} = \frac{m + 1}{(m + 1)!}$'dir. Demek ki $T_c(k) = (C + k)(C - k) P$'dir. Aynı yolla $(a + k + 1)(b + k + 1)(C + k + 1) \, T_C(k + 1) = -(a - k)(b - k)(C - k) P$'dir. Bu, $G(k + 1) = \frac12 (a - k)(b - k)(C - k) P$'yi ve şunu verir:
$$ G(k + 1) - G(k) = \tfrac12 P \big( (a - k)(b - k)(C - k) + (a + k)(b + k)(C + k) \big) = P \big( abC + k^2 (a + b + C) \big) . $$
İddianın sol tarafı $P$ çarpı $C (a + C)(b + C) - (a + b + C)(C^2 - k^2)$'dir ve bu da $abC + k^2 (a + b + C)$'dir.
2. Bütün $k \in \mathbb{Z}$ üzerinden toplarız. Yalnızca sonlu sayıda $G(k)$, 0'dan farklıdır, dolayısıyla sağ taraf 0 verir. $S_c = \sum_k T_c(k)$ için bu, $S_C = \frac{a + b + C}{C (a + C)(b + C)} \, S_c$ olduğunu söyler. İddiadaki formül aynı indirgeme bağıntısını sağlar. $c = 0$ için yalnızca $k = 0$ terimi kalır. Bu terim $\frac{1}{(a!)^2 (b!)^2}$'dir ve formül aynısını verir.
3. $a = b = c = n$ için $T_n(k) = \frac{(-1)^k}{((2n)!)^3} \binom{2n}{n + k}^3$'tür. Demek ki $\sum_k (-1)^k \binom{2n}{n + k}^3 = \frac{(3n)!}{(n!)^3}$'tür. $k$'nin yerine $n + k$ geçince işaret $(-1)^n$ ile çarpılır.
:::

::: solution exr:hygf-triangle
$c - a - b = \mu$, $a - b = \nu$ ve $1 - c = \lambda$'dır ve üçü de $(0, 1)$ içindedir. Ayrıca $0 < b < a < c < 1$'dir, çünkü $c - a = \frac12 (1 - \lambda + \mu - \nu) > 0$'dır.

1. *Sıfır yok.* Euler integrali $f(z)$'yi, pozitif bir sabit çarpı $\int_0^1 t^{b-1} (1 - t)^{c-b-1} (1 - zt)^{-a} \, dt$ olarak yazar. $z \in \mathbb{H}$ için $(1 - zt)^{-a}$'nın argümanı $0$ ile $\pi a < \pi$ arasındadır. Demek ki $\mathbb{H}$ üzerinde $\operatorname{Im} f > 0$'dır ve $\arg f$, $(0, \pi a)$ içindedir. $(-\infty, 1)$ üzerinde integrand pozitiftir, dolayısıyla $f > 0$'dır. *Limitler.* $(-\infty, 1)$'in noktalarında $f$ fonksiyonu holomorftur. $\mu > 0$ olduğundan 1'deki $C_1 > 0$ limiti @eq:hygf-connection-one eşitliğinden gelir. $x > 1$'de @eq:hygf-connection-infinity içindeki bütün fonksiyonların sürekli limitleri vardır. $f$'nin oradaki limiti 0 değildir: $\frac1x < t < 1$ için integrandın, argümanı $\pi a$ olan bir limiti vardır, dolayısıyla Fatou lemması gereğince limitin sanal kısmı pozitiftir. $g$ fonksiyonu, $z^\lambda$ çarpı aynı türden, parametreleri $a + \lambda$, $b + \lambda$, $1 + \lambda$ olan ve $\mu$ ile $\nu$'sü aynı olan bir fonksiyondur. Demek ki onun da sürekli limitleri vardır ve $g(0) = 0$'dır. *Sonsuz.* $b < a$ olduğundan @eq:hygf-connection-infinity eşitliğinin ikinci terimi daha büyük olanıdır. $z \in \mathbb{H}$ için $z^\lambda = e^{i\pi\lambda} (-z)^\lambda$'dır. Demek ki $f \sim B (-z)^{-b}$ ve $g \sim e^{i\pi\lambda} B' (-z)^{-b}$'dir; burada
$$ B = \frac{\Gamma(c) \Gamma(\nu)}{\Gamma(a) \Gamma(c - b)} > 0 , \qquad B' = \frac{\Gamma(2 - c) \Gamma(\nu)}{\Gamma(a - c + 1) \Gamma(1 - b)} > 0 , $$
ve $s(z) \to s(\infty) = e^{i\pi\lambda} \frac{B'}{B}$'dir.

2. $W = fg' - f'g$ olsun. @eq:hygf-ode denkleminden $\frac{W'}{W} = -\frac{c - (a + b + 1) z}{z (1 - z)} = -\frac cz - \frac{\mu - 1}{1 - z}$ çıkar. Demek ki $W$, bir sabit çarpı $z^{-c} (1 - z)^{\mu - 1}$'dir ve $z \to 0$ limiti $1 - c = \lambda$ sabitini verir. Buradan
$$ s'(z) = \frac{W}{f^2} = \frac{\lambda \, z^{-c} (1 - z)^{\mu - 1}}{f(z)^2} . $$
$(0, 1)$ üzerinde bu pozitiftir. Demek ki $s$, $0$'dan $s(1)$'e artar ve görüntü, aralarındaki doğru parçasıdır. $r > 0$ ve $\arg z = \pi$ ile $z = -r$ için, gerçek bir $\rho$ fonksiyonuyla $s = e^{i\pi\lambda} \rho(r)$'dir ve $s'$ formülü $\rho'(r) > 0$ verir. Demek ki $(-\infty, 0)$'ın görüntüsü, açısı $\pi\lambda$ olan ışın üzerinde, $0$'dan $s(\infty)$'a giden doğru parçasıdır.

3. *Bir çember.* $(1, \infty)$ üzerinde denklemin $G_1 = F(a, b; 1 - \mu; 1 - z)$ ve $H = (z - 1)^\mu F(c - a, c - b; 1 + \mu; 1 - z)$ gerçek çözümleri vardır. $1 - \mu > b > 0$ olduğundan Euler integrali $G_1 > 0$ olduğunu gösterir. $\mathbb{H}$ üzerinde $f$ ve $g$ fonksiyonları, $G_1$ ile $H$'nin karmaşık sabitli doğrusal bağımsız birleşimleridir. Demek ki $s$, gerçek $\frac{H}{G_1}$ fonksiyonunun bir Möbius dönüşümüdür. $\frac{H}{G_1}$'in türevi, $G_1^2$'ye bölünmüş bir Wronskiyendir, dolayısıyla işareti hep aynıdır. @thm:conf-circles gereğince görüntü bir çember yayı ya da bir doğru parçasıdır ve $s$, $(1, \infty)$ üzerinde birebirdir. *Dönüş.* $x > 1$ için $\arg(1 - z)$'nin $\mathbb{H}$'den limiti $-\pi$'dir. Demek ki $\arg s'(x) = \pi (1 - \mu) - 2 \arg f(x)$'tir. $x = 1$'de $\arg f = 0$'dır. $x \to \infty$ iken $\arg f$, $\pi b$'ye yakınsar, çünkü $f \sim B (-z)^{-b}$'dir ve $\arg f$, $[0, \pi a]$ içinde kalır. Demek ki yön, $\pi (1 - \mu)$'den şuna gider:
$$ \pi (1 - \mu) - 2 \pi b = \pi (\lambda + \nu) . $$
Teğet $-2\pi b = -\pi (1 - \lambda - \mu - \nu)$ kadar döner. Bu 0 değildir, dolayısıyla görüntü bir doğru parçası değildir.

4. *Sınır eğrisi.* $\Gamma$, $\infty$ noktasıyla birlikte gerçek doğrunun görüntüsü olsun. $0$'dan $s(1)$'e giden doğru parçasından, $s(1)$'den $s(\infty)$'a giden yaydan ve $0$'a geri dönen doğru parçasından oluşur. Yay boyunca yön, $(0, \pi)$'nin bir parçası olan $[\pi (\lambda + \nu), \pi (1 - \mu)]$ içindedir. Demek ki $\operatorname{Im} s$, yay boyunca $0$'dan $\operatorname{Im} s(\infty) =: h$'ye artar. Aynı yolla yön eksi $\pi\lambda$, $(0, \pi)$ içindedir. Demek ki $\operatorname{Im}(e^{-i\pi\lambda} s)$, $s(\infty)$'daki $0$ değerine artarak ulaşır ve yay ikinci doğru parçasının sağındadır. $T$, ikinci doğru parçası ile yay arasındaki, $0 < \operatorname{Im} w < h$ olan bölge olsun. $T$'nin bir noktasından sağa giden yatay bir ışın $\Gamma$'yı bir kez, yayın üzerinde ve yukarı yönde keser. Yüksekliği $(0, h)$ içinde olan öteki $w \notin \Gamma$ noktalarından çıkan ışın ise $\Gamma$'yı ya zıt yönlerde iki kez keser ya da hiç kesmez. Demek ki $w \in T$ için $n(\Gamma, w) = 1$, bu öteki noktalar için $n(\Gamma, w) = 0$'dır. Öteki yüksekliklerde de indeks 0'dır, çünkü yerel olarak sabittir.

*Sayım.* $\phi$, birim diskin $\mathbb{H}$'nin üzerine bir Möbius dönüşümü ve $S = s \circ \phi$ olsun. Madde 1 gereğince $S$ kapalı diskte süreklidir ve çember üzerinde $\Gamma$'yı dolaşır. $w \notin \Gamma$ olsun. 1'e yakın $r$ için $|\zeta| = r$ çemberinin görüntüsünün $w$'ye göre indeksi $\Gamma$'nınkiyle aynıdır. @eq:argp-winding gereğince bu indeks, $S(\zeta) = w$'nin $|\zeta| < r$ olan çözümlerinin sayısıdır. Demek ki $s$, $T$'deki her değeri tam olarak bir kez alır ve $T \cup \Gamma$'nın dışında hiçbir değer almaz. $\Gamma$ üzerinde de hiçbir değer almaz. Aksi hâlde açık dönüşüm teoremi (@thm:argp-open-mapping) gereğince bu noktanın yakınındaki bütün değerleri alır ve bunların bazıları $T \cup \Gamma$'nın dışındadır.

*Açılar.* $s(0) = 0$'da açı $\pi\lambda$'dır. $s(1)$'de yön $0$'dan $\pi (1 - \mu)$'ye değişir, dolayısıyla iç açı $\pi\mu$'dür. $s(\infty)$'da yön $\pi (\lambda + \nu)$'den $\pi (1 + \lambda)$'ya değişir, dolayısıyla iç açı $\pi\nu$'dür.
:::

::: solution exr:hygf-apery
1. $\frac{\lambda(n, k + 1)}{\lambda(n, k)}$ oranı $\frac{(n - k)^2 (n + k + 1)^2}{(k + 1)^4}$'tür. Demek ki $u_n = {}_4F_3(-n, -n, n + 1, n + 1; 1, 1, 1; 1)$'dir.
2. $N = 2n + 1$ ve $p = 34n^3 + 51n^2 + 27n + 5$ olsun. $k = 0$ için üç $\lambda$'nın hepsi 1'dir ve iki taraf da $-4N^3$'tür. $1 \le k \le n + 1$ ve $P = \Big( \frac{(n + k - 1)!}{(k!)^2 \, (n + 1 - k)!} \Big)^2$ olsun. O zaman
$$ \begin{aligned} \lambda(n + 1, k) &= P (n + k)^2 (n + k + 1)^2 , & \lambda(n, k) &= P (n + k)^2 (n + 1 - k)^2 , \\ \lambda(n - 1, k) &= P (n - k)^2 (n + 1 - k)^2 , & \lambda(n, k - 1) &= P k^4 . \end{aligned} $$
Geriye polinomlar arasında bir özdeşlik kalır. $u = n (n + 1)$, $x = u + k^2$ ve $v = u - k^2 + k$ olsun. O zaman
$$ (n + k)(n + k + 1) = x + Nk , \quad (n - k)(n + 1 - k) = x - Nk , \quad (n + k)(n + 1 - k) = v , \quad N^2 = 4u + 1 , $$
$$ (n + 1)^3 + n^3 = N (u + 1) , \qquad (n + 1)^3 - n^3 = 3u + 1 , \qquad p = N (17u + 5) . $$
Demek ki sol tarafın $PN$'ye bölümü $(u + 1)(x^2 + N^2 k^2) + 2 (3u + 1) xk - (17u + 5) v^2$'dir. Sağ tarafın $PN$'ye bölümü $4 (2k^2 + k - N^2) v^2 - 4 (2k^2 - 3k + 1 - N^2) k^4$'tür. $x$, $v$ ve $N^2$'yi yerine koyarsak ikisi de şudur:
$$ -16u^3 + (40k^2 - 28k - 4) u^2 - (16k^4 - 40k^3 + 8k) u - 4k^4 + 12k^3 - 4k^2 . $$
3. $k$ üzerinden 0'dan $n + 1$'e kadar toplarız. Sağda $B(n, n + 1) - B(n, -1) = 0$ kalır. $u_0 = 1$ ve $u_1 = 5$'ten $8u_2 = 117 \cdot 5 - 1$ elde ederiz, dolayısıyla $u_2 = 73$'tür. Sonra $27 u_3 = 535 \cdot 73 - 8 \cdot 5$, $u_3 = 1445$ verir ve $64 u_4 = 1463 \cdot 1445 - 27 \cdot 73$, $u_4 = 33\,001$ verir.
4. $r_n = \frac{u_{n+1}}{u_n}$ olsun. O zaman $r_n = \frac{p}{(n + 1)^3} - \frac{n^3}{(n + 1)^3} \cdot \frac{1}{r_{n-1}}$'dir. $n \ge 1$ için $p - 14 (n + 1)^3 = 20n^3 + 9n^2 - 15n - 9 > 0$'dır. $r_0 = 5$ olduğundan tümevarım bütün $n$'ler için $r_n \ge 5$ verir. $r = (1 + \sqrt2)^4 = 17 + 12 \sqrt2$ sayısı $r = 34 - \frac1r$'yi sağlar. İki denklemi birbirinden çıkarırız:
$$ |r_n - r| \le \varepsilon_n + \Big| \frac{1}{r_{n-1}} - \frac1r \Big| \le \varepsilon_n + \frac{|r_{n-1} - r|}{25} , \qquad \varepsilon_n = \Big| \frac{p}{(n + 1)^3} - 34 \Big| + \Big( 1 - \frac{n^3}{(n + 1)^3} \Big) \frac15 . $$
Burada $\varepsilon_n \to 0$'dır. $r_n$ dizisi sınırlıdır, dolayısıyla $|r_n - r|$'nin $q$ üst limiti sonludur ve $q \le \frac{q}{25}$'tir. Bu yüzden $q = 0$'dır.
:::

::: solution exr:hygf-circle
1. Mutlak değerler $z$ ve $\frac1z$ için 1'dir. $1 - z$ ve $1 - \frac1z$ için $2 \sin \frac\varphi2$, $\frac{z}{z - 1}$ ve $\frac{1}{1 - z}$ için $\frac{1}{2 \sin(\varphi/2)}$'dir. Demek ki $60^\circ$ dışındaki bütün $\varphi$'ler için bunlardan en az biri 1'den küçüktür.
2. $a - b = \frac16$ ve $c - a - b = \frac{5}{12}$ olduğundan tablodaki koşullar sağlanır. Paketin `F` fonksiyonu $15^\circ$ için $1 - z$'yi ya da $1 - \frac1z$'yi, $60^\circ$ için Taylor serisini, öteki açılar için $\frac{z}{z - 1}$'i ya da $\frac{1}{1 - z}$'yi alır.

| $\varphi$ | $F(\frac12, \frac13; \frac54; e^{i\varphi})$ |
| --- | --- |
| $15^\circ$ | $1.1875244362 + 0.1549887179 \, i$ |
| $60^\circ$ | $1.0083229402 + 0.1414775747 \, i$ |
| $90^\circ$ | $0.9565006370 + 0.1091537178 \, i$ |
| $120^\circ$ | $0.9260538649 + 0.0735413682 \, i$ |
| $180^\circ$ | $0.9045815178$ |

3. @eq:hygf-coefficient-size gereğince katsayılar $u_n \approx 0.191 \, n^{-17/12}$'dir. $u_n z^n$ terimleri döner ve kısmi toplama, $n$ terimden sonraki hatanın yaklaşık $\frac{u_n}{|1 - z|}$ olduğunu gösterir. Beş açıda bu, 2 milyon ile 10 milyon arasında, açıya bağlı bir $n$ değeri için $10^{-10}$'dur.
:::

::: solution exr:hygf-lean
Ana adım $(k + 1) \, u_{k+1}(a, b, c) = \frac{ab}{c} \, u_k(a + 1, b + 1, c + 1)$ formülüdür. $(a)_{k+1} = a \, (a + 1)_k$'den çıkar. Lean'de 0'a bölme 0 verir, dolayısıyla $c$ üzerinde hiçbir varsayım gerekmez.

```lean
import Mathlib.RingTheory.Polynomial.Pochhammer
import Mathlib.Algebra.Polynomial.Derivative
import Mathlib.Analysis.SpecialFunctions.OrdinaryHypergeometric

open Polynomial Finset

variable {K : Type*} [Field K] [CharZero K]

/-- The coefficient of `z ^ n` in `F(a, b; c; z)`. -/
noncomputable def u (a b c : K) (n : ℕ) : K :=
  (ascPochhammer K n).eval a * (ascPochhammer K n).eval b /
    ((ascPochhammer K n).eval c * n.factorial)

omit [CharZero K] in
theorem poch_succ (a : K) (n : ℕ) :
    (ascPochhammer K (n + 1)).eval a = a * (ascPochhammer K n).eval (a + 1) := by
  rw [ascPochhammer_succ_left, eval_mul, eval_X, eval_comp, eval_add, eval_X, eval_one]

theorem u_succ (a b c : K) (n : ℕ) :
    u a b c (n + 1) * (n + 1) = a * b / c * u (a + 1) (b + 1) (c + 1) n := by
  have h : (n : K) + 1 ≠ 0 := by exact_mod_cast n.succ_ne_zero
  simp only [u, poch_succ, Nat.factorial_succ, Nat.cast_mul, Nat.cast_succ]
  rw [div_mul_div_comm, ← mul_div_mul_right _ (c * _) h, div_mul_eq_mul_div]
  congr 1 <;> ring

theorem derivative_partial_sum (a b c : K) (n : ℕ) :
    derivative (∑ k ∈ range (n + 1), C (u a b c k) * X ^ k)
      = C (a * b / c) * ∑ k ∈ range n, C (u (a + 1) (b + 1) (c + 1) k) * X ^ k := by
  rw [derivative_sum, sum_range_succ', mul_sum]
  simp only [pow_zero, mul_one, derivative_C, add_zero]
  refine sum_congr rfl fun k _ => ?_
  rw [derivative_C_mul_X_pow, Nat.add_sub_cancel, ← mul_assoc, ← C_mul,
    Nat.cast_succ, u_succ]

omit [CharZero K] in
/-- For `a = -n` the coefficients after the index `n` are 0. -/
theorem u_eq_zero (b c : K) {n k : ℕ} (h : n < k) : u (-(n : K)) b c k = 0 := by
  rw [u, ascPochhammer_eval_neg_natCast_of_lt h, zero_mul, zero_div]
```
:::
