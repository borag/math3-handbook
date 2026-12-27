---
title: Çözümler
source: content/S12-geometry-and-transformations/04-slides-flips-turns/solutions.md
source_hash: "c91adbfe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:mov-moves
1. İşaret, $A'$ noktasının $A$ noktasının görüntüsü olduğunu söyler: hareketin $A$'yı götürdüğü nokta.
2. $(3, 3) \mapsto (3 - 2, \; 3 + 1) = (1, 4)$. $(0, 0)$ noktasına giden noktada $x - 2 = 0$ ve $y + 1 = 0$ olur, yani bu nokta $(2, -1)$'dir.
3. Hayır. $(0, 0)$ ve $(0, 1)$ noktaları birbirinden 1 birim uzaktadır, görüntüleri $(0, 0)$ ve $(0, 3)$ ise birbirinden 3 birim uzaktadır.
4. Sabit bir noktada $-x = x$ olur, yani $x = 0$. Sabit noktalar, $y$ ekseninin $(0, y)$ noktalarıdır.
:::

::: answer chk:mov-slides
1. $(-3 + 5, \; 4 - 6) = (2, -2)$.
2. Öteleme $(-2 - 1, \; 5 - 1) = (-3, 4)$ kadardır. $(0, 0)$ noktasını $(-3, 4)$ noktasına götürür.
3. $(-7, 2)$ kadar öteleme.
4. @prop:mov-two-slides uyarınca, $(2 - 5, \; 1 + 3) = (-3, 4)$ kadar öteleme.
:::

::: answer chk:mov-flips
1. $x$ eksenine göre $(3, 5)$, $y$ eksenine göre $(-3, -5)$, $y = x$ doğrusuna göre $(-5, 3)$.
2. $(2, 6)$ noktasından $(2, -6)$ noktasına giden doğru parçası düşeydir ve orta noktası $(2, 0)$'dır. Simetri doğrusu, $(2, 0)$ noktasından geçen yatay doğrudur: $x$ ekseni.
3. Görüntü, koordinatları yer değiştirmiş noktadır, yani bu yansıma $y = x$ doğrusuna göre yansımadır. $(1, 1)$ noktası bu doğru üzerindedir. Doğru parçasının orta noktası $(1.5, 1.5)$ da bu doğru üzerindedir.
4. $y$ ekseninin noktaları, yani $(0, y)$ noktaları.
:::

::: answer chk:mov-turns
1. Yarım dönüş $(-5, 2)$ verir, çeyrek dönüş $(2, 5)$ verir.
2. $(x, y)$ noktası $(-y, x) = (-3, 7)$ noktasına gider. Yani $y = 3$ ve $x = 7$: nokta $(7, 3)$'tü.
3. Yarım dönüş: $(x, y) \mapsto (-y, x) \mapsto (-x, -y)$.
4. Burada $p = 3$, $q = 3$, $u = 3$ ve $v = -2$. Görüntü $(3 + 2, \; 3 + 3) = (5, 6)$'dır.
:::

::: answer chk:mov-what-stays
1. Hayır. @cor:mov-parallel uyarınca paralel doğruların görüntüleri paraleldir, bu yüzden $k'$ ve $l'$ kesişmez.
2. Yansıma saat yönünü saat yönünün tersine çevirir, dönme ise korur. Bu yüzden görüntüler saat yönünün tersine döner.
3. Doğrular arasındaki uzaklık 3 birimdir, bu yüzden bu $(6, 0)$ kadar ötelemedir. Kontrol: $(0, 0) \mapsto (2, 0) \mapsto (8 - 2, 0) = (6, 0)$.
4. $2 \times 60^\circ = 120^\circ$ kadar.
:::

::: solution exr:mov-slide-points
1. $(-1, 3)$
2. $(-3, 4)$
3. $(-8, 0)$
4. $(0, 0)$
:::

::: solution exr:mov-find-slide
1. $(4 - 1, \; -3 - 2) = (3, -5)$
2. $(0, -5)$
3. $(-5, 3)$
:::

