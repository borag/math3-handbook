---
title: Çözümler
source: content/N10-dynamical-systems/03-stable-manifolds/solutions.md
source_hash: "9aa3a2bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stm-stable-sets
1. $(2, 4)$ noktasından: $(1, 1)$, $(\frac12, \frac14)$, $(\frac14, \frac1{16})$ ve hep $y - x^2 = 0$. $(2, 3)$ noktasından: $(1, -1)$, $(\frac12, -\frac{15}4)$, $(\frac14, -\frac{127}{16})$ ve $y - x^2 = -1, -2, -4, -8$.
2. Bir $p$ çukurunun, bütün noktaları $p$'ye yakınsayan bir $U$ komşuluğu vardır (@prop:hgr-sink). Bir $x$ noktası, ancak ve ancak bir $f^k(x)$ noktası $U$ içindeyse $W^s(p)$ içindedir. Bu yüzden $W^s(p) = \bigcup_k f^{-k}(U)$ olur ve bu, açık kümelerin birleşimidir.
3. $f'(x) = \frac12 + \frac32 x^2 > 0$ ve $x \to \pm\infty$ iken $f(x) \to \pm\infty$ olduğundan $f$ bir difeomorfizmadır. Sabit noktaları $x^3 = x$ denkleminin çözümleridir: bunlar $f'(0) = \frac12$ olan bir çukur olan $0$ ile $f'(\pm 1) = 2$ olan kaynaklar olan $\pm 1$'dir. $f(x) - x = \frac12 x(x^2 - 1)$ olduğundan $(0, 1)$ içindeki yörüngeler azalarak $0$'a yakınsar, $(1, \infty)$ içindeki yörüngeler ise artarak sonsuza ıraksar. Negatif $x$ için durum simetriktir. Böylece $W^s(0) = (-1, 1)$, $W^u(1) = (0, \infty)$ ve $W^u(-1) = (-\infty, 0)$ olur.
:::

::: answer chk:stm-graph-transform
1. $ma + a$ noktası ($ma \in E^s$, $a \in E^u$), $\frac m2 a + 2a$ noktasına gider. Bu nokta, $c = 2a$ için $\frac m4 c + c$ biçimindedir. Yani $\Gamma\sigma(c) = \frac m4 c$ olur ve yinelemeler $\frac{m}{4^k} c$ değerleridir. Grafikler $E^u$'ya yakınsar.
2. Maksimum normuyla $\lVert v \rVert = \max(\lVert v_s \rVert, \lVert v_u \rVert)$ olur ve $C^u$ içinde $\lVert v_s \rVert \le \lVert v_u \rVert$ sağlanır.
3. $\sigma_1(x) = -\frac x8 + \frac78 x^2$ ve $\sigma_2(x) = -\frac{x}{32} + \frac{63}{64} x^2$ bulunur. Tümevarımla $\sigma_k(x) = -\frac{x}{2 \cdot 4^k} + (1 - 8^{-k}) x^2$ olur ve bu, sınırlı kümelerde düzgün olarak $x^2$'ye yakınsar.
:::

::: answer chk:stm-smoothness
1. $A$, $a + Pa$ noktasını $A_u a + A_s P a$ noktasına götürür. Bu nokta, $c = A_u a$ için $c + A_s P A_u^{-1} c$ biçimindedir. Yani $A_* P = A_s P A_u^{-1}$ ve $(A_*)^j P = A_s^j P A_u^{-j}$ olur. Bunun normu en çok $\lambda^{2j} \lVert P \rVert$ kadardır.
2. $\mu < 0$ ise $f(a)$ noktası $p$'nin $a$'ya göre öbür tarafındadır. $a$'dan $f(a)$'ya giden doğru parçası $E^s$'yi keserek $p$'nin yakınından geçer. $f \circ f$ dönüşümünün aynı yönde $\mu^2 > 1$ özdeğeri vardır ve her dalı kendi tarafında tutar.
3. Parabolün $0$ noktasındaki eğimi $2x = 0$ olduğundan parabol $x$ eksenine teğettir. Bu eksen, $\operatorname{diag}(\frac12, 2)$ türevi için $E^s$'dir. @prop:stm-parabola gereğince global kararsız manifold $y$ eksenidir.
:::

