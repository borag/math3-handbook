---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/solutions.md
source_hash: "26f0192e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmfn-opening
1. Sinüsün $x$'e göre periyodu 1 olduğundan iki oran da $1 + 0.1 \sin \frac\pi2 = 1.1$'dir.
2. $f(x) = \Gamma(x) \cos^2 \pi x$ böyle bir fonksiyondur. $\cos^2 \pi x$ çarpanının periyodu 1'dir, 1'de değeri 1'dir ve $\frac12$'de değeri 0'dır.
3. $P = f / \Gamma$ oranının periyodu 1'dir. Demek ki her $n \ge 0$ tam sayısı için $P(x) = P(x + n)$'dir ve sağ taraf $c$ limitine yakınsar. Buna göre her $x$ için $P(x) = c$'dir.
:::

::: answer chk:gmfn-bohr-mollerup
1. Evet. Logaritması $(x - 1) \ln 2 + \ln \Gamma(x)$'tir: doğrusal bir fonksiyon artı dışbükey bir fonksiyon. Ayrıca $f(1) = 1$'dir. Sağlanmayan, fonksiyonel denklemdir, çünkü $f(x + 1) = 2x f(x)$'tir.
2. $L_n(1) = \frac{n \cdot n!}{(n + 1)!} = \frac{n}{n + 1}$ alt sınırdır. Üst sınır $\frac{n}{n + 1} \big( 1 + \frac1n \big) = 1$'dir ve bu, kesin değerdir.
3. $v$'nin devamında kullanılır. $v(1) \ne 0$ olsaydı $v(z) = v(z + 1)/z$ formülü 0'da bir kutup verirdi. $v(1) = 0$ ile tekil nokta kaldırılabilirdir ve sola doğru sonraki adımlar kutup vermez.
:::

::: answer chk:gmfn-digamma
1. $\psi(\frac52) = \psi(\frac12) + 2 + \frac23 = \frac83 - \gamma - 2 \ln 2 = 0.7031566$.
2. $\psi'(1) = \sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$. @eq:gmfn-digamma-series içinde bir terim $-\frac{1}{z + n}$'dir ve öteki bütün terimler $-n$ yakınında holomorftur. Demek ki rezidü $-1$'dir.
3. Gerçek $z \ne 0$ için integral $\frac1z$, $z = 0$ için 0'dır. 0'ın yakınında integrallenebilir ortak bir sınır yoktur. $t > 0$ için $z e^{-tz^2}$'nin gerçek $z$'ler üzerindeki en büyük değeri, $z = (2t)^{-1/2}$'de alınan $(2et)^{-1/2}$'dir. Bu, $\infty$ yakınında integrallenebilir değildir. Ayrıca $\operatorname{Re} z^2 < 0$ için integral yoktur.
:::

::: answer chk:gmfn-multiplication
1. $m = 4$ için değer $\frac{(2\pi)^{3/2}}{\sqrt4} = \pi \sqrt{2\pi}$'dir. Yansımayla $\Gamma(\frac14) \Gamma(\frac34) = \pi / \sin \frac\pi4 = \pi \sqrt2$'dir ve $\Gamma(\frac12) = \sqrt\pi$'dir. Çarpım aynıdır.
2. Hayır. Toplamlar $3$ ve $2$'dir, dolayısıyla $n$ numaralı çarpan $1 + \frac1n + O(\frac{1}{n^2})$'dir. İlk $N$ çarpanın çarpımı, bir sabit çarpı $N$ gibi büyür.
3. $n = 2$ çarpanı 0'dır, dolayısıyla çarpım 0'dır. $-2 + 5 = 1 + 2$ olduğundan teorem uygulanır. Teorem $\frac{\Gamma(1) \Gamma(2)}{\Gamma(-2) \Gamma(5)}$ verir ve $\frac{1}{\Gamma(-2)} = 0$ olduğundan bu 0'dır.
:::

::: answer chk:gmfn-gauss-digamma
1. $z = \frac14$ ile @prop:gmfn-digamma-reflection gereğince $\psi(\frac34) = \psi(\frac14) + \pi \cot \frac\pi4 = \psi(\frac14) + \pi = -1.0858609$.
2. Kotanjant 0'dır ve toplamın bir terimi vardır: $\cos \pi \cdot \ln 4 = -2 \ln 2$. Demek ki formül $-\gamma - \ln 2 - \ln 2$ verir ve bu, $\psi(\frac12)$'dir.
3. Hayır. Bir tek katsayı vardır, $c_1 = 1$, ve katsayıların toplamı 0 değildir. Seri, harmonik seri gibi ıraksar.
:::

