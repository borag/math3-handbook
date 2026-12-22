---
title: Çözümler
source: content/G4-manifolds/11-frobenius/solutions.md
source_hash: "f82c72b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:frb-plane-fields
1. @eq:frb-kernel-frame gereğince $\partial/\partial x$ ve $\partial/\partial y + x \, \partial/\partial z$.
2. $(dz - y \, dx)(\partial/\partial z) = 1$. Düşey bir $c \, \partial/\partial z$ vektörü $c$ verir, bu yüzden düzlemde yalnızca sıfır vektörü bulunur.
3. @prop:vbd-ts3-trivial gereğince $q$, $X_1(q)$, $X_2(q)$, $X_3(q)$ ortonormaldir.
:::

::: answer chk:frb-involutive
1. Hayır. $[\partial/\partial x, \partial/\partial y + x \, \partial/\partial z] = \partial/\partial z$ ve $a \, \partial/\partial x + b(\partial/\partial y + x \, \partial/\partial z)$ biçimindeki bir bileşim hiçbir $a$, $b$ için $\partial/\partial z$'ye eşit olmaz.
2. $d\theta = -dx \wedge dy$, bu yüzden $\theta \wedge d\theta = -dz \wedge dx \wedge dy = -dx \wedge dy \wedge dz$ olur ve bu bir kontak formdur.
3. $d\theta = df \wedge dz$, bu yüzden $\theta \wedge d\theta = f \, dz \wedge df \wedge dz = 0$. Hesaplamadan: $\ker\theta = \ker dz$, yani yatay düzlemlerdir ve bunlar integrallenebilirdir.
:::

::: answer chk:frb-frobenius
1. $w = z - x^2$ için $dw = dz - 2x \, dx$. $(x, y, w)$ haritasında düzlemler $\ker dw$'dur ve $\partial/\partial x$ ile $\partial/\partial y$ tarafından gerilir.
2. $x > 0$ olduğundan $X$ ve $Y$, $\partial/\partial x$ ve $\partial/\partial y$ ile aynı düzlemleri gerer. Bunlar $\ker dz$'dir ve involütiftir. Ama $[X, Y] = \partial/\partial y \ne 0$, oysa koordinat alanları değişmelidir. $\partial/\partial x$, $\partial/\partial y$ çatısı değişmelidir.
3. İki alan da doğrusaldır: $X_1 = I\mathbf{x}$ ve $X_2 = J\mathbf{x}$, burada $J$ dik açılı dönmedir. Bu yüzden $[X_1, X_2] = (JI - IJ)\mathbf{x} = 0$. İspattaki $\psi(t_1, t_2) = e^{t_1}(\cos t_2, \sin t_2)$ dönüşümü, $x^1 = \log r$ ve $x^2$ kutupsal açı olan haritayı verir.
:::

::: answer chk:frb-foliations
1. $c \ne 0$ için $z = c$ düzlemleri ve orijini çıkarılmış $z = 0$ düzlemi. Bu sonuncu bağlantılıdır.
2. $\alpha = 1/2$ ile @prop:vff-kronecker, $4\pi$ periyodunu verir. Yaprak $u$ yönünde iki kez, $v$ yönünde bir kez dolanır.
3. $r = 1$ üzerinde $\theta = -2(x \, dx + y \, dy)$. Birinci alan üzerinde $-2(-xy + yx) = 0$, $\partial/\partial z$ üzerinde $0$ verir.
:::

::: answer chk:frb-pde
1. Hayır. $f = u$ ve $g = x$ ile @eq:frb-compatibility eşitliğinin iki tarafı $x$ ve $1$ olur.
2. $u(p) = \int_0^1 \omega_{tp}(p) \, dt = \int_0^1 (2t x^2 + 2t y^2) \, dt = x^2 + y^2$.
3. $x$ ekseni boyunca $u' = u$ denklemi $u(x, 0) = 2e^x$ verir. $y$ boyunca $u' = 0$ denklemi bunu korur, bu yüzden $u = 2e^x$ olur ve her iki denklemi de sağlar.
:::

