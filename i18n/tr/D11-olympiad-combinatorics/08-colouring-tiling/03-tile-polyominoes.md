---
title: Poliominolar
source: content/D11-olympiad-combinatorics/08-colouring-tiling/03-tile-polyominoes.md
source_hash: "b9a12a68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Domino ve çubuklar, büyük bir ailenin ilk üyeleridir. S. W. Golomb bu aileye 1954'te ad verdi ve onu boyamalarla inceledi [@golomb1954]. Bu konudaki kitabı hâlâ standart kaynaktır [@golomb1994].

::: definition def:tile-polyomino (Poliomino)
Bağlantılı, sonlu ve boş olmayan bir hücre kümesine **poliomino** (polyomino) denir. Bağlantılı olmak şu demektir: kümenin herhangi iki hücresi, kümenin hücrelerinden oluşan ve ardışık hücrelerinin ortak bir kenarı olduğu bir diziyle birleştirilebilir. $k$ hücreli bir poliomino bir $k$-ominodur.
:::

::: lean def:tile-polyomino
:::

Bir kaydırma, bir döndürme ya da bir yansıma iki poliominodan birini ötekine götürüyorsa, bu iki poliomino aynı şekil sayılır. Tek bir monomino vardır, o da tek hücredir, ve tek bir domino vardır. İki tromino vardır: üç hücrelik düz çubuk ve L-tromino. Beş tetromino vardır: dörtlük çubuk, $2 \times 2$ kare, T, L ve S. On iki pentomino vardır. $k$-omino sayısı $k$ ile birlikte hızla büyür ve bu sayı için bilinen bir formül yoktur.

## Kenarı 2'nin kuvveti olan bir tahtada L-trominolar

$2^n \times 2^n$ hücreli bir tahtada $4^n$ hücre vardır ve $4^n - 1$ sayısı 3'e bölünür. Bu yüzden bir hücre çıkarıldıktan sonra hücreler üçerli sayılabilir. Sonraki teorem, çıkarılan hücre nerede olursa olsun L-trominoların her zaman yerleştiğini söyler.

::: theorem thm:tile-tromino (Golomb)
Her $n \ge 0$ için, herhangi bir hücresi çıkarılmış $2^n \times 2^n$ tahta L-trominolarla döşenebilir.
:::

::: proof
$n$ üzerinden [[proof-by-induction|tümevarımla]] ilerleyelim. $n = 0$ için tahtadan hücresi çıkarılınca geriye boş küme kalır ve boş döşeme kümesi onu döşer. $n \ge 1$ olsun ve önermenin $n - 1$ için doğru olduğunu varsayalım. Tahtayı, @fig:tile-tromino içindeki solda görüldüğü gibi, her biri $2^{n-1} \times 2^{n-1}$ hücreli dört çeyreğe kesin. Çıkarılan hücre bir çeyreğin içindedir. Tahtanın ortasındaki dört hücre, her çeyrekten bir tane, bir $2 \times 2$ kare oluşturur. Bunlardan üçü diğer üç çeyreğin içindedir ve bu üç hücre bir L-tromino oluşturur. Bu trominoyu yerleştirin. Şimdi her çeyrekte tek bir hücre eksiktir: bir çeyrekte çıkarılan hücre, diğer çeyreklerin her birinde ise ortadaki trominonun bir hücresi. Tümevarım varsayımı gereğince her çeyrek, eksik hücresi dışında L-trominolarla döşenebilir. Bu döşemeler ve ortadaki tromino, tahtayı çıkarılan hücre dışında döşer.
:::

::: figure fig:tile-tromino {fig=d11-tile-tromino}
$8 \times 8$ tahtada $(1, 6)$ hücresi çıkarılmışken L-trominolar için tümevarım. Solda: dört çeyrek ve çıkarılan hücrenin bulunmadığı üç çeyrekteki ortadaki tromino. Sağda: tümevarımın kurduğu, 63 hücrenin 21 L-trominoyla döşenmesi; ortadaki tromino gölgelidir.
:::

