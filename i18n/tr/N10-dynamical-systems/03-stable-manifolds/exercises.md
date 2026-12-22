---
title: Alıştırmalar
source: content/N10-dynamical-systems/03-stable-manifolds/exercises.md
source_hash: "d0b0493e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:stm-linear-sets {level=1}
Düzlemin, matrisleri aşağıdakiler olan doğrusal dönüşümleri için $0$ sabit noktasının kararlı ve kararsız kümelerini bulun:
$$ \begin{pmatrix} 3 & 0 \\ 0 & \frac13 \end{pmatrix}, \qquad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} \frac12 & 0 \\ 0 & \frac13 \end{pmatrix} . $$
:::

::: exercise exr:stm-conjugate-sets {level=1}
1. $h$, $h \circ f = g \circ h$ ve $f(p) = p$ koşullarını sağlayan bir homeomorfizma olsun. $h$'nin, $f$ için $W^s(p)$'yi $g$ için $W^s(h(p))$ üzerine, $W^u(p)$'yi de $W^u(h(p))$ üzerine gönderdiğini gösterin.
2. $f(x, y) = (2x, \, \frac12 y + x^2)$ olsun. $h(x, y) = (x, \, y - c x^2)$ dönüşümünün $A = \operatorname{diag}(2, \frac12)$ için $h \circ f = A \circ h$ eşitliğini sağlaması için bir $c$ sayısı bulun.
3. Buradan $f$ için $0$'ın kararlı ve kararsız kümelerini çıkarın.
:::

::: exercise exr:stm-henon-tangents {level=1}
$H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ Hénon dönüşümü ve $p_+$ sabit noktası için $DH(p_+)$'nın özvektörlerini bulun. $W^s(p_+)$ ve $W^u(p_+)$'nın $p_+$ noktasındaki teğet doğrularının denklemlerini yazın. İki doğrudan hangisi daha diktir?
:::

::: exercise exr:stm-flow-sets {level=1}
$x' = -x$, $y' = y + x^2$ sistemi için $y = c x^2$ eğrisinin değişmez olduğu bir $c$ sayısı bulun. Bu eğrinin $0$'ın kararlı manifoldu olduğunu ve kararsız manifoldun $y$ ekseni olduğunu gösterin.
:::

::: exercise exr:stm-cone-check {level=1}
$\gamma > 0$ için $C^u_\gamma = \{ (v_u, v_s) : |v_s| \le \gamma |v_u| \}$ olsun.

1. $A = \operatorname{diag}(3, \frac12)$ dönüşümünün $C^u_1$'i $C^u_{1/6}$ içine gönderdiğini ve $C^u_1$'deki her vektörü Öklid normunda en az $\frac{3}{\sqrt2}$ kat uzattığını gösterin.
2. Satırları $(3, 0.1)$ ve $(0.1, \frac12)$ olan matrisin, $\max(|v_u|, |v_s|)$ normu için $C^u_1$'i $C^u_{\gamma'}$ içine göndermesini sağlayan en küçük $\gamma'$ değerini bulun.
:::

::: exercise exr:stm-invariance-maps {level=2}
1. $f(x, y) = (2x, \, \frac12 y + x^3)$ için $y = \sigma(x)$ biçimindeki bir kararsız manifold için değişmezlik denklemini yazın, $\sigma(x) = c x^3$ biçiminde bir çözüm bulun ve bunun kararsız kümenin tamamı olduğunu kontrol edin.
2. $f(x, y) = (2x + y^2, \, \frac12 y)$ için $x$ ekseninin değişmez olduğunu gösterin ve kararlı manifoldu $x = \tau(y)$ biçiminde bulun.
:::

::: exercise exr:stm-linear-graph-transform {level=2}
$A$, satırları $(2, 0)$ ve $(1, \frac12)$ olan matris olsun.

1. $A$'nın $y = s x$ doğrusunu $s' = \frac12 + \frac14 s$ için $y = s' x$ doğrusu üzerine gönderdiğini gösterin.
2. $A^k$'nin $x$ eksenine uygulanmasıyla elde edilen doğruların $s_k$ eğimlerinin limitini ve yakınsama hızını bulun. $A$'nın hangi özvektörünü buldunuz ve hız özdeğerlerle nasıl ilişkilidir?
:::

