---
title: Sınıflandırma
source: content/G2-classical-geometry/02-plane-isometries/04-ipl-classification.md
source_hash: "722e0ddd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:ipl-three-reflections gereğince her izometri en çok üç yansımanın çarpımıdır. Önce iki yansımanın bütün çarpımlarını bulalım.

::: proposition prop:ipl-two-reflections (İki yansıma) {lean="none: the proof is long and is left to a later pass"}
$\ell$ ve $m$ iki doğru olsun.

1. $\ell$ ve $m$ paralelse, $\mathbf{w}$, $\ell$ üzerindeki bir noktadan $m$ üzerindeki en yakın noktaya giden vektör olsun. O zaman $\sigma_m \sigma_\ell = \tau_{2\mathbf{w}}$ olur. Bu, $\ell$'den $m$'ye giden vektörün iki katı kadar ötelemedir.
2. $\ell$ ve $m$ doğruları $P$ noktasında kesişiyorsa ve $\theta$, $\ell$'yi $P$ etrafında $m$'nin üzerine döndüren açıysa, $\sigma_m \sigma_\ell = \rho_{P, 2\theta}$ olur.
:::

@fig:ipl-two-reflections içindeki resim iki durumu gösterir.

::: proof
(1) $\mathbf{n}$, iki doğrunun da bir birim normal vektörü, $p$, $\ell$ üzerinde bir nokta ve $q = p + \mathbf{w}$, $m$ üzerindeki en yakın nokta olsun. Yani $\mathbf{w} = ((q - p) \cdot \mathbf{n}) \mathbf{n}$ olur. $y = \sigma_\ell(x)$ için $y \cdot \mathbf{n} = -x \cdot \mathbf{n} + 2 p \cdot \mathbf{n}$ olur. O zaman
$$\sigma_m(y) = y - 2 (y \cdot \mathbf{n} - q \cdot \mathbf{n}) \mathbf{n} = x + 2 \big( (q - p) \cdot \mathbf{n} \big) \mathbf{n} = x + 2\mathbf{w}.$$

(2) $\ell_0$ ve $m_0$, $O$ noktasından geçen ve sırasıyla $\ell$ ile $m$'ye paralel olan doğrular olsun. @def:ipl-reflection tanımındaki formül, $P$ noktası alınarak, $\sigma_\ell(x) = P + \sigma_{\ell_0}(x - P)$ verir, $m$ için de aynısı geçerlidir. Böylece $\sigma_m \sigma_\ell(x) = P + \sigma_{m_0} \sigma_{\ell_0}(x - P)$ olur ve $P = O$ durumunu incelemek yeter. $\ell$ ve $m$ doğrularının yönleri $\varphi$ ve $\varphi + \theta$ olsun. @prop:ipl-o2 gereğince çarpım $S_{\varphi + \theta} S_\varphi$ olur. Çarpımı açın ve toplam formüllerini kullanın: $S_\beta S_\alpha = R_{2(\beta - \alpha)}$. Demek ki çarpım $R_{2\theta}$'dır.
:::

::: figure fig:ipl-two-reflections {fig=g2-ipl-two-reflections width=1}
İki yansıma. Kesikli çizgili şekil, gri üçgenin $\ell$ doğrusuna göre görüntüsüdür ve renkli üçgen, onun $m$ doğrusuna göre görüntüsüdür. (a) Aralarındaki uzaklık $d$ olan paralel $\ell$ ve $m$ doğrularına göre yansımalarda üçgen $2d$ kadar kayar. (b) $P$ noktasında $\theta$ açısıyla kesişen $\ell$ ve $m$ doğrularına göre yansımalarda üçgen, $P$ etrafında $2\theta$ kadar döner.
:::

Yalnızca doğrular arasındaki açı ve aralarındaki uzaklık önemlidir. Bu yüzden bir $\rho_{P, \alpha}$ dönmesi, $P$ noktasından geçen ve aralarındaki açı $\alpha/2$ olan her doğru çifti için $\sigma_m \sigma_\ell$ çarpımıdır ve iki doğrudan birini serbestçe seçebiliriz. Aynı biçimde bir $\tau_{\mathbf{v}}$ ötelemesi, $\mathbf{v}$'ye dik olan ve aralarındaki uzaklık $\lVert \mathbf{v} \rVert / 2$ olan her doğru çifti için $\sigma_m \sigma_\ell$ çarpımıdır. Bu serbestliği @sec:ipl-composition kısmında kullanırız.

Üç yansımanın çarpımları yeni bir tür verir.

::: definition def:ipl-glide (Kayan yansıma)
Bir $\ell$ doğrusu ve $\ell$'ye paralel bir $\mathbf{v} \ne 0$ vektörü için $\tau_{\mathbf{v}} \sigma_\ell$ dönüşümüne **kayan yansıma** (glide reflection) denir. $\ell$ doğrusu onun [eksen]{.idx sub="kayan yansımanın"}idir.
:::

::: lean def:ipl-glide
:::

