---
title: Baire kategori teoremi
source: content/N3-real-analysis/09-baire/02-baire-theorem.md
source_hash: "85b5af9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cmpl-nested kısmındaki ispat, tam bir uzayda iç içe kapalı yuvarlarla, bir dizinin hiçbir terimine eşit olmayan bir nokta kurmuştu. Aynı kuruluş, sayılabilir çoklukta yoğun açık kümenin her birinde yer alan bir nokta verir. Bu, Baire teoremidir.

::: theorem thm:baire-category (Baire kategori teoremi)
$X$ tam bir metrik uzay olsun ve $U_1, U_2, U_3, \dots$ kümeleri $X$'in yoğun açık kümeleri olsun. O zaman $\bigcap_{n \ge 1} U_n$ kesişimi $X$'te yoğundur.
:::

::: proof
$W$, $X$'in boş olmayan bir açık kümesi olsun. $W$ içinde $\bigcap_n U_n$ kümesinin bir noktasını bulacağız. Kapalı yuvar için $\overline{B}(c, r) = \{ x : d(x, c) \le r \}$ yazarız. Bu, çapı en çok $2r$ olan kapalı bir kümedir. Açık $B(c, 2r)$ yuvarı bir $V$ açık kümesinin içindeyse $\overline{B}(c, r) \subseteq V$ olur.

$U_1$ yoğun olduğu için boş olmayan $W$ açık kümesiyle kesişir ve $W \cap U_1$ açık ve boş değildir. Bu yüzden $0 < r_1 \le 1$ olacak biçimde bir $B(c_1, 2r_1)$ açık yuvarı içerir. $B_1 = \overline{B}(c_1, r_1)$ olsun. Böylece $B_1 \subseteq W \cap U_1$ olur.

