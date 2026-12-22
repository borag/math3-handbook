---
title: Parametrize yüzeyler
source: content/N2-multivariable-calculus/14-surfaces/01-surf-parametrized.md
source_hash: "09bf5565"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğrinin, bir aralıkta değişen tek bir $t$ parametresi vardır. Bir yüzeyin ise, düzlemin bir $D$ bölgesinde değişen iki parametresi vardır: $u$ ve $v$. Bu bölümde bölge, Bölüm 10'daki türdendir: kapalı ve sınırlı, Jordan ölçülebilir bir kümedir (@def:jordan-measurable). Böylece üzerindeki sürekli fonksiyonların integrali vardır. Dikdörtgenler, diskler ve iki grafik arasındaki bölgeler bu türdendir.

::: definition def:parametrized-surface (Parametrize yüzey)
$D \subseteq \mathbb{R}^2$ kapalı ve sınırlı, Jordan ölçülebilir bir küme olsun. Parametre tanım kümesi $D$ olan bir **parametrize yüzey** (parametrized surface), $D$'yi içeren bir $U$ açık kümesi üzerinde $C^1$ sınıfından olan bir $\mathbf{r} \colon U \to \mathbb{R}^3$ dönüşümüdür. Bu dönüşümün $D$ üzerindeki değerlerini kullanırız. Şöyle yazarız:
$$ \mathbf{r}(u, v) = \big( x(u, v), \ y(u, v), \ z(u, v) \big) , $$
ve $S = \mathbf{r}(D)$ görüntüsüne, $\mathbf{r}$'nin parametrize ettiği yüzey deriz.
:::

::: lean def:parametrized-surface
:::

Parametrize bir yüzeye [yama]{.idx} da deriz, çünkü görüntüsü çoğu zaman daha büyük bir yüzeyin bir parçasıdır.

$D$'nin çevresinde bir $U$ açık kümesi isteriz, nedeni Bölüm 13'tekiyle aynıdır. Böylece $\mathbf{r}_u = \partial \mathbf{r} / \partial u$ ve $\mathbf{r}_v = \partial \mathbf{r} / \partial v$ kısmi türevleri $D$'nin sınırında da vardır ve $D$ üzerinde süreklidir. $\mathbf{r}_u$'nun her koordinatı, $\mathbf{r}$'nin koordinatının kısmi türevidir. Yani $\mathbf{r}_u = (x_u, y_u, z_u)$.

$v = v_0$ alırsak, $u \mapsto \mathbf{r}(u, v_0)$ dönüşümü yüzey üzerinde bir eğridir ve hız vektörü $\mathbf{r}_u(u, v_0)$'dır. $u = u_0$ alırsak, hız vektörü $\mathbf{r}_v(u_0, v)$ olan ikinci bir eğri elde ederiz. Bu eğrilerin her birine parametrizasyonun bir **koordinat eğrisi** (coordinate curve) denir. $D$ üzerindeki bir doğru ağı, @fig:surf-patch içindeki resimde bir küre parçası için görüldüğü gibi, $S$ üzerinde bir koordinat eğrileri ağına dönüşür.

::: figure fig:surf-patch {fig=n2-surface-patch width=0.95}
Parametrize bir yüzey. Solda, $(\varphi, \theta)$-düzleminde bir doğru ağı olan $D = [\pi/6, \pi/2] \times [0, \pi/2]$ parametre tanım kümesi. Sağda, $\mathbf{r}(\varphi, \theta) = (\sin\varphi \cos\theta, \sin\varphi \sin\theta, \cos\varphi)$ altındaki görüntüsü, yani birim kürenin bir parçası. Ağın her düşey doğrusu bir enlem çemberine, her yatay doğrusu bir meridyene dönüşür. $\mathbf{r}(\varphi_0, \theta_0)$ noktası, işaretli $(\varphi_0, \theta_0)$ noktasının görüntüsüdür.
:::

Bu bölümde bir [yüzey]{.idx}, parametrize bir yüzeyin görüntüsüdür ya da bir küpün altı kare yüzü gibi, bu türden sonlu sayıda görüntünün birleşimidir. Birleşimlere ihtiyacımız vardır, çünkü bir küpün sınırı gibi bazı yüzeyler, köşesiz ve $C^1$ sınıfından tek bir dönüşümün görüntüsü değildir.

## Grafikler

