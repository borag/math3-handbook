---
title: Çözümler
source: content/G3-curves-and-surfaces/02-global-plane-curves/solutions.md
source_hash: "93e07edc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gpc-signed
1. $(t, t^2)$ için $\boldsymbol{\gamma}' = (1, 2t)$ ve $\boldsymbol{\gamma}'' = (0, 2)$ olur, bu yüzden determinant $2$'dir ve hızın $1$ olduğu $t = 0$ noktasında $\kappa_s = 2$ bulunur. $(t, -t^2)$ için değer $-2$'dir: birinci parabol sola, ikincisi sağa döner.
2. $\theta(s) = \arctan s$ olduğundan $\mathbf{e}(\theta) = (1, s)/\sqrt{1 + s^2}$ bulunur. Sonra $\int_0^s du/\sqrt{1 + u^2} = \operatorname{arsinh} s$ ve $\int_0^s u\,du/\sqrt{1 + u^2} = \sqrt{1 + s^2} - 1$ olur. $x = \operatorname{arsinh} s$ ile $s = \sinh x$ ve $y = \cosh x - 1$ elde ederiz.
3. $k$ tam sayıları için $0.3 + 2\pi k$ değerleri, çünkü iki açı fonksiyonu $2\pi$'nin sabit bir katı kadar farklıdır.
:::

::: answer chk:gpc-rotation-index
1. $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-3\sin t, -\cos t), (-3\cos t, \sin t)\big) = -3$ olur, bu yüzden her yerde $\kappa_s < 0$ ve @eq:gpc-index-integral gereğince indeks negatiftir. Eğri, indeksi $1$ olan $(3\cos t, \sin t)$ eğrisinin $x$ eksenine göre yansımasıdır, bu yüzden indeks $-1$'dir.
2. $2\pi n = \int_0^{10} \kappa_s\,ds \le 5 < 2\pi$ olduğundan $n < 1$ bulunur ve $n$ bir tam sayıdır.
3. $u = 0$ için eğri $\mathbf{0}$ sabit noktasıdır ve $\boldsymbol{\gamma}_0' = \mathbf{0}$ olur, bu yüzden regüler değildir.
:::

::: answer chk:gpc-turning-tangents
1. Sekiz şekli orijinden iki kez geçer: $t = 0$ ve $t = \pi$ anlarında. Bu yüzden $\Delta$ içinde köşegen dışında bir noktada $\boldsymbol{\beta}(s_2) = \boldsymbol{\beta}(s_1)$ olur, @eq:gpc-secant içindeki üçüncü durum $0$'a böler ve @lem:gpc-secant bozulur.
2. @thm:gpc-hopf gereğince indeks $\pm 1$'dir ve @eq:gpc-index-integral gereğince işareti $\int \kappa_s\,ds > 0$ ile aynıdır.
3. Saat yönünde dolaşılan bir kare her köşede $\pi/2$ kadar sağa döner, bu yüzden her $\varepsilon_i = -\pi/2$ olur. Kenarlar dönmez ve toplam $4 \cdot (-\pi/2) = -2\pi$ olur.
:::

::: answer chk:gpc-convex
1. Eğri basittir ve $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-\sin t, 2\cos t), (-\cos t, -2\sin t)\big) = 2 > 0$ olur, bu yüzden $\kappa_s > 0$ ve eğri dışbükeydir.
2. Doğru parçalarında $\kappa_s = 0$'dır. Her yarım çemberde $\pi$ uzunluğu boyunca $\kappa_s = 1$'dir. Toplam $2\pi$ olur; @cor:gpc-plane-total dışbükey bir eğri için bunu öngörür, oysa eğri yalnızca $C^1$ sınıfındandır.
3. @thm:gpc-fenchel gereğince $2\pi \le \int_0^L \kappa\,ds \le L$ bulunur.
:::

