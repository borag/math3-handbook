---
title: Çözümler
source: content/N2-multivariable-calculus/14-surfaces/solutions.md
source_hash: "3a52acd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:surf-parametrized
1. $x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeni üzerinde $\mathbf{r}(x, y) = (x, \ y, \ 1 - x - y)$.
2. Profil, $0 \le t \le 2$ için $g(t) = t$ ve $h(t) = t^2$'dir. Bu yüzden $[0, 2] \times [0, 2\pi]$ üzerinde $\mathbf{r}(t, \theta) = (t \cos\theta, \ t \sin\theta, \ t^2)$ bulunur.
:::

::: answer chk:surf-normal
1. $\mathbf{r}_u = (1, 0, 2u)$ ve $\mathbf{r}_v = (0, 1, -2v)$ olduğundan $\mathbf{N} = (-2u, 2v, 1)$ bulunur. Bu vektör $(1, 1)$ noktasında $(-2, 2, 1)$ olur. Nokta $(1, 1, 0)$'dır ve teğet düzlem $-2(x - 1) + 2(y - 1) + z = 0$, yani $z = 2x - 2y$ denklemiyle verilir.
2. $\mathbf{r}_\theta = (-a \sin\theta, a \cos\theta, 0)$ ve $\mathbf{r}_z = (0, 0, 1)$ vektörleri $\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$ verir. Bu, noktanın $z$-koordinatı atılmış yer vektörüdür, bu yüzden silindirin dışına doğru bakar.
:::

::: answer chk:surf-area
1. Düzlem, $1 - x - y$ fonksiyonunun grafiğidir ve $\sqrt{1 + 1 + 1} = \sqrt{3}$ çarpanı gelir. Altındaki üçgenin alanı $1/2$'dir, bu yüzden yüzey alanı $\sqrt{3}/2$ olur.
2. $A(4, 1) = 8 \sin(\pi/4) \sqrt{1 + (1 - \cos(\pi/4))^2} \approx 5.6569 \cdot 1.0420 \approx 5.8945$. Bu değer $2\pi \approx 6.2832$'den küçüktür. İçine çizilmiş bir çokgenin çemberden kısa olması gibi, kaba bir fener de silindirden küçüktür.
:::

::: answer chk:surf-integral
1. Simetriden $\iint_S x^2 \, dS = \iint_S y^2 \, dS = 4\pi a^4/3$ olur, bu yüzden integral $8\pi a^4/3$'tür.
2. Yan yüzde $dS = d\theta \, dz$ ve $\int_0^{2\pi} \int_0^2 z \, dz \, d\theta = 4\pi$. Üst diskte $z = 2$ ve alan $\pi$'dir, bu yüzden $2\pi$ verir. Alt diskte $z = 0$'dır. Toplam $6\pi$'dir.
:::

::: answer chk:surf-flux
1. Küre üzerinde $\mathbf{F} \cdot \mathbf{n} = z \cdot z/a$ olur, bu yüzden akı $\frac{1}{a} \iint_S z^2 \, dS = \frac{1}{a} \cdot \frac{4\pi a^4}{3} = \frac{4\pi a^3}{3}$ bulunur.
2. $\mathbf{F} \cdot \mathbf{x} = yx - xy = 0$ olduğundan $\mathbf{F}$ her noktada küreye teğettir ve akı 0'dır. Alan $z$ ekseni etrafında döner ve hiçbir akışkan küreyi geçmez.
:::

::: answer chk:surf-reparametrization
1. $\tilde{\mathbf{r}}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ r^2)$ olduğundan $\tilde{\mathbf{r}}_r = (\cos\theta, \sin\theta, 2r)$ ve $\tilde{\mathbf{r}}_\theta = (-r\sin\theta, r\cos\theta, 0)$ bulunur. Bunların vektörel çarpımı $(-2r^2 \cos\theta, \ -2r^2 \sin\theta, \ r)$'dir. Grafik yamasında $\mathbf{N} = (-2x, -2y, 1)$ olur ve bu vektör $(r\cos\theta, r\sin\theta)$ noktasında $(-2r\cos\theta, -2r\sin\theta, 1)$'dir. Bunun $\det D\boldsymbol{\phi} = r$ ile çarpımı aynı vektörü verir.
2. $r > 0$ için üçüncü koordinat $r$ pozitiftir, bu yüzden $\tilde{\mathbf{r}}$ yukarı doğru yönlendirmeyi indükler.
:::

