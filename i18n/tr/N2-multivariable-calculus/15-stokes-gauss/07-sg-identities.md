---
title: Gradyan, rotasyonel ve diverjans
source: content/N2-multivariable-calculus/15-stokes-gauss/07-sg-identities.md
source_hash: "0593d86d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Vektör analizinin üç operatörü bir zincir oluşturur. Gradyan bir fonksiyonu bir vektör alanına götürür, rotasyonel bir vektör alanını bir vektör alanına götürür, diverjans ise bir vektör alanını bir fonksiyona götürür:
$$ \text{fonksiyonlar} \xrightarrow{\ \nabla \ } \text{vektör alanları} \xrightarrow{\ \operatorname{curl} \ } \text{vektör alanları} \xrightarrow{\ \operatorname{div} \ } \text{fonksiyonlar} . $$
Art arda iki adım her zaman 0 verir; @fig:sg-vector-identities içindeki resim bunu gösteriyor.

::: figure fig:sg-vector-identities {fig=n2-vector-identities width=0.95}
$\mathbb{R}^3$ içinde gradyan, rotasyonel ve diverjans zinciri. Her ok bir operatördür. Zincirin altındaki iki eğri ok, 0 olan $\operatorname{curl} \nabla$ ve $\operatorname{div} \operatorname{curl}$ bileşkelerini gösterir. Zincirin üstünde her adıma ait teoremler vardır: eğriler için gradyan teoremi, yüzeyler için Stokes teoremi ve cisimler için Gauss teoremi.
:::

::: proposition prop:curl-grad-zero (Bir gradyanın rotasyoneli sıfırdır)
$f$, $U \subseteq \mathbb{R}^3$ açık kümesi üzerinde $C^2$ sınıfından olsun. O zaman $U$ üzerinde $\operatorname{curl} \nabla f = \mathbf{0}$ olur.
:::

::: proof
$\nabla f = (f_x, f_y, f_z)$ olduğundan rotasyonelin ilk koordinatı $\partial_y f_z - \partial_z f_y = f_{zy} - f_{yz}$ olur. Bu, Schwarz teoremi (@thm:schwarz) gereğince 0'dır. Diğer iki koordinat, harflerin devirli olarak kaydırılmasıyla aynı biçimde bulunur.
:::

::: lean prop:curl-grad-zero
:::

::: proposition prop:div-curl-zero (Bir rotasyonelin diverjansı sıfırdır)
$\mathbf{F} = (P, Q, R)$, $U \subseteq \mathbb{R}^3$ açık kümesi üzerinde $C^2$ sınıfından olsun. O zaman $U$ üzerinde $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ olur.
:::

::: proof
@eq:sg-curl gereğince
$$ \operatorname{div} \operatorname{curl} \mathbf{F} = (R_{yx} - Q_{zx}) + (P_{zy} - R_{xy}) + (Q_{xz} - P_{yz}) . $$
Schwarz teoremi gereğince altı terim ikişer ikişer birbirini götürür.
:::

::: lean prop:div-curl-zero
:::

Bu iki özdeşlik integral teoremleriyle uyum içindedir. $\mathbf{F} = \nabla f$ ise $\mathbf{F}$'nin her kapalı eğri boyunca dolaşımı, gradyan teoremi (@thm:gradient-theorem) gereğince 0'dır. O zaman Stokes teoremi, $\operatorname{curl} \mathbf{F}$'nin her küçük diskten geçen akısının 0 olduğunu söyler ve @prop:sg-curl-circulation gereğince $\operatorname{curl} \mathbf{F} = \mathbf{0}$ bulunur. Aynı biçimde @eq:sg-closed-curl, bir rotasyonelin her kapalı yüzeyden dışarı akısının 0 olduğunu söyler, sonra @eq:sg-div-limit ile $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ elde edilir.

## Karşıt sorular

Rotasyoneli sıfır olan her alan bir gradyan mıdır? Diverjansı sıfır olan her alan bir rotasyonel midir? Dışbükey bir kümede iki cevap da evettir. Rotasyonel için cevabı Bölüm 12'deki @thm:poincare-lemma verir: dışbükey bir küme gibi yıldız biçimli bir açık küme üzerinde $\operatorname{curl} \mathbf{F} = \mathbf{0}$ olan $C^1$ sınıfından bir alan bir gradyandır. Diverjans için bunu bir kutu üzerinde ispatlarız. $\operatorname{curl} \mathbf{A} = \mathbf{G}$ olan bir $\mathbf{A}$ alanına, $\mathbf{G}$'nin **vektör potansiyeli** (vector potential) denir.

::: proposition prop:sg-vector-potential (Bir kutu üzerinde vektör potansiyeli) {lean="none: the proof needs differentiation under the integral sign in each coordinate, and it is long"}
$U$ açık bir kutu olsun, $\mathbf{G} = (G_1, G_2, G_3)$, $U$ üzerinde $C^2$ sınıfından ve $\operatorname{div} \mathbf{G} = 0$ olsun, $(x_0, y_0, z_0)$ da $U$'nun bir noktası olsun. $\mathbf{A} = (A_1, A_2, 0)$ alanını şöyle tanımlayın:
$$ A_1 = \int_{z_0}^{z} G_2(x, y, t) \, dt - \int_{y_0}^{y} G_3(x, s, z_0) \, ds , \qquad A_2 = -\int_{z_0}^{z} G_1(x, y, t) \, dt . $$
O zaman $U$ üzerinde $\operatorname{curl} \mathbf{A} = \mathbf{G}$ olur.
:::

