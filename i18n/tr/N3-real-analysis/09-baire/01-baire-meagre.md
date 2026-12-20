---
title: Hiçbir yerde yoğun olmayan ve birinci kategoriden kümeler
source: content/N3-real-analysis/09-baire/01-baire-meagre.md
source_hash: "843fa296"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gerçek sayı kümesinin küçük olduğunu söylemenin birkaç yolu vardır. Sonlu bir küme küçüktür. Sayılabilir bir küme de N1 anlamında küçüktür, çünkü gerçek sayılar sayılamazdır (@thm:reals-uncountable). Bu bölüm üçüncü bir anlam kullanır ve bu anlam yalnızca açık kümelere bağlıdır. Bir küme her noktanın yakınında inceyse bu anlamda küçüktür: her yuvar, kümeyle kesişmeyen daha küçük bir yuvar içerir. Bu tür ince kümelerin sayılabilir bir birleşimi yine küçüktür ve bir sonraki kısımdaki Baire teoremi, böyle bir birleşimin tam bir uzayı dolduramayacağını söyler.

## Hiçbir yerde yoğun olmayan kümeler

Bölüm 2'deki iç ve kapanışı kullanırız (@def:mtop-interior, @def:mtop-closure). Yoğun bir kümenin kapanışı bütün uzaydır (@def:mtop-dense). Öbür uçta, kapanışı hiçbir yuvar içermeyen bir küme vardır.

::: definition def:baire-nowhere-dense (Hiçbir yerde yoğun olmayan küme)
$X$ bir metrik uzay olsun. Kapanışının içi boşsa, yani $\operatorname{int} \overline{A} = \varnothing$ ise, bir $A \subseteq X$ kümesine $X$'in bir **hiçbir yerde yoğun olmayan küme**si (nowhere dense set) denir; $A$ için $X$ içinde **hiçbir yerde yoğun olmayan** bir kümedir de denir.
:::

::: lean def:baire-nowhere-dense
:::

Ad, $A$'nın hiçbir yuvarda yoğun olmadığını söyler. $A$ bir $B(x, r)$ yuvarında yoğun olsaydı, yuvarın her noktası $\overline{A}$ içinde olurdu ve yuvar $\overline{A}$'nın içinde kalırdı. Sonraki sonuç, tanımın bu bölümün ispatlarında kullanılan biçimini verir.

::: proposition prop:baire-nowhere-dense-balls (Yuvarlarla hiçbir yerde yoğun olmayan kümeler)
$A$ ve $A'$, $X$ metrik uzayının alt kümeleri olsun.

1. $A$ kümesi ancak ve ancak $X$'in boş olmayan her $U$ açık kümesi, $V \cap A = \varnothing$ olan boş olmayan bir $V$ açık kümesi içeriyorsa hiçbir yerde yoğun olmayan bir kümedir.
2. $A$ kümesi ancak ve ancak $X \setminus \overline{A}$ açık kümesi $X$ içinde yoğunsa hiçbir yerde yoğun olmayan bir kümedir.
3. $A$ ve $A'$ hiçbir yerde yoğun olmayan kümelerse, $A \cup A'$ ve $A$'nın her alt kümesi de hiçbir yerde yoğun olmayan kümelerdir.
:::

::: proof
1. $\operatorname{int} \overline{A} = \varnothing$ olsun ve $U$ açık ve boş olmayan bir küme olsun. O zaman $U \not\subseteq \overline{A}$ olur, çünkü aksi hâlde $U \subseteq \operatorname{int} \overline{A}$ olurdu. Yani $V = U \setminus \overline{A}$ boş değildir. $V$, $U$ ile açık $X \setminus \overline{A}$ kümesinin kesişimi olarak açıktır ve $A$ ile kesişmez. Tersine, $U = \operatorname{int} \overline{A}$ boş olmasın ve $V \subseteq U$ açık ve boş olmayan bir küme olsun. Bir $x \in V$ noktası $\overline{A}$ içindedir ve açık $V$ kümesi $x$ çevresinde bir yuvar içerir, dolayısıyla $V$, $A$ ile kesişir. Yani böyle her $V$ kümesi $A$ ile kesişir.
2. Bir $D$ kümesi ancak ve ancak boş olmayan her açık kümeyle kesişiyorsa yoğundur. $X \setminus \overline{A}$ kümesi, boş olmayan her $U$ açık kümesiyle ancak ve ancak böyle hiçbir $U$ kümesi $\overline{A}$ içinde kalmıyorsa, yani $\operatorname{int} \overline{A} = \varnothing$ ise kesişir.
3. $U$ açık ve boş olmayan bir küme olsun. 1. madde gereğince $A$ ile kesişmeyen, boş olmayan açık bir $V \subseteq U$ vardır; sonra $A'$ ile kesişmeyen, boş olmayan açık bir $V' \subseteq V$ vardır. Böylece $V'$, $A \cup A'$ ile kesişmez. $A$ ile kesişmeyen her küme, $A$'nın bir alt kümesiyle de kesişmez.
:::

