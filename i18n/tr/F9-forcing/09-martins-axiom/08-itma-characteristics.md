---
title: Başka büyüklükler ve daha güçlü aksiyomlar
source: content/F9-forcing/09-martins-axiom/08-itma-characteristics.md
source_hash: "c6244da6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayılarla ilgili birçok soru, belli bir özelliği olan bir gerçek sayı kümesinin en küçük büyüklüğünü sorar. Cevap, en çok $2^{\aleph_0}$ olan sayılamaz bir kardinaldir. Böyle dört sayıya, sonra da $\mathrm{MA}(\aleph_1)$'den daha güçlü iki aksiyoma bakacağız.

## Dört kardinal

$f, g \in \omega^\omega$ için, sonlu sayıda $n$ dışında bütün $n$'ler için $f(n) \le g(n)$ ise $f \le^* g$ yazarız. $A, B \subseteq \omega$ için, $A \setminus B$ sonlu ise $A \subseteq^* B$ yazarız. Her iki bağıntı da geçişkendir.

::: definition def:itma-characteristics (Dört karakteristik)
1. $F \subseteq \omega^\omega$ kümesi verilsin. Bütün $f \in F$ için $f \le^* g$ olacak şekilde bir $g \in \omega^\omega$ varsa $F$'ye *sınırlı* denir. Sınırlı olmayan bir $F \subseteq \omega^\omega$ kümesinin en küçük büyüklüğü olan $\mathfrak{b}$ sayısına **sınırlama sayısı** (bounding number) denir.
2. $F \subseteq \omega^\omega$ kümesi verilsin. Her $g \in \omega^\omega$ için $g \le^* f$ olan bir $f \in F$ varsa $F$'ye *baskın* denir. Baskın bir kümenin en küçük büyüklüğü olan $\mathfrak{d}$ sayısına **baskınlık sayısı** (dominating number) denir.
3. $\omega$'nın alt kümelerinden oluşan bir $\mathcal{F}$ ailesinin sonlu sayıda üyesinin her kesişimi sonsuzsa, ailenin *güçlü sonlu kesişim özelliği* vardır. $\mathcal{F}$'nin bir *sözde kesişimi*, her $B \in \mathcal{F}$ için $A \subseteq^* B$ olan sonsuz bir $A \subseteq \omega$ kümesidir. *Sözde kesişim sayısı* $\mathfrak{p}$, güçlü sonlu kesişim özelliği olan ve sözde kesişimi olmayan bir ailenin en küçük büyüklüğüdür.
4. Bir *kule*, $\omega$'nın sonsuz alt kümelerinden oluşan, $\alpha < \beta < \lambda$ için $A_\beta \subseteq^* A_\alpha$ olan ve sözde kesişimi olmayan bir $(A_\alpha)_{\alpha < \lambda}$ dizisidir. *Kule sayısı* $\mathfrak{t}$, bir kulenin en küçük $\lambda$ uzunluğudur. Bu sayı bir kardinaldir, çünkü bir kulenin kofinal bir parçası da bir kuledir.

Bu türden bir kardinale **sürekliliğin kardinal karakteristiği** (cardinal characteristic of the continuum) denir: gerçek sayılardan ya da gerçek sayı kümelerinden oluşan ve hiçbir sayılabilir ailede bulunmayan belli bir özelliği olan bir ailenin en küçük büyüklüğü.
:::

