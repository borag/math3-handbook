---
title: Bileşke
source: content/F1-proofs/05-functions/03-composition.md
source_hash: "6129b664"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x = 3$ için $(2x + 1)^2$ ifadesini hesaplamak istiyorsanız önce $2 \cdot 3 + 1 = 7$ bulursunuz, sonra karesini alırsınız: $7^2 = 49$. Bir fonksiyonu uygular, sonra sonuca ikinci bir fonksiyonu uygularsınız. Bu kısım bu işleme bir ad veriyor ve onun ilk yasasını ispatlıyor.

## İki fonksiyonun bileşkesi

::: definition def:composition (Bileşke)
$f \colon A \to B$ ve $g \colon B \to C$ olsun. $g$ ile $f$'nin **bileşke**si (composition) şu fonksiyondur:
$$ g \circ f \colon A \to C, \qquad (g \circ f)(a) = g(f(a)) . $$
$g \circ f$ ifadesini “$f$'den sonra $g$” diye okuruz.
:::

::: lean def:composition
:::

$a \mapsto g(f(a))$ kuralı $A$'dan $C$'ye bir fonksiyondur: her $a$ bir $f(a) \in B$ verir ve bu eleman bir $g(f(a)) \in C$ verir. $f$'nin değer kümesi, $g$'nin tanım kümesi olmalıdır ya da en azından onun bir alt kümesi olmalıdır; böylece $g$, $f$'nin her değerini alabilir. Harflerin sırası ilk başta şaşırtabilir. $g \circ f$ ifadesinde önce $f$ etki eder, çünkü $g(f(a))$ yazımında argümanın hemen yanında $f$ durur.

@fig:composition-chain içindeki resim bir bileşkeyi ok diyagramlarıyla gösteriyor. (a) parçasında önce $f$'nin bir okunu, sonra $g$'nin bir okunu izlersiniz. (b) parçasında bileşkenin, iki adımlı böyle her yol için bir oku vardır.

::: figure fig:composition-chain {fig=f1-composition-chain width=0.95}
(a) $A = \{1, 2, 3\}$ kümesinden $B = \{p, q, r, s\}$ kümesine bir $f$ fonksiyonu ve $B$'den $C = \{x, y\}$ kümesine bir $g$ fonksiyonu. (b) $A$'dan $C$'ye $g \circ f$ bileşkesi. Örneğin $1 \mapsto p \mapsto y$ olduğundan $(g \circ f)(1) = y$.
:::

::: example ex:fun-compose-formulas (Sıra önemlidir)
$f, g \colon \mathbb{R} \to \mathbb{R}$ fonksiyonları $f(x) = 2x + 1$ ve $g(x) = x^2$ olsun. O zaman
$$ (g \circ f)(x) = g(2x + 1) = (2x + 1)^2, \qquad (f \circ g)(x) = f(x^2) = 2x^2 + 1 . $$
$x = 1$ için birincisi $9$, ikincisi $3$ verir. Demek ki $g \circ f \neq f \circ g$: bileşke işlemi değişmeli değildir.
:::

Bazen iki bileşkeden yalnızca biri anlamlıdır. $f \colon \mathbb{N} \to \mathbb{R}$, $f(n) = \sqrt{n}$ ve $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x - 5$ için $g \circ f$ bileşkesi $\mathbb{N}$'den $\mathbb{R}$'ye bir fonksiyondur. $f \circ g$ bileşkesi tanımlı değildir, çünkü $g(1) = -4$ değeri $f$'nin tanım kümesi $\mathbb{N}$ içinde değildir.

## Bileşkenin birleşme özelliği vardır

Üç fonksiyonla bileşke almanın iki yolu vardır. İkisi de aynı fonksiyonu verir.

::: proposition prop:fun-comp-assoc (Bileşkenin birleşme özelliği)
$f \colon A \to B$, $g \colon B \to C$ ve $h \colon C \to D$ olsun. O zaman
$$ h \circ (g \circ f) = (h \circ g) \circ f . $$
:::

