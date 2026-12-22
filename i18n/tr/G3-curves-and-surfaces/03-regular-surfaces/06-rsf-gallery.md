---
title: Dönel yüzeyler, regle yüzeyler ve tüpler
source: content/G3-curves-and-surfaces/03-regular-surfaces/06-rsf-gallery.md
source_hash: "a84f6e6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonraki bölümlerdeki yüzeylerin çoğu üç yapıdan gelir. Bir düzlem eğrisi bir eksen etrafında döner, bir doğru bir eğri boyunca hareket eder ya da küçük bir çember bir uzay eğrisi boyunca hareket eder. Her biri için yüzeyin nerede regüler olduğunu buluruz.

## Dönel yüzeyler

$\boldsymbol{\beta}(v) = (f(v), g(v))$, $v \in I$, $xz$-düzleminin $f > 0$ yarı düzlemindeki bir eğri olsun. Bu eğri $z$-ekseni etrafında dönerken [[surface-of-revolution|dönel yüzeyi]] çizer:
$$ \mathbf{x}(u, v) = \big( f(v) \cos u, \ f(v) \sin u, \ g(v) \big) . $$ {#eq:rsf-revolution}
$u = \text{sabit}$ eğrilerine [meridyen]{.idx}ler, $v = \text{sabit}$ eğrilerine ise [paralel]{.idx}ler denir.

::: proposition prop:rsf-revolution (Dönel yüzeyler regülerdir)
$\boldsymbol{\beta}$, açık bir $I$ aralığında regüler ve birebir olsun ve görüntüsü üzerinde sürekli bir tersi bulunsun. O zaman @eq:rsf-revolution ile verilen $S$ görüntüsü regüler bir yüzeydir ve $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert = f\sqrt{f'^2 + g'^2}$ olur.
:::

::: proof
Norm, N2'deki @eq:surf-revolution-normal ile verilir ve $f > 0$, $\boldsymbol{\beta}' \ne \mathbf{0}$ olduğundan pozitiftir. $\mathbf{x}$'in $(0, 2\pi) \times I$ ve $(-\pi, \pi) \times I$ üzerindeki kısıtlamalarını alın. Bunlar $S$'yi örter. Birincisinde görüntünün bir $(x, y, z)$ noktası, $u$'yu $(0, 2\pi)$ içindeki kutupsal açısı olarak belirler. Bu açı, $\{y = 0, x \ge 0\}$ yarı düzlemi dışında süreklidir. Ayrıca $v = \boldsymbol{\beta}^{-1}\big( \sqrt{x^2 + y^2}, z \big)$ de süreklidir. Böylece kısıtlama, sürekli bir tersi olan birebir bir dönüşümdür ve görüntüsü, yani $S$'den bir meridyen çıkarılarak elde edilen küme, $S$'de açıktır. İkinci harita da aynıdır.
:::

$f = A + R\cos v$, $g = R\sin v$ ve $A > R > 0$ olan [[torus|simit]] için profil eğrisi kapalı bir çemberdir. $v$'yi, çemberi örten ve uzunluğu $2\pi$'den küçük iki açık aralıkla kısıtlayın; aynı ispat dört haritayla geçerli olur. Alan elemanı $R(A + R\cos v)$'dir. $I = \mathbb{R}$ üzerinde $f = \cosh v$ ve $g = v$ ile verilen yüzey [katenoit]{.idx}tir. Bir zincir eğrisinin dönel yüzeyidir ve Bölüm 11 onun bir minimal yüzey olduğunu gösterir.

## Regle yüzeyler

::: definition def:rsf-ruled-surface (Regle yüzey)
$\boldsymbol{\alpha}$ ve $\mathbf{w}$, açık bir $J$ aralığından $\mathbb{R}^3$'e giden pürüzsüz dönüşümler olsun ve $\mathbf{w}(t) \ne \mathbf{0}$ olsun. Her noktasının yakınında şu biçimde bir haritayla verilen regüler bir yüzeye **regle yüzey** (ruled surface) denir:
$$ \mathbf{x}(t, v) = \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t) . $$ {#eq:rsf-ruled}
$v \mapsto \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$ doğrularına [ana doğru]{.idx}lar, $\boldsymbol{\alpha}$ eğrisine ise bir [dayanak eğrisi]{.idx} denir.
:::

::: lean def:rsf-ruled-surface
:::

@eq:rsf-ruled eşitliğinden $\mathbf{x}_t = \boldsymbol{\alpha}' + v\,\mathbf{w}'$ ve $\mathbf{x}_v = \mathbf{w}$ olur. Bu yüzden dönüşüm, şu koşulun sağlandığı yerlerde regülerdir:
$$ \mathbf{x}_t \times \mathbf{x}_v = \boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0} . $$ {#eq:rsf-ruled-normal}

::: example ex:rsf-ruled (Silindirler, koniler ve helikoit)
1. Bir [genel silindir]{.idx}de $\mathbf{w}$ sabittir. $z = 0$ içindeki regüler bir düzlem eğrisi $\boldsymbol{\alpha}$ ve $\mathbf{w} = \mathbf{e}_3$ için @eq:rsf-ruled-normal koşulu $\boldsymbol{\alpha}' \times \mathbf{e}_3 \ne \mathbf{0}$ olur.
2. Bir [genel koni]{.idx}de $\boldsymbol{\alpha}$ sabittir; bu nokta tepe noktasıdır. Birim küre üzerindeki regüler bir $\mathbf{w}$ eğrisi ve $v > 0$ için @eq:rsf-ruled-normal koşulu $v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$ olur, çünkü $\mathbf{w}' \perp \mathbf{w}$. @prop:rsf-cone önermesinin gerektirdiği gibi, $v = 0$ tepe noktası yüzeyin üzerinde değildir.
3. $c \ne 0$ olmak üzere [helikoit]{.idx} $\mathbf{x}(t, v) = (v\cos t, v\sin t, ct)$ için $\boldsymbol{\alpha} = (0, 0, ct)$ ve $\mathbf{w} = (\cos t, \sin t, 0)$ olur. Burada $\mathbf{x}_t \times \mathbf{x}_v = (-c\sin t, c\cos t, -v)$ ve uzunluğu $\sqrt{c^2 + v^2} > 0$'dır. Görüntünün bir $(x, y, z)$ noktası $t = z/c$ ve $v = x\cos t + y\sin t$ değerlerini geri verir ve ikisi de süreklidir. Dolayısıyla $\mathbf{x}$, bütün $\mathbb{R}^2$ üzerinde tek bir haritadır.
:::

Bir yüzey birden fazla doğru ailesi içerebilir.

::: definition def:rsf-doubly-ruled (Çift regle yüzey)
Regüler bir yüzeyin her noktasından, noktanın yakınındaki açık parçaları yüzeyde kalan iki farklı doğru geçiyorsa bu yüzeye **çift regle yüzey** (doubly ruled surface) denir.
:::

::: lean def:rsf-doubly-ruled
:::

::: proposition prop:rsf-hyperboloid-ruled (Hiperboloit çift regle yüzeydir)
$S \colon x^2 + y^2 - z^2 = 1$ hiperboloidinin her $\mathbf{p}$ noktasından, $S$ içinde kalan tam iki doğru geçer. $\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$ ile bu doğrular $\boldsymbol{\alpha}(t) + v\,\big( \boldsymbol{\alpha}'(t) \pm \mathbf{e}_3 \big)$ doğrularıdır.
:::

::: proof
$\mathbf{d} \ne \mathbf{0}$ olsun. $\mathbf{p} \in S$ olduğundan $\mathbf{p} + s\mathbf{d}$ noktası ancak ve ancak şu eşitlik sağlanırsa $S$ üzerindedir:
$$ 2s\,(p_1d_1 + p_2d_2 - p_3d_3) + s^2\,(d_1^2 + d_2^2 - d_3^2) = 0 . $$
Bu, her $s$ için ancak ve ancak iki parantez de $0$ ise sağlanır. $d_3 = 0$ ise ikinci parantez $\mathbf{d} = \mathbf{0}$ verir. Bu yüzden $\mathbf{d}$'yi $d_3 = 1$ olacak şekilde ölçekleyebiliriz. O zaman $(d_1, d_2)$ birim çember üzerinde ve $p_1x + p_2y = p_3$ doğrusu üzerindedir. Bu doğrunun orijine uzaklığı $|p_3|/\sqrt{p_1^2 + p_2^2} = |p_3|/\sqrt{1 + p_3^2} < 1$'dir, bu yüzden doğru çemberle tam iki noktada kesişir.

İkinci iddia için $\boldsymbol{\alpha}(t) + v\,(\boldsymbol{\alpha}' \pm \mathbf{e}_3) = (\cos t - v\sin t, \ \sin t + v\cos t, \ \pm v)$ noktası için $x^2 + y^2 = 1 + v^2 = 1 + z^2$ olur, yani bu doğrular $S$ içindedir. Bu noktanın ilk iki koordinatı, $(1, v)$ vektörünün $t$ açısı kadar döndürülmüş hâlidir. $\mathbf{p} \in S$ ve $v = \pm p_3$ olsun. $(1, v)$ ve $(p_1, p_2)$ vektörlerinin uzunlukları aynıdır, ikisi de $\sqrt{1 + p_3^2}$'dir, bu yüzden bir $t$ açısı kadar dönme birini ötekine götürür. O zaman $\mathbf{p}$, her işaret için bu $t$ ile verilen doğrunun üzerindedir. İki doğrunun doğrultuları $\boldsymbol{\alpha}' \pm \mathbf{e}_3$'tür, dolayısıyla farklıdırlar.
:::

::: lean prop:rsf-hyperboloid-ruled
:::

@fig:rsf-ruled içindeki resim hiperboloit üzerindeki iki aileyi, helikoit ve bir tüple birlikte gösterir. $z = xy$ hiperbolik paraboloidi de çift regle yüzeydir (@exr:rsf-saddle-ruled). Bir düzlem ise her noktasından geçen ve her doğrultuda olan bir doğru içerir.

## Tüpler

$\boldsymbol{\beta}$, yay uzunluğuyla parametrelenmiş ve eğriliği $\kappa > 0$ olan bir eğri olsun. Böylece $\mathbf{T}, \mathbf{N}, \mathbf{B}$ ile bir [[frenet-frame|Frenet çatısı]] vardır. $r > 0$ olsun.

::: definition def:rsf-tube (Tüp)
$\boldsymbol{\beta}$ etrafındaki $r$ yarıçaplı **tüp** (tube), şu dönüşümün görüntüsüdür:
$$ \mathbf{x}(s, \theta) = \boldsymbol{\beta}(s) + r\,\big( \cos\theta\,\mathbf{N}(s) + \sin\theta\,\mathbf{B}(s) \big) . $$ {#eq:rsf-tube}
:::

::: lean def:rsf-tube
:::

$\mathbf{n} = \cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{B}$ ve $\mathbf{e} = -\sin\theta\,\mathbf{N} + \cos\theta\,\mathbf{B}$ olsun. @eq:cur-frenet Frenet denklemleri şunu verir:
$$ \mathbf{x}_s = (1 - r\kappa\cos\theta)\,\mathbf{T} + r\tau\,\mathbf{e} , \qquad \mathbf{x}_\theta = r\,\mathbf{e} , \qquad \mathbf{x}_s \times \mathbf{x}_\theta = -r\,(1 - r\kappa\cos\theta)\,\mathbf{n} . $$ {#eq:rsf-tube-normal}
Dolayısıyla tüp, $r\kappa\cos\theta \ne 1$ olan yerlerde regülerdir ve $r\kappa < 1$ ise her noktada regülerdir. Birim normal $\pm\mathbf{n}$'dir, yani çemberin merkezinden noktaya doğru olan yöndür. $\boldsymbol{\beta}$'nın birbirinden uzak iki yayı birbirine yaklaşırsa dönüşüm yine de kendisiyle kesişebilir. Çift noktası olmayan kapalı bir eğri ve yeterince küçük bir $r$ için tüp regüler bir yüzeydir. $\boldsymbol{\beta}$ düğümlüyse bu, düğümlü bir simittir. Bunu burada ispatlamıyoruz.

::: figure fig:rsf-ruled {fig=g3-rsf-ruled width=1.0}
Solda: helikoit ve ana doğruları. Ortada: $x^2 + y^2 - z^2 = 1$ hiperboloidi ve @prop:rsf-hyperboloid-ruled içindeki iki doğru ailesi. Sağda: $(\cos t, \sin t, 0.4t)$, $0 \le t \le 4\pi$ helisi etrafındaki $r = 0.3$ yarıçaplı tüp. Burada $r\kappa = 0.26$'dır.
:::

::: check chk:rsf-gallery
1. $f = \cos v$, $g = \sin v$ ile dönel yüzey olarak alınan kürenin meridyenlerini ve paralellerini bulun.
2. $\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, \cos t, \sin t)$ regle yüzeyi nerede regülerdir?
3. $A > r$ yarıçaplı bir çember etrafındaki tüpün, $\theta \mapsto \pi - \theta$ değişiminden sonra, $a = r$ ve $R = A$ ile @eq:surf-torus simidi olduğunu gösterin.
:::
