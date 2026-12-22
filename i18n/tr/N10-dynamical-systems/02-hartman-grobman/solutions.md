---
title: Çözümler
source: content/N10-dynamical-systems/02-hartman-grobman/solutions.md
source_hash: "4db379c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hgr-linear-maps
1. $\operatorname{diag}(2, 1)$ matrisinin özdeğerlerinden biri $1$'dir, bu yüzden matris hiperbolik değildir. $\operatorname{diag}(3, \frac13)$ hiperboliktir, $E^u$ $x$ ekseni, $E^s$ $y$ eksenidir. Satırları $(1, 1)$ ve $(1, 0)$ olan matrisin özdeğerleri $\phi = \frac{1 + \sqrt 5}{2}$ ve $-1/\phi$'dir, çünkü $\mu^2 - \mu - 1 = 0$. Bu matris hiperboliktir; $E^u$ alt uzayını $(\phi, 1)$, $E^s$ alt uzayını $(-1/\phi, 1)$ vektörü gerer.
2. $\gamma = \log 4 / \log \frac12 = -2$. $(1, 1)$ noktasından geçen eğri $x > 0$ için $y = 1/x^2$'dir.
3. Matrisi için $\mu^2 = -\frac14$ olur, bu yüzden özdeğerleri $\pm \frac i2$'dir ve modülleri $\frac12$'dir. $A^2 = -\frac14 I$ olduğundan her iki adım birlikte bir $z$ noktasını $-z/4$'e gönderir: yörünge orijin etrafında dönerken ortalama olarak $\frac12$ çarpanıyla küçülür.
:::

::: answer chk:hgr-hyperbolic
1. $0$ noktasındaki türev $\operatorname{diag}(\frac12, 3)$'tür, bu yüzden $0$ bir eyerdir.
2. $a = 0$ için dönüşüm $(1 + y, \, 0.3 x)$'tir ve tek sabit noktası $(\frac{10}{7}, \frac37)$'dir. Türevin satırları $(0, 1)$ ve $(0.3, 0)$'dır, özdeğerleri $\pm \sqrt{0.3} = \pm 0.5477$'dir. Bu yüzden sabit nokta bir çukurdur.
3. Evet: $e^{-1}$ ve $e^{-2}$ özdeğerleri $1$'den küçüktür, @prop:hgr-time-one önermesinin kararlı düğüm için öngördüğü gibi.
:::

::: answer chk:hgr-theorem
1. $T(u)$'nun kararlı kısmı, $f^{-1}(x)$ noktasında hesaplanan $u_s$ ve $\Phi(u)_s$'dir. Bu yüzden $f^{-1}$'in bütün $\mathbb{R}^n$ üzerinde tanımlı olması gerekir. $T(u)$'nun sürekli olması için de $f^{-1}$ sürekli olmalıdır.
2. Burada $F = (y^2, 0)$'dır, bu yüzden $u_u = 0$. $f^{-k}(x, y)$ noktasının ikinci koordinatı $y/2^k$'dir, dolayısıyla $u_s = -\sum_{k \ge 1} 2^{-(k-1)} y^2 4^{-k} = -\frac{y^2}{4} \cdot \frac87 = -\frac{2y^2}{7}$. Böylece $h(x, y) = (x - \frac27 y^2, \, y)$ olur ve $h(f(x, y)) = (\frac x2 + y^2 - \frac87 y^2, \, 2y) = (\frac12 (x - \frac27 y^2), \, 2y)$.
3. Yalnızca $h = I$: @lem:hgr-unique gereğince $F = G = 0$ iken sınırlı tek çözüm $u = 0$'dır.
:::

::: answer chk:hgr-flows
1. $h_s(\mathbf{0}) = e^{-sB} h(\varphi_s(\mathbf{0})) = e^{-sB} h(\mathbf{0}) = \mathbf{0}$, çünkü $\mathbf{0}$ bir denge noktasıdır.
2. Bir çözüm boyunca $z = y + c x^2$ için $z' = 2y + x^2 - 2c x^2$ olur ve $z' = 2z$ için $1 - 2c = 2c$ gerekir. Yani $c = \frac14$ ve $h(x, y) = (x, y + x^2/4)$.
3. Evet. $h_s - I$'nın sınırlı olduğunu göstermek için $\varphi_s - e^{sB}$ farkını sınırlayan @eq:hgr-voc kullanılır, ayrıca her $s$ için $\varphi_s$'nin bir homeomorfizma olması kullanılır.
:::

