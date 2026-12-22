---
title: O(3) ve Lorentz grubu
source: content/G4-manifolds/12-lie-groups/08-lgp-link-g2.md
source_hash: "cfd5d129"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G2, üç düzlemi izometri gruplarıyla inceledi. Bu, bir Klein geometrisinin (@def:erl-klein-geometry) programıdır. Bu grupların ikisi bu bölümün matris gruplarıdır. Bu kısımda onları Lie grupları olarak okuyacak ve Lie cebirlerini karşılaştıracağız.

## Küre ve hiperbolik düzlem {#sec:lgp-link-g2-groups link=G2}

@thm:sph-isometries gereğince $S^2$ küresinin izometrileri, $A \in O(3)$ olmak üzere $x \mapsto Ax$ dönüşümleridir. @thm:hyb-isometries gereğince hiperbolik düzlem $\mathbf{H}^2$'nin izometrileri, $A \in O^+(2, 1)$ olmak üzere $x \mapsto Ax$ dönüşümleridir. Burada $O^+(2, 1)$, üst yaprağı koruyan Lorentz matrisleridir. İki grup da $\mathrm{GL}_3(\mathbb{R})$'nin kapalı alt gruplarıdır ve @prop:lgp-dimensions gereğince ikisinin de boyutu $3$'tür. Her biri geçişli etki eder ve @thm:lgp-homogeneous ile @sec:lgp-actions gereğince şu eşitlikler geçerlidir:
$$ S^2 = O(3)/O(2) , \qquad \mathbf{H}^2 = O^+(2, 1)/O(2) , $$
burada ikisinde de $e_3$ noktasının sabitleyeni aynı $O(2)$ grubudur. İki düzlem sabitleyenlerde değil, gruplarda birbirinden ayrılır.

Öklid geometrisi de aynı örüntüye uyar. $\mathbb{R}^2$'nin izometrileri, $x \mapsto Qx + b$ dönüşümlerinden oluşan $\mathrm{E}(2)$ grubunu oluşturur. Bu, boyutu $3$ olan bir Lie grubudur ve $\mathbb{R}^2 = \mathrm{E}(2)/O(2)$ olur. G2 bunlara sabit eğrilikli üç düzlem dedi. Her biri, sabitleyeni $O(2)$ olan $3$ boyutlu bir Lie grubunun homojen uzayıdır.

## İki Lie cebiri {#sec:lgp-link-g2-algebras link=G2}

