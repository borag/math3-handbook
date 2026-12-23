---
title: "Birinci varyasyon"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/05-rgeo-first-variation.md
source_hash: "7c5010a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir en kısa eğri, onu biraz hareket ettirdiğimizde daha kısa olamaz. Bu koşul bir denklemdir: uzunluğun türevi sıfırdır. Bu, jeodezik denklemini yeniden verir ve uçları hareket edebilen eğriler için de işe yarar.

Parçalı pürüzsüz bir $c \colon [a, b] \to M$ eğrisi için uzunluğu ve enerjiyi kullanırız:
$$ L(c) = \int_a^b |c'| \, dt , \qquad E(c) = \frac12 \int_a^b |c'|^2 \, dt . $$ {#eq:rgeo-energy}
Cauchy-Schwarz eşitsizliği $L(c)^2 \le 2(b - a) E(c)$ verir; eşitlik ancak ve ancak hız sabitse sağlanır. Enerjide kök yoktur, dolayısıyla türevini almak daha kolaydır.

$c$'nin bir varyasyonu, $f(0, t) = c(t)$ olan ve sonlu sayıda zamanın arasındaki $a = t_0 < t_1 < \dots < t_k = b$ şeritleri üzerinde pürüzsüz olan sürekli bir $f \colon (-\delta, \delta) \times [a, b] \to M$ dönüşümüdür. $c_s = f(s, \cdot)$ yazın. Varyasyon alanı $V(t) = \partial_s f(0, t)$'dir. $c$ boyunca süreklidir. $0 < i < k$ için $\Delta_i = c'(t_i^+) - c'(t_i^-)$, hız vektörünün $t_i$'deki sıçraması olsun.

::: theorem thm:rgeo-first-variation (Enerjinin ve uzunluğun birinci varyasyonu)
Bu varyasyon için **enerjinin birinci varyasyonu** (first variation of energy) şudur:
$$ \frac{d}{ds} E(c_s) \Big|_{s = 0} = \langle V, c' \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle V(t_i), \Delta_i \rangle - \int_a^b \langle V, D_t c' \rangle \, dt . $$ {#eq:rgeo-first-variation}
$c$'nin sabit hızı $\ell > 0$ ise $\frac{d}{ds} L(c_s)|_{s=0}$, sağ tarafın $\ell$'ye bölünmüş hâlidir.
:::

::: proof
Her şerit üzerinde @eq:lcc-symmetry eşitliğini kullanırız:
$$ \partial_s \, \tfrac12 |\partial_t f|^2 = \langle D_s \partial_t f, \partial_t f \rangle = \langle D_t \partial_s f, \partial_t f \rangle = \partial_t \langle \partial_s f, \partial_t f \rangle - \langle \partial_s f, D_t \partial_t f \rangle . $$
$s = 0$ koyun ve $[t_{i-1}, t_i]$ üzerinde integral alın. Birinci terim, şeridin iki ucunda $\langle V, c' \rangle$ verir. $i$ üzerinden toplamda $t_i$ zamanının katkısı $\langle V(t_i), c'(t_i^-) - c'(t_i^+) \rangle$'dir. Bu, @eq:rgeo-first-variation formülünü ispatlar. Uzunluk için, $s = 0$'ın yakınında $\partial_s |\partial_t f| = \langle D_s \partial_t f, \partial_t f \rangle / |\partial_t f|$'dir ve $s = 0$'da payda $\ell$'dir.
:::

::: corollary cor:rgeo-critical (Kritik eğriler jeodeziktir)
Parçalı pürüzsüz bir $c \colon [a, b] \to M$ eğrisi ancak ve ancak uçları sabit olan, yani $c_s(a) = c(a)$ ve $c_s(b) = c(b)$ olan her varyasyon için $\frac{d}{ds} E(c_s)|_{s=0} = 0$ ise bir jeodeziktir.
:::

::: proof
$c$ bir jeodezik ve uçlar sabit ise @eq:rgeo-first-variation formülünün bütün terimleri $0$'dır. Karşıtı için: $c$ boyunca $V(a) = 0$ ve $V(b) = 0$ olan her parçalı pürüzsüz $V$ alanı, $f(s, t) = \exp(sV(t))$ varyasyonunun alanıdır. $[a, b]$ kompakt ve $\mathcal{E}$ açık olduğundan bu varyasyon küçük $|s|$ için tanımlıdır.

$\chi \ge 0$ pürüzsüz, bütün $t_i$'lerde $\chi = 0$ ve başka yerlerde $\chi > 0$ olmak üzere $V = \chi D_t c'$ alın. O zaman $\int \chi |D_t c'|^2 dt = 0$'dır, dolayısıyla $c$ her şerit üzerinde bir jeodeziktir. Şimdi $V(t_i) = \Delta_i$ olan bir $V$ alanı alın. O zaman $\sum_i |\Delta_i|^2 = 0$'dır. Demek ki hız vektörünün sıçraması yoktur ve @thm:rgeo-geodesic-flow içindeki teklik gereğince parçalar aynı jeodeziğin parçalarıdır.
:::

Kritik bir eğri en kısa olmak zorunda değildir. $S^2$ üzerinde uzunluğu $\frac{3\pi}{2}$ olan bir büyük çember yayı kritiktir. Yakınındakiler arasında bir minimum olup olmadığı, Bölüm 7'deki ikinci varyasyonun sorusudur.

::: corollary cor:rgeo-perpendicular (Altmanifoldlar arasındaki en kısa eğriler)
$A, B \subseteq M$ gömülü altmanifoldlar olsun ve $c \colon [a, b] \to M$, $c(a) \in A$ ve $c(b) \in B$ olan, sabit hızı $\ell > 0$ olan bir eğri olsun. $A$'dan $B$'ye giden hiçbir parçalı pürüzsüz eğrinin daha kısa olmadığını varsayalım. O zaman $c$ bir jeodeziktir ve $c(a)$'da $A$'ya, $c(b)$'de $B$'ye ortogonaldir.
:::

::: proof
Eğri, kendi uçları arasında bir en kısa eğridir, dolayısıyla @cor:rgeo-shortest-is-geodesic gereğince bir jeodeziktir. $u \in T_{c(a)}A$ olsun ve $\alpha$, $A$ içinde $\alpha(0) = c(a)$ ve $\alpha'(0) = u$ olan bir eğri olsun. $c(a)$ çevresindeki bir haritada şunu koyun:
$$ f(s, t) = c(t) + \chi(t) (\alpha(s) - \alpha(0)) , $$
Burada $\chi$ pürüzsüzdür, $\chi(a) = 1$'dir ve $c$'nin haritanın içinde olduğu kısa bir aralığın dışında $\chi = 0$'dır. Öbür $t$'ler için $f(s, t) = c(t)$ olsun. Bu varyasyon $A$ üzerinde başlar ve $c(b)$'de biter ve $V(a) = u$'dur. Dolayısıyla $L(c_s)$'nin $s = 0$'da bir minimumu vardır ve birinci varyasyon $0 = -\langle u, c'(a) \rangle/\ell$ verir. Öbür uç için de aynısı geçerlidir.
:::

::: example ex:rgeo-nearest-line (Bir doğru üzerindeki en yakın nokta)
Yarı düzlemin $x = 0$ doğrusunun hangi noktası $p = (1, 1)$'e en yakındır? Doğruyu dik açıyla kesen jeodezikler, merkezi $0$ olan yarım çemberlerdir. Bunların $p$'den geçeni doğruyu $q = (0, \sqrt2)$'de keser. @eq:rmet-half-space-distance gereğince $p$'den $(0, y)$'ye uzaklık şudur:
$$ \operatorname{arcosh}\Big(1 + \frac{1 + (1 - y)^2}{2y}\Big) = \operatorname{arcosh} \frac{2 + y^2}{2y} . $$
Kesir, $\sqrt2$ olan minimumunu $y = \sqrt2$'de alır. Demek ki en yakın nokta $q$'dur ve uzaklığı $\operatorname{arcosh} \sqrt2 = 0.8814$'tür.
:::

::: check chk:rgeo-first-variation
1. @thm:rgeo-first-variation, uzunluk için neden $\ell > 0$'a ihtiyaç duyar?
2. $c$ kapalı bir eğri olsun ve bütün $c_s$'ler kapalı olsun. Hangi kapalı eğriler $E$ için kritiktir?
3. $\mathbb{R}^2$'de $c(t) = (t^2, 0)$, $0 \le t \le 1$ için $L$'yi ve $E$'yi hesaplayın ve $L^2$'yi $2E$ ile karşılaştırın.
:::