::: answer chk:stm-perron
1. $x_{k+1} = A x_k + F(x_k)$ denkleminin kararsız kısmı $(x_k)_u = A_u^{-1} (x_{k+1})_u - A_u^{-1} F_u(x_k)$ verir. Bunu $(x_{k+1})_u$ için yeniden uygularsak şunu elde ederiz:
$$ (x_k)_u = A_u^{-2} (x_{k+2})_u - A_u^{-2} F_u(x_{k+1}) - A_u^{-1} F_u(x_k) . $$
$m$ adım sonra ilk terim $A_u^{-m} (x_{k+m})_u$ olur. Sınırlı bir yörünge için bu terim $0$'a yakınsar ve toplam, @eq:stm-sum içindeki son terim olur.
2. Burada $A_s = \frac12$, $A_u = 2$, $F_s = 0$ ve $F_u(x, y) = x^2$ olur. Böylece $x_k = \xi / 2^k$ ve $y_k = -\sum_{j \ge 0} 2^{-(j+1)} \xi^2 4^{-(k+j)} = -\frac47 \xi^2 4^{-k}$ bulunur. Kararlı küme $y = -\frac47 x^2$ parabolüdür ve bu parabol üzerindeki yörüngeler $y_k = -\frac47 x_k^2$ eşitliğini sağlar.
3. $(x_{k+m})_u$ sınırlı değilse $A_u^{-m} (x_{k+m})_u$ terimi $0$'a yakınsamayabilir ve bu terimi atan adım bozulur. Gerçekten de @eq:stm-sum içindeki toplam ıraksayabilir.
:::

::: answer chk:stm-periodic-orbits
1. $W^s(\Gamma)$, orijin çıkarılmış $z = 0$ düzlemidir. Orada $r \to 1$ olur ve $z$ hep $0$ kalır. $W^u(\Gamma)$, $r = 1$ silindiridir. Orada $t \to -\infty$ iken $z = z_0 e^{0.1 t} \to 0$ olur. $\theta' = 1$ değeri $r$'ye bağlı olmadığından $(r, \theta, 0)$ noktasının asimptotik fazı $(1, \theta, 0)$ olur.
2. Hayır. @thm:dep-liouville gereğince iki aşikâr olmayan çarpanın çarpımı $\exp \int_0^T \operatorname{div} F > 0$ olur. Bu yüzden ikisi aynı işaretlidir. Çarpanlar pozitifse iki manifold da dairesel halkadır, negatifse Möbius şerididir.
3. Poincaré dönüşümü doğrusaldır. Bu yüzden $(u, z)$ koordinatlarında kesişim $(-e^{-0.4\pi} \cdot 0.1, \, -e^{0.2\pi} \cdot 0.1) = (-0.02846, -0.18745)$ olur.
:::

::: answer chk:stm-homoclinic
1. Düzlemsel bir akışın bir eyerinin kararlı ve kararsız manifoldları yörüngelerdir. Bir noktada kesişirlerse o noktadan geçen yörünge ikisinde de bulunur ve iki eğri de orada vektör alanına teğettir. Teğet doğruları çakışır, bu yüzden düzlemi germezler.
2. $u = \tanh t$ ile $du = \operatorname{sech}^2 t \, dt$ olur ve integral $\int_{-1}^1 u^2 \, du = \frac23$ eder.
3. $\gamma / \delta > \frac{4 \cosh \pi}{3\sqrt2 \, \pi \cdot 2} = 1.7394$.
:::

