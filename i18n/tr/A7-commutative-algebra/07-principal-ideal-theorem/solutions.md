---
title: "Çözümler"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/solutions.md
source_hash: "c4b00a2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kpit-opening
1. $(x, y, z, w) = (s^3, s^2 t, s t^2, t^3)$ ile: $xz - y^2 = s^4 t^2 - s^4 t^2 = 0$, $xw - yz = s^3 t^3 - s^3 t^3 = 0$ ve $yw - z^2 = s^2 t^4 - s^2 t^4 = 0$.
2. $y = z = 0$ üzerinde hem $xz - y^2$ hem $yw - z^2$ sıfır olur. Üçüncü kuadrik $xw = 0$ olur, dolayısıyla doğru onunla $(1 : 0 : 0 : 0)$ ve $(0 : 0 : 0 : 1)$'de kesişir.
:::

::: answer chk:kpit-avoidance
1. $x + y^2$'yi alın. $y^2$ ve $x$ terimlerinin gösterdiği gibi, ne $(x)$ içindedir ne de $(y)$ içindedir. $x + y$ modülünde $y = -x$ koyabiliriz ve $k[x]$ içinde $x + x^2 \neq 0$ olur.
2. $x^2$'yi içeren bir asal $x$'i içerir ve $(x)$, $(x^2, xy)$'yi içeren bir asaldır. Demek ki $(x)$, ideal üzerindeki biricik minimal asaldır ve yükseklik $\operatorname{ht}((x)) = 1$'dir.
:::

::: answer chk:kpit-principal
1. $(2)$ ve $(3)$ asalları; $(0) \subsetneq (p)$ zinciri yoluyla her birinin yüksekliği $1$'dir.
2. Nilpotent bir eleman her asalın içindedir. Demek ki $(x)$ üzerinde minimal olan asallar $A$'nın minimal asallarıdır ve yükseklikleri $0$'dır.
:::

::: answer chk:kpit-height
1. @thm:kpit-height gereğince yükseklik en çok $2$'dir. Halka bir tamlık bölgesidir, dolayısıyla yüksekliğin $0$ olması $\mathfrak{p} = (0)$ demektir; bu yalnızca $f = g = 0$ için olur. Öteki iki değer de ortaya çıkar: $(x_1)$, $(x_1, x_1)$ üzerinde minimaldir, $(x_1, x_2)$ ise kendi üzerinde minimaldir.
2. Bütün $x_i$'ler $\mathfrak{q}$ içinde olsaydı $\mathfrak{q}$, $I \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$ olan bir asal olurdu ve $\mathfrak{p}$, $I$ üzerinde minimal olmazdı.
:::

::: answer chk:kpit-converse
1. Evet. $(x)$ üzerinde minimal olan biricik asal, yüksekliği $1$ olan $(x)$'tir ve $x + y^2 \notin (x)$'tir. O zaman $(x, x + y^2) = (x, y^2)$'nin radikali $(x, y)$'dir.
2. Hayır. İspat $x_2$'yi $(x_1)$'in minimal asallarının dışında seçer, $x^2$ ise $(x)$ içindedir. Gerçekten de $(x, x^2) = (x)$'tir ve onun $(x)$ minimal asalının yüksekliği $2$ değil, $1$'dir.
:::

::: answer chk:kpit-consequences
1. Bir esas ideal bölgesi Noether halkasıdır ve bütün idealleri, aralarında yüksekliği $1$ olan asallar da olmak üzere, esas idealdir. Demek ki bir tek türlü çarpanlama bölgesidir.
2. $\mathbb{Z}[x]$ içinde $(0) \subsetneq (2)$ zinciri $(0) \subsetneq (2) \subsetneq (2, x)$ zincirini verir. Aynı biçimde $\mathbb{Z}[x][y]$'ye geçmek $(0) \subsetneq (2) \subsetneq (2, x) \subsetneq (2, x, y)$ verir.
:::

::: answer chk:kpit-examples
1. $y^2$ yerine $xz$ koymak, $x y^2 w$'yi $x^2 z w$'ye dönüştürür; bu, $i = 2$ ve $j = 1$ ile $x^i z w^j$ türündendir. İkisinin de görüntüsü $s^3 \cdot s^4 t^2 \cdot t^3 = s^6 \cdot s t^2 \cdot t^3 = s^7 t^5$'tir.
2. $(0) \subsetneq (x_4) \subsetneq (x_4, x_5) \subsetneq (x_4, x_5, x_6) = \mathfrak{p}_3$ zinciri, $A$'nın $\mathfrak{p}_3$'ün içindeki asallarından oluşur, dolayısıyla bunlar $S$ ile kesişmez. @thm:lclz-prime-correspondence gereğince $S^{-1}A$'ya genişletilmişleri, uzunluğu $3$ olan bir asallar zinciri oluşturur.
:::

