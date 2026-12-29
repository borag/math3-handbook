---
title: Alıştırmalar
source: content/N24-integral-equations/02-fredholm-determinant/exercises.md
source_hash: "73fbcfaa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fdet-rank-one {level=1}
$[0, 1]$ üzerinde $k(x, y) = xy$ olsun. @def:fdet-determinant tanımının bütün $c_n$ sayılarını hesaplayın ve $D(\lambda)$'yı bulun. Hangi $\lambda$ için $u = \lambda K u$'nun bir $u \ne 0$ çözümü vardır?
:::

::: exercise exr:fdet-x-plus-y {level=1}
Çözümü olan her $\lambda$ için $u(x) - \lambda \int_0^1 (x + y) \, u(y) \, dy = x$ denklemini çözün.
:::

::: exercise exr:fdet-hadamard-four {level=1}
$H$, satırları $(1, 1, 1, 1)$, $(1, -1, 1, -1)$, $(1, 1, -1, -1)$, $(1, -1, -1, 1)$ olan matris olsun.

1. $|\det H|$'yi $HH^{\mathsf T}$'den hesaplayın ve @thm:fdet-hadamard-inequality teoremindeki sınırla karşılaştırın.
2. Sıfır satırı olmayan bir matris için Hadamard eşitsizliği ne zaman eşitlikle geçerlidir?
:::

::: exercise exr:fdet-volterra-transpose {level=1}
$k$, $0 \le y \le x \le 1$ üçgeni üzerinde sürekli olsun ve $[0, 1]$ üzerinde $u(x) - \int_0^x k(x, y) \, u(y) \, dy = g(x)$ Volterra denklemini (@def:volt-equation) ele alın.

1. $v = K^{\mathsf T} v$ devrik denklemini yazın ve $v = 0$'ın onun tek sürekli çözümü olduğunu gösterin.
2. @thm:fdet-alternative birinci denklem için ne söyler?
:::

::: exercise exr:fdet-distance {level=2}
$[0, 1]$ üzerinde $k(x, y) = |x - y|$ olsun.

1. Sürekli bir $u$'nun, ancak ve ancak $u'' = 2\lambda u$, $u'(0) + u'(1) = 0$ ve $u(0) + u(1) = u'(1)$ ise $u = \lambda K u$'yu çözdüğünü gösterin.
2. $u$'yu $\frac12$ noktasına göre çift ve tek kısımlarına ayırın ve bütün karakteristik değerleri bulun. Bunlardan tam olarak birinin pozitif olduğunu gösterin.
:::

::: exercise exr:fdet-min-determinant {level=2}
$[0, 1]$ üzerinde $k(x, y) = \min(x, y)$ olsun ve $K_n$, $1 \le i, j \le n$ için elemanları $\frac1n k(\frac in, \frac jn)$ olan matris olsun. @ex:fdet-opening örneğindeki gibi şunu gösterin:
$$ \det(I - \lambda K_n) = \frac{\cos \big( (n + \frac12) s \big)}{\cos \frac s2} , \qquad \sin \frac s2 = \frac{\sqrt\lambda}{2n} , $$
ve özdeğerler olmadan $D(\lambda) = \cos \sqrt\lambda$ sonucunu çıkarın.
:::

::: exercise exr:fdet-square-sum {level=2}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $\mu_1, \mu_2, \dots$, $K$'nin, katlılıkları kadar yinelenen, 0'dan farklı özdeğerleri olsun. Şunu gösterin:
$$ \sum_j |\mu_j|^2 \le \int_a^b \!\! \int_a^b |k(x, y)|^2 \, dx \, dy . $$
Önce bunu matrisler için ispatlayın. Sonra @thm:fdet-limit ve @thm:argp-hurwitz teoremlerini kullanın.
:::

::: exercise exr:fdet-exponential-coefficients {level=2}
$[0, 1]$ üzerinde $k(x, y) = e^{xy}$ olsun. $D(\lambda)$'da $1$, $\lambda$ ve $\lambda^2$'nin katsayılarını seriler olarak yazın ve altı basamağa kadar hesaplayın. Derecesi 2 olan polinom $\lambda = \frac12$'de ne kadar iyidir?
:::

::: exercise exr:fdet-two-intervals {level=2}
$k_{11}, k_{12}, k_{21}, k_{22}$, $[0, 1]$ üzerinde, operatörleri $K_{pq}$ olan sürekli çekirdekler olsun. Şu sistemi ele alın:
$$ u_1 - \lambda (K_{11} u_1 + K_{12} u_2) = g_1 , \qquad u_2 - \lambda (K_{21} u_1 + K_{22} u_2) = g_2 . $$

