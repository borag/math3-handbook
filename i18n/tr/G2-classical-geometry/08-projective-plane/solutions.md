---
title: Çözümler
source: content/G2-classical-geometry/08-projective-plane/solutions.md
source_hash: "45cf08b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rpp-perspective
1. Doğru $y = 3x - 7$ olduğundan sonsuzdaki noktası eğimi $3$ olan sınıftır. $y = 3x + b$ biçimindeki bütün doğrular bu noktadan geçer.
2. $(2, -1, 1)$ ile gerilen doğru. Düzlem $x + y - z = 0$.
3. Düşey doğruların sonsuzdaki noktası, yani $O$'dan geçen ve yönü $(0, 1, 0)$ olan doğru.
:::

::: answer chk:rpp-homogeneous
1. $(1, 2, 3) \times (1, 1, 1) = (-1, 2, -1)$ olduğundan doğru $[1 : -2 : 1]$'dir, yani $x - 2y + z = 0$.
2. Evet. Determinant $1 \cdot (1 - 3) + 1 \cdot (2 - 0) = 0$'dır. Gerçekten de $(2, 1, 3) = 2(1, 0, 1) + (0, 1, 1)$.
3. $[b : -a : 0] = [-3 : -2 : 0] = [3 : 2 : 0]$.
:::

::: answer chk:rpp-axioms
1. Her doğruda $6$ nokta vardır ve düzlemde $25 + 5 + 1 = 31$ nokta vardır.
2. $100$ ve $011$ noktalarından geçen doğru, bunların toplamı $111$'i de içerir. Bu doğru, $100$ köşesinden çıkan kenarortaydır.
3. Afin düzlemin mertebesi $5$'tir, bu yüzden genişletilmiş düzleminin $31$ noktası ve $31$ doğrusu vardır.
:::

::: answer chk:rpp-duality
1. Birbirinden farklı herhangi iki doğru tek bir noktada kesişir. Bu P2'dir.
2. Dual, tam dörtgendir: $4$ nokta ve $6$ doğru vardır, her noktadan $3$ doğru geçer ve her doğru üzerinde $2$ nokta bulunur.
3. $x_1 + x_3 = 0$ koşulunu sağlayan $x$ noktaları: $010$, $101$ ve $111$.
:::

::: answer chk:rpp-desargues-pappus
1. On nokta: $O$, altı köşe, $P$, $Q$, $R$. On doğru: $AA'$, $BB'$, $CC'$, altı kenar ve $PQR$ doğrusu.
2. $P = [a - b] = [1 : -1 : 0]$.
3. Burada $ij = k$ ve $k^{-1} = -k$ olduğundan $-(ij)^{-1} = k$. Ayrıca $ji = -k$ ve $(-k)^{-1} = k$ olduğundan $-(ji)^{-1} = -k$. $k$ ve $-k$ eğimleri, ispatın söylediği gibi farklıdır.
:::

::: answer chk:rpp-topology
1. Karşıt nokta $(-\frac{3}{5}, -\frac{4}{5})$.
2. Evet: $z = 0$'ın tümleyeni $\mathbb{R}^2$ haritasıdır ve $y = 0$ onu $y > 0$ ile $y < 0$ olarak ikiye böler. Hayır: $\mathbb{RP}^2$ içinde bir taraftan öbür tarafa giden yol, @prop:rpp-line-not-separating gereğince $z = 0$ doğrusundan geçebilir.
3. $9 + 16 > 1$ olduğundan $[3 : 4 : 1]$ dışarıdadır. $1 > 0$ olduğundan $[1 : 0 : 0]$ da dışarıdadır. Bu nokta sonsuzdaki doğru üzerindedir ve o doğru koniğin dışındadır.
:::

::: answer chk:rpp-compute
1. $3$'ün $5$ modülündeki tersi $2$'dir, bu yüzden vektör $(4, 8, 6) = (4, 3, 1)$ olur.
2. $(1, 2, 1) \times (3, 0, 1) = (2, 2, -6) = (2, 2, 4)$. $4$'ün tersi $4$'tür, bu yüzden doğru $(3, 3, 1)$'dir, yani $3x + 3y + z = 0$.
3. Her doğruda ortak noktadan başka $5$ nokta vardır ve her doğru üzerinde $5 \cdot 4 \cdot 3 = 60$ sıralı üçlü vardır, bu yüzden $60^2 = 3600$.
:::

