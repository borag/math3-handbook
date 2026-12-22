---
title: Jeodezik eğrilik
source: content/G3-curves-and-surfaces/08-geodesics/02-geo-geodesic-curvature.md
source_hash: "e3f5bed6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, bir eğrinin ivmesinin yüzeyin normali boyunca olan kısmını aldı ve ona normal eğrilik dedi. Burada diğer kısmı alıyoruz. Bu kısım teğet düzlemde yer alır. Eğrinin yüzey içinde nasıl döndüğünü ölçer ve hızın kovaryant türevidir.

Bu kısımda $S$, bir birim normal alan $\mathbf{N}$ ile yönlendirilmiştir. Ya da $S$'nin, birini seçtiğimiz bir parçasında çalışırız. Bölüm 5'teki gibi, bir eğrinin asal normalini $\mathbf{n}$ ile yazarız. $\boldsymbol{\alpha}$, $S$ üzerinde birim hızlı bir eğri olsun ve $\mathbf{T} = \boldsymbol{\alpha}'$ olsun. Her noktada $\mathbf{T}$, $\mathbf{N} \times \mathbf{T}$, $\mathbf{N}$ vektörleri, $\mathbb{R}^3$'ün pozitif yönlü bir ortonormal tabanıdır. $\mathbf{N} \times \mathbf{T}$ vektörü $S$'ye teğettir. Bu vektör, $\mathbf{T}$'nin teğet düzlemde, yönlendirmenin verdiği yönde bir dik açı kadar döndürülmüş hâlidir. Bu taban, eğrinin [Darboux çatısı]{.idx}dır.

## Eğriliğin iki kısmı

