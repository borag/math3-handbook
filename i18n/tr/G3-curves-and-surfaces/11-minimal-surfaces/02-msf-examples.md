---
title: Örnekler
source: content/G3-curves-and-surfaces/11-minimal-surfaces/02-msf-examples.md
source_hash: "c45cca5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda klasik minimal yüzeyler bir araya getirilir: düzlem, katenoit, helikoit, Scherk yüzeyi ve Enneper yüzeyi. Katenoidin, düzlemin dışındaki tek minimal dönel yüzey olduğu ispatlanır ve regle minimal yüzeyler üzerine Catalan teoremi verilir.

## Düzlem

Bir düzlemde $N$ sabittir, dolayısıyla her noktada $dN_p = 0$ ve $H = 0$ olur. Her yerde $k_1 = k_2 = 0$ olan bağlantılı bir yüzey, @thm:gmap-umbilical gereğince bir düzlem parçasıdır. Demek ki bütün noktaları [[planar-point|düzlemsel nokta]] olan bağlantılı minimal yüzeyler yalnızca düzlemlerin bağlantılı açık parçalarıdır.

## Katenoit

$a > 0$ olmak üzere $r = a\cosh(z/a)$ zincir eğrisinin $z$ ekseni etrafında döndürülmesiyle oluşan dönel yüzeye **katenoit** (catenoid) denir. @ex:ffm-catenoid örneğinde $a = 1$ alınır ve izotermal harita $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ verilir. Katenoidin minimal olduğunu ve bu türden başka hiçbir yüzeyin minimal olmadığını görmek için, profili $r = \rho(z)$ grafiği olan bir dönel yüzey için $H$ değerini hesaplarız:
$$ \mathbf{x}(u, z) = \big( \rho(z)\cos u, \ \rho(z)\sin u, \ z \big) , \qquad \rho > 0 . $$ {#eq:msf-revolution}

::: lemma lem:msf-revolution-mean (Dönel yüzeyin ortalama eğriliği)
@eq:msf-revolution haritasının $N = (\cos u, \sin u, -\rho')/\sqrt{1 + \rho'^2}$ birim normaline göre ortalama eğriliği şudur:
$$ H = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho \, (1 + \rho'^2)^{3/2}} $$
:::

::: proof
$\mathbf{x}_u = (-\rho\sin u, \rho\cos u, 0)$ ve $\mathbf{x}_z = (\rho'\cos u, \rho'\sin u, 1)$ bulunur. Buradan $E = \rho^2$, $F = 0$, $G = 1 + \rho'^2$ olur ve $\mathbf{x}_u \times \mathbf{x}_z = \rho \, (\cos u, \sin u, -\rho')$ vektörü $N$'yi verir. $w = \sqrt{1 + \rho'^2}$ alalım. İkinci türevler $\mathbf{x}_{uu} = (-\rho\cos u, -\rho\sin u, 0)$, $\mathbf{x}_{uz} = (-\rho'\sin u, \rho'\cos u, 0)$ ve $\mathbf{x}_{zz} = (\rho''\cos u, \rho''\sin u, 0)$ olup $e = -\rho/w$, $f = 0$ ve $g = \rho''/w$ sonucunu verir. @eq:msf-mean gereğince şu bulunur:
$$ H = \frac{eG + gE}{2EG} = \frac{-\rho w^2 + \rho''\rho^2}{2 w \rho^2 w^2} = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho w^3} . $$
:::

::: lean lem:msf-revolution-mean
:::

Demek ki dönel grafik ancak ve ancak $\rho\rho'' = 1 + \rho'^2$ ise minimaldir. $\rho = a\cosh((z - b)/a)$ zincir eğrisi bu denklemi sağlar, çünkü
$$ \rho\rho'' = a\cosh\frac{z - b}{a} \cdot \frac1a \cosh\frac{z - b}{a} = \cosh^2\frac{z - b}{a} = 1 + \sinh^2\frac{z - b}{a} = 1 + \rho'^2 . $$
Dolayısıyla katenoit minimaldir. Bir parçası @fig:msf-catenoid içindeki resimdedir.

::: figure fig:msf-catenoid {fig=g3-msf-catenoid width=1.0}
Solda: $\lvert z \rvert \le 1.2$ için $r = \cosh z$ katenoidi, meridyenleri ve paralelleriyle. Sağda: üç $c$ değeri için, $\pm c$ yüksekliklerindeki yarıçapı $1$ olan iki halkadan geçen $r = a\cosh(z/a)$ katenoitleri. $c$, $c^* \approx 0.6627$ kritik değerinden küçükse iki katenoit vardır, biri geniş biri dar. $c = c^*$ için bunlar çakışır, daha büyük $c$ için hiç katenoit yoktur.
:::

