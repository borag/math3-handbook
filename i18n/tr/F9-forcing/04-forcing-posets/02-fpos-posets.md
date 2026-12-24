---
title: Koşullar
source: content/F9-forcing/04-forcing-posets/02-fpos-posets.md
source_hash: "a922d709"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.1'deki inşa yalnızca bir nesneler kümesini ve bu nesnelerden birinin ne zaman bir başkasından daha fazlasını belirlediğini söyleyen bir bağıntıyı kullanır. Bu kısmın konusu bu tür nesnelerdir.

## Dokuz parça

$b$'nin $2 = \{0, 1\}$ kümesinin bir alt kümesi olduğu küçük durumu alalım. Bir parça, $\{0, 1\}$ kümesinin bir alt kümesinden $\{0, 1\}$ kümesine giden sonlu bir fonksiyondur. İki yerin her biri için üç durum vardır: 0 değeri, 1 değeri ya da henüz değer yok. Demek ki $3 \cdot 3 = 9$ parça vardır. Bunları iki işaretle yazarız ve “henüz değer yok” için bir nokta kullanırız. Örneğin $0{\cdot}$, $\{(0, 0)\}$ fonksiyonudur ve $01$, $\{(0, 0), (1, 1)\}$ fonksiyonudur. @fig:fpos-fn22 dokuzunu da gösterir.

::: figure fig:fpos-fn22 {fig=f9-fpos-fn22 width=0.8}
$\{0, 1\}$ kümesinin alt kümelerinden $\{0, 1\}$ kümesine giden dokuz sonlu fonksiyon. Bir çizgi, bir fonksiyondan aşağıya, daha uzun bir fonksiyona gider. Alttaki fonksiyon daha fazlasını belirler ve bu bölümün sıralamasında daha küçük olan odur. Renkli üç koşulun herhangi ikisi bağdaşmaz ve öteki koşulların her biri bunlardan biriyle bağdaşır.
:::

Boş fonksiyon en üsttedir, çünkü hiçbir şey belirlemez. İki değerli dört fonksiyon en alttadır. $0{\cdot}$ ve ${\cdot}1$ parçalarının $01$ ortak genişlemesi vardır, bu yüzden her ikisi de aynı $b$ kümesi için doğru olabilir. $0{\cdot}$ ve $11$ parçalarının ortak genişlemesi yoktur.

## Zorlama kısmi sıralı kümeleri

::: definition def:fpos-poset (Zorlama kısmi sıralı kümesi)
Bir $(\mathbb{P}, \le, \mathbb{1})$ üçlüsüne, aşağıdakiler sağlanıyorsa **zorlama kısmi sıralı kümesi** (forcing poset) denir. Burada $\mathbb{P}$ bir kümedir, $\le$ ise $\mathbb{P}$ üzerinde yansıyan ve geçişken bir bağıntıdır ve $\mathbb{1} \in \mathbb{P}$ bir en büyük elemandır: her $p \in \mathbb{P}$ için $p \le \mathbb{1}$ olur. $\mathbb{P}$'nin elemanlarına *koşul* denir. $p \le q$ ise $p$, $q$'dan *daha güçlü*dür ve $p$, $q$'yu *genişletir* de deriz.

İki $p$ ve $q$ koşuluna, $r \le p$ ve $r \le q$ sağlayan bir $r \in \mathbb{P}$ varsa **bağdaşan koşullar** (compatible conditions) denir. Bağdaşmıyorlarsa bunlara *bağdaşmayan* koşullar denir ve $p \perp q$ yazarız. *Antizincir*, herhangi iki farklı koşulu bağdaşmayan bir $A \subseteq \mathbb{P}$ kümesidir. Her koşulun bağdaşmayan iki genişlemesi varsa, zorlama kısmi sıralı kümesine *atomsuz* denir.
:::

Üçlü için $\mathbb{P}$ yazarız. Üç noktaya dikkat etmek gerekir.

