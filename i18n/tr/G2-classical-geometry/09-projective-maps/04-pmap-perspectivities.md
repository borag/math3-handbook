---
title: Perspektiviteler ve projektiviteler
source: content/G2-classical-geometry/09-projective-maps/04-pmap-perspectivities.md
source_hash: "42b48c69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çit direği sırasını çizen ressam, direkleri gözden tuvale izdüşürür. Düzlemde aynı işlem, bir doğrunun noktalarını sabit bir merkez üzerinden başka bir doğruya taşır.

::: definition def:pmap-perspectivity (Perspektivite)
$\ell$ ve $m$, bir projektif düzlemin farklı doğruları olsun; $O$ da ikisinin de üzerinde olmayan bir nokta olsun. $\ell$ doğrusundan $m$ doğrusuna $O$ merkezli **perspektivite** (perspectivity), $\ell$ üzerindeki her $X$ noktasını $OX \cap m$ noktasına götürür.
:::

::: lean def:pmap-perspectivity
:::

Perspektivite birebir örtendir ve tersi, $m$'den $\ell$'ye aynı merkezli perspektivitedir. Perspektivite $\ell \cap m$ noktasını sabit bırakır.

::: proposition prop:pmap-perspectivity-projective (Perspektiviteler projektiftir) {lean="none: the proof is long and is left to a later pass"}
$\mathbf{P}^2(F)$ içinde her perspektivite, doğrular arasında bir projektif dönüşümdür. Dolayısıyla çapraz oranı korur.
:::

::: proof
$\ell = \mathbf{P}(U)$, $m = \mathbf{P}(W)$ ve $O = [o]$ olsun. $O$ iki doğrunun da üzerinde olmadığı için $F^3 = U \oplus Fo = W \oplus Fo$ olur. $\pi \colon F^3 \to W$, $Fo$ boyunca izdüşüm olsun. Bunun $U$'ya kısıtlaması doğrusaldır ve birebirdir, çünkü çekirdeği olan $Fo$, $U$ ile yalnızca $0$'da kesişir. Dolayısıyla bu kısıtlama birebir örten doğrusal bir $T \colon U \to W$ dönüşümüdür. $u \in U$ için $Tu = u - so$ vektörü hem $o$ ile $u$'nun gerdiği alt uzaydadır hem de $W$ içindedir. Yani $X = [u]$ için $[Tu] = OX \cap m$ olur. Çapraz oran @thm:pmap-cross-ratio-invariant gereğince korunur.
:::

Böylece @fig:pmap-cross-ratio içindeki dört noktanın çapraz oranı yalnızca $O$'dan geçen dört doğruya bağlıdır. Bu, dual düzlemin noktaları olarak dört doğrunun çapraz oranıdır.

::: figure fig:pmap-cross-ratio {fig=g2-pmap-cross-ratio width=0.65}
$O$'dan geçen dört doğru, $\ell$ doğrusunu $A$, $B$, $C$, $D$ noktalarında ve $m$ doğrusunu $A'$, $B'$, $C'$, $D'$ noktalarında keser. $O$ merkezli perspektivite bir nokta kümesini ötekine götürür, bu yüzden $(A, B; C, D) = (A', B'; C', D')$ olur.
:::

::: definition def:pmap-projectivity (Projektivite)
Bir $\ell$ doğrusundan bir $m$ doğrusuna **projektivite** (projectivity), sonlu sayıda perspektivitenin çarpımıdır: $\ell = \ell_0 \to \ell_1 \to \dots \to \ell_k = m$.
:::

::: lean def:pmap-projectivity
:::

@prop:pmap-perspectivity-projective gereğince her projektivite, doğrular arasında bir projektif dönüşümdür. Karşıtı bir sonraki teoremden sonra gelir; bu teorem, bir doğru için @thm:pmap-frame teoremidir.

::: theorem thm:pmap-three-points (Üç nokta doğrular arasındaki dönüşümü belirler) {lean="none: the proof needs the theorem that frames fix projective maps, which this library has not stated yet"}
$A$, $B$, $C$, bir $\ell$ doğrusunun farklı noktaları; $A'$, $B'$, $C'$ de bir $m$ doğrusunun farklı noktaları olsun. $\varphi(A) = A'$, $\varphi(B) = B'$ ve $\varphi(C) = C'$ olan tek bir $\varphi \colon \ell \to m$ projektif dönüşümü vardır. $\ell$ üzerindeki her $X$ için $\varphi(X)$, $(A', B'; C', X') = (A, B; C, X)$ olan $X'$ noktasıdır.
:::

::: proof
Bir doğrunun üç farklı noktası, o doğrunun bir projektif çatısını oluşturur. @thm:pmap-frame teoreminin $n = 1$ için ispatı, bu noktaları $A'$, $B'$, $C'$ noktalarına götüren birebir örten doğrusal bir $T$ dönüşümü verir ve $T$'nin bir çarpan farkıyla tek olduğunu gösterir. İkinci ifade @thm:pmap-cross-ratio-invariant teoreminden çıkar, çünkü çapraz oran dördüncü noktayı belirler.
:::