::: answer chk:gmfn-dirichlet
1. $a_0 = \dots = a_d = 1$ ile hacim $\frac{1}{\Gamma(d + 1)} = \frac{1}{d!}$'dir.
2. Burada $a_1 = a_2 = a_3 = 2$ ve $a_0 = 1$'dir. İntegral $\frac{1}{\Gamma(7)} = \frac{1}{720}$'dir.
3. $p = \frac12$ ve $d = 2$ ile alan $\frac{(2\Gamma(3))^2}{\Gamma(5)} = \frac{16}{24} = \frac23$'tür. İntegral $4 \int_0^1 (1 - \sqrt x)^2 \, dx = 4 \big( 1 - \frac43 + \frac12 \big) = \frac23$'tür.
:::

::: answer chk:gmfn-hankel
1. İntegrand üst yarı düzlemde holomorftur ve çok solda küçüktür. Demek ki Cauchy teoremi böyle her kontur için 0 integralini verir, ama çoğu $z$ için $\frac{1}{\Gamma(z)}$ 0 değildir. Kontur, kesimin bir tarafından öteki tarafına, 0'ın çevresinden dolaşmalıdır.
2. $z \ne 0$ için $t^{-z-1}$ fonksiyonu $-\frac1z t^{-z}$'nin türevidir. Sınır terimleri $e^t$'den dolayı 0'dır. Demek ki $\frac{1}{2\pi i} \int_H e^t t^{-z-1} \, dt = \frac1z \cdot \frac{1}{2\pi i} \int_H e^t t^{-z} \, dt$.
3. @prop:gmfn-cauchy-beta önermesinde $a = 2$ ve $b = 1$ alırız. Değer $\pi \, 2^{-1} \, \frac{\Gamma(2)}{\Gamma(2) \Gamma(1)} = \frac\pi2$'dir.
:::

::: answer chk:gmfn-incomplete
1. $(\frac12)_3 = \frac12 \cdot \frac32 \cdot \frac52 = \frac{15}{8}$ ve $(-2)_4 = (-2)(-1) \cdot 0 \cdot 1 = 0$.
2. Birinci integral $\frac{\sqrt\pi}{2} \operatorname{erfc}(0) = \frac{\sqrt\pi}{2}$'dir. $t = \sqrt2 \, s$ ile ikinci integral $\sqrt{\frac\pi2} \, \operatorname{erfc} \big( \frac{x}{\sqrt2} \big)$'dir.
3. $\int_x^\infty e^{-t} t^{-1} \, dt$ integrali, $t^{-1}$'in integrallenebilir olmadığı 0 noktasına ulaşmaz. $\int_x^1 t^{-1} \, dt = -\ln x$ ve $\int_0^1 \frac{1 - e^{-t}}{t} \, dt$ sonlu olduğundan, $x \to 0^+$ iken $-\ln x$ gibi $\infty$'a gider.
:::

::: answer chk:gmfn-computing
1. @exr:gmfn-gauss-error alıştırmasına göre bağıl hata yaklaşık $\frac{x(x + 1)}{2n} = \frac{0.375}{n}$'dir. Demek ki $n$ yaklaşık $375\,000$ olmalıdır.
2. $c = m + 2$ ve $|w| = 3$'tür. Demek ki $c = 10$ ve $m = 8$'dir.
3. Düğümler $\pm (k + \frac12) h$'dir. $u$'nun işaretinin değişmesi $1 + iu$'yu eşleniğine çevirir. O zaman gerçek $z$ için terimler de eşleniktir. Demek ki toplam, $k \ge 0$ üzerinden toplamın gerçek kısmının iki katıdır ve bunun için üstellerin yarısı yeter.
:::

## Alıştırmalar