::: definition def:geo-geodesic-curvature (Jeodezik eğrilik)
Yönlendirilmiş $S$ yüzeyi üzerindeki birim hızlı $\boldsymbol{\alpha}$ eğrisi için şu fonksiyona **jeodezik eğrilik** (geodesic curvature) denir:
$$ \kappa_g = \langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle . $$ {#eq:geo-kg}
Herhangi bir parametreli regüler eğri için bir noktadaki $\kappa_g$, eğrinin aynı yöndeki yay uzunluğu yeniden parametrizasyonunun o noktadaki jeodezik eğriliğidir.
:::

::: lean def:geo-geodesic-curvature
:::

$\mathbf{N} = (0, 0, 1)$ normaline sahip bir düzlemde $\mathbf{N} \times \mathbf{T}$ vektörü $J\mathbf{T}$'dir ve $\kappa_g$, @def:gpc-signed-curvature içindeki işaretli eğrilik $\kappa_s$ olur. Yani jeodezik eğriliğin, $\kappa_s$ gibi bir işareti vardır. $\mathbf{N}$'yi ya da eğrinin yönünü değiştirirsek işareti değişir.

::: theorem thm:geo-curvature-split (Eğrilik iki kısma ayrılır)
$\boldsymbol{\alpha}$, yönlendirilmiş $S$ yüzeyi üzerinde, eğriliği $\kappa$, normal eğriliği $k_n$ ve jeodezik eğriliği $\kappa_g$ olan birim hızlı bir eğri olsun. O zaman
$$ \boldsymbol{\alpha}'' = k_n\,\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \frac{D\boldsymbol{\alpha}'}{ds} = \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \kappa^2 = k_n^2 + \kappa_g^2 . $$ {#eq:geo-split}
Jeodezik eğrilik yalnızca birinci temel forma ve yönlendirmeye bağlıdır: yönlendirmeyi koruyan bir yerel izometri $\kappa_g$'yi korur.
:::

::: proof
$\langle \mathbf{T}, \mathbf{T} \rangle = 1$ olduğundan türev $\langle \boldsymbol{\alpha}'', \mathbf{T} \rangle = 0$ verir. Böylece $\boldsymbol{\alpha}''$, ortonormal tabanın diğer iki vektörünün bir bileşimidir. Katsayılar $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = k_n$ (@eq:gmap-kn) ve $\langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle = \kappa_g$ olur. Teğet düzleme izdüşüm $\mathbf{N}$'li terimi kaldırır ve ikinci formülü verir. Üçüncü formül Pisagor teoremidir, çünkü $\kappa = \lVert \boldsymbol{\alpha}'' \rVert$.

Son iddia için ikinci formül $\kappa_g = \langle D\boldsymbol{\alpha}'/ds, \mathbf{N} \times \mathbf{T} \rangle$ verir. $\mathbf{N}$ ile aynı yönlendirmeye sahip bir $\mathbf{x}$ haritasında $\mathbf{N} \times \mathbf{T}$ vektörü, $\langle \mathbf{w}, \mathbf{T} \rangle = 0$ olan ve $(\mathbf{T}, \mathbf{w})$ çiftinin $\mathbf{x}_u$, $\mathbf{x}_v$ tabanında pozitif determinanta sahip olduğu birim teğet vektör $\mathbf{w}$'dir. Dolayısıyla bu tabandaki katsayıları yalnızca $E$, $F$, $G$'ye ve $\mathbf{T}$'nin katsayılarına bağlıdır. $D\boldsymbol{\alpha}'/ds$ vektörünün katsayıları, @thm:geo-covariant-intrinsic gereğince yalnızca $E$, $F$, $G$'ye bağlıdır. Yönlendirmeyi koruyan bir $\boldsymbol{\varphi}$ yerel izometrisi, $\mathbf{x}$ haritasını aynı $E$, $F$, $G$'ye ve görüntünün yönlendirmesine sahip $\boldsymbol{\varphi} \circ \mathbf{x}$ haritasına götürür. Bu yüzden katsayıları değiştirmez.
:::

::: lean thm:geo-curvature-split
:::

Demek ki $S$ üzerindeki bir eğrinin $\kappa\,\mathbf{n}$ eğrilik vektörünün yüzeyi çaprazlayan bir kısmı ve yüzey boyunca uzanan bir kısmı vardır. Birinci kısım, @thm:gmap-meusnier gereğince aynı teğete sahip bütün eğriler için aynıdır. İkinci kısım, yüzey üzerindeki bir böceğin hissettiği dönmedir ve yalnızca ikincisi içseldir.

Dış normali $\mathbf{N}(\mathbf{p}) = \mathbf{p}$ olan birim küre üzerinde, $d\mathbf{N}_{\mathbf{p}}$ birim dönüşüm olduğundan @eq:gmap-kn-second gereğince her eğrinin $k_n = -1$'dir. $v = v_0$ enlem çemberinin yarıçapı $\cos v_0$ olduğundan $\kappa = 1/\cos v_0$ olur. @eq:geo-split gereğince $\kappa_g^2 = \kappa^2 - 1 = \tan^2 v_0$. Jeodezik eğrilik ekvatorda $0$'dır, kutba yakın yerde büyüktür. Orada çember küçüktür ve küreden bakıldığında hızla döner.

## Liouville formülü

Ortogonal bir haritada, $\kappa_g$ için eğrinin koordinat çizgileriyle yaptığı açının göründüğü bir formül vardır. Bu formül, bir düzlem eğrisi için $\theta' = \kappa_s$ diyen @prop:gpc-angle-derivative önermesinin yüzey biçimidir.

$\mathbf{x}$, $F = 0$ olan ve $\mathbf{N}$'nin yönlendirmesine sahip bir harita olsun. Şu vektörler teğet düzlemin bir ortonormal tabanıdır:
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \frac{\mathbf{x}_v}{\sqrt{G}} $$
Ayrıca $\mathbf{N} = \mathbf{e}_1 \times \mathbf{e}_2$ olur. $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$ birim hızlı olsun. $\mathbf{T}$'nin $\mathbf{e}_1$, $\mathbf{e}_2$ tabanındaki katsayıları, birim çembere giden pürüzsüz bir dönüşüm verir. @thm:gpc-lifting gereğince bu dönüşümün bir açı fonksiyonu $\theta$ vardır, öyle ki
$$ \mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2 , $$ {#eq:geo-angle}
ve $\theta$, @prop:gpc-angle-derivative içindeki argümanla pürüzsüzdür. Bu, $u$-çizgisinden eğriye olan açıdır.

::: theorem thm:geo-liouville (Liouville formülü)
Bu durumda
$$ \kappa_g = \theta' + \frac{G_u\,v' - E_v\,u'}{2\sqrt{EG}} . $$ {#eq:geo-liouville}
:::

::: proof
$\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$ ve $\mathbf{N} \times \mathbf{e}_2 = -\mathbf{e}_1$ olduğundan $\mathbf{N} \times \mathbf{T} = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$ olur. @eq:geo-angle denkleminin türevi şudur:
$$ \mathbf{T}' = \theta'\,(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2) + \cos\theta\,\mathbf{e}_1' + \sin\theta\,\mathbf{e}_2' , $$
Burada $\mathbf{e}_i'$, $\mathbf{e}_i \circ \boldsymbol{\alpha}$ fonksiyonunun türevidir. $\mathbf{e}_1$ ve $\mathbf{e}_2$ alanlarının uzunluğu $1$'dir ve birbirine ortogonaldir, bu yüzden $\langle \mathbf{e}_1', \mathbf{e}_1 \rangle = \langle \mathbf{e}_2', \mathbf{e}_2 \rangle = 0$ ve $\langle \mathbf{e}_2', \mathbf{e}_1 \rangle = -\langle \mathbf{e}_1', \mathbf{e}_2 \rangle$ olur. Böylece
$$ \kappa_g = \langle \mathbf{T}', \mathbf{N} \times \mathbf{T} \rangle = \theta' + \cos^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle + \sin^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \theta' + \langle \mathbf{e}_1', \mathbf{e}_2 \rangle . $$
$\mathbf{e}_1 = \mathbf{x}_u/\sqrt{E}$ vektörünün türevi, $\mathbf{x}_u$'nun bir katı ile $(u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv})/\sqrt{E}$ toplamıdır ve $\mathbf{x}_u$, $\mathbf{e}_2$'ye ortogonaldir. $F = 0$ iken $E$ ve $F$'nin türevleri $\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac{1}{2}E_v = -\tfrac{1}{2}E_v$ verir, $G$'nin türevi ise $\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac{1}{2}G_u$ verir. Böylece
$$ \langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \frac{-E_v\,u' + G_u\,v'}{2\sqrt{EG}} . $$
:::

Bölüm 9, aynı formülü $F \ne 0$ olduğunda da her pozitif haritada ispatlar. Orada çatı lemması (@lem:lgb-frame), $\mathbf{x}_v/\sqrt{G}$ yerine $\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$ ile @eq:lgb-kappa-g denklemini verir. $F = 0$ için iki çatı aynıdır ve Bölüm 9'daki $a\,u' + b\,v'$ terimi, @eq:geo-liouville içindeki kesirdir.

Formül, $\kappa_g$'nin içsel olduğunu bir kez daha gösterir. Haritanın çizgileri üzerinde formül kısadır. $v$ sabit ve hız $u' = 1/\sqrt{E}$ olan bir $u$-çizgisi için $\theta = 0$'dır. Bir $v$-çizgisi için ise $\theta = \pi/2$ ve $v' = 1/\sqrt{G}$'dir. Böylece
$$ \kappa_g(u\text{-çizgisi}) = -\frac{E_v}{2E\sqrt{G}} , \qquad \kappa_g(v\text{-çizgisi}) = \frac{G_u}{2G\sqrt{E}} . $$ {#eq:geo-kg-lines}
$\varphi > 0$ olmak üzere $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ biçimindeki bir [[surface-of-revolution|dönel yüzey]] üzerinde $E = \varphi^2$, $F = 0$ ve $G = \varphi'^2 + \psi'^2$ olur. $G_u = 0$ olduğundan meridyenlerin, yani $v$-çizgilerinin $\kappa_g = 0$'dır. Paralellerin, yani $u$-çizgilerinin $\kappa_g = -\varphi'/(\varphi\sqrt{G})$'dir. @ex:geo-transport-latitude içindeki kürede $\varphi = \cos v$ ve $G = 1$ olduğundan, buradaki dış normal olan harita normaliyle $\kappa_g = \tan v$ olur. Bir paralel üzerinde ancak ve ancak $\varphi' = 0$ ise, yani paralel yüzeyin en geniş ya da en dar yerindeyse $\kappa_g = 0$ olur.

::: check chk:geo-geodesic-curvature
1. $z = 0$ düzleminde, normali $(0, 0, 1)$ olan, yarıçapı $r$ olan bir çember için $k_n$ ve $\kappa_g$ değerlerini bulun.
2. Birim küre üzerindeki bir eğrinin bir noktadaki eğriliği $\kappa = 2$ olsun. Orada $\lvert \kappa_g \rvert$ ne olabilir?
3. @ex:egr-polar içindeki kutupsal haritada, normal $(0, 0, 1)$ iken $\theta = \text{sabit}$ ışınlarının ve $r = \text{sabit}$ çemberlerinin $\kappa_g$ değerini bulmak için @eq:geo-kg-lines kullanın.
:::
