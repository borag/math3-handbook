---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/solutions.md
source_hash: "a3dfbee5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:opol-opening
1. $x^4$ için Simpson kuralı $\frac13(1 + 0 + 1) = \frac23$ verir. Öteki kural doğru değeri, $2 \cdot \frac59 \cdot \frac{9}{25} = \frac25$'i verir. $x^6$ için $2 \cdot \frac59 \cdot \frac{27}{125} = \frac{6}{25} = 0.24$ verir ve integral $\frac27 = 0.2857\ldots$'dir.
2. Aralığı 1 kadar kaydırırız. Düğümler $1$ ve $1 \pm \sqrt{3/5}$'tir; ağırlıklar $\frac89$, $\frac59$ ve $\frac59$ olarak kalır.
3. $f(x) = (x - x_1)^2 (x - x_2)^2 (x - x_3)^2$ için kural 0 verir, integral ise pozitiftir.
:::

::: answer chk:opol-recurrence
1. $p_0 = s_0^{-1/2}$ ve $b_0 = \int x \, p_0^2 \, d\mu = \frac{s_1}{s_0}$'dır. Demek ki $b_0$ kütle merkezidir.
2. Yeni polinomlar $p_n \big( \frac{x - t}{s} \big)$'dir. Yeni sayılar $s \, a_n$ ve $s \, b_n + t$'dir.
3. $p_0, \dots, p_{N-1}$ polinomları vardır. Sonraki $\pi_N$ polinomu, desteğin $N$ noktası üzerinden $x - x_i$'lerin çarpımıdır. Normu 0'dır, dolayısıyla ona bölemeyiz.
:::

::: answer chk:opol-zeros
1. $p_1$'in sıfırı $b_0$'dır. $b_0 = b_1 = 0$ için $p_2$'nin sıfırları $J_2$'nin $\pm a_1$ özdeğerleridir.
2. Hayır. Ortak bir sıfırda @eq:opol-wronskian eşitsizliğinin sol tarafı 0 olurdu.
3. Bütün sıfırlar $(0, 1)$ içindedir. $(\frac13, \frac12)$ aralığının ölçüsü 0'dır, dolayısıyla @ex:opol-gap gereğince en çok bir sıfır içerir.
:::

::: answer chk:opol-quadrature
1. $p_j \, p_k$'nin derecesi en çok $2n - 2$'dir ve kural $2n - 1$. dereceye kadar kesindir.
2. Hayır. $f(x) = 5x^4 - 3x^2$ ve Legendre ağırlığı için integral 0'dır. Bir düğümlü kural $2f(0) = 0$ verir. $\pm\frac{1}{\sqrt3}$ düğümleri olan iki düğümlü kural $2 \big( \frac59 - 1 \big) = -\frac89$ verir.
3. Fazla küçüktür, çünkü @eq:opol-gauss-error eşitliğinin sağ tarafı pozitiftir.
:::

::: answer chk:opol-favard
1. @ex:opol-chebyshev içindeki, $(-1, 1)$ üzerindeki $\frac{dx}{\pi \sqrt{1 - x^2}}$ ölçüsü. Diziler sınırlıdır, dolayısıyla tek ölçü budur.
2. Kütle sonsuza kaçabilirdi ve desteği sınırlı bir fonksiyon bunu görmez. O zaman limit ölçünün kütlesi ya da momentleri daha küçük olabilirdi. $s_{2m+2}/R$ sınırı, $m$. mertebeden momentin $(-R, R]$ dışındaki parçasının aynı anda bütün $N$'ler için küçük olduğunu söyler.
3. Hayır. İki kural her $n$ için aynıdır, integraller ise 0 ve $\int_0^\infty w_0(x) \sin^2(2\pi \ln x) \, dx > 0$'dır. Demek ki iki limitin en az biri yanlıştır.
:::

::: answer chk:opol-completeness
1. Evet. Destek $\{1, \frac12, \frac13, \dots\} \cup \{0\}$'dır ve bu kompakt bir kümedir.
2. $x^{-\ln x} = e^{-(\ln x)^2}$ sayısı $e^{-cx}$'ten daha yavaş azalır. Demek ki her $c > 0$ için $\int e^{cx} \, w_0 \, dx = \infty$'dur ve $\Phi$'nin holomorf olduğu bir şerit yoktur.
3. Parseval özdeşliği gereğince toplam $\int_{-1}^1 f^2 \, dx = 2$'dir, çünkü $\int P_n^2 \, dx = \frac{2}{2n+1}$'dir.
:::

::: answer chk:opol-classical
1. $\sqrt{1 - x^2} \, dx$ ölçüsü. Tablonun ikinci satırı $\lambda = 1$ ile $a_n = \frac12$ verir.
2. $P_1^{(\alpha,\beta)}(x) = \alpha + 1 - (\alpha + \beta + 2) \frac{1 - x}{2}$'dir. Sıfırı $\frac{\beta - \alpha}{\alpha + \beta + 2}$'dir ve bu, $b_0$'dır.
3. $\alpha = -1$ için $(1 - x)^{-1} (1 + x)^\beta$ ağırlığı integrallenebilir değildir. Ayrıca $w \varphi$, $x = 1$'de 0'a yakınsamaz, dolayısıyla sınır terimleri kalır.
:::

::: answer chk:opol-generating
1. $C_0 = 1$ ve $C_1 = 2\lambda x$ ile $n = 1$ durumu $2 C_2 = 2(1 + \lambda) x \cdot 2\lambda x - 2\lambda$ verir. Demek ki $C_2^{(\lambda)}(x) = 2\lambda(\lambda + 1) x^2 - \lambda$'dır.
2. @eq:opol-gen-hermite eşitliğinde $x$ ve $r$ yerine $-x$ ve $-r$ koyarız. Demek ki $H_n(-x) = (-1)^n H_n(x)$'tir. $x = 0$ için @eq:opol-gen-laguerre eşitliğinin sağ tarafı $(1 - r)^{-\alpha-1}$'dir, dolayısıyla $L_n^{(\alpha)}(0) = \frac{(\alpha+1)_n}{n!}$'dir.
3. Değer $(1 - r^2)^{-1/2} \exp \big( \frac{2x^2 r}{1 + r} \big)$'dir. $r \to 1$ iken $\infty$'a ıraksar.
:::

