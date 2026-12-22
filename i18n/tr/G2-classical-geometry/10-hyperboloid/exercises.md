---
title: Alıştırmalar
source: content/G2-classical-geometry/10-hyperboloid/exercises.md
source_hash: "328c1fd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hyb-distance-example {level=1}
Düzlemin $(1, 0)$ ve $(0, 1)$ noktalarını $\mathbf{H}^2$'ye yükseltin ve uzaklıklarını bulun.
:::

::: exercise exr:hyb-vector-type {level=1}
$(1, 2, 2)$, $(2, 1, 3)$ ve $(0, 3, 3)$ vektörlerini zaman benzeri, uzay benzeri ve ışık benzeri olarak ayırın. Zaman benzeri olanı ölçekleyerek $\mathbf{H}^2$'nin bir noktası yapın.
:::

::: exercise exr:hyb-reflection-branch {level=1}
$n = (\cosh s, 0, \sinh s)$ olsun. $r_n$'nin $p(t)$'yi $p(2s - t)$'ye götürdüğünü gösterin.
:::

::: exercise exr:hyb-lightlike-product {level=2}
$\ell$ ve $\ell'$, son koordinatları pozitif olan ışık benzeri vektörler olsun. $\langle \ell, \ell' \rangle \le 0$ olduğunu ve eşitliğin ancak ve ancak $\ell' = a \ell$ ise sağlandığını gösterin.
:::

::: exercise exr:hyb-transitive {level=2}
$\mathrm{O}^+(2,1)$'in $e_3$'ü $(1, 1, \sqrt{3})$'e götüren bir matrisini bulun.
:::

::: exercise exr:hyb-translation-distance {level=2}
$x = (0, \sinh y, \cosh y)$ olsun; bu, $B_t$'nin ekseninden $y$ uzaklığında bir noktadır. $\cosh d(x, B_t x) = 1 + \cosh^2 y \, (\cosh t - 1)$ olduğunu gösterin. Hangi noktalar en az yer değiştirir?
:::

::: exercise exr:hyb-pythagoras-compare {level=2}
Hiperbolik bir dik üçgende $c^2 > a^2 + b^2$ olduğunu gösterin. $f(u) = \ln \cosh \sqrt{u}$ fonksiyonunu ve $\tanh(s) / s$ ifadesinin azaldığı gerçeğini kullanın.
:::

::: exercise exr:hyb-equilateral {level=2}
Üç açısı $\pi / 4$ olan eşkenar üçgenin kenarını ve eksikliğini bulun.
:::

::: exercise exr:hyb-two-reflections-type {level=2}
$m = (1, 0, 0)$ olsun. $n = (\cosh 1, 0, \sinh 1)$, $n = (0, 1, 0)$ ve $n = (1, 1, 1)$ için $r_m r_n$ dönüşümünün türünü ve açısını ya da uzaklığını söyleyin.
:::

::: exercise exr:hyb-solve-sss {level=2 compute=true}
Kenarları $1$, $1.5$ ve $2$ olan üçgeni çözün. Eksikliğini bulun, aynı kenarlara sahip Öklid üçgeniyle karşılaştırın ve sinüs teoremini kontrol edin.
:::

::: exercise exr:hyb-classification-proof {level=3}
@thm:hyb-classification teoreminin 2. ve 3. maddelerini ispatlayın. Bir öteleme için, $A$'nın ekseninin iki ucundan her birini kendisinin bir katına götürdüğünü gösterin. Parabolik bir $A$ için önce üç özdeğerin de $1$ olduğunu gösterin.
:::

::: exercise exr:hyb-ultraparallel-distance {level=3}
$|\langle m, n \rangle| > 1$ olsun. $k$, $J(m \times n)$'nin bir katı olmak üzere $L_k$ doğrusunun $L_m$ ve $L_n$'ye dik olduğunu ve $L_k$'nin bu doğrular üzerindeki noktalarının, $\cosh \delta = |\langle m, n \rangle|$ olmak üzere, birbirinden $\delta$ uzaklığında bulunduğunu gösterin.
:::

::: exercise exr:hyb-aaa {level=3}
$\cosh c = (\cos \gamma + \cos \alpha \cos \beta) / (\sin \alpha \sin \beta)$ olduğunu gösterin. Aynı açılara sahip iki hiperbolik üçgenin eş olduğunu çıkarın.
:::

::: exercise exr:hyb-plane-separation {level=3}
$L_n$ bir doğru olsun. Uçları $L_n$ üzerinde olmayan bir doğru parçasının ancak ve ancak $\langle x, n \rangle$ değeri uçlarda zıt işaretli ise $L_n$ ile kesiştiğini gösterin. Buradan $\mathbf{H}^2$ için B4 aksiyomunu çıkarın.
:::

::: exercise exr:hyb-lobachevsky-unit {level=4 source=lobachevsky1840}
$\Pi$'nin $(0, \infty)$ aralığından $(0, \pi / 2)$ aralığına giden azalan bir birebir örten fonksiyon olduğunu ve $\tan(\Pi(d_1 + d_2) / 2) = \tan(\Pi(d_1) / 2) \tan(\Pi(d_2) / 2)$ olduğunu gösterin. Lobaçevski $\tan(\Pi(x) / 2) = a^{-x}$ yazdı. Uzunluk birimi bizim birimlerimizin $k$ katı olduğunda $a$'yı bulun.
:::

::: exercise exr:hyb-circle-length {level=4 source=bolyai1832}
$\mathbf{H}^2$'de bir $\gamma$ eğrisinin uzunluğu $\int \sqrt{\langle \gamma'(t), \gamma'(t) \rangle} \, dt$ ile verilir. $e_3$ merkezli $r$ yarıçaplı çemberin uzunluğunun $2 \pi \sinh r$ olduğunu gösterin. Bunu $2 \pi r$ ile karşılaştırın.
:::

::: exercise exr:hyb-stereographic {level=4 source=reynolds1993}
$\sigma(x) = (x_1, x_2) / (1 + x_3)$ olsun; bu, $\mathbf{H}^2$'nin $(0, 0, -1)$ noktasından $x_3 = 0$ düzlemine izdüşümüdür. $\sigma$'nın $\mathbf{H}^2$'yi açık birim diskin üzerine götürdüğünü ve her doğruyu bir çapa ya da birim çemberi dik açıyla kesen bir çemberin bir yayına götürdüğünü gösterin.
:::

## Konuşalım

- Fizikte $\mathbf{H}^2$'nin bir noktası bir gözlemcinin hızıdır ve $B_t$ gözlemciyi değiştirir. Işık hızına yakın hızların toplanması neden $\mathbf{H}^2$'de uzaklıkların toplanmasına benzer?
- $\mathbf{H}^2$'den düz diske giden her dönüşüm bir şeyi bozar. Bu bölümdeki hangi dönüşümler doğruları, hangileri açıları korur? Dünya haritalarıyla karşılaştırın.
