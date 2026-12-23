---
title: Ceva ve Menelaus
source: content/G2-classical-geometry/05-affine-geometry/05-afg-ceva-menelaus.md
source_hash: "6d7fb956"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ceva ve Menelaus teoremleri yalnızca doğruları ve doğrular üzerindeki oranları kullanır. Bu kısımda $ABC$, bir $F$ cismi üzerindeki afin düzlemde bir üçgendir ve noktalar, $A$, $B$, $C$ noktalarına göre barisentrik koordinatlarıyla verilir.

## Bir kenar üzerinde işaretli oranlar

$BC$ doğrusunun $P \ne C$ noktası için, @def:afg-ratio içindeki $\overline{BP} / \overline{PC}$ işaretli oranı, $P - B = \lambda (C - P)$ eşitliğini sağlayan $\lambda$ sayısıdır. $\mathbb{R}$ üzerinde, $P$ doğru parçasının dışında kalıyorsa bu oran negatiftir.

$x + y + z \ne 0$ iken, barisentrik koordinatları $(x, y, z)/(x + y + z)$ olan noktayı $(x : y : z)$ ile yazarız. $BC$ doğrusunun $P = (0 : p_2 : p_3)$ noktası $(p_2 B + p_3 C)/(p_2 + p_3)$ noktasıdır. O zaman $P - B$ ve $C - P$, $(C - B)/(p_2 + p_3)$ vektörünün sırasıyla $p_3$ ve $p_2$ katıdır, dolayısıyla
$$ \frac{\overline{BP}}{\overline{PC}} = \frac{p_3}{p_2} . $$ {#eq:afg-side-ratio}
$\lambda \ne -1$ olan her değer, $P = (0 : 1 : \lambda)$ noktasında elde edilir.

::: lemma lem:afg-collinear-det (Doğrusal noktalar) {lean="none: this library has not stated it yet"}
Barisentrik koordinatları $(x_i : y_i : z_i)$, $i = 1, 2, 3$ olan üç nokta ancak ve ancak şu eşitlik sağlanıyorsa aynı doğru üzerindedir:
$$ \det \begin{bmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{bmatrix} = 0 . $$
:::

::: proof
Bir satırı bir sayıyla çarpmak determinantın $0$ olup olmadığını değiştirmez. Bu yüzden $M$ matrisinin her $(x_i, y_i, z_i)$ satırının toplamı $1$ olsun. Bir $c$ satır vektörü için $cM = 0$ ise sütunların toplamı $\sum_i c_i = 0$ verir. $\sum_i c_i = 0$ olan ağırlıklar için $\sum_i c_i X_i$ vektörü $(\sum_i c_i y_i)(B - A) + (\sum_i c_i z_i)(C - A)$ vektörüdür ve $\sum_i c_i x_i = -\sum_i c_i y_i - \sum_i c_i z_i$ olur. Yani $c \ne 0$ iken $cM = 0$, üç noktanın bir afin bağımlılığıdır. Bu da noktaların aynı doğru üzerinde olması demektir.
:::

## İki teorem

$P$, $Q$, $R$ sırasıyla $BC$, $CA$, $AB$ doğrularının noktaları olsun ve hiçbiri üçgenin köşesi olmasın. Şöyle yazalım:
$$ P = (0 : p_2 : p_3) , \qquad Q = (q_1 : 0 : q_3) , \qquad R = (r_1 : r_2 : 0) , $$
altı sayının hepsi sıfırdan farklı olsun. @eq:afg-side-ratio gereğince,
$$ \frac{\overline{BP}}{\overline{PC}} \cdot \frac{\overline{CQ}}{\overline{QA}} \cdot \frac{\overline{AR}}{\overline{RB}} = \frac{p_3}{p_2} \cdot \frac{q_1}{q_3} \cdot \frac{r_2}{r_1} . $$ {#eq:afg-ratio-product}
Bir köşeden ve karşı kenar doğrusunun bir noktasından geçen doğruya, örneğin @fig:afg-ceva içindeki $AP$ doğrusuna, [Ceva doğrusu]{.idx} denir.

::: theorem thm:afg-ceva (Ceva teoremi) {lean="none: the proof is long and is left to a later pass"}
$AP$, $BQ$, $CR$ Ceva doğruları ancak ve ancak @eq:afg-ratio-product çarpımı $1$ ise aynı noktadan geçer ya da paraleldir.
:::

::: proof
$AP$ doğrusunun $(1 - t) A + t P$, $t \ne 0$ noktaları, $y : z = p_2 : p_3$ olan $(x : y : z)$ noktalarıdır. Aynı biçimde $BQ$, $x : z = q_1 : q_3$ olan noktaları, $CR$ ise $x : y = r_1 : r_2$ olan noktaları içerir. $x + y + z = 0$ olan bir $xA + yB + zC$ vektörü, ancak ve ancak $y : z = p_2 : p_3$ ise $AP$ yönündedir.

Çarpım $1$ olsun ve $(x, y, z) = (q_1 / q_3, \ p_2 / p_3, \ 1)$ alalım. O zaman $y : z = p_2 : p_3$, $x : z = q_1 : q_3$ ve $x : y = q_1 p_3 : q_3 p_2 = r_1 : r_2$ olur. $x + y + z \ne 0$ ise $(x : y : z)$ noktası üç Ceva doğrusunun üzerindedir. Aksi hâlde $xA + yB + zC$ vektörü onların ortak yönüdür.

Tersine, Ceva doğruları $X = (x : y : z)$ noktasında kesişsin ya da $xA + yB + zC$ yönünde paralel olsun. $X = A$ ise $A$, $BQ$ üzerindedir. Bu durumda $Q$ hem $AB$ hem $CA$ doğrusu üzerindedir ve $Q = A$ olur, ama bu dışarıda bırakılmıştır. Böylece $y : z = p_2 : p_3$, $x : z = q_1 : q_3$ ve $x : y = r_1 : r_2$ olur ve çarpım $(z/y)(x/z)(y/x) = 1$ çıkar.
:::

::: figure fig:afg-ceva {fig=g2-afg-ceva width=0.55}
$X = (0.25 : 0.35 : 0.4)$ noktası için Ceva teoremi. Üç oran $0.4/0.35$, $0.25/0.4$ ve $0.35/0.25$'tir ve çarpımları $1$'dir.
:::

İkinci teorem, @fig:afg-menelaus içindeki resimde olduğu gibi, üç kenar doğrusuyla kesişen bir doğru hakkındadır.

::: theorem thm:afg-menelaus (Menelaus teoremi) {lean="none: the proof is long and is left to a later pass"}
$P$, $Q$, $R$ noktaları, ancak ve ancak @eq:afg-ratio-product çarpımı $-1$ ise aynı doğru üzerindedir.
:::

::: proof
@lem:afg-collinear-det gereğince noktalar ancak ve ancak şu eşitlik sağlanıyorsa aynı doğru üzerindedir:
$$ \det \begin{bmatrix} 0 & p_2 & p_3 \\ q_1 & 0 & q_3 \\ r_1 & r_2 & 0 \end{bmatrix} = p_2 q_3 r_1 + p_3 q_1 r_2 = 0 , $$
bu da $p_3 q_1 r_2 / (p_2 q_3 r_1) = -1$ demektir.
:::

::: figure fig:afg-menelaus {fig=g2-afg-menelaus width=0.55}
Menelaus teoremi. Doğru, $CA$ ve $AB$ ile kenarların içinde, $BC$ doğrusuyla ise dışında kesişir. Bu yüzden bir oran negatiftir ve çarpım $-1$'dir.
:::

## Ağırlık merkezi ve Varignon teoremi

::: proposition prop:afg-centroid (Ağırlık merkezi)
$F$ cisminin karakteristiği $2$ ve $3$'ten farklı olsun. $ABC$ üçgeninin üç kenarortayı, $G = \tfrac13 (A + B + C)$ ağırlık merkezinde kesişir. $M$, $BC$'nin orta noktası ise $\overline{AG} / \overline{GM} = 2$ olur.
:::

::: proof
$G = \tfrac13 A + \tfrac23 M$ noktası $AM$ kenarortayı üzerindedir ve $G - A = \tfrac23 (M - A) = 2 (M - G)$ olur. Diğer kenarortaylar için de aynıdır.
:::

::: lean prop:afg-centroid
:::

::: proposition prop:afg-varignon (Varignon teoremi)
$A$, $B$, $C$, $D$ bir afin uzayda dört nokta olsun ve $K$, $L$, $M$, $N$ sırasıyla $AB$, $BC$, $CD$, $DA$ doğru parçalarının orta noktaları olsun. O zaman $L - K = M - N = \tfrac12 (C - A)$ olur. Yani $KLMN$ bir paralelkenardır ya da dört noktası aynı doğru üzerindedir.
:::

::: proof
$L - K = \tfrac12 (B + C) - \tfrac12 (A + B) = \tfrac12 (C - A)$ ve $M - N = \tfrac12 (C + D) - \tfrac12 (D + A) = \tfrac12 (C - A)$.
:::

::: lean prop:afg-varignon
:::

## Öklid teoremlerinin afin ispatları

Bu kısımdaki önermeler yalnızca doğruları, orta noktaları ve paralel doğru parçalarının oranlarını kullanır ve afin birebir örten dönüşümler bunları korur (@prop:afg-ratio-kept). @thm:afg-maps-basis gereğince, $\mathbb{R}^2$ içindeki her üçgen, bir eşkenar üçgenin bir afin birebir örten dönüşüm altındaki görüntüsüdür. Dolayısıyla böyle bir önerme, @exr:afg-medians alıştırmasında olduğu gibi, eşkenar üçgen için doğruysa her üçgen için doğrudur. Yöntem yükseklikler için geçersizdir, çünkü yükseklikler açıları kullanır.

İskenderiyeli Menelaus teoremini yaklaşık $100$ yılında ispatladı [@heath1921], Giovanni Ceva kendi teoremini 1678'de [@ceva1678], Pierre Varignon ise kendi teoremini 1731'de ispatladı [@varignon1731].

::: check chk:afg-ceva-menelaus
1. $P$, $BC$'nin orta noktası ve $Q$, $CA$ üzerinde $\overline{CQ}/\overline{QA} = 2$ olan nokta olsun. $AB$ üzerindeki hangi $R$ noktası için $AP$, $BQ$, $CR$ aynı noktada kesişir?
2. $AB$ doğrusunun hangi $R$ noktası için madde 1'deki $P$, $Q$, $R$ aynı doğru üzerindedir?
3. $(1 : 1 : -2)$ noktası iyi tanımlı mıdır? $(1 : 1 : -1)$ noktası?
:::
