---
title: Tüm asalların karekökleri
source: content/A5-galois-theory/12-infinite-galois/06-igal-square-roots.md
source_hash: "a14baa36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son örnek, kapalı alt grupların tüm alt gruplardan ne kadar farklı olabileceğini gösterir. $\mathbb{Q}$ cismine tüm asalların karekökleri eklenir. Galois grubu, sayılabilir sonsuz çoklukta $\mathbb{Z}/2$ kopyasının çarpımıdır. Bu grubun indeksi 2 olan yalnızca sayılabilir çoklukta kapalı alt grubu vardır, her kuadratik cisim için bir tane. Ama indeksi 2 olan alt gruplar toplamda sayılamaz çokluktadır.

## İşaretler grubu

$p_1 = 2, p_2 = 3, p_3 = 5, \dots$ asallar olsun, $L_n = \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$ ve $L = \bigcup_n L_n$ olsun. Her $L_n$, ayrılabilir $(x^2 - p_1)\cdots(x^2 - p_n)$ polinomunun parçalanma cismidir, bu yüzden $L/\mathbb{Q}$ bir Galois genişlemesidir. Kareden arınmış $d = p_{i_1}\cdots p_{i_r}$ için $\sqrt d = \sqrt{p_{i_1}}\cdots\sqrt{p_{i_r}}$ yazarız.

::: proposition prop:igal-square-roots (Asalların karekökleri)
1. $[L_n : \mathbb{Q}] = 2^n$ ve $\operatorname{Gal}(L_n/\mathbb{Q}) \cong (\mathbb{Z}/2)^n$. Bir otomorfizma, $\sqrt{p_i} \mapsto \varepsilon_i\sqrt{p_i}$ olacak biçimde $\varepsilon_i = \pm 1$ işaretleriyle verilir ve her işaret seçimi gerçekleşir.
2. $\operatorname{Gal}(L/\mathbb{Q})$, terim terim çarpılan tüm $\varepsilon = (\varepsilon_1, \varepsilon_2, \dots)$ işaret dizilerinin grubudur. Bu grup sayılamazdır.
3. $L$ cisminin ikinci dereceden alt cisimleri, kareden arınmış $d > 1$ için $\mathbb{Q}(\sqrt d)$ cisimleridir ve bunlar sayılabilir çoklukta bulunur. $\mathbb{Q}(\sqrt d)$ cismi, $\chi_d(\varepsilon) = \prod_{p_i \mid d} \varepsilon_i$ olmak üzere $H_d = \{\varepsilon : \chi_d(\varepsilon) = 1\}$ alt grubunun sabit cismidir.
:::

::: proof
1. $L_0 = \mathbb{Q}$ ile başlayarak $n$ üzerinden tümevarım yapalım. 1. maddenin $n$ için doğru olduğunu varsayalım ve $G_n = \operatorname{Gal}(L_n/\mathbb{Q})$ olsun. $d \mid p_1\cdots p_n$ olan $2^n$ tane $\sqrt d$ sayısı, kule yasası gereğince $L_n$ cismini $\mathbb{Q}$ üzerinde gerer. Dolayısıyla bir taban oluştururlar. Her $\varepsilon \in G_n$, $\sqrt d$ sayısını $\chi_d(\varepsilon)\sqrt d$ sayısına götürür.

$q = p_{n+1}$ olmak üzere $\sqrt{q} \in L_n$ olduğunu varsayalım. Her $\varepsilon$, $\sqrt q$ sayısını $x^2 - q$ polinomunun bir köküne götürür, yani $\chi(\varepsilon) = \pm 1$ için $\varepsilon(\sqrt q) = \chi(\varepsilon)\sqrt q$ olur. $c_d \in \mathbb{Q}$ olmak üzere $\sqrt q = \sum_d c_d\sqrt d$ yazalım. $\varepsilon$ uygulayıp katsayıları karşılaştırınca her $\varepsilon$ için $c_d\chi_d(\varepsilon) = c_d\chi(\varepsilon)$ buluruz. $\chi_d$ fonksiyonları $G_n$ üzerinde birbirinden farklıdır, bu yüzden en çok bir $d$ için $c_d \neq 0$ olur. O zaman $\sqrt q = c\sqrt d$ ve $q = c^2 d$ olur. $q$ asalı sol tarafı bir kez böler, sağ tarafı ise çift sayıda kez böler. Bu bir çelişkidir. Demek ki $[L_{n+1} : L_n] = 2$ ve $L_{n+1}$ cisminin derecesi $2^{n+1}$ olur. Bu cisim Galois olduğundan $2^{n+1}$ otomorfizması vardır. Her otomorfizma işaretleriyle belirlenir ve $2^{n+1}$ tane işaret vektörü bulunur, bu yüzden her biri gerçekleşir.

