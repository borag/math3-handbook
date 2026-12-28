---
title: Bir doğru parçasını verilen oranda bölmek
source: content/S23-vectors-and-complex-numbers/02-coordinates/04-dividing-segments.md
source_hash: "40df0321"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir harita, $A = (2, 1)$ kentinden $B = (11, 7)$ kentine giden düz bir yolu gösteriyor. Bir dinlenme durağı, $A$'dan $B$'ye giden yolun üçte birinde duruyor. Nerededir? Bölüm 1'de bir doğru parçasının orta noktasını vektörlerle bulmuştuk (@prop:midpoint-vector). Aynı fikir, doğru parçasının her noktasını bulur.

## Bir doğrunun noktaları

$P$, $AB$ doğrusunun bir noktası olsun. @prop:collinear-points gereğince bir $t$ sayısı için $\overrightarrow{AP} = t\,\overrightarrow{AB}$ olur. Yer vektörleriyle $\mathbf{p} - \mathbf{a} = t(\mathbf{b} - \mathbf{a})$ yazılır ve buradan
$$ \mathbf{p} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\,\mathbf{a} + t\,\mathbf{b}. $$ {#eq:coord-point-on-line}

::: proposition prop:coord-segment (Bir doğru parçasının noktaları)
$A \ne B$ noktalarının yer vektörleri $\mathbf{a}$ ve $\mathbf{b}$ olsun. $AB$ doğrusunun noktaları, yer vektörü $(1 - t)\mathbf{a} + t\mathbf{b}$ olan noktalardır ve her $t$ sayısına bir nokta karşılık gelir. Nokta ancak ve ancak $0 \le t \le 1$ ise $AB$ doğru parçasının üzerindedir. Bu durumda $AP = t \cdot AB$ olur.
:::

::: proof
İlk cümle, iki yönde okunan @eq:coord-point-on-line eşitliğidir. İkinci cümle için, $t \ge 0$ iken $\overrightarrow{AP} = t\overrightarrow{AB}$ vektörü $A$'dan $B$'ye doğru yönelir ve @eq:length-of-multiple gereğince $AP = |t| \cdot AB$ olur. Bu yüzden $P$ ancak ve ancak $t \ge 0$ ve $t \cdot AB \le AB$, yani $0 \le t \le 1$ ise $A$ ile $B$ arasındadır.
:::

::: lean prop:coord-segment
:::

$t$ sayısı bir saat gibidir. $t = 0$ iken nokta $A$'dadır, $t = 1$ iken $B$'dedir, $t = \tfrac{1}{2}$ iken orta noktadadır. $t > 1$ için nokta $B$'yi geçmiştir, $t < 0$ için $A$'nın öbür tarafındadır (@fig:coord-tline). Bölüm 4 bu fikri bütün doğruları anlatmak için kullanır.

::: figure fig:coord-tline {fig=s23-coord-tline width=0.75}
$AB$ doğrusunun $t = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1, \tfrac{3}{2}$ için $(1 - t)\mathbf{a} + t\mathbf{b}$ noktaları. $AB$ doğru parçasının noktaları $0 \le t \le 1$ koşulunu sağlar.
:::

Baştaki dinlenme durağı için $t = \tfrac{1}{3}$ olur ve
$$ \mathbf{p} = \tfrac{2}{3}(2, 1) + \tfrac{1}{3}(11, 7) = \left(\tfrac{4 + 11}{3}, \ \tfrac{2 + 7}{3}\right) = (5, 3). $$

## Bölen nokta formülü

$AB$ doğru parçasının bir $P$ noktası, $AP : PB = m : n$ olduğunda [doğru parçasını $m : n$ oranında böler]{.idx}. Burada $m$ ve $n$ pozitif sayılardır. Bu durumda $AP$, bütün doğru parçasının $\frac{m}{m + n}$ kesri kadardır.

::: theorem thm:coord-section (Bölen nokta formülü)
$P$, $AB$ doğru parçasını $m : n$ oranında bölsün. O zaman
$$ \mathbf{p} = \frac{n\,\mathbf{a} + m\,\mathbf{b}}{m + n}. $$ {#eq:coord-section}
:::

::: proof
$AP : PB = m : n$ ve $AP + PB = AB$ olduğundan $AP = \frac{m}{m + n} AB$ olur. Bu yüzden @prop:coord-segment önermesinden $t = \frac{m}{m + n}$ ve $1 - t = \frac{n}{m + n}$ bulunur. Bunları $(1 - t)\mathbf{a} + t\mathbf{b}$ ifadesinde yerine koyun.
:::

::: lean thm:coord-section
:::

@eq:coord-section eşitliğindeki ağırlıklara bakın. $\mathbf{a}$ yer vektörü, uzak parça $PB$'ye ait olan $n$ ağırlığını alır. Bu yüzden $P$ noktası, ağırlığı büyük olan uca daha yakındır. @fig:coord-ratio içindeki resim $m : n = 2 : 1$ durumunu gösteriyor.

::: figure fig:coord-ratio {fig=s23-coord-ratio width=0.7}
$A = (1, 1)$ ve $B = (7, 4)$ için $AP : PB = 2 : 1$ olan $P$ noktası. Doğru parçası üç eşit parçaya bölünmüştür ve $P$, ikinci parçanın sonundadır: $\mathbf{p} = \tfrac{1}{3}\mathbf{a} + \tfrac{2}{3}\mathbf{b} = (5, 3)$.
:::

::: pitfall pit:coord-ratio-order (Ağırlıklar yer değiştirir)
$AP : PB = 2 : 1$ için nokta, yer vektörü $\frac{1}{3}\mathbf{a} + \frac{2}{3}\mathbf{b}$ olan ve $B$'ye yakın olan noktadır. $\frac{2\mathbf{a} + \mathbf{b}}{3}$ formülü ise $A$'ya yakın olan ve $AP : PB = 1 : 2$ olan noktayı verir. Cevabınızı uzunluklarla kontrol edin: burada $AP$ büyük parçadır, bu yüzden $P$ noktası $A$'dan uzak, $B$'ye yakın olmalıdır.
:::

## Koordinatlarla ağırlık merkezi

Bölüm 1'de @thm:medians-meet teoremi, bir üçgenin kenarortaylarının şu eşitliği sağlayan $G$ noktasında kesiştiğini göstermişti:
$$ \mathbf{g} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}). $$
Koordinatlarla [ağırlık merkezi]{.idx}, üç köşenin koordinatlarının ayrı ayrı ortalamasıyla bulunur.

