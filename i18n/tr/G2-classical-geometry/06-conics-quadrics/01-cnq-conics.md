---
title: Düzlemde konikler
source: content/G2-classical-geometry/06-conics-quadrics/01-cnq-conics.md
source_hash: "041b83ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda [[ellipse|elips]] iki odakla, [[parabola|parabol]] bir odak ve bir doğrultmanla, [[hyperbola|hiperbol]] yine iki odakla tanımlanır. Tek bir tanım üçünü de kapsar. Bu tanım bir nokta, bir doğru ve bir oran kullanır.

::: definition def:cnq-conic-focus (Odak ve doğrultmanla konik)
$F$ düzlemde bir nokta, $d$ de $F$'yi içermeyen bir doğru olsun ve $e > 0$ olsun. Şu koşulu sağlayan $P$ noktalarının kümesi
$$ |PF| = e \cdot \operatorname{dist}(P, d) $$
odağı $F$, doğrultmanı $d$ ve dış merkezliği $e$ olan koniktir.
:::

::: lean def:cnq-conic-focus
:::

::: definition def:cnq-eccentricity (Dış merkezlik ve tür)
@def:cnq-conic-focus ile verilen konik, $e < 1$ ise bir elips, $e = 1$ ise bir parabol, $e > 1$ ise bir hiperboldür. $e$ sayısı koniğin [[eccentricity|dış merkezliğidir]].
:::

::: lean def:cnq-eccentricity
:::

@fig:cnq-focus-directrix içindeki resim, aynı odak ve doğrultmanla her türden bir konik gösterir.

::: figure fig:cnq-focus-directrix {fig=g2-cnq-focus-directrix}
Odağı $F$ ve doğrultmanı $d$ olan üç konik. (a) $e = 1/2$ olan elips. (b) $e = 1$ olan parabol. (c) $e = 2$ olan hiperbol, iki koluyla birlikte. İşaretli her $P$ noktasında $PF$ doğru parçasının uzunluğu, $P$'den $d$'ye olan doğru parçasının uzunluğunun $e$ katıdır.
:::

## Denklemler

