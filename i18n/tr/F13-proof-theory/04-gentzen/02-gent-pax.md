---
title: Küme değişkenli Peano aritmetiği
source: content/F13-proof-theory/04-gentzen/02-gent-pax.md
source_hash: "b1f51bca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Peano aritmetiği hakkında iki şeyi bilmek istiyoruz: $0 = 1$'i ispatlamadığını ve iyi sıralama olduğunu ispatlayabildiği iyi sıralamaların ne kadar uzun olduğunu. İkinci soru için $\mathsf{PA}$'nın dili yeterli değildir. “$A$ özelliğini taşıyan her sayıya ulaşılır” önermesini her seferinde tek bir $A$ formülü için söyleyebilir. Bir sıralamanın iyi sıralama olduğunu söylemek için herhangi bir kümeden söz edebilmek gerekir. Dile yapılan küçük bir ekleme bunu sağlar.

## Aksiyomu olmayan bir sembol

::: definition def:gent-pax (Küme değişkenli $\mathsf{PA}$) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathcal{L}_A(X)$ dili, aritmetiğin diline (@def:pa-language) bir tane daha tekli bağıntı sembolü, yani $X$ *küme değişkeni* eklenerek elde edilir. $\mathsf{PA}(X)$ teorisinin aksiyomları, $\mathsf{Q}$ aksiyomları (@def:pa-robinson) ve $\mathcal{L}_A(X)$'in başka serbest değişkenleri de olabilen her $A(x)$ formülü için şu *tümevarım aksiyomunun* evrensel kapanışıdır:
$$ A(0) \wedge \forall x \, \bigl( A(x) \rightarrow A(S(x)) \bigr) \rightarrow \forall x \, A(x) . $$ {#eq:gent-induction-axiom}
*$X$'siz* bir formül, $\mathcal{L}_A$'nın bir formülüdür.
:::

$X$'in ne olduğunu söyleyen bir aksiyom yoktur. Yalnızca tümevarımın onun için geçerli olduğunu biliriz. Demek ki $X$, keyfî bir sayı kümesini temsil eder. Bir $M \subseteq \mathbb{N}$ kümesi için $(\mathbb{N}, M)$, $X(n)$'nin $n \in M$ anlamına geldiği doğal sayılar yapısı olsun. $\mathsf{PA}(X)$'in bütün aksiyomları her $M$ için $(\mathbb{N}, M)$'de doğrudur. Bu yüzden $\mathsf{PA}(X)$'in her teoremi bütün $M$ kümeleri için doğrudur (@thm:fnd-soundness).

Bir ispatta $X$'in yerine bir formül de konabilir.

::: proposition prop:gent-substitution (Küme değişkeni için bir formül) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$B(x)$, $\mathcal{L}_A(X)$'in bir formülü olsun ve $A[B/X]$, $A$ içindeki her $X(t)$ atomunun yerine $B(t)$ koymanın sonucu olsun. $\mathsf{PA}(X) \vdash A$ ise $\mathsf{PA}(X) \vdash A[B/X]$ olur. $B$, $X$'siz bir formülse $\mathsf{PA} \vdash A[B/X]$ olur. Özel olarak, $\mathsf{PA}(X)$ ile $\mathsf{PA}$, $X$'siz aynı formülleri ispatlar.
:::

::: proof
İspatın bağlı değişkenlerini ve özdeğişkenlerini, hiçbiri $B$ içinde serbest olmayacak biçimde yeniden adlandırın. Sonra ispatın her yerinde $X$'in yerine $B$ koyun. Mantığın her kuralı aynı kuralın bir örneği olarak kalır. $\mathsf{Q}$ aksiyomları $X$ içermez. $C(x)$ için tümevarım aksiyomu, $C[B/X]$ için tümevarım aksiyomu olur; burada $B$'nin serbest değişkenleri kapanışa girer. $B$'de $X$ yoksa yeni ispatın hiçbir formülünde $X$ yoktur. Son iddia için $A$, $X$'siz olsun ve $B$ olarak $x = x$ alın. O zaman $A[B/X]$, $A$'dır.
:::

Demek ki $\mathsf{PA}(X)$ aritmetiğe hiçbir teorem eklemez. Bütün kümeler hakkında aynı anda konuşan teoremler ekler.

## Herhangi bir küme için sonlu ötesi tümevarım

$y \sqsubset x$, $X$'siz ve başka serbest değişkeni olmayan bir formül olsun. Tanımladığı $\mathbb{N}$ üzerindeki bağıntı için de aynı sembolü kullanırız. Şöyle yazarız:
$$ \begin{aligned} \mathrm{Prog}_\sqsubset(X) \; &= \; \forall x \, \bigl( \forall y \, (y \sqsubset x \rightarrow X(y)) \rightarrow X(x) \bigr) , \\ \mathrm{TI}_\sqsubset(X) \; &= \; \mathrm{Prog}_\sqsubset(X) \rightarrow \forall x \, X(x) . \end{aligned} $$ {#eq:gent-ti}
Burada niceleyiciler bütün sayılar üzerinde değişir. Sözle söylersek, $X$, bütün öncellerini içerdiği her sayıyı içeriyorsa bütün sayıları içerir.

::: proposition prop:gent-ti-truth (Cümlenin söylediği) {lean="none: Mathlib has the core of the proof, induction along a well-founded relation, but not the sentence"}
Ancak ve ancak $\sqsubset$, $\mathbb{N}$ üzerinde iyi temelli bir bağıntıysa $\mathrm{TI}_\sqsubset(X)$ cümlesi bütün $M \subseteq \mathbb{N}$ için $(\mathbb{N}, M)$'de doğrudur.
:::

::: proof
$\sqsubset$ iyi temelliyse ve $\mathrm{Prog}_\sqsubset(X)$, $M$ için doğruysa @prop:tfr-well-founded-induction gereğince $M = \mathbb{N}$ olur. Karşıt olarak, $\sqsubset$'nin iyi temelli olmadığını varsayalım. O zaman boş olmayan bir $Z$ kümesinin minimal elemanı yoktur. $M = \mathbb{N} \setminus Z$ olsun. $n$'nin bütün öncelleri $M$ içindeyse $n$, $Z$ içinde değildir, çünkü orada minimal olurdu. Demek ki $n \in M$ olur ve $\mathrm{Prog}_\sqsubset(X)$, $M$ için doğrudur. Ama $M \ne \mathbb{N}$'dir.
:::

$X$'in yerinde bir $A(x)$ formülü varsa cümle daha az şey söyler: Yalnızca bir küme sınanır. $\mathsf{PA}(X)$, $\mathrm{TI}_\sqsubset(X)$'i ispatlarsa @prop:gent-substitution gereğince $\mathsf{PA}$ onu $X$'siz her $A$ formülü için ispatlar ve bütün bu ispatlar tek bir ispattan gelir. $X$'in serbest olduğu bir ispat, “$\mathsf{PA}$, $\sqsubset$'nin bir iyi sıralama olduğunu bilir” iddiasının bu dilin izin verdiği en güçlü biçimidir.

Bölüm 3'ün kodları için @def:onot-ti-schema tanımından, niceleyicileri kodlarla sınırlanmış $\mathrm{Prog}(X)$ ve $\mathrm{TI}(\alpha, X)$ elimizdedir. Bunlar @eq:gent-ti içine şöyle oturur. Bir $\alpha$ kodu için $y \prec_\alpha x$, $x$ ve $y$'nin $y \prec x$ ve $x \prec \alpha$ olan kodlar olduğunu söylesin. $\varepsilon_0$ için son koşulu atın. Bütün öbür sayıların önceli yoktur.

::: lemma lem:gent-two-forms (Sonlu ötesi tümevarımın iki biçimi) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\alpha$ bir kod olsun.

1. $\mathsf{PA}(X) \vdash \mathrm{TI}(\varepsilon_0, X) \rightarrow \mathrm{TI}_{\prec_{\varepsilon_0}}(X)$.
2. $\mathsf{PA}(X)$, $B(x) = (x \prec \alpha \rightarrow X(x))$ formülü için $\mathrm{TI}(\alpha, B)$'yi ispatlarsa $\mathrm{TI}_{\prec_\alpha}(X)$'i de ispatlar.
:::

::: proof
İki maddede de $\mathsf{PA}(X)$ içinde çalışır ve $\mathrm{Prog}_{\prec_\alpha}(X)$'i varsayarız; madde 1'de $\alpha = \varepsilon_0$'dır. Önceli olmayan bir sayı $X$ içindedir. Demek ki kod olmayan bütün sayılar, madde 2'de ayrıca $\alpha \preceq x$ olan bütün $x$ kodları $X$ içindedir. Geriye $x \prec \alpha$ olan kodlara bakmak kalır.

1. $x$, bütün $y \prec x$ kodları için $X(y)$'nin geçerli olduğu bir kod olsun. Bunlar $x$'in öncelleridir, dolayısıyla $X(x)$ geçerlidir. Bu, $\mathrm{Prog}(X)$'tir ve $\mathrm{TI}(\varepsilon_0, X)$, bütün $x$ kodları için $X(x)$'i verir.
2. $\mathrm{Prog}(B)$'yi gösteririz. $x$, bütün $y \prec x$ kodları için $B(y)$'nin geçerli olduğu bir kod olsun ve $x \prec \alpha$ olsun. Her $y \prec x$, $y \prec \alpha$'yı sağlar, dolayısıyla $X(y)$ geçerlidir. Bu yüzden $X(x)$ geçerlidir ve bu, $B(x)$'i ispatlar. O zaman $\mathrm{TI}(\alpha, B)$, bütün $x \prec \alpha$ için $X(x)$'i verir.
:::

::: remark rem:gent-order-formula (Sıralama bileşik bir formüldür)
$\operatorname{Code}$ ve $\prec$ sembolleri aritmetiğin dilinde yoktur. @def:onot-ti-schema içinde olduğu gibi, $\mathsf{PA}$'ya çevirileri, yani ilkel özyinelemeli fonksiyonların grafikleri için formülleri temsil ederler (@def:hilp-contains-pra). Demek ki $y \prec x$ niceleyicili bir formüldür. Neden $\mathsf{PRA}$'daki gibi her ilkel özyinelemeli fonksiyon için bir sembol eklemiyoruz? Kısım 4.8'de ilkel özyinelemeli bir fonksiyonun kapalı terimlerle hesap yapması ve değerlerini bulması gerekir. $0$, $S$, $+$ ve $\cdot$ içeren terimler için bunu yapabilir. Kapalı bir terim bütün ilkel özyinelemeli fonksiyonların sembollerini içerebilirse değeri, terimin hesaplanabilir ama ilkel özyinelemeli olmayan bir fonksiyonudur. Küçük dilin bedeli Kısım 4.6'da ödenir; orada $y \prec x$'in niceleyicileri özen gerektirir.
:::

## Bölüm 2'nin hesabında teori

Bundan sonra formüller değilleme normal biçimindedir (@def:focl-negation-normal-form) ve $A^*$ çevirisi için de $A$ yazarız. O zaman $A(x)$ için tümevarım aksiyomu şudur:
$$ \bigl( \neg A(0) \vee \exists x \, (A(x) \wedge \neg A(S(x))) \bigr) \vee \forall x \, A(x) . $$ {#eq:gent-induction-nnf}
Şunu söyler: $A$, $0$'da geçersizdir ya da $A$'nın kaybolduğu bir adım vardır ya da $A$ her yerde geçerlidir. $\mathrm{Prog}_\sqsubset(X)$ formülü ve değillemesi şuna dönüşür:
$$ \begin{aligned} \mathrm{Prog}_\sqsubset(X) \; &= \; \forall x \, \bigl( \exists y \, (y \sqsubset x \wedge \neg X(y)) \vee X(x) \bigr) , \\ \neg \mathrm{Prog}_\sqsubset(X) \; &= \; \exists x \, \bigl( \forall y \, (\neg (y \sqsubset x) \vee X(y)) \wedge \neg X(x) \bigr) . \end{aligned} $$ {#eq:gent-prog-nnf}

::: proposition prop:gent-calculus (Sekuentlerle $\mathsf{PA}(X)$) {lean="none: neither calculus is in Mathlib"}
$A$, $\mathcal{L}_A(X)$'in bir cümlesi olsun. Ancak ve ancak $\mathsf{PA}(X)$'in şu özelliği taşıyan sonlu sayıda $B_1, \dots, B_k$ aksiyomu varsa $\mathsf{PA}(X) \vdash A$ olur: Aşağıdaki sekuent,
$$ \neg B_1, \dots, \neg B_k, A $$ {#eq:gent-axioms-left}
@def:focl-calculus içindeki tek yanlı hesapta türetilebilirdir. Aynısı $\mathsf{PA}$ ve $X$'siz formüller için de geçerlidir.
:::

::: proof
$A$'nın $\mathsf{PA}(X)$ içindeki bir ispatı, doğal çıkarımda sonlu bir türetimdir, dolayısıyla sonlu sayıda $B_1, \dots, B_k$ aksiyomu kullanır. Demek ki $B_1, \dots, B_k \vdash A$. @prop:focl-equivalent gereğince bu, ancak ve ancak @eq:gent-axioms-left sekuenti türetilebilirse doğrudur. Hesapta $X$, öbürleri gibi bir bağıntı sembolüdür.
:::

@prop:focl-equivalent ispatı doğal çıkarımın kurallarını birbiri ardından ele alır ve her biri için sekuentlerle bir türetim parçası yazar. Demek ki $A$'nın bir ispatının kodunu alıp @eq:gent-axioms-left sekuentinin bir türetimini veren ilkel özyinelemeli bir fonksiyon vardır. $\mathsf{PRA}$ bunu ispat üzerinde bir tümevarımla kontrol edebilir. @sec:gent-names kısmına kadar buna ihtiyacımız yoktur.

::: check chk:gent-pax

1. $\forall x \, X(x) \vee \exists x \, \neg X(x)$, $\mathsf{PA}(X)$'in bir teoremi midir? Ya $\forall x \, X(x)$?
2. $y \sqsubset x$, $y = S(x)$ formülü olsun. $\mathrm{TI}_\sqsubset(X)$ bütün $M$ için $(\mathbb{N}, M)$'de doğru mudur? Değilse yanlış olduğu bir $M$ kümesi verin.
3. $M$, $\alpha = 0$ olmak üzere $\prec_\alpha$ için ilerleyiciyse $M$ içinde hangi sayılar vardır?
:::
