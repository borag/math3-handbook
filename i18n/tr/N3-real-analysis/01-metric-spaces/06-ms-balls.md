---
title: Yuvarlar, sınırlı kümeler ve çap
source: content/N3-real-analysis/01-metric-spaces/06-ms-balls.md
source_hash: "b797ad10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de bir limit aralıklarla tanımlandı: yeterince büyük her $n$ için $a_n$, $(L - \varepsilon, L + \varepsilon)$ aralığında yer alıyorsa $a_n \to L$ olur. Aralık, $L$'ye uzaklığı $\varepsilon$'dan küçük olan sayıların kümesidir. Bir metrik uzayda aynı küme bir yuvardır.

::: definition def:ms-ball (Açık ve kapalı yuvarlar)
$(X, d)$ bir metrik uzay, $x \in X$ ve $r > 0$ olsun. $x$ merkezli, $r$ yarıçaplı **açık yuvar** (open ball) şu kümedir:
$$ B(x, r) = \{ y \in X : d(x, y) < r \} , $$
$x$ merkezli, $r$ yarıçaplı **kapalı yuvar** (closed ball) ise şu kümedir:
$$ \overline{B}(x, r) = \{ y \in X : d(x, y) \le r \} . $$
:::

::: lean def:ms-ball
:::

Her yuvar merkezi $x$'i içerir, çünkü $d(x, x) = 0 < r$. $\mathbb{R}$'de açık yuvar $B(x, r)$, $(x - r, x + r)$ aralığıdır ve kapalı yuvar $[x - r, x + r]$ aralığıdır. Düzlemde orijin merkezli 1 yarıçaplı yuvarlar, $d_1$, $d_2$ ve $d_\infty$ metriklerinin her biri için bir tane olmak üzere @fig:ms-opening içindeki üç kümedir. $X$'in bir $Y$ alt uzayında, $Y$'nin bir $y$ noktası merkezli yuvar, $X$'teki yuvarın $Y$'ye kısıtlanmış hâlidir: $B(y, r) \cap Y$. Örneğin $\mathbb{R}$'nin alt uzayı olarak $[0, 1]$'de, $0$ merkezli $\tfrac12$ yarıçaplı açık yuvar $[0, \tfrac12)$ olur.

## Yuvarlardan bir galeri

Başka metriklerde yuvarlar dairelerden çok farklı şekiller alır ve bu şekiller bir metrik hakkında çok şey söyler.

::: example ex:ms-ball-gallery (Çeşitli metriklerde yuvarlar)
1. Ayrık metrikte $r \le 1$ için $B(x, r) = \{x\}$ ve $r > 1$ için $B(x, r) = X$ olur. Kapalı yuvar $\overline{B}(x, 1)$ bütün $X$'tir, aynı yarıçaplı açık yuvar ise $\{x\}$'tir.
2. $\mathbb{Z}$ üzerindeki 3-adik uzaklıkta açık yuvar $B(0, 1)$, $|n|_3 < 1$ olan $n$ tam sayılarının kümesidir, yani 3'ün katlarıdır. Bu küme $-6$, $-3$, 0, 3 ve 6'yı içerir, aralarındaki tam sayıların hiçbirini içermez.
:::

Bir örnek daha için, her demiryolu hattının başkentten geçtiği bir ülke düşünün; Fransa'nın hatlarının bir zamanlar Paris'ten geçtiği söylenirdi. Başkenti düzlemin orijini $P$'ye koyun ve bir $x$ noktasının Öklid uzunluğunu $\lVert x \rVert$ ile yazın. $x$ ve $y$ noktaları $P$'den geçen ortak bir doğru üzerindeyse tren birinden ötekine doğrudan gider ve uzaklık $\lVert x - y \rVert$ olur. Aksi hâlde yolculuk başkentten geçer ve uzaklık $\lVert x \rVert + \lVert y \rVert$ olur. Bu, [Fransız demiryolu metriği]{.idx}dir; bunun bir metrik olduğu @exr:ms-railway alıştırmasında ispatlanır.

$\lVert x \rVert = 1$ olan bir $x$ noktası alın ve yarıçapı $r = 2$ seçin. $P$ ile $x$'ten geçen doğrunun dışındaki bir $y$ noktası, $1 + \lVert y \rVert < 2$ olduğunda, yani $\lVert y \rVert < 1$ olduğunda $B(x, 2)$ içindedir. O doğru üzerindeki bir nokta, $\lVert y - x \rVert < 2$ olduğunda yuvarın içindedir. Böylece yuvar, @fig:ms-balls-gallery içindeki (b) resminde görüldüğü gibi, $P$ merkezli 1 yarıçaplı açık daire ile doğrunun bir parçasından oluşur; bu parça, $P$'nin 1 uzaklık gerisinden 3 uzaklık ötesine kadar uzanır.

