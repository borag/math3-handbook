---
title: "Analitik kümeler ve filizler"
source: content/N15-several-complex-variables/08-analytic-sets/02-aset-definition.md
source_hash: "f88427c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açık bir $\Omega$ kümesindeki bir sıfırlar kümesinin, $\Omega$'nın her noktasının yakınında denklemlere ihtiyacı vardır. Denklemler noktadan noktaya değişebilir.

::: definition def:aset-analytic (Analitik küme) {lean="none: Mathlib has no analytic subsets of complex space"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. Bir $A \subseteq \Omega$ alt kümesine, her $a \in \Omega$ noktasının, sonlu sayıda $f_1, \dots, f_m \in \mathcal{O}(U)$ fonksiyonuyla aşağıdaki eşitliği sağlayan açık bir $U \subseteq \Omega$ komşuluğu varsa, $\Omega$'da bir **karmaşık analitik küme** (complex analytic set) denir:
$$ A \cap U = \{z \in U : f_1(z) = \dots = f_m(z) = 0\} . $$ {#eq:aset-local-equations}
:::

Bundan sonra *analitik küme* deriz. Betimsel kümeler teorisi kitapları bu sözcükleri başka bir şey için, Borel kümelerinin sürekli görüntüleri için kullanır.

$a$ noktası yalnızca $A$'yı değil, $\Omega$'yı dolaşır. Demek ki $A$, $\Omega$ içinde kapalıdır: $a \notin A$ için $f_j$'lerden en az biri $a$'da $0$ değildir ve $a$ yakınında da $0$ değildir. $\{(z, 0) : |z| < 1\}$ kümesi, $\mathbb{C}^2$'nin $|z| < 1$ açık kümesinde analitiktir. $\mathbb{C}^2$'de analitik değildir, çünkü orada kapalı değildir. $\emptyset$ ve $\Omega$ kümeleri, $1$ ve $0$ fonksiyonlarıyla, analitiktir.

Sonlu birleşimler ve kesişimler için denklemlerin çarpımlarını ve topluluklarını alırız: $A \cap U$, $f_i$'lerle ve $B \cap U$, $g_j$'lerle veriliyorsa bütün $f_ig_j$'ler birlikte $(A \cup B) \cap U$'yu verir. $\mathcal{O}(\Omega)$'daki sonsuz çoklukta fonksiyonun ortak sıfırları da, @cor:wprp-families gereğince, bir analitik kümedir. Analitik kümelerin sonsuz kesişimleri için bkz. @exr:aset-intersection. Biholomorf dönüşümler analitik kümeleri analitik kümelere götürür.

## Kümelerin filizleri ve idealleri

$\mathbb{C}^n$'nin iki alt kümesi $x$'in bir komşuluğunda uyuşuyorsa $x$'te *filizleri* aynıdır. $A$'nın $x$'teki filizi için $A_x$ yazarız. Filizler için birleşim, kesişim ve kapsama sözcükleri anlamlıdır. Bu bölümde bir $A_x$ filizi her zaman $x$'in bir komşuluğundaki bir analitik kümenin filizidir. $x \notin A$ ise filiz boştur. Şunu koyarız:

$$ \mathcal{I}(A_x) = \{f \in \mathcal{O}_{n, x} : f = 0 \text{, şu küme üzerinde: } A \text{, şu noktanın yakınında: } x\} . $$ {#eq:aset-ideal}

Bu bir idealdir. Ancak ve ancak $A_x$ boşsa halkanın tamamıdır. Öteki yönde, $I \subseteq \mathcal{O}_{n, x}$ bir ideal olsun. @thm:wprp-noetherian gereğince sonlu sayıda $f_1, \dots, f_m$ üreteci vardır. $\mathcal{V}(I)$, $f_1 = \dots = f_m = 0$ kümesinin $x$'teki filizi olsun. Başka üreteçler $x$ yakınında bunların bileşimleridir, bunlar da onların; dolayısıyla aynı filizi verirler. $I$'nın öteki bütün elemanları bu filiz üzerinde sıfırdır.

::: lemma lem:aset-dictionary (Filizler ve idealler) {lean="none: rests on thm:wprp-noetherian"}
$A_x, B_x$ analitik kümelerin filizleri ve $I, J \subseteq \mathcal{O}_{n, x}$ idealler olsun.

1. $\mathcal{V}(\mathcal{I}(A_x)) = A_x$'tir. Demek ki $A_x \subseteq B_x$ ancak ve ancak $\mathcal{I}(B_x) \subseteq \mathcal{I}(A_x)$ ise geçerlidir.
2. $\mathcal{I}(A_x \cup B_x) = \mathcal{I}(A_x) \cap \mathcal{I}(B_x)$'tir.
3. $\mathcal{V}(I + J) = \mathcal{V}(I) \cap \mathcal{V}(J)$ ve $\mathcal{V}(I \cap J) = \mathcal{V}(IJ) = \mathcal{V}(I) \cup \mathcal{V}(J)$'dir.
4. $\sqrt{I} \subseteq \mathcal{I}(\mathcal{V}(I))$ ve $\mathcal{V}(\sqrt{I}) = \mathcal{V}(I)$'dır.
:::

::: proof
1. Tanım gereğince bir $I$ ideali için $A_x = \mathcal{V}(I)$'dır ve $I \subseteq \mathcal{I}(A_x)$'tir. Demek ki $\mathcal{V}(\mathcal{I}(A_x)) \subseteq \mathcal{V}(I) = A_x$'tir. Öteki kapsama geçerlidir, çünkü $\mathcal{I}(A_x)$'in sonlu sayıda üreteci $x$ yakınında $A$ üzerinde sıfırdır. $\mathcal{I}(B_x) \subseteq \mathcal{I}(A_x)$ ise $A_x = \mathcal{V}(\mathcal{I}(A_x)) \subseteq \mathcal{V}(\mathcal{I}(B_x)) = B_x$'tir. Karşıtı @eq:aset-ideal tanımı gereğince doğrudur.
2. Bir filiz bir birleşim üzerinde, ancak ve ancak iki parçanın her biri üzerinde sıfırsa sıfırdır.
3. $I$ ve $J$'nin üreteçleri birlikte $I + J$'yi üretir. Bu, birinci formülü verir. $IJ \subseteq I \cap J \subseteq I$'dan $\mathcal{V}(I) \cup \mathcal{V}(J) \subseteq \mathcal{V}(I \cap J) \subseteq \mathcal{V}(IJ)$ elde ederiz. Üreteçlerin çarpımları $IJ$'yi üretir, dolayısıyla $\mathcal{V}(IJ) = \mathcal{V}(I) \cup \mathcal{V}(J)$'dir.
4. $f^N \in I$ ise $\mathcal{V}(I)$ üzerinde $f^N = 0$'dır, dolayısıyla orada $f = 0$'dır. Bu, kapsamadır ve $\mathcal{V}(I) \subseteq \mathcal{V}(\sqrt{I})$ verir. Öteki kapsama $I \subseteq \sqrt{I}$'dan çıkar.
:::

4\. maddedeki kapsama bir eşitliktir. Bu, @sec:aset-nullstellensatz kısmının teoremidir ve @sec:aset-parametrization kısmındaki bütün çalışmayı gerektirir.

::: definition def:aset-irreducible (İndirgenemez filiz) {lean="none: rests on def:aset-analytic"}
$A_x$, bir analitik kümenin boş olmayan bir filizi olsun. Analitik kümelerin $B_x \ne A_x$ ve $C_x \ne A_x$ filizleriyle $A_x = B_x \cup C_x$ ise $A_x$ *indirgenebilirdir*. Değilse ona bir **analitik kümenin indirgenemez filizi** (irreducible germ of an analytic set) denir.
:::

::: proposition prop:aset-components (Bir filizin indirgenemez bileşenleri) {lean="none: rests on thm:wprp-noetherian"}
$A_x$, bir analitik kümenin boş olmayan bir filizi olsun.

1. $A_x$ ancak ve ancak $\mathcal{I}(A_x)$ bir asal ideal ise indirgenemezdir.
2. Hiçbiri bir başkasını içermeyen indirgenemez $A^i$ filizleriyle $A_x = A^1 \cup \dots \cup A^s$'dir. $A^i$ filizleri sıraları farkıyla tek türlü belirlidir.
:::

::: proof
1. $\mathcal{I}(A_x)$ asal olsun ve $B_x, C_x \ne A_x$ ile $A_x = B_x \cup C_x$ olsun. @lem:aset-dictionary gereğince $\mathcal{I}(A_x)$'te olmayan $f \in \mathcal{I}(B_x)$ ve $g \in \mathcal{I}(C_x)$ vardır. Ama $fg$, $A_x$ üzerinde sıfırdır ve bu bir çelişkidir. Tersine, $A_x$ indirgenemez ve $fg \in \mathcal{I}(A_x)$ olsun. O zaman $A_x$, $A_x \cap \mathcal{V}(f)$ ile $A_x \cap \mathcal{V}(g)$'nin birleşimidir. Demek ki ikisinden en az birine eşittir ve $f$ ya da $g$, $\mathcal{I}(A_x)$'tedir. Filiz boş değildir, dolayısıyla $1 \notin \mathcal{I}(A_x)$'tir.
2. *Varlık.* $A_x$'in indirgenemez filizlerin sonlu bir birleşimi olmadığını varsayalım. O zaman indirgenebilirdir, $A_x = B_x \cup C_x$'tir ve parçalardan en az biri böyle bir birleşim değildir, ayrıca daha küçüktür. Bunu yineler ve her biri öncekinden küçük filizlerin sonsuz bir dizisini elde ederiz. Bunların idealleri, ideallerin sonsuz bir kesin artan dizisini oluşturur ve @thm:wprp-noetherian bunu dışlar. Sonlu bir birleşimde, bir başkasının içinde olan her filizi atarız. *Teklik.* $A_x = B^1 \cup \dots \cup B^r$ böyle ikinci bir birleşim olsun. O zaman $A^i$, $A^i \cap B^j$ filizlerinin birleşimidir, dolayısıyla bir $j$ için $A^i \subseteq B^j$'dir. Aynı biçimde bir $l$ için $B^j \subseteq A^l$'dir. Demek ki $A^i \subseteq A^l$'dir, dolayısıyla $l = i$ ve $A^i = B^j$'dir.
:::

$A^i$'ler $A_x$'in *indirgenemez bileşenleridir*. @fig:aset-germs içinde görüldüğü gibi $x$ noktasına bağlıdırlar.

::: figure fig:aset-germs {fig=n15-aset-germs width=1.0 panels=2}
$(w^2 - z^3)(z - 1) = 0$'ın gerçek noktaları ve kümenin noktaları çevresinde üç küçük disk. Üç noktadaki filizler birbirinden farklıdır: bir sivri nokta, bir haç ve pürüzsüz bir eğrinin bir parçası.
:::

::: example ex:aset-germs (Bir kümenin üç filizi)
$A$, $\mathbb{C}^2$'de $(w^2 - z^3)(z - 1) = 0$ kümesi olsun. @fig:aset-germs onun gerçek noktalarını gösterir.

*$0$'da* küme $w^2 = z^3$ sivri noktalı eğrisidir. @eq:aset-cusp gereğince bir $f$ filizi ancak ve ancak $f(t^2, t^3) = 0$ ise $\mathcal{I}(A_0)$'dadır. Demek ki $\mathcal{I}(A_0)$, $\mathcal{O}_2 \to \mathcal{O}_1$, $f \mapsto f(t^2, t^3)$ halka homomorfizmasının çekirdeğidir. $\mathcal{O}_1$ halkasının sıfır böleni yoktur, dolayısıyla çekirdek bir asal idealdir. Filiz indirgenemezdir.

*$(1, 1)$'de* küme, $z = 1$ doğrusu ile $w = z^{3/2}$ grafiğinin birleşimidir; burada $z^{3/2}$, $1$'deki değeri $1$ olan daldır. Filizin iki bileşeni vardır.

*$(\frac14, \frac18)$'de* küme $w = z^{3/2}$ grafiğidir. Bir $f$ filizi ancak ve ancak $f(z, z^{3/2}) = 0$ ise idealdedir. Demek ki ideal, yine bir çekirdek olarak, asaldır. Filiz indirgenemezdir.
:::

## Düzenli noktalar

::: definition def:aset-regular (Düzenli nokta) {lean="none: rests on def:hsev-submanifold"}
$A$, $\Omega$'da bir analitik küme olsun. $x \in A$'nın, $A \cap U$ bir $k \ge 0$ için $k$ boyutlu bir karmaşık altmanifold olacak biçimde açık bir $U \subseteq \Omega$ komşuluğu varsa $x$'e bir **analitik kümenin düzenli noktası** (regular point of an analytic set), burada $A$'nın düzenli noktası denir. $A$'nın öteki noktaları *tekildir*. Bu iki küme için $\operatorname{Reg} A$ ve $\operatorname{Sing} A$ yazarız.
:::

$\operatorname{Reg} A$ kümesi $A$ içinde açıktır. @fig:aset-germs içinde tekil noktalar $0$ ve iki $(1, \pm 1)$ noktasıdır.

$k$ sayısı yalnızca $A$'ya ve $x$'e bağlıdır. @prop:hsev-equations ve @thm:hsev-inverse gereğince $x$ yakınında, $x$'teki değerleri $0$ olan öyle $\zeta_1, \dots, \zeta_n$ koordinatları vardır ki $A$, $x$ yakınında $\zeta_{k + 1} = \dots = \zeta_n = 0$ kümesidir. Bir kuvvet serisi bu küme üzerinde, ancak ve ancak terimlerinin her biri $\zeta_{k + 1}, \dots, \zeta_n$'den birini içeriyorsa sıfırdır. Demek ki

$$ \mathcal{I}(A_x) = (\zeta_{k + 1}, \dots, \zeta_n) , \qquad \mathcal{O}_{n, x}/\mathcal{I}(A_x) \cong \mathcal{O}_k . $$ {#eq:aset-regular-ideal}

@cor:wprp-dimension gereğince $\mathcal{O}_k$ halkasının [[krull-dimension|boyutu]] $k$'dir. Bu, $k$'yi belirler ve tekil noktalarda boyutun tanımı için bir ipucudur. Formül düzenli bir noktadaki filizin indirgenemez olduğunu da gösterir: $\mathcal{O}_k$'nin sıfır böleni yoktur.

Özdeşlik teoreminin analitik kümeler için bir biçimi vardır. Onu aşağıdaki hemen hemen her ispatta kullanırız.

::: lemma lem:aset-identity (Altmanifoldlar üzerinde özdeşlik teoremi) {lean="none: rests on thm:hsev-identity"}
$B$, $\Omega$'da bir analitik küme ve $M \subseteq \Omega$, $\Omega$'da kapalı olması gerekmeyen, bağlantılı bir karmaşık altmanifold olsun. $B$, $M$'nin boş olmayan açık bir alt kümesini içeriyorsa $M \subseteq B$'dir.
:::

::: proof
$M_1$, $M$'nin, $M$'deki bir komşuluğu $B$'nin içinde olan bütün noktalarının kümesi olsun. Açıktır ve boş değildir. $y \in M$, $M_1$'in kapanışında olsun. $y$ yakınında $B$ kümesi $f_1 = \dots = f_m = 0$ denklemleriyle verilir. $\varphi : G \to M$, küçük bir $G$ yuvarı ile, $y$'nin $M$'deki bir komşuluğunun holomorf bir parametrelemesi olsun. $f_j \circ \varphi$ fonksiyonları $G$'nin boş olmayan açık bir alt kümesi üzerinde sıfırdır, dolayısıyla @thm:hsev-identity gereğince $G$ üzerinde sıfırdır. O hâlde $y \in M_1$'dir. Demek ki $M_1$, $M$ içinde kapalıdır ve $M$ bağlantılı olduğundan $M_1 = M$'dir.
:::

Bağlantılı $M = \Omega$ alın. Bir $\Omega$ bölgesinde bir yuvar içeren bir analitik küme bütün $\Omega$'dır.

::: check chk:aset-definition
1. $A = \{(\frac1m, 0) : m = 1, 2, \dots\}$ olsun. $A$'nın $\{(z, w) : z \ne 0\}$'da analitik olduğunu gösterin. $A \cup \{0\}$, $\mathbb{C}^2$'de analitik midir?
2. $w(z^2 - w^3) = 0$'ın $0$'daki filizinin indirgenemez bileşenlerini bulun. $0$'ın düzenli nokta olduğu bileşen hangisidir?
:::
