---
title: Bedava kümeler
source: content/F13-proof-theory/10-second-order-arithmetic/07-soar-conservation.md
source_hash: "ff2a4ac8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{ACA}_0$ teorisi reel sayılardan ve sonsuz ağaçlardan söz eder, $\mathsf{PA}$ etmez. Bu yüzden $\mathsf{ACA}_0$ çok daha güçlü görünür. Sayılar hakkında da daha çok şey bilir mi? Küme içermeyen bir cümle, örneğin asal sayılar hakkında bir iddia alın. Belki $\mathsf{ACA}_0$ onu kümeler üzerinden dolaylı bir yolla ispatlar, $\mathsf{PA}$ ise ispatlamaz.

Bu olamaz. Nedeni birkaç satırlık bir kurmadır: $\mathsf{PA}$'nın verilen bir modeline kümeler ekleyebilir ve sayılarını olduğu gibi bırakabiliriz.

## Tanımlanabilir kümeleri eklemek

Şimdi standart olmayan sayılar içerebilen $(M, \mathcal{S})$ modellerine ihtiyacımız vardır. $M$, aritmetiğin $\mathcal{L}_A$ dili için bir yapı olsun. $\mathcal{L}_A$'nın, parametre olarak $M$'nin elemanlarını içerebilen bir $D(x)$ formülü $M$'nin bir alt kümesini tanımlıyorsa bu alt küme *tanımlanabilirdir*. Onu bu yolla hem bir $\Sigma_1$ formülü hem bir $\Pi_1$ formülü tanımlıyorsa *$\Delta_1$-tanımlanabilirdir*.

::: lemma lem:soar-definable-sets (Tanımlanabilir kümeleri eklemek) {lean="none: Mathlib has no fragments of arithmetic and no theories of numbers and sets"}

1. $M$, $\mathsf{I}\Sigma_1$'in bir modeliyse ve $\mathcal{S}$ onun $\Delta_1$-tanımlanabilir alt kümelerinin ailesiyse, $(M, \mathcal{S})$, $\mathsf{RCA}_0$'ın bir modelidir.
2. $M$, $\mathsf{PA}$'nın bir modeliyse ve $\mathcal{S}$ onun tanımlanabilir alt kümelerinin ailesiyse, $(M, \mathcal{S})$, $\mathsf{ACA}_0$'ın bir modelidir.
3. $(M, U)$, $X$ sembolü için $U \subseteq M$ kümesiyle, $\mathsf{PA}(X)$'in bir modeli olsun (@def:gent-pax). $\mathcal{S}$, $\mathcal{L}_A(X)$ formüllerinin, $M$'den parametrelerle $(M, U)$'da tanımladığı bütün alt kümelerin ailesi olsun. O zaman $U \in \mathcal{S}$'dir ve $(M, \mathcal{S})$, $\mathsf{ACA}_0$'ın bir modelidir.
:::

@fig:soar-conservation 2. maddeyi gösterir.

::: figure fig:soar-conservation {fig=f13-soar-conservation width=0.9}
$\mathsf{PA}$'nın bir modeli ve eklediğimiz kümeler. Modelin sayıları aynı kalır: önce standart sayılar, sonra standart olmayanlar. Bir serbest değişkenli, belki parametre olarak modelin sayılarını içeren her formül bir küme verir. Resimde $c$ standart olmayan bir çift sayıdır. Son satırdaki standart sayılar kümesi aileye ait değildir.
:::

::: example ex:soar-cut (Elde etmediğimiz bir küme)
$M$, $\mathsf{PA}$'nın standart olmayan sayılar içeren bir modeli olsun. $0, 1, 2, \dots$ standart sayıları $M$'nin bir $N$ alt kümesidir. $N$, $\mathcal{S}$ ailesinde midir? 0'ı içerir ve $n$ ile birlikte $n + 1$'i de içerir. Bir $D(x)$ formülü $N$'yi tanımlasaydı, $D$ için $M$'de doğru olan tümevarım aksiyomu $N = M$'yi verirdi. Demek ki $N \notin \mathcal{S}$'dir. $N$'yi ekleseydik tümevarım aksiyomu yanlış olurdu. Tanımlanabilir kümeleri ekleyip daha fazlasını eklemememizin nedeni budur.
:::

