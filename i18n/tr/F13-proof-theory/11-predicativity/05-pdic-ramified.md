---
title: "Düzeylere konmuş kümeler"
source: content/F13-proof-theory/11-predicativity/05-pdic-ramified.md
source_hash: "f3ff8282"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$, şu iki özelliği taşıyan *her* kümeye ait olan bütün $x$ sayılarının kümesi olsun: Küme 0'ı içerir ve $y$ ile birlikte $y + 3$'ü de içerir. $M$'nin 3'ün katlarının kümesi olduğunu hemen görürsünüz. Ama tanımı bir kez daha okuyun. Her sayı kümesinden söz eder ve $M$ de bunlardan biridir. 5'in $M$'de olup olmadığını öğrenmek için önce $M$'yi bilmemiz mi gerekir?

## Tanımlar için bir kural

Biz başlamadan önce bütün sayı kümeleri varsa yanlış bir şey yoktur. Tanım yalnızca onlardan birini seçer; “bu odadaki en uzun kişi” sözünün zaten odada olan birini seçmesi gibi. Ama bir küme tanımıyla var oluyorsa $M$'nin tanımı bir döngüdür.

Bir tanım, yalnızca tanımladığı şeyden önce var olan şeylerden söz ediyorsa *yüklemseldir*. Matematikteki bütün tanımların bu türden olması isteğine **yüklemsellik** (predicativity) denir. Ondan yana ya da ona karşı bir görüş savunmuyoruz. Onunla ne kadar ileri gidilebileceğini soruyoruz ve her tanımın, önceden neyin var olduğunu söylediği bir dile ihtiyacımız var.

Fikir, kümeleri düzeylere koymaktır. Düzey 0'da, yalnızca sayılar üzerindeki niceleyicilerle tanımlayabildiğimiz kümeler vardır. Düzey 1'de, ayrıca “düzeyi 0 olan bütün kümeler için” diyebilirsek tanımlayabildiğimiz kümeler vardır; düzey 2, düzey 0 ve 1'den söz edebilir ve bu böyle sürer. Düzeyler bütün sonlu düzeylerden sonra da sürer: Düzey $\omega$, sonlu düzeydeki bütün kümelerden söz edebilir.

::: definition def:pdic-ramified (Dallandırılmış formüller ve rankları) {lean="none: planned in math3-lean for a calculus as an inductive type"}

