---
title: Çözümler
source: content/G3-curves-and-surfaces/04-first-fundamental-form/solutions.md
source_hash: "32cff5c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ffm-definition
1. $\mathbf{x}_u = (1, 0, h_u)$ ve $\mathbf{x}_v = (0, 1, h_v)$ olduğundan $E = 1 + h_u^2$, $F = h_u h_v$ ve $G = 1 + h_v^2$ bulunur.
2. $\mathbf{x}_r = (\cos\theta, \sin\theta, 1)$ ve $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$ olduğundan $E = 2$, $F = 0$ ve $G = r^2$ bulunur. Bu, profili $(r, r)$ olan ve parametreleri diğer sırayla alınan @prop:ffm-revolution durumudur.
:::

::: answer chk:ffm-lengths-angles
1. $v = v_0$ paraleli $u$ yönünde $\sqrt{E} = A + R\cos v_0$ hızına sahiptir, bu yüzden uzunluğu $2\pi(A + R\cos v_0)$ olur. Meridyenin hızı $\sqrt{G} = R$ olduğundan uzunluğu $2\pi R$ olur.
2. $\theta = \varphi$ eğrisinin hız vektörü $\mathbf{x}_\theta + \mathbf{x}_\varphi$ olur. Ekvatorda $E = G = 1$ ve $F = 0$ olduğundan @eq:ffm-angle gereğince eğri, hız vektörü $\mathbf{x}_\theta$ olan ekvatoru $\cos\vartheta = 1/\sqrt2$ olan açıyla, yani $45^\circ$ ile keser.
:::

::: answer chk:ffm-area
1. $\mathbf{x}_u = (1, 0, v)$ ve $\mathbf{x}_v = (0, 1, u)$ için $EG - F^2 = (1 + v^2)(1 + u^2) - u^2v^2 = 1 + u^2 + v^2$ olur. Alan $\int_0^1\!\int_0^1 \sqrt{1 + u^2 + v^2}\,du\,dv$ değeridir. İntegrand bir nokta dışında $1$'den büyüktür, bu yüzden alan $1$'den büyüktür.
2. @ex:ffm-cap gereğince bandın alanı $2\pi(\sin 30^\circ + \sin 30^\circ) = 2\pi$ olur, bu da $4\pi$'nin yarısıdır.
:::

::: answer chk:ffm-isometries
1. Evet. Dönüşüm, matrisi ortogonal olan doğrusal bir dönüşümün kısıtlamasıdır, bu yüzden diferansiyeli iç çarpımları korur. Ayrıca dönüşüm kendi kendisinin tersidir.
2. $(0, 0, 0)$ noktasından $(2\pi, 0, 0)$ noktasına giden doğru parçası, silindirin kapalı olan $v = 0$ çemberinin üzerine gider. Uzunluğu $2\pi$'dir.
:::

::: answer chk:ffm-conformal
1. Diferansiyeli $2I$ olduğundan $\langle d\boldsymbol{\varphi}(\mathbf{w}_1), d\boldsymbol{\varphi}(\mathbf{w}_2) \rangle = 4\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$ olur ve dönüşüm $\lambda = 2$ ile konformdur. Alanları $4$ ile çarpar, bu yüzden alan koruyan değildir.
2. $\lambda = 1/\cos 45^\circ = \sqrt2$. Alanlar $\lambda^2 = 2$ ile çarpılır.
:::

::: answer chk:ffm-maps
1. $\operatorname{diag}(2, 1)$ matrisinin tekil değerleri $2$ ve $1$'dir. Gösterge, genişliği yüksekliğinin iki katı olan $x^2/4 + y^2 = 1$ elipsidir.
2. Tabloya göre paraleller boyunca $\sigma = 1/\cos 60^\circ = 2$, meridyenler boyunca $1$ olur. Alanlar $\sigma_1\sigma_2 = 2$ ile çarpılır.
:::

## Alıştırmalar

::: solution exr:ffm-ellipsoid
$\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$ ve $\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$ olur. Buradan şunlar bulunur:
$$ \begin{gathered} E = \cos^2 v\,(a^2\sin^2 u + b^2\cos^2 u) , \qquad F = (a^2 - b^2)\sin u\cos u\sin v\cos v , \\ G = \sin^2 v\,(a^2\cos^2 u + b^2\sin^2 u) + c^2\cos^2 v . \end{gathered} $$
$\sin u\cos u\sin v\cos v$ çarpanı haritanın bir açık kısmında hiç $0$ olmaz. Bu yüzden ancak ve ancak $a = b$ ise, yani elipsoit $z$ ekseni etrafında bir dönel yüzeyse, her yerde $F = 0$ olur.
:::

