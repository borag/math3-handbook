---
title: "Tanım"
source: content/F8-model-theory/13-o-minimality/02-omin-definition.md
source_hash: "05f1d56e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $\mathfrak{M}$, evreni $M$ olan bir yapıdır. Dili $<$ sembolünü içerir ve $<$, $M$ üzerinde uç noktasız yoğun doğrusal bir sıralamadır (@def:dfn-dlo). Yapının başka bağıntıları ve fonksiyonları da olabilir. Tanımlanabilir sözcüğü her zaman, $\mathfrak{M}$ içinde $M$'den parametrelerle tanımlanabilir demektir. $X \subseteq M^n$ olmak üzere bir $f \colon X \to M^k$ fonksiyonu, grafiği $M^{n+k}$'nin tanımlanabilir bir alt kümesiyse tanımlanabilirdir.

Doğruya iki uç ekler ve $M_\infty = M \cup \{-\infty, \infty\}$ yazarız. Bir *aralık*, $M_\infty$ içinde $a < b$ olmak üzere bir $(a, b) = \{x \in M : a < x < b\}$ kümesidir. Demek ki aralıklar açıktır ve hiçbir zaman boş değildir; $M = (-\infty, \infty)$ da bir aralıktır. $M^n$ içindeki bir *kutu*, $n$ aralığın çarpımıdır. Kutular $M^n$ üzerinde bir topolojinin tabanıdır. Açık, kapalı, kapanış ve sürekli gibi sözcükler ona göredir. Gerçek sayılar için bu, bilinen topolojidir.

::: definition def:omin-structure (O-minimal yapı)
$M$'nin tanımlanabilir her alt kümesi noktaların ve aralıkların sonlu bir birleşimiyse $\mathfrak{M}$ yapısına **o-minimal yapı** (o-minimal structure) denir.
:::

Noktalar ve aralıklar her sıralı yapıda tanımlanabilirdir. Demek ki o-minimal bir yapıda doğrunun tanımlanabilir alt kümeleri olabildiğince azdır; o harfi de “order” (sıralama) sözcüğünden gelir. Tanım bir yapıdan söz eder, onun teorisinden değil. Özelliğin, aynı cümlelere sahip bütün yapılara geçtiği bir teoremdir (@cor:omin-elementary) ve ondan önceki hiçbir ispat bunu kullanmaz. @fig:omin-definition hangi kümelere izin verildiğini gösterir.

::: figure fig:omin-definition {fig=f8-omin-definition width=0.85}
Bir doğrunun dört alt kümesi. İlk üçü noktaların ve aralıkların sonlu birleşimleridir. Sonuncusunun bir yerin yakınında birbirinden ayrı sonsuz sayıda noktası vardır ve ona izin verilmez. Resim bu noktaların çoğunu göstermez.
:::

::: example ex:omin-examples (O-minimal olan yapılar)

1. Uç noktasız yoğun her doğrusal sıralama o-minimaldir. Niceleyici eleme gereğince (@thm:dfn-dlo-qe) $M$'nin tanımlanabilir bir alt kümesi $\{x : x < c\}$, $\{x : x = c\}$ ve $\{x : c < x\}$ kümelerinin bir Boole birleşimidir. $(\mathbb{Q}, <)$ için bu, @prop:dfn-dlo-definable önermesidir.
2. @cor:qelm-doag-line gereğince her sıralı bölünebilir değişmeli grup o-minimaldir. $\mathbb{Q}$ üzerinde sıralı bir vektör uzayı böyle bir gruptur. $v \mapsto \frac{m}{n} v$ dönüşümü grupta zaten tanımlanabilirdir, çünkü $w = \frac{m}{n} v$, $nw = mv$ demektir. Demek ki bu dönüşümler tanımlanabilir yeni bir küme eklemez.
3. @cor:rcfm-line gereğince her gerçek kapalı cisim, sıralamasıyla birlikte, o-minimaldir.
:::

::: example ex:omin-not (O-minimal olmayan yapılar)

