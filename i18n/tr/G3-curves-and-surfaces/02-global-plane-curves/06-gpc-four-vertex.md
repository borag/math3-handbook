---
title: Dört tepe noktası teoremi
source: content/G3-curves-and-surfaces/02-global-plane-curves/06-gpc-four-vertex.md
source_hash: "61636a79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı bir eğri boyunca eğrilik bir en büyük ve bir en küçük değer alır, bu yüzden türevi en az iki kez sıfır olur. Bir elips için türev dört kez sıfır olur: iki eksenin uçlarında. Bu kısım, $\kappa_s > 0$ olan her kapalı dışbükey eğri için dördün en küçük sayı olduğunu ispatlar. Bu, Mukhopadhyaya'nın 1909 tarihli bir teoremidir. İspat yalnızca iki integralin sıfır olmasını ve eğrinin iki noktasından geçen bir doğruyu kullanır.

::: definition def:gpc-vertex (Tepe noktası)
$C^3$ sınıfından regüler bir $\boldsymbol{\beta}$ düzlem eğrisinin **tepe noktası** (vertex), $\kappa_s'(s) = 0$ olan $\boldsymbol{\beta}(s)$ noktasıdır.
:::

::: lean def:gpc-vertex
:::

Herhangi bir regüler $t$ parametresinde $d\kappa_s/dt = (d\kappa_s/ds)\,(ds/dt)$ ve $ds/dt > 0$ olduğundan, tepe noktaları $d\kappa_s/dt$ türevinin sıfırlarıdır. Bir çemberde her nokta bir tepe noktasıdır. Kapalı bir eğrinin en az iki tepe noktası vardır: $\kappa_s$ en büyük ve en küçük değerini bu noktalarda alır (@thm:extreme-value).

::: example ex:gpc-ellipse-vertices (Bir elipsin tepe noktaları)
$a > b > 0$ olmak üzere $(a\cos t, b\sin t)$ elipsi için @eq:gpc-ellipse-curvature, $D = a^2\sin^2 t + b^2\cos^2 t$ olmak üzere $\kappa_s = ab\,D^{-3/2}$ verir. O zaman $dD/dt = (a^2 - b^2)\sin 2t$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ \frac{d\kappa_s}{dt} = -\frac{3ab}{2}\,(a^2 - b^2)\,\frac{\sin 2t}{D^{5/2}} . $$
Bu türev ancak ve ancak $\sin 2t = 0$ ise, yani $t = 0, \pi/2, \pi, 3\pi/2$ için $0$ olur. Elipsin dört tepe noktası vardır: eksenlerinin uçları.
:::

## İki integral

