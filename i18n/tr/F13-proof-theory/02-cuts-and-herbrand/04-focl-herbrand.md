---
title: Herbrand teoremi
source: content/F13-proof-theory/02-cuts-and-herbrand/04-focl-herbrand.md
source_hash: "ff80341f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesmesiz bir türetim $\exists x \, A$'yı $\exists$ adımlarıyla ispatlar ve böyle her adımın bir terimi vardır. Bu kısım bu terimleri toplar ve bunların @sec:focl-opening kısmında istediğimiz sonlu liste olduğunu gösterir.

## Niceleyicisiz formüller

Önce, niceleyicisiz formüllerde hiçbir şeyin gizli olmadığını ve bir programın hangilerinin geçerli olduğuna karar verebildiğini görmemiz gerekir.

::: lemma lem:focl-quantifier-free (Niceleyicisiz geçerlilik) {lean="none: the calculus is not in Mathlib"}
$\Gamma$ niceleyicisiz bir sekuent olsun. $\Gamma$'nın bir $A \vee B$ formülünün yerine $A, B$ formüllerini koyun. Bir $\Gamma', A \wedge B$ sekuentinin yerine $\Gamma', A$ ve $\Gamma', B$ sekuentlerini koyun. Bütün formüller literal olana kadar sürdürün. Bu süreç sona erer ve $\Gamma$ ancak ve ancak sondaki her sekuent bir aksiyomsa geçerlidir. Demek ki bir program $\Gamma$'nın geçerli olup olmadığına karar verebilir.
:::

::: proof
Her değiştirme, bir sekuentteki $\wedge$ ve $\vee$ sembollerinin sayısını azaltır, dolayısıyla süreç sona erer. Bir $\Gamma', A \vee B$ kümesi ancak ve ancak $\Gamma', A, B$ geçerliyse geçerlidir, çünkü bir yapıda $A, B$ formüllerinden biri tam olarak $A \vee B$ doğru olduğunda doğrudur. Aynı biçimde $\Gamma', A \wedge B$ ancak ve ancak hem $\Gamma', A$ hem $\Gamma', B$ geçerliyse geçerlidir. Literallerden oluşan bir sekuent ancak ve ancak bir aksiyomsa geçerlidir ve bunun nasıl kontrol edileceğini @lem:focl-axioms söyler.
:::

Sonraki lemma bu kısmın asıl işini yapar. Bütün niceleyicileri başta duran bir formül *prenex*tir (@def:fol-prenex). Niceleyicilerin arkasındaki parça onun *matris*idir.

::: lemma lem:focl-instances (Yardımcı formüller yeter) {lean="none: the calculus is not in Mathlib"}
Prenex formüllerden oluşan bir $\Gamma$ kümesinin kesmesiz bir türetimi verilsin. $I$, $\Gamma$'nın niceleyicisiz formüllerinin ve $\forall$ ile $\exists$ adımlarındaki bütün niceleyicisiz yardımcı formüllerin kümesi olsun. O zaman $I$ geçerlidir.
:::

::: proof
Türetim üzerinde tümevarım kullanırız. Bir aksiyomda $I$, $\Gamma$'nın literallerini içerir.

Son kural $\forall$ ya da $\exists$ kuralıysa $I'$, öncülün türetimi için bu küme olsun. Öncül yalnızca $\Gamma$'nın formüllerini ve yardımcı formülü içerir. Yardımcı formülde niceleyici yoksa tanım gereğince $I$'dadır. Dolayısıyla $I' \subseteq I$ ve $I'$ geçerli olduğundan $I$ da geçerlidir.

Son kural $\wedge$ kuralıysa $A \wedge B$ esas formülü prenextir ve bir niceleyiciyle başlamaz, dolayısıyla niceleyicisi yoktur ve $I$'dadır. Tümevarım hipotezi gereğince $I, A$ ve $I, B$ geçerlidir. $I$'nın hiçbir formülünün doğru olmadığı bir yapı ve bir atama alın. O zaman $A$ ve $B$ doğrudur, dolayısıyla $A \wedge B$ doğrudur ve bu bir çelişkidir. $\vee$ kuralı da aynı biçimde ele alınır.
:::

## Teorem

$B$ niceleyicisiz olmak üzere bir $\forall \vec y \, B$ cümlesi bir *evrensel cümle*dir. $B$'nin bir *kapalı örneği*, $\vec s$ terimlerinde değişken bulunmayan bir $B(\vec s\,)$ formülüdür.