::: answer chk:kpit-fibres
1. Burada $\mathfrak{m}B = t^2 B$ ve $B/\mathfrak{m}B \cong k[t]/(t^2)$'dir; boyutu $0$'dır. O zaman @eq:kpit-fibre, eşitlikle, $1 \le 1 + 0$ olarak okunur.
2. $B$'nin $\mathfrak{m}$'nin üstündeki bir asalı $\mathfrak{m}B = (x)$'i içerir. $k[x, u]$'nun $(x, u)$'nun içinde olan ve $x$'i içeren asalları, $(x)$ ile, $g(0) = 0$ olan indirgenemez bir $g \in k[u]$ için, yani bir tersinir eleman çarpanı farkıyla $g = u$ için, $(x, g)$'dir. Demek ki asallar $(x)$ ve $(x, u)$'dur.
:::

## Alıştırmalar

::: solution exr:kpit-heights-xyz
İki ideal de asaldır ve bölüm halkaları $k[y, z]$ ve $k[z]$'dir. $(0) \subsetneq (x) \subsetneq (x, y)$ zinciri, yüksekliklerin en az $1$ ve $2$, @thm:kpit-height ise en çok $1$ ve $2$ olduğunu verir. Demek ki $\operatorname{ht}((x)) = 1$ ve $\operatorname{ht}((x, y)) = 2$ olur. @cor:nlst-polynomial-dimension gereğince bölüm halkalarının boyutları $2$ ve $1$'dir. İki durumda da @eq:kpit-height-dim eşitlikle geçerlidir: $1 + 2 = 2 + 1 = 3$.
:::

::: solution exr:kpit-heights-z
$(6)$ üzerinde minimal olan asallar $(2)$ ve $(3)$'tür ve her birinin yüksekliği $1$'dir, dolayısıyla $\operatorname{ht}((6)) = 1$ olur. $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ olduğundan $\mathbb{Z}[x]$'in $(2, x)$ ideali maksimaldir. $(0) \subsetneq (2) \subsetneq (2, x)$ zinciri yüksekliğin en az $2$, @thm:kpit-height ise en çok $2$ olduğunu verir. Demek ki $\operatorname{ht}((2, x)) = 2$ olur.
:::

::: solution exr:kpit-principal-prime
$\mathfrak{p}$, $(x)$ üzerinde minimal olsun. @thm:kpit-principal gereğince $\operatorname{ht}(\mathfrak{p}) \le 1$ olur. $A$ bir tamlık bölgesi olduğundan $(0)$ asaldır ve $x \neq 0$, $\mathfrak{p}$ içinde olduğundan $(0) \subsetneq \mathfrak{p}$ olur. Demek ki $\operatorname{ht}(\mathfrak{p}) = 1$ olur. $\mathfrak{p} = (x)$ sıfırdan farklı bir esas asal ise $x$ tersinir değildir ve $\mathfrak{p}$, $(x)$ üzerinde minimaldir, dolayısıyla yüksekliği $1$'dir.
:::

::: solution exr:kpit-avoidance
$n$ üzerinden tümevarım. $n = 1$ için gösterilecek bir şey yoktur. $n \ge 2$ olsun. $I$, ideallerin $n - 1$ tanesinin birleşiminin içindeyse onlara tümevarım varsayımı uygulanır. Aksi hâlde her $j$ için, $i \neq j$ olan her $I_i$'nin dışında kalan bir $a_j \in I$ seçin. O zaman $a_j \in I_j$ olur.

$n = 2$ için $a = a_1 + a_2 \in I$ koyun. $a \in I_1$ ise $a_2 = a - a_1 \in I_1$ olur; bu yanlıştır. Aynı biçimde $a \notin I_2$ olur.

$n \ge 3$ için $I_n$ ideali asaldır. $a = a_n + a_1 a_2 \cdots a_{n - 1} \in I$ koyun. $a \in I_n$ ise $a_1 \cdots a_{n - 1} \in I_n$, dolayısıyla $i < n$ olan bir $a_i$, $I_n$ asalının içinde olur; bu yanlıştır. $j < n$ olmak üzere $a \in I_j$ ise $a_j \in I_j$ olduğundan $a_1 \cdots a_{n - 1} \in I_j$, dolayısıyla $a_n \in I_j$ olur; bu yanlıştır.