::: proof
$(A_1, A_2, 0)$ alanının rotasyoneli $(-\partial_z A_2, \ \partial_z A_1, \ \partial_x A_2 - \partial_y A_1)$ olur. Analizin temel teoremi gereğince $-\partial_z A_2 = G_1$ ve $\partial_z A_1 = G_2$ bulunur, çünkü $A_1$'in ikinci terimi $z$'ye bağlı değildir. Üçüncü koordinat için @lem:tech-differentiate-under gereğince integral işareti altında türev alırız; $\mathbf{G}$ $C^2$ sınıfından olduğu için bu lemma uygulanabilir:
$$ \partial_x A_2 - \partial_y A_1 = -\int_{z_0}^{z} \big( \partial_x G_1 + \partial_y G_2 \big)(x, y, t) \, dt + G_3(x, y, z_0) . $$
$\operatorname{div} \mathbf{G} = 0$ olduğundan integrand $-\partial_t G_3(x, y, t)$ olur. Bu yüzden integral $G_3(x, y, z) - G_3(x, y, z_0)$ olur ve üçüncü koordinat $G_3(x, y, z)$ olur.
:::

Bir vektör potansiyeli tek değildir. $\operatorname{curl} \mathbf{A} = \mathbf{G}$ ise, @prop:curl-grad-zero gereğince $C^2$ sınıfından her $f$ için $\operatorname{curl}(\mathbf{A} + \nabla f) = \mathbf{G}$ de olur.

::: example ex:sg-potential-rotation (Sabit bir alan için potansiyel)
$\mathbf{G} = (0, 0, 1)$ ve $(x_0, y_0, z_0) = \mathbf{0}$ olsun. Formül $A_1 = -y$ ve $A_2 = 0$ verir. Yani $\mathbf{A} = (-y, 0, 0)$ olur ve gerçekten $\operatorname{curl} \mathbf{A} = (0, 0, 0 - (-1)) = (0, 0, 1)$ bulunur. @ex:sg-rotation örneğindeki $\frac{1}{2}(-y, x, 0)$ dönmesi başka bir potansiyeldir. İkisi arasındaki fark $\frac{1}{2}(y, x, 0) = \nabla(\frac{1}{2} x y)$ olur.
:::

Delikli kümelerde cevaplar hayır olabilir. $z$ ekseni çevresindeki açı alanının rotasyoneli, eksen çıkarılmış uzayda $\mathbf{0}$'dır, ama birim çember boyunca dolaşımı $2\pi$'dir. Bu yüzden orada bir gradyan değildir. Ters kare alanı $\mathbf{E}$'nin diverjansı $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde 0'dır. Orada bir rotasyonel olsaydı, birim küreden dışarı akısı @eq:sg-closed-curl gereğince 0 olurdu. Akı $4\pi$'dir, dolayısıyla $\mathbf{E}$, $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde bir rotasyonel değildir. Bir kümenin delikleri, bu soruların hangilerinin cevabının evet olacağını belirler. Bu düşünce G4 cildindeki de Rham kohomolojisine götürür.

## Laplace operatörü ve başka kurallar

$\operatorname{div} \nabla$ bileşkesi 0 değildir: bu, $\Delta f = f_{xx} + f_{yy} + f_{zz}$ ile verilen Laplace operatörüdür. Gauss teoremiyle birlikte bir gradyanın akısını verir:
$$ \iint_{\partial E} \nabla f \cdot \mathbf{n} \, dS = \iiint_E \Delta f \, dV . $$ {#eq:sg-laplacian-flux}
Soldaki $\nabla f \cdot \mathbf{n}$ integrandı, $f$'nin dış normal yönündeki türevidir. Yani $f$ harmonik ise, $f$'nin her küreden dışarı ortalama eğimi 0'dır. @exr:sg-green-identities alıştırmasında Green özdeşliklerini bu formülden türeteceksiniz.

Operatörler ayrıca, kısmi türevler için çarpım kuralından çıkan çarpım kurallarına uyar (@exr:sg-product-rules):
$$ \operatorname{div}(f \mathbf{F}) = \nabla f \cdot \mathbf{F} + f \operatorname{div} \mathbf{F} , \qquad \operatorname{curl}(f \mathbf{F}) = \nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F} . $$ {#eq:sg-product-rules}

::: check chk:sg-identities
1. @prop:div-curl-zero ifadesini $\mathbf{F} = (x^2 y, \ y z^2, \ x z)$ için iki operatörü de hesaplayarak doğrulayın.
2. @prop:sg-vector-potential içindeki formülü kullanarak $(x_0, y_0, z_0) = \mathbf{0}$ için $\mathbf{G} = (y, z, x)$ alanının bir vektör potansiyelini bulun. Önce $\operatorname{div} \mathbf{G} = 0$ olduğunu kontrol edin.
:::
