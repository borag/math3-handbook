---
title: Çözümler
source: content/G3-curves-and-surfaces/12-constant-curvature/solutions.md
source_hash: "2d18b3d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ccs-revolution
1. $s = \pi/2$ için profilin hız vektörü $(\varphi', \psi') = (-\frac12, \frac{\sqrt3}{2})$'dir. Bu vektörün $(0, 1)$ eksen doğrultusuyla yaptığı açının kosinüsü $\frac{\sqrt3}{2}$'dir, bu yüzden açı $\pi/6$'dır.
2. Uçlar $s = \pm\operatorname{arsinh} 1$ noktalarındadır ve orada $\varphi = \cosh(\operatorname{arsinh} 1) = \sqrt{1 + 1} = \sqrt2$ olur.
3. $z \ge 0$ olan yarım, $\pi/2 \le v < \pi$ olan kısımdır. Orada $x = \sin v$ ve $\cos v = -\sqrt{1 - x^2}$ olur. Ayrıca $\tan\frac{v}{2} = (1 - \cos v)/\sin v = (1 + \sqrt{1 - x^2})/x$ ve bunun logaritması $\operatorname{arcosh}(1/x)$'tir, çünkü $\operatorname{arcosh} y = \log(y + \sqrt{y^2 - 1})$.
:::

::: answer chk:ccs-minding
1. Kuzey kutbundan çıkan geodezikler meridyenlerdir ve $\rho$ kutuptan olan açıdır. Nokta $(\sin\rho\cos\theta, \ \sin\rho\sin\theta, \ \cos\rho)$ biçimindedir ve metrik $d\rho^2 + \sin^2\rho\,d\theta^2$'dir. Yani $\sqrt{G} = \sin\rho$ olur. Bu, @eq:ccs-polar-metric denkleminin $K = 1$ durumudur.
2. Yarıçapı $2$ olan kürenin $K = \frac14$, birim kürenin $K = 1$ değerindedir. Theorema Egregium gereğince bir izometri $K$'yi korur.
3. Çember, kutupsal koordinatlarda $\rho = \text{sabit}$ eğrisidir ve uzunluğu $\int_0^{2\pi} \sqrt{G}\,d\theta = 2\pi\sinh\rho$'dur. Bu, düzlemdeki $2\pi\rho$ uzunluğundan büyüktür.
:::

::: answer chk:ccs-hyperbolic-plane
1. Doğru parçası üzerinde $v = 1$ olur, bu yüzden uzunluğu $\int_0^a du = a$'dır.
2. Merkez $(c, 0)$ iki noktaya da aynı uzaklıktadır, bu yüzden $c = 1$ olur. Geodezik, $(u - 1)^2 + v^2 = 2$ yarım çemberidir.
3. Alan $\pi - (\frac{\pi}{2} + \frac{\pi}{4} + \frac{\pi}{6}) = \pi - \frac{11\pi}{12} = \frac{\pi}{12}$'dir.
:::

::: answer chk:ccs-liebmann
1. Köşeleri çıkarılmış iğ kompakt değildir, köşeleriyle birlikte ise regüler bir yüzey değildir. Silindir kompakt değildir.
2. Burada $k_2 = \cos v/(2 + \cos v)$ en büyük değerini dış ekvator üzerindeki $v = 0$ noktasında alır; orada $k_2 = \frac13$ ve $K = k_1k_2 = \frac13$ olur. Lemma $k_2$'nin bir minimumunu ister, burada ise bir maksimum var. $k_2$'nin minimumu $v = \pi$ noktasındadır ve orada, lemmanın dediği gibi, $K = -1 \le 0$ olur.
3. $H$ sabit olsaydı elipsoit bir küre olurdu. Yani elipsoit üzerinde $H$ sabit değildir.
:::

::: answer chk:ccs-hilbert
1. Dördü de sağlanmaz. Koşul 3 için, $p \ne \mathbf{0}$ noktasından orijine doğru giden geodezik orijinde duran bir doğru parçasıdır, bu yüzden her $p$ için $\exp_p$ bütün $T_pS$ üzerinde tanımlı değildir.
2. $\theta$ sabit olsaydı $\theta_{uv} = 0$ olurdu, oysa $0 < \theta < \pi$ için $\sin\theta > 0$'dır.
3. $\mathbf{x}$ bir difeomorfizmadır, bu yüzden $\mathbf{x}^{-1}$ süreklidir ve kompakt dairesi $\mathbb{R}^2$'nin kompakt bir kümesine gönderir. Kompakt küme sınırlıdır, dolayısıyla bir karenin içinde kalır.
:::