$n \ge 2$ olsun ve $B_{n-1} = \overline{B}(c_{n-1}, r_{n-1})$ seçilmiş olsun. $B(c_{n-1}, r_{n-1})$ açık yuvarı boş değildir ve açıktır, yoğun $U_n$ kümesiyle kesişir. Bu yüzden $B(c_{n-1}, r_{n-1}) \cap U_n$ açık kümesi boş değildir ve $0 < r_n \le r_{n-1}/2$ olacak biçimde bir $B(c_n, 2r_n)$ açık yuvarı içerir. $B_n = \overline{B}(c_n, r_n)$ olsun. O zaman
$$ B_n \subseteq B_{n-1} \cap U_n , \qquad r_n \le 2^{1-n} . $$ {#eq:baire-nested}

$B_n$ kümeleri boş değildir, kapalıdır ve iç içedir; çapları en çok $2r_n \to 0$ olur. $X$ tam olduğu için Cantor kesişim teoremi (@thm:cmpl-cantor-intersection) gereğince bu kümelerin ortak bir $x$ noktası vardır. Her $n$ için @eq:baire-nested gereğince $x \in B_n \subseteq U_n$ olur, ayrıca $x \in B_1 \subseteq W$ olur. Yani $W$, $\bigcap_n U_n$ ile kesişir. $W$ boş olmayan herhangi bir açık küme olduğundan $\bigcap_n U_n$ yoğundur.
:::

::: lean thm:baire-category
:::

@fig:baire-nested-balls içindeki resim, kuruluşu düzlemde gösterir; burada her $U_n$ bir eğrinin tümleyenidir. Eğriler kapalıdır ve hiçbir daire içermez, bu yüzden tümleyenleri yoğun açık kümelerdir. Her yeni yuvar bir öncekinin içinde yer alır ve bir sonraki eğriyle kesişmez.

::: figure fig:baire-nested-balls {fig=n3-baire-nested-balls width=0.8}
@thm:baire-category ispatı düzlemde; $U_n$, $C_n$ eğrisinin tümleyenidir. (a) $B_1$ yuvarı $C_1$ eğrisiyle kesişmez, içindeki $B_2$ yuvarı da $C_2$ ile kesişmez. (b) (a)'daki kesikli kare, büyütülmüş: $B_3$, $B_2$ içindedir ve $C_3$ ile kesişmez; $B_4$, $B_3$ içindedir ve $C_4$ ile kesişmez. Her yarıçap bir öncekinin yarısından küçüktür, bu yüzden yuvarlar, eğrilerin hiçbirinin üzerinde olmayan tek bir noktaya doğru daralır.
:::

İspat iki varsayımı da gerektirir. Tam olmayan $\mathbb{Q}$ uzayında $U_q = \mathbb{Q} \setminus \{q\}$ kümeleri açıktır ve $\mathbb{Q}$ içinde hiçbir rasyonel sayı yalıtılmış olmadığı için yoğundur. Bu kümeler sayılabilir çokluktadır ve kesişimleri boştur. İspat kümelerin sayılabilir çoklukta olmasını da gerektirir: $\mathbb{R}$ içinde, her $x$ gerçek sayısı için bir tane olmak üzere $\mathbb{R} \setminus \{x\}$ yoğun açık kümelerinin kesişimi boştur.

## Denk biçimler

Teoremin birkaç biçimi vardır. Bunlar @thm:baire-category teoreminden ve @prop:baire-residual-dense-open önermesinden çıkar.

::: corollary cor:baire-category (Baire kategori teoreminin biçimleri)
$X$ boş olmayan tam bir metrik uzay olsun.

1. $X$'in her rezidüel kümesi $X$ içinde yoğundur. Özellikle boş değildir.
2. $X$'in boş olmayan hiçbir açık kümesi $X$ içinde birinci kategoriden değildir. Özellikle $X$ kendi içinde birinci kategoriden değildir.
3. Her $F_n$ kapalı olmak üzere $X = \bigcup_{n \ge 1} F_n$ ise $\bigcup_n \operatorname{int} F_n$ açık kümesi $X$ içinde yoğundur. Özellikle en az bir $F_n$ kümesinin içi boş değildir.
:::

::: proof
1. @prop:baire-residual-dense-open gereğince rezidüel bir küme, yoğun açık kümelerin bir $\bigcap_n U_n$ kesişimini içerir. @thm:baire-category gereğince bu kesişim yoğundur ve onu içeren her küme de yoğundur. Boş olmayan bir uzayın yoğun bir alt kümesi boş değildir.
2. $U$ açık, boş olmayan ve birinci kategoriden olsun. O zaman $X \setminus U$ rezidüeldir, dolayısıyla 1. madde gereğince yoğundur. Ama boş olmayan $U$ açık kümesiyle kesişmez ve bu, yoğunluğuyla çelişir.
3. $A_n = F_n \setminus \operatorname{int} F_n$ kümesi, $F_n$ ile $X \setminus \operatorname{int} F_n$ kapalı kümesinin kesişimi olarak kapalıdır. İçi boştur: $A_n$ içindeki bir açık küme $F_n$ içindedir, dolayısıyla $\operatorname{int} F_n$ içindedir, ama aynı zamanda $\operatorname{int} F_n$ ile kesişmez. Yani her $A_n$ hiçbir yerde yoğun olmayan bir kümedir. $V$, $X \setminus \overline{\bigcup_n \operatorname{int} F_n}$ açık kümesi olsun. $V$'nin her noktası bir $F_n$ içindedir ve hiçbir $\operatorname{int} F_n$ içinde değildir, yani bir $A_n$ içindedir. Böylece $V \subseteq \bigcup_n A_n$ birinci kategoridendir ve 2. madde gereğince $V = \varnothing$ olur. Bu, $\bigcup_n \operatorname{int} F_n$ kümesinin yoğun olduğunu söyler.
:::

::: lean cor:baire-category
:::

Uygulamaların çoğunun kullandığı biçim 3. maddedir. Sayılabilir çoklukta kapalı kümeyle örtülen tam bir uzayda, bu kümelerden birinin içinde kalan bir yuvar vardır. Sonraki kısımlardaki uygulamalar $F_n$ kapalı kümelerini $n$ sayısını içeren bir sınırla seçer; sonra 3. madde, bu sınırın geçerli olduğu bir yuvar verir.

## Baire uzayları

@thm:baire-category teoreminin sonucu yalnızca açık kümelerden ve yoğun kümelerden söz eder. Bu sonuç tam olmayan bazı uzaylarda da geçerlidir ve bir ad alır.

::: definition def:baire-space (Baire uzayı)
Bir $X$ metrik uzayında yoğun açık kümelerin her sayılabilir kesişimi $X$ içinde yoğunsa $X$'e bir **Baire uzayı** (Baire space) denir.
:::

::: lean def:baire-space
:::

Yani @thm:baire-category, her tam metrik uzayın bir Baire uzayı olduğunu söyler. @prop:baire-residual-dense-open ve @cor:baire-category ispatları yalnızca bu özelliği kullanır, bu yüzden bu sonuç boş olmayan her Baire uzayında geçerlidir.

::: example ex:baire-spaces (Baire uzayları)
1. $\mathbb{R}^n$ uzayları, düzgün uzaklıkla $C[a, b]$ (@cor:cmpl-continuous-functions), Bölüm 7'deki Banach uzayları ve bu uzayların kapalı alt kümeleri tamdır (@thm:cmpl-closed-subspace). Dolayısıyla Baire uzaylarıdır.
2. Yukarıda gösterildiği gibi, $\mathbb{Q}$ uzayı bir Baire uzayı değildir. Kendi içinde birinci kategoridendir (@ex:baire-meagre).
3. $|x - y|$ uzaklığıyla $(0, 1)$ aralığı tam değildir. $h(t) = \tan(\pi t - \tfrac{\pi}{2})$ dönüşümü, $\mathbb{R}$ üzerine sürekli, tersi de sürekli olan birebir ve örten bir dönüşümdür. Her iki yönde de açık kümeleri açık kümelere, yoğun kümeleri yoğun kümelere götürür. Bu yüzden $\mathbb{R}$ bir Baire uzayı olduğundan $(0, 1)$ de bir Baire uzayıdır.
:::

3\. örnek, Baire özelliğinin açık kümelerin bir özelliği olduğunu, tamlığın ise metriğe bağlı olduğunu gösterir. [@kechris1995] kitabının Bölüm 1'inde ispatlanan bir Alexandroff teoremi, tam bir metrik uzayın her $G_\delta$ alt kümesi üzerinde, açık kümeleri aynı olan tam bir metrik bulunduğunu söyler. Yani böyle her küme bir Baire uzayıdır.

## Kategori ve büyüklük

Baire'in dilinde, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimi birinci kategoridendir, böyle olmayan bir küme ise ikinci kategoridendir. Teorem, boş olmayan tam bir uzayın kendi içinde ikinci kategoriden olduğunu söyler; adı da buradan gelir. Birinci kategoriden bir küme küçük, rezidüel bir küme büyüktür; bu, saymayla ölçülen büyüklükten farklı bir anlamdır. Cantor kümesi sayılamazdır ve birinci kategoridendir. Bölüm 13 üçüncü bir anlam tanıtır: sıfır ölçülü kümeler. Bu iki anlam uyuşmaz; Oxtoby'nin kitabı bunları karşılaştırır [@oxtoby1980].

::: check chk:baire-theorem
1. @thm:baire-category ispatında neden $B(c_n, r_n)$ açık yuvarları değil de $B_n$ kapalı yuvarları kullanılır?
2. $n \ge 1$ için $F_n = [\tfrac1n, 1]$ olsun, ayrıca $F_0 = \{0\}$ alınsın. Bu kapalı kümeler $[0, 1]$ aralığını örter. Bunlardan hangilerinin içi boş değildir?
3. $|m - n|$ uzaklığıyla $\mathbb{N}$ kümesi bir Baire uzayı mıdır?
:::