::: proof {of=lem:soar-definable-sets}
Modeller hakkında akıl yürütüyoruz. Her maddede $M$, $\mathsf{Q}$'nun bir modelidir. Demek ki kontrol edilecek iki şey vardır: kavrama ve $\mathcal{S}$'den parametreleri olan formüller için tümevarım.

*2. ve 3. madde.* $A(n)$, $M$'den parametreleri ve $Z_1, \dots, Z_r \in \mathcal{S}$ küme parametreleri olan aritmetik bir formül olsun. $D_i$, $Z_i$'yi tanımlayan bir formül olsun. $A(n)$'deki her $t \in Z_i$ atomik formülünün yerine $D_i(t)$'yi koyun. Sonuç olan $A^*(n)$, $\mathcal{L}_A$'nın, 3. maddede $\mathcal{L}_A(X)$'in bir formülüdür. Örneğin $Z$, $M$'nin asallarının kümesi olsun. O zaman $\exists y \, ( y \in Z \wedge n = y + y )$, $D(y)$, “$y$ bir asal sayıdır” demek olmak üzere, $\exists y \, ( D(y) \wedge n = y + y )$ olur. $A^*(n)$ formülü, $A(n)$ ile aynı $n \in M$'ler için doğrudur. Demek ki $\{ n : A(n) \}$ kümesi $\mathcal{S}$'dedir ve bu, kavramadır. $A$ için tümevarım, $A^*$ için tümevarımla aynıdır ve bu, $\mathsf{PA}$'nın ya da $\mathsf{PA}(X)$'in bir aksiyomudur. 3. maddede $U$'yu $X(x)$ formülü tanımlar.

*1. madde.* Aynı yerine koymayı kullanırız, ama şimdi formülün sınıfına dikkat etmeliyiz. Şunu iddia ediyoruz: $\mathcal{L}_2$'nin, $M$'den ve $\mathcal{S}$'den parametreleri olan her *sınırlı* $\theta$ formülü, $M$'de $\mathcal{L}_A$'nın hem bir $\Sigma_1$ formülüne hem bir $\Pi_1$ formülüne denktir. $\theta$ üzerinde tümevarım kullanırız.

- Küme içermeyen atomik bir formül sınırlıdır, dolayısıyla iki sınıfa da aittir. $t \in Z$ için $Z$'yi tanımlayan iki formülü alın.
- $\neg \theta$ için $\theta$'nın iki formülünü değilleyin. Bu, sınıfların yerini değiştirir.
- $\theta \wedge \theta'$ ve $\theta \vee \theta'$ için niceleyicileri öne taşıyın.
- Formül $\forall x \le t \, \theta$ olsun. $\Pi_1$ formülü hemen elde edilir, çünkü $\forall x \le t$ bir evrensel niceleyici daha demektir. $\Sigma_1$ formülü için $\forall x \le t$, bir $\Sigma_1$ formülünün önünde durur. Burada koleksiyona ihtiyacımız vardır: @thm:frag-collection gereğince $M$, $\mathsf{B}\Sigma_1$'i sağlar, dolayısıyla @lem:frag-bounded bir $\Sigma_1$ formülü verir. $\exists x \le t \, \theta$ durumu değillemeyle çıkar.

Demek ki $M$'de, $\mathcal{S}$'den parametreleri olan her $\Sigma^0_1$ formülü bir $\Sigma_1$ formülüne, her $\Pi^0_1$ formülü de bir $\Pi_1$ formülüne denktir. Dolayısıyla $\Sigma^0_1$ formülleri için tümevarım doğrudur. Bir $\Sigma^0_1$ formülü ile bir $\Pi^0_1$ formülü bütün $n$'ler için uyuşuyorsa $\Delta_1$-tanımlanabilir bir küme tanımlarlar. Demek ki özyinelemeli kavrama doğrudur.
:::

## İki teorem

