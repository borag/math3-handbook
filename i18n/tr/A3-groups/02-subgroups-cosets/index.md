---
title: Alt gruplar, yan kümeler ve Lagrange teoremi
source: content/A3-groups/02-subgroups-cosets/index.md
source_hash: "fc5632e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir karenin sekiz simetrisinin içinde daha küçük gruplar vardır: dört dönme, bir köşegeni sabit bırakan iki hareket, birim elemanla birlikte yarım dönüş. @fig:cos-opening içindeki resim bu on grubun hepsini çizer. Her biri, küçük bir kare üzerinde koruduğu simetrilerle gösterilir ve onu içeren daha büyük gruplara bağlanır. Bunların her birinin 1, 2, 4 ya da 8 elemanı vardır. $D_4$ içinde 3, 5, 6 ya da 7 elemanlı hiçbir grup yoktur ve bu bölüm bunun nedenini açıklar.

::: figure fig:cos-opening {fig=a3-cos-opening width=0.95}
$D_4$'ün on alt grubu. Satırlarda 8, 4, 2 ve 1 mertebeleri yer alır. Küçük bir kare, her alt grubun simetrilerini gösterir. Her yansıma ekseni için kesikli bir çizgi, çeyrek dönüş $r$ için merkezde dolu bir eşkenar dörtgen, $r$ olmadan yarım dönüş $r^2$ için dolu bir mercek vardır. Bir çizgi, bir alt grubu onu içeren ve arada başka alt grup bulunmayan daha büyük bir alt gruba bağlar.
:::

Bir grubun içindeki bir gruba alt grup denir. Sonlu bir $G$ grubunun bir $H$ alt grubu, $G$'yi eşit büyüklükte parçalara, yani $H$'nin yan kümelerine böler; bu yüzden $|H|$, $|G|$'yi böler. Bu, Lagrange teoremidir. Teorem, her elemanın mertebesinin $|G|$'nin bir böleni olduğunu verir. F1'deki Fermat'nın küçük teoremini ve Euler teoremini iki satırda ispatlar ve asal mertebeli bir grubun devirli olduğunu gösterir.

Bölüm önce alt grupları ve bir küme tarafından üretilen alt grubu tanımlar. Devirli bir grubun bütün alt gruplarını bulur ve grupları Cayley çizgeleri olarak çizer; kuaterniyon grubu yeni bir örnektir. Sonra yan kümeleri tanımlar, Lagrange teoremini ve sonuçlarını ispatlar ve bir dörtyüzlünün dönmeleri için teoremin karşıtının geçerli olmadığını gösterir. Bölüm, kısa bir programın hesapladığı, bütün alt grupların kafesiyle sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir grubun bir alt kümesinin alt grup olup olmadığını test etmek ve bir küme tarafından üretilen alt grubu bulmak;
- devirli bir grubun alt gruplarını, mertebesinin her böleni için bir tane olacak şekilde sıralamak;
- küçük bir grubun Cayley çizgesini bir üreteç kümesinden çizmek ve çarpımları ondan okumak;
- bir alt grubun sol ve sağ yan kümelerini ve indeksini hesaplamak;
- elemanların ve alt grupların mertebelerini sınırlamak, Fermat ve Euler teoremlerini ispatlamak için Lagrange teoremini kullanmak;
- $A_4$'ün 6 mertebeli bir alt grubunun olmadığını göstermek;
- küçük bir grubun alt grup kafesini hesaplamak ve çizmek, $|HK|$'yi çarpım formülüyle saymak.

## Ön koşullar

İspatlar üzerine olan eş ciltten [[equivalence-relation|denklik bağıntıları]], bunların [[equivalence-class|sınıfları]] ve [[partition|bölüntüleri]] ile [[partial-order|kısmi sıralamalar]] ve bunların [[hasse-diagram|Hasse diyagramları]] gerekir (Bölüm 6). Bölme algoritması, [[greatest-common-divisor|en büyük ortak bölen]] ve [[bezout-identity|Bézout özdeşliği]] de gerekir (Bölüm 8). Ayrıca [[residue-class|kalan sınıfları]], [[euler-phi|Euler fonksiyonu]], [[fermat-little-theorem|Fermat'nın küçük teoremi]] ve [[euler-theorem|Euler teoremi]] gerekir (Bölüm 9). A1'den [[subspace|alt uzaylar]] (Bölüm 4) ve [[determinant|determinant]] (Bölüm 7) gerekir. Bölüm 1'den [[group|gruplar]], [[order-of-element|elemanın mertebesi]], [[dihedral-group|dihedral gruplar]] ve [[symmetric-group|simetrik gruplar]] gerekir.
