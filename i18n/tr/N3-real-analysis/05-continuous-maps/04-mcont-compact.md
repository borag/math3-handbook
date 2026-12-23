---
title: Sürekli dönüşümler ve kompakt uzaylar
source: content/N3-real-analysis/05-continuous-maps/04-mcont-compact.md
source_hash: "6bb14622"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı ve sınırlı bir aralıkta N1, sürekli fonksiyonlar için üç teorem ispatladı: uç değer teoremi, Heine-Cantor teoremi ve sürekli bir birebir örten fonksiyonun tersinin sürekliliği. Her ispatta yakınsak bir alt dizi alındı. Bölüm 4, bunun işe yaradığı kümelerin tam da kompakt kümeler olduğunu gösterdi. Bu yüzden üç teoremin üçü de kompakt metrik uzaylarda geçerlidir. Bu kısım birincisini ve üçüncüsünü ispatlar, ikincisi @sec:mcont-uniform kısmında ispatlanır.

::: theorem thm:mcont-compact-image (Kompakt kümelerin sürekli görüntüleri)
$f \colon X \to Y$ sürekli olsun ve $K \subseteq X$ kompakt olsun. O zaman $f(K)$ kompakttır.
:::

::: proof
$\mathcal{V}$, $f(K)$ kümesinin bir açık örtüsü olsun. Her $V \in \mathcal{V}$ için $f^{-1}(V)$ ters görüntüsü @thm:mcont-open-preimage gereğince açıktır ve bu ters görüntüler $K$'yi örter. $K$ kompakt olduğundan bunların sonlu tanesi, $f^{-1}(V_1), \dots, f^{-1}(V_m)$, $K$'yi örter. O zaman $V_1, \dots, V_m$, $f(K)$ kümesini örter.
:::

::: lean thm:mcont-compact-image
:::

Dizilerle bir ispat da o kadar kısadır. $f(K)$ kümesinin bir dizisi, $x_n \in K$ olmak üzere $f(x_n)$ biçimindedir. Bir $x_{n_k}$ alt dizisi $K$'deki bir $x$ noktasına yakınsar ve o zaman @prop:mcont-sequential gereğince $f(x_{n_k}) \to f(x)$ olur.

Teorem yeni kompakt kümeler verir. $S$ çemberi, kompakt $[0, 2\pi]$ aralığının $t \mapsto (\cos t, \sin t)$ altındaki görüntüsüdür. Sürekli bir $g \colon [a, b] \to \mathbb{R}$ fonksiyonunun grafiği, $[a, b]$ aralığının $t \mapsto (t, g(t))$ altındaki görüntüsüdür. İkisi de kompakttır ve Heine-Borel teoremine gerek yoktur. $[0, 1]$ aralığının sürekli bir görüntüsü büyük de olabilir: @exr:mcont-hilbert-curve alıştırması, $[0, 1]$ aralığından $[0, 1]^2$ karesinin üzerine sürekli bir dönüşüm kurar.

## En büyük ve en küçük değerler

::: theorem thm:mcont-extreme-value (Uç değer teoremi)
$K$ boş olmayan kompakt bir metrik uzay ve $f \colon K \to \mathbb{R}$ sürekli olsun. O zaman $f$ sınırlıdır ve şu koşulu sağlayan $p, q \in K$ noktaları vardır:
$$ f(p) \le f(x) \le f(q) \quad \text{şu değerlerin her biri için: } x \in K . $$
:::

::: proof
@thm:mcont-compact-image gereğince $f(K)$ kümesi $\mathbb{R}$'nin kompakt bir alt kümesidir. @prop:cpt-closed-bounded gereğince sınırlı ve kapalıdır, ayrıca boş değildir. Supremumu olan $M$, $f(K)$ kümesinin noktalarının bir limitidir, bu yüzden @thm:mtop-closed-sequential gereğince $f(K)$ içindedir. Yani bir $q \in K$ için $M = f(q)$ olur. İnfimum da aynı biçimde ele alınır.
:::

::: lean thm:mcont-extreme-value
:::

$K = [a, b]$ için bu, N1'in uç değer teoremidir (@thm:extreme-value). @fig:mcont-extreme-value, bunu düzlemin kompakt bir kümesi üzerinde doğrusal bir fonksiyon için gösteriyor. En büyük değer, fonksiyonun son düzey doğrusunun kümeyle kesiştiği yerdedir.

::: figure fig:mcont-extreme-value {fig=n3-mcont-extreme-value width=0.55}
Düzlemin, $r = 1 + 0.25 \cos 3\theta$ eğrisiyle sınırlanan kompakt bir $K$ kümesi ve $f(x, y) = x + y$ fonksiyonu. Kesikli çizgiler $x + y = c$ düzey doğrularıdır. Kesiksiz iki doğru, $K$ ile kesişen son doğrulardır ve $K$'ye, $f$'nin en büyük ve en küçük olduğu noktalarda değerler.
:::

Teorem kompaktlığı ister. $(0, 1]$ aralığında $1/x$ fonksiyonu sınırlı değildir, $(0, 1)$ aralığında ise $x$ fonksiyonu sınırlıdır ama en büyük değeri yoktur. Teoremin birçok uygulaması vardır, işte üçü.

