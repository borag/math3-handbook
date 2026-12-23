---
title: "Yapıştırma"
source: content/G7-algebraic-varieties/12-spaces-with-functions/04-vspc-gluing.md
source_hash: "66f9e9e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ön varyeteler

::: definition def:vspc-prevariety (Ön varyete) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine open subsets of them as affine varieties, so prevarieties have no statement there"}
Bir **ön varyete** (prevariety), sonlu sayıda afin açık alt kümenin birleşimi olan bir fonksiyonlu uzaydır.
:::

Bir açık alt küme, uzayın tamamının fonksiyonlarıyla bir afin varyete ise ona afin denir. Her kuazi projektif varyete bir ön varyetedir: afin açık kümelerden oluşan sonlu bir örtüsü vardır.

::: lemma lem:vspc-prevariety (İlk özellikler) {lean="none: Mathlib has no prevarieties as spaces with functions, so these first properties have no statement there"}
$X$ bir ön varyete olsun.

1. Afin açık kümeler $X$'in topolojisinin bir tabanıdır ve noktalar kapalıdır.
2. $X$'in açık alt kümeleri ve kapalı alt kümeleri ön varyetelerdir.
3. $X$'in kapalı alt kümelerinin her kesin azalan zinciri sonludur. Demek ki $X$'in sonlu sayıda indirgenemez bileşeni vardır.
:::

::: proof
$X_i$ afin açık kümeleriyle $X = X_1 \cup \dots \cup X_r$ olsun.

1. Bir $W$ açık kümesi $W \cap X_i$ kümelerinin birleşimidir ve bunların her biri, afin olan, $X_i$'nin esas açık kümelerinin bir birleşimidir. $\{ p \} \cap X_i$ kümesi her $i$ için $X_i$ içinde kapalıdır, dolayısıyla $\{ p \}$ kapalıdır.
2. $X_i$'nin açık bir alt kümesi, $X_i$'nin sonlu sayıda esas açık kümesinin birleşimidir. Bu, ifadeyi açık kümeler için ispatlar. Kapalı bir $Z$ alt kümesi, $X_i$'lerin kapalı $Z \cap X_i$ alt kümelerinin birleşimidir ve bunlar afindir ve $Z$ içinde açıktır.
3. $X$ içindeki azalan bir zincir, her $X_i$ içinde azalan bir zincir verir ve bunların her biri sabitleşir (@thm:avar-dictionary ve Hilbert taban teoremi). Bileşenler Bölüm 1'deki gibi bulunur.
:::

Demek ki bir ön varyetenin *boyutu*, *yoğun* kümeler ve *indirgenemez* ön varyeteler, kuazi projektif varyetelerdeki gibi tanımlanır. $X$ indirgenemez ve $U \subseteq X$ açık, afin ve boş olmayan bir küme olsun. $k(X)$ fonksiyon cismi $k(U)$ cismidir. $U$'ya bağlı değildir, çünkü boş olmayan iki açık küme kesişir. $\mathcal{O}_{X,p}$ yerel halkası ve pürüzsüz noktalar, $p$'nin bir afin açık komşuluğuyla tanımlanır.

## Yapıştırma teoremi

Bir yapıştırmanın verileri; sonlu sayıda $X_1, \dots, X_r$ afin varyetesi, $U_{ii} = X_i$ olan $U_{ij} \subseteq X_i$ açık alt kümeleri ve $\varphi_{ij} : U_{ij} \to U_{ji}$ izomorfizmalarıdır. $\varphi_{ij}$ dönüşümü, $j$ sayfasının hangi noktasının $i$ sayfasının verilen bir noktasıyla aynı olduğunu söyler. Bütün $i, j, l$ için şunları isteriz:

$$ \varphi_{ii} = \mathrm{id} , \qquad \varphi_{ji} = \varphi_{ij}^{-1} , $$ {#eq:vspc-inverse}
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{ve} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{, şunun üzerinde: } U_{ij} \cap U_{il} . $$ {#eq:vspc-triple}

@eq:vspc-triple koşulu, $i$ sayfasından $l$ sayfasına $j$ sayfası üzerinden giden yolun, doğrudan yolla aynı noktayı verdiğini söyler. Bu veriler boyunca **varyetelerin yapıştırılması** (gluing of varieties), sonraki teoremin ön varyetesidir.

::: theorem thm:vspc-gluing (Yapıştırma) {lean="none: Mathlib has gluing of schemes, but not of prevarieties as spaces with functions with the data of the book"}
@eq:vspc-inverse ve @eq:vspc-triple koşullarını sağlayan yapıştırma verileri verilsin.

1. Bir $X$ ön varyetesi ve şu özelliklerdeki $\psi_i : X_i \to X$ dönüşümleri vardır: her $\psi_i$, $X$'in açık bir alt kümesi üzerine bir izomorfizmadır, $\psi_i(X_i)$ kümeleri $X$'i örter, $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$'dir ve $U_{ij}$ üzerinde $\psi_i = \psi_j \circ \varphi_{ij}$'dir.
2. $Y$ bir fonksiyonlu uzay ve $\beta_i : X_i \to Y$, bütün $i, j$ için $U_{ij}$ üzerinde $\beta_i = \beta_j \circ \varphi_{ij}$ olan morfizmalar olsun. O zaman $\beta \circ \psi_i = \beta_i$ eşitliğini bütün $i$'ler için sağlayan tam olarak bir $\beta : X \to Y$ morfizması vardır.
3. $X'$ ve $\psi_i'$ dönüşümleri de 1. maddenin özelliklerini taşıyorsa $\theta \circ \psi_i = \psi_i'$ eşitliğini bütün $i$'ler için sağlayan tam olarak bir $\theta : X \to X'$ izomorfizması vardır.
:::

::: proof
1. *Küme.* $X_i$'lerin ayrık birleşimi üzerinde $p \in X_i$ ve $q \in X_j$, $p \in U_{ij}$ ve $q = \varphi_{ij}(p)$ ise denk olsun. @eq:vspc-inverse gereğince bu bağıntı yansımalı ve simetriktir. $q' \in X_l$ olmak üzere $p \sim q$ ve $q \sim q'$ olsun. O zaman $q \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$'dir ve $\varphi_{ij}$ birebir olduğundan $p \in U_{il}$'dir. @eq:vspc-triple gereğince $\varphi_{il}(p) = \varphi_{jl}(q) = q'$ olur, dolayısıyla $p \sim q'$'dür. $X$ sınıfların kümesi ve $\psi_i : X_i \to X$ sınıfa götüren dönüşüm olsun. $\varphi_{ii} = \mathrm{id}$ olduğundan birebirdir. $\psi_i$ için iki formül bağıntının tanımı gereğince sağlanır.

   *Yapı.* Bütün $i$'ler için $\psi_i^{-1}(W)$, $X_i$ içinde açık ise $W \subseteq X$ kümesine açık diyelim. Bütün $i$'ler için $f \circ \psi_i$, $\psi_i^{-1}(W)$ üzerinde regüler ise $f : W \to k$ fonksiyonuna regüler diyelim. Bir topolojinin koşulları ve @def:vspc-space tanımının üç koşulu $X$ için sağlanır, çünkü her $X_i$ için sağlanırlar. $\psi_i$ dönüşümleri morfizmalardır.

   *Parçalar.* $V \subseteq X_i$ açık olsun. O zaman $\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$, $U_{ji}$ içinde, dolayısıyla $X_j$ içinde açıktır. Bu nedenle $\psi_i(V)$, $X$ içinde açıktır. $f$, $\psi_i(V)$ üzerinde, $f \circ \psi_i$, $V$ üzerinde regüler olan bir fonksiyon olsun. $\varphi_{ij}(V \cap U_{ij})$ üzerinde $f \circ \psi_j = (f \circ \psi_i) \circ \varphi_{ji}$'dir ve bu regülerdir. Demek ki $f$, $\psi_i(V)$ üzerinde regülerdir. Bu, $\psi_i$'nin $X_i$'den $\psi_i(X_i)$ açık alt kümesine bir izomorfizma olduğunu gösterir. Özel olarak $X$ bir ön varyetedir.
2. Olanaklı biricik dönüşüm $\beta(\psi_i(p)) = \beta_i(p)$'dir. İyi tanımlıdır, çünkü denk noktaların görüntüsü aynıdır. $\psi_i(X_i)$ açık kümesi üzerinde $\beta_i \circ \psi_i^{-1}$ morfizmasıdır. Demek ki $\beta$ bir morfizmadır.
3. $U_{ij}$ üzerinde $\psi_i' = \psi_j' \circ \varphi_{ij}$ olduğundan 2. madde, $\theta \circ \psi_i = \psi_i'$ olan biricik bir $\theta : X \to X'$ morfizması verir. 2. maddenin ispatı $X'$ için de geçerlidir ve bir $\theta' : X' \to X$ morfizması verir. Bileşkeler bütün $\psi_i$ ve $\psi_i'$'lerin görüntülerini sabit bırakır, dolayısıyla birim dönüşümlerdir.
:::

İspat yalnızca her $X_i$'nin bir ön varyete olduğunu kullandı, dolayısıyla ön varyeteler aynı biçimde yapıştırılabilir.

::: example ex:vspc-atlas (Üç sayfadan düzlem)
Projektif düzlemin, her biri $\mathbb{A}^2$'nin bir kopyası olan, $x_i \ne 0$ olan üç afin parçası vardır. $(u, v) = (x_1/x_0, x_2/x_0)$ birinci sayfadaki, $(u', v') = (x_0/x_1, x_2/x_1)$ ikinci sayfadaki koordinatlar olsun. Ortak kısım birinci sayfada $u \ne 0$, ikinci sayfada $u' \ne 0$'dır ve
$$ \varphi_{01}(u, v) = \Bigl( \frac{1}{u}, \frac{v}{u} \Bigr) . $$ {#eq:vspc-atlas}
Üçüncü sayfada $(u'', v'') = (x_0/x_2, x_1/x_2)$ koordinatlarını kullanırız. O zaman $\varphi_{12}(u', v') = (u'/v', 1/v')$ ve $\varphi_{02}(u, v) = (1/v, u/v)$'dir. @eq:vspc-triple koşulu bir hesaptır: $\varphi_{12}(1/u, v/u) = (1/v, u/v)$. Birinci sayfada eksik olan noktalar $x_0 = 0$ doğrusunu oluşturur. İkinci sayfada bu doğru $u' = 0$'dır (@fig:vspc-atlas).
:::

::: figure fig:vspc-atlas {fig=g7-vspc-atlas width=0.95}
$\mathbb{P}^2$'nin gerçek noktalarla çizilmiş üç sayfası. Her sayfada düzlemin tek bir doğrusu eksiktir ve öteki iki doğrunun bir kısmını eksenleri olarak gösterir. İşaretlenmiş nokta üç sayfanın üçünde de vardır.
:::

## Çarpımlar

Afin varyetelerin bir çarpımı bir afin varyetedir ve kapalı kümeleri, kapalı kümelerin çarpımlarından daha fazladır. Ön varyeteler için afin parçaların çarpımlarını yapıştırırız.

::: proposition prop:vspc-products (Ön varyetelerin çarpımları) {lean="none: Mathlib has products of schemes, but not of prevarieties as spaces with functions with the universal property of the book"}
$X$ ve $Y$ ön varyeteler olsun. İkililerin $X \times Y$ kümesi üzerinde şu özelliği taşıyan tam olarak bir ön varyete yapısı vardır. $X$'e ve $Y$'ye izdüşümler morfizmalardır ve bir $T$ fonksiyonlu uzayının herhangi $\alpha : T \to X$ ve $\beta : T \to Y$ morfizmaları için $(\alpha, \beta) : T \to X \times Y$ dönüşümü bir morfizmadır. $U \subseteq X$ ve $V \subseteq Y$ afin açık kümeler ise $U \times V$, halkası $k[U] \otimes_k k[V]$ olan bir afin açık alt kümedir. $X$ ve $Y$ indirgenemez ise $X \times Y$ indirgenemezdir.
:::

::: proof
*Biriciklik.* İki yapı bu özelliği taşıyorsa birim dönüşüm iki yönde de bir morfizmadır, çünkü bileşenleri izdüşümlerdir.

*Afin durum.* $X \subseteq \mathbb{A}^n$ ve $Y \subseteq \mathbb{A}^m$ kapalı olsun. @def:avar-product tanımındaki $X \times Y \subseteq \mathbb{A}^{n + m}$ afin varyetesini alalım. @prop:vspc-to-affine önermesinin 1. maddesi gereğince $X$'e, $Y$'ye ya da $X \times Y$'ye bir dönüşüm ancak ve ancak koordinatları regüler fonksiyonlar ise bir morfizmadır. Demek ki özellik sağlanır. Halka, @prop:avar-product-ring gereğince tensör çarpımıdır.

Genel durum @exr:vspc-products alıştırmasıdır. Afin parçaların $X_i \times Y_j$ çarpımları yapıştırılır ve özellik bunların ortak kısımlarda çakıştığını gösterir.
:::

Kuazi projektif $X$ ve $Y$ için bu, Bölüm 3'ün çarpımıdır. O $P$ çarpımı kuazi projektiftir, izdüşümleri morfizmalardır ve afin açık $U$ ve $V$ ile her $U \times V$ de kuazi projektiftir. Özellik gereğince $P \to X \times Y$ birim dönüşümü bir morfizmadır. @prop:mrat-product önermesinin 3. maddesi gereğince bütün $U$ ve $V$ için $U \times V \to P$ birim dönüşümü bir morfizmadır, dolayısıyla $X \times Y \to P$ birim dönüşümü de öyledir.

## İyi yapıştırmalar

İki orijinli doğru üzerinde $\mathbb{A}^1$'in iki kapsama dönüşümü $t = 0$ dışında çakışır, ama $0$'da çakışmaz. Demek ki iki morfizma yoğun bir küme üzerinde çakışıp yine de farklı olabilir. Sonraki tanım bunu dışarıda bırakır.

::: definition def:vspc-variety (Varyete) {lean="none: Mathlib has no products of prevarieties as spaces with functions, which separated prevarieties need"}
$\Delta_X = \{ (p, p) : p \in X \}$ köşegeni $X \times X$'in kapalı bir alt kümesi ise $X$ ön varyetesi bir **ayrılmış ön varyete**dir (separated prevariety). Bir **soyut varyete** (abstract variety) ya da kısaca bir varyete, ayrılmış bir ön varyetedir.
:::

::: proposition prop:vspc-separated (Ayrılmışlık ne verir?) {lean="none: Mathlib has no products of prevarieties and no separated prevarieties, so these statements have no statement there"}
1. $X$ bir varyete, $T$ bir fonksiyonlu uzay ve $\alpha, \beta : T \to X$ morfizmalar olsun. $\alpha = \beta$ olan küme $T$ içinde kapalıdır. $T$ bir ön varyete ise $\alpha$'nın grafiği $T \times X$ içinde kapalıdır.
2. $X$, $X_1, \dots, X_r$'nin yapıştırılması olsun. O zaman $X$ ancak ve ancak bütün $i, j$ için şu küme
$$ \Gamma_{ij} = \{ (p, \varphi_{ij}(p)) : p \in U_{ij} \} $$ {#eq:vspc-graph}
$X_i \times X_j$ içinde kapalı ise ayrılmıştır.
3. Kuazi projektif varyeteler varyetelerdir. Varyetelerin açık alt kümeleri, kapalı alt kümeleri ve çarpımları varyetelerdir.
:::

::: proof
1. $\alpha = \beta$ olan küme, $\Delta_X$'in $(\alpha, \beta) : T \to X \times X$ morfizması altındaki ters görüntüsüdür. Grafik, $T \times X$ içinde $(p, x) \mapsto \alpha(p)$ ve $(p, x) \mapsto x$ morfizmalarının çakıştığı kümedir.
2. $X_i \times X_j$ çarpımları $X \times X$'in bir açık örtüsüdür. Bir $(p, q) \in X_i \times X_j$ ikilisi ancak ve ancak $q = \varphi_{ij}(p)$ ise köşegen üzerindedir. Demek ki $\Gamma_{ij}$, $\Delta_X$'in $X_i \times X_j$ içindeki kısmıdır.
3. Kuazi projektif $X$ için bu, @prop:mrat-graph önermesinin 1. maddesidir. $Z$, bir $X$ varyetesinin açık ya da kapalı bir alt kümesi olsun. $Z \times Z \to X \times X$ kapsama dönüşümü bir morfizmadır ve $\Delta_Z$, $\Delta_X$'in ters görüntüsüdür. $X \times Y$ içinde köşegen, iki $(X \times Y)^2 \to X$ morfizmasının çakıştığı ve iki $(X \times Y)^2 \to Y$ morfizmasının çakıştığı kümedir.
:::

::: example ex:vspc-diagonal (İki yapıştırma için test)
$s = 1/t$ ile yapıştırma için $\Gamma_{12}$ kümesi $ts = 1$ hiperbolüdür ve $\mathbb{A}^2$'nin kapalı bir alt kümesidir. Demek ki bildiğimiz gibi $\mathbb{P}^1$ ayrılmıştır. $s = t$ ile yapıştırma için $\Gamma_{12}$ kümesi, orijini çıkarılmış $s = t$ doğrusudur. $\mathbb{A}^2$ içinde kapalı değildir, çünkü kapanışı $(0, 0)$'ı içerir. Bu nokta $(o_1, o_2)$ ikilisidir (@fig:vspc-diagonal). Demek ki iki orijinli doğru bir ön varyetedir ve bir varyete değildir. 3. madde gereğince kuazi projektif değildir.
:::

::: figure fig:vspc-diagonal {fig=g7-vspc-diagonal width=0.95}
Köşegenin $X_1 \times X_2$ parçasındaki kısmı, gerçek noktalarla. Solda, $s = 1/t$ için, kapalıdır. Sağda, $s = t$ için, kapanışının $(0, 0)$ noktası eksiktir.
:::

$T$ indirgenemez ise ve boş olmayan bir açık küme üzerinde $\alpha = \beta$ ise, ayrılmış bir hedef için her yerde $\alpha = \beta$'dır. Bunu sonraki kısımda kullanacağız. Bir varyetede iki afin açık kümenin kesişimi afindir (@exr:vspc-affine-intersection). İki orijinli düzlem, bunun bir ön varyetede doğru olmayabileceğini gösterir (@exr:vspc-plane-two-origins).

::: check chk:vspc-gluing
1. @ex:vspc-atlas örneğindeki $\varphi_{20}$'yi yazın ve $\varphi_{02}$'nin tersi olduğunu kontrol edin.
2. $\mathbb{A}^1$'in iki kopyasını boş küme boyunca yapıştırın. Sonuç ayrılmış mıdır? Afin midir?
3. @thm:vspc-gluing teoreminin ispatında $U_{ij}$ kümelerinin açık olmasına nerede gereksinimimiz vardır?
:::
