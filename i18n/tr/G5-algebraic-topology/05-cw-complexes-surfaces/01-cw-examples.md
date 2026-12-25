---
title: "Hücrelerden uzay kurmak"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/01-cw-examples.md
source_hash: "895aded4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3 simidi bir noktadan, iki çemberden ve bir diskten kurdu ve grubunu bu parçalardan okudu. Bu kısım yöntemi genelleştirir. Her boyuttaki diskleri, boyut boyut ilerleyerek, sınır küreleri boyunca yapıştırıyoruz.

## Hücrelerinden simit

Bir $v$ noktasıyla başlayın. $I$ aralığının iki kopyasını, her kopyanın iki ucunu da $v$'ye yapıştırarak ekleyin. Sonuç, $a$ ve $b$ ilmekleriyle sekiz şeklidir. Sonra $a b a^{-1} b^{-1}$ kelimesinin ilmeği boyunca bir kare yapıştırın. @ex:svk-torus-cell gereğince sonuç $T^2$ simididir. @fig:cw-opening bu üç aşamayı gösterir.

Demek ki simidin $0$ boyutlu bir parçası, $1$ boyutlu iki parçası ve $2$ boyutlu bir parçası vardır. Nokta dışındaki her parça bir açık disktir: bir açık aralık ya da karenin içi. Sınırı, boyutu daha küçük olan parçalara yapıştırılır. $1$, $2$ ve $1$ sayıları $1 - 2 + 1 = 0$ verir. Sonraki kısımlar bu alterne toplamın yalnızca yüzeye bağlı olduğunu gösterir.

## Hücreler ve yapıştırılmaları

$\mathbb{R}^n$'nin kapalı birim yuvarı için $D^n$, sınır küresi için $S^{n-1}$ ve açık yuvar için $\operatorname{int} D^n = D^n \setminus S^{n-1}$ yazın. $D^0$ yuvarı tek bir noktadır ve $S^{-1}$ boştur. Bir *açık $n$-hücre*, $\operatorname{int} D^n$'ye homeomorf bir uzaydır, dolayısıyla bir açık $0$-hücre bir noktadır.

$X$ bir uzay, $J$ bir küme olsun ve her $\alpha \in J$ için $\varphi_\alpha \colon S^{n-1} \to X$ bir dönüşüm olsun. Her $\alpha$ için yuvarın bir $D^n_\alpha$ kopyasını alın ve $\varphi$, $S^{n-1}_\alpha$ sınırlarının ayrık birleşiminden $X$'e giden ve $\alpha$ kopyası üzerinde $\varphi_\alpha$ olan dönüşüm olsun. Sınırların birleşimi yuvarların birleşimi içinde kapalıdır, bu yüzden @def:spq-adjunction tanımındaki
$$ Y = X \cup_\varphi \bigsqcup_{\alpha \in J} D^n_\alpha $$
yapıştırma uzayı tanımlıdır. $Y$, $X$'ten $D^n_\alpha$ $n$-hücrelerini $\varphi_\alpha$ dönüşümleri boyunca yapıştırarak elde edilir deriz. $S^{-1}$ boş olduğundan $0$-hücreler yapıştırmak bir nokta kümesi ekler. Bir $1$-hücre yapıştırmak, bir aralığın iki ucunu $X$'in, eşit olabilen iki noktasına yapıştırır. Bir $2$-hücre yapıştırmak, @sec:svk-cells kısmındaki anlamda bir [[cell-attachment|hücre yapıştırmaktır]].

::: lemma lem:cw-attach (Hücreler yapıştırdıktan sonraki uzay) {lean="none: Mathlib has no space made by attaching cells"}
$Y$, $X$'ten $D^n_\alpha$ $n$-hücrelerini yapıştırarak elde edilsin ve $q$, $X \sqcup \bigsqcup_\alpha D^n_\alpha$'dan $Y$ üzerine bölüm dönüşümü olsun.

1. $q$'nun $X$'e kısıtlaması, $Y$'nin kapalı bir alt kümesi üzerine bir homeomorfizmadır.
2. Her $\alpha$ için $q$ dönüşümü $\operatorname{int} D^n_\alpha$'yı homeomorfizmayla $Y$'nin bir $e_\alpha$ açık alt kümesi üzerine gönderir. $e_\alpha$ kümeleri ayrıktır ve birleşimleri $Y \setminus q(X)$'tir.
3. Bir $F \subseteq Y$ kümesi, ancak ve ancak $q^{-1}(F) \cap X$, $X$ içinde ve her $\alpha$ için $q^{-1}(F) \cap D^n_\alpha$, $D^n_\alpha$ içinde kapalı ise kapalıdır.
:::

