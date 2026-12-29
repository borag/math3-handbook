---
title: Çözümler
source: content/N24-integral-equations/02-fredholm-determinant/solutions.md
source_hash: "b784f22b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fdet-opening
1. $K_3$'ün 0 olmayan elemanları $\frac13 k(\frac13, \frac13) = \frac13 k(\frac23, \frac23) = \frac{2}{27}$ ve iki kez $\frac13 k(\frac13, \frac23) = \frac{1}{27}$'dir. Demek ki $\det(I - \lambda K_3) = (1 - \frac{2\lambda}{27})^2 - (\frac{\lambda}{27})^2 = (1 - \frac{\lambda}{27})(1 - \frac{\lambda}{9})$'dur ve $\lambda = 1$ için bu $\frac{208}{243}$'tür. @eq:fdet-opening-exact içinde $\sin \frac s2 = \frac16$, $\sin^2 s = \frac{35}{324}$ verir ve $\frac{\sin 3s}{3 \sin s} = 1 - \frac43 \sin^2 s = \frac{208}{243}$'tür.
2. $K_n$'nin bütün elemanları $\frac1n$'dir. Rankı 1, izi 1'dir, dolayısıyla her $n$ için $\det(I - \lambda K_n) = 1 - \lambda$'dır. $u = \lambda \int_0^1 u$ denkleminin sabit çözümleri ancak ve ancak $\lambda = 1$ ise vardır.
3. Hiçbiri için. $\lambda = -t^2$, $t > 0$ ile değer $\frac{\sinh t}{t} > 1$'dir.
:::

::: answer chk:fdet-degenerate
1. $a = (1, x)$ ve $b = (1, y)$ ile $A = \begin{bmatrix} 2 & 0 \\ 0 & \frac23 \end{bmatrix}$ ve $\det(I - \lambda A) = (1 - 2\lambda)(1 - \frac23\lambda)$ elde ederiz.
2. $\cos(x - y) = \cos x \cos y + \sin x \sin y$ ve $A = \pi I$'dir. Demek ki determinant $(1 - \pi\lambda)^2$'dir. Tek karakteristik değer $\frac1\pi$'dir ve çözümler bütün $c_1 \cos x + c_2 \sin x$'lerdir; bu, boyutu 2 olan bir uzaydır.
3. $g = 1$ alın. $u(x) - 3x \int_0^1 y \, u(y) \, dy = g(x)$'i $x$ ile çarpın ve integral alın. Sol taraf 0 olur, dolayısıyla bir çözüm $\int_0^1 x \, g(x) \, dx = 0$ gerektirir. $g = 1$ için bu integral $\frac12$'dir.
:::

::: answer chk:fdet-alternative
1. Burada $d = 2$'dir, dolayısıyla $0 \le \alpha < 2$ için böyledir. Uzaklığı $\rho$'dan küçük olan noktaların ölçüsü $\pi\rho^2$'dir, dolayısıyla $\int_X \frac{dy}{|x - y|} = \int_0^2 \frac1\rho \, 2\pi\rho \, d\rho = 4\pi$'dir.
2. $K^2$'nin üssü $1.5 + 1.5 - 2 = 1$, $K^3$'ünki $1 + 1.5 - 2 = 0.5$'tir. $K^4$ için toplam $0.5 + 1.5 = 2 = d$'dir, dolayısıyla her $\gamma > 0$ bir üstür ve çekirdek bir logaritma gibi sonsuz olabilir.
3. $v = Kv$ olan her sürekli $v$ için $\int_X gv = 0$.
:::

::: answer chk:fdet-series
1. $c_0 = 1$, $c_1 = \int_0^1 2x \, dx = 1$ ve $c_2 = \iint \big( 4xy - (x + y)^2 \big) = - \iint (x - y)^2 = -\frac16$'dır. $(x_i + x_j)$ matrisi rankı 1 olan iki matrisin toplamıdır, dolayısıyla $n \ge 3$ için determinantı 0'dır. Buradan $D(\lambda) = 1 - \lambda - \frac{\lambda^2}{12}$'dir.
2. $n = 4$ için sınırlar $4^2 = 16$ ve $24$'tür. $n = 10$ için $10^5 = 100\,000$ ve $3\,628\,800$'dür.
3. Düzgün olarak $k_h \to k$'dir, dolayısıyla bu, @thm:fdet-limit teoreminin 3. maddesidir.
:::

::: answer chk:fdet-minor
1. $c_0(x, y) = xy$'dir. Boyutu 2 ya da daha büyük olan determinantlar 0'dır, çünkü matrisin rankı 1'dir. Demek ki $D(x, y; \lambda) = xy$ ve $D(\lambda) = 1 - \frac\lambda3$'tür. $\lambda \ne 3$ için çözüm $u(x) = g(x) + \frac{3\lambda x}{3 - \lambda} \int_0^1 y \, g(y) \, dy$'dir.
2. $\frac1\lambda \int_0^1 \sin(\omega x) \sin(\omega(1 - x)) \, dx = \frac{1}{2\lambda} \int_0^1 \big( \cos(\omega(2x - 1)) - \cos\omega \big) dx = \frac{1}{2\lambda} \big( \frac{\sin\omega}{\omega} - \cos\omega \big)$'dır. Öte yandan $D'(\lambda) = \frac{1}{2\omega} \cdot \frac{\omega\cos\omega - \sin\omega}{\omega^2}$'dir ve bu, ters işaretli aynı sayıdır.
3. $(k(x_j, x_i))$ matrisi $(k(x_i, x_j))$'nin devriğidir ve determinantı aynıdır. Birinci minörde satırlarla sütunların yer değiştirmesi $x$ ile $y$'nin de yerlerini değiştirir.
:::

