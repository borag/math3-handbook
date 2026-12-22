---
title: R^n'nin dönüşümleri olarak matrisler
source: content/A1-linear-algebra/03-matrices/01-matrices-as-maps.md
source_hash: "5c34f64d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de bir matris, bir sistemin katsayılarını tutuyordu. Burada matrise kendi adını ve kendi yaşamını veriyoruz.

::: definition def:matrix (Matris)
$m$ ve $n$ pozitif tam sayılar olsun. $m \times n$ **matris** (matrix), $m$ satırı ve $n$ sütunu olan, $mn$ gerçek sayıdan oluşan bir tablodur. $A$ matrisinin $i$. satırındaki ve $j$. sütunundaki sayı $a_{ij}$ elemanıdır ve $A = [a_{ij}]$ yazarız. İki matris, boyutları aynı olduğunda ve her yerdeki elemanları aynı olduğunda eşittir. Bütün $m \times n$ matrislerin kümesi $\mathbb{R}^{m \times n}$'dir.
:::

Lean'de $m \times n$ matris, bir satır yerinin ve bir sütun yerinin fonksiyonudur ve Mathlib'in `Matrix` tipiyle yazılır:

::: lean def:matrix
:::

$n \times n$ matris bir [kare matris]{.idx}tir. $m \times n$ matrisin $j$. sütunu $\mathbb{R}^m$ içinde bir $\mathbf{a}_j$ vektörüdür, $i$. satırı ise $n$ sayılık bir listedir. Aynı boyutlu matrisler vektörlerde olduğu gibi eleman eleman toplanır ve bir sayı her elemanı çarpar. Bütün elemanları 0 olan $m \times n$ matris [sıfır matrisi]{.idx} $0$'dır.

## Matris vektörleri hareket ettirir

Bölüm 2'deki [[matrix-vector-product|matris-vektör çarpımı]], ağırlıkları $\mathbf{x}$'in elemanları olan, sütunların bileşimidir:

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n . $$

Yani $m \times n$ matris $A$, $\mathbb{R}^n$ içindeki her $\mathbf{x}$ vektörünü $\mathbb{R}^m$ içindeki bir $A\mathbf{x}$ vektörüne götürür. $\mathbf{x} \mapsto A\mathbf{x}$ dönüşümüne [matrisin dönüşümü]{.idx} deriz ve $A$'nın $\mathbb{R}^n$ üzerinde etki ettiğini söyleriz. $j$. yerinde 1 olan standart birim vektörü, $\mathbf{x} = \mathbf{e}_j$ vektörünü alın. $\mathbf{a}_j$'nin ağırlığı dışında bütün ağırlıklar 0'dır, dolayısıyla

$$ A\mathbf{e}_j = \mathbf{a}_j . $$ {#eq:columns-images}

$A$'nın $j$. sütunu, $A$'nın $\mathbf{e}_j$'yi gönderdiği yerdir. Bu tek olgu sayesinde bir matrisi bir resim gibi okuyabilir, bir resmi de matris olarak yazabilirsiniz. @fig:columns-image bunu $2 \times 2$ bir matris için gösteriyor.

::: figure fig:columns-image {fig=a1-columns-image width=0.95}
$A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin sütunları $\mathbf{e}_1$ ve $\mathbf{e}_2$'nin görüntüleridir. (a) $\mathbf{x} = (1, 2)$ vektörü, kare ızgarada $\mathbf{e}_1 + 2\mathbf{e}_2$'dir. (b) Görüntüsü $A\mathbf{x} = (5, 5)$, sütunların gerdiği ızgarada $\mathbf{a}_1 + 2\mathbf{a}_2$'dir.
:::

::: example ex:columns-image (Bir nokta ve görüntüsü)
$A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ ve $\mathbf{x} = (1, 2)$ olsun. O zaman $\mathbf{x} = 1\mathbf{e}_1 + 2\mathbf{e}_2$ ve
$$ A\mathbf{x} = 1 \begin{bmatrix} 3 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}. $$
$\mathbf{x}$ vektörü, $\mathbf{e}_1$ boyunca bir adım ve $\mathbf{e}_2$ boyunca iki adımdır. Görüntüsü, @fig:columns-image içindeki gibi, $\mathbf{a}_1$ boyunca bir adım ve $\mathbf{a}_2$ boyunca iki adımdır. Dönüşüm ağırlıkları korur, okları değiştirir.
:::

Matrisin dönüşümü toplamları ve katları korur: @prop:mulvec-linear gereğince $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$ ve $A(c\mathbf{x}) = cA\mathbf{x}$. Bunun @fig:matrices-opening içinde görebileceğiniz üç sonucu vardır. Orijin yerinde kalır, çünkü $A\mathbf{0} = \mathbf{0}$. Bir $\mathbf{p} + t\mathbf{d}$ doğrusu, $A\mathbf{p} + tA\mathbf{d}$ noktalarının kümesine gider. Bu küme bir doğrudur, $A\mathbf{d} = \mathbf{0}$ ise tek bir noktadır. Bir doğru üzerinde eşit aralıklı duran noktalar, örneğin $\mathbf{p}$, $\mathbf{p} + \mathbf{d}$, $\mathbf{p} + 2\mathbf{d}$, eşit aralıklı kalır. Böylece kare bir ızgara paralelkenarlardan oluşan bir ızgaraya gider ya da çöker.