## Alıştırmalar

::: solution exr:rpp-join-example
$(1, 2, 1) \times (0, 1, 3) = (5, -3, 1)$ olduğundan doğru $5x - 3y + z = 0$'dır. Bu doğru $z = 0$ ile $(5, -3, 1) \times (0, 0, 1) = (-3, -5, 0)$ noktasında, yani $[3 : 5 : 0]$ noktasında kesişir.
:::

::: solution exr:rpp-infinity-example
Doğru $2x - y + 1 = 0$'dır, bu yüzden sonsuzdaki noktası $[-1 : -2 : 0] = [1 : 2 : 0]$'dır. Bu noktadan geçen diğer doğrular, $b \ne 1$ olmak üzere $y = 2x + b$ doğrularıdır.
:::

::: solution exr:rpp-f5-count
$31$ nokta ve $31$ doğru vardır. Her doğruda $6$ nokta vardır ve düzlemin noktalarından $6$ tanesi $z = 0$ üzerindedir: $x$'in beş değeri için $[x : 1 : 0]$ noktaları ve $[1 : 0 : 0]$.
:::

::: solution exr:rpp-dual-pappus
$L \ne M$ iki nokta olsun ve $o$, $LM$ doğrusu olsun. $a_1$, $a_2$, $a_3$, $L$'den geçen birbirinden farklı doğrular, $b_1$, $b_2$, $b_3$ de $M$'den geçen birbirinden farklı doğrular olsun ve hepsi $o$'dan farklı olsun. $i \ne j$ için $c_{ij}$, $a_i \cap b_j$ ve $a_j \cap b_i$ noktalarından geçen doğru olsun. O zaman $c_{12}$, $c_{13}$, $c_{23}$ doğruları aynı noktadan geçer. Bu, $\mathbf{P}^2(F)$ içinde geçerlidir, çünkü $\mathbf{P}^2(F)$'nin duali $\mathbf{P}^2(F)$'dir.
:::

::: solution exr:rpp-order-two
$\Pi$'nin mertebesi $2$ olsun ve bir $\ell$ doğrusunu çıkaralım. @thm:rpp-affine-completion gereğince geri kalan, $4$ noktalı bir afin düzlemdir ve her doğrusunda $2$ nokta vardır. $6$ doğrusu noktaların bütün ikilileridir, yani bu düzlem, noktaların adları farkıyla, Bölüm 1'deki dört noktalı modeldir. Teoremin 2. maddesi gereğince $\Pi$, dört noktalı modelin genişletilmiş düzlemine izomorftur. Aynısı Fano düzlemi için de geçerlidir, bu yüzden $\Pi$, Fano düzlemine izomorftur.
:::

::: solution exr:rpp-affine-minus-line
Yapıya $A$ diyelim. $\ell$'den farklı her $m$ doğrusu $\ell$ ile bir noktada kesişir, bu yüzden $m$ en az iki nokta korur ve iki noktayı paylaşan doğrular eşittir. Böylece I1 ve I2, P1'den çıkar. I3 için, P3'teki dört noktanın en çok ikisi $\ell$ üzerindedir. En fazla biri üzerindeyse üçü kalır. $\ell = CD$ ise, @thm:rpp-counts ispatındaki gibi $A$, $B$ ve ne $AB$ ne de $CD$ üzerinde olan $X = AC \cap BD$ noktasını alın.

$m, m' \ne \ell$ olan iki doğru, $\Pi$ içindeki ortak noktaları $\ell$ üzerindeyse $A$ içinde paraleldir. $P$, $A$'nın $m$ üzerinde olmayan bir noktası ve $X = m \cap \ell$ olsun. $P$'den geçen bir doğru ancak ve ancak $X$'ten geçiyorsa $m$'ye paraleldir, yani tek paralel $PX$'tir. İzomorfizma için, $m$'nin sınıfını $m \cap \ell$ noktasına gönderin. Bu, sınıflardan $\ell$'nin noktalarına birebir örten bir dönüşümdür, çünkü $\ell$'nin her noktası $\ell$'den farklı bir doğru üzerindedir. Sonsuzdaki doğruyu $\ell$'ye, her $\bar{m}$'yi $m$'ye gönderir.
:::

