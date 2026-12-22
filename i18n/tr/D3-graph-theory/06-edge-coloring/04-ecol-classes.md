---
title: Birinci sınıf ve ikinci sınıf
source: content/D3-graph-theory/06-edge-coloring/04-ecol-classes.md
source_hash: "6af33fe2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Vizing teoremine göre $\chi'(G)$ iki değerden birini alır. Bu durum basit çizgeleri iki sınıfa ayırır.

::: definition def:ecol-class (Birinci sınıf ve ikinci sınıf)
En az bir ayrıtı olan basit bir $G$ çizgesi, $\chi'(G) = \Delta(G)$ ise **birinci sınıf** (class one), $\chi'(G) = \Delta(G) + 1$ ise **ikinci sınıf** (class two) çizgedir.
:::

::: lean def:ecol-class
:::

İki parçalı çizgeler @thm:ecol-konig gereğince birinci sınıftır. @prop:col-round-robin gereğince $K_n$, $n$ çift ise birinci sınıf, $n$ tek sayı ise ikinci sınıftır. Uzunluğu tek sayı olan döngüler ikinci sınıftır. $r$-düzenli bir çizge, ancak ve ancak 1-faktörizasyonu varsa birinci sınıftır, çünkü $r$ renkli bir ayrıt boyamasının her renk sınıfı o zaman bir mükemmel eşlemedir.

## Fazla ayrıt

İkinci sınıf olmanın en basit nedeni bir sayımdır. $n$ köşeli bir çizgede bir eşlemenin en çok $\lfloor n/2 \rfloor$ ayrıtı vardır.

::: definition def:ecol-overfull (Aşırı dolu çizge)
$n$ köşeli ve $m$ ayrıtlı bir $G$ çizgesi, $m > \Delta(G) \lfloor n/2 \rfloor$ ise **aşırı dolu çizge** (overfull graph) olarak adlandırılır.
:::

::: lean def:ecol-overfull
:::

Aşırı dolu bir çizgenin köşe sayısı tek sayıdır, çünkü çift $n$ için derecelerin toplamı $2m \le \Delta n$ verir.

::: theorem thm:ecol-overfull (Aşırı dolu çizgeler ikinci sınıftır) {lean="none: needs the chromatic index and a count of color classes; the proof is long"}
$G$ basit bir çizge olsun. $G$'nin, $\Delta(H) = \Delta(G)$ olan ve aşırı dolu olan bir $H$ alt çizgesi varsa $G$ ikinci sınıftır. Özel olarak, köşe sayısı tek sayı olan her düzenli çizge ikinci sınıftır.
:::

::: proof
$G$'nin $\Delta(G)$ renkli bir ayrıt boyaması, $H$'nin $\Delta(H)$ renkli bir boyamasına kısıtlanır. Renk sınıfları $H$'nin $\Delta(H)$ eşlemesidir ve her birinde en çok $\lfloor n_H/2 \rfloor$ ayrıt vardır. Bunlar en çok $\Delta(H) \lfloor n_H/2 \rfloor$ ayrıtı kapsayabilir ve bu sayı $H$'nin ayrıt sayısından azdır. İkinci iddia için, köşe sayısı $n$ tek sayı olan $r$-düzenli bir çizgenin $rn/2 > r(n-1)/2$ ayrıtı vardır, dolayısıyla aşırı doludur.
:::

@fig:ecol-overfull iki aşırı dolu çizgeyi gösteriyor. İkincisi düzenli değildir.

::: figure fig:ecol-overfull {fig=d3-ecol-overfull width=0.65}
Beş köşeli iki aşırı dolu çizge, dolayısıyla eşlemelerin en çok iki ayrıtı vardır. $K_5$ için $\Delta = 4$'tür ve ayrıt sayısı 10'dur. Bir ayrıtının altbölüntüsü alınmış $K_4$ için $\Delta = 3$'tür ve ayrıt sayısı 7'dir.
:::

İkinci sınıf birçok çizge aşırı doludur ya da aynı en büyük dereceye sahip aşırı dolu bir alt çizge içerir. Petersen çizgesi aşırı dolu değildir: $n = 10$, $\Delta = 3$ ve $15 = 3 \cdot 5$ ayrıtı vardır. Başka bir argüman gerekir.

## Petersen çizgesi

Bölüm 3, Petersen çizgesinin 1-faktörizasyonunun olmadığını vaat etmişti. Kübik bir çizge, ancak ve ancak 1-faktörizasyonu varsa birinci sınıftır.