::: proof
İki taraf da $A$'dan $D$'ye fonksiyondur. @prop:fun-equal-functions gereğince değerlerini karşılaştırmak yeterlidir. Her $a \in A$ için
$$ (h \circ (g \circ f))(a) = h((g \circ f)(a)) = h(g(f(a))) $$
ve
$$ ((h \circ g) \circ f)(a) = (h \circ g)(f(a)) = h(g(f(a))) . $$
Değerler aynıdır, dolayısıyla fonksiyonlar eşittir.
:::

::: lean prop:fun-comp-assoc
:::

Bu yüzden $h \circ g \circ f$ ifadesini parantezsiz yazabiliriz: önce $f$'yi, sonra $g$'yi, sonra $h$'yi uygulayın. Aynısı daha uzun zincirler için de geçerlidir.

## Birim fonksiyonlar

Her küme üzerinde hiçbir şey yapmayan bir fonksiyon vardır.

::: definition def:fun-identity (Birim fonksiyon)
Bir $A$ kümesinin **birim fonksiyon**u (identity function), her $a \in A$ için $\operatorname{id}_A(a) = a$ olan $\operatorname{id}_A \colon A \to A$ fonksiyonudur.
:::

::: lean def:fun-identity
:::

Birim fonksiyonla bileşke almak hiçbir şeyi değiştirmez. $f \colon A \to B$ için
$$ f \circ \operatorname{id}_A = f \qquad\text{ve}\qquad \operatorname{id}_B \circ f = f , $$
çünkü her $a \in A$ noktasında iki taraf da $f(a)$ verir. Birim fonksiyonlar, çarpmada 1 sayısının oynadığı rolü oynar. @sec:inverse-functions kısmında bir fonksiyonu geri almanın ne demek olduğunu söylememize yardım ederler.

## Bileşkeler ve ters görüntüler

Bir bileşkenin ters görüntüsü, ters sırada alınan iki ters görüntüden gelir: $T \subseteq C$ için
$$ (g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T)) . $$
Bunu kontrol etmek için $a \in A$ alın. $a$'nın sol tarafta olması $g(f(a)) \in T$ demektir, yani $f(a) \in g^{-1}(T)$ demektir, yani $a$'nın sağ tarafta olması demektir. Sıra tersine döner, çünkü geriye doğru yürürüz: önce $g$ boyunca geri, sonra $f$ boyunca geri.

::: example ex:fun-composite-machine (Bir formülü adımlara ayırmak)
$\mathbb{R}$ üzerindeki $F(x) = \sqrt{x^2 + 1}$ fonksiyonu bir bileşkedir. $f(x) = x^2$, $g(y) = y + 1$ ve $[0, \infty)$ üzerinde $h(z) = \sqrt{z}$ olsun. O zaman $F = h \circ g \circ f$ olur; burada $f$, $\mathbb{R}$'den $[0, \infty)$'a, $g$ ise $[0, \infty)$'dan $[0, \infty)$'a gider. Analizin zincir kuralı, böyle bir bileşkenin türevini adımların türevlerinden hesaplar.
:::

::: check chk:fun-composition
1. @fig:composition-chain içindeki fonksiyonlar için $(g \circ f)(2)$ ve $(g \circ f)(3)$ değerlerini bulun. $A$'da, $g \circ f$'nin $y$'ye gönderdiği bir eleman var mı?
2. $\mathbb{R}$ üzerinde $f(x) = x + 3$ ve $g(x) = 2x$ olsun. $g \circ f$, $f \circ g$ ve $f \circ f$ fonksiyonlarını bulun.
3. $\mathbb{R}$'den $\mathbb{R}$'ye, hiçbiri birim fonksiyon olmayan ve $g \circ f = f \circ g$ koşulunu sağlayan $f$ ve $g$ fonksiyonlarını bulun.
:::
