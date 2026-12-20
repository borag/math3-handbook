---
title: Direkt toplamlar ve değişmez alt uzaylar
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/index.md
source_hash: "4dbd0776"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, aşağıdaki $3 \times 3$ matris olsun. $A$, $z = 0$ düzleminin her vektörünü aynı düzlemin bir vektörüne gönderir: $A(x, y, 0)$ vektörünün üçüncü elemanı $0$'dır. Bu düzlemde $A$, her vektörü $45^\circ$ döndürür ve $\sqrt{2}$ ile uzatır. Bu yüzden düzlemin hiçbir doğrusu kendine gitmez ve düzlemde gerçek özvektör yoktur. $e_3 = (0, 0, 1)$ vektörü doğrusunun dışına çıkar: $Ae_3 = (1, 0, 2)$. Ama $(1, 1, 2)$ vektörü $2$ özdeğerli bir özvektördür ve doğrusu düzlemle birlikte $\mathbb{R}^3$'ü doldurur. @fig:inv-opening içindeki resim düzlemi, doğruyu ve doğrusunun dışına çıkan vektörü gösteriyor.
$$ A = \begin{bmatrix} 1 & -1 & 1 \\ 1 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \qquad [A]_{\mathcal{B}} = \begin{bmatrix} 1 & -1 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}. $$
$\mathcal{B} = (e_1, e_2, (1, 1, 2))$ tabanında $A$'nın matrisi, düzlem için bir $2 \times 2$ bloğa ve doğru için bir $1 \times 1$ bloğa ayrılır. Düzlemin bloğu, A1'deki dönme ve ölçekleme matrisidir ve $A$'nın karakteristik polinomu $(x^2 - 2x + 2)(x - 2)$'dir.

::: figure fig:inv-opening {fig=a2-inv-opening width=0.9}
$z = 0$ düzlemi $A$ altında kendi içine gider: düzlemin bir $u$ vektörü ve görüntüsü $Au$ ikisi de düzlemdedir. $e_3$ vektörü doğrusunun dışına çıkar, $(1, 1, 2)$ vektörünün doğrusu ise kendi içine gider.
:::

Özvektörlerden oluşan bir tabanı olan bir matris, uzayı matrisin sabit tuttuğu doğrulara ayırır. Düzlemin bir dönmesi hiçbir doğruyu sabit tutmaz ve gerçek bir matrisin özvektörleri yetersiz olabilir. O zaman daha büyük parçalar ararız: operatörün kendi içine gönderdiği alt uzaylar. Bu değişmez alt uzaylar, Jordan biçimine götürdükleri Kesim II'nin ana aracıdır. Bu bölüm bunların dilini verir: çok sayıda alt uzayın direkt toplamları, bir vektörü parçalarına ayıran izdüşümler, değişmez alt uzaylar ve bunların verdiği blok matrisler. Ayrıca karmaşık sayılar üzerinde her operatörün bir üst üçgen matrisi olduğunu ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- birkaç alt uzayın toplamının direkt olup olmadığına, birbirine denk beş testle karar vermek;
- bir alt uzayın bir tümleyenini ve bir alt uzay üzerine, bir tümleyen boyunca izdüşümün matrisini bulmak;
- eğik bir izdüşümü ortogonal bir izdüşümden ayırt etmek;
- bir operatörün değişmez alt uzaylarını ve operatörün onlara kısıtlamasını bulmak;
- değişmez alt uzayı olan bir operatörün blok üçgen matrisini yazmak ve karakteristik polinomunu çarpanlarına ayırmak;
- karakteristik polinomu parçalanan bir operatörü, elle ve deflasyon algoritmasıyla üçgenleştirmek;
- değişmeli operatörlerin ortak bir özvektörünü bulmak ve değişmeli köşegenleştirilebilir operatörleri birlikte köşegenleştirmek.

## Ön koşullar

A1'den [[subspace-sum|alt uzayların toplamlarını]] ve iki alt uzayın [[direct-sum|direkt toplamlarını]], [[basis|tabanları]] ve [[dimension|boyutu]], bir tabandaki [[matrix-of-map|doğrusal dönüşümün matrisini]] ve [[similar-matrices|benzer matrisleri]] kullanırız. Kofaktör açılımıyla [[determinant|determinantı]], bir matrisin [[eigenvalue|özdeğerlerini]] ve [[eigenspace|özuzaylarını]], [[characteristic-polynomial|karakteristik polinomu]] ve [[diagonalizable|köşegenleştirilebilir]] matrisleri kullanırız. Kısım 4.2, A1, Bölüm 10'daki [[orthogonal-projection|ortogonal izdüşümle]] karşılaştırma yapar. Bu kitabın ilk bölümlerinden, herhangi bir $F$ cismi üzerindeki vektör uzaylarını ve her uzayın bir tabanı olduğunu kullanırız. Ayrıca Bölüm 2'deki $V/U$ bölüm uzayını ve onun yan kümelerden oluşan tabanını kullanırız.
