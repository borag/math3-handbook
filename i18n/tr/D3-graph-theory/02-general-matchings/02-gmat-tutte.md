---
title: Tutte teoremi
source: content/D3-graph-theory/02-general-matchings/02-gmat-tutte.md
source_hash: "6f9f3693"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, Tutte teoremini ifade etti ve koşulunun gerekli olduğunu ispatladı. Burada koşulun yeterli olduğunu ispatlıyoruz. İspat Lovász'ın ispatıdır ve Diestel'in verdiği biçimdedir [@diestel2017, Kısım 2.2].

## İspat

::: theorem thm:gmat-tutte (Tutte teoremi)
Bir $G$ çizgesinin ancak ve ancak $G$'nin köşelerinden oluşan her $S$ kümesi için $\operatorname{odd}(G - S) \le \lvert S \rvert$ ise mükemmel eşlemesi vardır.
:::

::: lean thm:gmat-tutte
:::

İspat, mükemmel eşleme ortaya çıkmadığı sürece $G$'ye ayrıt ekler. Ayrıtlar koşulun bozulmasına yardım etmez. $e$ ayrıtı, $G - S$'nin iki bileşenini birleştirsin. O zaman şu üç durumdan biri olur: köşe sayıları tek olan iki bileşen, köşe sayısı çift olan bir bileşende birleşir; köşe sayısı tek olan bir bileşen ile çift olan bir bileşen, köşe sayısı tek olan bir bileşende birleşir; köşe sayıları çift olan iki bileşen, köşe sayısı çift olan bir bileşende birleşir. Yani her $S$ için $\operatorname{odd}(G + e - S) \le \operatorname{odd}(G - S)$ olur.

::: proof
@eq:match-tutte-condition gerekliliği verdi. Karşıtı için $G$ koşulu sağlasın ve $G$'nin mükemmel eşlemesi olmadığını varsayalım. $S = \emptyset$ kümesi $\operatorname{odd}(G) = 0$ verir, yani $n$ çifttir. Çizgenin mükemmel eşlemesi olmadığı sürece $G$'ye ayrıtları birer birer ekleyin. Sonuç, $G$'nin köşeleri üzerinde mükemmel eşlemesi olmayan bir $G^*$ çizgesidir ve her yeni ayrıt bir mükemmel eşleme oluştururdu. Yukarıdaki gözleme göre $G^*$ de koşulu sağlar. $S$, $G^*$'nin diğer bütün köşelere komşu olan köşelerinin kümesi olsun.

Önce $G^* - S$'nin her bileşeninin tam çizge olduğunu varsayalım. $G^*$'nin bir mükemmel eşlemesini kurarız ve bu bir çelişkidir. Koşul, tek sayıda köşesi olan en çok $\lvert S \rvert$ bileşen verir. Tek sayıda köşesi olan her bileşenin bir köşesini $S$'nin yalnız ona ayrılan bir köşesiyle eşleyin; bu mümkündür, çünkü $S$'nin her köşesi bütün köşelere komşudur. Her bileşenin geri kalanı çift sayıda köşeye sahiptir ve tamdır, bu yüzden mükemmel eşlemesi vardır. $S$'nin hâlâ serbest olan köşeleri bir tam çizge oluşturur. Bunların sayısı $\lvert S \rvert - \operatorname{odd}(G^* - S)$, @prop:gmat-deficiency-parity ile çifttir, bu yüzden onların da bir mükemmel eşlemesi vardır. @fig:gmat-tutte-proof bu durumu gösterir.

::: figure fig:gmat-tutte-proof {fig=d3-gmat-tutte-proof width=0.6}
İspatın ilk durumu. İçi boş $s_1$ ve $s_2$ köşeleri $S$'yi oluşturur ve $G^* - S$'nin bileşenleri tamdır. Kalın ayrıtlar, ispatın kurduğu mükemmel eşlemeyi oluşturur: $s_1$, $x$'i alır, $s_2$ üçgenden $a$'yı alır ve geri kalanlar bileşenlerin içinde çiftlenir.
:::

Şimdi $G^* - S$'nin bir $K$ bileşeninin tam olmadığını varsayalım. O zaman $K$'nin aralarındaki uzaklık 2 olan iki köşesi vardır, yani $ab$ ve $bc$ ayrıt, $ac$ ayrıt olmayacak biçimde $a, b, c \in K$ vardır. $b \notin S$ olduğundan bir $d$ köşesi $b$'ye komşu değildir. $a$ ve $c$ köşeleri $b$'ye komşudur, bu yüzden $d \ne a, c$ olur. $G^*$'nin seçimi gereğince $G^* + ac$ çizgesinin bir $M_1$ mükemmel eşlemesi, $G^* + bd$ çizgesinin de bir $M_2$ mükemmel eşlemesi vardır ve $ac \in M_1$, $bd \in M_2$ olur.

$d$'den $M_1$'deki ayrıtıyla başlayın, sonra sırayla $M_2$ ve $M_1$ ayrıtlarını izleyin ve $G^*$'de olmayan ilk ayrıttan önce durun. Her köşenin $M_1$'de bir ve $M_2$'de bir ayrıtı vardır, bu yüzden bu yürüyüş $M_1 \cup M_2$'nin bir döngüsünü izler ve $d$'ye dönemez, çünkü $d$'nin $M_2$ ayrıtı $bd$'dir. Yani bu, $G^*$'nin bir $P$ yoludur ve ondan sonraki ayrıt $ac$ ya da $bd$'dir. Eğer $bd$ ise $P$, $M_1$'in bir ayrıtıyla $b$'de biter ve $C = P + bd$ bir döngüdür. Eğer $ac$ ise $P$, $M_2$'nin bir ayrıtıyla $v \in \{a, c\}$ köşesinde biter ve $C = P + vb + bd$ bir döngüdür; burada $b \notin P$ olur, çünkü $bd$, $b$'nin $M_2$ ayrıtıdır.

