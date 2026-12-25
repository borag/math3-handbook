---
title: Gömülü altmanifoldlar
source: content/G4-manifolds/03-submersions-immersions/04-sie-submanifolds.md
source_hash: "b26fde05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir manifoldun bir alt kümesi iki biçimde kendi başına bir manifold olabilir. Üzerinde, içerme dönüşümünün bir gömme olduğu bir pürüzsüz yapı taşıyabilir ya da büyük manifoldun uygun haritalarında $\mathbb{R}^m$ içindeki düz bir $\mathbb{R}^k \times 0$ parçası gibi görünebilir. Bu kısmın ana teoremi, iki bakışın uyuştuğunu ve pürüzsüz yapının biricik olduğunu söyler.

## Dilim haritaları

$M$, boyutu $m$ olan bir manifold olsun ve $0 \le k \le m$ olsun. $\pi \colon \mathbb{R}^m \to \mathbb{R}^k$ ile ilk $k$ koordinata izdüşümü, $\mathbb{R}^k \times 0$ ile de son $m - k$ koordinatı $0$ olan noktaların kümesini gösterelim.

::: definition def:sie-slice-chart (Dilim haritası)
$S \subseteq M$ olsun. $M$'nin şu koşulu sağlayan bir $(U, \varphi)$ haritasına $S$ için $k$ boyutlu bir **dilim haritası** (slice chart) denir:
$$ \varphi(U \cap S) = \varphi(U) \cap (\mathbb{R}^k \times 0) . $$ {#eq:sie-slice}
:::

::: lean def:sie-slice-chart
:::

Bir dilim haritasında $S$, son $m - k$ koordinatın sıfır olduğu kümedir. Düzlemden $\{(x, 0) : x \le 0\}$ ışını çıkarılınca kalan kümede $\varphi(x, y) = (\theta, r - 1)$, $S^1 \subseteq \mathbb{R}^2$ birim çemberi için bir dilim haritasıdır. Burada $(r, \theta)$, $-\pi < \theta < \pi$ olan kutupsal koordinatlardır. Çember, $r - 1 = 0$ kümesidir. @fig:sie-slice içindeki resim bunu gösterir.

::: figure fig:sie-slice {fig=g4-sie-slice width=1.0}
Çember için bir dilim haritası. (a) $S^1$ çevresindeki dairesel halka üzerinde kutupsal ızgara, çember kalın çizilmiştir. (b) $\varphi = (\theta, r - 1)$ haritası halkayı bir dikdörtgene, çemberi de $r - 1 = 0$ ekseni üzerindeki doğru parçasına gönderir.
:::

::: definition def:sie-embedded-submanifold (Gömülü altmanifold)
Alt uzay topolojisi ve $k$ boyutlu bir pürüzsüz yapı ile donatılmış, $\iota \colon S \to M$ içerme dönüşümü bir pürüzsüz gömme olan bir $S \subseteq M$ alt kümesine $M$'nin $k$ boyutlu bir **gömülü altmanifold**u (embedded submanifold) denir. Koboyutu $m - k$'dir.
:::

::: lean def:sie-embedded-submanifold
:::

Başka kitaplar bunlara regüler altmanifold der. Alt uzay topolojisi tanımın parçasıdır, bu yüzden içerme dönüşümü kendi görüntüsü üzerine kendiliğinden bir homeomorfizmadır ve koşul, $\iota$'nın bir daldırma olmasıdır.

## Dilim haritası teoremi

::: theorem thm:sie-slice-chart (Dilim haritaları) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
$M$, boyutu $m$ olan bir manifold olsun, $S \subseteq M$ olsun ve $0 \le k \le m$ olsun.

1. $S$, $k$ boyutlu bir gömülü altmanifold ise $S$'nin her noktası, $S$ için $k$ boyutlu bir dilim haritasının tanım kümesinde bulunur.
2. $S$'nin her noktasının $k$ boyutlu bir dilim haritasının tanım kümesinde bulunduğunu varsayın. O zaman alt uzay topolojisiyle $S$'nin, onu $k$ boyutlu bir gömülü altmanifold yapan tek bir pürüzsüz yapısı vardır. Haritaları, $(U, \varphi)$ dilim haritaları için $\pi \circ \varphi|_{U \cap S}$ dönüşümlerini içerir.
:::

::: proof
*Madde 1.* $p \in S$ olsun. $\iota$ bir daldırma olduğundan @cor:sie-local-forms gereğince $S$'nin $p$ noktasında bir $(U_0, \varphi_0)$ haritası ve $M$'nin $p$ noktasında bir $(V, \psi)$ haritası vardır; öyle ki $U_0 \subseteq V$ ve $A = \varphi_0(U_0)$ içindeki $\mathbf{x}$ için $\psi \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$ olur. $S$ alt uzay topolojisine sahip olduğundan, $M$'nin bir $W$ açık kümesi için $U_0 = W \cap S$ olur. $V' = V \cap W \cap \psi^{-1}(A \times \mathbb{R}^{m-k})$ olsun. Bir $q \in V' \cap S$ noktası $W \cap S = U_0$ içinde bulunur, bu yüzden $\psi(q) = (\varphi_0(q), \mathbf{0}) \in \mathbb{R}^k \times 0$ olur. Tersine, $(\mathbf{x}, \mathbf{0}) \in \psi(V')$ ise $\mathbf{x} \in A$ ve $\psi^{-1}(\mathbf{x}, \mathbf{0}) = \varphi_0^{-1}(\mathbf{x}) \in S$ olur. Demek ki $(V', \psi|_{V'})$ bir dilim haritasıdır.

