---
title: Ara formül bulma
source: content/F13-proof-theory/02-cuts-and-herbrand/07-focl-interpolation.md
source_hash: "bee2abb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A \to B$'nin geçerli olduğunu varsayalım. $A$, $P$'den ve bir $\leq$ sıralamasından, $B$ de $Q$'dan ve aynı sıralamadan söz etsin. O zaman $B$, $A$'nın $P$ hakkında söylediğini kullanamaz. Yalnızca sıralamadan söz eden, $A$'nın gerektirdiği ve $B$'yi gerektiren bir $C$ önermesinin bulunması beklenir. Önermeler mantığı için F7, böyle bir $C$'yi bir türetimde buldu (@thm:cutel-interpolation). Burada aynısını niceleyicilerle yaparız.

Bu kısımda dilde yalnızca bağıntı sembolleri ve değişkenler vardır: fonksiyon sembolü, sabit ve eşitlik yoktur. $\top$ ve $\bot$ mantık sembolleridir ve her formülde geçebilirler.

::: theorem thm:focl-interpolation (Craig interpolasyonu) {lean="none: interpolation for first-order logic is not in Mathlib"}
$A$ ve $B$, yalnızca bağıntı sembolleri olan, eşitliksiz bir dilin değilleme normal biçiminde formülleri olsun. $A \to B$ türetilebilirse şu özellikleri taşıyan bir $C$ formülü vardır:

1. $A \to C$ ve $C \to B$ türetilebilir;
2. $C$'deki her bağıntı sembolü hem $A$'da hem $B$'de geçer ve $C$'nin her serbest değişkeni hem $A$'da hem $B$'de serbesttir.

Bir program $C$'yi $\neg A, B$'nin kesmesiz bir türetiminden hesaplar.
:::

$C$ formülü bir *ara formül*dür. $\top$ ve $\bot$ sembolleri gereklidir: $A$ ve $B$'nin ortak bağıntı sembolü yoksa $C$ için yalnızca onlar kalır. Yöntem Maehara'nındır. Türetimin her sekuentini, $\neg A$'dan gelen parça ile $B$'den gelen parçaya ayırır ve $C$'yi aksiyomlardan aşağıya doğru kurar.

::: lemma lem:focl-maehara (Bir türetimi ayırma) {lean="none: interpolation for first-order logic is not in Mathlib"}
$\Gamma \cup \Delta$'nın, yalnızca bağıntı sembolleri olan, eşitliksiz bir dilde kesmesiz bir türetimi olsun. O zaman öyle bir $C$ formülü vardır ki $\Gamma, C$ ve $\neg C, \Delta$ türetilebilir ve $C$'nin her bağıntı sembolü ve her serbest değişkeni, değişkenler serbest olarak, hem $\Gamma$'da hem $\Delta$'da geçer.
:::

::: proof
Türetim üzerinde tümevarım kullanırız. Bir esas formül hem $\Gamma$'da hem $\Delta$'daysa onu $\Gamma$'nın bir formülü olarak ele alırız. Her adımda tümevarım hipotezini, yardımcı formülü esas formülün yanına koyarak bir öncüle uygularız. Kuralın korumadığı formülleri zayıflatma ekler.

*Aksiyomlar.* @lem:focl-axioms lemmasının (c) sonucu gereğince şu durumlar vardır. $\top$ ya da bir $L, \neg L$ çifti $\Gamma$'daysa $C = \bot$ alın: O zaman $\Gamma, \bot$ ve $\top, \Delta$ aksiyomdur. $\Delta$'daysa $C = \top$ alın. $L$, $\Gamma$'da ve $\neg L$, $\Delta$'daysa $C = \neg L$ alın. O zaman $\Gamma, \neg L$ ve $L, \Delta$ aksiyomdur ve $L$'nin bütün sembolleri ortaktır.

*Ve.* $A \wedge B$, $\Gamma$'daysa öncüller, $\Gamma, A, C_0$ ve $\neg C_0, \Delta$ ile bir $C_0$, $\Gamma, B, C_1$ ve $\neg C_1, \Delta$ ile bir $C_1$ verir. $C = C_0 \vee C_1$ alın. $\vee$ adımları $\Gamma, A, C$ ve $\Gamma, B, C$'yi, $\wedge$ kuralı $\Gamma, C$'yi verir. Öbür yanda $\wedge$ kuralı $\neg C_0 \wedge \neg C_1, \Delta$'yı verir. $A \wedge B$, $\Delta$'daysa aynı yolla $C = C_0 \wedge C_1$ alın.

*Veya ve her.* Öncülün $C$ formülü kalır. $\Gamma$'da $y$ özdeğişkenli $\forall x \, A$ için elimizde $\Gamma, A[y/x], C$ vardır. $y$ değişkeni $\Delta$'da serbest değildir, dolayısıyla $C$'de de serbest değildir ve $\forall$ kuralına izin vardır. $\Delta$'daki $\forall x \, A$ için akıl yürütme aynıdır.

*Vardır.* Adımın terimi bir $z$ değişkenidir. $\exists x \, A$, $\Gamma, A[z/x], C_0$ ve $\neg C_0, \Delta$ ile $\Gamma$'da olsun. $\exists$ kuralı $\Gamma, C_0$'ı verir. $z$, $\Gamma$'da serbestse ya da $C_0$'da serbest değilse $C = C_0$ alın. Değilse $z$, $C_0$'da ve $\Delta$'da serbesttir, ama solda artık serbest değildir. $C = \forall z \, C_0$ alın. $z$, $\Gamma$'da serbest olmadığından $\forall$ kuralı $\Gamma, \forall z \, C_0$'ı verir. $\exists$ kuralı $\exists z \, \neg C_0, \Delta$'yı verir. $\exists x \, A$, $\Delta$'daysa ve $z$, $C_0$'da serbest olup $\Delta$'da değilse $C = \exists z \, C_0$ alın. O zaman $\Gamma, \exists z \, C_0$, $\exists$ kuralıyla, $\forall z \, \neg C_0, \Delta$ da $\forall$ kuralıyla çıkar.
:::