::: answer chk:frb-holonomy
1. Dört akış $(x + t, y, z + yt)$, $(x + t, y + t, z + yt)$, $(x, y + t, z - t^2)$ ve $(x, y, z - t^2)$ verir. Boşluk tam da $(0, 0, -t^2) = t^2 [X, Y]$ olur.
2. Yükseklik $\oint y \, dx = \int_0^{2\pi} \sin s \, (-\sin s) \, ds = -\pi$ kadar değişir, bu yüzden eğri $(1, 0, -\pi)$ noktasında biter.
3. $E = [V, S] = (\sin\varphi, -\cos\varphi, 0)$ ile: $[S, E] = \partial E / \partial\varphi = (\cos\varphi, \sin\varphi, 0) = V$. $[V, E] = DE \, V - DV \, E$ ifadesinde iki terim de $0$'dır: $E$ ve $V$ yalnızca $\varphi$'ye bağlıdır ve hiçbirinin $\partial/\partial\varphi$ yönünde bileşeni yoktur. Yani $[V, [V, S]] = 0$.
:::

## Alıştırmalar

::: solution exr:frb-contact-forms
Birincisi için $d\theta = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$ ve $\theta \wedge d\theta = -2 \, dx \wedge dy \wedge dz$. İkincisi için $d\theta = -dx \wedge dy$ ve $\theta \wedge d\theta = -dx \wedge dy \wedge dz$. İkisi de kontak formdur. Kutupsal koordinatlarda $x \, dy - y \, dx = r^2 \, d\varphi$ olur ve $z$ ekseni etrafında bir dönme $\varphi$'ye sabit bir sayı ekler, $r$ ve $z$'yi korur. Dolayısıyla ikinci formu korur.
:::

::: solution exr:frb-sphere-rank
$\mathcal{D} = \ker(x_1 dx_1 + \dots + x_n dx_n)$ distribüsyonunun rankı $n - 1$'dir. $x_n \ne 0$ olan yerde @eq:frb-kernel-frame, $i < n$ için $\partial/\partial x_i - (x_i / x_n) \, \partial/\partial x_n$ çatısını verir.
:::

::: solution exr:frb-which-involutive
$\ker dz$ involütiftir ve integral yüzeyleri $z = c$ yüzeyleridir. $dz + x \, dx = d(z + x^2/2)$ olduğundan ikincisi involütiftir ve integral yüzeyleri $z + x^2/2 = c$ yüzeyleridir. $\theta = dz + x \, dy$ için $d\theta = dx \wedge dy$ ve $\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$, bu yüzden involütif değildir.
:::

::: solution exr:frb-graph-frame
1. $X$ ve $Y$, grafiğin $x$ ve $y$ yönündeki teğet vektörleridir ve bağımsızdırlar. Sabit olmayan tek bileşenler $\partial/\partial z$ yönündedir, bu yüzden $[X, Y] = (X h_y - Y h_x) \, \partial/\partial z = (h_{yx} - h_{xy}) \, \partial/\partial z = 0$.
2. Küreler integral manifoldlarıdır, bu yüzden düzlemler @thm:frb-integrable-involutive gereğince involütiftir. Dolayısıyla onların içindeki herhangi iki alanın parantezi yine onların içindedir. Burada parantez, $0$ olmasa da, @eq:vff-rotation-brackets gereğince $[L_x, L_y] = -L_z$ olur.
:::

::: solution exr:frb-radial-planes
1. Düzlemler $\theta = x \, dx + y \, dy + z \, dz = d(r^2/2)$ olmak üzere $\ker\theta$'dır. Bu durumda $d\theta = 0$, yani $\theta \wedge d\theta = 0$.
2. Düzlemler $\theta = -y \, dx + x \, dy + dz$ olmak üzere $\ker\theta$'dır. Bu durumda $d\theta = 2 \, dx \wedge dy$ ve $\theta \wedge d\theta = 2 \, dx \wedge dy \wedge dz \ne 0$. İnvolütif değildirler; bir kontak yapı oluştururlar.
:::

