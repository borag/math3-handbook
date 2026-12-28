---
title: "İkinci makine daha ucuza gelir"
source: content/C7-combinatorial-optimization/09-submodular-functions/01-subm-opening.md
source_hash: "b1a02d69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Resimdeki atölyeyi alın ve bütün seçimleri yazın. Bir $S$ proje kümesi için $f(S)$, $S$'nin gerektirdiği makinelerin maliyeti eksi $S$'deki projelerin getirileri olsun. Demek ki $f(S)$ zarardır, $-f(S)$ ise kârdır.

| Projeler $S$ | $\emptyset$ | 1 | 2 | 3 | 1, 2 | 1, 3 | 2, 3 | 1, 2, 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Makineler | yok | A, B | A | B, C | A, B | A, B, C | A, B, C | A, B, C |
| Maliyet | 0 | 10 | 6 | 9 | 10 | 15 | 15 | 15 |
| Getiri | 0 | 8 | 5 | 4 | 13 | 12 | 9 | 17 |
| $f(S)$ | 0 | 2 | 1 | 5 | $-3$ | 3 | 6 | $-2$ |

En küçük değer $-3$'tür. Demek ki 1 ve 2 numaralı projeler, 3 kârla en iyi seçimdir. Hiçbir şeyle başlayan ve kâr arttığı sürece projeleri birer birer ekleyen bir atölye sahibi oraya hiçbir zaman ulaşamaz. Daha ilk adım bir zarara götürür.

## Aynı seçim bir kesim olarak

30 projeyle tablonun $2^{30}$ sütunu, yani bir milyardan fazla sütunu olur. Ama D12'den daha iyi bir yol biliyoruz (@prop:flw-project-selection). @fig:subm-opening içindeki ağı kurun. $s$'den bir projeye giden yayın kapasitesi projenin getirisi, bir makineden $t$'ye giden yayın kapasitesi makinenin maliyetidir; aralarındaki yayların kapasitesi ise $\infty$'dur. Kapasitesi sonlu olan ve $s$'nin tarafında bir projesi bulunan bir kesimde, o projenin makineleri de oradadır.

$S$, $s$'nin tarafındaki projeler olsun ve yanlarında tam olarak gerektirdikleri makineler bulunsun. Kesimin yayları $s$'den, reddettiğimiz projelere ve satın aldığımız makinelerden $t$'ye gider. Demek ki kesimin kapasitesi şudur:
$$ \underbrace{17 - \text{şunun getirisi: } S}_{\text{reddedilen}} + \underbrace{\text{şunun maliyeti: } S}_{\text{satın alınan}} = 17 + f(S) . $$ {#eq:subm-cut-value}
Burada 17, bütün getirilerin toplamıdır. *En büyük* kâr *en küçük* kesime dönüştü, çünkü kâr eksi işaretiyle girer. $S = \{1, 2\}$ için kesimin yayları $(s, 3)$, $(\mathrm{A}, t)$ ve $(\mathrm{B}, t)$'dir ve kapasitesi $4 + 6 + 4 = 14 = 17 - 3$'tür. Bir [[network-flow|akışın]] bir kez hesaplanması bir en küçük kesim bulur (Kısım 4.2) ve değeri 14 olan akış, hiçbir kesimin daha küçük olmadığını ispatlar.

## Bunu ne işler kılar?

Ağ, makineleri bilir. Birinin onları sakladığını ve yalnızca “$f(S)$ nedir?” biçimindeki sorulara cevap verdiğini varsayın. En iyi kümeyi, bütün kümeleri sormadan yine de bulabilir miyiz?

Keyfî bir fonksiyon için bulamayız: en iyi küme, sormadığımız küme olabilir. Demek ki $f$'nin bir özelliğine ihtiyacımız var. 2 numaralı proje için gereken makinelerin ek maliyetine bakın.

| Zaten seçilmiş | $\emptyset$ | 3 | 1 | 1, 3 |
| --- | --- | --- | --- | --- |
| 2 numaralı projenin ek maliyeti | 6 | 6 | 0 | 0 |

Seçilen küme büyüdüğünde ek maliyet yalnızca düşebilir. Zaten orada olan bir makine hiçbir zaman ikinci kez alınmaz ve büyük bir küme için yeni olan bir makine, onun içindeki her küçük küme için de yenidir. Getiriler bunu bozmaz, çünkü her proje her kümeye aynı getiriyi ekler. *Bu bölüm, son tablodaki özelliğin yeterli olduğunu gösterir.* Bu özellik bir politop, bir dışbükey fonksiyon, en küçük değer için bir sertifika ve yalnızca değer soran bir algoritma verir.

::: check chk:subm-opening
1. Öbür projelerin her kümesi için, 3 numaralı projenin gerektirdiği makinelerin ek maliyetini hesaplayın.
2. 1 ve 3 numaralı projelere hangi kesim karşılık gelir? Kapasitesini @eq:subm-cut-value ile kontrol edin.
3. Üç projenin birlikte bir en iyi seçim olması için 3 numaralı projenin getirisi ne kadar büyük olmalıdır?
4. Bir makine yıpranıyor: bir proje için maliyeti 4'tür, iki proje için bir onarım gerekir ve toplam maliyeti 9 olur. Ek maliyet yine düşer mi?
:::