İki durumda da $a \in I$ hiçbir $I_j$'nin içinde değildir. Bu, $I \subseteq I_1 \cup \dots \cup I_n$ olmasıyla çelişir.
:::

::: solution exr:kpit-avoidance-fails
$A$ halkasının $\mathbb{F}_2$ üzerindeki tabanı $1, x, y$'dir ve $x^2 = xy = y^2 = 0$ olur. Demek ki $\mathfrak{m} = \{0, x, y, x + y\}$'dir. $x$'in bir katı, $a \in \mathbb{F}_2$ olmak üzere $(a + bx + cy)x = ax$'tir, dolayısıyla $(x) = \{0, x\}$ olur. Benzer biçimde $(y) = \{0, y\}$ ve $(x + y) = \{0, x + y\}$ olur. Bunların birleşimi $\mathfrak{m}$'dir; $\mathfrak{m}$'nin dört elemanı vardır ve bunların hiçbirinin içinde değildir. İdealler asal değildir: $y \cdot y = 0$, $(x)$ içindedir, $y$ ise değildir; ötekiler için de benzer biçimde. Demek ki üç idealin hiçbiri asal değildir, oysa @exr:kpit-avoidance alıştırmasındaki daha güçlü biçim, asal olmayan en çok iki ideale izin verir.
:::

::: solution exr:kpit-local-finite
1. Her asal $\mathfrak{m}$'nin içindedir, dolayısıyla her asallar zinciri $\mathfrak{m}$'de biten bir zincire uzatılabilir ve $\dim A = \operatorname{ht}(\mathfrak{m})$ olur. $A$ Noether halkası olduğundan $\mathfrak{m}$ ideali sonlu üreteçlidir. Demek ki $\mathfrak{m}/\mathfrak{m}^2$'nin $k$ üzerindeki $d$ boyutu sonludur ve A6, @prop:jrad-minimal-generators gereğince $\mathfrak{m}$'nin $d$ elemanlı bir üreteç kümesi vardır. $\mathfrak{m}$ kendi üzerinde minimal olduğundan @thm:kpit-height, $\operatorname{ht}(\mathfrak{m}) \le d$ verir.
2. Bir $\mathfrak{p}$ asalı sonlu sayıda, diyelim $n$, elemanla üretilir ve kendi üzerinde minimaldir. Demek ki @thm:kpit-height gereğince $\operatorname{ht}(\mathfrak{p}) \le n$ olur.
:::

::: solution exr:kpit-height-dim
1. $A$'nın minimal asalları, @ex:kpit-two-components örneğindeki gibi, $(x)$ ve $(y, z)$'dir, dolayısıyla $\operatorname{ht}(I) = 0$ olur. $A/I$ halkası, $(x)$'te yerelleştirilmiş $k[x]$'tir; boyutu $1$'dir. $A/(x)$ halkası, $(y, z)$'de yerelleştirilmiş $k[y, z]$'dir; boyutu $2$'dir. Her asallar zinciri, bir minimal asalla başlayacak biçimde aşağıya doğru uzatılabilir ve $\dim A/(y, z) = 1$'dir, dolayısıyla $\dim A = 2$ olur. Şimdi $0 + 1 < 2$'dir.
2. Sıfırdan farklı bir $\mathfrak{p}$ asalı $(0) \subsetneq \mathfrak{p} \subseteq \mathfrak{m}$ koşulunu sağlar. $\mathfrak{p} \neq \mathfrak{m}$ ise bu zincirin uzunluğu $2$'dir. Demek ki $A$'nın asalları $(0)$ ve $\mathfrak{m}$'dir. $I = 0$ için @eq:kpit-height-dim eşitsizliğinin iki tarafı da $1$'dir. Bir $I \neq 0$ has ideali için $I$ üzerindeki biricik asal $\mathfrak{m}$'dir, dolayısıyla $\operatorname{ht}(I) = 1$ ve $\dim A/I = 0$ olur. İki taraf da yine $1$'dir.
:::