::: solution exr:gmfn-values
$\Gamma(x + 1) = x \Gamma(x)$ kuralı $\Gamma(\frac72) = \frac52 \cdot \frac32 \cdot \frac12 \sqrt\pi = \frac{15}{8} \sqrt\pi = 3.3233510$ verir. Öteki yönde $\Gamma(\frac12) = (-\frac12)(-\frac32) \Gamma(-\frac32)$'dir. Demek ki $\Gamma(-\frac32) = \frac43 \sqrt\pi = 2.3632718$'dir.
:::

::: solution exr:gmfn-quartic-integral
$u = x^4$ ile $dx = \frac14 u^{-3/4} \, du$'dur ve integral $\frac14 \int_0^1 u^{-3/4} (1 - u)^{-1/2} \, du = \frac14 B(\frac14, \frac12)$'dir. @prop:gz-beta-gamma gereğince bu, $\frac{\sqrt\pi \, \Gamma(1/4)}{4 \Gamma(3/4)}$'tür. Yansıma formülü $\Gamma(\frac34) = \frac{\pi \sqrt2}{\Gamma(1/4)}$ verir. Demek ki değer $\frac{\sqrt\pi \, \Gamma(1/4)^2}{4\pi \sqrt2} = \frac{\Gamma(1/4)^2}{4\sqrt{2\pi}} = 1.3110288$'dir.
:::

::: solution exr:gmfn-product-log-convex
1. $\ln (fg) = \ln f + \ln g$ dışbükey fonksiyonların bir toplamıdır. $c^x f(x)$'in logaritması $x \ln c + \ln f(x)$'tir: doğrusal bir fonksiyon artı dışbükey bir fonksiyon.
2. $1/f$'nin logaritması $-\ln f$'dir. $\ln f$ dışbükey olduğundan bu, yalnızca $\ln f$ doğrusalsa dışbükeydir. Demek ki $(0, \infty)$ üzerinde $f = \Gamma$ bir örnektir, $f(x) = e^{x^2}$ ise daha basit bir örnektir.
:::

::: solution exr:gmfn-digamma-half-integers
@thm:gmfn-digamma-series teoreminin 3. maddesi $n$ kez kullanılınca $\psi(n + \frac12) = \psi(\frac12) + \sum_{k=1}^{n} \frac{1}{k - \frac12}$ verir ve $\frac{1}{k - 1/2} = \frac{2}{2k - 1}$'dir. $\psi(\frac12)$ değeri @eq:gmfn-digamma-half içindedir. $n = 3$ için bu, $-1.9635100 + 2 (1 + \frac13 + \frac15) = 1.1031566$'dır.
:::

::: solution exr:gmfn-sum-log-convex
1. İki ortalamanın ağırlıklı eşitsizliği, $u, v > 0$ için $u^\lambda v^{1-\lambda} \le \lambda u + (1 - \lambda) v$'dir. Onu $u = \frac{a}{a + c}$, $v = \frac{b}{b + d}$ için ve $u = \frac{c}{a + c}$, $v = \frac{d}{b + d}$ için kullanırız. İki sağ tarafın toplamı $\lambda + (1 - \lambda) = 1$'dir. $(a + c)^\lambda (b + d)^{1-\lambda}$ ile çarparız.
2. $h = f + g$ ve $z = \lambda x + (1 - \lambda) y$ olsun. @eq:gmfn-log-convex ve 1. madde gereğince $h(z) \le f(x)^\lambda f(y)^{1-\lambda} + g(x)^\lambda g(y)^{1-\lambda} \le h(x)^\lambda h(y)^{1-\lambda}$.
3. @eq:gmfn-log-convex eşitsizliğinde yalnızca $f(x)$, $f(y)$ ve $f(\lambda x + (1 - \lambda) y)$ sayıları vardır ve eşitsizlik limitte doğru kalır. Sabit $t > 0$ için $x \mapsto e^{-t} t^{x-1}$ fonksiyonu logaritmik dışbükeydir, çünkü logaritması $x$'e göre doğrusaldır. $x > 0$ için $\Gamma(x)$, $[\frac1n, n]$ üzerindeki integrallerin limitidir. Bunların her biri kendi Riemann toplamlarının limitidir ve 2. maddeye göre bu sonlu toplamlar logaritmik dışbükeydir.
:::