::: solution exr:ffm-loxodrome-length
Parametre olarak enlem alınırsa $\theta' = \tan\beta/\cos\varphi$ olur ve @eq:ffm-sphere gereğince hız $\sqrt{\cos^2\varphi\,\theta'^2 + 1} = \sqrt{\tan^2\beta + 1} = 1/\cos\beta$ olur. Bu yüzden uzunluk $(\varphi_1 - \varphi_0)/\cos\beta$ olur. Kutuptan kutba enlem, uzunluğu $\pi$ olan bir aralıkta değişir ve uzunluk $\pi/\cos 75^\circ \approx 12.14$ olur. Bu, kutuptan kutba bir meridyenin uzunluğunun yaklaşık $3.9$ katıdır. Kutuplarda $\psi(\varphi) \to \pm\infty$ olduğundan $\theta$ sınırlı değildir ve loksodrom her kutbun etrafında sonsuz kez döner.
:::

::: solution exr:ffm-band
@eq:ffm-sphere gereğince alan $\int_0^{2\pi}\!\int_{\varphi_0}^{\varphi_1} \cos\varphi\,d\varphi\,d\theta = 2\pi(\sin\varphi_1 - \sin\varphi_0)$ olur. Dönencelerin arasında bu değer $4\pi\sin 23.44^\circ$ olur, bu yüzden oran $\sin 23.44^\circ \approx 0.398$, yani yaklaşık beşte ikidir.
:::

::: solution exr:ffm-cone
1. $\mathbf{x}_r = (\sin\alpha\cos\theta, \sin\alpha\sin\theta, \cos\alpha)$ bir birim vektördür ve $\mathbf{x}_\theta = r\sin\alpha\,(-\sin\theta, \cos\theta, 0)$ ona ortogonaldir. Bu yüzden $E = 1$, $F = 0$ ve $G = r^2\sin^2\alpha$ olur.
2. $s = \sin\alpha$ olsun. O zaman $\bar{\mathbf{x}}_r = (\cos s\theta, \sin s\theta, 0)$ ve $\bar{\mathbf{x}}_\theta = rs\,(-\sin s\theta, \cos s\theta, 0)$ olur, dolayısıyla $\bar E = 1$, $\bar F = 0$ ve $\bar G = r^2 s^2$ bulunur. $U = (0, \infty) \times (\theta_0, \theta_0 + 2\pi)$ üzerinde iki dönüşüm de haritadır, çünkü $s < 1$ olması $\bar{\mathbf{x}}$'i birebir tutar. @thm:ffm-isometry-criterion gereğince $\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$, $\mathbf{x}(U)$ kümesini $\bar{\mathbf{x}}(U)$ üzerine götüren bir izometridir. $C$'nin her noktası böyle bir kümede bulunur.
3. Görüntü, düzlemin orijindeki açısı $2\pi\sin\alpha$ olan açık daire dilimidir. Bir ana doğrusu boyunca kesilen kâğıt koni, bu açıyla bir daire dilimi olarak düz yatar ve tepe noktasına olan uzaklık korunur.
:::

::: solution exr:ffm-meridians
1. $\varphi \mapsto \mathbf{x}(\theta_i, \varphi)$ meridyeninin hız vektörü $(-\sin\varphi\cos\theta_i, -\sin\varphi\sin\theta_i, \cos\varphi)$ olur ve $\varphi = \pi/2$ için $(-\cos\theta_i, -\sin\theta_i, 0)$ olur. Bunlar birim vektörlerdir ve iç çarpımları $\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2 = \cos(\theta_2 - \theta_1)$ olur, dolayısıyla açı $\theta_2 - \theta_1$ olur.
2. Kutup, haritanın görüntüsünde değildir. $\varphi = \pi/2$ için formül $E = 0$ ve $\mathbf{x}_\theta = \mathbf{0}$ verir, bu yüzden harita orada regüler değildir ve @eq:ffm-angle kullanılamaz.
3. $\mathbf{x}_\theta/\cos\varphi$ ve $\mathbf{x}_\varphi$ vektörleri teğet düzlemin ortonormal bir tabanıdır. Hız vektörü ikincisiyle $\beta$ açısı yapar, bu yüzden birincisiyle, yani paralelin yönüyle $\pi/2 - \beta$ açısı yapar.
:::