::: solution exr:kpit-xy-zw
$f = xy - zw$'ye, $R = k[y, z, w]$ üzerinde $x$'e göre derecesi $1$ olan ve katsayıları $y$ ve $-zw$ olan bir polinom olarak bakın. $f = gh$ ise $x$'e göre derecelerin toplamı $1$'dir, dolayısıyla çarpanlardan biri, diyelim $h$, $R$ içindedir. O zaman $h$, $y$'yi ve $zw$'yi böler; bunların $R$ tek türlü çarpanlama bölgesindeki ortak bölenleri yalnızca tersinir elemanlardır. Demek ki $f$ indirgenemezdir. $k[x, y, z, w]$ halkası A4, @thm:pring-ufd gereğince bir tek türlü çarpanlama bölgesidir, dolayısıyla $f$, A4, @prop:ufd-ufd-irreducible-prime gereğince asaldır. @prop:kpit-principal-prime gereğince $(f)$'nin yüksekliği $1$'dir.
:::

::: solution exr:kpit-nonzerodivisor
1. @thm:lclz-prime-correspondence gereğince $A_{\mathfrak{p}}$'nin asalları, $A$'nın $\mathfrak{p}$'nin içindeki asallarıyla eşleşir ve $\mathfrak{p}$ bunların biriciğidir. Demek ki $\mathfrak{p}A_{\mathfrak{p}}$, $A_{\mathfrak{p}}$'nin biricik asalıdır, dolayısıyla nilradikalidir. $\mathfrak{p}$ içinde $a \neq 0$ olsun. O zaman $a/1$ nilpotenttir, dolayısıyla bir $s \notin \mathfrak{p}$ ve bir $n \ge 1$ için $s a^n = 0$ olur. Böyle bir $s$'nin var olduğu en küçük $n$'yi alın. $b = s a^{n - 1}$ koyun. O zaman $b \neq 0$ olur: $n = 1$ için bu, $s \neq 0$ demektir, $n \ge 2$ için ise $n$'nin seçiminden çıkar. $ab = 0$ olduğundan $a$ elemanı bir sıfır bölendir.
2. $\mathfrak{p}$, $(x)$ üzerinde minimal olsun. O zaman @thm:kpit-principal gereğince $\operatorname{ht}(\mathfrak{p}) \le 1$ olur. $\operatorname{ht}(\mathfrak{p}) = 0$ ise $\mathfrak{p}$, $A$'nın $x$'i içeren bir minimal asalıdır, dolayısıyla $0$ olmayan $x$, 1. madde gereğince bir sıfır bölendir; bu yanlıştır. Demek ki $(x)$ üzerinde minimal olan her asalın yüksekliği $1$'dir. $(x) \neq A$ olduğundan @prop:prsp-minimal-exist gereğince böyle asallar vardır. O hâlde $\operatorname{ht}((x)) = 1$ olur.
:::

::: solution exr:kpit-height-quotient
1. $x = x_1$, $\bar A = A/(x)$ ve $\bar{\mathfrak{p}} = \mathfrak{p}/(x)$ yazın ve $h = \operatorname{ht}(\bar{\mathfrak{p}})$ olsun. @cor:kpit-local-finite gereğince bu sonludur. $\bar A$ Noether halkasında @thm:kpit-converse gereğince, sınıfları üzerinde $\bar{\mathfrak{p}}$'nin minimal bir asal olduğu $y_1, \dots, y_h \in \mathfrak{p}$ vardır. $\mathfrak{q}$, $(x, y_1, \dots, y_h) \subseteq \mathfrak{q} \subseteq \mathfrak{p}$ olan bir asal olsun. O zaman $\mathfrak{q}/(x)$, $\bar A$'nın, $y_i$'lerin sınıflarını içeren ve $\bar{\mathfrak{p}}$'nin içinde olan bir asalıdır, dolayısıyla $\mathfrak{q} = \mathfrak{p}$ olur. Demek ki $\mathfrak{p}$, $h + 1$ eleman üzerinde minimaldir ve @thm:kpit-height gereğince $\operatorname{ht}(\mathfrak{p}) \le h + 1$ olur.
2. $n = 1$ durumu 1. maddedir. $n \ge 2$ için 1. madde $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/(x_1)) + 1$ verir. $A/(x_1)$ Noether halkasında $\mathfrak{p}/(x_1)$ asalı, $x_2, \dots, x_n$'nin sınıflarını içerir. $A/(x_1)$'in bunlara göre bölüm halkası $A/I$'dır ve $\mathfrak{p}$'nin oradaki görüntüsü $\mathfrak{p}/I$'dır. Tümevarım gereğince $\operatorname{ht}(\mathfrak{p}/(x_1)) \le \operatorname{ht}(\mathfrak{p}/I) + n - 1$ olur. Toplamak iddiayı verir. $\mathfrak{p}$, $I$ üzerinde minimal olduğunda sağ taraf $n$'dir ve @thm:kpit-height teoremini yeniden elde ederiz.
:::

