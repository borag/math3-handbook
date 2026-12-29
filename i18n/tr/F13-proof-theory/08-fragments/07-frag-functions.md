---
title: Her düzey ne kadar hızlı büyür
source: content/F13-proof-theory/08-fragments/07-frag-functions.md
source_hash: "2f09d789"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{I}\Sigma_1$'in ispatlanabilir biçimde tam fonksiyonları ilkel özyinelemeli fonksiyonlardır ve her biri, $k$ bir sayı olmak üzere bir $F_k$'nin altındadır. $\mathsf{PA}$ için sınırlar, $\alpha < \varepsilon_0$ olan $F_\alpha$'lardır (@thm:ptot-classification). Aradaki düzeyler için cevap nedir? Her yeni tümevarım düzeyi kuleye bir $\omega$ daha koyar. Bu kısımda bunu ispatlıyoruz ve bir tek üs bile yitirmiyoruz.

## Teorem

$e_0 = \omega$ ve $e_{k + 1} = \omega^{e_k}$ olsun. Demek ki $e_1 = \omega^\omega$ ve $e_2 = \omega^{\omega^\omega}$'dır; $\varepsilon_0$ da $e_k$'lerin supremumudur.

::: theorem thm:frag-classification ($\mathsf{I}\Sigma_n$'nin ispatlanabilir biçimde tam fonksiyonları) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 1$ olsun. Bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu için aşağıdakiler denktir.

1. $f$, $\mathsf{I}\Sigma_n$'de ispatlanabilir biçimde tamdır.
2. $f$'yi hesaplayan bir program ve bir $\alpha < e_{n - 1}$ kodu vardır; öyle ki her $x$ için $x$ girdisi üzerindeki çalışma süresi en çok $F_\alpha(x + 1)$'dir.

$\mathsf{I}\Sigma_n \vdash \mathrm{Tot}(\bar{e})$ ise $e$ programının kendisi için böyle bir $\alpha$ vardır. $\varepsilon_0$'ın altındaki bir $\alpha$ kodu için $F_\alpha$ fonksiyonu, ancak ve ancak $\alpha < e_{n - 1}$ ise $\mathsf{I}\Sigma_n$'de ispatlanabilir biçimde tamdır.
:::

$n = 1$ için $e_0 = \omega$'nın altındaki kodlar sayılardır ve yine ilkel özyinelemeli fonksiyonları elde ederiz. Bütün düzeyler birlikte @thm:ptot-classification teoremini verir, çünkü $\varepsilon_0$'ın altındaki her kod bir $e_{n - 1}$'in altındadır.

::: example ex:frag-levels (Dört fonksiyon ve düzeyleri)

- $F_3$ ilkel özyinelemelidir, dolayısıyla $\mathsf{I}\Sigma_1$ onun tam olduğunu ispatlar.
- $F_\omega$, Ackermann fonksiyonu gibi büyür. $e_0 = \omega \le \omega < \omega^\omega = e_1$ olduğundan $\mathsf{I}\Sigma_2$'de ispatlanabilir biçimde tamdır, $\mathsf{I}\Sigma_1$'de değildir.
- $F_{\omega^2}$ çok daha büyüktür, ama $\omega^2 < \omega^\omega$'dır. Demek ki $\mathsf{I}\Sigma_2$ yeter. $k$ bir sayı olmak üzere bütün $F_{\omega^k}$'ler $\mathsf{I}\Sigma_2$'dedir.
- $F_{\omega^\omega}$, $\mathsf{I}\Sigma_2$'de ispatlanabilir biçimde tam değildir, çünkü $\omega^\omega = e_1$'dir. $\mathsf{I}\Sigma_3$'tedir, çünkü $\omega^\omega < e_2$'dir.
:::

@fig:frag-functions resmin bütününü gösterir.

::: figure fig:frag-functions {fig=f13-frag-functions width=1.0}
Kulelerde kesilmiş hızlı büyüyen hiyerarşi. Her kutuda, yanındaki teorinin tam olduğunu ispatladığı, altındaki teorinin ise ispatlamadığı fonksiyonlar vardır. İndisi sınırdaki kule olan fonksiyon bir sonraki kutuya aittir.
:::

## Daha iyi bir yükseklikle tümevarım

Üst sınırın planı @sec:ptot-classification kısmınınkidir: ispat için bir ad, kesmelerin elenmesi, yanlışlar yolu. Ama @sec:gent-names kısmının adları kesin bir cevap için fazla büyüktür. Orada her tümevarım aksiyomu kendi başına bir kesme formülüdür ve kesme rankı bütün sembolleri sayar. $\mathsf{I}\Sigma_2$'deki bir ispat için bu, herhangi bir yükseklikte bir kule verebilir. Üç yerde üs kazanırız.

1. *Sonsuz dallı hesaba geçmeden önce serbest kesmeleri kaldırırız.* O zaman bütün kesme formüllerinin en çok $n$ niceleyicisi vardır.
2. *Niceleyicisiz formülleri eşitlik olarak yazarız.* O zaman rankta yalnızca niceleyiciler sayılır.
3. *Sondan bir adım önce dururuz.* Literaller üzerindeki kesmeler kalabilir, çünkü bir yanlışlar yolunda onlara karar verebiliriz.

Ayrıntılar şöyledir. @prop:frag-signs gereğince $\Sigma_n$'deki ya da $\Pi_n$'deki bir formülü, bir eşitliğin ya da değillemesinin önünde, her biri bir değişkenli ve sırayla değişen en çok $n$ niceleyiciyle yazabiliriz. $\Phi$ bu formüllerin kümesi olsun. @def:frag-free-cut tanımına uyar. Şimdi $\mathsf{I}\Sigma_n$'nin $\mathrm{Tot}(\bar{e})$'yi ispatladığını varsayalım. @thm:frag-free-cut gereğince, bütün formülleri $\Phi$'de olan ve sonu
$$ \exists s \, R(v, s) $$ {#eq:frag-run-equation}
olan bir $d$ türetimi vardır; burada $v$ serbest bir değişkendir ve $R(v, s)$, $\mathrm{Run}(\bar{e}, v, s)$'ye denk bir eşitliktir. $\wedge$ ve $\vee$ kuralları $d$'de geçmez. $d$'de yalnızca sonlu sayıda fonksiyon sembolü geçer. Demek ki bu sembollerle kurulan kapalı bir terimin değeri, kodunun ilkel özyinelemeli bir fonksiyonudur. Her seferinde bir türetimle ve onun gerektirdiği bütün sembollerle çalışabilmemizin nedeni budur.

Sonsuz dallı hesapta, kapalı terimlerin yerine sayı terimleri konmuş olarak, $\Phi$'nin kapalı formülleri vardır. Bir aksiyom, doğru bir literali olan bir sekuenttir. Kurallar $\forall$ için ω-kuralı, $\exists$ için bir sayılı kural, kesme ve yinelemedir. $A$'nın niceleyicilerinin sayısı için $\operatorname{rk}(A)$ yazarız.

::: lemma lem:frag-names (Tümevarım kurallı türetimler için adlar) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$d$ yukarıdaki gibi ve yüksekliği $k \ge 1$ olsun. $t_0 = \omega \cdot k$ ve $t_{i + 1} = 2^{t_i}$ koyun (@exr:onot-two-power). Her $x$ sayısı için, $x$'te ilkel özyinelemeli, son sekuenti $\exists s \, R(x, s)$ ve ordinali $t_n$ olan bir $h(x)$ adı vardır. Adların son kuralları, son sekuentleri, ordinalleri ve parçaları ilkel özyinelemelidir, @thm:gent-names onlar için geçerlidir ve $h(x)$'in üstündeki her kesme bir literal üzerindedir.
:::

::: proof
@def:gent-names tanımının adlarını bazı değişikliklerle kullanırız. $\mathsf{T}(A)$, $\mathsf{Comb}(A)$, $\mathsf{Ind}(B)$, $\mathsf{And}$ ve $\mathsf{Or}^i$ adları gerekmez. $\mathsf{Id}(A)$ önceki gibidir: bir literal için bir aksiyomdur, çünkü $A$ ya da $\neg A$ doğrudur; ayrıca $o(\mathsf{Id}(A)) = 2 \operatorname{rk}(A)$'dır.

*Sonlu türetimler.* $d_1$, $d$'nin yüksekliği $k_1$ olan bir parçası olsun ve $\sigma$ serbest değişkenlere sayılar versin. $\mathsf{F}(d_1, \sigma)$ adının ordinali $\omega \cdot k_1$'dir. $d_1$'in son kuralı bir niceleyici kuralı, bir kesme ya da bir aksiyomsa son kural ve parçalar @lem:gent-finite lemmasındaki gibidir. Şimdi bu, yüksekliği $k_2 < k_1$ olan $d_2$ öncüllü, $\Gamma$ yan formüllü, $A(y)$ formüllü ve $t$ terimli bir tümevarım kuralı olsun. $m$, $t$'nin değeri olsun. O zaman $\mathsf{F}(d_1, \sigma)$'nın son kuralı, parçası $\mathsf{J}(m)$ olan bir yinelemedir. Burada $\mathsf{J}(j)$, her $j$ sayısı için son sekuenti $\Gamma\sigma, \neg A(0), A(j)$ olan yeni bir addır. Şöyle tanımlarız:

- $\mathsf{J}(0)$'ın son kuralı, parçaları ve ordinali $\mathsf{Id}(A(0))$'ınkilerdir;
- $\mathsf{J}(j + 1)$'in son kuralı, parçaları $\mathsf{J}(j)$ ve $\mathsf{F}(d_2, \sigma[y := j])$ olan, $A(j)$ üzerinde bir kesmedir.

İkinci parçanın son sekuenti $\Gamma\sigma, \neg A(j), A(j + 1)$'dir, dolayısıyla kesme doğrudur. $j \ge 1$ için şunu koyun:
$$ o(\mathsf{J}(j)) = \omega \cdot k_2 + 2 n + j . $$ {#eq:frag-ladder-height}
Bu, $o(\mathsf{J}(j - 1))$'den ve $\omega \cdot k_2$'den büyüktür. Ayrıca $\omega \cdot (k_2 + 1)$'den, dolayısıyla $\omega \cdot k_1$'den küçüktür. Demek ki ordinaller her addan parçalarına düşer.

*İşlemler.* Terslenme ve indirgeme @def:gent-names tanımınınkilerdir. İndirgemede $C$, $\forall$ ile başlar ya da doğru bir literaldir. Durum (c) ortaya çıkmaz: $\operatorname{End}(h_1)$'de doğru bir literal varsa bu $\neg C$ değildir, dolayısıyla durum (a) uygulanır. Eleme için daha küçük bir ordinal alırız. $\lambda$ bir limit ya da $\lambda = 0$ olmak üzere $\alpha = \lambda + m$ için $4^\alpha = 2^{\lambda + 2 m}$ olsun ve $o(\mathsf{E} h) = 4^{o(h)}$ koyun. Bir kesmede $h$'nin parçalarının ordinalleri, bir $\gamma < o(h)$ için en çok $\gamma$'dır. $4^\gamma \oplus 4^\gamma < 4^{o(h)}$ gerekir. $\gamma = \lambda + m$ ise @exr:onot-two-power gereğince
$$ 4^\gamma \oplus 4^\gamma = 2^{\lambda + 2 m + 1} < 2^{\lambda + 2 (m + 1)} = 4^{\gamma + 1} \le 4^{o(h)} . $$ {#eq:frag-four-power}
@thm:gent-names ispatının öbür bütün parçaları olduğu gibi kalır.

*Ad.* $\Phi$'deki formüllerin en çok $n$ niceleyicisi vardır. Demek ki $c(\mathsf{F}(d, \sigma)) = n + 1$, kesmelerin rankları için iyi bir sınırdır. $h(x)$, önünde $n$ tane $\mathsf{E}$ sembolü olan $\mathsf{F}(d, [v := x])$ olsun. Her sembol $c$'yi 1 azaltır. Demek ki $c(h(x)) = 1$'dir ve $h(x)$'in üstündeki bütün kesme formüllerinin rankı 0'dır. $\mathsf{F}(d, [v := x])$'in ordinali $t_0$'dır. Bu bir limittir, $t_i$ kuvvetleri de öyledir. Limitler için $4^{t_i} = 2^{t_i}$'dir. Demek ki $o(h(x)) = t_n$.
:::

$t_n$ ne kadar büyüktür? $n = 1$ için $t_1 = 2^{\omega \cdot k} = \omega^k$ elde ederiz. Genel olarak $2^\alpha \le \omega^\alpha$'dır. Demek ki $t_i < e_i$, $t_{i + 1} < e_{i + 1}$'i gerektirir ve $t_1 = \omega^k < \omega^\omega = e_1$'dir. $n \ge 1$ için, bir $\delta$ ile $t_n = \omega^\delta$'dır ve $t_n < e_n = \omega^{e_{n - 1}}$, $\delta < e_{n - 1}$'i verir.

::: example ex:frag-height-two ($\mathsf{I}\Sigma_2$'de bir ispat)
$d$'nin yüksekliği 5 ve $n = 2$ olsun. O zaman $t_0 = \omega \cdot 5$, $t_1 = \omega^5$ ve $t_2 = 2^{\omega^5} = \omega^{\omega^4}$'tür. Demek ki $\delta = \omega^4$'tür ve çalışma süresi, bir $c$ sayısı için $F_{\omega^4 + c}$ ile sınırlanacaktır. Daha uzun bir ispat yalnızca 4 ve $c$ sayılarını değiştirir. Kule büyümez.
:::

::: proof {of=thm:frag-classification}
*Bir ispattan bir sınıra.* $\mathsf{I}\Sigma_n \vdash \mathrm{Tot}(\bar{e})$ olsun ve $h(x)$'i @lem:frag-names lemmasından alın. @lem:ptot-false-path lemmasındaki gibi $h(x)$'ten yukarı, son sekuentlerinde doğru literal bulunmayan ve yanlış literaller dışında yalnızca $\exists s \, R(x, s)$ formülü bulunan adlar boyunca çıkarız. Son kurala bakın.

- Bir aksiyom olanaksızdır, bir ω-kuralı da öyle, çünkü sekuentin hiçbir formülü $\forall$ ile başlamaz.
- Bir yinelemede biricik parçaya gidin.
- Bir $L$ literali üzerindeki bir kesmede, $L$ ile $\neg L$'nin yanlış olanını içeren parçaya gidin. Literallerin doğruluğuna karar verilebilir, bu yüzden bu kesmeleri kaldırmamız gerekmez.
- $\exists$ için $s$ sayılı bir adımda $R(x, s)$'ye bakın. Doğruysa durun. Çalışmanın $s$ kodunu bulduk. Yanlışsa biricik parçaya gidin.

Ordinaller düşer, dolayısıyla yol biter ve yalnızca bir çalışmayla bitebilir. @lem:ptot-false-path lemmasının 3. maddesindeki akıl yürütme gereğince, yoldaki ordinaller $g$ için denetimli azalan bir dizi olacak biçimde ilkel özyinelemeli bir $g$ vardır. Dizi $t_n = \omega^\delta$'dan başlar ve bütçesi, $x$'te ilkel özyinelemeli olan $h(x)$ kodudur. @eq:ptot-length gereğince yolun uzunluğu, bir $r$ sayısı ve ilkel özyinelemeli bir $q$ fonksiyonu için şundan küçüktür:
$$ H_{\omega^{\delta + r}}(q(x)) = F_{\delta + r}(q(x)) $$ {#eq:frag-path-length}
$s$ kodu ve çalışma süresi, @thm:ptot-classification ispatındaki gibi, $x$'in ve bu uzunluğun ilkel özyinelemeli fonksiyonlarıyla sınırlıdır. Demek ki çalışma süresi, sınırlarının kodları sonlu olan ilkel özyinelemeli fonksiyonların ve bir $F_{\delta + r}$'nin bir bileşkesiyle sınırlıdır. @lem:ptot-bounds ispatı böyle sınırları birleştirir ve en büyük koda yalnızca bir sayı ekler. $\delta$, $e_{n - 1}$'in altındadır ve $e_{n - 1}$ bir limittir. Demek ki $\alpha < e_{n - 1}$ olan bir $F_\alpha(x + 1)$ sınırı elde ederiz.

*Bir sınırdan bir ispata, $n = 1$.* Şimdi $\alpha$ bir sayıdır ve $F_\alpha$ ilkel özyinelemelidir. Demek ki programın $F_\alpha(x + 1)$ adımdan sonraki çıktısı olan $f(x)$, $x$'in ilkel özyinelemeli bir fonksiyonudur. @cor:frag-primitive-recursive gereğince $\mathsf{I}\Sigma_1$'de ispatlanabilir biçimde tamdır.

*Bir sınırdan bir ispata, $n \ge 2$.* Aşağıda @lem:frag-ti içinde, $\mathsf{I}\Sigma_n$'nin her $\alpha < e_{n - 1}$ için $F_\alpha$'nın tam olduğunu ispatladığını gösteririz. Daha kesin olarak, her $x$ için $\hat{\omega}^{\bar\alpha}$'dan $x$ sayısıyla yapılan Hardy yürüyüşünün bittiğini ispatlar. @thm:ptot-classification ispatındaki saatli programın gerektirdiği yalnızca budur. O program $f$'yi hesaplar ve $\mathsf{I}\Sigma_n$'de ispatlanabilir biçimde tamdır.

*$F_\alpha$ fonksiyonları.* $\alpha < e_{n - 1}$ ise $F_\alpha$ ispatlanabilir biçimde tamdır; bu, $n = 1$ için @prop:ptot-primitive-recursive gereğince, $n \ge 2$ için @lem:frag-ti gereğince böyledir. Şimdi $F_\alpha$ ispatlanabilir biçimde tam olsun. O zaman onun için bir programın çalışma süresi, $\beta < e_{n - 1}$ olmak üzere en çok $F_\beta(x + 1)$'dir. Bir adımda bir yazmaç en çok 1 büyür. Demek ki çıktı en çok girdi ile sürenin toplamıdır. Bütün büyük $x$'ler için @eq:ptot-shift ve @thm:ptot-domination şunu verir:
$$ F_\alpha(x) \le x + F_\beta(x + 1) \le x + F_{\beta + 1}(x) \le F_{\beta + 1}(F_{\beta + 1}(x)) \le F_{\beta + 2}(x) . $$
$\alpha \ge e_{n - 1}$ ise $\beta + 2 < \alpha$'dır ve @thm:ptot-domination gereğince $F_\alpha$, $F_{\beta + 2}$'ye baskındır. Bu bir çelişkidir. Demek ki $\alpha < e_{n - 1}$.
:::

## Bir niceleyici eksiğiyle tırmanmak

Geriye $\mathsf{I}\Sigma_n$'de ne kadar sonlu ötesi tümevarım olduğunu göstermek kalır. Bölüm 4'te sıçrama $\mathrm{TI}(\alpha, A')$'yü $\mathrm{TI}(\omega^\alpha, A)$'ya çevirdi. Her sıçramanın bedeli bir niceleyicidir ve şimdi elimizde yalnızca $n$ tane vardır. Bu yüzden sayarız.

::: lemma lem:frag-ti (Parçalarda sonlu ötesi tümevarım) {lean="none: Mathlib has no fragments of arithmetic"}

1. $m \ge 1$ ve $A(x)$ $\Pi_m$'de olsun. Her $k$ sayısı için $\mathsf{I}\Sigma_m$, $\mathrm{TI}(\omega^k, A)$'yı ispatlar.
2. $m \ge 1$ ve $A(x)$ $\Pi_m$'de olsun. $A'$ sıçraması her parçada $\Pi_{m + 1}$'dir ve $\mathsf{I}\Sigma_m$, bütün $\alpha$ kodları için $\mathrm{TI}(\alpha, A') \rightarrow \mathrm{TI}(\omega^\alpha, A)$'yı ispatlar.
3. $n \ge 2$ ve $\alpha < e_{n - 1}$ olsun. O zaman $\mathsf{I}\Sigma_n$, $\hat{\omega}^{\bar\alpha}$'dan başlayan Hardy yürüyüşünün her başlangıç sayısı için bittiğini ispatlar. Demek ki $F_\alpha$, $\mathsf{I}\Sigma_n$'de ispatlanabilir biçimde tamdır.
:::

::: proof

1. $\mathrm{Prog}(A)$'yı varsayalım. $A'(k)$'yi, yani her $\eta$ için şunu gösteririz: $A$, $\eta$'nın altında sağlanıyorsa $\eta + \omega^k$'nin altında da sağlanır. Bu, teorinin dışında $k$ üzerinde bir tümevarımdır. $k = 0$ için bu, $\mathrm{Prog}(A)$'dır. $A'(k)$'nin ispatlandığını varsayalım ve $A$, $\eta$'nın altında sağlansın. $B(j)$ şu olsun:
$$ \forall \zeta \; \bigl( \zeta \prec \eta + \omega^k \cdot j \rightarrow A(\zeta) \bigr) . $$ {#eq:frag-block-induction}
   $B(0)$ sağlanır ve $\eta + \omega^k \cdot j$ yeri için $A'(k)$ gereğince $B(j)$ formülü $B(j + 1)$'i gerektirir. $B$ $\Pi_m$'dir, çünkü yeni niceleyicisi $A$'nın birinci bloğuna katılır. Demek ki @thm:frag-induction-least gereğince $\mathsf{I}\Sigma_m$'de onun için tümevarım vardır. $\eta + \omega^{k + 1}$'in altındaki her kod bir $\eta + \omega^k \cdot j$'nin altındadır. Bu, $A'(k + 1)$'dir. $\eta = 0$ için $\mathrm{TI}(\omega^k, A)$'yı elde ederiz. @ex:gent-omega-square içinde bunlar $k = 2$ için adımlardır.
2. @eq:gent-jump içinde $A'(\xi)$ sıçraması, iki $\Pi_m$ formülü arasındaki bir koşullu önermenin önünde $\forall \eta$'dır. Birincisinin değillemesi $\Sigma_m$'dir. Bir $\Pi_m$ ve bir $\Sigma_m$ formülünün tikel evetlemesi $\Pi_{m + 1}$'dir. Bunu görmek için niceleyicileri öne taşıyın. Önce $\Pi_m$ formülünün $\forall$ bloğunu alın. Sonra onun $\exists$ bloğunu $\Sigma_m$ formülünün birinci bloğuyla birlikte alın ve böyle sürdürün. @lem:gent-jump ispatı olağan tümevarımı bir kez, @eq:frag-block-induction gibi, ama $\omega^k$ yerine $\omega^{\xi'}$ bulunan bir formül için kullanır. Bu formül $\Pi_m$'dir. Kodlar hakkındaki öbür olgular $\mathsf{PRA}$'nın teoremleridir.
3. $W(a)$, her $x$ için $\hat{\omega}^a$'dan $x$ sayısıyla yapılan Hardy yürüyüşünün bittiğini, yani $\forall x \, \exists i \; \operatorname{cd}(\hat{\omega}^a, x, i) = 0$ olduğunu söylesin. Bu bir $\Pi_2$ formülüdür.

   *$W$ ilerleyicidir.* $\mathsf{I}\Sigma_1$'de akıl yürütür ve @lem:ptot-graph lemmasını kullanırız. $F_0(x) = x + 1$ olduğundan $W(0)$ sağlanır. $a$ bir limitse $x$ sayısı için $W(a[x])$, $x$ için $W(a)$'yı verir. $a = b + 1$ ise $F_b$'nin birbiri ardına $x + 1$ değerine ihtiyacımız vardır. $j$ üzerinde $\Sigma_1$ tümevarımıyla, ilk $j$ değerin ve sürenin bir listesinin kodu vardır. Bu, her adımda $W(b)$'yi kullanır. Demek ki $W(b + 1)$ sağlanır.

   *Sıçramalar.* $W_0 = W$ olsun ve $W_{j + 1}$, $W_j$'nin sıçraması olsun. Madde 2 gereğince $W_j$ $\Pi_{2 + j}$'dir, dolayısıyla $W_{n - 2}$ $\Pi_n$'dir. Madde 1 gereğince $\mathsf{I}\Sigma_n$, her $k$ için $\mathrm{TI}(\omega^k, W_{n - 2})$'yi ispatlar. Şimdi madde 2 ile $n - 2$ kez aşağı inin. Her adım ordinalin altına bir $\omega$ koyar. Sonunda, tepesinde $\omega^k$ olan $n - 2$ tane $\omega$ sembolünden oluşan $\beta$ kuleleri için $\mathrm{TI}(\beta, W)$ elde ederiz. $n = 2$ için bunlar $\omega^k$'lerin kendileridir. $\alpha + 1 < e_{n - 1}$ olduğundan bu kulelerden biri $\alpha + 1$'in üstündedir. $W$ ilerleyici olduğundan $W(\bar\alpha)$ çıkar.
:::

::: example ex:frag-omega-two ($\mathsf{I}\Sigma_2$'de $F_{\omega^2}$)
$W$'yi yukarıdaki ispattan alın. $n = 2$ için sıçrama yoktur. $W$ formülünün kendisi $\Pi_2$'dir ve $\mathsf{I}\Sigma_2$'de $\Pi_2$ formülleri için tümevarım vardır. $W$, $\eta$'nın altındaki bütün kodlar için sağlansın. O zaman $W(\eta)$, $W(\eta + 1)$ ve sonrakiler sağlanır. Bir tümevarımla $W$, $\eta + \omega$'nın altında sağlanır. İkinci bir tümevarımla bütün $j$'ler için $\eta + \omega \cdot j$'nin altında, dolayısıyla $\eta + \omega^2$'nin altında sağlanır. $\eta = 0$ için $\omega^2$'nin altında sağlanır, dolayısıyla $W(\omega^2)$ sağlanır, çünkü $W$ ilerleyicidir. Demek ki $F_{\omega^2}$ tamdır ve aynı sınıftan, iç içe iki tümevarım yeter.

$\omega^\omega$ için “bütün $k$'ler için $W$, $\omega^k$'nin üstünden sıçrayabilir” ifadesine ve $k$ üzerinde bir tümevarıma ihtiyacımız olurdu. Bu ifade bütün $k$'ler için $W'(k)$'dir ve $W'$ $\Pi_3$'tür. $\mathsf{I}\Sigma_2$ burada durur, $\mathsf{I}\Sigma_3$ ise sürdürür. Teorem gereğince bu, ispatın bir zayıflığı değildir.
:::

Üst sınır, bir kesme formülündeki her niceleyici için bir üstel öder. Alt sınır, sınıfta bulunan ve $W$ formülünün gerektirmediği her niceleyici için bir üstel kazanır. İki taraf $e_{n - 1}$'de buluşur.

::: check chk:frag-functions

1. $F_{\omega^{\omega + 1}}$'in tam olduğunu ispatlayan ilk $\mathsf{I}\Sigma_n$ hangisidir?
2. Yüksekliği 3 olan bir türetim için $t_0, t_1, t_2, t_3$'ü hesaplayın.
3. Elemede neden $2^{o(h)}$ değil, $4^{o(h)}$ kullanırız?
4. $d$'de hâlâ $n + 1$ niceleyicili bir formül üzerinde serbest bir kesme bulunduğunu varsayalım. O zaman ispat hangi sınırı verir?
:::