*Sıralama aşağıya bakar.* $p \le q$ bağıntısı $p$'nin daha güçlü olduğu anlamına gelir: $p$ daha fazlasını belirler. Daha fazla bilgi taşıyan bir koşul daha az sayıda $b$ kümesine izin verir ve bu, ona daha küçük demek için bir nedendir.

*İki koşulun gücü eşit olabilir.* $p \le q$ ve $q \le p$ olmasının $p = q$ vermesini şart koşmuyoruz. Bu yüzden, “kısmi sıralı küme” adı yaygın olsa da, $\le$ dar anlamda bir kısmi sıralama olmak zorunda değildir. Bu serbestlik sonraki bölümlerde işe yarar.

*Antizincirler bekleyebileceğinizden daha incedir.* Sıralamalar teorisinde antizincir, herhangi iki farklı elemanı karşılaştırılamayan bir kümedir. Bu ciltte *antizincir* her zaman herhangi iki farklı elemanın bağdaşmaması demektir ve bu daha fazlasıdır. $0{\cdot}$ ve ${\cdot}1$ koşulları karşılaştırılamaz ama bağdaşır, bu yüzden $\{0{\cdot}, {\cdot}1\}$ bir antizincir değildir.

::: example ex:fpos-fn22 (Dokuz koşul arasındaki bütün antizincirler)
@fig:fpos-fn22 ile gösterilen kısmi sıralı kümedeki antizincirleri, boş kümeyi ve tek elemanlı kümeleri de katarak sayalım. 1 boş antizincir ve tek elemanlı 9 antizincir vardır. Şimdi ikililere bakalım. İki koşul, ancak ve ancak ortak bir yerde farklı değerleri varsa bağdaşmaz. Bu türden ikililer $\{0{\cdot}, 1{\cdot}\}$ ve $\{{\cdot}0, {\cdot}1\}$, bir değerli bir koşul ile iki değerli bir koşuldan oluşan 8 ikili ve iki değerli koşullardan oluşan 6 ikilidir. Bu 16 eder. Üç elemanlı bir antizincir, $\{0{\cdot}, 10, 11\}$ gibi dört kümeden biridir ya da iki değerli üç koşuldan oluşan dört kümeden biridir. Bu 8 eder. İki değerli dört koşul son antizinciri oluşturur. Toplam $1 + 9 + 16 + 8 + 1 = 35$ olur.

Başka hiçbir antizincir onu içermiyorsa, bir antizincire *maksimal* denir. 35 antizincirden sekizi maksimaldir:
$$ \{\mathbb{1}\}, \quad \{0{\cdot}, 1{\cdot}\}, \quad \{{\cdot}0, {\cdot}1\}, \quad \{0{\cdot}, 10, 11\}, \quad \{1{\cdot}, 00, 01\}, \quad \{{\cdot}0, 01, 11\}, \quad \{{\cdot}1, 00, 10\}, \quad \{00, 01, 10, 11\} . $$
Bunların eleman sayıları 1, 2, 2, 3, 3, 3, 3 ve 4'tür.
:::

## Ana aile

Bu cildin en önemli kısmi sıralı kümeleri küçük kısmi fonksiyonlardan oluşur.

::: definition def:fpos-fn (Kısmi fonksiyonların kısmi sıralı kümeleri)
$I$ ve $J$, $J \ne \emptyset$ olan kümeler ve $\kappa$ sonsuz bir kardinal olsun. $\operatorname{Fn}(I, J, \kappa)$, $\operatorname{dom}(p) \subseteq I$ olan, değerlerini $J$'de alan ve $|p| < \kappa$ sağlayan bütün $p$ fonksiyonlarının kümesidir. Sıralama $p \le q \iff p \supseteq q$ ile verilir ve en büyük eleman $\mathbb{1} = \emptyset$ olur. $\operatorname{Fn}(I, J)$ yazımını $\operatorname{Fn}(I, J, \omega)$ için kullanırız. Demek ki $\operatorname{Fn}(I, J)$, $I$'dan $J$'ye giden sonlu kısmi fonksiyonlardan oluşur.
:::