::: answer chk:hgr-not-smooth
1. $h(x) = x^3$, çünkü $(2x)^3 = 8x^3$.
2. $\frac19 = (\frac13)^2$ mertebesi $2$ olan bir rezonanstır. $m_1 + m_2 \ge 2$ olan $2^{-m_1} 3^{-m_2}$ çarpımları hiçbir zaman $\frac12$ ya da $\frac13$'e eşit olmaz, bu yüzden $\frac12$ ve $\frac13$ rezonant değildir.
3. $h(f(x, y)) = (2x, \, 3y + x^2 + 4c x^2)$ ve $A h(x, y) = (2x, \, 3y + 3c x^2)$'dir, dolayısıyla $c = -1$.
:::

::: answer chk:hgr-periodic-orbits
1. $Df^2(p_0) = Df(p_1) Df(p_0) = \operatorname{diag}(\frac23, \frac34)$. Çevrim hiperboliktir ve her çarpan bir eyer olduğu hâlde çevrim çeker.
2. Çarpanlar $1$, $e^{-0.4\pi} = 0.2846$ ve $e^{-0.2\pi} = 0.5335$'tir. Çevrim hiperboliktir ve çeker.
3. Akış $\Gamma$'nın noktalarını $\Gamma$ boyunca hareket ettirir ve $\varphi_T$ hepsini sabit tutar, bu yüzden $\mathbf{f}(\mathbf{p})$ teğet vektörü $1$ için bir özvektördür. Bir dönüşüm periyodik bir noktayı sıçramalarla hareket ettirir ve dinamiğin sabit tuttuğu bir yön yoktur.
:::

::: answer chk:hgr-koenigs
1. $w = 1/x$ ile dönüşüm $w \mapsto (w + 1)/\lambda$ olur ve $w + \frac{1}{1 - \lambda}$ ifadesi $1/\lambda$ ile çarpılır. Böylece $\varphi(x) = \dfrac{(1 - \lambda) x}{1 - \lambda + x}$ bulunur. Bu fonksiyon için $\varphi(0) = 0$, $\varphi'(0) = 1$ ve $1/\varphi(f(x)) = 1/(\lambda \varphi(x))$ olur.
2. $\varphi = x + 4x^2 + \frac{32}{3} x^3 + c x^4 + \cdots$ yazın. $\varphi(f(x))$ içinde $x^4$'ün katsayısı, $f^2$, $f^3$ ve $f^4$ terimlerinden $4 \cdot 1 + \frac{32}{3} \cdot \frac34 + \frac{c}{16} = 12 + \frac{c}{16}$ olur. Bunu $\frac c2$ ile eşitlemek $c = \frac{192}{7}$ verir.
3. Formül $\lambda^n$'ye böler. $\lambda = 0$ için $x \mapsto \lambda x = 0$ dönüşümüne hiçbir eşleniklik olamaz, çünkü $h \circ f = 0$ olsaydı $h$ sabit olurdu.
:::

## Alıştırmalar

::: solution exr:hgr-which-hyperbolic
İlk matris hiperboliktir, $E^u$ $x$ ekseni, $E^s$ $y$ eksenidir. Dik açılı dönme matrisinin özdeğerleri $\pm i$'dir, kayma matrisinin çift katlı özdeğeri $1$'dir. İkisi de hiperbolik değildir. Dördüncü matriste $\mu^2 - 3\mu + 1 = 0$ olur, dolayısıyla $\mu = \frac{3 \pm \sqrt 5}{2}$, yani $2.618$ ve $0.382$. Bu matris hiperboliktir, $E^u$'yu $(\phi, 1)$, $E^s$'yi $(1, -\phi)$ gerer, burada $\phi = \frac{1 + \sqrt 5}{2}$. Son matris bir dönmedir, özdeğerleri $0.6 \pm 0.8 i$ olup modülü $1$'dir ve hiperbolik değildir.
:::

