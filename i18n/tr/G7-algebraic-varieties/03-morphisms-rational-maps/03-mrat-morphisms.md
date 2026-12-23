---
title: "Morfizmalar"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/03-mrat-morphisms.md
source_hash: "d7e9f64a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Afin varyeteler arasındaki bir polinom dönüşümü, polinom fonksiyonlarını polinom fonksiyonlarına geri çeker. Kuazi projektif varyeteler için bu özelliği tanım olarak alırız. Koordinat halkasının yerini açık kümeler üzerindeki fonksiyonlar alır, çünkü bir projektif varyetenin tamamı üzerinde gereğinden az fonksiyon bulunabilir.

::: definition def:mrat-morphism (Varyetelerin morfizması)
$X$ ve $Y$ kuazi projektif varyeteler olsun. Şu özelliği taşıyan sürekli bir $\varphi : X \to Y$ dönüşümüne **varyetelerin morfizması** (morphism of varieties) denir: her $V \subseteq Y$ açık kümesi ve her $f \in \mathcal{O}_Y(V)$ için $\varphi^{-1}(V)$ üzerindeki $\varphi^*f = f \circ \varphi$ fonksiyonu regülerdir. Tersi olan ve tersi de morfizma olan bir morfizma bir *izomorfizmadır*.
:::

::: lean def:mrat-morphism
:::

Birim dönüşüm ve morfizmaların bileşkeleri morfizmadır. Bir alt varyetenin içerme dönüşümü bir morfizmadır. Bir $Y \subseteq \mathbb{P}^m$ alt varyetesine giden bir dönüşüm, ancak ve ancak $\mathbb{P}^m$'ye giden bir morfizma ise $Y$'ye giden bir morfizmadır. Bunun nedeni, $Y$'nin açık bir alt kümesi üzerindeki regüler bir fonksiyonun, her noktanın yakınında formların bir oranının kısıtlaması olmasıdır. Morfizma olmak yerel bir özelliktir: $X$'in, $\varphi$'nin her kümesine kısıtlaması morfizma olan bir açık örtüsü varsa $\varphi$ bir morfizmadır.

## Afin varyetelere giden dönüşümler

Hedef $\mathbb{A}^m$'nin kapalı bir alt kümesi ise koordinatları test etmek yeter.

::: proposition prop:mrat-to-affine (Bir afin varyeteye giden dönüşümler) {lean="none: the Lean files define morphisms of quasi-projective varieties, but Mathlib has no regular functions on them that would give the bijection with homomorphisms of rings"}
$X$ kuazi projektif bir varyete, $Y \subseteq \mathbb{A}^m$ kapalı ve $\varphi : X \to Y$, koordinatları $\varphi_1, \dots, \varphi_m : X \to k$ olan bir dönüşüm olsun.

1. $\varphi$ ancak ve ancak bütün $\varphi_i$'ler $X$ üzerinde regüler fonksiyonlar ise bir morfizmadır.
2. $\varphi \mapsto \varphi^*$, $X \to Y$ morfizmalarından $k$-cebirlerinin $k[Y] \to \mathcal{O}_X(X)$ homomorfizmalarına bir birebir eşlemedir.
:::

İspat @exr:mrat-to-affine alıştırmasıdır. Afin $X$ için $\mathcal{O}_X(X) = k[X]$'tir. Demek ki 1. madde gereğince afin varyeteler arasındaki morfizmalar, @def:avar-polynomial-map tanımındaki polinom dönüşümleridir ve 2. madde @thm:avar-pullback olur.

“Bir $\mathbb{A}^n$ içinde kapalı” olma özelliği gömmeye bağlıdır. Bundan sonra kuazi projektif bir varyeteye, bir $\mathbb{A}^n$'nin kapalı bir alt kümesine izomorfsa *afin* deriz. Böyle bir $X$ için $k[X] = \mathcal{O}_X(X)$ yazarız.

::: proposition prop:mrat-affine-basis (Afin açık kümeler) {lean="none: Mathlib has no affine open subsets of quasi-projective varieties, so the basis of the topology has no statement there"}
1. $X$ afin ve $f \in k[X]$ olsun. O zaman $D(f)$ açık kümesi afindir.
2. Her kuazi projektif varyetede afin açık kümeler topolojinin bir tabanını oluşturur.
:::