1. Sıralı $\mathbb{Q}$ cismi o-minimal değildir. Pozitif karelerin kümesinin üst sınırı yoktur. $0 < a < b$ rasyonel ise $a < 2r^2 < b$ olan bir $r$ rasyonel sayısı vardır ve $2r^2$ bir kare değildir. Demek ki küme sonsuzdur ve hiçbir aralık içermez.
2. $\mathbb{Z}$ alt kümesi için bir adı da olan $(\mathbb{R}, <)$ sıralaması o-minimal değildir, çünkü $\mathbb{Z}$ sonsuzdur ve hiçbir aralık içermez. $\sin$ fonksiyonlu $\mathbb{R}$ cismi, sinüsün sıfırları nedeniyle o-minimal değildir.
:::

## Koşulun doğru üzerinde verdikleri

::: lemma lem:omin-germs (Bir noktanın yakınında)
$\mathfrak{M}$ o-minimal ve $A \subseteq M$ tanımlanabilir olsun.

1. $A$ sonsuz ise bir aralık içerir.
2. Her $p \in M \cup \{-\infty\}$ için $M$ içinde, $(p, q) \subseteq A$ ya da $(p, q) \cap A = \emptyset$ olacak biçimde bir $q > p$ vardır. Her $p \in M \cup \{\infty\}$ için $M$ içinde, $(q, p) \subseteq A$ ya da $(q, p) \cap A = \emptyset$ olacak biçimde bir $q < p$ vardır.
:::

::: proof
$A$'yı noktaların ve aralıkların sonlu bir birleşimi olarak yazın. Birleşimde hiç aralık yoksa $A$ sonludur. Bu 1'i ispatlar. 2 için $F$, birleşimdeki noktalardan ve aralıkların $M$ içindeki uçlarından oluşan sonlu küme olsun. $M$ içinde, $F$'nin hiçbir elemanı $(p, q)$ içinde olmayacak biçimde bir $q > p$ seçin. O zaman birleşimin her aralığı $(p, q)$'yu ya içerir ya da onunla kesişmez. Öbür taraf aynıdır.
:::

2\. maddeyi sık sık bir bölüntü için kullanırız. Bir $(p, r)$ aralığı sonlu sayıda tanımlanabilir kümenin birleşimiyse bunlardan en az biri bir $(p, q)$ aralığını içerir. Bir özellik bir $(p, q)$ üzerinde geçerliyse *$p$'nin sağ yakınındaki bütün $x$'ler için* geçerlidir deriz.

Gerçek sayılardan farklı olarak $M$'nin, üst sınırı olan ama en küçük üst sınırı olmayan alt kümeleri bulunabilir. $(\mathbb{Q}, <)$ içinde $x < \sqrt{2}$ olan bütün $x$'lerin kümesi böyledir. Ama böyle bir küme tanımlanabilir değildir. Tanımlanabilir kümeler için [[supremum|en küçük üst sınır]] vardır ve onunla birlikte, sürekli fonksiyonlar hakkındaki bilinen teoremler de, burada yeterli olan zayıf bir biçimde gelir.

::: definition def:omin-connected (Tanımlanabilir anlamda bağlantılı küme)
Tanımlanabilir bir $X \subseteq M^n$ kümesi, ikisi de $X$ içinde açık olan, ayrık ve boş olmayan iki tanımlanabilir alt kümenin birleşimi değilse $X$'e **tanımlanabilir anlamda bağlantılı küme** (definably connected set) denir.
:::

Başka bir deyişle $X$'in, $X$ içinde açık ve kapalı olan tanımlanabilir bir alt kümesi $\emptyset$ ya da $X$'tir. Boş küme tanımlanabilir anlamda bağlantılıdır.

::: proposition prop:omin-supremum (En küçük üst sınırlar ve ara değerler)
$\mathfrak{M}$ o-minimal olsun.

1. $M$'nin üst sınırı olan, boş olmayan tanımlanabilir bir alt kümesinin $M$ içinde bir en küçük üst sınırı vardır. Alt sınırı olanın $M$ içinde bir en büyük alt sınırı vardır.
2. Her aralık tanımlanabilir anlamda bağlantılıdır.
3. $f \colon I \to M$ bir $I$ aralığı üzerinde tanımlanabilir ve sürekli olsun. $I$ içinde $a < b$ ise ve $d$, $f(a)$ ile $f(b)$ arasındaysa en az bir $c \in [a, b]$ için $f(c) = d$ olur.
:::