::: answer chk:ccs-beyond
1. $v \to \pm\infty$ iken eğrilik $0$'a gider, bu yüzden bütün helikoit üzerinde $K \le -\delta$ olacak şekilde bir $\delta > 0$ yoktur.
2. @thm:gcv-compact-elliptic gereğince $C^2$ sınıfından kompakt bir yüzeyin $K > 0$ olan bir noktası vardır. Düz simidin izometrik görüntüsünün her noktasında, Theorema Egregium gereğince $K = 0$ olur.
3. Hayır. Her eğrinin uzunluğu $2\pi$'dir ve çemberin uzunluğu $2\pi r < 2\pi$'dir. Uzunluk, düzgün yakınsaklık altında sürekli değildir.
:::

## Alıştırmalar

::: solution exr:ccs-pseudosphere-curvature
1. Burada $\mathbf{x}_v = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ \cos^2 v/\sin v)$ olur, çünkü $-\sin v + 1/\sin v = \cos^2 v/\sin v$, ve $\mathbf{x}_\lambda = \sin v\,(-\sin\lambda, \ \cos\lambda, \ 0)$ olur. Yani $E = \cos^2 v + \cos^4 v/\sin^2 v = \cos^2 v/\sin^2 v = \cot^2 v$, $F = 0$ ve $G = \sin^2 v$'dir.
2. $\mathbf{N}$ vektörünün uzunluğu $1$'dir ve $\mathbf{N} \cdot \mathbf{x}_v = \cos^2 v - \cos^2 v = 0$, $\mathbf{N} \cdot \mathbf{x}_\lambda = 0$ olur. $\cos^2 v/\sin v$ ifadesinin türevi $-\cos v\,(1 + \sin^2 v)/\sin^2 v$'dir. Böylece
$$ e = \mathbf{x}_{vv} \cdot \mathbf{N} = -\sin v\cos v + \frac{\cos v\,(1 + \sin^2 v)}{\sin v} = \frac{\cos v}{\sin v} = \cot v . $$
Ayrıca $\mathbf{x}_{v\lambda} = \cos v\,(-\sin\lambda, \cos\lambda, 0)$ için $f = 0$ ve $\mathbf{x}_{\lambda\lambda} = -\sin v\,(\cos\lambda, \sin\lambda, 0)$ için $g = -\sin v\cos v$ bulunur.
3. $K = (eg - f^2)/(EG - F^2) = -\cos^2 v/(\cot^2 v\sin^2 v) = -1$.
:::

::: solution exr:ccs-tractrix-length
1. @sec:ccs-revolution kısmındaki $\boldsymbol{\beta}'$ formülüne göre $\lVert \boldsymbol{\beta}' \rVert = \lvert \cos v \rvert/\sin v$ ve $\int_{\pi/2}^{v} \cos t/\sin t\,dt = \log\sin v$ olur. Her iki yarıda da uzunluk $\lvert \log\sin v \rvert$'dir.
2. Nokta $v = 5\pi/6$'dır ve uzunluk $\log 2$'dir. Yükseklik $\cos\frac{5\pi}{6} + \log\tan\frac{5\pi}{12} = -\frac{\sqrt3}{2} + \log(2 + \sqrt3) \approx 0.451$'dir.
3. Burada $s = -\log\sin v$ ve $\tan\frac{v}{2} = \sin v/(1 + \cos v)$ olur. $\sin^2 v = (1 - \cos v)(1 + \cos v)$ ile
$$ s - z = -2\log\sin v + \log(1 + \cos v) - \cos v = -\log(1 - \cos v) - \cos v , $$
bulunur ve bu ifade $\cos v \to -1$ iken $-\log 2 + 1$ değerine gider. Yani traktris asimptotuna yaklaşır ve uzunluk, yükseklikten sabit bir miktar önde gider.
:::

::: solution exr:ccs-pseudosphere-area
1. @prop:ccs-pseudosphere önermesindeki haritada $\sqrt{EG - F^2} = e^{-s}$ olur, bu yüzden alan $\int_0^{2\pi}\int_0^\infty e^{-s}\,ds\,d\theta = 2\pi$'dir.
2. Yarıçap $\varphi = e^{-s}$'dir ve yükseklik $dz = \psi'\,ds = \sqrt{1 - e^{-2s}}\,ds$ kadar artar. $t = e^{-2s}$ ve $ds = -dt/(2t)$ ile
$$ \int_0^\infty \pi e^{-2s}\sqrt{1 - e^{-2s}}\,ds = \frac{\pi}{2}\int_0^1 \sqrt{1 - t}\,dt = \frac{\pi}{3} . $$
3. Yarım kürenin alanı $2\pi$, hacmi $\frac{2\pi}{3}$'tür. Yani iki yüzeyin alanı aynıdır ve psödoküre hacmin yarısını sınırlar.
:::