## Düzlemin dönüşümlerinden bir galeri

Düzlemin aşağıdaki listede yer alan her dönüşümü toplamları ve katları korur. @eq:columns-images gereğince matrisinin ilk sütunu $\mathbf{e}_1$'in görüntüsü, ikinci sütunu $\mathbf{e}_2$'nin görüntüsüdür. @fig:map-gallery her dönüşümün bir ev üzerindeki etkisini gösteriyor.

1. $\theta$ açısıyla [dönme]{.idx}, $\mathbf{e}_1$'i $(\cos\theta, \sin\theta)$'ya, $\mathbf{e}_2$'yi $(-\sin\theta, \cos\theta)$'ya çevirir.
2. $y = x$ doğrusuna göre [yansıma]{.idx}, $\mathbf{e}_1$ ile $\mathbf{e}_2$'yi birbiriyle değiştirir.
3. [Kayma]{.idx}, $\mathbf{e}_1$'i korur ve $\mathbf{e}_2$'yi $(1, 1)$'e götürür. Noktalar sağa kayar ve kayma miktarı yükseklikleriyle orantılıdır.
4. $x$ ekseni boyunca 2 katına uzatma, $\mathbf{e}_1$'i iki katına çıkarır ve $\mathbf{e}_2$'yi korur.
5. $x$ eksenine [izdüşüm]{.idx}, $\mathbf{e}_1$'i korur ve $\mathbf{e}_2$'yi $\mathbf{0}$'a gönderir.

$$ R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}. $$

::: figure fig:map-gallery {fig=a1-map-gallery width=1.0}
Düzlemin beş dönüşümü bir eve etki ediyor. Ev öncesinde gri, sonrasında renkli çizilmiştir. (a) $90^\circ$ dönme. (b) $y = x$ doğrusuna göre yansıma. (c) Kayma. (d) $x$ ekseni boyunca 2 katına uzatma. (e) Evi bir doğru parçasına yassılaştıran, $x$ eksenine izdüşüm.
:::

::: example ex:rotation-matrix (90 derecelik dönme)
$\theta = 90^\circ$ için $\cos\theta = 0$ ve $\sin\theta = 1$, dolayısıyla
$$ R_{90} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad R_{90}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} -y \\ x \end{bmatrix}. $$
$(2, 1)$ noktası $(-1, 2)$'ye gider. $(2, 1) \cdot (-1, 2) = 0$ olduğundan görüntü, noktaya dik açıdadır ve ikisinin de uzunluğu $\sqrt5$'tir.
:::

İzdüşüm bilgi kaybettirir: $(3, 0)$ ve $(3, 5)$ noktalarının görüntüsü aynıdır, $(3, 0)$. Diğer dört dönüşüm hiçbir şey kaybettirmez ve @sec:inverses bunları nasıl geri alacağınızı gösterir.

::: remark rem:every-linear-map
Liste uzayabilir. $T(\mathbf{x} + \mathbf{y}) = T\mathbf{x} + T\mathbf{y}$ ve $T(c\mathbf{x}) = cT\mathbf{x}$ koşullarını sağlayan, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye herhangi bir $T$ dönüşümü alın. $A$, sütunları $T\mathbf{e}_1, \dots, T\mathbf{e}_n$ olan matris olsun. O zaman $T\mathbf{x} = T(x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n) = x_1 T\mathbf{e}_1 + \dots + x_n T\mathbf{e}_n = A\mathbf{x}$. Yani böyle her dönüşüm tek bir matrisin dönüşümüdür. Bölüm 6 bu dönüşümlere doğrusal dönüşüm der ve bu olgu üzerine kurulur.
:::

::: pitfall
Her noktanın aynı $\mathbf{b} \neq \mathbf{0}$ vektörüyle kaydırılması, yani $\mathbf{x} \mapsto \mathbf{x} + \mathbf{b}$, bir matrisin dönüşümü değildir. Orijini kaydırır, bir matrisin dönüşümü ise orijini asla kaydırmaz. Bilgisayar grafiği, böyle kaydırmaları matrise çevirmek için 1'e eşit bir üçüncü koordinat ekler. @exr:translation-trick bu fikri işler.
:::

::: check chk:matrices-as-maps
1. $a_{ij} = i + j$ olan $2 \times 3$ matris $A$'yı yazın ve $A(1, 0, -1)$'i hesaplayın.
2. $\mathbf{e}_1$'i $(1, 2)$'ye ve $\mathbf{e}_2$'yi $(0, -1)$'e gönderen düzlem dönüşümünün matrisini bulun.
3. $x$ eksenine göre yansımanın matrisini ve $(3, 4)$'ün görüntüsünü bulun.
:::