::: corollary cor:mcont-nearest-point (En yakın noktalar ve uzaklıklar)
1. $K$, $X$'in boş olmayan kompakt bir kümesi ve $p \in X$ olsun. O zaman bir $k \in K$ noktası için $d(p, k) = d(p, K)$ olur.
2. Boş olmayan kompakt bir $K$ kümesinin $d(x, y) = \operatorname{diam} K$ olacak biçimde iki noktası $x$ ve $y$ vardır.
3. $K$ kompakt, $F$ de $X$'te kapalı olsun, ikisi de boş olmasın ve $K \cap F = \emptyset$ olsun. O zaman öyle bir $r > 0$ vardır ki her $x \in K$ ve $y \in F$ için $d(x, y) \ge r$ olur.
:::

::: proof
1. $x \mapsto d(p, x)$ fonksiyonu @ex:mcont-distance örneği gereğince $K$ üzerinde süreklidir, bu yüzden bir en küçük değeri vardır.
2. $K \times K$ çarpımı @prop:cpt-product-two gereğince kompakttır ve $d \colon K \times K \to \mathbb{R}$ uzaklığı @exr:mcont-distance-continuous alıştırması gereğince süreklidir. Bu yüzden bir en büyük değeri vardır.
3. $x \mapsto d(x, F)$ fonksiyonu $K$ üzerinde süreklidir ve orada pozitiftir: $d(x, F) = 0$ olsaydı $x$, $F$'nin kapanışında olurdu ve bu kapanış $F$'dir. Fonksiyonun $K$ üzerindeki en küçük değeri $r$ pozitiftir ve $d(x, y) \ge d(x, F) \ge r$ olur.
:::

::: lean cor:mcont-nearest-point
:::

Madde 3, iki kapalı küme için geçersizdir. $\mathbb{R}^2$'de $x$ ekseni ve $xy = 1$ hiperbolü kapalı ve ayrıktır, ama $(n, 0)$ ve $(n, 1/n)$ noktaları arasındaki uzaklık $1/n$'dir.

## Ters dönüşümler

@ex:mcont-circle-bijection örneğindeki dönüşüm, tersi sürekli olmayan sürekli bir birebir örten dönüşümdür. Tanım kümesi olan $[0, 2\pi)$ kompakt değildir ve sorun buradan kaynaklanır.

::: theorem thm:mcont-compact-bijection (Kompakt uzaylardan sürekli birebir örten dönüşümler)
$K$ kompakt bir metrik uzay ve $f \colon K \to Y$, bir $Y$ metrik uzayı üzerine sürekli bir birebir örten dönüşüm olsun. O zaman $f$ bir homeomorfizmadır.
:::

::: proof
$g = f^{-1}$ dönüşümünün sürekli olduğunu @thm:mcont-open-preimage içindeki (3) ile gösteririz. $F$, $K$'de kapalı olsun. O zaman @prop:cpt-closed-subset gereğince $F$ kompakttır, @thm:mcont-compact-image gereğince $f(F)$ kompakttır ve @prop:cpt-closed-bounded gereğince $f(F)$, $Y$'de kapalıdır. Ama $f(F)$, $g^{-1}(F)$ ters görüntüsüdür. Yani $g$ altında her kapalı kümenin ters görüntüsü kapalıdır ve $g$ süreklidir.
:::

::: lean thm:mcont-compact-bijection
:::

İspat daha fazlasını gösterir: kompakt bir uzaydan tanımlı sürekli bir dönüşüm kapalı kümeleri kapalı kümelere gönderir (@exr:mcont-closed-map). $K = [a, b]$ için teorem, kapalı aralıklarda @thm:continuous-inverse için ikinci bir ispat verir. Ayrıca, $[0, 2\pi]$ aralığının uçları birbirine yapıştırıldığında çemberin $t \mapsto (\cos t, \sin t)$ parametrizasyonunun bir homeomorfizmaya dönüştüğünü gösterir. Sonraki “Kendinizi sınayın” kutusu bunu kesinleştirir.

::: check chk:mcont-compact
1. $f(x, y) = x + y$ fonksiyonunun kapalı birim diskteki en büyük ve en küçük değerini ve bunların oluştuğu noktaları bulun.
2. $f \colon [0, 1] \to \mathbb{R}$ sürekli olsun ve her $x$ için $f(x) > 0$ olsun. $f(x) \ge c$ eşitsizliğini her $x$ için sağlayan bir $c > 0$ olduğunu gösterin. Bu, $(0, 1]$ aralığında da geçerli midir?
3. $[0, 2\pi)$ üzerine $d(s, t) = \min(|s - t|, 2\pi - |s - t|)$ metriğini koyun. Bu metrikte $2\pi$ yakınındaki noktalar $0$'a yakındır. Bu uzayın kompakt olduğunu ve $t \mapsto (\cos t, \sin t)$ dönüşümünün bu uzaydan $S$ üzerine bir homeomorfizma olduğunu gösterin.
:::