::: proof
1. $X \subseteq \mathbb{A}^n$ kapalı olsun. @prop:avar-principal gereğince $p \mapsto (p, 1/f(p))$, $D(f)$'den @eq:avar-xf ile verilen kapalı $X_f \subseteq \mathbb{A}^{n + 1}$ kümesine bir birebir eşlemedir. Koordinatları $D(f)$ üzerinde regülerdir, dolayısıyla @prop:mrat-to-affine gereğince bir morfizmadır. Tersi son koordinatı unutur, dolayısıyla o da bir morfizmadır.
2. $X$, $Z$ projektif varyetesi içinde açık olsun. $X \cap U_i$ kümeleri $X$'i örter ve $X \cap U_i$, $Z \cap U_i$ afin varyetesi içinde açıktır. Demek ki bunun açık alt kümeleri $Z \cap U_i$'nin esas açık kümelerinin birleşimleridir ve 1. madde gereğince bunlar afindir.
:::

## Formlarla verilen dönüşümler

::: proposition prop:mrat-forms (Projektif uzaya giden morfizmalar) {lean="none: Mathlib has no morphisms of quasi-projective varieties given by forms, so the local description of a morphism to P^m has no statement there"}
$X \subseteq \mathbb{P}^n$ kuazi projektif bir varyete olsun.

1. $F_0, \dots, F_m$, $X$ içinde ortak sıfırı olmayan, aynı dereceden formlar olsun. O zaman $p \mapsto [F_0(p) : \dots : F_m(p)]$ bir $X \to \mathbb{P}^m$ morfizmasıdır.
2. $\varphi : X \to \mathbb{P}^m$ bir morfizma olsun. O zaman $X$'in her noktasının $X$ içinde, üzerinde $\varphi$'nin 1. maddedeki gibi formlarla verildiği bir açık komşuluğu vardır.
:::

::: proof
1. $p$'nin koordinatlarındaki bir $\lambda$ çarpanı bütün $F_i(p)$'lerde $\lambda^d$ çarpanını verir, dolayısıyla dönüşüm iyi tanımlıdır. $X_i = X \setminus V(F_i)$ açık kümeleri $X$'i örter. Dönüşüm $X_i$'yi, $\mathbb{P}^m$'nin $U_i \cong \mathbb{A}^m$ parçasına $F_j/F_i$ koordinatlarıyla gönderir. Bunlar $X_i$ üzerinde regülerdir, dolayısıyla dönüşüm her $X_i$ üzerinde bir morfizmadır.
2. $\varphi(p) \in U_i$ olsun. $\varphi$'nin $U_i$ içindeki koordinatları $\varphi^{-1}(U_i)$ üzerinde regüler fonksiyonlardır. Demek ki $p$'nin yakınında, $j \ne i$ için, $\deg G_j = \deg H_j$ olan formların $G_j/H_j$ oranlarıdır. $H$, bütün $H_j$'lerin çarpımı olsun. O zaman $p$'nin yakınında $F_i = H$ ve $F_j = HG_j/H_j$ formlarının dereceleri aynıdır ve bunlar $\varphi$'yi verir.
:::

::: example ex:mrat-circle (Çember bir projektif doğrudur)
$\operatorname{char} k \ne 2$ ve $C \subseteq \mathbb{P}^2$, $x^2 + y^2 = z^2$ koniği olsun. $s^2 - t^2$, $2st$, $s^2 + t^2$ formlarının ortak sıfırı yoktur, dolayısıyla bir $\psi : \mathbb{P}^1 \to C$ morfizması verirler. Öbür yönde şunu alın:
$$ \varphi : C \to \mathbb{P}^1 , \qquad \varphi([x : y : z]) = [x + z : y] = [y : z - x] . $$
İki ifade, $(x + z)(z - x) = y^2$ olduğundan, $C$ üzerinde ikisinin de anlamlı olduğu yerde çakışır. $x + z = y = z - x = 0$ ise $x = y = z = 0$ olur. Demek ki ikisinden biri her zaman tanımlıdır ve $\varphi$ bir morfizmadır. Bileşkeler birim dönüşümdür. Önce, $s \ne 0$ ise $\varphi(\psi([s : t])) = [2s^2 : 2st] = [s : t]$ olur. Öbür yönde $y^2 = (x + z)(z - x)$ eşitliği, $x + z \ne 0$ ise $\psi([x + z : y]) = [2x(x + z) : 2y(x + z) : 2z(x + z)] = [x : y : z]$ verir. Geriye kalan $[0 : 1]$ ve $[-1 : 0 : 1]$ noktaları birbirine gider. Demek ki $C$, $\mathbb{P}^1$'e izomorftur.
:::

