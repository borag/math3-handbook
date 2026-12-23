---
title: Kürenin izometrileri
source: content/G2-classical-geometry/07-spherical-geometry/02-sph-isometries.md
source_hash: "9e1416e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kürenin bir hareketi bütün uzaklıkları korur. Bu kısımda bu hareketlerin ortogonal matrisler olduğunu ve her birinin en çok üç yansımanın çarpımı olduğunu ispatlayacağız.

::: definition def:sph-isometry (Kürenin izometrisi)
$S^2$'deki her $x$ ve $y$ için $d(f(x), f(y)) = d(x, y)$ koşulunu sağlayan bir $f : S^2 \to S^2$ dönüşümüne **kürenin izometrisi** (isometry of the sphere) denir.
:::

::: lean def:sph-isometry
:::

$d(x, y) = \arccos \langle x, y \rangle$ olduğundan ve arccos birebir olduğundan, kürenin bir $f$ dönüşümü ancak ve ancak iç çarpımları koruyorsa bir izometridir: her $x$ ve $y$ için $\langle f(x), f(y) \rangle = \langle x, y \rangle$.

## Yansımalar

Kutbu $n$ olan bir $C$ büyük çemberi, $n$'ye ortogonal olan düzlemde bulunur. $\mathbb{R}^3$'ün bu düzleme göre yansıması $I - 2 n n^{\mathsf{T}}$ Householder matrisidir.

::: definition def:sph-reflection (Büyük çembere göre yansıma)
Kutbu $n$ olan bir $C$ büyük çemberi için $S^2$'den $S^2$'ye giden
$$\sigma_C(x) = x - 2 \langle x, n \rangle n$$
dönüşümüne $C$'ye göre yansıma, yani bir **büyük çembere göre yansıma** (reflection in a great circle) denir.
:::

::: lean def:sph-reflection
:::

$\sigma_C$ dönüşümü $C$'nin her noktasını sabit tutar ve $\sigma_C \circ \sigma_C$ birim dönüşümdür. Bu dönüşüm determinantı $-1$ olan bir ortogonal matristir, bu yüzden iç çarpımları korur ve bir izometridir. Ekvator için $\sigma_C(x_1, x_2, x_3) = (x_1, x_2, -x_3)$ olur.

::: lemma lem:sph-swap (İki noktanın yerini değiştiren yansıma)
$x \ne y$, $S^2$'nin iki noktası olsun ve $C$, kutbu $n = (x - y)/|x - y|$ olan büyük çember olsun. O zaman $\sigma_C(x) = y$ ve $\sigma_C(y) = x$ olur. $S^2$'nin bir $z$ noktası ancak ve ancak $C$ üzerindeyse $d(z, x) = d(z, y)$ eşitliğini sağlar.
:::

::: proof
$\langle x, x - y \rangle = 1 - \langle x, y \rangle$ ve $|x - y|^2 = 2 - 2 \langle x, y \rangle$ olur. Böylece $2 \langle x, n \rangle n = 2 (1 - \langle x, y \rangle)(x - y)/|x - y|^2 = x - y$ ve $\sigma_C(x) = x - (x - y) = y$ bulunur. $\sigma_C$ kendisinin tersi olduğundan $\sigma_C(y) = x$ olur. İkinci iddia için: $d(z, x) = d(z, y)$ eşitliği ancak ve ancak $\langle z, x \rangle = \langle z, y \rangle$, yani $\langle z, x - y \rangle = 0$ ise sağlanır.
:::

::: lean lem:sph-swap
:::

## Bütün izometriler

Her $A \in \mathrm{O}(3)$ ortogonal matrisi iç çarpımları korur, bu yüzden küreyi kendisine götürür ve bir izometridir. Karşıtı, bu kısmın ana teoremidir.

::: theorem thm:sph-isometries (Kürenin izometrileri) {lean="none: the proof is long and is left to a later pass"}
$S^2$'nin her izometrisi, tek bir ortogonal matrisin kısıtlamasıdır. Böylece kürenin izometrileri bir grup oluşturur ve bu grup $\mathrm{O}(3)$'tür.
:::

::: proof
$f$ bir izometri olsun ve $e_1, e_2, e_3$ standart taban olsun. $f$ iç çarpımları koruduğu için $f(e_1), f(e_2), f(e_3)$ vektörleri ortonormaldir. Sütunları bu vektörler olan matris $A$ olsun. O zaman $A$ ortogonaldir ve $A e_i = f(e_i)$ olur.