1. Onu $X = [0, 1] \cup [2, 3]$ kümesi üzerinde bir tane $u - \lambda K u = g$ denklemi olarak yazın. Determinantı hangisidir ve @thm:fdet-limit ile @thm:fdet-zeros teoremlerinin ispatları onun için neden geçerlidir?
2. $k_{11} = k_{22} = 0$ olsun ve $l$, $K_{12} K_{21}$'in çekirdeği olsun. Determinantın $D_l(\lambda^2)$ olduğunu gösterin.
3. $k_{11} = k_{22} = 0$, $k_{12}(x, y) = xy$ ve $k_{21}(x, y) = 1$ için karakteristik değerleri bulun.
:::

::: exercise exr:fdet-weak-hs {level=2}
1. $k$, $[0, 1]$ üzerinde, bir $\alpha < \frac12$ üssüyle zayıf tekilliği olan bir çekirdek olsun. $K$'nin $L^2[0, 1]$ üzerinde bir Hilbert-Schmidt operatörü olduğunu gösterin. $\iint |x - y|^{-2\alpha} \, dx \, dy$'yi hesaplayın.
2. $|x - y|^{-1/2}$ çekirdeğinin $L^2([0, 1]^2)$'de olmadığını gösterin.
3. $[0, 1]$ üzerindeki $\log |x - y|$ çekirdeği için Hilbert-Schmidt normunu hesaplayın.
:::

::: exercise exr:fdet-ab-ba {level=2}
$a$ ve $b$ bir aralık üzerinde sürekli çekirdekler olsun ve $l$ ile $m$, $AB$ ile $BA$'nın çekirdekleri olsun. $D_l = D_m$ olduğunu gösterin. $AB$ ve $BA$'nın özdeğerleri için bundan ne çıkar?
:::

::: exercise exr:fdet-fourth-powers {level=2}
$k(x, y) = \min(x, y) - xy$ için $\int_0^1 k_2(x, x) \, dx$'i hesaplayın ve $\sum_n \frac{1}{n^4}$'ün değerini çıkarın. Onu $D(\lambda) = \frac{\sin \sqrt\lambda}{\sqrt\lambda}$'nın katsayılarıyla kontrol edin.
:::

::: exercise exr:fdet-gauss-kernel {level=2 compute=true}
$[0, 1]$ üzerinde $k(x, y) = e^{-(x - y)^2}$ olsun. @alg:fdet-matrix algoritmasını Gauss kurallarıyla, örneğin `examples/N24/fredholm` paketiyle kullanın.

1. $D(1)$'i 2, 4, 6 ve 8 düğümle hesaplayın. Kaç basamak doğrudur?
2. $D$'nin en küçük iki sıfırını sekiz basamağa kadar bulun.
3. $n = 8$ ve $n = 16$ için, adımı $\frac1n$ olan toplamla $D(1)$ değeri nedir? Neden o kadar daha kötüdür?
:::

::: exercise exr:fdet-lean {level=2 lean=true}
1. Karmaşık bir $m \times n$ matris $A$ ve karmaşık bir $n \times m$ matris $B$ için $\det(1 + AB) = \det(1 + BA)$ olduğunu Lean'de ispatlayın. @lem:fdet-sylvester lemmasındaki gibi blok matrisleri kullanın. Mathlib'de bu ifade `Matrix.det_one_add_mul_comm` olarak vardır, ama onu kullanmayın.
2. $k(x, y) = \sum_r a_r(x) b_r(y)$ olsun. Elemanları $\delta_{ij} - \lambda \, k(x_i, x_j) w_j$ olan matrisin determinantının, elemanları $\delta_{rs} - \lambda \sum_i w_i b_r(x_i) a_s(x_i)$ olan matrisinkiyle aynı olduğu sonucunu çıkarın.
:::

::: exercise exr:fdet-real-kernel {level=3}
$k$, $X$ üzerinde, zayıf tekilliği olan gerçek bir çekirdek olsun.

1. $u = Ku$'nun karmaşık çözümlerinin gerçek fonksiyonlardan oluşan bir tabanı olduğunu gösterin. @thm:fdet-alternative teoreminin 2. maddesinde, $g$ karmaşık olsa da, $g$'yi gerçek $v$ fonksiyonlarıyla test etmenin yettiğini gösterin.
2. Şimdi $k$, $[0, 1]^2$ üzerinde sürekli ve $\lambda = \lambda_1 + i\lambda_2$ olsun. $u - \lambda K u = g$'yi, $u$'nun gerçek kısmı ve sanal kısmı için gerçek bir sistem olarak yazın. @exr:fdet-two-intervals alıştırmasındaki gibi, bu sistemin determinantının $|D(\lambda)|^2$ olduğunu gösterin.
:::