::: solution exr:rpp-desargues-special
$A' = 2A$, $B' = 3B$ ve $C' = 2C$ olduğundan $A'$, $B'$, $C'$ sırasıyla $OA$, $OB$, $OC$ doğruları üzerindedir. $AB$ ve $A'B'$ doğruları $x + y = 1$ ve $3x + 2y = 6$'dır ve $P = (4, -3)$ noktasında kesişir. $AC$ ve $A'C'$ doğruları $x = 1$ ve $x = 2$'dir ve sonsuzdaki $Q = [0 : 1 : 0]$ noktasında kesişir. $BC$ ve $B'C'$ doğruları $y = 1$ ve $x + 2y = 6$'dır ve $R = (4, 1)$ noktasında kesişir. Üçü de $[1 : 0 : -4]$ olan $x = 4$ doğrusu üzerindedir.
:::

::: hint exr:rpp-f7-pappus
Lines ve LineOf kullanın. Her doğruda $8$ nokta vardır ve bunların $7$ tanesi iki doğrunun ortak noktasının dışındadır, bu yüzden bir doğru çifti $(7 \cdot 6 \cdot 5)^2 = 44\,100$ sıralı konfigürasyon verir. $\binom{57}{2} = 1596$ doğru çifti vardır, yani toplam $70\,383\,600$ konfigürasyon. Her biri birkaç mikrosaniye sürer.
:::

::: hint exr:rpp-desargues-lift
$S$, $O$, $B$, $B'$ ve $B''$ noktaları aynı düzlemdedir: $S$ ile $OB$ doğrusundan geçen düzlem. Bu yüzden $OB''$ ve $SB'$ doğruları kesişir. $AB''C$ ve $A'B'''C'$ üçgenleri $O$'dan perspektiftir ve düzlemleri birbirinden ve $w = 0$ düzleminden farklıdır. $S$'den izdüşüm, $B''$'yü $B$'ye, $B'''$'yü $B'$'ye gönderir ve $w = 0$'ın noktalarını sabit tutar. Doğruları doğrulara gönderir, bu yüzden önermedeki doğrusal üç noktayı $P$, $Q$ ve $R$'ye gönderir.
:::

::: solution exr:rpp-moulton-fails
$OA$, $OB$, $OC$ doğruları $x = -2$, $y = 2x + 5$ ve $y = \frac{2}{3}x + \frac{7}{3}$'tür. Bunların eğimi negatif değildir, bu yüzden sıradan doğrulardır ve $A'$, $B'$, $C'$ noktalarını içerir. $AB$, $A'B'$, $AC$, $A'C'$ doğrularının eğimleri $\frac{3}{2}$, $\frac{5}{4}$, $\frac{1}{3}$, $0$'dır, bu yüzden bunlar da sıradandır ve $P = (6, 14)$ ile $Q = (4, 4)$, $\mathbb{R}^2$'deki gibidir.

$BC$ doğrusunun eksenin üstünde eğimi $-2$'dir ve ekseni $x = \frac{5}{2}$'de keser. $B'C'$ doğrusunun eğimi $-10$'dur ve ekseni $x = \frac{29}{10}$'da keser. Eksenin üstünde kesişmezler, çünkü sıradan doğrular $(3, -1)$'de kesişir. Eksenin altında $y = -(x - \frac{5}{2})$ ve $y = -5(x - \frac{29}{10})$ olurlar ve $R = (3, -\frac{1}{2})$'de kesişirler. $P$ ve $Q$'dan geçen Moulton doğrusunun eğimi $5$'tir, yani sıradan doğru $y = 5x - 16$'dır. $x = 3$'te $y = -1$ olur, bu yüzden $R$'den geçmez.
:::

::: solution exr:rpp-counting-axioms
$\ell$ bir doğru olsun. Birbirinden farklı iki doğru en çok bir noktayı paylaşır, çünkü iki nokta yalnızca bir doğru üzerindedir. $\ell$'nin $n + 1$ noktasının her biri, $\ell$'den farklı $n$ doğru üzerindedir. Böylece $\ell$'den farklı $(n + 1)n$ doğru $\ell$ ile kesişir ve her biri bir kez sayılır. Bir nokta ile ondan geçen bir doğrudan oluşan ikilileri saymak, $b$ doğru sayısı olmak üzere $b(n + 1) = (n^2 + n + 1)(n + 1)$ verir. Yani $\ell$'den farklı $n^2 + n$ doğru vardır ve her biri $\ell$ ile kesişir.
:::