::: solution exr:ccs-half-circles
1. $u = 0$ ile birinci denklem sağlanır. $v = e^t$ için $v'' + (0 - v'^2)/v = e^t - e^{2t}/e^t = 0$ olur.
2. Evirme $w = 1/\bar z$'dir. $z = 1 + iy$ için $w = (1 + iy)/(1 + y^2)$ olur ve
$$ \Big\lvert w - \frac12 \Big\rvert^2 = \frac{(1 - y^2)^2 + 4y^2}{4(1 + y^2)^2} = \frac14 . $$
$y > 0$ için $w$ noktasında $\operatorname{Im} w > 0$ olur ve yarım çemberin her noktası bir $y > 0$ değerinden gelir.
3. $1$ kadar öteleme $u = 0$ geodezik doğrusunu $u = 1$ doğrusuna götürür, bu yüzden Madde 2'ye göre $\lvert z - \frac12 \rvert = \frac12$ yarım çemberi bir geodezik taşır. $2r$ ile homoteti onu merkezi $r$, yarıçapı $r$ olan yarım çembere götürür ve $a - r$ kadar öteleme merkezi $a$'ya taşır.
:::

::: solution exr:ccs-distance
1. $\boldsymbol{\alpha} = (u, v)$ olsun ve $[a, b]$ üzerinde yazalım. O zaman
$$ \int_a^b \frac{\sqrt{u'^2 + v'^2}}{v}\,dt \ge \int_a^b \frac{\lvert v' \rvert}{v}\,dt \ge \Big\lvert \int_a^b \frac{v'}{v}\,dt \Big\rvert = \log 2 . $$
Eşitlik $u' = 0$ ve $v' \ge 0$ için, yani düşey doğru parçasında sağlanır.
2. Geodezik, merkezi $(1, 0)$ ve yarıçapı $\sqrt2$ olan yarım çemberdir (@chk:ccs-hyperbolic-plane). $u = 1 + \sqrt2\cos\phi$ ve $v = \sqrt2\sin\phi$ ile noktalar $\phi = 3\pi/4$ ve $\phi = \pi/4$ değerlerindedir. Uzunluk elemanı $d\phi/\sin\phi$'dir, bu yüzden uzunluk
$$ \Big[ \log\tan\frac{\phi}{2} \Big]_{\pi/4}^{3\pi/4} = \log\frac{\tan(3\pi/8)}{\tan(\pi/8)} = \log\frac{\sqrt2 + 1}{\sqrt2 - 1} = 2\log(1 + \sqrt2) \approx 1.763 . $$
Yatay doğru parçasının uzunluğu $2$'dir, yani daha uzundur. Geodezik daha büyük $v$ değerlerine çıkar ve orada uzunluklar daha küçüktür.
:::

::: solution exr:ccs-spindle-axis
1. $z$ ekseni etrafındaki her $R$ dönmesi $\mathbf{p}$'yi sabit tutar ve $S$'yi $S$'ye götürür, bu yüzden $T_{\mathbf{p}}S$'yi kendisine götürür. Bütün bu dönmelerle sabit kalan, $\mathbf{0}$'dan geçen düzlem yatay düzlemdir, çünkü küçük bir açıyla dönme diğer her düzlemi oynatır.
2. $\mathbf{p}$ yakınında $S$, yatay teğet düzlemi üzerinde bir $z = h(x, y)$ grafiğidir ve $\mathbf{p}$'de $h_x = h_y = 0$ olur (@prop:rsf-local-graph). Profil, $x > 0$ için $z = h(x, 0)$ eğrisidir, bu yüzden birim teğeti $(1, 0)$'a gider ve $\lvert \varphi' \rvert \to 1$ olur. $C\cos s$ profili eksene $s = \pm\pi/2$ noktalarında ulaşır ve orada $\lvert \varphi' \rvert = C$ olur. Yani $C = 1$'dir.
3. İğin $C < 1$ değeri vardır, bu yüzden köşeleri regüler nokta olsaydı Madde 2 ile çelişirdi. @prop:rsf-cone önermesindeki koni örneğinde olduğu gibi, yüzey bir köşe yakınında, köşeden geçen hiçbir düzlem üzerinde bir grafik değildir.
:::

::: solution exr:ccs-angle-sum
1. $A$ ve $B$'den geçen geodezik $u = 0$ doğrusudur. $A$ ve $C$'den geçen yarım çemberin merkezi $u = \frac12$ orta dikmesi üzerindedir, bu yüzden merkezi $(\frac12, 0)$, yarıçapı $\frac{\sqrt5}{2}$'dir. $B$ ve $C$'den geçen yarım çemberin merkezi $(c, 0)$ için $c^2 + 4 = (1 - c)^2 + 1$ olur, yani $c = -1$ ve yarıçap $\sqrt5$'tir.
2. Bir yarım çemberin teğeti yarıçapa diktir ve $\mathbb{H}$ içindeki açılar Öklid açılarıdır. $A$'da yarıçap $(-\frac12, 1)$'dir, $C$ tarafındaki kenarın doğrultusu $(1, \frac12)$, $B$ tarafındaki kenarın doğrultusu $(0, 1)$'dir. Açının kosinüsü $\frac12/\sqrt{5/4} = 1/\sqrt5$'tir, yani açı $\arctan 2$'dir. $B$'de doğrultular $(0, -1)$ ve $(2, -1)$'dir ve kosinüs aynıdır. $C$'de doğrultular $(-1, \frac12)$ ve $(-1, 2)$'dir ve kosinüs $2/(\frac{\sqrt5}{2}\sqrt5) = \frac45$'tir.
3. $\alpha = \arctan 2$ olsun. O zaman $\tan 2\alpha = 4/(1 - 4) = -\frac43$, yani $2\alpha = \pi - \arctan\frac43$. Ayrıca $\arccos\frac45 = \arctan\frac34$. Alan
$$ \pi - 2\alpha - \arctan\frac34 = \arctan\frac43 - \arctan\frac34 = \arctan\frac{4/3 - 3/4}{1 + 1} = \arctan\frac{7}{24} \approx 0.284 . $$
:::

::: solution exr:ccs-minding-explicit
1. $w(s) = \tanh s + i\operatorname{sech} s$ olsun. O zaman $\lvert w \rvert = 1$ ve $w' = \operatorname{sech}^2 s - i\operatorname{sech} s\tanh s = -i\operatorname{sech} s\,w$ olur. Yani $dz = e^t w\,(dt - i\operatorname{sech} s\,ds)$ ve $\lvert dz \rvert^2 = e^{2t}(dt^2 + \operatorname{sech}^2 s\,ds^2)$ bulunur. $v = \operatorname{Im} z = e^t\operatorname{sech} s$ ile $\lvert dz \rvert^2/v^2 = \cosh^2 s\,dt^2 + ds^2$ elde edilir ve $dt = C\,d\theta$'dır.
2. Bir meridyenin $t$ değeri sabittir, bu yüzden $\lvert z \rvert = e^t$ yarım çemberinin bir yayına, yani bir geodeziğe gider. Bir paralelin $s$ değeri sabittir, bu yüzden orijinden çıkan bir ışının bir parçasına gider. En dar çember olan $s = 0$ paraleli $u = 0$ doğrusuna gider. $z$ noktası $t = \log\lvert z \rvert$ ve $w = z/\lvert z \rvert$ değerlerini belirler, bu yüzden dönüşüm $0 \le t < 2\pi C$ üzerinde bire birdir. $\theta = 0$ ve $\theta = 2\pi$ noktalarında $z(s, 2\pi) = e^{2\pi C}z(s, 0)$ olur.
3. $(0, 1)$'den geçen geodezikler $u = 0$ doğrusu ve $(0, 1)$'den geçen yarım çemberlerdir. Bunlardan ikisi yalnızca $(0, 1)$'de kesişir, $\mathbb{H}$'nin her noktası birinin üzerindedir ve hepsi her $t$ için tanımlıdır. Yani $(0, 1)$'de $\exp$ bire bir ve örtendir, geodezik kutupsal koordinatlar $(\rho, \phi)$ her $\rho > 0$ için vardır ve metrik, @eq:ccs-polar-metric eşitliğindeki $d\rho^2 + \sinh^2\rho\,d\phi^2$'dir. $(s, \theta) \mapsto (\rho, \phi) = (s, C\theta)$ dönüşümü bir yerel izometridir. $2\pi C \le 2\pi$ olduğunda $0 \le \theta < 2\pi$ üzerinde bire birdir; bu, bütün koni türleri için geçerlidir, çünkü onların $C < 1$ değeri vardır. Görüntü, $(0, 1)$ etrafında $2\pi C$ açılı bir daire dilimidir ve iki kenarı $(0, 1)$ etrafında bir dönmeyle yapıştırılır.
:::

::: solution exr:ccs-codazzi-lines
1. $F = 0$ için Christoffel sembolleri $\Gamma^1_{12} = E_v/2E$, $\Gamma^2_{11} = -E_v/2G$, $\Gamma^1_{22} = -G_u/2E$ ve $\Gamma^2_{12} = G_u/2G$'dir. $f = 0$ ile Codazzi-Mainardi denklemleri $e_v = e\Gamma^1_{12} - g\Gamma^2_{11}$ ve $-g_u = e\Gamma^1_{22} - g\Gamma^2_{12}$ olur ve bunlar @eq:ccs-codazzi-lines denklemleridir. $e = k_1E$ ile birincisi $(k_1)_vE + k_1E_v = \frac12 E_v(k_1 + k_2)$ olur, yani $(k_1)_vE = -\frac12 E_v(k_1 - k_2)$. $g = k_2G$ ile ikincisi $(k_2)_uG = \frac12 G_u(k_1 - k_2)$ olur.
2. $(\bar u, \bar v)$ haritasında $\bar E = 1$, $\bar G = (2 + \cos\bar u)^2$, $k_1 = 1$ ve $k_2 = \cos\bar u/(2 + \cos\bar u)$'dur. Birinci formül $0 = 0$ der. İkincisi için $\bar G_{\bar u} = -2\sin\bar u\,(2 + \cos\bar u)$, $(k_2)_{\bar u} = -2\sin\bar u/(2 + \cos\bar u)^2$ ve $k_1 - k_2 = 2/(2 + \cos\bar u)$'dur. Böylece
$$ \frac{2\bar G\,(k_2)_{\bar u}}{k_1 - k_2} = 2(2 + \cos\bar u)^2 \cdot \frac{-2\sin\bar u}{(2 + \cos\bar u)^2} \cdot \frac{2 + \cos\bar u}{2} = -2\sin\bar u\,(2 + \cos\bar u) = \bar G_{\bar u} . $$
3. Kürenin her noktası göbek noktasıdır, bu yüzden $k_1 > k_2$ sağlanmaz. O zaman @eq:ccs-ev-gu denklemini sağlayan, eğrilik çizgileriyle kurulmuş bir harita yoktur ve ispat başlamaz.
:::

::: solution exr:ccs-net-angles
1. $\mathbf{x}(u_1, v_1)$ noktasında iki kenar $\mathbf{x}_u$ ve $\mathbf{x}_v$ doğrultularında çıkar ve aralarındaki açı $\theta_{11}$'dir. $\mathbf{x}(u_2, v_1)$ noktasında $-\mathbf{x}_u$ ve $\mathbf{x}_v$ doğrultularında çıkarlar ve açı $\pi - \theta_{21}$'dir. $\mathbf{x}(u_2, v_2)$ noktasında doğrultular $-\mathbf{x}_u$ ve $-\mathbf{x}_v$'dir ve açı $\theta_{22}$'dir, $\mathbf{x}(u_1, v_2)$ noktasında ise doğrultular $\mathbf{x}_u$ ve $-\mathbf{x}_v$'dir ve açı $\pi - \theta_{12}$'dir.
2. Toplam $2\pi + \theta_{11} - \theta_{21} + \theta_{22} - \theta_{12} = 2\pi + A$'dır. Düzlemde toplam $2\pi$'dir. $K = -1$ olan bir yüzeyde kenarları geodezik olan bir dörtgenin toplamı $2\pi - A$'dır, bu yüzden ağın kenarları geodezik değildir.
3. Dış açılar, iç açıların $\pi$'ye tümleyenleridir ve toplamları $4\pi - (2\pi + A) = 2\pi - A$'dır, ayrıca $\iint K\,dA = -A$'dır. Böylece $\oint \kappa_g\,ds - A + 2\pi - A = 2\pi$ olur ve $\oint \kappa_g\,ds = 2A$ bulunur.
:::

::: solution exr:ccs-sine-gordon-gauss
1. $E = 1$ olduğundan $\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u = 0$ ve $\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v = -\theta_u\sin\theta$ olur. $\mathbf{x}_{uu} = a\mathbf{x}_u + b\mathbf{x}_v + e\mathbf{N}$ yazalım ve $e = 0$ olsun. O zaman $a + b\cos\theta = 0$ ve $a\cos\theta + b = -\theta_u\sin\theta$ olur, yani $b\sin^2\theta = -\theta_u\sin\theta$, $b = -\theta_u/\sin\theta$ ve $a = \theta_u\cot\theta$. $\mathbf{N}_u = c\mathbf{x}_u + d\mathbf{x}_v$ için $\mathbf{N}_u \cdot \mathbf{x}_u = -e = 0$ ve $\mathbf{N}_u \cdot \mathbf{x}_v = -f = -\sin\theta$ olur. Aynı adımlar $d = -1/\sin\theta$ ve $c = \cot\theta$ verir.
2. @eq:ccs-frame ile $(\mathbf{x}_{uv})_u = \theta_u\cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{N}_u = \cos\theta\,\mathbf{x}_u - \mathbf{x}_v + \theta_u\cos\theta\,\mathbf{N}$ olur. $(\mathbf{x}_{uu})_v$ ifadesinde $\theta_u$'nun türevi $\theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta)$ verir. Diğer terimler $\theta_u$ ile çarpılmış
$$ -\frac{\theta_v}{\sin^2\theta}\,\mathbf{x}_u + \cot\theta\,\mathbf{x}_{uv} + \frac{\theta_v\cos\theta}{\sin^2\theta}\,\mathbf{x}_v - \frac{\mathbf{x}_{vv}}{\sin\theta} , $$
ifadesidir ve $\mathbf{x}_{uv} = \sin\theta\,\mathbf{N}$ ile $\mathbf{x}_{vv} = \theta_v(\cot\theta\,\mathbf{x}_v - \mathbf{x}_u/\sin\theta)$ kullanılınca bu $\cos\theta\,\mathbf{N}$ olur. Yani $(\mathbf{x}_{uu})_v = \theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta) + \theta_u\cos\theta\,\mathbf{N}$ bulunur. İki vektör eşittir ve $\mathbf{x}_v$ boyunca bileşenleri $-\theta_{uv}/\sin\theta = -1$ verir.
:::

