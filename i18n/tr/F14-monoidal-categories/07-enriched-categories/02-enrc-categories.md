---
title: Zenginleştirilmiş kategoriler
source: content/F14-monoidal-categories/07-enriched-categories/02-enrc-categories.md
source_hash: "dc400bd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$-vektör uzayları için $\operatorname{Hom}(V, W)$ kendisi de bir vektör uzayıdır ve bileşke çift doğrusaldır. Demek ki bileşke bir $\operatorname{Hom}(V, W) \otimes \operatorname{Hom}(U, V) \to \operatorname{Hom}(U, W)$ doğrusal dönüşümü, yani $\mathsf{Vect}_K$'nin, $\times$ yerine $\otimes$ ile yazılan bir morfizmasıdır. Bunu herhangi bir monoidal kategoride söylemek için neye ihtiyacımız var?

## Kategoriler

::: definition def:enrc-category (Zenginleştirilmiş kategori)
$(\mathcal{V}, \otimes, I)$ bir monoidal kategori olsun. $\mathcal{V}$ üzerinde bir $\mathcal{A}$ **zenginleştirilmiş kategori**si (enriched category), kısaca $\mathcal{V}$-kategorisi, bir nesneler topluluğundan, her nesne ikilisi için $\mathcal{V}$'nin bir $\mathcal{A}(a, b)$ nesnesinden ve $\mathcal{V}$'nin şu morfizmalarından oluşur:
$$ M_{a, b, c} \colon \mathcal{A}(b, c) \otimes \mathcal{A}(a, b) \to \mathcal{A}(a, c) , \qquad j_a \colon I \to \mathcal{A}(a, a) $$
Bunlar bütün $a$, $b$, $c$, $d$ nesneleri için şu eşitlikleri sağlar:
$$ M \circ (M \otimes 1) = M \circ (1 \otimes M) \circ \alpha , \qquad M \circ (j_b \otimes 1) = \lambda , \qquad M \circ (1 \otimes j_a) = \rho . $$ {#eq:enrc-axioms}
Birinci yasa @fig:enrc-composition ile gösterilmiştir. Nesneleri bir küme oluşturuyorsa kategori küçüktür.
:::

::: figure fig:enrc-composition {fig=f14-enrc-composition width=0.95}
Bir zenginleştirilmiş kategorinin birleşme yasası; $\mathcal{A}(c, d)$ için $cd$ yazılmıştır, öbürleri için de benzer biçimde. Üç hom nesnesinden $\mathcal{A}(a, d)$'ye giden iki yol aynıdır. $\mathcal{V} = [0, \infty]$ için bütün oklar $\ge$ işaretleridir ve kontrol edilecek bir şey yoktur.
:::

$\mathcal{A}(a, b)$'nin elemanları yoktur, ama ona giden morfizmalar vardır. $\mathcal{V}$ içindeki $f \colon X \to \mathcal{A}(b, c)$ ve $g \colon Y \to \mathcal{A}(a, b)$ için şöyle yazarız:
$$ f \cdot g = M \circ (f \otimes g) \colon X \otimes Y \to \mathcal{A}(a, c) . $$ {#eq:enrc-dot}
Tutarlılık teoremi (@thm:mcc-coherence) gereğince bundan sonra eşitliklerde $\alpha$, $\lambda$ ve $\rho$'yu yazmayız, dolayısıyla $I \otimes X$ ile $X$ tek nesne sayılır. O zaman @eq:enrc-axioms şunu söyler:
$$ (f \cdot g) \cdot h = f \cdot (g \cdot h) , \qquad j_b \cdot g = g = g \cdot j_a . $$ {#eq:enrc-dot-laws}
Bunlar bir kategorinin yasalarıdır. $f$, $g$ ve $h$ için birim morfizmalar alınınca @eq:enrc-dot-laws eşitliklerinden @eq:enrc-axioms geri elde edilir. Ayrıca $(f \cdot g) \circ (u \otimes v) = (f \circ u) \cdot (g \circ v)$ olur, çünkü $\otimes$ bir funktördür.

::: example ex:enrc-bases (Beş taban)
1. $\times$ ile $\mathcal{V} = \mathsf{Set}$: bir $\mathcal{V}$-kategorisi, herhangi iki nesnesi arasında bir morfizmalar kümesi olan bir kategoridir (@def:cat-category).
2. $\otimes$ ile $\mathcal{V} = \mathsf{Ab}$: bir ön toplamsal kategori (@def:abc-preadditive).
3. $\mathcal{V} = \mathsf{Vect}_K$: @def:mnct-linear içindeki gibi, ama çarpımı olmadan, bir $K$-doğrusal kategori.
4. $\mathcal{V}$, doğruluk değerlerinin $0 \le 1$ sıralamasıdır; $\otimes$ “ve” sözcüğüdür ve $I = 1$'dir. $\mathcal{A}(a, b) = 1$ ise $a \le b$ yazın. Birim $a \le a$ olduğunu söyler. Bileşke, $b \le c$ ve $a \le b$'nin $a \le c$ verdiğini söyler. Demek ki küçük bir $\mathcal{V}$-kategorisi bir ön sıralamadır (@def:cat-preorder).
5. $\mathcal{A}$'nın bir tek $\ast$ nesnesi vardır. O zaman $M \colon A \otimes A \to A$ ve $j \colon I \to A$ ile $A = \mathcal{A}(\ast, \ast)$ bir monoid nesnesidir (@def:mcc-monoid-object) ve @eq:enrc-axioms onun aksiyomlarıdır. $\mathcal{V} = \mathsf{Vect}_K$ için bu, tek nesneli $\mathsf{B}A$ $K$-doğrusal kategorisi olarak görülen bir $A$ cebiridir.
:::

## Funktörler ve dönüşümler

::: definition def:enrc-functor (Zenginleştirilmiş funktör)
$\mathcal{A}$ ve $\mathcal{B}$ birer $\mathcal{V}$-kategorisi olsun. Bir $F \colon \mathcal{A} \to \mathcal{B}$ **zenginleştirilmiş funktör**ü (enriched functor), kısaca $\mathcal{V}$-funktörü, $\mathcal{A}$'nın her $a$ nesnesi için $\mathcal{B}$'nin bir $F(a)$ nesnesi ile $\mathcal{V}$'nin, $F_{a, c} \circ M = M \circ (F_{b, c} \otimes F_{a, b})$ ve $F_{a, a} \circ j_a = j_{F(a)}$ eşitliklerini sağlayan $F_{a, b} \colon \mathcal{A}(a, b) \to \mathcal{B}(F(a), F(b))$ morfizmalarıdır.
:::

$f \colon X \to \mathcal{A}(a, b)$ için $F(f) = F_{a, b} \circ f$ yazarız. İki eşitlik $F(f \cdot g) = F(f) \cdot F(g)$ ve $F(j_a) = j_{F(a)}$ olduğunu söyler.

Bir doğal dönüşümün her nesne için bir $\theta_a \colon F(a) \to G(a)$ morfizması vardır. Şimdi $\mathcal{B}$'nin bir morfizması, bir $I \to \mathcal{B}(F(a), G(a))$ morfizmasıdır.

::: definition def:enrc-transformation (Zenginleştirilmiş doğal dönüşüm)
$F, G \colon \mathcal{A} \to \mathcal{B}$ birer $\mathcal{V}$-funktörü olsun. Bir $\theta \colon F \Rightarrow G$ **zenginleştirilmiş doğal dönüşüm**ü (enriched natural transformation), kısaca $\mathcal{V}$-doğal dönüşümü, şu eşitliği sağlayan bir $\theta_a \colon I \to \mathcal{B}(F(a), G(a))$ morfizmaları ailesidir:
$$ \theta_b \cdot F_{a, b} = G_{a, b} \cdot \theta_a \colon \mathcal{A}(a, b) \to \mathcal{B}(F(a), G(b)) $$ {#eq:enrc-natural}
Eşitlik bütün $a$ ve $b$ nesneleri için istenir.
:::

$\mathcal{V} = \mathsf{Set}$ için bu, her $f$ için $\theta_b \circ F(f) = G(f) \circ \theta_a$ karesidir. Üç tanımın hiçbiri bir örgü gerektirmez, çünkü hiçbir iki hom nesnesi yer değiştirmez.

::: proposition prop:enrc-two-category (Zenginleştirilmiş kategorilerin 2-kategorisi)
$\mathcal{V}$ yerel olarak küçük bir monoidal kategori olsun. Küçük $\mathcal{A}$ için $\mathcal{A} \to \mathcal{B}$ $\mathcal{V}$-funktörleri ile $\mathcal{V}$-doğal dönüşümler, $(\kappa \circ \theta)_a = \kappa_a \cdot \theta_a$ bileşkesi ve $j_{F(a)}$ birim morfizmalarıyla bir kategori oluşturur. $\mathcal{V}$-funktörlerinin bileşkesi alınır. $\mathcal{A}$'dan $\mathcal{B}$'ye $\theta \colon F \Rightarrow G$ ve $\mathcal{B}$'den $\mathcal{C}$'ye $\theta' \colon F' \Rightarrow G'$ için $(\theta' * \theta)_a = \theta'_{G(a)} \cdot F'(\theta_a)$ yatay bileşkesi, $F' \circ F$'den $G' \circ G$'ye $\mathcal{V}$-doğaldır ve $(\kappa' \circ \theta') * (\kappa \circ \theta) = (\kappa' * \kappa) \circ (\theta' * \theta)$ olur. Demek ki küçük $\mathcal{V}$-kategorileri, $\mathcal{V}$-funktörleri ve $\mathcal{V}$-doğal dönüşümler, @sec:fnt-functor-categories kısmındaki gibi bir 2-kategori oluşturur.
:::

::: proof
@eq:enrc-dot-laws ve @eq:enrc-natural eşitliklerini kullanırız. $\theta \colon F \Rightarrow G$ ve $\kappa \colon G \Rightarrow H$ için
$$ (\kappa_b \cdot \theta_b) \cdot F_{a, b} = \kappa_b \cdot (G_{a, b} \cdot \theta_a) = (\kappa_b \cdot G_{a, b}) \cdot \theta_a = H_{a, b} \cdot (\kappa_a \cdot \theta_a) , $$
olur, dolayısıyla $\kappa \circ \theta$, $\mathcal{V}$-doğaldır. Bu bileşke birleşmelidir ve birimleri $j_{F(a)}$'dır. $F$ ile $F'$ bileşkesinin $f$ üzerindeki değeri $F'(F(f))$'dir ve bu bileşke nokta işlemini ve $j$'yi korur.

$\theta'$ için @eq:enrc-natural eşitliğinin $f = \theta_a$ ile bileşkesini alır ve yatay bileşkenin ikinci bir biçimini elde ederiz:
$$ \theta'_{G(a)} \cdot F'(\theta_a) = G'(\theta_a) \cdot \theta'_{F(a)} . $$ {#eq:enrc-horizontal}
$\theta'_{G(a)}$ ailesi, $\theta'$ için @eq:enrc-natural eşitliğinin $G_{a, b}$ ile bileşkesi alınarak, $F'(\theta_a)$ ailesi ise @eq:enrc-natural eşitliğine $F'$ uygulanarak görüldüğü gibi $\mathcal{V}$-doğaldır. Demek ki $\theta' * \theta$, iki $\mathcal{V}$-doğal dönüşümün bileşkesidir. Son kuralın sol tarafı $a$'da $\kappa'_{H(a)} \cdot \theta'_{H(a)} \cdot F'(\kappa_a) \cdot F'(\theta_a)$'dır. @eq:enrc-horizontal gereğince ortadaki iki çarpan $G'(\kappa_a) \cdot \theta'_{G(a)}$'dır ve bu, sağ tarafı verir. Birim dönüşümlerin yatay bileşkesi bir birim dönüşümdür, çünkü $F'(j_{F(a)}) = j_{F'F(a)}$; birim funktörlerin birim dönüşümleri ise hiçbir şeyi değiştirmez. Üç dönüşümün yatay bileşkesini almanın her iki yolu da $\theta''_{G'G(a)} \cdot F''(\theta'_{G(a)}) \cdot F''F'(\theta_a)$ verir.
:::

## Karşıtlar ve çarpımlar

Karşıt kategoride $\mathcal{A}^{\mathrm{op}}(a, b) = \mathcal{A}(b, a)$'dır. Bileşke için $\mathcal{A}(c, b) \otimes \mathcal{A}(b, a)$, $\mathcal{A}(c, a)$'ya gitmelidir ve burada çarpanlar yanlış sırada durur. Bu yüzden bir $\sigma$ örgüsüne ihtiyacımız var (@def:mcc-braided). Birimler yazılmadığında $\sigma_{X, I} = 1_X$ olur: $B = C = I$ için birinci altıgen @eq:mcc-hexagon, $\sigma_{X, I} = \sigma_{X, I} \circ \sigma_{X, I}$ olduğunu söyler ve $\sigma_{X, I}$ tersinirdir. İkincisi $\sigma_{I, X} = 1_X$ verir.

::: proposition prop:enrc-opposite (Karşıt ve tensör çarpımı)
$\mathcal{V}$ örgülü, $\mathcal{A}$ ve $\mathcal{B}$ de birer $\mathcal{V}$-kategorisi olsun.

1. $\mathcal{A}$'nın nesneleri, $\mathcal{A}^{\mathrm{op}}(a, b) = \mathcal{A}(b, a)$ hom nesneleri, aynı $j_a$'lar ve $M \circ \sigma_{\mathcal{A}(c, b), \mathcal{A}(b, a)}$ bileşkesiyle bir $\mathcal{A}^{\mathrm{op}}$ $\mathcal{V}$-kategorisi oluşturur.
2. $(a, a')$ ikilileri, $\mathcal{A}(a, b) \otimes \mathcal{B}(a', b')$ hom nesneleri, $j_a \otimes j_{a'}$ birimleri ve $(M \otimes M) \circ (1 \otimes \sigma \otimes 1)$ bileşkesiyle bir $\mathcal{A} \otimes \mathcal{B}$ $\mathcal{V}$-kategorisi oluşturur.
3. $\mathcal{V}$ simetrik ise $(\mathcal{A}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{A}$ olur ve hom nesneleri üzerinde $\sigma$ ile birlikte $(a, a') \mapsto (a', a)$, $\mathcal{V}$-kategorilerinin bir $\mathcal{A} \otimes \mathcal{B} \cong \mathcal{B} \otimes \mathcal{A}$ izomorfizmasıdır.
:::

::: proof
*Madde 1.* $f \colon X \to \mathcal{A}^{\mathrm{op}}(c, d)$, $g \colon Y \to \mathcal{A}^{\mathrm{op}}(b, c)$ ve $h \colon Z \to \mathcal{A}^{\mathrm{op}}(a, b)$ için $\mathcal{A}^{\mathrm{op}}$'un nokta işlemi $f \star g = (g \cdot f) \circ \sigma_{X, Y}$'dir, çünkü $\sigma$ doğaldır. Birim morfizmaların alt indislerini yazmayız ve şunu elde ederiz:
$$ (f \star g) \star h = (h \cdot g \cdot f) \circ (1 \otimes \sigma_{X, Y}) \circ \sigma_{X \otimes Y, Z} , \qquad f \star (g \star h) = (h \cdot g \cdot f) \circ (\sigma_{Y, Z} \otimes 1) \circ \sigma_{X, Y \otimes Z} . $$
İkinci altıgen, $X$, $Z$, $Y$ için birinci altıgen ve $\sigma$'nın $\sigma_{Y, Z}$ için doğallığı şunu verir:
$$ (1 \otimes \sigma_{X, Y}) \circ (\sigma_{X, Z} \otimes 1) \circ (1 \otimes \sigma_{Y, Z}) = \sigma_{X, Z \otimes Y} \circ (1 \otimes \sigma_{Y, Z}) = (\sigma_{Y, Z} \otimes 1) \circ \sigma_{X, Y \otimes Z} . $$
İlk terim $(1 \otimes \sigma_{X, Y}) \circ \sigma_{X \otimes Y, Z}$'dir, dolayısıyla iki bileşke aynıdır. Birim yasaları geçerlidir, çünkü $\sigma_{X, I}$ ve $\sigma_{I, X}$ birim morfizmalardır.

*Madde 2.* $\mathcal{A}$'nın üç $A_i$ hom nesnesini ve $\mathcal{B}$'nin üç $B_i$ hom nesnesini alın. Her iki üçlü bileşke de $A_3 B_3 A_2 B_2 A_1 B_1$'den $A_3 A_2 A_1 B_3 B_2 B_1$'e gider ve sonra $\mathcal{A}$ içinde ve $\mathcal{B}$ içinde bileşke alır. Altıgenler ve doğallık gereğince biri $A_2$'yi $B_3$'ün öbür yanına, sonra $A_1$'i $B_2$'nin öbür yanına, sonra $A_1$'i $B_3$'ün öbür yanına geçirir. Öbürü $A_1$'i $B_2$'nin öbür yanına, sonra $A_2$'yi $B_3$'ün öbür yanına geçirerek başlar. Bu iki hamle farklı çarpanlar üzerinde etki eder, dolayısıyla sıraları önemli değildir. Birim yasaları madde 1'deki gibi geçerlidir.

*Madde 3.* $(\mathcal{A}^{\mathrm{op}})^{\mathrm{op}}$'un bileşkesi $M \circ \sigma \circ \sigma = M$'dir. $\sigma \colon \mathcal{A} \otimes \mathcal{B} \to \mathcal{B} \otimes \mathcal{A}$ için bileşke koşulunun her iki tarafı, $\sigma$'lardan kurulan bir $A_2 B_2 A_1 B_1 \to B_2 B_1 A_2 A_1$ morfizmasından sonra $M \otimes M$'dir. Altıgenler gereğince bunların her biri $A_2$ ile $B_2$'nin, $A_1$ ile $B_1$'in ve $A_2$ ile $B_1$'in yerlerini birer kez değiştirir. Birisi iki hamle fazlasıyla başlar: $B_2$, $A_1$'in öbür yanına geçer ve geri döner; bunlar simetri gereğince birbirini götürür.
:::

Örgü bir simetri değilse ters örgü ikinci bir karşıt kategori verir. Genel olarak $\mathcal{A}$'ya ancak iki karşıtı art arda alırsanız geri dönersiniz.

::: check chk:enrc-categories
1. $A$ ve $B$, $K$ üzerinde birer cebir olsun. Bir $\mathsf{B}A \to \mathsf{B}B$ $\mathsf{Vect}_K$-funktörü nedir ve böyle iki funktör arasındaki bir dönüşüm nedir?
2. $(\mathsf{B}A)^{\mathrm{op}}$ ve $\mathsf{B}A \otimes \mathsf{B}B$ hangi cebirlerdir?
:::