::: answer chk:fdet-products
1. $\lambda = 1$ ile @thm:fdet-resolvent gereğince, sürekli bir çekirdekle $(I - A)^{-1} = I + R$'dir. $B = -R$ olsun. O zaman $(I - A)(I - B) = I$'dir, dolayısıyla $C = 0$ ve $D_c(1) = 1$'dir. Çarpım kuralı $D_a(1) D_b(1) = 1$ verir.
2. $K$, $L^2$ üzerinde öz-eşleniktir, dolayısıyla $\lambda_0$ gerçek, $S = I - \lambda_0 K$ de öz-eşleniktir. $S^2 u = 0$ ise $\lVert Su \rVert_2^2 = \langle u, S^2 u \rangle = 0$'dır. Demek ki $N = \ker S$'dir ve sıfırın mertebesi, $u = \lambda_0 K u$'nun doğrusal bağımsız çözümlerinin sayısıdır.
3. $\lambda_0 = \frac1\pi$ için $N$'yi $\cos x$ ve $\sin x$ gerer. Mertebe 2'dir ve $D(\lambda) = (1 - \pi\lambda)^2$'dir.
:::

::: answer chk:fdet-traces
1. $\int_0^1 k_2(x, x) \, dx = \iint k(x, y)^2 \, dx \, dy = \frac19 + \frac{2}{16} + \frac{1}{25} = \frac{497}{1800}$'dür. Öte yandan $\mu_1 + \mu_2 = \frac{8}{15}$ ve $\mu_1\mu_2 = \frac{1}{240}$'tır, dolayısıyla $\mu_1^2 + \mu_2^2 = \frac{64}{225} - \frac{1}{120} = \frac{497}{1800}$'dür.
2. $\mu_j$'lerin toplamı $\frac12$, $i < j$ olan $\mu_i\mu_j$ çarpımlarının toplamı $\frac{1}{24}$'tür. Demek ki $\sum_j \mu_j^2 = \frac14 - \frac{1}{12} = \frac16$'dır.
3. Çekirdeğin Hölder üssü $\frac12$'dir ve daha büyük bir üssü yoktur, dolayısıyla 2. madde uygulanmaz. Teorem formülü $n \ge 3$ için verir.
:::

::: answer chk:fdet-regularized
1. $\det(I - A) = \frac12 \cdot \frac32 = \frac34$'tür. İz 0'dır, dolayısıyla yine $\det_2(I - A) = \frac34$'tür. Sınır $\exp\big(\frac12 (\frac14 + 1 + \frac14)\big) = e^{3/4} = 2.117$'dir.
2. @thm:fdet-regularized gereğince $f(\lambda) = \det_2(I - \lambda A)$, mertebesi en çok 2 olan bir tam fonksiyondur ve sıfırı yoktur. Demek ki @thm:ent-hadamard, derecesi en çok 2 olan bir $g$ polinomuyla $f = e^g$ verir ve $f(0) = 1$ olduğundan $g(0) = 0$'dır. Sonlu rank için @eq:fdet-det2-matrix gereğince $f'(0) = 0$'dır. $A_n \to A$ için fonksiyonlar sınırlı $\lambda$'lar için düzgün yakınsar, dolayısıyla her $A$ için $f'(0) = 0$'dır. Buradan $g'(0) = 0$ ve $g(\lambda) = \beta\lambda^2$'dir.
3. @eq:fdet-det2-product gereğince fazladan bir $e^{-\operatorname{tr} AB}$ çarpanı vardır. $A = B = \frac12$ sayıları için çarpım $(\frac12 e^{1/2})^2 = \frac14 e = .6796$'dır. Ama $(I - A)(I - B) = \frac14 = 1 - \frac34$ için $\det_2 = \frac14 e^{3/4} = .5293$'tür.
:::

::: answer chk:fdet-trace-class
1. @prop:fdet-trace önermesinin $\operatorname{tr} AB = \operatorname{tr} BA$ kuralını iki kez kullanırız. $\operatorname{tr} CT = \operatorname{tr} (CA)B = \operatorname{tr} B(CA) = \operatorname{tr} (BC)A = \operatorname{tr} A(BC) = \operatorname{tr} TC$ elde ederiz.
2. $T$, elemanları $|t_n|^{1/2}$ ve $t_n |t_n|^{-1/2}$ ($t_n = 0$ için 0) olan köşegen operatörlerin çarpımıdır ve ikisi de Hilbert-Schmidt operatörüdür. Standart tabandaki sonlu kesitlerin determinantları $\prod_{i \le n} (1 + t_i)$'dir. @thm:fdet-trace-class-determinant teoreminin 1. maddesi gereğince bunlar $\det(I + T)$'ye yakınsar.
3. $S = -(I + T)^{-1} T$'dir, çünkü $(I + T)^{-1}(I + T - T) = (I + T)^{-1}$'dir. Bu, sınırlı bir operatör ile $T$'nin çarpımıdır, dolayısıyla aynı sınıftandır. Çarpım kuralı $\det(I + S) = \frac{1}{\det(I + T)}$ verir.
:::

## Alıştırmalar

::: solution exr:fdet-rank-one
$c_0 = 1$ ve $c_1 = \int_0^1 x^2 \, dx = \frac13$'tür. $n \ge 2$ için $(x_i x_j)$ matrisinin rankı en çok 1'dir, dolayısıyla $c_n = 0$'dır. Buradan $D(\lambda) = 1 - \frac\lambda3$'tür. Tek karakteristik değer 3'tür ve çözümleri $u(x) = cx$'tir.
:::