::: solution exr:hgr-three-by-three
$3$ özdeğerinin genelleştirilmiş özuzayını $e_1$ ve $e_2$ gerer, $\frac12$'nin özvektörü $e_3$'tür. Yani $E^u = \operatorname{span}(e_1, e_2)$ ve $E^s = \operatorname{span}(e_3)$. Yörünge, bütün $k$ tam sayıları için $A^k x = (3^k + k 3^{k-1}, \, 3^k, \, 2^{-k})$'dır. $k \to \infty$ iken ilk iki koordinat $k 3^{k-1}$ ve $3^k$ gibi büyür, üçüncü koordinat $0$'a yakınsar. $k \to -\infty$ iken ilk ikisi $0$'a yakınsar, üçüncüsü $2^{|k|}$ gibi büyür. Nokta iki alt uzayın hiçbirinde değildir ve yörünge iki yönde de sınırsızdır, @prop:hgr-splitting önermesinin 3. maddesinin söylediği gibi.
:::

::: solution exr:hgr-time-one-eigenvalues
$B$'nin özdeğerleri $\mu_1, \mu_2$ ise, Jordan biçimi ya da @prop:hgr-time-one gereğince $e^B$'nin özdeğerleri $e^{\mu_1}, e^{\mu_2}$'dir. $|e^\mu| = e^{\operatorname{Re} \mu}$ olduğundan, ancak ve ancak $\operatorname{Re} \mu = 0$ ise modül $1$'dir. Satırları $(1, -1)$ ve $(1, 1)$ olan $B$ matrisinin özdeğerleri $1 \pm i$'dir ve $e^B = e \begin{pmatrix} \cos 1 & -\sin 1 \\ \sin 1 & \cos 1 \end{pmatrix}$ matrisinin karmaşık özdeğerleri $e^{1 \pm i}$'dir, modülleri $e$'dir.
:::

::: solution exr:hgr-henon-fixed
$a = 0.3$ ve $b = 0.3$ için sabit noktalar $0.3 x^2 + 0.7 x - 1 = 0$ denklemini sağlar, yani $x = (-0.7 \pm 1.3)/0.6$, buradan $x = 1$ ve $x = -\frac{10}{3}$. Sabit noktalar $(1, 0.3)$ ve $(-\frac{10}{3}, -1)$'dir. Türevin izi $-0.6 x$, determinantı $-0.3$'tür. $(1, 0.3)$ noktasında özdeğerler $\mu^2 + 0.6 \mu - 0.3 = 0$ denklemini sağlar, yani $\mu = -0.3 \pm \sqrt{0.39}$, buradan $0.3245$ ve $-0.9245$: bir çukur. $(-\frac{10}{3}, -1)$ noktasında $\mu^2 - 2\mu - 0.3 = 0$ olur, yani $\mu = 1 \pm \sqrt{1.3}$, buradan $2.1402$ ve $-0.1402$: bir eyer. Genel olarak $a x^2 + 0.7 x - 1 = 0$ denkleminin $a = 0$ için gerçek kökü vardır, $a \ne 0$ için de $0.49 + 4a \ge 0$ iken vardır. Dolayısıyla $H$'nin ancak ve ancak $a \ge -0.1225$ ise bir sabit noktası vardır.
:::

::: solution exr:hgr-classify
Önce $\lambda, \mu > 0$ ve ikisinin de $1$'den küçük olduğunu varsayın. $\lambda^\alpha = \mu$ olacak şekilde $\alpha > 0$ seçin, yani $\alpha = \log \mu / \log \lambda$, ve $h(x) = \operatorname{sign}(x) |x|^\alpha$ olsun. Bu, $\mathbb{R}$'nin bir homeomorfizmasıdır ve $h(\lambda x) = \lambda^\alpha h(x) = \mu h(x)$. Aynı formül ikisi de $1$'den büyükse ve ikisi de negatifse işe yarar, çünkü $h(\lambda x) = \operatorname{sign}(\lambda) |\lambda|^\alpha h(x)$ ve $|\lambda|^\alpha = |\mu|$.

Tersine, $h$ dönüşümü $x \mapsto \lambda x$ dönüşümünü $x \mapsto \mu x$ dönüşümüne eşlenik yapsın. $\mathbb{R}$'nin bir homeomorfizması kesin monotondur. $h$ artansa $x \mapsto \mu x = h(\lambda h^{-1}(x))$ dönüşümü ancak ve ancak $\lambda > 0$ ise artandır. $h$ azalansa da aynısı geçerlidir, çünkü iki yön değişimi birbirini götürür. Yani $\lambda$ ve $\mu$ aynı işarete sahiptir. Bir eşleniklik, $0$ sabit noktasına yakınsayan yörüngeleri $h(0) = 0$'a yakınsayan yörüngelere götürür, çünkü $0$ iki dönüşümün de tek sabit noktasıdır. Dolayısıyla ancak ve ancak $|\mu| < 1$ ise $|\lambda| < 1$ olur.
:::