Özel olarak, bir doğruyu kendi üzerine götüren ve üç noktayı sabit bırakan bir projektif dönüşüm birim dönüşümdür.

::: theorem thm:pmap-perspectivity-product (Perspektivitelerin çarpımı olarak projektif dönüşümler) {lean="none: the proof is long and is left to a later pass"}
$F$ cisminin en az dört elemanı olsun. $\mathbf{P}^2(F)$'nin farklı iki doğrusu arasındaki bir $\varphi \colon \ell \to m$ projektif dönüşümü iki perspektivitenin çarpımıdır. Bir doğruyu kendi üzerine götüren bir projektif dönüşüm ise üç perspektivitenin çarpımıdır.
:::

::: proof
$X_0 = \ell \cap m$ olsun. Bir doğrunun en az beş noktası vardır. Bu yüzden $\ell$ üzerinde, $A, B, C \ne X_0$ olan ve görüntüleri $A' = \varphi(A)$, $B'$, $C'$ de $X_0$'dan farklı olan, birbirinden farklı $A$, $B$, $C$ noktalarını seçebiliriz.

@fig:pmap-perspectivity içindeki gibi $P = A'B \cap AB'$ ve $Q = A'C \cap AC'$ olsun ve $n$, $PQ$ doğrusu olsun. $P$ noktası $A$ değildir, çünkü $A'B$ doğrusu $\ell$ doğrusunu yalnızca $B$ noktasında keser. $AP = AB'$ ve $AQ = AC'$ doğruları farklıdır, bu yüzden $A$ noktası $n$ üzerinde değildir. Aynı biçimde $A'$ noktası da $n$ üzerinde değildir. $\pi_1$, $\ell$ doğrusundan $n$ doğrusuna $A'$ merkezli perspektivite, $\pi_2$ de $n$ doğrusundan $m$ doğrusuna $A$ merkezli perspektivite olsun.

O zaman $\pi_1(B) = A'B \cap n = P$ ve $\pi_2(P) = AP \cap m = AB' \cap m = B'$ olur. Aynı biçimde $C$ önce $Q$ noktasına, sonra $C'$ noktasına gider. $A$ noktası önce $A'A \cap n$ noktasına, sonra $m$ doğrusunun $AA'$ doğrusu üzerindeki noktasına, yani $A'$ noktasına gider. Böylece $\pi_2 \circ \pi_1$, $\varphi$ ile $A$, $B$, $C$ noktalarında uyuşur ve @thm:pmap-three-points teoremi $\pi_2 \circ \pi_1 = \varphi$ sonucunu verir.

$\varphi \colon \ell \to \ell$ için, $\ell$ doğrusundan başka bir doğruya bir $\pi \colon \ell \to m$ perspektivitesi alın. O zaman $\varphi \circ \pi^{-1} \colon m \to \ell$ iki perspektivitenin çarpımıdır ve $\varphi = (\varphi \circ \pi^{-1}) \circ \pi$ olur.
:::

::: figure fig:pmap-perspectivity {fig=g2-pmap-perspectivity width=0.8}
@thm:pmap-perspectivity-product teoreminin ispatı. $A'$ merkezli perspektivite, $\ell$ üzerindeki $B$ ve $C$ noktalarını $n$ üzerindeki $P$ ve $Q$ noktalarına götürür. $A$ merkezli perspektivite, $P$ ve $Q$ noktalarını $m$ üzerindeki $B'$ ve $C'$ noktalarına götürür.
:::

Demek ki doğrular arasındaki projektivitelerle doğruların projektif dönüşümleri tam olarak aynı dönüşümlerdir. Von Staudt bunları üçüncü bir biçimde, doğruların harmonik dörtlüleri koruyan birebir örten dönüşümleri olarak tanımladı ve gerçek doğrular için üç tanımın da uyuştuğunu gösterdi [@staudt1847].

::: check chk:pmap-perspectivities
1. $\ell$'den $m$'ye bir perspektivite $\ell \cap m$ noktasını sabit bırakır. $\ell$'den $m$'ye giden ve $\ell \cap m$ noktasını sabit bırakan her projektif dönüşüm bir perspektivite midir? @exr:pmap-perspectivity-fixed alıştırmasında deneyin.
2. Gerçek doğru üzerinde $0, 1, \infty$ noktalarını $1, \infty, 0$ noktalarına götüren projektif dönüşümü bulun.
3. $(A, B; C, D) = -1$ olsun. Doğrunun, $A$ ile $B$'yi sabit bırakan ve $C$ ile $D$'nin yerlerini değiştiren kaç projektif dönüşümü vardır?
:::