::: solution exr:gmfn-log-integral
1. $z = 1$ ve $n = 1$ ile @eq:gmfn-gamma-derivatives gereğince integral $\Gamma'(1) = \psi(1) \Gamma(1) = -\gamma$'dır.
2. $n = 2$ için integral $\Gamma''(1)$'dir. $\Gamma' = \psi \Gamma$'dan $\Gamma'' = (\psi' + \psi^2) \Gamma$ elde ederiz. @eq:gmfn-polygamma gereğince $\psi'(1) = \sum_{n \ge 1} n^{-2} = \frac{\pi^2}{6}$'dır. Demek ki değer $\gamma^2 + \frac{\pi^2}{6} = 1.9781120$'dir.
3. 1'in iki yanında kısmi integrasyon yaparız. $(0, 1)$ üzerinde $e^{-t}$'nin $1 - e^{-t}$ ilkelini kullanırız: $\int_0^1 e^{-t} \ln t \, dt = \big[ (1 - e^{-t}) \ln t \big]_0^1 - \int_0^1 \frac{1 - e^{-t}}{t} \, dt$ ve köşeli parantez 0'dır. $(1, \infty)$ üzerinde $-e^{-t}$ ilkelini kullanırız: $\int_1^\infty e^{-t} \ln t \, dt = \int_1^\infty \frac{e^{-t}}{t} \, dt$. 1. madde gereğince toplam $-\gamma$'dır.
:::

::: solution exr:gmfn-raabe
1. $J$ bu integral olsun. İntegral yakınsar, çünkü $\ln \sin \pi x$ mutlak değerce en çok $|\ln x| + |\ln (1 - x)|$ artı bir sabittir. O zaman $J = \ln 2 + \int_0^1 \ln \sin \frac{\pi x}{2} \, dx + \int_0^1 \ln \cos \frac{\pi x}{2} \, dx$'tir. $x \mapsto 1 - x$ değişken değiştirmesi son iki integralin eşit olduğunu gösterir. Birincisi, $\frac12$'ye göre simetriden dolayı, $2 \int_0^{1/2} \ln \sin \pi y \, dy = J$'dir. Demek ki $J = \ln 2 + 2J$ ve $J = -\ln 2$'dir.
2. $\ln \Gamma(x) = \ln \Gamma(x + 1) - \ln x$ olduğundan $I$ integrali yakınsar. $x \mapsto 1 - x$ ve yansıma formülüyle $2I = \int_0^1 \ln \big( \Gamma(x) \Gamma(1 - x) \big) \, dx = \ln \pi - J = \ln 2\pi$'dir.
3. $R(x) = \int_x^{x+1} \ln \Gamma(t) \, dt$ olsun. O zaman $R'(x) = \ln \Gamma(x + 1) - \ln \Gamma(x) = \ln x$'tir, dolayısıyla $R(x) = x \ln x - x + C$'dir. $x \to 0^+$ iken $R(x) \to I$'dır. Demek ki $C = I = \frac12 \ln 2\pi$'dir.
:::

::: solution exr:gmfn-cosine-product
$n$ numaralı çarpan $\frac{(n + \frac12 - z)(n + \frac12 + z)}{(n + \frac12)^2}$'dir. @thm:gmfn-rational-product teoremindeki toplamların ikisi de 1'dir. Demek ki çarpım $\frac{\Gamma(1/2)^2}{\Gamma(\frac12 - z) \Gamma(\frac12 + z)}$'dir. $z - \frac12$ bir tam sayı değilse $\frac12 + z$'deki yansıma formülü $\Gamma(\frac12 + z) \Gamma(\frac12 - z) = \frac{\pi}{\sin \pi(\frac12 + z)} = \frac{\pi}{\cos \pi z}$ verir. Demek ki çarpım $\cos \pi z$'dir. $z - \frac12$ bir tam sayıysa çarpımın bir çarpanı 0'dır ve $\cos \pi z = 0$ da geçerlidir.
:::

::: solution exr:gmfn-odd-series
Basit kesirler $\frac{1}{(2n + 1)(4n + 1)} = \frac12 \Big( \frac{1}{n + 1/4} - \frac{1}{n + 1/2} \Big)$'dir. @cor:gmfn-rational-series gereğince toplam $\frac12 \big( \psi(\frac12) - \psi(\frac14) \big)$'tür. $\psi(\frac12) = -\gamma - 2 \ln 2$ ve $\psi(\frac14) = -\gamma - \frac\pi2 - 3 \ln 2$ ile bu, $\frac\pi4 + \frac12 \ln 2 = 1.1319718$'dir.
:::

