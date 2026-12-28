---
title: Satranç tahtası boyaması
source: content/D11-olympiad-combinatorics/08-colouring-tiling/01-tile-chessboard.md
source_hash: "ad56346b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki bir tahta, kareli kâğıt üzerine çizilir. Kâğıdın kareleri hücrelerdir ve $(x, y)$ hücresi, sol alt köşesi $(x, y)$ noktasında olan birim karedir; burada $x$ ve $y$ tam sayılardır. Böylece $x$ sütunları soldan, $y$ satırları alttan sayar ve ikisi de 0'dan başlar. $m \times n$ tahtanın $m$ satırı ve $n$ sütunu vardır: $0 \le x < n$ ve $0 \le y < m$ olan $(x, y)$ hücrelerinin kümesidir.

## Tahtalar ve döşemeler

::: definition def:tile-tiling (Döşeme)
Tahta, hücrelerden oluşan sonlu bir kümedir. Şekil de hücrelerden oluşan sonlu bir kümedir. Bir şeklin karosu, o şeklin başka bir yere taşınmış, problem izin veriyorsa döndürülmüş ya da yansıtılmış bir kopyasıdır. Bir şekil kümesi verilsin. Bu şekillerin $B$'nin alt kümesi olan, ikişer ikişer ayrık olan ve birlikte $B$'yi örten karolarından oluşan bir kümeye, $B$ tahtasının bu şekillerle bir **döşeme**si (tiling) denir.
:::

::: lean def:tile-tiling
:::

Yani bir döşemenin karoları tahtanın bir [[partition|bölüntüsünü]] oluşturur. Domino, bir kenarı ortak iki hücreden oluşan bir şekildir ve domino döşemesi, iki yönden herhangi birinde duran dominolarla yapılan bir döşemedir. $B$ tahtasının ızgara çizgesinin köşeleri $B$'nin hücreleridir ve bir kenarı ortak olan iki hücre arasında bir ayrıt vardır. $B$'nin bir domino döşemesi, bu çizgenin bir [[perfect-matching|mükemmel eşlemesi]] ile aynı şeydir. Her domino, eşlemenin bir ayrıtıdır.

$x + y$ çiftse $(x, y)$ hücresini koyu, tek sayıysa açık renge boyayın. Bu, satranç tahtası boyamasıdır ve $(0, 0)$ köşesi koyudur. Bir kenarı ortak olan iki hücre bir koordinatta 1 farklıdır, bu yüzden renkleri farklıdır. Çizge diliyle, renkler ızgara çizgesini iki parçaya ayırır ve çizge [[bipartite-graph|iki parçalıdır]].

::: proposition prop:tile-balance (Dominolar renkleri dengeler)
Bir tahta dominolarla döşenebiliyorsa, koyu hücre sayısı açık hücre sayısına eşittir.
:::

::: proof
Her domino, bir kenarı ortak olan iki hücreyi örter: biri koyu, biri açık. $t$ dominoluk bir döşeme $t$ koyu ve $t$ açık hücreyi örter ve bunlar tahtanın bütün hücreleridir.
:::

::: lean prop:tile-balance
:::

::: example ex:tile-mutilated (Kesilmiş satranç tahtası)
@fig:tile-opening içindeki gibi, $8 \times 8$ tahtadan $(0, 0)$ ve $(7, 7)$ hücrelerini çıkarın. İkisinin de koordinat toplamı çifttir, yani ikisi de koyudur. Tahtada her renkten 32 hücre vardı, bu yüzden 30 koyu ve 32 açık hücre kalır. @prop:tile-balance gereğince hiçbir domino döşemesi yoktur.
:::

Bu ispat, bir **boyama argümanı**nın (colouring argument) tipik örneğidir. Tahtanın hücrelerini boyayın. Her karonun sabit bir biçimde katkıda bulunduğu bir nicelik bulun; burada bu, koyu hücre sayısından açık hücre sayısının çıkarılmasıdır ve her domino için 0'dır. Döşenmiş bir tahtada bu niceliğin ne olması gerektiğini bulmak için karolar üzerinden toplayın. Tahtanın değeri başkaysa tahta döşenemez. Bu nicelik, Bölüm 2 anlamında bir değişmezdir: bir karo daha koymak, örtülen ile bir döşemenin gerektireceği arasındaki farkı değiştirmez.