*Madde 2, varlık.* $S$'ye alt uzay topolojisini verin. $M$ Hausdorff ve ikinci sayılabilir olduğundan $S$ de öyledir. Bir $(U, \varphi)$ dilim haritası için $\hat\varphi = \pi \circ \varphi|_{U \cap S}$ dönüşümü, $S$'nin $U \cap S$ açık kümesinden, $\mathbb{R}^k$ içinde açık olan $\hat{A} = \{ \mathbf{x} : (\mathbf{x}, \mathbf{0}) \in \varphi(U) \}$ kümesi üzerine birebir ve örten bir dönüşümdür. Bu dönüşüm süreklidir ve tersi olan $\mathbf{x} \mapsto \varphi^{-1}(\mathbf{x}, \mathbf{0})$ de süreklidir, dolayısıyla bir homeomorfizmadır. İki dilim haritası için geçiş dönüşümü şudur:
$$ \hat\psi \circ \hat\varphi^{-1}(\mathbf{x}) = \pi \circ \psi \circ \varphi^{-1}(\mathbf{x}, \mathbf{0}) , $$
Bu, pürüzsüz dönüşümlerin bir bileşkesidir. Böylece $\hat\varphi$ dönüşümleri bir pürüzsüz atlas oluşturur ve bu atlas @thm:smf-maximal-atlas gereğince tek bir maksimal atlasın içinde kalır. $\hat\varphi$ ve $\varphi$ haritalarında içerme dönüşümünün yerel temsilcisi $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$ olup rankı $k$'dir. Demek ki $\iota$ bir daldırmadır ve görüntüsü üzerine bir homeomorfizmadır, dolayısıyla bir pürüzsüz gömmedir.

*Madde 2, teklik.* $\mathcal{A}$, $S$ üzerinde alt uzay topolojisiyle birlikte $\iota$'yı $k$ boyutlu bir gömme yapan bir pürüzsüz yapı olsun. $(U, \varphi)$ bir dilim haritası olsun. $U \cap S$ üzerinde $\hat\varphi = \pi \circ \varphi \circ \iota$ dönüşümü, pürüzsüz dönüşümlerin bileşkesi olarak $\mathcal{A}$ için pürüzsüzdür. Bir $q$ noktasındaki diferansiyeli $d\pi \circ d\varphi_q \circ d\iota_q$'dur. Burada $d\iota_q$ birebirdir, $d\varphi_q$ de öyledir. $\varphi \circ \iota$, $\mathbb{R}^k \times 0$ içinde değer aldığından $d(\varphi \circ \iota)_q$'nun görüntüsü $\mathbb{R}^k \times 0$ içinde kalır ve $\pi$ orada birebirdir. Demek ki $d\hat\varphi_q$, $k$ boyutlu uzaylar arasında bir izomorfizmadır. Ters fonksiyon teoremi (@thm:tgt-inverse-function) gereğince $\hat\varphi$ bir yerel difeomorfizmadır. Aynı zamanda $\hat{A}$ üzerine bir homeomorfizma olduğundan tersi pürüzsüzdür ve $\hat\varphi$, $\mathcal{A}$'nın bir haritasıdır. Böylece $\mathcal{A}$, varlık kısmındaki atlası içerir ve iki maksimal atlas eşittir.
:::