::: solution exr:mov-flip-triangle
$x$ eksenine göre görüntü $P'(2, -1)$, $Q'(5, -1)$, $R'(5, -3)$ olur. $y$ eksenine göre görüntü $P'(-2, 1)$, $Q'(-5, 1)$, $R'(-5, 3)$ olur.
:::

::: solution exr:mov-flip-diagonal-points
1. $(2, 6)$
2. $(1, -3)$
3. $(4, 4)$. Bu nokta doğru üzerindedir, bu yüzden yerinden oynamaz.
4. $(-5, 0)$
:::

::: solution exr:mov-half-points
$(-3, -7)$, $(2, -5)$, $(0, 4)$ ve $(6, 1)$.
:::

::: solution exr:mov-quarter-points
$(0, 3)$, $(-3, 0)$, $(-5, 2)$, $(-1, -4)$ ve $(3, -2)$.
:::

::: solution exr:mov-name-the-move
1. $y$ eksenine göre yansıma.
2. Orijin etrafında yarım dönüş.
3. $y = x$ doğrusuna göre yansıma.
4. Orijin etrafında çeyrek dönüş: $(1, 0) \mapsto (0, 1)$, $(3, 0) \mapsto (0, 3)$ ve $(1, 2) \mapsto (-2, 1)$.
5. $(3, -1)$ kadar öteleme.
:::

::: solution exr:mov-fixed
1. Hiçbiri: $x + 2 = x$ denkleminin çözümü yoktur.
2. $y = x$ doğrusunun $(t, t)$ noktaları.
3. Yalnızca orijin: $-x = x$ ve $-y = y$ denklemleri $x = y = 0$ verir.
4. Yalnızca orijin: $-y = x$ ve $x = y$ denklemleri $y = -y$ verir, yani $y = 0$ ve $x = 0$.
:::

::: solution exr:mov-border
1. Sağa doğru bir öteleme, düşey bir doğruya göre yansıma ve bir yarım dönüş.
2. Bir öteleme ile bir yansıma birlikte, @prop:mov-sense uyarınca dönüş yönünü değiştirir. Bu yüzden 3. kopyanın köşeleri, 1. kopyanın köşelerinden ters yönde dolanır. Bir öteleme ya da bir dönme yönü korur, bu yüzden hiçbir öteleme ve hiçbir dönme bunu yapamaz.
3. Simetri doğrusu, 1. kopyanın bir noktası ile onun 3. kopyadaki görüntüsünün orta dikmesidir. İki bayrak direğinin tam ortasındaki düşey doğrudur.
:::

::: solution exr:mov-flip-then-flip
$(x, y) \mapsto (x, -y) \mapsto (-y, x)$. Bu, orijin etrafında çeyrek dönüştür. @thm:mov-two-flips içinde $x$ ekseninden $y = x$ doğrusuna açı $45^\circ$'dir ve $2 \times 45^\circ = 90^\circ$ eder.
:::

::: solution exr:mov-quarter-repeat
İki çeyrek dönüş: $(x, y) \mapsto (-x, -y)$. Üç: $(x, y) \mapsto (y, -x)$. Dört: $(x, y) \mapsto (x, y)$, yani dört çeyrek dönüş hiçbir şeyi oynatmaz. $(2, 1)$ noktası $(-1, 2)$'ye, sonra $(-2, -1)$'e, sonra $(1, -2)$'ye gider, sonra $(2, 1)$'e geri döner.
:::

::: solution exr:mov-turn-square
$(p + u, q + v) \mapsto (p - v, q + u)$ kuralını $p = 1$ ve $q = 2$ ile kullanın. $A$ köşesi yerinde kalır. $B$ için $u = 2$ ve $v = 0$, yani $B' = (1, 4)$. $C$ için $u = 2$ ve $v = 2$, yani $C' = (-1, 4)$. $D$ için $u = 0$ ve $v = 2$, yani $D' = (-1, 2)$.
:::