::: answer chk:gpc-isoperimetric
1. Dikdörtgende $A = 2$, $L = 6$ ve $Q = 8\pi/36 = 2\pi/9 \approx 0.698$ olur. Eşkenar üçgende $Q_3 = \pi/(3\tan(\pi/3)) = \pi/(3\sqrt3) \approx 0.605$ olur.
2. $A \le L^2/4\pi = 10\,000/4\pi \approx 795.8$ m² olur ve bu değere yarıçapı $50/\pi \approx 15.9$ m olan bir çemberle ulaşılır.
3. $x(0) = r$ ve $x(s_1) = -r$ değerleri $\bar y$'yi sürekli yapar, çünkü iki geçiş noktasında da $\bar y = 0$'dır. Ayrıca iki integrali $F(r) - F(-r) = \pi r^2/2$'ye eşit yaparlar.
:::

::: answer chk:gpc-four-vertex
1. İki komşu tepe noktası arasında $\kappa_s'$ süreklidir ve $0$ değildir, bu yüzden tek bir işareti vardır. Eğri boyunca bir tur atınca işaret başlangıç değerine döner, bu yüzden değişim sayısı çifttir.
2. $b > 1$ için indeks $1$'dir, çünkü $\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$ ve $b + e^{it}$ sağ yarı düzlemde kalır. @eq:gpc-limacon-curvature içindeki payın en küçük değeri $t = \pi$ için $b^2 - 3b + 2 = (b - 1)(b - 2)$'dir. Demek ki limaçon ancak ve ancak $b > 2$ ise bir ovaldir.
3. $(t, t^4)$ için $\kappa_s = 12t^2/(1 + 16t^6)^{3/2}$ ve $d\kappa_s/dt = 24t(1 - 56t^6)/(1 + 16t^6)^{5/2}$ olur. Tepe noktaları $t = 0$ ve $t = \pm 56^{-1/6}$ değerlerindedir. Eğri kapalı değildir, bu yüzden teorem onun hakkında bir şey söylemez.
:::

::: answer chk:gpc-numeric
1. Her köşede $\mathbf{a}$ ve $\mathbf{b}$ ortogonaldir ve $\det(\mathbf{a}, \mathbf{b}) = 1$ olur, bu yüzden her dönme açısı $\pi/2$'dir. Toplam $2\pi$ olur ve program $1$ ve $1$ döndürür.
2. $n = 2$ ile çokgen, $(1, 0)$ noktasından $(-1, 0)$ noktasına gidip geri dönen doğru parçasıdır. Her köşede $\mathbf{b} = -\mathbf{a}$ olur, bu yüzden dönme açısı $\pi$'dir, yani bir sivri noktadır ve $-\pi$ de aynı işi görürdü. Gerçek teğet iki örnek arasında $\pi$ kadar döner ve örnek, dönüşün yönü hakkında bilgi taşımaz.
3. Elipsin içine çizilmiş çokgenin alanı $\frac{n}{2}ab\sin(2\pi/n) = \pi ab\big(1 - \frac{2\pi^2}{3n^2} + \dots\big)$ olur, bu yüzden hata $1/n^2$ gibi azalır. $4000$ nokta için hata yaklaşık $2.6 \times 10^{-6}$'dır.
:::

## Alıştırmalar

::: solution exr:gpc-ellipse-vertices
@eq:gpc-ellipse-curvature gereğince en büyük değer, uzun eksenin uçları $(\pm a, 0)$ noktalarında $a/b^2$'dir. En küçük değer $(0, \pm b)$ noktalarında $b/a^2$'dir. Oradaki oskülatör çemberlerin yarıçapları $b^2/a$ ve $a^2/b$'dir. İki değerin oranı $a^3/b^3$'tür, bu yüzden $a/b = 4^{1/3} \approx 1.587$ olduğunda oran $4$ olur.
:::

::: solution exr:gpc-limacon-index
Karmaşık gösterimde $\boldsymbol{\gamma} = be^{it} + \frac12(e^{2it} + 1)$ olur, bu yüzden $\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$ bulunur. $b = 2$ için $2 + e^{it}$ çarpanı, $2$ merkezli $1$ yarıçaplı dairenin içindedir ve esas argümanı sürekli olup uçlarda eşit değerler alır. $ie^{it}$ çarpanı bir kez döner, bu yüzden indeks $1$'dir. $b = \frac12$ için $\boldsymbol{\gamma}' = ie^{2it}(1 + \frac12 e^{-it})$ ifadesi, @ex:gpc-index-examples örneğindeki gibi $2$ verir.