Demek ki “gömülü altmanifold” alt kümenin bir özelliğidir, ek bir veri değildir: en çok bir yapı vardır. Bir $S$ alt kümesinin dilim haritaları varsa ona gömülü altmanifold deriz ve biricik yapıyı kullanırız. Bu yapıda, aşağıdaki @thm:sie-immersed-smooth gereğince bir $G \colon P \to S$ dönüşümü ancak ve ancak $\iota \circ G$, $M$'ye giden pürüzsüz bir dönüşüm ise pürüzsüzdür. Dilim haritaları ayrıca $S$'nin yerel kapalı olduğunu gösterir: bir $(U, \varphi)$ dilim haritasının $U$ tanım kümesinde $S$, $U$ içinde kapalı olan $\varphi^{-1}(\mathbb{R}^k \times 0)$ kümesidir.

## Örnekler

Gömmelerin görüntüleri temel örneklerdir. $F \colon P \to M$ bir pürüzsüz gömme olsun. O zaman $F(P)$, $M$'nin $P$ ile aynı boyutlu bir gömülü altmanifoldudur ve $F$, $P$'nin $F(P)$ üzerine bir difeomorfizmasıdır. Bunu görmek için $P$'nin yapısını $F$ homeomorfizması aracılığıyla $F(P)$'ye taşıyın. Bu yapıda $F \colon P \to F(P)$ bir difeomorfizmadır ve $F(P)$'nin içerme dönüşümü, $F$ ile ters difeomorfizmanın bileşkesidir; dolayısıyla bir daldırmadır ve görüntüsü üzerine bir homeomorfizmadır. @thm:sie-proper-embedding gereğince, @sec:sie-embeddings kısmındaki $X(S^1 \times S^1) \subseteq \mathbb{R}^3$ simidi bir gömülü altmanifolddur.

::: proposition prop:sie-graph (Grafikler gömülü altmanifolddur) {lean="none: this library has not stated it yet"}
$U \subseteq \mathbb{R}^m$ açık ve $f \colon U \to \mathbb{R}^n$ pürüzsüz olsun. $\Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \}$ grafiği, $\mathbb{R}^{m+n}$'nin $m$ boyutlu bir gömülü altmanifoldudur.
:::

::: proof
$\varphi(\mathbf{x}, \mathbf{y}) = (\mathbf{x}, \mathbf{y} - f(\mathbf{x}))$ dönüşümü, $U \times \mathbb{R}^n$'den kendi üzerine bir difeomorfizmadır ve tersi $(\mathbf{x}, \mathbf{z}) \mapsto (\mathbf{x}, \mathbf{z} + f(\mathbf{x}))$'dir. $\Gamma(f)$'yi $U \times \{\mathbf{0}\}$ üzerine gönderir. Demek ki $\Gamma(f)$'nin tamamını kapsayan bir dilim haritasıdır ve @thm:sie-slice-chart uygulanır.
:::

Grafiğin $\hat\varphi$ haritası, $(\mathbf{x}, f(\mathbf{x})) \mapsto \mathbf{x}$ izdüşümüdür; bu, @prop:smf-graph-charts içindeki haritadır. Yani Bölüm 1'deki yapı, biricik gömülü yapıdır. Aynısı küre için de geçerlidir. $S^2$'nin $\{ z > 0 \}$ üst yarım küresi, açık disk üzerinde $\sqrt{1 - x^2 - y^2}$ fonksiyonunun grafiğidir. Böylece $S^2$'nin her noktasının bir dilim haritası vardır ve @thm:smf-sphere içindeki yapı, gömülü yapıdır.

