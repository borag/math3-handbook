---
title: "Yönlendirmeler"
source: content/G5-algebraic-topology/11-poincare-duality/02-pdual-orientation.md
source_hash: "52974f58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yüzeyin bir yönlendirmesi, her noktada, sıçrama yapmayan bir dönme yönüdür. Bu kısım bunu yerel homolojiyle ifade eder; böylece bu, pürüzsüz yapısı olsun ya da olmasın, her manifold için anlamlı olur.

## Yerel yönlendirmeler

Kısım boyunca $M$, boyutu $n \ge 1$ olan bir manifold (@def:ury-manifold), $R$ ise birim elemanı $1$ olan değişmeli bir halkadır. $A \subseteq M$ için
$$ H_k(M \mid A; R) = H_k(M, M \setminus A; R) , $$
ve $A = \{ x \}$ iken $H_k(M \mid x; R)$ yazın. $R = \mathbb{Z}$ iken $R$'yi yazmıyoruz. $A \subseteq B$ için çiftlerin $(M, M \setminus B) \to (M, M \setminus A)$ içerme dönüşümü bir $H_k(M \mid B) \to H_k(M \mid A)$ kısıtlaması verir. Bir $\alpha$ sınıfının $H_n(M \mid x)$'teki görüntüsü için $\alpha_x$ yazıyoruz.

@prop:exc-manifold-local gereğince $H_n(M \mid x) \cong \mathbb{Z}$ ve $k \ne n$ için $H_k(M \mid x) = 0$'dır. $\mathbb{R}^n$'de sınır dönüşümü bir $H_n(\mathbb{R}^n \mid x) \to \tilde{H}_{n-1}(\mathbb{R}^n \setminus x)$ izomorfizmasıdır, dolayısıyla bir üreteç, $x$'in çevresindeki küçük bir kürenin $H_{n-1}$'inin bir üretecinin bir seçimidir. $n = 2$ için bu, $x$'in çevresinde bir dönme yönüdür.

::: definition def:pdual-local-orientation (Yerel yönlendirme) {lean="none: the definition uses local homology, which Mathlib does not have"}
$M$'nin bir $x$ noktasındaki bir **yerel yönlendirme**si (local orientation), $H_n(M \mid x)$ sonsuz devirli grubunun bir $\mu_x$ üretecidir.
:::

Yakın noktalardaki yerel yönlendirmeleri karşılaştırmak için yuvarlar kullanıyoruz. $M$'de bir yuvar, $h \colon U \to h(U)$ bir harita ve $D$, kapanışı $h(U)$'nun içinde olan bir açık yuvar olmak üzere, bir $B = h^{-1}(D)$ açık kümesidir. Yuvarlar $M$'nin topolojisinin bir tabanını oluşturur.

::: lemma lem:pdual-convex (Dışbükey kümeler) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$K$, $\mathbb{R}^n$'nin sınırlı ve dışbükey bir alt kümesi ve $y \in K$ olsun. O zaman $H_k(\mathbb{R}^n \mid K; R) \to H_k(\mathbb{R}^n \mid y; R)$ kısıtlaması her $k$ için bir izomorfizmadır. Demek ki $H_n(\mathbb{R}^n \mid K; R) \cong R$'dir ve öteki gruplar $0$'dır. Aynısı $M$'de, bir $B$ yuvarı ve bir $y \in B$ noktası için de geçerlidir.
:::

