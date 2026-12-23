---
title: "Polinom dönüşümleri"
source: content/G7-algebraic-varieties/01-affine-varieties/05-avar-maps.md
source_hash: "123fd248"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:avar-opening kısmındaki $t \mapsto (t^2 - 1, t^3 - t)$ dönüşümü doğru üzerinde tanımlıdır, bir eğriye gider ve koordinatları polinomdur. Şimdi herhangi iki afin varyete arasındaki böyle dönüşümleri inceler ve bunların halka homomorfizmalarıyla aynı şey olduğunu gösteririz.

## Dönüşümler ve geri çekmeler

::: definition def:avar-polynomial-map (Polinom dönüşümü ve geri çekme)
$X \subseteq \mathbb{A}^n$ ve $Y \subseteq \mathbb{A}^m$ afin varyeteler olsun. Her $p \in X$ için $\varphi(p) \in Y$ olan ve
$$ \varphi(p) = (f_1(p), \dots, f_m(p)) , \qquad f_1, \dots, f_m \in k[X] , $$
biçiminde yazılan bir $\varphi : X \to Y$ dönüşümüne bir **varyetelerin polinom dönüşümü** (polynomial map of varieties) denir. $g \in k[Y]$ için $X$ üzerindeki $\varphi^*g = g \circ \varphi$ fonksiyonuna $\varphi$ boyunca **fonksiyonların geri çekmesi** (pullback of functions) denir. Bir polinom dönüşümünün, kendisi de polinom dönüşümü olan bir ters dönüşümü varsa bu dönüşüm bir izomorfizmadır.
:::

::: lean def:avar-polynomial-map
:::

