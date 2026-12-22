---
title: Kritik çizgeler
source: content/D3-graph-theory/05-vertex-coloring/05-vcol-critical.md
source_hash: "c9d017a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\chi(G) = k$ olan bir çizgeden, kromatik sayı $k$ kaldığı sürece ayrıtları ve köşeleri silin. Ortaya çıkan çizgenin katı bir yapısı vardır ve boyamalarla ilgili birçok ispat onunla başlar. G. A. Dirac bu çizgelerin incelenmesini 1952'de başlattı [@dirac1952b].

::: definition def:vcol-critical (Kritik çizge)
$k \ge 1$ olsun. $\chi(G) = k$ ise ve $G$'nin her öz alt çizgesi $H$ için $\chi(H) < k$ ise $G$ çizgesine $k$-kritik çizge, yani $k$ renkli **kritik çizge** (critical graph) denir.
:::

::: lean def:vcol-critical
:::

1-kritik çizge $K_1$, 2-kritik çizge $K_2$'dir. 3-kritik bir çizge @thm:col-two-colorable gereğince uzunluğu tek sayı olan bir döngü içerir, bu yüzden kendisi böyle bir döngüdür. $k \ge 4$ için böyle bir liste bilinmiyor. $K_k$ çizgesi $k$-kritiktir ve @fig:vcol-critical üç tane 4-kritik çizgeyi gösteriyor.

::: figure fig:vcol-critical {fig=d3-vcol-critical width=1.0}
Üç 4-kritik çizge: (a) $K_4$, (b) $W_5$ tekerleği ve (c) $W_7$ tekerleği; her biri dört renkle boyanmıştır. Bütün boyamaların taranması, her çizgenin $\chi = 4$ olduğunu ve herhangi bir ayrıt silindiğinde bu özelliği kaybettiğini gösterir.
:::

Dış döngüsünün uzunluğu tek sayı olan her $W_{2r+1}$ tekerleği 4-kritiktir. Dış döngü, uzunluğu tek sayı olduğundan üç renk ister ve merkez bu renklerin hepsini görür. Dış döngüdeki bir $v$ köşesinde bir kolu silersek, dış döngüyü üç renkle boyarız; öyle ki yalnızca $v$ köşesi 3 rengini taşısın. Sonra merkeze 3 rengini veririz. Bir dış döngü ayrıtını silersek dış döngü iki renkli bir yola dönüşür ve merkez üçüncü rengi alır.

$k$-kritik bir çizge bağlantılıdır, çünkü aksi hâlde bir bileşen $k$ renk isterdi (@exr:vcol-critical-connected). $\chi(G) = k$ olan her $G$ çizgesi bir $k$-kritik alt çizge içerir: kromatik sayısı $k$ olan alt çizgeler arasından köşe sayısı ile ayrıt sayısının toplamı en az olanı alın. Bu yüzden kritik çizgeler için geçerli olan bir $\chi$ sınırı bütün çizgeler için geçerlidir.

## En küçük derece ve ayırıcı klikler

::: theorem thm:vcol-critical-degree (Kritik çizgelerin en küçük derecesi büyüktür)
Her $k$-kritik $G$ çizgesi için $\delta(G) \ge k - 1$ olur.
:::

::: proof
Bir $v$ köşesinin derecesi en çok $k - 2$ olsun. $G - v$ bir öz alt çizgedir, bu yüzden $k - 1$ renkle uygun bir boyaması vardır. $v$'nin komşuları bu renklerin en çok $k - 2$ tanesini kullanır, bu yüzden bir renk $v$ için boş kalır. Bu, $G$'yi $k - 1$ renkle boyar ve bu imkânsızdır.
:::

::: lean thm:vcol-critical-degree
:::

Bir $S$ köşe kümesi, $G - S$ bağlantılı değilse bağlantılı bir $G$ çizgesini [ayırır]{.idx}. [Ayırıcı klik]{.idx}, klik olan bir ayırıcı kümedir. Bir kesim köşesi, büyüklüğü 1 olan bir ayırıcı kliktir.

::: proposition prop:vcol-critical-no-cut (Ayırıcı klik yoktur) {lean="none: Mathlib has no critical graphs; to glue colorings over a clique is long"}
Bir $k$-kritik çizgenin ayırıcı kliği yoktur. Özel olarak, $k \ge 3$ olan bir $k$-kritik çizge 2-bağlantılıdır.
:::