::: solution exr:kpit-converse-ideals
$J_0 = (0)$ olmak üzere $J_i = (x_1, \dots, x_i)$ diyelim. $x_1, x_2, \dots$'yi, $J_i$ üzerinde minimal olan her asalın yüksekliği tam olarak $i$ olacak biçimde sırayla seçeriz. $i = 0$ için bunlar $A$'nın, yüksekliği $0$ olan minimal asallarıdır.

$i < n$ olsun ve $J_i$'nin seçilmiş olduğunu varsayalım. @thm:prsp-components gereğince $J_i$ üzerinde minimal olan sonlu sayıda $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ asalı vardır ve her birinin yüksekliği $i < n$'dir. $I \subseteq \mathfrak{q}_j$ ise $\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{q}_j) = i$ olur; bu yanlıştır. @prop:kpit-avoidance gereğince her $\mathfrak{q}_j$'nin dışında kalan bir $x_{i + 1} \in I$ vardır. $\mathfrak{Q}$, $J_{i + 1}$ üzerinde minimal olan bir asal olsun. @prop:prsp-minimal-exist gereğince bir $\mathfrak{q}_j$'yi, $x_{i + 1} \in \mathfrak{Q}$ olduğundan kesin olarak, içerir. $\mathfrak{q}_j$'nin altındaki, uzunluğu $i$ olan bir zincir $\mathfrak{Q}$ ile uzatılır, dolayısıyla $\operatorname{ht}(\mathfrak{Q}) \ge i + 1$ olur. @thm:kpit-height, $\operatorname{ht}(\mathfrak{Q}) \le i + 1$ verir.

$J_i \subseteq I \neq A$ olduğundan $J_i$ üzerinde minimal olan asallar vardır, dolayısıyla her $i \le n$ için $\operatorname{ht}(J_i) = i$ olur.
:::

::: solution exr:kpit-ufd
*Tek türlü çarpanlamadan.* $\mathfrak{p}$, yüksekliği $1$ olan bir asal olsun ve $\mathfrak{p}$ içinde $a \neq 0$ olsun. O zaman $a$ tersinir değildir ve, A4, @prop:ufd-ufd-irreducible-prime gereğince asal olan, indirgenemez elemanların bir çarpımıdır. Bunlardan biri, $\pi$, $\mathfrak{p}$ içindedir. Demek ki $(\pi)$ asal olmak üzere $(0) \subsetneq (\pi) \subseteq \mathfrak{p}$ olur ve $\operatorname{ht}(\mathfrak{p}) = 1$ olması $\mathfrak{p} = (\pi)$ olmasını zorunlu kılar.

*Çarpanlamalar vardır.* Sıfırdan farklı ve tersinir olmayan bir elemanın indirgenemez elemanların bir çarpımı olmadığını varsayalım. $A$ Noether halkası olduğundan böyle $a$'lar için $(a)$ idealleri arasında maksimal bir tane vardır. Bu $a$ indirgenemez değildir, dolayısıyla tersinir olmayan $b$ ve $c$ ile $a = bc$ olur. $(a) = (b)$ ise bir $d$ için $b = ad$ olur ve $a = adc$, $dc = 1$ verir; bu yanlıştır. Demek ki $(a) \subsetneq (b)$ ve benzer biçimde $(a) \subsetneq (c)$ olur. Maksimallik gereğince $b$ ve $c$ indirgenemez elemanların çarpımlarıdır, o zaman $a$ da öyledir; bu bir çelişkidir.

*İndirgenemez elemanlar asaldır.* $a$ indirgenemez olsun. @prop:prsp-minimal-exist gereğince $(a)$ üzerinde minimal olan bir $\mathfrak{p}$ asalı vardır ve @prop:kpit-principal-prime gereğince yüksekliği $1$'dir. Varsayım gereğince $\mathfrak{p} = (\pi)$ olur. O zaman $a = \pi c$ olur ve $a$ indirgenemez, $\pi$ ise tersinir olmadığından $c$ tersinirdir. Demek ki $(a) = (\pi)$ asaldır.

A4, @prop:ufd-prime-criterion gereğince $A$ bir tek türlü çarpanlama bölgesidir.
:::

