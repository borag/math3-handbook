---
title: Çemberler ve bölgeler
source: content/S23-vectors-and-complex-numbers/07-complex-plane/03-circles-and-regions.md
source_hash: "dea29719"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z$ cinsinden bir denklem ya da eşitsizlik, karmaşık düzlemin bir nokta kümesini anlatır. $|z - c|$, $z$'den $c$'ye olan uzaklık olduğu için bu kümelerin birçoğunu görmek kolaydır.

## Çemberler

::: proposition prop:plane-circle (Çember)
$c = p + qi$ bir karmaşık sayı ve $r > 0$ bir gerçek sayı olsun. Merkezi $c$ ve yarıçapı $r$ olan çember, şu eşitliği sağlayan $z$ noktalarından oluşur:
$$ |z - c| = r $$ {#eq:plane-circle}
$z = x + yi$ için bu denklem $(x - p)^2 + (y - q)^2 = r^2$ olur.
:::

::: proof
@eq:plane-distance gereğince $|z - c|$, $z$ ile $c$ arasındaki uzaklıktır. Bu yüzden @eq:plane-circle eşitliği tam da $c$'ye uzaklığı $r$ olan noktalarda, yani çemberin noktalarında sağlanır. $|z - c|$ ve $r$ negatif değildir, bu yüzden @eq:plane-circle eşitliği ancak ve ancak $|z - c|^2 = r^2$, yani $(x - p)^2 + (y - q)^2 = r^2$ ise sağlanır.
:::

::: lean prop:plane-circle
:::

Buna göre $|z - (2 + i)| = 2$ denklemi, merkezi $2 + i$ ve yarıçapı 2 olan çemberi verir (@fig:plane-circle (a)). Koordinatlarla bu denklem $(x - 2)^2 + (y - 1)^2 = 4$ olur. Karmaşık biçim daha kısadır ve merkezi ile yarıçapı hemen gösterir.

::: pitfall pit:plane-centre-sign (Merkezin işareti)
$|z + 1 - 2i| = 1$ çemberinin merkezi $1 - 2i$ değildir. Önce denklemi @eq:plane-circle biçiminde yazın: $z + 1 - 2i = z - (-1 + 2i)$. Demek ki merkez $-1 + 2i$'dir (@fig:plane-circle (b)). Aynı biçimde $|z + 3| = 2$, merkezi $-3$ olan çemberdir.
:::

::: figure fig:plane-circle {fig=s23-plane-circle width=0.8}
(a) $|z - (2 + i)| = 2$ çemberi: üzerindeki her $z$ noktasının $2 + i$ merkezine uzaklığı 2'dir. (b) $|z + 1 - 2i| = 1$ çemberinin merkezi $-1 + 2i$'dir. $1 - 2i$ noktası ise merkezin tersidir ve sık verilen yanlış cevaptır.
:::

Bazı denklemler önce bir adım ister. $|2z - 6i| = 4$ denklemi, @prop:plane-modulus-rules önermesinin (c) maddesi gereğince $2|z - 3i| = 4$ olur, yani $|z - 3i| = 2$ çemberidir.

## Bölgeler

Eşittir işareti bir eşitsizliğe dönüşürse bir bölge elde ederiz:

- $|z - c| < r$ çemberin iç bölgesidir;
- $|z - c| \le r$ [daire]{.idx}dir, yani çember ile iç bölgesinin birleşimidir;
- $|z - c| > r$ çemberin dış bölgesidir.

Gerçek ve sanal kısımlar üzerindeki koşullar yarı düzlemler ve şeritler verir. Örneğin $\operatorname{Re} z > 1$, $x = 1$ düşey doğrusunun sağındaki yarı düzlemdir ve $-1 \le \operatorname{Im} z \le 1$ yatay bir şerittir. Bir resimde bir kenar bölgeye aitse düz çizgiyle, ait değilse kesik çizgiyle çizeriz (@fig:plane-regions).

::: figure fig:plane-regions {fig=s23-plane-regions width=0.9}
Üç bölge. (a) Kenarıyla birlikte $|z - 1 - i| \le 1$ dairesi. (b) Merkezi 0 olan iki çember arasındaki $1 \le |z| \le 2$ halkası. (c) $\operatorname{Re} z > 1$ yarı düzlemi; kenarı kesik çizgiyle çizilmiştir, çünkü $\operatorname{Re} z = 1$ olan noktalar bölgeye ait değildir.
:::

## Eşit uzaklıklar

::: example ex:plane-bisector
$|z - 2| = |z - 2i|$ olan $z$ noktalarını bulun.

Bunlar $2$ ve $2i$ noktalarına eşit uzaklıktaki noktalardır. Geometride $2$'den $2i$'ye giden doğru parçasının [orta dikme]{.idx}sini oluştururlar. Bunu koordinatlarla kontrol edelim. $z = x + yi$ için iki tarafın karesini alın:
$$ (x - 2)^2 + y^2 = x^2 + (y - 2)^2. $$
Açın ve $x^2$ ile $y^2$'yi sadeleştirin: $-4x + 4 = -4y + 4$, yani $y = x$. Küme $y = x$ doğrusudur (@fig:plane-loci (a)). Bu doğru, doğru parçasının $1 + i$ orta noktasından geçer ve doğru parçasına diktir.
:::

İki uzaklığın oranı 1'den farklıysa küme bir çemberdir.

::: example ex:plane-apollonius
$|z - 3| = 2|z|$ olan $z$ noktalarını bulun.

$z = x + yi$ için iki tarafın karesini alın: $(x - 3)^2 + y^2 = 4(x^2 + y^2)$. Açın: $x^2 - 6x + 9 + y^2 = 4x^2 + 4y^2$, yani $3x^2 + 6x + 3y^2 = 9$ ve $x^2 + 2x + y^2 = 3$. Tam kareye tamamlayın:
$$ (x + 1)^2 + y^2 = 4. $$
Demek ki küme, merkezi $-1$ ve yarıçapı 2 olan $|z + 1| = 2$ çemberidir (@fig:plane-loci (b)). İki noktayı kontrol edin: $z = 1$ için $|1 - 3| = 2 = 2|1|$, $z = -3$ için $|-6| = 6 = 2|-3|$ bulunur.
:::

Bu türden bir çembere [Apollonius çemberi]{.idx} denir. @exr:plane-apollonius-general alıştırması, 0 ve 1 noktaları için 1'den farklı her oranın bir çember verdiğini gösterir.

::: figure fig:plane-loci {fig=s23-plane-loci width=0.9}
(a) $|z - 2| = |z - 2i|$ olan noktalar, 2'den $2i$'ye giden doğru parçasının orta dikmesi olan $y = x$ doğrusunu oluşturur. (b) $|z - 3| = 2|z|$ olan noktalar, merkezi $-1$ ve yarıçapı 2 olan çemberi oluşturur. İşaretli $z = -1 + 2i$ noktası için uzaklıklar $\sqrt{20}$ ve $\sqrt{5}$'tir.
:::

::: check chk:plane-circles
1. $|z - 3 + i| = 4$ ve $|2z - 4| = 6$ çemberlerinin merkezini ve yarıçapını verin.
2. $1 + 2i$ noktası $|z - 4 - 6i| = 5$ çemberinin içinde mi, üzerinde mi, dışında mı?
3. Hangi $z$ noktaları için $|z + i| = |z - i|$ olur?
:::
