---
title: İşaretli eğrilik ve açı fonksiyonu
source: content/G3-curves-and-surfaces/02-global-plane-curves/01-gpc-signed.md
source_hash: "bab26bdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde bir eğri sola ya da sağa bükülebilir ve Bölüm 1'deki eğrilik bu farkı görmez. Bu kısım eğriliğe bir işaret verir. Sonra birim teğeti sürekli bir $\theta$ açısıyla $(\cos\theta, \sin\theta)$ olarak yazar ve işaretli eğriliğin bu açının değişme hızı olduğunu gösterir. Açı sayesinde bir düzlem eğrisi, eğriliğinden iki integralle yazılabilir.

Bölüm boyunca $J(x, y) = (-y, x)$, N2'deki gibi düzlemin $\pi/2$ kadar dönmesidir. Bir $\alpha$ açısı için $\mathbf{e}(\alpha) = (\cos\alpha, \sin\alpha)$ yazarız, böylece $J\mathbf{e}(\alpha) = \mathbf{e}(\alpha + \pi/2)$ olur. Bölüm 1'deki gibi $\boldsymbol{\beta}$, $\mathbf{T} = \boldsymbol{\beta}'$ olan, yay uzunluğuyla verilmiş bir eğridir ve $\boldsymbol{\gamma}$, herhangi bir parametreyle verilmiş regüler bir eğridir.

## İşaretli eğrilik

$\boldsymbol{\beta}$, $C^2$ sınıfından birim hızlı bir düzlem eğrisi olsun. $\mathbf{T} \cdot \mathbf{T} = 1$ olduğundan $\mathbf{T}'$ türevi $\mathbf{T}$'ye ortogonaldir, yani $J\mathbf{T}$'nin bir katıdır.

::: definition def:gpc-signed-curvature (İşaretli eğrilik)
Şu koşulu sağlayan $\kappa_s$ fonksiyonuna, $C^2$ sınıfından birim hızlı bir $\boldsymbol{\beta}$ düzlem eğrisinin **işaretli eğrilik**i (signed curvature) denir:
$$ \mathbf{T}'(s) = \kappa_s(s)\, J\mathbf{T}(s) , \qquad \text{yani,} \qquad \kappa_s = \mathbf{T}' \cdot J\mathbf{T} = \det(\mathbf{T}, \mathbf{T}') . $$ {#eq:gpc-signed}
:::

::: lean def:gpc-signed-curvature
:::

Eğrilik $\kappa = \lVert \mathbf{T}' \rVert = \lvert \kappa_s \rvert$ ile verilir. İşaret, eğrinin hangi tarafa döndüğünü söyler: eğri sola, saat yönünün tersine döndüğünde $\kappa_s > 0$, sağa döndüğünde $\kappa_s < 0$ olur. N2 bu fonksiyon için $k$ yazmıştı (@eq:cur-signed-curvature). $\kappa_s \ne 0$ olan yerlerde asal normal, $\kappa_s$'nin işaretiyle $\mathbf{N} = \pm J\mathbf{T}$ olur. $J\mathbf{T}$ normali her yerde süreklidir, eğrinin bir büküm noktası olup $\mathbf{N}$'nin sıçradığı yerde de.

::: proposition prop:gpc-signed-formula (Herhangi bir parametrede işaretli eğrilik)
$\boldsymbol{\gamma}(t) = (x(t), y(t))$, $C^2$ sınıfından regüler bir düzlem eğrisi olsun. $\boldsymbol{\gamma}$'nın yay uzunluğuna göre işaretli eğriliği şudur:
$$ \kappa_s = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')}{\lVert \boldsymbol{\gamma}' \rVert^3} = \frac{x'y'' - y'x''}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:gpc-signed-formula}
:::