::: solution exr:kpit-polynomial-bound
1. @thm:lclz-fibre gereğince $A[x]$'in, $A$'nın bir $\mathfrak{p}$ asalının üstündeki asalları, kapsamalarla birlikte, $A[x] \otimes_A k(\mathfrak{p}) \cong k(\mathfrak{p})[x]$'in asallarıyla eşleşir. Bu bir esas ideal bölgesidir ve zincirlerinde en çok iki asal vardır.
2. @thm:kpit-polynomial ispatındaki alt sınır her halka için geçerlidir. $\dim A = r$ sonlu ise $A[x]$'in $m + 1$ asaldan oluşan bir zinciri, $A$'nın en çok $r + 1$ farklı asalına daraltılır, çünkü bunlar bir zincir oluşturur. 1. madde gereğince bunların her biri, zincirin en çok iki asalının daraltılmışıdır. Demek ki $m + 1 \le 2(r + 1)$ ve $m \le 2r + 1$ olur. $\dim A = \infty$ ise gösterilecek bir şey yoktur.
3. Onu yalnızca üst sınır kullanır. Sonlu $d$ yüksekliği için @cor:kpit-local-finite sonucuna ve $A_{\mathfrak{p}}$ yerel Noether halkasında @thm:kpit-converse teoremine ihtiyaç duyar. A4, @thm:noeth-hilbert-basis gereğince Noether halkası olan $A_{\mathfrak{p}}[x]$ içinde @thm:kpit-height teoremine de ihtiyaç duyar.
:::

::: solution exr:kpit-nagata
$i$'inci değişkenler bloğu için $V_i$ yazın, böylece $\mathfrak{p}_i = (V_i)$ olur. Bir polinom, ancak ve ancak terimlerinin her biri $V_i$'nin bir değişkenini içeriyorsa $\mathfrak{p}_i$ içindedir. Demek ki sıfırdan farklı bir $f$, yalnızca $V_i$'nin $f$'nin değişkenleriyle kesiştiği sonlu sayıda $i$ için $\mathfrak{p}_i$ içindedir.

1. $J = 0$ durumu açıktır. $J$ içinde $f \neq 0$ olsun ve $F$, $f \in \mathfrak{p}_i$ olan $i$'lerin sonlu kümesi olsun. Her $i \in F$ için $J \not\subseteq \mathfrak{p}_i$ olduğunu varsayalım ve $h_i \in J \setminus \mathfrak{p}_i$ seçelim. $A'$, $f$'de ve $h_i$'lerde geçen sonlu sayıda değişkenin polinom halkası, $J'$ ise $A'$'nün bu elemanlarla üretilen ideali olsun. Her $g \in J'$, $J$ içindedir, dolayısıyla bir $\mathfrak{p}_i$ içindedir, o zaman da $\mathfrak{p}_i \cap A'$ asalının içindedir. $A'$'nün değişkenleriyle kesişen sonlu sayıda $V_i$ bloğu için bu asal hastır ve sıfırdan farklıdır. Öteki bloklar için $\mathfrak{p}_i \cap A' = 0$'dır ve bu, ötekilerin içindedir. Demek ki $J'$, $A'$'nün asallarının sonlu bir birleşiminin içindedir ve @prop:kpit-avoidance gereğince bunlardan birinin, $\mathfrak{p}_i \cap A'$'nün, içindedir. O zaman $f \in \mathfrak{p}_i$, dolayısıyla $i \in F$ ve $h_i \in \mathfrak{p}_i$ olur; bu bir çelişkidir.
2. @thm:lclz-prime-correspondence gereğince $B = S^{-1}A$'nın asalları, $A$'nın $S$ ile kesişmeyen, yani $\bigcup_i \mathfrak{p}_i$'nin içinde olan asallarından gelir. 1. madde gereğince bunlar, bir $\mathfrak{p}_i$'nin içindeki asallardır. Farklı bloklar, birbirini içermeyen $\mathfrak{p}_i$'ler verir, dolayısıyla $B$'nin maksimal idealleri $\mathfrak{p}_i B$'lerdir. Sıfırdan farklı bir $f/s$, ancak ve ancak $f \in \mathfrak{p}_i$ ise $\mathfrak{p}_i B$ içindedir, dolayısıyla bunların sonlu sayıda olanının içindedir.
3. $B$'yi $\mathfrak{p}_i B$'de yerelleştirmek $A \setminus \mathfrak{p}_i$'yi tersinir yapar, dolayısıyla $B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$ olur. $V_i$'nin dışındaki değişkenlerin sıfırdan farklı polinomları $\mathfrak{p}_i$'nin dışındadır. Önce onları tersinir yapmak $L[V_i]$'yi verir; burada $L$, o değişkenlerin polinom halkasının kesirler cismidir. Demek ki $A_{\mathfrak{p}_i}$, $L[V_i]$'nin $(V_i)$ asalında yerelleştirmesidir. A4, @thm:noeth-hilbert-basis ve @prop:lclz-noetherian gereğince Noether halkasıdır. @prop:lclz-height gereğince boyutu, $(V_i)$'nin $L[V_i]$ içindeki yüksekliğidir. Bu yükseklik $i$'dir. $V_i$'nin ilk $j$ değişkeninin ürettiği ideallerin zincirinin uzunluğu $i$'dir ve @thm:kpit-height yüksekliğin en çok $i$ olduğunu verir.
4. $I_1 \subseteq I_2 \subseteq \dots$, $R$'nin idealleri olsun. Hepsi $0$ ise gösterilecek bir şey yoktur. Aksi hâlde bir $I_N$ içinde $f \neq 0$ seçin ve $\mathfrak{m}_1, \dots, \mathfrak{m}_r$, $f$'yi içeren maksimal idealler olsun. Her $j$ için $(I_n)_{\mathfrak{m}_j}$ zinciri $R_{\mathfrak{m}_j}$ Noether halkasında, diyelim $n_j$'den itibaren, durur. Başka her $\mathfrak{m}$ maksimal idealinde $f$'nin görüntüsü tersinirdir, dolayısıyla $n \ge N$ için $(I_n)_{\mathfrak{m}} = R_{\mathfrak{m}}$ olur. $n_0$, $N, n_1, \dots, n_r$'nin en büyüğü olsun. $n \ge n_0$ için $I_n/I_{n_0}$ modülü her maksimal idealde sıfır olur, dolayısıyla @prop:lclz-exact-local gereğince $0$'dır. Demek ki zincir durur ve $R$ Noether halkasıdır. 2. ve 3. madde gereğince $B$ bu varsayımları sağlar, dolayısıyla Noether halkasıdır. Onun $\mathfrak{p}_i B$ maksimal idealinin yüksekliği, @prop:lclz-height ve 3. madde gereğince $i$'dir, dolayısıyla $\dim B = \infty$ olur.
:::