2. $L$ cisminin her sonlu alt genişlemesi bir $L_n$ içinde yer alır. Bu yüzden, @thm:igal-cyclotomic ispatındaki gibi, @thm:igal-galois-limit bir otomorfizmayı $n = 1, 2, \dots$ uzunluklarındaki uyumlu işaret vektörleri ailesi yapar. Bu da tek bir sonsuz işaret dizisidir. 0-1 dizileri sayılamazdır (@thm:cantor-diagonal).

3. İkinci dereceden bir $F = \mathbb{Q}(\alpha)$ alt cismi, $\alpha$ bir $L_n$ içinde olduğundan bir $L_n$ içinde yer alır. $\operatorname{Gal}(L_n/F)$ grubunun $G_n$ içindeki indeksi 2'dir ve bu grup, $G_n \to \{\pm 1\}$ biçimindeki aşikâr olmayan bir homomorfizmanın çekirdeğidir. Bu homomorfizmalar, $1 < d \mid p_1\cdots p_n$ için $2^n - 1$ tane $\chi_d$ fonksiyonudur. $\chi_d$ fonksiyonunun çekirdeği $\sqrt d$ sayısını sabit bırakır, dolayısıyla $F = \mathbb{Q}(\sqrt d)$ olur. $H_d$ alt grubunun $L$ içindeki sabit cismi, @thm:igal-fundamental teoreminin 2. maddesinden çıkar.
:::

Örneğin $\sqrt 2$ ve $\sqrt 3$ sayılarının işaretini değiştirip diğer $\sqrt{p_i}$ sayılarını sabit bırakan işaret vektörü, $\sqrt 6$ ve $\sqrt{30}$ sayılarını sabit bırakır, $\sqrt{10}$ ve $\sqrt{15}$ sayılarının işaretini değiştirir. @fig:igal-quadratic-lattice, $L_3 = \mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)$ cisminin ikinci dereceden yedi alt cismini ve her birinin $H_d$ alt grubunu gösterir.

::: figure fig:igal-quadratic-lattice {fig=a5-igal-quadratic-lattice width=0.95}
$d = 2, 3, 5, 6, 10, 15, 30$ için $\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)$ cisminin ikinci dereceden yedi alt cismi $\mathbb{Q}(\sqrt d)$. Her kutu bir cismi ve indeksi 2 olan alt grubunu tanımlayan, $\sqrt 2, \sqrt 3, \sqrt 5$ sayılarının $(\varepsilon_1, \varepsilon_2, \varepsilon_3)$ işaretleri üzerindeki koşulu verir. $\mathbb{Q}$ cisminden çıkan kenarların derecesi 2, üste giden kenarların derecesi 4'tür. $L$ içinde aynı koşullar, indeksi 2 olan kapalı $H_d$ alt gruplarını tanımlar.
:::

## Kapalı olmayan, indeksi 2 olan alt gruplar

$G = \operatorname{Gal}(L/\mathbb{Q})$ grubunu toplamsal yazalım: $+1$ yerine $0$, $-1$ yerine $1$ kullanalım. O zaman $G = \mathbb{F}_2^{\mathbb{N}}$ olur ve bu, $\mathbb{F}_2$ üzerinde bir vektör uzayıdır. İndeksi 2 olan bir alt grup, sıfırdan farklı bir $G \to \mathbb{F}_2$ doğrusal dönüşümünün çekirdeğidir ve dönüşüm çekirdeğiyle belirlenir.