::: example ex:surf-graph (Bir fonksiyonun grafiği)
$f$, bir $D$ bölgesini içeren bir açık küme üzerinde $C^1$ sınıfından bir fonksiyon olsun. Şu dönüşüm
$$ \mathbf{r}(x, y) = \big( x, \ y, \ f(x, y) \big) , \quad (x, y) \in D , $$
$f$'nin $D$ üzerindeki grafiğini parametrize eder. Burada parametreler $x$ ve $y$ koordinatlarının kendisidir. Kısmi türevler $\mathbf{r}_x = (1, 0, f_x)$ ve $\mathbf{r}_y = (0, 1, f_y)$'dir. Koordinat eğrileri, grafiğin $y = y_0$ ve $x = x_0$ düzlemleriyle kesitleridir. Bölüm 4'te kısmi türevleri tanımlamak için bunları kullanmıştık.
:::

Düşey olmayan bir düzlem bir grafiktir. $\mathbf{p}$ noktasından geçen düzlemi, paralel olmayan iki $\mathbf{a}$ ve $\mathbf{b}$ vektörüyle, A1'deki gibi $\mathbf{r}(u, v) = \mathbf{p} + u\mathbf{a} + v\mathbf{b}$ diye de parametrize edebiliriz. O zaman her noktada $\mathbf{r}_u = \mathbf{a}$ ve $\mathbf{r}_v = \mathbf{b}$ olur.

## Küreler, silindirler ve koniler

::: example ex:surf-sphere (Küre)
Yarıçapı sabit bir $a > 0$ olan küresel koordinatlar (@def:spherical-map) şu dönüşümü verir:
$$ \mathbf{r}(\varphi, \theta) = \big( a \sin\varphi \cos\theta, \ a \sin\varphi \sin\theta, \ a \cos\varphi \big) , \quad (\varphi, \theta) \in [0, \pi] \times [0, 2\pi] . $$
Görüntüsü $x^2 + y^2 + z^2 = a^2$ küresidir, çünkü $a^2 \sin^2\varphi (\cos^2\theta + \sin^2\theta) + a^2 \cos^2\varphi = a^2$. $\varphi$ açısı, Bölüm 5'teki gibi pozitif $z$ ekseninden ölçülür. $\theta$ ise $xy$-düzlemindeki açıdır. Koordinat eğrileri, $\varphi$'nin sabit olduğu enlem çemberleri ve $\theta$'nın sabit olduğu meridyenlerdir. @fig:surf-sphere-parametrization iki açıyı da gösterir.
:::

::: figure fig:surf-sphere-parametrization {fig=n2-sphere-parametrization width=0.55}
Küresel koordinatlarda $a$ yarıçaplı küre. $\mathbf{r}(\varphi, \theta)$ noktasının pozitif $z$ ekseninden $\varphi$ açısı vardır ve pozitif $x$ ekseninden, $xy$-düzleminde ölçülen $\theta$ açısı vardır. Bu noktadan, $\varphi$'nin sabit olduğu bir enlem çemberi ve $\theta$'nın sabit olduğu bir meridyen geçer.
:::

Dönüşüm, dikdörtgenin kenarlarında birebir değildir. $\varphi = 0$ kenarının tamamı $(0, 0, a)$ kuzey kutbuna gider, $\varphi = \pi$ kenarı güney kutbuna gider, $\theta = 0$ ve $\theta = 2\pi$ kenarlarının ikisi de aynı yarım çembere gider. Dikdörtgenin içinde dönüşüm birebirdir. Bu kenarların zararsız olduğunu @sec:surf-normal kısmında göreceğiz, çünkü alanları 0'dır.

::: example ex:surf-cylinder-cone (Bir silindir ve bir koni)
Yarıçapı sabit bir $a$ olan silindirik koordinatlar, $0$ ile $h$ yükseklikleri arasındaki $x^2 + y^2 = a^2$ silindirini verir:
$$ \mathbf{r}(\theta, z) = (a \cos\theta, \ a \sin\theta, \ z) , \quad (\theta, z) \in [0, 2\pi] \times [0, h] . $$
$0 \le z \le h$ olan $z = \sqrt{x^2 + y^2}$ konisinin parametrizasyonu şudur:
$$ \mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s) , \quad (s, \theta) \in [0, h] \times [0, 2\pi] , $$
burada $s$ hem yüksekliktir hem de $z$ ekseninden uzaklıktır. $s = 0$ kenarının tamamı koninin $\mathbf{0}$ tepe noktasına gider. Koni, $h$ yarıçaplı diskin üzerinde $f(x, y) = \sqrt{x^2 + y^2}$ fonksiyonunun grafiğidir de. Ama $f$'nin orijinde kısmi türevleri yoktur, bu yüzden bu grafik @def:parametrized-surface anlamında parametrize bir yüzey değildir.
:::

