---
title: Notlar
source: content/F3-set-theory/06-cardinals/notes.md
source_hash: "383b2f04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georg Cantor 1878'de bir karenin ve bir doğru parçasının aynı güce, yani eşit sayıda noktaya sahip olduğunu ispatladı [@cantor1878]. Aynı makale süreklilik hipotezini ortaya koyar. Cantor'un teoriyi son kez anlattığı *Beiträge*, bir kümenin kardinal sayısını, elemanlarının niteliğinden ve sırasından soyutlandığında geriye kalan olarak tanımlar [@cantor1895]. Birinci kısmı kardinal sayıların toplamını ve çarpımını tanımlar ve bunların yasalarını ispatlar. Kuvveti, bir kümenin bir başka kümeyle örtülmeleriyle, yani @def:crd-power içindeki fonksiyonlarla tanımlar. İkili açılımlarla sürekliliğin gücünün $2^{\aleph_0}$ olduğunu gösterir, @prop:crd-continuum içindeki gibi. 6. paragrafı, en küçük sonlu ötesi kardinal sayıyı, yani sonlu kardinallerin kümesinin kardinal sayısı olan $\aleph_0$'ı getirir. 1897 tarihli ikinci kısım, ikinci sayı sınıfının, yani sayılabilir ordinallerin kümesinin, sonraki kardinal olan $\aleph_1$'e sahip olduğunu gösterir [@cantor1897].

Gerhard Hessenberg 1906'da *Grundbegriffe der Mengenlehre* adlı kitabında $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$ olduğunu ispatladı [@hessenberg1906]. Friedrich Hartogs 1915'te her küme için, onun içine birebir gönderilemeyen iyi sıralı bir küme bulunduğunu ispatladı [@hartogs1915]. Zermelo'nun aksiyomlarıyla, seçim ve değiştirme olmadan çalıştı, bu yüzden onun iyi sıralı kümesi bir von Neumann ordinali değildir. Aynı makalede, herhangi iki küme büyüklük bakımından karşılaştırılabiliyorsa her kümenin iyi sıralanabileceğini gösterdi. Alfred Tarski 1924'te, her sonsuz $A$ kümesi için $A \times A \approx A$ ise seçim aksiyomunun geçerli olduğunu ispatladı [@tarski1924].

## Buradan nereye

Bölüm 7, seçim aksiyomunun her kümeye bir iyi sıralama verdiğini, böylece her kümenin bir kardinali olduğunu ispatlar ve @thm:crd-union-bound sonucunu Zorn lemması ile yeniden ispatlar. Bölüm 8 bir ordinalin kofinalitesini tanımlar. $\aleph_{\alpha + 1}$ kardinalinin düzenli, $\aleph_\omega$ kardinalinin tekil olduğunu gösterir, @exr:crd-aleph-omega-power içinden doğan König teoremini, yani $\kappa < \kappa^{\operatorname{cf} \kappa}$ sonucunu ispatlar ve $2^{\aleph_0} \ne \aleph_\omega$ sonucunu çıkarır. Bölüm 8 ayrıca süreklilik hipotezini ve genelleştirilmiş biçimini, bir de bunların bağımsızlığı hakkında bilinenleri aktarır.

Analizde, @sec:crd-beth içindeki sayımlar, $\mathbb{R}$'den $\mathbb{R}$'ye giden fonksiyonların çoğunun sürekli olmadığını ve $\mathbb{R}$'nin alt kümelerinin çoğunun açık olmadığını gösterir.

## Başka kitaplar

T. Jech'in *Set Theory* kitabı [@jech2003, Bölüm 3], kardinal aritmetiğini Hessenberg teoremi ve ikililerin kanonik iyi sıralamasıyla birlikte işler. K. Kunen'in *Set Theory* kitabı [@kunen2011] ve H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977] aynı konuyu daha yavaş bir tempoda işler.
