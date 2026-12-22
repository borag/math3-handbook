---
title: Çemberler ve teğetler
source: content/S16-euclidean-geometry/12-coordinate-proofs/05-cop-circles.md
source_hash: "f35559fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çember, merkezine sabit uzaklıktaki noktaların kümesidir. Uzaklık formülü bunu bir denkleme dönüştürür. Bu kısım, Bölüm 8'deki teğet, kesen ve noktanın kuvveti sözcüklerini kullanır. Buraya Bölüm 7'den gelen bir okurun yalnızca @def:cir-tangent ve @def:cir-power tanımlarına ihtiyacı vardır.

::: definition def:cop-circle-equation (Çemberin denklemi)
Bir çemberin merkezi $C = (a, b)$, yarıçapı $r > 0$ olsun. Bu merkezli ve bu yarıçaplı çemberin denklemi, yani **çemberin denklemi** şudur:
$$ (x - a)^2 + (y - b)^2 = r^2 . $$ {#eq:cop-circle}
:::

Bir $P = (x, y)$ noktası, $CP = r$ olduğunda çemberin üzerindedir. $CP$ ve $r$ negatif olmayan sayılardır, bu yüzden bu, ancak ve ancak $CP^2 = r^2$ ise gerçekleşir ve @eq:cop-distance gereğince bu eşitlik @eq:cop-circle denklemidir. Yani çemberin noktaları, koordinatları denklemi sağlayan noktalardır; başka nokta yoktur. Merkez orijin olduğunda denklem $x^2 + y^2 = r^2$ olur.

## Denklemden merkeze

@eq:cop-circle denklemini açarsak şu biçimde bir denklem elde ederiz:
$$ x^2 + y^2 + dx + ey + f = 0 . $$
Geri dönmek için S15'teki gibi $x$ ve $y$ için ayrı ayrı tam kareye tamamlayın.

::: example ex:cop-circle-square (Merkezi ve yarıçapı bulmak)
$x^2 + y^2 - 6x + 4y - 12 = 0$ denklemini alın. Kareleri tamamlayın:
$$ (x^2 - 6x + 9) + (y^2 + 4y + 4) = 12 + 9 + 4 , \qquad (x - 3)^2 + (y + 2)^2 = 25 . $$
Demek ki noktalar, merkezi $(3, -2)$ ve yarıçapı 5 olan çemberi oluşturur.

Bu biçimdeki her denklem bir çember vermez. $x^2 + y^2 + 2x + 5 = 0$ denklemi $(x + 1)^2 + y^2 = -4$ olur. Sol taraf hiçbir zaman negatif değildir, bu yüzden bu denklemi hiçbir nokta sağlamaz. Aynı biçimde $(x + 1)^2 + y^2 = 0$ denklemini yalnızca $(-1, 0)$ noktası sağlar.
:::

## Bir doğru ve bir çember

Bir doğru ile bir çemberin ortak noktalarını bulmak için doğrunun denklemini çemberin denkleminde yerine koyun. Bu, tek bilinmeyenli ikinci dereceden bir denklem verir.

::: example ex:cop-line-circle (Bir doğru ile bir çemberin ortak noktaları)
$x^2 + y^2 = 25$ çemberi ile $y = x + 1$ doğrusunun ortak noktalarını bulun.

$y = x + 1$ değerini çemberin denkleminde yerine koyun: $x^2 + (x + 1)^2 = 25$, yani $2x^2 + 2x - 24 = 0$ ya da $x^2 + x - 12 = 0$. Bu, $(x - 3)(x + 4) = 0$ demektir, dolayısıyla $x = 3$ ya da $x = -4$ olur. Ortak noktalar $(3, 4)$ ve $(-4, -3)$'tür ve doğru bir kesendir.
:::

İkinci dereceden bir denklemin diskriminantı pozitif, sıfır ya da negatif olduğunda sırasıyla iki, bir ya da sıfır gerçek kökü vardır. Her kök bir ortak nokta verir. Yani bir doğru bir çemberle iki noktada ya da tek bir noktada kesişir ya da hiç kesişmez. Bölüm 8, merkezin doğruya uzaklığı $d$'den aynı üç durumu bulmuştu (@prop:cir-line-distance). Koordinatlarda teğet durumu, diskriminantın 0'a eşit olduğu durumdur. @exr:cop-line-circle alıştırması, bir doğru ailesindeki teğetleri bulmak için bunu kullanır.

İki çember de aynı işlemlere götürür. $x^2 + y^2 = 25$ ve $(x - 6)^2 + y^2 = 25$ çemberlerini alın. İkinci denklemi birinciden çıkarırsak $x^2$ ve $y^2$ kareleri sadeleşir ve geriye $12x - 36 = 0$ kalır. Yani her ortak nokta $x = 3$ doğrusu üzerindedir ve bu durumda $y^2 = 16$ olur: çemberler $(3, 4)$ ve $(3, -4)$ noktalarında kesişir. Genel olarak, merkezleri farklı iki çemberin denklemlerinin farkı bir doğrunun denklemidir, dolayısıyla iki çemberin ortak noktaları bir çemberle bir doğrunun ortak noktalarıdır. Bunlar ikinci dereceden tek bir denklemden gelir ve koordinatları için en çok karekök gerekir. Bölüm 11, cetvel ve pergelle çizilebilen uzunlukları anlatırken bu olguyu kullanır.

## Bir noktadaki teğet

::: proposition prop:cop-tangent (Çemberin bir noktasındaki teğet)
$P = (p, q)$, $x^2 + y^2 = r^2$ çemberinin bir noktası olsun. Çemberin $P$ noktasındaki teğeti şu doğrudur:
$$ px + qy = r^2 . $$ {#eq:cop-tangent}
:::

::: proof
$p^2 + q^2 = r^2 > 0$ olduğundan $p$ ve $q$ sayılarının ikisi birden 0 değildir. Bu yüzden @eq:cop-tangent bir $\ell$ doğrusunun denklemidir (@sec:cop-lines). $p \cdot p + q \cdot q = r^2$ olduğundan $P$ noktası $\ell$ üzerindedir.

$Q = (x, y)$, $\ell$ üzerinde herhangi bir nokta ve $O$ orijin olsun. @eq:cop-distance gereğince şu eşitlik bulunur:
$$ PQ^2 = (x - p)^2 + (y - q)^2 = (x^2 + y^2) - 2(px + qy) + (p^2 + q^2) = OQ^2 - 2r^2 + r^2 = OQ^2 - r^2 . $$
Yani @fig:cop-circle (a) içindeki gibi $OQ^2 = r^2 + PQ^2$ olur. $Q \ne P$ ise $OQ > r$ olur ve $Q$ çemberin üzerinde değildir. Demek ki $\ell$ çemberle yalnızca $P$ noktasında kesişir ve $\ell$, $P$ noktasında bir teğettir (@def:cir-tangent). @thm:cir-tangent-radius (b) gereğince $P$ noktasındaki her teğet $OP$'ye diktir ve $P$'den geçen doğrulardan yalnızca biri $OP$'ye diktir (@thm:prf-perpendicular-unique). Bu yüzden $\ell$, $P$ noktasındaki teğettir.
:::

::: figure fig:cop-circle {fig=s16-cop-circle width=0.8}
(a) $x^2 + y^2 = 4$ çemberi ve $P$ noktasındaki teğet. Teğetin her $Q$ noktası için $OQ^2 = r^2 + PQ^2$ olur, bu yüzden $Q \ne P$ ise $Q$ çemberin dışındadır. (b) Çapı $AB$ olan çemberin bir $P$ noktası: $PA$ ile $PB$'nin eğimlerinin çarpımı $-1$'dir.
:::

Bu ispat, $OPQ$ üçgeninde cebirle bulunmuş Pisagor bağıntısıdır. $p \ne 0$ ve $q \ne 0$ ise $OP$ doğrusunun eğimi $\frac{q}{p}$, teğetin eğimi $-\frac{p}{q}$ olur. Çarpım, @thm:cop-perpendicular teoreminin gerektirdiği gibi $-1$'dir.

::: example ex:cop-tangent (Sayılarla bir teğet)
$(3, 4)$ noktası $x^2 + y^2 = 25$ çemberinin üzerindedir. Bu noktadaki teğet $3x + 4y = 25$ doğrusudur. Merkezi orijin olmayan, $(a, b)$ olan bir çember için orijini merkeze taşıyın: @eq:cop-circle çemberinin $(p, q)$ noktasındaki teğeti $(p - a)(x - a) + (q - b)(y - b) = r^2$ doğrusudur.
:::

## Yarım çemberdeki açı

::: example ex:cop-thales (Eğimlerle yarım çemberi gören açı)
@cor:cir-semicircle (a) sonucunu yeniden ispatlıyoruz. Çemberin merkezini orijine, $AB$ çapını $x$ eksenine koyun: $A = (-r, 0)$ ve $B = (r, 0)$. $P = (x, y)$, çemberin $A$ ve $B$'den farklı bir noktası olsun. O zaman $y \ne 0$ olur, dolayısıyla $x^2 = r^2 - y^2 < r^2$ ve $x \ne \pm r$'dir. $PA$ ve $PB$ doğrularının eğimleri $\frac{y}{x + r}$ ve $\frac{y}{x - r}$'dir ve şu eşitlik sağlanır:
$$ \frac{y}{x + r} \cdot \frac{y}{x - r} = \frac{y^2}{x^2 - r^2} = \frac{y^2}{-y^2} = -1 . $$
@thm:cop-perpendicular gereğince $PA \perp PB$ olur, yani $\angle APB = 90^\circ$. Karşıtı olan (b) şıkkı @exr:cop-thales-converse alıştırmasıdır.
:::

## Noktanın kuvveti

::: remark rem:cop-power (Köklerin çarpımı olarak noktanın kuvveti)
Bölüm 8, $P$'den geçen ve çemberi $A$ ile $B$ noktalarında kesen her doğru için $PA \cdot PB = |OP^2 - r^2|$ olduğunu ispatlamıştı (@prop:cir-power). Koordinatlar ikinci bir ispat verir. Merkezi orijine koyun, $P = (p, q)$ olsun ve $P$'nin kuvveti için $f = p^2 + q^2 - r^2$ yazın. $P$'den geçen bir doğru şu noktaların kümesidir:
$$ X_t = (p + t u,\ q + t v) $$
burada $t$ bütün sayıları alır, $u^2 + v^2 = 1$'dir ve $P X_t = |t|$ olur (@exr:cop-line-points). $X_t$ noktası şu durumda çemberin üzerindedir:
$$ (p + tu)^2 + (q + tv)^2 = r^2 , \qquad \text{yani} \qquad t^2 + 2(pu + qv)\,t + f = 0 . $$
Doğru çemberi $A = X_{t_1}$ ve $B = X_{t_2}$ noktalarında kesiyorsa $t_1$ ve $t_2$ bu denklemin kökleridir ve çarpımları $f$'dir (S15, Bölüm 11). Yani $PA \cdot PB = |t_1| \cdot |t_2| = |f|$ olur ve çarpım $P$'den geçen bütün doğrular için aynıdır. $P$'den çizilen bir teğet için iki kök tek bir $t_0$ köküne dönüşür ve $PT^2 = t_0^2 = f$ olur.
:::

::: check chk:cop-circles
1. $x^2 + y^2 + 8x - 2y + 8 = 0$ çemberinin merkezini ve yarıçapını bulun.
2. $x^2 + y^2 = 10$ çemberinin $(1, -3)$ noktasındaki teğetini bulun.
3. $x + y = 4$ doğrusu $x^2 + y^2 = 4$ çemberiyle kesişir mi?
:::