::: proof
Madde 3, bölüm topolojisinin tanımıdır, çünkü bir küme ayrık bir birleşimde ancak ve ancak her parçayla kapalı bir kümede kesişiyorsa kapalıdır. Madde 1 için $C \subseteq X$ kapalı olsun. Birleşimin, $q$'nun $q(C)$'nin içine gönderdiği noktaları $C \sqcup \bigsqcup_\alpha \varphi_\alpha^{-1}(C)$ kümesini oluşturur. Her $\varphi_\alpha$ sürekli olduğundan bu küme kapalıdır. Demek ki madde 3 gereğince $q(C)$ kapalıdır. Böylece $q$'nun $X$'e kısıtlaması sürekli, birebir ve kapalıdır, dolayısıyla kapalı $q(X)$ kümesi üzerine bir homeomorfizmadır. Madde 2 için, $q$ dönüşümü $\operatorname{int} D^n_\alpha$'nın hiçbir noktasını başka bir noktaya yapıştırmaz. Bu yüzden bir $U \subseteq \operatorname{int} D^n_\alpha$ açık kümesi için $q(U)$'nun ters görüntüsü $U$'dur ve bu açıktır. Böylece $q(U)$ açıktır ve $q$'nun $\operatorname{int} D^n_\alpha$'ya kısıtlaması sürekli, birebir ve açıktır. $Y$'nin $q(X)$ dışındaki bir noktası, bir yuvarın içindeki bir noktanın görüntüsüdür.
:::

Bundan sonra $X$'i $q(X)$ görüntüsüyle özdeşleştiriyoruz, böylece $X$, $Y$'nin kapalı bir alt uzayı olur. Sonraki lemma, bilinen bir uzayın içinde bir yapıştırma uzayını tanır.

::: lemma lem:cw-recognize (Bir yapıştırma uzayını tanımak) {lean="none: Mathlib has no space made by attaching cells"}
$X$ kompakt, $J$ sonlu ve $Z$ bir Hausdorff uzayı olsun. $g \colon X \sqcup \bigsqcup_{\alpha \in J} D^n_\alpha \to Z$ sürekli ve örten olsun ve $g(x) = g(y)$ eşitliğinin, ancak ve ancak $x$ ve $y$, $Y = X \cup_\varphi \bigsqcup_\alpha D^n_\alpha$ içinde yapıştırılıyorsa sağlandığını varsayın. O zaman $g$, $Y$'den $Z$ üzerine bir homeomorfizma indükler.
:::

::: proof
$g$ dönüşümü yapıştırmanın sınıfları üzerinde sabittir, bu yüzden $\bar{g} q = g$ olan sürekli bir $\bar{g} \colon Y \to Z$ dönüşümü indükler (@thm:spq-quotient-universal). Varsayım gereğince $\bar{g}$ birebir örten bir dönüşümdür. $Y$ uzayı kompakt bir uzayın görüntüsüdür, bu yüzden kompakttır (@thm:tcpt-image). Kompakt bir uzaydan bir Hausdorff uzayı üzerine sürekli ve birebir örten bir dönüşüm bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

## Küreler

::: example ex:cw-sphere-one-cell (Bir nokta ve bir hücreden bir küre)
$n \ge 1$ olsun. Bir $v$ noktasına, $S^{n-1} \to \{ v \}$ sabit dönüşümüyle bir $n$-hücre yapıştırın. G1'in, ikinci uzayı tek bir nokta olan bir yapıştırma uzayı için belirttiği gibi, sonuç $D^n / S^{n-1}$ bölüm uzayıdır. $h \colon D^n \to S^n \subseteq \mathbb{R}^n \times \mathbb{R}$ dönüşümünü şöyle tanımlayın:
$$ h(x) = \Bigl( \frac{\sin(\pi |x|)}{|x|} \, x , \ \cos(\pi |x|) \Bigr) \quad (x \neq 0) , \qquad h(0) = (0, 1) . $$
İlk parçanın uzunluğu $\sin(\pi |x|)$'tir ve bu, $x \to 0$ iken $0$'a yakınsar, bu yüzden $h$ süreklidir. İki parça $\sin^2 + \cos^2 = 1$ verir, bu yüzden $h$'nin değerleri $S^n$ içindedir.

Dönüşüm $|x| = r$ küresini, $S^n$'nin son koordinatı $\cos(\pi r)$ olan noktalarına gönderir. $0 < r < 1$ için bu küreyi birebir örten biçimde bu noktalar üzerine gönderir ve $S^{n-1}$'in tamamını $(0, -1)$ güney kutbuna gönderir. Demek ki $h$, $v$'yi $(0, -1)$'e gönderen dönüşümle birlikte @lem:cw-recognize lemmasının koşullarını sağlar. Böylece $S^n \cong D^n / S^{n-1}$ olur: kürenin bir $0$-hücreli ve bir $n$-hücreli bir yapısı vardır.
:::

