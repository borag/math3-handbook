---
title: "Eğriliği olan yüzeyler"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/06-hos-surfaces.md
source_hash: "da1c6e5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yüzey üzerindeki ölçü

$n \ge 2$ olsun. $\mathbb{R}^n$'de pürüzsüz bir *hiperyüzey*, şu özelliği taşıyan bir $S$ kümesidir: $S$'nin her noktasının öyle açık bir $W$ komşuluğu vardır ki $S \cap W$, $\mathbb{R}^n$'nin bir dönmesinden sonra, şu biçimde bir grafiktir:
$$ \{ (y, h(y)) : y \in V \} , \qquad V \subseteq \mathbb{R}^{n-1} \text{ açık bir yuvar}, \quad h \colon V \to \mathbb{R} \text{ pürüzsüz} . $$ {#eq:hos-graph}

::: definition def:hos-surface-measure (Yüzey ölçüsü) {lean="none: Mathlib has the sphere measure, but no surface measure on a graph"}
@eq:hos-graph grafiği üzerindeki $\sigma$ *yüzey ölçüsü* şudur:
$$ \sigma(E) = \int_{\{y \in V : (y, h(y)) \in E\}} \big( 1 + |\nabla h(y)|^2 \big)^{1/2} \, dy \qquad (E \text{ bir Borel kümesi}) . $$ {#eq:hos-surface-measure}
Bir $S$ hiperyüzeyi üzerindeki yüzey ölçüsü, $S$'nin, bir dönmeden sonra grafik olan her parçasında bu formülle verilen, $S$ üzerindeki Borel ölçüsüdür.
:::

$S$'nin bir parçası iki hiperdüzlem üzerinde bir grafik olabilir, dolayısıyla ikisinin de aynı ölçüyü verdiğini göstermeliyiz. $X(y) = (y, h(y))$ olsun ve $O$ bir ortogonal matris olmak üzere $\tilde X(z) = O^{\mathsf T} (z, \tilde h(z))$ aynı parçayı betimlesin. O zaman $X = \tilde X \circ \tau$'dur; burada $\tau(y)$, $O X(y)$'nin ilk $n - 1$ koordinatından oluşur. $\tau$ dönüşümü pürüzsüzdür, aynı nedenle tersi de pürüzsüzdür. Zincir kuralı $DX = (D\tilde X \circ \tau) \, D\tau$ verir. $DX^{\mathsf T} DX = 1 + \nabla h \, \nabla h^{\mathsf T}$'nin determinantı $1 + |\nabla h|^2$ olduğundan şunu elde ederiz:
$$ \big( 1 + |\nabla h(y)|^2 \big)^{1/2} = \big( 1 + |\nabla\tilde h(\tau(y))|^2 \big)^{1/2} \, |{\det D\tau(y)}| . $$
Şimdi @thm:cvar-change-of-variables teoremini kullanın. Birim küre için $\sigma$, @def:cvar-surface-measure tanımındaki ölçüdür (aşağıdaki 3. soru).

$S$ üzerinde kompakt destekli pürüzsüz bir $\psi$ fonksiyonu için $\mu = \psi\sigma$ ölçüsünün Fourier dönüşümünü inceleriz:
$$ \hat\mu(\xi) = \int_S e^{-2\pi i x \cdot \xi} \, \psi(x) \, d\sigma(x) . $$
Burada $\psi(y, h(y))$ her grafik üzerinde pürüzsüzse $\psi$ pürüzsüzdür. Düz bir parçada azalma yoktur. $S$, $x_n = 0$ hiperdüzlemiyse her $\xi_n$ için $\hat\mu(0, \dots, 0, \xi_n) = \int \psi \, d\sigma$'dır.

## Eğrilik

::: definition def:hos-curvature (Eğriliği olan yüzeyler) {lean="none: Mathlib has no curvature of surfaces"}
@eq:hos-graph grafiğinin $(y, h(y))$ noktasında $\det D^2 h(y) \ne 0$ ise $S$ hiperyüzeyinin bu noktada *Gauss eğriliği $0$'dan farklıdır*.
:::

Bu, grafiğe bağlı değildir. $\nu$, $S$'nin $x_0 = X(y_0)$'daki bir birim normali olsun; demek ki $\nu = \pm (1 + |\nabla h(y_0)|^2)^{-1/2} \, (-\nabla h(y_0), 1)$'dir. $f(y) = \nu \cdot X(y)$ fonksiyonunun $y_0$'da bir kritik noktası vardır ve $D^2 f(y_0) = \pm (1 + |\nabla h(y_0)|^2)^{-1/2} \, D^2 h(y_0)$'dır. $X = \tilde X \circ \tau$ olan ikinci bir grafik için $\tilde f = \nu \cdot \tilde X$ olsun. O zaman $f = \tilde f \circ \tau$'dur. Kritik bir noktada Hesse matrisi $D^2 f = D\tau^{\mathsf T} \, D^2 \tilde f \, D\tau$ biçiminde değişir, çünkü $\tilde f$'nin birinci türevlerini içeren terimler $0$'dır. Demek ki $D^2 f$ ancak ve ancak $D^2 \tilde f$ tersinirse tersinirdir.

Birim küre, en alçak noktasının yakınında, $D^2 h(0) = 1$ olan $h(y) = -\sqrt{1 - |y|^2}$ fonksiyonunun grafiğidir. Simetri gereğince kürenin eğriliği her yerde $0$'dan farklıdır. $x_n = |y|^2$ paraboloidi için $D^2 h = 2$'dir. Bir silindir için $h$ değişkenlerden birine bağlı değildir, dolayısıyla $\det D^2 h = 0$'dır.

## Azalma

::: theorem thm:hos-surface-decay (Eğriliği olan yüzeyler için azalma) {lean="none: new; Mathlib has no surface measures on graphs"}
$S$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de pürüzsüz bir hiperyüzey, $\psi$, $S$ üzerinde kompakt destekli pürüzsüz bir fonksiyon ve $\mu = \psi\sigma$ olsun.

1. $S$'nin Gauss eğriliğinin $\operatorname{supp} \psi$'nin her noktasında $0$'dan farklı olduğunu varsayalım. O zaman her $\beta$ çoklu indisi için öyle bir $C$ sabiti vardır ki
$$ |\partial^\beta \hat\mu(\xi)| \le C \, (1 + |\xi|)^{-(n-1)/2} \qquad (\xi \in \mathbb{R}^n) . $$ {#eq:hos-surface-decay}
2. $K$, birim vektörlerin kompakt bir kümesi olsun ve bu vektörlerin hiçbiri $\operatorname{supp} \psi$'nin herhangi bir noktasında $S$'ye normal olmasın. O zaman her $N$ için öyle bir $C_N$ sabiti vardır ki $\frac{\xi}{|\xi|} \in K$ olan bütün $\xi \ne 0$ için $|\hat\mu(\xi)| \le C_N (1 + |\xi|)^{-N}$'dir. Bunun için eğrilik $0$ olabilir.
:::

Bir grafik üzerinde $\hat\mu(\xi)$, $n - 1$ değişkenli, parametresi $2\pi |\xi|$ olan bir salınımlı integraldir. Kritik noktalar, $\xi$'nin $S$'ye normal olduğu noktalardır ve eğrilik bunların dejenere olmamasını sağlar. $\xi$'nin bütün yönleri için aynı anda, teoremlerimizin düzgün biçimlerini ve kompaktlığı kullanırız.

::: proof
*Hazırlıklar.* $\partial^\beta \hat\mu$ fonksiyonu $(-2\pi i x)^\beta \psi\sigma$'nın dönüşümüdür ve bu yoğunluk pürüzsüzdür, desteği de aynıdır. Demek ki $\beta = 0$ alabiliriz. $|\hat\mu| \le \int |\psi| \, d\sigma$ olduğundan $|\xi| \ge 1$ olduğunu varsayabiliriz. $\operatorname{supp} \psi$'yi, üzerlerinde $S$'nin bir dönmeden sonra grafik olduğu sonlu çoklukta açık kümeyle örteriz ve $\psi$'yi @eq:hos-partition ile keseriz. $S$'nin bir dönmesi $\hat\mu$'yü döndürür. Demek ki $S$'nin @eq:hos-graph grafiği olduğunu varsayabiliriz.

$\omega = (\omega', \omega_n)$ ile $\xi = |\xi| \, \omega$ ve $\lambda = 2\pi |\xi|$ olsun. O zaman
$$ \hat\mu(\xi) = \int_V e^{i\lambda\varphi(y, \omega)} \, a(y) \, dy , \quad \varphi(y, \omega) = -\omega' \cdot y - \omega_n h(y) , \quad a(y) = \psi(y, h(y)) \, (1 + |\nabla h(y)|^2)^{1/2} . $$
Burada $a \in C_c^\infty(V)$ ve $\nabla_y \varphi = -\omega' - \omega_n \nabla h(y)$'dir. $(y, h(y))$'deki normaller $(-\nabla h(y), 1)$'in katları olduğundan bu gradyan ancak ve ancak $\omega$ bu noktada $S$'ye normalse $0$'dır.

*Madde 2.* Kompakt $\operatorname{supp} a \times K$ kümesi üzerinde sürekli $|\nabla_y \varphi|$ fonksiyonunun sıfırı yoktur, dolayısıyla belirli bir $c > 0$ sayısından küçük değildir. $\varphi(\cdot, \omega)$'nın türevlerinin $\operatorname{supp} a$ üzerinde ortak sınırları vardır. Demek ki @thm:hos-nonstationary bütün $\omega \in K$ için tek bir sabit verir.

*Madde 1, tek bir noktanın ve tek bir yönün yakınında.* $y_0 \in \operatorname{supp} a$ ve $|\omega_0| = 1$ olsun. Öyle açık $V_0 \ni y_0$ ve $\Omega_0 \ni \omega_0$ yuvarları olduğunu iddia ediyoruz ki her $b \in C_c^\infty(V_0)$ için bir $C$ sabitiyle şu geçerlidir:
$$ \Big| \int e^{i\lambda\varphi(y, \omega)} \, b(y) \, dy \Big| \le C \lambda^{-(n-1)/2} \qquad \text{şunların hepsi için: } \omega \in \Omega_0 \text{ ve } \lambda \ge 1 . $$ {#eq:hos-one-direction}
$\nabla_y \varphi(y_0, \omega_0) \ne 0$ ise $(y_0, \omega_0)$'a yakın bütün $(y, \omega)$ için $|\nabla_y \varphi| \ge c > 0$'dır ve @thm:hos-nonstationary daha iyi bir sınır verir. Şimdi $\nabla_y \varphi(y_0, \omega_0) = 0$, yani $\omega_0' = -\omega_{0,n} \nabla h(y_0)$ olsun. O zaman $\omega_{0,n} \ne 0$'dır, çünkü aksi hâlde $\omega_0 = 0$ olurdu. $D_y^2 \varphi = -\omega_{0,n} \, D^2 h(y_0)$ Hesse matrisi eğrilik nedeniyle tersinirdir. Demek ki parametresi $\omega$ olmak üzere @thm:hos-stationary-phase teoreminin 2. maddesi iddiayı verir.

*Madde 1, bütün noktalar ve yönler için.* $\omega_0$'ı sabit tutun. $y_0 \in \operatorname{supp} a$ noktalarının $V_0$ yuvarları bu kompakt kümeyi örter, dolayısıyla sonlu çoklukta yuvar da onu örter. $a$'yı @eq:hos-partition ile bu yuvarlara ait $b$ parçalarına ayırırız. Sonlu çokluktaki $\Omega_0$ yuvarlarının $\Omega$ kesişimi $\omega_0$'ın bir komşuluğudur. @eq:hos-one-direction sınırlarının toplamı, $\Omega$'daki bütün yönler için $|\hat\mu(\xi)| \le C\lambda^{-(n-1)/2}$ verir. Birim küre kompakttır, dolayısıyla sonlu çoklukta $\Omega$ kümesi onu örter. Sabitlerinin en büyüğü bütün yönler için geçerlidir.
:::

## Küre

$\psi = 1$ ile birim küre için ana terimi buluruz. Simetri gereğince $\xi = |\xi| \, e_n$ olsun. Bu yöndeki normaller $\pm e_n$ noktalarındadır (@fig:hos-sphere). $e_n$'nin yakınında faz $-\sqrt{1 - |y|^2}$'dir; değeri $-1$, Hesse matrisi $1$ ve imzası $n - 1$'dir. @thm:hos-stationary-phase teoreminin 1. maddesi gereğince ana terim, $\lambda = 2\pi|\xi|$ ile, $e^{-i\lambda} \, e^{i\pi(n-1)/4} \, (\frac{2\pi}{\lambda})^{(n-1)/2}$'dir. $-e_n$ noktası karmaşık eşleniği verir ve kürenin geri kalanı, bir önceki teoremin 2. maddesi gereğince, $O(\lambda^{-N})$ verir. Demek ki
$$ \hat\sigma(\xi) = 2 \, |\xi|^{-(n-1)/2} \cos\big( 2\pi|\xi| - \tfrac{\pi(n-1)}{4} \big) + O\big( |\xi|^{-(n+1)/2} \big) \qquad (|\xi| \ge 1) . $$ {#eq:hos-sphere}

::: figure fig:hos-sphere {fig=n13-hos-sphere width=0.95}
Solda: birim çember ve bir $\xi$ vektörü. Ana terimi, $\xi$'nin çembere normal olduğu iki takke (kalın) verir. Sağda: $|\xi|$'ye göre $\hat\sigma(\xi) = 2\pi J_0(2\pi|\xi|)$, $\pm 2 |\xi|^{-1/2}$ eğrileri (kesikli) arasında.
:::

::: example ex:hos-sphere-three ($\mathbb{R}^3$'teki küre)
$\mathbb{R}^3$'teki birim kürenin, $-1 \le s < t \le 1$ olmak üzere $x_3 = s$ ve $x_3 = t$ düzlemleri arasındaki parçasının alanı $2\pi (t - s)$'dir. Demek ki
$$ \hat\sigma(\xi) = 2\pi \int_{-1}^1 e^{-2\pi i t |\xi|} \, dt = \frac{2 \sin(2\pi|\xi|)}{|\xi|} . $$ {#eq:hos-sphere-three}
$n = 3$ için bu, @eq:hos-sphere içindeki ana terime eşittir.
:::

@eq:hos-sphere gereğince $\frac{n-1}{2}$ üssü küre için en iyisidir. Eğrilik bir noktada $0$ ise azalma daha yavaş olabilir. $x_2 = x_1^3$ eğrisi için $0$'ın yakınında azalma $|\xi|^{-1/3}$'tür (@exr:hos-cubic).

::: check chk:hos-surfaces
1. $x_n = |y|^2$ paraboloidinin hangi yönlerde bir normali vardır? @thm:hos-surface-decay teoreminin 2. maddesi öteki yönler hakkında ne söyler?
2. Yarıçapı $r$ olan küre için $\hat\sigma$'nın azalmasını, $r$'ye bağlılığıyla birlikte bulun.
3. $E$, birim kürenin grafik olan bir parçası olsun. @eq:hos-surface-measure içindeki $\sigma(E)$'nin, $E$ üzerindeki, tepesi $0$ olan koninin hacminin $n$ katı olduğunu gösterin.
:::
