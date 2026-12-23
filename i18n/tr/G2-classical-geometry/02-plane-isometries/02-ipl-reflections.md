---
title: Yansımalar üretir
source: content/G2-classical-geometry/02-plane-isometries/02-ipl-reflections.md
source_hash: "db8cff9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\ell$ bir doğru, $P$ bu doğrunun bir noktası ve $\mathbf{n}$ da $\ell$'ye dik bir birim vektör olsun. $(x - P) \cdot \mathbf{n}$ sayısı, $x$ noktasının $\ell$'ye işaretli uzaklığıdır. Bu sayı, $P$'nin $\ell$ üzerinde nasıl seçildiğine bağlı değildir.

::: definition def:ipl-reflection (Yansıma)
$\ell$ doğrusuna göre **düzlemin yansıması** (reflection of the plane) şu dönüşümdür:
$$\sigma_\ell(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
$\ell$ doğrusuna bu yansımanın [aynası]{.idx} denir.
:::

::: lean def:ipl-reflection
:::

$\sigma_\ell(x)$ noktası, $x$'ten $\ell$'ye inen dikmenin üzerinde, $\ell$'nin öbür tarafında ve aynı uzaklıktadır. $x$ ekseni için, $P = O$ ve $\mathbf{n} = (0, 1)$ alınırsa yansıma $(x, y) \mapsto (x, -y)$ olur.

::: proposition prop:ipl-reflection-facts (Yansımalar hakkında bilgiler)
$\ell$ bir doğru olsun.

1. $\sigma_\ell$ bir izometridir ve sabit noktaları $\ell$ doğrusunun noktalarıdır.
2. $\sigma_\ell \sigma_\ell$ birim dönüşümdür, yani $\sigma_\ell$ birebir örtendir ve kendisinin tersidir.
3. $P \ne Q$ ve $m$, $PQ$ doğru parçasının orta dikmesi ise $\sigma_m$, $P$ ile $Q$'nun yerini değiştirir.
:::

::: proof
(1) İki nokta $x$ ve $y$ için $u = x - y$ alınırsa $\sigma_\ell(x) - \sigma_\ell(y) = u - 2 (u \cdot \mathbf{n}) \mathbf{n}$ olur. Bu, A1'deki Householder yansımasının $u$'ya uygulanmasıdır ve
$$\lVert u - 2 (u \cdot \mathbf{n}) \mathbf{n} \rVert^2 = \lVert u \rVert^2 - 4 (u \cdot \mathbf{n})^2 + 4 (u \cdot \mathbf{n})^2 = \lVert u \rVert^2.$$
$x$ noktası ancak ve ancak $(x - P) \cdot \mathbf{n} = 0$ ise, yani $x$, $\ell$ üzerindeyse sabittir.

(2) $y = \sigma_\ell(x)$ noktası için $(y - P) \cdot \mathbf{n} = -(x - P) \cdot \mathbf{n}$ olur, dolayısıyla $\sigma_\ell(y) = y + 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n} = x$.

(3) $m$ üzerindeki nokta olarak $PQ$'nun orta noktası $M$'yi, $\mathbf{n} = (Q - P) / \lVert Q - P \rVert$ olarak da alın. O zaman $(P - M) \cdot \mathbf{n} = -\lVert Q - P \rVert / 2$ olur, dolayısıyla $\sigma_m(P) = P + (Q - P) = Q$. (2) gereğince $\sigma_m(Q) = P$.
:::

::: lean prop:ipl-reflection-facts
:::

Yansımalar, bütün izometrilerin yapı taşlarıdır. Dönüşümlerin çarpımını sağdan sola yazarız: $\sigma_m \sigma_\ell$ önce $\sigma_\ell$'yi uygular.

::: theorem thm:ipl-three-reflections (Üç yansıma teoremi) {lean="none: the proof is long and is left to a later pass"}
Düzlemin her izometrisi en çok üç yansımanın çarpımıdır. Özellikle her izometri birebir örtendir ve tersi de bir izometridir.
:::

::: proof
$f$ bir izometri olsun ve aynı doğru üzerinde olmayan üç nokta $A$, $B$, $C$ sabitleyelim. Her biri birim dönüşüm de olabilecek $r_1$, $r_2$, $r_3$ yansımalarını, $g = r_3 r_2 r_1 f$ dönüşümü $A$, $B$ ve $C$'yi sabit bırakacak biçimde kuralım.

