---
title: Çapraz oran
source: content/G2-classical-geometry/09-projective-maps/03-pmap-cross-ratio.md
source_hash: "3c45df40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pmap-perspectivities kısmında gösterileceği gibi, bir projektif dönüşüm bir doğrunun üç noktasını bir doğrunun herhangi üç noktasına götürebilir. Yani üç noktanın bir değişmezi yoktur, ama dört noktanın bir değişmezi vardır.

$L$, $\mathbf{P}^2(F)$ içinde bir doğru olsun, yani $2$ boyutlu bir $W$ alt uzayı için $L = \mathbf{P}(W)$ olsun. $W$ için bir taban seçin. $W$ içinde bu tabana göre $x = (x_1, x_2)$ ve $y = (y_1, y_2)$ vektörleri için şunu yazın:
$$|x\, y| = x_1 y_2 - x_2 y_1.$$
Bu, iki koordinat sütununun [[determinant|determinantıdır]]. Bu değer ancak ve ancak $[x] = [y]$ ise $0$ olur.

::: definition def:pmap-cross-ratio (Çapraz oran)
$A = [a]$, $B = [b]$, $C = [c]$ ve $D = [d]$ bir doğrunun noktaları olsun; $A$, $B$, $C$ farklı ve $D \ne A$ olsun. Bunların **çapraz oran**ı (cross ratio) şudur:
$$(A, B; C, D) = \frac{|c\, a|\, |d\, b|}{|c\, b|\, |d\, a|}.$$
:::

::: lean def:pmap-cross-ratio
:::

::: lemma lem:pmap-cross-ratio-coordinates (Bir koordinatta çapraz oran)
Çapraz oran, $a, b, c, d$ vektörlerine ya da $W$ için seçilen tabana bağlı değildir. $L$'nin noktaları $t \in F$ için $[t : 1]$ ya da $\infty = [1 : 0]$ biçiminde yazılırsa şu eşitlik geçerlidir:
$$(A, B; C, D) = \frac{(c - a)(d - b)}{(c - b)(d - a)},$$
burada $\infty$ içeren çarpanlar atılır.
:::

::: proof
$a$, $b$, $c$, $d$ vektörlerinin her biri payda bir kez, paydada bir kez bulunur. Bu yüzden bir vektör üzerindeki $\lambda \ne 0$ çarpanı sadeleşir. Matrisi $M$ olan bir taban değişikliği her $|x\, y|$ değerini $\det M$ ile çarpar ve bu çarpanlar da sadeleşir. $x = (s, 1)$ ve $y = (t, 1)$ için $|x\, y| = s - t$ elde ederiz ve bu, formülü verir. $a = (1, 0)$ ise $|c\, a| = |d\, a| = -1$ olur ve bu iki çarpan sadeleşir. Öteki durumlar da aynıdır.
:::

::: lean lem:pmap-cross-ratio-coordinates
:::

$A = \infty$, $B = 0$ ve $C = 1$ için formül $(\infty, 0; 1, d) = d$ verir. Yani çapraz oran, $A$, $B$, $C$ noktalarını $\infty$, $0$, $1$ noktalarına yerleştiren koordinat sisteminde $D$'nin koordinatıdır. Özel olarak $(A, B; C, B) = 0$ ve $(A, B; C, C) = 1$ olur.

