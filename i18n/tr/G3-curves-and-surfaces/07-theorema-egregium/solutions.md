---
title: Çözümler
source: content/G3-curves-and-surfaces/07-theorema-egregium/solutions.md
source_hash: "e4a96c3c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:egr-christoffel
1. İki haritada da $E = G = 1$ ve $F = 0$ olur, katsayılar sabittir. Bu yüzden @eq:egr-christoffel-systems denklemlerinin sağ tarafları sıfırdır ve altı sembolün hepsi iki harita için de $0$'dır. Silindir için $\mathbf{x}_{uu} = (-\cos u, -\sin u, 0)$ normaldir ve $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ olur. Bu da sonucu doğrular.
2. $E = G = \lambda$ için @eq:egr-christoffel-orthogonal denklemlerine göre: $\Gamma^1_{11} = \lambda_u/(2\lambda)$, $\Gamma^2_{11} = -\lambda_v/(2\lambda)$, $\Gamma^1_{12} = \lambda_v/(2\lambda)$, $\Gamma^2_{12} = \lambda_u/(2\lambda)$, $\Gamma^1_{22} = -\lambda_u/(2\lambda)$ ve $\Gamma^2_{22} = \lambda_v/(2\lambda)$.
:::

::: answer chk:egr-compatibility
1. Sıfır olmayan tek semboller $\Gamma^2_{12} = 1/r$ ve $\Gamma^1_{22} = -r$'dir. @eq:egr-gauss denkleminin sol tarafı $(1/r)_r + (1/r)^2 = -1/r^2 + 1/r^2 = 0$, sağ tarafı $-E \cdot 0 = 0$ olur.
2. Bütün Christoffel sembolleri sıfırdır, bu yüzden @eq:egr-codazzi denklemi $e_v = f_u$ ve $f_v = g_u$ der.
:::

::: answer chk:egr-theorem
1. Burada $\sqrt{EG} = r$, $E_v = 0$ ve $G_u/\sqrt{EG} = 2r/r = 2$ olur. $2$'nin türevi $0$'dır, bu yüzden $K = 0$ çıkar. Kutupsal koordinatlardaki düzlemde de böyledir.
2. $\lambda = e^{2\mu}$ ile $\log\lambda = 2\mu$ olur ve @eq:egr-isothermal denklemi $K = -e^{-2\mu}\Delta\mu$ verir. Dolayısıyla ancak ve ancak $\Delta\mu = 0$ ise, yani $\mu$ bir harmonik fonksiyon ise $K = 0$ olur.
:::

::: answer chk:egr-consequences
1. Hayır. @eq:gcv-torus denklemine göre simitte $K = 0$ yalnızca $v = \pm\pi/2$ olan iki çember üzerindedir. Yani simidin her açık kümesinde $K \ne 0$ olan noktalar vardır, ama silindirde $K = 0$ her noktadadır. Bir yerel izometri $K$'yi korurdu.
2. $k_1k_2 = 0$ olduğundan biri $0$'dır, öbürü $k_1 + k_2 = 2H$ olur.
:::

::: answer chk:egr-bonnet
1. $\rho$, orijinden geçen bir düzleme göre yansıma olsun. Bir $Q$ ortogonal matrisi için $Q\mathbf{a} \times Q\mathbf{b} = (\det Q)\,Q(\mathbf{a} \times \mathbf{b})$ olur. Bu yüzden $\rho \circ \mathbf{x}$ haritası $\mathbf{x}$ ile aynı $E$, $F$, $G$ değerlerine, $-\rho\mathbf{N}$ harita normaline ve $-e$, $-f$, $-g$ katsayılarına sahiptir. @thm:egr-bonnet-unique teoremine göre ikinci harita, bir $T$ rijit hareketi için $T \circ \rho \circ \mathbf{x}$'tir: birincinin ayna görüntüsüdür ve uzayda yeri değiştirilmiştir.
2. İspattaki $A$ kümesi yine hem açık hem kapalıdır, ama iki diskten biri olabilir. Her diskte bir rijit hareket vardır ve iki hareket farklı olabilir. Örneğin iki diskte de $\mathbf{x}(u, v) = (u, v, 0)$ olsun ve $\bar{\mathbf{x}}$ birinci diskte $\mathbf{x}$'e, ikinci diskte $\mathbf{x} + (0, 0, 1)$'e eşit olsun.
:::

::: answer chk:egr-intrinsic
1. İkisi de içseldir. Sınır bir eğridir ve eğrilerin uzunlukları içseldir. İntegral $\iint K\sqrt{EG - F^2}\,du\,dv$'dir ve $K$ ile $E$, $F$, $G$ bir yerel izometri tarafından korunur.
2. $E = 1$ ve $F = 0$ için, $G_u/\sqrt G = 2(\sqrt G)_u$ olduğundan @eq:egr-orthogonal denklemi $K = -(\sqrt G)_{uu}/\sqrt G$ olur. $\sqrt G = \cosh u$ ile $K = -1$, $\sqrt G = \sin u$ ile $K = 1$ bulunur.
:::

## Alıştırmalar