::: lean prop:baire-nowhere-dense-balls
:::

Tümevarımla, hiçbir yerde yoğun olmayan kümelerin sonlu bir birleşimi de hiçbir yerde yoğun olmayan bir kümedir. Aşağıda rasyonel sayıların gösterdiği gibi, sayılabilir bir birleşim böyle olmak zorunda değildir.

::: example ex:baire-nowhere-dense (Hiçbir yerde yoğun olmayan kümeler)
1. $\mathbb{R}$ içinde $\mathbb{Z}$ kümesi kapalıdır ve hiçbir aralık içermez. Yani hiçbir yerde yoğun olmayan bir kümedir. Her sonlu küme için de aynısı geçerlidir.
2. $\mathbb{R}^2$ içindeki bir doğru kapalıdır ve hiçbir daire içermez, bu yüzden $\mathbb{R}^2$ içinde hiçbir yerde yoğun olmayan bir kümedir. Doğrunun kendisi olan $\mathbb{R}$ içinde ise bütün doğru hiçbir yerde yoğun olmayan bir küme değildir; yani bu kavram uzaya bağlıdır.
3. $A = \{ 1/n : n \ge 1 \}$ kümesi $\mathbb{R}$ içinde kapalı değildir ve $\overline{A} = A \cup \{0\}$ olur. Bu kapanış hiçbir aralık içermez, bu yüzden $A$ hiçbir yerde yoğun olmayan bir kümedir.
4. Cantor kümesi $C$, $\mathbb{R}$ içinde hiçbir yerde yoğun olmayan bir kümedir. Kapalıdır ve @def:cpt-cantor-set içindeki $C_n$ kümesinin içinde kalır; $C_n$, uzunluğu $3^{-n}$ olan $2^n$ aralığın birleşimidir. Böylece $C$, hiçbir $n$ için uzunluğu $3^{-n}$'den büyük bir aralık içermez, yani hiçbir aralık içermez.
5. $\mathbb{Q}$ kümesinin $\mathbb{R}$ içinde içi boştur, ama $\overline{\mathbb{Q}} = \mathbb{R}$ olduğu için $\mathbb{Q}$ hiçbir yerde yoğun olmayan bir küme değildir. İçin boş olması yetmez: kapanışın içi boş olmalıdır.
6. Bir metrik uzayın tek noktalı bir $\{x\}$ kümesi kapalıdır ve içi $\{x\}$ ya da $\varnothing$'dir. Yani $\{x\}$ ancak ve ancak $x$ uzayın bir yalıtılmış noktası değilse hiçbir yerde yoğun olmayan bir kümedir (@def:mtop-isolated-point).
:::

@fig:baire-cantor-nowhere-dense içindeki resimde, Cantor kümesinin $\tfrac14 = 0.0202\ldots_3$ noktası çevresindeki $B(\tfrac14, 0.06)$ yuvarı, $(\tfrac{7}{27}, \tfrac{8}{27})$ boşluğunu, yani $C$ ile kesişmeyen açık bir aralığı içerir. Burada @prop:baire-nowhere-dense-balls önermesinin 1. maddesi iş başındadır. $C$'nin her noktası çevresindeki her yuvar böyle bir boşluk içerir.

::: figure fig:baire-cantor-nowhere-dense {fig=n3-baire-cantor-nowhere-dense width=0.8}
Üstte: $[0, 1]$ üzerinde Cantor kümesinin beşinci aşaması ve kümenin $\tfrac14$ noktası çevresindeki $B(\tfrac14, 0.06)$ yuvarı (açık renk). Altta: büyütülmüş $[0.17, 0.33]$ penceresi. Üçüncü aşamanın $(\tfrac{7}{27}, \tfrac{8}{27})$ boşluğu (koyu) yuvarın içinde kalır ve Cantor kümesiyle kesişmez.
:::

## Birinci kategoriden kümeler ve rezidüel kümeler

Rasyonel sayılar noktaların sayılabilir bir birleşimidir ve her nokta $\mathbb{R}$ içinde hiçbir yerde yoğun olmayan bir kümedir. Baire, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimine birinci kategoriden küme dedi. İngilizcedeki modern ad (meagre) daha kısadır.