::: exercise exr:fdet-step {level=3}
$c$ karmaşık bir sayı olsun ve $[0, 1]$ üzerinde $y < x$ için $k(x, y) = 1$, $k(x, x) = c$ ve $y > x$ için $k(x, y) = 0$ olsun.

1. @eq:fdet-series serisinin yakınsadığını ve $D(\lambda) = e^{-c\lambda}$ olduğunu gösterin.
2. $K$ operatörünün, belki 0 dışında, özdeğeri yoktur. Bunun @thm:fdet-trace-formula ile neden çelişmediğini açıklayın. $n$ ve $-n$ terimleri birlikte toplanırsa $e_n(x) = e^{2\pi i n x}$, $n \in \mathbb{Z}$, tabanı için $\sum_n \langle e_n, Ke_n \rangle$ nedir?
3. $\det_2(I - \lambda K)$'yi bulun ve $D(\lambda) \, e^{\lambda \int k(x, x) \, dx}$ ile karşılaştırın.
:::

::: exercise exr:fdet-det2-product {level=3}
$A$ ve $B$ Hilbert-Schmidt operatörleri olsun.

1. $\det_2 \big( (I - A)(I - B) \big) = \det_2(I - A) \, \det_2(I - B) \, e^{- \operatorname{tr} AB}$ olduğunu gösterin.
2. $A$ ve $B$'nin, bir aralık üzerinde $L^2$'de olan $a$ ve $b$ çekirdekleri olsun. $\operatorname{tr} AB = \iint a(x, y) \, b(y, x) \, dx \, dy$ olduğunu gösterin.
3. $\det_2(I - A) \, \det_2(I + A) = \det(I - A^2)$ sonucunu çıkarın.
:::

::: exercise exr:fdet-derivative {level=3}
$k$ ve $h$, $[a, b]^2$ üzerinde sürekli çekirdekler olsun ve karmaşık $t$ için $k_t = k + th$ koyun. $\lambda_0$, $D_k$'nin mertebesi 1 olan bir sıfırı olsun. $u \ne 0$ ve $v \ne 0$, $u = \lambda_0 K u$ ve $v = \lambda_0 K^{\mathsf T} v$ ile sürekli olsun.

1. $\int_a^b uv \, dx \ne 0$ olduğunu gösterin.
2. Küçük $|t|$ için $k_t$ çekirdeğinin $\lambda_0$ yakınında tam olarak bir $\lambda(t)$ karakteristik değeri olduğunu ve $\lambda(t)$'nin $t$'nin holomorf bir fonksiyonu olduğunu gösterin.
3. Şunu gösterin:
$$ \lambda'(0) = - \lambda_0^2 \, \frac{\iint h(x, y) \, u(y) \, v(x) \, dx \, dy}{\int uv \, dx} . $$
4. Formülü $[0, 1]$ üzerinde $k(x, y) = xy$ ve $h(x, y) = 1$ için kontrol edin.
:::

::: exercise exr:fdet-circle-kernel {level=4 source=rudin1959}
Bu alıştırmada, $[0, 2\pi]$ üzerindeki $e(x - y)$ çekirdeği için $\sum_j |\mu_j| = \infty$ olan, periyodu $2\pi$ olan sürekli bir $e$ fonksiyonu kurarsınız. $P_0 = Q_0 = 1$ olsun ve
$$ P_{j+1}(z) = P_j(z) + z^{2^j} Q_j(z) , \qquad Q_{j+1}(z) = P_j(z) - z^{2^j} Q_j(z) . $$

1. $P_j$'nin derecesinin $2^j - 1$, bütün katsayılarının $\pm 1$ olduğunu ve $|z| = 1$ için $|P_j(z)|^2 + |Q_j(z)|^2 = 2^{j+1}$ olduğunu gösterin.
2. $e(t) = \sum_{j \ge 1} j^{-2} \, 2^{-j/2} \, e^{i 2^j t} P_j(e^{it})$ serisinin düzgün yakınsadığını gösterin.
3. $e$'nin Fourier katsayılarını ve operatörün özdeğerlerini bulun ve $\sum_j |\mu_j| = \infty$ olduğunu gösterin.
:::

## Konuşalım

1. Fredholm determinantı çekirdeğe ihtiyaç duyar, $\det_2$ ise yalnızca operatöre. İkisinden hangisini bir hesap için, hangisini bir ispat için seçerdiniz?
2. Alternatif, kompakt operatörlerle ya da $D(\lambda)$ ile ispatlanabilir. Her ispat, ötekinin vermediği neyi verir?
3. $D$'nin mertebesi 2 olan bir sıfırının bir ya da iki çözümü olabilir. Çekirdek yalnızca bir hatayla biliniyorsa hangi durumda olduğunuza sayılardan nasıl karar verirdiniz?
