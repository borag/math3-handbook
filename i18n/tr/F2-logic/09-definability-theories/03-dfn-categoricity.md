---
title: Kategoriklik ve Vaught testi
source: content/F2-logic/09-definability-theories/03-dfn-categoricity.md
source_hash: "ea5bafd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz bir modeli olan bir teorinin her sonsuz büyüklükte modeli vardır (@cor:lsk-no-fixed-size), bu yüzden böyle bir teori bir sonsuz yapıyı izomorfizma farkıyla betimleyemez. Yine de belli bir büyüklükteki modelleri izomorfizma farkıyla betimleyebilir. Bu kısım, bu daha zayıf özelliğin bir teoriyi tam yapmaya yettiğini gösterir.

## Yoğun doğrusal sıralamalar

::: definition def:dfn-dlo (Uç noktasız yoğun doğrusal sıralama)
$\mathcal{L} = \{<\}$ olsun. Uç noktası olmayan bir **yoğun doğrusal sıralama** (dense linear order), şu cümleleri sağlayan bir doğrusal sıralamadır:
$$
\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) , \qquad \forall x \, \exists y \, (y < x) , \qquad \forall x \, \exists y \, (x < y) .
$$
İlk cümle sıralamanın *yoğun* olduğunu söyler. Diğer ikisi en küçük ve en büyük elemanın olmadığını söyler. $\mathrm{DLO}$, bu üç cümle ve doğrusal sıralamaların üç aksiyomuyla aksiyomlaştırılan teori olsun.
:::

::: lean def:dfn-dlo
:::

Rasyonel sayılar $(\mathbb{Q}, <)$ ve gerçek sayılar $(\mathbb{R}, <)$ birer $\mathrm{DLO}$ modelidir. Bunların her açık aralığı da öyledir. $(\mathbb{Z}, <)$ sıralaması yoğun değildir, çünkü $0$ ile $1$ arasında hiçbir tam sayı yoktur. Bir $\mathrm{DLO}$ modeli sonsuzdur: bir $a$ elemanından başlayarak aksiyomlar $b > a$ verir, sonra $c > b$ verir ve böyle sürer.

## Cantor teoremi

Bir sonraki teoremin ispatı, sonlu parçalardan bir izomorfizma kurar. $(A, <)$'dan $(B, <)$'ye bir *sonlu kısmi izomorfizma*, sonlu bir $D \subseteq A$ kümesinden $B$'ye giden ve her $a, a' \in D$ için $a < a'$ iken $p(a) < p(a')$ olan bir $p$ dönüşümüdür. Böyle bir $p$ birebirdir, çünkü doğrusal bir sıralamada $a \neq a'$ ise $a < a'$ ya da $a' < a$ olur.

::: lemma lem:dfn-extension (İleri geri yönteminin bir adımı)
$(A, <)$ ve $(B, <)$ birer $\mathrm{DLO}$ modeli, $p$ de $A$'dan $B$'ye bir sonlu kısmi izomorfizma olsun. Her $a \in A$ için $p \cup \{(a, b)\}$ bir sonlu kısmi izomorfizma olacak biçimde bir $b \in B$ vardır. Her $b \in B$ için $p \cup \{(a, b)\}$ bir sonlu kısmi izomorfizma olacak biçimde bir $a \in A$ vardır.
:::

::: proof
$p$'nin tanım kümesi $\{c_1, \dots, c_k\}$ ve $c_1 < \dots < c_k$ olsun, böylece $p(c_1) < \dots < p(c_k)$ olur. Bir $i$ için $a = c_i$ ise $b = p(c_i)$ alın. Değilse $a$ aralıklardan birine düşer: $c_1$'in altına, $c_i$ ile $c_{i + 1}$ arasına ya da $c_k$'nin üstüne. $b$'yi $B$'deki karşılık gelen aralıktan seçin: ya $p(c_1)$'in altından, ki $B$'nin en küçük elemanı olmadığı için böyle bir $b$ vardır; ya $p(c_i)$ ile $p(c_{i + 1})$ arasından (uçlar hariç), ki $B$ yoğun olduğu için böyle bir $b$ vardır; ya da $p(c_k)$'nin üstünden. $k = 0$ ise her $b$ işe yarar. Bu durumda $b$, $p(c_i)$'lere göre $a$'nın $c_i$'lere göre konumuyla aynı konumdadır, bu yüzden genişletilmiş dönüşüm sıralamayı korur. İkinci iddia, $A$ ile $B$'nin yeri değiştirilerek ve $p^{-1}$'e uygulanarak aynı yolla çıkar.
:::

::: theorem thm:dfn-cantor (Sayılabilir yoğun sıralamalar için Cantor teoremi)
$\mathrm{DLO}$'nun sayılabilir herhangi iki modeli izomorftur. Dolayısıyla uç noktası olmayan her sayılabilir yoğun doğrusal sıralama $(\mathbb{Q}, <)$ ile izomorftur.
:::