::: proposition prop:igal-index-two (İndeksi 2 olan alt gruplar)
1. $G$ grubunun indeksi 2 olan kapalı alt grupları $H_d$ alt gruplarıdır ve bunlar sayılabilir çoklukta bulunur.
2. İndeksi 2 olan alt gruplar sayılamaz çoklukta bulunur. Sayılabilir çoklukta olanlar dışında hiçbiri kapalı değildir ve kapalı olmayanların her biri yoğundur, sabit cismi $\mathbb{Q}$'dur.
:::

::: proof
1. İndeksi 2 olan kapalı bir alt grup, @prop:igal-closed-open gereğince açıktır. Sabit cisminin derecesi, @thm:igal-fundamental teoreminin 3. maddesi gereğince 2'dir. Bu yüzden bir $\mathbb{Q}(\sqrt d)$ cismidir ve alt grup $H_d$ olur.

2. İndeksi 2 olan bir $H$ alt grubunun kapanışı $H$'yi içeren bir alt gruptur, yani $H$ ya da $G$ olur. $H$ kapalı değilse yoğundur ve @thm:igal-fundamental teoreminin 1. maddesi gereğince $\operatorname{Gal}(L/L^H) = G$ olur. O zaman 2. madde gereğince $L^H = L^G = \mathbb{Q}$ olur. Geriye bu türden sayılamaz çoklukta $H$ bulmak kalır.

$W \subseteq G$, yalnızca sonlu sayıda 1 içeren dizilerin kümesi olsun. Her eleman sonlu bir indeks kümesi olduğundan bu, sayılabilir bir alt uzaydır. $G$ sayılamaz ve $W$'nin her yan kümesi sayılabilir olduğundan (@prop:card-countable-union) $V = G/W$ uzayı sayılamazdır. @thm:fld-basis-exists gereğince $V$ uzayının bir $B$ tabanı vardır. $B$ sonsuzdur, çünkü sonlu bir $B$, $V$'yi sonlu yapardı.

Boş olmayan her $S \subseteq B$ için, $b \in S$ iken $f_S(b) = 1$ ve $b \notin S$ iken $f_S(b) = 0$ olan tek bir $f_S \colon V \to \mathbb{F}_2$ doğrusal dönüşümü vardır. $H_S$, $G \to V \to \mathbb{F}_2$ dönüşümünün çekirdeği olsun. Farklı $S$ kümeleri farklı dönüşümler, dolayısıyla indeksi 2 olan farklı alt gruplar verir. Cantor teoremi (@thm:cantor-power-set) gereğince $S$ kümeleri sayılamaz çoklukta bulunur.

Her $H_S$ içinde $W$ bulunur. Her $\varepsilon \in G$ elemanı $L_n$ üzerinde $W$'nin bir elemanıyla örtüşür: dizisini $n$ terimden sonra kesin. Bu yüzden $W$ yoğundur ve $\overline{H_S} = G \neq H_S$ olur. Demek ki hiçbir $H_S$ kapalı değildir ve $H_S$ alt grupları, indeksi 2 olan sayılamaz çoklukta yoğun alt gruptur.
:::

Demek ki Galois eşlemesinin sonlu durumdan olduğu gibi alınan biçimi iki yönden bozulur. Pek çok alt grubun sabit cismi aynıdır: $\mathbb{Q}$. Ayrıca sonlu indeksli bir alt grubun sabit cismi, aynı dereceden olmak zorunda değildir. İspat tek bir $H_S$ alt grubunu adlandırmaz. Sayılamaz bir uzayın bir tabanını seçer ve bu seçim Zorn lemmasına (@thm:fld-zorn) dayanır.

::: check chk:igal-square-roots
1. $\sqrt 6$, $\sqrt{10}$, $\sqrt{15}$ ve $\sqrt{30}$ sayılarından hangileri $(-1, -1, +1, +1, \dots)$ işaret dizisi tarafından sabit bırakılır?
2. $\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \sqrt 7)$ cisminin ikinci dereceden kaç alt cismi vardır?
3. Yalnızca sonlu sayıda işaret değişimi içeren $W$ alt grubu neden $G$ içinde kapalı değildir?
:::
