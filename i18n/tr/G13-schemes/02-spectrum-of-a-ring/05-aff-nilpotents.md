---
title: "Kapalı alt şemalar ve nilpotentler"
source: content/G13-schemes/02-spectrum-of-a-ring/05-aff-nilpotents.md
source_hash: "03cee3d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ideal kapalı bir parça verir

$\operatorname{Spec} A$'nın bir kapalı kümesi, bir $I$ ideali için $V(I)$'dır ve birçok ideal aynı kümeyi verir. $k$ üzerindeki doğrunun $0$ noktası için $(x)$, $(x^2)$ ya da $(x^3)$ alabiliriz. Halka olarak $k[x]/(x)$, $k[x]/(x^2)$ ve $k[x]/(x^3)$ farklıdır. Demek ki $\operatorname{Spec} A/I$, kapalı kümeden daha ince bir nesnedir. @cor:aff-duality gereğince $A \to A/I$ bölüm dönüşümü bir $i : \operatorname{Spec} A/I \to \operatorname{Spec} A$ morfizması verir. Bu morfizmayla birlikte $\operatorname{Spec} A/I$'ya, *$\operatorname{Spec} A$'nın $I$ idealinin kapalı alt şeması* deriz. Bölüm 4 tanımı bütün şemalar için verir.

::: proposition prop:aff-closed (Bir idealin kapalı alt şeması) {lean="none: this library has the closed set of part 1, but not the sheaf map and the universal property"}
$I$, $A$'nın bir ideali olsun, $X = \operatorname{Spec} A$, $Z = \operatorname{Spec} A/I$ olsun ve $i : Z \to X$, $A \to A/I$'nın morfizması olsun.

1. $i$, $Z$'den $V(I)$ kapalı kümesinin üzerine bir homeomorfizmadır.
2. $i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$ morfizması demetlerin bir epimorfizmasıdır. $D(a)$ üzerinde örten $A_a \to A_a/IA_a$ dönüşümüdür.
3. $T$ bir yerel halkalı uzay ve $g : T \to X$, $\varphi : A \to \Gamma(T, \mathcal{O}_T)$'nin morfizması olsun. O zaman $g$, ancak ve ancak $\varphi(I) = 0$ ise $i \circ h$ olarak çarpanlanır ve bu durumda $h$ biriciktir.
4. $I$ ve $J$ idealleri için $\operatorname{Spec} A/J \to X$ morfizması, ancak ve ancak $I \subseteq J$ ise $\operatorname{Spec} A/I$ üzerinden çarpanlanır.
:::

::: proof
Birinci madde, @prop:prsp-functorial önermesinin 2. maddesidir. İkinci madde için, $D(a)$ üzerindeki homomorfizma @cor:aff-duality gereğince $A_a \to (A/I)_{\bar a}$'dır ve @prop:lclz-operations gereğince $(A/I)_{\bar a} = A_a/IA_a$'dır. Örtendir. Bir tabanın bütün kümeleri üzerinde örten olan bir demet morfizması saplar üzerinde örtendir. Üçüncü madde için @thm:aff-adjunction teoremini $X$ ve $Z$ için kullanırız. $g$'nin $i$ üzerinden çarpanlanmaları, $\varphi$'nin $A \to A/I$ üzerinden çarpanlanmalarıdır. $\varphi(I) = 0$ ise bir tane vardır, aksi hâlde hiç yoktur. Dördüncü madde, $\varphi : A \to A/J$'nin çekirdeğinin $J$ olduğu $T = \operatorname{Spec} A/J$ için üçüncü maddedir.
:::

Demek ki $\operatorname{Spec} A$'nın kapalı alt şemaları yalnızca idealin radikalini değil, idealin kendisini tutar. İdeal ne kadar büyükse alt şema o ölçüde küçüktür. Noktaları $V(I)$ olan bütün kapalı alt şemalar arasında bir en küçüğü vardır. $\operatorname{rad}(I)$ idealine aittir ve halkasının $0$ dışında nilpotent elemanı olmayan biricik alt şemadır.

## Yönlü noktalar

::: definition def:aff-thickening (Dual sayılar ve sonsuz küçük kalınlaştırmalar)
Bir $R$ halkası üzerindeki **dual sayılar** (dual numbers) halkası, $\varepsilon$, $x$'in sınıfı olmak üzere $R[\varepsilon] = R[x]/(x^2)$'dir. Demek ki $\varepsilon^2 = 0$'dır ve her eleman, biricik $a, b \in R$ ile $a + b\varepsilon$'dur.

$I$, bir $A$ halkasının bir nilpotent ideali olsun, yani bir $n \ge 1$ için $I^n = 0$ olsun. O zaman $\operatorname{Spec} A$'ya, $\operatorname{Spec} A/I$ kapalı alt şemasının bir **sonsuz küçük kalınlaştırma**sı (infinitesimal thickening) denir. $I^2 = 0$ ise *birinci mertebeden* bir kalınlaştırmadır.
:::

