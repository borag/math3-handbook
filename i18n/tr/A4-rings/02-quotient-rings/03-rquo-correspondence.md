---
title: İdealler arasındaki karşılık
source: content/A4-rings/02-quotient-rings/03-rquo-correspondence.md
source_hash: "30b1dbd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R/I$ bölüm halkasının idealleri, $R$ halkasının $I$'yı içeren ideallerinden gelir. Bu kısmın ispatları, A3'teki gruplar için yapılan ispatları tekrarlar ve çarpımlar için bir satır ekler.

## İdeallerin görüntüleri ve ters görüntüleri

::: proposition prop:rquo-image-preimage (Görüntüler ve ters görüntüler)
$\varphi : R \to S$ bir halka homomorfizması olsun.

1. $J$, $S$'nin bir ideali ise $\varphi^{-1}(J)$, $R$'nin bir idealidir ve $\ker\varphi$'yi içerir.
2. $\varphi$ örten ve $I$, $R$'nin bir ideali ise $\varphi(I)$, $S$'nin bir idealidir.
:::

::: proof
1. Bir alt grubun ters görüntüsü bir alt gruptur. $a \in \varphi^{-1}(J)$ ve $r \in R$ ise $\varphi(ra) = \varphi(r)\varphi(a) \in J$ olur, çünkü $J$ çarpımları emer. Aynı biçimde $\varphi(ar) \in J$ olur. Yani $\varphi^{-1}(J)$ bir idealdir. $0 \in J$ olduğu için $\ker\varphi = \varphi^{-1}(\{0\})$'yı içerir.
2. Bir alt grubun görüntüsü bir alt gruptur. $s \in S$ ve $b \in \varphi(I)$ olsun, yani $a \in I$ için $b = \varphi(a)$ olsun. $\varphi$ örten olduğu için bir $r$ ile $s = \varphi(r)$ yazılır ve $sb = \varphi(ra) \in \varphi(I)$ olur. Aynı biçimde $bs \in \varphi(I)$ olur.
:::

::: lean prop:rquo-image-preimage
:::

Önermenin 2. maddesi için $\varphi$'nin örten olması gerekir. $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü $2\mathbb{Z}$ idealini $2\mathbb{Z}$'ye götürür. Bu küme $\mathbb{Q}$'nun bir ideali değildir, çünkü $\tfrac12 \cdot 2 = 1$'i içermez.

## Karşılık teoremi

::: theorem thm:rquo-correspondence (Halkalar için karşılık teoremi)
$I$, $R$'nin bir ideali ve $\pi : R \to R/I$ bölüm dönüşümü olsun. $J \mapsto J/I = \pi(J)$ kuralı, $R$'nin $I \subseteq J$ koşulunu sağlayan $J$ ideallerinden $R/I$'nın ideallerine birebir örten bir dönüşümdür. Tersi $K \mapsto \pi^{-1}(K)$'dır ve iki dönüşüm de kapsamayı korur: ancak ve ancak $J_1/I \subseteq J_2/I$ ise $J_1 \subseteq J_2$ olur.
:::

::: proof
Toplamsal gruplar için @thm:hom-correspondence gereğince $J \mapsto \pi(J)$, $(R, +)$ grubunun $I$'yı içeren alt gruplarından $(R/I, +)$ alt gruplarına birebir örten bir dönüşümdür. Tersi $K \mapsto \pi^{-1}(K)$'dır ve iki dönüşüm de kapsamayı korur. @prop:rquo-image-preimage gereğince $\pi$ örten olduğu için idealleri ideallere götürür ve $\pi^{-1}$ de idealleri ideallere götürür. Böylece bu dönüşüm, idealler arasında birebir örten bir dönüşüme kısıtlanır.
:::

::: lean thm:rquo-correspondence
:::

::: example ex:rquo-z12 ($\mathbb{Z}/12$ halkasının idealleri)
@thm:rng-ideals-of-z gereğince $\mathbb{Z}$'nin idealleri, $d \geq 0$ için $d\mathbb{Z}$ kümeleridir. $d\mathbb{Z}$ ideali, ancak ve ancak $d$ 12'yi bölüyorsa $12\mathbb{Z}$'yi içerir. Yani $\mathbb{Z}/12$ halkasının, $d = 1, 2, 3, 4, 6, 12$ değerlerinin her biri için bir tane olmak üzere altı ideali vardır. $d$ için ideal, $\bar d$'nin katlarından oluşan $(\bar d)$ kümesidir ve $12/d$ elemanı vardır. Örneğin $\gcd(8, 12) = 4$ olduğu için $(\bar 8) = \{\bar 0, \bar 4, \bar 8\} = (\bar 4)$ olur. @fig:rquo-correspondence içindeki resim iki ideal kafesini çizer.
:::

::: figure fig:rquo-correspondence {fig=a4-rquo-correspondence width=0.95}
Solda: $\mathbb{Z}$'nin $12\mathbb{Z}$'yi içeren $d\mathbb{Z}$ idealleri. Her idealden onu içeren ideallere yukarı doğru bir çizgi çekilmiştir. Sağda: $\mathbb{Z}/12$ halkasının $(\bar d)$ idealleri ve her birinin eleman sayısı. İki şemanın biçimi aynıdır.
:::

## Bölüm halkalarının bölüm halkaları

::: proposition prop:rquo-third-isomorphism (Halkalar için üçüncü izomorfizma teoremi)
$I$ ve $J$, $R$'nin $I \subseteq J$ koşulunu sağlayan idealleri olsun. O zaman $J/I$, $R/I$'nın bir idealidir ve
$$ (R/I)/(J/I) \cong R/J, \qquad (a + I) + J/I \mapsto a + J . $$
:::

