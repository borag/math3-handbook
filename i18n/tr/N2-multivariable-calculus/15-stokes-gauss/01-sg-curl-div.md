---
title: Rotasyonel ve diverjans
source: content/N2-multivariable-calculus/15-stokes-gauss/01-sg-curl-div.md
source_hash: "73231e98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde uzaydaki bir vektör alanı, $U \subseteq \mathbb{R}^3$ açık kümesinden $\mathbb{R}^3$'e giden $\mathbf{F} = (P, Q, R)$ dönüşümüdür. Düzlemde Bölüm 13 bir vektör alanının iki fonksiyonunu verdi: dönmeyi ölçen skaler rotasyonel $Q_x - P_y$ ve yayılmayı ölçen diverjans $P_x + Q_y$. Uzayda diverjans bir fonksiyon olarak kalır. Rotasyonel ise bir vektör olur, çünkü uzaydaki bir akışkan her eksen etrafında dönebilir ve dönmenin miktarı eksene bağlıdır.

## İki tanım

::: definition def:curl (Rotasyonel)
$\mathbf{F} = (P, Q, R)$, $U \subseteq \mathbb{R}^3$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanı olsun. $\mathbf{F}$'nin **rotasyonel**i (curl) şu vektör alanıdır:
$$ \operatorname{curl} \mathbf{F} = \Big( \frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}, \ \frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}, \ \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \quad \text{şu küme üzerinde: } U . $$ {#eq:sg-curl}
:::

::: lean def:curl
:::

::: definition def:divergence (Diverjans)
$\mathbf{F} = (F_1, \dots, F_n)$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanı olsun. $\mathbf{F}$'nin [diverjans]{.idx}ı şu fonksiyondur:
$$ \operatorname{div} \mathbf{F} = \frac{\partial F_1}{\partial x_1} + \dots + \frac{\partial F_n}{\partial x_n} \quad \text{şu küme üzerinde: } U . $$
Uzayda $\mathbf{F} = (P, Q, R)$ için bu, $P_x + Q_y + R_z$ olur.
:::

::: lean def:divergence
:::

$n = 2$ için bu, @def:divergence-plane içindeki diverjanstır. Rotasyonelin üçüncü koordinatı, @def:scalar-curl içindeki skaler rotasyoneldir. Özel olarak, uzaydaki $(P, Q, 0)$ alanına genişletilen bir $(P(x, y), Q(x, y))$ düzlem alanının rotasyoneli $(0, 0, Q_x - P_y)$ olur: alan yalnızca düşey eksenler etrafında döner.

İki formülü de akılda tutmak için bir kural vardır. $\nabla = (\partial_x, \partial_y, \partial_z)$ ifadesini, koordinatları kısmi türev operatörleri olan bir vektör olarak yazın. Bu vektöre **nabla operatörü** (nabla operator) denir. O zaman
$$ \operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F} , \qquad \operatorname{curl} \mathbf{F} = \nabla \times \mathbf{F} = \det \begin{pmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ \partial_x & \partial_y & \partial_z \\ P & Q & R \end{pmatrix} , $$
olur. Burada determinant, A1'deki vektörel çarpımda olduğu gibi ilk satırı boyunca açılır ve $\partial_x$ çarpı $Q$, $Q_x$ demektir. Bir $f$ fonksiyonu için gradyan $\nabla f$'dir. Pek çok kitap $\operatorname{div} \mathbf{F}$ ve $\operatorname{curl} \mathbf{F}$ yerine $\nabla \cdot \mathbf{F}$ ve $\nabla \times \mathbf{F}$ yazar.

::: example ex:sg-rotation (Katı bir dönme)
Katı bir cisim $z$ ekseni etrafında $\omega$ açısal hızıyla dönüyor. Cismin $\mathbf{x} = (x, y, z)$ noktasının hız vektörü $\mathbf{F} = (-\omega y, \ \omega x, \ 0)$ olur. O zaman
$$ \operatorname{curl} \mathbf{F} = \big( 0 - 0, \ 0 - 0, \ \omega - (-\omega) \big) = (0, 0, 2\omega) , \qquad \operatorname{div} \mathbf{F} = 0 . $$
Rotasyonel dönme ekseni doğrultusundadır ve uzunluğu açısal hızın iki katıdır. Genel olarak, $\boldsymbol{\omega}$ açısal hız vektörüyle yapılan dönmenin hız alanı $\boldsymbol{\omega} \times \mathbf{x}$'tir ve rotasyoneli $2\boldsymbol{\omega}$'dır (@exr:sg-compute).
:::

::: example ex:sg-radial (Radyal alanlar)
$\mathbf{F}(\mathbf{x}) = \mathbf{x}$ alanı için $\operatorname{div} \mathbf{F} = 1 + 1 + 1 = 3$ ve $\operatorname{curl} \mathbf{F} = \mathbf{0}$ olur. @ex:surf-inverse-square örneğindeki ters kare alanı $\mathbf{E}(\mathbf{x}) = \mathbf{x}/\lVert \mathbf{x} \rVert^3$, $\mathbf{x} \ne \mathbf{0}$ için tanımlıdır. $\rho = \lVert \mathbf{x} \rVert$ yazın, böylece $\partial \rho / \partial x = x/\rho$ olur. O zaman
$$ \frac{\partial}{\partial x} \Big( \frac{x}{\rho^3} \Big) = \frac{1}{\rho^3} - \frac{3x^2}{\rho^5} , $$
ve aynısı $y$ ile $z$ için de geçerlidir. Toplam $3/\rho^3 - 3(x^2 + y^2 + z^2)/\rho^5 = 0$ olur. Yani her $\mathbf{x} \ne \mathbf{0}$ noktasında $\operatorname{div} \mathbf{E} = 0$ olur ve orada ayrıca $\operatorname{curl} \mathbf{E} = \mathbf{0}$ olur.
:::

## Rotasyonel, dolaşımın yoğunluğu olarak

Hareket eden bir akışkana, $\mathbf{p}$ noktasına, ekseni bir $\mathbf{n}$ birim vektörü boyunca olan küçük bir kanatlı çark koyun. Akışkan kanatlara çarpar ve bir yandaki itme öbür yandakinden güçlü olduğunda çark döner. @sec:sg-stokes-patch kısmında şunu ispatlarız:
$$ \mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{\rho \to 0} \frac{1}{\pi \rho^2} \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:sg-curl-limit}
burada $C_\rho$, $\mathbf{n}$'ye ortogonal düzlemde $\mathbf{p}$ çevresindeki $\rho$ yarıçaplı çemberdir. Çember, $\mathbf{n}$'nin ucundan bakıldığında saat yönünün tersine dolanır. Yani $\mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p})$, $\mathbf{n}$ ekseni etrafında birim alan başına dolaşımdır ve çark, ekseni $\operatorname{curl} \mathbf{F}(\mathbf{p})$ boyunca gösterdiğinde en hızlı döner. $U$ üzerinde $\operatorname{curl} \mathbf{F} = \mathbf{0}$ olan bir alan [dönümsüz]{.idx}dür.