::: solution exr:kpit-not-noetherian
1. $f \mapsto f(0)$ olan $A \to D$ dönüşümü örtendir, çünkü sabitler olarak $D \subseteq A$'dır. Çekirdeği $\mathfrak{q} = sK[s]$'dir, çünkü sabit terimi olmayan her polinom $A$ içindedir. $D$ bir tamlık bölgesi olduğundan $\mathfrak{q}$ asaldır. $\mathfrak{m}$ ideali, $D/tD \cong k$ üzerine giden dönüşümün çekirdeğidir, dolayısıyla maksimaldir.
2. $t$ elemanı $\mathfrak{m}$ içindedir. $f \in \mathfrak{m}$ ise $f/t \in K[s]$'nin sabit terimi $f(0)/t \in D$'dir, dolayısıyla $f/t \in A$ ve $f \in tA$ olur. Demek ki $\mathfrak{m} = tA$ asaldır ve $(t)$ üzerinde minimaldir. Ayrıca $0 \neq s \in \mathfrak{q}$'dur ve $t \notin \mathfrak{q}$ olduğundan $\mathfrak{q} \subsetneq \mathfrak{m}$ olur. Demek ki $(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$ ve $\operatorname{ht}(\mathfrak{m}) \ge 2$ olur.
3. $A$ halkası Noether halkası değildir. Her $s/t^n$, $A$ içindedir ve $s/t^n = t \cdot s/t^{n + 1}$'dir, dolayısıyla $(s/t^n) \subseteq (s/t^{n + 1})$ olur. $g \in A$ olmak üzere $s/t^{n + 1} = g \cdot s/t^n$ olsaydı $K[s]$ tamlık bölgesinde $g = 1/t$ olurdu, ama $g(0) = 1/t \notin D$'dir. Demek ki $(s) \subsetneq (s/t) \subsetneq (s/t^2) \subsetneq \dots$ zinciri hiçbir zaman durmaz.
:::