::: theorem thm:focl-herbrand (Herbrand teoremi) {lean="none: Herbrand's theorem is not in Mathlib"}
Dilde en az bir sabit bulunsun. $U$ bir evrensel cümleler kümesi, $\exists \vec x \, A$ da $A$'sı niceleyicisiz bir cümle olsun. Şunlar denktir:

1. $U \vdash \exists \vec x \, A$.
2. $U$'daki cümlelerin matrislerinin öyle $B_1, \dots, B_n$ kapalı örnekleri ve $m \geq 1$ olmak üzere kapalı terimlerden oluşan öyle $\vec t_1, \dots, \vec t_m$ demetleri vardır ki
$$ B_1 \wedge \dots \wedge B_n \ \to \ A(\vec t_1) \vee \dots \vee A(\vec t_m) $$
formülü geçerlidir.

Terimler, $\exists \vec x \, A$ ile $U$'nun kullanılan cümlelerinin değillemelerinin her kesmesiz türetiminden okunabilir.
:::

::: proof
*1'den 2'ye.* Doğal çıkarımda bir türetim $U$'nun yalnızca sonlu sayıda cümlesini kullanır. @prop:focl-equivalent ve @thm:focl-cut-elimination gereğince, $\exists \vec x \, A$'dan ve bu $\forall \vec y \, B$ cümleleri için $\exists \vec y \, \neg B$'lerden oluşan $\Gamma$ sekuentinin kesmesiz bir türetimi vardır. $\Gamma$'nın bütün formülleri prenextir ve yalnızca $\exists$ niceleyicisini içerir. Alt formül özelliği gereğince $\forall$ adımı yoktur ve türetimin $\exists$ ile başlayan her formülü, ilk birkaç değişkeninin yerinde terimler bulunan $\exists \vec x \, A$ ya da $\exists \vec y \, \neg B$'dir. Dolayısıyla bir $\exists$ adımındaki her niceleyicisiz yardımcı formül bir $A(\vec t\,)$ ya da $\neg B(\vec s\,)$ örneğidir. $\Gamma$'nın niceleyicisiz bir formülü kendisinin bir örneği sayılır. @lem:focl-instances gereğince böyle örneklerin sonlu bir kümesi geçerlidir.

Terimlerde serbest değişkenler bulunabilir. Hepsinin yerine bir sabit koyun, küme geçerli kalır. Kümede $A$'nın hiçbir örneği yoksa bir tane ekleyin. Bir sabit bulunduğundan bu yapılabilir. Küme artık $\neg B_1, \dots, \neg B_n, A(\vec t_1), \dots, A(\vec t_m)$'den oluşur ve tikel evetlemesi 2'deki formüldür.

*2'den 1'e.* $U$'dan ${\forall}\mathrm{E}$ ile $B_1, \dots, B_n$'yi türetiriz. 2'deki geçerli formül tamlık gereğince türetilebilir, dolayısıyla $U \vdash A(\vec t_1) \vee \dots \vee A(\vec t_m)$. Her $A(\vec t_i)$, ${\exists}\mathrm{I}$ ile $\exists \vec x \, A$'yı verir ve ${\vee}\mathrm{E}$ durumları birleştirir.
:::

