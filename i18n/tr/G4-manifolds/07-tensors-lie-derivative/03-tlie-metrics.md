---
title: Riemann metrikleri
source: content/G4-manifolds/07-tensors-lie-derivative/03-tlie-metrics.md
source_hash: "1c7a3911"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzayındaki [[inner-product|iç çarpım]], uzunlukları ve açıları ölçer. Riemann metriği, bir manifoldun her teğet uzayına bir iç çarpım yerleştirir ve bunun noktayla pürüzsüz biçimde değişmesini ister.

::: definition def:tlie-riemannian-metric (Riemann metriği)
Bir pürüzsüz $M$ manifoldu üzerinde **Riemann metriği** (Riemannian metric), her noktada pozitif tanımlı olan pürüzsüz simetrik kovaryant $2$-tensör alanı $g$'dir: her $p \in M$ ve $T_pM$ içindeki her $v \ne 0$ için $g_p(v, v) > 0$.
:::

::: lean def:tlie-riemannian-metric
:::

::: definition def:tlie-riemannian-manifold (Riemann manifoldu)
Bir pürüzsüz $M$ manifoldundan ve $M$ üzerindeki bir $g$ Riemann metriğinden oluşan $(M, g)$ ikilisine **Riemann manifoldu** (Riemannian manifold) denir.
:::

::: lean def:tlie-riemannian-manifold
:::