::: solution exr:kpit-krull-argument
1. $A/(x)$ halkasının idealleri $A$-alt modülleridir, dolayısıyla $A/(x)$ bir Artin halkasıdır. @thm:nart-akizuki gereğince asalları maksimaldir, dolayısıyla $\mathfrak{m}$, $A$'nın $x$'i içeren biricik asalıdır ve $x \notin \mathfrak{q}$ olur. $J_n = \mathfrak{q}^{(n)} + (x)$ koyun. Bu idealler azalır ve her $A/J_n$, $A/(x)$'in bir bölüm modülüdür. @thm:flen-length-additive gereğince $\ell(A/J_n)$ uzunlukları azalmaz ve en çok $\ell(A/(x))$'tir. Demek ki bir $N$'den itibaren sabittirler ve o zaman, yine @thm:flen-length-additive gereğince $\ell(J_n/J_{n + 1}) = 0$ olur. Demek ki $n \ge N$ için $J_n = J_{n + 1}$ olur.
2. $a \in \mathfrak{q}^{(n)}$ olsun ve $b \in \mathfrak{q}^{(n + 1)}$ olmak üzere $a = b + cx$ yazın. O zaman $cx \in \mathfrak{q}^{(n)}$ olur. Bu ideal, hiçbir zincir koşulu gerektirmeyen @prop:pdec-symbolic gereğince $\mathfrak{q}$-primerdir ve $x \notin \mathfrak{q}$'dur, dolayısıyla $c \in \mathfrak{q}^{(n)}$ olur. O hâlde $M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$, $M = xM \subseteq \mathfrak{m}M$ koşulunu sağlar. $M$ sonlu üreteçlidir, dolayısıyla Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $M = 0$ olur.
3. Böyle bir $n$ alın ve $\mathfrak{n} = \mathfrak{q}A_{\mathfrak{q}}$ koyun. Sembolik kuvvetin tanımı ve @lem:lclz-ideals gereğince $\mathfrak{q}^{(n)}A_{\mathfrak{q}} = \mathfrak{n}^n$ olur; $n + 1$ için de aynısı geçerlidir. Demek ki $\mathfrak{n}^n$ sonlu üreteçlidir ve $\mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n$'ye eşittir. $A_{\mathfrak{q}}$ yerel halkasında Nakayama lemması $\mathfrak{n}^n = 0$ verir. O hâlde $\mathfrak{n}$, $A_{\mathfrak{q}}$'nun biricik asalıdır ve $\operatorname{ht}(\mathfrak{q}) = 0$ olur.
4. Bir Noether halkasında, @thm:kpit-principal ispatındaki gibi $\mathfrak{p}$'de yerelleştirin. Her ideal sonlu üreteçlidir ve metindeki gibi $A/(x)$'in uzunluğu sonludur. Demek ki kesin olarak $\mathfrak{p}$'nin altındaki her asalın yüksekliği $0$'dır ve $\operatorname{ht}(\mathfrak{p}) \le 1$ olur. Örnekte $A_{\mathfrak{m}}/(t) \cong A/\mathfrak{m} = k$'nin uzunluğu, @exr:kpit-not-noetherian alıştırmasının 2. maddesi gereğince $1$'dir. $\mathfrak{q}A_{\mathfrak{m}}$ asalı kesin olarak $\mathfrak{m}A_{\mathfrak{m}}$'nin içindedir ve $s \neq 0$ içerir, dolayısıyla $A_{\mathfrak{m}}$ tamlık bölgesindeki yüksekliği en az $1$'dir. 3. madde gereğince sembolik kuvvetlerinden yalnızca sonlu sayıda olanı sonlu üreteçlidir.
:::

::: solution exr:kpit-compute
$(xy, xz)$ için program $\{x\}$ ve $\{y, z\}$ kümelerini listeler, dolayısıyla minimal asallar $(x)$ ve $(y, z)$, yükseklik ise $1$'dir. Sıfır kümesi, $x = 0$ düzlemi ile $x$-ekseninin birleşimidir. $(xy, yz, xz)$ için $\{x, y\}$, $\{x, z\}$ ve $\{y, z\}$'yi listeler, dolayısıyla yükseklik $2$'dir. Sıfır kümesi üç koordinat ekseninin birleşimidir. Satırları $(x, y, z, w)$ ve $(y, z, w, v)$ olan matrisin $\binom{4}{2} = 6$ minörü vardır:
$$ xz - y^2 , \quad xw - yz , \quad xv - yw , \quad yw - z^2 , \quad yv - zw , \quad zv - w^2 . $$
Minörler, dört boyutlu projektif uzaydaki $(s^4 : s^3 t : s^2 t^2 : s t^3 : t^4)$ rasyonel normal eğrisi üzerindeki koni üzerinde sıfır olur. Tam olarak bu koniyi belirledikleri burada ispatsız ifade edilmiştir.
:::

::: solution exr:kpit-lean
`Ideal.span {x}` ideali esas idealdir ve Mathlib bu örneği (instance) bulur. `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes` teoremi @thm:kpit-principal teoremidir.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 :=
  Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes _ p hp
```
:::