::: solution exr:frb-steering
$\sigma = 1/\cos^2\psi$ alın. $S$ sabit olduğundan $[V, S] = -\partial V / \partial\psi = -(\sigma / \ell) \, \partial/\partial\varphi$. Buna $E$ deyin. $E$ yalnızca $\psi$'ye bağlıdır ve $V$'nin $\partial/\partial\psi$ yönünde bileşeni yoktur, bu yüzden $DE \, V = 0$ ve
$$ [V, E] = -DV \, E = \frac{\sigma}{\ell} \frac{\partial V}{\partial \varphi} = \frac{\sigma}{\ell} \Big( -\sin\varphi \, \frac{\partial}{\partial x} + \cos\varphi \, \frac{\partial}{\partial y} \Big) . $$
$S$, $\psi$ yönünü, $E$ ise $\varphi$ yönünü verir. $V$ ve $[V, E]$ alanlarının $x$, $y$ yönündeki kısımlarının determinantı $\sigma / \ell \ne 0$'dır. Yani dört alan teğet uzayı gerer. @thm:frb-chow gereğince araba her konfigürasyona ulaşır, yani park edebilir.
:::

::: solution exr:frb-compat-exp
$f = g = u$ ile @eq:frb-compatibility eşitliğinin iki tarafı da $u$ olur. $x$ boyunca $u(x, 0) = c e^x$, $y$ boyunca $u = c e^{x + y}$. $g = 2u$ için iki taraf da $2u$ olur, yani uyumludur ve $u = c e^{x + 2y}$.
:::

::: solution exr:frb-rank-two
1. $X_1, X_2$ çatısını alın ve $X_1$'i düzleştirin. Bu durumda $Y = X_2 - (X_2 y^1) X_1$ vektörünün $\partial/\partial y^1$ yönünde bileşeni yoktur ve $Y$ ile $X_1$ bağımsız olduğundan $(a, b) \ne 0$.
2. $[\partial/\partial y^1, Y] = a_1 \, \partial/\partial y^2 + b_1 \, \partial/\partial y^3$, alt indis $1$ ile $\partial/\partial y^1$ türevi gösterilir. Bu vektör $\mathcal{D}$ içindedir ve $\partial/\partial y^1$ yönünde bileşeni yoktur, bu yüzden $\lambda Y$'dir. O zaman $(a, b)_1 = \lambda (a, b)$ ve $\Lambda = \int_0^{y^1} \lambda$ ile $(a, b)(y^1, u) = e^{\Lambda}(a, b)(0, u)$. Doğru değişmez.
3. @thm:vff-flow-box gereğince düzlemin, $a(0, u) \, \partial/\partial y^2 + b(0, u) \, \partial/\partial y^3 = \partial/\partial z^2$ olacak şekilde $(z^2, z^3)$ koordinatları vardır. $(y^1, z^2, z^3)$ haritasında düzlemler $\partial/\partial y^1$ ve $Y$ ile gerilir, $Y$ ise $\partial/\partial z^2$'nin bir katıdır. Harita düzdür.
:::

::: solution exr:frb-two-forms
$\mathcal{D}$ içindeki $X$, $Y$ için @eq:dfm-invariant-formula, $d\theta^a(X, Y) = -\theta^a([X, Y])$ verir. Dolayısıyla $\mathcal{D}$ ancak ve ancak her $p$ için her $d\theta^a$, $\mathcal{D}_p$ üzerinde sıfır ise involütiftir. Dual tabanında $e^{n-1} = \theta^1_p$ ve $e^n = \theta^2_p$ olan bir $T_pM$ tabanı alın. $d\theta^a_p = \sum_{i < j < n-1} c^a_{ij} \, e^i \wedge e^j + \rho^a$ yazın; burada $\rho^a$'nın her terimi $e^{n-1}$ ya da $e^n$ içerir. O zaman $d\theta^a$, $\mathcal{D}_p$ üzerinde ancak ve ancak bütün $c^a_{ij} = 0$ ise sıfırdır. Ayrıca $d\theta^a \wedge \theta^1 \wedge \theta^2 = \sum c^a_{ij} \, e^i \wedge e^j \wedge e^{n-1} \wedge e^n$, çünkü $\rho^a$'nın her terimi çarpımda yok olur. $i < j < n - 1$ için $e^i \wedge e^j \wedge e^{n-1} \wedge e^n$ biçimindeki $4$-kovektörler bağımsızdır, bu yüzden bu toplam ancak ve ancak bütün $c^a_{ij} = 0$ ise $0$'dır. Yani alıştırmanın iki koşulu aynı şeyi söyler. Koşul sağlandığında $d\theta^a = \rho^a = \beta^a_1 \wedge \theta^1 + \beta^a_2 \wedge \theta^2$ olur ve bu da @eq:frb-differential-ideal eşitliğidir.
:::

