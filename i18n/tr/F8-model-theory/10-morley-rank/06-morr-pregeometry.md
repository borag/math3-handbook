---
title: "Tabanlar ve boyut"
source: content/F8-model-theory/10-morley-rank/06-morr-pregeometry.md
source_hash: "b4b48717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değiştirme özelliği, doğrusal cebirde bir uzayın bütün tabanlarını eşit büyüklükte yapan adımdır. Onu bir aksiyom olarak alır, tabanlar hakkındaki teoremi bir kez ispatlar ve güçlü minimal kümelere uygularız.

::: definition def:morr-pregeometry (Ön geometri)
Bir $X$ kümesine, $X$'in alt kümelerinden $X$'in alt kümelerine giden ve bütün $B, C \subseteq X$ ve $b, c \in X$ için aşağıdakileri sağlayan bir $\operatorname{cl}$ dönüşümüyle birlikte **ön geometri** (pregeometry) denir.

1. $B \subseteq \operatorname{cl}(B)$ ve $\operatorname{cl}(\operatorname{cl}(B)) = \operatorname{cl}(B)$.
2. $B \subseteq C$ ise $\operatorname{cl}(B) \subseteq \operatorname{cl}(C)$.
3. $c \in \operatorname{cl}(B)$ ise sonlu bir $B_0 \subseteq B$ kümesi için $c \in \operatorname{cl}(B_0)$.
4. $c \in \operatorname{cl}(B \cup \{b\})$ ve $c \notin \operatorname{cl}(B)$ ise $b \in \operatorname{cl}(B \cup \{c\})$.

Her $b \in B$ için $b \notin \operatorname{cl}(B \setminus \{b\})$ ise $B \subseteq X$ kümesi *bağımsız*dır. $Y \subseteq X$'in bir *taban*ı, $Y \subseteq \operatorname{cl}(B)$ olan bağımsız bir $B \subseteq Y$ kümesidir.
:::

Bir vektör uzayı germe ile bir ön geometridir. Güçlü minimal bir küme de cebirsel kapanışla öyledir.

::: corollary cor:morr-acl-pregeometry (Güçlü minimal bir kümede cebirsel kapanış)
$D$, $\mathfrak{M}$ içinde, $A \subseteq M$ üzerinde tanımlı bir minimal tanımlanabilir küme olsun. $B \subseteq D$ için $\operatorname{cl}_A(B) = \operatorname{acl}(A \cup B) \cap D$ koyun. $D \subseteq M^n$ ise $B$ içindeki sıralıların bileşenlerini kullanırız ve $\operatorname{cl}_A(B)$, $D$'nin bileşenleri kapanışta olan sıralılarından oluşur. O zaman $D$, $\operatorname{cl}_A$ ile bir ön geometridir.
:::

::: proof
1'den 3'e kadar olan özellikler @prop:mstr-closure-rules önermesinin 1'den 4'e kadar olan maddelerinden çıkar. 4. özellik, $A \cup B$ parametre kümesi için @thm:morr-exchange teoremidir.
:::

::: theorem thm:morr-bases (Tabanlar)
$X$ bir ön geometri ve $Y \subseteq X$ olsun.

1. $I \subseteq Y$ bağımsız, $I \subseteq Z \subseteq Y$ ve $Y \subseteq \operatorname{cl}(Z)$ ise $Y$'nin $I \subseteq B \subseteq Z$ olan bir $B$ tabanı vardır. Özel olarak $Y$'nin bir tabanı vardır.
2. $Y$'nin herhangi iki tabanının büyüklüğü aynıdır.
:::

::: proof
*Bir açıklama.* $I$ bağımsız ve $y \notin \operatorname{cl}(I)$ ise $I \cup \{y\}$ bağımsızdır. Değilse bir $b \in I$, $\operatorname{cl}((I \setminus \{b\}) \cup \{y\})$ içindedir. $\operatorname{cl}(I \setminus \{b\})$ içinde değildir. Değiştirme özelliği gereğince $y \in \operatorname{cl}(I)$ olur; bu bir çelişkidir.

*Madde 1.* $I \subseteq J \subseteq Z$ olan bağımsız $J$ kümelerini ele alın. Böyle kümelerin bir zincirinin $J$ birleşimi bağımsızdır. Değilse bir $b \in J$, $J \setminus \{b\}$'nin sonlu bir parçasının kapanışı içindedir ve bu parça ile $b$, zincirin bir üyesinin içindedir. Zorn lemması (@thm:cho-zorn) gereğince böyle maksimal bir $B$ kümesi vardır. Açıklama gereğince $Z \subseteq \operatorname{cl}(B)$ olur. Demek ki $Y \subseteq \operatorname{cl}(Z) \subseteq \operatorname{cl}(B)$ olur.

