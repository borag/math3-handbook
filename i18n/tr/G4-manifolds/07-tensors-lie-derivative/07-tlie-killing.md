---
title: Killing alanları
source: content/G4-manifolds/07-tensors-lie-derivative/07-tlie-killing.md
source_hash: "87277eb6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Riemann manifoldunun bir akış oluşturan izometrilerinin hızı bir vektör alanıdır. Bu alanlar Killing alanlarıdır. Bu kısımda düzlemdeki, yuvarlak küredeki ve @sec:tlie-metrics kısmındaki iki simitteki bütün Killing alanlarını buluruz. Alanların sayısı ve parantezleri, her metriğin simetrisini anlatır.

## Killing denklemi

::: definition def:tlie-killing (Killing alanı) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
$(M, g)$ Riemann manifoldu üzerinde $\mathcal{L}_X g = 0$ koşulunu sağlayan pürüzsüz bir vektör alanı $X$'e **Killing alanı** (Killing field) denir.
:::

@thm:tlie-invariance gereğince, $X$ ancak ve ancak akışının her $\theta_t$ dönüşümü tanım kümesinden görüntüsü üzerine bir izometri ise bir Killing alanıdır. Bir haritada @eq:tlie-lie-2-tensor, tanımı Killing denklemine çevirir. Bu denklem $X^k$ bileşenleri için doğrusal bir kısmi diferansiyel denklem sistemidir:
$$ \sum_k \Big( X^k \, \frac{\partial g_{ij}}{\partial x^k} + g_{kj} \, \frac{\partial X^k}{\partial x^i} + g_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) = 0 \qquad \text{şu değerlerin her biri için: } i, j . $$ {#eq:tlie-killing-equation}
Denklem $X$'te doğrusaldır, bu yüzden Killing alanları bir vektör uzayı oluşturur. @exr:tlie-killing-bracket alıştırması, iki Killing alanının parantezinin de bir Killing alanı olduğunu gösterir, yani Killing alanları bir Lie cebiri oluşturur.

$\bar{g} = \sum_i (dx^i)^2$ Öklid metriği için $g_{ij} = \delta_{ij}$ bileşenleri sabittir ve denklem şuna dönüşür:
$$ \frac{\partial X^j}{\partial x^i} + \frac{\partial X^i}{\partial x^j} = 0 \qquad \text{şu değerlerin her biri için: } i, j . $$ {#eq:tlie-killing-euclid}
Yani $DX$ matrisi her noktada çarpık simetriktir.

::: proposition prop:tlie-killing-plane (Öklid uzayının Killing alanları) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$U \subseteq \mathbb{R}^n$, Öklid metriği verilmiş bağlantılı bir açık küme olsun. $U$ üzerindeki Killing alanları, çarpık simetrik bir $n \times n$ $A$ matrisi ve bir $\mathbf{b} \in \mathbb{R}^n$ vektörü için $X(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ alanlarıdır. Bunlar $n(n + 1)/2$ boyutlu bir Lie cebiri oluşturur.
:::

::: proof
$X = A\mathbf{x} + \mathbf{b}$ ise $DX = A$ olur ve @eq:tlie-killing-euclid eşitliği $A + A^{\mathsf T} = 0$ der. Tersine, $X$ bir Killing alanı olsun ve $T_{ijk} = \partial_i \partial_j X^k$ olsun. Karışık kısmi türevler eşit olduğundan $T_{ijk} = T_{jik}$ olur. @eq:tlie-killing-euclid eşitliğinin $\partial_i$ türevi $T_{ijk} = -T_{ikj}$ verir. İki kuralı sırayla kullanın:
$$ T_{ijk} = -T_{ikj} = -T_{kij} = T_{kji} = T_{jki} = -T_{jik} = -T_{ijk} . $$
Böylece $T = 0$ olur ve $DX$'in her elemanının $U$ üzerindeki türevi $0$'dır. $U$ bağlantılı olduğundan $DX$, çarpık simetrik sabit bir $A$ matrisidir. O zaman $X - A\mathbf{x}$'in türevi $0$'dır, yani sabit bir $\mathbf{b}$'dir. Çarpık simetrik matrislerin boyutu $n(n - 1)/2$'dir ve $n(n - 1)/2 + n = n(n + 1)/2$ olur.
:::

$A\mathbf{x}$ alanının akışı $\mathbf{x} \mapsto e^{tA}\mathbf{x}$'tir ve $(e^{tA})^{\mathsf T} = e^{-tA}$ olduğundan $e^{tA}$ ortogonal bir matristir. $\mathbf{b}$ alanının akışı, $t\mathbf{b}$ kadar ötelemedir. Yani $\mathbb{R}^n$'nin Killing alanları, dönmelerin ve ötelemelerin hız alanlarıdır. $n = 2$ için uzayın boyutu $3$'tür ve tabanı $\partial_x$, $\partial_y$ ve $-y \, \partial_x + x \, \partial_y$ alanlarıdır.

## Yuvarlak küre

Bölüm 5'teki $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$ dönme alanı $S^2$'ye teğettir. Akışı $\mathbf{a}$ ekseni etrafındaki dönmelerden oluşur ve bunlar @ex:tlie-sphere-isometries gereğince yuvarlak metriğin izometrileridir. Dolayısıyla @thm:tlie-invariance gereğince her $V_{\mathbf{a}}$, $S^2$ üzerinde bir Killing alanıdır. @fig:tlie-killing-sphere içindeki resim $L_x$, $L_y$ ve $L_z$ alanlarını gösterir. Sonraki teorem başka Killing alanı olmadığını söyler.

::: theorem thm:tlie-killing-sphere (Yuvarlak kürenin Killing alanları) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Yuvarlak metrikli $S^2$'nin Killing alanları, $\mathbf{a} \in \mathbb{R}^3$ olmak üzere $V_{\mathbf{a}}$ alanlarıdır ve yalnızca bunlardır. Bunlar $3$ boyutlu bir Lie cebiri oluşturur ve parantez $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ ile verilir.
:::

::: proof
$X$, $S^2$ üzerinde bir Killing alanı olsun. $S^2$ kompakt olduğundan $\theta$ akışı, @thm:vff-compact-complete gereğince $\mathbb{R} \times S^2$ üzerinde tanımlıdır. @thm:tlie-invariance gereğince her $\theta_t$ bir izometridir.

$\Phi(r, \mathbf{p}) = r\mathbf{p}$ dönüşümü, $(0, \infty) \times S^2$'den $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ kümesi üzerine bir difeomorfizmadır ve tersi $\mathbf{x} \mapsto (|\mathbf{x}|, \mathbf{x}/|\mathbf{x}|)$'tir. Diferansiyeli, $\mathbf{v} \in T_{\mathbf{p}}S^2$ ve $\mathbf{v} \perp \mathbf{p}$ için $d\Phi(s, \mathbf{v}) = s\mathbf{p} + r\mathbf{v}$'dir. Bu yüzden $|s\mathbf{p} + r\mathbf{v}|^2 = s^2 + r^2|\mathbf{v}|^2$ olur; bu da şunu söyler:
$$ \Phi^* \bar{g} = dr^2 + r^2 g . $$
$\Psi_t(r, \mathbf{p}) = (r, \theta_t(\mathbf{p}))$ olsun. O zaman $\Psi_t^*(dr^2 + r^2 g) = dr^2 + r^2 \, \theta_t^* g = dr^2 + r^2 g$ olur. Dolayısıyla $r\mathbf{p}$'yi $r\theta_t(\mathbf{p})$'ye gönderen $\Phi \circ \Psi_t \circ \Phi^{-1}$ dönüşümleri, $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde $\bar{g}$'nin izometrileridir. Bunlar $\tilde{X}(r\mathbf{p}) = r X(\mathbf{p})$ alanının akışını oluşturur, yani bu alan $\bar{g}$'nin bir Killing alanıdır.

$\mathbb{R}^3 \setminus \{\mathbf{0}\}$ kümesi bağlantılıdır, bu yüzden @prop:tlie-killing-plane önermesi, çarpık simetrik bir $A$ ile $\tilde{X}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ verir. Tanımı gereğince $\tilde{X}(2\mathbf{x}) = 2\tilde{X}(\mathbf{x})$ olduğundan $2A\mathbf{x} + \mathbf{b} = 2A\mathbf{x} + 2\mathbf{b}$ ve $\mathbf{b} = \mathbf{0}$ çıkar. Çarpık simetrik her $3 \times 3$ $A$ matrisi için, tek bir $\mathbf{a}$ vektörüyle $A\mathbf{x} = \mathbf{a} \times \mathbf{x}$ olur. Böylece $S^2$ üzerinde $X(\mathbf{p}) = \tilde{X}(\mathbf{p}) = \mathbf{a} \times \mathbf{p}$ olur. $\mathbf{a} \mapsto V_{\mathbf{a}}$ dönüşümü doğrusal ve birebirdir ve parantezi @prop:vff-rotation-brackets verir.
:::

::: figure fig:tlie-killing-sphere {fig=g4-tlie-killing-sphere width=1.0}
Yuvarlak kürenin $L_x$, $L_y$ ve $L_z$ Killing alanları. Her biri küreyi bir eksen etrafında döndürür ve eksenin küreyi kestiği iki noktada $0$'dır. $S^2$'nin her Killing alanı bu üç alanın doğrusal bileşimidir.
:::

@thm:tlie-killing-sphere içindeki Lie cebiri, Bölüm 12'de incelenen $\mathrm{SO}(3)$ dönme grubunun Lie cebiridir. Bir yüzeyin olabilecek en fazla simetrisi kürededir: @exr:tlie-killing alıştırması, bağlantılı bir $n$-manifoldun Killing alanlarının en çok $n(n + 1)/2$ boyutlu bir uzay oluşturduğunu gösterir; bu sayı, $\mathbb{R}^n$ için bulunan boyuttur. $n = 2$ için bu sınır $3$'tür.

## İki simit

@sec:tlie-metrics kısmındaki simit üzerindeki iki metriğin Killing cebirlerinin boyutları farklıdır. @fig:tlie-killing-torus içindeki resim bunların Killing alanlarını gösterir.

::: example ex:tlie-killing-tori (İki simidin Killing alanları)
$u$ ve $v$, $T^2$ simidi üzerindeki açı koordinatları olsun.

1. $g = du^2 + dv^2$ ile düz simitte Killing alanları, $c_1$ ve $c_2$ sabitleri için $c_1 \, \partial_u + c_2 \, \partial_v$ alanlarıdır. Bunlar $2$ boyutlu bir uzay oluşturur.
2. $g = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2$ ve $a > b > 0$ ile dönel simitte Killing alanları $c \, \partial_u$ alanlarıdır. Bunlar $1$ boyutlu bir uzay oluşturur.
:::

::: proof
1. $\partial_u$ ve $\partial_v$ alanlarının bileşenleri sabittir, $g$'nin bileşenleri de öyledir. @eq:tlie-killing-equation gereğince bunlar Killing alanlarıdır. Tersine, bir $X$ Killing alanının $(u, v)$ koordinatlarındaki bileşenleri, her değişkende $2\pi$ periyotlu, $\mathbb{R}^2$ üzerinde pürüzsüz fonksiyonlardır. Bunlar $\mathbb{R}^2$ üzerinde @eq:tlie-killing-euclid denklemini sağlar, dolayısıyla @prop:tlie-killing-plane gereğince $X = A\mathbf{x} + \mathbf{b}$ olur. Periyot, $i = 1, 2$ için $A(2\pi\mathbf{e}_i) = \mathbf{0}$ verir, yani $A = 0$.
2. $g$'nin bileşenleri $u$'ya bağlı değildir, bu yüzden @eq:tlie-killing-equation gereğince $\partial_u$ bir Killing alanıdır. Tersine, $X$ bir Killing alanı olsun. Akışı, $\mathbb{R}^3$ içindeki yüzeyin izometrilerinden oluşur. Theorema Egregium (@thm:egr-theorema-egregium) gereğince bunlar $K = \cos v/(b(a + b\cos v))$ Gauss eğriliğini korur. Yani $XK = 0$. Türev $dK/dv = -a\sin v/(b(a + b\cos v)^2)$'dir, dolayısıyla $XK = X^v \, dK/dv$ olur ve $\sin v \ne 0$ olan yerlerde $X^v = 0$'dır. Süreklilikten her yerde $X^v = 0$ olur ve $X = f \, \partial_u$ bulunur. Şimdi @eq:tlie-killing-equation, $(i, j) = (u, u)$ için $2(a + b\cos v)^2 \, \partial_u f = 0$, $(i, j) = (u, v)$ için $(a + b\cos v)^2 \, \partial_v f = 0$ verir. Yani $f$ sabittir.
:::

::: figure fig:tlie-killing-torus {fig=g4-tlie-killing-torus width=1.0}
İki simit üzerindeki Killing alanları. (a) Karşılıklı kenarları yapıştırılmış bir kare olarak çizilen düz simit: $\partial_u$ ve $\partial_v$ sabit alanları Killing alanlarıdır. (b) Dönel simit: $\partial_u$ alanı simidi ekseni etrafında döndürür ve sabit bir çarpan farkıyla tek Killing alanıdır.
:::

Düz simidin akışları her noktayı iki bağımsız yönde hareket ettirir. Dönel simidin akışları onu yalnızca ekseni etrafında döndürür ve her $v = \text{sabit}$ çemberini korur. Bu, eğrilikle uyumludur: $K$, iç çember $v = \pi$ üzerinde negatif, dış çember $v = 0$ üzerinde pozitiftir. Kürenin ve iki simidin Killing cebirlerinin $3$, $2$ ve $1$ boyutları izometriler altında değişmez. Bu, simit üzerindeki iki metriğin izometrik olmadığının ikinci bir ispatını verir; @exr:tlie-tori-not-isometric alıştırması bunu eğrilikle ispatlar.

::: check chk:tlie-killing
1. $\partial_x$, $x \, \partial_x$, $-y \, \partial_x + x \, \partial_y$ ve $y \, \partial_x + x \, \partial_y$ alanlarından hangileri $\mathbb{R}^2$ üzerinde $dx^2 + dy^2$'nin Killing alanlarıdır?
2. Yuvarlak $S^2$'nin hangi Killing alanları $(0, 0, 1)$ kuzey kutbunda $0$ olur?
3. $\mathbb{R}^4$'ün Killing alanları uzayının boyutu kaçtır?
:::