::: solution exr:rpp-fano-axiom
Dört köşeye $e_1$, $e_2$, $e_3$, $d$ diyelim. $e_1 e_2$ kenarı $z = 0$'dır ve $e_3 d$ kenarı $x = y$'dir, bu yüzden $[1 : 1 : 0]$'da kesişirler. Aynı şekilde öbür köşegen noktaları $[1 : 0 : 1]$ ve $[0 : 1 : 1]$'dir. Bu üç satırın determinantı $-2$'dir. Determinant ancak ve ancak $1 + 1 = 0$ ise $0$'dır. @fig:rpp-fano içindeki resimde $110$, $101$, $011$ noktaları çember üzerindedir.
:::

::: hint exr:rpp-desargues-space-converse
$AB$ ve $A'B'$ doğruları kesişir, bu yüzden $A$, $B$, $A'$, $B'$ aynı düzlemdedir ve $AA'$ ile $BB'$ doğruları kesişir. Böylece üç doğru ikişer ikişer kesişir. Üçü aynı düzlemde değildir, çünkü o düzlem $A$, $B$, $C$ ile $A'$, $B'$, $C'$ noktalarını içerirdi. Şimdi $Z = BB' \cap CC'$ olsun. $Z$, $AA'$ üzerinde değilse, $AA'$ ve $Z$'den geçen düzlem $BB'$ ve $CC'$ doğrularını içerir, çünkü her biri $AA'$ ile kesişir ve $Z$'den geçer.
:::

::: hint exr:rpp-moulton-affine
$(x_1, y_1)$ ve $(x_2, y_2)$ için $x_1 < x_2$ olsun. Sıradan eğim en az $0$ ise sıradan doğruyu kullanın. İki nokta da eksen üzerinde ya da üstündeyse, üst eğimi $(y_2 - y_1)/(x_2 - x_1)$ olan kırık doğruyu kullanın. İkisi de eksen üzerinde ya da altındaysa bu eğimin iki katını kullanın. $y_1 > 0 > y_2$ ise üst eğim $m = (2y_2 - y_1)/(x_2 - x_1)$ olmalıdır ve bu negatiftir. Paraleller için, üst eğimleri aynı olan iki kırık doğru birbirinin yatay ötelemesidir. Eğimleri farklı iki doğru, ara değer teoremi gereğince en az bir kez, ispatın ilk parçası gereğince en çok bir kez kesişir.
:::

::: solution exr:rpp-bruck-ryser
$30$'a kadar olan ve asal kuvvet olmayan sayılar $6$, $10$, $12$, $14$, $15$, $18$, $20$, $21$, $22$, $24$, $26$, $28$, $30$'dur. $4$'e bölündüğünde kalanı $1$ ya da $2$ olanlar $6$, $10$, $14$, $18$, $21$, $22$, $26$, $30$'dur. Bunlardan $10 = 9 + 1$, $18 = 9 + 9$ ve $26 = 25 + 1$ iki kare toplamıdır, teorem ise $6$, $14$, $21$, $22$ ve $30$'u dışlar. $10$ da Lam'ın taramasıyla dışlandığından açık kalan durumlar $12$, $15$, $18$, $20$, $24$, $26$, $28$'dir.
:::

::: solution exr:rpp-incidence-matrix
$MM^{T}$ matrisinin $(i, k)$ elemanı, hem $i$ noktasını hem $k$ noktasını içeren doğruların sayısıdır. $i = k$ için bu sayı @thm:rpp-counts gereğince $n + 1$'dir. $i \ne k$ için P1 gereğince $1$'dir. Yani $MM^{T} = nI + J$. Birlerden oluşan vektör, $J$'nin $N$ özdeğerli bir özvektörüdür ve elemanlarının toplamı $0$ olan vektörler $0$ özdeğerli özvektörlerdir. Bu yüzden $nI + J$ matrisinin özdeğerleri bir kez $n + N = (n + 1)^2$ ve $N - 1$ katlı $n$'dir. Determinantı $(n + 1)^2 n^{N - 1}$ sıfır değildir ve $\det(M)^2$'ye eşittir, bu yüzden $M$ tersinirdir.
:::
