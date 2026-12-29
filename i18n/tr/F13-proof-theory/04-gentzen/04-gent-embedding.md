---
title: Gömme
source: content/F13-proof-theory/04-gentzen/04-gent-embedding.md
source_hash: "b9c73433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\mathsf{PA}(X)$ içindeki ispatları sonsuz dallı türetimlere çeviriyoruz. İki parça vardır. Mantık sonlu kalır: Bölüm 2'nin hesabındaki bir türetim, aynı yükseklikte sonsuz dallı bir türetime dönüşür. Tümevarım aksiyomları ise $\omega$ ordinalini gerektirir. Sonunda yükseklik, $\omega$ artı sonlu bir sayıdır.

## İki küçük türetim

::: lemma lem:gent-identity (Her formül ya da değillemesi) {lean="none: planned in math3-lean for a calculus as an inductive type"}
Değer biçimindeki her kapalı $A$ formülü ve her $\Gamma$ sekuenti için $\vdash^{2 \operatorname{rk}(A)}_{0} \Gamma, A, \neg A$ olur.
:::

::: proof
Zayıflatma sayesinde $\Gamma$'yı boş alabiliriz. $X$'siz bir literalde $A$ ile $\neg A$'dan biri doğrudur. $X(n)$ için ikinci türden aksiyom elimizdedir. $\operatorname{rk}(B) = r$ olmak üzere $A = \forall x \, B(x)$ olsun. Hipotez, her $n$ için yüksekliği $2r$ olan $B(n), \neg B(n)$'yi verir. Bir $\exists$ adımı, yüksekliği $2r + 1$ olan $B(n), \exists x \, \neg B(x)$'i verir. Bu, bütün $n$ için geçerlidir, dolayısıyla ω-kuralı yüksekliği $2r + 2$ olan $A, \neg A$'yı verir. $\exists$ durumu, $A$ ile $\neg A$ yer değiştirmiş olarak aynıdır. $A = B_0 \wedge B_1$ için bir $\vee$ adımı ve sonra $\wedge$ adımını kullanın.
:::

