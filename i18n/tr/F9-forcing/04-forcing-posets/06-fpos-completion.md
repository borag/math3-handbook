---
title: Bir kısmi sıralı kümenin tam Boole cebiri
source: content/F9-forcing/04-forcing-posets/06-fpos-completion.md
source_hash: "c86d0f74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kısmi sıralı kümenin koşulları jenerik nesne hakkında bir şey söyler. Bu kısım, koşulların birlikte söyleyebildiği her şeyi ekler. Sonuç bir tam Boole cebiridir.

## Dokuz koşulun söyleyebildikleri

$g: 2 \to 2$, $\operatorname{Fn}(2, 2)$ ile betimlenen fonksiyon olsun. Dört olası fonksiyon vardır: $00$, $01$, $10$ ve $11$. Her koşul bunların bazılarına izin verir. Örneğin $0{\cdot}$ koşulu $\{00, 01\}$ kümesine izin verir, $01$ ise yalnızca $\{01\}$ kümesine izin verir. Dokuz koşul, $\{00, 01, 10, 11\}$ kümesinin boş olmayan 15 alt kümesinden dokuzunu verir: kümenin tamamı, iki elemanlı dört küme ve bir elemanlı dört küme. Altı küme eksiktir. Örneğin $\{00, 11\}$, “iki değer eşittir” önermesidir. Hiçbir koşul bunu söylemez ama “$00$ ya da $11$” söyler.

Eksik altı kümeyi ve boş kümeyi eklersek, dört elemanlı bir kümenin 16 alt kümesinin tümünün cebirini elde ederiz. Dokuz koşul bu cebirde *yoğundur*: boş olmayan her küme, bir koşulun kümesini içerir.

## Tam Boole cebirleri

Boole cebirlerini F2'deki gibi (@def:bool-algebra), $a \le b \iff a \wedge b = a$ sıralamasıyla kullanırız. $a$'nın tümleyeni için $\neg a$ yazarız.

::: definition def:fpos-complete-algebra (Tam Boole cebiri)
Her $S \subseteq B$ kümesinin bir en küçük üst sınırı $\bigvee S$ ve bir en büyük alt sınırı $\bigwedge S$ olan bir $B$ Boole cebirine **tam Boole cebiri** (complete Boolean algebra) denir. $B$'nin sıfırdan farklı elemanlarının, $B$'nin sıralamasıyla alınan kümesi için $B^+$ yazarız.
:::

$B^+$ kümesi, en büyük elemanı 1 olan bir zorlama kısmi sıralı kümesidir. İki $a, b \in B^+$ elemanı ancak ve ancak $a \wedge b \ne 0$ ise bağdaşır. Sonsuz supremumlar için bir yasaya ihtiyacımız var:
$$ a \wedge \bigvee S = \bigvee \{a \wedge s : s \in S\} . $$
Sol taraf, bütün $a \wedge s$ elemanlarının bir üst sınırıdır. $u$ bunların herhangi bir üst sınırı olsun. $s \in S$ için $s = (a \wedge s) \vee (\neg a \wedge s) \le u \vee \neg a$ olur. O hâlde $\bigvee S \le u \vee \neg a$ ve $a \wedge \bigvee S \le a \wedge u \le u$ elde edilir.

$B^+$ içinde sıralama bağdaşmadan okunabilir. $a \not\le b$ ise $a \wedge \neg b$, $a$'nın altında bulunan ve $b$ ile bağdaşmayan, sıfırdan farklı bir elemandır. Birçok kısmi sıralı küme aynı özelliği taşır.

::: definition def:fpos-separative (Ayırıcı kısmi sıralı küme)
Bir $\mathbb{P}$ zorlama kısmi sıralı kümesinde, $p \not\le q$ olan bütün $p, q \in \mathbb{P}$ için $r \perp q$ olacak şekilde bir $r \le p$ varsa, $\mathbb{P}$'ye **ayırıcı kısmi sıralı küme** (separative poset) denir.
:::

