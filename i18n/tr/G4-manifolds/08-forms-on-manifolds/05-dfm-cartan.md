---
title: Cartan formülü
source: content/G4-manifolds/08-forms-on-manifolds/05-dfm-cartan.md
source_hash: "692ac84f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kürenin bir dönmesi küçük bir hücreyi aynı alana sahip bir hücreye taşır. Her noktayı meridyeni boyunca kuzey kutbuna doğru iten akış ise hücreleri sıkıştırır. @fig:dfm-cartan ikisini de gösterir. Bölüm 7 bu tür değişimleri Lie türeviyle ölçtü: bir tensör alanı, ancak ve ancak Lie türevi $0$ ise bir akış tarafından korunur (@thm:tlie-invariance). Formlar için Lie türevinin $d$ ve $i_X$ cinsinden, akış içermeyen bir formülü vardır. Bu kısım o formülü ispatlar ve resimdeki iki akışa uygular.

::: figure fig:dfm-cartan {fig=g4-dfm-cartan width=1.0}
$S^2$ üzerinde iki akış ve alan formu $\omega$. (a) $X = -y \, \partial_x + x \, \partial_y$ dönme alanı, boylamı $[-0.3, 0.2]$ ve enlemi $[0.1, 0.6]$ aralığında olan hücreyi $1.2$ açısı kadar döndürülmüş hücreye taşır. İki hücrenin alanı aynıdır ve $\mathcal{L}_X \omega = 0$. (b) $z$ yüksekliğinin gradyan alanı $Y$, her noktayı meridyeni boyunca yukarı taşır. Akışı, ekvator üzerinde boylamı $[0.4, 0.9]$ ve enlemi $[-0.25, 0.25]$ aralığında olan hücreyi $t = 1.2$ anında kuzey kutbuna doğru bir hücreye taşır. Alan küçülür: ekvator üzerindeki bir noktada çarpan $\operatorname{sech}^2 t$ olup $t = 1.2$ için $0.305$'tir ve $\mathcal{L}_Y \omega = -2z \, \omega$.
:::

## Bir formun Lie türevi

$X$, akışı $\theta$ olan $M$ üzerinde bir vektör alanı olsun. Bölüm 7, bir $A$ kovaryant tensör alanının Lie türevini $(\mathcal{L}_X A)_p = \frac{d}{dt}\big|_{t=0} (\theta_t^* A)_p$ ile tanımladı (@def:tlie-lie-derivative). Bir $k$-form $\omega$ için her $\theta_t^*\omega$, @def:dfm-pullback gereğince bir $k$-formdur. $p$ noktasındaki alterne tensörler bir alt uzay oluşturur ve bir alt uzaydaki eğrinin türevi o alt uzayda kalır. Dolayısıyla $\mathcal{L}_X \omega$ yine bir $k$-formdur. $\alpha \in \Omega^k(M)$ ve $\beta$ formları için üç kuralı vardır.

1. Bir $f$ fonksiyonu için $\mathcal{L}_X f = Xf$.
2. $\mathcal{L}_X(\alpha \wedge \beta) = \mathcal{L}_X \alpha \wedge \beta + \alpha \wedge \mathcal{L}_X \beta$.
3. $\mathcal{L}_X(d\alpha) = d(\mathcal{L}_X \alpha)$.

Kural 1, @eq:tlie-lie-function eşitliğidir. Kural 2 için, @sec:dfm-pullback kısmındaki kural 2 gereğince $\theta_t^*(\alpha \wedge \beta) = \theta_t^*\alpha \wedge \theta_t^*\beta$ olur ve kama çarpımı çift doğrusal olduğundan $t$'ye göre türev çarpım kuralını izler. Kural 3 için, @thm:dfm-pullback-d gereğince $\theta_t^*(d\alpha) = d(\theta_t^*\alpha)$ olur. Bir haritada $\theta_t^*\alpha$'nın bileşenleri $(t, x)$'e göre pürüzsüzdür. Bu yüzden $t$'ye göre $0$'daki türev, $d$'yi oluşturan $x$'e göre kısmi türevlerle yer değiştirir. Bölüm 7 kural 3'ü fonksiyonlar üzerinde ispatlamıştı: $\mathcal{L}_X(df) = d(Xf)$ (@prop:tlie-lie-d).