::: proof
$S$, $k$-kritik bir $G$ çizgesinin bir kliği olsun ve $G - S$ bağlantılı olmasın. $G - S$'nin bileşenlerini, köşe kümeleri $A$ ve $B$ olan boş olmayan iki gruba ayırın. $G_1 = G[A \cup S]$ ve $G_2 = G[B \cup S]$ olsun. Her $G_i$, $G$'nin bir köşesini içermez, bu yüzden $k - 1$ renkle uygun bir $c_i$ boyamasına sahiptir. $S$'nin köşeleri ikişer ikişer komşudur, bu yüzden hem $c_1$ hem $c_2$ altında farklı renkler alırlar. $c_2$'nin renklerini, her $s \in S$ için $c_2(s) = c_1(s)$ olacak şekilde yeniden adlandırın. $G$'nin hiçbir ayrıtı $A$'yı $B$'ye bağlamaz, bu yüzden $c_1$ ve $c_2$ birlikte $G$'nin $k - 1$ renkle uygun bir boyamasını verir. Bu imkânsızdır.

İkinci iddia için, bir kesim köşesi büyüklüğü 1 olan bir ayırıcı kliktir.
:::

## Ayrıt bağlantılılığı

$k$-kritik bir çizgeyi ayrıtlarla kesmek de zordur [@dirac1952b]. İspat, bir kesim boyunca iki boyamayı birleştirir ve Kőnig teoremi bunların renklerini eşleştirir.

