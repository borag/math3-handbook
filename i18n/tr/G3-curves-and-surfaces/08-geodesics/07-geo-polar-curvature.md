---
title: Kutupsal koordinatlarda eğrilik
source: content/G3-curves-and-surfaces/08-geodesics/07-geo-polar-curvature.md
source_hash: "d19f51b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Jeodezik kutupsal koordinatlarda birinci temel formun tek bir katsayısı vardır, $G$. Ortogonal koordinatlardaki $K$ formülü de her radyal jeodezik boyunca $\sqrt{G}$ için bir diferansiyel denkleme dönüşür. Bu denklemin başlangıç değerleri bütün yüzeylerde aynıdır. Bu yüzden Gauss eğriliği jeodezik çemberlerin ne kadar hızlı büyüdüğünü söyler ve düz bir yüzey yerel olarak düzlemin bir parçasıdır.

## Jacobi denklemi

::: theorem thm:geo-jacobi-polar (Kutupsal koordinatlarda metrik)
$\mathbf{p}$ noktası etrafındaki jeodezik kutupsal koordinatlarda $E = 1$, $F = 0$ ve $g = \sqrt{G}$ olsun. O zaman, $K$ değeri $\mathbf{x}(\rho, \theta)$ noktasında alınmak üzere,
$$ g_{\rho\rho} + K\,g = 0 , $$ {#eq:geo-jacobi}
olur ve her $\theta$ için $\rho \to 0$ iken $g \to 0$ ve $g_\rho \to 1$ olur. Ayrıca $g = \rho\,h$ yazılır; burada $h(\rho, \theta)$, $(-\varepsilon, \varepsilon) \times \mathbb{R}$ üzerinde $h(0, \theta) = 1$ koşulunu sağlayan pürüzsüz bir fonksiyondur.
:::

::: proof
$u = \rho$, $v = \theta$, $E = 1$ ve $\sqrt{EG} = g$ alınca @eq:egr-orthogonal formülü şöyle olur:
$$ K = -\frac{1}{2g} \Big( \frac{G_\rho}{g} \Big)_\rho = -\frac{1}{2g}\,(2g_\rho)_\rho = -\frac{g_{\rho\rho}}{g} , $$
çünkü $G_\rho = 2g\,g_\rho$. Bu, @eq:geo-jacobi denklemidir.

Limitler için $\mathbf{u}(\theta) = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$ ve $\mathbf{u}^\perp(\theta) = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$ olsun. Zincir kuralına göre $\mathbf{x}_\theta = \rho\,d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp)$ olur. $\lvert \rho \rvert < \varepsilon$ için $h(\rho, \theta) = \lVert d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp) \rVert$ olsun. Normun içindeki vektör $(\rho, \theta)$ değişkenlerinin pürüzsüz bir fonksiyonudur ve sıfır değildir, çünkü $\exp_{\mathbf{p}}$, $B_\varepsilon(\mathbf{0})$ üzerinde bir difeomorfizmadır. Böylece $h$ pürüzsüzdür ve @thm:geo-exp-diffeo gereğince $h(0, \theta) = \lVert \mathbf{u}^\perp \rVert = 1$ olur. $\rho > 0$ için $g = \lVert \mathbf{x}_\theta \rVert = \rho h$ olur. O zaman $g \to 0$ ve $g_\rho = h + \rho h_\rho \to 1$ olur.
:::

@eq:geo-jacobi denklemi, bir radyal jeodezik boyunca **Jacobi denklemi** (Jacobi equation) olarak adlandırılır. $K$ sabit olduğunda denklemin katsayıları sabittir ve iki limiti sağlayan çözümü, $K > 0$, $K = 0$ ya da $K < 0$ için sırasıyla $\sin(\sqrt{K}\rho)/\sqrt{K}$, $\rho$ ya da $\sinh(\sqrt{-K}\rho)/\sqrt{-K}$ olur. Birim kürede bu, @sec:geo-exponential kısmının sonunda bulduğumuz gibi $\sqrt{G} = \sin\rho$ olur.