::: proof {of=thm:focl-interpolation}
$\neg A \vee B$ türetilebilirse terslenme gereğince $\neg A, B$ de türetilebilir ve kesmesiz bir türetimi vardır. $\Gamma = \{\neg A\}$ ve $\Delta = \{B\}$ ile @lem:focl-maehara, $\neg A, C$ ve $\neg C, B$ türetilebilecek biçimde bir $C$ verir. $\vee$ adımları $A \to C$ ve $C \to B$'yi verir. Lemmanın ispatının her adımı bir hesaptır.
:::

Demek ki ara formülün niceleyicileri $\exists$ adımlarından gelir. Solda yok olan bir değişken $\forall$, sağda yok olan bir değişken $\exists$ alır.

::: example ex:focl-order (Bir sıralama hakkında iki cümle)
$A$, bir en küçük elemanın $P$ özelliğini taşıdığını söyleyen $\exists x \, (P(x) \wedge \forall y \, x \leq y)$ olsun. $B$, $\forall y \, \exists x \, (x \leq y \vee Q(y))$ olsun. Burada $\leq$, aksiyomu olmayan bir bağıntı sembolüdür. Tek yanlı biçimde, $\neg A = \forall x \, (\neg P(x) \vee \exists y \, \neg (x \leq y))$ olmak üzere $\neg A, B$'yi türetiriz. Türetimi sondan yukarı doğru, ara formülleri aksiyomdan aşağı doğru okuruz.

| Adım, sondan yukarı doğru | Üstündeki sekuent, sol parça ve sağ parça | Bu sekuent için $C$ |
| --- | --- | --- |
| her, $b$ ile, $B$'de | $\neg A \ \mid\ \exists x \, (x \leq b \vee Q(b))$ | $\forall y \, \exists x \, x \leq y$ |
| her, $a$ ile, $\neg A$'da | $\neg P(a) \vee \exists y \, \neg (a \leq y) \ \mid\ \exists x \, (x \leq b \vee Q(b))$ | $\forall y \, \exists x \, x \leq y$ |
| veya | $\exists y \, \neg (a \leq y) \ \mid\ \exists x \, (x \leq b \vee Q(b))$ | $\forall y \, \exists x \, x \leq y$ |
| vardır, $b$ ile, solda | $\neg (a \leq b) \ \mid\ \exists x \, (x \leq b \vee Q(b))$ | $\exists x \, x \leq b$ |
| vardır, $a$ ile, sağda | $\neg (a \leq b) \ \mid\ a \leq b \vee Q(b)$ | $a \leq b$ |
| veya | $\neg (a \leq b) \ \mid\ a \leq b$ | $a \leq b$ |

Son satırda aksiyomun solunda $L = \neg (a \leq b)$ vardır, dolayısıyla $C = \neg L$. Bir satır yukarıda $a$ sağda artık serbest değildir ve $C$, $\exists x$ alır. Sonraki adımda $b$ solda yok olur ve $C$, $\forall y$ alır. Ara formül $\forall y \, \exists x \, x \leq y$'dir: “Her elemanın altında bir şey ya da ona eşit bir şey vardır.” Şimdi iki $\exists$ adımının yerlerini değiştirin. O zaman önce $b$ yok olur ve aynı yöntem $\exists x \, \forall y \, x \leq y$'yi verir: “Bir en küçük eleman vardır.” İkisi de doğrudur ve ikincisi birincisini gerektirir. @fig:focl-interpolation iki dili gösterir.
:::

::: figure fig:focl-interpolation {fig=f13-focl-interpolation width=1.0}
@ex:focl-order içindeki iki cümlenin dilleri. $A$ formülü $P$ ve $\leq$'i, $B$ ise $Q$ ve $\leq$'i kullanır. Ara formüller yalnızca ortak parçayı kullanır. Bir ok, türetilebilen bir koşullu önermedir.
:::

Eşitlik için @exr:focl-interpolation-equality, eşitliğin yasalarını aksiyom olarak alır. Craig teoremi, fonksiyon sembolü olmayan bir dil için eşitlikle birlikte ispatladı [@craig1957]. Teorem, eşitlikle birlikte, fonksiyon sembolleri olan diller için de geçerlidir. Bunlar özen ister, çünkü yanlardan yalnızca birinin sembolünü içeren bir terim ara formülde bulunabilir ve onun yerine niceleyicili bir değişken konmalıdır. Lyndon işaretlerin ayrı tutulabileceğini gösterdi [@lyndon1959]: Bir bağıntı sembolü $C$'de değillemesiz ancak hem $A$'da hem $B$'de öyle geçiyorsa geçer, değillemeli olarak da aynı durum geçerlidir. Yukarıdaki ispat bunu da verir, çünkü bir literal $C$'ye yalnızca aksiyomların son durumunda girer.

::: check chk:focl-interpolation
1. $A$, $\forall x \, P(x)$ ve $B$, $\exists x \, P(x) \vee R$ olsun. $\neg A, B$'yi türetin ve ara formülü bulun.
2. $A \to B$ türetilebiliyor ve $A$ ile $B$'nin ortak bağıntı sembolü yok. İspat hangi ara formülleri verebilir ve bu, $\neg A$ ve $B$ hakkında ne söyler?
3. $f$ yalnızca $\Gamma$'da olmak üzere $z$ terimi $f(z')$ olabilseydi, @lem:focl-maehara ispatının hangi durumu başarısız olurdu?
:::