::: solution exr:fdet-x-plus-y
@prop:fdet-degenerate önermesinde $a_1 = x$, $b_1 = 1$, $a_2 = 1$, $b_2 = y$ alın. O zaman
$$ A = \begin{bmatrix} \frac12 & 1 \\ \frac13 & \frac12 \end{bmatrix} , \qquad D = \det(I - \lambda A) = \Big( 1 - \frac\lambda2 \Big)^2 - \frac{\lambda^2}{3} = 1 - \lambda - \frac{\lambda^2}{12} , \qquad \beta = \Big( \frac12, \frac13 \Big) . $$
$D \ne 0$ için Cramer kuralı $c_1 = \frac1D \big( \frac12 + \frac{\lambda}{12} \big)$ ve $c_2 = \frac{1}{3D}$ verir. Demek ki
$$ u(x) = x + \lambda (c_1 x + c_2) = \frac{6(2 - \lambda) \, x + 4\lambda}{12 - 12\lambda - \lambda^2} . $$
$\lambda = -6 \pm 4\sqrt3$, yani yaklaşık $.9282$ ve $-12.9282$ için $D = 0$'dır. Bu durumda $M = I - \lambda A$ olsun ve $M'$ onun ek matrisi olsun, dolayısıyla $M'M = D \cdot I = 0$'dır. $Mc = \beta$'nın bir çözümü $M'\beta = 0$ verirdi. Ama $M'\beta = \big( \frac12 + \frac{\lambda}{12}, \frac13 \big) \ne 0$'dır. Demek ki bu iki $\lambda$ için çözüm yoktur.
:::

::: solution exr:fdet-hadamard-four
1. $HH^{\mathsf T} = 4I$'dır, dolayısıyla $|\det H|^2 = 4^4$ ve $|\det H| = 16$'dır. Sınır $4^{4/2} = 16$'dır, dolayısıyla eşitlik vardır.
2. Satırlar doğrusal bağımlıysa determinant 0'dır, sınır ise 0 değildir. Bağımsızlarsa ispat $|\det A| = \prod_i |l_{ii}|$ verir. Bu, ancak ve ancak her $j < i$ için $l_{ij} = 0$ ise, yani $i$ satırı $q_i$'nin bir katıysa sınıra eşittir. Demek ki eşitlik ancak ve ancak satırlar birbirine dikse geçerlidir.
:::

::: solution exr:fdet-volterra-transpose
1. Çekirdek, $y \le x$ için $k(x, y)$, $y > x$ için 0'dır. $x \ne y$ için süreklidir ve sınırlıdır, dolayısıyla üssü 0'dır. Devrik denklem $v(x) = \int_x^1 k(y, x) \, v(y) \, dy$'dir. $|k| \le M$ ve $|v| \le C$ olsun. Tümevarımla $|v(x)| \le C \frac{M^n (1 - x)^n}{n!}$'dir: bu $n$ için geçerliyse $|v(x)| \le M \int_x^1 C \frac{M^n (1 - y)^n}{n!} \, dy = C \frac{M^{n+1} (1 - x)^{n+1}}{(n+1)!}$'dir. $n \to \infty$ için $v = 0$ elde ederiz.
2. Madde 2'nin koşulu boştur, dolayısıyla her sürekli $g$ için $u - Ku = g$'nin bir çözümü vardır. 1\. madde gereğince $u = Ku$'nun çözümleri boyutu 0 olan bir uzay oluşturur, dolayısıyla tam olarak bir çözüm vardır.
:::

::: solution exr:fdet-distance
1. $w(x) = \lambda \int_0^1 |x - y| \, u(y) \, dy$ olsun. İntegrali $x$'te ayırın ve iki kez türev alın:
$$ w'(x) = \lambda \int_0^x u - \lambda \int_x^1 u , \qquad w''(x) = 2\lambda u(x) . $$
Demek ki $w'(0) = -\lambda\int_0^1 u$ ve $w'(1) = \lambda\int_0^1 u$'dur. Ayrıca $w(0) + w(1) = \lambda\int_0^1 (y + 1 - y) \, u(y) \, dy = w'(1)$'dir. $u = w$ ise üç denklem geçerlidir. Tersine, $u$ bu denklemleri sağlasın. O zaman $q = u - w$ için $q'' = 0$, $q'(0) + q'(1) = 0$ ve $q(0) + q(1) = q'(1)$'dir. İlk ikisi $q$'yu bir sabit yapar, üçüncüsü onu 0 yapar.
2. $\lambda = 0$ bir karakteristik değer değildir. $c^2 = 2\lambda$ ve $t = x - \frac12$ olsun. $u'' = c^2u$'nun çözümleri $u = p\cosh ct + q\sinh ct$'dir. Koşullar $t \to -t$ altında simetriktir, dolayısıyla her kısım onları sağlar.

*Tek kısım.* $u = \sinh ct$ için $u(0) + u(1) = 0$ ve $u'(0) = u'(1) = c\cosh\frac c2$'dir. İki koşul da $\cosh\frac c2 = 0$ der, dolayısıyla $k \ge 0$ için $c = i(2k + 1)\pi$ ve $\lambda = -\frac{(2k+1)^2\pi^2}{2}$'dir.

*Çift kısım.* $u = \cosh ct$ için birinci koşul geçerlidir. İkincisi $2\cosh\frac c2 = c\sinh\frac c2$'dir. Operatör öz-eşleniktir, dolayısıyla $\lambda$ gerçektir ve $c$ gerçek ya da salt sanaldır. $c > 0$ için denklem $c\tanh\frac c2 = 2$'dir. Sol taraf 0'dan $\infty$'a artar, dolayısıyla bir çözüm vardır: $c = 2.39936$ ve $\lambda = 2.878458$. $\nu > 0$ ile $c = i\nu$ için denklem $\nu\tan\frac\nu2 = -2$'dir. Sol tarafın türevi $\frac{\nu + \sin\nu}{2\cos^2(\nu/2)} > 0$'dır. Sol taraf $(2k\pi, (2k + 1)\pi)$'de pozitiftir ve $((2k - 1)\pi, 2k\pi)$'de $-\infty$'dan 0'a artar. Demek ki her $((2k - 1)\pi, 2k\pi)$, $k \ge 1$, aralığında bir çözüm vardır ve $\lambda = -\frac{\nu^2}{2}$'dir.

Demek ki karakteristik değerlerin biri pozitiftir. Negatif olanlar $-4.9348$, $-15.662$ ve $-44.413$ ile başlar; birincisi $-\frac{\pi^2}{2}$, üçüncüsü $-\frac{9\pi^2}{2}$'dir.
:::