::: solution exr:egr-sphere-symbols
1. $\mathbf{x}_u = r\cos v\,(-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = r(-\sin v\cos u, -\sin v\sin u, \cos v)$ olduğundan $E = r^2\cos^2 v$, $F = 0$, $G = r^2$ olur. Türevlerden yalnızca $E_v = -2r^2\sin v\cos v$ sıfır değildir. @eq:egr-christoffel-orthogonal denklemlerine göre $\Gamma^2_{11} = -E_v/(2G) = \sin v\cos v$ ve $\Gamma^1_{12} = E_v/(2E) = -\tan v$ olur, öbür dört sembol $0$'dır.
2. @eq:egr-gauss denkleminin sol tarafı $-(\sin v\cos v)_v + (-\tan v)\sin v\cos v = -\cos^2 v + \sin^2 v - \sin^2 v = -\cos^2 v$ olur. Yani $-\cos^2 v = -r^2\cos^2 v\,K$ ve $K = 1/r^2$ bulunur.
3. $\sqrt{EG} = r^2\cos v$, $E_v/\sqrt{EG} = -2\sin v$ ve $G_u = 0$ olur. Bu yüzden $K = -\frac{1}{2r^2\cos v}(-2\cos v) = 1/r^2$.
:::

::: solution exr:egr-half-plane-symbols
1. Burada $\lambda = v^{-2}$, $\lambda_u = 0$ ve $\lambda_v/\lambda = -2/v$ olur. @chk:egr-christoffel sonucuna göre $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = -1/v$, $\Gamma^2_{22} = -1/v$ ve $\Gamma^1_{11} = \Gamma^2_{12} = \Gamma^1_{22} = 0$ bulunur.
2. @eq:egr-gauss denkleminin sol tarafı $-(1/v)_v + (-1/v)(1/v) - (1/v)(-1/v) = 1/v^2$ olur. Yani $1/v^2 = -K/v^2$ ve $K = -1$.
3. $E = 1$, $F = 0$ ve $\sqrt G = e^u$ ile @chk:egr-intrinsic sonucu $K = -e^u/e^u = -1$ verir. $w = e^{-u}$ ise $dw = -w\,du$ olur, yani $du^2 = dw^2/w^2$ ve $e^{2u} = 1/w^2$. Metrik $(dw^2 + dv^2)/w^2$ olur ve $u$, $\mathbb{R}$'nin tamamını tararken $w$, $(0, \infty)$'un tamamını tarar.
:::

::: solution exr:egr-parabolic
1. $\mathbf{x}_u = (2u, 2v, 0)$ ve $\mathbf{x}_v = (-2v, 2u, 0)$ olduğundan $E = G = 4(u^2 + v^2)$ ve $F = -4uv + 4uv = 0$ olur.
2. $\rho = u^2 + v^2$ olsun. O zaman $\lambda = 4\rho$, $\lambda_u/(2\lambda) = u/\rho$ ve $\lambda_v/(2\lambda) = v/\rho$ olur. @chk:egr-christoffel sonucuna göre $\Gamma^1_{11} = \Gamma^2_{12} = u/\rho$, $\Gamma^1_{22} = -u/\rho$, $\Gamma^1_{12} = \Gamma^2_{22} = v/\rho$ ve $\Gamma^2_{11} = -v/\rho$ bulunur. Yüzey bir düzlem olduğu hâlde bunların hiçbiri $U$'nun tamamında sıfır değildir.
3. $\log\lambda = \log 4 + \log\rho$ ve $(\log\rho)_{uu} = 2(v^2 - u^2)/\rho^2$, $(\log\rho)_{vv} = 2(u^2 - v^2)/\rho^2$ olur. Yani $\Delta(\log\lambda) = 0$ ve $K = 0$ çıkar. Düzlemin bir parçası için de böyle olmalıdır.
:::

::: solution exr:egr-torus-brioschi
1. $\varphi = A + R\cos v$ olsun. O zaman $\sqrt{EG} = R\varphi$, $E_v = 2\varphi\varphi' = -2R\varphi\sin v$ ve $G_u = 0$ olur. Yani $E_v/\sqrt{EG} = -2\sin v$ ve @eq:egr-orthogonal denklemi $K = -\frac{1}{2R\varphi}(-2\cos v) = \cos v/(R\varphi)$ verir. Bu, @eq:gcv-torus denklemidir.
2. $F = 0$, $E_u = 0$ ve $G$ sabit iken birinci determinantın satırları $(-\frac12E_{vv}, 0, -\frac12E_v)$, $(0, E, 0)$, $(0, 0, G)$ olur ve değeri $-\frac12E_{vv}EG$'dir. İkincisinin satırları $(0, \frac12E_v, 0)$, $(\frac12E_v, E, 0)$, $(0, 0, G)$ olur ve değeri $-\frac14E_v^2G$'dir. Böylece $K = -E_{vv}/(2EG) + E_v^2/(4E^2G)$ bulunur. $E_v = 2\varphi\varphi'$ ve $E_{vv} = 2\varphi'^2 + 2\varphi\varphi''$ ile bu, $-(\varphi'^2 + \varphi\varphi'')/(\varphi^2G) + \varphi'^2/(\varphi^2G) = -\varphi''/(\varphi G)$ olur. $\varphi'' = -R\cos v$ ve $G = R^2$ olduğundan yine madde 1'in sonucunu buluruz.
3. Ancak ve ancak $\cos v = 0$ ise, yani üst çember $v = \pi/2$ ve alt çember $v = -\pi/2$ üzerinde $K = 0$ olur. $v = 0$ çemberi üzerinde $K = 1/(R(A + R)) > 0$ olur ve süreklilikten onun yakınında $K > 0$ olur. Düzlemin bir açık kümesi üzerine bir yerel izometri, @eq:egr-keeps-k gereğince orada $K = 0$ verirdi.
:::

::: solution exr:egr-codazzi-revolution
1. $\mathbf{x}_u = \varphi(-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$ için $\mathbf{x}_u \times \mathbf{x}_v = \varphi(\psi'\cos u, \psi'\sin u, -\varphi')$ olur ve uzunluğu $\varphi$'dir. Yani $\mathbf{N} = (\psi'\cos u, \psi'\sin u, -\varphi')$. $\mathbf{x}_{uu} = -\varphi(\cos u, \sin u, 0)$, $\mathbf{x}_{uv} = \varphi'(-\sin u, \cos u, 0)$ ve $\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$ ile $e = -\varphi\psi'$, $f = 0$ ve $g = \varphi''\psi' - \varphi'\psi''$ bulunur.
2. $\Gamma^1_{12} = \varphi'/\varphi$ ve $\Gamma^2_{11} = -\varphi\varphi'$ ile birinci satır şöyle olur:
$$ -\varphi'\psi' - \varphi\psi'' = -\varphi'\psi' + \varphi\varphi'(\varphi''\psi' - \varphi'\psi'') . $$
$\varphi$'ye bölüp $1 - \varphi'^2 = \psi'^2$ kullanırsak $-\psi'^2\psi'' = \varphi'\varphi''\psi'$ olur, yani $\psi'(\varphi'\varphi'' + \psi'\psi'') = 0$. Bu geçerlidir, çünkü $\varphi'\varphi'' + \psi'\psi''$, $\varphi'^2 + \psi'^2 = 1$ ifadesinin türevinin yarısıdır.
3. $f = 0$ olur, $g$ ifadesi $u$'ya bağlı değildir ve $\Gamma^1_{22} = \Gamma^2_{12} = 0$ olur. Bu yüzden ikinci satırın iki tarafı da $0$'dır.
:::

::: solution exr:egr-flat-metrics
1. $E$, $F$, $G$ sabittir, dolayısıyla bütün Christoffel sembolleri $0$'dır ve @eq:egr-gauss denklemi $-EK = 0$ verir. Haritada $\mathbf{x}_u = (1, 0, 0)$ ve $\mathbf{x}_v = (\cos\alpha, \sin\alpha, 0)$ olduğundan $E = 1$, $F = \cos\alpha$, $G = 1$ olur.
2. @chk:egr-theorem sonucuna göre $K = 0$. $w = v/\sin a$ olsun. O zaman $\mathbf{x}_u = (\sin a\cos w, \sin a\sin w, \cos a)$ ve $\mathbf{x}_v = u(-\sin w, \cos w, 0)$ olur. Yani $E = \sin^2 a + \cos^2 a = 1$, $F = 0$ ve $G = u^2$. Noktalar $z = \cot a\,\sqrt{x^2 + y^2}$ denklemini sağlar; bu, yarı açısı $a$ olan bir konidir.
3. $\log\lambda = 2u$ harmoniktir, bu yüzden @eq:egr-isothermal denklemine göre $K = 0$. Haritada $\mathbf{x}_u = e^u(\cos v, \sin v, 0)$ ve $\mathbf{x}_v = e^u(-\sin v, \cos v, 0)$ olduğundan $E = G = e^{2u}$ ve $F = 0$ olur. Bu, $r = e^u$ ile kutupsal koordinatlardaki düzlemdir.
:::

::: solution exr:egr-log-helicoid
1. $h_x = x/r^2$, $h_y = y/r^2$, $h_{xx} = (y^2 - x^2)/r^4$, $h_{yy} = (x^2 - y^2)/r^4$ ve $h_{xy} = -2xy/r^4$ olur. Yani $h_{xx}h_{yy} - h_{xy}^2 = -(x^2 + y^2)^2/r^8 = -1/r^4$ ve $w^2 = 1 + 1/r^2$. @prop:gcv-graph sonucuna göre $K = -1/(r^4(1 + 1/r^2)^2) = -1/(1 + r^2)^2$.
2. $\mathbf{y}_u \times \mathbf{y}_v = (\sin v, -\cos v, u)$ vektörünün uzunluğu $\sqrt{1 + u^2}$'dir. $\mathbf{y}_{uu} = \mathbf{0}$, $\mathbf{y}_{uv} = (-\sin v, \cos v, 0)$ ve $\mathbf{y}_{vv} = -u(\cos v, \sin v, 0)$ ile $e = 0$, $f = -1/\sqrt{1 + u^2}$ ve $g = 0$ bulunur. $EG - F^2 = 1 + u^2$ olduğundan @eq:gcv-formulas denklemi $K = -f^2/(1 + u^2) = -1/(1 + u^2)^2$ verir.
3. $S_1$ üzerinde uzunluk $\int_1^2 \sqrt{1 + 1/u^2}\,du = \big[\sqrt{1 + u^2} - \operatorname{arsinh}(1/u)\big]_1^2 = (\sqrt5 - \operatorname{arsinh}\tfrac12) - (\sqrt2 - \operatorname{arsinh}1) \approx 1.2220$ olur. Helikoitte $E = 1$ olduğundan uzunluk $1$'dir. Bir yerel izometri eğrilerin uzunluklarını korur, bu yüzden birinci eğriyi uzunluğu $1$ olan bir eğriye dönüştüremez.
:::

::: solution exr:egr-isothermal-gauss
1. Bu, @chk:egr-christoffel sonucundaki gibi $E = G = \lambda$ ile @eq:egr-christoffel-orthogonal denklemleridir.
2. @eq:egr-gauss denkleminin sol tarafı şudur:
$$ a_u - (-b)_v + b(-b) + a^2 - a \cdot a - (-b)\,b = a_u + b_v . $$
$a = \frac12(\log\lambda)_u$ ve $b = \frac12(\log\lambda)_v$ olduğundan $a_u + b_v = \frac12\Delta(\log\lambda)$ eder. Gauss denklemi $\frac12\Delta(\log\lambda) = -\lambda K$ der; bu, @eq:egr-isothermal denklemidir.
3. @eq:egr-gauss-f denkleminin sol tarafı $b_u - a_v + ab - (-b)(-a) = b_u - a_v$ olur. $b_u$ ve $a_v$ ikisi de $\frac12(\log\lambda)_{uv}$'dir, bu yüzden sol taraf $0$'dır ve $FK$ de öyledir.
4. Burada $r^2 = u^2 + v^2$ ile $\log\lambda = \log 4 - 2\log(1 - r^2)$ olur. @ex:egr-sphere-stereo örneğindeki gibi $\Delta\log(1 - r^2) = \frac1r\big( -2r^2/(1 - r^2) \big)' = -4/(1 - r^2)^2$. Yani $\Delta(\log\lambda) = 8/(1 - r^2)^2$ ve $K = -\frac{8}{(1 - r^2)^2} \cdot \frac{(1 - r^2)^2}{8} = -1$. $1 + r^2$'den $1 - r^2$'ye geçmek $K = 1$'i $K = -1$'e çevirir. Bu, Bölüm 12'nin @ex:egr-half-plane örneğindeki yarı düzlemin ikinci bir resmi olarak adlandırdığı Poincaré diskidir.
:::

::: solution exr:egr-gradient-k
1. $\nabla K = \alpha\mathbf{x}_u + \beta\mathbf{x}_v$ yazın. $dK(\mathbf{x}_u) = K_u$ ve $dK(\mathbf{x}_v) = K_v$ olduğundan $E\alpha + F\beta = K_u$ ve $F\alpha + G\beta = K_v$ olur. Yani $D = EG - F^2$ ile $\alpha = (GK_u - FK_v)/D$ ve $\beta = (EK_v - FK_u)/D$ bulunur ve şu elde edilir:
$$ \lVert \nabla K \rVert^2 = \langle \nabla K, \alpha\mathbf{x}_u + \beta\mathbf{x}_v \rangle = \alpha K_u + \beta K_v = \frac{GK_u^2 - 2FK_uK_v + EK_v^2}{D} . $$
$\boldsymbol{\varphi}$ bir yerel izometri ve $\mathbf{x}$ bir harita ise $\boldsymbol{\varphi} \circ \mathbf{x}$ haritası aynı $E$, $F$, $G$ değerlerine sahiptir ve @eq:egr-keeps-k gereğince aynı $K(u, v)$ fonksiyonuna sahiptir. Bu yüzden formül karşılıklı noktalarda aynı değeri verir.
2. İki yüzeyde de $K = -(1 + u^2)^{-2}$, $K_u = 4u/(1 + u^2)^3$, $K_v = 0$ ve $F = 0$ olur, dolayısıyla $\lVert \nabla K \rVert^2 = K_u^2/E$. $S_1$ üzerinde $E = (1 + u^2)/u^2$ ve $\lVert \nabla K \rVert^2 = 16u^4/(1 + u^2)^7$ olur. $S_2$ üzerinde $E = 1$ ve $\lVert \nabla K \rVert^2 = 16u^2/(1 + u^2)^6$ olur.
3. @prop:egr-same-k-not-isometric ispatındaki gibi, bir yerel izometri $K$'yi koruduğu için $\mathbf{x}(u, v)$ noktasını aynı $u$ değerine sahip bir $\mathbf{y}(u, b)$ noktasına götürür. Madde 1 gereğince $\lVert \nabla K \rVert^2$ değerini de korur, bu yüzden $16u^4/(1 + u^2)^7 = 16u^2/(1 + u^2)^6$ olur, yani $u^2 = 1 + u^2$. Bu her noktada yanlıştır.
:::

::: solution exr:egr-constant-principal
1. @ex:egr-codazzi-lines örneğine göre $0 = (k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$ ve $k_2 \ne k_1$ olduğundan $E_v = 0$ bulunur.
2. $F = f = 0$ ile @thm:gmap-weingarten teoremine göre $a_{11} = -e/E = -c$ ve $a_{21} = 0$ olur, yani $\mathbf{N}_u = -c\,\mathbf{x}_u$. O zaman $(\mathbf{x} + \mathbf{N}/c)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$.
3. $E$ yalnızca $u$'ya bağlı olduğundan $s = \int\sqrt{E}\,du$ yeni bir koordinattır ve $s$, $v$ cinsinden haritada $E = 1$, $F = 0$, $f = 0$ olur ve $e/E = c$ kalır. Şimdi $E_u = E_v = 0$ olur, dolayısıyla @eq:egr-christoffel-orthogonal gereğince $\Gamma^1_{11} = \Gamma^2_{11} = 0$ ve @eq:egr-frame denklemi $\mathbf{x}_{uu} = e\mathbf{N} = c\mathbf{N}$ verir. Madde 2'den $\mathbf{N} = c(\mathbf{m} - \mathbf{x})$ olur, yani $\mathbf{x}_{uu} = -c^2(\mathbf{x} - \mathbf{m})$. Eğri boyunca $\mathbf{y} = \mathbf{x} - \mathbf{m}$ olsun. O zaman $\mathbf{y}'' = -c^2\mathbf{y}$ ve $\mathbf{y}(u) = \mathbf{y}_0\cos cu + (\mathbf{y}_0'/c)\sin cu$ olur. Burada $\mathbf{y}_0 = -\mathbf{N}/c$ vektörünün uzunluğu $1/\lvert c \rvert$'dir ve $\mathbf{y}_0' = \mathbf{x}_u$ ona ortogonal bir birim vektördür. Yani $\mathbf{y}$, merkezi $\mathbf{0}$ ve yarıçapı $1/\lvert c \rvert$ olan bir çember üzerinde, $\mathbf{x}$ ise merkezi $\mathbf{m}$ olan çember üzerinde ilerler.
4. @eq:gmap-torus denklemine göre $g/G = -1/R$ sabittir ve $e/E = -\cos v/(A + R\cos v)$, $A > 0$ olduğundan ona hiçbir zaman eşit değildir. $u$ ile $v$'nin rolleri değiştirilince madde 3, yarıçapı $R$ olan $u = u_0$ çemberlerini, yani meridyenleri verir. Merkezleri $\mathbf{x} - R\mathbf{N}$, $xy$ düzleminde yarıçapı $A$ olan çember üzerindedir.
:::

::: solution exr:egr-normal-mixed
1. $\langle \mathbf{N}_u, \mathbf{x}_u \rangle = -e$ ifadesinin $v$'ye göre, $\langle \mathbf{N}_v, \mathbf{x}_u \rangle = -f$ ifadesinin $u$'ya göre türevini alın:
$$ \langle \mathbf{N}_{uv}, \mathbf{x}_u \rangle = -e_v - \langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle , \qquad \langle \mathbf{N}_{vu}, \mathbf{x}_u \rangle = -f_u - \langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle . $$
@eq:egr-frame ve $\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$ ile $\langle \mathbf{N}_u, \mathbf{x}_{uv} \rangle = -e\Gamma^1_{12} - f\Gamma^2_{12}$ ve $\langle \mathbf{N}_v, \mathbf{x}_{uu} \rangle = -f\Gamma^1_{11} - g\Gamma^2_{11}$ olur. Fark, istenen ifadedir.
2. Aynı biçimde, $\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -f$ ve $\langle \mathbf{N}_v, \mathbf{x}_v \rangle = -g$ ifadelerinden şu bulunur:
$$ \langle \mathbf{N}_{uv} - \mathbf{N}_{vu}, \mathbf{x}_v \rangle = g_u - f_v + e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . $$
3. $\langle \mathbf{N}_u, \mathbf{N} \rangle = 0$ ifadesinin $v$'ye göre türevini alın: $\langle \mathbf{N}_{uv}, \mathbf{N} \rangle = -\langle \mathbf{N}_u, \mathbf{N}_v \rangle$. Aynı biçimde $\langle \mathbf{N}_{vu}, \mathbf{N} \rangle = -\langle \mathbf{N}_v, \mathbf{N}_u \rangle$ olur, yani aynı sayı. $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ bir taban olduğundan $\mathbf{N}_{uv} - \mathbf{N}_{vu} = \mathbf{0}$ eşitliği ancak ve ancak madde 1 ve madde 2'deki ifadeler sıfırsa geçerlidir; bunlar da @eq:egr-codazzi denkleminin iki satırıdır. Böylece $\mathbf{N}$ için @thm:schwarz teoremi Codazzi-Mainardi denklemlerini ikinci kez verir, başka bir şey vermez.
:::

::: solution exr:egr-gauss1827
1. $F = 0$ ile Gauss formülü $4E^2G^2k = E(E_qG_q + G_p^2) + G(E_pG_p + E_q^2) - 2EG(E_{qq} + G_{pp})$ olur. $4E^2G^2$'ye bölüp $p = u$, $q = v$ alın:
$$ k = -\frac{E_{vv} + G_{uu}}{2EG} + \frac{E_vG_v + G_u^2}{4EG^2} + \frac{E_uG_u + E_v^2}{4E^2G} . $$
Bu, @thm:egr-orthogonal ispatındaki ikinci gösterimli formülün köşeli parantezi açılmış hâlidir.
2. $D = EG - F^2$ olsun. @eq:egr-brioschi denklemindeki birinci determinantı ilk satırı boyunca açın:
$$ \big( -\tfrac12E_{vv} + F_{uv} - \tfrac12G_{uu} \big)D - \tfrac12E_u\big( (F_v - \tfrac12G_u)G - \tfrac12FG_v \big) + (F_u - \tfrac12E_v)\big( (F_v - \tfrac12G_u)F - \tfrac12EG_v \big) . $$
İkinci determinant $-\frac14E_v^2G + \frac12FE_vG_u - \frac14EG_u^2$'dir. Farkın dört katı şudur:
$$ \begin{aligned} &{-2}D(E_{vv} - 2F_{uv} + G_{uu}) + E(E_vG_v - 2F_uG_v + G_u^2) \\ &\quad + G(E_uG_u - 2E_uF_v + E_v^2) + F(E_uG_v - E_vG_u - 2E_vF_v + 4F_uF_v - 2F_uG_u) . \end{aligned} $$
$p = u$ ve $q = v$ ile bu, terim terim Gauss formülünün sağ tarafıdır.
3. $\boldsymbol{\varphi}$, bir $\mathbf{x}$ haritasında $R = \mathbf{x}(Q)$ bölgesi üzerinde birebir olan bir yerel izometri olsun. O zaman $\boldsymbol{\varphi}(R) = (\boldsymbol{\varphi} \circ \mathbf{x})(Q)$ olur ve $\boldsymbol{\varphi} \circ \mathbf{x}$ haritası aynı $E$, $F$, $G$ değerlerine sahiptir. @eq:egr-keeps-k gereğince aynı $K(u, v)$ fonksiyonuna da sahiptir. Dolayısıyla $\iint_R K\,dA$ ve $\iint_{\boldsymbol{\varphi}(R)} \bar K\,dA$ aynı $\iint_Q K\sqrt{EG - F^2}\,du\,dv$ integralidir.
:::

::: solution exr:egr-brioschi1852
1. Harita normali $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v/\sqrt{EG - F^2}$ olduğundan $e = \langle \mathbf{x}_{uu}, \mathbf{x}_u \times \mathbf{x}_v \rangle/\sqrt{EG - F^2} = D/\sqrt{EG - F^2}$ olur; $f$ ve $g$ için de aynıdır. O zaman $(DD_1 - D'^2)/(EG - F^2)^2 = (eg - f^2)/(EG - F^2)$ olur ve bu, @eq:gcv-formulas gereğince $K$'dir. Eğrilik yarıçapları $1/\lvert k_i \rvert$'dir ve $1/(R_1R_2)$, $K$'nin işaretini taşır.
2. $\mathbf{x} = (u, v, h)$ için $\mathbf{x}_u = (1, 0, h_u)$ ve $\mathbf{x}_v = (0, 1, h_v)$ satırları ile $(0, 0, h_{uu})$, $(0, 0, h_{uv})$, $(0, 0, h_{vv})$ ikinci türevleri $D = h_{uu}$, $D' = h_{uv}$, $D_1 = h_{vv}$ verir. Ayrıca $EG - F^2 = (1 + h_u^2)(1 + h_v^2) - h_u^2h_v^2 = 1 + h_u^2 + h_v^2 = w^2$. Yani $K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$.
3. $s_u = s_v = 1/\sqrt2$ ve $t_u = -t_v = 1/\sqrt2$ olduğundan düzlem haritasında $\mathbf{x}_u = (1, 1, 0)/\sqrt2$ ve $\mathbf{x}_v = (1, -1, 0)/\sqrt2$, silindir haritasında $\mathbf{y}_u = (-\sin s, \cos s, 1)/\sqrt2$ ve $\mathbf{y}_v = (-\sin s, \cos s, -1)/\sqrt2$ olur. İkisinde de $E = G = 1$ ve $F = 0$ olur. Düzlem haritasında bütün ikinci türevler sıfırdır, yani $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = \lvert \mathbf{x}_{uv} \rvert^2 = 0$. Silindir haritasında $\mathbf{y}_{uu} = \mathbf{y}_{uv} = \mathbf{y}_{vv} = -\frac12(\cos s, \sin s, 0)$ olur, yani iki sayı da $\frac14$'tür. Fark iki haritada da $0$'dır; $-\frac12E_{vv} + F_{uv} - \frac12G_{uu} = 0$ formülü de bunu söyler.
:::

::: solution exr:egr-codazzi1868
1. @eq:egr-christoffel-orthogonal denklemlerine göre @eq:egr-codazzi denkleminin birinci satırının sağ tarafı şudur:
$$ e\frac{E_v}{2E} + f\Big( \frac{G_u}{2G} - \frac{E_u}{2E} \Big) + g\frac{E_v}{2G} , $$
Bu, istenen birinci satırdır. İkinci satırın sağ tarafı $-e\frac{G_u}{2E} + f\big( \frac{G_v}{2G} - \frac{E_v}{2E} \big) - g\frac{G_u}{2G}$'dir ve istenen ikinci satır, bu denklemin $-1$ ile çarpılmış hâlidir.
2. $f = 0$ ile satırlar $e_v = \frac{E_v}{2}(k_1 + k_2)$ ve $g_u = \frac{G_u}{2}(k_1 + k_2)$ olur. $e = k_1E$ ve $g = k_2G$ ile bunlar $(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$ ve $(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$ olur.
3. $k_1$ ve $k_2$ sabit olduğundan madde 2, $E_v(k_2 - k_1) = 0$ ve $G_u(k_1 - k_2) = 0$ verir, yani $E_v = G_u = 0$. O zaman @eq:egr-orthogonal denkleminin iki terimi de sıfırdır ve $k_1k_2 = K = 0$ olur. Yani asli eğriliklerden biri $0$, öbürü sabit bir $c \ne 0$'dır. Şimdi $E$ yalnızca $u$'ya, $G$ yalnızca $v$'ye bağlıdır; bu yüzden yeni koordinatlar $\int\sqrt E\,du$ ve $\int\sqrt G\,dv$ ile $E = G = 1$, $F = 0$ olur. $k_2 = 0$ olsun. O zaman $e = c$ ve $f = g = 0$ olur; bunlar yarıçapı $1/\lvert c \rvert$ olan bir silindirin formlarıdır (@exr:egr-bonnet1867). @thm:egr-bonnet-unique teoremine göre böyle haritalar dairesel silindirlerin parçalarıdır.
:::

::: solution exr:egr-bonnet1867
1. $E$, $F$, $G$ sabittir, dolayısıyla bütün Christoffel sembolleri sıfırdır ve $eg - f^2 = 0$ olur. Bu yüzden @eq:egr-gauss denkleminin iki tarafı da $0$'dır. Codazzi-Mainardi denklemleri $e_v = f_u = 0$ ve $f_v = g_u$ olarak sadeleşir ve ikincisi sağlanır. Yani denklemler ancak ve ancak $e_v = 0$ olduğunda, yani $e$ yalnızca $u$'ya bağlı olduğunda sağlanır; çünkü disk her $u = u_0$ doğrusunu bir doğru parçasında keser.
2. @thm:gmap-weingarten teoremine göre $a_{11} = -c$ ve $a_{12} = a_{21} = a_{22} = 0$ olur. Dolayısıyla çatı $\mathbf{x}_{uu} = c\mathbf{N}$, $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$, $\mathbf{N}_u = -c\,\mathbf{x}_u$ ve $\mathbf{N}_v = \mathbf{0}$ denklemlerini sağlar. $\mathbf{x}_v$'nin iki türevi de sıfır olduğundan $\mathbf{x}_v = \mathbf{b}$ sabittir ve $\lvert \mathbf{b} \rvert^2 = G = 1$. Ayrıca $\mathbf{x}_{uuu} = c\mathbf{N}_u = -c^2\mathbf{x}_u$ olur ve $\mathbf{x}_u$ yalnızca $u$'ya bağlıdır. Yani $\mathbf{x}_u = \mathbf{p}\cos cu + \mathbf{q}\sin cu$ olur; burada $\mathbf{p}$ ve $c\mathbf{q}$, $\mathbf{x}_u$ ve $\mathbf{x}_{uu} = c\mathbf{N}$'nin $u = 0$ değerleridir. O zaman $\mathbf{p}$, $\mathbf{q}$, $\mathbf{b}$ ortonormaldir ve sabit bir $\mathbf{m}$ noktası için şu geçerlidir:
$$ \mathbf{x}(u, v) = \mathbf{m} + \frac1c\big( \mathbf{p}\sin cu - \mathbf{q}\cos cu \big) + v\,\mathbf{b} $$
Bu, ekseni $\mathbf{m} + v\mathbf{b}$ olan, yarıçapı $1/\lvert c \rvert$ olan silindirdir.
3. Madde 2'deki gibi $\mathbf{x}_v = \mathbf{b}$ sabit bir birim vektördür, $\mathbf{x}_u = \mathbf{T}(u)$ yalnızca $u$'ya bağlıdır, $\mathbf{N}$ yalnızca $u$'ya bağlıdır ve $\mathbf{T}' = e\mathbf{N}$, $\mathbf{N}' = -e\mathbf{T}$ olur. Yani $\boldsymbol{\gamma}(u) = \mathbf{x}(u, 0)$ ile $\mathbf{x}(u, v) = \boldsymbol{\gamma}(u) + v\mathbf{b}$ olur. $\langle \boldsymbol{\gamma}, \mathbf{b} \rangle' = \langle \mathbf{T}, \mathbf{b} \rangle = F = 0$ olduğundan $\boldsymbol{\gamma}$ eğrisi $\mathbf{b}$'ye dik bir düzlemde yatar. Birim hızlıdır ve $\mathbf{T}' = e\mathbf{N}$ olup $\mathbf{N}$ bu düzlemdeki bir birim vektördür, bu yüzden eğriliği $\lvert e(u) \rvert$'dur. $e(u) = u$ için yay uzunluğu $u$ olan noktadaki eğrilik $\lvert u \rvert$'dur ve eğri klotoittir.
:::

::: solution exr:egr-brioschi-compute
1. Hatalar şöyledir:

| $v$ | $h = 10^{-3}$ | $h = 10^{-4}$ | $h = 10^{-3}v$ |
|---|---|---|---|
| $1$ | $3.00 \cdot 10^{-6}$ | $3.16 \cdot 10^{-8}$ | $3.00 \cdot 10^{-6}$ |
| $0.1$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ | $3.00 \cdot 10^{-6}$ |
| $0.01$ | $3.13 \cdot 10^{-2}$ | $3.00 \cdot 10^{-4}$ | $3.00 \cdot 10^{-6}$ |

Bunlar $3(h/v)^2$ ile uyuşur. $(u, v) \mapsto (cu, cv)$ dönüşümü $E$ ve $G$'yi $1/c^2$ ile çarpar ve metriğin biçimini korur. $(0, cv)$ noktasında $ch$ adımlı dokuz örnek, $(0, v)$ noktasında $h$ adımlı örneklerin $c^2$'ye bölünmüş hâlidir ve `BrioschiK` formülü ikisi için de, yuvarlama farkıyla, aynı sayıyı verir. Yani hata yalnızca $h/v$'ye bağlıdır. $v = 0$ kenarının yakınında adım $v$ ile birlikte küçülmelidir.

2. Tam değer $K = 0.2633693$'tür. Hatalar şöyledir:

| $h_1$ | $h_2 = 10^{-2}$ | $h_2 = 10^{-3}$ | $h_2 = 10^{-4}$ |
|---|---|---|---|
| $10^{-3}$ | $2.1 \cdot 10^{-6}$ | $5.7 \cdot 10^{-8}$ | $8.1 \cdot 10^{-7}$ |
| $10^{-5}$ | $2.0 \cdot 10^{-6}$ | $5.1 \cdot 10^{-6}$ | $9.4 \cdot 10^{-4}$ |
| $10^{-7}$ | $3.4 \cdot 10^{-6}$ | $3.2 \cdot 10^{-4}$ | $5.5 \cdot 10^{-3}$ |

En iyi çift $h_1 = h_2 = 10^{-3}$'tür. `Induced`, $\mathbf{x}_u$ ve $\mathbf{x}_v$ değerlerini merkezî farklarla hesaplar; bu yüzden metrikte, noktayla pürüzsüz biçimde değişen $h_1^2$ mertebesinde bir hata ve pürüzsüz biçimde değişmeyen $\varepsilon/h_1$ mertebesinde bir yuvarlama hatası vardır. `BrioschiK` içindeki ikinci farklar ikinci parçayı $h_2^2$'ye böler, bu yüzden $\varepsilon/(h_1h_2^2)$ mertebesinde bir hata ortaya çıkar ve iki adım da küçüldükçe bu hata büyür. $h_2 = 10^{-2}$ için ikinci farkların $h_2^2$ hatası bundan daha büyüktür. @alg:gcv-curvatures algoritmasındaki şekil operatörü haritanın yalnızca iki türevini alır ve bu noktada $4.9 \cdot 10^{-9}$ hata verir. İndüklenmiş bir metriğin `BrioschiK` değeri ise fiilen haritanın üç türevini alır ve bu nedenle doğruluk kaybeder.
:::

::: solution exr:egr-lean
İlk örnekte `field_simp` ile iki tarafı $D = EG - F^2$ paydasına getirin ve payları `ring` ile karşılaştırın. Bu, @thm:egr-gauss-equation ispatındaki hesap ve ondan sonraki $e\,a_{12} - f\,a_{11} = FK$ özdeşliğidir. İkincisinde `Matrix.det_fin_three` iki determinantı açar ve `ring` işi bitirir.

```lean
example (E F G e f g : ℝ) (hD : E * G - F ^ 2 ≠ 0) :
    e * ((f * F - g * E) / (E * G - F ^ 2)) - f * ((e * F - f * E) / (E * G - F ^ 2))
        = -E * ((e * g - f ^ 2) / (E * G - F ^ 2)) ∧
      e * ((g * F - f * G) / (E * G - F ^ 2)) - f * ((f * F - e * G) / (E * G - F ^ 2))
        = F * ((e * g - f ^ 2) / (E * G - F ^ 2)) := by
  constructor
  · field_simp
    ring
  · field_simp
    ring

example (E G Eu Ev Gu Gv Evv Guu : ℝ) :
    Matrix.det !![-Evv / 2 - Guu / 2, Eu / 2, -Ev / 2; -Gu / 2, E, 0; Gv / 2, 0, G]
        - Matrix.det !![0, Ev / 2, Gu / 2; Ev / 2, E, 0; Gu / 2, 0, G]
      = -(Evv + Guu) * E * G / 2 + (Eu * Gu * G + Ev * Gv * E + Ev ^ 2 * G + Gu ^ 2 * E) / 4 := by
  simp [Matrix.det_fin_three]
  ring
```
:::
