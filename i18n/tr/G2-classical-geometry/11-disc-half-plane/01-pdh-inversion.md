---
title: Bir çembere göre evirtim
source: content/G2-classical-geometry/11-disc-half-plane/01-pdh-inversion.md
source_hash: "6737915e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğruya göre yansıma doğruyu sabit tutar ve doğrunun iki tarafının yerini değiştirir. Evirtim aynısını bir çember için yapar: çemberi sabit tutar, içiyle dışının yerini değiştirir.

::: definition def:pdh-inversion (Bir çembere göre evirtim)
$C$, merkezi $O$ ve yarıçapı $r$ olan bir çember olsun. $C$ için **çembere göre evirtim** (inversion in a circle), her $P \ne O$ noktasını, $O$'dan çıkıp $P$'den geçen ışın üzerinde şu koşulu sağlayan $P'$ noktasına götürür:
$$OP \cdot OP' = r^2.$$
Bu dönüşümü $\iota_C$ ile, $C$'nin merkezi $a$ ve yarıçapı $r$ ise $\iota_{a,r}$ ile gösteririz.
:::

::: lean def:pdh-inversion
:::

$C$'nin bir noktası sabit kalır, $C$'nin içindeki bir nokta dışarı gider, $O$'ya yakın bir nokta da çok uzağa gider. $OP' \cdot OP = r^2$ de olduğundan $\iota_C(P') = P$ olur, yani $\iota_C \circ \iota_C$ birim dönüşümdür. Merkezin görüntüsü yoktur. Düzleme bir $\infty$ noktası ekler ve $\iota_C(O) = \infty$, $\iota_C(\infty) = O$ alırız. O zaman $\iota_C$, $\mathbb{C} \cup \{ \infty \}$ kümesinin birebir örten bir dönüşümü olur.

## Formül

Karmaşık düzlemde $a$'dan çıkıp $z$'den geçen ışın, $t > 0$ olmak üzere $a + t(z - a)$ noktalarından oluşur.

::: proposition prop:pdh-inversion-complex (Karmaşık biçimde evirtim)
Merkezi $a$ ve yarıçapı $r$ olan çembere göre evirtim şudur:
$$\iota_{a,r}(z) = a + \frac{r^2}{\overline{z} - \overline{a}}.$$
:::

::: proof
Görüntü, $t > 0$ ve $t |z - a|^2 = r^2$ olmak üzere $a + t(z - a)$ noktasıdır. Buradan $t = r^2 / |z - a|^2$ bulunur. @prop:cx-conj-rules gereğince $|z - a|^2 = (z - a)(\overline{z} - \overline{a})$ olur, dolayısıyla $t(z - a) = r^2 / (\overline{z} - \overline{a})$ elde edilir.
:::

::: lean prop:pdh-inversion-complex
:::

Birim çember için formül $\iota_{0,1}(z) = 1 / \overline{z}$ olur. $s(z) = a + rz$ dönüşümü bir benzerlik dönüşümüdür (@prop:ipl-complex-form) ve
$$\iota_{a,r} = s \circ \iota_{0,1} \circ s^{-1},$$
çünkü $w = (z - a)/r$ için $s(1 / \overline{w})$ ifadesi $a + r^2 / (\overline{z} - \overline{a})$'ya eşittir.

## Tek bir aile olarak çemberler ve doğrular

$O$'dan geçen bir doğru $\iota_C$ altında kendisine gider. $O$'dan geçmeyen bir doğru ise, @fig:pdh-inversion içindeki resmin gösterdiği gibi, bir çembere gider. Doğruları ve çemberleri birlikte ele almak için onlara tek bir denklem veririz.

::: definition def:pdh-generalized-circle (Genelleştirilmiş çember)
Düzlemin şu denklemi sağlayan $z$ noktalarının kümesine **genelleştirilmiş çember** (generalized circle) denir:
$$A |z|^2 + \overline{B} z + B \overline{z} + C = 0,$$
burada $A$ ve $C$ gerçek, $B$ karmaşık sayıdır ve $|B|^2 > AC$ olur. $A = 0$ ise kümeye $\infty$ noktasını da ekleriz.
:::

::: lean def:pdh-generalized-circle
:::

$(A, B, C)$ üçlüsü, küme tarafından $0$'dan farklı bir gerçek çarpan farkıyla belirlenir. $A \ne 0$ ise $A$'ya bölün. $|z + B/A|^2 = |z|^2 + (\overline{B} z + B \overline{z})/A + |B|^2/A^2$ eşitliğiyle denklem şu biçimi alır:
$$\Big| z + \frac{B}{A} \Big|^2 = \frac{|B|^2 - AC}{A^2},$$
bu da merkezi $-B/A$ ve yarıçapı $\sqrt{|B|^2 - AC} / |A|$ olan çemberdir. $A = 0$ ise $B \ne 0$ olur ve denklem $2 \operatorname{Re}(\overline{B} z) + C = 0$ biçimini alır; bu, normali $B$ olan bir doğrudur. Tersine, $|z - c| = r$ çemberi $(1, -c, |c|^2 - r^2)$ üçlüsüdür (@prop:plane-circle) ve her doğrunun $A = 0$ olan bir üçlüsü vardır. $0$'dan geçen çemberler, $C = 0$ olan üçlülerdir.

::: theorem thm:pdh-inversion-circles (Evirtim çemberleri çemberlere götürür) {lean="none: Mathlib has the image of a sphere through the centre of an inversion, but not the image of each generalized circle"}
Bir evirtim her genelleştirilmiş çemberi bir genelleştirilmiş çemberin üzerine götürür. Birim çember için $(A, B, C)$ üçlüsünün görüntüsü $(C, B, A)$ üçlüsüdür.
:::

::: proof
$\iota = \iota_{0,1}$ ve $w = \iota(z) = 1 / \overline{z}$ olsun; böylece $z = 1 / \overline{w}$ olur. Bunu denklemde yerine koyun ve $|w|^2 = w \overline{w}$ ile çarpın:
$$\frac{A}{|w|^2} + \frac{\overline{B}}{\overline{w}} + \frac{B}{w} + C = 0 \iff A + \overline{B} w + B \overline{w} + C |w|^2 = 0.$$
Demek ki $w$, $(C, B, A)$ üçlüsünün üzerindedir ve $|B|^2 > CA$ hâlâ geçerlidir. $0$ ve $\infty$ noktaları da uyuşur: $0$ ancak ve ancak $C = 0$ ise $(A, B, C)$ üzerindedir ve o zaman $\infty$, ilk bileşeni $0$ olan görüntünün üzerindedir. Başka bir çember için $\iota_{a,r} = s \circ \iota \circ s^{-1}$ eşitliğini kullanın. Bir benzerlik dönüşümü doğruları doğrulara, çemberleri çemberlere götürür.
:::

Böylece $O$ merkezinden geçen bir çember $O$'dan geçmeyen bir doğruya, $O$'dan geçmeyen bir çember $O$'dan geçmeyen bir çembere gider; $O$'dan geçen doğrular ise küme olarak sabit kalır.

::: figure fig:pdh-inversion {fig=g2-pdh-inversion width=0.62}
Birim çembere göre evirtim. $P$ noktası ve görüntüsü $P'$, $O$'dan çıkan aynı ışın üzerindedir ve $OP \cdot OP' = 1$ olur. $\operatorname{Re} z = 1/2$ doğrusu $O$'dan geçen $|z - 1| = 1$ çemberine gider; $1.6 i$ etrafındaki küçük çember de içeride bir çembere gider.
:::

::: example ex:pdh-inversion-line (Bir doğru çember olur)
$\operatorname{Re} z = 1/2$ doğrusu $z + \overline{z} - 1 = 0$ doğrusudur, yani $(0, 1, -1)$ üçlüsüdür. Birim çembere göre evirtim $(-1, 1, 0)$ üçlüsünü verir; bu da $-|z|^2 + z + \overline{z} = 0$, yani $|z - 1|^2 = 1$ demektir. Doğrunun $1/2$ ve $1/2 \pm i/2$ noktaları, bu çemberin üzerindeki $2$ ve $1 \pm i$ noktalarına gider.
:::

Bir doğruya göre yansımanın formülü de aynı biçimdedir. $\overline{B} z + B \overline{z} + C = 0$ doğrusuna göre yansıma, $z$ noktasını $B$ normali boyunca doğruya uzaklığının iki katı kadar taşır ve kısa bir hesap $z \mapsto -(B \overline{z} + C) / \overline{B}$ verir. Bir çember için, $(1, -a, |a|^2 - r^2)$ üçlüsüyle @prop:pdh-inversion-complex önermesi $-(B \overline{z} + C)/(\overline{z} + \overline{B})$ verir. İkisi de tek bir formülün özel durumudur:
$$z \mapsto -\frac{B \overline{z} + C}{A \overline{z} + \overline{B}}$$
dönüşümü $A \ne 0$ iken $(A, B, C)$ üçlüsüne göre evirtim, $A = 0$ iken ise ona göre yansımadır. Bundan sonra bir doğruya göre yansımaya o doğruya göre evirtim diyeceğiz.

## Açılar

::: theorem thm:pdh-inversion-angles (Evirtim açıları korur) {lean="none: Mathlib has the derivative of an inversion, but not the fact that it keeps angles"}
İki eğri bir $P \ne O$ noktasında $\theta$ açısıyla kesişiyorsa, bunların bir evirtim altındaki görüntüleri $\iota(P)$ noktasında $\theta$ açısıyla kesişir. Evirtim yönü ters çevirir.
:::

::: proof
$s$ benzerliği sayesinde birim çemberi ele almak yeterlidir. Gerçek koordinatlarda $\iota(x) = x / |x|^2$ olur. Kısmi türevleri şunlardır:
$$\frac{\partial}{\partial x_j} \frac{x_i}{|x|^2} = \frac{\delta_{ij}}{|x|^2} - \frac{2 x_i x_j}{|x|^4},$$
dolayısıyla $x$ noktasındaki türev, $u = x / |x|$ olmak üzere $|x|^{-2} (I - 2 u u^{\mathsf{T}})$ matrisidir. $I - 2 u u^{\mathsf{T}}$ matrisi, $0$'dan geçen ve $u$'ya dik olan doğruya göre yansımadır. Bu matris iki teğet vektör arasındaki açıyı korur ve determinantı $-1$'dir; $|x|^{-2} > 0$ çarpanı ise bunların hiçbirini değiştirmez.
:::

İspat, evirtimin uzunlukları ne kadar uzattığını da gösterir. Evirtim $x$ yakınında kısa uzunlukları $|x|^{-2}$ ile, $\iota_{a,r}$ ise $r^2 / |z - a|^2$ ile çarpar. Bunu @sec:pdh-metric kısmında kullanacağız.

## Dik çemberler

::: definition def:pdh-orthogonal-circles (Dik çemberler)
Bir $P$ noktasında kesişen iki çemberin $P$'deki teğetleri dik ise bu çemberlere **dik çemberler** (orthogonal circles) denir. Bir doğru bir çemberin merkezinden geçiyorsa doğru ile çember diktir.
:::

::: lean def:pdh-orthogonal-circles
:::

::: lemma lem:pdh-power-of-point (Dik çemberler ve noktanın kuvveti) {lean="none: this library has not stated it yet"}
$C_1$ ve $C_2$ çemberlerinin merkezleri $O_1$, $O_2$ ve yarıçapları $r_1$, $r_2$ olsun. Şunlar denktir.

1. $C_1$ ve $C_2$ diktir.
2. $O_1 O_2^2 = r_1^2 + r_2^2$.
3. $O_1$'in $C_2$'ye göre kuvveti $r_1^2$'dir.

İki genelleştirilmiş çember, $(A_1, B_1, C_1)$ ve $(A_2, B_2, C_2)$ üçlüleri için ancak ve ancak $2 \operatorname{Re}(B_1 \overline{B_2}) = A_1 C_2 + A_2 C_1$ ise diktir.
:::

::: proof
$C_1$ ve $C_2$, $P$ noktasında kesişsin. $C_2$'nin $P$'deki teğeti $O_2 P$'ye diktir (@thm:cir-tangent-radius). Dolayısıyla teğetler ancak ve ancak $O_2 P$, $C_1$'in teğeti boyunca uzanıyorsa, yani $O_1 P \perp O_2 P$ ise diktir. Pisagor teoremi ve karşıtı gereğince bu, madde 2'dir. Madde 2 geçerliyse $|r_1 - r_2| < O_1 O_2 < r_1 + r_2$ olur, yani çemberler gerçekten kesişir. Madde 3, @def:cir-power tanımındaki $O_1 O_2^2 - r_2^2$ kuvvetiyle yazılmış madde 2'dir. $A_1 = A_2 = 1$ olan üçlüler için merkezler $-B_1$ ve $-B_2$'dir ve madde 2, $|B_1 - B_2|^2 = |B_1|^2 - C_1 + |B_2|^2 - C_2$ biçimini alır; bu da $2 \operatorname{Re}(B_1 \overline{B_2}) = C_1 + C_2$ demektir. $A_1 = 0$ olan doğru durumu, doğrunun $-B_2$ merkezinden geçtiğini söyler.
:::

Birim çember $(1, 0, -1)$ üçlüsüdür. Bir $(A, B, C)$ genelleştirilmiş çemberi ancak ve ancak $0 = -A + C$, yani $A = C$ ise birim çembere diktir. Bunlar sonraki teoremin çemberleridir; @fig:pdh-orthogonal içindeki resimde çizilmişlerdir.

::: theorem thm:pdh-orthogonal-fixed (Dik çemberler sabittir) {lean="none: this library has not stated it yet"}
$C$, merkezi $O$ olan bir çember olsun.

1. $\iota_C$ evirtimi, $C$'ye dik olan her çemberi kendi üzerine götürür.
2. $P \ne O$ noktası $C$ üzerinde değilse, $P$ ve $\iota_C(P)$ noktalarından geçen her çember $C$'ye diktir.
:::

::: proof
1. $D$, $C$'ye dik olsun. @lem:pdh-power-of-point gereğince $O$'nun $D$'ye göre kuvveti $r^2 > 0$'dır, yani $O$, $D$'nin dışındadır. $P$, $D$ üzerinde olsun. $OP$ doğrusu $D$'yi $P$'de ve ikinci bir $Q$ noktasında keser; doğru teğetse $Q = P$ olur. @prop:cir-power gereğince $OP \cdot OQ = r^2$ olur. $O$, $D$'nin dışında olduğundan $Q$, $O$'dan çıkıp $P$'den geçen ışın üzerindedir. Demek ki $Q = \iota_C(P)$ olur ve $\iota_C$, $D$'yi $D$'nin içine götürür. $\iota_C$ kendi tersi olduğundan $D$'yi $D$'nin üzerine götürür.
2. $D$, $P$ ve $P' = \iota_C(P)$ noktalarından geçsin. $P$ ve $P'$, $O$'dan çıkan aynı ışın üzerindedir, dolayısıyla $O$, $D$'nin dışındadır ve @prop:cir-power gereğince $O$'nun kuvveti $OP \cdot OP' = r^2$ olur. Böylece @lem:pdh-power-of-point gereğince $D$, $C$'ye diktir.
:::

::: figure fig:pdh-orthogonal {fig=g2-pdh-orthogonal width=0.6}
Birim çember $C$'ye dik üç çember. Bir kesişim noktasında iki çemberin yarıçapları diktir, bu yüzden $O_1 O^2 = 1 + r_1^2$ olur. $P$ ve $P' = \iota_C(P)$ noktalarından geçen çember bunlardan biridir ve $\iota_C$ her birini kendi üzerine götürür.
:::

::: check chk:pdh-inversion
1. $2 + 2i$ noktasının birim çembere göre evirtim altındaki görüntüsünü bulun.
2. $|z - 2| = 1$ çemberinin birim çembere göre evirtim altındaki görüntüsünü bulun.
3. $|z| = 1$ ve $|z - 2| = \sqrt{3}$ çemberleri dik midir?
:::
