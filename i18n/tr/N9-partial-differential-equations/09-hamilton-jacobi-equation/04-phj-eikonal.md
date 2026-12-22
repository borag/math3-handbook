---
title: "Eikonal denklemi"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/04-phj-eikonal.md
source_hash: "9b3b0dea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde, pürüzsüz bir eğri üzerinde $u = 0$ ile $|\nabla u| = 1$'i çözüyor ve pürüzsüz çözümün sona erdiği ilk noktayı arıyoruz. $\gamma \colon I \to \mathbb{R}^2$, bir $I$ açık aralığı üzerinde $|\gamma'| = 1$ olan $C^2$ sınıfından bir eğri, $J(x_1, x_2) = (-x_2, x_1)$ ve $\nu(y) = J\gamma'(y)$ eğrinin sol yanındaki birim normal olsun. @eq:cur-signed-curvature içindeki $\kappa$ işaretli eğriliği $\gamma'' = \kappa \nu$ ile tanımlanır. Eğrinin $\nu$'ye doğru büküldüğü yerde pozitiftir. $J^2 = -1$ olduğundan $\nu' = J\gamma'' = \kappa J\nu = -\kappa\gamma'$'dür.

$F = \frac12 (|p|^2 - 1)$ alırız. @eq:phj-system karakteristik sistemi şudur:
$$ x' = p , \qquad z' = |p|^2 = 1 , \qquad p' = 0 . $$
Eğri üzerindeki eğim @eq:phj-admissible gereğince eğriye normaldir ve uzunluğu $1$'dir. $\nu$'yü seçeriz. Çözüm şudur:
$$ X(y, s) = \gamma(y) + s\nu(y) , \qquad Z = s , \qquad P = \nu(y) . $$ {#eq:phj-normals}
Demek ki karakteristikler eğrinin düz normalleridir ve $s$ değeri normal boyunca uzunluktur.

::: proposition prop:phj-eikonal (Bir eğriye uzaklık ve ilk odak noktası) {lean="none: Mathlib has no distance to a curve with the first focal point and no smoothness of the distance function"}
$\gamma$, $\nu$ ve $\kappa$ yukarıdaki gibi olsun.

1. Her $y_0 \in I$ için bir $V_0 \ni y_0$ aralığı ve bir $N \supseteq \gamma(V_0)$ açık kümesi vardır ki $N$ üzerinde $|\nabla u| = 1$'in, $\gamma(V_0)$ üzerinde $u = 0$ ve $\nabla u(\gamma(y_0)) = \nu(y_0)$ olan tek bir $C^2$ $u$ çözümü vardır. Bu çözüm $u(\gamma(y) + s\nu(y)) = s$ ile verilir.
2. $D \subseteq N$, $\gamma(y_0)$ çevresinde açık bir disk olsun. $x$, $\gamma(y_0)$'a yeterince yakınsa $|u(x)|$, $x$'in $\gamma(V_0) \cap D$ yayına uzaklığıdır.
3. $X$'in türevi $(y, s)$'de ancak ve ancak $s\kappa(y) \ne 1$ ise tersinirdir. $\kappa(y) > 0$ için bu, normal boyunca ilk kez $s = \frac{1}{\kappa(y)}$'de, oskülatör çemberin merkezinde bozulur.
4. $y \in I$ ise ve $\gamma(y)$ eğrinin $x$'e en yakın bir noktasıysa, $|s| = |x - \gamma(y)|$ ve $s\kappa(y) \le 1$ ile $x = \gamma(y) + s\nu(y)$ olur.
:::

::: proof
1\. madde, $n = 2$, $g = 0$ ve $p_0 = \nu(y_0)$ ile @thm:phj-local teoremidir. @eq:phj-noncharacteristic matrisinin sütunları ortonormal $\gamma'(y_0)$ ve $\nu(y_0)$ vektörleridir. Formülü teoremin ispatı verir.

Madde 2. $x \in D$ için ve $\eta \in V_0$ olan her $\gamma(\eta) \in D$ noktası için, doğru parçası boyunca ortalama değer eşitsizliği $|u(x)| = |u(x) - u(\gamma(\eta))| \le |x - \gamma(\eta)|$ verir. $x$, $\gamma(y_0)$'a yeterince yakınsa, $\gamma(y) \in D$ olacak kadar $y_0$'a yakın bir $y$ ile $x = \gamma(y) + s\nu(y)$'dir. Bu nokta için $|x - \gamma(y)| = |s| = |u(x)|$'tir. Demek ki $|u(x)|$ minimumdur.

Madde 3. @eq:phj-normals gereğince $X_y = \gamma' + s\nu' = (1 - s\kappa)\gamma'$ ve $X_s = \nu$'dür, dolayısıyla $\det(X_y, X_s) = 1 - s\kappa(y)$ olur. Oskülatör çemberin merkezi $\gamma + \frac1\kappa \nu$'dür (@def:osculating-circle).

Madde 4. $f(\eta) = \frac12 |x - \gamma(\eta)|^2$ fonksiyonunun $\eta = y$'de bir minimumu vardır. Demek ki $f'(y) = -(x - \gamma) \cdot \gamma' = 0$'dır; bu $x - \gamma(y) = s\nu(y)$ verir. Ayrıca $0 \le f''(y) = |\gamma'|^2 - (x - \gamma) \cdot \gamma'' = 1 - s\kappa(y)$ olur.
:::

$\gamma(y) + \frac{1}{\kappa(y)}\nu(y)$ noktası, $y$'deki normalin [odak noktası]{.idx}dır. Eğriden normalleri boyunca çıkan ışık orada parlaklaşır. Odak noktaları [odak eğrisi]{.idx}ni oluşturur; bu, eğrilik merkezlerinin eğrisidir. 4. madde gereğince normal, eğriye uzaklığı en çok kendi odak noktasına kadar verir. Eğrinin başka bir parçası daha yakın olduğunda daha önce de durabilir.

::: example ex:phj-parabola (Bir parabole uzaklık)
Eğri, yukarı bakan $\nu = \frac{(-2a, 1)}{\sqrt{1 + 4a^2}}$ normaliyle $\gamma(a) = (a, a^2)$ olsun. Eğriliği $\kappa = 2(1 + 4a^2)^{-3/2}$'dir. Demek ki odak noktası şudur:
$$ \gamma + \frac1\kappa \nu = (a, a^2) + \frac{1 + 4a^2}{2} (-2a, 1) = \big( {-4a^3} , \; 3a^2 + \tfrac12 \big) . $$
Odak eğrisi, $(0, \frac12)$'de bir sivri ucu olan $16(x_2 - \frac12)^3 = 27x_1^2$'dir. En kısa odak uzaklığı $\frac12$'dir ve tepe noktasındadır; orada eğrilik en büyüktür ve $2$'dir.

Eksen üzerindeki $(0, h)$ noktasından uzaklığın karesi, $a^2 + (a^2 - h)^2$'nin $a$ üzerinden minimumudur; bu, $a^2 \ge 0$'ın ikinci dereceden bir fonksiyonudur. $h > 0$ için şunu verir:
$$ d(0, h) = \begin{cases} h , & 0 < h \le \frac12 , \\ \sqrt{h - \frac14} , & h \ge \frac12 . \end{cases} $$
$h > \frac12$ için, $a = \pm\sqrt{h - 1/2}$ olan, en yakın iki nokta vardır. Demek ki pürüzsüz çözüm sivri uçta sona erer ve oradan, @fig:phj-parabola içindeki resimde olduğu gibi, bir köşeler doğrusu başlar (@prop:phj-distance).
:::

::: figure fig:phj-parabola {fig=n9-phj-parabola width=0.75}
$x_2 = x_1^2$ parabolünün iç yanındaki normalleri; $a = -1, -\frac{9}{10}, \dots, 1$ için her biri kendi $(-4a^3, 3a^2 + \frac12)$ odak noktasına kadar çizilmiştir. Odak eğrisinin, tepe noktasından $\frac12$ uzaklıktaki $(0, \frac12)$'de bir sivri ucu vardır. Sivri ucun üstündeki kesikli doğru üzerinde, parabole uzaklığın bir köşesi vardır.
:::

Açılıştaki elipsin en büyük eğriliği $2$'dir ve uzun eksenin uçlarındadır. Demek ki orada köşeler $\frac12$ zamanında başlar (@exr:phj-ellipse).

## İki hız

Işığın hızı $x_2 = 0$ doğrusunun altında $c_1$, üstünde $c_2$ olsun. Bir düzlem cephe aşağıdan $(\sin \theta_1, \cos \theta_1)$ yönünde gelir, böylece $x_2 \le 0$ için $u = \frac{1}{c_1}(x_1 \sin \theta_1 + x_2 \cos \theta_1)$'dir. Her kapalı yanda $C^1$ sınıfından olan sürekli bir $u$ arıyoruz.

İki yanın doğru üzerindeki değerleri aynıdır, dolayısıyla orada $u_{x_1}$ türevleri de aynıdır. Üstteki gradyan $\frac{1}{c_2}(\sin \theta_2, \cos \theta_2)$ ise şu elde edilir:
$$ \frac{\sin \theta_1}{c_1} = \frac{\sin \theta_2}{c_2} . $$ {#eq:phj-snell}
Bu, Snell'in kırılma yasasıdır. Doğrunun üstündeki çözüm $u = \frac{1}{c_2}(x_1 \sin \theta_2 + x_2 \cos \theta_2)$'dir. @fig:phj-snell içindeki resmin gösterdiği gibi, cephenin doğru üzerinde bir köşesi vardır.

::: figure fig:phj-snell {fig=n9-phj-snell width=0.75}
Bir düzlem cephe, hızları altta $c_1 = 1$ ve üstte $c_2 = \frac23$ olan iki ortam arasındaki doğruyu geçiyor. Burada $\sin \theta_1 = \frac35$ ve $\sin \theta_2 = \frac25$'tir, dolayısıyla $\theta_1 = 36.9^\circ$ ve $\theta_2 = 23.6^\circ$'dir. İnce çizgiler $0.36$ zaman adımlarındaki cepheler, oklar ise karakteristiklerdir.
:::

::: check chk:phj-eikonal
1. Eğri, saat yönünün tersine dolaşılan birim çemberdir. Normallerinin odak noktaları nerededir?
2. Bir cephe $1$ hızından $2$ hızına geçiyor. İkinci yanda hangi $\theta_1$ açıları için bir cephe vardır?
:::