## Alıştırmalar

::: solution exr:surf-normal-compute
1. $\mathbf{r}_u = (1, 0, 2)$ ve $\mathbf{r}_v = (0, 1, 3)$ olduğundan $\mathbf{N} = (-2, -3, 1)$ ve $\lVert \mathbf{N} \rVert = \sqrt{14}$ bulunur. Düzlem, $2x + 3y$ fonksiyonunun grafiğidir ve sonuç @eq:surf-graph-normal ile uyumludur.
2. $\mathbf{r}_u = (\cos v, \sin v, 2u)$ ve $\mathbf{r}_v = (-u \sin v, u \cos v, 0)$ olduğundan $\mathbf{N} = (-2u^2 \cos v, \ -2u^2 \sin v, \ u)$ ve $\lVert \mathbf{N} \rVert = |u| \sqrt{1 + 4u^2}$ bulunur.
3. $\mathbf{r}_u = (\cos v, \sin v, 0)$ ve $\mathbf{r}_v = (-u \sin v, u \cos v, 1)$ olduğundan $\mathbf{N} = (\sin v, \ -\cos v, \ u)$ ve $\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$ bulunur.
:::

::: solution exr:surf-cone-area
1. @ex:surf-revolution-normal örneği gereğince $\lVert \mathbf{N} \rVert = \sqrt{2} \, s$ olur, bu yüzden alan $\int_0^{2\pi} \int_0^h \sqrt{2} \, s \, ds \, d\theta = \sqrt{2} \pi h^2$'dir.
2. Daire diliminin yarıçapı $\ell$, yay uzunluğu ise taban çemberinin uzunluğu olan $2\pi\rho$'dur. Bir daire diliminin alanı, yarıçapı ile yay uzunluğunun çarpımının $\tfrac{1}{2}$ katıdır, bu yüzden alan $\pi\rho\ell$ olur. Madde 1'deki koni için $\rho = h$ ve $\ell = \sqrt{2} h$ olur ve yine $\sqrt{2}\pi h^2$ bulunur.
3. $g(t) = a \sin t$, $h(t) = a \cos t$ profilinde $\sqrt{g'^2 + h'^2} = a$ olur, bu yüzden alan $2\pi \int_0^\pi a \sin t \cdot a \, dt = 4\pi a^2$'dir.
:::

::: solution exr:surf-graph-area
1. $\sqrt{1 + 4 + 4} = 3$ ve karenin alanı 1 olduğundan yüzey alanı 3'tür.
2. İfade $\sqrt{1 + y^2 + x^2}$ olur ve kutupsal koordinatlarda $\int_0^{2\pi} \int_0^1 \sqrt{1 + r^2} \, r \, dr \, d\theta = 2\pi \cdot \tfrac{1}{3} \big( 2^{3/2} - 1 \big) = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big) \approx 3.829$ bulunur.
3. $f_x = \sqrt{x}$ ve $f_y = \sqrt{y}$ olduğundan alan $\int_0^1 \int_0^1 \sqrt{1 + x + y} \, dx \, dy$ olur. İç integral $\tfrac{2}{3} \big( (2 + y)^{3/2} - (1 + y)^{3/2} \big)$'dir ve dış integral şunu verir:
$$ \tfrac{2}{3} \cdot \tfrac{2}{5} \Big( \big( 3^{5/2} - 2^{5/2} \big) - \big( 2^{5/2} - 1 \big) \Big) = \tfrac{4}{15} \big( 9\sqrt{3} - 8\sqrt{2} + 1 \big) \approx 1.4066 . $$
:::