::: solution exr:fdet-min-determinant
Her $x \mapsto \min(x, x_j)$ fonksiyonu 0'da 0'dır, eğimi $x_j$'de 1'den 0'a düşer ve $x_j$'den sonra sabittir. $T$, köşegeninde 2, onun yanında $-1$ olan ve son köşegen elemanı 2 yerine 1 olan $n$ boyutlu matris olsun. O zaman $T \cdot nK_n = \frac1n I$'dır: son satırda bu, $k(1, x_j) - k(x_{n-1}, x_j)$'nin $j = n$ için $\frac1n$ ve $j < n$ için 0 olduğunu söyler. Demek ki $\det(I - \lambda K_n) = \det(T - \frac{\lambda}{n^2} I) / \det T$'dir.

$2 - \frac{\lambda}{n^2} = 2\cos s$ olsun ve $d_m = \frac{\sin(m+1)s}{\sin s}$, @ex:fdet-opening örneğinin $m$ boyutlu determinantı olsun. $T - \frac{\lambda}{n^2}I$'nın son köşegen elemanı $2\cos s - 1$'dir. Son satır boyunca açarız:
$$ \det \Big( T - \frac{\lambda}{n^2} I \Big) = (2\cos s - 1) \, d_{n-1} - d_{n-2} = d_n - d_{n-1} = \frac{\sin(n+1)s - \sin ns}{\sin s} = \frac{\cos\big((n + \frac12)s\big)}{\cos\frac s2} . $$
$s = 0$ için bu, $\det T = 1$'dir. $n \to \infty$ iken $s \to 0$ ve $ns \to \sqrt\lambda$'dır, dolayısıyla limit $\cos\sqrt\lambda$'dır. @thm:fdet-limit gereğince bu, $D(\lambda)$'dır.
:::

::: solution exr:fdet-square-sum
*Matrisler.* @thm:spec-schur gereğince bir $B$ matrisi, bütün elemanlarının karelerinin toplamı aynı olan ve köşegeninde $\nu_i$ özdeğerleri bulunan bir üçgensel matrise üniter benzerdir. Demek ki $\sum_i |\nu_i|^2 \le \sum_{i,j} |b_{ij}|^2$'dir.

*Çekirdekler.* $B_n = (h \, k(x_i, x_j))$, $n$ düğümle ve $h = \frac{b-a}{n}$ adımıyla olsun. O zaman
$$ \sum_i |\nu_i(B_n)|^2 \le h^2 \sum_{i,j} |k(x_i, x_j)|^2 \to \iint |k|^2 \, dx \, dy . $$
$D$'nin, mertebeleri $m_1, \dots, m_q$ olan sonlu sayıda birbirinden farklı $\lambda_1, \dots, \lambda_q$ sıfırını ve onların etrafında, başka sıfır içermeyen ayrık küçük diskler alın. $\det(I - \lambda B_n)$ fonksiyonları sınırlı kümeler üzerinde $D$'ye düzgün yakınsar. @thm:argp-hurwitz gereğince, büyük $n$ için, $j$ diskinde, mertebeleriyle sayıldığında tam olarak $m_j$ sıfırları vardır. Bu sıfırlar, $\nu_i$'nin katlılığı kadar yinelenen $\frac{1}{\nu_i(B_n)}$ sayılarıdır. Diskler istediğimiz kadar küçük olabilir, dolayısıyla
$$ \sum_{j \le q} m_j \frac{1}{|\lambda_j|^2} \le \iint |k|^2 \, dx \, dy . $$
@thm:fdet-multiplicity gereğince sol taraf, $|\mu|^2$'nin, katlılıklarıyla alınan $\frac{1}{\lambda_j}$ özdeğerleri üzerinden toplamıdır. Bu, sıfırların her sonlu kümesi için geçerlidir, dolayısıyla toplamın tamamı için de geçerlidir.
:::

::: solution exr:fdet-exponential-coefficients
$\lambda$'nın katsayısı $-c_1$'dir; burada
$$ c_1 = \int_0^1 e^{x^2} dx = \sum_{j=0}^\infty \frac{1}{j! \, (2j + 1)} = 1.462652 . $$
$\lambda^2$'nin katsayısı $\frac12 c_2 = \frac12 \big( c_1^2 - \iint e^{2xy} \, dx \, dy \big)$'dir; burada
$$ \iint e^{2xy} \, dx \, dy = \sum_{j=0}^\infty \frac{2^j}{j! \, (j + 1)^2} = 1.841936 . $$
Bu, $\frac12 c_2 = .148707$ verir. Demek ki $D(\lambda) = 1 - 1.462652\,\lambda + .148707\,\lambda^2 - \cdots$ olur. $\lambda = \frac12$'de polinomun değeri $.305851$'dir ve $D(\frac12) = .305786$'dır. Fark yaklaşık $6.5 \cdot 10^{-5}$'tir.
:::