::: answer chk:stm-center
1. Özdeğerler $-1$ ve $0$'dır, bu yüzden $E^c$, $y$ eksenidir. $h'(y) y^3 = -h(y) + y^2$ denkleminde $x = h(y) = c y^2 + d y^4 + \cdots$ yazın: $y^2$ katsayısı $c = 1$, $y^4$ katsayısı $2c = -d$ verir. Böylece $h(y) = y^2 - 2y^4 + \cdots$ olur ve indirgenmiş denklem $y' = y^3$, orijinin kararsız olduğunu gösterir.
2. $x > 0$ üzerinde çözümleri taşıyan $y = C e^{1/x}$ eğrileri, $C = 0$ değilse $x \to 0^+$ iken sınırsızdır. Zamanda geriye yerel değişmezlik gereğince, küçük bir $(0, x_0]$ aralığı üzerindeki bir merkez manifoldu, her noktasından geçen böyle bir eğrinin yayını içerir. Bu manifold aynı zamanda $0$'da $0$'a yakınsayan bir fonksiyonun grafiğidir. Bu yüzden $C = 0$ olur.
3. Evet. $E^u = 0$ ve indirgenmiş denklem $x' = x^2$ için $0$ kararsızdır, çünkü $x > 0$ olan çözümler uzaklaşır. Bu yüzden orijin kararsızdır.
:::

## Alıştırmalar

::: solution exr:stm-linear-sets
$\operatorname{diag}(3, \frac13)$ için $W^u(0)$ $x$ eksenidir, $W^s(0)$ ise $y$ eksenidir. İkinci matrisin özdeğerleri $\frac{3 \pm \sqrt5}{2}$, yani $2.618$ ve $0.382$'dir. Özvektörleri $(1, \frac{\sqrt5 - 1}{2})$ ve $(1, -\frac{1 + \sqrt5}{2})$'dir. $W^u(0)$ birinci özvektörden, $W^s(0)$ ikinci özvektörden geçen doğrudur. Üçüncü matris bir çukurdur: $W^s(0) = \mathbb{R}^2$ ve $W^u(0) = \{ 0 \}$.
:::

::: solution exr:stm-conjugate-sets
1. $f^k(x) \to p$ ise $h$'nin sürekliliğinden $g^k(h(x)) = h(f^k(x)) \to h(p)$ olur. Karşıtı, $g$'yi $f$'ye eşlenik kılan $h^{-1}$ ile elde edilir. Kararsız kümeler $h \circ f^{-1} = g^{-1} \circ h$ eşitliğinden çıkar.
2. $h(f(x, y)) = (2x, \, \frac12 y + x^2 - 4c x^2)$ ve $A h(x, y) = (2x, \, \frac12 y - \frac c2 x^2)$ olur. Bunlar $1 - 4c = -\frac c2$ iken, yani $c = \frac27$ iken eşittir.
3. $A$ için $W^s(0)$ $y$ eksenidir, $W^u(0)$ ise $x$ eksenidir. Bunların $h$ altındaki ters görüntüleri $W^s(0) = \{ x = 0 \}$ ve $W^u(0) = \{ y = \frac27 x^2 \}$ olur.
:::

::: solution exr:stm-henon-tangents
$DH(p_+)$ matrisinin satırları $(-2.8 \cdot 0.6314, 1) = (-1.7678, 1)$ ve $(0.3, 0)$'dır. Özdeğerleri $\lambda_u = -1.9237$ ve $\lambda_s = 0.1559$'dur. İkinci satırdan, $\lambda$ için bir özvektör $(1, 0.3 / \lambda)$ olur: $\lambda_u$ için $(1, -0.1559)$, $\lambda_s$ için $(1, 1.9237)$. $\lambda_u \lambda_s = -0.3$ olduğundan iki eğim $-\lambda_s$ ve $-\lambda_u$'dur. $p_+ = (0.6314, 0.1894)$ noktasındaki teğet doğrular şunlardır:
$$ W^u : \ y - 0.1894 = -0.1559 \, (x - 0.6314) , \qquad W^s : \ y - 0.1894 = 1.9237 \, (x - 0.6314) , $$
ve bunlardan kararlı doğru daha diktir.
:::

