---
title: Düzenli alt çizgeler
source: content/D7-extremal-combinatorics/09-polynomial-method/03-capm-regular-subgraph.md
source_hash: "5bc64590"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düşük dereceli sistemlerin sıfırları

Değişken sayısı denklem sayısından fazla olan homojen bir doğrusal denklem sisteminin sıfırdan farklı bir çözümü vardır. Sıradaki teorem, her denklem derecesiyle sayılırsa, bunun bir asal modülüne göre daha yüksek dereceli denklemler için de doğru olduğunu söyler. Burada $\deg 0 = 0$ alırız.

::: theorem thm:capm-chevalley (Chevalley)
$p$ bir asal olsun ve $f_1, \dots, f_k \in \mathbb{F}_p[x_1, \dots, x_m]$ polinomları, her $i$ için $f_i(0) = 0$ koşulunu ve şu eşitsizliği sağlasın:
$$ \deg f_1 + \dots + \deg f_k < m . $$
O zaman $\mathbb{F}_p^m$ içinde $f_1(s) = \dots = f_k(s) = 0$ olan bir $s \ne 0$ noktası vardır.
:::

::: proof
Fermat'nın küçük teoremi gereğince $\mathbb{F}_p$ içindeki her $a \ne 0$ için $a^{p-1} = 1$ olur; ayrıca $0^{p-1} = 0$ olur. Demek ki $1 - a^{p-1}$, $a = 0$ için 1, diğer bütün $a$ değerleri için 0'dır. $P$ şu olsun:
$$ P(x) = \prod_{i=1}^{k} \big( 1 - f_i(x)^{p-1} \big) - \prod_{j=1}^{m} \big( 1 - x_j^{p-1} \big) . $$
Birinci çarpım, $f_i$ polinomlarının ortak sıfırlarında 1, diğer bütün noktalarda 0'dır. İkinci çarpım orijinde 1, diğer bütün noktalarda 0'dır. Dolayısıyla $P(0) = 1 - 1 = 0$ olur ve geriye $P(s) \ne 0$ olan bir $s$ noktası bulmak kalır. Böyle bir nokta 0 değildir, bu yüzden ikinci çarpım orada 0'dır. O zaman birinci çarpım 0 değildir ve $s$ bir ortak sıfırdır.

Birinci çarpımın toplam derecesi en çok $(p-1)(\deg f_1 + \dots + \deg f_k) < (p-1) m$ olur. Demek ki $P$ polinomunun toplam derecesi $(p-1) m$'dir ve $x_1^{p-1} \cdots x_m^{p-1}$ teriminin katsayısı $-(-1)^m \ne 0$ olur. @thm:capm-nullstellensatz teoremini $t_j = p - 1$ ve $S_j = \mathbb{F}_p$ ile kullanırız. Bu kümenin $p > t_j$ elemanı vardır, bu yüzden $s$ noktası vardır.
:::

$f_i(0) = 0$ koşulu gereklidir: üç değişkenli $x_1 = 0$ ve $x_1 + 1 = 0$ denklemlerinin ortak çözümü yoktur. Dereceler üzerindeki sınır da gereklidir. $p = 3$ için $x_1^2 + x_2^2$ polinomu iki değişkenlidir, derecesi 2'dir ve biricik sıfırı orijindir.

## Derece sıfır ya da üç

Bir çizge ne zaman 3-düzenli bir alt çizge, yani her köşesinin derecesi 3 olan boş olmayan bir alt çizge içerir? Büyük bir ortalama derece kuşkusuz gereklidir, ama ayrıtların nasıl seçileceği açık değildir. Ayrıtları 3 modülüne göre bir denkleme seçtiririz.

Bu kısımda çizgeler sonludur ve ilmek içermez, ama iki köşe birden fazla ayrıtla birleştirilmiş olabilir. Bir köşenin derecesi, o köşedeki ayrıtların sayısıdır.

::: theorem thm:capm-regular-subgraph (Alon, Friedland ve Kalai)
$G$ ilmek içermeyen sonlu bir çizge olsun; çoklu ayrıtlara izin verilsin. Ortalama derecesi 4'ten büyük, en büyük derecesi en çok 5 olsun. O zaman $G$, 3-düzenli bir alt çizge içerir.
:::

Fikir, her $e$ ayrıtına $\mathbb{F}_3$ içinde bir $x_e$ değişkeni vermek ve $x_e \ne 0$ olan ayrıtları tutmaktır. $x_e^2$ sayısı bu ayrıtlar için 1, diğerleri için 0'dır. Demek ki bir köşedeki $x_e^2$ değerlerinin toplamı, 3 modülüne göre, o köşenin yeni derecesidir.

::: proof
$G$ çizgesinin $n$ köşesi ve $m$ ayrıtı olsun. Ortalama derece $\frac{2m}{n} > 4$ olduğundan $m > 2n$ olur. Her $v$ köşesi için $f_v$ şu olsun:
$$ f_v = \sum_{e \ni v} x_e^2 \in \mathbb{F}_3[x_e : e \text{ bir ayrıt}] , $$
burada toplam $v$ köşesindeki bütün ayrıtlar üzerindendir. Bunlar $m$ değişkenli $n$ polinomdur ve $f_v(0) = 0$ sağlanır. Her birinin derecesi en çok 2'dir, bu yüzden derecelerin toplamı en çok $2n < m$ olur. $p = 3$ ile @thm:capm-chevalley gereğince bir $s \ne 0$ ortak sıfırı vardır.