Bir boyama argümanı bir döşemenin olmadığını ispatlar. Bir döşemenin var olduğunu ispatlayamaz. $(0, 1)$, $(1, 0)$, $(1, 1)$, $(2, 1)$, $(2, 2)$, $(3, 1)$ altı hücreli tahtasında üç koyu ve üç açık hücre vardır ama domino döşemesi yoktur. $(1, 0)$ hücresinin tek komşusu $(1, 1)$'dir, bu yüzden döşeme bu iki hücreyi bir dominoyla örtmelidir. O zaman $(0, 1)$ hücresinin boş komşusu kalmaz. Boyama koşulu sağlandığında soru açık kalır ve bir yapı ya da başka bir argüman karar vermelidir.

## Gomory teoremi

İki hücresi çıkarılmış satranç tahtası için boyama cevabın tamamını verir. İki hücrenin rengi aynıysa @prop:tile-balance döşemeyi yasaklar. Renkleri farklıysa her zaman bir döşeme vardır. R. E. Gomory, tek bir kapalı yolla bir ispat buldu ve R. Honsberger bunu 1973'te yayımladı [@honsberger1973].

::: theorem thm:tile-gomory (Gomory)
$8 \times 8$ tahtadan bir koyu ve bir açık hücre çıkarın. Geriye kalan 62 hücre dominolarla döşenebilir.
:::

::: proof
Tahtada, @fig:tile-gomory içindeki solda gösterildiği gibi yürüyün. $(0, 0)$'dan başlayın ve alt satır boyunca sağa doğru $(7, 0)$'a gidin. Sonra 1'den 7'ye kadar sütunlarda ileri geri gidin: 1. satır boyunca sola, 2. satır boyunca sağa ve böylece $(1, 7)$'de biten 7. satıra kadar. Sonra 0. sütun boyunca $(0, 7)$'den $(0, 1)$'e inin ve $(0, 0)$'a geri adım atın. Bu $c_0, c_1, \dots, c_{63}$ kapalı yolu 64 hücrenin her birini bir kez ziyaret eder ve yolda yan yana olan herhangi iki hücrenin, $c_{63}$ ve $c_0$ dahil, bir kenarı ortaktır. D1 Bölüm 10'un terimleriyle bu, ızgara çizgesinin bir [[hamiltonian-cycle|Hamilton döngüsüdür]].

Yolda komşu olan hücrelerin renkleri farklıdır, bu yüzden renkler yol boyunca dönüşümlü gelir. Çıkarılan hücreler $i < j$ olmak üzere $c_i$ ve $c_j$ olsun. Renkleri farklıdır, bu yüzden $j - i$ tek sayıdır. Yol iki parçaya ayrılır: $j - i - 1$ hücreli $c_{i+1}, \dots, c_{j-1}$ ve $64 - (j - i) - 1$ hücreli $c_{j+1}, \dots, c_{63}, c_0, \dots, c_{i-1}$. İki sayı da çifttir ve bir parça boş olabilir. Her parçayı bir uçtan başlayarak ardışık ikililere ayırın. Her ikilinin bir kenarı ortaktır, yani bir dominodur ve bu dominolar, @fig:tile-gomory içindeki sağda gösterildiği gibi, $c_i$ ve $c_j$ olmayan tahtayı döşer.
:::

::: figure fig:tile-gomory {fig=d11-tile-gomory}
Gomory'nin ispatı. Solda: 64 hücrenin hepsinden geçen kapalı bir yol. Renkleri farklı olan çıkarılmış $(2, 1)$ ve $(5, 5)$ hücreleri yolu, her biri çift sayıda hücre içeren düz çizgili bir parçaya ve kesikli çizgili bir parçaya böler. Sağda: iki parçadan kesilen 31 domino.
:::

İspat, tahta hakkında iki olguyu kullanır: ızgara çizgesinin bütün hücrelerden geçen kapalı bir yolu vardır ve renkler her yol boyunca dönüşümlü gelir. İlk olgu, $m$ çift ve $n \ge 2$ olan her $m \times n$ tahtası için geçerlidir, bu yüzden Gomory teoremi bu tahtalar için de geçerlidir (@exr:tile-gomory-general). Hücre sayısı tek sayı olan bir tahtada bütün hücrelerden geçen kapalı bir yol yoktur, çünkü renkler onun çevresinde dönüşümlü gelir.

::: check chk:tile-chessboard
1. $(0, 0)$ ve $(0, 7)$ hücreleri çıkarılmış $8 \times 8$ tahta dominolarla döşenebilir mi? $(0, 0)$ ve $(2, 6)$ çıkarılmış tahta döşenebilir mi?
2. @thm:tile-gomory ispatında $c_0, \dots, c_9$ hücrelerini listeleyin ve @fig:tile-gomory içindeki çıkarılmış $(2, 1)$ ve $(5, 5)$ hücreleri için $i$ ve $j$ değerlerini bulun.
3. Çıkarılan iki hücrenin rengi aynı olduğunda ispat neden işe yaramaz?
:::