::: theorem thm:soar-rca-conservative (RCA₀ ve IΣ₁) {lean="none: Mathlib has no fragments of arithmetic and no theories of numbers and sets"}
$A$, $\mathcal{L}_A$'nın bir cümlesi olsun. O zaman ancak ve ancak $\mathsf{I}\Sigma_1 \vdash A$ ise $\mathsf{RCA}_0 \vdash A$'dır.
:::

::: proof
$\mathsf{I}\Sigma_1$, $A$'yı ispatlıyorsa $\mathsf{RCA}_0$ da ispatlar, çünkü $\mathsf{I}\Sigma_1$'in aksiyomları onda vardır. Şimdi $\mathsf{I}\Sigma_1$'in $A$'yı ispatlamadığını varsayalım. Tamlık teoremi gereğince $\mathsf{I}\Sigma_1$'in, $A$'nın yanlış olduğu bir $M$ modeli vardır. $\Delta_1$-tanımlanabilir kümeleri ekleyin. @lem:soar-definable-sets lemmasının 1. maddesi gereğince $\mathsf{RCA}_0$'ın bir $(M, \mathcal{S})$ modelini elde ederiz. $A$ cümlesi yalnızca $M$'den söz eder, dolayısıyla hâlâ yanlıştır. Demek ki $\mathsf{RCA}_0$, $A$'yı ispatlamaz.
:::

::: theorem thm:soar-aca-conservative (ACA₀ ve PA) {lean="none: Mathlib has no Peano arithmetic with its proofs"}

1. $A$, $\mathcal{L}_A$'nın bir cümlesi olsun. O zaman ancak ve ancak $\mathsf{PA} \vdash A$ ise $\mathsf{ACA}_0 \vdash A$'dır.
2. $A(X)$, serbest küme değişkeni $X$ olan, serbest ya da bağlı başka küme değişkeni ve serbest sayı değişkeni olmayan bir $\mathcal{L}_2$ formülü olsun. O zaman ancak ve ancak $\mathsf{PA}(X) \vdash A(X)$ ise $\mathsf{ACA}_0 \vdash A(X)$'tir. Burada $t \in X$ ve $X(t)$ aynı atomik formülün iki yazılışıdır.
:::

::: proof
*1. madde.* $\mathsf{ACA}_0$'da her aritmetik formül için tümevarım vardır, dolayısıyla $\mathsf{PA}$'nın bütün aksiyomlarını ve onların bütün sonuçlarını ispatlar. $\mathsf{PA}$, $A$'yı ispatlamıyorsa $\mathsf{PA}$'nın, $A$'nın yanlış olduğu bir $M$ modelini alın. Lemmanın 2. maddesi gereğince $M$, tanımlanabilir alt kümeleriyle birlikte $\mathsf{ACA}_0$'ın bir modelidir. $A$ cümlesi yalnızca $M$'den söz eder, dolayısıyla hâlâ yanlıştır.

*2. madde.* $\mathsf{ACA}_0$, $X$ parametreli bütün aritmetik formüller için tümevarımı, dolayısıyla $\mathsf{PA}(X)$'in aksiyomlarını ispatlar. Şimdi $\mathsf{PA}(X)$'in $A(X)$'i ispatlamadığını varsayalım. O zaman $\mathsf{PA}(X)$'in, onun yanlış olduğu bir $(M, U)$ modeli vardır. Lemmanın 3. maddesi, $\mathsf{ACA}_0$'ın $U \in \mathcal{S}$ olan bir $(M, \mathcal{S})$ modelini verir. Serbest $X$ değişkeninin değeri $U$ ise $A(X)$ bu modelde yanlıştır. Demek ki $\mathsf{ACA}_0$, $A(X)$'i ispatlamaz.
:::

Hangi cümleler kapsanır? @thm:soar-rca-conservative teoreminde ve @thm:soar-aca-conservative teoreminin 1. maddesinde: serbest ya da bağlı küme değişkeni içermeyen *bütün* cümleler. Sayılar üzerindeki niceleyicilerin sayısı önemli değildir, dolayısıyla bu, $\Pi_2$ cümleleri üzerine bir teoremden fazlasıdır. Ama “sınırlı ve artan her dizinin bir limiti vardır” gibi, bir kümeden söz eden bir cümle kapsanmaz. $\mathsf{PA}$ onu yazamaz bile.