Kürenin her boyutta iki hücreli bir yapısı da vardır. $S^0 = \{ -1, 1 \}$ ile, yani iki noktayla başlayın. $S^k \subseteq \mathbb{R}^{k+1}$ küresi, $S^{k-1}$'i son koordinatın $0$ olduğu küme olarak içerir. Son koordinatın en az $0$ olduğu kapalı üst yarım küre, son koordinatı unutan izdüşümle $D^k$'ye homeomorftur. Bunun tersi $x \mapsto (x, \sqrt{1 - |x|^2})$'dir ve yarım kürenin sınırı $S^{k-1}$'dir. Aynısı alt yarım küre için $-\sqrt{1 - |x|^2}$ ile geçerlidir. $S^{k-1} \sqcup D^k_+ \sqcup D^k_-$'yi $S^k$'ye, $S^{k-1}$ üzerinde içerme dönüşümüyle ve iki yuvar üzerinde bu iki ters dönüşümle gönderin. Bu dönüşüm sürekli ve örtendir ve tam olarak, $S^{k-1}$'in birim dönüşümü boyunca yapıştırmanın yapıştırdığı noktaları yapıştırır. @lem:cw-recognize gereğince şu elde edilir:
$$ S^k \cong S^{k-1} \cup_{\mathrm{id}} (D^k_+ \sqcup D^k_-) . $$
Demek ki $S^n$ iki $0$-hücreden, iki $1$-hücreden ve böyle devam ederek iki $n$-hücreye kadar kurulur. @fig:cw-sphere-cells, $S^2$ üzerindeki iki yapıyı da gösterir.

::: figure fig:cw-sphere-cells {fig=g5-cw-sphere-cells width=0.95}
$S^2$ küresi üzerinde iki hücre yapısı. (a) Sınır çemberi bir $v$ noktasında toplanan $D^2$ diski. (b) Güney kutbunda bir $v$ $0$-hücresi ve geri kalan her şey olan bir $2$-hücre ile küre. (c) Ekvatorda iki $0$-hücre ve iki $1$-hücre, $2$-hücreler olarak da iki yarım küre ile küre.
:::

Alterne sayımlar uyuşur. Bir nokta ve bir $2$-hücre $1 + 1 = 2$ verir. $0$, $1$ ve $2$ boyutlarının her birinde iki hücre $2 - 2 + 2 = 2$ verir. Simit $0$ vermişti. Bu sayılar, @sec:cw-surfaces kısmında tanımlanan, kürenin ve simidin Euler karakteristikleridir.

## Çizgeler ve yapıştırma sırası

Topolojik çizge (@def:svk-graph), $1$-hücreler yapıştırılmış bir köşe kümesidir. $D^1 = [-1, 1]$ aralığı $I$'nın bir kopyasıdır ve $S^0 = \{ -1, 1 \}$ sınırı ayrıtın başlangıcına ve bitişine gider. Demek ki Bölüm 3'ün çizgeleri tam olarak $0$-hücrelerden ve $1$-hücrelerden kurulan uzaylardır.

Simitte $2$-hücre, daha önce yapıştırılmış olan $1$-hücrelerden geçen bir ilmek boyunca yapıştırılır. Bu sıra genel kuraldır. $n$ boyutlu hücreler, boyutu $n$'den küçük olan hücrelerin oluşturduğu uzaya yapıştırılır. Bir disk, sınırı boyunca daha sonraki bir diske yapıştırılamazdı, çünkü o disk henüz orada değildir. Bu kural, olguları tümevarımla, her seferinde bir boyut olmak üzere ispatlamayı mümkün kılar.

Çarpımlar daha çok örnek verir. Çemberin bir $0$-hücresi ve bir $1$-hücresi vardır ve iki çemberin çarpımı bu hücrelerin dört çarpımına sahiptir. Bunlar bir nokta, iki açık aralık ve bir açık karedir: yukarıdaki simit yapısı. @exr:cw-product-cells, $S^1 \times S^1$ üzerindeki başka çarpım yapılarının hücrelerini sayar.

::: check chk:cw-examples
1. $S^1$ çemberi üzerinde üç $0$-hücreli bir yapı betimleyin. Kaç $1$-hücreye ihtiyacı vardır ve alterne sayım nedir?
2. @ex:cw-sphere-one-cell içinde $n = 1$ iken $h(\frac12)$, $S^1$'in hangi noktasıdır? $D^1$'in hangi noktaları kuzey kutbuna ve güney kutbuna gider?
3. İki noktalı bir uzaya, uçları bu iki noktada olan bir $1$-hücre yapıştırın. Hangi uzayı elde edersiniz? İki uç da aynı noktaya giderse ne olur?
:::