::: solution exr:fdet-two-intervals
1. $[0, 1]$ üzerinde $u(x) = u_1(x)$ ve $[2, 3]$ üzerinde $u(x) = u_2(x - 2)$ koyun. $x$, $p$ aralığında ve $y$, $q$ aralığında ise $k(x, y)$, ötelenmiş noktalardaki $k_{pq}$ olsun. Bu $k$, $X \times X$ üzerinde süreklidir ve sistem $u - \lambda K u = g$'dir. Determinant, $X$ üzerindeki integrallerle @eq:fdet-series serisidir:
$$ D(\lambda) = \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} \sum_{p_1, \dots, p_n = 1}^{2} \int_0^1 \!\! \cdots \! \int_0^1 \det \big( k_{p_i p_j}(x_i, x_j) \big)_{i,j \le n} \, dx_1 \cdots dx_n . $$
@thm:fdet-limit teoreminin ispatı Hadamard eşitsizliğini, küme için bir kuralı (her aralıkta bir tane alın) ve kompakt $X^m \subseteq \mathbb{R}^m$ kümesi üzerinde polinomlarla yaklaşımı kullanır. @thm:fdet-resolvent ve @thm:fdet-zeros teoremlerinin ispatları yalnızca determinantları ve integralleri kullanır. Hiçbir şey $X$'in biçimine bağlı değildir.
2. Her aralıkta $n$ düğümlü ve $h = \frac1n$ ağırlıklı bir kuralla $B = (h \, k_{12}(x_i, x_j))$ ve $C = (h \, k_{21}(x_i, x_j))$ olsun. O zaman
$$ \begin{bmatrix} I & -\lambda B \\ -\lambda C & I \end{bmatrix} \begin{bmatrix} I & 0 \\ \lambda C & I \end{bmatrix} = \begin{bmatrix} I - \lambda^2 BC & -\lambda B \\ 0 & I \end{bmatrix} , $$
dolayısıyla sistemin matrisinin determinantı $\det(I - \lambda^2 BC)$'dir. $BC$'nin elemanları, $l_n(x, y) = h \sum_r k_{12}(x, x_r) \, k_{21}(x_r, y)$ ile $h \, l_n(x_i, x_j)$'dir ve düzgün olarak $l_n \to l$'dir. @thm:fdet-limit teoreminin 2. maddesi gereğince limit $D_l(\lambda^2)$'dir.
3. $l(x, y) = \int_0^1 xz \, dz = \frac x2$'dir, dolayısıyla $D_l(\mu) = 1 - \mu\int_0^1 \frac x2 \, dx = 1 - \frac\mu4$'tür. Determinant $1 - \frac{\lambda^2}{4}$'tür ve karakteristik değerler $2$ ve $-2$'dir.
:::

::: solution exr:fdet-weak-hs
1. $|k|^2 \le M^2|x - y|^{-2\alpha}$'dır. Simetri gereğince ve $t = y - x$ ile
$$ \iint |x - y|^{-2\alpha} \, dx \, dy = 2\int_0^1 (1 - t) \, t^{-2\alpha} \, dt = \frac{2}{(1 - 2\alpha)(2 - 2\alpha)} < \infty . $$
Demek ki $k \in L^2$'dir ve @thm:cst-hilbert-schmidt-kernel gereğince $K$ bir Hilbert-Schmidt operatörüdür.
2. $\alpha = \frac12$ için integral $2\int_0^1 \frac{1 - t}{t} \, dt = \infty$'dur.
3. Normun karesi $\iint \log^2|x - y| \, dx \, dy = 2\int_0^1 (1 - t)\log^2 t \, dt = 2\big( 2 - \frac14 \big) = \frac72$'dir. Demek ki norm $\sqrt{7/2} = 1.8708$'dir.
:::

::: solution exr:fdet-ab-ba
Adımı $h$ olan düğümleri ve $A_n = (h \, a(x_i, x_j))$, $B_n = (h \, b(x_i, x_j))$'yi alın. $A_nB_n$'nin elemanları, $l_n(x, y) = h\sum_r a(x, x_r) \, b(x_r, y)$ ile $h \, l_n(x_i, x_j)$'dir ve düzgün olarak $l_n \to l$'dir. Demek ki @thm:fdet-limit teoreminin 2. maddesi gereğince $\det(I - \lambda A_nB_n) \to D_l(\lambda)$'dır. Aynı biçimde $\det(I - \lambda B_nA_n) \to D_m(\lambda)$'dır. @lem:fdet-sylvester gereğince iki matris determinantı eşittir, dolayısıyla $D_l = D_m$'dir.

Sıfırlar ve mertebeleri eşittir. @thm:fdet-multiplicity gereğince $AB$ ve $BA$'nın 0'dan farklı özdeğerleri aynıdır ve katlılıkları da aynıdır.
:::

::: solution exr:fdet-fourth-powers
$k(x, y) = k(y, x)$ olduğundan
$$ \int_0^1 k_2(x, x) \, dx = \iint k(x, y)^2 \, dx \, dy = 2\int_0^1 (1 - y)^2 \int_0^y x^2 \, dx \, dy = \frac23\int_0^1 y^3(1 - y)^2 \, dy = \frac23 \cdot \frac{1}{60} = \frac{1}{90} . $$
Çekirdek Lipschitz'dir, dolayısıyla @eq:fdet-trace-formula $n = 2$ için geçerlidir. Özdeğerler $\frac{1}{n^2\pi^2}$'dir, dolayısıyla $\sum_n \frac{1}{n^4\pi^4} = \frac{1}{90}$ ve $\sum_n \frac{1}{n^4} = \frac{\pi^4}{90}$'dır.

$D(\lambda) = 1 - \frac\lambda6 + \frac{\lambda^2}{120} - \cdots = \prod_j (1 - \lambda\mu_j)$'den $\sum_j \mu_j = \frac16$ ve $\sum_{i<j} \mu_i\mu_j = \frac{1}{120}$ okuruz. Demek ki $\sum_j \mu_j^2 = \frac{1}{36} - \frac{1}{60} = \frac{1}{90}$'dır.
:::

::: solution exr:fdet-gauss-kernel
1. 2, 4, 6 ve 8 düğüm için değerler $.121646$, $.117047689$, $.117043444278$ ve $.117043442863$'tür. Daha çok düğümle sonuncusunun 12 basamağı değişmez. Hatalar yaklaşık $5 \cdot 10^{-3}$, $4 \cdot 10^{-6}$, $1 \cdot 10^{-9}$ ve $2 \cdot 10^{-13}$'tür.
2. `Zero` fonksiyonu 8 ya da 16 düğümle $1.15628100$ ve $7.92276100$ verir.
3. Toplamlar $n = 8$ için $.115977$, $n = 16$ için $.116778$ verir. Hatalar $1.1 \cdot 10^{-3}$ ve $2.7 \cdot 10^{-4}$'tür. $n$ iki katına çıkarsa hata yalnızca 4'e bölünür. $n$ düğümlü Gauss kuralı derecesi $2n$'den küçük polinomlar için kesindir ve çekirdek, küçük $n$'ler için bile böyle polinomlara yakındır.
:::

