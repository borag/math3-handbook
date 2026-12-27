---
title: Alanın ikinci varyasyonu
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/02-scon-second-variation.md
source_hash: "a293aa0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alanı en küçük olan bir yüzey denge durumundadır: her küçük değişiklik için alanın birinci türevi $0$'dır. O zaman ikinci türev, küçük değişikliklerin alanı küçültüp küçültemeyeceğini söyler. Her iki türevi, $n \ge 2$ olmak üzere $\mathbb{R}^n$ içindeki bir hiperyüzey için hesaplıyoruz.

## Hiperyüzeyler ve eğrilikleri

Bu bölümde $\mathbb{R}^n$'nin bir *hiperyüzeyi* $M$, $C^\infty$ sınıfından ve $n - 1$ boyutlu bir altmanifold ile $M$ üzerinde $C^\infty$ sınıfından bir birim normal alan $\nu$'den oluşur. $\mathbb{R}^n$'nin kapalı bir alt kümesi olması gerekmez. $M$ üzerindeki integraller $\mathcal{H}^{n-1}$'e göredir. $M$'nin bir noktadaki $\sigma$ ve $\tau$ teğet vektörleri için şöyle tanımlayalım:

$$ A(\sigma, \tau) = D_\sigma \nu \cdot \tau . $$

Bu çift doğrusal form, $M$'nin *ikinci temel form*udur. Simetriktir, çünkü $M$'nin bir $X$ parametrelemesinde $\partial_i \nu \cdot \partial_j X = -\nu \cdot \partial_i \partial_j X$ olur. Ayrıca $D_\sigma \nu$, $M$'ye teğettir, çünkü $\lvert \nu \rvert = 1$'dir. Formun $\kappa_1, \dots, \kappa_{n-1}$ özdeğerleri asli eğriliklerdir. Şöyle yazarız:

$$ H = \kappa_1 + \dots + \kappa_{n-1}, \qquad \lvert A \rvert^2 = \kappa_1^2 + \dots + \kappa_{n-1}^2 . $$

$H$ sayısı ortalama eğriliktir ve $M$ üzerinde $H = 0$ ise $M$ *minimal*dir. Dış normalle alınan $R$ yarıçaplı bir küre için bütün $\kappa_i$'ler $1/R$'dir. $\nu$'den $-\nu$'ye geçmek $A$'nın ve $H$'nin işaretini değiştirir ama $\lvert A \rvert^2$'yi değiştirmez.

$M$ üzerinde $C^1$ sınıfından bir $f$ fonksiyonu için $\nabla f$, $f$'nin $M$ boyunca gradyanı, yani bir teğet vektör olsun. Teğet vektörlerden oluşan bir $T$ alanı için, teğet uzayın bir ortonormal tabanı $\tau_i$ ile, $\operatorname{div}_M T = \sum_i D_{\tau_i} T \cdot \tau_i$ olsun. $T$, $C^1$ sınıfındansa ve $M$ içinde kompakt desteğe sahipse şu geçerlidir:

$$ \int_M \operatorname{div}_M T = 0 . $$ {#eq:scon-divergence}

Bu, yönlendirilmiş $M$ manifoldu üzerindeki $\iota_T \operatorname{vol}_M$ formu için Stokes teoremidir (@thm:stk-stokes). $M$'nin Laplace operatörü $\Delta f = \operatorname{div}_M \nabla f$'dir. Buna göre $f$, $C^2$ sınıfından, $g$, $C^1$ sınıfındansa ve bunlardan biri kompakt desteğe sahipse $\int_M g \, \Delta f = - \int_M \nabla f \cdot \nabla g$ olur.

::: example ex:scon-cone-curvature (Bir eğri üzerindeki yüzeyin eğrilikleri)
$\gamma$, açık çeyrek düzlemde, yay uzunluğuyla parametrelenmiş ve yönü $(u', v') = (\cos\theta, \sin\theta)$ olan bir eğri olsun. @eq:scon-rotation ile verilen $M_\gamma$ hiperyüzeyi üzerinde $\nu = (\sin\theta \, \frac{x}{\lvert x \rvert}, \, -\cos\theta \, \frac{y}{\lvert y \rvert})$ birim normal alanını alıyoruz. Eğrinin yönünde $\nu$'nün türevi, birim teğet vektörün $\theta'$ katıdır. Birinci kürenin $k$ yönünde türev $\frac{\sin\theta}{u}$ ile, ikinci kürenin $k$ yönünde ise $-\frac{\cos\theta}{v}$ ile çarpar. Demek ki asli eğrilikler bunlardır ve $M_\gamma$ ancak ve ancak şu eşitlik sağlanıyorsa minimaldir:

$$ \theta' = k \Bigl( \frac{\cos\theta}{v} - \frac{\sin\theta}{u} \Bigr) . $$ {#eq:scon-profile}

Köşegen üzerinde $\theta = \pi/4$ ve $u = v = r / \sqrt2$'dir; burada $r = \lvert z \rvert$'dir. Asli eğrilikler bir kez $0$, $k$ katlılıkla $\frac1r$ ve $k$ katlılıkla $-\frac1r$'dir. Demek ki tepe noktası çıkarılmış koni minimaldir ve $n = 2k + 2$ ile şu elde edilir:

$$ \lvert A \rvert^2 = \frac{2k}{r^2} = \frac{n - 2}{r^2} . $$ {#eq:scon-cone-curvature}
:::

## Formül

$\varphi \in C_c^1(M)$ olsun. $M$'nin her $x$ noktasını normal doğru boyunca $F_t(x) = x + t \varphi(x) \nu(x)$ noktasına taşırız. Yalnızca $\operatorname{supp} \varphi$ kompakt kümesindeki noktalar hareket eder, bkz. @fig:scon-variation. $\operatorname{supp} \varphi$'yi içeren ve $M$ içinde kompakt kapanışa sahip olan bir $M' \subset M$ açık kümesi seçin. Küçük $\lvert t \rvert$ için $F_t$ dönüşümü $M'$ üzerinde birebirdir. Bu yüzden alan formülü (@thm:arco-area) $F_t(M')$'nün alanını şöyle verir:

$$ a(t) = \int_{M'} J F_t . $$

::: figure fig:scon-variation {fig=n20-scon-variation width=0.95}
(a) Bir katenoidin bir parçasının profili ve bu parçanın normal yönde küçük bir değişikliği. (b) Dar bir tümsek ve geniş bir tümsek için alandaki değişimin ikinci mertebeye kadarki kısmı, $\frac{t^2}{2} Q(\varphi)$. Her iki parabolün $t = 0$'daki eğimi $0$'dır.
:::

::: theorem thm:scon-second-variation (Birinci ve ikinci varyasyon) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$M$, $\mathbb{R}^n$'nin bir hiperyüzeyi ve $\varphi \in C_c^1(M)$ olsun. $a$ fonksiyonu $t = 0$ yakınında $C^2$ sınıfındandır ve $a'(0) = \int_M H \varphi$'dir. $M$ minimal ise şu geçerlidir:

$$ a''(0) = \int_M \lvert \nabla \varphi \rvert^2 - \lvert A \rvert^2 \varphi^2 . $$ {#eq:scon-second-variation}
:::

::: proof
$M$'nin bir noktasını ve bu noktada asli doğrultulardan oluşan bir $\tau_1, \dots, \tau_{n-1}$ ortonormal tabanını sabit tutalım. $F_t$'nin $\tau_i$ yönündeki türevi şudur:

$$ (1 + t \varphi \kappa_i) \tau_i + t \, (\nabla \varphi \cdot \tau_i) \, \nu . $$

Bu vektörlerin skaler çarpımlarının matrisi $D + t^2 b b^{\mathsf T}$'dir; burada $D$, elemanları $(1 + t \varphi \kappa_i)^2$ olan köşegen matristir ve $b_i = \nabla \varphi \cdot \tau_i$'dir. Determinantı $\det D \cdot (1 + t^2 \, b \cdot D^{-1} b)$'dir ve $b \cdot D^{-1} b = \lvert \nabla \varphi \rvert^2 + O(t)$ olur. $JF_t$ Jacobi determinantı bunun kareköküdür:

$$ JF_t = \prod_i (1 + t \varphi \kappa_i) \cdot \Bigl( 1 + \frac{t^2}{2} \lvert \nabla \varphi \rvert^2 + O(t^3) \Bigr) = 1 + t \varphi H + t^2 \Bigl( \varphi^2 \sum_{i < j} \kappa_i \kappa_j + \frac12 \lvert \nabla \varphi \rvert^2 \Bigr) + O(t^3) . $$

Determinant, $t$'ye göre bir polinomdur; katsayıları süreklidir ve $1$ sabit terimi dışında destekleri $\operatorname{supp} \varphi$ içindedir. Bu yüzden küçük $\lvert t \rvert$ için integral altında türev alabiliriz. Bu, $a'(0) = \int_M H \varphi$ verir. $2 \sum_{i<j} \kappa_i \kappa_j = H^2 - \lvert A \rvert^2$ olduğundan $a''(0) = \int_M \lvert \nabla \varphi \rvert^2 + (H^2 - \lvert A \rvert^2) \varphi^2$ elde ederiz. $H = 0$ için bu, iddianın kendisidir.
:::

@eq:scon-second-variation eşitliğinin sağ tarafına $M$'de $\varphi$ yönündeki **alanın ikinci varyasyonu** (second variation of area) denir. Bunun için $Q(\varphi)$ yazarız. Birinci terim yüzeyi bükmenin bedelidir, ikincisi ise zaten var olan eğrilikten gelen kazançtır.

::: definition def:scon-stable (Kararlı minimal hiperyüzey) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
Bir $M$ minimal hiperyüzeyi şu koşulu sağlıyorsa ona **kararlı minimal hiperyüzey** (stable minimal hypersurface) denir:

$$ \int_M \lvert A \rvert^2 \varphi^2 \le \int_M \lvert \nabla \varphi \rvert^2 \qquad \text{her fonksiyon için: } \varphi \in C_c^1(M) . $$ {#eq:scon-stability}
:::

O zaman eşitsizlik, $M$ içinde kompakt desteğe sahip her Lipschitz fonksiyonu $\varphi$ için de geçerlidir; burada $\nabla \varphi$ hemen her yerde vardır. Bunu görmek için $\varphi$'yi yerel haritalarda birimin bir ayrışımıyla yumuşatın. Yumuşatılmış fonksiyonlar düzgün yakınsar, destekleri aynı kompakt kümede kalır ve gradyanları $L^2(M)$ içinde yakınsar.

Bunu en küçük yapan kümelere uygularız. Bölüm 11, bir $E$ kümesinin bir $U$ açık kümesinde ne zaman *çevreyi en küçükleyen küme* olduğunu tanımlar (@def:mnsr-minimizer). $\operatorname{reg} E$ regüler kısmı, sınırın $U$ içindeki, yakınında sınırın $E$ bir tarafında kalacak şekilde pürüzsüz bir hiperyüzey olduğu noktalarından oluşur. Geri kalanı $\operatorname{sing} E$'dir. $E$'nin temsilcisi, sınırı $\lvert D 1_E \rvert$'nin desteği olacak şekilde seçilir.

::: proposition prop:scon-minimizer-stable (En küçük yapan kümeler kararlıdır) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, bir $U \subset \mathbb{R}^n$ açık kümesinde çevreyi en küçükleyen bir küme olsun. O zaman $\operatorname{reg} E$, $\nu_E$ dış normaliyle birlikte, ya boştur ya da kararlı bir minimal hiperyüzeydir.
:::

::: proof
$M = \operatorname{reg} E$ ve $\varphi \in C_c^1(M)$ olsun. $U \setminus \operatorname{sing} E$ kümesi @cor:mnsr-reduced-regular gereğince açıktır. Bu yüzden $M$ üzerinde $X = \varphi \nu_E$ olan bir $X \in C_c^1(U \setminus \operatorname{sing} E; \mathbb{R}^n)$ alanı vardır. Bu alanı, $\varphi \nu_E$'yi $\operatorname{supp} \varphi$ yakınında normal doğrular boyunca sabit yapıp bir kesme fonksiyonuyla çarparak elde ederiz.

Küçük $\lvert t \rvert$ için $\Phi_t(z) = z + t X(z)$ dönüşümü, $\mathbb{R}^n$'nin $C^1$ sınıfından ve $K = \operatorname{supp} X$ kompakt kümesinin dışında özdeşlik olan bir difeomorfizmasıdır. $\Phi_t(E)$ kümesi $E$'den yalnızca $K$ içinde farklıdır. $K \subset W$ olan ve $U \setminus \operatorname{sing} E$ içinde kompakt kapanışa sahip bir $W$ açık kümesi seçin. $W$ içinde $E$'nin sınırı $M \cap W$, $\Phi_t(E)$'nin sınırı ise $\Phi_t(M \cap W)$'dir. Her noktanın yakınında uygulanan @prop:fper-lipschitz gereğince $W$ içindeki çevreler bu hiperyüzeylerin alanlarıdır. Dolayısıyla

$$ P(\Phi_t(E); W) - P(E; W) = a(t) - a(0) $$

eşitliği, @thm:scon-second-variation içindeki $a$ fonksiyonuyla geçerlidir. $E$ en küçük yapan küme olduğundan sol taraf en az $0$'dır. O hâlde $a'(0) = 0$, yani $\int_M H \varphi = 0$'dır. Bu, bütün $\varphi$'ler için geçerlidir, dolayısıyla $H = 0$'dır. O zaman $a''(0) \ge 0$, @eq:scon-stability eşitsizliğidir.
:::

$\varphi$'nin desteği $\operatorname{reg} E$'nin kompakt bir alt kümesidir. Bu yüzden test fonksiyonları tekil kümenin yakınında sıfırdır ve tekil bir noktanın yakınındaki değişiklikler hakkında hiçbir şey söylenmez. Bundan sonraki her şey için bu yeterlidir.

## Koniler için kararlılık testi

Tepe noktası $0$ olan bir *koni*, bütün $\lambda > 0$ için $\lambda S = S$ olan bir $S$ kümesidir. $\Sigma$, $S^{n-1}$ birim küresinin boş olmayan, kompakt ve sınırı olmayan bir hiperyüzeyi olsun. Onun üzerindeki, tepe noktası çıkarılmış koni $M = \{ r \sigma : r > 0, \sigma \in \Sigma \}$'dır. $\nu$ normali her ışın boyunca sabittir, bu yüzden radyal yöndeki asli eğrilik $0$'dır ve $\lvert A \rvert^2$, $r^{-2}$ ile $\sigma$'nın bir fonksiyonunun çarpımıdır. Kutupsal koordinatlarda $M$'nin ölçüsü $r^{n-2} \, dr \, d\sigma$'dır.

::: proposition prop:scon-cone-stability (Sabit eğrilikli konilerin kararlılığı) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
$n \ge 3$ olsun ve $M \subset \mathbb{R}^n$, yukarıdaki gibi $\Sigma$ üzerinde, bir $c \ge 0$ sabiti için $\lvert A \rvert^2 = \frac{c}{r^2}$ olan bir minimal koni olsun. O zaman $M$ ancak ve ancak şu eşitsizlik sağlanıyorsa kararlıdır:

$$ c \le \Bigl( \frac{n - 3}{2} \Bigr)^2 . $$ {#eq:scon-hardy}
:::

::: proof
$\psi$, $\mathbb{R}$ üzerinde $C_c^1$ sınıfından bir fonksiyon ve $\varphi = r^{(3-n)/2} \, \psi(\log r)$ olsun. $r^{(3-n)/2}$ çarpanı, testin her iki tarafını ölçekleme altında değişmez yapar. $s = \log r$ ile $\varphi_r = r^{(1-n)/2} \bigl( \psi' - \frac{n-3}{2} \psi \bigr)$ ve $r^{n-2} dr = r^{n-1} ds$ olur. $\int \psi \psi' \, ds$ karma terimi $0$'dır, dolayısıyla şu elde edilir:

$$ Q(\varphi) = \mathcal{H}^{n-2}(\Sigma) \int_{\mathbb{R}} \psi'^2 + \Bigl( \frac{(n-3)^2}{4} - c \Bigr) \psi^2 \, ds . $$ {#eq:scon-radial}

*Gereklilik.* $\psi(s)$ yerine, büyük bir $L$ ile $\psi(s / L)$ koyun. $\psi'^2$'nin integrali $L^{-1} \int \psi'^2$, $\psi^2$'nin integrali ise $L \int \psi^2$ olur. $c > \frac{(n-3)^2}{4}$ ise büyük $L$ için $Q(\varphi) < 0$'dır.

*Yeterlilik.* $\varphi \in C_c^1(M)$ keyfî olsun. Her ışın üzerinde $\varphi = r^{(3-n)/2} \psi(\log r)$ yazarız; burada $\psi$, $\sigma$'ya bağlıdır. $\lvert \nabla \varphi \rvert^2 \ge \varphi_r^2$'dir. Yukarıdaki hesap her ışın üzerinde $\int \varphi_r^2 \, r^{n-2} \, dr \ge \frac{(n-3)^2}{4} \int \varphi^2 \, r^{n-4} \, dr$ verir. $\Sigma$ üzerinde integral almak, @eq:scon-hardy geçerliyse $Q(\varphi) \ge 0$ verir.
:::

::: example ex:scon-test (Kürelerin çarpımları üzerindeki koniler için test)
$S^k \times S^k$ üzerindeki koni için sabit $c = n - 2$'dir, bkz. @eq:scon-cone-curvature. Aynı sabit, $p + q = n - 2$ olmak üzere uygun yarıçaplı $S^p \times S^q$ üzerindeki koniye de aittir (@exr:scon-product-curvature). Test, $n - 2$ ile $\frac{(n-3)^2}{4}$ sayısını karşılaştırır. $n = 4$ için $2$'ye karşı $\frac14$, $n = 6$ için $4$'e karşı $\frac94$, $n = 7$ için $5$'e karşı $4$ ve $n = 8$ için $6$'ya karşı $\frac{25}{4}$ verir. Demek ki bu koniler $4 \le n \le 7$ için kararlı değildir, $n \ge 8$ için ise kararlıdır. @fig:scon-test her iki tarafı gösterir.
:::

::: figure fig:scon-test {fig=n20-scon-test width=0.85}
Kararlılık testinin iki tarafı. Noktalar, tam sayı olan $n$'ler için değerlerdir. $n - 2$ doğrusu ile $\frac{(n-3)^2}{4}$ parabolü $n = 5 + 2\sqrt2 = 7.83$'te kesişir.
:::

Bu, @prop:scon-minimizer-stable ile birlikte, $k = 1$ ve $k = 2$ için konilerin en küçük yapan kümeleri sınırlamadığını gösterir. $k = 2$ için $\varphi$ fonksiyonu geniş olmalıdır ve Kısım 12.1'deki kazancın bu kadar küçük olmasının nedeni budur.

::: check chk:scon-second-variation
1. $\mathbb{R}^3$ içinde $R$ yarıçaplı bir silindir için dış normalle $H$'yi ve $\lvert A \rvert^2$'yi bulun.
2. Bir hiperdüzlem neden kararlıdır?
3. $\mathbb{R}^6$ içindeki bir minimal koni için, $c$ bir sabit olmak üzere, $\lvert A \rvert^2 = c / r^2$'dir. Koni hangi $c$'ler için kararlıdır?
:::