::: lean def:aff-thickening
:::

Nilpotent bir ideal her asal idealin içindedir, dolayısıyla $V(I) = \operatorname{Spec} A$'dır. Bir kapalı alt şemanın ve kalınlaştırmasının noktaları ve açık kümeleri aynıdır; yalnızca fonksiyonları farklıdır. $\operatorname{Spec} k[\varepsilon]$ ve $\operatorname{Spec}\mathbb{Z}/9$ şemaları, $(\varepsilon)$ ve $(3)$ idealleriyle, $\operatorname{Spec} k$ ve $\operatorname{Spec}\mathbb{F}_3$'ün birinci mertebeden kalınlaştırmalarıdır. $\mathbb{Z}/9$ halkası $k[\varepsilon]$ biçiminde değildir. $k$ cismi $\mathbb{F}_3$ kalan sınıfı cismi olurdu ve o zaman $k[\varepsilon]$'da $3 = 0$ olurdu. Ama $\mathbb{Z}/9$'da $3 \ne 0$'dır.

::: example ex:aff-thickenings (Bir noktanın kalınlaştırmaları)
1. *Doğru üzerinde.* Doğrunun $\operatorname{Spec} k[x]/(x^n)$ kapalı alt şemasının tek bir noktası vardır. Bir $c_0 + c_1x + c_2x^2 + \dots$ polinomunun ona kısıtlaması $c_0 + \dots + c_{n - 1}x^{n - 1}$'dir. Bu, derecesi en çok $n - 1$ olan Taylor polinomudur.
2. *Düzlemde.* $\mathfrak{m} = (x, y) \subseteq k[x, y]$ olsun. $k[x, y]/\mathfrak{m}^2$ halkasının tabanı $1, x, y$'dir ve $F$'nin spektrumuna kısıtlaması şudur:
$$ F(0, 0) + F_x(0, 0) \, x + F_y(0, 0) \, y . $$
Bu kalınlaştırma, orijindeki değeri ve birinci mertebeden bütün türevleri hatırlar.
3. *Bir yön.* $k^2$'de $(u, v) \ne (0, 0)$ olsun. $x \mapsto u\varepsilon$, $y \mapsto v\varepsilon$ olan $k[x, y] \to k[\varepsilon]$ homomorfizması örtendir. Çekirdeği $\mathfrak{m}^2$'yi ve $vx - uy$ doğrusal formunu içerir. Demek ki ikinci maddedeki kalınlaştırmanın içinde bir $\operatorname{Spec} k[\varepsilon]$ kapalı alt şeması verir. $F$'nin ona kısıtlaması $F(0, 0) + (uF_x(0, 0) + vF_y(0, 0)) \varepsilon$'dur; bu, bir değer ve $(u, v)$ yönündeki tek bir türevdir. İkinci maddedeki kalınlaştırma, orijinden geçen her doğru için böyle bir alt şema içerir (@fig:aff-thickening).
:::

::: figure fig:aff-thickening {fig=g13-aff-thickening width=0.95}
Solda: doğru üzerindeki $0$ noktası ve halkalarıyla birlikte iki kalınlaştırması. Sağda: düzlemde bir nokta, onun birinci mertebeden kalınlaştırması ve bunun içindeki üç $\operatorname{Spec} k[\varepsilon]$ kapalı alt şeması. Soldaki bütün şemaların uzayı aynıdır, dolayısıyla bir çubuğun büyüklüğü halkayı gösterir.
:::

Demek ki $\operatorname{Spec} k[\varepsilon]$'dan bir şemaya giden bir morfizma, bir teğet vektörüyle birlikte bir nokta olmalıdır. Cebirsel kapalı bir $k$ cismi üzerindeki afin doğru için @ex:lrs-tangent bunu $k$-doğrusal morfizmalar için gösterir.

## Gömülü noktası olan bir doğru

Nilpotent fonksiyonlar bir uzayın yalnızca bir kısmında yaşayabilir.

::: example ex:aff-embedded (Sıfır kümesi aynı olan üç ideal)
$k$ üzerindeki düzlemde şu ideallere bakın:
$$ (x^2) \subseteq (x^2, xy) \subseteq (x) . $$
$x^2$'yi içeren bir asal $x$'i içerir, dolayısıyla üç kapalı kümenin her biri $x = 0$ doğrusudur. Kapalı alt şemalar farklıdır (@fig:aff-embedded).

