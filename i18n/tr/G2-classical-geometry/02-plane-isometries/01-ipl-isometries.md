---
title: İzometriler
source: content/G2-classical-geometry/02-plane-isometries/01-ipl-isometries.md
source_hash: "9e31fed8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde düzlem $\mathbb{R}^2$'dir. Noktaları $P = (p_1, p_2)$ çiftleridir ve onları vektörler gibi toplar, sayılarla çarparız. İki noktanın uzaklığı $|PQ| = \lVert Q - P \rVert$'dir. Burada $\lVert x \rVert = \sqrt{x \cdot x}$, [[dot-product|iç çarpımdan]] gelen uzunluktur. Orijini, yani $(0, 0)$ noktasını, $O$ ile gösteririz.

::: definition def:ipl-isometry (İzometri)
Bütün $P$ ve $Q$ noktaları için $|f(P) f(Q)| = |PQ|$ olacak biçimdeki bir $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ dönüşümüne **düzlemin izometrisi** (isometry of the plane) denir.
:::

::: lean def:ipl-isometry
:::

$\mathbf{v}$ vektörü kadar [öteleme]{.idx}, $\tau_{\mathbf{v}}(x) = x + \mathbf{v}$ dönüşümüdür. Bu bir izometridir, çünkü $\tau_{\mathbf{v}}(Q) - \tau_{\mathbf{v}}(P) = Q - P$. Orijin etrafında $\theta$ açısıyla [dönme]{.idx}, şu matrisle $x \mapsto R_\theta x$ dönüşümüdür:
$$R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.$$
$P$ noktası etrafında $\theta$ ile dönme $\rho_{P, \theta}(x) = P + R_\theta (x - P)$ dönüşümüdür. Bu bir izometridir, çünkü $R_\theta$ bir ortogonal matristir ve bu yüzden uzunlukları korur. Doğrulara göre yansımalar @sec:ipl-reflections kısmında gelir. İki izometrinin bileşkesi $g f$, yani $x \mapsto g(f(x))$ dönüşümü, bir izometridir. Tanım birebir örtenlik istemez. Her izometrinin birebir örten olduğunu @thm:ipl-three-reflections teoreminde ispatlarız.

İlk araç, üçgen eşitsizliğinin eşitlik hâlidir. $A$, $B$, $C$ üç noktası için $|AC| \le |AB| + |BC|$ olur. Eşitlik ancak ve ancak $B$ noktası $AC$ doğru parçası üzerindeyse, yani $0 \le t \le 1$ olmak üzere $B = A + t(C - A)$ ise geçerlidir. Bu, $B - A$ ve $C - B$ vektörlerine uygulanan Cauchy-Schwarz eşitsizliğinin eşitlik hâlinden çıkar.

::: lemma lem:ipl-lines-to-lines (İzometriler doğruları korur)
$f$ düzlemin bir izometrisi olsun.

1. $B$ noktası $AC$ doğru parçası üzerindeyse $f(B)$ noktası $f(A) f(C)$ doğru parçası üzerindedir ve $f$, $AC$'nin orta noktasını $f(A) f(C)$'nin orta noktasına götürür.
2. Üç nokta ancak ve ancak görüntüleri aynı doğru üzerindeyse aynı doğru üzerindedir.
3. $f$ her doğruyu bir doğrunun içine götürür.
:::

::: proof
(1) $|AB| + |BC| = |AC|$ eşitliği $B$'nin $AC$ doğru parçası üzerinde olduğunu söyler ve $f$ üç uzaklığı da korur. Orta nokta $M$, doğru parçasının $|AM| = |MC|$ olan noktasıdır ve $f$ bunu da korur.

(2) Üç nokta ancak ve ancak biri öbür ikisinin belirttiği doğru parçası üzerindeyse aynı doğru üzerindedir. (1) gereğince ve karşıtı için aynı gerekçeyle, bu durum $A$, $B$, $C$ için ancak ve ancak görüntüleri için geçerliyse geçerlidir.

(3) $\ell$, $A \ne B$ olmak üzere $A$ ve $B$'den geçen doğru olsun. O zaman $|f(A) f(B)| = |AB| > 0$ olduğundan $f(A) \ne f(B)$'dir. (2) gereğince $\ell$'nin her noktası $f(A)$ ve $f(B)$'den geçen doğruya gider.
:::

::: lean lem:ipl-lines-to-lines
:::