::: solution exr:frb-leaf-space
1. $\alpha = a/b$ en sade biçimde olsun. $h(u, v) = bv - au$ fonksiyonu $2\pi$ modülünde tanımlıdır ve yapraklar üzerinde sabittir. $a$ ile $b$ ortak çarpan içermediğinden her seviye kümesi tek bir kapalı eğridir, yani tek bir yapraktır. İndüklenen $T^2/\mathcal{D} \to S^1$ dönüşümü sürekli bir birebir örten dönüşümdür. $h$ bir batırma, dolayısıyla açık bir dönüşüm olduğundan indüklenen dönüşüm de açıktır. Demek ki indüklenen dönüşüm bir homeomorfizmadır.
2. $U \subseteq T^2/\mathcal{D}$ açık ve boş olmayan bir küme olsun. Ters görüntüsü açık, boş olmayan ve yaprakların birleşimidir. Tümleyeni $C$ kapalıdır ve yaprakların birleşimidir. $C$ boş olmasaydı bir yaprak içerirdi, bu yaprak yoğun olduğundan $C = T^2$ ve $U$ boş olurdu. Yani $C = \emptyset$ ve $U$ bütün uzaydır.
3. Böyle bir fonksiyon süreklidir ve yoğun bir yaprak üzerinde sabittir, bu yüzden sabittir.
:::

::: solution exr:frb-frobenius1877
1. $d\theta = dg \wedge dh$, bu yüzden $\theta \wedge d\theta = g \, dh \wedge dg \wedge dh = 0$.
2. @prop:frb-form-criterion ve @thm:frb-frobenius gereğince $\ker\theta = \ker dx^n$ olan düz bir harita vardır. Çekirdekleri aynı olan iki $1$-form, sıfırı olmayan bir çarpanla birbirinden ayrılır, bu yüzden $\theta = g \, dx^n$.
3. $\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$, bu yüzden madde 1, $g \, dh$ biçimini dışlar. $h_1 = z$, $h_2 = y$, $h_3 = x$ ile form $dh_1 - h_2 \, dh_3$ olur. Frobenius genel olarak, gereken fonksiyon sayısının $\theta$ ve $d\theta$'nın noktasal bir değişmezi, yani sınıfı olduğunu ispatladı.
:::

::: solution exr:frb-deahna1840
1. $d\theta = (c_y - b_z) \, dy \wedge dz + (a_z - c_x) \, dz \wedge dx + (b_x - a_y) \, dx \wedge dy$ ve $\theta \wedge d\theta = \big( a(c_y - b_z) + b(a_z - c_x) + c(b_x - a_y) \big) \, dx \wedge dy \wedge dz$. Katsayı $F \cdot \operatorname{curl} F$'dir.
2. $\operatorname{curl} F = (3x - 2x, \, y - 3y, \, 2z - z) = (x, -2y, z)$ ve $F \cdot \operatorname{curl} F = xyz - 4xyz + 3xyz = 0$. $\mu = 1/(xyz)$ ile $\mu\theta = dx/x + 2 \, dy/y + 3 \, dz/z = d \log\lvert x y^2 z^3 \rvert$. İntegral yüzeyleri, $x y^2 z^3 = c$ yüzeylerinin parçalarıdır.
3. @exr:frb-frobenius1877 gereğince her noktanın yakınında $\theta = g \, dh$ olur ve $\mu = 1/g$ ile $\mu\theta = dh$ tam form olur.
:::

::: solution exr:frb-reeb1952
1. $c$ sabitli yaprak, açık diskin $(x, y) \mapsto \big( x, y, 1/(1 - r^2) + c \bmod 1 \big)$ dönüşümü altındaki görüntüsüdür. Bu dönüşüm birebir bir daldırmadır, çünkü bir grafiğin ardından gelen $\mathbb{R} \to S^1$ örtüsüdür ve bu örtü grafik üzerinde birebirdir. Herhangi bir ışın boyunca $r \to 1$ iken yükseklik, $1$ modülünde her değeri sonsuz kez alır, bu yüzden sınır simidinin her noktası yaprağın noktalarının limitidir.
2. $(x_0, 0, 0)$ noktasından geçen yaprakta $c = -1/(1 - x_0^2)$. Yaprak yayı bir sonraki kez $1/(1 - x_1^2) = 1/(1 - x_0^2) + 1$ olduğu yerde keser, yani $x_1 = 1/\sqrt{2 - x_0^2}$. $(1 - x_0^2)^2 > 0$ olduğundan $x_1 > x_0$ ve dönüşler $1$'e artarak yaklaşır: yaprak simide doğru spiral çizer.
3. Simidin temel grubu $\mathbb{Z}^2$'dir ve sonsuzdur, bu yüzden teorem uygulanmaz. Gerçekten de yakındaki yapraklar düzlemlerdir ve kompakt değildir.
:::