Bundan hemen iki sonuç çıkar. $\mathsf{ACA}_0$, $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlamaz, çünkü $\mathsf{PA}$ ispatlamaz. Ayrıca, @sec:soar-omega-models kısmında söylediğimiz gibi, $\mathsf{RCA}_0$ bütün $\Sigma^0_2$ formülleri için tümevarımı ispatlamaz. Çünkü $\mathsf{I}\Sigma_1$, $\mathsf{I}\Sigma_2$'nin bütün aksiyomlarını ispatlamaz (@thm:frag-consistency) ve bunlar küme değişkeni içermeyen cümlelerdir. Bütün ω-modelleri bu cümleleri sağlar. Demek ki hiçbir ω-modeli bize bu boşluğu gösteremezdi.

## ACA₀'ın ordinali

Bölüm 4, $\mathsf{PA}$'yı $\varepsilon_0$ ordinaliyle ölçtü. $\mathsf{ACA}_0$'ın ordinali nedir? İnsan şunu söylemek ister: “$\mathsf{PA}$ ile aynı şeyleri ispatlar, dolayısıyla ordinali de aynıdır.” Ama bu acelecilik olur. @def:gent-proof-theoretic-ordinal tanımı gereğince ordinal, $\sqsubset$ sıralaması boyunca tümevarımın $X$ kümesi için geçerli olduğunu söyleyen $\mathrm{TI}_\sqsubset(X)$ formülünün ispatlarıyla ilgilidir. Bu formülde bir küme değişkeni vardır. Demek ki @thm:soar-aca-conservative teoreminin 1. maddesi onun hakkında hiçbir şey söylemez. 2. maddeye ihtiyacımız vardır.

::: corollary cor:soar-aca-ordinal (ACA₀'ın ordinali) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathsf{ACA}_0$'ın ispat teorisi ordinali $\varepsilon_0$'dır.
:::

::: proof
Tanım, $\mathcal{L}_A(X)$ dilindeki teorilerden söz eder. Bu yüzden $T$, $X$ serbest küme değişkeni olarak alınmak üzere $\mathsf{ACA}_0 \vdash A(X)$ olan bütün $\mathcal{L}_A(X)$ cümleleri $A(X)$'in kümesi olsun. $\mathsf{ACA}_0$'ın ordinali, $T$'nin ordinali demektir. @thm:soar-aca-conservative teoreminin 2. maddesi gereğince $T$, $\mathsf{PA}(X)$'in bütün teoremlerinin kümesidir. Demek ki $T$, $\mathsf{PA}(X)$'in aksiyomlarını içerir, teoremleri her $U \subseteq \mathbb{N}$ için $(\mathbb{N}, U)$'da doğrudur ve ordinali $\mathsf{PA}(X)$'inkidir. Bu, @cor:gent-ordinal-of-pa gereğince $\varepsilon_0$'dır.
:::

Serbest küme değişkeni olan bir $A(X)$ formülü ancak ve ancak $\forall X \, A(X)$ ispatlanabilirse ispatlanabilir. Demek ki $\mathsf{ACA}_0$, “her küme $\varepsilon_0$'a kadar tümevarımı sağlar” cümlesini ispatlamaz.

::: check chk:soar-conservation

1. $\forall X \, \exists Y \, \forall n \, ( n \in Y \leftrightarrow n \notin X )$ cümlesi @thm:soar-rca-conservative ile kapsanır mı?
2. @lem:soar-definable-sets lemmasının 1. maddesi koleksiyon gerektirir. 2. ve 3. maddeler onu nerede gerektirir?
3. Bir arkadaşınız $\mathsf{ACA}_0$ ile, belli bir programın her girdide durduğunu ispatlıyor. $\mathsf{PA}$ bunu ispatlar mı?
:::