::: lemma lem:gpc-moment (Eğriliğin iki integrali)
$\boldsymbol{\beta}$, uzunluğu $L$ olan, birim hızlı, $C^3$ sınıfından kapalı bir düzlem eğrisi olsun. O zaman şu eşitlikler geçerlidir:
$$ \int_0^L \kappa_s'(s)\,ds = 0 , \qquad \int_0^L \kappa_s'(s)\,\boldsymbol{\beta}(s)\,ds = \mathbf{0} . $$ {#eq:gpc-moment}
:::

::: proof
Birinci integral $\kappa_s(L) - \kappa_s(0) = 0$ olur. İkincisi için kısmi integral alalım:
$$ \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds = \big[ \kappa_s\boldsymbol{\beta} \big]_0^L - \int_0^L \kappa_s\,\mathbf{T}\,ds = -\int_0^L \kappa_s\,\mathbf{T}\,ds . $$
$J$ doğrusal olduğu ve $J^2 = -I$ olduğu için $(J\mathbf{T})' = J\mathbf{T}' = \kappa_s J^2\mathbf{T} = -\kappa_s\mathbf{T}$ olur. Bu yüzden son integral $-\big[ J\mathbf{T} \big]_0^L = \mathbf{0}$ eder.
:::

::: lean lem:gpc-moment
:::

## Ovaller

Teoremin ispatı, bir doğrunun kendisini, doğrunun her iki yanında birer tane olmak üzere iki yaya ayırdığı bir eğriye ihtiyaç duyar. $\kappa_s > 0$ ve indeksi $1$ olan eğriler bu özelliğe sahiptir.

Her yerde $\kappa_s > 0$ olan ve dönme indeksi $1$ olan, $C^2$ sınıfından kapalı regüler bir düzlem eğrisine [oval]{.idx} denir.

::: proposition prop:gpc-oval (Ovaller basit ve dışbükeydir)
$\boldsymbol{\beta}$, uzunluğu $L$ olan ve yay uzunluğuyla parametrelenmiş bir oval olsun.

1. Her $s$ için @eq:gpc-height yükseklik fonksiyonunda, $s$'den $L$'nin bir katı kadar farklı olmayan her $u$ için $h_s(u) > 0$ olur. Yani $\boldsymbol{\beta}$ basit ve dışbükeydir.
2. $p < q < p + L$ olsun ve $\mathbf{w} \ne \mathbf{0}$, $\boldsymbol{\beta}(q) - \boldsymbol{\beta}(p)$ vektörüne ortogonal olsun. O zaman $g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(p)) \cdot \mathbf{w}$ fonksiyonu $(p, q)$ üzerinde tek bir kesin işarete, $(q, p + L)$ üzerinde ise ters kesin işarete sahiptir.
:::

::: proof
1. $\theta$ bir açı fonksiyonu olsun. $\theta' = \kappa_s > 0$ olduğundan kesin artandır ve $\theta(s + L) = \theta(s) + 2\pi$ olur. $J\mathbf{T}(s) = \mathbf{e}(\theta(s) + \pi/2)$ olduğundan şu eşitlik geçerlidir:
$$ h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s) = \sin\big( \theta(u) - \theta(s) \big) . $$
$u^*$, $(s, s + L)$ içinde $\theta(u^*) = \theta(s) + \pi$ olan parametre olsun. O zaman $(s, u^*)$ üzerinde $h_s' > 0$ ve $(u^*, s + L)$ üzerinde $h_s' < 0$ olur. Bu yüzden $h_s$, $h_s(s) = 0$ değerinden artar, sonra azalarak $h_s(s + L) = 0$ değerine iner ve $(s, s + L)$ üzerinde $h_s > 0$ olur. Özellikle orada $\boldsymbol{\beta}(u) \ne \boldsymbol{\beta}(s)$ olduğundan eğri basittir ve @def:gpc-convex-curve gereğince dışbükeydir.

2. İlk olarak, eğrinin hiçbir üç noktası aynı doğru üzerinde değildir. $\boldsymbol{\beta}(s_1), \boldsymbol{\beta}(s_2), \boldsymbol{\beta}(s_3)$ noktalarının aynı doğru üzerinde olduğunu ve bir $0 < \lambda < 1$ için $\boldsymbol{\beta}(s_2) = \lambda\boldsymbol{\beta}(s_1) + (1 - \lambda)\boldsymbol{\beta}(s_3)$ olduğunu varsayalım. $\mathbf{x} \mapsto (\mathbf{x} - \boldsymbol{\beta}(s_2)) \cdot J\mathbf{T}(s_2)$ fonksiyonu afindir, dolayısıyla madde 1 gereğince $0 = h_{s_2}(s_2) = \lambda h_{s_2}(s_1) + (1 - \lambda) h_{s_2}(s_3) > 0$ olur, bu bir çelişkidir. Böylece $g$ fonksiyonunun $[p, p + L)$ içinde $p$ ve $q$ dışında sıfırı yoktur ve iki açık yayın her birinde tek bir kesin işarete sahiptir. İşaretlerin aynı olduğunu, örneğin her yerde $g \ge 0$ olduğunu varsayalım. O zaman $g$ fonksiyonunun $p$'de minimumu vardır, yani $g'(p) = \mathbf{T}(p) \cdot \mathbf{w} = 0$ olur ve $\mathbf{T}(p)$ kirişe paraleldir. O zaman $\boldsymbol{\beta}(q)$ noktası $\boldsymbol{\beta}(p)$ noktasındaki teğet doğru üzerinde olur, bu da $h_p(q) > 0$ ile çelişir.
:::