::: solution exr:fdet-lean
Madde 1, blok matrisi üçgensel bir matrisle iki sırada çarpar. Madde 2, $A_{ir} = -\lambda \, a_r(x_i)$ ve $B_{rj} = b_r(x_j) \, w_j$ alır. Koddaki $A$ ve $B$ adları bu matrislerdir ve $z$, $\lambda$'dır.

```lean
import Mathlib.LinearAlgebra.Matrix.SchurComplement
import Mathlib.Analysis.Complex.Basic

open Matrix

theorem det_two_orders {m n : Type*} [Fintype m] [DecidableEq m]
    [Fintype n] [DecidableEq n] (A : Matrix m n ℂ) (B : Matrix n m ℂ) :
    (1 + A * B).det = (1 + B * A).det := by
  have h1 : fromBlocks 1 (-A) B 1 * fromBlocks 1 A 0 1
      = fromBlocks 1 0 B (1 + B * A) := by
    simp [fromBlocks_multiply, add_comm]
  have h2 : fromBlocks 1 A 0 1 * fromBlocks 1 (-A) B 1
      = fromBlocks (1 + A * B) 0 B 1 := by
    simp [fromBlocks_multiply]
  have e1 := congrArg det h1
  have e2 := congrArg det h2
  simp only [det_mul, det_fromBlocks_zero₂₁, det_fromBlocks_zero₁₂,
    det_one, one_mul, mul_one] at e1 e2
  rw [← e2, ← e1]

theorem det_degenerate {n N : ℕ} (a b : Fin N → ℝ → ℂ)
    (x : Fin n → ℝ) (w : Fin n → ℂ) (z : ℂ) :
    (1 - z • (of fun i j => (∑ r, a r (x i) * b r (x j)) * w j)).det =
      (1 - z • (of fun r s => ∑ i, w i * b r (x i) * a s (x i))).det := by
  let A : Matrix (Fin n) (Fin N) ℂ := of fun i r => -z * a r (x i)
  let B : Matrix (Fin N) (Fin n) ℂ := of fun r j => b r (x j) * w j
  have h1 : 1 - z • (of fun i j => (∑ r, a r (x i) * b r (x j)) * w j)
      = 1 + A * B := by
    rw [sub_eq_add_neg]
    refine congrArg _ (Matrix.ext fun i j => ?_)
    simp only [A, B, Matrix.neg_apply, Matrix.smul_apply, Matrix.of_apply,
      Matrix.mul_apply, smul_eq_mul, Finset.sum_mul, Finset.mul_sum,
      ← Finset.sum_neg_distrib]
    exact Finset.sum_congr rfl fun r _ => by ring
  have h2 : 1 - z • (of fun r s => ∑ i, w i * b r (x i) * a s (x i))
      = 1 + B * A := by
    rw [sub_eq_add_neg]
    refine congrArg _ (Matrix.ext fun r s => ?_)
    simp only [A, B, Matrix.neg_apply, Matrix.smul_apply, Matrix.of_apply,
      Matrix.mul_apply, smul_eq_mul, Finset.mul_sum,
      ← Finset.sum_neg_distrib]
    exact Finset.sum_congr rfl fun i _ => by ring
  rw [h1, h2, det_two_orders]
```
:::

::: solution exr:fdet-real-kernel
1. Gerçek $u_1, u_2$ ile $u = u_1 + iu_2$ olsun. $k$ gerçek olduğundan $Ku_1$ ve $Ku_2$, $Ku$'nun gerçek ve sanal kısımlarıdır. Demek ki ancak ve ancak $u_1 = Ku_1$ ve $u_2 = Ku_2$ ise $u = Ku$'dur. Çözüm uzayının bir tabanını alın. Elemanlarının gerçek ve sanal kısımları çözümdür ve uzayı gererler, dolayısıyla onların arasından bir taban seçilebilir. Aynısı $v = K^{\mathsf T}v$'nin çözümleri için de geçerlidir. $\int gv$ sayısı $v$'ye göre doğrusaldır. Demek ki gerçek bir tabanın elemanları için 0 ise bütün $v$ çözümleri için 0'dır ve $g$ karmaşık olabilir.
2. $u = u_1 + iu_2$ ve $g = g_1 + ig_2$ olsun. $u - \lambda Ku = g$'nin gerçek ve sanal kısımları şunlardır:
$$ u_1 - \lambda_1 Ku_1 + \lambda_2 Ku_2 = g_1 , \qquad u_2 - \lambda_2 Ku_1 - \lambda_1 Ku_2 = g_2 . $$
Düğümler ve $h$ adımıyla $B = (h \, k(x_i, x_j))$ olsun. Sistemin matrisi $M = \begin{bmatrix} I - \lambda_1 B & \lambda_2 B \\ -\lambda_2 B & I - \lambda_1 B \end{bmatrix}$'dir. $J = \begin{bmatrix} I & iI \\ I & -iI \end{bmatrix}$ ile şu hesaplanır:
$$ JM = \begin{bmatrix} I - \lambda B & 0 \\ 0 & I - \bar\lambda B \end{bmatrix} J . $$
$J$ tersinirdir, dolayısıyla $\det M = \det(I - \lambda B) \det(I - \bar\lambda B)$'dir. Limitte sistemin determinantı $D(\lambda) \, D(\bar\lambda)$'dır. $D$'nin $c_n$ katsayıları gerçektir, dolayısıyla $D(\bar\lambda) = \overline{D(\lambda)}$'dır ve çarpım $|D(\lambda)|^2$'dir.
:::