::: example ex:coord-centroid
$A = (0, 0)$, $B = (6, 1)$ ve $C = (3, 5)$ olsun. O zaman $G = \left(\frac{0 + 6 + 3}{3}, \frac{0 + 1 + 5}{3}\right) = (3, 2)$ olur.

Bunu bir kenarortayda kontrol edin. $BC$'nin orta noktası $M = (4.5, 3)$'tür. $AM$ kenarortayında $AG : GM = 2 : 1$ olan nokta, @eq:coord-section gereğince şudur:
$$ \tfrac{1}{3}(0, 0) + \tfrac{2}{3}(4.5, 3) = (3, 2). $$
@fig:coord-centroid içindeki resim üç kenarortayı gösteriyor.
:::

::: figure fig:coord-centroid {fig=s23-coord-centroid width=0.6}
$A = (0, 0)$, $B = (6, 1)$ ve $C = (3, 5)$ köşeli üçgen, üç kenarortayı ve köşelerin ortalaması olan ağırlık merkezi $G = (3, 2)$.
:::

::: example ex:coord-diagonals
Bir paralelkenarın köşegenlerinin birbirini ortaladığını koordinatlarla ispatlayın.

$ABCD$ bir paralelkenar olsun. O zaman $\overrightarrow{AB} = \overrightarrow{DC}$ olur, yani $\mathbf{b} - \mathbf{a} = \mathbf{c} - \mathbf{d}$ ve $\mathbf{a} + \mathbf{c} = \mathbf{b} + \mathbf{d}$ bulunur. 2'ye bölün: $\tfrac{1}{2}(\mathbf{a} + \mathbf{c}) = \tfrac{1}{2}(\mathbf{b} + \mathbf{d})$. Sol taraf $AC$'nin orta noktasıdır, sağ taraf $BD$'nin orta noktasıdır. Bu yüzden iki köşegenin orta noktası aynıdır.
:::

@ex:coord-diagonals örneğindeki ispat, koordinatların sayılarını hiç kullanmadı. Yer vektörleriyle çalışır ve her paralelkenar için geçerlidir. Genellikle şu yolu izleriz: bilgileri yer vektörlerinin denklemleri olarak yazın, hesaplayın ve sonucu geometri diliyle söyleyin.

::: check chk:coord-dividing
1. $(-2, 5)$ noktasından $(4, -1)$ noktasına giden doğru parçasının orta noktasını bulun.
2. $A = (0, 3)$ noktasından $B = (8, -1)$ noktasına giden doğru parçasında $AP : PB = 3 : 1$ olan $P$ noktasını bulun.
3. Köşeleri $(1, 2)$, $(5, -1)$ ve $(-3, 8)$ olan üçgenin ağırlık merkezini bulun.
4. Yer vektörü $(1 - t)\mathbf{a} + t\mathbf{b}$ olan nokta hangi $t$ için $AB$'nin orta noktasıdır?
:::