## Teorem

$C^3$ sınıfından regüler basit kapalı bir eğrinin en az dört tepe noktası olduğunu söyleyen teoreme **dört tepe noktası teoremi** (four vertex theorem) denir. Onu, ispatın en kısa olduğu ovaller için ispatlıyoruz ve genel basit kapalı eğrilere kısmın sonunda dönüyoruz. @fig:gpc-four-vertex, dört tepe noktalı bir elipsi ve yalnızca iki tepe noktalı bir limaçonu gösteriyor.

::: theorem thm:gpc-four-vertex (Ovaller için dört tepe noktası teoremi)
$C^3$ sınıfından bir ovalin en az dört tepe noktası vardır.
:::

::: proof
$\boldsymbol{\beta}$ oval olsun ve $L$ periyoduyla yay uzunluğuyla parametrelenmiş olsun. $[0, L)$ içinde sonsuz çoklukta tepe noktası varsa gösterilecek bir şey yoktur. Aksi hâlde $\kappa_s'$ fonksiyonunun bir periyotta sonlu çoklukta sıfırı vardır ve iki komşu sıfır arasında sabit bir işarete sahiptir. Eğri boyunca bir tur atınca işaret çift sayıda değişir. Hiç değişmezse her yerde $\kappa_s' \ge 0$ ya da her yerde $\kappa_s' \le 0$ olur. @lem:gpc-moment gereğince $\int_0^L \kappa_s' = 0$ olduğundan her yerde $\kappa_s' = 0$ olur ve her nokta bir tepe noktasıdır.

İşaretin tam olarak iki kez, $p < q < p + L$ parametrelerinde değiştiğini varsayalım. O zaman $\kappa_s'$ fonksiyonunun $(p, q)$ üzerinde bir işareti, $(q, p + L)$ üzerinde diğer işareti vardır ve $(p, q)$ üzerinde özdeş olarak $0$ değildir. @prop:gpc-oval içindeki madde 2'deki gibi $\mathbf{w}$ ve $g$ alalım. O zaman $g$ fonksiyonunun $(p, q)$ üzerinde bir kesin işareti, $(q, p + L)$ üzerinde ters işareti vardır. Bu yüzden $\kappa_s'\,g$ çarpımı bütün periyotta aynı işarete, $\ge 0$ ya da $\le 0$ işaretine sahiptir. @lem:gpc-moment gereğince şu eşitlik geçerlidir:
$$ \int_0^L \kappa_s'(s)\,g(s)\,ds = \Big( \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds \Big) \cdot \mathbf{w} - \big( \boldsymbol{\beta}(p) \cdot \mathbf{w} \big) \int_0^L \kappa_s'\,ds = 0 . $$
Tek işaretli ve integrali $0$ olan sürekli bir fonksiyon her yerde $0$'dır. Yani $\kappa_s'\,g = 0$ olur ve $(p, q)$ üzerinde $g \ne 0$ olduğundan bu aralıkta $\kappa_s' = 0$ çıkar, bu bir çelişkidir.

Demek ki işaret en az dört kez değişir ve her değişim ayrı bir tepe noktasında olur.
:::

::: figure fig:gpc-four-vertex {fig=g3-gpc-four-vertex width=1.0}
$(2\cos t, \sin t)$ elipsi ve $r = \frac12 + \cos t$ limaçonu, her biri, $t$'nin fonksiyonu olarak çizilen işaretli eğriliğiyle birlikte. Noktalar tepe noktalarını gösterir. Elipsin dört tepe noktası vardır. Limaçonda $\kappa_s > 0$ ama dönme indeksi $2$'dir ve yalnızca iki tepe noktası vardır.
:::

