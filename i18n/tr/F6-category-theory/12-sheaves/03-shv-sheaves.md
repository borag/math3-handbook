---
title: "Demetler"
source: content/F6-category-theory/12-sheaves/03-shv-sheaves.md
source_hash: "bef30663"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım demetleri örtüler üzerindeki iki koşulla tanımlar ve bu koşulları tek bir eşitleyici olarak yazar. Yerel bir koşulu olan fonksiyonların demet oluşturduğunu gösterir, koşulların her birini bozan ön demetler verir ve ayrık uzaylar, Sierpiński uzayı ve sonlu uzaylar üzerindeki demetleri betimler.

## Yerellik ve yapıştırma

Bir $U$ açık kümesinin bir [[open-cover|örtü]]sü, bir $I$ kümesiyle indislenen ve birleşimi $U$ olan bir $U_i$ açık küme ailesidir. Bir $s_i \in F(U_i)$ kesit ailesi, @eq:shv-compatible koşulundaki gibi her $i, j \in I$ için $s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$ olduğunda uyumludur.

::: definition def:shv-sheaf (Demet)
Bir $X$ uzayı üzerindeki bir $F$ ön demetine, her $U$ açık kümesi ve $U$'nun $U_i$ açık kümeleriyle her örtüsü için şu iki koşul sağlandığında **demet** (sheaf) denir:

1. (yerellik) her $i$ için $s|_{U_i} = t|_{U_i}$ olan iki $s, t \in F(U)$ kesiti eşittir;
2. (yapıştırma) her uyumlu $s_i \in F(U_i)$ ailesi için, öyle bir $s \in F(U)$ kesiti vardır ki her $i$ için $s|_{U_i} = s_i$ olur.

İkinci koşula **yapıştırma aksiyomu** (gluing axiom) denir. $X$ üzerindeki demetler, $\mathsf{PSh}(X)$'in $\mathsf{Sh}(X)$ tam alt kategorisini oluşturur. Bir değişmeli grup demeti, bir küme demeti olan bir değişmeli grup ön demetidir.
:::

::: lean def:shv-sheaf
:::

Yerellik, yapıştırma aksiyomundaki $s$ kesitini tek kılar. Boş kümenin, $I = \varnothing$ olan boş örtüsü vardır. Bu örtünün tek bir ailesi, yani boş ailesi vardır ve o aile uyumludur. Bu yüzden yerellik $F(\varnothing)$'nin en çok bir elemanı olduğunu, yapıştırma ise en az bir elemanı olduğunu söyler. Bir demette $F(\varnothing)$ tek noktalı bir kümedir.

$U$'nun kendisini içeren bir örtü hiçbir koşul getirmez. $U_k = U$ ise $s|_{U_k} = s$ olur, yani yerellik sağlanır. Uyumlu bir aile $s = s_k$ kesitine yapışır, çünkü $s_k|_{U_i} = s_k|_{U_k \cap U_i} = s_i|_{U_k \cap U_i} = s_i$.

## Eşitleyici