::: example ex:fpos-separative (Ayırıcı olan ve olmayan)
$J$'nin en az iki elemanı varsa $\operatorname{Fn}(I, J, \kappa)$ ayırıcıdır. $p \not\supseteq q$ olsun ve $(i, j) \in q \setminus p$ alalım. $i \in \operatorname{dom}(p)$ ise $p \perp q$ olur. Değilse, $j' \ne j$ olmak üzere $r = p \cup \{(i, j')\}$ koşulu $q$ ile bağdaşmaz.

$a < \mathbb{1}$ olan $\{\mathbb{1}, a\}$ kısmi sıralı kümesi ayırıcı değildir: $\mathbb{1} \not\le a$ olur ama her koşul $a$ ile bağdaşır. $\omega$'nın sonsuz alt kümelerinin $\subseteq$ ile kısmi sıralı kümesi de ayırıcı değildir. $p = \omega$ ve $q = \omega \setminus \{0\}$ alalım. Her sonsuz küme $q$ ile bağdaşır.
:::

## Düzenli açık kümeler

Verilen bir kısmi sıralı kümenin cebiri topolojiden gelir. $\mathbb{R}$ içindeki $U = (0, 1) \cup (1, 2)$ açık kümesine bakın. 1 noktası eksiktir (@fig:fpos-regular-open). $U$'nun kapanışının içi bu boşluğu doldurur: $\operatorname{int} \overline{U} = \operatorname{int} [0, 2] = (0, 2)$.

::: figure fig:fpos-regular-open {fig=f9-fpos-regular-open width=0.85}
Üstte: $U = (0, 1) \cup (1, 2)$ açık kümesi. Ortada: kapanışı $[0, 2]$. Altta: kapanışın içi $(0, 2)$. Demek ki $U$ düzenli açık değildir.
:::

::: definition def:fpos-regular-open (Düzenli açık küme)
$X$ bir topolojik uzay olsun. Bir $U \subseteq X$ açık kümesi için $U = \operatorname{int} \overline{U}$ ise $U$'ya **düzenli açık küme** (regular open set) denir. $X$'in bütün düzenli açık kümelerinin, kapsama ile sıralanmış kümesi için $\operatorname{RO}(X)$ yazarız.
:::

Bir $U$ açık kümesi için $\neg U = \operatorname{int}(X \setminus U)$ olsun. Bu, $U$ ile ortak noktası olmayan en büyük açık kümedir. O hâlde $U$ ve $V$ açık kümeleri için ancak ve ancak $V \subseteq \neg U$ ise $U \cap V = \emptyset$ olur.

::: lemma lem:fpos-regular-open (Açık kümeler için kurallar)
$U$ ve $V$, $X$ içinde açık kümeler olsun.

1. $U \subseteq V$ ise $\neg V \subseteq \neg U$ olur. Ayrıca $U \subseteq \neg \neg U$ ve $\neg \neg \neg U = \neg U$ olur.
2. $\operatorname{int} \overline{U} = \neg \neg U$ olur. O hâlde $U$ ancak ve ancak $U = \neg \neg U$ ise düzenli açıktır ve her $\neg U$ kümesi düzenli açıktır.
3. $\neg \neg (U \cap V) = \neg \neg U \cap \neg \neg V$ olur.
:::

::: proof
*Madde 1.* $U \subseteq V$ ise $\neg V$'nin $U$ ile ortak noktası yoktur, dolayısıyla $\neg V \subseteq \neg U$ olur. $\neg U$ ve $U$ kümelerinin ortak noktası yoktur, dolayısıyla $U \subseteq \neg \neg U$ olur. Bunu $\neg U$'ya uygular ve $\neg U \subseteq \neg \neg \neg U$ buluruz. Öbür kapsama, ilk önerme gereğince $U \subseteq \neg \neg U$ kapsamasından gelir.

*Madde 2.* $\operatorname{int}(X \setminus U)$ kümesinin tümleyeni $\overline{U}$'dur. O hâlde $\neg \neg U = \operatorname{int}(X \setminus \neg U) = \operatorname{int} \overline{U}$ olur. $\neg U$ kümesi madde 1 gereğince düzenli açıktır.

*Madde 3.* $\subseteq$ kapsaması madde 1'den çıkar. Öbürü için $N = \neg (U \cap V)$ olsun. $N$'nin $\neg \neg U \cap \neg \neg V$ ile ortak noktası olmadığını gösterelim. $N \cap U \cap V = \emptyset$ olduğundan $N \cap U \subseteq \neg V$ olur. Dolayısıyla $N \cap U \cap \neg \neg V = \emptyset$ ve buradan $N \cap \neg \neg V \subseteq \neg U$ olur. Dolayısıyla $N \cap \neg \neg V \cap \neg \neg U = \emptyset$ olur.
:::

::: proposition prop:fpos-regular-open-algebra (Düzenli açık kümelerin cebiri)
$X$ boş olmayan bir topolojik uzay olsun. O zaman $\operatorname{RO}(X)$ bir tam Boole cebiridir. İşlemleri şunlardır:
$$ U \wedge V = U \cap V, \qquad U \vee V = \neg \neg (U \cup V), \qquad \bigvee S = \neg \neg \bigcup S, \qquad \bigwedge S = \operatorname{int} \bigcap S , $$
$U$'nun tümleyeni $\neg U$'dur ve $0 = \emptyset$, $1 = X$ olur.
:::

::: proof
*Supremumlar.* $S \subseteq \operatorname{RO}(X)$ olsun. $\neg \neg \bigcup S$ kümesi düzenli açıktır ve her $U \in S$ kümesini içerir. Bir $W$ düzenli açık kümesi her $U \in S$ kümesini içeriyorsa $\bigcup S \subseteq W$ ve dolayısıyla $\neg \neg \bigcup S \subseteq \neg \neg W = W$ olur. Demek ki bu küme en küçük üst sınırdır.

*İnfimumlar.* $W = \operatorname{int} \bigcap S$ olsun. $U \in S$ için $\neg \neg W \subseteq \neg \neg U = U$ olur. O hâlde $\neg \neg W$, $\bigcap S$'nin açık bir alt kümesidir ve $\neg \neg W \subseteq W$ olur. Demek ki $W$ düzenli açıktır. Bütün $U \in S$ kümelerinin içinde kalan her açık kümeyi içerir. İki küme için $U \cap V$ zaten açıktır.

*Tümleyenler.* $U \cap \neg U = \emptyset$ olur. $\neg (U \cup \neg U)$ kümesinin ne $U$ ile ne de $\neg U$ ile ortak noktası vardır. O hâlde bu küme $\neg U \cap \neg \neg U = \emptyset$ kümesinin bir alt kümesidir ve $U \vee \neg U = \neg \emptyset = X$ olur.

*Dağılma yasaları.* Lemmanın 3. maddesi gereğince şu elde edilir:
$$ U \wedge (V \vee W) = \neg \neg U \cap \neg \neg (V \cup W) = \neg \neg \bigl( (U \cap V) \cup (U \cap W) \bigr) = (U \wedge V) \vee (U \wedge W) . $$
Öbür yasa bundan çıkar: $(U \vee V) \wedge (U \vee W) = \bigl( (U \vee V) \wedge U \bigr) \vee \bigl( (U \vee V) \wedge W \bigr) = U \vee (U \wedge W) \vee (V \wedge W) = U \vee (V \wedge W)$.
:::

## Teorem

Şimdi $\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. @def:fpos-dense tanımında açık dediğimiz, aşağı doğru kapalı kümeler $\mathbb{P}$ üzerindeki bir topolojinin açık kümeleridir: böyle kümelerin birleşimleri ve kesişimleri yine aşağı doğru kapalıdır. Bundan sonra $\mathbb{P}$ bu topolojiyi taşır ve $\operatorname{RO}(\mathbb{P})$, düzenli açık kümelerinin cebiridir. Açık $U$ için $\neg U$ ve $\neg \neg U$ kümeleri şunlardır:
$$ \neg U = \{q : q \perp u \text{ her eleman için: } u \in U\}, \qquad \neg \neg U = \{q : U \text{ şunun altında yoğundur: } q\} . $$
Gerçekten de ancak ve ancak $q$'yu içeren en küçük açık küme olan $\mathord{\downarrow} q = \{r : r \le q\}$ kümesinin $U$ ile ortak elemanı yoksa $q \in \neg U$ olur. O hâlde ancak ve ancak her $r \le q$ en az bir $u \in U$ ile bağdaşıyorsa $q \in \neg \neg U$ olur. $U$ açık olduğundan bu, her $r \le q$ koşulunun $U$ içinde bir genişlemesi olduğunu söyler. Şöyle tanımlarız:
$$ e(p) = \operatorname{int} \overline{\mathord{\downarrow} p} = \neg \neg \mathord{\downarrow} p = \{q : \text{her } r \le q \text{ şununla bağdaşır: } p\} . $$

::: theorem thm:fpos-completion (Bir kısmi sıralı kümenin tamlaması)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi ve $B = \operatorname{RO}(\mathbb{P})$ olsun.

1. $B$ bir tam Boole cebiridir ve $e: \mathbb{P} \to B^+$ dönüşümü bütün $p, q \in \mathbb{P}$ için şu özellikleri taşır:
   - $p \le q$ ise $e(p) \le e(q)$ olur;
   - $p \perp q$ ise $e(p) \wedge e(q) = 0$ olur;
   - her $b \in B^+$ için $e(r) \le b$ olacak şekilde bir $r \in \mathbb{P}$ vardır.
2. $e(p) \le e(q)$ ancak ve ancak $p$'nin her genişlemesi $q$ ile bağdaşıyorsa doğrudur. $\mathbb{P}$ ayırıcı ise $e(p) \le e(q)$ ancak ve ancak $p \le q$ ise doğrudur.
3. $C$ bir tam Boole cebiri olsun ve $f: \mathbb{P} \to C^+$ madde 1'deki üç özelliği taşısın. O zaman öyle tek bir $h: B \to C$ izomorfizması vardır ki bütün $p \in \mathbb{P}$ için $h(e(p)) = f(p)$ olur.
:::

$(B, e)$ ikilisine $\mathbb{P}$'nin **Boole tamlaması** (Boolean completion) denir. Madde 3, bunun biricik bir izomorfizma farkıyla biricik olduğunu söyler. Madde 3'ün ispatı uzundur. İlk okumada madde 2'den sonra durabilirsiniz.

::: proof
*Madde 1.* $B$, @prop:fpos-regular-open-algebra gereğince bir tam Boole cebiridir. $p \in e(p)$ olduğundan $e(p)$ kümesi boş değildir. Birinci özellik, $e$'nin tanımından ve @lem:fpos-regular-open içindeki madde 1'den çıkar. $p \perp q$ ise $\mathord{\downarrow} p \cap \mathord{\downarrow} q = \emptyset$ olur, dolayısıyla lemmanın 3. maddesi gereğince $e(p) \cap e(q) = \neg \neg \emptyset = \emptyset$ olur. Üçüncü özellik için herhangi bir $r \in b$ alalım. O zaman $\mathord{\downarrow} r \subseteq b$ ve $e(r) \subseteq \neg \neg b = b$ olur.

*Madde 2.* $e(p) \subseteq e(q)$ ise $p \in e(q)$ olur. $p \in e(q)$ ise $\mathord{\downarrow} p \subseteq e(q)$ ve $e(p) \subseteq \neg \neg e(q) = e(q)$ olur. O hâlde $e(p) \le e(q)$ ile $p \in e(q)$ aynı şeydir ve bu, $p$'nin genişlemeleri hakkındaki önermedir. $\mathbb{P}$ ayırıcı ve $p \not\le q$ ise bir $r \le p$ koşulu $q$ ile bağdaşmaz, dolayısıyla $e(p) \not\le e(q)$ olur.

*Madde 3.* Yalnızca üç özelliği kullanırız, bu yüzden aşağıdaki bütün olgular $(B, e)$ için ve $(C, f)$ için geçerlidir. Bunları $f$ için ifade ederiz.

(a) *$p \perp q$ ancak ve ancak $f(p) \wedge f(q) = 0$ ise doğrudur.* Bir yön ikinci özelliktir. $r \le p$ ve $r \le q$ ise $0 \ne f(r) \le f(p) \wedge f(q)$ olur.

(b) *$f(p) \le f(q)$ ancak ve ancak $p$'nin her genişlemesi $q$ ile bağdaşıyorsa doğrudur.* $r \le p$ ve $r \perp q$ ise $f(r) \le f(p)$ ve $f(r) \wedge f(q) = 0$ olur, dolayısıyla $f(p) \not\le f(q)$ olur. $f(p) \not\le f(q)$ ise en az bir $r$ için $f(r) \le f(p) \wedge \neg f(q)$ olur. (a) gereğince $r$ ile $p$'nin ortak bir $s$ genişlemesi vardır ve $f(s) \wedge f(q) = 0$ olduğundan $s \perp q$ olur.

(c) *Her $c \in C$, $f(p) \le c$ olan bütün $f(p)$ elemanlarının supremumudur.* $d$ bu supremum olsun. O zaman $d \le c$ olur. $d \ne c$ ise $c \wedge \neg d \ne 0$ olur, dolayısıyla en az bir $p$ için $f(p) \le c \wedge \neg d$ olur. O zaman $d$'nin tanımı gereğince $f(p) \le d$ ve ayrıca $f(p) \le \neg d$ olur. O hâlde $f(p) = 0$ olur, bu bir çelişkidir.

Şimdi şöyle tanımlayalım:
$$ h(b) = \bigvee \{f(p) : e(p) \le b\} \text{ şu elemanlar için: } b \in B, \qquad k(c) = \bigvee \{e(p) : f(p) \le c\} \text{ şu elemanlar için: } c \in C . $$

(d) *$f(q) \le h(b)$ ancak ve ancak $e(q) \le b$ ise doğrudur.* $e(q) \le b$ ise $f(q)$, supremumu alınan elemanlardan biridir. Şimdi $e(q) \not\le b$ olsun. O zaman en az bir $r$ için $e(r) \le e(q) \wedge \neg b$ olur ve (a) gereğince $r$ ile $q$'nun ortak bir $s$ genişlemesi vardır. O hâlde $e(s) \le \neg b$ olur. $e(p) \le b$ ise $e(s) \wedge e(p) = 0$ olur, dolayısıyla $s \perp p$ ve $f(s) \wedge f(p) = 0$ olur. Sonsuz supremumlar yasası gereğince $f(s) \wedge h(b) = 0$ olur. $0 \ne f(s) \le f(q)$ olduğundan $f(q) \not\le h(b)$ buluruz.

(d) ve (c) gereğince $k(h(b)) = \bigvee \{e(q) : e(q) \le b\} = b$ olur. $e$ ile $f$'nin rolleri değiştirilebilir, dolayısıyla $h(k(c)) = c$ olur. Her iki dönüşüm de $\le$ sıralamasını korur. O hâlde $h$ bir sıralama izomorfizmasıdır ve işlemleri sıralama belirlediğinden, dolayısıyla bir Boole cebiri izomorfizmasıdır.

*$h(e(p)) = f(p)$ koşulu.* (d) gereğince $f(q) \le h(e(p))$ ancak ve ancak $e(q) \le e(p)$ ise doğrudur. (b) gereğince bu, ancak ve ancak $f(q) \le f(p)$ ise geçerlidir, çünkü her ikisi de $q$ ve $p$ hakkında aynı şeyi söyler. O hâlde $h(e(p))$ ve $f(p)$ elemanlarının altında aynı $f(q)$ elemanları bulunur ve (c) gereğince bu iki eleman eşittir.

*Biriciklik.* $h' \circ e = f$ olan bir $h'$ izomorfizması bütün supremumları korur. O hâlde (c) gereğince $h'(b) = h' \bigl( \bigvee \{e(p) : e(p) \le b\} \bigr) = \bigvee \{f(p) : e(p) \le b\} = h(b)$ olur.
:::

::: example ex:fpos-completions (Üç tamlama)
*Dokuz koşul.* Bu kısmın başındaki, $\operatorname{Fn}(2, 2)$'den $\{00, 01, 10, 11\}$ kümesinin alt kümelerine giden dönüşüm üç özelliği taşır. O hâlde $\operatorname{Fn}(2, 2)$'nin tamlaması 4 atomlu ve 16 elemanlı cebirdir.

*Zincir.* $a < \mathbb{1}$ olan $\{\mathbb{1}, a\}$ içinde $e(\mathbb{1}) = e(a) = \{\mathbb{1}, a\}$ buluruz. Tamlamanın 0 ve 1 olmak üzere iki elemanı vardır. $e$ dönüşümü birebir değildir.

*Sonlu ikili koşullar.* $\operatorname{Fn}(\omega, 2)$ için, @def:tych-cantor-cube tanımındaki topolojiyle $C = \operatorname{RO}(2^\omega)$ ve $f(p) = \{x \in 2^\omega : p \subseteq x\}$ alalım. Bu kümeler hem açık hem kapalıdır, dolayısıyla düzenli açıktır ve topolojinin bir tabanını oluştururlar. Üç özellik sağlanır, dolayısıyla $\operatorname{RO}(\operatorname{Fn}(\omega, 2)) \cong \operatorname{RO}(2^\omega)$ olur.
:::

::: pitfall
$\mathbb{P} \in M$ ise $M$ kendi $B = \operatorname{RO}(\mathbb{P})^M$ tamlamasını kurabilir. $M$ içinde $B$'nin her alt kümesinin bir supremumu vardır. $\mathbf{V}$'den bakıldığında $B$ cebiri sayılabilirdir ve $M$'de olmayan bir $S \subseteq B$ kümesinin supremumu olmak zorunda değildir. “Yoğun” mutlaktır ama “tam” mutlak değildir.
:::

$\operatorname{RO}(\mathbb{P})$'nin elemanları doğruluk değerleri olarak kullanılabilir: $e(p) \le b$ ise $p$, $b$'nin doğru olduğuna karar verir. Scott ve Solovay zorlamayı bu fikir üzerine kurdu.

::: check chk:fpos-completion
1. $(0, 1) \cup (2, 3)$, $\mathbb{R} \setminus \{0\}$ ve $(0, 1) \cup (1, 2) \cup (3, 4)$ kümelerinden hangileri $\mathbb{R}$ içinde düzenli açıktır? Öbürleri için $\neg \neg U$ kümesini verin.
2. $a \perp b$ olan $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesinin tamlamasını verin. Kaç elemanı vardır?
3. $D \subseteq \mathbb{P}$ kümesinin ancak ve ancak $\operatorname{RO}(\mathbb{P})$ içinde $\bigvee \{e(d) : d \in D\} = 1$ ise ön yoğun olduğunu gösterin.
4. $\omega$'nın sonsuz alt kümelerinin $\subseteq$ ile kısmi sıralı kümesinde, $e(a) \le e(b)$ eşitsizliğinin ancak ve ancak $a \setminus b$ sonlu ise doğru olduğunu gösterin.
:::
