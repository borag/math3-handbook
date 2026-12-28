---
title: Analitik kümeler için ağaçlar
source: content/F9-forcing/11-descriptive-determinacy/03-dsdt-trees.md
source_hash: "e9198d70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Analitik bir küme bir ağaçla verilir. Bu yüzden kümeyle ilgili sorular, sonlu dizilerle ilgili sorulara dönüşür. Bu kısım, sayılabilir seçimle birlikte ZF'yi kullanır.

## Bir noktanın üzerindeki ağaç

$T$, $\omega \times \omega$ üzerinde bir ağaç olsun. $x \in \mathcal{N}$ için yalnızca $x$'e uyan ikinci koordinatları tutarız:

$$ T_x = \{t \in \omega^{<\omega} : (x \restriction \operatorname{len}(t), \, t) \in T\} . $$ {#eq:dsdt-section-tree}

Bu, $\omega$ üzerinde bir ağaçtır. Hiç dalı olmayan bir ağaca *iyi temelli* denir. Bu, ağaç üzerindeki “$t$, $s$'nin öz genişlemesidir” bağıntısının iyi temelli olduğunu söylemekle aynıdır: genişlemelerden oluşan sonsuz bir zincir bir daldır.

::: lemma lem:dsdt-tree-form (Normal biçim)
Bir $A \subseteq \mathcal{N}$ kümesi, ancak ve ancak $\omega \times \omega$ üzerinde $a$'dan karar verilebilen ve aşağıdaki koşulu sağlayan bir $T$ ağacı varsa $\Sigma^1_1(a)$ kümesidir:
$$ x \in A \iff T_x \text{ ağacının bir dalı vardır} . $$ {#eq:dsdt-tree-form}
Dolayısıyla $A$, ancak ve ancak şu özellikte böyle bir ağaç varsa $\Pi^1_1(a)$ kümesidir: ancak ve ancak $T_x$ iyi temelli ise $x \in A$ olur. Kalın yazılı sınıflar için aynısı keyfî ağaçlarla doğrudur.
:::

::: proof
Bir $y$ gerçek sayısı, ancak ve ancak bütün $n$ için $(x \restriction n, y \restriction n) \in T$ ise, yani ancak ve ancak $(x, y) \in [T]$ ise $T_x$'in bir dalıdır. Bu, @def:dsdt-lightface tanımıdır.
:::

::: example ex:dsdt-trees (İki ağaç)
*Kapalı bir küme.* $F \subseteq \mathcal{C}$, ardışık iki bir içermeyen bit dizilerinin kümesi olsun. Bir dizinin $F$'de olmadığı sonlu sayıda bite bakarak görülür, bu yüzden $F$ kapalıdır. Ağacı, $1, 1$ bloğunu içermeyen sonlu dizilerden oluşur. $0$ ile $4$ arasındaki düzeylerde $1, 2, 3, 5, 8$ düğümü vardır. Bunlar Fibonacci sayılarıdır: $0$ ile biten bir düğümün iki çocuğu, $1$ ile biten bir düğümün bir çocuğu vardır.

*Sonsuz çoklukta bir.* @ex:dsdt-infinitely-many içindeki $P$ kümesi kapalı değildir. Tanıklara ihtiyacımız var. $y$, bir bulunan yerlerin bir listesi olsun: $y_0 < y_1 < \dots$ ve bütün $i$ için $x(y_i) = 1$. $T$ ağacı, uzunluğu $n$ olan bir $(s, t)$ ikilisini, $t_0 < t_1 < \dots < t_{n - 1}$ ise ve $t_i < n$ olan her $i$ için $s(t_i) = 1$ ise içerir. $x$'te sonsuz çoklukta bir varsa $T_x$'in bir dalı vardır. $x$'te $m$ yerinden sonra birler yoksa $T_x$'in hiçbir $y$ dalı yoktur, çünkü $y_{m + 1} > m$ yanlış olan bir iddiadır. Ama $T_x$ sonsuzdur. Her $n$ için $(n, n + 1, \dots, 2n - 1)$ dizisini içerir, çünkü bu iddialar $n$ uzunluğunda henüz kontrol edilmemiştir. Demek ki $P$'nin dışındaki bir noktanın üzerindeki ağacın keyfî uzunlukta düğümleri olabilir ve ağaç yine de iyi temelli olabilir.
:::

## İyi temelli ağaçlar ve iyi sıralamalar

İyi temelli ağaçlar iyi sıralamalara dönüştürülebilir. $s, t \in \omega^{<\omega}$ için, $s$, $t$'nin öz genişlemesi ise ya da $s$ ile $t$ bir $i < \operatorname{len}(s), \operatorname{len}(t)$ yerinde farklı ve böyle ilk yerde $s_i < t_i$ ise $s <_{\mathrm{KB}} t$ olsun. Bu, *Kleene-Brouwer sıralaması*dır. $\omega^{<\omega}$ kümesinin bir tam sıralamasıdır. Boş dizi onun en büyük elemanıdır.

::: lemma lem:dsdt-kb (Kleene ve Brouwer)
$\omega$ üzerindeki bir $T$ ağacı, ancak ve ancak $<_{\mathrm{KB}}$, $T$'nin bir iyi sıralaması ise iyi temellidir.
:::

::: proof
$x$ bir dal ise $x \restriction 0, x \restriction 1, \dots$ azalan bir dizidir. Tersine, $T$'de $t^0 >_{\mathrm{KB}} t^1 >_{\mathrm{KB}} \dots$ olsun. $t^1$'den itibaren diziler boş değildir ve ilk terimleri artmaz. Bu yüzden bir yerden sonra ilk terim sabittir; ona $x_0$ diyelim. Bu yerden sonra dizilerin en çok biri $(x_0)$ dizisinin kendisidir. Bu yüzden bir yerden sonra ikinci terimler vardır, bunlar artmaz ve sabitleşir; bu sabite $x_1$ diyelim. Bu şekilde devam ederiz. Her $n$ için hemen hemen bütün $t^i$ dizileri $(x_0, \dots, x_{n - 1})$ dizisini genişletir, bu yüzden bu dizi $T$'dedir. Demek ki $x$, $T$'nin bir dalıdır.
:::

::: proposition prop:dsdt-wo (İyi sıralamaların kodları)
$x \in \mathcal{N}$ için $m <_x n$, $x(\langle m, n \rangle) = 1$ anlamına gelsin. Şu küme $\Pi^1_1$'dir:
$$ \mathrm{WO} = \{x \in \mathcal{N} : \ <_x \text{ bağıntısı şu kümenin bir iyi sıralamasıdır: } \omega\} $$ {#eq:dsdt-wo}
Her koanalitik gerçek sayı kümesi, sürekli bir $f : \mathcal{N} \to \mathcal{N}$ için $f^{-1}(\mathrm{WO})$ kümesidir. Dolayısıyla $\mathrm{WO}$ analitik değildir ve Borel değildir.
:::

::: proof
“$<_x$, $\omega$'nın bir tam sıralamasıdır” önermesi aritmetiktir. Ayrıca her $y \in \mathcal{N}$ için $y(n + 1) <_x y(n)$ yanlış olacak şekilde bir $n$ varsa, bu bir iyi sıralamadır. @prop:dsdt-closure gereğince bu $\Pi^1_1$'dir.

$A$ koanalitik ve $T$, @lem:dsdt-tree-form ile verilen ağacı olsun. $s_0, s_1, \dots$, $\omega^{<\omega}$ kümesinin tekrarsız bir listesi olsun. $x \in \mathcal{N}$ için $\omega$'yı şöyle sıralarız: önce $s_m \in T_x$ olan $m$ sayıları, $s_m$ dizilerinin $<_{\mathrm{KB}}$ sırasıyla gelir. Onlardan sonra bütün diğer sayılar alışılmış sıralarıyla gelir. $f(x)$ bu sıralamanın kodu olsun. Bu sıralama, ancak ve ancak $T_x$ iyi temelli ise, yani ancak ve ancak $x \in A$ ise bir iyi sıralamadır. $f(x)$'in bir değerini bulmak için $x$'in yalnızca sonlu sayıda terimine ihtiyacımız vardır, bu yüzden $f$ süreklidir.

$\mathrm{WO}$ analitik olsaydı her koanalitik küme analitik olurdu. @thm:dsdt-analytic-not-borel içindeki $D$ kümesinin tümleyeni analitik değildir.
:::

Demek ki bu doğal küme, koanalitik bir kümenin olabileceği kadar karmaşıktır.

## Ayırma

Ayrık iki analitik kümenin arasında bir Borel kümesi vardır (@fig:dsdt-separation).

::: theorem thm:dsdt-lusin-separation (Lusin ayırma teoremi)
$A$ ve $B$ ayrık analitik gerçek sayı kümeleri olsun. O zaman $A \subseteq C$ ve $B \cap C = \emptyset$ olacak şekilde bir $C$ Borel kümesi vardır.
:::

::: proof
$A' \subseteq C$ ve $B' \cap C = \emptyset$ ise $C$, $A'$ kümesini $B'$ kümesinden *ayırır* deriz. $S$ ve $T$, @lem:dsdt-tree-form içindeki gibi $A$ ve $B$ için ağaçlar olsun. Aynı uzunluktaki $(s, u) \in \omega^{<\omega} \times \omega^{<\omega}$ için $A_{s, u}$, $S$'nin $u \subseteq y$ olan bir $(x, y)$ dalının bulunduğu $x \in [s]$ noktalarının kümesi olsun. $B_{s, u}$ kümesini $T$ ile aynı şekilde tanımlayın.

*Parçalar.* $A' = \bigcup_i A'_i$ ve $B' = \bigcup_j B'_j$ sayılabilir birleşimler olsun ve bütün $i, j$ için bir $C_{i, j}$ Borel kümesi $A'_i$ kümesini $B'_j$ kümesinden ayırsın. O zaman $\bigcup_i \bigcap_j C_{i, j}$, $A'$ kümesini $B'$ kümesinden ayırır. Dolayısıyla hiçbir Borel kümesi $A'$ kümesini $B'$ kümesinden ayırmıyorsa, öyle $i$ ve $j$ vardır ki hiçbir Borel kümesi $A'_i$ kümesini $B'_j$ kümesinden ayırmaz.

*İki dal.* Hiçbir Borel kümesinin $A$'yı $B$'den ayırmadığını varsayalım. $A = A_{\emptyset, \emptyset}$ olur ve $A_{s, u}$, $k, m \in \omega$ için $A_{s^\frown k, u^\frown m}$ kümelerinin birleşimidir. Aynısı $B$ için de geçerlidir. Böylece adım adım öyle $x, y, x', y' \in \mathcal{N}$ buluruz ki her $n$ için hiçbir Borel kümesi $A_{x \restriction n, y \restriction n}$ kümesini $B_{x' \restriction n, y' \restriction n}$ kümesinden ayırmaz. Bu parçaların hiçbiri boş değildir, çünkü öyle olsaydı $\emptyset$ ya da $\mathcal{N}$ onları ayırırdı. Boş olmayan bir $A_{s, u}$ parçası için $(s, u) \in S$ olur. Bu yüzden $(x, y)$, $S$'nin bir dalıdır ve $x \in A$ olur. Aynı şekilde $x' \in B$ olur.

*Son.* $A \cap B = \emptyset$ olduğundan $x \ne x'$ olur. $n$, $x \restriction n \ne x' \restriction n$ olacak kadar büyük olsun. O zaman açık ve kapalı $[x \restriction n]$ kümesi $A_{x \restriction n, y \restriction n}$ kümesini $B_{x' \restriction n, y' \restriction n}$ kümesinden ayırır. Bu bir çelişkidir.
:::

::: figure fig:dsdt-separation {fig=f9-dsdt-separation width=0.85}
$A$ içinde, $B$ dışında kalan bir $C$ Borel kümesi (kesikli çizgi). Böyle bir $C$ olmasaydı iki parça dizisi $x \ne x'$ noktalarına büzülürdü. Ama ayrık temel kümeler (noktalı çizgi) küçük parçaları ayırır.
:::

::: theorem thm:dsdt-suslin (Suslin teoremi)
Bir gerçek sayı kümesi, ancak ve ancak hem analitik hem koanalitik ise Boreldir.
:::

::: proof
Bir Borel kümesi @prop:dsdt-closure gereğince $\boldsymbol{\Delta}^1_1$'dir. $A$ ve tümleyeni analitik olsun. Onları ayıran bir $C$ Borel kümesi $A$'yı kapsar ve tümleyenin hiçbir noktasını içermez. Demek ki $C = A$ olur.
:::

Bu, **Suslin teoremi**dir (Suslin's theorem). Bir kümenin aşağıdan sayılabilir sayıda adımla betimlenmesi, biri “evet” ve biri “hayır” için olmak üzere iki tanık aramasıyla aynı şeydir. Bunu hesaplanabilir kümelerle karşılaştırın: bir sayı kümesi, ancak ve ancak küme ve tümleyeni programlarla listelenebiliyorsa hesaplanabilirdir.

## Mükemmel kümeler

Bir $P \subseteq \mathcal{N}$ kümesi kapalıysa, boş değilse ve yalıtılmış noktası yoksa bu kümeye *mükemmel* denir. Bir gerçek sayı kümesi sayılabilirse ya da mükemmel bir alt kümesi varsa, bu kümenin **mükemmel küme özelliği** (perfect set property) vardır.

$f : \mathcal{C} \to \mathcal{N}$ sürekli ve birebir olsun. $\mathcal{C}$ uzayı kompakttır (@thm:tych-cantor-cube). Bu yüzden $f$, $\mathcal{C}$'den kapalı bir kümeye bir homeomorfizmadır ve bu küme mükemmeldir. Tersine, her mükemmel küme böyle bir görüntü içerir, çünkü her $P \cap [s]$ parçasını tekrar tekrar daha küçük iki parçaya bölebiliriz. Demek ki mükemmel bir alt kümesi olan bir kümenin $2^{\aleph_0}$ elemanı vardır.

::: theorem thm:dsdt-perfect-set (Mükemmel küme teoremi)
Her sayılamaz analitik gerçek sayı kümesinin mükemmel bir alt kümesi vardır.
:::

::: proof
$A$ sayılamaz olsun; $T$ onun bir ağacı, $A_{s, u}$ kümeleri de son ispattaki parçalar olsun. $A_{s, u}$ sayılamaz ise bir $(s, u) \in T$ düğümüne *büyük* deriz. Boş düğüm büyüktür.

*Bölünme.* $(s, u)$ büyük olsun. Aynı uzunlukta ve $s' \ne s''$ olan iki büyük $(s', u')$ ve $(s'', u'')$ düğümünün onu genişlettiğini gösterelim. Yalnızca sayılabilir sayıda düğüm vardır. Bu yüzden bütün sayılabilir $A_{t, v}$ parçalarının $N$ birleşimi sayılabilirdir. $A_{s, u}$ sayılamaz olduğundan $A_{s, u} \setminus N$ içinde farklı iki $x, x'$ noktası vardır. $(x, y)$ ve $(x', y')$, $T$'nin $u \subseteq y$ ve $u \subseteq y'$ olan dalları olsun. $n > \operatorname{len}(s)$, $x \restriction n \ne x' \restriction n$ olacak kadar büyük olsun. $(x \restriction n, y \restriction n)$ düğümü büyüktür, çünkü parçası $x$'i içerir ve $x \notin N$ olur. Aynısı $(x' \restriction n, y' \restriction n)$ için de geçerlidir.

*Mükemmel ağaç* (@fig:dsdt-perfect). Bütün sonlu $e$ bit dizileri için büyük $p_e = (s_e, u_e)$ düğümleri seçeriz. $p_\emptyset$ boş düğüm olsun. $p_e$ elimizdeyse, $p_{e^\frown 0}$ ve $p_{e^\frown 1}$, bütün düğüm ikililerinin sabit bir listesinde $p_e$'yi yukarıdaki gibi bölen ilk ikili olsun. $z \in \mathcal{C}$ için $p_{z \restriction n}$ düğümleri birbirini genişletir ve birleşimleri $T$'nin bir $(x, y)$ dalıdır. $f(z) = x$ olsun. O zaman $f(z) \in A$ olur. $z$ ve $z'$ ilk kez $n$ yerinde farklıysa, $s_{z \restriction (n + 1)}$ ve $s_{z' \restriction (n + 1)}$ aynı uzunlukta farklı dizilerdir, bu yüzden $f(z) \ne f(z')$ olur. $z$'nin ilk $n$ biti $f(z)$'nin en az $n$ terimini belirler, bu yüzden $f$ süreklidir. Demek ki $f(\mathcal{C})$, $A$'nın mükemmel bir alt kümesidir.
:::

::: figure fig:dsdt-perfect {fig=f9-dsdt-perfect width=0.85}
Gölgede mükemmel bir ağaç. Her büyük düğüm, birinci koordinatları farklı olan iki büyük düğüme bölünür. İnce düğümlerin parçaları sayılabilirdir ve ispat onlara hiç girmez.
:::

Demek ki hiçbir analitik küme süreklilik hipotezine bir karşı örnek değildir.

::: check chk:dsdt-trees
1. $\{x \in \mathcal{C} : x_{n + 1} \ge x_n \text{ her sayı için: } n\}$ kapalı kümesinin ağacını $3$ düzeyine kadar çizin. $n$ düzeyinde kaç düğüm vardır?
2. $(0)$, $(0, 5)$, $(1)$, $(0, 2, 7)$ ve $\emptyset$ dizilerini $<_{\mathrm{KB}}$ sırasına koyun.
3. $A$ ve $B$ kümeleri koanalitik ve ayrıktır. @thm:dsdt-lusin-separation ispatının hangi adımı onlar için başarısız olur?
4. @thm:dsdt-perfect-set ispatında, sayılabilir kümelerin sayılabilir birleşimlerinin sayılabilir olduğunu nerede kullanırız?
:::
