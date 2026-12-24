---
title: Riemann manifoldları üzerinde integral
source: content/G4-manifolds/09-integration-stokes/07-stk-riemannian.md
source_hash: "2add344c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küresel haritada $r$ yarıçaplı kürenin indüklenmiş metriği $g = r^2 \, d\varphi^2 + r^2 \sin^2\varphi \, d\theta^2$'dir. Küçük bir koordinat dikdörtgeninin kenarları $r \, d\varphi$ ve $r \sin\varphi \, d\theta$'dır ve birbirine diktir. Bu yüzden alanı $r^2 \sin\varphi \, d\varphi \, d\theta$ olur ve $\sqrt{\det g} = r^2 \sin\varphi$ bulunur. Yönlendirilmiş bir Riemann manifoldu üzerinde bu çarpan tek bir hacim formu verir. Bu formla fonksiyonların integralini alır, hacimleri ölçer ve koordinatsız bir diverjans teoremi ispatlarız.

## Riemann hacim formu

::: definition def:stk-riemannian-volume (Riemann hacim formu) {lean="none: this library has orientations and volume forms, but not the Riemannian volume form"}
$(M, g)$, $n \ge 1$ boyutlu yönlendirilmiş bir Riemann manifoldu olsun (@def:tlie-riemannian-metric). Her teğet uzayın her pozitif ortonormal tabanı için $dV_g(e_1, \dots, e_n) = 1$ olan $dV_g$ $n$-formuna $M$'nin **Riemann hacim formu** (Riemannian volume form) denir. $M$'nin hacmi $\operatorname{Vol}(M) = \int_M dV_g$'dir. Kompakt destekli bir $f$ fonksiyonunun integrali $\int_M f \, dV_g$'dir.
:::

Form vardır ve tektir. İki pozitif ortonormal taban, determinantı $1$ olan bir ortogonal matrisle birbirinden ayrılır. Bu yüzden birindeki $1$ değeri, bütün tabanlardaki değeri belirler. Pozitif bir haritada, bir pozitif ortonormal $(e_j)$ tabanı için $\partial_i = \sum_j A_{ji} e_j$ olsun. O zaman $g_{ij} = (A^{\mathsf T} A)_{ij}$ olur, dolayısıyla $\det(g_{ij}) = (\det A)^2$ ve $dV_g(\partial_1, \dots, \partial_n) = \det A > 0$ bulunur. Böylece
$$ dV_g = \sqrt{\det(g_{ij})} \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:stk-volume-chart}
olur ve bu pürüzsüzdür. $\mathbb{R}^3$ içindeki, indüklenmiş metrikli yönlendirilmiş bir yüzeyde $dV_g$, @lem:stk-dictionary içindeki $dA$ alan formudur. $r$ yarıçaplı kürenin alanı $\int_0^{2\pi}\!\int_0^\pi r^2 \sin\varphi \, d\varphi \, d\theta = 4\pi r^2$'dir. Simidin alanı da @prop:stk-torus-area içindeki $4\pi^2 R r$'dir.

::: example ex:stk-so3-volume (Dönme grubunun hacmi)
$SO(3)$'e, @ex:tlie-so3-metric içindeki, $\mathbb{R}^9$'dan $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$ ile indüklenen iki yanlı değişmez metriği verin. @prop:smf-so3-ball gereğince, $w/|w|$ ekseni etrafında $t = |w|$ açısıyla yapılan $\exp(\hat w)$ dönmesi, $|w| < \pi$ açık yuvarı üzerinde bir harita verir. Bu harita, $\pi$ açısıyla yapılan dönmeleri, yani $2$ boyutlu bir kümeyi, kaçırır. Bu haritada @eq:stk-volume-chart içindeki yoğunluk şudur:
$$ \sqrt{\det g} = 2\sqrt{2} \cdot \frac{2(1 - \cos t)}{t^2} . $$
$w = 0$ noktasında bu değer $2\sqrt{2}$'dir, çünkü $\hat e_1, \hat e_2, \hat e_3$, $\mathbb{R}^9$ içinde ortogonaldir ve uzunlukları $\sqrt{2}$'dir. $2(1 - \cos t)/t^2$ çarpanı $\exp$'in diferansiyelinden gelir ve burada türetmiyoruz. Onun yerine sayısal olarak kontrol ederiz: `SO3Density` programı $\sqrt{\det g}$ değerini dönmenin türevlerinden hesaplar ve formülle $10^{-8}$ duyarlıkla uyuşur. $w$'nin küresel koordinatlarında, @lem:stk-null-sets gereğince,
$$ \operatorname{Vol}(SO(3)) = 2\sqrt{2} \int_0^\pi \frac{2(1 - \cos t)}{t^2} \, 4\pi t^2 \, dt = 2\sqrt{2} \cdot 4\pi \cdot 2\pi = 16\sqrt{2} \, \pi^2 \approx 223.3 . $$
$\hat e_1, \hat e_2, \hat e_3$'ün ortonormal olduğu $\frac{1}{2} \operatorname{tr}(A^{\mathsf T} B)$ metriğiyle hacim $8\pi^2$ olur.
:::

