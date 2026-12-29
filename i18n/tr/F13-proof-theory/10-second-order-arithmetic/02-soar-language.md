---
title: Sayılar ve kümeler
source: content/F13-proof-theory/10-second-order-arithmetic/02-soar-language.md
source_hash: "001f090b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümeler hakkındaki iddiaları karşılaştırmak için, hepsinin yazılabildiği tek bir dile ihtiyacımız vardır. Bu dil sayılardan ve sayı kümelerinden söz etmeli, başka hiçbir şeyden söz etmemelidir. Fonksiyonlar, kesirler, gerçek sayılar ve ağaçlar kodlanacaktır.

## İki tür değişken

$\mathcal{L}_2$ dilinde iki tür değişken vardır. Küçük $x, y, n, \dots$ harfleri sayılar, büyük $X, Y, \dots$ harfleri sayı kümeleri içindir. Terimler, yalnızca sayı değişkenleriyle, aritmetiğin dilinin terimleridir (@def:pa-language). Yeni bir atomik formül vardır: bir $t$ terimi için $t \in X$. İki türün de niceleyicileri vardır. $X = Y$, $\forall n \, ( n \in X \leftrightarrow n \in Y )$'nin kısaltmasıdır.

::: definition def:soar-second-order-arithmetic (İkinci mertebeden aritmetik) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
Aksiyomları aşağıdakiler olan $\mathcal{L}_2$ teorisi $\mathsf{PA}_2$'ye **ikinci mertebeden aritmetik** (second-order arithmetic) denir:

1. $\mathsf{Q}$'nun sekiz aksiyomu (@def:pa-robinson);
2. *tümevarım aksiyomu* $\forall X \, \bigl( 0 \in X \wedge \forall n \, ( n \in X \rightarrow S(n) \in X ) \rightarrow \forall n \; n \in X \bigr)$;
3. *kavrama* (comprehension) şeması: $\mathcal{L}_2$'nin, $X$'in serbest olmadığı her $A(n)$ formülü için $\exists X \, \forall n \, \bigl( n \in X \leftrightarrow A(n) \bigr)$'nin kapanışı.
:::

F7 aynı $\mathsf{PA}_2$ sembolünü kullanır (@sec:girsn-consistency). Simpson ve makalelerin çoğu $\mathsf{Z}_2$ yazar.

Ad yanıltabilir. “İkinci mertebeden” yalnızca, kümeler için değişkenler olduğu anlamına gelir. Mantık, iki tür için, alışılmış birinci mertebeden mantıktır. $\mathcal{L}_2$ için bir yapı bir $(M, \mathcal{S})$ ikilisidir. Burada $M$ aritmetik için bir yapı, $\mathcal{S}$ de $M$'nin alt kümelerinden oluşan boş olmayan bir ailedir. $\forall X$ niceleyicisi “$\mathcal{S}$'deki bütün $X$'ler için” demektir ve $\mathcal{S}$ bütün alt kümeleri içermek zorunda değildir. Tamlık teoremi geçerlidir: “bir sayıdır” ve “bir kümedir” diye iki yüklemi ve $\in$ için bir bağıntı sembolü olan tek bir tür kullanın ve @prop:henk-any-language önermesini uygulayın. Demek ki $\mathcal{L}_2$'deki bir teori bir cümleyi ispatlamıyorsa, bir $(M, \mathcal{S})$ ikilisi, cümlenin yanlış olduğu bir modeldir.

@fig:soar-sorts iki türü ve aksiyomların ikisi arasında ne yaptığını gösterir.

::: figure fig:soar-sorts {fig=f13-soar-sorts width=0.9}
Sayılar ve kümeler. Bir kavrama aksiyomu bir formül alır ve bir sayı kümesi verir. Tümevarım aksiyomu geriye gider: Bir küme 0'ı içeriyorsa ve ardıl altında kapalıysa bütün sayıları içerir. Beş teorinin sayılar için aksiyomları aynıdır; istedikleri kümelerde ayrılırlar.
:::

## Temel teori

Tam kavrama, analizin gerektirdiğinden çok daha fazla küme verir. Şimdi az küme istiyoruz. @sec:soar-opening kısmının soruları için bir teori, bir programın yapabildiklerini ispatlamalı, daha fazlasını ispatlamamalıdır.