::: solution exr:mov-mirror-line
Simetri doğrusu, doğru parçasının orta dikmesidir.

1. Doğru parçası yataydır ve orta noktası $(3, 3)$'tür, yani doğru $x = 3$'tür.
2. Koordinatlar yer değiştirmiştir, yani doğru $y = x$'tir. Orta noktası $(2, 2)$ bu doğru üzerindedir.
3. Doğru parçası düşeydir ve orta noktası $(2, 2)$'dir, yani doğru $y = 2$'dir.
:::

::: solution exr:mov-rigid-or-not
1. İzometri: $(5, -1)$ kadar ötelemedir.
2. İzometri değil: $(0, 0)$ ve $(1, 0)$ noktaları birbirinden 1 birim uzaktadır, görüntüleri $(0, 0)$ ve $(3, 0)$ ise birbirinden 3 birim uzaktadır.
3. İzometri: $y = x$ doğrusuna göre yansımadır.
4. İzometri değil: $(0, 0)$ ve $(0, 2)$ noktaları birbirinden 2 birim uzaktadır, görüntüleri $(0, 0)$ ve $(0, 4)$ ise birbirinden 4 birim uzaktadır.
:::

::: solution exr:mov-sense-test
1. $A'(0, 0)$, $B'(0, 4)$, $C'(-2, 0)$. Saat yönünün tersine dolanırlar.
2. $A'(0, 0)$, $B'(0, 4)$, $C'(2, 0)$. Saat yönünde dolanırlar.
3. $A'(1, 0)$, $B'(5, 0)$, $C'(1, -2)$. Saat yönünde dolanırlar.

@prop:mov-sense uyarınca yalnızca 1. hareket bir öteleme ya da dönme olabilir. Bu, orijin etrafında çeyrek dönüştür. 2. hareket, $y = x$ doğrusuna göre yansımadır. 3. hareket, $x$ eksenine göre yansıma ve ardından $(1, 0)$ kadar ötelemedir.
:::

::: solution exr:mov-find-centre-grid
$AA'$ doğru parçasının orta noktası $(1, 1)$'dir ve orta dikmesi $y = x$ doğrusudur. $BB'$ doğru parçasının orta noktası $(1, 3)$'tür ve orta dikmesi $(0, 0)$ ile $(1, 3)$ noktalarından geçer. İki orta dikme orijinde kesişir. Orijinden $A$'ya giden ışın $x$ ekseni boyuncadır, $A'$'ya giden ışın yukarı bakar, yani dönme orijin etrafında çeyrek dönüştür. Kontrol: $(2, 0) \mapsto (0, 2)$ ve $(4, 2) \mapsto (-2, 4)$.
:::

::: solution exr:mov-slide-as-flips
1. $y$ eksenine göre yansıma, ardından $x = 3$ doğrusuna göre yansıma.
2. $x$ eksenine göre yansıma, ardından $y$ eksenine göre yansıma, çünkü aralarındaki açı $90^\circ$'dir.
3. $x$ eksenine göre yansıma, ardından $y = x$ doğrusuna göre yansıma, çünkü aralarındaki açı $45^\circ$'dir.
:::

::: hint exr:mov-order-matters
Her yansımanın kuralını yazın ve bir $(x, y)$ noktasını iki yansımadan geçirerek izleyin.
:::

::: solution exr:mov-order-matters
1. $(x, y) \mapsto (x, -y) \mapsto (-x, -y)$ ve ters sırada $(x, y) \mapsto (-x, y) \mapsto (-x, -y)$. Sıra önemli değildir: ikisi de yarım dönüş verir.
2. $(x, y) \mapsto (x, -y) \mapsto (-y, x)$, çeyrek dönüş. Ters sırada $(x, y) \mapsto (y, x) \mapsto (y, -x)$, $270^\circ$'lik dönme. Sıra önemlidir.
3. 1\. maddede $m$ doğrusundan $n$ doğrusuna açı iki sırada da $90^\circ$'dir, bu yüzden iki sıra da $180^\circ$'lik dönme verir. 2. maddede $x$ ekseninden $y = x$ doğrusuna açı $45^\circ$'dir ve bu $90^\circ$ verir. $y = x$ doğrusundan $x$ eksenine saat yönünün tersine açı $135^\circ$'dir ve bu $270^\circ$ verir.
:::