::: theorem thm:msf-catenoid (Katenoit) {lean="none: this library has only that the catenoid is minimal, not that a minimal surface of revolution is a plane or a catenoid"}
Bağlantılı bir minimal dönel yüzey, eksene dik bir düzlemin parçasıdır ya da bir katenoidin parçasıdır.
:::

::: proof
Profil, $I$ açık aralığındaki $s$ için $r > 0$ olan birim hızlı bir $(r(s), z(s))$ eğrisi olsun. $J$, $z'(s) \ne 0$ olan $s \in I$ noktalarının açık kümesi olsun.

**Adım 1: $z' \ne 0$ olan parçalar.** $(\alpha, \beta)$, $J$'nin bir aralığı olsun. Burada $z$ kesin monotondur ve profil bir $r = \rho(z)$ grafiğidir. @lem:msf-revolution-mean gereğince $\rho'' = (1 + \rho'^2)/\rho$ olur. Bir $z_0$ noktasında $\rho_0 = \rho(z_0)$, $\rho_1 = \rho'(z_0)$, $a = \rho_0 / \sqrt{1 + \rho_1^2}$ ve $b = z_0 - a\operatorname{arsinh}\rho_1$ alalım. O zaman $a\cosh((z - b)/a)$ fonksiyonu $z_0$ noktasında $\rho_0$ değerini ve $\rho_1$ eğimini alır ve aynı ikinci mertebeden denklemi sağlar. @thm:scv-picard-lindelof gereğince iki çözüm bu aralıkta çakışır. Demek ki profil orada bir zincir eğrisidir ve $\lvert z' \rvert = 1/\cosh((z - b)/a) = a/r$ olur.

**Adım 2: $J$, $I$ içinde kapalıdır.** $\beta \in I$, $J$'nin bir aralığının ucu olsun. Aralıkta Adım 1 gereğince $\lvert z' \rvert = a/r$ olur ve $r$, $\beta$ yakınında sınırlıdır. Süreklilikten $\lvert z'(\beta) \rvert = a/r(\beta) > 0$ bulunur ve $\beta \in J$ olur. Bu, açık $J$ kümesinin bir aralığının ucu için imkânsızdır.

**Adım 3.** $I$ aralığı bağlantılıdır, dolayısıyla $J = I$ ya da $J = \emptyset$ olur. $J = \emptyset$ ise $z$ sabittir ve yüzey eksene dik bir düzlemin parçasıdır. $J = I$ ise $z$, $I$ üzerinde monotondur, profil bir aralık üzerinde tek bir grafiktir ve bir $z_0$ noktasında uygulanan Adım 1, bunun tek bir zincir eğrisi olduğunu gösterir.
:::

## Helikoit

Yatay bir doğrunun $z$ ekseni etrafında sabit hızla dönerken sabit hızla yükselmesiyle taradığı yüzeye **helikoit** (helicoid) denir. @ex:rsf-ruled örneğinde helikoit, $c \ne 0$ olmak üzere $(v\cos u, v\sin u, cu)$ regle yüzeyidir ve @eq:ffm-family, $c = 1$ durumunu $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$ izotermal haritasında kullanır. Helikoit minimaldir: @exr:msf-helicoid regle haritada $H = 0$ hesaplar, @sec:msf-isothermal ise ikinci bir ispat verir. İki dönüşü @fig:msf-helicoid içindeki resimdedir.

::: figure fig:msf-helicoid {fig=g3-msf-helicoid width=0.55}
$0 \le u \le 4\pi$ ve $\lvert v \rvert \le 1.2$ için $(v\cos u, v\sin u, u/4)$ helikoidi, ana doğruları ve iki helisiyle. Her ana doğru eksenle dik açıyla kesişir.
:::

Helikoit bir [[ruled-surface|regle yüzey]]dir ve düzlemin dışındaki tek regle minimal yüzeydir.

::: theorem thm:msf-catalan (Catalan teoremi)
Regle bir minimal yüzey bir düzlem parçasıdır ya da bir helikoit parçasıdır.
:::

Teoremi ispatlamıyoruz. Catalan onu 1842'de ispatladı [@catalan1842]. İspat, $\mathbf{w}(t)$ birim vektörüyle @eq:rsf-ruled haritası için $H = 0$ yazar ve $\mathbf{w}$ vektörünün sabit bir düzlemde sabit hızla döndüğünü bulur.

## Scherk yüzeyi

Scherk 1835'te @eq:msf-minimal-equation denkleminin $h(x, y) = f(x) + g(y)$ biçimindeki çözümlerini aradı [@scherk1835]. O zaman $h_{xy} = 0$ olur ve $(1 + g'^2) f'' + (1 + f'^2) g'' = 0$ denklemi ayrışır: $f''/(1 + f'^2) = -g''/(1 + g'^2)$ sabittir. $1$ sabiti $\arctan f' = x$ verir, dolayısıyla $f = -\log\cos x$ ve $g = \log\cos y$ olur.

::: definition def:msf-scherk (Scherk yüzeyi)
Şu fonksiyonun grafiğine **Scherk yüzeyi** (Scherk's surface) denir:
$$ h(x, y) = \log\frac{\cos y}{\cos x} , \qquad \lvert x \rvert < \frac{\pi}{2} , \quad \lvert y \rvert < \frac{\pi}{2} . $$ {#eq:msf-scherk}
:::

::: lean def:msf-scherk
:::

Burada $h_x = \tan x$, $h_y = -\tan y$, $h_{xx} = 1/\cos^2 x$, $h_{yy} = -1/\cos^2 y$ ve $h_{xy} = 0$ olur. Böylece @eq:msf-minimal-equation denkleminin sol tarafı şudur:
$$ \frac{1 + \tan^2 y}{\cos^2 x} - \frac{1 + \tan^2 x}{\cos^2 y} = \frac{1}{\cos^2 y\cos^2 x} - \frac{1}{\cos^2 x\cos^2 y} = 0 , $$
dolayısıyla yüzey minimaldir. Yükseklik $x = \pm\pi/2$ kenarlarında $+\infty$'a, $y = \pm\pi/2$ kenarlarında $-\infty$'a ıraksar. Aynı formül, bir satranç tahtasının $\cos x\cos y > 0$ olan her karesi üzerinde bir grafik tanımlar. Bu grafikler, karelerin köşelerindeki düşey doğrularla birlikte, @fig:msf-scherk içindeki resimde olduğu gibi iki yönde tekrarlanan tek bir regüler minimal yüzey oluşturur.

::: figure fig:msf-scherk {fig=g3-msf-scherk width=1.0}
Solda: kare üzerinde, $\pm 2$ yüksekliklerinde kesilmiş @eq:msf-scherk Scherk yüzeyi. $0$ yüksekliğindeki iki köşegen yüzey üzerindedir. Sağda: satranç tahtasının dört karesi üzerindeki grafikler, köşelerin üzerindeki düşey doğrular boyunca birleşir.
:::

## Enneper yüzeyi

::: definition def:msf-enneper (Enneper yüzeyi)
Şu dönüşümün görüntüsüne **Enneper yüzeyi** (Enneper's surface) denir:
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) , \qquad (u, v) \in \mathbb{R}^2 , $$
bu, @eq:rsf-enneper eşitliğindeki dönüşümdür.
:::

::: lean def:msf-enneper
:::

Türevleri $\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$ ve $\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$ olur. Kısa bir hesap $E = G = (1 + u^2 + v^2)^2$ ve $F = 0$ verir, yani harita izotermaldir. İkinci türevler şunlardır:
$$ \mathbf{x}_{uu} = (-2u, \ 2v, \ 2) , \qquad \mathbf{x}_{vv} = (2u, \ -2v, \ -2) = -\mathbf{x}_{uu} . $$
Böylece $g = -e$ ve @eq:msf-mean gereğince $H = (e + g)/(2E) = 0$ bulunur. Enneper yüzeyi minimaldir ama @def:rsf-regular-surface anlamında regüler bir yüzey değildir. Dönüşüm $u^2 + v^2 < 3$ diskinde birebirdir ve bu diskin dışında kendini keser. Birebir olan bir parça ve daha büyük bir parça @fig:msf-enneper içindeki resimdedir.

::: figure fig:msf-enneper {fig=g3-msf-enneper width=1.0}
Solda: birebir olan $u^2 + v^2 \le 1.5^2$ için Enneper yüzeyi. Sağda: $u^2 + v^2 \le 2.4^2$ parçası. Burada yüzey, iki siyah eğri boyunca kendinden geçer.
:::

::: check chk:msf-examples
1. $x^2 + y^2 = 1$ silindiri neden minimal değildir? Onun $H$ değerini bulun.
2. $r = a\cosh(z/a)$ katenoidi hangi $a$ için $r = 2$, $z = 0$ çemberinden geçer? Peki $r = 2$, $z = 1$ çemberinden?
3. @eq:msf-scherk Scherk fonksiyonu için $h(x, y) + h(y, x)$ değerini bulun.
:::