::: lemma lem:gent-induction (Tümevarım aksiyomu) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$A(x)$, değer biçiminde, başka serbest değişkeni olmayan ve rankı $r$ olan bir formül, $E = \exists x \, (A(x) \wedge \neg A(S(x)))$ olsun. O zaman her $n$ için şu geçerlidir:
$$ \vdash^{2r + 2n}_{0} \neg A(0), \; E, \; A(n) , \qquad \text{dolayısıyla} \qquad \vdash^{\omega}_{0} \neg A(0), \; E, \; \forall x \, A(x) . $$ {#eq:gent-teeth}
Kapanışının önünde $k$ niceleyici bulunan bir tümevarım aksiyomunun, yüksekliği $\omega + 4 + k$ olan kesmesiz bir türetimi vardır.
:::

::: proof
Birinci iddianın ispatı $n$ üzerinde tümevarımdır. $n = 0$ için bu @lem:gent-identity lemmasıdır. $\neg A(0), E, A(n)$'nin yüksekliği $2r + 2n$ olan bir türetimi elimizde olsun. Lemma, yüksekliği $2r$ olan $\neg A(n + 1), A(n + 1)$'i verir. Bir $\wedge$ adımı, yüksekliği $2r + 2n + 1$ olan
$$ \neg A(0), \; E, \; A(n) \wedge \neg A(n + 1), \; A(n + 1) $$
sekuentini verir. Yeni formül, $E$'nin $n$ sayısı için örneğidir. Bu yüzden bir $\exists$ adımı onu $E$'nin içine alır ve yükseklik $2r + 2n + 2$ olur.

Bütün bu yükseklikler sonludur ve ω-kuralı ikinci iddiayı verir. Aksiyomun kendisi, @eq:gent-induction-nnf gereğince $J = (\neg A(0) \vee E) \vee \forall x \, A(x)$'tir. İki $\vee$ adımı, $\neg A(0)$ ve $E$'nin yerine $\neg A(0) \vee E$'yi koyar. Üçüncü bir adım bu formülün yerine $J$'yi, dördüncü bir adım $\forall x \, A(x)$'in yerine $J$'yi koyar. Bu, yüksekliği $\omega + 4$ olan $J$'yi verir.

$A$'nın başka $y_1, \dots, y_k$ serbest değişkenleri varsa yerlerine sayılar koyun. Her seçim için yükseklik $\omega + 4$'tür, çünkü bu sayı $A$'ya bağlı değildir. O zaman ω-kuralıyla $k$ adım, yüksekliği $\omega + 4 + k$ olan kapanışı verir.
:::

::: example ex:gent-teeth (İlk dört yükseklik)
$r$, $A$'nın rankı olsun. $n = 0, 1, 2, 3$ için $\neg A(0), E, A(n)$ türetimlerinin yükseklikleri şunlardır:
$$ 2r, \quad 2r + 2, \quad 2r + 4, \quad 2r + 6 . $$
Her türetim kendinden öncekini içerir. $n = 3$ için olan türetim, aşağıdan yukarıya doğru $E$'yi 2, 1 ve 0 sayılarıyla kullanır. $A(x)$, $X(x)$ literaliyse $r = 0$'dır ve yükseklikler $0, 2, 4, 6$'dır. @fig:gent-induction içindeki türetimler ω-kuralına bir tarağın dişleri gibi asılıdır ve her diş kendinden öncekinden uzundur. $X$'siz bir cümle için @thm:gent-omega-complete teoreminin sonlu yükseklikleri daha küçüktür, ama bu türetimler $A$'nın doğru olup olmadığını sormaz.
:::

::: figure fig:gent-induction {fig=f13-gent-induction width=0.95}
$X(x)$ için tümevarım aksiyomunun türetimi bir tarak olarak. $n$ numaralı diş, $\neg X(0), E, X(n)$'nin yüksekliği $2n$ olan bir türetimidir. ω-kuralı dişleri $\omega$ yüksekliğinde birleştirir. Bir dişten sonrakine iki adım götürür: bir $\wedge$ adımı ve bir $\exists$ adımı.
:::

Bu lemma tümevarımın ne olduğunu söyler. Sabit her $n$ için tümevarım, $n$ adımlık sonlu bir zincirdir. Aksiyom bütün uzunluklardaki zincirleri birleştirir ve bu tek adımın bedeli $\omega$ ordinalidir.

## Sonlu türetimlerden sonsuz dallı türetimlere

::: lemma lem:gent-finite (Sonlu türetimler) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\mathcal{L}_A(X)$ dili için @def:focl-calculus içindeki hesapta $\vdash^{m}_{\rho} \Gamma$ olsun. $\sigma$, her serbest değişkenin yerine bir sayı koysun ve $\Gamma\sigma$, ortaya çıkan kapalı formüllerin değer biçimlerinin kümesi olsun. O zaman sonsuz dallı hesapta $\vdash^{m}_{\rho} \Gamma\sigma$ olur.
:::

::: proof
$m$ üzerinde tümevarım kullanırız.

*Aksiyomlar.* $\Lambda$, $\Gamma$'nın literallerinin kümesi olsun. Bu küme geçerlidir. $\Gamma\sigma$'nın sonsuz dallı hesabın bir aksiyomu olmadığını varsayalım. $M$, $\neg X(n)$'nin $\Gamma\sigma$ içinde olduğu bütün $n$'lerin kümesi olsun. $(\mathbb{N}, M)$ yapısına bakın ve değişkenlere $\sigma$'nın değerlerini verin. $\Lambda$ içindeki $X$'siz literaller yanlıştır. $\Lambda$ içindeki bir $\neg X(t)$ literali yanlıştır, çünkü $t$'nin değeri $M$ içindedir. $\Lambda$ içinde, $t$'nin değerinin $n$ olduğu bir $X(t)$ literali için, $\neg X(n)$ literali $\Gamma\sigma$ içinde değildir. Bu yüzden $n$, $M$ içinde değildir ve $X(t)$ yanlıştır. $\Lambda$'nın bütün literalleri tek bir yapıda yanlıştır ve bu, $\Lambda$'nın seçimiyle çelişir.

$\forall$ *kuralı.* Öncül $\Gamma, A[y/x]$'tir ve $y$, $\Gamma, \forall x \, A$ sonucunda serbest değildir. $\sigma_n$, $y$ için $n$ alınmış $\sigma$ olsun. $\sigma_n$ için hipotez gereğince $\Gamma\sigma, A(n)$ elimizdedir; burada $A(n)$'de öbür değişkenler için $\sigma$'nın sayıları vardır. Yükseklikler bütün $n$ için en çok $m - 1$'dir. ω-kuralı iddiayı verir.

$\exists$ *kuralı.* Öncül $\Gamma, A[t/x]$'tir. $n$, $t$'nin $\sigma$ altındaki değeri olsun. $A[t/x]\sigma$'nın değer biçimi $A(n)$'dir, dolayısıyla hipotez $\exists$ kuralının $n$ sayısıyla olan öncülünü verir.

*Öbür kurallar.* Aynı kalırlar ve bir kesme formülünün rankı değişmez.
:::

@fig:gent-embedding, $\forall$ kuralının durumunu gösterir. $y$ serbest değişkenli tek bir sonlu türetim, aynı biçimde sonsuz sayıda türetime dönüşür.

::: figure fig:gent-embedding {fig=f13-gent-embedding width=1.0}
Sonlu bir türetim ve sonsuz görüntüsü. Solda $y$ değişkeni herhangi bir sayıyı temsil eder. Sağda, son kuralın üstündeki türetimin her $n$ sayısı için bir kopyası vardır. Yükseklik iki yanda aynıdır.
:::

::: theorem thm:gent-embedding (Gömme) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$A$, $\mathsf{PA}(X) \vdash A$ olan bir cümle olsun. O zaman $\vdash^{\omega + m}_{\rho} A$ olan $m$ ve $\rho$ doğal sayıları vardır; burada $A$, değer biçimini temsil eder.
:::

::: proof
@prop:gent-calculus gereğince $\mathsf{PA}(X)$'in $B_1, \dots, B_k$ aksiyomları ve Bölüm 2'nin hesabında $\neg B_1, \dots, \neg B_k, A$'nın bir türetimi vardır. @lem:gent-finite gereğince aynı sekuenti sonsuz dallı hesapta sonlu bir yükseklikle elde ederiz. Her $B_i$'nin de kesmesiz bir türetimi vardır. $\mathsf{Q}$ aksiyomları $X$'siz doğru cümlelerdir, dolayısıyla @thm:gent-omega-complete gereğince yükseklikleri sonludur. Tümevarım aksiyomlarının yükseklikleri @lem:gent-induction gereğince $\omega + 4 + k_i$'dir.

Şimdi $B_1$'i, sonra $B_2$'yi kesin ve böyle sürdürün. $c$, $4 + k_i$ sayılarının en büyüğü olsun. Verilen bütün türetimlerin yüksekliği en çok $\omega + c$'dir. Birinci kesme, yüksekliği $\omega + c + 1$ olan $\neg B_2, \dots, \neg B_k, A$'yı verir ve $k$ kesmeden sonra yüksekliği $\omega + c + k$ olan $A$'yı elde ederiz. $\rho$, bütün $B_i$'lerin ranklarından büyük ve en az birinci türetimin kesme rankı kadar olan bir sayı olsun.
:::

::: example ex:gent-embedding (Küçük bir teorem)
$\forall x \, (0 + x = x)$ cümlesinin $\mathsf{PA}$ içinde üç aksiyomdan bir ispatı vardır: Q4, Q5 ve $0 + x = x$ için $J$ tümevarım aksiyomu. $\neg J, \neg \mathrm{Q4}, \neg \mathrm{Q5}, \forall x \, (0 + x = x)$'in Bölüm 2'nin hesabındaki bir türetiminin yüksekliği 7'dir ve kesmesi yoktur. $J$'de başka serbest değişken yoktur, bu yüzden yüksekliği $\omega + 4$'tür. Üç kesme $\omega + 7$ yüksekliğini verir. $J$ formülünün rankı 4'tür, bu yüzden kesme rankı 5'tir.

@ex:gent-left-identity örneğinden yüksekliği 1 olan bir türetim biliyoruz. Gömme kısa bir türetim aramaz. Elimizdeki ispatı çevirir.
:::

Gömme, @prop:gent-omega-sound gereğince $\mathsf{PA}(X)$'in tutarlı olduğunu zaten gösterir. Sonraki kısımda ikinci bir ispat elde ederiz ve bu ispat, türetimin satırlarının doğru olduğunu kullanmaz.

::: check chk:gent-embedding

1. $\mathsf{PA}(X)$ içindeki bir ispat, önünde bir ve üç niceleyici bulunan iki tümevarım aksiyomu kullanır ve $\mathsf{Q}$'nun hiçbir aksiyomunu kullanmaz. Sonsuz dallı türetimin yüksekliği için bir sınır verin.
2. @lem:gent-induction içinde ω-kuralının yüksekliği neden $\omega$'dır da $2r + \omega$ ya da $\omega \cdot 2$ değildir? $2r + \omega$'yı hesaplayın.
3. @lem:gent-finite ispatı, $y$'nin sonuçta serbest olmadığını nerede kullanır?
:::
