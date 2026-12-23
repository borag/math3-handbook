---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/01-riemannian-metrics/exercises.md
source_hash: "3793da76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rmet-sphere-matrix {level=1}
$S^2$'nin yuvarlak metriğinin, $(\theta, \varphi) \mapsto (\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta)$ küresel koordinatlarındaki $(g_{ij})$ matrisini hesaplayın. @eq:rmet-change ile $u + iv = \cot\frac{\theta}{2} \, e^{i\varphi}$ stereografik koordinatlarına geçin.
:::

::: exercise exr:rmet-three-circles {level=1}
$S^2$'de, $\mathbb{R}^2$'de ve $\mathbb{H}^2$'de, bir noktaya uzaklığı $1$ olan noktaların çemberinin uzunluğunu hesaplayın.
:::

::: exercise exr:rmet-saddle {level=1}
$z = xy$'nin $\mathbb{R}^3$ içindeki grafiği, $(x, y) \mapsto (x, y, xy)$ ile $\mathbb{R}^2$ üzerinde bir metrik verir. $(g_{ij})$'yi ve $\sqrt{\det(g_{ij})}$ yoğunluğunu bulun.
:::

::: exercise exr:rmet-double-sine {level=1}
$0 < r < \frac{\pi}{2}$ olan $dr^2 + \sin^2(2r) \, d\theta^2$ metriği $r = 0$'da pürüzsüz müdür? $r = 0$'ın yakınında hangi koniye benzer?
:::

::: exercise exr:rmet-inversion {level=2}
$\mathbb{R}^n \setminus \{0\}$ üzerinde $\iota(x) = \frac{x}{|x|^2}$ olsun ve $\bar{g}$ düz metrik olsun. $\iota^*\bar{g} = |x|^{-4} \bar{g}$ olduğunu gösterin. $\mathbb{R}^n \setminus \{ 0 \}$ üzerinde, $\iota$, $e^{2u}\bar{g}$'nin bir izometrisi olacak biçimde bir $u$ fonksiyonu bulun.
:::

::: exercise exr:rmet-ball-volume {level=2}
$\mathbb{H}^3$ içinde $r$ yarıçaplı bir yuvarın hacminin $\pi(\sinh 2r - 2r)$ olduğunu gösterin. Bunu küçük $r$ için ve $r = 2$ için $\mathbb{R}^3$ içindeki yuvarla karşılaştırın.
:::

::: exercise exr:rmet-lens-volume {level=2}
@sec:rmet-quotients kısmındaki metriğiyle $L(p, q)$ mercek uzayının hacminin $\frac{2\pi^2}{p}$ olduğunu gösterin. $p \ne p'$ ise $L(p, q)$ ile $L(p', q')$'nün izometrik olmadığı sonucuna varın.
:::

::: exercise exr:rmet-product-composition {level=2}
1. $i = 1, 2$ için $\pi_i \colon M_i \to N_i$ Riemann batırmaları olsun. $\pi_1 \times \pi_2$'nin çarpım metrikleri için bir Riemann batırması olduğunu gösterin.
2. $\pi \colon M \to N$ ve $\rho \colon N \to P$ Riemann batırmaları olsun. $\rho \circ \pi$'nin bir Riemann batırması olduğunu gösterin.
:::

::: exercise exr:rmet-hopf-volume {level=2}
$S^3$ üzerinde, $0 < \chi < \frac{\pi}{2}$ ve $0 < \alpha, \beta < 2\pi$ ile $(z_1, z_2) = (\cos\chi \, e^{i\alpha}, \sin\chi \, e^{i\beta})$ koordinatlarını kullanın. $S^3$'ün metriğini ve hacmini bulun. Sonra $\chi$ ve $\alpha - \beta$ koordinatlarında $\mathbb{C}P^1$'in alanını hesaplayın ve @prop:rmet-submersion-volume önermesini Hopf dönüşümü için kontrol edin.
:::

::: exercise exr:rmet-torus-isometries {level=3}
$\Lambda \subset \mathbb{R}^2$, $0 < 2\langle a, b \rangle < |a|^2 < |b|^2$ olan indirgenmiş bir $a, b$ tabanı (@eq:rmet-reduced) bulunan bir kafes olsun. $\mathbb{R}^2/\Lambda$'nın her izometrisinin bir $x \mapsto \pm x + c$ dönüşümünden geldiğini gösterin. $\langle a, b \rangle = 0$ olan bir dikdörtgen kafes için ve $2\langle a, b \rangle = |a|^2$ ya da $|a| = |b|$ olan bir eşkenar dörtgen kafes için ne değişir?
:::

::: exercise exr:rmet-sl2 {level=3}
$SL(2, \mathbb{R})$'nin iki yanlı değişmez hiçbir Riemann metriği olmadığını gösterin.
:::

