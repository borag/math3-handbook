---
title: Standart sayılı modeller
source: content/F13-proof-theory/10-second-order-arithmetic/03-soar-omega-models.md
source_hash: "6ac5009b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{RCA}_0$'ın bir teoremi *ispatlamadığını* nasıl gösteririz? Teoremin yanlış olduğu bir model veririz. Bir modelin sayıları ve kümeleri vardır ve hiç kimse bizi standart olmayan sayılar almaya zorlamaz. Bu kısımda standart sayıları, yani $\mathbb{N}$'yi tutuyor ve yalnızca kümeleri seçiyoruz.

## Küme aileleri

::: definition def:soar-omega-model (ω-modelleri) {lean="none: planned for the Lean module of this chapter, and not yet done"}
$\mathbb{N}$'nin alt kümelerinden oluşan boş olmayan bir $\mathcal{S}$ ailesine **ω-modeli** (ω-model) denir. $\mathcal{L}_2$'nin bir cümlesi, $(\mathbb{N}, \mathcal{S})$ yapısında doğruysa $\mathcal{S}$'de doğrudur. Orada sayı değişkenleri, alışılmış $S$, $+$, $\cdot$ ve $<$ ile $\mathbb{N}$'yi, küme değişkenleri de $\mathcal{S}$'yi dolaşır.
:::

ω harfi, doğal sayılar kümesinin eski adıdır. “Model” burada her aile için söylenir, yalnızca bir teori onda doğruysa değil. $T$'nin bütün aksiyomları doğruysa “*$T$'nin* bir ω-modeli” deriz.

Küme değişkeni içermeyen bir cümlenin doğruluk değeri her ω-modelinde aynıdır, çünkü sayılar aynıdır. Tümevarım aksiyomu da her ω-modelinde doğrudur ve her formül için tümevarım da öyledir. Çünkü bir $n$, $A(n)$'yi sağlamıyorsa standart doğal sayılar arasında böyle bir en küçük $n$ vardır. Bu 0 değildir, dolayısıyla $n - 1$'den $n$'ye adım yürümez. Bu akıl yürütme teorinin dışında yapılır. Boş olmayan her doğal sayı kümesinin bir en küçük elemanı olduğunu kullanır; bunu *bütün* kümeler için, $\mathcal{S}$'de olmayanlar için de kullanır.

Demek ki bir ω-modeli için yalnızca kavrama bir sorudur. Özyinelemeli kavrama için cevap A. Turing'in adını taşır.

::: definition def:soar-turing-ideal (Turing idealleri) {lean="none: planned for the Lean module of this chapter, and not yet done"}
$\mathbb{N}$'nin alt kümelerinden oluşan ve şu iki özelliği taşıyan boş olmayan bir $\mathcal{S}$ ailesine **Turing ideali** (Turing ideal) denir:

1. $X \in \mathcal{S}$ ve $Y \le_T X$ ise $Y \in \mathcal{S}$'dir;
2. $X \in \mathcal{S}$ ve $Y \in \mathcal{S}$ ise $X \oplus Y \in \mathcal{S}$'dir.
:::

F5'ten hatırlayın: $Y \le_T X$, bir programın, $X$'in elemanları hakkında bir [[oracle-machine|kâhine]] soru sorabilirse $Y$'ye karar verdiği anlamına gelir (@def:ahier-turing-reducible). Birinci özellik, ailenin bir elemandan hesaplanabilen her şeyi içerdiğini söyler. İkincisi, aynı anda iki elemana soru sormamıza izin verir.

::: example ex:soar-three-ideals (Üç ideal ve ideal olmayan bir aile)

1. Bütün hesaplanabilir kümelerin $\mathrm{REC}$ ailesi bir Turing idealidir. En küçüğü budur: Bir idealin bir $X$ elemanı vardır ve her $Y$ hesaplanabilir kümesi $Y \le_T X$'i sağlar.
2. Her $X$ kümesi için, $Y \le_T X$ olan bütün $Y$'lerin ailesi bir idealdir, çünkü $Y \le_T X$ ve $Z \le_T X$ ise $Y \oplus Z \le_T X$'tir. Sayılabilir bir ailedir, çünkü yalnızca sayılabilir çoklukta program vardır.
3. $\mathbb{N}$'nin bütün alt kümelerinin ailesi bir idealdir.
4. Hesaplanabilir sayılabilir kümeler bir ideal değildir. $K$ bunlardan biridir ve tümleyeni $K$'dan hesaplanabilir, ama hesaplanabilir sayılabilir değildir.
:::

@fig:soar-ideals bir ideali bir bölge olarak gösterir.