1. $k[x, y]/(x) = k[y]$, doğrunun halkasıdır.
2. $k[x, y]/(x^2)$'nin tabanı $j \ge 0$ olmak üzere $y^j, xy^j$'dir. Bir $F$ fonksiyonu $F(0, y) + F_x(0, y) \, x$'e kısıtlanır. Bu, her noktasında bir yönü olan bir doğrudur.
3. $A = k[x, y]/(x^2, xy)$'nin tabanı $x, 1, y, y^2, \dots$'dir. Bir fonksiyon $F(0, y) + F_x(0, 0) \, x$'e kısıtlanır. Demek ki yön yalnızca orijinde görülür.

$A$'da $x$ fonksiyonu $0$ değildir, ama $xy = 0$'dır. $D(y)$ üzerinde $y$ elemanı tersinirdir, dolayısıyla $A_y$'de $x$, $0$'dır. Bu yüzden $x$, orijini çıkarılmış doğru üzerinde $0$'dır. $x$'in desteği (@prop:lrs-support) orijindir ve $\operatorname{Spec} A$, üzerinde tek bir kalınlaştırılmış nokta olan doğrudur. Bu noktanın dışında halkanın sıfırdan farklı nilpotent fonksiyonu yoktur: $A_y = k[y]_y$'dir.
:::

::: figure fig:aff-embedded {fig=g13-aff-embedded width=0.95}
Düzlemin, noktaları aynı olan, yani $x = 0$ doğrusu olan üç kapalı alt şeması. Solda: doğru. Ortada: $(x^2, xy)$ ideali, tek bir kalınlaştırılmış noktası olan doğruyu verir. Sağda: $(x^2)$ ideali doğruyu her noktada kalınlaştırır. Bir ok, alt şema üzerindeki bir fonksiyonun hatırladığı bir türevi gösterir.
:::

## Kesişimler teması hatırlar

İki kapalı küme için $V(I) \cap V(J) = V(I + J)$'dir. Demek ki $I + J$ ideali, iki kapalı alt şemanın kesişimi için doğal adaydır. @prop:aff-closed önermesinin 3. maddesi bunu doğrular: $X$'e giden bir morfizma, ancak ve ancak $\varphi(I) = 0$ ve $\varphi(J) = 0$ ise, yani $\varphi(I + J) = 0$ ise iki alt şema üzerinden de çarpanlanır. $\operatorname{Spec} A/(I + J)$'ye ikisinin *şema anlamında kesişimi* deriz.

::: example ex:aff-tangent-line (Bir parabol ve doğruları)
$k$ bir cisim, $I = (y - x^2)$ ve $J = (y - mx)$, orijinden geçen, eğimi $m \in k$ olan bir doğrunun ideali olsun. O zaman
$$ k[x, y]/(I + J) = k[x]/(x^2 - mx) = k[x]/\big( x(x - m) \big) . $$
$m \ne 0$ ise bu halka @thm:rcrt-crt gereğince $k \times k$'dir ve kesişim $(0, 0)$ ve $(m, m^2)$ olmak üzere iki noktadan oluşur. $m = 0$ ise $k[\varepsilon]$'dur, yani yönlü tek bir noktadır. Küme olarak kesişimler farklıdır. Şema olarak bir aile oluştururlar: $k$ üzerindeki boyut her $m$ için $2$'dir.

Bir $F$ fonksiyonunun $m = 0$ için kesişime kısıtlaması $F(0, 0) + F_x(0, 0)\varepsilon$'dur. Demek ki şema, ortak teğetin $(1, 0)$ yönünü hatırlar.
:::

Aynısı $\mathbb{Z}$ üzerinde de geçerlidir. $\mathbb{Z}$ üzerindeki afin doğruda $x^2 + 1 = 0$ ve $2x - 1 = 0$ eğrilerinin kesişiminin halkası $\mathbb{Z}[x]/(x^2 + 1, 2x - 1)$'dir. Onda $5 = 4(x^2 + 1) - (2x + 1)(2x - 1) = 0$ ve o zaman $x = 6x = 3 \cdot 2x = 3$'tür. Demek ki halka $\mathbb{Z}/5$'tir ve eğriler yalnız $(5, x - 3)$ noktasında, temas olmadan kesişir.

::: check chk:aff-nilpotents
1. $\operatorname{Spec}\mathbb{Z}$'nin $(4)$, $(6)$, $(12)$ ve $(2)$'ye ait kapalı alt şemalarını kapsamaya göre sıralayın.
2. Hangi $F \in k[x, y]$ polinomları $\operatorname{Spec} k[x, y]/(x^2, xy)$ üzerinde $0$'a kısıtlanır?
3. $x^2 + y^2 = 1$ çemberinin $y = 1$ doğrusuyla kesişimini, bir $k$ cismi üzerinde, bir şema olarak bulun.
4. $\operatorname{Spec}\mathbb{Z}/12$, $\operatorname{Spec}\mathbb{Z}/6$'nın bir sonsuz küçük kalınlaştırması mıdır? $\operatorname{Spec}\mathbb{Z}/4$'ün bir sonsuz küçük kalınlaştırması mıdır?
:::