::: solution exr:fdet-step
1. $M = \max(1, |c|)$ olsun. Hadamard eşitsizliği $|c_n| \le M^n n^{n/2}$ verir, dolayısıyla seri @thm:fdet-limit teoremindeki gibi yakınsar. $x_1 < \dots < x_n$ için $(k(x_i, x_j))$ matrisi, köşegeninde $c$ olan bir alt üçgensel matristir, dolayısıyla determinantı $c^n$'dir. Noktaların başka bir sırası aynı sayıyı verir. En az bir $i \ne j$ çifti için $x_i = x_j$ olan noktalar ölçüsü 0 olan bir küme oluşturur. Demek ki $c_n = c^n$ ve $D(\lambda) = \sum_n \frac{(-\lambda c)^n}{n!} = e^{-c\lambda}$'dır.
2. Bir $u = \lambda Ku$ denklemi $u(x) = \lambda\int_0^x u$'dur, dolayısıyla $u' = \lambda u$ ve $u(0) = 0$'dır ve $u = 0$'dır. Teorem sürekli çekirdekler içindir, bu çekirdeğin ise bir sıçraması vardır. Demek ki $c = \int k(x, x) \, dx$'in, özdeğerlerin toplamı, yani 0 olduğunu söyleyen bir şey yoktur. Taban için şunu elde ederiz:
$$ \langle e_0, Ke_0 \rangle = \int_0^1 x \, dx = \frac12 , \qquad \langle e_n, Ke_n \rangle = \int_0^1 \!\! \int_0^x e^{-2\pi in(x - y)} \, dy \, dx = \frac{1}{2\pi in} \quad (n \ne 0) . $$
$n$ ve $-n$ terimleri birbirini götürür, dolayısıyla toplam $\frac12$'dir. Mutlak yakınsamaz. @prop:fdet-trace gereğince $K$ iki Hilbert-Schmidt operatörünün bir çarpımı değildir ve Lidskii teoremi de uygulanmaz. $\frac12$ sayısı, köşegenin yanındaki 0 ve 1 değerlerinin ortalamasıdır.
3. $K$'nin $L^2$'de bir çekirdeği vardır ve belki 0 dışında özdeğeri yoktur. Demek ki @chk:fdet-regularized içindeki 2. soru gereğince $\det_2(I - \lambda K) = e^{\beta\lambda^2}$'dir. Sonlu rank için $\lambda^2$'nin katsayısı, @eq:fdet-det2-matrix ve $(1 - z)e^z = 1 - \frac{z^2}{2} - \cdots$ gereğince $-\frac12\operatorname{tr} A^2$'dir. Süreklilik gereğince $\beta = -\frac12\operatorname{tr} K^2$'dir ve @exr:fdet-det2-product gereğince bu, $-\frac12\iint k(x, y) \, k(y, x) \, dx \, dy = 0$'dır. Demek ki $\det_2(I - \lambda K) = 1$'dir. Ayrıca her $c$ için $D(\lambda) \, e^{\lambda c} = 1$'dir. Köşegen üzerindeki yanlış seçimin etkisi ortadan kalkar.
:::

::: solution exr:fdet-det2-product
1. Sonlu rank için bu, $C = A + B - AB$ ile @eq:fdet-det2-product eşitliğidir. Hilbert-Schmidt normunda, sonlu ranklı operatörlerle, $A_n \to A$ ve $B_n \to B$ olsun. O zaman $C_n \to C$'dir ve @thm:fdet-regularized gereğince üç düzenlileştirilmiş determinant yakınsar. @prop:fdet-trace gereğince
$$ |\operatorname{tr} A_nB_n - \operatorname{tr} AB| \le \lVert A_n - A \rVert_{\mathrm{HS}} \lVert B_n \rVert_{\mathrm{HS}} + \lVert A \rVert_{\mathrm{HS}} \lVert B_n - B \rVert_{\mathrm{HS}} \to 0 . $$
2. @prop:fdet-trace önermesinin ispatı gereğince $\operatorname{tr} AB = \sum_n \langle A^*e_n, Be_n \rangle$'dir. Bu, $A^*$ ve $B$'nin, Hilbert-Schmidt normuna ait iç çarpımıdır. Bu norm, çekirdeğin $L^2$'deki normudur ve bir norm kendi iç çarpımını belirler. $A^*$'ın çekirdeği $\overline{a(y, x)}$'tir. Demek ki $\operatorname{tr} AB = \iint a(y, x) \, b(x, y) \, dx \, dy$'dir ve $x$ ile $y$ adları yer değiştirebilir.
3. Madde 1'de $B = -A$ koyun. O zaman $(I - A)(I + A) = I - A^2$ ve $-\operatorname{tr} AB = \operatorname{tr} A^2$'dir. Demek ki $\det_2(I - A^2) = \det_2(I - A) \det_2(I + A) \, e^{\operatorname{tr} A^2}$'dir. Şimdi $T = -A^2$ iki Hilbert-Schmidt operatörünün bir çarpımıdır ve @def:fdet-trace-class-determinant, $\det(I - A^2) = \det_2(I - A^2) \, e^{-\operatorname{tr} A^2}$ verir.
:::