@def:frag-classes tanımının sınıflarını $\mathcal{L}_2$'ye taşıyoruz. Bir formülün her niceleyicisi sınırlı bir sayı niceleyicisiyse formül *sınırlıdır*. Küme değişkenleri içerebilir. $\Sigma^0_n$ ve $\Pi^0_n$, sınırlı formüllerden önceki gibi tanımlanır. Demek ki bir $\Sigma^0_1$ formülü, $\theta$ sınırlı olmak üzere $\exists \vec{y} \, \theta$ biçimindedir. $\Sigma$'nın üstündeki 0, hiçbir kümenin nicelenmediğini söyler. Kümeler üzerinde niceleyicisi olmayan bir formüle *aritmetik formül* denir.

::: definition def:soar-rca (RCA₀ teorisi) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$, $\mathcal{L}_2$'de aksiyomları şunlar olan teoridir:

1. $\mathsf{Q}$'nun sekiz aksiyomu;
2. her $\Sigma^0_1$ formülü $A(n)$ için tümevarım: $\; A(0) \wedge \forall n \, ( A(n) \rightarrow A(S(n)) ) \rightarrow \forall n \, A(n)$;
3. **özyinelemeli kavrama** (recursive comprehension): $X$'in serbest olmadığı her $\Sigma^0_1$ formülü $A(n)$ ve her $\Pi^0_1$ formülü $B(n)$ için,
$$ \forall n \, \bigl( A(n) \leftrightarrow B(n) \bigr) \rightarrow \exists X \, \forall n \, \bigl( n \in X \leftrightarrow A(n) \bigr) . $$ {#eq:soar-delta-comprehension}

2 ve 3'te formüllerin sayılar *ve kümeler* için başka serbest değişkenleri, yani *parametreleri* olabilir. Aksiyomlar evrensel kapanışlardır.
:::

Ad, “recursive comprehension axiom” (özyinelemeli kavrama aksiyomu) sözünün kısaltmasıdır, 0 da kısıtlanmış tümevarımı gösterir. Bir kümenin *$\Delta^0_1$ kavramasıyla* verildiğini söyleriz.

::: example ex:soar-even (Çift sayılar, parametresiz ve parametreli)
$E(n)$, $\exists m \le n \; n = m + m$ olsun. Sınırlıdır, dolayısıyla hem $\Sigma^0_1$ hem $\Pi^0_1$'dir. Onu hem $A$ hem $B$ olarak alırız. Demek ki $\mathsf{RCA}_0$, çift sayılar kümesinin var olduğunu ispatlar.

Şimdi, ne olursa olsun, bir $Y$ kümesi verilsin. $n + n \in Y$ formülü sınırlıdır ve $Y$ bir parametredir. Demek ki $\{ n : 2n \in Y \}$ kümesi vardır. $Y$, durma probleminin $K$ kümesiyse yeni küme hesaplanabilir değildir. $\mathsf{RCA}_0$ her kümenin hesaplanabilir olduğunu söylemez. Şunu söyler: Bazı kümeleriniz varsa, onların yardımıyla karar verebildiğiniz kümeler de vardır.

Aynı biçimde $X$ ve $Y$'den, ikisinin de bilgisini taşıyan $X \oplus Y = \{ 2n : n \in X \} \cup \{ 2n + 1 : n \in Y \}$ kümesini elde ederiz.
:::

$\forall n \, ( A(n) \leftrightarrow B(n) )$ hipotezi aksiyomun bir parçasıdır ve aksiyom kullanılırken ispatlanmalıdır. Bunun arkasında bir program olabilir. $A(n)$, $\exists y \, \theta$ ve $B(n)$, $\forall y \, \theta'$ ise, sırayla $y = 0, 1, 2, \dots$'ye bakıp $\theta$'yı ya da $\neg \theta'$'yı sağlayan bir $y$ arayın. İkisinden biri gelmek zorundadır.

1 ve 2'deki aksiyomların küme değişkeni içermeyen formülleri $\mathsf{I}\Sigma_1$'in aksiyomlarıdır. Demek ki $\mathsf{RCA}_0$, $\mathsf{I}\Sigma_1$'in bütün teoremlerini ispatlar.

## Bölüm 8'in araçları, kümelerle

@sec:frag-isigma-one kısmında $\mathsf{I}\Sigma_1$'in içinde çok iş yaptık: sonlu dizilerin kodları, ilkel özyinelemeli fonksiyonlar, en küçük sayı ilkesi. *Bunların hepsi $\mathsf{RCA}_0$'da, küme parametreli formüller için geçerlidir.* Oradaki ispatlar üç şey kullanır: $\mathsf{Q}$'nun aksiyomları, $\exists \vec{y} \, \theta$ formülleri için tümevarım ve niceleyicileri taşıyan kurallar. Hiçbiri atomik bir formülün içine bakmaz. Bu yüzden $t \in X$ bir atomik formül daha ise ispatlar kelimesi kelimesine doğru kalır. Kısım 8.2 ve 8.3'ün lemmalarına bu anlamda gönderme yapıyoruz.

Bir $f$ *fonksiyonu*, her $n$ için tam olarak bir $(n, m)$ ikilisi içeren bir ikili kodları kümesidir. $f(n) = m$ yazarız. Bu formül, ikilinin kodu dışında, sınırlıdır. $B(m)$, $\Delta^0_1$ ise @lem:frag-delta-one içindeki gibi, “$f(n)$, $B$'yi sağlar” da öyledir. İki lemma daha sonra işimizi azaltır.

::: lemma lem:soar-recursion (Özyineleme) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$ şunu ispatlar: Her $a$ sayısı ve iki argümanlı her $g$ fonksiyonu için, $f(0) = a$ ve bütün $n$'ler için $f(n + 1) = g(n, f(n))$ olan bir $f$ fonksiyonu vardır.
:::

::: proof
$\mathsf{RCA}_0$'da çalışalım. $F(n, m)$ şunu söylesin: $\beta(c, d, 0) = a$, $\beta(c, d, n) = m$ ve bütün $i < n$'ler için $\beta(c, d, i + 1) = g(i, \beta(c, d, i))$ olan $c$ ve $d$ vardır. Bu, $g$ ve $a$ parametreleriyle bir $\Sigma^0_1$ formülüdür. @lem:frag-recursion lemmasının ispatındaki gibi, tümevarım her $n$ için $F(n, m)$'yi sağlayan tam olarak bir $m$ olduğunu gösterir. Demek ki $F(n, m)$, $\Pi^0_1$ olan $\forall k \, ( F(n, k) \rightarrow k = m )$'ye denktir. @eq:soar-delta-comprehension gereğince, $F(n, m)$'yi sağlayan $(n, m)$ ikililerinin kümesi vardır.
:::

İkinci lemma hesaplanabilir olmayan kümeler hakkındadır. $A(n)$, $\Sigma^0_1$ olsun, örneğin “$P_n$ durur”. Böyle *bütün* $n$'lerin kümesi var olmak zorunda değildir. Ama sabit bir $k$'nin altında yalnızca sonlu sayıda sayı vardır ve sonlu bir kümenin bir kodu vardır. Hiçbir program kodu $k$'den bulmasa da teori bunu ispatlar.

::: lemma lem:soar-bounded-sets (Sonlu parçalar) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$A(n)$, parametreleri olabilen bir $\Sigma^0_1$ formülü olsun. $\mathsf{RCA}_0$ şunu ispatlar: Her $k$ için $\{ n < k : A(n) \}$ kümesi vardır.
:::

::: proof
$\mathsf{RCA}_0$'da çalışalım ve $k$'yi sabitleyelim. Bir $c < 2^k$ sayısının ikili basamakları, $k$'nin altındaki sayılardan oluşan bir $D_c$ kümesini betimler: $2^n$'nin basamağı 1 ise $n \in D_c$'dir. İhtiyacımız olan fonksiyonlar ilkel özyinelemelidir, dolayısıyla onları @thm:frag-pra-in-isigma verir.

$\forall n < k \, ( n \in D_c \rightarrow A(n) )$ ise $c < 2^k$ sayısına *güvenli* diyelim. Bu bir $\Sigma^0_1$ formülüdür, çünkü sınırlı bir niceleyici önde durabilir (@lem:frag-bounded). 0 sayısı güvenlidir. En büyük bir güvenli sayı vardır: @thm:frag-induction-least gereğince, $2^k - 1 - e$ güvenli olacak biçimdeki en küçük $e$'yi alın. $c$ en büyük güvenli sayı olsun. $A(n)$'yi sağlayan ve $n \notin D_c$ olan bir $n < k$ olsaydı, $c + 2^n$ güvenli ve daha büyük olurdu. Demek ki $D_c = \{ n < k : A(n) \}$'dir. $n \in D_c$ formülü, $c$ parametresiyle $\Delta^0_1$'dir, dolayısıyla küme vardır.
:::

## Gerçek sayılar

Bir $\pm \frac{a}{b}$ kesri bir sayıyla kodlanır; kesirlerin toplamları, çarpımları ve karşılaştırmaları ilkel özyinelemelidir. Bir gerçek sayı sonsuz miktarda bilgi gerektirir. Ona sabit bir hızla yaklaşan bir kesir dizisi alırız.

::: definition def:soar-real (Gerçek sayılar) {lean="none: planned for the Lean module of this chapter, and not yet done"}
Bir *gerçek sayı*, sayılardan rasyonel sayılara giden ve şunu sağlayan bir $q$ fonksiyonudur:
$$ |q_k - q_i| \le 2^{-k} \quad \text{bütün şu değerler için: } k \le i . $$
$x$ ve $y$, $q$ ve $r$ ile verilen gerçek sayılar olsun. O zaman $x = y$, $\forall k \; |q_k - r_k| \le 2^{-k + 1}$ demektir ve $x < y$, $\exists k \; r_k - q_k > 2^{-k + 1}$ demektir. $\neg \, (y < x)$ için $x \le y$ yazarız. Bir $a$ rasyonel sayısı aynı zamanda sabit $a, a, a, \dots$ dizisidir.
:::

$q_k$'yi, hatası en çok $2^{-k}$ olan bir değer olarak düşünün. $q_k$ ve $r_k$ değerleri tek bir sayıya ait olsalar bile $2^{-k + 1}$ kadar farklı olabilir. Daha çok farklıysalar hangi sayının daha büyük olduğunu biliriz.

Demek ki $x < y$ bir $\Sigma^0_1$ formülüdür. Doğruysa sonlu bir hesap bunu gösterir. Ama $x \le y$ ve $x = y$, $\Pi^0_1$'dir. İki dizinin hiçbir sonlu parçası onları ispatlamaz. $\mathsf{RCA}_0$'daki bir ispatın ne yapabileceğini bu fark belirleyecektir.

::: example ex:soar-two-zeros (İki küme, bir gerçek sayı)
$0, 0, 0, \dots$ dizisi bir gerçek sayıdır; $1, \frac{1}{2}, \frac{1}{4}, \dots, 2^{-k}, \dots$ dizisi de öyledir, çünkü $k \le i$ için $2^{-k} - 2^{-i} \le 2^{-k}$'dir. Bunlar farklı ikili kümeleridir. Gerçek sayı olarak eşittirler, çünkü $|0 - 2^{-k}| \le 2^{-k + 1}$'dir. Demek ki “eşit gerçek sayılar”, “eşit kümeler” anlamına gelmez.
:::

Bir $x_0, x_1, \dots$ gerçek sayı dizisi, $(n, k)$'deki değeri $x_n$'nin $k$ numaralı kesri olan, iki argümanlı tek bir fonksiyondur. Her $k$ için, bütün $i \ge n$'lerde $|x - x_i| \le 2^{-k}$ olacak biçimde bir $n$ varsa dizinin *limiti* $x$'tir. @eq:soar-specker içindeki $c_0, c_1, \dots$ dizisi $\mathsf{RCA}_0$'da vardır. Limiti ise başka bir konudur ve bunu görmek için modellere ihtiyacımız vardır.

::: check chk:soar-language

1. “$X$'in en büyük bir elemanı vardır” önermesini bir formül olarak yazın. Aritmetik midir? $\Sigma^0_1$ midir?
2. Bir arkadaşınız diyor ki: “$\mathsf{RCA}_0$, $\{ n : P_n \text{ şu girdide durur: } n \}$ kümesinin var olduğunu ispatlar. Formül $\Sigma^0_1$'dir ve @lem:soar-bounded-sets kümenin bütün parçalarını verir.” Hata nerededir?
3. Her $q_k$ ve $r_k$'yi sorabilen bir program $x = y$'ye neden karar veremez?
:::