::: proof
$v = \lVert \boldsymbol{\gamma}' \rVert$ olsun. Bu durumda $\mathbf{T} = \boldsymbol{\gamma}'/v$ ve $d/ds = (1/v)\,d/dt$ olur. Böylece
$$ \frac{d\mathbf{T}}{ds} = \frac{1}{v}\Big( \frac{\boldsymbol{\gamma}''}{v} - \frac{v'}{v^2}\boldsymbol{\gamma}' \Big) . $$
Determinant her sütunda doğrusaldır ve $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}') = 0$'dır. Dolayısıyla $\det(\mathbf{T}, d\mathbf{T}/ds) = \det(\boldsymbol{\gamma}'/v, \boldsymbol{\gamma}''/v^2) = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/v^3$ olur.
:::

::: example ex:gpc-signed-examples (Çemberler, elipsler ve grafikler)
$(r\cos t, r\sin t)$ çemberinde $\boldsymbol{\gamma}' = (-r\sin t, r\cos t)$ ve $\boldsymbol{\gamma}'' = (-r\cos t, -r\sin t)$ olur. Determinant $r^2$'dir ve $\kappa_s = r^2/r^3 = 1/r$ bulunur. Saat yönünde, $(r\cos t, -r\sin t)$ olarak dolaşıldığında $\kappa_s = -1/r$ olur.

$a, b > 0$ için $(a\cos t, b\sin t)$ elipsinde $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = ab\sin^2 t + ab\cos^2 t = ab$ olur, yani
$$ \kappa_s(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$ {#eq:gpc-ellipse-curvature}
$a > b$ için eğrilik, uzun eksenin uçları olan $t = 0, \pi$ noktalarında en büyüktür ve $a/b^2$'ye eşittir. Kısa eksenin uçlarında ise en küçüktür ve $b/a^2$'ye eşittir.

$C^2$ sınıfından bir fonksiyonun $(t, f(t))$ grafiğinde $\kappa_s = f''/(1 + f'^2)^{3/2}$ olur. İşareti $f''$'nün işaretidir, bu yüzden grafik, $f$'nin dışbükey olduğu yerlerde sola döner.
:::

İşaretli eğrilik, eğrinin dolaşıldığı yöne bağlıdır. $\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$ ise $\tilde{\mathbf{T}}(s) = -\mathbf{T}(-s)$ ve $\tilde{\mathbf{T}}'(s) = \mathbf{T}'(-s)$ olur, dolayısıyla $\tilde\kappa_s(s) = \det(-\mathbf{T}, \mathbf{T}')(-s) = -\kappa_s(-s)$ bulunur. Yön koruyan bir rijit hareket $\kappa_s$'yi korur, bir yansıma ise işaretini değiştirir; burulmada @prop:scv-invariance ile gösterilen durum da böyledir (@exr:gpc-reflection-sign).

## Açı fonksiyonları

Bir düzlem eğrisinin birim teğeti, $S^1$ birim çemberinin bir noktasıdır. Bu yüzden her $s$ için $\mathbf{T}(s) = \mathbf{e}(\alpha)$ olacak şekilde bir $\alpha$ açısı vardır. Açı yalnızca $2\pi$'nin bir katı farkıyla belirlidir. Onu, $s$ ile sürekli değişecek biçimde seçmek istiyoruz.

::: definition def:gpc-angle-function (Açı fonksiyonu)
$K \subseteq \mathbb{R}^m$ olsun ve $\boldsymbol{\varphi} : K \to S^1$ sürekli olsun. $\boldsymbol{\varphi}$'nin bir **açı fonksiyonu** (angle function), her $\mathbf{p} \in K$ için $\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$ olan sürekli bir $\theta : K \to \mathbb{R}$ fonksiyonudur. Regüler bir düzlem eğrisinin açı fonksiyonu, onun birim teğetinin açı fonksiyonudur.
:::

::: lean def:gpc-angle-function
:::

Açı fonksiyonlarının var olduğunun ispatında, $\mathbf{u} \cdot \mathbf{w} > 0$ olan iki birim vektör $\mathbf{u}$ ve $\mathbf{w}$ hakkında küçük bir olgu kullanılır. Şunu tanımlayın:
$$ \operatorname{ang}(\mathbf{u}, \mathbf{w}) = \arcsin \det(\mathbf{u}, \mathbf{w}) \in (-\pi/2, \pi/2) . $$ {#eq:gpc-ang}
$\mathbf{u}$ ve $J\mathbf{u}$ vektörleri bir ortonormal taban oluşturur ve $\mathbf{w} = (\mathbf{u} \cdot \mathbf{w})\mathbf{u} + \det(\mathbf{u}, \mathbf{w})\,J\mathbf{u}$ olur. $\delta = \operatorname{ang}(\mathbf{u}, \mathbf{w})$ için ikinci katsayı $\sin\delta$'dır, birinci katsayı ise $1 - \sin^2\delta$'nın pozitif kökü olan $\cos\delta$'dır. $\mathbf{e}(\alpha + \delta) = \cos\delta\,\mathbf{e}(\alpha) + \sin\delta\,J\mathbf{e}(\alpha)$ olduğundan şunu elde ederiz:
$$ \mathbf{u} = \mathbf{e}(\alpha) \implies \mathbf{w} = \mathbf{e}\big(\alpha + \operatorname{ang}(\mathbf{u}, \mathbf{w})\big) . $$ {#eq:gpc-ang-step}
$\operatorname{ang}$ fonksiyonu, $\mathbf{u} \cdot \mathbf{w} > 0$ olan ikililer kümesinde süreklidir ve $\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$'dır.

::: theorem thm:gpc-lifting (Açı fonksiyonlarının varlığı ve tekliği) {lean="none: this library has only the uniqueness of the angle function, not its existence"}
$K \subseteq \mathbb{R}^m$ kompakt ve dışbükey olsun, $\boldsymbol{\varphi} : K \to S^1$ sürekli olsun, $\mathbf{p}_0 \in K$ olsun ve $\theta_0$, $\boldsymbol{\varphi}(\mathbf{p}_0) = \mathbf{e}(\theta_0)$ olan bir açı olsun. Bu durumda $\boldsymbol{\varphi}$'nin $\theta(\mathbf{p}_0) = \theta_0$ olan tek bir $\theta$ açı fonksiyonu vardır.
:::

::: proof
Teklik. $\theta$ ve $\tilde\theta$ böyle iki açı fonksiyonu olsun. Her $\mathbf{p}$ için $\mathbf{e}(\theta(\mathbf{p})) = \mathbf{e}(\tilde\theta(\mathbf{p}))$ olur, dolayısıyla $g = (\theta - \tilde\theta)/2\pi$ tam sayı değerleri alır. $\mathbf{p} \in K$ için $\mathbf{p}_0$'dan $\mathbf{p}$'ye giden doğru parçası $K$ içindedir ve $g$ bu parça üzerinde süreklidir. Ara değer teoremi (@thm:intermediate-value) gereğince $g$ bu doğru parçası üzerinde sabittir, yani $g(\mathbf{p}) = g(\mathbf{p}_0) = 0$ olur.

Varlık. @thm:uniform-continuity-rn gereğince $\boldsymbol{\varphi}$, $K$ üzerinde düzgün süreklidir. Bu yüzden $\lVert \mathbf{p} - \mathbf{q} \rVert < \delta$ olduğunda $\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{q}) \rVert < \sqrt{2}$ olacak şekilde bir $\delta > 0$ vardır. Birim vektörler için $\lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w}$ olduğundan bu durumda $\boldsymbol{\varphi}(\mathbf{p}) \cdot \boldsymbol{\varphi}(\mathbf{q}) > 0$ olur. $K$ kümesi sınırlıdır, çapı örneğin $D$ olsun. $D/n < \delta$ olacak şekilde bir $n$ tam sayısı seçin. $\mathbf{p} \in K$ için $k = 0, \dots, n$ olmak üzere $\mathbf{p}_k = \mathbf{p}_0 + \frac{k}{n}(\mathbf{p} - \mathbf{p}_0)$ olsun. $K$ dışbükey olduğundan bu noktalar $K$ içindedir ve $\lVert \mathbf{p}_k - \mathbf{p}_{k-1} \rVert \le D/n < \delta$ olur. Şunu tanımlayın:
$$ \theta(\mathbf{p}) = \theta_0 + \sum_{k=1}^{n} \operatorname{ang}\big(\boldsymbol{\varphi}(\mathbf{p}_{k-1}), \boldsymbol{\varphi}(\mathbf{p}_k)\big) . $$
@eq:gpc-ang-step ve $k$ üzerinden tümevarımla $\boldsymbol{\varphi}(\mathbf{p}_k) = \mathbf{e}(\theta_0 + \text{ilk } k \text{ terim})$ olur, dolayısıyla $\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$ olur. Her $\mathbf{p}_k$, $\mathbf{p}$'ye sürekli bağlıdır ve komşu değerlerin her ikilisinin iç çarpımı pozitiftir, bu yüzden her terim $\mathbf{p}$'nin sürekli bir fonksiyonudur. $\mathbf{p} = \mathbf{p}_0$ için bütün terimler $\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$'dır, dolayısıyla $\theta(\mathbf{p}_0) = \theta_0$ olur.
:::

$[a, b]$ üzerinde regüler bir eğri için teoremi $K = [a, b]$ ile kullanırız. Aynı eğrinin iki açı fonksiyonu bir $2\pi k$ sabitiyle farklıdır, çünkü teklik gereğince her biri $a$'daki değeriyle belirlenir. Açık bir aralıkta da açı fonksiyonları vardır: onları artan bir kompakt aralıklar dizisi üzerinde kurun, teklik gereğince bunlar uyuşur. @sec:gpc-rotation-index kısmı teoremi bir dikdörtgen üzerinde, @sec:gpc-turning-tangents kısmı ise bir üçgen üzerinde kullanır.

::: proposition prop:gpc-angle-derivative (Açı, eğriliğin hızıyla değişir)
$\boldsymbol{\beta}$, $C^2$ sınıfından birim hızlı bir düzlem eğrisi ve $\theta$ onun bir açı fonksiyonu olsun. Bu durumda $\theta$, $C^1$ sınıfındandır ve $\theta' = \kappa_s$ olur.
:::

::: proof
$s_1$'i sabitleyin. $s_1$'e yakın $s$ için $\mathbf{T}(s_1) \cdot \mathbf{T}(s) > 0$ olur ve @eq:gpc-ang-step gereğince orada $\theta(s_1) + \operatorname{ang}(\mathbf{T}(s_1), \mathbf{T}(s))$ bir açı fonksiyonudur. Bu fonksiyon $s_1$'de $\theta$ ile uyuşur, bu yüzden teklik gereğince $s_1$ civarında $\theta$'ya eşittir. Arksinüsün türevi $1/\sqrt{1 - y^2}$'dir ve $s = s_1$'de $\det(\mathbf{T}(s_1), \mathbf{T}(s)) = 0$'dır. Böylece $\theta'(s_1) = \det(\mathbf{T}(s_1), \mathbf{T}'(s_1)) = \kappa_s(s_1)$ olur ve $\kappa_s$ süreklidir.
:::

::: lean prop:gpc-angle-derivative
:::

## Eğriliğinden eğriler

Uzayda Bölüm 1, bir eğriyi $\kappa$ ve $\tau$'dan yeniden kurmak için doğrusal denklem sistemleri üzerine bir teorem gerektiriyordu. Düzlemde açı, problemi iki integrale indirger ve $\kappa > 0$ koşulu gerekmez.

::: theorem thm:gpc-plane-fundamental (Düzlem eğrileri için temel teorem) {lean="none: this library has only the existence of the curve for the whole line, not the uniqueness up to a rigid motion"}
$\kappa$, bir $I$ aralığında sürekli olsun, $s_0 \in I$ olsun, $\mathbf{p}_0 \in \mathbb{R}^2$ ve $\theta_0 \in \mathbb{R}$ olsun. Şunları tanımlayın:
$$ \theta(s) = \theta_0 + \int_{s_0}^{s} \kappa(u)\,du , \qquad \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^{s} \mathbf{e}(\theta(u))\,du . $$ {#eq:gpc-rebuild}
Bu durumda $\boldsymbol{\beta}$, işaretli eğriliği $\kappa$ olan, $C^2$ sınıfından birim hızlı bir eğridir ve $\boldsymbol{\beta}(s_0) = \mathbf{p}_0$ ve $\mathbf{T}(s_0) = \mathbf{e}(\theta_0)$ olur. İşaretli eğriliği $\kappa$ olan $I$ üzerindeki her birim hızlı eğri, $\boldsymbol{\beta}$'nın bir yön koruyan rijit hareket altındaki görüntüsüdür.
:::

::: proof
Analizin temel teoremine göre $\boldsymbol{\beta}' = \mathbf{e}(\theta)$ olur, bunun uzunluğu $1$'dir ve $\mathbf{T}' = \theta'\,J\mathbf{e}(\theta) = \kappa\,J\mathbf{T}$ olur. Böylece $\boldsymbol{\beta}$'nın işaretli eğriliği $\kappa$'dır ve $s_0$'daki değerler doğrudur.

$\tilde{\boldsymbol{\beta}}$, işaretli eğriliği $\kappa$ olan başka bir birim hızlı eğri olsun ve $\tilde\theta$ onun bir açı fonksiyonu olsun. @prop:gpc-angle-derivative gereğince $\tilde\theta' = \kappa = \theta'$ olur, dolayısıyla bir $c$ sabiti için $\tilde\theta = \theta + c$ olur. $R$, $c$ kadar dönme olsun; yani $R\,\mathbf{e}(\alpha) = \mathbf{e}(\alpha + c)$ olsun. Bu durumda $\tilde{\mathbf{T}} = \mathbf{e}(\theta + c) = R\mathbf{T}$ olur, bu yüzden $\tilde{\boldsymbol{\beta}} - R\boldsymbol{\beta}$ farkının türevi $\mathbf{0}$'dır ve fark bir $\mathbf{b}$ sabitidir. $\mathbf{x} \mapsto R\mathbf{x} + \mathbf{b}$ dönüşümü bir yön koruyan rijit harekettir (@def:scv-rigid-motion).
:::

::: example ex:gpc-clothoid (Euler spirali)
$s_0 = 0$, $\mathbf{p}_0 = \mathbf{0}$ ve $\theta_0 = 0$ ile $\kappa(s) = s$ alın. Bu durumda $\theta(s) = s^2/2$ olur ve eğri şudur:
$$ \boldsymbol{\beta}(s) = \Big( \int_0^s \cos\frac{u^2}{2}\,du , \; \int_0^s \sin\frac{u^2}{2}\,du \Big) . $$
[Euler spirali]{.idx} ya da klotoit denen bu eğrinin eğriliği yay uzunluğuyla orantılıdır, bu yüzden yol ve demiryolu tasarımcıları onu bir doğruyu bir eğriye bağlamak için kullanır. $w = u^2/2$ değişken değiştirmesi birinci integrali $\int \cos w\,(2w)^{-1/2}\,dw$ biçimine getirir. $\cos w$'nin sıfırları arasındaki aralıklarda bu integralin parçaları işaret değiştirir ve küçülür, bu yüzden integral $s \to \infty$ iken yakınsar, ikincisi de öyle. Limitler, ikisi de $\sqrt{\pi}/2$'ye eşit olan Fresnel integralleridir; bu değeri ispatsız kabul ediyoruz. $\kappa$ tek fonksiyon olduğundan $\boldsymbol{\beta}(-s) = -\boldsymbol{\beta}(s)$ olur ve eğri $\pm(\sqrt{\pi}/2, \sqrt{\pi}/2)$ noktalarına doğru sarılır. @fig:gpc-angle eğriyi ve açı fonksiyonunu gösteriyor.
:::

::: figure fig:gpc-angle {fig=g3-gpc-angle width=1.0}
Solda: $-3.5 \le s \le 3.5$ için @ex:gpc-clothoid örneğindeki Euler spirali ve $s = -2, -1, 0, 1, 2$ noktalarındaki birim teğeti. Sağda: açı fonksiyonu $\theta(s) = s^2/2$. $s = \pm\sqrt{2\pi} \approx \pm 2.51$ noktalarında açı $\pi$'dir ve teğet $(-1, 0)$ yönünü gösterir.
:::

Genel bir $\kappa$ için @eq:gpc-rebuild içindeki integrallerin kapalı bir biçimi yoktur. Bir bilgisayar bunları bir kuadratür kuralıyla hesaplar; bu, @alg:scv-rebuild algoritmasındaki Runge-Kutta yönteminden daha basittir.

::: check chk:gpc-signed
1. $(t, t^2)$ ve $(t, -t^2)$ parabollerinin $t = 0$ noktasındaki işaretli eğriliğini bulun.
2. @eq:gpc-rebuild denklemini $\kappa(s) = 1/(1 + s^2)$, $s_0 = 0$, $\mathbf{p}_0 = \mathbf{0}$ ve $\theta_0 = 0$ ile kullanın. $\boldsymbol{\beta}(s) = (\operatorname{arsinh} s, \sqrt{1 + s^2} - 1)$ olduğunu, yani $\cosh x - 1$ grafiğinin bir parçası olduğunu gösterin.
3. $[0, 1]$ üzerindeki bir eğrinin bir açı fonksiyonu için $\theta(0) = 0.3$ olsun. Aynı eğrinin başka bir açı fonksiyonu $0$'da hangi değerleri alabilir?
:::
