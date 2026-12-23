---
title: "Hiperbolik uzay"
source: content/G8-riemannian-geometry/01-riemannian-metrics/06-rmet-hyperbolic.md
source_hash: "552f16e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küre, $\mathbb{R}^{n+1}$ içindeki $x \cdot x = 1$ kümesidir. Şimdi standart iç çarpımda bir işareti değiştirin:
$$ \langle x, y \rangle_{\mathrm{L}} = x_1 y_1 + \dots + x_n y_n - x_{n+1} y_{n+1} . $$ {#eq:rmet-lorentz}
Bu, imzası $(n, 1)$ olan simetrik çift doğrusal formdur (@def:form-signature). $\langle x, x \rangle_{\mathrm{L}} = -1$ kümesi, $x_{n+1} \ge 1$ ve $x_{n+1} \le -1$ olan iki kanatlı bir hiperboloittir. $x' \in \mathbb{R}^n$ ile $x = (x', x_{n+1})$ yazarız.

::: definition def:rmet-hyperbolic-space (Hiperbolik uzay)
$\mathbb{H}^n$ ile gösterilen **hiperbolik uzay** (hyperbolic space), üst kanat, yani $\langle x, x \rangle_{\mathrm{L}} = -1$ ve $x_{n+1} > 0$ olan $x$'lerin kümesidir; metriği, $\langle \cdot, \cdot \rangle_{\mathrm{L}}$'nin teğet uzaylarına kısıtlamasıdır.
:::

