---
title: Üç ilke
source: content/F13-proof-theory/08-fragments/02-frag-principles.md
source_hash: "a126af04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda teorileri belirliyoruz. Formül sınıflarını niceleyicileriyle tanımlarız. Sonra sayıların sıralamasını kullanmanın üç yolunu karşılaştırırız: tümevarım, en küçük sayı ve sonlu sayıda sayı için ortak bir sınır.

## Niceleyicileri saymak

$\mathcal{L}_A$'nın bir formülündeki her niceleyici $\forall x < t$ ya da $\exists x < t$ biçimindeyse formülün *sınırlı* olduğunu anımsayın (@def:pa-delta-zero). Verilen sayılar için sonlu bir kontrol, sınırlı bir formüle karar verir. $x < S(t)$ için $x \le t$, bir değişken listesi için $\vec{y}$ yazarız.

::: definition def:frag-classes (Formül sınıfları) {lean="none: Mathlib has no classes of arithmetical formulas by quantifiers"}
$\mathcal{L}_A$'nın bir formülü sınırlıysa $\Sigma_0$'da ve $\Pi_0$'dadır. $n \ge 0$ için

1. $\Sigma_{n + 1}$, $A$ $\Pi_n$'de olmak üzere $\exists \vec{y} \, A$ formüllerinin kümesidir,
2. $\Pi_{n + 1}$, $A$ $\Sigma_n$'de olmak üzere $\forall \vec{y} \, A$ formüllerinin kümesidir.

$\vec{y}$ listesi boş olabilir. Bir $T$ teorisi $A$'nın $\Sigma_n$'deki bir formüle denk olduğunu ispatlıyorsa $A$, *$T$'de $\Sigma_n$'dir* deriz.
:::

Demek ki $P$ sınırlıysa $\exists y \, P(x, y)$ $\Sigma_1$'dedir ve $B$ sınırlıysa $\forall y \, \exists z \, B$ $\Pi_2$'dedir. Değişkenleri değil, $\exists$ ile $\forall$ arasındaki değişimleri sayarız. Boş bir listeye izin verilir, dolayısıyla $\Sigma_n$'deki ya da $\Pi_n$'deki her formül hem $\Sigma_{n + 1}$'de hem $\Pi_{n + 1}$'dedir. $\mathcal{L}_A$'nın her formülü bir $\Sigma_n$'deki bir formüle denktir, çünkü her formülün bir prenex biçimi vardır.

Üç işlem her teoride bedavadır. Bir $\Sigma_n$ formülünün değillemesi $\Pi_n$'dir, bir $\Pi_n$ formülününki de $\Sigma_n$'dir. $A$ ve $B$ $\Sigma_n$ ise $A \wedge B$ ve $A \vee B$ de, $n \ge 1$ için $\exists y \, A$ da öyledir. Bunu görmek için değişkenleri yeniden adlandırın ve niceleyicileri öne taşıyın: önce iki formülün en dıştaki listelerini birlikte, sonra bir sonrakileri. Önde duran *sınırlı* bir niceleyici bedava değildir. $\forall x \le a \, \exists y \, \theta$ formülünün niceleyicileri $\Sigma_1$ için yanlış sıradadır. Bu probleme birazdan döneceğiz.

## Tümevarım ve en küçük sayı