::: answer chk:opol-asymptotics
1. $m$ tam sayılarıyla $\theta = \frac{(m + \frac34) \pi}{n + \frac12}$'dir. Aralarındaki uzaklık $\frac{\pi}{n + 1/2}$'dir. Bu, @prop:opol-legendre-spacing içindeki sınırdır, dolayısıyla sınıra limitte ulaşılır.
2. Burada $P_n^{(-1/2,-1/2)} = \frac{(1/2)_n}{n!} \, T_n$ ve $T_n(\cos\frac zn) = \cos z$'dir. $n^{1/2} \frac{(1/2)_n}{n!}$ çarpanı $\frac{1}{\Gamma(1/2)} = \frac{1}{\sqrt\pi}$'ye yakınsar. Demek ki $(z/2)^{1/2} J_{-1/2}(z) = \frac{\cos z}{\sqrt\pi}$'dir ve $z > 0$ için $J_{-1/2}(z) = \sqrt{\frac{2}{\pi z}} \cos z$ elde ederiz.
3. $\mu$ ve $c > 0$ ile $c\mu$ ölçülerinin matrisi aynıdır. Ağırlıkların toplamı $\mu(\mathbb{R})$'dir, dolayısıyla ağırlıklar bu sayıyı gerektirir.
:::

::: answer chk:opol-link-numerical-integration
1. $\alpha_k = b_k = 0$ ve $\beta_k = a_k^2 = \frac{k^2}{4k^2 - 1}$.
2. Çift mertebeden türevler pozitiftir, dolayısıyla Gauss kuralı fazla küçüktür. Mertebesi tek sayı olan türevler negatiftir. 1'deki düğüm için $x - 1$ çarpanı da negatiftir, dolayısıyla hata pozitiftir ve Radau kuralı fazla küçüktür. $-1$'deki düğüm için $x + 1$ çarpanı pozitiftir ve kural fazla büyüktür.
:::

## Çözümler

::: solution exr:opol-first-three
Momentler $s_n = \frac{1}{n+1}$'dir. Demek ki $p_0 = 1$ ve $\pi_1 = x - \frac12$'dir. Sonra,
$$ \int_0^1 (x - \tfrac12)^2 \, dx = \tfrac{1}{12} , \qquad \text{dolayısıyla} \quad p_1 = \sqrt{12} \, (x - \tfrac12) = \sqrt3 \, (2x - 1) . $$
$\pi_2 = x^2 + bx + c$ için iki koşul $\frac13 + \frac b2 + c = 0$ ve $\frac14 + \frac b3 + \frac c2 = 0$'dır. Bunlar $b = -1$ ve $c = \frac16$ verir. Son olarak $\int_0^1 (x^2 - x + \frac16)^2 \, dx = \frac{1}{180}$'dir ve
$$ p_2 = \sqrt{180} \, \big( x^2 - x + \tfrac16 \big) = \sqrt5 \, (6x^2 - 6x + 1) . $$
Genel olarak @ex:opol-legendre-recurrence ve $x$'in afin bir değişimi gereğince $p_n(x) = \sqrt{2n + 1} \; P_n(2x - 1)$'dir.
:::

::: solution exr:opol-two-nodes
Düğümler $P_2(x) = \frac12 (3x^2 - 1)$'in $\pm\frac{1}{\sqrt3}$ sıfırlarıdır. Simetri gereğince ağırlıklar eşittir ve toplamları 2'dir. Demek ki kural $f(-\frac{1}{\sqrt3}) + f(\frac{1}{\sqrt3})$'tür. $p_2 = \sqrt{5/2} \, P_2$'nin baş katsayısı $\kappa_2 = \sqrt{5/2} \cdot \frac32$'dir, dolayısıyla $\kappa_2^2 = \frac{45}{8}$'dir. @thm:opol-gauss-error gereğince integral eksi kural şudur:
$$ \frac{f^{(4)}(\xi)}{4! \cdot 45/8} = \frac{f^{(4)}(\xi)}{135} . $$
Kontrol: $x^4$ için bu, $\frac{24}{135} = \frac{8}{45}$'tir ve $\frac25 - \frac29 = \frac{8}{45}$'tir.
:::

::: solution exr:opol-symmetric
$(-1)^n p_n(-x)$ polinomlarının baş katsayıları $\kappa_n > 0$'dır. $\mu$'nün simetrisi gereğince
$$ \int p_m(-x) \, p_n(-x) \, d\mu(x) = \int p_m \, p_n \, d\mu , $$
eşitliği geçerlidir, dolayısıyla bunlar ortonormaldir. @thm:opol-recurrence içindeki teklik gereğince bunlar $p_n$'lerdir. O zaman $p_n^2$ çift, $x \, p_n(x)^2$ tek fonksiyondur ve onun $b_n$ integrali 0'dır.

Şimdi bütün $b_n$'ler 0 olsun. İddia $p_{-1} = 0$ ve $p_0$ için doğrudur. $n - 1$ ve $n$ için doğruysa $a_{n+1} \, p_{n+1}(-x) = -x \, p_n(-x) - a_n \, p_{n-1}(-x) = (-1)^{n+1} \big( x \, p_n(x) - a_n \, p_{n-1}(x) \big)$'tir. Bu, $(-1)^{n+1} a_{n+1} \, p_{n+1}(x)$'tir.
:::

::: solution exr:opol-semicircle
$U_n(\cos\theta) = \frac{\sin((n+1)\theta)}{\sin\theta}$ olsun. Sinüs fonksiyonunun toplam formülü $2\cos\theta \sin((n+1)\theta) = \sin((n+2)\theta) + \sin(n\theta)$ verir, dolayısıyla $U_0 = 1$ ve $U_{-1} = 0$ ile $2x \, U_n = U_{n+1} + U_{n-1}$'dir. Demek ki $U_n$, baş katsayısı $2^n > 0$ olan $n$. dereceden bir polinomdur. $x = \cos\theta$ ile, yön farkıyla, $\sqrt{1 - x^2} \, dx = \sin^2\theta \, d\theta$'dır ve
$$ \frac2\pi \int_{-1}^1 U_m \, U_n \sqrt{1 - x^2} \, dx = \frac2\pi \int_0^\pi \sin((m+1)\theta) \sin((n+1)\theta) \, d\theta . $$
Bu, $m = n$ için 1, $m \ne n$ için 0'dır. Demek ki $p_n = U_n$'dir. İndirgeme bağıntısı $x \, p_n = \frac12 p_{n+1} + \frac12 p_{n-1}$'dir, dolayısıyla bütün $n \ge 1$ için $a_n = \frac12$ ve $b_n = 0$'dır.
:::