::: proof
1. Noktaların ve aralıkların, üst sınırı olan sonlu bir birleşiminin en büyük bir noktası ya da en büyük bir sağ ucu vardır. Bu, en küçük üst sınırdır. Öbür durum aynıdır.

2. $U$ ile $V$ tanımlanabilir, ayrık, boş olmayan ve $I$ içinde açık kümeler olmak üzere $I = U \cup V$ olsun. $u \in U$ ve $v \in V$ seçin. $u < v$ olduğunu varsayabiliriz. $s$, $U \cap [u, v]$'nin en küçük üst sınırı olsun. $[u, v] \subseteq I$ içindedir. $s \in U$ ise $s < v$'dir ve $U$, $q < v$ olan bir $(s, q)$ içerir; bu, $s$'nin seçimiyle çelişir. $s \in V$ ise $s > u$'dur ve $V$, $q > u$ olan bir $(q, s)$ içerir, dolayısıyla $q$ da bir üst sınırdır; bu bir çelişkidir.

3. $f$'nin $[a, b]$'nin hiçbir noktasında $d$ değerini almadığını varsayalım. O zaman $\{x \in (a, b) : f(x) < d\}$ ve $\{x \in (a, b) : f(x) > d\}$ kümeleri tanımlanabilir, açık ve ayrıktır ve birleşimleri $(a, b)$'dir. $a$'daki ve $b$'deki süreklilik gereğince ikisi de boş değildir; bu, 2 ile çelişir.
:::

::: lemma lem:omin-connected (Tanımlanabilir anlamda bağlantılı kümeler için kurallar)
$\mathfrak{M}$ yukarıdaki gibi herhangi bir yapı ve $X, Y \subseteq M^n$ tanımlanabilir anlamda bağlantılı olsun.

1. $f \colon X \to M^k$ tanımlanabilir ve sürekliyse $f(X)$ tanımlanabilir anlamda bağlantılıdır.
2. $X \cap Y \neq \emptyset$ ise $X \cup Y$ tanımlanabilir anlamda bağlantılıdır.
3. $X \neq \emptyset$ ise ve $a$, $X$'in kapanışındaysa $X \cup \{a\}$ tanımlanabilir anlamda bağlantılıdır.
4. $\mathfrak{M}$ o-minimal ise ve $f \colon X \to M$ tanımlanabilir, sürekli ve $d$ değerini almayan bir fonksiyonsa $X$ üzerinde $f < d$ ya da $X$ üzerinde $f > d$'dir.
:::

::: proof
1. $U$, $f(X)$ içinde tanımlanabilir, açık ve kapalıysa $f^{-1}(U)$ da $X$ içinde bu özellikleri taşır. 2. $U$, $X \cup Y$ içinde tanımlanabilir, açık ve kapalı olsun. O zaman $U \cap X$, $\emptyset$ ya da $X$'tir ve $U \cap Y$, $\emptyset$ ya da $Y$'dir. Ortak nokta ikisini de aynı biçimde belirler. 3. $U$, $X \cup \{a\}$ içinde açık, kapalı ve tanımlanabilir olsun. O zaman $U \cap X$, $\emptyset$ ya da $X$'tir. $X$ ise $U$ kapalı olduğundan $a \in U$'dur. $\emptyset$ ise bunu $U$'nun tümleyeni için kullanın. 4. $\{x \in X : f(x) < d\}$ ve $\{x \in X : f(x) > d\}$ kümeleri tanımlanabilir, $X$ içinde açık ve ayrıktır ve $X$ bunların birleşimidir. Demek ki bunlardan biri boştur.
:::

Tanımlanabilir anlamda bağlantılı olmak, bağlantılı olmaktan zayıftır. $(\mathbb{Q}, <)$ doğrusu tanımlanabilir anlamda bağlantılıdır, ama $x < \sqrt{2}$ olan bütün $x$'lerin kümesi ile tümleyeni onun bağlantılı olmadığını gösterir.

## Sıralı gruplar ve sıralı cisimler

Sıralı bir grup, $a < b$ olduğunda bütün $c$'ler için $ca < cb$ ve $ac < bc$ olan bir doğrusal sıralaması bulunan bir gruptur. Değişme özelliği varsayılmaz.

::: theorem thm:omin-groups-fields (O-minimal gruplar ve cisimler)
$\mathfrak{M}$ o-minimal olsun.