::: solution exr:ffm-revolution-area
1. @prop:ffm-revolution gereğince $EG - F^2 = f^2$ olur. Bu yüzden alan $\int_c^d\!\int_0^{2\pi} f(s)\,du\,ds = 2\pi\int_c^d f\,ds$ olur. $L = d - c$ ve $\bar f = \frac{1}{L}\int_c^d f\,ds$ alınırsa bu değer $2\pi\bar f L$ olur.
2. Simidin profili $f = A + R\cos(s/R)$, $0 \le s \le 2\pi R$ olur ve $L = 2\pi R$, $\bar f = A$ bulunur. Alanı $4\pi^2 AR$ olur. Kürede $[-\pi/2, \pi/2]$ üzerinde $f = \cos s$ olur ve $2\pi\int\cos s\,ds = 4\pi$ bulunur.
:::

::: solution exr:ffm-mercator-formulas
1. $e^{Y} = \tan(\pi/4 + \varphi/2)$ eşitliğinden $\varphi = 2\arctan e^{Y} - \pi/2$ bulunur. Yükseklikler $\psi(30^\circ) = 0.5493$, $\psi(60^\circ) = 1.3170$ ve $\psi(80^\circ) = 2.4362$ olur. $80^\circ$ paraleli, $30^\circ$ paralelinin dört katından fazla yüksektedir.
2. Alanlar $\lambda^2 = 1/\cos^2 72^\circ \approx 10.5$ ile çarpılır.
3. Görüntü, $(0, 0)$ noktasından $(\pi/2, \psi(60^\circ)) = (1.5708, 1.3170)$ noktasına giden doğrudur. Düşeyle yaptığı açı için $\tan\beta = 1.5708/1.3170 = 1.1927$ olur, yani $\beta \approx 50.0^\circ$. @exr:ffm-loxodrome-length gereğince yolun uzunluğu birim kürede $(\pi/3)/\cos\beta \approx 1.6299$ olur, bu da Dünya'da yaklaşık $10\,384$ km eder.
:::

::: solution exr:ffm-isometry-revolution
1. $\bar f'^2 + \bar g'^2 = c^2 f'^2 + 1 - c^2 f'^2 = 1$.
2. @prop:ffm-revolution gereğince $\mathbf{x}$ için $E = f^2$, $F = 0$, $G = 1$ ve $\bar{\mathbf{x}}$ için $\bar E = c^2 f^2$, $\bar F = 0$, $\bar G = 1$ olur. $\mathbf{y}(u, s) = \bar{\mathbf{x}}(u/c, s)$ dönüşümü için $\mathbf{y}_u = \bar{\mathbf{x}}_u/c$ ve $\mathbf{y}_s = \bar{\mathbf{x}}_s$ olur, dolayısıyla katsayıları $f^2$, $0$, $1$ olur. Genişliği $2\pi\min(1, c)$'den küçük bir $u$ şeridinde hem $\mathbf{x}$ hem $\mathbf{y}$ haritadır ve @thm:ffm-isometry-criterion uygulanır.
3. Burada $f = \cos s$ ve $\lvert f' \rvert = \lvert \sin s \rvert$ olur. $c = \frac12$ için koşul bütün $s \in (-\pi/2, \pi/2)$ değerlerinde sağlanır, bu yüzden kutupları çıkarılmış bütün küre, $\bar f = \frac12\cos s$ olan yüzeye yerel izometriktir. Profil uçlarda eksene bir açıyla ulaşır, çünkü $\bar f' \to \mp\frac12$ olur. Bu yüzden yüzey, her ucunda bir koni noktası olan iğ biçimindedir. Paralelleri yarı uzunluktadır ve küre onun etrafına iki kez sarılır. $c = 2$ için koşul $\lvert \sin s \rvert < \frac12$ olur, yani $\pm 30^\circ$ enlemleri arasındaki banttır. Yeni yüzeyde $\bar f = 2\cos s$ olur. Bu, profili kenarlarda yatay olan bir fıçıdır ve bant onun yarısını örter.
:::