$\mathbf{v}$, $\ell$'ye paralel olduğunda $\sigma_\ell(x + \mathbf{v}) = \sigma_\ell(x) + \mathbf{v}$ olduğundan yansıma ile öteleme değişmelidir. Kayan yansımanın sabit noktası yoktur, çünkü $\ell$ üzerindeki her noktayı $\mathbf{v}$ kadar, diğer her noktayı da $\ell$'nin karşı tarafına taşır. Karesi $\tau_{2\mathbf{v}}$ ötelemesidir. Kumdaki bir ayak izi dizisi, @fig:ipl-glide içindeki resimde olduğu gibi, bir kayan yansımanın desenidir.

::: figure fig:ipl-glide {fig=g2-ipl-glide width=0.85}
$g$ kayan yansımasının $\ell$ ekseni boyunca ayak izleri. $g$ dönüşümü her sol ayağı bir sonraki sağ ayağa, her sağ ayağı bir sonraki sol ayağa taşır. $g^2$ dönüşümü, her ayağı aynı taraftaki bir sonraki ayağa taşıyan ötelemedir.
:::

::: theorem thm:ipl-chasles (Düzlem izometrilerinin sınıflandırılması) {lean="none: the proof is long and is left to a later pass"}
Düzlemin her izometrisi aşağıdakilerden biridir, ve yalnızca biridir:

1. birim dönüşüm;
2. $\mathbf{v} \ne 0$ olan bir $\tau_{\mathbf{v}}$ ötelemesi;
3. $\theta$ sayısı $2\pi$'nin katı olmayan bir $\rho_{P, \theta}$ dönmesi;
4. bir $\sigma_\ell$ yansıması;
5. bir kayan yansıma.
:::

::: proof
@thm:ipl-affine gereğince izometriyi $f(x) = Ax + b$ biçiminde yazın.

$f$ yön koruyan olsun. @prop:ipl-o2 gereğince $A = R_\theta$ olur. $R_\theta = I$ ise $f$ birim dönüşümdür ya da bir ötelemedir. Aksi hâlde $\det(I - R_\theta) = 2 - 2\cos\theta > 0$ olur, dolayısıyla $x = R_\theta x + b$ denkleminin tek bir $c$ çözümü vardır. O zaman $b = c - R_\theta c$ ve $f(x) = c + R_\theta(x - c) = \rho_{c, \theta}(x)$ olur.

$f$ yön değiştiren olsun. @prop:ipl-o2 gereğince $A = S_\varphi$ olur. Bu dönüşüm, $\varphi$ yönündeki $\mathbf{u}$ birim vektörünü sabit bırakır ve $\mathbf{n}$ birim normalini ters çevirir. $b = s\mathbf{u} + t\mathbf{n}$ yazın. $\ell$, $a \in \mathbb{R}$ olmak üzere $a\mathbf{u} + (t/2)\mathbf{n}$ noktalarından oluşan doğru olsun. $(t/2)\mathbf{n}$ noktası $\ell$ üzerindedir ve $\mathbf{n}$, $\ell$'nin bir birim normalidir. Böylece @def:ipl-reflection gereğince şu olur:
$$\sigma_\ell(x) = x - 2 (x \cdot \mathbf{n}) \mathbf{n} + t\mathbf{n} = Ax + t\mathbf{n},$$
çünkü $x \mapsto x - 2(x \cdot \mathbf{n})\mathbf{n}$ dönüşümü, $O$ noktasından geçen ve yönü $\mathbf{u}$ olan doğruya göre yansımadır. O zaman $f = \tau_{s\mathbf{u}} \sigma_\ell$ olur. $s = 0$ ise bu bir yansımadır, $s \ne 0$ ise ekseni $\ell$ olan bir kayan yansımadır.

Beş tür, sabit noktaları ve $\det A$'nın işareti bakımından birbirinden ayrılır. Birim dönüşüm her noktayı, dönme bir noktayı, yansıma bir doğruyu sabit bırakır; öteleme ve kayan yansıma ise hiçbir noktayı sabit bırakmaz. Sabit noktası olmayan iki türden öteleme yön koruyan, kayan yansıma yön değiştirendir.
:::

Teorem, 1830'da uzayda katı bir cismin yer değiştirmelerini sınıflandıran Michel Chasles'ın adını taşır [@chasles1830]. Tablo, her türün gerektirdiği yansıma sayısını verir. @cor:ipl-orientation gereğince yön koruyan bir izometri çift sayıda, yön değiştiren bir izometri tek sayıda yansıma ister. Kayan yansımanın sabit noktası olmadığından tek bir yansıma olamaz, bu yüzden üç yansıma gerektirir.

| Tür | Sabit noktalar | $\det A$ | En az yansıma |
| --- | --- | --- | --- |
| birim dönüşüm | hepsi | $1$ | $0$ |
| öteleme | yok | $1$ | $2$ |
| dönme | bir tane | $1$ | $2$ |
| yansıma | bir doğru | $-1$ | $1$ |
| kayan yansıma | yok | $-1$ | $3$ |

::: check chk:ipl-classification
1. $x = 1$ ve $x = 4$ doğruları $\ell$ ve $m$ olsun. $\sigma_m \sigma_\ell$ ve $\sigma_\ell \sigma_m$ dönüşümlerini bulun.
2. $(x, y) \mapsto (-x + 2, y + 3)$ dönüşümünün türünü ve eksenini bulun.
3. Dört yansımanın çarpımı bir kayan yansıma olabilir mi? Bir dönme olabilir mi?
:::
