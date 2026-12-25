---
title: "Faz uzayında örnekler"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/07-hmec-examples.md
source_hash: "cc8c9aa9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi önceki bölümlerin sistemlerini $(q, p)$ değişkenlerinde okuyoruz. Her örnek aynı adımları kullanır: $p$'yi bulun, hızları çözün, $H$'yi yazın ve $H$'nin içermediği koordinatları arayın.

## Sarkaç

@ex:hmec-pendulum gereğince, $T^*S^1$ silindiri üzerinde $H$'nin düzeyleri yörüngelerdir, çünkü düzeylerin boyutu $1$'dir. Yalnızca eyeri içeren düzeyin bir parçasında birden çok yörünge vardır. Örneğin birimleriyle $q = \pi$, $p = 0$ eyerinde $H = 1$'dir. Ayırıcı eğri $\frac12p^2 = 1 + \cos q = 2\cos^2(q/2)$, yani $p = \pm2\cos(q/2)$'dir. İçindeki alan şudur:
$$ \int_{-\pi}^{\pi}4\cos\frac q2\,dq = 8\Bigl[ \sin\frac q2 \Bigr]_{-\pi}^{\pi} = 16 , $$ {#eq:hmec-sixteen}
birimi $m\ell^2\nu$'dür. Demek ki kütlesi $m$, uzunluğu $\ell$ olan bir sarkacın ayırıcı eğrisinin alanı $16m\ell^2\nu$'dür; bu bir etkidir. İçindeki, durumlardan oluşan bir bölge, biçimi ne olursa olsun, onun hiçbir zaman daha büyük bir bölümünü dolduramaz.

## Merkezî bir alan ve Kepler problemi

Düzlemde, potansiyel enerjisi $U(r)$, kütlesi $m$ olan bir nokta için @ex:hmec-polar-momentum ve @eq:hmec-natural şunu verir:
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$ {#eq:hmec-central}
$\theta$ açısı geçmez, dolayısıyla $p_\theta$ sabittir. $p_\theta$'nın her $M$ değeri için $(r, p_r)$ çifti, bir serbestlik dereceli ve Hamilton fonksiyonu $p_r^2/(2m) + U_M(r)$ olan bir sistemdir; burada
$$ U_M(r) = \frac{M^2}{2mr^2} + U(r) $$
@prop:nwtn-effective-potential önermesindeki etkin potansiyel enerjidir. $H$'de $p_\theta$ yerine $M$ sabitini koyabiliriz. $L$'de $\theta' = M/(mr^2)$ koyarsak terim, @pit:hmec-express içinde açıklandığı gibi, yanlış işareti alır.

::: example ex:hmec-kepler (Kepler problemi)
Uzayda, $0$ çıkarılmış $Q = \mathbb{R}^3$ ile ve bir $k > 0$ sabitiyle
$$ H(x, p) = \frac{\lvert p\rvert^2}{2m} - \frac{k}{\lvert x\rvert} . $$ {#eq:hmec-kepler}
Hamilton denklemleri $x' = p/m$ ve $p' = -kx/\lvert x\rvert^3$'tür. Hareketin düzleminde kutupsal biçim şudur:
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} - \frac kr , \qquad r' = \frac{p_r}{m} , \quad \theta' = \frac{p_\theta}{mr^2} , \quad p_r' = \frac{p_\theta^2}{mr^3} - \frac{k}{r^2} , \quad p_\theta' = 0 . $$
Bölüm 1'in örnek yörüngesinde $m = k = 1$'dir. Yörünge $1$ uzaklığında, dik açıyla, $1.2$ hızıyla başlar. Demek ki $p_r = 0$ ve $p_\theta = 1.2$'dir ve
$$ H = \frac{1.44}{2} - 1 = -0.28 . $$
En büyük uzaklıkta yine $p_r = 0$'dır, dolayısıyla $0.72/r^2 - 1/r = -0.28$'dir. Çözümler, Bölüm 1'deki gibi, $r = 1$ ve $r = 18/7 = 2.571429$'dur.

$\{H < E\}$ kümesi $E < 0$ için bile sınırlı değildir: $x = 0$'ın yakınında istenildiği kadar büyük momentumlar içerir. Demek ki @cor:hmec-recurrence-energy burada hiçbir şey söylemez. $E < 0$ ve $p_\theta \ne 0$ olan hareketler yine de geri gelir, çünkü her biri periyodiktir.
:::

## Manyetik alanda bir yük

::: proposition prop:hmec-magnetic (Bir yükün Hamilton fonksiyonu)
Kütlesi $m$, yükü $e$ olan bir nokta, @eq:lagm-potentials içindeki, $t$'ye bağlı olabilen $\phi$ ve $\mathbf{A}$ potansiyellerinin verdiği alanlarda hareket etsin.

1. @prop:lagm-lorentz önermesinin Lagranjiyeni, $p = m\mathbf{v} + e\mathbf{A}$ ile, hiperdüzenlidir ve
    $$ H(t, x, p) = \frac{\lvert p - e\mathbf{A}(t, x)\rvert^2}{2m} + e\phi(t, x) . $$ {#eq:hmec-magnetic}
2. $\chi(t, x)$ pürüzsüz olsun. $\mathbf{A} + \nabla\chi$ ve $\phi - \partial\chi/\partial t$ potansiyelleri aynı alanları verir. Her $t$ için $(x, p) \mapsto (x, p + e\nabla\chi)$ dönüşümü $\omega$'yı korur ve ilk potansiyellerin hareketlerini ikincilerin hareketlerine taşır.
:::

::: proof
1. Lagranjiyen $L = \frac12m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - e\phi$'dir. Demek ki $p = m\mathbf{v} + e\mathbf{A}$'dır ve bunun her $t$ için pürüzsüz $\mathbf{v} = (p - e\mathbf{A})/m$ tersi vardır. O zaman $H = p \cdot \mathbf{v} - L = m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - L = \frac12m\lvert\mathbf{v}\rvert^2 + e\phi$'dir; bu, @eq:hmec-magnetic eşitliğidir.
2. $\nabla \times \nabla\chi = 0$ ve $-\nabla(-\partial\chi/\partial t) - \partial(\nabla\chi)/\partial t = 0$ olduğundan alanlar aynıdır. $\omega$'nın geri çekmesi şudur:
    $$ \sum_i dx^i \wedge \Bigl( dp_i + e\sum_j\frac{\partial^2\chi}{\partial x^i\partial x^j}\,dx^j \Bigr) = \omega , $$
    çünkü ikinci türevler $i$ ve $j$'ye göre simetriktir ve $dx^i \wedge dx^j$ çarpımları işaret değiştirir. @prop:lagm-lorentz gereğince $x(t)$ hareketleri, yalnızca alanları içeren bir denklemin çözümleridir. Demek ki iki Lagranjiyenin $x(t)$ hareketleri aynıdır. Bunlardan biri boyunca momentumlar $m\mathbf{v} + e\mathbf{A}$ ve $m\mathbf{v} + e\mathbf{A} + e\nabla\chi$'dir.
:::

::: lean prop:hmec-magnetic
:::

Demek ki $m\mathbf{v}$ ölçülebilir, $p$ kanonik momentumu ise $\mathbf{A}$'nın seçimine bağlıdır. Bir manyetik alan iş yapmaz ve @eq:hmec-magnetic bunu gösterir: $H$, kinetik enerji artı $e\phi$'dir.

::: example ex:hmec-magnetic (Bir hareket için üç eğri)
$e = m = 1$ olsun, alan üçüncü eksen yönünde $1$ sabiti olsun ve @ex:lagm-magnetic örneğindeki gibi $\mathbf{A} = \frac12(-y, x, 0)$ olsun. $x = 1 + \cos t$ ve $y = -\sin t$ olan yük, $(1, 0)$ merkezli ve $1$ yarıçaplı bir çember üzerinde saat yönünde dolaşır. Hız vektörü $m\mathbf{v} = (y, 1 - x)$'tir ve $0$ merkezli birim çember üzerinde dolaşır. Kanonik momentumu $p = \frac12(y, 2 - x)$'tir. Bu, $(0, \frac12)$ merkezli ve $\frac12$ yarıçaplı çember üzerinde dolaşır. $\chi = \frac12xy$ ile yeni potansiyel $(0, x, 0)$, yeni kanonik momentum $(y, 1)$'dir. Bu, bir doğru parçası üzerinde gidip gelir. @fig:hmec-magnetic hepsini gösteriyor. Burada $\lvert p\rvert$ sabit değildir, ama $\lvert p - e\mathbf{A}\rvert = 1$ sabittir.
:::

::: figure fig:hmec-magnetic {fig=c8-hmec-magnetic panels=2 width=1.0}
Okura doğru yönelen sabit bir manyetik alanda bir yük. (a) $x$ ve $y$ düzlemindeki yörünge. (b) $m\mathbf{v}$'nin ve $p$ kanonik momentumunun, momentumların bir düzlemindeki eğrileri. $p$'nin eğrisi potansiyele bağlıdır: $\mathbf{A} = \frac12(-y, x)$ için küçük çember, $\mathbf{A} = (0, x)$ için kesikli doğru parçasıdır. Noktalar aynı ana aittir.
:::

## Küresel sarkaç

Yarıçapı $\ell$ olan bir küre üzerinde, en alçak noktadan ölçülen $\theta$ açısı ve düşey eksen etrafındaki $\varphi$ açısıyla, kütlesi $m$ olan bir nokta için $T = \frac12m\ell^2(\theta'^2 + \sin^2\theta\,\varphi'^2)$'dir (@ex:lagm-spherical-pendulum). Demek ki $p_\theta = m\ell^2\theta'$, $p_\varphi = m\ell^2\sin^2\theta\,\varphi'$ ve
$$ H = \frac{p_\theta^2}{2m\ell^2} + \frac{p_\varphi^2}{2m\ell^2\sin^2\theta} - m\ell^2\nu^2\cos\theta , $$ {#eq:hmec-spherical}
burada $\ell\nu^2$ yer çekimi ivmesidir. $\varphi$ açısı geçmez, dolayısıyla $p_\varphi$ sabittir. Bu, düşey eksen etrafındaki açısal momentumdur. $p_\varphi \ne 0$ için hareket kutuplardan uzak kalır, çünkü $H$'nin ikinci terimi hareket boyunca sınırlıdır. Kutuplar da $S^2$'nin öbür noktaları gibi noktalardır. Orada yalnızca $(\theta, \varphi)$ haritası başarısız olur. $T^*S^2$ faz uzayının boyutu $4$'tür ve $\{H < E\}$ bölgeleri sınırlıdır. Demek ki @thm:hmec-poincare-recurrence teoreminin akıl yürütmesi gereğince, $T^*S^2$'nin hacmiyle, böyle bir bölgenin her açık kümesinde bazı durumlar geri döner.

Bu cildin Bölüm 8'i $p_\theta$ ve $p_\varphi$ gibi sabit kalan fonksiyonları inceler; Bölüm 10 ise kapalı yörüngelerin içindeki bölgelerin alanlarını koordinat olarak kullanır.

::: check chk:hmec-examples
1. Bir sarkaç için kütle $1$ kg, uzunluk $1$ m ve saniyede $\nu = 3.13$'tür. Ayırıcı eğrinin içindeki alanı birimiyle bulun.
2. Uzayda kütlesi $m$ olan serbest bir nokta için $H$'yi, $\theta$ üçüncü eksenden ölçülmek üzere, $r$, $\theta$, $\varphi$ küresel koordinatlarıyla yazın.
3. @ex:hmec-magnetic örneğinde $\mathbf{A} = (0, x, 0)$ ile $p_y$ momentumunun sabit olduğunu gösterin. Bu, yörünge hakkında ne söyler?
:::