$O(3)$'ün Lie cebiri $\mathfrak{so}(3)$'tür. Tabanı $A_1, A_2, A_3$ ve parantezleri @eq:lgp-so3-brackets ile verilir. $O^+(2, 1)$ grubu, $J = \operatorname{diag}(1, 1, -1)$ olmak üzere $A^{\mathsf{T}} J A = J$ koşuluyla tanımlanır. $A(0) = I$ olan bir $A(t)$ eğrisi boyunca türev almak, onun Lie cebirini verir:
$$ \mathfrak{so}(2, 1) = \{ X : X^{\mathsf{T}} J + J X = 0 \} . $$
Bir taban, $xy$ düzlemindeki $R$ dönmesi ile $K_1$ ve $K_2$ boost üreteçlerinden oluşur. Bunlar, $xz$ düzlemindeki ve $yz$ düzlemindeki boost dönüşümlerinin $0$'daki türevleridir:
$$ R = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix} , \quad K_1 = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{pmatrix} , \quad K_2 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
Komütatörler şunlardır:
$$ [R, K_1] = K_2 , \qquad [R, K_2] = -K_1 , \qquad [K_1, K_2] = -R . $$ {#eq:lgp-so21-brackets}
$\mathfrak{so}(3)$ ile karşılaştırın: $R$'nin rolünü $A_3$ üstlenirse $[A_3, A_1] = A_2$ ve $[A_3, A_2] = -A_1$ ilk iki parantezle uyuşur. $[A_1, A_2] = +A_3$ ise üçüncü parantezin tersi işaretlidir. Bu işaret, eğriliğin işaretidir. $e_3$'ü dik yönlerde hareket ettiren iki hareketin parantezi, $e_3$ etrafında bir dönmedir. Bu dönme kürede bir yönde, $\mathbf{H}^2$'de öbür yönde döner.

İki cebir izomorf değildir. $\mathfrak{so}(3)$'te $X \ne 0$ olan her $\operatorname{ad} X = [X, \cdot]$'in özdeğerleri, vektörel çarpım gereğince $0$ ve $\pm i\lVert \mathbf{x} \rVert$'dir. $\mathfrak{so}(2, 1)$'de ise $\operatorname{ad} K_1$, $R \mapsto -K_2$, $K_2 \mapsto -R$ ve $K_1 \mapsto 0$ dönüşümünü yapar. Bu yüzden $R - K_2$ üzerinde $1$ özdeğerine, $R + K_2$ üzerinde $-1$ özdeğerine sahiptir. Bir izomorfizma, $K_1$'i gerçek ve sıfırdan farklı özdeğerleri olan bir elemana taşırdı. Demek ki Lie cebiri küreyi hiperbolik düzlemden zaten ayırır. $\mathfrak{so}(2, 1)$ cebiri, @eq:lgp-sl2-brackets içindeki $\mathfrak{sl}(2, \mathbb{R})$ ile izomorftur: $H \mapsto 2K_1$, $E \mapsto K_2 - R$, $F \mapsto K_2 + R$ dönüşümü parantezleri korur (@chk:lgp-link-g2).

## Möbius grubu {#sec:lgp-link-g2-mobius link=G2}

@thm:pdh-half-plane-isometries gereğince üst yarı düzlemin yön koruyan izometrileri, gerçek katsayılı ve $ad - bc = 1$ olan $z \mapsto \frac{az + b}{cz + d}$ Möbius dönüşümleridir. $g$ ve $-g$ matrisleri aynı dönüşümü verir. Bu yüzden bu grup $PSL(2, \mathbb{R}) = SL(2, \mathbb{R})/\{\pm I\}$'dir. Bu, Lie cebiri $\mathfrak{sl}(2, \mathbb{R})$ olan, boyutu $3$ olan bir Lie grubudur. Bu grup, $O^+(2, 1)$'in birim bileşeniyle izomorftur. Bu, @thm:lgp-su2-so3 teoreminin hiperbolik bir sürümüdür ve çekirdek yine $\{\pm I\}$'dir. @sec:lgp-lie-groups içindeki afin grup, $c = 0$ ve $a > 0$ olan matrislerin alt grubudur. Bu matrisler $z \mapsto a^2 z + ab$ ile etki eder ve @sec:lgp-actions gereğince $\mathbf{H}^2$ üzerinde aşikâr sabitleyenlerle geçişli etki eder.

G12, Lie gruplarının yapısıyla devam eder: kompakt olanların Lie cebirlerine göre sınıflandırılması, temsilleri ve onları Riemann manifoldu yapan değişmez metrikler. G2'nin üç model düzlemi orada en basit simetrik uzaylar olarak yeniden karşımıza çıkar.

::: check chk:lgp-link-g2
1. @eq:lgp-so21-brackets içinde $[R, K_1] = K_2$ ve $[K_1, K_2] = -R$ eşitliklerini doğrulayın.
2. $H \mapsto 2K_1$, $E \mapsto K_2 - R$, $F \mapsto K_2 + R$ dönüşümünün $[E, F] = H$ eşitliğini $\mathfrak{so}(2, 1)$ içinde doğru bir parantez eşitliğine taşıdığını kontrol edin.
3. $O(3)$'ün hangi matrisleri, $S^2$'nin $e_3$'ü sabit bırakan izometrilerini verir? Bunlardan hangileri $S^2$'nin yönlendirmesini tersine çevirir?
:::
