---
title: Yansımalar
source: content/S12-geometry-and-transformations/04-slides-flips-turns/03-mov-flips.md
source_hash: "e6a57a3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yansıma, aydınger kâğıdını bir doğru boyunca, yüzü aşağı bakacak biçimde ters çevirir. Bu, S7, Bölüm 4'teki katlamanın bütün sayfanın bir hareketi hâline getirilmiş biçimidir: katlama çizgisinin bir yanındaki bir nokta, öbür yanındaki bir noktanın üzerine düşer. S7'de üç bilgi buldunuz. Bir $A$ noktası ile görüntüsü $A'$, katlama çizgisine aynı uzaklıktadır ve $AA'$ doğru parçası doğruyu dik açıyla keser. Doğrunun noktaları yerinden oynamaz. Bu üç bilgiyi tanım olarak alıyoruz.

::: definition def:mov-flip (Yansıma, ya da doğruya göre yansıma)
$m$ bir doğru olsun. $m$ doğrusuna göre **yansıma**, $m$ üzerindeki her noktayı yerinde bırakan ve $m$ üzerinde olmayan her $P$ noktasını şu iki özelliğe sahip $P'$ noktasına götüren harekettir:

1. $PP'$ doğru parçası $m$ doğrusuna diktir;
2. $m$ doğrusu $PP'$ doğru parçasını orta noktasında keser.

$m$ doğrusu yansımanın simetri doğrusudur. Yansımaya **doğruya göre yansıma** da denir.
:::

@fig:mov-flip-def tanımı gösteriyor. $PP'$ doğru parçası $m$ doğrusunu $M$ noktasında keser, $M$ noktasında dik açı vardır ve $PM = MP'$. $Q$ noktası $m$ üzerindedir, bu yüzden $Q' = Q$.

::: figure fig:mov-flip-def {fig=s12-mov-flip-def width=0.6}
$m$ doğrusuna göre yansıma. $PP'$ doğru parçası $m$ doğrusuna diktir ve $m$ onu orta noktası $M$'de keser. $m$ üzerindeki $Q$ noktası yerinden oynamaz.
:::

Bu iki özellik, $m$ doğrusunun $PP'$ doğru parçasının orta dikmesi olduğunu söyler. Bu, @def:ruc-perpendicular-bisector içindeki doğrudur. Yani bir $P$ noktasını ve görüntüsü $P'$'yi biliyorsanız simetri doğrusunu bulabilirsiniz: o, $PP'$ doğru parçasının orta dikmesidir. @sec:ruc-bisectors bunu cetvel ve pergelle nasıl çizeceğinizi gösterir.

Aynı $m$ doğrusuna göre iki kez yansıtırsanız her nokta öbür yana geçer ve geri gelir. Yani $m$ doğrusuna göre yansıma, iki kez yapılınca her noktayı eski yerine götürür.

## Eksenlere göre yansımalar

S10, Bölüm 11'de bir noktanın eksenlere göre simetriklerini buldunuz. Şimdi bunları tanımdan ispatlayabiliriz.

::: proposition prop:mov-flip-axes (Eksenlere göre yansımalar)
$x$ eksenine göre yansıma $(x, y) \mapsto (x, -y)$ hareketidir. $y$ eksenine göre yansıma $(x, y) \mapsto (-x, y)$ hareketidir.
:::

::: proof
$y \ne 0$ olan bir $P(x, y)$ noktası alın, yani $P$ noktası $x$ ekseni üzerinde değildir, ve $Q = (x, -y)$ olsun. $P$ ve $Q$ noktalarının birinci koordinatları aynıdır, bu yüzden $PQ$ doğru parçası düşeydir. $x$ ekseni yataydır, bu yüzden $PQ$ ona diktir. $PQ$ doğru parçasının orta noktası $(x, 0)$ noktasıdır, çünkü $y$ ve $-y$, 0'dan aynı uzaklıktadır. Bu nokta $x$ ekseni üzerindedir. Böylece $Q$ noktası, $P$ noktasının görüntüsünün iki özelliğine sahiptir ve $Q = P'$ olur. $y = 0$ ise $P$ noktası eksen üzerindedir ve $(x, -0) = (x, 0) = P$ olur, tanımın istediği gibi. $y$ ekseni için ispat, $x$ ile $y$'nin rolleri değiştirilerek aynıdır.
:::

@fig:mov-flip-axes, $A(1, 1)$, $B(4, 2)$, $C(2, 4)$ üçgenini ve görüntülerini gösteriyor. $x$ eksenine göre yansımada görüntü $A'(1, -1)$, $B'(4, -2)$, $C'(2, -4)$ olur ve eksenin altında baş aşağı durur. $y$ eksenine göre yansımada görüntü $A'(-1, 1)$, $B'(-4, 2)$, $C'(-2, 4)$ olur.