::: solution exr:gmfn-digamma-shape
1. @eq:gmfn-polygamma gereğince $\psi'(x) = \sum_{n \ge 0} (n + x)^{-2} > 0$ ve $\psi''(x) = -2 \sum_{n \ge 0} (n + x)^{-3} < 0$'dır.
2. $t^{-2}$ fonksiyonu kesin azalandır, dolayısıyla $(n + x)^{-2} > \int_{n + x}^{n + x + 1} t^{-2} \, dt$'dir. $n$ üzerinden toplam $\int_x^\infty t^{-2} \, dt = \frac1x$'tir.
3. $4\pi \varepsilon < 0.0629$ ve $4\pi^2 \varepsilon < 0.1974$'tür. $2 \sqrt{0.02 \cdot 0.05} > 0.0632$ olduğundan iki ortalamanın eşitsizliği $4\pi \varepsilon |\psi| \le 0.02 + 0.05 \psi^2$ verir. Demek ki $0.945 \psi^2 + 0.995 \psi' > 0.2174$ olması yeter. $x \le 4$ için 2. madde $0.995 \psi' > 0.995 \cdot \frac14 > 0.248$ verir. $x \ge 4$ için $\psi(x) \ge \psi(4) = \frac{11}{6} - \gamma > 1.25$ ve $0.945 \psi^2 > 1.4$'tür. @pit:gmfn-convex-not-enough içindeki $f''/\Gamma$ formülünde $\Gamma''/\Gamma = \psi^2 + \psi'$ ve $\Gamma'/\Gamma = \psi$'dir. Demek ki $f''/\Gamma$ en az iki tarafın farkı kadardır ve $f'' > 0$'dır.
:::

::: solution exr:gmfn-p-ellipsoids
1. $x_i = r_i y_i$ dönüşümü $B_p^d$'yi kümenin üzerine götürür ve hacimleri $r_1 \cdots r_d$ ile çarpar (@thm:linear-change-volume). Demek ki hacim $r_1 \cdots r_d \cdot \big( 2\Gamma(1 + \frac1p) \big)^d / \Gamma(1 + \frac dp)$'dir.
2. @cor:gmfn-p-balls sonucunun ispatında $x_i = u_i^{1/p_i}$ değişken değiştirmesini yaparız. Koordinatları pozitif olan parçanın hacmi $\prod_i \frac{1}{p_i} \int_{S_d} \prod_i u_i^{1/p_i - 1} \, du = \prod_i \frac{1}{p_i} \Gamma(\frac{1}{p_i}) \, / \, \Gamma(1 + \sum_i \frac{1}{p_i})$'dir. $2^d$ ile çarparız.
3. $p_1 = 2$ ve $p_2 = 4$ ile alan $4 \, \Gamma(\frac32) \Gamma(\frac54) / \Gamma(\frac74) = 3.4960767$'dir. Ayrıca alan $4 \int_0^1 \sqrt{1 - y^4} \, dy$'dir. $u = y^4$ ile bu, $B(\frac14, \frac32) = \Gamma(\frac14) \Gamma(\frac32) / \Gamma(\frac74)$'tür ve $\Gamma(\frac14) = 4 \Gamma(\frac54)$'tür.
:::

::: solution exr:gmfn-modulus
1. $|\Gamma(x + iy)| \le \int_0^\infty e^{-t} |t^{x + iy - 1}| \, dt = \int_0^\infty e^{-t} t^{x-1} \, dt = \Gamma(x)$.
2. @thm:gmfn-rational-product teoremini $a = (x + iy, x - iy)$ ve $b = (x, x)$ ile kullanırız. $n$ numaralı çarpan $\frac{(n + x)^2 + y^2}{(n + x)^2}$'dir. Değer $\frac{\Gamma(x)^2}{\Gamma(x + iy) \Gamma(x - iy)}$'dir ve $\Gamma(x - iy)$, $\Gamma(x + iy)$'nin eşleniğidir. Bütün çarpanlar en az 1'dir ve $y \ne 0$ için 1'den büyüktür. Demek ki eşitlik yalnızca $y = 0$ için vardır.
:::

