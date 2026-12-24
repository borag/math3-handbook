---
title: "Weyl lemması"
source: content/G6-riemann-surfaces/04-hodge-decomposition/04-hodg-weyl.md
source_hash: "6498c334"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(X)$'in bir $\xi$ elemanının değerleri yoktur, ama her $\varphi \in A^1_c(X)$ ile bir $\langle \xi, \varphi \rangle$ eşleşmesi vardır. $\varphi$ bir noktanın yakınında bir tümsek formu ise eşleşme, $\xi$'nin bu nokta yakınında ağırlıklı bir ortalamasıdır. $\xi \in \mathcal{H}(X)$ için bu ortalamaların harmonik bir diferansiyel oluşturduğunu ve bu diferansiyelin $\xi$ olduğunu gösteririz.

::: theorem thm:hodg-weyl (Weyl lemması) {lean="none: Mathlib has no lemma of Weyl that a weakly harmonic function is smooth"}
$X$ bir Riemann yüzeyi, $U \subseteq X$ açık ve $\xi \in L^2(X)$ olsun ve şunlar sağlansın:

$$ \langle \xi, df \rangle = 0 \quad \text{ve} \quad \langle \xi, \star df \rangle = 0 \qquad \text{şunların hepsi için: } f \in C^\infty_c(U) . $$ {#eq:hodg-weak}

O zaman $\xi$, $U$ üzerinde harmonik bir $\omega$ diferansiyelidir. $U = X$ ise $\| \omega \| < \infty$'dur ve $L^2(X)$ içinde $\omega = \xi$'dir.
:::

Bu, diferansiyeller için **Weyl lemması**dır (Weyl's lemma). @eq:hodg-weak denklemleri $\xi$'nin türevleri olmadan anlamlıdır. @prop:hodg-orthogonal gereğince bunlar $d \star \xi = 0$ ve $d \xi = 0$'ın zayıf biçimidir. Sonuç, $\xi$'nin pürüzsüz olduğudur.

## Bir haritada ortalamalar

$z = x + iy$, $U$'nun bir noktasında, bir $D \subseteq U$ açık kümesini $|z| < R$ diski üzerine gönderen bir harita olsun. $D$'nin noktalarını karmaşık sayılar olarak, bir ortalamanın merkezini $w = u + iv$ olarak, $dx \, dy$ alanını da $dA$ olarak yazarız. $\rho \colon \mathbb{C} \to [0, \infty)$ pürüzsüz ve radyal, yani $|z|$'nin bir fonksiyonu olsun; $|z| \ge 1$ için $\rho(z) = 0$ ve $\int \rho \, dA = 1$ olsun. $|z|^2$'nin pürüzsüz bir basamağının bir katı böyle bir fonksiyondur (@lem:pou-step). $\varepsilon > 0$ için $\rho_\varepsilon(z) = \varepsilon^{-2} \rho(z / \varepsilon)$ olsun. Bu, $|z| \ge \varepsilon$ için $0$'dır ve integrali $1$'dir.

$|w| < R - \varepsilon$ için $z \mapsto \rho_\varepsilon(z - w)$ fonksiyonunun $D$ içinde kompakt desteği vardır. Şunları koyun:

$$ P_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dx \rangle , \qquad Q_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dy \rangle . $$ {#eq:hodg-averages}

$\xi$, $D$ üzerinde pürüzsüz bir $P \, dx + Q \, dy$ formu ise $P_\varepsilon(w) = \int \rho_\varepsilon(z - w) P(z) \, dA(z)$'dir, yani $P$'nin yarıçapı $\varepsilon$ olan bir disk üzerinde $\rho_\varepsilon$ ağırlığıyla ortalamasıdır. @fig:hodg-mollify böyle ortalamaları gösterir.

::: figure fig:hodg-mollify {fig=g6-hodg-mollify width=0.95}
Bir doğru boyunca çizilmiş, radyal bir ağırlıkla alınan ortalamalar. (a) $\varepsilon = 0.5$, $0.7$ ve $1$ için $\rho_\varepsilon$ ağırlıkları. (b) Pürüzlü bir fonksiyonun (kesikli) $\varepsilon = 0.25$ (mavi) ve $0.6$ (turuncu) için ortalamaları. Bunlar pürüzsüzdür ve $\varepsilon$ ile değişir. (c) Harmonik $\operatorname{Re}(z^3 - z)$ fonksiyonunun aynı iki yarıçap için ortalamaları, ortalama değer teoremi gereğince fonksiyonun kendisi üzerinde kalır.
:::

Normlar hakkında tek bir olgu kullanırız. $\varphi_n$ ve $\varphi$, destekleri ortak bir $K \subseteq D$ kompakt kümesinde olan pürüzsüz formlar olsun ve $\varphi_n$'nin katsayıları $\varphi$'ninkilere düzgün yakınsasın. O zaman $a_n, b_n$ ve $a, b$ katsayılar olmak üzere $\| \varphi_n - \varphi \|^2$, en çok, $K$'nin haritadaki alanı çarpı $\sup (|a_n - a|^2 + |b_n - b|^2)$'dir. Demek ki normda $\varphi_n \to \varphi$'dir ve Cauchy-Schwarz gereğince $\langle \xi, \varphi_n \rangle \to \langle \xi, \varphi \rangle$ olur. Bunun iki kullanımı şunlardır:

- *Türevler.* $\rho_\varepsilon(z - w)$'nin $u$ ve $v$'ye göre fark bölümleri, sınırlı ikinci türevlerle Taylor formülü gereğince, kısmi türevlerine $z$'ye göre düzgün yakınsar. $w_0$ yakınındaki $w$ için bütün destekler $D$'nin ortak bir kompakt alt kümesindedir. Demek ki $P_\varepsilon$ ve $Q_\varepsilon$'un türevi eşleşmenin içinde alınabilir. Bu yinelenebilir, dolayısıyla bunlar pürüzsüzdür. $\partial_u \rho_\varepsilon(z - w) = - (\partial_x \rho_\varepsilon)(z - w)$ olduğundan örneğin $\partial_u P_\varepsilon(w) = - \langle \xi, (\partial_x \rho_\varepsilon)(z - w) \, dx \rangle$ olur.
- *İntegraller.* $c(w)$ sürekli olsun ve $|w| < R - \varepsilon$ içinde kompakt desteği olsun. $\int c(w) \rho_\varepsilon(z - w) \, dA(w)$'nin $w$ üzerinden Riemann toplamları $z$'ye göre düzgün yakınsar. Demek ki gerçek bir $c$ fonksiyonu eşleşmenin içine alınabilir: $\int c(w) P_\varepsilon(w) \, dA(w) = \langle \xi, \int c(w) \rho_\varepsilon(z - w) \, dA(w) \, dx \rangle$. Karmaşık bir $c$ ikinci yuvadan $\bar c$ olarak çıkar.

## İspat

::: proof
*Adım 1: $P_\varepsilon$ ve $Q_\varepsilon$ harmoniktir.* $w$'yi sabit tutun ve $C^\infty_c(D)$'nin bir fonksiyonu olan $f(z) = \rho_\varepsilon(z - w)$'yi alın. O zaman $df = f_x \, dx + f_y \, dy$ ve $\star df = - f_y \, dx + f_x \, dy$'dir. Türevler kuralı gereğince @eq:hodg-weak şuna dönüşür:
$$ 0 = \langle \xi, df \rangle = - (\partial_u P_\varepsilon + \partial_v Q_\varepsilon)(w) , \qquad 0 = \langle \xi, \star df \rangle = (\partial_v P_\varepsilon - \partial_u Q_\varepsilon)(w) . $$ {#eq:hodg-averaged-equations}
@eq:hodg-harmonic-chart gereğince $P_\varepsilon \, du + Q_\varepsilon \, dv$ formu $|w| < R - \varepsilon$ üzerinde harmonik bir diferansiyeldir. Özel olarak $P_\varepsilon$ ve $Q_\varepsilon$ harmonik fonksiyonlardır.

*Adım 2: bunlar $\varepsilon$'a bağlı değildir.* $h$, $|z| < r$ üzerinde harmonik ve $|w| < r - \delta$ olsun. $w$ merkezli kutupsal koordinatlarda $\rho_\delta$ ağırlığı çemberler üzerinde sabittir ve @thm:harm-mean-value gereğince $h$'nin her çember üzerindeki ortalaması $h(w)$'dir. Demek ki
$$ \int \rho_\delta(z - w) \, h(z) \, dA(z) = h(w) . $$ {#eq:hodg-reproduce}
$\varepsilon, \delta > 0$ ve $|w| < R - \varepsilon - \delta$ olsun. Bunu $h = P_\varepsilon$'a uygulayın ve integraller kuralını kullanın:
$$ P_\varepsilon(w) = \int \rho_\delta(z' - w) \, P_\varepsilon(z') \, dA(z') = \Big\langle \xi, \int \rho_\delta(z' - w) \, \rho_\varepsilon(z - z') \, dA(z') \; dx \Big\rangle . $$
$z' \mapsto z + w - z'$ değişken değiştirmesi, $\varepsilon$ ile $\delta$'nın yerleri değiştirildiğinde içteki integralin değişmediğini gösterir. Demek ki $P_\varepsilon(w) = P_\delta(w)$ ve aynı biçimde $Q_\varepsilon(w) = Q_\delta(w)$'dir.

$|w| < R$ için $P(w)$ ve $Q(w)$, bütün $\varepsilon < (R - |w|)/2$ için ortak değerler olsun. $r < R$ için, her $\varepsilon < (R - r)/2$ için $|w| < r$ üzerinde $P = P_\varepsilon$ ve $Q = Q_\varepsilon$'dur. Demek ki Adım 1 gereğince $\omega = P \, dx + Q \, dy$, $D$ üzerinde harmonik bir diferansiyeldir.

*Adım 3: $\xi$, $D$ üzerinde $\omega$'dır.* $\varphi = a \, dx + b \, dy$, desteği $|z| \le r < R$ içinde olan pürüzsüz bir form ve $\varepsilon < (R - r)/2$ olsun. İntegraller kuralı gereğince
$$ \int_D \omega \wedge \star \bar\varphi = \int (P_\varepsilon \bar a + Q_\varepsilon \bar b) \, dA = \langle \xi, \varphi_\varepsilon \rangle , \quad \varphi_\varepsilon(z) = \int \rho_\varepsilon(z - w) \big( a(w) \, dx + b(w) \, dy \big) \, dA(w) . $$
$\varphi_\varepsilon$'un katsayıları, $a$ ve $b$'nin yarıçapı $\varepsilon$ olan diskler üzerindeki ortalamalarıdır. $\varepsilon \to 0$ iken bunlar, düzgün sürekli olan $a$ ve $b$'ye düzgün yakınsar ve bütün destekler $|z| \le (R + r)/2$ içindedir. Demek ki $\langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$'dir. Sol taraf $\varepsilon$'a bağlı değildir, dolayısıyla $\langle \xi, \varphi \rangle = \int_D \omega \wedge \star \bar\varphi$'dir.

*Adım 4: disklerden $U$'ya.* $D$ diskleri $U$'yu örter. Adım 3 gereğince $\xi$ bunların her biri üzerinde pürüzsüzdür, dolayısıyla @lem:hodg-embed lemmasından sonraki açıklama gereğince $U$ üzerinde pürüzsüz bir $\omega$ formudur ve $\omega$ her disk üzerinde harmoniktir.

*Adım 5: norm.* $U = X$ olsun ve $\chi \colon X \to [0, 1]$ kompakt destekli pürüzsüz bir fonksiyon olsun. O zaman $\chi^2 \omega \in A^1_c(X)$ ve
$$ \| \chi \omega \|^2 = \int_X \omega \wedge \star \overline{\chi^2 \omega} = \langle \xi, \chi^2 \omega \rangle \le \| \xi \| \, \| \chi^2 \omega \| \le \| \xi \| \, \| \chi \omega \| . $$
Demek ki bütün $\chi$'ler için $\| \chi \omega \| \le \| \xi \|$'dir. @eq:hodg-norm eşitliğindeki her $\chi'$ için, $\chi'$'nün desteği üzerinde $\chi = 1$ olan bir $\chi$ vardır, dolayısıyla $\int \chi' \, \omega \wedge \star \bar\omega \le \| \chi \omega \|^2 \le \| \xi \|^2$ ve $\| \omega \| < \infty$ olur. @lem:hodg-embed gereğince $\omega$, $L^2(X)$'in, eşleşmeleri $\xi$'ninkilerle aynı olan bir elemanıdır, dolayısıyla $\xi$'dir. Bu adım yalnızca $\xi$'nin $X$ üzerinde pürüzsüz olduğunu kullanır, dolayısıyla böyle her $\xi$ için geçerlidir.
:::

Demek ki $\mathcal{H}(X)$, normu sonlu olan harmonik diferansiyellerin uzayıdır. Kompakt bir yüzey üzerinde bütün harmonik diferansiyellerin uzayıdır.

## Öteki iki parça

Pürüzsüz bir formun $E$ ve $E^\star$ üzerine izdüşümleri de pürüzsüzdür. Bunun için bir haritada, $\Delta u = u_{xx} + u_{yy}$ olmak üzere $\Delta u = \kappa$ denklemini çözeriz.

::: lemma lem:hodg-poisson (Logaritmik potansiyel) {lean="none: Mathlib has no theorem on the Laplacian of the logarithmic potential and no identity of Green in the plane"}
$\kappa \colon \mathbb{C} \to \mathbb{C}$ kompakt destekli pürüzsüz bir fonksiyon olsun. O zaman

$$ u(z) = \frac{1}{2 \pi} \int_{\mathbb{C}} \log |w| \; \kappa(z + w) \, dA(w) $$ {#eq:hodg-log-potential}

$\mathbb{C}$ üzerinde $\Delta u = \kappa$ olan pürüzsüz bir fonksiyondur.
:::

::: proof
$w = s e^{i \theta}$ kutupsal koordinatlarında $dA = s \, ds \, d\theta$'dır, dolayısıyla
$$ u(z) = \frac{1}{2 \pi} \int_0^{2 \pi} \int_0^{\infty} (s \log s) \, \kappa(z + s e^{i \theta}) \, ds \, d\theta . $$
$s \log s$ fonksiyonu, $0$'daki değeri $0$ olmak üzere $[0, \infty)$ üzerinde süreklidir ve sınırlı bir kümedeki $z$ için integrand bütün büyük $s$'ler için $0$'dır. Demek ki integralin içinde istediğimiz kadar türev alabiliriz (@lem:li-differentiate-under) ve $\Delta u$, $\kappa$'nın yerinde $\Delta \kappa$ olan aynı integraldir. $z$'yi sabit tutun ve $m(s) = \frac{1}{2 \pi} \int_0^{2 \pi} \kappa(z + s e^{i \theta}) \, d\theta$ olsun. Kutupsal koordinatlarda $\Delta = \partial_s^2 + \frac{1}{s} \partial_s + \frac{1}{s^2} \partial_\theta^2$'dir ve son terimin $\theta$ üzerinden ortalaması $0$'dır. Demek ki $\Delta \kappa$'nın çember üzerindeki ortalaması $m'' + m'/s = (s m')'/s$'dir ve
$$ \Delta u(z) = \int_0^\infty \log s \; (s m'(s))' \, ds = \Big[ s \log s \; m'(s) \Big]_0^\infty - \int_0^\infty m'(s) \, ds = 0 + m(0) = \kappa(z) . $$
Burada $m$ büyük $s$ için $0$'dır ve $m'$, $0$ yakınında sınırlıdır.
:::

::: proposition prop:hodg-smooth-parts (Pürüzsüz bir formun parçaları) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
$\xi \in L^2(X)$'in parçaları $e \in E$, $e^\star \in E^\star$ ve $h \in \mathcal{H}(X)$ olsun. $\xi$ bir $U$ açık kümesi üzerinde pürüzsüz bir $\omega$ formu ise $e$ ve $e^\star$, $U$ üzerinde pürüzsüzdür. Orada $de = 0$, $d \star e^\star = 0$, $d \star e = d \star \omega$ ve $d e^\star = d\omega$'dır.
:::

::: proof
$D \subseteq U$ bir harita diski ve $D' \subseteq D$, $\overline{D'} \subseteq D$ olan daha küçük eşmerkezli bir disk olsun. $D'$ üzerinde $\psi = 1$ olan bir $\psi \in C^\infty_c(D)$ alın ve $D$ üzerinde $d \star \omega = \kappa \, dx \wedge dy$ yazın. @lem:hodg-poisson gereğince $D$ üzerinde $\Delta u = \psi \kappa$ olan pürüzsüz bir $u$ vardır, dolayısıyla $D'$ üzerinde $d \star du = d \star \omega$'dır. $\psi \, du$ formu $A^1_c(X)$ içindedir. @thm:hodg-weyl teoremini $D'$ üzerinde $e - \psi \, du$'ya uygularız. $f \in C^\infty_c(D')$ olsun. $e^\star$ ve $h$, $df$'ye ortogonal olduğundan @eq:hodg-by-parts şunu verir:
$$ \langle e, df \rangle = \langle \xi, df \rangle = - \int \bar f \, d \star \omega = - \int \bar f \, d \star du = \langle \psi \, du, df \rangle . $$
Ayrıca $\langle e, \star df \rangle = 0$ ve $\langle \psi \, du, \star df \rangle = - \int \bar f \, d(du) = 0$'dır. Demek ki $e - \psi \, du$, $D'$ üzerinde harmonik bir diferansiyeldir ve $e$, $de = 0$ ve $d \star e = d \star du = d \star \omega$ olmak üzere $D'$ üzerinde pürüzsüzdür.

Yıldız $\xi$'yi, $E$ içindeki parçası $\star e^\star$ olan $\star \xi$'ye gönderir. Demek ki $\star e^\star$, $U$ üzerinde pürüzsüzdür ve $d \star e^\star = 0$ ve $d \star \star e^\star = d \star \star \omega$, yani $d e^\star = d\omega$'dır.
:::

::: check chk:hodg-weyl
1. @eq:hodg-weak denklemlerinden yalnızca birincisi sağlanıyorsa Adım 1'de $P_\varepsilon$ ve $Q_\varepsilon$'a ne olur?
2. Adım 2, $\rho$'nun radyal olduğunu nerede kullanır?
3. @lem:hodg-poisson lemmasını bir noktada kontrol edin: $\kappa$ yalnızca $|z|$'ye bağlı olsun. $u(0)$'ı $s$ üzerinden bir integralle ifade edin. $\kappa \ge 0$'ın desteği $|z| < 1$ içindeyse ve $\kappa$ özdeş olarak $0$ değilse $u(0)$'ın işareti nedir?
:::