$H$, $s_e \ne 0$ olan $e$ ayrıtlarının kümesi olsun. Bu küme boş değildir. Her $v$ köşesi için $H$ kümesinin $v$ köşesindeki ayrıtlarının sayısı $\mathbb{F}_3$ içinde $\sum_{e \ni v} s_e^2 = 0$ olur, bu yüzden 3'e bölünür. Bu sayı en çok 5'tir, bu yüzden 0 ya da 3'tür. $H$ içinde üç ayrıtı olan köşeler ve $H$ kümesinin ayrıtları 3-düzenli bir alt çizge oluşturur.
:::

Ortalama derece yalnızca $2n < m$ için, en büyük derece de yalnızca 6 derecesini ve 3'ün daha büyük katlarını dışlamak için kullanılır. İspat, $G$ çizgesinin hiçbir yapısını kullanmaz ve alt çizgenin hızlı bir biçimde nasıl bulunacağını söylemez.

::: corollary cor:capm-four-regular (Bir ayrıt daha)
$G$, her köşesinin derecesi 4 olan, ilmek içermeyen sonlu bir çizge olsun ve iki farklı köşe arasına bir ayrıt ekleyin. Yeni çizge 3-düzenli bir alt çizge içerir.
:::

::: proof
Artık iki köşenin derecesi 5, diğerlerinin derecesi 4'tür. Demek ki ortalama derece 4'ten büyüktür ve en büyük derece 5'tir.
:::

@fig:capm-regular bir örnek gösterir. Yeni ayrıt 3-düzenli alt çizgede bulunmak zorunda değildir.

::: figure fig:capm-regular {fig=d7-capm-regular width=1}
Köşeler $0, \dots, 6$'dır ve $i$, 7 modülüne göre $i + 1$ ve $i + 2$ ile birleştirilmiştir. Bu çizge 4-düzenlidir. $0$ ile $3$ arasındaki ayrıt eklenmiştir. Altı kalın ayrıt 0, 1, 2, 3 köşelerinin herhangi ikisini birbiriyle birleştirir. Böylece dört köşeli 3-düzenli bir alt çizge oluştururlar ve 4, 5, 6 köşeleri dışarıda kalır.
:::

::: pitfall pit:capm-average-four (Ortalama derecenin 4 olması yetmez)
Üç köşe alın ve bunların herhangi ikisini iki ayrıtla birleştirin. Her köşenin derecesi 4'tür. 3 köşeli 3-düzenli bir alt çizgenin $\frac{3 \cdot 3}{2}$ ayrıtı olurdu, bu ise bir doğal sayı değildir. 2 köşe üzerinde yalnızca 2 ayrıt vardır. Demek ki bu çizgenin 3-düzenli alt çizgesi yoktur ve @thm:capm-regular-subgraph içindeki ortalama derece için verilen 4 sınırının yerine daha küçük bir sınır ya da “en az 4” konamaz.
:::

::: remark rem:capm-other-primes (Diğer asallar)
Aynı ispat, $x_e^{p-1}$ ifadesi $x_e^2$ yerine konarak her $p$ asalı için işler. Ortalama derecesi $2p - 2$'den büyük ve en büyük derecesi en çok $2p - 1$ olan, ilmek içermeyen sonlu bir çizge $p$-düzenli bir alt çizge içerir. N. Alon, S. Friedland ve G. Kalai bunu asalların bütün kuvvetleri için de ispatladı [@alonfriedland1984]. O zaman @thm:capm-chevalley yerine J. Olson'ın bir teoremi gerekir ve @exr:capm-olson bunu polinomlarla ispatlar.
:::

## Çözümlerin sayısı {#sec:capm-link-t5 link=T5}

@thm:capm-chevalley, aşikâr sıfırdan başka bir sıfır daha verir. T5 cildindeki [[chevalley-warning-theorem|Chevalley-Warning teoremi]] daha fazlasını söyler: ortak sıfırların sayısı $p$ ile bölünür; bu, daha büyük sonlu cisimler üzerinde ve $f_i(0) = 0$ koşulu olmadan da doğrudur (@thm:lpos-chevalley-warning). Her $i$ için $f_i(0) = 0$ ise bu sayı en az 1'dir, bu yüzden en az $p$'dir. T5 bunu, $\mathbb{F}_q((t))$ üzerinde $d$ dereceli ve $d^2$'den fazla değişkenli her homojen polinomun sıfırdan farklı bir çözümü olduğunu göstermek için kullanır.

::: check chk:capm-regular-subgraph
1. @thm:capm-regular-subgraph teoreminin ispatında @fig:capm-regular içindeki çizge için kaç denklem ve kaç değişken vardır?
2. Neden $x_e^2$ kullanırız da $x_e$ kullanmayız?
3. Bir çizgenin ortalama derecesi 4'ten büyük ve en büyük derecesi 6 olsun. İspat yine de ne verir?
:::