::: solution exr:gmfn-entire-solutions
1. $P = F \cdot \frac1\Gamma$ olsun. $\frac1\Gamma$ bir tam fonksiyon olduğundan bu da tam fonksiyondur. $z$, $\{0, -1, -2, \dots\}$ içinde değilse $\Gamma(z + 1) = z \Gamma(z)$ eşitliği $P(z + 1) = \frac{z F(z)}{z \Gamma(z)} = P(z)$ verir. Süreklilikten dolayı bu her $z$ için geçerlidir. $\frac1\Gamma$ 0 noktasında 0 olduğundan $P(0) = 0$'dır ve periyottan dolayı $P$ bütün tam sayılarda 0'dır.
2. $F = \Gamma P$ olsun. $\Gamma$'nın kutupları basittir ve $P$ bunların her birinde 0'dır. Demek ki $F$'nin tekil noktaları kaldırılabilirdir (@thm:laur-riemann-removable) ve $F$ bir tam fonksiyondur. $F(z + 1) = z F(z)$ kuralı kutupların dışında, süreklilikten dolayı da her yerde geçerlidir. $F(z) = \Gamma(z) \sin 2\pi z$ bir örnektir.
3. Teorem $F = F(1) \Gamma$ verir ve $F(1) = \Gamma(1) P(1) = 0$'dır. Demek ki $F = 0$'dır. Tam fonksiyon olan ve 0'dan farklı olan her çözüm şeritte sınırsızdır.
:::

::: solution exr:gmfn-gauss-error
1. $k \ge 2$ için $\frac{L_k(x)}{L_{k-1}(x)} = \Big( \frac{k}{k - 1} \Big)^x \frac{k}{x + k} = \big( 1 - \frac1k \big)^{-x} \big( 1 + \frac xk \big)^{-1}$'dir. $n < k \le N$ üzerinden çarpımı alır ve $N \to \infty$ alırız. O zaman @eq:gz-gauss gereğince $L_N(x) \to \Gamma(x)$'tir.
2. $k$ numaralı çarpanın logaritması şudur:
$$ -x \ln \Big( 1 - \frac1k \Big) - \ln \Big( 1 + \frac xk \Big) = \frac xk + \frac{x}{2k^2} - \frac xk + \frac{x^2}{2k^2} + O \Big( \frac{1}{k^3} \Big) = \frac{x(x + 1)}{2k^2} + O \Big( \frac{1}{k^3} \Big) . $$
Burada $\sum_{k > n} k^{-3} = O(n^{-2})$'dir. $\int_{n+1}^\infty t^{-2} \, dt \le \sum_{k > n} k^{-2} \le \int_n^\infty t^{-2} \, dt$ olduğundan $\sum_{k > n} k^{-2} = \frac1n + O(n^{-2})$'dir. Demek ki $\ln \frac{\Gamma(x)}{L_n(x)} = \frac{x(x + 1)}{2n} + O(n^{-2})$'dir ve bunun üsteli formülü verir.
3. $x = \frac12$ ve $n = 100$ için düzeltme $1 + \frac{3/4}{200} = 1.00375$ çarpanıdır. Bu, $1.7658416 \cdot 1.00375 = 1.7724635$ verir. Hata $9.6 \cdot 10^{-6}$'dır. $L_{100}(\frac12)$'nin kendi hatası $6.6 \cdot 10^{-3}$'tür.
:::