::: theorem thm:itma-inequalities (Dört kardinalin sırası)
$$ \aleph_1 \le \mathfrak{p} \le \mathfrak{t} \le \mathfrak{b} \le \mathfrak{d} \le 2^{\aleph_0} . $$ {#eq:itma-inequalities}
:::

::: proof
*$\aleph_1 \le \mathfrak{p}$.* $B_0, B_1, \dots$ güçlü sonlu kesişim özelliği olan bir küme dizisi olsun. $k_n \in B_0 \cap \dots \cap B_n$ olacak şekilde $k_0 < k_1 < \dots$ seçin. O hâlde $\{k_n : n \in \omega\}$ bir sözde kesişimdir, çünkü bütün $n \ge m$ için $k_n \in B_m$ olur.

*$\mathfrak{p} \le \mathfrak{t}$.* $(A_\alpha)_{\alpha < \mathfrak{t}}$ bir kule olsun. $\alpha_1 < \dots < \alpha_m$ olsun. O hâlde $A_{\alpha_m}$ sonsuzdur ve sonlu bir küme farkıyla her $A_{\alpha_i}$'nin içindedir. Demek ki $A_{\alpha_i}$'lerin kesişimi sonsuzdur. $\{A_\alpha : \alpha < \mathfrak{t}\}$ ailesinin güçlü sonlu kesişim özelliği vardır, sözde kesişimi ise yoktur. Öyleyse bu ailenin en az $\mathfrak{p}$ üyesi vardır.

*$\mathfrak{t} \le \mathfrak{b}$.* Bu kısım bir kulenin var olduğunu da gösterir. $\{f_\alpha : \alpha < \mathfrak{b}\}$ sınırlı olmayan bir küme olsun. Her $f_\alpha$'nın yerine daha büyük bir fonksiyon koyabiliriz, bu yüzden her $f_\alpha$'nın kesin artan olduğunu varsayabiliriz. $\alpha \le \mathfrak{b}$ için, $\alpha < \beta$ olduğunda $A_\beta \subseteq^* A_\alpha$ olacak şekilde, sonsuz $A_\alpha \subseteq \omega$ kümelerini özyinelemeyle seçmeye çalışırız. $A_0 = \omega$ olsun. $A_\alpha$ verildiğinde, sonsuz bir $A_{\alpha + 1} \subseteq A_\alpha$ kümesini şu koşulla seçin:
$$ f_\alpha(a) < a' \quad \text{bütün ardışık eleman çiftleri için: } a < a' \text{, küme: } A_{\alpha + 1} . $$ {#eq:itma-gaps}
Bu mümkündür: $a$'dan sonra $A_\alpha$'nın, $a$'dan ve $f_\alpha(a)$'dan büyük bir elemanını alın. Limit bir $\alpha$ için, eğer varsa, $A_\alpha$ kümesi $\{A_\beta : \beta < \alpha\}$ ailesinin bir sözde kesişimi olsun. Eğer yoksa, $(A_\beta)_{\beta < \alpha}$ uzunluğu $\alpha \le \mathfrak{b}$ olan bir kuledir ve ispat biter.

Özyinelemenin hiç durmadığını varsayalım. $A = A_{\mathfrak{b}}$ olsun ve $g(n)$, $A$'nın $n$'den büyük ikinci elemanı olsun. $\alpha < \mathfrak{b}$ olsun. $A \subseteq^* A_{\alpha + 1}$ olduğundan, bütün büyük $n$'ler için $A$'nın $n$'den büyük elemanları $A_{\alpha + 1}$'dedir. Bunların ilk ikisi $a < g(n)$ olsun ve $a'$, $A_{\alpha + 1}$'in $a$'dan sonraki elemanı olsun. O hâlde şu elde edilir:
$$ f_\alpha(n) \le f_\alpha(a) < a' \le g(n) . $$
Demek ki bütün $\alpha < \mathfrak{b}$ için $f_\alpha \le^* g$ olur. Ama $f_\alpha$'ların kümesi sınırlı değildir. Bu bir çelişkidir.

*$\mathfrak{b} \le \mathfrak{d}$.* Baskın bir $F$ kümesi sınırlı değildir. Çünkü bütün $f \in F$ için $f \le^* g$ olduğunu varsayalım. En az bir $f \in F$ için $g + 1 \le^* f$ olur. Demek ki en az bir $n$ için $g(n) + 1 \le f(n) \le g(n)$ olur ve bu yanlıştır.

*$\mathfrak{d} \le 2^{\aleph_0}$.* $\omega^\omega$ kümesi baskındır.
:::

@fig:itma-inequalities bu sırayı gösteriyor. CH altında beş $\le$ işaretinin hepsi eşitliktir. MA altında son dördü eşitliktir.

::: proposition prop:itma-ma-characteristics (MA altında dört kardinal)
$\mathrm{MA}(\kappa)$, $\kappa < \mathfrak{p}$ olmasını gerektirir. Demek ki $\mathrm{MA}$ altında $\mathfrak{p} = \mathfrak{t} = \mathfrak{b} = \mathfrak{d} = 2^{\aleph_0}$ olur.
:::

::: proof
$\mathcal{F}$, güçlü sonlu kesişim özelliği olan, en çok $\kappa$ kümeden oluşan bir aile olsun. Bir koşul, sonlu bir $s \subseteq \omega$ kümesi ile sonlu bir $E \subseteq \mathcal{F}$ kümesinden oluşan bir $(s, E)$ ikilisidir. $s \subseteq s'$, $E \subseteq E'$ ve her $B \in E$ için $s' \setminus s \subseteq B$ ise $(s', E') \le (s, E)$ olsun. Aynı $s$'ye sahip koşullar bağdaşır, bu yüzden kısmi sıralı küme ccc'yi sağlar. $B \in \mathcal{F}$ için, $B \in E$ olan koşulların kümesi yoğundur. $n \in \omega$ için, $s$'nin en az $n$ elemanının olduğu koşulların kümesi yoğundur, çünkü $E$'nin üyelerinin kesişimi sonsuzdur. Bu kümelerle kesişen bir filtre sonsuz bir $A$ kümesi verir: bütün $s$'lerin birleşimi. $(s, E)$ filtrede ise ve $B \in E$ ise $A \setminus s \subseteq B$ olur. Demek ki $A$, $\mathcal{F}$'nin bir sözde kesişimidir.
:::

::: figure fig:itma-inequalities {fig=f9-itma-inequalities width=0.95}
Kardinallerin sırası. Bir ok $\le$ anlamına gelir. $\mathfrak{p}$ ile $\mathfrak{t}$ arasındaki işaret Malliaris ve Shelah'ın bir teoremini gösterir: ikisi eşittir.
:::

## Üç model

Cohen modeli için bir olguya daha ihtiyacımız var.

::: proposition prop:itma-suslin-stays (Ayakta kalan bir Suslin ağacı)
$T \in M$, $M$'de normal bir Suslin ağacı olsun ve $\mathbb{P} \in M$, $M$'de Knaster özelliğine sahip olsun. $G$, $M$ üzerinde $\mathbb{P}$ için jenerik ise $T$, $M[G]$'de bir Suslin ağacıdır.
:::

::: proof
Kısmi sıralı küme ccc'yi sağlar, bu yüzden $\omega_1$ her iki modelde aynıdır ve $T$'nin yüksekliği hâlâ $\omega_1$'dir. @lem:gchl-chain-antichain gereğince, $T$'nin $M[G]$'de sayılamaz bir antizincirinin olmadığını göstermek yeter. Böyle bir antizincirinin olduğunu varsayalım. O hâlde bir $\tau$ adı ve $\tau$'nun $\omega_1$'den $T$'nin bir antizinciri üzerine birebir ve örten bir fonksiyon olmasını zorlayan bir $p \in G$ vardır. $M$'de her $\alpha < \omega_1$ için, $p_\alpha \Vdash \tau(\check{\alpha}) = \check{t}_\alpha$ olacak şekilde bir $p_\alpha \le p$ koşulu ve bir $t_\alpha$ düğümü seçin. Knaster özelliği gereğince $M$'de öyle bir sayılamaz $K \subseteq \omega_1$ vardır ki $\alpha \in K$ olan $p_\alpha$'lar ikişer ikişer bağdaşır. $K$'deki $\alpha \ne \beta$ için, $p_\alpha$ ile $p_\beta$'nın ortak bir genişlemesi, $t_\alpha$ ile $t_\beta$'nın bir antizincirin iki farklı düğümü olmasını zorlar. Demek ki bunlar karşılaştırılamaz. Dolayısıyla $\{t_\alpha : \alpha \in K\}$, $M$'de sayılamaz bir antizincirdir. Bu, $T$'nin seçimiyle çelişir.
:::

::: example ex:itma-models (Bir model tablosu)
$M$, ZFC ve $\mathbf{V} = \mathbf{L}$'nin sayılabilir geçişken bir modeli olsun. Tablonun ilk satırı $M$ hakkındadır. İkinci satır, $\operatorname{Fn}(\omega_2 \times \omega, 2)^M$ üzerinde jenerik bir $G$ için $M[G]$ hakkındadır. Üçüncü satır, $\kappa = \omega_2^M$ için @thm:itma-solovay-tennenbaum ile verilen model hakkındadır.

| Model | $2^{\aleph_0}$ | CH | ◊ | SH | $2^{\aleph_1}$ | $\mathfrak{b}$ |
|---|---|---|---|---|---|---|
| $\mathbf{V} = \mathbf{L}$ | $\aleph_1$ | doğru | doğru | yanlış | $\aleph_2$ | $\aleph_1$ |
| Cohen modeli | $\aleph_2$ | yanlış | yanlış | yanlış | $\aleph_2$ | $\aleph_1$ |
| $\mathrm{MA}$ ve $2^{\aleph_0} = \aleph_2$ | $\aleph_2$ | yanlış | yanlış | doğru | $\aleph_2$ | $\aleph_2$ |

*İlk satır.* GCH ve ◊ doğrudur (@thm:gchl-gch, @thm:gchl-diamond) ve bir Suslin doğrusu vardır (@cor:gchl-suslin-in-l). CH altında $\mathfrak{b} = \aleph_1$ olur.

*İkinci satır.* @thm:cnch-continuum gereğince $2^{\aleph_0} = \aleph_2$ olur. ◊, CH'yi gerektirdiğinden (@prop:gchl-diamond-ch) ◊ yanlıştır. Kısmi sıralı kümenin Knaster özelliği vardır (@prop:pcar-knaster) ve $M$'nin normal bir Suslin ağacı vardır. Demek ki @prop:itma-suslin-stays gereğince SH yanlıştır. @prop:pcar-power-bound gereğince $2^{\aleph_1}$, en çok $M$'nin $\aleph_2^{\aleph_1}$ kardinalidir ve bu da $\aleph_2$'dir. $\mathfrak{b}$ için jenerik fonksiyonun ilk $\omega_1$ satırına, yani $g_\alpha$ satırlarına bakın (@lem:cnch-rows) ve $f_\alpha(n)$, $g_\alpha$ satırındaki $n$'inci 1'in yeri olsun. Bu $f_\alpha$'ların kümesinin sınırlı olmadığını iddia ediyoruz.

$h \in \omega^\omega$, $M[G]$'de olsun. $\omega \times \omega$'nın bir alt kümesi olarak $h$ için bir güzel ad, sayılabilir sayıda koşul kullanır. Demek ki bu ad sayılabilir sayıda satırdan söz eder ve en az bir $\alpha < \omega_1$ bunların arasında değildir. $G'$, $G$'nin öbür satırlar üzerindeki parçası olsun. @thm:pcar-product gereğince $h$, $M[G']$'dedir ve bu model üzerinde $g_\alpha$, $\operatorname{Fn}(\omega, 2)$ üzerindeki jenerik bir filtreyle verilir. Her $m$ için, $f_\alpha(n) > h(n)$ olan bir $n \ge m$ bulunması yoğundur. Bir koşulu, en az $m$ tane 1 içeren sonlu bir diziye genişletin. Bir sonraki 1'in numarası $n$ olsun ve ondan önce $h(n)$'den çok sayıda sıfır yazın. Demek ki $f_\alpha \le^* h$ yanlıştır.

*Üçüncü satır.* @thm:itma-suslin gereğince SH doğrudur, @thm:itma-almost-disjoint gereğince $2^{\aleph_1} = 2^{\aleph_0}$ olur ve @prop:itma-ma-characteristics gereğince $\mathfrak{b} = 2^{\aleph_0}$ olur.
:::

## İspatsız verdiğimiz teoremler

$\mathfrak{p}$, Martin aksiyomuna ne kadar yakındır? Bir kısmi sıralı küme, aynı $S_n$'nin sonlu sayıdaki herhangi koşullarının ortak bir genişlemesi olacak şekilde sayılabilir sayıda $S_n$ kümesinin birleşimi ise ona *$\sigma$-merkezli* denir. @thm:itma-almost-disjoint ve @prop:itma-ma-characteristics içindeki kısmi sıralı kümeler bu türdendir. Bell her sonsuz $\kappa$ kardinali için şunu ispatladı: $\kappa < \mathfrak{p}$, $\sigma$-merkezli kısmi sıralı kümeler için $\mathrm{MA}(\kappa)$'ya denktir [@bell1981].

$\mathfrak{p} < \mathfrak{t}$ olmasının mümkün olup olmadığı altmış yıldan uzun bir süre bilinmiyordu. Malliaris ve Shelah, ZFC'de $\mathfrak{p} = \mathfrak{t}$ olduğunu ispatladı [@malliarisshelah2016]. [@blass2010] derlemesi başka birçok karakteristiği ele alır.

## Sürekliliği belirleyen iki aksiyom

$\mathrm{MA}$, $2^{\aleph_0}$'ı belirlemez. Daha fazla kısmi sıralı küme için, ama yalnızca $\aleph_1$ yoğun küme için filtre istersek bu değişir. Has kısmi sıralı kümeler @def:pcar-proper içinde tanımlandı. $\omega_1$'in her durağan alt kümesinin durağan kalması zorlanıyorsa, kısmi sıralı küme *$\omega_1$'in durağan alt kümelerini korur*. ccc'yi sağlayan her kısmi sıralı küme hastır ve has kısmi sıralı kümeler $\omega_1$'in durağan alt kümelerini korur (@thm:pcar-proper).

::: definition def:itma-pfa (İki zorlama aksiyomu)
Şunu söyleyen aksiyoma **has zorlama aksiyomu** (proper forcing axiom) (PFA) denir: $\mathbb{P}$ has bir kısmi sıralı küme olsun ve $\mathcal{D}$, $\mathbb{P}$'nin en çok $\aleph_1$ yoğun alt kümesinden oluşan bir küme olsun. O hâlde $\mathbb{P}$ üzerinde, her $D \in \mathcal{D}$ ile kesişen bir filtre vardır.

Aynı şeyi $\omega_1$'in durağan alt kümelerini koruyan bütün kısmi sıralı kümeler için söyleyen aksiyoma **Martin maksimumu** (Martin's maximum) (MM) denir.
:::

Demek ki MM, PFA'yı gerektirir ve PFA, $\mathrm{MA}(\aleph_1)$'i gerektirir. Şunları ispatsız veriyoruz:

- “Bir süperkompakt kardinal vardır” önermesiyle birlikte ZFC tutarlıysa, PFA ile birlikte ZFC de (Baumgartner, Shelah'ın has zorlama teorisini kullanarak [@moore2010]), MM ile birlikte ZFC de [@foremanmagidorshelah1988] tutarlıdır. Bir süperkompakt kardinal, Bölüm 10'daki ölçülebilir kardinallerden çok daha büyüktür.
- MM, $2^{\aleph_0} = \aleph_2$ olmasını gerektirir [@foremanmagidorshelah1988]. Todorčević ve Veličković bunun için PFA'nın yeterli olduğunu gösterdi; [@moore2010] derlemesine bakın.

Demek ki her iki aksiyom da CH'yi çürütür. Asperó ve Schindler, MM'nin $\mathrm{MM}^{++}$ denen daha güçlü bir biçiminin Woodin'in $(*)$ aksiyomunu gerektirdiğini ispatladı [@asperoschindler2021]. Bu, her ikisi de $2^{\aleph_0} = \aleph_2$ veren iki aksiyom hakkında 1990'lı yıllardan kalma bir soruyu cevapladı.

::: check chk:itma-characteristics
1. $m \in \omega$ için $B_m = \{k : 2^m \text{ şunu böler: } k\}$ kümelerinden oluşan ailenin bir sözde kesişimini bulun.
2. $\mathfrak{t} \le \mathfrak{b}$ adımında neden $A$'nın $n$'den büyük birinci elemanını değil de ikinci elemanını alıyoruz?
3. $\mathfrak{b} = \aleph_2$ olan bir modelde CH doğru olabilir mi? Tablodaki Cohen modelinde $\mathfrak{p}$ ve $\mathfrak{t}$ nedir?
4. ZFC tutarlıysa $\mathrm{MA}$, PFA ve MM aksiyomlarından hangileri CH ile tutarlıdır?
:::