::: hint exr:mov-turn-fixed
Dönme için $O$'dan farklı bir $P$ noktası alın. $OP$ ve $OP'$ ışınlarını karşılaştırın.
:::

::: solution exr:mov-turn-fixed
Dönme $O$'yu yerinde bırakır. $O$'dan farklı bir $P$ noktası alın. $OP$ ışınından $OP'$ ışınına açı $\theta$'dır ve bu açı $0^\circ$ de değildir, $360^\circ$ de değildir. Yani $OP'$, $O$'dan çıkan ve $OP$'den farklı bir ışındır. $O$'dan çıkan iki farklı ışının ortak noktası yalnızca $O$'dur. $P'$ noktası $O$ değildir, çünkü $OP' = OP$ sıfır değildir. Yani $P'$, $OP$ ışını üzerinde değildir ve $P' \ne P$. Demek ki tek sabit nokta $O$'dur.

Öteleme için sabit bir noktada $x + a = x$ ve $y + b = y$ olur. O zaman $a = 0$ ve $b = 0$ olur, ama öteleme $(0, 0)$ kadar değildir. Yani sabit nokta yoktur.
:::

::: hint exr:mov-flip-antidiagonal
@prop:mov-flip-diagonal ispatını izleyin. $P(x, y)$ noktasından $Q(-y, -x)$ noktasına giden doğru parçasının orta noktasını ve $P$'den $Q$'ya yatay ve düşey adımları bulun.
:::

::: solution exr:mov-flip-antidiagonal
$y \ne -x$ olan, yani doğru üzerinde olmayan bir $P(x, y)$ noktası alın ve $Q = (-y, -x)$ olsun. $PQ$'nun orta noktası $M = \bigl(\tfrac{x - y}{2}, \tfrac{y - x}{2}\bigr)$'dir. İkinci koordinatı birincinin ters işaretlisidir, yani $M$, $y = -x$ doğrusu üzerindedir.

$P$'den $Q$'ya gitmek için sağa $-y - x$, yukarı $-x - y$ gidersiniz. Bu iki sayı eşittir, bu yüzden kareli kâğıtta $PQ$, karelerin sağa doğru yukarı çıkan köşegenleri boyunca uzanır. $y = -x$ doğrusu ise sağa doğru aşağı inen öbür köşegenler boyunca uzanır. Bir karenin iki köşegeni diktir, bu yüzden $PQ$ doğruya diktir ve $Q = P'$ olur. $y = -x$ olan bir nokta doğru üzerindedir ve $(-y, -x) = (x, y)$ onu yerinde bırakır.
:::

::: hint exr:mov-triangle-symmetries
@ex:mov-square örneğini izleyin. $A$'nın gidebileceği köşeleri, sonra $B$'nin gidebileceği köşeleri sayın.
:::

::: solution exr:mov-triangle-symmetries
Üçgen $ABC$ olsun ve merkezi $O$ olsun. @ex:mov-square örneğindeki gibi, bir simetri köşeleri köşelere, kenarları kenarlara götürür. $A$ köşesi 3 köşeden herhangi birine gidebilir. Sonra $B$ öbür 2 köşeden birine gidebilir ve $C$ son köşeye gitmek zorundadır. Yani en çok $3 \times 2 = 6$ simetri vardır.

$O$ etrafında $0^\circ$, $120^\circ$ ve $240^\circ$'lik dönmeler üç simetridir ve yönü korurlar. Bir köşeden karşı kenarın orta noktasına giden üç doğruya göre yansımalar üç simetri daha verir ve yönü değiştirirler. Demek ki bir eşkenar üçgenin tam olarak 6 simetrisi vardır.
:::