::: figure fig:ms-balls-gallery {fig=n3-ms-balls-gallery width=0.95}
Üç metrikte açık yuvarlar. (a) Düzlemdeki ayrık metrikte $B(x, 1)$ yalnızca $x$ noktasından oluşur ve $B(x, 2)$ bütün $X$ düzlemidir. (b) $P$ merkezli Fransız demiryolu metriğinde, $\lVert x \rVert = 1$ olan bir $x$ noktası merkezli $B(x, 2)$ yuvarı, $P$ merkezli bir açık daire ile $P$ ve $x$'ten geçen doğrunun bir parçasıdır. İçi boş uç noktalar yuvarın içinde değildir. (c) $\mathbb{Z}$ üzerindeki 3-adik uzaklıkta $B(0, 1)$ yuvarı, 3'ün katlarından oluşan $3\mathbb{Z}$ kümesidir.
:::

## Sınırlı kümeler ve çap

::: definition def:ms-bounded (Sınırlı küme)
Bir $X$ metrik uzayının bir $A$ kümesi bir yuvarın içinde kalıyorsa, yani $A \subseteq B(x, r)$ olacak biçimde bir $x \in X$ noktası ve bir $r > 0$ yarıçapı varsa, $A$'ya **sınırlı küme** (bounded set) denir. Boş küme sınırlıdır.
:::

::: lean def:ms-bounded
:::

Yani bir noktadan $A$'nın noktalarına olan uzaklıkların bir üst sınırı varsa $A$ kümesi **sınırlı**dır. Noktanın seçimi önemli değildir. $A \subseteq B(x, r)$ ise ve $z$ başka herhangi bir noktaysa, her $a \in A$ için $d(z, a) \le d(z, x) + d(x, a) < d(z, x) + r$ olur, yani $A \subseteq B(z, r + d(z, x))$. $\mathbb{R}$'de sınırlı kümeler, N1'deki alttan ve üstten sınırlı kümelerdir (@def:reals-bounded).

Bir kümenin sınırlı olup olmadığı metriğe bağlıdır. $\mathbb{R}$ doğrusu olağan metrikle sınırlı değildir. @ex:ms-metric-from-injection örneğindeki $|\arctan x - \arctan y|$ metriğiyle 0 merkezli 4 yarıçaplı yuvarın içinde kalır, yani sınırlıdır. Ayrık metrikte her küme sınırlıdır. Bir kümenin merkeze bağlı olmayan bir büyüklüğü, onun çapıdır.

::: definition def:ms-diameter (Çap)
Bir metrik uzayın boş olmayan bir $A$ kümesi verilsin. Bu **kümenin çapı** (diameter) şudur:
$$ \operatorname{diam} A = \sup \{ d(x, y) : x, y \in A \} , $$
yani negatif olmayan bir sayı ya da $\infty$. Boş kümenin çapı 0'dır.
:::

::: lean def:ms-diameter
:::

Boş olmayan bir küme, ancak ve ancak çapı sonluysa sınırlıdır. $A \subseteq B(x, r)$ ise $A$'daki her $a$ ve $b$ için $d(a, b) \le d(a, x) + d(x, b) < 2r$ olur, yani $\operatorname{diam} A \le 2r$. Tersine, $\operatorname{diam} A = D$ sonluysa ve $a \in A$ ise $A$'nın her noktasının $a$'ya uzaklığı en çok $D$'dir, yani $A \subseteq B(a, D + 1)$.

::: example ex:ms-diameters (Çaplar)
1. $d_2$ ile $\mathbb{R}^n$'de $B(x, r)$ yuvarının çapı $2r$'dir: bir $e$ birim vektörü ve $t < r$ için $x \pm t\,e$ noktaları arasındaki uzaklık $2t$'dir ve bu, istediğimiz kadar $2r$'ye yaklaşır. $(a, b)$ açık aralığının çapı $b - a$'dır, oysa hiçbir iki noktası arasındaki uzaklık bu değere eşit değildir.
2. $[0, 1]^2$ karesinin çapı $d_2$ için $\sqrt{2}$, $d_1$ için $2$ ve $d_\infty$ için $1$'dir; her biri iki karşıt köşe arasında gerçekleşir.
3. Ayrık metrikte en az iki noktalı bir kümenin çapı 1'dir. Özellikle $B(x, 2) = X$ kümesinin çapı 1'dir; bu, yarıçapının iki katından çok küçüktür.
4. Bir ultrametrik uzayda $\operatorname{diam} \overline{B}(x, r) \le r$ olur, çünkü yuvarın iki noktası $y$ ve $z$ için $d(y, z) \le \max(d(y, x), d(x, z)) \le r$.
:::

## Bir noktanın bir kümeye uzaklığı

Bir kasabanın kıyıya uzaklığı ya da düzlemde bir noktanın bir doğruya uzaklığı, bir noktanın bir kümeye uzaklığıdır. Bu, noktadan kümenin noktalarına olan uzaklıkların en küçüğüdür, en küçüğü varsa.