::: solution exr:ffm-angle-linear
$\mathbf{e}_1 + \mathbf{e}_2$ ve $\mathbf{e}_1 - \mathbf{e}_2$ vektörleri ortogonaldir, bu yüzden $0 = \langle L\mathbf{e}_1 + L\mathbf{e}_2, L\mathbf{e}_1 - L\mathbf{e}_2 \rangle = \lVert L\mathbf{e}_1 \rVert^2 - \lVert L\mathbf{e}_2 \rVert^2$ olur. $\lambda = \lVert L\mathbf{e}_1 \rVert = \lVert L\mathbf{e}_2 \rVert > 0$ olsun. $L\mathbf{e}_1 \perp L\mathbf{e}_2$ olduğundan $\mathbf{w}_i = a_i\mathbf{e}_1 + b_i\mathbf{e}_2$ için $\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2(a_1a_2 + b_1b_2) = \lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$ elde ederiz.

$\boldsymbol{\varphi}$ eğrilerin açılarını korusun. $\mathbf{p}$ noktasındaki her teğet vektör bir eğrinin hız vektörüdür, bu yüzden $d\boldsymbol{\varphi}_{\mathbf{p}}$ ortogonal vektörleri ortogonal vektörlere götürür. İlk paragraf gereğince @eq:ffm-conformal bir $\lambda(\mathbf{p})$ ile geçerlidir. Bir haritada $\lambda^2 = \lVert d\boldsymbol{\varphi}(\mathbf{x}_u) \rVert^2 / E$ pürüzsüzdür, bu yüzden $\boldsymbol{\varphi}$ konformdur.
:::

::: solution exr:ffm-stereo-circles
1. $x = 2u/(1 + r^2)$, $y = 2v/(1 + r^2)$, $z = (r^2 - 1)/(r^2 + 1)$ değerlerini düzlemin denkleminde yerine koyup $1 + r^2$ ile çarpın. Bu, $2au + 2bv + c(r^2 - 1) = d(r^2 + 1)$ denklemini verir. $\pi_{\mathbf{n}}$ düzlem üzerine birebir ve örten olduğundan görüntü tam olarak bu kümedir.
2. Çember $\mathbf{n} = (0, 0, 1)$ noktasından ancak ve ancak $c = d$ ise geçer. O zaman denklem $au + bv = c$ olur, yani bir doğrudur, çünkü $a^2 + b^2 > d^2 - c^2 = 0$. $c \ne d$ ise $c - d$ ile bölüp tam kareye tamamlayın. Merkez $-(a, b)/(c - d)$ olur ve yarıçapın karesi şudur:
$$ \frac{a^2 + b^2}{(c - d)^2} + \frac{c + d}{c - d} = \frac{a^2 + b^2 + c^2 - d^2}{(c - d)^2} > 0 . $$
3. Orijin, $c + d = 0$ olduğunda, yani düzlem güney kutbu $(0, 0, -1)$ noktasını içerdiğinde görüntünün üzerindedir. Güney kutbu orijine gider.
:::

::: solution exr:ffm-sphere-plane
1. Yerel difeomorfizmaların bileşkesi bir yerel difeomorfizmadır. $\boldsymbol{\varphi}$ ve $\boldsymbol{\chi}$ dönüşümlerinin ölçek çarpanları $\lambda$ ve $\mu$ ise zincir kuralı $\langle d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_1, d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_2 \rangle = (\mu \circ \boldsymbol{\varphi})^2\lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$ verir.
2. $\boldsymbol{\epsilon}_X = e^{Y}(-\sin X, \cos X)$ ve $\boldsymbol{\epsilon}_Y = e^{Y}(\cos X, \sin X)$ olur, bu yüzden $\bar E = \bar G = e^{2Y}$ ve $\bar F = 0$ bulunur. Birim harita için $E = G = 1$ ve $F = 0$ olur. @thm:ffm-conformal-criterion, $\boldsymbol{\epsilon}$'un birebir olduğu her kümede $e^{Y}$ ölçek çarpanını verir. Böylece $\boldsymbol{\epsilon}$ konform bir yerel difeomorfizmadır.
3. $\mathbf{x}(\theta, \varphi)$ noktası $(\theta, \psi)$ noktasına, sonra $e^{\psi}(\cos\theta, \sin\theta)$ noktasına gider. Burada $e^{\psi} = \tan(\pi/4 + \varphi/2) = (1 + \sin\varphi)/\cos\varphi = \cos\varphi/(1 - \sin\varphi)$ olur. @eq:rsf-stereo gereğince $\pi_{\mathbf{n}}(\mathbf{x}(\theta, \varphi)) = (\cos\varphi\cos\theta, \cos\varphi\sin\theta)/(1 - \sin\varphi)$ olur, bu da aynı noktadır. Bu yüzden $\pi_{\mathbf{n}}$, $C$ dışında konformdur ve ölçek çarpanı @prop:ffm-stereographic-conformal içindeki gibi $e^{\psi}/\cos\varphi = 1/(1 - \sin\varphi)$ olur. @prop:rsf-stereographic gereğince $S^2 \setminus \{\mathbf{n}\}$ kümesini düzlem üzerine götürür ve güney kutbu orijine gider. Böylece iki kutbu çıkarılmış küre, orijini çıkarılmış düzlem üzerine gider.
:::

