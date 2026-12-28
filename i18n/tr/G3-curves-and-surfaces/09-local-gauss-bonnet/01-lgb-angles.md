---
title: Bir eğri boyunca açılar
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/01-lgb-angles.md
source_hash: "f8a527a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dönen teğetler teoremi (@thm:gpc-hopf), bir düzlem eğrisinin teğetinin açısını sabit bir yöne göre ölçer. Bir yüzeyde sabit bir yön yoktur. Bu kısımda bir haritada böyle bir yön seçiyoruz: birim teğet vektörlerden oluşan bir $\mathbf{e}_1$ alanı ve ona dik olan ikinci bir $\mathbf{e}_2$ alanı. O zaman bir eğri boyunca bir vektör alanının $\mathbf{e}_1$'e göre açısının bir türevi vardır ve bu türev iki parçaya ayrılır. Bir parça alanın kovaryant türevidir. Öbür parça yalnızca çatıya ve eğrinin hız vektörüne bağlıdır ve @sec:lgb-theorem kısmında Green teoremi onu Gauss eğriliğinin integraline dönüştürür.

## Bir haritanın çatısı

$S$, Gauss dönüşümü $\mathbf{N}$ olan yönlendirilmiş bir yüzey olsun (@def:gmap-gauss-map). Harita normali (@eq:rsf-chart-normal) $\mathbf{N}$ olan bir $\mathbf{x} \colon U \to S$ haritasına [pozitif harita]{.idx} denir. $U$ bağlantılı ise bir harita ya pozitiftir ya da $u$ ile $v$ yer değiştirince pozitif olur. Pozitif bir haritada $(u, v)$'nin fonksiyonları olarak şunları alın:
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1 , $$ {#eq:lgb-frame}
Bunlar $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$ ve $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$ olan pürüzsüz birim teğet vektörlerdir. $\mathbf{e}_2$ vektörü, Gram-Schmidt yönteminin $\mathbf{x}_v$'den elde ettiği vektördür, çünkü
$$ \mathbf{x}_v \cdot \mathbf{e}_2 = \mathbf{x}_v \cdot (\mathbf{N} \times \mathbf{e}_1) = \mathbf{N} \cdot (\mathbf{e}_1 \times \mathbf{x}_v) = \frac{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert}{\sqrt{E}} = \frac{\sqrt{EG - F^2}}{\sqrt{E}} > 0 . $$
$\mathbf{e}_1$ bir birim vektör olduğu için türevlerinin $\mathbf{e}_1$ yönünde bir parçası yoktur. Türevlerinin $\mathbf{e}_2$ yönündeki parçaları şu iki fonksiyondur:
$$ a = (\mathbf{e}_1)_u \cdot \mathbf{e}_2 , \qquad b = (\mathbf{e}_1)_v \cdot \mathbf{e}_2 , $$ {#eq:lgb-connection}
Bunlar, $\mathbf{e}_1$'in iki koordinat eğrisi ailesi boyunca $\mathbf{e}_2$'ye doğru ne kadar hızlı döndüğünü söyler. Yalnızca birinci temel forma bağlıdırlar. Gerçekten de $(\mathbf{e}_1)_u$, $\mathbf{x}_{uu}/\sqrt{E}$ ile $\mathbf{x}_u$'nun bir katının toplamıdır ve $\mathbf{x}_u \cdot \mathbf{e}_2 = 0$'dır. $\mathbf{e}_2 = (E\mathbf{x}_v - F\mathbf{x}_u)/\sqrt{E(EG - F^2)}$ ile $\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u$, $\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v$ ve $\mathbf{x}_{uv} \cdot \mathbf{x}_u = \frac12 E_v$, $\mathbf{x}_{uv} \cdot \mathbf{x}_v = \frac12 G_u$ formüllerinden şunu buluruz:
$$ a = \frac{2EF_u - EE_v - FE_u}{2E\sqrt{EG - F^2}} , \qquad b = \frac{EG_u - FE_v}{2E\sqrt{EG - F^2}} . $$ {#eq:lgb-ab}
$F = 0$ olan ortogonal koordinatlarda bu, $a = -E_v/(2\sqrt{EG})$ ve $b = G_u/(2\sqrt{EG})$ olur.

## Bir alanın açısı

Bölüm 8, $S$ üzerindeki bir eğri boyunca bir $\mathbf{w}$ teğet vektör alanının $D\mathbf{w}/dt$ kovaryant türevini, $\mathbf{w}'$ vektörünün teğet parçası olarak tanımlar. Bu türevle ilgili tek bir olguya ihtiyacımız var. $\mathbf{w}$ bir birim alan ise $\mathbf{w}' \cdot \mathbf{w} = 0$'dır, bu yüzden $D\mathbf{w}/dt$, $\mathbf{N} \times \mathbf{w}$ vektörünün bir katıdır. Bu vektör, $\mathbf{w}$'ye dik olan ve onun solunda duran birim teğet vektördür. Çarpan şu cebirsel değerdir:
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w}) . $$ {#eq:lgb-algebraic}
Bu değer, $\mathbf{w}$'nin yüzey içinde sola doğru ne kadar hızlı döndüğünü söyler ve paralel bir alan için $0$'dır. Yay uzunluğu $s$ olan bir eğrinin birim teğeti $\boldsymbol{\alpha}'$ için bu değer, eğrinin jeodezik eğriliği $\kappa_g$'dir.

$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$, $\mathbf{x}(U)$ içinde türevlenebilir bir eğri ve $\mathbf{w}$ da onun boyunca türevlenebilir bir birim teğet alan olsun. $t \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$ dönüşümü birim çembere gider, bu yüzden @thm:gpc-lifting gereğince bir $\psi$ açı fonksiyonu vardır (@def:gpc-angle-function) ve
$$ \mathbf{w} = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2 . $$ {#eq:lgb-angle}
$\psi$ fonksiyonu türevlenebilirdir, çünkü @prop:gpc-angle-derivative ispatındaki gibi, $w_1$ ve $w_2$ koordinatları için $w_1 w_2' - w_2 w_1'$ ifadesinin integralidir. $\psi$'ye $\mathbf{w}$'nin $\mathbf{e}_1$'e göre bir açısı diyoruz. Bu açılardan ikisi, $2\pi$'nin sabit bir katı kadar farklıdır. @fig:lgb-frame içindeki resim çatıyı ve bir eğri boyunca bir alanı gösteriyor.

::: figure fig:lgb-frame {fig=g3-lgb-frame width=0.8}
$\mathbf{x}(u, v) = (u, v, \frac14(u^2 - v^2))$ haritasının $\mathbf{e}_1$, $\mathbf{e}_2$ çatısı (koyu oklar), bir eğrinin dört noktasında ve eğri boyunca bir birim $\mathbf{w}$ alanı (renkli oklar). Her noktada $\psi$, teğet düzlemde $\mathbf{e}_1$'den $\mathbf{w}$'ye olan açıdır.
:::

::: lemma lem:lgb-frame (Çatı lemması) {lean="none: this library has only part 1 at one point, not part 2 with the curvature"}
$\mathbf{x} \colon U \to S$, @eq:lgb-frame çatısına ve @eq:lgb-connection içindeki $a$ ile $b$ fonksiyonlarına sahip pozitif bir harita olsun.

1. $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$ türevlenebilir bir eğri, $\mathbf{w}$ onun boyunca türevlenebilir bir birim teğet alan ve $\psi$ da $\mathbf{w}$'nin $\mathbf{e}_1$'e göre bir açısı olsun. O zaman
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \psi' + a\,u' + b\,v' . $$ {#eq:lgb-frame-derivative}
2. $a$ ve $b$ fonksiyonları şunu sağlar:
$$ b_u - a_v = -K\sqrt{EG - F^2} . $$ {#eq:lgb-frame-curvature}
:::

::: proof
1. $\boldsymbol{\alpha}$ boyunca çatı vektörleri $t$'nin fonksiyonlarıdır ve $\mathbf{e}_1' = (\mathbf{e}_1)_u u' + (\mathbf{e}_1)_v v'$'dür. Yani $\mathbf{e}_1' \cdot \mathbf{e}_2 = a u' + b v'$. $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$ eşitliğinden $\mathbf{e}_2' \cdot \mathbf{e}_1 = -(a u' + b v')$ buluruz ve $\mathbf{e}_1' \cdot \mathbf{e}_1 = \mathbf{e}_2' \cdot \mathbf{e}_2 = 0$'dır. @eq:lgb-angle denkleminin türevi şudur:
$$ \mathbf{w}' = \psi' \big( -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2 \big) + \cos\psi \, \mathbf{e}_1' + \sin\psi \, \mathbf{e}_2' , $$
ve $\mathbf{N} \times \mathbf{w} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$'dir. İkisinin iç çarpımı şudur:
$$ \psi' + \cos^2\psi \, (\mathbf{e}_1' \cdot \mathbf{e}_2) - \sin^2\psi \, (\mathbf{e}_2' \cdot \mathbf{e}_1) = \psi' + a u' + b v' . $$
2. Harita pürüzsüzdür, bu yüzden $(\mathbf{e}_1)_{uv} = (\mathbf{e}_1)_{vu}$'dur ve @eq:lgb-connection türevlerinden şunu elde ederiz:
$$ b_u - a_v = (\mathbf{e}_1)_v \cdot (\mathbf{e}_2)_u - (\mathbf{e}_1)_u \cdot (\mathbf{e}_2)_v . $$
Her türevi $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{N}$ çatısında yazın. $(\mathbf{e}_1)_v$ vektörünün $\mathbf{e}_1$ yönünde parçası yoktur ve $(\mathbf{e}_2)_u$ vektörünün $\mathbf{e}_2$ yönünde parçası yoktur. Bu yüzden iç çarpımları, $\mathbf{N}$ yönündeki parçalarının çarpımıdır ve ikinci çarpım için de aynısı geçerlidir. $\mathbf{e}_i \cdot \mathbf{N} = 0$ olduğundan $(\mathbf{e}_i)_u$'nun $\mathbf{N}$ yönündeki parçası $-\mathbf{e}_i \cdot \mathbf{N}_u$'dur ve $v$ için de aynısı geçerlidir. Böylece
$$ b_u - a_v = (\mathbf{e}_1 \cdot \mathbf{N}_v)(\mathbf{e}_2 \cdot \mathbf{N}_u) - (\mathbf{e}_1 \cdot \mathbf{N}_u)(\mathbf{e}_2 \cdot \mathbf{N}_v) = -\det \begin{pmatrix} \mathbf{e}_1 \cdot \mathbf{N}_u & \mathbf{e}_1 \cdot \mathbf{N}_v \\ \mathbf{e}_2 \cdot \mathbf{N}_u & \mathbf{e}_2 \cdot \mathbf{N}_v \end{pmatrix} . $$
Bu matris, $(\xi, \eta) \mapsto d\mathbf{N}(\xi\mathbf{x}_u + \eta\mathbf{x}_v)$ doğrusal dönüşümünün $\mathbf{e}_1$, $\mathbf{e}_2$ tabanındaki matrisidir. Bu, $d\mathbf{N}_{\mathbf{p}}$'nin bu tabandaki $A$ matrisi ile sütunları bu tabanda $\mathbf{x}_u$ ve $\mathbf{x}_v$ olan $B$ matrisinin $AB$ çarpımıdır. Şimdi @def:gcv-gauss-curvature gereğince $\det A = \det(-W_{\mathbf{p}}) = K$'dır ve
$$ \det B = (\mathbf{x}_u \cdot \mathbf{e}_1)(\mathbf{x}_v \cdot \mathbf{e}_2) - (\mathbf{x}_v \cdot \mathbf{e}_1)(\mathbf{x}_u \cdot \mathbf{e}_2) = (\mathbf{x}_u \times \mathbf{x}_v) \cdot (\mathbf{e}_1 \times \mathbf{e}_2) = \sqrt{EG - F^2} , $$
çünkü $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$'dir ve harita pozitiftir.
:::

@eq:lgb-ab gereğince @eq:lgb-frame-curvature denkleminin sol tarafı yalnızca $E$, $F$ ve $G$'ye bağlıdır. Böylece lemma, $K$'nin yalnızca birinci temel forma bağlı olduğunun, yani Bölüm 7'deki Theorema Egregium'un ikinci bir ispatını verir. $E = G = \lambda^2$ ve $F = 0$ olan izotermal koordinatlarda @eq:lgb-ab, $a = -\lambda_v/\lambda$ ve $b = \lambda_u/\lambda$ verir ve @eq:lgb-frame-curvature şu olur:
$$ K = -\frac{\Delta \log\lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} , $$ {#eq:lgb-isothermal}
Bu, Bölüm 7'deki izotermal koordinatlarda $K$ için bulunan formüldür.

## İki alan ve jeodezik eğrilik

Lemmanın 1. maddesi bir alanı çatıyla karşılaştırır. Aynı eğri boyunca iki alan ise çatı olmadan karşılaştırılabilir. $\mathbf{v}$ ve $\mathbf{w}$ bir eğri boyunca birim teğet alanlar olsun.
$$ \mathbf{w} = \cos\varphi \, \mathbf{v} + \sin\varphi \, (\mathbf{N} \times \mathbf{v}) $$
koşulunu sağlayan türevlenebilir bir $\varphi$ fonksiyonu, $\mathbf{v}$'den $\mathbf{w}$'ye bir açıdır.

::: theorem thm:lgb-angle-derivative (İki alan arasındaki açının türevi)
$\mathbf{v}$ ve $\mathbf{w}$, yönlendirilmiş bir yüzeyde bir eğri boyunca türevlenebilir birim teğet alanlar olsun ve $\varphi$, $\mathbf{v}$'den $\mathbf{w}$'ye türevlenebilir bir açı olsun. O zaman
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] - \Big[ \frac{D\mathbf{v}}{dt} \Big] = \frac{d\varphi}{dt} . $$ {#eq:lgb-angle-derivative}
:::

::: proof
Teoremi, tek bir pozitif haritanın görüntüsündeki bir eğri için ispatlıyoruz; @exr:lgb-angle-derivative alıştırması haritasız bir ispat veriyor. $\psi$, $\mathbf{v}$'nin $\mathbf{e}_1$'e göre bir açısı olsun. O zaman $\mathbf{N} \times \mathbf{v} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$'dir ve toplam formülleri $\mathbf{w} = \cos(\psi + \varphi)\,\mathbf{e}_1 + \sin(\psi + \varphi)\,\mathbf{e}_2$ verir. Yani $\psi + \varphi$, $\mathbf{w}$'nin $\mathbf{e}_1$'e göre bir açısıdır. @eq:lgb-frame-derivative gereğince iki cebirsel değer $(\psi + \varphi)' + au' + bv'$ ve $\psi' + au' + bv'$'dür ve farkları $\varphi'$'dür.
:::

::: lean thm:lgb-angle-derivative
:::

$\mathbf{v}$ paralel ise teorem, $[D\mathbf{w}/dt]$ değerinin $\mathbf{w}$'nin paralel bir alana göre dönme hızı olduğunu söyler. $\mathbf{w}$ olarak yay uzunluğu $s$ olan bir eğrinin birim teğeti $\boldsymbol{\alpha}'$'yi alın ve $\varphi$, $\boldsymbol{\alpha}'$'nin $\mathbf{e}_1$'e göre bir açısı olsun. O zaman @eq:lgb-frame-derivative şunu verir:
$$ \kappa_g = \frac{d\varphi}{ds} + a\frac{du}{ds} + b\frac{dv}{ds} . $$ {#eq:lgb-kappa-g}
$\mathbf{x}(u, v) = (u, v, 0)$ düzlem haritasında çatı sabittir, $a = b = 0$'dır ve @eq:lgb-kappa-g, @prop:gpc-angle-derivative olur: bir düzlem eğrisinin jeodezik eğriliği, onun işaretli eğriliğidir. Paralel bir $\mathbf{w}$ alanı için aynı lemma şunu verir:
$$ \psi' = -(a u' + b v') . $$ {#eq:lgb-parallel}

::: example ex:lgb-latitude (Kürenin enlem çemberleri)
$\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$, boylamı $u$ ve enlemi $v$ olan birim küre olsun; $-\pi/2 < v < \pi/2$. Harita normali dışa doğru normal olan $\mathbf{x}$'tir ve $E = \cos^2 v$, $F = 0$, $G = 1$'dir. @eq:lgb-ab gereğince $a = \sin v$ ve $b = 0$'dır. $\mathbf{e}_1$ çatı vektörü doğuyu, $\mathbf{e}_2$ ise kuzeyi gösterir.

$v = v_0$ enlem çemberini birim hızla doğuya doğru geçin; bu durumda $u = s/\cos v_0$'dır. Teğeti $\mathbf{e}_1$'dir, bu yüzden $\varphi = 0$'dır ve @eq:lgb-kappa-g, $\kappa_g = \sin v_0/\cos v_0 = \tan v_0$ verir. Ekvator bir jeodeziktir ve diğer enlem çemberleri daha yakın kutba doğru döner. Enlem çemberi boyunca paralel bir alan için @eq:lgb-parallel gereğince $\psi' = -\sin v_0 \, u'$'dür. Enlem çemberinin çevresinde bir tur sonra, yani $u$, $0$'dan $2\pi$'ye giderken, doğu yönüne göre açısı $-2\pi\sin v_0$ kadar değişmiştir. Kuzey yarım kürede paralel bir alan doğu yönüne göre sağa döner, ekvatorda ise dönmez.
:::

Bölüm 8, paralel bir alanın bir enlem çemberinin çevresindeki aynı dönüşünü, küreye o çember boyunca değen koniden bulur. @sec:lgb-holonomy kısmında $2\pi\sin v_0$ değerinin, $2\pi$ eksi enlem çemberinin kuzeyindeki kalotun alanı olduğunu göreceğiz.

::: check chk:lgb-angles
1. $\mathbf{x}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ 0)$, kutupsal koordinatlarda düzlem olsun; $r > 0$. $\mathbf{e}_1$, $\mathbf{e}_2$, $a$ ve $b$'yi bulun.
2. 1\. maddedeki haritayla @eq:lgb-kappa-g denklemini kullanarak saat yönünün tersine geçilen $r = r_0$ çemberinin $\kappa_g$ değerini bulun.
3. @eq:lgb-algebraic denkleminden $[D(-\mathbf{w})/dt] = [D\mathbf{w}/dt]$ olduğunu gösterin.
:::
