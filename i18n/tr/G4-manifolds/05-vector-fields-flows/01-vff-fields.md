---
title: Manifoldlar üzerinde vektör alanları
source: content/G4-manifolds/05-vector-fields-flows/01-vff-fields.md
source_hash: "e323de33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'de $\mathbb{R}^n$ içindeki açık bir $U$ kümesi üzerinde bir vektör alanı, bir $U \to \mathbb{R}^n$ dönüşümüdür (@def:vector-field): $\mathbf{p}$ noktasına $\mathbf{F}(\mathbf{p})$ vektörünü bağlarız. Bir manifoldda $p$ noktasındaki vektör $T_pM$ teğet uzayında olmalıdır ve bu uzaylar noktadan noktaya değişir. @def:tgt-tangent-bundle içindeki $TM$ teğet demeti bunları tek bir manifoldda toplar, bu yüzden bir alan $TM$ içine giden bir dönüşümdür.

::: definition def:vff-vector-field (Vektör alanı)
$M$, $\pi \colon TM \to M$ teğet demetine sahip pürüzsüz bir manifold olsun. $\pi \circ X = \mathrm{id}_M$ olan bir $X \colon M \to TM$ dönüşümüne $M$ üzerinde bir vektör alanı, kısaca **manifold üzerinde vektör alanı** (vector field on a manifold) denir. Yani $X$, her $p$ noktasına bir $X_p \in T_pM$ teğet vektörü atar. $X$, $M$ ile $TM$ manifoldları arasında pürüzsüz bir dönüşüm olduğunda bu alana pürüzsüz vektör alanı (smooth vector field) denir. $M$ üzerindeki pürüzsüz vektör alanları bir $\mathfrak{X}(M)$ vektör uzayı oluşturur.
:::

::: lean def:vff-vector-field
:::

Toplam ve katlar her noktada alınır: $(X + Y)_p = X_p + Y_p$ ve $(cX)_p = c X_p$. Pürüzsüz bir fonksiyonla da çarpabiliriz: $(fX)_p = f(p) X_p$. $X_p = 0$ olan bir nokta $X$'in bir sıfırıdır. Sıfırı olmayan bir alana hiçbir yerde sıfır olmayan alan denir.