$\varphi^*g$ fonksiyonu $p \mapsto g(f_1(p), \dots, f_m(p))$'dir; bu, $f_i$'lerin bir polinomudur, dolayısıyla $k[X]$'tedir. $\varphi^* : k[Y] \to k[X]$ dönüşümü $k$-cebirlerinin bir homomorfizmasıdır, çünkü fonksiyonların toplamları ve çarpımları her noktada ayrı ayrı alınır. Ters yönde gider (@fig:avar-pullback): $\varphi$ dönüşümü noktaları $X$'ten $Y$'ye taşır, $\varphi^*$ ise fonksiyonları $Y$'den $X$'e taşır. $Y$'nin $y_1, \dots, y_m$ koordinat fonksiyonlarının geri çekmeleri $\varphi^*y_i = f_i$'dir. İkinci bir $\psi : Y \to Z$ polinom dönüşümü için
$$ (\psi \circ \varphi)^* = \varphi^* \circ \psi^* . $$ {#eq:avar-composition}

::: figure fig:avar-pullback {fig=g7-avar-pullback width=0.95}
Doğru üzerinde tanımlı olan ve $C$ düğümlü kübiğine giden $\varphi(t) = (t^2 - 1, t^3 - t)$ dönüşümü ve $C$ üzerinde bir $g$ fonksiyonu. $\varphi^*g$ geri çekmesi doğru üzerinde bir fonksiyondur ve $t$'deki değeri $g(\varphi(t))$'dir. Noktalar soldan sağa gider, $\varphi^*$ ise fonksiyonları sağdan sola gönderir.
:::

::: example ex:avar-first-maps (Üç dönüşüm)
1. $\varphi : \mathbb{A}^1 \to V(y - x^2)$, $t \mapsto (t, t^2)$ dönüşümünün tersi $(x, y) \mapsto x$'tir. Demek ki parabol doğruya izomorftur. Geri çekme $x$'i $t$'ye, $y$'yi $t^2$'ye gönderir ve $k[x, y]/(y - x^2) \cong k[t]$ izomorfizmasıdır.
2. $\varphi : V(xy - 1) \to \mathbb{A}^1$, $(x, y) \mapsto x$ izdüşümünün görüntüsü $\mathbb{A}^1 \setminus \{0\}$'dır ve bu kapalı değildir. $k[x] \to k[x, y]/(xy - 1)$ geri çekmesi birebirdir, örten değildir.
3. $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $(a, b) \mapsto (a, ab)$ dönüşümü $a = 0$ doğrusunu orijine sıkıştırır. Görüntüsü, $c \neq 0$ olan $(c, d)$ noktalarının $(0, 0)$ ile birlikte oluşturduğu kümedir. Bu küme ne açıktır ne kapalıdır. Geri çekme $x$'i $x$'e, $y$'yi $xy$'ye gönderir ve birebirdir.
:::

Bir polinom dönüşümü süreklidir. $k[Y]$'nin bir $J$ ideali için bir $p$ noktası, ancak ve ancak her $g \in J$ için $g(\varphi(p)) = 0$ ise $\varphi^{-1}(V(J))$'dedir, dolayısıyla
$$ \varphi^{-1}(V(J)) = V(\varphi^*(J)) . $$ {#eq:avar-preimage}
Bunun bir sonucu olarak, $X$ indirgenemez olduğunda $\varphi(X)$'in kapanışı indirgenemezdir. Gerçekten de $Z_i$ kapalı kümeleriyle $\overline{\varphi(X)} = Z_1 \cup Z_2$ olsun. O zaman $X = \varphi^{-1}(Z_1) \cup \varphi^{-1}(Z_2)$'dir, dolayısıyla ters görüntülerden biri $X$'tir. O zaman $\varphi(X)$ bu $Z_i$'nin içindedir, kapanışı da öyle.

## Dönüşümler homomorfizmalardır

::: theorem thm:avar-pullback (Polinom dönüşümleri ve homomorfizmalar) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the bijection with the homomorphisms of coordinate rings has no statement there"}
$X$ ve $Y$ afin varyeteler olsun. $\varphi \mapsto \varphi^*$ dönüşümü, $X \to Y$ polinom dönüşümlerinden $k$-cebirlerinin $k[Y] \to k[X]$ homomorfizmalarına bir birebir eşlemedir. Bir $\varphi$ polinom dönüşümü ancak ve ancak $\varphi^*$ bir izomorfizmaysa bir izomorfizmadır.
:::

::: proof
$Y \subseteq \mathbb{A}^m$ olsun ve koordinat fonksiyonları $y_1, \dots, y_m$ olsun. Bunlar $k[Y]$'yi bir $k$-cebiri olarak üretir.

*Birebir.* $\varphi$'nin koordinatları $\varphi^*y_i$ fonksiyonlarıdır. Demek ki $\varphi^*$, $\varphi$'yi belirler.

*Örten.* $\alpha : k[Y] \to k[X]$, $k$-cebirlerinin bir homomorfizması olsun ve $f_i = \alpha(y_i)$ koyun. $\varphi(p) = (f_1(p), \dots, f_m(p))$ olan $\varphi : X \to \mathbb{A}^m$ dönüşümünü düşünün. $\varphi(X) \subseteq Y$ olduğunu gösteririz. $G \in k[y_1, \dots, y_m]$, $I(Y)$'de bir polinom olsun. O zaman $k[Y]$'de $G(y_1, \dots, y_m) = 0$'dır. $\alpha$, $k$-cebirlerinin bir homomorfizması olduğundan
$$ G(f_1, \dots, f_m) = \alpha(G(y_1, \dots, y_m)) = \alpha(0) = 0 \quad \text{şu halkada: } k[X] . $$
Demek ki her $p \in X$ ve her $G \in I(Y)$ için $G(\varphi(p)) = 0$'dır; bu, $\varphi(p) \in V(I(Y)) = Y$ demektir. O hâlde $\varphi$ bir $X \to Y$ polinom dönüşümüdür. $\varphi^*$ ve $\alpha$ homomorfizmaları $y_i$ üreteçleri üzerinde aynıdır, dolayısıyla $\varphi^* = \alpha$'dır.

*İzomorfizmalar.* $\psi$, $\varphi$'nin polinom dönüşümü olan bir tersi ise @eq:avar-composition, $\psi^*$'ın $\varphi^*$'ın bir tersi olduğunu gösterir. Tersine, $\varphi^*$ bir izomorfizma olsun. Onun $k[X] \to k[Y]$ tersi, bir $\psi : Y \to X$ polinom dönüşümü için $\psi^*$'dır. O zaman $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$ birim dönüşümdür; bu, $X$'in birim dönüşümünün geri çekmesidir. Birebirlik gereğince $\psi \circ \varphi$, $X$'in birim dönüşümüdür. Aynı biçimde $\varphi \circ \psi$, $Y$'nin birim dönüşümüdür.
:::

Teorem noktalar üzerinde şöyle okunur. $p \in X$ ve $g \in k[Y]$ için $(\varphi^*g)(p) = g(\varphi(p))$'dir, dolayısıyla
$$ (\varphi^*)^{-1}(\mathfrak{m}_p) = \mathfrak{m}_{\varphi(p)} . $$ {#eq:avar-point-map}
Demek ki $\varphi$, A7, @prop:prsp-functorial önermesindeki $\operatorname{Spec} k[X] \to \operatorname{Spec} k[Y]$ dönüşümünün kapalı noktalara kısıtlamasıdır.

Demek ki izomorf varyetelerin koordinat halkaları, afin uzaylardaki bütün gömmeler için, izomorftur. Hangi halkalar ortaya çıkar? $0$ dışında nilpotent elemanı olmayan, sonlu üreteçli her $A$ $k$-cebiri bir varyetenin koordinat halkasıdır (A7, @sec:nlst-strong): bir $J$ radikal idealiyle $A \cong k[x_1, \dots, x_n]/J$ yazın ve $V(J)$'yi alın.

## Bir dönüşümü geri çekmesinden okumak

Bir $\varphi : X \to Y$ polinom dönüşümüne, $\varphi(X)$, $Y$'de yoğunsa baskın denir. Hiperbolden doğruya izdüşüm baskındır, örten değildir.

::: proposition prop:avar-pullback-properties (Birebir ve örten geri çekmeler) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the closure of the image and closed embeddings have no statement there"}
$\varphi : X \to Y$, afin varyetelerin bir polinom dönüşümü olsun.

1. $\varphi(X)$'in $Y$'deki kapanışı $V(\ker \varphi^*)$'dır. Demek ki $\varphi$ ancak ve ancak $\varphi^*$ birebirse baskındır.
2. $\varphi$ ancak ve ancak $\varphi^*$ örtense $X$'ten $Y$'nin kapalı bir alt varyetesi üzerine bir izomorfizmadır.
:::

::: proof
1. Bir $g \in k[Y]$ fonksiyonu ancak ve ancak $\varphi^*g = g \circ \varphi$, $0$ ise $\varphi(X)$ üzerinde sıfır olur. Demek ki $I_Y(\varphi(X)) = \ker \varphi^*$'dır ve @eq:avar-closure eşitliğindeki gibi kapanış $V(\ker \varphi^*)$'dır. Bu, ancak ve ancak $\ker\varphi^* \subseteq I_Y(Y) = 0$ ise $Y$'dir.
2. Bu madde @exr:avar-pullback-onto alıştırmasıdır. Oradaki ispat @thm:avar-pullback teoremini kullanır.
:::

::: example ex:avar-cusp (İzomorfizma olmayan bir birebir eşleme)
$\varphi : \mathbb{A}^1 \to \mathbb{A}^2$, $\varphi(t) = (t^2, t^3)$ olsun. Görüntü, $Y = V(y^2 - x^3)$ sivri noktalı kübiğidir (@fig:avar-cusp): $a \neq 0$ olmak üzere $b^2 = a^3$ ise $t = b/a$, $t^2 = a$ ve $t^3 = b$ eşitliklerini sağlar; $a = 0$ ise $b = 0$ ve $t = 0$'dır. Aynı hesap $\varphi : \mathbb{A}^1 \to Y$'nin bir birebir eşleme olduğunu gösterir. Hesap her karakteristikte işler.

$k[Y] \to k[t]$ geri çekmesi birebirdir, çünkü $\varphi$ örtendir. Görüntüsü şudur:
$$ k[t^2, t^3] = \{ g \in k[t] : \text{burada } t \text{'nin } g \text{ içindeki katsayısı } 0 \} . $$ {#eq:avar-cusp-ring}
Gerçekten de $t^2$ ile $t^3$'ün çarpımlarının derecesi $0$'dır ya da en az $2$'dir ve her $n \geq 2$ üssü, $i, j \geq 0$ olmak üzere $2i + 3j$'dir. Demek ki $k[t^2, t^3]$'ün derecesi $1$ olan elemanı yoktur. Geri çekme örten değildir ve @prop:avar-pullback-properties gereğince $\varphi$ bir izomorfizma değildir.

$Y$ ile $\mathbb{A}^1$ arasında başka bir izomorfizma da yoktur. $k[t]$ halkası tam kapalıdır. $k[t^2, t^3]$ halkası ise değildir, çünkü $t = t^3/t^2$, $z^2 - t^2$'nin bir köküdür ve halkanın içinde değildir (A7, @exr:intx-cusp).
:::

::: figure fig:avar-cusp {fig=g7-avar-cusp width=0.9}
Doğru üzerinde tanımlı olan ve $y^2 = x^3$ eğrisine giden $t \mapsto (t^2, t^3)$ dönüşümü. Eğrinin her noktası yalnız bir $t$ değerinden gelir. $t = 0$'da iki koordinatın da türevi $0$'dır ve eğrinin sivri bir noktası vardır.
:::

Örnekteki dönüşüm bir homeomorfizmadır bile, çünkü iki uzayın topolojisi de sonlu tümleyenler topolojisidir (@sec:avar-dictionary). Demek ki bir varyete bir topolojik uzaydan fazlasıdır: fonksiyonlarıyla birlikte bir uzaydır.

::: example ex:avar-frobenius (Frobenius dönüşümü)
$k$'nin karakteristiği $p > 0$ olsun. $\Phi : \mathbb{A}^1 \to \mathbb{A}^1$, $\Phi(a) = a^p$ dönüşümü bir birebir eşlemedir. $a^p - b^p = (a - b)^p$ olduğundan birebir, $k$ cebirsel kapalı olduğundan örtendir. $k[x] \to k[x]$ geri çekmesi $x$'i $x^p$'ye gönderir ve görüntüsü $k[x^p]$'dir. Demek ki $\Phi$ bir izomorfizma değildir.
:::

::: check chk:avar-maps
1. Geri çekmesi $x$'i $t + 1$'e ve $y$'yi $t^2$'ye gönderen $\varphi : \mathbb{A}^1 \to \mathbb{A}^2$ polinom dönüşümünü bulun. Görüntüsünün denklemini bulun.
2. $(x, y) \mapsto (x, y + x^2)$'nin $\mathbb{A}^2$'den $\mathbb{A}^2$'ye bir izomorfizma olduğunu gösterin.
3. $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $(a, b) \mapsto (a + b, \, a^2 + 2ab + b^2)$ olsun. $\varphi^*$'ın çekirdeğini ve görüntünün kapanışını bulun.
:::