Her iki durumda da $C$, ayrıtları sırayla $M_2$'de ve $M_2$'nin dışında olan bir döngüdür ve $G^*$'nin dışındaki tek ayrıtı $bd$'dir. $C$ üzerindeki $M_2$ ayrıtlarını $C$'nin öbür ayrıtlarıyla değiştirin. Sonuç $G^*$'nin bir mükemmel eşlemesidir ve bu bir çelişkidir.
:::

İspat eşlemeyi bulmanın hızlı bir yolunu vermez. @sec:gmat-blossom bir yol verir. Anderson, Hall teoremiyle başka bir kısa ispat buldu (@exr:gmat-anderson).

## Petersen teoremi yeniden

D1, Petersen teoremini Tutte teoreminden türetti: köprüsü olmayan bir kübik çizgenin mükemmel eşlemesi vardır (@thm:match-petersen). Aynı sayım iki köprüye izin verir.

::: corollary cor:gmat-petersen-again (Az köprülü kübik çizgeler) {lean="none: Mathlib has Tutte's theorem, but the count of the edges from odd components in a cubic graph is a long proof"}
En çok iki köprüsü olan her kübik çizgenin mükemmel eşlemesi vardır.
:::

::: proof
$S$ köşelerin bir kümesi olsun ve $K$, $G - S$'nin tek sayıda köşesi olan ve $S$'ye $m_K$ ayrıtı bulunan bir bileşeni olsun. @thm:match-petersen ispatındaki gibi $m_K$ tek sayıdır. $m_K = 1$ ise bu tek ayrıt bir köprüdür ve farklı bileşenler farklı köprüler verir. Yani tek sayıda köşesi olan en çok iki bileşen için $m_K = 1$ olur ve diğerleri için $m_K \ge 3$ olur. $S$'nin köşeleri en çok $3 \lvert S \rvert$ ayrıtın uçlarıdır, bu yüzden
$$ 3 \operatorname{odd}(G - S) - 4 \le \sum_K m_K \le 3 \lvert S \rvert . $$
Böylece $\operatorname{odd}(G - S) \le \lvert S \rvert + 4/3$ ve $\operatorname{odd}(G - S) \le \lvert S \rvert + 1$ olur. Kübik bir çizgede $3n = 2m$ olduğundan $n$ çifttir ve @prop:gmat-deficiency-parity, $\operatorname{odd}(G - S) - \lvert S \rvert$ sayısını çift yapar. Yani $\operatorname{odd}(G - S) \le \lvert S \rvert$ olur ve @thm:gmat-tutte uygulanır.
:::

Üç köprü mükemmel bir eşlemeyi engelleyebilir: D1'deki @fig:tutte-odd içindeki çizge kübiktir ve mükemmel eşlemesi yoktur.

## Tutte teoreminden Hall teoremi

Tutte teoremi Hall teoremini (@thm:hall) kapsar.

::: proposition prop:gmat-hall-from-tutte (Tutte'den Hall)
$G$, parçaları $X$ ve $Y$ olan iki parçalı bir çizge olsun ve her $T \subseteq X$ için $\lvert N(T) \rvert \ge \lvert T \rvert$ olsun. O zaman $G$'nin $X$'i örten bir eşlemesi vardır.
:::

::: proof
$T = X$ kümesi $\lvert Y \rvert \ge \lvert X \rvert$ verir. $X$'e $\lvert Y \rvert - \lvert X \rvert$ yeni köşe ekleyin ve her biri $Y$'nin tamamına komşu olsun. Hall koşulu hâlâ geçerlidir, çünkü yeni bir köşe içeren bir kümenin komşuları $Y$'nin tamamıdır. Böylece $\lvert X \rvert = \lvert Y \rvert$ varsayabiliriz. $H$, $G$'ye $Y$'nin köşeleri arasındaki bütün ayrıtların eklenmesiyle elde edilen çizge olsun ve $S$, $H$'nin köşelerinin bir kümesi olsun.

$H - S$ içinde $Y - S$'nin köşeleri tek bir bileşende yer alır. Diğer her bileşen, $N(x) \subseteq S$ olan tek bir $x \in X - S$ köşesidir. $T$ bu köşelerin kümesi olsun. O zaman $N(T) \subseteq S \cap Y$ olur ve Hall koşulu $\lvert T \rvert \le \lvert S \rvert$ verir. Yani $\operatorname{odd}(H - S) \le \lvert S \rvert + 1$ olur. $H$'nin $2 \lvert X \rvert$ köşesi vardır, bu yüzden @prop:gmat-deficiency-parity, $\operatorname{odd}(H - S) \le \lvert S \rvert$ verir. @thm:gmat-tutte ile $H$'nin mükemmel eşlemesi vardır. $X$'in hiçbir köşesi $X$ içinde eşlenmez, bu yüzden $X$'in $\lvert X \rvert$ köşesi $Y$'nin tamamını kullanır. Yani $Y$ içindeki hiçbir ayrıt kullanılmaz ve eşleme $G$ içinde yer alır.
:::

::: lean prop:gmat-hall-from-tutte
:::

::: check chk:gmat-tutte
1. $G - S$'nin tek sayıda köşesi olan iki bileşeni arasına bir ayrıt eklemenin $\operatorname{odd}(G - S)$ sayısını 2 azalttığını gösterin.
2. @thm:gmat-tutte ispatında $d$'deki $M_1$ ayrıtı neden $G^*$'nin bir ayrıtıdır?
3. Tek bir köprüsü olan bir kübik çizge çizin ve onun bir mükemmel eşlemesini bulun.
:::
