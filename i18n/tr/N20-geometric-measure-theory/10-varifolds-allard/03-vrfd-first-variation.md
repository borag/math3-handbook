---
title: Birinci varyasyon
source: content/N20-geometric-measure-theory/10-varifolds-allard/03-vrfd-first-variation.md
source_hash: "5cc4b45e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiçbir küçük hareket bir sabun zarının alanını küçültmüyorsa zar durgundur. Bunu test etmek için uzayı bir vektör alanıyla hareket ettirir ve alanın türevini alırız. @fig:vrfd-variation bir eğriyi ve küçük bir hareket altındaki görüntüsünü gösterir.

$X \in C_c^1(U; \mathbb{R}^n)$ bir vektör alanı olsun. *$X$'in $S$ düzlemi boyunca diverjansı* şudur:
$$ \operatorname{div}_S X(x) = \operatorname{tr}(P_S \, DX(x)) = \sum_{i=1}^m \tau_i \cdot DX(x) \tau_i , $$ {#eq:vrfd-divergence}
burada $\tau_1, \dots, \tau_m$, $S$'nin bir ortonormal tabanıdır. $m = n$ için bu, bilinen diverjanstır.

::: figure fig:vrfd-variation {fig=n20-vrfd-variation width=0.95}
(a) Bir yay ve $\varphi_t = \mathrm{id} + tX$ altındaki görüntüsü; $tX$ alanı oklarla çizilmiştir. (b) Bir çemberin $\vec H$ vektörü merkeze doğru yönelir. Dışarı doğru yönelen bir alan çemberi uzatır. (c) Bir doğru parçası için birinci varyasyon yalnızca iki ucu, dış birim vektörlerle birlikte görür.
:::

::: theorem thm:vrfd-first-variation (Kütlenin türevi) {lean="none: Mathlib has no varifolds"}
$V$, $U$ içinde $m$ boyutlu bir varifold olsun, $X \in C_c^1(U; \mathbb{R}^n)$ olsun ve $K \subset U$, $X$'in desteğini içeren kompakt bir küme olsun. Küçük $|t|$ için $\varphi_t(x) = x + tX(x)$ dönüşümü, $U$'dan kendisi üzerine, $\varphi_t(K) = K$ koşulunu sağlayan bir difeomorfizmadır ve
$$ \frac{d}{dt} \Big|_{t = 0} \lVert (\varphi_t)_\# V \rVert(K) = \int \operatorname{div}_S X(x) \, dV(x, S) . $$ {#eq:vrfd-first-variation}
:::

::: proof
*Dönüşümler.* $X$'i $0$ ile $\mathbb{R}^n$'ye genişletin. Bu genişleme $C^1$ sınıfındandır ve bir $L$ Lipschitz sabiti vardır. $|t| L < 1$ olsun. O zaman $|\varphi_t(x) - \varphi_t(y)| \ge (1 - |t|L) |x - y|$ olur, dolayısıyla $\varphi_t$ birebirdir ve türevi tersinirdir. $\mathbb{R}^n$'nin görüntüsü, ters fonksiyon teoremi gereğince açıktır. Görüntü kapalıdır, çünkü $|x| \to \infty$ iken $|\varphi_t(x)| \to \infty$ olur. Dolayısıyla $\varphi_t$, $\mathbb{R}^n$'nin bir difeomorfizmasıdır. $X$'in desteğinin dışında özdeşliktir, bu yüzden desteği kendisi üzerine götürür. Dolayısıyla $K$'yi $K$ üzerine ve $U$'yu $U$ üzerine götürür.

*Jacobi determinantı.* $\tau_1, \dots, \tau_m$, $S$'nin bir ortonormal tabanı olsun. O zaman $D\varphi_t \tau_i = \tau_i + t \, DX \tau_i$ olur ve
$$ J_S \varphi_t(x)^2 = \det \big( \delta_{ij} + t (\tau_i \cdot DX \tau_j + \tau_j \cdot DX \tau_i) + t^2 \, DX\tau_i \cdot DX\tau_j \big) = 1 + 2t \operatorname{div}_S X(x) + t^2 R , $$
burada $|R|$'nin, $|t| \le 1$ için, yalnızca $n$'ye ve $\sup |DX|$'e bağlı bir sınırı vardır. Dolayısıyla küçük $|t|$ için $J_S \varphi_t(x) = 1 + t \operatorname{div}_S X(x) + t^2 R'$ olur; burada bütün $x$ ve $S$ için $|R'| \le C$ sağlanır.

*Kütle.* @eq:vrfd-image ve $\varphi_t^{-1}(K) = K$ gereğince $\lVert (\varphi_t)_\# V \rVert(K) = \int_{K \times \mathbf{G}(n, m)} J_S \varphi_t(x) \, dV$ olur. Bu, en çok $C t^2 \lVert V \rVert(K)$ kadar bir hata farkıyla $\lVert V \rVert(K) + t \int \operatorname{div}_S X \, dV$ değerine eşittir.
:::

$o(t)$ terimi $C^1$ normunda olmak üzere, başka $\varphi_t = \mathrm{id} + tX + o(t)$ hareketleri de aynı türevi verir. Dolayısıyla $X$'in akışı da bu türevi verir.

::: definition def:vrfd-first-variation (Birinci varyasyon) {lean="none: Mathlib has no varifolds"}
Bir $V$ varifoldu için aşağıdaki doğrusal dönüşüme **varifoldun birinci varyasyonu** (first variation of a varifold) denir:
$$ \delta V(X) = \int \operatorname{div}_S X(x) \, dV(x, S) \qquad \text{şunun için: } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:vrfd-delta}
Açık $W \subset U$ için $|\delta V|(W) = \sup \{ \delta V(X) : X \in C_c^1(W; \mathbb{R}^n), \, |X| \le 1 \}$ olsun. Her açık $W \Subset U$ için $|\delta V|(W) < \infty$ ise birinci varyasyon *yerel sınırlıdır*. $\delta V = 0$ ise $V$'ye **durağan varifold** (stationary varifold) denir.
:::

