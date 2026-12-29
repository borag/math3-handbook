---
title: Çözümler
source: content/N24-integral-equations/05-boundary-integral-equations/solutions.md
source_hash: "3a7fb24d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:layr-opening
1. İki parametre 0 ve $\pi$'dir ve $\cos(t_i + t_j)$, $i = j$ için 1, $i \ne j$ için $-1$'dir. Demek ki sistem $-\frac12 \varphi_0 - \frac12 \varphi_0 - \frac18 \varphi_1 = 1$ ve $\varphi_0$ ile $\varphi_1$'in yer değiştirdiği aynı denklemdir. Simetri gereğince $\varphi_0 = \varphi_1 = -\frac89$'dur. $x = 0$ ve $y = (\pm 2, 0)$ için çekirdek çarpı $|\gamma'|$, $\frac{-2}{2\pi \cdot 4} = -\frac{1}{4\pi}$'dir ve ağırlık $\pi$'dir. Demek ki $u(0) = 2 \cdot \big( -\frac14 \big) \cdot \big( -\frac89 \big) = \frac49$'dur. Doğru değer 1'dir.
2. $\rho = \frac13$ ile Poisson çekirdeği $\frac{1 - \rho^2}{1 - 2\rho \cos\theta + \rho^2} = \frac{4}{5 - 3\cos\theta}$'dır ve bir periyot üzerindeki integrali $2\pi$'dir. Demek ki buradaki integral $\frac{2\pi}{4} = \frac\pi2$'dir. Sabit bir $\varphi$ için denklem $-\frac12 \varphi - \frac1\pi \cdot \frac\pi2 \, \varphi = 1$'dir, dolayısıyla $\varphi = -1$'dir.
3. İşaret, $(x - y) \cdot n(y)$'nin işaretidir. $y$'deki teğet doğrunun dış tarafındaki bütün $x$'ler için pozitiftir. Çemberin içinde ve çemberin öteki bütün noktalarında çekirdek negatiftir.
:::

::: answer chk:layr-green
1. Birim çember üzerinde $n(y) = y$'dir, dolayısıyla $\partial_n u = y_1$ ve $u = y_1$'dir. $x = 0$'da $\Phi(-y) = 0$ ve $\frac{\partial\Phi(x - y)}{\partial n(y)} = \frac{(0 - y) \cdot y}{2\pi} = -\frac{1}{2\pi}$'dir. Sol taraf $\frac{1}{2\pi} \int_\Gamma y_1 \, ds = 0$'dır ve $u(0) = 0$'dır.
2. Hayır. @thm:layr-representation gereğince $\int_\Gamma \partial_n u \, ds = 0$'dır. Sözle: kenarın her noktasından dışarı ısı akıyorsa bölge sıcaklığını koruyamaz.
3. Değer $-\frac{\alpha}{2\pi}$'dir, çünkü eğri $x$'ten $\alpha$ açısı altında görülür.
:::

::: answer chk:layr-double
1. Sıçrama $\varphi = 3 - 1 = 2$'dir ve $K\varphi$, $\frac{1 + 3}{2} = 2$ ortalamasıdır.
2. $x - y$ vektörü $n(y)$'ye ortogonaldir, dolayısıyla $k(x, y) = 0$'dır. $\kappa = 0$ olduğundan köşegen üzerindeki değer de 0'dır.
3. $x_0$'a yakın $x$ için çekirdek, $x_0$'a yakın $y$ noktalarında büyüktür. Orada $\varphi(y) - \varphi(x_0)$ küçüktür, dolayısıyla çarpım denetim altında kalır. $\varphi(y) - \varphi(y_0)$ farkı $x_0$'ın yakınında küçük değildir.
:::

::: answer chk:layr-single
1. Burada $K'1 = -\frac12$'dir. İçeriden $K'1 + \frac12 = 0$'dır; bu, 0'ın türevidir. Dışarıdan $K'1 - \frac12 = -1$'dir ve $-\log r$'nin $r = 1$'deki türevi $-1$'dir.
2. Sol taraf $\int_1^\infty \frac{1}{r^2} \, 2\pi r \, dr = \infty$'dur. Çember üzerinde $v = 0$ olduğundan sağ taraf 0'dır. Lemma $|v(x)| \le \frac{A}{|x|}$ olmasını ister ve $\log|x|$ bunu sağlamaz. Büyük çember üzerindeki $2\pi \log R$ integrali 0'a yakınsamaz.
3. Hayır. İki normal türevin, içeriden eksi dışarıdan, farkı birinci potansiyel için $\psi$, ikincisi için $\chi$'dir. Demek ki $\psi = \chi$'dir.
:::

::: answer chk:layr-dirichlet
1. $K1 = -\frac12$ olduğundan $\varphi = -c$ sabiti $(K - \frac12)\varphi = \frac12 c + \frac12 c = c$'yi sağlar. O zaman Gauss lemması gereğince $u = D\varphi = -c \cdot (-1) = c$'dir.
2. $f$'nin ortalaması 0'dır, dolayısıyla $\varphi = -2f = -2\cos 2\theta$'dır.
3. $k$ çekirdeği gerçektir. Demek ki $\varphi$'nin sanal kısmı $(K - \frac12)\eta = 0$'ın bir çözümüdür ve teorem gereğince 0'dır. Aynı yolla, $\varphi$'nin karmaşık eşleniği aynı denklemi çözer.
:::

::: answer chk:layr-neumann
1. Birim çember üzerinde $K' \cos\theta = 0$'dır. Demek ki $\psi = 2\cos\theta$'dır ve @ex:layr-single-circle gereğince içeride $S_0\psi = r\cos\theta = x_1$'dir. Bütün çözümler $x_1 + c$'dir.
2. $1 + \frac{\cos\theta}{r}$ fonksiyonu $r > 1$ için sınırlı ve harmoniktir ve sınır değerleri $f$'dir. Limiti 1'dir. Bu, $f$'nin ortalamasıdır, çünkü birim çember üzerinde $\psi_0 = \frac{1}{2\pi}$'dir.
3. $K'1 = -\frac12$ olduğundan çözüm $\psi = -1$'dir. Dışarıda $S_0\psi = \log|x|$'tir ve normal türevi 1'dir. $\int_\Gamma g \, ds = 2\pi \ne 0$ olduğundan sınırlı değildir.
:::

::: answer chk:layr-capacity
1. $c(\Gamma) = e^{-2\pi \cdot .1} = e^{-.6283} = .5335$'tir. $V \ne 0$ olduğundan, @thm:layr-equilibrium içindeki madde 4 gereğince böyle bir yoğunluk yoktur.
2. Limit $\int_\Gamma f \psi_0 \, ds$'dir; bu, $f$'nin pozitif bir ağırlıkla ortalamasıdır. Demek ki $[1, 3]$'tedir. Her yerde $\psi_0 > 0$ olduğundan yalnızca $f = 1$ için 1, yalnızca $f = 3$ için 3'tür. Aradaki bütün değerler olanaklıdır, örneğin sabitler için.
3. $c(\Gamma) \ne 1$ için $V \ne 0$'dır ve $\psi = \frac{\psi_0}{V}$'nin $\Gamma$ üzerindeki potansiyeli 1'dir. Toplam yükü $\frac1V$'dir.
:::