::: figure fig:mov-flip-axes {fig=s12-mov-flip-axes width=0.85}
Eksenlere göre yansımalar. (a)'da $x$ eksenine göre yansıma ikinci koordinatın işaretini değiştirir. (b)'de $y$ eksenine göre yansıma birinci koordinatın işaretini değiştirir.
:::

## $y = x$ doğrusuna göre yansıma

$y = x$ doğrusu $(0, 0)$, $(1, 1)$, $(2, 2)$ ve benzeri noktalardan geçer. Kareli kâğıtta her kareyi köşeden köşeye keser. S7, Bölüm 4'te resimleri böyle bir doğruya göre kareleri sayarak tamamlamıştınız.

::: proposition prop:mov-flip-diagonal ($y = x$ doğrusuna göre yansıma)
$y = x$ doğrusuna göre yansıma $(x, y) \mapsto (y, x)$ hareketidir: iki koordinatın yerlerini değiştirir.
:::

::: proof
$x \ne y$ olan bir $P(x, y)$ noktası alın, yani $P$ noktası doğru üzerinde değildir, ve $Q = (y, x)$ olsun. $PQ$ doğru parçasının orta noktası $M = \bigl(\tfrac{x + y}{2}, \tfrac{x + y}{2}\bigr)$ noktasıdır. İki koordinatı eşittir, bu yüzden $M$ noktası $y = x$ doğrusu üzerindedir.

$P$ noktasından $Q$ noktasına gitmek için $y - x$ kadar sağa ve $x - y$ kadar yukarı gidersiniz. Bu iki sayı ters işaretlidir, bu yüzden $PQ$ doğru parçası ne kadar yatay giderse o kadar aşağı gider, ya da ters yönde o kadar yukarı gider. Kareli kâğıtta, karelerin sağa doğru aşağı inen köşegenleri boyunca uzanır. $y = x$ doğrusu ise öbür köşegenler boyunca, sağa doğru yukarı çıkarak uzanır. Bir karenin iki köşegeni diktir: kareyi bir köşegen boyunca katlarsanız öbür köşegen kendi üzerine katlanır, yani katlama çizgisine dik açıyla gelir. Böylece $PQ$ doğru parçası $y = x$ doğrusuna diktir ve $Q = P'$ olur. $x = y$ olan bir nokta doğru üzerindedir ve $(y, x) = (x, y)$ onu yerinde bırakır.
:::

::: example ex:mov-flip-diagonal ($y = x$ doğrusuna göre iki nokta)
$P(4, 1)$ ve $Q(5, 3)$ noktalarını $y = x$ doğrusuna göre yansıtın.

Adım 1. Koordinatların yerlerini değiştirin: $P' = (1, 4)$ ve $Q' = (3, 5)$.

Adım 2. $P'$ noktasını $PP'$ doğru parçasının orta noktasıyla kontrol edin. Orta nokta $\bigl(\tfrac{4 + 1}{2}, \tfrac{1 + 4}{2}\bigr) = (2.5, 2.5)$ noktasıdır ve doğru üzerindedir.

@fig:mov-flip-diagonal (a) iki noktayı da gösteriyor. $R(2, 2)$ noktası doğru üzerindedir, bu yüzden $R' = R$.
:::

::: figure fig:mov-flip-diagonal {fig=s12-mov-flip-diagonal width=0.85}
$y = x$ doğrusuna göre yansıma. (a)'da $P(4, 1)$ noktası $P'(1, 4)$ noktasına, $Q(5, 3)$ noktası $Q'(3, 5)$ noktasına gider. $PP'$ doğru parçası doğruya diktir. (b)'de sola doğru düz giderek bulunan $Y(-2, 1)$ noktası, $P$ noktasının görüntüsü değildir.
:::

::: pitfall pit:mov-straight-across (Düz karşıya değil)
Eğik bir simetri doğrusunda bir öğrenci $P(4, 1)$ noktasından sola doğru düz gider, $y = x$ doğrusuna $(1, 1)$ noktasında varır ve aynı kadar daha giderek $Y(-2, 1)$ noktasına ulaşır. Bu, @fig:mov-flip-diagonal (b)'deki hatadır. $PY$ doğru parçası yataydır, bu yüzden simetri doğrusunu dik açıyla kesmez. Görüntü, simetri doğrusuna dik olan doğru boyunca bulunmalıdır ve görüntü $P'(1, 4)$ noktasıdır.
:::

::: check chk:mov-flips
1. $(3, -5)$ noktasını $x$ eksenine, $y$ eksenine ve $y = x$ doğrusuna göre yansıtın.
2. Bir yansıma $(2, 6)$ noktasını $(2, -6)$ noktasına götürüyor. Simetri doğrusu nedir?
3. Bir yansıma $(-1, 4)$ noktasını $(4, -1)$ noktasına götürüyor. $(1, 1)$ ve $(1, -1)$ noktalarından hangisi simetri doğrusu üzerindedir?
4. $y$ eksenine göre yansıma hangi noktaları yerinde bırakır?
:::