::: exercise exr:stm-perron-flow {level=2}
@exr:stm-flow-sets ile verilen sistem için, $(\xi, y_0)$ noktasından başlayan ve $t \ge 0$ için sınırlı kalan bir $(x(t), y(t))$ çözümü için @eq:stm-perron-flow denklemini yazın. Denklemi çözün ve kararlı manifoldu yeniden bulun.
:::

::: exercise exr:stm-twisted {level=2}
$J$, $\frac\pi2$ kadar dönme; $R(\phi)$, $\phi$ kadar dönme; $S(\theta)$ de satırları $(\cos\theta, \sin\theta)$ ve $(\sin\theta, -\cos\theta)$ olan yansıma olsun.

1. $R(-\phi) \, S(\theta) \, R(\phi) = S(\theta - 2\phi)$ olduğunu ve $R(\phi)$'nin $J$ ile değişmeli olduğunu gösterin.
2. $(\tilde u, \tilde z) = R(-\theta/2)(u, z)$ koordinatlarının @eq:stm-twisted denklemini $\tilde u' = -0.2 \tilde u$, $\tilde z' = 0.1 \tilde z$ denklemlerine dönüştürdüğünü gösterin.
3. @eq:stm-twisted denkleminde $\frac12 J$ yerine $J$, $S(\theta)$ yerine $S(2\theta)$ yazın. Bu durumda çevrimin çarpanlarının pozitif olduğunu ve manifoldlarının dairesel halkalar olduğunu gösterin.
:::

::: exercise exr:stm-nonhyperbolic {level=2}
$x' = x^2$, $y' = -y$ sistemi için $0$ denge noktasının kararlı kümesini bulun ve bunun bir manifold olmadığını gösterin. @thm:stm-stable-manifold-flows teoreminin hangi varsayımı bozulur?
:::