İkinci araç orta dikmedir.

::: lemma lem:ipl-bisector (Orta dikme)
$P \ne Q$ olsun. $|XP| = |XQ|$ olan $X$ noktaları bir doğru oluşturur: $PQ$'nin orta noktasından geçen ve $PQ$'ye dik olan doğru.
:::

::: proof
$\lVert X - P \rVert^2 = \lVert X - Q \rVert^2$ denklemi açılınca $2 X \cdot (Q - P) = \lVert Q \rVert^2 - \lVert P \rVert^2$ olur. $Q - P \ne 0$ olduğundan bu, normal vektörü $Q - P$ olan bir doğrunun denklemidir. Orta nokta $(P + Q)/2$ bu denklemi sağlar.
:::

::: lean lem:ipl-bisector
:::

Bu doğru, $PQ$'nin [orta dikmesi]{.idx}dir. Şimdi üç noktanın görüntülerinin bir izometriyi belirlediğini gösterelim.

::: theorem thm:ipl-three-point (Üç nokta bir izometriyi belirler)
$A$, $B$, $C$ aynı doğru üzerinde olmayan üç nokta olsun.

1. $A$, $B$ ve $C$'yi sabit bırakan bir izometri birim dönüşümdür.
2. $f(A) = g(A)$, $f(B) = g(B)$ ve $f(C) = g(C)$ olan iki izometri $f$ ve $g$ eşittir.
:::

::: proof
2\. maddeyi ispatlarız; 1. madde $g = \mathrm{id}$ hâlidir. $X$ bir nokta olsun ve $f(X) \ne g(X)$ olduğunu varsayalım. $f(X)$'in $f(A)$, $f(B)$, $f(C)$'ye uzaklıkları $|XA|$, $|XB|$, $|XC|$'dir. $g(X)$'in $g(A) = f(A)$, $g(B) = f(B)$, $g(C) = f(C)$'ye uzaklıkları da aynıdır. Yani $f(A)$, $f(B)$, $f(C)$ noktalarının her biri $f(X)$'e ve $g(X)$'e aynı uzaklıktadır. @lem:ipl-bisector gereğince hepsi $f(X)$ ve $g(X)$ noktalarının orta dikmesi üzerindedir. $A$, $B$, $C$ aynı doğru üzerinde olmadığından bu, @lem:ipl-lines-to-lines lemmasının 2. maddesiyle çelişir.
:::

::: lean thm:ipl-three-point
:::

@fig:ipl-three-point içindeki resim bu gerekçeyi gösterir. Dördüncü bir $X$ noktasının görüntüsü, merkezleri $f(A)$, $f(B)$, $f(C)$ olan üç çember üzerindedir. İki çember en çok iki noktada kesişir. Bu noktalar, merkezlerin doğrusuna göre birbirinin ayna görüntüsüdür ve üçüncü çember bunlardan birini seçer.

::: figure fig:ipl-three-point {fig=g2-ipl-three-point width=0.55}
Üç noktanın görüntüleri $A'$, $B'$, $C'$, dördüncü bir $X$ noktasının $X'$ görüntüsünü belirler. Merkezleri $A'$ ve $B'$, yarıçapları $|AX|$ ve $|BX|$ olan çemberler $X'$ noktasında ve onun $A'B'$ doğrusuna göre ayna görüntüsü olan $X''$ noktasında kesişir. Merkezi $C'$, yarıçapı $|CX|$ olan çember bunlardan yalnızca $X'$ noktasından geçer.
:::

Demek ki bir izometri, aynı doğru üzerinde olmayan üç noktanın görüntüleri bilindiğinde bilinir. İki nokta yetmez. Birim dönüşüm ve $x$ eksenine göre yansıma $(0, 0)$ ve $(1, 0)$ noktalarını sabit bırakır ama birbirinden farklıdır.

::: check chk:ipl-isometries
1. $(x, y) \mapsto (x, 2y)$ dönüşümü bir izometri midir? @lem:ipl-lines-to-lines lemmasının hangi maddesini sağlar?
2. Bir $f$ izometrisi $(0, 0)$, $(1, 0)$ ve $(0, 1)$ noktalarını sabit bırakıyor. $f(3, 5)$ nedir?
3. $P = (1, 1)$ ve $Q = (3, 5)$ noktalarının orta dikmesini $ax + by = c$ denklemi olarak bulun.
:::