::: theorem thm:vcol-dirac-edge-connected (Dirac'ın ayrıt bağlantılılığı teoremi) {lean="none: needs critical graphs and edge cuts; the proof is long"}
$k \ge 2$ olan her $k$-kritik çizge $(k - 1)$-ayrıt-bağlantılıdır.
:::

::: proof
$G$, $k$-kritik bir çizge olsun ve en çok $k - 2$ ayrıtlık bir $F$ kümesi $G$'yi bağlantısız yapsın. $X$, $G - F$'nin bir bileşeninin köşe kümesi ve $Y = V(G) \setminus X$ olsun. İkisi de boş değildir ve $X$ ile $Y$ arasındaki her ayrıt $F$ içindedir. $G[X]$ ve $G[Y]$ öz alt çizgelerdir, bu yüzden $1, \dots, k - 1$ renkleriyle uygun boyamaları vardır. Bunların renk sınıfları $X_1, \dots, X_{k-1}$ ve $Y_1, \dots, Y_{k-1}$ olsun; bazıları belki boştur.

$F$'nin hiçbir ayrıtının $X_i$'yi $Y_{\pi(i)}$'ye bağlamadığı bir $\pi$ renk permütasyonu arıyoruz. O zaman $X_i$ üzerindeki $i$ rengi ve $Y_{\pi(i)}$ üzerindeki $i$ rengi, $G$'nin $k - 1$ renkle uygun bir boyamasını verir ve bu bir çelişkidir. $H$, tarafları $\{X_1, \dots, X_{k-1}\}$ ve $\{Y_1, \dots, Y_{k-1}\}$ olan iki parçalı çizge olsun; $F$'nin hiçbir ayrıtı $X_i$'yi $Y_j$'ye bağlamadığında $X_i$ ile $Y_j$ komşu olsun. $H$'nin bir mükemmel eşlemesine ihtiyacımız var.

$F$'nin her ayrıtı en çok bir $(X_i, Y_j)$ ikilisini dışarıda bırakır, bu yüzden en çok $k - 2$ ikili $H$'nin ayrıtı değildir. $H$'nin mükemmel eşlemesi olmadığını varsayın. Kőnig teoremine (@thm:konig) göre $H$'nin, $X$ tarafında $a$, $Y$ tarafında $b$ köşeli ve $a + b \le k - 2$ olan bir köşe örtüsü vardır. Örtünün dışında kalan $k - 1 - a \ge 1$ tane $X_i$ sınıfı ile örtünün dışında kalan $k - 1 - b \ge 1$ tane $Y_j$ sınıfı arasında $H$'nin hiçbir ayrıtı yoktur. Bu yüzden en az
$$ (k - 1 - a)(k - 1 - b) \ge (k - 1 - a) + (k - 1 - b) - 1 = 2k - 3 - (a + b) \ge k - 1 $$
ikili $H$'nin ayrıtı değildir. Burada $s, t \ge 1$ için $st \ge s + t - 1$ eşitsizliğini kullandık; bu, $(s - 1)(t - 1) \ge 0$ demektir. Bu, $k - 2$ sınırıyla çelişir.
:::

Sınır $K_k$ için kesindir: $K_k$ çizgesi $(k - 1)$-ayrıt-bağlantılıdır ve $k$-ayrıt-bağlantılı değildir.

## Kritik çizgelerin yapısı

İki teoremi daha ispatsız veriyoruz. Birincisi, en küçük derece olan $k - 1$ dereceli köşelerle ilgilidir. [Gallai ağacı]{.idx}, her bloğu bir tam çizge ya da uzunluğu tek sayı olan bir döngü olan bağlantılı bir çizgedir.

::: theorem thm:vcol-gallai-low (Düşük köşeler için Gallai teoremi) {lean="none: needs Gallai trees and list coloring; the proof is long"}
$G$, $k \ge 4$ olan bir $k$-kritik çizge olsun ve $L$, derecesi $k - 1$ olan köşelerin kümesi olsun. O zaman $G[L]$'nin her bileşeni bir Gallai ağacıdır.
:::

T. Gallai bunu 1963'te ispatladı [@gallai1963]. Bloklar, Brooks teoremindeki bloklardır.

İkinci teorem, $\chi \ge k$ olan bütün çizgeleri kurar. $G_1$ ve $G_2$ ayrık çizgeler olsun; $G_1$'in bir $x_1 y_1$ ayrıtı ve $G_2$'nin bir $x_2 y_2$ ayrıtı olsun. $G_1$ ile $G_2$'nin [Hajós birleşimi]{.idx} iki ayrıtı siler, $x_1$ ile $x_2$'yi tek köşede birleştirir ve $y_1 y_2$ ayrıtını ekler. @fig:vcol-hajos, $K_4$'ün iki kopyasının birleşimini gösteriyor.

::: figure fig:vcol-hajos {fig=d3-vcol-hajos width=0.8}
$K_4$'ün iki kopyasının Hajós birleşimi. (a) Kopyalar $x$ köşesini paylaşır ve kesikli $x y_1$ ile $x y_2$ ayrıtları silinir. (b) Yeni $y_1 y_2$ ayrıtı birleşimi tamamlar. Sonuç, 7 köşeli ve 11 ayrıtlı Moser iğidir. 4-kritiktir.
:::

::: proposition prop:vcol-hajos-join (Birleşim $k$ rengi korur) {lean="none: Mathlib has no Hajós join; the proof is long"}
$\chi(G_1) \ge k$ ve $\chi(G_2) \ge k$ ise Hajós birleşimleri $G$ için $\chi(G) \ge k$ olur.
:::

::: proof
$G$'nin $k - 1$ renkle uygun bir $c$ boyaması olsun ve $x$ birleştirilmiş köşe olsun. $c$'nin $G_1$'den gelen parçaya kısıtlaması $G_1 - x_1 y_1$'in uygun bir boyamasıdır. $c(x) \ne c(y_1)$ olsaydı bu, $G_1$'in $k - 1$ renkle uygun bir boyaması olurdu. Demek ki $c(x) = c(y_1)$. Aynı şekilde $c(x) = c(y_2)$. O zaman $c(y_1) = c(y_2)$ olur, ama $y_1 y_2$ bir ayrıttır.
:::

::: theorem thm:vcol-hajos (Hajós teoremi) {lean="none: Hajós's theorem is not in Mathlib; the proof is long"}
Bir çizgenin kromatik sayısı ancak ve ancak, $K_k$'nin kopyalarından Hajós birleşimleriyle ve komşu olmayan iki köşeyi tek köşede birleştirmeyle kurulabilen bir alt çizge içeriyorsa en az $k$'dir.
:::

G. Hajós bunu 1961'de ispatladı [@hajos1961]. “Yeter” yönü @prop:vcol-hajos-join ile çıkar, çünkü komşu olmayan iki köşeyi birleştirmek $\chi$'yi azaltamaz. “Gerek” yönü zor olan kısımdır.

::: check chk:vcol-critical
1. $C_5$ çizgesine, döngünün ardışık iki köşesine komşu bir köşe daha eklenirse elde edilen çizgenin 3-kritik olmadığını gösterin.
2. Hangi çizgeler hem 3-kritik hem 3-düzenlidir?
3. Moser iğinin neden $\chi = 4$ olduğunu @prop:vcol-hajos-join ile açıklayın.
:::