Teğet, $y' = 0$ olan yerde yataydır. Burada $y = b\sin t + \frac12\sin 2t$ olduğundan $y' = 2\cos^2 t + b\cos t - 1$ ve $\cos t = (-b \pm \sqrt{b^2 + 8})/4$ bulunur. $b = 2$ için yalnızca $\cos t = (\sqrt3 - 1)/2 \approx 0.366$ mümkündür ve bu, $t \approx \pm 1.196$ noktalarında gerçekleşir. $b = \frac12$ için $0.593$ ve $-0.843$ köklerinin ikisi de mümkündür ve bunlar $t \approx \pm 0.936$ ile $t \approx \pm 2.574$ olan dört noktadadır.
:::

::: solution exr:gpc-rounded-triangle
1. $P$'nin her kenarı üzerinde $C_\rho$ eğrisi, o kenarın dış normali boyunca $\rho$ kadar dışarı kaydırılmış hâlidir. Her köşenin çevresinde, bir kenarın normalinden sonraki kenarın normaline giden $\rho$ yarıçaplı bir yaydır. Yani yayın açısı köşenin $\varepsilon_i$ dış açısıdır. Birleşim noktalarında iki parçanın da teğeti aynı normale ortogonaldir, bu yüzden $C_\rho$ eğrisi $C^1$ sınıfındandır. Yaylarda $\kappa_s = 1/\rho$ ve uzunluklar $\rho\varepsilon_i$'dir, bu yüzden toplam eğrilik @ex:gpc-polygon-angles gereğince $\sum \varepsilon_i = 2\pi$ olur. $C_\rho$'nun her teğet doğrusu $\mathbf{x} \cdot \mathbf{u} = c + \rho$ doğrusudur; burada $P$, $\mathbf{x} \cdot \mathbf{u} \le c$ yarı düzleminde yer alır ve $\mathbf{u}$ bir kenarın ya da bir köşenin birim normalidir. Bu durumda $P$'ye $\rho$ kadar yakın bütün noktalar $\mathbf{x} \cdot \mathbf{u} \le c + \rho$ koşulunu sağlar, bu yüzden $C_\rho$ dışbükeydir.
2. Doğru parçalarının toplam uzunluğu $p$, yayların toplam uzunluğu $\rho\sum\varepsilon_i = 2\pi\rho$'dur. Bölge; $P$'den, her kenarın üzerindeki $\rho$ genişlikli birer dikdörtgenden (toplam alanları $p\rho$) ve her köşedeki $\varepsilon_i$ açılı birer daire diliminden (toplam alanları $\frac12\rho^2\sum\varepsilon_i = \pi\rho^2$) oluşur.
3. $p = 4$ ve $a = 1$ ile $L^2 - 4\pi A = (4 + 2\pi\rho)^2 - 4\pi(1 + 4\rho + \pi\rho^2) = 16 - 4\pi > 0$ olur ve bu her $\rho$ için geçerlidir.
:::

::: solution exr:gpc-reflection-sign
1. $Q$'nun ilk sütunu bir $\mathbf{e}(\alpha)$ birim vektörüdür, ikinci sütunu ona ortogonal bir birim vektördür, yani $\pm J\mathbf{e}(\alpha)$. Bu yüzden $Q$, $\det Q = 1$ olan $R_\alpha$ dönmesidir ya da $S = \operatorname{diag}(1, -1)$ ile $\det Q = -1$ olan $R_\alpha S$'dir. Dönmeler, kendisi de bir dönme olan $J$ ile değişimlidir ve doğrudan hesapla $SJ = -JS$ olur. Bu yüzden $QJ = (\det Q)\,JQ$ olur.
2. $\tilde{\mathbf{T}} = Q\mathbf{T}$ ve $\tilde{\mathbf{T}}' = Q\mathbf{T}' = \kappa_s QJ\mathbf{T} = (\det Q)\kappa_s\,JQ\mathbf{T} = (\det Q)\kappa_s\,J\tilde{\mathbf{T}}$ olur.
3. $Q = R_\alpha S$ için $Q\mathbf{e}(\theta) = \mathbf{e}(\alpha - \theta)$ olur. Bu yüzden $\theta$ eğrinin bir açı fonksiyonuysa, $\alpha - \theta$ onun yansımasının bir açı fonksiyonudur ve değişimi $-(\theta(b) - \theta(a))$ olur. Bu argüman yalnızca $C^1$ sınıfını gerektirir.
:::