$v, w \in T_pM$ için $\langle v, w \rangle_g = g_p(v, w)$ ve $\lvert v \rvert_g = \sqrt{g_p(v, v)}$ yazarız. Bir haritada şu eşitlik geçerlidir:
$$ g = \sum_{i, j} g_{ij} \, dx^i \, dx^j , \qquad g_{ij} = g\Big( \frac{\partial}{\partial x^i}, \frac{\partial}{\partial x^j} \Big) , $$ {#eq:tlie-metric-components}
Burada @eq:tlie-symmetric-product içindeki simetrik çarpımlar kullanılır. Her noktada $(g_{ij})$ matrisi simetrik ve [[positive-definite|pozitif tanımlı]]dır, elemanları da pürüzsüz fonksiyonlardır. $\mathbb{R}^n$'nin Öklid metriği $\bar{g} = (dx^1)^2 + \dots + (dx^n)^2$'dir, yani her noktadaki standart iç çarpımdır. Kutupsal koordinatlarda, @eq:tlie-polar-metric gereğince $dr^2 + r^2 \, dt^2$ olur.

## İndüklenmiş metrikler

Bu bölümdeki metriklerin çoğu $\mathbb{R}^N$'den gelir. $\mathbb{R}^N$'nin bir altmanifoldunun teğet vektörü $\mathbb{R}^N$'nin bir vektörüdür, bu yüzden standart iç çarpım onu ölçer. Genel olarak bir metrik, her daldırma boyunca geri çekilir (@def:sie-immersion).

::: proposition prop:tlie-induced-metric (İndüklenmiş metrikler) {lean="none: this library has not stated it yet"}
$F \colon M \to N$ bir daldırma ve $h$, $N$ üzerinde bir Riemann metriği olsun. O hâlde $F^*h$, $M$ üzerinde bir Riemann metriğidir. Özel olarak, gömülü bir altmanifold $M \subseteq \mathbb{R}^N$ için metrik $\iota^*\bar{g}$'dir ve $v, w \in T_pM \subseteq \mathbb{R}^N$ için $\iota^*\bar{g}(v, w) = v \cdot w$ olur. $\psi$, $M$'nin bir haritasının tersi ise bileşenleri şunlardır:
$$ g_{ij} = \frac{\partial \psi}{\partial u^i} \cdot \frac{\partial \psi}{\partial u^j} . $$ {#eq:tlie-induced-components}
:::

::: proof
@eq:tlie-pullback-tensor gereğince $F^*h$ tensör alanı pürüzsüz ve simetriktir. $T_pM$ içinde $v \ne 0$ için $dF_p$ birebir olduğundan $dF_p(v) \ne 0$ olur, dolayısıyla $(F^*h)_p(v, v) = h(dF_p v, dF_p v) > 0$ olur. $\iota$ içerme dönüşümü için $d\iota_p$, $v \in T_pM$ vektörünü $\mathbb{R}^N$'nin bir vektörü olarak kendisine gönderir (@prop:sie-tangent-subspace). Haritada $\partial/\partial u^i$ vektörü, $D\psi$'nin $\partial\psi/\partial u^i$ sütununa gider. Bu da @eq:tlie-induced-components eşitliğini verir.
:::

Altmanifoldun $\iota^*\bar{g}$ metriğine **indüklenmiş metrik** (induced metric) denir. $S^n$ küresinin $\mathbb{R}^{n + 1}$'den indüklenen metriğine **yuvarlak metrik** (round metric) denir. $(\theta, \varphi)$ boylam ve enlem koordinatlarında, @eq:tlie-induced-components gereğince $\cos^2\varphi \, d\theta^2 + d\varphi^2$ olur. Bu, G3'teki @eq:ffm-sphere eşitliğidir. Stereografik haritada ise basit bir biçimi vardır.

::: proposition prop:tlie-round-metric (Stereografik haritada yuvarlak metrik) {lean="none: this library has not stated it yet"}
@eq:smf-stereographic içindeki $\varphi_N$ stereografik haritasında, $(u, v)$ koordinatlarıyla, $S^2$'nin yuvarlak metriği şudur:
$$ g = \frac{4 \, (du^2 + dv^2)}{(1 + u^2 + v^2)^2} . $$ {#eq:tlie-round-metric}
:::

::: proof
$D = 1 + u^2 + v^2$ olsun. Haritanın tersi şudur:
$$ \psi(u, v) = \Big( \frac{2u}{D}, \ \frac{2v}{D}, \ 1 - \frac{2}{D} \Big) . $$
Bu nokta $S^2$ üzerindedir ve $1 - z = 2/D$ olduğundan $\varphi_N(\psi(u, v)) = (u, v)$ olur. Kısmi türevleri şunlardır:
$$ \frac{\partial\psi}{\partial u} = \frac{1}{D^2} \big( 2D - 4u^2, \ -4uv, \ 4u \big) , \qquad \frac{\partial\psi}{\partial v} = \frac{1}{D^2} \big( -4uv, \ 2D - 4v^2, \ 4v \big) . $$
O hâlde $D^4 g_{11} = (2D - 4u^2)^2 + 16u^2v^2 + 16u^2 = 4D^2 - 16u^2 D + 16u^2(u^2 + v^2 + 1) = 4D^2$ bulunur. Aynı biçimde $D^4 g_{22} = 4D^2$ olur ve şu eşitlik geçerlidir:
$$ D^4 g_{12} = -4uv(2D - 4u^2) - 4uv(2D - 4v^2) + 16uv = -16uvD + 16uv(u^2 + v^2 + 1) = 0 . $$
Böylece @eq:tlie-induced-components gereğince $g_{11} = g_{22} = 4/D^2$ ve $g_{12} = 0$ bulunur.
:::

@eq:tlie-round-metric içindeki matris birim matrisin bir katıdır, bu yüzden harita açıları korur: @prop:ffm-stereographic-conformal içindeki konform dönüşümdür. Uzunlukları korumaz. $(u, v)$ noktasındaki, Öklid uzunluğu $\ell$ olan bir vektörün küredeki uzunluğu $2\ell/D$'dir. $0$ yakınında küre, düzlemin iki katı kadar ölçer. $0$'dan uzakta ise çok daha az ölçer. @fig:tlie-round-metric içindeki resim bu etkiyi çemberler üzerinde gösterir: $S^2$ üzerindeki aynı yarıçaplı çemberler, düzlemde merkezleri $0$'dan uzaklaştıkça büyüyen çemberlere dönüşür.

::: figure fig:tlie-round-metric {fig=g4-tlie-round-metric width=1.0}
Stereografik haritada yuvarlak metrik. (a) $S^2$ üzerinde, küre üzerinde ölçülen yarıçapı $0.3$ olan, merkezleri bir meridyen üzerinde ve $-90°$, $-55°$, $-20°$, $15°$ ve $50°$ enlemlerinde bulunan beş çember. (b) Bunların $\varphi_N$ altındaki görüntüleri. Görüntüler çemberdir. Küçük çemberlerde yarıçap $0.3 \, D/2$ değerine yakındır ve burada $D = 1 + u^2 + v^2$ değeri merkezin görüntüsünde alınır. Yarıçaplar, orijinde yaklaşık $0.15$'ten $50°$ enleminde yaklaşık $1.56$'ya büyür. Oysa orada $0.3 \, D/2$ yalnızca $1.28$'dir.
:::

Simidin karşılaştıracağımız iki metriği vardır. $a > b > 0$ yarıçaplı dönel simit (@eq:smf-torus), $\mathbb{R}^3$'ten $(u, v)$ açılarında şu metriği alır:
$$ g_{\mathrm{rev}} = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2 $$ {#eq:tlie-torus-metric}
Bu, @exr:tlie-torus-metric alıştırmasında gösterilir. İki birim çemberin $S^1 \times S^1 \subseteq \mathbb{R}^4$ çarpımı, $(u, v) \mapsto (\cos u, \sin u, \cos v, \sin v)$ dönüşümünün görüntüsüdür. Kısmi türevleri ortonormaldir, bu yüzden indüklenmiş metriği şudur:
$$ g_{\mathrm{flat}} = du^2 + dv^2 . $$ {#eq:tlie-flat-torus}
İkisi de aynı manifold olan $T^2$ simidi üzerindeki metriklerdir ve aynı açı haritalarını kullanır. $g_{\mathrm{flat}}$ ile açılarla parametrelendirme, her küçük açık kareyi hiçbir uzunluğu değiştirmeden $T^2$'nin bir açık kümesine gönderir. Düz simit, karşılıklı kenarları yapıştırılmış karedir; @ex:egr-flat-torus içindeki soyut yüzeydir. $g_{\mathrm{rev}}$ ile $v = \text{sabit}$ çemberlerinin uzunluğu $2\pi(a + b\cos v)$'dir ve $v$ ile değişir. @fig:tlie-opening içindeki (b) ve (c) panelleri farkı gösterir. @exr:tlie-tori-not-isometric ise hiçbir dönüşümün bir metriği ötekine çeviremeyeceğini ispatlar.

## Her manifoldun bir metriği vardır

Bir vektör uzayındaki iç çarpımlar bir dışbükey koni oluşturur. $g_1$ ve $g_2$ iç çarpım ve $s, t \ge 0$ ikisi birden $0$ olmayan sayılar ise, $v \ne 0$ için $s g_1(v, v) + t g_2(v, v) > 0$ olduğundan $s g_1 + t g_2$ de bir iç çarpımdır. Birimin ayrışımı, yerel metriklerin böyle toplamlarını alır.

::: theorem thm:tlie-metric-exists (Riemann metriklerinin varlığı) {lean="none: this library has Riemannian metrics and smooth partitions of unity, but not this result"}
Her pürüzsüz $M$ manifoldunun bir Riemann metriği vardır.
:::

::: proof
$(U_\alpha, \varphi_\alpha)$, $M$'nin bir atlasının haritaları olsun. Bir harita, görüntüsü üzerine bir difeomorfizma olduğundan, @prop:tlie-induced-metric gereğince Öklid metriğinin geri çekmesi $g_\alpha = \varphi_\alpha^* \bar{g}$, $U_\alpha$ üzerinde bir Riemann metriğidir. @thm:pou-partition-exists gereğince, $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$ olan pürüzsüz bir birimin ayrışımı $(\psi_\alpha)$ vardır. Şunu tanımlayın:
$$ g = \sum_\alpha \psi_\alpha \, g_\alpha , $$ {#eq:tlie-glued-metric}
burada $\psi_\alpha g_\alpha$, $U_\alpha$ dışında $0$ anlamına gelir. Her terim, $M$ üzerinde pürüzsüz simetrik bir $2$-tensör alanıdır: $U_\alpha$ üzerinde pürüzsüzdür ve $M \setminus \operatorname{supp}\psi_\alpha$ açık kümesi üzerinde $0$'dır. Destekler yerel sonludur, bu yüzden her noktanın yakınında yalnızca sonlu sayıda terim $0$ değildir ve $g$ pürüzsüz ve simetriktir. $p$ noktasında her $\psi_\alpha(p) g_\alpha(v, v)$ terimi en az $0$'dır. $\psi_\alpha(p)$ değerlerinin toplamı $1$ olduğundan en az bir $\psi_\alpha(p)$ pozitiftir. $v \ne 0$ için bu terim pozitiftir, dolayısıyla $g_p(v, v) > 0$ olur.
:::

Bu, Bölüm 6'daki @eq:vbd-bundle-metric demet metriğidir; $E = TM$ demeti ve haritaların aşikârlaştırmaları için yazılmıştır. @fig:tlie-metric-glue içindeki resim yapıyı $S^1$ üzerinde, iki haritayla gösterir. Teoremdeki metrik pek çok seçime bağlıdır ve bir manifoldun çok sayıda metriği vardır. G8'deki Riemann geometrisi, $(M, g)$'nin hangi özelliklerinin $g$'ye bağlı olduğunu inceler.

::: figure fig:tlie-metric-glue {fig=g4-tlie-metric-glue width=1.0}
$S^1$ üzerinde, $\theta$ açısında iki haritadan yapıştırılmış bir metrik. (a) $\psi_1 + \psi_2 = 1$ olan bir birimin ayrışımı; kuzey kutbu $\theta = \pi/2$ yakınında $\psi_1 = 0$, güney kutbu $\theta = -\pi/2$ yakınında $\psi_2 = 0$. (b) Kuzey ve güney kutbundan alınan stereografik haritaların metrikleri, $g_1 = d\theta^2/(1 - \sin\theta)^2$ ve $g_2 = d\theta^2/(1 + \sin\theta)^2$; her biri bir kutup dışında tanımlıdır. Şekil ayrıca yapıştırılmış metriği de gösterir: $g = (\psi_1 / (1 - \sin\theta)^2 + \psi_2 / (1 + \sin\theta)^2) \, d\theta^2$. Bu metrik $S^1$'in tamamında pürüzsüz ve pozitiftir.
:::

## Uzunluklar ve uzaklıklar

::: definition def:tlie-length (Bir eğrinin uzunluğu)
$(M, g)$ bir Riemann manifoldu ve $\gamma \colon [a, b] \to M$ parçalı pürüzsüz olsun. Eğrinin uzunluğu şudur:
$$ L_g(\gamma) = \int_a^b \lvert \gamma'(t) \rvert_g \, dt , $$ {#eq:tlie-length}
yani $\gamma$'nın pürüzsüz olduğu bir bölüntünün aralıkları üzerindeki integrallerin toplamı.
:::

::: lean def:tlie-length
:::

Bir haritada $\lvert \gamma'(t) \rvert_g = \big( \sum_{i, j} g_{ij}(\gamma(t)) \, (\gamma^i)'(t) \, (\gamma^j)'(t) \big)^{1/2}$ olur. Parametre değişimi, değişken değiştirme kuralı gereğince uzunluğu değiştirmez, çünkü hız $\lvert \phi'(s) \rvert$ ile çarpılır. $\mathbb{R}^N$'nin bir altmanifoldunun indüklenmiş metriği için $\lvert \gamma'(t) \rvert_g$, $\gamma'(t)$'nin Öklid uzunluğudur. Dolayısıyla $L_g(\gamma)$, $\gamma$'nın $\mathbb{R}^N$ içindeki bir eğri olarak [[arc-length|yay uzunluğu]]dur. G3'teki bir yüzeyde ise @def:ffm-length uzunluğudur. Stereografik haritada, $0$ merkezli $\rho$ yarıçaplı çember $t \mapsto (\rho\cos t, \rho\sin t)$ olarak dolaşılırsa, düzlemde hızı $\rho$ olur. @eq:tlie-round-metric metriği için hızı $2\rho/(1 + \rho^2)$ olur. Dolayısıyla $S^2$ üzerindeki uzunluğu $4\pi\rho/(1 + \rho^2)$'dir. Bu bir enlem çemberidir ve birim çember, uzunluğu $2\pi$ olan ekvatordur.

Genel olarak integralin kapalı bir biçimi yoktur ve onu Simpson kuralıyla hesaplarız.

::: algorithm alg:tlie-length (Bir haritada bir eğrinin uzunluğu)
Girdi: bir haritada bir metriğin $\mathbf{x}$'in fonksiyonları olarak $g_{ij}$ bileşenleri; haritada, hızı $\mathbf{c}'$ olan pürüzsüz bir $\mathbf{c} \colon [a, b] \to \mathbb{R}^n$ eğrisi; çift sayıda $m$ aralık.

1. $h = (b - a)/m$ olsun ve $k = 0, \dots, m$ için $t_k = a + kh$ olsun.
2. $G = (g_{ij})$ matrisiyle $s_k = \big( \mathbf{c}'(t_k)^{\mathsf T} \, G(\mathbf{c}(t_k)) \, \mathbf{c}'(t_k) \big)^{1/2}$ hızlarını hesaplayın.
3. $\frac{h}{3} \big( s_0 + 4s_1 + 2s_2 + 4s_3 + \dots + 2s_{m - 2} + 4s_{m - 1} + s_m \big)$ değerini döndürün.

Çıktı: $L_g(\mathbf{c})$ için bir yaklaşık değer. Hız $[a, b]$ üzerinde pürüzsüzse hata $O(h^4)$'tür.
:::

```go file=examples/G4/metric/metric.go region=length
// Metric is a Riemannian metric on an open set of R^n, given by its matrix of components g_ij(x) at the point x.
type Metric func(x []float64) [][]float64

// Curve is a smooth curve in a chart: it returns the point c(t) and the velocity c'(t).
type Curve func(t float64) (x, v []float64)

// Speed returns |v|_g = sqrt(g_ij(x) v^i v^j), the length of the vector v at x for the metric g.
func Speed(g Metric, x, v []float64) float64 {
    G := g(x)
    s := 0.0
    for i := range v {
        for j := range v {
            s += G[i][j] * v[i] * v[j]
        }
    }
    return math.Sqrt(s)
}

// Length returns the length of the curve c on [a, b] for the metric g, by Simpson's rule with n subintervals
// (n is rounded up to an even number).
func Length(g Metric, c Curve, a, b float64, n int) float64 {
    if n%2 == 1 {
        n++
    }
    h := (b - a) / float64(n)
    s := 0.0
    for k := 0; k <= n; k++ {
        x, v := c(a + float64(k)*h)
        w := 2.0
        if k == 0 || k == n {
            w = 1
        } else if k%2 == 1 {
            w = 4
        }
        s += w * Speed(g, x, v)
    }
    return s * h / 3
}

// ImageLength returns the length of the polygon through the points psi(c(t_k)) for n + 1 equally spaced times on
// [a, b], an approximation of the length of the image of c under a map psi into R^N.
func ImageLength(psi func(x []float64) []float64, c Curve, a, b float64, n int) float64 {
    h := (b - a) / float64(n)
    x0, _ := c(a)
    p := psi(x0)
    s := 0.0
    for k := 1; k <= n; k++ {
        x, _ := c(a + float64(k)*h)
        q := psi(x)
        d := 0.0
        for i := range q {
            d += (q[i] - p[i]) * (q[i] - p[i])
        }
        s += math.Sqrt(d)
        p = q
    }
    return s
}
```

Testler, stereografik haritadaki enlem çemberlerini $4\pi\rho/(1 + \rho^2)$ ile, dönel simidin $u = \text{sabit}$ ve $v = \text{sabit}$ çemberlerini de $2\pi b$ ve $2\pi(a + b\cos v)$ ile karşılaştırarak kontrol eder. Kapalı biçimi olmayan bir eğri için metrikle bulunan uzunluğu, eğrinin $\mathbb{R}^3$ içindeki görüntüsünün uzunluğuyla karşılaştırırlar; bu ikincisi ince bir çokgenin uzunluğu olarak hesaplanır. @prop:tlie-induced-metric önermesinin öngördüğü gibi, ikisi $10^{-9}$ doğrulukla uyuşur.

$p$'den $q$'ya en kısa yol, bu iki noktanın uzaklığını ölçer.

::: definition def:tlie-riemannian-distance (Riemann uzaklığı)
$(M, g)$ bağlantılı bir Riemann manifoldu olsun. $p, q \in M$ noktalarının **Riemann uzaklığı** (Riemannian distance) şudur:
$$ d_g(p, q) = \inf \{ L_g(\gamma) : \gamma \text{ parçalı pürüzsüz bir eğri, başlangıcı } p \text{, bitişi } q \} . $$ {#eq:tlie-distance}
:::

::: lean def:tlie-riemannian-distance
:::

$\bar{g}$ ile $\mathbb{R}^n$ üzerinde, doğru parçası en kısa eğri olduğundan $d_g(p, q) = \lVert p - q \rVert$ olur. Yuvarlak $S^2$ üzerinde uzaklık, iki nokta arasındaki $\arccos(p \cdot q)$ açısıdır; bu, bir büyük çemberin kısa yayının uzunluğudur (@exr:tlie-sphere-distance). @fig:tlie-distance içindeki resim bu yayı, aynı iki nokta arasındaki başka bir eğriyle karşılaştırır.

::: figure fig:tlie-distance {fig=g4-tlie-distance width=1.0}
Yuvarlak $S^2$ üzerinde, $45°$ enleminde, boylamları $90°$ farklı olan $p$ ve $q$ noktaları arasındaki iki eğri. (a) Enlem çemberinin yayı, uzunluğu $\pi/(2\sqrt{2}) \approx 1.1107$; $p$ ve $q$'dan geçen büyük çemberin yayı, uzunluğu $\pi/3 \approx 1.0472$. (b) Aynı eğriler stereografik haritada: büyük çember bir çember yayıdır ve enlem çemberi orijin etrafında bir yaydır. Büyük çember haritada daha uzun görünür, ama @eq:tlie-round-metric metriği ona daha az ağırlık verir.
:::

::: theorem thm:tlie-distance-metrizes (Riemann uzaklığı topolojiyi verir) {lean="none: the proof is long and is left to a later pass"}
$(M, g)$ bağlantılı bir Riemann manifoldu olsun. O hâlde $d_g$, $M$ üzerinde bir [[metric-space|metrik]]tir ve $(M, d_g)$ metrik uzayının açık kümeleri $M$'nin açık kümeleridir.
:::

::: proof
Herhangi iki $p$ ve $q$ noktası parçalı pürüzsüz bir eğriyle birleştirilebilir. $p$'nin bu yolla erişebildiği noktalar bir açık küme oluşturur, çünkü bir harita yuvarının her noktası merkezine haritadaki bir doğru parçasıyla erişir. Öbür noktalar da aynı nedenle bir açık küme oluşturur. $M$ bağlantılı olduğundan bütün noktalara erişilir ve $d_g(p, q)$ sonludur. Sabit bir eğri $d_g(p, p) = 0$ verir. Bir eğriyi ters çevirmek $d_g(p, q) = d_g(q, p)$ verir. Bir eğrinin ardından bir başkasını izlemek ise üçgen eşitsizliğini verir.

$p$ noktasını ve $\varphi(p) = 0$ olan bir $\varphi$ haritasını sabitleyin; haritanın görüntüsü, $0$ merkezli $r$ yarıçaplı $\bar{B}_r$ kapalı yuvarını içersin. $W = \varphi^{-1}(B_r)$ olsun. Haritada $(\mathbf{x}, \mathbf{v}) \mapsto \lvert \mathbf{v} \rvert_g$, kompakt $\bar{B}_r \times S^{n - 1}$ kümesinde sürekli ve pozitiftir. $c > 0$ ve $C$, bunun en küçük ve en büyük değeri olsun. Homojenlik gereğince şu eşitsizlikler geçerlidir:
$$ c \, \lVert \mathbf{v} \rVert \le \lvert \mathbf{v} \rvert_g \le C \, \lVert \mathbf{v} \rVert \qquad \text{şu kümenin her noktasında: } \bar{B}_r . $$ {#eq:tlie-compare-norms}

$\gamma$, $p$'den $q$'ya parçalı pürüzsüz bir eğri olsun. $\gamma$ eğrisi $W$ içinde kalıyorsa $L_g(\gamma)$, $\varphi \circ \gamma$ eğrisinin Öklid uzunluğunun $c$ katından büyük ya da ona eşittir. Bu uzunluk da en az $\lVert \varphi(q) \rVert$'dur. Aksi durumda $t^*$, $\gamma(t^*) \notin W$ olan ilk an olsun. $\varphi^{-1}(\bar{B}_r)$ kümesi kompakttır, dolayısıyla Hausdorff uzayı $M$ içinde kapalıdır. Küme $t < t^*$ için $\gamma(t)$'yi içerir, dolayısıyla $\gamma(t^*)$'yı da içerir ve $\lVert \varphi(\gamma(t^*)) \rVert = r$ olur. $\gamma$'nın $t^*$'a kadar olan kısmının uzunluğu en az $cr$'dir. Her iki durumda $L_g(\gamma) \ge c \min(r, \lVert \varphi(q) \rVert)$ olur; burada $q \notin W$ ise $\lVert \varphi(q) \rVert$ yerine $r$ okunur. $s \mapsto \varphi^{-1}(s\varphi(q))$ doğru parçası üstten sınırı verir. Böylece şu sınırlar bulunur:
$$ d_g(p, q) \ge c \, \min(r, \lVert \varphi(q) \rVert) , \qquad d_g(p, q) \le C \, \lVert \varphi(q) \rVert \ \text{ şu koşulda: } q \in W . $$ {#eq:tlie-distance-bounds}
$W$ içinde $q \ne p$ için $\varphi(q) \ne 0$ olur. $q \notin W$ için ise birinci sınır $cr$'dir. Dolayısıyla $d_g(p, q) > 0$ ve $d_g$ bir metriktir.

@eq:tlie-distance-bounds gereğince $d_g$ metriğinin $B_{d}(p, \varepsilon)$ yuvarı, $\varepsilon \le cr$ iken $\varphi^{-1}(B_{\varepsilon/c})$ içinde kalır. $\varepsilon \le Cr$ iken de $\varphi^{-1}(B_{\varepsilon/C})$ kümesini içerir. $U$, $M$ içinde açık ve $p \in U$ olsun. Haritayı $U$ içinde seçin. O zaman küçük $\varepsilon$ için $B_d(p, \varepsilon) \subseteq U$ olur, dolayısıyla $U$, $d_g$ için açıktır. Tersine, $q \in B_d(p, \rho)$ ve $\delta = \rho - d_g(p, q)$ olsun. $q$ noktasındaki ikinci kapsama gereğince $B_d(q, \delta)$ yuvarı $q$ çevresinde bir harita yuvarı içerir ve üçgen eşitsizliği gereğince $B_d(q, \delta) \subseteq B_d(p, \rho)$ olur. Böylece $d_g$'nin her yuvarı $M$ içinde açıktır ve $d_g$ için açık olan her küme de öyledir.
:::

@thm:tlie-metric-exists gereğince her manifoldun bir metriği vardır ve bileşenlerinin her biri açık ve bağlantılıdır. Bir bileşen üzerinde $d_g$ topolojiyi verir. Farklı bileşenlerdeki iki nokta arasına $1$ uzaklığını koyun ve $d_g$ yerine $\min(d_g, 1)$ alın. Sonuç, $M$'nin topolojisini veren bir metriktir. Böylece her pürüzsüz manifold, G1'deki @exr:metz-manifold alıştırmasının istediği gibi bir [[metrizable-space|metriklenebilir uzay]]dır. Topolojik manifoldlar için G1, aynı sonucu hiçbir metrik kullanmadan Urysohn teoreminden elde eder.

## İzometriler

::: definition def:tlie-isometry (İzometri)
$(M, g)$ ve $(N, h)$ Riemann manifoldları olsun. $F^*h = g$ olan bir $F \colon M \to N$ difeomorfizmasına **Riemann manifoldlarının izometrisi** (isometry of Riemannian manifolds) denir; yani her $p$ ve her $v, w \in T_pM$ için $\langle dF_p v, dF_p w \rangle_h = \langle v, w \rangle_g$ olur. $F^*h = g$ olan bir yerel difeomorfizma ise yerel izometridir.
:::

::: lean def:tlie-isometry
:::

İzometri eğrilerin uzunluklarını korur, çünkü $\lvert (F \circ \gamma)'(t) \rvert_h = \lvert dF(\gamma'(t)) \rvert_h = \lvert \gamma'(t) \rvert_g$ olur. $p$'den $q$'ya giden eğrileri $F(p)$'den $F(q)$'ya giden eğrilerin üzerine gönderir, dolayısıyla uzaklıkları korur: $d_h(F(p), F(q)) = d_g(p, q)$. $(M, g)$'nin kendi üzerine izometrileri, bileşke altında bir grup oluşturur.

::: example ex:tlie-sphere-isometries (Kürenin izometrileri)
$A$, $3 \times 3$ ortogonal bir matris olsun. $A$ doğrusal dönüşümü standart iç çarpımı korur, bu yüzden $S^2$'yi kendi üzerine gönderir ve kısıtlaması $F$, $S^2$'nin bir difeomorfizmasıdır. $S^2$'ye teğet vektörler üzerinde diferansiyeli $A$'nın kendisidir. Böylece $\langle dF v, dF w \rangle = Av \cdot Aw = v \cdot w$ olur ve $F$, yuvarlak metriğin bir izometrisidir. Bir eksen etrafındaki dönmeler ve antipodal dönüşüm $\mathbf{x} \mapsto -\mathbf{x}$ örnek olarak verilebilir.
:::

::: example ex:tlie-so3-metric (Dönme grubunun metriği)
@prop:sie-orthogonal-group gereğince $\mathrm{SO}(3)$ grubu, matrislerin $\mathbb{R}^{3 \times 3} = \mathbb{R}^9$ uzayının gömülü bir altmanifoldudur. $\mathbb{R}^9$'un standart iç çarpımı $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$'dir ve $\mathrm{SO}(3)$ indüklenmiş metriğini alır. Bir $R$ dönmesi için $A \mapsto RA$ ve $A \mapsto AR$ dönüşümleri, bu çarpımı koruyan, $\mathbb{R}^9$'un doğrusal dönüşümleridir: $\operatorname{tr}((RA)^{\mathsf T} RB) = \operatorname{tr}(A^{\mathsf T} R^{\mathsf T} R B) = \operatorname{tr}(A^{\mathsf T} B)$; $AR$ için de izin döngüsel kuralı gereğince aynı sonuç çıkar. Bu dönüşümler $\mathrm{SO}(3)$'ü kendi üzerine gönderir, bu yüzden izometridirler. Bu özelliği olan metriğe iki yanlı değişmez denir. Bölüm 12, Lie grupları üzerindeki iki yanlı değişmez metrikleri kullanır.
:::

::: check chk:tlie-metrics
1. $g = du^2 + 2 \, du \, dv + dv^2$, $\mathbb{R}^2$ üzerinde bir Riemann metriği midir? Peki $du^2 + du \, dv + dv^2$ öyle midir?
2. @eq:tlie-induced-components kullanarak, $f(x, y) = x^2 + y^2$ fonksiyonunun grafiği üzerinde, $(x, y)$ haritasında indüklenen metriği bulun.
3. Stereografik haritada, $(0, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçası yuvarlak metrik için ne kadar uzundur? Bu, $S^2$ üzerinde hangi eğridir?
:::