::: solution exr:ffm-mercator-1569
1. Harita meridyenleri düşey tutar ve aralarını boylam kadar açık bırakır, bu yüzden uzunluğu $2\pi\cos\varphi$ olan bir paralel $2\pi$ uzunluğunda çizilir ve yatay ölçek $\sec\varphi$ olur. @eq:ffm-loxodrome gereğince bir loksodromda $d\theta/d\varphi = \tan\beta\sec\varphi$ olur, bu yüzden yüksekliği $Y(\varphi)$ olan bir haritada eğimi $dY/dX = Y'(\varphi)\cos\varphi/\tan\beta$ olur. Bu eğim her loksodrom boyunca yalnızca $Y'\cos\varphi$ sabitse sabittir ve ekvatorda ölçeğin $1$ olması $Y' = \sec\varphi$ verir. O zaman Wright'ın toplamı, $\int_0^{n\Delta}\sec\varphi\,d\varphi = \psi(n\Delta)$ integralinin bir Riemann toplamıdır.
2. $\Delta = 1^\circ$ için sağ uçlarla alınan toplam $1.32577$, orta noktalarla alınan toplam $1.31691$ olur. $\psi(60^\circ) = 1.31696$ değeri bu ikisinin arasındadır. Birinci hata yaklaşık $9 \cdot 10^{-3}$, ikincisi yaklaşık $4 \cdot 10^{-5}$ olur.
:::

::: solution exr:ffm-lambert
1. Düzlemin $\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \sin\varphi, 0)$ haritası için $\bar E = 1$, $\bar F = 0$ ve $\bar G = \cos^2\varphi$ olur. Bu yüzden @eq:ffm-sphere gereğince $\bar E\bar G - \bar F^2 = \cos^2\varphi = EG - F^2$ olur ve @eq:ffm-equiareal sağlanır. Dönüşüm, @thm:ffm-archimedes içindeki izdüşümün ardından @sec:ffm-isometries içindeki silindirin düzlem üzerine yerel izometrisinin uygulanmasıdır.
2. Kutba olan $\varepsilon = \pi/2 - \varphi$ uzaklığıyla kürenin haritası $(\sin\varepsilon\cos\theta, \sin\varepsilon\sin\theta, \cos\varepsilon)$ olur ve $E = \sin^2\varepsilon$, $F = 0$, $G = 1$ bulunur. Görüntü haritası $\rho(\varepsilon)(\cos\theta, \sin\theta, 0)$ için $\bar E = \rho^2$, $\bar F = 0$, $\bar G = \rho'^2$ olur. Bu yüzden @eq:ffm-equiareal, $\rho^2\rho'^2 = \sin^2\varepsilon$ der, yani artan $\rho$ için $\rho\rho' = \sin\varepsilon$ olur. $\rho(0) = 0$ ile bu, $\frac12\rho^2 = 1 - \cos\varepsilon = 2\sin^2(\varepsilon/2)$ verir, dolayısıyla $\rho = 2\sin(\varepsilon/2)$ olur.
3. $\varepsilon$, $[0, \pi)$ aralığında değişirken $\rho$, $[0, 2)$ aralığında değişir. Yarıçapı $2$ olan diskin alanı $4\pi$'dir, bu da kürenin alanıdır.
:::