::: solution exr:opol-least-norm
1. Baş katsayısı 1 olan $n$. dereceden bir $q$ polinomunun biçimi $q = \frac{1}{\kappa_n} p_n + \sum_{j<n} c_j \, p_j$'dir. Demek ki $\int |q|^2 \, d\mu = \frac{1}{\kappa_n^2} + \sum_{j<n} |c_j|^2$'dir. Bütün $c_j$'ler 0 ise bu en küçüktür. Norm o zaman $\frac{1}{\kappa_n}$'dir.
2. Legendre ağırlığı için $\kappa_3 = \sqrt{7/2} \cdot \frac52$'dir, dolayısıyla $\kappa_3^2 = \frac{175}{8}$'dir. En küçük değer, $x^3 - \frac35 x$ polinomu için $\frac{8}{175}$'tir.
:::

::: solution exr:opol-quasi
$c = 0$ için bu, @thm:opol-zeros teoremidir. $c \ne 0$, $r = p_{n+1} + c \, p_n$ ve $y_1 < \dots < y_{n+1}$, $p_{n+1}$'in sıfırları olsun. O zaman $r(y_j) = c \, p_n(y_j)$'dir. @eq:opol-wronskian gereğince $p_{n+1}'(y_j) \, p_n(y_j) > 0$'dır, dolayısıyla $p_n(y_j)$'lerin işaretleri almaşıktır. Demek ki $r$'nin $n$ tane $(y_j, y_{j+1})$ aralığının her birinde bir sıfırı vardır ve bunlar desteği içeren en küçük aralığın içindedir.

Bir sıfır daha $[y_1, y_{n+1}]$'in dışındadır. $y_{n+1}$'de $p_{n+1}' > 0$'dır, dolayısıyla $p_n(y_{n+1}) > 0$'dır. $c < 0$ ise $r(y_{n+1}) < 0$'dır ve $x \to \infty$ iken $r(x) \to \infty$'dur, dolayısıyla sağda bir sıfır vardır. $y_1$'de $p_n$'nin işareti $(-1)^n$'dir. $c > 0$ ise $r(y_1)$'in işareti $(-1)^n$'dir ve $x \to -\infty$ için $r$'nin işareti $(-1)^{n+1}$'dir, dolayısıyla solda bir sıfır vardır. $n + 1$ farklı gerçek sıfır bulduk ve derece $n + 1$'dir.
:::

::: solution exr:opol-determinant
$n \ge 1$ için $(s_{i+j})$ matrisi gerçek ve simetriktir ve @eq:opol-moment-condition gereğince karesel biçimi 0 dışındaki bütün vektörler için pozitiftir. Demek ki bütün özdeğerleri pozitiftir (@thm:spectral-real) ve $D_n > 0$'dır.

$\Delta(x)$ büyük determinant olsun. Onu son satıra göre açarız. Bir polinomdur ve $x^n$'nin katsayısı $D_n$'dir. Son satırı $x^k$ ile çarpar ve integral alırız. Demek ki $\int x^k \, \Delta \, d\mu$, son satırı $s_k, s_{k+1}, \dots, s_{k+n}$ olan determinanttır. $k < n$ için iki satır eşittir ve değer 0'dır. $k = n$ için değer $D_{n+1}$'dir. Demek ki $\Delta$ daha düşük dereceli bütün polinomlara ortogonaldir ve
$$ \int \Delta^2 \, d\mu = D_n \int x^n \, \Delta \, d\mu = D_n \, D_{n+1} . $$
Demek ki $p_n = \Delta / \sqrt{D_n D_{n+1}}$'dir. Baş katsayı $\kappa_n = \sqrt{D_n/D_{n+1}}$'dir ve
$$ a_n^2 = \frac{\kappa_{n-1}^2}{\kappa_n^2} = \frac{D_{n-1} \, D_{n+1}}{D_n^2} \qquad (n \ge 1) . $$
:::

::: solution exr:opol-chebyshev-weights
$\theta_k = \frac{(2k-1)\pi}{2n}$ olsun. $T_0, \dots, T_{2n-1}$ polinomları, derecesi en çok $2n - 1$ olan polinomları gerer, dolayısıyla kuralı onlar için kontrol ederiz. $T_0 = 1$ için iki taraf da $\pi$'dir. $1 \le j \le 2n - 1$ için integral $\int_0^\pi \cos j\theta \, d\theta = 0$'dır. Toplam, bir geometrik serinin gerçek kısmıdır:
$$ \sum_{k=1}^n e^{ij\theta_k} = e^{ij\pi/(2n)} \, \frac{1 - e^{ij\pi}}{1 - e^{ij\pi/n}} = \frac{1 - (-1)^j}{e^{-ij\pi/(2n)} - e^{ij\pi/(2n)}} = \frac{i \, (1 - (-1)^j)}{2 \sin \frac{j\pi}{2n}} . $$
$0 < j < 2n$ olduğundan payda 0 değildir ve sayı saf sanaldır. Demek ki kosinüslerin toplamı 0'dır. Kural $2n - 1$. dereceye kadar kesindir ve @thm:opol-gauss teoreminin 3. maddesi gereğince Gauss kuralıdır.
:::

::: solution exr:opol-laguerre-derivative
@eq:opol-laguerre-sum eşitliğinin türevini alır ve $k = j + 1$ koyarız:
$$ \frac{d}{dx} L_n^{(\alpha)}(x) = -\sum_{k=1}^n \frac{(-x)^{k-1}}{(k-1)!} \cdot \frac{(\alpha + k + 1)_{n-k}}{(n-k)!} = -\sum_{j=0}^{n-1} \frac{(-x)^j}{j!} \cdot \frac{(\alpha + 1 + j + 1)_{n-1-j}}{(n-1-j)!} . $$
Son toplam $L_{n-1}^{(\alpha+1)}(x)$'tir. İkinci bir yol: @eq:opol-gen-laguerre eşitliğinin $x$'e göre türevi, sağ tarafı $\frac{-r}{1 - r}$ ile çarpar.
:::

