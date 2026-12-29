---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/solutions.md
source_hash: "027cf40b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chba-opening
1. Hata, $-1$, $t$, $1$'de $d$, $-d$, $d$ değerlerini alan dışbükey bir fonksiyondur. Demek ki iki uçta eşittir ve doğrunun $[-1, 1]$ boyunca artışı $e^x$'inkiyle aynıdır.
2. İşaretler üç noktada dönüşümlüdür. Bir doğrunun hatası üçünde de $0.25$'ten küçük olsaydı, bunun $q$ ile farkı orada $q$'nun hatalarının işaretlerini, yani üç noktada dönüşümlü işaretler alırdı. Demek ki $E_1(e^x) \ge 0.25$'tir. Bir üst sınır yoktur, çünkü $q$'nun başka noktalardaki hatasını bilmiyoruz.
:::

::: answer chk:chba-haar
1. $[0, 1]$ üzerinde değildir, çünkü $x^2 - \frac12 x$'in $0$ ve $\frac12$ olmak üzere iki sıfırı vardır. $[1, 2]$ üzerinde bir Haar uzayıdır: $\alpha x + \beta x^2 = x (\alpha + \beta x)$'in orada en çok bir sıfırı vardır.
2. $C(K)$'nin boyutu $n$'dir, dolayısıyla $V = C(K)$'dir. Bu bir Haar uzayıdır, çünkü $n$ sıfırı olan bir fonksiyon 0'dır. Uzaklık 0'dır.
3. $\frac12(p + q)$ ortalaması ve $m + tv$ fonksiyonu $V$ içinde olmalıdır.
:::

::: answer chk:chba-alternation
1. Hayır. 3. dereceden en iyi bir polinom için, işaretleri dönüşümlü beş nokta gerekir. Burada, bunlar bütün ekstrem noktalarsa, yalnızca $+$, $-$, $+$, $-$ dönüşümlüdür.
2. En iyi yaklaşım 0'dır. $\cos 3\theta$ hatası, $0 \le k \le 5$ olan $6 = 2 \cdot 2 + 2$ tane $\frac{k\pi}{3}$ noktasında dönüşümlü işaretlerle $\pm 1$ değerlerini alır.
3. $\lambda_1 = 1$ ile $x_1 = 0$ noktası. Hata orada 1'dir ve $V$'nin her fonksiyonu orada 0'dır. Demek ki $k = 1 < n + 1$'dir ve $V$ bir Haar uzayı değildir.
:::

::: answer chk:chba-strong
1. Üçgen eşitsizliği gereğince $\lVert f - q \rVert \le \lVert f - p \rVert + \lVert p - q \rVert$'dir. Bir $q \ne p$ alın.
2. Hayır. $q = \frac x2 \ne p$ için iki hata eşittir, dolayısıyla $\gamma \lVert p - q \rVert \le 0$ olurdu.
:::

::: answer chk:chba-exchange
1. $x_0$'daki hata $t$'dekiyle zıt işaretlidir, dolayısıyla $x_2$ çıkar. Yeni noktalar $-$, $+$, $-$ işaretleriyle $t < x_0 < x_1$'dir.
2. $0.10 \le d \le 0.16$. @eq:chba-new-level gereğince sonraki seviye $0.10$'dan büyüktür, dolayısıyla hatta $d > 0.10$'dur.
3. Evet, $f$'nin noktalardaki değerleri bir $p \in V$'nin değerleriyse. O zaman, çıkan nokta nasıl seçilirse seçilsin, sonraki seviye $\theta_0 M_0 > 0$'dır, çünkü $f - p$, $t$ dışındaki bütün noktalarda 0'dır.
:::