1. Tanımlanabilir bir işlem $(M, <)$'yi sıralı bir grup yapıyorsa grup değişmeli ve bölünebilirdir.
2. Tanımlanabilir iki işlem $(M, <)$'yi sıralı bir cisim yapıyorsa cisim gerçek kapalıdır.
:::

::: proof
1. Grubu, birim elemanı $e$ olan bir çarpım olarak yazın. Önce tanımlanabilir bir $H$ alt grubunun $\{e\}$ ya da $M$ olduğunu gösteririz.

$b \in H$ olmak üzere $e < a < b$ olsun. $a \in H$ olduğunu öne sürüyoruz. Öyle olmadığını varsayalım. $n \geq 0$ için sıralamanın değişmezliği $b^n < b^n a < b^{n+1}$ verir. Burada $b^n \in H$ ve $b^n a \notin H$'dir. Demek ki doğru boyunca $H$ ile tümleyeni arasında sonsuz sayıda geçiş vardır ve $H$, noktaların ve aralıkların sonlu bir birleşimi değildir. Bu bir çelişkidir.

$H \neq \{e\}$ ve $H \neq M$ olduğunu varsayalım. Tersleri kullanarak $h > e$ olan bir $h \in H$ ve $a > e$ olan bir $a \notin H$ buluruz. İddia gereğince $H$'nin hiçbir elemanı $a$'nın üstünde değildir. Demek ki $H$'nin $M$ içinde bir $s$ en küçük üst sınırı vardır. $s h^{-1} < s$ olduğundan $s h^{-1} < h'$ olan bir $h' \in H$ vardır. O zaman $s < h' h$ ve $h' h \in H$ olur; bu bir çelişkidir.

$g \neq e$ olsun. $g$'nin [[centralizer|merkezleyeni]] (@def:act-centralizer) tanımlanabilir bir alt gruptur ve $g$'yi içerir. Demek ki $M$'dir. Böylece grup değişmelidir. O zaman $n \geq 1$ için $\{x^n : x \in M\}$ kümesi tanımlanabilir bir alt gruptur. $g > e$ olan bir $g$ için $g^n$'yi içerir ve $g^n > e$'dir. Demek ki $M$'dir ve her elemanın bir $n$. dereceden kökü vardır.

2. Sıralı bir cisimde toplama ve çarpma, sıralama topolojisi için süreklidir. İspat, $\mathbb{R}$ için olan ispattır. Demek ki katsayıları $M$ içinde olan her $p$ polinomu tanımlanabilir, sürekli bir $M \to M$ fonksiyonu verir. @prop:omin-supremum önermesinin 3. maddesi gereğince bu fonksiyon ara değer özelliğini taşır. @thm:rcfm-equivalents teoremindeki 1. ve 4. koşulların denkliği gereğince cisim gerçek kapalıdır.
:::

@ex:omin-examples ile birlikte iki kesin betimleme elde ederiz. Başka yapısı olmayan ve birden çok elemanı olan sıralı bir grup, ancak ve ancak değişmeli ve bölünebilir ise o-minimaldir. Sıralı bir cisim, ancak ve ancak gerçek kapalı ise o-minimaldir. $0$'dan farklı bir sıralı bölünebilir değişmeli grup yoğundur, çünkü $a < b$ için $a < \frac{a + b}{2} < b$ olur.

::: pitfall
Koşul $M$'nin alt kümeleri hakkındadır, $M^2$'nin alt kümeleri hakkında değil. $\{(x, y) : x < y\}$ kümesi her sıralı yapıda tanımlanabilirdir ve noktaların ve kutuların sonlu bir birleşimi değildir. $2$ boyutunda kutular yetmez ve Kısım 13.5 uygun parçaları bulur.
:::

::: check chk:omin-definition

1. Tanım neden yalnızca aralıklar değil de noktalar ve aralıklar ister?
2. $\mathfrak{M}$ o-minimal ve $f \colon M \to M$ tanımlanabilir olsun. $f$'nin sıfırlarının kümesinde, sıfırlardan oluşan bir aralığın içinde bulunmayan yalnızca sonlu sayıda nokta olduğunu gösterin.
3. Sıralı $\mathbb{Q}(\sqrt{2}) \subseteq \mathbb{R}$ cismi o-minimal midir?
:::