::: solution exr:stm-flow-sets
$y = c x^2$ üzerinde $y' = 2c x x' = -2c x^2$ olur. Sistem ise $y' = y + x^2 = (c + 1) x^2$ ister. Bu yüzden $c = -\frac13$ olur. $w = y + \frac13 x^2$ olsun. O zaman $w' = y + x^2 - \frac23 x^2 = w$ olur, yani $w = w_0 e^t$. Bir çözüm yalnızca $w_0 = 0$ ise $0$'a yakınsar. $w = 0$ üzerinde $x = \xi e^{-t} \to 0$ ve $y = -\frac13 x^2 \to 0$ olur. Bu yüzden $W^s(0)$, $y = -\frac13 x^2$ parabolüdür. Zamanda geriye gidildiğinde $\xi = 0$ değilse $x = \xi e^{-t}$ sınırsızdır. $y$ ekseninde ise $t \to -\infty$ iken $y = y_0 e^t \to 0$ olur. Bu yüzden $W^u(0)$, $y$ eksenidir.
:::

::: solution exr:stm-cone-check
1. $A(v_u, v_s) = (3 v_u, \frac12 v_s)$ ve $|\frac12 v_s| \le \frac12 |v_u| = \frac16 |3 v_u|$ olur. Öklid normunda $|Av|^2 \ge 9 v_u^2$ ve $|v|^2 = v_u^2 + v_s^2 \le 2 v_u^2$ olduğundan $|Av| \ge \frac{3}{\sqrt2} |v|$ olur.
2. $(v_u, v_s)$ vektörünün görüntüsü $(3v_u + 0.1 v_s, \, 0.1 v_u + 0.5 v_s)$ olur. $t = v_s / v_u \in [-1, 1]$ ile iki parçanın oranı $|0.1 + 0.5t| / |3 + 0.1t|$ olur ve bu oran $t = 1$ iken en büyüktür. Böylece $\gamma' = \frac{0.6}{3.1} = \frac{6}{31} = 0.1935$ bulunur.
:::

::: solution exr:stm-invariance-maps
1. $f(x, \sigma(x)) = (2x, \frac12 \sigma(x) + x^3)$ noktası grafik üzerindeyse grafik değişmezdir, yani $\sigma(2x) = \frac12 \sigma(x) + x^3$ olmalıdır. $\sigma = c x^3$ için bu $8c = \frac c2 + 1$ olur, yani $c = \frac{2}{15}$. $w = y - \frac{2}{15} x^3$ olsun. O zaman $w \circ f = \frac12 y + x^3 - \frac{16}{15} x^3 = \frac12 w$ olur. Bu yüzden $w(f^{-k}(z)) = 2^k w(z)$ eşitliği sağlanır ve geri yörünge ancak $w = 0$ ise $0$'a yakınsar. $w = 0$ üzerinde geri yörünge $(x / 2^k, \frac{2}{15} x^3 / 8^k) \to 0$ olur. Bu yüzden kararsız küme $y = \frac{2}{15} x^3$ eğrisidir.
2. $f(x, 0) = (2x, 0)$ olduğundan $x$ ekseni değişmezdir ve kararsız manifolddur. Bir $x = \tau(y)$ eğrisi, $\tau(\frac12 y) = 2\tau(y) + y^2$ iken değişmezdir. $\tau = c y^2$ için bu $\frac c4 = 2c + 1$ olur, yani $c = -\frac47$ ve kararlı manifold $x = -\frac47 y^2$ eğrisidir.
:::

::: solution exr:stm-linear-graph-transform
1. $A(x, sx) = (2x, \, x + \frac s2 x)$ olur ve bu nokta, eğimi $\frac{1 + s/2}{2} = \frac12 + \frac s4$ olan doğru üzerindedir.
2. $s \mapsto \frac12 + \frac s4$ dönüşümü, sabit noktası $\frac23$ olan bir büzülmedir. Bu yüzden $s_0 = 0$ ile $s_k = \frac23 (1 - 4^{-k})$ ve $s_k - \frac23 = -\frac23 \cdot 4^{-k}$ olur. $y = \frac23 x$ doğrusunu $(3, 2)$ gerer. Bu, $A$'nın $2$ özdeğerine ait özvektörüdür: $A(3, 2) = (6, 4)$. $\frac14$ hızı, kararlı özdeğerin kararsız özdeğere oranı olan $\frac{1/2}{2}$ değeridir.
:::