$\delta V$ yerel sınırlı ise yoğunluk yoluyla $C_c(U; \mathbb{R}^n)$ uzayına genişler ve @thm:hcov-vector-riesz onu bir vektör ölçüsüyle temsil eder. En yararlı durum, bu ölçünün ağırlığa göre bir yoğunluğunun olduğu durumdur.

::: definition def:vrfd-mean-curvature (Genelleştirilmiş ortalama eğrilik) {lean="none: Mathlib has no varifolds"}
$\vec H \colon U \to \mathbb{R}^n$, $\lVert V \rVert$ için yerel integrallenebilir olsun. Eğer
$$ \delta V(X) = - \int \vec H \cdot X \, d\lVert V \rVert \qquad \text{bütün şunlar için: } X \in C_c^1(U; \mathbb{R}^n) , $$ {#eq:vrfd-mean-curvature}
ise $\vec H$'ye $V$'nin **genelleştirilmiş ortalama eğrilik** (generalized mean curvature) vektörü denir. $\Lambda \ge 0$ olsun. $V$ varifoldunun, $\lVert V \rVert$ için hemen her yerde $|\vec H| \le \Lambda$ olan böyle bir $\vec H$'si varsa, $V$'nin *ortalama eğriliği $\Lambda$ ile sınırlıdır*.
:::

$\vec H$ vektörü, $\lVert V \rVert$'nin bir sıfır kümesi farkıyla biriciktir. Tanım, $\delta V$'nin başka bir parçası olmadığını söyler. Ortalama eğriliğin $\Lambda$ ile sınırlı olması şu eşitsizliğe denktir:
$$ |\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert \qquad \text{bütün şunlar için: } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:vrfd-bounded-curvature}
Gerçekten @eq:vrfd-bounded-curvature, açık $W$ için $|\delta V|(W) \le \Lambda \lVert V \rVert(W)$ verir. Dolayısıyla @thm:hcov-vector-riesz ile verilen ölçü $\lVert V \rVert$'ye göre mutlak süreklidir ve yoğunluğu @thm:hcov-differentiation gereğince en çok $\Lambda$'dır. İspatlarda @eq:vrfd-bounded-curvature eşitsizliğini yeğleriz. Bu eşitsizlik limitlere geçer ve $\vec H$'nin hangi yönü gösterdiğini söylemez.

## Pürüzsüz yüzeyler