::: answer chk:layr-neumann-poincare
1. Burada $q = \frac{3 - 1}{3 + 1} = \frac12$'dir. Üç özdeğer $-\frac12$, $-\frac14$ ve $\frac14$'tür. Hata her adımda $q_\Gamma = 2 \cdot \frac14 = \frac12$ çarpanıyla çarpılır.
2. Yalnızca $j = 0$ olan terim, çünkü $K$, ortalaması 0 olan fonksiyonları 0'a gönderir. Demek ki, @ex:layr-disc-poisson içindeki gibi, $\varphi = -m(f) - 2(f - m(f)) = -2f + m(f)$'dir.
3. Bunu @eq:layr-energy-single içindeki ikinci formül için kullanır. Toplam yük 0 değilse potansiyel $\log|x|$ gibi büyür, dışarıdaki enerji sonsuzdur ve formül yanlıştır. $\psi_0$ fonksiyonu, $\lambda = -\frac12$ ile, böyle bir durumdur.
:::

::: answer chk:layr-surfaces
1. Simetri gereğince sabit bir $\varphi$ deneriz. O zaman $(K + \frac12)\varphi = 0$'dır ve birim küre üzerinde $\Phi(x) \int_\Gamma \varphi \, d\sigma = \frac{1}{4\pi} \cdot 4\pi\varphi = \varphi$'dir. Demek ki $\varphi = 1$'dir. Dışarıda $D1 = 0$ ve $u = \frac{1}{|x|}$'tir.
2. Toplam yükün 0 olduğunu gösteren 1. adımı. Uzayda $S_0\psi$, her $\psi$ için sonsuzda 0'a yakınsar, dolayısıyla @lem:layr-surface-tube içindeki madde 4 hemen kullanılabilir.
3. $K1 = -\frac{\alpha}{2\pi} = -\frac34$'tür. @eq:layr-corner-operator ve oradaki sıçramalar gereğince içeriden $\varphi$'nin $1 - \frac34 = \frac14$'ü çıkarılır, dışarıdan $\varphi$'nin $\frac34$'ü eklenir. Sıçrama yine $\varphi$'dir.
:::

## Alıştırmalar

::: solution exr:layr-gauss-circle
**Madde 1.** Burada $n(y) = y$'dir, dolayısıyla $(x - y) \cdot n(y) = \rho\cos\theta - 1$ ve $|x - y|^2 = 1 - 2\rho\cos\theta + \rho^2$'dir. İddianın sağ tarafındaki parantez $\frac{2 - 2\rho\cos\theta}{1 - 2\rho\cos\theta + \rho^2}$'dir. $-\frac{1}{4\pi}$ çarpanıyla bu $\frac{\rho\cos\theta - 1}{2\pi |x - y|^2}$ olur.

**Madde 2.** $P_\rho(\theta) = \frac{1 - \rho^2}{1 - 2\rho\cos\theta + \rho^2}$ olsun. $\rho < 1$ için $P_\rho$'nun bir periyot üzerindeki ortalaması 1'dir, dolayısıyla $\int_0^{2\pi} P_\rho \, d\theta = 2\pi$'dir. Lemmadaki integral $-\frac{1}{4\pi} (2\pi + 2\pi) = -1$'dir. $\rho = 1$ için $y \ne x$ iken ikinci terim 0'dır ve integral $-\frac{1}{4\pi} \cdot 2\pi = -\frac12$'dir. $\rho > 1$ için payı ve paydayı $\rho^2$'ye böleriz. Bu $P_\rho = -P_{1/\rho}$ verir ve integral $-\frac{1}{4\pi} (2\pi - 2\pi) = 0$'dır. Bir döndürme her $x$ noktasını bir $(\rho, 0)$ noktasına götürür ve ne çember ne de integral değişir.
:::

::: solution exr:layr-double-cosine
**Madde 1.** $K$'nin çekirdeği $-\frac{1}{4\pi}$ sabitidir, dolayısıyla $K\varphi = 0$'dır. @eq:layr-double-jump gereğince $D\varphi$'nin sınır değerleri içeriden $-\frac12\cos\theta$, dışarıdan $\frac12\cos\theta$'dır. $-\frac12 r\cos\theta = -\frac{x_1}{2}$ fonksiyonu içeride harmoniktir ve sınır değerleri birincilerdir, dolayısıyla @cor:harm-uniqueness gereğince orada $D\varphi$'dir. Dışarıda $\frac{\cos\theta}{2r}$ sınırlı ve harmoniktir ve sınır değerleri ikincilerdir; $D\varphi$ de sınırlıdır. @thm:layr-exterior içindeki teklik gereğince
$$ D\varphi = -\tfrac12 \, r\cos\theta \quad (r < 1) , \qquad D\varphi = \frac{\cos\theta}{2r} \quad (r > 1) . $$

**Madde 2.** $r$'ye göre $r = 1$'deki türev içeriden $-\frac12\cos\theta$, dışarıdan da $-\frac12\cos\theta$'dır. Fonksiyon sıçrar, normal türevi ise sıçramaz. $S_0\psi$ için bunun tersi olur.
:::

::: solution exr:layr-circle-kernel
**Madde 1.** Uzunluğu $\ell$ olan bir yayın merkezdeki açısı $\frac{\ell}{r}$'dir ve yay, çemberin öteki her $x$ noktasından $\frac{\ell}{2r}$ açısı altında görülür. @eq:layr-angle gereğince $k(x, y)$'nin yay üzerindeki integrali $-\frac{1}{2\pi} \cdot \frac{\ell}{2r} = -\frac{\ell}{4\pi r}$'dir. Bu, $x$'i içermeyen her yay için doğrudur. Demek ki sürekli $k(x, \cdot)$ fonksiyonu $-\frac{1}{4\pi r}$ sabitidir.

**Madde 2.** Ağırlıklar $\frac{2\pi r}{N}$'dir, dolayısıyla $a_{ij} = -\frac{1}{2N} - \frac12 \delta_{ij}$'dir. $\bar\varphi$ ve $\bar f$, $N$ sayının ortalamaları olsun. Sistem $-\frac12\bar\varphi - \frac12\varphi_i = f_i$'dir. Bütün denklemlerin ortalaması $-\bar\varphi = \bar f$'dir. Demek ki
$$ \varphi_i = -2f_i + \bar f . $$
Bu, integral yerine bir toplamla, @ex:layr-disc-poisson örneğindeki formüldür.
:::

