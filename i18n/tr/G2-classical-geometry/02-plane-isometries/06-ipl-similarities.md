---
title: Benzerlik dönüşümleri
source: content/G2-classical-geometry/02-plane-isometries/06-ipl-similarities.md
source_hash: "d9c0eee6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fotoğrafın ve büyütülmüş hâlinin şekli aynı, boyutu farklıdır. Aralarındaki dönüşümler bütün uzaklıkları aynı bir sayıyla çarpar.

::: definition def:ipl-similarity (Benzerlik dönüşümü)
$k > 0$ olsun. Oranı $k$ olan bir **benzerlik dönüşümü** (similarity transformation), her $P$ ve $Q$ noktası için $|f(P) f(Q)| = k |PQ|$ koşulunu sağlayan bir $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ dönüşümüdür.
:::

::: lean def:ipl-similarity
:::

İzometriler, oranı $1$ olan benzerlik dönüşümleridir. İzometri olmayan en basit benzerlik dönüşümleri, düzlemi bir noktadan ölçekler.

::: definition def:ipl-dilation (Homoteti)
$C$ bir nokta ve $k \ne 0$ bir sayı olsun. Merkezi $C$ ve çarpanı $k$ olan **homoteti** (dilation), $\delta_{C, k}(x) = C + k(x - C)$ dönüşümüdür.
:::

::: lean def:ipl-dilation
:::

$\delta_{C, k}$ homotetisi, oranı $|k|$ olan bir benzerlik dönüşümüdür. $C$'yi sabit bırakır ve her doğruyu kendisine paralel bir doğruya götürür. $k = -1$ çarpanı, $C$ etrafındaki yarım dönüş olan $\rho_{C, \pi}$ dönmesini verir.

::: proposition prop:ipl-similarity-form (Benzerlik dönüşümleri afindir)
Bir $f$ dönüşümü ancak ve ancak bir ortogonal $A$ matrisi ve bir $b$ vektörü için $f(x) = kAx + b$ ise oranı $k$ olan bir benzerlik dönüşümüdür.
:::

::: proof
$f$, oranı $k$ olan bir benzerlik dönüşümüyse $g = \delta_{O, 1/k} f$ bir izometridir, dolayısıyla @thm:ipl-affine gereğince $g(x) = Ax + b'$ olur. O zaman $f = \delta_{O, k} g$ ve $f(x) = kAx + kb'$ bulunur. Karşıtı doğrudan bir hesapla görülür.
:::

::: lean prop:ipl-similarity-form
:::

Demek ki bir benzerlik dönüşümü, $\det A$'nın işaretine göre yön koruyan ya da yön değiştiren bir dönüşümdür ve açıları korur. Oranı $k \ne 1$ olan bir benzerlik dönüşümünün bir merkezi vardır.

::: theorem thm:ipl-similarity-fixed-point (Bir benzerlik dönüşümünün merkezi)
Oranı $k \ne 1$ olan bir $f$ benzerlik dönüşümünün tek bir sabit noktası vardır.
:::

::: proof
$f(x) = kAx + b$ yazın. Sabit nokta, $(I - kA)x = b$ denkleminin çözümüdür. $(I - kA)x = 0$ ise $\lVert x \rVert = k \lVert Ax \rVert = k \lVert x \rVert$ olur, dolayısıyla $x = 0$ bulunur. Yani $I - kA$ tersinirdir ve çözüm vardır ve tektir.
:::

::: lean thm:ipl-similarity-fixed-point
:::

$f$, oranı $k \ne 1$ ve sabit noktası $c$ olan, yön koruyan bir benzerlik dönüşümü olsun. O zaman $A = R_\theta$ ve $f(x) = c + kR_\theta(x - c)$ olur. Yani $f = \delta_{c, k} \rho_{c, \theta}$ yazılır: aynı merkezli bir dönme ile bir homoteti, ve bunlar değişmelidir. Böyle bir dönüşüme, merkezi $c$, açısı $\theta$ ve oranı $k$ olan **sarmal benzerlik** (spiral similarity) denir. @fig:ipl-spiral içindeki resim, onun bir üçgeni ve bir nokta dizisini nasıl hareket ettirdiğini gösterir.

::: figure fig:ipl-spiral {fig=g2-ipl-spiral width=0.6}
Merkezi $c$, açısı $30^\circ$ ve oranı $0.8$ olan bir $f$ sarmal benzerliği. $T$, $f(T)$, $f^2(T)$ ve devamındaki üçgenler $c$ etrafında döner ve ona doğru küçülür. $x$, $f(x)$, $f^2(x)$ noktaları $c$'den geçen bir sarmal üzerinde yer alır.
:::

Benzerlik dönüşümlerinin karmaşık sayılarla kısa bir yazımı vardır. $(x, y)$ noktasını $z = x + iy$ ile özdeşleştirin. $R_\theta$ dönmesi, $e^{i\theta}$ ile çarpmadır ve $x$ eksenine göre yansıma, $z \mapsto \overline{z}$ eşlenik alma dönüşümüdür.

::: proposition prop:ipl-complex-form (Karmaşık yazımda benzerlik dönüşümleri) {lean="none: this library has not stated it yet"}
Yön koruyan benzerlik dönüşümleri, $a \ne 0$ olmak üzere $z \mapsto az + b$ dönüşümleridir. Yön değiştiren benzerlik dönüşümleri ise $a \ne 0$ olmak üzere $z \mapsto a\overline{z} + b$ dönüşümleridir. Oran $|a|$'dır, dolayısıyla izometriler $|a| = 1$ olan dönüşümlerdir. $a \ne 1$ ise $z \mapsto az + b$ dönüşümünün sabit noktası $b/(1 - a)$'dır.
:::

::: proof
$k = |a|$ olmak üzere $a = ke^{i\theta}$ yazın. @prop:ipl-similarity-form gereğince yön koruyan bir benzerlik dönüşümü $x \mapsto kR_\theta x + b$ biçimindedir ve bu, $z \mapsto ke^{i\theta}z + b$ dönüşümüdür. Yön değiştiren birinde $A = S_\varphi = R_{2\varphi} S_0$ olur; burada $S_0$, $x$ eksenine göre yansımadır. Dolayısıyla bu dönüşüm $z \mapsto ke^{2i\varphi}\overline{z} + b$ biçimindedir. Sabit nokta, $z = az + b$ denkleminin çözümüdür.
:::

::: example ex:ipl-segment-similarity (İki noktadan bir benzerlik dönüşümü)
$A \ne B$ ve $A' \ne B'$ olan iki $AB$ ve $A'B'$ doğru parçası için, $A \mapsto A'$ ve $B \mapsto B'$ koşullarını sağlayan, yön koruyan tek bir benzerlik dönüşümü vardır. Karmaşık sayılarda $aA + b = A'$ ve $aB + b = B'$ denklemlerini çözün: $a = (B' - A')/(B - A)$ ve $b = A' - aA$. $A = 0$, $B = 1$, $A' = 1$, $B' = 1 + i$ için $a = i$ ve $b = 1$ bulunur. $z \mapsto iz + 1$ dönüşümü, $1/(1 - i) = (1 + i)/2$ noktası etrafında $\pi/2$ kadar dönmedir.
:::

::: check chk:ipl-similarities
1. $z \mapsto 2z + 3$ dönüşümünün oranını ve sabit noktasını bulun.
2. $C = 1 + i$ için $\delta_{C, 3}$ homotetisini karmaşık yazımla yazın.
3. $z \mapsto 2\overline{z}$ bir sarmal benzerlik midir?
:::