::: definition def:ms-distance-to-set (Bir noktanın bir kümeye uzaklığı)
$A$, bir $X$ metrik uzayının boş olmayan bir kümesi ve $x \in X$ olsun. $x$ noktasından $A$ kümesine olan uzaklık şu sayıdır; bu sayıya **kümeye uzaklık** (distance to a set) denir:
$$ d(x, A) = \inf \{ d(x, a) : a \in A \} . $$
:::

::: lean def:ms-distance-to-set
:::

Uzaklıklar en az 0 olduğu için infimum vardır (@def:reals-infimum). $d(x, A)$ sayısı, $x$ merkezli ve $A$ ile kesişmeyen en büyük açık yuvarın yarıçapıdır. $B(x, d(x, A))$ yuvarı $A$'dan hiçbir nokta içermez, çünkü her $a \in A$ için $d(x, a) \ge d(x, A)$. $r > d(x, A)$ olan daha büyük her $B(x, r)$ yuvarı ise $A$'dan bir nokta içerir, çünkü $r$ uzaklıkların bir alt sınırı değildir (@fig:ms-distance-to-set).

::: figure fig:ms-distance-to-set {fig=n3-ms-distance-to-set width=0.65}
Düzlemde bir $x$ noktasının bir $A$ kümesine uzaklığı $d(x, A)$. Kesikli çember, $x$ merkezli ve $A$ ile kesişmeyen en büyük açık yuvarı sınırlar ve $A$'ya en yakın $a$ noktasında ona değer. İkinci bir $y$ noktası için $d(y, A) \le d(y, x) + d(x, A)$ olur: $y$'den $x$ üzerinden $A$'ya giden bir yol, en iyi yoldan kısa değildir.
:::

::: example ex:ms-distance-to-set (Kümelere uzaklıklar)
1. $\mathbb{R}$'de $d(x, \mathbb{Z})$, $x$'in en yakın tam sayıya uzaklığıdır. Yani $d(2.3, \mathbb{Z}) = 0.3$ ve $d(2.5, \mathbb{Z}) = 0.5$.
2. $\mathbb{R}$'de $d(\sqrt{2}, \mathbb{Q}) = 0$'dır, çünkü $\sqrt 2$ merkezli her aralık rasyonel sayılar içerir, oysa $\sqrt{2}$, $\mathbb{Q}$'da değildir. Aynı biçimde $d(0, (0, 1]) = 0$. Yani $d(x, A) = 0$ olması $x \in A$ demek değildir ve infimumun bir minimum olması gerekmez. Bölüm 2'de $d(x, A) = 0$ koşulunu sağlayan noktaların kümesine $A$'nın kapanışı denir.
:::

Bir nokta hareket ettiğinde kümeye uzaklık yavaş değişir.

::: proposition prop:ms-distance-to-set-lipschitz (Kümeye uzaklık bir Lipschitz fonksiyonudur)
$A$, bir $X$ metrik uzayının boş olmayan bir kümesi olsun. $X$'teki her $x$ ve $y$ için
$$ |d(x, A) - d(y, A)| \le d(x, y) . $$
:::

::: proof
Her $a \in A$ için üçgen eşitsizliği $d(x, A) \le d(x, a) \le d(x, y) + d(y, a)$ verir. Yani $d(x, A) - d(x, y)$, $a \in A$ için $d(y, a)$ sayılarının bir alt sınırıdır. İnfimum, alt sınırların en büyüğüdür, bu yüzden $d(x, A) - d(x, y) \le d(y, A)$ olur, yani $d(x, A) - d(y, A) \le d(x, y)$. $x$ ile $y$'nin yerlerini değiştirmek $d(y, A) - d(x, A)$ için sınırı verir.
:::

::: lean prop:ms-distance-to-set-lipschitz
:::

$A = \{z\}$ için bu, @prop:ms-reverse-triangle önermesidir. N1'in diliyle, $x \mapsto d(x, A)$ fonksiyonu 1 sabitli bir Lipschitz koşulunu sağlar. Bölüm 5 bu fonksiyonu, ayrık iki kapalı küme üzerinde verilen değerleri alan sürekli fonksiyonlar kurmak için kullanır.

::: check chk:ms-balls
1. $|\arctan x - \arctan y|$ metriğiyle $\mathbb{R}$'nin $B(0, 1)$ açık yuvarını betimleyin.
2. $\{(0, 0), (3, 0), (0, 4)\}$ kümesinin çapını $d_1$, $d_2$ ve $d_\infty$ için hesaplayın.
3. $d_2$ ile düzlemde, $(3, 4)$ noktasının $\overline{B}(0, 1)$ kapalı dairesine ve orijin merkezli 1 yarıçaplı çembere uzaklığını hesaplayın.
:::