::: lean prop:rquo-third-isomorphism
:::

İspat @exr:rquo-third-proof alıştırmasındadır. @prop:rquo-universal sonucunu $R \to R/J$ bölüm dönüşümüne uygulayın, sonra @thm:rquo-first-isomorphism sonucunu kullanın. Örneğin $(\mathbb{Z}/12)/(\bar 4) \cong \mathbb{Z}/4$: önce 12 modülünde, sonra 4 modülünde indirgemek, 4 modülünde indirgemekle aynıdır.

Bu teorem, bir bölüm halkasını iki adımda ve iki sıradan herhangi biriyle kurmamızı sağlar. İşte @sec:rquo-adjoin kısmında kullanılan bir örnek.

::: example ex:rquo-two-steps (3 modülünde Gauss tam sayıları, bir kez daha)
$\mathbb{Z}[x]$ içinde $J = (3, x^2 + 1)$ olsun. $\mathbb{Z}[x]/J$ bölüm halkasını iki ayrı sırayla kurarız.

Önce $x^2 + 1$'i yok edin. @ex:rquo-integer-adjoin gereğince $x \mapsto i$ ile $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ olur. Bu dönüşümle $J$, $3$ ve $i^2 + 1 = 0$ ile üretilen ideale, yani $(3)$'e gider. Böylece @prop:rquo-third-isomorphism gereğince $\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(3)$ olur.

Şimdi önce $3$'ü yok edin. Katsayıları 3 modülünde indirgemek $\mathbb{Z}[x]$'i $\mathbb{F}_3[x]$'e örten biçimde götürür ve çekirdeği $(3)$'tür, yani bütün katsayıları 3'ün katı olan polinomlardır. Bu dönüşümle $J$, $\mathbb{F}_3[x]$ içindeki $(x^2 + 1)$ idealine gider. Böylece $\mathbb{Z}[x]/J \cong \mathbb{F}_3[x]/(x^2 + 1)$ olur.

İkisini birleştirince $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$ elde ederiz. @fig:rquo-gaussian-classes içindeki dokuz sınıf, $a$ ve $b$ $\mathbb{F}_3$ içinde ve $\alpha^2 = -1$ olmak üzere $a + b\alpha$ biçimindeki dokuz sınıftır.
:::

## Bir alt halka ve bir ideal

::: proposition prop:rquo-second-isomorphism (Halkalar için ikinci izomorfizma teoremi)
$S$, $R$'nin bir alt halkası ve $I$, $R$'nin bir ideali olsun. O zaman $S + I = \{s + a : s \in S, a \in I\}$, $R$'nin bir alt halkasıdır, $S \cap I$ kümesi $S$'nin bir idealidir ve
$$ S/(S \cap I) \cong (S + I)/I, \qquad s + S \cap I \mapsto s + I . $$
:::

::: proof
$S + I$ kümesi 1'i içerir ve farklar altında kapalıdır. Çarpımlar altında da kapalıdır, çünkü
$$ (s + a)(s' + a') = ss' + (sa' + as' + aa') $$
ifadesinde $ss' \in S$ ve parantez $I$ içindedir. $\psi : S \to R/I$ dönüşümü $\psi(s) = s + I$ olsun, yani bölüm dönüşümünün $S$'ye kısıtlaması. Bu, çekirdeği $S \cap I$ olan bir halka homomorfizmasıdır, dolayısıyla $S \cap I$, $S$'nin bir idealidir. Görüntüsü $s + I$ sınıflarının kümesidir ve $a \in I$ olmak üzere her $(s + a) + I$ sınıfı bunlardan biridir. Yani görüntü $(S + I)/I$'dır ve @thm:rquo-first-isomorphism izomorfizmayı verir.
:::

::: lean prop:rquo-second-isomorphism
:::

::: example ex:rquo-second-z5 ($\mathbb{Z}[i]/(2 + i)$ üzerine ikinci bir bakış)
$R = \mathbb{Z}[i]$, $S = \mathbb{Z}$ ve $I = (2 + i)$ olsun. Her $a + bi$, $b(2 + i) + (a - 2b)$'ye eşittir, bu yüzden $S + I = R$ olur.

Şimdi $S \cap I$'yı bulun. Bu küme $5 = (2 + i)(2 - i)$'i içerir. Tersine, $n$, $I$ içinde bir tam sayı olsun, yani $n = (2 + i)(c + di)$ olsun. Mutlak değerin karesini alın: $n^2 = 5(c^2 + d^2)$. Yani 5, $n^2$'yi böler ve 5 asal olduğu için $n$'yi böler. Böylece $S \cap I = 5\mathbb{Z}$ olur ve $\mathbb{Z}/5 \cong \mathbb{Z}[i]/(2 + i)$ bulunur. @fig:rquo-opening içinde her sınıf, gerçek eksenle $\mathbb{Z}$'nin 5 modülündeki tek bir sınıfında kesişir.
:::

::: check chk:rquo-correspondence
1. $\mathbb{Z}/18$ halkasının ideallerini ve eleman sayılarını listeleyin.
2. $\mathbb{Z}/20$ halkasının $(\bar 6)$ idealine $\mathbb{Z}$'nin hangi ideali karşılık gelir?
3. $(\mathbb{Z}/30)/(\bar 6)$ bölüm halkasını belirlemek için @prop:rquo-third-isomorphism sonucunu kullanın.
4. $\mathbb{Z}[i]$ içinde $S = \mathbb{Z}$ ve $I = (3)$ olsun. $S \cap I$ ve $S + I$ kümelerini bulun.
:::