::: solution exr:opol-hermite-laguerre
$q$, derecesi $2n$'den küçük olan bir polinom olsun. $\int_{-\infty}^\infty L_n^{(-1/2)}(x^2) \, q(x) \, e^{-x^2} \, dx = 0$ olduğunu gösteriyoruz. $q$'nun tek fonksiyon olan kısmı 0 verir. Çift fonksiyon olan kısım, derecesi $n$'den küçük olan bir $r$ polinomuyla $r(x^2)$'dir. $t = x^2$ ile
$$ \int_{-\infty}^\infty L_n^{(-1/2)}(x^2) \, r(x^2) \, e^{-x^2} \, dx = \int_0^\infty L_n^{(-1/2)}(t) \, r(t) \, t^{-1/2} e^{-t} \, dt = 0 . $$
Demek ki $L_n^{(-1/2)}(x^2)$, $H_{2n}$'nin bir katıdır. Baş katsayısı $\frac{(-1)^n}{n!}$, $H_{2n}$'ninki $2^{2n}$'dir. Bu, çarpanı verir.

Aynı yolla $x \, L_n^{(1/2)}(x^2)$, derecesi $2n + 1$'den küçük olan bütün polinomlara ortogonaldir. Tek fonksiyon olan bir $q = x \, r(x^2)$ için integral $\int_0^\infty L_n^{(1/2)}(t) \, r(t) \, t^{1/2} e^{-t} \, dt = 0$'dır. Demek ki $H_{2n+1}(x) = (-1)^n \, 2^{2n+1} \, n! \; x \, L_n^{(1/2)}(x^2)$'dir.
:::

::: solution exr:opol-radau
1. $y_1, \dots, y_n$ ve $v_1, \dots, v_n$, $[-1, 1]$ üzerindeki $(1 + x) \, dx$ ölçüsü için Gauss kuralının düğümleri ve ağırlıkları olsun. Düğümler $P_n^{(0,1)}$'in sıfırlarıdır ve $(-1, 1)$ içindedir. $f$, derecesi en çok $2n$ olan bir polinom olsun. O zaman derecesi en çok $2n - 1$ olan bir $g$ polinomuyla $f(x) = f(-1) + (1 + x) \, g(x)$'tir ve
$$ \int_{-1}^1 f \, dx = 2f(-1) + \int_{-1}^1 g(x) \, (1 + x) \, dx = 2f(-1) + \sum_{k=1}^n v_k \, \frac{f(y_k) - f(-1)}{1 + y_k} . $$
Demek ki $y_k$'deki ağırlıkları $w_k = \frac{v_k}{1 + y_k} > 0$ ve $-1$'deki ağırlığı $w_0 = 2 - \sum w_k$ olan kural kesindir. $f(x) = \prod (x - y_k)^2$ için $w_0 \, f(-1) = \int f \, dx > 0$ der, dolayısıyla $w_0 > 0$'dır.
2. $n = 1$ için $\int_{-1}^1 (x + b)(1 + x) \, dx = \frac23 + 2b = 0$ olan $x + b$ polinomunun sıfırı $y_1 = \frac13$'tür. O zaman $v_1 = \int (1 + x) \, dx = 2$ ve $w_1 = \frac{2}{4/3} = \frac32$'dir. Demek ki kural $\frac12 f(-1) + \frac32 f(\frac13)$'tür. $1$, $x$ ve $x^2$ için $2$, $0$ ve $\frac23$ verir.
:::

::: solution exr:opol-lambda-end
1. Burada $p_j(1)^2 = (j + \frac12) \, P_j(1)^2 = j + \frac12$'dir. Demek ki $K_n(1, 1) = \sum_{j=0}^{n-1} (j + \frac12) = \frac{n(n-1)}{2} + \frac n2 = \frac{n^2}{2}$'dir.
2. $p(1) = 0$ için bu açıktır. $p(1) \ne 0$ ise @prop:opol-christoffel-function önermesini $p/p(1)$'e uygularız. Eşitlik tam olarak şunun katları için geçerlidir:
$$ K_n(1, x) = \sum_{j=0}^{n-1} \big( j + \tfrac12 \big) P_j(x) = \frac n2 \cdot \frac{P_{n-1}(x) - P_n(x)}{1 - x} . $$
Son adım, @eq:opol-legendre-ab ile Christoffel-Darboux formülüdür.
:::

::: solution exr:opol-quarter
$x = t^4$ koyar ve $\int_0^\infty t^{m} e^{-(1-i)t} \, dt = \frac{m!}{(1 - i)^{m+1}}$'i kullanırız:
$$ \int_0^\infty x^n e^{-x^{1/4}} \sin x^{1/4} \, dx = 4 \int_0^\infty t^{4n+3} e^{-t} \sin t \, dt = 4 \operatorname{Im} \frac{(4n + 3)!}{(1 - i)^{4n+4}} . $$
$(1 - i)^2 = -2i$ olduğundan $(1 - i)^4 = -4$'tür, dolayısıyla $(1 - i)^{4n+4} = (-4)^{n+1}$ gerçektir. İntegral 0'dır ve iki ağırlığın da momentleri $4 \, (4n + 3)!$'dir. İki ağırlık da $\ge 0$'dır.

$\sin x^{1/4}$ fonksiyonu sınırlıdır ve 0 değildir, dolayısıyla $L^2$'nin, bütün polinomlara ortogonal olan bir elemanıdır. Polinomlar yoğun değildir. Ağırlığı @thm:opol-complete kapsamaz, çünkü $x^{1/4}$, $cx$'ten daha yavaş büyür.
:::