::: definition def:frag-sigma-induction (Σₙ tümevarımı ve en küçük sayı ilkesi) {lean="none: Mathlib has no fragments of arithmetic"}
$\mathsf{I}\Sigma_0$ teorisinin aksiyomları, $\mathsf{Q}$'nun Q1 ile Q8 arası aksiyomları (@def:pa-robinson) ile, başka serbest değişkenleri de olabilen her sınırlı $A(x)$ formülü için şu tümevarım aksiyomudur:
$$ A(0) \wedge \forall x \, \bigl( A(x) \rightarrow A(S(x)) \bigr) \rightarrow \forall x \, A(x) $$ {#eq:frag-induction}
Bir $\Gamma$ formül sınıfı için:

1. $\Sigma_n$'deki bütün $A$'lar için @eq:frag-induction şemasına **Σₙ tümevarımı** (Σₙ induction) denir. $\mathsf{I}\Sigma_n$ teorisi, bu şema eklenmiş $\mathsf{I}\Sigma_0$'dır; $\mathsf{I}\Pi_n$ ise $\Pi_n$ için şema eklenmiş $\mathsf{I}\Sigma_0$'dır.
2. $\Gamma$'daki bütün $A$'lar için aşağıdaki şemaya **sınıf için en küçük sayı ilkesi** (least number principle for a class) denir; burada sınıf $\Gamma$'dır:
$$ \exists x \, A(x) \rightarrow \exists x \, \bigl( A(x) \wedge \forall y < x \; \neg A(y) \bigr) $$ {#eq:frag-least}
$\mathsf{L}\Sigma_n$ ve $\mathsf{L}\Pi_n$ teorileri, $\Sigma_n$ için ve $\Pi_n$ için bu şema eklenmiş $\mathsf{I}\Sigma_0$'dır.
:::

Bütün teorilerin tabanı aynı $\mathsf{I}\Sigma_0$'dır. Taban olarak $\mathsf{Q}$'nun aksiyomları yetmez, çünkü $\mathsf{Q}$ toplamanın değişmeli olduğunu bile ispatlamaz (@prop:pa-q-not-commutative). $\mathsf{I}\Sigma_0$'da $+$ ve $\cdot$'nın @prop:pa-add-commutative önermesindeki yasaları ve sıralamanın @prop:pa-order önermesindeki yasaları vardır. Öbür değişkenleri parametre olarak tutarsanız bunların ispatlarındaki tümevarımlar niceleyici gerektirmez. @ex:frag-four-proofs içindeki ikinci ispat gereğince kalanlı bölme de vardır. Bu olguları ayrıca belirtmeden kullanırız.

$\mathsf{PA}$, bütün $\mathsf{I}\Sigma_n$'lerin birlikte ispatladığı formülleri ispatlar. Bir ispat sonlu sayıda aksiyom kullanır, dolayısıyla $\mathsf{PA}$'nın her teoremi bir $\mathsf{I}\Sigma_n$'nin teoremidir. Bu teoriler $\mathsf{PA}$'nın *parçalarıdır*.

“Vardır” için tümevarım ile “her” için tümevarım arasında bir fark var mıdır? Aşağıdaki örnek birinin öbürüne nasıl çevrileceğini gösterir.

::: example ex:frag-turn (Yukarı yerine aşağı gitmek)
$P(y)$ bir $\Sigma_1$ formülü olsun ve $D(x)$, “$x$'in altındaki hiçbir $y$'nin $P$ özelliği yoktur” desin. Bu, bir $\Pi_1$ formülü olan $\forall y < x \; \neg P(y)$'dir. $D(0)$'ın sağlandığını ve $D(x)$'in her zaman $D(S(x))$'i gerektirdiğini varsayalım. $D(a)$'yı istiyoruz ve elimizde yalnızca $\Sigma_1$ formülleri için tümevarım vardır.

$D(a)$'nın sağlanmadığını varsayalım. $a$'dan aşağı iner ve başarısızlığı yanımızda taşırız. Şu formüle bakın:
$$ E(x) = \exists z \, \bigl( z + x = a \wedge \exists y < z \; P(y) \bigr) , $$
bu, $D$'nin $a - x$ yerinde sağlanmadığını söyler. $\Sigma_1$'dir. $E(0)$ sağlanır. $D$, $S(z)$'de sağlanmıyorsa $z$'de de sağlanmaz, dolayısıyla $E(x)$, $E(S(x))$'i gerektirir. $\Sigma_1$ tümevarımıyla $E(a)$ sağlanır. Ama $E(a)$, $D(0)$'ın sağlanmadığını söyler; bu bir çelişkidir.

Şimdi sayılar alın. $P$ yalnızca 4 ve 9 için sağlansın ve $a = 6$ olsun. O zaman $D(0), \dots, D(4)$ doğru, $D(5)$ ve $D(6)$ yanlıştır. $E(0)$ ve $E(1)$ doğru, $E(2)$ yanlıştır. Demek ki aşağı inerken adım, $E(1)$ ile $E(2)$ arasında bozulur. Bu, $D(4)$'ten $D(5)$'e olan adımdır ve 4, $P$ özelliği olan en küçük sayıdır.
:::

En küçük sayı ilkesi, bir tümevarımı tersten okuyunca geriye kalandır. Her yerde sağlanmayan bir özelliğin, sağlanmadığı bir ilk yer vardır.

::: theorem thm:frag-induction-least (Bir ilkenin dört biçimi) {lean="none: Mathlib has no fragments of arithmetic"}
Her $n \ge 0$ için $\mathsf{I}\Sigma_n$, $\mathsf{I}\Pi_n$, $\mathsf{L}\Sigma_n$ ve $\mathsf{L}\Pi_n$ teorileri aynı formülleri ispatlar.
:::

::: proof
$n = 0$ için $\Sigma$ ve $\Pi$ aynı şeydir ve 1. ve 2. adımlar yeter.

1. *Tümevarım en küçük sayıyı verir: $\mathsf{I}\Pi_n$, $\mathsf{L}\Sigma_n$'yi ispatlar.* $A$ $\Sigma_n$'de olsun, $A(a)$ sağlansın ve $A(x)$ olan bir en küçük $x$ bulunmadığını varsayalım. $D(x)$, $\forall y \, (y < x \rightarrow \neg A(y))$ olsun. Bu, $n \ge 1$ için $\Pi_n$'dir, $n = 0$ için sınırlıdır. $D(0)$ sağlanır. $D(x)$ sağlanıyorsa $A(x)$ sağlanmaz, çünkü yoksa en küçük olan $x$ olurdu. Demek ki $D(S(x))$ sağlanır. Tümevarımla $D(S(a))$ sağlanır; bu, $A(a)$ ile çelişir.
2. *En küçük sayı tümevarımı verir: $\mathsf{L}\Sigma_n$, $\mathsf{I}\Pi_n$'yi, $\mathsf{L}\Pi_n$ de $\mathsf{I}\Sigma_n$'yi ispatlar.* $B(0)$'ın ve bütün $x$'ler için $B(x) \rightarrow B(S(x))$'in sağlandığını, ama $B(a)$'nın sağlanmadığını varsayalım. $\neg B(b)$ olan en küçük $b$'yi alın. 0 değildir, dolayısıyla $b = S(c)$'dir. $c < b$ olduğundan $B(c)$, dolayısıyla $B(b)$ sağlanır. Bu bir çelişkidir. $B$ $\Pi_n$'deyse $\neg B$ $\Sigma_n$'dir; $B$ $\Sigma_n$'deyse $\neg B$ $\Pi_n$'dir.
3. *$\mathsf{I}\Sigma_n$ ve $\mathsf{I}\Pi_n$ birbirini ispatlar.* Bu, @ex:frag-turn örneğinin genel biçimidir. $B(0)$'ın ve bütün $x$'ler için $B(x) \rightarrow B(S(x))$'in sağlandığını, ama $B(a)$'nın sağlanmadığını varsayalım. $B$ $\Pi_n$'deyse $\exists z \, ( z + x = a \wedge \neg B(z) )$ için $\Sigma_n$ tümevarımı kullanın. $B$ $\Sigma_n$'deyse $\forall z \, ( z + x = a \rightarrow \neg B(z) )$ için $\Pi_n$ tümevarımı kullanın. İki durumda da formül, $B$'nin $a - x$'te sağlanmadığını söyler. $x = 0$ için sağlanır. $B$, $S(z)$'de sağlanmıyorsa $z$'de de sağlanmaz, dolayısıyla adım geçerlidir. $x = a$ için $\neg B(0)$ elde ederiz; bu bir çelişkidir.
4. *$n \ge 1$ için $\mathsf{I}\Sigma_n$, $\mathsf{L}\Pi_n$'yi ispatlar.* $A$ $\Pi_n$'de olsun. Adım 1'i tekrarlamak isterdik. $D(x) = \forall y < x \; \neg A(y)$ formülü şimdi bir $\Sigma_n$ formülünün önünde sınırlı bir niceleyicidir. $D(x)$, $\mathsf{I}\Sigma_n$'de $\Sigma_n$ ise adım 1 $\Sigma_n$ tümevarımıyla işler. @lem:frag-bounded (matriste $y < x$'i, $y \ne x$ ile birlikte $y \le x$ olarak yazın), @thm:frag-collection teoreminin 1. maddesi gereğince $\mathsf{I}\Sigma_n$'nin içerdiği bir teori için bunu söyler. İkisinin de ispatı adım 4'ü kullanmaz.
:::

## Sonlu sayıda sayı için ortak bir sınır

Adım 4 üçüncü ilkeye götürür. Her $x \le a$ için $A(x, y)$ olan bir $y$ bulunduğunu varsayalım. $x \le a$ sayıları sonlu sayıdadır. Her biri için bir $y$ seçin ve bunların en büyüğü $w$ olsun. O zaman her $x \le a$ için bir $y \le w$ vardır. Demek ki sınırı olmayan bir niceleyici bir sınır kazanır ve bir tek $w$ sayısı birçok sayının yerini alır. @fig:frag-collection bunu gösterir.

::: figure fig:frag-collection {fig=f13-frag-collection width=0.95}
Yedi $x$ sayısı ve her birinin üstünde bir $y$ tanığı. $w = 9$ yüksekliğindeki doğru en yüksek noktadan geçer ve başka hiçbir nokta onun üstünde değildir. Koleksiyondan sonra her $y$ için arama bu doğruda durabilir.
:::

::: definition def:frag-collection (Koleksiyon) {lean="none: Mathlib has no fragments of arithmetic"}
Bir $\Gamma$ formül sınıfı için, $\Gamma$'da olan ve başka serbest değişkenleri de olabilen bütün $A$'lar için olan şu şemaya **koleksiyon şeması** (collection schema) denir:
$$ \forall x \le a \; \exists \vec{y} \, A(x, \vec{y}) \rightarrow \exists w \; \forall x \le a \; \exists \vec{y} \le w \; A(x, \vec{y}) $$ {#eq:frag-collection}
$n \ge 1$ için $\mathsf{B}\Sigma_n$ teorisi, $\Sigma_n$ için koleksiyon eklenmiş $\mathsf{I}\Sigma_0$'dır. $n \ge 0$ için $\mathsf{B}\Pi_n$ teorisi, $\Pi_n$ için koleksiyon eklenmiş $\mathsf{I}\Sigma_0$'dır.
:::

B harfi İngilizce “bound” (sınır) sözcüğünden gelir. $\mathsf{B}\Sigma_{n + 1}$ ve $\mathsf{B}\Pi_n$ teorileri aynıdır. $A$, $A'$ $\Pi_n$'de olmak üzere $\exists \vec{z} \, A'$ ise koleksiyonu $A'$'ya ve daha uzun olan $\vec{y}, \vec{z}$ listesine uygulayın. Elde ettiğiniz $w$ sınırı $\vec{y}$ için iyidir ve $\vec{z}$ için olan sınırı unutabilirsiniz.

::: example ex:frag-pigeonhole (Sonsuz sayıda güvercin)
Her sayı $k$ renkten birini alır. O zaman bir renk tekrar tekrar, her sınırın ötesinde kullanılır. Sınırlı $C(z, i)$ formülü $z$'nin renginin $i$ olduğunu söylesin ve karşıtını varsayalım:
$$ \forall i < k \; \exists y \; \forall z \, \bigl( z > y \rightarrow \neg C(z, i) \bigr) . $$
Demek ki her renk bir $y$ yerinde sona erer. $\exists y$'den sonraki formül $\Pi_1$'dir. Onun için koleksiyon, sonrasında $k$'nin altındaki hiçbir rengin kullanılmadığı bir tek $w$ sayısı verir. O zaman $w + 1$ sayısının rengi yoktur; bu bir çelişkidir. Bu, $\mathsf{B}\Sigma_2$'de bir ispattır.

Örneğin 3 renk 12, 40 ve 7 yerlerinde sona ersin. O zaman $w = 40$'tır ve 41 sayısı renksiz kalır.
:::

Koleksiyon, sınırlı niceleyicilerle ilgili problemi giderir.

::: lemma lem:frag-bounded (Sınırlı niceleyiciler) {lean="none: Mathlib has no fragments of arithmetic"}
$m \ge 1$ olsun. $\mathsf{B}\Sigma_m$'de, $\Sigma_m$'deki her $A$ için $\forall x \le t \, A$ formülü $\Sigma_m$'dir ve $\Pi_m$'deki her $A$ için $\exists x \le t \, A$ formülü $\Pi_m$'dir.
:::

::: proof
İkinci iddia birincisinden değillemeyle çıkar. $m$ üzerinde tümevarım kullanırız. $A$, $A'$ $\Pi_{m - 1}$'de olmak üzere $\exists \vec{y} \, A'$ olsun. Koleksiyon gereğince
$$ \forall x \le t \; \exists \vec{y} \, A' \;\; \leftrightarrow \;\; \exists w \; \forall x \le t \; \exists \vec{y} \le w \; A' . $$
Sağdan sola yön mantık gereğince geçerlidir. $m = 1$ ise $\exists w$'den sonraki parça sınırlıdır. $m > 1$ ise $\mathsf{B}\Sigma_m$, $\mathsf{B}\Sigma_{m - 1}$'i içerir ve hipotez gereğince $\exists \vec{y} \le w \, A'$ $\Pi_{m - 1}$'dir. Bir $\Pi_{m - 1}$ formülünün önündeki $\forall x \le t$ niceleyicisi bir $\Pi_{m - 1}$ formülü verir. Demek ki formülün bütünü $\Sigma_m$'dir.
:::

Öbür iki durum, $\Sigma_m$'nin önünde $\exists x \le t$ ve $\Pi_m$'nin önünde $\forall x \le t$, koleksiyon gerektirmez. Koleksiyon tümevarımın düzeyleri arasında nerede durur?

::: theorem thm:frag-collection (İki düzey arasında koleksiyon) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 0$ olsun.

1. $\mathsf{I}\Sigma_{n + 1}$, $\mathsf{B}\Sigma_{n + 1}$'in bütün aksiyomlarını ispatlar.
2. $\mathsf{B}\Sigma_{n + 1}$, $\mathsf{I}\Sigma_n$'nin bütün aksiyomlarını ispatlar.
:::

Madde 1'de tanıkları birbiri ardına, tümevarımla toplarız. Madde 2'de daha iyi bir fikir vardır. $\exists \vec{y} \, \theta$ için bir tümevarım yalnızca bir $a$ sayısına kadar gider. $a$'ya kadar olan yerler için bir tek $w$ sınırı yeter. Demek ki formülün yerine daha basit olan $\exists \vec{y} \le w \, \theta$'yı koyabiliriz.

::: proof

1. Teorilerin dışında, $n$ üzerinde tümevarım kullanırız. Koleksiyonu $\Pi_n$'deki bir $A$ formülü için ispatlamak yeter. $\mathsf{I}\Sigma_{n + 1}$'de çalışın, $\forall x \le a \, \exists \vec{y} \, A(x, \vec{y})$'yi varsayın ve şöyle olsun:
$$ C(z) = \exists w \; \forall x \le z \; \bigl( x \le a \rightarrow \exists \vec{y} \le w \; A(x, \vec{y}) \bigr) . $$
*$C$ $\Sigma_{n + 1}$'dir.* $n = 0$ için $\exists w$'den sonraki parça sınırlıdır. $n \ge 1$ için teori $\mathsf{I}\Sigma_n$'yi, dolayısıyla hipotez gereğince $\mathsf{B}\Sigma_n$'yi içerir. @lem:frag-bounded gereğince $\exists w$'den sonraki parça $\Pi_n$'dir.

   *Tümevarım.* $C(0)$ için $w$, $A(0, \vec{y})$ olan bir $\vec{y}$ listesindeki en büyük sayı olsun. $w$ $C(z)$ için iyiyse ve $S(z) \le a$ ise $S(z)$ için bir $\vec{y}$ listesi alın. $w$ ve $\vec{y}$ arasındaki en büyük sayı $C(S(z))$ için iyidir. $S(z) > a$ ise $w$'nin kendisi iyidir. Demek ki $C(a)$ sağlanır ve iddia budur.

2. Yine $n$ üzerinde tümevarım kullanırız. $n = 0$ için ispatlanacak bir şey yoktur. $n \ge 1$ olsun. O zaman $\mathsf{B}\Sigma_{n + 1}$, $\mathsf{B}\Sigma_n$'yi içerir, dolayısıyla hipotez gereğince $\mathsf{I}\Sigma_{n - 1}$'i ve onunla birlikte $\mathsf{I}\Pi_{n - 1}$'i ispatlar. $\theta$ $\Pi_{n - 1}$'de olmak üzere $A(x) = \exists \vec{y} \, \theta(x, \vec{y})$ olsun. $A(0)$'ı ve bütün $x$'ler için $A(x) \rightarrow A(S(x))$'i varsayalım. $A(a)$'yı istiyoruz.

   *Bir sınır.* Her $x$ için $\theta(x, \vec{y}) \vee \neg A(x)$ olan bir $\vec{y}$ listesi vardır: $A(x)$ sağlanıyorsa bir tanık, sağlanmıyorsa herhangi bir liste alın. $\theta(x, \vec{y}) \vee \neg A(x)$ formülü $\Pi_n$'dir. Demek ki koleksiyon, her $x \le a$ için iyi olan bir $\vec{y} \le w$ listesi bulunacak biçimde bir $w$ verir. Bu şu demektir:
$$ \forall x \le a \; \bigl( A(x) \leftrightarrow A_w(x) \bigr) \qquad \text{burada} \qquad A_w(x) = \exists \vec{y} \le w \; \theta(x, \vec{y}) . $$ {#eq:frag-bounded-copy}
*Kopya için tümevarım.* $n = 1$ için $A_w$ formülü sınırlıdır. $n \ge 2$ için @lem:frag-bounded gereğince $\Pi_{n - 1}$'dir. İki durumda da $x \le a \rightarrow A_w(x)$ için tümevarım elimizdedir. $x = 0$ için sağlanır, çünkü $A(0)$ sağlanır. $x$ için sağlanıyorsa ve $S(x) \le a$ ise $A_w(x)$, demek ki $A(x)$, demek ki $A(S(x))$, dolayısıyla $A_w(S(x))$ sağlanır. $x = a$ için $A_w(a)$'yı ve $A(a)$'yı elde ederiz.
:::

$n = 0$ için yalnızca sınırlı formüller için koleksiyon da isteyebilirdik. Bu $\mathsf{B}\Pi_0$'dır ve $\mathsf{B}\Sigma_1$ ile aynıdır. Demek ki ayrı bir $\mathsf{B}\Sigma_0$ basamağı yoktur. @fig:frag-ladder sonucu gösterir: tümevarımın ve koleksiyonun sırayla geldiği bir merdiven.

::: figure fig:frag-ladder {fig=f13-frag-ladder width=0.9}
Parçaların merdiveni. Her ok bir teoriden daha zayıf bir teoriye götürür. Bir kutudaki dört teori aynıdır, aralarındaki her kutunun iki teorisi de aynıdır. Hiçbir ok ters çevrilemez.
:::

::: theorem thm:frag-strict (Merdivendeki kapsamalar kesindir; Parsons, Lessan, Paris ve Kirby) {lean="none: stated without proof"}
Her $n \ge 0$ için, $\mathsf{I}\Sigma_n$ $\mathsf{B}\Sigma_{n + 1}$'in en az bir aksiyomunu ispatlamaz ve $\mathsf{B}\Sigma_{n + 1}$ $\mathsf{I}\Sigma_{n + 1}$'in en az bir aksiyomunu ispatlamaz.
:::

Bu teoremi ispatlamıyoruz. Birinci yarısı H. Lessan'a ve ondan bağımsız olarak J. Paris ile L. Kirby'ye aittir ve aritmetik modelleri kullanır [@pariskirby1978]. İkinci yarısı zaten C. Parsons'ın makalesinde vardır [@parsons1970]. Bu bölümün sonuçlarından da çıkar ve bunu @sec:frag-outlook kısmında gösteririz. $\mathsf{I}\Sigma_n$'den $\mathsf{I}\Sigma_{n + 1}$'e olan basamaklar da kesindir ve $n \ge 1$ için @sec:frag-consistency kısmında tam bir ispat veririz.

::: check chk:frag-principles

1. Hangi sınıflar $\exists y \, (x = y + y)$'yi içerir, hangileri $\exists y \le x \, (x = y + y)$'yi içerir?
2. @thm:frag-induction-least ispatının 1. adımı neden koleksiyon gerektirmez de 4. adımı gerektirir?
3. @thm:frag-collection teoreminin 2. maddesinin ispatında koleksiyonu $\theta$ için değil, $\theta \vee \neg A$ için kullanırız. $\theta$ ile ne yanlış giderdi?
:::
