---
title: "Birleşmeli olmayan çarpımlar"
source: content/A9-lie-algebras/01-lie-algebras/01-lalg-opening.md
source_hash: "ad8e2e74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Vektörel çarpım

@def:cross-product tanımındaki vektörel çarpım, $\mathbb{R}^3$'ün iki vektörüne üçüncü bir vektör karşılık getirir. @prop:cross-rules gereğince çift doğrusal ve ters değişmelidir: $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$'dir ve özellikle $\mathbf{u} \times \mathbf{u} = \mathbf{0}$'dır. Standart taban üzerinde şunu verir:
$$ \mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3, \qquad \mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1, \qquad \mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2 . $$ {#eq:lalg-cross-basis}

Ama $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = -\mathbf{e}_2$'dir, buna karşılık $(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0}$'dır. Demek ki çarpım birleşmeli değildir.

Daha zayıf bir kural geçerlidir. A1, @exr:double-cross alıştırmasında $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$ eşitliğini ispatlar. Bunu, harfleri devirli olarak kaydırarak üç kez yazın ve toplayın. Standart iç çarpım simetrik olduğundan sağdaki altı terim ikişer ikişer birbirini götürür. Demek ki
$$ \mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0} . $$ {#eq:lalg-cross-jacobi}

Bu, Jacobi özdeşliğidir.

## İki matrisin komütatörü

Bir cisim üzerindeki $n \times n$ matrisler $X$ ve $Y$ için $[X, Y] = XY - YX$ koyun. Bu çarpım çift doğrusaldır; $[X, X] = 0$ ve $[Y, X] = -[X, Y]$'dir. Jacobi özdeşliği de geçerlidir. $[X, [Y, Z]] = XYZ - XZY - YZX + ZYX$ ifadesini ve onun iki devirli kaydırmasını açın: $X$, $Y$, $Z$'den oluşan altı kelimenin her biri her işaretle birer kez geçer, dolayısıyla toplam $0$'dır. Bu çarpım da birleşmeli değildir. Şunları alın:
$$ e = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} . $$ {#eq:lalg-efh}
O zaman $[e, f] = h$ ve $[e, h] = -2e$'dir. Demek ki $[e, [e, f]] = -2e$'dir, buna karşılık $[[e, e], f] = 0$'dır. $e$, $h$, $f$ matrisleri izi $0$ olan matrisleri gerer.

## Küçük dönmeler

Şunlar olsun:
$$ L_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & -1 \\ 0 & 1 & 0 \end{bmatrix}, \qquad L_2 = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ -1 & 0 & 0 \end{bmatrix}, \qquad L_3 = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$ {#eq:lalg-l-matrices}
İkinci ve üçüncü koordinatların düzleminde $L_1$, @ex:dyn-exp-examples örneğindeki $J$ matrisi olarak etki eder ve $\mathbf{e}_1$'i sıfırlar. Demek ki $e^{tL_1}$ matris üsteli (@def:matrix-exponential), $x$ ekseni etrafında $t$ açılı dönmedir. Aynı biçimde $e^{tL_2}$ ve $e^{tL_3}$, $y$ ve $z$ eksenleri etrafında döndürür. Çarpınca $L_1 L_2 = E_{21}$ ve $L_2 L_1 = E_{12}$ bulunur; burada $E_{ij}$, $(i, j)$ yerinde $1$ olan matris birimidir. Demek ki $[L_1, L_2] = E_{21} - E_{12} = L_3$'tür ve aynı biçimde $[L_2, L_3] = L_1$ ve $[L_3, L_1] = L_2$'dir. Bunlar, $\mathbf{e}_i$'nin yerinde $L_i$ olmak üzere, vektörel çarpımın @eq:lalg-cross-basis kurallarıdır.

Şimdi iki küçük dönmenin iki sırasını karşılaştırın. $e^{tX}$ ve $e^{tY}$ serilerini çarpın ve $t^2$'ye kadar olan terimleri tutun:
$$ e^{tX} e^{tY} = I + t(X + Y) + t^2 \left( \tfrac12 X^2 + XY + \tfrac12 Y^2 \right) + t^3 (\dots) . $$
$e^{tY} e^{tX}$ çarpımının terimleri, $XY$'nin yerinde $YX$ olmak üzere aynıdır. Demek ki fark, $t^2 [X, Y]$ artı $t^3$ mertebesinden terimlerdir. $X = L_1$ ve $Y = L_2$ için ilk terim $t^2 L_3$'tür; bu, @fig:lalg-opening ile gösterildiği gibi, $z$ ekseni etrafındaki bir dönmenin ilk adımıdır. Kısım 1.8, $t^3$ mertebesinden terimleri denetim altına alır (@prop:lalg-group-commutator).

## Bu cildin sorusu

Üç çarpım aynı iki kuralı gösterdi. Kısım 1.2 bunları aksiyom olarak alır. Hangi matris uzayları parantez altında kapalıdır? Bunların hangileri daha küçüklerine bölünemez ve ötekiler nasıl parçalanır? Bölüm 9 bunu $\mathbb{C}$ üzerinde yanıtlar. Sonlu boyutlu basit Lie cebirlerini listeler ve klasik cebirler bu listenin dört sonsuz ailesini doldurur.

::: check chk:lalg-opening
1. $\mathbf{e}_2 \times (\mathbf{e}_2 \times \mathbf{e}_3)$ ve $(\mathbf{e}_2 \times \mathbf{e}_2) \times \mathbf{e}_3$ çarpımlarını hesaplayın.
2. @eq:lalg-efh ile verilen matrisler için $[h, f]$'yi hesaplayın.
3. İki kare matrisin $XY + YX$ çarpımı ters değişmeli midir?
:::