## Jeodezik çemberin uzunluğu

$g = \rho h$ fonksiyonu, $\rho = 0$ dâhil olmak üzere $(\rho, \theta)$ değişkenlerinde pürüzsüzdür. Bu yüzden orada $\rho$ cinsinden bir Taylor açılımı vardır. $g(0, \theta) = 0$ ve $g_\rho(0, \theta) = 1$ elde ederiz. @eq:geo-jacobi ve süreklilik gereğince $g_{\rho\rho}(0, \theta) = -K(\mathbf{p}) \cdot 0 = 0$ olur. @eq:geo-jacobi denkleminin $\rho$'ya göre türevi $g_{\rho\rho\rho} = -(K \circ \mathbf{x})_\rho\,g - (K \circ \mathbf{x})\,g_\rho$ şeklindedir. Burada $(K \circ \mathbf{x})_\rho = dK(\mathbf{x}_\rho)$ sınırlıdır, çünkü $\lVert \mathbf{x}_\rho \rVert = 1$ ve $g \to 0$ olur. Bu yüzden $g_{\rho\rho\rho}(0, \theta) = -K(\mathbf{p})$ olur. Taylor teoremini, kompakt $[0, \varepsilon/2] \times [0, 2\pi]$ kümesi üzerinde dördüncü türev için bir sınırla birlikte uygularsak şunu elde ederiz:
$$ g(\rho, \theta) = \rho - \frac{K(\mathbf{p})}{6}\,\rho^3 + R(\rho, \theta) , \qquad \lvert R(\rho, \theta) \rvert \le M\rho^4 , $$ {#eq:geo-g-taylor}
Burada $M$, $\theta$'ya bağlı olmayan bir sabittir.

::: theorem thm:geo-circumference (Bertrand, Diguet ve Puiseux) {lean="none: this library has only the step from the first formula to the second, not the expansion of the length of the geodesic circle"}
$C(r)$, $\mathbf{p}$ etrafındaki $r$ yarıçaplı jeodezik çemberin uzunluğu olsun. O zaman
$$ C(r) = 2\pi r - \frac{\pi}{3}\,K(\mathbf{p})\,r^3 + O(r^4) , \qquad K(\mathbf{p}) = \lim_{r \to 0} \frac{3}{\pi} \cdot \frac{2\pi r - C(r)}{r^3} . $$ {#eq:geo-circumference}
:::

::: proof
@eq:geo-g-taylor ifadesini $0 \le \theta \le 2\pi$ üzerinde $\rho = r$ alarak integre edin ve @eq:geo-circle-length kullanın.
:::

Yüzeydeki bir böcek $K(\mathbf{p})$ değerini bir iple ölçebilir. $\mathbf{p}$ noktasından her yönde $r$ uzaklığı kadar yürür, noktaları işaretler ve bu noktalardan geçen kapalı eğrinin uzunluğunu ölçer. Eğri $2\pi r$'den kısaysa eğrilik pozitiftir, uzunsa eğrilik negatiftir. Bu, $K$'nin içsel olduğunun bir ispatı daha olur ve hiçbir haritaya ihtiyaç duymaz. Aynı şekilde $r$ yarıçaplı jeodezik diskin alanı $\pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$ olur (@exr:geo-area-proof). @fig:geo-circumference içindeki resim, sabit eğrilikli üç yüzeyi karşılaştırır.

::: figure fig:geo-circumference {fig=g3-geo-circumference width=0.75}
$r$ yarıçaplı bir jeodezik çemberin uzunluğunun, düzlemdeki bir çemberin uzunluğuna oranı $C(r)/(2\pi r)$; sabit eğrilikleri $K = 1$, $0$ ve $-1$ olan yüzeylerde. Oranlar $\sin r/r$, $1$ ve $\sinh r/r$'dir. Kesikli eğriler, @eq:geo-circumference içindeki ilk terimler $1 - Kr^2/6$'dır. Bilgisayar @eq:geo-jacobi denklemini Runge-Kutta yöntemiyle çözdü ve kapalı biçimleri $10^{-10}$ duyarlılıkla kontrol etti.
:::

## Düz yüzeyler

Bütün noktalarında $K = 0$ olan bir yüzeye **düz yüzey** (flat surface) denir. Bölüm 7, düzleme yerel olarak izometrik olan bir yüzeyin düz olduğunu ispatladı. Şimdi bunun karşıtını ispatlayalım.

::: corollary cor:geo-flat (Düz yüzeyler yerel olarak düzlemdir)
$S$ yüzeyinin bütün noktalarında $K = 0$ ise her $\mathbf{p}$ noktasının, düzlemin bir açık diskine izometrik olan bir $V$ komşuluğu vardır.
:::

::: proof
$V$, $\mathbf{p}$ noktasının $\varepsilon$ yarıçaplı bir normal komşuluğu olsun. $K = 0$ ile @eq:geo-jacobi denklemi $g_{\rho\rho} = 0$ der, bu yüzden $0 < \rho < \varepsilon$ için $g = a(\theta)\rho + b(\theta)$ olur. @thm:geo-jacobi-polar teoreminin iki limiti $b = 0$ ve $a = 1$ verir, yani $G = \rho^2$ olur. $\boldsymbol{\iota} \colon T_{\mathbf{p}}S \to \mathbb{R}^2$, $\boldsymbol{\iota}(\mathbf{e}_1) = (1, 0)$ ve $\boldsymbol{\iota}(\mathbf{e}_2) = (0, 1)$ koşullarını sağlayan doğrusal izometri olsun ve $\boldsymbol{\psi} = \boldsymbol{\iota} \circ \exp_{\mathbf{p}}^{-1} \colon V \to B_\varepsilon(\mathbf{0})$ olsun. Bu bir difeomorfizmadır ve $\mathbf{x}(\rho, \theta)$ noktasını $(\rho\cos\theta, \rho\sin\theta)$ noktasına götürür. Her $\theta_0 < \theta < \theta_0 + 2\pi$ kümesinde hem $\mathbf{x}$ hem de düzlemin kutupsal haritası $E = 1$, $F = 0$, $G = \rho^2$ değerlerine sahiptir (@ex:egr-polar). Bu yüzden $\boldsymbol{\psi}$, @thm:ffm-isometry-criterion gereğince $V \setminus \{\mathbf{p}\}$ kümesinin her noktasında birinci temel formu korur. $\mathbf{p}$ noktasında diferansiyeli, @thm:geo-exp-diffeo gereğince iç çarpımları koruyan $\boldsymbol{\iota}$'dır. Böylece $\boldsymbol{\psi}$ bir izometridir.
:::

Silindir ve tepe noktası çıkarılmış koni düzdür. Bu yüzden onların her küçük parçası germeden düzleme yatırılabilir. Bölüm 12, Minding teoremini aynı yolla ispatlar: aynı sabit eğriliğe sahip iki yüzey yerel olarak izometriktir.

::: check chk:geo-polar-curvature
1. Birim küre üzerinde $g = \sin\rho$ için @eq:geo-jacobi denklemini kontrol edin.
2. Bir yüzeyde, $\mathbf{p}$ etrafındaki $0.1$ yarıçaplı jeodezik çemberin uzunluğu $0.6280$'dir. $K(\mathbf{p})$ değerini tahmin edin.
3. $\rho = 0$ yakınında $\sqrt{G} = \rho + \rho^2$ olan $d\rho^2 + G\,d\theta^2$ metriği veriliyor. Bu, neden pürüzsüz bir yüzeyin jeodezik kutupsal koordinatlarının metriği değildir?
:::
