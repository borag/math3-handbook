---
title: "İdealler ve kapalı kümeler"
source: content/A7-commutative-algebra/01-prime-spectrum/04-prsp-correspondence.md
source_hash: "9cd070be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$I \mapsto V(I)$ dönüşümü idealleri kapalı kümelere götürür ve kapsamaları ters çevirir. $V(I) = V(\operatorname{rad}(I))$ eşitliğinin gösterdiği gibi farklı idealler aynı kapalı kümeyi verebilir. Geri gitmek için bir nokta kümesi üzerinde sıfır olan elemanları alın. $\operatorname{Spec} A$'nın bir $Y$ alt kümesi için
$$ I(Y) = \bigcap_{\mathfrak{p} \in Y} \mathfrak{p} = \{ f \in A : f \in \mathfrak{p} \text{, şu noktaların her biri için: } \mathfrak{p} \in Y \} , $$ {#eq:prsp-ideal-of-set}
diyelim; burada $I(\emptyset) = A$'dır. Asalların bir kesişimi olarak $I(Y)$ bir radikal idealdir. $Y \subseteq Y'$ ise $I(Y') \subseteq I(Y)$'dir.

::: theorem thm:prsp-correspondence (Radikal idealler ve kapalı kümeler)
$A$ bir halka olsun.

1. $A$'nın her $I$ ideali için $I(V(I)) = \operatorname{rad}(I)$'dır.
2. $\operatorname{Spec} A$'nın her $Y$ alt kümesi için $V(I(Y))$, $Y$'nin kapanışıdır.
3. $I \mapsto V(I)$ ve $Y \mapsto I(Y)$ dönüşümleri, $A$'nın radikal idealleri ile $\operatorname{Spec} A$'nın kapalı alt kümeleri arasında birbirinin tersi olan birebir eşlemelerdir. Her ikisi de kapsamaları ters çevirir.
:::

::: lean thm:prsp-correspondence
:::

$I(V(I))$, $I$'yı içeren asalların kesişimi olduğundan 1. madde, @cor:prsp-radical-primes sonucunun yeni sözcüklerle söylenişidir. 2 ve 3. maddelerin ispatı @exr:prsp-correspondence alıştırmasındadır. 3. madde, bir radikal idealin sıfır olduğu noktalarla, bir kapalı kümenin de üzerinde sıfır olan elemanlarla belirlendiğini söyler. @fig:prsp-correspondence, $k[x, y]$'nin beş radikal idealini ve kapalı kümelerini gösterir.

::: figure fig:prsp-correspondence {fig=a7-prsp-correspondence width=0.95}
Solda: $k[x, y]$'nin $(0) \subsetneq (xy) \subsetneq (x) \subsetneq (x, y) \subsetneq (1)$ radikal idealleri. Sağda: bunların gerçek noktalarıyla çizilen kapalı kümeleri; bütün düzlemden iki eksen, $x = 0$ doğrusu ve orijin üzerinden boş kümeye. Daha büyük idealler daha küçük kümeler verir.
:::

::: example ex:prsp-closure-point (Bir noktanın kapanışı)
Bir nokta için $I(\{\mathfrak{p}\}) = \mathfrak{p}$'dir, dolayısıyla 2. madde şunu verir:
$$ \overline{\{\mathfrak{p}\}} = V(\mathfrak{p}) = \{ \mathfrak{q} \in \operatorname{Spec} A : \mathfrak{p} \subseteq \mathfrak{q} \} . $$ {#eq:prsp-closure-point}
Dolayısıyla $\mathfrak{q}$, ancak ve ancak $\mathfrak{q} \supseteq \mathfrak{p}$ ise $\mathfrak{p}$'nin kapanışındadır. Daha büyük asal, daha özel olan noktadır. $\operatorname{Spec}\mathbb{Z}$ içinde $(0)$'ın kapanışı bütün uzaydır ve her $(p)$ kapalıdır. $\operatorname{Spec}\mathbb{Z}[x]$ içinde $(p)$'nin kapanışı $V(p)$ lifidir, $(x^2 + 1)$'in kapanışı ise, bütün kapalı noktalarıyla birlikte, @fig:prsp-opening içindeki eğridir.
:::

$\{\mathfrak{p}\}$ noktası ancak ve ancak $V(\mathfrak{p}) = \{\mathfrak{p}\}$ ise, yani $\mathfrak{p}$'den büyük bir asal yoksa kapalıdır. $\mathfrak{p}$ maksimal ise bu sağlanır. $\mathfrak{p}$ maksimal değilse bir $\mathfrak{m} \ne \mathfrak{p}$ maksimal idealinin içindedir (A4, @prop:rquo-maximal-exists) ve $\mathfrak{m} \in V(\mathfrak{p})$'dir. Dolayısıyla $\operatorname{Spec} A$'nın kapalı noktaları maksimal ideallerdir. Boş olmayan her $V(I)$ kapalı kümesi bir kapalı nokta içerir, çünkü $I$ bir maksimal idealin içindedir.

## Çarpımlar ve idempotentler

$A$ ve $B$ halka, $C = A \times B$ onların çarpımı olsun (A4, @def:rcrt-product-ring). $e = (1, 0)$ diyelim; öyleyse $1 - e = (0, 1)$ ve $e(1 - e) = 0$'dır. $C$'nin bir asalı $e(1 - e) = 0$'ı içerir, dolayısıyla $e + (1 - e) = 1$ olduğundan $e$ ile $1 - e$'den tam olarak birini içerir. Şimdi $1 - e$, $0 \times B$'yi üretir ve $C/(0 \times B) \cong A$'dır. @prop:prsp-functorial gereğince $1 - e$'yi içeren asallar $\operatorname{Spec} A$'nın bir kopyasını oluşturur; bunlar $\mathfrak{p} \times B$ asallarıdır. Aynı biçimde $V(e)$, $\operatorname{Spec} B$'nin bir kopyasıdır. Dolayısıyla
$$ \operatorname{Spec}(A \times B) = V(1 - e) \cup V(e) , \qquad V(1 - e) \cap V(e) = \emptyset . $$ {#eq:prsp-spec-product}
Her iki parça da kapalıdır ve birbirinin tümleyeni olduklarından her ikisi de açıktır. Yani bir çarpımın spektrumu, iki spektrumun ayrık birleşimidir.

Karşıtı idempotentler üzerinden gider (A4, @def:rng-idempotent). Bir $e \neq 0, 1$ idempotenti olan bir halka, sıfırdan farklı iki halkanın $A/(1 - e) \times A/(e)$ çarpımıdır (A4, @prop:rcrt-idempotent-split), dolayısıyla spektrumu iki parçaya ayrılır. Sıradaki önerme, spektrumun her ayrılışının bir idempotentten geldiğini söyler.

::: proposition prop:prsp-idempotents (İdempotentler ve spektrumun parçaları)
$A$ bir halka olsun. $e \mapsto V(1 - e)$ dönüşümü, $A$'nın idempotentlerinden $\operatorname{Spec} A$'nın hem açık hem kapalı olan alt kümelerine bir birebir eşlemedir. Dolayısıyla $A \neq 0$ için $\operatorname{Spec} A$, ancak ve ancak $A$'nın idempotentleri yalnızca $0$ ve $1$ ise bağlantılıdır, yani boş olmayan iki ayrık kapalı kümenin birleşimi değildir.
:::

::: lean prop:prsp-idempotents
:::

Bir asal $e$ ile $1 - e$'den tam olarak birini içerdiğinden $V(1 - e)$ kümesi $D(e)$ kümesidir. Dolayısıyla hem açık hem kapalıdır. Hem açık hem kapalı her kümenin bir kez ortaya çıktığının ispatı @exr:prsp-idempotents alıştırmasındadır. Ana adımı Çin kalan teoremini kullanır (A4, @thm:rcrt-crt).

::: example ex:prsp-z12-idempotents ($\operatorname{Spec}\mathbb{Z}/12$'nin iki parçası)
$\mathbb{Z}/12$'nin idempotentleri $0, 1, 4, 9$'dur (A4, @prop:rcrt-idempotents-zn). $4$ elemanı $2$ modülünde $0$, $3$ modülünde $1$'dir. Dolayısıyla $4 \in (2)$ ve $4 \notin (3)$'tür ve $D(4) = \{(3)\}$'tür. Aynı biçimde $D(9) = \{(2)\}$, $D(0) = \emptyset$ ve $D(1) = \operatorname{Spec}\mathbb{Z}/12$'dir. Bunlar, ayrık topolojiyle iki noktalı uzayın hem açık hem kapalı dört kümesidir. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ ile uyuşurlar.
:::

Spektrum nilpotentleri görmez: $\mathbb{Z}/12$ ile $\mathbb{Z}/6$'da olduğu gibi, $A$ ile $A/\operatorname{nil}(A)$'nın spektrumu aynıdır (@exr:prsp-dual-numbers). Bölüm 2 her noktaya, onları gören bir yerel halka bağlar.

::: check chk:prsp-correspondence
1. $\operatorname{Spec}\mathbb{C}[x, y]$ içinde $(x - y)$ noktasının kapanışını bulun. Kapanış $(x - 1, y - 1)$'i içerir mi?
2. $\mathbb{Z}$'nin $\{(2), (5)\}$ kapalı kümesiyle eşleşen radikal idealini bulun.
3. $\mathbb{Z}/30$'un idempotentlerini ve $\operatorname{Spec}\mathbb{Z}/30$'un hem açık hem kapalı kümelerini bulun.
:::