::: solution exr:fdet-derivative
1. @thm:fdet-multiplicity gereğince $N$ uzayının boyutu 1'dir. $\ker(I - \lambda_0K) \ne 0$'ı içerir, dolayısıyla ikisi de $u$'nun katlarıdır. @thm:fdet-multiplicity teoreminin ispatında, $R = \operatorname{ran}(I - \lambda_0K)^p$ ile $C[a, b] = N \oplus R$'dir, dolayısıyla $R$'nin koboyutu $\dim N = 1$'dir. $R$, koboyutu @prop:fred-solvability gereğince $\dim\ker(I - \lambda_0K) = 1$ olan $\operatorname{ran}(I - \lambda_0K)$'nin içindedir. Demek ki $R = \operatorname{ran}(I - \lambda_0K)$'dir. $u \ne 0$, $N$'de olduğundan $u \notin R$'dir. @thm:fdet-alternative gereğince devrik denklemin çözümleri $v$'nin katlarıdır ve $R$, $\int gv = 0$ olan bütün $g$'lerin kümesidir. Demek ki $\int uv \ne 0$'dır.
2. $F(\lambda, t) = D_{k_t}(\lambda)$ olsun. Serisinin her terimi $\lambda$ ve $t$'nin bir polinomudur ve Hadamard eşitsizliği gereğince seri sınırlı $\lambda$ ve $t$ için düzgün yakınsar. Demek ki $F$ süreklidir ve her değişkene göre holomorftur. $\lambda_0$'ın etrafında, $\lambda_0$, $F(\cdot, 0)$'ın $\Gamma$ üzerindeki ve içindeki tek sıfırı olacak biçimde bir $\Gamma$ çemberi seçin. Küçük $|t|$ için $F(\cdot, t)$ fonksiyonunun $\Gamma$ üzerinde sıfırı yoktur. @thm:argp-hurwitz gereğince içeride tam olarak bir $\lambda(t)$ sıfırı vardır. Rezidü teoremi şunu verir:
$$ \lambda(t) = \frac{1}{2\pi i}\oint_\Gamma \lambda \, \frac{\partial_\lambda F(\lambda, t)}{F(\lambda, t)} \, d\lambda . $$
İntegrali alınan fonksiyon $(\lambda, t)$'ye göre sürekli ve $t$'ye göre holomorftur, dolayısıyla $\lambda(t)$ holomorftur.
3. $k_t$'nin birinci minörü için $D_t(x, y; \lambda)$ yazın. @thm:fdet-zeros teoreminin ispatında $p \le m - 1 = 0$'dır, dolayısıyla $D_0(x, y; \lambda_0)$, $x$ ve $y$'nin bir fonksiyonu olarak özdeş olarak 0 değildir. $y$'yi, $u_0(x) = D_0(x, y; \lambda_0)$ sıfır fonksiyonu olmayacak biçimde sabitleyin ve $u_t(x) = D_t(x, y; \lambda(t))$ olsun. @eq:fdet-minor ve $D_{k_t}(\lambda(t)) = 0$ gereğince $u_t = \lambda(t)K_tu_t$'dir. Birinci minörün serisi küçük $t$ için düzgün yakınsar, dolayısıyla düzgün olarak $u_t \to u_0$'dır. $u_0$ fonksiyonu $u$'nun bir katıdır ve $u$'yu bir sabitle çarparsak iddia değişmez. Demek ki $u_0 = u$ olsun. $u_t = \lambda(t)(K + tH)u_t$'yi $v$ ile çarpın ve integral alın. $\int (Ku_t)v = \int u_t \, K^{\mathsf T}v = \frac{1}{\lambda_0}\int u_tv$ olduğundan şunu elde ederiz:
$$ \Big( 1 - \frac{\lambda(t)}{\lambda_0} \Big)\int u_tv = t \, \lambda(t)\int (Hu_t) \, v , \qquad \frac{\lambda(t) - \lambda_0}{t} = - \lambda_0\lambda(t) \, \frac{\int (Hu_t) \, v}{\int u_tv} . $$
$t \to 0$ olsun.
4. $\lambda_0 = 3$ ve $u = v = x$'tir, dolayısıyla $\lambda'(0) = -9 \, \frac{(1/2)^2}{1/3} = -\frac{27}{4}$'tür. Doğrudan: $k_t(x, y) = xy + t$'nin determinantı $(1 - \frac\lambda3)(1 - \lambda t) - \frac{\lambda^2t}{4}$'tür. $t = 0$ ve $\lambda = 3$'te $t$'ye göre türev alın: $-\frac13\lambda'(0) - \frac94 = 0$.
:::

::: solution exr:fdet-circle-kernel
1. Tümevarımla $z^{2^j}Q_j$'nin derecesi $2^{j+1} - 1$, en küçük kuvveti $z^{2^j}$'dir. Demek ki $P_j$ ile $\pm z^{2^j}Q_j$'nin terimleri örtüşmez ve bütün katsayılar $\pm 1$'dir. $|z| = 1$ için $|p + q|^2 + |p - q|^2 = 2|p|^2 + 2|q|^2$'dir, dolayısıyla $|P_{j+1}|^2 + |Q_{j+1}|^2 = 2(|P_j|^2 + |Q_j|^2)$'dir ve bu, $j = 0$ için 2 ile başlar.
2. Madde 1 gereğince $|P_j(e^{it})| \le 2^{(j+1)/2}$'dir. Demek ki $j$ teriminin büyüklüğü en çok $\sqrt2 \, j^{-2}$'dir ve seri düzgün yakınsar. $e$ fonksiyonu süreklidir ve periyodu $2\pi$'dir.
3. $j$ terimi $2^j, \dots, 2^{j+1} - 1$ frekanslarını içerir ve farklı $j$'lerin frekansları farklıdır. Serinin terim terim integralini alabiliriz. Demek ki $\hat e(n) = \frac{1}{2\pi}\int_0^{2\pi} e(t) \, e^{-int} \, dt$ Fourier katsayısı, $j \ge 1$ ile $2^j \le n < 2^{j+1}$ için $\pm j^{-2} \, 2^{-j/2}$, öteki bütün $n$'ler için 0'dır. $u(y) = e^{iny}$ için
$$ \int_0^{2\pi} e(x - y) \, e^{iny} \, dy = e^{inx}\int_0^{2\pi} e(t) \, e^{-int} \, dt = 2\pi \, \hat e(n) \, e^{inx} . $$
$e^{inx}$ fonksiyonları tam bir ortogonal sistemdir, dolayısıyla 0'dan farklı özdeğerler 0'dan farklı $2\pi\hat e(n)$ sayılarıdır ve her biri katlılığı kadar $n$ için ortaya çıkar. Her $j$ için $2^j$ tane $n$ sayısı vardır, dolayısıyla
$$ \sum_n |\mu_n| = 2\pi\sum_{j \ge 1} 2^j \, \frac{2^{-j/2}}{j^2} = 2\pi\sum_{j \ge 1} \frac{2^{j/2}}{j^2} = \infty . $$
Karelerin toplamı $4\pi^2\sum_j j^{-4}$'tür ve @exr:fdet-square-sum alıştırmasının dediği gibi bu sonludur.
:::