::: theorem thm:ecol-petersen-class-two (Petersen çizgesi ikinci sınıftır) {lean="none: D1 has the Petersen graph, but a check of all edge colorings with three colors by decide is too slow"}
$P$ Petersen çizgesi için $\chi'(P) = 4$'tür.
:::

::: proof
$P$'nin üç renkli bir ayrıt boyaması olduğunu varsayalım. Her renk sınıfı bir eşlemedir. Her köşenin derecesi 3'tür ve üç rengin hepsiyle karşılaşır, dolayısıyla her sınıf bir mükemmel eşlemedir. İki sınıfın birleşimi 2-düzenli bir kapsayan alt çizgedir ve döngüleri iki renk arasında dönüşümlü gider, bu yüzden bu döngüler çift uzunluktadır.

Şimdi $P$'nin 2-düzenli herhangi bir kapsayan $Q$ alt çizgesini alalım. $Q$, toplam 10 köşesi olan ayrık döngülerin birleşimidir. Petersen çizgesinin çevresi 5 olduğundan uzunluğu 3 ya da 4 olan döngüsü yoktur (@exr:vcol-petersen-girth). Hamilton çizgesi olmadığından uzunluğu 10 olan döngüsü de yoktur (@thm:ham-petersen). Uzunluğu 6 ya da daha çok olan bir döngü, diğer döngüler için en çok 4 köşe bırakır ve bu çok azdır. Dolayısıyla $Q$, uzunluğu 5 olan, yani uzunluğu tek sayı olan iki döngüden oluşur. Bu, ilk paragrafla çelişir.
:::

@exr:ecol-petersen-parity, parite sayımıyla ikinci bir ispat verir. `examples/D3/edgecolor` içindeki arama sonucu doğrular: `ChromaticIndex`, 15 ayrıtı üç renkle boyamanın bütün yollarını dener ve hiçbir ayrıt boyaması bulamaz.

## Snarklar

Köprüsü olan kübik bir çizgenin 1-faktörizasyonu yoktur (@prop:fctr-bridge-no-matching), dolayısıyla sıkıcı bir nedenle ikinci sınıftır. Köprüsüz ve ikinci sınıf olan kübik çizgeler seyrektir ve bir adları vardır.

::: definition def:ecol-snark (Snark)
Köprüsü olmayan ve ikinci sınıf olan kübik bir çizgeye **snark** denir.
:::

::: lean def:ecol-snark
:::

Petersen çizgesi en küçük snarktır. Bazı yazarlar, daha küçük snarklardan bariz yollarla elde edilenleri dışlamak için çevrenin en az 5 olmasını ve daha fazla bağlantılılık da ister. J. Petersen kendi çizgesini 1898'de bu amaçla buldu [@petersen1898]. Köprüsüz bir kübik çizgenin üç ayrık mükemmel eşlemesi olmayabileceğini gösterdi, oysa onun teoremine göre (@thm:match-petersen) bir tane vardır. On yıllar boyunca az sayıda snark biliniyordu. R. Isaacs 1975'te sonsuz aileler kurdu [@isaacs1975] ve M. Gardner 1976'da bunlara, Lewis Carroll'ın bir şiirindeki bulunması zor yaratığın adını verdi.

@sec:ecol-tait gereğince dört renk teoremi, hiçbir snarkın düzlemsel olmadığını söyler. Snarkları tanımak da zordur.

::: theorem thm:ecol-holyer (Holyer) {lean="none: NP-completeness needs a model of computation and reductions, which Mathlib does not have"}
Kübik bir çizgenin üç renkli bir ayrıt boyamasının olup olmadığına karar verme problemi NP-tamdır.
:::

I. Holyer bunu 1981'de sağlanabilirlik problemine bir indirgemeyle ispatladı [@holyer1981]. Dolayısıyla bir çizgenin sınıfına polinom zamanda karar veren bilinen bir algoritma yoktur ve $P = NP$ değilse böyle bir algoritma da yoktur. Vizing teoremi en iyisinden en çok bir fazla renkli bir boyama verir ve Misra-Gries algoritması bunu hızla bulur. Zor olan son renktir.

::: check chk:ecol-classes
1. Dış döngüsünde beş köşesi ve bir merkezi olan $W_5$ tekerlek çizgesi birinci sınıf mıdır, ikinci sınıf mıdır? $W_4$ için ne söylenebilir?
2. $K_{2n+1}$ çizgesinden herhangi $n - 1$ ayrıt çıkarılınca aşırı dolu bir çizge kaldığını gösterin.
3. $K_4$ aşırı dolu mudur? $K_4$ hangi sınıftandır ve bir ayrıtının altbölüntüsü alınmış $K_4$ hangi sınıftandır?
:::
