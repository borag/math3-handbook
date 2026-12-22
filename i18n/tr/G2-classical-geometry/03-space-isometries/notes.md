---
title: Notlar
source: content/G2-classical-geometry/03-space-isometries/notes.md
source_hash: "03b8baa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Beş düzgün cisim Öklid'den daha eskidir. Platon, *Timaios* adlı yapıtında bu cisimleri dört öğeye ve evrene karşılık getirdi, bu yüzden cisimler onun adını taşır. *Elemanlar*'ın XIII. kitabı beş cismi bir kürenin içine yerleştirir ve @sec:isp-platonic kısmındaki açı argümanıyla başka cisim olmadığını ispatlar [@heath1908]. Leonhard Euler 1776'da bir kürenin merkezi etrafındaki her hareketin bir çap etrafında bir dönme olduğunu ispatladı [@euler1776]. Olinde Rodrigues 1840'ta bir dönmenin ekseninden ve açısından hesaplanması için formülü ve iki dönmenin bileşkesi için kuralı buldu [@rodrigues1840]. Michel Chasles 1830'da bir katı cismin her hareketinin bir vida hareketi olduğunu göstermişti [@chasles1830].

Ludwig Schläfli simgelerini 1852 dolaylarında, bütün boyutlardaki düzgün şekilleri incelediği bir çalışmada tanıttı. Bu çalışma onun ölümünden sonra 1901'de yayımlandı [@schlafli1901]. Felix Klein, yirmiyüzlü üzerine verdiği 1884 tarihli derslerinde dönmelerin sonlu gruplarını sıraladı [@klein1884]. Beşinci dereceden genel denklemi incelemek için yirmiyüzlü grubu $A_5$'i kullandı. @prop:isp-pole-counting önermesindeki kutup denklemi, onun listesinin bugün alışılmış olan ispatıdır.

## Buradan nereye

Bölüm 4, sonlu grupların yerine, düzlemin iki yönde ötelemeleri olan ayrık gruplarını, yani duvar kâğıdı gruplarını koyar. Onun kristalografik kısıtlaması yalnızca $1$, $2$, $3$, $4$ ve $6$ mertebeli dönmelere izin verir. Uzayda da aynısı $32$ kristal sınıfı için geçerlidir. Bölüm 7 küreyi inceler. Orada $O(3)$'ün elemanları izometrilerdir ve Euler formülü ispatlanır. Dört yansıma teoremi, $n$ boyutlu uzayın her izometrisinin en çok $n + 1$ yansımanın çarpımı olduğunu söyleyen teoremin uzaydaki durumudur. Lie grupları üzerine bir derste $SO(3)$ ilk örnektir ve onun çift örtüsü birim kuaterniyonların grubudur.

## Başka kitaplar

[@coxeter1973], düzgün çokyüzlüler ve grupları üzerine klasik kitaptır ve Schläfli simgelerini bütün boyutlarda verir. [@armstrong1988], @sec:isp-finite-subgroups kısmındaki gibi, cisimlerin dönme gruplarını ve $SO(3)$'ün sonlu alt gruplarını ele alır. [@weyl1952], sonlu dönme gruplarını sanatta, doğada ve kristallerde gösterir. Mathlib'de [@mathlib2026] ortogonal gruplar `Matrix.orthogonalGroup` ve `Matrix.specialOrthogonalGroup` olarak yer alır. Bir Öklid uzayının doğrusal izometrisi `LinearIsometryEquiv`, alterne gruplar ise `alternatingGroup` adını taşır. Vektörel çarpım `crossProduct` adını taşır.
