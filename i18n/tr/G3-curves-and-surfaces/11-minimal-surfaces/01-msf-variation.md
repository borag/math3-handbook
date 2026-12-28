---
title: Alanın birinci varyasyonu
source: content/G3-curves-and-surfaces/11-minimal-surfaces/01-msf-variation.md
source_hash: "ca9e09dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tel bir çerçeve üzerindeki sabun zarı, alanı daha fazla küçülemeyecek hâle gelene kadar kendini toplar. Bu kısımda, bir yüzey parçası normali boyunca hareket ettiğinde alanının nasıl değiştiğini hesaplıyoruz. Cevap ortalama eğriliği içerir ve bir yüzeyin ancak ve ancak $H = 0$ ise alan için kritik olduğunu gösterir.

## Normal varyasyonlar

$\mathbf{x} \colon U \to S$, birim normali $N = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ olan bir regüler yüzeyin parametrizasyonu olsun. $\mathbf{x}(D)$ bölgesinin noktalarını $N$ boyunca, noktaya bağlı bir uzaklık kadar hareket ettiriyoruz.

::: definition def:msf-normal-variation (Normal varyasyon)
$D \subseteq U$, kapanışı $\overline D$ kümesi $U$ içinde kalan sınırlı bir açık küme ve $\varphi \colon U \to \mathbb{R}$ pürüzsüz bir fonksiyon olsun. Şu dönüşüm ailesine $\mathbf{x}(\overline D)$ kümesinin $\varphi$ ile **normal varyasyon**u (normal variation) denir:
$$ \mathbf{x}^t(u, v) = \mathbf{x}(u, v) + t \, \varphi(u, v) \, N(u, v) , \qquad (u, v) \in \overline D , \quad t \in (-\varepsilon, \varepsilon) . $$ {#eq:msf-variation}
Bu varyasyonun alan fonksiyonu şudur:
$$ A(t) = \iint_D \lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert \, du \, dv . $$
:::

::: lean def:msf-normal-variation
:::

$t = 0$ için $\mathbf{x}^0$ dönüşümü $\mathbf{x}$'tir ve $A(0)$, @def:ffm-area gereğince $\mathbf{x}(D)$ kümesinin alanıdır. $D$'nin sınırı yakınında $\varphi = 0$ ise, bütün $\mathbf{x}^t$ dönüşümleri aynı sınır eğrisine sahiptir. Tel çerçevesi sabit olan bir sabun zarında de durum böyledir. Bu türden bir varyasyon @fig:msf-variation içindeki resimde görülüyor.

::: figure fig:msf-variation {fig=g3-msf-variation width=0.75}
Bir yüzey parçası (gri) ve $D$'nin sınırında $0$ olan bir $\varphi$ fonksiyonuyla elde edilen normal varyasyonun $\mathbf{x}^t$ yüzeyi, bir eğri ızgarası olarak çizilmiştir. Her nokta $N$ normali boyunca $t\varphi$ uzaklığı kadar hareket eder. Oklar bazı noktalarda $t\varphi N$ vektörünü gösterir.
:::

## Alanın türevi

Yüzey bir [[regular-surface|regüler yüzey]]dir ve ortalama eğriliği $H$, @thm:gcv-formulas gereğince birinci ve ikinci temel formların katsayılarından gelir:
$$ H = \frac{eG - 2fF + gE}{2(EG - F^2)} , \qquad e = -\langle \mathbf{x}_u, N_u \rangle , \quad f = -\langle \mathbf{x}_u, N_v \rangle = -\langle \mathbf{x}_v, N_u \rangle , \quad g = -\langle \mathbf{x}_v, N_v \rangle . $$ {#eq:msf-mean}
$e$, $f$, $g$ için formüller @lem:gmap-second-form-coefficients lemmasındaki formüllerdir.

::: theorem thm:msf-first-variation (Alanın birinci varyasyonu) {lean="none: this library has only the derivative of the area element at one point, not the derivative of the area"}
$\mathbf{x}^t$, $\mathbf{x}(\overline D)$ kümesinin $\varphi$ ile normal varyasyonu olsun. O zaman küçük $\lvert t \rvert$ için $A(t)$ tanımlıdır ve
$$ A'(0) = -2 \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv . $$ {#eq:msf-first-variation}
:::

::: proof
**Adım 1: $\mathbf{x}^t$ dönüşümünün katsayıları.** Kısmi türevler şunlardır:
$$ \mathbf{x}^t_u = \mathbf{x}_u + t\varphi N_u + t\varphi_u N , \qquad \mathbf{x}^t_v = \mathbf{x}_v + t\varphi N_v + t\varphi_v N . $$
$\langle \mathbf{x}_u, N \rangle = \langle \mathbf{x}_v, N \rangle = 0$ olduğundan, iç çarpımlarda $t$'ye göre birinci mertebeden terimler $2t\varphi\langle \mathbf{x}_u, N_u \rangle$ ve benzerleridir. @eq:msf-mean gereğince şunu elde ederiz:
$$ E^t = E - 2t\varphi e + t^2 R_1 , \qquad F^t = F - 2t\varphi f + t^2 R_2 , \qquad G^t = G - 2t\varphi g + t^2 R_3 , $$
Burada $R_1$, $R_2$, $R_3$, katsayıları $\overline D$ üzerinde sürekli fonksiyonlar olan $t$ polinomlarıdır.

**Adım 2: alan elemanı.** Çarpımı açın ve $H$ formülünü kullanın:
$$ E^t G^t - (F^t)^2 = EG - F^2 - 2t\varphi(eG - 2fF + gE) + t^2 R = (EG - F^2)(1 - 4t\varphi H) + t^2 R . $$
Burada $R$ yine katsayıları sürekli olan bir $t$ polinomudur. $\overline D$ kümesi kompakttır, bu yüzden üzerinde $EG - F^2 \ge m > 0$ olur; $\lvert \varphi H \rvert$ ve $R$'nin katsayıları da üzerinde sınırlıdır. Böylece $\varepsilon > 0$ ve $C$ vardır ve
$$ \frac{E^t G^t - (F^t)^2}{EG - F^2} = 1 + s , \qquad s = -4t\varphi H + t^2 \frac{R}{EG - F^2} , \qquad \lvert s \rvert \le C\lvert t \rvert \le \tfrac12 $$
eşitlikleri $\lvert t \rvert < \varepsilon$ için geçerlidir. Özellikle bu $t$ değerleri için $\mathbf{x}^t$, $\overline D$ üzerinde regülerdir.

**Adım 3: türev.** $\lvert s \rvert \le \frac12$ için, @thm:taylor-lagrange gereğince $\lvert \sqrt{1 + s} - 1 - s/2 \rvert \le s^2/2$ olur. @eq:ffm-gram eşitliğindeki $\lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert = \sqrt{E^t G^t - (F^t)^2}$ eşitliğiyle bu, şunu verir:
$$ \Big\lvert A(t) - A(0) + 2t \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv \Big\rvert \le C' t^2 $$
Burada $C'$ bir sabittir. $t$'ye bölün ve $t \to 0$ için limite geçin.
:::

::: example ex:msf-sphere-variation (Büyüyen bir küre)
Orijin merkezli $r$ yarıçaplı kürede dış normali $N = \mathbf{x}/r$ ve $\varphi = 1$ alın. O zaman $N_u = \mathbf{x}_u / r$ olur, dolayısıyla $e = -E/r$, $f = -F/r$, $g = -G/r$ ve $H = -1/r$ bulunur. $\mathbf{x}^t = (1 + t/r)\mathbf{x}$ varyasyonu, yarıçapı $r + t$ olan küredir. Formül $A'(0) = -2 \cdot (-1/r) \cdot 4\pi r^2 = 8\pi r$ verir. Bu da $4\pi(r + t)^2$ ifadesinin $t = 0$'daki türevidir.
:::

@eq:msf-first-variation eşitliğindeki işaretin bir anlamı vardır. $H$ işareti $N$ ile birlikte değiştiği için $HN$ vektörü $N$'nin seçimine bağlı değildir. $HN$ yönündeki bir itme alanı küçültür. @ex:msf-sphere-variation örneğindeki kürede $HN = -\mathbf{x}/r^2$ merkeze doğru bakar.

## Minimal yüzeyler

::: definition def:msf-minimal-surface (Minimal yüzey)
Ortalama eğriliği her noktada $0$ olan bir regüler yüzeye **minimal yüzey** (minimal surface) denir. Tanım kümesinde $H = 0$ olan bir $\mathbf{x}$ parametrizasyonuna minimal denir.
:::

::: lean def:msf-minimal-surface
:::

$H = 0$ koşulu birim normalin seçimine bağlı değildir, bu yüzden bütün regüler yüzeylerde, yönlendirilebilir olmayanlarda da tanımlıdır. Ad, bir sonraki teoremden gelir: minimal yüzeyler alanın kritik noktalarıdır. Bunların birçoğu kendi sınırları için en küçük alana sahip değildir (@sec:msf-plateau), yani burada “minimal” sözü “kritik” anlamına gelir.

::: corollary cor:msf-critical (Alan için kritik)
Bir $\mathbf{x} \colon U \to S$ parametrizasyonu, ancak ve ancak her $\mathbf{x}(\overline D)$ bölgesinin, $D$'nin sınırında $0$ olan bir $\varphi$ fonksiyonuyla elde edilen her normal varyasyonu için $A'(0) = 0$ ise minimaldir.
:::

::: proof
$H = 0$ ise @eq:msf-first-variation, $A'(0) = 0$ verir. Şimdi $H(u_0, v_0) \ne 0$ olsun. Merkezi $(u_0, v_0)$ ve yarıçapı $\rho$ olan, $\overline D \subseteq U$ koşulunu sağlayan bir $D$ diski seçin ve $\varphi = H \cdot (\rho^2 - (u - u_0)^2 - (v - v_0)^2)$ alın. O zaman sınır çemberinde $\varphi = 0$ olur ve
$$ A'(0) = -2 \iint_D H^2 \big( \rho^2 - (u - u_0)^2 - (v - v_0)^2 \big) \sqrt{EG - F^2} \, du \, dv < 0 , $$
çünkü integrali alınan fonksiyon süreklidir, $D$ üzerinde en az $0$'dır ve merkez yakınında pozitiftir.
:::

## Grafikler ve Lagrange denklemi

Lagrange, düzlemin bir bölgesi üzerinde, sınırındaki yükseklikler verilmişken en küçük alanlı grafiği aradı. $h$ fonksiyonunun $D$ üzerindeki grafiğinin alanı $\iint_D \sqrt{1 + h_x^2 + h_y^2} \, dx \, dy$ ifadesidir. Grafik haritasında $H = 0$ koşulu, $h$ için bir kısmi diferansiyel denkleme dönüşür.

::: proposition prop:msf-minimal-equation (Minimal yüzey denklemi)
$h$, $V \subseteq \mathbb{R}^2$ açık kümesi üzerinde pürüzsüz olsun ve $W = \sqrt{1 + h_x^2 + h_y^2}$ alın. $N = (-h_x, -h_y, 1)/W$ normali için $h$'nin grafiğinin ortalama eğriliği şudur:
$$ H = \frac{(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy}}{2W^3} $$
Dolayısıyla grafik ancak ve ancak şu eşitlik sağlanırsa minimaldir:
$$ (1 + h_y^2) \, h_{xx} - 2 h_x h_y \, h_{xy} + (1 + h_x^2) \, h_{yy} = 0 . $$ {#eq:msf-minimal-equation}
:::

::: proof
$\mathbf{x}(x, y) = (x, y, h)$ haritasında $\mathbf{x}_x = (1, 0, h_x)$ ve $\mathbf{x}_y = (0, 1, h_y)$ olur. Böylece $E = 1 + h_x^2$, $F = h_x h_y$, $G = 1 + h_y^2$ ve $EG - F^2 = W^2$ bulunur; $\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$ ise $N$'yi verir. İkinci türevler $(0, 0, h_{xx})$, $(0, 0, h_{xy})$ ve $(0, 0, h_{yy})$ olduğundan, @lem:gmap-second-form-coefficients gereğince $e = h_{xx}/W$, $f = h_{xy}/W$ ve $g = h_{yy}/W$ olur. Bunları @eq:msf-mean eşitliğine koyun.
:::

::: lean prop:msf-minimal-equation
:::

@eq:msf-minimal-equation denklemine **minimal yüzey denklemi** (minimal surface equation) denir. Sol tarafı $M$ aynı zamanda $W^3 \operatorname{div}(\nabla h / W)$ ifadesidir; Lagrange'ın alanın kritik olması koşulu olarak bulduğu biçim budur (@exr:msf-graph-equation). $h = a + bx + cy$ biçimindeki afin fonksiyonlar denklemi sağlar ve grafikleri düzlemlerdir. Lagrange başka çözüm bulamadı; düzlem olmayan ilk çözümleri Meusnier buldu: @sec:msf-examples kısmındaki katenoit ve helikoit.

::: check chk:msf-variation
1. $N = (0, 0, 1)$ ve $\varphi = 1$ ile $z = 0$ düzlemi için $\mathbf{x}^t$ nedir ve $A'(0) = 0$ neden olur?
2. Dış normalli $r$ yarıçaplı bir silindirde $H$ nedir? $\varphi = 1$ ile bir varyasyonda $t$'nin hangi işareti alanı küçültür?
3. $h = x^2 - y^2$ için @eq:msf-minimal-equation denklemini orijinde ve $(1, 0)$ noktasında kontrol edin. Grafik minimal midir?
:::
