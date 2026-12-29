---
title: PA(X)'in ispatlayamadığı
source: content/F13-proof-theory/04-gentzen/06-gent-boundedness.md
source_hash: "4c6f8f71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}(X)$'in, bir sıralamanın iyi sıralama olduğunu ispatladığını varsayalım. O zaman yüksekliği bir $\alpha < \varepsilon_0$ olan kesmesiz bir türetim vardır. Küçük yükseklikli bir türetim, uzun bir sıralamanın iyi sıralama olduğunu gösterebilir mi? Kesmesiz bir türetim bir sayıyı $X$'in içine ancak bütün öncellerini $X$'in içine koyduktan sonra koyabilir ve böyle her adımın yükseklik olarak bir bedeli vardır. Bu yüzden küçük bir yüksekliğin yalnızca sıralamadaki yeri küçük olan sayılara ulaşması beklenir. Bu kısım bunu kesinleştirir.

## Bir sıralamadaki yerler

$y \sqsubset x$, $\mathbb{N}$ üzerindeki bağıntısı iyi temelli olan $X$'siz bir formül olsun. Bir sayının *yeri* şu ordinaldir:
$$ |n| = \sup \, \{ |m| + 1 : m \sqsubset n \} . $$ {#eq:gent-place}
Bu, $\sqsubset$ boyunca bir özyinelemedir. Önceli olmayan bir sayının yeri 0'dır. $\sqsubset$'nin *tipi*, bütün yerlerden büyük olan en küçük ordinaldir. $\sqsubset$, sayıların boş olmayan bir $D$ kümesinin bir iyi sıralaması olsun ve öbür bütün sayılar hiçbir sayıyla bağıntılı olmasın. O zaman $|n|$, $n \in D$'nin öncellerinin sıra tipidir ve $\sqsubset$'nin tipi, $D$'nin sıra tipidir (@def:wo-order-type). @sec:gent-pax kısmındaki $\prec_{\varepsilon_0}$ bağıntısı için, @thm:onot-order-type gereğince bir kodun yeri onun değeridir ve tip $\varepsilon_0$'dır.

Bir $\gamma$ ordinali için şöyle yazalım:
$$ M_\gamma = \{ n \in \mathbb{N} : |n| < \gamma \} . $$ {#eq:gent-reach}
$\gamma \le \delta$ ise $M_\gamma \subseteq M_\delta$ olur. @fig:gent-boundedness böyle bir küme gösterir.

Bir kümenin büyümesinden hangi formüller yararlanabilir? Değilleme normal biçimindeki bir formülde hiçbir $\neg X(t)$ literali geçmiyorsa ona *$X$'te pozitif* deriz. $X$'siz bütün formüller $X$'te pozitiftir. Kapalı bir formül $X$'te pozitif ve $(\mathbb{N}, M)$'de doğruysa ve $M \subseteq M'$ ise formül $(\mathbb{N}, M')$'de de doğrudur. Bu, formül üzerinde bir tümevarımdır. $X(n)$ literalleri için geçerlidir, $X$'siz bir literal $M$'ye bağlı değildir ve $\wedge$, $\vee$, $\forall$ ve $\exists$ bu özelliği korur.

## Sınırlılık teoremi

$\mathrm{Prog}_\sqsubset(X)$ için $P$ yazarız. @eq:gent-prog-nnf gereğince
$$ \neg P = \exists x \, \bigl( F(x) \wedge \neg X(x) \bigr) \quad \text{burada} \quad F(x) = \forall y \, \bigl( \neg (y \sqsubset x) \vee X(y) \bigr) . $$ {#eq:gent-not-prog}
$y \sqsubset x$ niceleyicili uzun bir formül olabildiği hâlde $F(n)$ formülü $X$'te pozitiftir. $(\mathbb{N}, M)$'de, $n$'nin bütün öncellerinin $M$ içinde olduğunu söyler. Kesmesiz bir türetimin nereye kadar erişebileceğini söyleyen aşağıdaki sonuca **sınırlılık teoremi** (boundedness theorem) denir.

::: theorem thm:gent-boundedness (Sınırlılık teoremi) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\Delta$, $X$'te pozitif olan kapalı formüllerin sonlu bir kümesi olsun ve $s_1, \dots, s_k$, yerleri en çok $\beta$ olan sayılar olsun. Eğer
$$ \vdash^{\alpha}_{0} \neg P, \; \neg X(s_1), \dots, \neg X(s_k), \; \Delta , $$ {#eq:gent-bounded-sequent}
ise $\Delta$'nın en az bir formülü $(\mathbb{N}, M_{\beta + 2^\alpha})$'da doğrudur. $k = 0$ ise $\beta = 0$ alabiliriz.
:::

::: proof
Bütün $\beta$, $\Delta$ ve $s_1, \dots, s_k$ için, $\alpha$ üzerinde tümevarım kullanırız. $\Sigma$, $\neg X(s_i)$ formüllerinin kümesi olsun. Bu ispatta “$\gamma$'ya kadar doğru”, $(\mathbb{N}, M_\gamma)$'da doğru demektir. Pozitif formüller hakkındaki açıklama gereğince, $\Delta$'nın bir $\gamma \le \beta + 2^\alpha$'ya kadar doğru olan bir formülü $\beta + 2^\alpha$'ya kadar da doğrudur. Kesme yoktur.

*Aksiyomlar.* Sekuent $X$'siz bir doğru literal içeriyorsa bu literal $\Delta$ içindedir. Öbür durumda $X(n)$ ve $\neg X(n)$'yi içerir. $\Delta$'nın formülleri pozitiftir ve $\neg P$ bir literal değildir, dolayısıyla $\neg X(n)$, $\neg X(s_i)$'lerden biridir ve $X(n)$, $\Delta$ içindedir. $2^\alpha \ge 1$ olduğundan $|n| \le \beta < \beta + 2^\alpha$ olur. Demek ki $X(n)$, $\beta + 2^\alpha$'ya kadar doğrudur.

*Esas formül $\Delta$ içindedir.* O zaman yardımcı formüller de pozitiftir ve hipotez her öncül için geçerlidir. ω-kuralını ayrıntılı yazıyoruz. $\forall y \, G(y)$ esas formül olsun ve $\alpha_n < \alpha$, $n$ numaralı öncülün yüksekliği olsun. Hipotez gereğince, her $n$ için $\Delta, G(n)$'nin bir formülü $\beta + 2^{\alpha_n}$'ye kadar, dolayısıyla $\beta + 2^\alpha$'ya kadar doğrudur. Bunlardan biri $\Delta$ içindeyse işimiz bitmiştir. Değilse her $n$ için $G(n)$, $\beta + 2^\alpha$'ya kadar doğrudur ve $\Delta$ içinde olan $\forall y \, G(y)$ de öyledir. $\wedge$, $\vee$ ve $\exists$ kuralları, daha az öncülle aynıdır. Özel olarak, $y \sqsubset x$'in ya da değillemesinin içindeki bir adım bu türdendir. Sıralamadan gelen $X$'siz formüller $\Delta$ içinde kalır ve iddia onlar için yalnızca birinin $\mathbb{N}$'de doğru olduğunu söyler.

*Esas formül $\neg P$'dir.* Zayıflatma sayesinde öncül, bir $s$ sayısı için $\neg P, \Sigma, \Delta, F(s) \wedge \neg X(s)$'dir ve yüksekliği bir $\alpha' < \alpha$'dır. $\wedge$ için terslenmeyi kullanır ve yüksekliği $\alpha'$ olan iki türetim elde ederiz. Birincisi şudur:
$$ \vdash^{\alpha'}_{0} \neg P, \; \Sigma, \; \Delta, F(s) . $$
$F(s)$ pozitiftir. Hipotez gereğince ya $\Delta$'nın bir formülü $\beta + 2^{\alpha'}$'ne kadar doğrudur ve o zaman işimiz bitmiştir ya da $F(s)$, $\beta + 2^{\alpha'}$'ne kadar doğrudur. İkinci durumda her $m \sqsubset s$'nin yeri $|m| < \beta + 2^{\alpha'}$'dür. Demek ki $\beta' = \beta + 2^{\alpha'}$ için $|s| \le \beta'$ olur. İkinci türetim şudur:
$$ \vdash^{\alpha'}_{0} \neg P, \; \Sigma, \neg X(s), \; \Delta . $$
$\Sigma, \neg X(s)$ içindeki sayıların bütün yerleri en çok $\beta'$'dür. $\beta$'nın yerine $\beta'$ konmuş hipotez gereğince $\Delta$'nın bir formülü şuna kadar doğrudur:
$$ \beta' + 2^{\alpha'} = \beta + 2^{\alpha'} + 2^{\alpha'} = \beta + 2^{\alpha' + 1} \le \beta + 2^\alpha . $$ {#eq:gent-two-halves}
:::

Son satır üstel ifadenin nereden geldiğini gösterir. Bir $\neg P$ adımı erişimi iki katına çıkarır: Birinci yarı $s$'nin ne kadar uzakta olabileceğini gösterir, ikinci yarı oradan başlar.

::: figure fig:gent-boundedness {fig=f13-gent-boundedness width=0.95}
Kesmesiz bir türetimin erişimi. Sayılar, yerlerine göre bir doğru üzerindedir. Yüksekliği $\alpha$ olan bir türetim yalnızca $2^\alpha$'nın altındaki yerlere ulaşır. Bir $\neg P$ adımının, yüksekliği $\alpha'$ olan iki parçası vardır. Birinci parça $2^{\alpha'}$'ne ulaşır, ikinci parça oradan bir kez daha $2^{\alpha'}$ kadar ilerler.
:::

::: example ex:gent-small-reach (Küçük yükseklikler)
$y \sqsubset x$, $y < x$ literali olsun. O zaman $|n| = n$'dir. $\neg P, X(0)$'ı türetmek için $\neg P$'yi $s = 0$ ile kullanırız. Birinci parça $F(0) = \forall y \, (\neg (y < \bar{0}) \vee X(y))$'dir. Her $\neg (\bar{m} < \bar{0})$ literali bir aksiyomdur, dolayısıyla $F(0)$'ın yüksekliği 2'dir. İkinci parça olan $\neg X(0), X(0)$ bir aksiyomdur. Bir $\wedge$ adımı ve bir $\exists$ adımı 4 yüksekliğini verir. Teorem $0 = |0| < 2^4$ olduğunu söyler. Bütün $m < n$ için $\neg P, X(m)$'nin yükseklikleri en çok $4n$ olan türetimleri verilmişse aynı adımlar, yüksekliği $4n + 4$ olan $\neg P, X(n)$'yi verir. Demek ki $\neg P, X(n)$'nin yüksekliği $4(n + 1)$ olan bir türetimi vardır ve gerçekten $n < 2^{4(n + 1)}$'dir. $\alpha = 0$ için teorem, bir $\neg P, X(n)$ aksiyomunda $|n| < 1$ olduğunu söyler. Böyle bir aksiyom yoktur, bu yüzden iddia geçerlidir.
:::

Örnekte gerçek yükseklik yer gibi büyür ve $2^\alpha$ sınırı çok fazla büyüktür. Bunun zararı yoktur. $\varepsilon_0$'ın altında bir üstel ifadenin fazlası ya da eksiği hiçbir şeyi değiştirmez.

## İspatlanabilir bütün iyi sıralamalar için sınır

::: theorem thm:gent-ordinal (İspatlanabilir iyi sıralamalar kısadır) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$y \sqsubset x$, $\mathcal{L}_A$'nın başka serbest değişkeni olmayan bir formülü olsun. $\mathsf{PA}(X) \vdash \mathrm{TI}_\sqsubset(X)$ ise $\mathbb{N}$ üzerindeki $\sqsubset$ bağıntısı iyi temellidir ve tipi $\varepsilon_0$'dan küçüktür. Özel olarak, $\mathsf{PA}(X)$, $\mathrm{TI}(\varepsilon_0, X)$'i ispatlamaz.
:::

::: proof
$\mathrm{TI}_\sqsubset(X)$ teoremi bütün $(\mathbb{N}, M)$ yapılarında doğrudur. @prop:gent-ti-truth gereğince $\sqsubset$ bağıntısı iyi temellidir, dolayısıyla her sayının bir yeri vardır. Değilleme normal biçiminde teorem $\neg P \vee \forall x \, X(x)$'tir. @cor:gent-below-epsilon gereğince $\vdash^{\alpha}_{0} \neg P \vee \forall x \, X(x)$ olan bir $\alpha < \varepsilon_0$ vardır. İki terslenme (@lem:gent-inversion içindeki madde 4 ve 3) şunu verir:
$$ \vdash^{\alpha}_{0} \neg P, X(n) \quad \text{şunlar için: her } n . $$
$k = 0$, $\beta = 0$ ve $\Delta = \{ X(n) \}$ ile @thm:gent-boundedness gereğince $X(n)$ formülü $2^\alpha$'ya kadar doğrudur. Demek ki bütün $n$ için $|n| < 2^\alpha$ olur. $\sqsubset$'nin tipi en çok $2^\alpha$'dır ve bu, $\varepsilon_0$'dan küçüktür.

$\mathsf{PA}(X)$, $\mathrm{TI}(\varepsilon_0, X)$'i ispatlasaydı @lem:gent-two-forms gereğince $\mathrm{TI}_{\prec_{\varepsilon_0}}(X)$'i de ispatlardı. Ama $\prec_{\varepsilon_0}$'ın tipi $\varepsilon_0$'dır.
:::

İspat yalnızca, $y \sqsubset x$ formülünün bağıntıyı gerçekte tanımladığını kullandı. Hangi formülün alındığı ve $\mathsf{PA}$'nın onun hakkında ne kadar bildiği önemli değildir. Teorem, ispatlanabilir bir iyi sıralamanın kısa olduğunu söyler. Kısa bir iyi sıralamanın ispatlanabilir olduğunu söylemez. @prop:onot-pathological içindeki tuhaf sıralamanın tipi $\omega$'dır ve $\mathsf{PA}(X)$ onun bir iyi sıralama olduğunu ispatlamaz.

## Bir teori için bir ordinal

Artık bir teoriyi ispatlanabilir iyi sıralamalarıyla ölçebiliriz. Sıralama bir programla verilmelidir ve kolaylık için ilkel özyinelemeli sıralamaları alırız. $T$, $\mathsf{PRA}$'yı içersin (@def:hilp-contains-pra). $\mathbb{N}$ üzerindeki bir $\sqsubset$ bağıntısı ilkel özyinelemeliyse $\mathsf{PRA}$'nın, $m \sqsubset n$ ise $\chi(m, n) = 1$, değilse $\chi(m, n) = 0$ olan bir $\chi$ fonksiyon sembolü vardır. $T$ içinde $y \sqsubset x$ formülü olarak $\chi(y, x) = \bar{1}$'in çevirisini alırız. Bu formül doğru bağıntıyı tanımlar.

::: definition def:gent-proof-theoretic-ordinal (İspat teorisi ordinali) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$T$, $\mathcal{L}_A(X)$ dilinde, $\mathsf{PA}(X)$ aksiyomlarını içeren bir teori olsun ve $T$'nin bütün teoremlerinin her $M \subseteq \mathbb{N}$ için $(\mathbb{N}, M)$'de doğru olduğunu varsayalım. $T$'nin **ispat teorisi ordinali** (proof-theoretic ordinal), şu koşulu sağlayan bütün ilkel özyinelemeli $\sqsubset$ iyi sıralamalarının tiplerinin supremumudur: $\sqsubset$, boş olmayan bir sayı kümesinin iyi sıralamasıdır ve $\sqsubset$'nin bir $\chi$ fonksiyon sembolü için $T \vdash \mathrm{TI}_\sqsubset(X)$ olur.
:::

@prop:gent-ti-truth ve $T$ üzerindeki koşul gereğince, $T \vdash \mathrm{TI}_\sqsubset(X)$ olan her sıralama gerçekte iyi temellidir. Tuhaf sıralamanın burada zararı yoktur: $T$ onun için sonlu ötesi tümevarımı ispatlarsa sıralama kümeye yalnızca $\omega$ ordinalini ekler. $\mathsf{PA}$'nın ordinali derken $\mathsf{PA}(X)$'in ordinalini kastederiz. @thm:gent-ordinal onun en çok $\varepsilon_0$ olduğunu söyler, sonraki kısım ise $\varepsilon_0$'a eşit olduğunu gösterir.

Ordinal neyi ölçer? $B$, $\mathbb{N}$'de doğru olan $X$'siz bir cümle olsun ve onu $\mathsf{PA}(X)$'e aksiyom olarak ekleyin. @thm:gent-omega-complete gereğince $B$'nin sonlu yükseklikli sonsuz dallı bir türetimi vardır. Demek ki @thm:gent-embedding ispatı yeni teori için de geçerlidir, ondan sonraki bütün teoremler de öyle. Ordinal $\varepsilon_0$ olarak kalır. Bu, $\mathrm{Con}_{\mathsf{PA}}$ gibi doğru bir $\Pi_1$ cümlesi için de, başka herhangi bir biçimdeki doğru bir cümle için de geçerlidir (@exr:gent-true-pi-one ve @exr:gent-true-any). Yeni teori sayılar hakkında daha fazlasını ispatlar, ama keyfî kümelerin iyi sıralamaları hakkında daha fazlasını ispatlamaz. Demek ki ordinal, bir teorinin aritmetiğin hangi cümlelerini ispatladığını söylemez. Bölüm 5'in fonksiyonları daha ince bir ölçü verir.

::: pitfall pit:gent-free-variable (Serbest değişken gereklidir)
$X$ olmadan bu türden bir teorem yoktur. Aritmetiğin bütün doğru cümleleri $\mathsf{PA}$'ya aksiyom olarak eklenirse $X$'siz ve başka serbest değişkeni olmayan her $A(x)$ formülü için $\mathrm{TI}(\varepsilon_0, A)$ bir aksiyom olur. Ama bu teorinin $X$ ve onun tümevarımıyla birlikte ordinali yine $\varepsilon_0$'dır. $\mathrm{TI}(\varepsilon_0, A)$ cümlesi yalnızca sonlu yükseklikler gerektirir, $\mathrm{TI}(\varepsilon_0, X)$ ise $\varepsilon_0$'ı gerektirir. $\mathsf{PA}$'nın bütün $\mathrm{TI}(\varepsilon_0, A)$ cümlelerini ispatlamadığının başka bir ispatı vardır; bu ispat @sec:gent-names kısmındadır.
:::

::: check chk:gent-boundedness

1. $y \sqsubset x \leftrightarrow x = S(S(y))$ bağıntısı için 5'in yerini ve bu bağıntının tipini hesaplayın.
2. $\neg P$'nin $\Delta$ içinde olmasına neden izin verilmez?
3. $\neg P$ durumunda hipotez iki kez kullanılır. Her birinde $\beta$ nedir?
4. $\mathsf{PA}(X)$, sayıların olağan sıralaması için $\mathrm{TI}_<(X)$'i ispatlar. Bu, $\mathsf{PA}$'nın ordinali hakkında ne söyler?
:::