::: solution exr:opol-turan
*Türev için iki formül.* $G(x, r)$, @eq:opol-gen-legendre eşitliğinin sol tarafı ve $\varrho = 1 - 2xr + r^2$ olsun. O zaman $\varrho \, \partial_x G = r \, G$ ve $\varrho \, \partial_r G = (x - r) \, G$'dir. Demek ki $(x - r) \, \partial_x G = r \, \partial_r G$ ve $\partial_x G - 2xr \, \partial_x G + r^2 \, \partial_x G = r \, G$'dir. $r^n$'nin ve $r^{n+1}$'in katsayıları şunlardır:
$$ x P_n' - P_{n-1}' = n P_n , \qquad P_{n+1}' - 2x P_n' + P_{n-1}' = P_n . $$
Toplamları $P_{n+1}' - x P_n' = (n + 1) P_n$'dir. $n$ yerine $n - 1$ ile bu, $P_n' = x P_{n-1}' + n P_{n-1}$'dir. Burada $P_{n-1}' = x P_n' - n P_n$ koyar ve $(1 - x^2) P_n' = n (P_{n-1} - x P_n)$ elde ederiz. $(n + 1) P_{n+1} + n P_{n-1} = (2n + 1) x P_n$ indirgeme bağıntısı, @eq:opol-gegenbauer-recurrence bağıntısının $\lambda = \frac12$ durumudur. Demek ki $P = P_n$ ile
$$ P_{n-1} = x P + \frac{1 - x^2}{n} \, P' , \qquad P_{n+1} = x P - \frac{1 - x^2}{n + 1} \, P' . $$

*Bölüm.* $N = n(n + 1)$ olsun. $\frac1n - \frac{1}{n+1} = \frac1N$ olduğundan şunu elde ederiz:
$$ P_n^2 - P_{n-1} P_{n+1} = (1 - x^2) \, E(x) , \qquad E = P^2 + \frac{(1 - x^2) P'^2 - x P P'}{N} . $$
$E'$ içinde $(1 - x^2) P'' = 2x P' - N P$'yi (@eq:frob-legendre-selfadjoint) kullanırız. $P P'$'lü terimler ve $N$ çarpanı sadeleşir ve
$$ N E' = x P'^2 - P P' - x P P'' . $$