$g = A^{-1} \circ f$ dönüşümü, $e_1$, $e_2$ ve $e_3$'ü sabit tutan bir $S^2$ izometrisidir. $x \in S^2$ ve her $i$ için şu sağlanır:
$$\langle g(x), e_i \rangle = \langle g(x), g(e_i) \rangle = \langle x, e_i \rangle.$$
Böylece $g(x)$ ile $x$'in koordinatları aynıdır ve $g(x) = x$ olur. Yani her $x$ için $f(x) = A x$ olur. Matrisin sütunları $f(e_1)$, $f(e_2)$, $f(e_3)$ olduğundan matris tektir.
:::

İspat daha fazlasını gösterir: aynı büyük çemberin üzerinde olmayan üç noktayı sabit tutan bir izometri birim dönüşümdür (@exr:sph-fix-three). Determinantı $1$ olan izometriler dönmelerin $\mathrm{SO}(3)$ alt grubunu oluşturur. Bölüm 3 bu grubu ayrıntılı olarak inceler. Antipodal dönüşüm, determinantı $-1$ olan $-I$ matrisidir.

## Üç yansıma

Bölüm 2, düzlemin her izometrisinin doğrulara göre en çok üç yansımanın çarpımı olduğunu ispatlar. Aynısı kürede de geçerlidir, yalnızca doğruların yerine büyük çemberler gelir. @fig:sph-reflections içindeki resim ispatı adım adım izler.

::: theorem thm:sph-three-reflections (Üç yansıma) {lean="none: the proof needs the isometries of the sphere as orthogonal matrices, which this library has not stated yet"}
$S^2$'nin her izometrisi, büyük çemberlere göre en çok üç yansımanın çarpımıdır.
:::

::: proof
$f$ bir izometri olsun. $f(e_1) \ne e_1$ ise $\sigma_1$, @lem:sph-swap lemmasındaki, $f(e_1)$ ile $e_1$'in yerini değiştiren yansıma olsun ve $f_1 = \sigma_1 \circ f$ alalım. Aksi hâlde $f_1 = f$ olsun. Her iki durumda da $f_1$, $e_1$'i sabit tutar.

Aynı biçimde $\sigma_2$, $f_1(e_2)$ ile $e_2$'nin yerini değiştirsin ve $f_2 = \sigma_2 \circ f_1$ olsun. $\sigma_2$'nin kutbu $f_1(e_2) - e_2$ vektörünün bir katıdır ve bu vektör $e_1$'e ortogonaldir. Bu yüzden $f_2$, $e_1$ ve $e_2$'yi sabit tutar.

$f_2(e_3)$ noktası $e_1$ ve $e_2$'ye ortogonal bir birim vektördür, yani $e_3$ ya da $-e_3$'tür. @thm:sph-isometries teoremindeki teklik gereğince $f_2$ ya birim dönüşümdür ya da ekvatora göre $\sigma_3$ yansımasıdır. Her yansıma kendisinin tersi olduğundan $f = \sigma_1 \circ \sigma_2 \circ f_2$ olur ve bu, en çok üç yansımanın çarpımıdır.
:::

::: figure fig:sph-reflections {fig=g2-sph-reflections width=1}
Bir $XYZ$ üçgeni ve determinantı $-1$ olan bir $f$ izometrisi altındaki görüntüsü için @thm:sph-three-reflections teoreminin ispatı. (a) $\sigma_1$ yansıması $f(X)$ ile $X$'in yerini değiştirir. (b) $\sigma_2$ yansıması $X$'i sabit tutar ve ikinci köşeyi $Y$'ye taşır. (c) Görüntü artık $XY$ kenarını $XYZ$ ile paylaşır ve $XY$ büyük çemberine göre $\sigma_3$ yansıması onu $XYZ$ üzerine taşır.
:::

Bir yansımanın determinantı $-1$'dir, bu yüzden $k$ yansımanın çarpımının determinantı $(-1)^k$ olur. Bu nedenle bir dönme sıfır ya da iki yansımanın çarpımıdır ve determinantı $-1$ olan bir izometri bir ya da üç yansımanın çarpımıdır. $\pm u$ noktalarında $\theta$ açısıyla kesişen büyük çemberlere göre iki yansıma, $u$ etrafında $2\theta$ kadar dönmeyi verir (@exr:sph-two-reflections).

::: check chk:sph-isometries
1. $(1, 0, 0)$ ile $(0, 1, 0)$'ın yerini değiştiren yansımayı yazın. Aynası hangi büyük çemberdir?
2. Antipodal dönüşüm büyük çembere göre bir yansıma mıdır? Kaç yansıma gerektirir?
3. Bir izometri $e_1$ ve $e_2$'yi sabit tutuyor ve birim dönüşüm değil. Bu izometri nedir?
:::
