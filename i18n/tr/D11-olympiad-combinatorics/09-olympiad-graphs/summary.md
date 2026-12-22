---
title: Özet
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/summary.md
source_hash: "42a1370c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İnsanlar, uçuşlar ya da komiteler hakkındaki bir problem, köşeler ve ayrıtlar seçildikten sonra bir çizge problemine dönüşür. El sıkışma lemması derecelerin toplamını çift yapar, bu yüzden dokuz kişinin her biri tam olarak üç kişiyi tanıyamaz (@ex:ogr-nine-people). Dört at, sekiz hücreli bir döngü üzerinde hareket eder, bu yüzden sıralarını korurlar ve 16 hamleye ihtiyaç duyarlar (@ex:ogr-knights). En küçük derecenin en az $(n - 1)/2$ olması, herhangi iki köşeyi en çok 2 uzaklığa yerleştirir (@prop:ogr-close).
- Her turnuvada bütün oyuncularından geçen bir yol vardır (@thm:ogr-redei). Yarılamalı aramayla ekleme, yolu yaklaşık $n \log_2 n$ oyunla kurar (@alg:ogr-insertion). En büyük $s(v)$ puanına sahip bir oyuncu diğer her oyuncuya en çok iki adımda ulaşır, bu yüzden bir kraldır (@prop:ogr-king).
- Üçgeni olmayan bir çizgenin en çok $n^2/4$ ayrıtı vardır; bu, bir ayrıtın iki ucu üzerinden tümevarımla gösterilir (@prop:ogr-triangle). $m$ ayrıtlı bir çizgenin en az $m (4m - n^2)/(3n)$ üçgeni vardır; bu, her ayrıt üzerindeki ortak komşulardan çıkar (@prop:ogr-many-triangles).
- Kullanılmamış ayrıtlar boyunca yapılan bir yürüyüş her köşeye iki ardışık etiket verir ve IMO 1991 sorusunu çözer (@prop:ogr-imo1991). Her çizgenin köşeleri, her birinin içinde bütün dereceler çift olacak biçimde iki kümeye ayrılır; bunun için derecesi tek sayı olan bir köşe çıkarılır ve komşuları arasındaki ayrıtların tümleyeni alınır (@thm:ogr-gallai-even).
- İki parçalı bir çoklu çizgenin bir tarafındaki dereceler en az $d$, öbür tarafındaki dereceler en çok $d$ ise, bir eşleme birinci tarafı kapsar (@lem:ogr-degree-hall). Bu, beş kart numarasını karara bağlar: bir strateji ancak ve ancak deste en çok 124 kartlıksa vardır (@prop:ogr-card-trick). İki parçalı bir çoklu çizge $\Delta(G)$ eşlemeye ayrılır; bu, en az sayıda ders saatiyle ders programları verir (@prop:ogr-timetable).
- Üç konulu on yedi kişi arasında, aynı konuda yazan üç kişi vardır (@prop:ogr-scientists). Karışık açılar tek renkli üçgenleri sayar: bunlardan en az $\binom{n}{3} - \frac{n}{2} \lfloor (n - 1)^2/4 \rfloor$ tane vardır (@prop:ogr-goodman). IMO 1992'de dokuz nokta arasındaki 33 boyalı doğru parçası tek renkli bir üçgeni zorunlu kılar, 32 doğru parçası kılmaz (@prop:ogr-imo1992).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $s(v)$ | bir turnuvadaki $v$ oyuncusunun puanı, yani $v$'nin yendiği oyuncuların sayısı | @sec:ogr-tournaments |
