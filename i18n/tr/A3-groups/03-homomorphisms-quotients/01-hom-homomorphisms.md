---
title: Homomorfizmalar
source: content/A3-groups/03-homomorphisms-quotients/01-hom-homomorphisms.md
source_hash: "00fa17cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

4 modülünde $0, 1, \dots, 11$ sayılarını indirgeyin. İki sayının 12 modülünde toplamını 4 modülünde indirgersek, indirgenmiş sayıların 4 modülünde toplamını buluruz, çünkü 4, 12'yi böler. Yani indirgeme, $\mathbb{Z}/12$ içindeki toplamayı $\mathbb{Z}/4$ içindeki toplamaya taşır. Bu dönüşüm birebir değildir: her sınıfa üç sayı gider ve @fig:hom-fibres içindeki resim üçlü dört grubu gösterir. Çarpımları çarpımlara taşıyan, iki grup arasındaki bir dönüşüm bir homomorfizmadır. Bu dönüşümün birim elemana gönderdiği elemanlar, dönüşümün ne kadar bilgiyi unuttuğunu bize söyler.

::: figure fig:hom-fibres {fig=a3-hom-fibres width=0.75}
$a \mapsto a \bmod 4$ ile verilen $\mathbb{Z}/12 \to \mathbb{Z}/4$ indirgemesi. On iki eleman, her biri $\mathbb{Z}/4$ içindeki bir elemanın üzerinde duran, üçer elemanlı dört sütuna ayrılır. $0$ üzerindeki sütun $\{0, 4, 8\}$ çekirdeğidir, diğer sütunlar onun yan kümeleridir.
:::

## Çarpımları koruyan dönüşümler

::: definition def:hom-homomorphism (Homomorfizma)
$G$ ve $H$ birer grup olsun. Şu koşulu sağlayan bir $\varphi : G \to H$ dönüşümüne $G$'den $H$'ye bir **homomorfizma** (homomorphism) denir:
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{şu değerlerin her biri için: } a, b \in G . $$
Soldaki $ab$ çarpımı $G$'nin çarpımıdır, sağdaki çarpım ise $H$'nin çarpımıdır.
:::

::: lean def:hom-homomorphism
:::

Bir [[group-isomorphism|grup izomorfizması]] (@def:grp-isomorphism), birebir örten bir homomorfizmadır. Bir homomorfizmanın birebir ya da örten olması gerekmez. $+$ ile yazılan bir grupta kural $\varphi(a + b) = \varphi(a) + \varphi(b)$ biçimini alır ve iki yazımı karıştırabilir, örneğin $\varphi(a + b) = \varphi(a)\varphi(b)$ gibi.