Kısım 4.1'deki parçalar $\operatorname{Fn}(\omega, 2)$'nin koşullarıdır ve yukarıdaki dokuz parça $\operatorname{Fn}(2, 2)$'yi oluşturur. İki $p, q \in \operatorname{Fn}(I, J, \kappa)$ koşulu, ancak ve ancak her iki tanım kümesinde de bulunan her $i$ için $p(i) = q(i)$ ise bağdaşır. Bu durumda $p \cup q$, eleman sayısı $\kappa$'dan küçük olan bir fonksiyondur. Bu bir ortak genişlemedir ve öteki her ortak genişleme onu içerir. Demek ki $p \cup q$ *en büyük* ortak genişlemedir. Başka kısmi sıralı kümelerde bağdaşan iki koşulun bir en büyük ortak genişlemesi olmak zorunda değildir (@exr:fpos-no-meet).

$|I| \ge \kappa$ ise ve $J$'nin en az iki elemanı varsa $\operatorname{Fn}(I, J, \kappa)$ atomsuzdur: bir $p$ koşulunun $\kappa$'dan az yeri vardır, bu yüzden bir $i \in I \setminus \operatorname{dom}(p)$ vardır ve $p \cup \{(i, j)\}$ ile $p \cup \{(i, j')\}$ koşulları $j \ne j'$ için bağdaşmaz. $\operatorname{Fn}(2, 2)$ kısmi sıralı kümesi atomsuz değildir. $01$ koşulunun kendisinden başka genişlemesi yoktur.

::: example ex:fpos-tree (Baş aşağı çevrilmiş bir ağaç)
$2^{<\omega}$, sıfırlardan ve birlerden oluşan bütün sonlu dizilerin kümesi olsun. $s, t \in 2^{<\omega}$ için, $t$ dizisi $s$'nin bir başlangıç parçası ise $s \le t$ olsun. Boş dizi en büyük elemandır. Ağacı kökü en üstte olacak şekilde çizeriz ve ağaç, @fig:fpos-dense ile gösterildiği gibi aşağıya doğru büyür.

Uzunluğu $n$ olan sonlu bir dizi, $n = \{0, \dots, n - 1\}$ kümesinden $2$'ye giden bir fonksiyondur. Demek ki $2^{<\omega}$'nın koşulları, $\operatorname{Fn}(\omega, 2)$'nin sayıları kendi sıralarıyla, boşluk bırakmadan belirleyen koşullarıdır. Ağaçta iki dizi, ancak ve ancak biri ötekinin bir başlangıç parçası ise bağdaşır. Aynı şekilde, sonlu dizilerden oluşan ve elemanlarının bütün başlangıç parçalarını içeren boş olmayan her $T$ kümesi bir zorlama kısmi sıralı kümesidir. Örneğin $\omega^{<\omega}$, doğal sayıların bütün sonlu dizilerinin kısmi sıralı kümesidir.
:::

::: example ex:fpos-infinite-sets (Doğal sayıların sonsuz kümeleri)
$[\omega]^\omega$, $\omega$'nın bütün sonsuz alt kümelerinin kümesi olsun ve $a \le b$, $a \subseteq b$ demek olsun. En büyük eleman $\omega$'dır. Bir $a$ koşulu, henüz ad vermediğimiz bir şeyin $a$'nın içinde olacağına söz verir. Daha küçük bir küme daha güçlü bir sözdür.

İki $a$ ve $b$ koşulu, ancak ve ancak $a \cap b$ sonsuz ise bağdaşır. Çift sayılar kümesi ile tek sayılar kümesi maksimal bir antizincir oluşturur, çünkü her sonsuz kümenin bunlardan biriyle kesişimi sonsuzdur. Çift sayılar kümesi ile asal sayılar kümesi de, 2 her ikisinde bulunduğu hâlde, bağdaşmaz. Bu kısmi sıralı küme atomsuzdur, çünkü her sonsuz küme iki sonsuz kümeye ayrılır.
:::

Aynı küme üzerinde ikinci bir doğal sıralama vardır: $a \setminus b$ sonlu ise $a \le^* b$ olur. Bağdaşan ikililer aynıdır. Ama $\omega$ ile $\omega \setminus \{0\}$ artık eşit güçtedir.

## Yoğun kümeler

Bir talep, her parçadan ulaşılabilen bir parçalar kümesiydi.

::: definition def:fpos-dense (Yoğun, açık yoğun ve ön yoğun kümeler)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. $\mathbb{P}$ için bir **kısmi sıralı kümenin yoğun alt kümesi** (dense subset of the poset), şu özelliği taşıyan bir $D \subseteq \mathbb{P}$ kümesidir: her $p \in \mathbb{P}$ için $d \le p$ olan bir $d \in D$ vardır.

- $q \le p$ ve $p \in D$ olması $q \in D$ veriyorsa $D$ *açık*tır. *Açık yoğun* küme, hem açık hem yoğun olan bir kümedir.
- Her $p \in \mathbb{P}$ en az bir $d \in D$ ile bağdaşıyorsa $D$ *ön yoğun*dur.
- $p \in \mathbb{P}$ olsun. Her $q \le p$ için $d \le q$ olan bir $d \in D$ varsa $D$, $p$'nin *altında yoğun*dur.
:::

Bir kümeye her yerden girebiliyorsanız küme yoğundur; ilerlerken ondan çıkamıyorsanız küme açıktır. Yoğun bir küme ön yoğundur, çünkü $d \le p$ olması $d$ ile $p$'nin bağdaştığını gösterir.

::: example ex:fpos-dense (Yoğun mu, değil mi)
$\operatorname{Fn}(\omega, 2)$'de beş koşul kümesine bakalım.

- $\{p : n \in \operatorname{dom}(p)\}$, sabit bir $n$ için, açık yoğundur. $p$'nin $n$'de değeri yoksa bir değer ekleriz.
- $\{p : p(k) \ne a(k) \text{ en az bir eleman için: } k \in \operatorname{dom}(p)\}$, sabit tutulan bir $a: \omega \to 2$ fonksiyonu için, açık yoğundur. Bu, $a$'dan farklı olma talebidir.
- $\{p : |p| \text{ çift}\}$ yoğundur ama açık değildir (@exr:fpos-even-size).
- $\{p : |p| = 1\}$ ön yoğundur ama yoğun değildir. İki elemanlı bir koşulun bu kümede genişlemesi yoktur, ama böyle bir koşul bir elemanlı bir koşulla bağdaşır.
- $\{p : p(0) = 1\}$ açıktır ama ön yoğun değildir, çünkü $\{(0, 0)\}$ koşulu bu kümenin elemanlarının hiçbiriyle bağdaşmaz. Küme, $\{(0, 1)\}$ koşulunun altında yoğundur.
:::

::: figure fig:fpos-dense {fig=f9-fpos-dense width=0.98}
$2^{<\omega}$ ağacında renkle gösterilen iki düğüm kümesi. Sol: bir 0 ve hemen ardından bir 1 içeren diziler. Her düğümden aşağıya, kümenin içine giden bir yol vardır, bu yüzden küme yoğundur. Sağ: ilk iki yerden birinde 1 bulunan diziler. Halkayla işaretlenen $00$ düğümünün kümede genişlemesi yoktur, bu yüzden küme yoğun değildir.
:::

Bir küme açık değilse, onu gerçek bir değişiklik yapmadan açık hâle getirebiliriz. $D \subseteq \mathbb{P}$ için $\mathord{\downarrow} D = \{q \in \mathbb{P} : q \le d \text{ en az bir eleman için: } d \in D\}$ kümesi $D$'nin *aşağıya doğru kapanışı* olsun. Bu küme açıktır. Ancak ve ancak $D$ ön yoğun ise yoğundur: “$p$, en az bir $d \in D$ ile bağdaşır” demek, $p$'nin en az bir genişlemesinin en az bir $d \in D$'nin altında olduğunu söylemekle aynıdır.

Sıradaki lemma yoğun kümeleri antizincirlere bağlar.

::: lemma lem:fpos-maximal-antichain (Maksimal antizincirler)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun.

1. Her antizincir maksimal bir antizincirin alt kümesidir.
2. Bir antizincir, ancak ve ancak ön yoğun ise maksimaldir.
3. Her yoğun $D$ kümesi, $\mathbb{P}$'nin maksimal bir antizinciri olan bir $A \subseteq D$ kümesi içerir.
:::

::: proof
*Madde 1.* $A$ bir antizincir olsun. $A$'yı içeren antizincirleri kapsama ile sıralayalım. $\mathcal{K}$ bu tür antizincirlerin boş olmayan bir zinciri ise $\bigcup \mathcal{K}$ bir antizincirdir, çünkü herhangi iki elemanı zincirin ortak bir kümesinde bulunur. Zorn lemması (@thm:cho-zorn) gereğince maksimal bir antizincir vardır.

*Madde 2.* $A$ bir antizincir olsun. Bir $p$ koşulu hiçbir $a \in A$ ile bağdaşmıyorsa $p \notin A$ olur, çünkü $p$ kendisiyle bağdaşır. Demek ki $A \cup \{p\}$ daha büyük bir antizincirdir. Böyle bir $p$ yoksa $A$'ya hiçbir koşul eklenemez.

*Madde 3.* Madde 1'deki gibi, $D$'nin içerdiği antizincirler arasında maksimal olan bir $A$ kümesi vardır. $A$'nın ön yoğun olduğunu gösterelim. $p \in \mathbb{P}$ olsun ve $d \le p$ olan bir $d \in D$ alalım. $d$, hiçbir $a \in A$ ile bağdaşmasaydı $A \cup \{d\} \subseteq D$ daha büyük bir antizincir olurdu. Demek ki bir $r$ için, $a \in A$ olmak üzere, $r \le d$ ve $r \le a$ sağlanır. O hâlde $r \le p$ olur, yani $p$, $a$ ile bağdaşır.
:::

İspat seçim aksiyomunu kullanır. Sayılabilir bir kısmi sıralı küme için ona ihtiyacımız yoktur: koşulların bir listesini baştan sona izleriz ve daha önce aldıklarımızın hiçbiriyle bağdaşmayan her koşulu alırız.

::: pitfall
“Yoğun” sözcüğünü “sayıca büyük” diye okumayın. $2^{<\omega}$'da art arda bir milyon tane 1 içeren diziler, hiçbiri kısa olmadığı hâlde, yoğun bir küme oluşturur. 00 ile başlamayan diziler, uzunluğu 100 olan bütün dizilerin dörtte üçüdür, ama yoğun bir küme oluşturmazlar.
:::

::: check chk:fpos-posets
1. $\operatorname{Fn}(\omega, 2)$'de $p = \{(0, 1), (3, 0)\}$, $q = \{(3, 0), (5, 1)\}$ ve $r = \{(5, 0)\}$ olsun. Üç ikiliden hangileri bağdaşır? En büyük ortak genişlemeleri verin.
2. $\{p \in \operatorname{Fn}(\omega, 2) : |p| = 3\}$ yoğun mudur? Ön yoğun mudur? Aşağıya doğru kapanışı nedir?
3. $1, 01, 001, 0001, \dots$ dizilerinin $2^{<\omega}$'da maksimal bir antizincir oluşturduğunu gösterin.
4. $X \subseteq \omega$ olsun. $a \subseteq X$ ya da $a \cap X = \emptyset$ olan sonsuz $a$ kümelerinin $[\omega]^\omega$'da açık yoğun bir küme oluşturduğunu gösterin.
:::