::: solution exr:hgr-adapted-two
1. Karakteristik polinom $\mu^2 - \mu + \frac12$'dir, kökleri $\frac{1 \pm i}{2}$ olup modülleri $\frac{1}{\sqrt 2}$'dir, bu yüzden $A$ büzendir. Ama $A e_2 = (1, 1)$ vektörünün uzunluğu $\sqrt 2$'dir, dolayısıyla Öklid operatör normu en az $\sqrt 2$'dir.
2. $A(x, y) = (y, \, y - x/2)$, dolayısıyla $\lVert A(x, y) \rVert^2 = y^2 + (2y - x - y)^2 = y^2 + (y - x)^2 = x^2 - 2xy + 2y^2$, bu da $x^2 + (2y - x)^2 = 2x^2 - 4xy + 4y^2$ ifadesinin yarısıdır.
3. $\lambda = \frac{1 + i}{2}$ için $w = (1, \lambda)$ vektörü bir özvektördür. Gerçek ve sanal kısımları $u = (1, \frac12)$ ve $v = (0, \frac12)$ bir taban oluşturur ve bu tabanda $A$, $\frac12 \begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$ olarak etki eder: bir dönmeyi $\frac{1}{\sqrt 2}$ ölçeklemesi izler. $(x, y)$ noktasının bu tabandaki koordinatları $(x, \, 2y - x)$'tir ve norm, koordinatların Öklid normudur.
:::

::: solution exr:hgr-planar-conjugacy
@exr:hgr-classify alıştırması gereğince $2^{-\alpha} = \frac13$ olacak şekilde $h_1(x) = \operatorname{sign}(x) |x|^\alpha$, yani $\alpha = \log 3 / \log 2 = 1.585$, $x/2$ dönüşümünü $x/3$ dönüşümüne eşlenik yapar. Ayrıca $2^\beta = 5$ olacak şekilde $h_2(y) = \operatorname{sign}(y) |y|^\beta$, yani $\beta = \log 5 / \log 2 = 2.322$, $2y$ dönüşümünü $5y$ dönüşümüne eşlenik yapar. O zaman $h(x, y) = (h_1(x), h_2(y))$, $\operatorname{diag}(\frac12, 2)$ dönüşümünü $\operatorname{diag}(\frac13, 5)$ dönüşümüne eşlenik yapar. İki üs de $1$'i aştığı için $h$, $0$ noktasında türevlenebilirdir ve $Dh(0) = 0$'dır. Üsleri $1/\alpha$ ve $1/\beta$ olan $h^{-1}$ ise türevlenebilir değildir.
:::

::: solution exr:hgr-power-conjugacy
$\alpha = \log 3 / \log 2$ ile $h(x) = \operatorname{sign}(x) |x|^\alpha$. $\alpha > 1$ olduğundan $h(x)/x \to 0$, yani $h'(0) = 0$. Ters fonksiyon $\operatorname{sign}(y) |y|^{1/\alpha}$ için $|y|^{1/\alpha} / |y| \to \infty$ olur ve $0$'da türevlenebilir değildir. $k$ fonksiyonu $0$'da türevlenebilirse, $k(x/2) = k(x)/3$ eşitliğinin $0$'da türevini almak $k'(0)/2 = k'(0)/3$ verir, yani $k'(0) = 0$.
:::

::: solution exr:hgr-koenigs-second
$f = \lambda x + x^2$ ile $\varphi(f(x)) = \lambda x + (1 + a \lambda^2) x^2 + (2a\lambda + b \lambda^3) x^3 + O(x^4)$ olur ve bu, $\lambda x + \lambda a x^2 + \lambda b x^3 + O(x^4)$ ile eşit olmalıdır. Yani $a(\lambda - \lambda^2) = 1$ ve $b(\lambda - \lambda^3) = 2a\lambda$, yani
$$ a = \frac{1}{\lambda (1 - \lambda)}, \qquad b = \frac{2}{\lambda (1 - \lambda)(1 - \lambda^2)} . $$
$\lambda = \frac12$ için bunlar $4$ ve $2 / \frac{3}{16} = \frac{32}{3}$ olur.
:::