::: answer chk:chba-growth
1. $x = 1 + s$ ile $[0, 2]$ aralığı $-1 \le s \le 1$ olur ve $2.5$, $s = 1.5$ olur. Demek ki $|p(2.5)| \le 0.01 \cdot T_5(1.5) = 0.615$'tir.
2. $\frac{1}{a^2 - 1}$'dir. Fonksiyon $[-1, 1]$ üzerinde monotondur, dolayısıyla en iyi sabitin hatası $\frac12 \big( \frac{1}{a - 1} - \frac{1}{a + 1} \big) = \frac{1}{a^2 - 1}$'dir.
3. Hayır. $T_n$'nin $(-1, 1)$ içinde sıfırları vardır ve 1 sabiti orada 0 değildir.
:::

::: answer chk:chba-duality
1. Koşullar, en çok iki nokta ile $\sum c_i = 0$ ve $\sum |c_i| = 1$'dir. Demek ki $c_1 = \frac12$, $c_2 = -\frac12$ ve $E_0(f) = \frac12 \max (f(x_1) - f(x_2)) = \frac12 (\max f - \min f)$'dir.
2. $\{ f = p \}$ kümesinin en çok bir noktası vardır. Demek ki koşul $\int \operatorname{sgn}(f - p) \, dx = 0$'dır: hata aralığın bir yarısında pozitiftir. En iyi sabit $f(0)$'dır.
3. $U_3$'ün sıfırları $0$ ve $\pm \frac{1}{\sqrt2}$'dir ve $f''' = 6$'dır. İnterpolasyon polinomu $\frac x2$'dir.
:::

::: answer chk:chba-rational
1. Birincisi $\frac1x$'tir, tipi $(0, 1)$'dir. İkincisi en sade biçimdedir, tipi $(1, 2)$'dir. $(3, 3)$ tipindeki eksikliği $\min(3 - 1, 3 - 2) = 1$'dir.
2. $p(-\xi^k) = 0$'dır, dolayısıyla $r(\xi^k) = \xi^k \frac{p(\xi^k)}{p(\xi^k)} = \xi^k$'dir ve $r$ çift fonksiyondur.
3. $\sqrt n \ge \ln (3 \cdot 10^6) = 14.914$ gerekir, dolayısıyla $n \ge 223$.
:::

::: answer chk:chba-computing
1. Çarpan sadeleşir. 1 sabiti için @prop:dual-lagrange gereğince toplam $\frac{1}{\ell(t)}$'dir.
2. En çok $\frac{3}{1.4} < 2.2$ kat.
3. O zaman $M$ sayısı fazla küçüktür ve gerçek maksimum daha büyük olduğu hâlde $M \le (1 + \tau) |h|$ geçerli olabilir.
:::

::: answer chk:chba-link-numerical-approximation
1. $a_{n+1} = c_{n+1} = 1$'dir ve öteki bütün katsayılar 0'dır. Demek ki sayılar $1$, $\frac\pi4$, $E_n(f) = 1$ ve $1$'dir. $\frac\pi4$'lü alt sınır burada keskin değildir. Başka $a_{3(n+1)}, a_{5(n+1)}, \dots$ katsayıları olan fonksiyonlar için $|a_{n+1}|$ sayısı $E_n(f)$'den büyük olabilir, dolayısıyla 1'den küçük bir çarpan gereklidir.
2. $E_n(f) \le \sum_{k > n} 2 \rho^{-k} = \frac{2 \rho^{-n}}{\rho - 1} = 4 \cdot 1.5^{-n}$. Bu, $n \ge 38$ için en çok $10^{-6}$'dır.
:::

## Alıştırmalar

::: solution exr:chba-constant
1. $f' = 3x^2 - 1$, $\pm \frac{1}{\sqrt3}$'te 0'dır. Değerler $f(-1) = 0$, $f \big( -\frac{1}{\sqrt3} \big) = 0.384900$, $f \big( \frac{1}{\sqrt3} \big) = -0.384900$ ve $f(2) = 6$'dır. Demek ki en iyi sabit $\frac12 (6 - 0.384900) = 2.807550$, hata $3.192450$, alternasyon noktaları $\frac{1}{\sqrt3}$ ve $2$'dir.
2. $\lambda_1 = \lambda_2 = \frac12$ ile bu iki nokta. Hatanın işaretleri $-$ ve $+$'dır, dolayısıyla @eq:chba-certificate içindeki toplam her $v$ sabiti için $\frac12 (-v + v) = 0$'dır.
:::

::: solution exr:chba-cubic-line
Kiriş $x$'tir. $x^3 - x$, 0 ve 1'de 0'dır ve minimumu $\frac{1}{\sqrt3}$'te $-\frac{2}{3\sqrt3}$'tür. $p(x) = x - \frac{1}{3\sqrt3} = x - 0.192450$ için hata 0 ve 1'de $\frac{1}{3\sqrt3}$, $\frac{1}{\sqrt3}$'te $-\frac{1}{3\sqrt3}$'tür ve bu değerler arasında kalır. Demek ki $p$ en iyisidir ve hatası $0.192450$'dir.
:::

::: solution exr:chba-next-degree
1. $T_{n+1}$, $n + 2$ tane $\cos \frac{i\pi}{n+1}$ noktasında dönüşümlü işaretlerle $\pm 1$ değerlerini alır ve $\lVert T_{n+1} \rVert = 1$'dir. @thm:chba-alternation gereğince 0 en iyi polinomdur.
2. $n \ge m$ için 0'dır. $n < m$ için 1'dir, çünkü $m + 1 \ge n + 2$ alternasyon noktası yeterlidir.
:::

::: solution exr:chba-even-span
1. $(\alpha, \beta) \ne 0$ olan $\alpha + \beta x^2$'nin $[0, 1]$ içinde en çok bir sıfırı vardır. $x - x^2 - \frac18$ hatası $0$, $\frac12$, $1$'de $-\frac18$, $\frac18$, $-\frac18$ değerlerini alır ve bunların arasında kalır. Demek ki $x^2 + \frac18$ en iyisidir ve uzaklık $\frac18$'dir.
2. $x^2 - \frac14$'ün iki sıfırı vardır. Her $u \in V$ çift fonksiyondur, dolayısıyla $(f - u)(1) - (f - u)(-1) = 2$ ve $\lVert f - u \rVert \ge 1 = \lVert f - 0 \rVert$'dir. Demek ki uzaklık 1'dir. $u$ en iyisi ise $1 - u(1) \le 1$ ve $-1 - u(1) \ge -1$'dir, dolayısıyla $u(1) = 0$ ve $u = \alpha (1 - x^2)$'dir. $e = x - \alpha (1 - x^2)$ hatası için $e(\pm 1) = \pm 1$ ve $e' = 1 + 2 \alpha x$'tir. $|\alpha| \le \frac12$ için hata artandır, dolayısıyla $|e| \le 1$'dir. $|\alpha| > \frac12$ için $1$'de ya da $-1$'de $e' < 0$'dır, dolayısıyla $e$, $1$'in yakınında 1'den büyük ya da $-1$'in yakınında $-1$'den küçük olur. Demek ki en iyi yaklaşımlar, $|\alpha| \le \frac12$ olan $\alpha (1 - x^2)$ fonksiyonlarıdır.
:::

::: solution exr:chba-trigonometric
1. $z = e^{i\theta}$ olsun. O zaman $z^m t(\theta)$, derecesi en çok $2m$ olan bir $Q(z)$ polinomudur; katsayısı $z^m$'de $a_0$, $z^{m \pm k}$'de $\frac12 (a_k \mp i b_k)$'dir. Fonksiyon olarak $t = 0$ ise $Q$'nun sonsuz sayıda sıfırı vardır, dolayısıyla $Q = 0$'dır ve bütün $a_k$, $b_k$'ler 0'dır. Demek ki boyut $2m + 1$'dir. $t \ne 0$ ise $Q \ne 0$'ın en çok $2m$ sıfırı vardır ve çember üzerindeki farklı $\theta$'lar farklı $z$'ler verir.
2. $a \cos \theta + b \sin \theta = \rho \cos(\theta - \theta_0)$'ın çember üzerinde, aralarındaki uzaklık $\pi$ olan iki sıfırı vardır. Demek ki gerilen uzay orada bir Haar uzayı değildir. $3 < \pi$ olduğundan $[0, 3]$ üzerinde en çok bir sıfır vardır. Demek ki orada bir Haar uzayıdır.
:::

::: solution exr:chba-exponentials
1. Terimlerin $n$ sayısı üzerinden tümevarım kullanırız. $n = 1$ için hiç sıfır yoktur. $n \ge 2$ ve $g = \sum a_i e^{\lambda_i x}$ olsun. $a_i = 0$ olan bir $i$ varsa, daha az terim vardır. Bütün $a_i \ne 0$ ise $h = e^{-\lambda_n x} g$ olsun; sıfırları $g$'ninkilerle aynıdır. $h' = \sum_{i < n} a_i (\lambda_i - \lambda_n) e^{(\lambda_i - \lambda_n) x}$ türevinin, katsayıları sıfırdan farklı ve üsleri farklı $n - 1$ terimi vardır. Demek ki $h'$'nün en çok $n - 2$ sıfırı, Rolle teoremi gereğince $h$'nin en çok $n - 1$ sıfırı vardır.
2. $x = e^t$ ile, $[\ln a, \ln b]$ üzerinde $x^{\lambda_i} = e^{\lambda_i t}$'dir. 1. madde gereğince katsayılarının hepsi birden 0 olmayan bir toplamın en çok $n - 1$ sıfırı vardır, dolayısıyla fonksiyonlar doğrusal bağımsızdır ve bir Haar uzayı gererler.
:::

::: solution exr:chba-symmetry
1. $\varepsilon = \pm 1$ ile $f \circ \varphi = \varepsilon f$ ve $q = \varepsilon \, (Pf \circ \varphi) \in V$ olsun. $\varphi$, $K$'yi $K$'nin üzerine götürdüğünden $\lVert f - q \rVert = \lVert \varepsilon f - Pf \circ \varphi \rVert = \lVert (f - Pf) \circ \varphi \rVert = \lVert f - Pf \rVert$'dir. Demek ki $q$ bir en iyi yaklaşımdır ve @thm:chba-haar gereğince $q = Pf$'dir.
2. $\varphi(x) = -x$ ve $V = \mathcal{P}_{2m}$ alın. 1. madde gereğince en iyi polinom tek fonksiyondur, dolayısıyla derecesi en çok $2m - 1$'dir.
3. $\varphi(\theta) = \theta + \pi$ alın. En iyi $t$ polinomu için $t(\theta + \pi) = -t(\theta)$ elde ederiz. $\cos k\theta$ ve $\sin k\theta$'lı terimler $(-1)^k$ çarpanını alır, dolayısıyla yalnızca tek sayı olan $k$'ler bulunabilir.
:::

::: solution exr:chba-convex-line
1. $g(x) = f(x) - sx$ fonksiyonu kesin dışbükeydir ve $g(a) = g(b)$'dir. Demek ki tam olarak bir $t$ minimum noktası vardır, $a < t < b$'dir ve maksimumu $g(a) = g(b)$'dir. $c = \frac12 (g(a) + g(t))$ ve $d = \frac12 (g(a) - g(t))$ olsun. $f - (sx + c) = g - c$ hatası $a$, $t$, $b$'de $d$, $-d$, $d$ değerlerini alır ve bunların arasında kalır. @thm:chba-alternation gereğince $sx + c$ doğrusu en iyisidir ve hatası $d$'dir.
2. Kesin dışbükey $g$ fonksiyonu $(a, b)$ içinde $g(a) = g(b)$'den küçüktür ve yalnızca bir minimum noktası vardır. Demek ki $|g - c| = d$ yalnızca $a$, $t$, $b$'de geçerlidir.
3. $s = -\frac12$ ve $t = \sqrt2$'dir. $g(1) = \frac32$ ve $g(\sqrt2) = \sqrt2$ ile doğru $\frac34 + \frac{\sqrt2}{2} - \frac x2 = 1.457107 - 0.5 x$, hata $\frac34 - \frac{\sqrt2}{2} = 0.0428932$'dir. $-1 \le y \le 1$ olan $x = \frac{y + 3}{2}$ için $\frac1x = \frac{2}{y + 3}$'tür. Önerme $a = 3$ ile aynı sayıyı, $2 \cdot \frac{3 - 2\sqrt2}{8}$'i verir.
:::

::: solution exr:chba-cosine-bound
1. $\cos \frac{j\pi}{4}$ noktaları $\pm 1$, $\pm \frac{1}{\sqrt2}$ ve $0$'dır. $n = 3$ için @eq:chba-chebyshev-bound sınırı $\frac14 \big| \frac12 \cos 1 - \cos \frac{1}{\sqrt2} + 1 - \cos \frac{1}{\sqrt2} + \frac12 \cos 1 \big|$'dir.
2. $g(s) = \cos \sqrt s$ olsun. $v = \sqrt s$ ile, $0 < v \le 1$ için $g'' = \frac{\sin v - v \cos v}{4v^3} > 0$'dır, çünkü $\tan v > v$'dir. Demek ki $g$ kesin dışbükeydir ve en iyi $q$ doğrusunun üç alternasyon noktası vardır: $0$, $t$, $1$. O zaman $q(x^2)$'nin $\cos x$ için hatası beş noktada, $-1$, $-\sqrt t$, $0$, $\sqrt t$, $1$'de dönüşümlü işaretlidir. Demek ki $q(x^2)$ 3. dereceden en iyisidir. Eğim $\cos 1 - 1 = -0.459698$'dir. $\frac{\sin v}{2v} = 0.459698$ denklemi $v = \sqrt t = 0.704112$ ve $t = 0.495773$ verir. Hata $\frac12 \big( 1 - \cos v - 0.459698 \, t \big) = 0.00495363$'tür.
:::

::: solution exr:chba-leading
1. $k = n$ ve $x = 1$ için teorem $n! \, |\alpha| \le T_n^{(n)}(1) = n! \, 2^{n-1}$ olduğunu söyler, çünkü $T_n = 2^{n-1} x^n + \cdots$'tır.
2. Aralık $[c - 2, c + 2]$ ve $M$, $|p|$'nin oradaki en büyük değeri olsun. O zaman $M > 0$'dır ve $\frac1M p(c + 2y) = \frac{2^n}{M} y^n + \cdots$, 1. maddenin koşulunu sağlar. Demek ki $2^n \le 2^{n-1} M$ ve $M \ge 2$'dir.
:::

::: solution exr:chba-gamma-constants
1. $f$ sabit olmasın. $d = \frac12 (\max f - \min f)$ ve $p = \frac12 (\max f + \min f)$ ile her $q$ sabiti için $\lVert f - q \rVert = d + |q - p|$'dir. Sabit $f$ için bu $d = 0$ ile geçerlidir. Demek ki en büyük $\gamma$ değeri 1'dir.
2. $|1 - \lambda x|$ uçlarda $|1 - \lambda|$ ve $|1 - 2\lambda|$'dır. En iyi $\lambda$, 1 ve 2'deki $\frac13$ ve $-\frac13$ hatalarıyla, $\frac23$'tür. $\lambda = \frac23 + \mu$ ve küçük $\mu$ için uçlardaki hatalar $\frac13 - \mu$ ve $-\frac13 - 2\mu$'dür. Demek ki $\lVert f - \lambda x \rVert$, $\mu > 0$ için $\frac13 + 2\mu$, $\mu < 0$ için $\frac13 + |\mu|$'dür. Daha büyük $|\mu|$ için norm en az bu sayılar kadardır. $\mu x$'in normu $2|\mu|$'dür. Demek ki en büyük $\gamma$ değeri $\frac12$'dir.
:::

::: solution exr:chba-mean-power
1. $U_{k+1} = 2x U_k - U_{k-1}$ olduğundan $U_{n+1} = 2^{n+1} x^{n+1} + \cdots$'dır. Demek ki $p = x^{n+1} - 2^{-n-1} U_{n+1}$'in derecesi en çok $n$'dir ve $x^{n+1} - p$, $U_{n+1}$'in sıfırlarında işaret değiştirir, başka hiçbir yerde değiştirmez. @cor:chba-canonical gereğince $p$ en iyisidir. Hata şudur:
$$ 2^{-n-1} \int_{-1}^1 |U_{n+1}| \, dx = 2^{-n-1} \int_0^\pi |\sin (n+2) \theta| \, d\theta = 2^{-n-1} \cdot 2 = 2^{-n} . $$
2. $x^m - p$'nin derecesi en çok $m - 1$'dir. Demek ki 1. madde $n = m - 1$ ile $\int |p| \, dx \ge 2^{-(m-1)}$ verir.
:::

::: solution exr:chba-root
1. $1 + 2u y^2$ ile çarparız. Birinci sol taraf şu olur:
$$ y (1 + 2u y^2) - d - (u + 2) y^2 - d (1 + 2u y^2) = 2u y^3 - (u + 2 + 2ud) y^2 + y - 2d . $$
Sağ taraf $2u y^3 - 2u (2u - 1) y^2 + 2u (u^2 - 1) y - 2u (u - 1)^2$'dir. $u$'nun denklemi gereğince $2u(u^2 - 1) = 1$'dir. Demek ki $\frac{1}{u + 1} = 2u (u - 1)$ ve $d = u (u - 1)^2$'dir. Bu, son katsayıyı verir. İkincisi için $u + 2 + 2u^2 (u - 1)^2 = 4u^2 - 2u$ gerekir. Burada $2u^2 (u - 1)^2 = \frac{u (u - 1)}{u + 1}$'dir ve $u + 1$ ile çarptıktan sonra iddia $2u^2 + 2u + 2 = 4u^3 + 2u^2 - 2u$, yani $4 (u^3 - u) = 2$ olur.

   Aynı biçimde ikinci sol taraf $y \big( 2u y^2 - (u + 2 - 2ud) y + 1 \big)$ olur. Sağ taraf $y (2u y^2 - 2 \sqrt{2u} \, y + 1)$'dir. $(u + 2 - 2ud)^2 = 8u$ gerekir. Şimdi $u + 2 - 2ud = u + 2 - \frac{u(u - 1)}{u + 1} = \frac{2(2u + 1)}{u + 1}$'dir ve $(2u + 1)^2 = 2u (u + 1)^2$ yine $2u^3 - 2u = 1$'dir.
2. Birinci formül $[0, 1]$ üzerinde $\sqrt x - r \le d$ olduğunu gösterir; eşitlik $y = u - 1$ ve $y = 1$ içindir. İkincisi $\sqrt x - r \ge -d$ olduğunu gösterir; eşitlik $y = 0$ ve $y = y_2$ içindir. Demek ki hata $x = 0$, $(u - 1)^2 = 0.036668$, $\frac{1}{2u} = 0.419643$ ve $1$'de $-d$, $d$, $-d$, $d$'dir. Bunlar $m + n + 2 = 4$ noktadır. Pay, paydanın bir katı değildir, çünkü hata bir sabitin hatası değildir. Demek ki eksiklik 0'dır ve @exr:chba-rational-alternation gereğince $r$ en iyisidir.
3. $r(x^2)$'nin tipi $(2, 2)$'dir ve $|x| = \sqrt{x^2}$ için hatası 7 noktada, $0$, $\pm (u - 1)$, $\pm y_2$, $\pm 1$'de dönüşümlü işaretlidir. Altı tanesi yeter, dolayısıyla en iyisidir ve hatası $0.0436890$'dır. 4. dereceden en iyi polinomun da beş katsayısı vardır ve hatası bunun $1.55$ katıdır.
:::

::: solution exr:chba-large-exponents
$L = b - a$ ve $d = \lVert f - p \rVert$ olsun. $p \in V$ olduğundan
$$ \lVert f - p_s \rVert_s \le \lVert f - p \rVert_s \le L^{1/s} \, d . $$
Hölder eşitsizliği gereğince $\lVert f - p_s \rVert_1 \le L^{1 - 1/s} \lVert f - p_s \rVert_s \le L d$'dir. Demek ki $p_s$'ler $\lVert \cdot \rVert_1$ normunda sınırlıdır; $V$ üzerindeki bütün normlar denk olduğundan maksimum normunda da sınırlıdır.

$p_s$'nin $p$'ye yakınsamadığını varsayalım. O zaman $\lVert p_{s_k} - p \rVert \ge \varepsilon > 0$ olan $s_k \to \infty$ vardır ve kompaktlık gereğince, $q \in V$ ve $q \ne p$ olmak üzere, $p_{s_k} \to q$ yakınsamasının düzgün olduğunu varsayabiliriz. Tam olarak bir en iyi yaklaşım vardır, dolayısıyla $\lVert f - q \rVert > d$'dir. Demek ki bir $\eta > 0$ ve uzunluğu $l > 0$ olan bir $J \subseteq [a, b]$ aralığı vardır, öyle ki $J$ üzerinde $|f - q| \ge d + 2\eta$'dır. Büyük $k$ için $J$ üzerinde $|f - p_{s_k}| \ge d + \eta$'dır ve
$$ l^{1/s_k} (d + \eta) \le \lVert f - p_{s_k} \rVert_{s_k} \le L^{1/s_k} \, d . $$
$k \to \infty$ iken bu $d + \eta \le d$ verir; bu bir çelişkidir.
:::

::: solution exr:chba-disc
1. $D(x, y) = 0$ ancak ve ancak $\alpha v_1(x) + \beta v_2(x) = 0$ ve $\alpha v_1(y) + \beta v_2(y) = 0$ doğrusal denklemlerinin bir $(\alpha, \beta) \ne 0$ çözümü varsa doğrudur. Bu, $V$ içinde, $x$ ve $y$ sıfırları olan bir $v \ne 0$ fonksiyonu bulunduğunu söyler.
2. $D$ süreklidir ve $D(y, x) = -D(x, y)$'dir. İki noktanın $0 \le t \le 1$ için $x(t)$ ve $y(t)$ olarak, her $t$'de $x(t) \ne y(t)$ kalarak, $x(1) = y(0)$ ve $y(1) = x(0)$ olacak biçimde sürekli hareket edebildiğini varsayalım. O zaman $D(x(t), y(t))$ işaret değiştirir, dolayısıyla 0 olduğu bir $t$ vardır ve $V$ bir Haar uzayı değildir. Merkezi $m$ olan bir çember üzerinde ve merkezi $m$ olan bir diskte de, merkezi $m$ olan bir çemberin karşılıklı iki noktasını alın ve onları $\pi t$ açısıyla döndürün.
3. Doğru parçalarına $A$, $B$, $C$, ortak noktaya $o$ deyin. $x$ $A$'da, $y$ $B$'de başlasın ve ikisi de $o$'da olmasın. Önce $x$, $o$'dan geçerek $C$'nin bir noktasına gider, bu sırada $y$ $B$'de bekler. Sonra $y$, $o$'dan geçerek $x$'in $A$'daki eski yerine gider. Sonra $x$, $C$'den $o$'dan geçerek $y$'nin $B$'deki eski yerine gider. İki nokta hiçbir zaman karşılaşmaz ve yer değiştirmiş olurlar. Demek ki 2. madde uygulanabilir.
:::

::: solution exr:chba-rational-alternation
$d = \lVert f - r \rVert$ olsun ve $x_1 < \dots < x_N$, $f(x_i) - r(x_i) = \sigma (-1)^i d$ olan noktalar olsun. $r_1 = \frac{p_1}{q_1}$, $(m, n)$ tipinden olsun, $[a, b]$ içinde kutbu olmasın ve $\lVert f - r_1 \rVert \le d$ olsun. $r_1 = r$ olduğunu gösteriyoruz. $r_1$'i en sade biçimde ve $[a, b]$ üzerinde $q, q_1 > 0$ alabiliriz.

$x_i$'de $r_1 - r = (f - r) - (f - r_1)$'dir. $|f - r_1| \le d$ olduğundan bu, $\sigma (-1)^i (r_1 - r)(x_i) \ge 0$ verir. O zaman $g = p_1 q - p q_1 = (r_1 - r) \, q \, q_1$ polinomu her $i$ için $\sigma (-1)^i g(x_i) \ge 0$'ı sağlar.

*$g$'nin derecesi.* $r \ne 0$ ise $\deg p \le m - \delta$ ve $\deg q \le n - \delta$'dır, dolayısıyla $\deg g \le m + n - \delta = N - 2$'dir. $r = 0$ ise $\delta = n$, $p = 0$'dır, $q$ bir sabittir ve $\deg g \le m = N - 2$'dir.

*Son.* $\mathcal{P}_{N-2}$, boyutu $N - 1$ olan bir Haar uzayıdır. @lem:chba-weights gereğince, işaretleri dönüşümlü, hepsi 0'dan farklı ve $\sum_i c_i g(x_i) = 0$ olan $c_1, \dots, c_N$ ağırlıkları vardır. Bu toplamın bütün terimleri aynı işaretlidir ya da 0'dır, dolayısıyla her $i$ için $g(x_i) = 0$'dır. Demek ki $g$'nin $N$ sıfırı vardır ve derecesi en çok $N - 2$'dir. O zaman $g = 0$ ve $r_1 = r$'dir.
:::

::: solution exr:chba-absolute-compute
1. $\sqrt t$ için 5. dereceden en iyi $q$ polinomunun, $[0, 1]$'in 7 noktasında bir alternasyonu vardır. @sec:chba-computing kısmındaki program, 0 yakınında daha ince olan bir ızgarayla, bunları $0$, $0.014202$, $0.131525$, $0.375967$, $0.671397$, $0.909262$, $1$ olarak, hatayı ise $0.0278451186$ olarak verir. $t = x^2$ ile, $q(x^2)$'nin $|x|$ için hatası 13 tane $\pm \sqrt{t_i}$ noktasında dönüşümlü işaretlidir. $13 \ge 12$ olduğundan $q(x^2)$ polinomu 10. dereceden ve ayrıca 11. dereceden en iyisidir.
2. 12 nokta 0'a göre simetriktir ve 0 bunlardan biri değildir. $x \to -x$ simetrisi ve işaret değişimi gereğince ağırlıklar $c_{11-i} = -c_i$'yi sağlar. Çift bir $f$ için $\sum c_i f(x_i)$ toplamı 0'dır. O zaman birinci polinom, 12 noktadaki interpolasyondur. Algoritma $(-1)^i$ işaretlerini kullanır, hatası en büyük olan noktayı içeri alır ve bir komşusunu çıkarır. Sonraki noktalar artık simetrik değildir, seviye pozitiftir ve yöntem aynı sayıya yakınsar.
:::

::: solution exr:chba-lean
Doğru, $x$ ve $z$'de pozitif, $y$'de negatif olurdu. Son adımdaki çarpım terimleri, $y$'deki değerin $x$ ve $z$'deki değerler arasında bulunduğunu söyler.

```lean
import Mathlib.Tactic

theorem three_points {f : ℝ → ℝ} {δ x y z : ℝ} (hxy : x < y) (hyz : y < z)
    (hx : δ ≤ f x) (hy : f y ≤ -δ) (hz : δ ≤ f z) (α β : ℝ) :
    ¬ (|f x - (α * x + β)| < δ ∧ |f y - (α * y + β)| < δ ∧
      |f z - (α * z + β)| < δ) := by
  rintro ⟨h1, h2, h3⟩
  rw [abs_lt] at h1 h2 h3
  have a : 0 < α * x + β := by linarith [h1.2]
  have b : α * y + β < 0 := by linarith [h2.1]
  have c : 0 < α * z + β := by linarith [h3.2]
  nlinarith [mul_pos (sub_pos.2 hyz) a, mul_pos (sub_pos.2 hxy) c,
    mul_pos (sub_pos.2 (hxy.trans hyz)) (neg_pos.2 b)]
```
:::