1. *Formüller.* Sonsuz dallı hesabın (@def:gent-omega-rule), $X$ serbest küme değişkenli kapalı formüllerini alırız. Her $\beta \ge 1$ ordinali için $X^{\beta}, Y^{\beta}, \dots$ bağlı küme değişkenlerini, $X^{\beta}(t)$ ve $\neg X^{\beta}(t)$ literalleriyle ve $\forall X^{\beta}$ ve $\exists X^{\beta}$ niceleyicileriyle birlikte ekleriz. Bir formülün *düzeyi*, küme niceleyicilerinin $\beta$ indislerinin en büyüğüdür; küme niceleyicisi yoksa 0'dır.
2. *Kümeler.* *Düzeyi $\beta$ olan bir küme*, $A(x)$, düzeyi $\beta$ olan ve $x$ ile belki $X$ küme değişkeni dışında serbest değişkeni olmayan bir formül olmak üzere bir $\{ x : A(x) \}$ ifadesidir. Ona kısaca $A$ deriz. $F(A)$, $F(X^{\delta})$ formülünde $X^{\delta}(t)$ yerine $A(t)$'nin ve $\neg X^{\delta}(t)$ yerine $\neg A(t)$'nin değilleme normal biçiminin konduğu formüldür. $t$ teriminin bir değişkeni $A$'da bağlıysa önce bağlı olanı yeniden adlandırın.
3. *Kurallar.* @sec:gent-omega-rule kısmındaki gibi, sekuentlerdeki bütün formüller, $F(A)$ da, değer biçiminde alınır. Kurallar, sonsuz dallı hesabın kuralları ve iki kural daha vardır. Düzeyi $\beta$'nın *altında* olan *bütün* $A$ kümeleri için $\Gamma, F(A)$'dan $\Gamma, \forall X^{\beta} F(X^{\beta})$'yı çıkarın. Böyle *bir* $A$ için $\Gamma, F(A)$'dan $\Gamma, \exists X^{\beta} F(X^{\beta})$'yı çıkarın.
4. *Rank.* Bir literalin rankı 0'dır. $\wedge$ ve $\vee$ için iki rankın maksimumunun 1 fazlasını, sayılar üzerindeki bir niceleyici için rankın 1 fazlasını alın ve
$$ \operatorname{rk}(\forall X^{\beta} F) = \operatorname{rk}(\exists X^{\beta} F) = \max \bigl( \omega \cdot \beta , \ \operatorname{rk}(F) + 1 \bigr) . $$ {#eq:pdic-rank}

Bu sisteme **dallandırılmış analiz** (ramified analysis) denir.
:::

$\forall X^{\beta}$'yı “düzeyi $\beta$'nın altında olan bütün kümeler için” diye okuyun. İndis 1'den başlar, çünkü 0'ın altında düzey yoktur. $X$ serbest değişkeni birinin bize verdiği bir kümeyi temsil eder, dolayısıyla $\{ x : X(x) \}$'in düzeyi 0'dır. @fig:pdic-levels düzeyleri raflar olarak gösterir.

::: figure fig:pdic-levels {fig=f13-pdic-levels width=0.9}
Bir raftaki bir tanım, altındaki raflarda bulunan bütün kümeleri sorabilir, kendi rafını soramaz. Örnekteki $M$ kümesi raf 1'de durur, çünkü tanımı raf 0'daki bütün kümeleri sorar. Ayraçlar, üç niceleyicinin hangi raflardan söz ettiğini gösterir.
:::

::: example ex:pdic-ranks (Düzeylerle 3'ün katları)
$F(X^1, x)$ şu formül olsun:
$$ \neg X^1(0) \; \vee \; \exists y \, \bigl( X^1(y) \wedge \neg X^1(y + 3) \bigr) \; \vee \; X^1(x) . $$
Şunu söyler: $X^1$, 0'ı ve $y$ ile birlikte $y + 3$'ü de içeriyorsa $x$'i içerir. Parçaların rankları parantez için 1, $\exists y$ ile 2, iki $\vee$ işaretiyle 3 ve 4'tür. Demek ki $B(x) = \forall X^1 F(X^1, x)$ formülünün rankı $\max(\omega, 5) = \omega$'dır. $B$ kümesinin düzeyi 1'dir.

$B$ ile aynı elemanları olan bir küme var mıdır? Bunu
$$ \exists Y^2 \, \forall x \, \bigl( Y^2(x) \leftrightarrow B(x) \bigr) $$
formülü söyler ve rankı $\max(\omega \cdot 2, \omega + 4) = \omega \cdot 2$'dir. ($\leftrightarrow$'ı $\wedge$ ve $\vee$ ile yazın; bu, ranka 2 ekler.) Onu, $Y^2$'nin yerine $B$'nin konduğu örnekten türetiriz; bu örnek $\forall x \, ( B(x) \leftrightarrow B(x) )$'tir ve rankı $\omega + 3$'tür. $Y^2$'nin yerinde $Y^1$ olsaydı bu örneğe izin verilmezdi. Bir tanım bir küme verir, ama bu, yalnızca daha yüksek düzeylerin söz edebildiği bir kümedir.
:::

## Örnekler daha basittir

$B(x)$ formülü kısadır ve $F(A, x)$ örnekleri uzun olabilir, çünkü $A$, düzeyi 0 olan herhangi bir formül olabilir. Demek ki bir örneğe geçtiğimizde uzunluk azalmaz. Rank azalır ve rankın bu biçimde tanımlanmasının nedeni budur.

::: lemma lem:pdic-instance-rank (Örneklerin rankı daha küçüktür) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\beta \ge 1$ olsun ve $A$, düzeyi $\beta$'nın altında olan bir küme olsun. O zaman $\operatorname{rk}(F(A)) < \operatorname{rk}(\forall X^{\beta} F(X^{\beta}))$ olur.
:::

::: proof

1. *Düzeyi $\gamma$ olan bir formülün rankı $\omega \cdot (\gamma + 1)$'in altındadır.* Bu, literaller için doğrudur. $\omega \cdot (\gamma + 1)$ ordinali bir limittir, dolayısıyla $r$'den büyükse $r + 1$'den de büyüktür. Bu, 1 ekleyen bütün adımları halleder. İndisi $\delta \le \gamma$ olan bir küme niceleyicisi, yine daha küçük olan $\omega \cdot \delta$ ile maksimumu alır.

    Demek ki $A$'nın düzeyi $\gamma < \beta$ ise $\operatorname{rk}(A) < \omega \cdot (\gamma + 1) \le \omega \cdot \beta$ olur.
2. *$F$'nin her $G$ parçası için şunu gösteririz:* $\operatorname{rk}(G) < \omega \cdot \beta$ ise $\operatorname{rk}(G(A)) < \omega \cdot \beta$ olur ve $\operatorname{rk}(G) \ge \omega \cdot \beta$ ise $\operatorname{rk}(G(A)) \le \operatorname{rk}(G)$ olur. $G$ üzerinde tümevarım kullanırız. $X^{\beta}$ içeren bir literal, rankı $\omega \cdot \beta$'nın altında olan $A(t)$'ye ya da onun değillemesine dönüşür. Öbür literaller değişmez. Şimdi $G$ bir ya da iki parçadan yapılmış olsun. $\operatorname{rk}(G) < \omega \cdot \beta$ ise parçaların rankları $\omega \cdot \beta$'nın altındadır ve öyle kalır. $\omega \cdot \beta$ bir limit olduğundan (burada $\beta \ge 1$ kullanılır) $G(A)$'nın rankı da onun altındadır. $\operatorname{rk}(G) \ge \omega \cdot \beta$ ise her $H$ parçası için ya $\operatorname{rk}(H(A)) \le \operatorname{rk}(H)$ ya da $\operatorname{rk}(H(A)) + 1 < \omega \cdot \beta \le \operatorname{rk}(G)$'dir. İki durumda da $\operatorname{rk}(H(A)) + 1 \le \operatorname{rk}(G)$ olur. $G$, indisi $\delta$ olan bir küme niceleyicisiyle başlıyorsa ayrıca $\omega \cdot \delta \le \operatorname{rk}(G)$'dir. Demek ki $\operatorname{rk}(G(A)) \le \operatorname{rk}(G)$ olur.
3. $G = F$ için $\operatorname{rk}(F(A)) < \omega \cdot \beta$ ya da $\operatorname{rk}(F(A)) \le \operatorname{rk}(F)$ elde ederiz. İki durumda da rank $\max(\omega \cdot \beta, \operatorname{rk}(F) + 1)$'in altındadır.
:::

Lemma, tam da tanımların döngüsel olmadığını söyler. $\forall X^{\beta} F$'nin doğru olup olmadığını bilmek istersek $F(A)$ örneklerini sorarız. Onların rankı daha küçüktür ve bu böyle sürer; rankların sonsuz azalan bir dizisi yoktur.

*Düzeyler olmadan bu geçersizdir.* Tek bir $\forall X$ niceleyicisinin bütün kümeler üzerinde, $A = \{ x : \forall X \, F(X) \}$ üzerinde de, değiştiğini varsayın. O zaman $F(A)$ örneği, $\forall X \, F(X)$ formülünün tamamını bir parça olarak içerir. Parçalara daha küçük rank veren hiçbir rank burada azalamaz. Böyle niceleyiciler için bir hesap başka bir fikir gerektirir ve Bölüm 12'de bir ilk durum için böyle bir fikir vardır.

## Bedel

Düzeylerle analiz yapmak hoş değildir. Bir gerçek sayı, rasyonel sayılardan oluşan, en büyük elemanı olmayan ve $q$ ile birlikte daha küçük bütün rasyonel sayıları içeren bir $S$ kümesidir ve rasyonel sayıların kodları vardır. $R(X^{\beta})$ böyle kümeler üzerinde bir koşul olsun ve bu koşulu sağlayan bütün kümelerin ortak bir sınırı olsun. Onların en küçük üst sınırı şudur:

$$ \{ q : \exists X^{\beta} \, ( R(X^{\beta}) \wedge X^{\beta}(q) ) \} . $$ {#eq:pdic-upper-bound}

Bu kümenin düzeyi en az $\beta$'dır, başladığımız kümelerin düzeyleri ise $\beta$'nın altındadır. Demek ki “gerçek sayıların sınırlı her kümesinin bir en küçük üst sınırı vardır” yalnızca şu biçimde doğrudur: Sınır daha yüksek bir düzeyde vardır. “Bütün gerçek sayılar” hakkındaki bir teorem, her düzey için bir teoreme dönüşür.

H. Weyl bunu gördü ve 1918 tarihli kitabında düzey 0'da kaldı [@weyl1918a]. Gerçek sayıların, tek bir formülle verilen bir $S_0, S_1, S_2, \dots$ *dizisi* için en küçük üst sınır $\{ q : \exists n \; q \in S_n \}$'dir. Bu yalnızca sayılar üzerinde bir niceleyici gerektirir ve düzey aynı kalır. Analizin büyük bir bölümü dizilerle yazılabilir. Bölüm 10'un diliyle, $X$ içermeyen, düzeyi 0 olan kümeler aritmetiksel kümelerdir ve bunlar $\mathsf{ACA}_0$'ın bir modelini oluşturur (@exr:soar-arithmetical-sets).

::: check chk:pdic-ramified

1. $\forall X^3 \, ( X^3(0) \vee \exists Y^1 \, \neg Y^1(1) )$'in düzeyini ve rankını bulun.
2. $\exists X^{\omega} \, X^{\omega}(0)$'da $X^{\omega}$'nın yerine hangi kümeler konabilir? Bu formülün rankı nedir?
3. @ex:pdic-ranks içindeki, $Y^2$'nin yerinde $B$ olan örnek, döngüler hakkındaki metinle neden çelişmez?
:::
