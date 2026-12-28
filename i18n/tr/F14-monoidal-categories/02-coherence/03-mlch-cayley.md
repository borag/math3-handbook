---
title: Kendi üzerinde etki eden bir kategori
source: content/F14-monoidal-categories/02-coherence/03-mlch-cayley.md
source_hash: "2fa28a71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Funktörlerin bileşkesi parantezsiz alınır: $(F \circ G) \circ H$ ve $F \circ (G \circ H)$ aynı funktördür. Bir monoidal kategorinin nesnelerinin yerine, $\otimes$ bileşke olacak biçimde funktörler koyabilir miyiz?

## Monoidler için Cayley teoremi

$M$ bir monoid olsun. Her $a \in M$, $L_a \colon M \to M$, $L_a(x) = ax$ dönüşümünü verir. O zaman $L_a \circ L_b = L_{ab}$ ve $L_a(1) = a$ olur, dolayısıyla farklı elemanlar farklı dönüşümler verir. Hangi $f \colon M \to M$ dönüşümleri $L_a$ biçimindedir? Bir dönüşüm ancak ve ancak şunu sağlıyorsa bu biçimdedir:
$$ f(xy) = f(x) \, y \qquad \text{bütün elemanlar için: } x, y \in M . $$ {#eq:mlch-equivariant}
$L_a$ dönüşümleri bunu sağlar, çünkü $a(xy) = (ax)y$. Tersine, @eq:mlch-equivariant eşitliğinde $x = 1$ koyalım. O zaman $f(y) = f(1) \, y$ olur, dolayısıyla $a = f(1)$ olmak üzere $f = L_a$. Demek ki $M$, sağdan çarpmayla değişmeli olan dönüşümlerin monoidine izomorftur. O monoidde çarpım bileşkedir.

Şimdi aynısını bir $\mathcal{C}$ monoidal kategorisi için yapalım. $f$ dönüşümleri $F \colon \mathcal{C} \to \mathcal{C}$ funktörlerine dönüşür. @eq:mlch-equivariant eşitliği bir $F(X) \otimes Y \to F(X \otimes Y)$ izomorfizmasına dönüşür ve bu izomorfizma, kendi kurallarıyla birlikte verinin bir parçasıdır.

## Modül endofunktörleri

::: definition def:mlch-module-endofunctor (Modül endofunktörü)
$\mathcal{C}$ bir monoidal kategori olsun. $\mathcal{C}$'nin bir *modül endofunktörü* bir $(F, \gamma)$ ikilisidir; burada $F \colon \mathcal{C} \to \mathcal{C}$ bir funktör, $\gamma_{X, Y} \colon F(X) \otimes Y \to F(X \otimes Y)$ bir doğal izomorfizmadır ve
$$ F(\alpha_{X, Y, Z}) \circ \gamma_{X \otimes Y, Z} \circ (\gamma_{X, Y} \otimes 1_Z) = \gamma_{X, Y \otimes Z} \circ \alpha_{F(X), Y, Z} , $$ {#eq:mlch-module-pentagon}
$$ F(\rho_X) \circ \gamma_{X, I} = \rho_{F(X)} $$ {#eq:mlch-module-unit}
eşitlikleri bütün $X$, $Y$ ve $Z$ nesneleri için sağlanır. Bir $\theta \colon (F, \gamma) \to (F', \gamma')$ morfizması,
$$ \theta_{X \otimes Y} \circ \gamma_{X, Y} = \gamma'_{X, Y} \circ (\theta_X \otimes 1_Y) $$ {#eq:mlch-module-morphism}
eşitliğini bütün $X$ ve $Y$ nesneleri için sağlayan bir $\theta \colon F \Rightarrow F'$ doğal dönüşümüdür. Modül endofunktörlerinin kategorisi $\mathcal{E}(\mathcal{C})$ ile gösterilir.
:::

@fig:mlch-module-functor iki kuralı gösteriyor. Birincisi, $Y$ ve $Z$'yi $F$'nin içine almanın iki yolunu karşılaştırır ve beşgen gibi beş oku vardır. “Modül” sözcüğü cebirden gelir: sağ modüllerin bir $f$ dönüşümü $f(xy) = f(x) y$ eşitliğini sağlar. İki morfizmanın bileşkesi, her ikisi için @eq:mlch-module-morphism gereğince bir morfizmadır, dolayısıyla $\mathcal{E}(\mathcal{C})$ bir kategoridir.

::: figure fig:mlch-module-functor {fig=f14-mlch-module-functor width=0.95}
$\gamma$ için iki kural; $F(X)$ yerine $FX$, $X \otimes Y$ yerine $XY$ yazılmıştır. Solda: $((FX) Y) Z$'den $F(X(YZ))$'ye iki yol. Üstteki yol önce $Y$'yi, sonra $Z$'yi içeri alır ve parantezleri $F$'nin içinde kaydırır. Alttaki yol önce parantezleri kaydırır ve $YZ$'yi bir kerede içeri alır. Sağda: birimi içeri alıp $F$'nin içinde kaldırmak, onu dışarıda kaldırmakla aynıdır.
:::

Ana örnek, bir $A$ nesnesi için $F = A \otimes -$ funktörüdür; burada $\gamma_{X, Y} = \alpha_{A, X, Y}$ alınır. Kuralları @sec:mlch-strictification kontrol eder.

F6'daki funktör kategorisi (@def:fnt-functor-category), iki funktör arasındaki doğal dönüşümler bir küme oluştursun diye küçük bir kategoriden başlar. Burada $\mathcal{C}$ büyük olabilir. Bu bir sorun çıkarmaz, çünkü @eq:mlch-equivariant eşitliğini sağlayan bir $f$ dönüşümünü $f(1)$ nasıl belirliyorsa, bir morfizmayı da $\mathcal{C}$'nin tek bir morfizması belirler.

::: lemma lem:mlch-value (Birimdeki değer)
$\theta \colon (F, \gamma) \to (F', \gamma')$, $\mathcal{E}(\mathcal{C})$'nin bir morfizması olsun. O zaman her $Y$ nesnesi için şu sağlanır:
$$ \theta_Y \circ F(\lambda_Y) \circ \gamma_{I, Y} = F'(\lambda_Y) \circ \gamma'_{I, Y} \circ (\theta_I \otimes 1_Y) . $$ {#eq:mlch-value}
Dolayısıyla $(F, \gamma)$'dan $(F', \gamma')$'ne giden ve $I$'da aynı değeri alan iki morfizma eşittir. $\mathcal{C}$ yerel olarak küçükse $\mathcal{E}(\mathcal{C})$ de öyledir.
:::

::: proof
$\theta$'nın $\lambda_Y \colon I \otimes Y \to Y$ için doğallığı $\theta_Y \circ F(\lambda_Y) = F'(\lambda_Y) \circ \theta_{I \otimes Y}$ olduğunu söyler. $\gamma_{I, Y}$ ile bileşke alalım ve @eq:mlch-module-morphism eşitliğini $X = I$ için kullanalım. Bu, @eq:mlch-value eşitliğidir. $F(\lambda_Y)$ ve $\gamma_{I, Y}$ dönüşümleri izomorfizmadır, dolayısıyla $\theta_I$, $\theta_Y$'yi belirler. O hâlde $(F, \gamma) \to (F', \gamma')$ morfizmalarından $\mathcal{C}(F(I), F'(I))$ kümesine giden $\theta \mapsto \theta_I$ dönüşümü birebirdir.
:::

## Bileşke katı bir tensör çarpımıdır

::: proposition prop:mlch-endofunctors-strict (Modül endofunktörleri katı bir monoidal kategori oluşturur)
$\mathcal{C}$ bir monoidal kategori olsun. $(F, \gamma)$ ve $(G, \delta)$ modül endofunktörleri için
$$ (F, \gamma) \otimes (G, \delta) = (F \circ G, \varepsilon) , \qquad \varepsilon_{X, Y} = F(\delta_{X, Y}) \circ \gamma_{G(X), Y} , $$ {#eq:mlch-module-product}
olsun; $\theta \colon (F, \gamma) \to (F', \gamma')$ ve $\kappa \colon (G, \delta) \to (G', \delta')$ morfizmaları için de $(\theta \otimes \kappa)_X = F'(\kappa_X) \circ \theta_{G(X)}$ olsun. Birim nesne olarak $\gamma = 1$ ile birlikte birim funktör alındığında $\mathcal{E}(\mathcal{C})$ katı bir monoidal kategoridir.
:::

::: proof
*Nesnelerin çarpımı.* $\varepsilon_{X, Y} \colon F(G(X)) \otimes Y \to F(G(X) \otimes Y) \to F(G(X \otimes Y))$ dönüşümü bir doğal izomorfizmadır. $\gamma$'nın $\delta_{X, Y}$ için doğallığı $\gamma_{G(X \otimes Y), Z} \circ (F(\delta_{X, Y}) \otimes 1) = F(\delta_{X, Y} \otimes 1) \circ \gamma_{G(X) \otimes Y, Z}$ olduğunu söyler. Dolayısıyla şunu elde ederiz:
$$ \begin{aligned} FG(\alpha) \circ \varepsilon_{X \otimes Y, Z} \circ (\varepsilon_{X, Y} \otimes 1) &= F\bigl( G(\alpha) \circ \delta_{X \otimes Y, Z} \circ (\delta_{X, Y} \otimes 1) \bigr) \circ \gamma_{G(X) \otimes Y, Z} \circ (\gamma_{G(X), Y} \otimes 1) \\ &= F(\delta_{X, Y \otimes Z}) \circ F(\alpha_{G(X), Y, Z}) \circ \gamma_{G(X) \otimes Y, Z} \circ (\gamma_{G(X), Y} \otimes 1) \\ &= F(\delta_{X, Y \otimes Z}) \circ \gamma_{G(X), Y \otimes Z} \circ \alpha_{FG(X), Y, Z} = \varepsilon_{X, Y \otimes Z} \circ \alpha_{FG(X), Y, Z} . \end{aligned} $$
İkinci adım, $(G, \delta)$ için @eq:mlch-module-pentagon eşitliğidir; üçüncü adım ise $(F, \gamma)$ için $G(X)$, $Y$ ve $Z$ nesnelerinde aynı kuraldır. Birim için, $G$ ve $F$ için @eq:mlch-module-unit gereğince $FG(\rho_X) \circ F(\delta_{X, I}) \circ \gamma_{G(X), I} = F(\rho_{G(X)}) \circ \gamma_{G(X), I} = \rho_{FG(X)}$ olur.

*Morfizmaların çarpımı.* $\theta \otimes \kappa$ dönüşümü, @def:fnt-horizontal tanımındaki yatay bileşkedir. @eq:mlch-module-morphism eşitliğini sağlar, çünkü
$$ \begin{aligned} F'(\kappa_{X \otimes Y}) \circ \theta_{G(X \otimes Y)} \circ F(\delta_{X, Y}) \circ \gamma_{G(X), Y} &= F'(\kappa_{X \otimes Y} \circ \delta_{X, Y}) \circ \theta_{G(X) \otimes Y} \circ \gamma_{G(X), Y} \\ &= F'(\delta'_{X, Y}) \circ F'(\kappa_X \otimes 1) \circ \gamma'_{G(X), Y} \circ (\theta_{G(X)} \otimes 1) \\ &= F'(\delta'_{X, Y}) \circ \gamma'_{G'(X), Y} \circ \bigl( (F'(\kappa_X) \circ \theta_{G(X)}) \otimes 1 \bigr) . \end{aligned} $$
Adımlar sırasıyla $\theta$'nın $\delta_{X, Y}$ için doğallığını, sonra $\kappa$ ve $\theta$ için @eq:mlch-module-morphism eşitliğini, sonra da $\gamma'$'nün $\kappa_X$ için doğallığını kullanır. $\otimes$'in bir funktör olması, @thm:fnt-interchange ile verilen yer değiştirme yasasıdır.

*Katılık.* Funktörlerin bileşkesi birleşmelidir ve birimi birim funktördür; dönüşümlerin yatay bileşkesi için de aynısı geçerlidir. Üçüncü bir $(H, \zeta)$ ikilisi için, üçlü çarpımı oluşturmanın her iki yolu da $F(G(\zeta_{X, Y})) \circ F(\delta_{H(X), Y}) \circ \gamma_{GH(X), Y}$ verir. Dolayısıyla $\mathcal{E}(\mathcal{C})$'nin çarpımı katı biçimde birleşmelidir ve birim nesne katı bir birimdir.
:::

$\mathcal{C}$ ne olursa olsun $\mathcal{E}(\mathcal{C})$ kategorisi katıdır. $\mathcal{C}$'nin birleştiricisi kaybolmamıştır. Nesnelerin $\gamma$ verisine taşınmıştır.

::: check chk:mlch-cayley
1. $\{0, 1\}$ üzerindeki dizgilerin monoidinde hangi $f$ dönüşümleri $f(xy) = f(x) y$ eşitliğini sağlar?
2. @eq:mlch-module-pentagon eşitliği, $F = A \otimes -$ ve $\gamma = \alpha$ için bir monoidal kategorinin hangi aksiyomuna dönüşür?
3. $\mathcal{C}$ katı olsun ve $\gamma = 1$ ile birlikte $F = A \otimes -$ alınsın. $\mathcal{E}(\mathcal{C})$'de $A \otimes -$ ile $B \otimes -$ funktörlerinin çarpımı nedir?
:::