Bu kurallar $\mathcal{L}_X$'i bir haritada hesaplar. Kural 3 gereğince $\mathcal{L}_X(dx^i) = d(Xx^i) = dX^i$. Kural 1 ve 2 gereğince şu bulunur:
$$ \mathcal{L}_X\big( f \, dx^{i_1} \wedge \dots \wedge dx^{i_k} \big) = (Xf) \, dx^{i_1} \wedge \dots \wedge dx^{i_k} + \sum_{r=1}^k f \, dx^{i_1} \wedge \dots \wedge dX^{i_r} \wedge \dots \wedge dx^{i_k} . $$ {#eq:dfm-lie-coordinates}
Bu, @alg:dfm-d algoritmasının adım 3'üdür.

## Cartan formülü

Aynı üç kurala sahip ikinci bir operatör, $d$ ve içsel çarpımdan kurulur.

::: theorem thm:dfm-cartan (Cartan formülü)
$M$ üzerinde bir $X$ vektör alanı ve bir $\omega$ formu için,
$$ \mathcal{L}_X \omega = d(i_X \omega) + i_X(d\omega) . $$ {#eq:dfm-cartan}
:::

Bu özdeşliğe **Cartan formülü** (Cartan's formula) denir. Bir $f$ fonksiyonu üzerinde $\mathcal{L}_X f = i_X(df) = df(X) = Xf$ olur, çünkü $i_X f = 0$. Bir $1$-form $\omega$ üzerinde $(\mathcal{L}_X \omega)(Y) = Y(\omega(X)) + d\omega(X, Y)$ olur. @eq:dfm-invariant-formula ile bu, $X(\omega(Y)) - \omega([X, Y])$ olur; bu da Bölüm 7'deki @eq:tlie-lie-formula formülünün $k = 1$ hâlidir.

::: proof
$P = d \, i_X + i_X \, d$ olsun. $P$'nin $\mathcal{L}_X$'in üç kuralına sahip olduğunu gösteririz. Kural 1 yukarıdaki hesapla sağlanır. Kural 3 için $d^2 = 0$ olduğundan $P d\alpha = d \, i_X \, d\alpha = d P\alpha$ olur. Kural 2 için $\alpha$'nın derecesi $k$ olsun. @eq:dfm-interior-antiderivation ve @thm:dfm-exterior-derivative teoreminin özellik 2'si gereğince şunlar bulunur:
$$ d \, i_X(\alpha \wedge \beta) = d(i_X\alpha) \wedge \beta + (-1)^{k-1} i_X\alpha \wedge d\beta + (-1)^k d\alpha \wedge i_X\beta + \alpha \wedge d(i_X\beta) , $$
$$ i_X \, d(\alpha \wedge \beta) = i_X(d\alpha) \wedge \beta + (-1)^{k+1} d\alpha \wedge i_X\beta + (-1)^k i_X\alpha \wedge d\beta + \alpha \wedge i_X(d\beta) . $$
Toplamda ortadaki terimler ikişer ikişer birbirini götürür ve $P(\alpha \wedge \beta) = P\alpha \wedge \beta + \alpha \wedge P\beta$ olur.

$P$ ve $\mathcal{L}_X$ yereldir, çünkü $d$, $i_X$ ve $p$ yakınındaki akış, formu yalnızca $p$ yakınında görür. $p$ noktasını bir $(U, (x^i))$ haritasında sabitleyin; burada $\omega = \sum_I \omega_I \, dx^I$ olsun. @thm:dfm-exterior-derivative ispatındaki gibi, $p$ yakınında $1$ olan ve desteği $U$ içinde bulunan bir $\psi$ tümsek fonksiyonu alın. $p$ yakınında $\omega$, $\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$ global formuna eşittir; bu, aşağıdaki biçimde terimlerin toplamıdır. Global $f$ ve $g^j$ fonksiyonlarıyla $f \, dg^1 \wedge \dots \wedge dg^k$ formu için, kural 1 ile 3, $P$ ve $\mathcal{L}_X$'e aynı değeri verir:
$$ (Xf) \, dg^1 \wedge \dots \wedge dg^k + \sum_{r=1}^{k} f \, dg^1 \wedge \dots \wedge d(Xg^r) \wedge \dots \wedge dg^k . $$
Dolayısıyla $P\tilde{\omega} = \mathcal{L}_X \tilde{\omega}$ olur ve yerellik gereğince $(P\omega)_p = (\mathcal{L}_X \omega)_p$ olur. Yani $P = \mathcal{L}_X$.
:::

İspat bir örüntü gösterir. $\Omega(M)$ üzerinde yerel olan, bir çarpım kuralını izleyen ve $d$ ile yer değiştiren bir operatör, fonksiyonlar üzerindeki değerleriyle belirlenir. Formülün üç kullanımı vardır. $\mathcal{L}_X$'i akış olmadan hesaplar. $\omega$ kapalı olduğunda $\mathcal{L}_X \omega$'nın tam olduğunu gösterir. Son olarak, bu kısmın geri kalanında olduğu gibi, akışlarla ilgili soruları $d$ ile ilgili sorulara indirger. Paket, @eq:dfm-cartan eşitliğini $\mathbb{R}^4$ üzerinde $0$ ile $4$ arası derecelerde $100$ rastgele form ve rastgele polinom alanlarla kontrol eder. Orada $\mathcal{L}_X$, @eq:dfm-lie-coordinates ile bulunur; yani test iki bağımsız hesabı karşılaştırır. Aynı test kural 3'ü de doğrular.

## Dönme alan formunu korur

$X = (-y, x, 0)$, $S^2$'nin dönme alanı (@ex:vff-sphere-rotation) ve $\omega$ alan formu olsun. $\mathbb{R}^3$ üzerinde @eq:dfm-interior-covectors şunu verir:
$$ i_X \Phi = -xz \, dx - yz \, dy + (x^2 + y^2) \, dz . $$
$S^2$'nin teğet uzaylarında $x \, dx + y \, dy + z \, dz = \frac12 d(x^2 + y^2 + z^2) = 0$ olur. Dolayısıyla orada $-z(x \, dx + y \, dy) = z^2 \, dz$ olur; buradan şu çıkar:
$$ i_X \omega = (x^2 + y^2 + z^2) \, dz = dz . $$ {#eq:dfm-rotation-interior}
Sonra Cartan formülü $\mathcal{L}_X \omega = d(dz) + i_X(d\omega) = 0$ verir, çünkü bir yüzey üzerinde $d\omega = 0$. @thm:tlie-invariance gereğince dönmeler, @fig:dfm-cartan içindeki (a) panelinde olduğu gibi $\omega$'yı korur. $\mathbb{R}^3$ içinde aynısı $\Phi$ için de geçerlidir ama formülün iki terimi de katkı yapar. Birinci terim $d(i_X \Phi) = 3x \, dx \wedge dz + 3y \, dy \wedge dz$'dir. İkincisi, @eq:dfm-d-phi gereğince $i_X(d\Phi) = 3 \, i_X \mathrm{vol} = -3x \, dx \wedge dz - 3y \, dy \wedge dz$'dir. Bunlar birbirini götürür ve paketin doğruladığı gibi $\mathcal{L}_X \Phi = 0$ olur.

$z$ yüksekliğinin gradyan alanı $Y = e_3 - z \, p$ (@prop:tlie-gradient-height) farklı davranır. Değeri $\omega(Y, w) = \det(p, e_3 - zp, w) = \det(p, e_3, w) = (p \times e_3) \cdot w$ olduğundan şunlar bulunur:
$$ i_Y \omega = y \, dx - x \, dy , \qquad \mathcal{L}_Y \omega = d(y \, dx - x \, dy) = -2 \, dx \wedge dy = -2z \, \omega . $$ {#eq:dfm-gradient-lie}
Son adım için $dx \wedge dy(v, w) = e_3 \cdot (v \times w)$ olur ve teğet vektörler için $v \times w = \omega(v, w) \, p$ olur; dolayısıyla $S^2$ üzerinde $dx \wedge dy = z \, \omega$. $-2z$ oranı, akışın hücreleri sıkıştırdığı kuzey yarısında negatiftir. Ekvatordan başlayan bir noktada akış boyunca $z(t) = \tanh t$ olur. Yakınındaki alan $\exp\big( -\int_0^t 2\tanh s \, ds \big) = \operatorname{sech}^2 t$ çarpanıyla küçülür; (b) paneli de bunu gösterir.

## Hacmi koruyan akışlar

$\mathbb{R}^n$ üzerinde $\mathrm{vol} = dx^1 \wedge \dots \wedge dx^n$ olsun. Bir $X$ vektör alanı için @eq:dfm-interior-covectors şunu verir:
$$ i_X \mathrm{vol} = \sum_{i=1}^n (-1)^{i-1} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n . $$

::: proposition prop:dfm-divergence-free (Diverjans ve hacim)
$\mathbb{R}^n$'nin bir açık kümesi üzerinde bir $X$ vektör alanı için $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ olur. Dolayısıyla $X$'in akışı, ancak ve ancak $\operatorname{div} X = 0$ ise hacim formunu korur.
:::

::: proof
Cartan formülü ve $d \, \mathrm{vol} = 0$ gereğince $\mathcal{L}_X \mathrm{vol} = d(i_X \mathrm{vol})$ olur. $d\big( X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n \big)$ ifadesinde $dX^i$'nin yalnızca $\partial_i X^i \, dx^i$ terimi kalır. $dx^i$'yi yerine taşımak $i - 1$ yer değiştirmeye mal olur ve bu, $(-1)^{i-1}$ işaretini götürür. Böylece $d(i_X \mathrm{vol}) = \sum_i \partial_i X^i \, \mathrm{vol}$ olur. İkinci iddia @thm:tlie-invariance teoremidir.
:::

$\mathbb{R}^3$ üzerinde $i_X \mathrm{vol}$ akı formu $\Phi_X$'tir ve önerme, @prop:dfm-grad-curl-div önermesinin üçüncü formülüdür. $G = (yz, x^2 z, xy)$ alanı için $\operatorname{div} G = 0$ olur ve paket, @eq:dfm-lie-coordinates ile $\mathcal{L}_G \mathrm{vol} = 0$ olduğunu doğrular. Rastgele bir polinom alanı için $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ olduğunu doğrular. Diverjansı sıfır olan bir alanın akışı, bir bölgeyi aynı hacimde bir bölgeye taşır. N2, $\operatorname{div} X$'i akışın yayılma hızı olarak okudu ve önerme bu okumayı kesin kılar.

::: check chk:dfm-cartan
1. $\mathbb{R}^2$ üzerinde $X = x \, \partial_x$ için $\mathcal{L}_X(dx \wedge dy)$'yi Cartan formülüyle hesaplayın. Sonucu $\theta_t(x, y) = (e^t x, y)$ akışıyla kontrol edin.
2. $X = (x, -y, 0)$ alanının akışı $\mathbb{R}^3$'ün hacmini korur mu? Peki $(x, y, z)$ alanının akışı?
3. $\omega$ kapalı olduğunda $\mathcal{L}_X \omega$'nın tam olduğunu gösterin.
:::