::: solution exr:gpc-rectangle-ratio
1. $A = ab$ ve $L = 2(a + b)$ olduğundan $Q = 4\pi ab/4(a + b)^2 = \pi ab/(a + b)^2$ bulunur. $4ab \le (a + b)^2$ olduğundan ve eşitlik yalnızca $a = b$ için sağlandığından, en büyük oran karededir: $\pi/4$.
2. Bir daire dışbükeydir, bu yüzden eğri $R$ yarıçaplı kapalı bir dairenin içindeyse, sınırladığı bölge de dairenin içindedir ve $A \le \pi R^2$ olur. Eğrinin her noktası, eğrinin sabit bir $\mathbf{p}$ noktasına en çok $L/2$ uzunluğunda bir yayla bağlanır ve kiriş yaydan uzun değildir. Bu yüzden eğri, $\mathbf{p}$ merkezli $L/2$ yarıçaplı dairenin içindedir.
:::

::: solution exr:gpc-closed-condition
1. $\boldsymbol{\beta}$ periyodu $L$ olan kapalı bir eğriyse $\mathbf{e}(\theta(L)) = \mathbf{T}(L) = \mathbf{T}(0) = \mathbf{e}(\theta(0))$ olur, bu yüzden $\int_0^L \kappa = \theta(L) - \theta(0) \in 2\pi\mathbb{Z}$ bulunur.
2. $\kappa = 0$ için integral $0$'dır, ama $\boldsymbol{\beta}(s) = \mathbf{p}_0 + s\,\mathbf{e}(\theta_0)$ bir doğrudur.
3. $\kappa$'nın periyodu $L$ olduğundan her $s$ için $\theta(s + L) - \theta(s) = \int_0^L \kappa$ olur. Bu $2\pi n$ ise $\mathbf{e}(\theta)$'nın periyodu $L$'dir ve $\boldsymbol{\beta}(s + L) - \boldsymbol{\beta}(s) = \int_s^{s+L} \mathbf{e}(\theta) = \int_0^L \mathbf{e}(\theta)$ olur. Yani $\boldsymbol{\beta}$'nın periyodu ancak ve ancak bu integral $\mathbf{0}$ ise $L$'dir. O zaman $\boldsymbol{\beta}' = \mathbf{e}(\theta)$'nın da periyodu $L$'dir. Karşıt yön, madde 1 ile $\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$ eşitliğinden gelir.
4. $\lvert c \rvert < 1$ için $\kappa > 0$ ve $\int_0^{2\pi} \kappa = 2\pi$ olur. $\boldsymbol{\beta}$ kapalı olsaydı bir oval olurdu. $c \ne 0$ için $\kappa' = -c\sin s$ yalnızca $s = 0$ ve $s = \pi$ noktalarında sıfırlanır, bu yüzden ovalin iki tepe noktası olurdu ve bu @thm:gpc-four-vertex ile çelişir.
:::