Açık alt kümeler, dilim haritaları olarak birim haritalarıyla, koboyutu $0$ olan gömülü altmanifoldlardır. Tek bir nokta, o noktayı merkez alan bir haritayla, $0$ boyutlu bir gömülü altmanifolddur. @prop:sie-figure-eight içindeki sekiz şekli $E$, hiçbir yapıda $1$ boyutlu bir gömülü altmanifold değildir. İspat @exr:sie-eight-not-submanifold alıştırmasında istenir.

## Altmanifoldların teğet uzayları

$S \subseteq M$ bir gömülü altmanifold ve $p \in S$ olsun. $d\iota_p \colon T_pS \to T_pM$ diferansiyeli birebirdir ve $T_pS$'yi görüntüsüyle, yani $T_pM$'nin $k$ boyutlu bir alt uzayıyla özdeşleriz.

::: proposition prop:sie-tangent-subspace (Bir altmanifoldun teğet uzayı) {lean="none: this library has not stated it yet"}
$S \subseteq M$, $k$ boyutlu bir gömülü altmanifold ve $p \in S$ olsun.

1. $p$'deki bir $(U, \varphi) = (U, x^1, \dots, x^m)$ dilim haritasında $T_pS$ alt uzayı, $\partial/\partial x^1|_p, \dots, \partial/\partial x^k|_p$ vektörleri tarafından gerilir.
2. $v \in T_pM$ vektörü, ancak ve ancak, $\gamma(0) = p$ olan ve her $t$ için $\gamma(t) \in S$ olan bir $\gamma \colon (-\varepsilon, \varepsilon) \to M$ pürüzsüz eğrisi için $v = \gamma'(0)$ ise $T_pS$ içinde bulunur.
:::

::: proof
*Madde 1.* $\hat\varphi$ ve $\varphi$ haritalarında içerme dönüşümü $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$'dır. @prop:tgt-jacobian gereğince $d\iota_p$, $\hat\varphi$'nin $\partial/\partial \hat{x}^i|_p$ koordinat vektörünü, $i \le k$ için $\partial/\partial x^i|_p$'ye gönderir.

*Madde 2.* $\gamma$, $M$ içinde $S$'de değer alan pürüzsüz bir eğri ise küçük $t$ için $\gamma(t)$ noktası $U \cap S$ içinde bulunur, bu yüzden $\varphi \circ \gamma$'nın son $m - k$ bileşeni sıfırdır. @def:tgt-velocity gereğince $\gamma'(0) = \sum_i (x^i \circ \gamma)'(0) \, \partial/\partial x^i|_p$ olur ve $i > k$ terimleri sıfırdır, dolayısıyla 1. madde gereğince $\gamma'(0) \in T_pS$ olur. Tersine, $v = \sum_{i \le k} a^i \, \partial/\partial x^i|_p$ için $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t(a^1, \dots, a^k, 0, \dots, 0) \big)$ eğrisi, küçük $t$ için @eq:sie-slice eşitliğinden ötürü $S$'de değer alır ve $\gamma'(0) = v$ olur.
:::

$S^2 \subseteq \mathbb{R}^3$ için 2. madde, @ex:tgt-sphere-velocities içindeki teğet düzlemi yeniden verir: küre üzerindeki eğrilerin $p$ noktasındaki hızları, $p$'ye ortogonal vektörlerdir. @sec:sie-level-sets kısmında üçüncü bir betimleme, bir çekirdek olarak verilir.

::: check chk:sie-submanifolds
1. $\mathbb{R}^2$ içindeki $x$-ekseni için her noktada bir dilim haritası verin. $\hat\varphi$ haritaları nelerdir?
2. $\{ (x, 0) : x \ge 0 \}$ kapalı yarı doğrusu, $\mathbb{R}^2$'nin bir gömülü altmanifoldu mudur?
3. $S$, $y = x^2$ parabolü olsun. $(1, 1)$ noktasındaki hangi vektörler $T_{(1,1)}S$ içinde bulunur?
:::