::: solution exr:surf-regular
1. $\mathbf{r}_u = (1, 1, v)$ ve $\mathbf{r}_v = (1, -1, u)$ vektörleri $\mathbf{N} = (u + v, \ v - u, \ -2)$ verir ve bu vektör hiçbir zaman $\mathbf{0}$ olmaz. İlk iki koordinat $u + v$ ve $u - v$, $u$ ile $v$'yi belirler, bu yüzden dönüşüm birebirdir. Bu bir regüler yüzey yamasıdır.
2. $\mathbf{N} = (\cos u, \sin u, 0) \ne \mathbf{0}$ olur ama dönüşüm tanım kümesinin içinde birebir değildir: $\mathbf{r}(\pi/2, 1/2) = \mathbf{r}(5\pi/2, 1/2)$. Silindiri iki kez örter.
3. $\mathbf{r}_u = (2u, 0, 0)$ ve $\mathbf{r}_v = (0, 1, 0)$ vektörleri $\mathbf{N} = (0, 0, 2u)$ verir ve bu vektör tanım kümesinin içindeki $u = 0$ doğru parçası üzerinde $\mathbf{0}$ olur. $\mathbf{r}(u, v) = \mathbf{r}(-u, v)$ olduğundan dönüşüm birebir de değildir.
:::

::: solution exr:surf-torus-area
@ex:surf-torus-normal örneği gereğince dış yarının alanı şudur:
$$ \int_0^{2\pi} \int_{-\pi/2}^{\pi/2} a (R + a \cos v) \, dv \, du = 2\pi a (\pi R + 2a) , $$
iç yarının alanı ise $2\pi a (\pi R - 2a)$'dır, çünkü $\int_{\pi/2}^{3\pi/2} \cos v \, dv = -2$. Dış yarı $8\pi a^2$ kadar daha büyüktür. Noktaları eksenden daha uzaktır, bu yüzden bu noktalardan geçen ve eksen etrafında dönen çemberler daha uzundur. Toplam $4\pi^2 a R$'dir.
:::

::: solution exr:surf-radial-flux
1. Küre üzerinde $\mathbf{F} \cdot \mathbf{n} = (\mathbf{x}/a^p) \cdot (\mathbf{x}/a) = a^{1 - p}$ olur, bu yüzden akı $a^{1 - p} \cdot 4\pi a^2 = 4\pi a^{3 - p}$'dir. Akı ancak ve ancak $p = 3$ ise $a$'ya bağlı değildir; bu, @ex:surf-inverse-square örneğindeki, uzaklığın karesiyle ters orantılı alandır.
2. Yan yüzde $\mathbf{n} = (x, y, 0)/a$ ve $\mathbf{F} \cdot \mathbf{n} = a$ olur, bu yüzden yan yüz $a \cdot 2\pi a h = 2\pi a^2 h$ verir. Üst yüzde $\mathbf{n} = \mathbf{e}_3$ ve $\mathbf{F} \cdot \mathbf{n} = h$ olur ve $\pi a^2 h$ bulunur. Alt yüzde $\mathbf{n} = -\mathbf{e}_3$ ve $\mathbf{F} \cdot \mathbf{n} = -z = 0$ olur. Toplam $3\pi a^2 h$'dir, yani hacmin üç katıdır. @ex:surf-cube-flux örneğindeki küpte de böyleydi.
:::

::: solution exr:surf-integral-practice
1. $x^2 + y^2 = a^2 \sin^2\varphi$ olur, bu yüzden integral $\int_0^{2\pi} \int_0^\pi a^2 \sin^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \cdot \tfrac{4}{3} = \tfrac{8\pi a^4}{3}$'tür. Bu, @chk:surf-integral ile aynıdır.
2. @ex:surf-cylinder-cone örneğindeki yama ile $z = s$ ve $dS = \sqrt{2} \, s \, ds \, d\theta$ olur, bu yüzden integral $2\pi \sqrt{2} \int_0^1 s^2 \, ds = \tfrac{2\sqrt{2}\pi}{3}$'tür.
3. $\sqrt{x^2 + y^2} = u$ ve $dS = \sqrt{1 + u^2} \, du \, dv$ olur, bu yüzden integral $2\pi \int_0^1 u \sqrt{1 + u^2} \, du = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big)$'dir.
:::