::: solution exr:ccs-pseudosphere-net
1. Burada $\psi' = \sqrt{1 - e^{-2s}}$ olur, bu yüzden $k_p = \sqrt{V^2 - 1}$ ve $k_m = -1/\sqrt{V^2 - 1}$'dir. Haritada $\mathrm{II} = k_m\,ds^2 + k_p\varphi^2\,d\lambda^2$ olur ve $\mathrm{II} = 0$ denklemi $(d\lambda/ds)^2 = V^2/(V^2 - 1) = 1/(1 - e^{-2s})$ verir. $ds = dV/V$ ile bu $d\lambda = \pm dV/\sqrt{V^2 - 1}$ olur, yani $\lambda = c \pm \operatorname{arcosh} V$.
2. Eğri boyunca $d\sigma^2 = ds^2 + V^{-2}\,d\lambda^2 = ds^2\,V^2/(V^2 - 1)$ olur, bu yüzden $d\sigma = dV/\sqrt{V^2 - 1}$ ve $V = 1$'den itibaren uzunluk $\operatorname{arcosh} V$'dir. Meridyenin birim teğeti $\mathbf{x}_s$'dir, bu yüzden $\cos\alpha = ds/d\sigma = \sqrt{V^2 - 1}/V$ ve $\sin\alpha = 1/V$ olur.
3. $\lambda = c + \operatorname{arcosh} V$ eğrisi üzerinde $v = c/2$ sabittir ve $du = -d\operatorname{arcosh} V = -d\sigma$ olur. $\lambda = c - \operatorname{arcosh} V$ eğrisi üzerinde $u = -c/2$ sabittir ve $dv = -d\sigma$ olur. Yani $u$ ve $v$ yay uzunluklarıdır ve $u + v = -\operatorname{arcosh} V$ olur. $\mathbf{x}_u$ ve $\mathbf{x}_v$ vektörlerinin ikisi de kenara doğru bakar ve meridyenin iki yanında meridyenle $\alpha$ açısı yaparlar, bu yüzden $\theta = 2\alpha$ olur. O zaman $\sin\frac{\theta}{2} = 1/V = \operatorname{sech}(u + v)$ olur ve bu, @ex:ccs-kink örneğindeki kink'in değeridir. İki yarım açı da $(0, \pi/2)$ aralığındadır, bu yüzden açılar eşittir.
4. $(u, v)$ haritasında psödoküre için $E = G = 1$, $F = \cos\theta$, $e = g = 0$ ve bir normal için $f = \sin\theta$ olur, çünkü $K = -1$ iken $f^2 = EG - F^2$'dir. Kink'in yüzeyi, bağlantılı olan $u + v < 0$ yarı düzleminde aynı altı katsayıya sahiptir. @thm:egr-bonnet-unique gereğince ikisi bir rijit hareketle ayrılır.
:::