*İşaret.* $x_1, \dots, x_n$, $P$'nin sıfırları olsun. O zaman $\frac{P'}{P} = \sum \frac{1}{x - x_k}$ ve $\frac{P'^2 - P P''}{P^2} = \sum \frac{1}{(x - x_k)^2}$'dir. Demek ki sıfırların dışında
$$ N E' = P^2 \sum_{k=1}^n \Big( \frac{x}{(x - x_k)^2} - \frac{1}{x - x_k} \Big) = P^2 \sum_{k=1}^n \frac{x_k}{(x - x_k)^2} . $$
Sıfırlar simetriktir. $x_k > 0$ ve $-x_k$ sıfırları birlikte şunu verir:
$$ \frac{x_k}{(x - x_k)^2} - \frac{x_k}{(x + x_k)^2} = \frac{4x \, x_k^2}{(x^2 - x_k^2)^2} \ge 0 \qquad (x \ge 0) . $$
Demek ki $[0, 1]$ üzerinde $E' \ge 0$'dır. $P$'nin bütün sıfırları basit olduğundan $x = 0$'da $E(0) = P(0)^2 + P'(0)^2/N > 0$'dır. Demek ki $[0, 1]$ üzerinde $E > 0$'dır ve $E$ çift fonksiyon olduğundan $[-1, 0]$ üzerinde de öyledir. İddia bundan çıkar. $x = \pm 1$'de $1 - x^2$ çarpanı 0'dır ve orada eşitlik geçerlidir.
:::

::: solution exr:opol-bochner
*Katsayılar.* $n = 0$ durumu $C = \nu_0$ verir. Demek ki $C$ sabittir ve onu çıkarabiliriz: $C = 0$ olsun. $n = 1$ durumu $B = \nu_1 p_1/\kappa_1$ verir; bu, derecesi en çok 1 olan bir polinomdur. $n = 2$ durumu $A p_2'' = \nu_2 p_2 - B p_2'$ verir, dolayısıyla $A$, derecesi en çok 2 olan bir polinomdur. $A = A_2 x^2 + A_1 x + A_0$ ve $B = B_1 x + B_0$ yazarız. $D p_n = \nu_n p_n$ içinde $x^n$'nin katsayıları $\nu_n = n \big( (n-1) A_2 + B_1 \big)$ verir.

*İki özdeşlik.* $p_n$'ler polinomların bir ortonormal tabanıdır ve $D$ onları gerçek sayılarla çarpar. Demek ki bütün gerçek polinomlar için $\int (Dp) \, q \, d\mu = \int p \, (Dq) \, d\mu$'dür. $q = 1$ ile $\int Dp \, d\mu = 0$ elde ederiz. Her $f$ polinomu bir $p'$ türevidir, dolayısıyla
$$ \int (A f' + B f) \, d\mu = 0 \qquad \text{bütün polinomlar için: } f . $$
Bu özdeşliğe (1) diyoruz. Sonra, $D(pq) = p \, Dq + q \, Dp + 2A p'q'$'dür. İntegral alırız. Sol taraf 0 verir ve ilk iki terim eşittir, dolayısıyla $\int p \, Dq \, d\mu = -\int A p' q' \, d\mu$'dür. Bu özdeşliğe (2) diyoruz.

*Momentler belirlenir.* $n \ge 1$ için $\nu_n \ne 0$ olduğunu gösteriyoruz. $\nu_n = 0$ olduğunu varsayalım ve $g = p_n' \ne 0$ olsun. O zaman $D p_n = 0$'dır ve (2), $q = p_n$ ile, bütün $p$'ler için $\int A \, p' g \, d\mu = 0$ verir. $p$'yi $p' = A g$ olacak biçimde seçeriz. Demek ki $\int A^2 g^2 \, d\mu = 0$ ve $A g = 0$'dır ve bu yanlıştır. Şimdi (1), $n \ge 1$ olmak üzere $f = x^{n-1}$ ile şudur:
$$ \frac{\nu_n}{n} \, s_n + \big( (n-1) A_1 + B_0 \big) \, s_{n-1} + (n - 1) \, A_0 \, s_{n-2} = 0 . $$
Bu özdeşliğe (3) diyoruz. Demek ki $A$, $B$ ve $s_0$ bütün momentleri, dolayısıyla bütün $p_n$'leri belirler. $s_0 = 1$ alırız. @prop:opol-classical-ode ve ispatı gereğince klasik bir aile, (1)'i kendi $A$ ve $B$'siyle sağlar. Demek ki $x$'in afin bir değişiminin ve sabit bir çarpanın $A$ ve $B$'yi klasik bir ailenin biçimine getirdiğini göstermek yeter.

*Durum 1: $A$ sabittir.* $D$'yi $A$'ya böleriz, dolayısıyla $A = 1$'dir. O zaman $B_1 = \nu_1 \ne 0$'dır. $f = B$ ile (1), $B_1 + \int B^2 \, d\mu = 0$ der, dolayısıyla $B_1 < 0$'dır. $B$'nin sıfırını 0'a taşır ve ölçeği değiştirir, $B = -2x$ elde ederiz. Bu, Hermite ailesidir.

*Durum 2: $A$'nın derecesi 1'dir.* Sıfırını 0'a taşırız. $x = ct$ ve bir çarpanla operatör, gerçek bir $a$ sayısıyla, $t \, \partial_t^2 + (B_1 c \, t + a) \, \partial_t$ olur. Burada $B_1 = \nu_1 \ne 0$'dır ve $c = -\frac{1}{B_1}$ seçeriz. Demek ki $A = x$ ve $B = a - x$'tir. O zaman (3), $s_1 = a$ ve $s_2 = a(a + 1)$ verir. Desteğin birden fazla noktası vardır, dolayısıyla $0 < \int (x - s_1)^2 \, d\mu = s_2 - s_1^2 = a$'dır. Bu, $\alpha = a - 1 > -1$ ile Laguerre ailesidir.

*Durum 3: $A$'nın iki farklı gerçek sıfırı vardır.* Onları $\pm 1$'e taşır ve çarpanı $A = 1 - x^2$ olacak biçimde seçeriz. Gerçek $a$ ve $b$ ile $B = b(1 - x) - a(1 + x)$ ve $s = a + b$ yazarız. O zaman $\nu_n = -n(n - 1 + s)$'dir, dolayısıyla bütün $i \ge 0$ tam sayıları için $s + i \ne 0$'dır. $M_{j,k} = \int (1 - x)^j (1 + x)^k \, d\mu$ olsun. $f = (1 - x)^j (1 + x)^k$ için (1) özdeşliği $(b + k) \, M_{j+1,k} = (a + j) \, M_{j,k+1}$ der. Ayrıca $M_{j+1,k} + M_{j,k+1} = 2 M_{j,k}$'dir. İkisi birlikte şunu verir:
$$ M_{j+1,k} = \frac{2(a + j)}{s + j + k} \, M_{j,k} , \qquad M_{j,k+1} = \frac{2(b + k)}{s + j + k} \, M_{j,k} . $$
$j \to \infty$ iken $M_{2j+2,0}/M_{2j,0} \to 4$'tür. Bir $\varrho > 2$ için $\mu(\{ |1 - x| \ge \varrho \}) = m > 0$ olduğunu varsayalım. O zaman bütün $j$'ler için $M_{2j,0} \ge m \, \varrho^{2j}$'dir ve $\varrho^2 > 4$ olduğundan bu bir çelişkidir. Demek ki destek $[-1, 3]$'ün içindedir. Aynı yolla $M_{0,2k}$, onun $[-3, 1]$'in içinde olduğunu gösterir. Demek ki destek $[-1, 1]$'in içindedir ve bütün $M_{j,k}$'ler pozitiftir. O zaman bütün $k$'ler için $\frac{a}{s + k} > 0$'dır ve büyük $k$ için bu, $a > 0$ der. Aynı yolla $b > 0$'dır. Bu, $\alpha = a - 1$ ve $\beta = b - 1$ ile Jacobi ailesidir.

*Durum 4: $A$'nın çift katlı bir sıfırı vardır.* $A = x^2$ alabiliriz. O zaman (3), $(n - 1 + B_1) \, s_n = -B_0 \, s_{n-1}$ der. Demek ki $s_{2n+2}/s_{2n} \to 0$'dır. Bir $\varrho > 0$ ile $\mu(\{ |x| \ge \varrho \}) = m > 0$ olduğunu varsayalım. O zaman $s_{2n} \ge m \varrho^{2n}$'dir ve bu bir çelişkidir. Demek ki destek $\{0\}$'dır, ama destek sonsuzdur. Bu durum ortaya çıkmaz.

*Durum 5: $A$'nın gerçek sıfırı yoktur.* $A = x^2 + 1$ alabiliriz. $n = 2m$ için (3) şunu der:
$$ (2m - 1 + B_1) \, s_{2m} + (2m - 1) \, s_{2m-2} = -B_0 \, s_{2m-1} . $$
$2|x|^{2m-1} \le x^{2m-2} + x^{2m}$'den, sağ taraf en çok $\frac{|B_0|}{2} (s_{2m-2} + s_{2m})$'dir. Büyük $m$ için soldaki iki çarpan da $\frac{|B_0|}{2}$'den büyüktür ve $s_{2m-2}, s_{2m} > 0$'dır. Bu bir çelişkidir, dolayısıyla bu durum ortaya çıkmaz.
:::

::: solution exr:opol-zeros-decrease
$w_\alpha(x) = (1 - x)^\alpha (1 + x)^\beta$ olsun ve $\pi(x, \alpha)$, baş katsayısına bölünmüş $P_n^{(\alpha,\beta)}$ olsun. @eq:opol-hypergeometric ve @eq:opol-jacobi-leading gereğince katsayıları $\alpha$'nın sürekli türevlenebilir fonksiyonlarıdır. Sıfırlar basittir, dolayısıyla kapalı fonksiyon teoremi (@thm:implicit-function) gereğince $x_k(\alpha)$ sıfırları sürekli türevlenebilirdir ve
$$ \partial_x \pi(x_k, \alpha) \, x_k'(\alpha) + \partial_\alpha \pi(x_k, \alpha) = 0 . $$

$\alpha_0$ ve $k$'yi sabit tutalım. $P(x) = \pi(x, \alpha_0)$, $x_j = x_j(\alpha_0)$ ve $q(x) = \frac{P(x)}{x - x_k}$ olsun. $q$'nun derecesi $n - 1$'dir, dolayısıyla bütün $\alpha > -1$ için $\int_{-1}^1 \pi(x, \alpha) \, q(x) \, w_\alpha(x) \, dx = 0$'dır. $\alpha_0$'da türev alırız. $[\alpha_1, \alpha_2] \subset (-1, \infty)$ içindeki $\alpha$ için integrandın türevi mutlak değerce en çok bir sabit çarpı $(1 - x)^{\alpha_1} \big( 1 + |\ln(1 - x)| \big) (1 + x)^\beta$'dır ve bu integrallenebilirdir. Demek ki integral işareti altında türev alabiliriz (@thm:mct-parameter-derivative):
$$ \int_{-1}^1 \partial_\alpha \pi(x, \alpha_0) \, q(x) \, w_{\alpha_0}(x) \, dx + \int_{-1}^1 P(x) \, q(x) \, \ln(1 - x) \, w_{\alpha_0}(x) \, dx = 0 . $$

*Birinci integral.* $\pi$'nin baş katsayısı 1'dir, dolayısıyla $\partial_\alpha \pi$'nin derecesi en çok $n - 1$'dir. $q$ ile çarpımın derecesi en çok $2n - 2$'dir ve $w_{\alpha_0}$ için Gauss kuralı kesindir. $j \ne k$ için $q(x_j) = 0$ ve $q(x_k) = P'(x_k)$'dir. Demek ki $\omega_k > 0$ ağırlığıyla integral şudur:
$$ \omega_k \, \partial_\alpha \pi(x_k, \alpha_0) \, P'(x_k) = -\omega_k \, P'(x_k)^2 \, x_k'(\alpha_0) . $$

*İkinci integral.* $\int P \, q \, w_{\alpha_0} \, dx = 0$ olduğundan logaritmadan $\ln(1 - x_k)$ sabitini çıkarabiliriz. Demek ki
$$ \omega_k \, P'(x_k)^2 \, x_k'(\alpha_0) = \int_{-1}^1 P(x)^2 \, \frac{\ln(1 - x) - \ln(1 - x_k)}{x - x_k} \, w_{\alpha_0}(x) \, dx . $$
$\ln(1 - x)$ fonksiyonu kesin azalandır, dolayısıyla bütün $x \ne x_k$ için bölüm negatiftir. Demek ki $x_k'(\alpha_0) < 0$'dır.
:::

::: solution exr:opol-carleman
$\mu$ ve $\nu$, @thm:opol-favard içindeki gibi, $p_n$'leri aynı olan iki ölçü olsun. İkisinin de toplam kütlesi 1'dir.

*$\frac{1}{x - z}$'nin katsayıları.* $z \notin \mathbb{R}$ olsun. $\frac{1}{x - z}$ fonksiyonu $\mathbb{R}$ üzerinde $\frac{1}{|\operatorname{Im} z|}$ ile sınırlıdır. $c_j(\mu) = \int \frac{p_j(x)}{x - z} \, d\mu(x)$ olsun. $S = \sum_{j \le n} c_j(\mu) \, p_j$ kısmi toplamı için $0 \le \int \big| \frac{1}{x - z} - S \big|^2 \, d\mu = \int \frac{d\mu}{|x - z|^2} - \sum_{j \le n} |c_j(\mu)|^2$'dir. Demek ki
$$ \sum_{j=0}^\infty |c_j(\mu)|^2 \le \frac{1}{|\operatorname{Im} z|^2} . $$
Öte yandan
$$ c_j(\mu) = \int \frac{p_j(x) - p_j(z)}{x - z} \, d\mu(x) + p_j(z) \, m_\mu(z) . $$
Birinci integrand $x$'in bir polinomudur, dolayısıyla $\mu$ ve $\nu$ aynı integrali verir. Demek ki $c_j(\mu) - c_j(\nu) = p_j(z) \, \big( m_\mu(z) - m_\nu(z) \big)$'dir.

*$m_\mu(z) \ne m_\nu(z)$ durumu.* O zaman $\sum |p_j(z)|^2 < \infty$'dur, çünkü karelerinin toplamı sonlu olan iki dizinin farkının da karelerinin toplamı sonludur. $p_j$'lerin katsayıları gerçektir, dolayısıyla $p_j(\overline z) = \overline{p_j(z)}$'dir. @eq:opol-cd formülü $x = z$ ve $y = \overline z$ ile şunu verir:
$$ \sum_{j=0}^n |p_j(z)|^2 = a_{n+1} \, \frac{\operatorname{Im} \big( p_{n+1}(z) \, \overline{p_n(z)} \big)}{\operatorname{Im} z} . $$
Sol taraf en az $p_0^2 = 1$'dir. Demek ki
$$ \frac{|\operatorname{Im} z|}{a_{n+1}} \le |p_{n+1}(z)| \, |p_n(z)| \le \tfrac12 \big( |p_{n+1}(z)|^2 + |p_n(z)|^2 \big) . $$
Sağ tarafın $n$ üzerinden toplamı sonludur, ama $\sum \frac{1}{a_{n+1}} = \infty$'dur. Bu bir çelişkidir. Demek ki $\mathbb{C} \setminus \mathbb{R}$ üzerinde $m_\mu = m_\nu$'dür.

*Ölçüye dönüş.* $y > 0$ için $\operatorname{Im} m_\mu(x + iy) = \int \frac{y}{(t - x)^2 + y^2} \, d\mu(t)$'dir. $c < d$ olsun. @thm:fub-tonelli gereğince
$$ \frac1\pi \int_c^d \operatorname{Im} m_\mu(x + iy) \, dx = \int \frac1\pi \Big( \arctan \frac{d - t}{y} - \arctan \frac{c - t}{y} \Big) \, d\mu(t) . $$
$y \to 0+$ iken integrand $c < t < d$ için 1'e, $t = c$ ve $t = d$ için $\frac12$'ye, öteki $t$'ler için 0'a yakınsar. Değerleri 0 ile 1 arasındadır. @thm:mct-dominated gereğince integral $\mu((c, d)) + \frac12 \mu(\{c\}) + \frac12 \mu(\{d\})$'ye yakınsar. Demek ki $\mu$'nün ya da $\nu$'nün nokta kütlesi olmayan bütün $c$ ve $d$'ler için $\mu((c, d]) = \nu((c, d])$ elde ederiz. Yalnızca sayılabilir çoklukta nokta dışarıda kalır. Keyfi $c < d$ için, $c$'ye ve $d$'ye azalarak yakınsayan izinli $c_i$ ve $d_i$ noktaları seçeriz. Demek ki bütün $c < d$ için $\mu((c, d]) = \nu((c, d])$'dir ve @thm:omeas-stieltjes gereğince $\mu = \nu$'dür.

Laguerre ağırlığı için $a_n = \sqrt{n(n + \alpha)}$, Hermite ağırlığı için $a_n = \sqrt{n/2}$'dir, dolayısıyla momentler bu ağırlıkları bütün ölçüler arasında belirler.
:::

::: solution exr:opol-freud
1. $w(x) = e^{-x^4}$ olsun. $p_n \, p_{n-1} \, w$'nin türevinin $\mathbb{R}$ üzerinde integralini alırız. Sonuç 0'dır, dolayısıyla
$$ \int p_n' \, p_{n-1} \, w \, dx + \int p_n \, p_{n-1}' \, w \, dx = 4 \int x^3 \, p_n \, p_{n-1} \, w \, dx . $$
İkinci integral 0'dır. Birincisinde $p_n'$'nün baş katsayısı $n \, \kappa_n$'dir, dolayısıyla değeri $n \frac{\kappa_n}{\kappa_{n-1}} = \frac{n}{a_n}$'dir. Sağ taraf için indirgeme bağıntısını üç kez kullanırız. Bütün $b_n$'ler 0'dır (@exr:opol-symmetric). $n - 1$ indisinden $n$'ye üç adımda gitmek için bir kez aşağı, iki kez yukarı gideriz. Üç sıralama $a_{n-1}^2 a_n$, $a_n^3$ ve $a_n a_{n+1}^2$ verir. Demek ki $\frac{n}{a_n} = 4 a_n (a_{n-1}^2 + a_n^2 + a_{n+1}^2)$'dir.
2. $t = x^4$ ile $s_0 = \frac12 \Gamma(\frac14)$ ve $s_2 = \frac12 \Gamma(\frac34)$ elde ederiz. Demek ki $a_1^2 = \frac{s_2}{s_0} = \frac{\Gamma(3/4)}{\Gamma(1/4)} = 0.337989120$'dir. Formül $a_2^2 = 0.401679660$, $a_3^2 = 0.505104232$ ve $a_4^2 = 0.578058150$ verir. @eq:opol-monic bağıntısından
$$ \pi_5(x) = x \big( x^4 - S x^2 + T \big) , \quad S = a_1^2 + a_2^2 + a_3^2 + a_4^2 , \quad T = a_1^2 a_3^2 + a_1^2 a_4^2 + a_2^2 a_4^2 . $$
Burada $S = 1.822831162$ ve $T = 0.598291302$'dir. Düğümler 0 ve $\pm\sqrt{(S \pm \sqrt{S^2 - 4T})/2}$'dir. Ağırlıklar $1/K_5(x_k, x_k)$'dir:

   | $x_k$ | $w_k$ |
   |---|---|
   | $0$ | $0.703541564$ |
   | $\pm 0.655248175$ | $0.483870590$ |
   | $\pm 1.180457958$ | $0.070761105$ |

   Ağırlıkların toplamı $1.812804954 = \frac12 \Gamma(\frac14)$'tür. @sec:opol-asymptotics kısmındaki `Gauss` fonksiyonu aynı sayıları verir.

3. İlk değerler iyidir. Ama hesaplanan $a_{25}^2$, $1.4435$ yerine $1.4451$'dir ve $a_{30}^2$, $1.581$ yerine yaklaşık $0.51$'dir. Sonraki değer $12.2$'dir. Formül, küçük bir hatayı her adımda $3$ ile $4$ dolayında bir çarpanla çarpar. Gerçek dizi $\sqrt{n/12}$ gibi yavaş büyür. Büyük bir $n$ için, bilinmeyen $a_{N+1}^2$'nin yerine $\sqrt{(N+1)/12}$ koyarak $a_1^2, \dots, a_N^2$ için denklemler birlikte çözülür.
:::

::: solution exr:opol-lean
İspat, iki adımlı bir tümevarımdır. $(x - b_{n+1}) \, p_{n+1}$ çarpımının baş katsayısı 1, derecesi $n + 2$'dir. Öteki terimin derecesi en çok $n$'dir, dolayısıyla bunu değiştirmez.

```lean
import Mathlib.Algebra.Polynomial.Monic
import Mathlib.Algebra.Polynomial.Degree.Lemmas
import Mathlib.Algebra.Polynomial.BigOperators
import Mathlib.Basic.Real.Basic

open Polynomial

theorem monic_of_recurrence (p : ℕ → ℝ[X]) (b c : ℕ → ℝ)
    (h0 : p 0 = 1) (h1 : p 1 = X - C (b 0))
    (h : ∀ n, p (n + 2) = (X - C (b (n + 1))) * p (n + 1) - C (c (n + 1)) * p n)
    (n : ℕ) : (p n).Monic ∧ (p n).natDegree = n := by
  induction n using Nat.twoStepInduction with
  | zero => simp [h0]
  | one => exact h1 ▸ ⟨monic_X_sub_C _, natDegree_X_sub_C _⟩
  | more n ih ih' =>
    have hm : ((X - C (b (n + 1))) * p (n + 1)).Monic :=
      (monic_X_sub_C _).mul ih'.1
    have hd : ((X - C (b (n + 1))) * p (n + 1)).natDegree = n + 2 := by
      rw [(monic_X_sub_C _).natDegree_mul ih'.1, natDegree_X_sub_C, ih'.2]
      omega
    have hl : (C (c (n + 1)) * p n).natDegree
        < ((X - C (b (n + 1))) * p (n + 1)).natDegree := by
      have := natDegree_C_mul_le (c (n + 1)) (p n)
      omega
    rw [h n]
    exact ⟨hm.sub_of_left (degree_lt_degree hl),
      (natDegree_sub_eq_left_of_natDegree_lt hl).trans hd⟩
```
:::