::: proof
$S$, merkezi $y$ olan ve $K$'yi içinde bulunduran bir küre olsun. Her $z \ne y$ noktasını, $y$'den $z$'ye doğru giden ışın boyunca bu ışının $S$ üzerindeki noktasına itin. $z \notin K$ ise bu itmenin doğru parçası $K$ ile kesişmez, çünkü $K$ dışbükeydir ve $y$'yi içerir. Demek ki $S$, $\mathbb{R}^n \setminus K$'nin ve $\mathbb{R}^n \setminus y$'nin bir deformasyon retraktıdır ve $\mathbb{R}^n \setminus K \to \mathbb{R}^n \setminus y$ içerme dönüşümü homoloji üzerinde izomorfizmalar indükler. İki çiftin dizilerine uygulanan beş lemması (@prop:exc-five-lemma) birinci ifadeyi, @prop:exc-manifold-local ise grupları verir. Bir yuvar için eksizyon (@thm:exc-excision) $M$'nin yerine yuvarın haritasının $U$ tanım kümesini, sonra $h$, $U$'nun yerine $\mathbb{R}^n$'nin bir açık kümesini koyar, o kümenin yerine de $\mathbb{R}^n$ konur.
:::

Demek ki bir $B$ yuvarı için $H_n(M \mid B)$'nin her $\mu_B$ üreteci, $B$'nin her noktasında birden bir yerel yönlendirme verir (@fig:pdual-local-orientation).

::: figure fig:pdual-local-orientation {fig=g5-pdual-local-orientation width=0.75}
Bir yüzeyin yerel yönlendirmeleri. Bir $B$ yuvarı, $H_2(M \mid B)$'nin bir $\mu_B$ üretecini taşır. Bunun $B$'nin $x$ ve $y$ noktalarındaki görüntüleri, aynı dönme yönlü küçük çemberler olarak çizilmiş $\mu_x$ ve $\mu_y$ yerel yönlendirmeleridir.
:::

::: definition def:pdual-orientation (Yönlendirme) {lean="none: the definition uses local homology, which Mathlib does not have"}
$M$'nin bir **homolojik yönlendirme**si (homological orientation), kısaca bir yönlendirmesi, her $x$ noktasına bir $\mu_x$ yerel yönlendirmesi atayan ve yerel olarak tutarlı olan bir $x \mapsto \mu_x$ fonksiyonudur. Bu, her noktanın, bütün $y \in B$ için $(\mu_B)_y = \mu_y$ olan bir $B$ yuvarı ve bir $\mu_B \in H_n(M \mid B)$ sınıfı olduğu anlamına gelir. Manifoldun bir yönlendirmesi varsa manifold yönlendirilebilirdir, bir yönlendirme seçildiğinde de yönlendirilmiştir.
:::

$\mathbb{R}^n$ uzayı yönlendirilebilirdir. $D_r$, $0$ merkezli ve $r$ yarıçaplı açık yuvar olsun. @lem:pdual-convex gereğince $s < r$ için $H_n(\mathbb{R}^n \mid D_r) \to H_n(\mathbb{R}^n \mid D_s)$ kısıtlamaları izomorfizmadır. Demek ki $0$'daki bir üreteç bütün bu grupların uyumlu üreteçlerini verir ve bunların görüntüleri yerel yönlendirmeleri verir. Yönlendirilmiş bir manifoldun bir açık alt kümesi, eksizyon gereğince, aynı yerel yönlendirmelerle yönlendirilir.

## Bir halkadaki katsayılar

Homoloji için evrensel katsayı teoremi (@thm:coh-uct-homology) gereğince $H_n(M \mid x; R) \cong \mathbb{Z} \otimes R \cong R$'dir. $R$'nin $R$-modül olarak bir üreteci $R$'nin tersinir bir elemanıdır.

::: definition def:pdual-r-orientation (Katsayılı yönlendirme) {lean="none: the definition uses local homology, which Mathlib does not have"}
Bir $R$ halkası için bir **halka katsayılı yönlendirme** (orientation with coefficients in a ring), yani bir $R$-yönlendirmesi, her $\mu_x$, $H_n(M \mid x; R)$'yi $R$-modül olarak üretecek biçimde bir $x \mapsto \mu_x$ fonksiyonudur. Bu fonksiyon ayrıca @def:pdual-orientation tanımındaki gibi yerel olarak tutarlı olmalıdır.
:::