::: solution exr:layr-single-constant
**Madde 1.** Bir çember üzerinde $K1 = -\frac12$ ve $K' = K$ olduğundan $\partial_n^{\mathrm{in}} S_0 1 = 0$'dır. Demek ki $S_0 1$, @lem:layr-parallel gereğince içeride sabittir. 0'daki değeri $2\pi r \cdot \frac{1}{2\pi} \log\frac1r = -r\log r$'dir. Dışarıda $S_0 1$ döndürmelerle değişmez. Yalnızca $|x|$'e bağlı olan bir harmonik fonksiyon $a + b\log|x|$'tir. @eq:layr-single-infinity gereğince $b = -\frac{1}{2\pi} \cdot 2\pi r = -r$ ve $a = 0$'dır. Demek ki
$$ S_0 1(x) = -r\log r \quad (|x| \le r) , \qquad S_0 1(x) = -r\log|x| \quad (|x| \ge r) . $$
İki formül $\Gamma$ üzerinde uyuşur.

**Madde 2.** Yalnızca $r = 1$ için. Bu, @pit:layr-capacity-one içindeki $c(\Gamma) = 1$ durumudur.

**Madde 3.** Normal türev içeriden 0, dışarıdan $-r \cdot \frac1r = -1$'dir. Sıçrama $-1 = -\psi$'dir.
:::