*Madde 2, sonlu durum.* $B$, $Y$'nin $n$ elemanlı bir tabanı ve $c_1, \dots, c_m \in Y$, bağımsız bir kümenin farklı elemanları olsun. $m \leq n$ olduğunu gösteririz. $j = 0, 1, \dots, m$ için $n - j$ elemanlı ve $Y \subseteq \operatorname{cl}(\{c_1, \dots, c_j\} \cup B_j)$ olan bir $B_j \subseteq B$ kümesi buluruz. $B_0 = B$ koyun. $j < m$ olmak üzere $B_j$ verilmiş olsun. O zaman $c_{j+1} \in \operatorname{cl}(\{c_1, \dots, c_j\} \cup B_j)$ olur. $c_{j+1} \in \operatorname{cl}(\{c_1, \dots, c_j\} \cup F)$ olan olabildiğince küçük bir $F \subseteq B_j$ seçin. $c_i$'ler bağımsız olduğundan $F$ kümesi boş değildir. $b \in F$ olsun. Değiştirme özelliği gereğince $b \in \operatorname{cl}(\{c_1, \dots, c_{j+1}\} \cup (F \setminus \{b\}))$ olur. Demek ki $B_{j+1} = B_j \setminus \{b\}$ bu özelliği taşır. $B_m$'nin $n - m$ elemanı olduğundan $m \leq n$ olur. Demek ki ikinci bir taban sonludur ve simetri gereğince ikisinin büyüklüğü aynıdır.

*Madde 2, sonsuz durum.* $B$ ve $C$ sonsuz tabanlar olsun. Her $b \in B$ için $b \in \operatorname{cl}(C_b)$ olan sonlu bir $C_b \subseteq C$ seçin ve $C'$, $C_b$ kümelerinin birleşimi olsun. O zaman $Y \subseteq \operatorname{cl}(B) \subseteq \operatorname{cl}(C')$ olur. Bir $c \in C \setminus C'$ olsaydı $c \in \operatorname{cl}(C \setminus \{c\})$ olurdu; bu bir çelişkidir. Demek ki $C = C'$ ve $\lvert C \rvert \leq \lvert B \rvert \cdot \aleph_0 = \lvert B \rvert$ olur (@thm:crd-hessenberg). Simetri gereğince büyüklükler eşittir.
:::

$Y$'nin bir tabanının büyüklüğü $\dim(Y)$ *boyut*udur. $A$ üzerinde güçlü minimal bir $D$ ve $Y \subseteq D$ için, $Y$'nin $\operatorname{cl}_A$ ön geometrisindeki boyutunu $\dim(Y/A)$ ile gösteririz. $D$ içindeki bir $b = (b_1, \dots, b_n)$ sıralısı için, bileşenlerinin kümesinin boyutunu $\dim(b/A)$ ile gösteririz. Boyutlar toplanır: $\dim(b, c / A) = \dim(b / A) + \dim(c / A \cup b)$. Bunu görmek için $b$'nin $A$ üzerinde bir tabanını alın ve onu $c$'nin bileşenleriyle genişletin. Yeni bileşenler $c$'nin $A \cup b$ üzerinde bir tabanını oluşturur.

## Boyutu olan modeller

::: lemma lem:morr-independent-type (Bağımsız bir sıralının tipi)
$\varphi$, $A \subseteq M$ üzerinde güçlü minimal bir formül olsun. $\mathfrak{M}$ ve $\mathfrak{N}$ yapılar ve $f \colon A \to N$, $\mathfrak{M}$'den $\mathfrak{N}$'ye kısmi elemanter bir dönüşüm olsun. $b_1, \dots, b_n$, $\varphi(\mathfrak{M})$ içinde $A$ üzerinde bağımsız, $c_1, \dots, c_n$ de $\varphi(\mathfrak{N})$ içinde $f(A)$ üzerinde bağımsız olsun. O zaman $f \cup \{(b_i, c_i) : i \leq n\}$ kısmi elemanterdir.
:::