Bir yönlendirme, $\mathbb{Z} \to R$ dönüşümüyle, bir $R$-yönlendirmesi verir. $R = \mathbb{Z}/2$ için üreteçler üzerindeki koşul boştur, çünkü $1$ tek tersinir elemandır.

::: proposition prop:pdual-z2-orientable (Her manifold Z/2 üzerinde yönlendirilebilirdir) {lean="none: the statement uses orientations, which this library has not defined yet"}
Her manifoldun tek bir $\mathbb{Z}/2$-yönlendirmesi vardır.
:::

::: proof
$\mu_x$, $H_n(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$'nin sıfırdan farklı elemanı olsun. Bir $B$ yuvarı için $H_n(M \mid B; \mathbb{Z}/2)$ grubu $\mathbb{Z}/2$'dir ve @lem:pdual-convex gereğince sıfırdan farklı elemanı her $y \in B$ için $\mu_y$'ye gider. Demek ki $x \mapsto \mu_x$ yerel olarak tutarlıdır. Başka bir seçim yoktur.
:::

## Yönlendirme çift örtüsü

$\hat{M}$, $x \in M$ ve $\mu_x$, $x$'te bir yerel yönlendirme olmak üzere $(x, \mu_x)$ ikililerinin kümesi olsun ve $p(x, \mu_x) = x$ olsun. Bir $B$ yuvarı ve $H_n(M \mid B)$'nin bir $\mu_B$ üreteci için şöyle alın:
$$ U(\mu_B) = \{ (y, (\mu_B)_y) : y \in B \} . $$
$(y, \mu_y)$, $U(\mu_B)$'de ve $U(\mu_{B'})$'de ise $B \cap B'$'nün içinde, $y$'yi içeren bir $B''$ yuvarı alın ve $\mu_{B''}$, $\mu_B$'nin görüntüsü olsun. @lem:pdual-convex gereğince $\mu_{B''}$ ile $\mu_{B'}$'nün görüntüsü aynıdır, çünkü ikisi de $\mu_y$'ye gider. Demek ki $U(\mu_{B''})$ iki kümenin de içindedir ve $U(\mu_B)$ kümeleri $\hat{M}$ üzerinde bir topolojinin tabanıdır.

::: proposition prop:pdual-orientation-cover (Yönlendirme çift örtüsü) {lean="none: the statement uses orientations, which this library has not defined yet"}
1. $p \colon \hat{M} \to M$ dönüşümü iki yapraklı bir örtü dönüşümüdür.
2. $M$'nin bir yönlendirmesi, $p$'nin bir kesitiyle, yani $p \circ s = \mathrm{id}$ olan bir $s \colon M \to \hat{M}$ dönüşümüyle aynı şeydir.
3. $M$ bağlantılı olsun. O zaman $M$ ancak ve ancak $\hat{M}$ bağlantılı değilse yönlendirilebilirdir ve bu durumda $M$'nin tam olarak iki yönlendirmesi vardır.
4. $M$ bağlantılı ise ve $\pi_1(M)$'nin indeksi $2$ olan bir alt grubu yoksa $M$ yönlendirilebilirdir. Özel olarak, basit bağlantılı her manifold yönlendirilebilirdir.
:::