::: solution exr:gpc-parallel-curve
1. $\boldsymbol{\beta}_r' = \mathbf{T} - rJ\mathbf{T}' = \mathbf{T} - r\kappa_s J^2\mathbf{T} = (1 + r\kappa_s)\mathbf{T}$ olur. $\kappa_s > 0$ olduğundan $1 + r\kappa_s$ hızı pozitiftir. Birim teğet $\mathbf{T}$'dir, bu yüzden açı fonksiyonu aynı $\theta$'dır ve @prop:gpc-angle-derivative gereğince $\boldsymbol{\beta}_r$'nın yay uzunluğu $\sigma$ cinsinden işaretli eğrilik $d\theta/d\sigma = \kappa_s/(1 + r\kappa_s)$ olur.
2. İndeks $1$ olduğundan uzunluk $\int_0^L (1 + r\kappa_s)\,ds = L + 2\pi r$'dir.
3. $(\boldsymbol{\beta} + rJ\mathbf{T})' = (1 - r\kappa_s)\mathbf{T}$ olur ve bu, $\kappa_s = 1/r$ olan yerde $\mathbf{0}$'dır. Demek ki iç paralel eğri, ancak ve ancak $1/r$, $\kappa_s$'nin bir değeri değilse, yani $r < 1/\max\kappa_s$ ya da $r > 1/\min\kappa_s$ ise regülerdir. İkinci durumda eğri geriye doğru gider.
:::

::: solution exr:gpc-curvature-bound
1. @thm:gpc-fenchel gereğince $2\pi \le \int_0^L \kappa \le L/R$ olur.
2. @eq:gpc-index-integral gereğince $2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s \rvert \le L/R$ olur.
3. $R$ yarıçaplı çember $\lvert n \rvert$ kez dolaşılırsa uzunluk $2\pi R\lvert n \rvert$ ve $\lvert \kappa_s \rvert = 1/R$ olur.
:::

::: solution exr:gpc-epicycle-proof
1. $\boldsymbol{\gamma}' = ie^{it} + iak\,e^{ikt}$ olduğundan $\lVert \boldsymbol{\gamma}' \rVert \ge \lvert 1 - a\lvert k \rvert \rvert > 0$ bulunur.
2. $a\lvert k \rvert < 1$ ise $\boldsymbol{\gamma}' = ie^{it}\big(1 + ak\,e^{i(k-1)t}\big)$ yazın. İkinci çarpan, $1$ merkezli $a\lvert k \rvert < 1$ yarıçaplı dairenin içinde, sağ yarı düzlemdedir; bu yüzden esas argümanı süreklidir ve başlangıç değerine geri döner. Bir çarpımın açısı açıların toplamıdır, bu yüzden indeks $ie^{it}$'nin indeksidir, yani $1$'dir. $a\lvert k \rvert > 1$ ise $\boldsymbol{\gamma}' = iak\,e^{ikt}\big(1 + e^{i(1-k)t}/(ak)\big)$ yazın. İkinci çarpan yine $1$ merkezli $1/(a\lvert k \rvert) < 1$ yarıçaplı dairenin içinde kalır ve $iak\,e^{ikt}$ çarpanının açı fonksiyonu $kt + c$'dir. Bu yüzden indeks $k$'dir.
3. Karmaşık eşleniği $e^{it} + 0.4\,e^{-2it}$ olur; burada $k = -2$ ve $a\lvert k \rvert = 0.8 < 1$ olduğundan indeks $1$'dir. Karmaşık eşlenik alma gerçek eksene göre yansımadır, bu yüzden @exr:gpc-reflection-sign gereğince eğrinin indeksi $-1$'dir.
:::