Adım 1. $f(A) = A$ ise $r_1 = \mathrm{id}$ olsun. Değilse $r_1$, $f(A)$ ile $A$'nın orta dikmesine göre yansıma olsun. İki durumda da @prop:ipl-reflection-facts önermesinin 3. maddesi gereğince $g_1 = r_1 f$, $A$'yı sabit bırakır.

Adım 2. $g_1(B) = B$ ise $r_2 = \mathrm{id}$ olsun. Değilse $r_2$, $g_1(B)$ ile $B$'nin orta dikmesi $m$'ye göre yansıma olsun. $g_1$, $A$'yı sabit bıraktığı için $|A g_1(B)| = |AB|$ olur, dolayısıyla @lem:ipl-bisector gereğince $A$, $m$ üzerindedir. O zaman $g_2 = r_2 g_1$, $A$ ve $B$'yi sabit bırakır.

Adım 3. $g_2(C) = C$ ise $r_3 = \mathrm{id}$ olsun. Değilse $r_3$, $g_2(C)$ ile $C$'nin orta dikmesi $n$'ye göre yansıma olsun. $g_2$, $A$ ve $B$'yi sabit bıraktığı için ikisi de $n$ üzerindedir, dolayısıyla $r_3$ onları sabit bırakır. O zaman $g = r_3 g_2$, $A$, $B$ ve $C$'yi sabit bırakır.

@thm:ipl-three-point gereğince $g$ birim dönüşümdür. $r_3 r_2 r_1 f = \mathrm{id}$ eşitliğini soldan önce $r_3$ ile, sonra $r_2$ ile, sonra $r_1$ ile çarpın ve $r_i r_i = \mathrm{id}$ eşitliğini kullanın. Bu, $f = r_1 r_2 r_3$ verir. Birebir örten dönüşümlerin çarpımı birebir örtendir ve $f^{-1} = r_3 r_2 r_1$ bir izometridir.
:::

@fig:ipl-three-reflections içindeki resim, ispatı bir $ABC$ üçgeni ve ters yönlü eş bir $A'B'C'$ üçgeni için izler. Aynı üç adım $ABC$'den $A'B'C'$'ye doğru uygulandığında, $A \mapsto A'$, $B \mapsto B'$ ve $C \mapsto C'$ olan bir izometri bulunur.

::: figure fig:ipl-three-reflections {fig=g2-ipl-three-reflections width=1}
Üç yansıma, $ABC$ üçgenini eş $A'B'C'$ üçgenine taşır. Birinci ayna $m_1$, $AA'$'nın orta dikmesidir. İkinci ayna $m_2$, $A'$'dan geçer ve $B$'nin görüntüsünü $B'$'ye taşır. Üçüncü ayna $m_3$, $A'B'$ doğrusudur ve $C$'nin görüntüsünü $C'$'ye taşır.
:::

::: corollary cor:ipl-triangles (Eş üçgenler) {lean="none: the proof needs the three reflections theorem, which this library has not stated yet"}
$ABC$ ve $A'B'C'$ üçgenleri için $|AB| = |A'B'|$, $|BC| = |B'C'|$ ve $|CA| = |C'A'|$ olsun. O zaman $f(A) = A'$, $f(B) = B'$ ve $f(C) = C'$ olan tek bir $f$ izometrisi vardır.
:::

::: proof
@thm:ipl-three-reflections ispatının adımlarını, $f(A)$, $f(B)$, $f(C)$ yerine $A'$, $B'$, $C'$ alarak uygulayın. Adım 2 için $|A'B'| = |AB|$ gerekir. Adım 3 için de $C$ ile taşınan $C'$ noktasının $A$'ya ve $B$'ye uzaklıklarının aynı olması gerekir. Veriler ikisini de sağlar. Yansımaların çarpımı $A'$, $B'$, $C'$'yi $A$, $B$, $C$'ye götürür ve tersi $f$'dir. @thm:ipl-three-point gereğince bu izometri tektir.
:::

Böylece okul geometrisindeki ve Bölüm 1'deki KKK eşlik kuralının ikinci bir anlamı vardır. Kenarları eşit olan iki üçgen, birini ötekine taşıyan bir izometri bulunduğu anlamında eştir.

::: check chk:ipl-reflections
1. $y = 1$ doğrusuna göre yansımayı $(x, y) \mapsto (\ldots, \ldots)$ biçiminde bir formülle yazın.
2. $(0, 0)$ noktasını $(2, 2)$ noktasına götüren yansımanın aynasını bulun.
3. @thm:ipl-three-reflections ispatında ikinci ayna neden $A$'dan geçer?
:::