Odağı $F = (0, 0)$ noktasına, doğrultmanı $p > 0$ olmak üzere $x = -p$ doğrusuna yerleştirin. Koşulun karesini almak $x^2 + y^2 = e^2 (x + p)^2$ verir, yani
$$ (1 - e^2) x^2 - 2 e^2 p x + y^2 = e^2 p^2 . $$ {#eq:cnq-focus-equation}
$e = 1$ için bu denklem $y^2 = 2p(x + p/2)$ olur. Bu, tepe noktası odakla doğrultmanın tam ortasındaki $(-p/2, 0)$ noktasında olan bir paraboldür. $e \ne 1$ için $x$'te tam kareye tamamlayın. $x_0 = e^2 p / (1 - e^2)$ ve $a = e p / |1 - e^2|$ alınca denklem şu olur:
$$ \frac{(x - x_0)^2}{a^2} + \frac{y^2}{a^2 (1 - e^2)} = 1 . $$
$e < 1$ ise $b^2 = a^2 (1 - e^2)$ alın. O zaman konik, $X = x - x_0$ koordinatında $X^2/a^2 + y^2/b^2 = 1$ elipsidir. $e > 1$ ise $b^2 = a^2 (e^2 - 1)$ alın. O zaman konik, $X^2/a^2 - y^2/b^2 = 1$ hiperbolüdür.

$X$ koordinatında odak, merkezden $|x_0| = e a$ uzaklıkta olan $X = -x_0$ noktasıdır ve doğrultman, $|x_0 + p| = a / e$ uzaklıktaki doğrudur. Denklemler $X \mapsto -X$ altında simetriktir, bu yüzden yansıma ikinci bir odak ve ikinci bir doğrultman verir. Böylece standart biçimler elde edilir:

- $a > b > 0$ olmak üzere $x^2/a^2 + y^2/b^2 = 1$ elipsinde $e = \sqrt{1 - b^2/a^2}$, odaklar $(\pm e a, 0)$ ve doğrultmanlar $x = \pm a / e$'dir;
- $x^2/a^2 - y^2/b^2 = 1$ hiperbolünde $e = \sqrt{1 + b^2/a^2}$, odaklar $(\pm e a, 0)$ ve doğrultmanlar $x = \pm a / e$'dir;
- $y^2 = 2 p x$ parabolünde $e = 1$, odak $(p/2, 0)$ ve doğrultman $x = -p/2$'dir.

Her adım tersine çevrilebilir, bu yüzden bu listedeki her eğri, bu verilerle @def:cnq-conic-focus tanımındaki koniktir. Çember, doğrultmanın çok uzakta olduğu $e \to 0$ limitidir. @def:cnq-conic-focus anlamında bir konik değildir ama sonraki kısımlar anlamında bir elipstir.

## İki odak

::: theorem thm:cnq-two-foci (İki odaklı tanımlar) {lean="none: the proof is long and is left to a later pass"}
$|F_1 F_2| = 2c$ olan $F_1 \ne F_2$ noktaları verilsin ve $a > 0$ olsun.

1. $a > c$ ise $|PF_1| + |PF_2| = 2a$ koşulunu sağlayan $P$ noktalarının kümesi, odakları $F_1$, $F_2$ ve dış merkezliği $c/a$ olan elipstir.
2. $a < c$ ise $\bigl| |PF_1| - |PF_2| \bigr| = 2a$ koşulunu sağlayan $P$ noktalarının kümesi, odakları $F_1$, $F_2$ ve dış merkezliği $c/a$ olan hiperboldür.
:::

::: proof
$F_1 = (c, 0)$ ve $F_2 = (-c, 0)$ alalım ve $e = c/a$ olsun. Her $P = (x, y)$ noktası için
$$ |PF_2|^2 - |PF_1|^2 = (x + c)^2 - (x - c)^2 = 4 c x . $$
Madde 1'de $|PF_1| + |PF_2| = 2a$ olsun. Toplama bölünce $|PF_2| - |PF_1| = 2 c x / a = 2 e x$, yani $|PF_1| = a - e x$ elde edilir. Bunun karesini alın:
$$ x^2 - 2 c x + c^2 + y^2 = a^2 - 2 a e x + e^2 x^2 . $$
$a e = c$ olduğundan $x$'li terimler sadeleşir ve $(1 - e^2) x^2 + y^2 = a^2 - c^2$ bulunur. Bu, $b^2 = a^2 - c^2$ ile $x^2/a^2 + y^2/b^2 = 1$ denklemidir. Tersine, bu elipsin bir noktasında $|x| \le a < a/e$ olduğundan, $x = a/e$ doğrultmanına uzaklığı $a/e - x$'tir. Dolayısıyla $|PF_1| = e (a/e - x) = a - e x$ olur ve aynı şekilde $|PF_2| = a + e x$ olur. Toplam $2a$'dır.

Madde 2, $|PF_1| = |e x - a|$ ve $|PF_2| = |e x + a|$ ile ve $b^2 = c^2 - a^2$ alınarak yapılan aynı hesaptır.
:::

## Dandelin küreleri

$K$, $\mathbb{R}^3$ içinde $x^2 + y^2 = z^2 \tan^2 \alpha$ çift konisi olsun. Tepe noktası $V = 0$, ekseni $z$ ekseni ve yarı açısı $\alpha$'dır, $0 < \alpha < \pi/2$. $\Pi$, $V$'yi içermeyen bir düzlem olsun ve $\beta \in [0, \pi/2]$, $\Pi$ ile eksen arasındaki açı olsun. $K$ ve $\Pi$ için bir **Dandelin küresi** (Dandelin sphere), $K$'ye bir çember boyunca ve $\Pi$'ye bir noktada değen küredir.

::: theorem thm:cnq-dandelin (Dandelin teoremi) {lean="none: the statement uses cones and Dandelin spheres, which this library has not defined yet"}
$K$ ve $\Pi$ için bir Dandelin küresi $S$ vardır. Bu küre $\Pi$'ye $F$ noktasında ve $K$'ye $\sigma$ düzlemindeki bir çember boyunca değsin.

1. $\beta = \pi/2$ ise $\Pi \cap K$ kesiti merkezi $F$ olan bir çemberdir.
2. $\beta < \pi/2$ ise $\Pi \cap K$ kesiti, odağı $F$, doğrultmanı $d = \Pi \cap \sigma$ ve dış merkezliği $e = \cos\beta / \cos\alpha$ olan koniktir.
:::

::: proof
$S$'nin merkezi $O = (0, 0, t)$ olsun. Koninin $V$'den geçen doğruları eksenle $\alpha$ açısı yapar, bu yüzden merkezi $O$ olan bir küre $K$'ye ancak ve ancak yarıçapı $r = |t| \sin\alpha$ ise değer. $\Pi$'yi, birim normali $n$ ve $h > 0$ olmak üzere $n \cdot x = h$ olarak yazın. O zaman $n \cdot (0, 0, 1) = \pm \sin\beta$ olur ve resmi baş aşağı çevirerek bunu $+\sin\beta$ yapabiliriz. $O$'dan $\Pi$'ye uzaklık $|t \sin\beta - h|$'dır ve $t = h / (\sin\alpha + \sin\beta) > 0$ bunu $t \sin\alpha = r$'ye eşit yapar. Demek ki $S$ vardır.

Küre koniye, $K$'nin doğrularında $V$'ye $t \cos\alpha$ uzaklıktaki noktalarda değer, bu yüzden $\sigma$ düzlemi $z = t \cos^2\alpha$ düzlemidir. Her $P = (x, y, z)$ noktası için
$$ |PO|^2 - r^2 - \frac{(z - t\cos^2\alpha)^2}{\cos^2\alpha} = x^2 + y^2 - z^2 \tan^2\alpha , $$ {#eq:cnq-dandelin-identity}
çünkü $tz$'li ve $t^2$'li terimler sadeleşir. Dolayısıyla $P \in K$ ancak ve ancak $|PO|^2 - r^2 = h_P^2 / \cos^2\alpha$ ise sağlanır. Burada $h_P = |z - t \cos^2\alpha|$, $P$'nin $\sigma$'ya uzaklığıdır.

Şimdi $P \in \Pi$ olsun. $OF$ doğru parçası $\Pi$'ye diktir, bu yüzden $|PO|^2 - r^2 = |PO|^2 - |OF|^2 = |PF|^2$ olur. $\beta = \pi/2$ ise $\Pi$ düzlemi $\sigma$'ya paraleldir ve $h_P$ her $P \in \Pi$ için aynıdır. Böylece $\Pi \cap K$ merkezi $F$ olan bir çemberdir. $\beta < \pi/2$ ise $\sigma$ eksene dik olduğundan $\Pi$ ve $\sigma$ düzlemleri $d$ doğrusunda $\pi/2 - \beta$ açısıyla kesişir. Böylece $h_P = \operatorname{dist}(P, d) \cos\beta$ olur ve $P \in K$ ancak ve ancak $|PF| = (\cos\beta / \cos\alpha) \operatorname{dist}(P, d)$ ise sağlanır.
:::

@fig:cnq-dandelin içindeki resim, ispatın arkasındaki şekli gösterir. $P \in \Pi \cap K$ için koninin $VP$ doğrusu $S$'ye, $\sigma$ içindeki çemberin bir $Q$ noktasında değer. $PF$ ve $PQ$ doğru parçaları, $P$'den $S$'ye çizilen iki teğet parçasıdır, bu yüzden uzunlukları eşittir. Bu, @eq:cnq-dandelin-identity özdeşliğinin sözlerle ifadesidir.

::: figure fig:cnq-dandelin {fig=g2-cnq-dandelin width=0.62}
Bir Dandelin küresi. Küre koniye $\sigma$ düzlemindeki bir çember boyunca değer ve kesen düzleme $F$ odağında değer. İki düzlemin kesiştiği $d$ doğrusu doğrultmandır. Kesitin bir $P$ noktası için $PF$ ve $PQ$ teğet parçalarının uzunlukları eşittir.
:::

$\cos\beta / \cos\alpha$ dış merkezliği, düzlem koninin doğrularından daha az dik olduğunda ($\beta > \alpha$) $1$'den küçüktür ve o zaman $\Pi$, $K$'nin yalnızca bir yarısını bir elips boyunca keser. $\Pi$ koninin bir doğrusuna paralel olduğunda $1$'dir, $\Pi$ daha dik olduğunda $1$'den büyüktür. Bu, @fig:cnq-opening içindeki örüntüdür. Bir elips için $\Pi$'nin öbür yanında ikinci bir Dandelin küresi vardır ve o ikinci odağı verir (@exr:cnq-two-spheres).

## Yansıma özelliği

Bir koniğin teğet doğrusu, onunla bir çift katlı noktada kesişen doğrudur. @sec:cnq-five-points kısmı bunu kesin olarak tanımlar (@def:cnq-tangent). Burada bir olguyu kullanırız. $q$, sıfır kümesi bu konik olan ikinci dereceden bir polinom olsun. $q$, koniğin bir $P$ noktasından geçen bir doğru üzerinde $P$ dışında pozitifse, bu doğru $P$'deki teğettir. Gerçekten, $t \mapsto q(P + t v)$ en çok ikinci dereceden bir polinomdur, $t = 0$'da $0$'dır ve başka yerde pozitiftir, bu yüzden $t = 0$ çift katlı köktür.

::: proposition prop:cnq-reflective (Yansıma özelliği) {lean="none: the proof is long and is left to a later pass"}
1. $P$, odakları $F_1$ ve $F_2$ olan bir elipsin noktası olsun. $P$'deki teğet, $PF_1$ ve $PF_2$ ile eşit açılar yapar.
2. $P$, odağı $F$ ve doğrultmanı $d$ olan bir parabolün noktası olsun ve $D$, $P$'den $d$'ye inilen dikmenin ayağı olsun. $P$'deki teğet $FPD$ açısını ikiye böler.
:::

::: proof
Madde 1 için $\ell$, $P$'den geçen ve $PF_1$ ile $PF_2$ ile eşit açılar yapan, $F_1 P F_2$ açısının dışında kalan doğru olsun. $F_2'$, $F_2$'nin $\ell$'ye göre ayna görüntüsü olsun. O zaman yansıma yasasında olduğu gibi $F_1$, $P$, $F_2'$ bir doğru üzerindedir. $X \in \ell$ ve $X \ne P$ için üçgen eşitsizliğiyle
$$ |XF_1| + |XF_2| = |XF_1| + |XF_2'| > |F_1 F_2'| = |PF_1| + |PF_2| = 2a $$
olur. Şimdi standart koordinatlarda $g(X) = x^2/a^2 + y^2/b^2 - 1$ olsun. $g(X) \le 0$ ise $F_1$'den çıkıp $X$'ten geçen ışın, $g \le 0$ dışbükey bölgesinden elipsin bir $Y$ noktasında çıkar ve $X$, $F_1 Y$ doğru parçası üzerindedir. O zaman $|XF_1| + |XF_2| \le |XF_1| + |XY| + |YF_2| = 2a$ olur. Demek ki $\ell$ üzerinde $P$ dışında $g > 0$'dır ve $\ell$, $P$'deki teğettir.

Madde 2 için $\ell$, $FPD$ açısının açıortayı olsun. $|PF| = |PD|$ olduğundan $\ell$'ye göre yansıma $F$ ile $D$'nin yerini değiştirir. $X \in \ell$ ve $X \ne P$ için $|XF| = |XD| > \operatorname{dist}(X, d)$ bulunur, çünkü $XD$, $d$'ye dik değildir. Böylece ikinci dereceden bir polinom olan $q(X) = |XF|^2 - \operatorname{dist}(X, d)^2$, $\ell$ üzerinde $P$ dışında pozitiftir.
:::

Yani eliptik bir aynanın bir odağından çıkan ışık ışını öbür odağa gider ve parabolik bir aynanın eksenine paralel ışınlar odakta buluşur. @fig:cnq-reflective içindeki resim ikisini de gösterir. Hiperbolün de bir yansıma özelliği vardır (@exr:cnq-hyperbola-reflect).

::: figure fig:cnq-reflective {fig=g2-cnq-reflective}
Yansıma özelliği. (a) Bir elipsin $P$ noktasında teğet, $PF_1$ ve $PF_2$ ile eşit açılar yapar. (b) Bir parabolün $P$ noktasında teğet, $PF$ ile ve eksene paralel olarak $P$'ye gelen ışınla eşit açılar yapar.
:::

::: check chk:cnq-conics
1. $x^2/25 + y^2/9 = 1$ elipsinin dış merkezliğini, odaklarını ve doğrultmanlarını bulun.
2. Bir düzlem, yarı açısı $45°$ olan bir koninin ekseniyle $60°$ açı yapıyor. Kesitin türü nedir?
3. Odakları $(\pm 5, 0)$ olan ve $\bigl| |PF_1| - |PF_2| \bigr| = 6$ koşulunu sağlayan hiperbolün denklemini bulun.
:::
