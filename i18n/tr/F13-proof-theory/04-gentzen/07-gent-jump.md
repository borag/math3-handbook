---
title: PA'nın ispatlayabildiği
source: content/F13-proof-theory/04-gentzen/07-gent-jump.md
source_hash: "37e2ef14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}$, her formül için $\omega$'ya kadar sonlu ötesi tümevarımı ispatlar, çünkü bu olağan tümevarımdır (@ex:onot-ti-omega). Ne kadar ileri gidebilir? İç içe iki tümevarım $\omega^2$'yi, üçü $\omega^3$'ü verir. Gentzen çok daha ileri giden bir hile buldu. Daha karmaşık bir formül için tek bir tümevarım, basit bir formül için uzun bir tümevarımın yerini alır ve hilenin her kullanımı $\alpha$'yı $\omega^\alpha$'ya yükseltir.

## Kodların yasaları

Bu kısımda $\mathsf{PA}(X)$ içinde çalışırız. $A$ formülleri $\mathcal{L}_A(X)$'in formülleridir ve yazdığımızdan daha çok serbest değişkenleri olabilir. Yunan harfleri kodlar için değişkenlerdir ve onların niceleyicileri, @def:onot-ti-schema içindeki gibi kodlar üzerinde değişir. Kodlar üzerindeki işlemler, $\mathsf{PRA}$'daki fonksiyon sembollerinin çevirilerini temsil eder. @prop:onot-arithmetization gereğince $\mathsf{PRA}$, sıralamanın ve işlemlerin yasalarını ispatlar, dolayısıyla $\mathsf{PA}(X)$ onların çevirilerini ispatlar. Bunu ayrıca belirtmeden kullanırız. Bu türden üç olguya daha ihtiyaç vardır. $\omega^\xi \cdot n$, $n$ tane $\omega^\xi$ terimi olan kod olsun.

::: lemma lem:gent-blocks (Toplamlar ve bloklar) {lean="none: Mathlib has no theory PRA"}
$\mathsf{PRA}$ bütün kodlar için şunları ispatlar:

1. $\eta \preceq \zeta$ ise bir $\delta$ kodu için $\zeta = \eta + \delta$ olur;
2. $\zeta \prec \eta + \gamma$ ise $\zeta \prec \eta$ olur ya da bir $\delta \prec \gamma$ için $\zeta = \eta + \delta$ olur;
3. $\delta \prec \omega^\xi$ ve $\delta \ne 0$ ise $\delta \prec \omega^{\xi'} \cdot n$ olan bir $\xi' \prec \xi$ ve bir $n$ sayısı vardır.
:::

::: proof
*Madde 1.* $\eta$ ve $\zeta$'nın numaraları için bir sınır üzerinde tümevarım kullanırız. $\eta = 0$ için $\delta = \zeta$ alın. $\omega^a$, $\eta$'nın birinci terimi, $\eta_0$ geri kalanı olsun; $\omega^b$, $\zeta$'nın birinci terimi, $\zeta_0$ geri kalanı olsun. O zaman $a \preceq b$'dir. $a \prec b$ ise $\eta$'nın bütün üsleri $b$'nin altındadır. @eq:onot-ordinary-sum gereğince $\zeta$, $\eta$'yı soğurur, bu yüzden $\eta + \zeta = \zeta$ olur ve $\delta = \zeta$ alırız. $a = b$ ise $\eta_0 \preceq \zeta_0$ olur ve hipotez $\zeta_0 = \eta_0 + \delta$ verir. $\zeta_0$'ın hiçbir üssü $a$'nın üstünde değildir. Demek ki $\delta$, $\omega^a$ terimini soğurmaz ve $\eta + \delta = \omega^a + (\eta_0 + \delta) = \zeta$ olur. Her durumda $\delta$, $\zeta$'nın bir son parçasıdır. Bu yüzden numarası en çok $\zeta$'nın numarasıdır ve tümevarımdaki bütün niceleyiciler sınırlıdır.

*Madde 2.* $\zeta \prec \eta$ geçersizse $\delta$'yı madde 1'den alın. $\gamma \preceq \delta$ olsaydı $\eta + \gamma \preceq \eta + \delta = \zeta$ olurdu ve bu yanlıştır. Demek ki $\delta \prec \gamma$.

*Madde 3.* $\xi'$, $\delta$'nın birinci üssü olsun ve $n$, terim sayısının bir fazlası olsun. $\delta \prec \omega^\xi$'den $\xi' \prec \xi$ elde ederiz. $\delta$'nın hiçbir üssü $\xi'$'nün üstünde değildir. $\delta$ ile $\omega^{\xi'} \cdot n$'yi soldan başlayarak karşılaştırın. İlk farkta $\delta$'nın üssü daha küçüktür ya da $\delta$ bitmiştir.
:::