::: definition def:baire-meagre (Birinci kategoriden küme)
$X$ bir metrik uzay olsun. Bir $M \subseteq X$ kümesi, $X$'in hiçbir yerde yoğun olmayan $A_n$ kümelerinin sayılabilir bir $M = \bigcup_{n \ge 1} A_n$ birleşimi ise $M$'ye $X$'in bir **birinci kategoriden küme**si (meagre set) denir; $M$ için $X$ içinde **birinci kategoriden**dir de denir.
:::

::: lean def:baire-meagre
:::

@prop:baire-nowhere-dense-balls önermesinin 3. maddesi gereğince, birinci kategoriden bir kümenin her alt kümesi de birinci kategoridendir. Birinci kategoriden kümelerin sayılabilir bir birleşimi de birinci kategoridendir, çünkü sayılabilir ailelerin sayılabilir bir birleşimi sayılabilir bir ailedir.

::: example ex:baire-meagre (Birinci kategoriden kümeler)
1. $\mathbb{R}$'nin her sayılabilir alt kümesi $\mathbb{R}$ içinde birinci kategoridendir, çünkü her nokta hiçbir yerde yoğun olmayan bir kümedir. Özellikle $\mathbb{Q}$ ve cebirsel sayılar kümesi $\mathbb{R}$ içinde birinci kategoridendir.
2. Cantor kümesi sayılamaz olduğu hâlde (@thm:cpt-cantor-set), hiçbir yerde yoğun olmayan bir küme olarak $\mathbb{R}$ içinde birinci kategoridendir. Yani birinci kategoriden bir kümenin sayılabilir olması gerekmez.
3. $\mathbb{Q}$ kümesi kendi içinde birinci kategoridendir. Her $q$ noktası $\mathbb{Q}$ içinde hiçbir yerde yoğun olmayan bir kümedir, çünkü $\mathbb{Q}$'nun $q$ çevresindeki her yuvarı başka rasyonel sayılar içerir.
4. $\mathbb{Z}$ kümesi kendi içinde birinci kategoriden değildir. $\mathbb{Z}$'nin her noktası yalıtılmıştır, bu yüzden $\mathbb{Z}$'nin boş olmayan her $A$ alt kümesi bir $\{n\}$ açık kümesi içerir ve $A$ hiçbir yerde yoğun olmayan bir küme değildir. $\mathbb{Z}$'nin hiçbir yerde yoğun olmayan tek alt kümesi $\varnothing$'dir.
:::

Küçük bir kümenin tümleyeni büyük bir kümedir.

::: definition def:baire-residual (Rezidüel küme)
$X$ bir metrik uzay olsun. Tümleyeni $X \setminus R$, $X$ içinde birinci kategoriden ise bir $R \subseteq X$ kümesine $X$'in bir **rezidüel küme**si (residual set) denir; $R$ için $X$ içinde rezidüeldir de denir.
:::

::: lean def:baire-residual
:::

Bazı kitaplar rezidüel kümeye “comeagre” der. İrrasyonel sayılar $\mathbb{R}$'nin rezidüel bir kümesini oluşturur, çünkü tümleyenleri olan $\mathbb{Q}$ birinci kategoridendir. Rezidüel kümelerin sayılabilir bir kesişimi rezidüeldir ve rezidüel bir küme içeren her küme rezidüeldir. Rezidüel kümelerin yoğun açık kümelerle bir betimlemesi vardır.

::: proposition prop:baire-residual-dense-open (Yoğun açık kümelerle rezidüel kümeler)
Bir $X$ metrik uzayının bir $R$ kümesi ancak ve ancak $X$'in sayılabilir çoklukta yoğun açık $U_n$ kümesinin $\bigcap_{n} U_n$ kesişimini içeriyorsa rezidüeldir.
:::

::: proof
Her $A_n$ hiçbir yerde yoğun olmayan bir küme olmak üzere $X \setminus R = \bigcup_n A_n$ olsun. @prop:baire-nowhere-dense-balls önermesinin 2. maddesi gereğince $U_n = X \setminus \overline{A_n}$ kümeleri açık ve yoğundur ve şu geçerlidir:
$$ \bigcap_n U_n = X \setminus \bigcup_n \overline{A_n} \subseteq X \setminus \bigcup_n A_n = R . $$
Tersine, her $U_n$ açık ve yoğun olmak üzere $\bigcap_n U_n \subseteq R$ olsun. $F_n = X \setminus U_n$ kümesi kapalıdır. $F_n$ içinde kalan boş olmayan bir açık küme, yoğun $U_n$ kümesiyle kesişmezdi; bu yüzden $F_n$'nin içi boştur ve $F_n$ kendi kapanışı olduğundan hiçbir yerde yoğun olmayan bir kümedir. O zaman $X \setminus R \subseteq \bigcup_n F_n$ olur; bu birleşim birinci kategoriden bir küme olduğundan $X \setminus R$ birinci kategoridendir.
:::