::: solution exr:gmfn-kummer
1. $\ln \Gamma(x) = \ln \Gamma(x + 1) - \ln x$ olduğundan fonksiyon integrallenebilirdir. Her $x \in (0, 1)$'in yakınında sürekli türevlenebilirdir, dolayısıyla orada sınırlı değişimlidir. Periyot $2\pi$ yerine 1 alınarak @thm:fejr-jordan gereğince Fourier serisi $\ln \Gamma(x)$'e yakınsar. Sabit terim, @exr:gmfn-raabe alıştırmasına göre, $\int_0^1 \ln \Gamma = \frac12 \ln 2\pi$'dir.
2. Katsayı $a_n = 2 \int_0^1 \ln \Gamma(x) \cos 2\pi n x \, dx$'tir. $x \mapsto 1 - x$ değişken değiştirmesi kosinüsü değiştirmez. Demek ki $a_n = \int_0^1 \big( \ln 2\pi - \ln (2 \sin \pi x) \big) \cos 2\pi n x \, dx = -\int_0^1 \ln (2 \sin \pi x) \cos 2\pi n x \, dx$'tir. Kısmi integrasyon yaparız. İki uçta da $\sin 2\pi n x \cdot \ln (2 \sin \pi x) \to 0$ olduğundan sınır terimleri 0'dır. Demek ki, içindeki kosinüslerin integrali 0 olan özdeşlik gereğince, $a_n = \frac{1}{2\pi n} \int_0^1 \pi \cot \pi x \, \sin 2\pi n x \, dx = \frac{1}{2n}$'dir. Özdeşlik, $2 \sin \pi x \cos 2\pi k x = \sin (2k + 1) \pi x - \sin (2k - 1) \pi x$ eşitliğinden ve $k$ üzerinden bir toplamdan çıkar.
3. @exr:gmfn-log-integral alıştırmasına göre $\varepsilon \to 0$ ve $R \to \infty$ iken $\int_\varepsilon^R \frac{\cos t - e^{-t}}{t} \, dt \to 0$ olması yeter. Kontur gerçek eksende $\varepsilon$'dan $R$'ye, $|z| = R$ üzerinde $iR$'ye, sanal eksende $i\varepsilon$'a ve $|z| = \varepsilon$ üzerinde $\varepsilon$'a geri gitsin. $e^{iz}/z$ fonksiyonu içeride holomorftur, dolayısıyla
$$ \int_\varepsilon^R \frac{e^{it}}{t} \, dt + A_R - \int_\varepsilon^R \frac{e^{-s}}{s} \, ds + A_\varepsilon = 0 . $$
Büyük yay üzerindeki $A_R$ integralinin modülü en çok $\int_0^{\pi/2} e^{-R \sin \theta} \, d\theta \to 0$'dır. Küçük yay üzerindeki $A_\varepsilon$ integrali $-\frac{i\pi}{2}$'ye yakınsar. Bu sanaldır, dolayısıyla gerçek kısımlar iddiayı verir.
4. $b_n = 2 \int_0^1 \ln \Gamma(x) \sin 2\pi n x \, dx$ olsun. İpucundaki seri $[0, 1]$ üzerinde düzgün yakınsar, dolayısıyla terim terim integral alırız. $\int_0^1 x \sin 2\pi n x \, dx = -\frac{1}{2\pi n}$ ve $\ln (1 + \frac xk) = \ln (k + x) - \ln k$ eşitliklerini kullanırız. $\ln k$ sayısı 0 integralini verir ve $\ln (k + x)$'in $(0, 1)$ üzerindeki integralleri tek bir integralde birleşir:
$$ \frac{b_n}{2} = \frac{\gamma}{2\pi n} - \lim_{N \to \infty} \Big( \frac{1}{2\pi n} \sum_{k=1}^{N-1} \frac1k + \int_0^N \ln y \, \sin 2\pi n y \, dy \Big) . $$
$M = 2\pi n N$ ve $v = 2\pi n y$ olsun. Sinüsün tam periyotlar üzerindeki integrali 0'dır, dolayısıyla son integral $\frac{1}{2\pi n} \int_0^M \ln v \, \sin v \, dv$'dir. $1 - \cos v$ ilkeliyle kısmi integrasyon, $\cos M = 1$ olduğundan, $-\frac{1}{2\pi n} \int_0^M \frac{1 - \cos v}{v} \, dv$ verir. 3. maddeye göre buradaki integral $\ln M + \gamma + o(1)$'dir. Demek ki
$$ \frac{b_n}{2} = \frac{1}{2\pi n} \lim_{N \to \infty} \big( \gamma - H_{N-1} + \ln (2\pi n N) + \gamma \big) = \frac{\gamma + \ln 2\pi n}{2\pi n} , $$
çünkü $H_{N-1} - \ln N \to \gamma$'dır. Bu, @eq:gmfn-kummer içindeki katsayıdır.
:::