::: solution exr:frb-chow1939
1. $t \mapsto (ta, tb)$ doğru parçası boyunca yükseklik $\int_0^1 tb \cdot a \, dt = ab/2$ kadar artar. $(a, b)$ noktasında, $(a, b)$'den geçen $\rho$ yarıçaplı bir çember ekleyin. Saat yönünde yüksekliği $+\pi\rho^2$, saat yönünün tersine $-\pi\rho^2$ kadar değiştirir. Yönü ve $\pi\rho^2 = \lvert c - ab/2 \rvert$ olacak şekilde $\rho$'yu seçin.
2. $\gamma$, $\gamma(0) = p$ olan ve $\mathcal{D}$'ye teğet bir eğri olsun. $T$, $\gamma(t)$'nin $p$'den geçen $L$ yaprağında olduğu $t$ değerlerinin kümesi olsun. $\gamma(t)$ noktasındaki düz haritada, $\gamma$'nın son $n - k$ koordinatının türevi $0$ olduğundan $\gamma$, $t$'ye yakın zamanlarda tek bir dilimde kalır. Bu dilim bağlantılı bir integral manifoldudur. $L$ ile kesişirse $L$'nin içindedir. Yani $T$ hem açık hem kapalıdır ve $T$ bütün aralıktır.
3. $x > 0$ için $\phi(x) = e^{-1/x}$ ve $x \le 0$ için $\phi(x) = 0$ olsun ve $\partial/\partial x$ ile $\partial/\partial y + \phi \, \partial/\partial z$'nin gerdiği düzlemleri alın. Parantez $\phi' \, \partial/\partial z$'dir. $x > 0$ için çatı ve parantez teğet uzayı gerer. $x < 0$ için düzlemler yataydır ve bütün parantezler onların içindedir.
:::

::: solution exr:frb-compute-surface
1. Her parçada $200$ adımla iki sıra, $0.25$ adımlı ızgarada $e^{ab}$ ile yaklaşık $10^{-11}$ içinde uyuşur. Adım sayısı iki katına çıktığında hata, yuvarlama baskın olana kadar, dördüncü mertebeden bir yöntemde olduğu gibi yaklaşık $16$'da birine düşer.
2. `SolveXY` $0$, `SolveYX` $ab$ verir; yuvarlama hatası farkıyla bu değerler kesindir, çünkü eğimler zamanın düşük dereceli polinomlarıdır. Fark $-ab$ ve $0$ noktasındaki kusur $1$'dir.
3. Önce $x$ boyunca $u(a, 0) = u_0 e^a$ ve sonra $u(a, b) = u_0 e^a + ab$. Önce $y$ boyunca $u(0, b) = u_0$ ve sonra $u(a, b) = u_0 e^a$. Fark $ab$'dir. Kusur $x - 1$'dir ve $0$'da $-1$'dir, bu yüzden fark, $-ab$ çarpı kusurdur.
:::

::: solution exr:frb-lean
```lean
open VectorField

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  exact leibniz_identity_lieBracket (by rw [minSmoothness_of_isRCLikeNormedField]) hU hV hW
```
Lemma, alanların $n$ pürüzsüzlüğünün en az `minSmoothness ℝ 2` olmasını ister. $\mathbb{R}$ gibi bir cisim üzerinde bu, `minSmoothness_of_isRCLikeNormedField` gereğince $2$'dir ve $2 \le 2$ hedefi kapanır. Lemma, @eq:vff-bracket-coordinates eşitliğindeki $[V, W] = DW \, V - DV \, W$ kuralını kullanır. Dosya Mathlib ile kontrol edildi.
:::