::: solution exr:stm-perron-flow
Burada $B = \operatorname{diag}(-1, 1)$, $G_s = 0$ ve $G_u(x, y) = x^2$ olur. Denklem şudur:
$$ x(t) = e^{-t} \xi , \qquad y(t) = -\int_t^\infty e^{t - \tau} x(\tau)^2 \, d\tau . $$
$x(\tau) = \xi e^{-\tau}$ ile integral $\xi^2 e^t \int_t^\infty e^{-3\tau} \, d\tau = \frac13 \xi^2 e^{-2t}$ olur. Böylece $y(t) = -\frac13 \xi^2 e^{-2t} = -\frac13 x(t)^2$ bulunur. $t = 0$ anında sınırlı çözümler, @exr:stm-flow-sets içindeki gibi $y = -\frac13 x^2$ üzerinde başlar.
:::

::: solution exr:stm-twisted
1. $S(\theta)$ yansıması $R(\theta) S(0)$ değerine eşittir ve $S(0) R(\phi) = R(-\phi) S(0)$ olur. Bu yüzden $R(-\phi) S(\theta) R(\phi) = R(\theta - \phi) R(-\phi) S(0) = S(\theta - 2\phi)$ bulunur. Dönmeler birbiriyle değişmelidir ve $J = R(\frac\pi2)$ olur.
2. $w = (u, z)$, $\tilde w = R(-\theta/2) w$ yazın ve @eq:stm-twisted içindeki matrise $M(\theta)$ deyin. $\theta' = 1$ olduğundan $\frac{d}{dt} R(\theta/2) = \frac12 J R(\theta/2)$ olur ve $w' = \frac12 J w + R(\theta/2) \tilde w'$ bulunur. Dolayısıyla madde 1 gereğince şu elde edilir:
$$ \tilde w' = R(-\tfrac\theta2) M(\theta) R(\tfrac\theta2) \tilde w - \tfrac12 J \tilde w = \big( -0.05 \, I - 0.15 \, S(0) \big) \tilde w , $$
ve $S(0) = \operatorname{diag}(1, -1)$ eşitliği $\tilde u' = -0.2 \tilde u$ ve $\tilde z' = 0.1 \tilde z$ verir.
3. $\tilde w = R(-\theta) w$ ile aynı hesap aynı köşegen sistemi verir. Bir turdan sonra $R(2\pi) = I$ olur. Bu yüzden Poincaré dönüşümü $(u, z) \mapsto (e^{-0.4\pi} u, e^{0.2\pi} z)$ olur ve pozitif çarpanlar $0.2846$ ve $1.8745$'tir. Kararlı manifold, $\tilde z = 0$ olan kümedir; $\theta$ açısındaki yarı düzlemde $(\cos\theta, \sin\theta)$ yönündeki doğrudur. $\theta$ bir tur attığında bu doğru da bir tam tur yapar, yani dairesel halka olarak kapanır. Kararsız manifold da öyledir.
:::

::: solution exr:stm-nonhyperbolic
$x_0 < 0$ için $x(t) = x_0 / (1 - x_0 t)$ ifadesi $t \to \infty$ iken $0$'a yakınsar ve $y(t) = y_0 e^{-t} \to 0$ olur. $x_0 > 0$ için $x(t)$, $t = 1/x_0$ anında patlar. $x_0 = 0$ için çözüm $0$'a yakınsar. Bu yüzden $W^s(0)$, $x \le 0$ kapalı yarı düzlemidir. Bu kümede $0$'ın hiçbir komşuluğu açık bir aralığa ya da açık bir diske homeomorf değildir, bu yüzden $0$ yakınında manifold değildir. $0$ noktasındaki türevin özdeğerleri $0$ ve $-1$'dir. Bu yüzden denge noktası hiperbolik değildir, oysa @thm:stm-stable-manifold-flows bunu varsayar.
:::