::: solution exr:gmfn-lemniscate
1. $x = \cos \varphi$ ile $1 - x^4 = \sin^2 \varphi \, (1 + \cos^2 \varphi)$'dir, dolayısıyla $\int_0^1 \frac{dx}{\sqrt{1 - x^4}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 + \cos^2 \varphi}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{2 - \sin^2 \varphi}} = \frac{1}{\sqrt2} K \big( \frac{1}{\sqrt2} \big)$. @exr:gmfn-quartic-integral alıştırmasına göre $K(\frac{1}{\sqrt2}) = \sqrt2 \cdot \frac{\Gamma(1/4)^2}{4 \sqrt{2\pi}} = \frac{\Gamma(1/4)^2}{4\sqrt\pi}$'dir. Bu değer, bir kafesin yarım periyodu olarak [@olver2026, Kısım 23.5(iii)] içindedir.
2. $1 - \frac12 \sin^2 \theta = \cos^2 \theta + \frac12 \sin^2 \theta$'dır. Demek ki $a = 1$ ve $b = \frac{1}{\sqrt2}$ ile @thm:ell-agm-period, $K(\frac{1}{\sqrt2}) = \frac{\pi}{2 M(1, 1/\sqrt2)}$ verir. Buna göre $M(1, \frac{1}{\sqrt2}) = \frac{2\pi \sqrt\pi}{\Gamma(1/4)^2}$'dir.
3. Adımlar şunlardır:
$$ \begin{aligned} (a_1, b_1) &= (0.853553390593, 0.840896415254) , \\ (a_2, b_2) &= (0.847224902923, 0.847201266747) , \\ (a_3, b_3) &= (0.847213084835, 0.847213084753) . \end{aligned} $$
$a_3$ ve $b_3$ sayıları 9 basamağa kadar uyuşur ve ortalamaları $0.847213084794$'tür. Demek ki $\Gamma(\frac14) = \big( 2\pi^{3/2} / 0.847213084794 \big)^{1/2} = 3.6256099082$'dir.
:::

::: solution exr:gmfn-contour-compute
1. $|S_n - 1/\Gamma(z)|$ hataları $1.0$, $5.9 \cdot 10^{-4}$, $2.2 \cdot 10^{-7}$ ve $7.0 \cdot 10^{-11}$'dir.
2. $\mu = 5.45$ ve $h = 0.185$ için hata $8.0 \cdot 10^{-12}$'dir. $2 \le \mu < 8$ ve $0.1 \le h < 0.35$ olan ızgarada en iyi çift budur.
3. Daha büyük bir $n$ yalnızca toplamın uçlarından gelen hatayı yok eder. Kuralın, adımı $h = \frac14$ iken bütün doğru üzerindeki hatası kalır. Bu hata $\mu$, $h$ ve $z$'ye bağlıdır, $n$'ye bağlı değildir.
:::

::: solution exr:gmfn-lean
1. $n = 0$ için iddia $f(1) = 1$'dir. Adım $f(n + 1 + 1) = (n + 1) f(n + 1) = (n + 1) \cdot n!$'dir.
2. Mathlib'in teoremi $(0, \infty)$ üzerinde $f = \Gamma$ verir. Teoremin hipotezleri, @thm:gmfn-bohr-mollerup teoreminin üç hipotezi ile pozitifliktir.

```lean
import Mathlib.Analysis.SpecialFunctions.Gamma.BohrMollerup
import Mathlib.Analysis.SpecialFunctions.Gaussian.GaussianIntegral

open Real Set

theorem natural_values (f : ℝ → ℝ) (h1 : f 1 = 1)
    (hf : ∀ x : ℝ, 0 < x → f (x + 1) = x * f x) (n : ℕ) :
    f (n + 1) = n.factorial := by
  induction n with
  | zero => simpa using h1
  | succ n ih =>
    have h := hf (n + 1) (by positivity)
    rw [ih] at h
    push_cast [Nat.factorial_succ]
    exact h

theorem half_value (f : ℝ → ℝ) (h1 : f 1 = 1)
    (hf : ∀ x : ℝ, 0 < x → f (x + 1) = x * f x)
    (hpos : ∀ x : ℝ, 0 < x → 0 < f x)
    (hconv : ConvexOn ℝ (Ioi 0) (log ∘ f)) :
    f (1 / 2) = √π := by
  have h : EqOn f Gamma (Ioi 0) :=
    eq_Gamma_of_log_convex hconv (fun {y} hy => hf y hy)
      (fun {y} hy => hpos y hy) h1
  rw [h (show (0 : ℝ) < 1 / 2 by norm_num), Gamma_one_half_eq]
```
:::