## Simit

$xz$-düzleminde merkezi $(R, 0, 0)$ olan ve yarıçapı $a$ olan çemberi alın, burada $0 < a < R$. Bu çemberi $z$ ekseni etrafında döndürün. Taradığı yüzey bir **simit**tir (torus), yani bir halkanın yüzeyidir. Çemberin bir noktasının koordinatları $x = R + a \cos v$ ve $z = a \sin v$'dir. Bu noktayı $z$ ekseni etrafında $u$ açısı kadar döndürürsek şu noktaya gider:
$$ \mathbf{r}(u, v) = \big( (R + a \cos v) \cos u, \ (R + a \cos v) \sin u, \ a \sin v \big) , \quad (u, v) \in [0, 2\pi] \times [0, 2\pi] . $$ {#eq:surf-torus}
$v$ sabitken koordinat eğrileri, $z$ ekseni etrafında, yarıçapı $R + a \cos v$ olan yatay çemberlerdir. $u$ sabitken koordinat eğrileri, yarıçapı $a$ olan ilk çemberin kopyalarıdır. @fig:surf-torus ikisini de gösterir. Dönüşüm karenin içinde birebirdir. Sınırda ise karşılıklı kenarları yapıştırır: $\mathbf{r}(0, v) = \mathbf{r}(2\pi, v)$ ve $\mathbf{r}(u, 0) = \mathbf{r}(u, 2\pi)$.

::: figure fig:surf-torus {fig=n2-torus width=0.7}
$R = 2$ ve $a = 0.7$ için @eq:surf-torus simidi. Renkli yatay çemberde $v = 0$'dır. Bu, yarıçapı $R + a$ olan dış ekvatordur. Renkli küçük çemberde $u = 0$'dır. Bu, $z$ ekseni etrafında döndürdüğümüz $a$ yarıçaplı çemberdir.
:::

## Dönel yüzeyler

Küre, silindir, koni ve simit, hepsi $xz$-düzlemindeki bir eğriyi $z$ ekseni etrafında döndürmekten gelir. $c \le t \le d$ için $t \mapsto (g(t), h(t))$, $g(t) \ge 0$ olan $C^1$ sınıfından bir eğri olsun. $(g(t), 0, h(t))$ noktasını $z$ ekseni etrafında $\theta$ açısı kadar döndürmek, şu **dönel yüzey**i (surface of revolution) verir:
$$ \mathbf{r}(t, \theta) = \big( g(t) \cos\theta, \ g(t) \sin\theta, \ h(t) \big) , \quad (t, \theta) \in [c, d] \times [0, 2\pi] . $$ {#eq:surf-revolution}
$(g, h)$ eğrisi yüzeyin **profil eğrisi**dir (profile curve) ve $g(t)$, noktanın eksene uzaklığıdır. $t$ sabitken koordinat eğrileri, $h(t)$ yüksekliğindeki $g(t)$ yarıçaplı çemberlerdir. $\theta$ sabitken koordinat eğrileri ise, @fig:surf-revolution içindeki resimde görüldüğü gibi, profil eğrisinin kopyalarıdır.

::: figure fig:surf-revolution {fig=n2-surface-of-revolution width=0.85}
Bir dönel yüzey. Solda, $xz$-düzleminde $0 \le t \le 3$ için $g(t) = 1 + 0.4 \sin(2t)$ ve $h(t) = t$ olan $(g(t), h(t))$ profil eğrisi. Sağda, bu eğri $z$ ekseni etrafında dönerken taradığı yüzey. Renkli çember, $t = 2$ için $h(t)$ yüksekliğindeki $g(t)$ yarıçaplı çemberdir.
:::

$a$ yarıçaplı kürenin profili $0 \le t \le \pi$ için $g(t) = a \sin t$, $h(t) = a \cos t$'dir. Silindirde $g = a$ ve $h(t) = t$'dir, konide $g(t) = h(t) = t$'dir, simitte ise $g(v) = R + a \cos v$ ve $h(v) = a \sin v$'dir.

::: check chk:surf-parametrized
1. $x \ge 0$, $y \ge 0$ ve $z \ge 0$ olan $x + y + z = 1$ düzlem parçasını, $xy$-düzleminin bir bölgesi üzerinde bir grafik olarak parametrize edin.
2. $z \le 4$ olan $z = x^2 + y^2$ paraboloidini bir dönel yüzey olarak parametrize edin. $g$ ve $h$ nedir?
:::