::: solution exr:ccs-compute-net
1. $z = uv$ ile $\theta_u = v\,g'(z)$ ve $\theta_{uv} = g'(z) + z\,g''(z)$ olur. $z = 0$ noktasında denklem $g'(0) = \sin g(0) = 1$ verir.
2. Program $\theta(1, 1) \approx 2.51883$ verir ve Madde 1'deki adi diferansiyel denklem aynı değeri beş basamağa kadar verir. Köşegen üzerinde $\theta$, $\pi$ değerine $u = v \approx 1.364$ noktasında, yani $uv \approx 1.862$ olduğunda ulaşır. $uv \approx 1.862$ eğrisinin ötesinde yüzey yoktur, çünkü @alg:ccs-surface $0 < \theta < \pi$ ister ve yüzeyin orada bir kenarı vardır.
3. $v = 0$ doğrusu üzerinde $\theta = \pi/2$ sabittir, bu yüzden $\theta_u = 0$ olur ve @eq:ccs-frame gereğince $\mathbf{x}_{uu} = 0$ olur. Yani $\mathbf{x}_u$ sabittir ve eğri bir doğru parçasıdır. Aynısı $u = 0$ için de geçerlidir ve iki doğru parçası $\theta(0, 0) = \pi/2$ açısıyla kesişir. Program $\mathbf{x}(1.2, 0) = (1.2, 0, 0)$ ve $\mathbf{x}(0, 1.2) = (0, 1.2, 0)$ değerlerini yuvarlama payıyla verir ve örneklenen noktalarda $\lvert K + 1 \rvert < 4 \cdot 10^{-4}$ olur. Demek ki $K = -1$ olan bir yüzey, asimptotik eğriler olan doğrular içerebilir.
:::