Doğrular arasındaki bir $\varphi \colon \mathbf{P}(W) \to \mathbf{P}(W')$ dönüşümü, birebir örten bir $T \colon W \to W'$ doğrusal dönüşümü için $\varphi([w]) = [Tw]$ ise projektiftir. Düzlemin bir projektif dönüşümünün her doğruya kısıtlaması böyle bir dönüşümdür.

::: theorem thm:pmap-cross-ratio-invariant (Projektif dönüşümler çapraz oranı korur)
$\varphi$ doğrular arasında bir projektif dönüşüm olsun. O zaman $(\varphi A, \varphi B; \varphi C, \varphi D) = (A, B; C, D)$ olur.
:::

::: proof
$A$, $B$, $C$, $D$ noktalarının çapraz oranını $W$'nin $u_1, u_2$ tabanında, görüntülerinin çapraz oranını da $W'$'nün $Tu_1, Tu_2$ tabanında hesaplayın. $Tx$ vektörünün ikinci tabandaki koordinatları, $x$'in birinci tabandaki koordinatlarıyla aynıdır. Bu yüzden dört determinant aynıdır.
:::

::: lean thm:pmap-cross-ratio-invariant
:::

$D \mapsto (A, B; C, D)$ fonksiyonu $L$ üzerinde bir koordinat olduğundan, çapraz oranı aynı olan $D$ ve $D'$ noktaları eşittir.

## Altı değer

Dört noktanın $24$ sıralaması vardır. Bunlar en çok altı değer verir.

::: theorem thm:pmap-six-values (Çapraz oranın permütasyonları) {lean="none: this library has not stated it yet"}
$A$, $B$, $C$, $D$ bir doğrunun dört farklı noktası olsun ve $(A, B; C, D) = \lambda$ olsun. O zaman $\lambda \ne 0, 1$ olur ve şu eşitlikler sağlanır:
$$(B, A; C, D) = \frac{1}{\lambda}, \qquad (A, C; B, D) = 1 - \lambda, \qquad (B, A; D, C) = (C, D; A, B) = \lambda.$$
$24$ sıralama şu altı değeri verir: $\lambda$, $1/\lambda$, $1 - \lambda$, $1/(1 - \lambda)$, $(\lambda - 1)/\lambda$ ve $\lambda/(\lambda - 1)$.
:::

::: proof
$0$ ve $1$ değerleri yalnızca $D = B$ ve $D = C$ için ortaya çıkar. $A$ ile $B$'yi değiş tokuş etmek, @def:pmap-cross-ratio içindeki kesri ters çevirir. $(C, D; A, B)$ için her determinantın işareti değişir ve işaretler sadeleşir. İkinci formül için şu özdeşliği kullanırız:
$$|a\, b|\,|c\, d| - |a\, c|\,|b\, d| + |a\, d|\,|b\, c| = 0.$$
Sol tarafı $d$ bakımından doğrusaldır. $d = a$ ve $d = b$ için $0$ olur, bu yüzden her $d$ için $0$ olur. Bunu $|c\, b|\,|d\, a|$ ile bölün ve $|x\, y| = -|y\, x|$ eşitliğini kullanın: bu, $(A, C; B, D) = 1 - \lambda$ verir.

$(A B)$ ve $(B C)$ değiş tokuşları $\lambda \mapsto 1/\lambda$ ve $\lambda \mapsto 1 - \lambda$ verir. Bunlar $A$, $B$, $C$ noktalarının bütün sıralamalarını üretir. $\lambda$'yı koruyan sıralamalar çift değiş tokuşları içerir ve bunlarla $24$ sıralamanın hepsine ulaşılır. İki dönüşüm altı dönüşümden oluşan bir grup üretir ve bu, altı değeri verir.
:::

## Harmonik dörtlüler

$-1$ değeri özeldir, çünkü kendi tersidir.

::: definition def:pmap-harmonic (Harmonik dörtlü)
Bir doğrunun dört farklı $A$, $B$, $C$, $D$ noktası, $(A, B; C, D) = -1$ olduğunda bir **harmonik dörtlü** (harmonic quadruple) oluşturur. Bu durumda $D$'ye, $C$'nin $A$ ve $B$'ye göre harmonik eşleniği denir.
:::

::: lean def:pmap-harmonic
:::

@thm:pmap-six-values gereğince $(B, A; C, D) = -1$ de olur, yani önemli olan $\{A, B\}$ çiftidir, sırası değil. $2$ [[characteristic|karakteristiğinde]] (@def:fld-characteristic) $-1 = 1$ olur ve bir harmonik dörtlü $D = C$ olmasını gerektirirdi. Bu yüzden orada tanımı sağlayan dörtlü yoktur.

::: example ex:pmap-midpoint (Orta nokta ve sonsuz)
$\operatorname{char} F \ne 2$ olsun. Bir haritanın doğrusu üzerinde $M$, $A$ ile $B$'nin orta noktası olsun, yani $m = (a + b)/2$ olsun. O zaman
$$(A, B; M, \infty) = \frac{m - a}{m - b} = \frac{(b - a)/2}{(a - b)/2} = -1.$$
Yani orta nokta, sonsuzdaki noktanın harmonik eşleniğidir. Bir projektif dönüşüm, sonsuzdaki noktayı oynatsa bile harmonik dörtlüyü korur.
:::

Hiçbir üçü bir doğru üzerinde olmayan dört $P$, $Q$, $R$, $S$ noktası ve bunları birleştiren altı doğrudan oluşan yapıya **tam dörtgen** (complete quadrangle) denir. Bu dörtgenin köşegen noktaları $PQ \cap RS$, $PR \cap QS$ ve $PS \cap QR$ noktalarıdır.

::: proposition prop:pmap-complete-quadrilateral (Dörtgenin harmonik özelliği) {lean="none: this library has not stated it yet"}
$\operatorname{char} F \ne 2$ olsun ve $PQRS$ bir tam dörtgen olsun. $A = PQ \cap RS$ ve $B = PS \cap QR$ olsun. $AB$ doğrusu $PR$ ile $C$'de, $QS$ ile $D$'de kesişsin. O zaman $(A, B; C, D) = -1$ olur.
:::

::: proof
Dört nokta bir çatı oluşturur. @thm:pmap-frame ve @thm:pmap-cross-ratio-invariant gereğince $P = [1 : 0 : 0]$, $Q = [0 : 1 : 0]$, $R = [0 : 0 : 1]$ ve $S = [1 : 1 : 1]$ alabiliriz. @thm:rpp-join-meet içindeki vektörel çarpımlar $A = [1 : 1 : 0]$ ve $B = [0 : 1 : 1]$ verir. $AB$ doğrusu $x - y + z = 0$ doğrusudur. Bu doğru, $y = 0$ doğrusu olan $PR$ ile $C = [1 : 0 : -1]$ noktasında, $x = z$ doğrusu olan $QS$ ile $D = [1 : 2 : 1]$ noktasında kesişir. Doğrunun tabanı olarak $a = (1, 1, 0)$ ve $b = (0, 1, 1)$ alınırsa $c = a - b$ ve $d = a + b$ olur; koordinatları $(1, -1)$ ve $(1, 1)$'dir. Böylece
$$(A, B; C, D) = \frac{|c\, a|\,|d\, b|}{|c\, b|\,|d\, a|} = \frac{1 \cdot 1}{1 \cdot (-1)} = -1.$$
:::

@fig:pmap-harmonic içindeki resim, $D$'nin $A$, $B$, $C$ noktalarından pergel kullanmadan yalnızca cetvelle nasıl kurulacağını gösterir. @exr:pmap-fourth-harmonic alıştırması ayrıntıları ister. $2$ karakteristiğinde ispat $C = D$ verir, yani üç köşegen noktası bir doğru üzerinde bulunur. Bu, @exr:rpp-fano-axiom alıştırmasındaki Fano düzlemidir.

::: figure fig:pmap-harmonic {fig=g2-pmap-harmonic width=0.75}
$PQRS$ tam dörtgeni. Kenarları $A = PQ \cap RS$ ve $B = PS \cap QR$ noktalarında kesişir. $PR$ ve $QS$ köşegenleri $AB$ doğrusunu $C$ ve $D$ noktalarında keser ve $(A, B; C, D) = -1$ olur.
:::

::: check chk:pmap-cross-ratio
1. Gerçek doğru üzerinde $(0, \infty; 1, 3)$ ve $(1, 2; 3, 4)$ değerlerini hesaplayın.
2. $(A, B; C, D) = 3$ ise $(A, C; B, D)$ ve $(B, A; C, D)$ değerlerini bulun.
3. $0$'ın $1$ ve $-1$'e göre harmonik eşleniğini bulun.
:::