::: solution exr:gpc-hemisphere-sharp
1. $(\cos t, \sin t, 0)$ ekvatorunun uzunluğu $2\pi$'dir. $\mathbf{m} = \pm\mathbf{e}_3$ için bütün noktalarında $\mathbf{x} \cdot \mathbf{m} = 0$ olur. Aksi hâlde $\mathbf{m}$'nin $z = 0$ düzlemine izdüşümü olan $\mathbf{m}'$, $\mathbf{0}$ değildir ve ekvatorun $-\mathbf{m}'/\lVert \mathbf{m}' \rVert$ noktasında $\mathbf{x} \cdot \mathbf{m} < 0$ olur.
2. Eğri hiçbir açık yarım kürede yer almıyorsa, her $\mathbf{m}$ birim vektörü için $\mathbf{x} \cdot \mathbf{m} \le 0$ olan bir noktası vardır ve $-\mathbf{m}$ kullanılırsa $\mathbf{x} \cdot \mathbf{m} \ge 0$ olan bir noktası da vardır. Ara değer teoremi gereğince eğri, $\mathbf{x} \cdot \mathbf{m} = 0$ büyük çemberiyle kesişir. Tersine, $\mathbf{x} \cdot \mathbf{m} > 0$ yarım küresinde bulunan bir eğri bu büyük çemberle kesişmez. Uzunluk sınırı @lem:gpc-hemisphere sonucudur.
3. @eq:scv-kappa-tau-any gereğince herhangi bir parametrede eğrilik $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/\lVert \boldsymbol{\gamma}' \rVert^3$'tür ve toplam eğrilik $\int_0^{2\pi} \kappa\,\lVert \boldsymbol{\gamma}' \rVert\,dt$'dir. $4 \times 10^5$ noktalı bir kuadratür, $c = 0.1$ için $6.462$, $c = 0.6$ için $8.950$ (@fig:gpc-indicatrix) ve $c = 1$ için $10.107$ verir. Hepsi $2\pi \approx 6.283$ değerini aşar ve eğrinin çembere dönüştüğü $c \to 0$ durumunda değer $2\pi$'ye yaklaşır.
:::

::: solution exr:gpc-wirtinger
1. $\int_0^{2\pi} e^{i(l - k)s}\,ds$, $l = k$ için $2\pi$, diğer durumlarda $0$'dır. $\overline{f}\,g$ çarpımını açın ve terim terim integre edin.
2. $f' = \sum ik\,c_k e^{iks}$ olduğundan madde 1 gereğince $\frac{1}{2\pi}\int \lvert f' \rvert^2 = \sum k^2\lvert c_k \rvert^2 \ge \sum \lvert c_k \rvert^2 = \frac{1}{2\pi}\int \lvert f \rvert^2$ olur, çünkü $c_0 = 0$ ve $k \ne 0$ için $k^2 \ge 1$'dir. Eşitlik ancak ve ancak $\lvert k \rvert \ge 2$ için $c_k = 0$ ise geçerlidir.
3. Periyotla kısmi integrasyon $\frac{1}{2\pi}\int z' e^{-iks} = ik\,\frac{1}{2\pi}\int z\,e^{-iks} = ikc_k$ verir. $\lvert z' \rvert = 1$ olduğundan Parseval $1 = \sum k^2\lvert c_k \rvert^2$ verir. Sonra $\overline{z}\,z' = (xx' + yy') + i(xy' - yx')$ olduğundan @eq:gpc-area gereğince $A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds$ olur. $z, z'$ çifti için Parseval $\frac{1}{2\pi}\int \overline{z}\,z' = \sum \overline{c_k}\,ikc_k = i\sum k\lvert c_k \rvert^2$ verir, bu yüzden $A = \pi\sum k\lvert c_k \rvert^2$ olur.
4. Her $k$ tam sayısı için $k \le k^2$ olur ve eşitlik yalnızca $k = 0$ ve $k = 1$ için sağlanır. Bu yüzden $A \le \pi\sum k^2\lvert c_k \rvert^2 = \pi$ bulunur. Eşitlik, diğer bütün $k$ değerleri için $c_k = 0$ olmasını gerektirir; yani $z = c_0 + c_1e^{is}$ bir çemberdir.
:::

