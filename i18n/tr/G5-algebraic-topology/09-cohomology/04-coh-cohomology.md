---
title: "Kohomoloji"
source: content/G5-algebraic-topology/09-cohomology/04-coh-cohomology.md
source_hash: "5e70cbdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Kısım 9.1'in kozincirlerini bir uzayın tekil zincirleri üzerine koyar. Bölüm 6 ve 7'nin her aracı $\operatorname{Hom}(\cdot, G)$ aracılığıyla bir dual biçim alır.

## Kozincir kompleksleri

::: definition def:coh-cochain (Kozincir kompleksi)
Her $n$ için $\delta^{n+1} \circ \delta^n = 0$ olan $\delta^n \colon C^n \to C^{n+1}$ homomorfizmalarıyla birlikte, her $n \in \mathbb{Z}$ için bir tane olmak üzere $C^n$ değişmeli gruplarından oluşan bir $C$ ailesine **değişmeli grupların kozincir kompleksi** (cochain complex of abelian groups) denir. $Z^n(C) = \ker \delta^n$'nin elemanları $n$-koçevrimler, $B^n(C) = \operatorname{im} \delta^{n-1}$'in elemanları $n$-kosınırlardır. $n$ dereceli **kohomoloji grubu** (cohomology group) şu bölüm grubudur:
$$ H^n(C) = Z^n(C) / B^n(C) . $$ {#eq:coh-cohomology}
:::

::: lean def:coh-cochain
:::

Bu, dereceleri yükselen bir zincir kompleksidir (@def:shom-chain-complex), dolayısıyla Bölüm 6 ve 7'nin cebiri geçerlidir. Bir *kozincir dönüşümü* $f \colon C \to C'$, $\delta f = f \delta$ olan $f^n \colon C^n \to C'^n$ dönüşümlerinin bir ailesidir ve $f^* \colon H^n(C) \to H^n(C')$ dönüşümlerini indükler. $f$ ve $g$ kozincir dönüşümleri arasında bir *kozincir homotopisi*, $\delta s + s \delta = f - g$ olan $s \colon C^n \to C'^{n-1}$ dönüşümlerinin bir ailesidir. Zincirlerdeki gibi (@prop:shom-chain-homotopy), homotop kozincir dönüşümleri kohomoloji üzerinde aynı dönüşümleri indükler. Kozincir komplekslerinin kısa bir $0 \to A \to B \to C \to 0$ tam dizisi
$$ \cdots \to H^n(A) \to H^n(B) \to H^n(C) \xrightarrow{\delta} H^{n+1}(A) \to H^{n+1}(B) \to \cdots $$ {#eq:coh-long-exact}
uzun tam dizisini @thm:exc-long-exact gereğince verir ve bu dizi doğaldır. Bağlantı dönüşümü, bir $c \in C^n$ koçevriminin sınıfını, $b \in B^n$, $c$'ye giden bir eleman olmak üzere, $A^{n+1}$'in $\delta b$'ye giden elemanının sınıfına gönderir.

Kozincir komplekslerinin başlıca kaynağı bir zincir kompleksinin dualidir. $C$ bir zincir kompleksi ve $G$ değişmeli bir grup olsun. Şöyle alın:
$$ \operatorname{Hom}(C, G)^n = \operatorname{Hom}(C_n, G) , \qquad \delta \varphi = \varphi \circ \partial_{n+1} . $$ {#eq:coh-dual}
O zaman $\delta \delta \varphi = \varphi \circ \partial \circ \partial = 0$'dır, dolayısıyla bu bir kozincir kompleksidir. Kohomolojisi için $H^n(C; G)$ yazarız. Bir $f \colon C \to C'$ zincir dönüşümü, $f^\sharp \varphi = \varphi \circ f$ olan bir $f^\sharp \colon \operatorname{Hom}(C', G) \to \operatorname{Hom}(C, G)$ kozincir dönüşümü verir.

::: lemma lem:coh-dual (Zincir dönüşümlerinin ve dizilerin dualleri) {lean="none: this library has not stated it yet"}
$G$ değişmeli bir grup olsun.

1. $s$, $f, g \colon C \to C'$ zincir dönüşümleri arasında bir zincir homotopisi ise, $s^\sharp \varphi = \varphi \circ s$ olan $s^\sharp$, $f^\sharp$ ile $g^\sharp$ arasında bir kozincir homotopisidir. Demek ki bir $f$ zincir homotopi denkliği $f^* \colon H^n(C'; G) \to H^n(C; G)$ izomorfizmalarını indükler.
2. $0 \to A \xrightarrow{i} B \xrightarrow{j} C \to 0$ zincir komplekslerinin kısa bir tam dizisi olsun ve her $C_n$ serbest olsun. O zaman $0 \to \operatorname{Hom}(C, G) \xrightarrow{j^\sharp} \operatorname{Hom}(B, G) \xrightarrow{i^\sharp} \operatorname{Hom}(A, G) \to 0$ kozincir komplekslerinin kısa bir tam dizisidir.
:::

::: proof
1. $\partial s + s \partial = f - g$'den, $\varphi \in \operatorname{Hom}(C'_n, G)$ için şunu elde ederiz:
$$ (\delta s^\sharp + s^\sharp \delta) \varphi = \varphi \circ s \circ \partial + \varphi \circ \partial \circ s = \varphi \circ (f - g) = f^\sharp \varphi - g^\sharp \varphi . $$
$g f$ ve $f g$ birim dönüşümlere homotop ise $f^\sharp g^\sharp$ ve $g^\sharp f^\sharp$ birim dönüşümlere kozincir homotoptur. Demek ki $f^*$ ve $g^*$ birbirinin tersi olan izomorfizmalardır.
2. $C_n$ serbest olduğundan $0 \to A_n \to B_n \to C_n \to 0$ dizisi parçalanır (@prop:modh-free-splits). Demek ki $i$ ve $j$ içerme dönüşümü ve izdüşüm olmak üzere $B_n \cong A_n \oplus C_n$'dir. $\operatorname{Hom}(A_n \oplus C_n, G) \cong \operatorname{Hom}(A_n, G) \oplus \operatorname{Hom}(C_n, G)$ altında $j^\sharp$ ve $i^\sharp$ dönüşümleri içerme dönüşümü ve izdüşümdür, dolayısıyla dual dizi tamdır. $i$ ve $j$, $\partial$ ile değişmeli olduğundan $j^\sharp$ ve $i^\sharp$ dönüşümleri $\delta$ ile değişmelidir.
:::

## Tekil kohomoloji

::: definition def:coh-cohomology (Tekil kohomoloji) {lean="none: Mathlib has singular homology, but not singular cohomology"}
$X$ bir uzay, $A \subseteq X$ bir alt uzay ve $G$ değişmeli bir grup olsun. Tekil $n$-kozincirlerin grubu $C^n(X; G) = \operatorname{Hom}(C_n(X), G)$, yani $X$'in tekil $n$-simplekslerinden $G$'ye giden fonksiyonların grubudur. $X$'in, katsayıları $G$'de olan **tekil kohomoloji**si (singular cohomology) şudur:
$$ H^n(X; G) = H^n(\operatorname{Hom}(C_\bullet(X), G)) . $$
$C^n(X, A; G) = \operatorname{Hom}(C_n(X, A), G)$ ile bağıl grup $H^n(X, A; G)$'dir. $H^n(X) = H^n(X; \mathbb{Z})$ yazarız.
:::

$C_n(X, A)$, $X$'in $A$ içinde olmayan simpleksleri üzerinde serbest olduğundan, $C^n(X, A; G)$'nin bir kozinciri, $X$ üzerinde, $A$'nın simplekslerinde $0$ olan bir kozincirdir. Bir $f \colon X \to Y$ dönüşümü, $f^\sharp \varphi = \varphi \circ f_\sharp$ kozincir dönüşümünü ve $f^* \colon H^n(Y; G) \to H^n(X; G)$ dönüşümlerini verir. Burada $(g f)^* = f^* g^*$'dır. $0$ derecesinde bir kozincir $X$'in noktalarından $G$'ye giden bir fonksiyondur ve $H^0(X; G)$, $X$'in yol bileşenlerinin kümesinden $G$'ye giden fonksiyonların grubudur (@exr:coh-h0).

::: theorem thm:coh-cohomology-axioms (Tekil kohomolojinin özellikleri) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$G$ değişmeli bir grup olsun.

1. *Homotopi.* $f, g \colon X \to Y$ homotop ise $f^* = g^* \colon H^n(Y; G) \to H^n(X; G)$'dir.
2. *Çiftler.* $A \subseteq X$ için, $i \colon A \to X$ ve $j \colon (X, \emptyset) \to (X, A)$ içerme dönüşümleri olmak üzere, çiftlerin dönüşümlerinde doğal olan şu uzun tam dizi vardır:
$$ \cdots \to H^n(X, A; G) \xrightarrow{j^*} H^n(X; G) \xrightarrow{i^*} H^n(A; G) \xrightarrow{\delta} H^{n+1}(X, A; G) \to \cdots . $$
3. *Eksizyon.* $Z \subseteq A \subseteq X$ ise ve $Z$'nin kapanışı $A$'nın içinin bir alt kümesi ise içerme dönüşümü $H^n(X, A; G) \to H^n(X \setminus Z, A \setminus Z; G)$ izomorfizmalarını indükler.
4. *Mayer-Vietoris.* $A, B \subseteq X$ ise ve bunların içleri $X$'i örtüyorsa şu uzun tam dizi vardır:
$$ \cdots \to H^n(X; G) \to H^n(A; G) \oplus H^n(B; G) \to H^n(A \cap B; G) \xrightarrow{\delta} H^{n+1}(X; G) \to \cdots . $$
5. *Nokta.* Tek noktalı bir $P$ uzayı için $H^0(P; G) \cong G$'dir ve $n \ne 0$ için $H^n(P; G) = 0$'dır.
:::

::: proof
1. $f$'den $g$'ye bir homotopi, @prop:shom-prism gereğince $f_\sharp$'ten $g_\sharp$'e bir $P$ zincir homotopisi verir. @lem:coh-dual lemmasının 1. maddesi gereğince $f^\sharp$ ve $g^\sharp$ kozincir homotoptur, dolayısıyla $f^* = g^*$'dır.
2. $0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$ dizisi tamdır ve $C_n(X, A)$ serbesttir. @lem:coh-dual lemmasının 2. maddesi gereğince duali kozincir komplekslerinin kısa bir tam dizisidir. Bunun @eq:coh-long-exact uzun tam dizisi çiftin dizisidir. Doğallık @thm:exc-long-exact teoremindeki doğallıktan gelir.
3. $B = X \setminus Z$ ve $\mathcal{U} = \{ A, B \}$ olsun. $A$ ve $B$'nin içleri $X$'i örter. $C^{\mathcal{U}}_\bullet(X)$, $A$'daki ya da $B$'deki simplekslerin toplamı olan zincirler olsun. @prop:exc-small-chains önermesindeki dönüşümler $A$'nın zincirlerini $A$'nın zincirlerine gönderir, dolayısıyla $A$'nın zincirlerine göre bölüm gruplarına geçer. Demek ki $\iota \colon C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to C_\bullet(X, A)$ bir zincir homotopi denkliğidir. Ayrıca, ikisi de $B$'nin $A$ içinde olmayan simpleksleri üzerinde serbest olduğundan, $C^{\mathcal{U}}_n(X) / C_n(A) \cong C_n(B) / C_n(A \cap B)$'dir. Bu izomorfizma $\partial$ ile değişmelidir. Demek ki $C_\bullet(B, A \cap B) \to C_\bullet(X, A)$ içerme dönüşümü bir zincir homotopi denkliğidir. @lem:coh-dual lemmasının 1. maddesi gereğince $H^n(\cdot; G)$ üzerinde izomorfizmalar indükler.
4. @thm:exc-mayer-vietoris ispatındaki $0 \to C_\bullet(A \cap B) \to C_\bullet(A) \oplus C_\bullet(B) \to C^{\mathcal{U}}_\bullet(X) \to 0$ dizisi, $x \mapsto (x, -x)$ ve $(y, z) \mapsto y + z$ ile, tamdır. $C^{\mathcal{U}}_n(X)$ grubu $A$'daki ya da $B$'deki simpleksler üzerinde serbesttir. @lem:coh-dual lemmasının 2. maddesi gereğince dual dizi tamdır ve @eq:coh-long-exact uzun bir tam dizi verir. Bunun ilk terimleri $H^n(\operatorname{Hom}(C^{\mathcal{U}}_\bullet(X), G))$'dir. $\iota$ içerme dönüşümü @prop:exc-small-chains gereğince bir zincir homotopi denkliğidir, dolayısıyla @lem:coh-dual lemmasının 1. maddesi bu grupları $H^n(X; G)$ ile özdeşleştirir.
5. @thm:shom-point ispatında $C_n(P) = \mathbb{Z} \sigma_n$'dir ve $\partial \sigma_n$, $n \ge 2$ çift iken $\sigma_{n-1}$, $n$ tek iken $0$'dır. $\operatorname{Hom}(\mathbb{Z} \sigma_n, G) = G$ ile dual kompleks $G \xrightarrow{0} G \xrightarrow{1} G \xrightarrow{0} G \xrightarrow{1} \cdots$'dir ve kohomolojisi $0$ derecesinde $G$, öteki derecelerde $0$'dır.
:::

Homotopi denklikleri kohomoloji üzerinde izomorfizmalar indükler ve büzülebilir bir uzayın kohomolojisi bir noktanınkidir. Küreler için @thm:exc-spheres teoremindeki tümevarımın duali şunu verir:
$$ H^n(S^k; G) \cong G \quad \text{şu değerler için: } n = 0, k , \qquad H^n(S^k; G) = 0 \quad \text{öteki durumlarda} , $$ {#eq:coh-spheres}
burada $k \ge 1$'dir.

## Simpleksel ve hücresel kohomoloji

Bir $X$ Delta kompleksi için $C^\Delta_\bullet(X)$ simpleksel zincirleri $X$'in simpleksleri üzerinde serbesttir. Bunların duali $H^n_\Delta(X; G)$ simpleksel kohomolojisini verir. Sonlu bir kompleks için $\delta^n$'nin matrisi, $\partial_{n+1}$'in matrisinin devriğidir (@alg:coh-coboundary).

Bir $X$ CW kompleksi için Bölüm 8, $C^{\mathrm{CW}}_\bullet(X)$ hücresel zincir kompleksini kurar (@def:cell-cellular-complex). Bu, $n$-hücreler üzerinde serbesttir ve duali $H^n_{\mathrm{CW}}(X; G)$ hücresel kohomolojisini verir.

::: proposition prop:coh-cellular (Simpleksel ve hücresel kohomoloji) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$G$ değişmeli bir grup olsun.

1. Bir $X$ Delta kompleksi için @thm:shom-simplicial-singular teoremindeki $\theta$ dönüşümü $\theta^* \colon H^n(|X|; G) \to H^n_\Delta(X; G)$ izomorfizmalarını indükler.
2. Bir $X$ CW kompleksi için her $n$ için $H^n_{\mathrm{CW}}(X; G) \cong H^n(X; G)$'dir. Bu izomorfizma, doğal olmayan bir parçalanıştan geldiği için, burada kurulduğu biçimiyle doğal değildir.
:::

::: proof
1. $\theta \colon C^\Delta_\bullet(X) \to C_\bullet(|X|)$ dönüşümü serbest zincir komplekslerinin bir zincir dönüşümüdür ve @thm:shom-simplicial-singular gereğince homoloji üzerinde izomorfizmalar indükler. Kısım 9.5'teki @cor:coh-quasi-iso gereğince, katsayıları $G$'de olan kohomoloji üzerinde izomorfizmalar indükler. O ispat yalnızca cebir kullanır.
2. @thm:cell-cellular-singular gereğince her $n$ için $H_n(C^{\mathrm{CW}}_\bullet(X)) \cong H_n(X)$'tir. $C^{\mathrm{CW}}_\bullet(X)$ ve $C_\bullet(X)$'in ikisi de serbesttir. @thm:coh-uct gereğince serbest bir zincir kompleksinin kohomolojisini, izomorfizma farkıyla, homoloji grupları belirler. Demek ki kohomoloji grupları aynıdır.
:::

## Projektif düzlem

$\mathbb{R}P^2$'nin, sınırları @eq:coh-rp2-boundary ile verilen Delta kompleksini alın. Dual taban için $v^*, w^*, a^*, \ldots$ yazın: $a^*$, $a$ üzerinde $1$, öteki ayrıtlar üzerinde $0$'dır. $\partial \sigma = b - a + c$ ve $\partial \tau = a - b + c$'nin duali
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* - \tau^* , \qquad \delta c^* = \sigma^* + \tau^* , $$ {#eq:coh-rp2-delta}
ve $\delta v^* = - a^* - b^*$, $\delta w^* = a^* + b^*$ verir.

* *Derece $0$.* Koçevrimler $v^* + w^*$'ın katları, yani sabit fonksiyonlardır. Demek ki $H^0(\mathbb{R}P^2) \cong \mathbb{Z}$'dir.
* *Derece $1$.* $x a^* + y b^* + z c^*$ kozincirinin kosınırı $(-x + y + z) \sigma^* + (x - y + z) \tau^*$'dır. $z = x - y$ ve $z = y - x$ olduğunda, yani $z = 0$ ve $x = y$ olduğunda bir koçevrimdir. Koçevrimler $a^* + b^* = \delta w^*$'ın katlarıdır, dolayısıyla $H^1(\mathbb{R}P^2) = 0$'dır.
* *Derece $2$.* Kosınırları $\tau^* - \sigma^*$ ve $\sigma^* + \tau^*$ gerer. Bunlar $2 \sigma^*$'ı içerir ve satırları bu ikisi olan matrisin determinantı $-2$'dir. Demek ki $H^2(\mathbb{R}P^2) \cong \mathbb{Z}/2$'dir ve onu $\sigma^*$'ın sınıfı üretir.

$2$ modülünde üç ayrıtın da kosınırı $\sigma^* + \tau^*$'dır ve $\delta v^* = \delta w^* = a^* + b^*$'dır. Demek ki $a^* + c^*$, kosınır olmayan bir koçevrimdir ve $n = 0, 1, 2$ için $H^n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir.

Demek ki tam sayı katsayılı gruplar $\mathbb{Z}, 0, \mathbb{Z}/2$'dir (@fig:coh-rp2-cells), homoloji grupları ise $\mathbb{Z}, \mathbb{Z}/2, 0$'dır (@prop:shom-rp2). $\mathbb{Z}/2$ katsayılarıyla gruplar @prop:coh-rp2 önermesindeki homolojiyle aynıdır. Kısım 9.5 iki olguyu da açıklar.

::: figure fig:coh-rp2-cells {fig=g5-coh-rp2-cells width=0.9}
$\mathbb{R}P^2$'nin Delta kompleksi; $a$, $b$, $c$ ayrıtları ve $\sigma$ ve $\tau$ üçgenleri olan bir kare. (a) Tam sayı katsayıları: $c^*$'ın kosınırı $\sigma^* + \tau^*$'dır ve ayrıtların kosınırları $2 \sigma^*$'ı verir, dolayısıyla $\sigma^*$'ın $H^2$'deki mertebesi $2$'dir. (b) Katsayılar $\mathbb{Z}/2$'de: $a^* + c^*$ koçevrimi bir kosınır değildir ve $H^1$'i üretir.
:::

::: check chk:coh-cohomology
1. Bir köşeli ve bir ayrıtlı Delta kompleksinden $H^n(S^1)$'i hesaplayın.
2. $X$, iki yol bileşeni olan bir uzay olsun. $H^0(X; \mathbb{Z}/3)$ nedir?
3. @eq:coh-rp2-delta içinde $a^* + c^*$, tam sayı katsayılarıyla bir koçevrim midir? Katsayıları $\mathbb{Z}/2$'de iken bir koçevrim midir?
:::