::: proof
Burada $\varphi(\mathfrak{N})$, $f$ formülün parametrelerine uygulandıktan sonra formülün tanımladığı kümedir. O da güçlü minimaldir, çünkü @prop:morr-sm-tests önermesindeki test 3, parametreler üzerinde birinci mertebeden koşulların bir kümesidir. $n$ üzerinde tümevarım kullanırız ve $b' = (b_1, \dots, b_{n-1})$ ve $c' = (c_1, \dots, c_{n-1})$ koyarız. Tümevarımla $f \cup \{(b', c')\}$ kısmi elemanterdir. $\psi(x, y)$, $A$ üzerinde olsun ve $\psi^f$ onun $f$ altındaki görüntüsü olsun. $\psi(b_n, b')$'nün geçerli olduğunu varsayalım. $b_n \notin \operatorname{acl}(A \cup b')$ olduğundan $\varphi(x) \wedge \neg \psi(x, b')$'nün çözümleri sonlu sayıdadır; diyelim ki $m$ tanedir. $\mathfrak{N}$ içinde $\varphi^f(x) \wedge \neg \psi^f(x, c')$ için de aynı sayı doğrudur. $c_n \notin \operatorname{acl}(f(A) \cup c')$ olduğundan $c_n$ elemanı bunlardan biri değildir. Demek ki $\psi^f(c_n, c')$ geçerlidir. $\neg \psi$ durumu aynıdır.
:::

::: theorem thm:morr-dimension-model (Bir modeli boyutu belirler)

1. @lem:morr-independent-type lemmasının durumunda $\dim(\varphi(\mathfrak{M}) / A) = \dim(\varphi(\mathfrak{N}) / f(A))$ olsun. O zaman $f$, $\varphi(\mathfrak{M})$'den $\varphi(\mathfrak{N})$'ye birebir örten bir dönüşüme kısıtlanan kısmi elemanter bir dönüşüme genişler. İki taban arasındaki birebir örten her dönüşüm bu biçimde genişler.
2. $T$ güçlü minimal olsun. $T$'nin iki modeli, ancak ve ancak $\emptyset$ üzerindeki boyutları aynıysa izomorftur.
3. $T$ güçlü minimal, $\mathfrak{M} \models T$ ve $\operatorname{acl}(K) = K$ olmak üzere $K \subseteq M$ olsun. $K$ sonsuzsa $K$, $\mathfrak{M}$'nin elemanter bir alt yapısının evrenidir.
4. Sayılabilir bir dildeki güçlü minimal bir teori her $\kappa > \aleph_0$ için $\kappa$-kategoriktir.
:::

::: proof
*Madde 1.* $B$ ve $C$ sırasıyla $\varphi(\mathfrak{M})$'nin $A$ üzerinde ve $\varphi(\mathfrak{N})$'nin $f(A)$ üzerinde tabanları, $g \colon B \to C$ de birebir örten bir dönüşüm olsun. @lem:morr-independent-type gereğince $f \cup g$ kısmi elemanterdir, çünkü bir formülde $B$'nin sonlu sayıda elemanı geçer. Tanım kümesi $\operatorname{acl}(A \cup B)$'nin içinde olan $h \supseteq f \cup g$ kısmi elemanter dönüşümlerini ele alın. Zorn lemması gereğince maksimal bir tane vardır. Bir $d \in \operatorname{acl}(A \cup B)$'nin onun $H$ tanım kümesinde olmadığını varsayalım. $\theta(x)$, $H$ üzerinde, $\theta(d)$'yi sağlayan ve çözümlerinin $m$ sayısı olabildiğince küçük olan bir formül olsun. O zaman $\theta^h$'nin $\mathfrak{N}$ içinde $m \geq 1$ çözümü vardır. $e$ bunlardan biri olsun. $\psi$, $H$ üzerindeyse ve $\psi(d)$ geçerliyse, $\theta$'nın seçimi gereğince $\theta \wedge \psi$'nin $m$ çözümü vardır. Demek ki $\psi$, $\theta$'nın bütün çözümlerinde geçerlidir ve $\psi^h$, $e$ için geçerlidir. O hâlde $h \cup \{(d, e)\}$ kısmi elemanterdir; bu, $h$'nin seçimine aykırıdır. Demek ki $h$'nin tanım kümesi $\operatorname{acl}(A \cup B)$'dir ve bu, $\varphi(\mathfrak{M})$'nin bütün elemanlarının bileşenlerini içerir. $h$ dönüşümü birebirdir ve $\varphi(\mathfrak{M})$'yi $\varphi(\mathfrak{N})$ içine götürür. $e \in \varphi(\mathfrak{N}) \subseteq \operatorname{acl}(f(A) \cup C)$ olsun. O zaman $e$, $f(A) \cup C$ üzerindeki bir $\varphi^h \wedge \theta^h$ formülünün sonlu sayıdaki çözümünden biridir. $\varphi \wedge \theta$'nın $\mathfrak{M}$ içindeki çözümleri aynı sayıdadır ve farklı çözümlere götürülür. Demek ki $e$ görüntünün içindedir.