::: exercise exr:stm-pendulum-heteroclinic {level=2}
$\theta'' + \sin\theta = 0$ sarkacının $(\theta, \theta')$ düzleminde $(\pm\pi, 0)$ noktalarında eyerleri vardır.

1. $\theta(t) = 4 \arctan e^t - \pi$ fonksiyonunun bir çözüm olduğunu, $\theta'(t) = 2 \operatorname{sech} t$ olduğunu ve çözümün $t \to -\infty$ iken $-\pi$'ye, $t \to \infty$ iken $\pi$'ye yakınsadığını gösterin.
2. Buradan $(0, 2)$ noktasının sarkacın düzlemde bir heteroklinik noktası olduğunu ve $\theta$'nın $2\pi$ modülünde alındığı silindirde bir homoklinik nokta olduğunu çıkarın.
:::

::: exercise exr:stm-center-family {level=2}
$a$ gerçek bir parametre olmak üzere $x' = a x^3 + x y$, $y' = -y + x^2$ sistemini ele alın.

1. $y = h(x)$ merkez manifoldunu derecesi $4$'e kadar olan terimlerle, indirgenmiş denklemi de derecesi $5$'e kadar olan terimlerle bulun.
2. Hangi $a$ değerleri için orijin asimptotik kararlıdır, hangileri için kararsızdır?
3. $a = -1$ için $y = x^2$ parabolünün denge noktalarından oluştuğunu gösterin. Orijin kararlı mıdır?
:::

::: exercise exr:stm-pendulum-melnikov {level=3}
$\gamma, \delta \ge 0$ olmak üzere, $H(\theta, y) = \frac12 y^2 - \cos\theta$ ile verilen Hamilton sisteminin bir pertürbasyonu olan zorlanmış sarkacı, $\theta'' + \sin\theta = \varepsilon (\gamma \cos t - \delta \theta')$, ele alın.

1. @exr:stm-pendulum-heteroclinic çözümünü ve @thm:stm-melnikov teoremini kullanarak $M(t_0) = -8\delta + 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0$ olduğunu gösterin. $\int_{\mathbb{R}} \operatorname{sech} t \cos t \, dt = \pi \operatorname{sech}\frac\pi2$ eşitliğini kullanabilirsiniz.
2. Buradan $\delta = 0$ ve her $\gamma > 0$ için, küçük $\varepsilon > 0$ değerlerinde manifoldların transversal olarak kesiştiğini çıkarın.
3. $\gamma/\delta$ için, üstünde $M$'nin basit sıfırlarının olduğu eşiği bulun.
:::

::: exercise exr:stm-duffing-frequency {level=3}
@ex:stm-duffing örneğinde @eq:stm-duffing-threshold eşiği, kuvvetin $\omega$ frekansına bağlıdır.

1. Eşiğin $\omega \to 0$ iken ve $\omega \to \infty$ iken sonsuza ıraksadığını gösterin ve yavaş bir kuvvetin de hızlı bir kuvvetin de neden az etki ettiğini açıklayın.
2. Eşiğin, $x = \pi\omega/2$ için $x \tanh x = 1$ olduğu yerde en küçük olduğunu gösterin ve bu $\omega$ değerini ve en küçük eşiği hesaplayın.
:::

::: exercise exr:stm-compute-henon {level=2 compute=true}
$a = 1.4$ ve $b = 0.3$ olan Hénon dönüşümü için, `manifold` paketiyle ya da kendi programınızla @alg:stm-unstable algoritmasını kullanarak $s_0 = \pm 10^{-4}$, $h = 0.002$ ve $10$ parça ile $W^u(p_+)$'nın iki dalını da hesaplayın.

1. Nokta sayısını ve her dalın uzunluğunu bildirin. Uzunluk bir parçadan sonrakine hangi çarpanla büyür ve neden?
2. $(0, 0)$ noktasını $1000$ kez yineleyin, sonra sonraki $2000$ noktayı alın. Bunların her biri hesaplanan eğriden ne kadar uzaktır?
3. Algoritmayı $f \circ f$ yerine $f$ ile çalıştırırsanız ne ters gider?
:::

::: exercise exr:stm-lean {level=2 lean=true}
@eq:stm-parabola-map dönüşümünü Lean'de `ℝ × ℝ` üzerinde tanımlayın. $w(x, y) = y - x^2$ için $w \circ f = 2w$ olduğunu `ring` ile ispatlayın, buradan $y = x^2$ parabolünün değişmez olduğunu çıkarın ve `f^[k]` yinelemeleri için $w(f^k(p)) = 2^k w(p)$ eşitliğini $k$ üzerinde tümevarımla ispatlayın.
:::

::: exercise exr:stm-hadamard {level=4 source=hadamard1901}
Hadamard'ın notu [@hadamard1901], düzlemin bir dönüşümünün eyerinin değişmez eğrilerini kurar.

1. Hadamard'ın dönüşüme koyduğu varsayımları yazın ve bunları @thm:stm-unstable-manifold teoreminin varsayımlarıyla karşılaştırın.
2. Bir eğriyi yinelediği adımı bulun ve bunun nasıl @def:stm-graph-transform tanımındaki grafik dönüşümü olduğunu açıklayın.
3. Hadamard daha yüksek boyutlardaki yüzeyleri de ele alır. Onlar hakkında ne söyler ve bu bölümün hangi kısmı bunu ispatlar?
:::

::: exercise exr:stm-perron-paper {level=4 source=perron1929}
Perron'un makalesi [@perron1929], $x' = Bx + g(t, x)$ denkleminin $0$'a yakınsayan çözümlerini inceler.

1. Bu çözümler hakkındaki ana teoremini yazın: $B$ ve $g$ üzerindeki varsayımları ve $0$'a yakınsayan çözümler ailesinin boyutunu belirtin.
2. Çözdüğü integral denklemini bulun ve bunu @eq:stm-perron-flow ile karşılaştırın.
3. Perron, $g$'nin $t$'ye bağlı olmasına izin verir. @thm:stm-stable-manifold-flows teoreminin ispatının hangi adımı $g$, $t$'ye bağlı olduğunda da işler ve sonuç nasıl değişir?
:::