::: solution exr:layr-graph
**Madde 1.** Yukarı, $\Omega$'dan dışarı bakan normal $n(y) = \frac{(-q'(t), 1)}{\sqrt{1 + q'(t)^2}}$'dir. Demek ki
$$ (x - y) \cdot n(y) \, \sqrt{1 + q'(t)^2} = -q'(t)(s - t) + q(s) - q(t) . $$
$2\pi|x - y|^2 = 2\pi \big( (s - t)^2 + (q(s) - q(t))^2 \big)$'ye böleriz.

**Madde 2.** $t$'deki Taylor formülü gereğince pay, bir $o((s - t)^2)$ terimi farkıyla $\frac12 q''(t)(s - t)^2$'dir. Paydadaki toplam, böyle bir terim farkıyla $(1 + q'(t)^2)(s - t)^2$'dir. Demek ki limit şudur:
$$ \frac{q''(t)}{4\pi \, (1 + q'(t)^2)} . $$
$\sqrt{1 + q'^2}$'ye böler ve $k(x, x) = \frac{q''}{4\pi(1 + q'^2)^{3/2}}$ elde ederiz. Grafiğin eğriliğinin mutlak değeri $\frac{|q''|}{(1 + q'^2)^{3/2}}$'dir. $q'' < 0$ için grafiğin altındaki bölge, en yüksek noktasındaki bir disk gibi eğridir, dolayısıyla $\kappa > 0$'dır. Buradan $\kappa = -\frac{q''}{(1 + q'^2)^{3/2}}$ çıkar ve limit $-\frac{\kappa}{4\pi}$ ile uyuşur.

**Madde 3.** Pay $s^2 - t^2 - 2t(s - t) = (s - t)^2$'dir ve $q(s) - q(t) = (s - t)(s + t)$'dir. $(s - t)^2$ çarpanı sadeleşir ve fonksiyon şudur:
$$ \frac{1}{2\pi \, \big( 1 + (s + t)^2 \big)} . $$
Bütün $s$ ve $t$'ler için pürüzsüzdür. $q$ eğrisi burada bir paraboldür. Bir elips üzerinde de çekirdek $s + t$'nin bir fonksiyonuydu.
:::

::: solution exr:layr-limit-infinity
**Madde 1.** $\Gamma$, $R > \rho$ olan $|x| = R$ çemberi olsun. $v$ fonksiyonu sınırlıdır, $|x| > R$ için harmonik ve $|x| \ge R$ için süreklidir. @thm:layr-exterior gereğince $\Gamma$ üzerinde bu değerleri alan böyle yalnızca bir fonksiyon vardır, dolayısıyla bir $\varphi \in C(\Gamma)$ yoğunluğu ve $c = \int_\Gamma \varphi \, ds$ ile $v = D\varphi + c$'dir. İki sınır @eq:layr-double-decay içindekilerdir.

**Madde 2.** @eq:layr-exterior-limit gereğince $c = \int_\Gamma v\psi_0 \, ds$'dir ve @ex:layr-capacity-disc gereğince çember üzerinde $\psi_0 = \frac{1}{2\pi R}$'dir.

**Madde 3.** $\log|x|$ böyle bir fonksiyondur. Limiti $\infty$'dur, sonlu bir limiti yoktur ve $\frac{\log|x|}{|x|} \to 0$'dır.
:::

::: solution exr:layr-total-charge
**Madde 1.** @eq:layr-single-infinity içindeki birinci formülü $\log|x|$'e bölün. $O(\frac{1}{|x|})$ terimi limitte yok olur.

**Madde 2.** $\Gamma$ üzerinde olmayan noktalarda $\operatorname{div} \nabla S_0\psi = 0$ olduğundan, iki çember arasındaki bölge için @prop:green-flux-form gereğince integral, $\Gamma$'yı içine alan çemberlerin bütün $R$ yarıçapları için aynıdır. @eq:layr-single-infinity içindeki ikinci formül gereğince çember üzerinde $\nabla S_0\psi \cdot \frac xR = -\frac{Q}{2\pi R} + O(R^{-2})$'dir. Demek ki integral $-Q + O(R^{-1})$'dir. $R$'ye bağlı olmadığından $-Q$'dur.

**Madde 3.** $\Gamma$ üzerinde $|y| \le \rho$ ve $|x| \ge 2\rho$ olsun. $y$'ye göre Taylor formülü $\Phi(x - y) = \Phi(x) - y \cdot \nabla\Phi(x) + \eta$ verir. Burada $\eta$ en çok, $\frac12|y|^2$ çarpı $\Phi$'nin ikinci türevlerinin $x$'ten $x - y$'ye giden doğru parçası üzerindeki maksimumudur. Bunlar $z$'de en çok $\frac{1}{2\pi|z|^2}$'dir ve $|z| \ge \frac12|x|$'tir. Demek ki $|\eta| \le \frac{\rho^2}{\pi|x|^2}$'dir. $\psi(y)$ ile çarpın ve integral alın. Birinci terim $\Phi(x) Q = 0$'dır. İkincisi $-p \cdot \nabla\Phi(x) = \frac{p \cdot x}{2\pi|x|^2}$'dir.

Birim çember üzerinde $\psi = \cos\theta$ için $p = \int_0^{2\pi} (\cos\theta, \sin\theta)\cos\theta \, d\theta = (\pi, 0)$'dır. Ana terim $\frac{x_1}{2|x|^2} = \frac{\cos\theta}{2r}$'dir. @ex:layr-single-circle gereğince bu, kesin potansiyeldir.
:::

::: solution exr:layr-circle-fourier
**Madde 1.** $K$'nin çekirdeği $-\frac{1}{4\pi r}$'dir. Demek ki $K1 = -\frac12$ ve $n \ne 0$ için $Ke^{in\theta} = 0$'dır. $d_n$, $\varphi$'nin Fourier katsayıları olsun. $(K - \frac12)\varphi$'nin katsayıları $n = 0$ için $-d_0$, $n \ne 0$ için $-\frac12 d_n$'dir. Demek ki $d_0 = -c_0$ ve $d_n = -2c_n$'dir. $\sum |d_n|$ serisi yakınsar ve çözüm $\varphi = -c_0 - 2\sum_{n \ne 0} c_n e^{in\theta} = c_0 - 2f$'dir.

**Madde 2.** $De^{in\theta}$'nın içeriden sınır değerleri $Ke^{in\theta} - \frac12 e^{in\theta} = -\frac12 e^{in\theta}$'dır. $\rho^{|n|}e^{in\theta}$ fonksiyonu, $z = \rho e^{i\theta}$ için $z^n$ ya da $\bar z^{|n|}$'dir, dolayısıyla harmoniktir. İddia @cor:harm-uniqueness gereğince çıkar. $\varphi$'nin serisi $\Gamma$ üzerinde düzgün yakınsar, dolayısıyla sabit bir $x$ noktasında $D$'yi her terime uygulayabiliriz. $D1 = -1$ ile şunu elde ederiz:
$$ u = D\varphi = \sum_{n \in \mathbb{Z}} c_n \Big( \frac\rho r \Big)^{|n|} e^{in\theta} . $$

**Madde 3.** Bir çember üzerinde $K' = K$'dir. $(K' + \frac12)\psi = f$ denklemi $n \ne 0$ için $\frac12 d_n = c_n$ verir ve $d_0$ serbesttir. $d_0 = 0$ alırız, dolayısıyla $\psi = 2f$'dir. $n \ne 0$ için $\frac{r}{2|n|} \big( \frac\rho r \big)^{|n|} e^{in\theta}$ fonksiyonu harmoniktir, merkezde 0'dır ve $\Gamma$ üzerindeki normal türevi $\frac12 e^{in\theta}$'dır. $S_0e^{in\theta}$ fonksiyonunun içeriden normal türevi de aynı $K'e^{in\theta} + \frac12 e^{in\theta}$'dır, dolayısıyla iki fonksiyonun farkı bir sabittir. $S_0e^{in\theta}$'nın merkezdeki değeri $\frac{1}{2\pi}\log\frac1r \int_\Gamma e^{in\theta} \, ds = 0$'dır. Demek ki $\Omega$'da eşittirler. Neumann probleminin bütün çözümleri şunlardır:
$$ u = \sum_{n \ne 0} \frac{r}{|n|} \, c_n \Big( \frac\rho r \Big)^{|n|} e^{in\theta} + c . $$
:::

::: solution exr:layr-outer-representation
**Madde 1.** @thm:layr-representation teoreminin ispatındaki gibi $G(y) = \Phi(x - y)\nabla u(y) - u(y)\nabla_y\Phi(x - y)$ olsun. $s > 0$ küçük ve $R$ büyük olsun. $\Gamma_s$ ile $|y| = R$ çemberi arasındaki bölge için @prop:green-flux-form önermesini kullanırız.

Önce $x \in \Omega'$ olsun. $x$ çevresindeki küçük bir diski bölgeden çıkarırız. @thm:layr-representation teoreminin ispatı, $G$'nin bu diskten dışarı akısının $u(x)$ olduğunu gösterir. Kalanda $G$'nin diverjansı 0'dır. Demek ki $G$'nin $|y| = R$'den dışarı akısı, $\Gamma_s$'den $n$ yönünde geçen akı artı $u(x)$'tir.

Büyük çember üzerinde $u = c + O(\frac1R)$ ve $|\nabla u| = O(R^{-2})$'dir. $G$'nin birinci terimi en çok bir sabit çarpı $R \cdot \log R \cdot R^{-2}$ verir ve bu 0'a yakınsar. İkincisi için, çemberde Gauss lemması $\int_{|y| = R} \frac{\partial\Phi(x - y)}{\partial n(y)} \, ds(y) = -1$ verir. Çekirdek orada $O(\frac1R)$'dir. Demek ki ikinci terim $c + O(\frac1R)$ verir. $R \to \infty$ ve $s \to 0$ limitleri şunu verir:
$$ c = \int_\Gamma \Big( \Phi(x - y) \, \partial_n u(y) - u(y) \, \frac{\partial\Phi(x - y)}{\partial n(y)} \Big) \, ds(y) + u(x) . $$
Bu, iddiadır. $x \in \Omega$ için çıkarılacak bir disk yoktur ve $u(x)$ terimi bulunmaz.

**Madde 2.** $x \in \Omega$ olsun. @thm:layr-representation gereğince $w(x) = \int_\Gamma \big( \Phi \, \partial_n^{\mathrm{in}} w - w \, \frac{\partial\Phi}{\partial n} \big) \, ds$'dir. $c = 0$ ile madde 1 gereğince $0 = \int_\Gamma \big( u \, \frac{\partial\Phi}{\partial n} - \Phi \, \partial_n^{\mathrm{ex}} u \big) \, ds$'dir. İki formülü toplarız. $\Gamma$ üzerinde $u = w$ olduğundan $\frac{\partial\Phi}{\partial n}$'li terimler birbirini götürür ve $w(x) = S_0\psi(x)$ olur. $x \in \Omega'$ için iki formülün sol tarafları 0 ve $u(x)$'tir ve toplam $u(x) = S_0\psi(x)$'tir. $\Gamma$ üzerinde iddia süreklilik gereğince çıkar.
:::

::: solution exr:layr-ellipse-operator
**Madde 1.** $z = \zeta + \frac q\zeta$ olsun. O zaman $P_1(z) = z$'dir. $\zeta^2 + \frac{q^2}{\zeta^2} = z^2 - 2q$ eşitliğinden $P_2(z) = z^2 - 2q$ elde ederiz. $n \ge 1$ için, $P_0 = 2$ ile,
$$ z \Big( \zeta^n + \frac{q^n}{\zeta^n} \Big) = \zeta^{n+1} + \frac{q^{n+1}}{\zeta^{n+1}} + q \Big( \zeta^{n-1} + \frac{q^{n-1}}{\zeta^{n-1}} \Big) . $$
Demek ki $P_{n+1}(z) = zP_n(z) - qP_{n-1}(z)$'dir ve tümevarımla bütün $P_n$'ler polinomdur. Örneğin $P_3(z) = z^3 - 3qz$'dir.

**Madde 2.** $\Gamma$ üzerinde $\zeta = e^{it}$ ve $P_n = e^{int} + q^n e^{-int}$'dir. Demek ki $\Gamma$ üzerinde $\operatorname{Re} P_n = (1 + q^n)\cos nt$ ve $\operatorname{Im} P_n = (1 - q^n)\sin nt$'dir. $a = 1 + q$ ve $b = 1 - q$ yarı eksenleri $\frac{a - b}{a + b} = q$'yu sağlar. @prop:layr-ellipse gereğince $D\cos nt$'nin içeriden sınır değerleri $K\cos nt - \frac12\cos nt = -\frac12(1 + q^n)\cos nt$, $D\sin nt$'ninkiler ise $\frac12 q^n\sin nt - \frac12\sin nt = -\frac12(1 - q^n)\sin nt$'dir. $\operatorname{Re} P_n$ ve $\operatorname{Im} P_n$ fonksiyonları harmoniktir, dolayısıyla iddia @cor:harm-uniqueness gereğince çıkar.

**Madde 3.** Bu elipsin noktaları $z = \frac32 \big( e^{it} + \frac13 e^{-it} \big) = \frac32 e^{it} + \frac12 e^{-it}$'dir ve $f = \operatorname{Re} e^z$'dir. Denge yoğunluğu için $\psi_0 \, ds = \frac{dt}{2\pi}$'dir, dolayısıyla $m(f)$, aşağıdaki fonksiyonun ortalamasının gerçek kısmıdır:
$$ e^z = \sum_{k, l \ge 0} \frac{(3/2)^k}{k!} \, \frac{(1/2)^l}{l!} \, e^{i(k - l)t} . $$
Seri düzgün yakınsar. Yalnızca $k = l$ olan terimlerin ortalaması 0'dan farklıdır ve bunlar $\sum_k \frac{(3/4)^k}{(k!)^2}$ verir. İlk terimler $1 + .75 + .140625 + .011719 + .000549 + .000016 = 1.902909$'dur ve serinin toplamı $m(f) = 1.9029099$'dur. @thm:layr-exterior gereğince bu, aynı $f$ için dışarıdaki sınırlı çözümün sonsuzdaki limitidir. $u(0) = 1$ değildir.
:::

::: solution exr:layr-dilation
**Madde 1.** $rx$ ve $ry$ noktalarında normal, $x$ ve $y$'dekiyle aynıdır. Demek ki $k(rx, ry) = \frac{r(x - y) \cdot n(y)}{2\pi r^2|x - y|^2} = \frac1r k(x, y)$'dir. Uzunluk elemanı $r \, ds$'dir. İki çarpan integralde birbirini götürür.

**Madde 2.** Aynısı $K'$ için de doğrudur. Demek ki $\psi_0(\frac xr)$, $r\Gamma$ üzerinde $K'\psi = -\frac12\psi$'nin bir çözümüdür. İntegrali $r$'dir, dolayısıyla $r\Gamma$'nın denge yoğunluğu $\frac1r \psi_0(\frac xr)$'dir. Potansiyelinin değeri şudur:
$$ V_r = \int_\Gamma \frac{1}{2\pi}\log\frac{1}{r|x - y|} \, \psi_0(y) \, ds(y) = V - \frac{\log r}{2\pi} . $$
Buradan $c(r\Gamma) = e^{-2\pi V_r} = r \, e^{-2\pi V} = r \, c(\Gamma)$ çıkar.

**Madde 3.** $L$ metrelik bir birimle bütün sayılar $\frac1L$ ile çarpılır, dolayısıyla kapasite $\frac{.5}{L}$'dir. $L = .5$ için 1'dir. Demek ki yarım metrelik birimlerle ölçersek denklemin çözümü yoktur.
:::

::: solution exr:layr-two-circles
**Madde 1.** Yoğunluklar $\frac{Q}{2\pi r}$ ve $-\frac{Q}{2\pi R}$'dir. @exr:layr-single-constant gereğince $r$ yarıçaplı çember üzerindeki toplam $Q$ yükünün potansiyeli $|x| \le r$ için $\frac{Q}{2\pi}\log\frac1r$, $|x| \ge r$ için $\frac{Q}{2\pi}\log\frac{1}{|x|}$'tir. Aynı formülü $-Q$ ve $R$ için ekleriz:
$$ v(x) = \begin{cases} \frac{Q}{2\pi}\log\frac Rr & \text{şunlar için: } |x| \le r , \\ \frac{Q}{2\pi}\log\frac{R}{|x|} & \text{şunlar için: } r \le |x| \le R , \\ 0 & \text{şunlar için: } |x| \ge R . \end{cases} $$

**Madde 2.** Yalnızca çemberler arasındaki bölge katkı verir ve 0'a $\rho$ uzaklığında $|\nabla v| = \frac{|Q|}{2\pi\rho}$'dur. Demek ki enerji şudur:
$$ \int_r^R \frac{Q^2}{4\pi^2\rho^2} \, 2\pi\rho \, d\rho = \frac{Q^2}{2\pi}\log\frac Rr . $$
İç çember üzerinde $\int \psi v \, ds = Q \cdot \frac{Q}{2\pi}\log\frac Rr$'dir, dış çember üzerinde $v = 0$'dır. İki sonuç uyuşur. Kablonun dışında hiçbir alan yoktur.
:::

::: solution exr:layr-positive
**Madde 1.** $a = \int_\Gamma \psi \, ds$ ve $\chi = \psi - a\psi_0$ olsun. O zaman $\int_\Gamma \chi \, ds = 0$'dır. $\Gamma$ üzerinde $S_0\psi_0 = V$'dir. Demek ki $\int_\Gamma \chi \, \overline{S_0\psi_0} \, ds = V\int_\Gamma \chi \, ds = 0$'dır. $S_0$'ın çekirdeği gerçek ve simetriktir, dolayısıyla $\int_\Gamma \psi_0 \, \overline{S_0\chi} \, ds = \int_\Gamma S_0\psi_0 \, \bar\chi \, ds = 0$ da doğrudur. Buradan şunu elde ederiz:
$$ \int_\Gamma \psi \, \overline{S_0\psi} \, ds = |a|^2 V + E(\chi) , \qquad E(\chi) = \int_{\mathbb{R}^2} |\nabla S_0\chi|^2 \, dx , $$
burada @eq:layr-energy kullanıldı. $c(\Gamma) < 1$ için $V > 0$'dır. İki terim de negatif değildir. Toplam 0 ise $a = 0$ ve $E(\chi) = 0$'dır. İkinci eşitlik @thm:layr-symmetrization gereğince $\chi = 0$ verir, dolayısıyla $\psi = 0$'dır.

**Madde 2.** $c(\Gamma) = 1$ için integral $E(\chi) \ge 0$'dır ve ancak ve ancak $\psi_0$'ın katları için 0'dır. $c(\Gamma) > 1$ için, $\psi = \psi_0$ alınca $V < 0$'dır. Toplam yükü 0 olan bütün $\psi \ne 0$ için yine pozitiftir.

**Madde 3.** $c(\Gamma) < 1$ olsun. $\lambda < 0$ ve $\psi \ne 0$ ile $S_0\psi = \lambda\psi$ ise $\int_\Gamma \psi \, \overline{S_0\psi} \, ds = \lambda\int_\Gamma |\psi|^2 \, ds < 0$'dır ve bu madde 1 ile çelişir. Demek ki negatif özdeğer yoktur.

$c(\Gamma) > 1$ olsun. En az bir negatif özdeğer vardır: olmasaydı kompakt öz-eşlenik operatörler için spektral teorem gereğince integral hiçbir $\psi$ için negatif olmazdı, oysa $\psi_0$ için negatiftir. Katlılıklarıyla sayılınca iki tane olduğunu varsayın. O zaman $\lambda_1, \lambda_2 < 0$ özdeğerleriyle iki ortonormal $\psi_1$ ve $\psi_2$ özfonksiyonu vardır. $\psi = a_1\psi_1 + a_2\psi_2$ için integral $\lambda_1|a_1|^2 + \lambda_2|a_2|^2$'dir ve $(a_1, a_2) \ne 0$ için negatiftir. Ama $(a_1, a_2) \ne 0$'ı, $\psi$'nin toplam yükü 0 olacak biçimde seçebiliriz ve o zaman integral pozitiftir. Demek ki tam olarak bir negatif özdeğer vardır ve basittir.
:::

::: solution exr:layr-robin
**Madde 1.** $v$, iki çözümün farkı olsun. O zaman $\partial_n^{\mathrm{in}} v = -hv$'dir. @eq:layr-energy-inside gereğince
$$ \int_\Omega |\nabla v|^2 \, dx = -\int_\Gamma h|v|^2 \, ds . $$
Sol taraf negatif değildir, sağ taraf en çok 0'dır. Demek ki ikisi de 0'dır ve $h > 0$ olduğundan $\Gamma$ üzerinde $v = 0$'dır. @cor:harm-uniqueness gereğince $\Omega$'da $v = 0$'dır.

**Madde 2.** @eq:layr-single-jump gereğince $u = S_0\psi$ için sınır koşulu şudur:
$$ \big( K' + \tfrac12 \big) \psi + h \, S_0\psi = g . $$
2 ile çarparız. Bu, $-2k(y, x) - 2h(x)\Phi(x - y)$ çekirdeğinin zayıf bir tekilliği olan bir $\psi - L\psi = 2g$ denklemidir. @thm:fdet-alternative gereğince tekliği göstermek yeter. $\psi$, $g = 0$ için bir çözüm olsun. O zaman $S_0\psi$, $g = 0$ ile Robin problemini çözer, dolayısıyla madde 1 gereğince $\Omega$'da, süreklilik gereğince $\Gamma$ üzerinde $S_0\psi = 0$'dır. $c(\Gamma) \ne 1$ için bu, @thm:layr-equilibrium içindeki madde 4 gereğince $\psi = 0$ verir.

**Madde 3.** Şimdi $b = \int_\Gamma \psi \, ds$ ile $u = S_0\psi + b$'dir. Denklem $(K' + \frac12)\psi + h\big( S_0\psi + \int_\Gamma \psi \, ds \big) = g$'dir. Çekirdeğinde, sürekli olan bir $-2h(x)$ terimi daha vardır. Yine yalnızca teklik gerekir. $g = 0$ için madde 1, $\Gamma$ üzerinde $S_0\psi + b = 0$ verir. Demek ki $S_0\psi$, $\Gamma$ üzerinde sabittir ve @thm:layr-equilibrium içindeki madde 2 gereğince $\psi = a\psi_0$'dır. $c(\Gamma) = 1$ için $S_0\psi_0 = 0$'dır, dolayısıyla $b = 0$'dır. Ama $b = a\int_\Gamma \psi_0 \, ds = a$'dır. Demek ki $a = 0$ ve $\psi = 0$'dır.
:::

::: solution exr:layr-hole
**Madde 1.** $\Gamma_2$'nin delikten dışarı bakan normali $-n$'dir. Demek ki $\Gamma_2$ için Gauss lemması, $D\varphi$'nin delikte $+1$, $\Gamma_2$'nin dış bölgesinde 0 olduğunu söyler. Bu yüzden $\Omega$'dan limit $\Gamma_2$ üzerinde ve $\Gamma_1$ üzerinde 0'dır. Öte yandan sıçrama bağıntısı gereğince bu limit $K\varphi - \frac12\varphi$'dir. Demek ki $(K - \frac12)\varphi = 0$'dır.

**Madde 2.** $k$ çekirdeği $\Gamma \times \Gamma$ üzerinde süreklidir: aynı eğri üzerindeki $x$ ve $y$ için @lem:layr-kernel gereğince, farklı eğriler için $x \ne y$ olduğundan. @thm:fdet-alternative gereğince iki sıfır uzayının boyutu aynıdır. Madde 1 gereğince en az 1'dir.

$(K' - \frac12)\psi = 0$ ve $v = S_0\psi$ olsun. Bu, $v$'nin $\Gamma$ üzerinde, $\Omega$ olmayan taraftan alınan normal türevinin 0 olduğunu söyler. Bunu iki eğri üzerinde de kullanırız.

1. Delikte $v$, $\Gamma_2$ için @lem:layr-parallel içindeki madde 1 gereğince bir $a$ sabitidir.
2. $\Gamma_1$'in dış bölgesinde, $\nabla v$'nin $\Gamma_1$'e yakın bir paralel eğriden geçen akısı 0'a yakınsar. @prop:green-flux-form gereğince bu akı, büyük bir çemberden geçen akıya eşittir; o da eksi toplam yüktür (@exr:layr-total-charge). Demek ki toplam yük 0'dır ve $v$ ile $\nabla v$, @lem:layr-parallel içindeki madde 2'nin istediği gibi azalır. Lemmanın $\Gamma_1$ için bu maddesi, $\Gamma_1$'in dış bölgesinde $v = 0$ verir.
3. $\Omega$'da $v$ fonksiyonu harmoniktir ve $\Gamma_1$ üzerindeki değeri 0, $\Gamma_2$ üzerindeki değeri $a$'dır. $a = 0$ ise @thm:harm-maximum gereğince $\Omega$'da $v = 0$'dır. O zaman her yerde $v = 0$'dır ve $\psi = 0$'dır, çünkü $\psi$ normal türevin sıçramasıdır.

Demek ki $\psi \mapsto a$ doğrusal dönüşümü, $K' - \frac12$'nin sıfır uzayı üzerinde birebirdir. Boyut en çok 1'dir.

**Madde 3.** Ek çekirdek $y \in \Gamma_2$ için $\log|x - z|$, $y \in \Gamma_1$ için 0'dır. İki eğri arasındaki uzaklık pozitif olduğundan $\Gamma \times \Gamma$ üzerinde süreklidir. @thm:fdet-alternative gereğince tekliği göstermek yeter. $\varphi$, $f = 0$ için bir çözüm ve $b = \int_{\Gamma_2} \varphi \, ds$ olsun. Şu fonksiyon,
$$ u = D\varphi + b\log|x - z| $$
$\Omega$'da harmoniktir ve $\Gamma$'ya kadar süreklidir, sınır değerleri 0'dır; dolayısıyla $\Omega$'da $u = 0$'dır.

$\sigma$, $\Gamma_2$'nin $\Omega$'daki bir paralel eğrisi olsun. $\sigma$ üzerinde olmayan sabit $y$ için $\nabla\Phi(\cdot - y)$'nin $\sigma$'dan dışarı akısı, $y$, $\sigma$'nın iç bölgesindeyse $-1$, dış bölgesindeyse 0'dır. $y$'nin fonksiyonu olarak $\Gamma$'nın her noktasının yakınında sabittir. Demek ki $n(y)$ yönündeki türevi 0'dır ve bu, $\frac{\partial\Phi(x - y)}{\partial n(y)}$'nin $\sigma$'dan geçen akısının olmaması demektir. $y$ üzerinden integral alır ve $D\varphi$'nin $\sigma$'dan geçen akısının olmadığını buluruz. $b\nabla\log|x - z|$'nin akısı $2\pi b$'dir. $u = 0$ olduğundan $b = 0$ elde ederiz.

Şimdi $(K - \frac12)\varphi = 0$'dır. Madde 1 ve 2 gereğince $\varphi$, $\Gamma_2$ üzerinde bir $a$ sabiti, $\Gamma_1$ üzerinde 0'dır. Demek ki $0 = b = a|\Gamma_2|$ ve $\varphi = 0$'dır.

Genel $f$ için $\varphi$ çözüm ve $b = \int_{\Gamma_2} \varphi \, ds$ olsun. O zaman $u = D\varphi + b\log|x - z|$, $\Omega$'da harmoniktir ve sınır değerleri $f$'dir.
:::

::: solution exr:layr-circle-spectrum
**Madde 1.** $K$ ve $K'$'nin çekirdeği $-\frac{1}{4\pi r}$'dir, dolayısıyla $K\varphi = K'\varphi = -\frac{1}{4\pi r}\int_\Gamma \varphi \, ds$'dir. Bu sabit bir fonksiyondur. $\varphi \ne 0$ ile $K\varphi = \lambda\varphi$ olsun. $\lambda \ne 0$ ise $\varphi$ sabittir ve $\lambda = -\frac12$'dir. $\lambda = 0$ ise $\int_\Gamma \varphi \, ds = 0$'dır ve bu fonksiyonların hepsi özfonksiyondur.

**Madde 2.** $g(x) = x^* = \frac{r^2 x}{|x|^2}$ yazın. Karmaşık sayılarla $g(z) = r^2/\bar z$'dir. Demek ki $v \circ g$, $0 < |x| < r$ için harmoniktir. Sonsuzda $v \to 0$ olduğundan 0'da sınırlıdır, dolayısıyla @exr:harm-harnack-removable gereğince diskte harmonik bir fonksiyona genişler. $\Gamma$ üzerinde $g(x) = x$'tir. Demek ki $v \circ g$ ve $v$'nin sınır değerleri aynıdır ve @cor:harm-uniqueness gereğince diskte $v \circ g = v$'dir. $g$ dönüşümü kendisinin tersidir, dolayısıyla dışarıda da $v \circ g = v$'dir.

$\bar g$ fonksiyonu $z \ne 0$ için holomorftur. Demek ki $g$'nin türevi her noktada bütün uzunlukları aynı $\mu = \frac{r^2}{|z|^2}$ sayısıyla çarpar. Zincir kuralı gereğince $|\nabla(v \circ g)|^2 = \mu^2 \, |\nabla v|^2 \circ g$'dir ve $\mu^2$, $g$'nin Jacobi determinantının mutlak değeridir. Değişken değiştirme (@thm:cvar-change-of-variables) şunu verir:
$$ \int_{|x| > r} |\nabla v|^2 \, dx = \int_{|x| < r} \mu^2 \, |\nabla v|^2 \circ g \, dx = \int_{|x| < r} |\nabla(v \circ g)|^2 \, dx = \int_{|x| < r} |\nabla v|^2 \, dx . $$
@eq:layr-energy-single içindeki iki formülü birbirinden çıkarırız. Bu $2\int_\Gamma \bar v \, K'\psi \, ds = 0$ verir; bu, toplam yükü 0 olan bütün $\psi$'ler için, @thm:layr-symmetrization içindeki iç çarpımla $\langle K'\psi, \psi \rangle = 0$ demektir. $\psi \ne 0$ ve $\lambda \ne -\frac12$ ile $K'\psi = \lambda\psi$ ise toplam yük 0'dır ve $\lambda\langle\psi, \psi\rangle = 0$'dır. Demek ki $\lambda = 0$'dır.

**Madde 3.** @prop:layr-ellipse gereğince elipsin, $q = \frac{a - b}{a + b}$ ile $-\frac12 q$ özdeğeri vardır. Bu yalnızca $a = b$ için 0'dır. $0 < q < 1$ için ne $-\frac12$ ne de 0'dır. Demek ki bütün elipsler arasında yalnızca çemberlerin bu özelliği vardır.
:::

::: solution exr:layr-rank-one
Plan, $k(x, y)$'nin $x$'e bağlı olmadığını göstermek ve bundan bir $y$ noktası için eğriyi okumaktır.

*Çekirdek.* Görüntü $K1 = -\frac12$'yi içerir. Boyutu 1 olduğundan sabitlerden oluşur. Demek ki bütün $x, x' \in \Gamma$ ve bütün $\varphi \in C(\Gamma)$ için
$$ \int_\Gamma \big( k(x, y) - k(x', y) \big) \, \varphi(y) \, ds(y) = 0 . $$
$\varphi$ olarak parantezin, @lem:layr-kernel gereğince sürekli olan karmaşık eşleniğini alırız. Buradan bütün $y$'ler için $k(x, y) = k(x', y)$ çıkar. Demek ki $\Gamma$ üzerinde $k(x, y) = h(y)$ olan bir $h$ fonksiyonu vardır.

*Eğri.* Bir $y \in \Gamma$ noktasını sabitleyin ve $\beta = 2\pi h(y)$ ve $n = n(y)$ koyun. O zaman
$$ (x - y) \cdot n = \beta \, |x - y|^2 \qquad \text{şunların hepsi için: } x \in \Gamma . $$
$\beta \ne 0$ olsun. Denklem $\big| x - y - \frac{n}{2\beta} \big|^2 = \frac{1}{4\beta^2}$'dir. Demek ki $\Gamma$, merkezi $y + \frac{n}{2\beta}$ ve yarıçapı $\frac{1}{2|\beta|}$ olan çemberin üzerindedir. $\beta = 0$ ise $\Gamma$, $y$'deki teğet doğrunun üzerindedir.

*Bütün çember.* $\Gamma$ kümesi kompakt ve bağlantılıdır. Bir doğrunun parçası olsaydı bir doğru parçası olurdu. Bir çemberin bir parçası olsaydı ve bütün çember olmasaydı bir yay olurdu. Bir doğru parçasının ya da bir çember yayının tümleyeni bağlantılıdır. Ama @thm:jordan-curve gereğince $\Gamma$'nın tümleyeni bağlantılı değildir. Demek ki $\Gamma$ bütün çemberdir.
:::

::: solution exr:layr-star
**Madde 1.** `examples/N24/layers` paketiyle eğri `Star(.3, 5)`'tir. `TestStar` testi tablonun değerlerini kontrol eder. Kesin değerler iki noktada 1.5751 ve 3.3201, $(0, 0)$'da 1'dir.

| $N$ | $(.5, .3)$'teki hata | $(1.2, 0)$'daki hata | $(0, 0)$'daki hata |
| --- | --- | --- | --- |
| 16 | .33 | 1.1 | $5.0 \cdot 10^{-3}$ |
| 32 | .069 | .11 | $1.9 \cdot 10^{-3}$ |
| 64 | $1.7 \cdot 10^{-3}$ | $1.7 \cdot 10^{-3}$ | $2.1 \cdot 10^{-6}$ |
| 128 | $9.9 \cdot 10^{-7}$ | $5.0 \cdot 10^{-7}$ | $6.3 \cdot 10^{-11}$ |
| 256 | $2.9 \cdot 10^{-13}$ | $4.0 \cdot 10^{-14}$ | $10^{-15}$'ten küçük |

**Madde 2.** Yaklaşık 200 düğüm, çünkü $N = 200$ ile hata $1.2 \cdot 10^{-10}$'dur. İki neden vardır. $(.5, .3)$ noktasının bu eğriye uzaklığı $.13$, elipse uzaklığı $.66$'dır; dolayısıyla son toplamda çekirdeğin tepesi burada çok daha yüksektir. Ayrıca bu eğri daha çok kıvrılır. Eğriliği $-13.9$ ile $5.2$ arasındadır, elipste ise $.25$ ile 2 arasındadır. Demek ki çekirdek ve $\varphi$ yoğunluğu daha hızlı değişir ve kural onlar için daha çok düğüm gerektirir.

**Madde 3.** 0'ın eğriye uzaklığı $.7$'dir. Demek ki son toplamdaki çekirdeğin tepesi yoktur ve kalan, çoğunlukla $\varphi_j$ sayılarının hatasıdır.
:::

::: solution exr:layr-lean
$z \ne 0$ için $e^{i\arg z} = \frac{z}{|z|}$'dir. Bütün $\frac{w_{j+1}}{w_j}$ oranlarının çarpımı, çarpan sayısı üzerinden tümevarımla, $\frac{w_n}{w_0} = 1$'dir. Demek ki bütün açıların $\alpha$ toplamı için $e^{i\alpha} = 1$ ve $\alpha = 2\pi k$'dir. Üçgen için, her açı en çok $\pi$ olduğundan $0 < \alpha \le 3\pi$'dir. O zaman $k = 1$'dir. Köşeler, doğal sayılar üzerinde `w n = w 0` olan bir `w` fonksiyonunun değerleridir.

```lean
import Mathlib.Analysis.SpecialFunctions.Complex.Log

open Complex Finset

theorem exp_arg {z : ℂ} (hz : z ≠ 0) : exp (arg z * I) = z / ‖z‖ := by
  have h : (‖z‖ : ℂ) ≠ 0 := by exact_mod_cast norm_ne_zero_iff.mpr hz
  rw [eq_div_iff h, mul_comm]
  exact norm_mul_exp_arg_mul_I z

theorem angle_sum (n : ℕ) (w : ℕ → ℂ) (h : ∀ j, w j ≠ 0) (hc : w n = w 0) :
    ∃ k : ℤ, ∑ j ∈ range n, arg (w (j + 1) / w j) = 2 * Real.pi * k := by
  have total : exp ((∑ j ∈ range n, arg (w (j + 1) / w j) : ℝ) * I) = 1 := by
    have h0 : ∀ m, ∏ j ∈ range m, w (j + 1) / w j = w m / w 0 := by
      intro m
      induction m with
      | zero => simp [h 0]
      | succ m ih => rw [prod_range_succ, ih, mul_comm, div_mul_div_cancel₀ (h m)]
    have h1 : ∏ j ∈ range n, w (j + 1) / w j = 1 := by
      rw [h0, hc, div_self (h 0)]
    push_cast
    rw [sum_mul, exp_sum, prod_congr rfl fun j _ => exp_arg (div_ne_zero (h (j + 1)) (h j)),
      prod_div_distrib, h1, ← ofReal_prod, ← norm_prod, h1]
    simp
  obtain ⟨k, hk⟩ := exp_eq_one_iff.mp total
  refine ⟨k, ?_⟩
  have h2 : ((∑ j ∈ range n, arg (w (j + 1) / w j) : ℝ) : ℂ) = (2 * Real.pi * k : ℝ) := by
    apply mul_right_cancel₀ I_ne_zero
    rw [hk]
    push_cast
    ring
  exact_mod_cast h2

theorem triangle (w : ℕ → ℂ) (h : ∀ j, w j ≠ 0) (hc : w 3 = w 0)
    (pos : ∀ j < 3, 0 < arg (w (j + 1) / w j)) :
    ∑ j ∈ range 3, arg (w (j + 1) / w j) = 2 * Real.pi := by
  obtain ⟨k, hk⟩ := angle_sum 3 w h hc
  have lower : 0 < ∑ j ∈ range 3, arg (w (j + 1) / w j) :=
    sum_pos (fun j hj => pos j (mem_range.mp hj)) ⟨0, by simp⟩
  have upper : ∑ j ∈ range 3, arg (w (j + 1) / w j) ≤ 3 * Real.pi := by
    have := sum_le_card_nsmul (range 3) (fun j => arg (w (j + 1) / w j)) Real.pi
      fun j _ => arg_le_pi _
    simpa using this
  rw [hk] at lower upper
  have hp := Real.pi_pos
  have h1 : (0 : ℝ) < k := by
    by_contra h0
    nlinarith
  have h2 : (k : ℝ) < 2 := by
    by_contra h0
    nlinarith
  have h3 : k = 1 := by
    have a : 0 < k := by exact_mod_cast h1
    have b : k < 2 := by exact_mod_cast h2
    omega
  rw [hk, h3]
  simp
```
:::
