---
title: "Liste boyaması ve Thomassen'in beş seçilebilirlik teoremi"
source: content/D3-graph-theory/07-list-coloring/index.md
source_hash: "f0a11dc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K_{3,3}$ çizgesi iki parçalıdır, bu yüzden onu boyamak için iki renk yeter. Şimdi her köşenin rengini kendi listesinden seçmesine izin verelim. @fig:lcol-opening içinde her köşenin iki renkli bir listesi var ve altı köşenin hepsi seçim yapamıyor. Her listede iki renk olması, toplamda iki renk olmasından daha azdır.

::: figure fig:lcol-opening {fig=d3-lcol-opening width=0.42}
Her köşede iki renkli bir liste bulunan $K_{3,3}$ çizgesi. Her iki tarafta da $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$ listeleri var. Her listeden bir renk seçerek her ayrıtın uçlarına farklı renkler vermek mümkün değildir.
:::

Bu bölüm listelerden yapılan boyamaları inceler. Her zaman işe yarayan en küçük liste boyutu, seçim sayısı $\operatorname{ch}(G)$'dir. Seçim sayısı kromatik sayıdan küçük değildir ve çok daha büyük olabilir: bazı iki parçalı çizgeler istediğimiz büyüklükte listeler ister. Ana sonuç, her düzlemsel çizgenin beş elemanlı listelerle boyanabileceğini söyleyen Thomassen teoremidir. Dört elemanlı listeler yetmez, bunu Voigt'un bir düzlemsel çizgesi gösterir. Bölüm, iki parçalı bir çizgenin ayrıtlarındaki listeler üzerine Galvin teoremiyle sona erer. Bu teoremin ispatı D1'deki kararlı eşlemeleri kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- liste boyamalarını ve seçim sayısını tanımlamak, seçim sayısını $\chi$ ve $\operatorname{col}$ ile sınırlamak;
- liste kurarak verilen bir çizgenin $k$-seçilebilir olmadığını göstermek ve $\operatorname{ch}$ ile $\chi$ arasındaki farkın sınırsız olduğunu ispatlamak;
- çift uzunlukta döngülerin 2-seçilebilir olduğunu ispatlamak ve bir çizgeyi göbeğine indirgemek;
- 2-bağlantılı çizgeler için Brooks teoreminin liste biçimini ispatlamak;
- Thomassen teoremini yakın üçgenlemeler üzerinde tümevarımla ispatlamak ve onu bir algoritma olarak çalıştırmak;
- 4-seçilebilir olmayan düzlemsel bir çizgeye ilişkin Voigt örneğini kontrol etmek;
- çekirdek-mükemmel bir yönlendirmeyle bir çizgeyi listelerden boyamak ve Galvin teoremini kararlı eşlemelerle ispatlamak.

## Ön koşullar

D1'den [[coloring|boyamalar]] ve kromatik sayı, ayrıca [[greedy-coloring|açgözlü boyama]] (@thm:greedy-bound) gerekir. Yüzleriyle birlikte [[plane-graph|düzlem çizgeleri]] (@def:plane-graph, @def:face), düzlemsel çizgeler için ayrıt sınırları (@prop:planar-edge-bound), beş renk teoremi (@thm:five-color), Hall teoremi (@thm:hall) ve Gale ile Shapley algoritmasıyla birlikte [[stable-matching|kararlı eşlemeler]] (@def:stable-matching, @thm:gale-shapley) de gerekir. Bölüm 1'den [[graph-block|bloklar]] (@def:kcon-block) ve çıkış dereceleriyle [[directed-graph|yönlü çizgeler]] (@def:kcon-directed-graph) gerekir. Bölüm 5'ten boyama sayısı $\operatorname{col}(G)$ (@def:vcol-degenerate) ve Brooks teoremi (@thm:vcol-brooks) gerekir. Bölüm 6'dan ayrıt çizgesi (@def:ecol-line-graph) ve ayrıt boyamaları üzerine Kőnig teoremi (@thm:ecol-konig) gerekir.