İndeksin $1$ olması varsayımı atılamaz. $b > 0$ olmak üzere $\boldsymbol{\gamma}(t) = (b + \cos t)(\cos t, \sin t)$ limaçonunun hızı $(b^2 + 1 + 2b\cos t)^{1/2}$ olduğundan $b \ne 1$ için regülerdir. Kutupsal koordinatlarda bir $r(t)$ eğrisi için işaretli eğrilik $(r^2 + 2r'^2 - r r'')/(r^2 + r'^2)^{3/2}$ olduğundan (@exr:gpc-limacon-vertices), burada eğrilik şudur:
$$ \kappa_s(t) = \frac{b^2 + 2 + 3b\cos t}{(b^2 + 1 + 2b\cos t)^{3/2}} . $$ {#eq:gpc-limacon-curvature}
$b = \frac12$ için pay en az $\frac34$ olduğundan $\kappa_s > 0$ olur ve indeks, @ex:gpc-index-examples gereğince $2$'dir. Türev $d\kappa_s/dt = 3b\sin t\,(1 + b\cos t)/(b^2 + 1 + 2b\cos t)^{5/2}$ olur ve $b = \frac12$ için yalnızca $t = 0$ ve $t = \pi$ noktalarında sıfırlanır. Orada $\kappa_s$ değerleri $\frac{10}{9}$ ve $6$'dır. Yani bu eğrinin iki tepe noktası vardır.

## Ovallerin ötesi

Dört tepe noktası teoremi, çember olmayan ve $C^3$ sınıfından her basit kapalı eğri için, $\kappa_s$ işaret değiştirdiğinde de geçerlidir. Mukhopadhyaya bunu 1909'da ovaller için [@mukhopadhyaya1909], Adolf Kneser ise 1912'de bütün basit kapalı eğriler için ispatladı. Bütün basit kapalı eğriler için kısa bir ispat Robert Osserman'a aittir [@osserman1985]. O, eğriyi içeren en küçük çemberi kullanır. Eğrinin bu çemberle $n$ ayrı parçada kesiştiğini varsayalım. O zaman $n \ge 2$ olur ya da parçalardan biri çemberin bir yayıdır. Eğrinin en az $2n$ tepe noktası vardır, parçalardan biri yay ise iki tane daha vardır [@deturck2006].

@thm:gpc-four-vertex ispatında $\kappa_s'$ en az dört kez işaret değiştirir, dolayısıyla $\kappa_s$ fonksiyonunun en az iki yerel maksimumu ve iki yerel minimumu vardır. Bunun karşıtı da doğrudur ve basit bir kapalı eğrinin eğriliği üzerindeki tek koşulun bu olduğunu gösterir.

::: theorem thm:gpc-dahlberg (Dahlberg)
$\kappa$, çember üzerinde sürekli bir fonksiyon olsun ve ya sıfırdan farklı bir sabit olsun ya da en az iki yerel maksimumu ve en az iki yerel minimumu olsun. O zaman, $t$ parametreli noktadaki eğriliği $\kappa(t)$ olan basit bir kapalı eğri vardır [@dahlberg2005].
:::

Herman Gluck bunu 1971'de $\kappa > 0$ için ispatladı. Björn Dahlberg genel durumu 1997'de ispatladı. Ocak 1998'de öldü ve makalesi 2005'te meslektaşlarının düzenlemesiyle yayımlandı [@deturck2006]. Teoremde eğrinin $t$ parametresinin yay uzunluğu olması gerekmez. Aksi hâlde @thm:gpc-hopf teoremindeki $\int \kappa = 2\pi$ koşulu gerekirdi.

::: check chk:gpc-four-vertex
1. Sonlu çoklukta tepe noktası olan, $C^3$ sınıfından kapalı bir eğri boyunca $\kappa_s'$ neden çift sayıda işaret değiştirir?
2. @eq:gpc-limacon-curvature içindeki limaçon hangi $b > 1$ değerleri için bir ovaldir?
3. $y = x^4$ grafiğinin tepe noktaları nerededir ve bu neden teoremle çelişmez?
:::
