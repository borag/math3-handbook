---
title: "Sekiz kasaba için dört yol"
source: content/C7-combinatorial-optimization/05-weighted-matchings/01-wmat-opening.md
source_hash: "37a116c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Haritaya bir kez daha bakın. Yollardan BE, BH, DE, DG ve EH 4 km, AB, AH, BC, CD ve CF 5 km, AC ve FG ise 6 km'dir. Bir çiftin eşleri herhangi iki kasabada yaşayabilir. İkisini birleştiren bir yol yoksa öbür kasabalardan geçen en kısa yoldan giderler. Buna göre A ile F'nin uzaklığı, C üzerinden giden yolla 11'dir. Bunlar @sec:gopt-opening içindeki 3. sorunun uzaklıklarıdır.

Okumaya devam etmeden önce iyi bir eşleştirme ve onun neden çok daha iyi olamayacağını gösteren bir gerekçe arayın.

$7 \cdot 5 \cdot 3 \cdot 1 = 105$ eşleştirme vardır. A kasabasının 7 olası eşi, geriye kalan ilk kasabanın 5 olası eşi vardır ve bu böyle sürer. Listeyi gereksiz kılan kısa bir gerekçe şudur. A'nın eşi en az 5 km uzakta yaşar, F'nin eşi de öyle. A ile F eşse 11 km yol giderler. Değillerse iki çiftin her biri en az 5 km gider. Öbür çiftlerin her biri en az 4 km gider, çünkü daha kısa yol yoktur. En küçük toplam $5 + 5 + 4 + 4 = 18$, A ile F eşse $11 + 3 \cdot 4 = 23$ olur. AB, CF, DG ve EH çiftleri 18'e ulaşır.

## Çemberler

Bu gerekçede durumlar var ve seksen kasabada çok daha fazlası olurdu. Bir makinenin ya da bir arkadaşın durumlara ayırmadan kontrol edebileceği bir ispat istiyoruz. Her $v$ kasabasına bir $y_v$ sayısı, yani çemberinin yarıçapını verin. Kural şudur:
$$ y_u + y_v \le d(u, v) \qquad \text{herhangi iki kasaba için: } u \ne v . $$ {#eq:wmat-circles}
Şimdi herhangi bir eşleştirme alın ve kuralı onun dört çifti üzerinden toplayın. Her kasaba tam olarak bir çifttedir. Bu yüzden eşleştirmenin uzunluğu en az sekiz sayının toplamı kadardır.

::: example ex:wmat-towns (Sekiz kasaba)
$y_A = y_F = 3$ ve öbür altı kasaba için $y_v = 2$ alın. Kuralı önce yollar için kontrol edelim.

| yollar | uzunluk | yarıçapların toplamı |
| --- | --- | --- |
| BE, BH, DE, DG, EH | 4 | $2 + 2 = 4$ |
| AB, AH, CF | 5 | $3 + 2 = 5$ |
| BC, CD | 5 | $2 + 2 = 4$ |
| AC, FG | 6 | $3 + 2 = 5$ |

Aralarında yol olmayan iki kasaba, öbür kasabalardan geçen en kısa yolla birleşir. Kuralı bu güzergâhın yolları üzerinden toplayın. Uçlarındaki yarıçaplar bir kez, öbürleri iki kez sayılır ve hiçbir yarıçap negatif değildir. Demek ki kural bu çiftler için de geçerlidir. Hatta orada kesin eşitsizlikle geçerlidir, çünkü arada yarıçapı pozitif olan en az bir kasaba vardır.

Yarıçapların toplamı $2 \cdot 3 + 6 \cdot 2 = 18$'dir. Demek ki en küçük uzunluk 18 km'dir.
:::

Aynı çemberler daha fazlasını söyler. Bir eşleştirmenin uzunluğu ancak kural çiftlerinin her biri için eşitlikle sağlanıyorsa 18 olur. Böyle bir çifte *sıkı* deriz. Sıkı çiftler, tablonun ilk iki satırındaki sekiz yoldur. F kasabası bunlardan yalnızca birindedir, bu yüzden F, C ile eşleşir. O zaman G'ye D kalır. A kasabası B ile ya da H ile, E de bunlardan öbürüyle eşleşir. Demek ki 18 km olan tam olarak iki eşleştirme vardır: AB, CF, DG, EH ve AH, BE, CF, DG. Tek bir çember takımı ikisini de ispatlar ve bir üçüncüsünün olmadığını da ispatlar.

## Problem

::: definition def:wmat-problem (En ucuz mükemmel eşleme) {lean="none: Mathlib has perfect matchings, but no costs on them"}
$G = (V, E)$ bir çizge olsun ve $c \in \mathbb{R}^E$ her ayrıta bir maliyet versin. $c(M) = \sum_{e \in M} c_e$ maliyeti en küçük olan bir $M$ mükemmel eşlemesine **en küçük maliyetli mükemmel eşleme** (minimum cost perfect matching) ya da en ucuz mükemmel eşleme denir.
:::

Bu bölümde çizgelerin paralel ayrıtları olabilir, ama ilmekleri olamaz, çünkü hiçbir eşleme ilmek içermez. Maliyetler negatif olabilir. Köşe sayısı tek olan bir çizgenin mükemmel eşlemesi yoktur. Başka çizgelerin de mükemmel eşlemesi olmayabilir ve bir algoritma bunu fark etmelidir.

Köşe sayısı için $n$, ayrıt sayısı için $m$ yazarız. Örnekte $G$, sekiz kasaba üzerindeki tam çizgedir; $n = 8$ ve $m = 28$'dir. $y_v$ sayıları, bir doğrusal programın dualinin bir çözümüdür. Bu bakışa sonraki kısımda döneceğiz.

::: pitfall pit:wmat-greedy (Önce en yakın çift)
En yakın iki kasabayı, sonra kalanlar arasında en yakın ikisini birleştirmek ve böyle sürdürmek çekicidir. Düz bir yol üzerinde 0, 3, 5 ve 8. kilometrelerde dört kasaba alın. En yakın çift 3 ve 5'tir; uzaklıkları 2 km'dir. O zaman 0 ve 8 kalır; uzaklıkları 8 km'dir ve toplam 10 olur. 0, 3 ve 5, 8 çiftlerinin toplamı ise 6'dır. İlk seçim ucuz göründü ve ikincisini pahalı yaptı.
:::

Çemberlerle bir ispat her zaman var mıdır? Bir doğru üzerindeki kasabalar için vardır: 2, 1, 1 ve 2 yarıçapları kuralı sağlar ve toplamları 6'dır. @exr:wmat-four-towns alıştırmasında başka dört kasaba için çemberler bulacaksınız. Ama birbirinden çok uzakta, üçer kasabalık iki gruba bakın. Bir çiftin gruplar arasındaki büyük boşluğu geçmesi gerekir ve küçük çemberler bu boşluğu görmez. Buna @sec:wmat-dual içinde döneceğiz.

::: check chk:wmat-opening
1. A'ya 4, F'ye 3 ve bütün öbür kasabalara 2 yarıçapını verin. Hangi kurallar bozulur?
2. AB yolunun 1 km uzadığını varsayın. Örneğin çemberleri hâlâ bir şey ispatlar mı? Şimdi hangi eşleştirmeler 18 km'dir?
3. On kasabanın kaç eşleştirmesi vardır?
4. Kuralı bir eşleştirmenin çiftleri üzerinden toplayan gerekçede bir yarıçap neden negatif olabilir? Örnek, hiçbir yarıçapın negatif olmadığını nerede kullandı?
:::