::: solution exr:hgr-cycle-multipliers
1. $r$ için denklem $\theta$'ya bağlı değildir ve $r = 1$ onun bir denge noktasıdır, bu yüzden birim çember periyodu $2\pi$ olan bir periyodik yörüngedir. Her çözüm $2\pi$ zaman sonra kesite döner, dolayısıyla Poincaré dönüşümü, $r' = r - r^3$ denkleminin zaman-$2\pi$ dönüşümü $R$'dir. $r - r^3$ fonksiyonunun $1$ noktasındaki türevi $-2$'dir, bu yüzden bir boyutta @prop:hgr-time-one gereğince $R'(1) = e^{-4\pi}$. Çarpanlar $1$ ve $e^{-4\pi} = 3.5 \times 10^{-6}$'dır.
2. Kartezyen koordinatlarda alan $(x(1 - r^2) - y, \, y(1 - r^2) + x)$'dir ve diverjansı $2(1 - r^2) - 2r^2 = 2 - 4r^2$'dir. Çember üzerinde bu $-2$'dir ve $\exp \int_0^{2\pi} (-2) \, dt = e^{-4\pi}$.
3. Yeni çarpan $e^{2\pi c}$'dir. $c \ne 0$ iken çevrim hiperboliktir, $c > 0$ iken bir eyerdir.
:::

::: solution exr:hgr-saddle-unstable
@thm:hgr-hartman-grobman gereğince $h(p) = 0$ olan ve $U \cap f^{-1}(U)$ üzerinde $h \circ f = A \circ h$ sağlayan bir $h \colon U \to V$ homeomorfizması vardır. $p$ merkezli, $U$ içinde kalan kapalı bir $N$ yuvarı ve uyarlanmış normda $0$ merkezli, $D \subseteq h(N)$ olan bir $D$ yuvarı alın. $p$'nin her $W$ komşuluğu için $h(W \cap N)$ kümesi, $z_u \ne 0$ olan bir $z = (z_s, z_u)$ noktası içerir. $x = h^{-1}(z)$ için $f^k(x)$ bütün $k$ değerlerinde $N$ içinde kalsaydı, bütün $k$ için $h(f^k(x)) = A^k z$ olurdu ve $\lVert (A^k z)_u \rVert \ge \lambda^{-k} \lVert z_u \rVert \to \infty$. Ama $h(N)$ sınırlıdır, bu bir çelişkidir.
:::

::: solution exr:hgr-adapted-necessary
1. $v \ne 0$ karmaşık olmak üzere $A v = \mu v$ ise, normu $A^k v = \mu^k v$ eşitliğinin gerçek ve sanal kısımlarına uygulayın: bunlar bir sabit çarpı $\lambda^k$ ile sınırlıdır, bu yüzden bütün $k$ için $|\mu|^k \le C \lambda^k$ ve $|\mu| \le \lambda$.
2. $0 < \rho < 1$ olmak üzere $A = \begin{pmatrix} \rho & 1 \\ 0 & \rho \end{pmatrix}$ için $A^k = \rho^k I + k \rho^{k-1} N$. $\lVert A x \rVert \le \rho \lVert x \rVert$ sağlayan bir norm $\lVert A^k \rVert \le \rho^k$ verirdi. Oysa normların denkliğinden, bir $c > 0$ sabiti için $\lVert A^k e_2 \rVert \ge c k \rho^{k-1}$. Yani $\lambda = \rho$ olamaz.
3. $A = P D P^{-1}$ ve $D$, $\mathbb{C}$ üzerinde köşegen ise, gerçek vektörlere kısıtlanmış $\lVert x \rVert = \max_i |(P^{-1} x)_i|$ normu, $\rho$ spektral yarıçap olmak üzere $\lVert A x \rVert \le \rho \lVert x \rVert$ verir. Bunu $E^s$ ve $E^u$ üzerinde ayrı ayrı yapmak $\lambda = \max(\rho_s, \rho_u)$ verir.
:::

