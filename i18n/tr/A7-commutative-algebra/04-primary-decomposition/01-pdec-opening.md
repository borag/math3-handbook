---
title: "$(x^2, xy)$ ideali"
source: content/A7-commutative-algebra/04-primary-decomposition/01-pdec-opening.md
source_hash: "6eb19a77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ bir cisim ve $k[x, y]$ içinde $I = (x^2, xy)$ olsun. İki üreteç de $x$'in katıdır ve $x^2 \in I$'dır, dolayısıyla $\operatorname{rad}(I) = (x)$ olur ve $V(I)$, $x = 0$ doğrusudur. Ama $I \neq (x)$'tir: $I$'nın bir elemanının her teriminin derecesi en az $2$'dir, dolayısıyla $x \notin I$ olur. @ex:prsp-embedded bir soruyu açık bırakmıştı. $I$, doğrunun ötesinde neyi içerir?

## İki parça

Yanıt, iki idealin bir kesişimidir:
$$ (x^2, xy) = (x) \cap (x^2, y) . $$ {#eq:pdec-opening}
İki üreteç de hem $(x)$'in hem $(x^2, y)$'nin içindedir; bu, kapsamalardan birini verir. Öteki için $f \in (x) \cap (x^2, y)$ olsun ve $f = xg$ yazın. $y = 0$ koyduğumuzda $(x^2, y)$'nin her elemanı $x^2$'nin bir katı hâline gelir. Demek ki $x \, g(x, 0)$, $x^2$'nin bir katıdır ve $g(x, 0)$, $x$'in bir katıdır. O zaman $g \in (x, y)$ ve $f = xg \in (x^2, xy)$ olur.

Birinci parça $(x)$ asaldır: doğrunun idealidir. İkinci parça $(x^2, y)$, A4, @def:noeth-primary gereğince primerdir ve radikali $(x, y)$'dir. $k[x, y]/(x^2, y) \cong k[x]/(x^2)$ bölüm halkasının tabanı $1, x$'tir. Bir $f$ polinomu ancak ve ancak $f(0, 0) = 0$ ve $\partial f / \partial x (0, 0) = 0$ ise $(x^2, y)$'nin içindedir. Demek ki ikinci parça, orijinde, $x$-ekseni yönünde bir türevi hatırlayan bir noktadır.

Birlikte ele alındığında @eq:pdec-opening şunu söyler: ancak ve ancak $f$, $x = 0$ doğrusu üzerinde sıfır oluyorsa ve doğruyu kesen yöndeki türevi orijinde sıfır oluyorsa $f \in I$'dır. Fazladan nokta, küme olarak doğruya hiçbir şey eklemez, yalnızca birinci mertebeden bir koşul ekler. Geometriciler buna *gömülü nokta* der (@fig:pdec-opening).

## İkinci bir ayrışım

Parçalar biricik değildir. Her $a \in k$ için
$$ (x^2, xy) = (x) \cap (x^2, y + ax) . $$ {#eq:pdec-opening-a}
Bunu görmek için $y' = y + ax$ koyun. O zaman $k[x, y] = k[x, y']$ ve $xy' = xy + ax^2$, dolayısıyla $(x^2, xy') = (x^2, xy)$ olur. @eq:pdec-opening için verilen argüman, $y$ yerine $y'$ ile @eq:pdec-opening-a eşitliğini verir. $(x^2, y + ax)$ ideali yine primerdir ve radikali $(x, y)$'dir. Bu kez kalın nokta, $y + ax = 0$ doğrusu boyunca, $(1, -a)$ yönündeki türevi hatırlar (@fig:pdec-two-decompositions).

Doğrunun dışına çıkan her yön işe yarar ve yalnızca bunlar işe yarar. Doğrunun kendi yönü olan $(0, 1)$, $(x, y^2)$'yi verir ve $(x) \cap (x, y^2) = (x)$ kesişimi koşulu kaybeder. A4, @exr:noeth-two-decompositions bir seçenek daha verir: noktanın iki türevi de hatırladığı $(x) \cap (x, y)^2$.

::: figure fig:pdec-two-decompositions {fig=a7-pdec-two-decompositions width=0.95}
$(x^2, xy)$'nin iki ayrışımı. Solda $(x) \cap (x^2, y)$: orijindeki kalın nokta $x$-ekseni boyunca yönelir. Sağda $(x) \cap (x^2, y + x)$: $y = -x$ doğrusu boyunca yönelir. $x = 0$ doğrusu ikisinde de aynıdır.
:::

## Aynı kalan nedir

A4, @thm:noeth-lasker-noether, bir Noether halkasının her has idealinin primer ideallerin sonlu bir kesişimi olduğunu ispatlar. Örneğimiz, böyle bir ayrışımın bize ne söyleyebileceğini ve ne söyleyemeyeceğini gösterir. Yukarıdaki her ayrışımda:

1. radikalleri $(x)$ ve $(x, y)$ olan iki parça vardır;
2. radikali $(x)$ olan parça $(x)$'in kendisidir;
3. radikali $(x, y)$ olan parça bir ayrışımdan ötekine değişir.

Bu bölüm, bir Noether halkasının ideallerinin minimal ayrışımları için ilk iki olgunun genel biçimini ispatlar ve üçüncüyü açıklar. @sec:pdec-first-uniqueness radikalleri belirler ve @sec:pdec-associated onları $A/I$'nın içinde bulur. @sec:pdec-embedded, minimal asallardaki bileşenlerin biricik olduğunu, ötekilerin ise biricik olmayabileceğini gösterir.

::: check chk:pdec-opening
1. $x^2 y^5 \in (x) \cap (x^2, y)$ olduğunu gösterin ve onu $(x^2, xy)$ içinde yazın.
2. $x \notin (x) \cap (x^2, y + 3x)$ olduğunu gösterin.
3. $(x^2, xy) = (x) \cap (x^2, y^2)$ midir?
:::
