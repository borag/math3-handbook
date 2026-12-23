---
title: "Üstel dönüşüm"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/03-rgeo-exp.md
source_hash: "278c0426"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $p$ noktasını sabit tutun ve $p$'den çıkan bütün jeodezikleri, her birini $1$ süresi boyunca, gönderin. Daha uzun bir başlangıç vektörü daha uzağa gider. Bu, teğet uzaydan manifolda bir dönüşüm verir.

::: definition def:rgeo-exp (Üstel dönüşüm)
$\mathcal{E} \subseteq TM$, $1 \in I_v$ olan bütün $v$'lerin kümesi olsun. Şu dönüşüme **Riemann üstel dönüşümü** (Riemannian exponential map) denir:
$$ \exp \colon \mathcal{E} \to M, \qquad \exp(v) = \gamma_v(1) . $$ {#eq:rgeo-exp}
$\mathcal{E}_p = \mathcal{E} \cap T_pM$ üzerine kısıtlaması $\exp_p$ ile gösterilir.
:::

@thm:rgeo-geodesic-flow gereğince $\mathcal{E}$ kümesi $TM$ içinde açıktır ve $\exp$ pürüzsüzdür. Teoremin 3\. maddesi gereğince $\exp_p(tv) = \gamma_v(t)$'dir. Demek ki $\exp_p$, $v$'den geçen ışını hız vektörü $v$ olan jeodeziğe götürür ve $\mathcal{E}_p$ yıldız biçimlidir: $v$ ile birlikte $0 \le t \le 1$ için $tv$'yi de içerir. $S^n$ üzerinde @eq:rgeo-models şunu verir:
$$ \exp_p(v) = \cos |v| \, p + \frac{\sin |v|}{|v|} \, v \qquad (v \ne 0) . $$ {#eq:rgeo-exp-sphere}
Dönüşüm, $|v| \le \pi$ diskini küreye sarar ve sınırının tamamını $-p$'ye gönderir. @fig:rgeo-exp, ışınların birbirinden uzaklaştığı ve büküldüğü bir yüzeyi gösteriyor.

::: figure fig:rgeo-exp {fig=g8-rgeo-exp width=1.0}
$z = 1.2 \, e^{-(x^2 + y^2)}$ fonksiyonunun grafiğinin $x = -1.6$, $y = 0$ olan $p$ noktasındaki üstel dönüşüm. (a) Uzunluğu $3.2$ olan $24$ ışın ve yarıçapları $0.8$, $1.6$, $2.4$ ve $3.2$ olan çemberlerle $T_pM$ düzlemi. (b) Işınların ve çemberlerin yukarıdan görülen görüntüleri. Kesikli çember tümseği işaretler. Tümsek, yakınından geçen jeodezikleri büker ve arkasında bunların bazıları kesişir.
:::

$\varphi \colon M \to N$ bir yerel izometri ve $v \in \mathcal{E}_p$ ise $\varphi \circ \gamma_v$, hız vektörü $d\varphi_p v$ olan jeodeziktir. Dolayısıyla
$$ \varphi(\exp_p v) = \exp_{\varphi(p)}(d\varphi_p v) . $$ {#eq:rgeo-exp-isometry}

## Sıfır vektörlerinin yakınında

::: proposition prop:rgeo-exp-local (Sıfırdaki türev)
1. $\exp_p$'nin $0$'daki türevi, $T_pM$'nin birim dönüşümüdür. Dolayısıyla $\exp_p$, $0$ çevresindeki bir yuvarı $p$ çevresindeki bir açık küme üzerine difeomorf olarak götürür.
2. $\pi \colon TM \to M$ izdüşüm olmak üzere $F(v) = (\pi(v), \exp v)$ ile verilen $F \colon \mathcal{E} \to M \times M$ dönüşümünün her sıfır vektöründe tersinir bir türevi vardır.
:::

::: proof
$T_pM$ vektör uzayı, $0$'da kendisinin teğet uzayıdır. $\exp_p$'nin $v$ yönündeki türevi, $\frac{d}{dt} \exp_p(tv)$'nin $t = 0$'daki değeridir ve bu, $\gamma_v'(0) = v$'dir. 1\. maddenin gerisini ters fonksiyon teoremi verir.

2 için, $TM$'nin @thm:rgeo-geodesic-flow ispatındaki $(x, y)$ koordinatlarını kullanın. Bir sıfır vektöründe $\exp(x, y)$'nin, $\exp(x, 0) = x$ olduğundan $x$'e göre türevi $1$, 1\. madde gereğince $y$'ye göre türevi $1$'dir. Demek ki $dF$'nin matrisinin blokları birinci satırda $1, 0$, ikinci satırda $1, 1$'dir. Determinantı $1$'dir.
:::

$\exp_p$, $B_r(0) \subset T_pM$ açık yuvarından $U$ üzerine bir difeomorfizma ve $U$ açık ise $U = \exp_p(B_r(0))$ kümesi $p$ çevresinde $r$ yarıçaplı bir normal yuvardır. 1\. madde her noktanın çevresinde bir normal yuvar verir. Daha fazlasına ihtiyacımız var: $p$'nin yakınındaki bütün noktalar için işe yarayan tek bir yarıçapa.

::: lemma lem:rgeo-uniformly-normal (Düzgün normal komşuluklar)
Bir $p \in M$ noktasının her komşuluğu, $p \in W$ olan ve bir $\varepsilon > 0$ için şu özelliği taşıyan bir $W$ açık kümesi içerir. Her $q \in W$ için $\exp_q(B_\varepsilon(0))$ kümesi, $q$ çevresinde $\varepsilon$ yarıçaplı bir normal yuvardır ve $W$'yi içerir. $\exp_q(v) = q'$ olan $v \in B_\varepsilon(0) \subset T_qM$ vektörü, $(q, q') \in W \times W$'ye pürüzsüz olarak bağlıdır.
:::

::: proof
@prop:rgeo-exp-local gereğince $F$ dönüşümü, $T_pM$'nin sıfır vektörünü içeren bir $\mathcal{V} \subseteq \mathcal{E}$ açık kümesinden $(p, p)$ çevresindeki bir açık küme üzerine bir difeomorfizmadır. $p$'nin yakınında metrik, koordinatların karesi ile bir sabitin çarpımı tarafından alttan sınırlanır. Dolayısıyla küçük bir $U' \ni p$ açık kümesi ve küçük bir $\varepsilon > 0$ için $\mathcal{V}' = \{v \in TM : \pi(v) \in U', |v| < \varepsilon\}$ kümesi $\mathcal{V}$'nin içindedir. $F(\mathcal{V}')$ kümesi açıktır ve $(p, p)$'yi içerir. Dolayısıyla istediğimiz kadar küçük bir $W \ni p$ açık kümesi için $W \times W$'yi içerir.

$q \in W$ olsun. $B_\varepsilon(0) \subset T_qM$ üzerinde $F = (q, \exp_q)$'dur. Dolayısıyla $\exp_q$ orada birebirdir. $dF$ tersinir olduğundan $\exp_q$'nun türevi de birebirdir, demek ki bir izomorfizmadır. Dolayısıyla $\exp_q$, $B_\varepsilon(0)$'dan bir açık küme üzerine bir difeomorfizmadır. $q' \in W$ için $(q, q')$ noktası $F(\mathcal{V}')$ içindedir, dolayısıyla bir $v \in B_\varepsilon(0)$ için $q' = \exp_q(v)$'dir. Bu $v$, $F^{-1}(q, q')$'dür ve $F^{-1}$, $F(\mathcal{V}')$ üzerinde pürüzsüzdür.
:::

## Normal koordinatlar

$T_pM$'nin bir $e_1, \dots, e_n$ ortonormal tabanını ve $p$ çevresinde bir $U$ normal yuvarını seçin. $\exp_p(x^i e_i) \in U$ noktasının $p$'deki **normal koordinatlar**ı (normal coordinates) $(x^1, \dots, x^n)$ sayılarıdır. Başka bir taban, ortogonal bir matris farkıyla aynı koordinatları verir.

::: proposition prop:rgeo-normal-coordinates (Normal koordinatlarda metrik)
$p$'deki normal koordinatlarda şunlar geçerlidir.

1. $p$'den geçen jeodezikler, $U$ içinde kaldıkları sürece, $t \mapsto (tv^1, \dots, tv^n)$ doğrularıdır.
2. $g_{ij}(0) = \delta_{ij}$, $\ \Gamma^k_{ij}(0) = 0$ ve $\ \partial_k g_{ij}(0) = 0$'dır.
:::

::: proof
Birinci madde $\gamma_v(t) = \exp_p(tv)$ demektir. @prop:rgeo-exp-local gereğince $p$ noktasında $\partial_i = e_i$'dir, dolayısıyla $g_{ij}(0) = \delta_{ij}$'dir. $x = tv$ doğrusunu @eq:rgeo-geodesic denkleminde yerine koyun. $\ddot{x} = 0$ olduğundan bu, $\Gamma^k_{ij}(tv) v^i v^j = 0$ verir. $t = 0$'da bu, her $v \in \mathbb{R}^n$ için geçerlidir. Katsayılar $i$ ve $j$'ye göre simetriktir, dolayısıyla bütün $\Gamma^k_{ij}(0)$'lar $0$'dır. Son olarak koneksiyon metriktir, dolayısıyla $\partial_k g_{ij} = \Gamma^l_{ki} g_{lj} + \Gamma^l_{kj} g_{il}$'dir ve bu, $0$'da $0$'dır.
:::

Demek ki $g_{ij}(x) = \delta_{ij} + O(|x|^2)$'dir. Her metrik ikinci mertebeye kadar Öklid metriğine benzer. Genel olarak hiçbir koordinat ikinci türevleri yok etmez: Bölüm 4'ün gösterdiği gibi bunlar eğriliği içerir. Tek bir noktadaki tensör hesapları normal koordinatlarda kısalır, çünkü orada $\nabla$ düz türevdir.

Birim küre üzerinde metrik, $r = |x|$ olmak üzere, $dr^2 + \sin^2 r \, d\theta^2$'dir. $r$ uzaklığındaki bir birim vektörün koordinatlardaki uzunluğu radyal yönde $1$, ona dik yönde $r/\sin r$'dir. @fig:rgeo-normal bunu gösteriyor.

::: figure fig:rgeo-normal {fig=g8-rgeo-normal width=1.0}
Birim kürenin $p$ noktasındaki normal koordinatlar. (a) Küre üzerinde $x^1, x^2 = -1.2, -0.8, \dots, 1.2$ ızgara çizgileri. (b) Düzlemde aynı ızgara ve dokuz noktada metriğin $0.25$ ölçeğiyle çizilmiş birim vektörleri. Bunlar $p$'de bir çember oluşturur. $1.2$ uzaklığında yarı eksenleri $1$ ve $1.29$ olan bir elips oluştururlar.
:::

## İzometriler rijittir

::: theorem thm:rgeo-isometry-rigidity (İzometrilerin rijitliği)
$M$ bağlantılı olsun ve $\varphi, \psi \colon M \to N$ yerel izometriler olsun. Bir $p$ noktasında $\varphi(p) = \psi(p)$ ve $d\varphi_p = d\psi_p$ ise $\varphi = \psi$'dir.
:::

::: proof
$A$, $\varphi(q) = \psi(q)$ ve $d\varphi_q = d\psi_q$ olan bütün $q \in M$ noktalarının kümesi olsun. $p$'yi içerir ve $\varphi$, $\psi$ ile türevleri sürekli olduğundan kapalıdır. $q \in A$ olsun ve $U$, $q$ çevresinde bir normal yuvar olsun. @eq:rgeo-exp-isometry gereğince iki dönüşüm $U$'nun her $\exp_q v$ noktasında uyuşur. Dolayısıyla türevleri de $U$ üzerinde uyuşur ve $U \subseteq A$'dır. Demek ki $A$ açıktır. $M$ bağlantılı olduğundan $A = M$'dir.
:::

Demek ki bağlantılı bir $n$-manifoldun bir izometrisi, tek bir nokta ile tek bir ortogonal matristen bilinir. Sıradaki sonuç bir izometrinin sabit noktalarını betimler. Gömülü bir $S \subseteq M$ altmanifoldunu alalım. $M$'nin, $\gamma(0) \in S$ ve $\gamma'(0) \in T_{\gamma(0)}S$ olan her jeodeziği küçük $|t|$ için $S$ içinde kalıyorsa $S$'ye **tamamen jeodezik altmanifold** (totally geodesic submanifold) denir.

O zaman $S$'nin, indüklenmiş metrikle, jeodezikleri $M$'nin jeodezikleridir. Gerçekten de $\gamma$, $M$'nin küçük $|t|$ için $S$ içinde kalan böyle bir jeodeziği olsun. @prop:lcc-submanifold gereğince $S$ içindeki $D_t \gamma'$ türevi, $0$'ın teğet bileşenidir. Dolayısıyla $\gamma$, $S$'nin bir jeodeziğidir ve teklik gereğince bu başlangıcı olan biricik jeodeziktir.

::: proposition prop:rgeo-fixed-set (Bir izometrinin sabit noktaları)
$\varphi$, $M$'nin bir izometrisi olsun ve $F$, sabit noktalarının kümesinin bir bağlantılı bileşeni olsun. O zaman $F$ kapalı bir gömülü altmanifolddur, tamamen jeodeziktir ve $p \in F$ için $T_pF = \{v \in T_pM : d\varphi_p v = v\}$'dir.
:::

::: proof
$p$ bir sabit nokta, $V = \{v \in T_pM : d\varphi_p v = v\}$ olsun ve $U = \exp_p(B_r(0))$ bir normal yuvar olsun. $|v| < r$ için $\varphi(\exp_p v) = \exp_p(d\varphi_p v)$ ve $|d\varphi_p v| = |v| < r$'dir. $\exp_p$, $B_r(0)$ üzerinde birebir olduğundan $\exp_p v$ noktası ancak ve ancak $v \in V$ ise sabittir. Demek ki normal koordinatlarda $U$ içindeki sabit noktalar, $V$ doğrusal alt uzayının bir parçasını oluşturur.

Dolayısıyla sabit noktaların kümesi, her $p$ noktasının yakınında, $p$'deki teğet uzayı $V$ olan gömülü bir altmanifolddur. Bileşenleri onun içinde açıktır ve boyut her bileşen üzerinde sabittir. Demek ki her $F$ bileşeni gömülü bir altmanifolddur. Bütün sabit noktaların kümesinde kapalıdır, bu küme de $M$ içinde kapalıdır. $v \in T_pF = V$ ise $\varphi \circ \gamma_v$ ile $\gamma_v$'nin başlangıcı aynıdır ve bunlar eşittir. Demek ki $\gamma_v$ sabit noktalardan oluşur ve $I_v$'deki bütün zamanlar için $F$ bileşeninde kalır.
:::

Farklı bileşenlerin boyutları farklı olabilir ve $F$ bir nokta olabilir. @exr:rgeo-point-symmetry alıştırmasında bileşenler, $\mathbb{CP}^n$ içinde bir nokta ve bir $\mathbb{CP}^{n-1}$'dir.

Örneğin $\mathbb{R}^{n+1}$'in $k + 1$ boyutlu bir doğrusal alt uzayı, $S^n$'yi tamamen jeodezik bir $S^k$'de keser. Bu, alt uzay üzerinde $1$ ve tümleyeni üzerinde $-1$ olan yansımanın sabit noktalarının kümesidir.

::: check chk:rgeo-exp
1. $S^2$ üzerinde $\exp_p$'nin türevi, $|v| \le \pi$ için, nerede tersinir değildir?
2. $\varphi$, bağlantılı bir $M$'nin $\varphi(p) = p$ ve $d\varphi_p = -1$ olan bir izometrisi olsun. $\varphi \circ \varphi = 1$ olduğunu gösterin.
3. $S^2$'nin ekvatordan farklı bir enlem çemberi, bir izometrinin sabit noktalarının bir bileşeni olabilir mi?
:::