::: solution exr:hgr-continuous-dependence
$F = 0$ iken $f$ dönüşümü $A$'nın kendisidir ve @eq:hgr-operator içindeki operatör $T_G(u)_s = A u_s \circ A^{-1} + G(I + u)_s \circ A^{-1}$ ve $T_G(u)_u = A^{-1}(u_u \circ A - G(I + u)_u)$ olur. Bu operatör $\kappa = \lambda + \delta$ sabitiyle bir büzülmedir, çünkü $\lambda(1 + \delta) \le \lambda + \delta$. Sabit bir $u$ için $\lVert T_G(u) - T_{G'}(u) \rVert_\infty \le \lVert G - G' \rVert_\infty$. O zaman
$$ \lVert u_G - u_{G'} \rVert_\infty = \lVert T_G(u_G) - T_{G'}(u_{G'}) \rVert_\infty \le \kappa \lVert u_G - u_{G'} \rVert_\infty + \lVert G - G' \rVert_\infty , $$
bu da $C = 1/(1 - \lambda - \delta)$ ile istenen sınırı verir.
:::

::: solution exr:hgr-resonant-family
1. @prop:hgr-no-c2 ispatı, $2$ ve $4$ yerine $\lambda$ ve $\lambda^2$ konarak aynen geçerlidir. $\lambda \ne \lambda^2$ olduğundan birinci mertebe $L = \operatorname{diag}(a, d)$ verir. İkinci mertebede ikinci bileşende $x^2$'nin katsayısı solda $d + \lambda^2 \alpha$, sağda $\lambda^2 \alpha$'dır, dolayısıyla $d = 0$.
2. Koşul, $g(x) = c x^2 \log|x|$ için $g(\lambda x) = \lambda^2 g(x) - x^2$'dir. $g(\lambda x) = \lambda^2 g(x) + c \lambda^2 \log \lambda \, x^2$ olduğundan $c = -1/(\lambda^2 \log \lambda)$ gerekir. @prop:hgr-no-c2 önermesindeki gibi $g$ bir $C^1$ fonksiyondur.
3. $h(x, y) = (x, y + c x^2)$ ile koşul $1 + c \lambda^2 = \mu c$ olur ve $c = 1/(\mu - \lambda^2)$ ile çözülür.
:::

::: solution exr:hgr-koenigs-repelling
$f'(0) \ne 0$ olduğundan ters fonksiyon teoremi, $0$ yakınında $g(0) = 0$ ve $g'(0) = 1/\lambda$ olan bir $C^2$ ters fonksiyon $g$ verir ve $0 < |1/\lambda| < 1$. @thm:hgr-koenigs teoremini $g$'ye uygularsak, $\varphi(x) = \lim (1/\lambda)^{-n} g^n(x) = \lim \lambda^n g^n(x)$ bir $C^1$ difeomorfizmadır ve $\varphi \circ g = \varphi / \lambda$. $x$ yerine $f(x)$ koyunca $\varphi(x) = \varphi(f(x))/\lambda$ elde edilir. $f(x) = 2x + x^2 = (1 + x)^2 - 1$ için $\varphi(x) = \log(1 + x)$ fonksiyonu $\varphi(f(x)) = 2 \log(1 + x)$ sağlar ve ikinci mertebeye kadar $\varphi(x) = x - \frac12 x^2$. Teklikten dolayı bu, Koenigs fonksiyonudur.
:::

::: solution exr:hgr-compute-grid
1. `linearize` paketiyle, ızgara üzerinde `Saddle{Ls: 0.5, Lu: 3, F: ...}` ve `Residual` en büyük hataları $n = 5$ için $5 \times 10^{-5}$, $n = 10$ için $9 \times 10^{-8}$ ve $n = 15$ için yaklaşık $10^{-15}$ olarak verir. Daha fazla terim hiçbir şeyi değiştirmez.
2. Serinin terimleri $F(f^k(z)) / \lambda_u^{k+1}$ ve $\lambda_s^{k-1} F(f^{-k}(z))$'dır ve $F$ yarıçapı $2$ olan diskin dışında sıfırdır. $0$'ın kararlı ve kararsız eğrileri üzerinde olmayan bir nokta için ileri ve geri yörüngeler sonunda kalıcı olarak diskin dışına çıkar ve iki toplam da sonludur. $0$ dışındaki ızgara noktaları bu türdendir ve hataların gösterdiği gibi $15$ terim hepsini kapsar. İki eğrinin yakınında yörüngeler daha uzun kalır ve orada $|F(w)| \le 0.2 \lVert w \rVert^2$ çarpanı terimleri yine de iki hızdan küçük tutar.
3. Fark bölümleri, $0.2$ için $0.58$ ve $2$ için $5.8$ Lipschitz sabitlerini verir. İlki zaten $\frac12$'nin üstündedir ve yöntem yine de işe yarar, çünkü @lem:hgr-unique lemmasının varsayımı yeterlidir ama gerekli değildir. $2$ ile yöntem başarısız olur: `Inverse`, $441$ ızgara noktasının yaklaşık $190$'ında yakınsamaz ve $h(f(z)) = A h(z)$ eşitliğindeki en büyük hata yaklaşık $3$'tür.
:::

::: solution exr:hgr-lean
`!![a, b; c, d]` ile verilen bir $2 \times 2$ matrisin determinantı $ad - bc$'dir (`Matrix.det_fin_two_of`), izi $a + d$'dir (`Matrix.trace_fin_two_of`). $A$ için bunlar $2 \cdot \frac12 - 0 = 1$ ve $2 + \frac12 = \frac52$'dir ve `norm_num` iki hedefi de kapatır. Karakteristik polinom $\mu^2 - \frac52 \mu + 1 = (\mu - 2)(\mu - \frac12)$'dir. Tanım `noncomputable`'dır, çünkü gerçek sayılarda bölme öyledir. Dosya Mathlib ile kontrol edildi.

```lean
import Mathlib

/-- The diagonal matrix with the entries 2 and 1/2. -/
noncomputable def hgrA : Matrix (Fin 2) (Fin 2) ℝ := !![2, 0; 0, 1 / 2]

theorem hgrA_det : hgrA.det = 1 := by
  rw [hgrA, Matrix.det_fin_two_of]
  norm_num

theorem hgrA_trace : hgrA.trace = 5 / 2 := by
  rw [hgrA, Matrix.trace_fin_two_of]
  norm_num

/-- The characteristic polynomial μ² - (5/2) μ + 1 vanishes at 2 and at 1/2. -/
theorem hgrA_roots :
    (2 : ℝ) ^ 2 - 5 / 2 * 2 + 1 = 0 ∧ (1 / 2 : ℝ) ^ 2 - 5 / 2 * (1 / 2) + 1 = 0 := by
  norm_num
```
:::

::: solution exr:hgr-hartman
1. Hartman'ın lemması, $A$ hiperbolik ve $F$ bütün $\mathbb{R}^n$ üzerinde küçük ve küçük Lipschitz sabitli olmak üzere $x \mapsto Ax + F(x)$ biçimindeki bir dönüşümle ilgilidir. Bu, @prop:hgr-cutoff önermesinin ürettiği ortamdır. Lemma, dönüşümü $A$'ya eşleyen, $u$ sınırlı olmak üzere $I + u$ biçiminde bir homeomorfizma olduğunu ileri sürer, tıpkı @lem:hgr-unique gibi.
2. İki ispat da $u$'yu kararlı ve kararsız kısımlarına ayırır ve her birini ileri ya da geri yörüngeler boyunca çözer. @lem:hgr-unique lemmasında küçük Lipschitz sabiti operatörü bir büzülme yapar ve $f$'yi tersinir kılar. Okuyucu bunun Hartman'ın kestirimlerinde nerede devreye girdiğini kontrol etmelidir.
3. Bu bölümde dönüşümlerden akışlara geçiş, @thm:hgr-flows teoremindeki gibi tekliğe dayanır. Hartman'ın bütün akışla değişmeli bir eşleniklik elde etme biçimiyle karşılaştırın.
:::

::: solution exr:hgr-grobman
1. Grobman, doğrusal kısmının gerçek kısmı sıfır olan özdeğeri bulunmayan $\mathbf{x}' = B\mathbf{x} + \mathbf{g}(\mathbf{x})$ otonom sistemini ele alır. Denge noktası yakınında bir homeomorfizmanın onun çözümlerini doğrusal sistemin çözümlerine taşıdığını ileri sürer.
2. Bu varsayımlar $\mathbf{0}$'ın hiperbolik bir denge noktası olduğunu söyler, bu yüzden homeomorfizmayı @thm:hgr-flows verir.
3. $x' = x - x^3$ denkleminin hiperbolik denge noktası $0$'dır ve doğrusal kısmı $x' = x$'tir. Denklemin $\pm 1$ olmak üzere iki denge noktası daha vardır, $x' = x$ ise yalnızca birine sahiptir ve bütün $\mathbb{R}$ üzerinde akışların bir eşlenikliği denge noktalarını denge noktalarına eşler. Dolayısıyla iki akış $\mathbb{R}$ üzerinde eşlenik değildir.
:::