::: proof
$(A, <)$ ve $(B, <)$ sayılabilir modeller olsun. Bunlar sonsuzdur, bu yüzden $A = \{a_0, a_1, a_2, \dots\}$ ve $B = \{b_0, b_1, b_2, \dots\}$ diye listeleyebiliriz. Boş dönüşüm $p_0$ ile başlayarak $p_0 \subseteq p_1 \subseteq p_2 \subseteq \cdots$ sonlu kısmi izomorfizmalarını kurarız.

- *İleri.* $2n + 1$. adımda $a$, $A$'nın listesinde $p_{2n}$'nin tanım kümesinde olmayan ilk eleman olsun. @lem:dfn-extension ile $p_{2n + 1} = p_{2n} \cup \{(a, b)\}$ bir sonlu kısmi izomorfizma olacak biçimde bir $b$ seçin.
- *Geri.* $2n + 2$. adımda $b$, $B$'nin listesinde $p_{2n + 1}$'in görüntü kümesinde olmayan ilk eleman olsun. $p_{2n + 2} = p_{2n + 1} \cup \{(a, b)\}$ bir sonlu kısmi izomorfizma olacak biçimde bir $a$ seçin.

$p$, bütün $p_k$'lerin birleşimi olsun. $p_k$'ler birbirini genişlettiği için $p$ bir dönüşümdür. Tanım kümesinin herhangi iki noktası bir $p_k$'nin tanım kümesinde bulunduğu için $p$ sıralamayı korur. Her ileri adım listedeki ilk eksik elemanı aldığı için $a_0, \dots, a_n$, $2n + 1$. adıma kadar tanım kümesine girer. Böylece tanım kümesi $A$'dır ve geri adımlar sayesinde görüntü kümesi $B$'dir. Yani $p$, $A$'dan $B$'ye sıralamayı koruyan bir birebir örten dönüşümdür. Tersi de sıralamayı korur: $p(a) < p(a')$ ise $a' < a$ ve $a' = a$ olamaz. Dolayısıyla $p$ bir izomorfizmadır.
:::

::: lean thm:dfn-cantor
:::

@fig:dfn-back-and-forth bir ileri adımı ve bir geri adımı gösteriyor. Bu yönteme **ileri geri yöntemi** (back and forth) denir. Yalnızca ileri adımlar kullanan bir ispat, $A$'nın tamamında tanımlı ve sıralamayı koruyan bir dönüşüm verir, ama bu dönüşüm $B$'nin bazı noktalarını kaçırabilir. Geri adımlar dönüşümü örten yapar.

::: figure fig:dfn-back-and-forth {fig=f2-dfn-back-and-forth width=0.95}
@thm:dfn-cantor ispatının iki adımı; daha önce iki çift eşleştirilmiş. İleri: $A$'nın yeni noktası $a$, eşleştirilmiş birinci ve ikinci nokta arasında yer alır, bu yüzden eşi $b$, bunların $B$'deki eşleri arasından seçilir. $B$ yoğun olduğu için bu mümkündür. Geri: $B$'nin yeni noktası $b'$ bütün eşleştirilmiş noktaların üstündedir, bu yüzden eşi $a'$, $A$'nın bütün eşleştirilmiş noktalarının üstünden seçilir. $A$'nın en büyük elemanı olmadığı için bu mümkündür.
:::

## Kategorik teoriler

::: definition def:dfn-categorical (Kategorik teori)
$K$ sonsuz bir küme olsun. Bir $T$ teorisinin, evreni $K$ ile birebir eşlenebilen bir modeli varsa ve bu türden herhangi iki model izomorfsa, $T$ teorisine $K$'nin büyüklüğünde **kategorik teori** (categorical theory) denir. Bu durum $K = \mathbb{N}$ için geçerliyse teoriye *sayılabilir kategorik* denir.
:::

::: lean def:dfn-categorical
:::

@thm:dfn-cantor gereğince $\mathrm{DLO}$ sayılabilir kategoriktir. $\mathbb{R}$'nin büyüklüğünde kategorik değildir. $(\mathbb{R}, <)$ ve olağan sıralamasıyla $\mathbb{R} \setminus \{0\}$ ikisi de birer modeldir ve ikisi de $\mathbb{R}$'nin büyüklüğündedir. $(\mathbb{R}, <)$'de üst sınırı olan her boş olmayan kümenin en küçük üst sınırı vardır. İkinci sıralamada $1$, negatif sayılar kümesinin bir üst sınırıdır ama bu kümenin en küçük üst sınırı yoktur. Bir izomorfizma en küçük üst sınırları korur, bu yüzden iki sıralama izomorf değildir.

::: theorem thm:dfn-vaught (Vaught testi)
$\mathcal{L}$ sayılabilir olsun. $T$, $\mathcal{L}$ dilinde bir modeli olan, sonlu modeli olmayan ve bir sonsuz $K$ kümesinin büyüklüğünde kategorik olan bir teori olsun. O zaman $T$ tamdır.
:::