::: exercise exr:rmet-so3-invariant {level=3}
$g$, $S^2$ üzerinde, $SO(3)$'teki her dönme bir izometri olacak biçimde bir Riemann metriği olsun. $g$'nin yuvarlak metriğin bir sabit katı olduğunu gösterin.
:::

::: exercise exr:rmet-berger {level=3}
$X_1 = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$, $X_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $X_3 = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$ olsun; bunlar $SU(2)$'nin birim elemandaki teğet uzayının bir tabanıdır.

1. $SU(2)$ üzerindeki her sol değişmez metriğin, $X_1, X_2, X_3$'ün birbirine dik olduğu bir sol değişmez metriğe izometrik olduğunu gösterin.
2. Berger metrikleri, $X_1, X_2, X_3$'ün birbirine dik ve $|X_1| = \epsilon$ ile $|X_2| = |X_3| = 1$ olduğu metriklerdir. $SU(2)$'nin köşegen matrisleriyle sağ ötelemelerin izometri olduğunu ve $\frac12 H$'nin her $\epsilon$ için $S^2(\frac12)$ üzerine bir Riemann batırması olduğunu gösterin. Liflerin uzunluğunu bulun.
:::

::: exercise exr:rmet-cpn-isotropic {level=3}
$U(n + 1)$'in her matrisinin $\mathbb{C}P^n$'nin bir izometrisini verdiğini ve bu izometrilerin birim teğet vektörler üzerinde geçişli olduğunu gösterin. Demek ki $\mathbb{C}P^n$ homojen ve izotroptur.
:::

::: exercise exr:rmet-isothermal {level=4 source=gauss1825}
$g = E \, dx^2 + 2F \, dx \, dy + G \, dy^2$, $0 \in \mathbb{R}^2$'nin yakınında katsayıları gerçek analitik olan bir metrik ve $W = \sqrt{EG - F^2}$ olsun. $0$'ın yakınında, pozitif bir $\lambda$ fonksiyonuyla $g = \lambda(du^2 + dv^2)$ olan $(u, v)$ koordinatlarının var olduğunu gösterin. Karmaşık analitik bir $\varphi$ için $\frac{dx}{dy} = \varphi(x, y)$ diferansiyel denkleminin $0$'ın yakınında, $y$'ye ve başlangıç değerine analitik olarak bağlı çözümleri olduğunu kullanabilirsiniz.
:::

::: exercise exr:rmet-revolution {level=4 source=engman2004}
$0 < r < L$ olan $g = dr^2 + f(r)^2 d\theta^2$, @sec:rmet-warped kısmındaki gibi, $S^2$ üzerinde pürüzsüz bir metriğe kapanan bir metrik olsun. $(0, L)$ üzerinde pürüzsüz bir $z$ fonksiyonu için $F(r, \theta) = (f(r)\cos\theta, f(r)\sin\theta, z(r))$ olsun.

1. $F$'nin $g$ metriğini ancak ve ancak $z'^2 = 1 - f'^2$ ise indüklediğini gösterin. Demek ki böyle bir yüzey için $|f'| \le 1$ gereklidir.
2. İki merkezde de $K > 0$ olduğunu varsayın. $g$'yi indükleyen, $z' > 0$ olan ve görüntüsü iki merkezle birlikte pürüzsüz kompakt bir yüzey olan bir $F$'nin, ancak ve ancak $(0, L)$ üzerinde $|f'| < 1$ ise var olduğunu gösterin.
3. $\int_{r < s} K \, dV_g = 2\pi(1 - f'(s))$ olduğunu gösterin. Hiçbir $F$'nin bulunmadığı bir $g$ metriği verin.
:::

::: exercise exr:rmet-grid-error {level=2 compute=true}
Yarı düzlemde $(-1, 1)$'den $(1, 1)$'e uzaklığı, $m = 5$ ve @sec:rmet-computing kısmındaki ızgaralarla @alg:rmet-length-grid algoritmasını kullanarak hesaplayın. $\operatorname{arcosh} 3$ ile karşılaştırın. Sonra $200$ adımla $m = 10$ alın. Hata kaçta birine iner?
:::

::: exercise exr:rmet-lean-speed {level=2 lean=true}
$c(t) = \big( \frac{2t}{1 + t^2}, \frac{1 - t^2}{1 + t^2} \big)$ eğrisi birim çember üzerinde ilerler. Hızının $\frac{2}{1 + t^2}$ olduğunu elle gösterin. Sonra bulduğunuz iki türevi ve karelerinin toplamını Lean'de ispatlayın.
:::

## Konuşalım

- Bir hayvan düz bir simit üzerinde yaşıyor ve bir metre içindeki uzunlukları ve açıları ölçebiliyor. Dünyasının bir düzlem olmadığını bulabilir mi? Ne kadar uzağa yürümesi gerekir?
- Bu bölümdeki metriklerden hangilerini, bulunduğunuz odada çevrenizdeki yüzeyler olarak görebiliyorsunuz? Ötekiler için ne kullanıyorsunuz?