## Diverjans ve Laplace operatörü

$\mathbb{R}^n$ üzerinde diverjans, bir akışın hacmi nasıl değiştirdiğini ölçer: $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ (@prop:dfm-divergence-free). Bir Riemann manifoldu üzerinde bunu tanım olarak alırız.

::: definition def:stk-divergence (Diverjans ve Laplace-Beltrami operatörü) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
$(M, g)$ yönlendirilmiş bir Riemann manifoldu ve $X$, $M$ üzerinde bir vektör alanı olsun. Şu koşulu sağlayan $\operatorname{div} X$ fonksiyonuna $X$'in **Riemann manifoldu üzerinde diverjans**ı (divergence on a Riemannian manifold) denir:
$$ \mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g . $$ {#eq:stk-divergence}
Bir $f$ fonksiyonunu $\Delta f = \operatorname{div}(\operatorname{grad} f)$ fonksiyonuna götüren operatöre **Laplace-Beltrami operatörü** (Laplace-Beltrami operator) denir.
:::

Cartan formülü (@thm:dfm-cartan) gereğince $\mathcal{L}_X dV_g = d(i_X dV_g) + i_X(d \, dV_g) = d(i_X dV_g)$ olur, çünkü $d \, dV_g$, bir $n$-manifold üzerinde $(n + 1)$-formdur. Bir haritada $\sqrt{g} = \sqrt{\det(g_{ij})}$ alınırsa @eq:dfm-interior-covectors, $i_X dV_g = \sum_i (-1)^{i-1} \sqrt{g} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$ verir ve bunun $d$'si şunu verir:
$$ \operatorname{div} X = \frac{1}{\sqrt{g}} \sum_{i} \frac{\partial (\sqrt{g} X^i)}{\partial x^i} , \qquad \Delta f = \frac{1}{\sqrt{g}} \sum_{i, j} \frac{\partial}{\partial x^i} \Big( \sqrt{g} \, g^{ij} \frac{\partial f}{\partial x^j} \Big) . $$ {#eq:stk-divergence-chart}
$\mathbb{R}^n$ üzerinde bunlar, N2'deki diverjans ve [[laplacian|Laplace operatörü]] ile aynıdır. Formüller yönlendirmeyi kullanmaz, bu yüzden diverjans ve $\Delta$ her Riemann manifoldu üzerinde tanımlıdır.

::: theorem thm:stk-divergence (Riemann manifoldu üzerinde diverjans teoremi) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
$(M, g)$ sınırı olan, kompakt, yönlendirilmiş bir Riemann manifoldu olsun. $\partial M$ üzerinde indüklenmiş metrik, sınır yönlendirmesi ve dış birim normal $N$ olsun. $M$ üzerindeki her $X$ vektör alanı için
$$ \int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \langle X, N \rangle \, dV_{\partial M} . $$ {#eq:stk-divergence-theorem}
:::

::: proof
@eq:stk-divergence ve Cartan formülü gereğince $(\operatorname{div} X) \, dV_g = d(i_X dV_g)$ olur ve Stokes teoremi $\int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \iota^*(i_X dV_g)$ verir. $p \in \partial M$ noktasında $X = \langle X, N \rangle N + T$ yazın; burada $T$, $\partial M$'ye teğettir. $T_p\partial M$'nin $n - 1$ vektörü üzerinde $i_T dV_g$ sıfırdır, çünkü $n - 1$ boyutlu bir uzayın $n$ vektörü bağımlıdır. $T_p\partial M$'nin pozitif ortonormal bir $(e_1, \dots, e_{n-1})$ tabanı için $T_pM$'nin $(N, e_1, \dots, e_{n-1})$ tabanı pozitif ve ortonormaldir, dolayısıyla $(i_N dV_g)(e_1, \dots, e_{n-1}) = 1$ olur. Böylece $\iota^*(i_X dV_g) = \langle X, N \rangle \, dV_{\partial M}$ bulunur.
:::

::: example ex:stk-cap (Kürenin bir kalotu)
$S^2$ üzerinde $Y = \operatorname{grad} z = e_3 - z p$ olsun (@eq:tlie-gradient-height). @eq:dfm-gradient-lie gereğince $\mathcal{L}_Y \omega = -2z \, \omega$ olur, yani $\operatorname{div} Y = -2z$ ve $\Delta z = -2z$. $D$, $-1 < c < 1$ için $z \ge c$ kalotu olsun. Arşimet'e göre $z$ ve $z + dz$ yükseklikleri arasındaki alan $2\pi \, dz$'dir, dolayısıyla
$$ \int_D (\operatorname{div} Y) \, dA = \int_c^1 (-2z) \, 2\pi \, dz = -2\pi(1 - c^2) . $$
$z = c$ sınır çemberinin uzunluğu $2\pi\sqrt{1 - c^2}$'dir. Kalotun dış normali $N$ meridyen boyunca güneye bakar. $Y$ ise kuzeye bakar ve uzunluğu $\sqrt{1 - c^2}$'dir, bu yüzden $\langle Y, N \rangle = -\sqrt{1 - c^2}$ olur. Akı $-2\pi(1 - c^2)$'dir; @thm:stk-divergence teoreminin söylediği de budur. @fig:stk-divergence alanı ve kalotu çiziyor.
:::

::: figure fig:stk-divergence {fig=g4-stk-divergence width=1.0}
$S^2$'nin bir kalotunda diverjans teoremi. (a) Küre üzerinde güney kutbundan kuzey kutbuna akan $\operatorname{grad} z$ alanı; $z \ge 0.3$ kalotu boyalı ve sınır çemberi görünüyor. (b) $\operatorname{div} Y = -2z$ fonksiyonunun bir meridyen boyunca $z$'ye göre grafiği. (c) @eq:stk-divergence-theorem eşitliğinin iki tarafı $c$'nin fonksiyonları olarak: kalot üzerinde $-2z$'nin integrali bir eğri, kenarından geçen akı noktalar olarak gösteriliyor ve ikisi de $-2\pi(1 - c^2)$ üzerindedir.
:::

Alan kalota kenarından girer ve orada sıkışır, çünkü $z > 0$ olan yerde diverjans negatiftir. Sınırı olmayan bütün kürede $\int_{S^2} (-2z) \, dA = 0$ olur; teorem de bunu gerektirir.

## Green özdeşlikleri

::: proposition prop:stk-green-identities (Green özdeşlikleri) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
$(M, g)$ sınırı olan, kompakt, yönlendirilmiş bir Riemann manifoldu olsun; $\partial M$ üzerinde dış birim normal $N$ ve pürüzsüz $f$, $h$ fonksiyonları verilsin. O zaman
$$ \int_M \big( f \, \Delta h + \langle \operatorname{grad} f, \operatorname{grad} h \rangle \big) \, dV_g = \int_{\partial M} f \, \langle \operatorname{grad} h, N \rangle \, dV_{\partial M} , $$ {#eq:stk-green-first}
$$ \int_M (f \, \Delta h - h \, \Delta f) \, dV_g = \int_{\partial M} \big( f \, \langle \operatorname{grad} h, N \rangle - h \, \langle \operatorname{grad} f, N \rangle \big) \, dV_{\partial M} . $$
$\partial M$ boşsa $\int_M \Delta f \, dV_g = 0$ ve $\int_M f \, \Delta f \, dV_g = -\int_M |\operatorname{grad} f|^2 \, dV_g$ olur.
:::

::: proof
Bir $X$ vektör alanı için $d$'nin çarpım kuralı $d(f \, i_X dV_g) = df \wedge i_X dV_g + f \, d(i_X dV_g)$ verir. $df \wedge dV_g = 0$ olduğundan, $i_X$'in antitüretme kuralı $df \wedge i_X dV_g = (Xf) \, dV_g$ verir. Böylece $\operatorname{div}(fX) = Xf + f \operatorname{div} X$ olur. $X = \operatorname{grad} h$ ve $Xf = \langle \operatorname{grad} f, \operatorname{grad} h \rangle$ ile @thm:stk-divergence birinci özdeşliği verir. İkincisi için $f$ ile $h$'nin yerlerini değiştirin ve çıkarın. $\partial M$ boş olduğunda birinci özdeşlikte önce $f = 1$, sonra $h = f$ alın.
:::

Sınırı olmayan kompakt ve bağlantılı bir manifoldda, $\Delta f = 0$ olan bir fonksiyonun son özdeşlik gereğince $\operatorname{grad} f = 0$ olur, yani fonksiyon sabittir. $S^2$ üzerinde $\Delta z = -2z$ ifadesi $\int_{S^2} z \, dA = 0$ ve $\int_{S^2} |\operatorname{grad} z|^2 \, dA = 2 \int_{S^2} z^2 \, dA$ sonuçlarını verir (@exr:stk-green-sphere). Bir Riemann manifoldu üzerinde Laplace operatörü ve özdeğerleri G8'in konusudur.

::: check chk:stk-riemannian
1. $\mathbb{R}^2$ üzerinde $g = du^2 + \cosh^2 u \, dv^2$ metriği için $dV_g$'yi bulun.
2. Birim küre üzerinde $f(\varphi, \theta) = \cos\varphi$ için @eq:stk-divergence-chart ile $\Delta f$'yi hesaplayın ve @ex:stk-cap ile karşılaştırın.
3. Sınırı olmayan kompakt ve yönlendirilmiş bir $M$ üzerinde her $X$ vektör alanı için $\int_M \operatorname{div} X \, dV_g = 0$ olduğunu gösterin.
:::