::: solution exr:gpc-limacon-vertices
1. $\mathbf{e} = \mathbf{e}(t)$ ve $\mathbf{e}' = J\mathbf{e}$ ile: $\boldsymbol{\gamma}' = r'\mathbf{e} + rJ\mathbf{e}$ ve $\boldsymbol{\gamma}'' = (r'' - r)\mathbf{e} + 2r'J\mathbf{e}$ olur. $\det(\mathbf{e}, J\mathbf{e}) = 1$ olduğundan $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = 2r'^2 - r(r'' - r)$ ve $\lVert \boldsymbol{\gamma}' \rVert^2 = r'^2 + r^2$ bulunur. @eq:gpc-signed-formula kullanın.
2. $r = b + \cos t$ ile: $r^2 + r'^2 = b^2 + 1 + 2b\cos t = D$ ve $r^2 + 2r'^2 - rr'' = b^2 + 2 + 3b\cos t = N$ olur. Sonra $d\kappa_s/dt = -\sin t\,\big(3bD^{-3/2} - 3bN D^{-5/2}\big) = 3b\sin t\,(N - D)D^{-5/2}$ ve $N - D = 1 + b\cos t$ bulunur.
3. $b > 2$ için eğri, @chk:gpc-four-vertex gereğince bir ovaldir. Tepe noktaları $\sin t = 0$ olan $t = 0$ ve $t = \pi$ noktalarında ve $\cos t = -1/b$ olan iki noktada bulunur. Bu dördünün her birinde $d\kappa_s/dt$ işaret değiştirir. $1 < b < 2$ için limaçon, $r > 0$ olduğundan hâlâ basittir, ama $t = \pi$ yakınında $\kappa_s < 0$ olur, bu yüzden dışbükey değildir. Kneser teoreminin öngördüğü gibi eğrinin yine aynı dört tepe noktası vardır.
:::

::: solution exr:gpc-rotation-compute
$2000$ nokta ile program $1$, $1$ ve $3$ döndürür ve $k = 3$ için @exr:gpc-epicycle-proof, $a < \frac13$ için indeks $1$, $a > \frac13$ için indeks $3$ öngörür. $100$ nokta ve $0.001$ adımlı $a$ ile program yalnızca $a = 0.334$ ve $a = 0.335$ için başarısız olur ve $3$ yerine $1$ döndürür. $a$, $\frac13$'ten biraz büyük olduğunda eğrinin, $\boldsymbol{\gamma}'$ vektörünün neredeyse $\mathbf{0}$ olduğu noktalar yakınında üç küçük ilmeği vardır. İlmekler iki örnek arasındaki uzaklıktan küçüktür, bu yüzden çokgenin ilmeği yoktur ve onun gerçek indeksi $1$'dir.
:::

::: solution exr:gpc-lean
İntegraller Mathlib'in `integral_cos` ve `integral_sin` teoremleridir; ardından $\sin$ ve $\cos$ fonksiyonlarının $0$ ve $2\pi$ noktalarındaki değerleri gelir:

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  refine ⟨?_, ?_, ?_⟩
  · rw [integral_cos]; simp
  · rw [integral_sin]; simp
  · simp