::: solution exr:surf-flux-graph
1. Burada $f_x = -2x$ ve $f_y = -2y$ olur, bu yüzden $-P f_x - Q f_y + R = 2x^2 + 2y^2 + (1 - x^2 - y^2) = 1 + x^2 + y^2$ bulunur. Birim disk üzerinde $\int_0^{2\pi} \int_0^1 (1 + r^2) \, r \, dr \, d\theta = 2\pi \big( \tfrac{1}{2} + \tfrac{1}{4} \big) = \tfrac{3\pi}{2}$ olur.
2. Disk üzerinde $\mathbf{n} = -\mathbf{e}_3$ ve $\mathbf{F} \cdot \mathbf{n} = -z = 0$ olur, bu yüzden akı 0'dır.
3. Dışa doğru toplam akı $3\pi/2$'dir. Bu, cismin hacmi olan $\pi/2$'nin üç katıdır.
:::

::: solution exr:surf-helicoid-area
@exr:surf-normal-compute alıştırması gereğince $\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$ olur, bu yüzden alan şudur:
$$ 2\pi \int_0^1 \sqrt{1 + u^2} \, du = \pi \big( \sqrt{2} + \ln(1 + \sqrt{2}) \big) \approx 7.2118 . $$
:::

::: solution exr:surf-area-compute
1. `Area` testi, $m = 10, 20, 40, 80$ için $2.09 \cdot 10^{-1}$, $5.18 \cdot 10^{-2}$, $1.29 \cdot 10^{-2}$ ve $3.23 \cdot 10^{-3}$ hatalarını yazdırır. $m$ her iki katına çıktığında hata yaklaşık 4'e bölünür, bu yüzden hata $21/m^2$'ye yakındır.
2. $[0, \pi]^2$ üzerinde $\sqrt{1 + \cos^2 x \sin^2 y + \sin^2 x \cos^2 y}$ fonksiyonu, her kenarda birkaç yüz hücreyle, üç ondalık basamağa kadar $12.045$ alanını verir. Karenin alanı $\pi^2 \approx 9.870$'tir.
:::

::: hint exr:surf-schwarz-lantern
1. $\sqrt{1 + k^2} \ge k$ eşitsizliğini kullanın. $n = m^3$ için $1 - \cos(\pi/m) = 2 \sin^2(\pi/(2m))$ yazın. O zaman $m^2 (1 - \cos(\pi/m)) \to \pi^2/2$ olur, bu yüzden $n (1 - \cos(\pi/m))$ değeri $\pi^2 m/2$'ye yakındır ve bu sonsuza ıraksar, oysa $2m \sin(\pi/m) \to 2\pi$.
2. $n_m / m^2 \to c$ olduğundan $n_m (1 - \cos(\pi/m)) \to c \pi^2/2$ olur. $c \mapsto 2\pi\sqrt{1 + c^2\pi^4/4}$ fonksiyonu $[0, \infty)$ üzerinde sürekli ve artandır, $c = 0$ için $2\pi$ değerini alır ve sonsuza ıraksar. $2\pi$ değerinin kendisi için $n = m$ alın.
3. @prop:schwarz-lantern önermesinin ispatında tabanın yatay yönü $\mathbf{t}$'dir ve yükseklik vektörü $(1 - \cos(\pi/m)) \mathbf{e} + \tfrac{1}{n} \mathbf{e}_3$'tür. Burada $\mathbf{e}$, eksenden tabanın orta noktasına giden yatay birim vektördür. Yüzün normali $\tfrac{1}{n} \mathbf{e} - (1 - \cos(\pi/m)) \mathbf{e}_3$ vektörünün bir katıdır ve silindirin orada normali $\mathbf{e}$'dir. Bu yüzden $\cos\alpha_m = 1 / \sqrt{1 + n^2 (1 - \cos(\pi/m))^2}$ olur ve $n = m^3$ için bu değer 0'a yakınsar.
:::

::: hint exr:surf-pappus
1. @eq:surf-revolution-area gereğince alan $2\pi \int_c^d g \sqrt{g'^2 + h'^2} \, dt = 2\pi \ell \bar{g}$ olur.
2. $(R, 0)$ etrafındaki $a$ yarıçaplı çemberin uzunluğu $2\pi a$'dır ve simetriden merkezi eksene $\bar{g} = R$ uzaklıktadır. Alan $2\pi R \cdot 2\pi a$'dır.
3. Profil, uzunluğu $\ell$ olan bir doğru parçasıdır ve orta noktasının eksene uzaklığı $(\rho_1 + \rho_2)/2$'dir. Alan $\pi (\rho_1 + \rho_2) \ell$'dir.
:::

