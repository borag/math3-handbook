---
title: "Q üzerinde etki eden gruplar"
source: content/C8-classical-mechanics/05-symmetry-noether/02-symn-actions.md
source_hash: "6c86010b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karenin simetrisi, karenin kendisine bir dönüşümüdür. Mekanik bir sistemin simetrisi ise, konfigürasyon uzayının, Lagranjiyeni değiştirmeyen bir dönüşümüdür. Ama $L$, $TQ$ üzerinde bir fonksiyondur. Bu yüzden önce $Q$'nun dönüşümlerinin hız vektörlerine nasıl etki ettiğini tanımlarız [@arnold1989, §20; @marsdenratiu1999, Bölüm 9].

## Teğet yükseltme

::: definition def:symn-tangent-lift (Teğet yükseltme)
$h \colon Q \to Q$ pürüzsüz bir dönüşüm olsun. Onun **teğet yükseltme**si (tangent lift) şu dönüşümdür:
$$ Th \colon TQ \to TQ , \qquad Th(p, v) = \bigl( h(p), dh_p(v) \bigr) . $$ {#eq:symn-tangent-lift}
:::

::: lean def:symn-tangent-lift
:::

Bir haritada, $Dh$ Jacobi matrisiyle, $Th(q, v) = (h(q), Dh(q)v)$'dir. Tanımın hareketler için bir anlamı vardır. $\gamma$, $Q$'da bir eğriyse, zincir kuralı (@thm:tgt-chain-rule) gereğince $h \circ \gamma$ eğrisinin hız vektörü $dh_{\gamma(t)}(\gamma'(t))$'dir. Demek ki $h \circ \gamma$'nın yükseltmesi, $\gamma$'nın yükseltmesine uygulanan $Th$'dir. Zincir kuralı $T(h \circ k) = Th \circ Tk$'yi de verir. @fig:symn-tangent-lift içinde dönüşüm ızgarayı büker ve hız vektörünü eğriyle birlikte taşır.

::: figure fig:symn-tangent-lift {fig=c8-symn-tangent-lift width=0.95}
Düzlemin bir $h$ dönüşümü ve teğet yükseltmesi. (a) Karesel bir ızgara üzerinde bir eğri ve $p$ noktasındaki $v$ hız vektörü. (b) Eğrinin ve ızgaranın $h$ altındaki görüntüsü. Yeni eğrinin $h(p)$'deki hız vektörü $dh_p(v)$'dir.
:::

Bir $h(\mathbf{x}) = \mathbf{x} + \mathbf{b}$ kaydırması için yükseltme $(\mathbf{x} + \mathbf{b}, \mathbf{v})$'dir. Bir $h(\mathbf{x}) = R\mathbf{x}$ dönmesi için ise $(R\mathbf{x}, R\mathbf{v})$'dir.

## Simetriler

::: definition def:symn-symmetry (Lagranjiyen bir sistemin simetrisi)
$(Q, L)$ için bir **Lagranjiyen sistemin simetrisi** (symmetry of a Lagrangian system), teğet yükseltmesi $L$'yi koruyan bir $h \colon Q \to Q$ [[diffeomorphism|difeomorfizmasıdır]]:
$$ L\bigl( h(p), dh_p(v) \bigr) = L(p, v) \qquad \text{şunların her biri için: } (p, v) \in TQ . $$ {#eq:symn-symmetry}
$L$, $t$'ye bağlıysa bu, her $t$ anında, aynı $h$ dönüşümüyle sağlanmalıdır.
:::

::: lean def:symn-symmetry
:::

İki simetrinin bileşkesi bir simetridir, bir simetrinin tersi de öyle. Demek ki simetriler bir grup oluşturur.

::: proposition prop:symn-maps-motions (Bir simetri hareketleri hareketlere götürür)
$h$, $(Q, L)$'nin bir simetrisi ve $\gamma$ bir hareket olsun. O zaman $h \circ \gamma$ bir harekettir.
:::

::: proof
$(V, q)$, $\gamma$'nın uğradığı bir harita olsun. O zaman $q \circ h^{-1}$, $h(V)$ üzerinde bir haritadır. Bu iki haritada $h$'nin koordinat biçimi $q \mapsto q$'dur ve teğet yükseltmesinin doğal haritalardaki biçimi $(q, v) \mapsto (q, v)$'dir. @eq:symn-symmetry gereğince $L$ her ikisinde de aynı $L(q, v, t)$ fonksiyonudur. Demek ki $\gamma$'nın birinci haritadaki koordinatları ile $h \circ \gamma$'nın ikinci haritadaki koordinatları aynı eğridir ve aynı denklemleri sağlar. @thm:lagm-coordinate-free gereğince denklemler o zaman $h \circ \gamma$ için her haritada geçerlidir.
:::

::: lean prop:symn-maps-motions
:::

Mekaniğin sistemleri için koşul, gözle kontrol edebileceğiniz iki parçaya ayrılır.

::: proposition prop:symn-natural (Doğal bir sistemin simetrileri)
$L(p, v) = \frac12\lvert v\rvert_g^2 - U(p)$ bir [[natural-mechanical-system|doğal mekanik sistem]] (@def:lagm-natural-system) olsun. $Q$'nun bir $h$ difeomorfizması, ancak ve ancak $g$ metriğinin bir izometrisiyse ve $U \circ h = U$ ise bir simetridir.
:::

::: proof
$h$ bir izometriyse ve $U$'yu koruyorsa $L$'nin her iki terimini de korur. Tersine, @eq:symn-symmetry içinde $v = 0$ koyun. Bu $U(h(p)) = U(p)$ verir. Demek ki bütün $v$'ler için $\lvert dh_p(v)\rvert_g = \lvert v\rvert_g$'dir. $4\langle v, w\rangle = \lvert v + w\rvert^2 - \lvert v - w\rvert^2$ özdeşliği gereğince $dh_p$ dönüşümü bütün iç çarpımları da korur.
:::

::: lean prop:symn-natural
:::

Kütleler $g$ metriğinin bir parçasıdır. Uzayda $T = \frac12\sum_i m_i\lvert\mathbf{x}_i'\rvert^2$ olan noktalar için, her noktayı aynı $\mathbf{b}$ kadar kaydıran dönüşüm bir izometridir. Her noktayı aynı $R \in SO(3)$ ile döndüren dönüşüm de öyle. $U$ yalnızca noktalar arasındaki uzaklıklara bağlıysa ikisi de simetridir.

## Tek parametreli gruplar

Bir yansıma gibi tek bir simetri, eski bir hareketten yeni bir hareket verir. Bir integral vermez. Bir integral için, birim dönüşümden başlayan bir simetriler ailesi gerekir.

$Q$'nun dönüşümlerinden oluşan tek parametreli bir grup, $(\mathbb{R}, +)$ grubunun $Q$ üzerindeki bir [[smooth-group-action|pürüzsüz etkisidir]] (@def:lgp-smooth-action). Onu $h_0 = \mathrm{id}$ ve $h_{s + r} = h_s \circ h_r$ olan $h_s$ dönüşümleri olarak yazarız. Onun infinitezimal üreteci şu vektör alanıdır:
$$ X(p) = \frac{d}{ds}\Big|_{s=0} h_s(p) , $$ {#eq:symn-generator}
$h_s$ de $X$'in akışıdır. Bir $G$ Lie grubu $Q$ üzerinde etki ediyorsa ve $\gamma$, $G$'nin tek parametreli bir alt grubuysa (@def:lgp-one-parameter-subgroup), $h_s(p) = \gamma(s) \cdot p$ böyle bir dönüşüm grubudur. Üreteci @eq:lgp-generator alanıdır. Kullandığımız örnekler şunlardır.

| $h_s$ dönüşümleri | $X$ üreteci |
| --- | --- |
| kaydırma, $\mathbf{x} \mapsto \mathbf{x} + s\mathbf{b}$ | $\mathbf{b}$ |
| $\mathbf{n}$ birim vektörü etrafında $s$ açısıyla dönme | $\mathbf{n} \times \mathbf{x}$ |
| vida: $\mathbf{e}_3$ etrafında $s$ kadar dönme ve $\beta s\mathbf{e}_3$ kadar kaydırma | $\mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3$ |
| tek bir koordinatın kaydırması, $q^1 \mapsto q^1 + s$ | $\partial/\partial q^1$ |

Birçok alanın akışı yalnızca kısa süreler için ya da yalnızca $Q$'nun bir parçası üzerinde tanımlıdır. Bunlar için koşulun infinitezimal biçimi gerekir. Bir haritada $X = \sum_i X^i\,\partial/\partial q^i$ olsun.

::: lemma lem:symn-infinitesimal (İnfinitezimal koşul) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$h_s$, $X$'in, var olduğu noktalar ve zamanlar için tanımlı akışı olsun. O zaman, ancak ve ancak her doğal haritada aşağıdaki eşitlik sağlanıyorsa, $h_s$'nin tanımlı olduğu her yerde $L \circ Th_s = L$'dir:
$$ \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j}\frac{\partial X^i}{\partial q^j}v^j\frac{\partial L}{\partial v^i} = 0 . $$ {#eq:symn-infinitesimal}
:::

::: proof
Haritada $Th_s(q, v) = (h_s(q), Dh_s(q)v)$'dir. $s$'ye ve $q$'ya göre türevler yer değiştirebildiğinden, $s = 0$'daki türevin bileşenleri $X^i(q)$ ve $\sum_j (\partial X^i/\partial q^j)v^j$'dir. Demek ki @eq:symn-infinitesimal koşulunun sol tarafı, $s \mapsto L(Th_s(q, v))$'nin $s = 0$'daki türevidir. $L \circ Th_s = L$ ise bu $0$'dır. Tersine, her noktada $0$ olsun. $Th_{s + r} = Th_r \circ Th_s$ olduğundan, $s \mapsto L(Th_s(q, v))$'nin herhangi bir $s$'deki türevi, @eq:symn-infinitesimal koşulunun $Th_s(q, v)$ noktasındaki sol tarafıdır. Bu $0$'dır, dolayısıyla $L(Th_s(q, v))$, $s$'ye bağlı değildir.
:::

@eq:symn-infinitesimal sağlanıyorsa $X$ alanının $L$'yi koruduğunu söyleriz. $X = \partial/\partial q^1$ için koşul $\partial L/\partial q^1 = 0$'dır. Demek ki bir koordinat, ancak ve ancak bu koordinatın kaydırmaları $L$'yi koruyorsa döngüseldir. Bir [[riemannian-metric|Riemann manifoldu]] üzerindeki $L = \frac12\lvert v\rvert_g^2$ serbest hareketi için, $L$'yi koruyan alanlar G4'ün Killing alanlarıdır (@def:tlie-killing), çünkü akışları izometridir.

::: pitfall pit:symn-equations (Denklemlerin bir simetrisi yetmez)
Doğru üzerindeki $L = \frac12x'^2 - \frac12x^2$ osilatörü için $h_s(x) = e^sx$ dönüşümleri hareketleri hareketlere götürür, çünkü $x'' = -x$ denklemi doğrusaldır. Ama $L \circ Th_s = e^{2s}L$'dir. Bu dönüşümler sistemin simetrileri değildir ve bir integral vermezler. Böyle dönüşümlere @sec:symn-similarity kısmında geri döneriz.
:::

::: check chk:symn-actions
1. $h(x, y) = (x + y^2, y)$'nin $(0, 1)$ noktasında ve $(1, 1)$ hız vektöründe teğet yükseltmesini bulun.
2. Hangi $a$ sayıları için $h(x) = ax$, doğru üzerindeki $L = \frac12x'^2 - \frac12x^2$'nin bir simetrisidir?
3. $X = -y\,\partial/\partial x + x\,\partial/\partial y$'nin $L = \frac12(x'^2 + y'^2) - U(x^2 + y^2)$'yi koruduğunu göstermek için @eq:symn-infinitesimal koşulunu kullanın.
:::