::: proof
1. Bir $B$ yuvarı üzerinde $p^{-1}(B)$ kümesi $U(\mu_B)$ ve $U(-\mu_B)$'nin birleşimidir. $\mathbb{Z}$'de $\mu_y \ne -\mu_y$ olduğundan bunlar ayrıktır. $p$ dönüşümü bunların her birinden $B$ üzerine birebir örten bir dönüşümdür. $U(\mu_B)$'nin içindeki temel açık kümeleri $B$'nin içindeki yuvarlar üzerine gönderir, dolayısıyla $B$ üzerine bir homeomorfizmadır.
2. Bir $s(x) = (x, \mu_x)$ fonksiyonu, $s(x)$'i içeren her $U(\mu_B)$ temel kümesinin içine $x$'in bir komşuluğunu gönderdiğinde $x$'te süreklidir. Bu, @def:pdual-orientation tanımındaki yerel tutarlılıktır.
3. Bir $\mu$ yönlendirmesi, $\hat{M}$'yi örten ayrık $s(M)$ ve $(-s)(M)$ açık kümelerini verir. Tersine, $W \subseteq \hat{M}$ açık ve kapalı olsun, boş olmasın ve $\hat{M}$'nin tamamı olmasın. Bir $B$ yuvarı üzerinde $W$ kümesi $U(\mu_B)$'nin ya tamamını içerir ya da hiçbir noktasını içermez, çünkü $B$ bağlantılıdır. Demek ki $W$'nin $x$ üzerindeki noktalarının sayısı yerel sabittir, dolayısıyla $M$ üzerinde sabittir. $W$ boş olmadığından ve $\hat{M}$ olmadığından bu sayı $1$'dir. O zaman $W$ bir kesitin görüntüsüdür. İki yönlendirme bir açık küme üzerinde aynı, bir açık küme üzerinde birbirinin tersidir, dolayısıyla bağlantılı bir $M$ üzerinde eşit ya da birbirinin tersidir.
4. $M$'nin yönlendirilebilir olmadığını varsayın. O zaman madde 3 gereğince $\hat{M}$ bağlantılıdır ve $p$ bir yerel homeomorfizma olduğundan yerel yol bağlantılıdır. Demek ki yol bağlantılıdır ve @prop:covr-sheets gereğince $p_* \pi_1(\hat{M})$ alt grubunun $\pi_1(M)$'deki indeksi $2$'dir.
:::

Demek ki $S^n$, $n \ge 2$ için yönlendirilebilirdir; basit bağlantılı olan (Kısım 11.6) $\mathbb{C}P^n$ de öyledir. Açık Möbius şeridi öteki durumun standart örneğidir. Üzerinde bir ok olan küçük bir çember, şeridin orta çemberi çevresinde bir kez taşındığında, ters dönme yönüyle geri gelir (@fig:pdual-orientation-cover). Şerit, $(0, t)$'nin $(1, -t)$'ye yapıştırıldığı bir $[0, 1] \times (-1, 1)$ şerididir ve $t \mapsto -t$ dönüşümü bir yansımadır. @thm:cell-degree-properties teoreminin 6. maddesi gereğince yansımaların derecesi $-1$'dir ve dönme yönünün tersine dönmesi budur. Demek ki orta çemberin bir noktası üzerindeki iki nokta $\hat{M}$'de bir yolla birleşir ve $\hat{M}$ bağlantılıdır. Kısım 11.3, $\mathbb{R}P^2$ ve Klein şişesinin yönlendirilebilir olmadığını ispatlar.

::: figure fig:pdual-orientation-cover {fig=g5-pdual-orientation-cover width=0.85}
Uçları yarım dönüşle yapıştırılmış bir şerit olarak Möbius şeridi. $x$'teki bir yerel yönlendirme, orta çember boyunca taşındığında, $x$'e tersi olarak geri gelir. Demek ki $\hat{M}$ yönlendirme çift örtüsü bağlantılıdır. Bu örtü, şeridin çevresinde iki kez dolanan bir dairesel halkadır.
:::

::: check chk:pdual-orientation
1. $\mathbb{R}$'nin bir $x$ noktasındaki iki yerel yönlendirmesi nedir? Onları $\tilde{H}_0(\mathbb{R} \setminus x)$'e giden sınır dönüşümüyle betimleyin.
2. $\pi_1(M) \cong \mathbb{Z}/3$ olan her manifoldun neden bir yönlendirmesi vardır?
3. $M$ iki çemberin ayrık birleşimi olsun. $M$'nin kaç yönlendirmesi ve $\hat{M}$'nin kaç bileşeni vardır?
:::