$U$'nun $U_i$ açık kümeleriyle bir örtüsünü sabitleyin. $e$ bir kesiti her $U_i$'ye kısıtlasın; $p$ ve $q$ ise bir ailenin $i$ ve $j$ indisli bileşenlerini $U_i \cap U_j$'ye kısıtlasın:
$$ F(U) \xrightarrow{e} \prod_{i \in I} F(U_i) \rightrightarrows \prod_{(i, j) \in I \times I} F(U_i \cap U_j) , \qquad p((s_k)_k)_{ij} = s_i|_{U_i \cap U_j} , \quad q((s_k)_k)_{ij} = s_j|_{U_i \cap U_j} . $$ {#eq:shv-equalizer}

::: theorem thm:shv-equalizer (Eşitleyici olarak demet koşulu)
$X$ üzerindeki bir $F$ ön demeti, ancak ve ancak her açık kümenin her örtüsü için @eq:shv-equalizer içindeki $e$ dönüşümü $p$ ile $q$'nun bir eşitleyicisi ise (@def:lim-equalizer) bir demettir.
:::

::: proof
@eq:shv-restriction gereğince $p(e(s))_{ij} = (s|_{U_i})|_{U_i \cap U_j} = s|_{U_i \cap U_j} = q(e(s))_{ij}$ olur, yani $p \circ e = q \circ e$. @prop:lim-set gereğince $p$ ile $q$'nun $\mathsf{Set}$ içindeki bir eşitleyicisi, $p(t) = q(t)$ olan $t$ ailelerinin, yani uyumlu ailelerin kümesinin içermesidir. Bu yüzden $e$, ancak ve ancak bu kümeye birebir örten bir fonksiyon ise bir eşitleyicidir. $e$, ancak ve ancak örtü için yerellik sağlanıyorsa birebirdir ve görüntüsü, ancak ve ancak yapıştırma sağlanıyorsa uyumlu ailelerin kümesidir.
:::

::: lean thm:shv-equalizer
:::

@fig:shv-equalizer içindeki resim eşitleyiciyi çizer ve onu span uzayı üzerindeki bir örtü için test eder.

::: figure fig:shv-equalizer {fig=f6-shv-equalizer width=0.95}
Eşitleyici olarak demet koşulu. Solda: $U$'nun $U_i$ açık kümeleriyle bir örtüsü için $e \colon F(U) \to \prod F(U_i)$ dönüşümü bir kesiti her $U_i$'ye kısıtlar. $p, q \colon \prod F(U_i) \rightrightarrows \prod F(U_i \cap U_j)$ dönüşümleri $i$ ve $j$ indisli bileşenleri $U_i \cap U_j$'ye kısıtlar. Her örtü için $e$, $p$ ile $q$'nun bir eşitleyicisi olduğunda $F$ bir demettir. Sağda: span uzayında $\{a, b\}$'nin $\{a\}$ ve $\{b\}$ ile örtüsü. $\{a\} \cap \{b\} = \varnothing$ olduğundan $4$ çiftin hepsi uyumludur. Açık alt kümelerin $F$ ön demeti için $e$, bunlara birebir örten bir fonksiyondur. Değeri $\{0, 1\}$ olan $P$ sabit ön demeti için $e$ yalnızca $(0, 0)$ ve $(1, 1)$ çiftlerine, yani $2$ çifte ulaşır.
:::

Değişmeli gruplardan kümelere giden unutkan funktör bir sağ eşleniktir, bu yüzden eşitleyicileri korur (@thm:adj-preserves-limits); birebir örten bir homomorfizma da bir izomorfizmadır. Dolayısıyla bir değişmeli grup ön demeti, ancak ve ancak @eq:shv-equalizer diyagramları değişmeli grupların eşitleyicileri ise bir demettir.

## Fonksiyon demetleri

::: proposition prop:shv-continuous (Dönüşümlerin ve kesitlerin demetleri)
$X$ ve $Y$ uzay olsun. $X$ üzerindeki sürekli dönüşümlerin $C(-, Y)$ ön demeti bir demettir. Sürekli bir $p \colon E \to X$ dönüşümü için $p$'nin kesitlerinin $\Gamma(-, p)$ ön demeti bir demettir. $\mathbb{R}$ üzerindeki türevlenebilir fonksiyonların $D$ ön demeti bir demettir.
:::

::: proof
$U$ üzerinde, her $U_i$'de uyuşan iki dönüşüm $U$'nun her noktasında uyuşur, yani yerellik sağlanır. Sürekli $s_i \colon U_i \to Y$ dönüşümlerinin uyumlu bir ailesi için, $x \in U_i$ olan herhangi bir $i$ ile $s(x) = s_i(x)$ olsun. Uyumluluk bunu $i$'den bağımsız kılar. Bir $W \subseteq Y$ açık kümesi için $s^{-1}(W)$ ters görüntüsü $s_i^{-1}(W)$ açık kümelerinin birleşimidir, dolayısıyla $s$ süreklidir (@def:mcont-continuous). Her $s_i$, $p$'nin bir kesiti ise $p(s(x)) = p(s_i(x)) = x$ olur, yani $s$ bir kesittir. Her $s_i$ türevlenebilir ise $s$, $x$'i içeren $U_i$ açık kümesi üzerinde $s_i$ ile uyuşur, dolayısıyla $s$, $x$'te türevlenebilirdir ve $s'(x) = s_i'(x)$ olur.
:::

::: lean prop:shv-continuous
:::

Açık alt kümelerin $O$ ön demeti $C(-, S)$'ye izomorftur, bu yüzden bir demettir. Aynı ispat, yerel bir koşulla belirlenen her fonksiyon sınıfı için işler: pürüzsüz fonksiyonlar, $\mathbb{C}$'nin açık kümeleri üzerindeki holomorf fonksiyonlar ve bir diferansiyel denklemin çözümleri.

::: example ex:shv-non-sheaves (Demet olmayan ön demetler)
1. *Sınırlı fonksiyonlar.* $\mathbb{R}$ üzerindeki sınırlı sürekli fonksiyonların $B$ ön demetinde yerellik sağlanır, çünkü kesitleri fonksiyondur. $\mathbb{R}$'nin, @fig:shv-opening içindeki $(n - 1, n + 1)$ aralıklarıyla örtüsü için yapıştırma bozulur.
2. *Sabitler.* $|A| \ge 2$ olsun. $\mathbb{R}$ üzerinde $U = (0, 1) \cup (2, 3)$ kümesini iki aralığıyla örtün ve bunların üzerinde $P_A$'nın $a \ne b$ kesitlerini seçin. Aile uyumludur, çünkü kesişim boştur ve $P_A(\varnothing)$ bir noktadır. $P_A(U) = A$'nın kısıtlamaları bu ikisi olan bir elemanı yoktur, bu yüzden yapıştırma bozulur. Span uzayı üzerinde de $\{a, b\}$'nin $\{a\}$ ve $\{b\}$ ile örtüsü, @fig:shv-equalizer içindeki gibi, aynı biçimde başarısız olur.
3. *Fazla kesit.* $\{p, q\}$ ayrık uzayı üzerinde $F(\{p, q\}) = \{0, 1\}$ olsun ve $F$ öbür açık kümelerde bir nokta olsun. Yapıştırma sağlanır, ama $\{p\}$ ve $\{q\}$ ile örtü için yerellik bozulur, çünkü $0$ ile $1$'in kısıtlamaları aynıdır.
:::

$P_A(\varnothing)$, $|A| \ne 1$ olan $A$ olsaydı, boş örtü tek başına $P_A$'nın demet olmasını engellerdi. $\varnothing$ üzerinde bir nokta olan $P_A$'nın demet olup olmadığı, bağlantılı açık kümelere bağlıdır.

::: proposition prop:shv-constant-connected (Sabit ön demet ne zaman bir demettir?) {lean="none: the gluing of compatible constant families over a connected open set by a clopen argument and the converse with two disjoint open sets, with the constant presheaf as a functor on open sets, take over 150 lines"}
$|A| \ge 2$ olsun. $X$ üzerindeki $P_A$ sabit ön demeti, ancak ve ancak $X$'in boş olmayan her açık kümesi [[top-connected-space|bağlantılı]] ise bir demettir.
:::

::: proof
Boş olmayan her açık kümenin bağlantılı olduğunu varsayalım ve $(a_i)$, $U \ne \varnothing$ kümesinin bir örtüsü için uyumlu bir aile olsun. $U_i \cap U_j \ne \varnothing$ olduğunda $i$ ile $j$'ye bağlı deyin; o zaman $a_i = a_j$ olur. Bağlı indisleri sınıflarda birleştirin. Bir sınıftaki $U_i$'lerin birleşimi ile öbür bütün sınıflardaki $U_i$'lerin birleşimi açık ve ayrıktır. $U$ bağlantılı olduğundan boş olmayan $U_i$ kümelerinin tek bir sınıfı vardır. Bu yüzden $U_i \ne \varnothing$ olan bütün $a_i$'ler tek bir $a \in A$ elemanına eşittir ve bu eleman onları yapıştırır. Yerellik sağlanır, çünkü $U_i \ne \varnothing$ için $P_A(U) \to P_A(U_i)$ birim fonksiyondur. Tersine, $V$ ve $W$ açık, ayrık ve boş olmayan kümeler olmak üzere $U = V \cup W$ ise, $V$ ve $W$ üzerindeki iki $a \ne b$ elemanı yapışmayan uyumlu bir aile oluşturur.
:::

## Küçük uzaylar üzerinde demetler

Ayrık bir uzay üzerinde demet koşulu her şeyi noktalara indirger.

::: proposition prop:shv-discrete (Ayrık bir uzay üzerinde demetler) {lean="none: the equivalence between sheaves on a discrete space and families of sets, with the product formula from unique gluing, is long"}
$X$ ayrık bir uzay olsun. Tek noktalı kümelere kısıtlama, $\mathsf{Sh}(X)$'ten $(A_x)_{x \in X}$ küme ailelerinin $\mathsf{Set}^X$ kategorisine bir denklik verir ve bir demette $F(U) \cong \prod_{x \in U} F(\{x\})$ olur.
:::

::: proof
$U$'yu noktalarıyla örtün. Farklı noktaların kesişimi boştur ve $F(\varnothing)$ bir noktadır, bu yüzden her aile uyumludur. Bu örtü için demet koşulu, $F(U) \to \prod_{x \in U} F(\{x\})$ fonksiyonunun birebir örten olduğunu söyler. Demetlerin bir $\varphi$ morfizmasını, doğallık ve yerellik gereğince, $\varphi_{\{x\}}$ bileşenleri belirler ve her $A_x \to B_x$ fonksiyon ailesi bir $\prod_{x \in U} A_x \to \prod_{x \in U} B_x$ morfizması verir. Tersine, kısıtlama dönüşümleri izdüşümler olan $U \mapsto \prod_{x \in U} A_x$ ön demeti bir demettir: bir örtü üzerindeki bir aile, ancak ve ancak kesişimlerin noktalarında uyuşuyorsa uyumludur.
:::

Sierpiński uzayında $0$ noktası yalnızca $S$ açık kümesinin içindedir, bu yüzden $S$'nin her örtüsü $S$'yi içerir. $\{1\}$'in her örtüsü de $\{1\}$'i içerir. Kümenin tamamını içeren bir örtü hiçbir koşul getirmez, bu yüzden yalnızca $\varnothing$'nin boş örtüsü önemlidir.

::: proposition prop:shv-sierpinski (Sierpiński uzayı üzerinde demetler) {lean="none: the sheaf condition on the Sierpiński space and the equivalence with the category of arrows between sets are long"}
$S$ Sierpiński uzayı üzerindeki bir $F$ ön demeti, ancak ve ancak $F(\varnothing)$ bir nokta ise bir demettir. Bu yüzden $S$ üzerindeki bir demet, kümeler arasında bir $F(S) \to F(\{1\})$ fonksiyonudur ve $\mathsf{Sh}(S)$, morfizmaları değişmeli kareler olan, kümeler arasındaki fonksiyonların kategorisine denktir.
:::

Program bunu doğrular. $S$ üzerinde, kümeleri $1$ ya da $2$ elemanlı olan $36$ ön demeti listeler ve aralarında $8$ demet bulur; bunlar $F(\varnothing)$ kümesi tek noktalı olan ön demetlerdir.

Sonlu bir uzayda her $x$ noktasının en küçük bir $U_x$ açık kümesi vardır ve her $U$ açık kümesi $x \in U$ olan $U_x$ kümeleriyle örtülür. Bu örtü için demet koşulu $F(U)$'yu şimdiden belirler.

::: proposition prop:shv-finite (Sonlu bir uzay üzerinde demetler) {lean="none: sheaves on a finite space are functors on the least open sets of the points, and both directions and the extension are long"}
$X$ sonlu bir uzay, $F$ de $X$ üzerinde bir demet olsun. Her $U$ açık kümesi için $s \mapsto (s|_{U_x})_{x \in U}$ fonksiyonu, $F(U)$'dan, $s_x \in F(U_x)$ ve her $y \in U_x$ için $s_x|_{U_y} = s_y$ olan $(s_x)_{x \in U}$ ailelerinin kümesine birebir örtendir. $U_x$ kümeleri ve kapsamaları üzerindeki her funktör bu yolla bir demete genişler.
:::

::: proof
Demet koşulu gereğince $F(U)$, $U_x$ kümeleriyle örtü için uyumlu ailelerle birebir eşlenir. $y \in U_x$ ise $U_y \subseteq U_x$ olur, bu yüzden $U_x \cap U_y = U_y$ üzerindeki uyumluluk $s_x|_{U_y} = s_y$ verir. Tersine, aile bu koşulu sağlıyorsa $U_x \cap U_y$, $U_z \subseteq U_x \cap U_y$ kümeleriyle örtülür. Orada $s_x|_{U_z} = s_z = s_y|_{U_z}$ olur, bu yüzden yerellik $U_x \cap U_y$ üzerinde uyumluluğu verir. İkinci iddia için $F(U)$'yu, bileşenleri unutarak kısıtlamayla birlikte, bu ailelerin kümesi olarak tanımlayın. Bir örtü üzerinde kesişimlerde uyuşan aileler her noktada uyuşur, bu yüzden tek bir aileye yapışır. $U_x$ üzerinde bir aileyi $x$'teki bileşeni belirler, bu yüzden yeni demetin $U_x$ kümeleri üzerindeki değerleri verilen değerlerdir.
:::

Demek ki $F(U)$, $x \in U$ üzerinden $F(U_x)$ kümelerinin limitidir. Demet, $U_x$ kümeleri üzerindeki değerlerinin, bu kümelerin $\mathsf{Open}(X)^{\mathrm{op}}$'a içermesi boyunca sağ Kan genişlemesidir (@def:kan-right).

::: example ex:shv-span (Span uzayı üzerinde demetler)
Span uzayında $U_a = \{a\}$, $U_b = \{b\}$ ve $U_c = X$'tir. @prop:shv-finite gereğince bir demet, iki kısıtlama dönüşümüyle, yani kümelerin bir spanı olan $F(\{a\}) \leftarrow F(X) \to F(\{b\})$ ile verilir ve $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$ olur. @fig:shv-presheaf içindeki $O$ ön demetinde $|O(\{a, b\})| = 4 = 2 \cdot 2$'dir. Program, kümeleri $1$ ya da $2$ elemanlı olan $904$ ön demeti listeler; bunların $26$'sı demettir.
:::

## Demet koşulunu kontrol etmek

Sonlu bir uzay üzerinde bir program her örtüyü test edebilir. `Covers` fonksiyonu, $U$'nun birleşimi $U$ olan açık alt küme kümelerini listeler. `Families` fonksiyonu, her seferinde bir bileşen seçerek bir örtünün uyumlu ailelerini listeler.

::: algorithm alg:shv-check (Sonlu bir uzay üzerinde demet koşulunu kontrol etme)
1. her $U$ açık kümesi ve $U$'nun $U_1, \dots, U_k$ açık kümeleriyle her örtüsü için
2. | her $s \in F(U)$ için $(s|_{U_1}, \dots, s|_{U_k})$ ailesini hesaplayın
3. | iki kesit aynı aileyi veriyorsa yerelliğin bozulduğunu bildirin
4. | $s_i \in F(U_i)$'yi kesişimlerde $s_1, \dots, s_{i-1}$ ile uyuşacak biçimde seçerek uyumlu aileleri listeleyin
5. | uyumlu aileler kesitlerden çoksa yapıştırmanın bozulduğunu bildirin
6. $F$'nin bir demet olduğunu bildirin
:::

::: lean alg:shv-check
:::

```go file=examples/F6/sheaf/sheaf.go region=check
seen := map[string]bool{}
for x := 0; x < p.Size[p.Index(u)]; x++ {
    key := make([]int, len(cover))
    for i, v := range cover {
        key[i] = p.Restrict(u, v, x)
    }
    if seen[fmt.Sprint(key)] {
        ok, why = false, fmt.Sprintf("locality fails for the cover %b of %b", cover, u)
        return false
    }
    seen[fmt.Sprint(key)] = true
}
if fams := p.Families(cover); len(fams) != len(seen) {
    ok, why = false, fmt.Sprintf("gluing fails for the cover %b of %b", cover, u)
    return false
}
```

2\. satırdaki aileler, @thm:shv-equalizer ispatı gereğince uyumludur. Bu yüzden birbirlerinden farklı olduklarında ve sayıları uyumlu ailelerin sayısına eşit olduğunda $e$, uyumlu ailelere birebir örten bir fonksiyondur. $m$ açık alt kümesi olan bir açık kümenin en çok $2^m$ örtüsü vardır ve span uzayının toplam $32$ örtüsü vardır. @prop:shv-finite gereğince bir demet için $U_x$ kümeleriyle örtüler yeterdi, ama program tanımın istediği gibi bütün örtüleri test eder.

Program ayrıca @prop:shv-constant-connected önermesini $3$ nokta üzerindeki $29$ topolojinin hepsinde kontrol eder. Değeri $\{0, 1\}$ olan sabit ön demet bunların $16$'sında bir demettir; bunlar, boş olmayan her açık kümenin bağlantılı olduğu topolojilerin ta kendisidir.

::: check chk:shv-sheaves
1. $\varnothing$ üzerinde bir nokta olmak üzere, $\mathbb{R}$ üzerindeki sabit $\mathbb{R} \to \mathbb{R}$ fonksiyonlarının ön demeti $\mathbb{R}$ uzayı üzerinde bir demet midir?
2. Sierpiński uzayı üzerinde $F(S) = \{0, 1\}$, $F(\{1\}) = \{0\}$ ve $F(\varnothing) = \{0\}$ bir demet midir?
3. Span uzayı üzerinde, $|F(\{a\})| = 2$ ve $|F(\{b\})| = 3$ olan bir demet için $F(\{a, b\})$'nin kaç elemanı vardır?
:::