::: proof
$T$'nin tam olmadığını varsayalım. O zaman $T \not\models \sigma$ ve $T \not\models \neg \sigma$ olan bir $\sigma$ cümlesi vardır. Yani $T \cup \{\neg \sigma\}$ ve $T \cup \{\sigma\}$ teorilerinin ikisinin de modeli vardır ve $T$'nin sonlu modeli olmadığı için bu modeller sonsuzdur. @cor:lsk-no-fixed-size gereğince bu iki teorinin her birinin evreni $K$ ile birebir eşlenebilen bir modeli vardır. İki model de $T$'nin modelidir, bu yüzden izomorftur. Ama biri $\sigma$'yı sağlar, diğeri sağlamaz. Bu da @thm:fol-isomorphism-invariance ile çelişir.
:::

::: lean thm:dfn-vaught
:::

::: proposition prop:dfn-dlo-complete (DLO tamdır)
$\mathrm{DLO}$ teorisi tamdır. Dolayısıyla $\operatorname{Th}(\mathbb{Q}, <) = \operatorname{Th}(\mathbb{R}, <) = \mathrm{DLO}$ ve $(\mathbb{Q}, <) \equiv (\mathbb{R}, <)$ olur.
:::

::: proof
$\mathrm{DLO}$ teorisinin $(\mathbb{Q}, <)$ modeli vardır, sonlu modeli yoktur ve @thm:dfn-cantor gereğince sayılabilir kategoriktir. @thm:dfn-vaught gereğince tamdır. Gerisi @prop:dfn-complete-iff-equivalent gereğince çıkar.
:::

::: lean prop:dfn-dlo-complete
:::

Yani $(\mathbb{Q}, <)$'da doğru olan $\{<\}$ cümleleri, tam da altı aksiyomdan çıkan cümlelerdir. $(\mathbb{Q}, <)$'nın $\sigma$'yı sağlayıp sağlamadığına karar vermek için, herhangi bir büyüklükteki herhangi bir $\mathrm{DLO}$ modeline bakabiliriz. @sec:dfn-quantifier-elimination, @prop:dfn-dlo-complete için bir algoritma da veren ikinci bir ispat sunar.

## Cebirsel olarak kapalı cisimler

Aynı test cisimler için de geçerlidir. Cebirsel kısmı ispatsız veririz. Bu kısım, cisim teorisindeki aşkın tabanlara ihtiyaç duyar ve bunları cebir ciltleri işler.

::: proposition prop:dfn-acf-complete (ACF tamdır)
$p$, $0$ ya da bir asal sayı olsun. Karakteristiği $p$ olan ve evreni sayılamaz bir kümeyle birebir eşlenebilen cebirsel olarak kapalı herhangi iki cisim izomorftur. Dolayısıyla $\mathrm{ACF}_p$ her sayılamaz büyüklükte kategoriktir ve $\mathrm{ACF}_p$ tamdır.
:::

::: proof
İlk iddiayı cebirden alırız. İkincisi için: $\mathrm{ACF}_p$'nin bir modeli vardır. $p = 0$ için $\mathbb{C}$ cismi, asal bir $p$ için $\mathbb{F}_p$'nin bir cebirsel kapanışı bir modeldir. Sonlu modeli yoktur. $K = \{c_1, \dots, c_n\}$ sonlu bir cisimse $(x - c_1) \cdots (x - c_n) + 1$ polinomu her elemanda $1$ değerini alır, bu yüzden $K$'de kökü yoktur. $\mathcal{L}_{\mathrm{ring}}$ dili sayılabilirdir. @thm:dfn-vaught gereğince $\mathrm{ACF}_p$ tamdır.
:::

::: lean prop:dfn-acf-complete
:::

$\mathrm{ACF}_0$ sayılabilir kategorik değildir. Rasyonel katsayılı polinomların kökü olan karmaşık sayılar cismi sayılabilirdir ve cebirsel olarak kapalıdır. $\mathbb{Q}(t)$ rasyonel fonksiyonlar cisminin bir cebirsel kapanışı da sayılabilirdir ve bu kapanış, böyle polinomların hiçbirinin kökü olmayan $t$ elemanını içerir. Bir cisim izomorfizması $\mathbb{Q}$ üzerinde birim dönüşümdür, bu yüzden bu özelliği korur ve iki cisim izomorf değildir.

::: check chk:dfn-categoricity
1. $(\mathbb{Z}, <)$'da arasında hiçbir şey olmayan iki eleman bulun. $\mathrm{DLO}$'nun hangi aksiyomu sağlanmaz?
2. $(\mathbb{Q}, <)$ ile $(0, 1)$ aralığındaki rasyonel sayılar kendi sıralamalarıyla izomorf mudur?
3. $\mathcal{L} = \emptyset$ olsun, tek sembol eşitlik olsun ve $T = \operatorname{Cn}(\emptyset)$ olsun. $T$'nin her sonsuz büyüklükte kategorik olduğunu ama tam olmadığını gösterin. @thm:dfn-vaught içindeki hangi hipotez sağlanmaz?
:::