::: lean prop:baire-residual-dense-open
:::

## G-delta ve F-sigma kümeleri

@prop:baire-residual-dense-open önermesindeki kesişimlerin bir adı vardır. Açık kümelerin bir birleşimi açıktır ve açık kümelerin sonlu bir kesişimi açıktır, ama sayılabilir bir kesişim açık olmak zorunda değildir: $(-\tfrac1n, \tfrac1n)$ aralıklarının kesişimi $\{0\}$ kümesidir.

::: definition def:baire-g-delta (G-delta kümesi)
Bir $X$ metrik uzayının bir kümesi, $X$'in sayılabilir çoklukta açık kümesinin kesişimi ise bu kümeye bir **G-delta kümesi** (G-delta set) denir ve $G_\delta$ ile gösterilir.
:::

::: lean def:baire-g-delta
:::

::: definition def:baire-f-sigma (F-sigma kümesi)
Bir $X$ metrik uzayının bir kümesi, $X$'in sayılabilir çoklukta kapalı kümesinin birleşimi ise bu kümeye bir **F-sigma kümesi** (F-sigma set) denir ve $F_\sigma$ ile gösterilir.
:::

::: lean def:baire-f-sigma
:::

Harfler Hausdorff'tan gelir. $G$ harfi, açık bölge anlamına gelen Almanca Gebiet sözcüğünün, $\delta$ ise kesişim anlamına gelen Durchschnitt sözcüğünün baş harfidir. $F$ harfi, kapalı anlamına gelen Fransızca fermé sözcüğünün, $\sigma$ ise birleşim anlamına gelen Summe sözcüğünün baş harfidir. De Morgan kuralları gereğince bir küme ancak ve ancak tümleyeni $F_\sigma$ ise $G_\delta$ kümesidir.

::: example ex:baire-g-delta (G-delta ve F-sigma kümeleri)
1. Her açık küme $G_\delta$ kümesidir ve her kapalı küme $F_\sigma$ kümesidir.
2. Bir metrik uzayın her kapalı $A$ kümesi $G_\delta$ kümesidir, çünkü @cor:mcont-closed-sets sonucunun 2. maddesi gereğince $A = \bigcap_n \{ x : d(x, A) < 1/n \}$ olur. Yani her açık küme $F_\sigma$ kümesidir.
3. $[0, 1)$ aralığı ikisidir de: $[0, 1) = \bigcap_n (-\tfrac1n, 1) = \bigcup_n [0, 1 - \tfrac1n]$.
4. $\mathbb{Q}$ kümesi, $\{q\}$ kapalı kümelerinin birleşimi olarak $\mathbb{R}$ içinde $F_\sigma$ kümesidir. Yani irrasyonel sayılar bir $G_\delta$ kümesi oluşturur: $q \in \mathbb{Q}$ üzerinden alınan $\mathbb{R} \setminus \{q\}$ açık kümelerinin kesişimi.
:::

Yoğun bir $G_\delta$ kümesi olan $G = \bigcap_n U_n$ her metrik uzayda rezidüeldir. Her $U_n$, $G$'yi içerdiğinden yoğundur ve @prop:baire-residual-dense-open uygulanır. $\mathbb{Q}$'nun $\mathbb{R}$'nin bir $G_\delta$ kümesi olmadığının @sec:baire-first-uses kısmındaki ispatı, bir sonraki kısmın teoremini gerektirir.

::: check chk:baire-meagre
1. $\{ m + 1/n : m \in \mathbb{Z}, \ n \ge 1 \}$ kümesi $\mathbb{R}$ içinde hiçbir yerde yoğun olmayan bir küme midir?
2. $x$ ekseni $\mathbb{R}^2$ içinde hiçbir yerde yoğun olmayan bir küme midir? $\mathbb{R}^2$ içinde birinci kategoriden midir?
3. $(0, 1)$ açık aralığını bir $F_\sigma$ kümesi olarak, $[0, 1]$ kapalı aralığını bir $G_\delta$ kümesi olarak yazın.
:::