::: solution exr:ccs-lean
İki sınır, sekiz hipotezin toplamlarıdır, bu yüzden `linarith` onları ispatlar. Özdeşlik, `ring_nf` komutu $2 \cdot (x/2)$ ifadesini $x$ olarak yazdıktan sonra $x/2$ için `Real.sin_two_mul` ile gelir.

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  refine ⟨by linarith, by linarith, fun x => ?_⟩
  rw [← Real.sin_two_mul]
  ring_nf
```

Üst sınır $a < \pi$, $d < \pi$, $b > 0$ ve $c > 0$ eşitsizliklerini kullanır. Alt sınır $a > 0$, $d > 0$, $b < \pi$ ve $c < \pi$ eşitsizliklerini kullanır.
:::

::: solution exr:ccs-minding-source
@thm:ccs-minding teoreminde $\bar p$ noktası $\bar S$ üzerinde serbesttir ve bu iki parametre verir. Sabit $p$ ve $\bar p$ için $L$ doğrusal izometrileri düzlemin dönmeleri ve yansımalarıdır, yani bir açı ve bir yönlendirme seçimi. Böylece $p$ komşuluğunun $\bar S$ içine izometrileri üç parametreli bir aile oluşturur; tıpkı düzlemin rijit hareketleri ve kürenin dönmeleri gibi. “Sonsuz çok biçimde” ifadesinin anlamı budur. Eğriliği sabit olmayan yüzeyler için aile daha küçüktür, çünkü bir izometri her $K = c$ eğrisini aynı değere sahip bir eğriye götürmelidir. Traktrisin dönel yüzeyi, @thm:ccs-revolution teoremindeki $\varphi = e^{-s}$ durumudur. @eq:ccs-profile doğrusal olduğundan, $K = -1$ olan her dönel yüzey üç türden birindedir ve Minding'in örnekleri bunların arasındadır.
:::

::: solution exr:ccs-beltrami-source
1. $u = 0$ doğrusu $\gamma$'nın merkezinden geçer, bu yüzden $\gamma$'yı $(0, 1)$ noktasında dik açıyla keser. $(0, 1)$ noktasından $P$'ye onun boyunca uzaklık, @exr:ccs-distance gereğince $\log(e^\delta/1) = \delta$'dır.
2. Geodezik, $P$ ve $(1, 0)$'dan geçen ve merkezi $u$ ekseni üzerinde $(c, 0)$ olan bir yarım çemberdir. O zaman $(1 - c)^2 = c^2 + e^{2\delta}$ olur, yani $c = (1 - e^{2\delta})/2 < 0$. $P$'deki yarıçapın doğrultusu $(\lvert c \rvert, e^\delta)$'dir ve $(1, 0)$'a doğru teğetin doğrultusu $(e^\delta, -\lvert c \rvert)$'dir. Bunun aşağı doğru düşeyle yaptığı $\Delta$ açısı için $\tan\Delta = e^\delta/\lvert c \rvert = 2/(e^\delta - e^{-\delta}) = 1/\sinh\delta$ olur. $t = e^{-\delta}$ ile $\tan 2\arctan t = 2t/(1 - t^2) = 1/\sinh\delta$ de aynıdır, yani $\tan\frac{\Delta}{2} = e^{-\delta}$. $P$'den geçen ve aşağı doğru düşeyle daha küçük açı yapan geodezikler $\gamma$'yı keser, daha büyük açı yapanlar kesmez.
3. @ex:ccs-pseudosphere-map gereğince psödoküre, $\mathbb{H}$'nin $v > 1$ bölgesine karşılık gelir ve bu bölge bütün düzlemin bir parçasıdır. $\Phi$ dönüşümü her $k$ tam sayısı için $\Phi(u + 2\pi k, v) = \Phi(u, v)$ eşitliğini sağlar, bu yüzden psödokürenin her noktası bu bölgenin sonsuz çok noktasına karşılık gelir.
:::

::: solution exr:ccs-liebmann-source
1. $S_t$, $S_0$ birim küresinin bir bükülmesi olsun. Her $S_t$, $S_0$'a izometriktir, bu yüzden kompakt ve bağlantılıdır ve Theorema Egregium (@thm:egr-theorema-egregium) gereğince $K = 1$ olur. @thm:ccs-liebmann gereğince yarıçapı $1$ olan bir küredir, yani $S_0$'dan bir rijit hareketle ayrılır. Demek ki bükülme biçimi değiştirmez.
2. $P$, birim kürenin bir $s_0 < \pi/2$ ve $\beta < 2\pi$ için $\lvert s \rvert < s_0$ ve $0 < \lambda < \beta$ olan parçası olsun. $\beta/2\pi < C < 1/\sin s_0$ için @ex:ccs-spindle örneğindeki $\boldsymbol{\sigma}(s, \lambda) \mapsto \mathbf{x}(s, \lambda/C)$ dönüşümü, $P$'yi $C$ parametreli iğin ya da şişkinin bir parçasına götüren bir izometridir. $C$, $1$'den uzaklaştıkça bu parçalar $P$'yi bükerler. $s = 0$ noktasında meridyenin eğriliği $C$'dir, bu yüzden $C \ne 1$ için parça $P$'ye eş değildir.
3. @thm:gcv-compact-elliptic gereğince her kompakt yüzeyin $K > 0$ olan bir noktası vardır. Yani kompakt bir yüzeyin sabit eğriliği bir $r > 0$ için $1/r^2$'dir. $1/r$ ile homoteti $K = 1$ verir ve @thm:ccs-liebmann gereğince yüzey yarıçapı $r$ olan bir küredir.
:::

::: solution exr:ccs-hilbert-source
1. Adım 1 ve Adım 2 yalnızca birinci temel formu kullanır; @thm:ccs-hadamard ve @eq:ccs-polar-metric üzerinden gider. Adım 3, $\mathbb{R}^3$ içine dönüşümü kullanır: asimptotik eğriler ikinci temel formdan gelir ve @lem:ccs-global-net lemması onlara ihtiyaç duyar. Adım 4, bu ağ için @prop:ccs-net-area önermesini kullanır. $\mathbb{H}$ düzlemi $K = -1$ ile tamdır (@thm:ccs-hyperbolic-geodesics) ve asimptotik ağı yoktur, bu yüzden ispat Adım 3'te durur.
2. Haritaları pürüzsüz olan, @def:rsf-regular-surface anlamında regüler bir yüzey ister. İspat, haritaların türevlerini Codazzi-Mainardi denklemlerinde ve $K$ formüllerinde yalnızca sabit bir mertebeye kadar kullanır.
3. Meridyenler yay uzunluğu $s$ olan geodeziklerdir ve $s_1$ paralelinden çıkan bir meridyen, $s_1$ uzunluğundan sonra $s = 0$ kenarına ulaşır. Yani her $p$ için, $p$'den meridyen boyunca aşağı giden geodezik her $t$ için tanımlı değildir, @thm:ccs-hopf-rinow teoremindeki Koşul 3 sağlanmaz ve psödoküre tam değildir. @exr:ccs-pseudosphere-net gereğince $k_m = -1/\sqrt{V^2 - 1}$ asli eğriliği kenarda $-\infty$'a gider. Regüler bir yüzeyde asli eğrilikler, @prop:gcv-principal-from-kh gereğince süreklidir, bu yüzden her noktanın yakınında sınırlıdır. Yani hiçbir regüler yüzey psödoküreyi ve onun bir kenar noktasını birlikte içermez.
:::

::: solution exr:ccs-flat-torus-source
1. @thm:gcv-compact-elliptic gereğince kompakt bir regüler yüzeyin $K > 0$ olan bir noktası vardır. Düz simidin izometrik görüntüsünde Theorema Egregium gereğince $K = 0$ olur. Makaledeki gömme yalnızca $C^1$ sınıfındandır. Gauss eğriliği ikinci türevler ister, bu yüzden iki teorem de ona uygulanamaz.
2. $c\,\ell^2$ terimi, rankı $1$ olan bir kuadratik formdur. $\ell = 0$ olan doğrultuda $0$'dır ve $\varepsilon(du^2 + dv^2)$ öyle değildir. Yani tek bir oluk bu kusuru düzeltemez. Sabit doğrultulardaki üç doğrusal formun kareleri, $du$ ve $dv$ cinsinden kuadratik formların üç boyutlu uzayını gerer. Dolayısıyla verilen bir kusura yakın pozitif bir kusur, $c > 0$ olan üç böyle terimin toplamıdır ve yazarlar her aşamada üç doğrultuda oluklandırır.
3. Limit $C^1$ sınıfındandır, bu yüzden her noktada bir teğet düzlemi vardır ve normali süreklidir. Her aşama daha küçük boyutlu oluklar ekler, bu yüzden normal bütün ölçeklerde salınır. Türevi yoktur ve görüntüsü fraktal bir görünüme sahiptir.
:::