::: figure fig:soar-ideals {fig=f13-soar-ideals width=0.8}
Bütün kümeler arasında bir Turing ideali. Bir küme, hesaplayabildiği bir kümenin üstünde durur. Hesaplanabilir kümeler en alttadır. Bölgedeki bir küme, altındaki her şeyi getirir; bölgedeki iki küme de $\oplus$ birleşimlerini getirir. Bölgenin en yüksek bir noktası olmak zorunda değildir.
:::

## Kavrama hesaplamadır

Sonraki lemma formüller ile programlar arasında çeviri yapar. Bir $\Sigma^0_1$ formülü ve bir $\Pi^0_1$ formülünün ikisi de $\mathbb{N}$'de $Y$'yi tanımlıyorsa, $Y \subseteq \mathbb{N}$ kümesinin *$X$'te $\Delta^0_1$* olduğunu söyleriz. Formüllerin parametreleri sayılar ve $X$ kümesi olabilir. Onlara $A(n)$ ve $B(n)$ diyoruz.

::: lemma lem:soar-delta-computable (Bir sınıfın iki betimlemesi) {lean="none: Mathlib does not link the runs of oracle machines with formulas"}
$Y$, ancak ve ancak $Y \le_T X$ ise $X$'te $\Delta^0_1$'dir.
:::

::: proof
Bu, teorilerin dışında, $\mathbb{N}$ hakkında bir ispattır.

*Formüllerden bir programa.* $A(n)$, $\exists \vec{y} \, \theta$ ve $B(n)$, $\forall \vec{y} \, \theta'$ olsun. Verilen sayılar için, $X$ kâhinli bir program $\theta$ ve $\theta'$ sınırlı formüllerine karar verir, çünkü sınırlı bir niceleyici sonlu sayıda test gerektirir ve bir $t \in X$ formülü kâhine bir sorudur. Program $n$ girdisinde, $\theta$'yı ya da $\neg \theta'$'yı sağlayan bir tane bulana kadar bütün $\vec{y}$ sayı listelerini dolaşır. Birinci durumda “$n \in Y$”, ikincisinde “$n \notin Y$” cevabını verir. Durumlardan biri ortaya çıkar, çünkü $A(n)$ ya da $\neg B(n)$ doğrudur.

*Bir programdan formüllere.* $e$ kâhinli programı $Y$'ye $X$'ten karar versin. Bir çalışma yalnızca sonlu sayıda soru sorar. Demek ki $n \in Y$, ancak ve ancak sıfır ve birlerden oluşan, aşağıdakileri sağlayan sonlu bir $\sigma$ dizgisi ve bir $t$ sayısı varsa sağlanır:

1. $\sigma$'nın uzunluğunun altındaki her $i$ için, $\sigma(i)$ basamağı ancak ve ancak $i \in X$ ise 1'dir;
2. soruları $\sigma$ cevaplarsa, $e$'nin $n$ üzerindeki çalışması en çok $t$ adımda 1 çıktısıyla durur (@prop:ahier-use).

$s$ sayısı $\sigma$'yı kodlasın. @prop:ahier-contraction gereğince $\mathbb{N}$ üzerinde karar verilebilir her bağıntı bir $\Sigma_1$ formülüyle tanımlanır, tümleyeni de öyle. 2. koşul $n$, $s$ ve $t$'nin karar verilebilir bir bağıntısıdır. 1. koşulda “$\sigma(i) = 1$”, $s$ ve $i$'nin karar verilebilir bir bağıntısıdır ve “uzunluğun altındaki her $i$ için” niceleyicisi zarar vermez: Sonlu sayıda $i$ için, bütün tanıklara ortak bir sınır yeter. Demek ki “$n \in Y$”, $X$'te $\Sigma^0_1$'dir. Aynısı, 0 çıktısıyla, $n \notin Y$ için bir $\Sigma^0_1$ formülü verir ve onun değillemesi $Y$ için bir $\Pi^0_1$ formülüdür.
:::