::: hint exr:surf-level-set-normal
1. Zincir kuralıyla $G(x, y, f(x, y))$ ifadesinin $x$'e göre türevi $G_x + G_z f_x = 0$ olur.
2. Madde 1'den $(-f_x, -f_y, 1) = (G_x, G_y, G_z)/G_z$ bulunur. Uzunluğu $\lVert \nabla G \rVert / |G_z|$'dir ve alan elemanını @prop:graph-surface-area verir.
3. $\nabla G = 2(x, y, z)$ vektörünün uzunluğu $2a$'dır ve $G_z = 2z$'dir. Bu yüzden üst yarıda $dS = (a/z) \, dx \, dy = a / \sqrt{a^2 - x^2 - y^2} \, dx \, dy$ olur. Bu, @ex:surf-hemisphere-graph örneğindekiyle aynıdır.
:::

::: hint exr:surf-full-twist
1. $\cos 2\pi = 1$ ve $\sin 2\pi = 0$.
2. $v = 0$ için $\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$ ve $\mathbf{r}_v = (\cos^2 u, \ \cos u \sin u, \ \sin u)$ olur. O zaman $\mathbf{N}(u, 0) = 2 \big( \sin u \cos u, \ \sin^2 u, \ -\cos u \big)$ bulunur ve bu vektör $u = 0$ ile $u = 2\pi$ için $(0, 0, -2)$'dir.
3. $\mathbf{r}$ formülünün $u$'ya göre periyodu $2\pi$'dir ve kısmi türevlerinin de öyledir. Bu yüzden $\mathbf{N}(2\pi, v) = \mathbf{N}(0, v)$ olur ve dikişin iki parametre noktası aynı birim normali verir. @prop:mobius-not-orientable önermesinin ispatında $\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$ adımı bozulur.
:::

::: hint exr:surf-cross-lean
Madde 1 için `cross_anticomm u v` ifadesi `-(u ⨯₃ v) = v ⨯₃ u` der; bunun simetrik biçimini kullanın. `dot_self_cross`, ikinci ifadeyi olduğu gibi verir. Madde 2 için `cross_dot_cross u v u v` ifadesi $(\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{u})$ verir; $\mathbf{v} \cdot \mathbf{u}$ ifadesini `dotProduct_comm` ile yeniden yazın ve `ring` ile bitirin. Madde 3, `ℝ` cismi üzerinde `crossProduct_ne_zero_iff_linearIndependent` ifadesidir ve iki vektör `![u, v]` ailesini oluşturur.
:::

::: hint exr:surf-hat-box
Küreyi kutupları olmadan, $\theta$ açısı ve $z$ yüksekliğiyle parametrize edin: $-a < z < a$ için $\mathbf{r}(\theta, z) = \big( \sqrt{a^2 - z^2} \cos\theta, \ \sqrt{a^2 - z^2} \sin\theta, \ z \big)$. Bu, $g(z) = \sqrt{a^2 - z^2}$ ve $h(z) = z$ olan bir dönel yüzeydir. @eq:surf-revolution-normal gereğince $\lVert \mathbf{N} \rVert = g \sqrt{g'^2 + 1} = a$ olur. Silindirin yaması $(a\cos\theta, a\sin\theta, z)$'dir ve onun için de $\lVert \mathbf{N} \rVert = a$ olur. $T$, küre üzerinde $(\theta, z)$ parametrelerine sahip noktayı $Z$ üzerinde aynı parametrelere sahip noktaya götürür. Bu yüzden kürenin $E$ parametre kümesine sahip bir bölgesinin ve görüntüsünün alanlarının ikisi de $\iint_E a \, dA$'dır. Kuşak için $E = [0, 2\pi] \times [c, d]$ olur. $c = -a$ ya da $d = a$ olduğunda yama kutuplarda $C^1$ sınıfından değildir ve @ex:surf-hemisphere-graph örneğindeki gibi bir limit alırsınız.
:::