*Madde 2.* Bir izomorfizma tabanları tabanlara taşır. Boyutlar eşitse madde 1'de $A = \emptyset$ alın ve $\varphi$, $x = x$ olsun. $T$ tam olduğundan boş dönüşüm kısmi elemanterdir. Madde 1'in dönüşümü, $M$'den $N$'ye bütün formülleri koruyan birebir örten bir dönüşümdür.

*Madde 3.* Tarski ve Vaught'un testini (@thm:lsk-tarski-vaught) kullanırız. $K$ kümesi bir alt yapıdır, çünkü terimlerin $K$'nin elemanlarındaki değerleri $\operatorname{acl}(K)$ içindedir. $\psi(x)$, $K$ üzerinde, $M$ içinde çözümü olan bir formül olsun. Sonlu sayıda çözümü varsa bunlar $\operatorname{acl}(K) = K$ içindedir. Değilse çözümleri $M$ içinde sonlu tümleyenlidir ve bunlardan biri sonsuz $K$ kümesinin içindedir.

*Madde 4.* $\mathfrak{M}$, büyüklüğü $\kappa$ olan bir model ve $B$ onun bir tabanı olsun. O zaman $M = \operatorname{acl}(B)$'dir, dolayısıyla @prop:mstr-closure-rules önermesinin 5. maddesi gereğince $\kappa \leq \lvert B \rvert + \aleph_0$ olur. $\kappa > \aleph_0$ olduğundan $\lvert B \rvert = \kappa$ elde ederiz. Demek ki büyüklüğü $\kappa$ olan bütün modellerin boyutu $\kappa$'dır ve madde 2 uygulanır.
:::

@fig:morr-dimension 2. maddeyi gösterir.

::: figure fig:morr-dimension {fig=f8-morr-dimension width=0.8}
Güçlü minimal bir teorinin, tabanları üç elemanlı iki modeli. Tabanlar arasındaki birebir örten dönüşüm bir izomorfizmaya genişler. Resim öbür elemanların birkaçını gösterir. Bir polinomun eşlenik köklerinde olduğu gibi genişletmenin bir seçim gerektirdiğini göstermez.
:::

::: example ex:morr-dimensions (Dört teoride boyut)

1. *Sonsuz kümeler.* Her küme bağımsızdır. Bir modelin boyutu büyüklüğüdür.
2. *$K$ üzerinde vektör uzayları.* Boyut alışılmış boyuttur. $K$ sonluysa modellerde yalnızca sonsuz boyutlar geçer. $K$ sonsuzsa bir model, boyutu en az $1$ olan bir uzaydır.
3. *Cebirsel kapalı cisimler.* @thm:acfm-closure gereğince $A$'nın kapanışı, $A$'nın ürettiği cisim üzerinde cebirsel olan elemanlardan oluşur. Demek ki $\emptyset$ üzerinde bir taban, asal cisim üzerinde bir [[transcendence-basis|aşkınlık tabanıdır]] ve teoremin 2. maddesi @prop:aclo-closed-isomorphic önermesidir.
4. *Ardıl fonksiyonuyla tam sayılar.* @ex:morr-sm-examples örneğindeki otomorfizmalar gereğince $A$'nın kapanışı, $A$ ile kesişen zincirlerin birleşimidir. Demek ki boyut, zincirlerin sayısıdır. “$S$, sonlu döngüsü olmayan birebir örten bir dönüşümdür” aksiyomlarının sayılamaz her büyüklükte tek bir modeli vardır, dolayısıyla bu aksiyomlar tamdır (@thm:mstr-vaught). Demek ki teorinin sayılabilir modellerinin $1, 2, 3, \dots$ ya da $\aleph_0$ zinciri vardır ve izomorfizma farkıyla bunlardan $\aleph_0$ tane vardır.
:::

Bölüm 11, güçlü minimal bir kümenin, sayılabilir bir dilde olup sayılamaz bir büyüklükte kategorik olan her teorinin modellerini nasıl denetlediğini gösterir.

::: check chk:morr-pregeometry

1. $\mathbb{Q}^3$ içinde, germe ile, $\{(1,0,0), (0,1,0), (1,1,0), (2,0,0)\}$ kümesinin, $(1,1,0)$'ı içeren ve bu kümenin içinde olan bir tabanını bulun.
2. $B$'nin en çok bir elemanı varsa $\operatorname{cl}(B) = B$, değilse $\operatorname{cl}(B) = X$ olsun. Bunun en az iki elemanlı her $X$ kümesi üzerinde bir ön geometri olduğunu gösterin ve boyutunu bulun.
3. $\mathbb{Q}$ üzerindeki sonsuz vektör uzaylarının teorisinin izomorfizma farkıyla kaç sayılabilir modeli vardır; $\mathbb{F}_2$ üzerindeki sonsuz vektör uzaylarının teorisinin kaç tane vardır?
:::