@fig:sg-curl-paddle, ikisi de $z$ ekseni etrafında akan iki alanı karşılaştırıyor. Akış çizgileri rotasyoneli göstermez. (b) panelindeki girdap alanı çemberler boyunca akar ama çarkı döndürmez.

::: figure fig:sg-curl-paddle {fig=n2-curl-paddle width=0.95}
$z$ ekseni etrafında çemberler boyunca akan iki alan, yukarıdan görünüşle ve $(1, 0, 0)$ noktasında bir kanatlı çarkla. (a) $(-y, x, 0)$ katı dönmesinin rotasyoneli $(0, 0, 2)$'dir ve çark, eğri okun gösterdiği gibi saat yönünün tersine döner. (b) $(-y, x, 0)/(x^2 + y^2)$ girdabı eksene yakın yerde daha hızlıdır ve eksenin dışında rotasyoneli $\mathbf{0}$'dır. Akışkan iç kanatta dış kanattakinden daha hızlı hareket eder, ama akış çizgileri de eksen etrafında bükülür ve iki etki birbirini yok eder: çark dönmez.
:::

## Diverjans, kaynakların yoğunluğu olarak

Diverjans, bir noktanın çevresindeki küçük bir bölgeden ne kadar akışkanın çıktığını ölçer. $Q_h$, merkezi $\mathbf{p}$ olan ve kenarı $h$ olan küp olsun. @sec:sg-gauss-box kısmında şunu ispatlarız:
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^3} \iint_{\partial Q_h} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-div-limit}
burada $\partial Q_h$ üzerinde dış normal alınır. Yani diverjans, birim hacim başına dışarı çıkan akıdır. $\operatorname{div} \mathbf{F} > 0$ olan yerde alanın bir kaynağı, $\operatorname{div} \mathbf{F} < 0$ olan yerde bir kuyusu vardır ve $U$ üzerinde $\operatorname{div} \mathbf{F} = 0$ olan bir alan [diverjanssız]{.idx}dır. @fig:sg-divergence-source üç durumu gösteriyor.

::: figure fig:sg-divergence-source {fig=n2-divergence-source width=0.95}
$xy$-düzleminde üç alan ve $(0.5, 0.5)$ noktası çevresinde küçük bir kare. (a) $(x, y, 0)$ alanının diverjansı 2'dir: kareden çıkan akışkan, ona girenden fazladır. (b) $(-x, -y, 0)$ alanının diverjansı $-2$'dir. (c) $(-y, x, 0)$ dönmesinin diverjansı 0'dır: akışkan kareye iki kenardan girer ve diğer iki kenardan aynı hızla çıkar.
:::

@ex:sg-radial içindeki ters kare alanı diverjanssızdır, ama orijin çevresindeki her küreden dışarı akısı @ex:surf-inverse-square örneği gereğince $4\pi$'dir. Bunda bir çelişki yoktur. Vektör alanı orijinde tanımlı değildir ve bütün akının kaynağı oradadır. Buna @sec:sg-applications kısmında döneceğiz.

::: check chk:sg-curl-div
1. $\mathbf{F} = (yz, \ xz, \ xy)$ ve $\mathbf{G} = (x^2, \ -2xy, \ z)$ alanlarının rotasyonelini ve diverjansını hesaplayın.
2. $f$ $C^1$ sınıfından olmak üzere $\mathbf{F} = (0, 0, f(x, y))$ olsun. $\operatorname{curl} \mathbf{F} = (f_y, -f_x, 0)$ olduğunu ve bu vektörün $\nabla f$'ye ortogonal olduğunu gösterin.
:::