İspat aynı zamanda bir algoritmadır. Bir tromino yerleştirir ve kenarı yarı uzunlukta olan dört tahta için kendini çağırır. @fig:tile-tromino içindeki resmi çizen program bu ispatı izler ve $8 \times 8$ tahtanın 64 hücresinin her biri çıkarılan hücre olarak seçilerek sonucu kontrol eder. Diğer tahtalarda sonuç, çıkarılan hücrenin yerine bağlıdır ve boyamalar hangi yerlerin işe yaramadığını gösterir (@exr:tile-tromino-five).

## T-tetrominolar

Satranç tahtası boyamasında bir T-tetromino, @fig:tile-t-tetromino içindeki solda görüldüğü gibi, bir renkten üç hücreyi, diğer renkten bir hücreyi kaplar. Yani renkleri dengelemez ve tahtanın dengesi artık karo sayısı üzerine bir koşul verir.

::: proposition prop:tile-t-tetromino (T-tetrominolar çiftler hâlinde gelir)
$m \times n$ tahta T-tetrominolarla döşenebiliyorsa, karo sayısı çifttir ve $8$, $mn$ sayısını böler.
:::

::: proof
Her parça 4 hücre kaplar, bu yüzden $4 \mid mn$ olur ve $mn$ çifttir. $mn$ çift olan bir tahtada koyu ve açık hücre sayıları eşittir: $n$ çiftse her satırda her renkten $n/2$ hücre vardır, $m$ çiftse aynısı her sütun için geçerlidir. $p$ karo üç koyu hücreyi, $q$ karo üç açık hücreyi kaplasın. Koyu hücrelerin sayısı $3p + q$, açık hücrelerin sayısı $p + 3q$ olur. Bunlar eşittir, yani $p = q$ ve karo sayısı $p + q = 2p$ çifttir. Tahtada $4 \cdot 2p = 8p$ hücre vardır.
:::

::: figure fig:tile-t-tetromino {fig=d11-tile-t-tetromino}
Satranç tahtası boyamasında T-tetrominolar. Solda: T'nin dört konumu; her biri bir renkten üç, diğer renkten bir hücre kaplar. Sağda: $4 \times 4$ tahtanın dört T-tetrominoyla döşenmesi. Her karonun orta hücresindeki sayı, o karonun koyu hücre sayısıdır: iki karoda 3, iki karoda 1 vardır.
:::

Bu yüzden $10 \times 10$ tahta, 4 sayısı 100'ü böldüğü hâlde T-tetrominolarla döşenemez, $4 \times 6$ tahta da döşenemez. Gerçek daha güçlüdür: D. W. Walkup 1965'te T-tetrominoların $m \times n$ tahtayı ancak ve ancak 4 hem $m$'yi hem $n$'yi bölüyorsa döşediğini ispatladı [@walkup1965]. Koşul yeterlidir, çünkü @fig:tile-t-tetromino içindeki $4 \times 4$ döşeme tekrarlanabilir. Koşulun gerekli olduğunun ispatı, karoların kenarları boyunca ilerleyen daha uzun bir argümandır ve @prop:tile-t-tetromino onun yalnızca ilk adımıdır.

::: check chk:tile-polyominoes
1. Beş tetrominoyu çizin ve her birinin satranç tahtası boyamasına yerleştirildiğinde kaç koyu hücre kapladığını söyleyin.
2. @thm:tile-tromino ispatında, $(3, 0)$ hücresi çıkarılmış $4 \times 4$ tahta için ortadaki tromino hangi üç hücreyi kaplar?
3. $4 \times 6$, $4 \times 8$ ve $6 \times 8$ tahtalarından hangileri @prop:tile-t-tetromino koşulunu sağlar? Bunlardan hangileri T-tetrominolarla döşenebilir?
:::
