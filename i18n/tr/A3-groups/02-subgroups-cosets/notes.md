---
title: Notlar
source: content/A3-groups/02-subgroups-cosets/notes.md
source_hash: "64d4ed02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lagrange teoremi gruplardan daha eskidir. Roth'un tarihçesi [@roth2001], teoremin izini Lagrange'ın 1770 ve 1771 tarihli, denklemlerin çözümü üzerine yazdığı incelemeye kadar sürer. Lagrange, bir denklemin köklerinin bir fonksiyonunu ve köklerin permütasyonlarının verdiği farklı fonksiyonları inceledi. Bunların sayısının $n!$'i böldüğünü gösterdi. Bu, @exr:cos-lagrange-original alıştırmasındaki, $S_n$'nin bir alt grubu durumudur. @cor:cos-euler sonucunun Lagrange teoreminden türettiği Fermat'nın küçük teoremi ve Euler teoremi daha eski özel durumlardır. Soyut gruplar için ifade ancak grubun tanımından sonra geldi.

Cayley, 1878 tarihli kısa bir notta bir grubu çizge olarak çizdi [@cayley1878]. Elemanlar noktalardır ve her üreteç, noktalar arasında bir tür çizgi verir. Bunlar ilk Cayley çizgeleridir ve @sec:cos-cayley-graphs onları aynı biçimde kullanır.

Hamilton, kuaterniyonları 1844'te yayımladı [@hamilton1844]. $i$, $j$ ve $k$ birimlerinin çarpımları için kuralları da verdi. $\pm 1$, $\pm i$, $\pm j$, $\pm k$ olmak üzere sekiz eleman, @def:cos-quaternion içindeki kuaterniyon grubu $Q_8$'i oluşturur.

## Buradan nereye

Bölüm 3, her $g$ için $gN = Ng$ olan $N$ alt gruplarını, yani normal alt grupları inceler ve böyle bir alt grubun yan kümelerinden bir grup kurar: $G/N$ bölüm grubu. Bölüm 4, bir yörüngedeki noktaların sayısının bir sabitleyenin indeksi olduğunu gösterir. Bölüm 5, Lagrange teoreminin kısmi bir karşıtını ispatlar: $|G|$'yi bölen bir $p^k$ asal kuvveti için mertebesi $p^k$ olan bir alt grup vardır. Bölüm 6, $n \geq 5$ için $A_n$'nin $\{e\}$ ve $A_n$ dışında normal alt grubunun olmadığını ispatlar. Bölüm 12, mertebesi en çok 15 olan grupları sıralamak için alt grupları ve mertebelerini kullanır. Bölüm 9, bileşim serilerini bulmak için bu bölümdeki `subgroups` paketini kullanır.

## Başka kitaplar

[@armstrong1988, Bölüm 5], alt grupları ve üreteçleri kısa bir bölümde ele alır ve örnek olarak katı cisimlerin simetrilerini kullanır. [@dummitfoote2004, Bölüm 2], alt grupları, devirli grupları, üretilen alt grupları ve alt grup kafesini birçok kafes diyagramıyla işler. Aynı kitabın Kısım 3.2'si ise yan kümeleri ve Lagrange teoremini ele alır.