::: solution exr:stm-pendulum-heteroclinic
1. $\frac{d}{dt} 4 \arctan e^t = \frac{4 e^t}{1 + e^{2t}} = 2 \operatorname{sech} t$ olur. $\theta / 2 = 2 \arctan e^t - \frac\pi2$ ile $\cos\frac\theta2 = \sin(2 \arctan e^t) = \frac{2 e^t}{1 + e^{2t}} = \operatorname{sech} t$ olur, yani $\theta' = 2 \cos\frac\theta2$. Türev alırsak $\theta'' = -\sin\frac\theta2 \, \theta' = -2 \sin\frac\theta2 \cos\frac\theta2 = -\sin\theta$ çıkar. $t \to -\infty$ iken $\arctan e^t \to 0$ ve $\theta \to -\pi$ olur. $t \to \infty$ iken $\arctan e^t \to \frac\pi2$ ve $\theta \to \pi$ olur.
2. $t = 0$ anında çözüm $(\theta, \theta') = (0, 2)$ noktasından geçer. Bu nokta $W^u((-\pi, 0)) \cap W^s((\pi, 0))$ kümesindedir ve bir heteroklinik noktadır. Silindir üzerinde $-\pi$ ve $\pi$ aynı noktadır ve $(0, 2)$ ona homoklinik olur.
:::

::: solution exr:stm-center-family
1. $h(x) = x^2 + c x^4 + \cdots$ ifadesini $h'(x) \big( a x^3 + x h(x) \big) = -h(x) + x^2$ denkleminde yerine koyun. Sol taraf $2(a + 1) x^4 + O(x^6)$, sağ taraf $-c x^4 + O(x^6)$ olur. Bu yüzden $c = -2(a + 1)$ bulunur. İndirgenmiş denklem $x' = a x^3 + x h(x) = (a + 1) x^3 - 2(a + 1) x^5 + O(x^7)$ olur.
2. @thm:stm-center-manifold gereğince orijin $a < -1$ için asimptotik kararlı, $a > -1$ için kararsızdır.
3. $a = -1$ ve $y = x^2$ için $x' = -x^3 + x^3 = 0$ ve $y' = -x^2 + x^2 = 0$ olur. Parabol bir denge noktaları eğrisidir ve bir merkez manifoldudur. İndirgenmiş denklem $x' = 0$ olur ve bunun için $0$ kararlıdır ama asimptotik kararlı değildir. @thm:stm-center-manifold gereğince orijin kararlıdır. $(x_0, x_0^2)$ denge noktaları ona istenildiği kadar yaklaştığından asimptotik kararlı değildir.
:::

::: solution exr:stm-pendulum-melnikov
1. Pertürbe edilmemiş alan $f = (y, -\sin\theta)$, pertürbasyon $g = (0, \gamma\cos t - \delta y)$ ve $f \wedge g = y \, (\gamma \cos t - \delta y)$ olur. Üst ayırıcı eğri $y = 2 \operatorname{sech} t$ boyunca şu elde edilir:
$$ M(t_0) = 2\gamma \int_{\mathbb{R}} \operatorname{sech} t \cos(t + t_0) \, dt - 4\delta \int_{\mathbb{R}} \operatorname{sech}^2 t \, dt = 2\pi\gamma \operatorname{sech}\tfrac\pi2 \cos t_0 - 8\delta , $$
çünkü $\sin t$ içeren kısım tek fonksiyondur ve $\int \operatorname{sech}^2 t \, dt = 2$ olur.
2. $\delta = 0$ için $M(t_0) = 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0 = 2.5041 \, \gamma \cos t_0$ ifadesinin her $\gamma > 0$ için $t_0 = \pm\frac\pi2$ basit sıfırları vardır. @thm:stm-melnikov gereğince küçük $\varepsilon > 0$ için manifoldlar transversal olarak kesişir. Alt ayırıcı eğri ters işaretle aynı sonucu verir.
3. $2\pi\gamma \operatorname{sech}\frac\pi2 > 8\delta$ iken, yani $\gamma / \delta > \frac{4 \cosh(\pi/2)}{\pi} = 3.1948$ iken $M$'nin basit sıfırları vardır.
:::

::: solution exr:stm-duffing-frequency
1. Eşiği $R(\omega) = \frac{4}{3\sqrt2\,\pi} \cdot \frac{\cosh(\pi\omega/2)}{\omega}$ olarak yazın. $\omega \to 0$ iken $1/\omega$ çarpanı sonsuza ıraksar, $\omega \to \infty$ iken $\cosh(\pi\omega/2)$ çarpanı üstel olarak büyür. $M$'nin zorlama terimi $\int y_0(t) \cos\omega(t + t_0) \, dt$ ifadesidir. Yavaş bir kuvvet, döngü boyunca geçiş sırasında hemen hemen sabittir. $y_0$ tek fonksiyon olduğundan sabit kısım net iş yapmaz: giderken kazanılan enerji dönerken geri verilir. Hızlı bir kuvvet geçiş sırasında defalarca salınır ve işi ortalamada yok olur. Analitik döngü için integral $\omega$ cinsinden üstel olarak küçüktür.
2. $x = \pi\omega/2$ ile $R$, bir sabit çarpı $\cosh x / x$ olur. Bunun türevi $(x \sinh x - \cosh x)/x^2$, $x \tanh x = 1$ iken sıfırlanır. İkiye bölme yöntemi $x = 1.1997$ verir. Böylece $\omega = 2x/\pi = 0.7637$ olur ve en küçük eşik $R = 0.7113$'tür. Bu, $\omega = 1$ için $0.7530$ olan değerin biraz altındadır.
:::

::: solution exr:stm-compute-henon
1. Bir dalda $11\,311$ nokta vardır ve uzunluğu $15.58$'dir; öbür dalda $12\,082$ nokta vardır ve uzunluğu $16.34$'tür. $4$, $6$ ve $8$ parçadan sonra bir dalın uzunlukları $0.0186$, $0.238$ ve $2.48$'dir. Yani uzunluk her parçada yaklaşık $3.5$ kat artar. Her parça, bir öncekinin $f \circ f$ altındaki görüntüsüdür ve bu dönüşüm eğriyi $p_+$ yakınında $\mu^2 = 3.70$ kat uzatır. $p_+$'dan uzakta uzama eğri boyunca değişir ve eğri katlanır.
2. $2000$ noktanın hepsi, eğrinin hesaplanan noktalarına $0.011$'den daha yakındır. Bunların $\%99.6$'sı $0.01$'den daha yakındır ve ortalama uzaklık $0.0005$'tir. Çekici, @fig:stm-opening içinde görüldüğü gibi kararsız manifold boyunca uzanır.
3. $\mu < 0$ olduğundan $f$ her dalı öbürüne götürür. $a$'dan $f(a)$'ya giden doğru parçası $p_+$'nın bir yanından öbür yanına geçer, görüntüleri bir eğri oluşturacak şekilde birleşmez ve parçalar iki dal arasında sıçrar.
:::

::: solution exr:stm-lean
Dönüşüm $(x, y)$ noktasını $(\frac x2, 2y - \frac74 x^2)$ noktasına gönderir. $w \circ f = 2y - \frac74 x^2 - \frac14 x^2 = 2w$ bir polinom özdeşliğidir ve `ring` bunu açtıktan sonra ispatlar. $w = 0$ ise $w \circ f = 0$ olur, bu da parabolün değişmezliğidir. Yinelemeler için `Function.iterate_succ_apply'`, $f^{[k+1]}(p)$ ifadesini $f(f^{[k]}(p))$ olarak yazar ve tümevarım hipotezi adımı tamamlar. Dosya Mathlib ile kontrol edildi.

```lean
import Mathlib

/-- The map f(x, y) = (x/2, 2y - 7x²/4) of the parabola example. -/
noncomputable def stmF (p : ℝ × ℝ) : ℝ × ℝ := (p.1 / 2, 2 * p.2 - 7 / 4 * p.1 ^ 2)

/-- The function w(x, y) = y - x² doubles along the map. -/
theorem stmF_doubles (p : ℝ × ℝ) :
    (stmF p).2 - (stmF p).1 ^ 2 = 2 * (p.2 - p.1 ^ 2) := by
  simp only [stmF]
  ring

/-- The parabola y = x² is invariant. -/
theorem stmF_parabola (p : ℝ × ℝ) (h : p.2 = p.1 ^ 2) :
    (stmF p).2 = (stmF p).1 ^ 2 := by
  have hw := stmF_doubles p
  rw [h, sub_self, mul_zero, sub_eq_zero] at hw
  exact hw

/-- Along an orbit, w(f^k(p)) = 2^k w(p). -/
theorem stmF_iterate (k : ℕ) (p : ℝ × ℝ) :
    (stmF^[k] p).2 - (stmF^[k] p).1 ^ 2 = 2 ^ k * (p.2 - p.1 ^ 2) := by
  induction k generalizing p with
  | zero => simp
  | succ k ih =>
    rw [Function.iterate_succ_apply', stmF_doubles, ih, pow_succ]
    ring
```
:::

::: solution exr:stm-hadamard
1. Hadamard, gerçek çarpanları olan, biri $1$'den büyük, öbürü modülce $1$'den küçük olan bir sabit nokta yakınında düzlemin bir nokta dönüşümünü ele alır. Bu, türevlenebilir bir dönüşümün bir eyeridir. @thm:stm-unstable-manifold ise her boyutta yalnızca bir $C^1$ difeomorfizma ve bir hiperbolik sabit nokta ister.
2. Sabit noktadan geçen, genişleyen yöne teğet bir eğri alır ve dönüşümü tekrar tekrar uygular. Ardışık görüntüler değişmez bir eğriye yakınsar. Bu, @prop:stm-global-graph içindeki $\sigma_{k+1} = \Gamma\sigma_k$ yinelemesidir. Bir grafiğin görüntüsü yeni bir grafik olarak okunur.
3. Not, aynı yöntemin daha yüksek boyutlarda değişmez yüzeyler verdiğini belirtir. @prop:stm-global-graph ve @thm:stm-unstable-manifold bunu, grafiklerin $E^u$'dan $E^s$'ye dönüşümler olduğu $\mathbb{R}^n$ içinde ispatlar. Kesin ifadeyi okuyucu not üzerinde kontrol etmelidir.
:::

::: solution exr:stm-perron-paper
1. Perron, $0$ yakınında $g(t, x)$ değeri $t$'ye göre düzgün olarak $\lVert x \rVert$'ye kıyasla küçük olan $x' = Bx + g(t, x)$ denklemini inceler. $B$'nin gerçek kısmı negatif olan $k$ özdeğeri varsa ve sanal eksen üzerinde özdeğeri yoksa, $0$'a yakınsayan çözümler $k$ parametreli bir aile oluşturur. Bu parametreler, başlangıçtaki kararlı kısımlardır.
2. Çözümleri, kararlı kısmı başlangıç anından ileriye, kararsız kısmı sonsuzdan geriye doğru integre eden bir integral denkleminin sabit noktaları olarak yazar. Bu, @eq:stm-perron-flow denklemidir ve onu ardışık yaklaşımla çözer.
3. @thm:stm-stable-manifold-flows içindeki büzülme adımı yalnızca $G$'nin $z$'ye göre Lipschitz sabiti üzerine bir sınır kullanır ve bu sınır $t$'ye göre düzgün olarak geçerliyse çalışır. Sonuç, başlangıç zamanına bağlı bir kararlı küme olur. Her $t_0$ için, $t_0$ anında başlayıp $0$'a yakınsayan çözümler, $E^s$'den $E^u$'ya giden bir $\psi_{t_0}$ dönüşümünün grafiği üzerinde başlar. Birim zaman dönüşümü yoluyla yapılan pürüzsüzlük adımı otonom bir sistem ister.
:::