```

İlk iki integral, @eq:gpc-rebuild içinde $\kappa = 1$ ve $\theta_0 = 0$ için $\boldsymbol{\beta}(2\pi) - \boldsymbol{\beta}(0)$ değeridir, bu yüzden eğri kapanır. Üçüncüsü $2\pi$ olan toplam eğrilik $\int_0^{2\pi} \kappa\,ds$ değeridir, bu yüzden indeks $1$'dir.
:::

::: solution exr:gpc-hopf-paper
Nr. 1'de Hopf, bir noktaya göre yıldız biçimli olan bir kümeden çembere giden sürekli bir dönüşümü yükseltir. Merkezden çıkan her ışın boyunca yükseltir ve sürekliliği düzgün süreklilikten ispatlar; bizim @thm:gpc-lifting ispatımız da $\mathbf{p}_0$ noktasından çıkan doğru parçalarını kullanarak aynısını yapar. Nr. 2'de parametre çiftlerinin üçgenini alır, eğrinin en küçük ordinatlı bir noktasından başlar ve kiriş doğrultusunu diğer iki kenar boyunca koşturur. Kiriş doğrultusu, çemberin üst yarısında $\pi$, alt yarısında $\pi$ kadar döner ve bu $\pm 2\pi$ verir. Teoremi, 1857 tarihli *Theorie der Abelschen Funktionen* eserine dayanarak Riemann'a atfeder; uygun varsayımlarla ve bir ispatla ilk açık ifadeyi ise 1916'da G. N. Watson'ın verdiğini belirtir. Nr. 4, @thm:gpc-hopf-piecewise içindeki gibi köşeleri ve sivri noktaları ele alır.
:::

::: solution exr:gpc-whitney-paper
Teorem 1: kapalı iki regüler eğri, ancak ve ancak dönme sayıları aynıysa, kapalı regüler eğriler aracılığıyla birbirine deforme edilebilir. Whitney teoremi ve ispatını W. C. Graustein'in önerdiğini söyler. Teorem 2, normal bir eğri için geçerlidir: sonlu sayıda kesişim noktası olan, her kesişimi basit olan ve dış kısımdaki bir noktadan başlatılan eğri. Dönme açısı $2\pi(\mu + N^+ - N^-)$'dir. Burada $\mu = \pm 1$ eğrinin başlangıçtaki doğrultusuna bağlıdır ve $N^+$ ile $N^-$ iki türden her birinin kesişimlerini sayar. Bir kesişimin türü, iki kolun geçilme sırasına bağlıdır. Basit kapalı bir eğrinin kesişimi yoktur, bu yüzden indeksi $\mu = \pm 1$'dir; bu da @thm:gpc-hopf sonucudur. Sekiz şeklinin bir kesişimi vardır ve $0$ olan indeksi $\mu \mp 1$'dir. Limaçonun bir kesişimi vardır ve $2$ olan indeksi $1 + 1$'dir.
:::

::: solution exr:gpc-hurwitz-paper
Nr. 2 dışbükey eğriler içindir. Hurwitz, $L^2/4\pi - F$ farkını Fourier katsayılarında negatif olmayan terimlerin toplamı olarak yazar; bu eşitsizliği verir ve eşitlik yalnızca bütün bu terimler sıfırlandığında, yani çember için sağlanır. Nr. 6 dışbükeyliği bırakır. Yay uzunluğuyla orantılı bir parametreye sahip herhangi bir doğrultulabilir kapalı eğri için $x$ ve $y$'yi $a_k, b_k$ ve $a'_k, b'_k$ katsayılarıyla açar ve $L^2 = 2\pi^2\sum k^2(a_k^2 + a_k'^2 + b_k^2 + b_k'^2)$ ile $F = \pi\sum k(a_k b'_k - a'_k b_k)$ bulur. $2\lvert a_k b'_k - a'_k b_k \rvert \le a_k^2 + a_k'^2 + b_k^2 + b_k'^2$ ve $k \le k^2$ olduğundan bu, @exr:gpc-wirtinger içindeki gibi $L^2 \ge 4\pi F$ verir. Eşitlik, $k \ge 2$ olan bütün katsayıların sıfırlanmasını gerektirir ve geriye bir çember kalır. Nr. 1, bu ispatın ihtiyaç duyduğu, sınırlı integrallenebilir fonksiyonlar için Parseval teoremini verir.
:::

::: solution exr:gpc-four-vertex-survey
$C$, eğriyi içeren en küçük çember olsun ve yarıçapı $R$ olsun. Bütün temas noktaları $C$'nin açık bir yarısında yer alsaydı, $C$'yi onlardan uzağa küçük bir miktar oynatmak eğriyi serbest bırakırdı ve o zaman daha küçük bir çember onu içerirdi. Demek ki temas kümesinin en az iki parçası vardır ya da $C$'nin bir yayıdır. Bir temas noktasında eğri $C$'ye içeriden değer, bu yüzden oradaki eğriliği en az $1/R$'dir. İki komşu temas parçası arasında eğri $C$'nin içinde ilerler ve eğriliği bir yerde $1/R$'den küçüktür. Böylece $\kappa_s$'nin her parçanın yakınında bir yerel maksimumu ve komşu parçalar arasında bir yerel minimumu vardır ve $n$ parça $2n$ tepe noktası verir. Yay durumunu başka bir argüman ele alır. İki ispat da eğriyi basit bir şekille karşılaştırır. Bizim ispatımız, $\kappa_s'$ fonksiyonunun işaret değiştirdiği iki noktadan geçen bir doğruyu ve @lem:gpc-moment içindeki integralleri kullanır. Osserman bir çember ve temas noktalarındaki eğriliklerin karşılaştırmasını kullanır.
:::