::: solution exr:ffm-gauss1825
1. $(d\theta + i\,d\psi)(d\theta - i\,d\psi) = d\theta^2 + d\psi^2$ ve $d\psi = d\varphi/\cos\varphi$ olur. Bu yüzden sağ taraf $\cos^2\varphi\,d\theta^2 + d\varphi^2$ olur. $(\theta, \psi)$ koordinatlarında bu, $E = G = \cos^2\varphi$ ve $F = 0$ demektir.
2. $w^k$ için $\psi$ yönündeki türev, $\theta$ yönündeki türevin $i$ katıdır, yani $X_\psi + iY_\psi = i(X_\theta + iY_\theta)$ olur ve bu iki denklemi verir. $(\theta, \psi) \mapsto (X, Y, 0)$ haritası için $\bar E = X_\theta^2 + Y_\theta^2$, $\bar F = X_\theta X_\psi + Y_\theta Y_\psi = -X_\theta Y_\theta + Y_\theta X_\theta = 0$ ve $\bar G = Y_\theta^2 + X_\theta^2 = \bar E$ olur. Jacobi determinantı $X_\theta Y_\psi - X_\psi Y_\theta = \bar E$ olur. $\bar E \ne 0$ olan yerde dönüşüm bir yerel difeomorfizmadır ve @thm:ffm-conformal-criterion, $\mu^2 = \bar E/\cos^2\varphi$ ile uygulanır.
3. $f(w) = w$ için $X = \theta$, $Y = \psi$ olur, yani Mercator izdüşümü elde edilir. Ayrıca $e^{i(\theta - i\psi)} = e^{\psi + i\theta} = e^{\psi}(\cos\theta + i\sin\theta)$ olur ve bu, @exr:ffm-sphere-plane gereğince $\pi_{\mathbf{n}}$'dir.
:::

::: solution exr:ffm-mesh-area
1. Program şu hataları yazdırır.

| $n$ | orta nokta | $\pi^3/(6n^2)$ | ağ | birleşik |
|---|---|---|---|---|
| $25$ | $8.272 \cdot 10^{-3}$ | $8.268 \cdot 10^{-3}$ | $-4.130 \cdot 10^{-2}$ | $1.03 \cdot 10^{-5}$ |
| $50$ | $2.067 \cdot 10^{-3}$ | $2.067 \cdot 10^{-3}$ | $-1.033 \cdot 10^{-2}$ | $6.46 \cdot 10^{-7}$ |
| $100$ | $5.168 \cdot 10^{-4}$ | $5.168 \cdot 10^{-4}$ | $-2.584 \cdot 10^{-3}$ | $4.04 \cdot 10^{-8}$ |
| $200$ | $1.292 \cdot 10^{-4}$ | $1.292 \cdot 10^{-4}$ | $-6.460 \cdot 10^{-4}$ | $2.52 \cdot 10^{-9}$ |

Ağ hataları, orta nokta hatalarının $-4.99$ ile $-5.00$ arasındaki katlarıdır. $\cos\varphi$ integrandı $\theta$'ya bağlı değildir ve $\varphi$ yönündeki orta nokta toplamı, $h = \pi/n$ ile $h/\sin(h/2) = 2 + h^2/12 + \dots$ olur. Bu yüzden orta nokta hatası $4\pi h^2/24 + \dots = \pi^3/(6n^2) + \dots$ olur.
2. Birleşim, $1/n^2$ mertebesindeki terimleri yok eder. Hatası her ikiye katlamada on altıda birine iner, yani $1/n^4$ mertebesindedir.
3. Simitte $R(A + R\cos v)$ integrandı $u$'ya bağlı değildir ve bir tam periyodun eşit aralıklı orta noktalarında $\cos v$ toplamı $0$ olur. Bu yüzden orta nokta toplamı integrale eşittir ve hatalar yalnızca farklardan ve yuvarlamadan gelir.

:::

::: solution exr:ffm-lean
$2 \times 2$ bir matrisin determinantı $ad - bc$ olur ve toplamlar açıldığında iki taraf da altı koordinatın polinomudur, bu yüzden `ring` hedefi kapatır. İkinci kısım için sol taraf eksi sağ taraf $(\sin^2 u + \cos^2 u)(\cosh^2 v - \sinh^2 v - 1) + (\sin^2 u + \cos^2 u - 1)$ olur ve `linear_combination` bunu kontrol eder.

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  constructor
  · simp only [Matrix.det_fin_two_of, dotProduct, Fin.sum_univ_three]
    ring
  · linear_combination (Real.sin u ^ 2 + Real.cos u ^ 2) * Real.cosh_sq v + Real.sin_sq_add_cos_sq u
```
:::