## Gentzen sıçraması

$A$'nın $\eta + \omega^\xi$'nin altında geçerli olduğunu ispatlamanın bilinen yolu, oraya $\eta$'dan adım adım gitmektir. Fikir, adımın kendisine bakmaktır. Hangi $\xi$ için her zaman $\omega^\xi$ uzunluğunda bir mesafe daha ilerleyebiliriz?

Bir $A(x)$ formülü için şöyle yazalım:
$$ A'(\xi) \; = \; \forall \eta \, \bigl( \forall \zeta \prec \eta \; A(\zeta) \rightarrow \forall \zeta \prec \eta + \omega^\xi \; A(\zeta) \bigr) . $$ {#eq:gent-jump}
Bu $A'$ formülüne $A$'nın **Gentzen sıçraması** (Gentzen jump) denir. Şunu söyler: Herhangi bir $\eta$ yerinden başlayarak, $A$, $\eta$'nın altında geçerliyse $\eta + \omega^\xi$'nin altında da geçerlidir (@fig:gent-jump).

::: figure fig:gent-jump {fig=f13-gent-jump width=1.0}
$A'(\xi)$ formülü, herhangi bir $\eta$'dan $\eta + \omega^\xi$'ye bir sıçramaya izin verir. $A'(\xi)$'nin ispatı, $\eta + \omega^\xi$'nin altında bir $\zeta$ hedefi alır. Uzunluğu $\omega^{\xi'}$ olan $n$ sıçramanın hedefi geçtiği daha küçük bir $\xi'$ ve bir $n$ sayısı vardır.
:::

::: example ex:gent-jump-two (Küçük üsler için Gentzen sıçraması)
$A'(0)$ şunu söyler: $A$, $\eta$'nın altındaki bütün kodlar için geçerliyse $\eta$ için de geçerlidir, çünkü $\omega^0 = 1$'dir. Bu, başka sözlerle $\mathrm{Prog}(A)$'dır. $A'(1)$ şunu söyler: $A$, $\eta$'nın altında geçerliyse $\eta + \omega$'nın altında, yani $\eta, \eta + 1, \eta + 2, \dots$ için de geçerlidir. $A'(2)$ şunu söyler: $A$, $\eta$'nın altında geçerliyse $\eta + \omega^2$'nin altında, yani uzunluğu $\omega$ olan sonsuz sayıda blok daha için de geçerlidir. $\eta$ kodu keyfîdir. Bu yüzden $A'(1)$, $\eta + \omega$ yerinde yeniden kullanılabilir ve $A'(1)$'den $A'(2)$'ye böyle varılır.
:::

::: lemma lem:gent-jump (Gentzen sıçraması) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathcal{L}_A(X)$'in her $A(x)$ formülü için $\mathsf{PA}(X)$ teorisi şunları ispatlar:

1. $\mathrm{Prog}(A) \rightarrow \mathrm{Prog}(A')$;
2. bütün $\alpha$ kodları için $\mathrm{TI}(\alpha, A') \rightarrow \mathrm{TI}(\omega^\alpha, A)$.

$A$, $X$'sizse $\mathsf{PA}$ ikisini de ispatlar.
:::

::: proof
*Madde 1.* $\mathrm{Prog}(A)$'yı ve $A'(\xi')$'nün bütün $\xi' \prec \xi$ için geçerli olduğunu varsayalım. $A'(\xi)$'yi göstermeliyiz. $\eta$, bütün $\zeta \prec \eta$ için $A(\zeta)$'nın geçerli olduğu bir kod olsun. $A$ ilerleyici olduğundan $A(\eta)$ da geçerlidir. Şimdi $\zeta \prec \eta + \omega^\xi$ olsun. $\zeta \prec \eta$ ise yapılacak bir şey yoktur. Öbür durumda @lem:gent-blocks gereğince $\delta \prec \omega^\xi$ olmak üzere $\zeta = \eta + \delta$'dır. $\delta = 0$ ise $\zeta = \eta$'dır. $\xi = 0$ için tek olanak budur, çünkü $\omega^0 = 1$'dir.

$\delta \ne 0$ olsun. Lemma gereğince $\delta \prec \omega^{\xi'} \cdot n$ olan $\xi' \prec \xi$ ve $n$ vardır. $B(k)$ şu formül olsun:
$$ \forall \zeta \prec \eta + \omega^{\xi'} \cdot k \;\; A(\zeta) . $$
$B(0)$, $\eta$'nın seçimi gereğince geçerlidir. $B(k)$ geçerliyse $\eta + \omega^{\xi'} \cdot k$ yeri için $A'(\xi')$'nü kullanın. Bu, $B(k + 1)$'i verir, çünkü $(\eta + \omega^{\xi'} \cdot k) + \omega^{\xi'} = \eta + \omega^{\xi'} \cdot (k + 1)$'dir. Olağan tümevarımla $B(n)$ geçerlidir. $\eta + \delta \prec \eta + \omega^{\xi'} \cdot n$ olduğundan $A(\eta + \delta)$'yı elde ederiz.

*Madde 2.* $\mathrm{TI}(\alpha, A')$'nü ve $\mathrm{Prog}(A)$'yı varsayalım. Madde 1 gereğince $A'$ ilerleyicidir, dolayısıyla $A'(\xi)$ bütün $\xi \prec \alpha$ için geçerlidir. $A'$ ilerleyici olduğundan $A'(\alpha)$ da geçerlidir. $\eta = 0$ alın. 0'ın altında kod yoktur, dolayısıyla $A'(\alpha)$, bütün $\zeta \prec 0 + \omega^\alpha = \omega^\alpha$ için $A(\zeta)$'yı verir.
:::

$\xi$ üssü 0, bir ardıl ya da bir limit olabilir ve son iki durumu tek bir argüman kapsar. $\xi = \xi_0 + 1$ için olabilecek en büyük $\xi'$, $\xi_0$'dır ve uzunluğu $\omega^{\xi_0 + 1}$ olan sıçrama, uzunluğu $\omega^{\xi_0}$ olan sıçramaların bir dizisidir. Bir $\xi$ limiti için $\xi'$ üssü hedefe bağlıdır.

## Her koda kadar

::: theorem thm:gent-lower ($\mathsf{PA}$, $\varepsilon_0$'ın altında sonlu ötesi tümevarımı ispatlar) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Her $\alpha$ kodu ve $\mathcal{L}_A(X)$'in her $A(x)$ formülü için $\mathsf{PA}(X) \vdash \mathrm{TI}(\alpha, A)$ olur. $A$, $X$'sizse $\mathsf{PA} \vdash \mathrm{TI}(\alpha, A)$ olur.
:::

::: proof
$e_0 = \omega$ ve $e_{k + 1} = \omega^{e_k}$ olsun. $\mathrm{TI}(e_k, A)$'nın her $A$ formülü için bir teorem olduğunu $k$ üzerinde tümevarımla gösteririz. $k = 0$ için bu, @ex:onot-ti-omega örneğidir. İddia $k$ için geçerliyse $A'$ formülü için de geçerlidir. Demek ki $\mathrm{TI}(e_k, A')$ bir teoremdir ve @lem:gent-jump gereğince $\mathrm{TI}(e_{k + 1}, A)$ bir teoremdir.

Her $\alpha$ kodu en az bir $e_k$'nin altındadır, çünkü $\varepsilon_0$, $e_k$'lerin supremumudur (@prop:oar-epsilon-zero). Teori, doğru ve kapalı $\alpha \prec e_k$ formülünü @lem:hilp-computes gereğince ispatlar. Sıralamanın geçişkenliği gereğince $\mathrm{TI}(e_k, A)$, $\mathrm{TI}(\alpha, A)$'yı gerektirir.
:::

Bu ispattaki $k$ üzerinde tümevarım bizimdir, $\mathsf{PA}$'nın içinde değildir. Her $k$ için $\mathsf{PA}$ içinde $\mathrm{TI}(e_k, A)$'nın bir ispatı vardır ve bu ispat, $k$ Gentzen sıçramasıyla kurulan bir formül için olağan tümevarımı kullanır. Bu ispatların, $\mathsf{PA}$'nın bütün $k$ için tek bir cümlede söyleyebileceği ortak bir biçimi yoktur, çünkü $A, A', A'', \dots$ formülleri gittikçe karmaşıklaşır. $A$, $n \ge 1$ olan bir $\Pi_n$ formülüyse $A'$, bir $\Pi_{n + 1}$ formülüne denktir (@exr:gent-jump-quantifiers).

::: example ex:gent-omega-square (Adım adım $\mathrm{TI}(\omega^2, A)$)
Gentzen sıçraması sayesinde $A$ için $\omega^2$'ye kadar sonlu ötesi tümevarım, $A'$ için 2'ye kadar olandan çıkar. Yalnızca $A'(0)$, $A'(1)$ ve $A'(2)$'ye ihtiyacımız vardır. İspatı $\mathsf{PA}(X)$ içinde, genel lemmayı kullanmadan yazalım.

1. $\mathrm{Prog}(A)$'yı varsayalım.
2. *$A'(0)$.* $A$, $\eta$'nın altında geçerliyse adım 1 gereğince $A(\eta)$ geçerlidir. Demek ki $A$, $\eta + 1$'in altında geçerlidir.
3. *$A'(1)$.* $A$, $\eta$'nın altında geçerli olsun. $k$ üzerinde olağan tümevarım ve adım 2 gereğince $A$, her $k$ sayısı için $\eta + k$'nin altında geçerlidir. $\eta + \omega$'nın altındaki her kod en az bir $\eta + k$'nin altındadır.
4. *$A'(2)$.* $A$, $\eta$'nın altında geçerli olsun. $k$ üzerinde olağan tümevarım ve adım 3 gereğince $A$, her $k$ için $\eta + \omega \cdot k$'nin altında geçerlidir. $\eta + \omega^2$'nin altındaki her kod en az bir $\eta + \omega \cdot k$'nin altındadır.
5. Adım 4'te $\eta = 0$ alın. O zaman $A$, $\omega^2$'nin altında geçerlidir.

Adım 3 ve 4'te olmak üzere iki tümevarım kullanılır. $\omega^3$ için aynı biçimde bir adım daha yeter. $\omega^\omega$ için bu işe yaramaz, çünkü sonsuz sayıda adım gerekirdi. Orada genel lemma yardım eder: $\mathrm{TI}(\omega, A')$, bütün bu adımlar üzerinde tek bir tümevarımdır ve formülü olan $A'$'nde bir niceleyici daha vardır.
:::

::: corollary cor:gent-ordinal-of-pa (Peano aritmetiğinin ordinali) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathsf{PA}(X)$'in ispat teorisi ordinali $\varepsilon_0$'dır. Tanımdaki supremuma ulaşılmaz.
:::

::: proof
@thm:gent-ordinal gereğince tanımdaki her sıralamanın tipi $\varepsilon_0$'ın altındadır. Demek ki ordinal en çok $\varepsilon_0$'dır ve $\varepsilon_0$ ise ona ulaşılmaz. Şimdi $\alpha$, $\alpha \ne 0$ olan bir kod olsun. $\prec_\alpha$ bağıntısı ilkel özyinelemelidir. $\alpha$'nın altındaki kodların bir iyi sıralamasıdır ve @thm:onot-order-type gereğince tipi $\alpha$'dır. @thm:gent-lower gereğince $\mathsf{PA}(X)$, $B(x) = (x \prec \alpha \rightarrow X(x))$ formülü için $\mathrm{TI}(\alpha, B)$'yi ispatlar. @lem:gent-two-forms gereğince $\mathrm{TI}_{\prec_\alpha}(X)$'i ispatlar. Demek ki $0 < \alpha < \varepsilon_0$ olan her $\alpha$ ordinali bu tiplerden biridir.
:::

İki yarı aralıksız birbirine uyar. Üst sınır, her kesme rankının bedelinin bir üstel ifade olduğu kesme elemesinden geldi. Alt sınır, her üstel ifadenin bedelinin, tümevarım formülünde bir niceleyici daha olduğu Gentzen sıçramasından geldi. İki bedel aynı şeydir. @thm:gent-cut-elimination ve @thm:gent-boundedness gereğince $\mathrm{TI}(e_k, X)$'in bir ispatı, rankı $k$ ile büyüyen kesmeler gerektirir. Yukarıdaki ispatta bunlar vardır: Bunlar, $X$'ten $1, 2, \dots, k$ Gentzen sıçramasıyla ortaya çıkan formüller üzerindeki kesmelerdir.

::: check chk:gent-jump

1. $A'(1)$'i ve $\mathrm{TI}(1, A')$'nü sözle yazın. $A$ için sonlu ötesi tümevarımın hangi durumu çıkar?
2. $A(x)$, $x = x$ formülü olsun. $A'(\xi)$ formüllerinden hangileri doğrudur?
3. @thm:gent-lower ispatı $\alpha = \omega^{\omega^\omega} + 1$ için kaç Gentzen sıçraması kullanır?
4. @lem:gent-jump içindeki madde 1 olağan tümevarımı nerede ve hangi formül için kullanır?
:::