@eq:rmet-lorentz formu $\mathbb{R}^{n+1}$ üzerinde pozitif değildir, dolayısıyla teğet uzaylar üzerinde pozitif olduğunu kontrol etmeliyiz. Kanat, $x_{n+1} = \sqrt{1 + |x'|^2}$'nin grafiğidir, yani $n$ boyutlu bir manifolddur. $x$'teki bir $v$ teğet vektörü $\langle x, v \rangle_{\mathrm{L}} = 0$'ı sağlar, dolayısıyla $x' \cdot v' = x_{n+1} v_{n+1}$'dir. Cauchy-Schwarz eşitsizliğine göre $x_{n+1}^2 v_{n+1}^2 \le |x'|^2 |v'|^2 = (x_{n+1}^2 - 1) |v'|^2$'dir. Demek ki $v' \ne 0$ ise $v_{n+1}^2 < |v'|^2$, $v' = 0$ ise $v_{n+1} = 0$'dır. Bu nedenle $v \ne 0$ için $\langle v, v \rangle_{\mathrm{L}} > 0$'dır.

$(r, \omega) \mapsto (\sinh r \, \omega, \cosh r)$ dönüşümü $\mathbb{H}^n$'yi örter. $r$'ye göre türevi $(\cosh r \, \omega, \sinh r)$'dir ve bunun karesi $\cosh^2 r - \sinh^2 r = 1$'dir. $S^{n-1}$'e teğet bir vektör $\sinh r$ ile çarpılır. Demek ki
$$ g = dr^2 + \sinh^2 r \, ds^2 , $$ {#eq:rmet-hyperbolic-polar}
yani $n \ge 2$ için, @sec:rmet-warped kısmındaki, $f = \mathrm{sn}_{-1}$ olan dönel metriktir. $n = 1$ için $(\sinh r, \cosh r)$ eğrisinin hızı $1$'dir. Demek ki $r$, $e_{n+1}$'e uzaklıktır.

## Yuvar ve yarı uzay

$e = (0, \dots, 0, 1) \in \mathbb{R}^n$ olsun. Yuvar modeli $\mathbb{R}^n$'nin $\{ |b| < 1 \}$ birim yuvarı, yarı uzay modeli ise $\{ y \in \mathbb{R}^n : y_n > 0 \}$'dır; metrikleri şunlardır:
$$ g_{\mathrm{ball}} = \frac{4 (db_1^2 + \dots + db_n^2)}{(1 - |b|^2)^2} , \qquad g_{\mathrm{half}} = \frac{dy_1^2 + \dots + dy_n^2}{y_n^2} . $$

::: proposition prop:rmet-hyperbolic-models (Üç model)
$\mathbb{H}^n$'den yuvara giden $\sigma(x) = \frac{x'}{1 + x_{n+1}}$ ve yuvardan yarı uzaya giden $\kappa(b) = -e + \frac{2(b + e)}{|b + e|^2}$ dönüşümleri izometridir.
:::

::: proof
*$\sigma$ dönüşümü.* Bu, $(0, -1)$'den $x_{n+1} = 0$ hiperdüzlemi üzerine izdüşümdür. Kutupsal biçimde $\rho = \frac{\sinh r}{1 + \cosh r} = \tanh \frac{r}{2}$ ile $\sigma(\sinh r \, \omega, \cosh r) = \rho \omega$'dır ve $0 \le \rho < 1$'dir. $\sigma$'nın tersi
$$ b \mapsto \Big( \frac{2b}{1 - |b|^2}, \frac{1 + |b|^2}{1 - |b|^2} \Big) , $$ {#eq:rmet-sigma-inverse}
dönüşümüdür, dolayısıyla $\sigma$ bir difeomorfizmadır. Şimdi $d\rho = \frac{dr}{2\cosh^2(r/2)} = \frac{1 - \rho^2}{2} dr$ ve $\sinh r = \frac{2\rho}{1 - \rho^2}$'dir. Demek ki merkezden uzakta $dr^2 + \sinh^2 r \, ds^2 = \frac{4}{(1 - \rho^2)^2} ( d\rho^2 + \rho^2 ds^2 )$'dir ve parantezin içi düz metriktir. Merkezde eşitlik süreklilikten dolayı geçerlidir.

*$\kappa$ dönüşümü.* $z \ne 0$ için $\iota(z) = \frac{2z}{|z|^2}$ olsun. Türevi
$$ d\iota_z v = \frac{2}{|z|^2} \Big( v - 2 \frac{z \cdot v}{|z|^2} z \Big) , \qquad |d\iota_z v| = \frac{2|v|}{|z|^2} , $$ {#eq:rmet-inversion}
ile verilir, çünkü parantezin içi $v$'nin $z^\perp$ hiperdüzlemindeki yansımasıdır. $\kappa(b) = \iota(b + e) - e$ ve $\iota \circ \iota = \mathrm{id}$'dir, dolayısıyla iki tarafın da tanımlı olduğu yerde $\kappa \circ \kappa = \mathrm{id}$'dir. $\kappa(b)$'nin son koordinatı şudur:
$$ \kappa(b)_n = -1 + \frac{2(b_n + 1)}{|b + e|^2} = \frac{1 - |b|^2}{|b + e|^2} . $$ {#eq:rmet-kappa-height}
Demek ki $\kappa(b)$ ancak ve ancak $b$ yuvarda ise yarı uzaydadır. $\kappa$ kendi tersi olduğundan yuvardan yarı uzay üzerine bir difeomorfizmadır. @eq:rmet-inversion ve @eq:rmet-kappa-height gereğince $\frac{|d\kappa_b v|}{\kappa(b)_n} = \frac{2|v|}{1 - |b|^2}$'dir. Sol taraf $d\kappa_b v$'nin $g_{\mathrm{half}}$'taki uzunluğu, sağ taraf $v$'nin $g_{\mathrm{ball}}$'daki uzunluğudur.
:::

$n = 2$ için yarı uzay modeli, $K = -1$ olan (@thm:ccs-hyperbolic-curvature), @def:ccs-hyperbolic-plane ile tanımlanan hiperbolik düzlemdir. @fig:rmet-models içindeki resim, jeodeziklerinden (@thm:ccs-hyperbolic-geodesics) üçünü her modelde gösterir.

::: figure fig:rmet-models {fig=g8-rmet-models width=1.0}
$\mathbb{H}^2$'nin üç modelinde üç jeodezik (düz çizgi, kesikli, noktalı). (a) Hiperboloit üzerinde her biri $0$'dan geçen bir düzlemdedir. (b) Diskte bunlar iki çap ve birim çemberle dik açıyla kesişen bir yaydır. (c) Yarı düzlemde bunlar bir düşey doğru ve merkezleri $x$ ekseni üzerinde olan iki yarım çemberdir.
:::

::: example ex:rmet-half-plane-distance (En kısa olmayan bir doğru parçası)
Yarı düzlemde $p = (-1, 1)$ ve $q = (1, 1)$ olsun. Yatay doğru parçasının yüksekliği $1$'dir, dolayısıyla uzunluğu $2$'dir. İki nokta $x = \sqrt2\cos\theta$, $y = \sqrt2\sin\theta$ yarım çemberinin üzerinde de bulunur. Hızı, ters türevi $\ln\tan\frac{\theta}{2}$ olan $\frac{1}{\sin\theta}$'dır. Demek ki $\frac{\pi}{4}$'ten $\frac{3\pi}{4}$'e giden yayın uzunluğu $2\ln(1 + \sqrt2) = 1.76275$'tir. Bu, sonraki kısımdaki @eq:rmet-half-space-distance gereğince uzaklıktır.
:::

::: check chk:rmet-hyperbolic
1. $\sigma$, $(\sinh 1, 0, \dots, 0, \cosh 1)$ için yuvarın hangi noktasını verir?
2. $\kappa$ yuvarın merkezini nereye gönderir?
3. Yarı düzlemde $(0, 1)$'den $(0, 5)$'e giden düşey doğru parçasının uzunluğu nedir?
:::