::: theorem thm:soar-turing-ideals (RCA₀'ın ω-modelleri) {lean="none: planned for the Lean module of this chapter, and not yet done"}
$\mathbb{N}$'nin alt kümelerinden oluşan bir $\mathcal{S}$ ailesi, ancak ve ancak bir Turing idealiyse $\mathsf{RCA}_0$'ın bir ω-modelidir.
:::

::: proof
Yine teorilerin dışında akıl yürütüyoruz.

*Bir ideal bir modeldir.* $\mathsf{Q}$'nun aksiyomları ve tümevarım aksiyomları her ω-modelinde doğrudur. Bir @eq:soar-delta-comprehension kavrama aksiyomunu ele alalım. Parametrelerine değerler verin; bunlar bazı sayılar ve $\mathcal{S}$'deki $X_1, \dots, X_r$ kümeleridir. $A(n)$ ve $B(n)$'nin bütün $n$'ler için uyuştuğunu varsayalım ve $Y$ onların tanımladığı küme olsun. $X = X_1 \oplus (X_2 \oplus \dots)$ parametrelerin $\oplus$ birleşimi olsun. ($r = 0$ ise bir $X \in \mathcal{S}$ alın.) 2. özellik gereğince $X \in \mathcal{S}$'dir. Bir $t \in X_i$ atomik formülü $X$ hakkında bir önermedir, dolayısıyla $Y$, $X$'te $\Delta^0_1$'dir. @lem:soar-delta-computable gereğince $Y \le_T X$ ve 1. özellik gereğince $Y \in \mathcal{S}$'dir.

*Bir model bir idealdir.* $\mathcal{S}$, $\mathsf{RCA}_0$'ın bir ω-modeli olsun. Tanım gereği boş değildir. $X, Y \in \mathcal{S}$ ise şu sınırlı formül
$$ \exists m \le n \, \bigl( ( n = m + m \wedge m \in X ) \vee ( n = S(m + m) \wedge m \in Y ) \bigr) $$
$X \oplus Y$'yi tanımlar, dolayısıyla $X \oplus Y \in \mathcal{S}$'dir. $X \in \mathcal{S}$ ve $Y \le_T X$ ise lemma gereğince $Y$, $X$'te $\Delta^0_1$'dir ve $X$ parametreli kavrama $Y \in \mathcal{S}$'yi verir.
:::

## RCA₀'ın ispatlamadığı şeyler

Artık @sec:soar-opening kısmının sorusu için aracımız var.

::: example ex:soar-no-limit (Limiti olmayan bir model)
$\mathsf{RCA}_0$'ın $\mathrm{REC}$ ω-modelinde @eq:soar-specker içindeki $c_0, c_1, \dots$ dizisini alın. Dizi hesaplanabilirdir, dolayısıyla sayılardan rasyonel sayılara bir fonksiyon olarak modele aittir. Modelde, dizinin hiç azalmadığı ve 1'in altında kaldığı doğrudur. Modelin bir $x$ gerçek sayısının onun limiti olduğunu varsayalım. $x$'i temsil eden dizi hesaplanabilirdir, dolayısıyla $x$ hesaplanabilir bir gerçek sayı olurdu. Bu, @prop:soar-specker ile çelişir.

Demek ki “sınırlı ve artan her dizinin bir limiti vardır” cümlesi $\mathsf{RCA}_0$'ın bir modelinde yanlıştır ve $\mathsf{RCA}_0$ onu ispatlamaz.
:::

Bu akıl yürütmenin ne yaptığına dikkat edin. Limitin var olduğunu biz biliyoruz. *Model* bunu bilmez, çünkü bu küme onun kümeleri arasında değildir.

İki uyarı. Birincisi, $\mathrm{REC}$'te ya da bütün Turing ideallerinde doğru olan bir önerme $\mathsf{RCA}_0$'da ispatlanabilir olmak zorunda değildir. Bütün ω-modelleri bütün formüller için tümevarımı sağlar, $\mathsf{RCA}_0$'da ise tümevarım yalnızca $\Sigma^0_1$ formülleri için vardır. Örneğin $\mathsf{RCA}_0$, @thm:soar-rca-conservative teoreminden göreceğimiz gibi, bütün $\Sigma^0_2$ formülleri için tümevarımı ispatlamaz. Demek ki $\mathsf{RCA}_0$ *içindeki* bir ispatta her tümevarıma bakmalıyız. İkincisi, her model bir ω-modeli değildir. @sec:soar-conservation kısmında, $\mathbb{N}$'de olmayan sayılar içeren modellere ihtiyacımız olacak.

::: check chk:soar-omega-models

1. Bütün sonlu kümelerin ailesi $\mathsf{RCA}_0$'ın bir ω-modeli midir?
2. “Hesaplanabilir olmayan bir küme vardır” cümlesi, $Y \le_T K$ olan bütün $Y$'lerin ailesinde doğru mudur? $\mathrm{REC}$'te doğru mudur? (Cümlenin $\mathcal{L}_2$'de yazılabildiğini kabul edin.)
3. @thm:soar-turing-ideals teoreminin ispatında, parametrelerin küme olabileceğini nerede kullanırız?
:::