@prop:pvar-conic-line, $\mathbb{P}^1$'den $xz = y^2$ koniğine bir birebir eşleme verir. Bu, her karakteristikte bir izomorfizmadır (@exr:mrat-conic).

::: pitfall pit:mrat-bijective (Birebir örten bir morfizma izomorfizma olmayabilir)
$\mathbb{A}^1$'den sivri noktalı kübiğe giden $t \mapsto (t^2, t^3)$ dönüşümü birebir örten bir morfizmadır. Bir homeomorfizmadır, çünkü iki eğride de eğrinin tamamı dışındaki kapalı kümeler sonlu kümelerdir (@prop:avar-plane-closed). Ama tersi bir morfizma değildir (@ex:avar-cusp). Bir izomorfizmayı ispatlamak için tersini yazın ve her noktada regüler olduğunu kontrol edin.
:::

## Orijini çıkarılmış düzlem

$\mathbb{A}^1$ içinde bir noktanın tümleyeni afindir. Düzlemde bu yanlıştır.

::: proposition prop:mrat-punctured (Delinmiş düzlem) {lean="none: the regular functions on the punctured plane need Hartogs-type extension over the ring k[x, y], which Mathlib does not have for varieties"}
$U = \mathbb{A}^2 \setminus \{ (0, 0) \}$ olsun. $U$ üzerindeki her regüler fonksiyon, $k[x, y]$'deki bir polinomun kısıtlamasıdır. $U$ varyetesi afin değildir.
:::

::: proof
$U$ kümesi $D(x)$ ile $D(y)$'nin birleşimidir (@fig:mrat-punctured). $f \in \mathcal{O}_U(U)$ olsun. @thm:mrat-affine-regular gereğince, $g$ ve $h$ polinomlar olmak üzere, $D(x)$ üzerinde $f = g/x^m$ ve $D(y)$ üzerinde $f = h/y^n$ olur. $D(xy)$ üzerinde ikisi de geçerlidir, dolayısıyla orada $y^ng = x^mh$ olur. Bu küme $\mathbb{A}^2$ içinde yoğundur, dolayısıyla $k[x, y]$ içinde $y^ng = x^mh$ olur. Tek türlü çarpanlama gereğince $x^m$, $g$'yi böler. Bu nedenle $f$, $D(x)$ üzerinde $g/x^m$ polinomuna eşittir, @lem:mrat-continuous gereğince de $U$ üzerinde eşittir.

$j : U \to \mathbb{A}^2$ içerme dönüşümü olsun. $j^* : k[x, y] \to \mathcal{O}_U(U)$ dönüşümünün bir izomorfizma olduğunu gösterdik. $U$ afin olsaydı $j$, geri çekmesi izomorfizma olan, afin varyetelerin bir morfizması olurdu. O zaman $j$ bir izomorfizma olurdu (@thm:avar-pullback). Ama $j$ örten değildir.
:::

::: figure fig:mrat-punctured {fig=g7-mrat-punctured width=0.95}
Düşey ekseni çıkarılmış düzlem, yatay ekseni çıkarılmış düzlem ve bunların $U$ birleşimi. İlk iki küme afindir. $D(x)$ üzerinde bir $x^m$ paydasına, $D(y)$ üzerinde bir $y^n$ paydasına izin vardır, birleşimde ise ikisine de yoktur.
:::

Demek ki düzlemin bir noktasının çevresinde regüler olan bir fonksiyon o noktada da regülerdir. Karmaşık analizde aynısı iki değişkenli holomorf fonksiyonlar için doğrudur.

::: check chk:mrat-morphisms
1. $[x : y] \mapsto [x^2 : xy]$, yazıldığı biçimiyle $\mathbb{P}^1$ üzerinde bir morfizma mıdır? $x \ne 0$ için verdiği dönüşüm, $\mathbb{P}^1$ üzerindeki bir morfizmanın kısıtlaması mıdır?
2. $[x : y : z] \mapsto [y : x]$'in $\mathbb{P}^2 \setminus \{ [0 : 0 : 1] \}$'den $\mathbb{P}^1$'e bir morfizma olduğunu gösterin.
3. Hangi $\mathbb{A}^1 \setminus \{ 0 \} \to \mathbb{A}^2$ morfizmasının görüntüsü $xy = 1$ hiperbolüdür? Bu morfizma neden görüntüsü üzerine bir izomorfizmadır?
:::