Teoreme **Herbrand teoremi** (Herbrand's theorem) denir. Niceleyiciler hakkındaki bir soruyu, sonlu sayıda niceleyicisiz formül hakkındaki bir soruya çevirir. $A(\vec t_1) \vee \dots \vee A(\vec t_m)$ tikel evetlemesine *Herbrand tikel evetlemesi* denir. Türetimin yüksekliği $h$ ise $2^h$'den az $\exists$ adımı vardır, dolayısıyla elle hiç örnek eklenmediyse içinde $2^h$'den az örnek bulunur. Dilde sabit yoksa bir tane ekleriz. Yapılar boş değildir, bu yüzden bu, eski dilin hangi cümlelerinin türetilebildiğini değiştirmez.

::: example ex:focl-two-pairs (Baştaki soru)
$U$, $\neg Q(s)$ ve $Q(p(p(s, s), s))$'den oluşsun. Bunların niceleyicisi yoktur, dolayısıyla evrensel cümlelerdir. @sec:focl-opening kısmında $U$'dan $\exists x \, \exists y \, E(x, y)$'yi ispatladık.
$$ \neg Q(s) \wedge Q(p(p(s, s), s)) \ \to \ E(s, s) \vee E(p(s, s), s) $$
formülü, $Q(s)$, $Q(p(s, s))$ ve $Q(p(p(s, s), s))$ atomları için bir doğruluk tablosuyla geçerlidir. Demek ki $m = 2$ ile 2. maddenin biçimindedir. @sec:focl-opening kısmındaki iki yapı, $m = 1$'in olanaklı olmadığını gösterir. Durumlara ayırarak yapılan ispat iki üyeli bir tikel evetleme bıraktı, çünkü böyle her ispat bunu yapmak zorundadır.
:::

::: example ex:focl-successor (Tek terim yetmez)
@ex:focl-two-terms içindeki türetimde, $c$ ve $f(c)$ terimleriyle iki $\exists$ adımı vardır. Dolayısıyla
$$ (P(c) \to P(f(c))) \ \vee \ (P(f(c)) \to P(f(f(c)))) $$
formülü geçerlidir. Birinci üye yanlışsa $P(f(c))$ yanlıştır ve ikinci üye doğrudur. Hiçbir kapalı $t$ terimi tek başına yetmez. Elemanları $c, f(c), f(f(c)), \dots$ terimleri olan ve her terimin değerinin kendisi olduğu yapıyı alın ve $P$ yalnızca $t$ için sağlansın. O zaman $P(t) \to P(f(t))$ yanlıştır. @fig:focl-herbrand, türetimde iki terimi işaretler.
:::

::: figure fig:focl-herbrand {fig=f13-focl-herbrand width=1.0}
$D$, $\exists x \, (P(x) \to P(f(x)))$ olmak üzere @ex:focl-two-terms içindeki türetim. İki $\exists$ adımının terimleri işaretlidir. $P(x) \to P(f(x))$'in bu terimler için iki örneği Herbrand tikel evetlemesidir.
:::

::: pitfall pit:focl-existential-axiom (Varlıksal niceleyicili aksiyomlar)
Teoremin evrensel aksiyomlara ihtiyacı vardır. $U = \{\exists x \, P(x)\}$'ten $\exists x \, P(x)$'i tek adımda elde ederiz. Ama hangi kapalı terimleri alırsak alalım, $P(t_1) \vee \dots \vee P(t_m)$, $U$'nun bir sonucu değildir: İki elemanlı bir yapıda $P$, hiçbir kapalı terimin adlandırmadığı bir eleman için sağlanabilir. @sec:focl-skolem önce böyle bir elemana ad verir.
:::

## Arama

Teorem, elde hiçbir türetim yokken listeyi bulmak için bir yöntem verir. Bütün kapalı terimleri, küçük derinliktekilerden başlayarak listeleyin. $k = 0, 1, 2, \dots$ için $A$'nın ve her $\forall \vec y \, B$ aksiyomu için $\neg B$'nin, derinliği en çok $k$ olan terimlerle bütün örneklerini alın. Sonra bunların birlikte geçerli olup olmadığını @lem:focl-quantifier-free ile sınayın. $\exists \vec x \, A$ sonlu sayıda evrensel cümleden çıkıyorsa arama bir listeyle sona erer. Program @sec:focl-computing kısmındadır.

$\exists \vec x \, A$ çıkmıyorsa, yalnızca sonlu sayıda kapalı terim olmadıkça arama sonsuza kadar sürer. Demek ki sonlu sayıda sabiti olan ve başka fonksiyon sembolü bulunmayan bir dil için arama bir karar yöntemidir. Genelde değildir ve @prop:focl-no-bound, terimlerin derinliğinin ne kadar büyük olması gerektiğini hiçbir programın önceden söyleyemeyeceğini gösterecektir.

::: check chk:focl-herbrand
1. $c$ ve $d$ sabitler olsun. $\exists x \, (P(x) \to P(c) \wedge P(d))$ için bir Herbrand tikel evetlemesi bulun. Kaç üyeye ihtiyacı vardır?
2. @thm:focl-herbrand ispatı neden türetimin kesmesiz olmasını gerektirir?
3. İspat, bir kapalı terimin bulunduğunu nerede kullanır?
4. $U = \{\forall y \, R(y, f(y))\}$ olsun. Teorem $\exists x \, R(c, x)$ için hangi terimleri verir? Aksiyomun hangi örneği kullanılır?
:::