Bir $(U, (x^i))$ haritasında, $p \in U$ olan her $X_p$ vektörünün @eq:tgt-components gereğince bileşenleri vardır:
$$ X_p = \sum_{i=1}^n X^i(p) \, \frac{\partial}{\partial x^i}\Big|_p , \qquad X^i(p) = X_p(x^i) . $$ {#eq:vff-components}
$X^i \colon U \to \mathbb{R}$ fonksiyonları, $X$'in bu haritadaki bileşen fonksiyonlarıdır. $TM$ üzerindeki @eq:tgt-natural-chart doğal haritasında $X$'in yerel temsilcisi $\mathbf{x} \mapsto (\mathbf{x}, X^1, \dots, X^n)$ olur ve bileşenler $\mathbf{x}$'in fonksiyonları olarak yazılır. Bu yüzden $X$ ancak ve ancak bir atlasın her haritasında bileşen fonksiyonları pürüzsüz ise pürüzsüzdür. $\mathbb{R}^n$ içinde birim haritayla donatılmış açık bir kümede pürüzsüz bir vektör alanı, N2'nin pürüzsüz vektör alanıdır.

## İlk örnekler

::: example ex:vff-coordinate-fields (Koordinat alanları)
$(U, (x^i))$, $M$'nin pürüzsüz bir haritası olsun. $U$ açık kümesi bir manifolddur ve $p \mapsto \partial/\partial x^i|_p$, $U$ üzerinde, $j = 1, \dots, n$ için bileşenleri $X^j = \delta^j_i$ olan pürüzsüz bir vektör alanıdır. Bu, $\partial/\partial x^i$ koordinat vektör alanıdır. @eq:vff-components gereğince $U$ üzerindeki her alan $X = \sum_i X^i \, \partial/\partial x^i$ biçimindedir. Bir koordinat alanı yalnızca $U$ üzerinde tanımlıdır ve $U$'nun dışına genişleyip genişlemediği gerçek bir sorudur. $S^2$ üzerinde $\varphi_N$ haritasının $\partial/\partial u^1$ alanı, kuzey kutbunda $0$ değerini alarak $S^2$'nin tamamında pürüzsüz bir alana genişler. Bunu @exr:vff-stereographic-coordinate alıştırması gösterir.
:::

::: example ex:vff-circle (Çemberin dönme alanı)
$S^1$ üzerinde, $p = (\cos\theta, \sin\theta)$ için $\partial_\theta|_p$, $t \mapsto (\cos(\theta + t), \sin(\theta + t))$ eğrisinin $0$ anındaki hızı olsun (@ex:tgt-circle-bundle örneğindeki gibi). Her açı haritasında bu alan, bileşeni $1$ olan $\partial/\partial\theta$ koordinat alanıdır. Yani $\partial_\theta$, $S^1$ üzerinde sıfırı olmayan pürüzsüz bir vektör alanıdır. $\mathbb{R}^2$ vektörü olarak $(x, y)$ noktasında $(-y, x)$ vektörüdür. Bu, @fig:vff-odd-sphere içindeki (a) panelinin alanıdır.
:::

$\mathbb{R}^N$ içindeki manifoldlar üzerindeki birçok alan, $\mathbb{R}^N$ üzerindeki alanlardan gelir. $M \subseteq \mathbb{R}^N$ gömülü bir altmanifold olsun (@def:sie-embedded-submanifold). @prop:sie-tangent-subspace gereğince her $T_pM$, $T_p\mathbb{R}^N = \mathbb{R}^N$ uzayının bir alt uzayıdır. Bu alt uzay, $M$ içinde $p$'den geçen eğrilerin hızlarının uzayıdır.

::: proposition prop:vff-restriction (Çevreleyen uzayın bir alanını kısıtlamak) {lean="none: this library has not stated it yet"}
$M \subseteq \mathbb{R}^N$ gömülü bir altmanifold olsun ve $V \colon W \to \mathbb{R}^N$, $M$'yi içeren açık bir $W$ kümesi üzerinde, her $p \in M$ için $V(p) \in T_pM$ olan pürüzsüz bir vektör alanı olsun. O zaman $p \mapsto V(p)$, $M$ üzerinde pürüzsüz bir vektör alanıdır.
:::

::: proof
$\varphi$, $M$'nin bir haritası ve $\psi = \varphi^{-1} \colon U' \to M \subseteq \mathbb{R}^N$ onun tersi olsun. O zaman $\psi$, $\mathbb{R}^N$ içine pürüzsüzdür ve $d\psi$, $\partial/\partial u^i$'yi $D\psi$'nin $\partial\psi/\partial u^i$ sütununa gönderir. Bu sütunlar $T_{\psi(\mathbf{u})}M$ uzayının bir tabanıdır, bu yüzden $D\psi(\mathbf{u})$'nun rankı $n$'dir. $V(\psi(\mathbf{u}))$ vektörü bu teğet uzayındadır, dolayısıyla tek bir $\mathbf{c}(\mathbf{u}) \in \mathbb{R}^n$ için $V(\psi(\mathbf{u})) = D\psi(\mathbf{u}) \, \mathbf{c}(\mathbf{u})$ olur, bu vektör şudur:
$$ \mathbf{c}(\mathbf{u}) = \big( D\psi^{\mathsf T} D\psi \big)^{-1} D\psi^{\mathsf T} \, V(\psi(\mathbf{u})) . $$
$D\psi$'nin rankı $n$ olduğundan $D\psi^{\mathsf T} D\psi$ matrisi tersinirdir. Bu yüzden $\mathbf{c}$ pürüzsüzdür ve bileşenleri alanın $\varphi$ haritasındaki bileşen fonksiyonlarıdır.
:::

::: example ex:vff-sphere-rotation (Kürenin dönme alanı)
$\mathbb{R}^3$ üzerinde $Z(x, y, z) = (-y, x, 0)$ olsun. $p \in S^2$ için $p \cdot Z(p) = -xy + yx = 0$ olur, yani $Z(p)$, $T_pS^2 = p^\perp$ içindedir. @prop:vff-restriction gereğince $Z$, $S^2$ üzerinde pürüzsüz bir vektör alanıdır. Bu, @fig:vff-opening içindeki (a) panelinin alanıdır. Uzunluğu $\sqrt{x^2 + y^2}$'dir, bu yüzden tek sıfırları $(0, 0, \pm 1)$ kutuplarıdır. Aynı biçimde $X(x, y, z) = (0, -z, y)$ ve $Y(x, y, z) = (z, 0, -x)$, küreyi $x$ ekseni ve $y$ ekseni çevresinde döndüren, $S^2$ üzerindeki alanlardır.
:::

::: example ex:vff-torus-fields (Simit üzerinde sabit alanlar)
$T^2$, @ex:smf-torus içindeki açı haritalarıyla birlikte @eq:smf-torus dönel simiti olsun. İki açı haritası, her açıda $2\pi$'nin bir katı kadar bir ötelemeyle birbirinden ayrılır ve bu ötelemenin Jacobi matrisi birim matristir. Bu yüzden $a$ ve $b$ sabitleri için $a \, \partial/\partial u + b \, \partial/\partial v$ alanı her açı haritasında aynıdır ve $T^2$ üzerinde pürüzsüz bir vektör alanıdır. $(a, b) \ne (0, 0)$ ise sıfırı yoktur. @fig:vff-opening içindeki (b) paneli $a = 1$, $b = \frac12$ durumunu gösterir. $\mathbb{R}^3$ vektörü olarak bu alan $a \, \mathbf{x}_u + b \, \mathbf{x}_v$'dir.
:::

## Boyutu tek sayı olan küreler üzerinde hiçbir yerde sıfır olmayan alanlar

Çemberde ve simitte sıfırı olmayan alanlar vardır. Boyutu tek sayı olan her küre de böyledir.

::: proposition prop:vff-odd-spheres (Boyutu tek sayı olan küreler) {lean="none: this library has not stated it yet"}
$S^{2n - 1} \subseteq \mathbb{R}^{2n}$ üzerinde
$$ X(x_1, x_2, \dots, x_{2n - 1}, x_{2n}) = (-x_2, x_1, \dots, -x_{2n}, x_{2n - 1}) $$ {#eq:vff-odd-field}
alanı pürüzsüz bir vektör alanıdır ve her noktada $\lVert X(p) \rVert = 1$ olur. Özellikle sıfırı yoktur.
:::

::: proof
$X$ dönüşümü $\mathbb{R}^{2n}$ üzerinde doğrusaldır, bu yüzden pürüzsüzdür. $p \in S^{2n - 1}$ noktasında $p \cdot X(p)$ içindeki terimler ikişer ikişer birbirini götürür: $-x_1 x_2 + x_2 x_1 = 0$ ve böyle devam eder. Böylece $X(p) \in p^\perp = T_pS^{2n - 1}$ olur ve @prop:vff-restriction uygulanır. $X(p)$'nin uzunluğu $p$'nin uzunluğudur, yani $1$'dir.
:::

$z_k = x_{2k - 1} + i x_{2k}$ ile @eq:vff-odd-field alanı, $\mathbb{C}^n$ üzerinde $i$ ile çarpmadır. $n = 1$ için bu, çemberin dönme alanıdır. $n = 2$ için bu, $S^3$ üzerindeki $(-x_2, x_1, -x_4, x_3)$ alanıdır ve ona Hopf alanı diyoruz. Eğrileri, @prop:sie-hopf-map içindeki Hopf dönüşümünün lifleri olan $t \mapsto e^{it} z$ çemberleridir. @fig:vff-odd-sphere bunları $S^3$'ün stereografik görünümünde çizer. Orada bu çemberler birbirine geçmiş çemberler olur.

::: figure fig:vff-odd-sphere {fig=g4-vff-odd-sphere width=1.0}
(a) $S^1$'in dönme alanı, @eq:vff-odd-field içindeki $n = 1$ durumu. (b) $S^3$ üzerindeki Hopf alanı, $n = 2$ durumu, $(0, 0, 0, 1)$ noktasından $\mathbb{R}^3$ içine yapılan stereografik izdüşümden sonra. Oklar $t \mapsto e^{it}z$ biçimindeki beş çember boyunca uzanır. Bu çemberlerin herhangi ikisi birbirine geçmiştir.
:::

Boyutu çift olan küreler üzerinde bu fikir işlemez, çünkü $\mathbb{R}^{2n + 1}$ uzayının boyutu tek sayıdır, yani bu uzay karmaşık bir uzay değildir. G3, $S^2$ üzerindeki her alanın bir sıfırı olduğunu ispatladı. Bu bölümün son kısmı bu teoremi hatırlatır ve Bölüm 10 onu boyutu çift olan her küre için ispatlar.

## Türetme olarak alanlar

Bir teğet vektör, fonksiyonların türevini tek bir noktada alır. Bir alan ise bunu bütün noktalarda aynı anda yapar. $f \in C^\infty(M)$ için şu fonksiyonu tanımlayın:
$$ (Xf)(p) = X_p f . $$ {#eq:vff-xf}
Bir haritada @eq:vff-components ve $\partial/\partial x^i$'nin tanımı $Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$ verir. Burada $\hat{f} = f \circ \varphi^{-1}$ ve kısmi türevler $\varphi(p)$ noktasında hesaplanır. $S^2$ üzerinde, @ex:vff-sphere-rotation içindeki dönme alanını $f(x, y, z) = x$ fonksiyonuna uygularsak $Zf = -y$ buluruz. Ekvatorun $(\cos\theta, \sin\theta)$ noktası $(\cos(\theta + t), \sin(\theta + t))$ noktasına döndükçe, birinci koordinatının $t = 0$ anındaki türevi $-\sin\theta = -y$ olur.

::: proposition prop:vff-derivation (Alanlar türetmedir) {lean="none: this library has not stated it yet"}
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun.

1. $f \in C^\infty(M)$ için $Xf$ fonksiyonu pürüzsüzdür. $f \mapsto Xf$ dönüşümü $C^\infty(M)$ üzerinde doğrusaldır ve $X(fg) = f \, Xg + g \, Xf$ kuralına uyar.
2. Tersine, $D \colon C^\infty(M) \to C^\infty(M)$ doğrusal olsun ve $D(fg) = f \, Dg + g \, Df$ olsun. O zaman öyle tek bir pürüzsüz $X$ vektör alanı vardır ki her $f$ için $Xf = Df$ olur.
:::

::: proof
1. Bir haritada $Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$, pürüzsüz fonksiyonların çarpımlarının toplamıdır. $fg$ için kural, her noktada uygulanan @eq:tgt-leibniz kuralıdır.
2. $p \in M$ için $X_p f = (Df)(p)$ dönüşümü doğrusaldır ve $X_p(fg) = f(p) X_p g + g(p) X_p f$ koşulunu sağlar. Yani $X_p$, $p$ noktasında bir türetmedir ve $T_pM$ içinde bir vektördür. Bu $X$'i tanımlar ve her $f$ için $X_p f$ verildiğinden $X$ tektir. $X$'in pürüzsüz olduğunu görmek için bir $(U, (x^i))$ haritası ve bir $q \in U$ noktası alın. @lem:tgt-bump gereğince, desteği $U$ içinde olan ve $q$'nün bir $U_0$ komşuluğunda $1$ olan bir $\beta \in C^\infty(M)$ vardır. $\beta x^i$ fonksiyonları $0$ ile genişletilince $M$ üzerinde pürüzsüz fonksiyonlar olur. $p \in U_0$ için $\beta x^i$ fonksiyonu $p$ yakınında $x^i$ ile aynıdır, bu yüzden @prop:tgt-local gereğince $X^i(p) = X_p(x^i)$ bileşeni $X_p(\beta x^i) = D(\beta x^i)(p)$ değerine eşittir. Bu, $p$'ye göre pürüzsüzdür, dolayısıyla bileşenler $q$ yakınında pürüzsüzdür.
:::

Böylece pürüzsüz bir alanı $C^\infty(M)$ cebirinin bir türetmesi olarak ele alabiliriz ve ikisini de $X$ diye yazarız. Bu bakış @sec:vff-bracket içindeki Lie parantezini verir.

::: check chk:vff-fields
1. $(x, y, z) \mapsto (y, -x, 1)$ alanı $S^2$'ye her noktada teğet midir? $(x, y, z) \mapsto (-z, 0, x)$ alanı teğet midir?
2. @eq:smf-torus simitinin $\partial/\partial u$ alanını bir $\mathbb{R}^3$ vektörü olarak yazın ve uzunluğunu bulun.
3. @ex:vff-sphere-rotation içindeki $Z$ alanı ve $f(x, y, z) = xy$ için $Zf$'yi hesaplayın.
:::