::: example ex:hom-examples (Homomorfizmalar)
1. [[determinant|Determinant]] $\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$, sıfırdan farklı gerçek sayıların çarpma altındaki grubuna giden bir homomorfizmadır, çünkü $\det(AB) = \det A \det B$ (@thm:det-product).
2. $\operatorname{sgn} : S_n \to \{1, -1\}$ işareti bir homomorfizmadır. @sec:grp-permutations kısmında permütasyon matrislerinin $M_\sigma M_\tau = M_{\sigma\tau}$ eşitliğini sağladığını gördük ve A1 kitabında $\det M_\sigma = \operatorname{sgn} \sigma$ bulundu (@thm:det-formula). Böylece $\operatorname{sgn}(\sigma\tau) = \det(M_\sigma M_\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$ olur.
3. $x \mapsto e^x$ üstel dönüşümü, $(\mathbb{R}, +)$ grubundan çarpma altında pozitif gerçek sayılara giden bir homomorfizmadır, çünkü $e^{x + y} = e^x e^y$.
4. $a \mapsto a \bmod n$ indirgemesi, $\mathbb{Z}$'den $\mathbb{Z}/n$'ye giden bir homomorfizmadır. $m$, $n$'yi bölüyorsa $m$ modülünde indirgeme, yukarıdaki $\mathbb{Z}/12 \to \mathbb{Z}/4$ örneğindeki gibi, $\mathbb{Z}/n$'den $\mathbb{Z}/m$'ye giden bir homomorfizmadır.
5. Bir $G$ grubunun bir $g$ elemanı için $k \mapsto g^k$ dönüşümü $(\mathbb{Z}, +)$ grubundan $G$'ye giden bir homomorfizmadır, çünkü $g^{k + l} = g^k g^l$ (@prop:grp-exponent-laws).
6. $G$'nin her elemanını $H$'nin birim elemanına gönderen dönüşüm aşikâr homomorfizmadır. $K$, $G$'nin bir alt grubuysa $K \to G$ kapsama dönüşümü bir homomorfizmadır.
:::

Çoğu dönüşüm homomorfizma değildir. $\mathbb{Z}$ üzerinde $x \mapsto x + 1$ dönüşümü homomorfizma değildir, çünkü $(a + b) + 1 \neq (a + 1) + (b + 1)$. $S_3$ üzerinde $x \mapsto x^2$ dönüşümü de değildir: $a = (1\ 2)$ ve $b = (1\ 3)$ için $(ab)^2 = (1\ 3\ 2)^2 = (1\ 2\ 3)$ buluruz, ama $a^2 b^2 = e$ olur.

::: proposition prop:hom-basic (İlk özellikler)
$\varphi : G \to H$ bir homomorfizma olsun. O zaman:

1. $\varphi(e) = e$;
2. $\varphi(g^{-1}) = \varphi(g)^{-1}$ ve her $k$ tam sayısı için $\varphi(g^k) = \varphi(g)^k$;
3. $g$ elemanının mertebesi sonlu ve $m$ ise $\varphi(g)$'nin mertebesi $m$'yi böler;
4. $\psi : H \to K$ başka bir homomorfizma ise $\psi \circ \varphi$ bir homomorfizmadır.
:::

::: proof
1. $\varphi(e) = \varphi(ee) = \varphi(e)\varphi(e)$ olur ve $\varphi(e)$ sadeleştirilirse $e = \varphi(e)$ bulunur.
2. $\varphi(g)\varphi(g^{-1}) = \varphi(gg^{-1}) = \varphi(e) = e$ olduğundan $\varphi(g^{-1})$, $\varphi(g)$'nin tersidir. $k \geq 0$ için $\varphi(g^k) = \varphi(g)^k$ kuralı $k$ üzerinden tümevarımla çıkar. $k < 0$ için ise $-k$ durumundan ve terslerle ilgili kuraldan çıkar.
3. $\varphi(g)^m = \varphi(g^m) = \varphi(e) = e$ olduğundan $\varphi(g)$'nin mertebesi $m$'yi böler (@prop:grp-order-divides).
4. $\psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\,\psi(\varphi(b))$.
:::

::: lean prop:hom-basic
:::

Önermenin 3. maddesi birçok dönüşümü bir anda eler. $\mathbb{Z}/3$'ten $\mathbb{Z}/4$'e giden bir homomorfizma, $1$'i mertebesi hem 3'ü hem 4'ü bölen bir elemana gönderir. Yani $1$'i $0$'a gönderir ve homomorfizma aşikârdır.

## Çekirdek ve görüntü

::: definition def:hom-kernel (Çekirdek ve görüntü)
$\varphi : G \to H$ bir homomorfizma olsun. $\varphi$ için şu kümeye **çekirdek** (kernel) denir:
$$ \ker \varphi = \{ g \in G : \varphi(g) = e \} , $$
$\varphi$'nin [görüntü]{.idx}sü ise $\operatorname{im} \varphi = \{ \varphi(g) : g \in G \}$ kümesidir.
:::

::: lean def:hom-kernel
:::

Bunlar, A1 kitabındaki bir doğrusal dönüşümün [[kernel|çekirdeği]] ve [[image|görüntüsü]] ile aynıdır; yalnızca sıfır vektörünün yerinde $H$'nin birim elemanı $e$ vardır.

::: proposition prop:hom-kernel-image (Çekirdek ve görüntü alt gruplardır)
$\varphi : G \to H$ bir homomorfizma ise çekirdeği $G$'nin bir alt grubudur ve görüntüsü $H$'nin bir alt grubudur.
:::

::: proof
@prop:cos-subgroup-test testini kullanırız. @prop:hom-basic gereğince her iki küme de $e$'yi içerir. $a$ ve $b$ çekirdekte ise $\varphi(ab^{-1}) = \varphi(a)\varphi(b)^{-1} = e$ olur, yani $ab^{-1}$ çekirdektedir. $\varphi(a)$ ve $\varphi(b)$ görüntüde ise $\varphi(a)\varphi(b)^{-1} = \varphi(ab^{-1})$ görüntüdedir.
:::

::: lean prop:hom-kernel-image
:::

::: proposition prop:hom-injective-kernel (Ancak ve ancak çekirdek aşikârsa birebir)
$\varphi : G \to H$ bir homomorfizma olsun ve $a, b \in G$ alalım. O zaman ancak ve ancak $a^{-1}b \in \ker \varphi$ ise $\varphi(a) = \varphi(b)$ olur. Yani $\varphi$'nin $\varphi(a)$ üzerindeki lifi $a \ker \varphi$ sol yan kümesidir ve $\varphi$, ancak ve ancak $\ker \varphi = \{e\}$ ise birebirdir.
:::

::: proof
Ancak ve ancak $e = \varphi(a)^{-1}\varphi(b) = \varphi(a^{-1}b)$ ise $\varphi(a) = \varphi(b)$ olur. @prop:cos-cosets-partition gereğince $a^{-1}b$ elemanı $K = \ker \varphi$ içinde olan $b$ elemanları $aK$ elemanlarıdır. $K = \{e\}$ ise her $aK = \{a\}$ lifinin tek bir elemanı vardır, yani $\varphi$ birebirdir. $\varphi$ birebir ise yalnızca $e$, $e$'ye gider, yani $K = \{e\}$ olur.
:::

::: lean prop:hom-injective-kernel
:::

Böylece bir homomorfizma, çekirdeğinin her yan kümesindeki elemanları birbirine yapıştırır ve başka eleman yapıştırmaz. Sonlu bir $G$ grubu için her lifin $|\ker \varphi|$ elemanı vardır (@prop:cos-coset-size) ve görüntünün her elemanı için bir lif vardır. Bu nedenle
$$ |G| = |\ker \varphi| \cdot |\operatorname{im} \varphi| . $$ {#eq:hom-count}
@fig:hom-fibres içindeki resimde $12 = 3 \cdot 4$ olur.

::: example ex:hom-kernels (Çekirdekler)
1. $\mathrm{GL}_n(\mathbb{R})$ üzerinde $\det$ dönüşümünün çekirdeği, determinantı 1 olan matrislerden oluşan $\mathrm{SL}_n(\mathbb{R})$ kümesidir. Görüntü bütün $\mathbb{R}^{\times}$ kümesidir, çünkü $\det \operatorname{diag}(c, 1, \dots, 1) = c$.
2. $\operatorname{sgn}$ dönüşümünün çekirdeği çift permütasyonlar kümesidir ve $A_n$ ile yazılır. Bölüm 6 bu grubu inceler. $n \geq 2$ için görüntü $\{1, -1\}$ olduğundan @eq:hom-count gereğince $|A_n| = n!/2$ olur.
3. $\exp$ dönüşümünün çekirdeği $\{0\}$ olduğundan $\exp$ birebirdir; pozitif gerçek sayılar üzerine bir izomorfizmadır.
4. $\mathbb{Z} \to \mathbb{Z}/n$ indirgemesinin çekirdeği $n\mathbb{Z}$'dir.
5. $k \mapsto g^k$ dönüşümünün çekirdeği, $g$'nin mertebesi $m$ ise $m\mathbb{Z}$, mertebesi sonsuz ise $\{0\}$'dır. Görüntüsü $\langle g \rangle$'dir.
:::

::: check chk:hom-homomorphisms
1. $x \mapsto 2x$ dönüşümü $\mathbb{Z}$'den $\mathbb{Z}$'ye bir homomorfizma mıdır? Çekirdeği ve görüntüsü nedir?
2. $A \mapsto A^{\mathsf T}$ dönüşümü $\mathrm{GL}_2(\mathbb{R})$'den kendisine bir homomorfizma mıdır?
3. $\mathbb{Z}/18 \to \mathbb{Z}/6$ indirgemesinin çekirdeğini bulun ve @eq:hom-count eşitliğini kontrol edin.
4. $\mathbb{Z}/6$'dan $\mathbb{Z}/4$ üzerine neden bir homomorfizma yoktur?
:::