Pürüzsüz bir yüzey için @eq:vrfd-mean-curvature içindeki işaret, alışılmış vektörü verir. $M \subset U$, $C^2$ sınıfından, göreli kapalı ve belki bir $\partial M$ sınırı olan bir altmanifold olsun. $\tau_1, \dots, \tau_m$, $x \in M$ yakınında $C^1$ sınıfından ve her noktada ortonormal olan teğet alanlar olsun. *Ortalama eğrilik vektörü* şudur:
$$ \vec H = \Big( \sum_{i=1}^m D_{\tau_i} \tau_i \Big)^\perp , $$ {#eq:vrfd-smooth-curvature}
burada $\perp$, $T_xM$'ye ortogonal olan kısmı gösterir. $\partial M$'nin bir noktasındaki *dış konormal* $\nu$, $M$'ye teğet, $\partial M$'ye ortogonal olan ve $M$'nin dışına doğru yönelen birim vektördür.

::: proposition prop:vrfd-smooth (Pürüzsüz bir yüzeyin birinci varyasyonu) {lean="none: Mathlib has no varifolds"}
$V = \mathbf{v}(M)$ ve $X \in C_c^1(U; \mathbb{R}^n)$ için
$$ \delta V(X) = - \int_M \vec H \cdot X \, d\mathcal{H}^m + \int_{\partial M} X \cdot \nu \, d\mathcal{H}^{m-1} . $$ {#eq:vrfd-smooth}
:::

::: proof
Her iki taraf da $X$'e göre doğrusaldır. Birimin bir ayrışımı sayesinde, $X$'in desteğinin $C^2$ sınıfından bir $g \colon G \to M$ haritasının görüntüsünde bulunduğunu varsayabiliriz; burada $G$, $\mathbb{R}^m$'de ya da $u_m \ge 0$ yarı uzayında açıktır. $M$'ye teğet ve normal kısımlarla $X = X^T + X^\perp$ yazın. Her ikisi de $M$ üzerinde $C^1$ sınıfındandır.

*Normal kısım.* $X^\perp \cdot \tau_i = 0$ eşitliğinden $\tau_i \cdot D_{\tau_i} X^\perp = - X^\perp \cdot D_{\tau_i} \tau_i$ elde ederiz. $i$ üzerinden toplam $\operatorname{div}_{T_xM} X^\perp = - X \cdot \vec H$ olur. Özel olarak $\vec H$, $\tau_i$ alanlarının seçimine bağlı değildir.

*Teğet kısım.* $g_{ij} = \partial_i g \cdot \partial_j g$ olsun, $(g^{ij})$ ters matris ve $\gamma = \sqrt{\det(g_{ij})}$ olsun. $C^1$ sınıfından ve $G$ içinde kompakt destekli $a_i$ fonksiyonlarıyla $X^T = \sum_i a_i \partial_i g$ yazın. Teğet düzlem boyunca diverjans şudur:
$$ \sum_{i, j} g^{ij} \, \partial_i X^T \cdot \partial_j g = \sum_i \partial_i a_i + \sum_k a_k \sum_{i,j} g^{ij} \, \partial_i \partial_k g \cdot \partial_j g = \sum_i \partial_i a_i + \sum_k a_k \frac{\partial_k \gamma}{\gamma} , $$
çünkü $\partial_k g_{ij} = \partial_i \partial_k g \cdot \partial_j g + \partial_j \partial_k g \cdot \partial_i g$ ve $\partial_k \log \gamma = \frac12 \sum_{i,j} g^{ij} \partial_k g_{ij}$ olur. Dolayısıyla $M$ üzerindeki integral $\int_G \sum_i \partial_i(\gamma a_i) \, du$ olur. $G$ kümesi $\mathbb{R}^m$'de açıksa bu integral $0$'dır. Yarı uzayda ise $- \int_{\{u_m = 0\}} \gamma a_m \, du'$ olur. Orada dış konormal $\nu = - (g^{mm})^{-1/2} \sum_j g^{mj} \partial_j g$ ile verilir, dolayısıyla $X \cdot \nu = - a_m (g^{mm})^{-1/2}$ olur. $\partial M$'nin alan elemanı, Cramer kuralı gereğince $\gamma \sqrt{g^{mm}} \, du'$ olur. Çarpım $- \gamma a_m \, du'$ olur.
:::

::: example ex:vrfd-circle (Bir çember ve bir doğru parçası)
*Çember.* $M$, düzlemde $0$ çevresindeki $R$ yarıçaplı çember olsun. $s$ yay uzunluğunda $\tau = (-\sin \frac{s}{R}, \cos \frac{s}{R})$ alınırsa $\tau$'nun türevi $\vec H = - \frac{x}{R^2}$ olur. Bu vektör merkeze doğru yönelir ve uzunluğu $\frac1R$'dir. Test olarak çemberin yakınında $x$ olan bir $X$ alanı alın. O zaman $\operatorname{div}_S X = 1$ olur, dolayısıyla $\delta \mathbf{v}(M)(X) = 2\pi R$ olur. @eq:vrfd-mean-curvature eşitliğinin öbür tarafı $\int_M \frac{x}{R^2} \cdot x \, d\mathcal{H}^1 = 2\pi R$ olur. Bu, aynı zamanda $2\pi R(1 + t)$ uzunluğunun türevidir. `varifolds` paketi aynı testi $2000$ köşeli bir çokgenle yapar.

*Doğru parçası.* $M$, $a$'dan $b$'ye giden, birim vektörü $\tau = \frac{b - a}{|b - a|}$ olan doğru parçası olsun. Burada $\vec H = 0$ olur; $\nu = \tau$ eşitliği $b$'de, $\nu = -\tau$ eşitliği $a$'da geçerlidir. Dolayısıyla
$$ \delta \mathbf{v}(M)(X) = X(b) \cdot \tau - X(a) \cdot \tau . $$ {#eq:vrfd-segment}
$a$ ve $b$'yi içermeyen bir $U$ açık kümesinde doğru parçası durağandır. $\mathbb{R}^2$'de durağan değildir ve genelleştirilmiş ortalama eğriliği de yoktur: $\delta \mathbf{v}(M)$'nin $a$ ve $b$'de nokta kütleleri vardır, $\lVert \mathbf{v}(M) \rVert$'nin ise hiç yoktur.
:::

::: example ex:vrfd-rays (Ağırlıklı ışınlar ve yarı düzlemler)
$u_1, \dots, u_k$, $\mathbb{R}^n$'de farklı birim vektörler olsun, $\theta_i > 0$ olsun ve $V$, $\mathbf{v}(\{ s u_i : s > 0 \}, \theta_i)$ varifoldlarının toplamı olsun. @eq:vrfd-segment gereğince $\delta V(X) = - X(0) \cdot \sum_i \theta_i u_i$ olur. Dolayısıyla $V$ ancak ve ancak şu koşul sağlanıyorsa durağandır:
$$ \sum_i \theta_i u_i = 0 . $$ {#eq:vrfd-balance}
$120°$ açılı üç ışın ve kesişen iki doğru bu özelliğe sahiptir. Ağırlıklı doğru parçalarından oluşan bir ağ, ancak ve ancak her iç düğümde @eq:vrfd-balance sağlanıyorsa uç noktalarından uzakta durağandır.

$\mathbb{R}^3$'te her ışının yerine, $u_i \perp e_3$ olmak üzere $\{ s u_i + t e_3 : s > 0, \, t \in \mathbb{R} \}$ yarı düzlemini koyun. @eq:vrfd-smooth gereğince birinci varyasyon $- \int_{\mathbb{R}} X(t e_3) \cdot \sum_i \theta_i u_i \, dt$ olur. Aralarında $120°$ açı bulunan üç yarı düzlem durağandır. Ayrıt üzerinde ne bir $\theta$ yoğunluğu ne de bir yönlendirme seçmek gerekir, çünkü ayrıt bir sıfır kümesidir.
:::

::: example ex:vrfd-zigzag-variation (Zikzakların birinci varyasyonu)
$Z_k$'nin $2k - 1$ iç köşesinin her birinde kenarlar boyunca olan iki birim vektör ortogonaldir, dolayısıyla toplamlarının uzunluğu $\sqrt2$'dir. Bu yüzden $|\delta \mathbf{v}(Z_k)|(\mathbb{R}^2) = (2k - 1) \sqrt2 + 2$ olur ve bu sınırlı değildir. @eq:vrfd-zigzag ile verilen $V$ limiti daha kötüdür. $P_{S_+}$ ve $P_{S_-}$ matrislerinin toplamı $1$, yani birim matristir. Dolayısıyla
$$ \delta V(X) = \frac{1}{\sqrt2} \int_0^1 (\partial_1 X_1 + \partial_2 X_2)(s, 0) \, ds . $$
$\partial_2 X_2$ türevi doğru parçasına enine alınır ve $|X| \le 1$ iken büyük olabilir. Dolayısıyla $\delta V$ yerel sınırlı değildir.
:::

::: pitfall pit:vrfd-perpendicular (Vektör yüzeye ortogonal midir?)
Pürüzsüz bir yüzey için $\vec H$ teğet düzleme ortogonaldir. Doğrultulabilir bir varifold için bu doğru olmayabilir. $\theta = e^{x}$ fonksiyonunu $\mathbb{R}$ doğrusu üzerinde, $m = n = 1$ ile alın. O zaman $\delta V(X) = \int X' e^x \, dx = - \int X e^x \, dx$ olur, dolayısıyla $\vec H = 1$, yani bir teğet vektördür. Genelleştirilmiş ortalama eğriliği olan *integral* varifoldlar için Brakke, $\vec H$'nin hemen her yerde yüzeye ortogonal olduğunu ispatladı [@brakke1978]. Bu sonucu kullanmıyoruz. Aşağıdaki bütün ispatlar @eq:vrfd-bounded-curvature ile yürür.
:::

::: check chk:vrfd-first-variation
1. $\operatorname{div}_S X$'i sabit bir $X = e$ alanı için ve bir $\zeta$ fonksiyonuyla $X = \zeta e$ için hesaplayın.
2. Bir doğru parçasının katlılığı sol yarısında $2$, sağ yarısında $1$'dir. Ortadaki noktada birinci varyasyonunu bulun.
3. $\mathbb{R}^3$'teki birim küre için $\vec H = -2x$ olur. Yuvarın içine doğru yönelen bir alan için $\delta V(X)$'in işareti nedir?
:::
