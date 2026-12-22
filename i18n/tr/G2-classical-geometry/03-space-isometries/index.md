---
title: Uzayın izometrileri
source: content/G2-classical-geometry/03-space-isometries/index.md
source_hash: "870e18b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zar, masanın üzerinde $24$ biçimde durabilir. Her biçim, küpü kendisine götüren bir dönmeye karşılık gelir. Bir kumanda kolunun topu merkezi etrafında döner ve her konuma tek bir eksen etrafındaki tek bir dönüşle ulaşılır. Bir vida ahşaba, aynı doğru boyunca bir dönüşle ve bir itişle girer. Bu bölüm, uzayda uzaklıkları koruyan bütün hareketleri ve bunların oluşturduğu sonlu grupları bulur. @fig:isp-opening içindeki resim, grupları bölümün kalbini oluşturan beş cismi gösterir.

::: figure fig:isp-opening {fig=g2-isp-opening width=1}
Beş Platon cismi: dörtyüzlü $\{3, 3\}$, küp $\{4, 3\}$, sekizyüzlü $\{3, 4\}$, onikiyüzlü $\{5, 3\}$ ve yirmiyüzlü $\{3, 5\}$. Görünmeyen ayrıtlar kesikli çizilmiştir.
:::

Uzayın bir izometrisi, $A$ matrisi $O(3)$ içinde olan $x \mapsto Ax + b$ dönüşümüdür ve en çok dört düzlem yansımasının çarpımıdır. Euler teoremi, bir nokta etrafındaki her dönmenin bir eksen etrafında bir dönme olduğunu söyler ve onunla bütün türleri buluruz. Dönmeler, ötelemeler ve vida hareketleri vardır; yansımalar, kayan yansımalar ve dönel yansımalar da vardır. Sonra Platon cisimlerine döneriz. Euler formülü $V - E + F = 2$ bunlardan yalnızca beşine izin verir ve bunların dönme grupları $A_4$, $S_4$ ve $A_5$'tir. Küre üzerindeki sabit noktaların sayımı, bu üç grubun, devirli grupların ve dihedral grupların uzayın bütün sonlu dönme grupları olduğunu gösterir. Bölüm, grupları kesin hesapla üreten bir programla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- uzayın her izometrisini en çok dört yansımanın çarpımı olarak yazmak ve türünü adlandırmak;
- bir dönme matrisinin eksenini ve açısını bulmak, verilen bir eksen ve açıyla dönmenin matrisini yazmak;
- beş düzgün çokyüzlüyü Schläfli simgeleri ve dualleriyle listelemek;
- Platon cisimlerinin dönme gruplarını bulmak ve bunları $A_4$, $S_4$ ve $A_5$ ile özdeşleştirmek;
- uzayın her sonlu dönme grubunun devirli, dihedral, dörtyüzlü, sekizyüzlü ya da yirmiyüzlü olduğunu ispatlamak;
- $SO(3)$'ün sonlu alt gruplarından $O(3)$'ün sonlu alt gruplarını kurmak ve bir grubu üreteçlerinden hesaplamak.

## Ön koşullar

Bölüm 2 bu bölümün modelidir ve onun düzlemdeki sonuçlarından @prop:ipl-o2 ile @thm:ipl-leonardo sonuçlarını kullanırız. A1'den [[orthogonal-matrix|ortogonal matris]], [[cross-product|vektörel çarpım]], [[trace|iz]] ve [[eigenvalue|özdeğer]] konularına ihtiyacınız var. A3'ten yörünge-sabitleyen teoremiyle birlikte [[group-action|grup etkisi]], [[conjugacy-class|eşlenik sınıfı]], [[alternating-group|alterne grup]] ve [[simple-group|basit grup]] konularına ihtiyacınız var. Çokyüzlüler için, Bölüm 7'nin küresel alanlarla ispatladığı Euler formülünü kullanırız.
