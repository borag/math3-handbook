---
title: Çemberin denklemi
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/03-dist-circles.md
source_hash: "14acf6ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[circle|Çember]], sabit bir noktaya aynı uzaklıktaki bütün noktaların kümesidir. Sabit nokta [[centre-of-circle|merkez]], bu uzaklık da [[radius|yarıçap]]tır. Uzaklık formülüyle bu cümle $x$ ve $y$ cinsinden bir denkleme dönüşür.

## Uzaklıktan denkleme

Merkezi $C(a, b)$ ve yarıçapı $r$ olan çemberi alın. $P(x, y)$ noktası, $CP = r$ olduğunda çemberin üzerindedir. @fig:dist-circle, dik kenarları $x - a$ ve $y - b$, hipotenüsü $r$ olan dik üçgeni gösteriyor.

::: figure fig:dist-circle {fig=s12-dist-circle width=0.45}
Merkezi $C(a, b)$ ve yarıçapı $r$ olan çember. Çember üzerindeki $P(x, y)$ noktası, dik kenarları $x - a$ ve $y - b$, hipotenüsü $r$ olan bir dik üçgen oluşturur.
:::

::: theorem thm:dist-circle (Çemberin denklemi)
$P(x, y)$ noktasının merkezi $C(a, b)$ ve yarıçapı $r$ olan çemberin üzerinde olması için gerek ve yeter koşul şudur:
$$
(x - a)^2 + (y - b)^2 = r^2 .
$$
:::

::: proof
@thm:dist-formula gereğince $CP^2 = (x - a)^2 + (y - b)^2$ olur. $P$ çemberin üzerindeyse $CP = r$ olur, yani $CP^2 = r^2$ ve denklem doğrudur. Şimdi denklemin doğru olduğunu varsayalım. O zaman $CP^2 = r^2$ olur ve $r^2$ sıfır olmadığı için $P$, $C$ değildir. $CP$ ve $r$ karesi aynı olan pozitif sayılardır, bu yüzden @thm:sqr-one-root gereğince $CP = r$ olur. Demek ki $P$ çemberin üzerindedir.
:::

@thm:dist-circle içindeki denkleme **çemberin denklemi** denir. Çemberin noktaları, tam olarak koordinatları denklemi doğru yapan noktalardır. Merkez orijin olduğunda $a = b = 0$ olur ve denklem $x^2 + y^2 = r^2$ biçimini alır. Örneğin @prop:dist-origin gereğince $x^2 + y^2 = 13$, merkezi $O$ ve yarıçapı $\sqrt{13}$ olan çemberdir.

::: example ex:dist-circle-read (Denklemi okumak)
$(x - 2)^2 + (y + 1)^2 = 9$ çemberinin merkezini ve yarıçapını bulun. $(2, 2)$ noktası çemberin üzerinde midir? Çemberin üç noktasını daha bulun.

Çözüm. $y + 1$ ifadesini $y - (-1)$ diye yazın. O zaman denklem, $a = 2$, $b = -1$ ve $r^2 = 9$ olmak üzere @thm:dist-circle içindeki biçimdedir. Yani merkez $(2, -1)$, yarıçap 3'tür. $(2, 2)$ noktası için sol taraf $(2 - 2)^2 + (2 + 1)^2 = 0 + 9 = 9$ olur. Demek ki $(2, 2)$ çemberin üzerindedir. Merkezin 3 birim üstündedir. Merkezin 3 birim altındaki, solundaki ve sağındaki noktalar da çemberin üzerindedir: @fig:dist-circle-example içindeki gibi $(2, -4)$, $(-1, -1)$ ve $(5, -1)$.
:::

::: figure fig:dist-circle-example {fig=s12-dist-circle-example width=0.45}
Merkezi $(2, -1)$ ve yarıçapı 3 olan $(x - 2)^2 + (y + 1)^2 = 9$ çemberi. Merkezin 3 birim üstündeki, altındaki, solundaki ve sağındaki dört nokta çemberin üzerindedir.
:::

