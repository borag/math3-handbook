---
title: "Bir kesişmeyi ayırmak"
source: content/G7-algebraic-varieties/09-blowing-up/01-blw-opening.md
source_hash: "de6206e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yeni bir koordinat olarak eğim

$\operatorname{char} k \ne 2$ olsun ve $C$, $y^2 = x^3 + x^2$ düğümlü eğrisi olsun. Orijin yakınında denklemi neredeyse $y^2 = x^2$'dir, dolayısıyla $C$'nin orada, biri $1$ eğimli, öteki $-1$ eğimli iki dalı vardır. Orijinden $x \ne 0$ olan bir $(x, y)$ noktasına giden doğrunun eğimi $y/x$'tir. Onu yeni bir $y_1$ koordinatı olarak alırız, dolayısıyla $y = xy_1$'dir. $C$'nin denklemi şu olur:
$$ x^2y_1^2 = x^3 + x^2 , \qquad \text{yani} \qquad x^2(y_1^2 - x - 1) = 0 . $$ {#eq:blw-node}
$x^2$ çarpanı, $x = 0$'ın her $y_1$ için bir çözüm olduğunu söyler. Öteki çarpan pürüzsüz $x = y_1^2 - 1$ parabolüdür. Bu parabol, @fig:blw-opening içindeki gibi, $x = 0$ doğrusunu $y_1 = 1$ ve $y_1 = -1$ iki noktasında keser.

Yeni düzlemden eskisine giden $(x, y_1) \mapsto (x, xy_1)$ dönüşümü, @ex:vdim-crush örneğindeki dönüşümdür. $x = 0$ doğrularının dışında birebir örtendir ve yeni düzlemin $x = 0$ doğrusunu orijine gönderir. Ama eski düzlemin $x = 0$ düşey doğrusunun eğimi $\infty$'dur ve orijin dışındaki noktalarının ön görüntüsü yoktur. $xy = x^3 + y^3$ eğrisinin orijinde teğet doğrusu bu olan bir dalı vardır ve yeni düzlem onun yalnızca öteki dalını gösterir. $x_1 = x/y$ koordinatı onu gösterirdi. Bütün yönleri aynı biçimde ele almak için iki haritayı birlikte alırız. O zaman bütün eğimlerin kümesi, bir nokta daha eklenmiş $k$'dir, yani bir $\mathbb{P}^1$ projektif doğrusudur.

## Üç soru

*Her zaman bir son adım var mıdır?* $y^2 = x^4$ değme düğümü için $x^2(y_1^2 - x^2) = 0$ buluruz. Bu hâlâ bir kesişmedir ve ikinci bir adım gerekir.

*$x^2$ çarpanıyla neyi yitiririz?* Üssü, orijinin $C$ üzerindeki katlılığıdır. Bu üsler ortak noktaların sayılarını ve cinsi belirler.

*Yeni yüzeyler nedir?* İki harita birlikte, afin olmayan bir yüzeydir (@exr:blw-not-affine). $\mathbb{P}^2$ ile başlarsak projektif yüzeyler elde ederiz ve onların üzerindeki eğrilerin ortak noktalarını sayarız.

::: check chk:blw-opening
1. $y^2 = x^3$ sivri noktalı eğrisinin denkleminde $y = xy_1$ koyun. Yeni eğri nedir ve $x = 0$ doğrusunu hangi noktalarda keser?
2. Hangi $(x, y)$ noktaları $(x, y_1) \mapsto (x, xy_1)$ dönüşümünün görüntüsünde değildir?
3. $c \in k$ olan $y = cx$ doğruları $(x, y_1)$ koordinatlarında nasıl görünür?
:::
