---
title: Szemerédi düzenlilik lemması
source: content/D7-extremal-combinatorics/04-regularity-lemma/index.md
source_hash: "bea270bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin komşuluk matrisi, her köşe için bir satırı ve bir sütunu olan kare bir tablodur. $u$ satırı ile $v$ sütunundaki siyah bir hücre, $u$ ile $v$'nin komşu olduğu anlamına gelir. @fig:szrl-opening böyle bir tabloyu aynı çizge için iki kez gösteriyor.

::: figure fig:szrl-opening {fig=d7-szrl-opening width=1}
60 köşesi ve 850 ayrıtı olan bir çizgenin komşuluk matrisi. (a) Köşeler rastgele bir sıradadır. (b) Satırlar yeni bir sıraya, sütunlar da aynı sıraya konduktan sonra aynı çizge. Köşeler şimdi 20'şerlik üç grup hâlinde duruyor ve çizgiler grupların sınırlarını gösteriyor.
:::

İlk resimde gürültü görürüz. İkinci resimde dokuz blok vardır ve her blok düzgün tek bir gri tonu gibi görünür. Yalnızca köşelerin sırası değişmiştir. Uzaktaki bir kişi hücreleri tek tek göremez ama resmi birkaç sayıyla betimleyebilir: üç grup ve her grup ikilisi için bir ton.

Çizge bu resim için yapıldı. Şaşırtıcı olan, bu bölümün teoremidir. Her çizgenin köşeleri, sınırlı sayıda gruba, grup ikililerinin hemen hemen hepsi düzgün bir gri gibi görünecek şekilde ayrılabilir. Sınır yalnızca istediğimiz kesinliğe bağlıdır, çizgeye ya da çizgenin büyüklüğüne bağlı değildir. Bu, Szemerédi düzenlilik lemmasıdır. Büyük çizgeler hakkındaki soruları, ağırlıklı küçük çizgeler hakkındaki sorulara dönüştürür ve Bölüm 5 onu birçok kez kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük durumlarda bir köşe kümesi ikilisinin $\varepsilon$-düzenli olup olmadığına karar vermek ve düzenli bir ikilinin büyük parçalarına geçmek;
- bir bölüntünün enerjisini hesaplamak ve bölüntü düzenli olmadığında enerjinin arttığını göstermek;
- Szemerédi düzenlilik lemmasını, verilen bir bölüntünün inceltmesi olarak ve eşit parçalarla da ispatlamak;
- indirgenmiş çizgeyi kurmak ve onun göz ardı ettiği ayrıtları saymak;
- parça sayısının neden ikilerden oluşan bir kule olduğunu ve düzenli olmayan ikililerden neden kaçınılamayacağını açıklamak;
- çok daha az parça gerektiren zayıf düzenlilik lemmasını ispatlamak;
- rastgele çizgelerin beş özelliğinin denk olduğunu ispatlamak ve bunları Paley çizgeleri üzerinde test etmek;
- bir ikili için, ikili düzenli olmadığında bir tanık bulan bir test çalıştırmak.

## Ön koşullar

D1'deki [[bipartite-graph|iki parçalı çizgeler]] ve el sıkışma lemması (@thm:handshake) gereklidir. Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz) sık sık kullanılır. @sec:szrl-quasirandom kısmı, D3'teki [[graph-spectrum|bir çizgenin özdeğerlerini]] (@def:gmx-spectrum, @thm:gmx-degree-bounds) ve [[paley-graph|Paley çizgelerini]] (@def:srg-paley-graph) kullanır. P1'den Hoeffding eşitsizliğini (@thm:hoeffding) kullanırız. Bu kitabın 1 ile 3 arasındaki bölümleri gerekli değildir.

Bütün çizgeler sonludur, ilmek ve çoklu ayrıt içermez. Başka bir şey söylenmedikçe $G$, köşe kümesi $V$ olan bir çizgedir ve $n = \lvert V \rvert \ge 1$ köşelerinin sayısıdır. $V$'nin bir bölüntüsünün yalnızca boş olmayan parçaları vardır. $\varepsilon > 0$ sayısı bir betimlemenin ne kadar kesin olduğunu söyler. Bölüntüler hakkındaki teoremlerde $0 < \varepsilon \le 1$ alınır.