::: pitfall pit:dist-circle-signs (Denklemdeki işaretler ve kareler)
$(x + 3)^2 + (y - 4)^2 = 16$ denkleminde merkez $(3, -4)$ değildir. $x + 3 = x - (-3)$ diye yazın: merkez $(-3, 4)$'tür. Yarıçap da 16 değildir. Sağ taraf yarıçapın karesidir, bu yüzden yarıçap $\sqrt{16} = 4$'tür.
:::

Bir çember, merkezinin tam üstünde ya da yanında olmayan noktalardan da geçebilir. @fig:dist-lattice, $x^2 + y^2 = 25$ çemberini gösteriyor. Çember $(3, 4)$ noktasından geçer, çünkü $9 + 16 = 25$. Ayna görüntüleri $(\pm 3, \pm 4)$ ve $(\pm 4, \pm 3)$ de çemberin üzerindedir, $(\pm 5, 0)$ ve $(0, \pm 5)$ noktaları da öyle. Bunlar koordinatları tam sayı olan 12 noktadır.

::: figure fig:dist-lattice {fig=s12-dist-lattice width=0.45}
$x^2 + y^2 = 25$ çemberi ve koordinatları tam sayı olan 12 noktası. $(3, 4)$ noktası 3, 4, 5 üçlüsünden gelir.
:::

## İçinde, üzerinde ya da dışında

$P$ noktası, $CP < r$ olduğunda çemberin içindedir, $CP > r$ olduğunda dışındadır. Pozitif sayılarda büyük sayının karesi de büyüktür (@prop:sqr-root-order). Bu yüzden kareleri karşılaştırabilir, kökleri bir yana bırakabilirsiniz.

::: proposition prop:dist-inside (İçinde, üzerinde ya da dışında)
$P(x, y)$ bir nokta olsun ve $(x - a)^2 + (y - b)^2$ ile $r^2$'yi karşılaştırın. Küçükse $P$, merkezi $(a, b)$ ve yarıçapı $r$ olan çemberin içindedir. Eşitse $P$ çemberin üzerindedir. Büyükse $P$ çemberin dışındadır.
:::

::: example ex:dist-mast (Bir telefon direği)
1 km'lik ızgarası olan bir haritada bir telefon direği $M(2, -1)$ noktasındadır. Direk, 10 km uzaklığa kadar her yere ulaşır. $A(8, 7)$, $B(-5, 4)$ ve $D(10, -8)$ köylerinden hangilerinde sinyal var?

Çözüm. Her uzaklığın karesini $10^2 = 100$ ile karşılaştırın.

- $A$ için: $(8 - 2)^2 + (7 + 1)^2 = 36 + 64 = 100$. Köy çemberin kenarındadır, tam 10 km uzaktadır.
- $B$ için: $(-5 - 2)^2 + (4 + 1)^2 = 49 + 25 = 74$. Bu 100'den küçüktür, bu yüzden $B$ içeridedir ve sinyal alır.
- $D$ için: $(10 - 2)^2 + (-8 + 1)^2 = 64 + 49 = 113$. Bu 100'den büyüktür, bu yüzden $D$ dışarıdadır ve sinyal almaz.

@fig:dist-mast üç köyü gösteriyor. Hiç kök almak gerekmedi.
:::

::: figure fig:dist-mast {fig=s12-dist-mast width=0.5}
Merkezi $M(2, -1)$ ve yarıçapı 10 olan çember. $A$ köyü çemberin üzerinde, $B$ içinde, $D$ ise dışındadır.
:::

::: check chk:dist-circles
1. Merkezi $(-1, 3)$ ve yarıçapı 5 olan çemberin denklemini yazın.
2. $(x - 4)^2 + y^2 = 7$ çemberinin merkezini ve yarıçapını bulun.
3. $(1, 1)$ noktası, $x^2 + (y + 2)^2 = 9$ çemberinin içinde mi, üzerinde mi, dışında mı?
:::
